# Poetry

> 官网：https://python-poetry.org/
>
> 相关技术文档：https://blog.kyomind.tw/python-poetry/

## 基本概念

在 Python 的世界里，**Poetry** 是一个现代化、一站式的**依赖管理和打包（Packaging）工具**。

​	在它出现之前，Python 开发者需要同时应付好几个工具：用 `pip` 安装包、用 `requirements.txt` 记录依赖、用 `virtualenv` 或 `venv` 创建虚拟环境、用 `setup.py` 去打包发布。这种割裂的体验非常痛苦。

​	而 **Poetry 把这一切收归一体，提供了一站式的解决方案**。**底层还是使用的 `venv` 和 `pip`** ，只不过提供了更统一的接口

> Poetry 出现后的核心理念就是：**用一个 `pyproject.toml` 文件管理一切。**可以把它完美类比为 **npm** 或 **pnpm**。

### 为什么需要 Poetry？

传统的 `pip` 在面对复杂项目时，有几个非常让人头疼的痛点：

- **没有确定的版本锁：** `pip install` 只能生成没有依赖树结构的 `requirements.txt`。而 Poetry 会生成一个 `poetry.lock`（完全等同于 `package-lock.json` 或 `pnpm-lock.yaml`），确保任何人、任何机器安装的依赖版本**完全一致**。
- **依赖冲突不会自动解决：** 如果 A 依赖 X(v1.0)，B 依赖 X(v2.0)，pip 会直接覆盖，导致运行报错。Poetry 拥有强大的**确定性依赖解析器**，在安装时就会算出兼容版本，算不出就报错，拒绝隐式失败。
- **虚拟环境管理混乱：** 你不再需要手动去维护 `venv` 文件夹或者记一堆 `source venv/bin/activate` 命令，Poetry 会在后台自动为你每个项目创建并管理独立的虚拟环境。

### 核心特点

#### 1. 真正的“全家桶”统一管理

Poetry 将**项目初始化、依赖管理、虚拟环境管理**、甚至**打包发布（Publish 到 PyPI）**的所有命令，都**集成在同一个工具中**：

- `poetry new my-project` —— 自动生成标准项目结构
- `poetry add fastapi` —— 自动安装依赖并记录
- `poetry run python main.py` —— 自动在虚拟环境中运行代码

#### 2. 现代化的 `pyproject.toml`

过去 Python 散落着 `requirements.txt`, `setup.py`, `tox.ini` 等各种配置文件。

Poetry 严格遵循 PEP 518 规范，将项目元数据、依赖列表、开发工具配置**全部统一写入一个 `pyproject.toml` 文件中**，极其清晰和规范。

#### 3. 确定性构建：`poetry.lock` 锁文件

这是 Poetry 最强力的功能（类似于前端的 `package-lock.json` 或 Yarn 的锁文件）： 

​	当你执行 `poetry add` 时，它会深度解析依赖树，把当前安装的所有包的**精确版本号**和**哈希值**记录在 `poetry.lock` 中。

​	这样能确保任何人在任何机器上执行 `poetry install`，安装出来的环境都**绝对一模一样**，彻底告别了“在我电脑上明明是好的”这种尴尬。

#### 4. 智能的虚拟环境隔离

不需要再手动去执行 `source venv/bin/activate` 这种命令了。

Poetry 会默默**在后台为每个项目创建并绑定一个独立的虚拟环境**。当你在这个项目目录下执行 Poetry 命令时，它会自动切换到正确的环境里。

### 安装、下载

*全局一次性操作*

- 推荐使用官方脚本安装（不要用 pip 全局安装，避免污染）。

```shell
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

> 提示：如果电脑上没有安装 `py`（Python 启动器），请把最后的 `py -` 改为 `python -`。

#### 环境变量配置

无论使用哪种方法，安装完成后，Poetry 的可执行文件会被放置在用户的应用数据目录中。

为了能直接在终端输入 `poetry`，需要确保它在环境变量中。

如果安装完后输入 `poetry --version` 提示“找不到命令”，请手动将以下路径添加到系统环境变量 **Path** 中：

- **Windows 标准路径：** **`C:\Users\win\AppData\Roaming\Python\Scripts`**
- **Linux / macOS / WSL 路径：** `$HOME/.local/bin`

添加完成后，重启 CMD 终端/编辑器（如 VS Code）即可正常使用！

#### `--version` 输出版本号

```sh
PS C:\Users\win> poetry --version
Poetry (version 2.4.1)
```

## `config` 初始化配置

Poetry 提供了一个 `config` 子指令，可以用于初始化配置，让 Poetry 更好用。

```sh
$poetry config

Description:
  Manages configuration settings.

Usage:
  config [options] [--] [<key> [<value>...]]

Arguments:
  key                        Setting key.
  value                      Setting value.

