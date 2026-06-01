# C++ 开发者转 Python 与 Agent 开发 — 七日速成指南
> **适用人群**: 2年 C++ 经验，大学学过 Python 基础，目标转向 AI Agent 开发  
**时间规划**: 7天集中学习，每天约 4-6 小时  
**核心策略**: 利用 C++ 基础快速跳过通用编程概念，聚焦 Python 特性与 Agent 开发前置技能
>

---

## 总览路线图
```plain
Day 1  ──  Python 环境搭建 + 语法速览（对照 C++）
Day 2  ──  Python 数据结构 + 函数进阶
Day 3  ──  面向对象 + 模块与包管理
Day 4  ──  异步编程 + 类型提示 + 常用标准库
Day 5  ──  Flask Web 框架入门
Day 6  ──  API 调用 + JSON 处理 + Agent 开发前置
Day 7  ──  综合项目：用 Flask 搭建一个简易 AI Agent 后端
```

---

## Day 1: 环境搭建 + 语法速览
### 1.1 环境搭建
```bash
# 1. 安装 Python 3.11+（推荐用官方安装包或 miniconda）
#    Windows: https://www.python.org/downloads/ 勾选 "Add to PATH"

# 2. 验证安装
python --version
pip --version

# 3. 创建虚拟环境（类似 C++ 的 CMake 管理依赖）
python -m venv agent_dev
# 激活（Windows）
agent_dev\Scripts\activate
# 激活（Linux/Mac）
source agent_dev/bin/activate

# 4. 包管理器 pip（类比 vcpkg / conan）
pip install requests flask anthropic
```

**为什么用虚拟环境？** 类比 C++ 中不同项目用不同 CMakeLists.txt 管理依赖，venv 让每个 Python 项目有独立的包版本。

### 1.2 语法速览：Python vs C++ 对照表
#### 变量与基本类型
```python
# ========= Python =========          # ========= C++ 等价 =========
name = "Agent"                         # std::string name = "Agent";
age = 25                               # int age = 25;
price = 19.99                          # double price = 19.99;
is_active = True                       # bool is_active = true;
data = None                            # std::optional 或 nullptr

# Python 无需声明类型（但可以用类型提示）
x: int = 10                            # 可选的类型注解
```

**关键差异**:

+ Python 是**动态类型**，变量可以随时改变类型
+ Python 无 `;`，用**缩进**代替 `{}` 表示代码块
+ `True/False/None` 首字母大写
+ Python 整数无溢出（任意精度），无 `int32/int64` 区分

#### 字符串
```python
# Python 字符串比 C++ std::string 方便得多
s = "Hello"
name = f"My name is {s}, age {age}"    # f-string（类似 C++20 std::format）
multi = """
    多行字符串
    直接写就行
"""
# 常用操作
s.upper()          # "HELLO"
s.lower()          # "hello"
s.split(",")       # 按分隔符拆分为列表
", ".join(["a","b"])  # "a, b"
len(s)             # 长度
```

#### 控制流
```python
# if-elif-else（注意冒号和缩进）
score = 85
if score >= 90:
    print("A")
elif score >= 80:
    print("B")       # ← 输出这个
else:
    print("C")

# while
count = 0
while count < 5:
    count += 1        # Python 没有 count++

# for（遍历可迭代对象，不是 C 风格的 for(i=0; i<n; i++)）
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

for item in [10, 20, 30]:
    print(item)

# 需要索引时用 enumerate
for idx, val in enumerate([10, 20, 30]):
    print(f"index={idx}, value={val}")

# 三元表达式
result = "yes" if score > 60 else "no"   # C++: score > 60 ? "yes" : "no"
```

#### 运算符差异速查
```plain
Python              C++ 等价
──────────────────────────────
and                 &&
or                  ||
not                 !
**                  pow()
//                  整除（C++中整数除法自动整除）
==                  ==（Python 比较值，不是地址）
is                  比较对象身份（类似指针比较）
```

### Day 1 练习
```python
# exercise_day1.py
# 1. 写一个函数判断闰年
def is_leap_year(year: int) -> bool:
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)

# 2. 打印 1-100 中所有质数
def print_primes():
    for n in range(2, 101):
        if all(n % i != 0 for i in range(2, int(n**0.5) + 1)):
            print(n, end=" ")

# 3. FizzBuzz
def fizzbuzz():
    for i in range(1, 101):
        if i % 15 == 0:
            print("FizzBuzz")
        elif i % 3 == 0:
            print("Fizz")
        elif i % 5 == 0:
            print("Buzz")
        else:
            print(i)
```

---

