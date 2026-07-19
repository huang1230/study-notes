# 基本概念

​	**SQLModel** 是由 FastAPI 的作者 Tiangolo 开发的一个 **Python ORM（对象关系映射）库**。

​	它巧妙地将 **Python 类型注解（Type Hints）**、**Pydantic**（用于**数据验证**）和 **SQLAlchemy**（用于**数据库交互**）三者结合在一起，使得 SQLModel 被设计为更直观、易用、高度兼容且健壮。

​	换句话说，在**基于 SQLAlchemy 的基础之上**使用 **Python 类型注解** 与 **Pydantic** 进行了**数据模型的封装、校验**。

核心特点：

- **编写直观**：出色的编辑器支持。自动补全无处不在。减少调试时间。设计易于使用和学习。减少阅读文档的时间
- **易于使用**：它具有合理的默认值，并在底层做了大量工作以简化编写的代码
- **兼容性强**：它被设计为与 **FastAPI**、Pydantic 和 SQLAlchemy 兼容
- **可扩展**：拥有 SQLAlchemy 和 Pydantic 的所有底层功能
- **简洁**：最小化代码重复。单个类型注解完成大量工作。无需在 SQLAlchemy 和 Pydantic 中重复模型

> 在传统的 Python Web 开发中，通常需要写两套模型：一套 Pydantic 模型用来验证 API 的输入输出，一套 SQLAlchemy 模型用来定义数据库表。这经常导致重复代码。
>
> 而 SQLModel 的核心哲学就是：**一份代码，双重复用**。

## 与 SQLAlchemy 的关系

- **SQLModel** 是**建立在 SQLAlchemy 之上的一个“高级外壳”**，它的核心目的是**把 SQLAlchemy 和 Pydantic 完美结合起来**。

核心关系：承上启下

- **SQLAlchemy**：Python 数据库 ORM（对象关系映射）领域的“老大哥”。功能极其强大、历史悠久、底层生态无所不包，但它的类型提示（Type Hinting）在早期版本并不完美，且定义模型时需要写很多专有语法。
- **Pydantic**：Python 的数据校验和序列化神器（FastAPI 的基石）。它能轻松把 JSON 转换成 Python 对象，并进行严格的类型检查。
- **SQLModel**：由 FastAPI 的作者 Tiangolo 开发。他的想法很简单——*“为什么我定义一个数据库模型要用 SQLAlchemy 写一遍，定义前端交互的 DTO（数据传输对象）又要用 Pydantic 写一遍？”* 于是他写了 SQLModel，让**一个类同时继承 Pydantic 和 SQLAlchemy 的能力**。

简而言之：
$$
SQLModel = SQLAlchemy + Pydantic
$$

> [!IMPORTANT]
>
> ​	SQLModel 简化了基础的增删改查（CRUD）以及与 Pydantic 的类型融合。但是，当面对企业级极其复杂的**多表多条件联查（Join）、窗口函数、复杂聚合、子查询**时，SQLModel 的高级语法其实就是纯粹的 SQLAlchemy。

### 核心区别对比

虽然 SQLModel 底层就是 SQLAlchemy，但它们在开发体验上有很大的不同：

| **特性**                      | **SQLAlchemy (通常指 2.0+)**                                 | **SQLModel**                                              |
| ----------------------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| **定位**                      | 底层、全能的工业级 ORM 框架                                  | 现代、现代、追求开发效率的 ORM 包装器                     |
| **数据校验**                  | 不具备原生的数据校验功能                                     | 原生继承 Pydantic，自带严格的数据校验                     |
| **代码复用性**                | **数据库模型**和 **API 的 Request/Response 模型**通常需要**分开写** | 一个**模型**可以**同时当做数据库表和 API 数据校验器使用** |
| **类型提示 (Editor Support)** | 2.0 版本大有改善，但某些复杂场景下 IDE 提示仍较繁琐          | 极度对 IDE 友好，自动补全和类型检查体验极佳               |
| **学习曲线**                  | 概念极多（Session、Engine、Mapped、relationships），较陡峭   | 语法非常现代化，开箱即用，对新手极度友好                  |
| **生态与大厂支持**            | 几乎是 Python 业界的标准，所有主流数据库和迁移工具（Alembic）完美支持 | 相对年轻，主要活跃在 FastAPI 生态圈中                     |

### 代码直观对比

#### SQLAlchemy（2.0）

```python
from sqlalchemy import String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    age: Mapped[int | None] = mapped_column(default=None)
```

核心痛点：需要再写一个 `UserCreate()` 和一个 `UserOut()` 分别对应处理网络请求**输入与输出**的模型。

#### SQLModel

```python
from sqlmodel import Field, SQLModel

class User(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str = Field(index=True)
    age: int | None = Field(default=None)
```

亮点：`User` 类**既可以作为 SQLAlchemy 的表去生成数据库**，也**可以作为 FastAPI 的 `resonse_model` 当做 API 接口的响应结果模型**；如果需要**专门的输入/输出模型**，只需**继承自 `User` 类并设 `table=False`**，在其之上进行**扩展、限制**即可。

### 总结

- **SQLModel 并没有取代 SQLAlchemy**。当**使用 SQLModel 执行查询**时（例如 `select(User)`），**调用的**其实就是**封装后的 SQLAlchemy 表达式**。甚至在复杂的场景下，依然要直接导入 SQLAlchemy 的原生函数来用
- **什么时候选 SQLModel？** 如果正在开发一个 **FastAPI 项目**，或者极度依赖 **Pydantic 进行数据校验**，并且希望写更少的重复代码、享受丝滑的 IDE 自动补全，首选 SQLModel
- **什么时候选 SQLAlchemy？** 如果项目是大型企业级应用、有极其复杂的数据库大厂架构（如复杂的联表、分库分表、非标准优化），或者不希望代码强绑定 Pydantic 的设计哲学，那么直接使用功能最完整的 SQLAlchemy 是更稳妥的选择

### 安装、下载

由于 **SQLModel** 基于 **Pydantic** 和 **SQLAlchemy**，因此它需要它们。当安装 SQLModel 时，它们将自动安装。

```sh
$pip install sqlmodel
```

# 数据库连接引擎

## 创建数据库连接引擎

​	SQLModel 通过 **SQLAlchemy** 提供的 **`create_engine()` 或 `create_async_engine()` 内置函数**来**创建一个数据库连接引擎**，返回一个**处理与数据库通信的对象**。

### `create_engine()` 同步数据库引擎 

#### 基本语法

```python
from sqlmodel import create_engine

# 创建并返回一个同步数据库连接对象
engine = create_engine(
    url: str, # <数据库驱动连接URL> 传入一个指定数据库驱动的连接 URL
    echo: True | False, # 是否回显数据库操作 SQL 语句
    future: True | False = True # 使用最新的 SQLAlchemy 1.4 和未来的 2.0 风格
)
```

​	核心作用：传入**一个 `url` 数据库连接驱动的 URL 地址**，用于 **Python 通过数据库驱动程序连接到指定物理主机上的数据库引擎**，并开始操作它。

> 关键点：使用 **`create_engine()`** 创建的**同步数据库连接引擎**，**必须在同步环境下执行，必须使用 `def` 定义与执行函数**。

##### 核心参数

- **`url`：同步数据库驱动连接 URL 字符串**
- **`echo= True | False`**：是否**在终端上显示打印所有执行的 SQL 语句**，这有助于了解正在发生的事情
- **`future=True`**：是否**使用最新的 SQLAlchemy** 1.4 和未来的 2.0 风格，默认为 True

### `create_async_engine()` 异步数据库引擎

#### 基本语法

如果想要**异步连接一个数据库**，则需要使用 **`sqlalchemy.ext.asyncio.create_async_engine` 异步数据库连接函数**来实现，这对于高并发场景非常有用：

```python
from sqlalchemy.ext.asyncio import create_async_engine  # 异步数据库连接引擎

# 创建并返回一个异步数据库连接对象
engine = create_async_engine(
    url: str, # <数据库驱动连接URL>
    echo: True | False, # 是否回显数据库操作 SQL 语句
    future: True | False = True # 使用最新的 SQLAlchemy 1.4 和未来的 2.0 风格
)
```

​	核心作用：传入**一个 `url` 数据库连接驱动的 URL 地址**，用于 **Python 通过数据库驱动程序连接到指定物理主机上的数据库引擎**，并开始操作它。

> 关键点：使用 **`create_async_engine()`** 创建的**异步数据库连接引擎**，**必须在 `asyncio` 异步协程环境下执行，必须使用 `async/await` 定义与执行协程函数**。

##### 核心参数

- **`url`：异步数据库驱动连接 URL 字符串**
- **`echo= True | False`**：是否**在终端上显示打印所有执行的 SQL 语句**，这有助于了解正在发生的事情
- **`future=True`**：是否**使用最新的 SQLAlchemy** 1.4 和未来的 2.0 风格，默认为 True

### 同步 vs 异步

在选择 `create_engine` 还是 `create_async_engine` 时，核心取决于**应用架构**以及所使用的**Web 框架/异步库**。

两者最本质的区别在于：一个**是同步（阻塞）**的，另一个是**异步（非阻塞）**的。

