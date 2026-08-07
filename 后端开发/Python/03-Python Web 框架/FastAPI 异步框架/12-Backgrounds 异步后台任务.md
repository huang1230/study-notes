

# 为什么需要异步任务？

引入后台任务的根本原因是为了解决 Web 开发中的**响应延迟**、**服务器吞吐量限制**以及**业务解耦**问题。

在**传统的同步 HTTP 请求处理流程中**，用户**必须等待服务器执行完所有操作才能拿到响应**。

- **后台任务**可以将“**与当前响应不强关联的耗时操作**”剥离出来，在后台异步处理。

## 核心价值与场景分析

### 1. 提升 HTTP 响应速度

​	在一个 HTTP 通信过程中，客户端只关心 “请求是否能够被成功接收/处理”，**如果请求的 API 接口在服务端有一个特别耗时的任务，导致接口往往要等待几秒才返回响应结果，会极大影响用户体验**。

- **传统请求/响应链路（没有后台任务）**：

  ```css
  [用户点击注册] -> 写入数据库(20ms) -> 调用第三方 API 发送邮件(3000ms) -> 返回响应
  ```

  整个过程耗时：3秒多，用户界面处于加载/卡顿状态

- **加入后台任务，确保耗时操作与正常请求/响应链路解耦隔离**：

  ```css
  [用户点击注册] -> 写入数据库(20ms) -> 放入后台邮件队列(2ms) -> 返回响应 -> (后台静默发送邮件)
  ```

  整个过程耗时：**20多毫秒，响应速度得到极大提升，还不影响业务功能**

### 2. 提高 Web 服务器的并发承载能力

Web 服务器（如 Uvicorn、Gunicorn）的 **Worker 线程/进程资源**是**有限**的。

- 如果每个请求都要**同步等待 5 秒才能释放 Worker 资源**，面对**高并发流量**时，Worker **线程很快会被占满，导致后来的请求陷入排队甚至报错 `504 Gateway Timeout`**
- 将**耗时任务移至后台（或独立的任务队列）**，Web Worker 可以在**几十毫秒内完成单个 HTTP 请求并快速释放，去服务下一个用户**

### 3. 防止请求超时与任务中断

HTTP 连接是有**超时机制**的（如 Nginx 默认 60 秒 timeout，浏览器/客户端也会有超时限制）。

对于以下“天生耗时”的任务，**同步处理**几乎**必定引发超时失败**：

- **生成报表/导出 Excel/PDF**（涉及大量数据查询和文件组装）
- **AI 绘图/大模型推理/音视频转码**
- **第三方 API 批量同步**（如微信支付对账、推送千万级 App 消息）

### 4. 隔离故障与提升系统可靠性

如果一个非核心逻辑（如“给用户发送注册成功 SMS”）因为第三方短信服务宕机而报错：

- **同步处理**：未加妥善捕获的错误会导致整个“用户注册”请求失败，数据库回滚，用户注册失败
- **后台任务**：主逻辑（用户注册成功）已返回，短信发送失败会被限制在后台任务作用域内，甚至可以轻松实现**失败重试机制**（Retry Policy），不影响主业务

![](media/Backgrounds 异步后台任务-核心概念.png)

### 典型适用场景分类

| **业务类型** | **具体任务**                                                 |
| ------------ | ------------------------------------------------------------ |
| **通知推送** | 发送 Email、SMS 验证码、App 应用内 Push、钉钉/飞书机器人消息 |
| **文件处理** | 图片压缩/水印、音视频转码、PDF 报表生成、批量数据导入/导出   |
| **数据同步** | 刷新 Redis 缓存、更新 Elasticsearch 搜索索引、发送日志到 Logstash |
| **复杂计算** | AI 模型推理、推荐算法计算、分布式任务调度                    |

# 核心用法

​	FastAPI 内置的 `BackgroundTasks`（后台任务）是**轻量级异步任务**的“大杀器”。它解决了 **“在响应客户端之后，顺便在后台做点小事”** 的需求，完美填补了“同步阻塞”和“重型 Celery 队列”之间的空白。

​	FastAPI 的 `BackgroundTasks` 用于在返回 HTTP 响应**之后**继续在后台运行**耗时任务**（如发送电子邮件、记录日志、清理缓存等），从而**提升接口的响应速度**，避免让客户端等待。

​	核心要点：`BackgrooundTasks` 服务对象是**针对某一个存在耗时任务的 API 接口，让耗时任务分离出来存放入异步任务队列中，不影响主任务**。

## `BackgroundTasks`

核心要点：底层是一个**任务队列对象**，当**在接口中引入并使用 `add_task()` 添加某个耗时任务**时，FastAPI 会**自动将耗时任务放入 `BackgroundTasks` 后台任务队列中异步执行**。