Options:
      --list                 List configuration settings.
      --unset                Unset configuration setting.
      --local                Set/Get from the project's local configuration.
      --migrate              Migrate outdated configuration settings.
  -h, --help                 Display help for the given command. When no command is given display help for the list command.
  -q, --quiet                Do not output any message.
  -V, --version              Display this application version.
      --ansi                 Force ANSI output.
      --no-ansi              Disable ANSI output.
  -n, --no-interaction       Do not ask any interactive question.
      --no-plugins           Disables plugins.
      --no-cache             Disables Poetry source caches.
  -P, --project=PROJECT      Specify another path as the project root. All command-line arguments will be resolved relative to the current working directory.
  -C, --directory=DIRECTORY  The working directory for the Poetry command (defaults to the current working directory). All command-line arguments will be resolved relative to the given directory.
  -v|vv|vvv, --verbose       Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug.

Help:
  This command allows you to edit the poetry config settings and repositories.

  To add a repository:

      poetry config repositories.foo https://bar.com/simple/

  To remove a repository (repo is a short alias for repositories):

      poetry config --unset repo.foo
```

### `config --list` 整体配置

在 CMD 控制台输入 `poetry config --list` 指令后，会输出 Poetry 的**完整配置列表**，它控制着 Poetry 的几乎所有行为：

```sh
$poetry config --list

cache-dir = "C:\\Users\\win\\AppData\\Local\\pypoetry\\Cache"
data-dir = "C:\\Users\\win\\AppData\\Roaming\\pypoetry"
installer.max-workers = null
installer.no-binary = null
installer.only-binary = null
installer.parallel = true
installer.re-resolve = false
keyring.enabled = true
python.installation-dir = "{data-dir}\\python"  # C:\Users\win\AppData\Roaming\pypoetry\python
requests.max-retries = 0
solver.lazy-wheel = true
solver.min-release-age = 0
solver.min-release-age-exclude = null
solver.min-release-age-exclude-source = null
system-git-client = false
virtualenvs.create = true
virtualenvs.in-project = true
virtualenvs.options.always-copy = false
virtualenvs.options.no-pip = false
virtualenvs.options.system-site-packages = false
virtualenvs.path = "{cache-dir}\\virtualenvs"  # C:\Users\win\AppData\Local\pypoetry\Cache\virtualenvs
virtualenvs.prompt = "{project_name}-py{python_version}"
virtualenvs.use-poetry-python = false
```

#### 修改配置

```sh
$poetry config <配置项> <值>
```

#### 配置说明

##### 1. 基础路径（存储位置）

- **`cache-dir`**：**缓存目录** `C:\Users\win\AppData\Local\pypoetry\Cache`。

  ​	存放**下载的包文件（wheel 文件）**和**虚拟环境**（如果**未设置项目内虚拟环境**）。

- **`data-dir`**：**数据目录** ``C:\Users\win\AppData\Roaming\pypoetry`。

  ​	存放 Poetry **自身安装的元数据、插件**等。

##### 2. 安装器行为（`installer.*`）

控制 **`poetry install` 安装依赖包** 的执行过程：

- **`installer.parallel`**：`true`，**开启并行下载和安装**，可以大幅加快依赖安装速度。

- **`installer.max-workers`**：`null`，**并行工作的最大线程数**。`null` 表示使用 Poetry 的默认值（通常是 CPU 核心数）。

- **`installer.no-binary` / `installer.only-binary`**：均为 `null`。

  ​	这两个字段用于指定哪些包**不使用**预编译的 wheel 文件（从源码构建），或**只使用** wheel 文件。留空表示自动选择最优方式。

- **`installer.re-resolve`**：`false`，**在安装时是否强制重新解析依赖**。

  ​	设为 `true` 会在每次安装时重新计算依赖树（较慢），通常用于调试。

##### 3. 密钥环与网络（`keyring.enabled` & `requests.max-retries`）

- **`keyring.enabled`**：`true`，启用系统的密钥环（如 Windows 凭据管理器）来存储私有仓库的密码或令牌，避免明文输入。

- **`requests.max-retries`**：`0`，网络请求失败时的重试次数。`0` 表示不重试，一次失败即报错（网络不稳定时可以调高）。

  > 如果在公司网络环境或国内连接 PyPI 时偶尔超时，建议将其改为 `3` 或 `5`，避免因瞬间网络波动导致安装失败。

  ```sh
  $poetry config requests.max-retries 3
  ```

##### 4. 依赖解析器（`solver.*`）

控制 **`poetry lock` 解析依赖树**时的策略：

- **`solver.lazy-wheel`**：`true`，懒加载 wheel。解析时不急于下载所有 wheel 元数据，可以提高解析速度。
- **`solver.min-release-age`**：`0`，最小发布时长（秒）。设为 `0` 表示不缓存 PyPI 的包元数据，每次都获取最新信息。
- **`solver.min-release-age-exclude` / ...`-source`**：均为 `null`，这是较新的配置，用于排除特定包不受 `min-release-age` 限制，避免因缓存问题导致解析失败。

##### 5. Python 与 Git

- **`python.installation-dir`**：指定 **Python 安装目录的路径**。

  > 这里使用了 `{data-dir}` 变量，指向 `C:\Users\win\AppData\Roaming\pypoetry\python`。
  >
  > 主要用于 Poetry 管理 Python 版本时（需配合插件）。*代替 pyenv*
  >
  > <img src="media/pypoetry Python 安装版本目录.png" style="zoom: 67%;" />

