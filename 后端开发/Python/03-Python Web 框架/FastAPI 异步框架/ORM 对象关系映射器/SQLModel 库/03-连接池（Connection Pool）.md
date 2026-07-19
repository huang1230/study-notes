# 什么是连接池？

> [!NOTE]
>
> ​	在 **SQLModel**（以及它**底层的 SQLAlchemy**）中，**连接池（Connection Pool）**是**管理数据库连接**的一种**核心机制**，也是数据库开发中的一种非常重要的**性能优化技术**。
>
> ​	SQLModel 的数据库连接池是**直接复用的 SQLAlchemy 的底层机制**。

## 基本概念

**连接池**本质上是一个 **“分布式对象池”（Object Pool）**，其中**存储**的都是**一个个数据库连接对象实例**，其**核心目的**是为了**在 “高频创建销毁” 与 “资源稀缺昂贵” 之间寻找平衡**。

- 核心思想：**“空间换时间”和“资源复用”**。

  ​	“连接池” 通过在**内存中维护一组长连接**，通过 “**连接复用、动态扩容**“ 等特性，**消除**了频繁建立连接所带来的**巨大性能开销**，是现代高并发后端系统所**不可或缺**的基础设施。

> [!IMPORTANT]
>
> **为什么需要连接池？**
>
> ​	在**没有连接池**的传统模式下，**每一次数据库操作**都需要**经历**以下生命周期：
>
> ```css
> [TCP 三次握手] -> [数据库身份验证] -> [创建连接资源] -> [执行 SQL 查询] -> [关闭连接] -> [释放资源]
> ```
>
> ​	其中，**建立连接（握手+网络交互+身份验证）和销毁连接是最耗时的部分**，往往比执行一条简单的 `SELECT` 语句还要慢数十倍。这在**高并发**场景下会极大地**消耗服务器资源**并造成**延迟**。如果网站并发量很高（比如每秒有 1000 个人访问），数据库就会因为**频繁地创建和断开连接**而导致 **CPU 飙升、响应极其缓慢**，甚至直接**崩溃报错**（Too many connections）。
>
> ​	于是，**连接池（Connection Pool）**技术便出现了！
>
> ​	“连接池” 就像是一个 **“共享资源平台”**；它是在**程序启动**时就**预先自动创建好一批已经配置好身份验证的连接对象**，并**放置在“池子”里**。当有**并发请求到来**时，可以**直接从池中租用（借出）现成的连接，用完后不销毁**而是**归还**，**供下一个请求复用**，从而大大减少了建立和销毁连接带来的开销，以此**循环往复**达到**连接复用**的效果；
>
> ​	而如果**并发请求过多**的情况下，连接池还会**根据**给定的 **“最大连接个数”** 配置进行**动态扩容**，避免业务延迟导致的程序崩溃。
>
> <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池概念.png" style="zoom:60%;" />

## 核心工作原理

​	**连接池**在**程序启动**时，会**自动**与数据库**建立一批 “常驻长连接”** 并**保存在内存**中。（这个 “连接池” 通常由后端框架或专门的连接池中间件管理）。

核心**工作流程**如下：

1. **初始化**：当**调用 `create_engine()`** 时，SQLModel 就会**在后台开辟出一块内存空间**，并根据 **”最大空闲数“** 配置**初始化创建若干个 “空闲” 状态的数据库连接**（Pool）

2. **借出 与 归还**：

   - **借出**：当**有用户发起请求需要操作数据库**时（如 `with Session()`），Session 会话会**向 “连接池” 申请**一个 **“空闲” 状态**的数据库**连接对象实例**并使用
   - **归还**：当**数据库操作完成，应用关闭会话**（如 离开 `with` 作用域），此时连接并**不会真正断开**，而是**归还给 “连接池”**，**重新转为 “空闲” 状态**，以供给下一个请求**复用**

3. **溢出 与 排队**：

   ​	如果**并发请求量突然暴增**，**“连接池”** 中的**常驻长连接数量不够用**时，“连接池” 会根据 **“最大并发连接数” 配置额外创建一些 “临时” 连接**来应对；而如果**连 “最大并发连接数” 也不够用**时，那么**后面的请求**将会**排队等待**，直到**有 ”空闲状态“ 的连接供给**，或者直接**超时报错**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-工作原理.png" style="zoom:60%;" />

## 核心指标

无论是 Java 的 HikariCP、Python 的 SQLAlchemy、还是 Go 的数据库驱动，连接池的核心配置概念都是通用的：

- **连接池大小（Poll Size）**：连接池在**初始化后预设创建的一批连接**；即使**处于 ”空闲状态“**，它们也**不会被释放**

- **最大连接数（Max Poll Size）**：**允许存在的最大连接数量上限**（“预设创建的连接” + “临时创建的连接”）

  ​	用于应对**突发流量**时，连接池会**临时多创建几个连接**，**流量过去后再销毁**。

- **等待超时时间（Connection Timeout）**：如果**连接池已被全部占满**，后续**新来的请求就会排队**。

  ​	这个时间决定了**新请求最多愿意等待多少秒**，**超时**就会直接**报错**（避免前端无休止地卡死等待）

- **空闲连接回收时间（Idle Timeout）**：

  ​	**一个 “空闲” 连接如果太久没被使用**，为了**防止**数据库**单方面**侧把它**断开**（导致变成**死连接**），**“连接池”** 会**定期清理销毁**一些 “老连接”，并**重新建立连接**。

## 底层概念

### 连接池的本质

- **连接池的本质，是一个“分布式对象池”（Object Pool），其核心目的是在“高频创建销毁”与“资源稀缺昂贵”之间寻找平衡。**

从以下 3 个维度去彻底理解 “连接池”：

1. 从 **“资源成本”** 看，连接池是 **“缓存”**：

   **每次数据库连接**底层都需要**通过 TCP Socket 套接字进行一次网络通信**，这个创建过程极其昂贵：

   - 需要**三次握手（TCP/IP）**
   - 需要**鉴权（用户名、密码加密验证）**
   - 需要**分配数据库服务端内存（PGA / Work Area）**
   - 需要**协商会话变量（字符集、事务隔离级别）**

   如果不复用连接，**每秒上千次并发请求都需要经历上千次握手和鉴权**，数据库 CPU 会瞬间爆满；

   而 **“连接池”** 的**本质**是**把 “物理连接” 缓存起来，复用底层的 TCP Socket 套接字，将 “创建耗时” 转变为 “借用耗时”**（通常为毫秒级降为微妙级）

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-底层概念-复用TCP Socket 套接字.png" style="zoom:50%;" />

2. 从 **“并发控制”** 看，连接池是 **“信号量（Semaphore）”**：

   数据库能**同时处理的连接数是有上限的（比如配置为 1000 个）**；如果**无限制创建连接**，会导致**数据库因线程上下文切换过载而宕机**。

   - 连接池本质上是一个 **限流器**
   - 通过 **`maxActive`（最大活跃数）这个 “阀门”**，控制着能**同时访问数据库的并发线程数**；当**连接数耗尽**时，**后续线程**必须**进入 `wait` 阻塞状态排队等待或超时连接失败**；避免了请求风暴带来的冲击

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-底层概念-限流器.png" style="zoom:50%;" />

