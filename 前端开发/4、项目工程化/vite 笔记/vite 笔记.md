# Vite

## 前言

### 什么是构建工具？

前端技术日益更新，在前端技术发展 如火如荼的过程当中，诞生出了各种框架、库、轮子等工具，其目的都是为了更好的方便开发者去尽可能的有更好的开发体验及开发效率去处理 `HTML`、`css`、`javascript`  的相关代码文件及静态资源的优化等等；

> 比如 `less` 优化了 `css` 的开发体验及效率、`babel` 兼容了高低版本的 ES 语法，使得浏览器能正常运行起来...

在创建一个现代项目时，我们通常都会根据针对不同的需求功能引入各种框架、库，而每个框架、插件都会有自己的运行方式：

- 比如 `less` 需运行命令  `less xxx.less`  来生成 `css`
- `react/vue` 则需要 `react-compiler/vue-compiler` 插件来生成 JavaScript 代码的 `render()` 函数 
- `babel` 则需要 `babel/core` 、`babel/preset` 等来处理 JS 代码版本降级
- 静态资源需要压缩、优化等处理
- ...

这样，每个插件都需要我们手动去执行一次，且还有规定的执行顺序 ，不能乱，一旦顺序出错，就需要重头再来一次，这样的开发体验着实很差。

所以，构建工具的一个最重要的概念，就是**集成**开发。

#### 集成开发

所谓集成开发，就是**开发者可以根据需求功能随意将现有的各种框架、插件库依据构建工具的语法来组合、集成在一起，最后进行统一管理**。

每个构建工具都会规定第三方依赖库需按照特定的语法进行引入，最后通过构建工具提供的配置文件 （如 `vite.config.js` ）进行统一管理、配置及优化处理。

#### 特性

构建工具的特性：

- **模块化支持**：
  
  - 开发者无需担心引入的第三方依赖库的存放位置，只需直接 `import/require` 引入即可，构建工具会帮你自动在 `node_modules` 中查找并引入

- **处理代码兼容性**：
  
  - 开发者只需引入 `babel` 相关依赖库及对应 `babel.config,js` 配置，构建工具会自动化对项目的代码进行兼容性处理

- **压缩文件**

- **代码分割**

- **HMR 代码热更新**
  
  - 构建工具会自动监听项目文件的变化，当文件变化后会自动帮你调用对应的集成工具进行重新打包，然后在浏览器中运行。
  - 通过开发服务器解决跨域问题

- ...

#### 小结

构建工具的出现是**为了提高我们的开发体验，避免重复的命令操作**，只需要我们提供一个配置文件，并在项目启动时调用一次命令，即可帮我们完成各种引入的插件库的打包处理。**我们只需要关心生产的代码而不用关心代码是如何在浏览器中运行的，如何写得舒服即可**。

## 介绍

Vite 是一种新型前端构建工具，能够显著提升前端开发体验。

官网：https://vitejs.cn/vite3-cn/

特点：

- 内部使用 `Rollup` 工具来打包代码
- 默认基于原生 ESM 语法

### 为什么更推荐使用 `vite`？

**Vue-CLI 的底层是基于 Webpack 工具对项目进行依赖管理、源码转义、压缩等操作，然后套个 Vue 的壳子运行在浏览器上**。

源于 Webpack 的弊端：**在项目一开始启动时，会先经过源码抓取串联、拼接、babel 转编译、压缩等等一系列的工具处理之后，最后整合为浏览器能识别的代码，所以开发阶段每次项目第一次启动时都比较慢，需要加载一段时间才可以正常运行**。

- Webpack 启动流程：

![](./media/Webpack启动流程.png)

> Webpack **会先通过 `entry` 入口配置去查找引用的所有 `route` 组件依赖，从组件依赖中查找引用的所有第三方库依赖，以此形成一个依赖树的结构，最后一起将所有 `module` 模块中的代码进行转义（ES6 -> ES5）、压缩、源码抓取拼接等一系列处理操作之后最终合成一个 `Bundle` 资源提供给 `Server` 开发服务器供浏览器访问**。
> 
> 这样就导致了**开发者在开发阶段必须等待资源加载完成才能启动项目**，虽然**后期提出了`HMR` 模块热更新，但也仅仅面向于中小型项目会有不错的开发体验提升**；如果 `module` 模块依赖数以成千上万计时，就会造成每次启动、更新项目时都会重新打包、解析一遍而导致每次更新都会等待1-2 分钟才生效的糟糕体验，尽管可通过 `cache-loader` 进行优化，但也治标不治本。
> 
> 说白了，**Webpack 的引用解析机制导致了它无法很好的应对大型项目那庞大的依赖体系的处理；**Webpack 是继 `RollUp`、`Parcel` 之后，一个成熟的构建工具，但由于自身缺陷，所以也可能在未来被其他工具替代。
> 
> 故 Vue-CLI 也随之逐渐被放弃，而转向新生代构建工具-----`vite` 

#### webpack 为什么启动慢?

前面提到，Webpack 项目有一个弊端，当项目越大，启动时间越慢，开发体验越差。之所以会有这个弊端是因为**<u>Webpack 支持多模块化语法</u> 而导致的** ！

在使用 Webpack 进行开发时，它支持**我们同时使用 CommonJS 和 ES6 Module 语法对依赖进行导入导出管理**：

```javascript
const lodash = require('lodash')
import Vue from 'vue'
```

Webpack 会如何处理这两行代码呢？

> **Webpack 在首先将引入的依赖全部都读取一遍，将结果通过 AST 分析出来后，对每个有导入导出操作的地方全都统一转化`__webpack_require__()`  Webpack 自己的导入导出方法**。
> 
> ```javascript
> (function (modules){
>     function __webpack_require__(modulesId){
>         // ...
>     }
> 
>     return module.exports;
> })({
>     './src/index.js': (__webpack_require__) => {}
> })
> ```
> 
> 每次 `import/require()` 操作都需要进行一次这样的转化操作，从而导致了**当项目越大、依赖越多，Webpack 要读取的依赖文件就越多，要转化的模块化代码就越繁琐，从而导致启动速度就越慢**。

#### vite 对比 webpack 的侧重点

`vite` 不会将 Webpack 干翻：

- 因为 Webpack 的侧重点是**兼容性，它同时支持 Node.js 和 浏览器运行**
- vite 由于是**基于 ES6 Module** 的，所以目前仅**侧重于浏览器运行的开发体验**。

#### vite 的优势

vite 假设项目都是运行在现代浏览器中，所以它是直接使用 ES6 的 `import/export` 进行依赖管理，而不需要像 Webpack 一样额外将ES6 转义为 ES5 代码。

- vite 启动流程：

![](./media/vite启动流程.png)

> vite 是先启动本地开发服务器，在**启动过程中，会根据项目所设定的 `route` 路由进行代码模块分割；之后根据客户端发起的 HTTP 请求中，要获取的目标来查找对应要渲染的组件 `route `以及相关依赖 `module` 模块进行异步按需引入**；在这个过程中，vite 假定 `module` 模块都是 ES6 代码，不需要额外进行处理；如果遇到了 ES5 代码，则额外使用 `ESBuild （Go 语言编写的JS 语言转义器）` 工具将 ES5 代码转义为 ES6 代码，最后由原生 ESM 语法  `import/export` 统一对引用的依赖进行管理。
> 
> 总结有这几个亮点：
> 
> - 根据 `route` 路由对代码进行分割，**按需解析依赖**
> - **支持原生 ESM 模块化语法 （`import/export`）**
> 
> 当构建生产版本时，传统浏览器可以通过插件 [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) 来支持，它将自动生成传统版本的 chunk 及与其相对应 ES 语言特性方面的 polyfill。

### 搭建项目

