# TypeScript

## 介绍

​    TypeScript 是一种由**微软开发**的自由开源的编程语言，在 2015 年后公布，底层由 C++ 实现。TypeScript 支持任意浏览器、任意环境、任意系统。

​    TypeScript 简称 TS，它是 **JavaScript 的一种超集**，本质上是**在 JavaScript 这门语言上增加了可选的静态类型检测和基于类的面向对象编程系统**。它支持了最新的和不断发展的 JavaScript 特性，包括 ECMAScript 2015（ES6） 及789.... 的特性。

> `ECMAScript` 、`JavaScript` 和 `TypeScripte` 三者之间的关系：
> 
> ![](media/ES-JS-TS的关系.png)
> 
> ​    由此图可以看出，**TypeScript 在支持了 ECMAScript 标准的基础上又扩展了自身的一些特性（静态类型检查、类、元编程、接口、泛型...）**，用来弥补 JavaScript 语言本身存在的一些缺陷。
> 
> > TS和JS之间的关系其实就是Less/Sass和CSS之间的关系，TS 可以对 JS 进行扩展、编译转换。

- 中文文档：https://typescript.bootcss.com/index.html

​    TypeScript 在引入编程社区以来，现已成为了应用最为广泛的跨平台语言之一了。

​    TypeScript 起初的目标只是为了成为 JavaScript 的静态类型检查器，并不是取代 JavaScript ，它是为了扩展 JavaScript 语言，使得它未来发展的道路更加坚实、可靠。起初在这方面它的竞争对手主要有 `ESLint、TSLint、CoffeeScript、Flow`...

> - `ESLint`、`TSLint`：与 TypeScript 目标一致，是为了突出 JavaScript 代码编写时的语法错误检查，但它们两个并没有成为 IDE 的工具，而是慢慢与 TypeScript 结合在一起，互帮互助，造就了更为强大的静态类型检查系统。
> - `CoffeeScript`：起初是为了改进 JavaScript 的缺陷，后面慢慢路走歪了，成为了另外一门语言，且势头并不好，渐渐退出了市场
> - `Flow`：Facebook 团队开发的 JavaScript 类型检查工具和 IDE 的工具语言，与 TypeScript 一样，Flow 为 JavaScript 添加了一些额外的语法支持，让 JavaScript 拥有了更充实的类型检查系统，然后在编译时再将其类型检查代码全部清除；由于 Flow 的目标只是成为一个 JavaScript 的附着品，但 TypeScript 是打算成为一个独立的生态系统，所以最后 Flow 也没有干得过 TypeScript 。
>   - 同时，Flow 也是 Vue2源码的类型检查工具，但 Vue3 已经全面转向使用 TypeScript 了。

### 为什么需要 TypeScript？

​    JavaScript 起初只是 `Navigator` 网景公司为了在网页中增加一些动态效果而开发的一个交互性的微小型脚本语言，现如今已经发展成各种规模的前后端应用程序的首选语言，而 JavaScript 语言的发展虽然进行得如火如荼，使用 JavaScript 编写的程序的体积大小、应用领域、逻辑复杂性也随着呈指数式增长，但其本身却并没有用来表达不同代码单元之间的关系的功能，这就使得 JavaScript 开发成为了一项难以大规模管理的任务。

​    例如 JavaScript 没有在代码编译前提供语法、类型检查这一重要的功能，使得我们开发 JavaScript 程序时经常会因为拼写错误、无法理解库 API、在某些地方给了变量、函数预期之外的值而导致发生类型错误，这增加了找Bug 和改Bug 的时间，且 JavaScript 是弱类型的动态编译型语言，需要我们运行代码之后才能知道代码中变量的类型是什么、该接收什么值、语法是否存在错误等等... ；而这些缺陷，现如今流行的解决方案是使用 TypeScript 来处理，TypeScript 提供了一层静态类型检查器，它会在 JavaScript 代码运行之前对 JavaScript 代码进行一次语法、类型检查，在编译时就将程序的错误及时报告出来，让一切错误都扼杀在摇篮之中。

​    因为 JavaScript 的缺陷，使得它一直无法用来编写大型项目，而 TypeScript 提供了接口和类型注解等功能之后，使得 JavaScript 语言可以开始应用于开发大型项目。

​    简单来说就是**因为JavaScript是弱类型, 很多错误只有在运行时才会被发现，而TypeScript提供了一套静态检测机制, 可以帮助我们在编译时就发现错误**。

### TS 和 JS 的区别

| TypeScript （静态类型语言）           | JavaScript （动态类型语言）      |
| ----------------------------- | ------------------------ |
| JavaScript 的超集用于解决大型项目的代码复杂性  | 一种脚本语言，用于创建动态网页          |
| 可以在**编译期间**发现并纠正错误            | 作为一种解释型语言，只能在**运行时**发现错误 |
| 强类型，支持静态和动态类型                 | 弱类型，没有静态类型选项             |
| 最终被编译成 JavaScript 代码，使浏览器可以理解 | 可以直接在浏览器中使用              |
| 支持模块、泛型和接口                    | 不支持模块，泛型或接口              |
| 社区的支持仍在增长，而且还不是很大             | 大量的社区支持以及大量文档和解决问题的支持    |

#### TS 相比 JS 的优势

1、在编译期，更早发现代码错误，减少查找和修改 Bug 的时间

2、程序中任何位置的代码都有代码提示，增强了开发体验

3、强大的类型系统提升了代码的可维护性，使得重构代码变得容易

4、支持最新的 ECMAScript，优先体验最新的语法

5、TS 类型推断机制，不需要在代码中的每个地方都显示标注类型，会在编写代码时自动推断变量的类型，减少开发成本。

除此之外，Vue3 源码使用 TS 重写、Angular 默认支持 TS、React 与 TS 完美结合；TypeScript 已经成为中大型前端项目的首选编程语言。

### 安装、下载工具包

使用 `npm/yarn/pnpm` 全局安装 `typescript` 的环境：

```shell
npm install -g typescript
```

#### 为什么需要工具包？

- 因为 Node.js / 浏览器都不认识 TS 代码，只认识 JS 代码，所以需要借助 TS 自带的工具包先将 TS 转为 JS ，然后才能运行。

![](media/TSC 工具的流程.png)

## tsc 脚手架工具

`tsc` 是 TypeScript 自带的一个脚手架工具，它支持命令行来处理一些项目操作。

### 编译 JS

TypeScript **使用 `.ts` 作为文件后缀名**。全局安装了 `typescript` 之后会自带一个 `tsc` 编译器，它**用来将 `.ts` 代码文件编译成 `.js` 代码文件**。

注：**`tsc` 会额外生成一个同名的 `.js` 文件，运行这个 `.js` 代码文件即可。**

```shell
$tsc index.ts
# index.ts ----> index.js
```

> 此时编译器会从当前目录开始查找 `tsconfig.json` 文件，如果当前目录没有发现该文件，则逐级向父级目录搜索，直到找到为止。

TS 工作流程：

![](media/TS 工作流程.png)

> 由此图可以看出，要想运作`TS`文件，需经过编译成 `JS` 文件之后再经过打包，最后再部署到浏览器上访问。所以 TS 就是一个 JS 的处理器。

### -v 输出版本号

```shell
$tsc -v    
```

### --init 初始化

通过执行 **`tsc --init` 可生成一个 `tsconfig.json` 配置文件**，该配置文件的用处在于**解决 TS 与 JS 之间语法行为的冲突问题**。

> 例如：是否使用 strict 严格模式，是否一定要传入完整个数的函数形参等等...

```shell
$tsc --init
```

默认情况下，它只有 `compilerOptions` 的配置，它会以下模式运行：

- ```javascript
  {
      "compilerOptions": {
        target: es2016 // ES6 语法
        module: commonjs // CommonJS 模块化规范
        strict: true // 严格模式，true: 开启类型检查，false: 关闭类型检查
      }
  }
  ```

### --watch 自动编译

默认情况下，需手动执行 `tsc` 对 TS 文件进行编译，那么可通过 `tsc --watch` **对当前项目的  `.ts` 文件进行监听，保存之后会自动编译成 `.js` 文件**。

```javascript
tsc [--watch|-w]
```

### --noEmitOnError 发出错误

默认情况下，**当 `.ts` 文件发出错误时，还是会照常编译成 `.js` 文件**，虽然可以执行，但这失去了 TS 的意义。所以可在 `tsc` 执行时添加 **`--noEmitOnError`** 参数，表示**若 `.ts` 文件提示语法、类型错误时，会抛出错误，不进行编译**。

```shell
$tsc --noEmitOnError --watch
```

> 可与 `--watch` 组合使用

### --build/-b 构建

作用：**构建 TS 项目，最终生成一个 `.js` 文件**。

```shell
$tsc --build
```

### --project/-p 查找配置

作用：编译器直接在该目录下**查找 tsconfig.json 文件**，如果没找到则报错。

## ts-node 工具包

由于使用 `tsc` 对 `.ts` 文件编译成 `.js` 文件，再通过 `node` 执行 `.js` 文件这样的过程太过繁琐。所以 `Node.js` 推出了 `ts-node` 工具包用来简化这 2 个步骤。

### 安装、下载

```shell
npm install -g ts-node
```

安装成功之后，便可以直接使用 `ts-node` 来运行 `.ts` 代码文件了。

### 运行 .ts 文件

- **`ts-node` 工具不会生成 `.js` 文件，直接运行 `.ts` 文件就可以得到执行结果**。

```javascript
ts-node index.ts
```

注意：**`ts-node`内部其实还是将  `.ts` 转化为了 `.js` 文件，然后再运行 `.js` 文件，只是我们看不见而已**。

## tsconfig.json 配置文件

`tsconfig.json` 配置文件用于解决 TS 与 JS 之间的一些语法行为冲突，通过**配置 `tsconfig.json` 文件来规定 TS 在编译 JS 时的一些行为**。

- 通过访问 https://aka.ms/tsconfig 来查看 `ts.config.json` 相关的配置文档。

> `tsconfig.json` 是 TypeScript 项目的配置文件。如果一个目录下存在一个 `tsconfig.json` 文件，那么往往意味着这个目录就是 TypeScript 项目的根目录。
> 
> `tsconfig.json` 包含 TypeScript 编译的相关配置，通过更改编译配置项，我们可以让 TypeScript 编译出 ES6、ES5、node 的代码。

### 重要的根字段

#### files 编译文件的名称

作用：**设置要编译的文件的名称**。

```json
{
  // 指定需要编译文件 否则默认当前目录下除了exclude之外的所有.ts, .d.ts,.tsx 文件
   "files": ["./src/**/*"]
}
```

#### include 编译文件

作用：**设置需要进行编译的文件，支持路径模式匹配；**

```json
{
  // 指定需要编译文件 否则默认当前目录下除了exclude之外的所有.ts, .d.ts,.tsx 文件
  "include": [
    "src/**/*.ts",
    "src/**/*.d.ts",
    "src/**/*.tsx",
    "src/**/*.vue",
    "types/**/*.d.ts",
    "types/**/*.ts",
    "build/**/*.ts",
    "build/**/*.d.ts",
    "vite.config.ts"
  ],
  // 不编译某些文件
  "exclude": ["node_modules", "dist", "**/*.js"],
}
```

#### exclude 不编译文件

作用：**设置无需进行编译的文件，支持路径模式匹配**。

```json
{
  // 指定需要编译文件 否则默认当前目录下除了exclude之外的所有.ts, .d.ts,.tsx 文件
  "include": [
    "src/**/*.ts",
    "src/**/*.d.ts",
    "src/**/*.tsx",
    "src/**/*.vue",
    "types/**/*.d.ts",
    "types/**/*.ts",
    "build/**/*.ts",
    "build/**/*.d.ts",
    "vite.config.ts"
  ],
  // 不编译某些文件
  "exclude": ["node_modules", "dist", "**/*.js"],
}
```

### compilerOptions 编译配置

作用：用于**配置 `tsc` 在编译期间的一些行为**。

#### 严格模式

默认情况下，**TS 会执行严格模式下的编码，即包含类型、语法检查（`'use strict'`）**；

当**关闭严格模式**时，TS 则会退回到最宽松的 **一切都是 `any`  类型** 的情况，**`any` 表示接收任意类型**，这相当于已经失去了 TS 的类型检查效果，TS 变得毫无意义。

`ts.config.json` 提供了以下 3 个配置，表示不同等级的严格模式：

- **`strict`：是否启用所有严格类型检查选项**

> **默认 `strict: true` ，那么其他所有的类型检查选项都无效。**

- **`noImplicitAny`：仅启用类型检查**

> `noImplicitAny: true`：**需要为变量（实参、形参）声明接收具体的类型，包含 `any`**
> 
> **`noImplicitAny: false`：变量（实参、形参）无需声明类型**

```typescript
// noImplicitAny: true，需生命类型
function greet(person: string,date: Date) {}

// noImplicitAny: false，无需声明类型
function greet(person,date) {}
```

- **`strictNullChecks`：仅启用 `null` 和 `undefined` 的值检查**

> 若 `strictNullChecks` 为 `true`：则**`null` 和 `undefined` 只能赋值给 `null`、`undefined` 或 `void`** 。
> 
> 若 `strictNullChecks` 为 `false`：则**允许变量随意赋值为 `undefined` 或 `null`**。

```typescript
// strictNullChecks: true，变量必须声明为相同类型
let date:undefined = undefined
let obj:null = null

// strictNullChecks: false，可随意为变量赋值为 undefined 或 null
let date:string = undefinedd
let obj:object = null
```

#### target 降级编译

默认情况下，**TypeScript 是以 ES6 语法作为转换目标的**，意思是转换后的 `.js` 代码是 ES6 语法。

而**若想要转换为更低版本的 `.js` 代码语法以做向下兼容**，则可以通过 `ts.config.json` 中的 `target` 配置项来设定：

```javascript
{
    “compilerOptions”: {
        target: 'es5'
    }
}
```

取值：

- **`es[3,5,6]`**
- **`es[2014,2015,2016,2017...]`**
- **`ESNext`**

#### module 模块化

作用：**设置 TS 项目使用的模块化语法**。默认 `es2015` （import/export)。

取值：

- **` commonjs、 amd、system、umd、es2015`**

```json
{
    “compilerOptions”: {
        module: 'es2015'
    }
}
```

#### outputDir 输出路径

作用：当使用 `tsc` 时，**将 `.ts` 文件编译之后的 `.js` 文件输出到指定目录下**。

```json
{
    “compilerOptions”: {
        outDir: './dist'
    }
}
```

#### compileOnSave 自动编译生成

作用：**是否在 `.ts` 文件保存后自动编译生成 `.js` 文件**。

```json
{
   "compileOnSave": true,
}
```

#### 其他重要配置

```json
{
  "compilerOptions": {

    /* 基本选项 */
    "target": "es5",                       // 指定 ECMAScript 目标版本: 'ES3' (default), 'ES5', 'ES6'/'ES2015', 'ES2016', 'ES2017', or 'ESNEXT'
    "module": "commonjs",                  // 指定使用模块: 'commonjs', 'amd', 'system', 'umd' or 'es2015'
    "lib": [],                             // 指定要包含在编译中的库文件
    "allowJs": true,                       // 允许编译 javascript 文件
    "checkJs": true,                       // 报告 javascript 文件中的错误
    "jsx": "preserve",                     // 指定 jsx 代码的生成: 'preserve', 'react-native', or 'react'
    "declaration": true,                   // 生成相应的 '.d.ts' 文件
    "sourceMap": true,                     // 生成相应的 '.map' 文件
    "outFile": "./",                       // 将输出文件合并为一个文件
    "outDir": "./",                        // 指定输出目录
    "rootDir": "./",                       // 用来控制输出目录结构 --outDir.
    "removeComments": true,                // 删除编译后的所有的注释
    "noEmit": true,                        // 不生成输出文件
    "importHelpers": true,                 // 从 tslib 导入辅助工具函数
    "isolatedModules": true,               // 将每个文件做为单独的模块 （与 'ts.transpileModule' 类似）.

    /* 严格的类型检查选项 */
    "strict": true,                        // 启用所有严格类型检查选项
    "noImplicitAny": true,                 // 在表达式和声明上有隐含的 any类型时报错
    "strictNullChecks": true,              // 启用严格的 null 检查
    "noImplicitThis": true,                // 当 this 表达式值为 any 类型的时候，生成一个错误
    "alwaysStrict": true,                  // 以严格模式检查每个模块，并在每个文件里加入 'use strict'

    /* 额外的检查 */
    "noUnusedLocals": true,                // 有未使用的变量时，抛出错误
    "noUnusedParameters": true,            // 有未使用的参数时，抛出错误
    "noImplicitReturns": true,             // 并不是所有函数里的代码都有返回值时，抛出错误
    "noFallthroughCasesInSwitch": true,    // 报告 switch 语句的 fallthrough 错误。（即，不允许 switch 的 case 语句贯穿）

    /* 模块解析选项 */
    "moduleResolution": "node",            // 选择模块解析策略： 'node' (Node.js) or 'classic' (TypeScript pre-1.6)
    "baseUrl": "./",                       // 用于解析非相对模块名称的基目录
    "paths": {},                           // 模块名到基于 baseUrl 的路径映射的列表
    "rootDirs": [],                        // 根文件夹列表，其组合内容表示项目运行时的结构内容
    "typeRoots": [],                       // 包含类型声明的文件列表
    "types": [],                           // 需要包含的类型声明文件名列表
    "allowSyntheticDefaultImports": true,  // 允许从没有设置默认导出的模块中默认导入。

    /* Source Map Options */
    "sourceRoot": "./",                    // 指定调试器应该找到 TypeScript 文件而不是源文件的位置
    "mapRoot": "./",                       // 指定调试器应该找到映射文件而不是生成文件的位置
    "inlineSourceMap": true,               // 生成单个 soucemaps 文件，而不是将 sourcemaps 生成不同的文件
    "inlineSources": true,                 // 将代码与 sourcemaps 生成到一个文件中，要求同时设置了 --inlineSourceMap 或 --sourceMap 属性

    /* 其他选项 */
    "experimentalDecorators": true,        // 启用装饰器
    "emitDecoratorMetadata": true          // 为装饰器提供元数据的支持
  }
}
```

## 基本类型注解

TypeScript 提供了一套很强大的类型系统及类型检查机制，它可以使得 JavaScript 瞬间成为一门强类型语言。

### 语法

TypeScript 的类型注解功能提供了以下语法来**约束变量的类型**：

```javascript
let name: number = 0
```

**约定了 `name` 变量为 `number` 类型，则只能被赋值为 `number` 数值**，否则会报错。

#### 类型推论

TypeScript **在变量初始化赋值、函数定义返回值时会自动进行类型检查，TS 会自动将变量的初始化值、函数的返回值作为两者的类型声明，并以此来检查值接收是否合法**，这种行为就是 TS 自带的**类型推论机制**。

只有以下 2 种场景，类型推论机制有效：

- **当变量初始化赋值时**：

在对变量初始化为**基本类型值**的时候，可以**利用类型推论机制，来省略该变量的类型注解书写**，来提高开发效率：

> 注意：**变量没有赋值时，默认为 `any` 类型**。

```javascript
let age = 12
```

> TS 会对 age 变量进行类型检查，检查出值的类型，并声明为 age 变量的类型：
> 
> ![](media/自动类型检查.png)
> 
> 但是，类型的保护机制还是存在的：
> 
> ```javascript
> age = '' // 会报错
> ```
> 
> 而如果变量的初始化值为对象时，TS 也会做一次类型推论，将对象类型的属性的类型检查出来，并作为对象的类型声明：
> 
> ```javascript
> let obj = { x: 1,y: 2 }
> ```
> 
> TS 会对 age 变量进行类型检查，检查出值的类型，并声明为 age 变量的类型：
> 
> ![](media/自动类型检查2.png)

- **函数 `return` 返回一个值时**：

```typescript
/* @type number */
function add(num1: number,num2: number): number {
    return num1 + num2
}
```

### 基本类型

> 原生 JS 自带的基本类型

- **`string`** 类型
- **`number`** 类型
- **`boolean`** 类型
- **`undefined`** 类型
- **`null`** 类型
- **`bigint`** 类型
- **`symbol`** 类型
- **`object`** 类型
- **`bigint`** 类型
- ...

```javascript
/**
 * TS 内部包含一种类型声明，用于描述变量、函数、对象、数组的类型，同时也用于描述函数参数和返回值的类型
 * 类型推论机制：TS 会根据变量的值自动推断出变量的类型，如果变量没有赋值也没有声明类型，则变量的类型为 any
 * 类型声明语法：let 变量名: 类型 = 值;
 * 默认包含的类型：number、string、boolean、array[]、object、any、void、null、undefined、never、unknown、symbol、bigint、Date...
 * 注意：null 和 undefined 类型可以赋值给 void 类型，但 void 类型不能赋值给 undefined 类型
 */

let a: number = 123; // 数字类型
let b: string = "hello world"; // 字符串类型
let c: boolean = true; // 布尔类型
let d: number[] = [1, 2, 3]; // 数组类型，也可以是 string[]、boolean[]、object[]...
let e: object = { name: "John", age: 30 }; // 对象类型，也可以是 { name: string, age: number }...
let f: any = "any type"; // any 类型，可以赋值为任意类型
let g: void = undefined; // void 类型，表示没有返回值
let h: null = null; // null 类型，表示值为 null
let i: undefined = undefined; // undefined 类型，表示值为 undefined
// let j: never = () => {
//   // never 类型，表示永远不会返回值的函数
// };
let k: unknown = "unknown type"; // unknown 类型，表示未知类型，需要类型断言才能使用
let l: symbol = Symbol("symbol type"); // symbol 类型，表示唯一标识符
let m: bigint = 123n; // bigint 类型，表示任意精度的整数
let n: Date = new Date(); // Date 类型，表示日期对象
```

#### string 类型

- `string` 类型在赋予初始化值时，可以使用模板字符串引用其他变量的值：

```javascript
let name1: string = 'javascript'
let name2: string = 'Coffee-Script'

let str1: string = `The Script is ${name2}, and person is ${name1}`

console.log(str1) // The Script is Coffee-Script, and person is javascript
```

#### null 和 undefined

`null` 和 `undefined` 是一种单独特殊的类型，它的赋值取决于`tsconfig.json` 中是否开启了严格模式（`strict: true/false` ）。

- `strict: true` ：严格模式下【默认】
  
  - **`null` 只能赋值给 `null`**
  
  - **`undefined` ：可以被赋值给 `undefiend` 和 `void 0`**
    
    > `void 0` 是一种历史悠久的写法，它本质上也表示 `undefined`
  
  - 同理：**`void` 类型也能被赋值给 `undefined` 和 `void 0`**

- `strict: flase` ：非严格模式下【不推荐】

> `null` 和 `undefined` 可以被赋值给任意类型
> 
> ```typescript
> let str: string = undefined;
> let num: number =  undefined;
> let bool: boolean =  undefined;
> let u: undefined = undefined;
> let n: null = null;
> let obj: object =  null;
> let big: bigint =  undefined;
> let sym: symbol =  null;
> ```

#### number 和 bigint

虽然`number`和`bigint`都表示数字，但是这两个类型不兼容：

```typescript
let big: bigint =  100n;
let num: number = 6;
big = num;
num = big;
```

> 会抛出一个类型不兼容的 ts(2322) 错误。

### 对象引用类型

#### object 对象基类

- **`object`** 类型是引用类型的基类

```typescript
let obj: object = {x: 1};
```

#### 自定义对象类型

TypeScript 支持**使用 `{}` 对象字面量的形式来描述一个变量对象内部的结构**，让变量在赋值时**能明确知道要传递什么样的数据结构给该类型的变量**：

```javascript
// let 变量名: { 属性名: 类型; 属性名: 类型; ... } = { 属性名: 值; 属性名: 值; ... }

let person: { name: string; age: number,sayHi(): void };
```

此时的 `person` 就是一个**自定义对象类型**，可接受 `{ name,age,sayHi() }` 的内部属性结构。

##### 定义属性/方法

- 自定义对象类型的**属性采用 `属性: 类型`** 的形式，**方法采用 `方法名(): 返回值类型`** 的形式定义：