3. 从 **“生命周期”** 看，连接池是 **“管家”**：

   - **保持活跃（Keep Alive）**：

     ​	数据库的每个**连接**都维护着**一个 `wait_timeout`（最大等待时长）**，即**当 “空闲” 连接太久都没有使用时会被数据库单侧断开**，变成一个**死连接**。

     ​	为了**保持** “连接池” 中**每个连接都处于 “活跃态”**，能随时取用，连接池会**定时发送**一个 **“心跳检测” 信号量（如 `SELECT 1`）来维持连接活跃**，防止业务拿到 “断开的死连接”。

   - **剔除（驱逐）**：当网络闪断导致**连接失效**时，连接池**在归还时必须能检测到（`testOnReturn`）**，并将其**物理关闭**，同时**创建新连接补充到 “连接池” 里**。

   - **收缩**：当**流量低峰**时，连接池会**关闭多余的 “空闲” 连接，释放数据库服务端资源**

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-底层概念-数据库的生命周期.png" style="zoom:55%;" />

### 与线程池的区别关系

- 关键点：**连接池里装的是一个个 “数据库连接的句柄（Handle）”**

1. **物理层面（内存里装的是什么）**

   > [!IMPORTANT]
   >
   > **连接池**中存放的是一堆 **对象实例**，这些对象**底层封装了系统的 TCP Socket（套接字）**，它们只是内存中的一块数据（包含IP、端口、文件描述符FD）；
   >
   > **线程**是 **CPU调度的单位**，**连接**只是**网络通信的通道**，两者是**截然不同的操作系统资源**。

   关键点：**线程池管理的是“计算资源”（CPU时间片），连接池管理的是“通信资源”（网络I/O管道）。**

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池与线程池的区别概念.png" style="zoom:50%;" />

2. **逻辑层面（谁在使用谁）**：

   > [!IMPORTANT]
   >
   > **连接**是**被动 I/O 资源**，**线程**是**主动执行载体**。
   >
   > - 业务线程（Thread A）向 “连接池” 要连接
   > - “连接池” 挑出某个连接对象（Connection Object）并绑定到了 Thread A 业务线程去使用
   > - Thread A 业务线程用完归还，“连接池” 再把这个连接对象（Connection Object）绑定给 Thread B 业务线程

   关键点：**同一个连接，在不同时刻是被不同线程 “借用” 的**。

   换句话说，连接池是一个 “工具箱”，线程池是一群 “工人”，不同的 ”工人“ 拿着不同的 ”工具“ 去工作，用完再还到 “工具箱” 里，其他 “工人” 一样可以来拿取使用。

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池与线程池的区别概念2.png" style="zoom:50%;" />

### 总结（连接池大小的调优）

> [!IMPORTANT]
>
> 虽然连接池与线程池的**工作机制高度相似（阻塞行为、资源上限）**，但两者是完全不同的工作单位：
>
> - **维度不同**：连接池是**网络I/O 资源池**，线程池是**计算资源池**
> - **依赖关系**：连接池本身是“死”的（**被动资源**），必须依附于“活”的线程（**主动实体**）才能产生网络读写操作
> - **调度特性**：一个连接（Socket）确实可以在线程A和线程B之间切换（只要保证线程安全，不同时操作即可）
>
> 连接池更像是一个**数据库资源共享平台**，**管理数据库连接 I/O 资源的**；**线程池**像是一个 **CPU 资源共享平台**，**管理 CPU 时间片的**；而 **I/O 资源是依靠 CPU 时间片调度执行**的，所以**连接池也完全依赖于线程执行**，**连接池中的连接可以在不同线程单位之间来回切换调度工作**，所以是两个不同维度的概念。
>
> <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池与线程池的概念区分.png" style="zoom:50%;" />
>
> 所以，要真正理解连接池大小的调优，必须理解线程是如何工作的。
>
> > [!NOTE]
> >
> > **连接池大小的调优：**
> >
> > ​	**连接池的大小**本质上是“**CPU核心数 + 磁盘/网络IO等待时间**”的函数。如果设置成1000，而CPU只有8核，**大量连接**会在**等待锁和上下文切换**中**空转**，性能反而急剧下降。
> >
> > 1. **看 CPU 低，负载高**：说明线程在大量等待 I/O（连接池连接不够用）。此时**扩大连接池**，或优化 SQL 执行速度。
> > 2. **看 CPU 高，吞吐低**：说明线程池过大，上下文切换太频繁。此时**缩小线程池**，让 CPU 专心干计算活。
> > 3. **看 连接池活跃数 = maxActive 且持续满**：说明数据库扛不住了，**不要再扩连接池**，反而要开启限流（让部分请求直接返回“系统繁忙”）。

# 核心操作

## 基本概念

> [!IMPORTANT]
>
> 在 SQLModel（底层的 SQLAlchemy）中，**连接池不是一个独立的组件，而是直接内置在 Engine（引擎对象）内部的**。

当**调用 `create_engine()`、`create_async_engine()` 创建数据库引擎**时，SQLAlchemy 在背后会**默默自动创建一个 “连接池”**：

- **`create_engine()`、`create_async_engine()`** 是**接口**：负责**告诉程序怎么连接数据库**（用户名、密码、地址）

- **连接池是 “管家”**：负责**初始化创建并管理一些预设配置好的数据库连接。**

  - **`conn=engine.connect()`**：每**当程序需要请求操作数据库数据**时，**从 “连接池” 中拿取一个 “空闲” 连接进行使用**
- **`conn.close()`**：当前连接**用完**了再**手动归还给 “连接池”**，**重置**为 **“空闲” 状态**，给下一个请求**复用**；
  

而不是频繁的 “创建、连接” 数据库，这样会造成非常庞大的网络通信 I/O 资源浪费。

<img src="media/连接池操作机制.png" style="zoom:60%;" />

```python
from sqlmodel import create_engine
from sqlalchemy.ext.asyncio import create_async_engine

# 默认情况下，SQLAlchemy 已经为你配好了一个大小为 5 的连接池
engine = create_engine(url="postgresql://user:pass@localhost/dbname")

engine = create_async_engine(url="postgresql://user:pass@localhost/dbname")

# 从 “连接池” 中获取一个连接
conn = engine.connect()

# 将当前连接归还给 “连接池”
conn.close()
```

## 核心配置参数

- **合理配置连接池**可以**显著提升高并发场景下的应用性能**，避免频繁创建和销毁数据库连接带来的开销。

SQLAlchemy 提供了多种连接池实现，最常用的是 **`QueuePool`（基于队列的连接池）**。

在使用 SQLAlchemy 的 **`create_engine` 、`create_async_engine` 创建数据库引擎函数**时，它提供了如下**核心参数**，用于**调整与配置 “连接池” 的行为**：

