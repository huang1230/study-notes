# Web 前端自动化测试

## 什么是测试？

![](media/概念.png)

> 测试其实就是在已经开发完成的软件之上采用**人工或非人工**的方式验证软件是否符合工程预期，是否会造成用户/开发商损失等潜在问题的一种方式。
>
> 大多数情况下，我们编写的前端代码都是开发手工自测，又或是提测后由专门的测试人员手工测试。
>
> 手工测试当然也是没有问题的，但是通过自动化的测试工具，可以更加快速高效且准确定位问题所在。
>
> 自动化测试实际上是运行一段测试代码，去验证目标代码是否满足某个期望。

### 为什么要测试？

目的：及时发现错误，提高代码质量和开发效率，避免存在 BUG 的代码发布上线造成损失。

- **测试自动化的好处在于反馈及时，能够极大地提高前端的开发效率。**

> 在日常开发中，我们经常需要在项目跑起来之后通过打断言 `debugger` 和 `console.log()` 去人工测试某些操作或者流程是否能够正常运行。
>
> 这些需要手动人工测试的操作完全可以使用自动化测试工具来代替。

现有的很多成熟的自动化测试框架完全可以模拟我们的手工操作，使用脚本自动运行测试用例，通常只需要几秒就能给出准确的反馈，同时还能侦听代码变化，自动执行项目中发生了变化的代码对应的测试用例，能够极大提高我们的开发效率。

在公司业务和人员变动都比较快的当下，编写自动化测试脚本的收益越来越高。开发者再也不用害怕引入回归 BUG，也再也不用害怕把代码交给他人维护。有了测试脚本的约束，迭代/重构都能更加从容。

#### 哪些项目适合引入自动化测试？

1. 公共库类的开发维护
2. 中长期项目的迭代/重构
3. 引用了不可控的第三方依赖

### 测试思想

#### TDD 测试驱动开发

**Test-Driven Development（测试驱动开发）**

> TDD 则要求在编写某个功能的代码之前**先编写测试代码，然后只编写使测试通过的功能代码**，通过测试来推动整个开发的进行

#### BDD 行为驱动开发

**Behavior-Driven Development（行为驱动开发）**

BDD 可以让项目成员（甚至是不懂编程的）使用自然语言来描述系统功能和业务逻辑，从而根据这些描述步骤进行系统自动化的测试。

## 测试类型

前端测试主要分为 3 种：**单元测试（Unit Test）**、**集成测试（Integration Test）**、**UI 测试（UI Test）**

测试顺序：

![](media/测试顺序.png)

### 单元测试 Unit Test

常见工具：

- Mocha, Ava, Karma, Jest, Jasmine 等
  - `Mocha` 是生态最好，使用最广泛的单测框架，但是他需要较多的配置来实现它的高扩展性。
  - `Ava` 是更轻量高效简单的单测框架，但是自身不够稳定，并发运行文件多的时候会撑爆 CPU。
  - `Jasmine` 是单测框架的“元老”，开箱即用，但是异步测试支持较弱。
  - `Jest` 基于 Jasmine, 做了大量修改并添加了很多特性，同样开箱即用，但异步测试支持良好。
  - `Karma` 能在真实的浏览器中测试，强大适配器，可配置其他单测框架，一般会配合 Mocha 或 Jasmine 等一起使用。

> 单元测试是最容易实现的：**代码中多个组件共用的工具类库、多个组件共用的子组件等**。
>
> **通常情况下，在公共函数/组件中一定要有单元测试来保证代码能够正常工作。单元测试也应该是项目中数量最多、覆盖率最高的。**
>
> 能进行单元测试的函数/组件，一定是低耦合的，这也从一定程度上保证了我们的代码质量。

### 集成测试 Integration Test

常见工具：

- ReactTestUtils, Test Render, Enzyme, React-Testing-Library, Vue-Test-Utils 等

> 集成测试通常被应用在：**耦合度较高的函数/组件、经过二次封装的函数/组件、多个函数/组件组合而成的函数/组件**等。
>
> 集成测试的目的在于，测试经过单元测试后的各个模块组合在一起是否能正常工作。会对组合之后的代码整体暴露在外接口进行测试，查看组合后的代码工作是否符合预期。
>
> **集成测试是安全感较高的测试，能很大程度提升开发者的信心，集成测试用例设计合理且测试都通过能够很大程度保证产品符合预期。**

### UI 测试 UI Test

