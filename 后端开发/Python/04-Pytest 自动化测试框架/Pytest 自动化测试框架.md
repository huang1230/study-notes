# 什么是软件测试？

软件测试本质上就是**功能代码的 “质检员”**，是开发代码正确无误地上线生产环境之前的一道**重要安全屏障**。

在构建项目业务功能代码的过程中，经常会出现写完核心功能代码之后，点击运行，结果出现一堆意料之外的**边界错误情况**；

> **“边界”是测试的灵魂**：
>
> ​	在代码世界里，**Bug 最喜欢藏在边界上**。不管是前端的 UI 渲染，还是后端的逻辑处理，90% 的崩溃和逻辑漏洞都发生在线性区间的“端点”上。

软件测试，就是**为了在用户发现这些边界意外错误之前，把隐藏的 Bug 统统揪出来并将其一一覆盖修复**

简而言之，软件测试本质上是**对代码的一些不确定的功能边界进行不断地测试**，**提前预知意外发生的边界情况，并将其处理好，以此提高项目健壮性、能安全稳定地运行。**

> **“提前预知意外情况”** 在专业测试里通常被称为 **异常测试 / 负面测试（Negative Testing）**。
>
> 一个优秀的测试或开发者，写代码和测代码时一定不会只考虑“正常流程（Happy Path）”，而是会疯狂脑补各种“意外边界”：
>
> - **用户的迷惑行为：** 在数字输入框里复制粘贴了一段 Emoji；在表单提交按钮上疯狂连击 50 次（连击边界）。
> - **网络与环境的极端状态：** 接口请求到一半突然断网了；网络延迟高达 10 秒；用户在极端弱网（2G 状态）下不断刷新页面。
> - **数据结构的极限：** 传了一个超大的 JSON 导致内存溢出；或者传了一个 `null`、`undefined` 或空数组 `[]`，代码有没有做好兜底（防崩溃处理）？
> - ...

## 核心目的

**软件测试（SoftWare Testing）**就是通过人工或自动化的手段，来运行和评估一个系统的过程。

核心目的：

- **确定系统是否满足了预期的需求**（有没有做好该做的事）
- **发现实际结果与预期结果之间的差异**（找出缺陷/Bug）

很多人觉得测试就是“找茬”，但从工程的角度来看，测试是为了**控制风险、保障质量**。完善的测试能在重构代码或者上线新功能时充满底气，不用担心“改了一个 Bug，崩了三个功能”。

## 核心概念

### 1. 按“是否关心内部实现”分类

- **黑盒测试（Black-box Testing）：**

  ​	测试人员**完全不看代码内部的逻辑结构**，只把程序当成一个黑盒子。

  ​	单纯通过**输入数据**，观察**输出结果**是否符合预期。这通常是业务测试、功能测试的核心方法。

- **白盒测试（White-box Testing）：** 

  ​	**深入到代码内部**，去**测试**内部的**逻辑、分支、循环和接口**。开发者自己写的 **单元测试（Unit Test）**就是**典型的白盒测试**。

- **灰盒测试（Gray-box Testing）：** 

  ​	**介于两者之间**，既**关注输入输出**，也**适当关注内部的代码实现**（比如接口测试，既要看传参和返回值，也要关注数据库的变动）。

### 2. 按“测试的颗粒度（阶段）”分类

著名的 **测试金字塔（Testing Pyramid）** 模型，**颗粒度由下往上逐渐细分**：

- ⌚️**单元测试（Unit Test）：** **颗粒度最小的测试**。

  ​	针对代码中的**最小可测试单元**（如一个**函数**、一个**组件**或一个**类**）进行验证。它的执行速度最快，成本最低。

  ​	通常由**开发者自行编写**（比如 Python 的 **Pytest 自动化测试框架**）

- 📃**集成测试（Integration Test）**：

  ​	当**多个模块或组件组合在一起**时，**测试**它们之间的**“接口交互”是否正常**。

  ​	比如测试前端组件能否正确调用后端 API 并渲染数据。

- 🏠**端到端测试（E2E / End-to-End Test）**：

  ​	**模拟**真实用户在浏览器或应用上的**完整操作路径**。

  ​	比如：打开网页 → 登录账号 → 把商品加入购物车 → 下单支付。它最接近真实用户体验，但维护成本最高。

## 核心过程

​	真实的工程测试并不是等代码全部写完后盲目地去点点点，它是一个非常严谨的**生命周期（STLC - Software Testing Life Cycle）**。

通常包含以下五个**核心阶段**：

### 1. 需求分析与测试计划

在项目刚启动、甚至代码还没开始写的时候，测试就已经介入了。

- **做什么：** 

  ​	仔细阅读产品经理的需求文档（PRD），理解系统要实现什么功能，并制定测试计划（明确测试范围、测试环境、人力分配和时间节点）。

### 2. 测试设计（编写测试用例）

这是测试人员的“核心技术活”。

- **什么是测试用例（Test Case）：** 

  ​	它是一份指导如何进行测试的文档，包含**测试背景、前置条件、输入数据、操作步骤和预期结果**。

- **举个例子：**

  ​	测试一个“手机号登录”功能，测试用例会包含：输入正确的手机号和验证码（成功）、输入格式错误的手机号（提示报错）、验证码过期（提示重新获取）等各种边界情况。

### 3. 测试执行

代码开发完成并部署到测试环境后，测试正式开始。

- **做什么：** 按照上一步写好的测试用例，逐条去操作和验证。如果是自动化测试，则是运行写好的自动化脚本（如 Playwright、Cypress 或 Python 的 pytest）。
- **提交 Bug：** 一旦实际结果和预期不符，就在项目管理工具（如 Jira、禅道）中提交 Bug 报告，详细记录复现步骤，指派给对应的开发人员修复。

### 4. 缺陷管理与回归测试

这是一个开发和测试不断打交道的循环过程。

- **修复与验证：** 开发修复了 Bug 后，测试需要重新验证该 Bug 是否真的解决。
- **回归测试（Regression Testing）：** **极其重要的一步！** 为了确保开发在修复 Bug A 的时候，没有不小心改坏原本正常的 Bug B 或功能 C，测试需要把相关的旧用例重新跑一遍。

### 5. 测试总结与结项

- **做什么：** 当所有的用例都跑完，严重 bug 都被修复并关闭后，测试负责人会出具一份《测试报告》。评估当前的软件质量是否达到了上线标准，达成共识后，项目才能正式发布上线。

# 为什么需要 Pytest？

​	如果每个软件开发人员都对自己的代码100%放心，那确实不需要测试。但现实是，代码只要一复杂，人类的脑力就无法掌控所有的逻辑漏洞。

​	在软件测试工程方面，相比于用最原始的 `print()` 或者人工手动去点点看，**Pytest 自动化单元测试框架能完美摆脱个人开发的核心痛点、极大提高团队的工程效率**。

> 核心要点：为了**用机器的确定性，来对抗人类写代码时的不确定性**。

​	从**个人的开发痛点**和**团队的工程效率**两个层面来看：

## 1. 摆脱痛苦的“人工回归测试” 🔄

假设写了一个拥有 50 个功能的电商系统。今天修改了其中“发票开具”的一个小 bug。

- **没有自动化测试**：为了确保这次修改**没有改坏别的地方**，必须手动去点击登录、添加购物车、下单、支付……把这 50 个功能全部肉眼点一遍。这叫**回归测试**。每次改代码都要点一遍，人会疯掉。
- **有了 Pytest**：你只需要在终端敲下 `pytest`。3 秒钟内，框架帮你把之前写好的 500 个验证用例全部跑完。哪怕你一不小心把“购物车”的逻辑碰坏了，Pytest 会立刻亮起红灯报警。

> **自动化测试的黄金法则：** 机器最擅长做重复的事，人类最擅长做创造性的事。

## 2. 代码的“安全气囊”和“防撞栅栏” 🛡️

在重构（优化、重写）大半年没有动过的陈旧代码时，如果没有测试，没人敢动，因为谁也不知道牵一发会动到哪个全身。

Pytest 就是整个项目工程代码的安全气囊：

- 可以放心大胆地精简代码、提升性能、升级依赖包
- 只要 Pytest 依然是**一片绿色（All Passed）**，你就拥有强大的底气：**我的业务逻辑没有变坏**
- 这种底气能让软件架构保持年轻，而不是随着时间推移变成谁都不敢碰的 “屎山” 代码

## 3. Pytest 独有的“降维打击”优势 🚀

Pytest 的核心优势：

1. **写起来毫无负担**：

   ​	如果写个测试比写业务代码还累，开发人员就会逃避。

   ​	Pytest 通过用最简单的 **`assert` 断言**就能**写完一个测试用例**，没有任何多余的八股文代码。

2. **精准的案发现场分析**：

   ​	当测试用例**失败**时，Pytest 还会把**那一行代码上下文的变量值、对比差异**（比如字符串哪里多了个空格、字典里少了哪个 Key）清清楚楚地**打印**出来。

   ​	甚至**不需要打断点调试，看一眼测试报告就知道 bug 在哪**。

3. **智能的分类管理（Markers）**：

   ​	可以**给测试用例贴标签**。

   ​	代码卡点要紧急上线？那就只跑 5 秒钟的 **`@pytest.mark.smoke`（冒烟测试）**；晚上服务器空闲？那就跑完需要 1 小时的**全量性能测试**。

## 4. 现代开发流程（CI/CD）的入场券 🎫

在现代互联网公司里，代码并不是在本地运行一下就直接发给用户的。

通常的流程是：

1. 开发写完代码，提交到 GitHub / GitLab
2. **自动化服务器**（如 **Jenkins、GitHub Actions**）**自动抓取代码**，**在后台自动运行 `pytest`**
3. 如果 Pytest 报错，代码**绝对不允许**合入主分支，更不允许上线
4. 只有 Pytest 全绿通过，代码才能自动部署到生产环境

Pytest 就是这个自动化流水线上的**全自动质检员**。

# 核心概念

Pytest 是目前 Python 社区最流行的一种**自动化单元测试框架（Unit Test）**。

> 它与 Python 自带的 `unittest` 测试框架类似，但**更简洁、高效、功能更加强大**。

## 单元测试 & 测试用例

> [!NOTE]
>
> **单元测试（Unit Test）** 和 **测试用例（Test Case）**是**自动化测试**的**核心基石**。
>
> 简单来说，**单元测试（Unit Test） 是“一种测试的方法”，而测试用例（Test Case）则是“具体执行的剧本”**。

### 什么是单元测试（Unit Test）？

**单元测试**是指对软件中的**最小可测试单元**进行检查和验证。

在 Python 中，这个“最小单元”通常指的就是一个**独立的函数**或**类中的一个方法**。

#### 💡核心特征：独立、快速、隔离

- **只测最小单元**：

  ​	比如写了一个电商系统，单元测试不会去测“用户从注册到下单的完整流程”，而是**只测其中一个孤立的逻辑**，比如 `calculate_discount(price, VIP_level)`（计算折扣函数）。

- **不依赖外部世界**：

  ​	真正的单元测试**绝对不能**连接真实的数据库、不能访问真实的网络接口、不能读取本地的大文件。所有**外部依赖**都要被**“隔离”**或**“模拟”（Mock）**。

