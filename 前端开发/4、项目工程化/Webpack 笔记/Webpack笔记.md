# Webpack

## 简介

​		随着前端项目越来越复杂，单独建立几个HTML、JS、CSS文件已经无法满足整个前端项目的需求、可扩展性以及可维护性了，于是、便出现了将多个JS、CSS文件单独拆分为多个组件、模块，每个组件、模块各自负责自己的事情，并且互相引用，在统一管理底层引用的主模块，这样就可以保证整个前端项目代码的可维护性以及可扩展性。而如果一个前端项目中有几百上千个代码文件【模块】，这时候单是寻找它们之间的关系就很难进行，这时候就需要借助工具来帮助我们管理这些大量的模块文件，以保证前端项目的运行。

## 模块化的发展历程

### 面向过程

最早期的时候，由于 JS 的功能比较少，一般通过**面向过程（Procedure Oriented）**的形式来进行网页开发，通常一个 JS 文件中都会有很多个函数或者执行过程的代码，这使得代码复用率，可维护性很差。如：

index.html :

```html
<body>
    <script src="./dist/index.js"></script>
</body>
```

index.js:

```javascript
var dom = document.getElementById('#dom')

var header = document.createElement('div')
dom.append(header)

var Sidebar = document.createElement('div')
dom.append(Sidebar)

var footer = document.createElement('div')
dom.append(footer)
```

从以上面向过程的代码可以看出，这样的代码重复的代码很多，重用率很低、且不好维护。

### 面向对象

​	后来便使用 **面向对象（Object Oriented,OO）** 的形式，为不同的功能实现分别使用一个 JS 文件存储，不同的 JS 文件负责不同的业务功能实现过程，且每个 JS 文件都是一个 `function ` 对象，存储着相应功能的执行过程；并最终定义一个JS 主文件初始化这几个 JS 对象，最终执行整体内部业务。且将多个 JS 文件在 HTML 文档中引用。

如：

index.html

```html
<body>
    <script src="./dist/header.js"></script>
    <script src="./dist/sidebar.js"></script>
    <script src="./dist/footer.js"></script>
    <script src="./dist/index.js"></script>
</body>
```

header.js :

```javascript
function Header(){
    var dom = document.getElementById('#dom')
    var header = document.createElement('div')
	dom.append(header)
}
```

index.js :

```javascript
new Header() // 初始化 header.js 文件中的代码以及相应的业务功能
```

从以上代码结构可以看出，面向对象形式的代码结构虽然可维护性高、功能分配明确，但是也有以下问题：

- 引入的 JS 文件过多、HTTP 请求过多，页面加载速度变慢。
- 引入 的JS 文件顺序不对，则整体业务也会受影响。

- 从 index.js 文件中看不出关联的其他 JS 文件的关系，必须在 index.html 文档引用的路径中才能看出它们三者之间的关系

### 模块化

由于面向对象形式的 JS 文件关系不明确，且HTML 文档引入的 JS 文件过多，导致请求过多，页面加载速度变慢。

于是，后来在 ES6（2015）中便提出了模块化【ES6 Module】的语法。

> 模块化语法在 ES6之前其实就在 CommonJS 、AMD、CMD等规范已经实现过，只不过不是官方的，所以未能普及，直到后面，JavaScript 官方发现了模块化语法的必要性，并采用 RequireJS 规范的形式，重新定义了 JavaScript 自己内部的模块化语法。

​	ES6 的模块化语法规定每个JS 文件都视为一个模块，每个 JS 模块都负责一个功能的具体实现过程，并且采用 `import` 和 `export` 两个关键字定义每个 JS 模块文件之间的引用关系，形成模块与模块之间的依赖关系结构，使得整体项目的 JS 模块文件之间都具备有**强依赖**关系，同时又不互相影响各自 JS 模块文件的代码内容，实现**高内聚，低耦合**的软件工程设计。且，最终 HTML 文档引入的只是引用并实现了整体业务逻辑一个或几个 JS 主文件。最终达到减少HTTP请求，提高页面加载速度，实现 JS 文件与文件之间的强依赖、低耦合结构。

例如：

index.html: 

只需要引入一个 主入口文件 index.js 即可完成整个功能模块分明，业务又完全的目标。

```html
<body>
    <script src="./dist/index.js"></script>
</body>
```

header.js:

将构建的对象 header 导出，为外部使用

```javascript
export default function (){
    var dom = document.getElementById('#dom')
    var header = document.createElement('div')
	dom.append(header)
}
```

index.js :

主入口文件，主要定义与实现其他项目所依赖的 JS 文件，并初始化业务功能。

```javascript
import header from './header.js' //这里可以看出 index.js 引用依赖了 header.js 文件

new header()
```

不过，由于 ES6 的 Module 模块化语法是最近几年才刚刚提出的，所以目前各大主流浏览器基本上都不支持 `import` 和 `export` 等关键字语法，这时候就需要借助外部工具来对包含有 ES6 语法的 JS 模块文件进行**重新翻译【翻译成 ES5 语法】**，使得 ES6 语法的 JS 文件能够在 浏览器中运行。

​	这种编译工具主要有 Webpack、Gulp、Grunt、ESNext (Babel)、Traceur等都可以实现。

+ 注意：ES6 的语法，Webpack 只认识 `import` 和 `export` 关键字。
  + 而如果是打包模块，则Webpack可以同时使用 CommonJS /AMD / CMD 规范 以及 ES6 Module 规范。

> Babel 主要实现的功能就是编译 ES6 的 JS 文件，由于功能单一，所以只适合在测试开发阶段用于单纯的编译一下 JS 文件。

​	而一个前端项目的管理工具不仅仅限于编译 JS 文件，还有其他很多的功能，这时候就可以通过使用 Webpack 等管理工具来统一管理整个前端项目。



## Webpack 是什么?

Webpack 是一个现代 JavaScript 应用程序的**静态模块打包工具（Module Bundle）**。

> 相比较于 Gulp，Gulp 的主要实现是通过 `gulpfile.js` 文件中以 CommonJS 模块化的语法来引入其他第三方模块归总整个前端项目包含的每个html、css、js以及其他图片文件的压缩、打包、发布等规则功能的实现过程，并最终依靠 `gulpfile.js` 统一管理整个前端项目。Gulp 看重的是项目文件的**顶层统一管理**。

Webpack 更面向于每个文件之间的**依赖关系**。

Webpack 规定一个应用程序中的每个文件都视为一个 **子模块（The Child Module）**，并且为这些不同类型的子模块都设定一个入口文件【**主模块（The main module）**】。例如： index.html、main.js等。

这几个入口文件中都引用了其他同类型的子组件来最终**打包**成一个总文件，这些集成文件中编写的都是使用`CommonJS `规范的模块化语法引入、执行其他子模块。从而将多个子模块的功能集成在一起，共同实现强大的功能。

​		说白了，Webpack 就是用一个入口文件管理其他同类型文件，然后Webpack 自己再管理这些入口文件即可达到循序渐进的依赖管理过程。

> 这就好比公司的部门制度，不同的部门【不同类型的文件】负责不同的工作流程，并且每个部门都是有相应的部门经理【入口文件】来管理所属部门的工作人员【入口文件引入并管理其他子模块】，最终这些部门组成了一个公司的运行。

当Webpack 处理应用程序时，它会递归地构建一个依赖关系图（dependency graph），其中包含应用程序需要的每个模块，然后将所有这些模块打包成一个或多个 bundle。

实现过程如图：![](Webpack-media/Webpack实现过程.png)



以上图中，一个项目各有Module A、B、C、D、E、F六个子模块，子模块之间相互引用，存在依赖关系，Webpack 只需要编译并打包 Main.js ，且Main.js 只需要引入并管理最开始依赖关系最强的 Module A 、B两个模块即可同时管理A、B两个模块以及引用的其他四个子模块，并最终将所有引用的 JS 文件内容打包成一个集成的 Bundled.js 文件，Bundled.js 文件中保存的就是所有 js 文件的代码内容组成。

### 安装环境

安装Webpack之前首先确保安装了 Node.js，并且通过`npm init `指令初始化了当前本地项目的 `package.json` 配置文件。

本地化安装指令：

```shell
$ npm install --save-dev webpack
```

如果当前安装的 Webpack 是4.x 版本的，还需要额外安装 `webpack-cli` Webpack 的脚手架【命令行工具】，让Webpack 的执行通过 shell 命令的形式来实现。

因为在 webpack 3中，webpack本身和它的 cli 以前都是在同一个包中，但在第4版中，他们已经将两者分开来更好地管理它们。

全局安装 `webpack-cli`：

```shell
$ npm install --save-dev webpack-cli -g
```

> **CLI (Command Line Interface) 命令行界面。**

全局安装 Webpack【不推荐】：

注意：不推荐使用全局安装 Webpack，这会将你项目中的 Webpack 锁定到指定版本，并且在使用不同的 Webpack 版本的项目中，可能会导致构建失败。

```shell
$ npm i --global webpack
```

## Webpack 启动方式

在安装好全局的 `webpack-cli` 之后，并且相应的配置也完成。就可以通过`webpack-cli `提供的指令在 `cmd` 窗口中对整个项目进行打包等Webpack操作。

主要有以下方式：

### webpack 指令：

通过使用 `webpack-cli`工具提供的 `webpack`  指令直接进行编译操作。默认会寻找当前目录的 `webpack.config.js` 配置文件并执行。

```shell
$ webpack
```

#### --config

如果将`webpack.config.js`重命名为 `webpack.dev.config.js`，则直接执行默认的webpack命令则会找不到相应的配置文件，需要借助于Webpack的`--config`选项来指定配置文件

如：

```shell
$webpack --config webpack.dev.config.js
```

### scripts 指令：

#### 配置 dev 本地命令

通过在 `package.json` 项目依赖配置文件中的 `scripts` 属性中配置本地开发服务指令。如：

```javascript
"scripts": {
    "dev": "webpack serve"
}
```

启动本地服务，它会以 `development` 的形式启动本地开发服务器并随着 `devServer` 参数项里配置热更新。

注：**它会把构建输出的文件放入在内存中以便于热更新**。

#### 配置 build 构建命令

注：**它会把构建输出的文件放入在物理磁盘中**。

`build`: 属于打包发布的构建命令，主要有以下几种形式：

##### `--config` 参数

- **以 `webpack.config.js` 的配置项为主**：

```shell
"scripts": {
    "build" : "webpack --config webpack.config.js" ## 或者其他 Webpack 的启动指令。
}
```

配置好之后，就可以在 `cmd`  窗口输入 `npm run build ` 指令来执行相应的 Shell 指令操作。

它会首先寻找当前 `package.json` 文件目录下的 `node_modules` 目录下的 `webpack` 包执行并打包。

##### `--mode` 参数

- --mode 参数用来指定 webpack 的运行模式。
  - `development` ：开发模式
  - `production`：生产模式（代码压缩、性能优化）

注：它会首先寻找 `webpack.config.js` 的配置项，同时**`--mode` 参数项会覆盖 `webpack.config.js` 的 `mode` 属性。**

```shell
"scripts": {
    "build" : "webpack --mode production" ## 生产环境打包
}
```

### npx 指令：

这种方式不需要编写 `webpack.config.js` 文件，而是直接通过 `webpack` 指令指导它编译某个入口文件即可。

它会使用默认的配置项来进行打包。

如：

```shell
$npx webpack index.js
```

直接编译 `index.js` 文件，并**默认输出到当前目录的 `dist` 目录下，默认输出文件名为 `main.js`**

`npx` 参数：

作用：如果加了 `npx` 参数，表示是从当前目录查找 `node-modules` 目录下的 `webpack` 包并执行。

不加 `npx` 参数，则默认寻找全局安装的 Webpack 包执行。

- 注意：这种方式必须要在 index.js 文件所在的目录才可以执行。

## Webpack 常用功能

#### 默认功能

Webpack 的默认功能：解析、压缩、打包并输出 `.js`、`.json` 文件。

#### 输出结果

当使用 `webpack ` 指令打包项目之后，会输出以下结果。如图：

![](Webpack-media/Webpack 输出结果详解.png)

- **Hash** : 每次Webpack 编译打包之后，都会为当前编译的过程产生一个 Hash值，相当于 id 标识。

- **Version**：本地编译打包使用的 Webpack 版本号。

- **Time**：本地编译打包过程总耗时。

- **Built at** ： 本次编译打包过程的开始时间

- 主入口文件信息：

  - **Asset** ： 打包输出的文件名。【main.js】

  - **Size** ： 打包输出的文件大小。【1.28KB】

  - **Chunks**：打包输出的文件 id 标识。从0 开始。【0】

  - **Chunk Names**：`entry` 属性的 `main` 属性名。

    - `entry `   简化前配置是：

    ```javascript
    entry : {
        main : './xxx/xx.js'
    }
    ```

    

- Entrypoint ： 整个编译打包过程的入口文件，以及对应属性【main】。

- 本次打包所依赖的 JS 模块项列表。

#### 查看编译进度

 如果在编译的同时，想要查看编译的，打包的模块之类的，输入以下加入参数的指令：

```shell
$ webpack --progress --display-modules --display-reasons --colors
```

参数理解：

`--progress` ： 提示编译进度。

`--display` ： 显示，后接要显示的文件或者某种事物。

`-modules` ：打包的模块列表详细。

`-reasons` ：编译进度。

`--colors` ：指定显示的编译结果文字颜色高亮。

示例：

![](Webpack-media/webpack 输出详解.png)



#### 查看版本

查看全局安装的 Webpack：

```shell
$ webpack -v
```

查看本地安装的 Webpack：

```shell
$ npx webpack -v
```

安装最新体验版本【不稳定，无法用于生产环境】：

