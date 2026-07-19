# 前言

> [!NOTE]
>
> **"连接池" 底层操作的核心痛点**：
>
> ​	在 SQLModel 中，**`engine` 数据库引擎**是所有**代码共享**的**单一对象**，它**负责**与数据库通信，处理连接（在使用 PostgreSQL 或 MySQL 等服务器数据库时）等等；在此期间，Python 应用可以通过数据库引擎内部的 **“连接池”**，**获取**到一个**数据库连接代理对象**之后进行**通信**操作，以此来**处理每个请求**。
>
> ​	不过，由于 **"连接池"** 的操作**过于底层**，且编码起来比较**繁琐**；
>
> > **核心痛点**：如果直接操作 "连接池"（Connection），需要手动处理：什么时候拿连接、怎么开启事务、怎么把内存里的 Python 对象转换成 SQL 语句、报错了怎么回滚、最后怎么关闭连接。
>
> ​	于是，SQLModel 便又在 **“连接池” 底层操作**的基础之上**封装了一个高级应用代理层**，即 **`Session` 会话**。
>
> > [!NOTE]
> >
> > 核心组件的分工
> >
> > - **`Engine`（引擎/连接池）**：它是**底层**的“大管家”。负责维护与数据库的物理通道，管理连接的创建、释放和复用。但是**如果每次请求都重新建立连接，性能会爆炸**，所以它用**“连接池”**来做**代理**和**缓存**。
> > - **`Session`（会话）**：它是**上层**的“业务代理”，是对底层连接的一种高级封装，代表了**一个暂时的、原子性的工作单元**

# 核心概念

​	与整个应用程序只有一个**`Engine` 引擎**不同，**每个**数据库操作**请求**都会创建一个**新的单一 `Session` 会话**，并**复用**同一个 `Engine` 引擎，与引擎中的数据库驱动连接的数据库进行**通信**，一旦业务完成，请求结束，便**关闭当前 `Session` 会话**。

​	在 SQLModel（以及它底层的 SQLAlchemy）中，**Session（会话）**是与**数据库交互**的核心通道。它就像一个**“临时工作区”**或**“事务管理器”**，负责**追踪 `SQLModel` 表类模型对象的增删改查**，并**管理数据库事务**。

- 核心原则：**`Session` 会话的生命周期要明确（早创建、早释放）**，且**绝不跨线程/跨异步任务共享**

### 核心优势

​	**`Session` 对象**是 SQLModel 对**底层 “连接池” 一切操作**的**高级封装体**，它以**工作单元（Unit of Work）** 模式存在，它带来了如下核心优势：

1. **自动事务管理（Transaction）**： 

   ​	在 Session 会话中，所有的**增删改操作**默认都纳入同一个**事务工作单元（Unit of Work）**管理。 中途如果**出错**，可以通过 **`session.rollback()` 一键回滚**。

   ​	虽然可能会在**中间自动执行 `flush()` 刷新动作**将 SQL 语句**提前发送**给数据库执行，但**只有**当**执行 `session.commit()`** 时，整个底层的**数据库事务**才会被**真正提交和持久化**。

2. **状态追踪（Identity Map）**：

   ​	在 **`Session` 会话空间**中，它会**时刻监控并追踪**：通过 **`SQLModel` 创建** 或 **`select()` 从数据库中查询出来** 的 **Table 表类模型对象**。

   ​	如果**「修改」**了这个 **Table 表类模型实例对象**的**某个属性（Column 列字段）**，**`Session` 会自动记录**；

   ​	并**在 `commit` 提交**时**自动生成对应的 `UPDATE` 语句**。**不需要**自己去写复杂的更新 SQL。

3. **生命周期与请求绑定**： 

   ​	在 Web 框架（如 FastAPI）中，最常见的最佳实践是“**每个请求一个会话（Session per request）**”。

   ​	当**一个请求进来时创建 `Session` 会话**，通过 `Engine` 数据库引擎对象**获取 “连接池” 中的 “空闲” 连接**；业务做完、**请求结束时关闭 当前 `Session` 会话，连接自动「归还」给 `Engine` 的 "连接池"**。

# 生命周期

​	核心原则：在 SQLModel 中，严格遵循 **“一个请求 > 一个 Session 会话 > 一个事务”** 的设计原则，可以将一个 Session 看做是一个**工作单元（Unit Of  Work）模式**。

## 创建一个会话

在 SQLModel 中，**取决于**使用的是 **`create_engine()` / `create_async_engine()`** 创建的**同步/异步数据库引擎**，来**创建对应的 `Session` / `AsyncSession` 同步/异步会话**。

- 核心要点：**`Session` 和 `AsyncSession`** 都是一个**类**，在**构建一个 `Session()` 会话实例**后，会**自动从对应的 `engine` 数据库引擎的 “连接池” 中获取一个连接**，并在当前请求中使用	

### 创建方式

#### `Session()` 同步方式

- **直接引入 `sqlmodel` 的 `Session` 类**即可

```python
from sqlmodel import Session, create_engine

engine = create_engine(url="postgresql://...")

def create_session():
    session = Session(engine) # 从 engine 这个数据库引擎中拿取一个连接开始使用
    ...# 后续的所有操作都是基于 session 对象（会话空间）实现的，直到 session.close() 关闭当前会话
```

#### `AsyncSession()` 异步方式

- 建议从 **`sqlmodel.ext.asyncio.session` 模块**中导入使用：

```python
from sqlmodel.ext.asyncio import create_async_engine
from sqlmodel.ext.asyncio.session import AsyncSession

engine = create_async_engine(url="postgresql://...")

async def create_session():
    session = AsyncSession(engine) # 👈 从 engine 这个数据库引擎中拿取一个连接开始使用
    ...# 后续的所有操作都是基于 session 对象（会话空间）实现的，直到 session.close() 关闭当前会话
```

##### 获取 `AsyncSession()` 的不同方式

- **`sqlalchemy.ext.asyncio` 模块（❌️不推荐）**：

  ​	底层的 SQLAlchemy 提供的 `AsyncSession` 类，提供了**原始的 `execute()`  方法**，因为它**会将所有结果（行记录）都包含在一个 Tuple 元组中**，需额外使用 **`scalars()` 方法**进行**解构 “平铺” 处理**。

  ​	所以 `execute()` 方法**更适合处理原始 SQL 语句**，但在处理 SQLModel 模型对象时会比较**繁琐**

  ```python
  from sqlalchemy.ext.asyncio import AsyncSession
  from sqlmodel import select
  
  
  async def get_heroes_sqlalchemy(session: AsyncSession):
      statement = select(Hero)
      result = await session.execute(statement)
      
      # 🔍 【打印原始 result】
      print(result)  
      # 📝 结果是一个结果集对象：<sqlalchemy.engine.result.ChunkedIteratorResult object at ...>
      
      # 🔍 【打印 result.all()】
      print(result.all())  
      # 📝 每一个英雄对象都被包裹在元组(Tuple)中：
      # [ (Hero(id=1, name="Deadpond"),), (Hero(id=2, name="Spider-Boy"),) ]
      # ❌ 这样的数据结构无法直接用于 FastAPI 响应或后续逻辑
      
      # 🔍 【打印 result.scalars().all()】
      # 只有经过 scalars() 解构平铺后，才会把元组剥掉：
      # [ Hero(id=1, name="Deadpond"), Hero(id=2, name="Spider-Boy") ]
  ```

- **`sqlmodel.ext.asyncio.session` 模块（✅️推荐）**：

  ​	上层的 SQLModel 提供的 `AsyncSession` 类，它**摒弃**了原始的 `execute()` 方法，提供了**更适合处理 SQLModel 模型对象的 `exec()` 方法**。

  ​	`exec()` 方法在**底层自动调用了 `scalars()` 方法**对返回的**查询结果集（元组）**进行一次 **“平铺”** 处理。

  ```python
  from sqlmodel.ext.asyncio.session import AsyncSession
  from sqlmodel import select
  
  async def get_heroes_sqlmodel(session: AsyncSession):
      statement = select(Hero)
      result = await session.exec(statement)
      
      # 🔍 【打印原始 result】
      print(result)  
      # 📝 结果是一个已经完成了平铺的标量结果集：<sqlmodel.engine.result.ScalarResult object at ...>
      
      # 🔍 【打印 result.all()】
      print(result.all())  
      # ✅ 极其干净！直接就是模型对象的列表(List)：
      # [ Hero(id=1, name="Deadpond"), Hero(id=2, name="Spider-Boy") ]
  ```

##### 核心对比

