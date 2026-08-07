# 前言

​	在生产环境或实际业务项目中，**强烈不建议**（甚至在很多团队中是绝对禁止）直接**使用 `SQLModel.metadata.create_all()` 来创建或管理数据库表**。

​	因为它的**工作机制**决定了它只适合用于**本地开发、Demo 演示或自动化测试**。

## `SQLModel.metadata.create_all()` 的核心痛点

### 1. 它完全没有“版本控制”和“追溯”能力

​	实际开发是一个长期的、多人协作的过程。**数据库结构（Schema）会随着业务发展不断变化**（比如本周加个字段，下周删个索引）。

- **`create_all()` 只管“按现在的代码把表建出来”，它不会留下任何历史变更记录**
- 如果线上数据库出了问题，你无法知道是谁、在什么时候、因为什么需求修改了表结构

### 2. 它无法处理“数据库迁移（Migration）”

这是最核心的致命伤。`create_all()` 的逻辑非常粗暴：

- 如果表**不存在**，它就创建
- 如果表**已经存在**，它就**什么都不做（直接跳过）**

> **举个例子：** 
>
> ​	你的用户表 `User` 已经在线上运行了。今天新需求需要给 `User` 表增加一个 `phone_number` 字段。你在 Python 代码里加上了写个属性，然后执行了 `create_all()`。 
>
> ​	**结果：** 什么都不会发生。**因为 `User` 表已经存在了，`create_all()` 直接略过了它**，你的**新字段根本加不进数据库**。

### 3. 极易引发数据灾难

有人可能会想：“既然它不会修改已存在的表，那我配合 `drop_all()` 先删再建不就行了？”

- **这在线上是自杀行为。** **`drop_all()` 会直接清空所有数据**。

  ​	在实际开发中，我们需要的是**保留旧数据的前提下修改结构**（比如把字段 A 的类型从 Int 改成 String，并把旧数据转换过去），这是 **`create_all()` 根本无法做到的**。

  ​	换句话说，**SQLAlchemy 在创建表之后是不允许修改表结构的**，所以只能**通过第三方数据库迁移工具 Alembic 来实现**。

# 核心概念

> [!NOTE]
>
> ​	**Alembic** 是由 SQLAlchemy 作者（Mike Bayer）开发的**轻量级数据库迁移工具**。它通常与 SQLAlchemy 配合使用，能够**像 Git 管理代码版本一样，自动追踪、管理和应用数据库表结构（Schema）的变更记录**（比如新增字段、修改数据类型）。
>
> > 文档：https://alembic.sqlalchemy.org.cn/en/latest/index.html

## 为什么需要 Alembic？

​	把数据库想象成代码。在开发软件时，我们用 Git 来管理代码：谁删了一行、谁加了个函数，Git 都记清清楚楚，还能随时回滚、合并分支。

​	但数据库的结构（Schema）默认是没办法用 Git 直接管理的。如果没有像 Alembic 这样的数据库迁移（Migration）工具，开发和上线就会变成一场灾难。

### 协同工作的核心痛点

具体来说，我们需要 Alembic 主要为了解决以下 4 大核心痛点：

#### 1. 终结痛苦的“手动同步 SQL”

在没有迁移工具的时代，团队开发是这样协作的：

- **同事 A** 在本地给 `users` 表加了一个 `phone_number` 字段。他必须在群里发一句：“大家注意下，上线前记得去本地执行一下 `ALTER TABLE users ADD COLUMN phone_number VARCHAR(20);`”
- **同事 B** 漏看了消息，代码一拉下来直接报错崩溃
- **部署生产环境** 时，负责人得小心翼翼地把这几周所有人发过的 SQL 语句收集起来，**人工去线上数据库执行**，极其容易漏掉或写错

**有了 Alembic：** 同事 A **运行命令自动生成一个迁移脚本并提交到 Git**。同事 B 和生产环境**只需要拉取代码，运行 `alembic upgrade head` 命名，对应数据库就会自动更新对应的表结构**，再也不用人工传口令。（就像 **`git merge\git pull` 时的本地 head 指针同步最新版本**）

#### 2. 代码与数据库结构的“强绑定”

在基于 SQLAlchemy 的项目中，我们在 Python 代码里定义 Model 表模型（比如用 `Column` 定义字段）。

- **痛点：** **修改**了 Python **Model 的代码**，**数据库**并**不会自己改变**

- **Alembic 的解决方式：** 它扮演了**代码**与**真实数据库**之间的**桥梁**。

  ​	通过 **`--autogenerate` 参数**，Alembic 会肉眼**对比 Python Model 表模型 与 数据库表结构 两者的差异**，自动帮你把 **Python 代码的修改“翻译”成数据库能听懂的 DDL 语句**（如 `CREATE TABLE`、`ALTER TABLE`）。

#### 3. 安全的“版本回滚”能力

版本上线后难免遇到 Bug。如果是代码出问题，用 Git 几秒钟就能回滚。但如果是数据库表结构改错了怎么办？

- 纯手动管理时，你得临时去查 `DROP INDEX` 或者 `ALTER TABLE ... DROP COLUMN` 的语法，在线上紧张地敲命令，极易引发二次事故

- **有了 Alembic：** 每个**迁移脚本**都**强制包含 `upgrade()`（怎么升）**和 **`downgrade()`（怎么降）**。

  ​	线上出了问题，一个命令 **`alembic downgrade -1`**，数据库立刻安全地**退回**到**上一个稳定状态**。（就像 **`git reset` 回滚**）

#### 4. 多人协作时的“分支冲突解决”

当团队多个人同时在开发不同的功能，并且都修改了数据库时：

- 开发者 A 在 `feature-1` 分支加了表 A。
- 开发者 B 在 `feature-2` 分支加了表 B。

如果直接硬改数据库，两边的修改会打架。Alembic 的**迁移脚本**是**有序的链表结构**。

当两个**分支合并**导致**迁移历史出现“分叉（Branch）”**时，Alembic 会明确报错提醒，并提供 **`alembic merge` 命令**让你优雅地**把两个数据库变更合并成一条线**。（就像 **`git merge` 分支合并**）

### 核心工作原理（版本控制）

> [!IMPORTANT]
>
> Alembic 的工作原理类似于代码的 **Git**：
>
> 1. **生成迁移脚本（类似于 Git Commit）：** 当**修改了 SQLModel 的模型**后，运行命令，Alembic 会**自动对比代码和数据库的差异**，生成一个形如 `version_1_add_phone_count.py` 的**迁移文件**
> 2. **审查脚本：** 开发者可以查看这个文件，**确保自动生成的 SQL 语句是安全**的
> 3. **执行迁移：** 在**部署到线上时，运行 `alembic upgrade head`，它会安全地在保留原数据的基础上**，把**数据库升级**到**最新版本**

### 核心总结

| **维度**       | **传统手工管理**                     | **使用 Alembic 管理**                        |
| -------------- | ------------------------------------ | -------------------------------------------- |
| **变更记录**   | 散落在聊天记录、文档或记忆中         | 严格保存在 Git 仓库的 **`versions/` 目录**中 |
| **团队同步**   | 靠吼、靠手动复制执行 SQL             | **一键 `alembic upgrade head` 自动同步对齐** |
| **环境一致性** | 开发、测试、生产环境的结构可能对不上 | 确保**所有环境**的**数据库版本完全一致**     |
| **出错回滚**   | 临时手写反向 SQL，高风险             | **`alembic downgrade` 幂等回滚**，低风险     |

​	简而言之，**Alembic 就是数据库的 Git**。它解决的是**如何在不动已有数据库数据的基础表之上，优雅的解决在协同工作时修改表结构并同步给其他同事**的问题；

​	只要项目需要**团队协作**、需要**持续迭代**、或者需要**部署到生产环境**，它就是不可或缺的**工程基础设施**。

# 本地项目安装

## 安装过程