```python
def create_async_engine(
	pool_size: int = ..., 		 # 连接池初始大小（常驻连接数）。默认为 5
    max_overflow: int = ...,	 # 当连接数占满时，允许额外临时创建的连接数。pool_size + max_overflow = 最大并发连接数
    pool_timeout: float = ...,	 # 当连接数占满时，后续排队请求最大等待时长
    pool_recycle: int = ...,	 # “空闲” 连接最大自动回收时间（秒），避免成为一个 死连接
    pool_pre_ping: bool = ...,   # 是否开启心跳检测（探活机制）；True：连接池的 “空闲” 连接会定时发送一条SQL语句，保持活跃态
)
```

> [!IMPORTANT]
>
> 在 SQLModel 中，连接池的类型通常由连接的**数据库驱动**自动决定：
>
> - **现代化数据库（PostgreSQL, MySQL 等）**：
>
>   ​	默认采用 **`QueuePool` （基于队列的连接池）**。如果不传任何参数，**SQLAlchemy 默认的 `pool_size` 通常是 5，`max_overflow` 是 10**。这意味着**后端应用最大支持 5 + 10 = 15 个并发数据库连接**。
>
> - **SQLite 数据库：**
>
>   - 如果是 **SQLite 内存数据库**（`:memory:`），默认使用 `StaticPool`（单连接池），因为内存数据库在连接断开时数据会全部丢失，必须维持同一个连接。
>   - 如果是 **SQLite 文件数据库**，默认使用 `NullPool`（即不使用连接池，每次都新建和销毁），因为 SQLite 是本地文件，建连开销极小，且其本身的锁机制不适合并发多连接写入。

### `pool_size` 连接池大小

核心定义：连接池中**始终保持**的**常驻连接数**。即使这些**连接处于 “空闲’ 状态**，也**不会被释放**。

默认值：**5** 个

核心机制：**每个请求都会被分配一个 “空闲” 连接使用**，**用完之后就会归还给 “连接池”**，**重新转为 “空闲状态”**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-pool_size 常驻连接数.png" style="zoom:50%;" />

****

### `max_overflow` 临时创建连接数

核心定义：当**常规的并发请求数超过了 `pool_size` 预设常驻连接数**时，**允许**连接池**额外临时创建的最大连接数，用完之后会被销毁**。

默认值：**10 **个

核心机制：**动态扩容**。

****

#### 最大并发连接数

- **最大并发连接总数 = `pool_size` 预设常驻连接数 + `max_overflow` 临时创建的最大连接数**

核心概念：当**超过这个 最大并发连接总数** 时，**后续的并发请求**会进入**阻塞态排队等待**，而**如果一直没有新的 “空闲” 连接出来**，**超过了 `pool_timeout` 参数预设**的**最大等待时长**，则会直接**抛出超时异常**。

> [!NOTE]
>
> 举例：
>
> 当面对**高并发**场景下，流量突增时，连接池会**根据 `max_overflow` 自动创建一定数量的临时连接给多出来的并发请求使用**，这时候 **“连接池” 内的可用连接总数 为 `pool_size` + `max_overflow`**，以**动态扩容**的形式**应对流量突增**。
>
> *例如：`pool_size` = 5，`max_overflow` = 10，那么该 “连接池” 的最大并发连接总数为 15 个*
>
> 而如果**请求数量过大**，已经**超过了 “连接池” 的 最大并发连接总数（ `pool_size` + `max_overflow`）**，后续的**请求将会排队等待**，如果某一个**请求的排队等待时间过长，超过了 `pool_timeout` （通常为 30 秒）**，则会**抛出超时异常**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-max_overflow 临时创建连接数.png" style="zoom:55%;" />

****

### `pool_timeout` 阻塞请求最大等待时长

核心定义：当**连接池用尽且超过了 `pool_size` + `max_overflow` 最大并发连接数**时，**后续**新来的**请求会排队等待 “空闲” 连接出来**；**`pool_timeout` 参数**决定了**每一个排队请求的最大可等待时长（秒）**，一旦**超过了这个时长**，则会**直接抛出超时异常**（避免前端无休止地卡死等待）。

默认值：**30 秒**

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-pool_timeout 请求最大可等待时长.png" style="zoom:55%;" />

****

### `pool_recycle` 连接自动回收时长

核心定义：数据库的每个**连接**都维护着**一个 `wait_timeout`（最大等待时长）**，即**当 “空闲” 连接太久都没有使用时会被数据库单侧断开**，变成一个**死连接**。

核心概念：为了**避免一个 “空闲” 连接因长期未被使用**，而**被数据库服务器单方面主动断开**，导致变成一个 **死连接**，需要**为每一个连接**都**设置一个 `pool_recycle` 自动回收时长**，当**超过了这个时长的 “空闲” 连接**会被 “连接池” **自动回收销毁**，并**重新建立一个连接**（刷新复活时长）。

- 核心：**在数据库断开前，主动回收 “空闲” 连接**

默认值：**-1，即不回收**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-pool_recycle 连接自动回收时长.png" style="zoom:60%;" />

> 对于 MySQL 等默认会自动断开长期空闲连接的数据库，建议设置此参数（如 `pool_recycle=3600`）以避免“连接已死”的错误。

****

### `pool_pre_ping` 心跳检测-探活机制

核心定义：为了**保持** “连接池” 中**每个连接都处于 “活跃态”**，能随时取用，连接池会**定时发送**一个 **“心跳检测” 信号量（如 `SELECT 1`）来维持连接活跃**，防止业务拿到 “断开的死连接”。

核心概念：如果**设置为 `True`**；每次**请求从 “连接池” 获取连接**时，都会**先发送一条类似 `SELECT 1` 的 SQL 语句测试（Ping）**该**连接是否还活着**；若**连接失效**，则连接池会**重新建立一个连接给请求使用**。虽然会有微小的性能开销，但是能**极大地提高稳定性**。

默认值：**False**

关键点：**保证业务 SQL 每次都有 “活连接” 可用**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/连接池-pool_pre_ping 心跳检测-探活机制.png" style="zoom:50%;" />

****

## 连接池操作

> [!IMPORTANT]
>
> 在 SQLModel（底层的 SQLAlchemy）中，**连接池不是一个独立的组件，而是直接内置在 Engine（引擎对象）内部的**。

​	**整个 “连接池”** 的操作都是**基于一个 `engine` 数据库引擎之上**的，当程序**申请操作数据库数据**时，都会**分配一个 “空闲” 连接给程序使用，用完了再归还。**

<img src="media/连接池操作机制.png" style="zoom:60%;" />

#### `engine.pool` 连接池对象

- SQLAlchemy 的 **`Engine` 数据库引擎对象**内部维护着一个 **`pool` 连接池对象（基于 Queue 队列）**，以此实现**监控连接池**

##### 核心属性