| **场景**              | **推荐使用**          | **常见技术栈**                                               |
| --------------------- | --------------------- | ------------------------------------------------------------ |
| **异步 Web 框架**     | `create_async_engine` | FastAPI, Sanic, Tornado, BlackSheep                          |
| **传统同步 Web 框架** | `create_engine`       | Flask, Django (传统模式), FastAPI (如果全部写 `def` 而非 `async def`) |
| **定时任务 / 脚本**   | `create_engine`       | Celery, APScheduler, 数据分析/迁移脚本 (Pandas/Alembic)      |
| **数据科学 / 脚本**   | `create_engine`       | Jupyter Notebook, 纯 Python 自动化脚本                       |

## 数据库连接驱动（PostgreSQL）

在 Python 架构（如 **SQLAlchemy**）中，通常会提供有以下 2 个数据库连接驱动（以 **PostgreSQL 数据库为例**）：

- **`psycopg2`、`psycopg`：传统的同步数据库连接驱动**
- **`asyncpg`：异步数据库连接驱动**

在**高并发**场景下，**强烈建议**使用 `asyncpg` 库来**异步连接数据库**！

> [!IMPORTANT]
>
> 需额外使用 `pip install` 安装 `psycopg` 或 `asyncpg` 第三方库：
>
> ```sh
> $pip install asyncpg
> ```

##### 核心对比（同步 vs 异步）

| **特性**     | 异步模式                                                     | 同步模式                                                     |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **工作模式** | **异步（Asynchronous）**                                     | **同步（Synchronous / Blocking）**                           |
| **底层驱动** | **`asyncpg`**                                                | **`psycopg2` 或 `psycopg` (默认)**                           |
| **代码阻塞** | **不阻塞**。<br />当**程序等待数据库返回数据的期间**，CPU **可以去处理其他用户的请求**。 | **阻塞**。<br />**程序发起数据库查询后**，必须**死等结果返回**，期间什么也干不了 |
| **适用场景** | **高并发**、使用 **FastAPI 等异步框架**的项目。              | 传统的**同步框架（如 Django, Flask）**或**简单的脚本**       |
| **执行速度** | 目前 Python 中**性能最快的 PostgreSQL 驱动之一**             | 性能虽然**稳定**，但在**高并发下吞吐量不如 `asyncpg`**       |

> [!WARNING]
>
> **⚠️ 代码报错风险**
>
> 如果在编写 **异步代码**（**使用了 `async def` 和 `await`**），却在**连接字符串里删掉了 `+asyncpg`**：
>
> > ❌ **结果：** **程序运行到数据库操作时会直接报错**。因为**默认的同步驱动（`psycopg2`）不支持 `await` 关键字，无法在异步事件循环（Event Loop）中正常工作**。

##### 数据库连接字符串

核心描述：每个受支持的数据库都有自己的 URL 类型。专门用于**在编程语言（如 Python）中**，**自动寻找**指定安装的**数据库驱动**去**连接到指定数据库**。

> 支持的数据库驱动列表文档：https://docs.sqlalchemy.org/en/14/core/engines.html

标准格式：

```css
create_engine("<协议>://<用户名>:<密码>@<主机IP地址>:<端口号>/<数据库名>") 	/*同步数据库连接驱动*/

create_async_engine("<协议>://<用户名>:<密码>@<主机IP地址>:<端口号>/<数据库名>") /*异步数据库连接驱动*/
```

核心作用：**告诉后端程序**（比如使用 SQLAlchemy 或 Tortoise ORM 的 Python 项目）**应该去哪里、用什么身份、以什么方式（异步）去访问数据库**。

> [!NOTE]
>
> 以 **PostgreSQL 数据库**为例，提供的驱动连接字符串如下：
>
> - **同步连接（`psycopg2`）**：
>
>   关键点：操作数据库使用的 `def` 函数**禁止使用 `async\await` 关键字**！
>
>   ```css
>   create_engine("postgresql+psycopg2://<用户名>:<密码>@<主机IP地址 | localhost>:<端口号 | 5432>/<数据库名>")
>   ```
>
>   - **`postgresql+psycopg2`**：**指定数据库驱动（Driver）**。
>
>     ​	告诉程序使用 **PostgreSQL** 数据库，并指定通过 **`psycopg2`** 这个**同步驱动库**来建立连接。
>
>   - **`5432`：PostgreSQL 数据库进程默认端口**
>
> - **异步连接（`asyncpg`）**：
>
>   ```css
>   create_async_engine("postgresql+asyncpg://<用户名>:<密码>@<主机IP地址 | localhost>:<端口号 | 5432>/<数据库名>")
>   ```
>
>   - **`postgresql+asyncpg`**：**指定数据库驱动（Driver）**。
>
>     ​	告诉程序使用 **PostgreSQL** 数据库，并指定通过 **`asyncpg`** 这个**异步驱动库**来建立连接。
>
>   - **`5432`：PostgreSQL 数据库进程默认端口**
>
> > 切换行为：如果**不指定 `+asyncpg` 异步驱动**，系统会**默认寻找并切换为使用 `psycopg2` 同步驱动**。

## 工程化配置

> [!IMPORTANT]
>
> 通常在**生产环境**中，为了**统一构建与方便管理数据库资源的相关配置参数**，一般都需要额外建立以下配置文件：
>
> ```python
> app/
> |---- db/	# 持久层模块
> |--------> config.py	# 数据库持久层配置文件
> |...
> |
> |---- .env # 环境变量配置文件
> ```
>
> - **创建一个数据持久层模块（存储与数据库资源操作的 `.py` 模块文件）**：
>
>   - **`config.py` 配置文件（数据库持久层模块）**：
>
>     ​	通过**引用 `.env` 或其他配置文件的参数，通过统一构建的方式，产出一个配置对象并提供给外部使用**
>
> - **`.env` 环境变量文件（项目根目录）**：
>
>   ​	用于**编写一些项目所需的静态资源配置参数**，并且**编写在 `.gitignore` 文件中，禁止上传到 Git 上**
>
> 以此实现一个**高内聚、低耦合**的工程化配置。

### `.env` 环境变量文件

作用：通常放置于项目根目录下，用于编写一些项目所需的静态资源配置参数，并且编写在 `.gitignore` 文件中，禁止上传到 Git 。

```apl
DATABASE_URL="postgresql+asyncpg://<用户名>:<密码>@<主机IP地址 | localhost>:<端口号 | 5432>/<数据库名>"
```

### `pydantic-settings` 库

Python 提供了一个 `**pydantic-settings`** 第三方库，可以通过 **Pydantic 模型类** 的方式来**管理 Python 项目的环境变量配置**。

```sh
$pip install pydantic-settings
```

`pydantic-settings` 库提供了如下 2 个类：

#### **`BaseSettings` 基础设置类**

##### 语法

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings): # 默认对外导出
	<配置参数名>: <数据类型>
    ...
```

##### 核心机制

1. 在数据持久层模块（单独的一个文件夹）中创建一个 **`config.py` 项目配置管理文件**，在其中创建一个**子类**并**继承 `BaseSettings` 基础设置类**，该子类便**拥有了 Pydantic 模型配置类 的特性**，可以实现一些**参数验证处理**...
2. **在 `BaseSettings` 的实现子类中**，通过**定义一系列类属性**，通过统一构建的方式，产出一个 `Settings` 配置子类的实例，表示**该 `config.py` 能对外暴露的一些项目所需配置参数**
3. **其他 `.py` 文件**可以**通过 `from ... import` 导入该模块文件**，以**类实例**的形式**读取 `BaseSettings` 配置子类中的属性（项目配置参数）**

##### 示例

`config.py` 配置文件：

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings): # 默认对外导出
	<配置参数名>: <数据类型>

Config = Settings()
```

其他 `.py` 文件：

```python
from db.config import Config


Config.<配置参数名（类属性）> # 读取该配置子类中定义的相关配置参数（类属性）
```

#### **`SettingsConfigDict` 配置文件读取映射类**

核心描述：如果需要**从某个静态配置文件（如 `.env` 环境变量文件）中读取相关的静态配置参数**，并**将其转化为 Python 字典模型**，可以使用 **`SettingsConfigDict` 类**来实现。

##### 语法

```python
from pydantic_settings import BaseSettings
from pydantic import SettingsConfigDict

class Settings(BaseSettings): # 默认对外导出
	<配置参数名>: <数据类型>
    ...
    	
    model_config = SettingsConfigDict(
        # .env 配置文件相关
        env_prefix: str = ..., 				 # 键名前缀过滤（可选）
        env_file: DotenvType | None = ...,	 # 指定 Pydantic 模型去自动读取一个或多个 .env 文件来加载对应的变量配置
        env_file_encoding: str | None = ..., # 文件编码格式（可选）
        case_sensitive: True | False		 # 是否大小写敏感
		...
    )
```

核心机制：`SettingsConfigDict` 会**根据 `env_file` 属性找到在项目根目录下对应的 `.env` 静态配置文件**，并**依次读取映射为一个 Python 字典对象**。

- 核心作用：可以实现**配置 <环境变量>与 Pydantic 配置模型类（`BaseSettings`）之间的字段映射与解析行为**。

> 注意点：**`.env` 文件中的键名**必须**与 Pydantic 模型的字段名相同**，否则**无法建立对应的映射关系！**

##### 关键参数

###### `env_file` 指定配置文件目录

这是最常用的功能。可以指定模型去读取一个或多个 `.env` 文件来加载配置。

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class AppConfig(BaseSettings):
    # 自动从 .env 文件中读取对应的变量
    model_config = SettingsConfigDict(env_file='.env', env_file_encoding='utf-8')
    
    database_url: str
    secret_key: str