> [!IMPORTANT]
>
> 除了其他依赖项之外，Alembic 的安装过程将**确保安装了 [SQLAlchemy](https://sqlalchemy.org.cn/)。**
>
> Alembic 将与 **1.3.0** 版本及更高版本的SQLAlchemy 协同工作。
>
> - *在 1.5.0 版本中更改：*不再支持低于 1.3.0 版本的 SQLAlchemy
>
> Alembic 支持 **3.8 及更高版本** 的 Python
>
> - *在 1.13 版本中更改：*Alembic 现在支持 Python 3.8 及更高版本

**Alembic** 是**运行在每个项目中**的**基础设施配置**，所以需要通过**激活并进入虚拟环境**后，**在当前项目中的 `.venv` 虚拟环境中安装**：

- **`pip` 原生模式**：

  ```sh
  # 先进入虚拟环境中
  $ ./.venv/Script/activate
  
  (poetry-demo1-py3.14) PS > $pip install alembic 
  # 将 alembic 安装到当前项目的虚拟环境中（.venv/Lib/site-packages）
  ```

- **`poetry` 依赖管理模式**：

  ```sh
  $poetry add alembic 
  # 直接 add 安装即可，poetry 会自动识别到当前项目的 .venv 虚拟环境并安装 （.venv/Lib/site-packages）
  ```

## 其他指令

### `--version` 查看版本号

核心作用：Alembic 安装成功之后，提供了一个 **`alembic` 脚手架指令**，可以**通过 `alembic --version` 查看当前版本号**。

- 注：需**在 `.venv` 虚拟环境中使用**（如果是**安装在本地项目中**）

```sh
(poetry-demo1-py3.14) PS > alembic --version
python.exe C:\Users\win\Desktop\Test\Python\poetry_demo1\.venv\Scripts\alembic 1.18.5
```

# `init` 初始化创建 Alembic 迁移环境

## 模板创建

### 通用模板

- 在使用 Alembic 之前需要**先建立一个 Alembic 脚本环境**

> [!IMPORTANT]
>
> ​	Alembic 安装好之后，它**提供了一个 `alembic` 指令**，由于 Alembic 是**每个项目运行的独立基础工程设施**，所以需**在本地项目中，激活并进入的 `.venv` 虚拟环境中使用 `alembic` 相关指令**。

```sh
$alembic init alembic

# alembic: 本地项目根目录下生成的数据库迁移目录名，可以是其他，但建议默认为 alembic

# 示例：
(.venv) ➜ alembic init alembic
    Creating directory C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic ...  done
    Creating directory C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions ...  done
    Generating C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic.ini ...  done
    Generating C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\env.py ...  done
    Generating C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\README ...  done
    Generating C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\script.py.mako ...  done
    Please edit configuration/connection/logging settings in 	C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic.ini before proceeding.
```

> [!NOTE]
>
> **`alembic init alembic` 会在当前本地项目根目录下，自动生成如下目录结构**：
>
> ```css
> ├── alembic.ini          # 全局配置文件（主要用来配置数据库连接）
> └── alembic/             # 迁移代码目录
>     ├── env.py           # 核心运行环境脚本（每次执行迁移命令时都会调用）
>     ├── README			 # 说明文件
> 	├── script.py.mako	 # mako 模板文件，用于生成新的迁移脚本文件
>     └── versions/        # 存放所有自动生成的版本脚本（初期为空）
> ```

### `-t` 指定初始化模板

核心作用：大多数情况下，**`alembic init` 使用的是通用模板**，也可以**选择通过 `-t`、`--template` 参数来选择一个初始化的模板**。

核心价值：根据**不同的项目类型，选择不同的 Alembic 生成模板（`alembic/` 目录中的文件生成内容不一致）**，以**更好的应对不同的业务架构。**

```sh
$alembic init -t <模板类型> <目录名称（alembic | 其他...）>
```

#### `list_templates` 支持的模板类型

> [!IMPORTANT]
>
> 注意：在**绝大多数情况下**，**数据库迁移工具**最好采用**同步迁移模式，**这样最稳妥，所以**直接选用默认通用模板即可**！

> [!NOTE]
>
> Alembic 目前支持三个初始化模板「通过 **`alembic list_templates` 可以查看支持的模板类型**」。
>
> ```sh
> $alembic list_templates
> Available templates:
> 
> async - Generic single-database configuration with an async dbapi.
> generic - Generic single-database configuration.
> multidb - Rudimentary multi-database configuration.
> pyproject - pyproject configuration, based on the generic configuration.
> pyproject_async - pyproject configuration, with an async dbapi.
> 
> Templates are used via the 'init' command, e.g.:
> 
>   alembic init --template generic ./scripts
> ```
>
> 说明：
>
> | 项目类型                              | 推荐模板              |
> | :------------------------------------ | :-------------------- |
> | **传统同步项目**                      | **`generic`**         |
> | **现代同步项目（用 pyproject.toml）** | **`pyproject`**       |
> | **FastAPI / 异步项目**                | **`async`**           |
> | **异步 + 现代化配置**                 | **`pyproject_async`** |
> | **多数据库/分库**                     | **`multidb`**         |

##### 配置模板对比

1. **`generic`** - **基础同步配置（✅️推荐）**

   > - 最标准的单数据库配置
   > - 使用**同步** DBAPI（如 `psycopg2`、`pymysql`）
   > - 适用于传统的同步 SQLAlchemy 应用
   > - 迁移脚本中使用同步操作

2. **`async`** - **异步单数据库配置**

   > - 针对**异步** DBAPI 优化（如 `asyncpg`、`aiosqlite`）
   > - 迁移脚本支持 `async def` 函数
   > - 适用于使用 SQLAlchemy 异步特性的项目
   > - 需要配合 `asyncio` 运行环境

3. **`multidb`** - **多数据库配置**

   > - 支持**多个数据库**连接（分库、读写分离等）
   > - 在 `env.py` 中配置多个数据库引擎
   > - 可以针对不同数据库执行不同迁移
   > - 适用于复杂的企业级应用

4. **`pyproject`** - **PyProject 同步配置**

   > - 基于 `generic`，但使用 **pyproject.toml** 管理配置
   > - 迁移配置从 `pyproject.toml` 读取
   > - 更现代的项目结构（替代 setup.py）
   > - 仍使用同步 DBAPI

5. **`pyproject_async`** - **PyProject 异步配置**

   > - 结合了 `pyproject` 和 `async` 的特性
   > - 从 `pyproject.toml` 读取配置
   > - 使用异步 DBAPI
   > - 现代化项目 + 异步的最佳组合

## `alembic.ini` 全局配置文件

核心定义：Alembic 迁移工具的**全局配置文件**。

> ​	当**运行任何 `alembic` 命令**时，Alembic 都会**在当前目录下寻找 `alembic.ini` 全局配置文件**，**读取里面的基本参数**。如果没有它，Alembic 甚至连工具都无法启动。

> [!WARNING]
>
> 注意：**千万不要在 `alembic.ini` 配置文件中写 `#` 中文注释，否则会引发编码问题！**

### 核心作用

`alembic.ini` 全局配置文件的核心作用可以细分为如下几个方面：

#### 1. 指定迁移脚本的存放路径

```ini
[alembic] # Alembic 核心配置
script_location = %(here)s/alembic
```

- **`script_location` 参数**：

  **决定**了 Alembic **生成的 `xxx.py` 迁移脚本文件（诸如 `versions/` 文件夹），应该放在哪个目录下**。**默认 `alembic/` 目录**。

核心作用：告诉 Alembic **应该去哪个文件夹下寻找 `env.py`、`script.py.mako`（模板文件）以及所有的版本迁移脚本**。

****

#### 2. 配置数据库连接字符串

*这是最重要、最常用的配置项*

```ini
[alembic] # Alembic 核心配置
sqlalchemy.url = driver://user:pass@localhost/dbname
```

- **`sqlalchemy.url` 参数**：让 Alembic 知道应该**连接哪个数据库**去**执行迁移**。

> [!WARNING]
>
> 在实际生产开发中，为了安全，**生产环境通常会在 `env.py` 中写代码动态覆盖这个 `sqlalchemy.url` 参数（通过 `.env` 系统环境变量配置文件）**，仅限于在本地开发或简单项目中，直接写在这里最方便。

****

#### 3. 控制版本迁移文件的命名格式

默认情况下，Alembic 生成的脚本名字是一串随机字符串（如 `1a2b3c4d5e6f_message.py`）。

通过 `alembic.ini` 中的 `file_template` 参数，可以自定义命名规则：

```ini
[alembic] # Alembic 核心配置
file_template = %%(year)d_%%(month).2d_%%(day).2d_%%(hour).2d%%(minute).2d-%%(rev)s_%%(slug)s
```

核心作用：让生成的迁移文件带上时间戳（例如 `2026_07_14_1200-1a2b3c4d5e6f_init.py`），这在多人协同开发时**极大地方便了文件按时间排序**，减少合并冲突。

##### `file_template` 自定义命名格式

> [!NOTE]
>
> 如果不进行任何配置，直接运行 `alembic revision -m "描述信息"`，生成的迁移文件默认命名格式为：
>
> **`{版本号}_{描述信息}.py`** 
>
> - **版本号ID（rev）**：Alembic 自动生成的一串随机字符（如 `ae1027a6acf`）。这个ID是**全局唯一**的，用于在迁移历史中精确标识这个版本。
> - **描述信息（slug）**：你在命令中 `-m` 参数后提供的文本。Alembic 会将其处理成一个简洁的、可读的标识，通常用下划线连接单词。
>
> 一个典型的文件名就像这样：`ae1027a6acf_add_user_table.py`。
>
> > [!IMPORTANT]
> >
> > 在多人协作或维护周期较长的项目中，**仅用随机版本号会让按时间顺序浏览文件变得困难**。因此，很多团队会采用以下两种优化方案：
> >
> > 1. **在文件名中加入时间戳（推荐的通用做法）**
> >
> >    这是最广泛使用的实践，通过**修改项目根目录下 `alembic.ini` 配置文件中的 `file_template` 选项实现**。
> >
> >    这样可以让迁移文件在文件夹中按创建时间**自然排序**，极大方便了历史查找。
> >
> >    常见的**时间模板配置**如下：
> >
> >    - **按日期排序**：
> >
> >      ```ini
> >      file_template = %%(year)d-%%(month).2d-%%(day).2d_%%(rev)s_%%(slug)s
> >      
> >      # rev:  版本号唯一ID
> >      # slug: -m 的描述信息
> >      ```
> >
> >      生成的文件名示例：`2026-07-14_ae1027a6acf_add_user_table.py` 
> >
> >    - **按Unix时间戳排序（一种更简洁的方案）**：
> >
> >      ```ini
> >      file_template = %%(epoch)d_%%(rev)s_%%(slug)s
> >      ```
> >
> >      生成的文件名示例：`1720944000_ae1027a6acf_add_user_table.py` 
> >
> > 2. **使用有顺序的数字版本号（特定项目的规范）**
> >
> >    这是一种特定于项目的实践。例如，OpenStack Sahara 项目使用**三位数的递增数字**作为版本号（如 `007_my_new_revision.py`），并手动修改脚本内的 `revision` 变量来保证顺序。这种方法能提供最清晰的顺序，但需要手动维护，**自动化程度不如时间戳方案**，所以在更通用的项目中不如前者流行。

****

#### 4. 配置日志系统

`alembic.ini` 配置文件后半部分，通常充斥着大量的 `[loggers]`、`[handlers]`、`[formatters]` 配置。

```ini
[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARNING
handlers = console
qualname =

[logger_sqlalchemy]
level = WARNING
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

核心作用：

​	这些参数**控制着 Alembic 在终端里打印日志的详细程度（INFO、DEBUG、WARN）**。

​	比如，可以开启 SQLAlchemy 的日志，这样在执行迁移时，终端不仅会显示 Alembic 的提示，还会**把底层的纯 SQL 语句一条条打印出来**，方便你调试。

****

#### 5. 多环境/多数据库配置

如果**一个项目里有多个数据库**，或者**区分了开发环境、测试环境**，你可以**在 `alembic.ini` 中定义多个“节点（Section）”**：

```ini
[dev] # 开发环境
sqlalchemy.url = postgresql://dev_user@localhost/dev_db

[prod] # 生产环境
sqlalchemy.url = postgresql://prod_user@remote/prod_db
```

后续可**通过 `env.py` 文件，获取 `alembic.ini` 文件中的自定义参数**：

```python
from alembic import context

# 这是Alembic配置对象，提供访问正在使用的.ini文件中的数值。
config = context.config

dev_options = config.get_main_option("sqlalchemy.url")

# 也可以动态设置覆盖（推荐）
config.set_main_option('sqlalchemy.url', DBConfig.DATABASE_URL)
```

核心作用：运行命令时，可以通过 **`alembic --name [dev | prod] upgrade head` 来自由切换不同的数据库环境**。

### 核心总结

#### 三者的协作关系

用一个**公司运作**的比喻来看看 `alembic.ini`、`env.py` 和 `versions/ 脚本` 是如何协同工作的：

- **`alembic.ini`（规章制度/静态蓝图）**：规定了公司在哪办公（路径）、去哪送货（数据库地址）、日志怎么写
- **`env.py`（总经理/动态执行者）**：负责**具体的业务逻辑**，拉来 SQLAlchemy 模型，临时调整送货地址（读取环境变量），决定今天是在线送货还是离线出方案
- **`versions/\*.py`（流水线工人/具体任务）**：只**负责执行最具体的改动**，比如“新增一张用户表”、“删除一个字段”

#### 最佳实践配置

```ini
[alembic]
# 配置迁移脚本文件存放的目录。默认 alembic/versions
script_location = %(here)s/alembic

prepend_sys_path = .

path_separator = os

# 配置数据库连接信息（同步）
sqlalchemy.url = postgresql+psycopg2://xxx:xxx@localhost:5432/xxx

# 配置 version/ 迁移脚本文件的文件名格式（2026-07-14_ae1027a6acf_add_user_table.py）
file_template = %%(year)d-%%(month).2d-%%(day).2d_%%(rev)s_%%(slug)s

...
```

## `alembic/` 主目录

> [!NOTE]
>
> **`alembic init alembic` 会在当前本地项目根目录下，自动生成如下目录结构**：
>
> ```css
> ├── alembic.ini          # 全局配置文件（主要用来配置数据库连接）
> └── alembic/             # 迁移代码目录
>     ├── env.py           # 核心运行环境脚本（每次执行迁移命令时都会调用）
>     ├── README			 # 说明文件
> 	├── script.py.mako	 # mako 模板文件，用于生成新的迁移脚本文件
>     └── versions/        # 存放所有自动生成的版本脚本（初期为空）
> 
> # 注意：除了在运行过程中所产生的 __pycache__ 缓存文件，需要在 .gitignore 文件中屏蔽之外，其他文件全部都要放行！
> ```

- **`alembic/` 主目录**：

  ​	位于**项目根目录中**，是**迁移环境的主目录**。

  ​	可以将其**命名为任何名称**，在**多数据库应用程序中**，可以**为每个数据库单独设置一个 Alembic 脚本目录**。

- **`README` 文件**：**说明文件**，初始化完成时没有什么意义

### `env.py` 运行时脚本文件（核心）

> Alembic 包含一组初始化模板，其中包含针对不同用例的不同种类的 `env.py` 运行脚本文件。

在 Alembic 中，`env.py` 是整个迁移工具的**核心大脑**和**入口文件**。

当**运行 `alembic revision --autogenerate` 或 `alembic upgrade head` 等命令**时，Alembic 都会在后台**先执行一遍 `env.py`**。

- 核心作用：**配置数据库连接环境（通过 SQLAlchemy 数据库连接引擎）** 与 **决定如何执行数据库迁移**。

#### 主要内容讲解

```python
from logging.config import fileConfig

from sqlalchemy import engine_from_config
from sqlalchemy import pool
from alembic import context

# 这是Alembic配置对象，提供访问正在使用的.ini文件中的数值。
config = context.config

# 解释 Python 日志记录的配置文件。
# 该行基本上设置了记录器。
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

    
# ============== 1. 添加 ORM 模型元数据，通过反射机制与数据库实体表进行对比，生成对应的差异迁移脚本 ===============#
# 在这里添加应用中 ORM 模型的 Metadata 元数据对象，为 'autogenerate' 自动生成迁移脚本文件提供支持
# from <应用目录> import <ORM 模型>
from sqlmodel import SQLModel
from src.db.models import Base, User
target_metadata = Base.metadata # 1. SQLAlchemy 方式
target_metadata = SQLModel.metadata # 2. SQLModel 方式
# 或者更通用的方式
target_metadata = [User.metadata,...] 
# 3. SQLModel 和 SQLAlchemy 都可用，但比较麻烦，每一个 ORM 模型类都需要引入添加，但也更灵活


# ============== 2. 示范如何读取 alembic.ini 配置文件中的自定义参数。=========================================#
# 例如、在 alembic.ini 配置文件中：
# [alembic]
# my_option = hello
# alembic_options = config.get_main_option("my_option")
# ... etc.
# 如果不需要在 alembic.ini 里加自定义配置，直接无视或删掉这两行注释即可。
from src.db.config import DBConfig # 自定义数据库配置项

# 在运行 `alembic revision --autogenerate` 或 `alembic upgrade head` 等命令时，
# 动态执行该 env.py 文件，并动态获取数据库连接配置引入到 Alembic 配置中，以达到覆盖 alembic.ini 配置文件的目的
config.set_main_option('sqlalchemy.url', DBConfig.DATABASE_URL)

# ============== 3. offline 离线模式 &  online 在线模式 的配置 =========================================#
# --> 离线迁移函数
def run_migrations_offline() -> None:
    """在'离线'模式下运行迁移。

    需要提供一个 数据库连接 URL 配置上下文，并跳过引擎创建
    之后开启数据库连接事务，执行 context.execute() 完成 SQL 字符串输出
	
	# 核心作用：不连接数据库，只生成迁移的 SQL 脚本。（生成 SQL 语句脚本，人工审核）
	
	核心过程：
	1. 生成 SQL 脚本：运行 alembic upgrade head --sql，Alembic 会调用这个函数，在控制台打印出（或导出成 .sql 文件）本次迁移所需的全部标准 SQL 语句。

	2. 供人工审核：你可以把生成的 SQL 脚本交给 DBA 审核，确认无误后，再由 DBA 手动或通过 CI/CD 导入数据库执行。
    """
    
    url = config.get_main_option("sqlalchemy.url")
    # 从 alembic.ini 中读取数据库连接字符串 URL 。
    # 虽然是离线模式，但 Alembic 需要知道你用的是 MySQL、PostgreSQL 还是 Oracle，以便生成对应数据库的 SQL 语法（比如各数据库的 ALTER TABLE 语法是不同的）。
    
    # 配置 Alembic 上下文
    context.configure(
        url=url, # 数据库连接URL
        target_metadata=target_metadata, # 绑定元数据（表结构）
        literal_binds=True, # 将 SQL 中的变量参数 ? 替换为具体值，便于生成完整的 SQL
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction(): # 开启一个事务连接
        context.run_migrations()
        # 开始分析版本差异，并将原本要写入数据库的修改，转为 SQL 字符串文本输出。
        
    # --> 触发方式：alembic upgrade head --sql > migration.sql
    # 把升级到最新版本所需的 SQL 语句全部导出到 migration.sql 文件中


# --> 在线迁移函数（默认）
def run_migrations_online() -> None:
    """在“在线”模式下运行迁移。

    在这种情况下我们需要创建一个引擎
    并将连接与上下文关联起来。
	
	核心作用：真正连接到数据库，并直接在数据库中执行建表、修改表结构等迁移操作。
	执行过程：
		1. 自动比对状态：它会连上数据库，查看 alembic_version 表，确认数据库当前在哪一个版本。
		2. 实时生效修改：把你的迁移脚本（比如新加的字段、新创建的表）直接落实到真实的数据库中。
    """
    
    # 1. 创建数据库连接引擎
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        # 读取 alembic.ini 配置文件中以 sqlalchemy. 开头的配置项，以此建立一个数据库连接对象
        
        prefix="sqlalchemy.", # 如 sqlalchemy.url 数据库连接字符串
        
        poolclass=pool.NullPool, # “不使用连接池”
    )

    # 2. 开始真正使用数据库连接
    with connectable.connect() as connection:
        # 配置 Alembic 上下文，将数据库连接 connection 和 target_metadata 元数据（表结构）绑定在一起，这样 Alembic 才知道要把修改应用到哪个数据库，以及跟谁去比对结构。
        context.configure(connection=connection, target_metadata=target_metadata)

        with context.begin_transaction(): # 创建一个事务
            context.run_migrations()
            # 开始执行迁移。真正向数据库发送 SQL 语句并执行。
	# --> 触发方式：alembic upgrade head
    # 直接让数据库升级到最新版本。
    
    
# 判断当前的环境（离线、在线），执行对应的函数
if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

#### 核心作用

##### 1. 桥接 SQLAlchemy 模型（自动检测）

在 `env.py` 文件中，有一行**非常关键的变量设置**：

```python
# ============== 1. 添加 ORM 模型元数据，通过反射机制与数据库实体表进行对比，生成对应的差异迁移脚本 ===============#
# 在这里添加应用中 ORM 模型的 Metadata 元数据对象，为 'autogenerate' 自动生成迁移脚本文件提供支持
# from <应用目录> import <ORM 模型>
from sqlmodel import SQLModel
from src.db.models import (
#    Base,
    User,
)  # 显式导入所有 ORM 模型，以便 Alembic 自动生成迁移脚本，否则无法检测到模型变化。

# target_metadata = Base.metadata # 1. SQLAlchemy 方式

target_metadata = SQLModel.metadata # 2. SQLModel 方式

# 或者更通用的方式
target_metadata = [User.metadata,...] 
# 3. SQLModel 和 SQLAlchemy 都可用，但比较麻烦，每一个 ORM 模型类都需要引入添加，但也更灵活
```

核心作用：

​	Alembic **本身并不知道项目中写了哪些 SQLAlchemy 模型**。在 `env.py` 文件中**将项目的 SQLAlchemy ORM 模型类的 `metadata` 元数据传递给它**；

​	它才能在 **`alembic --autogenerate` 更新数据库迁移版本** 时，拿**代码中的 ORM 模型结构** 去和 **数据库里的真实表结构** 做**对比**，从而**自动生成 `versions/` 目录下的迁移脚本**。

> [!NOTE]
>
> `db/models/__init__.py`：统一管理导出
>
> ```python
> from src.db.models.user import User
> ...# 其他数据库表模型
> # from sqlalchemy.ext.declarative import declarative_base # SQLAlchemy 方式
> 
> # Base = declarative_base()
> 
> __all__ = [
> #    "Base",
>     "User",
> ]
> ```

###### 关于迁移脚本文件的内容制定

核心描述：

​	**`version/` 目录下的 `xx.py` 迁移脚本文件的生成内容是由 `script.py.mako` 文件制定的**。

​	由于 **`script.py.mako` 文件**在**初始化时只编写了关于 SQLAlchemy 的内容**，如果使用的是 **SQLModel**，则**需要额外写入一句 `import sqlmodel`：**

```python
"""${message}

Revision ID: ${up_revision}
Revises: ${down_revision | comma,n}
Create Date: ${create_date}

"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa
import sqlmodel # ⬅️ 这里再加一句，后续生成的迁移脚本文件将包含这一句
${imports if imports else ""}

# revision identifiers, used by Alembic.
revision: str = ${repr(up_revision)}
down_revision: Union[str, Sequence[str], None] = ${repr(down_revision)}
branch_labels: Union[str, Sequence[str], None] = ${repr(branch_labels)}
depends_on: Union[str, Sequence[str], None] = ${repr(depends_on)}


def upgrade() -> None:
    """Upgrade schema."""
    ${upgrades if upgrades else "pass"}


def downgrade() -> None:
    """Downgrade schema."""
    ${downgrades if downgrades else "pass"}

```

否则在生成的 `xx.py` 迁移脚本文件中，将找不到对应的 `sqlmodel` 模块。

****

##### 2. 读取并覆盖 `alembic.ini` 配置

**默认**情况下，Alembic 的**数据库连接地址是写死在 `alembic.ini` 配置文件中**的（**`sqlalchemy.url` 配置项**）：

```ini
# alembic.ini 配置文件
...
sqlalchemy.url = postgresql+psycopg2://xxx:xxx@localhost:5432/xxx
...
```

但在**实际开发中**，通常**需要把敏感的数据库密码放在环境变量文件 `.env` 中**：

```ini
DATABASE_URL=postgresql+psycopg2://xxx:xxx@localhost:5432/xxx
```

核心作用：

​	可以**在 `env.py` 文件中编写 Python 代码**，**动态地从  `.env`  系统环境变量配置文件中读取数据库连接 URL**，然后**覆盖掉 `alembic.ini` 中的 `sqlalchemy.url` 死数据**。

​	这让项目具备了在**开发、测试、生产环境切换**的能力。

> [!IMPORTANT]
>
> **`.env` 系统环境变量配置文件**：
>
> ```ini
> DATABASE_URL_SYNC=postgresql+psycopg2://postgres:123456@localhost:5432/alembic_test 
> # 同步引擎，用于 Alembic 数据库迁移
> DATABASE_URL_ASYNC=postgresql+asyncpg://postgres:123456@localhost:5432/alembic_test 
> # 异步引擎，用于 FastAPI 数据库连接
> DB_HOST="127.0.0.1"
> ```
>
> **`db/config.py` 数据库配置文件**：
>
> ```python
> # 项目配置文件相关代码
> import os
> from pydantic_settings import BaseSettings, SettingsConfigDict
> 
> # 获取当前环境变量，默认为 development，生产环境则是 production
> env_state = os.getenv("ENV", "development")
> print("env_state,", env_state)
> 
> 
> class __Settings(BaseSettings):
>  DATABASE_URL_SYNC: str | None = (
>      None  # 实际上匹配获取的是 .env 文件的 DATABASE_URL_SYNC 变量
>  )
> 
>  DATABASE_URL_ASYNC: str | None = (
>      None  # 实际上匹配获取的是 .env 文件的 DATABASE_URL_ASYNC 变量
>  )
> 
>  # 自动提取 .env 文件内的所有变量，并于 __Settings 类的类属性建立映射关系，最终形成一个 Python 字典
>  model_config = SettingsConfigDict(
>      # 将所有获取到的 .env 键名都自动添加上 DATABASE_ 前缀，用以类属性匹配 .env 的同名配置项
>      # env_prefix="DATABASE_",
>      # 如果是开发环境，则使用.env 文件，否则使用.env.production 文件
>      # ⚠️注意：env_files 默认会从项目根目录下查找，所以 .env 文件最好是放在根目录下，否则无法查找到
>      env_file=(".env", f".env.{env_state}"),
>      env_file_encoding="utf-8",
>      extra="ignore",  # 允许 .env 文件中存在未在 __Settings 类中定义的变量，并打包在一起
>  )
> 
> 
> # 将 Settings 类实例化，导出给外部使用
> DBConfig = __Settings()
> ```
>
> **`env.py` Alembic 运行时脚本文件：**
>
> ```python
> from src.db.config import DBConfig # 自定义数据库配置项
> 
> # 在运行 `alembic revision --autogenerate` 或 `alembic upgrade head` 等命令时，
> # 动态执行该 env.py 文件，并动态获取数据库连接配置引入到 Alembic 配置中，以达到覆盖 alembic.ini 配置文件的目的
> config.set_main_option('sqlalchemy.url', DBConfig.DATABASE_URL_SYNC)

****

##### 3. 定义 “离线”、“在线” 迁移模式

**`env.py` 文件内部**默认将**迁移模式**分为了**两个函数**，处理两种不同的场景：

- **`run_migrations_offline()`（离线模式）**：

  当运行以下指令时：

  ```sh
  $alembic upgrade head --sql > <xxx>.sql	# 获取最新版本的迁移脚本记录，并生成 SQL
  ```

  核心作用：此时 Alembic **不会真正连接到数据库**，而是**根据 `version/` 目录下最新版本的 `xxx.py` 迁移脚本，生成一堆 SQL 语句字符串打印在屏幕上**或**导出到 `<xxx>.sql` 文件**。

  适用场景：

  - **供人工审核**：可以把**生成的 SQL 脚本交给 DBA 审核，确认无误后，再由 DBA 手动或通过 CI/CD 导入数据库执行**。

- **`run_migrations_online()`（在线模式）**：

  当运行以下指令时：

  ```sh
  $alembic upgrade head # 更新到最新版本的迁移脚本记录
  ```

  核心作用：

  ​	Alembic 会**利用 SQLAlchemy 的数据库连接引擎 `engine` 连接到数据库**，并**根据所给定的 `target_metadata = <ORM 模型类>.metadata` ORM 表模型** 与 **数据库中真实的表结构**进行**对比**，实现**在数据库中直接创建、修改表结构、更新 `alembic_version` 版本表记录**。

  适用场景：正常的**日常开发迁移**。

****

##### 4. 自定义过滤与路由行为

如果有一些特殊的数据库运维需求，全部要在 `env.py` 里配置。例如：

- **忽略特定表**：数据库里有一些第三方工具生成的表（如 Celery 的表），你不希望 Alembic 去动它们。

  ​	你可以在 `env.py` 里的 `context.configure()` 中配置 `include_object` 过滤器，让 Alembic 自动忽略这些表。

- **多数据库迁移**：如果你的项目同时连接了两个甚至多个不同的数据库，你需要修改 `env.py` 来实现多数据库引擎的路由切换。

##### 核心总结

**`alembic.ini`** 只是一个**死板的配置文件**，而 **`env.py`** 是一个**活的 Python 脚本**。

它负责：

- **加载 SQLAlchemy `Base.metadata`**（让 Alembic 知道你的 Model 在哪）
- **读取 `alembic.ini` 里的数据库连接字符串**（让 Alembic 知道数据库在哪）【**后续会用自定义配置**】
- 决定了**迁移**是以**在线模式（Online）**直接**连数据库执行**，还是以**离线模式（Offline）**仅仅**生成 SQL 脚本供 DBA 人工审核**

然后把这一切打包准备好，交给 Alembic 的核心引擎去执行迁移。

#### 自定义 Schema 检索

> [!IMPORTANT]
>
> 核心要点：Alembic 默认情况下**只会检查 `public` Schema**！
>
> 所以当出现 `alembic revision ...` 生成的脚本文件充满了 `create_table()` 时，大概率是因为 Alembic 去 `public` Schema 模式下找了，但我们定义的表是放在其他 Schema 模式的，所以就会重复建表。

##### 解决方案

假设有一张表是 `mpass` 模式下的：

```python
class User(SQLModel, table=True):
    __tablename__: ClassVar[str] = "users"

    ...

    __table_args__ = (
        {"extend_existing": True, "schema": "mpass", "comment": "用户表"},
    )

```

在 `env.py` 文件中，添加如下配置：

```python
def include_name(name, type_, parent_names):
    if type_ == "schema":
        # 只让 Alembic 扫描 what2eat 这个 schema（以及默认的 public，如果不写 public，Alembic 只扫 what2eat）
        return name in ["mpass", "public"]
    	# 后续再有其他自定义 Schema 模式要扫描，则加入该数组即可！
    return True


def run_migrations_offline() -> None: # 离线模式
    ...
    
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        include_schemas=True,  # <--- 开启 Schema 扫描
        include_name=include_name,  # <--- 指定具体扫描哪些 Schema
    )
    
	...