| **方法**                               | **原始结果集类型**      | **result.all() 的最终返回形式 (重点)**              |
| -------------------------------------- | ----------------------- | --------------------------------------------------- |
| **`session.execute()`** *(SQLAlchemy)* | `ChunkedIteratorResult` | `[ (Hero(),), (Hero(),) ]` ❌ **未平铺（元组列表）** |
| **`session.exec()`** *(SQLModel)*      | `ScalarResult`          | `[ Hero(), Hero() ]` ✅ **已平铺（对象列表）**       |

#### 生产环境避坑指南

> [!IMPORTANT]
>
> - **永远不要共享单例 Session**：Session **不是线程安全**的，也**不是协程安全**的。
>
>   ​	**绝对**不要定义一个**全局的 `session = Session(engine)` 单例让所有路由共享**，这会导致数据交叉污染和严重的报错（例如 `MissingGreenlet` 或并发冲突）。同时，连接就会被**长期霸占**无法归还。久而久之，连接池中的连接被耗尽，整个应用就会陷入死锁和超时报错（`TimeoutError: QueuePool limit of size X overflow Y reached`）。
>
>   ````python
>   # session = AsyncSession(engine) # ❌️千万不要这样写成一个全局共享的 Session 会话
>       
>   async def <会话处理函数>()
>   	# ✅️应该这样写，每个请求都有一个 Session 会话
>   	async with AsyncSession(engine) as session:  # 👈 此时从池中借出一个连接
>           ...# 事务操作
>       
>   	# 👈 离开 with 代码块，session 会话自动关闭，连接安全归还到池中
>   ````

### `close()` 关闭当前会话

核心作用：**关闭当前开启的 `Session` 会话**，并**释放连接归还给 “连接池”**，完成最后的清理工作。

```python
from sqlmodel.ext.asyncio import create_async_engine
from sqlmodel.ext.asyncio.session import AsyncSession

engine = create_async_engine(url="postgresql://...")

async def create_session():
    session = AsyncSession(engine)
    
    ...# 事务操作
    
    await session.close() # 关闭会话，后续再使用这个 session 将会报错！
```

## `async with` 写法

> [!IMPORTANT]
>
> 连接池最常见的故障是 **“连接泄漏” (Connection Leak)**——即连接借出去之后没有归还，导致池子很快被掏空。
>
> ​	在实际应用中，**强烈建议**使用 **`with` 上下文管理器来管理 `Session` 会话的生命周期**，它可以确保**无论中间发生什么异常**，Python 都会在退出 `with` 代码块时**自动确保 `session.close()` 被调用关闭当前 Session 会话**，从而**将连接安全还回池中**。
>
> ​	而手动管理极易因为提前 `return` 或未捕获的异常导致连接泄露！
>
> ```python
> # ❌️极其危险！如果执行过程中报错，session.close() 将不会执行，连接永久泄漏
> async def get_hero(hero_id: int):
> session = AsyncSession(engine)
> hero = session.get(Hero, hero_id)
> session.close()  # 容易被遗漏或因异常跳过
> return hero
> ```

最推荐、安全的现代化写法：

```python
from sqlalchemy.ext.asyncio import create_async_engine
from sqlmodel.ext.asyncio.session import AsyncSession

engine = create_async_engine(url="postgresql+asyncpg://...")

async def create_session():
    async with AsyncSession(engine) as session: # 👈 此时从池中借出一个连接
    	...# 业务逻辑
    
    # 👈 离开 async with 代码块，会自动调用 close() 方法关闭当前会话，若未显示 commit() 提交，则回滚，并释放连接归还给 “连接池”
```

#### 生产环境避坑指南

> [!IMPORTANT]
>
> - **永远不要共享单例 Session**：Session **不是线程安全**的，也**不是协程安全**的。
>
>   ​	**绝对**不要定义一个**全局的 `session = Session(engine)` 单例让所有路由共享**，这会导致数据交叉污染和严重的报错（例如 `MissingGreenlet` 或并发冲突）。同时，连接就会被**长期霸占**无法归还。久而久之，连接池中的连接被耗尽，整个应用就会陷入死锁和超时报错（`TimeoutError: QueuePool limit of size X overflow Y reached`）。
>
>   ````python
>   # session = AsyncSession(engine) # ❌️千万不要这样写成一个全局共享的 Session 会话
>       
>   async def <会话处理函数>()
>   	# ✅️应该这样写，每个请求都有一个 Session 会话
>   	async with AsyncSession(engine) as session:  # 👈 此时从池中借出一个连接
>           ...
>       
>   	# 👈 离开 with 代码块，session 会话自动关闭，连接安全归还到池中
>   ````

## 核心配置参数

创建 `Session` 工厂时的配置参数直接影响其行为，以下是核心参数的说明：

| 参数                   | 默认值      | 功能                                                         |
| ---------------------- | ----------- | ------------------------------------------------------------ |
| **`autocommit`**       | **`False`** | **是否自动提交事务**。设为 `True` 时，每个操作会立即提交（**不推荐**，破坏事务原子性）。 |
| **`autoflush`**        | **`True`**  | **是否自动刷新**。查询前自动将待处理的对象状态同步到数据库，确保查询结果准确。 |
| **`expire_on_commit`** | **`True`**  | **提交事务后是否标记对象为 “过期”**。<br />设为 `True` 时，**提交后访问对象属性会重新发送一条 SELECT 语句查询数据库**；<br />**设为 `False` 时，对象属性仍为本地缓存值。（`AsyncSession` 异步环境下一定要配置！）** |
| **`bind`**             | **`None`**  | 绑定的 `Engine` 或 `Connection`，**指定 `Session` 使用的数据库连接源**。 |
| `twophase`             | `False`     | 是否启用两阶段提交（2PC），适用于分布式事务场景。            |
| `query_cls`            | `Query`     | 自定义 `Query` 类，用于扩展查询功能。                        |

### 推荐配置

```python
AsyncSession(
	bind=engine, # 直接 engine 也行，bind 是位置参数，其他的是关键字参数
    autoflush=True,
    expire_on_commit=False # ⚠️ 一定要配置为 False，否则后续 commit() 之后，若再使用同一个对象，会触发隐式IO错误
)
```

### `sessionmaker()` 会话工厂

在 SQLAlchemy 中，**`sessionmaker()`** 是一个**会话工厂（Session Factory）**。

简单来说，它的主要作用是**生产 `Session`（会话）实例**。在应用程序中，我们通常**不需要每次都手动配置和创建数据库连接会话**，而是**通过 `sessionmaker` 提前配置好一个“模板”**，然后**在需要与数据库交互时，直接调用它来生成一个具体的 `Session` 对象**。

#### 核心概念与工作流程

在 SQLAlchemy 中，数据库交互的层级结构通常如下：

1. **Engine (引擎)**：负责管理数据库连接池和方言（Dialect），是与数据库底层的桥梁
2. **sessionmaker (会话工厂)**：绑定 Engine，作为一个工厂类，批量生产具有相同配置的 `Session`
3. **Session (会话)**：具体的、临时的会话对象，用于执行 SQL、管理事务（commit/rollback）以及操作 ORM 对象

```css
[ Engine ]  <-- 绑定 <--  [ sessionmaker() ]
                               |
                        (调用产生)
                               v
                       [ Session 实例 ]
                               |
                        (执行增删改查)
```

#### 核心参数

- **同步方式**：通过 **`sqlalchemy.orm`** 模块引入使用：

  ```python
  from sqlalchemy import create_engine
  from sqlalchemy.orm import sessionmaker, Session
  
  # 创建数据库连接池引擎
  engine = create_async_engine('postgresql+psycopg2://...')
  
  
  # 创建 AsyncSession 异步会话工厂（必须手动 commit 提交）
  SessionFactory = async_sessionmaker[AsyncSession](
      bind=engine,  # 绑定数据库连接池引擎
      expire_on_commit=False,  # 事务提交后不标记对象状态为 “Expired” 过期
      autoflush=False,  # 取消自动 flush() 刷新（在执行 commit()、execute() 之前），提高性能
      class_=AsyncSession,  # 指定会话类
  )
  
  # Session 会话工厂函数
  def work():
      with SessionFactory() as session:
          yield session
  ```

