# Svelte

> 参考文档：https://www.zhihu.com/column/c_1405933009144664064

## 简介

Svelte 是一个用于快速构建用户视图界面的开源 JavaScript 框架，通过将 `.svelte` 代码转换为流畅的UI界面，简化了 Web 应用程序的搭建。该框架有一个关键区别在于：Svelte 在 构建/编译阶段 将你的应用程序转换为理想的 JavaScript 应用程序，而不是在 运行阶段 解释应用程序的代码，因此其比 React 、Vue 更快。

Svelte 最终会将源代码编译成一个独立的小型 JavaScript 模块，确保浏览器能尽可能少地完成工作，从而提高加载速度。

> Svelte编译时按需引入框架自己，不像react vue要引入框架全部，svelte包体积可能更小

> Svelte 最终会经过类似于 treeshaking 摇树的机制将我们编写的源代码构建成一个清晰可见的 JavaScript 模块文件并导入到页面中使用。

Svelte 之所以快的原因在于：

- **无虚拟 DOM**：Svelte 在没有虚拟 DOM 机制的情况下实现了与 React 和 Vue 相同的功能，意味着不需要虚拟DOM 及相关的 diff 算法模块，从而获得更好的性能优势（React 最大的就是虚拟 DOM 模块）。
- **减少代码量**：Svelte 将源代码编译成体积小、不依赖框架的普通 JS 代码，让 Web 应用程序无论启动还是运行都变得迅速。
- **响应式能力**：Svelte 与 React 一样，可以对页面的数据变化做出响应，且不需要浏览器做额外的工作来讲组件转换为 DOM 操作，将数据更改体现为JavaScript 代码。

### 背景

Svelte 的作者是 Rollup、Reactive.js 库的作者 Rich Harris。他是一个纽约时报的作者，为了更好的写报道而学了编程进而开发出了Rollup 和 Reactive.js 这类优秀的轮子。

> 他设计 Svelte 的核心思想在于『通过静态编译减少框架运行时的代码量』，也就是说，vue 和 react 这类传统的框架，都必须引入运行时 (runtime) 代码，用于虚拟dom、diff 算法。Svelted完全溶入JavaScript，应用所有需要的运行时代码都包含在`bundle.js`里面了，除了引入这个组件本身，你不需要再额外引入一个运行代码。

#### 受欢迎程度

> JS 榜单：https://risingstars.js.org/2022/en
>
> JS 框架榜单：https://2022.stateofjs.com/zh-Hans/libraries/front-end-frameworks/

目前 Svelte 只在国外有着较高的热度，但在国内却一直无人问津。而在国外的 StackOverflow 排名中，无论是打包体积大小、页面加载速度 等方面，Svelte 都排列第一，它也被预测为未来十年可能取代React和Vue等其他框架的新兴技术。

##### 开发者认知度（热度）

从2019年开始, Svelte出现在榜单中。2022年，Svelte在开发者认知度排行榜中超越了Qwik，跃升到了第二位。

![img](media/2022前端框架认知度排行.png)

##### 市场占有率

2020年开始，Svelte 的市场占有率从第6名跃升到第4名，仅次于 React、Angular、Vue 老牌前端框架。

![img](media/2022前端框架使用率排行.png)

##### 开发者关注度

在开发者关注度排行方面，Svelte 荣登第一。

![img](media/2022前端框架关注度排行.png)

##### 开发者满意度

在开发者满意度方面，Svelte 一直排行第二甚至第一的位置上，相比Vue、React、Angular 这几个老牌框架，则是一跌再跌，如今都已掉出前三之列。

> **Solid 也是推行无虚拟 DOM 的形式进行构建响应式**，只不过在语法上，**Svelte 、Vue 属于 template 语法阵营，React、Solid 属于 JSX 语法阵营**

![img](media/2022前端框架满意度排行.png)

### 对比 React、Vue

如今，Svelte 已经成为继React、Vue、Angular 之后，排名第4的 Web 框架。与前几个传统框架对比，Svelte 主要有如下优势：

> React、Vue 在浏览器使用时都会引入体积比较庞大的 `run-time` 运行时代码，用于虚拟DOM、diff 算法等其他内置功能的支持，而 Svelte 却不这么做，它是先在编译阶段使用自己的核心库将源代码编译过后，最后产出一个完全由 JavaScript 代码组成且没有任何其他依赖项的 JavaScript 模块， 应用所有需要的运行时代码都包含在`bundle.js`里面了，除了引入这个组件本身，你不需要再额外引入一个运行代码，从而大大减小了打包体积。
>
> > Svelte 与诸如 React 和 Vue 等 JavaScript 框架类似，都怀揣着一颗让构建交互式用户界面变得更容易的心。
> > 但是有一个关键的区别：Svelte 在 构建/编译阶段 将你的应用程序转换为理想的 JavaScript 应用，而不是在 运行阶段 解释应用程序的代码。这意味着你不需要为框架所消耗的性能付出成本，并且在应用程序首次加载时没有额外损失。
> > 你可以使用 Svelte 构建整个应用程序，也可以逐步将其融合到现有的代码中。你还可以将组件作为独立的包（package）交付到任何地方，并且不会有传统框架所带来的额外开销。

- 容易上手

- **No Runtime 无运行时代码**

  > React 和 Vue 都是基于运行时的框架，当用户在你的页面进行各种操作改变组件的状态时，框架的运行时会根据新的组件状态（state）计算（diff）出哪些DOM节点需要被更新，从而更新视图。
  >
  > 这就意味着，框架本身所依赖的代码也会被打包到最终的构建产物中。这就不可避免增加了打包后的体积，有一部分的体积增加是不可避免的，那么这部分体积大约是多少呢？请看下面的数据：
  > ![](media/打包体积明细.png)
  >
  > 常用的框架中，最小的`Vue`都有`58k`，`React`更有`97.5k`。 我们使用React开发一个小型组件，即使里面的逻辑代码很少，但是打包出来的bundle size轻轻松松都要100k起步。对于大型后台管理系统来说，100k 不算什么，但是对于特别注重用户端加载性能的场景来说，一个组件100k 多，还是太大了。

- 打包体积小

  > 如果你特别在意打包出来的体积，Svelte 就是一个特别好的选择。下面是`Jacek Schae`大神的统计，使用市面上主流的框架，来编写同样的Realword 应用的体积：
  >
  > ![](media/框架打包体积排名.png)
  >
  > 从上图的统计，Svelte简直是神奇！竟然只有 9.7 KB ! 果然魔法消失 UI 框架，无愧其名。
  >
  > 可以看出，`Svelte`的`bundle size`大小是`Vue`的1/4，是`React`的1/20，体积上的优势还是相当明显的。

- **Less-Code ——写更少的代码**

  > 在写`svelte`组件时，你就会发现，和 Vue 或 React 相比只需要更少的代码。
  >
  > > 下面的例子，可以看出`Svelte`和`React`的不同：
  > >
  > > React:
  > >
  > > ```react
  > > const [count, setCount] = useState(0);
  > > 
  > > function increment() {
  > >   	setCount(count + 1);
  > > }
  > > ```
  > >
  > > Svelte:
  > >
  > > ```js
  > > let count = 0;
  > > 
  > > function increment() {
  > >   	count += 1;
  > > }
  > > ```
  > >
  > > 对比 React、Vue的应用，使用 Svelte 写的应用代码都要远远少于前两者