```javascript
/**
 * 对象字面量类型声明，用于描述对象的结构
 * 语法：let 变量名: { 属性名: 类型; 属性名: 类型; ... } = { 属性名: 值; 属性名: 值; ... };
 *
 * 注意：对象字面量类型声明中的属性名和属性值都是可选的，但至少要有一个属性名和属性值
 *
 * 对象字面量类型的方法时，采用 { 方法名(argument: 参数类型): 函数返回类型; 方法名 : (argument: 参数类型) => 函数返回类型; ... } 的形式
 */
let person: {
  name: string;
  age: number;
  gender?: string; // 可选属性，若不传值，则默认为 undefined
  seyHello(): void;
  sayHi: (name: string) => void;
} = {
  name: "Jack",
  age: 18,
  gender: "male",
  seyHello(): void {
    console.log("Hello I am Jack");
  },
  // sayHi(name: string): void {
  //   console.log(`Hello ${name}, I am Jack`);
  // },
  sayHi: (name: string): void => {
    console.log(`Hello ${name}, I am Jack`);
  },
};
```

![](media/自定义对象类型的结构.png)

> 方法的类型也可以使用 **`方法名: () => 返回值类型`** 的箭头函数形式定义：
> 
> ```javascript
> let person: { sayHello: (name: string) => void }
> 
> person = {
>       sayHello: (name: string) => {
>         console.log(`Hello ${name}`)
>       }
> }
> ```

- 若**在一行代码中指定对象类型的全部属性/方法**，则**采用 `;` 分隔符进行分隔**：

```javascript
let person: { name: string; age: number; sayHi(): void; sayHello: (name: string) => void }
```

- **若一行代码只定义一个对象类型的属性/方法**，则可以**去掉 `;` 分隔符**：

```javascript
let person2: { 
   name: string
   age: number
   sayHi(): void
   sayHello: (name: string) => void
}
```

##### ? 可选属性

- 自定义对象类型的属性，可使用 **`?` 标识符**表示这个**属性可传可不传**：

> 注意：**只有属性可以作为 `?` 可选的**。
> 
> **当自定义对象类型的属性是可选的，则不传实参值时会被定义为 `undefined`。**

```javascript
let person2: {
   name?: string
   age?: number
   sayHi(): void
   sayHello: (name: string) => void
}

person2 = {
    sayHi(){
        console.log('Hi')
    },
    sayHello(name){
        console.log(`Hello ${name}`)
    }
}
```

![](media/自定义对象类型的结构和可选属性.png)

除了 `object` 之外还可以声明为具体的对象类型（数组、函数、对象...）

#### Function 函数类型

##### 定义函数

虽然 JavaScript 有提供 **`function`** 类型，但它本质上是一种对象，所以**不能被定义为基本类型**：

```typescript
let getName: Function 
getName = () => { 
  return 'name'
}

console.log(getName()) // Function
```

- **`Function` 由于是 `object` 的子类，所以利用多态性质，也可以通过 `Object` 类型来定义一个函数**：

```javascript
let getName: Object 
getName = () => {
  return 'name'
}

console.log(typeof getName) // Object    
```

#### 数组类型

在 TS 中，数组有 2 种声明方式：

##### 单层数组

###### [] 方式

```javascript
// 单维数组: 表示数组中只能包含某个类型的值
let arr: number[] = [1, 2, 3];

// 若为 any[] | unknown[] 表示数组中的元素可以是任意类型
let arr3: any[] = [1, "hello", true];
let arr4: unknown[] = [undefined, null, "hello", 123, true];

// 也可以是其他类型
let arr5: undefined[] = [undefined, undefined, undefined];
let arr6: null[] = [null, null, null];

// 联合类型数组：表示数组中的元素可以是多种类型中的一种
let arr7: (undefined | null | string | number | boolean)[] = [
  undefined,
  null,
  "hello",
  123,
  true,
];

// 对象类型数组：表示数组中的元素是对象类型
let arr8: object[] = [
  { name: "Jack", age: 18 },
  { name: "Tom", age: 20 },
];
```

> `number[]`：表示为**一组只有数字的数组**。

###### Array\<number> 泛型

```javascript
let numbers: Array<number> = [1,2,3,4]
```

> **`Array` 是数组的实现类**，TS 提供了 **`<>`** 表示**泛型**，作用是**定义可迭代对象中成员的类型**。

##### 双层数组

###### \[][] 方式

```javascript
let arr2: number[][] = [[1, 2], [2, 3]]
```

> `number[]`：表示为**一个数组中只有数字值数组**。

###### Array\<number[]> 泛型

```javascript
let arr3: Array<number[]> = [[1, 2],[1, 2],[1, 2]]

// interface是接口,后面会讲到
interface Arrobj{
    name:string,
    age:number
}
let arr3:Arrobj[]=[{name:'jimmy',age:22}]
```

> **`Array` 是数组的实现类**，TS 提供了 **`<>`** 表示**泛型**，作用是**定义可迭代对象中成员的类型**。

```typescript
/**
 * 数组类型：数组类型可以赋值为数组，也可以赋值为数组字面量类型声明。它有两种声明方式：
 * 1. let 变量名: 类型[] = [值1, 值2, 值3...];
 * 2. let 变量名: Array<类型> = [值1, 值2, 值3...]; 泛型：Array 是数组的实现类，<> 泛型表示数组中的元素类型，可以是任意类型
 * 注意：数组类型声明中的类型可以是任意类型，包括 any 类型
 */
// 单维数组
let arr: number[] = [1, 2, 3];

// 多维数组
let arr2: number[][] = [
  [1, 2, 3],
  [4, 5, 6],
];

// 若为 any[] | unknown[] 表示数组中的元素可以是任意类型
let arr3: any[] = [1, "hello", true];
let arr4: unknown[] = [undefined, null, "hello", 123, true];

// 也可以是其他类型
let arr5: undefined[] = [undefined, undefined, undefined];
let arr6: null[] = [null, null, null];

// 联合类型数组：表示数组中的元素可以是多种类型中的一种
let arr7: (undefined | null | string | number | boolean)[] = [
  undefined,
  null,
  "hello",
  123,
  true,
];

// 对象类型数组：表示数组中的元素是对象类型
let arr8: object[] = [
  { name: "Jack", age: 18 },
  { name: "Tom", age: 20 },
];

// 泛型：表示数组中的元素可以是任意类型，但必须与声明时的类型一致
let arr9: Array<number> = [1, 2, 3];
let arr10: Array<string> = ["hello", "world"];
let arr11: Array<number[]> = [
  [1, 2, 3],
  [4, 5, 6],
];

// 接口类型：interface 接口类型是一种特殊的对象类型声明，用于描述对象的属性和方法
interface Desktop {
  name: string;
  price: number;
  color?: string;
}

let desktop: Desktop = {
  name: "MacBook Pro",
  price: 9999,
  color: "silver",
};

let arr12: Desktop[] = [{ name: "MacBook Pro", price: 9999, color: "silver" }];
```

### 联合类型

TS 提供了一种**联合类型**，使用 **`|`** 定义，表示**即可以是...，又可以是....** 的类型。它有两种形式：

- **单个变量**时：选择**多种类型的其中一种赋值**

```ts
let arr: number | string[] = ['123']
```

> **`number | string[]`： 表示 `arr` 变量可以是一个数字，也可以是一个字符串，但只能是其中之一**。

- 定义**数组**时，需**使用 `()` 包裹联合类型**，表示**数组中的元素可以是任意类型**， 

```javascript
let arr: (number | string)[] = [1,0,23,'123','5']
let arr: (number | string[])[] = [[1,0,23],'123','5']
```

> **`(number | string)[]` ：表示 `arr` 变量是一个数组，数组中可以包含数字 或者 字符串**。

### 字面量类型

#### 概述

TypeScript 提供了一种**以值作为变量的类型**，**字面量不仅可以表示值，还可以表示类型**，即所谓的字面量类型。

> 字面量：**指变量本身**，例如 字面量 3 ，就是指 3 。**可理解为一眼就能看到的量就是字面量**。

- 字面量类型：**用于描述变量的类型是一个具体的值，以值来声明变量的类型，约束变量只能被赋为这个值**。

目前，TypeScript 支持 3 种字面量类型：**`string` 字符串字面量类型、`number`数字字面量类型、`boolean`布尔字面量类型**，对应的字符串字面量、数字字面量、布尔字面量**分别拥有与其值一样的字面量类型**，具体示例如下：

```javascript
let literval1: "hello" = "hello"; // literval1 的值只能是 "hello"
// let literval4: "hello" = "world"; // 错误，literval4 的值只能是 "hello"

let literval2: 123 = 123; // literval2 的值只能是 123
let literval3: true = true; // literval3 的值只能是 true

const literval5 = "Jack"; // TypeScript 中，默认情况下，const 如果直接赋予默认值，那么 const 也是一个字面量类型，所以 literval5 的类型和值都是 'Jack'
```

> 以上代码中，`'this is a string'` 的类型是 `string`类型，但 `string` 类型不是 `this is a string` 类型。可以说 `this is a string` 是 `string` 的子类型。
> 
> 也就是说：**字面量是一个内置类型的子类，子类可以被赋值为父类，但父类不能被子类赋值**。

#### let 和 const 分析

##### const 常量

- 在 TypeScript 的默认类型检查推断中，**由 `const ` 关键字定义的常量的所属类型直接由给定的字面量值来决定**，所以**常量也是一个字面量类型**。

```javascript
const name = "JavaScript"
// name 的类型就是 JavaScript
```

![](media/const 定义的字面量类型.png)

##### let 变量

- 使用 **`let` 关键字定义字面量**，则需**以某个具体的值作为该变量的类型，用来规定该变量只能被赋予某个值**：

```javascript
let name: "JavaScript" = "JavaScript"
// 如果 name 变量被赋予了其他值，TypeScript 则会报错

let age: 18 = 18
console.log(age) // 18
```

> 在使用 VSCode 时，对字面量类型的变量赋值时，会及时弹出这个变量只允许传入的值：
> 
> ![](media/let 定义字面量类型.png)
> 
> > - **词法/块作用域：`let` 会在它所处的 `{}` 范围内创建一个作用域，只能在它所处的 `{}` 之内访问声明的变量**。
> > 
> > - **暂时性死区：`let` 变量不能在声明之前被读写，直到编译器遇到 `let` 之前的区域都属于暂时性死区，即不能在 `let` 语句之前访问声明的变量，否则报错。**

#### 应用场景

字面量类型常于联合类型一起使用：

- 字面量类型：规定**变量只能接收某个值**
- 联合类型：规定**变量可接收多个可选值**

**通过使用字面量类型组合的联合类型，我们可以限制函数的参数为指定的字面量类型集合，然后编译器会检查参数是否是指定的字面量类型集合里的成员**。

> 通常用于规定一个方法的形参可接受的值：
> 
> ```javascript
> function getNames(prefix: 'Java' | 'Coffee' | 'J' | 'Type' | 'VB',next: 'Script'): string{
> return prefix + '-' + next
> }
> 
> console.log(getNames('Coffee','Script'))
> ```
> 
> ![](media/字面量+联合类型规定函数可传入参数的值.png)
> 
> ![](media/字面量+联合类型规定函数可传入参数的值2.png)

### enum 枚举类型

枚举通常用来定义表示**一组特定含义的常量**。TypeScript 使用 **`enum` 关键字**定义**枚举变量**。

#### 语法

约束：

- **枚举成员属性名首字母大写**
- **枚举类型采用 `{}` 定义，多个值使用 `,`逗号分开**
- 枚举成员只能是**字符串、数字类型的值**

```typescript
enum Status { Success, Error }  // number 类型【默认】【值从 0 开始，且后面的数值必须比前面的大】

enum Color { Red = 'Red', Green = 'Green' } // string 类型 【后面的值必须与前面的值不一样】
```

枚举本身是一种**字面量对象**，可以**通过 `.` 语法来访问枚举成员**。

> 注意：**变量要接收 `enum` 枚举成员值时，必须指定为枚举类型，表示要接收该枚举类型的成员值之一**。

```javascript
let state: Status = Status.Success

function greet(state: Status){}

console.log(Status.Success)  // 0
```

TypeScript 支持数字的和基于字符串的枚举。

#### 数字枚举

> number 类型：enum 枚举类型中的值默认从 0 开始，也可以手动指定值，若手动指定值，则后面的值必须比前面的值大

默认情况下，`enum` 有 2 种赋值方式：

##### 隐式赋值

```typescript
enum Status { Success, Failed, Loading, Rejected }

/** Status 枚举类型会生成两份映射：
-- [名称]:[值] 普通映射
{
  Success: 0,
  Failed: 1,
  Loading: 2,
  Rejected: 3
}

-- [值]:[名称] 反向映射
{
  '0': 'Success',
  '1': 'Failed',
  '2': 'Loading',
  '3': 'Rejected'
}
 */

console.log(Status.Success) // 0
console.log(Status[0]) // Success
console.log(Status['Success']) // 0
```

`enum` 枚举最终会生成一个可迭代的 Object 对象，若不显式指定值，则**枚举成员的值默认为从 0 开始自增的数值，字面量则作为成员的 `key` 键**。

对应 JS 的源码：

```javascript
"use strict";
var Direction;
(function (Direction) {
  Direction[(Direction["Success"] = 0)] = "Success";
  Direction[(Direction["Failed"] = 1)] = "Failed";
  Direction[(Direction["Loading = 2)] = "Loading";
  Direction[(Direction["Rejected"] = 3)] = "Rejected";
})(Direction || (Direction = {}));
var dir = Direction.NORTH;
```

##### 显式赋值

- 通过 **`=` 字符为 `enum` 成员赋予默认值，且后面的数值必须比前面的数值成员大**

```typescript
enum Status { Success = 1, Failed = 2, Loading = 3, Rejected = 4 }

console.log(Status) // { Success: 1, Failed: 2, Loading: 3, Rejected: 4 }
```

#### 字符串枚举

- **字符串枚举没有自增的默认值**，所以必须**显式设定默认值**：

```typescript
enum Status { Success = 'S', Failed = 'F', Loading = 'L', Rejected = 'R' }

console.log(Status) // { Success: 'S', Failed: 'F', Loading: 'L', Rejected: 'R' }
```

#### 注意点

注意：枚举类型在导出的时候不能作为一个对象中的属性导出：

```typescript
enum Status {}
export default {
    Status
}
// 这是不允许的

export enums Status {} // 这是可行的。
```

### & 交叉类型

交叉类型是指将**多个类型合并为一个类型**的方式，采用 **`&`** 符号连接，**新类型将具有所有被合并类型的特性**。意为 `A + B -> C`

语法：

- `type C = A & B`

注意：**& 交叉类型通常用于多个对象类型之间的合并，例如 `type` 、`interface`... ；不能被定义为基本类型(string\number...)，因为基本类型之间没有交集**。

```typescript
// let intersection1: number & unknown; // 错误，number 和 string 没有交集

interface Person {
  name: string;
  age: number;
}

interface Contact {
  email: string;
  address: string;
}

interface Behavior {
  hello: (name: string, email?: string) => void;
}

type Employee = Person & Contact & Behavior; 
// Employee 类拥有了 Person、Contact、Behavior 三个类型的属性和方法

let jack: Employee = {
  name: "Jack",
  age: 18,
  email: "jack@gmail.com",
  address: "Beijing",
  hello: (name: string, email?: string): void => {
    console.log(
      `hello, i am ${name}, you can through the ${email} to contact me!`,
    );
  },
};
console.log(jack);
jack.hello(jack.name, jack.email);
```

### any 类型

`Any` 意为 `anything` 【任意的事物】。

TypeScript **使用 `any` 类型来表示一个变量的类型是不确定的，可以是任意值**，相当于失去了 TypeScript 的类型保护。所以**一般情况下不推荐使用 `any`！**

#### 定义

- 当变量被定义为 `any` 类型时，它的表现与原生 JS 一致，只会在运行时才去检测值是否合理：

```javascript
let something: any = undefined

// 它可以是任何值
something = '123'
something = 123
something = true

// 也可以当做函数调用，但只有在运行期间才知道是否是函数类型
something()
```

而在 `.ts` 文件中以下 2 种行为会被默认隐式赋值为 `any`类型：

- **变量不声明类型，也不声明值**：

```javascript
let name; 
// 原生 JS ：默认赋值为 undefined
// TS：默认赋值为 let name: any = undefined
```

- **函数形参不声明接收类型**：

```javascript
function getName(name) {}

// function getName(name: any) {}
```

### never 类型

`never`：表示**永远不会发生的类型**。在 TS 底层中，通常表示**函数不会正常返回，变量永远不可能有值**。

- `never` 只能赋值给 `never`，不能被赋予其他值。

> 基本概念：`never` 可以理解为现实世界中的 0 ，即不可能发生的事。

#### 应用场景

- 可能会抛出异常的函数，该函数可能会抛出各种异常，永远不会有 `return ` 返回值

```typescript
function throwError(message: string): never {
  throw new Error(message);
  // 永远不会执行到 return
}
```

- | 联合类型中：

```typescript
// never 在联合类型中会被忽略
type T1 = string | never; // 只会是 string 值
type T2 = number | never; // 只会是 string 值

// 多个 never 合并为一个 never
type T3 = never | never; // never
```

- & 交叉类型中：**`never` 会覆盖 & 交叉类型中的其他类型，所得类型为 `never`**

```typescript
type T1 = string & never; // never
type T2 = never & number; // never
```

##### 类型过滤

表现在泛型中，用于**判断泛型 `T` 是否为合理的值，否则为 `never` 永不赋值**

> 这种写法，是用于更为严谨的类型检查。

```typescript
type Person<T> = T extends string ? T : never
// 表示为：泛型 T 是否为 string 类型，若是则赋值，否则过滤掉其他类型，不给 Person 类型赋值

// 反过来也是一样的：
type Person<T> = T extends null || undefined ? never : T;
// 若泛型 T 是 null/undefined，则过滤掉，不给赋值
```

### unknown 类型

`unknown` 类型是TS 3版本中引入的一种安全版本的 `any` 类型。它表示**不知道变量的类型**，但是在赋值前必须进行类型检查或类型断言。

特点：

- **`unknown` 类型可以接收任意类型值【同 `any`】，但是不能被赋值给其他类型（除了 `any` 和 `unknown`）**。

```typescript
let unknown1: unknown = 123;
unknown1 = "hello";
unknown1 = true;
unknown1 = null;
unknown1 = undefined;

function unknownFn(): unknown {
  return "hello";
}

// let n2: number = unknown; // 错误，unknown 类型不能被赋值为其他类型
let n3: any = unknown1; // any 类型可以赋值为 unknown 类型
```

#### `unknown` 与 `any` 类型的区别

- **`any` 类型不会进行安全检查，但 `unknown` 类型必须进行安全检查，并完成类型收窄才能使用**

> 在使用上，**优先使用 `unknown` 而不是 `any`**。

```typescript
/*
any 和 unknown 的区别：
1. any 类型可以赋值为任意类型的值，包括 null 和 undefined，而 unknown 类型只能赋值为 null 和 undefined
2. any 类型可以赋值为其他类型，而 unknown 类型不能赋值为其他类型
3. any 类型可以调用任意方法，而 unknown 类型不能调用任意方法，必须先进行类型检查
*/

// any -- 完全关闭类型检查，只在使用时进行类型检查
let any1: any = 123;
any1 = "hello";
any1 = true;
// any1.doSomeThing(); // 编译通过，但运行时会报错

// unknown -- 需要进行类型检查
let unknown2: unknown;
unknown2 = "hello";
unknown2 = true;

// unknown2.doSomeThing(); // 编译错误，unknown 会在使用前会进行类型检查，需使用类型收窄才能使用它
// 先确保类型安全
if (typeof unknown2 === "function") {
  unknown2();
}

// 类型收窄为 Date 类型后才能调用 Date 的方法
if (unknown2 instanceof Date) {
  unknown2.getFullYear();
}
```

综上所述，可以把 **`unkown` 理解为需进行类型检查的 `any`**，并通常会配合**类型收窄**使用。

#### 与其他类型的交互

- | 联合类型中：**`unkown` 会覆盖其他类型，即使被赋予联合类型中的其他类型，最终变量的类型也会是 `unkown`**。

```typescript
let unknown3: unknown | number; // unknown
unknown3 = 123;

let unknown4: any | unknown; // any，any 的范围比 known 大，所以 any 会覆盖 unknown
```

- & 交叉类型中：unknown 类型会被忽略，因为 unknown 类型不能被赋值为其他类型

```typescript
let unknown4: string & unknown;
unknown4 = "hello"; // string
```

### 元组 Tuple 类型

描述：**元组（Tuple） 是数组的另一种表现形式**，它**会创建一个数组**，并声明**约束该数组具体有多少个元素，对应索引下数组元素的类型是什么**，以此达到严谨的目的。

语法：采用 **`let 变量名: [类型1, 类型2, 类型3...] = [值1, 值2, 值3...]`** 的形式定义：

> 例如：一个地图的经纬度表示，一般必须使用一个长度为 2、数值类型的数组：

```typescript
let position: [number,number] = [36.156,114.526]

// 赋值时，元素的顺序也必须按照定义类型时的顺序赋值
let obj: [string, number, boolean] = ['jack', 16, true]; 
// 只能是按照 [0]: string, [1]:number, [2]:boolean 的元素顺序进行赋值，否则报错。
```

但注意，它还是能调用数组的 `push`、`shift` 等 api 操作数组：

```javascript
console.log(position.push(1))
console.log(position) // [ 36.156, 114.526, 1 ]
```

> 元组类型**只能表示一个已知元素数量和类型的数组，长度已指定，越界访问会提示错误**。如果一个数组中可能有多种类型，数量和类型都不确定，那就直接`any[]`
> 
> ```javascript
> let position: any[] = [36.156,114.526]
> ```

#### 解构赋值

元组类型也是支持被解构赋值的，通过 **`[key,key] = [value,value]`** 的方式，**定义一个跟元组同长度的数组，将元组的值提取出来作为数组成员的 `value` 值，而`key` 则是数组中定义的变量名**：

```javascript
let group: [number, string] = [1, 'Jack']

let [id, _name] = group
console.log(id, _name) // 1 Jack
```

#### ? 可选元素

元组类型**默认情况是必选**，即必选传入实参值的，但也**支持元组中某个成员是可选的**，即可传可不传。

- 通过 **`[number,string?]`** 的形式定义：

```javascript
let group2: [number,string?]

group2 = [1, 'jack']
group2 = [2]
```

#### ...剩余元素

元素类型可在**元组最后一个元素**定义为 **`...X` 剩余元素**，且**`X`必选声明为数组类型**。

- **...剩余元素代表数组是放开的，可以由 0 或 多个额外的元素。**

```javascript
let group3: [number,...string[]]
```

> `[number,...string[]]` 表示**有一个 `number` 类型的元素或任意数量的 `string` 类型元素**的元组。

#### 只读元组

TypeScript 3.4 引入了对元组进行只读的权限控制支持。使用 **`readonly`** 关键字来控制，表示**该元组是一个只读的，值不可被修改**。

注意：**`readonly []` ：只读元组，可以修改元组本身的指向，但不能修改只读元组内的元素值**。

```javascript
let group_2: readonly [number, boolean] = [1, false]

group_2 = [1, true] // 可以修改元组本身的指向

group_2[0] = 2 // Error 报错，只读元组中的元素是不可被修改的
```

## 函数类型注解

TypeScript 提供了一组语法来为 Function 函数约束类型检查。包括**形参的类型、返回值的类型**。

> 注意：函数类型注解中的参数类型和返回值类型都是可选的，如果不指定参数类型，则默认为 any 类型，如果不指定返回值类型，则默认为 void 类型

### 语法

#### `function` 语法

```typescript
function getPerson(id: number, name: string): object {
    return {}
}
```

> 定义 `getPerson()` 的方法必须**形参 `id` 和 `name` 必须传入 `number` 和`string` 类型实参值** ，最终**返回 `object` 类型的返回值**。

#### 箭头函数

```typescript
const add = (): number => {
    return 0
}
```