- **异步方式**：通过 **`sqlalchemy.ext.asyncio`** 模块引入使用：

  ```python
  from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
  
  # 创建数据库连接池引擎
  engine = create_async_engine('postgresql+asyncpg://...')
  
  
  # 创建 AsyncSession 异步会话工厂（必须手动 commit 提交）
  SessionFactory = async_sessionmaker[AsyncSession](
      bind=engine,  # 绑定数据库连接池引擎
      expire_on_commit=False,  # 事务提交后不标记对象状态为 “Expired” 过期
      autoflush=False,  # 取消自动 flush() 刷新（在执行 commit()、execute() 之前），提高性能
      class_=AsyncSession,  # 指定会话类
  )
  
  # Session 会话工厂函数
  async def work():
      async with SessionFactory() as session:
          yield session
  ```

| **参数名**       | **类型** | **默认值** | **作用描述**                                                 |
| ---------------- | -------- | ---------- | ------------------------------------------------------------ |
| **`bind`**       | `Engine` | `None`     | 将工厂绑定到指定的数据库引擎（`Engine`）。                   |
| **`autoflush`**  | `bool`   | `True`     | 是否在执行查询前自动将内存中的更改刷入（Flush）数据库。<br />通常**建议设为 `False`，手动控制 Flush 时机，以提高性能**。 |
| **`autocommit`** | `bool`   | `False`    | 是否自动提交事务。**强烈建议保持 `False`**（SQLAlchemy 2.0 已废弃 `True` 的用法），改用**手动 `session.commit()`提交**。 |
| **`class_`**     | `Class`  | `Session`  | 指定工厂生产的会话类。例如在异步编程中，会传入 `AsyncSession`。 |

#### 基础示例

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# 1. 创建数据库引擎
engine = create_engine("sqlite:///example.db", echo=True)

# 2. 创建会话工厂 (通常在应用初始化时只创建一次)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)

# 3. 在需要使用数据库的地方，实例化一个 Session
db_session = SessionLocal()

try:
    # 4. 使用 db_session 进行数据库操作
    # user = db_session.query(User).filter_by(id=1).first()
    pass
finally:
    # 5. 操作完成后，必须关闭会话以释放连接
    db_session.close()
```

# 事务管理

核心原则：在 SQLModel 中，严格遵循 **“一个请求 > 一个 Session 会话 > 一个事务（可以有多个）”** 的设计原则。

## `BEGIN (implicit)` 隐式事务（延迟加载）

核心机制：SQLModel 采用的是 **`autobegin`（自动开启一个隐式事务）**的模式。

> [!IMPORTANT]
>
> 在 SQLModel，无论是 **`engine.connect()` 创建连接** 还是 **`Session()` 会话**本身都是以 **事务** 作为一个**工作单元**的，但是为了追求**数据一致性**，采用的是**延迟加载**的**隐式事务机制**。
>
> ​	也就是说：**`Session()` 对象代表一个工作单元，或者说是一个 “会话空间”，它从实例化创建开始就绑定了一个数据库事务**。
>
> - **事务边界**：**所有操作在一个数据库事务中执行**，直到**遇到 `commit()` 提交 或 `rollback()` 回滚**。

### 基本概念（手动提交、自动回滚）

​	**隐式事务机制（Implicit Transactions）** 指的是**当 `Session(eninge)` 实例化**时，就已经在**概念**上**开启了一个 “事务”**，但实际**数据库连接还没被获取**！

​	在此过程中，在**当前 “会话空间” 中执行的任何更新操作**都会**先记录在内存**中，直到**遇到 `commit()` 才会从 “连接池” 中获取一个 “空闲” 连接**，并**立即发送一个 `BEGIN;` 指令开启数据库端的事务**，最后将**生成**的所有数据更新 SQL 语句**一次性地发送**给**数据库端**去执行。

> [!IMPORTANT]
>
> 核心关键点：只有在**第一次实际用到数据库**时才会**从 “连接池” 中获取一个连接，并发送 `BEGIN;` 开启事务**。
>
> 例如：
>
> - **数据更新，事务控制**：**`commit()`、`rollback()`**
>
>   ```python
>   async with AsyncSession(engine) as session:
>       # 此时，Session 已在内存中创建，事务在概念上 “开启”
>       # 但，数据库连接还没有被获取
>   
>       first_row = SessionTestModel(name="test")
>       session.add(first_row) # 实时生成一个 INSERT 语句，更新 SessionTestModel 对象中的状态
>       # ← 这行只是内存操作，仍然不需要实际数据库连接
>   
>       await session.commit()
>       # 1. 在这里，SQLAlchemy 才会真正从连接池中获取一个 “空闲” 连接
>       # 2. 发送 BEGIN;
>       # 3. 将已生成的 INSERT 语句发送到数据库执行
>       # 4. 最后发送 COMMIT; 确认指令，数据库端开始持久化数据
>   
>   '''
>     1. 2026-07-04 21:03:57,323 INFO sqlalchemy.engine.Engine BEGIN (implicit)
>        # ↑ 此时 SQLAlchemy 第一次需要使用数据库连接
>        #   （发生在 session.commit() 时，而不是 Session 创建时）
>   
>     2. 2026-07-04 21:03:57,325 INFO sqlalchemy.engine.Engine INSERT INTO session_test (name) VALUES ($1::VARCHAR) RETURNING session_test.id
>        # ↑ 执行实际的 INSERT 语句
>   
>     3. 2026-07-04 21:03:57,325 INFO sqlalchemy.engine.Engine [generated in 0.00014s] ('test',)
>        # ↑ 参数绑定
>   
>     4. 2026-07-04 21:03:57,334 INFO sqlalchemy.engine.Engine COMMIT
>        # ↑ 提交事务
>   '''
>   ```
>
> - 数据**查询**：**`exec()`、`execute()`**：
>
>   ```python
>   async with AsyncSession(engine) as session:
>         # Session 创建，无连接，无事务
>       
>         # 第一次数据库操作：SELECT
>         result = await session.exec(select(Hero))
>         # ↑ 此时发生：
>         # 1. 从连接池获取一个 “空闲” 连接
>         # 2. 发送 BEGIN;（开启事务）
>         # 3. 发送 SELECT 语句
>         # 4. 返回结果
>       
>         # 修改查询到的对象
>         hero = result.scalar_one()
>         hero.name = "New Name"
>         # ↑ 仅内存操作，标记为 "dirty 脏数据"，生成 UPDATE...; SQL语句
>       
>         await session.commit()
>         # ↑ 此时发生：
>         # 1. 生成 UPDATE 语句（因为对象状态变化）
>         # 2. 发送 UPDATE 语句
>         # 3. 发送 COMMIT;
>   ```
>
>   ```python
>   async def test_execute_transaction():
>         async with AsyncSession(engine) as session:
>             # 第一次 exec
>             await session.exec(select(User))
>       
>             '''
>             日志: BEGIN (implicit)  ← 触发连接获取
>             SELECT ...          ← 执行查询
>             '''
>       
>             # 第二次 exec
>             await session.exec(select(User).where(User.id == 1))
>             # 日志: SELECT ...         ← 没有新的 BEGIN，在同一个事务中
>       
>             # 第三次 execute
>             await session.execute(text("SELECT 1"))
>             # 日志: SELECT 1           ← 仍然是同一个事务
>       
>             await session.commit()
>             # 日志: COMMIT             ← 提交整个事务
>   ```

> 关键点：**隐式开启事务，显式 `commit` 提交、`rollback` 回滚**。

#### 工作原理

1. **概念上的 “开启” 事务（`Sessioin()` 实例化）**：

   ​	此时，**内存**中已经有了 **`session` 会话对象**，但在**数据库层面**，**什么事情都没有发生**。

   ​	**没有**向数据库**发送任何请求**，也**没有占用**任何实际的**数据库连接**。这极大地**节省**了连接池资源。

2. **工作单元内的状态追踪记录**：

   ​	在 `with Session()` “会话空间” 中执行的**任何 `session.add()`、`session.delete()`、`user.name = 'xxx'` ... 等更新、删除操作**，**先记录在内存中**，随后**待命**。

   ​	即 SQLModel 框架先帮你记账，它**知道哪些表模型对象变了、哪些是新增的**，但它**隐忍不发**。

3. **穿插数据查询（`exec()`、`execute()`）**：

   ​	若遇到的**是 `exec()`、`execute()` 数据查询**这样需要**用到实际的数据库数据**时，**先发送 `BEGIN; SELECT...` 指令，获取查询结果**。

4. **临界点（遇到 `commit`）**

   当代码**遇到 `commit()`** 的**一瞬间**，会疯狂执行如下步骤：

   1. 从 “连接池” 中**获取一个 “空闲” 连接**

   2. **补发 `BEGIN;` 事务指令、批量刷新（Flush）**：

      ​	之所以现在才向数据库**发送 `BEGIN;` 开启事务指令**，是因为由于**在 `Session()` “会话空间” 中**，用户可能会**频繁**地对 SQLAlchemy 表模型类进行**插入、更新、删除等操作**；如果用户每修改一行、每执行一次 `add()` 就去向数据库申请连接并开启事务，数据库的**连接资源（Connection）**和**锁资源（Locks）**将被**长期占用**，导致**并发能力雪崩**。

      ​	所以 SQLModel 采取的**策略**是：**先在客户应用端的内存**中将**所有的更新操作执行一遍**，并将生成的 SQL 语句**积攒**起来，**只保留**表中每一行记录**最新的原子性版本记录**。

      ​	直到**遇到 `commit()`**，才将内存中**积压**的**所有 `INSERT`、`UPDATE`、`DELETE` 操作**，**一次性转化为 SQL 语句批量发送给数据库去执行**。

      ​	这样，不仅大幅度降低了数据库连接资源的使用率，**减少 网络 I/O 开销**，同时也提高了应用性能。

      ​	简而言之，就是将**运算的压力**从 “数据库端” **前置**到了 “Python 应用端”，等 “Python 应用端” 将所有操作都执行完后，再获取一个连接，**只需要发送少量有效的 SQL 语句，就能完成实际的业务功能**；从而大大降低了数据库服务器的压力。

   3. **发送 `COMMIT;` 、业务结束**

      ​	所有业务操作完成后，**发送一次 `COMMIT;` 确认指令**，数据库端开始将**更新**的**数据持久化存储**，Python 应用端**释放连接回到 “连接池” 中**。

> 💡 **这样做有什么好处？**
>
> - **性能优化（减少网络 IO）**：不需要频繁地和数据库交互，把所有的变动积攒起来，最后一次性、按最优顺序（比如先发 INSERT 再发 UPDATE）推给数据库。
> - **高效利用连接池**：连接是数据库最宝贵的资源。隐式事务让“占有连接”的时间压缩到了最短的 `commit()` 瞬间，而不是拉长到整个业务逻辑的执行过程中。

###### 简单理解

- **数据更新**：在**创建 `Session()` 实例化创建之后**，将**所有的更新操作暂时记录到内存中**；之后**遇到 `commit`**，才真正**获取一个连接**，**一次性生成并发送所有 SQL 语句执行**，最后**发送 `COMMIT;` 指令**，让数据库**持久化数据**。

  ![](C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/事务工作原理.png)

- **数据查询（`exec()`、`execute()`）**：

  ​	从 "连接池中" 中**获取一个连接**，**生成对应的 SELECT ... 语句**，紧接着**发送 `BEGIN;` 指令，开启一个事务**，最后**遇到 `commit()`** ，让数据库**持久化数据**。

### 事务的实际生命周期

- **数据更新：**

  | 时间点                                                       | Session 状态 | 数据库连接 | 事务状态       |
  | :----------------------------------------------------------- | :----------- | :--------- | :------------- |
  | **`AsyncSession(engine)` 创建**                              | 创建对象     | 未获取     | 概念上存在     |
  | **`session.add()` 添加模型数据到 Session 会话的 “暂存区” 中** | 内存操作     | 未获取     | 未真正开始     |
  | **`await session.commit()` 刚开始执行**                      | 获取连接     | ✅ 已获取   | **真正 BEGIN** |
  | **`await session.commit()` 执行完**                          | 提交完成     | 释放连接   | **COMMIT**     |

- **数据查询：**

  | 时间点                                                 | Session 状态 | 数据库连接 | 事务状态       |
  | :----------------------------------------------------- | :----------- | :--------- | :------------- |
  | **`AsyncSession(engine)` 创建**                        | 创建对象     | 未获取     | 概念上存在     |
  | **`session.exec()` 生成 SELECT... 语句，返回查询结果** | 获取连接     | ✅️已获取    | **真正 BEGIN** |
  | **`await session.commit()` 执行完**                    | 提交完成     | 释放连接   | **COMMIT**     |

总结：**如果没有 `SELECT` 查询，`BEGIN;` 会在 `commit()` 时打包发送；反之，如果有 `SELECT` 查询，`BEGIN;` 会在 `SELECT` 时提前发送。**

### 事务核心机制

```css
[ 创建 AsyncSession 实例 ]
       │
       ▼