- **Hight-Performance ——高性能**

  > 通过使用主流框架来着 RealWorld 应用，使用 Chrome 的**[Lighthouse Audit](https://link.zhihu.com/?target=https%3A//developers.google.com/web/tools/lighthouse/)**测试性能，得出数据是**Svelte 略逊于Vue, 但好于 React。**
  >
  > ![](media/框架性能评测.png)

- 没有 `this`

### 特点

Svelte 可以让您提高效率，只需要初学者会 HTML、CSS、Javascript 三要素即可，而 React、Vue 还需要学习类型脚本和 JSX 这样的技能。

除此之外，Svelte 不依赖于在运行时加载的复杂库，相反，它会编译源代码，并加载一个很小的体积包，通过体积差异来换取更快的加载速度。

与 Vue 和 React 不同，**Svelte 不需要初始化的任何脚手架（Vue需要 vue-cli，React 需要 create-app），因为它只是基于 HTML、CSS 、JavaScript 三要素来编写，所以，`.svelte` 文件源代码看起来就像是普通的 `.html` 文件一样**。

#### 好处

- 更好的开发体验
- **模块化 CSS：默认情况下，Svelte 的 `<style>` 样式有自己的作用域 （类似于 Vue 的 `scoped`） ，意味着当 `.svelte` 文件在编译后，会为每个元素生成唯一的 hash 类名，以此确保独立性**。
- 内置动画：在 Svelte 中内置了强大的交互动画功能，无需额外的第三方包
- 更小的体积

#### 缺点

- **没有更强大的的支持**。虽然 Vue.js 和 [Angular ](https://so.csdn.net/so/search?q=Angular&spm=1001.2101.3001.7020)得到了 Google 的支持，而 React 得到了 Facebook 的支持——这两个都是强大的 IT 巨头，但 Svelte 到目前为止还没有任何主要的支持。当然，这是一个非常年轻的框架，将来可能会得到支持。

- **生态不成熟，相关成熟的 UI 库太少**。

  > ![](media/框架UI库分类.png)
  >
  > > 在构建大型前端项目时，我们在选择框架的时候就需要考虑更多的事情。Svelte 目前尚处在起步阶段，对于大型项目必要的**单元测试**并没有完整的方案。目前在大型应用中使用 Svelte , 需要谨慎评。Svelte 需要从0开始 ”抄“ 出来一个toast或者弹窗组件出来，可能会带来额外的开发量和做好加班的准备。
  > >
  > > - **Svelte 原生不支持预处理器，比如说`less`/`scss`，需要自己单独的配置 webpack loader。**
  > > - **Svelte 原生脚手架没有目录划分**
  > >
  > > > 注意的一点是，React / Vue等框架自带的`runtime`虽然会增加首屏加载的`bundle.js`，可是当项目变得越来越大的时候，框架的`runtime`在`bundle.js`里面占据的比例也会越来越小，这个时候我们就得考虑一下是不是存在一个Svelte生成的代码大于React和Vue生成的代码的阈值了。

- **小社区**。Svelte 现在不是很流行。例如像找UI库这样简单的事情可能会很耗时。并且在没有 UI Kits 的情况下使用 JS 比看起来要困难得多。

- **路由问题**。如果没有普通路由器，甚至无法创建单页 Web 应用程序。目前，Svelte 的选择并不多，主要是在两个选项之间进行选择，这两个选项都不好。可以链接您的路由器，但需要更多的时间和精力。

- **还不支持跨平台应用程序**。必须在 ReactNative 中完全重写移动应用程序或使用硬连线的 NativeScript，但要手动完成。

#### 什么时候使用 Svelte.js？

虽然 Svelte 有很多好处，但是由于 Svelte 刚起步，相关的生态以及内置功能并没有React、Vue 这样的传统框架强大丰富，所以目前 Svelte 更适合以下网站的搭建：

- **单页应用程序**
- **适用于低功耗设备的应用程序**：使用 Svelte 创建的应用程序代码更少，这实际上意味着要下载的数据更少，这对于低功耗设备来说是完美的。
- **具有交互式可视化的应用程序**：没有运行时的框架要方便得多，因为它可以让视觉效果更具响应性。

## 创建工程

Svelte 支持由vite、webpack 或者自带的脚手架工具来创建 Svelte 项目。

- Vite：`npm create vite@latest`，直接选择 Svelte 即可
- Svelte 自带：`npx degit sveltejs/template <app 名称>`
  - 不同的是：Svelte 自带的脚手架工具创建的工程是以 Rollup 作为编译工具来运行的

注意：**Node.js 版本必须为 16+，否则由项目启动会报错 preformance is not defined ！**

### vite 创建工程

#### 目录结构

![](media/目录结构.png)

其他的没啥好说的，Svelte 以 `.svelte` 作为组件文件的后缀名。

> VSCode 插件：Svelte for VS Code 语法高亮插件

- App.svelte：主组件
- main.js：入口
- svelte.config.js：Svelte 工程相关配置

#### 三要素

整个 Svelte 组件文件由 `<script>`、其他视图元素、`<style>` 三要素构成。

- `<script>`：逻辑层，**有且仅有一个**
- 视图层
- `<style>`：样式层，**有且仅有一个**

```html
<script>
  // 逻辑写在此处
</script>

<style>
  /* 样式写在此处 */
</style>

<!-- 标记写在此处 (0个或多个)  -->
```

#### vite-plugin-inspect 查看构建源代码

`vite-plugin-inspect` 插件：用于查看构建前/后的源代码对比工具。

下载、安装：

```shell
$npm install vite-plugin-inspect --save-dev
```

配置：

```javascript
import { defineConfig } from 'vite'
import { svelte } from '@sveltejs/vite-plugin-svelte'
import vitePluginInspect from 'vite-plugin-inspect'
// https://vitejs.dev/config/
export default defineConfig({
  plugins: [svelte(), vitePluginInspect()]
})
```

配置好，启动项目之后，可通过 `http://localhost:5173/__inspect` 访问查看。

![](media/vite-plugin-inspect 插件.png)

## 响应式

### {} 插值表达式

Svelte 默认为**每个赋值的变量都视为一个响应式数据，只要在页面中通过 `{}` 语法输出即会自动输出变量值**。

> **Svelte 内部实现了DOM与程序状态保持同步的响应性系统，不同于vue及react的虚拟DOM，svelte将赋值语句替换成一些代码，这些代码将通知Svelte更新DOM**。

> 要更改组件的状态并触发重新渲染，只需将其赋值给一个变量即可：

```html
<script>
	let name = "hello world"
</script>

<p>
  {name}
</p>

<!-- 输出 hello world -->
```

#### 基本用法

Svelte 提供了**`{}` 单花括号**作为**表达式输出指令，最终输出的都会是一个字符串**。效果等同于 Vue 的 `{{}}`。

可用于输出响应式数据、绑定动态属性、输出表达式等等操作...

```html
<script>
	let name = "hello"
</script>

<span>{name}</span>
<p>
  {name.toString().split('h')}
</p>
```

> Svelte 的页面指令很多地方类似于 Handlebars 语法。

#### 更新数组和对象

由于 Svelte 的响应性是由赋值语句触发的，因此**当改变数组与对象的子元素时是不会触发自动更新的**。

解决办法：

- **在每次改动数组、对象类似于 push, splice 等增加、删除数组长度的操作时，都需要重新赋值一次给它本身，以此触发响应式**
- **在每次改变成员值之后，进行一次深拷贝**

```html
<script>
  let obj = {
    a: 1,
    b: 2
  }
  let arr = [1,2,3,4]

  $: {
    obj.a = 2
    arr[0] += 1
  }

  function changeHandle(){
    arr[1] += 1
    obj.b += 1
    obj = JSON.parse(JSON.stringify(obj)) // 必须重新赋值一次，让数组、对象再次具备响应性
    arr = [...arr]
  }
</script>

{obj.a}-{obj.b}-{arr}
<button on:click={changeHandle}>change</button>
```

#### 属性绑定

可以通过以下语法动态绑定标签的属性，等价于 Vue 的 `v-bind:`。

> 可以直接通过**{} 输出指令将变量定义为资源的路径绑定到 `img`的 `src` 属性上**。**由于 vite 项目默认将资源放在 `/public` 目录下，而 `/public` 目录在编译后又会以相对路径的形式放在 `dist` 包的根路径中，所以直接定义 `./` 相对路径即可**。

```html
<script>
	let src = './vite.svg' // 由于 vite 项目默认将资源放在 `/public` 目录下，而 `/public` 目录在编译后又会以相对路径的形式放在 `dist` 包的根路径中，所以直接定义 `./` 相对路径即可
  
  let className = 'test'
</script>

<img src={src} />

<img {src}/>

<p class={className}>123</p>
```

##### 动态绑定 class 类名

Svelte 为标签的 `class` 属性提供了一种写法，可**通过给定 `true/false` 值来决定是否为该标签添加某个 class 类名**。

```html
<button class="{current === 'foo' ? 'selected' : ''}">foo</button>
<p class:done={current == 'foo'}>你好</p>
<p class:is-done={false}>你好</p>
<!-- <p class="s-htw6HWwqe9po done">哈哈哈</p> -->

<style>
  .done {
    color: red;
  }
</style>
```

> **`class:done`相当于输出一个 `class="done"`字符串，当 `<style>` 标签中有 `done` 类，且变量名也是 `done` 时则会被应用上。**
>
> ```html
> <script>
> 	let done = true
> </script>
> 
> <div class:done></div>
> 
> <style>
>   .done {}
> </style>
> ```

##### 绑定 style 样式

Svelte 提供的 **`{}` 可直接对元素的 `style` 进行赋值，实现动态绑定**：

```html
<p style="padding-top: {top}px;"></p>
```

### bind: 指令

Svelte 提供了 `bind:` 指令用于元素属性的双向数据绑定。

#### 获取元素宽高

类似 clientWidth、clientHeight, 这类属性，**想要实时获取它们的值需要进行事件监听**，但借助 Svelte 强大的数据绑定功能，可以做到对这一类属性的绑定与即时获取：

- **`clientWidth`**
- **`clientHeight`**
- **`offsetWidth`**
- **`offsetHeight`**

```html
<script>
  let clientWidth, clientHeight;
</script>

<div bind:clientWidth bind:clientHeight>
  {clientWidth} - {clientHeight}
</div>

<style>
  div {
    width: 80vw;
    height: 80vh;
  }
</style>
```

#### 双向数据绑定

当对 `<input>`、`<radio>`等表单控件绑定 `.value` 值时，需要通过 Svelte 提供的 **`bind:` 指令来实现双向数据绑定**。等价于 Vue 的 `v-model`。

##### input 输入框

###### text 文字

它有几种写法：

- **全量写法：`bind:value={name}`**
- **`bind:value`：变量名与 `input` 标签的属性名相同**

注意：**添加了 `bind:` 才具有双向数据绑定功能，`value={}` 这样的写法仅仅只是为属性赋值而已**。

```html
<script>
	let code = ''
  let value = ''
</script>
```

```html
<input type="text" name="code" bind:value={code} />
<input type="text" name="code2" bind:value />
<!-- 双向数据绑定，可以在页面中实时输出值 -->
```

```html
<input type="text" name="code3" value={code} />
<!-- 仅仅只是赋值了一个属性而已 -->
```

###### type=number\range... 范围选择

当 input 输入框的 type 为 `number、range、time` 等之类的范围型数值输入控件时，Svelte 会自动检测 `input` 标签的 `min` 和 `max` 属性，并以此为界限限定双向绑定的数据变量的最小、最大值。

```html
<script>
	let b = ''
</script>

<label>
	<input type=number value={b} min=0 max=10>
	<input type=range value={b} min=0 max=10>
</label>
```

###### checkbox 单选框

以 `bind:checked`，和 `bind:group`：

```html
<input type="checkbox" name="yes" bind:checked={yes}>

<input type="checkbox" name="books" bind:group={books} value="Java" >
<input type="checkbox" name="books" bind:group={books} value="PHP" >
<input type="checkbox" name="books" bind:group={books} value="JavaScript" >
```

...

##### select 选项框

以 `bind:value`：

```html
<select name="" id="" bind:value={selected} on:click={(e) => selected = e.target.value}>
  <option value="1">选项1</option>
  <option value="2">选项2</option>
  <option value="3">选项3</option>
</select>
{selected}
```

## 页面指令

### 渲染 HTML

Svelte 动态渲染 HTML 的方式有2 种：

#### {@html } 

作用：**将字符串渲染为 HTML 格式**。

```html
{@html "<span>123</span>"}
{@html str}
```

#### bind:innerHTML

除了 `{@html }` 指令之外，Svelte 还提供了一种方式涉及到 H5 的 `contenteditable` 属性。

> **`contenteditable` 是 H5 的一种枚举属性，用于表示元素是否可被用户编辑。**
>
> - **`true`：元素可被编辑**
> - **`false`：元素不可被编辑**
> - **`plaintext-only`：元素的原始文本是可编辑的，但富文本格式会被禁用**

而**当给元素添加上 `contenteditable="true"` 属性后，便可以通过 `bind:innerHTML` 的形式为元素动态渲染 HTML 字符串。**

```html
<script>
	let html = "<div>123</div>"
</script>

<div contenteditable="true" bind:innerHTML={html}></div>
```

### {#if flag}{/if} 条件渲染

作用：当条件符合 `flag` 表达式时则执行区块内的代码。

```html
{#if flag === 0}
  我很好！！！
{/if}
```

#### {:else if flag} 

作用：当条件符合 `flag` 表达式时则执行区块内的代码。

```html
{#if flag === 0}
  我很好！！！
{:else if flag === 1}
  我不知道好不好
{/if}
```

#### {:else}

```html
{#if flag === 0}
  我很好！！！
{:else if flag === 1}
  我不知道好不好
{:else}
  我不好！！！
{/if}
```

### {#each arr as item,i} {/each}列表渲染

作用：**用于遍历带有 `length` 属性的数组**。

语法：

```html
<ul>
  {#each arr as item}
    <li>{item}</li>
  {/each}
</ul>
```

#### index 索引

**`{#each as}` 中可为该循环体提供 `index` 索引变量引用，定义在 `item` 迭代变量之后，用逗号隔开**。

 ```html
 <ul>
   {#each arr as item,i}
     <li>{i}-----{item}</li>
   {/each}
 </ul>
 ```

#### 解构

`{#each}` 允许**通过ES6的解构语法将 `item` 迭代变量的成员解构出来进行取用**。

```html
<script>
  let objs = [
    {id:1,name:'C'},
    {id:2,name:'Java'},
    {id:3,name:'Python'},
    {id:4,name:'JavaScript'},
    {id:5,name:'Rust'},
  ]
</script>

<ul>
  {#each objs as {id,name},i}
    <li>{i}-----{id}---{name}</li>
  {/each}
</ul>
```

#### key 唯一键

默认情况下，**`{#each}` 更新数组/对象时默认会重新渲染页面的所有更新**，但是这无疑会造成很大程度的消耗。所以，**Svelte 允许为 `{#each}` 遍历的每个列表都添加一个 `key` 作为迭代成员的唯一键，当改变数组/对象成员时，可保证只对指定索引/属性下的数组/对象成员所在的页面部分进行局部更新，其他地方不动**，从而实现一定程度的性能提升。

> 注：`key` 键可以是任何值，但必须确保值的唯一性。

- `key` 键采用 **`{#each arrs as item,i (key)}`** 的语法编写

注意：**`i`索引 和 `(key)` 键 这2个属性都是可选的**。 

```html
<ul>
  {#each objs as {id,name},i (id)}
    <li>{i}-----{id}---{name}</li>
  {/each}
</ul>
```

#### {: else} 空处理

Svelte 提供的 `{#each}`  指令也有一个 `{:else}` 分支。

作用：**当 `{#each arr}` 遍历的 `arr` 数组为空时，则展示 `{:else}` 的内容**。

> 这个应用场景正好对应要请求数据列表之前的 Loading.. 展示。

```html
<ul>
  {#each objs as {id,name},i (id)}
    <li>{i}-----{id}---{name}</li>
  {:else}
  	Loading...
  {/each}
</ul>
```

### {#await promise} 处理异步数据

很多Web应用程序都可能在某个时候有需要处理异步数据的需求，例如请求接口时先展示 Loading 再展示页面。

而 **Svelte 允许直接通过 `{#await }` 页面指令的形式对异步渲染的页面部分进行异步更新处理，省去了逻辑上的异步处理及判断条件的代码编写**。

#### 语法

**`{#await Promise}`** 接收一个 **Promise** 的值，**Promise 有等待中、成功、失败 3 种状态**，分别对应 3 种不同的写法：

##### 全量写法

即包含了等待中、成功、失败 3 种状态处理的写法：

其中：

- **`{#await promise}` 中的`promise` 可以是一个变量，也可以是一个返回 Promise 的函数**。
- **`{:then res}` 后面的 res 是 Promise 返回的成功值**
- **`{:catch error}` 后面的 error 是 Promise 返回的失败值**

而在 `await` 和 `then` 之间就是等待中状态。

```react
{#await promise}
	等待中...
{:then res}
	成功了...
{:catch error}
	失败了...
{/await}
```

##### then 成功状态写法

> **`then` 后面接收的 res 是 Promise 返回的成功值，可用于渲染、判断等处理**。

```react
{#await promise then res}
	成功状态
{/await}
```

##### catch 失败状态写法

> **`catch` 后面接收的是 Promise 返回的失败值**

```react
{#await promise catch error}
  失败状态码：{error}
{/await}
```

### {@debug val} 调试模式

Svelte 提供了一个 `{@debug }` 指令用于调试组件内的某个数据状态。

语法：

> 可使用 `{@debug ...}` 替换 `console.log(...)` 来使用。

```html
{@debug name}
{@debug a,b,c}
```

**当 `name` 变量的值发生变动时，如果此时打开了 `devtools` 则会进入 `debugger` 调试模式，同时会向控制台输出 `name` 变量的值。**

### {@key expression} 销毁并创建

作用：**当 `expression` 表达式的值改变时， `{@key}` 会销毁并重新创建其包裹的内容**。

适合用于根据元素的值改变而播放过渡效果：

```html
{#key value}
  <div transition:fade>{value}</div>
{/key}
```

如果包裹的是组件，则会导致该组件重新实例化：

```html
{#key value}
  <Component />
{/key}
```

## on: 事件

Svelte 的组件通过 **`on:<eventName>` 的形式为组件声明自定义事件，通过 `{}` 传入事件处理函数**。

它有以下几种写法：

```html
<button on:click={(e) => { m = { a: b } }}></button>

<button on:click={handler}></button>
```

> 其中，**`e` 是事件对象**。

注意：**由于 `{}` 代表执行表达式，故当使用 `{}` 接收事件处理函数时，若使用了 `()` 则代表执行事件处理函数，如果只是单纯的想往事件处理函数传递参数，则需额外包裹一层函数体，内部执行事件处理函数进行传参操作**。

```html
<button on:click={() => handler('123')}>事件</button>
```

### 事件修饰符

通过 `on:click|<modifiers>` 的语法为事件添加修饰符。Svelte 提供的事件修饰符如下：

Svelte 的事件修饰符可以同时定义多个 **`on:click|preventDefault|stopPagation`**。

#### | preventDefault 阻止默认行为

作用：等价于调用 **`e.preventDefault()`**。阻止**DOM 事件的默认行为**。

```html
<form action="#" on:submit|preventDefault={submit}>
  <input type="text" name="name" id="" {value}>
  <button type="submit">submit</button>
</form>
```

#### | stopPropagation 阻止冒泡

作用：等价于调用 **`e.stopPropagation()`**。**阻止 DOM 事件的冒泡行为**。

```html
<div class="outer">
  <div class="inner" on:click|stopPropagation={stop}>inner</div>
</div>
```

#### | passive & | nopassive 不阻止默认行为

> [`passive`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#passive)：一个布尔值，设置为 `true` 时，表示 `listener` 永远不会调用 `preventDefault()`。

作用：等价于调用 **`dom.addEventListener('',() => {}, { passive: true })`。**

```html
<div on:scroll|passive="onScroll">...</div>
```

作用：**提前告诉浏览器不阻止事件的默认行为。**

> 使用 `|passive` 修饰符能极大提升移动端的性能。
>
> 注意：**不要把 `|passive` 和 `|prevent` 修饰符一起使用，否则浏览器会报错。因为 `|passive`与 `|prevent` 作用相反，会造成冲突。**

##### 原理

-  **`|passive`  修饰符还是会执行事件指定的回调函数（默认方法）**，之所以还会有阻止事件默认行为的说法原因是：

> 浏览器默认只会在内核线程执行到 `addEventListener` 事件监听器指向的 JavaScript 代码时，才会知道函数内部是否会调用 `e.preventDefault()` 方法来阻止事件的默认行为，所以浏览器本身无法对频繁触发事件的业务场景进行优化。由于浏览器的这个默认行为， 使得用户的手势事件无法快速产生出结果，会导致页面无法快速执行滑动逻辑，从而造成页面卡顿。
>
> 简单点说：**每次事件触发，浏览器都会执行一遍事件回调函数，在回调函数中检查是否有 `e.preventDefault()` 阻止该次事件的默认行为，性能消耗较大，而给定 `|passive` 则是告诉浏览器不需要额外去执行回调函数来检查了，我们并没有使用 `e.preventDefault()` 阻止此次默认行为**。
>
> 这种优化场景下，**一般应用 滚动、手势等频繁触发的事件中。因为在滚动监听过程中，移动每个像素都会产生一次事件，浏览器每次都会用内核线程去查询是否有 `e.preventDefault()` 而导致页面卡顿。通过 `passive` 提前告知浏览器将内核线程查询的动作跳过，从而大大提升滑动的流畅度**。

#### | capture 捕获

描述：遵循 DOM 2级监听器 的事件捕获机制 （addEventListener），**当嵌套元素定义相同事件时，由顶层元素向下传递事件**。

> 等价于调用 `dom.addEventListener('click',() => ,{ capture: true })`。
>
> 表示 **`listener` 会在该类型的事件捕获阶段传播到该 `EventTarget` 时触发。**

```html
<div on:click|capture="doThis">
	<div on:click="check"></div>
</div>
```

> 当用户点击时，先执行 `doThis` ，再执行 `check`。即 > 事件捕获 -> 目标元素。

#### | self 目标事件

描述：**只有当 `event.target`  是当前元素本身时才会触发处理函数**。

即**不是子元素向上冒泡传递过来的，而是用户准确地点击在了元素本身的情况**。

```html
<div on:click|self="doThat"></div>
```

等价于：

```javascript
if (event.target !== event.currentTarget) return
```

##### 书写顺序

使用修饰符时，顺序很重要；因为代码会以书写的顺序执行。

因此，**用 `on:click|prevent|self`  会阻止所有的点击，而 `on:click|self|prevent`  只会阻止对元素自身的点击**。

#### | once 单次触发

描述：**只会触发一次事件**。

```html
<div on:click|once="doThis"></div>
```

注：**`|once` 修饰符还能被用到自定义的组件事件上**。

### 事件转发

当外层组件想要拿取到深层嵌套组件中事件传递的数据时，可以**在中间层组件中建立通信事件，将深层嵌套的组件事件值 `e.detail` 转发给上层组件接收**。

> Vue 采用的方式是 `$emit()` 多层向上传递

App.svelte

> App 组件接收 Outer 组件的事件值

```html
<script>
	import Outer from './Outer.svelte';

	function handleMessage(event) {
		alert(event.detail.text);
	}
</script>

<Outer on:message={handleMessage}/>
```

Outer.svelte

> Outer 组件接收 Inner 组件的事件值

```html
<script>
	import Inner from './Inner.svelte';
	import { createEventDispatcher } from 'svelte'
	const dispatch = createEventDispatcher()
	
	function forward(e){
		dispatch('message', e.detail)
	}
</script>

<Inner on:message={forward}/>
```

Inner.svelte

> Inner 组件对外发出事件数据

```html
<script>
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();

	function sayHello() {
		dispatch('message', {
			text: 'Hello!'
		});
	}
</script>

<button on:click={sayHello}>
	Click to say hello
</button>
```

## $: 计算属性监听（反应性）

当组件的状态改变时，Svelte 会自动更新 DOM，但有时候组件的某些状态是需要多个数据计算得出的，所以 Svelte 提供了 **`$:` 的语法声明一个具有动态监听并计算的响应式变量，当计算变量中的某个部分变化时，`$:` 声明的变量会自动更新计算结果并响应到页面上**。类似于 Vue 的 `computed`。

> **当被依赖的响应式变量发生改变时，会自动同步更新反应性语法里面的表达式**。
>
> - **使用$:监听数据变化，或者实现数据计算。类似vue中的watch及computed属性**
>
> > 经验法则：被更新的变量名称必须出现在赋值语句的左侧

```html
<script>
	let count = 0
  $: total = count + 1
</script>

<button on:click={() => count += 1}>+</button>
{total}
<button on:click={() => count -= 1}>-</button>
```

不同的是，Svelte 除了可以声明一个计算属性的变量之外，还可以**通过 `$:` 声明一个表达式/语句，只要表达式/语句中包含的变量发生了变化，该表达式/语句就会被执行，且其具有缓存特性**。

> 故，==**只要计算属性依赖的 data 变量值不变，那么除了第一次执行之外，其余的都是从缓存中拿取第一次执行返回的结果**==。

```html
<script>
  let count = 0
  $: total = count + 1
  $: console.log('start')
  $: {
    console.log('count: %d', count)
  }
  $: if(count > 10) {
    console.log('count is too big')
  }
</script>
```

### 实现 watch 监听功能

Svelte 的 `$` 除了可以实现 `computed` 计算功能之外 ，还可以实现 `watch` 监听数据变化的功能，只需要一个 `{}` 代码块即可：

```html
<script>
  let count = 1
  // 当 count 变化时执行该代码块
  $: if(count > 0) {
      // 当 count > 0 时，执行该代码块
      console.log(1)
    }
  }
</script>
```

## 组件

Svelte 的组件定义与 Vue 一致，一个 `.svelte` 就是一个组件，其中包含三要素。

而 **`App.svelte` 是主组件，在 `mian.js` 中通过 `new App()` 初始化之后直接导出给 Svelte 核心库进行渲染**即可。

main.js：

```javascript
import './app.css' // 导入全局样式
import App from './App.svelte' // 导入主组件

// 初始化渲染视图
const app = new App({
  target: document.getElementById('app'), // 挂载 DOM 容器
})

export default app
```

> 由以上代码可以看出，基本上与 Vue 的组件渲染完全一致。

### 组件嵌套

创建一个组件，即创建一个 `.svelte` 文件：

Parent.svelte：

```html
<script>
  import Child from './Child.svelte'
</script>

<main>
  父组件
  <Child></Child>
</main>

<style>
  main {
    width: 400px;
    height: 400px;
    color: green;
    background-color: aqua;
    display: flex;
    justify-content: center;
    align-items: center;
  }
</style>
```

而想要组件之间嵌套，**可以在 `<script>` 通过 `import` 引入之后，直接嵌套在父组件标签中**即可，与 Vue 一致。

> 注意：**组件名称的首字母必须大写！！！**

Child.svelte：

```html
<main>
  子组件
</main>

<style>
  main {
    width: 200px;
    height: 200px;
    color: blue;
    background-color: antiquewhite;
    display: flex;
    justify-content: center;
    align-items: center;
  }
</style>
```

### CSS 样式

Svelte 规定 **`.svelte` 组件中只能存在一个 `<style>` 作为它的局部样式标签**。该 `<style>` 的**样式作用域仅仅只在组件内部生效**。

> Svelte 默认**会对每个应用到样式的标签创建一个唯一的 `hash` 类名**，以此保证不被干扰。等价于 Vue 的 `<style scoped>`

```html
<style>
  .m {
    font-size: 13px;
  }
</style>
```

![](media/hash 类名.png)

如果想要使用全局样式，需在 `<script>` 标签中通过 `import` 引入使用：

```html
<script>
	import './common.css'
</script>
```

#### scss 预处理器

默认情况下，Svelte 不支持任何的 CSS 预处理器，若想要工程支持 scss，则需额外安装相关依赖包：

```shell
npm install sass node-sass svelte-preprocess --save-dev
```

同时，需**在 `vite.config.js` 配置文件的 `plugins` 中中载入 `svelte` 的插件相关配置**：

```javascript
// #vite.config.js
import sveltePreprocess from 'svelte-preprocess'

export default defineConfig({
  plugins: [
    svelte({
      preprocess: sveltePreprocess()
    })
  ]
})
```

在组件中使用时，也需要**为 `<style>` 标签添加上对应的 `lang` 和 `type` 属性**：

```html
<style lang="scss" type="text/css">
  .hm {
    font-size: 13px;
    p {
      color: red;
    }
  }
</style>
```

#### :global() 全局样式

默认情况下，**组件只有一个 `<style>` 局部样式，若想组件访问另一个组件内的样式，可由组件通过 `:global()` 声明全局样式**：

```html

<style>
	:global(body) {
		/* 这里样式全局应用于 <body>内都 */
		margin: 0;
	}

	div :global(strong) {
		/* 这里表示全局应用于被<div>包裹的<strong>标签 */
		color: goldenrod;
	}
  
  :global(.result-box) {
    /* 这里表示注册一个全局的 .result-box 样式类 */
  }
</style>
```

### 插槽

Svelte 的组件插槽分为匿名插槽和具名插槽。插槽的作用是用于父组件向子组件填充动态内容。

#### 匿名插槽

插槽采用 `<slot>` 标签进行定义。**在 `<slot>` 标签中可填写默认填充内容，当父组件不向插槽传递填充内容时，子组件会展示默认的填充内容**。

Child.svelte

```html
<div>
  <slot>默认填充内容</slot>
</div>
```

Parent.svelte

```html
<Child>
	<span>传递的填充内容</span>
</Child>
```

##### 多匿名插槽

与 Vue 不同，**Svelte 可以同时定义多个相同的匿名插槽，且都会渲染展示**：

```html
<div>
  <slot></slot>
  <slot></slot>
  <slot>default value</slot>
  <slot></slot>
</div>
```

```html
<Child>
	1
  2
  3
  4
</Child>
<!-- 1 2 3 4 -->
```

#### 具名插槽

具名插槽是**在 `<slot>` 标签上添加 `name` 属性**，表示一个**名称标识**。父组件在向子组件的具名插槽传递内容时，需**添加 `slot` 属性指定某个具名插槽而填充对应内容。**

> **如果父组件传入了子组件没有定义的具名插槽，则不会渲染展示**。

Child.svelte

```html
<div>
  <slot name="block">默认填充内容</slot>
</div>
```

Parent.svelte

```html
<Child>
	<span slot="block">填充内容</span>
</Child>
```

#### 作用域插槽

作用域插槽的作用：**让父组件可以访问子组件中的数据状态**。

**子组件需要在 `<slot>` 标签上添加对外暴露的属性**：

```html
<slot name={name}></slot>
<slot {name}></slot>
```

**父组件则需在具有插槽的子组件上通过 `let` 接收来自子组件对外暴露的属性值**：

```html
<!-- 相当于在 Child组件范围内 let name = name -->
<Child let:name>
	{name}
</Child>
```

##### **设置别名**

```html
<!-- 相当于在 Child组件范围内 let className = name -->
<Child let:name={className}>
	<span class={className}></span>
</Child>
```

##### 不同插槽的作用域变量

不同类型的插槽对外暴露的作用域变量接受方式也不同：

- **匿名插槽：子组件标签上**
- **具名插槽：`slot=""` 包含的填充标签上**

```html
<script>
  let hovering = 'hovering'
</script>

<!-- 子组件 -->
<div>
  <slot {hovering}></slot>
  <slot {hovering} name='box'></slot>
</div>
```

```html
<!--匿名插槽-->
<Child6 let:hovering={active}>
  <div class:active></div> 

  <!-- 具名插槽 -->
  <div slot="box" let:hovering>
    {hovering}
  </div>
</Child6>
```

#### 注意点

**如果子组件定义了多个匿名插槽，且含有其他插槽，那么当父组件传递多个匿名插槽的值时，其他插槽会被子组件当成匿名插槽也被渲染多次，从而导致其他类型包括匿名插槽被重复渲染多次**。

Child.svelte

```html
<div>
  <slot></slot>
  <slot></slot>
  <slot></slot>
  <slot {hovering}></slot>
  <slot {hovering} name='box'></slot>
</div>
```

Parent.svelte

```html
<Child6  let:hovering>
  <span>default1</span>
  <span>default2</span>
  <span slot="box">box</span>
  <span>{hovering}</span>
</Child6>
<!--
default1
default2
undefined

default1
default2
undefined

default1
default2
undefined

hovering
box
-->
```

> 可以看到，default1 default2 和作用域插槽的 hovering 值 被当成同一个匿名插槽的值重复渲染了 3 次，由此造成了一个问题，**当被当做匿名插槽时，还没接收到来自作用于插槽的值 hovering 就被渲染了**，这点特别要注意。
>
> 由此可以得出一个结论：**子组件定义了 n 个匿名插槽，父组件传递的填充内容就会全部被渲染 n次**。

#### $$slots 对象

作用：**`$slots` 会返回一个对象，其中包含的是父组件是否传入了子组件定义的若干插槽内容，若传入了指定插槽的内容，则返回 true，对象中的属性名是插槽的名称，默认插槽是 `default`。**

> 注：**若设定了多个匿名插槽，也只会有一个 `default` 属性，同时 `$$slots` 对象不包含作用域插槽的对象内容**。
>
> > *Vue 的 `$slots` 包含了 default 匿名插槽，具名插槽和作用域插槽 $slotsScoped*

Parent.vue

```html
<Child5 let:count={count}>
  2
  {count}
  <div slot="wish">wish</div>
</Child5>
```

Child.vue

```html
<script>
  let count = 1

  console.log($$slots) // {default:true,wish:true}
</script>

<div>
  <slot count={count}></slot>
  <slot>default 1</slot>
  <slot name="wish"></slot>
</div>
```

##### 注意点

- **`$$slots` 对象是根据父组件是否向子组件的填充标签传入了 `slot` 属性来决定该变量内容的，就算子组件没有定义相关的插槽，`$$slots` 对象中也会有这个属性。**

  > 而对于这种意外情况，Svelte 页仅仅是出现了警告：*received an unexpected slot "d".*

Child.vue

```html
<script>
	console.log($$slots) // {d: true, c: true, b: true, a: true}
</script>

<slot name="a"></slot>
```

Parent.vue

```html
<Child>
	<span slot="a">a</span>
  <span slot="b">b</span>
	<span slot="c">c</span>
	<span slot="d">d</span>
</Child>
```

### 父子传值

#### export 属性传递（父传子）

Svelte 中，父组件向子组件传递数据，可**先由子组件通过 `export` 提前声明好待接收的变量名，再由父组件在子组件上添加对应的属性名即可**。

同时，子组件可通过 `=`让变量**声明默认值**。

> 注意：在 Svelte 中，**`export` 用于声明组件传值的变量，且 `export` 声明的变量没有类似于 Vue 的 props “单向数据流” 的特性，子组件在接收到值后可以随时修改**。
>
> - **`let`：props 属性是可读写**
> - **`const`：props 属性是只读的**

子组件：

```html
<script>
 export let name = "默认值"
 
 name = "123"
</script>
```

父组件：

```html
<Child name="你好，子组件"></Child>
<Child name={str}></Child>
```

##### 传递多个

**当子组件通过 `export` 声明了多个变量时，可由父组件通过 `{...obj}` 的形式将要传递的变量集合成一个对象一次性传递给子组件**，以避免父组件一个个的传递写法。

Child.svelte

```html
<script>
	export let name = ''
 	export let age = ''
 	export let address = ''
</script>

{name}-{age}-{address}
```

Parent.svelte

```html
<script>
	let pkg = {
    name: 'Jack',
    age: 16,
    address: 'China'
  }
</script>

<Child {...pkg}></Child>

<!-- <Child name={name} age={age} addres={address}" ></Child> -->
```

##### $$props 获取 props

子组件可**通过 `$$props` 来获取到父组件传递给子组件的所有 props 属性**，**包括未被 `export` 声明的变量，只要是父组件在子组件标签上传递的属性均可获取到**。

Child.svelte

```html
<script>
	export let name = ''
 	export let age = ''
 	export let address = ''

  console.log($$props) // {name: 'Jack', age: 16, address: 'China', s: '1'}
</script>

{name}-{age}-{address}
```

Parent.svelte

```html
<script>
  import Child4 from "./Child4.svelte";

	let pkg = {
    name: 'Jack',
    age: 16,
    address: 'China'
  }
</script>

<Child4 {...pkg} s="1"></Child4>
```

#### createEventDispatcher 事件调度（子传父）

Svelte 中提供了 **`createEventDispatcher` 方法用于子组件向父组件传递自定义事件名及相关数据**。

在使用之前，需**导入并执行 `createEventDispatcher()` 进行初始化，之后可以通过 `("eventName", data)` 的形式向父组件传递数据**。

```html
<script>
	import { createEventDispatcher } from 'svelte'
  const dispatch = createEventDispatcher()
  
  function sendToMsg(){
    dispatch('hello', '你好，父组件')
  }
</script>
```

而父组件可需在**子组件标签上通过 `on:<eventName>` 的形式声明子组件的自定义事件并以函数形式接收传递过来的值**

```html
<Child on:hello={(e) => { console.log(e) }}></Child>

<!--
CustomEvent {isTrusted: false, detail: '你好，父组件', type: 'hello', target: null, currentTarget: null, …}
-->
```

父组件接收到的事件对象 e 其中包含了事件对象属性之外，**通过 `e.detail` 属性接收子组件传递过来的值**。

#### context 上下文注入

Svelte 提供了一下**在父子组件中一次性传递多个值的机制，即由父组件向上下文中注入多个数据，再由子组件一次性取出使用**。

> 类似于 Vue 的 `provide/inject` 机制

注意：**`context` 上下文注入机制注入的数据是可以在多层组件之间逐层传递的**，即孙子组件照样可以正常接收到来自上层组件注入的数据，这**多层组件之间属于同一个上下文**中，相当于**由父组件在组件上下文空间中注入数据，里面的嵌套子组件可随时往组件上下文空间中取出数据**。

##### setContext 注入

父组件**通过 `setContext('key', data)` 方法，往对应 `key` 键的对象注入 `data` 数据**。

```html
<script>
  import { setContext } from "svelte"
  import Child2 from "./Child2.svelte";

  setContext('key', { name: '你好，子组件' })
</script>

<Child2></Child2>
```

##### getContext 取出

子组件**通过 `getContext('key')` 方法，根据 `key` 键取出对应上下文的数据值**。

> 注意：**`getContext()` 取出的数据是不具备响应性的，即父组件的 `setContext` 中修改了值，子组件 `getContext` 接收到的值不会动态变化**。

```javascript
import { getContext } from 'svelte'

const data = getContext('key')

console.log(data) // {name: '你好，子组件'}
```

##### **hasContext** 检查上下文

作用：**检查是否在父组件中存在指定的 key 的上下文。必须在组件初始化期间调用。**

```html
<script>
  import { hasContext } from 'svelte';

  if (hasContext('answer')) {
    // do something
  }
</script>
```

### getAllContexts 获取所有

作用：**获取父组件往组件上下文注入的所有共享数据。必须在组件初始化期间调用。**

```html
<script>
	import { getAllContexts } from 'svelte';

	const contexts = getAllContexts(); // { count: 1,... }
</script>
```

#### 组件绑定 prop 值

**父组件可以通过 `bind:` 语法绑定并接受来自子组件通过 `export` 对外暴露的变量并给予父组件使用**。

Child.svelte

```html
<script>
  import { createEventDispatcher } from "svelte";

  export let value = 0
</script>
```

Parent.svelte

> **当子组件的 `value` 值更新时，父组件通过 `bind:` 绑定到的 `pin` 变量值也会随之实时更新**。

```html
<script>
  import Child7 from "./Child7.svelte";

  let pin = 0
</script>
{pin}
<Child7 bind:value={pin}></Child7>
```

### ref 绑定

Svelte 可通过 **`bind:this` 指令获取到当前元素（组件）的 DOM 实例并赋值给某个变量**。

> 需注意：赋值的变量需要再 `onMount()` 事件执行之后才会有 DOM 实例。

```html
<script>
  import { onMount } from "svelte";

  let inputRef = null
  onMount(() => {
    console.log(inputRef) // <input>
  })
</script>

<button bind:this={inputRef}>submit</button>
```

### 生命周期

Svelte 组件的生命周期分为 4 个阶段，分别对应 4 个钩子函数，在不同阶段处理不同代码有对应的效果：

> Svelte 的生命周期钩子函数可调用多次。

#### onMount 挂载完成

作用：**当组件挂载到 DOM 上并渲染完成时调用。该阶段可用于请求异步网络数据。**仅执行一次。

```html
<script>
  import { onMount } from "svelte";

  // 挂载期
  onMount(() => {
    console.log('onMount')
    getData()
  })
</script>
```

#### beforeUpdate DOM 更新之前

作用：**当组件的 DOM 内容更新之前执行。比 `onMount()` 更先执行**。

> **`beforeUpdate` 和 `afterUpdate` 都对应组件 DOM 的更新期间，可重复执行多次**。
>
> > 它们对于一些需要以状态驱动的地方很有用, 例如渲染标签的滚动位置。

```html
<script>
  import { beforeUpdate } from "svelte";

  // DOM 更新之前期间
  beforeUpdate(() => {
    console.log('beforeUpdate')
  })
</script>
```

#### afterUpdate DOM 更新之后

作用：**当组件的 DOM 内容更新之前执行。比 `onMount()` 更先执行**。

```html
<script>
  import { afterUpdate } from "svelte";

  // DOM 更新之后期间
  afterUpdate(() => {
    console.log('afterUpdate')
  })
</script>
```

#### onDestory 销毁

作用：**当组件销毁时执行**。

> 例如：**切换组件，调用 `$destory()` 主动销毁组件时会触发 `onDestroy()` 回调函数。**

```html
<script>
  import { onDestroy } from "svelte";

  // 销毁期间
  onDestroy(() => {
    console.log('onDestroy')
  })
</script>
```

#### tick 同步更新

在 Svelte 中，任何对于更新 DOM 的操作都不是第一时间就触发的，而是会先等待，期间会查看页面上是否有其更改，然后在下一个微任务执行时统一进行修改，以此减少浏览器的一些无用功，让浏览器更有效地批量处理这些事情。

**Svelte 提供了 `tick()` 函数，该函数会等待当前页面的 DOM 更新完毕之后再执行之后的代码，且能获取到最新的 DOM【DOM元素更新完成后执行】**。

> 类似于 Vue 的 `$nextTick()`

> **Svelte 的 `tick()` 函数会返回一个 Promise，它不像 Vue 的 `$nextTick()` 在其内部封装的回调函数中处理最新的 DOM，而是同步代码的形式进行编写**。

```html
<script>
  import { afterUpdate, tick } from "svelte";

  let name = ''

  let divRef = null
  function setName () {
    console.log('name', divRef) // DOM 更新之前：'' <div></div>
    setTimeout(() => {
      name = 'Hello Tick'

      tick().then(() => { // DOM 更新之后：'Hello Tick' <div>Hello Tick</div>
        console.log('name', divRef)
      })
      // 效果一样：
      // await tick()
      // console.log('name', divRef)
    }, 1000)
  }

  afterUpdate(() => {// 这里一定可以拿到最新的 DOM
    console.log('divRef', divRef)
  })
</script>

<div bind:this={divRef} class="div">{name}</div>

<button on:click={setName}>setName</button>
```

## Store 全局状态管理

Svelte 中自带了一个用于全局状态管理的库 `svelte/store`。用于非关联组件之间的数据共享。

`svelte/store` 库采用发布/订阅模式定义 Store 全局数据与组件之间的共享数据更新操作。

通常全局数据都被放在一个 `js` 文件中，在使用该库之前，需**先导出 `writable` 或其他发布方法往 Store 共享空间中写入全局数据，并使用 `export` 导出给全局，该步骤相当于发布**。

### 发布

Store 发布全局数据有 3 种操作：**`writable()` 直接发布，`readable` 发布只读数据，`derived` 派生其他源数据。**

#### writable 直接写入

```js
import { writable } from "svelte/store"

export const count = writable(0)
```

> 往 Store 空间中写入一个 `count` 全局数据

##### 赋值

**`writable()` 方法还提供了第 2 个参数，该参数是一个 `set()` 赋值方法，可用于在第一时间为全局数据设置某个值或其他操作**。

语法：

- **`writable(val, set())`：`val` 是默认值，`set()` 是一个赋值方法。**

```js
import { writable } from "svelte/store"

export const count = writable(0,(set) => {
  setTimeout(() => {
    set(2)
  })
})
```

#### readable 只读

作用：**创建一个只读属性的 Store 全局数据**。

语法：

- **`readable(val, (set))`：**
  - **`val`：数据值**
  - **`(set)`：接收一个 `set()` 方法用于设置 `val` 源数据的值**

> 注：由 `readble()` 创建出的只读 Store 数据对象是没有 `set` 和 `update` 方法的。

```js
export const readVal = readable(10, (set) => {
  set(10000)
})
```

#### derived 派生

作用：**创建一个包含了其他全局数据的 Store 数据。相当于是引用其他 Store 数据派生出一个新的 Store 数据**。

语法：

- **`derived(store, ($store) => {})`**
  - **`store`：其他 Store 数据**
  - **`($store) => {}`：接收 `$store` 引用的其他源数据进行处理之后返回一个新的 Store 值。**

```js
import { derived, writable } from "svelte/store"

export const count = writable(0)

export const total = derived(count, ($count) => $count + 1) // 引用 count 数据
```

> 注：\$store 并不是一个明确指向的变量，它代表一个宏引用的预设名，假设 Store 空间中有一个 count 变量，那么在 Store 中就存在一个 \$count 的宏引用，我们可以通过 $count 引用 count 的值并进行操作。

### 订阅

Store 的订阅全局数据有：**`subscribe` 订阅获取、`set` 重新赋值后获取、`update` 更新之后、`get` 直接获取 4 种订阅操作。**

#### subscribe 订阅获取

> **`svelte/store` 库中的 `writable` 发布方法会将写入的全局数据封装成一个对象，往其中添加 `subscribe` 、`set`、`update` 3 个方法。全局数据可调用这 3 个方法实现订阅、赋值、更新等操作。其中 `subscribe()` 就是订阅操作**。

当 Store 空间中有全局数据时，**组件可直接导出该 `store.js` 中的某个全局数据，并调用 `subscribe()` 方法订阅该全局数据的变动并返回值给组件内部使用**。

```html
<script>
  import { count } from "../store"
  
	let count_value = ''
  const unsubscribe = count.subscribe((val) => {
    // 在此期间可对 val 进行改动
    console.log(val)
    count_value = value;
  })
</script>

{count_value}
```

##### 退订

当组件销毁时通常需要释放相关定时器、事件之类的占用内存的数据以提高性能，而 Svelte 提供的 `svelte/store`库也提供了相关的释放组件中引用的 Store 数据的操作，称为**退订**。

**当组件使用 `subscribe()` 方法订阅数据后，会返回一个函数体**：

```js
/*unsubscribe:*/ () => { subscribers.delete(subscriber); if (subscribers.size === 0 && stop) { stop(); stop = null; } }
// 这段代码可以得知，Store 中，封装了一个订阅者数组为 subscribers，只需删除即可。
```

**使用一个变量接受并执行该函数体即可实现退订操作，它会随着组件一起释放对全局数据的内存引用**，以此提高网页性能，**通常发生在 `onDestory()` 周期函数中**。

```html
<script>
  import { onDestroy } from "svelte";
  import { count } from "../store"
	let count_value = ''
  const unsubscribe = count.subscribe((val) => {
    // 在此期间可对 val 进行改动
    console.log(val)
    count_value = value;
  })

  onDestroy(() => unsubscribe())
</script>
```

#### set 赋值

作用：**全局数据对象自带的 `set()` 方法，用于对全局数据重新赋值**。

语法：

- **`set(val, (newVal) => {})`：**
  - **`val`：新值**
  - **`(newVal) => {}`：一个回调函数，接收 `set()` 方法更新后的新值，并在其中组件内的对全局数据的引用重新赋值，以达到组件与全局数据的同步**。

```html
<script>
  import { count } from "../store"
  let count_value = ''

  function setHandler (){
    count.set(100,(val) => {
      count_value = val
      return val
    })
  }
</script>
<button on:click={setHandler}>set</button>
```

#### update 更新

作用：**全局数据对象自带的 `update()` 方法，用于对全局数据更新值**。

语法：

- **`update((oldVal) => {})`：**

  - **`(oldVal) => {}`：一个回调函数，接收旧值并对全员数据重新赋值，并 return 返回给外部，以达到组件与全局数据的同步**。

  > **`set()` 与 `update()` 两者作用类似，都是为全局数据更新值，但 `set()` 的第2个回调函数接收到的参数是新值，而 `update()` 拿到的是旧值。**

```html
<script>
  import { count } from "../store"
  let count_value = ''

  function updateHandler (){
    count.set((oldVal) => {
      count_value = oldVal
      return oldVal
    })
  }
</script>
<button on:click={updateHandler}>update</button>
```

#### get 直接获取

一般来说，你应该 `subscribe` 订阅并使用随时变化的状态的值，但有时候，**如果可能需要直接获取状态的值，同时又不想通过订阅的方式，可以通过`get()`方法来实现**。

```js
import { get } from 'svelte/store';

const value = get(store); // store 全局宏引用
```

> **这其实是通过创建一个订阅，然后读取值，紧接着取消订阅来实现的**。在需要反复多次执行的热代码中不建议使用。

### 自定义 Stores 操作

由于 `writable()` 写入的 Store 数据对象都包含有 `subscribe` 、`set`、`update` 方法，**如果不想让这几个方法暴露在外面从而给不怀好意的人随意对 Store 数据赋值，那么我们可以在定义 `writable()` 方法写入数据并暴露给外部时，多加一层自定义的封装操作，以此确保外部的人想要调用该全局数据时只能操作我们想要给他们操作的接口**。

store.js

```js
function createNumber (){
  const { subscribe, set, update } = writable(0)

  return {
    subscribe,
    add: () => update(n => n + 1),
    dec: () => update(n => n - 1),
    reset: () => set(0)
  }
}

export const numberV = createNumber()
```

App.svelte

```html
<script>
  import { numberV } from "../store"

  let numberVal = 0
  const ubs3 = numberV.subscribe((val) => {
    numberVal = val
  })

  function add(){
    numberV.add()
  }
  function dec(){
    numberV.dec()
  }
  function reset(){
    numberV.reset()
  }
</script>

{numberVal}

<button on:click={add}>add</button>
<button on:click={dec}>dec</button>
<button on:click={reset}>reset</button>
```

### $ 宏引用

如果我们不想通过 Svelte 为 Store 全局数据对象封装的 `subscribe()` 订阅方法获取 Store 数据，那么 Svelte 还提供了另一种方式获取 Store 数据。

**当组件内部引入了某个 Store 全局数据之后，会自动在组件内部空间注入一个以 `$` 开头的同名 Store 宏数据变量，称为宏引用/变量，组件内部可随意引用该数据变量的值进行渲染或通过 `bind:` 绑定到某个组件/标签身上，但该变量是没有 `set` 、`update` 相关的赋值操作方法的，仅仅是一个值，而且该变量值会随着 Store 源数据的更新而更新，两者之间的值是同步的**。

```js
export const count = writable(0)
```

```html
<script>
	import { count } from './store'
</script>

{$count}

<input bind:value={$count}/>
```

### Contexts vs Props vs Stores

| 类别     | 描述                                                         |
| -------- | ------------------------------------------------------------ |
| Contexts | 父传孙或所有后代 （包括中间隔了几代的子组件或使用slot方式传递过来的子组件） 数据不是响应式的 |
| Props    | 父传子 数据是响应式的                                        |
| Stores   | 任意组件和组件之间（不需要是父子） 数据是响应式的            |

> Context 默认不具备反应性，如果需要上下文中的值支持反应性，
>
> 应将值先存入 store，然后将 store 放到上下文中。

## 动画

Svelte 内部封装了很多强大的动画库。包括过渡、动画等等。在Svelte中使用动画的一个好处是，你不需要下载额外的软件包。Svelte中内置了动画和转场功能。这意味着你可以在不增加应用程序大小的情况下，为其添加强大而愉悦的互动。这对提高你的应用程序的速度和性能也有很大的帮助。

### 运动效果

Svelte 提供了以下 3 个动画库：

- **`svelte/motion`：运动效果**
- **`svelte/transition`：过渡效果**
- **`svelte/animate`：动画**
- **`svelte/easing`：动画曲线库，这是一个曲线函数库，里面内置了数十个不同运行曲线的动画运行函数。具体可参考官网文档：https://www.svelte.cn/docs#svelte_easing**

#### tweened 补间动画

**`tweened` 补间动画最常用于频繁变化的值，它可用于在值变化期间加入一下缓动效果，使得相关数据绑定的 DOM 切换数据状态时有一定的缓冲效果。**

语法：

```js
import { tweened } from 'svelte/motion'
import { cubicOut } from 'svelte/easing'

const progress = tweened(0, {
  delay: 0, // 延迟 0 秒后开始动画效果
  duration: 500, // 补间动画效果的持续时间,动画时间在 300 ~ 400 毫秒最佳
  easing: cubicOut // 动画曲线，支持的值可由 `svelte/easing` 库中导出的变量指定
})
```

> 说明：给 `progress` 变量赋值 0，且值变化时立即开始持续 500ms的缓动效果。

**当一个变量使用 `tweened()` 缓动函数封装后 Svelte 会在该组件实例空间中注入一个以 `$` 开头的同名变量，我们便可以在 HTML 结构中使用该变量进行绑定操作**。

```html
<progress value={$progress}></progress>

<button on:click={() => $progress = 0.1}>10%</button>
<button on:click={() => $progress = 0.5}>50%</button>
<button on:click={() => $progress = 1}>100%</button>
```

效果如图：

![](media/tweened 效果.gif)

#### spring 弹性动画

顾名思义，**弹性动画就是让元素的动画效果具备一些物理弹簧的效果，在数据值达到峰值时再回弹一次**。

语法：

```js
import { spring } from 'svelte/motion'

const value = spring(0, {
  stiffness: 0.1, // 弹性，值越大越生硬，默认值：0.15。取值：0-1
  damping: 0.5 // 阻尼感，值越大弹性越大，若值太小会回弹多次。默认值：0.15。取值：0-1
})
```

参数：

- **`stiffness` (`number`, 默认值： `0.15`) — 取值：0-1，数值越大效果越生硬(例，灵敏度)。**
- **`damping` (`number`, 默认值： `0.8`) — 取值：0-1，数值越小阻尼越小（例，惯性）。**
- **`precision` (`number`, 默认值： `0.001`) — 粒度。用于控制上面两个参数的运动幅度大小。**

**当一个变量使用 `spring()` 缓动函数封装后 Svelte 会在该组件实例空间中注入一个以 `$` 开头的同名变量，我们便可以在 HTML 结构中使用该变量进行绑定操作**。

```html
<progress value={$value}></progress>

<button on:click={() => $value = 0.1}>10%</button>
<button on:click={() => $value = 0.5}>50%</button>
<button on:click={() => $value = 1}>100%</button>
```

效果如图：

![](media/spring 弹性动画.gif)

### transition 过渡

Svelte 的 `svelte/transition` 提供了一个强大的过渡效果库，该库提供了如下过渡效果：

> 注意：**transition 过渡都是在状态更改、元素进入或离开DOM的时候触发的效果，所以都必须将元素包裹在 `{#if}` 块内才有效！**

#### fade 淡入淡出

作用**：在元素进入/退出页面时，用于控制在元素显示/隐藏时的淡入淡出过渡效果**。

语法：

```html
<div trantision:fade></div>
```

示例：

```html
<script>
	import { fade } from 'svelte/transition'
	let visible = true;
</script>

<label>
	<input type="checkbox" bind:checked={visible}>
	visible
</label>

{#if visible}
	<p transition:fade>
		Fades in and out
	</p>
{/if}
```

效果如图：

![](media/transition-fade 淡入淡出效果.gif)



#### fly 飞入飞出

作用：**在元素进入/退出页面时，控制元素上下左右的移动过渡效果**。 

语法：

```html
<script>
	import { fly } from 'svelte/transition'
</script>

{#if blurV}
<div transition:fly={{ x:100, y: 100, duration: 300 }}>fly</div>
{/if}
```

**`transition:fly` 接收一个对象参数**，其中包含：

- **`delay`（`number`，默认 `0`）— 延迟开始时间（单位：毫秒）**
- **`duration`（`number`，默认 `400`）— 过渡效果的持续时间（单位：毫秒）**
- **`easing`（`function`，默认 `cubicOut`）— 动画曲线函数**
- **`x`（`number`，默认 `0`）— x 轴偏移量**
- **`y`（`number`，默认 `0`）— y 轴偏移量**
- **`opacity`（`number`，默认 `0`）— 动画进入或退出时不透明度的值**

效果如图：

![](media/transition-fly 移动效果.gif)

#### blur 模糊

作用：**在元素进入/退出页面时，控制元素的 `opacity` 不透明度和 `blur()` 模糊滤镜程度 2 种效果**。 

语法：

```html
<script>
	import { blur } from 'svelte/transition'
</script>

{#if blurV}
<div transition:blur={{ opacity: 1, amount: 10 }}>blur</div>
{/if}
```

**`transition:blur` 接收一个对象参数**，其中包含：

- **`delay`（`number`，默认 `0`）— 延迟开始时间（单位：毫秒）**
- **`duration`（`number`，默认 `400`）— 过渡效果的持续时间（单位：毫秒）**
- **`easing`（`function`，默认 `cubicInOut`）— 动画曲线函数**
- **`opacity`（`number`，默认 `0`）— 动画进入或退出时 opacity 不透明度的值动画效果**
- **`amount`（`number`，默认 `5`）— blur 滤镜模糊值（单位：像素）**

效果如图：

![](media/transition-blur 模糊效果.gif)

#### slide 滑动

作用：**在元素进入/退出页面时，应用滑动效果。**

语法：

```html
<script>
	import { slide } from 'svelte/transition'
</script>

{#if slideV}
<div transition:slide={{delay: 250, duration: 300 }}>slide</div>
{/if}
```

**`transition:slide` 接收一个对象参数**，其中包含：

- **`delay`（默认 `0`）— 延迟开始时间（单位：毫秒）**
- **`duration`（默认 `400`）— 过渡效果的持续时间（单位：毫秒）**
- **`easing`（默认 `cubicOut`）— 动画曲线**

效果如图：

![](media/transition-slide 滑动展开效果.gif)

#### scale 缩放

作用：**在元素进入/退出页面时，控制元素的 opacity 不透明度和 scale 缩放效果。**

语法：

```html
<script>
	import { scale } from 'svelte/transition'
</script>

<label>
	<button on:click={() => { scaleV = !scaleV }}>scaleV</button>
</label>

{#if scaleV}
<div transition:scale={{  duration: 500,
  delay: 500,
  opacity: 0.5,
  start: 0.5, }}>scale</div>
{/if}
```

**`transition:slide` 接收一个对象参数**，其中包含：

- **`delay`（默认 `0`）— 延迟开始时间（单位：毫秒）**
- **`duration`（默认 `400`）— 过渡效果的持续时间（单位：毫秒）**
- **`easing`（默认 `cubicOut`）— 动画曲线函数**
- **`start`（默认 `0`）— 动画进入或退出时的缩放值**
- **`opacity`（默认 `0`）— 动画进入或退出时不透明度的值**

效果如图：

![](media/transition-scale 缩放效果.gif)

#### draw 绘制

作用：**在 \<svg/> 元素进入/退出页面时，控制元素的绘制行为如同蛇形一样。**

语法：

```html
<script>
  import { draw } from 'svelte/transition';
  import { quintOut } from 'svelte/easing';
</script>

<svg viewBox="0 0 5 5" xmlns="http://www.w3.org/2000/svg">
  {#if condition}
    <path transition:draw="{{duration: 5000, delay: 500, easing: quintOut}}"
        d="M2 1 h1 v1 h1 v1 h-1 v1 h-1 v-1 h-1 v-1 h1 z"
        fill="none"
        stroke="cornflowerblue"
        stroke-width="0.1px"
        stroke-linejoin="round"
    />
  {/if}
</svg>
```

- `draw` 接受以下参数：

  - **`delay`（`number`，默认 `0`）— 延迟指定时间后才开始（单位：毫秒）**
  - **`speed`（`number`，默认 `undefined`）— 动画速度，参看下文**
  - **`duration`（`number` | `function`，默认 `800`）— 过渡效果的持续时间（单位：毫秒）**
  - **`easing`（`function`，默认 `cubicInOut`）— 一个缓动函数**

  `speed` 参数是一种设置过渡持续时间的方法，它相对于路径长度而言。

  它是应用于路径长度的修饰符：`duration = length / speed`。速度为 `1` 的 `1000px` 路径的持续时间为 `1000ms`，即 `1` 秒；将 `speed` 设置为 `0.5` 可以使持续时间加倍，而将其设置为 `2` 则将其持续时间减半。

效果如图：

![](media/transition-draw SVG 标签缓冲绘图效果.gif)

#### in/out 出入状态

正如前面所说，**`transition` 是用于当元素进入/退出页面时添加的一些过渡效果，而 Svelte 将过渡效果拆分为进入、退出 2 种状态，分别对应 `in`、`out` 指令，可以单独或同时使用 `in/out` 指令处理元素进入/退出页面时的一些过渡效果**。可以说：**`transitoin` 是 `in/out` 的结合体**。

> **语法与 `transition:` 一致，`in/out` 指令可应用于 `transitoin` 提供的 `fade`、`fly`... 等所有过渡指令**，不需要额外引入。

##### in 进入

```html
<label>
	<button on:click={() => { slideV = !slideV }}>slideV</button>
</label>

{#if slideV}
<div in:slide={{delay: 250, duration: 300 }}>slide</div>
{/if}
```

##### out 退出

```html
<label>
	<button on:click={() => { slideV = !slideV }}>slideV</button>
</label>

{#if slideV}
<div out:slide={{delay: 250, duration: 300 }}>slide</div>
{/if}
```

```html
<div in:slide={{delay: 250, duration: 300 }} out:slide={{delay: 250, duration: 300 }}>slide</div>

<!-- 等同于 -->
<div transition:slide={{delay: 250, duration: 300 }}>slide</div>
```

#### 过渡事件

元素在进入/退出页面时有2 种状态，而细分下来进入与退出状态也有开始与结束的 2 种状态，故 Svelte 为了能让开发者更精细的控制过度效果，提供了进入/退出状态的 4 个事件给予处理过度：

##### introstart 开始进入

作用：**在元素进入触发过渡效果开始时触发。**

```html
<p transition:fly="{{ y: 200, duration: 2000 }}" on:introstart="{() => status = 'intro started'}">
	Flies in and out
</p>
```

##### introend 结束进入

作用：**在元素进入触发过渡效果结束时触发。**

```html
<p transition:fly="{{ y: 200, duration: 2000 }}" on:introend="{() => status = 'intro ended'}">
	Flies in and out
</p>
```

##### outrostart 开始退出

作用：**在元素触发退出过渡效果开始时触发。**

```html
<p transition:fly="{{ y: 200, duration: 2000 }}" on:outrostart="{() => status = 'outro started'}">
	Flies in and out
</p>
```

##### outroend 结束退出

作用：**在元素触发退出过渡效果结束时触发。**

```html
<p transition:fly="{{ y: 200, duration: 2000 }}" on:outroend="{() => status = 'outro ended'}">
	Flies in and out
</p>
```

### animte 动画

#### flip 翻转动画

Svelte 提供了一个 `flip` 动画函数，**用于在元素排列时提供翻转动画**。

语法：

```js
import { flip } from 'svelte/animate'
```

在 HTML 中使用时，**通过 `animte:flip` 绑定到元素身上。**

```html
<p animate:flip></p>
```

`flip` 接收以下参数：

- **`delay` (`number`, 默认值 0) — 起始点（毫秒）**
- **`duration` (`number` | `function`, 默认值 `d => Math.sqrt(d) * 120`) — 细节参见下文。**
- **`easing` (`function`, 默认值 [`cubicOut`](https://www.svelte.cn/docs#cubicOut)) ：动画曲线**

```html
<script>
  import { flip } from "svelte/animate";
  import { quintOut } from 'svelte/easing'

  let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9];

  const shuffle = () => {
    numbers = numbers.sort((a,b) => a > b ? -1 : 0);
    console.log('numbers', numbers)
  };
</script>

<main>
  <button on:click={shuffle}>shuffle numbers</button>

  <div>
    {#each numbers as number (number)}
      <p animate:flip={{delay: 250, duration: 250, easing: quintOut}}>{number}</p>
    {/each}
  </div>
</main>
```

效果如图：

![](media/animate flip 翻转动画.gif)

## Actions 指令动作

Svelte 提供了一种 `Action` 的动作指令，它本质上是组件上的生命周期函数。可用于如下方面：

- 与第三方库对接（在组件上集成第三方库的功能）
- 延迟加载图片
- 工具提示（tooltips）
- 添加自定义事件处理程序

**`Action` 本质上是一个根据 Svelte 特性声明的自定义工具函数，用于绑定到组件上，并接收一个当前绑定的组件 DOM 节点对象的参数，在 `Action` 工具函数中对其进行操作，并反馈给组件，以此增强组件的能力**。

说白了，Action 是一种**为组件增强能力**的特性，它具有较强的封装性和复用性，可将 `Action` 代码拆分到 JS  文件中反复使用。

> 类似于 Vue 的 `directive` 指令。

### 语法

在组件上，**采用 `use:action` 语法进行绑定 Action 指令，`action` 是Action工具函数名**：

```html
<Child use:moving></Child>
```

Action 的处理函数**默认会传递一个 `node` 参数**：表示为**用 `use:` 绑定的当前 DOM 节点对象**。

且 Action 内部封装有组件的生命周期函数：

- **`destory`：组件销毁时调用，对应 `onDestory()` 生命周期函数。**

```js
export function moving(node) { // node: 当前绑定的 DOM 节点对象
  // 为组件增强功能的代码
  return {
    // 组件销毁时调用
    destory() {}
  }
}
```

#### 传递参数

**当 `use:xx` 不传递任何参数时，默认传递 `node` 当前组件的 DOM 节点对象**，但 **Action 支持通过 `use:xx={val}` 语法传递其他参数**：

```html
<Child use:moving={{ x:0,y:0 }}></Child>
```

而 Action 函数则需要**在 `node` 默认参数后追加形参位置来接收**，同时当 `position` 参数变化时，可使用 `update()` 函数接收最新值：

- **`update(newVal)`：每当参数变化，会立即调用 `update()` 方法，并拿到最新值**

```js
export function moving(node, position) {
  console.log(position) // { x:0, y:0 }
  return {
    // position 参数更新时调用
    update(newPosition) {},
  }
}
```

### 移动元素示例

Action.svelte

```html
<script>
  import { moveHandler } from '../lib/actions'
  let box = true
  let show = true

  let position = { x: 0, y: 0 }
</script>

{#if show}
<!-- 由 node.dispatchEvent(new CustomEvent()) 发送的事件，组件可在标签上通过 on:event 接受并处理 -->
<div class:box
  use:moveHandler={position}
  on:movestart={(e) => console.log('move start...', e.detail)}
  on:moving={e => console.log('moving', e.detail)}
  on:moveend={() => console.log('moving end...')}
></div>
{/if}

<button on:click={() => show = !show}>show/hide</button>
<button on:click|stopPropagation={() => position = {x: 100, y: 100}} data-target="setPosition">setPosition</button>

<style>
  .box {
    width: 300px;
    height: 300px;
    background-color: aquamarine;
    margin: 100px auto;
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%,-50%);
  }
</style>
```

action.js

```js
export function moveHandler(node, position) {
  console.log('组件节点对象：', node) // <div class="s-OdjwiojIdiowo box"></div>

  let moving = false
  let x, y, left, top

  node.style.left = position.x + 'px'
  node.style.top = position.y +  + 'px'

  // 移动中
  function move(e){
    if(moving) {
      node.style.left = (e.clientX - x + left) + 'px'
      node.style.top = (e.clientY - y + top) + 'px'

      // 给 node 元素发送事件
      node.dispatchEvent(new CustomEvent('moving', { detail: { x: e.clientX - x + left, y: e.clientY - y + top } }))
    }
  }

  // 开始移动
  function startMove(e) {
    moving = true

    x = e.clientX
    y = e.clientY

    left = parseInt(node.style.left) || 0
    top = parseInt(node.style.top) || 0

    node.dispatchEvent(new CustomEvent('movestart', { detail: {x:left, y:top } }))
  }


  // 结束移动
  function endMove() {
    moving = false

    // 发送moveend事件
    node.dispatchEvent(new CustomEvent('moveend'))
  }

  window.addEventListener('mousemove', move)
  window.addEventListener('mouseup', endMove)
  node.addEventListener('mousedown', startMove)

  return {
    // 当 positoin 参数值改变时触发 update 方法并接受 newPosition 最新值
    update (newPosition) {
      console.log('newPosition', newPosition)
      node.style.left = newPosition.x + 'px'
      node.style.top = newPosition.y +  + 'px'
    },
    destroy () {
      console.log('组件销毁了')

      window.removeEventListener('mousemove', move)
      window.removeEventListener('mouseup', endMove)
      node.removeEventListener('mousedown', startMove)
    }
  }
}
```

### 拓展

JavaScript API 提供了 `CustomEvent`类和 `dispatchEvent()` 方法允许开发者为元素自定义事件并分发数据等操作。

#### CustomEvent 自定义事件类

CustomEvent类是JavaScript提供的一个API，它**允许开发者自定义事件，并为这些事件指定名称、数据等相关信息**。通常，CustomEvent与addEventListener()方法结合使用。

##### 语法

```js
new CustomEvent(type, options)
```

- **`type`：事件名**
- **`options` ：事件参数配置**
  - **`bubbles`：事件是否可冒泡，默认 false**
  - **`cancelable`：事件是否应该取消默认行为，默认 false**
  - **`detail`：事件传递的数据**

```js
const myEvent = new CustomEvent("myEvent", { 
  detail: {
    name: "John",
    age: 30
  }
});
```

> 这里，我们创建了一个名为"myEvent"的自定义事件，并在options对象中添加了两个属性：name和age。这些数据会在事件被触发时与其一起传递。

#### dispatchEvent 发送事件

**要触发自定义事件，我们使用dispatchEvent()方法**：

```js
document.dispatchEvent(myEvent);
```

**dispatchEvent() 方法将触发该事件，并将其传递给所有监听它的元素或文档（如果没有特定的元素）**。可以**结合addEventListener()方法使用来监听自定义事件**。

#### addEventListener 监听事件

要侦听事件，我们使用addEventListener()方法：

```js
document.addEventListener('myEvent', function(e){
  console.log(e); //根据event.detail下面的参数进行读取数据
})
```

示例：

```html
<script>
  import { onMount } from "svelte";

  const event = new CustomEvent('show',{ detail: { show: true } })

  onMount(() => {
    document.querySelector('.demo').addEventListener('show', (e) => {
      console.log(e.detail) // {show:true}
      document.querySelector('.demo').style.display = e.detail.show ? 'block' : 'none'
    })
  })
  function sendEvent(){
    document.querySelector('.demo').dispatchEvent(event)
  }
</script>

<div class="demo">
  demo
</div>

<button on:click={sendEvent}>setEvent</button>
```

##### **如何区分事件是由用户触发还是代码触发呢？**

> **如果事件来自用户操作，则 `event.isTrusted` 属性为 true。如果事件由代码触发，则 `event.isTrusted` 为 false。**

## <svelte: xxx>特殊标签

Svelte 提供了各种内置的特殊元素以应对不同的场景。这些特殊元素必须被设置为顶层元素。

### \<svelte:self> 引用自身

> 应用场景：当想要使用组件实现目录树结构时，通常需要 2 个以上的组件且需要递归遍历子组件，而 Svelte 提供的 **`<svelte:self>` 允许组件在内部遍历自身**，将JS逻辑与递归的HTML层逻辑都放在组件内部处理，外部父组件只需要提供树形结构的数据即可，以此省去了部分代码的编写。

基于 `<svelte:self>` 的作用是**引用自身组件的构造函数**，因此它十分容易导致堆栈溢出，所以 **`<svelte:self>` 必须包裹在 `{#if}` 或者 `{#each}` 块中，或者通过插槽传递给其他组件**，其余情况都是禁止的。

说白了，`<svelte:self>` 就是**自身组件的引用**。

Folder.svelte

```html
<script>
  export let name = 'noname'
  export let folders = []

</script>

<style>
  ul { padding: 0.2em 0 0 1.5em; margin: 0 0 0 0.5em; list-style: none; }
  li { padding: 0.2em 0; }
</style>

<span>- {name}</span>

<ul>
  {#each folders as folder}
    <li>
      <svelte:self {...folder}></svelte:self>
    </li>
  {/each}
</ul>
```

Parent.svelte

```html
<script>
  import Folder from './Folder.svelte';

  let folders = [
    {
      name: '电影',
      folders: [
        {
          name: '喜剧片',
          folders: [
            { name: '周星驰' },
            { name: '黄渤' },
            { name: '沈腾' }
          ]
        },
        {
          name: '动作片',
          folders: [ { name: '李连杰' } ]
        }
      ]
    }
  ];
</script>

<Folder name="根目录" {folders} />
```

### \<svelte:component> 动态切换组件

作用：**根据属性值动态渲染不同的组件**。类似于 Vue的 `<components is="">` 组件。

语法：

- **`this={component}`：`component` 是组件的引用。**

```html
<svelte:component this={component} />
```

### \<svelte:window> window 对象

Svelet 提供了 **`<svelte:widow>` 标签用于我们在HTML层直接控制 `window` 对象的一些行为**。例如：绑定事件，设定属性等等。

> **`<svelte:window>` 可以理解为就是 `window` 对象本身。**

#### 绑定事件

> 通常为 `window` 对象添加事件需要 JS 通过 `addEventListener` 或者 `onxxx` 方法来实现，而 Svelte允许直接在`<svelte:window>`标签上进行绑定，就像操作普通标签一样。

```html
<svelte:window on:keydown={(e) => console.log(e.keyCode)}></svelte:window>
<!-- 相当于：window.addEventListener('keydown',(e) => console.log(e.keyCode)) -->
```

#### 设定属性

> Svelte 提供的 **`<svelte:window>` 允许在标签上显式的获取或设置一些 `window` 对象的属性**。例如：
>
> | 属性名          | 描述                                                       | 备注     |
> | --------------- | ---------------------------------------------------------- | -------- |
> | **innerWidth**  | 获得浏览器窗口的内容区域的宽度，包含垂直滚动条(如果有的话) | 只读     |
> | **innerHeight** | 获得浏览器窗口的内容区域的高度，包含水平滚动条(如果有的话) | 只读     |
> | **outerWidth**  | 获得浏览器窗口的宽度                                       | 只读     |
> | **outerHeight** | 获得浏览器窗口的宽度                                       | 只读     |
> | **scrollX**     | document 在水平方向已滚动的像素值                          | 可以修改 |
> | **scrollY**     | document 在垂直方向已滚动的像素值                          | 可以修改 |
> | **online**      | `window.navigator.onLine` 的别名，代表当浏览器能够访问网络 | 只读     |

```html
<script>
  let width = 0,height = 0

  $: {
    console.log('window 的 width: ' + width + ' height: ' + height)
  }
</script>

<svelte:window bind:innerWidth={width} bind:innerHeight={height}></svelte:window>
```

### \<svelte:body> body 对象

作用：**与 `<svelte:window>` 类似，相当于 `document.body|<body>` 对象。可用于为 `body` 标签绑定一些事件**。

```html
<svelte:body
  on:mouseenter={() => msg = 'Enter'}
  on:mouseleave={() => msg = 'Leave'}
/>
```

### \<svelte:head> head 标签

作用：**与 `<svelte:body>` 类似，相当于 `document.head|<head/>` 标签。可用于动态为 `<head>` 标签内插入一些标签**。

```html
<svelte:head>
  <title>svelte:head</title>
  <link rel="stylesheet" href="./global.css">
  <meta name="key" content="keys">
  <meta name="description" content="description">
</svelte:head>
```

### \<svelte:fragment> 模板标签

作用：**相当于 Vue 的 `<template>` 标签，作为一个暂时的占位符标签，在实际渲染时会被自动去除**。

```html
<ModuleContext>
  <svelte:fragment slot="name">
    fragment
  </svelte:fragment>
</ModuleContext>


<!-- ModuleContext.svelte -->
<slot name="name"></slot>
```

注意：**`<svelte:fragment>` 标签必须是某个组件下的子标签，不然没意义**。

## Module Context 模块上下文

一般情况下，组件内的 `<script>` 中包含的代码是每次实例化创建组件时都会执行的代码。

**如果希望一个组件在创建的时候初始化一些固定的变量、方法并提供给该组件的所有实例使用，并且这些代码只会执行一次，之后不再执行，那么可以将这些代码放在`模块上下文` 中。**

模块上下文的主要用途：**提供一些变量、方法，让某个组件的所有实例都共享同一个上下文**。

> 如果需要在多个组件之间共享的值，推荐还是使用`store`

### 语法

**模块上下文使用 `<script context="module">` 声明，这个顶层`<script>` 标签是 Svelte 中允许的唯二 `<script>` 逻辑层标签。**

**且另一个常规的 `<script>` 标签内可以访问 `<script context="module">` 中提供的变量、方法，反之则不行。**

> 注意：**定义在 `<script context="module">` 模块上下文中的变量都是不具备响应性的。**
>
> 你不能使用 `export default`来绑定，因为组件本身就是默认导出（export default）。

Child.svelte

> 组件内部使用

```html
<script context="module">
  console.log('模块上下文初始化')
  // 模块上下文，可在此对外提供一些变量、方法，且不管组件被创建多少次，这个 <script> 中的代码都只会执行一次。
  export const name = 'Hello World'
  export const show = () => {
    console.log('show')
  }
</script>


<script>
  show()
  console.log(name)
</script>
```

App.svelte

> 组件外部使用：

```html
<script>
  import ModuleContext, { name, show } from "./components/ModuleContext.svelte";
	// 引用 ModuleContext 组件的同时，导出该组件内定义的上下文数据
  show()
  console.log(name)
</script>
<ModuleContext></ModuleContext>
<ModuleContext></ModuleContext>
```

## 客户端 Component API

Svelte 提供了分别在客户端与服务端提供了一套初始化机制，其中：

- **客户端采用引用现有 DOM 节点对象为其增删子元素的形式进行构建 Web 应用**
- **服务端则采用 SSR 的形式通过 `render()` 函数将 HTML 结构渲染出来发送给客户端渲染**

至于客户端的初始化构建形式，是通过 **`new <组件>` 的形式进行构建唯一入口，也就是 `main.js` **，Svelte 同样提供了这么一套机制使得**我们可在HTML页面上自定义构建某个独立的 Svelte 组件**。

### 构建组件

> **每个 `.svelte` 文件都是一个组件的构造函数，可直接通过 `new` 的形式来构建渲染。**

```js
import Index = './index.svelte'

const app = new Index({
  target: document.body.querySelector('#app'), // 组件的挂载 DOM 容器
  props: { 
    name: '123' 
  }
})
```

#### 初始化参数

- **`target`：呈现挂载的 DOM 节点**
- **`anchor`：target 的子对象，在其之前直接渲染组件**
- **`props`：组件的 props 属性**
- **`context`：传递给组件的上下文集合**
- **`hydrate`：指示 Svelte 更新现有的 DOM（通常是服务端渲染 SSR 时会用到），而不是创建新的元素**
- **`intro`：如果为 true，则在初始渲染组件时执行过渡效果，而不是等待后续状态变更时才执行**

### 实例方法

#### $set

作用：动态设置组件内的 `props` 属性

```js
component.$set({ answer: 42 });
```

#### $on

作用：**为组件绑定一个自定义事件。**

```js
const off = app.$on('selected', event => {});
off();
```

#### $destory

作用：**销毁组件，并触发 `onDestory()` 钩子。**

```js
component.$destory()
```
