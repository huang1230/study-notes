# SSR

Vue.js 是构建客户端应用程序的框架。默认情况下，可以在浏览器中输出 Vue 组件，进行生成 DOM 和操作 DOM。然而，也可以**将同一个组件渲染为服务器端的 HTML 字符串，将它们直接发送到浏览器，最后将这些静态标记"激活"为客户端上完全可交互的应用程序**。

服务器渲染的 Vue.js 应用程序也可以被认为是"同构"或"通用"，因为应用程序的大部分代码都可以在**服务器**和**客户端**上运行。

## 简介

传统的页面应用程序的渲染模式分为 **`CSR (SPA) 客户端渲染`** 和 **`SSR (MMPA) 服务端渲染`** 两种。

### CSR (SPA)

**CSR 客户端渲染页面，也称之为 `SPA 单页面应用`**。

工作原理：**服务端返回组件，接着在浏览器中采用引入的 JS 插件解析为 HTML 代码进行渲染。**

> React 和 Vue 是最常见的 SPA 框架。

#### 优点

- **`切换页面速度快`**

> **由于 SPA 应用只有一个页面，网页的内容是通过 `router.js` 路由及 JS 来控制显示/隐藏的，以达到不刷新页面而切换内容的效果，并不需要向服务器请求新的 HTML 文件**。故节约了很多网络延时，也不需要重新渲染整个页面。

- **`可以减轻服务器压力`**

> **因为服务器是一开始就把所需的图片资源、JS、和模板的数据发送给了客户端，之后客户端只负责将服务器发回的模板解析成页面进行渲染即可，不需要再额外与服务器通信**。

#### 缺点

- **`首屏加载时间过长`**

> 由于 **SPA 最开始是一次性将所有的 CSS、JS等静态资源文件全部加载，所以会导致首屏加载时间过长而空白**，影响用户体验。
>
> > **加载页面的时候,浏览器的渲染包含: html的解析、dom树的构建、cssom构建、javascript解析、布局、绘制。当解析到javascript （读取到 vue.js 库）的时候才回去触发vue组件的渲染,然后元素挂载到id为app的div上，这个时候我们才能看到我们页面的内容，所以即使vue渲染机制很快我们仍然能够看到一段时间的白屏情况**

- **`增加浏览器内存占用`**

> **SPA 页面的渲染解析都是在浏览器中完成，且每次页面切换都是根据业务动态绘制页面，而导致浏览器频繁重绘、从而内存占用增加**。

- **`不利于 SEO`**

> **SPA 页面中所有的内容都是通过 JavaScript 进行动态生成，然后替换显示的，而 搜索引擎 无法抓取到动态生成的 HTML 内容，只能抓取一开始服务端就返回的 HTML 文件内容，所以 SPA 中的大部分内容是无法被搜索引擎爬取到的**。

### SSR (MMPA)

**SSR 服务端渲染页面，也称之为 `MMPA 多页面应用`**。

工作原理：**SSR 是在服务端的时候就将组件渲染成 HTML 代码，并将其完整解析后的 HTML 字符串返回给浏览器直接渲染，无需二次解析**。

注：**SSR 会为返回的 HTML 代码文件做一个标记，让其不需要额外工作**。

> Next.js 和 Nuxt.js 和 Nest.js 是最常见的 SPA 框架。
>
> - `Next.js`：Next是一个` React `框架，允许使用React构建SSR和静态web应用
> - `Nuxt.js`：Nuxt是一个基于 `Vue` 的通用应用框架，预设了利用Vue开发服务端渲染的应用所需要的各种配置，主要关注的是应用的UI渲染
> - `Nest.js`：Nest是一个渐进式Node框架，深受 `Angular `的启发。

#### 优点

- **有利于 SEO**

> **由于服务端返回的是已经渲染好的最终 HTML 文件，搜索引擎可以很方便的抓取到页面信息**。故若项目中有 SEO 的需求，建议使用 SSR。