[ session.begin() / BEGIN(implicit); 自动隐式事务开始 ]
       │
       ├─► 1. 获取数据库连接（从连接池）
       ├─► 2. 发送 BEGIN 命令到数据库
       └─► 3. 创建本地"工作区"（Identity Map 身份映射表 + 变更追踪）
       │
       ▼
[ 执行 ORM 操作（增删改查）]
       │
       ├─► 1. 对象状态管理：
       │     • Transient（临时）→ Pending（待持久化）
       │     • Persistent（持久化）→ Dirty（已修改）
       │     • Deleted（已删除）标记
       │
       ├─► 2. 变更收集（Unit of Work）：
       │     • 记录所有待执行的 INSERT/UPDATE/DELETE
       │     • 按依赖关系排序（先插入主表，再插入子表）
       │     • 缓存在内存中，**不立即发送到数据库**
       │
       ├─► 3. 数据库层面（异步执行）：
       │     • 如果是 flush()：立即生成SQL并执行
       │     • 如果是查询（select）：立即执行，但能看到本事务的未提交变更
       │     • WAL日志写入、Undo Log生成（由数据库处理）
       │
       └─► 4. 对象状态同步：
            • 获取数据库生成的主键ID回填到对象
            • 更新对象的版本号（乐观锁）
       │
       ▼
[ flush() 或 自动flush触发 ] （可选阶段）
       │
       ├─► 1. 将内存中的变更转换为SQL语句
       ├─► 2. 批量发送到数据库（减少网络往返）
       ├─► 3. 数据库执行：WAL写入、索引更新、约束检查
       └─► 4. 如有错误 → 抛异常（可回滚）
       │
       ▼
[ commit() / 退出 session.begin() 上下文 ]
       │
       ├─► 1. 自动调用 flush()（如果还没flush）
       ├─► 2. 发送 COMMIT 命令到数据库
       ├─► 3. 数据库层面：
       │     • 强制fsync WAL到磁盘
       │     • 事务状态从Active变为Committed
       │     • 标记Undo Log为可清理
       │
       ├─► 4. 客户端收到成功响应
       ├─► 5. 对象状态变为 Detached（游离态）
       └─► 6. 清空变更追踪记录
       │
       ▼
[ 后台清理（数据库层面）]
       │
       └─► 数据库的Purge线程异步清理Undo Log
            • 当没有其他事务需要读取旧版本时
            • 物理删除Undo Log释放空间
       │
       ▼
[ 退出 async with session 上下文 ]
       │
       ├─► 1. 如果未commit → 自动rollback
       ├─► 2. 关闭数据库连接（归还连接池）
       ├─► 3. 清空Identity Map缓存
       └─► 4. 释放Session占用的内存资源
```

```python
async with AsyncSession(engine) as session:
    async with session.begin():
        # ===== 阶段1：内存操作 =====
        user = User(name="Alice")  # Transient状态
        session.add(user)          # Pending状态，在内存中
        
        # 此时：没有SQL发送到数据库
        # 数据库事务已开启（BEGIN已发送）
        # WAL日志为空（因为没SQL执行）
        
        # ===== 阶段2：查询触发flush =====
        # 查询前自动flush（默认），发送INSERT到数据库
        result = await session.exec(select(User).where(User.name == "Alice"))
        
        # 此时：SQL已执行
        # WAL已写入（数据库层面）
        # 但未COMMIT，数据对其他会话不可见
        
        # ===== 阶段3：多个变更累积 =====
        session.add(Post(title="Hello", user=user))
        session.add(Comment(content="Nice!", post=post))
        # 所有变更都在内存中排序和组织
        
        # ===== 阶段4：手动flush强制发送 =====
        await session.flush()  # 发送所有待执行的SQL
        
        # ===== 阶段5：自动提交 =====
        # 退出with块 → 自动COMMIT
        # 所有变更持久化
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/事务的生命周期-开启事务.png" style="zoom:50%;" />

## 显式控制事务

### `conn.begin()` 开启

​	核心作用：**手动开启一个事务**，当前**事务状态为 “活跃态”**，**后续的所有操作**都会被视为一个 **“组”**，直到**遇到 `commit` 提交 或 `rollback()` 回滚**才会**关闭此事务，并修改事务状态为 “终止态”**。

