# ShareFS 文件系统运行流程详细解读
## 一、系统架构概述
ShareFS 是一个**堆叠文件系统（Stackable Filesystem）**，它位于底层文件系统（如 ext4、vfat）之上，提供额外的功能层。核心特点：

+ **双层结构**：上层（sharefs）和下层（底层文件系统）
+ **权限管理**：多用户隔离和权限控制
+ **透明转发**：大部分操作转发到底层文件系统

### 核心数据结构
```c
// 超级块私有数据
struct sharefs_sb_info {
    struct super_block *lower_sb;  // 底层超级块
    unsigned int user_id;            // 用户ID
    bool override;                   // 是否启用override模式
    bool override_support_delete;    // override模式是否支持删除
    bool sniffer;                    // 是否启用嗅探
};

// Inode私有数据
struct sharefs_inode_info {
    struct inode *lower_inode;      // 底层inode
    struct inode vfs_inode;         // VFS inode（容器模式）
    __u16 perm;                     // 权限级别
};

// Dentry私有数据
struct sharefs_dentry_info {
    spinlock_t lock;                // 保护lower_path的锁
    struct path lower_path;          // 底层路径（dentry + vfsmount）
};

// File私有数据
struct sharefs_file_info {
    struct file *lower_file;         // 底层文件
    const struct vm_operations_struct *lower_vm_ops;
};
```

---

## 二、模块初始化流程
### 2.1 模块加载（`init_sharefs_fs`）
**位置**：`fs/sharefs/main.c:177-204`

**流程**：

```plain
1. sharefs_init_inode_cache()     // 初始化inode缓存池
2. sharefs_init_dentry_cache()    // 初始化dentry缓存池
3. register_filesystem()          // 注册文件系统类型
4. sharefs_init_configfs()        // 初始化配置系统
```

**关键点**：

+ 使用 `kmem_cache` 管理 inode 和 dentry 的内存分配
+ 注册文件系统类型，使系统可以挂载 sharefs

---

## 三、文件系统挂载流程
### 3.1 挂载入口（`sharefs_mount`）
**位置**：`fs/sharefs/main.c:153-167`

**调用链**：

```plain
用户空间 mount 命令
  ↓
VFS: mount_nodev()
  ↓
sharefs_mount()          // 验证参数
  ↓
sharefs_fill_super()     // 填充超级块
```

### 3.2 超级块初始化（`sharefs_fill_super`）
**位置**：`fs/sharefs/main.c:49-151`

**详细流程**：

#### 步骤1：解析底层路径
```c
kern_path(dev_name, LOOKUP_FOLLOW | LOOKUP_DIRECTORY, &lower_path)
```

+ 解析挂载点参数中的底层目录路径
+ 获取底层目录的 `path` 结构（包含 dentry 和 vfsmount）

#### 步骤2：分配超级块私有数据
```c
sb->s_fs_info = kzalloc(sizeof(struct sharefs_sb_info), GFP_KERNEL)
```

#### 步骤3：建立与底层超级块的关联
```c
lower_sb = lower_path.dentry->d_sb;
atomic_inc(&lower_sb->s_active);  // 增加引用计数
sharefs_set_lower_super(sb, lower_sb);
```

+ **关键**：增加底层超级块的引用计数，防止底层文件系统被卸载

#### 步骤4：设置超级块属性
```c
sb->s_maxbytes = lower_sb->s_maxbytes;  // 继承最大文件大小
sb->s_time_gran = 1;                   // 时间粒度1纳秒
sb->s_op = &sharefs_sops;              // 设置操作函数集
sb->s_magic = SHAREFS_SUPER_MAGIC;     // 设置魔数
```

#### 步骤5：解析挂载选项
```c
sharefs_parse_options(sb->s_fs_info, raw_data)
```

解析选项：

+ `user_id=%s`：用户ID
+ `override`：启用override模式
+ `override_support_delete`：override模式支持删除
+ `sniffer`：启用嗅探

#### 步骤6：创建根 inode
```c
inode = sharefs_iget(sb, d_inode(lower_path.dentry));
sharefs_root_inode_perm_init(inode);  // 初始化根inode权限
sb->s_root = d_make_root(inode);       // 创建根dentry
```

#### 步骤7：建立根 dentry 与底层路径的关联
```c
new_dentry_private_data(sb->s_root);   // 分配dentry私有数据
sharefs_set_lower_path(sb->s_root, &lower_path);  // 保存底层路径
```