## Day 2: 数据结构 + 函数进阶
### 2.1 核心数据结构
#### 列表 (list) — 类比 `std::vector`
```python
# 创建
nums = [1, 2, 3]
mixed = [1, "hello", True, None]    # Python 列表可以混合类型

# 增删改查
nums.append(4)          # 末尾添加（push_back）
nums.insert(0, 0)       # 在索引0处插入
nums.pop()              # 删除末尾并返回
nums.pop(0)             # 删除索引0处元素
nums.remove(2)          # 删除第一个值为2的元素

# 切片（Python 特色，C++ 没有直接等价物）
a = [0, 1, 2, 3, 4, 5]
a[1:4]      # [1, 2, 3]     从索引1到3（不含4）
a[:3]       # [0, 1, 2]     从开头到索引2
a[::2]      # [0, 2, 4]     每隔一个取一个
a[::-1]     # [5, 4, 3, 2, 1, 0]  反转

# 列表推导式（极其常用！）
squares = [x**2 for x in range(10)]              # [0, 1, 4, 9, ...]
evens = [x for x in range(20) if x % 2 == 0]    # 带过滤条件
```

#### 字典 (dict) — 类比 `std::unordered_map`
```python
# 创建
user = {"name": "Alice", "age": 25, "role": "agent"}

# 访问
user["name"]                  # "Alice"
user.get("email", "N/A")      # 不存在时返回默认值，不报错

# 修改
user["email"] = "a@b.com"     # key 不存在则新增
del user["age"]               # 删除

# 遍历
for key, value in user.items():
    print(f"{key}: {value}")

# 字典推导式
scores = {"alice": 90, "bob": 75, "carol": 85}
high = {k: v for k, v in scores.items() if v >= 80}
# {"alice": 90, "carol": 85}
```

#### 元组 (tuple) — 类比 `std::tuple`，但不可变
```python
point = (3, 4)
x, y = point           # 解包（C++17 的 structured binding）

# 函数返回多个值（非常常见）
def get_user_info():
    return "Alice", 25, "agent"

name, age, role = get_user_info()
```

#### 集合 (set) — 类比 `std::unordered_set`
```python
a = {1, 2, 3}
b = {2, 3, 4}
a | b       # 并集 {1, 2, 3, 4}
a & b       # 交集 {2, 3}
a - b       # 差集 {1}
```

### 2.2 函数进阶
```python
# 默认参数（注意：默认值不要用可变对象！）
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"

# 可变参数
def sum_all(*args: int) -> int:          # *args 收集为 tuple
    return sum(args)

sum_all(1, 2, 3)    # 6

def make_config(**kwargs):               # **kwargs 收集为 dict
    return kwargs

make_config(model="gpt-4", temperature=0.7)
# {"model": "gpt-4", "temperature": 0.7}

# Lambda（类比 C++ lambda，但只能单表达式）
square = lambda x: x ** 2

# 高阶函数（函数是一等公民，可以当参数传递）
def apply(func, value):
    return func(value)

apply(lambda x: x * 2, 5)   # 10

# 装饰器（Python 特色，C++ 没有直接等价物）
import time

def timer(func):
    """计算函数执行时间的装饰器"""
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} 耗时: {time.time() - start:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "done"

slow_function()  # 自动打印耗时
```

### Day 2 练习
```python
# exercise_day2.py

# 1. 用列表推导式生成九九乘法表
table = [f"{i}x{j}={i*j}" for i in range(1, 10) for j in range(1, 10)]

# 2. 写一个函数统计字符串中每个字符出现次数
def char_count(s: str) -> dict:
    return {c: s.count(c) for c in set(s)}

# 3. 写一个 retry 装饰器，失败时自动重试 N 次
import functools

def retry(max_attempts: int = 3):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    print(f"第{attempt+1}次失败，重试中...")
        return wrapper
    return decorator
```

---