- **`system-git-client`**：`false`

  > 默认使用 Poetry 内置的 Git 客户端，而非系统安装的 Git。

##### 6. 虚拟环境（`virtualenvs.*`）—— 最常用的配置

这是日常开发影响最大的一组配置：

- **`virtualenvs.create`**：`true`

  > 如果虚拟环境不存在，自动创建。

- **`virtualenvs.in-project`**：`true` **（重要）**！

  > 表示**虚拟环境**创建在**项目根目录下**的 **`.venv` 文件夹中**。这样方便 IDE 识别，也便于删除项目时一并清理。

- **`virtualenvs.options.always-copy`**：`false`。

  > 默认使用符号链接（硬链接）链接基础 Python 库，节省磁盘空间。
  >
  > 改为 `true` 会复制一份，占用更多空间但更独立。

- **`virtualenvs.options.no-pip`**：`false`

  > 在虚拟环境中安装 `pip`（通常保持 false）。

- **`virtualenvs.options.system-site-packages`**：`false`

  > 虚拟环境不继承系统的 Python 包，保持环境隔离（推荐）。

- **`virtualenvs.path`**：虚拟环境的**全局**存储位置。

  > 但由于上面的 `in-project` 是 `true`，这个路径会被**忽略**，实际环境会放在项目目录下。

- **`virtualenvs.prompt`**：虚拟环境激活后命令行前缀的格式。

  > `{project_name}-py{python_version}` 会显示为 `项目名-py3.11` 之类的样式。

- **`virtualenvs.use-poetry-python`**：`false`

  > 不强制使用 Poetry 自身运行时使用的 Python 版本，而是**使用系统找到的 Python 版本**。

### 虚拟环境相关

#### 环境目录存放位置

默认情况下，Poetry 会将每个项目 `init` 初始化之后的虚拟环境都统一放置在：

```css
C:\Users\<你的用户名>\AppData\Local\pypoetry\Cache\virtualenvs
```

进入这个目录后，会看到类似 `my-project-4Z-xR9_o-py3.11` 这样命名的文件夹，每一个文件夹就对应着电脑上的一个 Poetry 项目，但这样非常不直观，且难以管理，最佳建议是**在每个项目的根目录存放一个虚拟环境**。

##### 修改存放位置

> [!NOTE]
>
> 提示：Poetry 安装完成后，建议运行 **`poetry config virtualenvs.in-project true`**。这样它**会像 `node_modules` 一样，把虚拟环境直接建在项目根目录下的 `.venv` 文件夹里**，配合 VS Code 或 Cursor 非常直观。

```sh
$poetry config virtualenvs.in-project true
```

运行这个命令后，当**再次在项目里执行 `poetry install` 或 `poetry run`** 时，Poetry 就会像前端的 `node_modules` 一样，**直接在当前项目根目录下创建一个名为 `.venv` 的隐藏文件夹**，把所有的虚拟环境文件放进去。

## 初始化项目

### `new` 创建一个新项目

核心作用：**创建一个项目文件夹**，同时**自动生成标准项目结构**。

```sh
$poetry new <project-name>
```

> **`poetry new`** 命令会**在生产的项目文件夹**中**自动创建**：
>
> * **`src` 源代码目录、`test` 测试文件目录、`pyproject.toml` 项目配置文件、`README.md` 说明文件**。
>
> > [!IMPORTANT]
> >
> > ​	如果想**自定义项目结构以及 `pyproject.toml` 项目配置文件**，可以先使用 **`poetry init` 创建一个 `pyproject.toml` 文件**，并**按照多轮对话进行配置**。

![](media/poetry new 创建新项目.png)

### `env` 创建虚拟环境

```sh
$poetry env use python
```

​	核心作用：在**当前项目根目录下创建一个 `.venv\` 虚拟环境目录**，所有 **`poetry add` 安装的包都会放在 `.venv` 目录下**（与 `python -m venv` 一致）。

- **虚拟环境命名**默认为 **`poetry-{项目名}-{Python 版本号}`**

> 注：前提是**已经配置好 `poetry config virtualenvs.in-project true` 了。**

#### `use` Python 版本选择

**`$poetry env use <Python 版本>` 说明**：

- **`<Python 版本>`**：表示**使用当前 CMD 命令行下激活的 Python 解释器创建虚拟环境**。

  默认是 **`python`（全局解释器）**，也可以是 `python3`、`python3.8`、`3.13`... 只要**确保能在环境变量中找到**即可

```sh
$poetry env use python # 选择 Python 最新版本

$poetry env use 3.14 # 选择指定版本
```

#### `info` 查看虚拟环境信息

核心作用：**查看当前项目下的 `.venv` 虚拟环境信息**。

```sh
$poetry env info

Virtualenv
Python:         3.14.4
Implementation: CPython
Path:           C:\Users\win\Desktop\Test\Python\project_demo\.venv
Executable:     C:\Users\win\Desktop\Test\Python\project_demo\.venv\Scripts\python.exe
Valid:          True

Base
Platform:   win32
OS:         nt
Python:     3.14.4
Path:       C:\Users\win\.pyenv\pyenv-win\versions\3.14.4
Executable: C:\Users\win\.pyenv\pyenv-win\versions\3.14.4\python.exe
```

#### `list` 所有虚拟环境

核心作用：**列出当前项目下 Poetry 创建的所有虚拟环境**。

```sh
$poetry env list