**关键点**：

+ 根 inode 的权限被初始化为 `SHAREFS_PERM_FIX`（固定权限）
+ 根 dentry 的私有数据中保存了底层路径，用于后续操作

---

## 四、路径查找流程（Lookup）
### 4.1 查找入口
**两种查找方式**：

1. **普通查找**：`sharefs_lookup`（`fs/sharefs/lookup.c:281`）
2. **Override查找**：`sharefs_override_lookup`（`fs/sharefs/lookup.c:318`）

**选择依据**：

+ 如果目录 inode 的 `i_op` 是 `sharefs_dir_override_iops`，使用 override 查找
+ 否则使用普通查找

### 4.2 普通查找流程（`sharefs_lookup`）
**位置**：`fs/sharefs/lookup.c:281-316`

**流程**：

```plain
1. 获取父目录的底层路径
   sharefs_get_lower_path(parent, &lower_parent_path)

2. 分配dentry私有数据
   new_dentry_private_data(dentry)

3. 执行查找
   __sharefs_lookup(dentry, flags, &lower_parent_path)

4. 更新权限
   fixup_perm_from_level(parent_inode, dentry)

5. 释放资源
   sharefs_put_lower_path(parent, &lower_parent_path)
```

### 4.3 核心查找逻辑（`__sharefs_lookup`）
**位置**：`fs/sharefs/lookup.c:209-279`

**详细流程**：

#### 情况1：文件存在（正dentry）
```c
err = vfs_path_lookup(lower_dir_dentry, lower_dir_mnt, name, 0, &lower_path);
if (!err) {
    // 设置底层路径
    sharefs_set_lower_path(dentry, &lower_path);
    
    // 插入（interpose）sharefs inode
    ret_dentry = __sharefs_interpose(dentry, dentry->d_sb, &lower_path);
}
```

`__sharefs_interpose`** 的作用**：

+ 调用 `sharefs_iget` 创建或获取 sharefs inode
+ 调用 `d_splice_alias` 将 inode 与 dentry 关联

#### 情况2：文件不存在（负dentry）
```c
if (err == -ENOENT) {
    // 创建负dentry
    lower_dentry = lookup_one_len_unlocked(name, lower_dir_dentry, len);
    
    // 设置底层路径
    sharefs_set_lower_path(dentry, &lower_path);
    
    // 如果意图是创建文件，返回0（成功）
    if (flags & (LOOKUP_CREATE|LOOKUP_RENAME_TARGET))
        err = 0;
}
```

**关键点**：

+ 使用 `lookup_one_len_unlocked` 创建负 dentry（而不是直接调用底层 lookup）
+ 这确保了 dentry 状态正确管理，避免删除 inode 时的问题

### 4.4 Override 查找流程（`sharefs_override_lookup`）
**位置**：`fs/sharefs/lookup.c:318-375`

**额外功能**：

1. **权限提升**：

```c
saved_cred = sharefs_override_file_fsids(dir, &permission);
```

    - 临时修改进程的 `fsuid` 和 `fsgid` 为目录的 uid/gid
    - 使底层文件系统以目录所有者的身份执行操作
2. **权限级别计算**：

```c
next_permission = perm_get_next_level_override(SHAREFS_I(dir)->perm);
SHAREFS_I(d_inode(dentry))->perm = next_permission;
```

    - 根据父目录的权限级别计算子项的权限级别
    - 支持多级权限：FIX → MNT → DFS → OTHER
3. **嗅探功能**：

```c
if (next_permission == SHAREFS_PERM_PACKAGE_OVERRIDE && sbi->sniffer)
    // 执行嗅探逻辑
```

### 4.5 Inode 创建（`sharefs_iget`）
**位置**：`fs/sharefs/lookup.c:73-154`

**流程**：

```plain
1. 增加底层inode引用计数
   igrab(lower_inode)

2. 查找或创建sharefs inode
   iget5_locked(sb, ino, test_func, set_func, lower_inode)

3. 如果inode已存在（缓存命中）
   - 减少底层inode引用计数
   - 返回缓存的inode

4. 如果inode不存在（新建）
   a. 设置inode号：inode->i_ino = lower_inode->i_ino
   b. 关联底层inode：sharefs_set_lower_inode(inode, lower_inode)
   c. 根据文件类型设置操作函数集：
      - 目录：sharefs_dir_iops 或 sharefs_dir_override_iops
      - 符号链接：sharefs_symlink_iops
      - 普通文件：sharefs_main_iops
   d. 复制属性：fsstack_copy_attr_all()
   e. 解锁inode：unlock_new_inode(inode)
```