> 注意：    Vite 需要 [Node.js](https://nodejs.org/en/) 版本 14.18+，16+

#### 下载、安装

```shell
$npm create vite@latest
```

```shell
$yarn create vite
```

> **`npm/year create` 该命令内部会先全局安装 `create-vite` 脚手架，再通过 `create-vite` 脚手架来初始化 `vite` 项目**。

#### create-vite 脚手架

**`create-vite` 是 `vite` 项目的脚手架，相当于 `vue-cli`** ，用于**默认构建 `vite` 官方提供的预设模板项目**，同时将 `vite.config.js` 配置为最佳实践。

> 在预设模板项目中，`create-vite` 会默认帮我们下载、安装好 `babel`、`postcss`、`vue` 、`vite` 等相关配置依赖，我们只需直接启动即可。

##### create-vite 与 vite 的关系

- `vite` 是一个构建工具，相当于 webpack

- `create-vite` 是一个脚手架，内置了 `vite` 及其他诸多依赖，同时添加了 `vite.config.js` 配置文件，可用于构建预设模板项目。相当于 `vue-cli`

##### 选择构建的项目

`create-vite` 支持构建除了 Vue 之外的多种框架项目，如 `React`、`Svelet`、`Lit` 等等。

![](media/vite 构建指令.png)

##### 目录结构

指令选择完毕，只是创建了对应的文件，还需要手动 `npm i` 安装依赖。

![](media/vite 目录结构.png)

> - `index.html`：渲染入口
>   - 采用 `type=module` 的形式支持 ESM 导入导出语法，引入 `main.js` 来构建项目
> - `vite.config.js`：`vite` 项目配置文件
>   - 采用 `defineConfig()` 方法构建整个项目的配置
> - `style.css`：全局样式文件

#### index.html 入口文件

从以上 vite 的项目目录结构中可以看出，`index.html` 在项目最外层而不是在 `public` 文件夹内。

原因：

- 在 SPA 模式下，**在开发期间 Vite 是一个服务器，而 `index.html` 是该 Vite 项目的入口文件。**

> vite 将 `index.html` 也视为了视图源码的一部分，当解析到 `<script type="module" src="...">` 和 `<link href="...”>`  时，`index.html` 中的 URL 路径会被自动转换，而不需要 `<%= PUBLIC %>` 占位符了。
> 
> 与静态 HTTP 服务器类似，Vite 也有 “根目录” 的概念，即服务文件的位置。源码中的绝对 URL 路径将以项目的 “根” 作为基础来解析，因此你可以像在普通的静态文件服务器上一样编写代码（并且功能更强大！）。Vite 还能够处理依赖关系，解析处于根目录外的文件位置，这使得它即使在基于 monorepo 的方案中也十分有用。

##### 指定入口文件

若不想使用 vite 默认的 `index.html` 作为项目启动的入口文件，则可以通过以下指令来更改：

```shell
$vite serve [path]

# path 是 .html 的路径
```

## 开始使用

### 从 0 开始

`vite` 是开箱即用的，不需要额外配置，所以我们可以直接 `npm init -y` 之后，直接安装 `npm install vite` 进行使用。

```html
<html lang="en">
<body>
  <script type="module">
    import _ from 'lodash'
  </script>
</body>
</html>
```

需要注意：`import _ from 'lodash'` 浏览器是不支持不包含路径的 `form` 引入的，它并不会去查找 `node_modules` 目录下的依赖库。

```javascript
{
  "name": "hello",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT",
  "scripts": {
    "dev": "vite", // 启动开发服务器，别名：`vite dev`，`vite serve`
    "build": "vite build", // 为生产环境构建产物
    "preview": "vite preview" // 本地预览生产构建产物
  }
  "dependencies": {
    "vite": "^4.3.9"
  },
  "devDependencies": {
    "lodash": "^4.17.21"
  }
}
```

直接运行 `npm run dev` 即可。

#### 浏览器为什么不支持模块化检索？

当在 `html` 中使用 `<script type="module">` 时表示开启了 `es6 module` 语法，可以在此标签内使用 `import/export` 模块化语法；**当我们 `form` 引入的依赖包不包含路径时，浏览器是不会帮我们自动去查找的，也就是原生 ES Module 语法不支持 node_modules 目录的查找**。

```vue
<script type="module">
import _ from 'lodash'  // 浏览器直接报错，不会查找

import _ from './node_modules/lodash' // 可以引入
</script>
```

原因：**因为当浏览器检测到 `form` 关键词引入依赖后，会通过网络下载该资源，如果该资源内部又引入了其他的子资源，那么浏览器也会相应的下载，直到整个依赖树都下载完成后才停止，而这种行为在客户端上是非常不可取的，这太消耗性能了**。

### 依赖预构建

在 `vite` 的 `Dev Server` 启动项目之前，它会采用一种 **依赖预构建** 的方案来解决 `vite` 本身一些不支持的行为，然后在分析模块的导入（import）时会动态地**应用编译过的依赖**。

注意：

- 默认情况下，**`vite` 只会对 `node_modules` 目录下的依赖进行预构建处理**

- **只有在项目中引入的依赖才会触发依赖预构建处理**

#### 操作方式

##### 1、依赖路径补全

当 `vite` 检测到 `form` 关键字进行导入操作时：

```javascript
import _ from 'lodash'

// 会自动补全绝对路径为：
import _ from '/nodu_modules/.vite/deps/lodash'
```

- 开发环境：**内部查找依赖并自动补全绝对路径**

- 生产环境：**`vite` 会全权交给 `rollup` 去处理打包操作**。

##### 2、依赖缓存

###### 文件系统缓存

**`vite` 会将预构建处理之后的依赖缓存到 `node_modules/.vite/deps` 目录中，之后在每次启动 DevServer 开发服务器时都会直接请求该缓存内容。**

![](media/.vite 目录.png)

**`vite` 会根据以下配置的依赖库都统一存放到 `/node_modules/.vite/deps` 目录中以便路径重写来查找抓取引用。**

- `package.json` 中 `devDependencies` 列表
- 包管理器的 lockfile，例如 `package-lock.json`, `yarn.lock`，或者 `pnpm-lock.yaml`
- 在 `vite.config.js` 中通过 ` optimizeDeps` 配置项 `include` 属性声明的依赖

###### 浏览器缓存

- `vite` 会根据请求的 HTTP 头对下载的依赖库进行强缓存到 `.vite/deps` 目录中。

##### 3、ESModule 统一模块化

当 `vite` 遇到 CommonJS/UMD 规范来进行导入导出操作的依赖包时，它**会先找到对应的包，然后调用 ESModule 库将该依赖库的代码全部转化为 ES6 Module 的 `import/export` 规范，然后再放到 `.vite/deps` 目录下**，进行统一管理。这使得 Vite 的冷启动时间比任何基于 JavaScript 的打包器都要快得多。

> ESModule：Go 语言开发的用于处理 JavaScript 语法的库。

##### 4、多依赖合并

当项目引用的依赖包中又引入了许多其他子依赖时，这时候就会存在一个比较庞大的依赖树。随之浏览器也会下载这些依赖，而导致网络资源的性能消耗过大问题。

> 例如，[`lodash-es` 有超过 600 个内置模块](https://unpkg.com/browse/lodash-es/)！当我们执行 `import { debounce } from 'lodash-es'` 时，浏览器同时发出 600 多个 HTTP 请求！尽管服务器在处理这些请求时没有问题，但大量的请求会在浏览器端造成网络拥塞，导致页面的加载速度相当慢。

**`vite` 会先读取依赖包的依赖树构建，对依赖包的代码进行重写，它会将引入的子依赖库都转化为 `function` 子函数作为一个成员，最终统一集成在一个或几个 `.js` 模块文件中**；这样浏览器只需要引入一个依赖文件即可，从而解决了网络多包传输的性能问题。

> 这也是原生 ES6 不敢支持 `node_modules` 的原因所在。

```javascript
export { a as A } from './a.js'
export { b as B } from './b.js'
export { c as C } from './c.js'
export { d as D } from './d.js'
```

会转化为：

```javascript
function a(){}
function b(){}
function c(){}
function d(){}
```

#### 重置预构建

如果想让 `vite` 重新预构建，可执行以下指令：

```shell
$vite --force
```

注意：`--force` 不会删除 `/node_modules/.vite` 目录，而是会新建一份缓存在该目录下：

![](media/vite --force 刷新依赖缓存.png)

- 或者手动删除 `node_modules/.vite` 目录。

#### 自定义预构建

##### optimizeDeps 配置

默认情况下，**`vite` 只会对 `node_modules` 目录下的依赖进行预构建处理**。若想自定义 `vite` 的预构建行为，可以通过 `vite.config.js` 的 **`optimizeDeps`** 配置项来设定。

###### entries 入口

作用：默认情况下，**`vite` 会将 `index.html` 作为入口文件，检测该文件引用的依赖包并进行预构建**。

- **可以通过 `optimizeDeps.entries` 配置来自定义依赖包入口**。

```javascript
export default defineConfig({
    optimizeDeps: {
        entries: ['src/main.js']
    }
})
```

###### include 需要

作用：**指示要强制预构建除了 `node_modules` 之外的依赖包路径。**

```javascript
export default defineConfig({
    optimizeDeps: {
        include: ['/lib/js/lodash']
    }
})
```

###### exclude 不需要

作用：**要排除预构建的依赖包**。值是一个包名，可以是一个字符串或者正则表达式

```javascript
export default defineConfig({
    optimizeDeps: {
        exclude: ['axios',/^lodash/]
    }
})
```

###### force 强制刷新

作用：**强制重置依赖预构建，会清除之前在 `/node_modues/.vite/deps` 目录中缓存、优化过的依赖**。

- **每次 `npm run dev` 启动项目时，都会强制重置预构建**。

```javascript
export default defineConfig({
    optimizeDeps: {
        exclude: ['/nodu_modules/'],
        force: true
    }
})
```

#### cacheDir 更改缓存路径

默认 `vite` 是将预构建 的依赖包缓存到 `/node_modules/.vite` 目录下，也可以通过 `cacheDir` 配置项来更改：

```javascript
export default defineConfig({
    cacheDir: '/node_modules/.vite/.Deps'
})
```

## vite.config.js

- `vite.config.js` 是 vite 项目提供的用于定制 vite 功能的配置文件，类似于 `vue.config.js`。

### 前言

#### 语法提示

当开发者使用 VSCode 进行开发时，VSCode 常常会有对应的语法提示，这是因为**它读取了代码定义的 `jsdoc` 注解从而知晓了该方法需要接收、返回什么类型的数据，从而有了语法提示功能**。

我们编写 `vite.config.js` 的时候，也可以通过 `jsdoc` 注解来实现这样的操作。

```javascript
/** @types import('vite').UserConfig */
const config = {
    //...
}

export default config
```

这样不仅能够获取到语法提示，同时也是支持 vite 正常运行的语法。

### defineConfig(option)

作用：这是 `vite.config.js` 提供的用于传入 vite 项目配置的 hook 函数。该方法通过传入对应的配置项来决定 vite 的行为。

它有 2 种写法

#### 选项式

- 通过传入一个 `options` 对象定义 vite 的配置。

```javascript
import { defineConfig } from 'vite'

export default defineConfig({
    //...
})
```

> 注：之所以 Node.js 能识别 `vite.config.js` 中的 `import/export` 语法，是因为 vite 在读取 `vite.config.js` 文件时，会先用 node 去解析文件语法，如果发现使用的是 `ESmodule` 规范，则会直接转换为 `CommonJS` 规范。
> 
> > Webpack 使用的是 `CommonJS` 规范

#### 函数式

- 可以向 `defineConfig()` 方法传入一个函数，只需 `return ` 返回对应的配置项对象即可

> 同时它接受一个形参，该形参中有如下属性，可根据业务定制需求：

```javascript
import { defineConfig } from 'vite'

export default defineConfig(params => {
  console.log(params) // { mode: 'development', command: 'serve', ssrBuild: false }
  return {
      //...
  }
})
```

##### mode 环境配置模式

作用：表示**当前项目所使用的配置环境模式**。

- **`development`：开发环境**
- **`production`：生产环境**
- **`test`：测试环境**

###### vite --mode 命令相关

`defineConfig()` 中的 `mode` 形参值是**根据 `vite --mode` 的指令来定义**的：

- **`vite` 是 `vite --mode development` 的缩写。**
  
  - **`mode` 默认值： `development`。**

- **`vite build` 是 `vite --mode production` 的缩写**
  
  - **`mode` 的值：`production`**

```shell
$vite build --mode production
$vite --mode test
$vite
```

```javascript
import { defineConfig } from 'vite'

export default defineConfig(params => {
  if (params.mode === 'production') {
    console.log('生产环境')
    return {}
  } else if (params.mode === 'development') {
    console.log('开发环境')
    return {}
  }
})
```

##### command 环境

作用：表示**当前项目所处的运行环境**。

- **`serve`：开发环境**
- **`build`：生产环境**

根据不同的 `mode` 模式采用不同的配置项：

```javascript
import { defineConfig } from 'vite'
import baseConfig from './vite.base.config.js'
import devConfig from './vite.dev.config.js'
import testConfig from './vite.test.config.js'
import prodConfig from './vite.prod.config.js'

const env = {
  serve: () => {
    return mode => {
      if (mode == 'test') {
        // 测试环境
        return { ...baseConfig, ...testConfig }
      } else {
        // 开发环境
        return { ...baseConfig, ...devConfig }
      }
    }
  },
  build: () => ({ ...baseConfig, ...prodConfig }) // 生产环境
}

export default defineConfig(({ command, mode }) => {
  return env[command]()(mode)
})
```

```javascript
/** @types import('vite').UserConfig */
const config = {
  base: ''
}

export default config
```

##### ssrBuild 是否为 SSR

作用：表示**当前项目是否是 SSR 项目**。

```javascript
import { defineConfig } from 'vite'

export default defineConfig(params => {
    console.log(params.ssrBuild) // false
})
```

## 环境变量配置

环境变量：会根据当前代码环境变化而产生不同值的变量，用于动态配置环境参数。

`vite` 将环境变量的配置分为了**客户端（浏览器）** 与 **服务端 （Node）** 两份，并以两种不同的方式进行取用。

### 为什么会有两端的环境变量？

`vite` 项目最终会运行在 node 环境下生成一个开发服务器，并由客户端浏览器去访问本地服务器的网站资源；但在源码中，**没有运行在 Node 环境下的 `.js` 文件是无法访问到 `process.env` 对象的**，所以也弄出了一份归属于浏览器环境下才能访问的环境变量对象。

- **`vite`：**
  - **浏览器端：存放在 `import.meta.env` 对象中**
  - **Node 端：存放在 `process.env` 中，但由于 `vite` 的部分行为，需通过 `loadEnv()` 来动态读取指定的配置文件并获取环境变量配置对象**
- **`webpack`：只有一份 Node 端的环境变量配置，存放在 `process.env` 中，供除了 `.html` 的全文件使用。**

### 服务端 Node

vite 内置了 `dotenv` 库，用于配置与注入环境变量。`dotenv` 规定每个项目都需要至少有一个 **`.env` 环境变量配置文件**。

#### 环境变量配置文件

##### .env 通用

作用：**一个基础共用的环境变量配置文件，无论是开发、预发布、测试、生产环境都会共用 `.env` 文件内的配置项数据。**

- 注：**`.env` 文件内的配置项一定会被读取并加载到，而其他环境的配置文件则会根据不同的环境则抉择**。

> `.env` 环境配置文件会在 `vite` 启动一开始时就加载，当有改动时会在重启服务器后生效。
> 
> > **采用 `key = value` 的形式书写**

```shell
APP_KEY = "value"   # APP_KEY
ENV = "development"  # 环境变量
```

###### .env.local 本地通用

作用：**与 `.env` 一致是基础型的环境变量配置文件，其中的配置项一定会被读取到。但 `.local` 表示为本地的，它不会被 `git` 检测并提交**。

```shell
# 本地配置文件，不会被 git 提交
APP_KEY = "value"   # APP_KEY
ENV = "development"  # 环境变量
```

##### .env.[mode] 不同环境

作用：**`[mode]`  表示为不同环境的配置文件**。

- **`production`：生产环境**
- **`development`：开发环境**
- **`test/stage`：测试环境**
- ...

也可以自定义，**只要跟`vite [build?] --mode [mode]` 指令的 `[mode]` 参数一致即可**。不同的运行环境会读取不同的配置文件：

```shell
$vite build --mode production / $vite build   # 读取 .env.production 生产环境的配置文件
$vite build --mode test                       # 读取 .env.test 测试环境的配置文件
$vite --mode development / $vite                # 读取 .env.development 开发环境的配置文件
```

```shell
.env.production
.env.development
.env.test
```

###### .env.[mode].local 本地不同环境

作用：与 `.env.[mode]` 一样是不同环境的环境变量配置文件。但 `.local` 表示为本地的，它不会被 `git` 检测并提交。

##### 加载优先级

- **`.env.[mode]` 指定模式的配置文件的加载优先级比 `.env` 基础配置文件更高**

#### 环境变量注入

**由于`vite` 担心 `vite.config.js` 中设定了 `envDir` 配置项，而容易造成配置冲突的情况，所以在 `.env` 文件加载完成后，并不会注入到 `proces.env` 的对象中**。

##### envDir 配置

> `envDir`：**指定环境变量配置文件的路径。默认 `.env` 文件。**

```javascript
import { defineConfig } from 'vite'

export default defineConfig({
    return {
        envDir: './.env.stage'
    }
})
```

##### 为什么环境变量一开始不注入到 `process.env` 对象中？

假设一个项目中根据不同环境，有多个 `.env.xxx` 配置文件：

> **`.env`  通常表示为基础通用型的环境配置文件，一定会被读取到，但一般情况下，一个项目会根据不同环境设定多套配置文件**。

```javascript
--.env.production
--.env.development
--.env.test
```

由于一个项目中可以存在多套环境变量配置文件，通常是 `.env` 和 `.env.xx` 两个组合在一起；且 `vite.config.js` 也支持多个配置组合在一起，如果此时设定了 `envDir` 选项来指定另外一个环境变量配置文件来注入，那么这里面难保会不存在冲突的配置项；所以 `vite` 并不打算一开始就将 `.env` 读取到的配置项注入到 `process.env` 对象中，而是需要我们手动通过 `loadEnv()` 方法来动态读取，并自由组合覆盖等操作。

#### 访问环境变量

`vite` 提供了 **`loadEnv()` 动态读取某个路径下的环境变量配置文件，并将其配置内容作为对象返回**。

##### loadEnv(mode,dir,name)

参数：

- **`mode`：开发环境模式，取决于 `defineConfig({ mode })` 的 `mode` 形参**
- **`dir`：要动态读取的环境变量配置文件的位置，一般为当前项目位置。可传值 `process.cwd()`**
- **`preffixName`：环境变量配置文件名前缀。**
  - **空字符串： `.env` 【默认】**
  - **它会查找以 `.env` 开头命名的文件，并读取其中的配置项**

###### 查找机制

`loadEnv(mode,dir,preffixName)` ：**由于 `preffixName` 默认值是 `.env`，所以它会先加载 `.env` 基础通用型的配置文件，然后根据 `mode` 的形参值查找当前目录下的 `.env.[mode]` 指定环境下的配置文件进行二次加载**。

> `.env`：
> 
> ```shell
> VITE_TITLE = "vite"
> ```
> 
> `.env.test`：
> 
> ```shell
> TEST_TITLE = "test"
> ```
> 
> `vite.config.js`：
> 
> ```javascript
> import { defineConfig, loadEnv } from 'vite'
> 
> export default defineConfig(params => {
>   const env = loadEnv(params.mode, process.cwd(), '')
>   console.log('env', env)
>   /*
>   {
>       ...
>       VITE_TITLE: "vite",
>       TEST_TITLE: "test"
>   }
>   */
>   return {
>       //...
>   }
> })
> ```

##### --mode & mode & .env[mode] 的关系

- **`--mode [mode]` 指令会将 [mode] 值传递给 `defineConfig()` 的 `mode` 形参，然后去查找 `.env.[mode]` 环境变量配置文件**。

如图所示：

![](media/--mode & mode & .env[mode] 的关系.png)

### 客户端（浏览器）

客户端与 Node 端使用的环境变量配置都是统一书写在 `.env`  或 `.env.[mode]` 文件中的。客户端的 `.js` 文件通过 `import.meta.env` 对象访问。

#### import.meta.env 环境变量对象

作用：**访问 `.env` 配置文件中 `VITE_` 开头的环境变量**。

> 这是为了防止意外地将一些环境变量泄漏到客户端。
> 
> > - `Node` 端：访问除了 `VITE_` 开头之外的环境变量
> > - 客户端：访问 `VITE_` 开头的环境变量

它默认会有以下几个属性值：

- **BASE_URL：应用部署的基本 URL 路径，由 `base`选项决定** 
- **DEV：是否是开发环境**
- **MODE：所处的运行环境。取决于 `--mode [mode]` 的 `[mode]` 参数**
- **PROD：是否是生产环境**
- **SSR：是否是 SSR 渲染**

```shell
VITE_TITLE = "vite"
```

```javascript
console.log(import.meta.env)
// {VITE_TITLE: 'vite', BASE_URL: '/', MODE: 'development', DEV: true, PROD: false, …}
```

#### envPrefix 更改环境变量识别前缀

默认情况下，只有以 `VITE_` 为前缀的变量才会放到 `import.meta.env` 对象中，也可以通过 `envPrefix` 配置项来**更改客户端环境变量的前缀识别**。

```javascript
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(params => {
  return {
     envPrefix: 'VUE_'
  }
})
```

> Vue-Cli 默认是以 `VUE_` 开头的。

##### 示例

```shell
VUE_APP_BASE_URL = "http://localhost:3000"
```

```javascript
console.log(import.meta.env.VUE_APP_BASE_URL) // 'http://localhost:3000'
```

### 环境区分配置

根据不同环境返回不同配置：

```javascript
import { defineConfig } from "vite";

const envResolver = {
  build: () => {
    const prodConfig = {
      ...require("./vite.base.config").default,
      ...require("./vite.prod.config").default,
    };

    console.log("生产环境配置--->", prodConfig);

    return prodConfig;
  },
  serve: () => {
    const serveConfig = {
      ...require("./vite.base.config").default,
      ...require("./vite.dev.config").default,
    };

    console.log("开发环境配置--->", serveConfig);

    return serveConfig;
  },
};

export default defineConfig(({ command }) => {
  return envResolver[command]();
});
```

## CSS 处理

`vite` 本身就内置了对 CSS 的处理流程。

### 基本处理【原理篇】

前面提到，`vite` 本身是在本地开启了一个 node 本地静态资源服务器，它会先将项目中所引入的各种资源都经过一次编译之后都放在 node 本地服务器中（`.vue` 组件、`.js`、`.css`文件都编译成浏览器能识别的 JavaScript 代码，其他资源例如图片、`svg` 文件进行一次压缩），并开放一个端口，供浏览器去访问请求；而当浏览器发起请求去获取对应的资源时，node 会通过 `fs` 模块读取指定文件，并根据文件后缀返回对应的 `HTTP` 的 `Content-Type` 头信息。浏览器则根据 node 为 HTTP 响应资源设定的 `Content-type` 头来逐个进行分析加载。说白了，浏览器与 node 服务器之间的通信都是一段段字符串的拼接而已，只是需要 `Content-Type` 头来区分怎么解析加载。

而 CSS 的加载处理也是这样的道理：

- 首先，`vite` 启动时，当读取到项目引入的 `index.css` 文件时，它会先将 `index.css` 文件编译成 JavaScript 代码，放到本地的 node 静态资源服务器
- 当浏览器去请求这个 `index.css` 文件时，node 会设定 `Content-Type: application/javascript` 让浏览器以 JavaScript 的形式去加载解析，方便后期的 HMR 热更新 以及 CSS 的模块化处理
- 在返回的 `index.css`  文件中，`vite` 会将 `index.css` 中的内容变成字符串作为一个 `__vite__css` 变量存放，并设定一个 `__vite__id` 变量作为这段 CSS 字符串代码的唯一标识，当浏览器解析 node 返回的 `index.css` 文件时，会在 `<head>` 标签中插入一个 `<style>` 标签，并标记上 `__vite__id` 以便区分，最后将 `__vite__css` 变量的内容直接复制进 `<style>` 标签里。
- 说白了，`vite` 处理 CSS 的流程就是**让浏览器将 `css` 文件作为 `javascript` 代码解析，在文件中以变量的形式将 CSS 内容存储起来，通过动态创建 `<style>` 标签的形式，将CSS内容复制进去，给 DOM 标签识别应用。**

```javascript
import './src/assets/css/index.css'
```

如图所示：

![](media/css 处理.png)

### CSS 模块化【原理篇】

前面提到，`vite` 是将 CSS 内容通过创建多个 `<style>` 标签并插入CSS字符串的形式来处理的，**当引用的不同 CSS 文件设定了若干个相同的样式类名时，就会发生样式覆盖的问题**：

> `footer.css`：
> 
> ```css
> .footer {
>   background-color: red;
> }
> ```
> 
> `footer2.css`：
> 
> ```css
> .footer {
>   background-color: gray;
> }
> ```
> 
> ![](media/CSS 样式覆盖.png)

这时候就需要采用 CSS 模块化的概念来解决。

#### 步骤

```javascript
import footerCSS from './src/assets/css/footer.module.css'
import footer2CSS from './src/assets/css/footer2.module.css'

const div = document.createElement('div')
const div2 = document.createElement('div')

document.body.appendChild(div)
document.body.appendChild(div2)

console.log(footerCSS,footer2CSS)
/*
{footer: '_footer_7pazd_1'} {footer: '_footer_1a77x_1'}
*/

div.className = footerCSS.footer
div2.className = footer2CSS.footer
```

- **`vite` 会将所有 CSS 文件都重命名为 `xxx.module.css`**
  - **`module` 是一种命名约定，表示需要对该 `css` 文件进行模块化处理**
- **接着会将 `module.css` 文件内的所有类名都进行一次替换，加上 `hash` 后缀以做区分。如 `_footer_1a77x_1`**
- **之后默认导出返回一个个类名的映射对象，原类名作为 `key`，替换后的 hash 名称作为 `value` 。如 `{ footer: "_footer_1a77x_1" }`**
- 然后重复对 CSS 内容基本处理的操作，将 CSS 内容全部转化为 JavaScript 代码脚本，给浏览器解析
- 之后将替换过后的 CSS 字符串内容创建一个 `<style>` 标签进行复制插入

最后得到一个不重复类名的多个 `<style>` 标签：

![](media/模块化处理后的 CSS 文件内容.png)

### css 选项

`vite.config.js` 的 `css` 选项主要用于**配置 `vite` 处理 CSS 文件的默认行为**。

#### modules 模块化

作用：用于**配置 `vite` 处理 CSS 模块化的默认行为**。

> 最终会交给 `postcss-modules` 库处理

##### localsConvention 模块化键名

作用：**规定模块化后产生的映射对象的 `key` 名称规范**。

当 CSS 文件中包含有 `.xx-xx` 的类名时，默认情况下，`vite` 将其类名模块化重命名之后，会将此类名原封不动的输出。如：

```css
.footer {
  background-color: red;
}

.footer-content {
  height: 100px;
}
```

```javascript
import footerCSS from './src/assets/css/footer.module.css'

console.log(footerCSS)
// {footer: '_footer_1ouw2_1', footer-content: '_footer-content_1ouw2_9'}
```

可通过 `localsConvention` 配置 `key` 键的命名方式：

取值

###### camelCase

> **驼峰式，包含破折号式**

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      modules: {
        localsConvention: 'camelCase'
      }
    }
  }
})
```

```javascript
{footer: '_footer_1ouw2_1', footerContent: '_footer-content_1ouw2_9', footer-content: '_footer-content_1ouw2_9'}
```

###### camelCaseOnly

> **仅有驼峰式**

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      modules: {
        localsConvention: 'camelCaseOnly'
      }
    }
  }
})
```