- **速度极快**：

  ​	因为都在内存里运行，一个单元测试通常只需要几毫秒。一个项目里即使有几千个单元测试，也应该在几秒钟内全部跑完。

### 什么是测试用例（Test Case）？

**测试用例**是具体的、可执行的一个**最小测试单位**。

> 它是一套完整的“剧本”，明确规定了：**在什么背景下，输入什么数据，应该得到什么结果。**

在手写自动化测试时，**一个测试用例在 Pytest 里就对应一个以 `test_` 开头的函数。**

#### 一个标准的测试用例都包含什么？

不管是手动测试还是自动化测试，一个合格的测试用例都包含 4 个核心要素：

1. **测试前置条件（Context）**：**测试开始前的状态**（比如：系统里已经存在一个余额为 100 元的账户）
2. **测试输入（Inputs）**：**喂给代码的数据**（比如：调用取款函数，取款 20 元）
3. **测试步骤（Steps）**：**执行的操作**（在代码里就是**调用某个功能函数**）
4. **预期结果（Expected Output）**：**代码应该做出的正确反应**（比如：函数返回成功，且账户余额断言为 80 元）

### 💡核心总结

一个标准的单元测试用例代码如下：

```python
# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def is_adult(age):
    if age < 0:
        raise ValueError("年龄不能为负数")
    return age >= 18


# ==================== 以下是测试用例 ====================

# 测试用例 1：测试成年人的边界值
def test_is_adult_with_exact_18():
    # 输入: 18 -> 执行步骤: is_adult(18) -> 预期结果: True
    assert is_adult(18) is True 

# 测试用例 2：测试未成年人
def test_is_adult_with_child():
    # 输入: 17 -> 执行步骤: is_adult(17) -> 预期结果: False
    assert is_adult(17) is False

# 测试用例 3：测试异常边界（输入错误数据）
import pytest
def test_is_adult_with_negative_age():
    # 预期结果：代码应该主动抛出 ValueError 异常
    with pytest.raises(ValueError):
        is_adult(-1)
```

#### 🎯 概念总结与关系

- **单元测试** 是一种软件开发的**良好习惯和技术手段**（目标是确保每一个小零件都是完好的）
- **测试用例** 是实现单元测试的**具体抓手**（一个零件，得从正面、背面、侧面、甚至用锤子砸，写好多个不同的“用例”去全方位验证它）

> 通常，一个函数（单元）需要写 **3 到 5 个测试用例** 才能真正放心，包括：
>
> - ✅️ **1个正常输入的用例**
> - ⚠️ **2个刚好在边界线上的用例**（比如17岁和18岁）
> - ❌️ **1个故意输入错误数据的异常用例**

## 自动化测试的核心管理思想

在使用 Pytest 自动化单元测试框架之前，需先了解自动化测试的核心思想：

- **自动化测试的核心管理思想（它是怎么运作的）**
- **Pytest 怎么把这些思想落地**

### 自动化测试的“管理思想”

一个完整的自动化测试管理流程，必然包含以下 4 个核心环节：

```css
[ 1. 测试发现 ] ──> [ 2. 测试执行 ] ──> [ 3. 断言验证 ] ──> [ 4. 报告产出 ]
(去找测试用例)     (运行并管理环境)     (自动比对结果)     (生成体检报告)
```

> 自动化测试的管理，本质上就是把这个过程变成**流水线工厂**。

与手动管理的对比：

1. **测试发现 (Test Discovery)**：

   - **手动管理**：去项目里翻哪个文件是测试。

   - **自动化管理**：

     框架必须有一套固定的**“命名暗号”**（比如**文件名必须叫** **`test_*.py`**）。

     只要输入一个 `pytest` 命令，框架就会像雷达一样自动把所有测试用例全找出来。

2. **测试执行与生命周期管理 (Execution & Lifecycle)**：

   - **手动管理**：测数据库前，手动往数据库加一条数据；测完手动删掉。

   - **自动化管理**：

       管理测试的**前置条件 (Setup)** 和 **后置清理 (Teardown)**。确保每个测试都在干净的环境下运行，且测试之间互不干扰。

3. **`assert` 断言验证 (Assertion)**：

   - **手动管理**：用肉眼看控制台输出的 `print` 结果对不对。

   - **自动化管理**：

     ​	让**代码自己去校验结果**。如果 **`实际结果 == 预期结果`** 就算**通过**，**否则立刻报错**，并**精准打印出哪里不一致**。

4. **测试报告 (Reporting)**：

   - **手动管理**：在脑子里记下“刚刚测了3个地方，好像有1个报错了”。

   - **自动化管理**：

     ​	不管项目跑了 10 个还是 10000 个测试，最后必须给出一份**清晰的测试用例报告：通过了多少、失败了多少、耗时多久、失败的堆栈信息是什么**。

# 开始使用

Pytest 之所以是全网第一，就是因为它把自动化管理环节做到了极致的简单。

> [!NOTE]
>
> 用一句话来概括 Pytest 的哲学：**简单情况简单对待，复杂情况支持扩展。**
>
> 通过**简单的 `assert`**、**强大的 `fixture` 依赖注入**和**灵活的 `marker` 标记**，它能使得测试代码变得非常优雅。

## 安装、下载

- 直接通过 `pip` 安装即可：

  ```sh
  $pip install pytest
  ```

- `poetry` 方式：

  ```sh
  $poetry add pytest
  ```

### 插件生态

Pytest 拥有一个非常庞大的第三方插件生态圈，几乎想实现的功能都有现成的插件：

- **`pytest-xdist`**：让测试支持多进程**并发执行**，大大缩短测试时间
- **`pytest-html`**：一行命令直接生成漂亮的 **HTML 测试报告**
- **`pytest-cov`**：统计测试代码对业务代码的**覆盖率**
- **`pytest-ordering`**：控制**测试用例的执行顺序**（哪个用例先执行、后执行、不执行...）
- **`pytest-rerunfailures`**：**失败用例重跑**（设定重跑次数）。例如：设定 5 次重跑，有多少次是成功、失败的
- **`allure-pytest`**：生成**企业级测试用例报告**
- **`pytest-base-url`**：**管理基础路径**
- **`pytest`**：**框架本身**

## 1. 编写测试用例

### `assert` 断言机制（Assertions）

> 核心功能：**断言测试用例**

在大部分测试框架中，得记住一堆像 `self.assertEqual()` 或 `self.assertTrue()` 的方法。

但在 Pytest 中，只需要使用 Python 原生的 **`assert` 关键字**。

Pytest 内部做了极其强大的“断言重写”。当测试失败时，它会非常直观地告诉你“预期是什么”以及“实际拿到了什么”。

#### 核心语法

```python
def <test_* 测试函数>():
    
    assert <实际结果> == <预期结果>
```

#### 示例

```python
# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def is_adult(age):
    if age < 0:
        raise ValueError("年龄不能为负数")
    return age >= 18


# ==================== 以下是测试用例 ====================

# 测试用例 1：测试成年人的边界值
def test_is_adult_with_exact_18():
    # 输入: 18 -> 执行步骤: is_adult(18) -> 预期结果: True
    assert is_adult(18) is True 	

# 测试用例 2：测试未成年人
def test_is_adult_with_child():
    # 输入: 17 -> 执行步骤: is_adult(17) -> 预期结果: False
    assert is_adult(17) is False

# 测试用例 3：测试异常边界（输入错误数据）
import pytest
def test_is_adult_with_negative_age():
    # 预期结果：代码应该主动抛出 ValueError 异常
    with pytest.raises(ValueError):
        is_adult(-1)
```

**失败时的输出示例：** 

- `E       assert 3 == 4`

- `E         + where 3 = 1 + 2`

> 通常，一个函数（单元）需要写 **3 到 5 个测试用例** 才能真正放心，包括：
>
> - ✅️ **1个正常输入的用例**
> - ⚠️ **2个刚好在边界线上的用例**（比如17岁和18岁）
> - ❌️ **1个故意输入错误数据的异常用例**

## 2. 执行测试用例

### 测试用例自动发现机制 (Test Discovery)

> 核心功能：**定位测试用例**

Pytest 极其聪明，你不需要在代码里写 `if __name__ == '__main__':`，也不需要指定运行哪个文件。

只要打开终端，输入以下命令：

```sh
$pytest
```

核心作用：**自动扫描当前目录及其子目录下的所有文件，找出符合以下规则的文件并运行**。

#### 命名规则

- **文件件/目录**：无特殊要求，但通常**放在 `tests/` 目录下**
- **测试文件名**：必须**以 `test_*.py` 开头 或 `*_test.py` 结尾**
- **测试类名**：**必须以 `Test` 开头（注意：类里不能有 `__init__` 方法）**
- **测试函数名**：**必须以 `test_*` 开头**

遵循这些规则，Pytest 才能在运行命令时**自动找到测试代码**。

##### `tests/` 项目目录结构

在实际开发中，通常会有两种结构。

- 推荐最常用的 **业务代码与测试代码分离** 的结构。**整个测试链条都存放在 `tests/` 目录下**：

```css
my_project/
│
├── src/                      # 业务/源代码目录
│   ├── __init__.py
│   └── calculator.py         # 待测试的业务代码
│
├── tests/                    # 测试文件专属目录
│   ├── __init__.py
│   ├── test_calculator.py    # 符合规则：以 test_ 开头的文件
│   └── user_test.py          # 符合规则：以 _test 结尾的文件
│
├── README.md
└── requirements.txt
```

##### `Test` 测试类

规则: 测试类命名以 `Test` 开头，**用例方法以 `test_` 开头**。

```python
class TestDome:

    def test_demo1(self):
        assert 11 == 11

    def test_demo(self):
        assert 22 == 21
```

##### `test_*` 函数

假设有一个业务功能代码（单元）：

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

###### 测试代码文件示例

``tests/test_calculator.py``：

```python
# 导入我们需要测试的功能
from src.calculator import add, subtract

# 规则 1：测试函数名必须以 test_ 开头（独立函数，不需要放到类里）
def test_add_simple_numbers():
    assert add(1, 2) == 3


# 规则 2：测试类名必须以 Test 开头
# 警告：千万不要写 __init__(self) 方法，否则 pytest 会报错拒绝执行
class TestCalculatorAdvanced:

    # 规则 3：类里面的测试方法也必须以 test_ 开头
    def test_add_negative_numbers(self):
        assert add(-1, -1) == -2

    def test_subtract_positive_numbers(self):
        assert subtract(10, 5) == 5
```

> 核心要点：
>
> ​	在 Pytest 测试文件中，**千万不要在测试类中加上 `def __init__(self):` 来做初始化**。
>
> ​	如果需要做**测试前后的初始化准备工作**（比如连数据库、准备假数据），应该使用 **Pytest 的 `fixture`（固件）机制**。

### 执行方式

在 Pytest 中，执行测试用例的方式有 2 种：

#### `pytest` 命令行

##### 全量检测

```sh
$pytest
```

直接执行 `pytest` 可以看到最简洁的测试用例输出信息：

###### 全部成功示例