### 基础语法

```python
from fastapi import BackgroundTaks

def <耗时任务>(<形参1>, <形参2>...): pass

@app.post('/')
async def <API 路由函数>(background_tasks: BackgroundTasks):
    # 注入后台任务：传递函数名及实参
    background_tasks.add_task(<耗时任务函数名>, <实参1>, <实参2>)
    
    # 立即返回响应给客户端，后台任务自主运行
    return "Success"
```

### 示例

- **未使用后台任务**：

  ```python
  from fastapi import BackgroundTaks
  import asyncio
  
  async def send_email(email: str, name: str):
      """模拟一个耗时3s的发送邮件通知任务"""
      await asyncio.sleep(3)
  
  @app.post('/send-notificatio')
  async def send_notificatio():
      # 注入后台任务：传递函数名及实参
      await send_email('xxx', 'Jack')
      
      # 需要等待邮件发送完成，才返回响应给客户端
      return "Success"
  ```

  ![](media/BackgroundTasks-耗时任务.png)

- **使用了后台任务**：

  ```python
  from fastapi import BackgroundTaks
  import asyncio
  
  async def send_email(email: str, name: str):
      """模拟一个耗时3s的发送邮件通知任务"""
      await asyncio.sleep(3)
  
  @app.post('/send-notificatio')
  async def send_notificatio(background_tasks: BackgroundTasks):
      # 注入后台任务：传递函数名及实参
      background_tasks.add_task(send_email, 'xxx', 'Jack')
      
      # 立即返回响应给客户端，不需要等待邮件发送完成
      return "Success"
  ```

  ![](media/BackgroundTasks-耗时任务添加到异步后台任务队列.png)

## 同步与异步任务的运行机制

FastAPI 会**根据**定义的**后台任务类型**决定**执行策略**：

- **同步任务 (`def`)**：FastAPI 会将其放入**线程池（Thread Pool）中运行**，**不会阻塞 Event Loop**
- **异步任务 (`async def`)**：FastAPI 会在**主事件循环（Event Loop）中通过 `await` 执行该任务**

```python
def log_task(message: str):
    # 同步后台任务
    await save_to_db(message)

async def async_log_task(message: str):
    # 异步后台任务
    await async_save_to_db(message)

@app.get("/log")
async def log_endpoint(background_tasks: BackgroundTasks):
    background_tasks.add_task(log_task, message="User accessed /log")
    background_tasks.add_task(async_log_task, message="User accessed /log")
    return {"message": "Logging initialized"}
```

## 作为 `Depends()` 依赖项引入

除了直接在 API 路由函数中使用，还可以在依赖项（Dependencies）中添加后台任务：

```python
from fastapi import BackgroundTasks, Depends

def <耗时任务>(<形参1>, <形参2>...): pass

def <依赖项函数>(background_tasks: BackgroundTasks):
    # 注入后台任务：传递函数名及实参
    background_tasks.add_task(<耗时任务函数名>, <实参>...)
    
@app.post('/', dependencies=[Depends(<依赖项函数名>)])
async def <API 路由函数>():
    # 先进入依赖项启动后台任务 -> 异步运行，后处理业务逻辑 -> 立即返回响应给客户端
    return "Success"
```

## 适用场景与局限性

| **维度**       | **FastAPI BackgroundTasks**                     | **分布式任务队列 (Celery / ARQ / Redis Queue)**    |
| -------------- | ----------------------------------------------- | -------------------------------------------------- |
| **部署复杂度** | 无额外依赖，内置开箱即用                        | 需要 Redis/RabbitMQ 等 Broker 及独立 Worker 进程   |
| **适用任务**   | 发送邮件、写文本日志、刷新缓存                  | 大文件处理、视频转码、AI 模型推理、CPU 密集型计算  |
| **可靠性**     | **内存存储，应用重启/崩溃会导致未完成任务丢失** | 支持**持久化、失败重试、任务监控**与**分布式调度** |

# 升级至 Celery/RabbitMQ 消息队列中间件

从 FastAPI 内置的 `BackgroundTasks` 升级到专业消息队列（如 Celery、ARQ + Redis/RabbitMQ），**核心决定因素不仅是请求的“并发量/PV”，更在于任务的“资源占用”、“可靠性要求”以及“调度复杂度”。**

需要参考以下 5 个核心要素：

### 1. 任务耗时与 CPU 资源占用

- **使用 `BackgroundTasks`**：轻量级 I/O 密集型任务，执行时间在 **几毫秒到 1-2 秒以内**（例如：发送一封欢迎邮件、记录日志、异步触发一次简单的 Webhook）。
- **升级为专业队列**：
  - **长时间运行**：任务单次耗时超过 **5 秒至数分钟**（如大文件下载、生成复杂 PDF/Excel 报表）。
  - **CPU 密集型**：包含图片/视频压缩处理、AI 模型推理、大规模数据清洗。因为这些操作会严重抢占 API 节点的 CPU 和内存，导致 Web 接口响应变慢甚至崩盘。