```javascript
{footer: '_footer_1ouw2_1', footerContent: '_footer-content_1ouw2_9'}
```

###### dashes

> **破折号式，包含驼峰式**

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      modules: {
        localsConvention: 'camelCaseOnly'
      }
    }
  }
})
```

```javascript
{footer: '_footer_1ouw2_1', footerContent: '_footer-content_1ouw2_9', footer-content: '_footer-content_1ouw2_9'}
```

###### dashesOnly

> **仅有破折号式**

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      modules: {
        localsConvention: 'dashesOnly'
      }
    }
  }
})
```

```javascript
{footer: '_footer_1ouw2_1', footer-content: '_footer-content_1ouw2_9'}
```

##### scopeBehaviour 是否模块化

作用：**是否开启 CSS 模块化**。

取值：

- **`local`：开启模块化【默认】**
- **`global`：关闭模块化，将 CSS 内容全部输出到全局**

> 关闭 CSS 模块化后，将不会输出 `css` 文件类名的映射对象，也不会设定 `hash` 类名。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      modules: {
        localsConvention: 'dashesOnly',
        scopeBehavior: "local"
      }
    }
  }
})
```

##### generateScopedName 类名规范

###### 字符串式

作用：**定制模块化处理后产生的类名**。默认是 `__[name]_[hash]_[code]`。如 `'_footer_1a77x_1'`

> 可以在 `postcss-module` 文档中查找相关配置项：https://www.npmjs.com/package/postcss-modules

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    css: {
      modules: {
        generateScopedName: '[name]_[local]_[hash:5]'
      }
    }
  }
})
```