```shell
$ npm install webpack@beta
npm install webpack/webpack#<tagname/branchname>
```

## webpack.config.js 配置文件

Webpack 在执行的时候，除了在命令行输入参数，还可以通过指定的配置文件来执行。默认情况下会搜索当前目录的`webpack.config.js` 文件，这个文件是一个 Node.js 模块，返回一个 JSON 形式的配置信息对象，或者通过**`--config`** 选项来指定配置文件。	

`webpack.config.js` 是 整个Webpack 项目的配置文件，用于指导Webpack在运行时，从哪开始解析依赖，并将依赖整个输出到哪等等步骤。

同时，webpack.config.js 可视为是一个对外输出的模块文件，所有一切的配置选项都由 `module.exports` 对象来存储并对外输出。

相关配置如：

### `entry` 

表示：**打包的入口文件**。

> 入口文件其实也就是**主模块**。主模块中引用了其他子模块。

详解：`entry` 的值可以是一个 String 类型的文件路径字符串，也可以是 array 数组，还可以是一个 JSON 对象。

#### 语法

##### string [单入口]

用法：`entry : {entryChunkName : string}`

```javascript
module.exports = {
    entry : './src/index.js'
}
```

单个入口语法是以下的简写：

```javascript
module.exports = {
    entry : {
        main : './src/index.js'
    }
}
```

注意：若 `output` 为 `[name].js` ，则 chunk 输出的默认名为 `main.js`。

> 打包形成一个 chunk，输出一个 bundle 文件。

##### array [多入口]

用法：`entry: {[entryChunkName : Array]}`

作用：**将多个 `.js`  入口文件统一打包给第一个 `.js`  入口文件中。**

注：在想要有多个主模块一起注入，却想要将它们的依赖都导入到一个 chunk 中时，`array`  方式很有用。

> 多个模块形成一个 chunk，输出一个 bundle 文件。

示例：

```javascript
module.exports = {
    entry : ['./src/index.js','./src/index1.js','./src/index2.js']
}
```

缺点：缺少扩展性。