### 2. 对任务丢包与可靠性的容忍度

- **使用 `BackgroundTasks`**：**允许极少量的任务丢失**。`BackgroundTasks` 将任务存放在 API 进程的**内存**中。一旦服务器重启、部署更新、Docker 容器被杀死或发生 OOM（内存溢出），内存中未完成的任务会直接消失。
- **升级为专业队列**：**零容忍丢失**（如：订单超时取消、支付成功后的权益发放、短信验证码）。专业消息队列提供持久化机制（Broker 落盘），即使 Worker 宕机，重启后也能从队列中恢复并继续执行。

### 3. 需要高级调度与控制功能

如果你发现需要编写大量额外代码来实现以下需求，就说明你已经超越了 `BackgroundTasks` 的能力边界：

| **需求机制**      | **FastAPI BackgroundTasks**          | **专业消息队列 (Celery / ARQ)**                       |
| ----------------- | ------------------------------------ | ----------------------------------------------------- |
| **失败重试**      | 无（需自己写 `try-except` 循环逻辑） | 原生支持指数退避重试（Exponential Backoff）           |
| **限流/速率控制** | 无（容易把第三方 API 打爆）          | 支持限制任务执行频率（如 `10 次/秒`）                 |
| **任务优先级**    | 无（先进先出，无法打断）             | 支持高/中/低优先级队列                                |
| **定时/周期任务** | 无（需额外引入 `APScheduler`）       | 原生支持（如 Celery Beat、ARQ Cron）                  |
| **工作流编排**    | 无                                   | 支持链式调用、并行聚合（`group` / `chain` / `chord`） |

### 4. Web 层与 Worker 层的独立扩缩容需求

- **使用 `BackgroundTasks`**：任务与 Web 进程绑定。Web 流量变大时，API 节点和后台任务节点被迫同步扩容。
- **升级为专业队列**：**架构解耦**。
  - **Web 节点**：专门处理 HTTP 请求（轻量、低内存），可以快速横向扩容 10 个 Pod。
  - **Worker 节点**：专门处理后台计算（高 CPU/高内存），单独配置高配服务器并按需扩缩容。

### 5. 任务量级指标参考

```
[极轻量 / 低频]
FastAPI BackgroundTasks
└─ 适用：并发 < 50 QPS，任务耗时 < 2s，丢了无所谓 (如普通日志)

[中等量级 / 纯 Async 生态] 
ARQ / SAQ / RQ (基于 Redis)
└─ 适用：并发 100~5,000 QPS，需要持久化与重试，偏好轻量级 Python 方案

[重型 / 分布式 / 企业级]
Celery + RabbitMQ / Redis
└─ 适用：高并发、CPU 密集型、长时间运行、复杂工作流编排、跨语言队列
```

## 选型建议

1. **过渡方案（强烈推荐）**：如果你觉得 Celery 太重（配置繁琐、针对同步代码设计），且你的 FastAPI 项目全面采用了 `async/await`，推荐优先考虑 **ARQ** 或 **SAQ**。它们基于 Redis，专为 asyncio 设计，比 Celery 轻量许多，但具备持久化、重试和 Cron 功能。
2. **重型方案**：如果需要处理复杂的微服务异步通信、严苛的故障恢复机制或跨语言任务调度，直接上 **Celery + RabbitMQ**。

| **评估维度**     | **FastAPI BackgroundTasks** | **轻量级异步队列 (ARQ / SAQ)**         | **专业分布式队列 (Celery + RabbitMQ/Redis)** |
| ---------------- | --------------------------- | -------------------------------------- | -------------------------------------------- |
| **适用量级**     | < 50 QPS，任务耗时 < 2 秒   | 100 ~ 3,000 QPS，任务耗时几秒至数分钟  | 10,000+ QPS，任意耗时与大规模并发            |
| **存储与可靠性** | 进程内存（重启即丢）        | Redis 持久化，支持重启恢复             | Broker 落盘 + ACK 确认机制，高可用           |
| **高级功能**     | 无（仅简单的异步回调）      | 失败重试、延迟执行、Cron 周期任务      | 工作流编排 (Chain/Group)、限流、优先级       |
| **运维复杂度**   | 无需额外依赖                | 增加 Redis + ARQ Worker 进程           | 需 Broker (RabbitMQ/Redis) + Worker + 监控   |
| **适用场景**     | 记录审计日志、发送单封邮件  | 异步刷新缓存、常规通知、中小型文件处理 | 复杂分布式微服务、AI/大数据计算、金融交易    |