> 定义 `add` 方法无参，且**必须返回 `number` 数值**。

#### 函数表达式

```typescript
// 无参，返回值 string 类型
const check: () => string 
check = () => {
    return ''
}

// 形参： prefix: number 类型，last: string 类型
// 返回值： number 类型
const check2: (prefix: number, last: string) => number 
check2 = (prefix,last) => {
    return 0
}

let check32: (prefix: number, last: string) => number
```

> 注意：当函数是函数表达式声明的方式时，可以通过 **变量类型注解的形式声明函数的形参类型及返回值类型**。

### void 类型 （没有返回值）

TypeScript 中的函数有 2 种状态：

- 有返回值：

```typescript
function hello(): number {
    return 0
}
```

> **函数必须使用 `: number` 声明返回值类型，且函数体内必须含有 `return`  返回 `number` 数值**。

- 没有返回值：**若函数没有返回值，则将函数类型注解声明为 `void` 类型，同时不能存在 `return` 语句**

```typescript
function hello(): void {
    console.log('void 函数')
}
```

### 形参

#### ? 可选参数

- 通过 **`?`** 标注函数的**形参是可传可不传**的：
  
  > **可选参数若不给定默认值，则为 `undefined`**

```typescript
function forItem2(prefix?: string, last?: string): void { 
  console.log(prefix + ': ' + last)
}

forItem2()
forItem2('Java')
forItem2('Java', 'Script')
```

> 注意：**可选参数必须都定义在必选参数后面**。

#### 默认值

- 通过 **`= ` 为函数的形参赋予默认值**：

```typescript
function forItem(name: string = '123'): void {}

forItem('123',1,2,3,4,5)
```

#### ...剩余参数

> 当函数的参数列表中最后一个参数是 ... 时，表示该函数可以接受任意数量的参数，且这些参数的类型都是类型 x

- 使用 **`...` 表示函数的形参准备接收传入的剩余实参值，都存为一个可迭代的数组、对象**：

> 注意：**`...` 会变成一个数组，故必须使用 类型检查约束数组成员的值类型**。

```typescript
function forItem(name: string,...items: number[]): void {
  items.forEach(item => { 
    console.log(item) // 1,2,3,4,5
  })
}

forItem('123',1,2,3,4,5)
```

> 注意：**...剩余参数必须都定义在必选参数后面**。

##### 元组限制

当函数的形参是 `...` 剩余参数形式时，**可额外使用`元组 Tuple 类型` 为 `...` 剩余参数规定传入的形参个数、顺序、类型**。

```typescript
function addPerson(...args: [string, number]): void {
  console.log(`Person info: name: ${args[0]}, age: ${args[1]}`)
}

addPerson('ad',5)
```

### 函数重载

函数重载指的是**方法名相同、形参、返回值不同**，可以此定义多个同名函数。

```typescript
function add(a: number, b: number): number;
function add(a: string, b: string): string;
function add(a: string, b: number): string;
function add(a: number, b: string): string;
function add(a: Combinable, b: Combinable) {
  // type Combinable = string | number; 类型收窄
  if (typeof a === 'string' || typeof b === 'string') {
    return a.toString() + b.toString();
  }
  return a + b;
}
```

## interface 接口

在面向对象语言中，**接口（Interfaces）是一个很重要的概念，它是对行为的抽象，而具体如何行动需要由类（classes）去实现（implement）**。

TypeScript 中的接口是一个非常灵活的概念，**除了可用于[对类的一部分行为进行抽象]以外，也常用于对「对象的形状（Shape）」进行描述**。

> **当一个类型被使用多次**时，可以使用 **`interface` 接口来抽象出一个类型的必要参数**，达到**复用**的目的。
> 
> 也可以理解为，TS 中接口的作用就是**为对象类型声明类型结构**。

### 语法

- **使用 `interface` 关键字定义接口类型**
- **接口名称首字母大写，采用驼峰式**
- **一行编写一个属性/方法，可采用 `;`分隔符，不用也行**

>  接口会作为一个**独立的对象类型存在**，可以**单独定义在一个 `.xxx.d.ts` 文件中**给**其他文件引入复用、实现重写**等操作。

`index.d.ts`：

```typescript
interface Person {
  name?: string; // 可选属性
  age: number;
  sayHi: () => void;
  sayHello(): void;
  getName?(): string; // 可选方法
}
```

> 定义了一个接口，该接口类型含有 `name` 、`age` 属性，`sayHi()` 和 `sayHello()` 方法。

实现：

- 变量接收

```typescript
let person2: Person = {
  name: "Tom",
  age: 18,
  sayHi: () => {
    console.log("Hi");
  },
  sayHello: () => {
    console.log("Hello");
  },
  getName: () => {
    return "Tom";
  },
};
```

- 类通过 `implements` 实现

```typescript
class PersonClass implements Person {
  name: string;
  age: number;
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
  sayHi(): void {}
  sayHello(): void {}
}

let person: PersonClass = new PersonClass("Tom", 18);
```

#### 可选属性

接口若为属性定义了 `?` 可选符，代表**该属性可实现也可不用实现**。若**不实现，则可选属性的值为 `undefined`。**

```javascript
interface ReadOnly1 {
  name?: string; // 可选属性
  age: number;
  getName?(): string; // 可选方法
}

class read implements ReadOnly1 {
  name?: string
  age: number 
  constructor(name?: string, age: number) {
    this.age = age
  }
}

let R: read = new read('Jack', 18)

console.log(R) // read { age: 18 }
```

#### 只读属性

接口支持使用**`readonly` 关键字来修饰属性**，代表**只能在实现接口的类在创建实例对象时赋予初始化值**。

注意：**接口被具体类实现后，若不给继承接口来的属性也添加上 `readonly` 修饰符，那么是可以通过方法修改接口的只读属性的**。

```javascript
interface ReadOnly1 { 
  name?: string
  readonly age: number
}

class read implements ReadOnly1 {
  name?: string | undefined
  readonly age: number //此处若不添加 readonly 属性，那么 read 类是可以通过方法修改 age 属性值的
  constructor(name: string, age: number) {
    this.age = age
   }
}

let R: read = new read('Jack', 18)

console.log(R) // read { age: 18 }

// 注意： readonly 关键字无法作用在 let/const 变量接收形式
let read2: ReadOnly1 = {
    name: 'a',
    age: 16
    // readonly age: 18 错误，readonly 不支持写在字面量对象上
}
```

### 实现接口

变量实现一个接口类型时，**直接使用类型注解的语法**进行实现即可：

```typescript
let person: Person = {
    name: 'Jack',
    age: 18,
    sayHi() {
        console.log('Hi')
    },
    sayHello(){
        console.log('Hello')
    }
}
```

![](media/接口类型的实现.png)

### 自动合并

Typescript 规定可以**同时声明多个同名`interface` 接口**，并将它们的**属性/方法合并在一起**形成一个接口。

```typescript
interface Computer {
  name: string;
  price: number;
}

interface Computer {
  version: string;
  speed: number;
}

let computer: Computer;
computer = {
  name: "MacBook Pro",
  price: 12999,
  version: "M1",
  speed: 3.2,
};
```

### extends 继承接口

当 A、B 两个接口之间**具有相同的属性、方法**时，**可以将公共的属性、方法抽离出来**，并让接口通过使用 **`extends` 继承**来达到**复用接口**的目的。

假设 A 接口有以下属性：

```typescript
interface A {
    x: number
    y: number
}
```

`B extends A`：

```typescript
interface B extends A {
    z: number
}
```

此时 B 具备了自己的属性 `z` 之外，还具备了 A 接口的属性 `x、y`。

```typescript
let b: B = {
    x: 1,
    y: 2,
    z: 3
}
```

### 索引签名类型（动态扩展属性）

当**无法确定接口中包含有哪些属性或对象可能有任意多个属性时**，可以使用**索引签名类型**语法来帮助我们**动态扩展具体类对象的属性结构**。

作用：**定义键占位符和键值类型，随着对象属性的添加来动态赋值类型**。

```typescript
interface Key2 {
  [key: string]: string | boolean | number | undefined | null
}
```

```javascript
let key2: Key2 = {
  name: 'key',
  age: 18,
  six: true
}
```

### & 交叉类型

TypeScript 提供了交叉类型：**功能类似于接口继承**，它用于**组合多个类型为一个类型（常用于对象类型）**。

简单理解：**将 A 和 B 类型组合成一个 C 类型，C 类型同时包含了 A、B 类型的所有属性/方法**。

#### 语法

- **使用 `&` 定义，`&`：表示 和**

```typescript
interface A_ {
  name: string
}

interface B_ {
  phone: string
}

type C = A_ & B_  // C 类型同时拥有了 A 类型 和 B 类型的所有属性/方法

let c_: C = { name: 'Jack', phone: '17674123978' }

console.log(c_) // { name: 'Jack', phone: '17674123978' }
```

也可以配合类型别名完成继承：

```typescript
type XY = { x: 1,y: 2 }
type XYZ = XY & { z: 3 }
```

#### 交叉类型与接口的区别

接口继承与交叉类型的作用都是**可以实现一组对象类型的组合集成**。

而不同点在于当组合的对象类型中**含有同名属性**时：

- **接口：接口继承时，若含有同名属性，则会报错（类型不兼容）**

```typescript
interface _A_ { 
  name: string
}

interface _B_ extends _A_{  // Error 报错，B 接口的 name 属性不可覆盖 A 接口的 同名属性 name
  name: number
}
```

- **交叉类型：看同名属性的类型是否冲突**
  
  - **类型相同**：合并后类型**不变**
  
  ```typescript
  interface A {
    name: string;
    age: number;
  }
  
  interface B {
    name: string;
    height: number;
  }
  
  type C = A & B;
  // 结果: { name: string; age: number; height: number; }
  ```
  
  - **类型不同但不冲突**：合并为一个**复杂的子类型**
    
    - **对象**类型：当两个接口的同名属性都为对象类型时，会发生**合并**
    
    ```typescript
    interface G {
      details: {
        name: string;
        age: number;
      };
    }
    
    interface H {
      details: {
        age: number; // 两者都有 age，且都为 number 类型。若此处不是 number 类型，则 age 会合并为 never
        gender: string;
      };
    }
    
    let I: G & H; // 合并后的类型为：{ details: { name: string; age: number; gender: string; } }
    I = {
      details: {
        name: "Tom",
        age: 18,
        gender: "1",
      },
    };
    console.log(I); // { details: { name: 'Tom', age: 18, gender: '1' } }
    ```
    
    - **函数**类型：当两个接口的同名属性都为函数类型时，会发生**函数重载**
    
    ```typescript
    interface A {
      process(value: string, age: number): string;
    }
    
    interface B {
      process(value: string): string;
    }
    // 需要注意同名函数之间的参数类型，不能有冲突，例如接口 A 或 B的value不能是number类型
    
    type C = A & B; // process(value: string, age: number): string
    let c: C = {
      process(value: string): string {
        return "1";
      },
    };
    ```
  
  - **类型不同且冲突**：最终为一个 **`never` 类型**，属性**赋值时会报错**（`never` 不能被赋予正常值）
  
  ```typescript
  interface A {
     name: string;
  }
  
  interface B {
     name: number
  }
  
  let C: A & B // { name: never }
  
  // 由于 string 和 number 类型冲突，虽然最终会合并为一个 number | string 的联合类型，但变量的值不可能又是 number 又是 string，所以最终结果实际上为 never 类型。
  
  // 同理，如果接口 A 的 name 类型为基本类型（number\string...），而接口 B 的 name 属性类型为 object，那么两者也是冲突的，最终结果也实际为 never 类型
  
  interface D {
      name: string
  }
  
  interface E {
      name: {
          firstName: string;
          lastName: string
      }
  }
  
  let F: D & E // { name: never }
  // Error: 不能将类型“{ firstName: string; lastName: string; }”分配给类型“string”
  ```

## type 类型别名

TypeScript 提供了类型别名的概念：**当一个类型的声明编写很繁杂且复用性很高的时候，可以使用类型别名创建一个该类型的引用，给其它变量进行复用**。

- 创建一个类型别名，使用 **`type` 关键字**来完成，首字母大写、驼峰式写法。在复用类型别名时，**直接使用类型注解的语法定义**即可。

语法：**`type 类型名 = { 属性1: 类型; 属性2:类型... } || type 类型名 = 类型`**

```typescript
type CustomPersonObject = { name: string; age: number; say: () => void }

let person1: CustomPersonObject = { name: 'Jack',age: 18,say: () => { console.log('Hi Jack') } }
let person2: CustomPersonObject = { name: 'Jack2',age: 18,say: () => { console.log('Hi Jack2') } }
```

- `type` 关键字可以为任意类型创建别名：

```typescript
// 基本类型
type UserId = number;
let id: UserId = 123;

type Name = string;
let name: Name = "张三";

type IsDark = boolean;
let isDark: IsDark = true;

type SymbolA = symbol;
let symbolA: SymbolA = Symbol("a");

// 数组类型
type List = string[];
let list: List = ["a", "b", "c"];

// 元组类型
type Point = [number, number];
let point: Point = [1, 2];

// 函数类型
type Fn = () => void;
let fn: Fn = () => {};

// 字面量类型
type Obj = { name: string };
let obj: Obj = { name: "张三" };

// 联合类型 （interface 做不到）
type Status = "success" | "error" | "pending";
let status: Status = "success";

// 交叉类型
type User = { name: string } & { age: number };
let user: User = { name: "张三", age: 18 };
// -- 可以通过 & 交叉类型实现扩展
type A = { name: string };
type B = { age: number };
type C = A & B;

// 类通过 implements 实现类型别名
type Animal = { name: string };
class Dog implements Animal {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}
// ...（in 映射类型、<T> 泛型）
```

### typeof 类型获取

作用：**获取一个值的类型，并作为一个类型使用**

> - 在 JS 语法环境中，`typeof` 关键字被用来**运行时查询变量类型**
> - 在 TS 语法环境中，`typeof` 关键字被用来**编译时获取变量类型**，并**返回一个类型给其他值使用**。

它有两种写法，作用都是 **引用某个值的类型作为变量的类型**，只是上下文环境不同而已。

- **`let/const 变量: typeof 值` **：常用于为变量声明一个类型
  
  ```typescript
  let value = "value";
  let valueType: typeof value = "name"; // string
  
  function add(name: typeof value) { // (name: string) => void
  
  }
  ```

- **`type 变量 = typeof 值`**：常用于复用一个类型
  
  ```typescript
  let str = "hello world";
  type StrType = typeof str; // string
  ```

#### 使用场景

- 基本类型：直接**获取基本值的类型**
  
  ```typescript
  let str = "hello world";
  type StrType = typeof str; // string
  let strValue: StrType = "hello world";
  
  let num = 123;
  type NumType = typeof num; // number
  let numValue: NumType = 123;
  
  let bool = true;
  type BoolType = typeof bool; // boolean
  let boolValue: BoolType = true;
  
  let sym = Symbol("sym");
  type SymType = typeof sym; // symbol
  let symValue: SymType = Symbol("sym");
  ```

- 数组类型：
  
  - 如果**数组成员是同一类型，则统一为一个 `T[]` 类型**
  - 如果**数组成员有多个类型，则会合并为联合类型 `(T1 | T2 | T3)[]`**
  
  ```typescript
  // 数组成员都是同一类型
  let arr = [1, 2, 3];
  type ArrType = typeof arr; // number[]
  
  // 数组成员有多个类型，合并为联合类型
  let arr2 = [1, "2", 3];
  type ArrType2 = typeof arr2; // (string | number)[]
  
  // 多维数组
  let arr3 = [
    [1, 2],
    [3, 4],
    ["1", "2"],
  ];
  type ArrType3 = typeof arr3; // (number | string)[][]
  ```

- 对象类型：**对象结构保留，自动检查对象属性值转化为它对应的类型**
  
  ```typescript
  const cup = {
    name: "cup",
    price: 10,
    dark: false,
    getValue() {
      return this.price;
    },
  };
  type CupType = typeof cup;
  /**
   * 保留属性名，属性值 = 自动检查后的属性类型
   type CupType = {
      name: string;
      price: number;
      dark: boolean;
      getValue(): number;
   }
   */
  ```
  
  - **引用一个对象的属性作为某个变量的类型**
    
    ```typescript
    let NameType: typeof cup.name = "name"; // string
    ```

- 函数类型：自动**规整函数参数及返回值的类型**
  
  ```typescript
  function setBook(name: string, price: number): void {}
  type SetBookType = typeof setBook; // (name: string, price: number) => void
  
  let setBookValue: SetBookType = (name: string, price: number): void => {
    console.log(name, price);
  };
  ```

### 接口和类型别名的区别

在赋值上，接口与类型别名是一样的用法：

```javascript
let p: Person = { name: 'Jack',age: 18,sayHi(){},sayHello(){} }

let c: Car = { name: 'Aodi',banner: 'Aodi' }
let g: Grid = 1
let b: Book = [1,2,3,4]
```

- 共同点：**`type` 和 `interface` 都能被 `class` 类通过 `implements` 实现**，但有一些细微差别：
  - `class` 类不能被 `type` 使用联合类型声明。

```typescript
interface KeyWord {
  version: string;
  speak: () => void;
}

class KeyWordClass implements KeyWord {
  version: string;
  constructor(version: string) {
    this.version = version;
  }
  speak() {
    console.log("speak");
  }
}

let key = new KeyWordClass("v1.0");
console.log(key, key.version, key.speak());

type MouseType = {
  name: string;
  fn: () => void;
};

class Mouse implements MouseType {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
  fn() {
    console.log("fn");
  }
}

let mouse = new Mouse("mouse");
console.log(mouse, mouse.name, mouse.fn());

// type MouseType2 = Mouse | MouseType;
// class mouse2 implements MouseType2 {} // 错误，MouseType2 是联合类型，不能被 class 实现
```

主要有以下区别：

- 声明合并：
  
  - **`interface` 可以同时声明多个，最后会合并在一起**
  - **`type` 不允许重名，每个 `type` 别名都是独立的**
  
  ```typescript
  // interface
  interface A { name: string }
  interface A { age: number }
  let a: A; // A -> { name: string, age: number }
  
  // type
  type C = { name: string }
  // type C = { age: number } // 错误：标识符'Person'重复
  ```

- 扩展：
  
  - **`interface` 接口采用 `extends` 继承其他接口的内容进行扩展**
  - **`type` 类型别名通过 `&` 交叉类型合并其他类型进行扩展**
  
  ```typescript
  // interface 可以通过 extends 进行扩展
  interface Idendity {
    name: string;
    age: number;
  }
  
  interface Student extends Idendity {
    school: string;
  }
  
  let student: Student;
  student = {
    name: "张三",
    age: 18,
    school: "清华大学",
  };
  
  // type 可以通过 & 进行扩展
  type IdendityType = { name: string, age: number} & { school: string };
  let studentType: IdendityType;
  studentType = {
    name: "张三",
    age: 18,
    school: "清华大学",
  };
  ```

- **`type` 可以使用联合类型、元组、`keyof` 获取一个类型、`in keyof` 映射类型，`interface` 都不可以**
  
  ```typescript
  type ListType = string[] | number[]; // 联合类型
  type PointType = [number, number]; // 元组类型
  
  // keyof 获取一个类型并创建别名
  const person1 = { name: "张三", age: 18 };
  type PersonType = typeof person1; // { name: string; age: number }
  let personType: PersonType;
  personType = { name: "张三", age: 18 };
  
  // in keyof 映射类型
  const person1 = { name: "张三", age: 18 };
  type PersonType = typeof person1; // { name: string; age: number }
  let personType: PersonType;
  personType = { name: "张三", age: 18 };
  ```

- **`type` 可以定义任意类型，`interface` 只能定义对象类型**
  
  ```typescript
  type StringType = string;
  type NumberType = number;
  type BooleanType = boolean;
  type SymbolType = symbol;
  type FunctionType = () => void;
  type ObjectType = { name: string; age: number };
  
  interface InterfaceString {
    name: string;
    age: number;
  }
  ```

- **`type` 可以通过 `&` 交叉类型合并接口进行扩展**
  
  ```typescript
  // 定义公共 AI 类对象接口复用结构
  interface Ai {
    name: string;
    version: string;
    price: number;
  }
  
  // 通过 type 交叉类型扩展 AI 类对象接口结构并创建别名，给其他地方复用
  type AiUtil = Ai & { useway: string; fn: () => void };
  
  let ai: AiUtil = {
    name: "AI",
    version: "v1.0",
    price: 100,
    useway: "回答问题",
    fn: () => {
      console.log("i am ai");
    },
  };
  ```

> 综上所述：
> 
> - **`interface` 通常性能更好，常用于定义公共 API、公共对象类型、类型合并的情况。**优先使用 `interface` 
> - **`type` 通常用于灵活的基本类型、复杂类型定义（联合类型、元祖类型、映射类型...）以及类型扩展（& 交叉类型）**。

## as 类型断言

- **断言：表示一种明确的行为，用于告诉编译器 “我知道这是什么，这个行为是正确的，你不用管！”**

在 TypeScript 中，提供了一种 **类型断言** 的机制：

有一种场景：**当使用变量接收值时，可能会被赋予一个不明确的类型，由于 TS 的类型检查机制，在我们操作值时可能会被拦截报错，但我们比 TS 更明确知道这个类型的操作是正确的；**这时候我们就通过 **类型断言** 来**帮助变量来明确接收 `=` 符号右边赋值的类型，让 TS 类型检查编译器明确知道操作的类型**，以此避免 TS 报错。

- **类型断言可以理解为类型转换，但与强制类型转换不同，类型断言不会改变运行时的值，只是改变了编译时的类型检查，目的是为了让 TS 明确类型**。

例如：

> ​    假设 `some` 为 `any` 类型，它被赋予了 `string` 值，正常情况下，在编译期间 TS 无法知道 `some` 变量具体是什么类型，是无法操作 `string` 类的属性、方法的，只有在运行期间才可以知道，那我们就可以**通过类型断言将该 `any` 类型的变量转换为 `string` 类型来操作**，让 TS 在编译期间明确知道这个要转换为 `string` 类型操作：
> 
> ```typescript
> let some: any = 'hello'
> 
> let someLength: number = (some as string).length
> 
> console.log(someLength)
> ```

### 语法

类型断言有 2 种语法：

#### 值 as 类型

> 表示：**将 `值` 通过 `as` 关键字转换为想要的 `类型`**。

```typescript
// 若不使用 as 转换，则 a_ 变量接收到的是 HTMLElement 类型，是所有 Element 类型的父类，此时无法使用 a 标签的 href 属性，通过 as 关键字转换为 HTMLAnchorElement a 标签的具体类型之后，便可以使用 a_.href 属性了
const a_ = document.querySelector('#name') as HTMLAnchorElement
console.log(a_.href)
```

> **当要在转换类型后直接 `.` 调用类型的属性、方法，需使用 `()` 括号包裹**：

```typescript
let some: any = 'hello'
let someLength: number = (some as string).length
```

#### <类型>值

> 表示：将 **`值` 明确为 <> 中的类型**。

```typescript
const a_2 = <HTMLAnchorElement>document.querySelector('#name').href
// 明确为 HTMLAnchorElement 类型，但这种方式不推荐，它会与 JSX 冲突
```

### 双重断言

TypeScript 支持 `as` 嵌套使用，即**通过一个值 as 断言为更通用的类型，再 as 断言为一个更具体的类型**。

语法：**`值 as 类型1 as 类型2`**

> 场景：默认情况下，Typescript 不允许两个互不兼容的类型进行赋值，但若想要强制赋值，可通过 as 双重断言的方式来实现，但这种方式需谨慎使用！

```typescript
let age: number = 13;
// let ageStr: string = age as string // 错误，number 不能断言为 string
let ageStr: string = age as unknown as string; 
// 正确，通过双重断言将 number 类型断言为 unknown 类型，由 unknown 类型再断言为 string 类型
```

### 兼容性

- `as` 类型断言可以把一个值断言为一个更具体或者更广泛的类型。