def run_migrations_online() -> None: # 在线模式
	
    ... 
    
    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
            include_schemas=True,  # <--- 开启 Schema 扫描
            include_name=include_name,  # <--- 指定具体扫描哪些 Schema
        	# 等价于 PostgreSQL 的 SET search_path TO mpass, public;
        )

	...
```



#### `metadata` 元数据配置

在 Alembic 的 `env.py` 文件中会有一行极其重要并关键的配置项：

> 在 Alembic 的 `env.py` 文件中，`target_metadata = Base.metadata` 这行代码起到了**桥梁**的作用。
>
> 简单来说，它的核心作用是：**告诉 Alembic 你的数据库模型（Models）长什么样，以便 Alembic 能够自动检测模型变化并生成迁移脚本。**

```python
# =========== 1. 添加 ORM 模型元数据，通过反射机制与数据库实体表进行对比，生成对应的差异迁移脚本 ===========#
# 在这里添加应用中 ORM 模型的 Metadata 元数据对象，为 'autogenerate' 自动生成迁移脚本文件提供支持
# from <应用目录> import <ORM 模型>
from sqlmodel import SQLModel
from src.db.models import (
#    Base,
User,
)  # 显式导入所有 ORM 模型，以便 Alembic 自动生成迁移脚本，否则无法检测到模型变化。

# target_metadata = Base.metadata # 1. SQLAlchemy 方式

target_metadata = SQLModel.metadata # 2. SQLModel 方式

# 或者更通用的方式
target_metadata = [User.metadata,...] 
# 3. SQLModel 和 SQLAlchemy 都可用，但比较麻烦，每一个 ORM 模型类都需要引入添加，但也更灵活
```

##### 核心作用（启用“自动生成迁移”）

Alembic 最强大的功能之一是 **`alembic revision --autogenerate`**。它可以**自动对比**你**本地 Python 代码中的数据模型**与**实际数据库中的表结构**，并**自动生成升级/降级脚本**。

要实现这个功能，Alembic 必须知道两样东西：

1. **实际数据库的结构**：通过 `env.py` 中配置的数据库连接（Database Connection）实时读取
2. **你期望的数据库结构（代码定义）**：这就是通过 `target_metadata` 提供的

当在 `env.py` 中设置了 `target_metadata = Base.metadata` 后，**Alembic 就能获取到你在 SQLAlchemy 模型中定义的所有表、列、约束和索引**。

##### 工作原理（Alembic 是如何对比的？）

当你运行 **`alembic revision --autogenerate -m "描述"`** 时，Alembic 的内部工作流如下：

1. **读取代码模型（右侧）**：Alembic **加载 `target_metadata`**，**获取**当前 Python 代码里**所有由 `Base` 派生的模型定义**
2. **读取数据库（左侧）**：Alembic 连接到指定的数据库，扫描当前数据库中实际存在的表和列
3. **对比差异（中间）**：
   - 如果代码里有 `User` 模型，但数据库里没有 `users` 表 → **生成 `create_table('users', ...)`**
   - 如果代码里给 `User` 增加了一个 `age` 字段，但数据库里没有 → **生成 `add_column('users', ...)`**
   - 如果代码里删除了某个字段，但数据库里还存在 → **生成 `drop_column(...)`**
4. **生成脚本**：将这些**差异写入**到 `versions/` 目录下的迁移文件中。

##### 常见配置误区与注意事项

###### 1. 必须显式导入 ORM 模型类

如果 `env.py` 文件里**只导入了 `Base`，而没有导入具体的模型类**（比如 `User`、`Order` 等），Python 解释器在运行 `env.py` 时，**内存中并没有加载这些模型**，**`Base.metadata.tables` 将会是空的**。

> [!WARNING]
>
> 这会导致 Alembic **误以为你删除了所有的表**，从而**生成一堆 `drop_table()` 的脚本**。

**正确的配置方法：**

在 `env.py` 中，你需要在定义 `target_metadata` 之前，**显式导入你所有的 ORM 模型**，或者导入包含这些模型的模块。

```python
# migrations/env.py

# 1. 确保导入了 Base
from my_project.database import Base 

# 2. 必须导入所有模型，确保它们被注册到 Base.metadata 中
from my_project.models import User, Order, Product  # 方式 A
# 或者：
# from my_project import models  # 方式 B（如果 models/__init__.py 里导入了所有模型）

# 3. 此时 Base.metadata 已经完整包含了上述所有表结构
target_metadata = Base.metadata
```

###### 2. 如果不配置 `target_metadata` 会怎样？

如果你保持默认的 `target_metadata = None`：

- 你依然可以使用 `alembic upgrade` 或 `downgrade` 来执行已有的迁移脚本。

- 但是，你将**无法使用 `--autogenerate` 自动生成脚本**。

  ​	你每次修改数据库字段后，都必须**手动编写每一个 `op.create_table`、`op.add_column` 等迁移命令**，开发效率会大大降低。

##### 关于命名约束 `name_convention` 的配置

​	在 Alembic 的 **`env.py` 中配置 `naming_convention`（命名约定）**，是数据库迁移（Migration）和 SQLAlchemy ORM 协作中**极其重要且强烈推荐的最佳实践**。

​	核心作用：为了**避免使用匿名约束而导致 Alembic 无法检测到更改**从而**错误的生成了 `drop_table()` 重建表**。

###### 什么是 `name_convention`？

​	在关系型数据库中，诸如**主键（PK）、外键（FK）、唯一约束（UQ）、检查约束（CK）和索引（IX）**等数据库对象，在数据库底层都需要一个**名称**（Constraint Name）。

​	通常只需引入以下模板即可：

```python
# alembic/env.py
# 1. 提前定义好全局统一的 metadata（包含命名约束）
SQLModel.metadata.naming_convention = {
    "ix": "%(column_0_label)s_idx",                        # 索引命名格式：列名_idx
    "uq": "%(table_name)s_%(column_0_name)s_key",          # 唯一约束：表名_列名_key
    "ck": "%(table_name)s_%(constraint_name)s_check",      # 检查约束：表名_约束名_check
    "fk": "%(table_name)s_%(column_0_name)s_fkey",        # 外键：表名_当前列名_fkey
    "pk": "%(table_name)s_pkey",                           # 主键：表名_pkey
}

# ⚠️ 注意：全局替换后，所有 SQLModel 子类都会使用新的 metadata，不要给子类单独设置 metadata，否则 Alembic 无法正确识别
# 核心原理：
# 在 SQLModel 中，所有的 table=True 的模型在加载时，都会自动注册到全局的 SQLModel.metadata 中。如果你在类定义中手动给它赋了一个局部变量 metadata，可能会导致当前的类无法被正确注册到全局元数据里，或者导致 Alembic 在 env.py 中引用的 target_metadata 与之对不上。

target_metadata = (
    SQLModel.metadata
)  # 注入每张表的 metadata 元数据，用以生成每张表的结构