```

> - **`env_file`**：`str | Path | tuple | None`：指定 `.env` 文件的路径。如果是元组，**后面的文件内容会覆盖前面的（实现多环境配置）**。

###### `env_prefix` 环境变量名前缀过滤

为了**防止应用的环境变量与系统的其他环境变量冲突**，通常会**给应用的变量加上前缀（例如 `APP_`）**。

`env_prefix` 可以**在读取时自动加上这个前缀**，但在代码中访问时保持简洁。

```python
# 假设系统环境变量中存在：APP_DATABASE_URL="localhost"
class AppConfig(BaseSettings):
    model_config = SettingsConfigDict(env_prefix='APP_')
    
    # 实际匹配的是环境变量中的 APP_DATABASE_URL
    database_url: str 

config = AppConfig()
print(config.database_url) # 输出: localhost
```

###### `case_sensitive` 控制大小写敏感

默认情况下，Pydantic Settings 对环境变量的大小写**不敏感**（即**环境变量叫 `DATABASE_URL` 或 `database_url` 都能匹配到代码中的 `database_url` 字段**）。如果希望**严格区分大小写，可以开启 `case_sensitive`。**

```python
model_config = SettingsConfigDict(case_sensitive=True)
```

##### 核心机制

1. Pydantic 模型类可以通过 **`model_config` 属性**来**调整模型的行为**；例如不允许未知字段传入，或者支持 ORM 模型

   ```python
   class X(BaseModel):
       <类属性字段>: <数据类型>
   
       model_config = {
           "extra": "forbid",           
           # allow  -- 忽略额外传入的多余字段
           # forbid -- 禁止额外传入模型中没有定义的字段，直接报错
           # ignore -- 允许额外传入模型中没有定义的字段，则统统收下，并打包在一起
           "str_strip_whitespace": True # 自动去除字符串前后的空格
       }
   ```

2. 将 **`model_config` 属性赋值为 `SettingsConfigDict`**，那么该 **Pydantic 模型类将得到一个 Python 字典对象**

3. 该 Python 字典对象内部存储的是**从某个静态配置文件中（如 `.env` 环境变量文件）提取的键值对映射关系**

##### 多环境切换

`SettingsConfigDict` 的强大之处在于可以通过传入元组，轻松实现**“本地默认配置 + 生产环境动态覆盖”**的逻辑：

```python
import os
from pydantic_settings import BaseSettings, SettingsConfigDict

# 假设通过当前环境的 ENV 变量来决定是生产还是测试
env_state = os.getenv("ENV", "development") 

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        # 优先读取后者的配置。如果 .env.production 存在，它会覆盖 .env 的同名变量
        env_file=('.env', f'.env.{env_state}'),
        env_file_encoding='utf-8',
        env_prefix='MYAPP_'
    )

    db_host: str
    db_port: int = 3306
```

### 示例

```python
app/
|---- db/	# 持久层模块 
|--------> connection.py		# 数据库相关操作代码文件
|...
|---- config.py		  # 数据库持久层配置文件
|---- server.py		  # 主应用入口
|---- .env 			  # 开发环境变量配置文件
|---- .env.production # 生产环境变量配置文件
```

- `.env` 环境变量文件：

  ```ini
  DB_DATABASE_URL=postgresql+asyncpg://postgres:123456@localhost:5432/test
  DB_HOST="127.0.0.1"
  ```

- `config.py` 配置模块：

  ```python
  # 项目配置文件相关代码
  
  import os
  from pydantic_settings import BaseSettings, SettingsConfigDict
  
  # 获取当前环境变量，默认为 development，生产环境则是 production
  env_state = os.getenv('ENV', 'development')
  print('env_state,', env_state)
  
  
  class __Settings(BaseSettings):
      DATABASE_URL: str  # 实际上匹配获取的是 .env 文件的 DB_DATABASE_URL 变量
  
      # 自动提取 .env 文件内的所有变量，并于 __Settings 类的类属性建立映射关系，最终形成一个 Python 字典
      model_config = SettingsConfigDict(
          # 将所有获取到的 .env 键名都自动添加上 DB_ 前缀
          env_prefix="DB_",
          # 如果是开发环境，则使用.env 文件，否则使用.env.production 文件
          env_file=(".env", f".evn.{env_state}"),
          env_file_encoding="utf-8",
          extra="ignore"  # 允许 .env 文件中存在未在 __Settings 类中定义的变量，并打包在一起
      )
  
  
  # 将 Settings 类实例化，导出给外部使用
  DBConfig = __Settings()
  ```

- `db/connection.py` 数据库操作相关代码文件：

  ```python
  # 数据库操作的相关代码
  from sqlmodel import text  # 创建数据库连接引擎
  from sqlalchemy.ext.asyncio import create_async_engine  # 异步数据库连接引擎
  from config import DBConfig  # 引入配置文件模块
  
  # 1. 创建一个数据库引擎，异步连接数据库，返回一个数据库引擎对象
  engine = create_async_engine(
      url=DBConfig.DATABASE_URL,  # 要连接的数据库地址
      echo=True,  # 将 SQLAlchemy 方法内部操作的 sql语句打印到控制台
  )
  
  
  # 2. 测试：执行sql语句的一个示例
  async def exec_sql():
      # 开启一个数据库连接
      async with engine.begin() as conn:
          # text() 方法用于将字符串转换为 sql 语句执行
          statement = text("select * from json_test.jsonb_test2;")
          result = await conn.execute(statement)
          print(result.all())  # 批量执行所有 SQL 语句，并返回一个列表查询结果。每一行记录都是一个元组
  ```

- `server.py` 主应用入口：

  ```python
  from fastapi import FastAPI
  from db.connection import exec_sql
  
  
  # FastAPI 生命周期管理器
  async def lifespan(app: FastAPI):
      # yield 前面的代码会在 app 启动时执行
      print('server is running at 127.0.0.1....')
      await exec_sql()  # 开启一个数据库异步连接，并执行一段 SQL语句
      yield
      # yield 后面的代码会在 app 关闭时执行
  
      print('server has been closed')
  
  
  # 创建 FastAPI 实例
  app = FastAPI(
      title="First Server Demo",  # 标题，用于生成 API 文档
      version="1.0.0",  # 版本，用于生成 API 文档
      description="This is a demo server",  # 描述，用于生成 API 文档
      debug=True,  # 调试模式，开启后，修改代码会自动重启服务
      lifespan=lifespan  # 生命周期管理器
  )
  
  
  if __name__ == '__main__':
      import uvicorn
      uvicorn.run("server:app", host='127.0.0.1', port=8000)

# 连接池（Connection Pool）

​	在 **SQLModel**（以及它**底层的 SQLAlchemy**）中，**连接池（Connection Pool）**是**管理数据库连接**的一种**核心机制**，也是数据库开发中的一种非常重要的**性能优化技术**。

​	SQLModel 的数据库连接池是**直接复用的 SQLAlchemy 的底层机制**。

### 什么是连接池？

#### 基本概念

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
> <img src="media/连接池概念.png" style="zoom:60%;" />

#### 核心工作原理

​	**连接池**在**程序启动**时，会**自动**与数据库**建立一批 “常驻长连接”** 并**保存在内存**中。（这个 “连接池” 通常由后端框架或专门的连接池中间件管理）。

核心**工作流程**如下：

1. **初始化**：当**调用 `create_engine()`** 时，SQLModel 就会**在后台开辟出一块内存空间**，并根据 **”最大空闲数“** 配置**初始化创建若干个 “空闲” 状态的数据库连接**（Pool）

2. **借出 与 归还**：

   - **借出**：当**有用户发起请求需要操作数据库**时（如 `with Session()`），Session 会话会**向 “连接池” 申请**一个 **“空闲” 状态**的数据库**连接对象实例**并使用
   - **归还**：当**数据库操作完成，应用关闭会话**（如 离开 `with` 作用域），此时连接并**不会真正断开**，而是**归还给 “连接池”**，**重新转为 “空闲” 状态**，以供给下一个请求**复用**

3. **溢出 与 排队**：

   ​	如果**并发请求量突然暴增**，**“连接池”** 中的**常驻长连接数量不够用**时，“连接池” 会根据 **“最大并发连接数” 配置额外创建一些 “临时” 连接**来应对；而如果**连 “最大并发连接数” 也不够用**时，那么**后面的请求**将会**排队等待**，直到**有 ”空闲状态“ 的连接供给**，或者直接**超时报错**。

<img src="media/连接池-工作原理.png" style="zoom:60%;" />

#### 核心指标

无论是 Java 的 HikariCP、Python 的 SQLAlchemy、还是 Go 的数据库驱动，连接池的核心配置概念都是通用的：

- **连接池大小（Poll Size）**：连接池在**初始化后预设创建的一批连接**；即使**处于 ”空闲状态“**，它们也**不会被释放**

- **最大连接数（Max Poll Size）**：**允许存在的最大连接数量上限**（“预设创建的连接” + “临时创建的连接”）

  ​	用于应对**突发流量**时，连接池会**临时多创建几个连接**，**流量过去后再销毁**。

- **等待超时时间（Connection Timeout）**：如果**连接池已被全部占满**，后续**新来的请求就会排队**。

  ​	这个时间决定了**新请求最多愿意等待多少秒**，**超时**就会直接**报错**（避免前端无休止地卡死等待）

