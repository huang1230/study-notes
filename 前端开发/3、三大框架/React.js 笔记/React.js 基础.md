# React

## 背景

### 由来

React是一个声明性、高效和灵活的JavaScript库，用于构建用户界面。React 起源于 Facebook 的一个内部项目，因为该公司对于当时市场上的很多JavaScript MVC 框架都不满意，所以想自己开发一套出来，用来架设 Instagram 【照片交友】的网站。做出来以后，发现这套东西，特别好用，就在 2013年5月 开源公布了。

这个项目之后越滚越大，React 也从构建UI引擎变成了一整套前后端通吃的Web APP 解决方案。React 衍生出的React Native 【RN】 更是强大，React Native 专注于编写 Native APP，如果能够实现，那么整个互联网行业都会被颠覆，使用 React 框架体系就可以编写一次 UI，能同时在服务器，浏览器和手机上运行。

### 简介

​	React 是当前时代最流行的一门用于构建用户界面【View】的 JavaScript 框架体系。涵盖了前端开发的一整套解决方案，类似 Java 的Spring全家桶，React也有自己的全家桶体系来架设一个项目的 前端架构。它更像是 MVC 中的 V【View】。

​	由于React 框架的**设计思想极其独特**，属于革命性创新，性能出众，代码逻辑却非常简单。所以，越来越多的人开始关注和使用， 认为它可能是将来Web 开发的主流工具。

#### React 对比 Angular 

​	Angular 是一套基于JavaScript 的MVC框架，是由 Google 公司在2009年发布的，Angular出现的时间比React 早。但是 Angular 在发展的过程当中，比较曲折，由于当初Angular 框架没能支持 JavaScript的组件化开发思想，而逐渐没落，导致Angular 的地位迅速被 React，Vue等后期之秀占据 市场，而后面 Angular 2.0 【1.2】开始逐渐支持组件化开发，才开始回升市场占比，但是Angular2不是从Angular1升级过来的，Angular2是重写的 ，可以认为是一个新的框架 ，所以Angular 从1.0 - 1.2 两个版本之间的差距非常大，不是用过1就能直接上手2的，Angular2使用了javascript的超集‘ Typescript ’，angular1和angular2从设定之初就是不一样的 。Angular 每个六个月就发布一次主要版本，发展至今，已经升级到 Angular 8【1.8】。

​	现如今，国内前端三个框架的使用占比排名：React 》 Vue【国产】 》 Angular，可以说现在很少项目在使用 Angular 1.0 架设前端项目了。基本上都是1.2 以上，而国外由于 Vue 刚出来并且是国产框架，所以发展没有 React，Angular 好，但是React 仍然比Angular 的市场占比大，可以说，React 框架占据着当今前端 MVC 框架中的主导地位。

​	区别：

- Angular ：体系大，结构复杂，入门难。Angular 更适合开发SPA应用。

- React：体系大，代码逻辑简单，入门较易。React 更适合开发微服务应用。

Angular 分为 基于 JavaScript 【Angular1.x，目前还在维护】和 基于 TypeScript 【Angular 2及以上】 两种语言开发的版本。

Angular一般意义上是指Angular v2及以上版本。它是一种前端应用框架，使用TypeScript语言。第一个版本实际使用Javascript，因此被称为AngularJS。

#### AngularJS

作为最早的版本，由于Angular【Angular2及以上版本】 和 AngularJS开发语言不通，Angular JS 仍在维护，1.7.5 版本于2018年10月发布。

##### Angualr 2

Angular 2.0 于2014年十月宣布，于2016年五月推出第一个发布版。该版本使用 TypeScript开发，不再受JS的作用域、控制器等特性要求，而是使用组件化开发等更适应开发阶段的特性。

#### 框架概念

​	在进行项目开发中，常常会借用外部已有的工具来进行辅助开发，从而提高开发效率。但是 外部的工具由于体系，设计思想的差异也分为两种概念，库 &  框架。

##### 库【library】

​	特点：小而巧。

​	库指的是基于某种语言开发的接口工具，提供一定的 API接口给开发人员使用，但是不强迫开发人员改变编程的设计思想以及代码规范，并且体量较小，在项目开发过程中，可以同时拥有多个库进行交互开发且代码互不影响，简单地说，库 就是编程工具。类似于 jQuery ，Zepto，Echarts 等都是 JavaScript 库。

##### 框架【Framework】

​	特点：大而全。

​	框架指的是架设一整个项目所使用的体系，提供了项目开发中一整套的解决方案，框架不仅改变开发人员的设计思想，同时用框架编写的代码不易于改变，且一个项目通常只能使用一个框架来进行开发，如果想要在项目开发中途，切换到另外一个框架是比较困难的。一般框架都有很多衍生出来的工具或库，用于专门解决项目开发中某些特定的需求，例如，某个项目想要开发 手机 APP，这时候如果整个项目都是使用 React 开发的，那么就可以使用 React 衍生出来的 React Native 【RN】来开发 手机APP。

​	通俗地说，框架伴随着整个项目流程，它能提高项目的开发效率以及性能优化等各个方面，让整个项目的设计，编码等统一规范。

### 前端三大主流框架

- Angular ：出来**较早**的框架，学习曲线比较陡，Angular1 学习起来比较麻烦，Angular2开始，进行了一系列的改革，也提供了组件化开发的概念。从 Angular2 开始，也开始支持 TS【TypeScript】进行编程。【印度人常用】

- Vue：**国内最火**【关注，想学的人很多】的一门前端框架，由中国人开发，文档会比较友好【国内常用】

- React：**最流行**的一门框架，因为它的设计很优秀。

在这三个框架当中，以一句话【三大框架一大抄】来概括他们的设计发展。因为他们三个框架都是互相借鉴，互相模仿的，例如 Angular 模仿 React / Vue 的组件化开发，Vue 模仿 Angular 的设计思想，三大框架语法基本上都是差不多的，只是设计思想，工具等方面不一样。

#### 上手难度

学习vue，我们只需要掌握中级的html、css、js即可，在head中引入一个vue.js库，就可以直接使用了。并且对于数据双向绑定、指定等都可以很好地体现。

但是react的学习会更加复杂一些，react需要有ES6的基础，因为react组件的创建多是使用es6的class来创建的，所以会更加麻烦一些，并且对于JSX语法，还是有一定的学习成本的。 

Angular 由于是基于 TypeScript，并且体系庞大，设计思想较为复杂，上手难度较难。

因此，初学者在学习框架，并且不知道自己将来参与的项目是什么需求，且有充裕时间的情况下，先学习 Vue，之后 React，最后Angular，是最好的路线。

#### React 与 Vue 的对比

##### 模块化方面

​	模块化指的是从**编写代码**的角度来分析，将可复用 的代码抽离成一个单个的模块，便于项目的维护和开发。每个功能模块就相当于是一个抽离出来的工具，类似于Java的类，在项目中可在适应的地方进行复用。

##### 组件化方面

​	组件化指的是从**UI 界面**的角度来分析。把一些可复用 的UI元素【HTMl 标签】，抽离为单个的组件。便于项目的维护和开发。例如，项目当中，一个轮播图可能会在多个页面中使用，那么 实现轮播图的过程使用到的html 结构，CSS样式以及JS 行为，三个方面将其一并封装成一个单独的轮播图组件，给其他页面复用。就像 Bootstrap 的组件一样，使用HTMl结构，CSS类样式以JS来构建一个组件。

##### 组件化的好处

​	随着项目规模的扩大，封装好的组件越来越多，这些组件可以很方便的拼接成一个完整的页面。

##### Vue 实现组件化

- Vue 是 `template` 语法阵营的代表，实现组件化的方式主要通过以下三个方面：

  - `template`  结构
- `style`	样式
  - `script`	行为

这三个方面分别对应着 HTML标签结构，CSS类样式以及JS 行为逻辑代码。从这三个方面封装出一个` .vue `为后缀的文件，这个文件就是一个封装好的组件，可以被其他文件导入并使用。Vue 的实现过程就像是一个创建一个模板配置文件，通过配置参数来完成一个组件的构建。

组件化的完成就像一个人的构成，需要人体【HTML 结构】，衣服【CSS类样式】，动作【JS 行为代码】三个方面来拼接而成。

##### React 实现组件化

​	React 是 JSX 阵营的代表，当中有组件化的概念，但是并没有像Vue 一样，通过配置好一个 `.vue`组件模板文件来完成组件的封装。React 中，一切都是以JS来实现的。因此要学习 React，必须会用 ES6 和 ES7，同时要会 JS 的模块化编程设计思想。

##### 开发团队方面

​	React：由Facebook 的前端官方团队进行专门维护和更新的。因此，React的维护开发团队，技术实力比较雄厚。

​	Vue：第一版【Vue 1.0】主要由作者 尤雨溪 专门进行维护的，当 Vue 更新到2.x 版本后，也有了以 尤雨溪 为主的开源小团队，进行相关的开发和维护。

##### 社区方面

React 诞生的比较早，所以社区比较强大，一些常见的问题，Bug，最佳解决方案，文档以及博客等在社区中都是能够随便找到的。

相比之下，Vue 是最近几年才火起来的，所以，社区较于 React 要小一些，生态圈还不够成熟。

##### 移动APP体验方面

- Vue ： 结合 Week 这门技术，提供了迁移到 移动端APP开发的体验。
  - Weex ：目前是阿里巴巴内部的一个移动APP 应用开发技术，它需要依赖前端框架来编写APP应用程序，但是它并没有绑定到特定的框架上，使用了多个前端框架来开发移动 APP，目前 Vue.js 和 Rax 是最广泛应用于 Weex开发的前端框架，也是目前功能最全，最稳定的方案。
  - 产品：淘宝，天猫，阿里云，优酷视频，UC浏览器等等...【都是阿里巴巴旗下的产品】

- React：结合 React Native，也提供了迁移到 移动端APP开发的体验。【RN用的最多，也是最火最流行的】
  - React Native 是React 衍生出来的专门用于开发 移动APP的技术方案。在学习 React Native之前，必须先学会 React的语法。
  - 产品：Facebook，Skype ，手机百度，京东，腾讯QQ 【Android版】等等大型产品...

由此可以看出 React 的 React Native方案在开发移动APP方面是很强大的一个技术。

#### 为什么要学习 React

1、和Angular 1 相比，React 设计很优秀，一切基于JS 并且实现了组件化开发的思想

2、Facebook的官方开发团队进行维护，实力强悍，不必担心技术断更的情况

3、社区强大，很多问题都能找到对应的解决方案。

4、提供了无缝转到 React Nactive 上的开发体验，拓展前端技术，提高核心竞争力

5、很多企业，在前端项目的技术选型上都采用 React.js

### React的核心概念【重点】

#### 虚拟DOM 

​	DOM 是**浏览器**中的概念。一种由浏览器本身提供的应用程序接口，可以由多个脚本语言来进行操作，例如JavaScript，TypeScript，VBScript以及Script.NET 等脚本语言。浏览器厂家按照标准化的DOM规范来制定各自浏览器产品对于页面元素的操作规范，而脚本语言则负责用对象来表示页面上的元素，并在自己的语言中添加了操作DOM对象的API，然后通过浏览器环境实现操作页面元素【DOM】的过程。

##### 概念

全称【Virtual Docuemnt Object Model】，是**框架**中的概念，由开发作者【程序员】设计出来的思想，React 通过采用JS对象来模拟页面上的DOM元素 和 DOM元素嵌套。

DOM 与 虚拟DOM的本质区别：

​	DOM是由浏览器【产品】提供的接口概念。表示页面上的元素，并提供了操作元素的API

​	虚拟DOM是程序员在自己编写的框架代码中，按照DOM元素的组成结构，使用JS对象形式模拟出虚拟DOM的概念，并提供给其他程序员使用。

​	为了实现页面中，DOM元素的高效更新。

##### 举例

假设现在项目中有一个需求：

​	页面有一个表格，对用户提供了可以根据时间，关注人数，取消关注人数等控件的功能，当用户点击指定控件时，表格中的行数据会指定条件来完成由小到大的排序。如图：

![](react-media/QQ截图20190727174545.png)

在进行解决方案设想时，首先要知道：

- 页面中的数据是从后台通过查询数据库得来的。
- 当返回给浏览器时，以**对象数组**的形式存储到浏览器进程所属的内存中。

		如果想要对表格中的数据进行排序，一般要经过如下步骤：
		
		1、 触发点击事件，在事件回调函数中，把内存中存储表格数据的对象数组，重新排序；
		
		2、当排完序之后，页面是旧的数据在显示，但是内存中已经是排序好的新数据，
		
		3、这时候就得通过想方案，把最新的对象数据中的表格数据重新渲染到页面上。

在未使用框架之前，通常由以下两种方案来完成动态渲染：

- [ ] 方案1：手动对 for循环整个存储着数据的对象数组，经过排序之后手动拼接字符串，类似于 '<div>' + data + '</div>'，让JS 动态加载到页面上。

- [ ] 方案2：使用模板引擎，比如 art-tamplate 【模板引擎内部也是通过拼接字符串的形式来完成动态DOM元素生成的】

		以上字符串拼接的方案虽然能够完成将排序好的新数据动态渲染到页面上的功能，但是性能上却会有所损耗。

	这时候就得 **按需渲染页面** 

```html
所谓的按需渲染页面，指的是只重新渲染更新的数据所对应的页面元素，其他没有更新过的数据不需要重新渲染，以此达到性能调优。
```

​	想要实现按需渲染页面的需求，React 所设计的思想就是

###### 新旧DOM树

​	**通过获取到 新数据与旧数据两个DOM树，以这两个DOM树 中DOM元素进行内容对比，如果两个DOM树中，旧DOM元素的内容与新DOM元素的内容不一致的话，React 底层会对这个DOM元素做个标记，以示需要重新渲染，等到最后新旧DOM元素对比完，将需要重新渲染的DOM元素进行动态渲染到页面中**

###### DOM树的概念

一个网页呈现的过程：

- 1、浏览器请求服务器获取页面HTML代码
- 2、浏览器先在内存中，解析DOM结构，并在浏览器内存中， 渲染出一颗 DOM 树
- 3、浏览器把DOM 树，呈现到页面上。

如图：

![](react-media/React 虚拟DOM概念【新旧DOM树】.png)

​	但是由于浏览器并没有提供获取DOM树的API，React 便设想让程序员以JS对象的形式，自己手动模拟出一个 DOM树，并将新数据存储在模拟出的DOM树的DOM元素中。

###### 手动模拟DOM元素

​	根据 HTML 元素的属性以面向对象的形式在 JS当中创建对应属性的 对象，以表示虚拟DOM。例如：

html 元素

```html
<div id='main' class='mydiv' data-index='0' title='div 元素的属性'>
    文本节点..
	<p>
        哈哈哈
    </p>
</div>
```

按照以上 HTML元素的结构，在JS 中 创建对应属性的DOM对象。

```javascript
var div = {
    tagName = 'div', //标签名
    attrs: { // 属性列表
    	id: 'main',
    	class: 'mydiv',
    	title: 'div 元素的属性',
    	'data-index':'0'
	},
    chilrdens : [ //子节点元素列表
      '文本节点...', 
      { // 子节点 p元素
            tagName:'p',
            attes:{},
            childrens: [
                '哈哈哈'
            ]
        }
    ]
}
```

如上代码，**依据面向对象的形式手动模拟创建 DOM元素，就是React 虚拟 DOM的概念所在。**

###### 总结

虚拟DOM就是用JS对象的格式，来模拟页面上DOM嵌套关系【虚拟DOM是以js 对象形式存在的】

**虚拟DOM 本质：	用JS对象的格式，来模拟页面上DOM嵌套关系**

**目的：为了实现页面元素的高效更新。**

#### Diff 算法

​	Diff 全称为 different 【不同】。

​	作用：主要是用于在虚拟DOM上进行新旧DOM树 对比的过程中所使用的方案。

Diff 算法依据 新旧DOM树对比的过程中，以层级逐渐由外往内的进行依次对比，这些不同层级的对比过程，主要为以下算法：

##### Tree Diff 

​	描述：在新旧DOM树的对比过程中，首先对新旧DOM树的HTML结构逐层进行对比，例如 html > head  > ... || body >.... ，这个过程就叫 Tree Diff 【树不同对比】。

##### Component diff

​	描述：在进行 Tree Diff 时，新旧DOM树对应的每一层中，组成此层的组件之间进行对比，例如新旧DOM树中 body 层的轮播图组件进行对比看是否相同，叫做 Component Diff 【组件不同对比】。

​	如果对比前后，组件的类型相同，则暂时认为此组件不需要更新；

​	如果对比前后，组件的类型不相同，则需要移除旧组件，创建新组件，并追加到页面上。

##### Element Diff 

​	描述：在每个层中进行组件对比时，如果两个组件类型相同，则需要向内对元素级别进行对比。这叫做 Element Diff【元素不同对比】。

流程如图：

![](react-media/Diff 算法.png)

## 脚手架 create-react-app

Create React App是官方支持的创建单页React应用程序的方式。它提供了一个没有配置的现代构建设置。

有 2 种方式：

- 全局构建

```shell
$npm install -g create-react-app

$create-react-app my-app
```

- 局部构建（临时）

```shell
$npx create-react-app my-app
```

> 这个方式比较慢，是因为它每次都要下载很多 react 相关最新的依赖包进行构建。

### 目录结构

![](./react-media/create-react-app 目录结构.png)

- `public`：静态资源公共目录
- `src`：源码目录

> 由 `create-react-app` 脚手架工具创建的项目目录结构与 `vite` 、`vue-cli` 等相关工具创建的项目一致。

#### `index.js` 入口文件

相当于 Vue 项目的 `main.js` ，是工程的入口文件。

- `React v17`：

```jsx
import React from 'react' // 核心库
import ReactDOM from 'react-dom' // 负责渲染虚拟 DOM 节点

ReactDOM.render(<div>123</div>, document.getElementById('root'))
// 将 <div>123</div> DOM 内容 渲染到 id 为`root` 的DOM容器下
```

> - `react`：核心库
> - `react-dom`：专用于JSX 语法处理、虚拟 DOM 渲染与 diff 算法相关处理的官方库（核心）
>
> 原理：React 组件都是由 `react-dom` 库提供的 `render` 方法对传入的 JSX 结构与相关挂载 DOM 容器进行渲染。

- `React v18`：

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

> - `react`：核心库
> - `react-dom/client`：专用于JSX 语法处理、虚拟 DOM 渲染与 diff 算法相关处理的官方库（核心）
>   - React v18 分为了 `client` 客户端与 `server` 服务端两边的SSG、SSR渲染机制，故将 `react-dom` 库分为了对应的两端的子库。同时也将挂载DOM容器的步骤拆分为了 `createRoot` 和 `render` 两步
>     - `createRoot`：**创建 Root 顶层容器，并返回一个对象**
>     - `render`：由 Root 容器组件对象渲染指定 JSX 结构。
>
> > **`<React.StrictMode>`：采用 `strict` 严格模式进行渲染 JSX。**

> 注：React 项目中的所有 js 文件都采用 JSX 语法进行编写与编译。

##### 元素/状态渲染过程解释

元素是构成 React 应用的最小单元（DOM 标签/组件），它用于描述用户屏幕上所看到的内容。`react-dom` 库会负责更新 DOM 来与 React 中定义描述的元素保持一致。

**一个 React 应用通常只有一个 `root` 根 DOM 节点，该节点内的所有内容都将由 React DOM 管理**。但 React 并不限制我们创建任意多个的 `root`根节点，只要我们对其做出 `id` 标识或 `class` 类名的区分即可。

而想要将一个 React 元素渲染到 `root` 根 DOM 节点中，则**需要通过 `React.createRoot()` 方法为 `#root` 根节点创建应用容器对象 `app`，再由该 `app`对象将想要渲染的元素通过 `render()` 方法传入到根节点中即可实现**。

```jsx
const root = ReactDOM.createRoot(
  document.getElementById('root')
);
const element = <h1>Hello, world</h1>;
root.render(element);
```