**关键点**：

+ 使用 `iget5_locked` 确保相同底层 inode 只创建一个 sharefs inode
+ 通过 `sharefs_inode_test` 函数检查 inode 是否已存在

---

## 五、文件操作流程
### 5.1 打开文件（`sharefs_open`）
**位置**：`fs/sharefs/file.c:30-87`

**流程**：

```plain
1. 权限提升
   saved_cred = sharefs_override_file_fsids(inode, &child_perm)

2. 分配文件私有数据
   file->private_data = kzalloc(sizeof(struct sharefs_file_info))

3. 获取底层路径并打开底层文件
   sharefs_get_lower_path(dentry, &lower_path)
   lower_file = dentry_open(&lower_path, file->f_flags, current_cred())

4. 保存底层文件
   sharefs_set_lower_file(file, lower_file)

5. 恢复权限
   sharefs_revert_fsids(saved_cred)
```

**关键点**：

+ 通过权限提升，底层文件系统以文件所有者的身份执行操作
+ 每个 sharefs 文件都对应一个底层文件

### 5.2 读取文件（`sharefs_read_iter`）
**位置**：`fs/sharefs/file.c:171-196`

**流程**：

```plain
1. 获取底层文件
   lower_file = sharefs_lower_file(file)

2. 重定向IOCB到底层文件
   iocb->ki_filp = lower_file
   err = lower_file->f_op->read_iter(iocb, iter)
   iocb->ki_filp = file  // 恢复

3. 更新上层inode的访问时间
   fsstack_copy_attr_atime(upper_inode, lower_inode)
```

### 5.3 写入文件（`sharefs_write_iter`）
**位置**：`fs/sharefs/file.c:201-227`

**流程**：

```plain
1. 获取底层文件并重定向IOCB
   （同读取流程）

2. 更新上层inode的时间和大小
   fsstack_copy_inode_size(upper_inode, lower_inode)
   fsstack_copy_attr_times(upper_inode, lower_inode)
```

### 5.4 关闭文件（`sharefs_file_release`）
**位置**：`fs/sharefs/file.c:104-116`

**流程**：

```plain
1. 获取底层文件
   lower_file = sharefs_lower_file(file)

2. 释放底层文件
   sharefs_set_lower_file(file, NULL)
   fput(lower_file)  // 这会减少底层文件的引用计数

3. 释放文件私有数据
   kfree(SHAREFS_F(file))
```

---

## 六、目录操作流程
### 6.1 创建文件（`sharefs_create`）
**位置**：`fs/sharefs/inode.c:99-153`

**流程**：

```plain
1. 权限提升
   saved_cred = sharefs_override_file_fsids(dir, &child_perm)

2. 获取底层路径
   sharefs_get_lower_path(dentry, &lower_path)

3. 锁定父目录
   lower_parent_dentry = lock_parent(lower_dentry)

4. 在底层文件系统创建文件
   vfs_create(&nop_mnt_idmap, lower_parent, lower_dentry, mode, want_excl)

5. 插入sharefs inode
   sharefs_interpose(dentry, dir->i_sb, &lower_path)

6. 更新父目录属性
   fsstack_copy_attr_times(dir, lower_dir_inode)

7. 解锁并释放资源
   unlock_dir(lower_parent_dentry)
   sharefs_put_lower_path(dentry, &lower_path)
   sharefs_revert_fsids(saved_cred)
```

### 6.2 创建目录（`sharefs_mkdir`）
**位置**：`fs/sharefs/inode.c:155-191`

**流程**：与创建文件类似，但调用 `vfs_mkdir` 而不是 `vfs_create`

**额外操作**：

```c
set_nlink(dir, sharefs_lower_inode(dir)->i_nlink);  // 更新父目录链接数
```

### 6.3 删除文件（`sharefs_unlink`）
**位置**：`fs/sharefs/inode.c:193-230`

**流程**：

```plain
1. 权限提升
2. 获取底层路径
3. 锁定父目录
4. 在底层文件系统删除文件
   vfs_unlink(&nop_mnt_idmap, lower_dir_inode, lower_dentry, NULL)
5. 更新父目录属性
6. 从dentry缓存中移除
   d_drop(dentry)
7. 更新被删除文件的链接数
   set_nlink(dentry->d_inode, lower_inode->i_nlink)
```

