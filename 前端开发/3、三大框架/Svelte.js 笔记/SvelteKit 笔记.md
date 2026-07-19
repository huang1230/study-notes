# SvelteKit

## 介绍

SvelteKit 是一个使用 Svelte 快速开发强大、高性能的Web应用程序脚手架工具。Svelte 与 SvelteKit 之间的关系，相当于 `React` 与 `Next.js`，或者 `Vue` 与 `Nuxt.js`。也就是说，前者是组件框架/库，后者是使用这个组件框架/库来编写 Web 应用的框架。

SvelteKit 可以帮助开发者快速构建应用程序，基于遵循最佳实践的基础上提供了路由器、构件优化、离线支持、预加载、SSR 等功能。

官网：https://kit.svelte.dev/

## 创建项目

创建 SvelteKit 项目的方式有 2 种：

- **直接通过 `svelte@latest`  进行构建**

SvelteKit 的使用方式与 vite 类似，直接通过 `npm create` 指令即可使用 SvelteKit 创建一个项目：

> **`npm create svelte@latest` 会先在本地下载一个 `create-svelte` 脚手架工具，再通过该工具进行项目构建。**
>
> > **`create-svelte` 是 `svelte` 项目的脚手架，相当于 `vue-cli`** ，用于**默认构建 `svelte` 官方提供的预设模板项目**，同时将 `svelte.config.js` 配置为最佳实践。

```shell
npm create svelte@latest my-app
```

- **通过 `vite` 集成工具选择 `SveltKit` 选项进行构建**

```shell
npm create vite@latest
```

### Q&A 过程

根据不同的选项来动态构建不同的项目依赖结构：

- `Which Svelte app template?`：选择哪一种 Svelet 程序模板
  - `SvelteKit demo app`：一个包含了猜谜小游戏的 Svelte 示例程序
    ![image-20231201165638477](media/image-20231201165638477.png)
  - **` Skeleton project`：会生成一个基本的应用骨架，**正式的项目应该使用这个类型
  - ` Library project`：写类库可以使用这个类型，例如 UI 组件库，目前这个 package 功能仍在实验性阶段，但是已经基本可用。
- `Add type checking with TypeScript?`：是否添加 TS 检查器
  - `Yes, using JavaScript with JSDoc comments`：配合 JSDoc 一起使用
  - `Yes, using TypeScript syntax`：使用 TS 语法
  - `No`
- `Select additional options (use arrow keys/space bar)`：添加其他选项依赖 (多选项)
  -  ◻ `Add ESLint for code linting`：添加ESLint用于代码linting
  - ◻ `Add Prettier for code formatting`： 添加Prettier用于代码格式化
  - ◻ `Add Playwright for browser testing`：添加Playwright进行浏览器测试
  - ◻ `Add Vitest for unit testing`：添加Vitest进行单元测试
  - ◻ `Try out Svelte 5 beta`：试用Svelte 5 beta

### 项目结构

一个典型的 SvelteKit 项目结构如下：

![](media/SvelteKit 基本项目结构.png)