​	核心机制：在 **`conn.begin()` 开启事务之后**，**所有的 SQL 操作**都会**缓步流式发送给数据库服务器去执行**，直到**遇到 `commit` 提交 “确认指令”** 进行**扫尾工作**。

> [!NOTE]
>
> 注意：必须**手动写 `try ... except ... finally` 代码块**，以防止事务长期未提交、回滚。

```python
async def create_transaction():
    session = AsyncSession(engine)
    transaction = await session.begin()

    
    try:
        ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用
        # 也可以在这里写 commit() 提交 或 rollback() 回滚，取决于业务逻辑
    except Exception:
        await transaction.rollback()
    finally:
        await transaction.commit()
        await session.close()
```

- 核心要点：**如果没有任何操作**，**`transaction` 事务对象**是**不会发送任何 `BEGIN;` 、`COMMIT;` 指令的**。

### 使用 `async with` 代码块（自动提交、回滚）

- 使用 `async with` 代码块，**不需要写 `try...except ... finally` 了。**

核心作用：**离开 `async with` 代码块**时，如果**正常**，则**自动 `commit` 提交**，反之如果**报错**，则**自动 `rollback` 回滚**。

```python
async def with_transaction():
    async with AsyncSession(engine) as session:
        async with session.begin():
            ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用

    # 离开 with 语句块，正常的话自动执行 commit() 提交 ，若报错则自动执行 rollback() 回滚
```

> [!IMPORTANT]
>
> 关键点：
>
> ```python
> async with AsyncSession(engine) as session:
>  async with session.begin():
>      # 显式事务开始
>      await session.execute(
>          insert(User).values(name="Alice")
>      )
>      # 如果这里发生异常，自动回滚
>      # 如果正常执行，自动提交
>  # 事务已提交/回滚完成
> 
> # 两者行为完全一致
> 
> async with AsyncSession(engine) as session:
>    # 隐式事务开始
>    await session.execute(
>        insert(User).values(name="Alice")
>    )
>    # 如果这里发生异常，自动回滚
>    # 如果正常执行，自动提交
> 
> # 事务已提交/回滚完成
> ```
>
> 两者在行为上、性能上完全一致，只是 **`session.begin()`** 只是提供了**更优雅、明确的上下文管理**。

### 注意点

**SQLAlchemy的 `Session.begin()` 事务不是数据库事务的实时映射**，而是：

1. **内存中的工作单元（Unit of Work）**
2. **变更不是"缓步流失写入 WAL"** - 而是**先在内存中累积**，直到**遇到 `commit()` 时才批量提交到数据库**
3. *`BEGIN/COMMIT` 是数据库层面的** - 但SQLAlchemy会智能管理
4. **事务期间数据对当前session可见** - 对其他session不可见（取决于**隔离级别**）

这种设计是ORM的最佳实践，既保证了性能，又维护了数据一致性。

```python
async with AsyncSession(engine) as session:
    async with session.begin():
        # 1. 执行SQL - 但只是发送到数据库并等待返回
        await session.execute(insert(User).values(name="Alice"))
        # 此时：数据在数据库的事务日志中，但未持久化
        
        # 2. 再执行一个查询
        result = await session.execute(select(User))
        # 此时：SQLAlchemy会从数据库读取，但能"看到"未提交的数据
        # 因为事务隔离级别允许读取本事务内的变更
        
    # 3. 退出with块时才真正COMMIT
    # 数据才真正持久化到磁盘
```

## `begin_nested()` 事务保存点

#### `ROLLBACK` 的核心痛点（资源浪费）

> [!NOTE]
>
> 在默认情况下，数据库的事务遵循 **“全有或全无”** 的**原子性核心原则**。
>
> ​	如果事务中的**某一条 SQL 语句报错**，**整个事务都会进入 “终止态”（Aborted），后续所有的 SQL 语句都会失效**，只能选择使用 **`ROLLBACK` 回滚整个事务**；
>
> ​	这对于一个**大批量操作 SQL 数据的长事务**来说，会造成**一定不必要的 I/O 资源浪费**❌️。（有些 SQL 语句是正常的，没必要回滚）
>
> 于是，便出现了 **事务保存点（SavePoint）**和**部分回滚（Partial Rollback）**的概念✅️。

### 核心概念

> [!NOTE]
>
> ​	SQLAlchemy 中用于创建**嵌套事务（Nested Transaction）**的方法，它基于数据库的**保存点（SAVEPOINT）**机制，允许**在事务内部创建独立的子事务**，实现**部分回滚**而**不影响整个事务**。

```css
外层事务（主事务）
├── 操作1：INSERT
├── 保存点 A（savepoint_a）
│   ├── 操作2：UPDATE
│   ├── 保存点 B（savepoint_b）
│   │   └── 操作3：DELETE
│   └── 回滚到保存点 A
└── 提交或回滚整个事务
```

#### 什么是保存点 和 部分回滚？

> [!IMPORTANT]
>
> **什么是保存点（SavePoint）？**
>
> > [!NOTE]
> >
> > **`SAVEPOINT`** 是**事务内部的一种特殊标记**，可以理解为一个 “存档点”：
> >
> > - 可以**在事务执行期间的任何时候，创建多个 “检查点”**
> > - `SAVEPOINT` 保存点**不会提交任何数据到数据库**，只是**在当前事务的执行历史周期上插上一个 “标记”**，也可以理解为是一个事务的 **“快照”**
>
> **什么是部分回滚（Partial Rollback）？**
>
> > [!NOTE]
> >
> > 当**事务中的某一条 SQL 语句操作失败**时，或者**根据业务逻辑不再需要执行后续的 SQL 语句操作**时，可以**使用 `ROLLBACK TO SAVEPOINT` 命令回滚到某个 `SAVEPOINT` “保存点”**：
> >
> > - **作用**：**撤销**从 **`SAVEPOINT` 该保存点之后**的所有 SQL 语句操作**对数据库的修改**，让**事务状态回到 `SAVEPOINT` 保存点建立时的那一刻**
> > - 关键点：**`SAVEPOINT` 保存点之前的 SQL 操作依然有效**，且**事务依然处于 “活跃态”**，可以**继续执行新的 SQL 语句并 `COMMIT` 提交**

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/事务-SAVEPOINT 保存点与部分回滚2.png" style="zoom:50%;" />

#### 主要应用场景

- **批量数据处理：** 批量插入 10000 条数据，如果第 5000 条报错，不希望前 4999 条被白白回滚。
- **错误容忍与重试：** 尝试执行某项可能失败的操作（如插入冲突），如果失败则捕获错误、回滚到保存点，然后执行备用逻辑。
- **复杂业务流程：** 包含多个可选步骤的事务，根据前一步的结果动态决定是否撤销某一部分。

### 基本语法

核心要点：Session 本质上是一个**连接管理器**，所以**在 `begin()` 和  `begin_nested()` 开始的子事务中，需要用到外层 Session 工作单元的所有方法，它仅是一个子单元**。

- **手动控制**：

  ```python
  async def manual_control_template():
      # 1. 创建资源
      session = AsyncSession(engine)
      
      try:
          # 2. 开始事务
          await session.begin()
          
          # 3. 业务逻辑块（可以包含多个子事务）
          async def business_logic():
              # 对于复杂逻辑，建议将业务逻辑封装到独立的异步函数中，这样主流程会更清晰。
              
              # 子事务：尝试插入订单
              savepoint = await session.begin_nested()
              try:
                  order = Order(user_id=user.id, amount=100)
                  session.add(order)
                  # 提交子事务
                  await savepoint.commit()
              except Exception as e:
                  await savepoint.rollback()
                  print(f"子事务回滚: {e}")
              
              # 继续其他操作
              order2 = Order(user_id=user.id, amount=50)
              session.add(order2)
          
          await business_logic()
          
          # 4. 提交事务
          await session.commit()
          
      except Exception as e:
          # 5. 回滚事务
          await session.rollback()
          print(f"外层事务回滚: {e}")
          raise
      finally:
          # 6. 释放资源
          await session.close()
  ```

- 推荐使用 **`async with` 上下文管理代码块**，**自动管理**：

  核心作用：**离开 `async with` 代码块**时，如果**正常**，则**自动 `commit` 提交**，反之如果**报错**，则**自动 `rollback` 回滚**。

  ```python
  async def work21():
      async with AsyncSession(engine) as session: # 在这里，“概念” 上 Session 只是维护一个连接，而非隐式事务
          # 外层事务开始
          async with session.begin():
              try:
              	# 内层嵌套子事务（SAVEPOINT 保存点）
              	async with session.begin_nested():
                	   pass
                	   # ...业务逻辑...
                	   # 正常退出：子事务提交（保存点释放）
  			except Exception:
                  session.rollback()
              # ✅ 关键：捕获异常，子事务已自动回滚到保存点
              
          # 外层事务 session.begin() 上下文管理器会自动 commit 提交
  ```