可设定值：

- **`[name]`：模块化后的类名**。如 `footer2-module`
- **`[local]`：原类名**。如 `footer`
- **`[hash:5]`：限制 5 位数的 hash 值**。如  `98f5c`
- ...

最后组成：

```javascript
{footer: 'footer2-module_footer_98f5c'}
```

###### 函数式

也可以通过返回一个函数来设定。接收如下参数：

- **`name`：CSS 类名**
- **`filename`：CSS 文件的绝对路径**
- **`css`：CSS 内容**

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    css: {
      modules: {
        generateScopedName: (name, filename, css) => {
          console.log(name, filename, css)
          /*
          name: footer 
          filename: C:/Users/10461/Desktop/SkillsWork/Vue/Vue3/vite/hello/src/assets/css/footer2.module.css 
          css: .footer { background-color: gray; }
          */
          return `123123`
        },
      }
    }
  }
```

![](media/generateScopedName.png)

##### globalModulePaths 排除模块化

作用：**传入一个数组，定义不需要 CSS 模块化的 CSS 文件路径**。

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    css: {
      modules: {
        // footer.module.css 不会参与 CSS 模块化，而是原样输出到 <style> 标签中
        globalModulePaths: ['./src/assets/css/footer.module.css']
      }
    }
  }
})
```

![](media/不参与 CSS 模块化.png)

#### preprocessorOptions 预处理器

作用：`css.preprocessorOptions` 是**专门用于配置 `vite` 项目中引入的 CSS 预处理器的默认行为**。

> 当我们使用 `less/sass` 等 CSS 预处理器时，都需要安装它们的脚手架，如 `lessc/sass`，这些脚手架的命令也可以指定一些参数来完成我们想要的功能。而 `css.preprocessorOptions` 配置项的作用就是**通过给定的配置项让 `vite` 来帮助我们自动去执行这些 CSS 预处理器的命令行**。

以 **`[key]: {}` 的形式配置相关的预处理器**。**`key`是预处理器的名称**，如 `less`、`sass`、`styl`...

```javascript
export default defineConfig({
  css: {
    // 预处理器配置项
    preprocessorOptions: {
      scss: {
        // 一些配置项
      },
      less: {
        // 一些配置项
      }
    }
  }
})
```

##### less

假设项目使用的是 `less` 预处理器，实际会调用 less 的内置编译器 `lessc` 来完成功能。

- 官方文档：https://less.bootcss.com/#%E6%A6%82%E8%A7%88

`css.preprocessorOptions.less` 取决于 `lessc` 可以定义那些配置项。

###### math 自动计算

作用：**是否自动计算 `.less` 文件中的 `/*-+()` 运算符，不需要额外使用 `calc()` 函数**。

可取值：

> - **`always`：开启自动计算**
> - **`parens| strict`：关闭自动计算**

- `lessc` 命令行写法：

```shell
$lessc [-m | --math]=always [index.less]
```

- `vite` 配置项：

```javascript
export default defineConfig({
  css: {
    // 预处理器配置项
    preprocessorOptions: {
      less: {
         math: "always"
      }
    }
  }
})
```

示例：

```less
.content {
  width: (100px + 100px);
  height: 100px * 2;
  background-color: red;
}
```

输出为：

```css
.content {
    width: 200px;
    height: 200px;
    background-color: red;
}
```

###### globalVars 全局变量

通常 `.less` 文件中使用 `@name: value` 的形式来定义变量。且必须使用 `@import` 引入才可以，如果这个变量的使用非常频繁，频繁引入会让人崩溃。`less` 的`globalVars` 配置项则可以完美解决这个问题。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
      preprocessorOptions: {
        less: {
          math: 'always',
          globalVars: {
            mainColor: 'red',
            blue: '#1CC0FF'
          }
        }
      }
    }
  }
})
```

输出为：

```less
.content {
  width: (100px + 100px);
  height: 100px * 2;
  background-color: @mainColor;
  color: @blue;
}
```

```css
.content {
    width: 200px;
    height: 200px;
    background-color: red;
    color: #1CC0FF;
}
```

##### 对比 webpack

`webpack` 对 CSS 预处理器的配置都是通过 `css-loader 、style-resources-loader` 来实现的：

```javascript
module.exports = {
    css: {
        loaderOptions: {
            less: {
                javascriptEnabled: true
            }
        }
    },
    chainWebpack (config) {
        config.module
            .rule('less')
            .oneOf('vue')
            .use('style-resource-loader')
            .loader('style-resources-loader')
            .options({
                patterns: [path.resolve(__dirname, './src/assets/css/variable.less')]
            })
            .end()
    },
    pluginOptions: {
        'style-resources-loader': {
            preProcessor: 'less',
            patterns: [path.resolve(__dirname, '@/assets/css/variable.less')]
        }
    }
}
```

##### scss

假设项目使用的是 `sass` 预处理器，实际会调用 less 的内置编译器 `sass` 来完成功能。

- 官方文档：https://less.bootcss.com/#%E6%A6%82%E8%A7%88

`css.preprocessorOptions.less` 取决于 `lessc` 可以定义那些配置项。

###### additionalData 添加公共样式

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
        preprocessorOptions: {
          scss: {
            additionalData: "@import 'styles/index.scss';" // 添加公共样式
          }
        }
      }
    }
  }
})
```

#### devSourcemap 映射

> `SourceMap`：对源文件的映射关系表，可用于开发期间及时查找代码行的关联。

默认情况下，经过 `vite` 编译之后的 CSS 都是在网页端的 `<style>` 标签中，当想要查找某段 CSS 的源代码位置时，常常会定位到编译之后的 `<style>` 标签处。不便于开发期间的调试定位。

- **`css.devSourcemap: [true|false]`** 可以解决这个问题：

作用：**是否开启 `sourcemap` 功能**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    css: {
        preprocessorOptions: {
          scss: {
            additionalData: "@import 'styles/index.scss';" // 添加公共样式
          }
        },
        devSourcemap: true
      }
    }
  }
})
```

### postcss 选项

`css.postcss` 主要是用于 PostCSS 工具的使用。

#### PostCSS

PostCSS：是**一个用 JavaScript 工具和插件转换 CSS 代码的工具**。

`postcss` 是一个**类似于 `babel` 的编译工具**，它可以通过配置实现对 CSS 的代码的转化、编译等操作。

##### 与 less/sass 的对比

与 `less/sass` 等预处理器不同的是：

- `less/sass` 预处理器仅支持对 CSS 进行编译、语法优化、函数、变量等操作
- `postcss` 更像是一个**集成工具**，它可以：
  - **集成了 `postcss-preset-env`  插件，可对高版本 CSS 代码的兼容性处理，进行语法降级**
  - **集成了 `auto-prefixer` 插件，自动为 CSS 新属性自动前缀补全**
  - **集成了 `postcss-pxtorem` 插件，可对 `rem` 单位进行转化**
  - ......
  - **对 CSS 支持编译、函数、变量、语法优化等操作**

可以说，`postcss` 可以包含 `less/sass` 的功能，但 `less/sass` 无法做到 `postcss` 的庞而大。

##### 安装

```javascript
npm install postcss-cli postcss -D
```

> - `postcss-cli`：`postcss` 的脚手架工具
> - `postcss`：编译工具

##### 编译指令

```javascript
npx postcss index.less --output res.css
```

> 对 `index.css` 文件进行编译构建输出为 `res.css` 文件。

#### 配置

- `vite.config.js` 的 `css.postcss` 配置接收与 `postcss.config.js` 一致的格式。

```javascript
export default defineConfig(() => {
  return {
    css: {
      postcss: {
        map: false, // 不开启 sourcemap
        plugins: [
          autoprefixer({
            overrideBrowserslist: [
              '> 1%',
              'last 2 versions',
              'not dead',
              'IE 10',
              'Android >= 5.0',
              'iOS >= 8',
            ],
          }),
          postcssPresetEnv({
            stage: 4,
          }),
          pxtorem({
            rootValue: rootValue,
            propList: ['*'],
            minPixelValue: 2, // 最小转化单位
            // exclude: /node_modules/,
            // selectorBlackList: ['van-'],
          }),
        ],
      }
    }
  }
})
```

等价于 `postcss.config.js`：

```javascript
const autoprefixer = require('autoprefixer')
const pxtorem = require('postcss-pxtorem')

module.exports = () => {
  return {
    map: false,
    plugins: [
      autoprefixer({
        overrideBrowserslist: [
          '> 1%',
          'last 2 versions',
          'not dead',
          'IE 10',
          'Android >= 5.0',
          'iOS >= 8',
        ],
      }),
      postcssPresetEnv({
        stage: 4,
      }),
      pxtorem({
        rootValue: rootValue,
        propList: ['*'],
        minPixelValue: 2, // 最小转化单位
        // exclude: /node_modules/,
        // selectorBlackList: ['van-'],
      }),
    ],
  }
}
```

## 静态资源处理

`vite` 内置了对静态资源的默认处理。

### 静态资源解析操作

在 `vite` 中，对使用 `import` 导入/导出的静态资源提供了几种解析的方式：

#### import 不解析

如果直接通过 `import`  导入而不做任何解析操作，则是

- 开发期间：**基于项目根路径 `src` 直接将静态资源的绝对路径输出**
- 生产环境：**输出打包后的静态资源路径**

##### 图像资源

```javascript
import bannerImg from './src/assets/images/banner.png'
import bannerSvg from './src/assets/images/banner.svg'

console.log(bannerImg)
// /src/assets/images/banner.png
// /assets/img.2d8efhg.png

console.log(bannerSvg)
// /src/assets/images/banner.svg
```

跟 `require()` 的行为一样：

> `require()` 仅解析出打包后的静态资源路径：
> 
> ```javascript
> const img = require('../src/assets/images/home/banner.png')
> console.log(img)
> // static/img/banner.6dadbb8e.png
> ```

##### CSS 资源

- 不加 `.moduel` 的非模块化 CSS 文件：**直接输入 CSS 内容**。

```java
import noModuleCSS from './src/assets/css/index.css'
console.log(noModuleCSS)

/*
.content {
  width: 200px;
  height: 200px;
  background-color: red;
  color: #1CC0FF;
  -webkit-user-select: none;
     -moz-user-select: none;
          user-select: none;
}
*/
```

- 加了 `.module` 的模块化 CSS 文件：**输出模块化对象，包含了源类名及模块化构建后的类名**

```javascript
import moduleFooterCSS from './src/assets/css/footer.module.css'
console.log(moduleFooterCSS)

/*
    {footer: 'footer2-module_footer_d5943'}
*/
```

##### JSON 资源

- **直接以 `JSON.parse()` 的形式输出 JSON 对象**：

```javascript
import json from './src/assets/js/index.json'
console.log(json)

// { name: "JSON" }
```

- 也支持**按需加载**：

```javascript
import { version } from "../package.json";
console.log(name); // JSON
```

#### new URL 解析

通过 `import.meta.url`  与 `new URL()` 结合，在一个 JavaScript 模块中，**通过相对路径我们就能得到一个被完整解析的静态资源 URL**：

- **`import.meta.url`：会暴露当前模块的 URL，输出当前引入的文件绝对路径，包括线上的协议、域名、端口组成。**

>  `{url: 'http://localhost:5173/main.js', resolve: ƒ}`

```javascript
const imgUrl = new URL('./img.png', import.meta.url).href

// {origin: 'http://localhost:5173', protocol: 'http:', username: '', password: '', host: 'localhost:5173', …}
```

### 解析操作符

`vite` 提供了几种用于 `import` 导入的静态资源时使用的解析操作符，可根据解析操作符来输出不同的 `export` 导出内容。

#### ?url 静态路径字符串

作用：将 `import ` 导入的资源**解析成字符串的静态路径导出**。

> 注： **`from './x.png'`  和 `from './x.png?url'` 作用是一样的**。

```javascript
import imgURL from './src/assets/images/banner.png?url'
console.log('img:', imgURL)
// img: /src/assets/images/banner.png

import css from './src/assets/css/index.css?url'
console.log('css', css)
// css /src/assets/css/index.css