.venv (Activated)
```

#### `remove` 删除

核心作用：直接**删除当前项目中的 `.venv/` 虚拟环境**。

```sh
$poetry env remove python3.14
```

### `init` 自定义项目配置文件（可选）

*类似于 npm --init*

核心作用：在**当前新项目根目录**下**自定义创建一个 `pyproject.poml` 项目配置文件**，可通过**多轮对话来选择性编写配置文件内容**。

```sh
$poetry init
```

#### 对话引导配置过程

> 注：前提是**项目中没有 `pyproject.toml` 项目配置文件**。
>
> 如果是 `poetry new` 指令生成的，要想**自定义手动编写**，也可以**删除**它，使用 **`poetry init` 来引导配置**，看需求而定

- 注：在以下多轮对话过程中，**直接按下 `Enter` 代表 `yes` （使用默认配置，即左边的 `[xxx]`）**

```sh
$poetry init

This command will guide you through creating your pyproject.toml config.

Package name [poetry_demo1]: # 项目文件夹名
Version [0.1.0]: # 项目版本号
Description []: # 项目描述
Author [huang <1046129660@qq.com>, n to skip]: # 作者信息（引用本地的 Git 账户信息）
License []: # 开源许可证（MIT、Apache-2.0、GPL-3.0）
Compatible Python versions [>=3.14]: # Python版本要求
Would you like to define your main dependencies interactively? (yes/no) [yes] 
# 是否通过互动方式定义生产环境依赖关系

Would you like to define your development dependencies interactively? (yes/no) [yes]
# 是否通过互动方式定义开发环境依赖关系

Do you confirm generation? (yes/no) [yes]
# 最后确认生成即可。
```

> **关于 `License`：**
>
> 简单来说，它是一份**法律法律声明**，告诉别人：**“你可以如何使用、修改和分发我的代码。”**
>
> - **如果是个人练手/自学项目**：直接不填，或者顺手写个 `"MIT"` 即可
> - **如果是公司商业项目**：直接留空，或者写 `"Proprietary"`（专有/私有），**千万不要误写成 MIT**，否则**在法律上等于把代码白送给公众了**

#### `pyproject.toml` 项目配置文件

*类似于 npm 的 package.json*

##### 基本配置内容说明

```toml
[project] # 项目信息
name = "poetry-demo1" # 项目名称
version = "0.1.0" # 版本号
description = "" # 项目描述
authors = [ # 作者信息 （引用本地的 Git 账户信息）
    {name = "da",email = "ddd@qq.com"}
]
license = "MIT"  # 开源许可证
readme = "README.md" # 项目说明文件
requires-python = ">=3.14" # Python版本要求
dependencies = [ # 生产环境项目依赖
	"fastapi (>=0.139.0,<0.140.0)"
]

[dependency-groups] # 其他分组依赖
dev = [ # 开发环境项目依赖
    "pytest (>=9.1.1,<10.0.0)"
]
test = [ # 测试环境项目依赖
    "sqlalchemy (>=2.0.51,<3.0.0)"
]

[tool.poetry] # Poetry配置
packages = [{include = "poetry_demo1", from = "src"}] # 项目包路径


[build-system] # 构建系统配置
requires = ["poetry-core>=2.0.0,<3.0.0"] # 构建系统依赖
build-backend = "poetry.core.masonry.api" # 构建后端
```

> 💡 **多人协作提效：** 当把项目分享给同事或部署到 Docker 容器时，对方只需要**在根目录下执行 `poetry install`**，Poetry 就会**自动读取 `pyproject.toml` 和 `poetry.lock`**，**一键还原出完全一模一样的开发环境**。

### 项目运行/退出

#### 激活并进入虚拟环境

在 Poetry 2.0+ 版本中，提供了 2 种方式激活并进入虚拟环境中：

> 在虚拟环境中，可以依旧使用 `pip` 指令，但不推荐。

##### `env activate` 输出路径（新版本）

核心作用：**只把激活脚本的绝对路径打印了出来**，需要**手动去执行它**，或者配合系统的 `eval` 来使用。（❌️不推荐，太麻烦）

```sh
$poetry env activate	# 打印 venv 激活脚本的绝对路径
"C:\Users\win\Desktop\Test\Python\poetry_demo1\.venv\Scripts\activate.bat"

PS C:\...>"C:\Users\win\Desktop\Test\Python\poetry_demo1\.venv\Scripts\activate.bat" # 再次执行

(poetry-demo1-py3.14) C:\Users\win\Desktop\Test\Python\poetry_demo1> # 进入虚拟环境中
```

##### `shell` 一键激活（旧版本✅️推荐）

> 在  Poetry **2.0.0 或更高版本** 中，**以前常用的 `poetry shell` 命令已经被默认移除了**，并且把它作为一个**插件**存在。

> [!IMPORTANT]
>
> `env activate` 新命令在 Windows 下需要手动执行路径，体验不好，**强烈建议直接把老命令的 `shell` 插件装上**。
>
> ```sh
> $poetry self add poetry-plugin-shell
> ```

```sh
$poetry shell
```

核心作用：在**当前项目根目录下运行 `poetry shell` 会激活并进入 `.venv` 虚拟环境中（退出输入 `exit`）**。

```sh
Spawning shell within C:\Users\win\Desktop\Test\Python\poetry_demo1\.venv

