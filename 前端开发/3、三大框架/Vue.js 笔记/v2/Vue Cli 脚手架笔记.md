# vue-cli 脚手架

## 介绍

Vue CLI 是官方提供的一个基于 Vue.js 的完整命令行系统，可用于快速开发 Vue 项目的脚手架工具。它提供：

- 通过 `@vue/cli`  实现交互式的脚手架项目
- 通过 `@vue/cli`  + `@vue/cli-service-global`  实现的零配置原型开发
- 一个运行时依赖 `@vue/cli-service` ，该依赖：
  - 可升级
  - 基于 Webpack 构建，并带有合理的默认配置
  - 可以通过项目内的配置文件进行配置
  - 可以通过插件进行扩展
- 一个丰富的官方插件集合，集成了前端生态中最好的工具
- 一套完全图形化的创建和管理 Vue.js 项目的用户界面

GitHub 源码官网：https://github.com/vuejscli

它可以帮助我们**快速创建一个完整的 Vue 项目模板**【包括所需的配置文件及项目文件目录结构】，同时通过命令行帮助管理所有的 Vue 项目。

### CLI 

CLI （`@vue-cli`） 是一个全局安装的 `npm` 包，提供了 CMD 终端里的 vue 命令。

- 它可以通过 **`vue create`**  快速搭建一个新项目
- 或者直接通过 **`vue serve`**  构建新服务的原型
- 也可以通过 **`vue ui`** 通过一套图形化界面来管理你的所有项目

## 命令

### 安装

```shell
npm install -g @vue/cli
```

安装成功之后，就可以通过 `vue`  命令来执行一些操作：

#### 旧版本

Vue CLI 的包名称由 `vue-cli` 改成了 `@vue/cli`  ，若已安装了旧版本的 `vue-cli`  ，需先通过 `npm uninstall vue-cli -g` 卸载。

#### 版本要求

Vue CLI 4.x 需要 Node.js  v8.9 或更高版本，可使用 `n` 、`nvm` 、`nvm-windows`  在同一台电脑上管理多个 Node.js 版本。

### 检查版本

```shell
vue -V/--version
```

### 查看帮助

```shell
vue -h/--help
```

### 升级 CLI

如需升级全局的 Vue CLI 包：

```shell
npm update -g @vue/cli
```

### 升级项目依赖

若是升级项目中的 Vue CLI 相关模块（以 `@vue/cli-plugin-` 或 `vue-cli-plugin-` 开头），需在项目目录下运行 `vue upgrade` ：

语法：

```shell
vue upgrade [options] [plugin-name]
```

选项：

- `-t`，-- to `<version> `   ：	 升级 `<plugin-name>` 到指定的版本
- `-f`，--from `<version>` ： 跳过本地版本检测，默认插件是从此处指定的版本升级上来
- `-r`，--registry `<url>`  ：    使用指定的 registry 地址安装依赖
- `--all  `               ：升级所有的插件
- `--next   `          ： 检查插件新版本时，包括 alpha/beta/rc 版本在内
- ` -h`， --help        ： 输出帮助内容

### 生成打包报告

打包时，为了直观地发现项目中存在的问题，可以在打包时生成报告。生成报告的方式主要有两种：

- 通过 `vue-cli` 的**命令行参数**的形式生成报告。

```shell
vue-cli-service build --report
```

> --report 选项可以生成 report.html 以帮助分析包内容。

- 通过 `vue ui`  **可视化的 UI 面板**中直接查看报告。

![](media/vue ui.png)

## Vue 基本项目

vue-cli 脚手架除了能管理 Vue 项目之外，还可以快速生成一个 Vue  项目。

### vue create 快速生成项目

通过 ：

```shell
vue create [project name]
```

以上指令，可以快速生成一个基本的 Vue 项目，该 Vue 项目具备最基本的目录结构：

![](media/Vue create 基本项目.png)

#### 命令行询问选项

如下：

在创建 Vue 项目的时候，命令行会给出一些项目的选项来生成对应版本的 Vue项目。

- Please pick a preset【选择 Vue 版本】

#### 启动参数

项目生成之后，`package.json`  文件会配置对应的项目启动指令。

> 通过 npm run 来指定。

根据不同的启动指令，项目会选择对应的功能执行。分别为：