> `render()`：在 React 应用中，一般只会调用一次 `render()` ，只有当状态改变，要更新内容时才会再次调用 `render()` 去更新 DOM 树从而更新页面，也就是说，**调用一次 `render()` 就会更新一次页面，而 `render()` 方法的触发取决于组件的状态改变**，这就说明了，**组件通过 `setState()` 方法改变一次状态，就会触发一次 `render()` 从而更新一次页面**。

## JSX

### 介绍

JSX 全称 `JavaScript + XML`，即在 JavaScript  中写 XML 语言，**JSX 是一种 JavaScript 的扩展**。因为 JavaScript 的语言特性，所以 **JSX 既具备了 JavaScript 的灵活性，同时又兼具了 HTML 的语义化和直观性**。在重复率高、活度强的组件采用 JSX 来编写非常合适。

> 例如：
>
> ```jsx
> const element = (
>   <h1 className="greeting">
>     Hello, world!
>   </h1>
> );
> ```
>
> React 内部会由 babel 转义为 `React.createElement()` 方法进行构建和渲染 DOM。等价于：
>
> ```js
> const element = React.createElement(
>   'h1',
>   {className: 'greeting'},
>   'Hello, world!'
> );
> ```

#### 为什么需要 JSX？

> 因为渲染同一段内容，若使用 `React.createElement()` 方法来生成，那么编写的代码过于繁杂，且可读性会比较差，而 JSX 是直接以 XML 的格式来编写一段生成的内容，更人性化、且更具可读性。
>
> 如下：
>
> > 假设要生成这段 HTML 代码：
> >
> > ```html
> > <p class="p">
> >  哈哈哈
> >  <span class="span">嘿嘿嘿</span>
> > </p>
> > ```
> >
> > > 使用 `createElement()` 代码：
> > >
> > > ```javascript
> > > React.render(React.createElement(React.createElement('span',{ class: 'span' }, '哈哈哈'), '哈哈哈'), document.getElementById('root'))
> > >  ```
> > > 
> > > 使用 `JSX` 代码：
> > >
> > > ```jsx
> > >const dom =
> > >   		<p class="p">
> > > 			 	哈哈哈
> > >  				<span class="span">嘿嘿嘿</span>
> > > 			</p>
> > >        
> > > React.render(dom, document.getElementById('root'))
> > > ```
> > 
> >可以看出，`JSX` 代码一目了然且更方便。

### 语法

注意：**JSX 必须只有一个根节点。除了可渲染 HTML 标签之外，也可渲染 自定义组件。**

#### \<React.Fragment> 根节点

- **`<Fragment></Fragment>` ：一个不会渲染，只用于占位的根节点。**

  > 相当于 Vue 的 `<template>`

```jsx
<React.Fragment>
	<div></div>
</React.Fragment>
```

它可以**传递 `key` 属性**作为唯一标识：

```jsx
<React.Fragment key={this.state.id}>
	<div></div>
</React.Fragment>
```

##### <> 简写

注：**`<>` 简写形式不能添加 `key` 属性**。

```jsx
<>
	<div></div>
</>
```

#### {} 文本/变量插值

- **JSX 中文本/变量使用 `{}` 单大括号进行解析输出。**

```jsx
<h1>Hello, { name }</h1>
```

#### class 类名绑定

> 因为要避免与 `class` 关键字冲突，所以需采用 `className` 作为类名 key。

固定绑定：

```jsx
<form className="form"></form>
```

动态绑定：

```jsx
<form className={ name === '0' ? 'form' : 'form-none' }></form>
```

#### {{ key:value }} style 样式绑定

样式绑定**需使用 `{{}}` 插值表达式来解析，属性名采用驼峰式写法，值使用 "" 双引号**。

> `import` 引入样式，可直接使用

```jsx
<form class="form" style={{ marginTop: "15px" }}></form>

const obj = { marginTop: "15px" }
<div style={obj}></div>
```

#### for 绑定

在原生 HTML 标签中， `<input id="name">` 标签定义了 `id` 之后可以与 `<label for="name">` 标签的 `for` 属性之间进行关联，当鼠标点击 `<label>` 标签时，会自动聚焦到 `for` 所关联到的 `<input>` 标签进行输入。

但在 `.jsx` 中，需要**将 `for` 替换为 `htmlFor`** ，否则会引起关键字冲突。

```jsx
<label htmlFor="name"></label>

<input type="text" id="name" />
```

#### 注释

由于 JSX 中遵守的是 JavaScript 语法，所以需要使用 `{}` 中插入 `/**/` 的注释写法才可以生效。表示 `{}`会将 `/**/` 当成 JS 逻辑去执行。

```jsx
<div>
	{/* 注释 */}
</div>
```

#### 条件渲染

- 使用 **`if/elseif`、`switch`** 或者**三元表达式 ** 等语句在外部判断 `return` 的 JSX。

```jsx
import React from 'react'

export default class App extends React.Component {
  render () {
    const { type } = data
    const tag = type => {
      if (type === 'none') {
        return <span></span>
      } else {
        return <span>已经有数据了哦！</span>
      }
    }
    return tag(type)
  }
}
```

```jsx
{element == 'icon' ? <span class="icon"></span> : null}
```

#### 循环渲染

> **JSX 本质上是 JavaScript ，只不过是支持了 XML 的语法及对应的语法糖而已，所以在 JSX 中可以同时编写 JavaScript 和 XML 代码。**
>
> 注意：**JavaScript 的代码需包含在 `{}`  表达式中执行。**

- 使用 `for` 循环或 `map()` 循环变量来渲染 JSX

方式一：

```jsx
import { Component } from 'react'

export default class App extends Component {
  state: {
    skills: [
        { label: 'JavaScript', status: 1 },
        { label: 'Java', status: 1 },
        { label: 'Go', status: 0 },
        { label: 'HTML', status: 1 },
        { label: 'CSS', status: 1 },
        { label: 'Vue', status: 1 },
        { label: 'React', status: 0 },
        { label: 'Angular', status: 0 }
  	]
  }
  
  render () {
    return (
      <ul>
        {
          this.state.skills.map(skill => {
            return (
              <li class={skill.status === 0 ? 'has' : 'none'}>{skill.label}</li>
            )
          })
        }
      </ul>
    )
  }
}
```

方式二：

```jsx
import { Component } from 'react'

export default class App extends Component {
  render () {
    const list = this.state.skills.map(item => <li class={skill.status === 0 ? 'has' : 'none'}>{skill.label}</li>)
    return (
      <ul>
        { list }
      </ul>
    )
  }
}
```

##### key 键绑定

作用：**标识唯一，方便虚拟 DOM 在更新时进行 diff 算法对比更新，提高性能**。**采用 `key="id"` 的形式书写，`id` 必须唯一**。

```jsx
import { Component } from 'react'

export default class App extends Component {
  render () {
    const list = this.state.skills.map(item => 
                                       	<li key={skill.id} class={skill.status === 0 ? 'has' : 'none'}>{skill.label}</li>)
    return (
      <ul>
        { list }
      </ul>
    )
  }
}
```

#### 属性绑定

##### key={value} 单个绑定

- **使用 `key={value}` 的形式为组件的某个属性绑定值**。

```jsx
<span class={'none'}></span>
```

##### {...attrs} 批量绑定

- **使用 `{...attrs}` 解构的形式为组件绑定多个属性值，`attrs` 必须是一个对象**。

```jsx
const attrs = { class: 'has', style: { marginLeft: '15px' } }

<span {...attrs}>已经有数据了哦！</span>
<!-- 等价于 class="has" style="margin-left: 15px;" -->
```

#### 事件绑定

注意：**`JSX` 内无法直接识别 React 的语法，所以需要提前对使用到的变量、方法解构出来再定义到 JSX 中。**

##### onXxx={} 普通事件

- **采用 `onXxx` 驼峰式写法命名，`{}` 单插值表达式绑定回调方法**

```jsx
import React from "react"

class Event extends React.Component {
  title = 'title'
  render() {
    return (
      <>
        <button onClick={ this.click1 }>click1</button>
        <button onClick={ () => this.click2('title') }>click2-args</button>
        <button onClick={ () => { console.log('click3') }}>click3</button>
      </>
    )
  }

  click1() {
    console.log('click1')
  }

  click2 = (...args) => {
    console.log(args)
  }
}

export default Event
```

- **`$event` 传参需包裹一个函数进行接收才能传递到方法体内**

```jsx
import { Component } from 'react'

export default class App extends Component {
  render () {
    const { submit } = this
    return (
      <form class='form-wrapper' style={{ marginTop: '15px' }}>
        <button onClick={$event => submit($event, 'info')}>提交</button>
      </form>
    )
  }
  
  submit (e, info) {
    console.log('提交', e, info)
  }
}
```

##### nativeOnXxx={} 原生事件绑定

- **使用 `nativeOnXxx` 的方式为组件绑定原生事件**。等价于 `@xxx.native`

```jsx
<iButton nativeOnClick={submit}>提交</iButton>
```

##### on\nativeOn 批量监听

- `onXxx` 和 `nativeOnXxx` 是绑定单个事件。 **JSX 提供了 `on ` 和 `nativeOn` 两个属性以对象的方式为组件以对象的形式绑定多个事件。**
- **多个事件的对象需使用 `{{}}` 双大括号进行绑定**

###### on={{}} 普通事件

```jsx
export default {
  methods: {
    handleMouseEnter () {
      console.log('mouseenter 原生事件')
    },
    handleMouseOut () {
      console.log('mouseout 原生事件')
    }
  },
  render () {
    return (
      <button
        on={{
          mouseenter: this.handleMouseEnter,
          mouseout: this.handleMouseOut
        }}
      >
        提交
      </button>
    )
  }
}
```

###### nativeOn={{}} 原生事件

```jsx
import iButton from './button'

export default {
  components: {
    iButton: iButton
  },
  methods: {
    handleClick () {
      console.log('click 事件')
    }
  },
  render () {
    return (<iButton nativeOn={{ click: this.handleClick }}>提交</iButton>)
  }
}
```

##### 事件修饰符

Vue 在 `createElement()` 渲染函数中提供了部分事件修饰符的替换符，如下表：

- **`&`：等价于 `.passive`**
- **`!`：等价于 `.capture`**
- **`~`：等价于 `.once`**

以上事件修饰符在 JSX 中也能使用。

```jsx
<button on={{
      '&click': this.click, // 等价于 v-on:click.passive
      '!click': this.click, // 等价于 v-on:click.capture
      '~click':  this.click, // 等价于 v-on:click.once
      '~!click':  this.click // 等价于 v-on:click.capture.once 或 v-on:click.once.capture
}}></button>
```

#### 插槽

##### 默认插槽

- **`JSX` 中 默认插槽的定义使用与 `createElement()` 方法一样，用 `this.$slots.default` 接收并输出**。

###### 定义

```jsx
export default {
  render () {
    return (
      <main>
        {/**通过this.$slots.default定义默认插槽*/}
        <header>{this.$slots.default}</header>
      </main>
    )
  }
}
```

###### 使用

```jsx
<Center>
    {/*这里就是默认插槽*/}
	<p>头部栏</p>
</Center>
```

##### 具名插槽

- **`JSX` 中具名插槽的定义与使用，主要通过 `render()` 方法的 `this.$slots` 来区分实现：**
  - **`this.$slots.default` 则为默认插槽**
  - **`this.$slots.xxx` 则为具名插槽**

###### 定义

```jsx
export default {
  render () {
    return (
      <main>
        {/**通过this.$slots.default定义默认插槽*/}
        <header>{this.$slots.default}</header>
        {this.$slots.body}
        {this.$slots.footer}
      </main>
    )
  }
}
```

###### 使用

```jsx
<Center>
   <template #default>头部栏</template>
   <template #body>
     <div>我是body主体</div>
   </template>
   <template #footer>
     <footer>底部栏</footer>
   </template>
</Center>
```

##### 作用域插槽

描述：**作用域插槽的定义是要让父组件在插槽中能够访问到子组件的数据**。

###### 定义

- **子组件在定义作用域插槽时，需要通过 `this.$scopedSlots` 找到指定具名插槽，接着传递一份数据过去，即为作用域插槽。**
  - **`$scopedSlots` ：即包含了 `default` 默认插槽，由包含了具名插槽。**

```jsx
const data = { name: 'Footer' }
<div>
	{this.$scopedSlots.header(data)}
</div>
```

###### `.vue` 中使用

```jsx
<Center>
   <template v-slot:title="scope">
      <h1>{{ scope.name }}</h1>
   </template>
</Center>
```

###### JSX 中使用

- **在 `JSX` 中，通过使用 `scopedSlots` 属性设定一个默认/具名插槽，定义一个回调方法，传递一个 `props` 参数来接收子组件的数据，最后 `return` 渲染出一个插槽组件**。即**完全通过 JavaScript 的方式来控制具名插槽的作用域通信**。
- 注意：**`scopedSlots` 和方法参数体 都使用 `{{}}` 双大括号来解析**

```jsx
<Center>
	<div scopedSlots={{ default: {{ props }} => { return <span>{props.name}</span> } }}></div>
</Center>
```

## 指令

### dangerouslySetInnerHTML 渲染

作用：**可以将 HTML 字符串渲染为 HTML 标签**，传入 `__html` 为 key 的对象。不过这个属性是具有风险的，若 `__html` 传入的是具有攻击性的 HTML 字符串，那么对于网页来说是有危险的。

```jsx
<p dangerouslySetInnerHTML={{ __html: '<div>hello world</div>' }}></p>
```

## 组件

**组件，从概念上类似于 JavaScript 函数。它接受任意的入参（即 “props”），并返回用于描述页面展示内容的 React 元素**。

组件允许你将 UI 拆分为独立可复用的代码片段，并对每个片段进行独立构思。在 React 中，组件的创建方式分为 2 种：Class 类组件 和 Functional 函数式组件。