```typescript
class Animal {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
  sayHi() {
    console.log("Animal");
  }
}

class Dog extends Animal {
  constructor(name: string) {
    super(name);
  }
}

let animal: Animal = new Dog("123") as Animal; // 子类断言为父类（更广泛）
let dog: Dog = animal as Dog; // 父类断言为子类（更具体）
```

### 断言模式

#### as const 常量断言

作用：TypeScript 中，可以通过 **`值 as const`** 语法，**将值转换为更具体的、只读的字面量类型【常量】**。

- 注意：**`as const` 只能作用于 `enum` 枚举成员、`string`、`number`、`boolean`、`[]`数组或对象字面量**

注意点：**若使用 `const` 关键字未声明类型，而是直接赋予了默认值，则该变量自动转为只读的字面量类型，它的类型就是它的值**。

```typescript
// 未声明类型
const str = 'hello'; // 类型：'hello' const 定义的变量，默认是一个只读的字面量类型【常量】

// 声明了类型
const str: string = 'hello'; // 类型: string 
```

##### 规则

- **基本类型**（string\number\boolean）：**会转为字面量类型，它的类型就是它的值**
  
  ```typescript
  let n = 123 as const // 类型: 123，相当于 let n: 123 = 123
  let s = 'hello' as const // 类型: 'hello'，相当于 let s: 'hello' = 'hello'
  let b = true as const // 类型: true，相当于 let s: true = true
  //...
  ```

- **数组类型**：**会转为只读的元组类型**
  
  ```typescript
  const arr = [1, 1, 2] as const; // arr 类型: readonly [1, 1, 2] 只读元组
  
  // 等价于
  const arr: readonly [1, 1, 2]
  ```

- **enum 枚举成员**：**会将变量的类型转为枚举成员**
  
  ```typescript
  enum Color {
    Red,
    Green,
    Blue,
  }
  const color = Color.Red as const; // 类型：Color.Red，相当于 const color: Color.Red = Color.Red
  ```

- **对象类型：会将对象的所有属性转为 readonly 只读字面量类型**
  
  > 注意：**函数依旧是函数类型，不会添加 readonly 修饰符**
  
  ```typescript
  const obj = { name: "Jack", age: 18 } as const;
  /**
  类型：
  const obj = {
      readonly name: 'Jack';
      readonly age: 18;
  }
  相当于：
  const obj: { readonly name: 'Jack'; readonly age: 18; } = { name: 'Jack', age: 18 }
  */
  let name: "Jack" = obj.name;
  ```

##### 使用场景

- 用于定义一组常量枚举（替代 `enum`）：
  
  ```typescript
  const Status = {
    PENDING: "pending",
    PROCESSING: "processing",
    FAILED: "failed",
  } as const;
  
  type StatusType = typeof Status;
  let status: string = Status.PENDING;
  console.log(status);
  /** 
    type StatusType = {
      readonly PENDING: "pending";
      readonly PROCESSING: "processing";
      readonly FAILED: "failed";
    }
   */
  ```

#### ! 非空断言

语法：**`值!`**

作用：表示该**值一定存在**，**不会是 `null` 或 `undefined`** 。

```typescript
function getName(name?: string) {
  let nameStr: string = name!; // name! 表示非空断言，告诉编译器 name 不会是 null 或 undefined
  console.log(nameStr);
}
getName("null");
```

#### ! 确定赋值断言

- **用于告诉 TypeScript 该变量会被明确地赋值**，表示：**我确定这个变量已确定赋值，可以正常使用**

##### 语法

- **`!值`**

> 未使用 `!` 之前：

```typescript
let x: number

setX()
console.log(2 * x) // 报错：在赋值前使用了变量“x”。

function setX() { 
  x = 10
}
```

> 使用 `!` 之后：

```javascript
let x!: number // 我已经给 x 变量赋值，你放心

setX()
console.log(2 * x) // 通过

function setX() { 
  x = 10
}
```

## 类型收窄 & 类型守卫

在 TypeScript 中，类型收窄 和 类型守卫是一组紧密相关的概念机制，它们通常配合使用。

### 类型收窄 Type Narrowing

类型收窄是一种**概念**，它包含了类型守卫**（行为）**；即指 **TypeScript 通过代码逻辑自动将一个模糊的泛型收窄为一个具体类型的过程**。

更具体的体现：在代码逻辑中通过 `if` 条件判断控制，**当变量的类型被收窄为一个具体的类型后就只能调用收窄的类型属性/方法了**，以此做更严谨的代码编辑。

> 注意：TypeScript 还会根据代码逻辑进行**实时控制流分析**，例如代码中前面的分支判断已经包含了后面的分支判断条件，那么后面的分支判断条件则不会生效，在编译期间会报错。

### 类型守卫 Type Guards

类型守卫是 TypeScript 中一种实现类型收窄的具体表达式（行为），可以分为**内置类型守卫**和**自定义类型守卫**。

简单来说：**类型守卫是进一步实现类型收窄机制的具体行为方法**。

#### 内置类型守卫

在 TypeScript 中，内置的类型守卫方式主要有如下：

- **`typeof` 守卫**：通过 `typeof xxx` **获取并判断 `xxx` 变量的类型**进行条件过滤

- **`instanceof` 守卫**：通过 `x instanceof y` **判断变量 `x` 是否为某个类的实例**进行条件过滤

- **`in` 守卫**：通过 `x in y` **判断属性`x` 是否存在于对象 `y` 中**进行条件过滤

- **`Array.isArray\其他 is 判断` 守卫**：通过 **JS 内部提供或自己编写的 `isXxx()` 方法判断变量是否为某个类型**

- **真假值守卫**：直接判断**变量值是否为真**
  
  ```typescript
  // 自定义的 isXxx 类型守卫方法
  function isDate(date: unknown) {
    return date instanceof Date;
  }
  
  function controlFlowAnalysis(value: string | Date): string {
    // 在这个分支中，value 的类型被收窄为 string
    if (typeof value === "string") {
      return value.toUpperCase();
    }
  
    // in 操作符收窄：用于判断一个属性是否存在于某个对象中，从而将变量的类型收窄为该属性的类型。
    if ("getFullYear" in value) {
      return value.getFullYear().toString();
    }
  
    // 控制流分析：此处的 instance of 收窄 和 value === 'object' 条件分支不会生效，编写代码期间也会报错。因为 TS 实时控制流分析出 ("getFullYear" in value) 条件会永远执行生效，后面的这两个条件永不会进入，所以便警告我们下面两段代码是无效的，不会产生任何结果。
  
    // instanceof 收窄：用于判断一个对象是否是某个类的实例，从而将变量的类型收窄为该类的类型。
    if (value instanceof Date) {
      return value.getDate();
    }
  
    // 真假值收窄：value 的类型会被收窄为 object 类型，从而调用 object 的方法，由于 value 形参接受的是Date 类型，而 Date 又是 object 的子类，所以可以调用 Date 类的方法
    if (value && typeof value === "object") {
      return value.getDate().toString();
    }
  
    // 自定义守卫方法：类型收窄为 Date
    if (isDate(value)) {
      return value.getDate().toString();
    }
  
    // 相等于收窄：类型被收窄为 null 类型，什么都不能调用
    if (value === null) {
      return String(null);
    }
  
    return "";
  }
  ```

- **定义可辨识联合类型**：通过定义一组**具有共同属性的联合类型**，并在分支判断代码中**以联合类型中的某个共同属性作为条件判断**来进行类型过滤
  
  ```typescript
  type UnionType = { status: "success", text: '成功' } | { status: "error", errorCode: 0 };
  function getUnionTypeStatus(status: UnionType) {
    if (status.status === "success") {
      return "success";
    }
    return "error";
  }
  ```

#### 自定义类型守卫

即通过创建自己的函数去定义一个类型守卫方法。

##### TS 与 JS 的关系概念

首先，我们得知道一个基本概念：TypeScript 与 JavaScript 结合起来是两个层面，JavaScript 是**运行时层面**，TypeScript 是**编译时层面**。

- JavaScript 主要负责**运行时的代码执行**
- TypeScript 在**编译时**的 JavaScript 代码上下文环境之上套上了一层**类型系统**的概念；当我们编写代码时，TS 编译器会根据代码上下文环境**自动进行类型推断**，并实现一些类型检查操作。

所以，类型谓词只在**编译时起作用**，不会影响运行时的执行。

##### 类型谓词签名 is

TypeScript 中的一种位于**函数返回类型的特殊语法**，它是 **TS 类型系统概念中的一种类型收窄机制实现**，它通过**返回一个布尔值来告诉编译器变量的具体类型**，从而实现类型收窄。

> **`function fn() /* 此处编写 函数返回类型 */ {}`**

###### 基本语法

类型谓词 is 有两种语法：

- **`params is Type`：**
  - **`params` 是函数参数名**
  - **`Type` 是函数返回 `true` 时， `params` 函数参数应具有的类型**

```typescript
function isString(value: unknown): value is string {
    return typeof value === 'string';
}

function setName(name: string | null ) {
    if (isString(name)) {
        // 这里类型被收窄为 string
    } else {
        // 收窄为其他类型
    }
}
```

>  其中 **`value is string` 表达式就是类型谓词**，**且`value` 必须是函数参数名**。

> 以上代码会告知 TS 编译器："当函数返回 `true` 时，`value` 就是 `string` 类型，类型推断通过；"

- **`params is Type & Type2`**：**当函数返回 true 时，则合并 `Type` 和 `Type2`两个类型的属性，并一起返回给 `params`** 。

```typescript
function isUser(user: User): user is User & { isPermission : true } {
    return 'name' in user && typeof user.name === 'string';
}
```

> 当 **`isUser` 函数返回 true 时，传入的 `user` 参数不仅是 User 类型，还额外添加了 `{ isPermission: true }` 属性**。当然，这个 `isPermission: true` 属性是虚拟的，它基于 TS 类型系统层面，若想要实际为 `user` 变量添加该属性，需明确编写。

最终由外部作用域调用该类型谓词函数进行类型推断：

```typescript
type Club = {
  name: string;
  members: string[];
};

let club: Club = {
  name: "Club A",
  members: ["Alice", "Bob"],
};

// 类型谓词函数：当 isClub() 执行返回 true 后，告诉 TypeScript 编译器，club 的类型是 Club，而不是 any。
function isClub(club: any): club is Club & { behavior: "add" } { 
                // 当 isClub() 函数返回 true 时，club 不仅拥有 Club 类型的属性，还额外添加了 { behavior: 'add' } 属性
  const obj = club as Club;
  if (!obj || typeof obj !== "object") return false;
  return typeof obj.name === "string" && Array.isArray(obj.members);
}

function setClubMember(club: Club, member: string) {
  // 外部条件作用域调用类型谓词函数
  if (isClub(club)) {
    // 这里 club 的类型被收窄为 Club，才能访问相关的属性和方法
    club.members.push(member);
  }

  return false;
}

setClubMember(club, "Charlie");
console.log(club);
```

关键点：

- **函数本身**：无论返回 `true` 还是 `false`，函数都会执行
- **条件块**：基本函数返回值决定是否执行
- **类型谓词**：只是 TypeScript 类型系统的提示，不影响 JavaScript 代码的执行逻辑

###### 为什么需要类型谓词？

在条件判断代码中，如果直接使用普通布尔函数去判断变量是否为某个类型进行类型约束，会出现这样的情况：

- 假设**传入的函数参数**可能是**存在多个类型声明的联合类型**，又或者是 **`any\unknown`** 这样的未知类型，那么**在 TS 类型推断过程中，则无法准确推断出该变量的具体类型，从而在条件代码块中无法访问正确具体类型的属性和方法**
  
  ```typescript
  // ❌ 没有类型谓词
  function isValidUser(obj: any): boolean {
    return obj && typeof obj.id === 'number' && typeof obj.name === 'string';
  }
  
  const data: unknown = { id: 1, name: 'Alice' };
  if (isValidUser(data)) {
    // 虽然 isValidUser() 返回了 true，但这里 data 类型仍然是 unknown，TypeScript 不知道它变成了 User，故不能访问 User 类型的属性/方法
    // console.log(data.id);  // 错误！
  }
  ```

- 添加了类型谓词 is 之后：
  
  ```typescript
  function isValidUser(obj: any): obj is Person {
    return obj && typeof obj.id === 'number' && typeof obj.name === 'string';
  }
  
  const data: unknown = { id: 1, name: 'Alice' };
  if (isValidUser(data)) {
    // 这里 data 被收窄为 Person
    console.log(data.id);  // ✅ 正确
    console.log(data.name); // ✅ 正确
  }
  ```
  
  ![](media/类型谓词is提示.png)

也就是说，**在编写代码期间，TS 会自动推断代码块的上下文环境及相关的变量类型，从而当我们在通过 `.` 语法访问变量的属性/方法时，可以给予我们正确的代码提示，这个过程就是类型收窄**。

###### 与普通布尔函数的区别

| 特性       | 普通布尔函数    | 类型谓词is 函数               |
| -------- | --------- | ----------------------- |
| 类型信息     | 仅返回布尔值    | 明确**声明参数在 `true` 时的类型** |
| 类型收窄     | 不触发       | **自动触发**                |
| 返回值的类型意义 | 仅表示条件成立与否 | 表示**参数符合条件约束**          |

###### 与类型断言的区别

- 类型谓词 `is`：在类型系统中自动收窄类型，**安全且可在后续的条件代码作用域中自动推断类型**
- 类型断言 `as`：直接告诉编译器变量类型，**强制转换类型**，**可能绕过类型检查，存在潜在风险**

###### 工作原理

类型谓词的核心作用是类型收窄，即 **TypeScript 会根据函数返回的 `ture/false`，在条件语句（`if\switch`）的作用域内调整变量的类型**。

如下示例：

```typescript
interface User {
    id: number;
    name: string;
    age: number;
}

const user:User = { id: 1, name: 'Jack', age: 18 };

// 使用类型谓词函数 isPremiumUser 后：
function isPremiumUser(user: User) user is User & { isPremium: true } {
    return 'name' in user;
}

if (isPremiumUser(user)) {
    // 在此作用域内，user 的类型被收窄为 User & { isPremium: true }
    console.log(user.isPremium); // 编译通过，类型系统认为 user 存在 isPremium 属性
    console.log(user.id); // 同时也能访问 User 类型的属性和方法
} else {
    // 在此作用域内，user 保持原始类型（User）
    // console.log(user.isPremium); // ❌ 编译错误：属性 isPremium 不存在
}
```

原理：类型谓词**不会在运行时修改对象**，**仅在类型系统中为 `user`对象添加虚拟属性**（如：`isPremium: true`）。这是一个**类型层面的《标签》**，用于**告知编译器：当函数条件成立，返回 `true` 时，对象符合更精确的类型约束**。

###### 内联类型谓词

指在**数组过滤方法（filter、map）中直接使用箭头函数并标注类型谓词**，而不需要单独定义守卫函数的写法。写法与普通类型谓词函数一致。

```typescript
const sites2 = webSiteOrBlog.filter((item): item is WebSite => "title" in item);

// 等价于
function isWebSite(item: any): item is WebSite {
    return 'title' in item
}
```

区别：内联类型谓词和普通谓词函数在运行时性能上没有区别，主要是复用性上。

```typescript
// 单次使用 - 内联更合适
const numbers = mixed.filter((v): v is number => typeof v === 'number');

// 多次使用 - 提取成函数更好
const isNumber = (v: unknown): v is number => typeof v === 'number';
const numbers1 = array1.filter(isNumber);
const numbers2 = array2.filter(isNumber);
```

###### 类型谓词函数嵌套

类型谓词函数之间是可以相互嵌套使用的，以此达到更精准的类型收窄。

```typescript
function isNumber(value: any): value is number {
  return typeof value === "number";
}

function isPhoneNumber(value: any): value is string {
  // 此处的类型谓词函数内部调用了其他的类型谓词函数以此进一步类型收窄
  return isNumber(value) && value.toString().length === 11;
}

function getPhoneNumber(value: any): string {
  if (isPhoneNumber(value)) {
    return value;
  }
  throw new Error("Invalid phone number");
}
```

###### 其他使用场景

- 联合类型守卫：
  
  ```typescript
  interface Animal {
    name: string;
  }
  
  interface Dog extends Animal {
    breed: string;
  }
  
  interface Cat extends Animal {
    color: string;
  }
  
  type AnimalType = Dog | Cat;
  
  // 类型谓词函数：当 isDog() 执行返回 true 后，告诉 TypeScript 编译器，animal 的类型是 Dog，而不是 AnimalType。
  function isDog(animal: AnimalType): animal is Dog {
    return "breed" in animal;
  }
  
  // 当 isCat() 执行返回 true 后，告诉 TypeScript 编译器，animal 的类型是 Cat，而不是 AnimalType。
  function isCat(animal: AnimalType): animal is Cat {
    return "color" in animal;
  }
  
  function getAnimal(animal: AnimalType) {
    if (isDog(animal)) {
      return animal.breed;
    }
    if (isCat(animal)) {
      return animal.color;
    }
  }
  ```

- 数组过滤：在 TS 中使用数组的方法，可以**自动识别类型谓词**，并直接**根据类型谓词函数返回的类型对数组进行过滤**。
  
  ```typescript
  interface WebSite {
    title: string;
  }
  
  interface Blog {
    name: string;
  }
  
  type WebSiteOrBlog = WebSite | Blog;
  const webSiteOrBlog: WebSiteOrBlog[] = [
    { title: "TypeScript" },
    { name: "JavaScript" },
  ];
  
  function isWebSite(obj: WebSiteOrBlog): obj is WebSite {
    return "title" in obj;
  }
  
  function isBlog(obj: WebSiteOrBlog): obj is Blog {
    return "name" in obj;
  }
  
  // 数组过滤：内部执行过程：filter((item: WebSiteOrBlog) => 'title' in item)，会自动收窄类型为 WebSite
  const sites = webSiteOrBlog.filter(isWebSite); 
  // TS 根据 obj in WebSite/Blog 自动推导出遍历的数组成员类型为 WebSite/Blog
  const blogs = webSiteOrBlog.filter(isBlog);
  ```

- 过滤 null / undefined
  
  ```typescript
  function isNotNullOrUndefined<T>(value: T | null | undefined): value is T {
    return value !== null && value !== undefined;
  }
  
  const array: (number | null | undefined)[] = [1, null, 2, undefined, 3];
  
  // 过滤后类型为 number[]
  const validNumbers = array.filter(isNotNullOrUndefined);
  validNumbers.forEach(num => console.log(num * 2)); // ✅
  ```

##### 类型断言签名 asserts

在 TypeScript 3.7 之后引入了断言签名的特性，它通常配合类型谓词签名 `is` 一起使用，也是作用于函数返回类型中。

概念：通过 **`asserts`** 签名一个函数，告知 TypeScript 编译器这是一个**断言函数**，它会**接收一个来自外部的函数参数，并直接断言该函数参数的类型，外部调用断言函数之后，在后续的代码中该函数参数都是断言后的类型，否则抛出异常**。

语法：

```typescript
function assetsIsString(value: unknown): asserts value is string {
    if (typeof value !== "string") throw new Error("Not a string");
}
```

其中，**`asserts value is string`** 就是一个**断言签名**，它直接声明 `value` 就是一个 `string` 类型，如果不是，直接抛出异常。

>  示例：
> 
> ```typescript
> // 断言函数
> function isStringType(value: unknown): asserts value is string {
>   if (typeof value !== "string") throw new Error("Value is not a string");
> }
> 
> function processString(name: unknown) {
>   // 未断言之前，name: unknown 类型
>   isStringType(name); 
>   // 断言通过后，后续代码 name 参数都是 string 类型
>   console.log(name.toUpperCase());
> }
> 
> const k: string | number = "hi";
> isStringType(k);
> console.log(typeof k); // string
> // k = 1 // 报错
> ```
> 
> ![](media/断言函数.png)
> 
> 以上代码可以看出，**`asserts` 断言函数是直接一步到位告诉 TypeScript 编译器后续某个变量的具体类型，不需要再类型推断**了

###### 与谓词签名 is 的区别

- 谓词签名 `is` ：**它返回布尔值，用于类型保护，适合在 `if` 条件分支中收窄类型**
  
  ```typescript
  // 谓词签名 is，需要 if 判断
  function isString(value: any): value is string { return typeof value === 'string' }
  
  function example1(name: unknown) {
      if(isString(name)) {
          // 在这个分支中，name 是 string 类型
          console.log(name.toUpperCase());
      }
      // 离开分支，name 又变回了 unknown 类型
  }
  ```

- 断言函数 `asserts`：**直接改变后续代码的类型判断，省略深层复杂的 `if` 嵌套代码**
  
  ```typescript
  // 断言签名 asserts ，不需要 if，直接断言
  function isString(value: any): asserts value is string {
      if(typeof value !== 'string') throw new Error()
  }
  
  function example(name: unknown) {
      // 未断言之前 name 是 unknown 类型
      isString(name);// 断言通过后，后续代码 name 都是 string 类型
      console.log(name.toUpperCase())
      // 后续代码中 name 依然是 string 类型
  }
  ```

| 特性   | 类型谓词 (value is Type) | 断言签名 (asserts value is Type) |
| ---- | -------------------- | ---------------------------- |
| 行为   | 返回 boolean           | 不返回 \| 抛出错误                  |
| 控制流  | 在 `if` 分支内有效         | 在 `asserts` 断言签名函数调用之后有效     |
| 使用场景 | 条件判断                 | 前置条件检查、防御性工程                 |

###### 使用场景

断言函数 `asserts` 特别适合用于**前置条件检查**、**内部防御性工程**。

- 前置条件检查：即当从 API 获取数据时，若确信变量符合某个类型，可以**先断言，再使用**，**避免层层嵌套的 `if`**。
  
  ```typescript
  interface User {
      name: string;
      age: number;
  }
  
  // 断言签名函数
  function isUser(user: unknown): asserts user is User {
      if (typeof user !== 'object') throw new Error()
  }
  
  function getData(): void {
      this.$axios.get('/list').then((res: Response) => {
          let user: unknown = res.data.user;
          isUser(user); // 确信 user 是 User 类型，直接断言
          let name = user.name; // 再使用
          //...
      })
  }
  ```

- 防御性工程：
  
  ```typescript
  class UserService {
      private user?: User;
  
      private assertUserIsLoggedIn(): asserts this is { user: User } {
          if (!this.user) {
              throw new Error("User must be logged in");
          }
      }
  
      getProfile() {
          this.assertUserIsLoggedIn(); // 确保 user 存在
          // 现在可以安全地访问 this.user
          return this.user.profile;
      }
  }
  ```

## <T.> 泛型

### 概念

泛型，字面意思是（广泛的类型），它允许你**在定义函数、接口或类的时候，不预先指定函数参数、接口/类属性具体的类型，而是使用一个或多个**类型占位符**（通常用 `<T>`、`<E>`、`<K,V>` 等表示），最后在使用的时候再传递指定类型的一种特性。**

简单来说：泛型就是**为了帮助构建一个具有灵活性，根据外部传入的类型 T 来构造多种任意类型的函数、接口、类，使得同一个函数、接口、类可具备多种类型的处理**，十分强大。

泛型（Generics）是**允许同一个值接收不同类型的一种模板**。相比于使用 any 类型，使用泛型来创建可复用的组件要更好，因为泛型通过将类型检查从**运行时**提前到**编译时**，带来了巨大的好处，而 `any` 只能是运行时检查。

### 应用场景

泛型使用 `<T>` 占位符 ，其中**类型 `T` 定义了一个抽象类型变量，只有在使用时才会确定它的具体类型（由外部传入）**。

- 其实 **`<T>` 就是一个占位符，就像传递参数一样，由外部传递了我们想要的特定类型**。

泛型的应用场景主要是函数、接口、类三种。

#### 泛型函数

指：使用泛型来约束函数的**参数类型**和**返回值类型**