```python
========================================== test session starts =============================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 6 items                                                                                                                              
/* <测试文件名>: 一个 . 代表一个测试用例通过 */
test_demo.py ...                                                                                       [ 50%]
test_demo2.py ...                                                                                      [100%]

============================================= 6 passed in 0.03s ============================================
```

###### 混合失败示例

> **`.F`：`.` 代表通过（Passed），`F` 代表失败（Failed）**。

```css
======================================== test session starts ======================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 7 items / 3 deselected / 4 selected
/* 
7 items：代表有 7 个测试用例
3 deselected：代表还有 3 个测试用例没有选中（来自其他测试文件）
4 selected：代表选中了 4 个测试用例运行
*/

/*
<测试文件名>
	...：代表 3 个测试用例通过
	F 代表 1个测试用例失败
*/
test_demo2.py ...F                                                                            [100%]

/* FAILURES 失败的测试用例及相关错误信息 */
============================================= FAILURES ====================================================
/*test_add_exception：失败的测试用例函数*/
_________________________________________ test_add_exception ____________________________________________

    def test_add_exception():
>       assert add(1, "a") == "TypeError"
               ^^^^^^^^^^^

test_demo2.py:23: /*具体失败的代码行位置*/
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ __ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

x = 1, y = 'a'

    def add(x, y):
>       return x + y
               ^^^^^
E       TypeError: unsupported operand type(s) for +: 'int' and 'str'

test_demo2.py:3: TypeError

/* short test summary info 简短的测试摘要信息 */
===================================== short test summary info =========================================== 
/* 失败用例：<测试文件>::<测试函数名> ...*/
FAILED test_demo2.py::test_add_exception - TypeError: unsupported operand type(s) for +: 'int' and 'str'
============================ 1 failed, 3 passed, 3 deselected in 0.12s ==================================
/*
1 failed：1 个测试用例失败
3 passed：3 个测试用例通过
3 deselected：3 个测试用例未选中测试（来自其他测试文件）
*/
```

##### `-k` 仅检测某个测试文件

Pytest 提供了一个 **`pytest -k` 指令**，它可以只针对**单个以 `test_*.py` 开头 或 `*_test.py` 结尾**的测试文件。

```sh
$pytest -k <测试文件名>
```

###### 示例

```python
# 测试单元
def add(x, y):
    return x + y


# 测试用例1: 测试加法函数，传入正数
def test_add():
    assert add(1, 2) == 3


# 测试用例2: 测试加法函数，传入负数
def test_add_negative():
    assert add(-1, -2) == -3


# 测试用例3: 测试加法函数，传入零
def test_add_zero():
    assert add(0, 0) == 0


# 测试用例4：异常边界
def test_add_exception():
    assert add(1, "a") == "TypeError"
```

结果输出：

```css
======================================== test session starts ======================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 7 items / 3 deselected / 4 selected
/* 
7 items：代表有 7 个测试用例
3 deselected：代表还有 3 个测试用例没有选中（来自其他测试文件）
4 selected：代表选中了 4 个测试用例运行
*/

/*
<测试文件名>
	...：代表 3 个测试用例通过
	F 代表 1个测试用例失败
*/
test_demo2.py ...F                                                                            [100%]

/* FAILURES 失败的测试用例及相关错误信息 */
============================================= FAILURES ====================================================
/*test_add_exception：失败的测试用例函数*/
_________________________________________ test_add_exception ____________________________________________

    def test_add_exception():
>       assert add(1, "a") == "TypeError"
               ^^^^^^^^^^^

test_demo2.py:23: /*具体失败的代码行位置*/
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ __ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

x = 1, y = 'a'

    def add(x, y):
>       return x + y
               ^^^^^
E       TypeError: unsupported operand type(s) for +: 'int' and 'str'

test_demo2.py:3: TypeError

/* short test summary info 简短的测试摘要信息 */
===================================== short test summary info =========================================== 
/* 失败用例：<测试文件>::<测试函数名> ...*/
FAILED test_demo2.py::test_add_exception - TypeError: unsupported operand type(s) for +: 'int' and 'str'
============================ 1 failed, 3 passed, 3 deselected in 0.12s ==================================
/*
1 failed：1 个测试用例失败
3 passed：3 个测试用例通过
3 deselected：3 个测试用例未选中测试（来自其他测试文件）
*/
```

##### `-vs` 详细信息（`-v` + `-s`）

```sh
$pytest -vs [-k <测试文件名>]

# -vs = -v -s 的组合
# -v: 详细信息
# -s: 支持测试用例的 print() 输出
```

###### 示例

- `test_demo.py`：

  ```python
  # 【这是要进行“单元测试”的那个“单元”——一个纯函数】
  def is_adult(age):
      if age < 0:
          raise ValueError("年龄不能为负数")
      return age >= 18
  
  
  # ==================== 以下是测试用例 ====================
  
  
  # 测试用例 1：测试成年人的边界值
  def test_is_adult_with_exact_18():
      # 输入: 18 -> 执行步骤: is_adult(18) -> 预期结果: True
      assert is_adult(18) is True
  
  
  # 测试用例 2：测试未成年人
  def test_is_adult_with_child():
      # 输入: 17 -> 执行步骤: is_adult(17) -> 预期结果: False
      assert is_adult(17) is False
  
  
  # 测试用例 3：测试异常边界（输入错误数据）
  import pytest
  
  
  def test_is_adult_with_negative_age():
      # 预期结果：代码应该主动抛出 ValueError 异常
      with pytest.raises(ValueError):
          is_adult(-1)
  ```

- `test_demo2.py`：

  ```python
  # 测试单元
  def add(x, y):
      return x + y
  
  
  # 测试用例1: 测试加法函数，传入正数
  def test_add():
      assert add(1, 2) == 3
  
  
  # 测试用例2: 测试加法函数，传入负数
  def test_add_negative():
      assert add(-1, -2) == -3
  
  
  # 测试用例3: 测试加法函数，传入零
  def test_add_zero():
      assert add(0, 0) == 0
  
  
  # 测试用例4：异常边界
  def test_add_exception():
      assert add(1, "a") == "TypeError"
  ```

输出信息：

```css
======================================= test session starts =======================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0 -- C:\Users\win\Desktop\Test\Python\pytest_demo\.venv\Scripts\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.14.4', 'Platform': 'Windows-11-10.0.26200-SP0', 'Packages': {'pytest': '9.1.1', 'pluggy': '1.6.0'}, 'Plugins': {'allure-pytest': '2.16.0', 'base-url': '2.1.0', 'cov': '7.1.0', 'html': '4.2.0', 'metadata': '3.1.1', 'ordering': '0.6', 'rerunfailures': '16.4', 'xdist': '3.8.0'}, 'Base URL': ''}
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 7 items                                                                                                                              
/* <测试文件名>:: <测试函数名>: [状态：PASSED 通过 | FAILED 失败] */
test_demo.py::test_is_adult_with_exact_18 PASSED
test_demo.py::test_is_adult_with_child PASSED
test_demo.py::test_is_adult_with_negative_age PASSED
test_demo2.py::test_add PASSED
test_demo2.py::test_add_negative PASSED
test_demo2.py::test_add_zero PASSED
test_demo2.py::test_add_exception FAILED

============================================== FAILURES ===================================================== 
_____________________________________________ test_add_exception _________________________________________ 

    def test_add_exception():
>       assert add(1, "a") == "TypeError"
               ^^^^^^^^^^^

test_demo2.py:23:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

x = 1, y = 'a'

    def add(x, y):
>       return x + y
               ^^^^^
E       TypeError: unsupported operand type(s) for +: 'int' and 'str'

test_demo2.py:3: TypeError
========================================= short test summary info ======================================= 
FAILED test_demo2.py::test_add_exception - TypeError: unsupported operand type(s) for +: 'int' and 'str'
========================================= 1 failed, 6 passed in 0.12s =======================================
```

##### `-s` 允许 `print()` 输出

核心要点：**`pytest -s` 执行后，会输出测试用例函数中的 `print()` 打印信息**。

```sh
$pytest -s
```

###### 示例

```python
# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x + y


def test_add():
    assert add(1, 2) == 3
    print("测试用例1，传入正数")


def test_add_negative():
    assert add(-1, -2) == -3
    print("测试用例2，传入负数")


def test_add_zero():
    assert add(0, 0) == 0
    print("测试用例3，传入零")
```

输出信息：

```css
============================================ test session starts ============================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0 -- C:\Users\win\Desktop\Test\Python\pytest_demo\.venv\Scripts\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.14.4', 'Platform': 'Windows-11-10.0.26200-SP0', 'Packages': {'pytest': '9.1.1', 'pluggy': '1.6.0'}, 'Plugins': {'allure-pytest': '2.16.0', 'base-url': '2.1.0', 'cov': '7.1.0', 'html': '4.2.0', 'metadata': '3.1.1', 'ordering': '0.6', 'rerunfailures': '16.4', 'xdist': '3.8.0'}, 'Base URL': ''}
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 10 items / 7 deselected / 3 selected                                                                                                 
/*
<测试文件名>::<测试函数> <print() 输出信息>
<PASSED 通过 | FAILED 失败>
*/
test_demo3.py::test_add 测试用例1，传入正数
PASSED
test_demo3.py::test_add_negative 测试用例2，传入负数
PASSED
test_demo3.py::test_add_zero 测试用例3，传入零
PASSED

====================================== 3 passed, 7 deselected in 0.03s ====================================== 
```

##### `--tb=short` 简短报错描述

​	通常情况下，**Pytest 检测到不通过的测试用例时，会将所有的报错信息、代码详情都一次性输出到终端上**，当不通过的测试用例**很多**时，这会**变得很复杂，难以阅读**。

就像这样：

```css
_________________________________ test_patch_dish_by_name ______________________________________________ 

client = <starlette.testclient.TestClient object at 0x000001812D70E3C0>

    def test_patch_dish_by_name(client):
        # json: 传递的 body 请求体数据
        response = client.patch(f"{BASE_URL}/update-dish/3", json={"name": "测试菜品"})
        print("测试获取指定菜品")

        print(response.json())
        # {'code': 200, 'message': '获取菜品数据成功', 'data': [...]}

>       assert response.status_code == 100
E       assert 200 == 100
E        +  where 200 = <Response [200 OK]>.status_code

test_dish.py:33: AssertionError
```

而 **`pytest` 指令提供了 `--tb=short` 参数**，可以**使得上面输出的报错信息尽量简短**：

```sh
$pytest --tb=short
```

简短后的输出：

```css
___________________________________ test_patch_dish_by_name _______________________________________________ 
test_dish.py:33: in test_patch_dish_by_name
    assert response.status_code == 100
E   assert 200 == 100
E    +  where 200 = <Response [200 OK]>.status_code
```

只提供了测试不通过的测试过程，代码行位置，非常清晰。

##### 测试指定粒度

目录结构：

