# Nuxt

> 2016 年 10 月 25 日，zeit.co 背后的团队对外发布了 Next.js，一个 React 的服务端渲染应用框架。几小时后，与 Next.js 异曲同工，一个基于 Vue.js 的服务端渲染应用框架应运而生，我们称之为：Nuxt.js。
>
> 中文官网：https://nuxt.com.cn/

## 介绍

Nuxt 是一个基于 Vue 的开源**全栈框架**，采用 **客户端与服务端渲染都能运行的特殊方式**；它专用于构建高性能、类型安全且适用于生产环境的**全栈 Web 应用程序**，它通过**抽象化传统CS【客户端/服务端】的基础架构，简化了开发流程**，并提供了强大的相应功能支持。

> 也就是说，开发者可以通过 Nuxt 同时编写前后端代码来实现一个全栈 Web 项目。

### 核心功能与优势

- **服务端渲染 (SSR)** ： Nuxt.js 的核心功能之一。 Nuxt.js 默认预设了利用 Vue.js 开发 SSR 服务端渲染的应用所需要的各种配置，支持开发者零配置开启 SSR，无需额外配置服务器。
- **基于文件的路由：** 根据你的 [`pages/` 目录结构](https://nuxt.com.cn/docs/guide/directory-structure/pages) 定义路由，使得应用组织更简单，避免手动配置路由的麻烦。
- **自动化与约定**：Nuxt.js 的另一大特点。它通过基于文件的路由、代码分割和自动导入等机制，减少了重复性任务，让开发者专注于功能实现。
- **自动导入：** 在各自目录编写 Vue 组合函数和组件，无需显式导入，享受摇树优化和优化后的 JS 包。
- **数据获取工具：** Nuxt 提供组合函数，支持 SSR 兼容的数据获取及多种策略。
- **零配置 TypeScript 支持**：使开发者无需深入学习 TypeScript 即可编写类型安全的代码，同时享受自动生成的类型提示。
- **模块化架构**：允许通过插件和第三方服务扩展功能，满足不同项目需求。
- **灵活开发与部署**：Nuxt.js 提供了强大的开发工具和灵活的部署选项。开发中默认使用 **Vite** 或 **Webpack**，支持热模块替换 (HMR)。生产环境下，Nuxt 的 **Nitro 引擎** 可将应用构建为轻量级输出，支持部署到 **Node.js**、**Serverless**、**边缘渲染** 或 **静态环境**。
  - 通过 `npx create-nuxt-app` 命令，开发者可以快速创建一个 Nuxt 项目，并根据需求选择 SSR 或 SPA 模式

Nuxt.js 非常适合需要高流量和良好 SEO 的项目，如博客、官网和电商平台。而对于管理后台等 B 端应用，通常无需使用 SSR。

总之，Nuxt.js 是一个功能强大且灵活的框架，适合各种 Web 应用开发需求。

#### 架构组成

Nuxt 由不同的[核心包](https://github.com/nuxt/nuxt/tree/main/packages)组成：

- 核心引擎: [nuxt](https://github.com/nuxt/nuxt/tree/main/packages/nuxt)
- 打包器: [@nuxt/vite-builder](https://github.com/nuxt/nuxt/tree/main/packages/vite), [@nuxt/rspack-builder](https://github.com/nuxt/nuxt/tree/main/packages/rspack) 和 [@nuxt/webpack-builder](https://github.com/nuxt/nuxt/tree/main/packages/webpack)
- 命令行接口: [@nuxt/cli](https://github.com/nuxt/cli)
- 服务器引擎: [nitro](https://github.com/nitrojs/nitro)
- 开发工具包: [@nuxt/kit](https://github.com/nuxt/nuxt/tree/main/packages/kit)

### 抽象化架构概念

> Nuxt的《抽象化传统客户端服务端基础架构，简化了开发流程》是如何体现的？

**Nuxt 在开发者编写的代码 - 底层复杂的客户端、服务端技术之间，抽象化构建了一个 “中间层”**；在 Nuxt 中，开发者只需关注应用的 UI 渲染，编写简洁、统一的 Vue 组件逻辑，而无需关心这些代码是在浏览器还是服务端内运行的。

主要由以下方面体现：

  1、**统一的开发范式：`useAsyncData()` 和 `useFetch()` 统一请求接口数据函数** 

> 在以往普通的Vue SSR方案中，获取并处理数据是比较头疼的问题：
>
> - **SPA 客户端渲染【CSR】：数据要在 `onMounted` 中用 `fetch()` 获取**
> - **SSR 服务端渲染：数据要在 `asyncData` 或 `fetch()` 中通过特殊方式获取**，并且要确保在服务端获取后能 “脱水” 到客户端，防止客户端重新获取【脱水：*把服务端生成的复杂数据结构的字符串转化为能安全传输的 JSON 数据*】
>
> 而 Nuxt 通过提供 **`useAsyncData`** 和 **`useFetch`** 两个组合式函数：
>
> ```html
> <script setup>
> // 这一行代码，在服务端和客户端都会自动、正确地执行
> const { data, pending, error } = await useFetch('/api/products')
> </script>
> ```
>
> 开发者**只要编写一次以上获取数据的逻辑代码**，便**无需管数据是在服务端还是客户端获取**的，Nuxt 框架内部会自动处理。
>
> 当服务端渲染时会获取数据并填充页面，然后将数据序列化发送给客户端。客户端启动时会识别已经存在的数据，**不会**重新获取。从而**让开发者无需为了区分客户端或服务端渲染去编写两套数据处理的适配方案**。【注水】

  2、**抽象化文件路由：`pages/`路由目录**

> 在以往传统的方案中：
>
> - **SPA 客户端渲染【CSR】：需要手动配置视图路由表 => vue-router**
> - **SSR 服务端渲染：需要手动配置 api 路由表 => express.Router()**
>
> 而 Nuxt 通过**以项目文件目录的形式来定义一个项目的 API 路径路由。以 `pages/` 目录作为 API 根路由，它下面的子目录就是子路由**；你只需要在 `pages/` 文件夹下创建 `.vue` 文件，**Nuxt 会根据 `pages/` 目录层级及子目录生成对应的路由表**。
>
> - `pages/index.vue` -> `/`
> - `pages/about.vue` -> `/about`
> - `pages/blog/[id].vue` -> `/blog/:id`
>
> Nuxt内部自动将这层文件结构编译成服务端能够理解的请求处理逻辑，同时也生成客户端路由。**开发者只需关注页面组件本身，完全脱离了路由配置的复杂性**。

  3、**环境同构 API - 跨平台抽象化：`server/api/` 统一 Api 目录** 

> 在以往的 Vue SSR 方案中，开发者需自己搭建SSR，并且要深入理解 Node.js 的 `req/res` 请求/响应对象、Webpack 配置、服务端/客户端入口、中间件逻辑等。
>
> 而 Nuxt 内置了 **`Nitro` 引擎**，开发者可以通过**创建 `server/api` 目录统一处理后端 API 接口**：
>
> ```typescript
> // server/api/hello.get.ts
> export default defineEventHandler((event) => {
>   // 这里的 event 对象是 Nuxt 抽象的，它屏蔽了底层是 Node.js req/res 还是 Cloudflare Workers 的上下文
>   return { message: 'Hello World' }
> })
> ```
>
> **跨平台抽象化**：并且这个 `event` 对象在本地开发（Node.js）、部署到Vercel（Serverless）、部署到Cloudflare Workers（边缘计算）时，都能以相同的方式工作。**开发者无需为不同部署平台编写适配代码**。

  4、**跨上下文的状态管理：`useState()` 统一数据状态定义函数**

> 在服务端渲染中，经常会遇到多个组件共享同一个状态（用户登录信息），但服务器会处理多个用户的请求，不可能用一个全局变量去处理多个用户的数据状态，这样会导致数据污染（用户A看到用户B的数据）。
>
> 于是 Nuxt 推出了 `useState()` 函数：
>
> ```typescript
> const user = useUser() // useUser() 是 useState() 的封装，专门用于获取用户数据
> ```
>
> - `useState()` 函数：会为每个相同路径上下文的 API 请求创建各自的 “命名空间”。确保：
>   - 在服务端：每个用户的请求都有其独立的状态副本，互不干扰
>   - 在客户端：状态在初始页面加载后，变成持久的、响应式的客户端状态
>
> 开发者只需像使用普通  `ref()` 一样使用 `useState()`，无需编写任何服务端隔离逻辑，Nuxt 会自动处理。

对比：

| 开发任务     | 没有Nuxt (手动搭建SSR)                               | 使用Nuxt (抽象化后)                |
| :------- | :--------------------------------------------- | :--------------------------- |
| **数据获取** | 区分 `asyncData`、`fetch`、`mounted`，手动处理"脱水"和"注水" | 统一使用 `useFetch`，自动处理         |
| **路由**   | 手动配置服务端路由 + `vue-router` 客户端路由                 | 只需创建 `pages/` 目录下的 `.vue` 文件 |
| **部署**   | 编写不同的入口文件适配 Node.js / Serverless               | 只需配置 `nitro` 预设，代码不变         |
| **状态共享** | 实现基于请求上下文的复杂存储机制                               | 使用 `useState`，自动隔离           |
| **渲染模式** | 整个应用要么全SSR，要么全CSR                              | 在路由配置中轻松切换 `ssr: false`      |

由此可以得出：**Nuxt 内部的抽象化能让你在写代码时不用区分代码是跑在客户端还是服务端，无需编写相关的适配方案代码。**

具体来说，**开发者只需要使用 Nuxt 提供的统一写法**（`useFetch` 获取数据、`pages/` 目录创建 `.vue`页面生成路由、`server/api` 统一请求接口的数据逻辑处理）。**至于应用数据渲染与获取、应用状态数据的同步、路由配置、项目部署环境的差异...这些底层复杂逻辑都被 Nuxt 这个"抽象层"给内部填平了，开发者只管像写 SPA 应用页面一样写 Vue 组件即可**，这就是 Nuxt 简化开发流程的真实体现。

### Nuxt.js 框架是如何运作的？

Nuxt.js 集成了以下组件/框架，用于开发完整而强大的 Web 应用：

- [Vue 2/3](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fvuejs%2Fvue)
- [Vue-Router](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fvuejs%2Fvue-router)
- [Vuex](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fvuejs%2Fvuex) (当配置了 [Vuex 状态树配置项](https://link.w3cschool.cn/?target=https%3A%2F%2Fwww.nuxtjs.cn%2Fguide%2Fvuex-store) 时才会引入)
- [Vue 服务器端渲染](https://link.w3cschool.cn/?target=https%3A%2F%2Fssr.vuejs.org%2Fen%2F) (排除使用 [mode: 'spa'](https://link.w3cschool.cn/?target=https%3A%2F%2Fwww.nuxtjs.cn%2Fapi%2Fconfiguration-mode))
- [Vue-Meta](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fnuxt%2Fvue-meta)
- ...

另外，Nuxt.js 使用 [Webpack](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fwebpack%2Fwebpack) 和 [vue-loader](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fvuejs%2Fvue-loader) 、 [babel-loader](https://link.w3cschool.cn/?target=https%3A%2F%2Fgithub.com%2Fbabel%2Fbabel-loader) 来处理代码的自动化构建工作（如打包、代码分层、压缩等等）。

### Nuxt3 和 Nuxt2 的区别

- Nuxt3 默认使用 Vite 构建方式，同时也支持 Webpack5
- Nuxt3 内置官方团队自研的服务器引擎：Nitro
- Nuxt3 全面支持 ES6 模块化
- Nuxt3 支持 Vue3 组合式API，同时也兼容 Vue2 选项式 API
- Nuxt3 对 TypeScript 的支持更加完善，提供更好的类型检查和代码补全功能
- Nuxt3 支持自动导入辅助函数、可组合函数和 Vue API，无需显式导入它们
- ...

官网对照表：https://nuxt.com/docs/4.x/getting-started/upgrade

### 渲染模式

常见的渲染模式主要有 CSR 客户端渲染【SPA】 和 SSR 服务端渲染。

#### SPA 单页面应用

SPA （Single Page Application）单页面应用，一般也称为**客户端渲染 CSR**。通俗点来说就是**整个网站由一个 HTML 页面构成，页面中所有的内容都是通过 JavaScript 动态加载和渲染的**；用户在访问 SPA 站点时，页面只有第一次加载会请求资源，**之后的操作都是通过 Ajax 异步请求获取数据并动态更新页面**。

核心理念：**整个应用只有一个 HTML 页面，后续的所有页面切换和内容更新都在浏览器端用 JavaScript 动态完成，无需向服务器请求新页面。**

##### 工作流程

![](media/SPA 工作流程.png)

1. 当用户访问 SPA 站点时，页面会发送第一次请求，服务器会返回一个空白的 HTML 页面及相关的 JavaScript 文件，此时页面会出现首次加载的白屏状态，并开始初始化静态的视图渲染
2. 运行 JavaScript 文件，通过 Ajax 发送异步请求到服务器，服务器返回对应的 JSON 数据，页面通过 JSON 数据完成数据的视图更新

SEO 方面：搜索引擎的爬虫机制本质上是一个页面抓取程序，由于它并不会执行页面中的 JavaScript 文件，所以抓取到的是一个空白的 HTML 页面，这对于网站的 SEO 优化是不利的。

- SPA 的核心优势：

1. **极致的用户体验、接近原生应用**

   - 这是 SPA 最突出的优势。一旦初始资源加载完成，后续交互**几乎没有白屏等待**

   体验差异：在 SPA 中，页面切换更像是在一个应用内"切换视图"，而不是"重新加载页面"。

2. **减轻服务器压力**

   - 计算任务转移到客户端：页面渲染、路由切换、状态管理等消耗 CPU 的操作都在用户设备上完成，服务器只处理数据读写，承受的压力更小，也更容易横向扩展
   - API 服务器与渲染解耦：服务器只需要提供数据接口（JSON），不再负责渲染 HTML 页面。这意味着同一套 API 可以同时服务于 Web 端、移动端、小程序等多个客户端

3. **开发体验提升-前后端彻底分离**

   SPA 架构使得前后端可以真正独立并行开发：

   - **前端**：专注于 UI 组件、交互逻辑、路由、状态管理，使用 Mock 数据即可开发完整功能
   - **后端**：专注于 API 设计、数据库、业务逻辑，只需要保证接口的输入输出正确

   两端通过明确的 API 契约协作，不再像传统 MVC 模式下前端需要等待后端模板环境配置好才能开工。

4. **丰富的客户端能力**

   SPA 可以充分利用浏览器提供的各种能力，构建出功能丰富的应用：

   - **离线可用**：配合 Service Worker，可以实现完整的离线访问能力
   - **本地存储**：使用 IndexedDB、localStorage 缓存大量数据，减少网络请求
   - **推送通知**：无需打开页面即可接收消息提醒
   - **后台同步**：网络恢复后自动提交之前失败的操作
   - ...

   这些都是传统多页应用难以做到的

- SPA 存在的问题：

1. **首屏加载慢**：加载大量的 JavaScript 、CSS 文件；用户看到的是白屏，直到 JS 执行完毕，导致用户留存率下降
2. **SEO 不友好**：搜索引擎爬虫抓取到的是空的 `<div id="app"></div>`，没有实际内容；内容型网站（博客、电商）难以被搜索到
3. **内存占用高**：会在客户端内存中缓存大量数据

#### SSR 服务端渲染

SSR（Server Side Render）是一种**将服务端渲染和客户端渲染结合起来的技术**，它**可以在服务端生成完整的 HTML 代码，并将其完发送给客户端**。

简单来说，就是**网页的 HTML 结构是在服务器上生成好，然后完整地发送给浏览器的**。

##### 工作流程

![](media/SSR 工作流程.png)

1. 当用户访问SSR 站点时，页面发送第一次请求，服务端会返回一个已经渲染好的、完整的 HTML 页面，页面不会出现白屏状态
2. 后台下载 JavaScript 文件，并完成一些数据视图的补充

SEO 方面：搜索引擎爬虫抓取的是完整的 HTML 内容，而非空壳，对于 SEO 是友好的。

总结：**SSR 就是服务器帮你提前把页面"画好"再发给浏览器，让用户更快看到内容，也让搜索引擎能读懂你的页面。**

- SSR 的核心优势：

1. **更快的首屏加载**
   - 用户不需要等待 JS 下载和执行就能看到内容，尤其适合网络慢或设备性能差的场景。
2. **更好的 SEO（搜索引擎优化）**
   - 搜索引擎爬虫抓取的是完整的 HTML 内容，而非空壳。这对电商、博客、新闻等内容型网站至关重要。
3. **更好的社交媒体分享**
   - 当链接被分享到微信、Twitter 等平台时，爬虫能正确抓取页面标题、描述和缩略图。

- SSR 存在的问题：

1. **服务器压力**：页面渲染从客户端转为服务端，每个请求都会消耗服务器CPU资源
2. **开发复杂度提升**：开发者需要额外处理客户端/服务端的环境差异（如 `window`对象只在浏览器中存在）
3. **TTFB 可能变慢**：服务端需要先渲染好 HTML 内容才能返回，第一个字节到达的时间可能比纯静态文件要慢

- 在 Nuxt 中的 SSR：

- 对比 SPA：

| 渲染方式              | 过程                                                         | 用户体验                         |
| :-------------------- | :----------------------------------------------------------- | :------------------------------- |
| **SPA（客户端渲染）** | 浏览器收到一个空壳 HTML → 下载 JS → 执行 JS → 生成页面内容   | 白屏几秒钟，然后突然闪现完整页面 |
| **SSR（服务端渲染）** | 浏览器直接收到完整的 HTML → 立即显示页面内容 → 后台下载 JS 补充交互 | 页面内容快速显示，无白屏等待     |

##### 总结对比

| 维度           | SPA              | 传统多页应用     | SSR（服务端渲染）    |
| :------------- | :--------------- | :--------------- | :------------------- |
| **首屏速度**   | 慢（需等 JS）    | 快               | 快                   |
| **页面切换**   | 瞬间，无白屏     | 刷新重载         | 取决于是否注水完成   |
| **SEO**        | 差               | 好               | 好                   |
| **服务器压力** | 小               | 大（需渲染页面） | 大（每个请求都渲染） |
| **离线能力**   | 强               | 弱               | 弱                   |
| **适用场景**   | 后台、工具类应用 | 传统网站         | 内容型、电商类应用   |

#### Nuxt 的优势

##### Universal Render 通用渲染

Nuxt 作为一个同时支持客户端渲染与服务端渲染的现代框架，支持不同的渲染模式，包含**通用渲染**、**客户端渲染**及**混合渲染**，这也是它的优势所在。

默认情况下，Nuxt 使用**通用渲染（也叫 同构渲染）**来提升用户体验、性能并优化搜索引擎索引。

- 通用渲染：**指的是页面的渲染工作同时进行在客户端和服务端，也可以理解为是 SSR 服务端渲染和 CSR 客户端渲染的结合**。

  > 对于 SSR ，Nuxt 都是预设了默认配置的，即默认支持 SSR 渲染模式，开发者可以在 Nuxt 项目中零配置开启 SSR。你只需要：
  >
  > 1. 像写普通 Vue 组件一样写页面
  > 2. 用 `useFetch` 获取数据
  > 3. Nuxt 自动在服务端渲染好 HTML 并发送给浏览器
  >
  > 你不需要手动搭建 Node.js 服务器、配置 webpack 入口、处理数据脱水和注水，这些都已被 Nuxt 抽象和简化。

###### 工作环境

Nuxt 的**服务端是 Node.js 开发服务器（可以在 IDE 终端查看服务端渲染的执行日志）**，**客户端是浏览器（查看 console 控制台日志）**。

| 特征          | 服务端 (Server)                  | 客户端 (Client)                  |
| :---------- | :---------------------------- | :---------------------------- |
| **运行位置**    | Node.js 环境（IDE 终端）            | 浏览器环境                         |
| **日志输出**    | IDE 终端 / 命令行                  | 浏览器 DevTools Console          |
| **全局对象**    | `import.meta.server` 为 `true` | `import.meta.client` 为 `true` |
| **可访问 API** | 文件系统、数据库、内部 API               | DOM、window、localStorage       |
| **生命周期**    | 请求时执行一次                       | 水合后持续运行                       |

###### 工作流程

![](media/通用渲染 工作流程.png)

通用渲染模式主要分为两步进行：

1. **服务端 SSR**：

   1. **当浏览器请求了 URL 之后，Nuxt 会在服务器环境中运行 JavaScript 代码（Vue.js），并返回一个完整渲染好的 HTML 页面给浏览器**；

   2. **接着客户端接收并解析 HTML 文件渲染到浏览器上显示的同时，后台会自动重新下载并运行 JavaScript 文件**

      > 此时用户是可以看到页面，并对页面进行滚动、点击...等操作的

2. **客户端注水 Hydration**：**JavaScript 文件下载完毕后，Vue.js 会接管 HTML 文档，对其进行响应式状态的初始化、组件视图渲染、交互式事件的处理等等逻辑**，这个过程就叫做**注水激活 Hydration**，即往一个空空的 HTML 页面中注入相关的状态数据、事件等。

优点：

- 首屏渲染速度更快
- SEO 友好
- 减轻客户端压力

通用渲染非常灵活，几乎适用于所有应用场景，特别适合内容导向型网站：博客、营销网站、作品集、电商及市场平台。

##### Hybrid Render 混合渲染

Nuxt 的混合渲染模式**允许针对不同的路由使用不同的缓存策略**，借助 **路由规则** 决定**服务器如何响应特定 URL 的请求**。

也就是说：在 Nuxt 项目中，开发者可以在 `nuxt.config.ts` 配置文件中通过 `routeRolus` 配置选项**为不同 URL 路由的页面切换不同的渲染模式**。

`nuxt.config.ts`：

```typescript
export default defineNuxtConfig({
  routeRules: {
    // 首页于构建时预渲染
    '/': { prerender: true },
    // 产品页面按需生成，后台重新校验，缓存直到 API 响应变化
    '/products': { swr: true },
    // 产品详情页按需生成，后台重新校验，缓存 1 小时（3600 秒）
    '/products/**': { swr: 3600 },
    // 博客首页按需生成，后台重新校验，CDN 缓存 1 小时（3600 秒）
    '/blog': { isr: 3600 },
    // 博客文章页按需生成一次，直到下一次部署，CDN 缓存
    '/blog/**': { isr: true },
    // 管理后台仅客户端渲染
    '/admin/**': { ssr: false },
    // API 路由加上跨域请求头
    '/api/**': { cors: true },
    // 旧页面重定向
    '/old-page': { redirect: '/new-page' }
  }
})
```

###### 路由规则

可用属性如下：

- `redirect: string` ： 定义服务器端重定向。
- `ssr: boolean` ：禁用部分应用区域的服务器端渲染，仅在浏览器渲染（`ssr: false`）。
- `cors: boolean` ：自动添加 CORS 请求头（`cors: true`），可用 `headers` 自定义。
- `headers: object` ：为应用区域添加自定义请求头，例如静态资源。
- `swr: number | boolean` ：添加缓存响应头，在服务器或反向代理端缓存一段 TTL（存活时间）。Nitro 的 `node-server` 预设支持完整响应缓存。TTL 过期后，将返回缓存内容，同时后台重新生成。当为 `true` 时，添加 `stale-while-revalidate` 头且无 MaxAge。
- `isr: number | boolean` ：与 `swr` 功能类似，同时支持 CDN 缓存（目前仅 Netlify 和 Vercel）。为 `true` 时，内容在 CDN 中缓存直到下一次部署。
- `prerender: boolean` ：在构建时预渲染路由，包含为静态资源。
- `noScripts: boolean` ：禁止渲染 Nuxt 脚本和 JS 资源提示。
- `appMiddleware: string | string[] | Record<string, boolean>` ：指定哪些中间件应在 Vue 应用部分运行（不包括 Nitro 路由）。

路由规则会优先自动应用到部署平台本地规则，以实现最佳性能（目前支持 Netlify 和 Vercel）。



## 开始使用

### 安装、下载

> 前提：Node.js 20 + 版本

可以通过以下两个指令来安装并初始化 Nuxt 项目：

- `npm`

```shell
npm create nuxt <project name>
```

- `npx`

```bash
npx nuxi@latest init <project name>
```

这两个命令根据用户所选择的命令行选项去初始化并安装好一个最新版本的 Nuxt 项目模板。

安装完后，接着便可以通过 **`npm run dev -- --o`** 命令来运行本地开发环境并自动打开浏览器查看项目。

> 注：在 Nuxt 项目启动时，由于它是 **客户端与服务端 同构渲染**的全栈项目，所以会额外构建服务端的代码。

#### 项目模板选项

在执行 `npm create nuxt` 命令时，命令行面板会出现 4 个选项分别代表**不同类型的项目模板生成**，决定了创建好的项目里会包含哪些预置代码和依赖。

![](media/项目模板选项.png)

| 模板选项          | 适用场景                              | 主要包含内容                                                                                   |
| :------------ | :-------------------------------- | :--------------------------------------------------------------------------------------- |
| `content`     | 想要快速搭建一个博客、文档站或内容驱动的网站            | 预置了 `@nuxt/content` 模块，可以直接解析 Markdown、CSV 等文件，并提供 Vue 组件来渲染它们。                          |
| **`minimal`** | 绝大多数通用 Web 应用的起点。官方推荐，最灵活、干净的基础模板 | 这是 **Nuxt 4** 的最小化基础模板。只包含最核心的 Nuxt 框架，没有任何额外的功能和 UI 库，方便你按需添加。                          |
| `module`      | 想要开发一个可以复用或发布的 **Nuxt 模块**        | 这是一个为**模块作者**准备的开发模板。它包含了开发、测试和发布 Nuxt 模块所需的全套工具链和目录结构（如 `src` 源码目录、`playground` 测试目录等）。 |
| `ui`          | 想快速开发一个使用了官方 **Nuxt UI** 组件库的应用   | 预置了 `@nuxt/ui` 模块，这是一套基于 Tailwind CSS 的现代 Vue 组件库，安装后即可直接使用。                             |

如果第一次使用 Nuxt 或只是想创建一个新应用，直接按回车选择 **`minimal`** 就是最佳选择。

#### 额外依赖安装

在安装到最后，会出现一个 `Would you like to browse and install modules?`提示，它表示**是否要立即为你的新项目安装一些额外的 Nuxt 模块？**

![](media/额外依赖安装.png)

这是官方脚手架提供的一个便捷功能。在项目文件创建完成后、安装基础依赖之前，它会给你一个机会，一次性选好你需要的常用扩展包

当选择了 Yes 之后，命令行面板会出现一个搜索列表，你可以进行：

- **搜索与浏览**：输入关键词（如 `pinia`、`i18n`）来查找你需要的模块。
- **选择并安装**：勾选你想要的模块，脚手架会自动为你处理后续的所有事情。

选择完之后，Nuxt 会将所选的依赖与基础依赖合并下载、安装，最后添加到 `nuxt.config.ts` 文件的 `modules` 数组里。

### 项目目录结构

一个最基础的 Nuxt 项目，主要包含以下目录结构：

![](media/项目目录结构.png)

Nuxt 项目的目录结构从概念上主要分为三部分：

#### app 客户端板块

**`app/` 目录：客户端应用源代码**

> 视图部分

- **`app.vue`：项目应用的页面根组件入口**
  - 默认包含 `<NuxtRouteAnnouncer />`  和 `<NuxtWelcome />` 内置组件
- **`layouts/`：布局组件**
- **`pages/`：页面组件**
  - Nuxt 会根据 `pages/` 目录结构生成对应的客户端路由。如 `pages/dash/index.vue` -> `/dash`
- **`components/`**：存放项目中所需的 **Vue 自定义组件**【自动导入】

> 逻辑部分：

- **`middleware/`**：存放页面路由过滤的**中间件工具函数**。例如 `auth.ts` 路由认证工具函数
- **`composables/`**：存放项目中所需的 **hooks 组合式函数**【自动导入】
- **`utils/`**：存放项目中所需的**工具函数**【自动导入】
- **`plugins/`**：存放项目中所需的**全局插件工具**

> 资源部分：

- **`assets/` 目录**：**存放需要 Vite/Webpack 构建工具编译的CSS、图片资源文件**
  - 存放 CSS、SCSS、需要 Webpack/Vite 处理的图片
  - 通过 `~/assets/` 引用
  - 可以被优化、压缩、哈希化

#### server 服务端板块

**`server/`**目录：**服务端源代码**，支持 Nitro 服务器引擎

- **`api/` **：**API 路由**
  - Nuxt 会**根据 `api/` 文件目录结构生成对应的 API 请求接口路径**，与 `pages/` 目录同理。示例：`server/api/hello.ts` → 访问 `/api/hello`


- **`middleware/` **：**服务端中间件**
- **`routes/`**：**服务端路由**

#### 通用板块

- **`.nuxt/` 目录**：**自动生成的构建目录缓存（不要手动修改）**
  - 运行 `nuxt dev` 时自动生成，包含项目所需的 TS 类型定义文件和构建产物

- **`public/` 目录**：**存放项目中不会变动的静态资源目录**
  - **静态资源文件会直接映射到网站根路径**。例如：`public/images/logo.png` → 访问 `/images/logo.png`
- **`nuxt.config.ts` 核心配置文件：定义模块、运行时配置、构建选项等**

#### ~/ 根目录路径别名

Nuxt4 提供一个 **`~/` 文件路径别名**，默认情况下，`~/` 指向 `app/` 目录。即 `~/app/components` = `项目根目录/app/components`。

若想修改 `~/` 路径别名的指向，可以修改 `nuxt.config.ts` 文件中的 **`srcDir`** 选项配置：

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  srcDir: 'app', // Nuxt4 默认，指向根目录下的 app/ 目录
    
  srcDir: '.', // 改为 指向根目录路径
})
```

### 静态资源处理

#### public/ 目录

Nuxt 对于项目中静态资源的存储主要放在 `/public` 目录下，它相当于是一个根路径，

在 Nuxt 应用启动后**会原封不动的把 `public/`目录下的资源存放在服务器下**，客户端可以通过 `localhost:3000/xx.zz` 公开访问静态资源。

```vue
<template>
  <img src="/img/nuxt.png" alt="探索 Nuxt" />
</template>
```

#### app/assets/ 目录

作用：用于存放需要**被 `vite` 、`webapck` 构建工具进行编译处理的资源文件**。如 `css`、`sass`、`less` 样式文件、图片资源等...

在 Nuxt 应用代码中，可以通过 **`~/assets/`** 路径别名引用位于 `app/assets/`目录中的文件。

##### 图片资源

```vue
<template>
  <img src="~/assets/img/nuxt.png" alt="探索 Nuxt" />
  <img :src="Favicon" alt="favicon" />
</template>

<script setup lang="ts">
import Favicon from "~/assets/img/favicon.ico"; // 引入 app/assets/ 目录下的资源
</script>
```

##### 样式处理

Nuxt 的样式处理分为很多种情况，主要有引入本地/外部样式表、CSS 预处理器、CSS 框架 或 Nuxt 模块来为应用添加样式。

###### 引入本地样式表

若是项目本地的样式表（自定义、`npm` 下载），直接通过 **`import`** 和 **`@import`** 引入使用即可。

```vue
<script>
// 使用静态导入以确保服务端兼容性
import '~/assets/css/first.css'; // 引入本地自定义样式表
    
import 'animate.css'; // 引入 npm 下载到本地的样式表
</script>

<style>
@import url("~/assets/css/second.css");

@import url("animate.css");
</style>
```

###### 全局样式表

可以通过 `nuxt.config.ts` 文件中配置 **`css`** 选项来引入一个或多个**全局样式表**：

```typescript
export default deinfeNuxtConfig({
    css: ['~/assets/main.css', 'animate.css']
})
```

Nuxt 会**将 `main.css`、`animate.css` 注入到所有页面文件中使用**。

###### 引入外部样式表

Nuxt 引入外部链接的样式表有 2 种方式：

- 在 `nuxt.config.ts` 中的 **`app.head` 选项中配置 `link` 元素的属性**：

```typescript
export default defineConfig({
    app: {
        head: {
            link: [
                { rel: 'stylesheet', href: 'https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css' }
            ]
        }
    }
})
```

> 以上配置会**在 HTML 中的 `<head/>` 标签下添加一个 `link` 标签**。
>
> 除此之外，还可以配置 `<title/>`、`<meta/>` ...等标签
>
> ```typescript
> // https://nuxt.com/docs/api/configuration/nuxt-config
> export default defineNuxtConfig({
>   app: {
>     // 动态向 <head/> 标签内追加 <title>、<meta/>、<link/> 标签
>     head: {
>       title: "Nuxt3",
>       meta: [
>         { charset: "utf-8" },
>         { name: "viewport", content: "width=device-width, initial-scale=1" },
>       ],
>       link: [
>         {
>           rel: "stylesheet",
>           href: "https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css",
>         },
>       ],
>     },
>   },
> });
> ```
>
> ![](media/app.head 配置动态追加 HTML 标签.png)

- **`useHead()`** ：Nuxt 提供的组合式函数，用于**动态创建并追加一个 `<head/>` 标签内的 HTML 元素**。

```typescript
useHead({
  link: [
    {
      rel: "icon",
      type: "image/x-icon",
      href: "/favicon.ico",
    },
    {
      rel: "stylesheet",
      href: "https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css",
    },
  ],
});
```

结果：往 `<head/>` 标签内追加一个 `ref="icon"` 属性、一个 `ref="stylesheet"` 属性的 `<link/>` 标签。



### 自动导入

自动导入 Auto Imports 是 Nuxt 中一大特色，它指的是 **Nuxt 会自动导入某些 API，不需要我们手动 `import` 显式导入使用**：

- **Vue API** ：Vue3 常见的 `ref/reactive/computed` ... 都会被自动导入，我们直接使用即可

  ```vue
  <script setup lang="ts">
  const count = ref(1) // ref 是自动导入的
  </script>
  ```

- Nuxt 根据**约定优于配置**的原则，将存放在 `app/` 目录下这 3 个子目录下的内容均会被自动导入：

  - **`components/` Vue 子组件**
  - **`composable/` Hooks 组合式函数**
  - **`utils/` 工具函数**

- 内置函数：例如 `useFetch()`、`useAsyncData()`... 等 Nuxt 内置的函数都是自动导入的，直接使用即可

  ```vue
  <script setup lang="ts">
  /* useFetch() 是自动导入的 */
  const { data, refresh, status } = await useFetch('/api/hello')
  </script>
  ```

#### #imports 显式导入

Nuxt 提供 **`#imports` 别名**，您可以通过它**显式导入自动导入的内容**，以满足需要时的引用：

```typescript
import { ref, computed } from '#imports'

const count = ref(1)
const double = computed(() => count.value * 2)
```

#### imports 自动导入配置

`nuxt.config.ts` 提供了 `imports` 选项用于设定自动导入的相关规则配置：

##### 禁用自动导入

-  **`imports.autoImport: false`**

作用：**Nuxt 中默认自动导入的 Vue API、组合式函数都需要通过 `#imports` 别名手动导入了**

```json
export default defineNuxtConfig({
  imports: {
    autoImport: false
  }
})
```

##### 部分禁用自动导入

-  **`imports.scan: false`**

作用：

- 框架函数如 `ref`、`computed`、`watch` 等仍可免手动导入使用。
- **自定义代码（如组合函数）则需在文件中手动导入**

```json
export default defineNuxtConfig({
  imports: {
    scan: false
  }
})
```



#### 实现原理

Nuxt 是**通过监听项目文件的改动 **从而将新增的 `.vue` 组件、Hooks 组合式函数... 这些文件**自动追加到 `.nuxt/` 目录下对应的 `.d.ts` 类型声明文件**，从而实现类型自动导入的功能。

例如：

- /components 组件

> `app/components` 目录下新增了 `HelloWorld.vue` 文件。
>
> 对应的 **`.nuxt/components.d.ts`** 文件就会追加相关的类型声明，从而实现自动导入的功能：
>
> ![](media/.nuxt目录下component.d.ts 文件.png)

- `composables` Hooks 组合式函数：

> `app/composables` 目录下新增了 `useKeyPress.ts` 文件，并通过 `export` 导出了相关 Hooks 函数。
>
> `app/composables/useKeyPress.ts`：
>
> ```typescript
> const useKeyPress = (key: string, callback: () => void) => {
>   function handleKeydown(event: KeyboardEvent) {
>     if (event.key === key) {
>       callback();
>     }
>   }
> 
>   onMounted(() => {
>     window.addEventListener("keydown", handleKeydown);
>   });
> 
>   onUnmounted(() => {
>     window.removeEventListener("keydown", handleKeydown);
>   });
> };
> 
> export default useKeyPress;
> ```
>
> 对应的 **`.nuxt/imports.d.ts`** 文件就会追加相关的类型声明，从而实现自动导入的功能：
>
> ![](media/.nuxt目录下imports.d.ts 文件.png)

注意：**如果新增的 Vue 子组件 和 Hooks 组合式函数，在使用时没有正确的自动导入，那么就运行 `npm run dev` 重启一次开发服务器，让 Nuxt 重新排查一遍项目目录，使其重新生成对应的 `.d.ts` 类型声明文件**。

#### 使用规则及解决方案

Nuxt 的自动导入是有约定规则的，必须符合以下规范才能被自动导入：

##### composables/ 目录规则

> 差异：
>
> - **Nuxt3：`composables` 目录是存放在根目录的。即 `/composables`**
> - **Nuxt4：`composables` 是存放在 `app/` 目录下的。即 `app/composables`**

描述：Nuxt **默认只扫描 `composables/` 目录的顶层文件**，不会自动扫描子文件夹里的文件。即：

> - ✅ `composables/useFoo.ts` → **会被自动导入**
> - ✅ `composables/index.ts` → **会被自动导入**
> - ❌ `composables/nested/utils.ts` → **不会被自动导入**
> - ❌ `composables/services/useApi.ts` → **不会被自动导入**

###### 子文件函数导出解决方案

- **通过 `index.ts` 统一导出**：在 `composables/index.ts` 中集中导出子文件夹里的函数

```typescript
// composables/index.ts
export { useApi } from './services/useApi'
export { formatDate } from './utils/date'

// # 通过 export default 导出的，imports.d.ts 会以 import { default as useApi } 方式导入
// # 通过 export {} 导出的，imports.d.ts 会以 import { useApi } 导入
```

- **修改 `nuxt.config.ts` 配置文件，让 Nuxt 扫描更深层的目录**

```json
export default defineNuxtConfig({
  imports: {
    dirs: [
      '~/composables',           // 保留顶层扫描
      '~/composables/**',        // 扫描所有子文件夹
    ]
  }
})
```

##### components/ 目录规则

> 差异：
>
> - **Nuxt3：`components` 目录是存放在根目录的。即 `/components`**
> - **Nuxt4：`components` 是存放在 `app/` 目录下的。即 `app/components`**

- 基础规则：**文件名 / 文件夹名即组件名**。以下两种方式是一致的：

  ```
  app/components/
  ├── Button.vue              # → <Button />
  ├── UserCard.vue            # → <UserCard />
  └── TheHeader.vue           # → <TheHeader />
  ```

  ```
  app/components/
  ├── Button/index.vue              	  # → <Button />
  ├── UserCard/index.vue                # → <UserCard />
  └── TheHeader/index.vue               # → <TheHeader />
  ```

###### 子目录组件命名规则

当**一个表示组件的目录下面还创建了子目录的组件**，该子组件会**自动以目录名作为组件名前缀**，从而**拼接出一个子组件名**。

```
app/components/
├── HelloWorld/
│   └── index.vue        # → <HelloWorld />
│   └── Sun/
│   	└── index.vue    # → <HelloWorldSun />
```

对应的 `imports.d.ts` 会生成：

```typescript
export const HelloWorld: typeof import("../app/components/HelloWorld/index.vue")['default'] // 父组件
export const HelloWorldSun: typeof import("../app/components/HelloWorld/Sun/index.vue")['default'] // 子组件
```

**注意**：这种前缀机制是**自动的**，不能直接使用 `<Sun />`，必须使用 `<HelloWorldSun />`。

同理，当多层嵌套时，前缀会**累加**（所有父目录名都用上）：

```
app/components/
└── admin/
    └── dashboard/
        └── Stats.vue      # → <AdminDashboardStats />
```

###### 禁用组件名前缀机制

如果不想使用自动前缀，可以在 `nuxt.config.ts` 文件中的 **`components`** 选项配置：

-  **`components: [{ path: '', prefix: "" }]`** 

  表示 **`components/<path>` 目录下的子组件，不对其添加目录名前缀，直接使用文件名作为子组件名**。

```json
// nuxt.config.ts
export default defineNuxtConfig({
  components: [
    {
      path: '~/app/components',
      pathPrefix: false,  // 禁用自动添加目录前缀
    }
  ]
})
```

配置后：

```
app/components/
├── HelloWorld/
│   └── index.vue        # → <HelloWorld />
│   └── Sun/
│   	└── index.vue    # → <Sun /> 不再需要前缀
```

###### 自定义组件名前缀

开发者也可以通过 `components` 选项中的 `prefix` 子选项自定义子组件名的前缀规则：

-  **`components: [{ path: '', prefix: 'xx'}]`** 

  表示 **`components/<path>` 目录下的子组件，使用 xx 作为子组件名前缀**。

```json
// nuxt.config.ts
export default defineNuxtConfig({
  components: [
    {
      path: '~/app/components/ui',
      prefix: 'Ui',        // 自定义前缀
    },
    {
      path: '~/app/components/forms',
      prefix: 'Form',
    }
  ]
})
```

结果：

```
app/components/ui/
└── Button.vue            # → <UiButton />

app/components/forms/
└── Input.vue             # → <FormInput />
```

###### 自定义添加扫描组件目录

默认情况下，**Nuxt 只会扫描 `app/components` 目录下的组件并自动导入**，我们也可以通过 `nuxt.config.ts` 配置文件中的 **`components` 选项自定义添加其他目录的子组件进行自动导入**。

- **`components: ['xxx']`**
- **`components: { dirs: ['xxx'] }`**

作用：**声明组件扫描目录，可以配置多个目录，nuxt 会自动扫描这些目录下的组件，并注册到全局**

```json
// nuxt.config.ts
export default defineNuxtConfig({
  components: [
    '~/app/components',           // 默认
    '~/shared/components',        // 自定义目录
    { 
      path: '~/libs/ui', 
      prefix: 'Ui' 
    }
  ]
})
```

###### 禁用自动导入组件

- **`components: { dirs: [] }`**

作用：**该配置会禁用 `~/componnets` 目录下所有组件的自动导入**。

```json
export default defineNuxtConfig({
  components: {
    dirs: []
  }
})
```



# app/ 客户端

Nuxt 规定客户端的所有源代码都放在 `app/` 目录下。

## 视图

Nuxt 提供了多个组件层来实现应用用户界面，页面视图的组成主要分为 4 个部分，分别对应不同的目录/文件。

Nuxt 项目的视图组成架构：

![](media/视图组成.png)

### app.vue 根组件

Nuxt 应用的**根组件**和**入口文件**，可以把它理解成整个应用的“骨架”，所有页面都在这个骨架里渲染。相当于 Vue 应用的 `App.vue`。

在 `app.vue` 这个主组件中，可以作为一个普通组件渲染视图，也可以作为 `pages/`、`layouts/` 的页面视图渲染入口。

### components 复用组件

大多数组件是**用户界面的可复用片段**，例如按钮和菜单。

在 Nuxt 中项目，可以在 `components/` 目录中创建这些组件，它们将在整个应用中自动可用，无需显式导入。

### pages 页面路由

在 Nuxt 中，`pages/` 目录中的每个文件代表一个不同的页面路由，即**采用文件的层级形式来表示访问页面的 route 路由**。

描述：要使用页面，需创建 `pages/index.vue` 文件，并**在 `app.vue`中添加 `<NuxtPage />` 组件**（或删除 `app.vue` 以使用默认入口）。也可以通过在 `pages/` 目录中添加新文件来创建更多页面及其对应的路由。

内部采用 `vue-router` 来实现这个模式，即 **`pages/` 相当于 `routes`、 `<NuxtPage/>` 相当于 `<router-view />`**。

### layouts 布局

布局是**围绕 page 页面的包装器**，包含**多个页面共用的组件视图**，例如头部和底部显示。

描述：**布局组件内部使用 `<slot />` 组件来显示Pages页面内容**，其他的部分则是页面可复用内容【骨架】。

- 使用 **`layouts/default.vue`** 文件将作为默认布局。
- **自定义布局**可以通过 **`definePageMeta()`** 函数进行设置页面元数据。

## Pages 页面路由机制

在 Nuxt 中，**采用基于文件系统的形式来定义路由系统**，并**以 `pages/` 作为根目录来体现**。

### pages/ 页面目录

描述：**`pages/` 目录：主要存放的是路由对应的主页面 `.vue` 文件**。

Nuxt 会**将 `pages/` 目录下的所有层级关系（文件夹/ `.vue`文件）都自动生成为对应的路由**，即**将文件的层级形式映射为页面的 route 路由**。

> 【文件路径 ==> 路由映射】

例如：

| 文件路径                   | 生成的路由         | 访问 URL                      |
| :--------------------- | :------------ | :-------------------------- |
| `pages/index.vue`      | `/`           | `localhost:3000/`           |
| `pages/about.vue`      | `/about`      | `localhost:3000/about`      |
| `pages/contact.vue`    | `/contact`    | `localhost:3000/contact`    |
| `pages/blog/index.vue` | `/blog`       | `localhost:3000/blog`       |
| `pages/blog/first.vue` | `/blog/first` | `localhost:3000/blog/first` |

### <.NuxtPage /> 渲染入口

在 `pages/` 目录中定义好项目的页面文件之后，便需要**在根组件 `app.vue`中添加 `<NuxtPage/>` 组件**作为**页面路由的视图渲染出口**。

可以理解为：**`pages/` 相当于 `routes`、 `<NuxtPage/>` 相当于 `<router-view />` 占位符**。

`app.vue`：

```vue
<template>
  <div>
    <!-- 其他内容 -->
    <NuxtPage /> <!-- 路由视图的占位符 -->
    <!-- 其他内容 -->
  </div>
</template>
```

注：**`<NuxtPage />` 组件相当于一个 route 路由的页面渲染占位符，只会渲染 `pages/` 目录下的 `.vue` 文件，其他部分不影响**。

#### 传递 props 给页面

`<NuxtPage/>` 组件也可以传递 `props` 给路由页面：

```vue
<!-- app.vue -->
<template>
  <div>
    <!-- 传递静态值 -->
    <NuxtPage :page-title="'首页'" />
    
    <!-- 传递动态值 -->
    <NuxtPage :user-id="userId" />
  </div>
</template>
```

页面组件通过 **`defineProps()`** 声明并接收：

```vue
<!-- pages/index.vue -->
<script setup>
// 接收 props
const props = defineProps<{ pageTitle: string; userId: number }>()
console.log(props.pageTitle)  // '首页'
</script>
```

#### <NuxtLoadingIndicator./> 页面加载进度条

`<NuxtLoadingIndicator>` 是 Nuxt 内置的**页面加载进度条组件**，用于在**路由切换**时显示顶部进度条，提升用户体验。

```vue
<!-- app.vue -->
<template>
  <div>
    <!-- 添加全局加载进度条 -->
    <NuxtLoadingIndicator />
    
    <NuxtPage />
  </div>
</template>
```

配置选项：

```vue
<template>
  <NuxtLoadingIndicator 
    :color="'#42b983'"      <!-- 进度条颜色 -->
    :height="3"              <!-- 进度条高度（px） -->
    :duration="2000"         <!-- 进度动画持续时间（ms） -->
    :throttle="200"          <!-- 显示延迟（ms） -->
  />
</template>
```



### 动态路由

动态路由指的是动态的 `url`路径，如 `/user/123` 的 `/123` 是可以变化的，它就是动态路由。

#### [id] 基本动态路由

- **使用 `[id]` 来命名一个 `.vue` 文件或目录**，则表示**一个`/[id]`动态路由**，其中 **`id` 为路由参数，可以是其他字符命名**。

```
pages/
└── users/
    └── [id].vue
└── article/
    └── [article-id]/
    	└── index.vue
        └── setting/
            └── [id].vue
```

映射表：

| 文件路径                                      | 生成的路由                        | 访问 URL                   |
| :-------------------------------------------- | :-------------------------------- | :------------------------- |
| `pages/users/[id].vue`                        | `/users/[id]`                     | `/users/123`               |
| `pages/article/[article-id]/`                 | `/article/articleid?`             | `/article/123`             |
| `pages/article/[article-id]/setting/[id].vue` | `/article/articleid?/setting/id?` | `/article/123/setting/456` |

等同于 vue-router ：

```typescript
// router.js
const routes = [
  {
    path: '/users/',
    children: [{
        path: '/:id',
    }]
  },
  {
      path: '/article',
      children: [{
          path: '/:article-id',
          children: [{
              path: '/setting',
              children: [{
                  path: '/:id'
              }]
          }]
      }]
  }
]
```

##### useRoute() 获取参数

Nuxt 集成了 Vue-Router，开发者可以通过 **`useRoute()`** 获取到当前路由的实例，并通过 **`route.params.id`** 来获取动态路由参数。

```typescript
const route = useRoute();

// /users/[id]
const id = route.params.id;

// /article/[article-id]
const articleId = route.params.articleid;
```

#### [...slug] 捕获所有路由

作用：**捕获某个路径下的所有路由**。相当于 vue-router 的 **通配符路由 `*`**。

注意：**`[...slig]` 至少要匹配一个路由**。

例如：匹配 `docs/` 下所有路由路径。

```javascript
pages/
└── docs/
    └── [...slug].vue // 匹配：`/docs/foo`、`/docs/foo/bar`、`/docs/foo/bar/baz`....
└── [...slug].vue // 匹配所有
```

等同于 vue-router：

```typescript
// router.js
const routes = [
  {
    path: '/docs/:pathMatch(.*)*',
    name: 'docs',
    component: () => import('@/views/Docs.vue')
  },
  {
    path: '*',
    name: 'docs',
    component: () => import('@/views/Docs.vue')
  }
]
```

- 获取路由参数：**`route.params.slug` 会返回一个所有匹配到的 URL 数组，以 `/`分割 。`['foo', 'bar']`**。

```typescript
const route = useRoute();
const slug = route.params.slug;
```

#### 嵌套路由

Nuxt 规定通过**同名文件夹 + 同名文件**实现父子路由关系。

- 即**创建一个父组件 `.vue` 文件**，**再创建一个与父组件同名的文件夹 表示 子路由目录**，并在其中定义子路由组件。

```
pages/
├── parent.vue          # 父组件（包含 <NuxtPage />）父路由 /parent
└── parent/
    ├── child.vue       # 子路由：/parent/child
    └── [id].vue        # 动态子路由：/parent/123
```

如果想要实现**父子路由视图嵌套展示**的情况，**父组件【同名文件】必须包含 `<NuxtPage/>` 组件**，表示**渲染子路由的组件内容**。

```vue
<!-- pages/parent.vue -->
<template>
  <div>
    <h1>父页面</h1>
    <nav>
      <NuxtLink to="/parent/child">子页面</NuxtLink>
      <NuxtLink to="/parent/123">动态子页面</NuxtLink>
    </nav>
    
    <!-- 子路由内容在这里渲染 -->
    <NuxtPage />
  </div>
</template>
```

### 组件 name 属性

`pages/` 下组件的 `name` 名称采用**【文件层级+文件名】**命名，**以 `-` 作为分隔符拼接**；**动态路由**则是**将路由参数名转为小写字符串**。

例如：

| 文件路径                                      | 组件 name                    |
| :-------------------------------------------- | :--------------------------- |
| `pages/users/index.vue`                       | users                        |
| `pages/users/[id].vue`                        | users-id                     |
| `pages/article/[article-id]/`                 | article-articleid            |
| `pages/article/[article-id]/setting/[id].vue` | article-articleid-setting-id |

### 路由导航

Nuxt 提供了多种路由导航方式，从简单的链接到编程式导航，再到高级的路由守卫。

#### <.NuxtLink />  命令式导航

> 等价于 vue-router 的 `<router-link/>`

语法：

```vue
<template>
  <div>
    <!-- 基础链接 -->
    <NuxtLink to="/about">关于我们</NuxtLink>
    
    <!-- 动态路径 -->
    <NuxtLink :to="`/user/${userId}`">用户资料</NuxtLink>
    
    <!-- 对象形式 -->
    <NuxtLink :to="{ path: '/about' }">关于</NuxtLink>
    
    <!-- 命名路由 -->
    <NuxtLink :to="{ name: 'user-id', params: { id: 123 } }">
      用户 123
    </NuxtLink>
    
    <!-- 带查询参数 -->
    <NuxtLink :to="{ path: '/search', query: { q: 'vue', page: 1 } }">
      搜索
    </NuxtLink>
  </div>
</template>
```

作用：**会生成一个 `<a>` 链接标签，点击后跳转到 `to` 指定的路由**。

##### 其他属性

- **`target`：跳转的方式**

```vue
<!-- 外部链接 -->
  <NuxtLink to="https://example.com" target="_blank">
    外部网站
  </NuxtLink>
```

- **`replace`： 替换当前历史记录**。等价于 `router.replace()`。

```vue
<!-- 替换当前历史记录（不添加新记录） -->
  <NuxtLink to="/about" replace>
    关于（替换模式）
  </NuxtLink>
```

- 激活样式类：
  - **`active-class`：链接激活时的样式类**
  - **`exact-active-class`：精确匹配激活时的样式类**

```vue
<!-- 自定义样式类 -->
  <NuxtLink to="/about" active-class="active-link" exact-active-class="exact-active">
    关于
  </NuxtLink>
```

- **`prefetch: true/false`：预加载路由组件（hover 时预加载）** 

```vue
  <!-- 预加载（hover 时预加载） -->
  <NuxtLink to="/about" prefetch>
    关于（预加载）
  </NuxtLink>
  
  <!-- 不预加载 -->
  <NuxtLink to="/about" :prefetch="false">
    关于（不预加载）
  </NuxtLink>
```

#### 编程式导航

##### useRouter() 原生

Nuxt 保留并自动导入了 **`useRoute()`** 和 **`useRouter()`** 组合式函数分别用来**获取路由组件实例**以及**路由的编程式导航**等操作。

```vue
<script setup>
const router = useRouter()

// 导航到新页面
function goToAbout() {
  router.push('/about')
}

// 对象形式
function goToUser(id) {
  router.push({
    path: '/user',
    query: { id }  // /user?id=123
  })
}

// 命名路由
function goToUserDetail(id) {
  router.push({
    name: 'user-id',
    params: { id }
  })
}

// 替换当前页面（不产生历史记录）
function replaceToAbout() {
  router.replace('/about')
}

// 后退/前进
function goBack() {
  router.back()
}

function goForward() {
  router.forward()
}

// 前进/后退指定步数
function goSteps(steps) {
  router.go(steps)  // -1: 后退, 1: 前进
}
</script>
```

##### navigateTo() 跳转

Nuxt 基于 Vue-Router 封装了 `navigateTo()` 函数，并自动导入到项目中。

作用：**跳转导航到指定路由页面**。

语法：

- **`navigateTo()`：正常跳转到下一个路由**
- **`navigateTo('/xx')`：重定向到其他路由**
- **`navigateTo({ path: '/xx' })`：重定向到其他路由**
- **`navigateTo({ name: 'Xxx', params: {} })`：跳转到其他路由，并携带 `params` 参数**

```vue
<button @click="navigateTo('/login')">跳转到登录页</button>

<script setup lang="ts">
function toLogin() {
    navigateTo('/login')
}
</script>
```

### 路由守卫

路由守卫是**控制页面访问权限、在导航前后执行逻辑**的机制。

Nuxt 基于 Vue-Router 作为底层提供了多层级的守卫方案，最常用的是中间件系统。

- 路由方案层级

```
路由守卫（Router Guards）
    │
    ├── 中间件（Middleware）        ← Nuxt 3 的主要实现方式，用于页面访问控制
    │   ├── 全局中间件
    │   ├── 页面中间件
    │   └── 内联中间件
    │
    ├── 组件内守卫                  ← Vue Router 提供，用于针对页面内的状态处理
    │   ├── onBeforeRouteLeave
    │   └── onBeforeRouteUpdate
    │
    └── 全局守卫                    ← Vue Router 原生，用于整个应用的通用逻辑
        ├── beforeEach
        └── afterEach
```

#### 中间件系统

Nuxt3 的中间件系统是用于在路由导航到特定页面前执行代码的机制，是 Nuxt 3 中最核心、最常用的路由守卫机制

> **中间件：可以理解为一个或多个增设的功能层，本质上就是一个个附带了特定功能的函数**。
>
> 例如：一个用户导航到登录页面时，需要对用户进行登录认证、校验角色权限、判断用户状态，这3个功能都可以作为一个独立的中间件存在并给外部复用。
>
> ```
> 用户想去某个页面 → 经过安检站 → 检查通过 → 进入页面
>                         ↓
>                    安检员检查：
>                    - 有票吗？（登录）
>                    - 有权限吗？（角色）
>                    - 有违禁品吗？（黑名单）
> ```

中间件分为 3 种层级，分别对应不同的作用域：

- 全局中间件
- 页面级中间件
- 内联中间件

注：**除了内联中间件，全局、页面级中间件都需在 `app/middleware/` 目录下创建对应的 `.ts` 文件并导出中间件函数**。

在 Nuxt 中，所有的中间件都需通过 `difineNuxtRouteMiddleware()` 函数来创建声明。

##### difineNuxtRouteMiddleware((to,form) => {})  定义中间件

作用：定义一个**路由中间件**的核心函数，**以文件名作为中间件名称**。可作用于**全局路由、页面级路由**的拦截过滤、认证等功能。

描述：**中间件函数会拦截路由的跳转**，在进入路由前执行自定义逻辑，如**放行、中断、重定向**等操作。

> 页面路由可以添加多个中间件，通常由 `difineNuxtRouteMiddleware` 定义，并按照名称顺序执行。

参数：

- **`to`：导航前的路由实例**
- **`from`：要跳转导航的路由实例**

> 等价于 `router.beforeEach(to,from)`

返回值：

| 返回值                                   | 作用                                       |
| ---------------------------------------- | ------------------------------------------ |
| **`return ; 无返回值`**                  | **正常继续导航到下一个路由**               |
| **`return navigateTo('/xxx')`**          | **重定向到其他路由**                       |
| **`return abortNavigation('禁止访问')`** | **中断导航并显示错误**【只能在中间件使用】 |
| **`return true`**                        | **允许导航到下一个路由**                   |
| **`return false`**                       | **中断导航**                               |

示例：

```typescript
// app/middleware/auth.ts
export default defineNuxtRouteMiddleware((to, form) => {
    // 其他处理...
    if (isLogin()) {
        //...
        return navigateTo('/login'); // 重定向到其他路由
    }
    return; // 放行，正常跳转到下一个路由
})
```

注意：**在 `defineNuxtRouteMiddleware()` 函数中必须使用 `navigateTo()` 函数进行路由跳转**。

###### navigateTo 路由跳转

> 效果等价于 vue-router 的 `router.push()`。

语法：

- **`navigateTo()`：正常跳转到下一个路由**
- **`navigateTo('/xx')`：重定向到其他路由**
- **`navigateTo({ path: '/xx' })`：重定向到其他路由**
- **`navigateTo({ name: 'Xxx', params: {} })`：跳转到其他路由，并携带 `params` 参数**

注意：

> 之所以在 `defineNuxtRouteMiddleware()` 中不使用 `router.push()` 而是 Nuxt3 自行提供的 `navigateTo()` 函数是因为中间件链的执行顺序是需要一个返回值的，而使用 `navigateTo()` 的效果：
>
> - 立即停止当前中间件链的执行
> - 取消原始导航目标
> - 启动到新目标的新导航
> - 新导航会重新经过所有中间件
>
> 若还用 `router.push()` ，原来的导航还在继续，Nuxt 并不能正确识别出它，则会导致导航重复问题。
>
> 并且，`navigateTo` 在 SSR 环境中正确处理，但 `router.push()` 在 SSR 中不可用。

- 内部实现：

其实 `navigateTo()` 函数内部实现只是**添加了一层对服务端、客户端的环境判断，并作出适配处理**而已：

```typescript
// navigateTo 内部实现（简化版）
const navigateTo = (url) => {
  if (process.server) {
    // 服务端：抛出重定向响应
    throw createError({ statusCode: 302, location: url })
  } else {
    // 客户端：使用 Vue Router
    return { path: url }
  }
}
```

###### 需要避免的做法

```typescript
// 1. 中间件中直接修改数据
export default defineNuxtRouteMiddleware(() => {
  user.value = null  // ❌ 避免
})

// 2. 不返回任何内容但期望阻止导航
export default defineNuxtRouteMiddleware(() => {
  if (!isAuth) {
    // ❌ 没有 return，中间件继续执行
    navigateTo('/login')
  }
})

// 3. 中间件中执行耗时操作
export default defineNuxtRouteMiddleware(() => {
  heavyComputation()  // ❌ 阻塞导航
})

// 4. 忘记处理异步错误
export default defineNuxtRouteMiddleware(async () => {
  await mightFail()  // ❌ 可能抛出未捕获的错误
})
```



##### 全局中间件（所有页面生效）

> 注意：**Nuxt 的全局中间件会自动处理 SSR**！

Nuxt 中定义全局中间件有两种方式：

###### .global 后缀文件

- **在 `middleware/` 下创建以 `.global` 结尾的 `.ts `文件**：

```typescript
// middleware/auth.global.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const token = useCookie('token')
  
  if (!token.value && to.path !== '/login') {
    return navigateTo('/login')
  }
})
```

特点：

- **自动对所有路由生效**
- **执行顺序按文件名排序**。
  - 例如： `1.test.global.ts` 和 `2.test.global.ts` ，按照文件名排列顺序，先执行 `1.test.global.ts` 后执行 `2.test.global.ts`
- 最简洁、最推荐的方式

###### addRouteMiddleware  动态添加中间件

在 `plugins/` 目录下：

- 通过 **`defineNuxtPlugin()` 函数定义一个插件**，并在创建的插件中**通过 `addRouteMiddleware` 函数动态添加一个全局中间件**，最终由 Nuxt 自动导入。

语法：

- **`addRouteMiddle(name, callback , options)`：动态添加一个中间件**

参数：

- **`name`：中间件名称**，要以 **`global-` 字符开头** 表示全局
- **`callback(to,from)`：中间件执行函数**
- **`options`：中间件函数的属性**
  - **`global: true`**：表示它是一个**全局的中间件**

```typescript
// plugins/global-middleware.ts
export default defineNuxtPlugin(() => {
  // 添加全局中间件 ，等价于 middleware/auth.global.ts
  addRouteMiddleware('global-auth', (to, from) => {
    const user = useUserStore()
    
    if (to.meta.requiresAuth && !user.isLoggedIn) {
      return navigateTo('/login')
    }
  }, { global: true }) // 关键：设置 global 为 true
  
    
  // 添加另一个全局中间件
  addRouteMiddleware('global-logger', (to, from) => {
    console.log(`导航: ${to.path}`)
  }, { global: true })
})
```

###### 执行顺序

- Nuxt 初始化，先执行 `defineNuxtPlugin()` 中的代码
- 后执行 `x.global.ts` 全局中间件
- 接着执行`defineNuxtPlugin()` 中 `addRouteNuxtMiddle()` 全局中间件

##### definePageMeta 页面级中间件（指定页面）

描述：页面级的中间件指的是**针对不同页面添加不同的 middleware 中间件函数处理**。

作用：**描述页面的元属性。** `definePageMeta()` 提供了 **`middleware`** 属性用于**为当前页面添加中间件功能**。

- **`middleware` 属性：为当前页面注入一个或多个中间件，属性值要与 `middleware/` 目录下的`.ts`文件名一致，方便查找**。

```typescript
// middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const token = useCookie('token')
  
  if (!token.value && to.path !== '/login') {
    return navigateTo('/login')
  }
})
```

在 `middleware/`目录下声明好中间件函数 `.ts` 文件后，便可以在页面 `.vue` 文件中通过**`definePageMeta()` 函数进行声明定义**。

```vue
<!-- pages/dashboard.vue -->
<script setup>
definePageMeta({
  middleware: 'auth'  // 只在这个页面生效，自动查找 middleware/auth.ts 文件并执行
  // middleware: ['auth', 'logger', 'admin']  // 多个中间件，按顺序执行
})
</script>
```



##### 内联中间件（仅当前页面）

描述：**专属于当前页面的路由守卫中间件函数，只有在当前页面的路由发生变化时才会拦截**。

定义：**直接在当前页面中通过 `definePageMeta()` 函数的 `middleware` 赋值为一个 `defineNuxtRouteMiddleware()` 函数**。

```vue
<script setup>
definePageMeta({
  // ✅ 单个命名中间件
  middleware: 'auth',
  
  // ✅ 多个命名中间件
  middleware: ['auth', 'admin'],
  
  // ✅ 单个内联函数
  middleware: (to, from) => { /* ... */ },
  
  // ✅ 混合数组
  middleware: [
    'auth',
    (to, from) => { /* ... */ },
    'admin',
  ],
})
</script>
```

###### 结合其他中间件

```vue
<!-- pages/admin.vue -->
<script setup>
definePageMeta({
  middleware: [
      // 内联中间件
      (to, from) => {
          if (to.params.id) {
              return abortNavigation();
          }
      },
      // 页面级中间件
      'auth' // middleware/auth.ts
  ]
})
</script>
```

##### 中间件命名

在 Nuxt 内部，**`middleware/` 目录下定义的中间件都会被命名，多单词会被转为小写，采用 `-` 分隔**：

- 页面级中间件：`auth.ts`，被命名为 `auth`
- 全局中间件：`isAdmin.global.ts`，以 `-` 划分；被命名为 `is-admin-global`

如图：

![](media/中间件命名.png)

#### 组件内守卫

描述：**针对当前页面级的路由守卫**，采用 Vue-Router 保留的 `onBeforeRouteLeave`  和 `onBeforeRouteUpdate`  守卫函数来实现。

##### onBeforeRouteLeave((to,from) => {}) - 离开守卫

作用：**离开当前页面路由之前触发**。

```vue
<!-- pages/edit.vue -->
<template>
  <div>
    <textarea v-model="content"></textarea>
    <button @click="save">保存</button>
  </div>
</template>

<script setup>
import { onBeforeRouteLeave } from 'vue-router'

const content = ref('')
const saved = ref(false)
const originalContent = ref('')

// 离开前检查是否有未保存的更改
onBeforeRouteLeave((to, from) => {
  if (!saved.value && content.value !== originalContent.value) {
    const answer = confirm('有未保存的内容，确定要离开吗？')
    if (!answer) {
      return false  // 阻止导航
    }
  }
})

async function save() {
  await saveContent(content.value)
  saved.value = true
}
</script>
```

##### onBeforeRouteUpdate((to,from) => {}) - 更新前守卫

作用：**当前页面路由发生变化之前触发**。

```vue
<!-- pages/posts/[id].vue -->
<template>
  <div v-if="post">
    <h1>{{ post.title }}</h1>
    <div>{{ post.content }}</div>
  </div>
</template>

<script setup>
import { onBeforeRouteUpdate } from 'vue-router'

const route = useRoute()
const post = ref(null)

// 加载文章
async function loadPost(id: string) {
  const { data } = await useFetch(`/api/posts/${id}`)
  post.value = data.value
}

// 初始加载
await loadPost(route.params.id as string)

// 当路由参数变化时（如从 /post/1 到 /post/2）
onBeforeRouteUpdate(async (to, from) => {
  await loadPost(to.params.id as string)
})
</script>
```

#### 全局守卫

除了中间件系统，由于 Nuxt 的路由机制内部采用的是 Vue-Router 底层，所以我们同样可以采用 `useRouter()` 方法获取路由实例来创建全局路由守卫。

但需要**通过 `plugins/` 目录下的插件进行注册，Nuxt 会自动注入该插件并在项目中使用**。它主要用于**控制整个应用的路由逻辑**。

注意：**Vue-Router 的 `router.beforeEach` 内需手动处理 SSR，对环境作出适配处理！**

##### defineNuxtPlugins 插件注册

```typescript
// plugins/router-guards.client.ts
export default defineNuxtPlugin((nuxtApp) => {
  const router = useRouter()
  
  // 全局前置守卫
  router.beforeEach((to, from) => {
    // 动态添加路由、日志等
    if (import.meta.client) { // 客户端适配
      console.log("导航:", to.path);
      const user = useSupabaseUser()

      if (!user.value && to.path !== '/login') {
        return '/login'
      }
    }
  })
  
  // 全局解析守卫
  router.beforeResolve((to, from) => {
    console.log('解析守卫:', to.path)
  })
  
  // 全局后置钩子
  router.afterEach((to, from) => {
    console.log('导航完成:', to.path)
    
    // 页面统计
    if (import.meta.client) { // process.client 已经过时了，应该采用 import.meta.client
      window.gtag?.('config', 'GA_ID', {
        page_path: to.fullPath
      })
    }
  })
})
```

在处理服务端、客户端的SSR适配时，通常**采用 `import.meta` 的属性来进行环境判断**，这是更现代、更符合标准的做法。

- **`import.meta.client`：处于客户端**
- **`import.meta.server`：处于服务端**

#### 路由守卫执行顺序

```
用户触发导航
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 1 层：Vue Router 全局前置守卫 (beforeEach)              │
│ 位置：plugins                     │
│ 特点：最早执行，可动态添加路由                               │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 2 层：Nuxt 全局中间件 (global: true)                     │
│ 位置：plugins/ (通过 addRouteMiddleware 注册)               │
│ 特点：SSR 友好，专为权限控制设计                            │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 3 层：页面级中间件                                        │
│ 位置：middleware/ 或 definePageMeta({ middleware })         │
│ 特点：按数组顺序执行                                         │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 4 层：Vue Router 全局解析守卫 (beforeResolve)            │
│ 位置：plugins                     │
│ 特点：组件准备就绪前的最后检查                               │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 5 层：组件内更新守卫 (onBeforeRouteUpdate)               │
│ 位置：组件内部                                              │
│ 特点：仅在路由参数变化且组件被复用时触发                     │
└─────────────────────────────────────────────────────────────┘
    ↓
                    页面渲染完成
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 6 层：Vue Router 全局后置钩子 (afterEach)                │
│ 位置：plugins                     │
│ 特点：导航完成后执行，无法改变导航                           │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 7 层：组件内离开守卫 (onBeforeRouteLeave)                │
│ 位置：组件内部                                              │
│ 特点：离开当前页面时触发，用于清理或确认                     │
└─────────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────────┐
│ 第 8 层：Vue Router 全局后置守卫 (afterEach)               │
│ 位置：plugins               │
│ 特点：离开当前页面路由时触发                     │
└─────────────────────────────────────────────────────────────┘
```

流程图：

![](media/Nuxt路由守卫执行顺序流程图.png)

#### 推荐做法

```typescript
// 1. 使用中间件进行权限控制，功能复用
definePageMeta({
  middleware: ['auth', 'admin']
})

// 2. 使用路由元数据配置页面
definePageMeta({
  requiresAuth: true,
  roles: ['admin']
})

// 3. 组件内守卫处理用户交互
onBeforeRouteLeave((to, from) => {
  if (hasUnsavedChanges.value) {
    return confirm('确定要离开吗？')
  }
})

// 4. 插件中注册全局守卫
export default defineNuxtPlugin(() => {
  const router = useRouter()
  router.beforeEach((to) => {
    // 全局逻辑
  })
}
```

#### 总结

虽然Nuxt的路由系统看似很复杂庞大，但其实理解它们各自的用法与含义就能明白哪些场景应该用哪些方式开发。

1. 先说**中间件**：本质上其实就是一个个**可复用、解耦的功能函数**，开发者可以根据页面中的某些需求场景的控制去动态的添加中间件功能进行注水。所以中间件**面向的更多是为指定一些页面添加访问控制及权限验证等功能**。

2. 同理，**组件内守卫**：则是**对于页面的颗粒度控制**，用于**监听当前页面的路由变化并作出对应的处理**。

3. 最后，则是**全局守卫**，都是通过 `defineNuxtPlugin()` 插件注册的：

   1. 若面向的是**控制整个应用的路由逻辑或动态添加路由**，首选**底层的 Vue-Router 即 `router.beforeEach()` 来进行处理**，它可以动态添加路由，对整个应用的路由直接从底层进行控制，但缺点是**对 SSR 不友好，需要对环境额外作出适配方案**；
   2. 其次便是 **Nuxt 的 `addRouteMiddleware` 全局中间件**，它可以定义一个或多个，通常**面向的是全局的权限控制等功能，且对 SSR 友好**。缺点是**不能动态添加路由**。

   ```
   Vue Router 守卫：
   ✅ 优点：动态添加路由、底层控制
   ❌ 缺点：对 SSR 不友好
   
   Nuxt 全局中间件：
   ✅ 优点：SSR 友好、API 统一
   ❌ 缺点：不能动态添加路由
   ```

- 核心理解：

> **中间件 = 可复用的页面访问控制**
>
> **组件内守卫 = 页面内的精细控制**
>
> **Vue Router 守卫 = 全局底层控制**

**按需选择，不用全用**。大部分项目：中间件 + 组件内守卫 就够了。

| 层次       | 工具            | 核心本质               | 适用场景                         |
| :--------- | :-------------- | :--------------------- | :------------------------------- |
| **页面级** | 中间件          | 可复用、解耦的功能函数 | 为指定页面添加访问控制、权限验证 |
| **组件级** | 组件内守卫      | 页面颗粒度控制         | 监听当前页面的路由变化并处理     |
| **全局级** | Vue Router 守卫 | 底层路由控制           | 控制整个应用的路由逻辑           |

```
路由控制的三层粒度

全局层 ──┬─ Vue Router beforeEach/afterEach 【 插件中 defineNuxtPlugin 中注册】
         └─ Nuxt 全局中间件 (global: true)
              ↓ 控制整个应用
              
页面层 ── 中间件 (middleware/) 【 definePageMeta({ middleware }) 中注册 】
              ↓ 控制指定页面
              
组件层 ── 组件内守卫 (onBeforeRouteLeave/Update)
              ↓ 控制单个组件的细节
```



### definePageMeta 路由元数据

`definePageMeta` 是 Nuxt 3 中用于**定义页面元数据**的编译器宏，让你可以为每个页面配置路由相关的信息。

作用：定义**页面级的路由元数据，在构建时将元数据注入到路由配置中；可以在中间件函数的 `to,from` 路由实例中通过 `meta` 属性获取元数据** 。

语法：

```vue
<!-- pages/dashboard.vue -->
<script setup>
definePageMeta({
  title: '仪表盘',
  requiresAuth: true,
  layout: 'default'
})
</script>
```

注意：**`definePageMeta()` 函数只能在 `pages/` 目录下定义的页面组件中使用，且不能被 `router.beforeEach`获取到** 。

总结：**`definePageMeta` 是页面的"配置清单"，让你在页面文件中声明路由所需的信息（布局、中间件、权限等），然后在路由守卫函数中读取使用。**

#### 常用配置项

| 配置项                 | 类型                               | 说明                                                   |
| :--------------------- | :--------------------------------- | :----------------------------------------------------- |
| **`validate`**         | `(route) => {}`                    | 在页面渲染前校验路由是否有效，常用于动态路由的参数校验 |
| **`layout`**           | `string` / `false`                 | 指定使用的布局                                         |
| **`layoutTransition`** | `false / TransitionProps`          | 布局的过渡效果，设置 false 禁用                        |
| **`middleware`**       | `string` / `string[]` / `function` | 页面级中间件                                           |
| **`name`**             | `string`                           | 页面名称                                               |
| **`path`**             | `string`                           | 页面的匹配路由                                         |
| **`alias`**            | `string / string[]`                | 页面的路由别名，可以有多个                             |
| **`props`**            | `string / string[]`                | 将 `params` 路由参数作为组件的 `props` 接收            |
| **`key`**              | `function`                         | 控制组件复用                                           |
| **`keepalive`**        | `boolean` / `object`               | 页面缓存                                               |
| **`redirect`**         | `string`                           | 如果路由被直接匹配，重定向到指定位置。                 |
| **`scrollToTop`**      | `boolean / (to,from) => {}`        | 页面的滚动条行为                                       |
| 自定义元数据           | ...                                | ...                                                    |

#### 使用场景

##### validate 路由验证

作用：**通过 `validate` 属性**，可**接收当前 `route` 路由实例来对路由参数进行校验**，以此判断是否渲染页面；

返回值：

- `true`：路由有效，渲染页面
- `false`：路由无效，中断导航
- `{ statusCode: 404, statusMessage: '...' }`：立即返回指定错误（不再检查其他匹配）

```vue
<script setup>
const route = useRoute()

definePageMeta({
  validate: (route) => {
    // 必须为纯数字
    return /^\d+$/.test(route.params.id)
  }
})
</script>
```

> 访问 `/posts/123` → ✅ 正常显示
>
> 访问 `/posts/abc` → ❌ 显示 404

##### layout 指定布局

```vue
<!-- pages/admin.vue -->
<script setup>
definePageMeta({
  layout: 'admin'  // 使用 layouts/admin.vue
})
</script>
```

```vue
<!-- pages/login.vue -->
<script setup>
definePageMeta({
  layout: false  // 不使用任何布局
})
</script>
```

##### middleware  指定中间件

```vue
<!-- pages/dashboard.vue -->
<script setup>
// 单个中间件
definePageMeta({
  middleware: 'auth'
})

// 多个中间件（按顺序执行）
definePageMeta({
  middleware: ['auth', 'admin', 'logger']
})

// 内联中间件
definePageMeta({
  middleware: (to, from) => {
    if (!isLogin()) return navigateTo('/login')
  }
})
    
// 结合使用
definePageMeta({
  // 中间件执行顺序按照数组的定义顺序执行
  middleware: [
      // 页面级中间件
      'auth',
      // 内联中间件
      (to, from) => {
        if (!isLogin()) return navigateTo('/login')
      }
  ]
})
</script>
```

##### key 控制组件复用

```vue
<script setup>
definePageMeta({
  // 根据路由参数决定是否复用组件
  key: route => route.fullPath
})
</script>
```

##### keepalive 控制页面缓存

```vue
<script setup>
definePageMeta({
  keepalive: true  // 缓存页面状态
})

// 带配置
definePageMeta({
  keepalive: {
    include: ['PageA', 'PageB'],
    exclude: ['PageC'],
    max: 10
  }
})
</script>
```

##### 自定义元数据

```vue
<script setup>
definePageMeta({
  title: '用户中心',
  description: '管理您的个人信息',
  requiresAuth: true,
  roles: ['user', 'admin'],
  permissions: ['read:profile', 'write:profile']
})
</script>
```

在中间件中使用：

```typescript
// middleware/auth.ts
export default defineNuxtRouteMiddleware((to) => {
  // 访问自定义元数据
  const requiresAuth = to.meta.requiresAuth
  const roles = to.meta.roles
  
  if (requiresAuth && !isLogin()) {
    return navigateTo('/login')
  }
  
  if (roles && !roles.includes(userRole)) {
    return navigateTo('/403')
  }
})
```

### router.options.ts 自定义路由配置

`app/router.options.ts` 是 Nuxt 3 中**推荐的自定义路由配置方式**，允许你覆盖或扩展默认的文件系统路由。

也就是说，Nuxt3 支持开发者**使用 `router.options.ts` 文件覆盖或扩展项目的路由、`scrollBehavior` 滚动条行为...**等功能。

> 相当于把 Vue-Router 和 Nuxt3 的文件路由系统结合起来使用，方便项目迁移。

> 注意：`router.options.ts` 不支持写 `router.beforeEach()` 路由守卫函数，要创建全局路由守卫：
>
> - 通过插件 **`defineNuxtPlugin`  + `router.beforeEach()` 全局路由守卫**
> - 通过插件 **`defineNuxtPlugin`  + `addRouteMiddleware()`全局中间件** 

注意：**在 `router.options.ts` 文件中，可以完全使用 Vue-Router 语法，但无法享受来自 `definePageMeta()`函数传递的元数据**。

#### 为什么需要它？

Nuxt 3 默认使用**文件系统路由**（`pages/` 目录），但有时你需要：

| 需求场景                | 说明                                          |
| :---------------------- | :-------------------------------------------- |
| **自定义路由路径**      | 让 `/cart` 页面同时可以通过 `/user-cart` 访问 |
| **添加动态路由**        | 程序化添加路由规则                            |
| **配置滚动行为**        | 控制页面切换时的滚动位置                      |
| **自定义 history 模式** | 使用内存历史记录等高级功能                    |
| **修改路由元数据**      | 全局配置路由行为                              |

- 定义位置：

  ```
  project/
  ├── app/
  │   └── router.options.ts    # 创建这个文件
  ├── pages/
  └── nuxt.config.ts
  ```

#### 使用场景

##### 动态添加路由

作用：**为当前 Nuxt 项目添加自定义路由**。

```typescript
// app/router.options.ts
import type { RouterConfig } from '@nuxt/schema'

export default {
  routes: (_routes) => [
    {
      name: 'home',
      path: '/',
      component: () => import('~/pages/home.vue')
    },
    {
      name: 'user-cart',
      path: '/user-cart',
      component: () => import('~/pages/cart/index.vue')
    }
  ],
} satisfies RouterConfig
```

##### 覆盖默认文件系统路由

作用：**当 `router.options.ts` 文件中返回的 `routes` 路由列表是一个数组时，则会覆盖 Nuxt 的文件系统路由，而采用自定义的 `router` 路由**。

```typescript
export default {
  routes: (_routes) => [
    // 返回的路由数组会完全替换默认路由
    { name: 'home', path: '/', component: () => import('~/pages/home.vue') }
  ]
}
```

注：

- ✅ 如果返回数组 → **完全替换**文件系统路由
- ✅ 如果返回 `null` 或 `undefined` → **保留**文件系统路由
- ✅ 如需保留原有路由 → 使用 `[..._routes, ...customRoutes]`

##### 扩展默认文件系统路由

作用：**保留文件系统路由的同时，创建其他 Vue-Router 形式的路由**。

```typescript
// app/router.options.ts
import type { RouterConfig } from '@nuxt/schema'

export default {
  routes: (_routes) => {
    // _routes 是 Nuxt 自动扫描 pages/ 生成的路由
    return [
      ..._routes,           // 保留原有路由
      {
        name: 'custom',
        path: '/custom',
        component: () => import('~/pages/custom.vue')
      }
    ]
  },
} satisfies RouterConfig
```

##### scrollBehavior 配置滚动行为

作用：**定义当路由跳转完成刷新页面时，滚动条的滚动行为**。

```typescript
// app/router.options.ts
import type { RouterConfig } from '@nuxt/schema'

export default {
  scrollBehavior(to, from, savedPosition) {
    // 浏览器前进/后退时恢复位置
    if (savedPosition) {
      return savedPosition
    }
    
    // 锚点平滑滚动
    if (to.hash) {
      return {
        el: to.hash,
        behavior: 'smooth',
        top: 80  // 偏移量（固定头部高度）
      }
    }
    
    // 默认滚动到顶部
    return { top: 0, behavior: 'smooth' }
  }
} satisfies RouterConfig
```

##### 自定义 mode 模式

作用：**可选择定义当前 Nuxt 项目的路由模式是 `hash` 还是 `history` 模式**。

```typescript
// app/router.options.ts
import type { RouterConfig } from '@nuxt/schema'
import { createMemoryHistory } from 'vue-router'

export default {
  // 使用内存历史记录（不操作浏览器 URL）
  history: base => import.meta.client 
    ? createMemoryHistory(base) 
    : null,
} satisfies RouterConfig
```

##### 对比全局中间件

- 维度对比：

| 对比维度         | Vue Router 全局守卫        | Nuxt 全局中间件    |
| :--------------- | :------------------------- | :----------------- |
| **SSR 支持**     | ⚠️ 需手动处理               | ✅ 自动处理         |
| **动态添加路由** | ✅ 支持 `router.addRoute()` | ❌ 不支持           |
| **API 风格**     | Vue Router 原生            | 与页面中间件统一   |
| **主要用途**     | 动态路由、统计、标题       | 全局权限、登录检查 |
| **执行顺序**     | 最先执行                   | 其次执行           |

简单来说：**Vue Router 守卫更底层、更灵活，但需手动处理 SSR；Nuxt 全局中间件牺牲了一点灵活性，换来了开箱即用的 SSR 支持和更统一的 API**。

- 能力对照表：

| 能力                 | Vue Router 守卫       | Nuxt 全局中间件               |
| :------------------- | :-------------------- | :---------------------------- |
| 动态添加路由         | ✅ `router.addRoute()` | ❌                             |
| 访问 router 实例     | ✅ 直接访问            | ⚠️ 需 `useRouter()`            |
| 使用 Nuxt 组合式函数 | ⚠️ 需注意 SSR          | ✅ 原生支持                    |
| 重定向               | `return '/login'`     | `return navigateTo('/login')` |
| 中止导航             | `return false`        | `return abortNavigation()`    |
| 多个守卫组合         | 手动注册多个          | `addRouteMiddleware` 多次调用 |
| TypeScript 支持      | 一般                  | ✅ 完善                        |

#### 注意点

##### 关于覆盖文件路由的坑

假设有一个文件路由： `pages/dashboard.vue` ，它对应生成的 Nuxt 文件路由是 `/dashboard`。

如果 `router.options.ts` 中覆盖了 `/dashboard` 这条文件路由，比如：

```typescript
import type { RouterConfig } from "@nuxt/schema";

// 路由配置
export default {
  routes: (_routes) => [
    ..._routes, // 保留原来的文件系统路由
    // 添加自定义路由
    {
      name: "Dashboard",
      path: "/",
      redirect: "/dashboard",
    },
  ],
} satisfies RouterConfig;
```

**这条路由只是直接加载组件本身，不会走 Nuxt 的文件路由解析逻辑**，因此 **不会自动读取 `dashboard.vue` 文件里的 `definePageMeta` 和其中的 `middleware`**。
结果就是：**访问 `/` 时页面看起来是 `dashboard`，但页面级中间件（`auth` 以及那个匿名函数）根本没有被触发。**

如果你此时直接访问 `/dashboard`（即文件路由），很大概率中间件是会执行的。

原因：**Nuxt 的“页面级”逻辑（`definePageMeta`、`middleware`、`layout` 等）只会对基于文件系统自动生成的路由生效**。
你在 `routes` 里这样写 `component: () => import("~/pages/dashboard.vue")`，对 Nuxt 来说它就是一个“普通组件”，不会再去解析这个文件里的 `definePageMeta`，所以中间件自然不会执行。

###### 修复方案

- 不要对其进行覆盖，**直接删除这条自定义路由**，这样访问 `/dashboard` 时，就是标准的文件路由，`dashboard.vue` 中的 `middleware` 就会按预期执行。

- **保留 `/` 路由，同时保留中间件**：

  ```typescript
  routes: (_routes) => [
    ..._routes,
  ],
  ```

  - **在自定义路由中通过 `redirect` 重定向到文件路由**：

    ```typescript
    routes: (_routes) => [
      ..._routes,
      {
        path: "/",
        redirect: "/dashboard",
      },
    ],
    ```

    > 这样访问 `/` 会跳到 `/dashboard`，而 `/dashboard` 是文件路由，`dashboard.vue` 里的中间件照样会执行。

  - **把中间件逻辑移动到自定义路由的 `meta` 属性中**：

    ```typescript
    routes: (_routes) => [
      ..._routes,
      {
        name: "Dashboard",
        path: "/",
        component: () => import("~/pages/dashboard.vue"),
        meta: {
          middleware: ["auth"], // 只能写已注册的 middleware 名称
        },
      },
    ],
    ```

    > 注意：这里**不能直接写一个匿名函数中间件，只能写字符串名称**（比如 `"auth"`、全局注册的中间件名等）。
    >
    > 如果想要其他的中间件，只能改成一个独立的命名中间件文件。

## Layouts 布局

Nuxt 提供了一个布局框架，核心思想是**通过将页面中的公共 UI 部分封装为可复用的布局组件**，如页眉、导航栏、页脚、侧边栏等等...

### 核心概念

Nuxt 规定，所有的布局组件都必须放在 `app/layouts/` 目录下给外部页面使用，可以定义一个或多个布局文件。

基础结构如下：

```
-| app/
---| layouts/
-----| default.vue   # 默认布局
-----| custom.vue    # 自定义布局
```

### 定义布局

#### default 默认布局

默认情况下，Nuxt 规定 **`app/layouts/` 目录下必须至少一个 `default.vue`** 表示**默认布局组件文件**。它的结构如下：

> 在布局文件中，**页面的内容将在 `<slot />` 组件中显示**。

```vue
<template>
	<div>
        <Header></Header>
        <slot/> <!-- 被包裹的页面内容会渲染在这里 -->
        <Footer></Footer>
    </div>
</template>
```

可以看出，其实 Layouts 布局组件**本质上就是一个内置了 `<slot/>` 插槽的视图组件**，只不过 Nuxt 还为这个布局组件封装了一些其他的功能特性而已。

注意：与其他组件不同，布局组件**必须是单根组件，且该根元素不能是 `<slot />`**，以便 Nuxt 在布局切换时应用过渡效果。

#### 命名布局

在 `app/layouts` 目录下**创建其他名称的布局组件**，表示为另一种布局。

规范：命名布局组件内结构同样必须要包含一个 `<slot/>` 插槽，且是单根组件。

```vue
<template>
	<div>
        <SideBar></SideBar>
        <div class="main">
            <slot/> <!-- 被包裹的页面内容会渲染在这里 -->
    	</div>
        <Footer></Footer>
    </div>
</template>
```

### 启用布局

在定义好布局组件后，便可以**在任意路由页面中使用**了；一般情况下，都会**定义在全局的 `app.vue` 为所有页面共享 Layout 布局框架**。

#### <NuxtLayout ./> 统一输出

Nuxt **为 `app/layouts/` 目录下的所有布局组件提供了一个统一的 `<NuxtLayout />` 内置组件**来输出布局内容，用来启动布局功能。

```vue
<!-- app.vue -->
<template>
  <div>
    <NuxtLayout>
      <NuxtPage :title="`页面`" :id="123" />
    </NuxtLayout>
  </div>
</template>
```

注：所有**未通过 `definePageMeta()` 函数指定布局的页面都会使用 `layouts/default.vue` 默认布局组件**。

##### name 强制统一布局

可以通过**设定 `<NuxtLayout/>`的  `name` 属性强制为所有页面统一布局**，该属性**会覆盖 `definePageMeta` 的 `layout` 属性**。 

```vue
<template>
  <div>
    <!-- 强制所有路由页面都使用 custom-sidebar 布局 -->
    <NuxtLayout name="custom-sidebar">
      <NuxtPage :title="`页面`" :id="123" />
    </NuxtLayout>
  </div>
</template>
```

##### 为布局组件传递 props

Nuxt 允许**向指定的布局组件传递 `props`，布局组件则使用 `defineProps` 来接收使用**即可。传递方式有两种：

###### definePageMeta 传递

可以通过 `definePageMeta()` 的 `layout` 属性传递 props，它的接收参数类型会变成：

- **`layout`：**
  - **`name`：指定布局的文件名称**
  - **`props`：要传递给布局组件的 props 数据**

```typescript
// 向 custom-sidebar 布局组件传递 props
definePageMeta({
  layout: {
    name: "custom-sidebar",
    props: {
      title: "关于",
    },
  },
});
```

布局组件接收：

```typescript
defineProps<{ title: string }>();
```

###### setPageLayout 切换布局并传递 props

> Nuxt 自动导入的全局函数。

语法：

```typescript
setPageLayout(name, props);
```

参数：

- **`name`：要动态切换的布局组件文件名**
- **`props`：要传递给布局组件的 props 数据**

作用：**动态切换当前页面的布局组件，同时传递布局组件 `props` 数据**。

```typescript
setPageLayout("custom-footer", { title: "底部 Footer" });
```

#### definePageMeta 指定布局

Nuxt 为 `definePageMeta()` 函数中提供了 `layout` 属性，用来指定当前页面需要使用哪种布局。

- **`layout`：指定页面使用哪个布局组件**
  - 取值为 **`app/layouts` 目录下的文件名**。默认为 `default`。

注：**布局文件名称会被规范化为 kebab-case**，如 `someLayout.vue` 会变为 `some-layout`。

示例：

```vue
<script setup lang="ts">
definePageMeta({
  layout: "default" // 指定为 app/layouts/default.vue 默认布局
});
</script>
```

```vue
<script setup lang="ts">
definePageMeta({
  layout: "custom-sidebar" // 指定为 app/layouts/customSidebar.vue 命名布局
});
</script>
```

##### 动态指定

`layouts` 属性也可以是一个**匿名函数类型**，接受 **`route`** 参数表示**当前路由**：

```typescript
// 中间件中根据权限动态设置布局
definePageMeta({
  layout (route) {
    return route.meta.requiresAuth ? 'admin' : 'default'
  }
})
```

### Layout 与 页面层次结构

以下是 Layout 与 页面的层次结构：

```
┌─────────────────────────────────────────────┐
│                 app.vue                     │
│  ┌───────────────────────────────────────┐  │
│  │          Layout Component              │  │
│  │        (default.vue / admin.vue)       │  │
│  │                                         │  │
│  │  ┌─────────────────────────────────┐   │  │
│  │  │        Page Component            │   │  │
│  │  │     (index.vue / about.vue)      │   │  │
│  │  │                                   │   │  │
│  │  │  ┌───────────────────────────┐   │   │  │
│  │  │  │       页面具体内容          │   │   │  │
│  │  │  └───────────────────────────┘   │   │  │
│  │  └─────────────────────────────────┘   │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

可以看出，Layout 其实就是一个最外层的视图组件，包裹了可切换显示的页面组件；两者本质上就是**父子组件的嵌套关系**。

> 父组件 (Layout) ──包裹──> 子组件 (Page)

#### 布局组件的属性透传

`<NuxtLayout>` 的行为和普通 Vue 组件一致，支持**属性透传**。

比如添加 `class`、`style` 等属性，按照 Vue3 的规则，这些 props 属性会被自动绑定到布局组件的根元素身上。

```vue
<template>
  <div>
    <NuxtLayout class="layout-container" style="color: #333" data-theme="dark">
      <NuxtPage :title="`页面`" :id="123" />
    </NuxtLayout>
  </div>
</template>
```

最终渲染：

```vue
<!-- layout: default.vue 组件 -->
<div class="layout-container" style="color: #333" data-theme="dark">
    <!-- 页面组件内容 -->
    <div>
        <h1>About</h1>
    </div>
</div>
```

### 集中式布局管理

Nuxt 4.3 引入的另一个强大功能，允许**在 `nuxt.config.ts` 中集中为路由指定布局**。

- 通过 `routeRules`选项：**用于路由页面的规则配置**
  - **`appLayout` 子属性：统一配置某个路由下的页面使用的布局组件**，若**设置为 false，则该路由下的页面都禁用布局**。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/admin/**': { appLayout: 'admin' },      // admin 目录下的所有页面使用 admin 布局
    '/dashboard/**': { appLayout: 'dashboard' },
    '/auth/**': { appLayout: false },         // 禁用布局
  }
})
```

## Plugin 插件

Nuxt 插件是在创建 Vue 应用时**自动执行的函数**，用于**注入全局功能**，比如处理常规的 JavaScript 依赖和特殊的框架初始化配置。

主要用于：

- ✅ 注册全局组件、指令
- ✅ 添加全局路由守卫
- ✅ 初始化第三方库（如 i18n、Google Analytics）
- ✅ 注入全局工具函数
- ✅ 注册全局中间件

### 规则

#### **核心规则**

1. 插件文件放在 **`app/plugins/`** 目录下

2. 所有插件**自动注册**

3. **通过文件名后缀来区分控制执行环境**：

   - **`xx.client.ts`：客户端环境专用**

     ```typescript
     // plugins/analytics.client.ts
     export default defineNuxtPlugin(() => {
       // 只在浏览器端执行
       if (import.meta.client) {
         window.gtag = window.gtag || function() {}
       }
     })
     ```

   - **`xx.server.ts`：服务端环境专用**

     ```typescript
     // plugins/database.server.ts
     export default defineNuxtPlugin(() => {
       // 只在服务端执行
       const db = createDatabase()
       return { provide: { db } }
     })
     ```

   - **`xx.ts`：通用插件**（两端都运行）

     ```typescript
     // plugins/global.ts
     export default defineNuxtPlugin(() => {
       console.log('在服务端和客户端都会执行')
     })
     ```

#### plugins/ 目录结构规则

```
app/
└── plugins/
    ├── foo.ts           # ✅ 会被自动扫描
    ├── bar/
    │   ├── baz.ts       # ❌ 不会被自动扫描
    │   └── index.ts     # ⚠️ 会被扫描但已废弃
    └── 01.myPlugin.ts   # ✅ 数字前缀控制顺序
```

关键规则：

1. 只有 `plugins/` **目录顶层**的 `.ts` 文件**会被注册**

2. **子目录的 `index.ts` 文件会被注册**；但 Nuxt4 已废弃

3. 子目录的**其他 `.ts` 文件不会被注册**

   - 可以通过在 **`nuxt.config.ts`** 文件中显式配置：

     作用：**将`plugins/` 目录下子目录的非 `index.ts` 文件注册为插件**。

     ```typescript
     // nuxt.config.ts
     export default defineNuxtConfig({
       plugins: [
         '~/app/plugins/bar/baz',   // 显式添加子目录插件
         '~/app/plugins/bar/foz',
       ]
     })
     ```

#### 插件执行顺序

Nuxt 规定**以插件的文件命名来控制执行顺序**。如：

```
plugins/
├── 01.global-guards.ts   # 最先执行
├── 02.analytics.ts       # 其次执行
├── 03.i18n.ts            # 第三执行
├── components.ts         # 最后执行（无数字前缀）
└── directives.ts
```

**注意**：文件名按**字符串排序**，不是数值。`10.myPlugin.ts` 会排在 `2.myPlugin.ts` 之前。因此建议对个位数补零。

##### 手动控制执行顺序

开发者可以通过在 `nuxt.config.ts` 文件中，通过 **`plugins` 选项来定义并配置插件的执行顺序**：

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  plugins: [
    { src: '~/plugins/analytics.ts', order: 1 },
    { src: '~/plugins/i18n.ts', order: 2 },
    { src: '~/plugins/components.ts', order: 3 }
  ]
})
```

- **`order` 属性：以数值大小控制插件执行顺序**

### defineNuxtPlugin(callback(nuxtApp)) 插件处理器

Nuxt 提供了 `defineNuxtPlugin(callback(nuxtApp))` 函数来创建全局插件，它有两种写法：

#### 语法

##### 函数式插件

语法：**`defineNuxtPlugin(callback(nuxtApp))`**

作用：接收 **`nuxtApp`** 参数表示 **Nuxt 应用实例**，包含 Vue 应用实例、SSR 上下文、生命周期钩子等...

通过 `nuxtApp` 参数可以获取到：

- **`vueApp`**： Vue 应用实例
- **`ssrContext`**：SSR 上下文（服务端）
- **`hooks`**：Nuxt 生命周期钩子
- **`provide`**：注入全局工具的方法

```typescript
export default defineNuxtPlugin((nuxtApp) => {
    console.log('插件已加载')
  	// nuxtApp 是 Nuxt 应用实例
})
```

##### 对象语法插件（官方推荐）

较函数式插件语法而言，对象语法增加了一些属性：

```typescript
// app/plugins/hello.ts
export default defineNuxtPlugin({
    name: '', // 插件名称，用于其他插件依赖声明它
    enforce: 'pre', // 控制执行时机，取值：'pre' || 'post'。pre表示在nuxt加载之前，post表示在nuxt加载之后
    parallel: false, // 是否并行加载
    dependsOn: [''], // 依赖的插件名称列表，表示该插件的执行需要依赖其他插件运行完毕之后才能执行
    async setup(nuxtApp) {
        // 插件逻辑，等价于 函数式插件
        console.log('插件执行');
    },
    hooks: {
        // 注册并执行 Nuxt 生命周期钩子
        'app:created'() {
            console.log('Vue 应用已创建');
        },
        'app:mounted'() {
            console.log('Vue 应用已挂载')
        }
    },
    env: {
        islands: true  // 是否在岛式组件中运行，默认 true
    }
})
```

注意：对象语法插件的配置是**静态化**的，**不能有任何表达式**，即**初始化就要赋予默认值**。如 `enforce: import.meta.server ? 'pre' : 'post'` 会破坏优化。

###### dependsOn 依赖声明执行

Nuxt 支持**一个插件 A 依赖另一个插件 B 执行**，通过 **`dependsOn` 声明**。原则是**插件 A 要等待 插件B 执行完毕后才能执行**。

```typescript
// app/plugins/01.my-plugin.ts
export default defineNuxtPlugin({
  name: 'my-plugin',
  setup() { /* ... */ }
})

// app/plugins/02.depending-plugin.ts
export default defineNuxtPlugin({
  name: 'depends-on-my-plugin',
  dependsOn: ['my-plugin'],  // 等待 my-plugin 执行完成
  async setup(nuxtApp) {
    // 此插件会在 my-plugin 之后执行
  }
})
```

###### parallel 插件加载策略

默认情况下，Nuxt 按照**顺序加载**插件（文件命名、`nuxt.config.ts` 配置）。

如果一个插件设置了 **`parallel: true`** 之后，**Nuxt 不会等待该插件加载完成，而是跳过它继续加载下一个插件**。

- **`parallel: false`：串行加载。当前插件加载完再加载下一个**
- **`parallel: true`：并行加载。跳过当前插件加载，直接加载下一个**

```typescript
// app/plugins/analytics.ts
export default defineNuxtPlugin({
  name: 'analytics',
  parallel: true,  // 不等待此插件完成，直接加载下一个
  async setup() {
    // 长时间运行的初始化
    await initAnalytics()
  }
})
```

#### provide 注入工具方法

Nuxt 的插件可以返回一个对象，该对象包含一个 `provide` 属性。

##### 语法

```typescript
// 函数式插件
export default defineNuxtPlugin(() => {
    return {
        provide: {
            //... 往 NuxtApp 注入的属性、方法...
            hello: (msg: string) => `hello ${msg}`,
            world: 'world'
        }
    }
})
```

作用：**向 Nuxt 应用实例中注入一些属性、工具方法，其他地方内可以通过 `useNuxtApp()` 来解构获取**。

##### useNuxtApp() 获取数据

Nuxt 提供了 **`useNuxtApp()`** 方法。

作用：**可以获取到 Nuxt 应用实例**，**插件 `provide` 注入的属性方法都会存储在这个 Nuxt 实例中，并以 `$xx` 的形式重命名**。

```vue
<script setup>
// 方式1：通过 useNuxtApp()
const nuxtApp = useNuxtApp()
const { $hello, $world } = nuxtApp

console.log($hello('world')) // hello world
console.log($world) // world

// 方式2：直接在模板中使用（自动解包）
</script>

<template>
  <div>{{ $hello('world') }}</div>
  <div>{{ $world }}</div>
</template>
```

注意：如果 `provide` 注入的是 **`ref` 或 `computed` 响应式数据**，在模板中**不会自动解包**，则需要 **`.value` 访问**。

> 官方建议：类似于**提供属性数据、方法**的函数，**尽量优先使用 `composables/` 目录下的 hooks 函数来完成**，而非 `provide`注入。
>
> > 示例：
> >
> > `composables/helloworld.ts`：
> >
> > ```typescript
> > export default useHelloWorld(world: string) {
> >     const hello = `hello ${world}`;
> >     const world = 'world';
> >     
> >     return { hello, world }
> > }
> > ```
> >
> > ```vue
> > <script setup>
> > const { hello, world } = useHelloWorld();
> > </script>
> > ```

#### App 客户端运行时钩子

在 `defineNuxtPlugin(callback(nuxtApp))` 函数中接收的 **`nuxtApp.hooks`** 属性提供了一个 **`hook()`** 函数，它用于**注册客户端运行时钩子及回调函数**。

##### 核心概念

- Hooks：客户端（Vue、Nuxt）生命周期事件点
- 执行时机：**SSR 渲染时注册，事件触发时执行**
- 主要用途：Vue 生命周期管理、页面错误处理、SSR 渲染拦截、page 页面加载处理...

##### nuxtApp.hook() 注册钩子

- **`nuxtApp.hook('<事件名>', <回调函数>)`**
- **`nuxtApp.hooks.hook('<事件名>', <回调函数>)`**

```typescript
export default defineNuxtPlugin((nuxtApp) => {
    nuxtApp.hook('<事件名>', <回调函数>)
})
```

Nuxt 根据**客户端应用层次**提供了如下常用的钩子事件：

##### Vue 生命周期

| 钩子                  | 参数     | 环境            | 描述                                            |
| :-------------------- | :------- | :-------------- | :---------------------------------------------- |
| **`app:created`**     | `vueApp` | 服务器 & 客户端 | 在**创建初始 `vueApp` Vue 应用实例**时调用      |
| **`app:beforeMount`** | `vueApp` | 客户端          | 在**挂载全局 Vue 应用之前**调用，仅在客户端调用 |
| **`app:mounted`**     | `vueApp` | 客户端          | 在 **全局Vue 应用初始化并在浏览器中挂载时**调用 |

> 与 `pages/` 目录下的 `.vue` 路由组件内生命周期的区别：
>
> - **`nuxtApp.hook('app:created' | 'app:beforeMount' | 'app:mounted')`**：【全局】
>   - 面向的是**全局 Vue 应用实例的创建、挂载阶段**；整个**服务端、客户端都会执行且只执行一次**。
> - **`.vue` 路由页面组件内的 `onBeforeMount`、`onMounted`**：【局部】
>   - 面向的是**页面级的 Vue 组件实例创建、挂载阶段**；在路由**页面切换**时**执行多次**

```typescript
// 全局 Vue 应用实例生命周期初始化
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hooks.hook("app:created", (vueApp) => {
    console.log("全局 Vue 应用实例已创建", vueApp);
  });

  nuxtApp.hooks.hook("app:beforeMount", (vueApp) => {
    console.log("全局 Vue 应用实例即将挂载", vueApp);
  });

  nuxtApp.hooks.hook("app:mounted", (vueApp) => {
    console.log("全局 Vue 应用实例已挂载", vueApp);
  });
});
```

##### 错误处理

Nuxt 应用中**客户端错误处理体系**的核心。它们在不同层级、不同时机被触发，用于捕获和处理**从 Vue 组件到整个应用的错误**。

| 钩子                      | 参数                  | 环境        | 描述                |
| :---------------------- | :------------------ | :-------- | :---------------- |
| **`vue:error`**         | `err, target, info` | 服务器 & 客户端 | 在 Vue 错误传播到根组件时调用 |
| **`app:error`**         | `err`               | 服务器 & 客户端 | 应用级错误发生时调用        |
| **`app:error:cleared`** | `{ redirect? }`     | 服务器 & 客户端 | 错误被清除时时调用         |

以上这 3 个钩子的触发顺序和职责是层层递进的：

1. **`vue:error`：组件级错误**

   当任何一个 Vue 组件的生命周期、`setup` 函数、渲染函数或事件处理器中抛出了**未被该组件自身通过 `onErrorCaptured()` 捕获的错误时**，这个钩子会**立即触发**。它是错误传播链条的第一环。

2. **`app:error`：应用级错误**

   当一个错误（通常是来自 `vue:error` 或路由中间件、API 调用等）未被任何地方处理，最终**向上冒泡到了 Nuxt 应用顶层**时，这个钩子会触发。它会**触发 Nuxt 的 `error.vue` 错误页面渲染**。

3. **`app:error:cleared`：错误清除事件**

   当**通过 `clearError()` 函数手动清除了当前的应用错误时**触发。这通常发生在用户点击了错误页面上的“返回首页”按钮之后。

错误处理的完整执行顺序流程图：

![](media/错误处理的完整执行顺序流程.png)

总结与最佳实践：

| 钩子                    | 职责                           | 最佳实践                                                     |
| :---------------------- | :----------------------------- | :----------------------------------------------------------- |
| **`vue:error`**         | **组件级错误**的第一道防线。   | 1. 用于**细粒度错误上报**，可以附加发生错误的组件信息。 2. 可以**阻止错误传播**，实现局部降级（例如，一个小组件出错，不影响整个页面）。 |
| **`app:error`**         | **全局错误**的最终处理器。     | 1. 用于**全局错误上报**，是上报到日志服务的最后机会。 2. 通常不在这里做阻断，而是让 Nuxt 自动渲染 `error.vue`。 |
| **`app:error:cleared`** | 用户主动**清除错误**后的回调。 | 1. 用于**清理临时状态**（例如重置 loading 标志）。 2. 发送**用户行为分析**，了解用户何时、如何从错误中恢复。 |

###### 案例

> 通过插件注册错误处理钩子：
>
> 注意：为确保捕获到组件级错误，需加上 **`.client` 后缀**让其仅在客户端运行。

```typescript
// app/plugins/error-handlers.client.js
// 注意：.client 后缀确保插件只在客户端运行
export default defineNuxtPlugin((nuxtApp) => {
  
  // 1. 监听 Vue 组件错误
  // 这个钩子会捕获所有组件内的错误，并且可以阻止错误继续向上传播
  nuxtApp.hook('vue:error', (error, instance, info) => {
    // error: 错误对象
    // instance: 发生错误的 Vue 组件实例
    // info: 错误信息字符串，如 'setup function'、'render function' 等
    console.log('🔴 [vue:error] 捕获到组件错误:', error.message)
    console.log('   错误信息:', info)
    console.log('   组件名称:', instance?.$options.name || 'Anonymous Component')
    
    // 你可以在这里上报错误到日志服务，然后决定是否让错误继续传播
    // 返回 false 可以阻止错误继续向上冒泡到 app:error
    // return false
  })

  // 2. 监听应用级错误
  // 这个钩子会在 Nuxt 准备显示错误页面之前触发
  nuxtApp.hook('app:error', (error) => {
    console.log('🟠 [app:error] 捕获到应用级错误:', error.message)
    console.log('   错误状态码:', error.statusCode)
    console.log('   完整错误对象:', error)
    
    // 这里通常是上报错误的最佳时机，因为这是最后一次能捕获到它的机会
    // reportErrorToService(error)
  })

  // 3. 监听应用错误被清除
  // 当调用 clearError() 时触发
  nuxtApp.hook('app:error:cleared', (error) => {
    // error: 刚刚被清除的错误对象
    console.log('🟢 [app:error:cleared] 错误已被清除:', error?.message)
    // 这里可以执行清理操作，比如重置一些状态、发送用户行为分析等
  })
})
```

> 创建 `error.vue` 错误页面来执行清除流程：

```vue
<!-- app/error.vue -->
<script setup>
import { clearError } from '#app'

const props = defineProps({
  error: Object
})

const handleClearError = () => {
  // 调用 clearError 函数会触发 'app:error:cleared' 钩子
  // 然后可以重定向到首页或其他安全页面
  clearError({ redirect: '/' })
}
</script>

<template>
  <div class="error-page">
    <h1>出错了！</h1>
    <p>状态码: {{ error.statusCode }}</p>
    <p>错误信息: {{ error.message }}</p>
    <button @click="handleClearError">
      返回首页
    </button>
  </div>
</template>
```



##### SSR 生命周期

| 钩子                 | 参数            | 环境   | 描述                          |
| :------------------- | :-------------- | :----- | :---------------------------- |
| **`app:rendered`**   | `renderContext` | 服务器 | 在 **SSR 页面渲染完成**时调用 |
| **`app:redirected`** | -               | 服务器 | 在 SSR 重定向之前调用。       |

- 页面性能监控：

  ```typescript
  // app/plugins/performance.ts
  export default defineNuxtPlugin((nuxtApp) => {
    let renderStartTime = 0
    
    // 监听路由开始
    nuxtApp.hook('page:start', () => {
      renderStartTime = Date.now()
    })
    
    // 监听页面渲染完成
    nuxtApp.hook('app:rendered', () => {
      const renderTime = Date.now() - renderStartTime
      
      console.log(`页面渲染耗时: ${renderTime}ms`)
      
      // 上报性能数据
      if (import.meta.client) {
        // 客户端渲染性能
        reportPerformance({
          type: 'client-render',
          duration: renderTime,
          url: window.location.pathname
        })
      }
    })
      
    // 跟踪所有重定向
    nuxtApp.hook('app:redirected', (redirectUrl) => {
     // 记录重定向统计
      if (import.meta.client) {
        analytics.track('redirect', { to: redirectUrl })
      }
    })
  })
  ```

##### 路由页面生命周期

Nuxt 中用来**监控路由页面切换导航过程**的运行时钩子。它们非常实用，可以用来实现加载进度条、性能监控、页面访问统计等功能。

| 钩子                       | 参数               | 环境  | 描述                                           |
| :----------------------- | :--------------- | :-- | :------------------------------------------- |
| **`page:start`**         | `pageComponent?` | 客户端 | 在 `NuxtPage` 内**页面导航开始时立即触发**                |
| **`page:loading:start`** | -                | 客户端 | 在 `NuxtPage` 内**仅在导航耗时过长时触发**（默认延迟约 200ms 后） |
| **`page:finish`**        | `pageComponent?` | 客户端 | 在**新页面渲染完成， `setup()` 运行时**调用                |
| **`page:loading:end`**   | -                | 客户端 | 在 `page:finish` 之后调用，**新页面的数据加载完成时**触发       |

注意：它们只在客户端运行，所以插件必须**加上 `.client` 后缀**。

- 加载进度条

  ```typescript
  // app/plugins/progress-bar.client.js
  export default defineNuxtPlugin((nuxtApp) => {
    // 创建一个 div 作为我们的进度条
    const progressBar = document.createElement("div");
    progressBar.id = "global-progress-bar";
    progressBar.style.cssText = `
      position: fixed;
      top: 0;
      left: 0;
      width: 0%;
      height: 3px;
      background-color: #00dc82;
      z-index: 99999;
      transition: width 0.3s ease;
      box-shadow: 0 0 2px #00dc82;
    `;
    document.body.appendChild(progressBar);
  
    let timeoutId = null;
  
    const startProgress = () => {
      // 先重置宽度
      progressBar.style.width = "0%";
      // 使用 requestAnimationFrame 确保过渡动画能生效
      requestAnimationFrame(() => {
        progressBar.style.width = "70%";
      });
    };
  
    const finishProgress = () => {
      progressBar.style.width = "100%";
      // 动画结束后隐藏进度条并重置宽度
      setTimeout(() => {
        progressBar.style.width = "0%";
        progressBar.style.opacity = "0";
      }, 300);
    };
  
    // 页面导航开始：立即开始进度条动画
    nuxtApp.hook("page:start", () => {
      // 清理之前的定时器
      if (timeoutId) clearTimeout(timeoutId);
      // 重置透明度并开始
      progressBar.style.opacity = "1";
      startProgress();
    });
  
    // 页面加载开始（慢导航）：可以什么都不做，或者让进度条动得更快一点，这里我们复用 startProgress
    nuxtApp.hook("page:loading:start", () => {
      // 这个钩子触发时，说明导航已经超过200ms，可以执行一些额外操作，比如让进度条再往前走一点
      progressBar.style.width = "85%";
    });
  
    // 页面加载结束：立即完成进度条
    nuxtApp.hook("page:loading:end", () => {
      finishProgress();
    });
  
    // 页面导航完成：确保进度条完成，作为兜底
    nuxtApp.hook("page:finish", () => {
      finishProgress();
    });
  });
  ```

  

### 在插件中使用 Composables

注意：由于**插件在 Vue 实例创建之前执行**，因此依赖 `onMounted` 等 Vue 生命周期的组合式函数将无法正常工作。

```typescript
// app/plugins/hello.ts
export default defineNuxtPlugin((nuxtApp) => {
  // ✅ 可以使用组合式函数
  const foo = useFoo()
  const config = useRuntimeConfig()
  
  // ⚠️ 注意限制：
  // - 如果组合式函数依赖其他插件，需确保执行顺序
  // - 依赖 Vue.js 生命周期的组合式函数可能无法正常工作
})
```

### 常见使用场景

#### 注册全局路由守卫

```typescript
// plugins/router-guards.ts
export default defineNuxtPlugin(() => {
  const router = useRouter()
  
  // 前置守卫
  router.beforeEach((to, from) => {
      //...
  })
  
  // 后置钩子
  router.afterEach((to) => {
      //...
  })
})
```

#### 注册全局中间件

```typescript
// plugins/global-middleware.ts
export default defineNuxtPlugin(() => {
  // 注册全局认证中间件
  addRouteMiddleware('global-auth', defineNuxtRouteMiddleware((to) => {
      //...
  }), { global: true })
  
  // 注册全局日志中间件
  addRouteMiddleware('global-logger', defineNuxtRouteMiddleware((to) => {
     //...
  }), { global: true })
})
```

#### 注册全局工具函数

```typescript
// plugins/utils.ts
export default defineNuxtPlugin((nuxtApp) => {
  // 工具函数
  const formatDate = (date: Date) => {
    return new Intl.DateTimeFormat('zh-CN').format(date)
  }
  
  const formatPrice = (price: number) => {
    return `¥${price.toFixed(2)}`
  }
  
  // 注入到 NuxtApp，通过 useNuxtApp() 访问
  return {
    provide: {
      formatDate,
      formatPrice
    }
  }
})
```

组件内使用：

```vue
<script setup>
const nuxtApp = useNuxtApp()
const formattedDate = nuxtApp.$formatDate(new Date())
const formattedPrice = nuxtApp.$formatPrice(99.9)
</script>
```

#### Vue 相关

##### 注册 Vue 全局组件

由于插件提供的 `nuxtApp` 参数可以访问 Vue 应用实例，故可以在 Vue 应用加载之前为其声明并注入一些全局组件。

- **`nuxtApp.vueApp.component`**

```typescript
// plugins/global-components.ts
import MyButton from '~/components/MyButton.vue'
import MyModal from '~/components/MyModal.vue'

export default defineNuxtPlugin((nuxtApp) => {
  // 注册全局组件
  nuxtApp.vueApp.component('MyButton', MyButton)
  nuxtApp.vueApp.component('MyModal', MyModal)
})
```

##### 注册 Vue 全局指令

- **`nuxtApp.vueApp.directive`**

```typescript
// plugins/directives.ts
export default defineNuxtPlugin((nuxtApp) => {
  // 自定义指令：v-focus
  nuxtApp.vueApp.directive('focus', {
    mounted(el) {
      el.focus()
    }
  })
  
  // 自定义指令：v-permission
  nuxtApp.vueApp.directive('permission', {
    mounted(el, binding) {
      const user = useSupabaseUser()
      if (!user.value || user.value.role !== binding.value) {
        el.style.display = 'none'
      }
    }
  })
})
```

##### 注册 Vue 插件

- **`nuxtApp.vueApp.use`**

```typescript
// app/plugins/vue-plugin.client.ts
import VueGtag from 'vue-gtag-next'

export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.vueApp.use(VueGtag, {
    property: { id: 'GA_MEASUREMENT_ID' }
  })
})
```

##### 添加 Vue 应用生命周期钩子

- **`nuxtApp.hook`**：可以监听 Vue 应用的生命周期钩子

```typescript
// plugins/hooks.ts
export default defineNuxtPlugin((nuxtApp) => {
  // 监听 Nuxt 生命周期
  nuxtApp.hook('app:created', (vueApp) => {
    console.log('Vue 应用已创建')
  })
  
  nuxtApp.hook('app:beforeMount', () => {
    console.log('应用准备挂载')
  })
  
  nuxtApp.hook('app:mounted', () => {
    console.log('应用已挂载')
  })
})
```

#### 初始化第三方库

```typescript
// plugins/i18n.ts
import { createI18n } from 'vue-i18n'

export default defineNuxtPlugin((nuxtApp) => {
  const i18n = createI18n({
    locale: 'zh-CN',
    messages: {
      'zh-CN': { welcome: '欢迎' },
      'en-US': { welcome: 'Welcome' }
    }
  })
  
  nuxtApp.vueApp.use(i18n)
  
  return {
    provide: {
      i18n: i18n.global
    }
  }
})
```

`analytics.client.ts` 在客户端加载第三方库资源：

```typescript
// plugins/analytics.client.ts
export default defineNuxtPlugin(() => {
  // 只在客户端加载 Google Analytics
  const script = document.createElement('script')
  script.src = 'https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX'
  script.async = true
  document.head.appendChild(script)
  
  window.dataLayer = window.dataLayer || []
  window.gtag = function() { window.dataLayer.push(arguments) }
  window.gtag('js', new Date())
  window.gtag('config', 'G-XXXXXXXXXX')
})
```

#### 获取异步数据

也可以获取异步数据，把异步数据注入给 Vue 实例：

```typescript
// plugins/config.ts
export default defineNuxtPlugin(async () => {
  try {
    const { data } = await useFetch('/api/config')
    return {
      provide: {
        config: data.value
      }
    }
  } catch (error) {
    console.error('加载配置失败:', error)
    // 返回默认配置
    return {
      provide: {
        config: { theme: 'light', language: 'zh' }
      }
    }
  }
})

// User.vue 组件内
const nuxtApp = useNuxtApp();

const config = nuxtApp.$config;
```

## 状态管理

Nuxt 4 提供了一套灵活的状态管理方案，开发者可以根据项目规模在 **轻量级内置方案** 和 **企业级专业方案** 之间做选择。

- 轻量级应用：`useState()` 函数
- 复杂级应用：`Pinia` 库

### useState() 状态存储

Nuxt 提供强大的状态管理库和 `useState()` 组合式函数，该函数创建的状态是**响应式的，且能在服务端与客户端之间共享**。

`useState()` 函数是一个支持 SSR 的 Vue `ref()` 替代方案，专门用于创建**支持 SSR（服务端渲染）的响应式共享状态**。它内部的值在服务端渲染后会被保留，返回给客户端完成注水处理，并通过唯一键在所有组件之间共享。

注意点：**`useState()` 函数保存的状态主要用于跨组件共享，它并不是持久化存储的！**

#### 语法

- **`useState(key, () => value)`** 
  - **`key`**：**状态的唯一键**。确保状态能在全局共享。
  - **`() => value`**：**状态值**。**必须使用一个匿名函数返回值，默认为 `undefined`。**

作用：**保存一个 `{ key:value }` 键值对数据为 `ref` 类型，并跨组件共享；即一次定义，多处使用**。

```typescript
const user = useState('user', () => ({ userName: 'Jack', age: 18 }));

const key = useState('key'); // 省略初始值，默认为 undefined
const key2 = useState('key2', () => undefined); // 显式返回 undefined
```

- 获取：**通过 `useState(key)` 的 `key` 键获取**。由于 **`useState()` 返回的是一个 ref 类型**，故**需要 `.value` 来获取值**。

```typescript
const user = useState('user').value; // 获取 user 状态数据

const { userName, age } = useState('user').value; // 解构 user 状态数据
```

##### 结合 TypeScript

```typescript
interface UserProp {
    userName: string;
    age: number;
}

const user: UserProp = useState<UserProp>({ userName: 'Jack', age: 18 });
```

##### JSON 序列化问题

由于 `useState` 需要在服务端和客户端之间通过 JSON 格式序列化数据，所以**值为`undefined` 的属性会丢失**！

```typescript
// 服务端
const data = useState('data', () => ({ foo: undefined, bar: null }))

// 序列化后传输到客户端
// 客户端接收到的数据变成：{ bar: null }
// foo 属性会丢失！
```

原理：`useState()` 内部会自动处理 SSR ，原理是**将 `useState()` 内的数据转化为 JSON 格式处理**；所以在使用 `useState()` 函数时，尽量**避免保存不能被 JSON 格式解析的数据**，如：**undefined、class 类实例、function 函数、Symbol...** 都不能被 `JSON.stringify()` 函数序列化。

**解决方案**：

- **用 null 代替 undefined**
- 或者使用 `shallowRef` 配合 Pinia（避免序列化）

#### 基本用法

Nuxt 推荐将处理 `useState()` 状态管理的逻辑函数**放在 `composables/` 目录下**，做成一个高复用、低耦合的 Hooks 函数对外提供：

```typescript
// composables/useCounter.ts
export const useCounter = () => {
  // 使用唯一 key 来确保状态在全局共享
  const count = useState<number>('counter', () => 0)
  
  const increment = () => { count.value++ }
  const decrement = () => { count.value-- }
  
  return { count, increment, decrement }
}
```

在组件中使用：

```vue
<script setup>
const { count, increment } = useCounter()
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
  </div>
</template>
```

#### 注意事项

- **必须使用唯一 key**：通过 `useState('uniqueKey', initFn)` 的第一个参数确保状态在全局共享

- **只存可序列化的数据**：不要存储类实例、函数或 Symbol，否则会触发 "Cannot stringify arbitrary non-POJOs" 错误

- **避免在 `setup` 外定义**：不要在 `<script setup>` 外部使用 `const state = ref()`，这会在服务端跨请求共享状态，导致内存泄漏

- **性能优化**：对于大型对象，可结合 `shallowRef` 使用来避免深层响应式开销

- ```typescript
  // 不要在 useState 初始化函数中直接使用异步
  const data = useState('data', async () => {
    return await $fetch('/api/data') // 会执行两次
  })
  
  // 不要在组件中直接调用异步初始化（每次渲染都会执行）
  const data = useState('data', () => null)
  await $fetch('/api/data').then(res => data.value = res) // 缺少去重
  ```

#### 异步初始化数据

大多数情况下，`useState()` 的状态数据都是通过异步请求来初始化的。

##### callOnce(callback)

> Nuxt 提供的全局工具函数。开发者可以通过 **`callOnce()` 函数配合 `useState()` 函数**来**处理异步状态数据的初始化**。

###### 为什么需要 callOnce？

由于 **Nuxt 应用代码会在服务端和客户端同时执行**，即类似于 `fetch()` 这样的异步请求代码会同时在服务端与客户端都执行一次：

> ```vue
> <script setup>
> // ❌ 错误做法：直接在 useState 初始化函数中调用异步 API
> const data = useState('data', async () => {
>   console.log('获取数据...')
>   return await $fetch('/api/data') // 这会执行几次？
> })
> </script>
> ```
>
> 执行过程：
>
> - 服务端：执行 1 次（SSR 渲染时）
> - 客户端水合：又执行 1 次（ hydration 时）
>
> 结果：同样的数据被请求了 2 次，浪费资源。

所以，核心原因就是**为了避免在服务端渲染与客户端水合过程中重复请求**，Nuxt 提供了 **`callOnce()`** 函数来避免这种情况的出现。

###### 基本用法

作用：**接收一个 `callback` 回调函数，回调函数内的代码只会在服务端渲染时执行且只执行一次**，之后会把结果数据序列化传递给客户端管理。

```typescript
interface UserProp {
  name: string;
  age: number;
}

export const useFetchData = () => {
    const asyncUser = useState<UserProp | null>("data", () => null); // 先初始化为 null，等待异步获取结果后再次赋值
    
    // 使用 callOnce() 确保只在服务端执行一次
    callOnce(async () => {
        asyncUser.value = await $fetch('/api/getData');
    })
    
    return { data };
}
```

执行过程：

```
[服务端] 数据获取完成
[客户端水合] (跳过，因为已经在服务端执行过)
```

1. **适用场景**：全局配置、元数据、权限等只需要初始化一次的数据
2. **不适用场景**：用户交互触发的数据、实时更新的数据

由于 `useState() + callOnce()` 的组合写起来比较麻烦，Nuxt 于是又提供了更便捷的 `useAsyncData()` 函数。

##### useAsyncData

你只需要在页面加载时获取一次数据，**优先考虑 `useAsyncData`**，它提供了更完善的 API 和更好的开发体验。`useState + callOnce` 更适合那些需要手动控制状态，或者需要与其他状态组合的复杂场景。



#### clearNuxtState() 清除缓存

作用：**删除 `useState()` 缓存的状态数据**。

语法：

```typescript
clearNuxtState(key: string | string[]);
```

参数：

- `key`：**一个或多个在 `useState` 中使用的键**，用于**删除它们的缓存状态**。如果**未提供键**，则**所有状态**都将被失效。

示例：

```typescript
const asyncUser = useState<UserProp | null>("data", () => null);

function clearState(key: string) {
  key ? clearNuxtState(key) : clearNuxtState();
  console.log(useState("data")); // Proxy { value: undefined }
  // clearNuxtState(key); // 删除指定的 state 数据
  // clearNuxtState(); // 删除所有 state 数据
}

clearState('data')
```

### Pinia 库

`Pinia` 是 Vue3 提供的一个专门用于管理 State 跨组件状态共享的第三方库，它采用 `Store` 模式运行。

- 针对于复杂应用场景，推荐使用 `Pinia` 库。

官网：https://pinia.vuejs.org/zh/introduction.html

#### 安装、下载

Nuxt 提供了专门的集成模块，开发者可以通过以下命令来安装 `Pinia`：

```bash
npx nuxi@latest module add pinia | npx nuxt module add pinia
```

Nuxt 采用 **`module` 模块**的形式来为应用项目自动添加 `@pinia/nuxt` 和 `pinia` 依赖。

安装完成后，在 `nuxt.config.ts` 文件中注册模块：

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
    modules: ['@pinia/nuxt']
})
```

#### 开始使用

由于 `Pinia` 是客户端状态管理，所以推荐放在 `app/stores/`目录下。在 Nuxt 中，正常使用 `Pinia`的规范即可。

##### 创建 Store

```typescript
import { defineStore } from "pinia";

enum AdminLevel {
  Admin = 1,
  SuperAdmin = 2,
}

type AdminRole = "Admin" | "SuperAdmin";

export interface AdminProp {
  name: string;
  role: AdminRole;
  level: AdminLevel;
  lastLoginTime: Date;
}

export const useAdminStore = defineStore("admin", {
  state: () => {
    return {
      admin: {} as AdminProp,
    };
  },
  // 同步函数，用于修改 state 的值
  actions: {
    setAdmin(admin: AdminProp) {
      this.admin = admin;
    },
  },
  // 计算属性
  getters: {
    isAdmin(): boolean {
      return this.admin.level === AdminLevel.Admin;
    },
    isSuperAdmin(): boolean {
      return this.admin.level === AdminLevel.SuperAdmin;
    },
  },
});
```

在组件中使用：

> `@pinia/nuxt` 模块自动导入了 `defineStore` 和 `storeToRefs()` 等 API，也会自动导入 `stores` 目录下的所有 store，因此你可以直接在组件中使用。

```vue
<template>
  <div>
    <p>{{ admin }}</p>
    <p>{{ adminStore.isAdmin }}</p>
    <p>{{ adminStore.isSuperAdmin }}</p>

    <button @click="setAdmin">setAdmin</button>
  </div>
</template>

<script setup lang="ts">
const adminStore = useAdminStore(); // Nuxt 自动导入了 pinia 的 store

const admin = storeToRefs(adminStore); // 建立响应式，storeToRefs 会自动推断类型

function setAdmin() {
  adminStore.setAdmin({
    name: "Jack",
    role: "Admin",
    level: 1,
    lastLoginTime: new Date(),
  });
}
</script>
```

#### 自定义 store 扫描目录

开发者可以通过 `nuxt.config.ts` 配置文件中的 `pinia` 选项**自定义 Nuxt 对于 `app/stores/` 目录下的文件扫描**。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@pinia/nuxt'],
  pinia: {
    // 只有这两个目录下的文件会被 Nuxt 扫描并自动导入
    storesDirs: ['./app/stores/**', './app/custom-stores/**'],
  },
})
```

### useCookie() Cookie 操作

`useCookie()` 是 Nuxt3/4 提供的一个组合式函数，用于**在服务端与客户端之间进行通用的、响应式的 Cookie 读写操作**。

特性：

- **SSR 友好**：在服务端、客户端之间都能运行
- **响应式**：返回的是一个响应式的 `ref` 对象，修改会自动同步到 Cookie
- **自动序列化**：支持存储对象、数组等复杂类型
- **类型安全**：完整的 TypeScript 支持

> 注意：Cookie 值仅支持在客户端操作。

#### 语法

`useCookie()` 返回的是一个 **`ref` 类型**的值，需**通过 `.value` 进行操作**。它是自动导入的，有两种写法：

##### 简单使用

- 定义并赋值 Cookie：

```typescript
// 获取或创建 Cookie
const theme = useCookie('theme');

theme.value = 'dark'; // 设置值 （自动保存到 cookie 中）

theme.value = null; // 删除 cookie 
```

- 获取 Cookie 值

```typescript
const theme = useCookie('theme');

conosle.log(theme.value); // dark
```

##### 带配置选项

```typescript
useCookie('key', {
    default: () => any, 	// 默认值
    maxAge: number,			// Cookie 最大存活时间（秒），有效期
    expires?: Date,         // Cookie 过期时间
    path?: string,           // Cookie 生效路径（默认 '/'）
    domain?: string,         // Cookie 生效域名
    sameSite?: 'lax' | 'strict' | 'none',  
    // lax: 允许第三方网站访问, none: 允许第三方网站访问, strict: 不允许第三方网站访问
    secure?: boolean,         // 是否仅 HTTPS 传输
    httpOnly?: boolean,       // 是否仅服务端访问（默认 false）
    encode?: (value: string) => string,    // 对 Cookie 编码函数
  	decode?: (value: string) => string,    // 对 Cookie 解码函数
})
```

示例：

```typescript
// useCookie(): 带配置的 cookie
const id = useCookie("id", {
  default: () => useId(), // 默认值
  maxAge: 60 * 60 * 24 * 30, // 30 天
  expires: new Date(Date.now() + 60 * 60 * 24 * 30), // 30 天
  path: "/", // Cookie 有效路径
  domain: "localhost", // 域名
  sameSite: "lax", // lax: 允许第三方网站访问, none: 允许第三方网站访问, strict: 不允许第三方网站访问
  secure: false, // 是否仅 HTTPS 访问，true: 仅 HTTPS 访问，false: 允许 HTTP 和 HTTPS 访问
  httpOnly: false, // 是否仅 HTTP 访问，true: 仅 HTTP 访问，false: 允许 JS 访问
  encode: (value: string) => encodeURIComponent(value), // 编码
  decode: (value: string) => decodeURIComponent(value), // 解码
});
```

#### 结合TypeScript

```typescript
// 定义类型
interface UserPreferences {
  theme: 'light' | 'dark'
  fontSize: number
  notifications: boolean
}

// 类型安全的 cookie
const preferences = useCookie<UserPreferences>('preferences', {
  default: () => ({
    theme: 'light',
    fontSize: 16,
    notifications: true
  })
})

// ✅ 类型安全
preferences.value.theme = 'dark'  // 正确
// preferences.value.theme = 'invalid'  // ❌ TypeScript 报错
```

## 数据获取

Nuxt4 提供了三个核心层次的数据获取方案，从简单的客户端请求到全栈 SSR 安全的数据获取，开发者可以根据场景自由选择。

Nuxt 内置了两个组合式API和一个库，用于在浏览器或服务器环境中执行数据获取：

- **`$fetch()` 库**：发起请求的最简单方式
- **`useFetch()` 组合式函数**：是 `$fetch()` 的封装，在通用渲染模式中只会获取一次数据
- **`useAsyncData()` 组合式函数**：与 `useFetch()` 类似，但提供更精细的控制

它们的主要区别在于使用场景和功能特性：

| 方案               | 适用场景                         | SSR 安全 | 自动去重 | 阻塞导航 |
| :----------------- | :------------------------------- | :------- | :------- | :------- |
| **`$fetch`**       | 客户端交互（表单提交、点击事件） | ❌        | ❌        | ❌        |
| **`useFetch`**     | 页面级数据获取（最常用）         | ✅        | ✅        | ✅        |
| **`useAsyncData`** | 复杂逻辑、多请求合并、精细控制   | ✅        | ✅        | ✅        |

### 环境配置

在 Nuxt 项目中，可以通过 `nuxt.config.ts` 文件配置 API 的 `base` 请求根路径，以作用全局接口。

#### runtimeConfig 运行时配置

作用：`nuxt.config.ts` 文件提供的 **`runtimeConfig`** 选项表示**运行时配置**，用于**服务端与客户端运行时访问**。

##### public 公共配置

作用：定义**在服务端与客户端都可以访问的公共环境变量**。

> 注：除了 `public` 之外的属性都是后端的**私有环境变量**，客户端不可访问。

- **`apiBase`：公共环境变量**；定义 **API 请求接口地址的根路径**
  - **`process.env.NUXT_PUBLIC_API_BASE`**：Nuxt 内置的环境变量；表示**API 请求接口地址的默认根路径，默认为 `undeifned`**。

```typescript
export default defineConfig({
    // 运行时配置，可以通过 useRuntimeConfig() 获取
    runtimeConfig: {
        // 在客户端和服务端都可以访问的环境变量
        public: {
            // 环境变量：API 请求接口地址
            apiBase: process.env.NUXT_PUBLIC_API_BASE || "http://localhost:3001"
        }
    }
})
```

#### useRuntimeConfig() 获取配置

在 Nuxt 中，推荐使用 `useRuntimeConfig()` 组合式函数来读取 Nuxt 项目的运行时配置，可以通过它来获取 API 请求接口地址并处理。

```typescript
const config = useRuntimeConfig(); // 获取运行时配置

const { data } = await $fetch<FetchData>(`${config.public.apiBase}/users`);
```



### $fetch()

描述：**`$fetch()` 是 Nuxt 内置的 `ofetch` 库的全局别名**，与原生 `fetch()` 类似但更强大，它是最简单的数据请求方式。

```typescript
$fetch('api', options)
```

参数：

- **`api`：请求的 API 接口路径**
- **`options`：接口参数**
  - **`method`： 请求方式；**取值 `GET` | `POST` | `OPTIONS` | `DELETE`...
  - **`headers`：请求头**
  - **请求体：**
    - **`body`：POST 请求体**
    - **`query`：GET 方式的 query 请求参数**
  - **`responseType`：返回结果数据的接收类型**。取值：`stream` | `json` ...
  - **`baseURL`：API 请求接口的根路径** 

示例：

> 可以像使用原生 `fetch()` 一样使用 `$fetch()`

```typescript
interface FetchData {
  data: any;
  message: string;
}

const { data } = await $fetch<FetchData>(`/users`, {
  baseURL: 'http://localhost:3001',
  method: "GET",
  headers: {
    "Content-Type": "application/json",
  },
  body: {},
  query: {
    id: 1,
  },
  responseType: "json",
});
```

#### 调用位置区别

| 调用位置                                  | 执行环境                          | 是否推荐     |
| :---------------------------------------- | :-------------------------------- | :----------- |
| 组件顶层（`<script setup>` 顶层 `await`） | **服务端 + 客户端**（各执行一次） | ❌ **不推荐** |
| 事件处理器（`@click`、表单提交等）        | **仅客户端**                      | ✅ **推荐**   |
| API 路由（`server/api/*.ts`）             | **仅服务端**                      | ✅ **推荐**   |

#### 注意点

- `$fetch()` 不要在 `<script setup>` 顶层使用：

  因为 Nuxt 是 SSR 框架，**组件内的代码会在服务端和客户端各执行一次**，顶层 `await $fetch()` 会导致两次请求，造成不必要的资源浪费。

  正确方案：**应该把 `$fetch()` 代码放在事件中定义，等客户端自己去调用**。

  ```vue
  <script setup lang="ts">
  // ✅ 正确：在事件处理中使用 $fetch
  async function submitForm() {
    const result = await $fetch('/api/submit', {
      method: 'POST',
      body: { name: 'John', email: 'john@example.com' }
    })
    console.log('提交成功', result)
  }
  
  // ❌ 错误：在 setup 顶层使用 $fetch 会导致双重请求
  // const data = await $fetch('/api/data')  // 服务端 + 客户端各请求一次
  </script>
  
  <template>
    <button @click="submitForm">提交</button>
  </template>
  ```

#### Nuxt 的 SSR 优化机制

Vue 内部有一个机制叫做 **SSR 自动同构（序列化）**。表示 Vue 的 SSR 不仅仅是渲染 HTML，它还会**“智能”的复用服务端已经完成的工作，避免在客户端重复劳动**。

之前提到，`$fetch()` 数据获取尽量不要在 `<script setup/>` 中顶层使用，因为 Nuxt 是一个全栈框架，会**把应用组件内的代码在服务端渲染与客户端渲染各执行一次**，从而导致重复请求。

但 Nuxt 有一个预期机制：

​	Nuxt 的 SSR 编译器在遇到 《`<script setup>` 顶层编写 `await fetch() `》 这样的类似代码时会帮你做一层优化；Nuxt 并没有把它当成一个简单的客户端请求，它的处理流程是：

1. **服务端执行：**
   1. Nuxt 在服务器上渲染页面组件
   2. 它执行到 `const data = await fetch()`，服务器成功发起请求，并拿到了数据 `data`
   3. 此时，**Nuxt 会自动捕获 `data` 结果数据，并将其序列化后嵌入到最终生成的 HTML 当中。（通常是一个 `<script>` 标签内，作为 `window.__NUXT__` 属性的一部分）**
2. **客户端激活（Hydration）：**
   1. 浏览器加载了这个包含数据的 HTML
   2. Vue 开始激活应用
      1. 当它执行到 `<script setup>` 中的同一行代码 `const data = await fetch()` 时，它发现这个请求的结果已经存在于从服务端传递过来的状态中了
   3. 于是，**Vue 不会真的再去发送一次网络请求；而是直接使用已经序列化好的数据，并将客户端这个 `await` 标记为 “已解决”，代码继续往下执行。**

总结：SSR 优化过程：**服务端获取数据 → 序列化到 HTML → 客户端复用数据**，避免重复请求。

因此，这个机制不仅保证了安全请求，且避免了不必要的客户端渲染开销。

### useFetch() 【推荐】

`useFetch()` 是 Nuxt 中最常用的数据获取方式，它是 **`useAsyncData()` + `$fetch()` 组合的 SSR 安全封装**，能**自动处理数据从服务端到客户端的传递，避免重复请求**。

- **`useFetch()` = `useAsyncData()` + `$fetch()`**

优势：

- **简单**：自动处理缓存、去重、状态管理
  - 去重：`useFetch()` 能确保同样的请求在服务端执行之后，在客户端注水过程中不会再次发起重复请求，即安全的 SSR 封装。
- **强大**：支持响应式 URL、自动刷新、错误重试
- **安全**：SSR 友好，自动避免双重请求
- **灵活**：覆盖 80% 的数据获取场景

#### 底层实现

`useFetch()` 是 **`useAsyncData()` + `$fetch()` 组合使用的语法糖**；它**底层使用 `$fetch()` 发起请求，返回经过 `useAsyncData()` 精细化处理后的结果数据**。

`useFetch()` 简化版源码：

```typescript
// Nuxt 源码简化版
export function useFetch(url, options) {
  // 1. 规范化 key
  const key = options?.key || url
  
  // 2. 创建 $fetch 请求函数
  const fetcher = () => $fetch(url, options)
  
  // 3. 用 useAsyncData 包装
  return useAsyncData(key, fetcher, options)
}
```

#### 基本语法

`useFetch()` 提供了很多的返回值、`options` 参数用于精细化的控制数据请求及相关逻辑使用场景。

```typescript
useFetch('api', options)
```

参数：

- **`api`：API 请求接口地址**
- **`options`：用于精细化控制请求的配置**

注：`useFetch()` **只适合简单的 fetch HTTP 请求**，若要使用**复杂异步数据请求操作，需使用 `useAsyncData()`**。

示例：

> 一个最基本的简单 GET 请求：

```typescript
const config = useRuntimeConfig();

const { data } = await useFetch(`${config.public.apiBase}/users`);
console.log(data.value);
```

#### 返回值

```typescript
const {
    data, // 响应式数据 ref
    pending, // 加载状态 ref
    error, // 错误对象 ref
    status, // 加载状态 'idle' | 'pending' | 'success' | 'error'
    refresh, // 手动刷新数据回调
    execute // refresh 别名
    clear, // 清空数据
} = await useFetch('api', options)
```

`useFetch()` 组合式函数具有如下返回值：

- **`data`**：请求返回的**响应式结果数据**
- **`pending`：true/ false。请求是否为 `pending` 等待状态**
- **`error`：请求错误信息**
- **`status`**：表示**请求状态**的字符串
  - **`idle`：初始化**
  - **`pending`：请求等待返回结果中**
  - **`success`：请求成功**
  - **`error`：请求错误**
- **`refresh()/execute()`**：执行该函数，**刷新状态，手动再次请求 API 接口**
- **`clear()`**：执行该函数，**清空本次请求的所有数据，重置为初始化状态**。
  - `data`、`error` 设置为 `undefined`、`status` 设置为 `idle`。

> 注意：**`data`、`pending`、`error` 、`status` 都是 Ref 类型的响应式数据**，故需要通过 **`.value` 访问它们的值**。

示例：

```vue
<template>
  <div>
    <div v-if="pending">loading...</div>
    <div v-else-if="error">
      {{ error }}
    </div>
    <pre v-else>{{ data?.data }}</pre>
    <button @click="refresh()">刷新请求</button>
    <button @click="clear()">清空数据</button>
  </div>
</template>

<script setup lang="ts">
interface UserData {
  data: any;
  message: string;
}
const config = useRuntimeConfig();

// 一次最简单的 GET 请求
const { data, pending, error, status, refresh, clear } =
  await useFetch<UserData>(`${config.public.apiBase}/users`);
console.log(error.value, pending.value, status.value);
</script>
```

#### Key 共享缓存数据机制

Nuxt 出于性能优化考虑，为 `useAsyncData` 和 `useFetch()` 的数据获取方案提供了一套**通过 `key` 唯一键来共享缓存响应数据**的机制。

##### 《机制解释》

​	通过为**多个相同请求返回的响应体数据**设定一个**相同的 `key` 唯一键**，让这个 **`key` 指向同一份响应数据**，将其**转化为响应式类型**后，**缓存到 Nuxt 维护的 Map 集合中，以 { key: 响应数据 } 的形式建立映射关系** ；

​	其他页面若**发出相同 `key` 的请求**则会**先去 Nuxt  维护的 Map 集合中查找是否有这个 `key` 指向的缓存响应数据**，若**有则返回缓存数据，后续不再发起请求**，若**没有则发起新请求**，拿到新结果数据并建立缓存，以此达到数据优化效果；

​	且由于内部已经将响应结果数据转为响应式的，所以**当多个组件操作相同 `key` 指向的结果数据**时，**其他页面组件也会同步更新**。

最终达成了以下效果：

- **数据共享**：**相同的 key 指向同一份响应数据**

  ```typescript
  // 组件 A
  const { data: dataA } = await useAsyncData('users', () => $fetch('/api/users'))
  
  // 组件 B
  const { data: dataB } = await useAsyncData('users', () => $fetch('/api/users'))
  
  // ✅ dataA === dataB（同一个 ref 对象）
  console.log(dataA === dataB)  // true
  ```

- **请求去重**：**先检测当前请求的 `key` 是否在缓存有指向的数据，有则拿取缓存，不再发起请求，没有则发起新请求**

  ```typescript
  // 第一次调用
  const { data: users1 } = await useAsyncData('users', () => 
    $fetch('/api/users')  // ⚡ 发起网络请求
  )
  
  // 第二次调用（同一页面或不同组件）
  const { data: users2 } = await useAsyncData('users', () => 
    $fetch('/api/users')  // ✅ 不发起请求，直接从内存读取
  )
  
  // 内存缓存生命周期：整个页面会话期间
  ```

- **跨组件同步**：**多个组件操作同一个 `key` 请求返回的响应数据，会同步更新**

  ```vue
  <!-- ComponentA.vue -->
  <script setup>
  const { data: users } = await useAsyncData('users', fetchUsers)
  
  function addUser() {
    users.value.push({ id: 3, name: 'New User' })
    // ✅ ComponentB 会自动更新
  }
  </script>
  
  <!-- ComponentB.vue -->
  <script setup>
  const { data: users } = await useAsyncData('users', fetchUsers)
  // ✅ users 会自动包含新添加的用户
  </script>
  ```

> 可以在 Nuxt devtool 中看到：
>
> ![](media/缓存数据.png)

##### 《底层实现》

Nuxt 内部维护了一个**全局缓存 Map**：

```typescript
// Nuxt 内部简化实现
const nuxtPayload = {
    data: new Map(), // 存储 key => 响应数据
    pending: new Map() // 存储 key => Promise
}

// 当调用 useAsyncData 时
function useAsyncData(key, handler) {
    // 1、检查是否已有相同 key 的请求在进行中
    if (nuxtPayload.pending.has(key)) {
        // 若有，则等待同一个 Promise 返回
        await nuxtPayload.get(key);
        // 返回 Map 中以相同 key 存储的共享响应数据
        return { data: nuxtPayload.data.get(key) }
    }
    
    // 2、没有进行中的请求，则创建新请求，并将新请求的 key 和 响应数据 缓存到 Map 中
    const promise = handler();
    nuxtPayload.pending.set(key, promise);
    
    const data = await promise;
    const reactiveData = ref(data); // 转为 响应式 ref
    nuxtPayload.data.set(key, reactiveData);
    
    return { data }
}
```

##### Key 的规则

- **相同 key => 共享数据**
- **不同 key => 独立数据**

在 Nuxt 4 中，当多个调用共享同一个 key 时，以下选项**必须保持一致**，否则会触发警告或意外行为：

- `handler` 函数
- `transform` 函数
- `pick` 数组
- `getCachedData` 函数
- `default` 值
- `deep` 选项

##### 组件共享数据示例

- `useFetch`：

```typescript
const { data: UserData } = await useFetch({ key: "user-data"});

const { data: UserData2 } = await useFetch({ key: "user-data"});

// UserData 和 UserData2 指向同一份 ref 共享数据
```

- `useAsyncData`：

```vue
<!-- components/UserProfile.vue -->
<script setup lang="ts">
// 组件 A：使用 key 'users'
const { data: users1 } = await useAsyncData('users', () => 
  $fetch('/api/users')
)

// 组件 B：也使用 key 'users'
const { data: users2 } = await useAsyncData('users', () => 
  $fetch('/api/users')
)

// ✅ users1 和 users2 指向同一个响应式对象
// ✅ 只会发起一次网络请求
// ✅ users1.value 和 users2.value 始终同步

watch(users1, (newVal) => {
  console.log('users1 变化了')
  console.log('users2 也会同时变化', users2.value)
})
</script>
```

##### useFetch() 的特性

```typescript
// useFetch 自动使用 URL 作为 key
const { data } = await useFetch('/api/users')
// 内部自动生成 key = '/api/users'

// 带查询参数
const { data } = await useFetch('/api/users', {
  query: { page: 1 }
})
// 自动生成 key = '/api/users?page=1'

// 响应式 URL
const page = ref(1)
const { data } = await useFetch(() => `/api/users?page=${page.value}`)
// page 变化时，key 也会变化
// page=1: key = '/api/users?page=1'
// page=2: key = '/api/users?page=2'
```

##### 总结

| 要点             | 说明                                  |
| :--------------- | :------------------------------------ |
| **共享机制**     | Nuxt 内部使用 Map 存储 key → 数据映射 |
| **相同 key**     | 共享同一份响应式数据，只发起一次请求  |
| **不同 key**     | 独立的数据和请求                      |
| **useFetch**     | 自动使用 URL 作为 key                 |
| **useAsyncData** | 需要手动提供唯一的 key                |
| **最佳实践**     | 使用动态 key 隔离不同页面/参数的数据  |

**核心理解**：Key 就像是数据的**身份证号**，相同的身份证号指向同一个人（同一份数据），不同的身份证号就是不同的人（独立数据）。

#### 常用配置选项

`useFetch()` 函数提供了一系列配置选项用来对请求进行精细化控制：

##### 基本请求配置选项

```typescript
const { data, refresh } =
  await useFetch<BookDataType>(`${config.public.apiBase}/books`, {
    baseURL: "", //请求的基础路径，默认为空，即使用当前页面的路径
    method: "GET", // 请求方式
    body: {}, //post 请求体
    query: {}, // get query 请求参数
    responseType: "json", //响应数据类型
    headers: { // 请求头
      "Content-Type": "application/json",
    },
      
    cache: "default", //缓存策略，默认为 default，即使用浏览器默认缓存策略
    timeout: 5000, //请求超时时间，默认为 0，即不设置超时时间

    credentials: "include", //请求凭证，默认为 omit，即不发送凭证，可选值：omit、same-origin、include
    mode: "cors", //请求模式，默认为 cors，可选值：cors、no-cors、same-origin
    redirect: "follow", //请求重定向，默认为 follow，可选值：follow、error、manual
	//...
  });
```

##### default 默认值

作用：当请求失败时，返回默认值。类型必须一致。

```typescript
const config = useRuntimeConfig();
const { data: UserData, refresh } = await useFetch<ResponseDataType>(
  "/users",
  {
    baseURL: config.public.apiBase,
    default: () => ({ data: [], message: "" }), // 默认值，类型必须与 ResponseDataType 一致
  },
);
```

##### key 唯一标识符

Nuxt 使用 **key 来缓存和去重请求**。**发起相同 key 请求**的组件会**共享其返回的相同的响应式结果数据**。

默认情况下，`useFetch()` 规定**基于请求的 URL 地址自动生成 `key` 唯一标识符**，若想**显式设定 `key` 唯一键**，可使用 `key` 选项：

```typescript
const config = useRuntimeConfig();

const { data: UserData } = await useFetch<ResponseDataType<UserDataType>>(
  "/users",
  {
    server: false,
    baseURL: config.public.apiBase,
    key: "user-data",
  },
);
```

##### lazy 懒加载

默认情况下，**`useFetch()` 会阻塞路由导航，需等待数据获取完成才会跳转到目标路由页面**。底层机制采用的是 Vue3 的 `<Suspense>` 组件（等待其异步函数解析后再导航到新页面）。

于是，为了更好的用户体验，`useFetch()` 提供了 `lazy` 选项来**延迟数据获取**，即**先跳转到指定路由页面再发起数据获取的请求**。

> 跳转到目标路由页面后，先渲染页面骨架，并使用`useFetch()` 返回的 `pending/status`字段来填充加载中状态，直到数据获取完成后再填充数据视图。

```vue
<template>
  <div>
    <div v-if="userDataLazyPending">loading...</div>
    <pre v-else>{{ JSONUserDataLazy }}</pre>
  </div>
</template>

<script setup>
const { data: JSONUserDataLazy, pending: userDataLazyPending } =
  await useFetch<JSONUserDataType>(
    "https://jsonplaceholder.typicode.com/users/1?_delay=2000",
    {
      server: false,
      lazy: true,
    },
  );
</script>
```

###### useLazyFetch() 

`useLazyFetch` 是 `useFetch` 的**非阻塞版本**，是 `useFetch({ lazy: true })` 的快捷方式。

```vue
<script setup lang="ts">
// ❌ 阻塞模式：页面会等待数据返回后才渲染
const { data } = await useFetch('/api/users')
// 用户看到白屏直到数据返回

// ✅ 非阻塞模式：页面立即渲染，数据稍后加载
const { data, pending } = useLazyFetch('/api/users')
// 用户立即看到页面框架 + 加载状态
</script>
```

##### server 控制请求执行环境

默认情况下，**`useFetch()` 只会在服务端渲染时发起请求，并在客户端水合过程中将结果数据注入到 HTML 中**；通过 `server` 选项可以精确控制请求在哪个环节下执行。

- **`server` 选项：用于控制当前请求是否在服务端渲染时执行**
  - **`true`**：只在**服务端渲染时发起请求** 【默认】
  - **`false`**：只在**客户端渲染时发起请求**

```typescript
// 只在客户端执行请求
const { data: useDataClient } = await useFetch<ResponseDataType>(
  `${config.public.apiBase}/blogs`,
  {
    server: false,
  },
);
watch(
  () => useDataClient.value,
  () => {
    console.log("userDataClient", useDataClient.value);
  },
);

// 只在服务端执行请求
const { data: userDataServer } = await useFetch<ResponseDataType>(
  `${config.public.apiBase}/users`,
  {
    server: true,
  },
);
console.log("userDataServer", userDataServer.value);
```

##### pick 精简响应数据

作用：**只返回响应体结果数据中指定的字段**，减少响应式数据开销。

```typescript
interface adminDataType {
  name: string;
  email: string;
  avatar: string;
  role: string;
  createdAt: string;
}

// --------- pick 精简响应数据，只返回响应体数据中指定的字段
const { data: adminData } = await useFetch<adminDataType>(
  `${config.public.apiBase}/admin`,
  {
    server: false,
    pick: ["name", "role"], // 只返回 name 和 role 字段
  },
);

watch(
  () => adminData.value,
  () => {
    console.log("adminData", adminData.value);
  },
);
```

##### transform 数据截取转换

作用：**可以截取响应数据并对其进行处理**，最后返回处理后的结果数据。

```typescript
type ProductType = {
  id: number;
  name: string;
  description: string;
  price: number;
  stock: number;
  category: string;
  image: string;
};

interface ProductDataType<T> {
  list: T[];
  message: string;
}

const { data: ProductData } = await useFetch<ProductDataType<ProductType>>(
  `${config.public.apiBase}/products`,
  {
    server: false,
    // 拦截响应体数据并对其处理后返回新响应体数据
    transform: (products: ProductDataType<ProductType>) => {
      products.list = products.list.map((product: ProductType) => ({
        ...product,
        createTime: new Date().toString(), // 为每个数据对象添加一个 createTime 字段
      }));

      return products; // 最终返回处理后的响应体数据
    },
  },
);
watch(
  () => ProductData.value,
  () => {
    console.log("ProductData", ProductData.value);
  },
);
```

##### watch 监听参数变化、自动请求

作用：监听当前请求的请求参数，**若请求参数发生变化，则自动重新发起请求**。

```typescript
const queryAuthor = ref("李雷");
const { data: BookData } = await useFetch<BookDataType>(
  `${config.public.apiBase}/books`,
  {
    server: false,
    query: {
      author: queryAuthor,
    },
    watch: [queryAuthor], // 监听 queryAuthor 请求参数，当 queryAuthor 变化时，会重新发起请求
  },
);
watch(
  () => BookData.value,
  () => {
    console.log("BookData", BookData.value);
  },
);

function changeQueryAuthor() {
  queryAuthor.value = "韩梅梅";
}
```

##### immediate 控制自动执行

默认情况下，`useFetch()` 都是自动执行的，它提供了 `immediate` 选项可以控制是否立即执行。

作用：控制 `useFetch()` **是否立即执行发起请求**。

取值：

- **`true`：立即执行【默认】**
- **`false`：不立即执行，需通过调用 `useFetch()` 返回的 `refresh()/execute() `函数来手动发起请求**

```typescript
const { data: BookSyncData, refresh: BookSyncRefresh } =
  await useFetch<BookDataType>(`${config.public.apiBase}/books`, {
    server: false,
    immediate: false, // 不立即执行，需通过调用 useFetch() 返回的 refresh()/execute() 函数来手动发起请求
  });
watch(
  () => BookSyncData.value,
  () => {
    console.log("BookSyncData", BookSyncData.value);
  },
);

function getBooks() {
    BookSyncRefresh();
}
```

##### onRequest/onResponse 请求/响应拦截

- **`onRequest(req)`**：**拦截当前 `useFetch()` 的请求**，并接收一个 **`req` 请求体对象**
- **`onResponse(res)`**：**拦截当前 `useFetch()` 返回的响应**，并接收一个 **`res` 响应体对象**

```vue
<script setup lang="ts">
const token = useCookie('auth-token')

const { data } = await useFetch('/api/protected', {
  headers: {
    Authorization: `Bearer ${token.value}`
  },
  // 超时设置
  timeout: 5000,
  
  // 响应拦截
  onResponse({ response }) {
    if (response.status === 401) {
      navigateTo('/login')
    }
  }
})
</script>
```

##### getCachedData 自定义缓存行为

> `getCachedData` 是 `useAsyncData` 和 `useFetch` 中的一个**高级配置选项**，用于**自定义缓存行为**，允许你控制数据的读取逻辑。
>
> `getCachedData` 让你可以：
>
> 1. **自定义缓存源**（localStorage、sessionStorage、IndexedDB 等）
> 2. **控制缓存过期时间**
> 3. **实现离线优先策略**
> 4. **减少不必要的网络请求**

默认情况下， **`useAsyncData ` 和 `useFetch `会将数据自动缓存到内存中（同一个请求的生命周期）**。若想让响应数据**持久化存储**，可以**使用 transfrom 选项 -> 拦截响应并指定存储到某个源**，再**通过 getCachedData 选项 -> 从指定源中获取缓存数据**，以此实现自定义缓存行为。

###### 工作流程

解释：`useFetch()` 每次执行发起请求时，都会**先执行 `getCachedData` 看是否有缓存数据**：

- **若有则直接使用缓存**
- **返回 `null` 表示没有缓存；则发起请求去获取新响应数据**

```
调用 useAsyncData/useFetch
    ↓
执行 getCachedData(key)
    ↓
    ├─ 返回数据 → 直接使用缓存，不执行 handler ✅
    │
    └─ 返回 null → 执行 handler 获取新数据
                        ↓
                  数据返回后，你可以选择保存到缓存
```

###### 使用场景

- 使用 `localStorage` 持久化存储：

  ```typescript
  interface adminDataType {
    name: string;
    email: string;
    avatar: string;
    role: string;
    createdAt: string;
  }
  
  const { data: adminData } = await useFetch<adminDataType>(
    `${config.public.apiBase}/admin`,
    {
      server: false,
      // 请求成功后，拦截响应数据，并存储到 localStorage
      transform: (res) => {
        // 将响应数据存储到 localStorage。以 useFetch() / useAsyncData() 生成的 唯一key 作为键，值为响应结果数据
        if (import.meta.client) {
          window.localStorage.setItem(
            "adminData",
            JSON.stringify({ admin: res, time: Date.now() }),
          );
        }
        return res;
      },
      // 每次请求都从 localStorage 中获取缓存数据
      getCachedData: (key) => {
        if (import.meta.client) {
          const cached = window.localStorage.getItem(key);
          if (cached) {
            const { data, timestamp } = JSON.parse(cached);
  
            // 控制缓存时间
            if (Date.now() - timestamp < 5 * 60 * 1000) {
              return data;
            }
          }
        }
        // 如果没有缓存数据，则重新请求
        return null;
      },
    },
  );
  ```

- 离线缓存策略（PWA）：

  ```typescript
  const { data, error, refresh } = await useAsyncData('offline-data', 
    async () => {
      // 尝试从网络获取
      try {
        return await $fetch('/api/data')
      } catch (err) {
        // 网络失败，使用缓存
        const cached = await getOfflineCache('offline-data')
        if (cached) return cached
        throw err
      }
    },
    {
      getCachedData: (key) => {
        // 先返回缓存（如果有）
        return getOfflineCache(key)
      }
    }
  )
  ```

- 多级缓存策略：

  ```typescript
  const { data } = await useAsyncData('multi-level', () => $fetch('/api/data'), {
    getCachedData: (key) => {
      // 1. 优先内存缓存
      if (memoryCache.has(key)) {
        console.log('从内存缓存读取')
        return memoryCache.get(key)
      }
      
      // 2. 其次 sessionStorage
      const sessionCached = sessionStorage.getItem(key)
      if (sessionCached) {
        console.log('从 sessionStorage 读取')
        const data = JSON.parse(sessionCached)
        memoryCache.set(key, data) // 提升到内存
        return data
      }
      
      // 3. 最后 localStorage
      const localCached = localStorage.getItem(key)
      if (localCached) {
        console.log('从 localStorage 读取')
        const { data, timestamp } = JSON.parse(localCached)
        // 检查是否过期（1小时）
        if (Date.now() - timestamp < 60 * 60 * 1000) {
          memoryCache.set(key, data)
          sessionStorage.setItem(key, JSON.stringify(data))
          return data
        }
      }
      
      return null // 无缓存，发起请求
    }
  })
  ```



#### 响应式URL处理

Nuxt 的 `useFetch()` 提供了一个特性：**当 useFetch() 中 URL 中的请求参数发生变化时，会自动重新发起请求**。

有两种情况会触发自动请求的效果：

- 使用 getter 函数定义 URL，并添加响应式变量作为请求参数：

  ```vue
  <template>
    <div>
      <input type="text" ref="inputAuthor" placeholder="author" />
      <button @click="changeQueryAuthorText">changeQueryAuthorText</button>
    </div>
  </template>
  
  <script setup>
  const queryAutherText = ref("");
  const inputAuthorRef = useTemplateRef("inputAuthor");
      
  const { data: BookRefData } = await useFetch<BookDataType>(
    () => `${config.public.apiBase}/books?author=${queryAutherText.value}`,
    // 当 queryAutherText.value 发生变化时，会自动重新发起请求
    {
      server: false,
    },
  );
  watch(
    () => BookRefData.value,
    () => {
      console.log("BookRefData", BookRefData.value);
    },
  );
  
  function changeQueryAuthorText() {
    queryAutherText.value = inputAuthorRef.value?.value as string;
  }
  </script>
  ```

- 通过 `useFetch()` 提供的 `watch` 选项监听 `query` 请求参数变化：

  ```typescript
  const queryAuthor = ref("李雷");
  const { data: BookData } = await useFetch<BookDataType>(
    `${config.public.apiBase}/books`,
    {
      server: false,
      query: {
        author: queryAuthor,
      },
      watch: [queryAuthor], // 监听 queryAuthor 请求参数，当 queryAuthor 变化时，会重新发起请求
    },
  );
  watch(
    () => BookData.value,
    () => {
      console.log("BookData", BookData.value);
    },
  );
  
  function changeQueryAuthor() {
    queryAuthor.value = "韩梅梅";
  }
  ```

#### 最佳实践

```vue
<script setup lang="ts">
// 1. 始终使用 await
const { data } = await useFetch('/api/users')

// 2. 批量请求使用 Promise.all
const [users, posts] = await Promise.all([
  useFetch('/api/users'),
  useFetch('/api/posts')
])

// 3. 使用 useLazyFetch 处理条件请求
const { data, execute } = useLazyFetch('/api/data', {
  immediate: false
})
if (condition) {
  await execute()
}

// 4. 保持响应性
const { data } = await useFetch('/api/users')
// 在模板中使用 data，或使用 computed
const userName = computed(() => data.value?.name)
</script>
```

#### 使用场景

##### 分页列表

```vue
<script setup lang="ts">
const page = ref(1)
const pageSize = 20

const { data, pending, refresh } = await useFetch('/api/posts', {
  query: { page, limit: pageSize },
  watch: [page]  // page 变化时自动重新请求
})

function nextPage() {
  page.value++
}
</script>

<template>
  <div v-if="pending">加载中...</div>
  <div v-else>
    <div v-for="post in data" :key="post.id">{{ post.title }}</div>
    <button @click="nextPage">下一页</button>
  </div>
</template>
```

##### 等待依赖请求

```vue
<script setup lang="ts">
// 先获取用户列表
const { data: users } = await useFetch('/api/users')

// 等待 users 有值后再获取第一个用户的详情
const { data: firstUserDetails } = await useFetch(() => 
  users.value?.[0] ? `/api/users/${users.value[0].id}/details` : null
)
</script>
```

#### 总结对比

| 特性             | `useFetch` | `useAsyncData` + `$fetch` | `$fetch` 单独使用 |
| :--------------- | :--------- | :------------------------ | :---------------- |
| **SSR 数据传递** | ✅ 自动     | ✅ 自动                    | ❌ 需要手动处理    |
| **缓存去重**     | ✅ 自动     | ✅ 手动提供 key            | ❌                 |
| **pending 状态** | ✅ 自动     | ✅ 自动                    | ❌ 需手动          |
| **响应式 URL**   | ✅ 支持     | ⚠️ 需手动 watch            | ❌                 |
| **代码简洁度**   | ⭐⭐⭐⭐⭐      | ⭐⭐⭐                       | ⭐⭐                |
| **灵活性**       | ⭐⭐⭐⭐       | ⭐⭐⭐⭐⭐                     | ⭐⭐⭐⭐⭐             |



### useAsyncData()

`useAsyncData()` 是 Nuxt **最底层的数据获取函数**，提供了对异步数据处理的完全控制， `useFetch()` 就是基于它封装的。

核心特性：

- **服务端获取数据** → 序列化到 HTML
- **客户端复用数据** → 避免重复请求
- **缓存和去重** → 多个组件共享相同数据

#### 基本语法

```typescript
const { 
  data,      // 响应式数据（ref）
  pending,   // 加载状态（ref）
  error,     // 错误对象（ref）
  status,    // 'idle' | 'pending' | 'success' | 'error'
  refresh,   // 手动刷新数据
  clear,     // 清空数据
  execute    // 同 refresh
} = await useAsyncData(
  'unique-key',           // 唯一标识符（用于缓存和去重）
  handler  			// 异步数据获取函数
  options // 配置选项
)
```

参数：

- **`unique-key`**：**唯一键**，用于**缓存第二个参数 handler 的响应结果**。如果**不传递** `unique-key` 参数，则**自动生成**。
- **`handler`：异步数据获取函数**，**可以是任何异步操作**（SDK、GraphQL、多 `$fetch` 请求组合等）
- **`options`：配置选项，与 `useFetch()` 的配置选项一致**

示例：

```typescript
const {
  data: UserData,
  pending,
  error,
} = await useAsyncData<ResponseDataType>(
  "user-data",
  () => $fetch(`${config.public.apiBase}/users`),
  { server: false, default: () => ({ data: [], message: "" }) },
);
```

#### Key 唯一标识符

`useAsnycData()` 函数的第一个参数规定**必须手动传递一个 `key` 唯一标识符**，用于：

- **缓存响应数据**
- **去重请求**（**相同 key 的多个请求调用方共享同一个结果数据**）
- 在服务端与客户端之间传递数据

使用方式：

```vue
<script setup lang="ts">
// ✅ 正确：使用唯一的 key
const { data: user } = await useAsyncData(
  `user-${route.params.id}`,  // 包含动态参数
  () => $fetch(`/api/users/${route.params.id}`)
)

// ❌ 错误：固定 key 会导致不同页面共享数据
const { data: user } = await useAsyncData(
  'user',  // 所有用户页面都用同一个 key
  () => $fetch(`/api/users/${route.params.id}`)
)

// ⚠️ 不提供 key（会自动生成，但不推荐）
const { data } = await useAsyncData(() => $fetch('/api/data'))
</script>
```

#### Handler 异步数据获取

`useAsyncData()` 的第二个参数 `handler` 可以是**任意的异步请求操作**（**`useFetch` 仅支持 `$fetch`** ）。

```typescript
// $fetch 调用
const { data } = await useAsyncData('users', () => $fetch('/api/users'))

// 自定义异步操作，多 fetch 请求采用 Promise.all() 包装。这是 useFetch() 无法做到的
const { data: TotalData } = await useAsyncData('stats', async () => {
  const [userCount, postCount] = await Promise.all([
    $fetch('/api/users/count'),
    $fetch('/api/posts/count')
  ])
  return { userCount, postCount }
})

watchEffect(() => {
  console.log(
    "TotalData",
    TotalData.value?.userData,
    TotalData.value?.blogData,
  );
});

// 调用 SDK
const { data } = await useAsyncData('products', () => 
  graphqlClient.query(ProductsQuery)
)
```

#### 最佳实践

```vue
<script setup lang="ts">
// 1. 始终提供唯一的 key
const { data: user } = await useAsyncData(
  `user-${route.params.id}`,
  () => $fetch(`/api/users/${route.params.id}`)
)

// 2. 批量请求使用 Promise.all
const users = await Promise.all(
  ids.map(id => useAsyncData(`user-${id}`, () => $fetch(`/api/users/${id}`)))
)

// 3. 条件性请求使用 lazy + immediate: false
const { data, execute } = await useAsyncData('data',
  () => $fetch('/api/data'),
  { immediate: false }
)

// 4. 使用 transform 处理数据
const { data } = await useAsyncData('users',
  () => $fetch('/api/users'),
  { transform: (users) => users.map(u => u.name) }
)
</script>
```



### 总结

#### useAsyncData 与 useFetch 的区别对比

理解：`useAsyncData()` 与 `useFetch()` 最大的区别就在于：**`useAsyncData()` 可以处理任何异步操作，但由于代码编写比较多，且真实使用场景一般都是 `$fetch`这样的简单 HTTP 请求，于是 Nuxt 便基于 `useAsyncData()` + `$fetch()` 封装了 `useFetch()` 上层函数**；它相当于是一个**语法糖**，主要为了**方便开发者开发，降低开发成本**。

伪源码如下：

```typescript
// useFetch 的简化实现（伪代码）
function useFetch(url, options) {
  // 自动生成 key
  const key = options?.key || url
  
  // 内部调用 useAsyncData + $fetch
  return useAsyncData(key, () => $fetch(url, options), options)
}
```

综合对比维度表：

| 对比维度     | `useFetch`                                                   | `useAsyncData`                                 |
| :----------- | :----------------------------------------------------------- | :--------------------------------------------- |
| **返回值**   | `{ data, pending, error, refresh, clear }`                   | 完全一致 ✅                                     |
| **配置选项** | `lazy`, `server`, `watch`, `transform`, `pick`, `default`, ... | 完全一致 ✅                                     |
| **Key 处理** | **自动生成**（基于 URL）                                     | **需要手动提供** ⚠️                             |
| **请求方式** | 仅 `$fetch`（HTTP 请求）                                     | **任意异步操作**（SDK、GraphQL、多请求组合等） |
| **代码量**   | 少（一行搞定）                                               | 多（需要写 key + handler）                     |
| **灵活性**   | 中等                                                         | 极高                                           |

#### 三种方案的架构层次

```
┌─────────────────────────────────────────────────────────┐
│                    开发者使用的 API                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   useFetch()                    useAsyncData()          │
│   (80% 场景)                     (20% 场景)              │
│       ↓                               ↓                 │
│   语法糖                           底层 API              │
│   (自动生成 key)                  (手动管理 key)          │
│       ↓                               ↓                 │
│   ┌─────────────────────────────────────┐               │
│   │      useAsyncData() 核心引擎         │               │
│   │   (SSR 数据传递 + 缓存 + 去重)        │               │
│   └─────────────────────────────────────┘               │
│                       ↓                                 │
│              $fetch() (HTTP 客户端)                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### 三种方案的核心对比

| 方案               | 适用场景                         | SSR 安全 | 自动去重 | 阻塞导航 |
| :----------------- | :------------------------------- | :------- | :------- | :------- |
| **`$fetch`**       | 客户端交互（表单提交、点击事件） | ❌        | ❌        | ❌        |
| **`useFetch`**     | 页面级数据获取（最常用）         | ✅        | ✅        | ✅        |
| **`useAsyncData`** | 复杂逻辑、多请求合并、精细控制   | ✅        | ✅        | ✅        |

### AbortController 请求取消

Nuxt 4.4 推出了一个新特性：`AbortController` 类，该类的作用是**取消一个正在进行中的请求**。

#### 基本用法

在使用 `AbortController` 类时，需初始化它的实例：

```typescript
const abortController = new AbortController();
```

`abortController` 实例有两个属性：

- **`abort()`：请求取消函数**
- **`signal`：关联某个请求**

执行过程：

1. 先**通过 `abortController.signal` 与 `useFetch()/useAsyncData()` 数据获取函数返回的 `refresh()` 关联**
2. 再**使用 `abortController.abort()` 函数中断该次请求**

```typescript
const abortController = new AbortController();

const { data, refresh: userApiRefresh } = await useFetch('/api/users');

function abortRequest() {
    abortController.abort(); // 中断请求
    // userApiRefresh 为了区分不同的 fetch 请求，使用别名
    userApiRefresh({ signal: abortController.signal }); // 关联请求
}
// 执行 abortRequest() 函数便可以中断 '/api/users' 这个请求了
```

### createUseFetch() 工厂函数

Nuxt 4.4 推出的一个用来**创建带有预设默认选项配置的 `useFetch()`实例**的**工厂函数**。

简单来说，如果**在项目中需要频繁地使用 `baseURL`、`header` 请求头、`onRequest/onResponse` 拦截器等重复选项，用 `createUseFetch()` 封装一次，就可以像使用标准 `useFetch()` 一样使用**，无法编写重复配置代码。

可以理解为它是**一个带有一定配置的 `useFetch()` 模板**，执行它可以返回一个 `useFetch()` 的实例给外部使用。

#### 基本用法

`createUseFetch()` 是一个编译器宏，必须**定义在 `composables/` 目录下**，并导出声明：

```typescript
export const useApi = createUseFetch({
  baseURL: process.env.NUXT_PUBLIC_API_BASE || "http://localhost:3001",
  method: "GET",
  headers: {
    "Content-Type": "application/json",
  },
  query: { t: new Date() },
  responseType: "json",
  server: false, // 在客户端使用
});

```

创建了一个 `useFetch()` 的通用模板，在组件中使用 `useApi` 相当于使用一个带有 `baseURL`、`timeout` 配置的 `useFetch()`：

```typescript
const { data: Blogs } = await useApi<FetchData>("/blogs"); // https://api.example.com/blogs
watchEffect(() => {
  console.log("Blogs", Blogs.value?.data);
});
```

#### 配置模式

`createUseFetch()` 提供了两种配置模式：

##### 默认模式

- **`createUseFetch({})` 传入一个对象**来定义默认选项；但调用方传入的选项会与默认选项**合并**，且**调用方选项优先级更高**。

```typescript
// composables/useApi.ts
export const useApi = createUseFetch({
  baseURL: 'https://api.example.com',
  lazy: true
})

// 在组件中 - 可以覆盖 baseURL
const { data } = await useApi('/modules', {
  baseURL: 'https://other-api.com'  // 覆盖默认值
})
```

##### 覆盖模式

- **`createUseFetch((callerOptions) => return {})` 传入一个函数，接收一个来自调用方的选项作为函数参数，并返回一个选项对象，该选项对象内的选项会强制生效，不会被调用方的选项覆盖**；
  - `callerOptions`：调用方传入的选项

作用：该函数返回的对象中的选项会**覆盖调用方传入的选项**。

```typescript
// composables/useApiOverride.ts
export const useApiOverride = createUseFetch((callerOptions) => {
  const config = useRuntimeConfig()
  
  return {
    baseURL: config.public.apiBase,  // 强制使用配置的 baseURL
    headers: {
      'X-Requested-With': 'XMLHttpRequest'
    },
    query: { d: new Date().toString() }
  }
})
```

```typescript
const { data: BlogsOver } = await useApiOverride<FetchData>("/blogs", {
  query: { t: new Date().getTime() }, // 相同的配置选项不会覆盖 createUseFetch() 工厂的配置
});
```

##### 总结

| 模式         | 语法             | 说明                                 |
| :----------- | :--------------- | :----------------------------------- |
| **默认模式** | 传入**普通对象** | 工厂选项作为**默认值**，调用时可覆盖 |
| **覆盖模式** | 传入**函数**     | 工厂选项**强制生效**，调用方无法覆盖 |

#### 使用场景

- 封装API客户端：

```typescript
// composables/useApi.ts
export const useApi = createUseFetch({
  baseURL: 'https://api.example.com',
  
  onRequest({ options }) {
    const token = useCookie('auth-token')
    if (token.value) {
      options.headers.set('Authorization', `Bearer ${token.value}`)
    }
  },
  
  async onResponseError({ response }) {
    if (response.status === 401) {
      await navigateTo('/login')
    }
  }
})
```

- 多个 API 端点：

```typescript
// composables/useApi.ts
export const useMainApi = createUseFetch({
  baseURL: 'https://api.main.com'
})

export const useAdminApi = createUseFetch({
  baseURL: 'https://api.admin.com',
  headers: { 'X-Admin': 'true' }
})

export const useClientFetch = createUseFetch({
  server: false  // 仅在客户端请求
})
```



## SEO 和元数据

在 Nuxt 中处理页面的 SEO 与元数据信息，核心思路是分层管理、动静分离。

Nuxt 4 提供了一套强大且类型安全的元数据管理系统，底层由 `Unhead` 驱动；支持使用**强大的 head 头部配置**、**组合式函数**和**内置组件**提升你的 Nuxt 应用的 SEO。

主要有以下方式：

### 全局静态 SEO

在 `nuxt.config.ts` 配置文件中，提供了 **`app`** 选项，它主要用于 **Nuxt 应用在客户端环境的相关配置**。

而**对于声明全局 SEO 及页面`<head/>` 头部标签的相关信息**，可以通过 **`app.head` 属性**来实现。

#### app.head 选项

语法：

```typescript
export default defineConfig({
    app: {
        head: {
            // ...
        }
    }
})
```

作用：**为全部页面的 `<head/>` 头部标签内追加一系列子标签**。例如：`<title/>` 网站标题、`<meta/>` 元数据、`<link/>` 样式标签 ...。

注意：`app.head` 选项面向的是**整个 Nuxt 应用中全部页面定制共享的 `<head/>`头部标签**，也就是说 **`app.head` 选项内追加的子标签会注入到所有路由页面的 `<head/>` 头部标签中**；所以它的内容应该是**静态的、不可变动的**。

##### 默认配置项

`app.head` 选项提供了一系列配置项，在 Nuxt 应用启动后会自动追加到页面的 `<head/>` 标签内。如下：

```typescript
export default defineNuxtConfig({
  app: {
    head: {
      htmlAttrs: { 
        lang: 'en', // 为 <html></html> 标签追加 lang="en" 属性
      },
      bodyAttrs: {
        class: "dark", // 为 <body></body> 标签追加 class="dark" 属性
      },
      viewport: 'width=device-width, initial-scale=1, maximum-scale=1', 
        	// 追加一个 <meta name="viewport" content="width=device-width, initial-scale=1"> 标签
     
      title: 'Nuxt', // 网站标题 <title>Nuxt</title>
      charset: 'utf-8', // 网站字符集信息 <meta charset="utf-8"/>
    }
  }
})
```

更多详细类型请参见 [@unhead/vue](https://github.com/unjs/unhead/blob/main/packages/vue/src/types/schema.ts)。

##### 配置 meta 元数据

通过 **`app.head.meta`** 选项来配置全局的静态 `<meta/>` 元信息标签，实现标准 SEO。 

- `app.head.meta`：**接收一个 meta 数组，其中每个对象都会生成一个对应的 `<meta/>` 标签并注入到 `<head/>` 头部标签中**。

###### 基本网站 SEO

```typescript
export default defineNuxtConfig({
  app: {
    head: {
      meta: [
        {
          name: "description",
          content: "My Nuxt App", // <meta name="description" content="My Nuxt App">
        },
        {
          name: "keywords",
          content: "Nuxt, Vue, JavaScript", // <meta name="keywords" content="Nuxt, Vue, JavaScript">
        },
        {
          name: "author",
          content: "Your Name", // <meta name="author" content="Your Name">
        },
        {
          name: "theme-color",
		  content: "#000000"
        }
      ], // 追加多个 <meta/> 元数据标签
    },
  },
});
```

> 结果：
>
> `<meta name="description" content="My Nuxt App">`
>
> `<meta name="keywords" content="Nuxt, Vue, JavaScript">`
>
> `<meta name="author" content="Your Name">`
>
> `<meta name="theme-color" content="#000000">`

###### 其他网站协议约定

- 爬虫协议约定：

  ```typescript
  export default defineNuxtConfig({
    app: {
      head: {
        meta: [
  		{
            name: "robots",
            content: "index, follow", // <meta name="robots" content="index, follow">
          },
          {
            name: "googlebot",
            content: "index, follow", // <meta name="googlebot" content="index, follow">
          },
          {
            name: "bingbot",
            content: "index, follow", // <meta name="bingbot" content="index, follow">
          },
        ],
      },
  });
  ```

- 第三方网站协议：

  ```typescript
  export default defineNuxtConfig({
    app: {
      head: {
        meta: [
          // Open Graph 协议标签，用于社交媒体分享
          { property: 'og:title', content: '我的Nuxt应用' },
          { property: 'og:description', content: '在社交媒体上分享时的精彩描述。' },
          { property: 'og:image', content: '/social-share.jpg' },
          // Twitter卡片标签
          { name: 'twitter:card', content: 'summary_large_image' },
        ],
      },
  });
  ```

- ...

##### 其他使用场景

###### style 样式标签

- 追加 `<style/>` 标签：

```typescript
export default defineNuxtConfig({
  // Vue 应用配置
  app: {
    head: {
      style: [
        {
          id: "style-1", // 追加一个 <style id="style-1"></style> 标签
          textContent: `body { background-color: #f0f0f0; }`, // <style></style> 内联样式内容
        },
      ],
    },
  },
});
```

> 结果：`<style id="style-1">body { background-color: #f0f0f0; }<style/>`

###### script 标签

- 追加 `<style>` 、`<script>` 、`<noscript>`  标签：

```typescript
// https://nuxt.com/docs/api/configuration/nuxt-config
export default defineNuxtConfig({
  // Vue 应用配置
  app: {
    // 动态向 <head/> 标签内追加 <title>、<meta/>、<link/> 标签
    head: {
      script: [
        {
          crossorigin: "anonymous", // 跨域规则
          type: "text/javascript", // 类型
          textContent: `const a = 123;`, // <script></script> 内联脚本内容
        },
        {
            src: "https://cdnjs.cloudflare.com/ajax/libs/pace/1.2.4/pace.min.js", 
        }
      ], // 追加多个 <script></script> 标签
      noscript: [
        {
          textContent: "This website requires JavaScript to be enabled.", 
          // <noscript></noscript> 内联脚本内容
        },
      ], // 追加 <noscript></noscript> 标签
    },
  },
});
```

> 结果：
>
> `<script crossorigin="anonymous" type="text/javascript">const a = 123;</script>`
>
> `<script src="https://cdnjs.cloudflare.com/ajax/libs/pace/1.2.4/pace.min.js"></script>`
>
> `<noscript>This website requires JavaScript to be enabled.</noscript>`

###### link 外部资源链接标签

- 追加多个 `<link/>` 标签：

```typescript
export default defineNuxtConfig({
  // Vue 应用配置
  app: {
    head: {
      link: [
        {
          rel: "stylesheet",
          href: "https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css",
        },
        {
          rel: "icon",
          type: "image/x-icon",
          href: "/favicon.ico",
        },
      ], // 追加多个 <link/> 外部资源链接标签
    },
  },
});
```

> 结果：
>
> `<link ref="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>`
>
> `<link ref="icon" type="image/x-icon" href="/favicon.ico"/>`

##### 动态标题

默认情况下，`app.head` 通过 `title` 选项来配置网站的标题，如果想**在页面路由切换时动态修改标题的内容或者固定一个后缀字符串**，可以通过 **`titleTemplate`** 和 **`templateParams`** 子选项来实现。

###### titleTemplate 标题模板

```typescript
export default defineNuxtConfig({
  app: {
    head: {
      title: 'Nuxt', // 网站标题 <title>Nuxt</title>
      titleTemplate: '%s - My App', // 动态标题
    }
  }
})
```

作用：**`%s` 是一个占位符，在页面切换时，它会接受来自 `title` 属性的值并替换，并追加 `- Nuxt`字符串后缀组成一个新的网站标题注入到 `<title></title>` 标签内** ，以此实现动态标题。

效果：`<title>Nuxt - My App<t/title>`

### 页面级动态 SEO

由于一个网站应用不止一个页面，为了**能更好的支持 SEO**，Nuxt 允许**从页面级别开始自定义每个页面的 SEO 元数据信息**。

#### useHead() 动态修改 <head.>

作用：**在每个 `pages/` 路由页面组件中使用**，**以编程方式管理页面的 `<head/>` 头部标签**，例如追加`<title>`、`<link/>`等一系列子标签。

注意：**`app.head` 与 `useHead()` 组合式函数使用的属性配置是完全一致的，内部底层都是采用的 `UnHead`机制**。

```vue
<script setup lang="ts">
useHead({
  htmlAttrs: {
    lang: "en", // 为 <html></html> 标签追加 lang="en" 属性
  },
  bodyAttrs: {
    class: "dark", // 为 <body></body> 标签追加 class="dark" 属性
  },
  title: "Nuxt", // 网站标题 <title>Nuxt</title>
  titleTemplate: "%s - SeoHead",
  link: [
    {
      rel: "icon",
      type: "image/x-icon",
      href: "/favicon.ico",
    },
    {
      rel: "stylesheet",
      href: "https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css",
    },
  ],
  meta: [
    {
      name: "description",
      content: "Nuxt3 SeoHead",
    },
    {
      name: "keywords",
      content: "Nuxt3, SeoHead",
    },
    {
      name: "author",
      content: "Nuxt3",
    },
    {
      name: "viewport",
      content: "width=device-width, initial-scale=1",
    },
  ],
  //...其他配置（同 nuxt.config.ts 的 app.head 属性配置一致）
});
</script>
```

##### 与 `app.head` 配置的区别

- **工作机制**：**`useHead()` 和 `app.head` 两者的工作机制是一样的，都是通过修改 `<head/>` 头部标签的内容来实现 SEO**

- **作用域**：

  - **`app.head`** 面向**整个应用**的**全局静态 SEO 配置**
  - **`useHead()`** 面向**单个路由页面**，**相同配置会覆盖 `app.head` 全局 SEO 配置**

- **响应式**：

  - **`app.head`** 配置内容是**静态的、不可修改的**
  - **`useHead()`** 组合式函数**支持 `ref()` 响应式数据来动态配置页面的 SEO 信息**

  ```vue
  <script setup lang="ts">
  const lang = ref("zh-EN");
  const bodyClass = ref("light");
  const title = ref('');
  
  const route = useRoute();
  title.value = route.meta.title ? `${route.meta.title} - 我的应用` : '我的应用'
  
  const links = ref([
    {
      rel: "icon",
      type: "image/x-icon",
      href: "/favicon.ico",
    }
  ]);
  
  const meta = ref([
    {
      name: "description",
      content: "Nuxt3 SeoHead",
    }
  ]);
  
  useHead({
    htmlAttrs: {
      lang: lang, // 为 <html></html> 标签追加 lang="en" 属性
    },
    bodyAttrs: {
      class: bodyClass, // 为 <body></body> 标签追加 class="dark" 属性
    },
    title: title, // 网站标题 <title>Nuxt</title>
    titleTemplate: "%s - SeoHead",
    link: links,
    meta: meta,
    //...其他配置（同 nuxt.config.ts 的 app.head 属性配置一致）
  });
  </script>
  ```

##### 与 definePageMeta() 配合使用

描述：`definePageMeta()` 宏函数并不能直接生成 SEO 标签，但它可以定义路由页面的 `meta` 元信息 （如 title）。

借助这个功能可以使用 `definePageMeta` 结合 `useHead` 根据当前路由设置元数据。

```vue
<!-- pages/product/[id].vue -->
<script setup lang="ts">
// 定义路由级别的元数据
definePageMeta({
  title: '商品详情页', // 自定义字段，稍后可以在布局中获取
})
</script>
```

```vue
<!-- layouts/default.vue -->
<script setup lang="ts">
const route = useRoute()
// 在布局中读取路由元数据，并设置为 SEO 标题
useHead({
  title: route.meta.title ? `${route.meta.title} - 我的应用` : '我的应用',
})
</script>
```

#### useSeoMeta() 【推荐】

`useSeoMeta()` 是 Nuxt4 **专门为 SEO 元数据管理而提供的组合式函数**。它是**对 `useHead()` 的进一步封装**，旨在**简化 SEO 相关的 `meta` 元标签配置**，并提供完整的 TypeScript 支持。

核心优势：

- **扁平化配置**：用更简洁的对象语法代替嵌套的 `meta` 数组
- **类型安全**：支持 100+ 个元标签的完整 TypeScript 类型，避免拼写错误
- **防 XSS 攻击**：内置安全机制
- **响应式支持**：完美支持 `ref()` 和计算属性

`useSeoMeta` 是 Nuxt 4 中进行**页面级 SEO 配置**的**推荐方式**，它让你能够用最少的代码实现完整的 SEO 元数据管理，**同样会覆盖 `nuxt.config.ts` 文件中的 `app.head` 全局 SEO 配置**。

##### 基本用法

```typescript
useSeoMeta({
  title: () => '我的站点',
  description: () => '站点描述',
  ogTitle: () => '我的站点',
  ogDescription: () => '站点描述',
  twitterCard: () => 'summary_large_image'
})
```

##### 常用 SEO 清单

###### 基础 SEO

```typescript
// 基础 SEO
title: string  // <title></title>
description: string // <meta name="description" content="" />
keywords: string  // <meta name="description" content="" />
robots: string  // <meta name="robots" content="" />，取值：'index, follow', 'noindex, nofollow' 等 
```

###### 网站协议 SEO

```typescript
/* 以下属性都是生成 <meta property="" content="" /> 标签 */
// Open Graph
ogTitle: string
ogDescription: string
ogImage: string
ogUrl: string
ogType: string  // 'website', 'article', 'product' 等
ogSiteName: string

// Open Graph Article（文章类型专用）
articlePublishedTime: string
articleModifiedTime: string
articleAuthor: string
articleTag: string | string[]

// Twitter Cards
twitterCard: 'summary' | 'summary_large_image' | 'app' | 'player'
twitterTitle: string
twitterDescription: string
twitterImage: string
twitterSite: string
twitterCreator: string

// 其他
canonical: string  // 规范链接
alternate: object  // 多语言版本
```

##### 对比 useHead()

###### 特性对比

| 特性         | `useSeoMeta`                        | `useHead`                                      |
| :----------- | :---------------------------------- | :--------------------------------------------- |
| **适用场景** | SEO 元数据（标题、描述、OG 标签等） | 完整的 `<head>` 配置（link、script、style 等） |
| **语法**     | 扁平对象，更简洁                    | 嵌套结构，更灵活                               |
| **类型支持** | 100+ SEO 标签完整类型               | 完整的 `<head>` 类型                           |
| **代码量**   | 更少                                | 相对较多                                       |
| **推荐度**   | SEO 场景强烈推荐                    | 通用场景使用                                   |

###### 代码对比

```vue
<script setup lang="ts">
// ❌ 使用 useHead 配置 SEO（代码冗长）
useHead({
  title: '我的站点',
  meta: [
    { name: 'description', content: '站点描述' },
    { property: 'og:title', content: '我的站点' },
    { property: 'og:description', content: '站点描述' },
    { name: 'twitter:card', content: 'summary_large_image' }
  ]
})

// ✅ 使用 useSeoMeta 配置 SEO（简洁明了）
useSeoMeta({
  title: () => '我的站点',
  description: () => '站点描述',
  ogTitle: () => '我的站点',
  ogDescription: () => '站点描述',
  twitterCard: () => 'summary_large_image'
})
</script>
```

可以看出，同样的配置`useSeoMeta()` 相较于 `useHead()` 更简洁明了，故**优先使用 `useSeoMeta()` 而非 `useHead()`**。

##### 响应式

`useSeoMeta()` 同样支持响应式：

```typescript
// 响应式SEO，推荐使用 getter 语法
const title = ref("响应式SEO标题");
const description = ref("响应式SEO描述");
useSeoMeta({
  title: () => title.value,
  description: () => description.value,
});
```

##### 性能优化技巧

大多数情况下，SEO 元标签是不需要响应式的，而**如果 SEO 元数据是静态的，可以将 `useSeoMeta()` 函数放在 `import.meta.server` 条件作用域内**；这能减少客户端不必要的开销，因为**爬虫主要只抓取服务器渲染的页面内容**。

```vue
<script setup lang="ts">
// ✅ 静态元标签仅在服务端渲染期间添加
if (import.meta.server) {
  useSeoMeta({
    robots: 'index, follow',
    description: '无需响应式的静态描述',
    ogImage: 'https://example.com/default-image.png',
    // 其他静态元标签...
  })
}

// ✅ 仅在需要时使用响应式元标签
const dynamicTitle = ref('我的标题')
useSeoMeta({
  title: () => dynamicTitle.value,
  ogTitle: () => dynamicTitle.value,
})
</script>
```

#### 全局组件方式

Nuxt 提供了 `useHead()` 、`useSeoMeta()` 组合式函数的编程式写法，同样提供了一系列关于 SEO 信息的全局组件来**声明式的定义 `<head/>` 头部标签。**

Nuxt 为此提供了以下组件：**`<Title>`、`<Base>`、`<NoScript>`、`<Style>`、`<Meta>`、`<Link>`、`<Body>`、`<Html>` 和 `<Head>`**。

> 这些组件都会生成对应的 HTML 标签；注意这些组件的首字母大写，以确保不使用无效的原生 HTML 标签。

```vue
<template>
  <!-- Nuxt 提供了以下全局组件以声明式的方式定义页面的 SEO。这些组件都会生成对应的 HTML 标签。-->
  <Head>
    <Title>SEO Component</Title>
    <Base href="https://nuxt.com" />
    <NoScript>...</NoScript>
    <Style>...</Style>
    <Meta name="description" content="My custom description" />
    <Link rel="icon" href="/favicon.ico" />
  </Head>
  <Body>...</Body>
  <Html>...</Html>
</template>
```

注：`<Head>` 和 `<Body>` 可以接受嵌套的元数据标签（出于美观考虑），但这不会影响嵌套元数据标签在最终 HTML 中的渲染位置。

### 总结对比

| 管理方式                     | 适用场景                                                   | 核心特点                                                     | 响应式         |
| :--------------------------- | :--------------------------------------------------------- | :----------------------------------------------------------- | :------------- |
| **`nuxt.config.ts`**         | 整个应用的**静态**默认值，如站点标题、语言、favicon。      | 全局、静态、无法响应数据变化。                               | ❌              |
| **`useHead` / `useSeoMeta`** | **页面级**的元数据，可在任何 Vue 组件中使用。              | 灵活、功能强大、支持响应式数据，会覆盖 `nuxt.config.ts` 的全局 SEO 配置。<br />**`useSeoMeta` 是官方推荐方式**。 | ✅              |
| **`definePageMeta`**         | **路由级别**的元数据，在 `pages/` 目录下的页面组件中使用。 | 用于定义路由行为（如布局、中间件），不是 SEO 标签的直接替代，但可配合使用。 | ❌ (编译时确定) |

## Transition 过渡

Nuxt 的过渡系统底层是基于 Vue 的 `<Transiton/>` 组件实现的，为页面和布局切换提供了流程的动画效果。

开发者可以通过 `nuxt.config.ts` 配置、CSS 或 JavaScript 钩子来定制过渡行为，并可选体验实验性的 View Transitions API。

- 过渡类型：Nuxt 的过渡系统分为**页面过渡**和**布局过渡**两种类型。

### 核心配置

Nuxt 支持 Vue 的 `<Transition>` 组件所有属性 ：

| 属性       | 类型                    | 说明                                                   |
| :--------- | :---------------------- | :----------------------------------------------------- |
| `name`     | string                  | 过渡类名前缀                                           |
| `mode`     | `'out-in'` | `'in-out'` | `out-in`：先离开后进入（默认）；`in-out`：先进入后离开 |
| `duration` | number \| object        | 过渡持续时间（毫秒）                                   |
| `css`      | boolean                 | 是否启用 CSS 过渡，默认 `true`                         |

### 页面过渡

路由页面切换时的过渡效果，在 `<NuxtPage/>` 组件上生效。它有如下定义方式：

#### <NuxtPage/.> 组件配置 

直接使用`<NuxtPage/.>` 组件，它提供了 **`transition`** 属性，用于**为所有路由页面切换时添加过渡动画效果**。

```vue
<template>
  <div>
    <NuxtPage :transition="{ name: 'page', mode: 'out-in' }" />
  </div>
</template>
```

对应的 CSS 类样式：使用的 `css` 类样式必须是全局的，不能添加 `scoped` 属性。

```vue
<style>
/* 配套 CSS - 放在 app.vue 或全局样式 */
.page-enter-active,
.page-leave-active {
  transition: all 0.4s;
}
.page-enter-from,
.page-leave-to {
  opacity: 0;
  filter: blur(1rem);
}
</style>
```

可以看出，这跟使用 Vue3 `<Transition/>` 组件的用法是一致的。

#### nuxt.config.ts 全局配置

可以在 `nuxt.config.ts` 文件中通过 **`app.pageTransition`** 选项来全局配置。

##### app.pageTransition 选项

作用：通过**全局配置**，**自动为所有路由页面应用过渡动画效果**。

> 注：**`<NuxtPage :transition />` 的优先级比 `app.pageTransition` 选项高**，若两者同时定义，前者覆盖后者。

```typescript
export default defineNuxtConfig({
    app: {
        pageTransiton: {
            name: 'page',
            mode: 'out-in'
        }
    }
})
```

效果与 `<NuxtPage :transitoin="{ name: "page", mode: "out-in" }" />` 是一样的。

### 布局过渡

布局过渡：**为所有布局自动应用过渡效果**；效果的体现是在**当页面切换不同的布局文件时触发的动画**，且**布局过渡会覆盖页面过渡**。

#### app.layoutTransition 全局配置

主要通过 `nuxt.config.ts` 文件中提供的 **`app.layoutTransition`** 选项配置。

- `app.layoutTransition` 选项的配置与 `app.pageTransition` 一致。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  app: {
    layoutTransition: {
      name: 'layout',    // CSS 类名前缀
      mode: 'out-in'     // 先离开后进入
    }
  }
})
```

过渡 CSS：

```css
/* 全局样式或 app.vue */
.layout-enter-active,
.layout-leave-active {
  transition: all 0.5s ease;
}

.layout-enter-from {
  opacity: 0;
  transform: translateX(30px);  /* 从右侧滑入 */
}

.layout-leave-to {
  opacity: 0;
  transform: translateX(-30px);  /* 向左滑出 */
}
```

#### 核心要点

- 页面切换：

  - 当**使用不同布局的页面互相切换**时，**会**出现布局过渡效果
  - 当**使用相同布局的页面互相切换**时，**不会**出现布局过渡效果

- 项目中同时定制了页面过渡与布局过渡：**页面过渡效果将失效，转而采用布局过渡**

  - 当**使用不同布局的页面切换**时，**使用布局过渡**效果代替页面过渡
  - 在**使用相同布局的页面之间互相切换**时，**使用页面过渡**效果
    - 且 `<NuxtPage :transition/>` 组件优先级比 `nuxt.config.ts` 的 `app.pageTransition` 选项高

  ```
  页面切换触发
      │
      ├─ 布局是否变化？
      │   ├─ 是 → 使用【布局过渡】(layoutTransition)
      │   │       例如：/about (default布局) → /admin (admin布局)
      │   │
      │   └─ 否 → 使用【页面过渡】(pageTransition)
      │           例如：/about (default布局) → /contact (default布局)
  ```

#### 示例

假设有 2 个布局组件：`default.vue` 和 `slide.vue` ，1 个页面使用 `default` 布局，2 个页面使用 `slide` 布局。

`app.vue`：

```vue
<template>
  <div>
    <NuxtLayout>
      <!-- 为所有路由页面切换时添加过渡动画效果 -->
      <NuxtPage
        :transition="{ name: 'page', mode: 'out-in' }"
        :class="['container']"
      />
    </NuxtLayout>
  </div>
</template>

<style>
/* 页面过渡 */
.page-enter-active,
.page-leave-active {
  transition: all 0.4s;
}
.page-enter-from,
.page-leave-to {
  opacity: 0;
  filter: blur(1rem);
}

/* 布局过渡 */
.layout-enter-active,
.layout-leave-active {
  transition: all 0.5s ease;
}

.layout-enter-from {
  opacity: 0;
  transform: translateX(30px); /* 从右侧滑入 */
}

.layout-leave-to {
  opacity: 0;
  transform: translateX(-30px); /* 向左滑出 */
}
</style>
```

布局组件：

- `default.vue`：

  ```vue
  <template>
    <div class="layouts">
      <Nav></Nav>
      <slot></slot>
      <Footer></Footer>
    </div>
  </template>
  ```

- `slide.vue`：

  ```vue
  <template>
    <div class="layouts">
      <slot />
    </div>
  </template>
  ```

页面组件：

- `dashboard.vue`：

  ```vue
  <template>
    <div class="dashboard">
      <h1>DashBoard</h1>
    </div>
  </template>
  
  <script setup lang="ts">
  useHead({
    title: "首页",
  });
  
  definePageMeta({
    layout: "default",
  });
  </script>
  ```

- `about.vue`：

  ```vue
  <template>
    <div class="about">
      <h1>About</h1>
    </div>
  </template>
  
  <script setup lang="ts">
  useHead({
    title: "关于",
  });
  
  definePageMeta({
    layout: "slide",
  });
  </script>
  ```

- `contact.vue`：

  ```vue
  <template>
    <div>
      <h1>Contact Us</h1>
      <p>Feel free to reach out to us with any questions or concerns.</p>
    </div>
  </template>
  
  <script setup lang="ts">
  useHead({
    title: "联系我们",
  });
  
  definePageMeta({
    layout: "slide",
  });
  </script>
  ```

路由切换时的页面效果：

![](media/布局过渡效果.gif)

> 描述：可以看出，由于 `dashboard.vue` 和 `about.vue`、`contact.vue` 使用的是不同布局，所以**当不同布局的页面互相切换时，会出现布局过渡效果**，但 `about.vue` 和 `contact.vue` 使用的是同一个布局，所以**当使用相同布局的页面互相切换时不会有布局过渡效果**。同时，`about.vue` 与 `contact.vue` 之间切换时使用的是页面过渡效果。

### definePageMeta 页面级覆盖

若想要**为单独某个页面定制页面、布局过渡效果**，可通过 `definePageMeta()` 函数来实现。

#### 单独页面定制

描述：通过在页面组件中**使用 `definePageMeta()` 函数自定义 `pageTransition` 或 `layoutTransition` 属性**，可以单独**为某个页面定制页面过渡和布局过渡效果**。

```vue
<script setup lang="ts">
definePageMeta({
  pageTransition: {
    name: 'fade',
    mode: 'out-in'
  },
  layoutTransition: {
    name: 'slide'
  }
})
</script>
```

##### 核心要点

当某个页面通过 `definePageMeta()` 自定义定制了页面和布局过渡时：

- **相同布局之间切换页面**：一切不变
  - 页面过渡：采用 `<NuxtPage :transition/>` 或 `nuxt.config.ts` 的 `app.pageTransition` 选项方式
  - 布局过渡：采用 `nuxt.config.ts` 的 `app.layoutTransition` 全局布局过渡
- **不同布局之间切换页面**：
  - 页面过渡：采用 `definePageMeta()` 的 `pageTransition`自定义页面过渡
  - 布局过渡：采用 `definePageMeta()` 的 `layoutTransition`自定义页面过渡

##### 示例

接上述代码，添加了一个 `login.vue` ，使用 `definePageMeta()` 自定义定制了页面与布局过渡，使用布局与 `dashboard.vue` 相同。

`login.vue`：

```vue
<template>
  <div>
    <h1>登录页面</h1>
    <NuxtLink to="/">返回首页</NuxtLink>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: "default",
  // 单独为页面定制页面过渡和布局过渡效果
  pageTransition: {
    name: "zoom",
    mode: "out-in",
  },
  layoutTransition: {
    name: "zoom",
    mode: "out-in",
  },
});
</script>

<style>
/* 页面过渡 */
.zoom-enter-active,
.zoom-leave-active {
  transition:
    transform 0.4s,
    opacity 0.4s;
}
.zoom-enter-from,
.zoom-leave-to {
  opacity: 0;
  transform: scale(0.2);
}

/* 布局过渡 */
.flip-enter-active,
.flip-leave-active {
  transition:
    transform 0.4s cubic-bezier(0.55, 0, 0.1, 1),
    opacity 0.4s;
  backface-visibility: hidden;
}
.flip-enter-from,
.flip-leave-to {
  opacity: 0;
  transform: rotateY(90deg);
}
</style>
```

整体效果：

![](media/definePageMeta 自定义页面布局过渡效果.gif)

> 可以看出：
>
> - `dashboard.vue`  与 `login.vue`使用的是**相同布局**，所以它们两者之间互相切换页面总是**使用的是全局配置的页面与布局过渡效果**；
> - 但 **`login.vue` 与 `contact.vue` 使用的是不同布局**，且 `login.vue` 通过 `definePageMeta()` 函数自定义定制了页面与布局过渡效果，所以它们**两者之间互相切换**时，**`contact.vue` 使用的是全局配置的页面与布局过渡**，而 **`login.vue` 使用的是 `definePageMeta()` 函数自定义的页面与布局过渡**。

#### JavaScript 钩子方式

`definePageMeta()` 函数为 **`pageTransition`** 属性添加了一系列 JavaScript 钩子函数，可以使用 JavaScript 钩子**为 Nuxt 页面创建高度动态和自定义的过渡效果**，这些钩子函数需**配合 `css` 属性**一起使用。

- **`onBeforeEnter(el)`**：在页面**过渡动画进入之前**触发
- **`onEnter(el, done)`**：在页面**过渡动画进入时**触发
- **`onAfterEnter(el)`**：在页面**过渡动画进入后**触发
- **`onLeave(el, done)`**：在页面**过渡动画离开时**触发

注意：在使用 JavaScript 钩子函数定义过渡动画时，**需将 `css` 属性设置为 `false`**，表示 **仅使用 JS 时关闭 CSS**。

##### 示例

> 可以配合 JavaScript 钩子函数使用动画库（如 GSAP）实现复杂过渡效果

```typescript
definePageMeta({
  layout: "default",
  pageTransition: {
    name: "page",
    mode: "out-in",
    onEnter(el, done) {
      if (import.meta.client) {
        console.log("onEnter");
        $gsap.fromTo(
          el,
          { opacity: 0, y: 100 },
          { opacity: 1, y: 0, duration: 0.8, onComplete: done },
        );
      }
      done();
    },
    onLeave(el, done) {
      if (import.meta.client) {
        console.log("onLeave");
        $gsap.to(el, { opacity: 0, y: -100, duration: 0.6, onComplete: done });
      }
      done();
    },
  },
});
```

#### 动态过渡

要使用**条件逻辑应用动态过渡**，可以利用 **`middleware` 内联中间件 为 `to.meta.pageTransition` 分配不同的过渡名称**。

> `definePageMeta()` 函数的 `pageTransition` 属性会传递给中间件的 `to.meta` 属性中，我们可以通过 `to.meta.pageTransition` 访问当前页面的页面过渡配置来进行为页面添加条件性渲染效果。

##### 示例

`user/[id].vue`：

```vue
<script setup lang="ts">
definePageMeta({
  pageTransition: {
    name: "slide-right",
    mode: "out-in",
  },
  middleware(to: any, from: any) {
    if (to.meta.pageTransition && typeof to.meta.pageTransition !== "boolean")
      to.meta.pageTransition.name =
        +to.params.id! > +from.params.id! ? "slide-left" : "slide-right";
  },
});
</script>

<template>
  <h1>#{{ $route.params.id }}</h1>
</template>

<style>
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: all 0.2s;
}
.slide-left-enter-from {
  opacity: 0;
  transform: translate(50px, 0);
}
.slide-left-leave-to {
  opacity: 0;
  transform: translate(-50px, 0);
}
.slide-right-enter-from {
  opacity: 0;
  transform: translate(-50px, 0);
}
.slide-right-leave-to {
  opacity: 0;
  transform: translate(50px, 0);
}
</style>
```

`user.vue`：

```vue
<template>
  <div>
    <h1>用户管理</h1>

    <NuxtPage />

    <div class="user-id-ope">
      <button @click="changeUserId(-1)">上一个</button>
      <button @click="changeUserId(1)">上一个</button>
    </div>
  </div>
</template>

<script setup lang="ts">
function changeUserId(num: number) {
  const userId = useRoute().params.id as string;
  const newUserId = parseInt(userId) + num;
  navigateTo(`/user/${newUserId}`);
}
</script>
```

效果：

![](media/difinePageMeta 动态过渡.gif)

#### 禁用过渡

描述：通过 `definePageMeta()` 函数为 `pageTransition` 或 `layoutTransition` 属性**设置为 false**，表示**当前页面禁用页面过渡与布局过渡**。

```vue
<script setup lang="ts">
definePageMeta({
  layout: 'default',
  pageTransition: false,
  layoutTransition: false
})
</script>
```

### 注意事项

1. **单根元素**：使用过渡的页面组件必须有单一根元素，否则过渡不生效 
2. **`mode: 'out-in'` 是默认值**：新页面在前一页面完全离开后才进入 
3. **页面级过渡优先**：`definePageMeta` 中的配置会覆盖全局配置 

## NuxtApp 应用上下文

NuxtApp 是一个运行时上下文对象，提供了访问 Nuxt 应用核心功能的接口；它可以被视为连接 Nuxt 各个部分的桥梁，包括 Vue 实例、运行时钩子、配置变量和内部状态等...

在 Nuxt 中，**NuxtApp 应用实例贯穿了整个客户端上下文环境**，并暴露了 `useNuxtApp()` 组合数函数来获取、访问。

- 核心要点：NuxtApp 上下文实例**在 `app/` 目录下所有位置共享同一个实例**，可以**通过 NuxtApp 实现数据共享能力**，具体实现由 `useNuxtApp()` 函数来获取、访问。

### useNuxtApp() 获取 Nuxt 实例

在 Nuxt 中，可以在组合式函数、中间件、页面组件和插件中通过 **`useNuxtApp()`** 访问运行时应用上下文。

```typescript
const app = useNuxtApp();
```

并且，Nuxt 规定 **NuxApp 需要在一个包含环境上下文的组合式函数中调用**；Nuxt 为每个部分都提供了对应的环境上下文函数。

#### 核心属性

- **`$router`**：封装的 **Vue-Router  全局路由实例**
- **`vueApp`**：封装的 **Vue 全局应用实例**
- **`hook()\hooks.hook()`**：**注册生命周期事件钩子** API
- **`provide()`**：**扩展 NuxtApp 上下文** API
- **`payload`**：在**服务端和客户端之间传递的数据和状态**
- **`ssrContext`**：Nuxt 应用在**服务器端渲染（SSR）期间**特有的上下文对象，仅在服务端可用，客户端为 `undefined`
  - `url`：当前请求的 URL 路径
  - `event`：Nitro 的 H3 事件对象，包含请求/响应信息
  - **`payload`**：与 `nuxtApp.payload` 是同一个对象
- **`runWithContext()`**：创建一个新的上下文同步环境，**解决上下文丢失问题**

#### 访问空间

##### pages/ 页面组件内访问

```vue
<template>
  <div>
    <h1>DashBoard</h1>
  </div>
</template>

<script setup lang="ts">
const app = useNuxtApp();
</script>
```

##### composables/ 组合式函数内访问

```typescript
export const usePayload = () => {
  const app = useNuxtApp();
}
```

##### middleware/ 中间件内访问

需在 `defineNuxtRouteMiddleware()` 具有上下文环境的组合数函数中调用。

```typescript
export default defineNuxtRouteMiddleware(() => {
  const app = useNuxtApp();
});
```

##### plugins/ 插件内访问

需在 `defineNuxtPlugin()` 具有上下文环境的组合数函数中调用。

注意：`defineNuxtPlugin()` 本身就接收了 **`nuxtApp`** 这个参数，它**与 `useNuxtApp()` 返回的是同一个实例，两者完全相等**。

```typescript
export default defineNuxtPlugin((nuxtApp) => {
  const app = useNuxtApp();

  console.log(nuxtApp === app); // true
});
```

所以在插件中：`useNuxtApp()` 和 `nuxtApp 参数` 两者选其一使用即可。

#### provide 扩展上下文

想要为 NuxtApp 应用实例扩展上下文，为其动态添加一些属性/方法，使其可以在客户端任意地方访问这些共享数据，主要有2种方式：

##### 注入数据

###### 插件返回 provide

Nuxt 的插件可以返回一个对象，该对象包含一个 `provide` 属性。

```typescript
// 函数式插件
export default defineNuxtPlugin((nuxtApp) => {
    return {
        provide: {
            //... 往 NuxtApp 注入的属性、方法...
            hello: (msg: string) => `hello ${msg}`,
            world: 'world'
        }
    }
})
```

作用：**向 Nuxt 应用上下文实例中注入一些属性、工具方法，其他地方可以通过 `useNuxtApp()` 来解构获取**。

###### nuxtApp.provide()

**`useNuxtApp()`** 返回的 NuxtApp 应用实例**提供了 `provide()` 辅助函数**，用来**向 NuxtApp 实例上下文中动态添加属性、工具方法**...

```typescript
// 在 plugins/ 插件中使用
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.provide("plugin", "from plugin");
});

// 在 composables/ 组合式函数中使用
export const usePayloadHandler = () => {
  const app = useNuxtApp();
  app.provide("key", "value");
};

// 在 middleware/ 中间件中使用
export default defineNuxtRouteMiddleware(() => {
  const app = useNuxtApp();
  app.provide("logger", "Hello from logger");
});
```

```vue
<!-- 在 pages/、components/ 页面组件中使用 -->
<script setup lang="ts">
const app = useNuxtApp();
app.provide("title", "Dashboard");
</script>
```

##### useNuxtApp() 获取数据

由 `nuxtApp.provide()` 辅助函数注入的属性，可以**在任意地方通过 `useNuxtApp()` 返回的 Nuxt 上下文实例访问**。

注：**NuxtApp 动态添加的属性会自动加上 `$` 前缀开头。**

```typescript
// 在 plugins/ 插件中访问
export default defineNuxtPlugin((nuxtApp) => {
  console.log(nuxtApp.$plugin);
});

// 在 composables/ 组合式函数中访问
export const usePayloadHandler = () => {
  const app = useNuxtApp();
  console.log(app.$plugin);
};

// 在 middleware/ 中间件中访问
export default defineNuxtRouteMiddleware(() => {
  const app = useNuxtApp();
  console.log(app.$plugin);
});
```

```vue
<!-- 在页面组件内访问 -->
<script setup>
// 方式1：通过 useNuxtApp()
const nuxtApp = useNuxtApp()
const { $hello, $world } = nuxtApp

console.log($hello('world')) // hello world
console.log($world) // world

// 方式2：直接在模板中使用（自动解包）
</script>

<template>
  <div>{{ $hello('world') }}</div>
  <div>{{ $world }}</div>
</template>
```

##### 执行访问顺序

在 Nuxt，NuxtApp 通过 `provide` 注入数据与 `useNuxtApp()` 获取数据的顺序会Nuxt 的执行流程来定义。

```
[plugin 插件] provide 注入
	↓↑ useNuxtApp() 访问
[middleware 中间件] provide 注入
	↓↑ useNuxtApp() 访问		-> [composables 组合式函数] 可在插件、中间件、页面组件任意位置自由调用访问
[pages 页面组件] provide 注入
```

###### 注意点

- **`composables/` Hook 组合式函数只能在插件、中间件、页面组件中定义一次**，并**根据其所在位置限制其可访问的数据**。

###### 数据可见性规则

- **只能访问当前及之前阶段 provide 注入的数据**
- 不能访问后续阶段的数据（返回 `undefined`）

###### 各阶段可访问数据

| 阶段       | 可访问的数据                                                 |
| :--------- | :----------------------------------------------------------- |
| 插件       | ✅ 插件自己的数据 ❌ 中间件、页面的数据、组合式函数（除非调用） |
| 中间件     | ✅ 插件、中间件的数据 ❌ 页面的数据、组合式函数（除非调用）    |
| 页面组件   | ✅ 插件、中间件、页面的数据 ❌ 组合式函数的数据（除非调用）    |
| 组合式函数 | ✅ 所有已执行阶段的数据（取决于调用时机）                     |

###### 示例

- 第一步、插件内：

```typescript
export default defineNuxtPlugin((nuxtApp) => {
  const app = useNuxtApp();

  console.log(nuxtApp === app);

  nuxtApp.provide("plugin", "from plugin");
    
  console.log("插件内", "插件 provide 的数据：", app?.$plugin); // from plugin
  console.log("插件内", "中间件 provide 的数据：", app?.$middleware); // undefined
  console.log("插件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // undefined
  console.log("插件内", "页面组件 provide 的数据：", app?.$page); // undefined
    
  // usePayloadHandler();
  // console.log("插件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // from composables
});
```

- 第二步、中间件内：

```typescript
export default defineNuxtRouteMiddleware(() => {
  const app = useNuxtApp();
  app.provide("middleware", "from middleware");
    
  console.log("中间件内", "插件 provide 的数据：", app?.$plugin); // from plugin
  console.log("中间件内", "中间件 provide 的数据：", app?.$middleware); // from middleware
  console.log("中间件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // undefined
  console.log("中间件内", "页面组件 provide 的数据：", app?.$page); // undefined
    
  // usePayloadHandler();
  // console.log("中间件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // from composables
});
```

- 第三步、页面组件内：

```vue
<script setup lang="ts">
definePageMeta({
  middleware: "payload",
});
const app = useNuxtApp();
app.provide("page", "from page");

console.log("页面组件内", "插件 provide 的数据：", app?.$plugin); // from plugin
console.log("页面组件内", "中间件 provide 的数据：", app?.$middleware); // from middleware
console.log("页面组件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // undefined
console.log("页面组件内", "页面组件 provide 的数据：", app?.$page); // from page
    
// usePayloadHandler();
// console.log("中间件内", "Hook 组合式函数 provide 的数据:", app?.$composables); // from composables
</script>
```

- Hook 组合式函数可在任意位置自由调用 provide、访问 NuxtApp，但只能执行一次

```typescript
export const usePayloadHandler = () => {
  const app = useNuxtApp();
  app.provide("composables", "from composables");

  console.log("Hook 组合式函数内", "插件 provide 的数据：", app?.$plugin); // from plugin
  console.log("Hook 组合式函数内", "中间件 provide 的数据：", app?.$middleware); // from middleware
  console.log(
    "Hook 组合式函数内",
    "Hook 组合式函数 provide 的数据:",
    app?.$composables,
  );  // from composables
  console.log("Hook 组合式函数内", "页面组件 provide 的数据：", app?.$page); // from page
};
```

### Payload 数据共享底层机制

Nuxt 内部提供了一套**用于从服务器端到客户端传输数据的核心机制 `Payload`**，它**确保 SSR 服务器端渲染期间获取的数据与状态能够无缝传递给客户端，避免重复请求**。

#### 什么是 Payload?

`Patload` 是一个**在服务器端和客户端之间共享的 JavaScript 对象**，它能够：

- **在服务器端渲染时收集数据**
- **将数据序列化后嵌入到 HTML 中**
- **在客户端 Hydration 水合时恢复数据**

```typescript
// 服务器端
nuxtApp.payload.data = { user: [{...}] };
nuxtApp.payload.state = { color: 'link' };

// 客户端（自动恢复）
console.log(nuxtApp.payload.data)  // { users: [...] }
console.log(nuxtApp.payload.state)  // { color: 'pink' }
```

#### Payload 的属性结构

```typescript
interface Payload {
    // 数据缓存：存储 useAsyncData 和 useFetch 的响应数据结果。
    // key 为 useAsyncData 和 useFetch 定义的 `key` 键，useFetch 若不显式设定 `key`，则默认以 URL 为 key
    data: Record<key:string, value:any>,
    
    // 状态管理：存储 useState 的状态，key 为状态名，value 为状态数据
    state: Record<key:string, value:any>,
                 
    // 渲染标志：指示是否由服务器渲染
	serverRendered: boolean
  
  	// 错误信息：存储 SSR 期间的错误
  	error?: any
  
  	// 自定义数据：通过 nuxtApp.payload 添加的任意数据
  	[key: string]: any
}
```

##### data - 异步数据缓存

描述：**存储 `useAsyncData` 和 `useFetch` 获取的数据**，使用**定义的 key 作为键名**。

```typescript
// 组件中使用 useFetch
const { data } = await useFetch('/api/users', {
  key: 'users-list'  // 指定 key
})

// 服务端：数据自动存入 payload.data['users-list']
// 客户端：自动从 payload.data['users-list'] 读取，避免重复请求
```

##### state - 全局状态

描述：**存储通过 `useState` 管理的共享状态**。

```typescript
// composables/states.ts
export const useColor = () => useState<string>('color', () => 'pink')
export const useCounter = () => useState<number>('counter', () => 0)

// 服务端：状态自动存入 payload.state['color'] 和 payload.state['counter']
// 客户端：自动恢复这些状态
```

##### serverRendered - SSR 标志

描述：**指示当前页面是否由服务器端渲染**。

```typescript
// 检查是否经过 SSR
if (nuxtApp.payload.serverRendered) {
  console.log('This page was server-side rendered')
} else {
  console.log('This page was client-side only')
}
```

##### error - 错误信息

描述：**存储 SSR 期间捕获的错误**。

```typescript
// 在 error.vue 中
const nuxtApp = useNuxtApp()
if (nuxtApp.payload.error) {
  console.error('SSR Error:', nuxtApp.payload.error)
}
```

#### 自定义共享数据

Nuxt 为开发者暴露了 `nuxtApp.payload` 属性。

可以**通过 `nuxtApp` 应用实例访问 `payload` 属性添加自定义共享属性**，并**在其他任意位置读取使用**。

定义共享数据：

```typescript
// 服务端插件中添加自定义数据
export default defineNuxtPlugin((nuxtApp) => {
  if (import.meta.server) {
    nuxtApp.payload.customData = {
      name: 'payload'
    }
  }
})
```

`useNuxtApp()` 读取共享数据：

- 组件内：

  ```vue
  <script setup lang="ts">
  const app = useNuxtApp();
  
  console.log(app.payload?.customData); // { name: 'payload' }
  </script>
  ```

- 中间件内：

  ```typescript
  // 客户端读取
  export default defineNuxtRouteMiddleware(() => {
    if (import.meta.client) {
      const app = useNuxtApp();
      console.log(app.payload.customData); // { name: 'payload' }
    }
  })
  ```

- Hook 组合式函数内：

  ```typescript
  export const usePayloadHandler = () => {
    const app = useNuxtApp();
  
    console.log("payload: ", app.payload?.customData); // { name: 'payload' }
  };
  ```

##### 生命周期

| 导航类型                       | Payload 行为 | 说明                                            |
| :----------------------------- | :----------- | :---------------------------------------------- |
| **硬导航**（刷新/新开页面）    | ✅ 重新创建   | 全新 SSR，生成新 payload                        |
| **客户端导航**（`<NuxtLink>`） | ⚠️ 部分保留   | 不触发 SSR，但 payload 数据可能被保留或重新获取 |

#### useAsyncData\useFetch\useState 的底层实现机制

​	在Nuxt 中，**`useAsyncData` 、`useFetch` 异步数据和 `useState` 状态数据之所以能在服务器端与客户端之间保持 SSR 一致性**，是因为它们的底层实现是**基于同一份 JavaScript 共享对象 `Payload`，该对象同时存在于服务器端与客户端中，由它来保持在服务器端与客户端之间的数据状态同步**。

##### 基本实现过程

​	1、当每次**页面路由请求到达**时，开始 **SSR 服务器端渲染**；

​	2、当读取到页面组件中的 **`useAsyncData()` 和 `useFetch()`**  时，发起 API 请求，此时会**创建一个 `payload` 对象**，并**将返回的数据以 `key:value` 键值对的形式存入 `payload.data` 属性中**；【**`key` 对应 `useAsyncData()` 和 `useFetch()` 的 `key` 唯一键**】通过这个 `key` 键来保持数据唯一性，避免重复请求；

​	当读取到 **`useState()`** 函数时，执行并**将返回的状态以 `key:value`  键值对的形似存入 `payload.state` 属性中**；【**`key` 对应 `useState()` 的状态名**】

> ```vue
> <script setup>
> // 自动存入 payload.data['users-list']
> const { data: users } = await useFetch('/api/users', {
>   key: 'users-list'
> })
> 
> // 自动存入 payload.data['user-profile']
> const { data: profile } = await useAsyncData('user-profile', async () => {
>   return await $fetch('/api/profile')
> })
> 
> // 自动存入 payload.state['theme']
> const theme = useState('theme', () => 'dark')
> </script>
> ```

​	3、接着**通过 `JSON.stringfy()` 自动序列化 `payload` 中的数据转换为字符串注入到一个 `<script>` 标签中**，并与 HTML 页面字符串**拼接生成完整的 HTML 文档**，一并返回给客户端。

> ```vue
> <!DOCTYPE html>
> <html>
> <head>...</head>
> <body>
>   <div id="__nuxt">
>     <!-- 渲染的 HTML 内容 -->
>   </div>
>   
>   <!-- Nuxt 注入的 payload -->
>   <script>
>     window.__NUXT__ = {
>       data: {
>         'users-list': [{ id: 1, name: 'John' }],
>         'user-profile': { name: 'John', email: 'john@example.com' }
>       },
>       state: {
>         theme: 'dark'
>       },
>       serverRendered: true
>     }
>   </script>
> </body>
> </html>
> ```

​	4、客户端接收到 HTML 文档后，开始**水合**；

​	**解析服务器端注入的 `<script>` 标签，并通过 `JSON.parse() ` 转换 `payload` 对象，恢复 `payload.data` 和 `payload.state` 数据，存入到缓存中**；等下次请求时，再**遇到 `useAsyncData` 和 `useFetch` 则优先读取缓存**，否则重新发起新请求。

![](media/Payload 数据缓存优先级.png)

##### 执行流程步骤

###### 服务器端阶段

| 步骤  | 操作               | 说明                                 |
| :-- | :--------------- | :--------------------------------- |
| 1   | 请求到达             | 每次页面路由请求触发 SSR                     |
| 2   | 渲染组件             | Nuxt 开始渲染页面组件树                     |
| 3   | 检测数据函数           | 扫描组件中的 `useAsyncData` / `useFetch` |
| 4   | 发起 API           | 并行执行所有数据获取请求                       |
| 5   | 存入 payload.data  | 以 `key` 为键存储返回数据                   |
| 6   | 检测 useState      | 执行状态初始化函数                          |
| 7   | 存入 payload.state | 以状态名为键存储状态值                        |
| 8   | 序列化              | `JSON.stringify(payload)`          |
| 9   | 注入脚本             | 生成 `<script>window.__NUXT__=...`   |
| 10  | 返回 HTML          | 拼接完整文档返回客户端                        |

###### 客户端阶段

| 步骤 | 操作        | 说明                               |
| :--- | :---------- | :--------------------------------- |
| 1    | 接收 HTML   | 浏览器解析 HTML 文档               |
| 2    | 解析 script | 读取 `window.__NUXT__` 变量        |
| 3    | 反序列化    | `JSON.parse()` 恢复 payload        |
| 4    | 恢复数据    | payload.data 和 payload.state 还原 |
| 5    | 存入缓存    | 数据存入内部缓存池                 |
| 6    | 开始水合    | Vue 激活应用，绑定事件             |
| 7    | 完成交互    | 应用变为完全可交互状态             |

###### 后续请求阶段

| 场景       | 行为       | 说明                        |
| :--------- | :--------- | :-------------------------- |
| 缓存命中   | 直接读取   | 使用缓存数据，不发请求      |
| 缓存未命中 | 发起新请求 | 获取最新数据并更新缓存      |
| 强制刷新   | 重新请求   | 使用 `refresh` 方法强制更新 |

##### 执行流程图示

![](media/SSR Payload 数据共享机制的工作流程.png)

### 整体项目框架上下文

注：Nuxt 会根据代码所处的目录来判断上下文环境：

- **Nuxt 应用实例**：**仅在 `app/` 目录**下的源代码中**通过 `useNuxtApp()`访问** 
- **Nitro 引擎实例**：**仅在 `server/` 目录**下的源代码中**通过 `useNitroApp()`访问** 

![](media/Nuxt 项目整体框架上下文.png)

## app.config.ts 运行时配置

Nuxt 提供的**客户端运行时配置文件**，用于**在前端应用中暴露响应式配置**。可在应用生命周期内或通过插件动态更新，且支持 **HMR 热更新**。

> 注意：**不要在 `app.config.ts` 文件中提供任何机密信息**，该文件会与客户端代码打包在一起。

### 基本概念

#### 核心特性

- **应用级配置**：所有配置**自动暴露给客户端**，无需 `public` 前缀。可用于管理 UI 主题、功能开关等
- **HMR 热更新支持**：**开发时修改配置立即生效**，无需重启
- **类型安全**：自动生成 TypeScript 类型
- **可覆盖性**：`app.config.ts` 可以**被 `nuxt.config.ts` 的 `appConfig` 选项覆盖**
- **响应式访问**：**配置变化时自动触发视图更新**

注意事项：

| 限制                 | 说明                 | 解决方案                |
| :------------------- | :------------------- | :---------------------- |
| **不能存储敏感信息** | 配置会暴露给客户端   | 使用 `runtimeConfig`    |
| **不能使用环境变量** | 无法通过 `.env` 覆盖 | 使用 `runtimeConfig`    |
| **避免大数据**       | 影响初始加载性能     | 按需加载或拆分          |
| **序列化限制**       | 只能存储可序列化数据 | 不要存储函数、Symbol 等 |

#### 与 runtimeConfig 的区别

`app.config.ts` 与 `nuxt.config.ts` 的 `runtimeConfig` 都属于**运行时配置**，可**在应用运行期间访问获取**。

两者的区别在于：

1. **应用场景不同**：

   - **`app.config.ts`**：**仅客户端访问**的属性集合

   - **`runtimeConfig`**：**客户端与服务端共享**；根据**数据隐私性**，它将全局运行时配置分为了**公有、私有属性**：
     - **默认是私有属性**：**仅在服务器访问**。例如环境变量、敏感信息...
     - **`public` 选项**：**客户端与服务端都可访问的公有属性集合**

2. **热更新**：

   - **`app.config.ts`** 配置：**通过 `useAppConfig()` 函数来获取**，且**可被动态更新，无需重启服务器**
   - **`runtimeConfig`** 配置：**通过 `useRuntimeConfig()` 函数来获取**，**仅在应用构建时生效，更新配置需重启服务器**

总结：**`app.config.ts` = 客户端热更新配置（可被覆盖），`runtimeConfig` = 全栈静态配置（支持环境变量）**

| 特性              | `app.config.ts`                   | `runtimeConfig.public`      | `runtimeConfig` (private) |
| :---------------- | :-------------------------------- | :-------------------------- | :------------------------ |
| **访问范围**      | 仅客户端                          | 客户端 + 服务端             | 仅服务端                  |
| **获取方式**      | `useAppConfig()`                  | `useRuntimeConfig().public` | `useRuntimeConfig()`      |
| **热更新（HMR）** | ✅ 支持                            | ❌ 需重启                    | ❌ 需重启                  |
| **环境变量覆盖**  | ❌ 不支持                          | ✅ `NUXT_PUBLIC_*`           | ✅ `NUXT_*`                |
| **可被覆盖**      | ✅ `nuxt.config.ts` 的 `appConfig` | ❌                           | ❌                         |
| **典型用途**      | 主题色、功能开关、导航菜单        | API地址、站点URL            | 数据库密码、密钥          |

##### 与 runtimeConfig 的对比

| 特性           | `app.config.ts`                                     | `runtimeConfig`                 |
| :------------- | :-------------------------------------------------- | :------------------------------ |
| **用途**       | 应用级配置（主题、功能开关）                        | 运行时配置（API密钥、环境变量） |
| **热更新**     | ✅ 支持，无需重启                                    | ❌ 不支持，需重启                |
| **客户端访问** | ✅ 自动                                              | ✅ 需要 `public` 前缀            |
| **可覆盖**     | ✅ 可被 **`.nuxt.config.ts`的 `appConfig` 选项覆盖** | ✅ 可被 **`.env` 环境变量覆盖**  |
| **类型安全**   | ✅ 自动生成                                          | ✅ 手动定义                      |
| **推荐场景**   | UI 配置、功能开关                                   | 敏感信息、环境相关配置          |

### 基本用法

#### 定义配置

```typescript
// 仅客户端访问的配置
export default defineAppConfig({
  title: "Nuxt4 App",

  // 主题配置
  theme: {
    primary: "#00dc82",
    secondary: "#00b86b",
    dark: false,
    colors: {
      background: "#f3f3f3",
      text: "red",
    },
  },
});
```

#### useAppConfig() 获取配置实例

```vue
<template>
  <div :style="{ backgroundColor: theme.colors.background }">
    <h1 :style="{ color: theme.colors.text }">Index</h1>
  </div>
</template>

<script setup lang="ts">
interface ThemeConfig {
  primary: string;
  secondary: string;
  dark: boolean;
  colors: {
    background: string;
    text: string;
  };
}

// 获取 app.config.ts 配置实例
const appConfig = useAppConfig();
const theme = appConfig?.theme as ThemeConfig;

useHead({ title: appConfig?.title as string | "" });
</script>
```

#### updateAppConfig(config) 更新配置

作用：实时更新 `app.config.ts` 的内容。

```vue
<script setup>
const appConfig = useAppConfig() // { foo: 'bar' }

const newAppConfig = { foo: 'baz' }

updateAppConfig(newAppConfig)

console.log(appConfig) // { foo: 'baz' }
</script>
```

### 与 appConfig 的区别

Nuxt 为**统一配置入口**，为 **`nuxt.config.ts`** 文件提供了 **`appConfig`选项**，该选项的**功能与 `app.config.ts`配置文件完全相同**，最终**统一通过 `useAppConfig()` 访问**。

注：**`app.config.ts`** 的配置**优先级最高**！

#### 合并规则

1、`app.config.ts` 和 `nuxt.config.ts` 的 `appConfig` 选项会被**深度合并**

```
// 深度合并，但 app.config.ts 优先
最终配置 = {
  ...来自 nuxt.config.ts 的 appConfig,
  ...来自 app.config.ts 的配置,  // 同名属性会被覆盖
  ...模块提供的配置  // 优先级最低
}
```

2、`app.config.ts` 中的配置会**覆盖**`nuxt.config.ts` 中 `appConfig` 选项的**同名属性**

```
优先级从高到低：
1. app.config.ts  ← 最高优先级，会覆盖下面的
2. nuxt.config.ts 的 appConfig 选项
3. 模块提供的默认 appConfig
```

#### 示例

`nuxt.config.ts`：

```typescript
// nuxt.config.ts - appConfig 
export default defineNuxtConfig({
  appConfig: {
    theme: {
      primary: '#ff0000'  // 覆盖为红色
    },
    title: 'Nuxt Config Title',  // 覆盖标题
    features: {
      beta: true  // 新增配置
    }
  }
})
```

`app.config.ts`：

```typescript
// app.config.ts 会覆盖上面的值
export default defineAppConfig({
  theme: {
    primary: '#00dc82',  // 默认绿色
    dark: false
  },
  title: 'App Config Title',
  version: '1.0.0'
})
```

`index.vue`：

```vue
<script setup lang="ts">
const appConfig = useAppConfig()

// 实际输出：
console.log(appConfig.theme.primary)   // '#00dc82' ← 来自 app.config.ts（覆盖）
console.log(appConfig.theme.dark)      // false ← 来自 nuxt.config.ts（保留）
console.log(appConfig.title)           // 'Nuxt Config Title' ← 来自 nuxt.config.ts
console.log(appConfig.version)         // '1.0.0' ← 来自 app.config.ts
</script>
```

# server/ 服务器端

Nuxt 规定服务器端的所有源代码都放在 `server/` 目录下。

## 基本概念

传统的开发模式是前后端分离架构，它需要我们维护两个独立的项目：一个前端项目（如 Nuxt）和一个后端项目（如 [Express](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=Express&zhida_source=entity), [Koa](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=Koa&zhida_source=entity), [NestJS](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=NestJS&zhida_source=entity)）；但 Nuxt 彻底改变了这一格局，它集成的 Nitro 服务端引擎，不仅仅是一个开发服务器，更是一个功能完备、性能卓越的后端框架。使用 Nuxt 构建的 Web应用，前端与后端的源代码都可以放在同一个项目中（**前后端一体**）：

Nuxt 项目应用是由**客户端与服务端两部分组成**的：

- **前端源代码：`app/` 目录**
- **后端源代码：`server/` 目录**

前后端同时运行（**前端采用 Vue，后端采用 Node.js**），使用**混合渲染模式**构建前端页面；且开发者可以在 `server/` 目录下，使用 TypeScript/JavaScript 语法，直接编写 API 接口、连接数据库、处理业务逻辑。

### 服务端架构

Nuxt 的服务器端能力由 **Nitro 引擎**驱动，**Nitro 引擎底层采用 `h3` 框架处理 HTTP 网络能力**，并由 Nuxt 封装，以此轻松构建高性能的全栈 Web 应用。

![](media/服务器端基本架构.svg)

- **Nuxt：应用层**

  - 服务器层：

    **核心引擎：`Nitro`**。它是一个 强大的 JavaScript 服务器引擎。类似于 Egg.js。

    - **底层 HTTP 框架 ：`h3`**。一个极简且高性能的 HTTP 框架。
      - 有一系列的内置辅助函数来处理 cookie、body 数据、header 以及 onRequest/onResponse 的各种数据等等
      - **直接返回 `object/array` 类型的响应时会自动转为 JSON 类型的数据**
      - 可以直接返回 `promise`，并自动等待 `promise`完成后再返回数据


### Nitro 引擎

> 官网：https://nitro.nodejs.cn/，https://nitro.build/ 
>
> 起初是专门为 Nuxt 设计的，现在已经独立成一个完整的项目，并开放给其他框架使用。

Nitro 是一个轻量级、高性能的开源 TypeScript 框架，用于构建超快速的 Web 服务器，专为现代 JavaScript 应用设计。内部使用 [h3](https://github.com/h3js/h3)，这是一个为高性能和可移植性而构建的轻量级 H(TTP) 框架。

#### 核心特性

使用 Nitro 作为内置的服务器引擎，让 Nuxt 获得了以下强大能力：

- **全栈开发**：可以在同一个项目中零配置轻松编写后端的 API 接口
  - **只需在 `server/api` 或`/server/routes` 目录下创建 `.ts`文件，Nitro 会自动按照 `server/` 目录层次将其注册为 API 接口路由（文件即路由）**
  - **约定优于配置**：文件结构决定路由，减少配置
  - 自动导入
  - 存储层设计
  - 内置 Cache 缓存API
- **代码分割与 Tree Shaking 优化**：不仅对前端代码，Nitro 对后端代码同样进行优化，只打包被实际用到的代码，确保服务端启动快、体积小
- **通用部署**：Nitro 可以将你的应用打包成多种格式，轻松部署到 Node.js、[Vercel](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=Vercel&zhida_source=entity)、[Netlify](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=Netlify&zhida_source=entity)、[Cloudflare Workers](https://zhida.zhihu.com/search?content_id=262080478&content_type=Article&match_order=1&q=Cloudflare+Workers&zhida_source=entity) 等多种平台，无需修改代码，Nitro 都提供了预设，可以实现零配置或少量配置部署
- **混合渲染**：通过 `nuxt.config.ts` 文件中的 `routeRules` 配置选项可以**为应用中不同的页面路由配置不同的渲染模式**；如静态生成 (SSG)、服务端渲染 (SSR) 或客户端渲染 (CSR)
- **独立构建**：运行 `npm run build` 后，Nitro 会生成一个**独立的 `.output` 目录**，该目录包含了**完整的服务器代码**，可以直接用于部署
- **与 Nuxt 的关系**：Nuxt 负责前端渲染，Nitro 负责后端服务
- **版本要求**：Nuxt 4 对应 Nitro 3
- ...

### server/ 目录结构

Nuxt 规定将所有服务器源代码放在 `server/` 目录下，并自动扫描该目录下的文件，创建相应的服务器路由：

```
server/
  api/     		    [API 端点，路由前缀为 /api]
  routes/		    [服务器路由，无前缀]
  middleware/	    [服务器中间件，执行每条路由]
  plugins/		    [Nitro 插件，用于扩展 Nitro 运行时]
  utils/		    [服务器自定义工具函数]
  nitro.config.ts   [nitro 运行时配置]
```

### #server 显式导入

默认情况下，Nuxt 会自动导入所有 `server/` 定义的文件函数；若想手动导入，可通过 `#server` 别名来实现显式导入某个文件/函数。

描述：`#server` 是一个**仅可在 `server/` 目录内使用**的别名，指向 `server/` 目录的根路径。

```typescript
// ❌ 没有 #server 时的相对路径噩梦
import { db } from '../../../utils/database'
import { validateUser } from '../../shared/validation'
import { sendEmail } from '../../services/email'

// ✅ 使用 #server 后，清晰简洁
import { db } from '#server/utils/database'
import { validateUser } from '#server/shared/validation'
import { sendEmail } from '#server/services/email'
```

## defineEventHandler 事件处理器

Nitro 引擎提供的服务端全局核心函数。主要作用于**API 接口请求处理、中间件**...，**它们都应默认导出 `defineEventHandler` 函数**，让它来提供核心逻辑处理。

### 核心功能

#### 请求处理器

作为  **`server/api` 或 `server/routes`  目录下文件路由**的请求处理器

- **当请求匹配到服务器端的文件路由时，会执行该函数，并作出响应处理**

- **每个服务端路由 `.ts` 文件内的 `defineEventHandler()` 都应 `return` 返回值，表示请求结束，返回响应体**

  ```typescript
  export default defineEventHandler((event) => {
      // 请求体处理
      
      // 返回对象响应
      return {} // 等同于 Node.js 的 res.end(JSON.stringify({}))，后面会自动转为 JSON
      
      // 返回字符串响应
      // return '' // 等同于 Node.js 的 res.end('')
  })
  ```

作用：**当匹配到 `api/hello` 路由时，执行该函数的 `callback `回调，并返回自动转为 JSON 格式的响应数据**。

返回值：处理器可以直接返回 **JSON 数据、`Promise`、字符串、HTML、Stream...数据** 或 **使用 `event.node.res.end()` 发送响应**。

注意点：**`return` 是必须的**：`defineEventHandler` 期望返回响应或 `undefined`。

#### 中间件处理器

作为 **`server/middleware` 目录下服务器中间件**的事件处理器

- **在每个请求到达服务端路由之前运行中间件**，用于添加或检查请求头、记录请求、扩展 `event` 原始请求事件对象...等操作

- **每个中间件 `.ts` 文件内的 `defineEventHandler()` 不应 `return` 返回任何值，它只用于扩展**

  ```typescript
  export default defineEventHandler((event) => {
      // 请求事件的上下文扩展处理
      event.context.auth = { user: 123 }; 
  })
  ```

#### event 参数

`defineEventHandler` 接收一个**`callback(event)` ：事件回调函数**，该回调函数接收一个 **`event` 原始请求事件对象**。

- `event`：Nuxt 集成的原始事件对象。它有如下属性：
  - **`context`：事件上下文**。表示**整个请求事件过程中的上下文对象**。
    - 可以在中间件中修改 `event.context`，后续中间件和处理器都能访问
  - **`node`：原生 Node.js 对象**。可以通过它来访问原生的 Node.js 属性，对请求过程进一步处理

## 文件系统路由

### 基本规则

Nitro 支持**基于文件的 API 文件路由**（文件会自动映射到 `h3` API 路由）。

```
server/
  api/     		 [API 端点，路由前缀为 /api]
    test.ts      	 <-- GET /api/test
    test.get.ts      <-- GET /api/test
    test.post.ts     <-- POST /api/test
  routes/		 [服务器路由，无前缀]
    hello.ts   		 <-- GET /hello
    hello.get.ts     <-- GET /hello
    hello.post.ts    <-- POST /hello
```

也可以通过**创建子目录来生成嵌套路由**，与 `app/pages/` 目录行为一致。

```
server/
  routes/
    communities/
      index.get.ts
      index.post.ts
      [id]/
        index.get.ts
        index.post.ts
    hello.get.ts
    hello.post.ts
```

每个文件都应**export 导出一个使用 `defineEventHandler()` 或其别名 `eventHandler()` 定义的默认函数**。

#### 文件命名约定

- **基础路由：`hello.ts` → `/hello`**
- **动态路由：`[id].ts` → `/:id`、`user/[id]/index.ts` →  `/user/:id`** 
- **捕获所有路由：`[...slug]` → `/*`**
- **可选参数路由：`[[id]].ts` → `/:id?`**
- **HTTP 请求方式：**
  - **GET：`hello.ts` 、`hello.get.ts`**
  - **POST：`hello.post.ts`**
  - **DELETE：`hello.delete.ts`**
  - **...**

### 定义路由

首先，在 `server/api` 或 `server/routes` 目录中创建一个 `.ts`文件，文件即路由路径；

然后，该`.ts` 文件导出一个封装在 `defineEventHandler` 中的函数，该函数会在路由匹配时执行。

#### 简单路由

针对于 **`/api/xxx.ts` 或 `/api/xxx.[get/post].ts`** 文件的简单路由处理。

- 服务器 API 接口：

```typescript
// server/api/hello.ts
export default defineEventHandler((event) => {
    return {
        hello: 'API'
    }
})
```

> `api/hello.ts` 文件创建了一个 `GET /api/hello` 的接口

- 客户端请求：

```vue
<script setup lang="ts">
const { data } = await useFetch('/api/hello');
    
watchEffect(() => {
  console.log(data.value); // { hello: "API" }
});
</script>
```

> 可以直接在客户端页面组件中使用 **`useFetch('/api/hello')` 来请求该接口**，该请求会收到**自动转为 JSON 格式**的 `{ hello: 'API' }` 响应结果数据。

##### useFetch() 的同构处理

`useFetch` 的真正魔力在于它的 **“同构（Isomorphic）”** 特性。这意味着它在不同环境下的行为是智能优化的：

- **服务端渲染（SSR）**：当用户首次访问页面时，Nuxt 服务器在渲染 HTML 的过程中遇到 `useFetch()` ，**它不会发起一个真实的 HTTP 请求，而是直接在内部调用 `server/api/xxx.ts` 文件中的函数并返回响应**。这避免了网络开销，速度极快。
- **客户端渲染（CSR）**：当用户在应用内**通过 `<NuxtLink/>` 或编程式导航（`navigateTo()`）从其他页面跳转**到本页面时，`useFetch()` 会**在浏览器中发起一个真实的 `fetch` 请求**到 `server/api/xxx`。

执行流程：

```
graph TD
    subgraph "场景二：客户端导航"
        H[用户点击链接] --> I[客户端 Vue];
        I --> J{"useFetch('/api/hello')"};
        J -- "发起一个真实的 fetch 请求" --> K{"Nuxt 服务器 (Nitro)"};
        K --> L[执行 server/api/hello.ts];
        L --> M[返回 JSON 数据];
        M --> J;
        J --> N[更新组件视图];
        N --> I;
    end

    subgraph "场景一：首次加载 (SSR)"
        A[浏览器发起请求: GET /test-api] --> B{"Nuxt 服务器"};
        B --> C[执行 pages/test-api.vue 的 setup];
        C --> D{"useFetch('/api/hello')"};
        D -- "直接在服务端内部调用函数" --> E[执行 server/api/hello.ts];
        E --> F[返回数据];
        F --> C;
        C --> G[生成包含数据的完整 HTML];
        G --> A;
    end
```

这种智能切换对开发者是完全透明的，你只需要写一次 `useFetch`，就能同时享受到 SSR 的高性能和 CSR 的灵活性。

#### 动态路由

针对于 **`/api/[xxx].ts` 或 `/api/[xxx].[get/post].ts`** 文件的动态路由处理。

##### 请求参数获取

对于动态路由的请求参数获取，有两种方式：

###### getRouterParams(event, opt) 获取所有请求参数

作用：`h3` 框架提供的 `getRouterParams()` 函数，获取**动态路由中的所有请求参数**。

```typescript
// /api/[name].ts --> GET /api/:name
export default defineEventHandler((event) => {
    const params = getRouterParams(event, { decode: false });
    // 假设： /api/hello --> params 的值为 { name: 'hello' }
})
```

- **`event`：`defineEventHandler(callback(event))` 传递的 `event` 请求事件对象，用于关联请求**
- `opt?`：
  - **`decode`：是否对请求参数解码**，默认 false。

###### getRouterParam(event, name, opt) 获取单个请求参数

作用：`h3` 框架提供的 `getRouterParam()` 函数，**根据 `name` 获取动态路由中的某个请求参数**。

```typescript
// /api/[name].ts --> GET /api/:name
export default defineEventHandler((event) => {
    const name = getRouterParam(event, 'name');
    // 假设： /api/hello --> name 的值为 hello
})
```

- **`'name'`：请求参数名。对应动态路由的 `[name]` 文件名。**

###### event.context.params 获取所有/单个请求参数

Nitro 提供的 **`event` 原始请求对象**，可以用来**在服务端环境下传递原始请求**。

> - **`context`  请求上下文环境对象**，包含了 `error`、`matchRoute`、`params` ... 等属性。
>   - **`params`：获取所有/单个请求参数**

- 单层动态路由

```typescript
//  /api/[id].ts --> GET /api/:id 
export default defineEventHandler(async (event) => {
  const id = event.context.params?.id;
  // 假设： /api/123 --> id 的值为 123
  return {
    id
  };
});
```

- 多层嵌套动态路由

```typescript
//  /api/[id]/[name].ts --> GET /api/:id/:name
export default defineEventHandler(async (event) => {
  const params = event.context.params;
  // 假设： /api/123/jack --> params 的值为 { id: 123, name: 'jack' }
  return {
    params: {
        id: params?.id,
        name: params?.name
    }
  };
});
```

##### [xxx] 单层动态路由

> 对于 `/api/[xxx].ts` 的单层动态路由处理。

- 服务器 API：

  ```typescript
  //  /api/[id].ts --> GET /api/:id 
  export default defineEventHandler(async (event) => {
    const id = event.context.params?.id; // 123
      
    return {
      id
    };
  });
  ```

- 客户端请求：

  ```vue
  <script setup lang="ts">
  const { data } = await useFetch('/api/123');
      
  watchEffect(() => {
    console.log(data.value); // { id: 123 }
  });
  </script>
  ```

##### [x]/[y] 嵌套动态路由

> 对于 `/api/[xxx]/[yyy].ts` 的多层嵌套动态路由处理。

- 服务器 API：

  ```typescript
  /** 多层嵌套动态路由 /api/[id]/[name].ts --> GET /api/:id/:name */
  export default defineEventHandler(async (event) => {
    const id = getRouterParam(event, "id");
    const name = getRouterParam(event, "name");
  
    return `用户${name}, 你的 id 是${id}`;
  });
  ```

- 客户端请求：

  ```vue
  <script setup lang="ts">
  const { data } = await useFetch('/api/123/jack');
      
  watchEffect(() => {
    console.log(data.value); // 用户jack, 你的 id 是123
  });
  </script>
  ```

##### [...] 捕获所有路由

> 可以在 `server/api` 或 `server/routes` 创建一个 `[...].ts` 特殊的文件路由。

作用：**`[...].ts` 文件路由会匹配所有其他路由均未匹配的路由**。相当于 `/**` 全匹配。即 **`/xxx` 路由下的所有子路由都会被捕获匹配**。这对于创建默认路由很有用。

注意：**`[...]` 至少要匹配一段路由，不包含 `/` 根路由**。

匹配行为：

```
// server/api/[...].ts 能匹配的路径体现

匹配成功 ✅：
/api/a                    → ['a']
/api/a/b                  → ['a', 'b']
/api/a/b/c/d/e            → ['a', 'b', 'c', 'd', 'e']
/api/user/123/post/456    → ['user', '123', 'post', '456']

匹配失败 ❌：
/api/                     → 404（至少需要一段）
```

请求参数值：**`[...].ts` 路由会将匹配到的所有请求参数都存储到 `_` 属性中**，可通过 **`getRouterParams(event)?._`** 或 **`event.context.params?._`** 获取。

###### 示例

- 服务器 API：

  ```typescript
  /** /routes/[...].ts --> GET /** */
  export default defineEventHandler((event) => {
    const params = getRouterParams(event);
    console.log(params?._);
      
    const _ = event.context.params?._;
    return { params };
  });
  ```

- 客户端请求：

  ```vue
  <script setup lang="ts">
  const { data: allMatchData } = await useFetch("/a/b/c/d/e");
  const { data: allMatchData2 } = await useFetch("/user/123/post/456");
  
  watchEffect(() => {
    console.log("allMatchData", allMatchData.value); // params: {_: "a/b/c/d/e"}
    console.log("allMatchData2", allMatchData2.value); // params: {_: user/123/post/456"}
  });
  </script>
  ```

###### [...slug] 捕获所有参数

> 针对于 `/api/xxx/[...slug].ts` 的路由，相当于 `api/xxx/**:slug`。相当于 **`[...]` 加了个 `slug` 命名**。

描述：**作用与 `[...]` 一致，只不过是将请求参数的存储由默认的 `_` 属性改为了自定义的 `slug` 命名参数中**。

- 服务器 API：

  ```typescript
  /** /user/[...slug].ts --> GET /user/* */
  export default defineEventHandler(async (event) => {
    const { slug } = getRouterParams(event);
    return {
      slug,
    };
  });
  ```

- 客户端请求：

  ```vue
  <script setup lang="ts">
  const { data: slugData } = await useFetch("/jack");
  const { data: slugData2 } = await useFetch("/notice/jack");
  
  watchEffect(() => {
    console.log("slugData", slugData.value); // { slug: 'jack' }
    console.log("slugData2", slugData2.value); // { slug: 'notice/jack' }
  });
  </script>
  ```

### 工具函数

Nitro 基于 h3，内置了许多实用的工具函数，可以处理各种请求需求。

#### 请求体处理

##### getQuery(event) 获取 query 查询参数

作用：获取 URL 的 `query`查询参数。

```typescript
export default defineEventHandler((event) => {
  const query = getQuery(event); // 获取查询参数
  console.log(query); // { id: '12', name: 'jack' }
  return {
    hello: "API",
  };
});
```

```vue
<script setup lang="ts">
const { data: helloGetData } = await useFetch("/api/hello", {
  query: {
    id: "12",
    name: "jack",
  },
});
    
const { data: helloGetData } = await useFetch("/api/hello?id=12&name=jack");
</script>
```

##### getRequestURL(event) 获取完整请求 URL

作用：获取一个**请求的完整 URL 对象**；包含 `href` 完整请求地址、`origin` 来源、`protocol` 请求协议、`host` 域名+端口....等等

```typescript
export default defineEventHandler((event) => {
  const URL = getRequestURL(event); // 获取请求 URL
  console.log(URL);
  /**
  URL { 
  	  href: 'http://localhost:3000/api/hello?id=12&name=jack',
      origin: 'http://localhost:3000',
      protocol: 'http:',
      username: '',
      password: '',
      host: 'localhost:3000',
      hostname: 'localhost',
      port: '3000',
      pathname: '/api/hello',
      search: '?id=12&name=jack',
      searchParams: URLSearchParams { 'id' => '12', 'name' => 'jack' },
      hash: '' }
  */
  return {
    hello: "API",
  };
});
```

```vue
<script setup lang="ts">
const { data: helloGetData } = await useFetch("/api/hello?id=12&name=jack");
</script>
```

##### readBody(event) 读取 POST 请求体（JSON）

作用：读取当前请求**内容类型为 `Content-Type: application/json` 的`body` 请求体**。

返回值：它**返回一个 `Promise`** ，可以通过 **`await`** 或**调用 `then(res)` 获取到最终的请求体数据** `res` 。

 ```typescript
 export default defineEventHandler(async (event) => {
   // 方式一：
   const res = await readBody(event);
   console.log("res", res); // res { id: '12', name: 'jack' }  
     
   // 方式二：
   readBody(event).then((res) => {
     console.log("res", res); // res { id: '12', name: 'jack' }  
   });
   return 'success';
 });
 ```

```vue
<script setup lang="ts">
const { data: helloPostData } = await useFetch("/api/hello", {
  method: "POST",
  body: {
    id: "12",
    name: "jack",
  },
});
</script>
```

##### readFormData(event) 读取 POST 请求体（FormData）

作用：读取当前请求**内容类型为 `Content-Type: multipart/form-data` 的`body` 请求体**，常见于表单提交、上传文件...等场景。

返回值：它**返回一个 `Promise`** ，可以通过 **`await`** 或**调用 `then(res)` 获取到最终的`FormData` 对象 **，该对象可以**使用 `get(key)` 通过 `key` 键名获取请求上传的文本数据、文件数据**等...

```typescript
/** /api/upload */
export default defineEventHandler(async (event) => {
  const formData = await readFormData(event);
  const name = formData.get("title");
  const file = formData.get("file") as File;

  console.log(name, file);
  // 文件标题 File { size: 70087, type: 'image/png', name: '中间件命名.png', lastModified: 1775394254207 }

  if (!file) {
    throw createError({
      statusCode: 400,
      message: "没有上传文件",
    });
  }

  return "success";
});
```

```vue
<template>
  <div>
    <input type="file" @change="onFileChange" />
    <button @click="upload">上传</button>
  </div>
</template>

<script setup lang="ts">
const formData = ref(new FormData());

// 添加文件
const onFileChange = (e: Event) => {
  const files = (e.target as HTMLInputElement).files;
  if (files) {
    formData.value.append("title", "文件标题"); // 添加文本字段
    formData.value.append("file", files[0] as File); // 添加文件数据
  }
};

// 提交上传
const upload = async () => {
  const { data } = await useFetch("/api/upload", {
    method: "POST",
    body: formData.value,
  });

  watchEffect(() => {
    console.log("status:", data.value);
  });
};
</script>
```

#### 响应体处理

##### send(event, data, mimeType) 原始响应

作用：返回一个 **string 字符串、Buffer、Uint8Array 类型**的 `data` 响应体。

- **`mimeType` 设置响应体的内容类型**，如 `application/json`。

###### 与 return 的关系

- **`send()` 不能返回 JSON 数据**，会报错；**要返回 JSON 数据推荐直接 `return`**，它会**将响应自动序列化为 JSON**
- 当使用 `send()` 时，表示手动发送响应，**一定要 `return` 表示结束函数的执行**，否则函数会继续执行或返回 undefined

总结：**优先用 `return`，除非必须用 `send`，用了 `send` 就加上 `return`**。

```typescript
export default defineEventHandler((event) => {
  send(event, 'Hello World')  // 手动发送响应
  // ⚠️ 但仍然需要 return，否则函数会继续执行或返回 undefined
  return
})
```

##### sendStream(event, stream) 返回流数据

作用：返回一个**文件流式响应**，适用于需要**大分块传输**或**实时推送**数据的场景。文件

注意事项：

- 需**特别注意额外设置对应 `header` 响应头信息**

- **不要同时使用 `return` 和 `sendStream`**

  ```typescript
  // ❌ 错误：sendStream 已经处理响应
  export default defineEventHandler((event) => {
    sendStream(event, stream)
    return { message: 'hello' } // 这行不会执行，但会造成混淆
  })
  
  // ✅ 正确：直接返回
  export default defineEventHandler((event) => {
    return sendStream(event, stream)
  })
  ```

###### 示例

- API：

```typescript
// server/api/sendStream.ts
import fs from "node:fs";
import { stat } from "node:fs/promises";

export default defineEventHandler(async (event) => {
  const filePath = "./server/logs/logger.json";

  // 获取文件信息
  const fileStat = await stat(filePath);

  // 设置响应头
  setHeader(event, "Content-Type", "application/octet-stream");
  setHeader(
    event,
    "Content-Disposition",
    'attachment; filename="download.zip"',
  );
  setHeader(event, "Content-Length", fileStat.size);

  // 创建文件流并发送
  const stream = fs.createReadStream(filePath);
  return sendStream(event, stream);
});
```

- 客户端接收并展示：

```vue
<template>
  <div>
    <button @click="loadJSONFile">加载 JSON</button>
    <pre v-if="jsonData">{{ JSON.stringify(jsonData, null, 2) }}</pre>
    <div v-else>loading...</div>
  </div>
</template>

<script setup lang="ts">
// 接收文件流数据
const jsonData = ref<any>(null);
const loadJSONFile = async () => {
  const { data } = await useFetch("/api/sendStream", { server: false });
  const text = await (data.value as Blob).text();

  try {
    jsonData.value = JSON.parse(text);
  } catch (error) {
    console.error("JSON 解析失败:", error);
  }
};
</script>
```

##### sendRedirect(event, url, status) 重定向

作用：**重定向到 `url` 地址，并设置 `status` 状态码**，它能直接操作 HTTP 响应。

```typescript
// server/api/sendRedirect.ts
import { sendRedirect } from 'h3'

export default defineEventHandler((event) => {
  // 基础重定向（默认 302）
  return sendRedirect(event, '/new-location')
})
```

| 状态码 | 含义                   | 使用场景                |
| :----- | :--------------------- | :---------------------- |
| `301`  | 永久重定向             | SEO 优化、域名迁移      |
| `302`  | 临时重定向（默认）     | 临时页面跳转            |
| `303`  | 查看其他位置           | POST 请求后重定向到 GET |
| `307`  | 临时重定向（保持方法） | 保持原始请求方法        |
| `308`  | 永久重定向（保持方法） | 永久重定向并保持方法    |

##### setResponseStatus(event, code, text) 设置响应状态码

作用：设置响应体的状态码。

- `code`：响应状态码。如 200、404、500...
- `text`：状态信息

```typescript
export default defineEventHandler((event) => {
  setResponseStatus(event, 200, "success");
  return { message: "Hello World" }; // 自动序列化为 JSON
});
```

#### Header 请求/响应头处理

##### 请求头

###### getHeaders(event) 获取所有请求头

```typescript
export default defineEventHandler((event) => {
  const headers = getHeaders(event);
  console.log("headers", headers);
  /**
   * headers { 'accept-language': 'zh-CN,zh;q=0.9',                                                                                              21:08:07
  'cache-control': 'max-age=0',
  cookie: 'id=v-0; user=%7B%22name%22%3A%22jack%22%2C%22age%22%3A18%7D',
  host: 'localhost:3000',
  'sec-ch-ua': '"Chromium";v="146", "Not-A.Brand";v="24", "Google Chrome";v="146"',
  'sec-ch-ua-mobile': '?0',
  'sec-ch-ua-platform': '"Windows"',
  'sec-fetch-dest': 'document',
  'sec-fetch-mode': 'navigate',
  'sec-fetch-site': 'same-origin',
  'sec-fetch-user': '?1',
  'upgrade-insecure-requests': '1',
  'user-agent':
   'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36',
  'x-forwarded-for': '::1',
  'x-forwarded-port': '3000',
  'x-forwarded-proto': 'http' }
   */
  return headers;
});
```

###### getHeader(event, name) 获取单个请求头

作用：**根据 `name` 获取指定请求头值**。

```typescript
export default defineEventHandler((event) => {
  const cookie = getHeader(event, "cookie");
  console.log("cookie", cookie);
  // cookie id=v-0; user=%7B%22name%22%3A%22jack%22%2C%22age%22%3A18%7D
  return headers;
});
```

##### 响应头

###### setHeaders(event, headers) 设置多个响应头

作用：使用对象的格式为当前请求设置多个响应头。

```typescript
export default defineEventHandler((event) => {
  // 设置多个响应头
  setHeaders(event, {
    Accept: "text/html,application/xhtml+xml,application/xml;",
    "Accept-Encoding": "gzip, deflate, br",
    "Accept-Language": "zh-CN,zh;q=0.9",
    "Cache-Control": "max-age=0",
    Connection: "keep-alive",
  });
  return headers;
});
```

```vue
<script setup lang="ts">
const { data } = await useFetch("/api/header", {
  method: "get",
  server: false,
  onResponse(res) {
    console.log("res", res.response.headers.get("Connection")); // keep-alive
  },
});
</script>
```

###### setHeader(event, name, value) 设置单个响应头

作用：根据 `name` : `value` 设置一个响应头。

```typescript
export default defineEventHandler((event) => {
  setHeader(event, "Connection", "upgrade"); // 设置单个响应头
  return headers;
});
```

```vue
<script setup lang="ts">
const { data } = await useFetch("/api/header", {
  method: "get",
  server: false,
  onResponse(res) {
    console.log("res", res.response.headers.get("Connection")); // upgrade
  },
});
</script>
```

#### Cookie 处理

##### setCookie(event, name, value, options) 设置 Cookie

作用：设置**以键为 `name`，值为 `value` 的 Cookie 数据凭证**，同时可以给这个 Cookie **添加 `options` 配置**。

```typescript
export default defineEventHandler((event) => {
  setCookie(event, "role", "admin", {
    path: "/",
    maxAge: 60 * 60 * 24 * 7,
  });
  return "success";
});
```

![](media/响应Cookie.png)

##### getCookie(event, name) 获取 Cookie

作用：**根据 `name` 键获取某个 Cookie 值**。

```typescript
export default defineEventHandler((event) => {
  const cookie = getCookie(event, "role");
  console.log(cookie); // admin
  return "success";
});
```

##### deleteCookie(event, name) 删除 Cookie

作用：**根据 `name` 键删除某个 Cookie 数据。**

```typescript
export default defineEventHandler((event) => {
  deleteCookie(event, "role"); // 当这个响应返回后，role 这个 Cookie 将被删除。
  return "success";
});
```

##### parseCookies(event) 获取所有 Cookie

作用：**获取当前请求携带的所有 Cookie 数据，并将其 JSON 格式化**。

```typescript
export default defineEventHandler((event) => {
  const cookies = parseCookies(event);
  console.log("cookies", cookies);
  // cookies { header: 'header', id: 'v-0', user: '{"name":"jack","age":18}' }
  return "success";
});
```

#### createError() 错误处理

作用：`createError()` 用于返回标准化的错误响应。

语法：

```typescript
throw createError({ status, statusText })
```

参数：

- **`status`：错误状态码**
- **`statusText`：错误信息**

描述：**一定要使用 `throw` 抛出错误，后续不用接 return，它会自动抛出**。它会返回一个 Error 错误对象作为响应体。

##### 示例

```typescript
export default defineEventHandler((event) => {
  const id = getQuery(event).id;

  if (!id) {
    throw createError({
      status: 400,
      statusText: "必须提供id参数",
    });
  }

  return { status: 200, statusText: "请求成功" };
});
```

```vue
<script setup lang="ts">
const { data: ErrorData, error } = await useFetch("/api/error", {
  server: false,
  query: { id: 123 },
});
    
watchEffect(() => {
  if (error.value) {
    console.log(ErrorData.value);
  }
});
</script>
```

## 中间件

### 基本概念

当多个 API 需要共享某些逻辑时，比如日志记录、权限校验...，为每个 API 单独编写这些代码会很繁琐，而这些**在请求中重复编写的逻辑便可以交给服务器中间件来完成**。

**中间件是位于请求和最终处理器之间的 “关卡”**；**一个请求从进入 Nitro 服务器到被 API 处理器响应，会依次通过所有定义的中间件**。

执行过程：

```
sequenceDiagram
    participant Client as 客户端
    participant Nitro as Nitro 服务器
    participant Middleware1 as 中间件1 (log.ts)
    participant Middleware2 as 中间件2 (auth.ts)
    participant APIHandler as API 处理器

    Client->>Nitro: 发起请求 (e.g., GET /api/admin/data)
    Nitro->>Middleware1: 按顺序执行
    Middleware1->>Nitro: 处理完毕, next()
    Nitro->>Middleware2: 按顺序执行
    alt 认证成功
        Middleware2->>Nitro: 认证通过, next()
        Nitro->>APIHandler: 分发给对应的 API 处理器
        APIHandler->>Nitro: 返回处理结果
        Nitro->>Client: 响应 200 OK 和数据
    else 认证失败
        Middleware2->>Nitro: 抛出错误或直接响应
        Nitro->>Client: 响应 401 Unauthorized
    end
```

### middleware/ 目录

#### 概念

Nuxt 会自动读取 **`~/server/middleware`** 目录中的 `.ts` 文件，用于创建并自动注册服务端中间件。

```
server/
  routes/
    hello.ts
  middleware/ 	# 所有中间件都放这里
    auth.ts  	# 认证中间件
    logger.ts 	# 日志中间件
    ...
nitro.config.ts
```

`middleware/` 目录下的 `.ts` 文件都需**默认导出一个 `defineEventHandler()` 事件处理器，在该函数内部处理中间件的扩展逻辑**。

作为 **`server/middleware` 目录下服务器中间件**的事件处理器

- **在每个请求到达服务端路由之前运行中间件处理器**，用于添加或检查请求头、记录请求、扩展 `event` 原始请求事件对象...等操作
  - 中间件是在**请求处理之前修改请求**，而不是处理之后
- **每个中间件 `.ts` 文件内的 `defineEventHandler()` 不应 `return` 返回任何值，它只用于扩展请求上下文**
  - 中间件中 `return` 会**中断后续执行**并直接返回响应

#### 中间件执行顺序

中间件按**文件名顺序**执行：

```
server/
  middleware/
    auth.ts <-- First
    logger.ts <-- Second
    ... <-- Third
```

可以**添加数字来控制其执行顺序**：

```
server/
  middleware/
    1.logger.ts <-- First
    2.auth.ts <-- Second
    3.... <-- Third
```

### 定义中间件

#### 简单中间件

```typescript
// server/middleware/log.ts
/** 一个简单的中间件，每个请求到达之前都会执行一遍 */
export default defineEventHandler((event) => {
  const protocol = getRequestProtocol(event);
  console.log(`${protocol}------${event.method}:${event.path}`);
});
```

#### 特定路由过滤

`defineEventHanlder()` 本身不支持路由级中间件，需手动实现。有以下 3 种方式：

- 小型项目：直接在全局中间件过滤
- 中型项目：通过在 `utils/` 目录定义辅助中间件，给其他特定路由调用
- 大型项目：封装一个组合函数，统一处理多个中间件的返回逻辑，然后在特定路由文件中通过 `defineEventHandler()` 的对象写法依次调用多个中间件，并返回统一处理结果

##### 直接在全局中间件过滤

可以直接在 **`server/middleware` 目录**定义的**全局中间件**中通过 **`event.path` 对请求的 API 路由路径进行过滤**，以实现**针对特定路由的中间件处理逻辑**。

- 中间件：

```typescript
// server/middleware/log.ts
export default defineEventHandler((event) => {
  const protocol = getRequestProtocol(event);
  console.log(`${protocol}------${event.method}:${event.path}`);

  // 针对于 /api/user 路由请求的逻辑处理
  if (event.path.startsWith("/api/user")) {
    console.log("user api request");
    event.context.user = { name: "Nitro" };
    // 为当前请求的上下文添加一个 user 属性，后面执行的中间件/请求处理器都可以通过 event.context 访问到
  }
});
```

- API：

```typescript
// server/api/user.ts
export default defineEventHandler(async (event) => {
  console.log("context", event.context?.user); // { name: 'Nitro' }
  return 'user';
});
```

##### utils/ 目录辅助中间件

###### API 路由调用辅助中间件

可以在 **`server/utils`** 目录下**封装一个可复用的辅助中间件**并导出，然后在 **`server/api/` 或 `server/routes/` 目录下的 API 路由文件中调用该辅助中间件**，实现**对特定路由的中间件处理逻辑**。

注意：**因为在页面发起的每个请求都会经过 `server/middleware/` 目录下定义的中间件处理**，所以**针对于某些特定的路由，中间件需放在 `utils/` 目录下作为辅助函数导出复用**。这个方式更灵活、高复用。

> 简单记忆：
>
> - **`server/middleware/`**：**全局中间件，所有请求都会经过** 【自动导入】
> - **`server/utils/`**：**可复用的辅助函数，在特定路由中手动调用** 【手动导入】

- `utils/` 目录封装可复用的中间件：

```typescript
// server/utils/authUser.ts
/** 实现对用户的认证过滤，导出给 /api/user 或其他路由请求处理器使用 */
export const authUserMiddleware = defineEventHandler(async (event) => {
  const token = getCookie(event, "token");
  console.log("token", token);
  if (!token) {
    throw createError({ statusCode: 401, message: "请先登录" });
  }

  event.context.user = { id: 1, name: "John" }; 
  // 根据 token 获取用户信息，并传递给原始请求对象上下文，给其他路由取用
});
```

- API 路由中调用 `utils/` 目录定义的辅助中间件：

```typescript
// GET api/authUser
import { authUserMiddleware } from "#server/utils/authUser";

export default defineEventHandler(async (event) => {
  await authUserMiddleware(event); // 中间件处理

  // 中间件通过后，返回响应
  return { user: event.context?.user };
});
```

###### 整合辅助中间件统一处理

可以在 **`utils/` 目录下封装一个辅助组合函数**，这个辅助组合函数接收如下参数：

- **`handlers`**
  - **`middlewares`：辅助中间件数组**；用于**多个 `utils/` 目录定义的辅助中间件依次执行**。
  - **`handler`：统一请求处理函数**；用于**多个辅助中间件通过后的统一处理结果**

该辅助组合函数**返回一个 `defineEventHandler()` 事件处理器函数**，在该事件处理器中**遍历 `middlewares` 中间件数组并依次执行，最终返回 `handler` 统一处理结果**。

最终在其他特定路由中直接使用组合辅助函数，**传递想要为当前 API 路由请求进行扩展处理的多个中间件 以及 统一返回结果**。

目录结构：

```
server/
├── middleware/           # 全局中间件（自动执行）
│   └── global-logger.ts # 所有请求都会经过
│
├── utils/               # 辅助函数（手动调用）
│   ├── authUser.ts       # 认证逻辑
│   ├── logger.ts         # 日志逻辑
│   └── withMiddleware.ts # 组合函数
│
└── api/
    └── admin.ts      # 特定路由
```

中间件：

- 组合函数：

```typescript
/**
 * 整合多个辅助中间件的组合处理辅助函数
 * 接收参数：
 * - handlers:
 * --- middlewares: 辅助中间件数组
 * --- handler: 统一处理函数
 * 返回值：
 * - defineEventHander(): 事件处理函数
 */
export const withMiddleware = (handler: {
  middlewares?: Array<(event: any) => Promise<void> | void>;
  handler: (event: any) => any;
}) => {
  return defineEventHandler(async (event) => {
    // 依次执行中间件
    if (handler.middlewares) {
      for (let middleware of handler.middlewares) {
        await middleware(event);
      }
    }

    // 返回统一处理函数
    return handler.handler(event);
  });
};
```

- 其他辅助中间件：

  - `/utils/authUser.ts` 用户认证中间件：

    ```typescript
    // 用户认证中间件
    export const authUserMiddleware = defineEventHandler(async (event) => {
      const token = getCookie(event, "token");
      console.log("token", token);
      if (!token) {
        throw createError({ statusCode: 401, message: "请先登录" });
      }
    
      event.context.user = { id: 1, name: "John" }; // 根据 token 获取用户信息
    });
    ```

  - `/utils/logger.ts` 日志记录辅助中间件：

    ```typescript
    // 日志中间件
    export const loggerMiddleware = defineEventHandler((event) => {
      console.log(
        `[${new Date().toLocaleString()}] --- ${event.node.req.method} ${event.node.req.url}`,
      );
      // [2026/4/6 11:47:35] --- GET /api/admin ...
    });
    ```

API 特定路由使用：

`server/api/admin.ts`：

```typescript
// 为 /api/admin 特定路由使用 withMiddleware 辅助中间件组合函数
import { authUserMiddleware } from "#server/utils/authUser";
import { loggerMiddleware } from "#server/utils/logger";
import { withMiddleware } from "#server/utils/withMiddleware";

// 执行过程：全局中间件 => 辅助中间件（authUserMiddleware 用户认证、loggerMiddleware 日志记录）=> handler 返回统一的最终响应
export default withMiddleware({
  middlewares: [authUserMiddleware, loggerMiddleware],
  handler: async (event) => {
    // 多个辅助中间件通过后，执行 handler ==> 返回响应
    return { user: event.context.user, message: "hello admin" };
  },
});
```

### event.node 原生对象

描述：**`event.node`** 是 Nuxt **集成在服务端中的 Node.js 原生对象**，它具有 `req`、`res` 两个属性。

- **`req`：请求对象**
- **`res`：响应对象**

可以通过 `event.node` 访问原生 Node.js 属性：

```typescript
export default defineEventHandler((event) => {
  // ✅ 访问 Node.js 原生属性
  console.log(event.node.req.socket.remoteAddress) // 客户端 IP
  console.log(event.node.req.headers)              // 原始 headers
  console.log(event.node.req.httpVersion)          // HTTP 版本
  console.log(event.node.req.method)               // 请求方法
  console.log(event.node.req.url)                  // 原始 URL
  
  // ✅ 使用原生响应方法
  event.node.res.statusCode = 201
  event.node.res.setHeader('X-Custom', 'value')
  event.node.res.end('Custom response')
  
  // 注意：使用原生方法后，不能再 return 数据
})
```

#### H3 工具函数与 Node.js 原生对象对比

| 操作          | H3 工具函数（推荐）                 | Node.js 原生                                |
| :------------ | :---------------------------------- | :------------------------------------------ |
| 获取请求头    | `getHeader(event, 'name')`          | `event.node.req.headers['name']`            |
| 设置响应头    | `setHeader(event, 'name', 'value')` | `event.node.res.setHeader('name', 'value')` |
| 获取请求体    | `await readBody(event)`             | 手动监听 `data` 事件                        |
| 设置状态码    | `setResponseStatus(event, 200)`     | `event.node.res.statusCode = 200`           |
| 获取客户端 IP | `getRequestIP(event)`               | `event.node.req.socket.remoteAddress`       |

#### 事件生命周期

在 `defineEventHandler()` 中可以通过 **`event.node.res` 监听整个请求/响应事件的生命周期**，在生命周期阶段作出处理。

整个请求/响应事件生命周期提供了如下几个常用的钩子：

- **`finish`：响应完成**
- **`close`：连接关闭**
- **`error`：服务器错误**

以上事件钩子都通过 **`event.node.res.once()`** 来监听。

##### finish 响应完成

```typescript
// server/middleware/performance.ts
export default defineEventHandler(async (event) => {
  // 记录开始时间
  const startTime = process.hrtime.bigint()
  
  // 监听响应完成
  event.node.res.once('finish', () => {
    const endTime = process.hrtime.bigint()
    const duration = Number(endTime - startTime) / 1_000_000 // 转换为毫秒
    
    // 记录到日志
    console.log({
      method: event.method,
      path: event.path,
      status: event.node.res.statusCode,
      duration: `${duration.toFixed(2)}ms`
    })
    
    // 慢请求告警
    if (duration > 1000) {
      console.warn(`慢请求: ${event.path} - ${duration}ms`)
    }
  })
})
```

##### close 连接关闭

```typescript
// server/middleware/performance.ts
export default defineEventHandler(async (event) => {
  event.node.res.once('close', () => {
      console.log('服务器连接关闭')
  })
})
```

##### error 服务器错误

```typescript
export default defineEventHandler(async (event) => {
  event.node.res.once('close', () => {
      console.log('服务器连接错误')
  })
})
```

#### 整个事件执行流程

```typescript
export default defineEventHandler(async (event) => {
  console.log(`1. 请求到达`)
  
  // 监听响应完成
  event.node.res.once('finish', () => {
    console.log(`4. 响应完成`)
  })
  
  // 监听连接关闭
  event.node.res.once('close', () => {
    console.log(` 5. 连接关闭`)
  })
  
  console.log(`2. 中间件处理中`)
  
  // 模拟异步处理
  await new Promise(resolve => setTimeout(resolve, 10))
  
  console.log(`3. 交给路由处理器`)
})
```

### 后台异步任务

`defineEventHandler()` 提供了 **`event.watiUtil()`** 函数，它允许服务器**在发送响应之后继续执行后台任务**，而**不阻塞响应返回**。

#### event.waitUntil(promise)

描述：**`event.waitUntil()` 接收一个 Promise 异步任务**，它**会在响应返回之前处于等待状态**，**确保异步任务即使在响应发送后服务器终止处理器的情况下也能完成**。

> 适合用于存储日志、发送邮件/通知、清理临时文件、统计更新等等场景...
>
> 注：任务通常是**异步、非关键**的操作。

语法：

```typescript
export default defineEventHandler((event) => {
    // 主任务：快速返回响应
    
    // baskgroundTask() 后台任务，响应发送后继续执行
    event.waitUntil(baskgroundTask())
    
    // 可以调用多次，代表多个异步任务
    event.waitUntil(task1())
    event.waitUntil(task2())
    event.waitUntil(task3())
    
    // 立即返回响应，不等待后台任务完成
    return { success: true }
})
```

特性：

- ✅ 响应**立即返回**，用户不需要等待
- ✅ 后台任务**继续执行**，不会因为响应结束而被中断
- ✅ 后台任务失败**不影响**已经发送的响应

##### 使用场景

- 记录审计日志：

  ```typescript
  // server/api/user/delete.ts
  export default defineEventHandler(async (event) => {
    const userId = getRouterParam(event, 'id')
    const operator = event.context.user
    
    // 1. 立即执行核心操作（删除用户）
    await db.users.delete({ where: { id: userId } })
    
    // 2. 后台记录日志（不阻塞响应）
    event.waitUntil(
      (async () => {
        await db.auditLog.create({
          data: {
            action: 'DELETE_USER',
            userId: userId,
            operatorId: operator.id,
            timestamp: new Date()
          }
        })
        console.log(`审计日志已记录: 用户 ${userId} 被 ${operator.id} 删除`)
      })()
    )
    
    // 3. 立即返回成功响应
    return { success: true, message: '用户已删除' }
  })
  ```

- 发送邮件/通知：

  ```typescript
  // server/api/order/create.ts
  export default defineEventHandler(async (event) => {
    const order = await readBody(event)
    
    // 1. 创建订单（核心业务）
    const newOrder = await db.orders.create({ data: order })
    
    // 2. 后台发送邮件（不阻塞响应）
    event.waitUntil(
      (async () => {
        try {
          await sendEmail({
            to: order.userEmail,
            subject: '订单确认',
            template: 'order-confirmation',
            data: { orderId: newOrder.id }
          })
          console.log(`订单确认邮件已发送至 ${order.userEmail}`)
        } catch (error) {
          // 邮件发送失败不影响订单创建
          console.error('邮件发送失败:', error)
          // 可以写入失败队列，稍后重试
          await queueFailedEmail(newOrder.id, order.userEmail)
        }
      })()
    )
    
    // 3. 立即返回订单信息
    return { success: true, orderId: newOrder.id }
  })
  ```

##### 封装组合函数

可以把异步任务封装成一个组合函数，实现可复用形式

```typescript
// server/utils/background.ts
export const runInBackground = <T>(
  event: H3Event,
  task: () => Promise<T>,
  options?: { onError?: (error: Error) => void }
) => {
  event.waitUntil(
    (async () => {
      try {
        return await task()
      } catch (error) {
        if (options?.onError) {
          options.onError(error as Error)
        } else {
          console.error('后台任务失败:', error)
        }
      }
    })()
  )
}

// 使用
export default defineEventHandler(async (event) => {
  runInBackground(event, async () => {
    await sendEmail()
    await updateStats()
  })
  
  return { success: true }
})
```

### 与 addRouteMiddleware 的区别

- `addRouteMiddleware`：客户端路由中间件
- `server/middleware`：服务端路由中间件

#### 核心区别

| 对比维度       | `addRouteMiddleware`      | `server/middleware`       |
| :------------- | :------------------------ | :------------------------ |
| **运行环境**   | 浏览器（客户端）          | 服务器端（Nitro）         |
| **执行时机**   | Vue Router 导航时         | HTTP 请求到达时           |
| **作用对象**   | 页面路由（`pages/` 目录） | API 路由（`server/api/`） |
| **主要用途**   | 页面访问控制、重定向      | API 认证、请求处理        |
| **能否重定向** | ✅ `navigateTo()`          | ❌ 只能返回错误/响应       |

```typescript
// app/plugins/route-guard.ts - 客户端路由中间件
export default defineNuxtPlugin(() => {
  addRouteMiddleware('global-auth', (to, from) => {
    // 在浏览器中执行，控制页面访问
    console.log('页面跳转:', to.path)
  })
})

// server/middleware/auth.ts - 服务器中间件
export default defineEventHandler((event) => {
  // 在服务器执行，控制 API 访问
  console.log('API请求:', event.path)
})
```

#### 执行流程对比

- 客户端路由中间件：

```
用户点击链接 /admin
    ↓
Vue Router 拦截
    ↓
【addRouteMiddleware 执行】← 在浏览器中
    ├── 检查登录状态（localStorage）
    ├── 判断是否有权限
    └── 无权限 → navigateTo('/login')
    ↓
页面组件渲染
    ↓
页面内的 API 请求发送
```

- 服务端路由中间件：

```
前端调用 /api/admin/users
    ↓
HTTP 请求发送到服务器
    ↓
【server/middleware 执行】← 在服务器上
    ├── 验证 JWT Token
    ├── 检查 API 权限
    └── 无权限 → throw 401 错误
    ↓
API 路由处理器执行
    ↓
返回 JSON 响应
    ↓
前端收到响应
```

### 项目使用场景

####  JWT Token 验证中间件

```typescript
// server/middleware/auth.ts
export default defineEventHandler((event) => {
  // 排除不需要认证的路由
  const publicPaths = ['/api/login', '/api/register', '/api/health']
  if (publicPaths.includes(event.path)) {
    return  // 放行
  }
  
  // 获取 token
  const token = getHeader(event, 'authorization')?.replace('Bearer ', '')
  
  if (!token) {
    throw createError({
      statusCode: 401,
      statusMessage: '未提供认证令牌'
    })
  }
  
  // 验证 token（示例）
  try {
    const user = verifyJWT(token)
    event.context.user = user  // 挂载到上下文，后续处理器可用
  } catch (error) {
    throw createError({
      statusCode: 401,
      statusMessage: '无效的认证令牌'
    })
  }
})
```

#### CORS 中间件

```typescript
// server/middleware/cors.ts
export default defineEventHandler((event) => {
  // 设置 CORS 头
  setHeader(event, 'Access-Control-Allow-Origin', '*')
  setHeader(event, 'Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
  setHeader(event, 'Access-Control-Allow-Headers', 'Content-Type, Authorization')
  
  // 处理预检请求
  if (event.method === 'OPTIONS') {
    event.node.res.statusCode = 204
    return 'OK'  // 直接返回，不再继续
  }
})
```

#### 日志中间件

```typescript
// server/middleware/logger.ts
export default defineEventHandler(async (event) => {
  const start = Date.now()
  const { method, path } = event
  const ip = getRequestIP(event)
  const userAgent = getHeader(event, 'user-agent')
  
  // 记录请求开始
  console.log(`➡️  [${method}] ${path} - IP: ${ip}`)
  
  // 监听响应完成
  event.node.res.once('finish', () => {
    const duration = Date.now() - start
    const status = event.node.res.statusCode
    
    const emoji = status >= 400 ? '❌' : '✅'
    console.log(`${emoji} [${method}] ${path} - ${status} - ${duration}ms`)
  })
})
```

## 存储层

在 Nuxt4 中，Nitro 引擎内置了一个跨平台的 **`unjs/unstorage` 库**来构建**统一的 KV 键值对存储层**，它提供了一种**抽象化**的方式来读写来自不同来源**（文件系统、Redis、MySQL、内存...）**的数据，可以**让开发者用一套 API 去操作不同的存储后端**。

核心要点：

- Nitro 引擎提供了20多种不同的存储驱动，**底层默认使用 `unstorage` 第三方库来提供支持**，它赋予了 Nitro 的存储系统允许**通过统一的 API 去访问操作不同的存储后端驱动（Redis、MySQL...）的能力**，而无需关心底层实现。

### Unstorage 库

> 官网：https://unstorage.unjs.io/

**unstorage** 是 UnJS 团队开发的**通用 KV 键值存储库**，提供：

| 特性           | 说明                                 |
| :------------- | :----------------------------------- |
| **跨环境支持** | 浏览器、Node.js、Worker 环境均可运行 |
| **异步 API**   | 所有操作都是异步的                   |
| **多驱动挂载** | Unix 风格的路径挂载，可组合多个存储  |
| **自动序列化** | JSON 自动序列化/反序列化             |
| **二进制支持** | 支持原始二进制数据                   |
| **元数据支持** | 可存储类型、ETag、修改时间等         |
| **存储监听**   | 可监听数据变化                       |

### 基本概念

Nitro 内置的 Unstorage 库是一个**轻量级的通用键值抽象存储层**。它的核心价值在于**抹平不同存储方式的 API 差异**，它本身**不支持存储持久化数据**，而是**提供统一的操作方式**。

特点：

- **统一 API**：无论应用底层用的是内存、Redis、本地文件（FS）还是浏览器 localStorage，代码都是统一的 `await storage.getItem(key)`
- **自动序列化**：**允许直接存储 JSON 对象**，而其他存储后端（Redis）通常需要手动序列化
- **挂载机制**：它支持**把不同存储后端拼接在一起使用**
  - 例如：设置 `/cache` 路径存储到 Redis，设置 `/temp` 路径存储到内存中

#### 与数据库的关系

Unstorage 本身是一个**万能适配层**，它**可以连接并操作多种存储后端 Driver** ，如 Redis、MySQL...，并**统一抽象转化它们的 API**。

可以把它们的关系理解为：

- **Redis**：像一台**专用的高端冰箱**，只能制冷保鲜（内存数据库）。
- **Unstorage**：像一个**通用的电源插座适配器**，它自己不产生电，但无论你拿到的是两脚插头（Redis）、三脚插头（本地文件）、还是USB接口（浏览器存储），都能插上它取电。

核心区别如下：

| 维度         | **Unstorage**                                          | **Redis**或其他数据库                                    |
| :----------- | :----------------------------------------------------- | :------------------------------------------------------- |
| **本质**     | 抽象接口 / 适配层                                      | 具体的数据库软件                                         |
| **数据存储** | 本身不存数据，默认存在内存中，**也可以配置存到 Redis** | 数据存储在内存中，可持久化到硬盘                         |
| **运行环境** | 运行在 Node.js、浏览器等 JS 环境中                     | 独立的服务端进程                                         |
| **核心能力** | 提供统一的 API，让你用相同的方式操作不同存储           | 提供丰富的数据结构（如列表、集合、有序集合）和高性能读写 |

##### 对比原生数据库 API 的差异

- **Redis**：`redis.get('key')` → `storage.getItem('key')`
- **MySQL**：`SELECT * FROM table WHERE id = 'key'` → `storage.getItem('key')`
- **LocalStorage**：`localStorage.getItem('key')` → `storage.getItem('key')`
- ...

##### 特别说明 MySQL / SQLite

虽然 Unstorage 核心库没有官方 MySQL 驱动，但社区有实现（如 `unstorage-driver-mysql`），或者你也可以基于 `unstorage` 的驱动规范自己封装。它的设计理念就是**可以适配任何键值型存储，包括关系型数据库（将表抽象为 `key-value` 形式）**。

#### 概念总结

综上所述，Unstorage 可以理解为它是一个 **"统一抽象层（语法糖）+  驱动适配器（转换器）“**。

即 **Unstorage  库的底层会连接并适配多个存储后端（如 Redis、MySQL、Sqlite...）并抹平它们之间的 API 操作方式差异**，最终**转化为开发者上层使用的同一套操作 API  `useStorage()`**。

极大简化了服务端开发中的数据存储和读取逻辑，使连接数据库开发方式变得更简洁、统一，以此来降低开发成本。

这种设计模式在工程中非常实用：**开发环境用内存**（速度快、无需配置），**生产环境用 Redis**（持久化、共享数据），**配置文件用文件系统**——切换只需改一行配置。

### 核心 API

#### useStorage(base?) 获取存储实例

描述：Nitro 封装的函数，内部会**通过 Unstorage 库提供的`createStorage()` 函数创建一个专门用于操作数据存储的 API 对象**。

作用：获取一个**存储实例**；可用于**操作内存中存储的数据**。

参数：

- **`base`：指定数据的存储挂载点**
  - **不指定**：默认以 **`Key:Value` 键值对格式存储到内存中**
  - **指定挂载点别名**：用于**切换不同的数据存储方式和存储位置**

使用位置：可在**中间件、API 文件路由导出的 `defineEventHandler()` 函数中使用**。

```typescript
export default defineEventHandler((event) => {
    const storage = useStorage(); // 默认 KV 存储（内存）
})
```

创建了 `storage` 操作数据的对象后，可使用如下基本 API 进行数据操作：

#### 普通数据操作

> 适用于存储**普通数据、配置、JSON 格式**的数据；
>
> Unstorage 库内部会做如下操作：
>
> - **存储**：**自动通过 `JSON.stringfy()` 序列化数据**
> - **获取**：**自动通过 `JSON.parse()` 自动格式化数据**

##### 存储数据

###### setItems([{key,value}...]) 批量存储数据

作用：向挂载点位置，**批量存储数据，以数组形式传递多个 KV 键值对数据**。

参数：

- **`[{key,value}...]`：键值对数组，一个对象表示一个 KV 键值对数据**
  - **`key`：存储键**
  - **`value`：存储的数据值**

```typescript
// 批量存储数据
export default defineEventHandler(async (event) => {
  // 获取数据存储实例，内部通过 unstorage库 提供的 createStorage 方法创建
  const storage = useStorage(); // 默认以 KV 键值对形式存储到内存中。也可以指定其他挂载点，如文件系统、数据库等

  const post = await readBody(event);

  // 后台任务：不阻塞响应
  event.waitUntil(
    (async () => {
      // setItems([{key, value}...])，以数组形式存储多个键值对，一起存储到挂载点位置（内存）中
      const data = [
        { key: "admin", value: post?.admin },
        { key: "admin:role", value: post?.role },
      ];
      await storage.setItems(data); // 存储到内存中，键为 user，值为 post
    })(),
  );

  return {
    message: "success",
  };
});
```

###### setItem(key,value) 存储一个数据

作用：向挂载点位置，**存储一个 KV 键值对数据**。

参数：

- **`key`：存储键**
- **`value`：数据值**

```typescript
// 存储数据
export default defineEventHandler(async (event) => {
  // 获取数据存储实例，内部通过 unstorage库 提供的 createStorage 方法创建
  const storage = useStorage(); // 默认以 KV 键值对形式存储到内存中。也可以指定其他挂载点，如文件系统、数据库等

  const post = await readBody(event);

  // 后台任务：不阻塞响应
  event.waitUntil(
    (async () => {
      await storage.setItem("user", post); // 存储到内存中，键为 user，值为 post
    })(),
  );

  return {
    message: "success",
  };
});
```

##### 获取数据

###### getItems([key...]) 批量获取数据

作用：从挂载点位置，**批量获取 `key` 键映射的真实数据，以数组形式传递多个 key**。

```typescript
// 批量获取存储的数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  // 根据 key 键获取挂载点位置（内存）中存储的数据
  const data = await storage.getItems(["user", "admin", "role"]);

  return {
    message: "success",
    data: data || null,
  };
});
```

###### getItem(key) 获取单个数据

作用：从挂载点位置，**根据 `key` 键获取映射的真实数据**。

```typescript
// 获取存储的数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  // 根据 key 键获取挂载点位置（内存）中存储的数据
  const data = await storage.getItem("user");

  return {
    message: "success",
    data: data || null,
  };
});
```

#### 原始二进制数据操作

> 适用于存储**图片、文件、Buffer 格式**的数据；Unstorage 库内部对其**原样存储和获取**。

##### setItemRaw(key, buffer)

作用：向挂载点位置，以 **KV 键值对形式**存储一个**原始二进制数据**（Buffer、Uint8Array、ArrayBuffer）。

```typescript
// server/api/raw-example.ts
import { defineEventHandler } from 'h3'

export default defineEventHandler(async () => {
  const storage = useStorage('uploads')
  
  // 1. 存储字符串（会被当作 Buffer）
  const textBuffer = Buffer.from('Hello World')
  await storage.setItemRaw('message.txt', textBuffer)
  
  // 2. 存储 Uint8Array
  const uint8Array = new Uint8Array([72, 101, 108, 108, 111])
  await storage.setItemRaw('data.bin', uint8Array)
  
  // 3. 存储 ArrayBuffer
  const arrayBuffer = new ArrayBuffer(8)
  const view = new Uint8Array(arrayBuffer)
  view.set([1, 2, 3, 4])
  await storage.setItemRaw('binary.dat', arrayBuffer)
  
  return { success: true }
})
```

##### getItemRaw(key)

作用：从挂载点位置，**获取一个 `key` 键映射的原始二进制数据**。

```typescript
// 获取存储的原始二进制数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  // getItemRaw(key)
  const result = await storage.getItemRaw(`file:hello.txt`);
  console.log("result", result);
  // result <Buffer 48 65 6c 6c 6f 2c 20 77 6f 72 6c 64 21>

  return {
    message: "success",
    data: result,
  };
});
```

#### Meta 元数据操作

##### 元数据机制的设计

###### 什么是元数据？

元数据：**真实数据的信息描述**；如过期时间、文件类型、ETag、自定义标签等，**不是真实数据本身**。

###### 为什么需要元数据？

​	一个数据通常包含 **真实数据值** 和 **它的元信息数据**；

​	当一个数据很庞大，如果只是想要获取这个大体量数据的某些关键元信息，而非其真实数据本身时，对于每次获取它就是一个很消耗性能的事情；

​	于是，为了性能优化考虑， **Unstorage 库规定将真实数据与其元信息数据分离，分别存储到不同的介质中，并以 `key` 键关联到一起**；通过这个机制，可以让用户灵活的选择获取大体量数据的真实数据值亦或是它的元信息数据，从而降低性能消耗，减轻服务器压力。

###### 总结

Unstorage 的元数据机制正是为了解决：

1. **性能问题**：避免为获取小元信息而加载大文件
2. **灵活访问**：按需选择获取元数据或真实数据
3. **资源优化**：降低内存、带宽、IO 消耗

**核心思想**：**真实数据 和 Meta 描述元数据 分开存储，按需获取**。这是系统设计中的重要优化模式！

##### 操作 API

###### setMeta(key,options) 设置元数据

作用：向挂载点位置，**根据真实数据的`key` 键存储一个元描述信息 `options` **。

注意：要设置元数据，**必须与真实数据的 `key` 相同**。即**必须先执行 `setItem()`，后执行 `setMeta()`**，先有真实数据，后有描述信息。

```typescript
// 原始二进制数据存储
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  const file = {
    textBuffer: Buffer.from("Hello, world!"), // 存储字符串，需要转换为Buffer
    meta: {
      name: "hello.txt",
      type: "text/plain",
    },
  };

  event.waitUntil(
    (async () => {
      // setItemRaw(key, buffer) 存储真实数据
      await storage.setItemRaw(`file:${file.meta.name}`, file.textBuffer);

      // 存储真实数据相关的 meta 元数据，注意 真实数据和 meta 的 key 必须相同
      await storage.setMeta(`file:${file.meta.name}`, file.meta);
    })(),
  );

  return "success";
});
```

###### getMeta(key) 获取元数据

作用：从挂载点位置，**根据真实数据的 `key` 键获取它的元描述信息**。

```typescript
// 获取存储的原始二进制数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  const meta = await storage.getMeta(`file:hello.txt`);
  console.log("meta", meta);
  // meta { name: 'hello.txt', type: 'text/plain' }
    
  return {
    message: "success",
    data: meta,
  };
});
```

###### removeMeta(key) 删除元数据

作用：从挂载点位置，**根据真实数据的 `key` 键删除它的元描述信息**，不会影响到真实数据。

```typescript
// 删除指定真实数据 key 对应的 meta 元数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();

  await storage.removeMeta(`file:hello.txt`);
  return "success";
});
```

##### 元数据与真实数据的层次结构

如图：

```
┌─────────────────────────────────────────────────────────┐
│                     一个完整的存储条目                      │
├─────────────────────────────────────────────────────────┤
│  Key: "video:789"                                        │
├─────────────────────────────────────────────────────────┤
│  ┌──────────────┐         ┌──────────────┐             │
│  │   真实数据    │         │   元数据      │             │
│  │  (1GB 视频)   │  ←关联→  │  (2KB 信息)   │             │
│  └──────────────┘         └──────────────┘             │
│        ↓                         ↓                      │
│  setItemRaw()              setMeta()                    │
│  getItemRaw()              getMeta()                    │
└─────────────────────────────────────────────────────────┘
```

#### removeItem(key) 删除数据

作用：**从挂载点存储位置中，删除 `key` 键对应的真实数据，包括其 Meta 元数据**。

注：也可以使用**别名 `remove()` 或 `del()`**。

```typescript
// 删除存储的数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();
  const key = getQuery(event)?.key as string;
  event.waitUntil(
    (async () => {
      const result = await storage.removeItem(key);
      // storage.remove()
      // storage.del()
    })(),
  );

  return {
    message: "success",
  };
});
```

#### hasItem(key) 数据是否存在

作用：**根据 `key` 判断挂载点位置是否有映射的真实数据存在**。

```typescript
// 删除存储的数据
export default defineEventHandler(async (event) => {
  const storage = useStorage();
  const key = getQuery(event)?.key as string;
  event.waitUntil(
    (async () => {
      const hasUser = await storage.hasItem(key);
      console.log("hasUser", hasUser); // hasUser true
      if (hasUser) {
        const result = await storage.removeItem(key);
        console.log("result", result);
      }
    })(),
  );

  return {
    message: "success",
  };
});
```

#### getKeys() 获取所有键

作用：**从挂载点位置，获取存储的所有 `key` 键**。

```typescript
export default defineEventHandler(async (event) => {
  const storage = useStorage();
  event.waitUntil(
    (async () => {
      // 获取所有键
      const keys = await storage.getKeys();
      console.log("keys", keys);
      /**
      keys [ 'build:app.config.mjs',                
      'build:components.d.ts',
      'build:imports.d.ts',
      'build:nitro.json',
      'build:nuxt.d.ts',
      'build:nuxt.json',
      ...
      */
    })(),
  );

  return {
    message: "success",
  };
});

```

#### clear(base?) 清空数据

作用：**移除指定挂载点 `base` 位置的所有数据**。**未指定挂载点 `base`**，则**以调用方为准**。

注意：**Nuxt 不允许删除默认内存存储的数据**。需谨慎操作！

```typescript
export default defineEventHandler(async (event) => {
  const storage = useStorage();
  event.waitUntil(
    (async () => {
      // 清空数据，若没有指定挂载点，则删除默认内存中存储的所有数据（但删除内存中的数据这个操作是不允许的！）
      const res = await storage.clear();
      console.log("res", res);
    })(),
  );

  return {
    message: "success",
  };
});
```

#### 监听数据变化

##### watch(callback(event,key))

作用：建立一个**存储监听器**。它可以**实时监听整个挂载点位置中存储数据的变化**。当存储位置中的某个 **key  对应的数据被创建、更新或删除**时，**可以通过 `callback(event,key)` 回调函数立即获得通知**。

参数：

- **`callback(event, key)`：通知回调函数**
  - **`event`：变化的事件类型**
    - **`'add'`：新增数据**
    - **`'update'`：更新数据**
    - **`'remove'`：删除数据**
  - **`key`：变化的 `key` 键**

```typescript
const unwatch = await storage.watch((event, key) => {
   console.log(event, key); // update file:hello.txt$
   // file:hello.txt$ 是 Unstorage 库内部的别名，会为 key 后面追加一个 $ 字符
});
await unwatch();
```

##### unwatch() 停止监听

作用：**停止对当前存储挂载点的监听行为**。有两种写法：

- 使用 Unstorage 库提供的 **`unwatch()` 函数**：

```typescript
await storage.unwatch();
```

- **`watch()` 函数会返回一个对象**，该对象**可以用来停止监听**：

```typescript
const unwatch = await storage.watch((event, key) => {
   console.log(event, key);
});
await unwatch();
```

### 挂载点

#### 基本概念

Unstorage 库**本身不支持存储持久化数据**。

只有当服务端**操作数据没有指定存储挂载点时**才会**使用默认的内存存储方式**，它会**将数据以 KV 键值对的形式**暂时**存入内存**中，Web 应用**进程关闭则内存中的数据也随之消失**；

若想要**将数据持久化存储**，则需要**切换不同的存储挂载点（Redis、MySQL、文件系统...）**。

| 要点               | 说明                                     |
| :----------------- | :--------------------------------------- |
| **Unstorage 本身** | 只是一个抽象层，**不存储任何数据**       |
| **默认行为**       | 无挂载点时，使用**内存驱动**（`memory`） |
| **内存存储特点**   | KV 键值对，**进程关闭即消失**            |
| **持久化方案**     | 切换挂载点：Redis、文件系统、数据库等    |

#### 什么是挂载点？

在 Unstorage 中，挂载点是一个非常重要的概念。简单来说，它就是**一个虚拟的 “命名空间” 或 “路径前缀”**，让你能用一套API来操作多个不同的真实存储位置，而无需关心它们分别在哪。

> 就像你的电脑用 `C:`、`D:` 盘符来区分不同的硬盘一样，挂载点允许你在存储层中用 `root`、`cache`、`data` 等名字来指向内存、Redis、文件系统等不同的后端。

简单理解：**挂载点（虚拟路径别名） = 真实存储位置的路径引用（物理路径/服务地址）**。

类比理解：

| 挂载点                    | 真实存储                            |
| :------------------------ | :---------------------------------- |
| Windows 的盘符 `C:`、`D:` | 物理硬盘分区 `C:\` → `D:\`          |
| Linux 的挂载点`/mnt/data` | 物理设备`/dev/sda1` → `/mnt/data`   |
| URL 路径 `/api/users`     | 后端服务 `http://user-service:3000` |

#### 为什么需要挂载点？

Nuxt 应用可能需要处理多种数据：

- 访问量统计（存在 Redis）
- 用户上传的图片（存在本地文件系统）
- 临时的验证码（存在内存中）

如果没有挂载点，你可能需要分别记住并使用 Redis、文件系统、内存的不同 API。而有了挂载点，你可以这样做：

```typescript
// 同一个 useStorage() API，通过第一个参数指定挂载点
await useStorage('redis').getItem('visits:homepage')
await useStorage('fs').setItem('uploads/avatar.png', fileBuffer)
await useStorage('memory').setItem('sms:code:123456', '8899', { ttl: 300 })
```

抽象层次图解：

```
┌─────────────────────────────────────────────────────────┐
│                    Unstorage 抽象层                       │
│  (只提供 API 规范，不存数据，就像一个"接口"或"适配器")     │
│                                                          │
│  useStorage().getItem()                                  │
│  useStorage().setItem()                                  │
│  useStorage().hasItem()                                  │
└─────────────────────────────────────────────────────────┘
                           │
                           │ 根据挂载点路由
                           ↓
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ↓                  ↓                  ↓
   ┌────────┐        ┌─────────┐        ┌─────────┐
   │ memory │        │   fs    │        │  redis  │
   │ 驱动   │        │  驱动   │        │  驱动   │
   ├────────┤        ├─────────┤        ├─────────┤
   │ 内存    │        │ 硬盘文件 │        │ Redis   │
   │ 进程关闭 │        │ 持久化   │        │ 服务器   │
   │ 数据消失 │        │ ✅      │        │ ✅      │
   └────────┘        └─────────┘        └─────────┘
```

#### 内置挂载点

Nuxt 上层框架**默认集成**了几个**存储挂载点位置别名**，**用于访问项目中的特定目录**。提供了如下挂载点：

- 开发环境：

| 挂载点                                 | 说明                   | 访问方式                                                     | 存储位置                         |
| :------------------------------------- | :--------------------- | :----------------------------------------------------------- | -------------------------------- |
| **根存储**                             | 默认内存存储           | `useStorage()`                                               | 内存                             |
| **assets:server** \| **assets/server** | 服务器静态资源（只读） | `useStorage("assets/server")` | `useStorage("assets:server")` | `server/assets` 目录下的资源文件 |
| **自定义挂载点**                       | 通过配置或插件挂载     | `useStorage("mountName")`                                    | 按配置自定义                     |

- 构建环境：

| 挂载点    | 说明                               | 访问方式                                   | 存储位置       |
| :-------- | :--------------------------------- | :----------------------------------------- | -------------- |
| **root**  | Nitro 构建的目录                   | `useStorage('root:.output:<文件名/目录>')` | `.output/`     |
| **build** | Nitro 构建时的临时目录             | `useStorage('build:<文件名/目录>')`        | `.nitro/`      |
| **src**   | Nitro 构建时的服务端源代码临时目录 | `useStorage('src:<文件名/目录>')`          | 项目根目录 `/` |

##### assets:server | assets/server 服务器资源

> Nitro 会自动将 `assets/` 目录下的文件作为只读存储挂载。

作用：可以访问 **`server/assets` **目录下的**只读服务器静态资源**。

```typescript
/** Nitro 的预设挂载点：Nitro 引擎默认提供的存储位置别名，用于访问项目中的特定目录
 * assets:server -> server/assets，用于存放服务器端代码的静态资源文件
 */
export default defineEventHandler(async (event) => {
  const storage = useStorage("assets/server");

  // useStorage("assets/server").getItem("css/main.css"); --> 访问 server/assets 目录下的 css/main.css 文件
  const assets = await storage.getItem("css/main.css"); // 访问非二进制文件
  console.log("assets", assets);
  /*
    padding: 0;
      margin: 0;
    }

    .container {
      padding: 30px;
    }
    ...
  */
    
  const assets2 = await storage.getItemRaw("favicon.ico"); // 访问二进制文件
  // <Buffer 00 00 01 00 01 00 20 20 00 00 01 00 20 00 a8 10 00 00 16 00 00 00 28 00 00 00 20 00 00 00 40 00 00 00 01 00 20 00 00 00 00 00 00 10 00 00 13 0b 00 00 ... 4236 more bytes>
  return "success";
});
```

#### 配置挂载点

Nuxt 提供了**静态配置**与**动态配置**两种方式为项目添加**资源数据的存储挂载点**。

##### nitro 静态配置

`nuxt.config.ts` 文件提供了 **`nitro`** 选项来配置 **Nitro 引擎的相关规则**，包括存储挂载点。

> 注意：不要使用 `nitro.config.ts` 文件来配置，因为 `nuxt.config.ts` 会覆盖它。

###### serverAssets 静态资源

作用：**为 `server/assets/` 目录下的其他子目录创建只读静态资源挂载点**。可配置多个，一个对象代表一个子目录。

属性：

- **`baseName`：静态资源挂载点别名，**会**添加 `assets:` 前缀**
- **`dir`：真实的本地静态资源存储位置**

```typescript
import { resolve } from "node:path";

export default defineNuxtConfig({
  // nitro 引擎配置
  nitro: {
    // 为 server/assets/ 目录下的子目录设置静态资源挂载点
    serverAssets: [
      {
        baseName: "imgs", // 挂载点别名
        dir: resolve(process.cwd(), "./server/assets/imgs"), 
        // dir: 真实存储位置，最好使用 process.cwd() 绝对路径
      },
      // ... 可以配置多个
    ],
  },
});
```

创建的静态资源挂载点会**以 `assets:` 命名为前缀 + `baseName` 具体命名**。如 `assets:imgs` -> `server/assets/imgs`

```typescript
export default defineEventHandler(async (event) => {
  // 获取 assets:imgs 存储挂载点实例
  const assetsSImgsStorage = useStorage("assets:imgs");

  // 访问 server/assets/imgs 目录下的 code.png 文件
  const assetsServer = await assetsSImgsStorage.getItem("code.png");
  console.log(assetsServer);
  // <Buffer 00 00 01 00 00 01 00 20 00 00 00 00 00 00 10 00 00 13 0b 00 00 ... 4236 more bytes>

  // 获取 assets:server:imgs 存储挂载点的 key 键列表
  const assetsImgssKeys = await assetsSImgsStorage.getKeys();
  console.log(assetsImgssKeys); // [ 'code.png' ]
});
```

###### 持久化存储

为 Nuxt 项目配置开发与生产环境的**数据持久化存储驱动**。

> Unstorage 支持的驱动列表及其相关配置：https://unstorage.unjs.io/drivers
>
> 常用驱动列表：
>
> | 驱动              | 包名                              | 适用场景              |
> | :---------------- | :-------------------------------- | :-------------------- |
> | **memory**        | `unstorage/drivers/memory`        | 临时缓存、测试        |
> | **fs**            | `unstorage/drivers/fs`            | 本地文件系统          |
> | **redis**         | `unstorage/drivers/redis`         | 高性能缓存、会话存储  |
> | **vercel-kv**     | `unstorage/drivers/vercel-kv`     | Vercel KV 存储        |
> | **cloudflare-kv** | `unstorage/drivers/cloudflare-kv` | Cloudflare Workers KV |
> | **mongodb**       | `unstorage/drivers/mongodb`       | MongoDB 集合          |
> | **github**        | `unstorage/drivers/github`        | GitHub 仓库存储       |
> | **http**          | `unstorage/drivers/http`          | HTTP API 存储         |
> | **localstorage**  | `unstorage/drivers/localstorage`  | 浏览器本地存储        |

**storage 生产环境**

可以通过 `nuxt.config.ts` 文件提供的 **`nitro.storage`** 选项配置**持久化存储层的驱动挂载点**。该选项会在**生产环境**中生效。

参数：

- **`driver`：要使用的存储驱动，固定名称**，可通过 https://unstorage.unjs.io/drivers 查询是否支持该驱动。

> 注意：除了 `driver` 属性外，不同的存储驱动有不同的配置。

示例：

- **redis 数据库**

  ```typescript
  export default defineNuxtConfig({
    nitro: {
      // 持久化存储层挂载点
      storage: {
        // redis: 挂载点别名。unstorage 库会找到 redis 存储驱动并通过 redisDriver() 函数进行初始化连接
        redis: {
          driver: "redis", // 存储驱动
          host: "localhost", // 主机
          port: 6379, // 端口
          password: "", // 密码
          db: 0, // redis 数据库索引
        },
      },
    },
  });
  ```

  访问使用：

  ```typescript
  // 操作 redis
  export default defineEventHandler(async (event) => {
    // 获取 redis 存储驱动实例
    const redis = useStorage("redis");
  
    // 统一使用 API 对 redis 数据库进行操作
    await redis.setItem("test", "hello world", { ttl: 5 }); // 存储一个 键值对，并设置过期时间为 1000 秒
    const value = await redis.getItem("test"); // 获取键为 test 的值
    console.log(value); // 输出: hello world
    return "success";
  });
  ```

- **fs 文件系统**

  ```typescript
  import { resolve } from "node:path";
  
  export default defineNuxtConfig({
    nitro: {
      // 持久化存储层挂载点
      storage: {
        // 挂载点别名
        fs: {
          driver: "fs", // 存储驱动
          base: resolve(process.cwd(), "./server/db"), // 真实存储位置
        },
      },
    },
  });
  ```

  访问使用：

  ```typescript
  // 操作本地文件系统存储
  export default defineEventHandler(async (event) => {
    // 获取 fs 存储驱动实例
    const fs = useStorage("fs");
  
    // 统一使用 API  对文件系统进行操作
    // 如果 /server/db 目录不存在，则会自动创建
    await fs.setItem("test.json", { message: "hello world" }); // 存储一个 JSON 对象，并自动序列化
    const value = await fs.getItem("test.json"); // 获取键为 test.json 的值
    console.log(value); // 输出: { message: 'hello world' } 
    return "success";
  });
  ```

**devStorage 开发环境**

可以通过 `nuxt.config.ts` 文件提供的 **`nitro.devStorage`** 选项配置**持久化存储层的驱动挂载点**。该选项会在**开发环境**中生效。

特点：

- **与 `storage` 生产环境的挂载点必须同名**，表示**根据不同环境选择不同的存储驱动**
- 若**只设置了 `storage`，则以 `storage` 为准**

> 如下：开发环境使用 `fs` 文件系统，生产环境使用 `redis` 内存数据库。

```typescript
export default defineNuxtConfig({
  nitro: {
    storage: {
      db: { driver: "redis", host: "prod.example.com" }
    },
    devStorage: {
      db: { driver: "fs", base: "./.data/db" }  // 开发时用文件存储
    }
  }
})
```

##### Plugin 插件动态配置

由于静态配置会导致**构建时存储路径固化**，产生**多环境部署问题**，所以推荐使用 Nitro 提供的 **Plugins 插件来动态配置存储驱动**，它会在服务器启动时自动注册并运行。

###### runtimeConfig 运行时配置

为了保护**数据库存储驱动的配置私密问题**，可将其必需配置定义在 **`nuxt.config.ts` 文件提供的  `runtimeConfig` 运行时配置**的**私有属性**中，**只允许服务器访问**。

作用：**只在服务器运行期间才能通过 `useRuntimeConfig()` 函数访问的配置**。

- 私有属性：**定义在 `public` 属性之外的都为私有属性**

```typescript
import { resolve } from "node:path";

export default defineNuxtConfig({
  // 运行时配置，可以通过 useRuntimeConfig() 获取
  runtimeConfig: {
    // 私有属性，只能在服务端访问
    database: {
      redis: {
        driver: "redis", // 存储驱动挂载点别名
        host: "localhost", // 主机
        port: 6379, // 端口
        password: "", // 密码
        db: 0, // redis 数据库索引
      },
      fs: {
        driver: "fs",
        base: resolve(process.cwd(), "./server/db"), // 真实存储位置
      },
    }
  },
});
```

###### defineNitroPlugin(callback(app))

​	Nitro 提供了 **`defineNitroPlugin(callback(app))`** 全局函数来**为 Nitro 引擎添加插件配置**，它接收一个 `callback()` 回调函数，这个回调函数会**在 Nitro 引擎启动时注册并运行**。

​	在回调函数内部使用 Unstorage 库提供的 `mount()` 函数来动态挂载存储驱动，这样当服务器启动时便可以连接到存储驱动了。

###### storage.mount(name, driver) 动态挂载函数

Unstorage 库提供了 **`mount(name, driver)`** 函数，用来**动态挂载某个存储驱动**。

描述：需先**通过 `useStorage()`** 获取默认实例后，由**默认实例**来调用。

参数：

- **`name`：存储挂载点别名**，用于其他地方的 `useStorage()` 访问挂载点

- **`driver`：存储驱动初始化函数**
  - 由 Unstorage 提供初始化函数，可通过 https://unstorage.unjs.io/drivers 查看相关存储驱动的详细配置
    - 例如：redisDriver（Redis 存储驱动），需要先安装 **`ioredis`**  库、**`@types/ioredis`** 类型声明库

`server/plugins/storage.ts` 插件动态配置：

```typescript
import redisDriver from "unstorage/drivers/redis";

// 全局服务器插件：配置 redis 并连接
export default defineNitroPlugin((app) => {
  // 获取默认存储实例
  const storage = useStorage();

  // 读取 runtimeConfig 运行时配置，获取 redis 配置
  const config = useRuntimeConfig();

  // 动态挂载 redis 驱动
  if (config.database.redis) {
    storage.mount(
      config.database.redis.driver,
      redisDriver({
        // base: 'user', // key 键名前缀，会以 user:<key> 作为键名存储到 redis 中
        host: config.database.redis.host,
        port: config.database.redis.port,
        password: config.database.redis.password,
        db: config.database.redis.db,
      }),
    );
  }
});
```

> 关于 `base` 前缀：会以 `user:` + `setItem()` 存入的键名组成一个完整的键名，存入 Redis 数据中。
>
> 在 Redis 数据库中，也**以文件树的形式定义数据层次结构**，跟Nuxt 的挂载点 `key`一样，**以 `:` 作为分隔符**。
>
> 如下：
>
> ![](media/Redis 文件树.png)

`server/api/hello.post.ts` 请求访问：

```typescript
// 操作 redis
export default defineEventHandler(async (event) => {
  // 获取 redis 存储驱动实例
  const redis = useStorage("redis");

  // 统一使用 API 对 redis 数据库进行操作
  await redis.setItem("test", "hello world", { ttl: 5 }); // 存储一个 键值对，并设置过期时间为 1000 秒
  const value = await redis.getItem("test"); // 获取键为 test 的值
  console.log(value); // 输出: hello world
  return "success";
});
```

### Key 键底层机制

> Nuxt 存储层的内部机制

#### 描述

​	在 Nuxt 项目启动时，会事先通过 `npm run build` 构建项目源码，并将构建产生的 `.output/` 、`src/`、`.nitro/` 临时目录放在 Node.js 环境中运行来启动开发环境服务。

​	此时，Nuxt 会为**项目构建过程中产生的`.output` 真实构建源代码 、`src` 服务器源代码、`build` 临时目录和 开发者自行建立的 `assets` 静态资源目录创建内置预设的挂载点，并作为只读静态资源存储**。

```
.output/ 目录 			→ root 挂载点
.nitro/ 目录 				→ build 挂载点
src/ 目录 				→ src 挂载点
server/assets/ 目录 		→ assets:server 挂载点
```

​	之后会**递归式遍历这些目录的深层子目录文件**，通过**以 `<挂载点别名>:<子目录>...:<文件>` 的形式创建对应的内置 `key` 键**，用于其他地方索引访问读取。

​	在**通过 `useStorage(`<挂载点别名>`).getItem(`<子目录>...:<文件>`)` 访问真实静态资源文件**时，Nuxt4 会**以 `:` 作为分隔符转化为 `/` 目录符进行对具体文件的路径查找**。

Key 键命名的设计变更：

- Nuxt3：`<挂载点别名>/<子目录>.../<文件>`
- Nuxt4：`<挂载点别名>:<子目录>...:<文件>`

#### 构建过程

```
Nuxt 构建过程
    ↓
生成目录
    ├── .output/          → root 挂载点
    ├── src/ (项目源码)    → src 挂载点  
    ├── build/ (临时)      → build 挂载点
    └── assets/           → assets:server 挂载点
    ↓
递归遍历，建立 Key 索引
    ↓
<挂载点>:<子目录>:<文件>     → 内置 key 键，存储到内存中，可通过 useStorage().getKeys('') 访问
```

#### 获取内置 `key` 键

> 这些内置的 `key` 键可以通过 **`useStorage().getKeys('')`** 输出获取：

```typescript
const storageRoot = useStorage();
const keys = await storageRoot.getKeys();
/*
[ 
   // ---> server/assets/ 静态资源目录及其子文件  (开发者建立)
  'assets:templates:index.vue',
  'assets:server:favicon.ico',
  'assets:server:templates:index.vue',
  'assets:server:css:main.css',
  ...
  
  // ---> build/ 临时构建目录及其子文件	 (构建过程建立)
  'build:app.config.mjs',
  'build:components.d.ts',
  'build:imports.d.ts',
  'build:nitro.json',
  'build:nuxt.d.ts',
  'build:nuxt.json',
  ...
  
  // ---> .output/ 构建目录及其子文件	 (构建过程建立)
  'root:.gitignore',
  'root:nuxt.config.ts',
  'root:package.json',
  'root:pnpm-lock.yaml',
  'root:README.md',
  'root:tsconfig.json',
  'root:public:favicon.ico',
  'root:public:robots.txt',
  'root:.nuxt:app.config.mjs',
  'root:.nuxt:tsconfig.app.json',
  'root:.nuxt:tsconfig.json',
  "root:app:pages:notice:index.vue",
  "root:app:pages:user:index.vue",
  "root:server:api:admin.ts",
  "root:server:api:authUser.ts",
  ...
  
  // ---> src/ 服务器源代码目录及其子文件	 (构建过程建立)
  "src:assets:favicon.ico",
  "src:assets:css:main.css",
  "src:assets:templates:index.vue",
  "src:api:admin.ts",
  "src:api:authUser.ts",
  "src:api:cookie.ts",
  "src:api:error.ts",
  "src:api:header.ts",
  ...
]
*/
```

## 插件

Nitro 引擎提供了插件，用于**扩展服务端 Nitro 引擎的运行时行为**。

Nuxt 规定插件放在 **`server/plugins/`** 目录下，会自动扫描该目录，并**在 Nitro 引擎启动时注册并运行**，为 Nitro 引擎**扩展全局能力**。

### 与客户端插件的区别

| 特性             | 客户端插件 (`app/plugins/`)                  | 服务器插件 (`server/plugins/`)                      |
| :--------------- | :------------------------------------------- | :-------------------------------------------------- |
| **存放位置**     | `app/plugins/`                               | `server/plugins/`                                   |
| **运行环境**     | Vue 应用（浏览器/服务端渲染）                | Nitro 服务器（Node.js）                             |
| **执行时机**     | Vue 应用初始化时                             | Nitro 服务器启动时                                  |
| **主要用途**     | 注册 Vue 组件、添加全局工具、添加路由钩子... | API 请求拦截、数据库连接、存储驱动挂载、钩子注册... |
| **注册方式**     | 自动扫描（ **`defineNuxtPlugin`**）          | 自动扫描（**`defineNitroPlugin`**）                 |
| **访问 DOM**     | ✅ 可以                                       | ❌ 不可以                                            |
| **访问文件系统** | ❌ 不可以                                     | ✅ 可以                                              |
| **访问数据库**   | ❌ 不可以                                     | ✅ 可以                                              |

### server/plugins 目录结构

服务器插件**从 `plugins/` 目录自动注册**，并在首次 Nitro 初始化时同步运行（**按文件名顺序**）。

```
server/
├── plugins/
│   ├── database.ts        # 数据库连接插件
│   ├── storage.ts         # 存储挂载插件
│   ├── redis.ts           # Redis 连接插件
│   ├── auth.ts            # 认证插件
│   └── logger.ts          # 日志插件
```

如果**插件定义在其他目录**，可以通过 `nuxt.config.ts` 提供的 **`nitro.plugins`** 选项来**手动注册**：

```typescript
export default defineNuxtConfig({
  nitro: {
    plugins: ['my-plugins/hello.ts']
  }
})
```

### defineNitroPlugin(callback(nitroApp)) 插件处理器

Nitro 引擎提供了 `defineNitroPlugin()` 全局函数用于声明一个服务器插件。

作用：**声明一个服务器插件**，并接收一个 **`callback()` 回调函数编写插件逻辑**，该回调函数会在**插件注册时运行**。

参数：

- **`callback(nitroApp)`**：**插件回调函数，定义插件逻辑**
  - **`nitroApp`：Nitro 引擎实例**，可以通过访问它来实现 **API 请求拦截、全局服务器错误处理、hook 生命周期钩子注册**...
    - **`captureError`：抛出全局服务器错误函数**
    - **`h3App`：内置 `h3` HTTP 库的实例**
    - **`hooks`：事件钩子注册实例**
    - **`router`：全局路由拦截**

```typescript
export default defineNitroPlugin((nitro) => {
  const { captureError, h3App, hooks, router } = nitro;
});
```

#### captureError 错误处理

在 `defineNitroPlugin` 中使用 `captureError` 主要用于**捕获插件初始化阶段的错误**，避免因某个插件初始化失败导致整个服务器无法启动。

##### 语法

```typescript
export default defineNitroPlugin((nitro) => {
  const { captureError } = nitro;
  try {
      // ... 插件初始化逻辑
  } catch(error) {
      // 捕获错误，记录日志
      captureError(error, { event, <其他自定义属性...> }) // event: 原始请求事件对象
  }
});
```

特性：

- 用于处理一些**非致命错误**或**异步错误**
- **不会影响后续代码执行**，而是抛出一个用户不可见的错误

使用场景：用于当插件出现错误时的**降级处理**，Nuxt 应用即使某些服务（如数据库、Redis）暂时不可用，也能以降级模式继续运行！

##### 核心原则

1. **永远不要让插件抛出未捕获的错误**（会导致服务器启动失败）
2. **使用 `captureError` 记录错误，然后优雅降级**
3. **在 `nitroApp` 中记录降级状态，供健康检查使用**
4. **区分必需插件和可选插件**，采用不同的降级策略

##### 与 createError() 的区别

| 特性                 | `captureError`       | `createError`        |
| :------------------- | :------------------- | :------------------- |
| **是否中断后续执行** | ❌ 不中断             | ✅ 中断并返回错误     |
| **主要用途**         | 记录错误，继续执行   | 返回错误响应         |
| **用户可见**         | 不可见（内部日志）   | 可见（返回给客户端） |
| **适用场景**         | 非致命错误、后台任务 | 业务错误、权限错误   |

##### 示例

```typescript
// server/plugins/database.ts
export default defineNitroPlugin(async (nitroApp) => {
  const { captureError } = nitroApp;
  try {
    const db = await connectToDatabase()
    nitroApp.db = db
    console.log('✅ 数据库连接成功')
  } catch (error) {
    // 捕获错误，记录日志
    captureError(error, {
      context: { plugin: 'database', operation: 'connect' }
    })
    // -> 不中断，代码继续执行
    // 设置降级状态
    nitroApp.db = null
    nitroApp.dbStatus = 'failed'
    console.error('❌ 数据库连接失败，服务以降级模式运行')
  }
})
```

#### Nitro 服务器端运行时钩子

Nitro 引擎实例提供的 `hooks` 是 Nitro 服务器的**生命周期钩子系统**，允许**通过插件在服务器不同生命周期阶段（启动、请求、关闭）注入自定义逻辑**。

##### 核心概念

- Hooks：Nitro 服务器生命周期事件点
- 执行时机：**服务器启动时注册，事件触发时执行**
- 主要用途：日志、监控、错误处理、请求拦截...

##### hooks.hook() 注册钩子

在 `defineNitroPlugin()` 函数中接收的 **`nitroApp.hooks`** 属性提供了一个 **`hook()`** 函数，它用于**注册 Nitro 引擎运行时钩子及回调函数**。

语法：

```typescript
export default defineNitroPlugin((nitroApp) => {
    nitroApp.hooks.hook('<事件名>', <回调函数>)
})
```

###### 常用钩子事件

Nitro 提供了如下常用的运行时钩子事件：

- 服务器生命周期：

| 事件名  | 触发时机         | 参数             | 用途               |
| :------ | :--------------- | :--------------- | :----------------- |
| `close` | 服务器关闭时     | `nitroApp`       | 清理资源、关闭连接 |
| `error` | 发生未捕获错误时 | `error`, `event` | 错误日志、上报     |

> 参数：
>
> - **`nitroApp`：Nitro 引擎实例**
> - **`error`：错误对象**
> - **`event`：原始请求事件对象**

- 请求生命周期：

| 事件名            | 触发时机                 | 参数                | 用途                 |
| :---------------- | :----------------------- | :------------------ | :------------------- |
| `request`         | 收到 HTTP 请求时         | `event`             | 请求日志、性能监控   |
| `beforeResponse`  | 发送响应前               | `event`,`response`  | 修改响应、添加头信息 |
| `afterResponse`   | 响应发送后               | `event`, `response` | 清理、审计日志       |
| `render:response` | HTML 页面 SSR 渲染完成后 | `response`, `event` | 修改 HTML 响应       |

> 参数：
>
> - **`event`：原始请求事件对象**
> - **`response`：响应对象**
>   - **`body`：响应体**

###### 示例

- 请求过程处理：

  ```typescript
  /* 请求生命周期钩子 */
  export default defineNitroPlugin((nitroApp) => {
    // 收到 HTTP 请求时触发
    nitroApp.hooks.hook("request", (event) => {
      console.log(`📥 收到 HTTP 请求: ${event.method} ${event.path}`);
      // 📥 收到 HTTP 请求: POST /api/storage/mount/redis
  
      // event: 原始请求事件对象，可传递给后续执行的其他 defineEventHandler(event) 事件处理器（API 路由、服务器中间件）接受并使用
      event.context.requestStartTime = new Date().getTime();
    });
  
    // 发送 HTTP 响应之前触发
    nitroApp.hooks.hook("beforeResponse", (event, response) => {
      // 拦截响应体，并追加属性
      if (response?.body) {
        (response?.body as any).status = 200;
      }
    });
  
    // 发送 HTTP 响应之后触发
    nitroApp.hooks.hook("afterResponse", (event, response) => {
      const duration = `${new Date().getTime() - new Date(event.context.requestStartTime).getTime()}ms`;
      console.log(
        `📤 已发送响应: ${event.method} ${event.path} ${(response as any).status || 200} 耗时: ${duration}`,
      );
      // 📤 已发送响应: POST /api/storage/mount/redis 200 耗时: 30ms
    });
  });
  ```

- 优雅关闭：

  ```typescript
  // server/plugins/graceful-shutdown.ts
  export default defineNitroPlugin((nitroApp) => {
    let activeConnections = 0
    
    // 追踪连接
    nitroApp.hooks.hook('request', (event) => {
      activeConnections++
      const { res } = event.node
      
      res.on('finish', () => activeConnections--)
      res.on('close', () => activeConnections--)
    })
    
    // 优雅关闭
    nitroApp.hooks.hook('close', async () => {
      console.log(`等待 ${activeConnections} 个连接完成...`)
      
      // 等待现有连接完成（最多 30 秒）
      if (activeConnections > 0) {
        await new Promise((resolve) => {
          const interval = setInterval(() => {
            if (activeConnections === 0) {
              clearInterval(interval)
              resolve(null)
            }
          }, 100)
          
          // 30 秒超时
          setTimeout(() => {
            clearInterval(interval)
            console.warn('强制关闭，仍有连接未完成')
            resolve(null)
          }, 30000)
        })
      }
      
      // 关闭数据库连接
      if (globalThis.dbConnection) {
        await globalThis.dbConnection.close()
      }
      
      // 关闭 Redis 连接
      if (globalThis.redisClient) {
        await globalThis.redisClient.quit()
      }
      
      console.log('✅ 服务器已优雅关闭')
    })
  })
  ```

- 错误追踪与上报：

  ```typescript
  // 生命周期钩子插件
  export default defineNitroPlugin((nitroApp) => {
    // 服务器发生未捕获错误时触发
    nitroApp.hooks.hook("error", (error, event) => {
      // 记录错误
      console.log({
        level: "error",
        message: error.message,
        stack: error.stack,
        path: event.event?.path,
      });
  
      // 上报到错误追踪服务
      nitroApp.captureError(error, {
        event: event.event,
        context: {
          timestamp: Date.now(),
        },
      });
    });
  });
  ```

- HTML 响应处理（SSR）：当请求的页面完成 SSR 渲染时，可以拦截 HTML 响应体，并追加内容

  ```typescript
  export default defineNitroPlugin((nitroApp) => {
    // SSR 渲染完成时触发; 当请求的页面完成 SSR 渲染时，可以拦截 HTML 响应体，并追加内容
    nitroApp.hooks.hook("render:response", async (response, event) => {
      // 只处理 HTML 响应
      if ((response?.headers as any)["content-type"]?.includes("text/html")) {
        let html = response.body;
  
        // 注入 Google Analytics
        if (process.env.NODE_ENV === "production") {
          const gaScript = `
            <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXX"></script>
            <script>
              window.dataLayer = window.dataLayer || [];
              function gtag(){dataLayer.push(arguments);}
              gtag('js', new Date());
              gtag('config', 'G-XXXXXX');
            </script>
          `;
          html = html.replace("</head>", `${gaScript}</head>`);
        }
  
        // 注入性能标记
        const perfMark = `
          <script>
            console.log('SSR 渲染完成', { path: '${event.event.path}' })
          </script>
        `;
        html = html.replace("</body>", `${perfMark}</body>`);
  
        response.body = html;
      }
    });
  });
  ```

##### 钩子执行顺序

```
服务器启动
    ↓
┌─────────────────────────────────┐
│         请求到达                  │
│    ↓                             │
│ request 钩子                      │
│    ↓                             │
│ 路由匹配                          │
│    ↓                             │
│ 中间件执行                         │
│    ↓                             │
│ 路由处理器执行                      │
│    ↓                             │
│ beforeResponse 钩子               │
│    ↓                             │
│ 响应发送                          │
│    ↓                             │
│ afterResponse 钩子                │
└─────────────────────────────────┘
    ↓
close 钩子（服务器关闭时）
```

##### 统一处理最佳实践

通过在 `plugins/` 创建 `index.ts` 统一处理函数，导入 `utils/` 目录下的其他插件，统一处理：

```typescript
// server/plugins/index.ts - 统一管理
import logger from './utils/logger'
import security from './utils/security'
import errorHandler from './utils/error-handler'

export default defineNitroPlugin(async (nitroApp) => {
  // 按顺序注册
  await logger(nitroApp)      // 日志最先
  await security(nitroApp)    // 安全头
  await errorHandler(nitroApp) // 错误处理最后
  
  console.log('✅ 所有钩子注册完成')
})
```

#### useNitroApp() 全局属性共享

Nuxt 提供的用于访问 Nitro 引擎实例的全局组合式函数。

作用：返回一个 **Nitro 引擎实例**，通过它可以**在整个服务器上下文环境中访问来自插件为 Nitro 引擎添加的一些全局属性/方法**。

##### 与插件的 nitroApp 对比

`defineNitroPlugin(callback(nitroApp))` 接收的 `nitroApp` 参数与 `useNitroApp()` 函数两者**返回的值是一致的**，都用来**获取 Nitro 引擎实例**，只是**使用环境不同**而已。

- `useNitroApp()`：可以在**任意地方**获取 Nitro 引擎实例并使用
- `defineNitroPlugin(callback(nitroApp))` 的 `nitroApp`：**只能在插件中**接收并访问使用

使用场景：以单例模式共享资源，**通过插件为 `nitroApp` 添加全局属性，然后在其他地方通过 `useNitroApp()` 访问**。

##### 示例

- 插件添加 Nitro 上下文属性

```typescript
export default defineNitroPlugin((nitroApp) => {
  // nitroApp 就是 useNitroApp() 返回的实例
  const time = `The Nitro Server Open Time in [${new Date().toLocaleString()}]`;

  // 往 Nitro 引擎上下文添加全局属性
  (nitroApp as any).openTime = time;
  console.log("Nitro 应用已启动");
});
```

> 插件会在服务器构建完毕启动的那一刻就注册运行：
>
> ![](media/服务器插件的执行时机.png)

- API 中间件通过 `useNitroApp()` 访问 Nitro 上下文属性，还可以通过中间件传递给其他事件处理器使用

```typescript
export default defineEventHandler((event) => {
  const nitroApp = useNitroApp();

  // 由中间件传递给其他中间件和API路由处理器使用
  event.context.$serverOpenTime = (nitroApp as any).openTime;
  console.log(event.context.$serverOpenTime);
  // The Nitro Server Open Time in [2026/4/7 21:55:19]
});
```

### 使用场景

#### 存储挂载插件

```typescript
// server/plugins/storage.ts
import fsDriver from 'unstorage/drivers/fs'
import redisDriver from 'unstorage/drivers/redis'

export default defineNitroPlugin(() => {
  const storage = useStorage()
  
  // 挂载文件系统存储
  storage.mount('uploads', fsDriver({
    base: './public/uploads'
  }))
  
  // 生产环境使用 Redis
  if (process.env.NODE_ENV === 'production') {
    storage.mount('cache', redisDriver({
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT || '6379'),
      password: process.env.REDIS_PASSWORD
    }))
  } else {
    // 开发环境使用内存存储
    storage.mount('cache', fsDriver({
      base: './.cache'
    }))
  }
  
  console.log('✅ 存储挂载完成')
}
```

#### 数据库连接插件

```typescript
// server/plugins/database.ts
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'

export default defineNitroPlugin(async () => {
  const client = postgres(process.env.DATABASE_URL!)
  const db = drizzle(client)
  
  // 将 db 实例挂载到 nitroApp 上，供其他地方使用
  const nitroApp = useNitroApp()
  nitroApp.db = db
  
  console.log('✅ 数据库连接成功')
})
```



## nitro.config.ts 运行时配置

**Nitro 服务器引擎的专属配置文件**，用于在将 Nitro 作为独立框架使用时，或在 Nuxt 项目中对 Nitro 进行更精细的定制。

### 与 nuxt.config.ts 的关系

| 对比维度     | `nuxt.config.ts`                     | `nitro.config.ts`                    |
| :----------- | :----------------------------------- | :----------------------------------- |
| **所属框架** | Nuxt 框架的主配置文件                | Nitro 服务器的专用配置文件           |
| **配置范围** | 包含 Nuxt 和 Nitro 的全部配置        | 仅配置 Nitro 服务器相关内容          |
| **使用场景** | **Nuxt 项目中的标准方式**            | Nitro 独立项目，或需要覆盖默认配置时 |
| **写法**     | `defineNuxtConfig({ nitro: {...} })` | `defineNitroConfig({...})`           |
| **优先级**   | Nuxt 项目中使用 `nuxt.config.ts`     | 会读取 `nitro.config.ts` 并合并配置  |

#### 注意点

在 Nuxt 项目中，`nuxt.config.ts` 是配置的“唯一真理来源”，**`nitro.config.ts` 的配置会被 Nuxt 覆盖或忽略。**

所以，若想要**配置 Nitro 引擎的规则，应该选择通过 `nuxt.config.ts` 文件来实现**。

- 配置加载优先级：

```
1. nuxt.config.ts (nitro 字段)  ← 优先级最高，会覆盖其他配置
2. nitro.config.ts              ← 可能被读取，但会被上面的覆盖
3. package.json (nitro 字段)    ← 优先级最低
```

### 自定义路由规则

你可以在 **`nitro.config.ts`** 或 **`nuxt.config.ts`** 文件中使用 **`routeRules`** 选项**设置路由规则**。

两者作用基本一致，最终都作用于同一个 Nitro 引擎的底层路由系统；可以将它们看作是**同一份配置，只是放在了不同的地方**。

- `nuxt.config.ts`：

```typescript
export default defineNuxtConfig({
  nitro: {
      routeRules: {
        // 首页于构建时预渲染
        '/': { prerender: true },
        // 产品页面按需生成，后台重新校验，缓存直到 API 响应变化
        '/products': { swr: true },
        // 产品详情页按需生成，后台重新校验，缓存 1 小时（3600 秒）
        '/products/**': { swr: 3600 },
        // 博客首页按需生成，后台重新校验，CDN 缓存 1 小时（3600 秒）
        '/blog': { isr: 3600 },
        // 博客文章页按需生成一次，直到下一次部署，CDN 缓存
        '/blog/**': { isr: true },
        // 管理后台仅客户端渲染
        '/admin/**': { ssr: false },
        // API 路由加上跨域请求头
        '/api/**': { cors: true },
        // 旧页面重定向
        '/old-page': { redirect: '/new-page' },

        // proxy 反向代理，解决接口跨域问题，或在开发时将 API 请求代理到后端服务
        '/api/**': { proxy: 'http://localhost:4000/api/**' },
        // 接口缓存一小时
        '/api/**': { cache: { maxAge: 60 * 60 } },
      }
  }
})
```

- `.nitro.config.ts`：

```typescript
export default defineNitroConfig({
  routeRules: {
    // 首页于构建时预渲染
    '/': { prerender: true },
    // 产品页面按需生成，后台重新校验，缓存直到 API 响应变化
    '/products': { swr: true },
    // 产品详情页按需生成，后台重新校验，缓存 1 小时（3600 秒）
    '/products/**': { swr: 3600 },
    // 博客首页按需生成，后台重新校验，CDN 缓存 1 小时（3600 秒）
    '/blog': { isr: 3600 },
    // 博客文章页按需生成一次，直到下一次部署，CDN 缓存
    '/blog/**': { isr: true },
    // 管理后台仅客户端渲染
    '/admin/**': { ssr: false },
    // API 路由加上跨域请求头
    '/api/**': { cors: true },
    // 旧页面重定向
    '/old-page': { redirect: '/new-page' },
      
	// proxy 反向代理，解决接口跨域问题，或在开发时将 API 请求代理到后端服务
    '/api/**': { proxy: 'http://localhost:4000/api/**' },
    // 接口缓存一小时
    '/api/**': { cache: { maxAge: 60 * 60 } },
  }
})
```

# 全局环境

通过**集成 Vue 前端框架、Nitro 服务器**引擎各自实现了**客户端**与**服务端**的能力，并封装它们的整体实现逻辑，**统一由 Nuxt 部署管理**。

Nuxt 在上层应用中不仅有自己的生命周期、还支持各种全局能力，如全局模块、全局配置...。

## 全局目录结构

```
Nuxt 项目根目录/
├── public/                    # 全局静态资源（直接映射到 /）
├── nuxt.config.ts             # 全局配置（覆盖客户端+服务端）
│ 
├── app/                       # 应用层（Vue 框架）
│   ├── pages/                 # 页面路由
│   ├── layouts/               # 页面布局
│   ├── middleware/            # 路由中间件（客户端）
│   ├── plugins/               # 客户端插件
│   ├── composables/           # 组合式函数（自动导入）
│   ├── components/            # 组件（自动导入）
│   ├── utils/                 # 工具函数
│   ├── assets/                # 静态资源（需 vite/ webpack 构建处理）
│   └── app.vue                # 应用入口
│   └── error.vue			   # 错误页面
│	└── app.config.ts          # 客户端配置（仅客户端）
│
└── server/                    # 服务端层（Nitro 引擎）
    ├── api/                   # API 端点（/api/*）
    ├── routes/                # 自定义路由
    ├── middleware/            # 服务端中间件
    ├── plugins/               # Nitro 插件
    ├── utils/                 # 服务端工具函数
    └── assets/                # 服务端静态资源
    └── nitro.config.ts        # 服务端配置（仅 Nitro）
```

### 配置文件层级

- **`nuxt.config.ts` 全局配置**：

```typescript
// nuxt.config.ts - 优先级最高，覆盖一切
export default defineNuxtConfig({
  // 影响客户端 + 服务端
  app: { /* 客户端配置 */ },
  nitro: { /* 服务端配置 */ },
  runtimeConfig: { /* 运行时配置 */ }
})
```

- **`app.config.ts` 客户端配置**：

```typescript
// app.config.ts - 仅客户端，会覆盖 nuxt.config.ts 的 appConfig 选项
export default defineAppConfig({
  title: 'My App',
  theme: { primary: '#00dc82' }
})
```

- **`nitro.config.ts`：服务端配置**：

```typescript
// nitro.config.ts - 仅服务端，可被 nuxt.config.ts 覆盖
export default defineNitroConfig({
  preset: 'node-server',
  serverAssets: [...]
})
```

### 架构关系图

```
┌─────────────────────────────────────────────────────────┐
│                    nuxt.config.ts                       │
│                 （Nuxt 全局配置，覆盖一切）                 │
└─────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           ↓                               ↓
┌──────────────────────┐      ┌──────────────────────┐
│    app.config.ts     │      │   nitro.config.ts    │
│   （客户端配置）       │      │   （服务端配置）       │
└──────────────────────┘      └──────────────────────┘
           ↓                               ↓
┌──────────────────────┐      ┌──────────────────────┐
│      app/ 目录       │      │     server/ 目录      │
│   （Vue 应用层）      │      │   （Nitro 服务层）     │
│                      │      │                      │
│ • pages/             │      │ • api/               │
│ • layouts/           │      │ • routes/            │
│ • components/        │      │ • middleware/        │
│ • composables/       │      │ • plugins/           │
│ • plugins/           │      │ • utils/             │
│ • middleware/        │      │ • assets/            │
└──────────────────────┘      └──────────────────────┘
           ↓                               ↓
    客户端（浏览器）                  服务端（Node.js）
```

**配置优先级**：`nuxt.config.ts` > `app.config.ts` / `nitro.config.ts`

## Nuxt 应用生命周期

Nuxt 应用的整个生命周期分为服务器端与客户端两部分：

### 服务器端

在服务器端上，每个**初始请求**都会执行以下步骤：

步骤 1、**启动 Nitro 服务器引擎**，首先**执行 `/server/plugins/` 目录下的服务器插件**，这些插件**只会执行一次**。

> 通常这一步的插件主要用于：
>
> - 捕获和处理应用程序级错误。
> - 注册 Nitro 关闭时执行的钩子。
> - 注册请求生命周期事件的钩子，如修改响应。

步骤 2、**执行 Nitro 服务器中间件**：

​	初始化 Nitro 服务器后，会**为每个请求执行一次 `server/middleware/` 目录下的 Nitro 服务器中间件**。

步骤 3、**初始化 Nuxt 应用**：

1. **创建 Vue 和 Nuxt 实例**
2. **执行 `app/plugins/` 目录下的服务器插件，包括 `xx.ts` 通用无后缀插件 和 `xx.server.ts` 后缀插件**
3. **触发 `app:created` Vue 应用实例创建钩子**

步骤 4、**页面级 validate 路由验证**：

​	在初始化插件后、路由中间件执行之前，会**执行一次每个页面中 `definePageMeta()` 函数定义的 `validate` 方法**，若路由验证失败，则终止本次请求。

步骤 5、**执行 Nuxt 应用中间件**：

​	执行 **`app/middleware`** 目录下的全局、匿名、命名路由中间件。可通过 `import.meta.server` 区分代码执行环境。

步骤 6、**渲染页面和组件，获取数据**：

- 渲染组件树
- **执行 `useFetch` / `useAsyncData` 获取数据**
- 注意：SSR 期间不执行 `onMounted` 等客户端生命周期钩子

步骤 7、**生成 HTML 输出**：

- **结合渲染结果与 `unhead`（动态 `<head/>` 头部标签）的设置生成完整 HTML**
- 触发 `app:rendered` 渲染完成钩子
- 触发 Nitro 的 `render:html` 钩子，可在此操作生成的 HTML。（注入额外的脚本或修改元标签）
- **将 HTML 与数据发送到客户端**

时序图示：

![](media/服务器端生命周期时序图.png)

### 客户端（浏览器）

无论选择哪种 Nuxt 模式，生命周期的这一部分都完全在浏览器中执行。

步骤 1、**初始化 Nuxt 应用**：

1. **执行 `app/plugins/` 目录下的服务器插件，包括 `xx.ts` 通用无后缀插件 和 `xx.client.ts` 后缀插件**
2. **触发 `app:created` Vue 应用实例创建钩子**

步骤 2、**页面级 validate 路由验证**：与服务器端相同

步骤 3、**执行 Nuxt 应用中间件**：

​	执行 **`app/middleware`** 目录下的全局、匿名、命名路由中间件。可通过 `import.meta.client` 区分代码执行环境。

步骤 4、**挂载 Vue 应用并开始激活（Hydration）**：

1. 先**触发 `app:beforeMount` Vue 挂载之前钩子**
2. 调用 `app.mount('#__nuxt')` 将 **Vue 应用程序挂载到 DOM**
3. SSR / SSG 模式下，**开始激活过程（Hydration）**
   1. **Vue 会重新创建应用程序，将每个组件渲染到对应的 DOM 节点，并添加事件监听器**，使页面可交互
   2. 为确保正确激活，**保持服务器端与客户端的数据一致性**。建议**客户端使用 `useAsyncData()` 或 `useFetch()` 函数来获取请求**，这些支持 SSR 的组合式 API 可以**确保在服务器端获取的数据在激活期间被客户端 Vue 智能重用，避免重复请求**
4. 完成页面数据渲染后，**触发 `app:mounted` Vue 挂载完毕钩子**

步骤 5、**执行完整的 Vue 应用生命周期**：执行 `onMounted`、`onUnmounted` 等。、

时序图示：

![](media/客户端生命周期时序图.png)

### 生命周期执行流程图示

![](media/Nuxt 应用生命周期执行流程.png)

### 补充

#### Nuxt 中插件的区分概念

- **Nuxt 插件**：
  - 定义在 **`app/plugins`** 目录下，根据后缀区分执行环境：
    - **`xx.ts`：通用插件**
    - **`xx.server.ts`：服务器端专用插件**
    - **`xx.client.ts`：客户端专用插件**
  - 通过 **`defineNuxtPlugin()`** 函数注册。可在中间件或页面组件内**通过 `useNuxtApp()` 访问** Nuxt 应用实例。
- **Nitro 插件**：
  - 定义在 **`server/plugins`** 目录下
  - 通过 **`defineNitroPlugin()`** 函数注册。仅在服务器中间件或 API 路由文件内**通过 `useNitroApp()` 访问** Nitro 引擎实例。

## 模块系统

### 基本概念

Nuxt 4 的模块系统允许开发者通过**封装可复用的功能来扩展框架核心**。**模块是异步函数，在开发或构建时按顺序执行**，可用于覆盖模板、配置构建工具、添加 CSS 库等。

Nuxt 项目可以通过集成模块来扩展功能：

- 引入第三方 `npm` 模块来扩展项目应用能力；例如：数据库模块、CSS 模块、3D 模型模块等等...
- 将本地 Nuxt 项目的一些通用高复用的复杂功能代码封装成模块导入；一次导入，多处使用
- 通过事件钩子系统来扩展 Nuxt 应用项目的所有方面；例如：自定义路由、页面加载、Nitro 引擎生命周期等等...
- ...

核心价值：

1. **封装复用**：将通用的复杂功能封装为可复用的 npm 包
2. **本地组织**：通过 `modules/` 目录组织项目内模块
3. **灵活扩展**：通过钩子系统覆盖框架的几乎所有方面
4. **类型安全**：完整的 TypeScript 支持

描述：**模块作用于整个 Nuxt 应用**，**包含了 Nuxt 服务器端与客户端层的方方面面，如Vue 组件、组合式函数、服务器端&客户端插件、服务器代码**等等...，可以通过模块来**扩展 Nuxt 应用的功能**。

简单来说，模块系统就是一个**将功能组织起来的方式**，让项目开发变得**更加可维护、模块化**。

#### 模块类型

模块根据应用的目标不同分为 **`npm` 第三方模块** 和 **本地模块**：

| 类型           | 说明                | 使用场景                 |
| :------------- | :------------------ | :----------------------- |
| **npm 包模块** | 通过 npm 分发的模块 | 跨项目复用、社区共享     |
| **本地模块**   | 存在于项目中的模块  | 项目内封装逻辑、无需发布 |
| **内联模块**   | 简单配置、快速原型  | `nuxt.config.ts`         |

开发者可以根据项目所需选择引入第三方 npm 模块，或者自行开发一个本地模块引入到项目中扩展。

### nuxt.config.ts 手动注册模块

Nuxt 官网提供了 https://nuxt.com.cn/modules 网站来列出第三方 `npm` 模块集成市场；可在该网站上查找想要引入使用的第三方模块。

在 `nuxt.config.ts` 配置文件中**通过 `modules` 选项来手动为本地项目添加第三方模块、本地模块**：

```typescript
export default defineNuxtConfig({
  modules: [
    '@nuxtjs/example',                    // 添加第三方 npm模块，使用npm包名
    './modules/local-module',              // 本地模块
    ['./modules/options-module', { token: '123' }], // 带选项的模块
    async (inlineOptions, nuxt) { }        // 内联模块
  ]
})
```

### modules/ 自动扫描注册模块

Nuxt 规定，本地开发的模块统一**放在 `modules/` 目录下**，Nuxt 会**自动扫描并注册**。

遵循以下目录结构规范：

```
modules/
├── 1.first-module/          # 数字前缀控制执行顺序
│   └── index.ts
└── 2.second-module.ts
└── my-module/
    ├── index.ts             # 模块入口
    └── runtime/             # 运行时代码
        ├── app/			 # 客户端代码
        │	└──components/      # Vue 组件
        │	└──composables/     # 组合式函数
        │	└──plugins/         # 客户端插件
        │	└──...
        └── server/          # 服务端代码
        │   └── api/
        │       └── routes.ts
        └── ...
```

**注意**：无需在 `nuxt.config.ts` 中单独添加本地模块，它们会被自动注册。

除了模块开发作者之外，使用模块更多的时候为了封装可复用复杂功能、扩展本地项目的能力。

### Nuxt Kit 工具库

> 官方强烈建议使用 **Nuxt Kit** 库提供的各种辅助工具函数来实现模块对 Nuxt 应用的扩展能力。

Nuxt Kit 提供了一系列可组合的实用工具，使得与 Nuxt 钩子、Nuxt 接口交互以及开发 Nuxt 模块变得非常简单。

#### 安装、下载

```npm
pnpm install @nuxt/kit
```

安装完成之后，便可通过 `@nuxt/kit` 提供的工具函数进行模块开发。

> 注意：Nuxt Kit 仅支持 ESM 语法，不可使用 `require()` 导入。

#### 自定义模块目录结构

Nuxt 规定自定义模块需遵守如下目录结构：

```
my-module/
    ├── index.ts             # 模块入口
    └── runtime/             # 运行时代码
        ├── app/			 # 客户端代码
        │	└──components/      # Vue 组件
        │	└──composables/     # 组合式函数
        │	└──plugins/         # 客户端插件
        │	└──...
        └── server/          # 服务端代码
        │   └── api/
        │       └── routes.ts
        └── ...
```

#### defineNuxtModule() 定义模块

Nuxt Kit 提供了 `defineNuxtModule()` 函数来定义一个模块。它有两种写法：

##### 对象写法【推荐】

> Nuxt 官方强烈建议使用对象写法定义模块。

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModle({
    meta?: {}, // 元数据
	defaults?: {}, // 默认配置
    hooks?: {}, // 定义 Nuxt 钩子
	setup(options, nuxt) {} // 主业务逻辑
})
```

参数：

- **`meta?`：模块的元数据**

  - **`name`：模块唯一键名**；用于上传到 npm 社区时的**npm 包名**

    - 当**作为第三方 npm 模块被引入**时，在 **`nuxt.config.ts` 文件中 `modules` 选项的引入的模块包名**
    - 例如：`'@nuxtjs/tailwindcss'`

  - **`configKey`：在 `nuxt.config.ts` 中配置的键名**

    - 当**作为第三方 npm 模块被引入**时，会在 `nuxt.config.ts` 添加一个**模块专属选项**，用来**传入模块 `options` 配置**

    - 如：

      ```typescript
      // configKey: 'auth'
      
      // nuxt.config.ts
      modules: ['@custom-module'],
      auth: {
          //...模块配置
      }
      ```

  - **`compatibility`：Nuxt 版本兼容声明**

    - `nuxt`：''>=4.0.0 <4.5.0''

- **`defaults?`：模块的默认配置**。

  - 模块**暴露在 `nuxt.config.ts` 的必需配置**，会**传递给 `setup(options,nuxt)` 的 `options` 参数**

  - **在 `meta.configKey` 定义的键名下传入**

    - ```typescript
      // configKey: 'auth'
      // defaults: { provider: '', apiKey: '' }
      
      // nuxt.config.ts
      modules: ['@custom-module'],
      auth: {
          provider: 'meted',
          apiKey: 'http://localhost:3001'
      }
      ```

- **`hooks`：定义 Nuxt 钩子事件**。也可通过 **`nuxt.hook()` | `nuxt.hooks.hook()`** 来实现。

- **`setup(options,nuxt)`**：模块的**主业务逻辑**，可添加 Nuxt 钩子、自定义路由、使用 Nuxt Kit 库提供的工具函数来开发模块功能

  - **`options`：`defaults` 默认配置 +  `nuxt.config.ts` 传入的自定义配置**

    - 由`nuxt.config.ts` 中 `modules` 注册模块时传入的第二个参数

      ```typescript
      export default defineNuxtConfig({
        // 添加模块
        modules: [
          "./modules/test", // 无参模块
          ["./modules/init", { name: "hooks" }], // 模块路径 模块自定义配置
          // { name: "hooks" } 是自定义配置，会传递给模块 `setup(options,nuxt)` 的 options 参数
        ],
      })
      ```

    - ```typescript
      import { defineNuxtModule } from "nuxt/kit";
      
      export default defineNuxtModule({
        defaults: {
          hello: "hello",
        },
        setup(options, nuxt) {
          // options = defaults + nuxt.config.ts 传入的自定义配置
          console.log(options);
          // { hello: 'hello', name: 'hooks' }
        },
      });
      ```

  - **`nuxt`：NuxtApp 应用实例**。可以通过 `nuxt` 添加 Nuxt 应用钩子...

###### nuxt.options 选项传递

可通过 `setup(options,nuxt)` 中提供的 **`nuxt.options`** 可用于**访问 `nuxt.config.ts` 中大部分配置，**例如 **`css`、`appConfig`、`runtimeConfig`、`vite`、`webpack`...** 等等，实现**在模块构建期间获取、注入、覆盖一些全局配置**。

- 注入 `runtimeConfig` 运行时配置：

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.options.runtimeConfig.public.custom = {
      customOption: "customValue",
    };
  },
});
```

- 注入 `appConfig` 客户端运行时配置：

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.options.appConfig.customTheme = "dark";
  },
});
```

测试：

```vue
<script setup lang="ts">
const appConfig = useAppConfig();
console.log("appConfig", appConfig); // { customTheme: 'dark',... }

const runtimeConfig = useRuntimeConfig();
console.log("runtimeConfig", runtimeConfig); 
// { app: {}, public: { custom: {customOption: 'customValue'},... } }
</script>
```

##### 函数式写法

> 适合不需要 `defaults` 默认配置的极简模块

```typescript
// modules/init.ts
export default defineNuxtModule(async (options, nuxt) => {
  // 模块业务逻辑
});
```

#### 工具函数 API

Nuxt Kit 提供了一系列的工具辅助函数，可帮助开发者快速开发模块，扩展 Nuxt 应用能力。

##### useLogger() 日志输出

作用：**在服务器端终端打印日志信息**。

```typescript
import { defineNuxtModule, useLogger } from "nuxt/kit";

export default defineNuxtModule({
  setup(options, nuxt) {
    const logger = useLogger();
    logger.success("模块加载成功");
  },
});
```

##### createResover(url) 路径解析器

作用：**根据 `url` 创建一个绝对路径解析器**。对于提取文件路径很有用。

返回值：

- **`resolve(path)`**：**基于 `url` 的相对路径**，会返回一个**根据 `path`参数提取出的绝对路径**
- `resolvePath`：...

```typescript
import { createResolver, defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  setup(options, nuxt) {
    const resolver = createResolver(import.meta.url);
    console.log(
      import.meta.url,
      resolver,
      resolver.resolve("./runtime/components"),
    );
      
    /**
    file:///C:/Users/win/Desktop/Test/Nuxt/Nuxt-Demo-three/modules/init.ts 
    { resolve: [Function: resolve], resolvePath: [Function: resolvePath] }
	C:/Users/win/Desktop/Test/Nuxt/Nuxt-Demo-three/modules/runtime/components
    */
  },
});
```

##### 组件工具

###### addComponent() 添加单个组件

```typescript
const resolver = createResolver(import.meta.url);
addComponent({
  name: 'ModuleButton',
  filePath: resolver.resolve("./runtime/app/components/ModuleButton.vue"),
  global: true
});
```

参数：

- **`name`：组件名**
- **`filePath`：引用的 `.vue` 组件文件所在位置**
- **`global`：true 全局自动导入**

作用：**为当前 Nuxt 应用客户端添加一个全局组件**。

> 注意：如果引入的 `filePath` 路径不对，会造成 `IPC connection closed` 错误。

```typescript
import {
  addComponent,
  createResolver,
  defineNuxtModule,
} from "nuxt/kit";

export default defineNuxtModule({
  meta: {
    name: "custom-module",
    configKey: "customModule",
    compatibility: {
      nuxt: "^4.0.0",
    },
  },
  setup(options, nuxt) {
    // 添加单个组件
    addComponent({
      name: "ModuleButton",
      filePath: resolver.resolve("./runtime/app/components/ModuleButton.vue"),
      global: true,
    });
  },
});
```

```vue
<!-- 组件内使用 -->
<template>
  <div>
    <ModuleButton>ModuleButton</ModuleButton>
  </div>
</template>
```

.....

#### Nuxt 构建时钩子系统

区别于客户端与 Nitro 服务器端的钩子，**由于模块是在 Nuxt 构建时运行，所以 Nuxt 提供了一系列 Nuxt 构建时钩子于模块中声明**。

Nuxt 构建时钩子系统包含了**`build` 构建时、 `modules` 模块、`nitro` 服务器引擎、`app` 客户端应用、`pages` 路由页面、`vite|webpack` 构建工具...** 等等钩子事件。这些钩子代表 **Nuxt 整体应用的不同部分**，**都属于构建时运行钩子**。

> Nuxt 事件系统包含了 **Nuxt 构建时钩子、`app/` 客户端应用钩子、`server/`  Nitro 服务器引擎（服务器端）钩子**三个部分。
>
> 详见：https://nuxt.com.cn/docs/4.x/api/advanced/hooks#%E5%BA%94%E7%94%A8%E9%92%A9%E5%AD%90%E8%BF%90%E8%A1%8C%E6%97%B6

##### 语法

在模块中定义 Nuxt 钩子有两种语法：

- **`hooks`属性**：【推荐，结构更清晰】

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  hooks: {
      '<钩子事件名>': () => {}
  },
  setup(options, nuxt) {},
});
// 与下面的方式等价
```

- **通过 `nuxt.hooks.hook()` | `nuxt.hook()` 函数**

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.hook('<钩子事件名>', () => {});
  },
});
```

常用钩子如下：

##### ready Nuxt 初始化完成

作用：在 Nuxt 初始化完成后，当 **Nuxt 实例准备好工作时**调用。

参数：

- **`nuxt`：NuxtApp 应用实例**

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  hooks: {
      'ready': (nuxt) => {
          console.log('Nuxt 初始化完毕');
      }
  },
  setup(options, nuxt) {},
});
```

##### close Nuxt 实例关闭

作用：在 Nuxt 初始化完成后，当 **Nuxt 实例准备好工作时**调用。

参数：

- **`nuxt`：NuxtApp 应用实例**

```typescript
import { defineNuxtModule } from "nuxt/kit";

export default defineNuxtModule({
  hooks: {
      'close': (nuxt) => {
          console.log('Nuxt 已关闭');
          // 清理钩子：确保资源被释放。比如，关闭模块内开启的数据库连接
      }
  },
  setup(options, nuxt) {},
});
```

##### pages:extend 自定义路由

作用：在从文件系统扫描页面路由后调用。

参数：

- **`pages`**：**``NuxPage[]`` 页面路由数组**

返回值：返回一个 **`NuxPage[]` 数组表示 `app/pages`目录的页面路由集合**。可对该页面路由数组可**添加、修改或删除页面路由**。

###### 示例

- 添加自定义路由。需符合 `NuxtPage` 类型

> ```typescript
> interface NuxtPage {
>     path: string; // 路由路径
> 	alias?: string | string[]; // 路由别名
>     name?: string; // 路由名称
>     file?: string; // 页面文件路径
>     props?: Record<string, symbol>; // 页面组件 props 属性
>     meta?: Record<string, any>; // 页面 meta 元信息
>     middleware?: string | string[]; // 使用的路由中间件
>     redirect?: string; // 重定向路径
>     children?: NuxtPage[]; // 子页面路由
>     mode: 'all' | 'client' | 'server'; // all: 服务器端与客户端运行，client: 仅客户端运行，server: 仅服务器端运行
> 	rules?: { // 页面渲染规则
> 		prerender: true, // 构建时预渲染
> 	 	swr: true, // 按需生成
>      	ssr: true, // SSR 服务器端渲染
> 		cors: true, // 添加 CORS 跨域请求头
>         redirect: string; // 重定向路径
>         //...
>     },
> }
> ```

```typescript
import { defineNuxtModule, createResolver } from "nuxt/kit";
const resolver = createResolver(import.meta.url);

export default defineNuxtModule({
  hooks: {
    "pages:extend": (pages) => {
      console.log(pages.length); // 3 当前 Nuxt 应用中的所有页面路由数量
	  // 添加一个自定义路由页面组件
      pages.push({
        name: "CustomPage",
        path: "/custom-page",
        alias: ["/custom"],
        file: resolver.resolve("./runtime/app/pages/custom.vue"),
        props: {
          title: "自定义页面",
          description: "这是一个自定义页面",
        },
        mode: "client",
      });
    },
  },
  setup(options, nuxt) {},
});
```

`custom.vue`：

```vue
<template>
  <div>
    <h1>自定义路由页面</h1>
    <p>{{ title }}</p>
    <p>{{ description }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps<{ title: string; description: string }>();
</script>
```

##### components:extend 自定义组件

作用：在组件扫描完成后**动态添加、修改或覆盖**自动导入的组件。

返回值：返回一个 `Component[]` 数组，可通过它来注入自定义组件、修改已有组件配置...

```typescript
export default defineNuxtModule({
  hooks: {
     'components:extend', (components) => {
      // 找到 UI 库的 Button 组件
      const buttonIndex = components.findIndex(c => c.name === 'UButton')
      
      if (buttonIndex !== -1) {
        // 替换为自定义实现
        components[buttonIndex] = {
          ...components[buttonIndex],
          filePath: resolver.resolve('./runtime/overrides/Button.vue')
        }
      }
    }
  },
  setup(options, nuxt) {}
})
```

##### imports:extend 自定义组合式函数

作用：在自动导入机制扫描完成后**动态添加自定义的组合式函数（composables）、工具函数等**，使它们可以在应用中直接使用而无需手动导入。

返回值：返回一个 **imports[] 数组**。

```typescript
import { defineNuxtModule, createResolver } from '@nuxt/kit'

export default defineNuxtModule({
  meta: { name: 'my-module' },
  setup(options, nuxt) {
    const resolver = createResolver(import.meta.url)
    
    nuxt.hook('imports:extend', (imports) => {
      // 添加单个自动导入
      imports.push({
        name: 'useMyComposable',           // 函数名
        as: 'useCustom',                    // 可选：导入别名
        from: resolver.resolve('./runtime/composables/useMyComposable')
      })
      
      // 添加多个导出
      imports.push({
        name: '*',                          // 导入所有导出
        from: resolver.resolve('./runtime/utils/helpers')
      })
      
      // 添加具名导出
      imports.push({
        name: 'formatDate',
        from: resolver.resolve('./runtime/utils/date')
      })
    })
  }
})
```

###### 与 `addImports()` 的区别

| 场景                   | 推荐方式              |
| :--------------------- | :-------------------- |
| **简单添加几个函数**   | `addImports()`        |
| **批量添加、条件判断** | `imports:extend` 钩子 |
| **覆盖现有导入**       | `imports:extend` 钩子 |
| **提供完整工具库**     | 两者结合使用          |

##### nitro:config 自定义 Nitro 配置

作用：在**初始化 Nitro 之前**调用，**允许自定义 Nitro 配置**。

返回值：返回一个 **nitroConfig 服务器引擎配置实例**，可通过它来自定义 Nitro 服务器引擎配置。

###### 添加自定义 API 路由

> 需符合
>
> ```typescript
> interface NitroEventHandler {
>     route?: string; // API 路由请求路径
>     handler: string; // API 路由文件位置
>     method: 'get' | 'post' | 'delete'...; // 请求方式
>     middleware: boolean; // 是否使用 Nitro 服务器中间件
> }
> ```

```typescript
import { defineNuxtModule, createResolver } from "nuxt/kit";
const resolver = createResolver(import.meta.url);

export default defineNuxtModule({
  hooks: {
    "nitro:config": (nitroConfig) => {
      // 动态添加一个路由 API
      nitroConfig.handlers?.push({
        route: "/custom-api",
        handler: resolver.resolve("./runtime/server/api/custom-api.ts"),
        method: "get",
        middleware: true,
      });
    },
  },
  setup(options, nuxt) {},
});
```

`index.vue`：

```vue
<script setup lang="ts">
await $fetch('/custom-api');
</script>
```

##### prepare:types 自定义类型声明

作用：在 TypeScript 类型声明文件生成**之前**执行，允许你**动态添加自定义类型声明**，为模块生成的配置、虚拟文件等提供完整的类型支持。

```typescript
import { defineNuxtModule, createResolver, addTypeTemplate } from '@nuxt/kit'

export default defineNuxtModule({
  meta: { name: 'my-module' },
  setup(options, nuxt) {
    const resolver = createResolver(import.meta.url)
    
    nuxt.hook('prepare:types', (options) => {
      // 添加类型声明
      options.references.push({
        path: resolver.resolve('./runtime/types/my-module.d.ts')
      })
    })
  }
})
```

### 模块的加载机制

​	Nuxt 的 module 模块**本质上是一个 async 异步函数**，当**定义在 modules/ 目录下时**，Nuxt 会**自动扫描 modules/ 目录下的模块文件并执行**，这时候其实 **Nuxt 已经构建并注册了模块**；**如果在 `nuxt.config.ts` 文件中的 `modules` 数组中又一次注册了同一个模块**，那么就会**再次执行这个模块**，导致**出现模块的 `setup()` 执行两次**的情况。

```
Nuxt 启动
    ↓
1. 自动扫描 modules/ 目录
    ├── 发现 my-module/
    │   └── 立即执行 setup()
    ↓
2. 读取 nuxt.config.ts
    ├── 解析 modules 数组
    ├── 发现 './modules/my-module'
    └── 再次执行 setup()
```

#### 核心机制

| 方式                                                    | 适用场景                   |
| :------------------------------------------------------ | :------------------------- |
| **`modules/` 目录自动扫描注册并执行**                   | 本地开发、项目内模块       |
| **`nuxt.config.ts` 文件的`modules` 数组手动注册并执行** | npm 包模块、需要传参的模块 |

总结：`modules/` 目录自动扫描 **和** `modules` 数组手动注册是两种**互斥**的方式，不要同时使用！

为了避免模块重复执行，两者方式选其一即可。

#### 最佳实践

| 场景                             | 推荐做法                           |
| :------------------------------- | :--------------------------------- |
| **本地模块（有`defaults`配置）** | 只放在 `modules/` 目录，不手动注册 |
| **本地模块（需传参）**           | 只手动注册，不放在 `modules/` 目录 |
| **npm 包模块**                   | 只手动注册，不放在 `modules/` 目录 |

### 模块的执行流程

模块仅**在 Nuxt 应用构建时，服务器端启动之前运行**，Nuxt 在构建时会**自动扫描并执行 `modules/` 目录下的模块文件**。

![](media/模块构建时执行流程时序图.png)

Nuxt 模块的执行流程贯穿从**项目启动**到**运行时**的整个过程。

#### 基本执行流程

简易执行流程如下：

```
nuxt.config.ts 读取 modules 数组
        ↓
按顺序加载每个模块
        ↓
执行模块的 setup 函数（构建时）
        ↓
注册钩子、添加组件/插件/API
        ↓
运行时使用模块注入的资源（UI组件、自定义路由、插件、中间件...）
```

```
modules 数组顺序
       │
       ▼
┌──────────────────────────────────────┐
│ 模块 A ──► 模块 B ──► 模块 C         │
│   │           │           │         │
│   ▼           ▼           ▼         │
│ setup()    setup()    setup()       │
│   │           │           │         │
│   └───────────┴───────────┘         │
│               │                      │
│               ▼                      │
│         所有模块执行完成               │
│               │                      │
│               ▼                      │
│         触发 ready 钩子               │
└──────────────────────────────────────┘
```

#### 执行阶段

模块整体执行时序图：

![](media/模块执行流程时序图.png)

### 模块的执行顺序

- **`nuxt.config.ts` 中`modules`选项**定义的模块（**按数组顺序**）

```typescript
// 执行顺序：从上到下
export default defineNuxtConfig({
  modules: [
    'module-a',     // 1. 最先执行
    'module-b',     // 2. 第二个执行
    'module-c'      // 3. 最后执行
  ]
})
```

- **`modules/` 目录**下的本地模块（**按文件名首字母顺序，可通过数字前缀控制**）

```
modules/
├── 1.first-module/          # 数字前缀控制执行顺序
│   └── index.ts
├── 2.second-module.ts
└── 3.three-modules.ts
```

## 事件系统

### 常用钩子

#### 1. 构建时钩子 (在 `modules/` 中使用)

这类钩子在 Nuxt 构建应用时执行，用于修改配置、扫描文件、添加组件等 。

| 钩子名称                | 触发时机                   | 典型用途                                              | 执行环境 |
| :---------------------- | :------------------------- | :---------------------------------------------------- | :------- |
| **`ready`**             | Nuxt 初始化完成，准备就绪  | 执行依赖于所有模块都加载完毕的逻辑。                  | 构建时   |
| **`modules:done`**      | 所有用户模块安装完成       | **调用自定义钩子**的最佳时机，确保其他模块可以监听。  | 构建时   |
| **`pages:extend`**      | 扫描文件系统生成基础路由后 | 添加、修改或删除页面路由。                            | 构建时   |
| **`pages:resolved`**    | 页面路由被元数据增强后     | 对最终确定的路由配置进行操作。                        | 构建时   |
| **`components:extend`** | 扫描组件目录后             | 添加或覆盖自动导入的组件。                            | 构建时   |
| **`imports:extend`**    | 配置自动导入时             | 添加可自动导入的组合式函数（composables）或工具函数。 | 构建时   |
| **`nitro:config`**      | Nitro 引擎配置被解析时     | 修改或扩展 Nitro 的配置（如添加服务端处理程序）。     | 构建时   |
| **`build:before`**      | 构建开始之前               | 执行构建前的准备工作。                                | 构建时   |
| **`build:done`**        | 构建完成后                 | 构建完成后的清理或通知工作。                          | 构建时   |
| **`close`**             | Nuxt 实例关闭时            | **清理工作**，如关闭数据库连接、文件监听器等。        | 构建时   |
| **`prepare:types`**     | 生成 TypeScript 类型声明前 | 为项目添加自定义的 TypeScript 类型声明。              | 构建时   |

#### 2. 运行时应用钩子 (在 `plugins/` 或 `app.vue` 中使用)

这类钩子在应用运行时触发，横跨服务端和客户端，用于控制页面渲染和错误处理 。

| 钩子名称          | 触发时机               | 典型用途                              | 执行环境        |
| :---------------- | :--------------------- | :------------------------------------ | :-------------- |
| **`app:created`** | Vue 应用实例创建后     | 初始化全局状态、注册全局组件。        | 服务端 & 客户端 |
| **`app:mounted`** | Vue 应用挂载到 DOM 后  | 执行需要 DOM 环境的客户端初始化逻辑。 | 仅客户端        |
| **`app:error`**   | 应用内发生致命错误时   | 全局错误处理和上报。                  | 服务端 & 客户端 |
| **`vue:error`**   | Vue 错误传播到根组件时 | 细粒度地捕获和处理 Vue 组件错误。     | 服务端 & 客户端 |
| **`page:start`**  | 页面开始加载时         | 显示全局加载动画，开始记录页面性能。  | 仅客户端        |
| **`page:finish`** | 页面渲染完成时         | 隐藏加载动画，结束性能记录。          | 仅客户端        |

#### 3. 服务端钩子 (在 `server/plugins/` 中使用)

这类钩子在 Nitro 服务器层触发，用于拦截和处理原始的 HTTP 请求与响应 。

| 钩子名称             | 触发时机               | 典型用途                                   | 执行环境 |
| :------------------- | :--------------------- | :----------------------------------------- | :------- |
| **`request`**        | 收到 HTTP 请求时       | 记录请求日志、进行统一的请求预处理。       | 服务端   |
| **`beforeResponse`** | 发送响应前             | 为所有响应添加自定义响应头（如安全策略）。 | 服务端   |
| **`render:html`**    | HTML 被渲染为字符串后  | 在最终 HTML 中注入脚本或修改标签。         | 服务端   |
| **`error`**          | 服务端发生未捕获错误时 | 集中处理服务端 API 错误。                  | 服务端   |

### 自定义事件钩子

在 Nuxt 中，可以通过**事件系统**来**添加自定义事件**，实现**跨组件、跨插件、跨模块**之间的**通信**。

Nuxt 根据**应用层次不同**提供了**三层事件系统**来进行扩展。

| 事件层级                       | 上下文                                    | 注册方式                | 触发方式                    | 适用场景                 |
| :----------------------------- | ----------------------------------------- | :---------------------- | :-------------------------- | :----------------------- |
| **App 层（客户端运行时）**     | `defineNuxtPlugin()` | `useNuxtApp()`     | `nuxtApp.hook()`        | `nuxtApp.callHook()`        | 页面生命周期、客户端通信 |
| **Nitro 层（服务器端运行时）** | `defineNitroPlugin()` | `useNitroApp()`   | `nitroApp.hooks.hook()` | `nitroApp.hooks.callHook()` | API 请求、服务端事件     |
| **构建时层（Nuxt 全局模块）**  | `defineNuxtModule()`  |``nuxt.config.ts`` | `nuxt.hook()`           | `nuxt.callHook()`           | 模块开发、构建扩展       |

#### 事件命名规范

| 前缀         | 用途       | 示例                |
| :----------- | :--------- | :------------------ |
| `app:`       | 应用级事件 | `app:user-login`    |
| `page:`      | 页面级事件 | `page:before-leave` |
| `component:` | 组件级事件 | `component:mounted` |
| `data:`      | 数据事件   | `data:updated`      |
| `ui:`        | UI 事件    | `ui:theme-change`   |
| `custom:`    | 自定义事件 | `custom:my-event`   |

#### App 客户端自定义运行时钩子

通过 NuxtApp 应用实例提供的 **`nuxtApp.hook() | nuxtApp.hooks.hook()` 函数可以实现自定义客户端运行时钩子**，并**在 `app/` 目录下任意位置**通过 **`nuxtApp.callHook()` 函数触发调用**。

以此实现客户端中**跨组件、跨插件、跨中间件通信**。

##### nuxtApp.hook() 自定义钩子

###### 语法

```typescript
const nuxtApp = useNuxtApp();

nuxtApp.hook('<自定义钩子事件名称>', (<自定义钩子事件参数>) => {})
```

###### 示例

- 在 **`app/plugins/` 客户端插件中添加自定义钩子**事件：

```typescript
import type { CustomPluginOptions } from "#app";

// 在插件中自定义 App 客户端运行时钩子
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook("custom:event:plugin", (options: CustomPluginOptions) => {
    console.log("custom:event:plugin", options);
  });
});
```

- 在 **`app/middleware/` 路由中间件中添加自定义钩子**事件：

```typescript
// 在路由中间件中自定义 App 客户端运行时钩子
export default defineNuxtRouteMiddleware(async () => {
  const nuxtApp = useNuxtApp();

  nuxtApp.hook("custom:event:middleware", () => {
    console.log("custom:event:middleware hook called");
  });
});
```

- 在 **`app/composables/` 组合式函数内添加自定义钩子**事件：

```typescript
// 在Hooks 组合式函数中自定义 App 客户端运行时钩子
export const useComposablesCustomEvent = () => {
  const nuxtApp = useNuxtApp();
  const upperStr = ref("");
  nuxtApp.hook("custom:event:composables", async (str: string) => {
    console.log("custom:event:composables hook called");
    upperStr.value = str.toLocaleUpperCase();
  });

  return upperStr;
};
```

- 在 **`app/pages/` | `app/components/` 页面组件内添加自定义钩子**事件：

```vue
<script setup lang="ts">
const nuxtApp = useNuxtApp();

nuxtApp.hook("custom:event:pages", () => {
  console.log("custom:event:pages hook called");
});
</script>
```

###### 结合 TypeScript

由于 Nuxt 高度集成 TypeScript，所以在添加自定义钩子事件时，需要**创建对应的 `.d.ts` 类型声明文件支持事件钩子类型**。

> 注意：**`d.ts` 文件必须放在 `app/types` 目录下**，这样 Nuxt  才能扫描到。

- **通过 `declare module` 扩展 `#app` 全局模块类型声明，之后通过 `from '#app'` 引入模块类型**
- 需要扩展的内置类型：
  - **`RuntimeNuxtHooks`：Nuxt 运行时钩子类型**
    - **`'<自定义钩子名称>': () => HookResult`**
  - **`HookResult`：事件钩子返回类型**

```typescript
// app/types/nuxt-event.d.ts
import { HookResult } from "@nuxt/schema"; // HookResult: 钩子函数的返回类型

// 扩展 #app 模块类型声明，通过 from '#app' 引入类型声明
declare module "#app" {
  type CustomPluginOptions = {
    origin: string;
  };

  // 定义  Nuxt 运行时钩子的类型声明，用于自定义App客户端运行时事件
  interface RuntimeNuxtHooks {
    "custom:event:plugin": (options: CustomPluginOptions) => HookResult;
    "custom:event:middleware": () => HookResult;
    "custom:event:composables": (str: string) => HookResult;
    "custom:event:pages": () => HookResult;
  }
}
```

用于支持 IDE 类型提示：

![](media/自定义钩子事件名称提示.png)

##### nuxtApp.callHook() 触发钩子

可以在**`app/` 目录下任意地方（插件、路由中间件、组合式函数、页面组件）通过 `nuxtApp.callHook()` 函数触发自定义事件钩子**。

```typescript
const nuxtApp = useNuxtApp();
nuxtApp.callHook('<自定义事件钩子名称>', <事件钩子参数>)
```

###### 示例

- 在组件中触发：

```vue
<script setup lang="ts">
definePageMeta({
  middleware: ["custom-event"],
});

const nuxtApp = useNuxtApp();
function callPluginCustomEvent() {
  const options = { origin: "from custon-event.vue" };
  nuxtApp.callHook("custom:event:plugin", options);
}

function callMiddlewareCustomEvent() {
  nuxtApp.callHook("custom:event:middleware");
}

const data = useComposablesCustomEvent();

function callComposablesCustomEvent() {
  nuxtApp.callHook("custom:event:composables", "hello world");
  console.log("data: ", data);
}

function callPagesCustomEvent() {
  nuxtApp.callHook("custom:event:pages");
}
</script>
```

#### Nitro 服务器端添加自定义运行时钩子

通过 NitoApp 服务器引擎应用实例提供的 **`nitroApp.hooks.hook()` 函数可以实现自定义客户端运行时钩子**，并**在 `server/` 目录下任意位置**通过 **`nitroApp.callHook()` 函数触发调用**。

以此实现服务器端中**跨 API 路由、跨服务器中间件、跨服务器插件的通信**。

##### nitroApp.hooks.hook() 自定义钩子

- **在 `server/plugins/` Nitro 服务器插件中**添加自定义钩子事件

```typescript
import type { CustomNitroEventOptions } from "nitropack";

// 在插件中自定义 Nitro 服务器钩子事件
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook(
    "custom:nitro:event:plugin",
    (options: CustomNitroEventOptions) => {
      console.log("custom:nitro:event:plugin hooks called");
      console.log(options.event, options.origin);
    },
  );

  return "success";
});
```

- **在 `server/api/` Nitro 服务器 API 路由中**添加自定义钩子事件

```typescript
import { H3Event } from "#imports";

// API 路由中添加 Nitro 自定义事件
export default defineEventHandler((event) => {
  const nitroApp = useNitroApp();
    
  nitroApp.hooks.hook("custom:nitro:event:api", (event: H3Event) => {
    console.log("custom:nitro:event:api hooks called", event.path);
  });

  return "success";
});
```

###### 结合 TypeScript

由于 Nuxt 高度集成 TypeScript，所以在添加自定义钩子事件时，需要**创建对应的 `.d.ts` 类型声明文件支持事件钩子类型**。

> 注意：**`d.ts` 文件必须放在 `server/types` 目录下**，这样 Nuxt  才能扫描到。

- **通过 `declare module` 扩展 `nitropack` 全局模块类型声明，之后通过 `from 'nitropack'` 引入模块类型**
- 需要扩展的内置类型：
  - **`NitroRuntimeHooks`：Nitro 服务器引擎运行时钩子类型**
    - **`'<自定义钩子名称>': () => void`**

```typescript
// server/types/nitro-event.d.ts
// 导出的模块类型声明，通过 from 'nitropack' 引入类型声明
declare module "nitropack" {
  type CustomNitroEventOptions = {
    event: H3Event;
    origin: string;
  };

  // 定义  Nitro 运行时钩子的类型声明，用于自定义 Nitro 服务器端运行时事件
  interface NitroRuntimeHooks {
    "custom:nitro:event:plugin": (options: CustomNitroEventOptions) => void;
    "custom:nitro:event:api": (event: H3Event) => void;
  }
}
```

##### nitroApp.hooks.callHook() 触发钩子

可以在**`server/`目录下任意地方（服务器插件、API 路由）通过 `nitroApp.hooks.callHook()` 函数触发自定义事件钩子**。

```typescript
const nuxtApp = useNitroApp();
useNitroApp.hooks.callHook('<自定义事件钩子名称>', <事件钩子参数>)
```

###### 示例

- 在 API 路由中触发：

```typescript
import type { CustomNitroEventOptions } from "nitropack";
import { H3Event } from "#imports";

// API 路由中触发 Nitro 自定义事件
export default defineEventHandler((event) => {
  const nitroApp = useNitroApp();
  const option: CustomNitroEventOptions = {
    event: event,
    origin: "from api",
  };

  nitroApp.hooks.callHook("custom:nitro:event:plugin", option);
  nitroApp.hooks.callHook("custom:nitro:event:api", event);

  return "success";
});
```

#### Nuxt 构建时钩子（模块）

Nuxt 规定通常对于 **Nuxt 构建时的操作**都需要**通过 模块 来处理**。可以**通过 模块 提供的 NuxtApp 实例 `nuxtApp.hook()`来自定义 Nuxt 构建时钩子，并通过 `nuxtApp.callHook()` 在其他模块中触发**。

以此实现**跨模块通信**。

##### 模块内注册 Nuxt 构建时钩子

通过 `defineNuxtModule()` 中 `setup(options,nuxt)` 提供的 **`nuxt.hook()` 注册 Nuxt 构建时钩子**。

> 结合 TypeScript：
>
> 描述：由于**模块上下文隔离机制**，在**模块的 `setup()` 中**，TypeScript 的类型解析**以模块文件为基准**，而不是以项目根目录为基准。
>
> 所以，在模块中扩展 Nuxt 构建时钩子事件的类型需采用**内联类型声明**的形式，**直接在模块文件中声明类型**才会生效。
>
> - **通过 `declare module` 扩展 `nuxt/schema` 全局模块类型声明**
> - 需要扩展的内置类型：
>   - **`NuxtHooks`：Nuxt 构建时钩子类型**
>     - **`'<自定义钩子名称>': () => void`**

```typescript
import { defineNuxtModule } from "nuxt/kit";

// 直接在模块文件中声明类型
declare module "nuxt/schema" {
  interface NuxtHooks {
    "custom:nuxt:build:event": (str: string) => void;
  }
}

// 在模块中添加 Nuxt 构建时钩子事件
export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.hook("custom:nuxt:build:event", (str) => {
      console.log("custom:nuxt:build:event hooks called", str);
    });
  },
});
```

##### 模块内触发 Nuxt 构建时钩子

通过 `defineNuxtModule()` 中 `setup(options,nuxt)` 提供的 **`nuxt.callHook()` 触发 Nuxt 构建时钩子**。

###### nuxt.callHook() 跨模块通信

- 在其他模块中触发，实现跨模块通信：

> 会**按照 `modules/` 目录下模块文件名顺序** 或者 **`nuxt.config.ts` 中 `modules` 数组的定义顺序**来执行。

```typescript
import { defineNuxtModule } from "nuxt/kit";

// 在模块中添加 Nuxt 构建时钩子事件
export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.callHook(
      "custom:nuxt:build:event",
      "其他模块触发 Nuxt 构建时钩子事件",
    );
  },
});
```

###### 模块执行顺序存在的问题

​	如果一个触发自定义 Nuxt 构建时钩子的**模块 A** 在**文件名排序**上**优先于**添加了自定义 Nuxt 构建时钩子的**模块 B** 执行，那么则这个模块 A 中**触发自定义 Nuxt 钩子的行为将会失效**！！！

如下图示：

![](media/模块执行顺序存在的问题.png)

所以推荐在模块内**通过定义 `module:done` 内置钩子事件**来**等所有模块加载完毕后，再触发其他模块添加的自定义 Nuxt 构建时钩子**。

###### modules:done 模块加载完毕触发

作用：**等待所有模块加载完毕后再执行**。适合用于**触发其他模块添加的自定义 Nuxt 构建时钩子事件**。

注意：一定要**使用 `await` 将 `nuxt.callHook()` 转化为异步任务**，等待**所有模块的同步代码执行完毕才会生效**，否则无意义。

```typescript
import { defineNuxtModule } from "nuxt/kit";

// 在模块中添加 Nuxt 构建时钩子事件
export default defineNuxtModule({
  setup(options, nuxt) {
    nuxt.hook("modules:done", async () => {
      await nuxt.callHook("custom:nuxt:build:event", "模块已加载完毕");
    });
  },
});
```

### EventBus 事件总线

由于客户端与服务器端创建的**自定义运行时钩子事件并不会自动销毁**，所以可以通过建立一个**事件总线**的解决方案来实现**统一管理自定义事件**，并**提供销毁自定义运行时钩子事件的方法**，以此达到**性能优化**。

```typescript
import type { HookResult } from "@nuxt/schema";
import type { RuntimeNuxtHooks } from "#app";

export interface EventBus {
  listeners: Map<keyof RuntimeNuxtHooks, Function>;
  on(
    event: keyof RuntimeNuxtHooks,
    callback: (args: any) => HookResult,
  ): () => void;
  emit(event: keyof RuntimeNuxtHooks, args: any): void;
  off(event: keyof RuntimeNuxtHooks): void;
}

export default defineNuxtPlugin((nuxtApp) => {
  // 创建事件总线
  const eventBus = {
    listeners: new Map<keyof RuntimeNuxtHooks, Function>(),
    // 订阅事件
    on(event: keyof RuntimeNuxtHooks, callback: (args: any) => HookResult) {
      if (this.listeners.has(event)) {
        return;
      }
      this.listeners.set(event, callback);

      nuxtApp.hook(event, callback);
      // 返回取消订阅事件的函数
      return () => this.off(event);
    },

    // 发布事件
    async emit(event: keyof RuntimeNuxtHooks, args: any) {
      if (this.listeners.has(event)) {
        const cb = this.listeners.get(event) as Function;
        await cb(args);

        // 同时触发自定义事件
        // nuxtApp.callHook(event, args);
      }
    },

    // 销毁事件总线
    off(event: keyof RuntimeNuxtHooks) {
      if (this.listeners.has(event)) {
        this.listeners.delete(event);
        nuxtApp.hooks.removeHook(event, () => {
          console.log("事件已销毁");
        });
      }
    },
  };
  nuxtApp.provide("eventBus", eventBus);
});
```

## 错误处理

Nuxt 4 提供了多层次的错误处理机制，覆盖从应用级别到组件级别的错误捕获和处理。

### 架构层次

```
┌─────────────────────────────────────────────────────────┐
│                   用户交互层                              │
│  • 事件处理错误                                           │
│  • UI 交互错误                                            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   组件错误层                              │
│  • onErrorCaptured (Vue 生命周期)                        │
│  • vue:error (Nuxt 钩子)                                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   应用错误层                              │
│  • app:error (Nuxt 钩子)                                 │
│  • error.vue (错误页面)                                  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   网络错误层                              │
│  • $fetch 拦截器                                         │
│  • useFetch 错误处理                                      │
└─────────────────────────────────────────────────────────┘
```

### 手动抛出错误

Nuxt 提供了以下 3 种方式用来手动抛出错误：

- **`throw new Error(errorMessage)`**
- **`throw createError(errorMessage | errorObject)`**
  - `errorMessage`：错误信息
  - `errorObject`：错误对象
    - `data`：抛出的错误数据
    - `message`：错误信息
    - `stack`：错误调用栈
    - **`statusCode`：状态码**
    - **`statusMessage`：状态信息**
    - **`fatal: true/false`：是否显示 `error.vue` 错误页面**
- **`throw showError(errorMessage | Error | { statusCode, statusMessage })`**

以上 3 个方式都返回一个 Error 对象，只不过在 Nuxt 中有不同的用途和行为表现。

#### 区别对比

| 特性                 | `throw new Error()`            | `createError()`                                    | `showError()`                              |
| :------------------- | :----------------------------- | :------------------------------------------------- | :----------------------------------------- |
| **使用环境**         | 客户端/服务端                  | 客户端/服务端                                      | 客户端（Nuxt 上下文）                      |
| **行为**             | 生产环境可能导致白屏，谨慎使用 | 服务端抛出会返回对应状态码，客户端抛出显示错误页面 | 仅在客户端有效，不会抛出异常（执行会中断） |
| **是否触发错误页面** | ❌ 否                           | ✅ 是（可配置）                                     | ✅ 是                                       |
| **HTTP 状态码**      | 500                            | 可自定义                                           | 500（默认）                                |
| **错误传播方式**     | 标准 JS 异常                   | 创建 Nuxt 错误对象                                 | 手动触发错误页面                           |
| **适用场景**         | 代码调试、非致命错误           | API 错误、页面错误                                 | 条件性错误显示                             |

#### new Error() 标准 JS 错误

行为：抛出标准 JS 错误，在开发环境显示错误覆盖层，生产环境可能导致页面白屏。【不推荐使用】

捕获栈：

- **`onErrorCaptured()`：组件内捕获**
- **`vue:error`：Vue 顶层错误事件钩子**

```typescript
try {
    // 业务逻辑....
} catch(error) {
    throw new Error('错误信息');
}
```

#### createError() Nuxt 错误对象

**行为**：创建 Nuxt 错误对象，可**自定义状态码**，可**根据 `fatal` 选项选择是否显示 `error.vue` 错误页面并触发 `app:error` 钩子**

捕获栈：

- **`onErrorCaptured()`：组件内捕获**
- **`vue:error`：Vue 顶层错误事件钩子**
- **`app:error`：应用级别错事件钩子**【可选，仅设置 `fatal: true`  触发】

```typescript
// server/api/users/[id].ts
export default defineEventHandler(async (event) => {
  if (!user) {
    // ✅ 推荐：会显示 error.vue 页面
    throw createError({
      statusCode: 404,
      statusMessage: 'User Not Found',
      message: `用户 ${id} 不存在`,
      data: { userId: id }  // 可传递额外数据
    })
  }
}
```

```vue
<script setup>
// 客户端使用
const { data, error } = await useFetch('/api/users/999')

if (error.value) {
  // 可以手动抛出 createError 显示错误页面
  throw createError({
    statusCode: error.value.statusCode,
    message: error.value.message
  })
}
</script>
```

#### showError() 手动显示错误页

**行为**：在客户端**主动显示 `error.vue` 错误页面**，不抛出异常，适合条件性错误显示。

捕获栈：

- **`onErrorCaptured()`：组件内捕获**
- **`vue:error`：Vue 顶层错误事件钩子**
- **`app:error`：应用级别错事件钩子，会显示 `error.vue` 错误页面**

```vue
<script setup>
const appConfig = useAppConfig()
const route = useRoute()

// 条件性错误显示
if (!appConfig.features.maintenance) {
  showError({
    statusCode: 503,
    statusMessage: 'Service Unavailable',
    message: '网站维护中，请稍后再试',
    data: { retryAfter: '30分钟' }
  })
}

// 权限检查
const { data: user } = await useFetch('/api/user')
if (!user.value?.isAdmin && route.path === '/admin') {
  showError({
    statusCode: 403,
    message: '您没有权限访问此页面'
  })
}
</script>
```

### 客户端错误处理

在 Nuxt中，Vue 应用错误处理的机制是**当子组件发生错误**时，根据**组件树的层次**依次**向上传递**的，传递途中**可以被父组件通过 `onErrorCaptured()` 接收来自子组件的错误并拦截处理**；而若错误一直没有被拦截则会**一路向上传递到 Vue 顶层应用**，最终需要通过 Nuxt 提供的 **`vue:error` 事件钩子来捕获并处理**。

错误传播途径：

```
子组件错误 throw new Error()
    ↓
父组件 onErrorCaptured() ← 可以捕获并拦截（return false）
    ↓
继续向上传递
    ↓
根组件/顶层组件
    ↓
【vue:error】Nuxt 钩子 ← 最终捕获点
```

#### onErrorCaptured(callback(error, vm, info)) 组件级错误处理

作用：**用于组件内对错误的拦截与处理**。

参数：

- **`callback(error, instance, info)`：发生错误时触发的回调函数**

  - **`error`：Error 错误对象，包含传递的错误信息**

  - **`vm`：抛出错误的子组件实例**

  - **`info`：发生错误的来源信息**

返回值：**`onErrorCaptured()`** 默认会**返回一个 `Error` 错误对象**，用来**继续向上传播**；若想要阻止该行为，表示错误在本组件内处理，则需**在回调函数尾部添加 `return false`**，表示**停止向上传播**，若不添加，则错误依然会向上传递给父组件。

示例：

```vue
<script setup lang="ts">
// 组件级错误处理，在组件中定义errorCaptured钩子函数拦截来自子组件的错误
onErrorCaptured((err, instace, info) => {
  console.log("子组件发生错误：", err, instace, info);
  return false;
});
</script>
```

#### vue:error 钩子

作用：定义 Vue 应用顶层错误处理。

描述：当**客户端子组件抛出错误但一直未经过 `onErrorCaptured()` 拦截而一路向上传递到 Vue 应用顶层**时，**由 `vue:error` 钩子捕获并处理**。

定义：在 **`defineNuxtPlugin(callback(nuxtApp))` 内通过 `nuxtApp.hook()`** 函数注册钩子。

```typescript
export default defineNuxtPlugin((nuxtApp) => {
  // 捕获传递到 Vue 顶层的错误并处理
  nuxtApp.hook('vue:error', (error, instance, info) => {
    console.error('🔴 [组件错误]:', {
      message: error.message,
      component: instance?.$options.name,
      lifecycle: info,
      stack: error.stack
    })
    
    // 上报到监控服务
    reportError(error, { 
      type: 'component',
      component: instance?.$options.name 
    })
  })
});
```

参数：

- **`callback(error, instance, info)`：发生错误时触发的回调函数**

  - **`error`：Error 错误对象，包含传递的错误信息**

  - **`vm`：抛出错误的子组件实例**

  - **`info`：发生错误的来源信息**

### 应用级错误处理

#### app:error 错误捕获钩子

作用：**应用级错误发生时调用**。

描述：**会渲染 `app/error.vue` 错误页面**，并在 `error.vue` 页面通过 **`clearError()` 消除错误，**继而**触发 `app:error:cleared` 钩子**。

定义：在 **`defineNuxtPlugin(callback(nuxtApp))` 内通过 `nuxtApp.hook()`** 函数注册钩子。

```typescript
// app/plugins/error-handling.ts
export default defineNuxtPlugin((nuxtApp) => { 
  // 应用级错误（会显示 error.vue）
  nuxtApp.hook('app:error', (error) => {
    console.error('🟠 [应用错误]:', {
      message: error.message,
      statusCode: error.statusCode,
      stack: error.stack
    })
    
    // 上报致命错误
    reportError(error, { 
      type: 'application',
      fatal: true 
    })
  })
})
```

参数：

- **`callback(error)`：发生错误时触发的回调函数**
  - **`error`：Error 错误对象，包含传递的错误信息**

#### error.vue 自定义错误页面

默认情况下，当应用发生错误时会渲染 Nuxt 默认的错误页面。

可以**在 `app/` 目录下自定义 `error.vue` 错误页面**，这样 Nuxt 就会在**发生应用级错误时渲染 `app/error.vue` 错误页面**。

注意：**只有在渲染显示了 `error.vue` 错误页面时，才会触发 `app:error` 钩子**。

```vue
<!-- app/error.vue -->
<script setup>
import { clearError } from "#app";

const props = defineProps({
  error: Object,
});

const handleClearError = () => {
  // 调用 clearError 函数会触发 'app:error:cleared' 钩子
  // 然后可以重定向到首页或其他安全页面
  clearError({ redirect: "/" });
};
</script>

<template>
  <div class="error-page">
    <h1>出错了！</h1>
    <p>状态码: {{ error.statusCode }}</p>
    <p>错误信息: {{ error.message }}</p>
    <button @click="handleClearError">返回首页</button>
  </div>
</template>
```

#### 错误清除

##### clearError(redirect?) 错误清除

作用：**清除当前正在处理的 Nuxt 错误**。并选择**重定向到安全页面**。

描述：一般是在 `error.vue` 错误页面中定义，并选择重定向回到首页，在这个过程中会**触发 `app:error:cleared` 错误清除钩子**。

```typescript
clearError({ redirect: "/" });
```

##### app:error:cleared 错误清除钩子

作用：**错误清除时调用**。用于事后一些行为分析统计。

定义：在 **`defineNuxtPlugin(callback(nuxtApp))` 内通过 `nuxtApp.hook()`** 函数注册钩子。

```typescript
// app/plugins/error-handling.ts
export default defineNuxtPlugin((nuxtApp) => {   
  // 错误清除回调
  nuxtApp.hook('app:error:cleared', (error) => {
    console.log('🟢 [错误清除]:', error?.message)
    
    // 发送用户行为分析
    analytics.track('error_recovered', {
      error: error?.message,
      url: window.location.pathname
    })
  })
})
```

参数：

- **`callback(error)`：错误清除时触发的回调函数**
  - **`error`：Error 错误对象，包含传递的错误信息**

## nuxt.config.ts 全局配置

`nuxt.config.ts` 文件位于 Nuxt 项目根目录，用于覆盖或扩展应用行为。

最简配置文件导出包含配置对象的 `defineNuxtConfig` 函数。`defineNuxtConfig` 辅助函数全局可用，无需导入。

```typescript
export default defineNuxtConfig({
  // 我的 Nuxt 配置
})
```

`nuxt.config.ts` 配置文件包含如下常用配置：

### hooks 

TODO：做个总结，输出脑图，加强体系记忆

### 运行环境配置

Nuxt 4 的运行环境配置通过 `runtimeConfig` API 实现，核心原则是**安全隔离**：**私有变量绝不泄漏到客户端**，而公共变量可以安全地在两端共享。

#### runtimeConfig 运行时默认配置

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  runtimeConfig: {
    // 私有变量 - 仅在服务端可访问（不会泄漏到客户端）
    databaseUrl: process.env.NUXT_DATABASE_URL,
    jwtSecret: process.env.NUXT_JWT_SECRET,
    
    // 公共变量 - 客户端和服务端都可访问
    public: {
      apiBase: process.env.NUXT_PUBLIC_API_BASE || '/api',
      appName: 'My App'
    }
  }
})
```

在运行时可以通过 **`useRuntimeConfig()`** 函数来获取与修改运行时配置。

#### $production / $development 环境覆盖

Nuxt 4 的环境覆盖配置允许你为**不同环境**（开发、生产、测试等）设置不同的配置值，而无需修改代码。

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  // 默认配置（所有环境共享）
  app: {
    head: {
      title: 'My App'
    }
  },
  
  // 开发环境特定配置
  $development: {
    app: {
      head: {
        title: '[DEV] My App'  // 开发环境标题
      }
    },
    nitro: {
      storage: {
        redis: {
          driver: 'fs',
          base: './.dev-cache'
        }
      }
    }
  },
  
  // 生产环境特定配置
  $production: {
    app: {
      head: {
        title: 'My App - Production'
      }
    },
    nitro: {
      storage: {
        redis: {
          driver: 'redis',
          host: process.env.REDIS_HOST,
          port: 6379
        }
      }
    }
  }
})
```

#### .env 环境变量覆盖

Nuxt CLI 在**开发、构建和生成时内置支持读取 `.env` 文件**。但当你运行构建后的服务器时，**不会读取 `.env` 文件**。

特性：`runtimeConfig` 运行时配置值会在**运行时**被**匹配的 `.env`环境变量自动替换**。

> 注意：必须在 `nuxt.config.ts` 中预先声明变量，才能被环境变量覆盖

```shell
# .env - 所有环境通用
NUXT_APP_NAME=My App

# .env.development - 开发环境
NUXT_PUBLIC_API_BASE=http://localhost:3000/api
NUXT_APP_NAME=[DEV] My App

# .env.production - 生产环境
NUXT_PUBLIC_API_BASE=https://api.example.com
NUXT_DATABASE_URL=postgresql://prod:password@localhost:5432/mydb

# .env.test - 测试环境
NUXT_PUBLIC_API_BASE=http://test-api.example.com
NUXT_DATABASE_URL=sqlite::memory:
```

##### 加载顺序

```
.env                    # 基础配置，总是加载
.env.local              # 本地覆盖，不提交 Git
.env.[mode]             # 环境特定配置（如 .env.production）
.env.[mode].local       # 环境特定的本地覆盖
```

##### 命名规则

Nuxt 规定 `.env` 环境变量**必须以 `NUXT_` 为前缀开头，字母全大写**，并且**每个单词都以 `_` 分隔**，**一旦与 `runtimeConfig` 运行时配置同名**，则会以 **`.env` 环境变量覆盖`runtimeConfig` 运行时配置**。

| 配置类型     | 环境变量格式                | 示例                     |
| :----------- | :-------------------------- | :----------------------- |
| **私有配置** | `NUXT_` + 大写下划线        | `NUXT_API_SECRET`        |
| **公共配置** | `NUXT_PUBLIC_` + 大写下划线 | `NUXT_PUBLIC_API_BASE`   |
| **嵌套对象** | 使用 `_` 分隔层级           | `NUXT_REDIS_HOST`        |
| **数组**     | 使用 `_` 加索引             | `NUXT_ALLOWED_ORIGINS_0` |

| 配置项                         | 环境变量名             | 说明     |
| :----------------------------- | :--------------------- | :------- |
| `runtimeConfig.apiSecret`      | `NUXT_API_SECRET`      | 私有变量 |
| `runtimeConfig.public.apiBase` | `NUXT_PUBLIC_API_BASE` | 公共变量 |
| `runtimeConfig.databaseUrl`    | `NUXT_DATABASE_URL`    | 私有变量 |

即环境变量**用 `NUXT_PUBLIC_` 前缀覆盖公共变量**，**无前缀覆盖私有变量**。

##### 加载规则

- **开发/构建环境中：`.env` 文件生效**

  - Nuxt CLI 内置支持，在 `dev`、`build`、`generate` 时会自动读取项目根目录的 `.env` 文件
  - 支持通过 `--dotenv` 标志指定不同文件：

  ```shell
  npx nuxt dev --dotenv .env.local
  ```

- **生产环境中：`.env` 文件不生效**

  - **`.env` 文件不会被读取**
  - 必须使用托管平台的环境变量功能设置
  - 部署时通过系统环境变量传递：

  ```shell
  DATABASE_HOST=mydatabaseconnectionstring node .output/server/index.mjs
  ```

- **生产预览（`npm preview`）**：

  - `nuxt preview` 命令会加载 `.env` 文件到 `process.env`
  - 仅用于本地生产预览，**不要**在生产环境依赖此行为

##### `app` 命名空间

Nuxt 内部使用的 `app` 命名空间，包含 `baseURL` 和 `cdnURL` 配置：

| 配置项        | 环境变量            | 说明                    |
| :------------ | :------------------ | :---------------------- |
| `app.baseURL` | `NUXT_APP_BASE_URL` | 应用根 URL              |
| `app.cdnURL`  | `NUXT_APP_CDN_URL`  | CDN URL（用于静态资源） |

#### 配置优先级

```
1. 默认配置 (defaults)
        ↓
2. 环境特定配置 ($development, $production)
        ↓
3. .env 文件中的环境变量
        ↓
4. 系统环境变量
        ↓
5. 运行时直接传入的值（最高优先级）
```

[^1]: 注意点