## Day 3: 面向对象 + 模块与包管理
### 3.1 Python OOP vs C++ OOP
```python
class Agent:
    """一个简单的 Agent 类 —— 对比 C++ class"""

    # 类变量（C++ static 成员）
    agent_count = 0

    def __init__(self, name: str, model: str = "gpt-4"):
        """构造函数（C++ 的构造函数）"""
        self.name = name          # 实例变量（成员变量）
        self.model = model
        self.history = []         # 默认值用 None 或在 __init__ 中初始化
        Agent.agent_count += 1

    def chat(self, message: str) -> str:
        """实例方法"""
        self.history.append({"role": "user", "content": message})
        # 这里只是模拟，实际会调用 API
        reply = f"[{self.model}] 收到: {message}"
        self.history.append({"role": "assistant", "content": reply})
        return reply

    @classmethod
    def from_config(cls, config: dict):
        """工厂方法（C++ 的 static 工厂函数）"""
        return cls(name=config["name"], model=config.get("model", "gpt-4"))

    @staticmethod
    def validate_model(model: str) -> bool:
        """静态方法"""
        return model in ["gpt-4", "claude-sonnet-4-6", "glm-5.1"]

    def __str__(self):
        """类似 C++ 的 operator<< 重载"""
        return f"Agent(name={self.name}, model={self.model})"

    def __repr__(self):
        """开发者友好的表示"""
        return f"Agent('{self.name}', '{self.model}')"


# 继承
class ToolAgent(Agent):
    """带工具调用能力的 Agent"""

    def __init__(self, name: str, model: str = "gpt-4", tools: list = None):
        super().__init__(name, model)       # 调用父类构造（C++ 的 Agent::Agent）
        self.tools = tools or []

    def add_tool(self, tool_name: str, tool_func):
        self.tools.append({"name": tool_name, "func": tool_func})

    def chat(self, message: str) -> str:
        """重写父类方法（Python 没有 override 关键字）"""
        # 先检查是否需要调用工具
        for tool in self.tools:
            if tool["name"] in message.lower():
                result = tool["func"]()
                return f"调用了工具 {tool['name']}，结果: {result}"
        return super().chat(message)        # 调用父类方法


# 使用
agent = ToolAgent("助手", tools=[
    {"name": "search", "func": lambda: "搜索结果..."},
])
print(agent.chat("帮我 search 一下"))       # 调用了工具 search
print(agent.chat("你好"))                   # 走父类的 chat
```

**关键差异总结**:

| 特性 | C++ | Python |
| --- | --- | --- |
| 访问控制 | public/protected/private | 约定：`_` 受保护，`__` 私有（名称改写） |
| 多继承 | 支持，有虚继承 | 支持，MRO（方法解析顺序） |
| 析构函数 | ~ClassName() | `__del__`（不推荐依赖） |
| 属性 | getter/setter 方法 | `@property` 装饰器 |
| 接口 | 纯虚类 | `abc.ABC` + `@abstractmethod` |


### 3.2 模块与包管理
```python
# 文件即模块：agent_core.py
def create_agent(name):
    return {"name": name}

# 目录即包：
# my_package/
#   __init__.py          # 包初始化文件
#   agents.py
#   tools.py

# 导入方式
import json                              # 标准库
from datetime import datetime            # 从模块导入特定对象
import numpy as np                       # 别名
from my_package.agents import Agent      # 从自定义包导入

# 第三方包管理
# pip install <package>           安装
# pip install <package>==1.0.0    指定版本
# pip freeze > requirements.txt   导出依赖（类似 CMakeLists.txt）
# pip install -r requirements.txt 从文件安装依赖
```

### Day 3 练习
```python
# exercise_day3.py

# 1. 实现一个 Chain 类，支持链式调用
class Chain:
    def __init__(self, value):
        self.value = value

    def map(self, func):
        self.value = func(self.value)
        return self

    def filter(self, predicate):
        if isinstance(self.value, list):
            self.value = [x for x in self.value if predicate(x)]
        return self

    def result(self):
        return self.value

# 使用: Chain([1,2,3,4,5]).map(lambda x: [i*2 for i in x]).filter(lambda x: x > 4).result()

# 2. 用 dataclass 简化类定义（Python 3.7+，非常常用）
from dataclasses import dataclass, field

@dataclass
class Message:
    role: str
    content: str
    timestamp: str = ""

@dataclass
class Conversation:
    messages: list = field(default_factory=list)

    def add(self, role: str, content: str):
        self.messages.append(Message(role=role, content=content))
```

---

## Day 4: 异步编程 + 类型提示 + 常用标准库
### 4.1 异步编程（Agent 开发核心技能）
> **为什么重要**: Agent 开发中大量 I/O 操作（调 API、读文件、网络请求），异步编程能极大提升效率。C++ 中你用 `std::future` / `std::async`，Python 用 `async/await`。
>

```python
import asyncio
import time

# ---------- 基本语法 ----------
async def fetch_data(url: str) -> str:
    """模拟网络请求（async 定义协程）"""
    print(f"开始请求: {url}")
    await asyncio.sleep(1)           # 非阻塞等待（类比 C++ co_await）
    print(f"完成请求: {url}")
    return f"数据来自 {url}"

# 运行协程
result = asyncio.run(fetch_data("https://api.example.com"))

# ---------- 并发执行 ----------
async def main():
    # 串行：总共 3 秒
    start = time.time()
    await fetch_data("url1")
    await fetch_data("url2")
    await fetch_data("url3")
    print(f"串行耗时: {time.time()-start:.1f}s")

    # 并发：总共 1 秒！
    start = time.time()
    results = await asyncio.gather(          # 同时发起三个请求
        fetch_data("url1"),
        fetch_data("url2"),
        fetch_data("url3"),
    )
    print(f"并发耗时: {time.time()-start:.1f}s")
    print(results)   # ["数据来自 url1", "数据来自 url2", "数据来自 url3"]

asyncio.run(main())

# ---------- 实际用 httpx 做异步 HTTP 请求 ----------
# pip install httpx
import httpx

async def call_llm(prompt: str) -> str:
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "https://api.openai.com/v1/chat/completions",
            json={
                "model": "gpt-4",
                "messages": [{"role": "user", "content": prompt}],
            },
            headers={"Authorization": "Bearer YOUR_KEY"},
        )
        return resp.json()["choices"][0]["message"]["content"]
```