- **空闲连接回收时间（Idle Timeout）**：

  ​	**一个 “空闲” 连接如果太久没被使用**，为了**防止**数据库**单方面**侧把它**断开**（导致变成**死连接**），**“连接池”** 会**定期清理销毁**一些 “老连接”，并**重新建立连接**。

#### 底层概念

##### 连接池的本质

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

   <img src="media/连接池-底层概念-复用TCP Socket 套接字.png" style="zoom:50%;" />

2. 从 **“并发控制”** 看，连接池是 **“信号量（Semaphore）”**：

   数据库能**同时处理的连接数是有上限的（比如配置为 1000 个）**；如果**无限制创建连接**，会导致**数据库因线程上下文切换过载而宕机**。

   - 连接池本质上是一个 **限流器**
   - 通过 **`maxActive`（最大活跃数）这个 “阀门”**，控制着能**同时访问数据库的并发线程数**；当**连接数耗尽**时，**后续线程**必须**进入 `wait` 阻塞状态排队等待或超时连接失败**；避免了请求风暴带来的冲击

   <img src="media/连接池-底层概念-限流器.png" style="zoom:50%;" />

3. 从 **“生命周期”** 看，连接池是 **“管家”**：

   - **保持活跃（Keep Alive）**：

     ​	数据库的每个**连接**都维护着**一个 `wait_timeout`（最大等待时长）**，即**当 “空闲” 连接太久都没有使用时会被数据库单侧断开**，变成一个**死连接**。

     ​	为了**保持** “连接池” 中**每个连接都处于 “活跃态”**，能随时取用，连接池会**定时发送**一个 **“心跳检测” 信号量（如 `SELECT 1`）来维持连接活跃**，防止业务拿到 “断开的死连接”。

   - **剔除（驱逐）**：当网络闪断导致**连接失效**时，连接池**在归还时必须能检测到（`testOnReturn`）**，并将其**物理关闭**，同时**创建新连接补充到 “连接池” 里**。

   - **收缩**：当**流量低峰**时，连接池会**关闭多余的 “空闲” 连接，释放数据库服务端资源**

   <img src="media/连接池-底层概念-数据库的生命周期.png" style="zoom:55%;" />

##### 与线程池的区别关系

- 关键点：**连接池里装的是一个个 “数据库连接的句柄（Handle）”**

1. **物理层面（内存里装的是什么）**

   > [!IMPORTANT]
   >
   > **连接池**中存放的是一堆 **对象实例**，这些对象**底层封装了系统的 TCP Socket（套接字）**，它们只是内存中的一块数据（包含IP、端口、文件描述符FD）；
   >
   > **线程**是 **CPU调度的单位**，**连接**只是**网络通信的通道**，两者是**截然不同的操作系统资源**。

   关键点：**线程池管理的是“计算资源”（CPU时间片），连接池管理的是“通信资源”（网络I/O管道）。**

   <img src="media/连接池与线程池的区别概念.png" style="zoom:50%;" />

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

   <img src="media/连接池与线程池的区别概念2.png" style="zoom:50%;" />

##### 总结（连接池大小的调优）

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
> <img src="media/连接池与线程池的概念区分.png" style="zoom:50%;" />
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

## 核心概念

在 SQLModel（以及它底层的 SQLAlchemy）中，**连接池不是一个独立的组件，而是直接内置在 Engine（引擎）内部的**。

当**调用 `create_engine()`、`create_async_engine()` 创建数据库引擎**时，SQLAlchemy 在背后会**默默自动创建一个 “连接池”**：

- **`create_engine()`、`create_async_engine()`** 是**接口**：负责**告诉程序怎么连接数据库**（用户名、密码、地址）

- **连接池是 “管家”**：负责**初始化创建并管理一些预设配置好的数据库连接。**

  每**当程序需要请求操作数据库数据**时，连接池都会**分配一个 “空闲” 连接出来给程序使用**，如**在使用 `with Session()` 开启一个会话连接**时，就是**从 “连接池” 中拿取一个连接进行使用**；

  **用完**了再**自动归还给 “连接池”** 给下一个请求**复用**；

  而不是频繁的 “创建、连接” 数据库，这样会造成非常庞大的网络通信 I/O 资源浪费。

```python
from sqlmodel import create_engine
from sqlalchemy.ext.asyncio import create_async_engine

# 默认情况下，SQLAlchemy 已经为你配好了一个大小为 5 的连接池
engine = create_engine("postgresql://user:pass@localhost/dbname")

engine = create_async_engine("postgresql://user:pass@localhost/dbname")
```

### 核心配置参数

- **合理配置连接池**可以**显著提升高并发场景下的应用性能**，避免频繁创建和销毁数据库连接带来的开销。

SQLAlchemy 提供了多种连接池实现，最常用的是 **`QueuePool`（基于队列的连接池）**。

在使用 SQLAlchemy 的 **`create_engine` 创建数据库引擎函数**时，它提供了如下**核心参数**，用于**调整与配置 “连接池” 的行为**：

```python
def create_engine(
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
> - 现代化数据库（PostgreSQL, MySQL 等）：
>
>   ​	默认采用 `QueuePool` （基于队列的连接池）。如果不传任何参数，SQLAlchemy 默认的 `pool_size` 通常是 5，`max_overflow` 是 10。这意味着后端应用最大支持 5 + 10 = 15 个并发数据库连接。
>
> - **SQLite 数据库：**
>
>   - 如果是 **SQLite 内存数据库**（`:memory:`），默认使用 `StaticPool`（单连接池），因为内存数据库在连接断开时数据会全部丢失，必须维持同一个连接。
>   - 如果是 **SQLite 文件数据库**，默认使用 `NullPool`（即不使用连接池，每次都新建和销毁），因为 SQLite 是本地文件，建连开销极小，且其本身的锁机制不适合并发多连接写入。

#### `pool_size` 连接池大小

核心定义：连接池中**始终保持**的**常驻连接数**。即使这些**连接处于 “空闲’ 状态**，也**不会被释放**。

默认值：**5** 个

核心机制：**每个请求都会被分配一个 “空闲” 连接使用**，**用完之后就会归还给 “连接池”**，**重新转为 “空闲状态”**。

<img src="media/连接池-pool_size 常驻连接数.png" style="zoom:50%;" />

****

#### `max_overflow` 临时创建连接数

核心定义：当**常规的并发请求数超过了 `pool_size` 预设常驻连接数**时，**允许**连接池**额外临时创建的最大连接数，用完之后会被销毁**。

默认值：**10 **个

核心机制：**动态扩容**。

****

##### 最大并发连接数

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

<img src="media/连接池-max_overflow 临时创建连接数.png" style="zoom:55%;" />

****

#### `pool_timeout` 阻塞请求最大等待时长

核心定义：当**连接池用尽且超过了 `pool_size` + `max_overflow` 最大并发连接数**时，**后续**新来的**请求会排队等待 “空闲” 连接出来**；**`pool_timeout` 参数**决定了**每一个排队请求的最大可等待时长（秒）**，一旦**超过了这个时长**，则会**直接抛出超时异常**（避免前端无休止地卡死等待）。

默认值：**30 秒**

<img src="media/连接池-pool_timeout 请求最大可等待时长.png" style="zoom:55%;" />

****

#### `pool_recycle` 连接自动回收时长

核心定义：数据库的每个**连接**都维护着**一个 `wait_timeout`（最大等待时长）**，即**当 “空闲” 连接太久都没有使用时会被数据库单侧断开**，变成一个**死连接**。

核心概念：为了**避免一个 “空闲” 连接因长期未被使用**，而**被数据库服务器单方面主动断开**，导致变成一个 **死连接**，需要**为每一个连接**都**设置一个 `pool_recycle` 自动回收时长**，当**超过了这个时长的 “空闲” 连接**会被 “连接池” **自动回收销毁**，并**重新建立一个连接**（刷新复活时长）。

- 核心：**在数据库断开前，主动回收 “空闲” 连接**

默认值：**-1，即不回收**。

<img src="media/连接池-pool_recycle 连接自动回收时长.png" style="zoom:60%;" />

> 对于 MySQL 等默认会自动断开长期空闲连接的数据库，建议设置此参数（如 `pool_recycle=3600`）以避免“连接已死”的错误。

****

#### `pool_pre_ping` 心跳检测-探活机制

核心定义：为了**保持** “连接池” 中**每个连接都处于 “活跃态”**，能随时取用，连接池会**定时发送**一个 **“心跳检测” 信号量（如 `SELECT 1`）来维持连接活跃**，防止业务拿到 “断开的死连接”。

核心概念：如果**设置为 `True`**；每次**请求从 “连接池” 获取连接**时，都会**先发送一条类似 `SELECT 1` 的 SQL 语句测试（Ping）**该**连接是否还活着**；若**连接失效**，则连接池会**重新建立一个连接给请求使用**。虽然会有微小的性能开销，但是能**极大地提高稳定性**。

默认值：**False**

关键点：**保证业务 SQL 每次都有 “活连接” 可用**。

<img src="media/连接池-pool_pre_ping 心跳检测-探活机制.png" style="zoom:50%;" />

****

## 最佳配置实践

- 合理配置和管理数据库连接池不仅是提高性能的利器，如果配置不当，也极容易引发死锁、连接爆满或超时报错。

连接池的合理配置分为如下步骤：

### 核心参数的调优公式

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

#### 连接池连接数配置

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

#### 健康检查机制（死连接）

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

### 读写分离与多连接池

当系统并发量进一步上升时，单一的连接池往往会成为瓶颈，可以有如下应对策略：

- **主从架构（Read/Write Splitting）、分库分表、读写分离**：**建立两个 `engine` 数据库引擎**。

  - **一个连接主库（Master）**：专门负责**所有的 `INSERT\UPDATE\DELETE` 更新操作**
  - **一个连接从库（Replia）**：专门负责**所有的 `SELECT` 查询操作**

  这两个 `engine` 数据库引擎**各自负责维护独立的 "连接池"**。

- **避免长事务：**

  ​	不要在有数据库连接的 `with Session` 内部去调用耗时的外部第三方 API（如发送短信、请求微信支付）。这会导致该连接被长时间占用，无法还回池中。应该**先处理完数据库，关闭 session 会话，再调用外部 API**。

### 综合配置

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

# 创建库表（Pydantic 模型）

> 在传统的 Python Web 开发中，通常需要写两套模型：一套 Pydantic 模型用来验证 API 的输入输出，一套 SQLAlchemy 模型用来定义数据库表。这经常导致重复代码。
>
> 而 SQLModel 的核心哲学就是：**一份代码，双重复用**。它完美结合了 SQLAlchemy 的强大功能和 Pydantic 的数据验证特性。

## 声明 Table 表结构（`SQLModel` 类）

> [!NOTE]
>
> 在 SQLModel 中，提供了一个 **`SQLModel` 类**，它是一个**继承自 Pydantic 中 `BaseModel` 的子类**，同时**也是由 `SQLModelMetaclass` 元类构建**的：
>
> ```python
> class SQLModel(BaseModel, metaclass=SQLModelMetaclass, registry=default_registry):
> ```
>
> 这意味着 **`SQLModel` 类既可以是一个 Pydantic  模型，也可以是一个 SQLModel 表结构类**，最终以**两者结合的形式优雅的定义一份数据库表结构**，同时该表**又具备 Pydantic 模型参数校验的功能（验证 API 的输入输出）**。
>
> 最终实现，以 **Pydantic 模型类的形式去定义一份表结构（SQLAlchemy 模型）**。

### 基本步骤

在 SQLModel 中，想要**定义一份表结构**，只需如下 3 个步骤：

1. 创建一个**子类**并**继承自 `SQLModel` 类**：表明该**自定义子类**既**是 Pydantic 模型，也是 SQLAlchemy 模型（表结构）**。

2. 在**子类定义**中，必须**添加 `table=True` 参数**：

   ***`class User(SQLModel, table=True)`***：

   - 用于**告诉 SQLModel 这个继承自 `SQLModel` 的 `User` 子类对应数据库中的一张 Table 表(`user`)**；
   - 如果**不设置 `table=True`（默认）**，它就**仅仅是一个 Pydantic 模型（用于 数据验证 或 API传参）**

3. 在**子类中**，**使用 SQLModel 重写的 `Field()` 函数定义 Column 表列属性**：用于**定义表列字段的元数据**。

   > 例如：是否为主键（`primary_key=True`）、是否有索引（`index=True`）、是否唯一（`unique=True`）等

### 语法结构

```python
from sqlmodel import SQLModel