等价于SQL：

```sql
BEGIN; -- 外层事务开始（Session() 开启的隐式事务）

...

SAVEPOINT sp_1; -- session.begin_nested()

... -- 子事务内...
 
ROLLBACK TO SAVEPOINT sp_1; -- 若子事务内发生异常，则回滚到 SAVEPOINT sp_1; 处，期间发生的操作全部失效

...

COMMIT; -- 外层事务提交
```

​	核心要点：嵌套子事务是**阶段性**的，相当于**在一整个事务流程中穿插了多个子事务**，若**子事务失败，则该阶段失效，不会影响到整体的外层大事务**。

### 示例

```python
async def work21():
    # 在这里，“概念” 上 Session 只是维护一个连接，而非隐式事务
    async with AsyncSession(engine) as session:
        # 外层事务开始
        async with session.begin():
            userdata = User(name="赵六", age=25)
            session.add(userdata)
			
            # ------------- 子事务区域 ------------
            try:
                # 内层嵌套子事务（SAVEPOINT 保存点）
                async with session.begin_nested():
                    order = Orders(status="pending")
                    session.add(order)

                    raise ValueError("订单校验失败")

            except Exception:
                # ⚠️ 捕获异常，回滚到子事务保存点（必写）
                session.rollback()
			# --------------失效-------------------
            
            # 外层事务继续操作
            user2 = User(name="周七", age=25)
            session.add(user2)

        # 外层事务若正常，则自动提交，否则自动回滚
        # Session 层面（隐式事务）
        result = await session.execute(select(User).where(
            or_(
                User.name == "赵六",
                User.name == "周七"
            )
        ))
        print(result.all())
        # [(User(name='赵六', age=25, id=110138),), (User(name='周七', age=25, id=110139),)]
        # 外层事务的所有操作都生效了，但子事务回滚了
```

## 事务隔离级别

在 SQLModel 中，每个连接基本都是以 **事务** 为基本单位的，所以要**在 `engine` 数据库引擎开启时配置数据库的事务隔离级别**。

### `isolation_level` 参数

- **`create_engine()`** 和 **`create_async_engine()` 数据库引擎**提供了一个 **`isolation_level` 参数**专门用于**配置事务隔离级别**。

```python
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
	url=<数据库连接 URL>,
    isolation_level="READ COMMITTED"  # <事务隔离级别>
)
```

#### 隔离级别选项

| 隔离级别                       | 说明                              |
| :----------------------------- | :-------------------------------- |
| **`READ COMMITTED` 读已提交**  | PostgreSQL 默认级别，**防止脏读** |
| **`REPEATABLE READ` 可重复读** | **防止脏读和不可重复读**          |
| **`SERIALIZABLE` 串行化**      | **最高隔离级别，完全串行化**      |
| **`AUTOCOMMIT` 自动提交**      | **每条语句自动提交，无事务包裹**  |

##### PostgreSQL 的隔离级别描述

- PostgreSQL 的**事务隔离级别**决定了**当多个事务并发访问相同数据时，它们如何相互交互**。

ANSI SQL 标准定义了四种隔离级别，但 PostgreSQL 只实现了**由上之下，越来越严格**的 3 种级别，但其底层行为比标准更严格：

| **隔离级别**                          | **脏读** | **不可重复读** | **幻读** | **序列化异常** |
| ------------------------------------- | -------- | -------------- | -------- | -------------- |
| **Read Uncommitted (读未提交)**       | ❌ 会发生 | ❌ 会发生       | ❌ 会发生 | ❌ 会发生       |
| **Read Committed (读已提交)【默认】** | ✅ 已解决 | ❌ 会发生       | ❌ 会发生 | ❌ 会发生       |
| **Repeatable Read (可重复读)**        | ✅ 已解决 | ✅ 已解决       | ⚠️ 注1    | ❌ 会发生       |
| **Serializable (串行化)**             | ✅ 已解决 | ✅ 已解决       | ✅ 已解决 | ✅ 已解决       |

> 注：PostgreSQL 中**没有真正的 `Read Uncommitted`（读未提交）**，**如果设置**为该级别，PG 会**自动将其升级为 `Read Committed`（读已提交）**。
>
> > ⚠️ **注1（关于可重复读与幻读）：** 在标准 SQL 规范中，RR 级别允许发生幻读。但在 **PostgreSQL** 和 **MySQL (InnoDB)** 的实际实现中，它们在 `Repeatable Read` 级别下就已经通过快照或锁机制**顺手把幻读也彻底解决了**。要想解决最后的“序列化异常”，才必须开启最高级别 `Serializable`。

##### 示例

- **`AUTOCOMMIT` 自动提交**：**事务不需要额外写 `commit()`了**，SQLModel 会**自动提交**给数据库去执行

  ```python
  engine = create_async_engine(
      url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
      echo=True,
      future=True
  )
  
  async def test():
      async with AsyncSession(engine) as session:
          # 查询
          result = await session.execute(
              text("UPDATE public.users SET name = :name WHERE id = :id;"),
              {
                  "name": "张三100",
                  "id": 1
              }
          )
          print(result.rowcount)
          
          # 以上代码不会更新生效，必须显式 commit() 提交才会生效
          '''
          结果：  1 | 张三10 |  18 | 男  | 上海
          '''
          
  
  # 设置为 AUTOCOMMIT 自动提交
  engine = create_async_engine(
      url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
      echo=True,
      future=True,
  
      isolation_level="AUTOCOMMIT",
  )
  
  async def test():
      async with AsyncSession(engine) as session:
          # 查询
          result = await session.execute(
              text("UPDATE public.users SET name = :name WHERE id = :id;"),
              {
                  "name": "张三100",
                  "id": 1
              }
          )
          print(result.rowcount)
          # 不需要额外手动写 commit() 提交，它会自动提交
          
          ''' 自动 commit 提交更新了
          结果：  1 | 张三100 |  18 | 男  | 上海
          '''
  ```

## SQLAlchemy 创建事务的 3 种方式

SQLModel 提供了 3 种创建事务的方式，它们由于**功能边界的不同**，主要应用场景也会有所不同：

> [!IMPORTANT]
>
> 注意：以下方式都提供了 **`commit()`、`rollback()`** 方法，可用于**显式控制事务**。

### `engine.begin()` 创建库表

核心描述：SQLModel (以及其底层的 SQLAlchemy) 中一个用于**管理数据库事务**的异步上下文管理器。

核心作用：**自动开启一个数据库事务，并在代码块执行完毕后，根据执行结果自动提交（`commit`）或回滚（`rollback`）事务；最后在离开 `with` 代码块时自动调用 `engine.close()` 关闭当前事务、归还连接**。

应用场景：**配合 `run_sync()` 方法**，在 Python 应用启动时**初始化数据库表结构**。

> [!IMPORTANT]
>
> **创建、删除**表：
>
> - **`SQLModel.medata` 元数据**：
>
>   ​	**所有继承自 `SQLModel` 类、且 `table=True` 的表类**都会被**注册到 `SQLModel.metadata` 中**，针对于**所有全部 `SQLModel` 表**的**一次性创建、删除**操作
>
>   - **`SQLModel.metadata.create_all()` 一次性创建全部 `SQLModel` 表**
>   - **`SQLModel.metadata.drop_all()`  一次性删除全部 `SQLModel` 表**
>
> - **`<SQLModel 表类>.__table__` 属性**：
>
>   ​	**每个继承自 `SQLModel` 类子类都会有一个 `__table__` 属性**，它是**针对于当前这张表的所有操作（增删改查）**
>
>   - **`<SQLModel 表类>.__table__.create()` 按需创建当前 `SQLModel` 表**
>   - **`<SQLModel 表类>.__table__.drop()` 按需删除当前 `SQLModel` 表**

```python
class <表类名>(SQLModel, table=True):
    ...
   
async def create_table():
    async with engine.begin() as conn: # 从数据库中获取一个连接，并立即发送 BEGIN; 开启一个事务
        # 在事务中运行同步的创建表操作
        await conn.run_sync(SQLModel.metadata.create_all) # 一次性创建所有表
       	# 发送 CREATE TABLE.... 语句

        # 或者

        await conn.run_sync(<表类名>.__table__.create, checkFirst=True) # 按需创建单表
        # 发送 CREATE TABLE.... 语句

    # 离开 with 代码块，自动调用 engine.close()  归还连接。
    # 若正常则自动 COMMIT; 提交，若有异常则自动 RAOLLBACK; 回滚
```