> **“可扩展的 webpack 配置”** 是指：可重用并且可以与其他配置组合使用。这是一种流行的技术，用于将关注点(concern)从环境(environment)、构建目标(build target)、运行时(runtime)中分离。然后使用专门的工具（如 [webpack-merge](https://github.com/survivejs/webpack-merge)）将它们合并。

##### JSON [多入口]

描述：这种情况适用于多页面时的编译。

用法：`entry: {<entryChunkName>: [string|Array<string>]}`

此用法会创建多个主入口，并且多个主入口之间的彼此分类的依赖图。例如 `pageOne` 一套依赖，`pageTwo` 一套依赖，它们之间并不相关，可互相重用。

> 形成多个 chunk，输出多个 bundle 文件，chunk 的名称为 key 键。

示例：

```javascript
const config = {
  entry: {
    pageOne: './src/pageOne/index.js',
    pageTwo: './src/pageTwo/index.js',
    pageThree: './src/pageThree/index.js'
  }
}

modules.exports = config
```

以上配置中，会告知 Webpack 需要 3  个独立分离的模块依赖图。

为什么使用？：在多页应用中，每当页面跳转时，服务器会为你获取一个新的 HTML 文档。页面重新加载为新 HTML 文档，并且资源被重新下载。这就给了我们很多的机会去做其他事。【也就是说，每个 HTML 文档只使用一个入口起点。】

使用 `CommonsChunkPlugin` 为每个页面间的应用程序共享代码创建 bundle。由于入口起点增多，多页应用能够复用入口起点之间的大量代码/模块，从而可以极大地从这些技术中受益。

##### 特殊用法

需求：多个入口文件，一个入口文件中有多个依赖注入，其他的只有自己。

```javascript
module.exports = {
    entry : {
        index : ['./src/index.js','./src/count.js'], // count.js 的内容会注入到 index.js 文件中
        add : './src/add.js'
    }
}
```

#### 综合示例

index.js :

**注：Webpack 是基于 Node.js 的，而 Node.js 的模块化语法是基于 CommonJS 规范的，所以 Webpack 可以识别 `require()` 形式的模块化引入方式。**

```javascript
require('./model')
require('path')
```

model.js:

```javascript
module.exports = {
    create(){
        let dom  = [].join['abfai','sdgjoisg','rkotp']
        let div = document.createElement('div')
        div.innerHTML - dom
        document.body.appendChild(div)
    }
}
```

`webpack.config.js` :

```javascript
const path = require('path')

module.exports  = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : 'main.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist')//打包的输出位置
    }
}
```

打包结果：

![](Webpack-media/webpack 输出详解.png)



### `output`

表示：告知 Webpack 在哪里输出打包后的集成文件 bundles ，以及如何命名这些 bundles 文件。

默认值为 `./dist` 。

此属性有以下子属性：

#### `filename` 

描述：指定输出打包的文件名。

当有多个入口、代码拆分或各种插件（plugin）创建多个 bundle 时，这时候不同的 bundle 就需要对应不同的输出文件名，这时候就得通过 Webpack 为 `filename` 属性提供的 **占位符** 语法来赋予每个 bundle 一个唯一的名称。以下占位符都是在编译过程中动态生成的字符串，可以使用这些字符串来动态指定 bundle 的文件名或者目录。

- `[name]` ： 模块名称。

  - `[name]`  ： `filename` 属性的 `./src/index.js` 的 `index` 模块名称。可以使用此模块名称再次动态生成一个目录或者文件名连串。

  - 示例：

    ```javascript
    filename : '[name].css.js',//打包的输出文件名
        
    ## [name] : css
    # 最终结果：css.css.js
    ```

- `[id]` ： 模块内部标识符

  - 使用内部模块的 `id` 来命名输出文件名。
  - 示例：

  ```javascript
  filename: "[id].bundle.js"
  ```

- `[hash]`：模块编译 hash值 ，默认长度为 20

  - 每次Webpack 编译输出文件的时候都会默认生成一串 Hash 值，可以使用 `[hash]` 来指向此 Hash 值，并使用此 Hash 值来动态命名输出文件名。
  - 可以使用 `[hash:16]`  来控制字符串长度
  - 示例：

  ```javascript
  filename : '[hash].css.js',//打包的输出文件名
  ```

  如图：![](Webpack-media/Hash命名.png)

- `[chunkhash]` : chunk 模块内容的 hash，默认长度为 20

  - 使用 `chunk` 模块内部内容的 Hash 值动态命名Webpack输出文件名。
  - 可以使用 `[chunkhash:16]` 来控制字符串长度
  - 示例：

  ```javascript
  filename : '[chunkhash].css.js',//打包的输出文件名
  ```

- `query`：模块的 query ，例如：文件名`?` 后面的字符串。

- 注意此选项被称为文件名，但是你还是可以使用像 `"js/[name]/bundle.js"` 这样的文件夹结构。

- 占位符之间可以相互配合使用。**注意：占位符只是 字符串。**

#### `path` 

描述：指定打包后的文件输出到哪个位置。

示例：

```javascript
const path = require('path')

module.exports  = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : 'main.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist')//打包的输出位置
    }
}
```

#### `publicPath`

描述：指定 HTML 文件中所有引入的 `.js`、`.css` 等资源的公共 **根路径** 前缀。即表示该从哪开始寻找 HTML 中引入的资源。

示例：

```javascript
const path = require('path')

module.exports  = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : 'main.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist'),//打包的输出位置
        publicPath : '/' // 从 / 根目录开始检索。 即 /build/js/index.js ...
    }
}
```

#### `chunkFilename`

作用：**指定非入口 chunk 文件的输出 bundle 文件名称**。

描述：通过 `import()`  、`optimization`方式引入的模块就是非入口 chunk，该 `chunkFilename`  就是配置 `import()`  引入的模块最后输出的名称。

> 在入口文件中 import 的模块都是整合到 入口文件的构建后 bundle 文件中。

由于 主 chunk [入口] 文件默认名称为 `main`，当有多个 chunk 输出时，则使用 从 `0...99` 开始的 `chunk ID`  来为 bundle 文件命名。

示例：

```javascript
const path = require('path')

module.exports  = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : 'main.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist'),//打包的输出位置
        publicPath : '/', // 从 / 根目录开始检索。 即 /build/js/index.js ...
        chunkFilename : 'js/[name]_chunk.js' // 指定 非入口 chunk 文件的输出文件名
    }
}
```

`index.js` ：

```javascript
...

import('./src/count.js')
.then(({ default : add})=> {
    console.log(add(1,2));
})
.catch((err)=> {
    console.log(err);
})

...
```

#### `library`

作用：**自定义某个单独打包输出的模块中向外暴露的全局变量名。**

例如：jQuery 的全局变量为 `$`，则可以将其自定义为 `$_chunk` 等自定义变量名。

描述：适用于  `dll`  单独打包场景。

#### `libraryTarget`

作用：**指定 `library`  属性自定义名称的全局变量添加到当前环境下某个对象的身上。**

例如：`browser`  环境可添加到 `window` 身上，`nodejs`  环境可添加到 `global` 身上。

示例：

```javascript
const path = require('path')

module.exports  = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : 'main.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist'),//打包的输出位置
        publicPath : '/', // 从 / 根目录开始检索。 即 /build/js/index.js ...
        chunkFilename : 'js/[name]_chunk.js', // 指定 非入口 chunk 文件的输出文件名
        library : '[name]', //指定模块的全局变量名
        libraryTarget : 'window' //指定该全局变量作为当前环境下某个对象的属性
    }
}
```

### `module`

表示 Webpack 所依赖的官方Loader 或 第三方Loader，用于处理 Webpack本身不能实现的功能来帮助其实现。

**Webpack 本身只能编译 JS 和 JSON 文件，当遇到其他类型的文件，不知道该怎么办时，就会来 `webpack.config.js` 配置中的  `module` 配置来寻找相应的 Loader 请求帮助。**

#### `module.rules` 

作用 ：Webpack 编译处理其他类型的文件时所使用的规则【Loader】。

`module.rules` 是一个 `[]` 数组容器，用于在Webpack 中指定多个 Loader，以及Loader 使用的场景。

```javascript
module : {
    rules : [{/*loader*/}]
}
```

##### `test`

作用：用于指定 Loader 使用的场景。

Webpack在读取编译某文件时会检测该文件的后缀名，当Webpack读取到以 `.xxx` 后缀名的文件时，则使用相应的 Loader 进行解析。 

**`test` 使用正则表达式来规定文件后缀名的匹配解析。**

如：

```javascript
module : {
    rules : [
        {
            test : /\.css$/ // 当读取到以  .css 为后缀名的 CSS 样式文件时。
            #or
            test : /\.(css|sass|less)$/ // 当读取到以 .css .sass ,less 为后缀名结尾的文件时。
        }
    ]
}
```

##### `use`

作用：规定某种场景下使用的 **多个 Loader**。

描述：当 Webpack 读取到某种文件是符合 `test` 属性规定的后缀名文件时，则会使用 `use`  属性指定的 多个 Loader 来共同解析。

注：若只需要一个 Loader，则 `use` 可以改为 `loader`。

如：

```javascript
module : {
    rules : [
        {
            test : /\.css$/,
            use : 'css-loader'
        }
    ]
}
```

当检测到 `.css` 结尾的文件符合 `test` 的规定后缀名时，则使用 `use` 指定的 `css-loader` 来解析此 `.css` 文件。

`use` 可以指定多个 `loader`，表示使用多个 `loader` 解析相应类型的文件。当 `use` 使用数组表示时，每个 Loader 对象则使用 `loader` 属性来表示具体的 Loader。同时每个具体的 Loader 对象会有相应的 `options` 属性来规定其 Loader 的参数属性。

**注意：它会从下到上进行执行 Loader。**

示例：

```javascript
module : {
    rules : [
        {
            test : /\.css$/,
            use : [
                { loader : 'css-loader'},
                { loader : 'style-loader' },
                { 
                    loader : "sass-loader",
                	options : {
                        modules : true
                    }
                }
            ]
        }
    ]
}
```

先执行 `sass-loader`   之后执行 `style-loader` ，最后执行 `css-loader`。

##### `loader`

作用：单个 `loader` 来对执行文件进行处理。

##### `exclude`

作用：排除指定目录下的文件不被处理。

示例：

```javascript
module : {
    rules : [
        {
            test : /\.css$/,
            exclude : /node_modules/ // node_modules 中的所有 css 文件都不被处理。
        }
    ]
}
```

##### `include`

作用：只检查 `include`  指定目录下的文件。

示例：

```javascript
module : {
    rules : [
        {
            test : /\.css$/,
            exclude : /node_modules/, // node_modules 中的所有 css 文件都不被处理。
            include : resolve(__dirname,'src') // 只检查、处理 src 目录下的 .css 文件
        }
    ]
}
```

##### `exforce`

作用：

- 取值 `pre`  ：优先执行
- 取值 `post` ：延后执行

- 默认中间执行，即按照书写顺序执行 `loader`。

示例：

```javascript
module : {
    rules : [
        {
            test : /\.css$/,
            exclude : /node_modules/, // node_modules 中的所有 css 文件都不被处理。
            include : resolve(__dirname,'src'), // 只检查、处理 src 目录下的 .css 文件
            loader : 'css-loader'
            exforce : 'pre' // 优先执行 css-loader 处理 .css 文件。
        }
    ]
}
```



### `plugins`

插件（plugins）用于执行范围更广的任务。插件的范围包括，从打包优化、压缩一直到重新定义环境中的变量等。

> 用于完成一些 Loader 不能完成的任务。

### `mode`

Webpack 采用 **mode 模块化的开发模式**，并提供了 module 配置选项，用以配置相应模式的配置优化。

表示：**前端项目的运行模式**。

- **development 开发模式**【满足开发需求，不上线、发布等】
  - 描述：会将 `process.env.NODE_ENV` 的值设为 `development`。
    - 默认启用 `NamedChunksPlugin` 和 `NamedModulesPlugin` 插件。
- **production 生产模式**【上线、压缩、打包、发布等】 
  - 描述：会将 `process.env.NODE_ENV` 的值设为 `production`。
    - 默认启用 `FlagDependencyUsagePlugin`, `FlagIncludedChunksPlugin`, `ModuleConcatenationPlugin`, `NoEmitOnErrorsPlugin`, `OccurrenceOrderPlugin`, `SideEffectsFlagPlugin` 和 `UglifyJsPlugin` 插件
- 最大的区别：**`production `生产环境会压缩文件，`development` 开发环境不会压缩文件。**

示例：

```javascript
// webpack.development.config.js
module.exports = {
  mode: 'development',
  //默认启用以下插件：    
  plugins: [
    new webpack.NamedModulesPlugin(),
    new webpack.DefinePlugin({ "process.env.NODE_ENV": JSON.stringify("development") }),
  ]
}
```

```javascript
//webpack.production.config.js
module.exports = {
    mode : production,
    //默认启动以下插件：
    plugins: [
    	new UglifyJsPlugin(/* ... */),
   	 	new webpack.DefinePlugin({"process.env.NODE_ENV":JSON.stringify("production") }),
   	 	new webpack.optimize.ModuleConcatenationPlugin(),
    	new webpack.NoEmitOnErrorsPlugin()
   ]
}
```

也可以使用 `webpack-cli` 脚手架通过 `--mode` 参数指令来规定该项目的编译模式。

```shell
$ webpack --mode = production
```

表示该项目以 **production 生产模式** 来编译。

### `resolve`

作用：用于指定解析 `import`  引入模块的规则。

#### 属性

##### `alias`

作用：配置解析模块路径别名。

描述：在项目中若 `.js`、`.css`  等静态资源的目录层级很深时，为避免检索麻烦，可以将这些静态资源的目录统一分配给一个全局变量，用于 `import` 时直接使用表示该静态资源的全局路径，而不用一层层的查找。

示例：

```javascript
resolve : {
    alias : {
        $css : resolve(__dirname,'src/css') 
    }
}
```

index.js

```javascript
import '$css/index.css'
```

>  $css 就代表了 `src/css` 目录。

##### `extensions`

作用：配置省略的文件后缀名。

描述：在 `import` 引入 `.js`、`.css`  文件时，通常可以省略后缀名引入，`extensions` 可以设定省略更多的文件后缀名。

示例：

```javascript
resolve : {
    alias : {
        $css : resolve(__dirname,'src/css'),
        $js : resolve(__dirname,'src/js') 
    },
    extensions : ['.js','.json','.css']
}
```

index.js :

```javascript
import '$css/index';
import $ from '$js/jquery';
```

##### `module`

作用：告诉 Webpack 解析模块的直接目录路径。

描述：一般情况下，项目的引入模块都是在 `node_modules`  目录下，为避免层级过深，导致检索麻烦，可以直接将 `node_modules` 的目录直接分配给 Webpack，让其不需查找，直接去该目录下解析。

示例：

```javascript
resolve : {
    alias : {
        $css : resolve(__dirname,'src/css'),
        $js : resolve(__dirname,'src/js') 
    },
    extensions : ['.js','.json','.css'],
    module : [resolve(__dirname,'../../node_modules'),'node_modules']
}
```



## Loader

### 描述

**Webpack 只认识 JavaScript 以及 JSON 文件，如果想让 Webpack 处理其他类型的文件，例如 CSS 、图片文件等，并将其转化为有效的模块，则需要通过 各种类型的官方或第三方 Loader 插件来实现。**

Loader 也叫加载程序，就像Node.js  的第三方模块一样，它就像是 Gulp 的 `task（任务）`一样，用于专门负责某种功能的实现。**Loader 就像是一种解决方案，专门针对于 Webpack 不能解决的问题的解决方案。**

同时，Loader 允许在 JavaScript 文件中使用 `import` 的语法引入其他不同类型的文件，例如 图片，CSS 文件。

就像这样：

```javascript
import avarter from './dist/avarter.jpg'
import style from './dist/style.css'
```

这是因为 `Webpack`只能编译以 `CommonJS` 规范或 ES6 Module 规范形式的文件，通过 `require()` 或 `import` 引入其他不同类型的文件，再像编译 JS  模块一样，编译 CSS、图片模块。

Loader 是指示 Webpack 在遇到某个文件时，该如何处理，所以 这需要编写对应配置在 `webpack.config.js` 中。

Loader 是Webpack 官方推出的用于解决除了 `.js`  类型之外的文件处理，可借助第三方loader来实现更多功能。

### file-loader

作用：帮助 Webpack 编译打包除了 `.js` 以外的其他类型文件。

默认情况下，`file-loader` 会将文件内容的哈希值作为打包后的文件名，并返回相对于入口文件的 URL 字符串。

#### **常用参数**

以下参数都是放置在 `options` 参数内的。

`name` ：打包生成的文件名。

`outputPath`： 打包的文件输出路径。

`publicPath`：指定打包文件的公共输出路径。【个别类型文件会输出到公共目录下的子目录中】。

​	注意：`publicPath` 的值会随着文件名一同返回给 编译出 的 `bundle.js` 中。

`emitFile` ： 取值 true / false 。默认 true。

- true : `file-loeader` 会返回相对于入口文件的 URL 字符串，且**会**生成文件。
- false : `file-leader` 会返回相对于入口文件的 URL 字符串，但**不会**生成文件

#### **占位符**

占位符通常用于动态设定输出文件的路径，文件名等等情况。

`[name]` ： 输出文件的源文件名。【不会使用默认的 md5 哈希值加密文件名】。

`[ext]` ：输出文件的源扩展名。【相对于 `test` 的正则字符匹配到的文件类型】。

`[path]`   : 源文件相对于 `webpack.config.js` 的路径 字符串。如果使用此占位符，会输出一个相应的目录。

`[folder]` :  源文件所处的文件目录。

`[emoji]` ： 随机生成一个表情符号表现形式、

`[emoji:<length>]` ： 随机生成指定 `<length>` 数量的表情符号。

`[hash]` ：当前编译过程产生的 hash 值【相当于 id 】。

`[contenthash] ` ：输出文件内容的  hash 值。

- `[<hashType>:hash:<digestType>:<length>]` ：自定义 输出文件内容的 hash 值
  - `digestType` ： hash 方法应使用的编码。 
    - 有效值包括：`base26，base32，base36，base49，base52，base58，base62，base64` 和 `hex`。
  - `hashType` : hash 方法应使用的算法类型。
    - 有效指包括 ： `md5` 、`sha1`、`sha256` 和 `sha512`。
  - `length` : 自定义 hash 值 字符串的长度。

#### 示例

webpack.config.js:

```javascript
const path = require('path')

module.exports = {
    entry : './src/index.js', // 入口文件，入口文件中引用了其他子模块的组成。
    mode : 'development',//开发模式
    output : {//打包的文件输出位置。
        filename : './bundle.js',//打包的输出文件名
        path : path.resolve(__dirname,'dist')//打包的输出位置
    },
    module : {// Loader 插件
        rules : [
            {
                test : /\.(png|jpg|gif)$/, //当遇到 .png 文件时，使用 file-loader 来编译打包
                use : {
                    loader : 'file-loader',
                    options : {
                        name : '[name][emoji][md5:hash:base64:10].[ext]', //指定输出的文件名
                        publicPath : '[path].[ext]',//指定输出文件的公共目录
                        context : 'images/',//指定输出文件的上下文内容。
                        outputPath : (url , resourcePath, context)=> {//指定输出文件的具体目录
                            //url ： 输出的文件名。
                            //resourcePath : 源文件名。
                            //context：当前 options 的 context 属性内容【文件上下文】
                            if (/logo\.png/.test(resourcePath)) {
                                return `other_output_path/${url}`; //如果原文件名是 logo.png 则以 other_output_path 作为文件的输出目录
                            }
              
                            if (/images/.test(context)) {// 如果 文件上下文【目录】内容为 images/ 则以 image_output_path 作为文件的输出目录
                                return `image_output_path/${url}`;
                            }
              
                            return `images/${url}`; //否则以 images 作为文件的输出目录
                        }
                    }
                }
            }
        ]
    }
}
```

index.js :

```javascript
var logo = require('./logo.png')
//logo : 3fe0a604cf4b278f5e13080b550defe8.png 加密后的文件名，会返回给 logo 引用变量

var img = new Image()
img.src = logo
var dom = document.querySelector('#root')
dom.appendChild(img)
```

### url-loader 

`url-loader` 与 `file-loader` 的配置很类似，也是用于处理文件输出的。

#### 区别

作用：**该 loader 专门针对有 `src`、`href`  等链接的资源进行打包。**

描述：**`url-loader`  规定当图片文件的大小小于指定 Size kb 时，则将图片文件转换为 `base64` 编码字符串值，并引入到 src 属性中，而其他大于指定 Size kb 大小的文件则是直接打包输出，并一起最终打包加载到 `build.js`  文件中。**

好处：

- 如果打包的图片文件非常小，只有 几 KB  左右，就没必要单独为其生成一个 `img` 文件，这样就能减少一次 HTTP 请求。

隐患：

- 如果打包的图片文件非常大，那么在将图片文件转换为 `base64` 编码值，并引入 `bundle.js` 的时候，`bundle.js ` 文件会非常大，浏览器加载的速度也会变慢
  - 故，小图片文件，考虑转换为 `base64`  编码值，大图片文件，则直接打包成文件，是最好的处理。

#### 属性

###### `limit` : 

- `<length>` : 指定 n kb 大小。规定小于 n 大小的图片文件，以 `base64`  的形式编码。否则打包输出为 `img` 文件。

`fallback` : 

- 规定当文件大小**大于** `limit` 的字节限制时采用的备用 Loader。此备用 Loader 拥有 `url-loader` 的相同配置项。 

`mimetype ` ： 设置文件要转换的 MimeType 类型。如果没有指定，则使用文件扩展名指示的类型。

`name`  ：重命名文件。

- `[hash:10]` ： 由该文件的 hash 哈希值前10 位作为文件的名称。
- `[ext]` ：取文件原后缀名

`outputpath`  ：打包文件输出位置。

`context` ： 要处理的打包文件内容。 通常为 `images`。

`esModule` ：取值 true / false。 

- true ：`url-loader`  以 `es6` 模块化的语法引入打包输出文件【默认】
- false：`url-loader`  以 `commonjs`  模块化的语法引入打包输出文件。

示例：

```javascript
const path  = require('path')

module.exports = {
    mode : 'development',
    entry : './src/index.js',
    output : {
        filename : './bundle.js',
        path : path.resolve(__dirname,'dist')
    },
    module : {
        rules : [
            {
                test : /\.(jpg|png|gif)/,
                use : {
                    loader : 'url-loader',
                    options : {
                        name : '[name].[ext]',
                        outputPath : 'images/',
                        context : 'images',
                        limit : 204800,// 大于 200KB 的图片再生成文件，否则以 base64 的值，返回给 bundle.js 使用。
                        fallback : require.resolve('file-loader'), // 当文件大于 200 KB 则使用 file-loader 来处理。
                        mimetype : 'image/png' //设置文件的 MIME 类型
                    }
                }
            }

        ]
    }
}
```

### html-loader

描述：由于 `url-loader`  不会处理 HTML  中的 `img`  标签，所以需要额外一个 loader，来负责处理这个问题，即 `html-loader` 。

作用：用于处理 HTML  中的 `image`  图片。（负责引入 `img`  图片，从而能被 `url-loader`  处理）

##### 配置

```javascript
{
    test : /(\.html)$/,
    loader : 'html-loader'
}
```

##### 兼容问题

由于 `url-loader` 默认使用 es6 模块化的语法来引入/解析图片文件，而 `html-loader`  使用的是 `commonjs`  模块化语法，故为了双方的兼容性，需要 `url-loader`  使用 `esModule : false`  属性来关闭 es6 模块化语法，从而使用 `commonjs`  语法，以此达到双方兼容。

##### 示例

```javascript
const {resolve} = require('path');
const  HtmlWebpackPlugin = require('html-webpack-plugin');
module.exports = {
    entry : './index.js',
    output : {
        filename : 'built.js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            {   //打包 css 文件
                test : /\.css$/,
                use : ['style-loader','css-loader']
            },
            {
                //打包图片文件
                test : /\.(jpg|png|gif)$/,
                loader : 'url-loader',
                options : {
                    //小于 100 kb 的图片文件使用 base64 编码值处理，不输出为文件
                    limit : 100 * 1024
                }
            },
            {
                //专门解析 HTML 中的 img 图片引用问题。协助 url-loader 完成图片文件处理。
                test : /\.html$/,
                loader: 'html-loader'
            }
        ]
    },
    plugins : [
        new HtmlWebpackPlugin({
            template : './index.html'
        })
    ],
    mode : 'development'
}
```

> 注：当遇到引用了多个重复文件时，Webpack 只会打包输出一个文件。

### CSS 文件打包

当遇到 `import` CSS 文件的时候，可以通过以下常用 Loader 相互配合来帮助 Webpack 打包 CSS  文件。

#### css-loader

作用：将 CSS 文件变成 CommonJS 模块加载到 js 中，里面是样式字符串。

描述：当入口文件 通过 `import` 引入了 CSS 文件时，会寻找引入的 CSS 文件的构建关系，最终合并成一段 CSS 内容，返回给 编译出的 `bundle.js` 中使用。

如：

index.js :

```javascript
import './index.css'
```

`css-loader` 首先会寻找 `index.css` 中是否有 `@import` 引入关系的CSS 文件，如果有则将引入的 CSS 文件共同组成一个CSS内容，否则只以当前 `index.css` 的内容进行返回。

#### style-loader

作用：在页面中生成一个 `style` 标签，并将 `css-loader` 在 `build.js`  中生成的一段 CSS 内容，加载到生成的此 `style` 标签中给浏览器解析。

如：

```html
<style type='text/css'>
    .dom {
        width: 200px;
        height: 200px;
    }
</style>
```

### 打包其他资源

除了 `js css html  less scss ` 等之外的资源都是其他资源，而想要统一对其他资源进行处理，可使用到 `file-loader`  插件，以及 `exclude`  属性。

`exclude`  ：处理除了给定值之外的文件。

示例：

```javascript
const {resolve} = require('path');

module.exports = {
    entry : './index.js',
    output : {
        filename : 'build.js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            {
                test : /\.css$/,
                use : ['style-loader','css-loader']
            },
            {
                exclude : /\.(css|js|html|less)/,
                loader : 'file-loader',
                options : {
                    name : '[hash:10].[ext]'
                }
            }
        ]
    },
    mode : 'development'
}
```

注意：当 rules 加载的 loader 规则有多个时，采用的是**从右到左的顺序**进行加载并使用。且上一个 loader 的处理结果会通过流传递给下一个 loader 处理。最后，loader 会把处理的结果合并到 `/dist/index.js` 输出的脚本文件中。

### CSS 兼容性处理

对于CSS 样式来说，由于浏览器内核版本不统一，导致了一个页面中 的 CSS 样式在不同浏览器可能会呈现出不同的效果，或者干脆不呈现，故需每次都要针对每个浏览器对 CSS 进行兼容性处理。为此，Webpack 提出了 `postcss-loader`  组件，用来解决这一问题。

#### postcss-loader

作用：配合 `postcss-preset-env`  插件，对项目中的 CSS 样式进行兼容性处理，会改写 CSS 文件，使其内容能够根据配置兼容大部分浏览器。

这样就不需要开发人员去写兼容性样式了。

##### 基本配置

```javascript
{
    test : /.css$/,
    //CSS 兼容性处理组件
    loader : 'postcss-loader',
    options : {
       postcssOptions : {
           plugins : [
               //加载 postcss-preset-env 插件
               ['postcss-preset-env']
           ]
       }
    }
}
```

##### postcss-preset-env 插件

作用：帮 `postcss` 找到 `package.json` 中 `browserslist`  属性中的配置，通过配置加载指定的 CSS 兼容性样式。

##### browserslist 配置

为 `postcss-loader`  配置 CSS 兼容性规则，分为 开发环境 和 生产环境，根据不同环境设定不同的 CSS 兼容性样式。

###### 基本配置

```javascript
//注：此处的 development 和 production 与 webpack.config.js 中的 mode 无关。
"browserslist" : {
    //开发环境
    "development" : [
        "last 1 chrome version", // 兼容最近 1 个版本的 chrome 浏览器
        "last 1 firefox version",	// 兼容最近 1 个版本的 firefox 浏览器
        "last 1 safari version" // 兼容最近 1 个版本的 safari 浏览器
    ],
    //生产环境
    "production" : [
        ">0.2%", // 兼容市场上 >99.8% 的浏览器
        "not dead", // 不兼容已废弃的浏览器
		"not op_mini all" // 不兼容 Opera Mini 浏览器
    ]
}
```

注：**`postcss-loader` 默认加载 `production`  生产环境的配置**。

若想要将环境设置为 `development` 开发环境，则需要 Node.js 进程的环境变量设定为开发环境。如：

> **process.env.NODE_ENV = 'development';**

这样 ，`postcss-loader`  才会加载 `development` 开发环境的 配置，从而设定 对应的 CSS 样式。

##### 示例

未执行兼容处理 `main.css` ：

```css
div {
    width: 100px;
    height: 100px;
    display: flex;
    backface-visibility: visible;
}
```

执行兼容处理 `mian.css` ：

```css
div {
    width: 100px;
    height: 100px;
    display: -webkit-flex;
    display: flex;
    -webkit-backface-visibility: visible;
            backface-visibility: visible;
}

```

> 自动加入兼容性前缀。

`webpack.config.js` ：

```javascript
const {resolve} = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');

//使用 development 开发环境配置
//process.env.NODE_ENV = 'development';

module.exports = {
    entry : './src/index.js',
    output : {
        filename : 'built.js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            {
                test : /.css$/,
                use : [MiniCssExtractPlugin.loader,'css-loader']
            },
            {
                test : /.css$/,
                //CSS 兼容性处理组件
                loader : 'postcss-loader',
                options : {
                    postcssOptions : {
                        plugins : [
                            ['postcss-preset-env']
                        ]
                    }
                }
            }
        ]
    },
    plugins : [
        //将 build.js 中的 CSS 内容提取到一个单独的文件
        new MiniCssExtractPlugin({
            filename : './main.css'
        }),
        new HtmlWebpackPlugin({
            template : './src/index.html'
        })
    ],
    mode : 'development'
}
```

### JS 语法检查

对于每个要上线的 JavaScript 项目来说，每个 `.js`  文件的语法检查可以使用到著名的 `eslint`  组件来完成。

#### eslint-webpack-plugin

此插件是 Webpack 专门用于检查 JavaScript 的语法问题，并提出来修复。

由 `eslint` 、`eslint-webpack-plugin`  组成，其中 `eslint`  的版本要大于 7.0。

> 由此插件之前的 `eslint-loader`  在2020年已被废弃。

注：`eslint`  只会检查自己写的源代码，第三方库是不会检查的，同时它仅会在被检查的 `.js ` 文件内修复，并不会输出到其他目录。

###### 基本配置

```javascript
plugins : [
    new EslintWebpackPlugin({
        context : './src/', //要检查的 JavaScript 文件所在的目录
        extensions : 'js', //要检查的文件后缀名
        exclude : 'node_modules', // 忽略检查的文件/目录
        fix : true, //是否自动修复 eslint 报错的 JavaScript 语法错误
        emitError : false, //是否输出 eslint 找出的 JavaScript 语法错误
        emitWarning : false // 是否输出 eslint 对于 被检查的 JavaScript文件 的警告
    })
]
```
##### 示例

安装所有依赖：

```javascript
npm install eslint eslint-webpack-plugin -D
```

`webpack.config.js` ：

```javascript
const {resolve} = require('path');
const EslintWebpackPlugin = require('eslint-webpack-plugin');

module.exports = {
    entry : './src/index.js',
    output : {
        filename : 'built.js',
        path : resolve(__dirname,"build")
    },
    plugins : [
        new EslintWebpackPlugin({
            context : './src/', //要检查的 JavaScript 文件所在的目录
            extensions : 'js', //要检查的文件后缀名
            exclude : 'node_modules', // 忽略检查的文件/目录
            fix : true, //是否自动修复 eslint 报错的 JavaScript 语法错误
            emitError : false, //是否输出 eslint 找出的 JavaScript 语法错误
            emitWarning : false // 是否输出 eslint 对于 被检查的 JavaScript文件 的警告
        })
    ],
    mode : 'development'
}

```

`eslint` 检查出 JavaScript 语法错误：

![](webpack-media/eslint 语法报错.png)

### JS 兼容性处理

JavaScript 由于浏览器版本的不同功能，应用的 JavaScript 规范也不同，需要针对不同浏览器进行兼容性处理。

采用到的组件为 `babel`。

#### babel-loader

作用：用于处理 JavaScript 在不同版本浏览器上的兼容性处理，使得 JavaScript 代码更具移植性。

它由 `babel-loader`、`@babel/core`  组成。 `@babel/core` 是 babel 的核心库。

##### 基本兼容性处理  `@babel/preset-env`

即只处理一些基本的 ES6 以上的语法，如 let、const、匿名函数等，对于 Promise，[...,*]，等高级语法则无法转换。

使用到的组件为 `@babel/preset-env`。

###### 基本配置

```javascript
{
    test : /\.js$/,
    loader : 'babel-loader',
    exclude : /node_modules/, // 不转换 node_modules 目录下的 .js 文件
    options : {
        //预设：指定 babel 使用何种程度的兼容性处理。
        presets : {
            ['@babel/preset-env']
        }
    }
}
```

##### 全部兼容性处理 `@babel/polyfill`

使用到的组件： **`@babel/polyfill`** 

可以处理全部 JavaScript 的语法兼容性，如 ES6,7,8,9... 等。

问题：会将全部兼容代码引入，最终导致转换后的 `.js`  文件体积过大。

##### 基本配置

只需在入口文件 `index.js`  引入 `@babel/polyfill` 即可。

```javascript
import '@babel/polyfill';
```

##### 按需处理 `core-js`

动态根据 JavaScript 代码中使用到的高级语法来作出动态兼容性处理，对于未使用到的语法，则不进行处理转换，达到**按需加载**的目的。

使用到的组件 ：`core-js`

> 注：core-js  和 @babel/polyfill 只能选一使用。

###### 基本配置

```javascript
{
    test : /\.js$/,
    loader : 'babel-loader',
    exclude : /node_modules/, // 不转换 node_modules 目录下的 .js 文件
    options : {
        //预设：指定 babel 使用何种程度的兼容性处理。
        presets : [ 
            [
                //基本兼容性处理
                '@babel/preset-env',
                {
                    //按需加载 兼容性处理
                    useBuiltIns : 'usage',
                    //指定 core-js 的版本
                    corejs : {
                        version : 3
                    },
                    //指定 core-js 将代码兼容性处理做到哪个版本的浏览器。
                    targets : {
                        chrome : '60', // 兼容 60 及以上版本的Chrome浏览器
                        firefox : '60', // 兼容 60 及以上版本的Firefox浏览器
                        safari : '10', // 兼容 60 及以上版本的Safari浏览器
                        ie : '7', // 兼容 7 及以上版本的IE浏览器
                        edge : '17'  // 兼容 17 及以上版本的Edge浏览器
                    }
                }
            ]
        ]
    }
}
```

#### 压缩 JS

Webpack 本身自带压缩 JavaScript 代码的功能，即**将 `mode`  设置为 `production`  生产模式**，Webpack 会启用 UglifyJSPlugin 插件来压缩 JavaScript 代码。

## Plugins 插件

Plugins 是 Webpack 出的一项重大功能，它与 Loader 很相似，也是通过借助第三方来实现 Webpack 原本不能实现的功能，但是 Plugins 比 Loader 应用范围更广，功能性更强。

基本情况下，Plugin 插件都是在 `webpack.config.js`  配置文件中的 `plugins`  属性定义初始化功能的。

**先 `require()` 引入下载好的 Plugin 插件，然后在 `plugins`  属性中通过 `new Plugin()`  的形式，传入对应配置参数，如此来初始化该 Plugin 插件**。

常用 Plugin 插件如下：

### 打包 HTML 资源

#### html-webpack-plugin

作用：用于打包 HTML 资源。默认会创建一个 空的 HTML 文件，并自动引入 webpack 打包输出的所有资源（JS/CSS）。

> 由于 `webpack-dev-server` 在启动的域名 `http://localhost:8080/` 浏览器上访问默认为一个目录，而 `index.html` 是在 `src` 目录下的，这意味着我们需要再点击一次 `src` 文件夹才会显示默认的 `index.html` 。而 `html-webpack-plugin` 插件就可以解决此问题，通过 `filename` 属性来规定输出的 `index.html` 在默认 / 根目录下，这样一打开 `localhost:8080` 域名后就会默认打开 index.html 页面。

注意点：

- `html-webpack-plugin` 插件会在生成的 `index.html` 文件中自动注入一个 `script` 脚本文件，该脚本文件来自于 `output` 属性指定的 `.js` 文件。
- 项目中 `src ` 磁盘的 `index.html` 文件与 `html-webpack-plugin` 插件生成的并不是同一个文件，一个在物理磁盘，一个在内存中。

##### 基本配置

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

modules.exports = {
    entry : './build.js',
    output : {
        filename : 'index.js',
        path : path.resolve(__dirname,'index.js')
    },
    plugins : [
        new HtmlWebpackPlugin({
            //复制 index.html 文件，并自动引入打包资源
            template : './src/index.html',
            filename: './index.html' //将 index.html 文件输出到根目录下
        })
    ]
}
```

**`template`  ： 要打包的 HTML 文件位置。**

> 若设置为 `new HtmlWebpackPlugin()` 空参则表示自动创建一个空的 HTMl 文件，同时将 `entry` 入口文件引用到该空 HTMl 中。

注：该插件不兼容高版本的 Node.js。

**`filename`：指定要输出的文件位置**

#### 压缩 html

添加配置项 `minify` ，即可实现 压缩 HTML 资源。

##### 基本配置

```javascript
plugis : [
    new HtmlWebpackPlugin({
        template : './src/index.html',
        minify : {
            //移除换行
            collapseWhitespace : true,
            //移除注释
            removeComments : true
        }
    })
]
```



### CSS 单独提取成文件

使用 `css-loader`  之后， 该 loader 会将 CSS 文件中的内容加载到 `build.js`  中，并由 `stlye-loader`  在HTML页面中创建 style 标签，并将样式加载进去，这样的操作会导致 `build.js`  文件过大，加载消耗较多内存。故可将 CSS文件的内容从 `build.js`  中提取出来，单独为一个文件，这样不仅缩小了 `build.js`  文件的大小，同时也方便统一管理 CSS 文件。

#### mini-css-extract-plugin

##### 属性

filename : 提取出的 CSS 文件输出位置

##### MiniCssExtractPlugin.loader

描述：此 loader 是该插件内部提供的一个 loader ，用于取代 `style-loader` 。

作用：取代 `style-loader`  ，将 `css-loader`  加载到 `build.js`  中的CSS 内容提取出来为一个单独的 CSS 文件。

##### 示例

```javascript
const {resolve} = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
    entry : './src/js/index.js',
    output : {
        filename : 'js/built.js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            {
                test : /\.css$/,
                use : [
                    //取代 style-loader ，将 css-loader 加载到 built.js 中的CSS内容单独提取到一个文件中。
                    MiniCssExtractPlugin.loader,
                    //将 css 文件中的内容加载到 build.js 中。
                    'css-loader'
                ]
            }
        ]
    },
    plugins : [
        //打包处理 HTML 文件
        new HtmlWebpackPlugin({
            template : './src/index.html'
        }),
        //将 css-loader 加载到 built.js 中的 css 内容提取到指定位置并单独作为文件。
        new MiniCssExtractPlugin({
            filename : './css/main.css'
        })
    ],
    mode : 'development'
}
```

### 压缩 CSS

采用到的插件为 `optimize-css-assets-webpack-plugin` 。

#### optimize-css-assets-webpack-plugin

作用：压缩 CSS 内容。

##### 基本配置

```javascript
plugin : [
    new OptimizeCssAssetsWebpackPlugin()
]
```

> 编写以上配置即可。

## devServer 热更新

由于 Webpack 在每次编写完源代码之后，都需要执行一次 `webpack`  指令，手动打包等工作，若在开发工作中，有频繁的测试任务，这无疑会加大工作量。故，Webpack 提出了 `devServer`  自动化的概念，即热更新。

### 描述

`devServer`  开发服务器，是 Webpack 提供的一个第三方服务工具包，用于在内存中开启一个虚拟服务器，专门用于帮助开发人员减轻工作量而设定。

它提供的工具包为 `webpack-dev-server`，通过在 `webpack.config.js` 配置文件中，配置好 `devServer`  的属性参数，即可实现自动为开发人员的项目自动编译、自动打开浏览器、自动刷新浏览器等操作，十分便利。

**它会实时监控 `index.js`  入口文件所在目录下的所有文件的变更，若按下 `Ctrl+S`  保存，则 `devServer`  就会更新一次。**

特点：**`devServer`  只会在内存中编译，不会有任何输出**。也就是不会将文件真实打包输出到 `build`  目录中，只是在内存中进行测试。

- 注：`webpack-dev-server` 会自动一个本地的 http 服务用于热更新开发，同时编译出的文件都会放置在内存中，且无法在物理磁盘上看到。

### 使用

下载、安装：

```javascript
npm install webpack-dev-server --save-dev
```

<span style="color:red">**注意：webpack-cli @4.0 以上无法兼容 `webpack-dev-server` ，故需要对 `webpack-cli`  进行降级到 @3.3.12 版本才能使用。**</span>

如下错误：

![](webpack-media/webpack-dev-server 常见错误.png)

#### 基本配置

以下配置编写在 `webpack.config.js`  文件中：

```javascript
devServer : {
    contentBase : resolve(__dirname,'build'),
    compress : true,
    port : 3000,
    open : true
}
```

##### 属性说明

- `contentBase`  ：项目构建路径，即 `build` 目录。
- `watchContentBase : true` ： 监视 `contentBase`  目录下的所有文件，一旦文件发生变化就会 `reload` 重新加载
- `watchOptions` : 
  - `ignored : /node_modules`  ：忽略监视的目录
- `compress` ：是否启动 `gzip` 压缩
- `port`  ： devServer 的端口号
- `open` ：是否自动打开浏览器
- `clientLogLevel : 'none'` ： 不要显示启动服务器日志信息
- `quiet : true`  ：只显示基本启动信息
- `overlay : true`  ：若出错了，不要全屏显示
- `proxy`  ：服务器代理配置，用于解决环境跨域问题

##### proxy 代理

由于浏览器的 `同源策略`  使得 服务器与浏览器之间存在跨域问题，为了解决跨域问题，提出了 `proxy` 代理机制。

描述：设定一个代理服务器，由于是代理服务器，所以与浏览器没有跨域问题，而服务器与服务器之间又没有跨域问题，所以**由 代理服务器接收来自浏览器的请求，再由代理服务器将请求转发给真实服务器，最终代理服务器将真实服务器的请求处理结果响应给浏览器**，以此完成会话，解决跨域问题。

###### 示例

```javascript
proxy : {
    'api' : {
        target : 'http://localhost:3000',
        pathRewrite : {
            '^api' : ''
        }
    }
}
```

###### 属性说明

- `</api>` :  监视 `proxy`  代理的请求路径，一旦 devServer 接收到由 `/api/xxx`  路径发送过来的请求，则执行对应的代理策略。
  - `target`  ：一旦 devServer 接收到 `/api/xxx` 的请求，则将此请求转发给 `target`  指定的服务器处理。
  - `pathRewrite`  ： 转发给 `target`  指定的服务器后，将路径重写为 `/xxx` ，即去掉 `/api`。

##### 执行

由于 `mode` 为 `development`  开发模式，所以需要使用 `npx`  指令来执行：

```javascript
npx webpack-dev-server
```

示例：

```javascript
const {resolve} = require('path');
const  HtmlWebpackPlugin = require('html-webpack-plugin');
module.exports = {
    entry : './src/index.js',
    output : {
        filename : './build/built.js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            {   //打包 css 文件
                test : /\.css$/,
                use : ['style-loader','css-loader']
            },
            {
                //打包图片文件
                test : /\.(jpg|png|gif)$/,
                loader : 'url-loader',
                options : {
                    //小于 100 kb 的图片文件使用 base64 编码值处理，不输出为文件
                    limit : 100 * 1024
                }
            },
            {
                test : /\.html$/,
                loader: 'html-loader'
            }
        ]
    },
    plugins : [
        new HtmlWebpackPlugin({
            template : './index.html'
        })
    ],
    //开发服务
    devServer : {
        contentBase : resolve(__dirname,'build'), // 项目构建路径
        compress : true, //是否启动 gzip 压缩
        port : 3000, // 虚拟服务的端口号
        open : true // 是否自动打开浏览器
    }
    mode : 'development'
}
```

运行如图：

![](webpack-media/webpack-dev-server.png)

# 性能优化 [开发环境]

主要需要做的：

- 优化打包构建速度
- 优化代码调试

## HMR 模块热替换

Webpack 提出的 `devServer`  热更新虽然帮助开发人员解决了许多工作上频繁无聊的重复工作，但是它也带来了性能问题。`devServer`  规定一旦项目中的任何一个文件更新，那么整个项目的所有文件都重新构建，这意味着项目的构建速度会大大下降，非常影响项目的性能。故，Webpack 随后又提出了 `HMR` 模块热替换 功能。

### 描述

全称 hot module replacement （模块热替换）。

作用：当项目中一个模块发生变化了，只会重新打包这一个模块，其他模块不动，极大地提升了构建速度。

### 开启

只需在 `devServer`  的配置项中添加 `hot : true`  配置项即可。如：

```javascript
devServer : {
    contentBase : resolve(__dirame,'build'),
    compress : true,
	port : 3000,
	open : true,
	hot : true // 开启 HMR 功能，同时重启 Webpack
}
```

### 使用

#### CSS 样式

默认可以使用 HMR 功能，只要开启了，就会实时监控每一个 `.css`  文件的变更，这是因为 `style-loader`  内部就实现了 `HMR`  功能。

#### js 文件

默认不能使用 HMR 功能，需要在 `index.js`  入口文件中添加支持 HMR 功能的 `.js` 代码。

```javascript
if(module.hot){
   module.hot.assept('<被监控的.js 文件>',function (){
		...更新处理
   })
}
```

`module.hot` ：一般为 false / undefined，若为 true ，则代表**开启了 HMR 功能**，则需要调用 `assept`  监控每一个 `.js`  文件，并在 监控文件作出变更后执行对应的回调函数处理，其他 `.js`  文件不变。

注意：**HMR 功能只能处理 非 `index.js` 入口文件的其他模块，一旦 `index.js`  入口文件发送变更，则项目中所有文件都会重新打包**。

#### HTML 文件

默认不能使用 `HMR`  功能。同时也会导致无法使用热更新的问题，需要修改 `entry`  入口，将 `html`  文件也引入。

```javascript
module.exports = {
    entry : ['./src/index.js','./src/index.html']
}
```

同时，**html 文件其实并不需要 HMR 功能**，因为在项目测试中一般只需要构建一个 HTML 文件即可。

## source-map 技术

### 简介

Source Map 就是**一个信息文件，里面存储着位置信息**。也就是说，Source Map 文件中存储着压缩混淆后的代码所对应的转换前的位置。有了它，报错的时候，**除错工具将直接显示原始代码，而不是转换后的代码**，能够极大的方便后期的调试。

它是一种 **从源代码到构建后代码映射** 的技术，即会映射源代码与构建后代码，并将其生成为一段 `base64` 字符 或 `.map`  映射文件。

作用：当构建后代码出错后，可以根据该技术生成的映射文件来追踪到源代码的错误，用于方便代码调试。

应用场景：

> 由于启动 webpack 服务之后运行在浏览器上的是存放在内存中的打包后文件，其内的代码位置与源代码的位置是不一样的。当源代码有错误信息提出时，在浏览器上却并不是对应一致的代码位置，这样就导致了调试困难，所以通过使用 `source-map` 指定映射输出文件与源代码文件之间的代码位置从而达到一个位置映射关系的功能，来方便开发人员调试代码。

### 使用

只需在 `webpack.config.js`  文件中添加 `devtool`  属性，并给定对应的配置值即可。

```javascript
devtool : 'source-map'
```

### 映射模式

映射模式主要分为 `内联` 和 `外联`  两种，同时根据这两种模式也分为不同的映射技术。

注：**内联模式构建速度更快**。

#### 内联模式

将源代码和构建后代码的映射内容转换为 `base64` 格式的字符串，并写入到 构建后代码 的文件中。

##### inline-source-map

将所有 `.js`  模块文件的 `base64`  格式的映射内容 **统一** 写到 构建后代码 `build.js`  文件中的末尾。

作用：提供 **错误代码准确信息  和  源代码的错误位置**。

##### eval-source-map

在构建后代码 `built.js`  文件中的每个 `eval()`  函数中，针对每个 `.js`  模块文件，在末尾都**单独**生成一个对应的 `source-map` ，其中 `sourceMappingUrl`  指向的就是 `base64` 格式的映射内容。 

作用：提供 **错误代码准确信息  和  源代码的错误位置**。

#### 外联模式

会生成一个 `.map`  文件，其中的内容为 源代码和构建后代码 的映射字符串。

##### source-map

作用：提供 **错误代码准确信息** 和 **源代码的错误位置**。**精确到代码具体列**。

##### hidden-source-map

作用：提供 **错误代码准确原因，没有错误代码位置，不能追踪源代码错误，只能提供构建后代码的错误位置，用于保护源代码。**

注：**只隐藏源代码，会提示构建后代码错误位置**。

##### nosources-source-map

作用：提供 **错误代码准确原因，没有错误代码位置，不能追踪源代码错误，只能提供构建后代码的错误位置，用于保护源代码。**

注：会将 **源代码、构建后代码 全部隐藏**。

##### cheap-source-map

作用：提供 **错误代码准确信息  和  源代码的错误位置**。

只能精确到行，即若错误代码与正确代码在一行，那么一行都会报错。

##### cheap-module-source-map

作用：提供 **错误代码准确信息  和  源代码的错误位置**。

只能精确到行，即若错误代码与正确代码在一行，那么一行都会报错。

注：会将 loader 的 `source-map`  也加入进来，用于调试全部。

### 解决方案

注：以上的 `source-map` 映射模式都可以根据各自的特点来互相组合，以达到最佳化的速度、调试等性能，更符合项目优化。

#### 开发环境

需要考虑的：速度快、调试更友好

速度： eval >  inline  > cheap > ...

调试：source-map > cheap-module-source-map  >  cheap-srouce-map

根据速度、调试方面的需求平衡，开发环境下  **`eval-source-map`**  映射模式是最好的，其次是 `eval-cheap-module-source-map`。

#### 生产环境

需要考虑的：源代码是否隐藏？调试是否友好？

注：内联模式会让代码文件体积更大，所以**在生产环境下不用内联模式**。

隐藏源代码：nosources-source-map 、hidden-source-map

根据安全、调试方面的需求，生产环境下 **`source-map`**  或者 **`cheap-module-source-map`**  是最好的。

# 性能优化 [生产环境]

主要需要做的：

- 优化打包构建速度
- 优化代码运行性能

## oneOf 配置

`oneOf` 是专门用于优化 `webpack.config.js` 中 `loader`  配置项加载机制的，它是一个**数组**，用于存放若干个类型的 `loader`。

作用：作用于一种类型的 `loader`， **让源文件只会选择符合对应类型的 `loader` 来打包输出，而不是每个 `loader` 都检查一遍**。

描述：在未使用 `oneOf` 之前，每个源文件都会经过每个 `loader` 的检查，查看该源文件的后缀名类型是否需要该 `loader` 来打包输出，这无疑会加大 Webpack 的工作量，而使用了 `oneOf`  之后，源文件只会选择其中之一来打包输出。例如 `index.css`  源文件，则只会选择 `test: /\.css$/`  的 `loader` 来加载打包输出，以此减轻Webpack的工作量，提高其性能。

注意：不能有两个 `loader`  处理同一类型的文件。

​	> 即 若有同类型的多个 `loader`，但是有执行顺序的要求，不能单独放在一起为对应类型的源文件工作，则可以将其一放置在 `oneOf`  之外，并设定 `enforce : 'pre'`  表示**优先执行**。  

示例：

```javascript
const { resolve } = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const EslintWebpackPlugin = require('eslint-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const OptimizeCssAssetsWebpackPlugin = require('optimize-css-assets-webpack-plugin');
module.exports = {
    entry: './src/index.js',
    output: {
        filename: 'built.js',
        path: resolve(__dirname, 'build')
    },
    module: {
        rules: [
            {
                //同一类型的 loader ，则可以根据其特性将优先执行的 loader 放置在 oneOf 外面，这样 .js 源文件就可以享受到两个 loader 的加载工作。 
                test : /\.js$/,
                loader : 'eslint-loader',
                enforce : 'pre', //优先执行
                options : {
                    ...
                }
            }, 
            {
                //oneOf：让源文件只匹配一个对应类型的 loader 加载并打包，而不需要所有 loader 检查。
                oneOf: [
                    //css 文件打包处理
                    //使用到的组件: css-loader mini-css-extract-plugin postcss-loader postcss-preset-env
                    {
                        test: /\.css$/,
                        use: [
                            //将 css-loader 输入到 built.js 中的内容单独提取成一个 CSS 文件。
                            MiniCssExtractPlugin.loader,
                            'css-loader', //将 css 文件的内容输入到 built.js 文件中给 index.html 加载
                            {
                                // css 兼容性处理，同时在 package.json 文件中设定 browserslist 配置项，设定每个浏览器的 CSS 兼容性处理范围
                                loader: 'postcss-loader',
                                options: {
                                    postcssOptions: {
                                        ident: 'postcss',
                                        plugins: ['postcss-preset-env']
                                    }
                                }
                            }
                        ],
                    },
                    //js 文件打包处理
                    {
                        //js 兼容性处理 babel-loader @babel/core @babel/preset-env @babel/polyfill core-js
                        test: /\.js$/,
                        loader: 'babel-loader',
                        exclude: /node_modules/,
                        options: {
                            //预设：指定兼容性处理的范围程度
                            presets: [
                                [
                                    '@babel/preset-env',
                                    {
                                        //按需加载兼容性处理
                                        useBuiltIns: 'usage',
                                        corejs: { version: 3 },
                                        targets: {
                                            //兼容 Chrome 浏览器 60 及以上版本....
                                            chrome: '60',
                                            firefox: '50',
                                            safari: '10'
                                        }
                                    }
                                ]
                            ]
                        }
                    },
                    //打包 图片 资源
                    {
                        test: /\.(jpg|png|gif)$/,
                        loader: 'url-loader',
                        options: {
                            limit: 8 * 1024,
                            outputPath: 'images',
                            esModule: false
                        }
                    },
                    //处理 html 中的图片资源，需要 html-loader 和 url-loader 配合，同时 esModule : false 关闭 url-loader 是 es6 语法，统一使用 CommonJS
                    {
                        test: /\.html$/,
                        loader: 'html-loader'
                    },
                    //处理其他文件
                    {
                        exclude: /\.(js|css|less|html|jpg|png|gif)/,
                        loader: 'file-loader',
                        options: {
                            outputPath: 'media'
                        }
                    }
                ]
            }
        ]
    },
    mode: 'production' //自动压缩 js 文件
}
```

## 缓存

缓存的作用是用于避免多次请求重复文件，减轻服务器压力，提升用户体验。

Webpack 的缓存功能分为两种：`babel 缓存`  和 `文件资源缓存`。

### babel 缓存

babel 缓存的用处：让源文件资源在第一次构建之后，就直接拿缓存的源文件，不需要重新构建，从而提高之后的打包构建速度。

通过添加配置项 `cacheDirectory : true`  即可，表示开启 `babel 缓存`。

示例：

```javascript
{
    test : /\.js$/,
    loader : 'babel-loader',
	exclude : /node_modules/,
	options : {
        presets : [
            [
                '@babel/preset-env',
                {
                    useBuiltIns : 'usage',
                    corejs : {
                        version : 3
                    },
                    targets : {
                        chrome : '60',
                        firefox : '60',
                        safari : '10'
                    }
                }
            ]
        ]
    },
    cacheDirectory : true // 开启 babel 缓存
}
```

### 文件资源缓存

Webpack 的文件资源缓存主要是**通过服务端的缓存机制配置来决定的**，若服务端开启并配置了缓存功能，则所有构建后的源文件都会进入 **`强缓存 `**  状态，即**在服务端规定的 cache 强缓存期间，继第一次访问之后，每一次访问都从缓存中读取。**

问题：由于源文件处于 `强缓存`  期间，服务器则只会从缓存中拿取，就算开发人员对源文件进行了修改，更新后的源文件也无法上线到客户端，服务器自然拿不到最新修改的资源。为此，提出了利用 hash 值来为上线文件命名的解决方案。

#### hash 文件命名

解决方案：对于 `强缓存`机制存在的问题，可以通过**修改文件名**来解决。

Webpack有一个特点，**在每一次构建完源文件之后，都会统一自动生成一个唯一的 hash 值**；借此特点，**将要上线的所有源文件，统一以该唯一的 hash 值命名上线到服务器**，这样当开发人员对出现 Bug的源文件修改且重新构建上线后，当**服务器拿取资源时，发送缓存中的文件资源与新上线的文件不同名，就会去重新请求文件资源**，且重新计入缓存。

示例：

```javascript
module.exports = {
    entry : 'index.js',
    output : {
        filename : 'built_[hash:10].js', // 以 built.js 自动生成的 hash 值前10 位作为名称重命名。
        path : resolve()
    },
    module : {
      	rules : [
            ...
        ]  
    },
    plugins : [
        new MiniCssAssetsWebpackPlugin({
            filename : 'main_[hash:10].css'
        })
    ]
}
```

虽然利用 `hash 命名`  缓存解决了 `强缓存`  机制的问题，但是它也带来了一个问题。

##### 问题

由于该方案利用的是将每次 Webpack 构建任务结束后自动生成的唯一 hash 值统一作为所有上线文件 （包括所有 `.js`  、`.css`  文件）的名称，来控制服务器访问更新的文件资源，但是这就导致了，**在多个上线的文件中，若只修改了一个文件，则会导致所有上线文件的缓存都失效，从而服务器就会盲目的请求已更新与未更新的所有文件资源**，这对于性能优化是不利的。

为此，提出了 `contenthash` 命名的解决方案。

#### contenthash 命名

作用：**根据文件内容生成 hash 值，不同的文件会生成不同的 hash 值，并为每个不同的文件命名**。

这样，相当于只要某一个文件更新了，则只有这一个文件名称修改了，服务器就会只会重新请求这一个修改了名称的文件资源，以此来解决问题。

示例：

```javascript
module.exports = {
    entry : 'index.js',
    output : {
        filename : 'built_[contenthash:10].js', // 以 built.js 自动生成的 hash 值前10 位作为名称重命名。
        path : resolve()
    },
    module : {
      	rules : [
            ...
        ]  
    },
    plugins : [
        new MiniCssAssetsWebpackPlugin({
            filename : 'main_[contenthash:10].css'
        })
    ]
}
```



## tree shaking 机制

### 描述

tree shaking ：假设 `index.js` 入口文件 为 一棵树，每个引入的 源文件（不限制类型）都视为一个节点，而若有**某些引入但却从未使用的源文件**，则视为 **副作用节点**，为了减少代码体积，这类文件的代码都需要从项目构建的结果中**剔除**。

作用：减少代码体积、从而加快项目构建、请求、加载速度。

会被 `tree shaking` 的前提：

- **1、必须使用 ES6 模块化语法**

- **2、开启 `production`  生产环境**

**当 `index.js`  入口文件引入的所有源文件使用的是 ES 6 模块化语法，且为 `production` 生产环境时， `tree shaking`  才对其有效。**

注意：`package.json`  中有个配置项 `sideEffects : false`  表示为所有代码都无副作用，即都可以进行 `tree shaking` ，但这会导致一个问题。

> 问题：由于某些文件，例如 `.css | .less` ..，这些文件虽然被 `index.js`  入口文件引入，但不会被使用，这就会导致被 `tree shaking`  ，将 `.css`  文件从项目构建的打包输出文件中剔除。

为了避免此类问题，可以在 `sideEffects`  属性中预定义某些 不会被 `tree shaking` 的文件。如：

```javascript
sideEffect : ['*.css','@babel/polyfill']
```

以上配置表明：在 `index.js`  入口文件中，引入的所有 `.css`  文件和 `@babel/polyfill`  组件都不会被 `tree shaking`  检查是否有无副作用，即不会被剔除。

#### 示例

`index.js` ：

```javascript
import './index.css';
import {add} from './pro.js';

console.log(add(1,7));
// pro.js 模块中的 reduce 方法代码未使用，会被视为副作用代码，被 tree shaking 从打包输出过程中剔除。
```

`pro.js`：

```javascript
function add(x, y) {
    return x + y;
}

function reduce(x, y) {
    return x - y;
}
```

`webpack.config.js` ：

```javascript
const { resolve } = require('path');

module.exports = {
    entry: './src/index.js',
    output: {
        filename: 'built.js',
        path: resolve(__dirname, 'build')
    },
    mode: 'production' //必须为生产模式
}
```

`package.json` ：

```javascript
{
  "name": "tree",
  "version": "1.0.0",
  "description": "",
  "main": "webpack.config.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  // 注明 css\less 文件不是副作用代码，而是有效代码，不需要被 tree shaking 剔除。
  "sideEffects" : ["*.css","*.less"] 
}

```

## code split

意为：“代码分割”，作用是可以将一个大的 `bundle` 文件分割成若干个体积小的文件，最终可以按照顺序来并行加载，从而提高性能优化。

主要有三种方案：

### 多入口

在 `webpack.config.js`  文件中的 `entry`  配置项设定多个入口，代表将一个 `chunk` 分割成多个 `chunk`  ，并最终打包输出多个 `bundle` 。

> **chunk : 准备打包输出的入口源文件**
>
> **bundle ：打包输出的构建后文件**

这样，当Web应用为**多页面程序**时，HTML 页面就可以根据功能引入不同的 `.js`  文件，以此实现最优化加载。

注：

- **单入口 == 单页面应用** 
- **多入口 == 多页面应用**

```javascript
module.exports = {
    entry : {
        main : './src/index.js', // chunk 入口文件
        test : './src/test.js' // chunk 入口文件
    },
    output : {
        filename : 'js/[name]_[contenthash:10].js', // 输出的 bundle 文件名称为 [源文件名称_唯一 hash值].js
        path : resolve(__dirname,'build')
    },
    ...
}
```

### optimization 配置

作用：

- **单入口时，会将 `index.js`  入口文件中引入的 `node_modules `目录中的模块单独打包成一个 `bundle`。**
- **多入口时，自动分析每个 `chunk`  入口文件中有没有共用的 第三方`.js` 文件依赖，若有，则单独打包成一个 `bundle` ，并为其他 `chunk`  入口文件共享。**

语法：

```javascript
optimization :{
    splitChunks : {
        chunks : 'all'
    }
}
```

#### 属性

<span style="color:red">**代码分割：将 `index.js` 等若干入口文件中引入的模块依赖单独打包成 bundle 文件，并共享；若不分割，则引入的模块依赖源代码会和 `index.js` 源文件代码合并在一起，于此，由入口文件构建的 `build.js`体积会非常大。**</span>   

注：以下属性为 Webpack 的默认值。

- `minSize : 30 * 1024`  ：被分割的 chunk 文件最小体积为 30 kb，即只有体积超过了 30 kb 的文件才会被分割

- `maxSize : 0` ：被分割的 chunk 文件体积没有最大上限

- `minChunks : 1` ：被分割的 chunk 至少被引用 1 次

-  `maxAsyncRequest : 5` ：按需加载时并行加载的最大文件数量

- `maxInitialRequest : 3` ：入口 `.js`  文件最大并行请求数量，即引用外部的 模块最多同时请求 3 个

- `automaticNameDelimiter : '~'` ：被分割的 chunk 文件名称连接符

- `name : true`  ：启用自定义命名规则

- `cacheGroups` ：启用多个分割规则，当被分割的 chunk 文件满足某一组的规则时，则对该 chunk 进行分割。

  - `vendors ` ：`node_modules`  中的文件会被打包到 vendors 组的 chunk 中，命名为 `vendors~[chunkId].js`。

    **将 `node_modules` 中满足条件的模块依赖分为一组，并打包到一起，多个模块统一打包输出为一个 vendors~xxx.js 文件**。

    - `test : /[\\/]node_modules[\\/]/` ： 对 `node_modules`  中的文件进行组成一个 chunk 并分割
    - `priority : -10` ： 优先级，即先分割 `node_modules`  中的 chunk 文件。

    > 若想使用 `vendors`  规则，则 node_modules 中的模块文件需满足体积超过 30 kb，且至少被引用 1 次的前提，才会形成一个 chunk，并按照 `vendors`  的规则进行分割。

  - `default ` ：默认分割规则。

    **在多入口模式时，对至少被引用  2 次，且体积大小超过 30 kb 的模块依赖（非 node_modules）进行打包，且不会重复打包**。

    - `minChunks : 2` ：被分割的 chunk 文件至少被引用 2 次，【会覆盖前者的 `minChunks` 】
    - ` priority : -20` ：优先级，比 `vendors` 低，即先处理 `node_modules`  的文件，再处理其他的模块文件
    - `reuseExistingChunk : true` ： 若当前要打包的模块，与之前已经被提取的模块是同一个，则直接复用，而非重新打包。

示例：

```javascript
const {resolve} = require('path');

module.exports = {
    entry: './src/index.js',
    output: {
        filename: 'js/[name]_[contenthash:10].js',
        path: resolve(__dirname, 'build')
    },
    mode : 'production',
    optimization : {
        splitChunks : {
            chunks : 'all',
            minSize : 30 * 1024, // 被分割的模块文件的最小体积为 30 kb，小于 30 kb 的则不单独打包输出
            maxSize : 0, // 被分割的模块的体积无上限
            minChunks : 1, // 被分割的模块至少要被引用 1 次
            maxAsyncRequests : 5, //按需加载时并行加载的最大文件数量
            maxInitialRequests : 3, // 入口.js 文件最大并行请求数量，即引用外部的模块最多同时请求 3 个
            automaticNameDelimiter : '~', // 被分割的 模块文件的名称连接符
            name : true, //启用自定义名称规则
            cacheGroups : { // 启用多个分割规则，每个规则为一组，满足调价的模块依赖分为一组，并合并成一个 chunk 分割出去。
                //针对 node_modules 目录下的模块依赖进行分割，并将其命名为 vendor~xxx.js
                //前提：体积大小超过 30 kb，且至少被引用 1 次的模块依赖。
                vendors : {
                    test : /[\\/]node_modules[\\/]/,
                    priority : -10 // 优先级，即先处理 node_modules 中的模块依赖
                },
                //针对其他文件的分组规则
                default : {
                    //至少被引用 2 次，会覆盖前者的 minChunks 属性
                    minChunks: 2,
                    //优先级，后处理
                    priority: -20,
                    //若当前想要打包的模块，与之前已经提取的模块为同一个，则直接复用，而非重新打包
                    reuseExistingChunk : true
                }
            }
        },
        //缓存失效问题处理
        runtimeChunk : {
            name : entrypoint => `runtime-${entrypoint.name}`
        }
    }
}
```

#### 函数式写法

功能在 `chainWebpack()` 钩子函数中使用。

```javascript
module.exports = {
    chainWebpack (config) {
            config.optimization.splitChunks({
                chunks: 'all',
                cacheGroups: {
                    libs: {
                        name: 'chunk-libs',
                        test: /[\\/]node_modules[\\/]/,
                        priority: 10,
                        chunks: 'initial' // only package third parties that are initially dependent
                    },
                    elementUI: {
                        name: 'chunk-elementUI', // split elementUI into a single package
                        priority: 20, // the weight needs to be larger than libs and app or it will be packaged into libs or app
                        test: /[\\/]node_modules[\\/]_?element-ui(.*)/ // in order to adapt to cnpm
                    },
                    commons: {
                        name: 'chunk-commons',
                        test: resolve('src/components'), // can customize your rules
                        minChunks: 3, //  minimum common number
                        priority: 5,
                        reuseExistingChunk: true
                    }
                }
            })
            config.optimization.runtimeChunk('single')
        })
    }
}
```

#### 缓存失效问题

当入口文件 `index,js` 的配置如下时：

```javascript
module.exports = {
    entry : './src/index.js',
    output : {
        filenaem : '[name].[contenthash:10].js',
        path : resolve(__dirname,'build')
    }
}
```

打包输出的文件动态名称是以`contenthash` 定义 ，即根据每次打包的模块文件内容来生成的唯一 hash 值，能确保每次文件修改时，缓存及时更新。但是，此时若添加了 `optimization`  配置后，又出现了一个新的缓存失效问题。

问题：由于要将每个入口文件中引入的模块分割出来单独打包，Webpack 为保持入口文件与引入模块依赖之间的联系，在每次入口文件打包输出后，会将每个分割出去的模块文件的 `contenthash` 值也记录在构建后的 `build.js` 文件中；而若在构建后， 此 `contentash` 值对应的模块依赖文件发生了变更，并进行重新打包，此模块依赖由于代码内容发生了改变，其对应的 `contenthash` 值也会发生变化，此时，构建后的 `build.js`  中记录的 `旧` `contenthash` 值，与模块依赖生成的 `新` `contenthash` 值不一致，就会对入口文件重新打包，以此，入口文件的缓存失效。

如图：

![](webpack-media/optimization缓存失效问题.png)

为此，便提出了 `runtimeChunk` 属性来解决此问题。

##### `runtimeChunk` 

作用：将当前模块生成的 `contenthash`  值单独打包成一个 `runtime.xx.js` 文件，不再记录到构建后文件 `main.js` 中。

> 这样 `main.js` 就不会因为模块依赖内容的改变，`contenthash`  随之改变，而导致 `main.js`  重新打包，从而缓存失效的问题了。

示例：

```javascript
optimization : {
    splitChunks : {
        chunks : 'all'
    },
    //将每个模块记录在 main.js 中的 contenthash 值提起出来单独打包成一个 runtime 文件，当前模块依赖内容修改，runtime 文件也会随之重新打包，但 main.js 不会。
	runtimeChunk : {
        // runtime 文件命名。
        name : entrypoint => `runtime-${entrypoint.name}`
    }
}
```

如图：

![](webpack-media/runtimeChunk 示例.png)

##### 作用

runtimeChunk，直观翻译是运行时的chunk文件，其作用是啥呢，通过调研了解了一波，在此记录下。

##### 何为运行时代码？

形如`import('abc').then(res=>{})`这种异步加载的代码，在webpack中即为运行时代码。
在VueCli工程中常见的异步加载路由即为runtime代码。

```jsx
{
    path: '/about',
    name: 'About',
    // route level code-splitting
    // this generates a separate chunk (about.[hash].js) for this route
    // which is lazy-loaded when the route is visited.
    component: () => import(/* webpackChunkName: "about" */ '../views/About.vue')
    // component: About
  }