### 4.2 类型提示（Type Hints）
```python
from typing import Optional, List, Dict, Union, Callable, Any

# 基础类型提示
def search(query: str, limit: int = 10) -> List[str]:
    ...

# Optional（可能为 None）
def get_user(user_id: int) -> Optional[dict]:
    ...   # 返回 dict 或 None

# Union（多种类型）
def process(data: Union[str, bytes]) -> str:
    ...

# Callable（函数类型）
def run_tool(tool: Callable[[str], str], input: str) -> str:
    return tool(input)

# Any（任意类型，慎用）
def debug_print(value: Any) -> None:
    print(value)

# Python 3.10+ 更简洁的写法
def process(data: str | bytes) -> str: ...
def get_user(user_id: int) -> dict | None: ...

# 类型别名
JsonDict = dict[str, Any]
MessageList = list[JsonDict]
```

### 4.3 常用标准库速览
```python
# ===== json（Agent 开发必用）=====
import json

data = {"model": "gpt-4", "messages": [{"role": "user", "content": "hello"}]}
json_str = json.dumps(data, ensure_ascii=False, indent=2)   # 序列化
parsed = json.loads(json_str)                                # 反序列化

# 读写 JSON 文件
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("config.json", "r", encoding="utf-8") as f:
    config = json.load(f)

# ===== 文件操作 =====
from pathlib import Path

p = Path("data/agents")
p.mkdir(parents=True, exist_ok=True)           # 创建目录（类似 mkdir -p）
p / "config.json"                               # 路径拼接

# 上下文管理器（RAII 思想）
with open("file.txt", "r", encoding="utf-8") as f:    # 自动关闭
    content = f.read()

# ===== 枚举 =====
from enum import Enum

class Role(Enum):
    SYSTEM = "system"
    USER = "user"
    ASSISTANT = "assistant"

# ===== dataclass（替代手写 __init__）=====
from dataclasses import dataclass

@dataclass
class ToolCall:
    name: str
    arguments: dict
    id: str = ""
```

### Day 4 练习
```python
# exercise_day4.py
import asyncio
import json
from dataclasses import dataclass
from typing import Optional

@dataclass
class LLMResponse:
    content: str
    model: str
    usage: dict

async def fake_llm_call(prompt: str, model: str = "gpt-4") -> LLMResponse:
    """模拟 LLM API 调用"""
    await asyncio.sleep(0.5)  # 模拟网络延迟
    return LLMResponse(
        content=f"AI 回复: {prompt}",
        model=model,
        usage={"prompt_tokens": 10, "completion_tokens": 20}
    )

async def batch_chat(prompts: list[str]) -> list[LLMResponse]:
    """并发处理多个 prompt"""
    tasks = [fake_llm_call(p) for p in prompts]
    return await asyncio.gather(*tasks)

# 运行测试
async def main():
    prompts = ["你好", "今天天气怎样", "讲个笑话"]
    results = await batch_chat(prompts)
    for r in results:
        print(f"[{r.model}] {r.content}")

asyncio.run(main())
```

---

## Day 5: Flask Web 框架入门
### 5.1 为什么学 Flask？
Agent 开发中经常需要：

+ 把 Agent 包装成 HTTP API 供前端调用
+ 接收 Webhook 回调
+ 提供简单的管理界面

Flask 是最轻量的 Python Web 框架，适合快速搭建 API 服务。