- **自动 `commit()` 提交** 或 **`rollback()` 回滚**：
  - 如果代码块**成功执行完毕，没有抛出任何异常**，事务会被**自动提交（`commit`）**，所有更改被永久保存到数据库
  - 如果代码块执行过程中**抛出了异常**，事务会被**自动回滚（`rollback`）**，所有更改都会被撤销，数据库状态恢复到事务开始之前，保证了数据的一致性
- **自动 `close()` 关闭事务、归还连接**

### `engine.connect()` 执行原始 SQL 语句

#### 隐式事务（隐式开启、显式手动提交）

核心描述：**从 ”连接池“ 中获取一个连接，并在遇到第一条 `execute()` 要实际用到数据库时，发送 `BEGIN;` 开启事务，直到最后遇到 `commit()` 发送 `COMMIT;` 指令，结束事务。**

核心功能：**配合 `execute()` 和 `text()` 方法**，更适合用于**原始 SQL 语句执行** 和 **解析 `Row` 原始行对象**。

> [!IMPORTANT]
>
> **手动显式 `commit` 提交、`rollback` 回滚**：
>
> - 如果**未显式 `commit` 提交**，则**自动发送一个 `ROLLBACK;` 回滚指令**
> - 如果**显式 `commit` 提交**，则**自动发送一个 `COMMIT;` 提交指令**
>
> 之后，**自动调用 `close()` 关闭当前事务，并断开/归还当前连接**

- 只有在**第一次执行 `execute()` 实际用到数据库**时才会被**发送 `BEGIN;` 开启事务**。

```python
async def test():
    async with engine.connect() as connection: # 从 “连接池” 中获取一个连接
        # 在这里还没有任何操作，所以不会开启事务
        ...
        
        await connection.execute(text("SELECT * FROM public.users;")) 
        # 发送一条 BEGIN; SELECT * FROM public.users; 指令给数据库执行
        ...
        
        # 显式提交，关闭事务
        await connection.commit() #  发送 COMMIT; 确认指令
        # 如果未显式提交，则在连接关闭时自动 ROLLBACK; 回滚，关闭当前事务，并断开/归还连接
	
    # 离开 async with 代码块 会隐式自动调用 close() 方法...
```

##### 示例

- **未显式 `commit()` 提交，则自动 `ROLLBACK;` 回滚**：

  ```python
  # engine.connect() 连接池操作
  async def connection():
      async with engine.connect() as connection:
          await connection.execute(text("INSERT INTO public.session_test (name) VALUES ('test2')"))
  
          # 没有显式 `commit()` 提交
  
      # 离开 with 语句块，自动执行 ROLLBACK; 回滚
  
  '''
  2026-07-05 00:40:30,696 INFO sqlalchemy.engine.Engine BEGIN (implicit)  <--- 开启了一个隐式事务
  2026-07-05 00:40:30,697 INFO sqlalchemy.engine.Engine INSERT INTO public.session_test (name) VALUES ('test2')
  2026-07-05 00:40:30,697 INFO sqlalchemy.engine.Engine [generated in 0.00026s] ()
  2026-07-05 00:40:30,701 INFO sqlalchemy.engine.Engine ROLLBACK <--- 没有 commit，则回滚，操作失效		
  '''
  ```

- **显式 `commit()` 提交，发送 `COMMIT;` 指令**：

  ```python
  # engine.connect() 连接池操作
  async def execute_test():
      async with engine.connect() as conn:
          result = await conn.execute(text("select * from session_test"))
          print(result.all())
          
          # 显式提交，关闭事务
          await conn.commit() #  发送 COMMIT; 确认指令，数据库端持久化存储存储
          # 如果未显式提交，则在连接关闭时自动 ROLLBACK; 回滚，关闭当前事务，并断开/归还连接
          
      # 离开 with 代码块时，自动调用 close，释放连接归还给连接池中
          
  '''
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine BEGIN (implicit)  <--- 开启了一个事务
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine INSERT INTO public.session_test (name) VALUES ('test2')
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine [generated in 0.00035s] ()
  2026-07-05 00:45:21,518 INFO sqlalchemy.engine.Engine COMMIT	<--- 显式 commit
  '''
  ```

#### `.begin()` 显式控制（自动开启、自动提交）

核心作用：**离开 `async with` 代码块**时，如果**正常**，则**自动 `commit` 提交**，反之如果**报错**，则**自动 `rollback` 回滚**，最后**自动调用 `connection.close()` 关闭当前事务，归还连接**。

```python
async def with_transaction():
    async with engine.connect() as connection:
        async with connection.begin():
            ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用

    # 离开 with 语句块，正常的话自动执行 commit() 提交 ，若报错则自动执行 rollback() 回滚
    # 最后自动调用 connection.close() 关闭当前事务，归还连接
```

### `AsyncSession(engine)` ORM 对象

| **特性**     | **engine.connect() (连接)**                            | **Session(engine) (会话)**                        |
| ------------ | ------------------------------------------------------ | ------------------------------------------------- |
| **抽象层级** | **底层 (Low-level)**                                   | **高层 (High-level)**                             |
| **主要用途** | 执行**原生 SQL、DDL** 操作、**性能要求极高**的批量操作 | **ORM 对象的 CRUD、ORM 模型映射**、追踪对象状态   |
| **返回值**   | 返回原始的**数据行 (Row objects)**                     | 返回 SQLModel 的**模型实例对象 (Instances)**      |
| **事务管理** | 默认**自动管理生命周期，使用 `conn.commit()`**         | 默认**自动管理生命周期，使用 `session.commit()`** |

#### 隐式事务（隐式开启、显式手动提交）

> [!IMPORTANT]
>
> **手动显式 `commit` 提交、`rollback` 回滚**：
>
> - 如果**未显式 `commit` 提交**，则**自动发送一个 `ROLLBACK;` 回滚指令**
> - 如果**显式 `commit` 提交**，则**自动发送一个 `COMMIT;` 提交指令**
>
> 之后，**自动调用 `close()` 关闭当前事务，并断开/归还当前连接**

- 只有在**第一次实际用到数据库**时才会被**发送 `BEGIN;` 开启事务**。

  - **数据更新、事务控制**：**`commit()`、`rollback()`**
  - 数据**查询**：**`exec()`、`execute()`**

##### `exec()`、`execute()` 数据查询

核心描述：**遇到 `exec()` 或 `execute()` 时，立即从 ”连接池“ 中获取一个连接，并自动开启一个事务，返回查询结果。**

核心功能：**配合 `exec()` 方法**，更适合用于**SQLAlchemy 表模型类（行记录）的解析与映射**。

```python
async def test():
    async with AsyncSession(engine) as session: # 从 “连接池” 中获取一个连接
        # 在这里还没有任何操作，所以不会开启事务
        ...
        
        await session.exec(select(Users)) 
        # 发送一条 BEGIN; SELECT * FROM xxx.users; 指令给数据库执行
        ...
        
        # 显式提交，关闭事务
        await session.commit() #  发送 COMMIT; 确认指令，数据库端持久化存储存储
        # 如果未显式提交，则在连接关闭时自动 ROLLBACK; 回滚，关闭当前事务，并断开/归还连接
	
    # 离开 async with 代码块 会隐式自动调用 close() 方法...
```

###### 示例

- **未显式 `commit()` 提交，则自动 `ROLLBACK;` 回滚**：

  ```python
  # AsyncSession() 会话操作
  async def session_connection():
      async with AsyncSession(engine) as session:
         await session.exec(SessionTest(name="test2"))
  
          # 没有显式 `commit()` 提交
  
      # 离开 with 语句块，自动执行 ROLLBACK; 回滚
  
  '''
  2026-07-05 00:44:03,089 INFO sqlalchemy.engine.Engine BEGIN (implicit)  <--- 开启了一个事务
  2026-07-05 00:44:03,090 INFO sqlalchemy.engine.Engine INSERT INTO public.session_test (name) VALUES ('test2')
  2026-07-05 00:44:03,090 INFO sqlalchemy.engine.Engine [generated in 0.00014s] ()
  2026-07-05 00:44:03,093 INFO sqlalchemy.engine.Engine ROLLBACK <--- 没有 commit，则回滚，操作失效
  '''
  ```