组件设计原则：**根据[单一功能原则](https://en.wikipedia.org/wiki/Single_responsibility_principle)来判定组件的范围。也就是说，一个组件原则上只能负责一个功能。如果它需要负责更多的功能，这时候就应该考虑将它拆分成更小的组件**。

### Class 类组件 【React 17】

> 注：React 18 已不采用 class 类组件的形式，而是 function 函数式组件。

Class 类组件通过 ES6 的 `class` 类定义组件的，并采用 ES6 Module 的形式进行导入导出操作。【**面向对象**】

#### React.Component 类

React 的组件采用 `jsx` 为后缀的文件进行编写，在 `.jsx` 组件文件中，需导入 `react` 库，该库提供了一个 `Component`类用于构建 React 的 JSX 组件并封装相关的组件私有属性、方法、以及对应的 `render()` 渲染操作。

> `Component`： **是一个专门用于构建 React 组件的类，当其他类 `extends`继承于  Component 类时，便拥有了在 `render()` 方法种编写 JSX 结构的能力，这样就得到了一个 React 的组件类**。

最后再通过 `export` 将该组件进行导出给外部复用。

```jsx
import React from 'react'

class App extends React.Component {
  render(){
    return <div>hello react</div>
  }
}

export default App
```

需注意：**其他地方引入的 React 组件标签，必须采用首字母大写字母的形式，否则会报错，这样是为了区分原生 HTML 标签和 React 组价标签**。

```jsx
import React from 'react'
import ReactDOM from 'react-dom'
import App from './App.jsx'

ReactDOM.render(<App></App>, document.getElementById('root'))
```

#### 组件嵌套

一个 `.jsx` 文件中可定义多个 Class 类组件，并可进行组件嵌套。

注意：**只有 `export default` 导出的是主组件，其他的都是子组件**。

```jsx
import React, { Component } from 'react'

class Child extends Component {
  render() {
    return <div>child</div>
  }
}

class Father extends Component {
  render() {
    return (
    	<Child></Child>
    )
  }
}

export default Father
```

#### 组件样式

React 组件中采用**引入全局样式**和**行内样式**两种方式去编写组件的样式。

- 引入全局样式

```jsx
import React, { Component } from 'react'
import './assets/app.css' // 引入全局样式

class App extends Component {
	render() {
    return (
    	<div className="main"></div>
    )
  } 
}
```

- 行内样式

```jsx
import React, { Component } from 'react'

class App extends Component {
	render() {
    return (
      // 行内样式
    	<div style={{ fontSize: '12px', color: 'red' }}></div>
    )
  } 
}
```

#### 事件绑定处理

React 中，组件的事件绑定处理通过以下几种方式来定义：

```jsx
import React from "react"

class Event extends React.Component {
  title = 'title'
  render() {
    return (
      <>
        <button onClick={ this.click1 }>click1</button>
        <button onClick={ () => this.click2('title') }>click2-args</button>
        <button onClick={ () => { console.log('click3') }}>click3</button>
      </>
    )
  }

  click1() {
    console.log('click1')
  }

  click2 = (...args) => {
    console.log(args)
  }
}

export default Event
```

注意：**`onClick={}` 表达式中的函数不能立即执行，要么为其包裹一层 `() => ` 匿名函数，要么不执行，否则会报错**。就像这样：

```jsx
<!-- <button onClick={ this.click2('title')() }>click2-args</button> 会报错！！！ -->

<button onClick={ this.click1 }>click1</button>
<button onClick={ () => this.click2('title') }>click2-args</button>
```

##### 事件处理函数中的 this

在React的 JSX 中，当调用的事件处理函数中有对当前 class 类成员的 this 引用，那么会分情况进行处理：

- 匿名函数

> 当 JSX 中调用的事件处理函数是匿名函数时，由于匿名函数中的 `this` 指向是定义时所在的对象，而非使用时所在的对象；所以当在 JSX 中通过 this 调用类的匿名函数方法时，相当于一开始就定义了匿名函数的 this 指向这个类。所以在匿名函数中可以直接通过 this 引用类的成员。
>
> > 也就是说 `click2` 中的 `this` 就是 `render()` 函数中的 `this`。

```jsx
import React from "react"

class Event extends React.Component {
  title = 'title'
  render() {
    console.log(this) //Event{...}
    return (
      <>
        <button onClick={ this.click2('title') }>click2-args</button>
        <button onClick={ () => this.click3('title') }>click2-args</button>
      </>
    )
  }

  // 匿名函数的 this 是定义时就指向好了的 Event 类，即 `this.click2()` 的这个 this。
  click2 = (...args) => {
    console.log('click2', this, this.title) // Event{...} title
  }
  
  // 因为外面包裹了一层匿名函数，已经固定了 this 指向，所以 click3 函数内部的 this 也与外部一致
  click3() {
    console.log('click3', this, this.title) // Event{...} title
  }
}

export default Event
```

- 普通函数

> 如果**调用的事件处理函数是普通函数时，普通函数中的 this 就会指向 undefined**。因为 **React 并不会真正的绑定事件到每一个具体的元素上，而是采用事件委托代理的模式，会将事件绑定到 `root` 根节点上，当事件触发时会根据 `e.target` 属性去查找真正的事件源 DOM，（事件代理系统调用的事件），所以此时事件处理函数中的 `this` 并不是指向事件源，而是 undefined**。
>
> > 普通函数中 this 的 指向问题：
> >
> > ```javascript
> > 如果一个普通函数在全局环境下运行，则 this 就指向顶层对象（window）
> > 如果一个普通函数作为对象的某个方法运行，则 this 就指向那个对象
> > 如果一个普通函数作为构造函数，则 this 就指向实例对象
> > ```

```jsx
import React from "react"

class Event extends React.Component {
  title = 'title'
  render() {
    console.log(this) //Event{...}
    return (
      <>
        <button onClick={ () => this.click2('title') }>click2-args</button>
      </>
    )
  }

  click2() {
    console.log('click2', this, this.title) // undefined 报错
  }
}

export default Event
```

###### 解决方案

可以通过 JS 函数原型提供的 `bind()` 方法去强行纠正普通函数中的 this 指向，或者直接使用匿名函数

> 作用：**在 `click2()` 函数执行时，会将 `render()` 函数所处的 this 传入给 `click2()` 内部并进行绑定，这样 `click2()` 函数中的 `this` 就一并指向了 Event 的实例对象**。

```jsx
import React from "react"

class Event extends React.Component {
  title = 'title'
  render() {
    console.log(this) //Event{...}
    return (
      <>
        <button onClick={ () => this.click2('title') }>click2-args</button>
        <button onClick={ this.click2('title').bind(this) }>click2-args</button>
        <button onClick={ this.click3('title') }>click2-args</button>
      </>
    )
  }

  click2() {
    console.log('click2', this, this.title) // undefined 报错
  }
  
  click3 = () => {}
}

export default Event
```

###### call、apply、bind 方法

这 3 个方法都是用于改变函数内 `this` 指向的，且都是函数的原型方法，区别在于传参方式和行为不同。

- **`call(this, arg1, arg2,...)`**：**第一个参数也是this的指向，后面传入的是一个参数列表。当一个参数为null或undefined的时候，表示指向window（在浏览器中），和apply一样，call也只是临时改变一次this指向，并立即执行。**

```js
fn.call(obj1, 1,2,3,4) // 立即执行
```

- **`apply(this, [arg1,arg2,...])`**：**接受两个参数，第一个参数是this的指向，第二个参数是函数接受的参数，以数组的形式传入，且当第一个参数为null、undefined的时候，默认指向window(在浏览器中)，使用apply方法改变this指向后原函数会立即执行，且此方法只是临时改变thi指向一次**

```jsx
fn.apply(obj1, [1,2,3,4]) // 立即执行
```

- **`bind(this,  arg1, arg2,...)`：第一参数也是this的指向，后面传入的也是一个参数列表(但是这个参数列表可以分多次传入，call则必须一次性传入所有参数)，但是它改变this指向后不会立即执行，而是返回一个永久改变this指向的函数。**

```js
fn.bind(obj1, 1,2,3,4) // 不立即执行
fn.bind(obj1, 1,2,3,4)() // 立即执行
```

##### event 事件对象

在 JSX 绑定的事件中，React 会自定默认传递一个事件对象到第一个参数，但这个事件对象并不是普通浏览器原生的，而是 React 自己内部构建模拟的一个事件对象 `SyntheticBaseEvent`，其中包含了常用的 `bubbles`、`stopPropagation`、`preventDetault` 等属性。

- **通过 `e.detail` 属性获取到事件传入的参数值。**

```jsx
import React from "react"

class Event extends React.Component {
  render() {
    return (
      <>
        <button onClick={ () => this.click2('title').bind(this) }>click2-args</button>
      </>
    )
  }

  click2(e) {
    console.log(e) 
    // SyntheticBaseEvent {_reactName: 'onClick', _targetInst: null, type: 'click', nativeEvent: PointerEvent, target: button, …}
  }
}

export default Event
```



### Functional 函数式组件

React 的函数式组件是**直接通过定义一个 `function` 函数，该函数直接 `return` 一个 JSX 结构即可**，并采用 ES6 Module 的形式进行导入导出操作。【**面向过程**】

函数式组件是一个**无状态组件**，即只能用于单纯的展示动作，没有任何的私有、公用状态。而到了 v16.8 出现了 React Hooks 之后，便让函数式组件有了自己的状态，之后便大力推崇函数式组件进行编写。

> 注意：**函数式组件的名称必须是首字母大写！**

```jsx
function App() {
  return (
  	<div class="main">app</div>
  )
}

export default App
```

该函数是一个有效的 React 组件，因为它接收唯一带有数据的 “props”（代表属性）对象与并返回一个 React 元素。这类组件被称为“函数组件”，因为它**本质上就是 JavaScript 函数**。

## Ref 引用

在 React 中，`ref` 的引用可以通过属性绑定值的方式获取到真实DOM、组件实例。主要有 2 种方式：

- **`this.refs`：`refs` 会存储当前组件中使用 `ref` 属性关联的所有 DOM、组件实例，并由 `this` 访问。**【已废弃】

注意：**在 `<React.StrictMode>` 严格模式中，使用`this.refs` 会报错，因为 `ref` 采用的是写死的字符命名，存在后续命名覆盖的风险，所以被废弃了**。

```jsx
import { Component } from 'react'

export default class Ref extends Component {
  render() {
    return (
      <>
        <input type="text" ref="myref" />

        <button onClick={ () => { this.out.bind(this) }}>refs</button>
      </>
    )
  }

  out() {
    console.log(this.refs) // {myref: input}
  }
}
```

- **`React.createRef()`：创建一个 Ref 变量，返回给一个命名变量，再将该变量绑定到DOM、组件身上，这样变量名即是 Ref 引用名，避免了 `this.ref` 的命名覆盖风险。**

绑定：

```jsx
ref={this.myref2}
```

```jsx
import React,{ Component } from 'react'

export default class Ref extends Component {
  myref2 = React.createRef()
  render() {

    return (
      <>
        <input type="text" ref={this.myref2} />

        <button onClick={ this.out2.bind(this) }>myref2</button>

      </>
    )
  }
}
```

获取：**直接通过 `this.变量名` 获取即可。不过获取到的是一个 `{current: xxx}` 的对象，所以还需要 `this.xxx.current` 才能获取到真实 DOM 、组件实例**。

```jsx
out2() {
   console.log(this.myref2) // {current: input}
   console.log(this.myref2.current) // input
}
```

## 数据挂载方式

在 React 中，数据绑定的方式主要有以下几种：

### State 状态

在 React 中，所有可变的量都称之为状态，状态被封装在组件内部，用于调整组件的行为、样式等。状态就是组件描述某种情况的数据，由组件内部自己维护。

- **`state` 状态是私有的，外部不可见，并且完全受控于当前组件。**

#### 定义 State

- React v17

> **在 Class 组件中，有一个 `state` 的固定属性（不可变），它负责维护这个 Class 组件中的所有状态数据，只要我们想要操作某个 state 状态直接 `this.state.xxx` 引用该属性即可**。

##### 方式一

> 直接定义为类实例成员

```jsx
import React, { Component } from 'react'

export default class State extends Component {
  state = {
    count: 0
  }

  render() {
    return (
      <>
        <span>{this.state.count}</span>
      </>
    )
  }
}
```

> 注：**当 `render()` 触发渲染组件时，只要是在相同的 DOM 节点下，那么从始至终就只会仅有一个当前组件的 `class` 实例被创建。**

##### 方式二

> 构造函数中为组件实例添加 state 属性
>
> > 注：**只有在构造函数中，`this.state.xx = xx` 赋值操作才会触发响应式更新，其他地方都需要主动调用 `this.setState()` 方法**。

```jsx
import React, { Component } from 'react'

export default class State extends Component {
  constructor() {
    super() // 必须调用
    this.state = {
      count: 0
    }
  }

  render() {
    return (
      <>
        <span>{this.state.count}</span>
      </>
    )
  }
}
```

##### 注意点

1、**React 并没有像 Vue 那样对状态变量的 `=`赋值操作进行响应式监听。**例如下面的代码是不会触发状态更新的：

```js
this.state.comment = 'Hello';
```

需要主动使用**`this.setState()` 方法主动让 React 感知到某个状态改变了，并随之 Class 组件的 `render()` 函数重新渲染，以保持数据视图同步更新**。

```js
// Correct
this.setState({comment: 'Hello'});
```

- **构造函数是唯一可以给 `this.state` 赋值的地方。**

2、**`state` 状态 和 `props` 属性的更新可能是异步的**。

> **出于性能考虑，React 可能会把多个 `setState()` 调用合并成一个调用。** 解决方案见下文。

#### setState() 更新状态

作用：**传入要修改的状态数据，并通知 React 更新视图**。在修改状态之后，可以立即使用最新值。

```jsx
import React, { Component } from 'react'

export default class State extends Component {
  state = {
    count: 0
  }

  render() {
    return (
      <>
        <button onClick={ this.add }>-</button>
        <span>{this.state.count}</span>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>+</button>
      </>
    )
  }
  
  add = () => {
    this.setState({ count: this.state.count - 1 })
    console.log(this.state.count) // -1
  }
}
```

##### setState() 的异步同步处理

在 React 17 中，使用 `setState()` 方法更新状态会出现一种特殊行为：

- **在同步逻辑中（生命周期函数、正常方法...）：异步更新状态，真实DOM** （无法立即拿到最新的值）
- **在异步逻辑中（addEventListener 异步回调，setTimeout 定时器...）：同步更新状态，真实DOM** （可以立即拿到最新的值）

> 举例：
>
> 同步逻辑中：尽管连续写了 3 次 `setState()` 方法，但最终页面的 `count` 只更新了一次，且输出的值还是为 `1`，证明只更新了一次。
>
> ```jsx
> state = { count: 1 }
> Synchronization = () => {
>   this.setState({ count: this.state.count + 1 })
>   console.log(this.state.count) // 1
>   this.setState({ count: this.state.count + 1 })
>   console.log(this.state.count) // 1
>   this.setState({ count: this.state.count + 1 })
>   console.log(this.state.count) // 1
> }
> ```
>
> 异步逻辑中：写了 3 次 `setState()` ，会依次进行更新 3 次。最终 `num` 的值为 `4`。
>
> ```jsx
> state = { num: 1 }
> asyncHandle() {
>   setTimeout(() => {
>     this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 2
>     this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 3
>     this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 4
>   }, 0)
>   
>   document.querySelector('#main').addEventListener('click', () => {
>   	this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 5
>     this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 6
>     this.setState({ num: this.state.num + 1 })
>     console.log(this.state.num) // 7
>   })
> }
> ```

这是因为 React 为了节省性能开销，采用了**批量更新机制**。

###### 批量更新机制

在 React17 的响应式系统源码中有一个名为 **`batchUpdate`** 的变量，这是用于**开启批量更新机制的一个开关阀**。

- 当React 检测到 JS 引擎进入到**同步函数（生命周期函数、正常方法...）**时，**会将 `batchUpdate` 至为 `true`**，表示为 **`合并更新` **的意思，会以**队列**的形式进行操作。

  > 先理解下什么是队列？
  > **队列**属于常用的数据结构之一。其特点是：**只允许在表的一端插入，表的另一端进行删除。所以只有最早进去的数据才会被最早删除，若没有数据则为空队列。故队列又称为先进先出（FIFO-First In First Out） 线性表**。

  - **程序碰到一个 `setState()`就会把这个方法放入队列中，如果一下子出现了多个 `setState`操作，会一起放入队列中，以最后一个为主**。

- 如果检测到 JS 引擎进入到**异步函数（addEventListener 异步回调，setTimeout 定时器...）**时，**会将 `batchUpdate` 至为 `false`，即不会阻碍其他 `setState()` 的执行，只要遇到就立马执行，从而实现同步更新的操作**。

###### 解决方法

如果想在  `setState()` 执行之后立即获取最新状态，有以下几种解决方式：

- **setState(callback(state,props)) 接收一个函数**

> `this.setState()` 可接收一个函数，函数会接受 `state` 和 `props` 参数。表示：
>
> - **`state`：当前组件的 `state` 上一次更新的旧值**
> - **`props`：当前组件的 `props` 属性**
>
> > 匿名函数：
> >
> > ```js
> > this.setState((state, props) => ({
> >   counter: state.counter + props.increment
> > }));
> > ```
>
> > 普通函数：
> >
> > ```js
> > this.setState(function(state, props) {
> >   return {
> >     counter: state.counter + props.increment
> >   };
> > });
> > ```
>
> 最终返回一个对象，表示要**应用到 `state` 状态集合上的最新值**，以此更新组件状态与页面。

- **setState(state,callback) 回调函数中获取**

> `setState(state,callback)` 接收第二个参数，该参数是一个回调函数，**可以让`setState()` 不论在同步/异步逻辑中都能立即获取到最新的状态值，不过这个值是在 render 方法执行完毕之后才进行回调的**。

> 注意：仅限于本次 `setState()` 更新，它不会关联到前面的 `setState()` 的更新，而继发更新，也就是说，如果连续写了多个 `setState()` 方法，然后在第二个参数回调函数中获取最新的值，那么每次的 `setState()` 只会获取到当前这一次状态值更新之后的值，不会以上一次 `setState()` 更新的值为基础之上进行递增更新。

```jsx
state = { count: 1 }
Synchronization = () => {
  this.setState({ count: this.state.count + 1 }, () => {
    console.log(this.state.count) // 2
  })
  // 都是 2 ，回调函数中能获取到最新的值，但不会基于上一次的更新值来进行更新
  this.setState({ count: this.state.count + 1 }, () => {
    console.log(this.state.count) // 2
  })
  this.setState({ count: this.state.count + 1 }, () => {
    console.log(this.state.count) // 2
  })
}
```

- **使用 `promise + asyce` 进行封装**

```jsx
async  asyceSetState(state) {
  new Promise((resolve, reject) => {
    this.setState(state, () => { resolve() })
  })
}

Synchronization = async () => {
  await this.asyceSetState({count: 2})
  console.log(this.state.count) // 2
}
```

#### 更新数组和对象

在 React 中，为了避免源数据改动而造成一些意外情况，因此遵循**数据不可变**原则，**尽可能的不对源数据做改动，而是先拷贝一份副本在副本中进行改动，最后通过 `setState` 更新到源数据**，以此间接更新状态。

- **在每次改变成员值之后，进行一次深拷贝**

```jsx
import React, { Component } from 'react'

export default class State extends Component {
  state = {
    list: [1, 2, 3, 4]
  }

  render() {}
  
  add = () => {
    const newList = [...this.state.list] // 拷贝副本
    newList.push('1')
    
    this.setState({ list: newList }) // 更新状态、视图
  }
}
```

#### 单向数据流

在 React 中，不管是父组件还是子组件都无法得知某个组件是有状态的还是无状态的，它们的 `state` 都是局部封装在各自组建内部中使用，除了拥有它的组件本身，对外并不可见。

所以，**虽然组件可以将自身的 `state` 状态都传递给子组件的 `props` 进行接收，但子组件本身是并不关心这份 `props` 数据是从哪来的**。这在 React 中，通常被称为 **“自上而下” 或 “单向” 的数据流**。

如果把组件树想象成一个 `props` 的数据瀑布的话，那么每个组件的 `state` 就像是在任意一点上给瀑布增加水量的源，但是它只能向下流动。

### Props 属性

在 React 中，可以通过为组件定义 `props` 属性，以实现父子组件之间的通信机制，**每个父组件都可以提供 props 给它的子组件，从而将一些信息传递给它**。 

- **`props` 可以理解为一个 JavaScript 函数（组件）要从外接受的参数。**

> 注意：在这里，React 17 和 React 18 的区别在于 React 17 使用类组件，React18 使用函数式组件。

#### 传递 props

直接通过类似于**书写 HTML 属性（`key=value`）的方式传递给子组件**即可：

- React 17

```jsx
import React, { Component } from 'react'
import Navbar from './Navbar'

export default class Props extends Component {
  render() {
    return <Navbar flag={true} title="猫眼电影"></Navbar>
  }
}
```

- React 18

```jsx
export default function App() {
  return (
    <Child hasMemo={true} place="子组件" />
  )
}
```

#### 接收 props

- React 17：默认接收父组件传递的 `props`，直接通过 `this.props` 访问即可

```jsx
import React from "react"

export default class Navbar extends React.Component {
  render() {
    const { title, flag } = this.props
    return <>
        {flag && <header className="nav">{title}</header>}
      </>
  }
}
```

- React 18：**以函数参数形式获取**

```jsx
export default function (props) {
  return <>
        {props.flag && <header className="nav">{props.title}</header>}
      </>
}
```

注意：**`props` 是只读的，不可被更改**。

#### 属性规则

##### 验证

- React 17：**在 `class` 类中定义一个固定名称为 `propsTypes` 的类成员**。

> **`propTypes` 成员中的属性规定接收一个验证函数，可以通过 React 自带的 `prop-types` 库中包含的若干校验函数来进行验证**。
>
> `prop-types` 主要含有以下校验函数：
>
> > - `any`：任何值
> > - `array`：数组
> > - `bigint`：BigInt 类型
> > - `element`：DOM 元素类型
> > - `func`：function 函数
> > - `number`：number 数值
> > - `object`：Object 对象
> > - `string`：string 字符串
> > - `symbol`：Symbol 元类型
> > - `bool`：boolean 布尔
> > - ...

```jsx
import React from "react"
import types from 'prop-types'

export default class Navbar extends React.Component {
  // 方式一
  static propTypes = {
    flag: types.bool,
    title: types.string
  }

  render() {
    const { title, flag } = this.props
    return <>
        {flag && <header className="nav">{title}</header>}
      </>
  }
}

// 方式二
Navbar.propTypes = {
  flag: types.bool,
  title: types.string
}
```

- React 18

##### 默认值

- React 17：**在 `class` 类中定义一个固定名称为 `defaultProps`  的类成员，并声明对应 `props` 属性的默认值。**当父组件不传递 props 时，则采用默认值。

```jsx
import React from "react"
import types from 'prop-types'

export default class Navbar extends React.Component {
  // 方式一
  static defaultProps = {
    flag: true,
    title: '好好好'
  }

  render() {
    const { title, flag } = this.props
    console.log(title, flag) // 好好好 true
    return <>
        {flag && <header className="nav">{title}</header>}
      </>
  }
}

// 方式二
Navbar.defaultProps = {
  flag: true,
  title: '好好好'
}

```

- React 18：**直接给函数形参设定默认值，当值为 `undefined` 或 未传递 时，则使用默认值**

```jsx
function Avatar({ person, size = 100 }) {
  // ...
}
```

##### {...} 简写形式

**可以通过 `{...obj}` 的扩展语法，一次性传递多个 `props`。前提是该 `obj` 内的属性集与声明接收的 `props` 集名称要  一致。**

```jsx
import React, { Component } from 'react'
import Navbar from './Navbar'

export default class Props extends Component {
  render() {
    const params = { flag: true, title: '猫眼电影' }
    return <Navbar {...params}></Navbar>
  }
}
```

#### 传递组件

**`props` 也可以用来传递一个组件下沉到底层中，适用于当有且仅有少数底层组件需要用到顶层组件的 `state` 状态，但又不想层层传递 `props` 时的场景。**

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    username: 'huangkaijun',
    link: 'http://localhost:3000/login',
    account: '18022348790'
  }

  render() {
    /**
     * 当嵌套深的子组件需要顶层组件的 state 状态数据时，一般需要传递多层 props，
     * 而如果将子组件提升到顶层组件来定义并处理， 便不需要逐层传递 props 给 <Avatar> 子组件
     */
    const Avatar = <>
      <span>用户名：{this.state.username}</span>
      <a href={this.state.link}></a>
    </>
    return <User avatar={Avatar} account={this.state.account}></User>
  }
}