- **`serve`**： `vue-cli-service serve`
  - **启动 Vue 本地服务，将当前 Vue 项目配置到默认 8080 端口的 Live devServer 服务中启动**。
  - 可由本地访问 Vue 服务，可理解为 **Tomcat**。
- **`build`** ：`vue-cli-service build`
  - **创建生产环境的项目构建文件，会生成一个 `build`  构建目录**。
- **`lint`** ：`vue-cli-service lint`
  - **自动修复项目中所有 `.vue`  文件的代码风格与错误检查**。

可以看出，以上指令都是基于 `@vue/cli-service` 依赖来完成启动的。

#### .vuerc 包配置文件

这是 `vue/cli` 用于管理下载第三方依赖包时所检测的配置文件。

作用：可以通过修改 `packageManager` 参数来切换 `vue create` 命令创建的 **Vue 项目采用哪个包管理工具**来下载依赖包。

> 这是 `yarn` 和 `npm` 同时存在时，会有如下内容：

```javascript
{
  "useTaobaoRegistry": true,
  "packageManager": "npm",
  "latestVersion": "5.0.4",
  "lastChecked": 1649256796386
}
```

> - useTaobaoRegistry：是否使用 taobao  镜像源
> - packageManager：依赖包管理工具【npm、yarn、bower...】
> - latestVersion：vue/cli 脚手架的上个版本
> - lastChecked：上次更新时间

### vue ui 可视化项目管理

通过 `vue ui`  指令可自动生成一个 Web 版的 Vue 项目可视化网页工具。

实现在网页中动态管理当前启动的 Vue 项目。

```shell
vue ui
```

如图：

![](media/vue ui.png)

### vue serve 快速原型开发

> *注：该命令在 Vue Cli @5.x 被废除。*

​	当你不想新增一个大型的 Vue 项目，仅仅只是为了测试一个 `.vue` 单文件时，可以通过先安装 `@vue/cli-service-global` 全局包。该全局包允许你构建一个本地的 Vue 服务，而不依赖于其他配置项，仅需要一个像 **`main.js`、`index.js`、`App.vue` 或 `app.vue`** 这样的入口文件即可。

安装：

```bash
# npm
npm install -g @vue/cli-service-global

# yarn
yarn add global @vue/cli-service-global
```

新建一个 `app.vue` 文件，运行命令：

```shell
vue serve
```

若入口文件不是 **`main.js`、`index.js`、`App.vue` 或 `app.vue`** 其中之一，那么则需要额外指定：

```bash
vue serve [name]
```

`vue serve`  在编译 `src` 目录的时候，会使用 `vue-loader`  编译所有的 `.vue`  文件，并建立为 `.cache`  资源缓存文件。

![](media/vue serve.png)

> 注意：**测试 .vue 单组件使用 `vue serve`，启动 Vue 项目使用 `npm run serve` 或 `yarn serve`**。

#### --open 参数

作用：编译完成后，打开浏览器。

简写：`-o`。

```shell
vue serve --open/-o
```

### 小结

其实通过 vue-cli 脚手架工具快速创建一个 Vue 项目，就跟使用 IDEA 工具创建一个 Java 项目是一样的道理。

只不过 vue-cli 是通过命令行输入参数的形式来创建， 而 IDEA 则是通过图形化工具的形式来完成。

> 源于前端 JavaScript 项目没有一个完整的规范，无法打造一个统一规范的 IDE 编码工具，否则可以将 cli 工具集成在 IDE 中不必自己手动输入。

而且 vue-cli 除了生成项目之外，还集成了很多其他的功能。

## 创建Vue + Webpack模板项目

### 介绍

Vue 为了能快速开发一个 Web 项目，在 Vue CLI 组件中提供了一个 `模板`  项目的操作，开发者可借助 `@vue/cli`  脚手架下载对应打包工具构建的模板项目，以此为基础进行向上开发应用。

### 使用步骤

① 首先要准备一个 Vue 项目的工作目录

```shell
mkdir vueDemo
```

② 安装全局 `@vue/cli`  脚手架工具

```shell
npm install -g @vue/cli
```

③ 初始化模板项目