```css
项目根目录/
│
├── tests/                           # 测试目录
│   ├── __init__.py                  # 标识为Python包（Python 3.3+ 非必需，但建议保留）
│   ├── conftest.py                  # pytest插件/夹具/钩子的全局配置文件
│   ├── test_demo1.py                # 测试文件
│   ├── test_demo2.py                # 另一个测试文件
│   ├── test_login.py                # 登录相关测试
│   └── subdir/                      # 子目录（pytest会递归查找）
│       ├── __init__.py
│       └── test_api.py              # 子目录下的测试文件
│
├── src/                             # 源代码目录（可选）
│   ├── __init__.py
│   └── calculator.py                # 被测试的业务代码
│
├── pytest.ini                       # pytest配置文件（可选，用于配置默认参数等）
├── requirements.txt                 # 项目依赖
└── run_tests.py                     # 运行测试的入口脚本
```

| 指定粒度 | 对应命令格式                            | 执行范围                       |
| :------- | :-------------------------------------- | :----------------------------- |
| 测试目录 | **`pytest 测试目录路径`**               | 执行该目录下所有的测试用例     |
| 测试文件 | **`pytest 测试文件路径`**               | 执行该测试文件中所有的测试用例 |
| 测试类   | **`pytest 测试文件::测试类`**           | 执行该测试类中所有的测试用例   |
| 测试用例 | **`pytest 测试文件::测试类::测试方法`** | 执行指定的单个测试方法         |

#### `pytest.main()` 主函数执行

核心要点：新建一个 `run_tests.py` 脚本文件，在主入口文件中编写如下代码：

```python
import pytest

if __name__ == "__main__":
    pytest.main() # 执行效果与 `pytest` 命令是一样的
```

##### 指定执行的测试目录

- 对应的命令：**`pytest 测试目录路径`**

```python
import pytest

args = ['-v','-s','testcase/']
pytest.main(args)
```

- pytest会执行指定目录路径下所有的测试用例

##### 指定执行的测试文件

- 对应的命令：**`pytest 测试文件路径`**

```python
import pytest

args = ['-v','-s','testcase/test_demo1.py']
pytest.main(args)
```

- pytest会执行指定测试文件中下所有的测试用例

##### 指定执行的测试类

- 对应的命令：**`pytest 测试文件::测试类`**

```python
import pytest

args = ['-v','-s','testcase/test_demo1.py::TestClass']
pytest.main(args)
```

- pytest会执行指定测试类里面所有的测试用例

##### 指定执行的测试用例

- 对应的命令：**`pytest 测试文件::测试类::测试方法`**

```python
import pytest

args = ['-v','-s','testcase/test_demo1.py::TestClass::test_method']
pytest.main(args)
```

- pytest会执行指定的测试方法

## 3. `@pytest.mark` 标记（Markers）

**标记（Markers）**就像是**给测试用例贴“标签”**。你可以给某些测试贴上标签，然后**选择只运行带这个标签的测试**。

Pytest 内置了一些非常有用的标记：

- **`@pytest.mark.skip`：无条件跳过这个测试**
- **`@pytest.mark.skipif`：满足某个条件时跳过**（比如“如果是 Windows 系统就跳过”）
- **`@pytest.mark.xfail`：已知这个测试会失败**（比如功能还没开发完）
- **`@pytest.mark.smoke`（冒烟测试）**

也可以**自定义标记**（比如 `@pytest.mark.smoke`），然后**在终端通过 `pytest -m smoke` 只运行冒烟测试**。

### `.skip(reason)` 无条件跳过

核心要点：当**执行 `pytest` 后会一次性执行所有测试用例**，如果想**直接跳过某个测试用例，不让其执行**，可以使用以下语法：

```python
import pytest

@pytest.mark.skip(reason="<跳过理由>")
def <测试用例函数>():
    pass
```

#### 示例

```python
import pytest


# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x + y


def test_add():
    assert add(1, 2) == 3
    print("测试用例1，传入正数")


def test_add_negative():
    assert add(-1, -2) == -3
    print("测试用例2，传入负数")


def test_add_zero():
    assert add(0, 0) == 0
    print("测试用例3，传入零")


@pytest.mark.skip(reason="异常边界值测试暂时不测")
def test_add_exception():
    assert add(1, "a") == "TypeError"
    print("测试用例4，异常边界")
```

执行：

```sh
$pytest -vs -k test_demo3
```

输出信息：

```css
======================================== test session starts =======================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0 -- C:\Users\win\Desktop\Test\Python\pytest_demo\.venv\Scripts\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.14.4', 'Platform': 'Windows-11-10.0.26200-SP0', 'Packages': {'pytest': '9.1.1', 'pluggy': '1.6.0'}, 'Plugins': {'allure-pytest': '2.16.0', 'base-url': '2.1.0', 'cov': '7.1.0', 'html': '4.2.0', 'metadata': '3.1.1', 'ordering': '0.6', 'rerunfailures': '16.4', 'xdist': '3.8.0'}, 'Base URL': ''}
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 11 items / 7 deselected / 4 selected                                                                                                 

test_demo3.py::test_add 测试用例1，传入正数
PASSED
test_demo3.py::test_add_negative 测试用例2，传入负数
PASSED
test_demo3.py::test_add_zero 测试用例3，传入零
PASSED
test_demo3.py::test_add_exception SKIPPED (异常边界值测试暂时不测) 
/*<测试文件名>::<测试用例函数> SKIPPED <reason 跳过理由>"*/

============================ 3 passed, 1 skipped, 7 deselected in 0.03s ==============================
/* skipped：跳过的测试用例数 */
```

### `.skipif(<...>, reason)` 有条件跳过

核心要点：**有条件地选择性跳过某个测试用例**。

```python
import pytest

@pytest.mark.skipif(<condition 条件>, reason="<跳过理由>")
def <测试用例函数>():
    pass
```

核心作用：

- ✅️ 当 **`<condition 条件>` 成立时（True**）：Pytest **选择跳过这条测试用例，不执行**
- ❌️ 当 **`<condition 条件>` 不成立时（False）**：Pytest **依然执行这条测试用例**

#### 示例

```python
import pytest


# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x + y


def test_add():
    assert add(1, 2) == 3
    print("测试用例1，传入正数")


@pytest.mark.skipif(False, reason="不跳过测试用例")  # 条件为 False，则执行
def test_add_negative():
    assert add(-1, -2) == -3
    print("测试用例2，传入负数")

# 注：条件通常不应该设立为 True、False，需使用其他参数
@pytest.mark.skipif(True, reason="跳过传入 0 的测试用例")
# 条件为 True，则跳过，并输出 reason
def test_add_zero():
    assert add(0, 0) == 0
    print("测试用例3，传入零")


@pytest.mark.skip(reason="异常边界值测试暂时不测")
def test_add_exception():
    assert add(1, "a") == "TypeError"
    print("测试用例4，异常边界")
```

执行：

```sh
$pytest -vs -k test_demo3
```

输出信息：

```css
======================================== test session starts =======================================
platform win32 -- Python 3.14.4, pytest-9.1.1, pluggy-1.6.0 -- C:\Users\win\Desktop\Test\Python\pytest_demo\.venv\Scripts\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.14.4', 'Platform': 'Windows-11-10.0.26200-SP0', 'Packages': {'pytest': '9.1.1', 'pluggy': '1.6.0'}, 'Plugins': {'allure-pytest': '2.16.0', 'base-url': '2.1.0', 'cov': '7.1.0', 'html': '4.2.0', 'metadata': '3.1.1', 'ordering': '0.6', 'rerunfailures': '16.4', 'xdist': '3.8.0'}, 'Base URL': ''}
rootdir: C:\Users\win\Desktop\Test\Python\pytest_demo
configfile: pyproject.toml
plugins: allure-pytest-2.16.0, base-url-2.1.0, cov-7.1.0, html-4.2.0, metadata-3.1.1, ordering-0.6, rerunfailures-16.4, xdist-3.8.0
collected 11 items / 7 deselected / 4 selected                                                                                                 

test_demo3.py::test_add 测试用例1，传入正数
PASSED
test_demo3.py::test_add_negative 测试用例2，传入负数
PASSED
test_demo3.py::test_add_zero SKIPPED (跳过传入 0 的测试用例)
test_demo3.py::test_add_exception SKIPPED (异常边界值测试暂时不测)
/*<测试文件名>::<测试用例函数> SKIPPED <reason 跳过理由> */

============================ 3 passed, 1 skipped, 7 deselected in 0.03s ==============================
/* skipped：跳过的测试用例数 */
```

### `.xfail(reason)` 预期会失败的用例

核心要点：**标记预期会出现异常或失败的测试用例，只有出现异常才对**。

```python
import pytest

@pytest.mark.xfail(reason="<预期失败理由>")
def <测试用例函数>():
    pass
```

#### 示例

```python
import pytest


# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x / y


# 【这是“单元测试”用例】
@pytest.mark.xfail(reason="失败原因：0 不能被整除")
# 测试函数，用于验证add函数的功能
def test_add_failed():
    assert add(1, 0) == 3
    print("这是一个预期结果失败的案例，用于测试是否会按照预期出现异常 BUG")


# 【这是“单元测试”用例】
@pytest.mark.xfail(reason="失败原因：0 不能被整除")
# 测试函数，用于验证add函数的功能
def test_add_failed2():
    assert add(0, 1) == 0
    print("这是一个预期结果意外通过的案例，用于测试是否会按照预期出现异常 BUG")
```

执行：

```sh
$pytest -vs -k test_demo4
```

输出信息：

```css
/*
<测试文件名>::<测试用例函数> <print() 输出信息> 
XPASS <reason 失败理由>
*/
test_demo5.py::test_add_failed XFAIL (失败原因：0 不能被整除)
test_demo5.py::test_add_failed2 这是一个预期意外通过的案例，用于测试是否会按照预期出现异常 BUG
XPASS (失败原因：0 不能被整除)
```

### `.run(order)` 控制测试用例执行顺序

> 注：前提是需要**提前安装 `pytest-ordering` 插件**。
>
> ```sh
> $pip install pytest-ordering
> ```

核心要点：**默认情况下**，Pytest 会按照**测试文件**中**代码的编写顺序由上往下依次执行测试用例**。

如果想**控制测试用例的执行顺序**，可以**添加 `@pytest.mark.run(order)` 标记来实现**：

```python
import pytest

@pytest.mark.run(order=<0,1,2,... 优先级>)
def <测试用例函数>():
    pass
```

关键点：**`order` 优先级，数字越小优先级越高**。

#### 示例

```python
import pytest


# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x + y


# 【这是“单元测试”用例】
@pytest.mark.run(order=4)
def test_add_01():
    assert add(1, 2) == 3
    print("测试用例1，传入正数")


@pytest.mark.run(order=3)
def test_add_02():
    assert add(-1, -2) == -3
    print("测试用例2，传入负数")


@pytest.mark.run(order=2)
def test_add_03():
    assert add(0, 0) == 0
    print("测试用例3，传入零")


@pytest.mark.run(order=1)
def test_add_04():
    assert add(1, "a") == "TypeError"
    print("测试用例4，异常边界")
```

执行：

```sh
$pytest -vs -k test_demo4
```

输出信息：

```css
...
test_demo4.py::test_add_04 FAILED
test_demo4.py::test_add_03 测试用例3，传入零
PASSED
test_demo4.py::test_add_02 测试用例2，传入负数
PASSED
test_demo4.py::test_add_01 测试用例1，传入正数
PASSED
...
```

### `.parametrize(...)` 标记参数化

> 核心思想：**数据驱动测试**