| 属性名                  | 作用                                                         |            |
| ----------------------- | ------------------------------------------------------------ | ---------- |
| **`_is_asyncio`**       | 是否是异步连接                                               | True\False |
| **`_pre_ping`**         | 是否开启了心跳检测                                           | True\False |
| **`_recycle`**          | 连接自动回收时间                                             | 3600       |
| ...                     |                                                              |            |
| **`pool.size()`**       | **当前连接池大小**                                           |            |
| **`pool.checkedout()`** | **返回当前正在被使用（借出）的连接数。当一个 `Session` 打开或调用 `engine.connect()` 时，这个值加 1；关闭时减 1。** |            |
| **`pool.checkedin()`**  | 当前连接池内的 **“空闲” 连接数**                             |            |
| **`pool.overflow()`**   | 返回当前**额外溢出**的连接数。<br />只有当 `checkedout` 超过了 `size()`，并且 `max_overflow > 0` 时，这个值才会大于 0。 |            |

```python
from sqlalchemy.ext.asyncio import create_async_engine

# 数据库连接引擎
engine = create_async_engine(
    url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
    echo=True,
    future=True,

    # 连接池配置
    pool_size=20,  # 连接池大小，常驻连接数
    max_overflow=10,  # 当连接池中没有可用连接时，最多可以临时创建的连接数
    pool_timeout=30,  # 当连接池中没有可用连接时，请求等待连接可用的超时时间，单位秒
    pool_recycle=3600,  # 连接自动回收时长，单位秒（一小时）
    # 为避免连接池中的 “空闲” 连接太久未被使用而被数据库侧断开，变成一个死连接，每 30s 就主动回收销毁它，并重新创建一个新的 “空闲” 连接
    pool_pre_ping=True,  # 每次从连接池中取出连接时，都会执行一次 ping 操作（心跳检测），确认连接是否可用
)


# 核心属性（查看 engine 数据库引擎中的连接池状态）
# <sqlalchemy.pool.impl.AsyncAdaptedQueuePool object at 0x000001146F48C980>
print(engine.pool)  # 连接池对象 （基于 Queue 队列建立的 Pool 连接池对象）


# 配置相关
print(engine.pool._is_asyncio)  # True
print(engine.pool._pre_ping)  # True
print(engine.pool._recycle)  # 3600


# 获取连接池状态
def print_pool_status():
    pool = engine.pool
    print(f"池内大小 (pool_size): {pool.size()}")
    print(f"当前已打开的连接总数: {pool.checkedout() + pool.checkedin()}")
    print(f"当前[被借出/正在使用]的连接数: {pool.checkedout()}")
    print(f"当前[闲置/在池中]的连接数: {pool.checkedin()}")
    print(
        f"当前[溢出]的连接数: {max(0, pool.checkedout() + pool.checkedin() - pool.size())}")
```

### 连接周期

**"连接池" 与后端应用程序**是 **“一对多”** 关系，**一个 “连接池” 可以应对多个请求**，在代码层面，连接池通常使用了**代理模式**。

每个**请求操作周期**中无非就是两个端点操作：

- **租借**：当**请求申请操作数据库数据**时，**从 “连接池“ 中获取一个 “空闲” 连接**
- **归还**：当前请求**操作完数据库数据**之后，**归还并主动断开当前连接**，将其**归还到 “连接池” 中，重置为 “空闲状态”**，供下一个请求**复用**

<img src="media/连接池-连接周期.png" style="zoom:50%;" />

#### `connect()` 获取一个“空闲”连接（租借）

核心作用：**从 `engine` 数据库引擎的 `pool` 连接池中**获取一个**持久的、未开启事务的 “空闲” 连接**。返回的是一个**经过封装的连接代理对象 `Connection`**。

核心特点：

- **手动控制**：默认情况下，它处于**“自动提交（Autocommit）”**模式（取决于数据库驱动）。如果**需要事务**，必须**手动调用 `connection.begin()`**
- **需要显式关闭**：使用完后**必须关闭/重置连接（最好用 `with`）**，否则**连接无法释放回连接池**，会导致**连接泄漏**
- **适用场景**：执行简单的 `SELECT` 查询，或者需要**完全手动、精细化地控制事务的提交和回滚**时

> [!IMPORTANT]
>
> 在 `SQLModel`（以及它底层的 `SQLAlchemy`）中，`engine.connect()` 用于建立一个**底层的、直接的数据库连接**。
>
> 虽然在日常的 CRUD 操作中，更常用 `Session(engine)` 来管理事务和模型对象，但 `engine.connect()` 在处理**原生 SQL 查询、高并发性能优化或特定的数据库管理任务（存储过程、函数....）**时非常有用。

```python
async def check_connection1():
    connection = await engine.connect()
    
    # 借出一个连接，返回一个 AsyncConnection 异步连接代理对象
    print(connection)  # <sqlalchemy.ext.asyncio.engine.AsyncConnection object at 0x0000025A4DB65590>
    
    await connection.close() # 关闭、归还当前连接
```

##### 隐式事务机制

> [!IMPORTANT]
>
> **隐式事务机制**：
>
> - **`engine.connect()` **是**连接级别**的**默认事务行为**：
>
>   **为了保持一致性**，它会在**第一个 `execute()` 执行后**会**默认自动开启一个事务（向数据库发送一个 `BEGIN;` 指令）**。
>
>   关键点：
>
>   - 如果**未显式 `commit` 提交**，则**自动发送一个 `ROLLBACK;` 回滚指令**
>   - 如果**显式 `commit` 提交**，则**自动发送一个 `COMMIT;` 提交指令**
>
>   之后，**自动调用 `close()` 关闭当前事务，并断开/归还当前连接**。
>
> ```python
> async def test():
>     async with engine.connect() as connection: # 从 “连接池” 中获取一个连接
>         # 在这里还没有任何操作，所以不会开启事务
>         ...
> 
>         # 直到第一条 execute() 执行，与数据库进行通信时，才会临时开启事务
>         await connection.execute('SELECT * FROM users;') # 延迟自动发送发送一条 BEGIN; 指令，开启一个事务
> 		# 实际网络交互：
>         # 1. 发送 BEGIN;
>         # 2. 发送 SELECT * FROM users;
>         # 3. 接收结果集
>         ...
> 
>         # 显式提交，关闭事务
>         await connection.commit()  # 发送 COMMIT;
>         # 如果未显式提交，则在连接关闭时自动 ROLLBACK; 回滚，关闭当前事务，并断开/归还连接
> 
>     # 离开 async with 代码块 会隐式自动调用 close() 方法...
> ```

###### 示例

- **未显式 `commit()` 提交，则自动 `ROLLBACK;` 回滚**：

  ```python
  async def execute_test():
      async with engine.connect() as conn:
          result = await conn.execute(text("select * from session_test"))
          print(result.all())
          
          # 没有任何操作
      
      # 离开 with 代码块时，自动调用 close，并发送 ROLLBAK; 回滚指令，所有该事务的操作失效
          
  '''
  2026-07-04 22:24:44,395 INFO sqlalchemy.engine.Engine BEGIN (implicit) 		<--- 开启了一个事务
  2026-07-04 22:24:44,395 INFO sqlalchemy.engine.Engine select * from session_test
  2026-07-04 22:24:44,395 INFO sqlalchemy.engine.Engine [generated in 0.00022s] ()
  [(1, 'test')]
  2026-07-04 22:24:44,401 INFO sqlalchemy.engine.Engine ROLLBACK				<--- 没有 commit，则回滚，操作失效		
  '''
  ```