class User extends React.Component {
  render() {
    return <>
      <div className='user'>
        {this.props.avatar}
        登录账号: {this.props.account}
      </div>
    </>
  }
}
```

这种对于组件的控制反转减少了在应用中传递的 `props` 数量，会在很多场景下减少书写的代码，使得对根组件有更多的把控。但并不适用于所有场景，这种**将逻辑提升到组件树的更高层次来处理，会使得高层组件变得更复杂，且会强行将底层组件使用这样的形式，复用性差**。

## 受控与非受控组件

在 React 中，**组件分为有状态和无状态组件（尽量少写有状态组件），而又根据受控行为细分为 “受控组件” 和 “非受控组件”**。一般常见于表单的若干控件中。在大多数情况下，一般推荐使用受控组件来处理表单数据，**在受控组件中，表单数据是由 React 组件状态来管理的；而在非受控组件中，表单数据是由 DOM 节点自身来处理**。

另一种广义的说法：**React 组件的数据渲染是否被调用者传递的 `props` 完全控制，完全控制则为受控组件，否则为非受控组件。**

### 非受控组件

非受控组件，可以直接理解为**无法直接被外部控制、没有状态关联的、只读的无状态组件**，客观角度来说它就是 “非受控组件”。

- **非受控组件的数据是由 DOM 节点自身来处理，外部通过 `ref` 引用来获取值**。

> 例如：表单的 `<input/>` 元素，对于 React 来说，它本身是无状态组件，且只有一个 `value` 属性可以被外部来控制它的值，而如果我们将该 `value` 的值直接写死，并且直接通过 `ref` 来控制获取它的 `value` 值，那么对于 `<input/>` 元素本身来说，它就是一个值不会被外部受控制的无状态组件。
>
> ```jsx
> import React from 'react'
> 
> export default class App extends React.Component {
>   input = React.createRef()
>   render() {
>     return <>
>       <input name='user' value="huanglaijun" ref={this.input}></input>
>       <button onClick={() => this.getValue() }>获取值</button>
>     </>
>   }
> 
>   getValue() {
>     console.log(this.input.current.value) // huangkaijun
>   }
> }
> ```
>
> 由以上代码可以看出，\<input/> 元素的 value 值已经被写死，我们所能做的就只有通过 `ref` 引用去获取它的值，并不能直接控制它的状态值。那么这个 \<input/> 就是一个非受控组件。
>
> 对于这类代码来说，因为**非受控组件将真实数据都存储在 DOM 节点中**，所以在使用非受控组件时，很容易集成 React 和 非 React 代码，如果**不介意代码美观性，并且想快速编码（不需要为状态编写处理函数），这个 \<input/> 的值不需要有后续的状态控制流程，可以使用非受控组件，否则应该使用受控组件**。

注意：**非受控组件若使用 value 属性赋于初始值，则不仅会报错，且不允许被用户修改值！**

#### 默认值

在非受控组件中，是不支持为表单控件的 `value` 属性进行赋值的，否则会报错：

![](react-media/非受控组件-defaultValue 默认值.png)

> 意思**是给`input`添加了`value`属性，必须再加上`onChange` 或者`readOnly`属性，要么就将 value 改为`defaultValue`**。

因为，在 React 渲染时，\<input/> 元素的 value 属性会覆盖 DOM 节点中的值，如果为 \<input/> 元素的 value 属性绑定了值，那么外部可以通过 `onChange` 事件（代码）来改变控制它的 `value` 值，这样就不是非受控组件了。

为此，React 为表单的控件都设定了对应的默认值属性，用于**能赋予非受控组件一个初始值，但是不去控制后续的更新**。如下：

##### defaultValue

- `<textarea/>`、`<input/>`、`<select/>`...

```jsx
import React from 'react'

export default class App extends React.Component {
  input = React.createRef()
  render() {
    return <>
      <input name='user' defaultValue="huanglaijun" ref={this.input}></input>
      <button onClick={() => this.getValue() }>获取值</button>
    </>
  }

  getValue() {
    console.log(this.input.current.value) // huangkaijun
  }
}
```

##### defaultChecked

- `<input type="checkbox">`、`<input type="radio">`

```jsx
import React from 'react'

export default class App extends React.Component {
  radio = React.createRef()
  render() {
    return <>
      <input type="radio" defaultChecked={true} ref={this.radio}></input>
      <button onClick={() => this.getValue() }>获取值</button>
    </>
  }

  getValue() {
    console.log(this.radio.current.value) // on
  }
}
```

注意：**在 React 中，`<input type="file" />` 始终是一个非受控组件，因为它的值只能由用户设置，而不能通过代码控制**。

#### 特点

非受控组件的特点很明显：

- **值是写死的，没有状态关联，也没有对应的 change 事件进行状态改变处理**
- **对外是只读的，值只能由组件自身来设定，无法将值传递给子组件**
- **由于 render() 方法是要 setState() 方法调用之后才会触发，而非受控组件不关联状态，所以它也不会再次触发 render() 渲染更新页面**

### 受控组件

受控组件，很容易理解：**`可以被外部控制、可读的有状态组件`**，就是受控组件。

在 React 中，**状态通常保存在组件的 `state` 属性中，并且只能通过 `setState()` 方法来更新**，而**将表单控件的 DOM 节点中保存的数据通过 `state` 状态来控制，使得 React 的 `state` 成为组件唯一的 “数据源”，并由 React 的状态来控制表单控件所发生的行为**，这就是 “受控组件” 的意义。

在编写 React 应用时，封装组件最好是将其封装为受控组件，由外部来控制其行为。

#### 特点

对于受控组件来说：

- **本身几乎是无状态的，靠外部传递的 `props` 来控制组件的状态**

```jsx
import React from  'react'

export default class App extends React.Component {
  render() {
    return <>
    	<label htmlFor={this.props.name}>{this.props.label}</label>
    	<input type="text" value={this.props.value} onChange={ (e) => this.props.event(e.target.value) }></input>
    </>
  }
}
```

#### 表单

在 React 里，HTML 表单元素的工作方式和其他的 DOM 元素有些不同，这是因为表单元素通常会保持一些内部的 state。

##### 状态管理

在 React 的表单中，通常使用 “受控组件” 控制 `<input>` 等控件的状态，且React 并不像 Vue 那样使用 `v-model` 直接就完事儿了，而是需要**根据不同的表单控件有不同的状态管理方式，通常是通过 `value` + `事件处理函数 ` 组合对表单控件中的数据进行管理**。

###### input

表单中的 `<input/>` 控件通过 **`value` 绑定 `state` 状态赋于初始值，并仅采用 `onChange` 事件以原生方式获取值 `e.target.value`，并传递给 `setState()`  设置值，以此实现“受控”**。

- **text/textarea**

```jsx
<input type="text" value={this.state.name} onChange={ (e) => this.setState({ name: e.target.value }) }></input>
<input type="textarea" value={this.state.name} onChange={ (e) => this.setState({ name: e.target.value }) }></input>
```

- **radio**

与文本输入框不同的是，**`type=radio` 单选框状态控制主要由 checked 来控制，value 只是提供一个值而已**。

```jsx
<input type='radio' value="false" checked={this.state.flag === 'false'} onChange={ (e) => this.setState({flag: e.target.value}) } />
```

#### 示例

将表单的组件都变为受控组件：

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: '',
    content: '',
    radio: 1,
    flag: false
  }

  render() {
    return <>
      <input name='name' value={this.state.name} onChange={ this.setName.bind(this) }></input>
    	<input type='radio' value={true} checked={this.state.flag === true} onChange={ this.setFlag } />
      <input type="textarea" name='content' value={this.state.content} onChange={ this.setContent.bind(this) }></input>
    </>
  }
  
  setFlag = (e) => {
    this.setState((state) => ({flag: e.target.value }))
  }

  setName(e) {
    this.setState((state) => ({ name: e.target.value }))
    console.log(this.state)
  }

  setContent(e) {
    this.setState((state) => ({ content: e.target.value }))
    console.log(this.state)
  }
}
```

> 从以上代码可以看出，**受控组件编写的思路很像 Vue 的 `v-model` 双向数据绑定原理**。在这方面，Vue 为我们节省了很多步骤。

注意：**在 React 中，表单受控组件的 `onChange` 事件会变得跟 `oninput` 事件行为一样**。

> - **onchange：\<input/> 失去焦点，获取最新的值**
> - **oninput：\<input/> 每次输入都获取最新的值**

## 组件通信

### 父子通信

#### 传递回调方法（子传父）

在 React 中的父子组件通信中，父传子只能通过由父组件传递 `props` 属性数据给子组件去使用，而子组件想要传递给父组件数据或者通知父组件，那么可以通过**传递方法**的形式来实现。

在 React 中，**父组件不仅可以向子组件传递 `props`，也可以传递一个方法，再由子组件来自己调用，以此实现一个子向父通信**。

```jsx
import { Component, useState } from 'react'

export default class App extends  Component {
  getChildTitle(e) {
    console.log(e) // i am child
  }

  render() {
    return <>
        {/* 需要注意传递给子组件的必须是一个函数体，不能使用 () => 匿名函数，否则视为子组件需要重新执行一次函数 props.event()() 才会触发 */}
        <Child event={ this.getChildTitle.bind(this) }></Child>
    </>
  }
}

function Child(props) {
  return <button onClick={() => props.event('i am child') }>sendTitle</button>
}
```

注意：**在传递的方法中需要注意方法中的 this 指向，如果可能涉及到父组件的 state 状态数据更改，那么必须将传递的该方法定义为父组件的实例方法，这样 this 才会指向父组件自己，否则会失效**。

示例：

```jsx
import { Component, useState } from 'react'

export default class App extends  Component {
  state = {
    flag: 'false',
    childTitle: ''
  }

  setFlag = (e) => {
    this.setState((state) => ({flag: e.target.value }))
  }

  getChildTitle(e) {
    this.setState((state) => ({childTitle: e}))
  }

  render() {
    return <>
      <div className='nav'>
        <div>
          {/* radio 元素的状态控制主要由 checked 来控制，value 只是提供一个值而已 */}
          <input type='radio' value="true" checked={this.state.flag === 'true'} onChange={ this.setFlag } />
          show
          <input type='radio' value="false" checked={this.state.flag === 'false'} onChange={ this.setFlag } />
          hide
        </div>
        {/* 需要注意传递给子组件的必须是一个函数体，不能使用 () => 匿名函数，否则视为子组件需要重新执行一次函数 props.event()() 才会触发 */}
        <Child flag={this.state.flag} event={ this.getChildTitle.bind(this) }></Child>
        {this.state.childTitle}
      </div>
    </>
  }
}

function Child(props) {
  const [title, setTitle] = useState('') // 创建状态并取得该状态的更新值方法

  function setTitleHandler() {
    props.event(title) // 调用从父组件传递来的方法，将子组件的数据传递给父组件
  }

  return <>
    {
      props.flag === 'true' && <>
        <input type="text" value={title} onChange={ (e) => setTitle(e.target.value) } />
        <button onClick={() => setTitleHandler() }>sendTitle</button>
      </>
    }
  </>
}
```

#### ref 引用 （父向子）

在 React 中，**父组件可以通过对子组件设置一个 `ref`引用，以此拿到子组件的实例，去访问它的实例属性、方法，包括 `state`  状态**。 

```jsx
import React from 'react'

export default class App extends React.Component {
  field = React.createRef()

  render() {
    return <>
      <Field ref={this.field}></Field>
      <button onClick={ this.reset }>重置</button>
    </>
  }

  reset = () => {
    console.log(this.field)
    /*
      context()
      props()
      refs()
      state: { label: '用户名', value: '' }
      updater()
    */
    this.field.current.clear() // 调用子组件的方法清除子组件的状态
  }
}

class Field extends React.Component {
  state = {
    label: '用户名',
    value: ''
  }

  clear() {
    this.setState((state) => ({ value: '' }))
  }

  render() {
    return <>
      <label htmlFor="name">{this.state.label}</label>
      <input type="text" value={this.state.value} onChange={(e) => this.setState({ value: e.target.value })} />
    </>
  }
}
```

### 非父子通信

在 React 中，为非父子关系的两个组件之间进行通信，主要有以下方案：

#### 状态提升（中间人模式）

在 React 中，由于组件的 state 都是私有的，一个组件不能访问另一个组件的 state，但常常会有 **2 个不同的兄弟组件需要一份共享数据来实现一些操作，不过子组件可以调用父组件的方法，去更改父组件的 state**，这个时候就可以用到状态提升了。

**由于 React 中的数据是向下流动的，所以可以将这些共享的数据放在这 2 个组件的共同父组件中，由父组件充当数据传递的中间人，这样两个组件就都能使用这一份共享数据了。这个思想就是状态提升（Lefting State Up）**。

子组件：

```jsx
import React from 'react'

const type = {
  'h': '十六进制',
  'd': '十进制'
}

// 子组件
class NumberInput extends React.Component {
  // 调用父组件的方法更新 state 共享数据
  changeInputValue = (e) => {
    this.props.onChangeValue(e.target.value)
  }

  render() {
    return <>
      <div>
        <label htmlFor="number">{type[this.props.radix]}</label>
        <input name="number" type="text" value={this.props.number} onChange={ this.changeInputValue } />
      </div>
    </>
  }
}
```

父组件：

```jsx
function toDec(hex) {
  return (parseInt(hex + "", 16));
}
function toHex(dec) {
  return (Number(dec).toString(16));
}

export default class App extends React.Component {
  constructor(props) {
    super(props)
    // 共享数据与操作方法
    this.state = {
      number: '',
      radix: 'd'
    }
    this.changeInputNumber = this.changeInputNumber.bind(this)
  }

  // 更新 state 共享数据
  changeInputNumber(value) {
    this.setState({ number: value })
  }

  render() {
    const radix = this.state.radix
    const number = this.state.number
    const dec = radix === 'h' ? toDec(number) : number	// 判断进制，并进行转换
    const hex = radix === 'd' ? toHex(number) : number
    
    return <>
      {/* 共享数据与更新方法分配给子组件使用，由子组件调用更新父组件的 state 状态 */}
      <NumberInput radix='d' number={dec} onChangeValue={this.changeInputNumber}></NumberInput>
      <NumberInput radix='h' number={hex} onChangeValue={this.changeInputNumber}></NumberInput>
    </>
  }
}
```

小结：状态提升的思想其实并不难。就是将子组件的 state 提示到父组件，然后这个父组件的任何子组件就都能使用这个 state，从而达到多个组件之间共享 state 的目的。

#### 发布订阅模式

发布订阅是一种设计模式，并不是 React 独有的。

含义：**发布订阅模式规定有 2 种角色，分别是发布者、订阅者。订阅者用于获取发布者发送的消息数据，发布者用于发送消息给每个订阅者；发布者与订阅者之间规定好消息数据的格式，那么订阅者可以有多个，发布者也可以发送多次消息**，以此来进行不同环境下的通信。

我们可以单独封装一段发布订阅模式的代码，**用于 React 应用中一个父组件下不同子组件之间的通信**。

> React 提供了一个内部采用发布订阅模式实现的状态管理工具 Redux。

##### 实现代码

`store.js`： 

```js
// 调度中心
const bus = {
  list: [], // 订阅者列表
  subscribe(callback) { // 订阅函数。订阅者调用此方法订阅，以获取 publish() 发布的消息数据。
    // 一般接受的是 callback 回调函数，意为订阅者自己接受消息数据后自定义处理
    list.push(callback)
  },
  publish(data) { // 发布函数。用于向每个订阅者发送消息数据
    // 遍历订阅者数组，向每个订阅者发送指定统一格式的消息数据，由发布者决定，最终每个订阅者都会收到同样的消息数据，只不过订阅者自己的处理方式不同。
    this.list.forEach(() => {
      callback && callback(data)
    })
  }
}
```

示例

```jsx
import React from 'react'
import { bus } from './store'

// 主组件
export default class App extends React.Component {
  state = {
    data: [
      {
        id: 0,
        header: '拼多多',
        content: '哈哈哈嘿嘿嘿嘻嘻嘻呱呱呱'
      },
      {
        id: 1,
        header: '天猫商城',
        content: '你是我的神！'
      },
      {
        id: 2,
        header: '京东超市',
        content: '便宜又实惠'
      }
    ]
  }

  render() {
    return <>
      <ul>
        {
          this.state.data.map(item => {
            return <Item {...item} key={item.id} ></Item>
          })
        }
      </ul>
      <Article></Article>
    </>
  }
}

// 列表 组件
class Item extends React.Component {
  // 向订阅了消息的其他组件传递消息数据
  toggleContent = () => {
    bus.publish(this.props.content)
  }

  render() {
    return <>
      <li className="item" onClick={this.toggleContent}>
        <h3>{this.props.header}</h3>
      </li>
    </>
  }
}

// 文章内容组件
class Article extends React.Component {
  constructor() {
    super()
    this.state = {
      content: ''
    }
    // 订阅其他组件传递过来的消息数据
    bus.subscribe((data) => {
      this.setState({content: data})
    })
  }

  render() {
    return <article>{this.state.content}</article>
  }
}
```

#### context 状态树传参（跨组件）

在 React 中，基于**生产者-消费者的设计模式开发了一套跨组件通信的方案**，称为 **Context 上下文通信**。

> `生产者-消费者` 设计模式概念：**生产者负责提供服务（数据），在生产者可提供服务范围内（组件范围内），可以有任意多个消费者去获取生产者提供的服务（多个子组件去获取数据）**。

> 【Context 可以让我们无须明确地传遍每一个组件，就能将值深入传递进组件树】
>
> 注意：**Context 主要应用场景在于很多不同层级的组件需要访问同样一些的数据。请谨慎使用，因为这会使得组件的复用性变差。**

Context 上下文通信的作用**与 Vue 的 `provide/inject` 一样，可在一个父组件上下文空间里注入任意多个共享数据，该组件下的任何跨级子组件都可以访问并使用 Context 上下文空间中注入的共享数据，无需逐层为每层子组件手动添加 `props`**。

React 按需提供了 `React.createContext()` 方法用于支持该方案的创建过程。

##### React.createContext()

作用：**创建 `Context` 上下文对象，提供了生产者、消费者两个 API 接口**。

```jsx
const GlobalContext = React.createContext(/*默认值*/)
```

###### displayName 命名

`createContext()` 创建的 `context` 对象接收一个名为 `displayName` 的属性，值类型为字符串。

作用：默认情况下，**React 提供的 devtools 面板中是以 `Context.Provider\Consumer` 来命名组件的，我们可以通过为 `context.displayName` 赋值来重新自定义命名**。

默认命名：

![](react-media/context.displayName 命名前.png)

```jsx
const GlobalContext = React.createContext('default value')
GlobalContext.displayName  = 'Global'
```

命名后：

![](react-media/context.displayName 命名后.png)

##### 生产者 <Context.Provider>

> `React.createContext()`  创建之后的对象，包含了生产者  `<GlobalContext.Provider>` 和 `<GlobalContext.Consumer>` 消费者的构造标签。由于是 JSX 语法，所以这两个标签本质上是一个构造函数，只是遵循了 JSX  的表达方式。
>
> > 在 React 的 JSX 中，**组件本质上就是一个个构造函数，所以支持通过 JS 的形式去引用创建一个组件标签**。

作用：**用于父组件中，包裹最外层，表示一个上下文空间域，能在组件树间进行数据传递**。

```jsx
import React from 'react'

const GlobalContext = React.createContext()

export default class App extends React.Component {
  render() {
    return <>
      (
        <GlobalContext.Provider>
      		{/* 在父组件的UI范围内，创建一个上下文空间用于注入数据 */}
        	<div>...</div>
      	</GlobalContext.Provider>
      )
    </>
  }
}

```

###### value 注入数据

**`<Provider>` 提供了一个 `value` 固定属性以 `key:value` 的形式写在 `<Provider>` 标签身上，用来传递共享数据到上下文树空间中。**

```jsx
import React from 'react'

const GlobalContext = React.createContext()

export default class App extends React.Component {
  state = {
    title: 'hello world'
  }

  render() {
    return <>
        <GlobalContext.Provider value={{ title: this.state.title, flag: false }}></GlobalContext.Provider>
    </>
  }
}
```

注意：**当 Provider 的 `value` 值发生变化时，它内部的所有消费者组件都会重新渲染。**

##### 消费者 <Context.Consumer>

作用：**用于在包裹了 `<Context.Provider>` 的父组件范围内的任意跨级子组件，只要使用了 `<Context.Consumer>` 组件包裹就会成为消费者，可以订阅获取父组件注入在上下文树空间中的共享数据。**

不过，`<Consumer>` 的写法有点绕，**在使用 `<Consumer>` 标签内需要再额外套一个回调函数，该回调函数返回子组件的内容**。这回调函数主要是**用于通过形参接收来自上下文树空间中的共享数据**。

```jsx
class Child extends React.Component {
  render() {
    return <>
        <GlobalContext.Consumer>
          {/* 这里是一个 JavaScript逻辑，用来以函数形参的方式接收父组件注入的上下文共享数据 */}
          {
            (value) => {
              console.log(value)
              return <div>{value.flag}-----{value.title}</div>
            }
          }
        </GlobalContext.Consumer>
    </>
  }
}
```

##### 两者之间的状态交互

如果想要**让子组件改变父组件的状态，需要在 `<Provider>` 的 `value` 数据集中传递一个专门用于修改父组件状态的方法，给子组件接受并调用，以此更新页面**。