# ❌️ 注意：一定不要在子类中设置 metadata = my_metadata！
```

当 SQLAlchemy **在内存中构建模型 `metadata` 元数据**，或者 **Alembic 自动生成迁移脚本**时，它们会根据这些**占位符**（如 `%(table_name)s`）**自动把约束的实际名称渲染出来**。

> [!IMPORTANT]
>
> 💡核心要点：
>
> ​	在 `env.py` / SQLAlchemy 中配置 `naming_convention`，是**保证 Alembic 自动生成迁移（Autogenerate）能够100%正常工作、实现跨数据库平滑迁移**的底线配置。**强烈建议**在项目初期就将其加入。

###### 为什么要使用它？

如果不配置这套命名约定，在进行数据库迁移时会遇到以下三大痛点：

1. **自动生成无名约束导致 Alembic 无法检测更改（核心原因）**

   > [!NOTE]
   >
   > 很多数据库（特别是 SQLite 和 MySQL）在创建表时，如果你没有显式给外键或唯一约束命名，数据库会自动在底层生成一个随机或隐式的名称。
   >
   > - **痛点**：由于 SQLAlchemy 模型的元数据中没有这些随机名字，当你后续需要删除（Drop）或修改（Alter）这些约束时，Alembic 无法在生成的迁移脚本里准确定位它们，从而导致 `alembic revision --autogenerate` 失败或生成错误的 SQL。
   > - **解决**：显式配置命名约定后，SQLAlchemy 在生成 DDL 时会强制带上统一格式的名称。Alembic 在对比数据库和模型时，就能精准识别并操作这些约束。

2. **跨数据库（DBMS）兼容性**

   > [!NOTE]
   >
   > 不同的数据库对“默认命名”有不同的处理机制：
   >
   > - PostgreSQL、Oracle 等对命名有严格的默认规则。
   > - SQLite 的约束命名非常混乱，甚至支持无名约束。 如果你开发时用 SQLite，生产环境用 PostgreSQL，不配置命名约定会导致迁移脚本在生产环境执行时，因为“找不到对应的约束名称”而报错中断。**配置命名约定确保了在所有数据库中约束名称完全一致。**

3. **避免自动生成冗长、随机的乱码名称**

   > [!NOTE]
   >
   > 数据库自动生成的系统默认名称通常类似于 `SYS_C0011202`（Oracle）或 `fk_users_address_id_12a3b4`。一旦出现问题排查死锁或索引失效时，很难一眼看出这个约束是干什么用的。显式命名可以保证数据库 schema 的美观和可读性。

###### 使用示例

要让这套命名约定在 Alembic 迁移中生效，需要将它与项目中定义 ORM 模型的基类（`Base.metadata.naming_convention`）元数据配置进行绑定。

以下是标准的配置流程：

1. **在 Alembic 的 `env.py` 中引入（✅️推荐）**

   在 Alembic 的 `migrations/env.py` 文件中，找到 **`target_metadata` 变量**，**将其指向绑定了命名约定的 `Base.metadata`**：

   - SQLAlchemy 方式：

     ```python
     # migrations/env.py
     from my_project.database import Base  # 导入你项目中的 Base
     
     # 2. 🟢 必须导入你的模型类（让 Python 加载它们）
     # 比如你的模型写在 models.py 里：
     from app.models import Dish  # 或者导入整个模块：import app.models
     
     Base.metadata.naming_convention = {
         "ix": "%(column_0_label)s_idx",
         "uq": "%(table_name)s_%(column_0_name)s_key",
         "ck": "%(table_name)s_%(constraint_name)s_check",
         "fk": "%(table_name)s_%(column_0_name)s_fkey",
         "pk": "%(table_name)s_pkey",
     }
     
     # 这样 Alembic 就能读取到带有命名约定的元数据了
     target_metadata = Base.metadata 
     ```

   - SQLModel 方式：

     ```python
     # 1. 🟢 必须导入 SQLModel
     from sqlmodel import SQLModel
     
     # 2. 🟢 必须导入你的模型类（让 Python 加载它们）
     # 比如你的模型写在 models.py 里：
     from app.models import Dish  # 或者导入整个模块：import app.models
     
     # 1. 提前定义好全局统一的 metadata（包含命名约束）
     SQLModel.metadata.naming_convention = {
         "ix": "%(column_0_label)s_idx",
         "uq": "%(table_name)s_%(column_0_name)s_key",
         "ck": "%(table_name)s_%(constraint_name)s_check",
         "fk": "%(table_name)s_%(column_0_name)s_fkey",
         "pk": "%(table_name)s_pkey",
     }
     
     # ⚠️ 注意：全局替换后，所有 SQLModel 子类都会使用新的 metadata，不要给子类单独设置 metadata，否则 Alembic 无法正确识别
     # 核心原理：
     # 在 SQLModel 中，所有的 table=True 的模型在加载时，都会自动注册到全局的 SQLModel.metadata 中。如果你在类定义中手动给它赋了一个局部变量 metadata，可能会导致当前的类无法被正确注册到全局元数据里，或者导致 Alembic 在 env.py 中引用的 target_metadata 与之对不上。
     
     # 3. 🟢 将 target_metadata 设置为 SQLModel 的 metadata
     target_metadata = (
         SQLModel.metadata
     )  # 注入每张表的 metadata 元数据，用以生成每张表的结构
     ```

   通过这种配置，当**运行 `alembic revision --autogenerate -m "add user table"`** 时，Alembic **生成的迁移脚本中就会包含自动命名好的约束**，如：

   ```python
   # Alembic 自动生成的代码示例
   op.create_table(
       'users',
       sa.Column('id', sa.Integer(), nullable=False),
       sa.Column('email', sa.String(), nullable=False),
       sa.PrimaryKeyConstraint('id', name=op.f('pk_users')), # 自动命名的主键
       sa.UniqueConstraint('email', name=op.f('uq_users_email_key')) # 自动命名的唯一约束
   )
   ```


###### SQLAlchemy 元数据隔离问题

> [!IMPORTANT]
>
> 核心注意点：**一定不要在 `Base`、`SQLModel` 子类中添加 `metadata = Metadata()` 属性！**
>
> ​	在 SQLAlchemy 和 Alembic 的配合使用中，如果在子类（即具体的 ORM 模型类，如 `User`）**中写了 `metadata = MetaData()`，会导致 Alembic 在自动生成迁移脚本时出现**“生成 `drop_table`（删除表）”**或者**“什么都不生成（检测不到新表）”的现象。
>
> 这是一个非常典型且容易踩坑的 **SQLAlchemy 元数据（Metadata）隔离问题**。
>
> > 💡核心结论：在 SQLAlchemy 的 ORM 模型类**（子类）**中，**绝对不要手动声明 `metadata` 属性**。

核心原因：**主动切断了子类与 `Base` 、`SQLModel` 父类的元数据连接（元数据隔离）**。

底层逻辑：

在 SQLAlchemy 中，所有的 ORM 模型都需要注册到一个**统一的元数据管理器**中，这个管理器就是 `Base.metadata`。

- **正常的注册机制（默认情况）**：

  > ```python
  > class User(Base):
  >     __tablename__ = "users"
  >     id = Column(Integer, primary_key=True)
  > ```
  >
  > 由于 `User` 继承自 `Base`，SQLAlchemy 在类初始化时，会自动将 `User` 的表结构信息（表名、列、约束等）注册到 **`Base.metadata`** 中。 因为你在 `env.py` 中配置的是 `target_metadata = Base.metadata`，Alembic 就能通过 `Base` 找到 `User` 表。

- **异常的注册机制（当在子类中手动定义 `metadata` 时）**：

  > ```python
  > class User(Base):
  >     __tablename__ = "users"
  >     metadata = MetaData()  # ❌ 致命错误：这会覆盖父类的 metadata
  >     
  >     id = Column(Integer, primary_key=True)
  > ```
  >
  > 当显式地在 `User` 类中写了 `metadata = MetaData()` 后：
  >
  > 1. **局部覆盖**：SQLAlchemy 在解析 `User` 类时，发现你提供了一个专属的 `metadata` 对象。
  > 2. **孤立注册**：它会将 `User` 表的结构注册到**这个全新、局部的 `MetaData()`** 实例中，而**不再**注册到 `Base.metadata` 中。
  > 3. **元数据分裂**：此时，`Base.metadata` 里面变成了**空无一物**（或者只有其他正常的模型），而 `User` 的定义被孤立在它自己私有的 `metadata` 变量里。

会出现的现象：

> 基于上述“元数据隔离”的后果，Alembic **在对比数据库时**就会出现以下两种情况：
>
> - **现象 A：生成了一堆 `drop_table` 脚本**：
>
>   - **场景**：你的数据库里**已经存在** `users` 表，你想**对它进行修改，或者你只是运行了一次 `--autogenerate`**
>   - **原因**：
>     1. Alembic **连接数据库，发现数据库里明明有 `users` 表**。
>     2. Alembic **查看 `target_metadata`（即 `Base.metadata`）**，但**因为 `User` 模型的元数据被隔离了，`Base.metadata` 里找不到任何关于 `users` 表的定义**。
>     3. Alembic 的逻辑是：**“代码里没有这个表，但数据库里有，说明用户在代码里删除了这个模型”**。
>     4. 结果：Alembic 自动生成了 **`op.drop_table('users')`** 试图去数据库里删掉这个表。
>
>   ```python
>   # alembic/versions/ajidoqj2109jiajd0_add_column.py
>   
>   ...
>   def upgrade() -> None:
>       """Downgrade schema."""
>       # ### commands auto generated by Alembic - please adjust! ###
>       op.drop_table('dish', schema='what2eat')
>       # ### end Alembic commands ###
>   ...
>   ```
>
> - **现象 B：什么都不生成（检测不到你新建的表）**：
>
>   - **场景**：你刚刚**新建了一个 `User` 模型**，数据库里**还没有对应的 `users` 表**，你希望 Alembic 帮你**生成建表脚本**
>   - **原因**：
>     1. Alembic 连接数据库，发现数据库里是**空的**
>     2. Alembic **查看 `Base.metadata`**，由于**隔离**问题，它也是**空的**
>     3. Alembic 的逻辑是：**“代码里没有定义新表，数据库里也没有表，两者完全一致，不需要做任何事情”**
>     4. 结果：Alembic 认为没有任何变化，返回 **“No changes detected”**，**什么都不生成**
>
>   ```python
>   # alembic/versions/ajidoqj2109jiajd0_add_column.py
>         
>   ...
>   def upgrade() -> None:
>       """Downgrade schema."""
>       # ### commands auto generated by Alembic - please adjust! ###
>       pass
>       # ### end Alembic commands ###
>   ...
>   ```

💡核心结论：在 SQLAlchemy 的 ORM 模型类**（子类）**中，**绝对不要手动声明 `metadata` 属性**。

### `script.py.mako` 迁移脚本模板文件

核心定义：这是一个 **mako 模板文件**，用于**制定如何生成新的 `version/` 迁移脚本文件**。

```python
"""${message}

Revision ID: ${up_revision}
Revises: ${down_revision | comma,n}
Create Date: ${create_date}

"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa
${imports if imports else ""}

# revision identifiers, used by Alembic.
revision: str = ${repr(up_revision)}
down_revision: Union[str, Sequence[str], None] = ${repr(down_revision)}
branch_labels: Union[str, Sequence[str], None] = ${repr(branch_labels)}
depends_on: Union[str, Sequence[str], None] = ${repr(depends_on)}


def upgrade() -> None:
    """Upgrade schema."""
    ${upgrades if upgrades else "pass"}


def downgrade() -> None:
    """Downgrade schema."""
    ${downgrades if downgrades else "pass"}

```

以上这些 **`${}` 模板占位符**都是**后续执行 `alembic revision` 生成新的 `.py` 迁移脚本文件时，动态填充的脚本内容**。

> ​	这是**可编写脚本的**，以便可以控制每个迁移文件的结构，包括要包含在其中的标准导入，以及对 `upgrade()` 和 `downgrade()` 函数的结构所做的更改。
>
> 例如，`multidb` 环境允许使用命名方案 `upgrade_engine1()`、`upgrade_engine2()` 生成多个函数。

## 关于 FastAPI 项目的应用

> [!NOTE]
>
> 对于 FastAPI 框架，虽然它是**异步优先**的，但是 **Alembic 数据库迁移过程中，同步迁移**是**最稳妥**的方式，所以基本上都会采用**分离环境**的模式：
>
> - **数据库迁移：同步引擎（`psycopg2`）**
>
>   ```python
>   # alembic.ini
>   sqlalchemy.url = postgresql+psycopg2://user:pass@localhost/db  # 改成同步 URL
>   # 不要用 postgresql+asyncpg://
>   ```
>
> - **项目代码应用：异步引擎（`asyncpg`）**
>
>   ```python
>   engine = create_async_engine(
>       url="postgresql+asyncpg://postgres:123456@localhost:5432/sqlmodel_test",
>       echo=True,
>       future=True
>   )
>   ```
>
> - **`.env` 系统环境变量配置文件**
>
>   ```ini
>   DATABASE_URL_SYNC=postgresql+psycopg2://postgres:123456@localhost:5432/alembic_test 
>   # 同步引擎，用于 Alembic 数据库迁移
>   DATABASE_URL_ASYNC=postgresql+asyncpg://postgres:123456@localhost:5432/alembic_test 
>   # 异步引擎，用于 FastAPI 数据库连接
>   DB_HOST="127.0.0.1"
>   ```

推荐的项目结构：

```python
my_fastapi_project/
├── app/
│   ├── __init__.py
│   ├── database.py          # 异步引擎（给应用用）
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py
│   └── main.py              # FastAPI 应用
├── alembic/
│   ├── env.py               # 同步引擎配置
│   └── versions/
├── alembic.ini              # 同步 URL (psycopg2)
├── .env
│   # DATABASE_URL_SYNC=postgresql+psycopg2://user:pass@localhost/db
│   # DATABASE_URL_ASYNC=postgresql+asyncpg://user:pass@localhost/db
└── pyproject.toml
```

# 版本控制工作流

> [!IMPORTANT]
>
> **整个 Alembic 数据库迁移工具的使用过程**可以**类比成 Git 版本控制系统**，涵盖：
>
> | **操作 / 概念**  | **Git (代码版本控制)**                                      | **Alembic (数据库版本控制)**                                 |
> | ---------------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
> | **初始化**       | `git init` <br />(创建 .git 文件夹)                         | **`alembic init alembic`** <br />(**创建 `alembic/` 目录和配置文件**) |
> | **生成版本记录** | `git commit -m "feat: add user"` <br />(记录代码快照)       | **`alembic revision -m "create user table"` <br />**(**在 `versions/` 目录下生成一个 `xxx.py` 迁移脚本文件**) |
> | **自动对比生成** | `git add .` + `git commit` <br />(通过 diff 发现修改)       | **`alembic revision --autogenerate -m "..."` <br />**(**对比 Model 模型类和数据库实体的差异，自动生成 .py 迁移脚本)** |
> | **推进/上线**    | `git merge` / `git push` <br /><br />(把代码应用到目标分支) | **`alembic upgrade head` <br />**(**执行最新迁移脚本中的 `upgrade()` 函数真正同步到数据库**里) |
> | **回滚/撤销**    | `git reset --hard HEAD~1` <br />(代码回退到上一个版本)      | **`alembic downgrade -1` <br />**(**执行迁移脚本中的 `downgrade()` 函数**，**撤销上一步的数据库修改**) |
> | **查看历史**     | `git log` (查看提交历史)                                    | **`alembic history`** (**查看所有的迁移脚本先后顺序**)       |
> | **当前状态**     | `git status` <br />(看当前处于哪个 commit)                  | **`alembic current`** (**看数据库当前指向哪个版本 ID**)      |

## `revision -m` 创建本地迁移记录（快照）

核心作用：根据**当前引用的 SQLAlchemy 表模型的改动，按照 `alembic.ini` 中的 `file_templtes` 配置项，在本地的 `version/` 目录下生成一个 `xxx.py` 迁移脚本文件，表示数据库表的当前最新版本记录**。

> 注：**`version/`** 目录中**由上而下的顺序**代表**从旧到新的版本顺序**。

### 创建方式

它有 2 种方式：

#### 手动创建空模板

```sh
$alembic revision -m "描述信息"
```

核心描述：**手动创建一个空的 `xx_"描述信息".py` 迁移脚本模板**，**没有任何的 SQL/SQLAlchemy 变更语句，需要自己手动编写**。

> 注：只是写 `alembic revision -m "xxx"`（不带 `--autogenerate`），生成的永远是**空脚本**。

##### 空模板示例

```python
"""create account table

Revision ID: 1975ea83b712
Revises:
Create Date: 2011-11-08 11:40:27.089406