- **显式 `commit()` 提交，发送 `COMMIT;` 指令**：

  ```python
  async def execute_test():
      async with engine.connect() as conn:
          result = await conn.execute(text("select * from session_test"))
          print(result.all())
          
          await conn.commit() # 显式 commit 提交，所有该事务的操作生效
          
      # 离开 with 代码块时，自动调用 close，释放连接归还给连接池中
          
  '''
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine BEGIN (implicit)  <--- 开启了一个事务
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine INSERT INTO public.session_test (name) VALUES ('test2')
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine [generated in 0.00035s] ()
  2026-07-05 00:45:21,518 INFO sqlalchemy.engine.Engine COMMIT	<--- 显式 commit
  '''
  ```

##### 与 `Session(engine)` 的区别

| **特性**     | **engine.connect() (连接)**                            | **Session(engine) (会话)**                        |
| ------------ | ------------------------------------------------------ | ------------------------------------------------- |
| **抽象层级** | **底层 (Low-level)**                                   | **高层 (High-level)**                             |
| **主要用途** | 执行**原生 SQL、DDL** 操作、**性能要求极高**的批量操作 | **对象的 CRUD、ORM 模型映射**、追踪对象状态       |
| **返回值**   | 返回原始的**数据行 (Row objects)**                     | 返回 SQLModel 的**模型实例对象 (Instances)**      |
| **事务管理** | 默认**自动管理生命周期，使用 `session.commit()`**      | 默认**自动管理生命周期，使用 `session.commit()`** |

#### `close()` 重置/关闭当前连接（归还）

核心定义：当**调用 `connection.close()`** 时，它并不是真的关闭底层网络连接，而是**重写了 `close` 方法**，默默地**把这个连接的标记改为“空闲”，并放回 ”连接池“中的 Queue 队列里**。

> [!IMPORTANT]
>
> 关键点：为防止遗忘、意外出错导致连接迟迟未归还，必须**使用 `try...finally` 代码块来保证释放/归还当前连接**。

```python
async def check_connection():
    try:
        connection = await engine.connect() # 借出一个连接，返回一个 AsyncConnection 异步连接代理对象
        
        # ...业务逻辑
    finally:
        await connection.close()	# 始终保持归还连接

if __name__ == '__main__':
    import asyncio
    asyncio.run(print_pool_status())
    '''
    池内大小 (pool_size): 20
    当前已打开的连接总数: 0
    当前[被借出/正在使用]的连接数: 0
    当前[闲置/在池中]的连接数: 0
    当前[溢出]的连接数: 0
    '''
    asyncio.run(check_connection())  # 从连接池中，借出一个连接
    asyncio.run(print_pool_status())
    '''
    池内大小 (pool_size): 20
    当前已打开的连接总数: 1
    当前[被借出/正在使用]的连接数: 0
    当前[闲置/在池中]的连接数: 1
    当前[溢出]的连接数: 0
    '''
```

##### 使用 `async with` 代码块

​	由于 `try...finally` 比较繁琐，可以使用 **`async with` 代码块来代替**，它会**自动开启一个连接，并在离开 `async with` 代码块时自动释放/归还当前连接**。

```python
async def check_connection():
    async with engine.connect() as conn:
        ...
    
    # 离开 with 代码块时，自动释放 conn 连接，归还到连接池中
```

#### 手动开启一个事务

- 在**底层的 `engine.connect()` 连接池操作**中，如果想要**显式控制事务**，可以通过 **`begin()` 来实现**，之后便需要**手动提交、回滚**

##### 核心机制

```css
[ BEGIN 开启事务 ]
       │
       ▼
[ 执行多条 SQL 更新 ] ──(流式流转)──► 1. WAL 日志一条条、分批流入内存，并流式刷入硬盘。
       │                            2. 行记录打上当前 TRX_ID 和 ROLL_PTR 指针。
       │                            3. Undo Log 生成反向操作，写入回滚缓冲区。
       ▼
[ 执行 COMMIT 扫尾 ]
       │
       ├─► 1. 强制刷盘：把最后的 COMMIT 标记和残余 WAL 强行 fsync 进硬盘。
       ├─► 2. 状态变更：事务状态从 Active 变为 Committed，从全局活跃事务名单中剔除。
       └─► 3. 标记 Undo：将该事务的 Undo Log 标记为“可清理”，但【不立刻物理删除】。
       │
       ▼
[ 客户端收到成功响应 ]（此时事务真正结束，数据具备持久性，且不可被 ROLLBACK）
       │
       ▼
[ 后台 Purge 线程异步扫尾 ] ──► 当所有慢事务都离开后，彻底物理删除 Undo Log，释放磁盘空间。
```

<img src="media/事务的生命周期-开启事务.png" style="zoom:50%;" />

##### `conn.begin()` 开启

​	核心作用：**手动开启一个事务**，当前**事务状态为 “活跃态”**，**后续的所有操作**都会被视为一个 **“组”**，直到**遇到 `commit` 提交 或 `rollback()` 回滚**才会**关闭此事务，并修改事务状态为 “终止态”**。

​	核心机制：在 **`conn.begin()` 开启事务之后**，**所有的 `execute()` SQL 操作**都会**缓步流式发送给数据库服务器去执行**，直到**遇到 `commit` 提交 “确认指令”** 进行**扫尾工作**。

> [!NOTE]
>
> 注意：必须**手动写 `try ... except ... finally` 代码块**，以防止事务长期未提交、回滚。

```python
async def create_transaction():
    connection = await engine.connect()
    transaction = await connection.begin()

    try:
        ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用
        # 也可以在这里写 commit() 提交 或 rollback() 回滚，取决于业务逻辑
    except Exception:
        await transaction.rollback()
    finally:
        await transaction.commit()
        await connection.close()

'''
2026-07-05 14:19:22,898 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2026-07-05 14:19:22,898 INFO sqlalchemy.engine.Engine COMMIT
'''
```

- 核心要点：**就算没有任何操作，transaction 事务对象也会发送 BEGIN; COMMIT; 指令**。

###### 使用 `async with` 代码块

- 使用 `async with` 代码块，**不需要写 `try...except ... finally` 了。**

核心作用：**离开 `async with` 代码块**时，如果**正常**，则**自动 `commit` 提交**，反之如果**报错**，则**自动 `rollback` 回滚**。

```python
async def with_transaction():
    async with engine.connect() as connection:
        async with connection.begin():
            ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用

    # 离开 with 语句块，正常的话自动执行 commit() 提交 ，若报错则自动执行 rollback() 回滚
```

##### `conn.commit()` 提交