> 假如让你实现一个函数 `identity`，函数的参数可以是任何值，返回值就是将参数原样返回，并且其只能接受一个参数：
> 
> ```typescript
> const identity = (arg) => arg;
> ```
> 
> 这很简单，但是如果涉及到要定义函数参数及返回值的类型时（函数重载），就会变成了这样：
> 
> ```typescript
> const identity = (arg: number) => number;
> const identity = (arg: boolean) => boolean;
> const identity = (arg: string) => string;
> const identity = (arg: bigint) => bigint;
> const identity = (arg: symbol) => symbol;
> const identity = (arg: object) => object;
> //...
> ```
> 
> 可以看到，如果一个函数模板要定义函数形参及返回值的类型时，由于规定只能接受一个值且返回一个值，所以这就不得不采用上面的方式来实现，这很繁琐。
> 
> 一个笨的方法就像上面那样，也就是说 JS 提供多少种类型，就需要复制多少份代码，然后改下类型签名。这对程序员来说是致命的。虽然可以使用 `any`来解决，但是这就丧失了类型检查的效果。
> 
> 为了解决上面的问题，就可以使用 `<T> 泛型` 来解决，使用泛型来对上面的代码进行重构，其中 **类型 `T` 是一个抽象类型，只有在调用时才会确定他的具体类型，由外部传入**。
> 
> ```typescript
> function identity<T>(arg: T): T {
>  return arg
> }
> ```
> 
> 这句代码定义了 `indentity()` 方法函数参数 和 返回值的类型都由外部传入的 `T` 类型决定。

##### <T.> 单泛型

指函数**只能定义一个 `<T>`抽象类型，且至少传递一个类型为 `T`的函数形参**。

###### 语法

- 定义：**`函数名<T>(参数名: T): T {函数体}`**。表示**函数的参数类型和返回值类型都是 `T`**。
  
  > `T `是泛型变量，可以理解为类型占位符，在**调用函数时指定具体的类型**，从而实现类型约束。
  
  ```typescript
  function identity<T>(arg: T): T {
    return arg;
  }
  
  function identity<T>(value: T): void { 
  }
  ```
  
  使用：在**调用函数名后面定义 `方法名<T>()`**，并传入真实的类型 `T`，表示 `indentity` 函数真实接收的类型。【推荐，严谨】
  
  ```typescript
  identity<number>(1) // T: number
  identity<string>('string') // T: string
  identity<boolean>(true) // T: boolean
  ```
  
  如果**不定义 `<T>`，直接传入实参值**，TypeScript 内部也能**根据实参值自动推断出具体类型，传递给`<T>`**。【不推荐，不严谨】
  
  ```typescript
  identity(1) // T: number
  identity('string') // T: string
  identity(true) // T: boolean
  ```

> 此时 `T` 为 Number | String | boolean 类型。
> 
> ![](media/泛型函数使用.png)
> 
> 内部逻辑：**TS 会自动推断外部传入的实参值类型，赋予 `<T>` 类型变量，再依次传递给后面的 `T`** 。
> 
> ![](media/泛型函数.png)
> 
> 图上中的 `<T>`内部的 `T` 被称为类型变量，它是我们希望传递给 `identity` 函数的**类型占位符**，同时它被分配给 `value` 参数用来代替它的类型：此时 `T` 充当的是类型，而不是特定的 Number 类型。

###### 泛型函数类型

当我们需要**为某个变量显式声明为泛型函数类型**时，需要用到**类型注解签名**的方式，用于约束该变量必须符合某种泛型签名。

语法：

- 函数类型注解签名：**`<T>(args: T) => T`** ，表示**该类型是一个泛型函数，函数参数、函数返回类型都是 `<T>`**
  
  > 泛型函数类型需要 `=` 右侧的**函数本身也是泛型函数**，并且参数列表和返回值类型与注解一致，才能赋值。

```typescript
function identity<T>(args: T): T {
    return args;
}

// 赋值已有的泛型函数
const identityFn: <T>(args: T) => T = identity
genericIdentity<string>("hello") // T: string

// 赋值泛型箭头函数
const genericIdentity2: <T>(args: T) => T = <T>(args: T) => args; // 箭头函数
genericIdentity2<string>("hello") // T: string

type FnType = <T>(args: T) => T // 可以将 <T>(args: T) => T 提取为一个复用类型
```

- 对象类型注解签名：**`{ <T>(args: T): T }`**，表示该**字面量对象拥有一个泛型函数的调用签名**

```typescript
const identityFn: { <T>(args: T): T } = identity

type FnTypeInterType = { <T>(args: T): T }
```

在 TypeScript 类型系统中，**`<T>(args: T) => T`** 和 **`{ <T>(args: T): T }`** **两者是兼容一致**的。

![](media/泛型函数与对象类型.png)

> 理解：
> 
> - 类型 `{ <T>(args: T): T }` 等价于一个对象类型，它有一个**泛型调用签名**
> - 函数类型 `(args: T) => T` 在 JavaScript 中，函数其实也是一个对象，所以它们兼容
> 
> 可以说，**两者都是具有泛型调用签名的可调用对象**，只不过一个是函数对象，一个是普通对象。
> 
> 原因：TypeScript 中的函数类型可以使用两种语法：1. 直接使用箭头函数类型语法，2. 使用对象类型中的调用签名。
> 
> 它们是等价的，只是语法不同。**这两种方式在类型层面是完全等价的**，都表示一个泛型函数类型。TypeScript 会将它们视为可以互相赋值的兼容类型。

##### <T,U...>多泛型

指**函数可以定义多个泛型占位符**，其实常见的类型占位符有以下几种：`T、K、V、E`。

> 其中 `T` 代表 **Type 类型**，在定义泛型时通常用作第一个**类型变量名称**。
> 
> 通常还有其他名称有对应的意义：
> 
> - **K（Key）：表示对象中的键类型；**
> - **V（Value）：表示对象中的值类型；**
> - **E（Element）：表示元素类型。**
> - ....
> 
> > 注： **`T` 只是一个占位符名称而已，泛型的类型名称可以是任意字符名称**，只是建立表达为特殊的意义。

###### 语法

- **在函数名后面定义多个抽象类型变量 `<T,M...>` ，以 `,` 逗号分隔，对应的函数形参也要与之对应**。表示**接收多个类型**。

```typescript
// 函数的参数1类型是T，参数2类型是M，返回值类型是M
function identity<T,M>(type: T,message: M): M {
  return message
}

function identity2<T,M,K>(type: T,message: M,text: K): void {
  console.log(type,message,text)
}
```

在使用方法时，我们**可以使用 `<>` 显式传入类型，TS 也可以根据我们传入的实参值来类型推论**：

```javascript
identity<number,string>(68, "Semlinker") // number string
identity(68, "Semlinker") // number string

identity2<boolean,Object,string>(true,{ name: 'Semlinker' },'hello') // boolean object string
```

原理如图：

![](media/多泛型函数.png)

#### 泛型接口

可以使用 `<T>` 泛型来定义接口，使得接口的成员可以处理不同类型的数据。

##### 基本用法

语法：**在接口名后面添加 `<T>` 占位符**

```typescript
interface Common<T> {}
```

示例：

```typescript
interface Person<T> {
  name: T;
  getValue(args: T): T;
}

const person: Person<string> = {
  name: "Jack",
  getValue(args: string) {
    return args;
  },
};
```

> **接口的所有成员都可以直接引用 `T` 类型变量进行类型声明，以此来统一管理该泛型接口的类型处理**。

##### 泛型函数

语法：

- 写法一：
  
  ```typescript
  interface Common {
      <T>(args: T): T // 表示该函数的函数参数、返回类型都是 T，等价于 { <T>(args: T): T } 泛型函数类型
  }
  
  // 具名函数
  function interTypeInterFn<T>(args: T): T {
    return args;
  }
  
  const interFn: Common = interTypeInterFn
  
  // 箭头函数
  const interFn2: Common = <T>(args: T) => args;
  ```

- 写法二：
  
  ```typescript
  interface Common__<T> {
      (args: T): T // 表示该函数的函数参数、返回类型都是 T
  }
  const interFn__: Common__<string> = interTypeInterFn<string>
  ```

表示 Common **接口本身就是一个可直接调用的函数类型**，等价于：

```typescript
type Common = <T>(args: T): T

type Common2 = { <T>(args: T): T } // Common2: <T>(args: T): T

function interTypeInterFn<T>(args: T): T {
  return args;
}

// 以上 3 个在类型匹配上是一致的
```

只不过是**将 `<T>(args: T): T` 用 `interface` 提取为了一个公共复用的类型**而已。

##### 泛型对象

为对象结构定义泛型，有以下语法：

- 定义属性：**若想要为对象的属性赋予泛型，必须在接口名后面添加 `<T>`，让属性复用这个类型**。
  
  ```typescript
  interface GenericObj<T> {
    name: T;
    getValue(args: T): T;
  }
  
  const genericObj: GenericObj<string> = {
    name: "hello",
    getValue(args: string) {
      return args;
    },
  };
  ```

- 若**对象内的函数需要用到其他泛型**：可以**将对象的方法定义为泛型函数** **`方法名<T>(args: T): T`**。
  
  ```typescript
  interface GenericFn<M> {
    name: M;
    age: number;
    getValue<T>(args: T): T; // 单独为对象的方法定义为泛型函数
  }
  
  const genericFn: GenericFn<string> = {
    name: "hello",
    age: 18,
    getValue<T>(args: T): T {
      return args;
    },
  };
  
  // 也可以使用 type 定义
  type GenericFnType<M> = {
    name: M;
    getValue<T>(args: T): T;
  };
  
  const genericFnType: GenericFnType<string> = {
    name: "hello",
    getValue<T>(args: T): T {
      return args;
    },
  };
  
  genericFnType.getValue<string>("value") // T: string
  ```

#### 泛型类

语法：**`class [类名]<T>` 形式：在该类中，引用 `T` 抽象类型进行处理**。

```typescript
class GenericClass<T> {
  name: T;
  constructor(name: T) {
    this.name = name;
  }
  getValue(args: T): T {
    return args;
  }
}
```

- 使用 **`new [类名]<type>()`**  的语法**创建类实例**

```typescript
const genericClass = new GenericClass<string>("hello"); // T: string

const genericClass2 = new GenericClass("hello"); // TS 自动推断 T: string
```

注意点：**`static` 静态成员不能使用泛型**。

##### 实现泛型接口

```typescript
interface Paper<T> {
  title: T;
  content: T;
}

class PaperStore implements Paper<string> {
  title: string;
  content: string;
  constructor(title: string, content: string) {
    this.title = title;
    this.content = content;
  }
}
```

### = 默认类型

- **`<T>` 支持通过使用 `=` 来指定泛型的默认类型**。

##### 类

```javascript
class _Box_ <T = number> {
  width: number;
  height: number;
  arr: T[] = []
}

let box = new _Box_(100, 200)
```

注意：**当指定的泛型的默认类型，那么类在构建实例对象时便不需要在编写 `<>` 传入具体类型了**。

##### 接口

```typescript
interface _Address_<X = number, Y = number> { 
  x: X
  y: Y

  getXY(): number[]
}

let address: _Address_ = {
  x: 36,
  y: 58,
  getXY(): number[] { 
    return [this.x,this.y]
  }
}

console.log(address) // { x: 36, y: 58, getXY: [Function: getXY] }
```

##### 函数

```typescript
function _getName_<T = string>(name: T): T { 
  return name
}

console.log(_getName_('jack')) // jack
```

### 泛型约束

`<T>` 泛型的 `T` 理论上可以是任意类型，不同于 `any` 的是，`any` 表示接收任意类型，可以在编译期使用任何类型的属性/方法，直到运行时再检查是否错误。但 `T` 不同，**若使用函数形参 `T` 去调用任何属性/方法 都会报错，因为 TS 并不知道这个 `T` 到底是什么类型**。这时候我们就可以**通过类型约束来缩小 TS 对`T` 类型检查的范围，从而让 `T` 类型变量自由去访问某个类型下的属性/方法**。

简单理解：**泛型约束就是给 `T` 类型变量明确一个可接受类型【类型收窄】，让函数体内部只能访问这个明确类型的属性/方法**。

泛型的类型约束有 2 种写法：

#### <T.>[] 数组形式

在函数形参中，**类型变量 `T` 可以直接被声明为 `T[]` 数组形式**，从而调用数组的属性/方法。

```typescript
function identity2<T>(type: T[]): void { 
  const size = type.length
  console.log(size)
}

function getFile<T>(files: T[]): T { // 由于 files[0] 可能为 undefined，所以需要使用断言 as
  return files[0] as T;
}

getFile<string>(["hello", "world"])
```

#### extends 类型继承约束

##### 基本概念

> 由于泛型中 `<T>` 是未知类型，在外部调用时传入才知道具体类型，故在编译期使用 `<T>` 类型变量去访问某些属性/方法时可能会报错。
> 
> ```typescript
> function setFile<T>(file: T): void {
>   file.name // 错误，类型“T”上不存在属性“name”
> }
> ```
> 
> 可以通过 `extends` 关键字进行泛型约束。

当你定义一个泛型函数或类时，有时需要确保类型参数 `T`**具有某些特定的结构**（例如必须包含 `length` 属性，或必须实现某个接口）。此时可以使用 `extends` 来**限制类型参数的范围**。

```typescript
interface NameWise {
  name: string;
}

function setFile<T extends NameWise>(file: T): void {
  file.name; // 表示 T 必须包含 name 属性
}
```

- `extends` 可以理解为 **是...的子类**，当 `T extends NameWise` 时，`T` 就是 `NameWise`  子类，包含有它的属性/方法

语法：**`T extends ConstraintType`**

作用：

- `ConstraintType` 可以是一个类型（如接口、类、原始类型联合等），表示 **`T` 必须是该类型的子类型**。
- `T extends ConstraintType` 意味着 **`T` 可以赋值给 `ConstraintType`**，即 **`T` 具有 `ConstraintType` 所描述的所有成员（可能更多）**。

##### 多种约束

`T extends ConstraintType` 的 `ConstraintType`可以是一个类型（如接口、类、原始类型联合等）

- 接口：
  
  ```typescript
  interface NameWise {
    name: string;
  }
  
  function setFile<T extends NameWise>(file: T): void {
    file.name; // 表示 T 必须包含 name 属性
  }
  ```

- 类：
  
  ```typescript
  class User {}
  
  function getUser<T extends User>(user: T): void {
    // user.name;
    // user.age;
  }
  ```

- 联合类型：**`<T extends Type | Type2 | ...>`**
  
  ```typescript
  type PersonType<T extends Brand | Good> = {
    name: T;
    brand: T;
  };
  
  // 传递类型时，选择 Brand 或者 Good 其一
  const personType: PersonType<Good> = {
    name: { brand: "brand" },
    brand: { brand: "brand" },
  };
  ```

- 交叉类型：**`<T extends Type & Type2 & ...>`**
  
  ```typescript
  interface HasName {
    name: string;
  }
  interface HasAge {
    age: number;
  }
  
  // T 同时包含 name（来自 HasName 类） 和 age （来自 HasAge 类）属性
  function process<T extends HasName & HasAge>(obj: T) {
    console.log(obj.name, obj.age);
  }
  ```

- 多类型组合：**`T extends <Type, Type2...>`**，使用 `,` 组合多个要 `extends`的类型
  
  ```typescript
  interface NameWise {
    name: string;
  }
  
  interface LengthWise {
    length: number;
  }
  
  function setFile<T extends NameWise,LengthWise>(file: T): void {
    file.name; // 表示 T 必须包含 name,length 属性其一，否则检查不通过
  }
  
  setFile({ name: "hello", length: 10 });
  ```

##### 条件类型

在 `extends` 赋值泛型时，可以通过 `?`三目运算符条件判断来约束赋值的泛型：

语法：**`T extends U ? x : y `**。

作用：**如果 `T` 是 `U` 的子类，则赋值类型为 `x`，否则为 `y`**。

- 类型多态：

```typescript
type Teacher<T> = T extends Person ? Person : Animals
// 如果 T 不是 `Person` 或其子类，则 T 为 `Animals` 类型
```

- 类型过滤：

```typescript
type IsString<T> = T extends string ? true : false;
type A = IsString<string>;  // T: true
type B = IsString<number>;  // T: false
```

##### extends keyof 约束泛型属性类型

语法：**`<X , Y extends keyof X>`** 

作用：限制**类型 `Y` 必须是类型 `X` 的键名（属性）**。

内部原理：`keyof` 会**遍历出 `X`类型的属性并组合成联合类型**，通过 `extends` **将遍历出的属性作为 `Y` 类型变量的具体类型**。

> 简单理解：第一个类型是 `X`，第二个类型是 `X` 类型的所有属性组成的联合类型。
> 
> > 定义：假设 User 类型含有 name、age 属性，**`<T, K extends keyof T>`  => `<User, 'name' | 'age'>`。**
> > 
> > 使用：**getUser<User, 'name'>**，**第二个泛型类型必须传的是 User 的属性名字符串**

示例：

```typescript
interface Teacher {
  name: string;
  age: number;
  gender: number;
}

// T: Teacher, X: "name" | "age" | "gender"，返回 Teacher[key]
function getTeacher<T, X extends keyof T>(teacher: T, key: X): T[X] | undefined {
  return teacher[key];
}

let teacher: Teacher = {
  name: "Jack",
  age: 18,
  gender: 1,
};

getTeacher<Teacher, "name">(teacher, "name");
getTeacher<Teacher, "age">(teacher, "age");
getTeacher<Teacher, "gender">(teacher, "gender");
```

### 泛型工具类型

TS 内置了一些常用的工具类型，来简化 TS 中一些常见的操作。

这些工具类型都是基于泛型实现的，也叫泛型工具类型，可以直接在代码中使用。

主要有如下工具类型：

#### Partial\<T>

作用：**将 `T` 类型的所有属性都设为可选的，并以此生成一个新的 `type` 类型别名**。

```typescript
interface _Type1_ {
  name: string;
  age: number;
}

type _type1 = Partial<_Type1_> // 将 _Type1 的属性都设为可选的，并以此生成一个新的 type 类型别名

/**
type _type1 = {
    name?: string | undefined;
    age?: number | undefined;
}
 */
```

##### 实现原理

`Partial<T>` 内部其实是通过 `in` 映射类型加上 `keyof` 遍历器实现的：

```typescript
type Partial<T> {
    [P in keyof T]?: T[P]
}
```

> **`keyof` 将 `T` 类型中的属性遍历出来，再 `in` 映射给 `P`，最后属性值取 `T[P]` 即可**。

#### Readonly\<T>

作用：**将 `Type` 类型的所有属性都设为只读的，并以此生成一个新的 `type` 类型别名**。

```typescript
interface _Type1_ { 
  name: string;
  age: number;
}

type _type2 = Readonly<_Type1_> // 将 _Type1 的属性都设为只读的，并以此生成一个新的 type 类型别名

/**
type _type2 = {
    readonly name: string;
    readonly age: number;
}
 */
```

##### 实现原理

```typescript
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};
```

#### Pick\<T,Keys>

作用：**指定从 `T` 类型中挑选出已有的属性，存储到 `Keys` 类型声明中，并以 `Keys` 生成一个新的 `type` 类型别名**。

```typescript
interface _Type1_ { 
  name: string;
  age: number;
}

type _type3 = Pick<_Type1_,'name' | 'age'>

/**
type _type3 = {
    name: string;
    age: number;
}
 */

type _type_3 = Pick<_Type1_,'name'>

/**
type _type3 = {
    name: string;
}
 */
```

#### Record<Keys,T>

作用：**建立一个或多个 `Keys` 属性键，并一同指定类型为 `T`，以此生成一个新的 `type` 类型别名**。

```typescript
type _type4 = Record<'a' | 'b' | 'c', string>

/**
type _type4 = {
    a: string;
    b: string;
    c: string;
}
 */
```

##### 实现原理

```typescript
type Record<K extends keyof any, T> = {
  [P in K]: T;
};
```

## class 类

TS 全面支持 ES6 引入的 `class` 关键字，并为其添加了类型注解和其他语法，它也是单独作为一个类型存在的。

### 基本使用

```typescript
class Person {
    // 定义属性*方法
    name: string
    six = true // 给定默认值
    age: number = 18 // 给定默认值
    handler(): void {

    }
    scale(n: number): void {
        this.age *= n
    }
}
```

注意：

- **属性要么设定类型声明、要么给定默认值**
- **方法必须实现**

```javascript
const p = new Person() // 初始化 Person 类的实例对象
```

#### 构造函数

##### `constructor()`

注意：**类只能有一个构造函数！**

```typescript
class Person {
    // 定义属性*方法
    name: string
    age = 18 // 给定默认值
    constructor(name: string,age: number) {
        this.name = name // 初始化赋值
        this.age = age
    }
}
```

注意：

- **构造函数的参数必须指定类型，否则为 `any` 类型，且构造函数没有返回值类型**
- **只有在成员初始化 `（设定类型、默认值）` 之后，才可以通过 `this.` 访问**

构造函数分为**有参**与**无参**构造，可根据参数的不同来创建不同的实例对象：

##### 有参构造

```typescript
class Person {
    // 定义属性*方法
    name: string
    age = 18 // 给定默认值
    constructor(name: string,age: number) {
        this.name = name // 初始化赋值
        this.age = age
    }
}

cosnt p = new Person('Jack',18) // { name: 'Jack',age: 18 }
```

##### 无参构造

```javascript
class Person {
    name: string
    age = 18 // 给定默认值
    constructor() {}
}

cosnt p = new Person() // { name: '',age: 18 }
```

#### 类属性类型推论

在 TypeScript 4.0 之前，定义 `class` 类的属性同时必须设定属性的类型，否则会报错：

```typescript
class _Person_ {
    name: string; // 报错，必须指定类型
}
```

但在 TypeScript 4.0 之后，开启 **`noImplicitAny: true` 仅启动类型检查** 选项就可以使用控制流分析来自动对类属性进行类型推论：

> **可以先不指定类属性的类型，而是由 `constructor()` 构造函数传入的类型来控制，此时类属性的类型默认为 ` x | undefined`**。

```typescript
class __Person__ { 
  name; // string | undefined
  constructor(name: string) {
    this.name = name;
  }
}
```

### extends 继承

作用：**当多个类之间包含部分相同的属性/方法时，可将这部分属性/方法抽离出来单独作为一个公共类存在，然后再让其他类通过 `extends` 关键字去继承这个公共类的所有属性/方法，这样这个具体类就同时拥有了私有的、公共的属性、方法**。

注意：**一个子类只能继承一个父类**。

```typescript
class A {
    name: string
    age: number
}

class B extends A {
    lock: string
    sound: string
}
```

> `B` 类同时拥有了 `A` 类的 `name、age` 属性，和自己的 `lock、sound` 属性。

#### super() 初始化父类

作用：**调用父类的构造函数，写于子类的构造函数中的第一行，在初始化子类的同时，初始化并传递相关的父类属性**。

> 注意：**当子类具有与父类相同的属性/方法时，子类覆盖父类的属性/方法**

```javascript
class Person {
  name: string;
  age: number;
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
}

class Student extends Person {
  gender: string;
  // 需要通过子类的 constructor 构造器一并将父类所需的属性传入构建，并使用 super() 调用父类的构造器函数传递
  constructor(name: string, age: number, gender: string) {
    super(name, age); // 调用父类的构造器函数，并初始化父类的属性，必须在第一行
    this.gender = gender;
  }
}

const student: Student = new Student('snake', 18, '男')

console.log(student) // Student { name: 'snake', age: 18, gender: '男' }
```

##### super 访问父类方法

this 和 super 的使用注意事项：

- 在**子类方法**中：子类可以通过 **`this` 访问子类自己和父类的属性/方法**
- 在 **`constructor` 构造器函数**中：由于父类还未初始化完成，需通过 **`super\this` 关键字来访问父类的方法**

```javascript
class Animal {
  name: string;

  constructor(theName: string) {
    this.name = theName;
  }
  step(n: number): number { 
    return n
  }
}

class Snake extends Animal {
  // 构造器函数
  constructor(name: string) {
    super(name);  // 调用父类的构造器函数，并初始化父类的属性
    // 这样父类就有值了，子类可以访问父类的 name 属性
    super.step(); // 访问父类的方法
  }
  // 子类方法
  move(): void { 
    // 调用父类的属性/方法
    console.log(`${this.name} is moving ${this.step(5)}`)
  }
}

const snake: Snake = new Snake('snake')

console.log(snake) // Snake { name: 'snake' }
snake.move() // snake is moving 5
```