```

##### 搭建工程测试功效

1、搭建简单的vue项目，使用vuecli新建一个只需要router的项目，脚手架默认路由配置了一个异步加载的about路由，如上图所示

2、不设置runtimeChunk时，查看打包文件，此时不需要做任何操作，因为其默认是false，直接yarn build，此时生成的主代码文件的hash值为`7d50fa23`。

![img](https://upload-images.jianshu.io/upload_images/7398917-635285e094296079.png?imageMogr2/auto-orient/strip|imageView2/2/w/1164/format/webp)

3、接着改变about.vue文件的内容，再次build，查看打包结果，发现app文件的hash值发生了变化。

![img](https://upload-images.jianshu.io/upload_images/7398917-a2cf6f783c1d68f8.png?imageMogr2/auto-orient/strip|imageView2/2/w/1144/format/webp)

发现app文件的hash值发生了变化。

> 设置runtimeChunk是将包含`chunks 映射关系`的 list单独从 app.js里提取出来，因为每一个 chunk 的 id 基本都是基于内容 hash 出来的，所以每次改动都会影响它，如果不将它提取出来的话，等于app.js每次都会改变。缓存就失效了。设置runtimeChunk之后，webpack就会生成一个个runtime~xxx.js的文件。
> 然后每次更改所谓的运行时代码文件时，打包构建时app.js的hash值是不会改变的。如果每次项目更新都会更改app.js的hash值，那么用户端浏览器每次都需要重新加载变化的app.js，如果项目大切优化分包没做好的话会导致第一次加载很耗时，导致用户体验变差。现在设置了runtimeChunk，就解决了这样的问题。所以`这样做的目的是避免文件的频繁变更导致浏览器缓存失效，所以其是更好的利用缓存。提升用户体验。`

4、新建vue.config.js，配置runtimeChunk，第一次打包，然后修改about，在打包一次，查看2次打包之后app文件的hash值的变化。

```java
// vue.config.js
module.exports = {
  productionSourceMap: false,
  configureWebpack: {
     runtimeChunk: true
  }
}
```

![img](https://upload-images.jianshu.io/upload_images/7398917-6aa52b38f464efeb.png?imageMogr2/auto-orient/strip|imageView2/2/w/1172/format/webp)

通过截图看到2次打包生成的app文件的hash值没有改变。和上面说的作用一致。

##### 你以为这就完了？

1、查看下runtime~xxx.js文件内容:

```jsx
function a(e){return i.p+"js/"+({about:"about"}[e]||e)+"."+{about:"3cc6fa76"}[e]+".js"}f
```

发现文件很小，且就是加载chunk的依赖关系的文件。虽然每次构建后app的hash没有改变，但是runtime~xxx.js会变啊。每次重新构建上线后，浏览器每次都需要重新请求它，它的 http 耗时远大于它的执行时间了，所以建议不要将它单独拆包，而是将它内联到我们的 index.html 之中。这边我们使用[script-ext-html-webpack-plugin](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fnumical%2Fscript-ext-html-webpack-plugin)来实现。（也可使用html-webpack-inline-source-plugin，其不会删除runtime文件。）

```jsx
// vue.config.js
const ScriptExtHtmlWebpackPlugin = require('script-ext-html-webpack-plugin')
module.exports = {
  productionSourceMap: false,
  configureWebpack: {
    optimization: {
      runtimeChunk: true
    },
    plugins: [
      new ScriptExtHtmlWebpackPlugin({
        inline: /runtime~.+\.js$/  //正则匹配runtime文件名
      })
    ]
  },
  chainWebpack: config => {
    config.plugin('preload')
      .tap(args => {
        args[0].fileBlacklist.push(/runtime~.+\.js$/) //正则匹配runtime文件名，去除该文件的preload
        return args
      })
  }
}
```

重新打包，查看index.html文件

```html
<!DOCTYPE html>
<html lang=en>