> 可以看到，SvelteKit 项目中有 `vite.config.js` 文件，这是因为 **SvelteKit项目实际上只是一个使用[`@sveltejs/kit/vite`](https://kit.svelte.dev/docs/modules#sveltejs-kit-vite)插件以及任何其他[Vite配置](https://vitejs.dev/config/)的[Vite](https://vitejs.dev/)项目。**

目录说明：

#### src

源代码目录。**`src` 目录下除了 `app.html` 和 `routes` 目录是必须的之外，其他文件都是可选的**。

##### /lib 工具库

作用：**`src/lib` 目录是专门用于存放项目中的一些工具库代码文件的**。

**同时 Svelte 会自动把 `src/lib` 目录注册一个 `$lib` 的别名，这样当其他文件引入 `src/lib` 目录时，只需要使用 `$lib` 别名即可**。

```js
import file from '$lib' // 相当于 => ../../lib
```

##### /routes 路由

作用：**用于存放项目中的路由文件**。**SvelteKit 框架规定以文件夹与文件的命名以及相关嵌套关系来创建项目中一系列的路由机制**。

#### static

说明：**项目静态资源存放位置。**

#### app.html 入口

**`src/app.html` 文件是整个 SvelitKit 项目的视图模板，整个项目的依赖代码最终都会解析并渲染到 `app.html` 文件中**，**所有 Svelte 组件中生成的页面结果都会替换 `app.html` 文件中的 `%sveltekit.head%` 和 `%sveltekit.body%` 占位符，以此进行渲染**。相当于 `index.html`。

 它使用 **`%%`来输出 Node.js 本地开发服务器注入的相关变量内容**。其中：

- **`%sveltekit.head%`：用于输出组件中 `<svelte:head>` 标签内的内容，并放在 `<head>` 标签内。**

- **`%sveltekit.body%`**：**用于标识渲染页面的固定标记。我们无法控制，它应该放在一个非 `<body>` 标签的任何 `<div>` 容器内，用于作为渲染页面的容器，如果没有该标记，程序会报错。**

- **`%sveltekit.assets%`**：**一个标识符，会被替换为 `./` 相对路径。由于项目经过编译构建之后，会将 `/static` 内的内容与 `app.html` 放在同一目录下，所以 `%sveltekit.assets%` 就是用于引用 `/static` 内的静态资源，等同于编译打包过后的 `./` 相对路径**。

  - ```html
    <script src="%sveltekit.assets%/ass.js"></script>
    <!-- 引用 /static 目录下的 ass.js 文件 -->
    ```

#### package.json

当您使用`npm create svelte@latest`创建项目时，您还会注意到`package.json`包含`"type": "module"`这意味着`.js`文件被解释为带有`import`和`export`关键字的原生JavaScript模块。传统的CommonJS文件需要`.cjs`文件扩展名。

#### svelte.config.js

该文件是 **Svelte 和 SvelteKit 框架的运行配置文件。**

#### .svelte-kit/

这是一个临时目录，不需要理会这个文件夹， `.svelte-kit` 目录是 SvelteKit 项目每次编译后生成的，用于暂存构建结果，可以随时删除它，在下一次运行`npm run dev` 或 `npm run build` 时都会重新生成。

也可以通过修改 `svelte.config.js` 的 `kit.outDir` 配置来设定构建结果的暂存目录：

```js
import adapter from '@sveltejs/adapter-auto';

/** @type {import('@sveltejs/kit').Config} */
const config = {
	kit: {
		adapter: adapter(),
    outDir: 'dev'
	}
};

export default config;
```

### 项目准备

在安装依赖包之前，应该先将 `package.json` 中 `devDependencies` 下的 `"@sveltejs/adapter-auto": "next"`改为 `"@sveltejs/adapter-node": "next"`。表示为**该 SvelteKit 项目的发布与部署环境是 node。**

#### adapter 适配器

**SvelteKit 将项目的发布与部署目标抽象成了一个适配器 `adapter`**，它是 SvelteKit 的特色之一，**开发者可以为不同的部署目标编写对应的适配器**，例如阿里云和腾讯云等。

官方默认提供了如下适配器：

- [adapter-cloudflare](https://link.zhihu.com/?target=https%3A//github.com/sveltejs/kit/blob/master/packages/adapter-cloudflare)
- adapter-cloudflare-workers
- [adapter-netlify](https://link.zhihu.com/?target=https%3A//github.com/sveltejs/kit/blob/master/packages/adapter-netlify)
- [adapter-vercel](https://link.zhihu.com/?target=https%3A//github.com/sveltejs/kit/blob/master/packages/adapter-vercel)
- `adapter-node`，生成常规 Node 站点
- `adapter-static`，生成静态站点

由于适配器有点多，所以官方创建了一个特殊的适配器 `adapter-auto`，它是一个自动为你选择适配器的适配器。它会根据所在的环境自动选用这四个适配器之一：`cloudflare`、`netlify`、`vercel` 和 `Azure swa`，如果你部署的环境是这四个之一，则只需使用一个 `adapter-auto` 即可，其他事情 `Kit` 自动帮你处理好。

不过，国内一般部署的目标通常是云服务器，例如阿里云ECS、腾讯云CVM等，或者 `Serverless` 环境，`adapter-auto` 没有内置这些部署环境，因此我们用回最原始的 `adapter-node`。

此外，还需要修改一个地方，`svelte.config.js`，将：

```js
import adapter from '@sveltejs/adapter-auto'
```

改为：

```js
import adapter from '@sveltejs/adapter-node'
```

之后便可以通过 `npm install` 安装依赖包了。

请注意：**即便你不作修改默认就使用 adapter-auto，你在开发时（dev 模式）仍然能够看到跟 adapter-node 一样的结果，这是因为 Kit 使用了 Vite 开发服务器，这和 Node 本质上没有什么差别的缘故。**

但是，你在 build 最终生产环境的结果时将会面临失败，此时你必须明确指定部署环境。

因此建议你一开始就指定 adapter-node 这个适配器。

## 核心概念

### 路由

**SvelteKit 框架规定以文件夹与文件的命名以及相关嵌套关系（文件系统）来创建项目中一系列的路由机制**。SvelteKit 项目中的每一个页面都是 `.svelte` 组件。故，所有能被作为页面展示的  Svelte 组件都应该放在 `/src/routes` 目录下。

而如果想要配置为其他目录，例如 `/src/pages`，则可以通过 `svelte.config.js` 文件修改 `kit.files.routes` 配置为如下：

```js
import adapter from '@sveltejs/adapter-node'

/** @type {import('@sveltejs/kit').Config} */
const config = {
  kit: {
    adapter: adapter(),
    files: {
      routes: 'src/pages'
    }
  }
}

export default config
```

#### URL 路由规则

通常情况下，页面的默认入口组件都是以 `default` 或 `index` 来命名的，但 SvelteKit 有所不同，**它的默认页是 `+page.svelte`**。

> **只有文件名的前缀是 `+` 号的 svelte 文件，才会被认为是路由页面文件。**而没有 `+` 号前缀的 `.svelte` 就被视为禁止路由的普通组件文件。
>
> 规范：**每一条路由，均使用一个文件夹来表示，其默认页面使用 `+page.svelte` ，与此路由相关的其他相关文件，全部放置在该文件夹中。**
>
> > 注意：**路由 URL 是大小写敏感的，如 `about` 和 `About` 是不同的两条路由，此外 `+page.svelte` 也必须都为小写，使用 `+Page.svelte` 是错误的写法。**

路由创建规则：

- 新建一个路由：

  - **新建一个文件夹，代表一个路由，文件夹名即是路由名。**

    注意：**如果一个路由文件夹下没有 `+page.svelte` 文件，则该路由是无效的，会 404！！**

  - 嵌套路由：**以嵌套文件夹的形式创建**

如图所示：

![](media/路由示例.png)

**而如果只是想创建一个组件，那么不需要以 `+page.svelte` 进行命名。**

#### 动态路由 :id

在 SvelteKit 中，**若想创建一个动态路由的组件，需要在 `src/routes` 下创建一个以`[id]`命名的文件夹，并创建一个 `+page.svelte` 文件，这就是一个具有动态参数的 URL 路由组件**。

> 注意，是中括号括起的 `[id]` 而不是 `:id`，因为 Windows 下，文件夹名不允许包含 `:` 冒号。

路由 URL 与文件夹对应关系：

| 路由         | 文件夹                    | 页面组件文件 |
| ------------ | ------------------------- | ------------ |
| / (根路由)   | /src/routes               | +page.svelte |
| /articles    | /src/routes/articles      | +page.svelte |
| /articles/12 | /src/routes/articles/[id] | +page.svelte |

> **一条 URL 路由有多少个斜杠 `/`，`src/routes` 下就应该存在多少个对应的文件夹。**
>
> > 注意：**无论多级路由的文件夹是否存在 `+page.svelte` 文件，但文件系统的嵌套关系是一定要创建的。**
> >
> > > 也就是说，`/compute/cate/1001` 路由：`/compute/cate/[id]` 这个文件系统关系一定要存在，`/compute` 或 `/compute/cate` 其中是否有 `+page.svelte` 都无所谓。