- **首屏加载快**

> **服务端返回的是已经完整解析好，可以交由给浏览器直接渲染的 HTML 文件，故在用户打开页面时，已经可以直接看到页面效果了，不存在白屏**。无需像 SPA 那样需等待 JS、CSS 等资源下载完成并解析完毕后再呈现页面效果。
>
> > 更快的内容到达时间 (time-to-content)：特别是对于缓慢的网络情况或运行缓慢的设备。无需等待所有的 JavaScript 都完成下载并执行，才显示服务器渲染的标记，所以你的用户将会更快速地看到完整渲染的页面。

- **更快的内容到达时间 (time-to-content)**

> 对于缓慢的网络情况或运行缓慢的设备，无需等待所有的 JavaScript 都完成下载再运行，才显示服务器的标记，所以用户可以更快的看到渲染的内容。

#### 缺点

- **开发条件限制**

> 浏览器特定的代码，只能在某些生命周期钩子函数 (lifecycle hook) 中使用；一些外部扩展库 (external library) 可能需要特殊处理，才能在服务器渲染应用程序中运行。

- **Web 服务器配置相对麻烦**

> **SPA  只需要一个静态文件服务器即可，而 SSR 则额外需要 node.js 来运行组件的解析渲染服务**。

- **服务端压力大**

> 1、**由于页面几乎所有的渲染工作都是在服务端完成，故会给服务器造成一定的压力**。
>
> 2、**每个用户的第一次请求都会各自生成一份独立的新 Vue 应用，这对于服务器来说有一定压力**。

## 预渲染 Prerendering

在 Vue 框架中，除了提供 SPA 单页面开发 和 SSR 多页面 两种开发模式之外，其实还提供了一个折中方案：若想要**一个 Vue 项目采用 SPA 单页面，但是有部分页面是需要 SEO 的，想要将这些被 SEO 的  `.vue `文件输出为多页面**；这种情况下，就可以通过 **`prerender-spa-plugin`** 和 **`vue-meta-info`** 插件来实现。

简单来说：**`vue-cli` 还是负责 SPA 的单页面输出 ，但可借助 `prerender-spa-plugin` 和 `vue-meta-info` 插件来实现对部分页面的提前渲染，效果与 SSR 一致**。

### prerender-spa-plugin 插件

> GitHub：https://github.com/chrisvfritz/prerender-spa-plugin

基于 Webpack 工具配置的 `plugin` 插件，它可以实现页面的预渲染功能，使其变成多页面。

#### 工作原理

**`prerender-spa-plugin` 插件是基于 `puppeteer` 库进行开发的**：