假设**有一段相同执行过程的测试逻辑**，需要**多组不同的输入、输出数据去验证结果**，**不需要**写好几个 `test_*` 测试用例函数，直接**使用 `@pytest.mark.parametrize` 装饰即可**。

#### 核心语法

```python
import pytest

@pytest.mark.parametrize(
    "<形参A>, <形参A>,..., <预期结果>",
    [
        (<实参A>, <实参B>,..., <预期结果>),
        ...
    ]
)
def <test_* 测试用例函数>(<形参A>, <形参B>,..., <预期结果>):
    
    assert <测试单元函数>(<形参A>, <形参B>,...) == <预期结果>
```

核心作用：**执行多次相同逻辑的测试用例**，根据**传入的多组不同输入、输出数据（预期结果），判定测试用例是否通过**。

核心要点：

- **`"<形参A>, <形参A>,..., <预期结果>"`**：用于**声明 `<test_* 测试用例函数>` 测试用例函数**所**接收**的**形参组**

- **`[(<实参A>, <实参B>,..., <预期结果>)]`**：

  ​	以**列表**的形式定义**多个实参组（元组）**，**传递给 `<test_* 测试用例函数>` 测试用例函数接收并执行**，最终**按照 `<预期结果>` 判断本次测试用例的执行是否通过**

#### 示例

- 示例1：

  ```python
  import pytest
  
  
  # 【这是要进行“单元测试”的那个“单元”——一个纯函数】
  def add(x, y):
      return x + y
  
  
  # 执行多次相同逻辑的测试用例，根据传入的多组不同输入、输出数据（预期结果），判定测试用例是否通过
  @pytest.mark.parametrize(
      "x, y, result",
      [(1, 2, 3), (2, 3, 5), (3, 4, 7), (10, 20, 44)],
      # 一次性测试 4 组不同的加法数据，并分别输出结果
  )
  def test_add(x, y, result):
      print(f"输入：{x} + {y}，预期结果：{result}")
      assert add(x, y) == result
  ```

  执行：

  ```sh
  pytest -vs -k test_demo6
  ```

  输出结果：

  ```css
  test_demo6.py::test_add[1-2-3] 输入：1 + 2，预期结果：3
  PASSED
  test_demo6.py::test_add[2-3-5] 输入：2 + 3，预期结果：5
  PASSED
  test_demo6.py::test_add[3-4-7] 输入：3 + 4，预期结果：7
  PASSED
  test_demo6.py::test_add[10-20-44] 输入：10 + 20，预期结果：44
  FAILED
  ```

- 示例2：

  ```python
  import pytest
  
  # 【这是要进行“单元测试”的那个“单元”——一个纯函数】
  def login(name, password):
      # 模拟数据
      mock = [
          {"name": "admin", "password": 123456},
          {"name": "test", "password": 104689},
          {"name": "guest", "password": 9659688},
          {"name": "manager", "password": "a4899688"},
      ]
  
      for data in mock:
          if data["name"] == name and data["password"] == password:
              return True
      return False
  
  
  @pytest.mark.parametrize(
      "name, password, result",
      [
          ("admin", 123456, True),
          ("test", 104689, True),
          ("guest", 9659688, True),
          ("manager", "a68w9q99", True),
      ],
      # 一次性测试 4 组不同的用户名、密码数据，并分别输出结果
  )
  def test_login(name, password, result):
      print("测试用户登录接口")
      print(f"输入用户名：{name}")
      print(f"输入密码：{password}")
      print(f"预期结果：{result}")
      print(f"实际结果：{login(name, password)}")
      assert login(name, password) == result
  ```

  执行：

  ```sh
  pytest -vs -k test_demo6
  ```

  输出结果：

  ```css
  test_demo6.py::test_login[admin-123456-True] 测试用户登录接口
  输入用户名：admin
  输入密码：123456
  预期结果：True
  实际结果：True
  PASSED
  test_demo6.py::test_login[test-104689-True] 测试用户登录接口
  输入用户名：test
  输入密码：104689
  预期结果：True
  实际结果：True
  PASSED
  test_demo6.py::test_login[guest-9659688-True] 测试用户登录接口
  输入用户名：guest
  输入密码：9659688
  预期结果：True
  实际结果：True
  PASSED
  test_demo6.py::test_login[manager-a68w9q99-True] 测试用户登录接口
  输入用户名：manager
  输入密码：a68w9q99
  预期结果：True
  实际结果：False
  FAILED
  
  =========================================== FAILURES ============================================= 
  _________________________ test_login[manager-a68w9q99-True] ________________________________________ 
  
  name = 'manager', password = 'a68w9q99', result = True
  
      @pytest.mark.parametrize(
          "name, password, result",
          [
              ("admin", 123456, True),
              ("test", 104689, True),
              ("guest", 9659688, True),
              ("manager", "a68w9q99", True),
          ],
          # 一次性测试 4 组不同的用户名、密码数据，并分别输出结果
      )
      def test_login(name, password, result):
          print("测试用户登录接口")
          print(f"输入用户名：{name}")
          print(f"输入密码：{password}")
          print(f"预期结果：{result}")
          print(f"实际结果：{login(name, password)}")
  >       assert login(name, password) == result
  E       AssertionError: assert False == True
  E        +  where False = login('manager', 'a68w9q99')
  
  test_demo6.py:52: AssertionError
  ================================ short test summary info ============================================ 
  FAILED test_demo6.py::test_login[manager-a68w9q99-True] - AssertionError: assert False == True
  ============================== 1 failed, 3 passed, 17 deselected in 0.14s ============================
  ```

### 自定义标记分组测试

核心要点：在 Pytest 中，可以**通过使用 `@pytest.mak.<自定义标签>` 对测试用例打 “标签”**进行 **“分组”**，以便**只运行某一类测试**。

适用场景：**只想运行某些特定场景下的某一类测试用例**，而非全量检查。

常见分组标签：

- **`smoke` 冒烟测试**：必须**保证快速且通过**。通常用于 CI/CD 流程的第一步
- **`regression`、`integration` 集成、回归测试**：包含**各种边界情况、异常流、历史 Bug 修复**的验证
- **`slow` 运行较慢的测试**：比如**需要等待第三方接口响应、大量数据循环、或者包含 `time.sleep`** 的测试用例
- ...

#### 定义方式

Pytest 支持 2 种定义方式：

##### 直接定义在测试用例中

```python
import pytest


# 【这是要进行“单元测试”的那个“单元”——一个纯函数】
def add(x, y):
    return x + y


# 测试用例
@pytest.mark.parametrize(
    "x, y, expected",
    [
        (0, 0, 0),
        (1, 2, 3),
        (1, 1, 2),
        (1, 0, 1),
        (0, 1, 1),
    ],
)
@pytest.mark.smoke
def test_add(x, y, expected):
    """想要快速通过的测试用例"""
    assert add(x, y) == expected

```

❌️ 缺点：如果直接用在测试用例上，pytest 会**报警告说这个标签未注册**。

```css
tests\test_demo1.py:19
  C:\Users\win\Desktop\Test\Python\PythonFastAPIProject\what2eat\tests\test_demo1.py:19: PytestUnknownMarkWarning: Unknown pytest.mark.smoke - is this a typo?  You can register custom marks to avoid this warning - for details, see https://docs.pytest.org/en/stable/how-to/mark.html
```

##### 注册在 `pytest.ini` 中

**在 `pytest.ini` 中注册自定义 `make` 标记**，既能**消除警告**，又能**方便团队知道有哪些可用标签**。

```ini
[pytest]
...


# 自定义标记
markers = 
  # 自定义标记，用于标记测试用例
  smoke: 冒烟测试/核心用例 (deselect with '-m "not slow"')
  regression: 回归测试 (deselect with '-m "not fast"')
  slow: 运行较慢的测试用例 (deselect with '-m "not skip"')
  skip: 跳过测试用例 (deselect with '-m "not skip"')
  fast: 快速测试用例 (deselect with '-m "not fast"')
  
  
...
```

#### `pytest -m <mark>` 执行方式

有了这些标签，在终端运行测试时，就可以利用 `-m` 参数（Matches）实现极度灵活的筛选：

- **只运行冒烟测试**：

  > 在**代码上线前，快速验证核心功能是否正常**。

  ```sh
  $pytest -m smoke
  ```

- **排除运行慢的用例**

  > 在本地开发时，**想快速看到结果，不想等那些慢的用例**。

  ```sh
  $pytest -m "not slow"
  ```

- **运行回归测试，但排除其中慢的用例**：

  ```sh
  $pytest -m "regression and not slow"
  ```

- **只要属于冒烟或者回归，都运行**：

  ```sh
  $pytest -m "smoke or regression"
  ```

#### 顶层标记

假设：如果**一个文件里的所有用例都是回归测试**，**不需要**在每个函数上**都写一遍 `@pytest.mark.regression`**。

- **标记整个类**：给类加上装饰器，类里面的所有方法都会自动带上该标签。

  ```python
  @pytest.mark.regression
  class TestUserManagement:
      def test_add_user(self): pass
      def test_delete_user(self): pass
  ```

- **标记整个文件**：在文件的**最上方**（显式导入之后）定义**全局变量 `pytestmark`**：

  ```python
  import pytest
  
  # 这个文件里的所有用例都会被自动打上 slow 标签
  pytestmark = pytest.mark.slow 
  
  def test_heavy_task_1(): pass
  def test_heavy_task_2(): pass
  ```

#### 示例

```python
import pytest
import time

# ================= 1. 冒烟测试 (smoke) =================
# 核心功能，必须保证快速且通过。通常用于 CI/CD 流程的第一步。


@pytest.mark.smoke
def test_user_login_success():
    """核心用例：用户登录成功"""
    assert True


@pytest.mark.smoke
def test_create_order_success():
    """核心用例：下单成功"""
    assert True


# ================= 2. 回归测试 (regression) =================
# 包含各种边界情况、异常流、历史 Bug 修复的验证。


@pytest.mark.regression
def test_order_with_invalid_coupon():
    """边界用例：使用失效优惠券下单"""
    assert True


@pytest.mark.regression
def test_login_with_wrong_password():
    """异常流：密码错误登录失败"""
    assert True


# ================= 3. 运行较慢的测试 (slow) =================
# 比如需要等待第三方接口响应、大量数据循环、或者包含 time.sleep 的用例。


@pytest.mark.slow
def test_export_large_data_report():
    """耗时用例：导出百万级海量数据报表"""
    time.sleep(3)  # 模拟耗时操作
    assert True


# ================= 4. 组合使用 (同时贴多个标签) =================
# 一个用例既属于回归测试，又运行得很慢。


@pytest.mark.regression
@pytest.mark.slow
def test_payment_gateway_timeout():
    """三方支付接口超时处理"""
    time.sleep(2)
    assert True
```

## 4. `@pytest.fixture`（固件）系统

### 基本概念

这是 Pytest 的灵魂所在。

通常在测试前，我们经常需要做一些准备工作（比如连接数据库、创建临时文件），测试后需要清理垃圾。

> 核心思想：
>
> ​	所有的**测试用例**在**进行测试之前**，设定**前置准备条件 (Setup)** 和 **后置清理工作 (Teardown)**，即测试环境的**生命周期固化**。