#### 方法重载

> 对于类的方法来说，它也支持重载。

注意：在类型定义了多个方法重载后，**后续必须要在该类中立即实现该方法**，否则报错。

```javascript
class ProductService {
    // 方法重载
    getProducts(): void;
    getProducts(id: number): void;

      // 必须立即实现方法重载
    getProducts(id?: number) {
      if(typeof id === 'number') {
          console.log(`获取id为 ${id} 的产品信息`);
      } else {
          console.log(`获取所有的产品信息`);
      }  
    }
}

const productService = new ProductService();
productService.getProducts(666); // 获取id为 666 的产品信息
productService.getProducts(); // 获取所有的产品信息 
```

### implements 实现接口

通常情况下，`interface` 接口用来**定义一组待具体类实现的抽象属性/方法**，用以提高类的扩展性。

- **类通过 `implements` 关键字来实现某个接口，继承接口内的属性/方法，而类必须去实现接口的属性/方法**。

```typescript
interface Car {
  name: string
  banner: string
  speed(): void
}

class AudiCar_ implements Car {
  name: string
  banner: string
  speed(): void {
    console.log("公里数：220km/h")
  }

  constructor(name: string,banner: string,color: string) { 
    this.name = name
    this.banner = banner
    this.color = color
  }

  /* 子类自己的属性/方法 */
  color: string
  start(): void {
      console.log('启动！')
  }
}

const audi: AudiCar_ = new AudiCar_('RS7','Audi','black')

console.log(audi) // AudiCar_ { name: 'RS7', banner: 'Audi', color: 'black' }
audi.speed() // 公里数：220km/h
audi.start() // 启动！
```

#### 实现多个接口

- **一个具体类可以通过 `implements` 实现多个接口**

> 注意：**当具体类实现多个接口时，多个接口具有相同的属性/方法时，按实现顺序，后者覆盖前者**。

```typescript
interface Car {
  name: string
  banner: string
  speed(): void
}

interface Windows { 
  count: number
  behavior: number | string
  banner: string | string[]
}

class AudiCar_ implements Car, Windows {
  name: string
  banner: string
  speed(): void {
    console.log("公里数：220km/h")
  }
  count: number
  behavior: string | number

  constructor(name: string, banner: string, color: string,width: number, height: number,count: number,behavior: string) { 
    this.name = name
    this.banner = banner
    this.color = color

    this.behavior = behavior
    this.count = count
  }

  /* 子类自己的属性/方法 */
  color: string
  start(): void {
      console.log('启动！')
  }
}

const audi: AudiCar_ = new AudiCar_('RS7','Audi','black',200,300,2,'open the windows !')

console.log(audi) 
/**
AudiCar_ {
  width: 200,
  height: 300,
  name: 'RS7',
  banner: 'Audi',
  color: 'black',
  behavior: 'open the windows !',
  count: 2
}
 */
audi.speed() // 公里数：220km/h
audi.start() // 启动！
```

#### 继承与实现组合使用

**一个具体类可以同时使用 `extends` 继承一个父类，且 `implements` 实现一个或多个接口**：

```javascript
interface Car {
  name: string
  banner: string
  speed(): void
}

class Params {
  width: number
  height: number
  constructor(width: number, height: number) { 
    this.width = width;
    this.height = height;
  }
}

class AudiCar_ extends Params implements Car {
  name: string
  banner: string
  speed(): void {
    console.log("公里数：220km/h")
  }

  constructor(name: string, banner: string, color: string,width: number, height: number) { 
    super(width,height)
    this.name = name
    this.banner = banner
    this.color = color
  }

  /* 子类自己的属性/方法 */
  color: string
  start(): void {
      console.log('启动！')
  }
}

const audi: AudiCar_ = new AudiCar_('RS7','Audi','black',200,300)

console.log(audi) 
/**
 * AudiCar_ {
  width: 200,
  height: 300,
  name: 'RS7',
  banner: 'Audi',
  color: 'black'
}
 */
audi.speed() // 公里数：220km/h
audi.start() // 启动！
```

### 权限控制修饰符

TypeScript 为类的成员可见性提供了一组**权限修饰符**，通过**为类成员（属性/方法）定义权限修饰符，定义类成员（属性/方法）在外部的可见性**。

#### public 公有的

`public`：表示**公开的、公有的。公有类成员可以在任何地方访问**。【默认】

> **由于 `public` 是默认可见性，所以可以直接省略**。注意：**只能用于修饰类成员（属性/方法）**。

```typescript
class Test { 
  public name: string
  public dec: boolean
}
```

#### protected 本类-子类

**`protected` 表示受保护的，仅在本类与继承的子类中可以访问**。

注意：**在子类的方法中可以通过 `this` 来访问继承而来的父类 `protected` 属性/方法，但子类实例是无法调用的**。

```typescript
class Test { 
  public name: string
  public declared: boolean
  protected description: string
  protected getDescription(): string {
    return this.description
  }
  constructor(name: string, declared: boolean, description: string) { 
    this.name = name
    this.declared = declared
    this.description = description
  }
}

class TestUnit extends Test { 
  constructor(name: string, declared: boolean,description: string) { 
    super(name, declared, description)
  }
  hello() { 
    // protected 属性/方法只能在定义类时调用，无法通过类的实例对象调用
    console.log(this.getDescription()) // This is a TestUnit
  }
}

const testUnit: TestUnit = new TestUnit('TestUnit', false, 'This is a TestUnit')

console.log(testUnit)
testUnit.hello()

/**
TestUnit {
  name: 'TestUnit',
  declared: false,
  description: 'This is a TestUnit'
}

This is a TestUnit
 */
```

#### 私有成员

TypeScript 有 2 种方式支持类定义私有成员： `private` 和 `#`：

##### private 私有成员（属性/方法）

`private`：表示**私有的**。**只在当前类中可见，对实例对象及其子类是不可见的**。一般用于**修饰【隐藏】属性/方法**。

```javascript
class TestUnit2 { 
  private type: string
  private code: string
  private getType(): string { 
    return this.type
  }
}
```

##### \# 私有属性

规则：

- **私有字段以 `#` 字符开头**
- **只能在本类中访问，不能被子类及其实例对象访问**
- **`#` 定义的私有属性，不能被 `public` 和 `private` 修饰**

```typescript
class H {
  #name: string
  constructor(name: string) { 
    this.#name = name
  }

  move() { 
    console.log(this.#name)
  }
}

let h: H = new H('Jack')

h.move()
// h.#name // Error  使用 # 定义的私有属性无法被实例对象访问
```

#### readonly 只读的

`readonly`：表示**只读的**。**只读属性只可在类的构造函数中赋值，不可对方法修饰**。

```typescript
class read {
  name?: string | undefined
  readonly age: number 
  constructor(name: string, age: number) {
    this.age = age
  }
}
```

#### 访问等级

- **public【所有其他类】> protected【本类及子类】 > private 【仅限本类调用】** 

但是因为我们在成员方法中定义的局部变量它的作用域只在整个方法之中不可能被其他类访问，所以**访问控制修饰符是不能修饰局部变量**的。另，在原则上，权限是可以修饰类中的任何成员的，如方法变量，但是有时候是会按照程序逻辑以及可维护性来定义什么时候该用什么类型的修饰符的。

### setter/getter 私有成员访问器

默认情况下，**`private` 定义的私有成员在类外部是无法访问的，但 JavaScript 提供了一套 `setter/getter` 的访问机制来定义类私有成员的赋值与访问**。

> 类似于 Java 对 `private` 私有属性的构造封装。

#### 语法

- **`setter/getter` 方法名尽量与类的私有属性名一致**。
- `setter` 和 `getter` 都是类的方法成员，但需要注意**在方法名前注入 `set` 和 `get` 关键字**。
- **外部需像使用属性一样访问 `setter/getter` 方法**

```typescript
class Employee {
  private _fullName: string

  set fullName(fullName: string) { 
    this._fullName = fullName
  }

  get fullName(): string { 
    return this._fullName
  }
}

let employee: Employee = new Employee()

employee.fullName = 'Employee' // 调用 set fullName() 方法对 _fullName 私有属性赋值

console.log(employee.fullName) // 调用 get fullName() 方法访问 _fullName 私有属性的值
```

> - **使用 `=` 对类私有成员进行赋值时，会自动调用 `set` 标注的方法进行自动赋值**
> 
> - **使用 `.` 语法访问类私有成员时，会调用 `get` 标注的方法获取私有成员的值**

### abstract 抽象类

#### 概念

抽象类：**使用 `abstract` 关键字来修饰 `class` 类，抽象类中必须包含至少一个抽象属性/方法，抽象属性/方法也用`abstract`来定义，且抽象属性/方法必须由子类来覆写并丰富它的内容**。

抽象类**必须要有子类继承**，且**继承它的子类不是抽象类的话，继承它后必须覆写它的抽象方法**，且因为抽象类只能由子类来继承的问题，也会出现**单继承**的现象，也就是**一个子类只能实现一个抽象类**。

定义：抽象类可以说是**定义了一个类功能实现的框架，且抽象类更加具体的体现了多态性**。

#### 语法

```javascript
abstract class Car_ {
    // 定义多个属性、抽象方法 或 普通方法
}
```

- 抽象类继承抽象类：只是把父类的不明确行为也添加到子类的身上，也需要待具体子类实现：

```javascript
abstract class _Audi_ extends Car_ { }
```

##### abstract 抽象属性

特点：抽象属性**不需要子类通过 `constructor` 去初始化，需要子类在类中实现**。

```typescript
abstract class Car {
  // 抽象属性，子类必须实现，不需要 constructor 构造函数初始化了
  public abstract name: string;
  public abstract price: number;
  public abstract color: string;
}

class BMW extends Car {
  public name: string = "BMW";
  public price: number = 100;
  public color: string = "black";
  // 实现抽象属性
}
```

##### abstract 抽象方法

​    抽象方法的特点：**抽象方法没有方法体，只是声明有这个抽象方法，并不实现它，因为抽象方法是要等待子类继承抽象类之后，通过覆写抽象方法来实现对抽象类中的内容丰富等操作**。

​    方法覆写一定要考虑到方法权限的问题，抽象方法可以使用任一权限，但是**建议权限尽量使用public**，而如果抽象方法定义的权限是private的话，那么就会报错，因为我本来就是让子类来访问抽象类的抽象方法实现对抽象类的内容丰富，而如果将抽象方法定义为私有方法的话，那么抽象类的概念就没有意义了。

###### 示例

枚举：

```typescript
enum Width { BIG, SMALL }
enum Color { RED = 'red', GREEN = 'green', BLUE = 'blue', BLACK = 'black' }
enum Driven { POWER_DRIVEN = '自动挡', MANUAL_OPERATION = '手动挡' }
enum DrivenStep { ONE = 1,TWO = 2,THREE =3 ,FOUR =4,FIVE = 5 }
```

抽象类：

```typescript
// 车类
abstract class Car_ { 
  protected name: string // 名称
  protected banner: string // 品牌
  protected company: string // 公司
  protected price: number // 价格
  protected color: string // 颜色
  protected width: number // 体积
  constructor(name: string, banner: string, company: string, price: number, color: string, width: number) { 
    this.name = name;
    this.banner = banner;
    this.company = company;
    this.price = price;
    this.color = color;
    this.width = width;
  }

  // 开车
  abstract run(driven: Driven): void;

  // 熄火
  abstract close(): void;

  // 挂挡
  abstract checkDriven(drivenStep: DrivenStep): number;
}
```

实现子类：

```typescript
class _Audi_ extends Car_ {
  constructor(name: string, banner: string, company: string, price: number, color: string, width: number) { 
    super(name,banner,company,price,color,width)
  }

  run(driven: Driven): void {
    console.log(`${this.name} 挂着 ${driven} 启动了！`)
  }
  close(): void {
    console.log(`${this.name} 熄火了！`)
  }
  checkDriven(drivenStep: DrivenStep): number {
    console.log(`现在是挂着 ${drivenStep} 档位`)
    return drivenStep
  } 
}
```

执行：

```typescript
let _audi_: _Audi_ = new _Audi_('RS7', '奥迪', '大众', 70, Color.BLACK, Width.SMALL)

console.log(_audi_)
/**
_Audi_ {
  name: 'RS7',
  banner: '奥迪',
  company: '大众',
  price: 70,
  color: 'black',
  width: 1
}
 */

_audi_.run(Driven.POWER_DRIVEN) // RS7 挂着 自动挡 启动了！

_audi_.close() // RS7 熄火了！

_audi_.checkDriven(DrivenStep.FOUR) // 现在是挂着 4 档位
```

#### 注意点

- **抽象类可以定义 `constructor` 构造函数，可以定义属性/方法成员，但不能直接被实例化，必须作为一个父类被单继承**
- **抽象类要写抽象方法，同时也可以写普通方法**
- **抽象类是不具备足够的功能，其中的内容是模糊的不确定的，需要由子类继承后通过覆写它的方法来对其不确定的事物实现具体的描述**

#### 抽象类与普通类的区别

- **抽象类用于定义一些不明确的行为，待子类实现，父类可以有明确的属性/行为，即使不被子类实现也能表示一些事物**。

#### 抽象类与接口的区别

相同点：

- **接口与抽象类都是不断向上抽取抽象概念的**

不同点：

1、

- **抽象类中可以写抽象方法，也可以写非抽象方法，子类继承后可以覆写非抽象方法**
- **接口只能写抽象方法，并且必须由子类去实现**

2、

- **抽象类必须由子类继承，且只能单继承，不能多继承**
- **接口需要被子类实现该接口功能，且接口既能单继承，也能多继承**

3、

- **抽象类的继承是is a关系，【意为哪个子类是父类的】再定义该抽象体系的基本功能**
- **接口的实现是like a关系，【意为哪个子类的功能像接口的功能，也就是类似的功能，可以为子类扩展使用】，再定义该抽象体系的额外功能**

### static 静态成员

ES6 提供了 `static` 关键字来修饰类的静态成员。

#### 概念

首先区分类的普通成员：**不被 `static` 修饰的就是类的普通成员，只能被类的实例对象访问。普通成员只能在非 `static` 方法中访问**。

与之对应的是类的静态成员：**被 `static` 修饰的就是类的静态成员，只能使用类名 来访问。静态成员只能在 `static` 静态方法中访问**。

结论： **`static` 共享属性，不受实例化对象的限制，而非 `static`属性，必须通过实例化对象之后才能调用。**

> **类的普通成员随着对象的实例化而存在，随着对象的回收被回收，而静态变量随着类的加载而存在，随着类的消失而消失**。

#### 语法

- **`static` 可以修饰属性为类变量，修饰方法为类方法。都只能通过类名去调用**：

注意：**`static` 方法只能访问 `static` 成员，非 `static` 方法只能访问非 `static` 成员**。

```typescript
class Config__ { 
   static name1: string
   age2: number
   public static getName() { 
     return this.name1
   }
   public getAge() { 
     this.age2 = 2
   }
}
```

#### **静态代码块**

静态代码块：**在 `class` 类中可以使用 `static` 来创建一个代码空间，在此空间中是一个 代码块作用域，名为 静态代码块**。

```typescript
class Config__ { 
   static { 
     console.log('1')
   }
   constructor() { 
     console.log('2')
   }
}

let config: Config__ = new Config__()

// 1 2
```

特点：

- **静态代码块比构造函数优先执行**。
- **静态代码块 > 构造代码块 > 普通代码块**

### 索引签名类型

当**无法确定对象中包含有哪些属性或对象可能有任意多个属性时**，可以使用**索引签名类型**语法来帮助我们**动态扩展对象的属性结构**。

#### 语法

- 使用 **`[key: string]`** 来**约束动态属性名**，因为 **`js`  中对象的属性名最终都会转为 `string` 类型，所以只要在后期动态传入对象属性时，属性名是 `string` 类型，即可作为对象的属性存在**。
- **`key` 只是一个占位符，可以是任意名称，不一定使用 `key`。**
- 也可理解为：**索引签名类型是在为对象结构动态扩展属性**。

```javascript
class Key { 
  [key: string]: string | number | boolean | undefined
}

// 赋值时再动态扩展 key 对象的属性，只要属性值类型符合 string | number | boolean | undefined 的约束
let key: Key = {
  name: 'key',
  age: 18,
  six: '男',
}

// 只要 key 实例的属性名是 string 类型，值是 string | number | boolean | undefined 任意一种即可作为动态属性存在
```

其实数组就是利用了索引签名类型，才可以任意扩展多个数组成员：

```typescript
interface Array<T> {
    [n: number]: T
}

let arr: Array<number> = [1,2,3,45]
```

区别在于：**数组使用数值作为 `key` 的类型**。

## @ 装饰器

装饰器：它是一种特殊类型的声明。顾名思义，就是**可以通过添加 `@` 标注来为类、类属性、函数、函数参数添加一些额外的属性/方法**，即**动态扩展类/函数的已有功能**。

> `extends` 继承 与 `@` 装饰器的区别：**继承是将父类的属性/方法继承过来为自身使用，不一定全都要，装饰器是为某个类额外动态扩展某个属性或功能**。

### 开启配置

在使用 TS 的装饰器之前，需提前开启 `ts.config.json` 中的：

- **`experimentalDecorators:true`：开启装饰器功能**
- **`emitDecoratorMetadata:true`： 启动装饰器输出元数据的形式**

```json
{
    "compilerOptions": {
        "target": "ES5",
        "experimentalDecorators": true
    }
}
```

或者使用 `tsc` 的命令参数：

```shell
$tsc --target ES5 --experimentalDecorators
```

### 类装饰器

> 为类创建一些额外的属性/方法

类装饰器的类型是 `ClassDecorator` ，它定义了装饰器的类型表示为：

```typescript
declare type ClassDecorator = <TFunction extends Function>(
  target: TFunction
) => TFunction | void;
```

装饰器使用以下 2 种语法来创建：

#### ClassDecorator 类型函数创建（函数表达式）

装饰器**本质上是通过使用一个函数来创建**，但使用**函数表达式创建**的时候**需使用 `ClassDecorator` 来声明该装饰器变量的类型**：

类装饰器创建函数默认接收一个 `target` 形参：

- **类装饰器构造函数的 `target`形参需为 `Function` 类型，当代表该类的构造函数；`target` 可以通过 `prototype` 属性查找到被标注类的原型，并为该类添加实例属性/方法**。

```typescript
// 创建一个装饰器 moveDecorator
const moveDecorator: ClassDecorator = (target: Function) => { 
  // 为 Tank 类添加 name 实例属性
  target.protoptye.name = 'Tank'
  // 为 Tank 类添加 getPosition 实例方法
  target.prototype.getPosition = (): { x: number; y:number} => {
    return { x: 100,y: 200 }
  }
}    
```

- **装饰器使用 `@[函数名]` 的形式标注在 `class` 类的上一行**：

> 内部实现原理：装饰器其实就是一个函数，**`moveDecorator(Tank)`** 这样也是可以输出结果的，只是 TS 内部默认处理了这个步骤。

```typescript
@moveDecorator
class Tank { }

let t = new Tank()

console.log((t as any).getPosition())
console.log((<any>t).getPosition())
// 由于装饰器还是实验属性，此时 `getPosition()`  IDE 工具会报错，但是可以执行，需通过 `as` 或者 `<T>` 泛型来强转类型避免报错
```

> 此时**装饰器构造函数的 `target` 形参为 `Tank` 类的原型对象**。

#### 普通函数创建

当使用 **`function`  关键字创建装饰器时，无需指定类型为 `ClassDecorator`**，就将其**当成一个普通函数创建**即可：

```typescript
// 创建一个可传入参数的装饰器
function getValues(target: Function) { 
  target.prototype.getValues = (): string => { 
     return value
  }
}
```

使用方式一致：

```typescript
@getValues
class Tank { }

let t = new Tank()

console.log((t as any).getValues())
```

#### 创建可传参的装饰器函数工厂

 `@` 装饰器由于本质上是一个函数，所以也是**可以通过传参来实现自定义装饰器内部处理返回值**的：

不过需要注意，**由于装饰器构造函数本身默认有 `target` 形参，所以需在外部再套一层 `function`函数体，然后 `return` 返回装饰器构造函数本身，即以函数工厂的形式存在**：

```typescript
// 创建一个可传入参数的装饰器
function getValues(value: string) { 
  return function (target: Function) { 
    target.prototype.getValues = (): string => { 
      return value
    }
  }
}
```

使用的时候直接传入参数即可：

```typescript
@getValues('123')
class Tank { }

let t = new Tank()

console.log((t as any).getValues()) // 123
```

#### 多装饰器使用

注意：**一个类是可以标注多个装饰器的，输出结果顺序以定义顺序为准。**

```typescript
// @moveDecorator @getValues('123')
@moveDecorator 
@getValues('123')
class Tank { }

let t = new Tank()

console.log((t as any).getPosition())
console.log((t as any).getValues())
```

### 方法装饰器

> 方法装饰器：**对类中的某个方法添加额外的功能，方法装饰器的创建、使用与类装饰器的一致的**。

#### MethodDecorator 类型函数创建（函数表达式）

> **方法装饰器的类型是 `MethodDecorator ` 类型**，它定义了装饰器的类型表示为：
> 
> ```typescript
> declare type MethodDecorator = <T>(target:Object, propertyKey: string | symbol,          
>   descriptor: TypePropertyDescript<T>) => TypedPropertyDescriptor<T> | void;
> ```

```typescript
// 方法装饰器
const showDecorator: MethodDecorator = (target: Object, propertyKey: string, descriptor: PropertyDescriptor): void => { 
  console.log(target) // 类构造器 [class Player]

  target.constructor.prototype._value = 'Player Value' // 为方法所属类构造函数添加属性
  console.log(propertyKey) // 方法名 show

  // 改变方法的方法体
  descriptor.value = () => { 
    console.log('Player Method')
  }
}
```

#### 普通函数创建

```typescript
function hideDecorator(target: Object, propertyKey: string, descriptor: PropertyDescriptor): void { 
  console.log(target) // 类实例对象 {}

  console.log(propertyKey) // 方法名 show

  // 改变方法的方法体
  descriptor.value = () => { 
    console.log('Player Method')
  }
}
```

#### 装饰器函数形参

方法装饰器创建函数默认接收以下 3 个形参：

- **`target`：方法所属类构造器**
  - **当被标注的是实例方法时， `target` 为方法的实例对象**
  - **当被标注的是 `static` 静态方法时， `target` 为方法所属的 `class` 类构造，即类名**
- **`propertyKey`：方法名**
- **`descriptor`：函数对象的属性描述对象（PropertyDescriptor）**
  - **`value`：函数体**
  - **`writable`：是否可重写**
  - **`enumerable`：是否可迭代**
  - **`configurable`：是否可配置**

#### 静态方法

```typescript
// 方法装饰器
const showDecorator: MethodDecorator = (target: Object, propertyKey: string, descriptor: PropertyDescriptor): void => { 
  console.log(target) // 类构造器 [class Player]

  target.constructor.prototype._value = 'Player Value' // 为方法所属类构造函数添加属性
  console.log(propertyKey) // 方法名 show

  // 改变方法的方法体
  descriptor.value = () => { 
    console.log('Player Method')
  }
}
```

**装饰器使用 `@[函数名]` 的形式标注在方法名的上一行**：

```typescript
class Player { 
  @showDecorator
  public static show(): void { 
    console.log('show')
  }
}

let player = new Player()

console.log((<any>Player)._value) // Player Value
Player.show() // Player Method
```

#### 实例方法

```typescript
// ...args: 会自动接收 target: Object, propertyKey: string, descriptor: PropertyDescriptor 参数存在数组中
function hideDecorator(...args: any[]): void { 
  console.log(args[0]) // 方法实例对象 {}

  console.log(args[1]) // 方法名 show

  // 改变方法的方法体
  args[2].value = () => { 
    console.log('Player Method')
  }
}
```

```typescript
class Player { 
  @hideDecorator
  public hide(): void { 
    console.log('hide')
  }
}

let player = new Player()

player.hide() // Player Method
```