### 6.4 删除目录（`sharefs_rmdir`）
**位置**：`fs/sharefs/inode.c:232-266`

**流程**：与删除文件类似，但调用 `vfs_rmdir`

**额外操作**：

```c
clear_nlink(dentry->d_inode);  // 清除目录的链接数
```

### 6.5 重命名（`sharefs_rename`）
**位置**：`fs/sharefs/inode.c:268-339`

**流程**：

```plain
1. 获取源和目标底层路径
2. 锁定两个父目录
   trap = lock_rename(lower_old_dir, lower_new_dir)
3. 检查循环依赖（源不能是目标的祖先，反之亦然）
4. 在底层文件系统执行重命名
   vfs_rename(&rename_data)
5. 更新两个目录的属性
6. 解锁并释放资源
```

---

## 七、权限管理流程
### 7.1 权限级别体系
**定义**：`fs/sharefs/authentication.h`

```plain
SHAREFS_PERM_FIX (0)          → 根目录固定权限
SHAREFS_PERM_MNT (1)          → 挂载点级别
SHAREFS_PERM_DFS (2)          → 分布式文件系统级别
SHAREFS_PERM_OTHER (3)        → 其他级别
```

**Override模式额外级别**：

```plain
SHAREFS_PERM_ELX_OVERRIDE (1)
SHAREFS_PERM_BASE_OVERRIDE (2)
SHAREFS_PERM_PACKAGE_OVERRIDE (3)
SHAREFS_PERM_OTHER_OVERRIDE (4)
```

### 7.2 权限计算（`fixup_perm_from_level`）
**位置**：`fs/sharefs/authentication.c:26-77`

**流程**：

```plain
1. 获取父目录的权限级别
   level = perm_get_next_level(hii->perm)

2. 根据级别设置子项权限
   - MNT级别：根据bundle名称设置UID/GID
   - DFS级别：根据目录名称（"r"或"rw"）设置只读/读写权限
   - OTHER级别：继承父目录的读写权限类型

3. 设置inode的UID/GID和权限位
   dinode->i_uid = ...
   dinode->i_gid = ...
   dinode->i_mode = ...
```

### 7.3 权限检查（`sharefs_permission`）
**位置**：`fs/sharefs/inode.c:60-77`

**流程**：

```plain
1. 获取当前用户UID
   cur_uid = current_fsuid()

2. 如果是root用户，直接允许
   if (uid_eq(cur_uid, ROOT_UID)) return 0

3. 根据用户身份计算权限掩码
   - 文件所有者：mode >> 6（用户权限位）
   - 同组用户：mode >> 3（组权限位）
   - 其他用户：mode（其他权限位）

4. 检查请求的权限是否在允许范围内
   if ((mask & ~mode & (MAY_READ|MAY_WRITE|MAY_EXEC)) == 0)
       return 0
   else
       return -EACCES
```

### 7.4 Override权限检查（`sharefs_override_permission`）
**位置**：`fs/sharefs/inode.c:79-97`

**特点**：

+ 使用底层inode的权限模式
+ 只检查用户权限位（mode >> 6）
+ 用于override模式下的权限控制

---

## 八、Inode生命周期管理
### 8.1 Inode分配（`sharefs_alloc_inode`）
**位置**：`fs/sharefs/super.c:191-204`

**流程**：

```plain
1. 从缓存池分配
   i = kmem_cache_alloc(sharefs_inode_cachep, GFP_KERNEL)

2. 清零内存（除了vfs_inode部分）
   memset(i, 0, offsetof(struct sharefs_inode_info, vfs_inode))

3. 初始化版本号
   atomic64_set(&i->vfs_inode.i_version, 1)
```

### 8.2 Inode销毁（`sharefs_evict_inode`）
**位置**：`fs/sharefs/super.c:148-172`

**流程**：

```plain
1. 截断页面缓存
   truncate_inode_pages(&inode->i_data, 0)

2. 清除inode
   clear_inode(inode)

3. 释放底层inode引用
   lower_inode = sharefs_lower_inode(inode)
   sharefs_set_lower_inode(inode, NULL)
   iput(lower_inode)  // 关键：减少底层inode引用计数
```

**关键点**：

+ 必须正确释放底层inode的引用，否则会导致底层inode无法删除
+ 这是之前修复的 `lookup_one_len_unlocked` 问题的关键

### 8.3 Inode销毁（`sharefs_destroy_inode`）
**位置**：`fs/sharefs/super.c:206-209`