- **显式 `commit()` 提交，发送 `COMMIT;` 指令**：

  ```python
  async def session_connection():
      async with AsyncSession(engine) as session:
          await session.exec(SessionTest(name="test2"))
  
          await session.commit()
          # 显式 commit 提交，所有该事务的操作生效，发送 COMMIT; 确认指令 数据库端持久化存储存储
  
      # 离开 with 代码块时，自动调用 close，释放连接归还给连接池中
  
  '''
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine BEGIN (implicit)  <--- 开启了一个事务
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine INSERT INTO public.session_test (name) VALUES ('test2')
  2026-07-05 00:45:21,515 INFO sqlalchemy.engine.Engine [generated in 0.00035s] ()
  2026-07-05 00:45:21,518 INFO sqlalchemy.engine.Engine COMMIT	<--- 显式 commit
  '''
  ```

##### 数据更新

核心描述：**先把所有对于 ORM 模型对象的 `add()` 插入、`delete()` 删除、`xxx.xxx="xxx"` 更新等操作记录到内存中，并生成对应的 `INSERT\DELTE\UPDATE` SQL 指令；直到遇到 `commit()` 再发送 `BEGIN;` 指令和 积攒的所有 `INSERT\UPDATE\DELETE` 指令一次性提交给数据库执行。** 

```python
async def test():
    async with AsyncSession(engine) as session:
        # 内存操作
        session.add(Hero(name="Superman"))  # 生成 INSERT，无连接
        hero = await session.get(Hero, 1)
        hero.name = "New Name"              # 标记为 dirty，生成 UPDATE

        session.delete(hero)	# 生成 DELETE

        # commit 时统一发送
        await session.commit()
        # 实际发送：
        # 1. 获取连接
        # 2. BEGIN;
        # 3. INSERT INTO hero VALUES (...);
        # 4. UPDATE hero SET name='New Name' WHERE id=1;
        # 5. DELETE FROM hero;
        # 5. COMMIT;
        
        # 如果未显式提交，则在连接关闭时自动 ROLLBACK; 回滚，关闭当前事务，并断开/归还连接
        
    # 离开 async with 代码块 会隐式自动调用 close() 方法...
```

#### `.begin()` 显式控制事务（自动开启、自动提交）

核心作用：**离开 `async with` 代码块**时，如果**正常**，则**自动 `commit` 提交**，反之如果**报错**，则**自动 `rollback` 回滚**，最后**自动调用 `session.close()` 关闭当前事务，归还连接**。

```python
async def with_transaction():
    async with AsyncSession(engine) as session:
        async with session.begin():
            ...  # 所有的操作都会被记录到事务中，直到 commit() 或者 rollback() 调用

    # 离开 with 语句块，正常的话自动执行 commit() 提交 ，若报错则自动执行 rollback() 回滚
    # 最后自动调用 session.close() 关闭当前事务，归还连接
```

### 核心总结

#### `begin()` 嵌套记忆法（自动挡 vs 手动挡）

- **不加 `begin()` = “手动挡”** 🕹️
  - 必须在末尾亲手挂挡：`await conn.commit()` 或 `await session.commit()`，否则到头来一场空（自动回滚）。
- **加了 `async with xxx.begin()` = “自动挡”** 🚗
  - 只要在 `begin()` 的缩进块里顺顺利利走到头，它就**自动帮你 `COMMIT`**；如果中间报错了，它立马**自动帮你 `ROLLBACK`**。

#### 决策树

```css
你的需求是什么？
│
├─ 建表/DDL操作 → 用 engine.begin()
│
├─ 执行原生SQL → 用 engine.connect()
│   ├─ 需要自动提交 → 加 .begin()
│   └─ 需要手动控制 → 自己 commit()
│
└─ ORM对象操作 → 用 AsyncSession
    ├─ 需要自动提交 → 加 .begin()
    └─ 需要手动控制 → 自己 commit()
```

#### 三大核心事务模式

| 模式                       | 语法                                          | 适用场景                | 事务控制                          |
| :------------------------- | :-------------------------------------------- | :---------------------- | :-------------------------------- |
| **`engine.begin()`**       | `async with engine.begin() as conn:`          | 建表、DDL操作           | **自动挡**：自动`COMMIT/ROLLBACK` |
| **`engine.connect()`**     | `async with engine.connect() as conn:`        | 原生SQL、高性能批量操作 | **手动挡**：需显式commit          |
| **`AsyncSession(engine)`** | `async with AsyncSession(engine) as session:` | ORM增删改查、对象追踪   | **手动挡**：需显式commit          |

#### 核心执行规则

##### 1. BEGIN 的发送时机

```css
┌─────────────────────────────────────────────────────────────┐
│  BEGIN 在"第一次实际数据库操作"时发送                        │
├─────────────────────────────────────────────────────────────┤
│  • 纯增删改操作 → commit() 时发送 BEGIN                    │
│  • 有 SELECT 查询 → execute()/exec() 时发送 BEGIN          │
│  • engine.begin() → 立即发送 BEGIN                         │
└─────────────────────────────────────────────────────────────┘
```

##### 2. commit 的最终动作

```css
┌─────────────────────────────────────────────────────────────┐
│  commit() 一定发送 COMMIT，但不一定发送 BEGIN              │
├─────────────────────────────────────────────────────────────┤
│  • 如果 BEGIN 已发送 → 只发送 COMMIT                      │
│  • 如果 BEGIN 未发送 → 先发送 BEGIN，再发送SQL，再COMMIT  │
└─────────────────────────────────────────────────────────────┘
```

##### 3. 未 commit 的后果

```css
未显式 commit → 离开 with 块时自动 ROLLBACK → 所有修改失效
```

#### Session 的内存积攒机制

```python
async with AsyncSession(engine) as session:
    # ─── 纯内存操作，无网络IO ───
    session.add(new_hero)           # 生成 INSERT，状态: pending
    hero.name = "New Name"          # 生成 UPDATE，状态: dirty  
    session.delete(old_hero)        # 生成 DELETE，状态: deleted
    
    # ─── 提交时批量发送 ───
    await session.commit()
    # 网络实际发送：
    # 1. BEGIN; (如果尚未发送)
    # 2. INSERT ...;
    # 3. UPDATE ...;
    # 4. DELETE ...;
    # 5. COMMIT;
```

**核心口诀**：`add`/`delete`/改属性 → **内存记账**；`commit` → **一笔清算**

#### 核心对比

| 方式                   | 记忆口诀                                             |
| :--------------------- | :--------------------------------------------------- |
| **`engine.begin()`**   | 自动挡：进去自动开，出来自动交                       |
| **`engine.connect()`** | 手动挡：自己挂挡（commit），忘挂就白干（rollback）   |
| **`AsyncSession`**     | 手动挡 + 自动记账：先记在脑子里，commit 时一口说出来 |

# FastAPI 依赖注入（Depends）

在 FastAPI 中，推荐**使用 `yield` 配合依赖注入，Session 会话的生命周期完全由框架托管**。

- FastAPI 会确保每个请求拥有一个**独立的 Session 事务上下文**，并在**请求结束**时**自动将连接归还给连接池**。

```python
from typing import Generator
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

app = FastAPI()
engine = create_async_engine("postgresql://...", pool_size=20, max_overflow=10)

# 创建 AsyncSession 异步会话工厂（必须手动 commit 提交）
SessionFactory = async_sessionmaker[AsyncSession](
    bind=engine,  # 绑定数据库连接池引擎
    expire_on_commit=False,  # 事务提交后不标记对象状态为 “Expired” 过期
    autoflush=True,  # 自动 flush() 刷新（在执行 commit()、execute() 之前）
    class_=AsyncSession,  # 指定会话类
)


# 创建 Session 数据库连接会话依赖注入函数，返回 AsyncSession 对象，由 FastAPI 的 Depends() 自动管理
async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with SessionFactory() as session:
        yield session  # 将 session 借给 FastAPI 路由函数使用
    # 👈 当 HTTP 请求结束、响应返回给用户后，代码自动走到这里，Session 关闭
    

@app.post("/heroes/")
def create_hero(hero: Hero, session: Session = Depends(get_session)):
    try:
        session.add(hero)
        session.commit()  # 显式提交事务
        session.refresh(hero)
        return hero
    except Exception as e:
        session.rollback()  # 报错则回滚
        raise HTTPException(status_code=400, detail="Transaction cancelled")
```

**长耗时任务及时关闭**：如果一个函数里有高耗时的外部 API 请求，**不要**让 Session 一直开着占用数据库连接池。可以先开 Session 查数据 -> 关闭 Session -> 请求 API -> 再开 Session 写数据。