# 创建一个继承自 SQLModel 的类；设置 table=True 它即是一张表，也是一个 Pydantic 模型
class <表类名>(SQLModel, table=True):
    __tablename__: str = '<表名>' # 可选；显式指定表名，默认是类名的小写形式
```

亮点：`SQLModel` 子类**既可以作为 SQLAlchemy 的表去生成数据库**，也**可以作为 FastAPI 的 `resonse_model` 当做 API 接口的响应结果模型**；如果需要**专门的输入/输出模型**，只需**继承自 `SQLModel` 子类并设 `table=False`**，在其之上进行**扩展、限制**即可。

| **关系型数据库 (Database)** | **面向对象编程 (Code)**         | **概念解释**                               |
| --------------------------- | ------------------------------- | ------------------------------------------ |
| **表 (Table)**              | **类 (Class)**                  | 数据库里的一张表，对应代码里的一个模型类   |
| **行 (Row / Record)**       | **实例对象 (Instance/Object)**  | 表里的某一行具体数据，就是这个类的一个实例 |
| **列 (Column / Field)**     | **属性 (Attribute / Property)** | 表里的字段，对应对象上的属性               |

#### `__tablename__` 显式指定表名

核心作用：**显式指定该 Pydantic 模型类在数据库中对应的表名**。

默认规则：如果**不设置 `__tablename__` 类属性**，SQLModel 有一套**默认的命名规则**。*但在实际开发中，建议显式指定它。*

对比：

- ❌️**不设置 `__tablename__`（使用默认值）**：默认使用**以 `SQLModel` 表类名的小写形式命名**

  ```python
  from sqlmodel import SQLModel
  
  class User(SQLModel, table=True): # 数据库中的表名就是 user （小写形式）！
      ...
  ```

- ✅️**显式指定 `__tablename__`：忽略 `SQLModel` 表类名，强制使用 `__tablename__` 定义的字符串**作为**数据库中的表名**

  ```python
  from sqlmodel import SQLModel
  
  class User(SQLModel, table=True):
      __tablename__: str = "blog_users"  # 数据库中的表名就是 blog_users！
  ```

  > 注意点：
  >
  > 1. 在 Python 中定义 `__tablename__` 时，通常**建议加上 `:str` 类型注解**
  >
  > 2. **必须使用双下划线包裹（即双下划线 `__tablename__`）**
  >
  >    这是 SQLAlchemy 的**保留关键字**，**拼写错误**（比如少了一个下划线或者写成 `table_name`）会**导致 SQLModel 无法识别**，从而**继续使用默认的 `SQLModel` 表类名作为表名**。

> [!NOTE]
>
> 在使用 SQLModel 定义表结构时，**推荐显式指定 `__tablename`**，原因如下：
>
> 1. **遵循团队或公司的数据库命名规范**
>
>    不同的团队对数据库表名有不同的规范。例如：
>
>    - **驼峰命名转蛇形命名**：Python 类名叫 `HeroUser`，但数据库规范要求表名必须是下划线分隔的 `hero_user`。
>    - **复数形式**：Python 类名通常用单数（如 `User`, `Order`），但很多数据库设计规范要求表名使用复数（如 `users`, `orders`）。
>
> 2. **避免复杂的类名导致表名奇怪**
>
> 3. **代码重构更安全**
>
>    假设某天想把 Python 代码里的类名从 `Hero` 改成 `SuperHero`：
>
>    - **如果没有设置 `__tablename__`**：SQLModel 会认为你要找一个叫 `superhero` 的表，导致程序找不到原先的 `hero` 表，直接报错或创建新表。
>    - **如果设置了 `__tablename__ = "hero"`**：无论你把 Python 类名改成什么，它永远对应数据库里的 `hero` 表，重构代码不会影响数据库。

#### `__table_args__` 允许覆盖表

核心概念：默认情况下，使用 **`SQLModel.metadata.create_all()` 方法**时，**如果表已经存在，不会重新创建，也不会覆盖现有的表**。

核心作用：如果想**让 `SQLModel` 子类覆盖一个数据库中已有的表**，则可以添加 `__table_args__` 类属性来实现。

```python
from sqlmodel import SQLModel


# 创建一个继承自 SQLModel 的类；设置 table=True 它即是一张表，也是一个 Pydantic 模型
class <表类名>(SQLModel, table=True):
    __tablename__: str = '<表名>' # 可选；显式指定表名，默认是类名的小写形式
    
    # extend_existing: True；允许覆盖与 __tablename__  同名的现有表
    __table_args__ = {"extend_existing": True}
```

⚠️注：除此之外，还可以**使用 `__table_args__` 属性来为 `SQLModel` 类的表**定义**表级约束、索引、所属的 Schema 模式....**。



## `SQLModel.metadata` 元数据（创建库表）

### 核心概念

在 **`SQLModel` 类中有一个 `metadata` 属性**，它是 **`Metadata` 类的一个实例**。

- 每当在代码中，**创建一个继承自 `SQLModel` 类，并配置为 `table=True`** 时，**该子类**会被**自动注册到 `SQLModel.metadata` 属性中**

关键点：可以**通过 `SQLModel.metadata` 获取到所有已定义的 `SQLModel` 子类元数据**，并**调用 `create_all()` 函数进行创建表**。

### 一次性创建全部库表

`SQLModel.metadata.create_all()`

核心概念：每个**继承了 `SQLModel` 且指定了 `table=True` 的类**，都会**自动添加到 `SQLModel.metadata` 元数据中**，它提供了一个 **`create_all()` 函数用于批量自动创建数据库表**。

```python
from sqlmodel import SQLModel

# 寻找所有继承自 SQLModel 且 table=True 的子类，并去 <engine 数据库引擎对象> 数据库连接驱动指定的数据库中创建表
SQLModel.metadata.create_all(<engine 数据库引擎对象>)
```

> 注：**PostgreSQL 不会帮你创建数据库！** 必须先在 PostgreSQL 软件里执行 `CREATE DATABASE your_database_name;`，然后代码才能连接成功并使用 `SQLModel.metadata.create_all(engine)` 去建表。

#### 创建方式

##### 同步方式创建

```python
from sqlmodel import SQLModel, Field, create_engine

# 获取一个同步数据库连接引擎
engine = create_engine(
    url="postgresql://xxx:xxx@localhost:5432/xxx",
    echo=True,
    future=True
)