#### 创建可传参的装饰器函数工厂

```typescript
function toggleDecorator(value: string): Function { 
  return (...args: any[]): void => { 
    const [,,descriptor] = args
    descriptor.value = () => { 
      console.log(value)
    }
  }
}

class Player { 
  @toggleDecorator('TOGGLE')
  public toggle(): void { 
    console.log('toggle')
  }
}

let player = new Player()
player.toggle() // TOGGLE
```

### 属性装饰器

> 属性装饰器：**对类中的某个属性添加额外的功能，属性装饰器的创建、使用与类装饰器的一致的**。

#### PropertyDecorator 类型函数创建（函数表达式）

> **方法装饰器的类型是 `PropertyDecorator` 类型**，它定义了装饰器的类型表示为：
> 
> ```typescript
> declare type PropertyDecorator = (target:Object, propertyKey: string | symbol ) => void;
> ```

```typescript
// 属性装饰器
const propDecorator: PropertyDecorator = (target: Object, propertyKey: string | symbol): void => { 
  console.log(target)
  console.log(propertyKey)
}
```

#### 普通函数创建

```typescript
function propDecoratorFunc(target: Object, propertyKey: string | symbol): void { 
  console.log(target)
  console.log(propertyKey)
}
```

#### 装饰器函数形参

方法装饰器创建函数默认接收以下 3 个形参：

- **`target`：**
  - **当被标注的是实例属性时， `target` 为属性类型的实例对象**
  - **当被标注的是 `static` 静态属性时， `target` 为属性所属的 `class` 类构造，即类名**
- **`propertyKey`：属性名**

#### 静态属性

```typescript
const propDecorator: PropertyDecorator = (target: Object, propertyKey: string | symbol): void => { 
  console.log(target) // 属性所属的类构造
  console.log(propertyKey) // 属性名

  let value: string

  // 设置类属性值为小写
  Object.defineProperty(target,propertyKey, {
    get: () => { 
      return value.toLocaleLowerCase()
    },
    set: (v) => { 
      value = v
    }
  })
}
```

**装饰器使用 `@[函数名]` 的形式标注在属性名的上一行**：

```typescript
class _Props { 
  @propDecorator
  public static id: string;
}

let props: _Props = new _Props();

_Props.id = 'JavaScript'
console.log(_Props.id) // javascript
```

#### 实例属性

```typescript
function propDecoratorFunc(target: Object, propertyKey: string | symbol): void { 
  console.log(target)
  console.log(propertyKey)
  let value: string

  // 设置类属性值为小写
  Object.defineProperty(target,propertyKey, {
    get: () => { 
      return value.toLocaleLowerCase()
    },
    set: (v) => { 
      value = v
    }
  })
}
```

```typescript
class _Props { 
  @propDecoratorFunc
  public _name: string;
}

let props: _Props = new _Props();

props._name = '_Props'
console.log(props._name) // _props
```

#### 创建可传参的装饰器函数工厂

```typescript
function toggleDecorator(value: string): Function { 
  return (...args: any[]): void => { 
    const [target,propertyKey] = args
    // 设置属性值为小写
    Object.defineProperty(target,propertyKey, {
      get: () => { 
        return value.toLocaleLowerCase()
      },
      set: (v) => { 
        value = v
      }
    })
  }
}

class _Props { 
  @toggleDecorator('Source Property')
  public source: string;
}

let props: _Props = new _Props();

console.log(props.source) // source property
```

### 参数装饰器

> 参数装饰器：**对类中的某个方法的方法参数添加额外的功能，参数装饰器的创建、使用与类装饰器的一致的**。
> 
> 注意：**参数装饰器比属性装饰器更先执行**。

#### ParameterDecorator 类型函数创建（函数表达式）

> **方法装饰器的类型是 `ParameterDecorator` 类型**，它定义了装饰器的类型表示为：
> 
> ```typescript
> declare type ParameterDecorator = (target: Object, propertyKey: string | symbol, parameterIndex: number ) => void
> ```

```typescript
const paramsDecorator: ParameterDecorator = (target: Object, propertyKey: string | symbol,parameterIndex: number): void => { 
  console.log(target)
  console.log(propertyKey)
  console.log(parameterIndex)
}
```

#### 普通函数创建

```typescript
function paramsDecoratorFunc(target: Object, propertyKey: string | symbol,parameterIndex: number): void { 
  console.log(target)
  console.log(propertyKey)
  console.log(parameterIndex)
}
```

#### 装饰器函数形参

方法装饰器创建函数默认接收以下 3 个形参：

- **`target`：**
  - **当被标注的是实例方法的形参时， `target` 为形参属性类型的实例对象**
  - **当被标注的是 `static` 静态方法的形参时， `target` 为函数形参所属方法的所属类的 `class` 类构造，即类名**
- **`propertyKey`：函数形参所属的方法名**
- **`parameterIndex`：函数参数定义的顺序位置。以 0 开始**

#### 使用

```typescript
// 参数装饰器
const paramsDecorator: ParameterDecorator = (target: Object, propertyKey: string | symbol,parameterIndex: number): void => { 
  console.log(target) // 函数形参所在的方法的类的类构造 [class _Params_]
  console.log(propertyKey) // 函数形参所在的方法名 getParams
  console.log(parameterIndex) // 函数形参的位置 1
}

function paramsDecoratorFunc(target: Object, propertyKey: string | symbol,parameterIndex: number): void { 
  console.log(target) // 函数形参所在的方法的类的类构造 {}
  console.log(propertyKey) // 函数形参所在的方法名 setParams
  console.log(parameterIndex) // 函数形参的位置 0
}
```

**装饰器使用 `@[函数名]` 的形式标注在参数名之前**：

```typescript
class _Params_ { 
  public static getParams(name: string, @paramsDecorator total: number) { 
    console.log(name,total)
  }

  public setParams(@paramsDecoratorFunc name: string) { 
    console.log(name)
  }
}

let params: _Params_ = new _Params_()

_Params_.getParams('JavaScript',120)
params.setParams('JavaScript')
```

## 高级类型工具

### keyof 类型属性查询

TypeScript 提供了 `keyof` 关键字用于**遍历某个对象类型的所有键并组成一个联合类型**返回。

语法：**`keyof T`**

原理：遍历 `T` 类型的所有属性名，并依次映射组成一个联合类型。

```typescript
type Computer = {
  name: string;
  price: number;
  brand: string;
};

type ComputerKeys = keyof Computer; // 等价于 type ComputerKeys = 'name' | 'price' | 'brand'
const computer: ComputerKeys = "name"; // computer 类型: 'name' | 'price' | 'brand'
```

注意：**`keyof` 的参数是类型，若为值，则需要先通过 `typeof` 查询出类型再给 `keyof` 遍历**。

```typescript
const numType: number[] = [1,2,3]

type ArrKeys = keyof typeof numType;
```

#### 结合其他类型

- 类：**只会映射出 `public` 成员，`private`、`protected` 成员不会映射**
  
  ```typescript
  class Person {
    public name: string;
    public age: number;
  
    // private 和 protected 的属性名不会出现在 keyof 的结果中
    private id: number;
    protected ace: string;
  
    constructor(name: string, age: number, id: number, ace: string) {
      this.name = name;
      this.age = age;
      this.id = id;
      this.ace = ace;
    }
  }
  
  type PersonKeys = keyof Person;
  const person: PersonKeys = "name"; // person 类型: 'name' | 'age'
  ```

- 数组/元组：如果 keyof 要查询的是一个数组类型，那么返回的结果会是**数组类型的所有属性和方法**
  
  ```typescript
  // 数组：arr 是一个值，先通过 typeof 提取类型，再给 keyof 遍历出数组类型的属性/方法
  const arr: string[] = ["a", "b", "c"];
  type ArrKeys = keyof typeof arr; // ArrKeys: 'at' | "length" | "push" | "pop" | "concat" |...
  const arrKeys: ArrKeys = "at";
  
  // 元组
  type Tuple = [string, number]
  type TupleKeys = keyof Tuple // TupleKeys: '0' | '1' | 'at' | "length" | "push" | "pop" | "concat" |...
  const tuplekeys: TupleKeys = '0'
  ```

- 枚举：由于 `keyof` 的参数是一个类型，而 `Status` 是一个值，需要**先通过 `typeof` 提取出 `Status` 枚举的类型再遍历类型的属性**
  
  ```typescript
  enum Status {
    Success,
    Error,
    Warning,
    Danger
  }
  
  type StatusKeys = keyof typeof Status // StatusKeys: 'Success' | 'Error' | 'Warning' | 'Danger'
  const statusKeys: StatusKeys = 'Success'
  ```

#### 应用场景

- 类型安全的属性访问：在多泛型 `<T,U>`场景中，`U` 参数需要来自 `T` 类型的属性，故需要通过 **`extends keyof`** 的形式来获取。
  
  ```typescript
  function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key]; // 类型安全
  }
  
  const person = {
    name: "Alice",
    age: 30,
    city: "Beijing"
  };
  
  const name = getProperty(person, "name"); // string
  const age = getProperty(person, "age");   // number
  // getProperty(person, "salary");         // ❌ 错误：salary 不在 keyof 中
  ```

- **`in keyof`** 创建映射类型

- ...

### in 映射类型

TypeScript 提供了 `in` 操作符，它可以**遍历出一个类型的所有键【属性名】，并依次为属性名添加一个类型**。

#### 基本语法 [K in T]

```typescript
[ K in T ]: <Type>
```

- **`K`** 占位符： **`T` 类型的属性名**
- **`T `**占位符：**要被 `in` 操作符遍历的类型**
- **`<Type>`**：**每次被 `in` 遍历出的 `K` 属性所赋予的类型**

概念：**`in` 操作符遍历 `T` 类型的所有属性名，并给每次遍历到的属性名赋予一个类型 `<Type>`**，类似于 JavaScript 中的 **for...in** 语句

> 可以解释为：
> 
> ```typescript
> for(let K in T) {
>     K:<Type> // 赋予类型
> }
> ```

##### 遍历联合类型

- **`[K in T]` 语法只适合用于遍历映射 `x|y` 联合类型**，若需要映射一个**复杂对象类型**，需要**结合 `keyof` 一起使用**。

```typescript
type Union = "red" | "green" | "blue";
type UnionKeys = {
  [K in Union]: string;
}

/**
type UnionKeys = {
  red: string;
  green: string;
  blue: string;
}
*/

const unionKeys: UnionKeys = {
  red: "red",
  green: "green",
  blue: "blue",
};
```

注意：**由于 `in` 是创建一个新类型，所以通常使用 `type` 进行接收**。

#### in keyof 映射复杂类型

当想要对复杂类型进行遍历映射它的属性名时，需要通过 `in keyof` 配合使用来实现。

##### 基本用法  [K in keyof T]

语法：**`[K in keyof T]: <Type>`**

作用：**设置`T`类型的所有属性为指定类型 <Type.>**

描述：先用 **`keyof`** 遍历出 **`T` 类型的所有属性名形成一个联合类型**，再由 **`in` 遍历所有属性名组成的联合类型**，最终**给每个属性名赋予 `<Type>` 类型**。

>  内部逻辑：
> 
> ```typescript
> let obj = { name: 'jack', age: 18 }
> let T = Object.keys(obj) // 'name' | 'age' 属性名集合
> for(let K in T) { // 遍历出 T 属性名列表的每个属性
>     K<Type> // 依次给每个属性 K 赋予类型 <Type>
> }
> ```

示例：

```typescript
type Good = {
  name: string;
  banner: string | undefined;
  price: number;
};

type GoodType = {
  [K in keyof Good]: string; // 为每个 Good 的属性 name | banner | price 都赋予 string 类型
};

/**
 * type GoodType = {
    name: string;
    banner: string;
    price: string;
}
 */
```

##### 进阶用法

**`in keyof`** 配合**泛型、条件类型**等可以有很多种高级类型的声明语法，从而实现**不同功能的高级类型工具**：

###### [K in keyof T]: T[K] 拷贝

原理：将**每个从 `T` 类型中遍历出的属性名 `K`** 都赋予 **当前遍历的 `T` 类型属性的类型**。相当于是**拷贝了类型`T` 的一份类型副本**。

> 内部逻辑：
> 
> ```typescript
> let obj = { name: 'jack', age: 18 }
> let T = Object.keys(obj) // 'name' | 'age' 属性名集合
> for(let K in T) { // 遍历出 T 属性名列表的每个属性
>     K<Type> = T[K] // 又赋予属性 K 它自身原来的类型
> }
> ```

示例：

```typescript
type Banner = { name: string; level: number; }

type BannerCopyType = {
  [K in keyof Banner]: Banner[K] // K 属性类型还是 Banner 的属性 K 的类型，也就是它自身
}

/**
type BannerType = { name: string; level: number; }
 */
```

由于 `Banner` 类型传递是死的，故可以使用**泛型优化**：

```typescript
// 采用泛型优化类型的传递
type CopyType<T> = { [K in keyof T]: T[K] }

type BannerCopyType = CopyType<Banner>

/**
type BannerCopyType = { name: string; level: number; }
 */
```

###### [K in keyof T]?: T[K] 可选

作用：**为每个属性 `K` 后面添加 `?` 修饰符**，可以**将`T`类型的所有属性**都设置为**可选**属性。

> 相当于类型工具 **Partial<T.>**

```typescript
type Partial<T> {
  [K in keyof T]?: T[K]
}

type Food = { name: string; price: number; }
type PartialFood = Partial<Food>

/* type PartialFood = { name?: string; price?: number; } */
```

###### [K in keyof T]-?: T[K] 去除可选

作用：**为每个属性 `K` 后面添加 `-?` 修饰符**，可以**去除 `T`类型的所有可选属性**，从而都设置为**必选**属性。

> 相当于类型工具 **Required<T.>**

```typescript
type Required<T> = {
  [K in keyof T]-?: T[K]
}

type Hack = { name: string; level?: number; }
type HackRequired = Required<Hack>

/* type HackRequired = { name: string; level: number; } */
```

###### readonly [K in keyof T]-?: T[K] 只读

作用：**为每个属性 `K` 前面添加 `readonly` 修饰符**，可以**将`T`类型的所有属性**都设置为**只读**属性。

> 相当于类型工具 **Readonly<T.>**

```typescript
type Readonly<T> = {
  readonly [K in keyof T]: T[K]
}

type ID = {  id: number;  uuid: string; }
type ReadonlyID = Readonly<ID>

/* type ReadonlyID = { readonly id: number; readonly uuid: string; } */
```

###### -readonly [K in keyof T]: T[K] 去除只读

作用：**为每个属性 `K` 前面添加 `-readonly` 修饰符**，可以**去除`T`类型的所有属性的 readonly 修饰符**，从而都设置为**可读写**属性。

> 相当于类型工具 **Mutable<T.>**

```typescript
type Mutable<T> = {
  -readonly [K in keyof T]: T[K]
}

type ReadonlyIDType = { readonly id: number; readonly uuid: string; }
type MutableIDType = Mutable<ReadonlyIDType>

/* type MutableIDType = { id: number; uuid: string; } */
```

### 索引类型

TS  中的索引类型非常广泛，包含了 `in` 映射类型、`keyof` 类型查询操作符、`[key: T]` 索引签名、`T[K]` 索引访问等...

#### T[K] 索引访问类型

TypeScript 支持使用 **`T[K]`** 的语法来 **获取一个类型的某个属性的类型**。

- `T` 是一个**类型**
- `K` 是 **`T` 类型的属性名**

##### T[K] 查询单个属性类型

作用：**获取 `T` 类型中 `K`属性的类型**

```typescript
type Point = { x: number; y: number; z: boolean }

type PointX = Point['x'] // number
// 提取出 `Props3` 类型中 `x` 属性的类型 `number` 声明为 `PropX` 的类型。
```

##### 查询多个属性类型

同时查询一个类型中多个属性的类型，有 2 种语法：

###### T[K1| K2...] 语法

作用：**查询出 `T` 类型中 `K1`  和 `K2` 属性的类型，并组合为一个联合类型**。

```typescript
type Point = { x: number; y: number; z: boolean }

type PointXYZ = Point['x' | 'y' | 'z'] // PointXYZ: number | boolean
```

###### T[keyof T] 语法

作用：**通过 `keyof` 关键字遍历 `Type` 类型中所有属性的类型，并组合为一个联合类型**。

> `keyof` 是 ES6 中的对象键枚举运算符，用于**一次性遍历获取对象的所有键**。

```typescript
type Point = { x: number; y: number; z: boolean }

type PointXYZ = Point[keyof Point] //  PointXYZ: number | boolean
```

### 条件类型

条件类型是 TypeScript 中一种高级类型，它可以**根据类型关系进行类型选择**，类似于 JavaScript 的三目运算符。

#### 基本语法

通常配合 `extends` 使用来进行类型约束：

```typescript
T extends U ? X : Y
```

其中，`T`,`U`,`X`,`Y` 都是一个类型，表示**判断 `T` 类型是否是 `U` 类型的子类，是则赋予 `X` 类型，否则赋予 `Y` 类型**。

示例：

```typescript
// ----- 字面量类型
// 字符串
type Language<T> = T extends "JavaScript" ? "JS" : "Other";

type LanguageType = Language<"JavaScript">; // type LanguageType = "JS"
type LanguageType2 = Language<"TypeScript">; // type LanguageType2 = "Other"

// 布尔
type BooleanType<T> = T extends true ? true : false;
// 数值
type NumberType<T> = T extends 1 ? 1 : 0;
//...

// ------ 对象类型
type ObjectType<T> = T extends { name: string } ? { name: string } : { age: number };
// 联合类型
type UnionType<T> = T extends "red" | "green" | "blue" ? string : number;
// 枚举
type EnumType<T> = T extends Status.Success ? "Success" : "Other";
// 元组
type TupleType<T> = T extends [string, number] ? true : false;
```

#### 类型推断 infer

### 模板字面量类型

## 类型兼容性

### 类型系统

首先认识类型系统，在强类型编程语言中，根据编程语言对于类型检查的行为不同，分别有 2 套类型系统：

- **Structural Type System 结构化类型系统**
  - **关注 2 个类型之间内部的形状结构是否相同**
- **Nominal Type System 标明类型系统**
  - **关注 2 个类型之间的类名是否相同**

TS 所采用的是**结构化类型系统**，也叫**duck typing 鸭子辩证型**，即**当声明了类型的变量要被赋予另一种类型实例时，此时类型检查关注的是两个类型之间内部的形状结构是否相同，如果相同即使 2 个类型名称不一样也是可以互相赋值的；否则如果形状结构不一致，则不允许赋值，会报错**。

> 例如：
> 
> ```typescript
> class Point { x: number; y: number; }
> class Point2D {  x: number; y: number;}
> 
> let point: Point = new Point2D()
> ```
> 
> 从以上代码可以看出，`Point`  和 `Point2D` 是**类名不同，形状结构完全相同的 2 个类**，此时 TS 会**认为它们属于同一种类型**，故允许 `Point` 类型的变量被赋值为 `Point2D` 类型的实例。

而 Java、C# 等编程语言所采用的**标明类型系统**，则是**关注 2 个类型之间的类名是否相同，如果相同则允许互相赋值，否则报错**。

### 概述

​    JavaScript 是一门弱类型语言，它对类型的弱校验，正因为如此，才有了 TypeScript 这个强类型语言系统的出现，来弥补类型检查的短板。但 TypeScript 在实现类型强校验的同时，还要满足 JavaScript 灵活的特点，于是便有了类型兼容性的概念。

​    所谓的类型兼容性其实就是**用于确定一个类型能否赋值给其他类型**。由于 TS 采用的是**结构化类型系统**，**一种用双方类型成员结构来描述最终类型的方式，再结合满足 JavaScript 的灵活特点**，故出现了以 **`如果 x 类型要兼容 y 类型，那么 y 类型至少要具有与 x 类型相同的属性`**  为原则的类型兼容性处理

### 特殊类型之间的兼容性

#### any 类型

#### never 类型

#### unknown 类型

### 对象之间的类型兼容性

解释：**对于对象类型来说，如果 `y` 类型的成员至少与 `x` 类型相同（个数、类型相同），则 `x` 类型可以兼容 `y` 类型。（成员多的可以赋值给成员少的）**。

例如：

```typescript
class Point2D {  x: number; y: number;}
class Point3D { x: number; y: number; z: number }

let point2d: Point2D = new Point3D()
```

解释：

- `Point3D` 类型的成员完全可以包含 `Point2D` 的成员，则 `Point3D` 类型兼容 `Point2D` 类型
- 所以 `Point3D` 类型可以赋值给 `Point2D` 类型的变量

### 接口/类之间的类型兼容性

接口之间的兼容性与对象类型之间的兼容性差别不大，效果也是一样的。

解释：**对于接口类型来说，如果 `y` 类型的成员至少与 `x` 类型相同（个数、类型相同），则 `x` 类型可以兼容 `y` 类型。（成员多的可以赋值给成员少的）**。

- 同时，**接口类型可以赋值给某个类，前提是接口类型兼容这个类表示的对象类型**。

```typescript
interface _2D { x: number; y: number; }
interface _3D { x: number; y: number; z: number }

class P_3D { x: number; y: number; z: number }

let p3d: _2D = new P_3D() // 类与接口之间赋值，P_3D 能完全包含 _2D ，所以允许赋值
let d3: _3D = new P_3D() // 同上
let d2: _2D = d3
```

### 函数之间的类型兼容性

函数之间的兼容性要考虑**函数的形参个数、形参接收类型、返回值类型**。

#### 形参数量

- 参数数量：**若 `y` 函数形参可以包含 `x` 函数的形参，且类型顺序一致，那么则 `y` 函数可以兼容 `x` 函数 （参数少的可以赋值给多的）。**
- **函数形参名不一致没关系，只要形参的类型顺序、函数返回值一致即可。**

> 以下代码中，`x,y` 函数返回值都是 void，y 函数的形参类型顺序与 x 函数一致，且 y 函数形参个数比 x 函数多。所以 y 函数可以兼容 x 函数

```typescript
type xFunc = (a: number) => void
type yFunc = (x: number, y: number) => void

let xFunc_: xFunc = (a: number) => void {}
let yFunc_: yFunc = xFunc_

// let x: xFunc = yFunc_ // Error
```

##### 数组 forEach

在 JS 当中，省略用不到的函数形参是很常见的操作，这样的操作方式也促成了 TS 中函数之间的类型兼容性。

例如：数组的 `forEach()` 函数：

```javascript
const arr = [1,2,3]

arr.forEach(() => {})
arr.forEach((item) => {})
arr.forEach((item,index) => {})
arr.forEach((item,index,array) => {})
```

在 TS 看来，**`forEach` 函数的类型会被自动推论为 `(item: number,index: number,array: number[]) => void`，由于函数之间存在类型兼容性，所以在传入回调函数时，就算传入的回调函数形参不传或者传了少个也是被允许的**。

#### 参数类型

- 参数类型：**若 2 个函数之间的形参类型顺序一致、类型也一致、返回值也一致，则按照形参个数多的兼容少的**。

- **如果函数的形参类型是对象类型，那么就需将形参对象拆解开来，将对象的属性个数看做成函数形参的个数，对象属性多的兼容少的。**
  
  > **接口/类 之间是类型兼容性是属性多的可以赋值给属性少的，但运用在函数上时是看属性少的可以赋值给属性多的**。

```typescript
interface Obj1 { x: number; y: number }
interface Obj2 { x: number; y: number; z: number }

type F1 = (o: Obj1) => void // F1 函数的形参看做是 { x: number; y: number }
type F2 = (o: Obj2) => void // F2 函数的形参看做是 { x: number; y: number;z: number }

// 故 F2 函数兼容 F1，F1 函数类型可以被赋值给 F2 函数类型，反之则不允许

let f1: F1 = (o: Obj1) => void {}
let f2: F2 = f1
```

#### 返回值类型

- 如果 2 个函数的返回值类型都是**原始类型**，则 2 个**函数返回值类型需相同**，才可以互相兼容

```typescript
type F1 = () => string
type F2 = () => string

let f5: F5
let f6: F6 = F5
f5 = F6
```