"""

# revision identifiers, used by Alembic.
revision = '1975ea83b712' # 当前 head 版本的 UUID（唯一标识）
down_revision = None	# 上一个版本的 UUID （前驱节点），如果为 None，表示是第一个版本
branch_labels = None	# 表示目前还不属于任何分支

from alembic import op
import sqlalchemy as sa

def upgrade(): # ⬅️ 升级函数，需要手动编写，后续调用 alembic upgrade 时会触发该函数执行
    pass

def downgrade(): # ⬅️ 降级函数，需要手动编写，后续调用 alembic downgrade 时会触发该函数执行
    pass
```

#### `--autogenerate` **自动检测变更**

- **绝大多数情况下**，基本都是使用 Alembic **自检**的功能，**自动生成 `xx_"描述信息".py` 迁移脚本文件**。

```sh
$alembic revision --autogenerate -m "描述信息"
```

> Alembic 能够对比**代码中的 SQLAlchemy 模型**与**数据库中的实际表结构**，**自动生成差异脚本**。 要实现这点，必须先修改 `alembic/env.py`，将 `Base.metadata` 传给 Alembic：
>
> ```python
> # =========== 1. 添加 ORM 模型元数据，通过反射机制与数据库实体表进行对比，生成对应的差异迁移脚本 ===========#
> # 在这里添加应用中 ORM 模型的 Metadata 元数据对象，为 'autogenerate' 自动生成迁移脚本文件提供支持
> # from <应用目录> import <ORM 模型>
> from sqlmodel import SQLModel
> from src.db.models import (
> #    Base,
>  User,
> )  # 显式导入所有 ORM 模型，以便 Alembic 自动生成迁移脚本，否则无法检测到模型变化。
> 
> # target_metadata = Base.metadata # 1. SQLAlchemy 方式
> 
> target_metadata = SQLModel.metadata # 2. SQLModel 方式
> 
> # 或者更通用的方式
> target_metadata = [User.metadata,...] 
> # 3. SQLModel 和 SQLAlchemy 都可用，但比较麻烦，每一个 ORM 模型类都需要引入添加，但也更灵活
> ```
>
> 配置好后，运行自动检测命令（`--autogenerate`）：
>
> ```sh
> alembic revision --autogenerate -m "init users table"
> ```
>
> 此时，`alembic/versions/` 目录中会生成一个类似 `1a2b3c4d5e6f_init_users_table.py` 的文件，可以在里面**检查自动生成的 `upgrade()` 和 `downgrade()` 代码是否符合预期**。

#### 核心工作原理

1. **声明式修改：** 只需要在 Python 代码里修改 SQLAlchemy 模型（例如给 `User` 模型增加一个 `email` 属性）

2. **自动检测（`--autogenerate`）：** 

   ​	**运行 `alembic revision --autogenerate` 命令后**，Alembic 会**顺着 `env.py` 的配置，连接到真实数据库**，并**读取 “代码中的模型” 与 “数据库中的实际表结构”**，**自动**把**两者的差异“翻译”成 Python 迁移脚本**（里面包含具体的 DDL 语句）

   > 当执行 `alembic revision --autogenerate` 时，Alembic 会做两件事：
   >
   > 1. **从数据库反射（反射）现有的表结构**
   > 2. **对比你的 SQLModel 模型定义**
   > 3. **生成差异迁移脚本**

3. **一键应用：** 无论是本地开发环境还是生产环境，只需要**执行 `alembic upgrade head`，数据库就会自动演进到最新状态**

#### 核心过程

每次**执行 `alembic revision`** 时都**会在 `versoin/` 目录下生成一个 `xx.py` 迁移脚本文件**，动态生成以下内容：

- **`revision` 变量**：指向 **当前版本 UUID（`head`）**
- **`down_revision` 变量**：指向 **上一个版本 UUID 、第一个版本为 `None`（`base`）**
- **`upgrade()` 升级函数**：包含了 SQLAlchemy 生成的语句**（创建表、添加字段），**用于 **`alembic upgrade` 执行它**
- **`downgrade()` 降级函数**：包含了 SQLAlchemy 生成的语句**（删除表、删除字段），**用于 **`alembic downgrade` 执行它**

> 关键点：**更新并移动 `head` 头指针 > 当前执行 `alembic revision` 命令生成的 `xx.py` 脚本文件中的 `revision` 变量值**
>
> ```python
> # 示例：1a2b3c4d5e6f_add_user_table.py
> revision = '1a2b3c4d5e6f'	# 当前 head 版本的 UUID（唯一标识）
> down_revision = '0987654321fe' # 上一个版本的 UUID （前驱节点），如果为 None，表示是第一个版本
> 
> # alembic upgrade head 的 head 指针就是指向的当前最新版本的 revision 变量。（就像 git 的 head 当前头指针一样）
> ```

### `versions/` 迁移脚本目录

核心定义：用于存放**各个版本**的**迁移脚本**。初始情况下为空目录，通过 **`alembic revision` 命令可以生成新的迁移脚本**。

> 这个目录存放着一条**由一个个 Python 脚本串联起来的“版本链”**，它记录了数据库结构从诞生到当前状态的每一次演变。

#### 内部结构

```css
alembic/
└── versions/
    ├── 19bde0c724c2_init_db.py       <-- 第一次建表
    ├── 7a6d4cd88b14_add_email.py      <-- 后来加了 email 字段
    └── 19bde0c724c2_modify_phone.py   <-- 今天刚刚修改了手机号字段
```

- **如果觉得 `{唯一版本号 UUID}_{提交信息}` 格式不太方便阅读，可配置 `alembic.ini` 文件中的 `file_template` 参数来定制**

  > **Version Revision（版本号）：** 每个迁移脚本都有一个**唯一的 UUID**（如 `ae123b456cd7`），用来**标识当前q数据库的状态**。

#### 核心作用

##### 1. 记录数据库的“修改历史”（版本控制）

就像 Git 记录代码的提交历史（Commit）一样，**`versions/` 目录记录了数据库 Schema** 的**提交历史**。

- **每一个新生成的 `.py` 迁移脚本文件**都代表了**一次数据库的结构变更**（比如增加一张表、修改一个字段）
- 这样团队里的**其他开发者只要拉取代码，运行 `alembic upgrade head`**，就**能把本地数据库同步到和你完全一致的状态**

****

##### 2. 构建有单向链表（升降级）

在 **`version/` 目录**下的**任意一个 `.py` 迁移脚本文件**，内部都会有 **2 个关键变量**：

```python
# 示例：1a2b3c4d5e6f_add_user_table.py
revision = '1a2b3c4d5e6f'	# 当前 head 版本的 UUID（唯一标识）
down_revision = '0987654321fe' # 上一个版本的 UUID （前驱节点），如果为 None，表示是第一个版本

# alembic upgrade head 的 head 指针就是指向的当前最新版本的 revision 变量。（就像 git 的 head 当前头指针一样）
```

> **Migration Timeline（迁移时间线）：** 所有的迁移脚本通过**单向链表结构串联**。
>
> 每个脚本内部都**指向它的父版本（`down_revision`）**，形成一条清晰的历史变更线。

Alembic 就是**靠这 2 个变量**，将**所有 `.py` 迁移脚本文件串联在一起**，串成了一条**单向链表**：

- **顺着链表往前走**：执行 **`alembic upgrade [<version> | <num> | head ]` 升级到最新、指定版本**

  ​	Alembic 会**按照 `down_revision -> revision`** 的**正向顺序**，**依次执行脚本中的 `upgrade()` 函数**，把**本地数据库升级到最新版本**。

- **逆着链表往后退**：执行 **`alembic downgrade [<version> | <num> | base]` 回滚到指定版本**

  ​	Alembic 会**按照 `down_revisoin <- revisoin`** 的**反向顺序**，**反向执行脚本中的 `downgrade()` 函数**，把**数据库精准回滚到历史中的某一特定状态**。

直到当**下一次 `alembic upgrade` 提交**时，会**实时更新同步当前版本的「唯一 `ID`」**到**数据库中的 `alembic_version` 版本记录表中**持久化生效。

****

##### 3. 提供安全的数据恢复和迁移路径

**每个 `.py` 迁移脚本文件**里都强制包含**两个核心函数**，它们分别代表 **“正向升级”** 与 **“反向回滚”** 操作：

- **`upgrade()`**：定义了如何**前进**（升级，如建表/加字段）。例如：`op.create_table(...)`
- **`downgrade()`**：定义了如果出错了如何**撤销**（降级，如删表/删字段）。例如：`op.drop_table(...)` 

这种**对称的设计**保证了无论数据库在线上运行到哪一步，**只要发生意外，你都可以安全地撤回上一步**，而不至于手忙脚乱地去手动删表。

#### 手动编写脚本文件

在使用 Alembic 进行数据库迁移时，**绝大多数情况下只需要依赖自动迁移脚本（`alembic revision --autogenerate`）**。

Alembic 的**自动检测**功能非常强大，能够**精准识别绝大部分常见的模型变更**。不过，**“不需要手动修改”并不等于“不需要手动检查”**。在实际开发中，依然有大约 10% ~ 20% 的场景需要**人工介入调整**。

##### 能自检的情况

对于日常开发中绝大多数的操作，Alembic 的 **`--autogenerate` 自动生成迁移脚本** 表现得无可挑剔，以下情况**无脑忽略**即可：

- **新增或删除**表（Table）
- **新增或删除**字段（Column）
- 字段的**类型变更**（例如 `String(50)` 变更为 `String(100)`）
- **新增或删除**外键约束（Foreign Key）或唯一约束（Unique Constraint）
- 字段的 `nullable` 属性变更（从允许为空改为不允许为空，反之亦然）
- ...

##### 需手动介入检查修改的情况

Alembic 的**自动检测**是基于 **SQLAlchemy 模型状态** 与 **数据库当前 Schema 状态** 的“字面对比”。

但 Alembic **并不是完全智能的**，有些情况会比较**死板**。

在以下部分**业务场景**下，直接运行自动脚本会引发灾难，所以需手动介入检查并修改对应的迁移记录：

###### 1. 重命名表、字段（`rename`）

- **Alembic 的视角**：你**删除**了一个叫 `old_name` 的字段，同时**增加**了一个叫 `new_name` 的字段

- **自动生成的代码**：**`op.drop_column('old_name')` 和 `op.add_column('new_name')`**

- **后果**：直接运行会导致旧字段的数据**全部丢失**！

- **正确做法**：

  需要**手动**把这两行代码**改成 `op.alter_column('table_name', 'old_name', new_column_name='new_name')` 以保留数据**。

###### 2. 新增非空、且无默认值的字段

- **问题**：

  ​	如果线上生产环境的表里已经有 100 万条数据，你**新增了一个非空字段，且没有给默认值**，数据库**在执行迁移时会直接报错拒绝**（因为**不知道老数据该填什么**）。

- **正确做法**：

  ​	**先在迁移脚本中允许为空**（或者**给一个显式的 `server_default` 默认值**），**刷新老数据后，再手动添加修改为 `nullable=False`** 的语句。

###### 3. 修改枚举类型、定义匿名约束

> 在 PostgreSQL 等数据库中，修改 Enum 的取值（比如往枚举里加一个新状态），Alembic 的自动生成往往不够完美，经常需要**手动编写 `op.execute("ALTER TYPE ... ADD VALUE ...")` 手动发送 SQL 语句**。

> [!IMPORTANT]
>
> **关于匿名约束**：
>
> ​	如果**定义的 ORM 模型类使用的是 `Field(unique=True)` 这样的匿名约束**，迁移脚本实际上**会生成 `drop_table()` 删除表的重构操作！**
>
> ```python
> class User(SQLModel, table=True):
>     id: int = Field(default=None, primary_key=True)
>     username: str
>     password: str
>     email: str = Field(unique=True) # ❌️ 这对于 Alembic 是极其危险的，它无法识别匿名约束
> 	
>     # ✅️ 要换成命名约束
>     # __table_args__ = (UniqueConstraint("email", name="uq_user_email"),)
> ```
>
> 生成的迁移脚本：
>
> ```python
> def upgrade() -> None:
>     """Upgrade schema."""
>     # ### commands auto generated by Alembic - please adjust! ###
>     op.drop_table("user") # ❌️ 变成了删除表操作！
>     # ### end Alembic commands ###
> ```
>
> 这是源于 **Alembic 的“降级代偿”机制**共同导致的：
>
> > 在数据库底层，任何约束都必须有一个名字。如果没给，数据库（比如 PostgreSQL 或 SQLite）在建表时会自动随机分配一个隐式名称（例如 `postgre_autoindex_user_1` 或 `uq_a7b8cd...`）。
> >
> > 当你下次把 `unique=True` 删掉，然后运行 `autogenerate` 时：
> >
> > 1. Alembic 去扫描数据库，看到了一个叫 `sqlite_autoindex_user_1` 的约束
> > 2. Alembic 去对比你的代码，发现代码里什么约束都没有
> > 3. Alembic 懵了：*“我不知道这个莫名其妙的约束是谁建的，也不知道该怎么删掉它（因为我没有它的显式名字引用）。”*
> > 4. **最坏的结果：** 在某些复杂依赖或使用 SQLite 的场景下，Alembic 发现两边结构对不上，且无法单独 ALTER 匿名约束，为了“强行对齐”，它在生成的代码中直接选择了“最笨但最干净”的方法：**把整张表 `drop_table()` 掉，然后按照你没有 `unique=True` 的新定义重新 `create_table()`。**
> >
> > 这在线上生产环境是极其致命的，因为它会导致**整张表的数据被瞬间物理清空**！
>
> 所以，**永远使用命名约束（`UniqueConstraint`、`PrimaryKeyConstraint`....）！**

###### 4. 数据迁移

> 如果**不单单是改表结构**，还想**在迁移过程中顺便把某列的数据做个清洗、转换或合并**，这是 **`--autogenerate` 自动生成脚本所完全无法感知**的，必须**手动在脚本里写 SQL 或 SQLAlchemy 查询来处理数据**。

##### 最佳实践建议

为了确保数据库安全，日常开发中建议遵循以下标准工作流：

1. **盲改模型**：在 SQLAlchemy 中修改你的 Model
2. **自动生成**：**运行 `alembic revision --autogenerate -m "your_message"`**
3. **👁️ 人工 Code Review（最重要的一步）**：
   - 打开刚刚生成的 `.py` 迁移文件
   - 快速扫一眼 `upgrade()` 和 `downgrade()` 里的代码
   - **确认有没有误判的 `drop_column`**，确认有没有可能导致生产环境锁表或报错的隐患
4. **本地测试**：在**本地开发环境执行 `alembic upgrade head`，确保没问题再推向 `git` 代码仓库**

#### 核心总结

> [!IMPORTANT]
>
> `versions/` 目录是**绝对不能手动删除或搞乱**的。
>
> 它是你数据库的“活化石”。只要这个目录在，任何一个新入职的员工，都能用一条命令，在自己电脑上完整复刻出和生产环境一模一样的数据库结构。
>
> 自动迁移脚本完成了 **90% 的体力活**，但剩下 **10% 的脑力活（检查重命名、数据兼容性、非空约束）** 必须亲自把关。
>
> - **永远不要在不看一眼 `.py` 迁移脚本内容的情况下**，**直接在生产环境运行自动生成的迁移**！

### 版本控制顺序标准

#### 正常的版本控制流程

核心定义：

​	**`version/xx.py` 版本迁移脚本文件**是**按照 `alembic revision` 提交的版本记录顺序一个接着一个生成的**；

​	即**执行一次 `reivision` 生成迁移记录之后，必须更新同步到数据库以保证版本对齐之后，才能接着执行下一个 `alembic revision` 生成下一版本的迁移脚本**，依次循环。

> 简而言之，**一次迁移脚本记录的生成必须对应一次数据库版本同步！**

```css
 ┌────────────────────────────────────────────────────────────────────────┐
 │                                                                        │
 ▼                                                                        │
[步骤 1: 修改模型] ──> [步骤 2: 生成迁移脚本] ──> [步骤 3: 同步至数据库] ──> [循环：下一次修改]
  (修改 SQLAlchemy       (alembic revision        (alembic upgrade head      (版本已对齐，
     Models)              --autogenerate)            或 stamp head)          允许后续生成)
```

##### 核心要点

> [!NOTE]
>
> ​	Alembic 的 `--autogenerate` 必须在一个**完全清空（已对齐）的基准面**上，才能准确计算出本地 Models 到底又多出了哪些改动。**如果上一次的改动还没结算（同步），它就无法判断接下来的差量**，从而**抛出 `Target database is not up to date` 异常**。

#### `Target database is not up to date` 异常流程

​	Aembic 在执行 **`alembic revision --autogenerate` 准备生成迁移脚本** 时，会**将本地的 SQLAlchemy 模型（Models）和数据库当前的实际表结构**进行**对比**。

​	为了**保证对比的双方基准是正确**的，它**要求数据库当前的“版本号”（记录在数据库的 `alembic_version` 表中）必须与本地代码中最新的 `xx.py` 迁移脚本 “版本号（`revision` 变量）” 一致**。

​	如果**两者版本不一致，它就会拒绝生成新的迁移文件**，并**抛出以下错误**：

```sh
(.venv) ➜  server alembic revision --autogenerate
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
ERROR [alembic.util.messaging] Target database is not up to date.
  FAILED: Target database is not up to date.
```

​	如果**在还没有创建数据库表之前**，或者**上一个 `alembic revision` 生成的版本还没同步到数据库**，那么就会抛出 `FAILED: Target database is not up to date` 错误。

##### 流程图解

```css
[ 本地代码 (Models) ]       [ 迁移脚本目录 (versions/) ]       [ 数据库 (alembic_version) ]
        │                             │                               │
  1. 修改了模型 ──────────────> 2. 执行 revision ─────────────────────────> (生成了脚本 A)
        │                             │                               │
        │                             │  ⚠️ 注意：此时未执行 upgrade/stamp
        │                             │  导致数据库版本与脚本 A 未对齐！
        │                             │                               │
  3. 再次修改模型 ────────────> 4. 再次执行 revision --autogenerate       │
        │                             │                               │
        │                             ├─── 5. Alembic 检查版本 ────────> 读取当前版本
        │                             │                               │ (发现为空或旧版本)
        │                             │                               │
        │                             X [版本不一致！拒绝生成新脚本] <────┘
        │                             │
        └─────────────────────────────▼
                     💥 ERROR: Target database is not up to date.
```

针对这两种场景，有 2 种处理方式：

1. 如果**还没有手动创建数据表**可以使用 **`alembic upgrade head` 命令**，将**最新迁移版本记录更新同步到数据库中**
2. 如果**已经通过命令行或其他方式创建\修改了数据表**，可以使用 **`alembic stamp head` 命令**来**强制将数据库版本标记为 "head"（最新状态）**

经过以上 2 个方式**将数据库与本地对齐版本之后，便可以继续执行下一个 `alembic --autogenerate` 指令**了。

> **`head`**：**最新版本记录的头指针**。
>
> ​	指向**最后一次 `alembic revision` 指令生成的最新唯一版本号 ID（迁移脚本中的 `revision` 变量）**

## 版本控制

Alembic 最重要的功能是**自动完成数据库**的**迁移「变更」**，所做的配置以及生成的脚本文件都是为数据的迁移做准备的，数据库的迁移主要用到 **`upgrade`** 和 **`downgrade` 子命令**。

- **`upgrade`：升级到指定版本**
- **`downgrade`：降级到指定版本**

### 分布式版本管理（数据库环境隔离）

#### 核心概念

**数据库的分布式管理（环境隔离）**：

​	指的是在实际开发中，**数据库分布**是分为**远程生产数据库**和**开发人员自己本地的数据库（通过 Docker 容器启动）**，为的是**防止开发人员在协同工作中产生的冲突在线上导致错误**，通常会做**环境隔离**；

​	即**生产环境的数据库在云端**，**开发人员自己的数据库在本地**；

​	当**开发人员通过 Git 将工程代码拉取到本地**时，应用**所有的 Alembic 更改**都是**本地数据库执行**，直到**最后测验完毕**，再**提交代码到Git仓库中**，由**运维人员通过 CICD 流程部署到生产环境的数据库**中。

##### 为什么需要分布式管理（环境隔离）？

在最原始的开发模式中，如果所有人、所有线上用户都盯着同一个远程数据库（即“集中式管理”），会带来灾难性的后果：

- **开发打架**：小张删除了一个字段，你的本地代码直接崩溃
- **数据污染**：测试人员在测接口，倒腾了一堆垃圾数据，结果前端切图时看到一堆“测试123”、“ASDF”，根本没法给客户演示
- **致命风险**：开发人员本地写错了一个 `delete` 语句，如果不小心连的是生产环境，全公司直接准备“提鞋跑路”

分布式管理的本质，就是**把数据库的控制权“下放”到各个独立的节点上，让大家在空间上互不干扰，在时间上最终同步。**

#### 经典分布式数据库拓扑架构

在标准的商业项目中，数据库环境通常被切分为 3 到 4 个完全隔离的“平行世界”：

**🏢 各个环境的职责分工：**

1. **本地环境 (Local / Dev Environment)**
   - **实体**：每个开发人员自己电脑里的 Docker 容器（如 `postgres:17-alpine`）
   - **特点**：完全私有。你爱怎么折腾就怎么折腾，哪怕把库炸了，重启一下 Docker 容器又是好汉一条
2. **测试/联调环境 (Staging / QA Environment)**
   - **实体**：公司内部服务器或云端（如阿里云 RDS）的一台独立数据库实例
   - **特点**：全队共享。前端组件和后端接口在这里做“第一次亲密接触”，测试人员在这里按照测试用例进行地毯式排查
3. **生产环境 (Production Environment)**
   - **实体**：云端最高安全级别、带多重备份和容灾的远程核心数据库
   - **特点**：神圣不可侵犯。只有真实的线上用户在使用，开发人员平时**绝对没有直接连接和修改的权限**

#### 分布式工作流

假设以开发一个“用户系统”为例，看看**代码**、**表结构（Alembic）**和**数据**之间完整的流转闭环：

```css
【你在本地】 ➡️ 编写代码 + 生成迁移脚本 ➡️ 执行本地 upgrade ➡️ 本地测试通过
                                                                ↓
【代码提交】 ➡️ 推送到 Git 仓库 (GitHub/GitLab) --------------------
                                                                ↓
【CI/CD流水线】➡️ 自动捕获代码变化 ➡️ 部署到测试/生产环境
                                ➡️ 自动在远端执行 alembic upgrade head
```

##### 第一步：本地闭环（安全试验）

你在本地写好了用户登录代码，用 Alembic 生成了 `v1` 脚本，然后执行 `alembic upgrade head`。

- **结果**：你本地 Docker 里的数据库多了张 `users` 表。你在本地自己注册、登录，测试完全正常

##### 第二步：版本分发（去中心化同步）

你把代码（包含你的 Python 业务逻辑和 `versions/v1.py` 迁移文件）通过 `git push` 推送到公司的 Git 仓库。

- **注意**：此时你**不需要**、也**无法**把本地 Docker 里的数据传给别人。你传递的仅仅是“建表说明书（迁移脚本）”

##### 第三步：远端对齐（CI/CD 自动化）

当你的代码被合并到主分支后，公司的 **CI/CD（持续集成与持续部署）** 系统会被触发：

1. 它先把最新的代码下载到云端服务器
2. 自动化脚本在服务器上替你敲下：`alembic upgrade head`
3. **魔术发生了**：云端的远程测试数据库（或生产数据库）读取了你的 `v1.py` 说明书，自动创建了 `users` 表

#### 💡 核心总结

**数据库环境隔离的分布式管理，核心在于“隔离的是物理实体（数据），连接的是逻辑版本（代码）”。**

- **数据（Data）是分布式的**：你电脑里是你的测试数据，测试库里是联调数据，生产库里是真实用户数据，它们死生不相往来。
- **结构（Schema）是最终一致的**：通过 Git 传输 Alembic 迁移脚本，确保不管是哪里的数据库，只要敲下 `upgrade head`，它们的表结构长得就完全一模一样。

### 核心组件

​	在 Alembic 中，有 2 个**核心组件（`alembic_version` 版本记录表、`head` 头指针）始终贯穿着整个版本升级前进、降级回滚的流程**，至关重要。

#### `head` 头指针 & `base` 底指针

Alembic 的迁移脚本是通过一个**单向链表**结构**组织**起来的。

> **Migration Timeline（迁移时间线）**：
>
> ​	**每个迁移脚本文件**都有**自己的 `revision` 变量（UUID）**表示**当前版本**，并通过 **`down_revision` 变量（UUID）指向它的前驱节点（上一个版本）**，以此形成一条清晰的历史变更线。

```python
# 示例：1a2b3c4d5e6f_add_user_table.py
revision = '1a2b3c4d5e6f'	# 当前 head 版本的 UUID（唯一标识）
down_revision = '0987654321fe' # 上一个版本的 UUID （前驱节点），如果为 None，表示是第一个版本（<base>）

# alembic upgrade head 的 head 指针就是指向的当前最新版本的 revision 变量。（就像 git 的 head 当前头指针一样）
```

- **`base` 底指针**：指向 **迁移历史记录**中的**最开始、没有任何依赖**的**起始版本**，此时 **`head` 值为 `<base>`**
- **`head` 头指针**：指向 **迁移历史记录**中的**最新版本**（即**最顶部、最新的迁移文件**）

> [!IMPORTANT]
>
> Alembic 就是**靠这 2 个变量**，将**所有 `.py` 迁移脚本文件串联在一起**，串成了一条**单向链表**：
>
> - **顺着链表往前走**：执行 **`alembic upgrade [<version> | <num> | head ]` 升级到最新、指定版本**
>
>   ​	Alembic 会**按照 `down_revision -> revision`** 的**正向顺序**，**依次执行脚本中的 `upgrade()` 函数**，把**本地数据库升级到最新版本**。
>
> - **逆着链表往后退**：执行 **`alembic downgrade [<version> | <num> | base]` 回滚到指定版本**
>
>   ​	Alembic 会**按照 `down_revisoin <- revisoin`** 的**反向顺序**，**反向执行脚本中的 `downgrade()` 函数**，把**数据库精准回滚到历史中的某一特定状态**。
>
> 直到当**下一次 `alembic upgrade` 提交**时，会**实时更新同步当前版本的「唯一 `ID`」**到**数据库中的 `alembic_version` 版本记录表中**持久化生效。

![](media/head-base 指针走向流程.png)

##### 分支管理与 “多头检测”

​	在团队协作开发中，如果**两个人同时基于同一个旧版本创建了一个新的迁移脚本**，就成产生**分叉（Branching）**。此时迁移历史会**出现两个 `head` 头指针**。

​	当出现这种情况时，**如果强行 `alembic upgrade head` 会报错**，因为 **Alembic 不知道该往哪条分支升级前进**。

###### 解决方案

- **查看当前的 `heads` 头指针分支**：

  ```sh
  $alembic heads
  
  # 64c79aeff223 (head)
  ```

- **解决多头冲突：**

  使用 **`alembic merge` 命令**将两个 `heads` 头指针 **合并**成一个**新的 `head` 头指针**，以此修复版本历史

  ```sh
  $alembic merge <revision_a> <revision_b> -m "描述信息"
  
  # <revision_a>、<revision_b> 代表 head 头指针的 UUID 值
  ```

<img src="media/Alembic 分支管理与多头冲突.png" style="zoom:60%;" />

##### 对比 `alembic_version` 表与 `head`

| **概念**                 | **存在位置**               | **作用**                                     |
| ------------------------ | -------------------------- | -------------------------------------------- |
| **`alembic_version` 表** | **数据库**中               | 记录当前数据库物理 schema 实际处于哪一个版本 |
| **`head` 指针**          | **本地代码**（迁移文件）中 | 代表当前代码库里最新设计的数据库结构蓝图     |

#### `alembic_version` 版本记录表

核心定义：这是**专门存储在数据库中的一张记录表**，`alembic_version` 表里**永远只有一行数据**（或者**在 `<base>` 状态下为空**）--**当前数据库实际所处的版本号**。

- Alembic 就是靠它来**决定该执行哪些升级或降级操作**的。

  **`alembic_version` 版本记录表默认在 `public` 模式下创建**。

##### 如何创建？

​	当**第一次执行 `alembic upgrade head` 应用数据库变更** 时，Alembic **会在目标数据库中自动创建这张单表**，并**插入一条数据**，表示**第一个版本**。

```sql
BEGIN;

CREATE TABLE alembic_version (
    version_num VARCHAR(32) NOT NULL, 
    CONSTRAINT alembic_version_pkc PRIMARY KEY (version_num)
);

-- Running upgrade  -> 89e3c8b7f60d
...

-- 往 alembic_version 版本记录表中新增一条记录（head 最新版本 UUID）
INSERT INTO alembic_version (version_num) VALUES ('89e3c8b7f60d') RETURNING alembic_version.version_num;

COMMIT;
```

这是第一个迁移脚本生成的 SQL 语句。

###### 后续操作

> 核心思想：**“用本地迁移脚本的变量去同步数据库 `alembic_version` 版本记录表里的字段”**

- **执行 `alembic upgrade [<version> | <num> | head]`（升级前进）**： 

  **自动**将 **`alembic_version` 版本记录表**的**字段值更新为目标迁移脚本中的 `revision` 变量值**

  （即**前进到的最新唯一版本号 UUID / `head` 头指针**）。

- **执行 `alembic downgrade [<version> | <num> | base]`（降级回滚到指定版本）**： 

  **自动**将 **`alembic_version` 版本记录表**的**字段值更新为目标迁移脚本中的 `down_revision` 变量值**

  （即**回滚到的上一个版本号 UUID，若回滚至 `<base>` 起点底指针则为 `None`**）。

![](media/alembic_version 版本记录表的流程.png)

### `upgrade` 升级前进

*类似于 Git 的 git push*

核心作用：**执行指定版本的 `xx.py` 迁移脚本记录中的 `upgrade()` 函数，将所有本地的更改应用到真实的数据库中**。

核心语法：

```sh
$alembic upgrade [<version> | head | <num>]
```

#### ”在线模式“ 升级

Alembic 提供了以下 3 种方式来**控制本地迁移记录 同步到 实际数据库** 的操作方式：

##### `upgrade head` 升级到最新版本

> **`head` 头指针**：代表**最新的版本号 UUID**。这条命令会**让数据库一路升级到最新状态**。

###### 核心过程

> [!IMPORTANT]
>
> 注：**`upgrade` 升级**的本质是**按照迁移历史记录中由 `revision` 变量（当前版本）串联起来的单向链表结构，依次从 `alembic current`（当前版本）到指定版本（`head` 最新版本）开始执行中间串联的 `xx.py` 迁移脚本的 `upgrade()` 函数**，生成对应的 SQL 发送给数据库执行应用。

1. 每次**执行 `alembic revision`** 时都**会在 `versoin/` 目录下生成一个 `xx.py` 迁移脚本文件**，动态生成以下内容：

   - **`revision` 变量**：指向 **当前版本 UUID（`head`）**
   - **`down_revision` 变量**：指向 **上一个版本 UUID 、第一个版本为 `None`（`base`）**
   - **`upgrade()` 升级函数**：包含了 SQLAlchemy 生成的语句**（创建表、添加字段），**用于 **`alembic upgrade` 执行它**
   - **`downgrade()` 降级函数**：包含了 SQLAlchemy 生成的语句**（删除表、删除字段），**用于 **`alembic downgrade` 执行它**

   > 关键点：**更新并移动 `head` 头指针 > 当前执行 `alembic revision` 命令生成的 `xx.py` 脚本文件中的 `revision` 变量值**
   >
   > ```python
   > # 示例：1a2b3c4d5e6f_add_user_table.py
   > revision = '1a2b3c4d5e6f'	# 当前 head 版本的 UUID（唯一标识）
   > down_revision = '0987654321fe' # 上一个版本的 UUID （前驱节点），如果为 None，表示是第一个版本
   > 
   > # alembic upgrade head 的 head 指针就是指向的当前最新版本的 revision 变量。（就像 git 的 head 当前头指针一样）
   > ```

2. **在 `version/` 迁移历史记录中：**

   1. Alembic 会**自动找到 `current` 当前版本对应的 `revision` 变量（版本号 UUID）之后的 `xx.py` 迁移脚本**；

   2. **按照每个 `xx.py` 脚本中 `revision` 和 `down_revision` 2 个变量所串联的单向链表**，**依次按链表顺序串行执行 `upgrade()` 升级函数**，生成对应的 SQL

      > **`revision`：当前 `xx.py` 迁移脚本对应的版本号**
      >
      > **`down_revision`：当前 `xx.py` 迁移脚本的上一个版本号**

   3. **直到遇到 `head` 头指针（当前最新版本 UUID）**的 `xx.py` 迁移脚本，**将所有升级更改应用到实际数据库中**；

      > **`current`：数据库实际的版本**
      >
      > **`head`：本地迁移历史记录的最新版本**

   4. 最后，**`current` 当前数据库版本 和 `head` 本地迁移历史记录的最新版本，双方对齐**

   > [!NOTE]
   >
   > **`alembic upgrade head` 的本质**：
   >
   >    **一条以 `current` 为起点、以 `head` 为终点，沿着 `down_revision -> revision` 链表方向**进行的**一次性串行追赶**。

   ```css
   【 你的 Git 仓库 / 迁移脚本时间线 (Migration History) 】
   
     (Base) 
       │
       ▼
   [Revision: 1a2b3c4d] ──> "init db"
       │
       ▼
   [Revision: 5e6f7g8h] ──> "add users table"  <─── (alembic current 数据库对应的实际版本)
       │                                              │
       ▼                                              │ [对比/检查]
   [Revision: 9j1k2l3m] ──> "add email to users"       │
       │                                              │
       ▼                                              ▼
   [Revision: 4n5p6q7r] ──> "create orders table" <─── (alembic heads / head 指针指向)
                                                      (最新生成的脚本，但数据库尚未应用)
   
   
   ===================================================================================
   
   【 你的目标数据库 (Target Database) 】
   
   ┌──────────────────────────────────────┐
   │        alembic_version 表            │
   ├──────────────────────────────────────┤
   │ version_num: 5e6f7g8h                │ ──> 证明数据库当前只执行到了第二个脚本
   └──────────────────────────────────────┘
   ```

3. 最后**更新数据库中的 `alembic_version` 版本记录表的字段值为最后一次 `revision` 生成的最新唯一版本号 ID `head`**

###### 示例

```sh
$alembic revision --autogenerate -m 'create table' # 1. 生成一条迁移记录（第一个版本）

$alembic upgrade head # 执行最新迁移记录（脚本文件）的 upgrade() 函数升级（创建表），应用迁移更改到数据库中
INFO  [alembic.runtime.migration] Running upgrade  -> a5fbb137a645, create table

$alembic current # 当前旧版本
a5fbb137a645 (head)

$alembic history # 查看当前迁移历史记录（本地）
<base> -> a5fbb137a645 (head), create table # <base> 第一个版本，初始节点

# ----------------------------------------------------------------------------------------#

$alembic revision --autogenerate  -m 'add columns' # 生成一条迁移记录（第二个版本）

$alembic history # 查看当前迁移历史记录（本地）
a5fbb137a645 -> b2d8e812e40d (head), add columns # ⬅️ head 头指针已经更新并移动到第二个版本的 resivion 变量了
<base> -> a5fbb137a645, create table

$alembic upgrade head	# 执行第二个版本迁移脚本的 upgrade() 函数升级（添加字段），应用迁移更改到数据库中
INFO  [alembic.runtime.migration] Running upgrade a5fbb137a645 -> b2d8e812e40d, add columns

$alembic current # 当前最新版本
b2d8e812e40d (head)
```

###### 生产问题排查（往前加修复分支）

如果代码已经部署到线上，绝对**不要去改动任何已经提交的历史迁移脚本**。

也就是说，如果项目**已经上线，且生产数据库里已经有了真实用户的订单数据**，直接修改已经提交的历史迁移脚本（如 `v5.py`）是后端开发中的**大忌**！

> [!NOTE]
>
> 假设有迁移历史记录： `base` -> `v1` -> `v2` -> `v3` -> `v4` -> `v5`（这个历史迁移脚本可能存在问题！）
>
> > ❌ **绝对禁止的操作**：
> >
> > 1. **修改已经合并、发布的 `v5.py` 历史脚本**！
> > 2. **绝对禁止在线上执行 `downgrade` 回滚**（因为这会强行删除字段，导致线上这期间产生的用户数据丢失）。
>
> **唯一的正确解法（Roll Forward - 向前看）**：
>
> 1. **在本地基于最新的 `v5` 版本**，生成一个**全新**的补丁迁移脚本 `v6.py`：
>
>    ```bash
>    $ alembic revision -m "fix orders payment status constraint"
>    ```
>
> 2. 在 `v6.py` 中编写“无损修改表结构”的 SQL/Alembic 逻辑（例如使用 `alter_column` 或修改约束，而非删表重建）
>
> 3. 本地测试通过后，将 `v6.py` 提交到 Git
>
> 4. CI/CD 自动部署到线上，线上执行 `alembic upgrade head`，数据库顺理成章地执行 `v6.py` 修复了问题，生产数据毫发无损！

##### `upgrade <version>` 升级跳转到指定版本

- ⚠️注意：**只属于“开发者的本地沙盒”**，并**不适合在生产开发环境中使用**！

> **`<version>`**：**指定版本的版本号 UUID**
>
> 可以**从 `xx.py` 脚本的 `down_revision`、`revision` 变量或 `alembic history` 中查看**。

```sh
$alembic upgrade b2d8e812e40d # b2d8e812e40d 是一个指定版本的 UUID 版本号
```

###### 核心过程

1. **在 `version/` 迁移历史记录中：**

   **找到并执行 `<version>` 指定版本 UUID对应的 `xx.py` 迁移脚本记录中的 `upgrade()` 函数**。

###### 适用场景

> [!IMPORTANT]
>
> ​	在绝大多数情况下，通常都是直接使用 `alembic upgrade head` 来同步，只有在**调试、修改某个特定版本问题、修复某个突发 Bug、灰度发布**的少数情况下会使用到 **`alembic upgrade <version>` 跳转到指定版本**。

1. **局部测试与回滚后的 “再前进”**

   假设本地最新的迁移版本到了 `v5`，但你发现 `v4` 的迁移逻辑似乎写得有点问题，导致本地跑测试一直报错。为了排查问题，你可能会想把数据库刚好停留在 `v3` 的状态来排查：

   1. 先**回滚数据库：`alembic downgrade v3`**：对应**数据库中也变更为上一个 `v3` 版本**
   2. **排查并修改 `v4` 的迁移脚本**
   3. 重新**升级到 `v3` 或 `v4` 进行局部测试**：`alembic upgrade v3` / `alembic upgrade v4`

2. **线上故障紧急修复 (Hotfix / Selective Upgrade)**

   假设生产环境因为某个突发 Bug，急需上线一个紧急修复的表结构改动。

   - 此时，开发分支上可能堆积了 5 个正在开发中、还没完全测试通过的迁移脚本（`v2` ~ `v6`）。

   - 如果你直接运行 `upgrade head`，会把未测试完毕的 `v6` 也强行推到线上，造成更大的灾难。

   - 运维人员可以通过指定 UUID，**只升级到那个经过严格测试的紧急修复版本**：

     ```Bash
     $ alembic upgrade <v3_UUID_紧急修复版>
     ```

3. **多分支合并冲突时的“人肉对齐” (Conflict Resolution)**

   当两个开发人员同时提交了迁移脚本，导致本地出现了“双 head”（分支分叉）时： Alembic 会直接报错拒绝执行 `upgrade head`，因为它不知道该往哪个分叉走。

   1. 开发者需要先查看 `alembic history`，找出分叉的两个 UUID。
   2. 可能会手动先将数据库分别 `upgrade` 到其中一个特定的 UUID 进行单侧验证。
   3. 验证无误后，再使用 `alembic merge` 命令将两个 UUID 合并成一个新的单一 `head`。

##### `upgrade [num]` 相对升级

```sh
$alembic upgrade +2
```

核心作用：**相对升级**，**将数据库升级到  `alembic current` 当前数据库版本之后的两个版本**。

示例：

```sh
$alembic downgrade -1	# 基于当前版本回退 1 个版本
INFO  [alembic.runtime.migration] Running downgrade a5fbb137a645 -> , create table

$alembic upgrade +1 	# 基于当前版本前进 1 个版本
INFO  [alembic.runtime.migration] Running upgrade  -> a5fbb137a645, create table
```

#### “离线模式”

##### `--sql` 生成一个 SQL 文件

```sh
$alembic upgrade [<version> | head | <num>] --sql > <xxx>.sql
```

核心作用：**基于某个特定版本及之前的迁移脚本记录，生成对应的 SQL 语句**，**从第一个版本 `base` 开始依次执行每个版本迁移脚本的 `upgrade()` 升级函数**，常用于**人工审核**。

```sh
$alembic upgrade head --sql > test.sql
```

生成的 `test.sql` 脚本：

```sql
BEGIN;

CREATE TABLE alembic_version (
    version_num VARCHAR(32) NOT NULL, 
    CONSTRAINT alembic_version_pkc PRIMARY KEY (version_num)
);

-- Running upgrade  -> a5fbb137a645 第一个版本

CREATE TABLE "user" (
    id SERIAL NOT NULL, 
    username VARCHAR NOT NULL, 
    password VARCHAR NOT NULL, 
    email VARCHAR NOT NULL, 
    PRIMARY KEY (id)
);

INSERT INTO alembic_version (version_num) VALUES ('a5fbb137a645') RETURNING alembic_version.version_num;

-- Running upgrade a5fbb137a645 -> b2d8e812e40d 第二个版本（head 当前最新版本）

ALTER TABLE "user" ADD COLUMN login BOOLEAN NOT NULL;

UPDATE alembic_version SET version_num='b2d8e812e40d' WHERE alembic_version.version_num = 'a5fbb137a645';

COMMIT;
```

### `downgrade` 降级回滚

*类似于 Git 的 git reset --hard x*

核心作用：**执行指定版本的 `xx.py` 迁移脚本记录中的 `downgrade()` 函数，撤销之前所有的数据库更改**。

核心语法：

```sh
$alembic downgrade [<version> | base | <num>]
```

#### ”在线模式“ 降级

Alembic 提供了以下 3 种方式来**控制本地迁移记录 同步到 实际数据库** 的操作方式：

##### `downgrade base` 降级到初始版本

> **`base` 底指针**：代表**初始版本的版本号 UUID**。这条命令会**让数据库一路降级到初始状态**。

> [!IMPORTANT]
>
> 注：**`downgrade` 降级不会删除 `xx.py` 迁移脚本**，只是**按照迁移历史记录中由 `down_revision` 变量（上一个版本）串联起来的单向链表结构，依次从指定版本开始回溯执行 `xx.py` 迁移脚本的 `downgrade()` 函数**，生成对应的 SQL 发送给数据库执行应用。

###### 核心过程

1. 每次**执行 `alembic revision`** 时都**会在 `versoin/` 目录下生成一个 `xx.py` 迁移脚本文件**，动态生成以下内容：

   - **`revision` 变量**：指向 **当前版本 UUID（`head`）**
   - **`down_revision` 变量**：指向 **上一个版本 UUID 、第一个版本为 `None`（`base`）**
   - **`upgrade()` 升级函数**：包含了 SQLAlchemy 生成的语句**（创建表、添加字段），**用于 **`alembic upgrade` 执行它**
   - **`downgrade()` 降级函数**：包含了 SQLAlchemy 生成的语句**（删除表、删除字段），**用于 **`alembic downgrade` 执行它**

2. **在 `version/` 迁移历史记录中：**

   1. 直接**按照从最新版本 `head` 对应的 `xx.py` 迁移脚本记录中的 `down_revision` 变量（上一个版本）**，**依次回溯到 `base` 初始版本**
   2. 在**此过程中**，**执行每个 `xx.py` 迁移脚本文件的 `downgrade()` 降级函数，并生成对应的 SQL**
   3. 将**所有本地的回滚更改，发送到真实的数据库中应用**

   > 关键点：**不会变更 `head` 头指针、也不会改动 `alembic history` 迁移历史记录**

3. 将**当前版本 `alembic current` 设为空**

4. 最后**更新数据库中的 `alembic_version` 版本记录表的字段值为 `None`**

###### 示例

```sh
$alembic revision --autogenerate -m 'create order table' # 1. 生成一条迁移记录（第三个版本）

$alembic upgrade head # 执行最新迁移记录（脚本文件）的 upgrade() 函数升级（创建表），应用迁移更改到数据库中
INFO  [alembic.runtime.migration] Running upgrade b2d8e812e40d -> 01ee6557eb7f, create order table

$alembic current # 当前旧版本
01ee6557eb7f (head)

$alembic history # 查看当前迁移历史记录（本地）
b2d8e812e40d -> 01ee6557eb7f (head), create order table # head 最新版本
a5fbb137a645 -> b2d8e812e40d, add columns
<base> -> a5fbb137a645, create user table # <base> 第一个版本，初始节点

# ----------------------------------------------------------------------------------------#

$alembic downgrade base # 回滚到 base 初始版本
# 执行最新迁移记录（脚本文件）的 downgrade() 函数降级（删除表、删除字段），应用迁移更改到数据库中
INFO  [alembic.runtime.migration] Running downgrade 01ee6557eb7f -> b2d8e812e40d, create order table
INFO  [alembic.runtime.migration] Running downgrade b2d8e812e40d -> a5fbb137a645, add columns
INFO  [alembic.runtime.migration] Running downgrade a5fbb137a645 -> , create table

$alembic history # 查看当前迁移历史记录（本地）
b2d8e812e40d -> 01ee6557eb7f (head), create order table # ⬅️ head 头指针不会更新并移动
a5fbb137a645 -> b2d8e812e40d, add columns
<base> -> a5fbb137a645, create table

$alembic current # 当前最新版本（输出为空）

```

##### `downgrade <version>` 降级跳转到指定版本

- ⚠️注意：**只属于“开发者的本地沙盒”**，并**不适合在生产开发环境中使用**！

> **`<version>`**：**指定版本的版本号 UUID**
>
> 可以**从 `xx.py` 脚本的 `down_revision`、`revision` 变量或 `alembic history` 中查看**。

```sh
$alembic downgrade b2d8e812e40d # b2d8e812e40d 是一个指定版本的 UUID 版本号
```

###### 核心过程

1. **在 `version/` 迁移历史记录中：**

   **找到并执行 `<version>` 指定版本 UUID对应的 `xx.py` 迁移脚本记录中的 `downgrade()` 函数**。

##### `downgrade [num]` 相对降级

```sh
$alembic downgrade -1
```

核心作用：**相对降级，将数据库降级到 `alembic current` 当前数据库版本之前的上一个版本**。

示例：

```sh
$alembic downgrade -1	# 基于当前版本回退 1 个版本
INFO  [alembic.runtime.migration] Running downgrade a5fbb137a645 -> , create table

$alembic upgrade +1 	# 基于当前版本前进 1 个版本
INFO  [alembic.runtime.migration] Running upgrade  -> a5fbb137a645, create table
```

#### “离线模式”

##### `[start:end] --sql` 生成一个 SQL 文件

```sh
$alembic downgrade [<version> | head | <num>]:[<version> | base | <num>] --sql > <xxx>.sql
```

核心作用：**基于从 `start` 回滚到 `end` 版本的迁移脚本记录，生成对应的 SQL 语句**，**依次执行每个版本迁移脚本的 `downgrade()` 降级函数**，常用于**人工审核**。

```sh
$alembic downgrade head:base --sql > test.sql

# 生成从 head 当前版本 回滚到 base 初始版本的 SQL 文件
```

生成的 `test.sql` 脚本：

```sql
BEGIN;

-- Running downgrade b2d8e812e40d -> a5fbb137a645

ALTER TABLE "user" DROP COLUMN login;

UPDATE alembic_version SET version_num='a5fbb137a645' WHERE alembic_version.version_num = 'b2d8e812e40d';

-- Running downgrade a5fbb137a645 -> 

DROP TABLE "user";

DELETE FROM alembic_version WHERE alembic_version.version_num = 'a5fbb137a645';

DROP TABLE alembic_version;

COMMIT;
```

## `stamp head` 强制对齐最新版本

*常用于老项目补录迁移历史*

### 核心概念

```sh
$alembic stamp head
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running stamp_revision 1a10f381df97 -> ebbae0945a37
```

核心作用：**执行 `alembic stamp head` 后**，Alembic **会更新 `alembic_version` 表，跳过所有迁移历史，直接标记为最新版本**。

> [!NOTE]
>
> 核心工作机制：它**不会在数据库中执行任何表结构更改（DDL）**，而是**直接在数据库中的 `alembic_version` 版本记录表中更新一条记录，把版本号直接修改为当前本地最新的 `head` 指针（版本号ID）**。
>
> **结果**：骗过 Alembic，让它以为数据库已经跟本地脚本同步了。
>
> 核心要点：**`alemibic stamp head` 的本质**是**修改本地 `head` 头指针**。

### 与 `upgrade head` 的区别

| **命令**                   | **数据库表结构（DDL）**                        | **alembic_version 版本号** | **适用场景**                                                 |
| -------------------------- | ---------------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| **`alembic upgrade head`** | **会实际修改**<br />（执行建表、改字段等 SQL） | **更新为最新版本号**       | **开发常态**。<br />需要通过迁移脚本来同步数据库结构         |
| **`alembic stamp head`**   | **完全不修改**                                 | **直接强行写入最新版本号** | **初始化/修复**。<br />数据库结构已**手工**建好，只需骗过 Alembic |

### 适用场景

#### 手动对齐已有数据库

> [!IMPORTANT]
>
> ​	只有**当使用外部手段（例如 `Base.metadata.create_all(engine)` 或手动导入 SQL 脚本）在数据库中完整创建好了与最新代码（`head`）完全一致的表结构**。
>
> ​	此时，**在数据库中已经有最新的表结构，但是本地 Alembic 记录却还是旧版本记录**，如果这时候**强行运行 `alembic upgrade head`**，Alembic 会尝试**去创建那些已经存在的表**，从而导致 **“Table already exists”** 的报错。
>
> ​	所以可以**使用 `stamp head` 进行对齐**。

核心结论：`stamp head` 是用来**救火**的（**修复版本错乱**），或者用于**外部已手工建好表**的场景。

```css
[ 物理层：数据库表结构 ]                 [ 逻辑层：Alembic 历史脚本 ]
          │                                         │
 1. 运行 create_all()                               │
    (数据库里已生成最新的表)                         │
          │                                         │
          ▼                                         ▼
   【 状态：表结构最新 】                     【 状态：版本号为 None 】
          │                                         │
          └─────────────────── ❌ 错位 ────────────────┘
                     (此时运行 upgrade 会报 Table already exists)
                                  │
                                  ▼
                       执行 alembic stamp head
                                  │
          ┌───────────────────────┴───────────────────────┐
          ▼                                               ▼
   【 状态：表结构最新 】 <───────── 🤝 强行对齐 ─────────> 【 状态：版本号更新为 Head 】
```

#### 对齐多人协作时的版本错乱

> [!IMPORTANT]
>
> ​	在多人开发或者分支合并时，经常会出现**数据库版本号（`alembic_version` 版本记录表）被弄乱**，或者**落后于本地迁移脚本**的情况，但**实际数据库表已经是正确的了**。

```css
[ 线上/测试数据库 ]                   [ 本地最新代码 & 迁移脚本 ]
          │                                         │
  物理结构其实已经手动修复                             │
  与最新代码完全一致                                   │
          │                                         │
          ▼                                         ▼
【 状态：实际表结构 = Head 】                【 状态：本地最新脚本 = Head 】
          │                                         │
  ⚠️ 但查看数据库 alembic_version                                │
  发现记录停留在旧版本 Old_ID                                │
          │                                         │
          └─────────────────── ❌ 错位 ────────────────┘
                     (Alembic 误以为数据库版本还很旧)
                                  │
                                  ▼
                       执行 alembic stamp head
                                  │
          ┌───────────────────────┴───────────────────────┐
          ▼                                               ▼
【 状态：实际表结构 = Head 】 <────── 🎯 刷新指针 ──────> 【 状态：alembic_version = Head 】
```

核心结论：只要**确保数据库里的表和本地最新的 Models 表模型结构是一模一样**的，**直接执行 `alembic stamp head`** 准没错！

### 误用情况（多次 `--aotugenerate`）

​	**千万不要尝试在多次执行 `alembic revision --aotugenerate` 之后，紧随着执行多次 `alembic stamp head`，试图使用本地的最新版本记录，在最后的 `alembic upgrade head` 时同步给数据库**；

​	这种做法是**危险且错误**的，这样会**导致本地 Alembic 和 数据库版本记录混乱**！

##### 后果

最后一步**不仅无法 `upgrade` 更新同步**，即数据库并不会产生任何影响，且在中间连续 `revision` 的过程中，**脚本内容也会出错**。

因为 **`stamp head` 只是改变了版本号**，**没有真正去数据库建表**。

当进行下一次 `--autogenerate` 时，Alembic 看到数据库还是空的，它会把**之前已经生成过脚本的改动，重新再生成一遍**！

错误演变过程：

```css
[本地模型 (Models)]             [迁移脚本 (versions/)]          [数据库实际表结构]       [alembic_version]
        │                                │                              │                   │
 1. 创建 User 表 ──────────────> 生成脚本 A (建 User 表)                 │                   │
        │                                │                              │                   │
        │                        (执行 stamp head) ─────────────────────┼───────────────> 变为 A
        │                                │                              │                   │
 2. User 表增加 age 字段                 │                              │                   │
        │                                │                              │                   │
 3. 再次 revision --autogenerate         │                              │                   │
        │                                │                              │                   │
        ├─ 此时 Alembic 对比：           │                              │                   │
        │  本地(User+age) VS 数据库(空) ─┼──────────────────────────────┤                   │
        │                                │                              │                   │
        └──────────────────────────────> 生成脚本 B                     │                   │
                                         (❌ 错误地包含了：               │                   │
                                          建 User 表 + 增加 age)        │                   │
```

**结果**：（错误的根源在差量对比）

- 脚本 A 里面写着：创建 `User` 表
- 脚本 B 里面写着：创建 `User` 表，并增加 `age` 字段
- 迁移历史彻底混乱，出现了重复建表的指令

所以正常开发流程中，**执行了 `revision`，务必配合 `upgrade head` 来推进数据库**，这样 Alembic 才能形成健康的链条。



```
# 1. 查看数据库当前版本
alembic current

# 3. 再次检查
alembic current

# 5. 应用迁移
alembic upgrade head
```

## 信息查看

### `current` 数据库实际当前版本

核心作用：**查看数据库当前实际处于什么版本**。

核心机制：

- 对应状态：**`alembic current` 会去连接真正的数据库，读取 `alembic_version` 版本记录表**并**返回数据库实际的版本号 UUID**

- 输出内容：

  ```sh
  $alembic current
  
  23e2ba3142d9
  ```

- 核心价值：**查看数据库实际处于什么版本**

#### 与 `head` 对齐的机制（本地 & 数据库）

> [!IMPORTANT]
>
> 核心要点：
>
> - **`head`** 是**本地迁移历史记录的最新版本号 UUID**
> - **`current`** 是 **数据库实际应用的版本号 UUID**
>
> 当 **`current` 和 `head` 一致**时，代表**本地与数据库版本都是一致完美对齐**的；若**两者不一致**，代表**本地可能是最新的版本，数据库是旧版本。**

```sh
$alembic current # 当前数据库版本号
0fad941d1b6e (head) # ✅️ current 与 head 高度对齐

$alembic history     
23e2ba3142d9 -> 0fad941d1b6e (head), drop column	
01ee6557eb7f -> 23e2ba3142d9, drop column
b2d8e812e40d -> 01ee6557eb7f, create order table
a5fbb137a645 -> b2d8e812e40d, add columns
<base> -> a5fbb137a645, create table

$alembic downgrade -1	# 回滚到上一个版本
INFO  [alembic.runtime.migration] Running downgrade 0fad941d1b6e -> 23e2ba3142d9, drop column

$alembic current # 当前数据库版本号
23e2ba3142d9		# ⚠️ current 与 head 已不对齐

# 简而言之，head 是本地迁移历史记录的最新版本，而 current 是数据库实际应用的版本，当 current 和 head 一致时，代表本地与数据库版本都是一致对齐的。
```

#### 升降级的核心过程

在 `alembic current` 状态下：

##### `upgrade` 升级

**运行 `alembic upgrade head` 升级版本：**

1. Alembic 会**自动找到 `current` 当前版本对应的 `revision` 变量（版本号 UUID）之后的 `xx.py` 迁移脚本**；

2. **按照每个 `xx.py` 脚本中 `revision` 和 `down_revision` 2 个变量所串联的单向链表**，**依次按链表顺序串行执行 `upgrade()` 升级函数**，生成对应的 SQL

3. **直到遇到 `head` 头指针（当前最新版本 UUID）**的 `xx.py` 迁移脚本，**将所有升级更改应用到实际数据库中**；

   > **`current`：数据库实际的版本**
   >
   > **`head`：本地迁移历史记录的最新版本**

4. 最后，**`current` 当前数据库版本 和 `head` 本地迁移历史记录的最新版本，双方对齐**

> [!NOTE]
>
> **`alembic upgrade head` 的本质**：
>
>    **一条以 `current` 为起点、以 `head` 为终点，沿着 `down_revision -> revision` 链表方向**进行的**一次性串行追赶**。
>
> ```css
> 【 你的 Git 仓库 / 迁移脚本时间线 (Migration History) 】
> 
>   (Base) 
>     │
>     ▼
> [Revision: 1a2b3c4d] ──> "init db"
>     │
>     ▼
> [Revision: 5e6f7g8h] ──> "add users table"  <─── (alembic current 数据库对应的实际版本)
>     │                                              │
>     ▼                                              │ [对比/检查]
> [Revision: 9j1k2l3m] ──> "add email to users"       │
>     │                                              │
>     ▼                                              ▼
> [Revision: 4n5p6q7r] ──> "create orders table" <─── (alembic heads / head 指针指向)
>                                                    (最新生成的脚本，但数据库尚未应用)
> 
> 
> ===================================================================================
> 
> 【 你的目标数据库 (Target Database) 】
> 
> ┌──────────────────────────────────────┐
> │        alembic_version 表            │
> ├──────────────────────────────────────┤
> │ version_num: 5e6f7g8h                │ ──> 证明数据库当前只执行到了第二个脚本
> └──────────────────────────────────────┘
> 
> 【 数据库层面的版本号流变 (alembic_version 表) 】
> 
> 执行前: [5e6f7g8h]
>   │
>   ▼ 步骤 1：执行 5e6f7g8h 的 upgrade() ──> 数据库版本号变更为 [9j1k2l3m]
>   │
>   ▼ 步骤 2：执行 9j1k2l3m 的 upgrade() ──> 数据库版本号变更为 [4n5p6q7r]
>   │
>   ▼ 步骤 3：执行 4n5p6q7r 的 upgrade() ──> 数据库版本号最终变更为 [4n5p6q7r]
> ```

###### 示例

```sh

```

##### `downgrade` 降级

**运行 `alembic downgrade [num] | base` 降级版本**：

1. Alembic 会**自动找到 `current` 当前版本对应的版本号 UUID 之前的 `xx.py` 迁移脚本**，

2. **按照 `revision` 和 `down_revision` 2 个变量所串联的单向链表**，**依次按链表顺序回溯执行 `downgrade()` 降级函数**；

   > **`revision`：当前 `xx.py` 迁移脚本对应的版本号**
   >
   > **`down_revision`：当前 `xx.py` 迁移脚本的上一个版本号**

3. **直到遇到 `base` 底指针（初始版本 UUID）** 或者 **`-n` 上 n 个版本**的 `xx.py` 迁移脚本，**将所有升级更改应用到实际数据库中**；

   > **`current`：数据库实际的版本**
   >
   > **`base`：本地迁移历史记录的初始版本**
   >
   > **`-1`：`current` 对应的迁移脚本中的 `down_revision` 变量指向（上一个版本）**

4. 最后，**`current` 当前数据库版本 为 None**，或者是**设为 `-1` 当前版本的上一个版本号 UUID（`down_revision`）**

> [!NOTE]
>
> **`alembic downgrade head` 的本质**：
>
> ​    **一条以 `current` 为起点、以 `base` 或 `-1（down_revision）` 为终点，沿着 `revision-> down_revision` 链表方向**进行的**一次性串行回溯执行**。
>
> ```css
> 【 你的本地脚本时间线 (迁移历史链表) 】
> 
>   (Base) 
>     ▲
>     │  [down_revision] 指向
> [Revision: 1a2b3c4d] ──> "init db"          <─── 🎯 降级终点 (最后对齐到这里)
>     ▲                                               ▲
>     │  [down_revision] 指向                         │ 
> [Revision: 5e6f7g8h] ──> "add profile table"       │ [逆向依次调用]
>     ▲                                               │ [downgrade() 函数]
>     │  [down_revision] 指向                         │ 
> [Revision: 9j1k2l3m] ──> "add age column"           │ 
>     ▲                                               │ 
>     │  [down_revision] 指向                         │
> [Revision: 4n5p6q7r] ──> "add index on age" <─── 🚀 降级起点 (current 所在位置)
> 
> 
> ===================================================================================
> 
> 【 数据库层面的版本号流变 (alembic_version 表) 】
> 
> 执行前: [4n5p6q7r]
>   │
>   ▼ 步骤 1：执行 4n5p6q7r 的 downgrade() ──> 数据库版本号变更为 [9j1k2l3m]
>   │
>   ▼ 步骤 2：执行 9j1k2l3m 的 downgrade() ──> 数据库版本号变更为 [5e6f7g8h]
>   │
>   ▼ 步骤 3：执行 5e6f7g8h 的 downgrade() ──> 数据库版本号最终变更为 [1a2b3c4d]
> ```

###### 示例

```sh
$alembic current # 当前数据库版本号
0fad941d1b6e (head) # ✅️ current 与 head 高度对齐

$alembic history     
23e2ba3142d9 -> 0fad941d1b6e (head), drop column	
01ee6557eb7f -> 23e2ba3142d9, drop column
b2d8e812e40d -> 01ee6557eb7f, create order table
a5fbb137a645 -> b2d8e812e40d, add columns
<base> -> a5fbb137a645, create table

$alembic downgrade -1	# 回滚到上一个版本
INFO  [alembic.runtime.migration] Running downgrade 0fad941d1b6e -> 23e2ba3142d9, drop column

$alembic current # 当前数据库版本号
23e2ba3142d9		# ⚠️ current 与 head 已不对齐

# 简而言之，head 是本地迁移历史记录的最新版本，而 current 是数据库实际应用的版本，当 current 和 head 一致时，代表本地与数据库版本都是一致对齐的。
```

#### `--verbose` 详细信息

核心作用：**查看数据库实际应用版本的详细信息**。

```sh
$alembic current --verbose
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.

# 当前应用的数据库连接
Current revision(s) for postgresql+psycopg2://postgres:***@localhost:5432/alembic_test:

Rev: 23e2ba3142d9	# 当前版本号 UUID （`revision`）
Parent: 01ee6557eb7f	# 上一个版本号 UUID（`down_revision`）

# 当前版本号对应的 xx.py 迁移脚本
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_23e2ba3142d9_drop_column.py

    drop column # alembic revision --autogenerate -m '描述信息'

    Revision ID: 23e2ba3142d9
    Revises: 01ee6557eb7f
    Create Date: 2026-07-15 16:04:00.570710
```

### `history` 本地迁移历史记录

核心作用：查看**本地项目中 Alembic 的迁移历史记录（时间线）**。

核心机制：

- 对应状态：Alembic 会**对本地项目中 `alembic/versions/` 目录下的所有迁移脚本进行全局扫描**

- 输出内容：

  它会**从下往上（或从新到旧）**打印出完整的**单向链表**：

  ```sh
  $alembic history          
  # down_revision	     revision			-m '描述信息'
  23e2ba3142d9    -> 0fad941d1b6e (head), drop column # ⬅️ 当前本地迁移历史记录的最新版本
  01ee6557eb7f    -> 23e2ba3142d9, 		drop column
  b2d8e812e40d    -> 01ee6557eb7f, 		create order table
  a5fbb137a645    -> b2d8e812e40d, 		add columns
  <base> 			-> a5fbb137a645, 		create table # ⬅️ 当前本地迁移历史记录的初始版本
  ```

- 核心特点：无论有没有连上真正的数据库，数据库实际处于什么状态，**`alembic history` 打印的都是本地项目中已经写好的 `alembic/versions/` 目录下的所有迁移脚本。**

#### `-r [start:end]` 查看指定范围

核心作用：查看**本地项目中 Alembic 指定范围的迁移历史记录（时间线）**，可**追加 `--verbose` 查看详细信息**。

> 注：**`start` 起始节点** 和 **`end` 终止节点** 都是一个**版本号 UUID**。

```sh
$alembic history -r23e2ba3142d9:0fad941d1b6e
23e2ba3142d9 -> 0fad941d1b6e, drop column
01ee6557eb7f -> 23e2ba3142d9, drop column

$alembic history -r23e2ba3142d9:0fad941d1b6e --verbose
Rev: 0fad941d1b6e
Parent: 23e2ba3142d9
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_0fad941d1b6e_drop_column.py

    drop column

    Revision ID: 0fad941d1b6e
    Revises: 23e2ba3142d9
    Create Date: 2026-07-15 16:05:54.522663

Rev: 23e2ba3142d9
Parent: 01ee6557eb7f
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_23e2ba3142d9_drop_column.py

    drop column

    Revision ID: 23e2ba3142d9
    Revises: 01ee6557eb7f
    Create Date: 2026-07-15 16:04:00.570710
```

#### `--verbose` 详细信息

核心作用：查看**本地项目中 Alembic 的迁移历史记录（时间线）的详细信息**。

- 与 `alembic current --verbose` 打印的内容**一致**

```sh
$alembic history --verbose
Rev: 0fad941d1b6e (head)
Parent: 23e2ba3142d9
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_0fad941d1b6e_drop_column.py

    drop column

    Revision ID: 0fad941d1b6e
    Revises: 23e2ba3142d9
    Create Date: 2026-07-15 16:05:54.522663

Rev: 23e2ba3142d9
Parent: 01ee6557eb7f
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_23e2ba3142d9_drop_column.py

    drop column

    Revision ID: 23e2ba3142d9
    Revises: 01ee6557eb7f
    Create Date: 2026-07-15 16:04:00.570710

...

Rev: a5fbb137a645
Parent: <base>
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_a5fbb137a645_create_table.py

    create table

    Revision ID: a5fbb137a645
    Revises:
    Create Date: 2026-07-15 10:24:21.774009
```

### `heads` 头指针信息

核心作用：**查看本地项目中迁移历史记录的最新版本号 UUID（`head` 头指针）**。

核心机制：

- 对应状态：

  ​	Alembic 会**对本地项目中 `alembic/versions/` 目录下的所有迁移脚本进行全局扫描**，寻找到没有任何后继节点**（没有被任何其他脚本设为 `down_revision`）的最新版本**。也就是 **`head` 最新版本指向**。

- 输出内容：

  - **单分支：永远只有一个 `head` 头指针**

    ```sh
    $alembic heads
    0fad941d1b6e (head) # 本地项目中迁移历史记录的最新版本指向 UUID
    ```

  - **多分支：会输出多个 `head` 头指针**

    ```sh
    $ alembic heads
    5e6f7g8h (head)
    9j1k2l3m (head)
    ```

- 核心价值：**查看本地项目中迁移历史记录的最新版本号 UUID（`head` 头指针）**。

  > **注：** 为什么这个命令是复数（head**s**）？
  >
  > 因为如果团队协作不当导致了**“分支分叉”（两个迁移脚本同时指向同一个父节点）**，**`alembic heads`** 就会打印出**两个 `head` 最新版本号**，提示你出现了树状分叉，需要**通过 `alembic merge` 来合并成单个 `head`**。

#### `--verbose` 详细信息

核心作用：**查看本地项目中迁移历史记录的最新版本号 UUID（`head` 头指针）的详细信息**。

> 注意：**`heads`** 是**本地项目迁移历史记录的最新版本**，**`current`** 是**数据库实际应用版本**。

```sh
$alembic heads --verbose
Rev: 23e2ba3142d9 (head)	# 当前版本号 UUID （`revision`）
Parent: 01ee6557eb7f	# 上一个版本号 UUID（`down_revision`）

# 当前版本号对应的 xx.py 迁移脚本
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_23e2ba3142d9_drop_column.py

    drop column # alembic revision --autogenerate -m '描述信息'

    Revision ID: 23e2ba3142d9
    Revises: 01ee6557eb7f
    Create Date: 2026-07-15 16:04:00.570710
```

### `show [uuid]` 查看指定版本的详细信息

核心作用：**查看指定版本号 UUID 的详细信息。**

```sh
$alembic show 23e2ba3142d9

Rev: 23e2ba3142d9 (head)
Parent: 01ee6557eb7f
Path: C:\Users\win\Desktop\Test\Python\poetry_demo1\alembic\versions\2026-07-15_23e2ba3142d9_drop_column.py

    drop column

    Revision ID: 23e2ba3142d9
    Revises: 01ee6557eb7f
    Create Date: 2026-07-15 16:04:00.570710
```

### `edit [uuid]` 编辑指定版本的迁移脚本

核心作用：在**终端控制台中执行 `alembic edit [uuid]` 指令**后，会**打开一个记事本**，用于**编辑 `uuid` 指定版本号对应的 `xx.py` 迁移脚本文件**。

```sh
$alembic  edit 0fad941d1b6e # 打开并编辑 0fad941d1b6e 版本号对应的 xx.py 迁移脚本文件
```

### 完整流转图

```css
     开始
      │
      ▼
   修改模型
      │
      ▼
   alembic revision -m "xxx"   生成新迁移脚本
      │
      ▼
   ┌─────────────────────────────────────┐
   │ 检查点1：alembic history            │
   │ 确认新脚本已出现在历史链中 （head）    │
   └─────────────────────────────────────┘
      │
      ▼
   alembic upgrade head
      │
      ▼
   ┌─────────────────────────────────────┐
   │ 检查点2：alembic current            │
   │ 确认数据库版本已更新                 │
   └─────────────────────────────────────┘
      │
      ▼
   ┌─────────────────────────────────────┐
   │ 检查点3：alembic heads              │
   │ 确认 head 指向最新的脚本版本         │
   └─────────────────────────────────────┘
      │
      ▼
   完成（current == heads）
```

# 分支管理

在 SQLAlchemy 和 Alembic 的工作流中，**分支管理（Branching）** 是一个非常强大但常常让人感到棘手的功能。

当多个开发者在不同的 Git 分支上同时修改了数据库结构，并各自生成了 Alembic 迁移脚本时，合并 Git 分支就会导致 Alembic 的版本历史出现**分叉（Merge Conflict / Multiple Heads）**。

## 1. 为什么会出现 Alembic 分支？

Alembic 的迁移是基于单链表（Single Lineage）结构的。每个迁移脚本都有一个 `revision`（当前版本 ID）和 `down_revision`（父版本 ID）。

- **正常情况（单链）：** `Base -> A -> B -> C (Head)`

- **分支情况（多 Head）：** 

  当开发者甲在本地基于 `B` 生成了 `C`，而开发者乙在本地也基于 `B` 生成了 `D`。合并 Git 分支后，Alembic 历史会变成这样：

  ```Plaintext
        /--> C (Head 1)
  Base -> A -> B 
        \--> D (Head 2)
  ```

  此时，Alembic 拥有两个 "Head"（头部），它不知道下一步该执行哪一个，运行 `alembic upgrade head` 就会报错：

  > `FAILED: Multiple head revisions are present for given argument 'head'; please specify a specific target revision, '<branchname>@head' to narrow to a specific head, or 'heads' for all heads`

  此时，输出 `alembic heads`：

  ```sh
  $alembic heads # 有 2 个头指针（分支）
  324ceecd6e77 (head)
  cd05c03b94d6 (head)
  ```

## 如何解决分支冲突（Merge Heads）

| **场景需求**                    | **对应命令**                                                 |
| ------------------------------- | ------------------------------------------------------------ |
| **检查是否有分叉冲突**          | `alembic heads`                                              |
| **图形化查看整个版本树**        | `alembic history -g`                                         |
| **自动合并当前所有冲突的 Head** | `alembic merge heads -m "merge"`                             |
| **手动 Rebase 解决冲突**        | *无需命令，直接去代码中修改目标脚本的 `down_revision = 'xxx'`* |
| **创建一个命名分支的起点**      | `alembic revision -m "msg" --branch-label=my_branch`         |
| **只将其中一个分支升级到最新**  | `alembic upgrade my_branch@head`                             |

当出现多 Head 报错时，我们有以下几种解决方法：

### 方法 A：`merge` 自动合并分支（推荐）

如果你希望同时保留这两个分支的修改，并让它们合并回一条主线，可以使用 Alembic 内置的 `merge` 命令。

运行以下命令，Alembic 会自动为你生成一个新的**合并节点（Merge Revision）**：

```Bash
$alembic merge <revision_C> <revision_D> -m "merge C and D"
```

- 如果你想**直接合并当前所有的 Head**，可以简写为：

  ```Bash
  $alembic merge heads -m "merge heads" 
  ```

这会生成一个特殊的迁移脚本，它的 `down_revision` 是一个元组，同时指向两个父版本：

```Python
# 自动生成的合并脚本片段
revision = 'E'
down_revision = ('C', 'D') # 重点：这里指向了两个父节点
```

合并后的拓扑结构：

```
        /--> C --\
Base -> A -> B     --> E (New Single Head)
        \--> D --/
```

现在，再次运行 `alembic upgrade head` 即可顺利升级。

### 方法 B：手动重构（Rebase）

如果你觉得合并节点让版本历史看起来太乱，更喜欢像 Git 那样干净的单条直线，可以通过**手动修改脚本**来重构（Rebase）历史。

**场景：** 开发者乙（拥有 `D`）需要合入主分支的 `C`。

1. 打开 `D` 的迁移脚本（通常在 `alembic/versions/` 目录下）。
2. 找到 `down_revision` 变量。
3. 将 `down_revision = 'B'` 修改为 `down_revision = 'C'`。
4. （可选）如果修改了 `down_revision`，请确保本地数据库在应用 `D` 之前已经升级到了 `C`。

重构后的拓扑结构：

```
Base -> A -> B -> C -> D (Head)
```

> ⚠️ **警告：** 只有当迁移脚本尚未部署到生产环境时，才推荐使用 Rebase 方法。如果脚本已经发布，强行修改 `down_revision` 会导致生产数据库的版本历史混乱。

## 日常开发最佳实践

为了在团队协作中尽量避免 Alembic 分支冲突，建议遵循以下规范：

1. **先 Pull 再 Revision：** 在本地准备生成新的迁移脚本前，先拉取远程最新代码（`git pull`），并确保本地数据库已升级到最新（`alembic upgrade head`），在此基础上再执行 `alembic revision --autogenerate`。

2. **CI/CD 门禁检查：** 在 CI/CD 流程中加入一步检查，防止有多头（Multiple Heads）的代码被合并到主分支：

   ```Bash
   # 如果有多个 head，该命令会以非 0 状态码退出，从而拉取流水线报错
   alembic check
   # 或者
   alembic heads
   ```

3. **不要轻易删除迁移脚本：** 已经合并并提交的迁移脚本不要轻易删除。如果想回滚某次修改，应当生成一个新的“反向修改”的迁移脚本，而不是直接删掉历史文件。