class Test2(SQLModel, table=True):
    __tablename__: str = "test2"

    id: int = Field(default=None, primary_key=True)
    title: str
    price: float

# 同步创建库表
def init_db():
    # 会寻找所有继承自SQLModel、且 table=True 的子类，并创建对应的数据库表
    SQLModel.metadata.create_all(engine)
```

##### 异步方式创建（`engine.begin()` 事务）

###### `run_sync()` 构建异步环境

关键点：由于 **`SQLModel.metadata.create_all()`** 方法是**同步方法**，为了**让这个同步函数能在异步环境下运行**，所以必须使用 **`run_sync()` 函数**将同步的建表操作**“包装”并在异步连接**中执行。

```python
from sqlmodel import SQLModel, Field
from sqlalchemy.ext.asyncio import create_async_engine


engine = create_async_engine(
    url="postgresql+asyncpg://xxx:xxx@localhost:5432/xxx",
    echo=True,
    future=True
)


class Test2(SQLModel, table=True):
    __tablename__: str = "test2"

    id: int = Field(default=None, primary_key=True)
    title: str
    price: float

    
async def init_db():
    # 注：SQLModel.metadata.create_all() 是一个同步方法，不能直接放在异步环境下执行，必须使用 conn.run_sync()
    async with engine.begin() as conn: # 创建一个事务异步上下文管理器
        # 会寻找所有继承自SQLModel、且 table=True 的子类，并创建对应的数据库表
        await conn.run_sync(SQLModel.metadata.create_all)
```

- **`run_sync()` 函数会构建一个异步环境，将传入的同步函数在异步环境下执行**。

示例：

```python
from sqlalchemy.ext.asyncio import create_async_engine
from sqlmodel import SQLModel, Field
from fastapi import FastAPI


# 创建一个异步数据库引擎
engine = create_async_engine(
    url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
    echo=True,

    # 线程池配置
    pool_size=20,       # 连接池大小，常驻连接数
    max_overflow=10,    # 连接池最大溢出数，最大连接数 = pool_size + max_overflow
    pool_timeout=30,    # 排队请求获取连接的超时时间，超过该时间则报错
    pool_recycle=3600,  # 连接池中连接的空闲时间，超过该时间则连接会被关闭并重新建立
    pool_pre_ping=True  # 每次在获取连接池的连接之前，都会发送一条 SQL语句（ping命令），以确保连接是可用的
)


# 创建一个数据模型
class Hero(SQLModel, table=True):
    __tablename__: str = "hero"  # 数据库表名

    # Column 表字段列表
    id: int = Field(default=None, primary_key=True)
    title: str
    price: float


# 创建数据库表
async def init_db():
    # 注：SQLModel.metadata.create_all() 是一个同步方法，不能直接放在异步环境下执行，必须使用 conn.run_sync()
    async with engine.begin() as conn:
        # 会寻找所有继承自SQLModel、且 table=True 的子类，并创建对应的数据库表
        await conn.run_sync(SQLModel.metadata.create_all)


# FastAPI 生命周期函数
async def lifespan(app: FastAPI):
    await init_db()
    yield
    print('server has been closed')


app = FastAPI(
    lifespan=lifespan
)

if __name__ == '__main__':
    import uvicorn
    uvicorn.run(app, host='127.0.0.1', port=8000) # 注意：这里必须使用 app，否则会导致双重注册 Hero 表！
```

#### 注意点

1. **提前创建数据库**：`SQLModel.metadata.create_all()` **只能创建表，无法创建数据库**。在运行代码前，需保证数据库已经存在
2. **表结构变更（迁移）**：`create_all()` 函数非常安全。**如果表已经存在，不会重新创建，也不会覆盖现有的表**。后续的表结构变更（如新增字段），建议使用 **Alembic** 进行数据库迁移。

##### 执行顺序

核心要点：如果**只在一个模块中导入 `SQLModel`，并尝试运行 `SQLModel.metadata.create_all()` ，这个操作将不会创建任何表**。

例如：

```python
from sqlmodel import SQLModel

from .db import engine # 这里没有创建任何 SQLModel 表类！

SQLModel.metadata.create_all(engine)
```

原因：**需提前导入 SQLModel 模型子类，再执行 `SQLModel.metadata.create_all()`，才能正确的创建对应的表**。

正确示例：

- `models.py`：

  ```python
  from sqlmodel import SQLModel, Field
  
  
  class Book(SQLModel, table=True):
  	__tablename__: str = "books"
      
      ...
  ```

- `main.py`：

  ```python
  from sqlmodel import SQLModel
  
  from .db import engine # 这里没有创建任何 SQLModel 表类！
  from .models import Book # 这里定义了一个 SQLModel 表类
  
  SQLModel.metadata.create_all(engine)
  ```

以上代码可以创建一个 `Book` 类的表，原因在于 **Python 的 `from ... import` 会执行所有创建继承自 `SQLModel` 的类的代码，并将其注册到 `SQLModel.metadata` 中**。

## 按需创建单个表

## 声明表字段 (`Field()` 函数)

在 SQLModel 中，提供了一个**重写的 `Field()` 函数**，它专门用来**定义 `SQLModel` 表类中表列字段的元数据（默认值、约束...）**

*注意：不是 Pydantic 提供的 Field 函数，而是 SQLModel 重写的 Field 函数！*

#### 基本语法结构

> [!IMPORTANT]
>
> 关键点：遵循以 **类结构** 的形式去**定义表结构**，**属性名 = Column 列名、属性的数据类型 = Column 列的数据类型**，至于 Column **表列的约束则使用 `Field()` 函数（行级约束）或者 `__table_args__` 类属性（表级约束）来定义**。

```python
from sqlmodel import SQLModel, Field


class <表类名>(SQLModel, table=True):
    __tablename__: str = "<表名>"
    
    <Column 列名>: <数据类型> = Field(
    	default=<默认值>,
        <行级约束>,
        <Pydantic 参数值校验>,
        ...
    )
    ...
```

#### 数据类型

> [!NOTE]
>
> 对于大部分常见场景，**使用 `int`、`str`、`bool`、`datetime`、`dict`、`List` 等 Python 原生类型配合 `Field`**，SQLModel 会**自动选择合适的 PostgreSQL 类型**。只有在需要**精确控制数据类型**时，才需要**显式使用 `sa_column=Column(...)`**。

##### 常见数据类型映射

SQLModel 通过结合 **Pydantic** 和 **SQLAlchemy**，实现了**“一次声明，双向使用”**的效果——**既能用于 API 的数据验证（Pydantic）**，又能**直接映射为数据库表结构（SQLAlchemy）**。

在 SQLModel 中，**Python 的原生类型（以及 Pydantic 提供的扩展类型）**与 **SQL 数据库类型的常见映射关系**如下表所示：

| **Python 类型**     | **SQLAlchemy / SQL 数据库类型** | **说明**                                                     |
| ------------------- | ------------------------------- | ------------------------------------------------------------ |
| **`str`**           | **`VARCHAR` 或 `TEXT`**         | **没有长度限制**的**变长字符串**                             |
| **`int`**           | **`INTEGER`**                   | **整数类型**<br />（**`Field(default=None,primary_key=True)` 会自动处理为自增列**） |
| **`float`**         | **`FLOAT` 或 `REAL`**           | **双精度浮点数**                                             |
| **`bool`**          | **`BOOLEAN`**                   | **布尔值**                                                   |
| **`datetime`**      | **`DATETIME` 或 `TIMESTAMP`**   | 日期和时间（建议配合时区使用）                               |
| **`date`**          | **`DATE`**                      | 仅日期                                                       |
| **`time`**          | **`TIME`**                      | 仅时间                                                       |
| **`bytes`**         | **`BLOB` 或 `BYTEA`**           | 二进制大数据对象                                             |
| **`Decimal`**       | **`NUMERIC` 或 `DECIMAL`**      | 高精度小数（需从 `decimal` 模块导入）                        |
| **`UUID`**          | **`UUID`**                      | 通用唯一识别码（需从 `uuid` 模块导入）                       |
| **`dict` / `list`** | **`JSON` 或 `JSONB`**           | 现代数据库（如 PostgreSQL）支持的 JSON 格式                  |
| **`list`**          | **`ARRAY`**                     | 现代数据库（如 PostgreSQL）支持的 ARRAY 数组格式             |

示例：

```python
# 创建一个数据模型
class User(SQLModel, table=True):
    __tablename__: str = "users2"  # 数据库表名

    # Column 表字段列表
    id: int = Field(primary_key=True)
    name: str = Field(nullable=True)
    email: str
    password: str = Field(max_length=18)
    is_active: bool = Field()
    price: float = Field()
    file: bytes
    s_date: date = Field()
    s_datetime: datetime = Field()
    s_time: time = Field()
    is_login: bool | None = Field()

    '''
    生成的 SQL 语句：
    CREATE TABLE users (
            id INTEGER NOT NULL,
            name VARCHAR,
            email VARCHAR NOT NULL,
            password VARCHAR(18) NOT NULL,
            is_active BOOLEAN NOT NULL,
            price FLOAT NOT NULL,
            file BYTEA NOT NULL,
            s_date DATE NOT NULL,
            s_datetime TIMESTAMP WITHOUT TIME ZONE NOT NULL,
            s_time TIME WITHOUT TIME ZONE NOT NULL,
            is_login BOOLEAN,
            PRIMARY KEY (id)
    )
    '''