import json from './src/assets/js/index.json?url'
console.log('json', json)

// /src/assets/js/index.json
```

#### ?raw 源数据

作用：将 `import ` 导入的资源**解析成源数据导出**。

- **图片：buffer 二进制**
- **JSON：JSON 字符串**
- **CSS：CSS 内容**
- **SVG：SVG 标签内容**

```javascript
import imgRaw from './src/assets/images/banner.png?raw'
console.log('imgRaw', imgRaw)
/*
imgRaw �PNG����������...
*/

import cssRaw from './src/assets/css/index.css?raw'
console.log('cssRaw', cssRaw)

/*
cssRaw .content {
  width: 200px;
  height: 200px;
  background-color: red;
  color: #1CC0FF;
  user-select: none;
}
*/

import jsonRaw from './src/assets/js/index.json?raw'
console.log('jsonRaw', jsonRaw)

/*
jsonRaw {
  "name": "JSON"
}
*/
```

#### ?worker 执行函数

作用：将 `import` 导入资源的行为**封装成一个 Worker 线程函数导出**，可动态执行该线程对象来获取资源。

```javascript
import imgWorker from './src/assets/images/banner.png?worker'
console.log('imgWorker', imgWorker)
/**
jsonWorker ƒ WorkerWrapper() {
          return new Worker("/src/assets/images/banner.png?type=module&worker_file",{type: "module"})
        }
*/

import cssWorker from './src/assets/css/index.css?worker'
console.log('cssWorker', cssWorker)
/**
jsonWorker cssWorker ƒ WorkerWrapper() {
          return new Worker("/src/assets/css/index.css?type=module&worker_file",{type: "module"})
        }
*/

import jsonWorker from './src/assets/js/index.json?worker'
console.log('jsonWorker', jsonWorker)

/**
jsonWorker ƒ WorkerWrapper() {
          return new Worker("/src/assets/js/index.json?type=module&worker_file",{type: "module"})
        }
*/
```

### resolve.alias 路径别名

作用：**定义一段路径别名**。

有 2 种写法：

> 1、**通过使用 `path.resolve(__dirname,'')`  为 `vite` 项目配置一段路径的别名，在其他文件中，使用该别名就等价于访问该路径。**
> 
> 2、**通过`new URL()` 对象与 `import.meta.url` 引用的资源路径进行组合找到绝对路径，最后使用 `node的 url库 `供的 `fileURLToPath()`方法导出为资源路径。**  

```javascript
import { defineConfig } from 'vite'
const path = require('path')
const { fileURLToPath } = require('url')

export default defineConfig(({ command, mode }) => {
  return {
    resolve: {
      alias: {
        '@': path.resolve(__dirname, './src'),
        'imgs': fileURLToPath(new URL('./src/assets/images', import.meta.url))
      }
    }
  }
})
```

> `resolve.alias` 的配置最终是交由 `@rollup/plugin-alias` 插件来控制的。

#### 原理

前面提到，`vite` 启动后会在本地开启一个 node 本地服务器，让浏览器去访问静态资源，而这个过程中一切通信都是字符串，当 node 读取到 `.js` 文件时，**首先会读取 `vite.config.js` 配置文件中 和 要请求的 `.js` 文件的内容，然后通过一个 `aliasResolve()` 根据传入的 `vite.config.js` 的 `resolve.alias` 配置项去遍历检测 `.js` 文件中的内容是否包含有 `resolve.alias` 配置的替换字符，例如 `'@'`，如果有 `'@'`，则将其替换为 `/src` 或其他路径，然后再返回给浏览器**。

##### 本地服务器代码

`vite.config.js`：

> 这是 `vite` 启动后，**`vite.config.js` 文件的样子，会将全部 ES Module 都转换为 Node.js 认识的 CommonJS 规范**。

```javascript
const path = require('path')

module.exports = {
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src')
    }
  }
}
```

`app.js`：

```javascript
const koa = require('koa')
const app = new koa()
const fs = require('fs')
const path = require('path')

const viteConfig = require('./vite.config') // vite.config.js 配置导入
const aliasResolve = require('./aliasResolve') // alias 路径别名替换函数

app.use(async ctx => {
  if (ctx.request) {
    // 请求 html 网页
    if (ctx.request.url === '/') {
      const indexHTMLContent = await fs.promises.readFile(
        path.resolve(__dirname, './index.html')
      )
      ctx.response.body = indexHTMLContent
      ctx.response.set('Content-Type', 'text/html')
    }

    // 请求 js 资源
    if (ctx.request.url.endsWith('.js')) {
      console.log('ctx.request.url', ctx.request.url) // /main.js
      // 读取本地 .js 静态资源文件
      const mainContent = await fs.promises.readFile(
        path.resolve(__dirname, '.' + ctx.request.url),
        'utf-8'
      )

      // 检测 .js 文件中包含 @ 路径别名并进行替换操作
      const lastResult = aliasResolve(viteConfig.resolve.alias, mainContent)
      ctx.response.body = lastResult
      ctx.response.set('Content-Type', 'text/javascript')
    }
  }
})

app.listen(5173, () => {
  console.log(`Server is listening on 5173`)
})
```

##### @ 字符替换代码

> 说白了，`resolve.alias` 的实现原理就是**通过字符串替换，将 `'@'`  替换为指定的路径，再返回内容**。

```javascript
/**
 *
 * @param {@} aliasConf vite.config.js 的 resolve.alias 配置项
 * @param {*} JSContent JS 文件内容
 * @returns 将 @ 字符替换为 /src 之后的 JS 内容
 */

module.exports = function (aliasConf, JSContent) {
  const entries = Object.entries(aliasConf) // 读取 vite.config.js 中的 resolve.alias 配置项，并转化为数组遍历用作比对替换
  /*
  [
    '@',
    'C:\\Users\\10461\\Desktop\\SkillsWork\\Vue\\Vue3\\vite\\hello2\\src'
  ]
  */
  let lastContent = JSContent
  entries.forEach(entry => {
    const [alias, path] = entry // @ C:\Users\10461\Desktop\SkillsWork\Vue\Vue3\vite\hello2\src
    const srcIndex = path.replace(/\\/g, '/').indexOf('/src') // 检索出 /src 字符的位置
    const realPath = path.slice(srcIndex, path.length) // \src ：将 /src 字符串裁剪下来
    lastContent = JSContent.replace(alias, realPath).replace(/\\/, '/') // 将 JS 文件内容中的 @  替换为 /src 字符串
  })
  return lastContent
}
```

### public 目录

> 在 Webpack 项目中，**`public` 目录通常用于存放 `index.html` 入口文件以及其他不想通过打包处理的文件引入**。

作用：**在 `vite` 项目中，`public` 目录用于存放一些不会被源码引用、不会经过预构建 hash 重命名的静态资源**。

> **它应位于你的项目根目录**。该目录中的资源在开发时**能直接通过 `/` 根路径访问到，并且打包时会被完整复制到目标目录的根目录下**。

#### publicDir 存放路径

目录默认是 `<root>/public`，可通过 `publicDir` 选项来配置：

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    publicDir: '/'
  }
})
```

注意：

- **引入 `public` 中的资源永远应该使用根绝对路径**
- **`public` 中的资源不应该被 JavaScript 文件引用**

## 生产构建

`vite`  项目通过 `vite build` 来构建一个静态资源的目录，用于服务器部署上去。

### vite build 构建指令

```shell
$vite build
```

- 相当于 **`vite --mode production`**

执行这条命令之后，**`vite`会交给 `rollup` 工具去进行打包构建，最终生成一个 `dist` 目录**。

#### build.outDir 打包目录名称

`dist` 目录可以根据 **`build.outDir` 配置项更改打包的目录名称**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    outDir: 'dist_test'
  }
})
```

> 当运行 `vite build` 时，最终会生成一个 `dist_test` 目录

#### dist 目录

`dist` 目录其中**包含了 `index.html`、`assets` 静态资源目录及其他放置在 `public` 目录下的资源**。

- **`vite` 默认情况下只生成一个 `.css` 和 `.js` 文件，可通过 `rollup` 的构建规则来指定分包策略，将引用的资源分为多个用于按需加载。**

而生成的 `.css`、`.js` 文件都会带有 `xx.[hash].js` 这样的名称。

![](media/dist 目录.png)

> `vite` 规定：
> 
> - **若不想被预构建，CDN 加速，只想本地引入的资源可放置在 `public` 目录中，且会根据放置的路径解构一并放置在 `dist` 目录下**。
> - **对项目中引入的  `assets/` 目录下的 `css`、`js` 等资源会根据内容对文件名称进行 `hash` 算法重命名**。

##### 为什么文件带有 hash 名称？

原因：

​    **浏览器有一种择优缓存策略：第一次请求静态资源时会缓存到本地，如果下一次请求时发现静态资源的名称与已缓存的名称相同则会优先取用缓存的静态资源，反之若名称不同，则将取用新文件，并将新文件替换缓存到本地。**

​    **而 `hash` 算法会根据文件内容生成不同唯一的 `id`，当文件内容改变时也会对应生成不同的 `id`，以此来保证浏览器每次请求的都是最新的文件**。

###### build.assetsDir 静态资源目录名称

默认情况下，**`vite` 会将引用的静态资源打包后都组合到 `dist/assets` 目录下，若不想使用 `assets` 目录名称，可通过 `build.assetsDir` 配置项来设定**：

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    build: {
        assetsDir: 'static'
    }
  }
})
```

> 最后生成的是 `dist/static` 目录。

#### build.minify 是否压缩代码

作用：默认情况下，**`rollup` 会将构建后的代码进行一次压缩处理，可通过 `build.minify` 配置项修改**。

取值：

- **`true` -- 压缩代码【默认】**
- **`false` -- 不压缩代码**

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
      minify: false, // 不压缩代码
    },
  }
})
```

#### build.emptyOutDir 清除 dist 目录

默认情况下，**`vite` 在每次运行 `build` 命令打包时，会先删除原有的 `dist` 目录再新建一个**。

> 取值：`true/false`。默认：`true`。

**当设置为 `false` 时，`dist` 目录不会被清除，而是每次 `build` 打包后将生成的新文件与旧文件一并放置在 `dist` 目录内**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
        emptyOutDir: false
    }
  }
})
```

### base 基路径

- 在 **`index.html` 文件中默认都是以 `/` 绝对路径来引入静态资源，若想改变静态资源文件引入的基路径，可通过 `base` 配置项来实现**。

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    base: '/mpass-ui'
  }
})
```

假设静态资源都是存放在 `/mpass-ui` 目录下

### rollupOptions 构建配置

作用：用于打包时规定 `rollup` 工具的构建配置。

#### output 输出配置

作用：**配置 `rollup` 工具打包时的文件输出配置**。

##### assetFileName 静态资源文件名

作用：**通过 `rollup` 工具提供的占位符，来配置打包后静态资源文件在 `dist/` 目录下的存放路径和名称**。

取值：

- **`[ext]`：文件后缀名**
- **`[hash]`：根据文件名称与文件内容进行组合计算得到的唯一标识 `hash` 名称**
- **`[name]`：静态资源文件名**

默认情况下的组合是：**`[name].[hash].[ext]`**。

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    build: {
      rollupOptions: {
          output: {
              assetFileNames: '[hash].[name].[extname]', // 默认，存放在 `assets` 目录下
              assetFileNames: '[ext]/[hash].[name].[extname]', // 存放在 `js` || `css` 目录下
          }
      }
    }
  }
})
```

> 最后输出的文件名是：`index-476b04f8.js`

### 打包资源限制

#### build.assetsInlineLimit base64 转换大小限制

作用：**规定当引入的资源小于默认的 `4KB` 时则将其转换为内联的 `base64` 编码，而无需发起 http 请求**。

> 注意：如果你指定了 **`build.lib`**，那么 **`build.assetsInlineLimit` 将被忽略，无论文件大小，资源都会被内联为 `base64`** 。

取值：限制大小 `kb` 。

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    build: {
      assetsInlineLimit: 1024
    }
  }
})
```

注：**当小于 `4KB` 的图像资源被编译成 `base64` 字符串后会编译到 `index.html` 中**。

#### build.chunkSizeWarningLimit chunk 大小限制

注意：**当编译后的 `chunk` 文件打包超过 `500KB` 时会发出警告**。

作用：**配置编译的 `chunk` 文件大小限制**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
      chunkSizeWarningLimit: 600
    }
  }
})
```