(poetry-demo1-py3.14) C:\Users\win\Desktop\Test\Python\poetry_demo1> # 进入虚拟环境中

(poetry-demo1-py3.14) C:\Users\win\Desktop\Test\Python\poetry_demo1> exit # 退出虚拟环境
```

> **和以前有什么区别？**
>
> - 以前的 `poetry shell` 会直接强行“套”一层新的终端 Shell（有时候会搞乱终端的配置或快捷键）。
> - 现在的 `poetry env activate` 则更加轻量，但麻烦，它会根据你当前使用的 Shell（如 PowerShell、CMD 或 Git Bash），输出一段标准的激活脚本，并安全地把当前终端切换到虚拟环境中。

#### `run [...]` 运行某个指令

> **单次执行：** 用虚拟环境运行某条脚本

核心作用：**使用当前的虚拟环境执行**一个**可以执行的命令**（比如 **`python`、`pytest`** 或在 **`pyproject.toml` 里配置的脚本快捷键**）

```sh
$poetry run [python | pytest | ...] <文件 | 运行指令>
```

##### `python xxx.py` 仅运行某个文件

*类似于 node xxx.js*

核心作用：如果**只是想运行项目里的某一个 Python 脚本**，其实**完全不需要**先去激活环境，**直接 `poetry run ...py` 即可**。

核心原理：**`poetry run` 会自动用虚拟环境里的 Python 解释器去执行 `.py` 文件代码，执行完就退出**，非常干净利落。

```sh
$poetry run python <xxx.py 文件>

# 类似于在 venv 虚拟环境中，python xxx.py 文件
```

## 依赖项管理

| **场景**             | **命令**               | **关键参数**             |
| -------------------- | ---------------------- | ------------------------ |
| **装新包**           | `poetry add <包名>`    | `--group dev` (开发用)   |
| **删旧包**           | `poetry remove <包名>` | `-G dev`                 |
| **拉代码后恢复环境** | `poetry install`       | `--only main` (生产环境) |
| **环境彻底洗牌**     | `poetry sync`          | 保持环境绝对纯净         |
| **查依赖冲突**       | `poetry show --tree`   | 树状图展示               |

在 Poetry 中，依赖项管理（添加、删除、更新、查看）有一套非常现代化且严谨的命令体系。

由于 Poetry 2.0 引入了**依赖分组（Dependency Groups）**的概念，管理**开发环境**和**生产环境**的依赖变得更加清晰。

### 相关配置文件

*类似于 npm 的 package.json*

#### `pyproject.toml` 项目配置文件

**不同的分组依赖会动态生成到 `pyproject.toml` 项目配置文件中的不同配置项中**：

```toml
dependencies = [ # 生产环境项目依赖
	"fastapi (>=0.139.0,<0.140.0)"
]

[dependency-groups] # 其他分组依赖
dev = [ # 开发环境项目依赖
    "pytest (>=9.1.1,<10.0.0)"
]
test = [ # 测试环境项目依赖
    "sqlalchemy (>=2.0.51,<3.0.0)"
]
```

#### `poetry.lock` 依赖树锁文件

*类似于 npm 的 package-lock.json*

##### 核心概念

​	当**第一次使用 `poetry add` 添加一个项目依赖项**时，会**在项目根目录下生成一个 `poetry.lock` 依赖树锁文件**；它其实就相当于 `pip` 的 `requirements.txt` 文件，**详细记录并锁定了所有安装的依赖项以及子依赖项信息。**

​	**`poetry.lock`** 是一个**依赖树锁定文件**，密密麻麻记录了**当前环境下几百个底层依赖包的绝对精确版本和安全校验码**。不用手动修改它，交给 Poetry 自动管理即可。

> **与 `puproject.toml` 的核心区别**：
>
> ​	`pyproject.toml` **只会生成顶层依赖项**，且兼顾着整个项目的测试指令、相关信息管理，而 `poetry.lock` 只是**对项目顶层依赖项所需依赖树的管理**。

```toml
# This file is automatically @generated by Poetry 2.4.1 and should not be changed by hand.

[[package]]
name = "annotated-doc"
version = "0.0.4"
description = "Document parameters, class attributes, return types, and variables inline, with Annotated."
optional = false
python-versions = ">=3.8"
groups = ["main"]
files = [
    {file = "annotated_doc-0.0.4-py3-none-any.whl", hash = "sha256:571ac1dc6991c450b25a9c2d84a3705e2ae7a53467b5d111c24fa8baabbed320"},
    {file = "annotated_doc-0.0.4.tar.gz", hash = "sha256:fbcda96e87e9c92ad167c2e53839e57503ecfda18804ea28102353485033faa4"},
]