> **`puppeteer`：是一个 Node.js 库，提供了一系列高级 API 来控制浏览器中 Chromium 内核或 Chrome 的行为与功能**。
>
> 也就是说，类似于浏览器的如下功能，其实内部都是由  `puppeteer` 来实现的：
>
> - 生成页面 PDF。
> - 抓取 SPA（单页应用）并生成预渲染内容（即“SSR”（服务器端渲染））。
> - 自动提交表单，进行 UI 测试，键盘输入等。
> - 创建一个时时更新的自动化测试环境。 使用最新的 JavaScript 和浏览器功能直接在最新版本的Chrome中执行测试。
> - 捕获网站的 [timeline trace](https://developers.google.com/web/tools/chrome-devtools/evaluate-performance/reference)，用来帮助分析性能问题。
> - 测试浏览器扩展。

**首先浏览器会启动 `prerender-spa-plugin` 预渲染插件，并开启浏览器本地的 Node 服务及 `puppeteer` 库，当用户进入页面时向服务端发出请求，当服务端把指定的页面返回给客户端时，会首先对需要预加载的页面进行解析并渲染，最终替换之前 HTML 文件，给浏览器展示**。

所以，**`prerender-spa-plugin` 插件的加入，虽然得到了与 SSR 一样的效果，但其却还是在客户端渲染，而非服务端渲染**。

工作流程如图：

![](media/prerender-spa-plugin 插件的工作流程.png)

#### 开始使用

##### 下载、安装

```shell
npm install -S prerender-spa-plugin
```

##### 语法

`vue.config.js`

```javascript
const path = require('path')
const PrerenderSPAPlugin = require('prerender-spa-plugin')
const Renderer = PrerenderSPAPlugin.PuppeteerRenderer

module.exports = {
  publicPath: './',
  outputDir: 'dist',
  transpileDependencies: true,
  configureWebpack: {
    plugins: [
      new PrerenderSPAPlugin(
        // npm run build的输出目录
        path.resolve(__dirname, './dist'),
        // 需要进行预渲染的页面
        ['/about'],
        /*
        	['/:id'] // 这是无法配置的 ！
        */
        {
          captureAfterTime: 5000,
          maxAttempts: 10,
          renderer: new Renderer({
            inject: {
              foo: 'bar'
            },
            // 在 main.js 中 document.dispatchEvent(new Event('render-event'))，两者的事件名称要对应上。
            renderAfterDocumentEvent: 'render-event'
          })
        }

      )
    ]
  }
}
```

`main.js`：

```javascript
import Vue from 'vue'
import App from './App.vue'
import router from './router'

Vue.config.productionTip = false

new Vue({
  router,
  mounted() { // 当 mounted 执行 时，则进行预渲染
    document.dispatchEvent(new Event('render-event'))
  },
  render: (h) => h(App)
}).$mount('#app')

```

`router.js`：

> 路由模式 `mode` 设置为 `history` 模式。

```javascript
const router = new VueRouter({
  mode: 'history',
  routes
})
```



效果：以上配置会将 `about` 和 `business` 页面输出到项目的 `/dist` 目录中。

![](media/prerender-spa-plugin 插件输出内容.png)



#### 报错点

- **[prerender-spa-plugin] Unable to prerender all routes!**

`node_modules\prerender-spa-plugin\es6\index.js:60` 中：把`compilerFS.mkdirp`函数改成`compilerFS.mkdir`。

```javascript
 ... 
 // From https://github.com/ahmadnassri/mkdirp-promise/blob/master/lib/index.js
  const mkdirp = function (dir, opts) {
    return new Promise((resolve, reject) => {
      compilerFS.mkdir(dir, opts, (err, made) => err === null ? resolve(made) : reject(err))
    })
  }
 ...
```

#### 缺点

- 当 `routes` 配置项过多时，会造成页面严重卡顿
- `routes` 无法对类似 `/:id` 的动态路由页面进行配置

### vue-meta-info 插件

描述： **基于 Vue2 的插件，可以为组件配置页面的 `title` 标题、`keyword` 关键词、`description` 描述等 SEO 信息。**

#### 安装、下载

```shell
npm install -S vue-meta-info
```

#### 全局引入

```javascript
import Vue form 'vue'
import VueMetaInfo from 'vue-meta-info'

Vue.use(VueMetaInfo)
```

#### 组件配置

`vue-meta-info` 插件为组件提供了 `metaInfo` 配置项：

```javascript
export default {
    name: 'center'.
    metaInfo: {
    	title: '首页', // 页面标题
    	meta: [ // <meta name="keywords" content="This is a Vue app" > 页面 meta 信息
    		{ name: 'keywords',content: 'This is a Vue app' } 
    	],
        link: [ // <link ref="assets" href="http://xxx" /> 页面 link 标签
            { rel: 'assets',href: 'http://xxx' }
        ]
	}
}
```

也可以是动态的，但建议先给一个默认值：

```javascript
export default {
    name: 'center'.
    metaInfo: {
    	title: this.pageName, // 页面标题
    	meta: this.metaArr,
        link: this.links
	},
    data(){
        return {
            pageName: '首页',
            metaArr: [],
            links: []
        }
    },
    mounted(){
        this.pageName = '404'
        this.metaArr = [
            { name: 'keywords',content: 'This is a Vue app' } 
        ]
        this.links = [
            { rel: 'assets',href: 'http://xxx' }
        ]
    }
}
```

## 基本使用

Vue 的 SSR 使用通过 `vue-server-renderer` 库来实现。

```shell
$npm install vue vue-server-renderer --save
```

`vue-server-renderer` 依赖一些 Node.js 原生模块，因此只能在 Node.js 中使用。

```shell
npm install epxress -D
```

### 应用场景

当一个网站需要以下特点时，最好使用 SSR 进行渲染：

- **首屏加载速度快**
- **利于 SEO**

执行过程：

- 在传统的 SSR 应用下是通过 PHP、JSP、ASP 等技术来查库、拼接HTML 字符串操作来实现的服务端渲染操作。
- 而 **Node.js 与 Vue 出现之后，便可以通过在服务端（Node）渲染 Vue 组件模板、解析 HTML 字符串等异步操作全部执行完毕后再将完整的 HTML 字符串文件传回给浏览器，这时浏览器接收到之后立马就可以展示，首屏渲染速度非常快，并开始执行客户端的相关代码，同时当浏览器接收到完整的 HTML 代码后会转换为 SPA 模式，即之后的操作都会由路由来控制页面更新，以此来达到更完美的用户体验**。

### 简单示例

```javascript
// 创建 SSR 渲染服务器
const app = require("express")();
// createRenderer: 工厂函数，用来将传入的 vue 实例转化为解析后的 .html 字符串
const renderer = require('vue-server-renderer').createRenderer()
const Vue = require("vue"); // 引入 Vue 库

// 创建 Vue 实例，语法与客户端解析相同，服务端会在 Node 环境下执行 vue.js 脚本并对其组件进行构建解析，并最后渲染成一个 .html 页面字符串
const page = new Vue({
  data: {
    title: "SSR 渲染",
  },
  template: `<div>{{title}}</div>`,
});

// 当浏览器发送请求时，截取请求并返回对应的 html 内容
app.get("/", async (req, res) => {
  try {
    const html = await renderer.renderToString(page); // 将 Vue 实例组件解析为 HTML 结构并作为字符串返回
    res.status(200).send(html); // <div data-server-rendered="true">SSR 渲染</div>
  } catch (error) {
    console.log(error)
    res.status(500).send("Server Error");
  }
});

app.listen(3000, () => console.log(`Server is running at 3000`));
```

## API 

### createRenderer()

作用：创建一个 Renderer 对象，用于调用对应的 render 函数。

```javascript
const renderer = require('vue-server-renderer').createRenderer()
```

#### renderToString(vm,ctx,cb)

作用：**该函数接受一个 Vue 实例对象，内部会将 new Vue() 选项中的 `template` 结合其他选项进行 render 解析渲染成一个 `.html` 字符串返回**。

参数：

- **`vm`：Vue 实例**
- **`ctx`：this 上下文**
- **`cb(err,data)`：回调函数**
  - **`err`：错误对象**
  - **`data`：HTML 字符串**

```javascript
const renderer = require('vue-server-renderer').createRenderer()
renderer.renderToString(page, (err, html) => {
  if (err) {
    res.status(500).send("Server Error");
    return;
  }
  console.log(html) //<div data-server-rendered="true">SSR 渲染</div>
  res.send(`
    <!DOCTYPE html>
    <html lang="en">
      <head><title>Hello</title></head>
      <body>${html}</body>
    </html>
  `);
});
```

注：如果不适用 `cb` 回调函数接受，则返回一个 Promise ，需使用 `async/await` 进行接收。

```javascript
const page = new Vue({
  data: { title: 'SSR' },
  template: `<div>{{title}}</div>`
})

const html = async () => await require('vue-server-renderer').createRenderer().renderToString(page)
// <div>SSR</div>
```

## 构建过程