- 如果 2 个函数的返回值类型都是**对象类型**，则**对象类型成员多的兼容对象类型成员少的**

```typescript
type F7 = () => { name: string }
type F8 = () => { name: string; age: number }

let f7: F7
let f8: F8

f7 = f8 // 返回值类型成员多的可以赋值给成员少的，向下兼容
// f8 = f7 // Error
```

## .d.ts 类型声明文件

### 概述

由于Node.js 与浏览器环境都不认识 TS 语言，所以最终都会将 `.ts` 文件编译成 `.js` 文件在浏览器环境中运行。但因为是 TS 语言提供了类型，才有了代码提示和类型保护机制，在编译成 `.js` 文件后这会导致 TS 的类型机制在 JS 中无法提现出来，从而失去了 TS 的类型保护效果。于是，**TS 为了防止 `.ts` 文件编译成 `.js` 文件后失去了类型系统机制，提供了类型声明文件**。

类型声明文件：**以 `xx.d.ts` 文件命名，内部统一管理在 TS 项目中所使用到的所有类型，用来给 TS 项目编译后的 JS 库提供类型信息**。

>  例如：`axios` 库，在我们使用 `axios` 库的方法时，虽然是 `.js` 文件，但照样会有对应的类型代码提示，这是因为 `axios` 库提供了它自身的 `index.d.ts` 文件。
> 
> ![](media/axios 库的类型声明文件.png)

#### 文件类型

TS 项目中主要有 2 种文件类型：`.ts` 和 `.d.ts` 文件：

- **`.ts` 文件（implementation 代码实现文件）：即可声明类型信息，也可编写执行代码，最终会被编译成 `.js` 文件执行**
- **`.d.ts` 文件（declaration 类型声明文件）：只能用于声明 `.js` 文件中引用的类型信息，不可编写执行代码，不会被编译成 `.js` 文件**

### 内置类型声明文件

默认情况下：

- **原生  JS API** ：TS 已经内置了对所有原生 JS API 中引用的类型声明文件，存储在 **`lib.es5.d.ts`** 文件中。
- **DOM/BOM**：而对于浏览器环境的DOM / BOM API ，则是 内置在了 **`lib.dom.d.ts`** 文件中。

以上  2 个文件，**TS 会默认自动加载**，让我们在使用这些原生 API 时也会提供对应的代码提示和类型保护机制。

### 第三方库类型声明文件

一般情况下，支持 TS 的第三方库都会有它们自带的 `.d.ts` 类型声明文件，而它们有 2 种存在形式：

- **库自带类型声明文件**

正常情况下，**导入第三方库后，TS 就会自动加载第三方库自带的 `.d.ts`类型声明文件，以提供该库的类型声明**。

- **由 DefinitelyTyped 提供**

#### DefinitelyTyped 库

> ​    由于历史关系，很多已有的 JS  第三方库都没有自带类型声明文件，这就导致了在 TS 项目中无法使用这些 JS 第三方库；微软为了解决这一问题，自发推动 TS 社区创建了 `DefinitelyTyped` 项目，该项目收集了目前 `npm` 上绝大多数我们能使用到的第三方库的类型补充声明文件，同时，`npm` 也开设了 `@types` 分支文件夹，用于存储第三方库的类型补充声明文件；我们在使用一些没有类型补充声明的第三方库时，只需去查找是否有它的类型补充声明库即可，如果有，则 `npm install` 下载到本地的 `node_modules/@types` 目录下，TS 会去自动查找并加载该目录下的类型补充文件。（也可以创建一个 `declare module ` 模块声明来兼容）这样我们就可以兼容那些第三方库在迁入到 TS 项目中使用了。

DefinitelyTyped 是一个GitHub 仓库，专门用来**提供我们可能会用到的所有第三方库的高质量 TS 类型声明文件**。

​    一般情况下，我们在 TS 项目中安装某个第三库时，如果**该库支持 TS 类型声明，但没有自带类型声明文件**，那么就会自动提示我们安装对应的库类型声明文件，这时候我们就可以通过 **`npm/yarn` 去下载 DefinitelyTyped 仓库中为这个第三方库提供的类型声明文件，下载包命名格式为 `@types/*`**。

​    当安装好 `@types/*` 类型声明包后，会**存放在 `node_modules/` 目录下的 `@types/` 目录中**，**TS 会去该路径查找并加载类型声明包**，以提供第三方库的类型声明。

> 例如：`lodash`
> 
> ```npm
> npm install @types/lodash -D
> ```

![](media/@types 目录.png)

##### @types 目录

在 Typescript 2.0 之后，TypeScript 将会**默认的查看 `./node_modules/@types` 文件夹，自动从这里来获取模块的类型定义**，当然了，你需要独立安装这个类型定义。Microsoft 在 [The Future of Declaration Files ](https://link.juejin.cn?target=https%3A%2F%2Fblogs.msdn.microsoft.com%2Ftypescript%2F2016%2F06%2F15%2Fthe-future-of-declaration-files%2F)介绍了 TypeScript 的这个新特性。

默认情况下，**所有的 @types 包都会在编译时应用，任意层的 node_modules/@types 都会被使用**，进一步说，在 `./node_modules/@types/` , `../node_modules/@types/`, `../../node_modules/@types/` 都被应用。

> `@types`是`npm`的一个分支，用来存放`*.d.ts`文件，如果对应的`npm`包存放在`@types`中，要使用必须下载！如果是自己本地的`*.d.ts`申明文件，则和@types没有任何关系！

##### 配置加载路径

如果你的 `d.ts` 类型声明文件不在这个文件夹中，可以使用 **typesRoot** 来配置，只有在 **typeRoots** 中的包才会被包含：

```json
{
   "compilerOptions": {
       "typeRoots" : ["./typings"]
   }
}
```

现在，**只有在 ./typings 中的才会应用，而 ./node_modules/@types 中的则不会**。 如果配置了 **types**，则**只有列出的包才会包含**：

```json
{
   "compilerOptions": {
       "types" : ["node", "lodash", "express"]
   }
}
```

这样将只会包含 `./node_modules/@types/node`, `./node_modules/@types/lodash` 和 `./node_modules/@types/express `，其它的则不会被包含进来。如果配置为`"types": []`则不会包含任何包。

### 自定义类型声明文件

#### 使用 .d.ts 文件的场景

- **类型共享**

如果 TS 项目中有多个 `.ts` 文件都用到了同一种类型，此时可以创建 `.d.ts` 文件提供该类型，实现**类型共享**。

- **JS 项目迁移**

若想要将 JS 项目迁移到 TS 项目中，以下情况都需要用到 `.d.ts` 类型声明文件：

- 为了给**`.js`文件提供类型声明**
- 自己成为一个第三方库的作者提供给他人使用

步骤：当**在 TS 中引入 `.js` 文件使用**时，需**创建对应同名的 `.d.ts` 类型声明文件**，TS 会自动加载，以提供类型声明。

> 例如：TS 项目中引入了 `utils.js` ，那么就得提供同名的 `utils.d.ts` 类型声明文件。

若不符合以上 2 种情况，则直接使用 `.ts` 文件即可，不需要额外创建 `.d.ts` 文件。

> 注：若项目是 **Webpack** 构建的，则需额外提供 **`ts-loader` 插件配置来处理 `.ts` 和 `.tsx` 文件**。

#### declare 全局声明

概念：**TS 项目用到了多少个 `.js` 文件，就需要创建若干个相关的同名 `.d.ts` 文件，并在 `.d.ts` 文件中通过 `declare` 关键字声明好 `.js` 文件中所使用到的变量、函数、类的类型，方便 `.ts` 文件引入使用**。

作用：用于声明**变量、函数、类的全局类型**、声明 **namespace 全局作用域、module 全局模块**等。

##### 声明变量类型

```typescript
    declare      let    count:     number
//    声明全局类型  变量    全局变量名称  类型    
```

> 注意：**`declare` 必须作为第一个顶层关键字定义**。

在`.d.ts` 文件中 ：

- 对于 **`type`、`interface...`** 等 TS 内置类型就是用来明确 TS 变量类型的，则可以**省略 `declare` 关键字**
- 对于 **`let`、`var`、`function...`** 等具备双重含义的变量（JS、TS 都能用），应**使用 `declare` 关键字**，**明确此处用于变量的类型声明，而非新建变量**，以便在 `.js` 和 `.ts` 文件区分。

> **TS 会自动加载 `declare` 声明的全局变量给开发者使用**，这就是为什么我们能在 TS 中直接调用 `NaN/Infinity/parseInt...` 等全局 APi 的原因。

![](media/.d.ts 文件 declare 关键字含义.png)

##### namespace 作用域

> 注：已经被 `import/export` 规范取代

为了防止类型命名重复，可使用 `namespace` 定义命名空间，分离重复的类型，顶层的 `namespace` 需要 `declare` 输出到外部环境，子命名空间不需要 `declare`。

```typescript
declare namespace tasaid {
    // 这里不能 declare
    interface Blog {
        website: string
    } 
}

export { tasaid }
```

```typescript
// typescript-test index.ts
import { tasaid } from  'typescript-desc'

const blog: tasaid.Blog = { website: 'http://tasaid.com' }
```

##### module 模块

> 注：已经被 `import/export` 规范取代

**`declare module` 是在 TypeScript 中声明一个模块的语法**。它通常**用于为 JavaScript 模块（如 npm 包）或其他非 TypeScript 文件（如 Vue 的单文件组件）提供类型信息**。这样，在 TypeScript 代码中引入这些模块时，编译器会使用你在 `.d.ts` 文件中定义的类型信息进行类型检查和代码提示。

**在 `declare module` 后，你可以跟着模块名或文件名**。

- 如果你**需要声明一个 npm 包或自定义模块的类型信息，可以使用模块名**

> 例如，假设你有一个名为 `my-js-module.js` 的 JavaScript 文件：
> 
> ```javascript
> // my-js-module.js
> function greet(name) {
>   return 'Hello, ' + name;
> }
> 
> module.exports = {
>   greet,
> };
> ```
> 
> 然后你在 TypeScript 项目中引入这个模块：
> 
> ```typescript
> // main.ts
> import { greet } from 'my-js-module';
> ```
> 
> 为了让 TypeScript 编译器能正确理解 `my-js-module` 模块的类型信息，你需要创建一个名为 `my-js-module.d.ts` 的类型声明文件，如下所示：
> 
> ```typescript
> // 定义 jsModule 需要用到的类型命名空间
> declare namespace jsModule {
>     // 定义基本使用的类型
>     type Selector = string;
>     type TypeOrArray<T> = T | T[];
>     type htmlString = string;
> }
> 
> // my-js-module.d.ts
> declare module 'my-js-module' {
>   export function greet(name: string): string;
>   // module 中要使用 export = 而不是 export default
>   export = jsModule;
> }
> ```
> 
> 这样，在 TypeScript 项目中引用 `my-js-module` 时，编译器就能正确地进行类型检查和代码提示了。

- 如果你**需要为特定文件或文件模式提供类型信息，可以使用文件名或文件名模式（如 `*.vue`）**

> ```typescript
> // 声明一个模块，用于匹配所有以 ".vue" 结尾的文件
> declare module "*.vue" {
>   // 从 "vue" 中导入 DefineComponent 类型
>   import { DefineComponent } from "vue";
> 
>   // 定义一个类型为 DefineComponent 的变量 component
>   // 它具有三个泛型参数，分别表示组件的 props、组件的 data 和其他的类型。
>   // 在这里，我们使用空对象（{}）表示没有 props，使用空对象（{}）表示没有 data，使用 any 表示其他类型可以是任意值。
>   const component: DefineComponent<{}, {}, any>;
> 
>   // 导出 component 变量，这样其他地方在导入 ".vue" 文件时，TypeScript 编译器会将它识别为一个 Vue 组件
>   export default component;
> }
> ```

- 同时你也可以**为某个模块扩展一些属性/方法**：

```typescript
// typescript-test global.d.ts
import "typescript-desc";  // 注意这里一定要先引入，不然就不是扩展会变成覆盖

declare module "typescript-desc" {
  // 给typescript-desc扩展的方法声明
  export function customGetAgeFunction(age: number): void
}
```

```typescript
// typescript-test index.ts
import { getName, MyPlugin, customGetAgeFunction } from 'typescript-desc';

getName('zzp');
MyPlugin.f('1');
customGetAgeFunction(18); // 当然这里会报错，因为typescript-desc中没有对customGetAgeFunction函数进行实现
```

#### 模块化

类型声明文件的编写与使用的环境有关，根据不同环境来使用不同的模块化语法，目前最常用的是 `ESModule (import/export)` 语法。

##### package.json 配置

若想让 TS 项目**支持 ESModule 规范**，需要在 **`package.json`** 配置选项中添加 **`type: "module"`**。

`package.json`：

```typescript
{
  "name": "my-ts-project",
  "version": "1.0.0",
  "description": "",
  "main": "dist/index.js",
  "type": "module",  // 如果使用ESM方案，添加这个；CommonJS方案则删掉或设为"commonjs"

  "scripts": {
    /* 开发阶段：实时编译 + 运行 */
    "dev:tsc": "tsc --watch",                          // 监听模式编译
    "dev:node": "node --watch dist/index.js",          // 监听模式运行（Node.js 18+）

    /* 开发阶段：使用 ts-node 直接运行 .ts 文件（推荐） */
    "dev": "ts-node --esm src/index.ts",               // ESM 模式直接运行
    "dev:cjs": "ts-node src/index.ts",                  // CommonJS 模式直接运行

    /* 生产构建 */
    "build": "tsc",                                      // 一次编译
    "build:clean": "rm -rf dist && tsc",                 // 清理后编译

    /* 运行编译后的代码 */
    "start": "node dist/index.js",

    /* 类型检查（不输出文件） */
    "type-check": "tsc --noEmit",

    /* 开发调试（配合 ts-node） */
    "dev:inspect": "node --inspect -r ts-node/register src/index.ts"
  },

  "devDependencies": {
    "typescript": "^5.3.3",
    "@types/node": "^20.10.0",      // Node.js 类型定义
    "ts-node": "^10.9.2"             // 可选：直接运行 .ts 文件
  }
}
```

##### 语法

- **在 `.d.ts` 文件中：通过 `export` 对外导出共享类型**

```typescript
export declare let a1: number
export declare let a2: string

// 或
declare let a1: number
declare let a2: string

export { a1,a2 }
```

- **在 `.ts` 文件中：通过 `import type` 引入共享类型使用**

```typescript
import type { a1, a2 } from './index' // 在导入时，必须省略 `.d.ts` 文件后缀，否则会报错

const a: a1 = 2
const a: a2 = 'hello'
```

注：若想**省略 `import type` 的 `type` 关键字**，有两种方案：

- 设置 **`package.json` 配置文件中的 `type: "module"`** 【推荐】
- 设置 **`tsconfig.json`** 配置文件中的 **`"verbatimModuleSyntax": false`**。 【临时方案】

### 发布库

当你完成一个lib库开发，这个时候需要对外提供你的 `.d.ts`声明文件，具体有以下几个步骤：

1. 在`package.json`中的`types`和`typings` 字段，如：`"types":"dist/typings/index.d.ts"`
2. 在项目根目录创建 `typings`目录 ，新建一个`index.d.ts` 用来暴露你lib库相关的声明
3. 在`tsconfig.json`配置文件中，添加入口，如：`"includes":["./typings/index.d.ts"]`

#### 配置文件

##### package.json 配置

当开发好 TS 库，需要对 `npm` 发布时，需要**对开发者声明这个库的 `.d.ts` 文件索引位置**，通过 `package.json` 配置文件中的 **`typings` 或 `types`** 字段配置。

###### typings | types 选项

描述：**库作者用来给开发者下载到本地后TS编译器查询并加载的第三方库 .d.ts 文件引用位置**，但在本地的源码项目中是通过 `tsconfig.json` 文件进行类型查找的。

> 注：`typings` 和 `types` 字段作用一致。

`package.json`示例如下：

```json
{
  "name": "@node-gptcommit/git-utils",
  "version": "1.0.0",
  "description": "关于git的一些工具函数",
  "main": "dist/index.js",
  "types": "./dist/typings/index.d.ts",
  // "typings": "./dist/typings/index.d.ts", 两者是相等的
  "type": "module", // 表示这个项目是通过 ESModule 规范来进行模块导入导出的 (import/export)
  "scripts": {
    "build": "tsc -p tsconfig.release.json --outDir dist && cp -r typings dist"
  },
  "devDependencies": {
    "@types/node": "^16",
    "tslib": "^2.2.0",
    "typescript": "^4.7.2"
  },
  "dependencies": {
    "simple-git": "^3.17.0"
  },
  "author": "qborfy",
  "license": "MIT"
}
```

##### tsconfig.json

```json
{
  "include": [
    "src/*",
    "typings/index.d.ts"
  ],
  "compilerOptions": {
    "baseUrl": ".",
    "rootDir": ".",
    "target": "ES2019",
    "module": "ESNext",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "noImplicitOverride": true,
    "noUnusedLocals": true,
    "useUnknownInCatchVariables": false,
    "declaration": true,
    "declarationDir": "dist"
  },
  "exclude": ["node_modules"]
}
```

#### 发布

发布声明文件一般有两种做法：

- 发布到`@types/xxx` ，在`types`目录下新建一个`package.json`去维护 【不推荐】
- `npm包`一起发布 【推荐】

### 类型查找机制

在 TypeScript 项目内部，有一个类型查找的流程，用于查找区分本地项目和第三方库的类型声明文件。

#### 发布库到 `npm`

主要是配置 `package.json` 中的 `typings` 或 `types` 字段：

库结构：

> awesome-utils/
> ├── dist/
> │   ├── index.js          # 编译后的代码
> │   └── index.d.ts        # 类型声明文件
> ├── package.json          # 发布到 npm 的配置
> └── src/
>     └── index.ts          # 源码（不发布到 npm）

##### package.json 配置

```json
{
  "name": "awesome-utils",
  "version": "1.0.0",
  "main": "dist/index.js",      // 告诉 Node.js：代码入口在这里
  "types": "dist/index.d.ts",   // 告诉 TypeScript：类型定义在这里
  // 或者 "typings": "dist/index.d.ts"（两者完全等价）
}
```

当其他开发者通过 `npm i` 下载库到本地后：

```typescript
// 安装后，开发者直接导入，TypeScript 自动找到类型定义
import { someFunction } from 'awesome-utils';

// TypeScript 会去读取 node_modules/awesome-utils/dist/index.d.ts
// 从而提供类型检查和智能提示
```

注意：**如果第三方库没有自带 `.d.ts` 类型声明文件（没有声明 `types/typings` 字段），则通过 DefinitelyTyped 库将已上传的 `@types/xxx` 第三方库下载到 `/nodule_modules/@types` 目录下**，TypeScript 会自动加载它。

#### 本地项目

项目结构：

> my-project/
> ├── src/
> │   ├── index.ts          # 入口文件
> │   ├── utils/
> │   │   └── helper.ts     # 你写的工具函数
> │   └── types/
> │       └── custom.d.ts    # 自定义类型声明
> ├── tsconfig.json
> └── package.json

##### 类型声明查找规则

在本地项目中，TypeScript 主要遵循以下类型查找规则：

1. **对于你写的 `.ts` 文件**：TypeScript 直接读取源码，类型定义就在代码中
2. **对于同目录的 `.d.ts` 文件**：TypeScript 会自动发现（**通过 `tsconfig.json` 的 `include` 配置**）
3. **对于第三方库**：TypeScript 在 `node_modules` 中寻找，规则如下：
   - 先看库的 `package.json` 中的 `types` 字段
   - 如果没有，尝试读取 `index.d.ts`
   - 如果还没有，根据 `main` 字段推断

流程如图：

![](media/TS 类型查找流程.png)

##### `tsconfig.json` 配置

```json
{
  "compilerOptions": {
    // 1. 指定类型声明文件的查找位置
    "typeRoots": [
      "./node_modules/@types",  // 默认位置
      "./src/types"              // 你自定义的类型目录
    ],

    // 2. 指定需要加载哪些类型包（不指定的话会加载所有）
    "types": [
      "node",        // 只加载 @types/node
      "express"      // 只加载 @types/express
      // 其他 @types 包不会被加载
    ],

    // 3. 自动发现所有类型定义（默认就是 true）
    "allowArbitraryExtensions": true,

    // 4. 允许导入 JSON 模块时获得类型
    "resolveJsonModule": true
  },

  // 5. 明确指定哪些文件需要被编译/类型检查
  "include": [
    "src/**/*",
    "types/**/*.d.ts"
  ]
}
```

## 项目

### 声明公共类型

在 Vue3 + TypeScript 项目中，若想要声明 TS 公共类型给其他组件使用，主要有以下几种方式：

#### 1、创建公共的 .ts 类型文件

针对某个 `.vue` 文件创建单独的 `.ts` 类型文件，采用 **`import type`** 和 **`export type`** 语法进行导入导出。

##### export type 导出

```typescript
interface User {
    name: string;
    age: number;
}

interface ApiResponse {
    //...
}

export type { User, ApiResponse } // 具名导出
export type { User as AppUser } // 别名导出
```

##### import type 导入

```typescript
// 使用 import type 明确导入类型
import type { User, ApiResponse } from './CommonType.ts'
```

#### 2、types 目录统一管理

在项目 `src` 目录下创建 `types` 目录，并根据项目大小来划分模块或者单独的 `.ts` 文件。

##### tsconfig.json 配置路径别名

先在 `tsconfig.json` 配置文件中添加路径别名配置：

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@types/*": ["./src/types/*"]
    }
  }
}
```

##### export * from 统一导出

根据功能模块划分目录层级：

- User 模块：`types/user.ts`：

```typescript
// types/user.ts
export type interface User {
  id: string
  name: string
  email: string
}

export type interface LoginParams {
  username: string
  password: string
}
```

- Button 模块：

```typescript
// types/button.ts
type ButtonSize = 'small' | 'medium' | 'large'
type ButtonType = 'primary' | 'default' | 'danger'

export type { ButtonSize, ButtonType }
```

最终由 `types/index.ts` 统一导出：

```typescript
// types/index.ts（统一导出）
export * from './user'
export * from './button'
```

##### import type 导入

```typescript
import type { User, ButtonSize, ButtonType } from '@/types'
```

最佳实践：

- 简单项目：单个 `types/common.ts` 文件
- 中型项目：按模块分目录（`types/user.ts`、`types/product.ts`）
- 大型项目：按功能模块分目录，每个模块有自己的类型文件

#### 3、组件内定义（局部共享）

可以在一个组件内定义并 `export type`导出类型，并在另一个组件内通过 `import type` 进行导入使用。

- 导出

```vue
<!-- components/BaseButton.vue -->
<script setup lang="ts">
// 定义并导出类型
export interface ButtonProps {
  type: 'primary' | 'default'
  size: 'small' | 'large'
  loading?: boolean
}

const props = defineProps<ButtonProps>()
</script>
```

- 导入

```vue
<!-- 其他组件中使用 -->
<script setup lang="ts">
// 导入其他组件的类型
import type { ButtonProps } from './components/BaseButton.vue'

// 使用类型
const buttonConfig: ButtonProps = {
  type: 'primary',
  size: 'large'
}
</script>
```

#### 4、declare global 声明全局类型

可以**在 `types` 目录下创建一个 `global.d.ts`** ，并采用 **`declare global` 创建一个全局类型模块**，这样其他文件则**直接使用，无需import 导入**。 

`global.d.ts`：

```typescript
// types/global.d.ts
import type { User } from './common'

// 扩展全局命名空间
declare global {
  interface Window {
    __APP_VERSION__: string
  }
  
  type GlobalUser = User
  
  interface ApiResponse<T = any> {
    code: number
    data: T
    message: string
  }
}

// 确保这是一个模块
export {}
```

使用：

```vue
<script setup lang="ts">
// 直接使用，无需导入
const user: GlobalUser = {
  id: '1',
  name: '张三',
  email: 'zhangsan@example.com'
}

const response: ApiResponse<string[]> = {
  code: 200,
  data: ['item1', 'item2'],
  message: 'success'
}
</script>
```