父组件：

```jsx
import React from 'react'

const GlobalContext = React.createContext()

export default class App extends React.Component {
  state = {
    title: 'hello world',
    flag: false
  }

  render() {
    return <>
    		{/* 向子组件传递数据的同时，传递修改某个状态的方法来由子组件去调用改变父组件的状态，以此更新页面 */}
        <GlobalContext.Provider value={{
          title: this.state.title,
          flag: this.state.flag,
          changeTitle: (value) => {
            this.setState({ title: value})
          }
        }}>
          <Child></Child>
        </GlobalContext.Provider>
    </>
  }
}
```

子组件：

```jsx
class Child extends React.Component {
  render() {
    return <>
        <GlobalContext.Consumer>
          {/* 这里是一个 JavaScript逻辑，用来以函数形参的方式接收父组件注入的上下文共享数据 */}
          {
            (value) => {
              return <>
                <div>{value.flag}-----{value.title}</div>
              	{/* 调用父组件传递来的修改状态方法来修改父组件的状态 */}
                <button onClick={() => { value.changeTitle('i am a title') }}>修改标题</button>
              </>

            }
          }
        </GlobalContext.Consumer>
    </>
  }
}
```

##### 默认值

`React.createContext()` 方法是可以设置默认值的：

> 注：`<Provider>` 和 `<Consumer>` 并不是规定必须成对出现的，可以只使用 `<Consumer>` 消费者去与 Context 进行交互。

```jsx
import React from 'react'

const GlobalContext = React.createContext({ task: 'check the default value' }) // 默认值

export default class App extends React.Component {
  render() {
    return <>
      {/* 消费者组件直接使用 Context 提供的默认值 */}
      <GlobalContext.Consumer>
        {
          value => {
            console.log(value)
            return <span>{value.task}</span>
          }
        }
      </GlobalContext.Consumer>
    </>
  }
}
```

作用：**只有当组件所处的树中没有匹配到 Provider 时，其 `defaultValue` 参数才会生效。否则，若外层有`<Provider>` 则会将默认值进行覆盖**。

> 注意：**将 `undefined` 传递给 Provider 的 value 时，消费组件的 `defaultValue` 不会生效。**

##### 嵌套 Provider

Provider 有以下特性：

- **一个 Provider 可以和多个 Consumer 消费组件有对应关系**

```jsx
import React from 'react'

const GlobalContext = React.createContext({ task: 'check the default value' })

export default class App extends React.Component {
  render() {
    return <>
      <GlobalContext.Provider value={{ task: 'hello world' }}>
        <Child></Child>
        <GlobalContext.Consumer>
          {
            value => {
              console.log(value) // { task: 'hello world' }
              return <span>{value.task}</span>
            }
          }
        </GlobalContext.Consumer>
      </GlobalContext.Provider>
    </>
  }
}

class Child extends React.Component {
  render() {
    return <>
      {/* 消费者组件直接使用 Context 提供的默认值 */}
      <GlobalContext.Consumer>
        {
          value => {
            console.log(value)
            return <span>{value.task}</span>
          }
        }
      </GlobalContext.Consumer>
    </>
  }
}
```

- **多个 Provider 也可以嵌套使用，里层的会覆盖外层的数据**

```jsx
import React from 'react'

const GlobalContext = React.createContext({ task: 'check the default value' })

export default class App extends React.Component {
  render() {
    return <>
      <GlobalContext.Provider value={{ task: 'hello world' }}>
        <GlobalContext.Provider value={{ task: 'i am root' }}>
          <GlobalContext.Consumer>
            {
              value => {
                console.log(value) // { task: 'i am root' }
                return <span>{value.task}</span>
              }
            }
          </GlobalContext.Consumer>
        </GlobalContext.Provider>
      </GlobalContext.Provider>
    </>
  }
}
```

##### contextType 挂载

React 组件提供了一个 `contextType` 的类成员属性

###### context 属性

**当组件内创建了 `createContext() ` 上下文空间时，可以将返回的上下文对象赋值给 `contextType` 成员**。

**React 会给当前子组件的 `context` 属性自动注入 Provider 数据，Consumer 消费子组件可通过 `this.context` 来直接访问到上下文空间内的共享数据**。

```jsx
import React from 'react'

const GlobalContext = React.createContext('default value')

export default class App extends React.Component {
  render() {
    return <>
      <GlobalContext.Provider value={{ title: 'hello world' }}>
        <Child></Child>
      </GlobalContext.Provider>
    </>
  }
}

class Child extends React.Component {
  // 方式一，会往当前组件的 context 属性注入最近的 Provider 数据
  static contextType = GlobalContext

  render() {
    return <>
      <GlobalContext.Consumer>
        {
          () => {
            console.log(this.context) // { title: 'hello world' }
            return <span>{this.context.title}</span>
          }
        }
      </GlobalContext.Consumer>
    </>
  }
}

// 方式二
// App.contextType = GlobalContext
```

## 插槽

React 中同样提供了 “插槽” 的概念，用于**让组件提前预留一个位置给外部使用，外部只需要填充可变的内容即可复用该组件的功能**。

### 语法

React 的插槽直接在组件的标签内填充可变内容：

```jsx
<NavBar>
	<div>第一个成员</div>
  <div>第二个成员</div>
	<div>第三个成员</div>
</NavBar>
```

`NarBar.jsx` 组件可**根据 `this.props.children` 属性去渲染插槽内填充的内容**。

#### props.children

React 提供了一个 **`props.children`** 属性，**该属性是一个数组，专门用于存储外部填充的所有标签容器 DOM 对象，一个数组成员代表一个DOM 容器**。

##### 渲染全部

如果**想要一次性渲染全部填充的内容，则直接输出 `this.props.children` 即可**。React 内部会**默认去遍历 `props.children` 这个数组进行渲染**。

```jsx
<div>
	{this.props.children}
  {/*
  		<div>第一个成员</div>
      <div>第二个成员</div>
      <div>第三个成员</div>
  */}
</div>
```

##### 具名插槽

`props.children` 属性是一个数组，**数组成员的排列顺序取决于填充内容的 DOM 容器的书写顺序**。

例如：

传入了以下内容：

```jsx
export default class App extends React.Component {
  state = {
    title: '猫眼电影'
  }

  setTitle = (value) => {
    this.setState({ title: value })
  }

  render() {
    return <>
    	<NavBar>
      	{/* props.children[0] */}
    		<div>
          <div>{this.state.title}</div>
          <button onClick={() => this.setTitle('天猫商城')}>修改标题</button>
        </div>
      
      	{/* props.children[1] */}
        <p>这是一个伤心的故事~</p>
      
      	{/* props.children[2] */}
        <p>你好</p>
    	</NavBar>
    </>
  }
}
```

那么 `props.chilren` 属性内装载的内容则是：**`[<div>第一个成员<div>,<div>第二个成员<div>,<div>第三个成员<div>]`**，则**直接根据数组索引来引用某个数组成员渲染到指定位置**。

`NavBar.jsx`：

```jsx
class NavBar extends React.Component {
  render() {
    return <>
    	<div>
      {this.props.children[0]}
      {this.props.children[2]}
      {this.props.children[1]}
      </div>
    </>
  }
}
```

#### 通信

使用插槽的两个意义：

- 为了更好的复用

- 一定程度上减少父子组件通信的繁琐代码

在 React 中，**不论是什么内容，只要是书写在某个组件范围内的标签、逻辑，就可以访问当前组件的所有内容，包括 `state` 状态、方法等**，同理，当父组件内有子组件定义了插槽并填充了内容后，**填充到子组件插槽内的标签内容直接可以访问访问父组件的 `state` 状态数据**。以此可以在一定程序上减少父子组件之间的通信操作。

子组件：

```jsx
class NavBar extends React.Component {
  render() {
    return <>
    	{this.props.children}
    </>
  }
}
```

父组件：

```jsx
import React from  'react'

export default class App extends React.Component {
  state = {
    title: '猫眼电影'
  }

  setTitle = (value) => {
    this.setState({ title: value })
  }

  render() {
    return <>
    	<NavBar>
    		<div>{this.state.title}</div>
      	<button onClick={() => this.setTitle('天猫商城')}>修改标题</button>
    	</NavBar>
    </>
  }
}
```

## 生命周期

在 React 中，**只有 class 类组件**提供了一系列的生命周期钩子函数，共分为`初始化`、`运行中`、`销毁` 3 个阶段，不同阶段有不同的钩子函数调用，且有不同的作用区分。

### 初始化阶段

初始化阶段：**组件准备获取状态数据并将状态数据渲染成真实 DOM 挂载到页面中**。根据行为分为以下几个钩子函数：

按照执行顺序分别是：**`componentWillMount (将要挂载)` > `render (正在渲染)` > `componentDidMount (挂载完毕)`**。

#### componentWillMount

作用：**当组件首次渲染，准备将状态数据渲染为真实 DOM 时触发**。该函数是 **`render()` 之前最后一次修改状态的机会**。相当于 Vue 的 `beforeCreate` 钩子。

> 注意：React 18 已弃用此函数，不建议使用；若坚持要使用，**取而代之的是 `UNSAFE_componentWillMount (不安全的)` 或者将初始化数据的操作放置在 `constructor()` 构造函数中**。
>
> > 原因：在 SSR 中，这个方法会被多次调用，从而重复触发很多遍，同时在这里绑定事件则会无法解绑，导致内存泄露，变得不够安全高效，从而逐步废弃。

特点：

- **用于在 `render()` 渲染之前，对 `state` 状态数据进行初始化操作**，例如读取本地的静态数据进行计算....

- 由于此时真实 DOM 树还未开始渲染，所以**并不能访问到 DOM 节点**
- **只会执行一次**

> 注意：`componentWillMount` 不能用于请求 ajax 异步请求。通常是**想要在首次渲染组件时对状态数据做最后一步修改时的操作**，可在此钩子中完成。

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: ''
  }

  componentWillMount() {
    // 首次渲染，在此处对 state 数据做最后一次修改
    this.state.name = 'huangkaijun'
    console.log('准备 render')
  }

  render() {
    console.log('正在 render')
    return <>
      <div id='main'>{this.state.name}</div>
      <button onClick={() => { this.setState({ name: '123' }) }}>update</button>
    </>
  }
}
```

#### render

作用：**当组件正在更新DOM 时触发**。相当于 Vue 的 `beforeUpdate` 更新循环钩子

特点：

- **不允许执行 `setState()` 修改状态，因为执行一次 `setState()` 会触发一次 `render()` 执行，从而导致栈溢出**

- **首次执行不能访问 真实 DOM，后续执行可以访问到真实 DOM**

  - > **第一次执行 render() 访问不到 DOM，因为此时 DOM 树还处于首次创建状态，而第二次执行后 DOM 树创建完毕了， 便可以访问到 真实DOM**

- **只能访问 `state` 状态 和 `props` 属性**

- **会执行多次**

- **唯一且必须定义的钩子函数，组件若没有定义 `render()` 则会失效报错**

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: ''
  }

  render() {
    console.log('正在 render')
    const div = document.createElement('div')
    /* 第一次执行 render() 访问不到 DOM，因为此时 DOM 树还处于首次创建状态，
    而第二次执行后 DOM 树创建完毕了， 便可以访问到 真实DOM */
    if(document.querySelector('#main')) {
      document.querySelector('#main').appendChild(div)
    }
    
    return <>
      <div id='main'>{this.state.name}</div>
      <button onClick={() => { this.setState({ name: '123' }) }}>update</button>
    </>
  }
}

```

#### componentDidMount

作用：**当组件首次成功 render 并渲染完成真实 DOM 之后触发**。相当于 Vue 的 `mounted` 更新完毕钩子

特点：

- **只会执行一次**
- **可以修改 DOM 节点**
- **用于请求 ajax 异步数据，对状态数据进行进一步更新**
- **可用于执行 `setInterval`、`addEventListener` 创建事件监听、调用订阅函数等操作...**

```jsx
import React from 'react'

export default class App extends React.Component {
  componentDidMount() {
    // 在此出获取 ajax 异步数据，订阅事件、定义 addEventListener 事件监听
    console.log('render 完毕')
  }

  render() {
    console.log('正在 render')
    return <>
      <div id='main'>{this.state.name}</div>
      <button onClick={() => { this.setState({ name: '123' }) }}>update</button>
    </>
  }
}
```

### 运行中阶段

初始化阶段：**首次渲染完真实 DOM 之后的组件更新状态数据与页面时产生的更新循环阶段**。

#### 更新循环阶段

根据行为分为以下几个钩子函数：

按照执行顺序分别是：**`componentWillUpdate (将要更新)` > `render (正在更新)` > `componentDidUpdate (更新完毕)`**。

##### componentWillUpdate

作用：**当组件的状态数据更新，将要渲染真实DOM时触发**。

> 缺点：更新器记录 DOM 状态，可能会做一些处理，与 `componentDidUpdate` 相隔时间太长的话，会导致状态不可信。

特点：

- **会执行多次**
- **不能访问到更新后的真实 DOM，只能访问到更新之前的旧 DOM 节点**
- **不能修改 props 属性和 state 状态，否则会引发死循环**

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: 'huangkaijun'
  }

  render() {
    console.log('正在 render')
    return <>
      {this.state.name}
      <button onClick={ () => this.setState({ name: 'hello world' }) }>change</button>
    </>
  }

  componentWillUpdate() {
    console.log('将要更新')
  }
}
```

##### render

作用于前者一致。

##### componentDidUpdate

作用：**当组件的状态数据、真实 DOM 更新完毕之后触发**。

> 注意：React 18 已弃用此函数，不建议使用；若坚持要使用，**取而代之的是 `UNSAFE_componentWillUpdate (不安全的)` **。
>

特点：

- **会执行多次**
- **能访问到更新之后的状态数据与真实 DOM 节点**
- **可以修改 DOM 节点**
- **不能更新 state 状态和 props 属性，否则会引发死循环**

###### 参数

`componentDidUpdate` 钩子接受以下 2 个形参：

- **`prevProps`：更新之前的旧 `props` 属性**
- **`prevState`：更新之前的旧 `state` 属性**

> 意义：**在 `componnetDidUpdate` 钩子中可以访问并修改 DOM 节点，但不能更新状态数据；可根据旧 state 数据去编写创建或修改与之依赖的 DOM 节点逻辑**。

例如有一个列表，是根据 state.list 的值进行渲染的，但不可重复创建这个列表 DOM 节点，所以可在此判断 state.list 是否有值，从而去选择构建渲染它。

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: 'huangkaijun'
  }

  componentDidMount() {
    console.log('挂载完毕')
    // 获取异步数据
    setTimeout(() => {
      this.setState({ name: 'axios send' })
      console.log('异步数据获取完毕')
    }, 3000)
  }

  render() {
    console.log('正在 render')
    return <>
      {this.state.name}
      <button onClick={ () => this.setState({ name: 'hello world' }) }>change</button>
    </>
  }

  componentWillUpdate() {
    console.log('将要更新')
  }

  componentDidUpdate(prevProps, prevState) {
    console.log('更新完毕', prevProps, prevState) // {} {name:'huangkaijun'}
    // 判断旧值是否能构建某个 DOM 节点，当 componentDidMount 中的异步数据获取完毕后，会再次执行这个钩子，从而判断出已经修改值便可以构建指定DOM节点了
    if(this.state.name === 'huangkaijun') {
      const div = document.createElement('div')
      document.body.appendChild(div)
    }
  }
}
```

注意：当 `componentDidMount` 钩子中或其他地方有获取异步数据的行为，执行了 `setState` 会照样触发 `componentWillUpdate` 和 `componentDidUpdate` 这 2 个更新钩子。

#### shouldComponentUpdate 是否更新

作用：**可以根据返回 `true/false` 来阻止组件的本次页面更新**。

返回值：

- **`true`：可以更新**
- **`false`：阻止更新**

特点：

- **只能访问到旧的 `props` 属性和 `state` 状态数据。**
- **在 `componentWillUpdate` 更新之前执行**

##### 参数

`shouldComponentUpdate` 提供了以下 2 个参数：

- **`nextProps`：更新后的 `props` 属性**
- **`nextState`：更新后的 `state` 状态**

通过**使用 `nextProps` 或 `nextState` 进行新值与旧值的对比，判断是否是重复更新，从而返回 `true/false` 是否阻止更新来调优性能**，非常适合用于子组件非常多的情况下。

##### 使用场景

###### 场景一

> 由于 React 中只要调用了 `setState()` 方法就会执行更新组件页面的操作，并调用相关的更新钩子，而**当如果更新的状态并没有发生任何改变，或者说是重复更新状态时，就会发生对 虚拟 DOM 进行无效的 Diff 算法对比这种无意义的性能损耗场景**，而**为了 React 应用更好的性能调优，React 提供了 `shouldComponentUpdate` 钩子询问我们此次是否值得更新**。

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: 'huangkaijun'
  }

  render() {
    console.log('正在 render')
    return <>
      {this.state.name}
      <button onClick={ () => this.setState({ name: 'hello world' }) }>change</button>
    </>
  }

  shouldComponentUpdate(nextProps, nextState) {
    // this.state 旧的 state 值
    // 如果此次更新的 state 状态与旧的 state 值一致，说明是重复更新，那么便阻止此次更新操作
    if(JSON.stringify(nextState) !== JSON.stringify(this.state)) {
      return false
    }

    return true
  }

  componentWillUpdate() {
    console.log('将要更新')
  }

  componentDidUpdate(prevProps, prevState) {
    console.log('更新完毕', prevProps, prevState)
  }
}
```

###### 场景二

> **在 React 应用中，当父组件的状态更新时，子组件也会随之更新，相应的更新生命周期钩子也都会被调用，从而造成一定的性能损耗，我们可以在此钩子中判断父组件的 `props` 是否更新了，如果没有更新，则组织子组件的更新**。

```jsx
class Child extends React.Component {
  shouldComponentUpdate(nextProps, nextState) {
    if(this.props.type === nextProps.type) {
      return false
    }
    return true
  }

  render() {
    console.log('render child')
    return <>
      {this.props.type}
    </>
  }
}

export default class App extends React.Component {
  state = {
    type: 1,
    list: [
      { label: '正在热映', value: 1 },
      { label: '即将上映', value: 2 }
    ]
  }
  render() {
    return <>
      <ul>
        {
          this.state.list.map(item =>
            <li key={item.value} data-current={item.value} onClick={(e) => this.setState({ type: e.target.dataset['current'] })}>{item.label}</li>
          )
        }
      </ul>
      <Child type={this.state.type}></Child>
    </>
  }
}
```

#### 监测父组件状态更新

React **根据子组件与父组件之间的联系提供了针对性的钩子函数**，如下：

##### componentWillReceiveProps

作用：**作用于子组件中，当父组件传递过来的 `props` 属性更新时触发**。 可用于监测父组件传递来的 `props` 的更新并做出一定的处理。

> 注意：React 18 已弃用此函数，不建议使用；若坚持要使用，**取而代之的是 `UNSAFE_componentWillReceiveProps (不安全的)` **。
>
> > 原因：外部组件多次频繁更新传入多次不同的 `props`，会导致不必要的异步请求。

```jsx
class Child extends React.Component {
  componentWillReceiveProps(nextProps) {
    // this.props 访问旧值
    // nextProps 新值
  }
  
  render() {}
}
```

特点：

- **钩子中访问的是旧的 props 值，可通过接受 `nextProps` 参数获取新值，进行 `props` 属性的新旧值对比，并做出处理**
- **执行优先级大于 `shouldComponentUpdate ` > `componentWillUpdate` `> render()`，当父组件状态更新时，它是最先执行的，优先获取到 `props` 新值**

##### 示例

当父组件更新的 `props`  值，子组件调用不同的接口。

父组件：

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    type: 1,
    list: [
      { label: '正在热映', value: 1 },
      { label: '即将上映', value: 2 }
    ]
  }
  render() {
    return <>
      <ul>
        {
          this.state.list.map(item =>
            <li key={item.value} data-current={item.value} onClick={(e) => this.setState({ type: e.target.dataset['current'] })}>{item.label}</li>
          )
        }
      </ul>
      <Child type={this.state.type}></Child>
    </>
  }
}
```