### 5.2 Flask 基础
```python
# pip install flask
from flask import Flask, request, jsonify

app = Flask(__name__)

# ---------- 路由与视图函数 ----------

@app.route("/")
def index():
    return "Hello, Agent!"

@app.route("/health")
def health():
    return jsonify({"status": "ok", "version": "1.0"})

# 动态路由（类似 RESTful 参数）
@app.route("/agents/<agent_id>")
def get_agent(agent_id):
    return jsonify({"id": agent_id, "name": f"Agent-{agent_id}"})

# ---------- HTTP 方法 ----------

@app.route("/chat", methods=["POST"])
def chat():
    """接收用户消息，返回 Agent 回复"""
    data = request.get_json()              # 解析请求体 JSON
    # data = {"message": "你好", "model": "gpt-4"}

    message = data.get("message", "")
    model = data.get("model", "gpt-4")

    # 这里调用你的 Agent 逻辑
    reply = f"[{model}] Echo: {message}"

    return jsonify({
        "reply": reply,
        "model": model,
    })

# ---------- 查询参数 ----------

@app.route("/search")
def search():
    query = request.args.get("q", "")      # /search?q=hello
    limit = request.args.get("limit", 10, type=int)
    return jsonify({"query": query, "limit": limit, "results": []})

# ---------- 错误处理 ----------

@app.errorhandler(404)
def not_found(e):
    return jsonify({"error": "Not found"}), 404

@app.errorhandler(500)
def server_error(e):
    return jsonify({"error": "Internal error"}), 500

# ---------- 启动 ----------
if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

运行：

```bash
python app.py
# 访问 http://localhost:5000
```

测试 API：

```bash
curl -X POST http://localhost:5000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "你好", "model": "gpt-4"}'
```

### 5.3 Flask 项目结构
```plain
agent_server/
├── app.py                  # 应用入口
├── config.py               # 配置文件
├── requirements.txt        # 依赖列表
├── agents/
│   ├── __init__.py
│   ├── base.py             # Agent 基类
│   └── chat_agent.py       # 具体 Agent 实现
├── routes/
│   ├── __init__.py
│   ├── chat.py             # 聊天相关路由
│   └── tools.py            # 工具相关路由
└── utils/
    ├── __init__.py
    └── helpers.py
```

```python
# config.py
class Config:
    DEBUG = True
    SECRET_KEY = "your-secret-key"

# app.py
from flask import Flask
from config import Config

def create_app():
    app = Flask(__name__)
    app.config.from_object(Config)

    # 注册蓝图
    from routes.chat import chat_bp
    app.register_blueprint(chat_bp, url_prefix="/api")

    return app
```

```python
# routes/chat.py
from flask import Blueprint, request, jsonify

chat_bp = Blueprint("chat", __name__)

@chat_bp.route("/chat", methods=["POST"])
def chat():
    data = request.get_json()
    return jsonify({"reply": "..."})

@chat_bp.route("/history/<session_id>", methods=["GET"])
def get_history(session_id):
    return jsonify({"session_id": session_id, "messages": []})
```

### 5.4 Flask 中间件与钩子
```python
# 请求前处理（类似 C++ 的拦截器/中间件）
@app.before_request
def log_request():
    print(f"收到请求: {request.method} {request.url}")

@app.after_request
def add_header(response):
    response.headers["X-Custom-Header"] = "AgentServer"
    return response
```

### Day 5 练习
```python
# exercise_day5.py
# 搭建一个 TODO API 服务，包含：
# GET    /todos          - 获取所有 todo
# GET    /todos/<id>     - 获取单个 todo
# POST   /todos          - 创建 todo
# PUT    /todos/<id>     - 更新 todo
# DELETE /todos/<id>     - 删除 todo

from flask import Flask, request, jsonify

app = Flask(__name__)
todos = []
next_id = 1

@app.route("/todos", methods=["GET"])
def get_todos():
    return jsonify(todos)

@app.route("/todos/<int:todo_id>", methods=["GET"])
def get_todo(todo_id):
    todo = next((t for t in todos if t["id"] == todo_id), None)
    if not todo:
        return jsonify({"error": "Not found"}), 404
    return jsonify(todo)

@app.route("/todos", methods=["POST"])
def create_todo():
    global next_id
    data = request.get_json()
    todo = {"id": next_id, "title": data["title"], "done": False}
    todos.append(todo)
    next_id += 1
    return jsonify(todo), 201

@app.route("/todos/<int:todo_id>", methods=["PUT"])
def update_todo(todo_id):
    data = request.get_json()
    for todo in todos:
        if todo["id"] == todo_id:
            todo["title"] = data.get("title", todo["title"])
            todo["done"] = data.get("done", todo["done"])
            return jsonify(todo)
    return jsonify({"error": "Not found"}), 404

@app.route("/todos/<int:todo_id>", methods=["DELETE"])
def delete_todo(todo_id):
    global todos
    todos = [t for t in todos if t["id"] != todo_id]
    return "", 204

if __name__ == "__main__":
    app.run(debug=True)
```

---

## Day 6: API 调用 + JSON 处理 + Agent 开发前置
### 6.1 HTTP 请求（同步 + 异步）
```python
# ===== 同步: requests =====
import requests

resp = requests.get("https://httpbin.org/get", params={"key": "value"})
print(resp.status_code)
print(resp.json())