#### 核心机制（依赖注入）

在 Pytest 中，这些都由 **`@pytest.fixture` 固件装饰器** 来搞定一个**测试环境**的**生命周期**。

- 采用**依赖注入**的方式：

  ​	**提前定义一个函数（连接数据库、创建临时文件...）**，并**修饰为一个 `@pytest.fixture` 固件工具**存在，表示这是一个**公共的前置准备条件函数**；

  ​	该 `fixture` 函数**通过 `yield` 生成一个前置条件对象**，可以是任何对象（数据库连接对象、Session 会话对象、文件操作对象...）；

  > ​	用 `yield` 来分割**前置（Setup）**和**后置（Teardown）**是一个绝妙的设计。
  >
  > ​	它利用了 Python 生成器的特性，带来了巨大的好处：**哪怕测试用例在执行过程中崩溃（Assert 失败或者抛出未知的异常），`yield` 后面的清理代码也一定会执行。**

  ​	后续**如果哪个测试函数需要这个前置条件功能**，只需要**把 `fixture` 固件工具的函数名字作为「形参」传给测试函数接收**，Pytest 就会**自动运行它并获取到一个前置准备条件，将 `fixture` 工具函数 `yield` 返回的值传入给测试用例函数中使用即可**。

```python
import pytest

@pytest.fixture
def <fixture 公共工具函数>():
    # 1. Mock 模拟获取一个前置准备条件（数据库连接对象、Session 会话对象、文件操作对象...）
    <前置准备条件> = ...
    
    yield <前置条件> # 2. yield 之前是前置准备，yield 把数据“扔”给测试函数
    
    # 3. 测试结束后自动执行清理逻辑...
    ...

def <test_* 测试用例函数>(<fixture 公共工具函数>): # 此时的 <fixture 公共工具函数> 就是一个对象
    
    # <fixture 公共工具函数>.xxx # 使用 <fixture 公共工具函数> 通过 yield 返回的值进行一系列操作
```

> 整个过程就像 Python 的 `with` 上下文管理器一样，**自动获取前置条件 → 只关心业务逻辑 → 自动清理工作** 的**生命周期**。

#### 核心思想（解耦）

> **环境** 与 **测试用例** 进行**解耦**：
>
> 在 Pytest 的 Fixture 机制下：
>
> - 具体的测试用例**不需要关心**环境是怎么建立的，也不需要关心怎么销毁
> - 测试用例只需要在形参里**声明**：“我需要一个数据库连接（比如参数名叫 `db_conn`）”
> - 至于怎么连、怎么断开，那是 Fixture 的事。这种解耦让测试用例的逻辑变得极其纯粹

##### 执行过程

Pytest 在后台默默为你做了这几件事：

1. **扫描形参**：当 Pytest 准备运行 `test_add_user(db_conn)` 时，它发现参数名叫 `db_conn`
2. **匹配固件**：它会去满世界寻找哪个被 `@pytest.fixture` 装饰的函数也叫 `db_conn`
3. **执行前置**：找到后，先执行该固件中 `yield` 之前的代码
4. **注入传参**：把 `yield` 后面的对象，像送快递一样，塞给 `test_add_user` 函数的 `db_conn` 变量
5. **执行测试**：运行你的测试用例

#### 示例

> 假设要测试“用户操作”功能，测试前必须要“连接数据库，测试后要“断开连接”。

Pytest 提供了一个叫 **Fixture** 的机制来管理这种**生命周期**：

```python
from sqlmodel import create_engine, text
import pytest


# fixture 公共固件工具函数，可以被所有测试用例接收使用
@pytest.fixture
def get_session():
    print("\n[Setup] 模拟连接数据库、获取一个 Session 会话连接...")
    # 获取一个数据库连接
    engine = engine = create_engine(
        url="postgresql+psycopg2://postgres:123456@localhost:5432/sqlmodel_test"
    )

    session = engine.connect()

    # 将 session 会话连接对象返回给外部的测试用例使用
    yield session
    print("\n[Teardown] 清理测试数据，断开数据库连接...")

    # 执行完测试用例后，执行回滚，确保数据干净。同时关闭 session 会话连接对象 与 连接池
    session.rollback()
    session.close()
    engine.dispose()


# 测试用例：通过 get_session 获取数据库连接，并执行插入操作
def test_user_insert(get_session):
    print("正在测试：往用户表中插入一条数据...")

    with get_session as session:
        # 执行测试用例
        result = session.execute(
            text("INSERT INTO public.student(student_name) VALUES('Jack');"),
        )
        print(result.rowcount)
        session.commit()

        assert result.rowcount == 1  # 测试是否成功插入了一条数据


# 测试用例：通过 get_session 获取数据库连接，并执行修改操作
def test_user_update(get_session):
    print("正在测试：修改用户表中的某一条数据...")

    with get_session as session:
        # 执行测试用例
        result = session.execute(
            text("UPDATE public.student SET student_name='Tom' WHERE student_id=107;"),
        )
        print(result.rowcount)
        session.commit()

        assert result.rowcount == 1  # 测试是否成功修改了一条数据
```

当执行以下命令时：

```sh
$pytest -s # -s 允许打印代码里的 print()
```

会看到完整的生命周期：

1. 先执行了 `[Setup]` 前置条件准备
2. 再执行了 `test_create_post` 内部的测试
3. 最后雷打不动地执行了 `[Teardown]` 清理环境

```css
test_demo7.py::test_user_insert
[Setup] 模拟连接数据库、获取一个 Session 会话连接...
正在测试：往用户表中插入一条数据...
1
PASSED
[Teardown] 清理测试数据，断开数据库连接...

test_demo7.py::test_user_update
[Setup] 模拟连接数据库、获取一个 Session 会话连接...
正在测试：修改用户表中的某一条数据...
1
PASSED
[Teardown] 清理测试数据，断开数据库连接...
```

### 核心参数

Pytest 的 `@pytest.fixture()` 提供了如下常用核心参数：

```python
@pytest.fixture(
	scope: str = "function" # <fixture 固件工具函数的作用域>
    autouse: bool = False #  <当前项目中的测试用例是否自动调用并获取它>,
    ...
)
```

#### `scope` 作用域管理

核心描述：在整个测试生命周期中，并不是每一个测试用例函数都需要用到 `@pytest.fixture` 固件工具，那样开销会比较大，所以 Pytest 将 `fixture` 固件的作用域划分为了 4 个等级。

核心要点：**不同的 `scope` 作用域决定了 `fixture` 固件函数的生命周期包含到了不同层级**。即**什么时候开始执行 `Setup` 前置准备条件、什么时候开始执行 `Teardown` 后置清理工作**。

| scope                  | 执行次数                 | 适用场景                                     |
| :--------------------- | :----------------------- | :------------------------------------------- |
| **`function`**（默认） | 每个**测试函数执行一次** | 需要**完全隔离、状态独立、资源可销毁**的场景 |
| **`class`**            | 每个**测试类执行一次**   | **同一个类中的测试方法共享同一份数据**       |
| **`module`**           | 每个**测试模块执行一次** | **模块级别的配置**，如加载一次大文件         |
| **`session`**          | 整个**测试会话执行一次** | **全局资源**，如数据库连接池、全局配置       |

##### `function` 层级（测试用例函数）

核心要点：**`@pytest.fixture` 仅作用**在**单个、具体的测试用例函数中**（默认值）。

核心作用：**每个测试用例函数开始执行前都跑一次 `Setup` 前置准备条件的获取**、函数**执行完毕后跑一次 `Teardown` 后置清理工作**。

```python
@pytest.fixture
def my_fixture():      # 默认 scope="function"
    return "data"

@pytest.fixture(scope="function")
def my_fixture():      # 显式声明，语义更清晰
    return "data"
```

###### 示例

> 常用于**轻量化、完全隔离、状态独立、资源可销毁**的前置数据对象获取（如数据库 Session 会话事务、临时文件资源...）

```python
from sqlmodel import create_engine, text
import pytest


# fixture 公共固化工具函数，可以被所有测试用例接收使用
@pytest.fixture
def get_session():
    print("\n[Setup] 模拟连接数据库、获取一个 Session 会话连接...")
    # 获取一个数据库连接
    engine = engine = create_engine(
        url="postgresql+psycopg2://postgres:123456@localhost:5432/sqlmodel_test"
    )

    session = engine.connect()

    # 将 session 会话连接对象返回给外部的测试用例使用
    yield session
    print("\n[Teardown] 清理测试数据，断开数据库连接...")

    # 执行完测试用例后，执行回滚，确保数据干净。同时关闭 session 会话连接对象 与 连接池
    session.rollback()
    session.close()
    engine.dispose()


# 测试用例：通过 get_session 获取数据库连接，并执行插入操作
def test_user_insert(get_session): # 每一个 session 都是一个独立的会话连接
    print("正在测试：往用户表中插入一条数据...")

    with get_session as session:
        # 执行测试用例
        result = session.execute(
            text("INSERT INTO public.student(student_name) VALUES('Jack');"),
        )
        print(result.rowcount)
        session.commit()

        assert result.rowcount == 1  # 测试是否成功插入了一条数据


# 测试用例：通过 get_session 获取数据库连接，并执行修改操作
def test_user_update(get_session):
    print("正在测试：修改用户表中的某一条数据...")

    with get_session as session:
        # 执行测试用例
        result = session.execute(
            text("UPDATE public.student SET student_name='Tom' WHERE student_id=107;"),
        )
        print(result.rowcount)
        session.commit()

        assert result.rowcount == 1  # 测试是否成功插入了一条数据
```

##### `class` 层级（测试类的方法）

核心要点：**`@pytest.fixture` 作用**在**每个测试类中的每个用例方法**。

核心作用：**每个测试类开始执行前都跑一次 `Setup` 前置准备条件的获取**、所有类方法**执行完毕后跑一次 `Teardown` 后置清理工作**。

```python
@pytest.fixture(scope="class")
def my_fixture():      
    return "data"

@pytest.mark.usefixture(my_fixture) # 为 TestABC 类注入一个 self.my_fixture 固件工具对象
class TestABC:
    
    def test_a(self):
        assert self.my_fixture
        # ...
```

适用场景：

1. **数据库事务管理**：整个测试类使用同一个数据库事务，类结束后回滚
2. **加载大型配置文件**：只需加载一次，类中所有测试共享
3. **启动/停止服务**：如启动一个测试用的 Web 服务器，类结束后关闭
4. **Selenium 浏览器**：同一个浏览器会话执行一个类中的所有测试（保持登录态）

###### 示例

```python
@pytest.fixture(scope="class")
def db_conn():
    print("\n[Setup] 建立数据库连接...")
    conn = {"host": "localhost", "port": 3306}
    yield conn
    print("\n[Teardown] 关闭数据库连接...")

    
class TestDatabase:
    """通过参数注入方式使用 fixture"""
    
    def test_insert(self, db_conn):
        print(f"使用数据库连接: {db_conn}")
        db_conn["status"] = "inserting"
        assert db_conn["host"] == "localhost"
    
    def test_query(self, db_conn):
        print(f"使用数据库连接: {db_conn}")
        # 可以看到，前面的测试方法对 db_conn 的修改会保留
        assert db_conn["status"] == "inserting"
```