....
```

###### 为什么一定要有 `poetry.lock`？

在传统的 `pip` 时代，我们经常在 `requirements.txt` 里写诸如 `requests>=2.28.0` 这样的模糊范围。 这会带来一个致命问题：

> 你今天在电脑上安装，拉下来的是 `2.28.1`，测试一切正常。 一个月后，你的同事拉取代码执行安装，此时 `requests` 官方发布了 `2.35.0`，他的电脑就会自动下载 `2.35.0`。如果这个新版本正好破坏了某个底层不兼容的功能，他的程序就会直接崩溃。 **结果**：“代码在我的电脑上明明是好的，为什么到你那里就跑不起来了？”
>
> 所以，`poetry.lock` 就是为了**锁定项目当前所需依赖项的版本控制信息**，解决**在项目迁移、升级，重装依赖时不会因版本不一致所导致的版本冲突问题**。

###### 它里面记录了什么？

当你执行 **`poetry add`** 或第一次执行 **`poetry install`** 时，Poetry 会启动它强大的**依赖冲突解析引擎**，干两件大事：

1. **深度剥离依赖树**：比如你安装了 `fastpi`，它会顺藤摸瓜，把 FastAPI 依赖的 `pydantic`、`starlette`，以及这些底层库各自依赖的更底层的包全部计算出来。
2. **锁定精确版本与哈希（Hash）**：它会把当时下载的每一个底层包的绝对精确版本号（例如 `2.10.4`）**和**文件哈希值（校验码）死死写入 `poetry.lock`。

###### 底层执行顺序

当**使用 `poetry add` 指令**时，`poetry` 在**底层**会自动完成如下三件事：

1. **更新 `pyproject.toml` 项目配置文件**
2. **依照 `pyproject.toml` 项目配置文件的内容，更新 `poetry.lock` 文件**（生成相关子依赖项信息）
3. **依照 `poetry.lock` 文件的内容，更新虚拟环境**（`.venv\Lib\site-packages` 内安装的依赖项，相当于 `node_modules/`）

由此可见，**`poetry.lock` 的内容是取决于 `pyproject.toml` 的**，但两者并**不会自己联动**，一定要**基于某些特定的指令**（`add`、`remove`、`update`...）才能进行**同步更新**。

#### 三者的核心分工职责

| **概念 / 文件 / 目录**        | **Python (Poetry) 职责**                                     | **前端 (npm / yarn) 对应物**      |
| ----------------------------- | ------------------------------------------------------------ | --------------------------------- |
| **`pyproject.toml`**          | **项目配置清单**：声明项目元数据及依赖的**模糊/范围版本**    | `package.json`                    |
| **`poetry.lock`**             | **依赖锁定文件**：锁死当前环境下所有第三方库的**绝对精确版本和哈希值** | `package-lock.json` / `yarn.lock` |
| **`.venv\Lib\site-packages`** | **物理源码目录**：所有下载、解压后的第三方库源代码和二进制实体真实存放地 | `node_modules/`                   |

### `add` 添加依赖项

> [!IMPORTANT]
>
> 使用 **`poetry add`** 时，Poetry 会**自动解析依赖冲突、下载安装包**、将其**写入 `pyproject.toml` 并锁定到 `poetry.lock` 中**。

#### 基本写法（生产环境）

有以下 几种 写法：

- **基础写法（生产环境依赖）**：

  ```sh
  $poetry add <包名>
  ```

- **特定版本的依赖**：

  ```sh
  $poetry add requests@^2.31.0  # 允许 2.31.0 <= 版本 < 3.0.0 (最推荐的波浪号/插入号写法)
  $poetry add "requests>=2.28,<3.0" # 传统区间写法
  ```

#### `--group` 添加到特定分组（开发、测试）

默认情况下，**`poetry add` 会将追加一个生产环境的依赖项**，若想特别**指定**为**开发、测试环境**的**依赖项**，可使用 **`--group` 参数**。

```sh
$poetry add --group [dev | test | docs] <包名>

$poetry add --G [dev | test | docs] <包名> # -G：--group 的简写形式


# dev 开发环境分组
# test 测试环境分组
# docs 文档生成分组
```

### `remove` 卸载依赖

核心作用：从项目中**卸载一个依赖项**，并**同步清理 `pyproject.toml` 和 `poetry.lock`。**

```sh
$poetry remove <包名> # 卸载一个生产环境的依赖包

$poetry remove [--group | -G] dev <包名> # 卸载一个开发环境（dev 分组）的依赖包
```

> [!NOTE]
>
> ​	**卸载依赖解析**：与 **`pip uninstall` 只会卸载所指定依赖包**不同，**`poetry remove`** 会采用**依赖解析**功能，**将依赖项连同其子依赖项也一并卸载**，达到最大程度的干净、清爽。

### `update` 手动更新依赖

如果**手动修改了 `pyproject.toml` 里的版本号**，或者**想尝试把项目里所有的包都升级到允许范围内的最新版**，可以运行：

```sh
$poetry update # 全部更新