```

#### 指定 Column 列的默认值

在 SQLModel 中**为 `SQLModel` 表类的 Column 字段设置默认值**，分为 **3 个核心层次概念**：

| **需求场景**                   | **推荐写法**                                                 | **核心参数**                                    |
| ------------------------------ | ------------------------------------------------------------ | ----------------------------------------------- |
| **固定默认值**                 | `is_active: bool = True`                                     | 直接赋值即可                                    |
| **动态默认值**（如时间、UUID） | `created_at: datetime = Field(default_factory=datetime.now)` | **`default_factory`**                           |
| **纯数据库底层默认值**         | `status: str = Field(sa_column_kwargs={"server_default": "active"})` | **`sa_column_kwargs: {'server_default': xxx}`** |

##### Python 端（`default` 参数）

核心作用：这是相对于 **Python 代码方面的定义**，指的是**当通过创建 `SQLModel` 子类实例来向数据库动态插入一条行数据**时，**没有显示传入属性值（字段值）**时，**Pydantic 模型类为 `SQLModel` 子类实例的类属性，所自动填充的默认值**。

> 注意点：这种方式**不会在生成的 SQL 语句中添加 `DEFAULT` 默认值约束指令**，它面对的是**`INSERT` 插入一条行数据时的默认值自动填充行为**。

有 2 种方式定义：

- **直接给类属性（Colum 列）使用 `= Field(default=<默认值>)` 函数提供的 `default` 参数校验修饰**：

  ```python
  from sqlmodel import SQLModel, Field
  
  class User(SQLModel, table=True):
      __tablename: str = "users"
      
      id: int | None = Field(default = 0) # → id INTEGER
      
      name: str = Field(default="Jack")	   # → name NOT NULL
  ```

- **直接给类属性（Colum 列）使用 `= <默认值>` 赋予默认值**：

  ```python
  from sqlmodel import SQLModel, Field
  
  class User(SQLModel, table=True):
      __tablename: str = "users"
      
      name: str = "Jack"	   # → name NOT NULL
  ```

> [!IMPORTANT]
>
> 核心理解：
>
> - **Pydantic 模型类**相当于一张 **Table 表**
> - Pydantic 模型类的**类属性**相当于 **Table 表中的 Column 列字段**
> - **创建一个** Pydantic **类实例**相当于**向 Table 表中插入一条 Row 行数据**
>
> 而如果在**创建一个 Pydantic 类实例没有传入对应的类属性**时，就代表**在插入行数据时没有给表中的某个 Colum 列字段显式传入一个值**。

示例：

```python
user = User()
```

在**数据发送给数据库之前**，SQLModel（或者说 **Pydantic**）**已经在内存中把对象实例的属性值补全，并插入到对应的 `INSERT` SQL 语句了**：

```sql
INSERT INTO "users" (id, name) VALUES(0, 'Jack'); 
```

> 因为 Python **显式地把这些值传过去了**，所以数据库在接收到 `INSERT` 请求时，根本不需要用到数据库自带的 `DEFAULT` 机制。因此，在生成 `CREATE TABLE` 语句时，SQLAlchemy 认为没有必要在字段后面加上 `DEFAULT` 约束。
>
> 核心机制：
>
> ```
> 【Python 默认值 (default=...)】
> user = User() ──> Python 自动补全为 0, 'Jack' ──> 数据库收到: INSERT (id, name) VALUES (0, 'Jack')
> ```

##### 动态默认值（`default_factory` 参数）

> [!IMPORTANT]
>
> 对于 “创建时间、UUID” 这种**每次插入都需要获取当前最新时间的字段**，**千万不要直接写 `default=datetime.now()`**，因为 **`default` 参数接收**的是**一个静态默认值**，这样会**导致**之后表中**所有插入的行记录的默认时间字段值**都是**固定为项目启动的那一刻**。

核心定义：**对于类似于 “创建时间、UUID”** 这种的**动态默认值**，应该使用 **`default_factory` 参数来接收**，并**传入一个具有返回值的函数本身（不加 `()`）**。这样**每次插入数据**时，**`default_factory`** 就像是一个**工厂函数**，会**立即执行传入的函数**并**返回**一个**实时的值**。

```python
from datetime import datetime
from sqlalchemy import func
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlmodel import SQLModel, Field
from fastapi import FastAPI

class Book(SQLModel, table=True):
    __tablename__: str = "books"
    
    # 方式 A：Python 端动态获取（推荐，最不容易出跨数据库兼容问题）
    created_at: datetime = Field(default_factory=datetime.now)

    # 方式 B：数据库端动态获取（在数据库创表时使用 CURRENT_TIMESTAMP）
    updated_at: datetime = Field(
        default_factory=datetime.now,
        sa_column_kwargs={"server_default": func.now(), "onupdate": func.now()}
        # func：跨数据库调用，直接调用底层 SQL 数据库所支持的各种内置函数
        # func.now() ：会生成一个 CURRENT_TIMESTAMP 或 now() 的 SQL 内置函数
        # onupdate: 更新事件
    )
    
    '''
    生成的SQL语句：
    CREATE TABLE books (
            created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL,
            updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT now() NOT NULL,
    )
    '''

# 创建一个数据库引擎
engine = create_async_engine(
    url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
    echo=True
)

# 创建数据库表
async def init_db():
    # 插入一条数据
    book = Book()
    print('填充的默认值', book.created_at, book.updated_at)
    # 填充的默认值 2026-06-30 01:12:36.489802 2026-06-30 01:12:36.489934

    # 创建一个会话连接
    async with AsyncSession(engine) as session:
        session.add(book)  # 添加一条数据
        await session.commit()  # 提交事务

        session.refresh(book)   # 刷新数据到数据库中
```

##### 数据库端（`sa_column_kwargs` 参数）

核心作用：这是**相对于 SQL 数据库表结构方面**，使用 DDL 语句在**数据库的表结构（Schema）中的 Column 字段明确添加一个 `DEFAULT` 默认值约束**，让**任何客户端**（比如 Navicat 或其他语言的后端）**向该表插入数据时都能享受 `DEFAULT` 默认值约束**。

- SQLModel 的 **`Field()` 函数提供了一个 `sa_column_kwargs` 参数**，它可以用来**定义 Column 列的一些元数据（包括默认值）**

```python
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    __tablename__: str = "users"
    
    name: str = Field(
    	default="Jack", # Python 端，用于 INSERT 插入一条行数据时自动填充的默认值
        sa_column_kwargs={"server_default": "Jack"} # 数据库端的表结构，会添加上一个 DEFAULT 'Jack' 默认值约束
    )
```

- **`server_default` 属性值**拆解：
  - **`server`**：表示**数据库服务器端**
  - **`server_default`**：直接**命令 SQLAlchemy 在生成建表 SQL 时，务必加上 `DEFAULT` 关键字**

> 注：传递给 `server_default` 的值通常是一个**字符串**。如果需要**更复杂的数据库函数**（如 PostgreSQL 的 `uuid_generate_v4()`），需要**借助 SQLAlchemy 的 `text()` 函数**。
>
> 核心机制：
>
> ```
> 【数据库默认值 (server_default=...)】
> 代码: 用原生 SQL 插入 ──> 数据库发现没传 name ──> 数据库根据表结构 DDL 中的 DEFAULT 补全为 'Jack'
> ```

示例：

```python
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    __tablename__: str = "users"
    
    name: str = Field(
        sa_column_kwargs={"server_default": "Jack"} # 数据库端的表结构，会添加上一个 DEFAULT 'Jack' 默认值约束
    )
```

生成的 SQL 语句：

```sql
CREATE TABLE users
(
    name VARCHAR DEFAULT 'Jack' NOT NULL
);
```

##### 推荐写法

- **非常标准且推荐**的做法：**`Field()` 函数**的 **`default` 和 `sa_column_kwargs` 参数**一起**组合使用**

核心目的：

- **`default` 参数保证**了**在通过创建一个 `SQLModel` 类实例而生成的 `INSERT` 插入数据时的默认值自动填充**
- **`sa_column_kwargs` 参数保证了生成的建表 SQL 有 `DEFAULT` 关键字（默认值约束）**，可以在不同的工具中直接使用。

```python
from sqlmodel import SQLModel, Field

class Book(SQlModel, table=True):
    __tablename__: str = "books"
    
    # 推荐写法：default 和 sa_column_kwargs 参数一起组合使用！
    status: str = Field(
        default="pending", sa_column_kwargs={"server_default": "pending"}
    )