##### `module` 层级（模块）

核心要点：**`@pytest.fixture` 作用**在**每个 `.py` 模块文件中的每个测试用例函数、测试类**。

核心作用：**每个 `.py` 模块开始执行前都跑一次 `Setup` 前置准备条件的获取**、**执行完毕后跑一次 `Teardown` 后置清理工作**。

```python
@pytest.fixture(scope="module")
def my_fixture():      
    return "data"


def test_a(my_fixture): # 为测试用例函数注入一个 my_fixture 固件工具对象
    assert my_fixture
        
        
@pytest.mark.usefixture(my_fixture) # 为 TestABC 类注入一个 self.my_fixture 固件工具对象
class TestABC:
    
    def test_a(self):
        assert self.my_fixture
        # ...
```

###### 示例

```python
import pytest


# 定义一个 module 级别的 fixture
@pytest.fixture(scope="module")
def large_dataset():
    """模拟加载大型数据集，整个模块只加载一次"""
    print("\n[Setup] 加载大型数据集 (100万条记录)...")
    # 模拟耗时操作，比如从文件或数据库加载大量数据
    dataset = {
        "users": [{"id": i, "name": f"user_{i}"} for i in range(1000000)],
        "total": 1000000,
        "loaded_at": "2026-07-18 10:00:00"
    }
    
    yield dataset  # 将数据集传递给测试模块
    
    # Teardown: 模块中所有测试执行完后执行
    print("\n[Teardown] 释放大型数据集，清理内存...")


# 使用 module 级别的 fixture（方式一：通过参数注入）
def test_dataset_statistics(large_dataset):
    """测试数据集统计信息"""
    print(f"执行 test_dataset_statistics")
    assert large_dataset["total"] == 1000000
    assert len(large_dataset["users"]) == 1000000


def test_dataset_user_count(large_dataset):
    """测试数据集用户数量"""
    print(f"执行 test_dataset_user_count")
    # 可以看到，large_dataset 是同一个对象，数据被共享
    assert len(large_dataset["users"]) == 1000000


def test_dataset_user_info(large_dataset):
    """测试数据集中的用户信息"""
    print(f"执行 test_dataset_user_info")
    first_user = large_dataset["users"][0]
    assert first_user["id"] == 0
    assert first_user["name"] == "user_0"
```

##### `session` 层级（整个测试任务）

核心要点：**`@pytest.fixture` 作用**在**每个 `.py` 模块文件中的每个测试用例函数、测试类**。

核心作用：**整个测试任务（哪怕有1万个文件）开始前跑一次，全部结束跑一次（常用于全局数据库连接）**。

```python
@pytest.fixture(scope="session")
def my_fixture():      
    return "data"


def test_a(my_fixture): # 为测试用例函数注入一个 my_fixture 固件工具对象
    assert my_fixture
        
        
@pytest.mark.usefixture(my_fixture) # 为 TestABC 类注入一个 self.my_fixture 固件工具对象
class TestABC:
    
    def test_a(self):
        assert self.my_fixture
        # ...
```

### 配合 `conftest.py` 配置文件

#### 什么是 `conftest.py` ？

`conftest.py` 是 Pytest 的**全局本地插件配置文件**。

它是一个具有“魔法”属性的文件：

- **名字是固定的**：必须叫 `conftest.py`，不能改名。
- **自动免导入**：只要你把它放在测试目录中，Pytest 会**自动发现**并加载它。在这个文件里定义的 fixture，该目录及其子目录下的所有测试文件**直接就能用，完全不需要用 `import` 导入！**

#### 分层管理和全局共享

`conftest.py` 的作用域具有**层级继承**的特性。

一个标准的企业级测试目录结构：

```css
my_project/
├── src/                  # 业务源码
└── tests/                # 测试根目录
    ├── conftest.py       # <--- 顶层 conftest：存放全局固件（如：连接数据库、配置初始化）
    ├── test_auth.py      # 可以直接使用全局固件
    │
    ├── user_modular/     # 用户模块测试目录
    │   ├── conftest.py   # <--- 子层 conftest：存放仅该模块需要的固件（如：创建测试用户）
    │   └── test_user.py  # 既能用顶层固件，也能用子层固件
    │
    └── order_modular/    # 订单模块测试目录
        └── test_order.py # 只能用顶层固件，读不到 user_modular 里的固件
```

##### 🎯 核心规律

1. **就近原则**：**子目录的测试文件在寻找固件时，会先在当前的 `test_*.py` 里找**；**找不到**就**去当前目录的 `conftest.py` 找**；再找不到就**一层层往上层目录的 `conftest.py` 找**。
2. **隔离原则**：`order_modular` 目录下的测试**无法**使用 `user_modular/conftest.py` 里的固件。**模块之间互不干扰**。

#### 分层管理哲学

1. **各司其职**：测试文件 (`test_*.py`) 只写测试用例逻辑；环境准备与清理逻辑全部剥离到 `conftest.py` 中。
2. **零耦合导入**：避免了 Python 项目中由于复杂的相对路径导入（`from .. import`）导致的报错。
3. **层次清晰**：全局通用的放顶层，模块独有的放底层。

#### 示例

`conftest.py`：

```python
# conftest.py
import sqlite3
import pytest

# 第一层：全局数据库连接（整个测试期间只执行一次）
@pytest.fixture(scope="session")
def db_engine():
    print("\n[Setup] 🔌 正在建立全局数据库连接集群...")
    # 创建一个内存数据库作为演示
    conn = sqlite3.connect(":memory:")
    cursor = conn.cursor()
    # 前置准备：建表
    cursor.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
    conn.commit()
    
    yield conn  # 把连接对象抛给下一层
    
    # 后置清理：整个测试任务结束时关闭连接
    print("\n[Teardown] 🔌 正在关闭全局数据库连接...")
    conn.close()


# 第二层：具体到每个测试用例的事务游标（每个用例都会独立运行一次）
@pytest.fixture(scope="function")
def db_session(db_engine): # 嵌套 fixture 子层，引用顶层的 fixture
    print("\n[Setup] 📑 开启一个新的数据库事务（Transaction）")
    cursor = db_engine.cursor()
    
    yield cursor  # 把游标给测试用例，用例可以用它增删改查
    
    # 后置清理：不管测试用例是成功还是失败，雷打不动执行回滚！
    print("\n[Teardown] 📑 测试结束，正在回滚（Rollback）事务，确保数据干净...")
    db_engine.rollback()
```

编写 `test_database.py`（测试用例）：

```python
# test_database.py

def test_insert_user_alice(db_session):
    print(" -> 用例 1：正在插入用户 Alice...")
    db_session.execute("INSERT INTO users (name) VALUES ('Alice')")
    
    # 验证是否插入成功
    db_session.execute("SELECT name FROM users WHERE name='Alice'")
    result = db_session.fetchone()
    assert result[0] == "Alice"


def test_insert_user_bob(db_session):
    print(" -> 用例 2：正在插入用户 Bob...")
    db_session.execute("INSERT INTO users (name) VALUES ('Bob')")
    
    # 重点：此时去看数据库里有没有上一个用例的 Alice？
    # 答案是：没有！因为上一个用例结束后事务自动回滚了，Alice 已经消失了！
    db_session.execute("SELECT COUNT(*) FROM users")
    count = db_session.fetchone()[0]
    
    print(f" -> 当前数据库中的总行数：{count}")
    assert count == 1  # 这里如果是 1，说明 Alice 确实被干净地清理掉了
```

# 相关报告

## 生成测试覆盖率报告

Pytest 提供了以下几个插件，可以用来即时生成测试用例的覆盖率报告：

- **`pytest-cov`**：统计测试代码对业务代码的**覆盖率**

> [!NOTE]
>
> 测试覆盖率不只是“跑过多少行代码”，业内通常从四个维度来衡量：
>
> - **行覆盖率**：测试用例执行了多少比例的代码行。这是最直观的指标。
> - **分支覆盖率**：代码中的 `if-else`、`switch` 等逻辑分支是否都被测试到了。比行覆盖率更严格，因为它要求真/假两个方向都要走到。
> - **函数/方法覆盖率**：有多少个函数被测试用例调用过。
> - **条件覆盖率**：复合条件（如 `if (A && B)`）中，每个子条件的真假是否都被覆盖。

### `pytest-cov` 插件使用

核心作用：**该插件主要用于即时生成一个业务代码的测试用例覆盖率**。

```sh
$pytest --cov
```

- **全量测试：并生成一个覆盖率报告**

输出结果：

```css
_____________________________ coverage: platform win32, python 3.14.4-final-0 ______________________________ 

测试用例模块			 代码覆盖行 未执行的代码行	覆盖率
Name                  Stmts   Miss  Cover
-----------------------------------------
tests\__init__.py         0      0   100%
tests\test_demo2.py      10      0   100%
tests\test_demo3.py      19      4    79%	
tests\test_demo4.py      19      1    95%
tests\test_demo5.py      11      1    91%
tests\test_demo6.py      15      0   100%
tests\test_demo7.py      26      0   100%
tests\test_demo8.py       0      0   100%
tests\test_demo.py       12      0   100%
-----------------------------------------
TOTAL                   112      6    95%	# 总覆盖率
```

业界常用的“黄金标准”：

- **80% 行覆盖率**：很多公司把 80% 设为硬性门槛（合并代码的准入条件）。
- **100% 分支覆盖率**：要求极高，常用于金融、医疗、航天等安全关键领域。
- **核心逻辑必须100%**：虽然整体目标可能设为80%，但核心算法和支付逻辑通常会要求全面覆盖。

#### `coverage` 覆盖率报告

`pytest-cov` 插件提供了一个 **`coverage` 指令**，可以用来生成一个**测试报告**。

##### `html` HTML 格式

```sh
$coverage html
```

核心作用：在**本地项目根目录下生成一个 `htmlcov` 目录**，该目录下的 **`index.html`** 就是**本地测试的测试报告**。测试报告中的内容就**是 `pytest --cov` 执行后的测试覆盖率**。

###### 示例

- **`Files`：测试用例文件**

<img src="media/coverage-测试报告.png" style="zoom: 67%;" />

- **`Functions`：测试用例函数**

  ![](media/coverage-测试用例函数.png)

  可以通过点击某个函数查看函数内部的代码测试覆盖情况：

  ![](media/coverage-测试用例函数-代码覆盖情况.png)

  > 关键点：**绿色**的是**已覆盖的代码行**、**红色**的是**未覆盖的代码行**。

- **`Classes`：测试类**

  ![](media/coverage-测试用例类.png)

##### `--cov-report <Type>` 便捷方式

核心作用：代替 `coverage <Type>` 方式，**将其融入到 `pytest` 指令中一次性生成测试用例报告**。

```sh
$pytest -vs --cov --cov-report <Type> # 一行指令搞定

# Type 测试报告的生成类型：html 、json....

# 等价于
$pytest -vs --cov
$coverage html
```

###### `<Type>:tests/htmlcov` 指定目录

**默认**情况下，**`coverage html`、`pytest --cov --cov-report html` 生成的代码覆盖率报告目录会放在 `pytest` 指令执行时的当前所在目录下**。