### vite preview 打包预览

`vite` 提供了  **`vite preview` 指令用于在 `build` 构建打包命令之后，连带着开启一个本地 Node 服务器运行打包生成好的 `dist` 目录，用于预览打包之后的结果**。

> 描述：`vite dev` 本地开发阶段与服务器上的运行效果不一定能百分百一样，但可以通过 `vite preview` 先预览一下打包之后的结果；如果 `vite preview` 的预览效果与 `vite dev` 的效果一致，那么极大可能在服务器上也是一样的效果。

作用：**是为了 `dist` 目录在部署之前先预览一下效果，查看是否与开发阶段的预期结果完全一致**。

```shell
$vite preview
```

> 注：**`vite preview` 在执行之前必须先使用 `vite build` 打包好 `dist` 目录。**

## 插件

### 定义

插件相当于是一种中间件，可以在不同生命周期阶段引入来扩充工具的功能，以达到不同的目的。

- **`vite` 提供了若干的插件，以在不同生命周期阶段去调用不同的插件来实现不同的功能。**

> 例如 Webpack 有 `clean-webpack-plugin`、`html-webpack-plugin`...

- `vite` 插件集：https://github.com/vitejs/awesome-vite#plugins

#### plugins 选项

`vite` 使用 **`plugins` 配置项来集成插件**，每个在 `vite.config.js` 中引入的插件都需放置在 `plugins` 配置项数组中。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
      plugins: []
    }
  }
})
```

### 插件 API

`vite`  开放了插件 API，可以提供给广大开发者自由开发在 `vite` 中使用的插件。

插件的 API 就是各种符合 `vite` 生命周期的钩子函数以及配置，通过在这些钩子函数中编写阶段性代码以达到插件的目的， `vite` 会读取 `vite.config.js` 中按照 `plugins` 数组排序读取插件的配置，并与 `vite.config.js` 的配置合并到一起，最终实现不同的功能。

例如：**通过给插件提供的 `vite` 独有钩子函数 `config()` 可以实现插件中配置覆盖 `vite.config.js` 配置项的目的**。

#### 生命周期钩子

##### config(config,env) vite 配置钩子

作用：**返回 `vite.config.js` 的部分配置项用以覆盖**。

> 过程：**当 Node 编译 `vite.config.js` 配置文件时会把其中 `defineConfig(options)` 的`options`形参与已声明的配置项传入给插件的 `config()` 生命周期钩子，在此钩子中进行处理之后返回给 Node，Node 会把 `vite.config.js` 的配置对象和 `plugins` 中插件返回的配置项合并，最终插件返回的配置项会覆盖 `vite.config.js`的配置项** 。

参数：

- **`config`：传入 `vite.config.js` 中已声明的所有配置项**
- **`env`：传入 `vite.config.js` 中 `difineConfig(options)`  的 `options` 参数。**
  - **包含：`{ mode,command,ssrBuild }`**

```javascript
module.exports = () => {
    return {
        name: 'my-plugin', // 插件的名称
        config(config,env) { // vite 配置钩子函数
            return {

            }
        }
    }
}
```

> 一般情况下，**`vite` 要求插件需返回一个函数，为的是插件的扩展性，返回一个函数，函数中返回配置，这样可在函数中自由组合外部传入的配置参数及插件默认配置项**。

##### transformIndexHtml(html,ctx) 渲染 index.html  钩子

作用：**用于动态渲染 `vite` 项目的 `index.html` 入口模板文件**。

> 该钩子函数可以让我们自定义渲染 `index.html` 的内容。
> 
> 需**设定 `enforce: 'pre'`** 表示为 **在 `vite` 执行内置插件之前执行**，若**不设置 `enforce` 配置，则会被 `vite` 的其他内置插件抢先渲染 `index.html` 从而导致错误**。

参数：

- **`html`：`index.html` 的文本内容**
- **`ctx`：当前请求的执行期上下文对象**

```javascript
module.exports = options => {
  return {
    transformIndexHtml: {
      enforce: 'pre', // 提前执行
      transform: (html, ctx) => {
        return html
      }
    }
  }
}
```

##### configureServer(server) 服务端中间件处理

前面提到，`vite` 项目最终是运行在本地 Node 服务端的，**对开发者来说是不可见的**，而如果想要**为 Node 服务端的运行流程增加一些自定义的处理**，可通过 `vite` 插件API 提供的 `configureServer()` 钩子函数来实现。

参数：

- **`server`：服务端对象**
  - **`server.config`： `vite.config.js` 配置对象**
  - **`server.httpServer`：Node 的 http 服务对象**
  - **`server.middlewares`：Node 的中间件对象**

###### server.middlewares.use() 中间件

- 通过 **`server.middlewares.use()` 可为 Node 服务端增加一个中间件流程**。相当于**为 Node 添加了一个 `app.use()` 处理**。

语法：**与 Node.js 的 `app.use()` 用法一致，接收 `req、res、next()`  3 个参数**。

```javascript
module.exports = () => {
  return {
    configureServer(server) {
        server.middlewares.use((req,res,next) => {
            // req: 请求对象
            // res: 响应对象
            // next(): 放行函数，若下一步没有 `server.middlewares.use`，则会直接将响应返回给浏览器。
            next() // 放行
        })
    }
  }
}
```

#### 插件执行顺序

默认情况下，`vite` 生命周期的执行顺序是：

1、初始化 `vite`

2、调用有 `enforce` 配置的其他插件

3、执行 `vite` 内置核心插件

4、调用无 `enforce` 配置的其他插件

5、调用构建插件

6、调用配置了 `enforce: 'post'` 配置的其他插件

7、调用其他构建插件配置 ( minify、manifest、reporting )

`enforce` 配置项可以决定插件的执行顺序。它有以下值：

##### enforce 执行顺序配置项

- **`pre`：初始化 `vite` 之后便执行插件**
- **`post`：初步构建 `vite`  之后再执行插件**

`enforce` 配置项可书写在插件 API 的任何生命周期钩子函数中：

```javascript
module.exports = options => {
  return {
    transformIndexHtml: {
      enforce: 'pre', // 提前执行
      transform: (html, ctx) => {
        return html
      }
    }
  }
}
```

### vite-aliases 自动路径别名

作用： **自动检测当前项目中包括 `/src` 目录在内的所有文件夹，自动生成对应的路径别名**。

> **作用等价于 `resolve.alias`**，区别是 `vite-aliases` 插件是自动生成，而 `resolve.alias` 是我们手动编辑。
> 
> 这意味着我们不需要手动编写 `resolve.alias` 配置了

流程：

> 假设 `vite` 项目的目录是：
> 
> ```
> src
>   assets
>   components
>   style
>   ...
> ```
> 
> 则 `vite-alias` 会自动帮我们生成如下配置：
> 
> ```javascript
> '@': '/src'
> '@assets': '/src/assets'
> '@components': '/src/components'
> '@style': '/src/styles'
> ...
> ```

#### 安装、下载

```shell
npm install vite-aliases -D
```

#### 配置

默认情况下，**`vite-aliases` 插件生成的路径别名以 `'@[path]'` 字符开头**。

```javascript
import { ViteAliases } from 'vite-aliases'

export default defineConfig(({ command, mode }) => {
  return {
    plugins: [ViteAliases()]
  }
})
```

注意：**导出的名称必须是 `ViteAliases`！**

> 若出现报错：Failed to resolve entry for package "vite-aliases". The package may have incorrect main/module/exports specified in its package.json: No known conditions for "." specifier in "vite-aliases" package [plugin externalize-deps]。`请将 vite-aliases 降级至 0.9.2 版本。`

#### 手写 `vite-aliases` 插件

`vite-aliases` 插件的作用本质上是帮助我们省略了 `vite.config.js` 中 `resolve.alias` 的配置编写，这表明了 **`vite-aliases` 插件是利用了插件 API 中的 `config` 生命周期钩子，让 `vite-aliases` 插件来处理并覆盖 `resolve.alias` 的配置项**。

##### 原理

**遍历当前项目中 `/src` 目录下的所有文件夹，并通过 Node 的 `fs` 和 `path` 模块找到该文件夹的绝对路径，最终生成一个 `resolve.alias` 的配置对象返回给外部，由 Node 来组合 `vite.config.js`中的配置** ：

```javascript
{
    '@': '/**/**/src',
    '@components': '/**/**/src/components',
    ...
}
```

##### 实现代码

```javascript
const fs = require('fs')
const path = require('path')

// 遍历 src 目录下的所有文件夹
function getTotalSrcDir (prefixName = '') {
  // 获取 /src 目录下所有文件与文件夹: [ 'assets', 'styles',... ]
  const dirs = fs.readdirSync(path.resolve(__dirname, '../src'))

  const alias = {}
  // 遍历得到的目录数组，为目录设置别名以绝对路径，最后将配置对象返回
  dirs.forEach(dirName => {
    // 路径别名 key
    const key = `${prefixName}${dirName}` // @assets
    // 绝对路径
    const absPath = path.resolve(__dirname, `../src/${dirName}`) // C:\Users\10461\Desktop\SkillsWork\Vue\Vue3\vite\hello\src\styles
    alias[key] = absPath
  })

  return alias
}

/**
 * @description
 *   该函数会遍历当前项目所在位置的 /src 目录内所有文件夹，并通过 fs 和 path 模块输出文件夹所在的绝对路径并配置好默认以 '@' 开头的路径别名，最后生成一个 resolve.alias 配置项返回给外部与 vite.config.js 的配置项合并。
 * @param { keyName } 别名前缀，默认 '@'
 * @returns { aliasesParamsObj } alias 项目目录别名配置对象
 */
module.exports = ({ keyName = '@' } = {}) => {
  return {
    name: 'my-vite-aliases',
    config (config, env) {
      const alias = getTotalSrcDir(keyName)
      /**
       * alias :
        {
          '@assets': 'C:\\Users\\10461\\Desktop\\SkillsWork\\Vue\\Vue3\\vite\\hello\\src\\assets',
          '@styles': 'C:\\Users\\10461\\Desktop\\SkillsWork\\Vue\\Vue3\\vite\\hello\\src\\styles'
        }
       */
      return {
        resolve: {
          alias
        }
      }
    }
  }
}
```

```javascript
import myViteAliases from './plugins/my-vite-aliases.js'

export default defineConfig(({ command, mode }) => {
  return {
    plugins: [myViteAliases()]
  }
})
```

### vite-plugin-html 模板配置

作用：**自定义 `vite` 项目中的 `index.html` 入口模板文件的相关配置**。

官网文档：https://github.com/vbenjs/vite-plugin-html

#### 安装、下载

```shell
$npm install vite-plugin-html -D
```

#### 语法

```javascript
import { createHtmlPlugin } from 'vite-plugin-html'

export default defineConfig({
  plugins: [
    createHtmlPlugin({
      entry: './main.js', // js 入口文件
      template: './index.html', // vite 项目的 index.html 入口模板文件位置
      // 向 index.html 模板文件注入 data 数据 和 tag HTML标签
      inject: {
        // 注入数据变量，使用 EJS 模板进行输出
        data: {
          title: '首页',
        },
        // 向 `index.html` 注入 HTML 标签
        tags: [
          {
            injectTo: 'body',
            /*
            injectTo 取值：
                body: 注入到 <body> 标签内
                body-prepend: 注入到 <body> 标签前面
                head: 注入到 <head> 标签内
                head-prepend: 注入到 <head> 标签前面
            */
            tag: 'div', // 标签名称
            attrs: { id: 'app' }, // 标签属性
          },
        ],
      },
    }),
  ],
})
```

注意：**导出的名称必须是 `createHtmlPlugin`！**

`index.html`：

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%- title %></title>
</head>
<body>
    <!-- tags 数组输出以下标签 -->
    <div id="app">

    </div>
</body>
</html>
```

> 为什么要使用 EJS 模板语法输出？
> 
> ​    **因为 EJS 模板语法通常是服务端用于输出的模板引擎，而 `vite` 项目最终是运行在 node 端的，所以需使用 EJS 模板引擎语法**。

> Webpack 提供了 `<%= webpackConfig.name %>` 和 `<%= BASE_URL %>` 变量来控制 `index.html` 页面的变量输出。

#### 手写 vite-plugin-html 插件

##### 原理

- **在 `vite` 插件API 提供的 `transformIndexHtml()` 生命周期钩子函数中，使用传入的数据配置项对 `index.html`文件内的 EJS 模板变量进行数据值替换**。