> [!IMPORTANT]
>
> 核心机制：在 **`commit()` 被调用之前**，**所有的数据改动**其实就已经在**缓步 “流式”写入数据库**了（包括写入 WAL 等底层日志）；而 **`commit()` 的核心作用**，是**向数据库服务器发送一个“最终确认”的指令**，并**便会把对应的 `Undo Log` 回滚日志表记录标记为可清理状态，使当前事务脱离全局活跃事务（“活跃态” → “终止态”），使事务不可再 `rollback` 回滚**。
>
> <img src="media/事务的生命周期-COMMIT提交结束事务.png" style="zoom:50%;" />

核心要点：在 **`begin()` 开启的事务**中，**每一次 `session.add()` 或 `execute()` 执行后**，都会**默认自动执行一次 `flush()` 刷新动作**，将**当前的 SQL 操作发送给数据库服务器去执行**，以达到**缓步流式写入数据库**的效果。

- **`commit()` 另一层作用：关闭当前事务，将事务状态设为 “终止态”**

```python
async def with_transaction():	
    async with engine.connect() as connection:
        async with connection.begin():
			...
            await execute(...) 
            # 之后，执行一次 flush() 刷新动作，将 execute() 生成的 SQL 指令实时发送给数据库服务器去执行
            ...
            
            await connection.commit() 
            # 发送确认提交指令，进行扫尾工作，并关闭事务，将事务状态设为 “终止态”
            # 服务器执行 COMMIT; 完毕，更新记录生效，释放数据库行级锁，其他人可以看到此事务更新的行记录了
            
            # ... 后续若还有其他操作，则会报错，因为事务已经关闭了
```

> [!NOTE]
>
> `echo=True` 日志拆解：
>
> ```css
> 2026-07-03 22:23:57,067 INFO sqlalchemy.engine.Engine select pg_catalog.version()
> 2026-07-03 22:23:57,067 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,070 INFO sqlalchemy.engine.Engine select current_schema()
> 2026-07-03 22:23:57,070 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,072 INFO sqlalchemy.engine.Engine show standard_conforming_strings
> 2026-07-03 22:23:57,072 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,073 INFO sqlalchemy.engine.Engine BEGIN (implicit)
> 2026-07-03 22:23:57,074 INFO sqlalchemy.engine.Engine INSERT INTO public.hero (name, age, is_active) VALUES ($1, $2, $3)
> 2026-07-03 22:23:57,074 INFO sqlalchemy.engine.Engine [generated in 0.00016s] ('Jack', 18, True)
> 2026-07-03 22:23:57,078 INFO sqlalchemy.engine.Engine COMMIT
> ```
>
> 以上这些指令，其实都是在于 数据库服务器 进行通信（默认的 `flush()` 刷新动作），以 `0.00016s` 的速度进行**流式写入**。

###### 流式写入与 `flush` 刷新

> **`flush()` 刷新**：将**当前执行的 `session.add(hero)` 或者 `execute(update_stmt)` 数据改动操作**，先**提前发送给数据库执行**。

在 SQLModel 中，当**执行 `session.add(hero)` 或者执行 `execute(update_stmt)` 时**，通常会**隐式触发执行**一个叫做 **`flush()`（刷新）** 的动作（或者**在 `commit()` 被调用的瞬间先自动隐式触发 `flush`**）：

1. **SQL 立即发送**：SQLModel 会把这些增删改的 SQL 语句**立刻**通过网络发送给数据库服务器。
2. **服务器流式处理**：数据库服务器收到这些 SQL 后，并不会等最后的 `commit` 才会动。它会**立刻**开始干活：
   - 在内存（Buffer Pool）中修改数据页。
   - **缓步流式地将这些变更写入 WAL（Write-Ahead Logging，预写日志）中**。
   - 对受影响的行加上**数据库行级/表级锁（Locks）**，防止其他连接修改它们。

**此时的状态：** **数据已经写入**了服务器的**临时缓冲区和 WAL（预写日志） 中**，但这些更改被标记为 **“未提交 (Uncommitted)”**。对其他并发的数据库连接来说，这些数据通常是不可见的（取决于**事务隔离级别**）。

在最后，执行 `COMMIT;` 成功之后，**其他人开启的事务便可以看到更新之后的记录**了。

<img src="media/流式写入与flush 刷新.png" style="zoom:60%;" />

> [!NOTE]
>
> 当在 Python 中执行到 `commit()` 提交时，Python 只是向数据库服务器发送了一个 `COMMIT;` 的指令。
>
> 由于绝大部分脏数据、索引更新和 WAL 日志在之前的 `session.add()` 或 `execute()` 步骤中已经“缓步流式”地写入或准备好了，数据库服务器在收到 `COMMIT;` 指令时，只需要做一件非常快的事情：
>
> 1. **WAL 强刷盘（fsync）**：确保该事务在 WAL 中的最后一条 `COMMIT` 记录被真正安全地刷入磁盘（这一步是保证 ACID 中“持久性”的关键）。
> 2. **释放锁**：把之前占用的行级锁、表级锁全部释放掉，让其他连接可以访问。
>
> > [!WARNING]
> >
> > **为什么不一起打包发送？**
> >
> > 如果把所有数据憋到最后 `commit()` 时一并发送，会导致严重的性能和架构问题：
> >
> > - **内存撑爆**：如果一个事务要插入 100 万条数据，全部憋在内存里，Python 的内存或数据库的接收缓冲区会直接溢出
> > - **无法获取自增 ID**：如果不在中途把数据发给数据库（Flush），无法在 `commit` 之前拿到数据库生成的自增主键 `id`（例如 `hero.id`），这会导致你无法编写依赖该 ID 的外键关联逻辑。

###### 示例

- 自动提交：

  ```python
  async def with_transaction3():
      async with engine.connect() as connection:
          async with connection.begin():
              statement = text(
                  "INSERT INTO public.hero (name, age, is_active) VALUES (:name, :age, :is_active)"
              )
              await connection.execute(statement, {"name": "Jack", "age": 18, "is_active": True})
              # 隐式默认执行一次 flush() 刷新操作，缓步流式写入数据库中更新
              # 并添加一份 delete 反向 SQL 操作到 UndoLog 回滚日志表中，以便在事务回滚时，可以反向执行一次 delete 操作，把刚才插入的数据删除掉
  
              # 当前事务会自动提交（发送 COMMIT; 指令给数据库服务器）
  ```

- 手动提交：

  ```python
  async def with_transaction4():
      async with engine.connect() as connection:
          async with connection.begin():
              statement = text(
                  "INSERT INTO public.hero (name, age, is_active) VALUES (:name, :age, :is_active)"
              )
              await connection.execute(statement, {"name": "Jack", "age": 18, "is_active": True})
              # 隐式默认执行一次 flush() 刷新操作，缓步流式写入数据库中更新
              # 并添加一份 delete 反向 SQL 操作到 UndoLog 回滚日志表中，以便在事务回滚时，可以反向执行一次 delete 操作，把刚才插入的数据删除掉
  
              await connection.commit()
              # 手动提交，发送 COMMIT; 指令给数据库服务器，并关闭当前事务，前面的操作生效
  
              # 后续再有任何操作，将会报错
  
          # 继续之后的操作
  ```

##### `conn.rollback()` 回滚