**流程**：

```plain
kmem_cache_free(sharefs_inode_cachep, SHAREFS_I(inode))
```

---

## 九、Dentry生命周期管理
### 9.1 Dentry释放（`sharefs_d_release`）
**位置**：`fs/sharefs/dentry.c:22-36`

**流程**：

```plain
1. 释放底层路径引用
   sharefs_put_reset_lower_path(dentry)
   - 获取底层路径
   - 重置dentry私有数据中的路径为NULL
   - 调用path_put()减少引用计数

2. 释放dentry私有数据
   free_dentry_private_data(dentry)
```

**关键点**：

+ 必须正确释放底层路径的引用，否则会导致底层dentry无法删除

### 9.2 Dentry验证（`sharefs_d_revalidate`）
**位置**：`fs/sharefs/dentry.c:17-20`

**当前实现**：

```c
return 0;  // 总是返回0，告诉VFS使dentry失效
```

这意味着每次查找都会重新验证dentry。

---

## 十、文件系统卸载流程
### 10.1 卸载入口（`sharefs_put_super`）
**位置**：`fs/sharefs/super.c:95-124`

**流程**：

```plain
1. 获取底层超级块
   s = sharefs_lower_super(sb)

2. 清除关联
   sharefs_set_lower_super(sb, NULL)

3. 减少底层超级块引用计数
   atomic_dec(&s->s_active)

4. 释放超级块私有数据
   kfree(spd)
   sb->s_fs_info = NULL
```

**关键点**：

+ 减少底层超级块的引用计数，允许底层文件系统卸载
+ 所有inode和dentry的清理由VFS自动处理

---

## 十一、关键设计模式
### 11.1 容器模式（Container Pattern）
ShareFS使用容器模式存储inode：

```c
struct sharefs_inode_info {
    struct inode *lower_inode;
    struct inode vfs_inode;  // VFS inode嵌入在结构中
};
```

**优点**：

+ 可以通过 `container_of` 从VFS inode获取sharefs inode
+ 内存布局紧凑，缓存友好

### 11.2 权限提升模式（Credential Override）
在需要访问底层文件系统时，临时提升权限：

```c
saved_cred = sharefs_override_file_fsids(dir, &permission);
// ... 执行操作 ...
sharefs_revert_fsids(saved_cred);
```

**作用**：

+ 使底层文件系统以文件所有者的身份执行操作
+ 实现多用户隔离

### 11.3 路径转发模式（Path Forwarding）
所有操作都转发到底层文件系统：

```c
sharefs_get_lower_path(dentry, &lower_path);
// 使用lower_path执行底层操作
sharefs_put_lower_path(dentry, &lower_path);
```

**关键**：

+ 必须正确管理路径引用计数
+ 使用锁保护路径访问

---

## 十二、常见问题与解决方案
### 12.1 无法删除底层inode的问题
**原因**：

+ 原来直接调用底层inode的lookup，没有正确管理dentry状态
+ 缺少 `d_lookup_done()` 调用，导致dentry状态异常

**解决方案**：

+ 使用 `lookup_one_len_unlocked()` 替代手动查找
+ 该函数正确处理dentry状态和inode引用计数

### 12.2 权限管理
**问题**：如何实现多用户隔离？

**解决方案**：

+ 通过权限级别体系（FIX → MNT → DFS → OTHER）
+ 每个级别有不同的权限规则
+ 使用credential override实现权限提升

### 12.3 并发安全
**保护机制**：

+ Dentry路径访问：使用 `spinlock` 保护
+ 目录操作：使用 `inode_lock` 保护
+ 文件操作：通过底层文件系统的锁机制

---

## 十三、总结
ShareFS是一个功能完整的堆叠文件系统，主要特点：

1. **双层架构**：上层sharefs + 底层文件系统
2. **权限管理**：多级权限体系，支持多用户隔离
3. **透明转发**：大部分操作透明转发到底层
4. **生命周期管理**：正确管理inode和dentry的引用计数

**核心流程**：

+ 挂载：建立与底层文件系统的关联
+ 查找：创建或获取sharefs inode，建立上下层关联
+ 操作：通过权限提升，转发到底层文件系统
+ 卸载：释放所有引用，允许底层文件系统卸载

**关键点**：

+ 正确管理引用计数（inode、dentry、path）
+ 使用标准VFS接口（如lookup_one_len_unlocked）
+ 通过credential override实现权限提升
+ 使用锁保护并发访问