子组件：

```jsx
class Child extends React.Component {
  // 当父组件的 props 更新时触发
  componentWillReceiveProps(nextProps) {
    // this.props 旧值
    console.log(this.props, nextProps) // 旧值：{type: '1'}  新值：{type: '2'}
    if(nextProps.type == 1) {
      console.log('请求正在热映数据')
    } else {
      console.log('请求即将上映数据')
    }
  }

  // 当父组件更新时，子组件也会随着更新，判断传递的 props 是否一样，如果一样则阻止子组件更新，避免没必要的性能损耗
  shouldComponentUpdate(nextProps, nextState) {
    if(this.props.type === nextProps.type) {
      return false
    }
    return true
  }

  render() {
    console.log('render child')
    return <>
      {this.props.type}
    </>
  }
}
```

### 销毁阶段

#### componentWillUnmount

作用：**当组件即将销毁时触发**。

场景：**用于销毁组件时解除该组件定义的事件监听器、定时器等任务。**

```jsx
import React from 'react'


class Child extends React.Component {
  state = {
    timer: null
  }

  componentDidMount() {
    this.state.timer = setInterval(() => {
      console.log('timer')
    }, 1000)
  }

  render() {
    return <span>this is a child component</span>
  }

  // 组件即将销毁时触发，清楚定时器、事件监听器等任务...
  componentWillUnmount() {
    console.log(this.state)
    console.log('组件即将销毁了...')
    clearInterval(this.state.timer)
  }
}

export default class App extends React.Component {
  state = {
    show: true
  }

  render() {
    return <>
      <button onClick={() => this.setState({ show: !this.state.show })}>show/hide</button>
      {this.state.show && <Child></Child>}
    </>
  }
}
```

### getDerivedStateFromProps

作用：**当组件更新状态或父组件传递新的 `props` 时触发**。**用于当组件准备更新页面之前做最后一次修改**。有点类似于 Vue 的 `computed` 计算属性

> 描述：这是 React 新推出的一个生命周期钩子函数。
>
> - **在初始化将要挂载时，可代替旧的、不安全的 `UNSAFE_componentWillMount()` 钩子**
> - **在父组件传递 props 时，可代替 `componentWillReviceProps` 钩子**

特点：

- **类成员，必须使用 `static` 定义**
- **首次渲染会执行一次，每次状态更新都会执行多次**
- **无法访问 this**
- **定义了 `getDerivedStateFromProps` 的钩子，必须定义 state 状态，否则会报错，因为它的唯一左右就是用于修改 state**
- **返回一个对象，代表更新并覆盖当前的 state 状态、返回 null 表示不需要更新 state**

#### 参数

`getDerivedStateFromProps` 钩子接受以下 2 个参数：

- **`nextProps`：更新后的 `props` 属性**
- **`nextState`：更新后的 `state` 状态**

可在此钩子中，**通过以上这 2 个参数对将要更新的 `props` 属性 和 `state` 状态做页面更新之前的最后一次处理**。

#### 语法

```jsx
class App extends React.Component {
  state = {
  	name: ''  
  }
  
  static getDerivedStateFromProps(nextProps, nextState) {
    // 无法访问 this
    // nextProps: 新传递的 props
    // nextState: 更新后的 state
    // 必须返回一个对象，用于在渲染之前对 state 状态做最后一次修改
    return {
      name: ''
    }
  }
  
  render() {}
}
```

#### 示例

> 例如：在每次修改名称时，都会经过 `getDerivedStateFromProps` 过滤一遍，并将 `this.state.name` 首字母大写

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: 'jack'
  }

  // 首次渲染、每次更新都会执行，返回的 {} 对象会覆盖 this.state 的状态数据
  static getDerivedStateFromProps(nextProps, nextState) {
    console.log(this) // undefined
    console.log('getDerivedStateFromProps')
    return {
      name: nextState.name.substring(0,1).toUpperCase() + nextState.name.substring(1)
    }
  }

  render() {
    return <>
      {this.state.name}
      <button onClick={() => this.setState({ name: 'switch' })}>change</button>
    </>
  }
}
```

### getSnapshotBeforeUpdate

> **componentWillUpdate 有一个缺点：它与 componentDidUpdate 钩子中间隔了个 render 钩子；在这个过程中，是不知道会有什么意外发生的；如果在componentWillUpdate 中记录了旧 DOM 状态，但在渲染过程中发出了异步请求，或者修改了 DOM 等其他操作，那么在 componentWillUpdate 中记录的旧 DOM 状态就不准确了。**
>
> 为此，**React 推出了 `getSnapshotBeforeUpdate`，用于替代 `componentWillUpdate` 钩子**。

作用：**当组件更新时，在 render 之后，在 DOM 渲染之前 执行，此时真实DOM 还没有渲染，确保渲染真实 DOM 的这一瞬间没有其他意外干扰，在 getSnapshotBeforeUpdate 中获取旧 DOM 状态，并向下传递给 componentDidUpdate 钩子函数，由它来进行新旧 DOM 节点的一些额外逻辑**。

从名称上来看，相当于在 `render` 和 `componentDidUpdate` 之间拍了一张快照，用于保存最新 DOM 的值。

#### 特点

- **执行顺序： `render 正在渲染 ` > `getSnapshotBeforeUpdate 拍快照记录` > `componentDidUpdate 更新完毕`**
- **会执行多次，包括初始化首次渲染也会执行一次** 
- **不能和 `componentWillUpdate` 一起定义，需要和 `componentDidUpdate` 一起配合使用，否则报错**

#### 语法

注意：**必须返回一个值，这个值会作为 `componentDidUpdate` 的第三个形参传入**，用于

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    name: 'jack'
  }

  render() {
    return <>
      {this.state.name}
      <button onClick={() => this.setState({ name: 'switch' })}>change</button>
    </>
  }
  
  getSnapshotBeforeUpdate() {
    // 这里访问的仍然是旧 DOM 节点，此时更新后的虚拟 DOM 还未渲染为真实 DOM。
  }
  
  componentDidUpdate(prevState, prevState, value) {
    // prevProps: 旧 props 值
    // prevState：旧 state 值
    // value： 由 getSnapshotBeforeUpdate() 返回的值
  }

}
```

#### 示例

场景：有一个邮箱列表，当来邮件时一般都会置顶显示，将旧邮件顶下去，而为了保持用户始终看到的都是当前邮件，不随着新邮件的进入而滑动到其他位置，可以使用 `getSnapshotBeforeUpdate` 记录下异步更新后的虚拟 DOM 容器长度，在 `componentDidUpdate` 中进行根据这个旧值处理真实 DOM 渲染后的位置。

```jsx
import React from 'react'

export default class App extends React.Component {
  state = {
    list: [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]
  }

  box = React.createRef()

  render() {
    return <>
      <button onClick={() => this.setState({ list: [...[21,22,23,24,25,26,27,28,29,30], ...this.state.list] })}>来邮件</button>

      <ul ref={this.box} className='mail' style={{ height: '300px', background: '#eee', marginTop: '16px', overflow: 'scroll' }}>
        {
          this.state.list.map(item => <li key={item}>{item}</li>)
        }
      </ul>
    </>
  }

  getSnapshotBeforeUpdate() {
    // render 之后，此时真实DOM 还没有渲染，确保渲染真实 DOM 的这一瞬间没有其他意外干扰，在 getSnapshotBeforeUpdate 中获取旧 DOM 状态，并向下传递给 componentDidUpdate 钩子函数，由它来进行新旧 DOM 节点的处理
    return this.box.current.scrollHeight
  }

  componentDidUpdate(prevProps, prevState, value) {
    console.log(prevProps, prevState, value)
    // value: getSnapshotBeforeUpdate 记录下的旧 DOM 状态，用来处理一下新旧 DOM 节点之间的逻辑
    this.box.current.scrollTop += this.box.current.scrollHeight - value
  }
}
```

## PureComponent 类

在 React 应用中，为了性能调优，提供了 `shouldComponentUpdate` 钩子来手动判断一个组件是否需要更新。而 React 内部却提供了默认实现了这个操作的类组件 React.PureComponent，可用于一定场景下的性能优化。

描述：`React.PureComponent` 是一个组件基类，作用与 `React.Component` 一致，用于创建一个组件类。

特点：

**`React.PureComponent`创建的子组件在父组件更新时，内部会自动帮助我们比较新旧 `props` 和 `state`；若新旧值一致，没有发生变化，则会自动阻止更新，不需要我们额外定义 `shouldComponentUpdate` 钩子，内部默认实现了 `shallowEqual` 钩子去对比**。

但需要注意：**如果该子组件的状态变化次数比较多，那么便不适合使用 `PureComponent` 创建**，因为它内部所使用的 `shallowEqual` 也需要花时间。

```jsx
import React, { Component, PureComponent } from 'react'

// PureComponent: 内部会自动比较父组件传递的 props 和 state 是否是重复更新，若一致则自动阻止子组价随着更新
class Child extends PureComponent {
  render() {
    console.log('render')
    return <>
      {this.props.name}
    </>
  }
}

export default class App extends Component {
  state = {
    name: 'jack'
  }

  render() {
    return (
      <>
        <div>App</div>
        <button onClick={() => this.setState({ name: 'Jack' })}>set</button>
        <Child {...this.state}></Child>
      </>
    )
  }
}
```

## 函数式编程

### 函数式组件

在 React v16.8 之间，函数式组件只是用于创建一个无状态组件，即只能用于单纯的展示动作，没有任何的私有、公用状态。

而随着 React 应用越来越庞大，采用面向对象思想的类组件写法开始逐步显露出它的弊端：

- 高阶组件为了复用，导致代码层级越来越复杂
- class 不能很好的压缩，并且会使热重载出现不稳定的情况
- 有时候难以理解 this 的工作方式
- 类组件的生命周期较多，成本较高
- 随着应用后续发展，若一开始设计的是 Function 函数式的无状态组件，后因为需要状态，又想变成 Class 类组件，组件转型的成本高

说白了，就是面向对象思想的 Class 类组件写法容易固化，关联性较强不易拆解复用，在很多场景下 Function 函数式组件的表现更为优良；于是，**React 16.8 便推出了 Hooks 用于支持 Function 函数式组件拥有自己的状态，之后，React 应用大部分都是面向过程的函数式组件写法了**。

函数式组件适合创建一个**单功能组件**，便于拆解、封装复用。

```jsx
function App() {
  return (
  	<div class="main">app</div>
  )
}

export default App
```

注意点：

- **函数式组件并没有 this ，所以不能访问 `this.setState()` 去更新状态，需使用 hook**

### Hooks

Hooks 是 React 16.8 的新增特性，是现版本 React 中的一大重点，它可以让你在不使用 Class 类组件的情况下使用 `state` 以及其他的特性。

从概念上讲，React 组件一直更像是函数，而 Hook 更是将函数式进行到底，同时也没有牺牲 React 的精神原则。

**Hook 是一些可以让你在函数组件里“钩入” React state 及生命周期等特性的函数**。Hook 不依赖在 class 组件中使用 —— 这使得你不使用 class 也能使用 React。

特性：

- **可选的**
- 渐进式的，**完全向后兼容**
- **复用性更强，可以将任何共享逻辑提取出来单独自定义为一个 hook 给其他 React 组件引入使用**
- Hook 在 class 内部是**不**起作用的

目前主要提供了以下 hook 钩子函数：

#### useState 状态

作用：**用于在函数式组件中声明并记录一个 state 状态**。可以声明任意多个 `useState()`。

语法：

```jsx
import React, { useState } from 'react'

function App (){
  const [name, setName] = useState(defaultValue)
  
  return <span>{name}</span>
}
```

注意：**一般来说，在函数退出后变量就会“消失”，但 state 中的变量会被 React 保留，用于保证重新更新函数组件时状态不被丢失。**

##### 默认值

```jsx
const [name, setName] = useState(defaultValue)
```

- **`defaultValue`：`name` 状态变量的初始化值**

##### 解构

`useState()` 会返回一个**数组**，分别是：

- **`state` 状态值，会记录到 React 应用内部**
- **一个可以用于更新这个 state 状态的函数，可以在任何地方调用它来更新状态，同时，函数式组件会随着 useState 提供的更新方法而重新渲染。**
  - **接收的参数是要修改的状态值**
  - 注意：**每调用一次 `setXxx` 更新方法，都会使函数式组件重新渲染执行一次。**

我们可以通过数组结构的语法，解构出这 2 个成员并自定义我们想要的状态变量、方法名称：

```jsx
import React, { useState } from 'react'

export default function App() {
  const obj = useState('huangkaijun')
  console.log(obj) // ['huangkaijun', ƒ()]

  // 解构，自定义名称：
  const [name, setName] = obj

  const handleSetName = (v) => {
    // 传入要更新的值
    setName(v) // 重新执行一次 App() 函数，然后覆盖旧值。
  }

  return <div>
  	<span>{name}</span>
  	<button onClick={() => handleSetName('HuangKaiJun')}>set</button>
  </div>
}
```

执行原理：**每次执行 `useState()` 都会往 React 应用内部添加一个 `state` 状态，之后当每次执行 `setXxx` 更新方法之后，都会执行一次 `App()` 组件构造函数来重新渲染组件页面，但由于事先已经保存了上一次的 state 状态，所以更新后会对函数式组件的 state 状态进行覆盖。**

##### 更新数组、对象

因遵循**数据不可变**原则，**尽可能的不对源数据做改动，而是先拷贝一份副本在副本中进行改动，最后通过 `setXxx`函数 更新到源数据**，以此间接更新状态。

```jsx
import React, { useState } from 'react'

export default function App() {
  const [arr, setArr] = useState([1,2,3])
  console.log(arr) // [[1,2,3], ƒ()]

  const handleSetArr = (v) => {
    // 通过拷贝副本来进行赋值
    const newList = [...arr]
    newList = [...newList, ...v]
    setArr(newList)
  }

  return <button onClick={() => handleSetArr([4,5,6])}>set</button>
}
```

#### useEffect 生命周期

由于 React 的函数式组件中并没有生命周期一说，而当我们需要类似功能的时候，就需要 `useEffect()` 这个 hook 函数来进行模拟。

#### useCallback 记录函数

​	在 React 提供的 Hooks 中，**`useState()` 默认会记录下当前组件的状态，在每次更新状态，导致重新调用构造函数，更新函数组件时，都可以拿到最新的状态，而不是像其他普通变量一样重新声明赋值**。

​	但是这个记录行为仅仅针对于状态，**在函数式组件中定义的方法却是不会缓存的，这也就意味着每次更新函数组件时，方法都会重新被声明一次**，比较消耗性能；所以 React 针对组件函数内创建的方法提供了 `useCallback()` 这个 Hooks，希望通过**该 Hooks 去缓存函数组件中的某些方法，减少他们的重新声明次数**，以此提高 React 组件的性能优化。

- 作用：**包裹一个回调函数，返回并缓存该回调函数，在下次更新组件时，根据传入的参数决定是否重新声明，以此提高 React 应用性能。**

##### 语法

```jsx
import React, { useCallback } from 'react'

function App() {
  const handleClick = useCallback(callback,[]?)
}
```

##### 参数

`useCallback(callback, state)` 此钩子函数，接收以下 2 个参数，根据不同的参数 `useCallback()` 会有不同的行为：

- `callback`：**要缓存的函数体，会返回给外部执行调用**
- `state`：**函数体中可能依赖的状态变量，接受一个数组**
  - **不传入**：无意义，普通方法，**每次都会重新声明创建，拿到最新的状态**
  - **[] 空数组：第一次创建之后会将函数体与函数内部引用的状态缓存记录下来，之后每次调用拿到的都是第一次创建之后缓存下来的状态值。**
  - **`[name]`：表示该方法体内有一个 `name` 状态依赖，第一次创建之后会将函数体与函数内部引用的状态缓存记录下来，之后每次当 name 状态值改变导致更新组件时都会重新声明该方法，并拿到最新的 name 状态值。**

```jsx
import React, { useState, useCallback } from 'react'

function App() {
  const handleClick = useCallback(() => {
    // 普通方法，每次 App() 函数调用更新组件时，都会重新声明，无意义
    /* 等价于 const handleClick = () => {} */
  })
  
  const [list, setList] = useState([])
  const setInitValue = useCallback(() => {
    list = [...[1,2,3]]
    // 该函数体和其中的 list 状态会被缓存下来，每次调用 updateName() 方法，拿到的 list 一直都是缓存下来的值 [[...1,2,3]]
  }, [])
  
  const updateList = useCallback(() => {
    // 该函数体内部存在 list 状态依赖，当 list 状态值更新，导致每次 App() 更新组件会重新声明并执行 updateList 方法，拿到最新的 list 状态值
    let newList = [...list]
    newList = [...newList, [4,5,6]]
    setList(list)
  }, [list])
}
```

##### 示例

```jsx
import React, { useState, useCallback } from 'react'

export default function App() {
  const [list, setList] = useState([])

  // 每次更新组件都会重新声明 scroll 函数
  const scroll = useCallback(() => {
    console.log('scroll is created')
    window.scrollTo({ top: 100 , behavior: 'smooth'})
  })

  // 第一次创建之后会将函数体与函数内部引用的状态缓存记录下来，之后调用 getInitValue 函数内拿到的都是第一次创建之后缓存下来的状态值
  const getInitValue = useCallback(() => {
    // list: 拿到的一直都是初始化值 []
    console.log('getInitValue is created')
    setList(list)
  }, [])

  // 第一次创建之后会将函数体与函数内部引用的状态缓存记录下来，之后每次当 list 状态值改变导致更新组件时都会重新声明 updateList 方法，并拿到最新的 list 状态值
  const updateList = useCallback(() => {
    console.log('updateList is created')
    let newList = [...list]
    newList = [...newList, ...[4,5,6]]
    setList(newList)
  }, [list])

  return <div style={{height: '1000px'}}>
    <ul>
      {
        list.map(item => <li key={item}>{item}</li>)
      }
    </ul>
    <button onClick={scroll}>scroll</button>
    <button onClick={getInitValue}>getInitValue</button>
    <button onClick={updateList}>updateList</button>
  </div>
}
```

#### useRef ref引用

作用：**创建一个 Ref 引用，需传入一个 null 作为初始值**。等价于 `React.createRef()`。

##### 语法

```jsx
import React, { useState, useRef, useCallback } from 'react'

export default function App(){

  const inputRef = useRef(null)

  return <>
    <input type="text" ref={inputRef} />
  </>
}
```

##### 示例

```jsx
import React, { useState, useRef, useCallback } from 'react'

export default function App(){

  const inputRef = useRef(null)
  const [value, setValue] = useState('')

  const getInputValue = useCallback(() => {
    console.log(inputRef) // {current: input}
    console.log(inputRef.current.value)
  }, [])

  return <>
    {value}
    <input type="text" ref={inputRef} value={value} onChange={(e) => setValue(e.target.value)} />
    <button onClick={getInputValue}>getInputValue</button>
  </>
}
```

#### 自定义 Hook

React 支持我们在 React 项目中自定义若干个 Hook 函数给其他组件共享复用。**自定义 Hook 是 React 函数式编程中一个很重要的复用特性**，它**可以将我们在多个组件中共享的逻辑代码提取出为一个 Hook 函数，再由组件自己去按需引入使用**，以此大大提升代码可读性，组件复用性。

特点：

- **必须以 `use`为前缀命名 Hook 函数。**

  这个是必须遵守的约定，否则 React 无法判断出这个函数是否包含对其内部 Hook (useState，useCallback...) 等的调用，React 便无法自动检查你的 hook 函数是否违反了 **Hook 规则**

- 通过将部分状态逻辑抽离、解耦合，**也使得组件内的的代码更加清晰简洁**

##### 调用规则