> [!IMPORTANT]
>
> 核心机制：在数据库中，存在有一个 **`Undo Log` 回滚日志表**，当**使用 `session.add()` 或 `execute()` 发送 SQL 指令给数据库服务器**时，都会把**每条 SQL 更新指令的反向 SQL 操作**以及**对应的行记录、事务 ID 都存一份到 `Undo Log` 回滚日志表中**。
>
> 而 **`rollback()`** 的**真实作用**是**向数据库发送一条 `ROLLBACK;` 指令**，让数据库**根据 `Undo Log` 回滚日志表中的更新记录进行回溯到事务更新之前的原始版本记录**。
>
> 而一旦 `commit` 提交之后，**便会把对应的 `Undo Log` 回滚日志表记录标记为可清理状态，使当前事务脱离全局活跃事务（“活跃态” → “终止态”），使事务不可再 `rollback` 回滚**。
>
> ![](media/数据库事务与UndoLog 机制.png)

核心功能：**向数据库服务器发送一次 `ROLLBACK;` 指令**，将**当前事务中所有更新操作回溯到更新之前的原始版本记录**，同时**关闭当前事务**，将**当前事务状态设为 “终止态”**。

```python
async def with_transaction():	
    async with engine.connect() as connection:
        async with connection.begin():
			...
            await execute(...) 
            # 之后，执行一次 flush() 刷新动作，将 execute() 生成的 SQL 指令实时发送给数据库服务器去执行
            ...
            
            await connection.rollback() 
            # 之前的所有操作都失效
            # 发送回滚指令，将之前的所有更新 SQL 操作都回溯到原始版本记录，并关闭当前事务（事务状态为 “终止态”）
            
            # ... 后续若还有其他操作，则会报错，因为事务已经关闭了
```

> [!NOTE]
>
> `echo=True` 日志拆解：
>
> ```css
> 2026-07-03 22:23:57,067 INFO sqlalchemy.engine.Engine select pg_catalog.version()
> 2026-07-03 22:23:57,067 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,070 INFO sqlalchemy.engine.Engine select current_schema()
> 2026-07-03 22:23:57,070 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,072 INFO sqlalchemy.engine.Engine show standard_conforming_strings
> 2026-07-03 22:23:57,072 INFO sqlalchemy.engine.Engine [raw sql] ()
> 2026-07-03 22:23:57,073 INFO sqlalchemy.engine.Engine BEGIN (implicit)
> 2026-07-03 22:23:57,074 INFO sqlalchemy.engine.Engine INSERT INTO public.hero (name, age, is_active) VALUES ($1, $2, $3)
> 2026-07-03 22:23:57,074 INFO sqlalchemy.engine.Engine [generated in 0.00016s] ('Jack', 18, True)
> 2026-07-03 22:23:57,078 INFO sqlalchemy.engine.Engine ROLLBACK
> ```
>
> 以上这些指令，其实都是在于 数据库服务器 进行通信（默认的 `flush()` 刷新动作），以 `0.00016s` 的速度进行**流式写入**。

###### 示例

- 发生错误时，自动回滚：

  ```python
  async def with_transaction():
      async with engine.connect() as connection:
          async with connection.begin():
              statement = text(
                  "INSERT INTO public.hero (name, age, is_active) VALUES (:name, :age, :is_active)"
              )
              await connection.execute(statement, {"name": "Jack", "age": 18, "is_active": True})
              # 隐式默认执行一次 flush() 刷新操作，缓步流式写入数据库中更新
              # 并添加一份 delete 反向 SQL 操作到 UndoLog 回滚日志表中，以便在事务回滚时，可以反向执行一次 delete 操作，把刚才插入的数据删除掉
  
              a = 10 / 0
              # 这里有一个 ZeroDivisionError: 异常，当前事务会自动回滚（发送 ROLLBACK; 指令给数据库服务器）
  ```

- 手动回滚：

  ```python
  async def with_transaction2():
      async with engine.connect() as connection:
          async with connection.begin():
              statement = text(
                  "INSERT INTO public.hero (name, age, is_active) VALUES (:name, :age, :is_active)"
              )
              await connection.execute(statement, {"name": "Jack", "age": 18, "is_active": True})
              # 隐式默认执行一次 flush() 刷新操作，缓步流式写入数据库中更新
              # 并添加一份 delete 反向 SQL 操作到 UndoLog 回滚日志表中，以便在事务回滚时，可以反向执行一次 delete 操作，把刚才插入的数据删除掉
  
              await connection.rollback()
              # 手动回滚，发送 ROLLBACK; 指令给数据库服务器，并关闭当前事务，前面的操作失效
  
          # 继续之后的操作
  ```

### `dispose()` 销毁连接池

在 SQLModel（以及它底层的 SQLAlchemy）中，`engine.dispose()` 主要用于**销毁并重建连接池（Connection Pool）**。它通常**不需要**在每次请求、每次查询或常规的脚本结束时调用。

核心作用：**手动强制关闭所有连接并重建连接池**。正在被借出的连接在归还时也会被直接关闭，而不是放回池中。

#### 应用场景

##### 多进程（Multiprocessing）环境

如果在 Python 中使用了 `multiprocessing` 模块（或者像 Celery 这样的多进程任务队列），**子进程不能共享父进程创建的数据库连接池**。

- **原因**：Fork 出来的子进程会复制父进程的 TCP 连接，导致多个进程同时向同一个数据库连接发送数据，从而引发数据错乱。
- **做法**：在子进程刚启动时，立即调用 `engine.dispose(close=False)`，这样子进程在第一次需要访问数据库时，会创建属于自己的全新连接池。

```python
from multiprocessing import Process
from sqlmodel import create_engine

engine = create_engine("postgresql://...")

def worker_task():
    # 核心：在子进程中重置连接池
    engine.dispose(close=False) 
    # 之后安全地进行数据库操作...

if __name__ == "__main__":
    p = Process(target=worker_task)
    p.start()
    p.join()
```

##### 重启或关闭后台服务

在 FastAPI 或其他长连接服务关闭时，优雅地释放数据库连接是一个好习惯。

- 做法：在 FastAPI 的 **`lifespan` 生命周期钩子函数中，`yield` 后面编写 `engine.dispose()`**；确保**在服务关闭**时，**所有跟数据库的连接都被干净的关闭**，而不是让操作系统去强行断开

```python
from fastapi import FastAPI
from sqlalchemy.ext.asyncio import create_async_engine

engine = None

async def init_db():
    global engine
    engine = create_async_engine(
        url="postgresql+asyncpg://xxx:xxx@localhost:5432/sqlmodel_test",
        echo=True,
        future=True
    )

async def close_db():
    global engine
    await engine.dispose()

async def lifespan(app: FastAPI):
    # 开启数据库连接池
    await init_db()

    yield

    # 手动关闭数据库连接池
    await close_db()

app = FastAPI(lifespan=lifespan)
```



# 最佳配置实践

- 合理配置和管理数据库连接池不仅是提高性能的利器，如果配置不当，也极容易引发死锁、连接爆满或超时报错。

连接池的合理配置分为如下步骤：

## 核心参数的调优公式