##### 实现代码

```javascript
module.exports = options => {
  return {
    transformIndexHtml: {
      enforce: 'pre',
      transform: (html, ctx) => {
        return html.replace(/<%- title %>/g, options.inject.data.title)
      }
    }
  }
}
```

### vite-plugin-mock 模拟数据

作用：**此插件会拦截项目中发起 `http` 请求并由项目中 `mock` 目录下的对应的Mock配置文件来返回响应体，以此来帮助我们在开发阶段使用 `mock` 完成本地接口测试**。

#### 安装、下载

```shell
$npm install -D vite-plugin-mock mockjs
```

注：**此插件需安装强依赖 `mockjs`**。

#### 语法

导出的 `viteMockServe()` 接收以下 2 个参数：

- **`mockPath`：指定`mock` 目录的名称**
- **`localEnabled`：是否在开发环境下运行**

> 注意：**`vite-plugin-mock` 插件只会在开发环境下运行。**

注意：**`mock` 目录必须位于 `vite` 项目根目录。**

```javascript
import { viteMockServe } from 'vite-plugin-mock'

export default defineConfig(({ command, mode }) => {
  return {
    plugins: [
      viteMockServe()
    ]
  }
})
```

注意：**导出的名称必须是 `viteMockServe()` ！**

`/mock/index.js`：

```javascript
import MockJs from 'mockjs'

const userList = MockJs.mock({
  'data|100': [
    {
      'id|+1': 1,
      name: '@cname',
      'age|1': ['男', '女'],
      createTime: '@datetime'
    }
  ]
})

module.exports = [
  {
    methods: 'post',
    url: '/api/users',
    response: ({ body }) => {
      // body: 请求体
      return {
        code: '200',
        message: '请求成功',
        data: userList
      }
    }
  }
]
```

#### 手写 vite-plugin-mock 插件

##### 原理

- **拦截浏览器向本地 Node 服务器发起的 `http` 请求，之后读取项目根目录中的 `mock` 文件夹中的所有 `js` 文件，并将 Mock 模拟构建之后的数据作为响应体返回给浏览器**。

##### 实现代码

可通过 `vite` 插件 API 提供的 `configureServer()` 钩子函数来实现拦截本地 `http` 请求的功能：

```javascript
const fs = require('fs')
const path = require('path')

module.exports = () => {
  return {
    configureServer: server => {
      /*
       获取当前项目根目录的 mock 目录，读取 mock 目录下的所有 js 文件，并将 js 文件中 mock 构建的模拟数据通过 res.end() 作为响应体返回给浏览器
      */

      // 检测当前项目的 mock 文件夹是否存在且为目录
      const mockDir = fs.statSync(path.resolve(process.cwd(), `mock`))
      const isDirectory = mockDir.isDirectory()
      // mock 目录下每个 js 文件构建后的 mock 数据，将其存为一个数组，用以比对 req.url 请求的接口，并将对应的 mockTotalApiList 模拟数据返回
      const mockTotalApiList = []
      if (isDirectory) {
        // 如果是目录，则遍历 mock 目录下的所有 js 文件
        const files = fs.readdirSync(path.resolve(process.cwd(), `mock`))
        files.forEach(name => {
          const isFile = !fs
            .statSync(path.resolve(process.cwd(), `mock/${name}`))
            .isDirectory()
          if (isFile) {
            // 返回 mock 文件构建的api 列表
            const mockApis = require(path.resolve(
              process.cwd(),
              `mock/${name}`
            ))
            // 将每个 js 文件的 mock Api 列表汇总到 mockTotalApiList 数组中
            mockTotalApiList.push(...mockApis)
          }
        })
      }

      // 为本地 Node 服务端添加一个中间件功能
      server.middlewares.use((req, res, next) => {
        // 判断浏览器发起的请求 api 接口是否存在于 mockTotalApiList 列表中，如果有则代表可以进行模拟 api 接口测试，反之 api 接口不存在
        const hasMatchApi = mockTotalApiList.find(
          mockApi => mockApi.url === req.url
        )

        if (hasMatchApi) {
          // 接口存在，将请求参数传入给 mock api 并返回 response 响应体结果
          const mockData = hasMatchApi.response(req)
          res.setHeader('Content-Type', 'application/json')
          res.end(JSON.stringify(mockData))
        } else {
          // 如果接口不存在则直接放行
          next()
        }
      })
    }
  }
}
```

## 跨域配置

### 概念

跨域指的是**在不同源地址上的两个网站互相进行网络交互【AJax操作】，而此Ajax请求被称为跨域请求**。

- 所谓**同源**指的是如果两个页面之间的**协议，域名，端口**都相同，则两个页面视为同源，否则，视为不同源。

例如：

> http://Ensemble.des.ad:8080/doc/index.html 和https://Ensemble.des.ad:8020/doc/index.html
> 
> 以上两个网站之间的关系为： 协议不同，域名相同，端口不同。视为不同源。
> 
> 其中
> 
> - http/https 为双方网站遵循的网络传输协议
> - Ensemble.des.ad  为两个网站在网络服务端上对应的域名
> - 8080 : 为两个网站所提供的外部访问端口
> - 其后为页面的具体位置

而在浏览器安全机制中，出于对每个网站页面的资源保护，制定出了**同源策略【SOP】**。

同源策略指的是**当两个页面之间的协议，域名，端口其中之一某个部分不同源时，则默认不允许两者之间进行Ajax请求操作，目的是为了保护被请求一方的网址的资源不被侵犯，只有当协议，域名，端口都相同时才能进行Ajax请求**。

实现原理：

​    **浏览器不会拦截请求，因为不确定对方服务器是否允许跨域，它只能做的就是拦截服务器返回的响应体，看响应头中是否有允许跨域的标记；若不允许，则浏览器则直接报错 CORS Error 错误，若允许则会将响应体传输给网页程序**。

### 跨域资源共享(CORS)

> 全称为 `Cross  Origin  Resource Share` 【CORS】

由于 `XMLHTTPRequest`针对于Ajax请求操作不能进行跨域操作的限制，让编写跨域请求的操作过程变得繁琐复杂，在后来，出现了**CORS【跨域资源共享】**的概念。

此概念允许不同源之间的两个网站进行Ajax请求操作，只需要让服务端设置一个响应头，因为**浏览器就是通过拦截响应体数据才导致不同源之间的网站不能进行Ajax请求操作**，而自**CORS**概念出现之后，针对此进行了优化操作，新增了 **`Access-Control-Allow-Origin：*`**  这个响应头属性，此头属性代表的是**是否允许该Ajax请求进行跨域请求，后面的 * 代表的是要被跨域访问的资源，可以自定义指定被跨域访问的资源地址，但一般为  * 代表全部**。

而由此，**客户端代码照常编写，不需要进行JSONP的方式来完成跨域请求，只需要服务端在响应头加入此属性即可**。

语法：

```http
Access-Control-Allow-Origin：*  
允许所有源进行跨域请求
```

`*` ： 表示所有域名。可指定个别具体域名，来过滤某些域名，避免成为 JSONP。

代码示例：

> 前端
> 
> ```javascript
> $.get("http://localhost:8080/Ensemble.des.WebApplication/JSONP_demo",function (rws){
>         console.log(rws)
> })
> ```
> 
> 后端
> 
> ```java
> response.setHeader("Access-Control-Allow-Origin", "*");//设置允许跨域请求的头属性
> ```

注意：**表单的提交是可以直接进行跨域的，不需要后台设定 跨域的头信息**，这是因为 ajax 是通过 浏览器来向服务器发送请求的，**浏览器本身默认不允许某些第三方代码发起的跨域请求，会自动拦截。而表单提交的跨域请求，是浏览器默认的行为，浏览器允许表单进行跨域请求**。

### server 本地服务器配置

作用：**用于配置本地 Node 开发服务器的一些行为**。

#### host 域名

作用：**配置本地开发服务器运行的域名**。默认本地 `ip` 或 `localhost`。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    server: {
      host: '192.168.137.1',
    }
  }
})
```

#### port 端口号

作用：**配置本地开发服务器监听的端口号**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    server: {
      port: 3000,
    }
  }
})
```

#### https 是否启动 https

作用：**配置本地开发服务器是否以 `https` 协议运行**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    server: {
      https: false,
    }
  }
})
```

#### open 自动打开网页

作用：**配置 `vite` 启动本地服务器成功后，自动打开网页**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    server: {
      open: true,
    }
  }
})
```

#### proxy 跨域代理

作用：**用于配置跨域代理**。

##### 配置

- **`target`：要请求的目标接口地址**
- **`ws`：是否启动 WebSocket 连接**
- **`changeOrigin`：是否要换源，即是否请求其他地址的服务器**
- **`rewrite`：**
  - **接收 `path` 参数：**
    - **`path` 表示发起的请求地址。**
  - **`path.replace(/^\/api/,'')`：表示将发起的请求地址中的 `/api` 字符替换为 `''`**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
       server: {
      host: '192.168.137.1',
      port: 3000,
      https: false,
      open: true,
        proxy: {
            "/api": {
                target: 'https://www.baidu.com',
                changeOrigin: true,
                rewrite: (path) => path.replace(/^\/api/,'')
            }
        }
    }
  }
})
```

作用：**当项目发起的请求地址包含 `/api` 时，会触发本地的跨域代理，交给本地 Node 服务器去处理跨域请求**。

##### 实现原理

​    前面提到，**当浏览器检测到请求是跨域行为时，会拦截响应体，若服务器不允许跨域请求，则会触发浏览器内部的同源策略机制，从而造成跨域错误**；而这**一切都是来自于浏览器的默认行为**。

​    故，换一种思路：**浏览器因为有同源策略所以不允许两边不同源的服务器随便通信，但是服务器之间的通信却不存在同源策略，也就不存在跨域问题！**

​    所以，可以利用以下 2 点：

- **浏览器请求路径补全机制**：**当网页发起 `/xxx` 不带域名的请求时，会自动使用本地 `ip` 或 `localhost` 将 请求地址 补全为 `http://localhost:xxx/xxx`** ，而 `vite` 是在本地 Node 服务器下运行的，故这个地址也正对应了本地开启的 Node 服务器，所以**每次当网页发起请求时，其实是在向本地的 Node 开发服务器发送请求**。
- **服务器之间通信没有跨域**：当 本地 Node 开发服务器受到来自本地网页的请求时，会**根据 `proxy` 代理配置先将源请求地址的 `/api` 重写为 `''`，然后再向`target`目标服务器再次发起请求**，等拿到响应体时，会直接返回给浏览器，此时**浏览器还以为这个响应体是来自第一次网页向本地 Node 服务器发起的同源请求中，故没有拦截，以此绕过了浏览器的同源策略检测，最终返回响应体**。

老六行为，属实牛逼！

原理流程如图所示：

![](media/跨域代理原理.png)

## 性能优化

### 概述

前端项目的性能优化，从宏观方面上来讲涵盖了非常多的领域，包括了开发阶段及生产构建阶段的优化处理；

其中开发阶段主要是利用**设计模式、更好的代码实现、api 方法、浏览器缓存**等等操作来提高项目运行时的性能优化，而生产构建阶段主要是对**项目打包的体积及浏览器访问时加载的速度**进行优化。

#### 开发阶段

> `Webpack` 提供了许多 `loader` 来优化开发阶段的性能。例如 `cache-loader`、`thread-loader`...
> 
> 而 `vite` 则是按需加载

开发阶段有如下几种手段实现性能优化：

##### 页面性能指标

页面性能的指标分为：

- **首屏渲染时长 FCP (First Content Paint)： 页面第一次元素加载的时长**