$poetry update <依赖项> # 更新指定依赖项
```

这个命令会重新计算整个依赖树，并**刷新** `poetry.lock` 文件。

### `install` 安装依赖树、恢复环境

当**协同开发**，或者在服务器上部署项目时，通常需要**根据已有的 `pyproject.toml`、`poetry.lock` 配置文件恢复环境**。

> 换句话说，在**拉取一个项目代码到本地**时，不会有实际的依赖包在本地，所以**需要通过 `poetry install` 指令根据项目中的 `pyproject.toml` 和 `poetry.lock` 一次性安装全部依赖项，以此恢复本地项目环境（`.venv/Lib/site-packages/`）**。
>
> - 类似于 `npm install` 会根据 `package.json` 和 `package-lock.json` 文件，安装生成 `node_modules/` 目录一样

#### 全部安装（默认）

```sh
$poetry install
```

> **💡 机制说明**：如果项目里**存在 `poetry.lock`，**该命令会**严格**按照 lock 文件里的版本安装，**保证环境绝对一致**；如果**没有 lock 文件**，它会**读取 `pyproject.toml` 并自动生成一个新的 lock 文件**。

#### 仅安装生产包

默认情况下，**`poetry install` 会安装全部依赖项包**，但是**部署到生产服务器或 Docker 容器**时，为了**缩减镜像体积**，通常**屏蔽开发、测试环境的依赖项包**。

```sh
$poetry install --only main        # 只安装生产环境必需的包
$poetry install --without dev      # 安装除了 dev 分组之外的所有包
```

### `sync` 强制同步 lock 文件

核心概念：

​	默认情况下，**`poetry install` 指令在安装过程中会采取 “依赖解析” 机制**，**将依赖项包可能缺失的子依赖项也一并安装到本地虚拟环境目录 `.venv/Lib/site-packages` 中（查漏补缺）**。

​	而 **`poetry sync`** 会**强行**让你的**虚拟环境与 `poetry.lock` 依赖树锁文件** 保持**绝对同步**。如果虚拟环境里**残留了手动用 `pip` 安装的杂七杂八的包**，`poetry sync` 会直接把它们**全部删掉**，非常适合**环境清理**。

```sh
$poetry sync
```

### `show` 查看与检查

核心作用：**查看当前项目中所安装的依赖包**。

```sh
$poetry show
```

列出详细清单：
```bash
PS C:\Users\win\Desktop\Test\Python\poetry_demo1> poetry show

annotated-doc     0.0.4   Document parameters, class attributes, return types, and variables inline, with Annotated.
annotated-types   0.7.0   Reusable constraint types to use with typing.Annotated
anyio             4.14.2  High-level concurrency and networking framework on top of asyncio or Trio
colorama          0.4.6   Cross-platform colored terminal text.
fastapi           0.139.0 FastAPI framework, high performance, easy to learn, fast to code, ready for production
greenlet          3.5.3   Lightweight in-process concurrent programming
idna              3.18    Internationalized Domain Names in Applications (IDNA)
```

#### `--tree` 以“树状图”查看依赖关系

核心作用：这个命令会**清晰地展现“谁依赖了谁”**，当**发生版本冲突时，一眼就能看出是哪个底层库在打架**。

```sh
$poetry show --tree
```

示例：

```mathematica
PS C:\Users\win\Desktop\Test\Python\poetry_demo1> poetry show --tree
fastapi 0.139.0 FastAPI framework, high performance, easy to learn, fast to code, ready for production
├── annotated-doc >=0.0.2
├── pydantic >=2.9.0
│   ├── annotated-types >=0.6.0
│   ├── pydantic-core 2.46.4
│   │   └── typing-extensions >=4.14.1
│   ├── typing-extensions >=4.14.1
│   └── typing-inspection >=0.4.2
│       └── typing-extensions >=4.12.0
├── starlette >=0.46.0
│   └── anyio >=3.6.2,<5
│       └── idna >=2.8
├── typing-extensions >=4.8.0
└── typing-inspection >=0.4.2
    └── typing-extensions >=4.12.0
```

##### `[x] --tree` 查看指定依赖

核心要点：**查看指定依赖的树状图结构**。

```sh
$poetry show <指定依赖> --tree
```

示例：

```q
PS C:\Users\win\Desktop\Test\Python\poetry_demo1> poetry show fastapi --tree
fastapi 0.139.0 FastAPI framework, high performance, easy to learn, fast to code, ready for production
├── annotated-doc >=0.0.2
├── pydantic >=2.9.0
│   ├── annotated-types >=0.6.0
│   ├── pydantic-core 2.46.4
│   │   └── typing-extensions >=4.14.1
│   ├── typing-extensions >=4.14.1
│   └── typing-inspection >=0.4.2
│       └── typing-extensions >=4.12.0
├── starlette >=0.46.0
│   └── anyio >=3.6.2,<5
│       └── idna >=2.8
├── typing-extensions >=4.8.0
└── typing-inspection >=0.4.2
    └── typing-extensions >=4.12.0
```

#### `--outdated` 查看可升级包

核心作用：**查看项目中有哪些包可以升级**。

```sh
$poetry show --outdated