- **只能在函数体最外层调用 Hook 函数，不要在循环、条件判断或者子函数中调用 `use` Hook 函数。否则会报错。**
- **只能在 React 的函数组件中调用 Hook。不要在其他 JavaScript 函数中调用。（还有一个地方可以调用 Hook —— 就是自定义的 Hook 中）**

> **若违反以上 Hook 调用规则，会被 React 视为普通 JavaScript 函数，会报语法错误，提示 JavaScript 函数名需要首字母大写。**

```jsx
import React, { useCallback, useEffect, useState } from 'react'

// 普通 JavaScript 函数
async function getData() {
  const res = await fetch('http://localhost:3001/data', {  method: 'get' })
  return res.json()
}

// 自定义 hook
function useSetFirstValueToUpperCase(item) {
  return item.substring(0,1).toUpperCase() + item.substring(1)
}

export function Uls() {
  const [list, setList] = useState([])

  const getDataHandle = useCallback(() => {
    getData().then(res => {
      let newList = [...list]
      newList = [...newList, ...res]
      setList(newList)
    })
  }, [list])


  useEffect(() => {
    getDataHandle()
  }, [])

  return (
    <ul>
      {
        list.map(item => <li key={item.value}>{item.label}</li>)
      }
    </ul>
  )
}

export function NavBar(props) {
  // 使用共享 Hook
  const name = useSetFirstValueToUpperCase(props.name)
  return <>
    <header>
      {name}
    </header>
    <Uls></Uls>
  </>
}

export default function App() {
  // 使用共享 Hook
  const name = useSetFirstValueToUpperCase('huangkaijun')

  return <>
    {name}
    <NavBar name={name}></NavBar>
  </>
}
```

## ReactRouter 路由

路由是根据不同的 url 展示不同的组件内容或页面。

React 针对路由推出了一个解决方案 `react-router`，可用于解决 React Components 与 URL 之间的同步映射关系。

安装：

```shell
npm install react-router-dom
```

ReactRouter 库包含三个包：`react-router`、`react-router-dom` 和 `react-router-native`。其中：

- **核心包： `react-router`**
- **Web引用：`react-router-dom`**
- **React Native 移动应用：`react-router-native`**

`react-router-dom` 库通过提供组件的形式来为 Web 应用创建 router 路由机制，主要提供了如下组件：

### Router 路由器组件

ReactRouter 提供了 2 种路由组件：`BrowserRouter`  和 `HashRouter`。

> **`BrowserRouter` 和 `HashRouter` 都会创建一个 history 对象，它记录了当前的位置 （history.location），还记录了堆栈中以前的位置，在当前位置发生变化时，页面会被重新渲染。区别在于：`BrowserRouter` 用于服务器处理路由请求，`HashRouter` 用于客户端处理路由请求。**

#### BrowserRouter

作用：**采用 H5 提供的 History API  来保持Web 应用的页面与 URL 同步。** 【**history 模式**】

Url 示例：

```
http://example.com/about
```

**`history` 模式会发送不同的 URL 地址给服务器，并针对不同 URL 地址返回不同的 html 页面，由服务器进行处理，如果发送了不存在的页面刷新则会404**。

- 引入并使用：

```jsx
import React form 'react'
import ReactDOM from 'react-dom'
import App from './App'
import { BrowserRouter as Router } from 'react-router-dom'

ReactDOM.render(
  <Router>
  	<App></App>
  </Router>
  ,document.getElementById('root'))
```

**使用引入的 `Browser` 组件包裹 `App` 组件，可以为 App 组件内的所有应用具备创建 History 路由功能**。

##### basename 基路径

作用：**设置当前 Router 下的所有路由的 base 基路径。它会自动在所有 `<Route>` 、`<Link>` 下添加 `basename` 作为基础路径前缀。**

> 注意：最后不能有尾部斜杠。

```jsx
<BrowserRouter basename="/calendar"/>
<Link to="/today"/> // 渲染为： <a href="/calendar/today">
```

#### HashRouter

作用：**采用浏览器 URL 的哈希部分 `window.location.hash` 来保持Web 应用的页面与 URL 同步。**【**hash 模式**】

```
http://example.com/#/about
```

**服务器只会拿到 `http://example.com` 这一段，并返回唯一的html页面交由浏览器去处理，在浏览器中针对 url 中后面的 `/#/about` 渲染出对应的组件页面。**

所以你在任意的路由进行页面的**刷新**都不会是 404。

- 引入并使用：

```jsx
import React form 'react'
import ReactDOM from 'react-dom'
import App from './App'
import { HashRouter as Router } from 'react-router-dom'

ReactDOM.render(
  <Router>
  	<App></App>
  </Router>
  ,document.getElementById('root')
)
```

**使用引入的 `Browser` 组件包裹 `App` 组件，可以为 App 组件内的所有应用具备创建 location.hash 路由识别跳转功能**。

> **`HashRouter` 会自动为在浏览器上运行的 Web 应用的 url 尾部追加 `/#/` hash 字符，并自动检测和监听 url hash 哈希值的变化并渲染对应的组件页面**。

##### basename 基路径

作用：**设置当前 Router 下的所有路由的 base 基路径。它会自动在所有 `<Route>` 、`<Link>` 下添加 `basename` 作为基础路径前缀。**

> 注意：最后不能有尾部斜杠。

```jsx
<HashRouter basename="/calendar"/>
<Link to="/today"/> // 渲染为： <a href="#/calendar/today">
```

##### hashType hash 类型

作用：设置 `window.location.hash` 使用的 `hash` 类型。有如下几种：

- **`slash`：`#`后面有斜杠 `/`**。如：#/subshine 【默认】
- **`noslash`：`#` 后面没有斜杠**。如 #subshine
- **`hashbang`**：Google 风格的 “ajax crawlable”，例如 #!/ 和 **#!/sunshine/lollipops**

### Route 路由匹配组件

如果说 **`Router` 是为页面添加了一套 history 路由管理对象以及相关的跳转导航机制**，那么其内部的 **`Route` 则是独立的单个路由对象，用于定义某个路由与组件的对应关系**。

可以说 `<Router>` 组件是 React Router 中最重要的组件了，**如果当前的 url 位置与路由的路径匹配的话，就会渲染对应的 UI 组件**。

#### 基本使用

注：**`Route` 组价必须放在 `Router` 组件下定义才会生效**。

```jsx
import React from 'react'
import ReactDOM  from 'react-dom'
import { HashRouter as Router, Route } from 'react-router-dom'
import App from './App'
import Home from './Home'

ReactDOM.render(
	<Router>
    <Route path="/home">
    	<Home></Home>
    </Route>
    
  	<App/>
  </Router>,
  document.getElementById('root')
)
```

> **Route 组件标签内用于存放 url 匹配时要渲染的 UI 视图，可以是 HTML 或 React 组件**。

**`<Route>` 组件不会作为一个真实视图进行渲染，而是仅执行组件内部的逻辑，即当页面 url 的位置与 `<Route>` 定义的 `path` 路径属性相同值时，则渲染这个 Route 组件下的 UI 视图，并隐藏其他 Route 的 UI 视图**。

#### path 路径

作用：**用于定义当前 Route 与之匹配的 url 路径，匹配一致则渲染 Route 内的 UI 视图组件**。

```jsx
<!-- 当 URL 为 / 时，匹配并渲染 Home 组件 -->
<Route path="/"> 
  <Home></Home> 
</Route>

<!-- 当 URL 为 /came 时，匹配并渲染 Came 组件 -->
<Route path="/came"> 
  <Came></Came> 
</Route>
```

##### 任意路径

注意：**当一个< Route > 没有path属性时它对任何路径都会匹配成功。**适用于写到最后**适配 `404` 页面组件**。

```jsx
<!-- 相当于 * ，匹配任意路径 -->
<Route> 
  <NotFound></NotFound> 
</Route>
```

##### 动态路径

由于 `<Route>` 是一个组件，所以可通过以 JSX 的形式动态赋值 `path`：

```jsx
const url = 'dash'

<!-- 当 URL 为 /came 时，匹配并渲染 Came 组件 -->
<Route path={`/${url}/home`}> 
  <Came></Came> 
</Route>
```

#### component 视图

Route 路由定义UI 视图有 2 种方式：

- **直接传入 `<Route>` 组件内：可以写任意组件、HTML 内容**

```jsx
<!-- 当 URL 为 /home 时，匹配并渲染 Home 组件 -->
<Route path="/home"> 
  <Home></Home> 
</Route>

<!-- 当 URL 为 /home 时，匹配并渲染 <p>Home</p> -->
<Route path="/home"> 
  <p>Home</p>
</Route>
```

- **传入 `component` 属性：只能传入组件，不可写 HTML 内容**

作用：**接收一个视图组件，用于传入与 `path` 属性路径相匹配时渲染的 UI 视图组件，与直接写在 `<Route>` 组件内是一个道理**。

```jsx
<!-- 当 URL 为 /home 时，匹配并渲染 Home 组件 -->
<Route path="/home" component={Home}></Route>
```

#### sensitive 区分大小写

**默认情况下，`<Route>` 的 `path` 属性是不区分大小写的**，可以添加 `sensitive` 属性来加以限制。

```jsx
<Route path="/Home" component={Home}></Route>
<!-- 这是两个完全不同的 route 路由 -->
<Route path="/home" component={Home}></Route>
```



#### 逻辑分离

当一个项目中的路由过多时，如果将全部路由组件的定义都存放在 App.jsx 中会导致代码冗余，所以最好的做法是**将路由组件部分从 App.js 中分离出来，单独为一个 `router.jsx` 路由管理文件，再引入到 App.jsx 应用中**。

`router.jsx`：

```jsx
import { HashRouter as Router, Route } from 'react-router-dom'
import Films from '../views/Films'
import Cinemas from '../views/Cinemas'
import Center from '../views/Center'

function Routers() {
  return (
    <Router>
      <Route>
        App 首页
      </Route>
      <Route path="/films" component={Films}></Route>
      <Route path="/center" component={Center}></Route>
      <Route path="/cinemas" component={Cinemas}></Route>
    </Router>
  )
}

export default Routers
```

`index.js`：

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import Routers from './router'

const root = ReactDOM.render(
	<React.StrictMode>
    <Routers>
      <App />
    </Routers>
  </React.StrictMode>  
	,document.getElementById('root'));
```

### Switch 路由分组组件

当 React 应用定义了多个路由组件时，**根据自上而下定义的顺序去模糊匹配，所有匹配到的路由都会被渲染**。

例如：`/` 和 `/production` 是两个路由，但都会被 ReactRouter 匹配到并渲染 UI 视图，所以为了**让 Router 每一次只能匹配到一个路由**，可以通过**引入 `<Switch>` 组件进行包裹**，表示**只有第一个与当前 URL 匹配到的子 `<Route>` 才会被渲染**。

> **Switch 表示岔路，它将分组并迭代其所有子< Route >元素，并仅渲染与当前路径完全匹配的第一个子元素，之后便立即退出，不再继续向下匹配**。
>
> > 对于多个path匹配相同的路径、动画路由之间的转换、没有路径匹配时的识别（这样你就可以渲染“404”组件）是有很大帮助的。

```jsx
import { HashRouter as Router, Route, Redirect, Switch } from 'react-router-dom'
import Films from '../views/Films'
import Cinemas from '../views/Cinemas'
import Center from '../views/Center'
import NotFound from '../views/404_NotFound'

function Routers() {
  return (
    <Router>
        <Switch>
          <Route path="/">App</Route>
          <Route path="/films" component={Films}></Route>
          <Route path="/center" component={Center}></Route>
          <Route path="/cinemas" component={Cinemas}></Route>
          <Route component={NotFound}></Route>
        </Switch>
    </Router>
  )
}

export default Routers

```

#### 小结

​	**可以把 `<Route>` 看做是一个个子组件，`<Route>` 子组件内部会执行相关的路由匹配逻辑，如检测当前 url、传入history、 match 匹配对象、跳转路由等等逻辑，而 `<Route>` 组件内则是最终渲染的 UI 视图；路由匹配过程中，会读取 `Route` 的 `path` 属性是否一致，如果不匹配则跳出继续匹配下一个，并隐藏该组件内的 UI 视图，直到最终匹配到正确的路由并展示渲染其内部定义的 UI 视图**。

#### exact 精准匹配

在上面的 Switch 实例中，虽然不会出现 `/` 同时匹配并渲染出 `/films` 、`/center`等其他带有 `/ `的路由，但反过来如果输入 `/films` 还是会被前面定义的 `/` 匹配并拦截到，这时候还需要**为`/` 这个 Route 路由组件添加 `exact` 属性**，表示为**精准匹配**。

描述：**Switch 的作用仅仅是为了防止模糊匹配路由时，同时匹配到多个路由并渲染，而单独对某个路由精准匹配需要使用 `exact` 属性**；这样，**当输入 `/` 仅匹配到 `/` 路由，`/films` 仅匹配到 `/films` 路由，而不会被前面 `/` 拦截到**。

```jsx
import { HashRouter as Router, Route, Redirect, Switch } from 'react-router-dom'
import Films from '../views/Films'
import Cinemas from '../views/Cinemas'
import Center from '../views/Center'

function Routers() {
  return (
    <Router>
       <Route path="/" exact>首页</Route>
       <Route path="/films" component={Films}></Route>
       <Route path="/center" component={Center}></Route>
       <Route path="/cinemas" component={Cinemas}></Route>
    </Router>
  )
}

export default Routers
```

注意：**`exact` 属性需要配合 `<Switch>`组件一起使用。**

### 嵌套路由

ReactRouter 规定，如果想实现 **Layout 布局形式的嵌套路由**，那么需要**在父路由组件内按照上面相同的方式定义子路由**。

例如：`/films/nowplaying`：

`router.jsx`：

> 注意：**嵌套路由的父路由不得使用 `exact` 精准匹配，否则不会检测并匹配到子路由**。

```jsx
import { HashRouter as Router, Route, Redirect, Switch } from 'react-router-dom'
import Films from '../views/Films'

function Routers() {
  return (
    <Router>
        <Switch>
          <Route path="/films" component={Films}></Route>
        </Switch>
    </Router>
  )
}

export default Routers
```

`Film.jsx` 父路由：

```jsx
import { Switch, Route, Redirect } from 'react-router-dom'
import NowPlaying from './NowPlaying'
import CameSoon from './CameSoon'

export default function Films() {
  return <>
    Films

    {/* 子路由 */}
    <Switch>
      <Route path="/films/nowplaying">
        <NowPlaying></NowPlaying>
      </Route>
      <Route path="/films/camesoon" component={CameSoon}></Route>
    
    	<!-- 当输入 /films 时自动重定向到 /films/nowplaying 子路由 -->
      <Redirect from="/films" to="/films/nowplaying"></Redirect>
    </Switch>
  </>
}
```

`File/NowPlaying` 子路由：

```jsx
import React from 'react'

export default function NowPlaying() {
  return (
    <div>NowPlaying</div>
  )
}
```

### 导航

ReactRouter 的路由导航有 **命令式导航** 和 **编程式导航** 两种：

#### 命令式导航

通过组件的形式直接编写，ReactRouter 提供了 `NavLink` 、 `Link`、`Redirect` 组件来实现导航功能。

##### Redirect 重定向

作用：**用于路由重定向，当浏览器 url 匹配到 `from` 属性值一致时，则重定向到 `to` 路由**。

- **当使用一个 `<Redirect>` 组件时，`history.replace` 就会被调用。**

参数：

- **`from`：将要被重定向的路由**
- **`to`：重定向的目标路由**

语法：

- 普通路由：

```jsx
import { HashRouter as Router, Route, Redirect } from 'react-router-dom'
import Films from '../views/Films'
import Center from '../views/Center'

function Routers() {
  return (
    <Router>
      <Route path="/films" component={Films}></Route>
      <Route path="/center" component={Center}></Route>
      
      <!-- 当 url 为 /Center 时，重定向到 /center 路由 -->
      <Redirect from="/Center" to="center"></Redirect>
    </Router>
  )
}

export default Routers
```

- 带参路由：

```jsx
<Redirect to={{
  pathname: '/login',
  search: '?utm=your+face',
  state: { referrer: currentLocation }
}}/>
```

###### push 新记录

默认情况下，**`Redirect` 会在 history 历史记录中将 `to` 新地址覆盖当前地址，当添加了 `push` 并且为 `ture` 时，将会把新地址加入访问历史记录里面，而不是替换掉目前的地址**。

```jsx
<Redirect from="/dash" to='/login' push/>
```

##### Link 跳转

作用：**`Link` 组件被用来在页面之间进行导航，它其实就是 HTML 中 `<a>` 标签的上层封装，在其源码中默认添加了 `e.preventDefault()` 阻止默认行为，然后使用 `history.push` API  进行跳转**。

所以我们使用 `<Link>` 组件来导航到一个目标 URL，可以在**不刷新页面的情况下重新渲染页面**。

语法：

- **`to`：要跳转的路由地址**。

```jsx
import { Link } from 'react-router-dom'

<Link to="/">Home</Link>
// <a href='/'>Home</a>

<Link to={{ pathname: '/course', search: '?sort=name', hash: '#theme' }}>Home</Link>
// <a href="/course#/theme?sort=name"></a>
```

###### replace 覆盖

作用：默认情况下，**`<Link>` 标签点击并跳转后会往 `history` 中添加一条新记录**，这个行为等同于 **`history.push()`**。

可通过 `replace` 属性来限制：**设置为 `true` 时，点击 `<Link>` 标签并跳转时会将新地址替换掉原有的访问地址，等价于 `history.replace()`**。

```jsx
<Link to="/" replace>Home</Link>
```

##### NavLink 跳转并激活

作用：**`NavLink` 是一个特殊的 `Link`，当它的 `to` 属性与 url 的路径匹配时，则会对渲染的 `<a>` 标签添加一个 `active` 类样式，用于高亮**。

语法：

- **`to`：要跳转的路由地址**。
- **`activeClassName`： 高亮的类样式名**。

```jsx
import { NavLink } from 'react-router-dom'

<NavLink to="/react" activeClassName="hurray">
  React
</NavLink>
// <a href='/react' aria-current="page" class='hurray'>React</a>
```

#### 编程式导航

**在使用 `Route` 的 `component` 属性传递视图组件时，`<Route>` 组件会默认将我们传入的 UI 视图组件作为它的子组件进行实例化，并传入一些 `props` 参数，如 `history`、`match`、`location` 等路由相关的属性，**而我们就可以在自己的 UI 视图组件中**通过 `props` 来访问这几个属性进行编程式导航的操作**。

```jsx
<!-- 传递 history、match、location 属性给 Home 组件的 Props 接收 -->
<Route path="/home" component={Home}></Route>
```

`Home.jsx`：

```jsx
export default function Home (props){
  return <>
  	{ console.log(props) }
  
  	{/*
      history: {length: 32, action: 'PUSH', location: {…}, createHref: ƒ, push: ƒ, …}
      location: {pathname: '/films/camesoon', search: '', hash: '', state: null}
      match: {path: '/films', url: '/films', isExact: false, params: {…}}
      staticContext: undefined
  	*/}
  </>
}
```

##### props.history

**由 `<Route>` 组件传入，与 `window.history` 对象同步，这样我们可以通过 `props.history` 的相关 API 进行路由跳转操作**。

###### push 跳转

作用：**等价于 `window.history.pushState()`，往 `history` 中推入一条历史记录并跳转到指定路由。**

它有 2 种写法：

- 无参：直接跳转

```jsx
export default function Home (props){
  return <>
  	<!-- 跳转到 /home 路由 -->
  	<button onClick={ () => props.history.push('/home') }></button>
  </>
}
```

- 带参：**在路由跳转过程中，传递参数给指定路由组件，并由对应 `path`路径的 Route 组件传递给 `/home` 路由映射的视图组件 `props` 接收**

```jsx
export default function Home (props){
  return (
  	<!-- 带参数跳转到 /home 路由 -->
  	<button onClick={ () => props.history.push({ pathname: '/home', query: {}, state: {} }) }></button>
  )
}
```

注：每 `push` 一次，就会往 `history` 中推入一个 history 记录。

### :id 动态路由

ReactRouter **通过 `/:id` 占位符来设置一个动态路由 `Route`**。并在 UI 视图组件中**通过 `props.match.params` 参数中获取 `id` 值**。

```jsx
import { HashRouter as Router, Route, Redirect, Switch } from 'react-router-dom'
import Center from '../views/Center'
import CenterID from '../views/Center/CenterID'