Vue 专门提供了一个源码官网，可以供开发者下载对应模板：(https://github.com/vuejs-templates)

同时它提供了以下 6 种打包工具构建的模板项目 **generator 生成器**：

- `webpack`： 功能齐全的Webpack + vue-loader设置，具有热重载，整理，测试和CSS提取功能。
- `webpack-simple` ：一个简单的Webpack + vue-loader设置程序，可快速进行原型制作。
- `pwa`：基于Webpack模板的Vue-CLI的PWA模板
- `simple`：单个HTML文件中最简单的Vue设置
- `browserify`：简单的Browserify + vueify设置可快速进行原型制作
- `browserify-simple`：功能齐全的Browserify + vueify设置，具有热重装，代码检查和单元测试功能

> 以 `webpack`  模板项目为例：

```shell
npm init webpack <项目名称>
```

> 注：**运行 `init` 初始化指令之前，需要安装全局的 `@vue/cli-init`  脚手架初始化工具。**
>
> > ```shell
> > npm install -g @vue/cli-init
> > ```

运行该指令初始化 模板项目之后，接下来会提示一些关于 `package.json`  配置文件内的参数：

![](media/安装 vue 模板项目.png)

- Project name ：项目名称。【不可包含大写字母】
- Project description ：项目描述
- Author：作者
- 是否安装路由 `vue-router` 
- 是否安装 ESlint 
- 是否安装 测试库
- ...
- 使用 `npm`  或 `yarn`  工具来安装项目依赖项【也就是第 ④ 步】

④ 安装模板项目依赖

```shell
npm install
```

> 安装该 Webpack 模板项目所需的依赖项

⑤ 启动模板项目

```shell
npm run dev
```

也可以通过 `npm start`  指令来启动项目，默认启动成功后的端口号为 `8080`。即 `http://localhost:8080`。

启动成功，访问 `http://localhost:8080`  图示：

![](media/Vue 模板项目启动成功.png)

#### 配置更改

`@vue/cli`  最主要的配置在 `config/index.js`  配置文件中，其中绑定ip 地址等相关配置如下：

```json
host: 'localhost', // 运行 ip 地址
port: 8080, // 运行端口号
autoOpenBrowser: true, //启动项目成功后，是否自动打开浏览器
```

### 模板项目结构

|-- build : webpack 相关的构建配置文件夹(基本不需要修改) 【用于生产环境】

​	|-- dev-server.js : 通过 express 启动后台服务器 

|-- config: webpack 相关的配置文件夹(基本不需要修改) 

​	|-- index.js: 指定的后台服务的端口号和静态资源文件夹 

|-- node_modules 

|-- src : 源码文件夹 

​	|-- assets：vue 组件所依赖的图片等静态资源

​	|-- components: vue 子组件

​	|-- views: 主组件【单个页面】

​	|-- App.vue: 应用根组件 

​	|-- main.js: 应用入口 js 

|-- static: 静态资源文件夹 

|-- .babelrc: babel 的配置文件 

|-- .eslintignore: eslint 检查忽略的配置 

|-- .eslintrc.js: eslint 检查的配置 

|-- .gitignore: git 版本管制忽略的配置 

|-- index.html: 主页面文件 

- **Vue 项目是一个 `index.html`  单页面应用，在其中添加各种 `xx.vue`  组件应用，来完成一个 Web 界面。**

|-- package.json: 应用包配置文件 

|-- README.md: 应用描述说明的 readme 文件

### src 目录

 `src` 目录中存储的是该 Vue 项目所需要的 `main.js`  入口文件及各种组件文件。

#### assets 组件资源目录

`assets`  目录主要用于存放一些**只有 `component` 子组件自己使用到的静态资源**。

##### 与 `/static`  目录的区别

> `./static` 目录可以理解为 `./public` 目录

- 在访问上：

  - `/static` 目录建议使用绝对路径
  - `./assets` 目录建议使用相对路径

- 在存放上：

  - `/static`  目录主要存放一些来自第三方依赖的公用静态资源
  - `./assets` 目录主要存放一些组件内部依赖的私用静态资源

- 在使用上：

  - `/static` 目录不会经过 Webpack 编译

  - `./assets` 目录在 `js` 中通过 `require()` 引入会经过 Webpack 的 `file-loader` 模块编译，若直接编写绝对路径会报错。

    - ```vue
      <template>
          <div>
              <img :src="assetsUrl" title="assets中的图片">
              <img :src="staticUrl" title="static中的图片">
          </div>
      </template>
      
      export default {
          name: 'yanggb',
          data () {
              return {
                  assetsUrl: require('../assets/yanggb.png'),
                  staticUrl: '/static/yanggb.png'
              }
          }
      }
      ```

    > 因为 Webpack 使用 CommonJS 规范，因此必须要使用 require() 才能将模块化的静态图片加载进来

- 打包上的区别：

  在 Vue 的组件中，所有的模板和 CSS 都会被 `vue-html-loader`  和 `css-loader`  解析，并查找资源的 url，比如在 <img src="/yanggb.png">  中，该 url 是相对资源路径，就会有 Webpack 解析为模块依赖，而因为 yanggb.png 不是 js，当被视为模块依赖的时候，就需要 `url-loader` 和 `file-loader` 来处理它。因为 vue-cli 的 webpack 脚手架中已经配置了这些 loader；因此可以使用相对模块路径来访问这些资源文件。

  由于这些资源在 Webpack 构建的过程中可能会被内联/复制/重命名，因此它们可以视作源码的一部分，这也是为什么建议要把 Webpack 处理的静态资源放在 src 中和其他的源文件放在一起的原因。事实上，这些资源文件甚至不必放在 src/assets 目录下，而是放置在每个放置组件的目录下，使用 模块/组件 的组织方式使用它们。

  相比之下，`/static`  目录下的文件是不会被 Webpack 处理的，这些资源文件会被直接复制在最终的打包目录下面（默认是 dist/static） ，且必须使用绝对路径来引用这些文件。这一特性是通过在 config 目录下 index.js 文件中的 build.assetsPublicPath 和 build.assetsSubDirectory 链接来确定的。

  有时候我们需要修改 node_modules 目录中的源码，在插件源码修改后，打包后的文件应该放在 static 目录里。若放在其他目录，Webpack 会重新打包，可能导致出现例如【did you register the component correctly? 】这样的组件报错。

#### component 子组件目录

`component` 目录中专门用于存放项目中所需的子组件，并暴露给外部引用。

> `HelloWorld.vue`  子组件：

```html
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  data () {
    return {
      msg: 'Welcome to Your Vue.js App'
    }
  }
}
</script>

<!-- 添加“作用域”属性以将CSS限制为仅此组件 -->
<style scoped>
	...		
</style>
```

##### `<template>`  模块

作用：定义子组件页面模块内容，同时可以通过 `{{}}` 、页面指令等 Vue 语法引用 `<script>`  模块中 `data()` 函数定义的数据对象，完成数据绑定。

> 在 `<template>` 引用 data 属性成员时，可省略 this。

##### `<script>` 模块

```html
<script>
export default {
  name: 'HelloWorld',
  data () {
    return {
      msg: 'Welcome to Your Vue.js App'
    }
  }
}
</script>
```

主要负责：

- 将当前子组件暴露给外部引用，**返回一个 Vue 配置对象**，其中包含：
  -  `name` ：当前子组件标签【名称】
  -  `data()` ：等同于 `new Vue()` 实例的 `data` 属性，**Vue 规定 `.vue`  组件内的 Vue 实例必须返回的是 `data()` 函数**。
     - 其中定义了 `<template>` 元素中引用的数据对象，
     - 当外部引用该子组件时，会调用 `data()`  将内部的数据 `return`  返回给外部

#### App.vue 主组件

Vue  规定一个组件文件的组成必须包含三要素 （HTML/CSS/JavaScript），同时有可复用、扩展性高、功能完整等特性，可以插入到各种其他 `.html`  界面上显示：

```html
<template>
  <div id="app">
    <img src="./assets/logo.png">
      <!--解析并使用组件标签-->
    <HelloWorld/>
  </div>
</template>

<script>
    //1、引入组件
import HelloWorld from './components/HelloWorld'

export default {
  name: 'App',
    //2、映射组件标签
  components: {
    HelloWorld
  }
}
</script>

<style>
	...
</style>
```

- `<template>`  HTML 元素模块
- `<script>` ：JavaScript 代码模块
- `<style>`  ：CSS 样式模块

这三个部分组成了一个 `.vue`  组件。

##### `<template>`  模块

`<template>` 元素主要是用于**定义该组件的 HTML 部分，同时引入并使用其他子组件的 `.vue` 内容**。如：

```html
<HelloWorld/>
```

作用：**使用并解析 `HelloWorld.vue` 子组件内容插入到该 `<template>` 模板内**。  

注意：**`<template>` 内必须有一个根元素包裹**。否则会报错。

```html
<template>
	<div>
        ...
    </div>
</template>
```



##### `<script>`  模块

```html
<script>
    //1、引入组件
import HelloWorld from './components/HelloWorld'

export default {
  name: 'App',
    //2、映射组件标签
  components: {
    HelloWorld
  }
}
</script>
```

`<script>`  标签内主要负责：

- 通过 `import` 语法引入其他子组件，并给予 `<template>` 解析使用
- 通过 `export`  语法将当前组件暴露给外部
  - 指定 `name`  属性：暴露给外部的组件名，可用于被映射为 `.vue`  组件标签。
  - 指定 `components`  属性：映射引入的组件标签。这样当外部引用该组件时，也可以一并解析 `<HelloWorld/>` 子组件。

**注：`.vue`  组件之间可相互通过 `import`  语法引用，而 `App.vue` 主组件只能被 `main.js` 入口文件引用**。



#### main.js 入口文件

```javascript
import Vue from 'vue' //引入 Vue 应用
import App from './App' // 引入主组件

Vue.config.productionTip = false

/* eslint-disable no-new */
new Vue({ //创建 Vue 实例
  el: '#app', //指定页面展示的根元素。
  components: { App }, //映射组件标签
  template: '<App/>'
})
```

作用：主要用于负责引入主组件，配置 Vue 项目运行的配置，初始化 `new Vue()` 实例对象，最后被编译成 `app.js`  文件引入到 `index.html`  主界面文件中展示。

说明：

- `el` ：指向 `index.html`  页面的根元素
- `components` ：映射引入的组件
- `template`：`App`  主组件中 `template`  模板的别名标签

## 打包/发布项目

### package.json 配置

**Vue 项目的各种通过 `npm run ` 前缀运行的 `cmd` 命令都可以通过 `package.json` 文件中的 `scripts` 属性以 `key` ： `value` 的形式来配置**。命令也是一种简写形式，对应的是不同插件的 `cmd` 指令。如下：

```json
{
  "scripts": {
    "dev": "vue-cli-service serve",
    "build:prod": "vue-cli-service build",
    "build:test": "vue-cli-service build --mode test",
    "preview": "node build/index.js --preview",
    "svgo": "svgo -f src/icons/svg --config=src/icons/svgo.yml",
    "lint": "eslint --ext .js,.vue src",
    "test:unit": "jest --clearCache && vue-cli-service test:unit",
    "test:ci": "npm run lint && npm run test:unit"
  }
}
```

这些 `dev`、`build:prod` 等简写指令都可以通过 `npm run dev` 等形式来运行。

#### .env 运行环境配置文件

以 `dev`、`build:prod`、`build:test` 这几个打包指令为例，都是由 `vue-cli-service` 插件来完成对 Vue 项目的打包运行工作：

- `dev`：代表启动本地服务：通常对应 `--mode development`：

  - 有 2 种写法：

    - webpack （老版本）：

      ```javascript
      "dev": "webpack-dev-server --inline --progress --config build/webpack.dev.conf.js"
      ```

    - vue-cli 3：

      ```javascript
      "dev": "vue-cli-service serve"
      ```

- `build:prod`：代表打包生产包，输出的目录主要由 `public` 文件夹下的内容 + Vue 编译好的项目中 `



### 打包

#### 开发环境

执行命令：**`npm run dev`  / `npm start`** 

结果：不会输出打包后的文件夹，只是单纯的运行当前 Vue 项目。

#### 生产环境

执行命令：**`npm run build`**

结果：会输出一个 `dist`  目录，该目录存放的都是通过  Webpack 工具编译、打包后的各类文件【.html|.js|.css...】。

### 发布

描述：将 Vue 项目工程部署到 Web 服务器上。

Vue 项目的发布，分为 静态/动态 两种方式：

#### 静态服务器发布

Vue 提供了一个工具包 `serve` ，是一个静态 Web 服务器。

**静态服务器：不支持动态页面和数据库的服务器空间，一般只能存放文件或静态的 .html 页面。**

##### serve

作用：构建一个初始端口号为 `5000` 的静态 Web 服务器，若开启多个 `serve` ，则端口号 每次 +1，即 `5001`、`5002`...

首先，全局安装 `serve`  工具包：

```shell
npm install -g serve
```

运行指定 `dist`  打包目录：

```shell
serve dist
```

启动成功后，访问 http://localhost:5000

#### 动态服务器发布

**动态服务器：支持存放动态页面和数据库的服务器空间，可以存放任意文件。**

一般采用免费的 Web 服务器：`Tomcat`

##### Tomcat

Tomcat 是 Apache 组织提供的一种免费的 Web 开源服务器，转为开发者而设计，用于测试本地项目极为好用。

Tomcat 官网：https://tomcat.apache.org/

> 首先需要下载合适版本的 `Tomcat`，下载完成并解压完成之后，在系统变量中配置好相应的环境变量 `CATALINA_HOME` 。
>
> 最终启动 `bin\startup.bat`  指令集，启动成功代表安装成功，接下来就可以进行 Vue 项目的发布。

##### 步骤

1、修改 `build` 目录下`webpack.prod.conf.js`  配置文件：

```json
output {
    ...
    publicPath : '/vue_demo/' // dist 打包文件夹的名称。
}
```

2、重新打包

```shell
npm run build
```

3、修改 `dist` 打包目录名为 `publicPath` 属性对应的名称：

4、将 `dist` 目录拷贝到 `Tomcat`  目录下的 `work\webapps`  目录下部署。

5、启动 Tomcat ，直接访问 http://localhost:8080

## ESLint 代码检查

### 介绍

EsLint 是一个专门用于检查 ES 语法的工具包，其中定义了 n 个规则，通常用于开发环境下对即将输出打包的源文件进行源码扫描，一旦检测出不符合 ES 代码规范规则的位置，则会允予提示。基本已替代原先的 JSLint。

ESLint 官网：https://eslint.org/

而在 `@vue/cli`  创建的模板项目中，自带了 ESLint 的工具包，每次打包输出都会对其进行检查。

ESLint 提供一下支持：

- `ES`
- `JSX`
- `style`  检查
- 自定义错误与提示

#### 相关规则

ESLint 提供以下几种校验：

- 语法错误校验 

- 不重要或丢失的标点符号，如分号 

- 没法运行到的代码块 

- 未被使用的参数提醒 

- 确保样式的统一规则，如 sass 或者 less 

- 检查变量的命名

### 修改配置

若想修改 ESLint 工具包对 ES 代码检查的规则，可编辑项目下的 `.eslintignore` 配置文件 和 `.eslintrc.js`  配置文件 / `.vue` 文件。

#### `.eslintrc.js`  文件

作用：配置 ESLint  工具的代码检查规则。

`rules`  ：定义 ESLint 代码检查规则，可自定义修改：

```json
rules: {
    'generator-star-spacing' : 'off',
    ...
    'indent' : 'off' //关闭代码缩进检查
}
```

##### 错误等级

修改 `rules`  配置规则，可定义对应等级选择开启/关闭：

- **0：关闭规则**
- **1：打开规则，并且作为一个警告（信息打印黄色字体）**
- **2：打开规则，并且作为一个错误（信息打印红色字体）**

#### `.eslintignore`  文件

作用：声明某些文件类型可不被 ESLint 检查。

```jsx
/build/
/config/

*.js
*.vue
```

规定：`build` 和 `config` 目录 及所有的 `.js`  /`.vue`  文件都不会被检查。

#### `.vue` 文件

在 js/vue 文件中修改局部规则 ：

```javascript
/* eslint-disable no-new */ 
new Vue({ 
    el: 'body', 
    components: { App } 
});
```

## vue.config.js 自定义配置

在 vue-cli 3 以上的脚手架生成的项目中，默认自动隐藏了所有 webpack 的配置项，目的是为了屏蔽项目的配置过程，让工作重心放在具体功能和业务逻辑的实现上。

若想修改 Webpack 的一些默认配置，可以在项目根目录下，创建 `vue.config.js`  文件，从而对项目的打包发布过程做自定义的配置。

> 官网指南：https://cli.vuejs.org/config/#vue-config-js

示例：

```javascript
// vue.config.js

/**
 * @type {import('@vue/cli-service').ProjectOptions}
 */
module.exports = {
  // options...
}
```



### 为开发/生产模式指定不同的打包入口

默认情况下，**Vue 项目的开发模式和生产模式，共用同一个打包的入口文件（src/main.js）** 。

为了将项目的开发过程和打包过程分离，可以为两种模式分别**指定不同的打包入口文件**。即：

- **开发模式**的入口文件为 **`src/main-dev.js`**
- **生产模式**的入口文件为 **`src/main-prod.js`**

> 注意：需要把默认的 `src/main.js`  文件删除，然后新建 `main-dev.js`  和 `main-prod.js`  文件，代码与 `src/main.js`  一样，区别就在于在编译过程中开发模式与生产模式会有一些细节上的不同。

在 `vue.config.js`  文件中，通过 Webpack  提供的 **`configureWebpack`**  和 **`chianWebpack`**  两个配置项来自定义打包配置。

两者的区别：

> 在这里，`configureWebpack` 和 `chainWebpack` 的作用相同，唯一的区别就在于它们修改 webpack 配置的方式不同：

#### configureWebpack 配置项

- 通过**链式编程**的方式，来修改默认的 webpack 配置。

示例：

```javascript
// vue.config.js
module.exports = {
  configureWebpack: config => {
    if (process.env.NODE_ENV === 'production') {
      // mutate config for production...
    } else {
      // mutate for development...
    }
  }
}
```

> 配置参考：https://cli.vuejs.org/guide/webpack.html#simple-configuration

#### chainWebpack 配置项

- 通过**操作对象**的形式，来修改默认的 webpack 配置。

```javascript
//自定义 webpack 配置项
module.exports = {
    //自定义开发模式与生产模式指定的打包入口文件
    chainWebpack: config => {
        config.when(process.env.NODE_ENV === 'production', config => {
            config.entry('app').clear().add('./src/main-prod.js');
            //先获取到 app 本项目默认的打包入口文件，然后 clear 清除默认的打包入口文件，再 add 添加自定义的打包入口文件。
        });

        config => {
            config.when(process.env.NODE_ENV === 'development', config => {
                config.entry('app').clear().add('./src/main-dev.js');
            });
        }
    }
}
```

> 配置参考：https://cli.vuejs.org/guide/webpack.html#chaining-advanced

### @ 根路径配置

主要有以下三种方式：

#### jsconfig.json 配置

```javascript
{
  "compilerOptions": {
    "baseUrl": "./",
    "paths": {
        "@/*": ["src/*"]
    }
  },
  "exclude": ["node_modules", "dist"]
}

```

#### vue.config.js 配置

在 vue.config.js 配置文件中编写：

```javascript
  configureWebpack: {
    resolve: {
      alias: {
        '@': resolve('src')
      }
    }
  },
```

这样就可以通过 `@` 来代表项目的 src 根目录。当然也可以使用 VSCode 的 `path-alias` 插件来实现这个配置功能。

注意：**配置好的 `@` 只能用于 `src` 和 `html` 使用，CSS 需要使用 `~@` 字符**。

```vue
<script>
import AppMain from '@/components/AppMain'
</script>

<style>
    .main {
        background: url('~@/assets/images/400.png')
    }
</style>
```

##### ~@ 的作用

- **`~`开头的引用并非一个别名，而是可以将`~`后边的内容当做一个模块请求被解析，所以其后边甚至可以放一个 node 模块**，进而实现更高级的功能（见下文），实现这一功能的是`vue-loader`，在`vue-cli`项目中已经内置了。
- **`@`则是一个真正的别名**，可以通过`vue inspect`命令查看当前 webpack 的配置

```javascript
# 以下可以看到 @ 是一个别名
 alias: {
    '@': 'D:\\projects\\test-vue\\src',
    vue$: 'vue/dist/vue.runtime.esm.js'
 },
```

> **`~@/foo` 其实是等同于require(’@/foo’)**

#### path-alias 路径别名插件

在VSCode 的 setting.json 配置文件中添加以下配置：

```javascript
"pathAlias.aliasMap": {
    "@": "${cwd}/src",
    "~@": "${cwd}/src"
}
```