数据库处理连接需要消耗高昂的内存和 CPU 线程切换开销。所以**连接池的最大并发连接数应该与 CPU 核心数密切相关**。

PostgreSQL 官方曾给出一个著名的经验公式作为参考起点：
$$
最大连接数【Max Connections】 = ((Core【CPU 核心数】 * 2) + 磁盘并发吞吐能力【Effective Spindle Count】)
$$

- **Core：服务器的 CPU 核心数**
- **Effective Spindle Count：磁盘并发吞吐能力**（SSD 通常计为 1，但实际上通常会被设为 32、64、128）

> 举例：一个 Linux 服务器的 CPU 核心为 8，SSD 通常会忽略默认的 1 计数，而是设为32、64、128...
>
> 那么，放置在该 Linux 服务器上的数据库最大连接数应该为：
>
> - (8 * 2) + 32 = 48
>
> 但这**其实是“意味着这台服务器在“高负载并发查询”时，同时有48个进程在干活是最舒服的，效率最高**，而**不是“数据库能承受的最大客户端连接数”。**
>
> > 真实的生产调优，通常不会把算出的48直接填进去，而是分三步操作：
> >
> > **第一步（算）：只用于计算“活跃工作线程”**
> > 这个48（或接近它的数字），不会用在 `max_connections` 上，而是会用在**连接池（如 PgBouncer、HikariCP）的内部设置**里，控制**同时正在执行SQL的活跃连接数**（比如设为48）。
> >
> > **第二步（设）：给“最大连接数”留足余地**
> > 通常会把`max_connections`设为**这个计算值的 3 到 5 倍**，用于容纳“空闲连接”和“突发流量”。
> >
> > - 上面的例子中，建议设为：**`48 * 3 = 144`** 或 **`48 * 5 = 240`**。
> > - 这样，即使连接池里有一半连接空闲，后台备份占用了几个，`max_connections` 也不会轻易爆满。
> >
> > **第三步（限）：用连接池做“闸门”**
> > 在应用端的连接池（比如Java的HikariCP）配置里，把`maximumPoolSize`**严格限制在48左右**。
> >
> > - **结论**：数据库的`max_connections`设得很大（比如200），但应用只允许同时往里放48个“真干活”的连接。这样一来，既保护了数据库CPU不崩溃，又留出了连接数余量。

### 连接池连接数配置

基于以上公式，后端应用程序的每个数据库 “连接池” 的配置建议如下：

在现代 Web 框架中，通常结合**集群部署（多实例）**。假设数据库最大支持（48 * 3 = 144）个连接，有 4 个 API 后端服务实例，那么**每个实例的分摊上限**不能超过 36 个。

> [!IMPORTANT]
>
> 每个实例的连接池配置建议：
>
> - **`pool_size`（常驻连接数）**：设置为**平均并发所需的连接数**。通常 **10~30**个即可满足绝大多数的中大型应用
> - **`max_overflow`（最大临时连接数）**：设置 **10~20**。允许在突发洪峰（如秒杀、定时任务）时临时扩容。
> - **`pool_timeout`（请求最大等待时长）**：设为 **15~30秒**。不宜过长，否则当数据库卡死时，所有前端请求都会卡住挂起，导致应用雪崩。
>
> 注意：要确保数据库自身的配置文件（如 PostgreSQL 的 `max_connections`）**允许这么多的连接总和**。

> 关键点：**(连接池总数（Size + Overflow）* 实例数) < 数据库最大允许连接数**

### 健康检查机制（死连接）

​	数据库（尤其是 **MySQL**）通常有一个 **`wait_timeout` 参数（默认 8 小时）**。如果**一个连接空闲超过这个时间**，数据库为了节省资源会在后端**单方面强制断开**。 

​	此时，如果连接池不知道，继续把这个“死连接”借给程序，就会引发 `OperationalError: MySQL Connection not available` 错误。

​	所以，在**调用 `create_engine` 创建数据引擎**时，**务必**将 **`pool_pre_ping=True` 心跳检测-探活机制开启，并合理设置 `pool_recycle` 参数（”空闲“ 连接自动回收时长）**：

```python
engine = create_engine(
    DATABASE_URL,
    pool_size=20,
    pool_recycle=3600,   # 每 1 小时强制回收并重建连接（小于数据库的 wait_timeout）
    pool_pre_ping=True   # 每次从池子拿连接前，先用 "SELECT 1" 探活，死连接会自动重建
)
```

## 读写分离与多连接池

当系统并发量进一步上升时，单一的连接池往往会成为瓶颈，可以有如下应对策略：

- **主从架构（Read/Write Splitting）、分库分表、读写分离**：**建立两个 `engine` 数据库引擎**。

  - **一个连接主库（Master）**：专门负责**所有的 `INSERT\UPDATE\DELETE` 更新操作**
  - **一个连接从库（Replia）**：专门负责**所有的 `SELECT` 查询操作**

  这两个 `engine` 数据库引擎**各自负责维护独立的 "连接池"**。

- **避免长事务：**

  ​	不要在有数据库连接的 `with Session` 内部去调用耗时的外部第三方 API（如发送短信、请求微信支付）。这会导致该连接被长时间占用，无法还回池中。应该**先处理完数据库，关闭 session 会话，再调用外部 API**。

## 综合配置

综上所述，生产环境的连接池最佳配置建议如下：

```python
# 创建带有连接池配置的 Engine
engine = create_engine(
    DATABASE_URL,
    echo=True,                 # 打印 SQL 日志（生产环境建议关闭）
    pool_size=20,              # 常驻连接数
    max_overflow=10,           # 允许的溢出时最大临时创建的连接数
    # 最大并发连接数 20 + 10 = 30，还要留几个连接给来后台的定时任务、后台备份...
    pool_timeout=30,           # 排队等待超时时间
    pool_recycle=3600,         # 一小时自动回收连接 < 小于数据库的 wait_timeout (8小时)
    pool_pre_ping=True         # 每次使用前检查连接是否可用。每次从池子拿连接前，先用 "SELECT 1" 探活，死连接会自动重建
)

# 未使用连接池
print('连接池对象实例', engine.pool)
# 连接池对象实例 <sqlalchemy.pool.impl.AsyncAdaptedQueuePool object at 0x000002A9DD99E900>

print('连接池状态', engine.pool.status())
# 连接池状态 Pool size: 20  Connections in pool: 0 Current Overflow: -20 Current Checked out connections: 0


# 测试连接池的连接数
async def connection():
    # 开启一个数据库连接
    async with engine.begin() as conn:
        # text() 方法用于将字符串转换为 sql 语句执行
        statement = text("select * from json_test.jsonb_test2;")
        result = await conn.execute(statement)
        print(result.all())  # 批量执行所有 SQL 语句，并返回一个列表查询结果。每一行记录都是一个元组

        print('连接池状态', engine.pool.status())
        # 连接池状态 Pool size: 20  Connections in pool: 0 Current Overflow: -19 Current Checked out connections: 1
        # Current Checked out connections: 1 已经被使用一个连接了
```

# 