function Routers() {
  return (
    <Router>
        <Switch>
          <Route path="/center" component={Center} exact></Route>
          <Route path="/center/:center_id" component={CenterID}></Route>
        </Switch>
    </Router>
  )
}

export default Routers
```

```jsx
<!-- 跳转 -->
<button onClick={() => props.history.push('/center/12') }>centerid</button>
```

#### props.match.params 获取

作用：**获取动态路由参数**。

- **`props.match`：当前路由对象。**

```jsx
import React from 'react'

export default function CenterID(props) {
  console.log(props.match.params.center_id) // 12
  return (
    <div>CenterID</div>
  )
}
```

### 路由传参

ReactRouter 提供的路由传参方式有以下几种：

#### params 传参

- **通过设置 `:id` 动态路由之后，由视图组件内的 `props.match.params` 进行获取参数**。

```jsx
<button onClick={() => props.history.push(`/params/${12}`)}>params</button>

<button onClick={() => props.history.push({ pathname: `/params/${12}` })}>params</button>
```

接收：

```jsx
import React from 'react'

export default function Params(props) {
  console.log(props.match.params) // {id: '12'}
  return (
    <div>Params</div>
  )
}
```

#### query 传参

- **通过 `props.history.push()` 跳转路由时，通过给路由添加 `query` 属性值，并访问视图组件内的 `props.location.query` 来获取参数。**

```jsx
<button onClick={() => props.history.push({ pathname: '/query', query: { content: 'this is query' } })}>query</button>
```

接收：

```jsx
import React from 'react'

export default function Query(props) {
  console.log(props.location.query) // {content: 'this is query'}
  return (
    <div>Query</div>
  )
}
```

注意：**页面一刷新参数会丢失。**

#### state 传参

- **通过 `props.history.push()` 跳转路由时，通过给路由添加 `state` 属性值，并访问视图组件内的 `props.location.state` 来获取参数。**

```jsx
<button onClick={() => props.history.push({ pathname: '/state', state: { content: 'this is state' } })}>state</button>
```

接收：

```jsx
import React from 'react'

export default function State(props) {
  console.log(props.location.state)
  return (
    <div>State</div>
  )
}
```

注意：**页面一刷新参数会丢失。**

### 路由守卫

ReactRouter 在 `<Route>` 组件中提供了一个 `render` 属性，它也可以用于渲染 UI 视图组件。

#### 与 component 的区别

- **`render`：当必须要传递一些 `props` 参数给视图组件时，需通过 `render` 进行传递。**
- **`component`：渲染的是无参视图组件**

#### render

作用：**用于路由拦截，当某个路由的视图组件需要在渲染前做一层逻辑判断时，可通过 `render` 来实现**。

> 相当于 VueRouter 的 `beforeEach`

描述：**`render` 属性是一个内联函数，接收一个 `props` 参数，该 `props` 参数是一个包含了 `history`、`match`、`location` 属性的路由对象，可用于接收并传递给视图组件；也可以在 `render` 函数内做一些逻辑判断处理，并选择渲染哪个视图组件**。

注意：**使用 `render` 时必须手动接收 `props` 并原样传递给视图组件，否则视图组件将无法拥有 `history`、`match` ...等操作路由的 API**。

> Home 组件需要登录权限，在跳转到 `/home` 路由时，需要判断是否登录，已登录则渲染，否则重定向到登录页进行登录：
>
> `router.jsx`：
>
> ```jsx
> import { HashRouter as Router, Route, Redirect, Switch } from 'react-router-dom'
> 
> import GHome from '../views/Guards/Home'
> import GLogin from '../views/Guards/Login'
> function hasLogin () {
>   return window.localStorage.getItem('auth') ? true : false
> }
> 
> function Routers() {
>   return (
>     <Router>
>         <Switch>
>           <Route path="/guards" render={(props) => {
>             console.log(props) 
>             // props 路由参数对象，必须手动传递给 GHome 视图组件。同时在此处可以额外传递一些 props 给视图组件
>             return hasLogin() ? <GHome {...props} auth="admin" /> : <Redirect to="/login-guards"></Redirect>
>           }}></Route>
>           <Route path="/login-guards" component={GLogin}></Route>
>         </Switch>
>     </Router>
>   )
> }
> 
> export default Routers
> ```
>
> `Home.jsx`：
>
> ```jsx
> import React from 'react'
> 
> export default function Home(props) {
>   return (
>     <div>
>       <div>Home---{props.auth}</div>
>       <span dangerouslySetInnerHTML={localStorage.getItem('home')}></span>
>     </div>
>   )
> }
> ```

### 添加路由功能

前面提到，像 `history`、`match` 等这些路由对象属性都是通过 `react-router-dom` 提供的 `<Route>` 组件内部实例化了 React 应用中的 UI 视图组件并传入到它们的 `props `中接收，这样才使得 UI 视图组件具备了可以调用 `props.history`、`props.location.xxx` 等路由操作的 API 功能。

也就是说，**UI 视图组件是否具备 `history` 路由操作功能是可以由我们人为控制的；只要不传 `props`，那么该视图组件默认就不具备路由操作功能了**。

而视图组件**默认不具备** `history` 路由操作功能的场景有以下几种：

- **使用 `render` ，但不传递 `props`**：

  > **当使用 `component` 属性来渲染路由时，`match` 、`location` 及 `history` 这些路由属性是隐式地传给被渲染的组件的**：
  >
  > ```jsx
  > <Route exact path="/" component={Home} />
  > ```
  >
  > ```jsx
  > const Home = (props) => {
  >   console.log(props);
  > 	/*
  > 	{
  >     history: { ... }
  >     location: { ... }
  >     match: { ... }
  >   }
  > 	
  > 	*/
  >   return (
  >     <div>
  >       <h2>Home</h2>
  >     </div>
  >   )
  > }
  > ```
  >
  > 而**如果采用 `render` 属性却在函数内不选择将 `props` 参数显式传递给视图组件，那么视图组件的 `props` 便没有 `history` 操作 API了，因为 `props` 此时为空**。
  >
  > ```jsx
  > <Route exact path="/">
  >   <Home />
  > </Route>
  > ```
  >
  > ```jsx
  > const Home = (props) => {
  >   console.log(props) // {}
  > 
  >   return (
  >     <div>
  >       <h2>Home</h2>
  >     </div>
  >   );
  > };
  > ```

- **视图组件的子组件**：

  > 默认情况下，**`<Route>` 只会传递 `props` 给第一层视图组件**，所以**视图组件内部的深层嵌套子组件是默认不具备路由跳转功能的**。

  ```jsx
  <Route path="/guards" render={(props) => { <GHome {...props} auth="admin" /> }}></Route>
  ```

  ```jsx
  import React from 'react'
  
  export default function Home(props) {
    console.log('guards', props)
  	/*
  	{
      history: { ... }
      location: { ... }
      match: { ... }
    }
    */
    return (
      <div>
        <div>Home---{props.auth}</div>
        <span dangerouslySetInnerHTML={localStorage.getItem('home')}></span>
        <Item></Item>
      </div>
    )
  }
  
  function Item(props) {
    console.log('guards-item',props) // {}
    return (
      <span>Item</span>
    )
  }
  
  ```

想要为组件添加路由跳转功能，有以下 2 种方式实现：

#### 手动传递 props

适用于视图组件内的子组件：

```jsx
import React from 'react'

export default function Home(props) {
  console.log('guards', props)
  return (
    <div>
      <div>Home---{props.auth}</div>
      <span dangerouslySetInnerHTML={localStorage.getItem('home')}></span>
      <Item {...props}></Item>
    </div>
  )
}

function Item(props) {
  console.log('guards-item',props)
  /*
    {
      history: { ... }
      location: { ... }
      match: { ... }
    }
  */
  return (
    <span>Item</span>
  )
}
```

#### hooks

ReactRouter 提供了许多 hooks ，可以让我们在任何场景下都能使用到路由操作功能。如下：

##### useHistory()

作用：**用于获取到 `history` 相关的 API**。

```jsx
import React from 'react'
import { useHistory } from 'react-router-dom/cjs/react-router-dom.min'

export default function Hooks() {
  const history = useHistory()
  return (
    <div>
      Hooks
      <button onClick={() => history.push('/center')}>center</button>
    </div>
  )
}
```

##### useLocation()

作用：**用于获取到 `location` 相关的 API**。

```jsx
import React from 'react'
import { useLocation } from 'react-router-dom/cjs/react-router-dom.min'

export default function Sub() {
  const location = useLocation()
  console.log(location)
  return (
    <div>Sub</div>
  )
}
```

##### useRouteMatch()

作用：**用于获取到 `match` 相关的 API**。

```jsx
import React from 'react'
import { useRouteMatch } from 'react-router-dom/cjs/react-router-dom.min'

export default function Sub() {
  const match = useRouteMatch()
  console.log(match)
  return (
    <div>Sub</div>
  )
}
```

##### useParams()

作用：**用于获取到 `match` 相关的 API**。

```jsx
<Route path="/hooks/sub/:id" component={HookSub}></Route>
```

```jsx
import React from 'react'
import { useParams } from 'react-router-dom/cjs/react-router-dom.min'

export default function Sub() {
  const params = useParams()
  console.log(params) // {id:1}
  return (
    <div>Sub</div>
  )
}
```

#### withRouter

`withRouter` 是 `react-router-dom` 提供的一个函数，可用于**为某个组件额外添加 `history` 路由操作功能**。

作用：**每次路由更改时，无论如何是如何渲染的，withRouter将会给封装的组件传递更新的match,location 和 history属性**。

- 适用场景：**常见于给非路由视图、独立声明并暴露的公共组件提供 `history` 路由操作功能**。

> 描述：`withRouter` 其实是一个函数式高阶组件，它执行的原理与 `<Route>` 路由组件相同，也是将视图组件作为 `withRouter` 的子组件并实例化传入 `props` ，使得子组件具备 `history` 路由操作 API。

```jsx
import React from 'react'
import { withRouter } from 'react-router-dom/cjs/react-router-dom.min'

function Common(props) {
  console.log('common',props)
    /*
    {
      history: { ... }
      location: { ... }
      match: { ... }
    }
  */
  return (
    <div>Common</div>
  )
}

export default withRouter(Common) // 为 Common 组件添加 history 路由操作功能
```

注意：`withRouter` 不会在路由改变时重新渲染，除非她的父组件重新渲染。

### 路由对象解析

`<Route>` 组件所传递的 `props` 路由对象主要有以下属性：

#### history

等价于 `window.history` 对象。

history 对象通常会具有以下属性和方法：

> - length - 指的是 history 堆栈的数量。
> - action - 指的是当前的动作（action），例如 PUSH，REPLACE 以及 POP 。
> - location - 
>   - pathname - URL路径。
>   - search - URL中的查询字符串（query string）。
>   - hash - URL的 hash 分段。
>   - state - 是指 location 中的状态，例如在 push(path, state) 时，state会描述什么时候 location 被放置到堆栈中等信息。这个 state 只会出现在 browser history 和 memory history 的环境里。
> - push(path, [state]) - 在 hisotry 堆栈顶加入一个新的条目。
> - replace(path, [state]) - 替换在 history 堆栈中的当前条目。
> - go(n) - 将 history 对战中的指针向前移动 n 。
> - goBack() - 等同于 go(-1) 。
> - goForward() - 等同于 go(1) 。
> - block(prompt) - 阻止跳转

#### location

相当于简洁版的 `window.location` 对象。表示**当前位置、下一步打算去的位置、或是你之前所在的位置**。

具备如下属性：

- **`pathname`：路由地址，取决于 `history.push()` 所跳转的地址**
- **`search`：query 查询参数**，不与 `query` 一致
- **`hash`：hash 值**
- **`state`：state 集合，可通过 `history.push({ pathname: '', state: {} })` 传递** 
- **`query`：`query` 查询参数集合，可通过 `history.push({ pathname: '', query: {} })` 传递**

#### match 【重点】

`<Route>` 组件的 `path` 属性是通过 `path-to-regexp` 库以字符串的形式转换为一个正则表达式，然后将它与当前的 URL 位置进行识别匹配。

**如果当前路由的 `path` 与当前位置完全匹配时，则会创建一个 `match` 对象**，该对象中存放着有关于 URL 和 路由的信息。如下：

- **`url`：返回 URL 匹配的部分**
- **`path`：返回路由的 `path` ，即 `<Route path="">`**
- **`isExact`：是否是精确匹配（true/false）。**
- **`params`：从 URL 中解析出来键值对**

## Redux 全局状态管理

Redux 是遵循 Flux 设计思想架构的一种实现方案，主要用于 React 应用中多组件之间的全局共享状态管理。类似于 Vue 的 `Vuex`。

### Flux

Flux 是一种比 MVC 架构更简洁一些的架构思想，专门用于解决软件结构问题，它存在超过 15 种实现方案，Redux 正是其中一员。

- https://github.com/voronianski/flux-comparison



## 项目相关

### 反向代理

在 React 应用中，对于本地开发过程中为了避免跨域问题出现，React 推荐使用 `http-proxy-middleware` 这个第三方库来进行接口的反向代理。

- **`http-proxy-middleware`：一个 Node 中间件，可在本地服务运行时，预设一个虚拟占位符，当发起该占位符接口的请求时，会自动进行拦截并由 Node 转发给真实接口，由此实现本地接口请求。**

具体配置如下：

```shell
npm install http-proxy-middle
```

```jsx
const { createProxyMiddleware } = require('http-proxy-middleware')

module.exports = function(app) {
  app.use(
  	'/api', // 虚拟占位接口
    createProxyMiddleware({
      target: 'https://st-api.com', // 真实接口
      changeOrigin: true // 是否换源
    })
  )
}
```

### CSS 解决方案

CSS 解决方案一直是 React 应用的痛点，**好的 CSS 组件化方案应当在组件化开发中，希望组件是一个独立的模块，可以让样式在组件内部局部生效，不会相互影响**，在这一方面 Vue 远比 React 做的更好。

React 一直都没有一个统一的解决方案，都是开发者自行选择。主要有如下几个方案：

#### CSS Module

CSS Module 并不是 React 的独有方案，而是所有使用了类似于 Webpack 配置的环境下都可以使用。不过 React 脚手架已经内置了 CSS Module 的配置支持。

具体步骤如下：

- CSS 文件名改为 **`xxx.module.css`**，并导入：

```jsx
import style from './index.module.css'
```

- **导出的 `style` 是一个 map 对象，该对象的属性是 CSS 文件中定义的类名，可通过 `style.xxx` 或 `stye[xxx]` 来引用并输出对应的类名**

> 注意：**`module.css` 会将类、id 选择器、@keyframes 动画 等作为对象属性输出给外部引用，其他类似于标签、伪类、属性选择器都不会输出**。

```css
.root {
  background-color: red;
  opacity: 0;
  animation: show 2s 0.5s ease-in-out
}

@keyframes show {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

#main {
  border: 1px solid blue;
}

.root-main {
  color: blue
}
```

> CSS Module 的命名规范是：**`【组件名_[类名/id/动画名]_唯一sha值】`**
>
> > **CSS Module 会自动将 `xxx.module.css` 文件中的所有类名都进行一次命名格式化，自动补足类名并添加唯一的 sha 值，保证类名唯一性，可避免样式冲突问题**

```jsx
import style from './index.module.css'

export default function Cinemas() {
  console.log(style)
  // {root: 'Cinemas_root__640+u', show: 'Cinemas_show__NRKDq', main: 'Cinemas_main__PkmDJ', root-main: 'Cinemas_root-main__4A0Rn'}
  return <>
    <span className={style.root} id={style.main}>
      Cinemas
    </span>
  </>
}
```

当**想要一次性添加多个类名时，需手动拼接字符串**：

```jsx
import style from './index.module.css'

export default function Cinemas() {
  console.log(style)
  // {root: 'Cinemas_root__640+u', show: 'Cinemas_show__NRKDq', main: 'Cinemas_main__PkmDJ', root-main: 'Cinemas_root-main__4A0Rn'}
  return <>
    <span className={style.root + ' ' + style['root-main'] + ' center-s'} id={style.main}>
      Cinemas
    </span>
  </>
}
```

注意点：

- **类名最好使用驼峰命名，如果使用中划线的命名，需要使用[]语法**

```jsx
.tabBar {}  ---> styles.tabBar

.tab-bar {}  ---> styles['tab-bar']
```

##### :global() 维持类名

在 CSS Module 中**支持类似于 Less、Scss 的嵌套结构写法**，如下：

```scss
.root {
  background-color: red;
  .sub {
    border-radius: 10px;
  }

  .title {
    padding: 0 10px;
    .face {
      margin-top: 20px;
    }
  }
}
```

但是**默认情况下，CSS Module 会把以上这种嵌套结构解析成一层扁平化的对象**，最终都输出给外部。

这样，**不仅失去了 CSS 嵌套结构的关系了，并且在为元素动态添加类名时还多了一些不必要的步骤**：

```jsx
import style from './index.module.css'

export default function Cinemas() {
  console.log(style)
  // {root: 'Cinemas_root__640+u', sub: 'Cinemas_sub__IIsvS', title: 'Cinemas_title__7C8lF', face: 'Cinemas_face__mjF9u'}
  return <>
    <div className={style.root}>
      <header className={style.title}>
    		<span className={style.face}></span>
    	</header>
    	<p className={style.sub}>Cinemas</p>
    </div>
  </>
}
```

于是，我们**可以通过 `:global` 关键词来保持 CSS Module 中嵌套结构的关系，并只输出不被 `:global()` 包裹的其他上层类名**。

```scss
.root {
  background-color: red;
  .sub {
    border-radius: 10px;
  }

  :global(.title) {
    padding: 0 10px;
    .face {
      margin-top: 20px;
    }
  }
}

.ant {
  margin: 30px auto;
  padding: 10px;
    :global(.btn) {
      border: none;
      background: none;
      padding: 6px 9px;
      border: 1px solid skyblue;
      font-size: 14px;
      .name {
        color: #666;
      }
    }
    :global(.text) {
      text-align: center;
      font-size: 16px;
      font-weight: 600;
      margin-top: 10px;
    }
}
```

这样，在 JSX 中就可以直接使用类名声明，而不需要通过引用了。

```jsx
import style from './index.module.css'

export default function Cinemas() {
  console.log(style)
  // {root: 'Cinemas_root__640+u', sub: 'Cinemas_sub__IIsvS' }
  return <>
    <div className={style.root}>
      <header className="title">
    		<span className="face"></span>
    	</header>
    	<p className={style.sub}>Cinemas</p>
    </div>
  
  	<div className={style.ant}>
        <div className='btn'>
          <span className="name">Click me</span>
        </div>
        <div className='text'>This is a button!</div>
      </div>
  </>
}
```

###### 原因

​	**之所以 `:global()` 可以做到保留 CSS 嵌套结构关系的同时，能让指定类名元素下的所有类名不需要引用，而可以直接写死声明的原因，是因为被 `:global()` 包裹的类名，并不会被编译动态输出为一个不确定的值，而是会保留它的原类名**。

如：

```jsx
 /* 这样css modules就不会修改掉类名.a了, 但是 .aa还是会被修改 */
 .aa :golbal(.a) { }
```

这样，浏览器就能根据 CSS 嵌套关系找到对应的类名了，而不需要我们在应用中根据引用来同步更改，因为类名已经不是随机的了。

> 同时，`:global()` 也可用于覆盖第三方组件的样式：
>
> ```scss
>  :global(.ant-btn) {
>    color: red !important;
>  }
> ```

#### CSS In JS

css in js是运行时（代码执行的时候转换，性能不好）的，module是构建时（打包的时候生成）的，所以大项目一般推荐构建时的