resp = requests.post(
    "https://httpbin.org/post",
    json={"message": "hello"},             # 自动序列化 JSON
    headers={"Authorization": "Bearer KEY"},
    timeout=30,                             # 超时秒数
)
print(resp.json())

# ===== 异步: httpx =====
import httpx
import asyncio

async def async_request():
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "https://api.openai.com/v1/chat/completions",
            json={
                "model": "gpt-4",
                "messages": [{"role": "user", "content": "Hello"}],
            },
            headers={"Authorization": "Bearer YOUR_KEY"},
            timeout=30.0,
        )
        data = resp.json()
        return data["choices"][0]["message"]["content"]
```

### 6.2 调用大模型 API（以 OpenAI 兼容格式为例）
```python
import httpx

async def call_llm(messages: list[dict], model: str = "gpt-4") -> str:
    """调用 LLM API 的通用函数"""
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "https://api.openai.com/v1/chat/completions",
            json={
                "model": model,
                "messages": messages,
                "temperature": 0.7,
                "max_tokens": 1000,
            },
            headers={
                "Authorization": "Bearer YOUR_API_KEY",
                "Content-Type": "application/json",
            },
            timeout=60.0,
        )
        resp.raise_for_status()   # 非 2xx 状态码抛异常
        data = resp.json()
        return data["choices"][0]["message"]["content"]


# 使用
async def main():
    messages = [
        {"role": "system", "content": "你是一个有帮助的助手。"},
        {"role": "user", "content": "什么是 Agent？"},
    ]
    reply = await call_llm(messages)
    print(reply)

asyncio.run(main())
```

### 6.3 Agent 核心概念实现
```python
import json
import asyncio
import httpx
from dataclasses import dataclass, field
from typing import Callable, Any

# ----- Tool 定义 -----
@dataclass
class Tool:
    name: str
    description: str
    func: Callable[..., Any]
    parameters: dict = field(default_factory=dict)

# ----- Agent 实现 -----
class SimpleAgent:
    """一个带工具调用能力的简单 Agent"""

    def __init__(self, name: str, model: str = "gpt-4"):
        self.name = name
        self.model = model
        self.messages: list[dict] = []
        self.tools: list[Tool] = []

    def add_system_prompt(self, prompt: str):
        self.messages.append({"role": "system", "content": prompt})

    def register_tool(self, tool: Tool):
        self.tools.append(tool)

    def _get_tools_schema(self) -> list[dict]:
        """生成 OpenAI function calling 格式的工具描述"""
        return [
            {
                "type": "function",
                "function": {
                    "name": t.name,
                    "description": t.description,
                    "parameters": t.parameters,
                }
            }
            for t in self.tools
        ]

    async def run(self, user_input: str, max_turns: int = 5) -> str:
        """Agent 主循环: 思考 → 行动 → 观察 → 回复"""
        self.messages.append({"role": "user", "content": user_input})

        for turn in range(max_turns):
            # 1. 调用 LLM
            async with httpx.AsyncClient() as client:
                payload = {
                    "model": self.model,
                    "messages": self.messages,
                }
                if self.tools:
                    payload["tools"] = self._get_tools_schema()

                resp = await client.post(
                    "https://api.openai.com/v1/chat/completions",
                    json=payload,
                    headers={"Authorization": "Bearer YOUR_KEY"},
                    timeout=60.0,
                )
                data = resp.json()

            # 2. 处理 LLM 回复
            choice = data["choices"][0]
            assistant_msg = choice["message"]
            self.messages.append(assistant_msg)

            # 3. 如果需要调用工具
            if assistant_msg.get("tool_calls"):
                for tool_call in assistant_msg["tool_calls"]:
                    func_name = tool_call["function"]["name"]
                    func_args = json.loads(tool_call["function"]["arguments"])

                    # 找到对应工具并执行
                    tool = next((t for t in self.tools if t.name == func_name), None)
                    if tool:
                        result = tool.func(**func_args)
                        self.messages.append({
                            "role": "tool",
                            "tool_call_id": tool_call["id"],
                            "content": str(result),
                        })
                # 继续循环，让 LLM 根据工具结果生成回复
                continue

            # 4. 普通回复，返回
            return assistant_msg.get("content", "")

        return "达到最大轮次限制"


# ----- 使用示例 -----
async def main():
    agent = SimpleAgent("助手")
    agent.add_system_prompt("你是一个智能助手，可以搜索信息和计算。")

    # 注册工具
    agent.register_tool(Tool(
        name="search",
        description="搜索互联网信息",
        func=lambda query: f"搜索'{query}'的结果: ...",
        parameters={
            "type": "object",
            "properties": {"query": {"type": "string", "description": "搜索关键词"}},
            "required": ["query"],
        }
    ))

    agent.register_tool(Tool(
        name="calculator",
        description="计算数学表达式",
        func=lambda expression: str(eval(expression)),   # 注意：生产环境不要用 eval
        parameters={
            "type": "object",
            "properties": {"expression": {"type": "string", "description": "数学表达式"}},
            "required": ["expression"],
        }
    ))

    result = await agent.run("帮我算一下 123 * 456 + 789")
    print(result)