<head>
    <meta charset=utf-8>
    <meta http-equiv=X-UA-Compatible content="IE=edge">
    <meta name=viewport content="width=device-width,initial-scale=1">
    <link rel=icon href=/favicon.ico>
    <title>runtime-chunk</title>
    <link href=/js/about.cccc71df.js rel=prefetch>
    <link href=/css/app.b087a504.css rel=preload as=style>
    <link href=/js/app.9f1ba6f7.js rel=preload as=script>
    <link href=/css/app.b087a504.css rel=stylesheet>
</head>

<body><noscript><strong>We're sorry but runtime-chunk doesn't work properly without JavaScript enabled. Please enable it
            to continue.</strong></noscript>
    <div id=app></div>
    <script>(function (e) { function r(r) { for (var n, a, i = r[0], c = r[1], l = r[2], f = 0, s = []; f < i.length; f++);...</script>
    <script src=/js/chunk-vendors.1e5c55d3.js></script>
    <script src=/js/app.9f1ba6f7.js></script>
</body>
</html>
```

index.html中已经没有对runtime~xxx.js的引用了，而是直接将其代码写入到了index.html中，故不会在请求文件，减少http请求。

##### 总结

> runtimeChunk作用是为了线上更新版本时，充分利用浏览器缓存，使用户感知的影响到最低。

### 动态打包

> 适用于 单入口。

多入口与 `optimization`  配置已经可以实现对多 `chunk` 以及其共享依赖 的单独打包输出。

但若在**单入口** `chunk` 文件中，引入了其他模块，那么最终打包输出的是包含了 `chunk` 本身和引入模块的 `bundle` ，体积较大。这时就需要将该引入模块单独打包成一个 `chunk` ，以此来减小 `bundle` 的体积，通过并行加载引入模块和 构建后`bundle`  来提高加载速度。

通过 `import()`  方法来实现：

#### import()

 在 `index.js`  入口文件中，通过 `import()` 动态引入其他第三方模块，这样当 Webpack 打包时，会根据 `import()` 将每个动态引入的模块都单独打包输出成一个 `chunk` ，以此减少  `index.js`  入口文件打包后的 `bundle`  文件体积。

`index.js`：

```javascript
import('./test.js') //动态引入 test.js 模块，并将其单独打包为一个 chunk
.then((result)=> {
    ...
})
.catch((err)=> {
    ...
});
```

由于 Webpack 会根据  `chunk `的 `id` 值为 每个打包输出的 `chunk` 文件命名，

> chunk 的 ID ：从 0 开始，每个 chunk 的 id 值根据 chunk 数量来定义，0 1  2 3 ...。

为避免命名问题，可为 `import()`  设定自定义命名配置：

```javascript
//动态引入 test.js 模块，并将其单独打包为一个 chunk，同时命令为 test.js
import(/* webpackChunkName : 'test' */'./test.js') 
.then((result)=> {
    ...
})
.catch((err)=> {
    ...
});
```



## 懒加载/预加载

### 懒加载

描述：当触发某个条件才使用到的模块文件加载，可以使用懒加载方式来处理。也叫**延迟加载**。

示例：

```javascript
document.querySelector('#btn').addEventListener('click',()=> {
    //只有当 btn 按钮点击之后，才引入 test.js 模块文件。
    import(/* webpackChunkName : 'test' */'/test.js')
    .then(({ add })=> {
        console.log(add(112));
    });
});
```

### 预加载

描述：

- 正常加载可认为是并行加载，即同一时间加载多个文件，不分排序先后，倘若有一些一开始未使用到却也要事先加载的模块，这无疑会造成一些不必要的性能消耗。
- 预加载 prefetch ： 等待其他资源加载完毕，浏览器空闲了之后，才偷偷加载一些一开始未使用到的资源，以此提高加载速度。

> 预加载 prefetch 会在使用之前，提前加载好 `.js`  文件。

语法：

```javascript
import(/* webpackPrefetch : true */'./src/main.js'); //为该文件启用预加载，表示该文件一开始不会使用到。
```

示例：

```javascript
document.querySelector('#btn').addEventListener('click',()=> {
    //只有当 btn 按钮点击之后，才引入 test.js 模块文件。
    import(/* webpackChunkName : 'test', webpackPrefetch : true */'./test.js')
    .then(({ add })=> {
        console.log(add(112));
    });
});
```



## PWA

PWA 与 Services Worker 与 cache 缓存共同构成，**能让网页可以离线访问**，性能也更好，这也叫**渐进式网络开发应用程序**。

虽然 PWA 很早就开发出来了，但是还尚未普及开来，只有一些大厂（淘宝）在使用。

> PWA一般只能让CSS、JS、HTML 结构可以离线展示，至于图片一些外部资源也还是无法展示。

PWA 技术主要是通过 `workbox`  库来实现的，在 Webpack 中提供了对应的插件支持 `workbox-webpack-plugin` 。

### Service Workers

一种浏览器实现的服务线程技术，配合 cache 缓存技术，可让网页离线访问。

#### workbox-webpack-plugin 配置

语法：

```javascript
plugins : [
    new WorkboxWebpackPlugin.GenerateSW({
        //1、帮助 Services Workers 快速启动
        //2、删除旧的 Services Workers，使用新的
        clientsCliam : true,
        skipWaiting : true
    })
]
```

以上配置项会生成一个 `service-worker.js`  配置文件，用于在浏览器注册一个 Services Workers 应用。

需要在入口文件 `indexjs`  中，为当前Web应用注册成一个 Services Workers 应用。

#### 注册 Services Workers

`index.js` ：

```javascript
if('serviceWorker' in navigator){
   window.addEventListener('load',()=> {
       navigator.serviceWorker.register('/service-worker.js')
         .then(()=> {
            console.log('sw服务注册成功');
         })
       	 .catch(()=> {
         	console.log('sw服务注册失败');  
         })
   });
}
```

注：由于 PWA 技术应用不广泛，所以需要进行兼容性处理。

#### 问题解决

1、由于 eslint 不认识 `window` 、`navigator`  全局变量，需要在 `.eslintrc`  配置文件中修改配置参数来解决。

```javascript
"env" : {
    "browser" : true
}
```

2、Service Workers 代码必须运行在服务器上

可安装 `serve`  来快速构建一个服务器，用于测试：

```javascript
npm install serve -g
```

运行 `serve`，将 `build` 目录下所有资源作为静态资源暴露出去。

```javascript
serve -s build
```

> serve 默认占用 5000 端口号。

如图：

![](webpack-media/serve.png)

#### 示例

`webpack.config.js` ：

```javascript
const {resolve} = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const HtmlWebnpackPlugin = require('html-webpack-plugin');
const WorkboxWebpackPlugin = require('workbox-webpack-plugin');

module.exports = {
    entry : './src/index.js',
    output : {
        filename : 'built_[contenthash].js',
        path : resolve(__dirname,'build')
    },
    module : {
        rules : [
            //css 文件处理
            {
                test : /\.css$/,
                use : [
                    // 将 built.js 文件中的 css 内容单独提取成文件
                    MiniCssExtractPlugin.loader,
                    'css-loader'
                ],
            }
        ]
    },
    plugins : [
        //将 css 内容单独输出到一个文件中
        new MiniCssExtractPlugin({
            // 为每个文件输出不同的 hash 值，且以此 hash 值命名文件，并上线到服务器，以此解决 cache 缓存问题
            filename : './css/main_[contenthash].css'
        }),
        // 打包输出 html 文件
        new HtmlWebnpackPlugin({
            template : './src/index.html',
            //压缩 html 文件
            minify : {
                //去除换行、空格
                collapseWhitespace : true,
                //去除注释
                removeComments : true
            }
        }),
        //配置 Service Workers
        new WorkboxWebpackPlugin.GenerateSW({
            // 帮助 Service Workers 快速启动
            clientsClaim : true,
            // 删除旧的 Service Workers ，启动新的
            skipWaiting : true
        })
    ],
    mode : 'production',
    devtool : 'source-map'
}
```

`index.js` ：

```javascript
function add(x, y) {
    for (var i = 0; i < x.length; i++) {
        if (i > y) {
            continue;
        }
        console.log(i);
    }
}

add(6, 4);

//注册 Service Workers
if('serviceWorker' in navigator){
    window.addEventListener('load',()=> {
        navigator.serviceWorker.register('/service-worker.js')
            .then(()=> {
                console.log('sw服务注册成功');
            })
            .catch(()=> {
                console.log('sw服务注册失败');
            })
    });
}
```

运行之后，可以在浏览器的控制台上查看对应的 `Service Workers`  和 cache 缓存的应用内容。

Service Workers ：

![](webpack-media/Service Workers.png)

cache 缓存：

![](webpack-media/cache 缓存.png)

离线访问后的NetWork :

![](webpack-media/pwa.png)



## 多进程打包

一旦项目中的构建任务非常多之时，一个进程来完成所以的构建任务显然会比较慢，所以 Webpack 提供了 多进程打包的概念，利用多个进程同时执行构建任务，分工处理，来极大的提高构建速度。

> 进程启动大概为 600ms，进程通信也有消耗，一般只有工作消耗时间比较长，才需要多进程打包，反之则会降低性能。

### thread-loader

作用：用于开启多进程打包。

配置：

```javascript
{
    test : /\.js$/,
    use : [
        {
            loader : 'thread-loader',
            options : {
                workers : 2  //开启 2 个进程来处理构建任务
            }
        }
    ]
}
```

注意：**`thread-loader`  用于 `js`  文件处理的 loader 列表中**。



## externals CDN 加速

若项目中的某些第三方模块是通过 `cdn`  引入进来的，而非 `npm` 内部模块，这时候就需要使用 `externals`  配置项来**规定 Webpack 禁止对一些 `cdn` 引入的模块代码打包输出**。

#### 语法

```javascript
externals : {
    // jQuery 使用 CDN 加载，不打包，在全局使用 jQuery 命名变量
    jquery : 'jQuery'
}
```

`index.html` ：

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
	<script src="https://cdn.bootcdn.net/ajax/libs/jquery/3.6.0/jquery.slim.min.js"></script>
</body>
</html>
```

> jquery 通过 cdn 加载，不用下载到 npm 内部模块，而其代码也不打包输出。

## dll 动态链接技术

描述：正常情况下，入口文件中引入的 `node_modules` 中的第三方模块都会被一起打包成一个 `chunk`  ，而由于项目中所需的依赖特别多，这就会造成由 `node_modules`  打包输出的 `chunk`  文件体积过大，不利于运行。于此，Webpack 提出了 `dll`  。

作用：它**可以将引入的模块单独打包输出成不同的 `chunk`  文件**，即**一个模块 ==> 一个 `chunk`**，将引入的第三方库模块单独打包输出，这样，**在Webpack 打包时，就只需关注自己的源代码打包即可**，且由于没有第三方库的参与，构建速度也会很快。

1、与 `externals` 一样，指示 `Webpack`  哪些模块是不参与打包的，而是另外输出。

2、对单独的模块进行打包，将一个/多个模块打包成一个 `chunk`。

对入口文件 `index.js`  中引入的 `node_modules`  中的模块进行分别单独打包成一个 `chunk` ，避免一个 `chunk`  过大。

### webpack.dll.js

dll 对模块进行单独打包就需要有一个对应的配置文件，即 `webpack.dll.js` 。其中编写的就是针对某个引入的模块进行打包输出。

#### 语法

```javascript
const {resolve} = require('path');
const webpack = require('webpack');// Webpack 自带的插件

module.exports = {
    entry : {
       //输出的库名	要打包的库
        jquery : ['jquery']
    },
    output : {
        filename : '[name].js',
        path : resolve(__dirname,'dll'),
        library : '[name]_[hash:10]'
        //指定输出的库所暴露出的全局变量的自定义名称。例如 jQuery_s9waow9
    },
    plugins : [
        //创建一个 manifest.json 文件，里面存储的是与打包输出的库文件的映射关系，在库被打包完成之后，便不需要再次打包，源代码中只需引用 manifest.json 中映射的对应文件即可。
        new webpack.DllPlugin({
            name : '[name]_[hash]', //映射的库的名称
            path: resolve(__dirname,'dll/manifest.json') //映射文件的路径
        })
    ],
    mode : 'production'
}
```

### manifest.json

作用：存放使用 dll 单独打包输出的库文件与其存放路径的映射关系，在源代码中，直接引用该映射关系即可，不用二次打包。

示例：

```javascript
{
    "name":"jquery_20f503361e11df766559", //暴露的全局变量名称
    "content":{
         "./node_modules/_jquery@3.6.0@jquery/dist/jquery.js": { "id":92,"buildMeta":{} }
     }
}
```

### 单独打包

作用：对某些模块文件进行**事先打包输出**，在此之后源代码直接引用即可，不参与 `webpack` 最终的工程构建。

由于这次打包执行的不是 `webpack.config.js` ，所以需要通过 `--config` 来指定。

```javascript
webpack --config webpack.dll.js
```

### 声明

作用：**告诉 `webpack`  哪些引入模块不参与构建打包**。

通过 `webpack` 插件声明出 `manifest.json` 映射文件的位置，`webpack`  就会去寻找对应的已经事先打包好的模块文件，并为其标记不参与 Webpack 的打包。

示例：

```javascript
plugins : [
    //告诉 Webpack 哪些模块不参与打包，且使用时的全局变量名称也要变。
    new webpack.DllReferencePlugin({
        manifest : resolve(__dirname,'dll/manifest.json') 
    })
]
```

### add-asset-html-webpack-plugin

作用：**将某个第三方模块打包输出到 `entry` 指定的 `build` 构建目录下，同时将其引入到 `html`  文件中使用**。

适用于在将第三方库单独打包为独立文件后，由于没有参与 Webpack 的打包，从而没有构建到 `built.js`  源代码中，无法被 `html`  文件引用的情况，这个插件**可以将某个独立模块单独编写到 `html`  文件中作为 `<script>` 标签引入使用**。

示例：

```javascript
plugins : [
    new HtmlWebpackPlugin({
        template : './src/index.html'
    }),
    //告诉 Webpack 哪些模块不参与打包，且使用时的全局变量名称也要变成映射文件中的变量名称，即 [name]_[hash:10]。
    new webpack.DllReferencePlugin({
        manifest : resolve(__dirname,'dll/manifest.json') 
    }),
    new AddAssetHtmlWebpackPlugin({
        //将 jquery.js 单独输出到 build 目录下，同时引入到 html 文件中使用。
        filepath : resolve(__dirname,'dll/jquery.js')
    })
]
```

注意：**该插件需要有 `html-webpack-plugin`  作为构建前提，即有 html 文件打包输出。**

# Webpack 5

Webpack5是 2020年最新推出的 Webpack 版本，对比 Webpack4，其功能更强大、性能更优越。

## 新特点

此版本重点关注以下内容:

- 通过持久缓存提高构建性能.
- 使用更好的算法和默认值来改善长期缓存.
- 通过更好的树摇和代码生成来改善捆绑包大小.
- 清除处于怪异状态的内部结构，同时在 v4 中实现功能而不引入任何重大更改.
- 通过引入重大更改来为将来的功能做准备，以使我们能够尽可能长时间地使用 v5.

### 自动删除 Node.js Polyfills

早期，webpack 的目标是允许在浏览器中运行大多数 node.js 模块，但是模块格局发生了变化，许多模块用途现在主要是为前端目的而编写的。webpack <= 4 附带了许多 node.js 核心模块的 polyfill，一旦模块使用任何核心模块（即 crypto 模块），这些模块就会自动应用。

尽管这使使用为 node.js 编写的模块变得容易，但它会将这些巨大的 polyfill 添加到包中。在许多情况下，这些 polyfill 是不必要的。

webpack 5 会自动停止填充这些核心模块，并专注于与前端兼容的模块。

迁移：

- 尽可能尝试使用与前端兼容的模块。
- 可以为 node.js 核心模块手动添加一个 polyfill。错误消息将提示如何实现该目标。

### Chunk 和模块 ID

添加了用于长期缓存的新算法。在生产模式下默认情况下启用这些功能。

`chunkIds: "deterministic", moduleIds: "deterministic"`

### Chunk ID 

你可以不用使用 `import(/* webpackChunkName: "name" */ "module")` 在开发环境来为 chunk 命名，生产环境还是有必要的

webpack 内部有 chunk 命名规则，不再是以 id(0, 1, 2)命名了

### Tree Shaking

1. webpack 现在能够处理对嵌套模块的 tree shaking

```js
// inner.js
export const a = 1;
export const b = 2;

// module.js
import * as inner from './inner';
export { inner };

// user.js
import * as module from './module';
console.log(module.inner.a);
```

在生产环境中, inner 模块暴露的 `b` 会被删除

2. webpack 现在能够多个模块之前的关系

```js
import { something } from './something';

function usingSomething() {
  return something;
}

export function test() {
  return usingSomething();
}
```

当设置了`"sideEffects": false`时，一旦发现`test`方法没有使用，不但删除`test`，还会删除`"./something"`

3. webpack 现在能处理对 Commonjs 的 tree shaking

### Output

webpack 4 默认只能输出 ES5 代码

webpack 5 开始新增一个属性 output.ecmaVersion, 可以生成 ES5 和 ES6 / ES2015 代码.

如：`output.ecmaVersion: 2015`

### SplitChunk

```js
// webpack4
minSize: 30000;
```

```js
// webpack5
minSize: {
  javascript: 30000,
  style: 50000,
}
```

### Caching

```js
// 配置缓存
cache: {
  // 磁盘存储
  type: "filesystem",
  buildDependencies: {
    // 当配置修改时，缓存失效
    config: [__filename]
  }
}
```

缓存将存储到 `node_modules/.cache/webpack`

### 监视输出文件

之前 webpack 总是在第一次构建时输出全部文件，但是监视重新构建时会只更新修改的文件。

此次更新在第一次构建时会找到输出文件看是否有变化，从而决定要不要输出全部文件。

### 默认值

- `entry: "./src/index.js`
- `output.path: path.resolve(__dirname, "dist")`
- `output.filename: "[name].js"`

也就是说，若按照以上默认配置不变，则 `webpack.config.js`  可以写成如下：

```javascript
module.exports = {
    mode : 'production'
}
```