pydantic-core 2.46.4 2.47.0 Core functionality for Pydantic validation and serialization
```

## `export` 导出依赖文件（项目部署）

### `export -f requirements.txt` 导出

```sh
$poetry export -f requirements.txt -o requirements.txt --without-hashes
```

核心作用：将 Poetry 维护的现代依赖树（来自 `pyproject.toml` 和 `poetry.lock`），**“降级扁平化”导出为传统 Python 社区最通用的 `requirements.txt` 文件**，并且去掉安全哈希校验码。

#### 参数拆解

- **`poetry export`**：Poetry 的导出命令

  > （注：在 Poetry 2.0+ 中，导出功能已被移出核心库，成为了官方官方标准插件 `poetry-plugin-export`。如果运行时提示命令不存在，需要**先执行 `poetry self add poetry-plugin-export` 安装插件**）。

- **`-f requirements.txt`**：指定导出的格式（Format）为 `requirements.txt`。

- **`-o requirements.txt`**：指定输出（Output）到名为 `requirements.txt` 的文件中。

- **`--without-hashes`**：**核心参数。** 默认情况下，Poetry 为了安全会把每个包的哈希校验码（长长的一串字符）一并导出。加上这个参数后，导出的文件里就**只有干净的 `包名==版本号`**，类似于传统手动维护的格式。

#### 核心应用场景

虽然 Poetry 很好用，但 Python 很多老旧的基础设施和特定云厂商**只认 `requirements.txt`**。

这个命令就是为了给它们“喂数据”的：

##### 1. 部署到特定云厂商（PAAS / Serverless）

许多**云函数、Serverless 平台**（如 AWS Lambda, Google Cloud Functions）或**传统的轻量云托管平台，**在部署 Python 项目时，其**底层的自动化流水线只认识 `requirements.txt`**。它们会**在部署时自动执行 `pip install -r requirements.txt`。**

##### 2. 构建轻量级的 Docker 镜像

在**编写 `Dockerfile` 时**，如果你**不想在容器里额外安装一个笨重的 Poetry 工具，**你可以：

1. 在本地或 CI/CD 中通过该命令生成 `requirements.txt`。

2. 在 Dockerfile 中直接：

   ```Dockerfile
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   ```

这能有效保持 Docker 镜像的轻量和纯净。

##### 3. 兼容不带 Poetry 环境的团队协作或传统运维

如果代码需要交付给只懂 `pip` 的传统运维，或者团队中有人不习惯使用 Poetry，可以导出这份极其干净的 `requirements.txt` 扔给他们，他们直接用 `pip install` 就能一键同步你的环境。

#### 导出开发、测试等分组依赖

由于开发过程中（比如结合 FastAPI 或 AI 项目时）会把 `pytest` 等工具分到 `dev` 组，默认的 `poetry export` **只会导出生产环境的依赖**（等同于 `--only main`）。

- 如果想把**开发测试依赖也一起导出**，需要加上 **`--with` 组参数**：

  ```sh
  $poetry export -f requirements.txt -o requirements.txt --without-hashes --with dev
  ```

- 如果只想导出**某一个特定分组**的依赖，需要加上 **`--only` 参数**：

  ```sh
  $poetry export -f requirements.txt -o requirements.txt --without-hashes --only dev
  ```


## 配合 `pyenv` 完成版本管理

在传统的设计中，Poetry 并不像 `pyenv` 或 `uv` 那样能够**自动下载并安装**各种版本的 Python。

Poetry 本身是一个“被动”的版本管理器。

核心逻辑：（通过系统或 `pyenv`）提供一个 Python 解释器，Poetry 去读取它并锁定到当前项目中。

### `poetry env use <version>` 显式指定版本

假设电脑里应该通过 `pyenv-win` 提前安装好了 `3.13` 和 `3.14` 版本。

在项目根目录下，执行以下命令：

- 指定 Python 版本（依赖系统环境变量或 `pyenv`）：

  > 如果已经把 Python 加到了环境变量，或者使用了 `pyenv`，可以直接给 Poetry 传版本号

  ```sh
  $$poetry env use 3.13
  ```

  Poetry 会在系统里自动搜寻名为 `python3.13` 的可执行文件，并基于它为当前项目创建/重置虚拟环境。

- 指定绝对路径：

  ```sh
  $poetry env use C:\Users\win\.pyenv\pyenv-win\versions\3.13.1\python.exe
  ```

  执行后，Poetry 会立刻切换并生成对应的虚拟环境。

### 在 `pyproject.toml` 中配置兼容范围

Poetry 会严格检查当前的 Python 版本是否符合项目配置。

在项目中的 `pyproject.toml` 文件中，有一段特殊的配置定义了项目支持的 Python 版本：

```toml
[tool.poetry.dependencies]
python = "^3.14"  # 表示该项目支持 >=3.14 且 <4.0 的 Python 版本
```

### Poetry + pyenv 的标准工作流

在 `uv` 出现之前，Python 社区最标准的版本管理组合就是 **Poetry + pyenv**。

在 Windows 上可以通过以下四步完美管理一个新项目：

1. **用 pyenv 下载需要的版本**：

```Bash
$pyenv install 3.13.1
```

2. **切换当前终端的全局/局部版本**：

```Bash
$pyenv local 3.13.1
```

3. **让 Poetry 绑定该版本并初始化环境**：

```Bash
$poetry env use 3.13.1
```

4. **安装依赖**：

```Bash
$poetry install
```