asyncio.run(main())
```

### 6.4 环境变量管理（安全存储 API Key）
```python
# pip install python-dotenv

# .env 文件（不要提交到 git！）
"""
OPENAI_API_KEY=sk-xxxxx
MODEL_NAME=gpt-4
"""

# 代码中加载
from dotenv import load_dotenv
import os

load_dotenv()   # 加载 .env 文件
API_KEY = os.getenv("OPENAI_API_KEY")
MODEL = os.getenv("MODEL_NAME", "gpt-4")   # 带默认值
```

### Day 6 练习
```python
# exercise_day6.py
# 1. 封装一个通用的 LLM 客户端类，支持：
#    - 多轮对话管理
#    - 流式输出（SSE）
#    - 错误重试
#    - Token 统计

# 2. 实现一个 ReAct 模式的 Agent：
#    Thought → Action → Observation → 循环直到 Final Answer
```

---

## Day 7: 综合项目 — Flask + Agent API 服务
### 7.1 项目结构
```plain
agent_api/
├── .env
├── requirements.txt
├── app.py                    # Flask 应用入口
├── config.py
├── agents/
│   ├── __init__.py
│   └── base.py               # Agent 核心
└── routes/
    ├── __init__.py
    └── api.py                # API 路由
```

### 7.2 完整代码
```python
# ========== config.py ==========
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    API_KEY = os.getenv("OPENAI_API_KEY", "")
    MODEL = os.getenv("MODEL_NAME", "gpt-4")
    DEBUG = os.getenv("DEBUG", "true").lower() == "true"
```

```python
# ========== agents/base.py ==========
import json
import asyncio
import httpx
from dataclasses import dataclass, field
from typing import Callable, Any

@dataclass
class Tool:
    name: str
    description: str
    func: Callable[..., Any]
    parameters: dict = field(default_factory=dict)

class Agent:
    def __init__(self, system_prompt: str = "", model: str = ""):
        from config import Config
        self.model = model or Config.MODEL
        self.api_key = Config.API_KEY
        self.messages: list[dict] = []
        self.tools: list[Tool] = []
        if system_prompt:
            self.messages.append({"role": "system", "content": system_prompt})

    def register_tool(self, tool: Tool):
        self.tools.append(tool)

    def _build_tools_schema(self) -> list[dict]:
        return [
            {
                "type": "function",
                "function": {
                    "name": t.name,
                    "description": t.description,
                    "parameters": t.parameters,
                }
            }
            for t in self.tools
        ]

    async def chat(self, user_input: str) -> str:
        self.messages.append({"role": "user", "content": user_input})

        for _ in range(5):
            async with httpx.AsyncClient() as client:
                payload = {"model": self.model, "messages": self.messages}
                if self.tools:
                    payload["tools"] = self._build_tools_schema()

                resp = await client.post(
                    "https://api.openai.com/v1/chat/completions",
                    json=payload,
                    headers={
                        "Authorization": f"Bearer {self.api_key}",
                        "Content-Type": "application/json",
                    },
                    timeout=60.0,
                )
                resp.raise_for_status()
                data = resp.json()

            msg = data["choices"][0]["message"]
            self.messages.append(msg)

            if msg.get("tool_calls"):
                for tc in msg["tool_calls"]:
                    name = tc["function"]["name"]
                    args = json.loads(tc["function"]["arguments"])
                    tool = next((t for t in self.tools if t.name == name), None)
                    result = tool.func(**args) if tool else "Tool not found"
                    self.messages.append({
                        "role": "tool",
                        "tool_call_id": tc["id"],
                        "content": str(result),
                    })
                continue

            return msg.get("content", "")

        return "[达到最大轮次]"

    def get_history(self) -> list[dict]:
        return self.messages
```

```python
# ========== routes/api.py ==========
from flask import Blueprint, request, jsonify
from agents.base import Agent, Tool

api_bp = Blueprint("api", __name__)

# 简单的会话管理（生产环境用数据库）
sessions: dict[str, Agent] = {}