```

> ⚠️注意点：如果**只写** `server_default="pending"` 而**不写 `default="pending"`**： 当**实例化 `book = Book()` 并在 Python 中试图打印 `book.status` 时，会发现它是 `None`**。因为 **Python 端不知道默认值是什么，只有等这张表 `session.commit()` 提交并重新从数据库 `session.refresh()` 刷新之后**，Python **才能拿到数据库自动填上的 `'pending'`**。
>
> ```python
> from datetime import datetime
> from sqlalchemy import func
> from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
> from sqlmodel import SQLModel, Field
> from fastapi import FastAPI
> 
> # 创建一个数据模型
> class Book(SQLModel, table=True):
>     __tablename__: str = "books"  # 数据库表名
> 
>     # Column 表字段列表
>     id: int | None = Field(default=None, primary_key=True)
> 
>     # 方式 A：直接赋值（最简洁）
>     is_active: bool = True
> 
>     # 方式 B：使用 Field(default=...)，效果与上方相同
>     role: str = Field(default="user")
> 
>     # 不加 default
>     status: str = Field(
>         sa_column_kwargs={"server_default": "pending"}
>     )
> 
>     # 同时加了 default 和 sa_column_kwargs 参数（推荐）
>     status2: str = Field(
>         default="pending", sa_column_kwargs={"server_default": "pending"}
>     )
> 
> 
> # 创建一个数据库引擎
> engine = create_async_engine(
>     url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
>     echo=True
> )
> 
> # 创建数据库表
> async def init_db():
>     # 插入一条数据
>     book = Book()
>     print('填充的默认值', book.id, book.is_active, book.role, book.status, book.status2)
>     # 填充的默认值 None True user None pending
>     # book.status 之所以为 None 是因为 Python 此时并不知道 status 字段在数据库中的默认值是什么
>     # book.status2 之所以为 pending 是因为 Python 已经通过 Pydantic 模型类的 default 参数知道了它的默认值是什么
> 
>     # 注：SQLModel.metadata.create_all() 是一个同步方法，必须放在 engine.begin() 同步上下文管理器中执行
>     async with engine.begin() as conn:
>         # 会寻找所有继承自SQLModel、且 table=True 的子类，并创建对应的数据库表
>         await conn.run_sync(SQLModel.metadata.create_all)
> 
>         # 创建一个会话连接
>         async with AsyncSession(engine) as session:
>             session.add(book)  # 添加一条数据
>             await session.commit()  # 提交事务
> 
>             session.refresh(book)   # 刷新数据到数据库中
> ```

#### 非空约束（`nullable` 参数）

核心概念：

- 如果在 Python 中将**表列字段的数据类型标记为可选**（**如 `Optional[str]` 或 `str | None`**）；SQLModel 会**自动在数据库中将该列设为 `str` 类型，但允许为空（即 `nullable=True`）**。
- 反之，如果是**具体的某个类型（如 `str`、`int`...）**，则**自动默认设为 `NOT NULL` 非空约束（即 `nullable=False`）**

```python
from sqlmodel import SQLModel, Field
from typing import Optional


class User(SQLModel, table=True):
    __tablename__: str = 'users'
    
    name: str			 					# → VARCHAR NOT NULL 		非空约束
    age: int			 					# → INTEGER NOT NULL 		非空约束
    address: str = Feild(nullable=False)	# → VARCHAR NOT NULL 		非空约束
    
   
    name: str | None	 					# → VARCHAR 				允许为空
    age: Optional[int]	 				    # → INTEGER 				允许为空
    address: str = Feild(nullable=True)		# → VARCHAR		    		允许为空
```

#### 限制 `str` 字符串长度（`max_length` 参数）

默认情况下，**`str` 类型**会被**映射为 无长度限制的 `TEXT` 文本 或 `VARCHAR` 字符串类型**。

- 如果需要**指定长度**，可以利用 **`Field()` 自带的 `max_length` 参数值校验限制**来实现。

```python
from sqlmodel import SQLModel, Field
from typing import Optional


class User(SQLModel, table=True):
    __tablename__: str = 'users'
    
    name: str = Field(max_length=4)			 	 # → VARCHAR(4) NOT NULL 	最大长度 4， 非空约束
    address: str = Field(max_length=50)			 # → VARCHAR(50) NOT NULL 	最大长度 50，非空约束
	txt: str = Field()							 # → VARCHAR NOT NULL		无长度限制的可变字符串，非空约束
	...
```

#### 自增列

在 SQLModel 中，想要为表中的某个 Column 列字段设为**自增列**，有以下 2 种方式：

##### 设置为主键（`primary_key=True`）

最常用的做法，直接通过 **`Field()` 函数将指定 Column 列字段设置为主键（`primary_key=True`），并设为 `default=None`。**

> SQLModel（基于 SQLAlchemy 和 Pydantic）在**处理主键**时，默认会**将其自动识别为自增列**（在底层数据库对应 PostgreSQL 的 **`SERIAL` 自增序列数据类型** 或 MySQL 的 **`AUTOINCREMENT` 自增关键字**）。

```python
from sqlmodel import SQLModel, Field
from sqlalchemy.ext.asyncio import create_async_engine
import asyncio

# 数据库连接引擎
engine = create_async_engine(
    url="postgresql+asyncpg://xxx:xxx@localhost:5432/xxx",
    echo=True,
    future=True
)


# 库表数据模型
class Test(SQLModel, table=True):
    __tablename__: str = "test"

    # primary_key=True 表示该字段是主键
    # default=None 表示该字段可以为空，在 Pydantic 创建实例、插入行数据时允许不传入该字段值（自增）
    # default 一定要设置为 None，否则会报错
    id: int = Field(default=None, primary_key=True)
    name: str


# 创建一个库表
async def init_db():  # 定义一个异步函数，用于初始化数据库
    async with engine.begin() as conn:  # 使用异步上下文管理器创建一个数据库连接事务
        # 执行同步操作来创建表，如果表已存在则不会重复创建
        await conn.run_sync(Test.__table__.create, checkfirst=True)
        '''
        生成的SQL：
        CREATE TABLE test (
            id SERIAL NOT NULL,
            name VARCHAR NOT NULL
            PRIMARY KEY (id)
        )
        '''


# 插入一条数据
async def insert_data():
    async with engine.begin() as conn:
        # 不需要传入 id 字段，因为它是自增的
        await conn.execute(Test.__table__.insert().values(name="test1"))
        '''
        生成的SQL：
        INSERT INTO test (name) VALUES ('test1')
        '''


# 构建异步环境执行 SQL 语句
async def main():
    await init_db()  # 先创建一个数据库表
    await insert_data()  # 再插入数据
    # await asyncio.gather(init_db(), insert_data())

if __name__ == '__main__':
    asyncio.run(main())
```

- **`primary_key=True`**：**告诉底层数据库**（如 PostgreSQL、MySQL、SQLite），这是一个**主键**。**对于 `int` 整数类型**，数据库会**自动将其处理为**一个**自增列**

- **`default=None`**：用于**针对 Python 类型注解 和 Pydantic 数据校验的（插入数据）**

  *一定要设置为 None，不能设置为其他整数值！*

  因为**在 SQLModel 向数据库插入一条行数据之前**，这条数据**在 Python 中还没有 `id`（数据库还没给它分配）**。**设置为 `None`**，可以**在创建 `Test` 表类实例（行数据）时忽略传入**这个**`id` 主键自增列字段的值**。

#### 精细化控制（`Column` 类）

如果想要**精细化控制表列字段的数据类型、默认值....**，如 **`UUID`、`TEXT`、`ARRAY`、`JSONB`、`DATETIME`**....，则需要通过 **SQLAlchemy 提供的 `Column` 字段类** +  **`sqlalchemy.dialects.postgresql` 类**来实现。

##### 数值类型

##### 字符串类型



### 完整性约束

行级约束

表级约束



##### 函数

func

from sqlalchemy import func





SQL 注入攻击





# 会话

事务

engine.begin() 也会创建一个连接吗？

Session() 与事务的概念

dispose() 销毁连接池

在代码层面，连接池通常使用了**代理模式**。当你调用 `connection.close()` 时，它并不是真的关闭底层网络连接，而是重写了 `close` 方法，默默地把这个连接的标记改为“空闲”，并放回队列里。

在理解了连接池概念后，你会明白为什么在 SQLModel/FastAPI 中，推荐这样写代码：

Python

```
# 推荐写法
def get_data():
    with Session(engine) as session: # 👈 此时从池中借出一个连接
        hero = session.get(Hero, 1)
        return hero
    # 👈 离开 scope，session 自动关闭，连接安全归还到池中
```

如果你忘记关闭 Session，或者错误地将 Session 做成了全局单例，连接就会被**长期霸占**无法归还。久而久之，连接池中的连接被耗尽，整个应用就会陷入死锁和超时报错（`TimeoutError: QueuePool limit of size X overflow Y reached`）。

#### 保证 Session 严格闭合（防连接泄漏）

连接池最常见的故障是 **“连接泄漏” (Connection Leak)**——即连接借出去之后没有归还，导致池子很快被掏空。

#### ❌ 错误示范：手动管理易疏漏

Python

```
# 极其危险！如果执行过程中报错，session.close() 将不会执行，连接永久泄漏
def get_hero(hero_id: int):
    session = Session(engine)
    hero = session.get(Hero, hero_id)
    session.close()  # 容易被遗漏或因异常跳过
    return hero
```

#### 正确示范：使用上下文管理器（Context Manager）

利用 `with` 语句，无论中间发生什么异常，Python 都会在退出代码块时自动确保 `session.close()` 被调用，从而将连接安全还回池中。

Python

```
def get_hero(hero_id: int):
    with Session(engine) as session:
        return session.get(Hero, hero_id) # 离开 with 块，连接自动归还
```

#### 🚀 FastAPI 依赖注入（Depends）最佳实践

在 FastAPI 中，推荐使用 `yield` 配合依赖注入，生命周期完全由框架托管：

Python

```
def get_session():
    with Session(engine) as session:
        yield session # 将 session 借给路由函数使用
    # 👈 当 HTTP 请求结束、响应返回给用户后，代码自动走到这里，Session 关闭

@app.get("/heroes/{hero_id}")
def read_hero(hero_id: int, session: Session = Depends(get_session)):
    return session.get(Hero, hero_id)
```