> 可以通过以下方式优化：
> 
> - **懒加载**：对页面的组件、资源模块进行懒加载，一开始不加载，等用到的时候再加载
> 
> - http 缓存优化
>   
>   - **强缓存**：**服务端通过返回 `expires` 响应头告知浏览器响应体的截止有效时间，在此时间到达之前，浏览器都会取用缓存内的资源；有效时间到达之后，浏览器才会去重新请求**。
>   
>   - **协商缓存**：利用 HTTP 提供了 2 组协商缓存头来控制资源的缓存策略“
>     
>     - **`If-None-Match/ETag`**：
>       - **`ETag` 响应头字段**：**实体标记 ETag，服务器会为每个缓存的响应资源都添加一个 `ETag` 标记，只要资源更新，`ETag` 也会随之更新**。
>       - **`If-None-Match` 请求头字段**：**`If-None-Match` 拿取的是上一次请求资源的 `ETag` 响应头字段值。当浏览器下一次请求时带上 `If-None-Match` 请求头，如果 `If-None-Match` 字段值与 `ETag` 字段值不同时，则代表响应资源已更新，则会拿取最新的响应头，否则浏览器拿取缓存**。
>     - **`If-Modified-Since/Last-Modified`**：
>       - **`Last-Modified`**：**服务器会为每个资源标记出最后的更新时间，作为 `Last-Modified` 响应头字段的值返回**。
>       - **`If-Modified-Since`**：**浏览器在第一次请求资源时会一并将服务端的 `Last-Modified` 字段缓存到本地，下一次请求时会作为 `If-Modified-Since` 请求字段头发送给服务端去判断资源是否更新**。
>         - **如果时间一致，则代表资源未更新，浏览器会拿取缓存**
>         - **否则，代表资源已经更新，服务器会返回新的响应资源**
>     
>     ![](media/Last-Modified与If-Modified-Since 缓存字段.png)

- **最大元素加载时长 LCP (Largest Content Paint)**

##### js 逻辑优化

- **当组件在切换显示/销毁时，在销毁之前清除组件上的定时器、事件监听器及只有在该组件使用到的资源**。

- **在高频率的事件执行上使用防抖、节流**等代码优化，尽量使用 `lodash` 库提供的防抖节流方法。

- 浏览器帧率优化：
  
  - **浏览器是每隔 16.6ms 对页面进行一次更新（重排重绘），H5 为了卡帧，使得页面效果看上去顺畅，提供了 `requestAnimationFrame()` 和 `requestIdleCallback()` 方法来优化动画的执行**。
    - **`requestAnimationFrame()` 方法可以卡在浏览器每次渲染时及时执行，避免丢帧的情况出现。**

- **作用域的控制**：
  
  - **尽量避免编写闭包代码，防止出现内存泄漏**
  
  - `for` 循环代码优化：
    
    > ```javascript
    > for(let i = 0; i < arr.length; i++) {
    >    //...
    > }
    > ```
    > 
    > 这样的代码其实是可以优化的。实现理念可参考下面这段代码的实现：
    > 
    > ```javascript
    > let length = arr.length
    > // for 循环作用域
    > {
    >    let i = 0;
    >    if(i < length) {
    >        /...
    >    }
    >    i++;
    > }
    > ```
    > 
    > `js` 的作用域规则：**变量的引用是由内向外进行查找的，如果当前作用域中有则会直接引用，否则会向上查找，直到找到为止**。
    > 
    > **由于 `for` 循环存在一段静态作用域，而 `arr.length` 又是在 `for` 循环的作用域外，所以每次循环时 `js` 编译器都会先从 `for` 循环内部作用域查找一遍，再到外部查找，这个阶段无疑增加了一点编译器的负担**。
    
    故可以优化成以下代码：
    
    > ```javascript
    > for(let i = 0; len = arr.length; i < len; i++) {
    >    // ...
    > }
    > ```
    > 
    > 参考以下代码的实现：
    > 
    > ```javascript
    > let length = arr.length;
    > {
    >    let i = 0;
    >    let len = length;
    >    if(i < len) {
    >        //...
    >    }
    >    i++;
    > }
    > ```
    > 
    > 可以看到，**`for` 循环的静态作用域中多了一个 `len` 变量代表 `arr.length`，这样 `js` 编译器就可以直接引用 `for` 循环内部的数组长度变量 `len` 了，无需再向外查找**。

##### css 优化

- **当子元素能继承父元素的属性时，尽量避免重复写继承属性**
- **使用 `less/sass/styuls` 等预处理器时，尽量编写层次少的 CSS 嵌套代码**

#### 构建阶段

`vite` 与 `webpack` 都提供了如下手段来提升构建性能：

- **压缩**
- **`treeshaking`**
- **静态资源压缩**
- **CDN 加速**
- **分包策略**
- ...

### 分包策略

#### 概念

​    默认情况下，**在没有配置分包策略之前，执行 `vite build` 命令打包构建后，`vite` 会将所有引用代码都组合在一起，最后打包出的是一个体积巨大的 `.js` 和 `.css` 文件**；而浏览器有一种缓存策略：**浏览器重复请求相同名称的静态资源时，会直接使用缓存的资源**。如果**不做分包策略配置，那么每次浏览器都会请求 2 个体积巨大的 `.js` 和 `.css` 文件，这不仅会造成网络性能损耗，同时也降低了项目首屏渲染的速度**。

​    同时，`rollup` 也规定每个构建的 `chunk` 文件最大不可超过 `500kb`。

​    基于这种情况，可以通过 **`build.rollupOptions.output.manualChunks`** 配置项，**将项目中不常更新的代码拆分单独构建成一个 JS 文件【chunk】（例如第三方库）**，这样不仅可以减少 HTTP 请求，同时也能降低服务器压力。

#### 配置

##### manualChunks chunk 代码分割

> `chunk`：表示一个个**文件模块**。

作用：**创建自定义的公共 `chunk` 文件，指定第三方库在参与构建时分割成一个单独的 JS 文件，不合并到 `index.xxx.js` 文件中**。

`manualChunks` 有 2 种语法：

###### 选项式

描述：`manualChunks` 的值是一个**对象**。

作用：**自由选择某些第三方库，根据库的包名来组合构建为多个公共的 `chunk` 文件**。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
      rollupOptions: {
        output: {
          assetFileNames: '[name].[hash].[extname]',
          manualChunks: {
            common: ['axios','element-ui','lodash'], 
            // 将项目中的 `axios` `element-ui` 和 `lodash` 包都组合在一起，构建成一个 `common.[hash].js` chunk 文件
          }
        }
      },
    },
  }
})
```

> 最后会生成一个 `index.[hash].js` 文件 和 `common.[hash].js` 文件

> Webpack 是按照依赖库的路径来构建公共 `chunk` 文件：
> 
> ```javascript
> module.exports = {
>   chainWebpack(config) {
>       config.optimization.splitChunks({
>         chunks: "all",
>         cacheGroups: {
>           libs: {
>             name: "chunk-libs",
>             test: /[\\/]node_modules[\\/]/,
>             priority: 10,
>             chunks: "initial", // only package third parties that are initially dependent
>           },
>           elementUI: {
>             name: "chunk-elementUI", // split elementUI into a single package
>             priority: 20, // the weight needs to be larger than libs and app or it will be packaged into libs or app
>             test: /[\\/]node_modules[\\/]_?element-ui(.*)/, // in order to adapt to cnpm
>           },
>           commons: {
>             name: "chunk-commons",
>             test: resolve("src/components"), // can customize your rules
>             minChunks: 3, //  minimum common number
>             priority: 5,
>             reuseExistingChunk: true,
>           },
>         },
>       });
>     });
>   },
> };
> ```

###### 函数式

描述：`manualChunks` 的值是一个**函数**。

- **接收 `id` 参数表示引入的资源文件名**
- **`return ` 返回的是公共 `chunk` 的文件名**

作用：**根据代码，将多个第三方库组合在一起，构建成一个公共的 `chunk` 文件**。

> 例如：将来自 `node_modules` 的包代码，单独构建成一个公共的 `vendor.[hash].js` 文件。

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    build: {
      rollupOptions: {
        output: {
          assetFileNames: '[name].[hash].[extname]',
          manualChunks: id => {
            if (id.includes('node_modules')) {
              return 'vendor'
            }
          }
        }
      },
    },
  }
})
```

##### chunkFileNames chunk 文件名

作用：**配置公共 `chunk` 文件在 `dist/` 目录下的存放路径及文件名**。

`chunk` 文件名的占位符：

- **`[name]`：`chunk` 文件名。默认为 `vendor`。**
- **`[hash]`：hash 字符**

```javascript
export default defineConfig(({ command, mode }) => {
  // return env[command]()(mode)
  return {
    publicDir: './mpass',
    base: './',
    build: {
      rollupOptions: {
        output: {
          chunkFileNames: 'assets/js/[name]-[hash:12].js',
          assetFileNames: '[hash].[name].[extname]',
          manualChunks: id => {
            if (id.includes('node_modules')) {
              return 'vendor'
            }
          }
        }
      },
    },
  }
})
```

> 最终生成的 `dist` 目录：
> 
> ![](media/chunkFileName 配置.png)

### gzip 压缩

`rollup` 规定**每个构建后的 `chunk` 文件大小需限制在 `500kb` 之内**，若超过了 `500kb` 则需进行分包配置。

而为了更好的性能优化，除了分包之外，还可以**对 `chunk` 文件使用 `gzip` 压缩手段，减少 `chunk` 文件的体积大小，降低 http 的传输消耗**。

> 经过 `gzip` 压缩后的文件后缀名为 `.gz`。

#### 优势

浏览器与服务器交互中其实是可以传输 `gzip` 压缩文件的，**当服务器发现请求的同名类型在资源池中有一个 `.gz` 文件，那它会直接拿取 `.gz` 文件传回给浏览器，并设定响应头 `Content-Encoding: gzip`，表示该文件是压缩过的，浏览器则会对齐进行解压操作，最终得到源文件内容**。

#### vite-plugin-compression 插件

作用：**在执行 `vite build` 构建打包时，会一并构建出 `chunk` 文件的 `.gz` 压缩文件**。

##### 安装、下载

```javascript
npm install -D vite-plugin-compression
```

##### 配置

```javascript
import vitePluginCompression from 'vite-plugin-compression'

export default defineConfig(({ command, mode }) => {
  return {
    plugins: [
      vitePluginCompression()
    ]
  }
})
```

### 组件懒加载

通过使用 **`require()`** 和 **`import()`** 2 种动态导入的方式来实现**组件懒加载**。**只有当访问到指定路由时再加载指定的组件**，提升性能优化。

#### CommonJS 懒加载方式

> 遵循 CommonJS 语法，采用 `require()` 方法按需引入组件。

```javascript
const router = createRouter({
    history: createWebHashHistory(),
    routes: [
        {
            path: '/login',
            //按需加载组件，只有在访问时才加载。
            component: resolve => require(['../components/Login.vue'], resolve)
        },
    ]
});
```

#### import() 懒加载

> **采用 `()=>{}`回调函数的方式进行懒加载**

```javascript
const router = createRouter({
    history: createWebHashHistory(),
    routes: [
        {
            path: '/login',
            //按需加载组件，只有在访问时才加载。
            component:() => import('/login')
        },
    ]
});
```

##### 原理

**`import()` 内部是一个 Promise，在未执行时一直都处于悬停状态，只有当访问到指定 `path`  时，会执行 `component` 属性对应的函数，之后 `import()` 的 Promise 状态则会被 `resolve()`，最终返回一个组件实例渲染页面**。

### CDN 加速

CDN 【**Content Delivery Network】，内容分发网络**，CDN就是采用更多的缓存服务器（CDN边缘节点），布放在用户访问相对集中的地区或网络中。当用户访问网站时，利用全局负载技术，将用户的访问指向距离最近的缓存服务器上，由缓存服务器响应用户请求。可以理解为一个就近访问的**镜像服务器资源仓库**。

概念：**可利用 CDN 来加载项目中的第三方依赖库，让其不参与打包过程，最终减少生产包的体积大小**。

需要使用 `vite-plugin-cdn-import` 依赖库来实现：

#### vite-plugin-cdn-import 插件

作用：**通过改变 `rollup` 生产配置，自定义需要 CDN 加载的依赖库及相关全局变量命名配置**。

##### 安装、下载

```javascript
npm install vite-plugin-cdn-import --save-dev
```

##### 配置

```javascript
export default defineConfig(({ command, mode }) => {
  return {
    plugins: [
      vitePluginCDNImporter({
        modules: [
          {
            name: 'jquery',
            var: '$',
            path: 'https://jsdelivr.codeqihan.com/npm/jquery@3.2.1/dist/jquery.min.js'
          },
          {
            name: 'lodash',
            var: '_',
            path: 'https://jsdelivr.codeqihan.com/npm/lodash@0.9.2/dist/lodash.min.js'
          }
        ]
      })
    ]
  }
})
```

> 最终会自动在网页中注入 `<script src="https://jsdelivr.codeqihan.com/npm/jquery@3.2.1/dist/jquery.min.js"></script>` 去请求 CDN 资源。