@api_bp.route("/chat", methods=["POST"])
def chat():
    """主聊天接口"""
    data = request.get_json()
    session_id = data.get("session_id", "default")
    message = data.get("message", "")

    if not message:
        return jsonify({"error": "message is required"}), 400

    # 获取或创建 Agent
    if session_id not in sessions:
        agent = Agent(system_prompt="你是一个有帮助的AI助手。")
        # 注册工具
        agent.register_tool(Tool(
            name="get_time",
            description="获取当前时间",
            func=lambda: __import__("datetime").datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            parameters={"type": "object", "properties": {}},
        ))
        sessions[session_id] = agent

    agent = sessions[session_id]

    # 异步调用需要特殊处理
    import asyncio
    loop = asyncio.new_event_loop()
    try:
        reply = loop.run_until_complete(agent.chat(message))
    finally:
        loop.close()

    return jsonify({
        "session_id": session_id,
        "reply": reply,
    })

@api_bp.route("/history/<session_id>", methods=["GET"])
def get_history(session_id):
    agent = sessions.get(session_id)
    if not agent:
        return jsonify({"error": "Session not found"}), 404
    return jsonify({"messages": agent.get_history()})

@api_bp.route("/sessions", methods=["GET"])
def list_sessions():
    return jsonify({"sessions": list(sessions.keys())})

@api_bp.route("/sessions/<session_id>", methods=["DELETE"])
def delete_session(session_id):
    sessions.pop(session_id, None)
    return "", 204
```

```python
# ========== app.py ==========
from flask import Flask
from config import Config
from routes.api import api_bp

def create_app():
    app = Flask(__name__)
    app.config["SECRET_KEY"] = "dev-secret"
    app.register_blueprint(api_bp, url_prefix="/api")
    return app

if __name__ == "__main__":
    app = create_app()
    app.run(debug=Config.DEBUG, port=5000)
```

```latex
# ========== requirements.txt ==========
flask>=3.0
httpx>=0.27
python-dotenv>=1.0
```

### 7.3 测试 API
```bash
# 启动服务
python app.py

# 发送聊天请求
curl -X POST http://localhost:5000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"session_id": "user1", "message": "你好"}'

# 查看历史
curl http://localhost:5000/api/history/user1

# 查看所有会话
curl http://localhost:5000/api/sessions
```

---

## 附录
### A. C++ vs Python 心智模型转换
| 概念 | C++ 思维 | Python 思维 |
| --- | --- | --- |
| 内存管理 | 手动 / RAII / 智能指针 | **垃圾回收，不用管** |
| 类型系统 | 编译时静态检查 | 运行时动态，类型提示可选 |
| 错误处理 | 返回错误码 / 异常 | **异常为主**，try/except |
| 代码风格 | 严谨、显式 | 简洁、Pythonic（"请求原谅比许可容易"） |
| 性能优先 | 编译优化、零成本抽象 | 开发效率优先，瓶颈用 C 扩展 |
| 包管理 | vcpkg / conan / CMake | **pip + requirements.txt** |
| 并发 | std::thread / std::async | **asyncio（协程）为主** |


### B. 推荐学习资源
+ **Python 官方教程**: [https://docs.python.org/zh-cn/3/tutorial/](https://docs.python.org/zh-cn/3/tutorial/)
+ **Flask 官方文档**: [https://flask.palletsprojects.com/](https://flask.palletsprojects.com/)
+ **asyncio 文档**: [https://docs.python.org/zh-cn/3/library/asyncio.html](https://docs.python.org/zh-cn/3/library/asyncio.html)
+ **OpenAI API 文档**: [https://platform.openai.com/docs](https://platform.openai.com/docs)
+ **Anthropic API 文档**: [https://docs.anthropic.com/](https://docs.anthropic.com/)

### C. Agent 开发下一步路线
```plain
当前 7 天学完后 ─────────────────────────────────────
    │
    ├─→ 深入 Agent 框架（选一个）
    │     ├── LangChain / LangGraph    （最流行，生态丰富）
    │     ├── CrewAI                   （多 Agent 协作）
    │     ├── AutoGen                  （微软出品）
    │     └── Claude Agent SDK         （Anthropic 官方）
    │
    ├─→ 核心能力补充
    │     ├── Prompt Engineering       （提示词工程）
    │     ├── RAG（检索增强生成）       （向量数据库 + LLM）
    │     ├── Function Calling         （工具调用）
    │     └── Streaming / SSE          （流式输出）
    │
    └─→ 实战项目
          ├── 个人知识库助手
          ├── 代码审查 Agent
          ├── 多 Agent 协作系统
          └── 自动化工作流 Agent
```

### D. 常用 pip 包速查
```plain
# Agent 开发常用包
anthropic          # Anthropic 官方 SDK
openai             # OpenAI 官方 SDK
langchain          # Agent 框架
httpx              # 异步 HTTP 客户端
flask              # Web 框架
fastapi            # 异步 Web 框架（Flask 之后的进阶选择）
pydantic           # 数据验证（配合 FastAPI 使用）
python-dotenv      # 环境变量管理
rich               # 终端美化输出
```