例如在项目根路径执行 `pytest`，那么 **`htmlcov` 目录就生成在 `/` 项目根路径下**。

如果想让它**生成在指定目录下**，可以使用：

```sh
$pytest -vs --cov --cov-report=html:tests/htmlcov

# html: 生成的报告形式
# tests: 存放的子目录
# htmlcov: 覆盖率报告的子目录名
```

## 生成测试结果报告

Pytest 提供了以下几个插件，可以用来即时生成测试用例的结果报告：

- **`pytest-html`**：一行命令直接生成漂亮的 **HTML 测试报告**
- **`allure-pytest`**：生成**企业级测试用例报告**

### `pytest-html` 本地查看

核心作用：`pytest-html` 是一种**轻量级、本地开发**时**及时查看测试结果报告**的插件。

如果只需要一个简单直观的 HTML 文件，发给同事或者自己在浏览器里看，用 `pytest-html` 插件最合适。它会将所有结果打包成一个独立的 `.html` 文件。

```sh
$pip install pytest-html
```

#### `--html` 生成报告

核心作用：**在本地项目指定目录中生成一个测试结果报告文件**，可以是 `html`、`json`... 等文件类型。

```sh
$pytest --html=tests/report.html --self-contained-html

# 每次敲 pytest --html=tests/report.html --self-contained-html，都会自动在 tests 目录下生成或更新 report.html
```

运行后，双击打开 `tests/report.html` 就能在浏览器中看到带有表格、支持动态过滤（只看失败用例）的测试报告。

> **💡 小贴士：** `--self-contained-html` 这个参数非常重要！它会把 CSS 样式直接内嵌到这一个 HTML 文件里。如果不加它，生成的报告会自带一个额外的 CSS 文件夹，发给别人时很容易样式丢失。

### `allure-pytest` 企业级报告

...

# pytest.ini 全局配置文件

在 Python 测试中，`pytest.ini` 是 `pytest` 框架的**核心全局配置文件**。

核心作用：为了让你**不用每次都在命令行输入一长串参数**，并且能统一团队的测试行为。

## 标准文件结构及常用配置项

- `pytest.ini` 配置文件**必须放在项目根目录**下，且 **`pytest` 指令也必须在项目根路径下执行，否则识别不到 `pytest.ini`**

  ```css
  项目根目录/
  │
  ├── tests/                           # 测试目录
  │   ├── __init__.py                  # 标识为Python包（Python 3.3+ 非必需，但建议保留）
  |	|-- conftest.py                  # pytest插件/夹具/钩子的全局配置文件
  │   ├── test_demo1.py                # 测试文件
  │   ├── test_demo2.py                # 另一个测试文件
  │   ├── test_login.py                # 登录相关测试
  │   └── subdir/                      # 子目录（pytest会递归查找）
  │       ├── __init__.py
  │       └── test_api.py              # 子目录下的测试文件
  │
  ├── src/                             # 源代码目录（可选）
  │   ├── __init__.py
  │   └── calculator.py                # 被测试的业务代码
  │
  ├── pytest.ini                       # pytest配置文件（可选，用于配置默认参数等）
  ├── requirements.txt                 # 项目依赖
  └── run_tests.py                     # 运行测试的入口脚本
  
  
  PS /项目根目录> pytest
  ```

配置内容：**基于 `ini` 格式语法，核心内容配置项都写在 `[pytest]` 节点下**。

一个标准的 `pytest.ini` 模板：

```ini
[pytest]
# 默认的命令行参数，等价于 pytest -v -s  --maxfail=3 --tb=short --cov --cov-report=html:tests/htmlcov --html=tests/report.html --self-contained-html
addopts = 
  -v
  -s
  --maxfail=3
  --tb=short
  --cov
  --cov-report=html:tests/htmlcov
  --html=tests/report.html
  --self-contained-html


# 自定义标记
markers = 
  # 自定义标记，用于标记测试用例
  smoke: 冒烟测试/核心用例 (deselect with '-m "not slow"')
  regression: 回归测试 (deselect with '-m "not fast"')
  slow: 运行较慢的测试用例 (deselect with '-m "not skip"')
  skip: 跳过测试用例 (deselect with '-m "not skip"')
  fast: 快速测试用例 (deselect with '-m "not fast"')

  
# 测试用例的搜索路径，即测试文件存放在哪些目录下
testpaths = tests

# 测试文件名匹配模式，即哪些文件名会被识别为测试文件
python_files = 
  test_*.py 
  *_test.py

# 自定义测试类的命名规则
python_classes = Test*

# 自定义测试函数的命名规则
python_functions = test_*


# 忽略某些不需要扫描的目录
norecursedirs = .* build dist venv .tox .pytest_cache

# 忽略第三方库中指定错误或警告，避免干扰测试结果
filterwarnings =
    # 1. 忽略特定的警告类型（最常用）
    ignore::DeprecationWarning
    
    # 2. 精准忽略：只忽略来自特定模块的特定警告
    ignore:.*Unaligned block.*:UserWarning:sqlalchemy.*
    
    # 3. 严格模式：把某些警告直接当成错误拦截（让测试失败）
    error::ResourceWarning
    
    # 4. 忽略特定第三方库的所有警告
    ignore:::pydantic.*
```

- **`--cov-report=html:tests/htmlcov`**：控制**代码覆盖率**（哪些代码没被测试到）的 HTML 目录位置
- **`--html=tests/report.html`**：控制**用例执行结果**（成功、失败了几个）的 HTML 文件位置（需安装 `pytest-html` 插件）

### 核心配置项详解

我们来拆解一下上面最常用的几个配置项：

#### ① `addopts` (Additional Options)

这是最常用的配置，用来存放**每次运行 `pytest` 都想自动带上的命令行参数。**

- `-v`：打印详细的测试日志（Verbose）
- `--tb=short`：测试失败时，只打印简短的报错信息（Traceback），避免刷屏
- `--maxfail=3`：失败达到 3 个用例就立马停止测试

#### ② `markers` 分组测试标记

在 pytest 中，可以给用例打标签（比如 `@pytest.mark.smoke`），以便**只运行某一类测试**。

如果直接用 `pytest` 会报警告说这个标签未注册。

在 `pytest.ini` 中注册它们，既能消除警告，又能方便团队知道有哪些可用标签。

#### ③ `testpaths` 测试用例路径

告诉 pytest 去哪里找测试用例。

**如果不配置，pytest 会扫描整个项目**（包括各种第三方库的临时文件，非常慢）。

指定 **`testpaths = tests`** 后，它**只会去 `tests/` 文件夹下寻找**。

#### ④ `python_files / classes / functions`

修改 pytest 的“测试自动发现规则”。**默认情况下，pytest 只认 `test_*.py`。**

如果公司的用例命名规范是 `case_*.py`，就可以通过修改这些配置来让 pytest 识别。

### 注意事项

- **编码问题**：如果 `pytest.ini` 文件里写了中文注释（比如上面的模板），确保文件保存为 **UTF-8** 编码

- **不要乱写空行**：在 `addopts` 这类可以换行缩进的配置中，**不要留空行**。

  例如：

  ```ini
  # 正确做法
  addopts = 
      -v
      --tb=short
  
  # 错误做法（会导致解析断开）
  addopts = 
      -v
  
      --tb=short
  ```

- **INI 文件的局限性**：`pytest.ini` 是纯文本文件，**不支持解析环境变量**（如 `$TOKEN`）。

  如果需要动态配置，可能需要考虑 `pyproject.toml` 或 `pytest_custom` 钩子函数。

## `pyright.toml` 中配置

现代 Python 项目中，很多人倾向于把所有工具的配置都集中管理。

`pytest` 同样支持**把配置写在项目根目录的 `pyproject.toml` 文件中**（只需将**节点名改为 `[tool.pytest.ini_options]`** 即可），效果与 `pytest.ini` 完全一致。

```toml
[project]
name = "what2eat"
version = "0.1.0"
description = "一个简单的FastAPI项目"
authors = [
    {name = "huang",email = "1046129660@qq.com"}
]
readme = "README.md"
requires-python = ">=3.14,<4.0"
dependencies = [
    "alembic (>=1.18.5,<2.0.0)",
    "fastapi (>=0.139.0,<0.140.0)",
    "loguru (>=0.7.3,<0.8.0)",
    "httpx (>=0.28.1,<0.29.0)",
    "pydantic-settings (>=2.14.2,<3.0.0)",
    "psycopg2 (>=2.9.12,<3.0.0)",
    "asyncpg (>=0.31.0,<0.32.0)",
    "asyncio (>=4.0.0,<5.0.0)",
    "sqlmodel (>=0.0.39,<0.0.40)",
    "aiosqlite (>=0.22.1,<0.23.0)",
    "uvicorn (>=0.51.0,<0.52.0)",
    "typer (>=0.27.0,<0.28.0)",
    "pytest (>=9.1.1,<10.0.0)",
    "pytest-cov (>=7.1.0,<8.0.0)",
    "pytest-ordering (>=0.6,<0.7)",
    "allure-pytest (>=2.16.0,<3.0.0)",
    "httpx2 (>=2.7.0,<3.0.0)",
    "pytest-html (>=4.2.0,<5.0.0)"
]

[tool.poetry]
packages = [{include = "what2eat", from = "src"}]


[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"


[tool.pyright]
# 开启基本检查，关闭极度严格的类型检查
typeCheckingMode = "basic" 

# 针对性关闭一些烦人的警报：
reportIncompatibleMethodOverride = false  # 关闭类似 __tablename__ 这种重写报错
reportMissingTypeStubs = false            # 第三方库没有类型文件时不报错
reportUnknownMemberType = false          # 允许未知成员类型
reportGeneralTypeIssues = true           # 保留最核心的类型错误提示
# 忽略 SQLAlchemy 的类型检查问题
reportArgumentType = false
reportPrivateImportUsage= false

[tool.pytest.ini_options]
# 默认的命令行参数，
# 等价于 pytest -v -s --tb=short --cov --cov-report=html:tests/htmlcov --html=tests/report.html --self-contained-html
addopts = "-v -s --tb=short --cov --cov-report=html:tests/htmlcov --html=tests/report.html --self-contained-html"

# 测试用例的搜索路径，即测试文件存放在哪些目录下
testpaths = "tests"

# 测试文件名匹配模式，即哪些文件名会被识别为测试文件
python_files = "test_*.py *_test.py"

# 自定义测试类的命名规则
python_classes = "Test*"

# 自定义测试函数的命名规则
python_functions = "test_*"


# 忽略某些不需要扫描的目录
norecursedirs = ".* build dist venv .tox .pytest_cache"

# 忽略第三方库中指定错误或警告，避免干扰测试结果
filterwarnings = [
    # 1. 忽略特定的警告类型（最常用）
    "ignore::DeprecationWarning",
    
    # 2. 精准忽略：只忽略来自特定模块的特定警告
    "ignore:.*Unaligned block.*:UserWarning:sqlalchemy.*",
    
    # 3. 严格模式：把某些警告直接当成错误拦截（让测试失败）
    "error::ResourceWarning",
    
    # 4. 忽略特定第三方库的所有警告
    "ignore:::pydantic.*"
]
```