> **只是对于前端的测试，是脱离真实后端环境的，仅仅只是将前端放在真实环境中运行，而后端和数据都应该使用 Mock 的。**
>
> UI 测试的自动化程度还不高，大多数还依赖于手工测试。
>
> UI 测试（UI Test）更贴近于我们的开发流程。在前后端分离的开发模式中，前端开发通常会使用到 Mock 的服务器和数据。因而我们需要在开发基本完成后进行相应的 UI 测试（UI Test）。 

### 端到端测试 E2E

> **将整个应用放到真实的环境中运行，包括数据在内也是需要使用真实的。**

# Jest

Jest 是 React 和 Vue 都推荐的一个单元测试工具。它基于 Jasmine 工具做了大量修改并添加了许多新特性。

Jest 是一款优雅、简洁的 JavaScript 测试框架。

Jest 支持 [Babel](https://babeljs.io/)、[TypeScript](https://www.typescriptlang.org/)、[Node](https://nodejs.org/)、[React](https://reactjs.org/)、[Angular](https://angular.io/)、[Vue](https://vuejs.org/) 等诸多框架！

## 初始化

### 安装

#### 项目中

```shell
npm install --save-dev jest
```

#### 全局

```shell
npm install -g jest
```

### 添加 scripts 指令

#### 基础

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

运行 `npm run test` 或 `yarn test` 运行 Jest 对项目中的测试文件进行覆盖率测试。

#### 测试文件命名规范

Jest 规定使用 **`xxx.test.js/ts`** 的命名，当启动 Jest 时会在当前项目中寻找这类文件进行测试操作。

`app.test.js`：

```javascript
import { getCount } from '@/utils'

test('测试 getCount 方法',() => {
    expect(getCount(1,2)).toBe(3)
})
```

## Jest CLI 命令

### 指定文件

#### jest 所有文件

```javascript
jest
```

作用：**默认运行当前项目下所有测试文件。**

#### jest [name] 单个文件

```javascript
jest [文件名]
```

作用：**对指定一个测试文件进行 Jest  测试**。注意： **`[文件名]` 不可以带路径**。

#### --findRelatedTests 多个文件

```javascript
jest --findRelatedTests .\promise.test.js .\demo.test.js
```

作用：**对多个指定路径下的文件进行测试**。

### -t 指定某个测试用例

```javascript
jest -t [testName]
```

作用：**只运行某个 `test()` 或 `describe()` 为`testName`名称的测试用例**。 

### --listTests 列出所有测试文件

```javascript
jest --listTests

/*
C:\Users\10461\Desktop\SkillsWork\Jest\demo\test\promise.test.js
C:\Users\10461\Desktop\SkillsWork\Jest\demo\test\demo.test.js
*/
```

作用：**列出当前项目中所有要准备 Jest 测试的测试文件路径。**

### --showConfig 列出 Jest 配置

```javascript
jest --showConfig
```

作用：**输出 Jest 配置信息。**

### --version 输出版本

```javascript
jest --version

// 29.5.0
```

#### --verbose 输出测试用例结果

```javascript
jest --verbose=[true|false]
```

作用：**是否输出每个测试文件的测试用例的测试结果。**

![](media/--verbose.png)

等价于 `jest.config.js` 配置中的：

```javascript
{
    // 是否层次输出测试用例结果
    verbose: true
}
```

### --watch 监听文件

#### -o/--watch 监听 git 项目文件变化

```json
jest --watch 
jest -o
```

作用：**监听 Git 项目中有改动但未提交的测试文件**。

#### --watchAll 监听所有测试

```javascript
jest --watchAll
```

作用：**监听当前项目下所有测试文件的改动**，一旦文件有改动则会立即启动 Jest 测试。

### 测试覆盖率报告

#### --coverage 输出报告

```javascript
jest --coverage= [true/false]
```

作用：**是否在 Jest 测试完毕后输出测试覆盖率报告**。

等价于 `jest.config.js` 配置中的：

```javascript
{
  // 指示在执行测试时是否应该收集覆盖率信息
  collectCoverage: true,
}
```

#### --coverageDirectory 报告路径

```javascript
jest --coverage=true --coverageDirectory=coverage
```

作用：**若指定 `--coverage` 要输出测试覆盖率报告，则通过 `--coverageDirectory` 参数指定报告文件的存放路径**。

等价于 `jest.config.js` 配置中的：

```javascript
{
    // Jest应该输出其覆盖文件的目录
    coverageDirectory: 'coverage',
}
```

#### --coverageProvider 环境

```javascript
jest --coverageProvider=[ v8 || babel ]
```

作用：**指定 Jest 测试文件编译执行的 JavaScript 版本环境。**

- `v8`：支持 ES6、CommonJS、fs 文件流操作等等
- `babel`：支持 ES6

等价于 `jest.config.js` 配置中的：

```javascript
{
    // 指示应该使用哪个环境提供来检测覆盖率代码
    coverageProvider: 'babel',
}
```

## 配置文件

### 生成基础配置文件

作用：**在当前项目中生成一个 `jest.config.js` 配置文件**，用来配置 Jest 测试框架的行为。

```javascript
jest --init
```

输入此命令后会在命令行窗口出现若干问题，根据问题生成指定配置项：

- `Would you like to use Jest when running "test" script in "package.json"?`
  - **是否在 `package.json` 文件中生成 `test` 测试的 `scripts` 指令**
- `Would you like to use Typescript for the configuration file?`
  - 使用 JS / TS 作为 `jest.config` 配置文件的文件类型
    - **`yes`：`jest.config.ts`**
    - **`no`：`jest.config.js`**
- `Choose the test environment that will be used for testing`
  - 选择 Jest 测试的环境
    - **`node`：一般用于后端服务**
    - **`jsdom`：一般用于前端服务**
- `Do you want Jest to add coverage reports`
  - 是否生成 `jest` 的测试覆盖率报告
    - **通过 `jest --coverage` 生成报告**
- `Which provider should be used to instrument code for coverage?`
  - 使用哪种代码库环境来检测覆盖率的测试代码
    - **`v8`**
    - **`babel`**
- `Automatically clear mock calls, instances, contexts and results before every test?`
  - **是否在每次测试启动时是否清除之前的测试结果**

### `jest.config.js`

```json
module.exports = {
  // 在每次测试前自动清除模拟调用、实例、上下文和结果
  clearMocks: true,

  // 是否输出测试覆盖率报告文件
  collectCoverage: true,
    
  // 测试覆盖率报告文件的存放路径
  coverageDirectory: "coverage",

  // 忽略 Jest 测试查找的目录：node_modules
  coveragePathIgnorePatterns: ['\\\\node_modules\\\\'],
    
  // 测试的环境 [ node || jsdom ]
  testEnvironment: "jsdom",
}
```

#### testEnvironment 测试环境

作用：指明 Jest 要测试的 JavaScript 环境。

- `node`：不包含 DOM 事件、样式等等测试。**只测试 Node.js 支持的方法**
- `jsdom`：不包含 Node.js 支持的方法，用于**测试浏览器环境的 DOM、JavaScript 代码**

##### jsdom 环境依赖包

当 `testEnvironment` 为 `jsdom` 表示要测试 DOM 元素时，需要安装对应的包支持：

```javascript
npm install --save-dev jest-environment-jsdom
```

### 第一个测试用例

```javascript
const { getCount } = require('../demo/demo.js')

test('测试 getCount ', () => {
  expect(getCount(1, 3)).toBe(4)
})
```

注：**`test` 和 `expect` 方法是 `x.test.js` 默认导入的宏方法，不需要额外 `require()` 导入。**

> 也可以显式导入：
>
> ```javascript
> import { expect, test} from '@jest/globals'
> ```

> 运行 `npm run test` 之后，会在命令台输出以下结果：
>
> ![](media/测试结果.png)
>
> - 100 ：表示测试覆盖率 100% 通过

注意：默认情况下，**Jest 仅支持 ES5 写法，若需要使用 ES6 语法，需额外提供相关的 `babel` 插件进行扩充**。

## 引入  babel

若想 Jest 支持 `ES6` 语法，则需使用 Babel 安装指定插件，扩充 Jest 的功能，将 `CommomJS` 语法 转化为 `ESM` 语法。

```shell
npm install --save-dev babel-jest @babel/core @babel/preset-env
```

`babel.config.js`：

```javascript
module.exports = {
  presets: [['@babel/preset-env', {targets: {node: 'current'}}]],
};
```

## 开始使用

### test() 测试用例方法

`test()` 是 Jest 用来**编辑单个测试用例**的方法，在此方法的作用域中可以编写若干个 `expect()` 来测试相关的方法、代码。

- **一个 `test()` 表示一个测试用例**。
- **配合 `expect()` 断言函数来编写测试用例代码的结果匹配**

#### 参数

- **`description`：测试用例的描述**
- **`callback`：回调函数，测试用例的代码组成**

```javascript
test('description',() => {
    //... 测试代码
})
```

#### 别名方法 it()

Jest 为 `test()` 提供了 别名方法 `it()` ，目的是为了提高可读性。

```javascript
it('description', () => {
    // ... 测试代码
})
```

### describe() 分组测试用例

#### 语法

```javascript
describe('a 组',() => {
    test('测试 a.js 文件',() => {
        expect(a()).toBe('a')
    })
})
```

作用：**对多个 `test()` 测试用例方法进行分组。**

注：默认情况下，**一个测试文件会默认有一个全局的 `describe()` 分组方法**。

#### 生命周期钩子

Jest 在每个 `describe()` 分组方法提供了一组生命周期钩子方法，给予我们在一定时机时处理一些操作。

注意：**一定要在包含有 `test()` 测试方法的 `describe()` 中定义钩子函数，否则无效**。

##### beforeAll()

作用：**在全部测试用例执行之前调用。只调用一次**。

```javascript
const store = null
beforeAll(() => {
    console.log('测试用例执行之前，初始化 Store 对象')
    store = new Store({ name: 'store' })
})
```

##### afterAll()

作用：**在全部测试用例都执行完毕之后调用。只调用一次。**

```javascript
afterAll(() => {
    console.log('测试用例都执行结束之后，清除相关依赖')
    store = null
})
```

##### beforeEach()

作用：**在每个测试用例执行之前调用。调用多次。**

```javascript
beforeEach(() => {
    console.log('每次测试用例执行执行，完成一次重置')
    store.setItem('data',null)
})
```

##### afterEach()

作用：**在每个测试用例执行完毕之后调用。调用多次。**

```javascript
afterEach(() => {
	console.log('每次测试用例执行结束之后调用')
})
```

#### 示例

```javascript
export default class Store {
  constructor (name) {
    this.name = name
  }

  setItem (value) {
    this.name = value
    return value
  }

  getItem () {
    return this.name
  }
}

```

```javascript
import Store from './store'

describe('全局分组', () => {
  beforeAll(() => {
    console.log('全部测试用例执行前调用')
  })

  test('测试 store 对象的 get', () => {
    const res = new Store('store').getItem()
    expect(res).toBe('store')
  })

  test('测试 store 对象的 set', () => {
    const res = new Store('store').setItem('name')
    expect(res).toBe('name')
  })

  afterAll(() => {
    console.log('全部测试用例执行结束之后调用')
  })
})
```

#### 作用域

`describe()` 中可以定义子集 `describe()` ，存在一个父子级别的作用域。

- 父级的 `describe()` 中的钩子函数在子级的钩子函数之前执行

```javascript
describe('父级 describe', () => {
  beforeAll(() => {
    console.log('父级的 beforeAll')
  })

  test('测试 A', () => {
    expect('a').toEqual('a')
  })

  describe('子级的 describe', () => {
    beforeEach(() => {
      console.log('子级的 beforeAll')
    })

    test('测试 B', () => {
      expect('b').toBe('b')
    })
  })
})
```

输出：

- 父级的 beforeAll
  - 子级的 beforeAll

## 匹配器

Jest 提供了对 JavaScript 中各类型返回值的对比方法，Jest 会追踪对比方法的返回值来确认失败的测试用例数及路径来补充测试覆盖率，并通过控制台告知。

### expect() 断言方法

作用：**传入要测试的一段代码（函数、值），会返回执行函数的值，可通过匹配器方法进行值对比，最后表示测试用例的执行结果**。

```javascript
test('description',() => {
	// 方法
    expect(getCount(1,2))
    // 值
    expect('add')
})
```

### 匹配方法

- 根据 `expect()` 断言方法的执行结果进行匹配；传入要匹配的值，若一致则测试用例通过，否则失败。

#### 值匹配

##### toBe(value) 通用

作用：**匹配 `expect()`方法的 `value`返回值是否全等**。

```javascript
test('测试 getCount 的值',() => {
    expect(getCount(1,2)).toBe(3)
})
```

- 如果 `getCount(1,2)`的返回值是 3 ，则 `toBe()` 通过，否则不通过。

##### toBeNull() 匹配 null

作用：**匹配`expect()` 的返回值是否为  `null` 值**

```javascript
test('测试值是否为真假值', () => {
  const b = null
  expect(b).toBeNull()
})
```

##### toBeUndefined() 匹配 undefined

作用：**匹配`expect()` 的返回值是否为  `undefined` 值**

```javascript
test('测试值是否为真假值', () => {
  const c = undefined
  expect(c).toBeUndefined()
})
```

##### toBeTruthy() 匹配 true

作用：**匹配`expect()` 的返回值是否为  `true` 值**

```javascript
test('测试值是否为真假值', () => {
  const a = true
  expect(a).toBeTruthy()
})
```

##### toBeFalsy() 匹配 false

作用：**匹配`expect()` 的返回值是否为  `true` 值**

```javascript
test('测试值是否为真假值', () => {
  const d = false
  expect(d).toBeFalsy()
})
```

##### toBeNaN() 匹配 NaN

作用：**匹配`expect()` 的返回值是否为  `NaN` 值**

```javascript
test('测试值是否为真假值', () => {
  const d = NaN
  expect(d).toBeNaN()
})
```

#### 对象/数组

##### toEqual(obj) 基本匹配

作用：**对比 `expect()` 返回的对象、数组是否全等**。**不包括 `undefined`、`null`。**

> 注：**`toEqual()` 会递归比较两者的字段名、值是否相等**。

```javascript
test('测试不包含 undefined、null 的对象、数组', () => {
  const data = {
    a: 1,
    b: 2
  }
  expect(data).toEqual({ a: 1, b: 2 })

  const arr = [1, 2, 3, 4]
  expect(arr).toEqual([1, 2, 3, 4])
})
```

注：`toEqual()` 不会检测对象、数组中 `undefined`、`null` 的成员。

##### toStrictEqual(obj) 精确匹配

作用：对比`expect()`返回的对象、数组是否全等。包括 `undefined`、`null`。

```javascript
test('测试包含 undefined、null 的对象、数组', () => {
  const data = {
    a: 1,
    b: 2,
    c: undefined
  }
  expect(data).toStrictEqual({ a: 1, b: 2 })

  const arr = [1, 2, 3, 4, undefined]
  expect(arr).toStrictEqual([1, 2, 3, 4, undefined])
})
```

> 当测试不通过时，会有对应的行代码、语法提示：
>
> ![](media/测试失败结果.png)

##### toBeInstanceOf(obj) 是否为实例

作用：**匹配 `expect()` 的返回值是否为 `obj` 类的实例对象。**

```javascript
test('测试对象是否为实例',() => {
    const a = { a: 1 }
    expect(a).toBeInstanceOf(Object)
})
```

#### 整数

##### toBeGreaterThan(n) >

作用：**匹配 `expect()` 的返回值是否 > 大于等于 `n`**。

- **`2` > 1 ? true : false**

```javascript
test('测试整数', () => {
  const a = 2
  expect(a).toBeGreaterThan(1)
})
```

##### toBeGreaterThanOrEqual(n) >=

作用：**匹配 `expect()` 的返回值是否 >= 大于等于 `n`**。

- **`1` >= -2 ? true : false**

```javascript
test('测试整数', () => {
  const b = -1
  expect(b).toBeGreaterThanOrEqual(-2)
})
```

##### toBeLessThan(n) <

作用：**匹配 `expect()` 的返回值是否 < 小于 `n`**。

- **`2` < 3 ? true : false**

```javascript
test('测试整数', () => {
  const c = 2
  expect(c).toBeLessThan(3)
})
```

##### toBeLessThanOrEqual(n) <=

作用：**匹配 `expect()` 的返回值是否 <= 小于等于 `n`**。

- **`4` <= 5 ? true : false**

```javascript
test('测试整数', () => {
  const d = 4
  expect(d).toBeLessThanOrEqual(5)
})
```

##### toBe() /toEqual() = 等于

作用：**匹配 `expect()` 的返回值是否 = 等于 `n`**。

- **`0` = 0 ? true : false**

```javascript
test('测试整数', () => {
  const d = 0
  expect(d).toBe(0)
  expect(d).toEqual(0)
})
```

#### 浮点数

##### toBeCloseTo(n) = 相等

作用：

```javascript
test('测试浮点数', () => {
  const f = 0.1 + 0.2
  expect(f).toBeCloseTo(0.3)
})
```

#### 字符串

##### toMatch(n) 是否包含

作用：**匹配`expect()`的返回值是否包含 `n` **。

- **`n` 可以是一段字符串或者是一个 RegExp 正则表达式**

```javascript
test('测试字符串是否包含某个字符', () => {
  expect('JavaScript').toMatch(/Script/)
  expect('JavaScript').toMatch('Java')
})
```

##### toBe() /toEqual() = 等于

作用：**匹配 `expect()` 的返回值是否 = 等于 `n`**。

- **`0` = 0 ? true : false**

```javascript
test('测试字符串是否等于某段字符', () => {
  expect('JavaScript').toBe('JavaScript')
  expect('JavaScript').toEqual('Script')
})
```

#### 可迭代变量

##### toContain(n) 是否包含

作用：**判断 `expect()` 的返回值是否包含 `n`** 

- **`arr.contain(n) ? true : false`**

```javascript
test('测试数组是否包含某个成员', () => {
  const arr = ['Jack']
  expect(arr).toContain('Jack')
})
```

##### toHaveLength(n) 是否可迭代

作用：**判断 `expect()` 的返回值是否有 `.length` 属性，且 `length`  是 `n` 数值。**

- **`value.length && value.length == n ? true : false`**

**注意：对象没有 length 属性。**

```javascript
test('测试返回值是否有 length，且 length 为指定数值', () => {
  const str = '123456'
  const arr = [1, 2, 3, 4, 5]

  expect(str).toHaveLength(6)
  expect(arr).toHaveLength(5)
})

```

#### throw 异常

##### toThrow(value) 是否抛出异常

作用：**判断 `expect()` 的返回值是否抛出了异常。异常可以是任何值，取决于方法中 `throw ` 关键字抛出的值。**

```javascript
test('测试代码是否抛出异常', () => {
  const demo = function () {
    try {
      const a = '1'
      a += 2
    } catch (error) {
      throw new Error(error)
    }
  }

  expect(() => demo()).toThrow(Error)
})
```

### 标识符

#### not 非

作用：**取反，对匹配器方法所预期的测试结果进行取反**。

注：**必须在匹配器方法之前**。

```javascript
test('测试包含 undefined、null 的对象、数组', () => {
  const data = {
    a: 1,
    b: 2,
    c: undefined
  }
  expect(data).not.toStrictEqual({ a: 1, b: 2 })
})
```

> 测试通过！

#### resolves  是否走通过

```javascript
test('测试 resolve reject 标识符', async () => {
  await expect(promise1()).resolves.toBe(true)
})
```

作用：**相当于 Promise 的`then` 方法。当与 `async/await` 配合使用时，表示该 Promise 测试方法的预期结果是 `resolve()` 通过。**

- 注：**若 `Promise` 测试方法不走 `then` ，则测试结果为不通过。**

#### rejects 是否走驳回

```javascript
test('测试 resolve reject 标识符', async () => {
  await expect(promise1()).rejects.toBe('error')
})
```

作用：**相当于 Promise 的 `catch` 方法。当与 `async/await` 配合使用时，表示该 Promise 测试方法的预期结果是 `catch()` 驳回**。

- 注：**若 `Promise` 测试方法不走 `catch` ，则测试结果为 不通过。**

## 测试异步代码

当要测试的函数是异步代码时，Jest 提供了如下方式来测试异步代码的结果：

### Promise

当要测试一个 Promise 方法时，**需 `return` 将 Promise 结果返回给 `test()` 方法**。

注：**`expect()` 断言方法需在 `then/catch` 回调中调用**。

```javascript
function promise1 () {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(true)
    }, 1500)
  })
}

test('测试 Promise 异步任务', () => {
  return promise1().then(res => {
    expect(res).toBe(true)
  })
})
```

### async/await

当使用 Promise 方法时，**使用 `async` 修饰 `test()` 的回调， `expect()` 方法去判断 `await` 执行的 Promise 函数**。

```javascript
test('测试 async/await 异步任务', async () => {
  const res = await promise1()
  expect(res).toBe(true)
})
```

### done() 等待

由于异步代码与同步代码的执行时机不一致，所以可能会造成代码执行到底部时，异步代码还没执行完毕就测试结束了，所以需要  Jest 提供的 `done()` 方法**放到异步代码的最底部，表示必须等待该异步代码执行完毕之后才对结果进行匹配测试**。

```javascript
test('done 方法', done => {
  promise1().then(res => {
    expect(res).toBe(true)
    done()
  })
})
```

### expect.assertions(n) 断言检测

作用：**规定 `test()` 或 `describe()` 测试方法中必须有 `n` 条 `expect()` 断言方法被调用。**

- 注：**如果 `expect()` 调用的次数与 `n` 不同，则测试不通过。**

```javascript
test('done 方法', done => {
  expect.assertions(2)
  expect(true).toBe(true)
  expect(1).toBe(1)
})
```

