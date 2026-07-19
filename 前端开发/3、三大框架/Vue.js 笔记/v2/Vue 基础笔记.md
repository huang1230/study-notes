# Vue

## 简介

Vue ：是一个用于构建用户界面（UI）的 渐进式 JavaScript 框架。

> 渐进式：指的是 Vue 本身分为核心部分与其他插件部分，核心部分体积较小，主要是为了实现一些基本的 构建页面  功能，而渐进式就体现在 Vue 支持 Web 项目在不同情况下可以动态扩展引入其他组件来实现不同的需求，以达到完美的适配效果。

它与其他框架不同的是，Vue 被设计为可以自下而上逐层应用。Vue 的 核心部分只关心视图层【View】，不仅易于上手，还便于与其他第三方库或既有项目整合。另一方面，当与现代化的工具链以及各种支持类库结合时，Vue 也能完全为复杂的单页面应用提供驱动。

### 背景

Vue 读音与 View  一样，意为本意只关注 视图层。

作者：尤雨溪（一位华裔前 Google 工程师）。

中文官网：https://cn.vuejs.org/

作用：动态构建用户界面。即 根据后台数据的结构与特点，动态渲染在前台构建的页面上显示。

### 特点

- 遵循 MVVM 模式
- 编码简洁、体积小、运行效率高、适合移动/PC 端开发
- 它本身只关注 UI ，可以轻松引入 Vue 插件或其他第三方库开发项目

#### 与其他框架的对比

Vue 是继 Angular 和 React 出现的第三款 前端 JavaScript 框架。Vue 结合了前两个框架的特点，将其溶于一身。

- 借鉴了 Angular 的 **双向数据绑定** 和 **模板语法** 技术。
- 借鉴了 React 的 **组件化**  和 **虚拟 DOM** 技术。

#### Vue 的常用扩展插件

- vue-cli ： Vue 脚手架【执行 cmd 指令】
- vur-resource：Vue 自带的 ajax 请求库，后被替换为 axios 方案
- vue-router ：路由
- vuex ：状态管理。类似于 React 的 Redux
- vue-lazyload：图片懒加载
- vue-scroller：页面滑动相关
- mint-ui ：基于 Vue 的 UI 组件库（移动端）
- element-ui：基于 Vue 的UI 组件库（PC 端）

### MVVM 模式

> MVVM 模式最开始应用于 Angular.js 框架中，Angular 应用了双向数据绑定，提供一种独特的 `ng-root` 内存栈来保存 `scope` 域中的状态，并与 页面的数据相互绑定，后被逐步开发应用于各大 前端 JavaScript 框架的思想理念。

MVVM ：是 **Model-View-ViewModel** 的缩写，它是一种基于前端开发的架构模式，其核心是<span style="color:red;">**提供对 View 和 ViewModel 的双向数据绑定，这使得 ViewModel 的状态改变可以自动传递给 View**。</span>

Vue.js  是一种提供了 MVVM 风格的双向数据绑定的 JavaScript 库，专注于 View 层。它的核心是 MVVM 中的 VM，也就是 ViewModel。ViewModel 负责连接 View 和 Model ，保证视图和数据的一致性，这种轻量级架构让前端开发更加高效、便捷。

#### 为什么会出现 MVVM ？

MVC 即 Model-View-Controller 的缩写，就是 模型-视图-控制器，也就是说一个标准的 Web 应用程序是由这三部分组成的：

- **View：用来把数据呈现给用户**

- **Model：其实就是数据**

- **Controller：接收并处理来自用户的请求，并将 Model 返回给用户**

在 HTML 5 还未火起来的时候，MVC 作为 Web 的最佳应用实践是 OK 的，这是因为 Web 应用的 View 层相对来说比较简单，前端所需要的数据在后台基本上都可以处理好，View 层主要是做一下展示，那时候提倡的是 Controller 来处理复杂的业务逻辑，所以 View 层相对来说比较轻量，就是所谓的 **瘦客户端思想**。

#### 为什么前端要工程化 ？

相对于 HTML 4，HTML 5 最大的亮点是 它为移动设备提供了一些非常有用的功能，使得 HTML 5 具备了开发 App 的功能，HTML 5 开发 APP 最大的好处就是 跨平台、快速迭代和上线、节省人力成本和提高效率，因此很多企业开始对传统的 App 进行改造，逐渐用 H5 代替 Native，到 2015 年的时候，市面上大多数 App 或多或少都嵌入了 H5 的页面。既然要用 H5 来构建 App，那 View 层所做的事，就不仅仅是简单的数据展示了，它不仅要管理复杂的数据状态，还要处理移动设备上用户的各种操作行为等。因此，前端也需要工程化，也需要一个类似于 MVC 的框架来管理这些复杂的逻辑，使开发更加高效。但这里的 MVC 发生了一些变化：

- **View ：UI 布局，展示数据**

- **Model：管理数据**

- **Controller：响应用户操作，并将 Model 更新到 View 上**

这种 MVC 架构对于简单的 Web 应用来说是 OK 的，也符合软件架构的分层思想。但实际上，随着 H5 的不断发展，人们更希望使用 H5 开发的应用能和 Native 媲美，或者接近于原生 App 的体验效果，于是前端应用的复杂程度已不同往日。这时前端开发就暴露了三个痛点问题：

​	1、开发者在代码中大量调用相同的 DOM API，处理繁琐，操作冗余，使得代码难以维护。

​	2、大量的 DOM 操作使得页面性能降低，加载速度变慢，影响用户体验。

​	3、**当 Model 频繁发生变化，开发者需要主动更新到 View ；当用户的操作导致 Model 发生变化，开发者同样需要将变化的数据同步到  Model 中，这样的工作不仅繁琐，而且很难维护复杂多变的数据状态**。

其实，早期 jQuery 的出现就是为了简化 DOM 操作 而设计的，但它只解决了第一个问题，第二、三个问题伴随着前端一直存在。

而MVVM 模式的出现，完美解决了以上三个问题。

#### MVVM 模式出现

MVVM 由 Model、View、ViewModel 三部分构成：

- **Model 层代表数据模型，也可以在 Model 中定义数据修改和操作的业务逻辑**
- **View 代表 UI 组件，它负责将数据模型转化为 UI展现出来**
- **ViewModel 是一个可自动同步 Model 和 View 数据的管理对象**

<span style="color:red;">**在 MVVM 架构下，View 和 Model 之间没有直接的联系，而是通过 ViewModel 进行交互，Model 和 ViewModel 之间的交互是双向的，因此 View 数据的变化会同步到 Model 中，而 Model 数据的变化也会立即反应到 View 上**</span>

ViewModel 通过双向数据绑定把 View 层 和 Model 层 连接了起来，而 View 和 Model 之间的同步工作完全是自动的，无需人为干涉，因此开发者只需关注业务逻辑，不需要手动操作 DOM，不需要关注数据状态的同步问题，复杂的数据状态维护统一由 MVVM 来管理。

#### 理解 Vue 的MVVM模型

在 Vue 中，我们无需关心任何 DOM 的更新与操作，不需要跟 HTML 元素直接交互，所有的一切都在新创建的 Vue 实例中做好。

MVVM 模型如下图：

![](media/Vue MVVM模型.png)

> 在上图中：
>
> ​	View 层 ： DOM 元素
>
> ​	ViewModel ：new Vue({...}) 实例
>
> ​	Model：数据
>
> > ViewModel  层 为 View 层 和 Model 层建立连接桥梁，将 Model 的数据绑定到 View 中展示，同时**为 View 的元素建立一个 DOM 监听事件绑定到 Model 中，当用户对 View 发生了一些操作行为时，对应的 Model 数据状态也会发生改变，并随着 Data Bindings 数据绑定传回给 View 更新展示**。

### vue-devtools 调试工具

在理解 Vue 的应用工作流程之前，为了加深对 Vue 工作机制的理解与方便调试，Vue 还提供了 `vue-devtools `调试工具用来查看网页 Vue 的内存栈以及对应的双向数据绑定。

#### 简介

`vue-devtools`  是 Vue 官方提供的一个专门用于开发者调试使用 Vue 框架开发的 Web 项目的插件，功能类似于 `Angular` 的 `ng-insepctor` 工具。它是一个安装在浏览器里的扩展程序。

由于 Vue 是进行数据驱动的，仅仅从 Chrome 的控制台进行 `element` 查看，是看不到数据动向的。

#### 安装过程

未安装的情况是：

![](media/vue-devtools 未安装情况.png)

浏览器的控制台会提示你：

下载vue DevTools扩展以获得更好的开发体验；（插件的GitHub地址：https://github.com/vuejs/vue-devtools）
您正在以开发模式运行Vue。当为生产部署时，一定要打开生产模式。

`vue-devtools` 插件的安装有以下两种方式：

##### 方式一

直接通过谷歌访问助手进入谷歌应用商店，搜索 `vue-devtools`  工具下载并添加到扩展程序里，直接使用即可。

##### 方式二

进入 `GitHub`  官网下载 `vue-devtools`  工具压缩包到本地。

> `vue-devtools`  : https://github.com/vuejs/vue-devtools

- 安装好之后，打开 `cmd` 控制台，`cd` 进入到 `vue-devtools-dev`  文件夹所在目录。执行 `npm install`  指令，等待依赖下载完成。

- 安装成功之后，再执行 `npm run build`  指令，等待执行成功。如图：

![](media/安装 vue-devtools.png)

- 然后进入 `\vue-devtools-dev\packages\shell-chrome` 目录，修改 `manifest.json`  文件，将文件中的 `persistent`  属性的值由 `false`  改为 `true` 。
- 最后，打开谷歌浏览器，进入扩展程序，点击 `加载已解压的扩展程序` ，选择  `\vue-devtools-dev\packages\shell-chrome`  目录，即添加成功。

安装成功之后，打开浏览器 `F12` 开发者工具，即可看到一个新选项 `Vue` 。如下：

![](media/vue-devtools 安装成功.png)

#### 打开方式

在每一个使用 Vue 构建的页面中，都可以使用 `vue-tools`  调试工具测试。直接浏览器 `F12 ` 打开开发者工具，点击 `Vue` 选项即可。

#### 常见问题

1、图标不亮，提示 `Vue.js not detected`，则可以转到 `扩展程序 => 详情 => 勾选允许访问文件网址`

![](media/devtools 问题1.png)

如果勾选了还是没有显示，说明采用了压缩版/生产版的Vuejs，则继续采用如下方案：

- 解决方案一：

采用script方式引入，需要在webpack.base.config.js添加externals

```javascript
externals: {
    'vue': 'Vue',
}
```

然后在index.html引入https://cdn.bootcss.com/vue/2.5.16/vue.js，在main.js中干掉import vue from 'vue'，

放到生产环境时，换成https://cdn.bootcss.com/vue/2.5.16/vue.min.js,

此种方式可以减少vendor打包体积



- 解决方案二：

在main.js中添加

// 若是没有开启Devtools工具，在开发环境中开启，在生产环境中关闭

```javascript
if(process.env.NODE_ENV == 'development') {
    Vue.config.devtools = true;
} else {
    Vue.config.devtools = false;
}
```

## 声明式渲染

Vue 的一个核心是允许采用简洁的模板语法来声明式的将数据渲染进 DOM 系统。

### 解释

#### 声明式

框架内部自动实现大部分繁琐的流程，开发者只需要根据框架所提供的统一语法来声明出对应的结构即可。

即 **开发者只需关注上层应用，底层逻辑实现由框架来负责**。

#### 命令式

开发者需要从无到有，一步步地实现全部流程。

即 **开发者需负责实现全部流程**。

### 第一个 Vue 实例

Vue的工作流程很简单：==**通过main.js将App.vue渲染到index.html的指定区域中**==。

> Vue 创建一个简单的实例，只需三步：

1、引入 `Vue.js` ：

```html
<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
```

2、创建 View 视图层：	

```html
<div id="app">
    <input type="text" v-model="username">
    <p>Hello {{ username }}</p>
</div>
```

3、创建 **ViewModel 对象【new Vue()】**，**并传入 Model 数据给 `data` 选项**，**将其绑定到指定的 `el`  元素身上**：

```javascript
const app = new Vue({
	el : '#app',
	data : {
		username : 'huang'
	}
});
```

这样，就完成了一个基本的 Vue 实例，其中采用了 `模板语法` 、`页面指令`、`双向数据绑定` 、`输出表达式`  等概念。

以下对该 Vue 实例的分层解析：

#### ViewModel 层

即 `new Vue({...})`  实例，它是 MVVM 中的 ViewModel 层。

```javascript
const app = new Vue({ //ViewModel 层
    el : '#app', // View 层
    data : { // Model 层
        username : 'huang'
    }
});
```

- **通过 `el`  属性关联 View层**
  - 通过 css 选择器找到对应的 DOM ，并与其建立关联。
  - **在 `el`  对应的 DOM 元素管理范围内都可使用 Vue 提供的 JavaScript 语法支持。**
    - 可以说， **`el` 是根域**。
- **通过 `data`  属性 关联 Model 层**
  - `data`  属性内存储 JSON 格式的 数据
  - **data 属性中不可调用 this ，意味着不可以进行动态赋值，一般只用于初始化数据**

#### View 层

```html
<div id="app">
    <input type="text" v-model="username">
    <p>Hello {{ username }}</p>
</div>
```

-  `v-model`  ：**建立 DOM 监听事件与 `new Vue()`  中的 `data`  属性的某个具体值绑定在一起**。 【DOM Listener】
  - 通过监听事件，一旦 View 层操作，则改变 Model 层关联的数据状态。
- `{{}} ` ：**输出表达式，将 Model 层的数据输出到 View 层中展示。**
  - 一旦 Model 层数据状态发生改变时，就会实时地将更新的数据状态返回给 View 层。

### Vue 的页面作用域

在 Vue 实现的 MVVM 架构中，ViewModel 层实现了一种 **作用域** 的概念：

**每一个新创建的 `new Vue() ` 实例都会在内存中默认自动创建一个 `Root`  根作用域对象，其中保存了 `data`  属性中的数据内容**；

而且，**它会根据 `el` 属性指向的 DOM 元素作为 UI 界面的根元素，它代表了这一整个 `Root`  作用域的范围，可以在此范围中任意使用 Vue 支持的 JavaScript 语法**。

> 类似于 Angular 的 `$rootScope`  根作用域一样。

如图：
![](media/作用域.png)

#### $vm 实例对象

内存中 `Root` 根组件作用域对应的对象名。起始名为 `$vm0` ，若有多个组件创建的实例则以 `$vm1`、`$vm2` ... 的形式递增命名。

#### 容器与 vm 实例的关联

**页面中可以挂载多个 `new Vue` 实例对象，用于管理该 DOM 容器中的内容输出。在此 DOM 容器中，可直接通过 `{{}}` `Mustache` 语法来访问相对应的`data` 状态变量和 `methods` 方法。**

注意：**每个 Vue 实例对象都各自维护/自己的一份 `data` 状态变量、`methods` 方法集，以避免与全局命名混淆**。

```vue
<div id="app">
    <!-- vm 实例对象的管理范围（作用域） -->
    {{ name }}
    <!-- name === this.name === vm.name -->
    <button @click="handleClick"></button>
</div>

<div id="app2">
    <!-- vm2 实例对象的管理范围（作用域） -->
    {{ name2 }} 
    <!-- name2 === this.name2 === vm2.name2 -->
    <button @click="handleClick2"></button>
</div>

<script>
const name = ''
const vm = new Vue({
    el: '#app',
    data: {
        name: ''
    },
    methods: {
        handleClick(){}
    }
})

const vm2 = new Vue({
    el: '#app2',
    data: {
        name2: ''
    },
    methods: {
        handleClick2(){}
    }
})

// name
// vm.name - vm.handleClick()
// vm2.name2 - vm2.handleClick2()
</script>
```

##### methods 方法原生实现

> `@click="handleClick"` 等价于以下操作：

```vue
{{ name }}
<button onClick="handleClick"></button>

<script>
function handleClick(){
    app.name = 'click'
}
    
const app = new Vue({
    el: '#app',
    data:{
        name: ''
    }
})
</script>
```

> 但为了避免方法名全局混淆，所以**每个 `new Vue()` 实例都会维护自己独有的一份 `data` 状态变量和 `methods` 方法集，而在 `methods` 中可直接通过 `this` 访问 `new Vue()` 实例对象的 `methods` 某个方法集**。
>
> ```vue
> <div id="app">
>     <!-- 这里是 app 实例对象的作用域，name === this.name === app.name -->
>     {{ name }}
> 	<button @click="handleClick"></button>
> </div>
> 
> <script>
> const app = new Vue({
>     el: '#app',
>     data:{ name: '' },
>     methods: {
>         handleClick(){
>             this.name = 'click'
>         }
>     }
> })
> </script>
> ```
>
> > 而**在 `#app` 节点中是属于 `app` Vue 实例对象的作用域，所以可直接 `{{name}}` 和 `@click="handleClick"` ，不需要额外指向**。

### 双向数据绑定的内部实现

​	Vue.js 可以说是 MVVM 架构的最佳实践，专注于 MVVM 的 ViewModel， 不仅做到了 数据双向绑定，而且还是一款轻量级的 JS 库，API 简洁，很容易上手。

描述：**受现代 JavaScript 的影响，初始化后，Vue 不能检测到响应式对象中属性的添加和删除。由于 Vue 在初始化实例时会对属性执行 `getter/setter`  转化过程，所以属性必须在 data 对象中存在才能让 Vue 转化它，这样才能让它是响应的**。

​	Vue.js 是**采用 `Object.definePrototype` 的 `getter` 和 `setter` ，并结合观察者模式来实现数据绑定的。当把一个普通的 JavaScript 对象传给 Vue 实例来作为它的 `data` 选项时，Vue 将遍历它的属性，用 `Object.definePrototype` 将它们转为 `getter \ setter`。用户看不到  `getter \ setter`，但是在内部它们让 Vue 追踪依赖，在属性被访问或修改时通知变化**。

如下图：

![](media/Vue 双向数据绑定实现原理过程.png)

- Observer【观察者】 ：数据监听器，能够对数据对象的所有属性进行监听，如有变动可拿到最新值并通知订阅者，内部采用Object.defineProperty的getter和setter来实现。

- Compile【编译】 ：指令解析器，对每个元素节点的指令进行扫描和正则解析，根据指令模板替换数据，以及绑定相应的更新函数

- Watcher ：订阅者，作为连接 Observer 和 Compile 的桥梁，能够订阅并收到每个属性变动的通知，执行指令绑定的相应回调函数

- Dep ：消息订阅器，内部维护了一个数组，用来收集订阅者（Watcher），数据变动触发notify 函数，再调用订阅者的 update 方法

从图中可以看出，**当执行 new Vue() 时，Vue 就进入了初始化阶段，一方面Vue 会遍历 data 选项中的属性，并用 Object.defineProperty 将它们转为具有 getter/setter 属性的对象，实现数据变化监听功能；另一方面，Vue 的指令编译器Compile 对元素节点的指令进行扫描和解析，初始化视图，并订阅 Watcher 来更新视图， 此时Wather 会将自己添加到消息订阅器中(Dep)，初始化完毕。**

　　**当数据发生变化时，Observer 中的 setter 方法被触发，setter 会立即调用Dep.notify()，Dep 开始遍历所有的订阅者，并调用订阅者的 update 方法，订阅者收到通知后对视图进行相应的更新。**

#### 简易版双向数据绑定

##### Vue 2.x

> 前面提到 Vue 2 中的双向数据绑定原理核心是围绕 `Object.defineProperty()` 方法来实现的，此方法可以封装重构传入的一个 JS 对象，使其拥有自定义的功能。

```vue
<div>
    <span id="data-num"></span>
    <input id="data-input" oninput=""/>
</div>

<script>
let data = { num: 1 }

//媒介；无法在 get() 内部通过 data 对象获取属性，所以在外部存储起来。
let _num = data.num
//重构 data.num
Object.defineProperty(data,'num',{
    // 获取数据
    get(){
        return _num
    },
    // 设置数据
    set(value){
        _num = value
        document.querySelector('.data-num').innerText = value
        document.querySelector('.data-input').value = value
    }
})
    
// 数据 > 视图
document.querySelector('.data-input').addEventListener('input',(e) => {
    data.num = e.target.value
})
</script>
```

> 从以上代码可以看出，`数据 > 视图` 的改变通过 `set()` 响应式方法实现，`视图 > 数据` 的流向通过 `addEventListener()`  为元素绑定事件来实现。
>
> 且这是在代码初始化时执行的，意味着 Vue 的响应式有个缺点：***无法为后继动态添加的属性实现响应式双向数据绑定*。故出了 `this.$set()` 方法。**

##### Vue 3.x

> 前面提到，Vue 2.x 通过 `Object.property()` 方法实现的双向数据绑定机制存在一个缺点（无法为对象监听动态属性）。所以 Vue 3.x 使用了 `Proxy` 对象解决此问题。
>
> 原理：ES6 提出的 `new Proxy()` 对象，可以为某个传入的对象进行代理，并设置我们希望 `Proxy` 对象代替我们在内部对某个对象做出操作。

```vue
<div>
    <span id="data-num"></span>
    <input id="data-input" oninput=""/>
</div>

<script>
let data = { num: 1 }

// Proxy 对象会代理监听整个 data 对象的改动
const newData = new Proxy(data,{
    // 获取：obj: data 对象，key：属性
    get(obj,key){
        return obj[key]
    },
    // 设置
    set(obj,key,value){
        obj[key] = value
        // 由于 Proxy 会监听整个 data 对象的改动，意味着一个属性改动会触发其他所有属性的 set() ，所以需要进行一次判断
        if(key === 'num'){
        	document.querySelector('.data-num').innerText = value
        	document.querySelector('.data-input').value = value
        }
    }
})
    
// 数据 > 视图
document.querySelector('.data-input').addEventListener('input',(e) => {
    data.num = e.target.value
})
</script>
```

## 模板语法

模板：动态渲染的 HTML ，具有一些 JavaScript 语法表达式。

模板语法主要分为 `页面指令`  和 `{{}} 插值表达式`  两个部分：

### {{}} 插值表达式

语法：

```html
<p>
    {{ username }}
</p>
```

作用：调用 **`Root` 根作用域对象里的指定属性**并取值输出。

> 与 Model 层中的 `username`  属性实现单向数据绑定，一旦 Model 层的 `username`  属性值改变，对应输出的数据也会改变。

同时，`username` 可以作为一个 JavaScript 对象，调用 方法。

```html
<p>
    {{ username.toUpperCase() }}
</p>
```

如图：

![](media/{{}} 输出表达式的数据绑定.png)

#### 表达式和语句的区别

表达式：通常会返回一个值，不能单独执行。如 一个变量名、一个数字...

语句：一串代码，可以执行，且以 `;` 分号结尾。如 `console.log();`...

#### 使用规范

前提：`{{}}` 表达式中操作的数据必须是当前域对象存在的属性。

可操作的数据：

- number/string/boolean
- undefined、NaN、null、Infinity 会解析为 空字符串 “”，不显示任何效果
- 对象的属性或方法
- 数组
- ...

### 页面指令

Vue 通过为 HTML 元素绑定一些指令作为 `tag`  属性来实现大部分操作，例如数据绑定、DOM 事件监听。

描述：**页面指令都以 `v-xxx`  命名**。

#### v-html

语法：

```html
<p v-html="msg"></p>
```

作用：将 `msg`  对象以 **`HTML`  元素**的格式输出。【 `innerHTML` 】

##### XSS 攻击隐患

在非必要情况下，最好**不要使用 `v-html` 对用户所输入的内容在页面上进行渲染**，因为一旦用户输入了带有 **`XSS` 跨站脚本攻击的代码**，则会对服务器存在危险：

> ```vue
> <a href="javascript:location.href='http://xxx.xx?'dookie=document.cookie"></a>
> ```

#### v-text

```html
<p v-text="msg"></p>
```

作用：将 `msg`  对象以 **纯文本 **的格式输出。【 `textContent`】

#### v-once 单次渲染

作用：**只对标签/组件渲染一次。之后页面的重新渲染，组件/标签内的子节点会被当做静态内容跳过，只被当做一个静态的字符串标签**。有利于优化页面更新性能。

```vue
<com v-once>
	<child></child>
</com>
<!-- 只会渲染一次 com 组件，child 组件不会渲染，只被当做一个静态的字符串标签 -->
```

#### v-pre 静态渲染

作用：**Vue 会跳过对 `v-pre` 声明的组件/标签的解析编译操作，而被当初一个原生 HTML 标签输出**。

> **被标注了 `v-pre`  指令的组件/标签，其内的 `v-xx` 页面指令、 `{{}}` 插值表达式都会被当做静态字符串输出。**

```vue
<div v-pre>
    <p> p 标签 </p>
    <span>{{ name }}</span>
</div>
```

页面输出：![](media/v-pre 标签.png)

#### v-cloak 清白

描述：**使用 `{{}} `输出表达式的模板中，由于 Vue 实例是先在内存中渲染好再一次性挂载到页面上展示的，所以当网页网速不好时，可能会出现 `{{}}`  直接显示在页面上，而不是对应输出的数据，有时这种现象会一闪而过，这种情况叫做 ` 闪现`**。

如图：

![](media/未初始化的 {{}}.png)

**为避免页面出现 `闪现`  现象，Vue 提供了 `v-cloak`  指令**，**专门用于解决在未渲染完毕数据时， `{{}}` 输出表达式被当做字符串打印出来**。

**它需要配合 CSS 样式来决定未初始化好的 `{{}}` 元素的样式行为**。

示例：

```html
<p v-cloak></p>
```

CSS :

```css
[v-cloak] {
    display : none;
}
```

> 当 Vue 虚拟 DOM 还未渲染完毕，p 标签先隐藏起来，直到所有数据都挂载到页面上时 ，元素身上的 指令属性  消失时，再显示。

示例：

```html
<style>
    [v-cloak] {
        display: none;
    }
</style>

<div id="app">
	<p v-cloak>{{msg}}</p>
</div>

<script>
	new Vue({
		el : '#app',
		data : {
           msg : 'data'
        }
	});
</script>
```

### 数据绑定

#### v-model 单属性双向

语法：

```html
<input type='text' v-model="username"/>
```

作用：**将 `input` 控件的 `value`  值与 `new Vue()`  实例中 `data`  属性的 `username`  属性具体值绑定在一起**。**并建立 `@input` 的  DOM Listener 监听，一旦用户对 `input` 控件操作，则触发 `@input` 事件，将用户输入的 `value` 新值会传入到 `data` 属性中的 更新对应的 `username`。**

> 双向数据绑定。 **username => input【Model => ViewModel => View】**

##### v-model 的实现原理

​	Vue 提供的 `v-model` 不仅可以使用在类似 `<input>` 、`<select>` 等表单输入控件上，还可以使用在自定义组件上向其传值。

它的实现原理也很简单，可以理解为是**在 `<input>` 标签上使用 `v-bind` 动态绑定它自带的 `value` 标签属性，再定义 `@input` 事件传入并获取到 `value` 属性的值，之后重新赋值给 `v-model` 监听的变量即可**。

> Vue 默认为表单的输入控件自动绑定了 `v-model` 语法糖，如：
>
> - `input`、`textarea` 输入框： 绑定 `value` 属性，监听 `@input` 事件，传递 `e.target.value` 值。
> - `input:radio` 复选框：绑定 `checked` 属性，监听 `@change` 事件，传递 `e.target.checked` 值。
> - `select` 多选框：绑定 `value` 属性，监听 `@input` 事件，传递 `e.target.value` 值。
> - ...

示例：

```vue
<channle :value="active" @input="(value) => (active = value)"></channle>
```

> 等价于

```vue
<channle v-model="active"></channle>
```

原理如图：

![](media/v-model的实现原理.png)

##### 父子组件通信

在父子组件中，**父组件使用 `v-model` 向子组件传值**，而子组件只需要**通过 `props` 接收 `value` 属性**的改变即可。

```vue
<template>
  <div>
    <!-- 将 text 数据传递给 ChildComponent ，相当于 :text="text"，子组件需通过 props 接收并处理 -->
    <child v-model="text" ></child>
    <!-- 等价于 -->
    <child :value="text" @input="value => text = value" ></child>
  </div>
</template>

<script>
import Vue from "vue";

Vue.component("child", {
  props: ["value"],
  template: `
    <div>
      <input :value="value" @input="$emit('input', $event.target.value)">
    </div>
  `,
});

export default {
  name: "VModel",
  data() {
    return {
      text: "Message",
    };
  },

  watch: {
    text(newVal) {
      console.log(newVal);
    },
  },
};
</script>
```

`v-model` 在子组件内部做了两件事：

- 1、**给子组件绑定了一个 `value` 属性，对应一个 `v-modle` 绑定的变量**
- 2、**给子组件的绑定一个 `input `事件，在事件处理函数中给 `value` 对应的变量赋值**

###### $emit() 修改值

而我们也可以通过 `$emit('input',{})`  给子组件修改 `value` 的值。

```vue
<template>
  <div>
    接收到的值： <div v-show="value > 0">value</div>

    <a-button @click="$emit('input', value + 1)">update</a-button>
  </div>
</template>

<script>
export default {
  name: 'child',
  props: ['value'],
}
</script>
```

注：**由于 `value` 是 props 属性，所以不能使用 `value = xx` 显式赋值操作，只能使用 `value +1` 的运算操作，或传入一个值给 `@input` 事件通过父组件来为 value 赋值**。

```vue
<a-button @click="$emit('input', value + 1)">update</a-button>
<a-button @click="$emit('input', false)">update</a-button>

<!-- 以下代码会报错： -->
<a-button @click="$emit('input', value = false)">update</a-button>
```

#### [attr].sync 多属性双向

作用：通常**用于父子组件实现标签属性的双向数据绑定**。功能与 `v-model` 类似。

##### 语法

> 父组件：

```vue
<comp :item.sync="item"></comp>
```

> 子组件：

```vue
<template>
	<div> {{item}} </div>
</template>
<script>
export default {
    props: ['item'],
    methods: {
        changeProps: {
            // 修改值：
			this.$emit('update:item',data)
        	// 注：data 一定不能是 this.item = xx。因为 item 是 props 属性，只读的单向数据流，不支持值修改
        }
    }
}
</script>
```

##### 与 v-model 的区别

- `v-model` ：==**只能绑定给含有 value 属性的表单元素，对应 input 事件**==。
  - **在子组件身上时，有且仅有一个 v-model（只有一个 value），且子组件需显式声明一个 `props: ['value']` 变量来接收**。
  - 表单的 `input` 、`select` 等元素只能使用 `v-model`来绑定 `value` 值。

- `属性.sync`：==**可绑定任意数量的属性，对应 @update:属性名 事件**==。
  - **在子组件身上时，由于属性名自定义，故需声明多个对应 属性名 的 props 变量来接收**。
  - 常用于**父子组件的多个标签属性值的双向数据绑定**

##### 实现原理

​	**`.sync` 修饰符的出现是因为 `v-model` 绑定的是元素的 `input` 事件，内部由H5 原生的 value 值来接收并赋值给 `v-model` 绑定的属性变量。但==H5原生的  value 属性在一个元素身上有且仅有一个==**，所以当想要**实现父子组件之间多个标签属性值的双向数据绑定**时，则可以用到 `.sync` 修饰符来实现。

​	==**因为父组件可能要传给子组件多个变量，所以 .sync 绑定的属性个数、属性名称任意**==。**同时每个`.sync` 修饰符绑定的标签属性名都会在它绑定的元素身上声明一个对应的 `@update: 属性名` 事件来接收并处理它的赋值操作**。这个过程等价于 `v-model` 对应 `@input` 事件的流程。

##### 代码示例

> 父组件：

```vue
<child :count.sync="nums" ...></child>

<!-- 是以下代码的简写： -->
<child :count="nums" @update:count="nums = $event" ...></child>

<!--
	注：`nums = $event` 是因为 `@update` 事件接收的 `function($event,...){}` 当第一个参数不是显式传入 `$event` 事件对象时，则会被传入的某个具体实参值覆盖。即 `nums == $event == 子组件传入的值`。
 <child :count="nums" @update:count="function ($event = "来自 count 的值") { nums = $event }" ...></child>
-->
```

> 子组件内部：

```vue
<template>
  <div>
  	<!-- 由于 `value` 是 props 属性，所以不能通过 `v-model` 绑定，需直接绑定 input 的H5 原生 value 属性。 -->
	<input :value="count" type='text' >
  </div>
</template>
<script>
export default {
  props: ['count',...],
  methods: {
  	changeValue(){
    	// 想要修改 `count` 的值时：
		this.$emit('update:count','c-pop')
		this.$emit('update:count',count + 1)
	}        
  }
}
</script>
```

##### 内部数据流程解析

​	**由于 `count` 是 props 属性，只读的单向数据流，不支持修改值操作，故不能使用 `this.count = xxx` 显式赋值语句**。

​	于是便有了下面的数据传递流程：

​	`this.$emit('update:count','c-pop')` 会将 `c-pop` 值传递给父组件的 `@update('update:count')` 事件，然后根据 `nums = $event = count` ，由 `$event` 将来自子组件的 `count` 实参值，赋值给父组件的 `nums` 变量。然后反过来，由父组件主动将改动后的 `nums` 值重新赋给子组件标签上的 `count` 属性，根据 props 传参规则，最终传递给子组件内部的 `count` 变量接收。

​	以此实现父子组件的 双向数据绑定。

##### 图解

![](media/.sync 修饰符内部数据流程.png)

#### v-bind 强制属性单向

##### v-bind:[name] 单个绑定

作用：**将组件的属性值与 Vue 实例的某个变量值进行双向绑定**。

- **`:`  `v-bind` 的简写形式。**

```html
<div id='box'>
    <img v-bind:src="imgSrc"/>
    <img :src="imgSrc"/>
</div>

<script>
const app = new Vue({
    el : '#box',
    data : {
        imgSrc : 'http://localhost:3000/img/1.jpg'
    }
});
</script>
```

##### v-bind="[attrs]" 批量绑定

- **`v-bind="attrs"` ：`attrs` 可以是一个对象，其中包含了组件的属性集，直接通过 `v-bind="attrs"` 可直接批量绑定。**

例如：`v-bind="$attrs"`。

```vue
<p v-bind="domAttrs">批量绑定属性</p>

<script>
export default {
    data(){
        return {
          domAttrs: {
            class: 'p',
            style: {
              marginTop: '15px'
            }
          }
        }
    }
}
</script>
```

##### :[name] 动态绑定属性名

Vue 为`v-bind` 指令提供了为其动态赋值参数的功能，即可以**将 `data` 选项的某个 `选项` 作为 `v-bind[]` 的参数**即可实现动态属性绑定。

```vue
<button @[event]="callback" :[attr]="operate">click me</button>

<!--<button type="submit">click me</button>-->

<script>
data() {
   return {
      event: 'focus',
      attr: 'type',
      operate: 'submit'
    }
  },
</script>
```

###### 限制

- **`:[name]` 动态参数绑定只允许接收一个变量**，而不允许输入字符串或者其他字符。

  > ```vue
  > <a :["href" + a]="value"></a>
  > <!-- 会报错 -->
  > ```

##### `:type=function` 和 `:type=[{}] ` 的问题点

> `:type=function` 和 `:type=[{}] `的区别，**Vue 是属于数据驱动的，即将数据全部初始化完毕再渲染 DOM 元素**，若在Vue执行数据初始化期间采用回调函数来对 v-bind 属性进行赋值，**Vue 会将涉及到DOM操作的回调都推入到任务队列中，待数据初始化完毕之后，再执行对应的回调函数**，那么在之后的数据渲染阶段，由于执行顺序问题，基本上 v-bind 的值会被最后一次的回调函数返回值覆盖。而若采用 {} 即遍历的数据对象中插入值，则在每次渲染数据的时候是分离调取的。一个对象对应一个组DOM渲染。

#### model 自定义组件定制双向

> 官网解释：**允许一个自定义组件在使用 `v-model` 时定制 prop 和 event**。默认情况下，**一个组件上的 `v-model` 会把 `value` 用作 prop 且把 `input` 用作 event**，但是一些输入类型比如单选框和复选框按钮可能想使用 `value` prop 来达到不同的目的。使用 `model` 选项可以回避这些情况产生的冲突。

前面提到，在封装组件时，**若想给组件实现双向数据绑定，需手动声明某个`props` 属性与 `@事件` 之间进行通信关联的绑定操作；这时候父组件就可以使用 `:xxx` 和 `@xxx=""` 的形式获取到子组件内部双向绑定的数据值。但有时候想给组件直接使用 `v-model`，而非 `:xxx` 这样的形式，又因为自定义组件并没有默认的 `value` 属性和 `input` 事件，那么可以使用 `model` 选项来代替。**

`model` 出现的原因：

- **想给自定义组件使用 `v-model` 实现双向数据绑定，但又不想定义 `:value` props 属性这样的操作。**

##### 示例

子组件：

```vue
<template>
  <input type="text" :value="message" @input="changeValue" />
</template>

<script>
export default {
  model: {
    prop: 'message', // 实现双向数据绑定的 props 属性，代替 value
    event: 'getValue' // $emit() 提交的事件名，代替 @input
  },
  props: { // 需显式声明，这样父组件才可以明白，组件的哪个属性是要双向数据绑定的
    message: String
  },
  methods: {
    changeValue(e) {
      // 发送事件数据给父组件
      this.$emit('getValue', e.target.value)
    }
  }
}
</script>
```

父组件：

```vue
<!-- 等价于 :message="name" @getValue="(e) => this.name = e.target.value" -->
<son v-model="name"></son>
```

###### 与 `:value` 和 `@事件` 的手动实现对比：

> ```vue
> <template>
>   <input type="text" :value="message" @input="changeValue" />
> </template>
> 
> <script>
> export default {
>   props: { 
>     message: String
>   },
>   methods: {
>     changeValue(e) {
>       // 发送事件数据给父组件
>       this.$emit('getValue', e.target.value)
>     }
>   }
> }
> </script>
> ```
>
> ```vue
> <son :message="name" @getValue="(e) => this.name = e"></son>
> ```

可以看出，**其实 `model` 选项就是让子组件属性双向数据绑定的使用由 `:message="name" @getValue="(e) => this.name = e"` 变成了可直接使用 `v-model` 来简化操作。**

#### v-on 绑定事件监听

Vue 实例绑定事件监听有以下两种指令：

##### v-on:[事件名]

语法：

```html
<button v-on:click="login">Submit</button>
```

作用：**为 DOM 元素绑定指定的触发事件，并传入回调函数执行。**

##### @[事件名]

语法：

```html
<button @click="login">Submit</button>
```

作用：**为 DOM 元素绑定指定的触发事件，并传入回调函数执行。**

注：若事件回调想要传入参数，则可以直接写为 `login('xx')`，若不想传入参数，则直接写函数名即可，Vue 内部会自动找到执行。

为 DOM 元素绑定好事件监听之后，要有对应的回调函数，而 Vue 中，所有回调函数都存储于 `new Vue()`  实例中的 `methods` 属性中。

##### methods 回调存储

`new Vue()` 实例中的属性，用于存储回调函数，`methods`  内存储的所有回调函数，在 `el`  指向的 根元素范围内都可调用。

注意：**在 Vue 中尽量少使用 `()=>{}`  匿名函数，因为匿名函数中的 `this` 是指向上一层作用域对象，而非定义的实例对象，所以不会指向当前 Vue 实例对象，会报错**。

> 注：`methods ` 对象属性采用 ES6 语法定义。

```javascript
new Vue({
    el : '#btn',
    data : {
        username : 'axios'
    },
    methods : {
        login () {
            return false;
        }
    }
});
```

##### 小案例

```html
<div id="app">
    <button @click="login">登录</button>
    <button v-on:click="login">登录</button>
</div>

<script>
    const app = new Vue({
        el : '#app',
        data : {
            username : 'axios'
        },
        methods : {
            login (){
                console.log('登录回调');
            }
        }
    });
</script>
```

#### ref 引用

作用：为元素注册一个唯一标识，Vue 实例可以通过 `$refs`  属性来找到**该DOM元素的实例对象**。

```html
<div id="app">
	<p ref="todo">Toggle</p>
	<button @click="hint">Show</button>
</div>

<script>
	new Vue({
		el : '#app',
		data : {},
		methods : {
			hint (){
				console.log(this.$refs.todo.textContent); //Toggle
			}
		}
	});
</script>
```

注：**`ref` 是将当前元素从 Vue 中抽离出来作为一个对象存在，因为 Vue 是基于数据驱动视图更新的，有时候数据更新不及时就无法获取到 DOM 元素，所以 `ref` 提前对 DOM 元素进行标识，在 Vue 编译过后就会将其提取出来共同存储到 `this.$refs` 公共变量下，表示后期需要操作这个 DOM 对象。**

> `ref` 是 Vue 官方的 DOM 操作写法，另外一个则是 `this.$nextTick()` 这是用于在 DOM 更新之后做某些处理操作。

注意：**如果 `ref` 标注的是组件，则需调用 `$el` 获取原生 DOM；若是原生 HTML，则 `$el` 为 `undefined`。**

## 计算属性

### 设计初衷

​	模板内的 `{{}}` 表达式使用起来非常便利，但是 Vue 设计它们的初衷只是为了简单的输出运算，若在模板中放入太多的逻辑运算会让模板过重而难以维护。例如：

```html
<div id='app'>
    {{ message.split('').reverse().join('') }}
</div>
```

​	在这个地方，模板不再是简单的声明式逻辑；可以看到，这里只想需要一个 `message` 变量的翻转字符串而已，但是却在专门用来显示结果数据的 View 层调用了太多的方法，相当于 View 层承担了一些理应是 ViewModel 层才该做的工作，这不仅难以维护，而且使得 View 层 和 ViewModel 层之间的区别联系开始变得模糊不清。

所以，**对于针对属性的任何复杂逻辑运算，都应当使用 `计算属性` 来实现。**

### 概念

计算属性：即 **需要进行复杂逻辑运算根据结果进行动态赋值的属性，定义在计算属性中，且每一个计算属性都可被引用**。

Vue 规定单独使用一个 `computed ` 属性来定义，在 `computed` 属性中定义用于属性值计算的方法，此方法每当引用的属性值变更时，都会执行一次重新计算，并将结果传回给绑定的相关元素界面显示

### computed 属性

作用：**`computed`是一个对象，内部定义多个方法，等价于 `data`  中的属性，区别在于可以在方法内动态计算出结果值并返回更新，也具备双向数据绑定特性**。

> **`computed`  定义的方法内，可通过 `this`  指向当前 vm 对象，并引用其他 Vue 实例的属性加以计算**。

#### 语法

```javascript
computed : {
    <方法名> (){
        //引用多个属性，并加以计算操作
    }
}
```

示例：

```html
<div id="app">
	姓：<input type="text" v-model="firstName"><br/>
	名：<input type="text" v-model="lastName"><br/>
	组合：<input type="text" v-model="nameMap">
</div>

<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
<script>
	const app = new Vue({
		el : '#app',
		data : { //此处无法使用 this 引用其他属性
			firstName : 'a',
			lastName : 'b'
		},
		computed : { 
			nameMap (){// 引用其他属性值并加以计算，将计算结果返回给引用此方法的位置上动态展示。
				return this.firstName + ' ' + this.lastName;
			}
		}
	});
</script>
```

![](media//computed 计算属性.png)

### setter/getter

Vue 中的`computed` 中的每个 `计算属性`可以设定为一个对象，并为其添加 `getter()/setter()`  方法。

它们两者都是回调函数类型，**当该计算属性发生某些变化时触发，并执行对应的 `get/set`  操作。**

> 回调函数的定义：
>
> - **你定义的**
> - **你没调用**
> - **最终执行了**
>
> 符合以上 3 种原则，那么就是一个回调函数

#### 描述

- **计算属性默认只有 `get()`  方法**，但当有需要时，**可以为计算属性定义一个 `set()`  方法来指定一些更新的操作**。

#### get()

作用：当`计算属性`被**`引用`**时，返回该计算属性的值。

#### set(value)

作用：**监视**`计算属性`的属性值变化，一旦发生改变，立即触发 `set()` 回调函数，并传入 新值 `value` ，作出相应处理。

示例：

```html
<div id="app">
	姓：<input type="text" v-model="firstName"><br/>
	名：<input type="text" v-model="lastName"><br/>
	组合3（双向）：<input type="text" v-model="fullName"><br/>
</div>

<script>
const app = new Vue({
	el : '#app',
	data : {
		firstName : 'a',
		lastName : 'b'
	},
	computed : {
		fullName : {
			get() { //当 fullName 属性被引用时，定义 fullName 属性的值，并返回赋予
				return this.firstName + ' ' + this.lastName;
			},
			set(value) {
				//监视 fullName 属性值的变化，当属性值发生变化时，触发 set() 回调，并作出对应的处理。
				const names = value.split(' ');
				this.firstName = names[0];
				this.lastName = names[1];
			}
		}
	}
});
</script>
```

- 注：每个新添加进 `new Vue()` 实例中的属性，Vue 都会自动为该属性添加对应的 `getter()`  和 `setter()` 方法。如图：

![](media/Vue 属性的 getter&setter 方法.png)

### 计算属性与方法的比较

将一个值动态的输出到页面上，可以有两种方式：

- `{{}}` 表达式：

```vue
<div> {{ message() }} </div>

methods: {
	message() {
		return "aaa";
	}
}
```

- `computed` 计算属性：

```vue
<div> {{ message }} </div>

data(){
	return {
		msg: 'aaa'
	}
},
computed: {
	message(){
		this.msg = 'aaa'
		return this.msg;
	}
}
```

#### 区别

它们两个的执行结果是完全相同的，区别就在于：

- **计算属性是基于 `data` 选项的响应式依赖进行缓存的**，只在相关响应式依赖发生改变时才会重新执行 `computed` 函数进行重新求值，否则多次访问返回的也是之前的计算结果，而不会再次执行此函数。

> 这也同样意味着下面的计算属性将**不再更新，只返回第一次执行的值**，因为 `Date.now()` 不是响应式依赖：
>
> ```javascript
> computed: {
>       now: function () {
>         	return Date.now()
>       }
> }
> ```

- 相比之下，**每当触发重新渲染时，调用方法总会再次执行 `message()` 函数**。

### 传参

在 Vue 提供的 `computed` 属性中，默认传参是一个 VueComponent 组件对象，会覆盖我们自定义传入的参数，他是当前 vm 实例对象。

此时，我们就需要通过 `return ` 一个函数，return 的函数定义我们要接收的参数，把 `computed` 返回的属性值类型转为我们自己的函数，这样这个 `computed` 的行为就是由我们来定义的，而非 Vue。

示例代码：

```javascript
computed: {  
  typeTag (v) {
    // v: VueComponent {_uid: 136, _isVue: true, $options: {…}, _renderProxy: Proxy, _self: VueComponent, …}
    return function (value) {
      return 
    }
  },
}
```

同理，`filters`  属性也是一样。

### 计算属性的缓存

Vue 根据 `计算属性可能会被调用多次，且依赖于某个 data 变量值` 的原理，将**计算属性中执行的结果缓存在内存中**。

故，==**只要计算属性依赖的 data 变量值不变，那么除了第一次执行之外，其余的都是从缓存中拿取第一次执行返回的结果**==。

否则的话，那就是重新执行一遍，便继续拿取缓存结果。以此来提升性能。

示例：

```vue
<template>
  <div>
    <!-- 点击按钮后，循环一遍操作 -->
    <button @click="msg = 'Jack'">修改 msg</button>
      
    <!-- 第一次执行，拿取 hello() 执行结果后，将其存入缓存中 -->
    <p>{{hello}}</p>

    <!-- 剩下的 4 次拿取的都是缓存结果 -->
    <p>{{hello}}</p>
    <p>{{hello}}</p>
    <p>{{hello}}</p>
    <p>{{hello}}</p>
  </div>
</template>

<script>
  export default {
    data() {
      return {
        msg: 'Bob'
      }
    },
    computed: {
      hello() {
        console.log('调用了'); //只调用了 1 次
        return this.msg + ', 你好';
      }
    }
  }
</script>
```

### 无法获取异步值

- **`computed`计算属性的值是页面一开始渲染便引用的，所以无法直接获取异步请求的值**。
  - 可以通过在 `data` 和 `methods` 中定义对该字段的后续赋值操作。
  - 可用 `watch` 来弥补

### 组件依赖

计算属性还有一个容易被忽略的使用小技巧，计算属性可以依赖于其他Vue实例的 data 属性或计算属性的变量来进行交互。

```javascript
const app = new Vue({
    data: {
       text: 'Hello world'
    }
})

        const app2 = new Vue({
            el: '#Hello',
            computed: {
                filterText() {
                    return app.text.toLowerCase()
                }
            },
            methods: {
                changeText(){
                    app.text = 'Hello Vue'
                }
            }
        })
```

## 监视

### 概念

描述：**监视当前 `new Vue()`  实例中某个属性，对该属性的值赋予更新操作，并加以动态地渲染到界面上**。

Vue 为此单独提供了一个属性 `watch`  及 实例方法 `$watch()`  来实现监视操作。

### watch

#### 语法

```javascript
watch : {
    <attr> : function (newValue,oldValue){
        //更新操作。
    }
}
```

作用：**对 `attr`  属性进行更新监视，这里提供的回调函数将用作 attr 属性的 `getter` 函数。**

描述：**当外部对 `attr`  属性进行更新操作，则会触发该回调，传入 `newValue` 新值及 `oldValue`  旧值**。

注意：**若想要让`watch` 监听某个属性，必须在 `data` 里进行初始化赋值，否则无法监听**。

> 可在此回调内部对 `attr`  属性/其他属性的值进行自定义更新操作并返回更新结果值给外部。

示例：

```html
<div id="app">
	姓：<input type="text" v-model="firstName"><br/>
	名：<input type="text" v-model="lastName"><br/>
	组合：<input type="text" v-model="nameMap">
</div>

<script>
	const app = new Vue({
		el : '#app',
		data : {
			firstName : 'a',
			lastName : 'b'
		},
		computed : {
			nameMap (){
				return this.firstName + ' ' + this.lastName;
			}
		},
		watch : {
			firstName : function (value){ //value : 用户操作更新的值
				this.nameMap = value + ' ' + this.lastName;
				// 一旦 firstName 属性值发生改变，则根据 value 新值对 nameMap 属性值进行更新操作。
			}
		}
	});
</script>
```

也可以使用 `methods` 的方法来替换 `watch` 执行回调：

```javascript
<script>
	const app = new Vue({
		el : '#app',
		data : {
			firstName : 'a',
			lastName : 'b'
		},
		watch : {
			firstName : "watchName"
		},
        methods: {
            watchName(oldVal,newVal) {
				this.nameMap = newVal + ' ' + this.lastName;
				// 一旦 firstName 属性值发生改变，则根据 value 新值对 nameMap 属性值进行更新操作。
            }
        }
	});
</script>
```

### 深度监视

深度监视通常为设定一个对象格式，传入相关参数来指定 深度监视。

#### 语法

```javascript
data : {
    todos : {
        something : 'todo something...'
    }
},
watch : {
    todos : {
        deep : true, //开启深度监视
        handler(newValue,oldValue){
            this.todos = newValue;
        }
    }
}
```

作用：**对 `todos`  属性深度监视，一旦 `todos`  对象的内容发生改变，则触发 `handler`  对应的回调函数，并传入 `newValue`  新值，`oldValue`  旧值**。

#### `deep`  属性

作用：**开启深度监视**。

默认情况下，`watch`  只监视 `todos`  这个属性本身引用的变化，若是想让 `handler`  监视 `todos`  对象内部的所有属性，此时 `deep`  就派上了用处：

```javascript
watch : {
    todos : {
        deep : true, //开启深度监视
        handler(newValue,oldValue){
            this.todos = newValue;
        }
    }
}
```

##### 监视嵌套属性

`deep`  的意思是深入观察，监听器会一遍遍往下遍历，给对象的所有属性都添加上 `watch` 监听器，但这样性能开销就非常大了，任何修改 `todos`  里面任何一个属性都会触发这个 watch 监听器里的 `handler`  回调，因此可以使用字符串形式设定监听：

```javascript
watch : {
    'todos.something' : {
        handler : function (newValue,oldValue){
            this.todos.a = '123';
        }
    },
    'todos.some'(newValue,oldValue){
        this.todos.some = newValue;
    }
}
```

> 只监听 `todos`  内部的 `something`  属性，当 `something`  属性值发生变化时，执行 `handler`  回调函数。

#### `handler` 回调

作用：**当监视的属性发生值变化时，`handler`  回调函数执行**。

#### `immediate` 属性

作用：**watch 有一个特点：最初绑定的时候是不会执行 `handler`  回调的，只有当监视的属性发生值变化时才会执行，若想让 watch 在最初绑定的时候就执行一次 `handler`  回调，可以设定 `immediate`  属性为 `true` ，表示立即执行**。

```javascript
watch : {
    todos : {
        deep : true, //开启深度监视
        handler (newValue,oldValue){
            this.todos = newValue;
        },
        immediate : true
    }
}
```



### $watch(attr,func) 方法

描述：**Vue 实例提供的一个实例方法，用于监视某个属性值的变化，并加以更新操作**。

> 注：`new Vue()` 实例的每个属性/方法都以 `$` 为开头命名。

#### 语法

```javascript
vm.$watch('<attr>',function (newValue,oldValue){
    //更新操作...
});
```

#### 参数说明

- **`attr` ：监视属性**
  - `person`  ： 监视 `person`  属性值的变化
  - `person.name`  ：监视 `person.name`  属性的变化
- **`function (newValue,oldValue){}` ：更新回调**。当 `attr`  属性值发生改变时，触发该回调函数。
  - `newValue` ：更新值
  - `oldValue`：旧值

作用：与 `watch`  属性一致，监听某个属性值的变化，并加以更新操作，所有与之涉及绑定到的属性值都会随之一起更新。

注意：**第二个参数一定为 `function(){}`  实体函数，不能为 `()=>{}`  匿名函数，因为匿名函数的 `this`是指向上一层作用域。**

示例：

```html
<div id="app">
	姓：<input type="text" v-model="firstName"><br/>
	名：<input type="text" v-model="lastName"><br/>
	组合2：<input type="text" v-model="nameMap2">
</div>

<script>
	const app = new Vue({
		el : '#app',
		data : {
			firstName : 'a',
			lastName : 'b',
			nameMap2 : ''
		}
	});

    //监视 firstName 属性值的变化，传入新值 value
	app.$watch('firstName',function (value){
		this.nameMap2 = value + ' ' + this.lastName;
	});

    //监视 lastName 属性值的变化，传入新值 value
	app.$watch('lastName',function (value){
		this.nameMap2 = this.firstName + ' ' + value;
	});
</script>
```

### $unWatch() 注销 

默认情况下，Vue 定义的组件在跳转路由到指定页面后，其内的 `watch`  监听器会自动销毁，但是若想手动销毁 `watch` ，可以使用以下方式来实现：

```javascript
const unWatch = vm.$watch('todos.something',function (newValue,oldValue){
    this.todos.something = newValue;
});
unWatch();
```

- **`vm.$watch()`  方法会返回一个值，也就是 `unWatch()` ，该方法专门用于销毁 `watch`  监听器**。 

## class 和 style 样式绑定

### 描述

在某些应用模块中，某个别的元素的样式可能会是随着用户的操作而动态变化的。而 对此情况的解决是通过 `切换 class 类名`来实现。

而在 Vue 中也为元素操作 提供了 `class`  类名的动态绑定语法。

### class 动态绑定

#### :class 指令

##### 语法

```html
<p :class="<className>"></p>
```

作用：**动态绑定一个/多个类名以实现元素的 动态样式效果**。

参数：

- `className` ：`new Vue()` 实例中的一个属性，指示了一个/多个类名。

> 后面可以通过 `methods`  为元素绑定监听事件来实现对 `className`  属性的动态赋值，以 切换 class 类名。

注：**`:class` 为动态类名，后期可动态修改；`class` 为固定类名，一般不修改。**

`className`  类名参数可以是以下属性值：

##### class 字符串

若 `className`  为字符串，则代表为元素赋予一个 `class`  类样式：

```html
<style>
	.aClass { color: red; }
</style>
<div id="app">
    <p :class="a">字符串</p>
    <button @click="toggle">切换样式</button>
</div>

<script>
    const app = new Vue({
        el: '#app',
        data : {
            a : 'aClass'
        },
        methods : {
            toggle () {
                //动态切换类样式
                this.a = 'bClass';
            }
        }
    });
</script>
```

> 可通过事件来动态切换类样式。

##### class 对象

```html
<p :class="{ <className>: [true/false] }"></p>
```

`className` 是事先 `style`  样式定义好的类名，为其取值 `true/false` ，代表该元素是否添加该类名。

示例：

```html
<style>
	.aClass { color: red; }
	.bClass { color: blue; }
</style>

<div id="app">
    <p :class="{ aClass : isA , bClass : isB }">对象</p>
    <button @click="toggle">切换样式</button>
</div>
    
<script>
    const app = new Vue({
        el: '#app',
        data : {
            isA : true,
            isB : false
        },
        methods : {
            toggle () {
                //动态切换类样式
                this.isA = false;
                this.isB = true;
            }
        }
    });
</script>
```

> 可在 `new Vue()` 实例中的 `data`  中指定是否开启/禁用某个类样式。

##### class 数组

```html
<div v-bind:class="[activeClass, errorClass]"></div>	
```

作用：为元素添加数组内所有类样式。

三元表达式：

```html
<div v-bind:class="[isActive ? activeClass : '', errorClass]"></div>

<div v-bind:class="[{ active: isActive }, errorClass]"></div>
```

示例：

```vue
data: {
  activeClass: 'active',
  errorClass: 'text-danger'
}

<!--渲染为：-->
<div class="active text-danger"></div>
```

### style 动态绑定

#### :style指令

作用：为元素绑定一些动态样式。

语法：

```html
<p :style="{ <styleName> : <value>,...}"></p>
<div v-bind:style="[baseStyles, overridingStyles]"></div>
```

`:style`  传入的是一个 JavaScript 对象，其中：

- `styleName` ：表示样式名。例如 `color` 。
- `value` ：则是样式值，可以为一个 `data` 属性的变量，以实现动态样式效果。

注意： **`styleName` 若是含有 `-` 符号的样式名，则采用驼峰式写法。**

示例：

```html
<div id="app">
    <p :style="{ color: activeColor, fontSize: fontSize + 'px' }">style样式</p>
    <button @click="toggle">切换样式</button>
</div>

<script>
    const app = new Vue({
        el: '#app',
        data : {
            acitveColor : 'red',
            fontSize : 10
        },
        methods : {
            toggle () {
                //动态切换类样式
                this.acitveColor = 'blue';
                this.fontSize = 30;
            }
        }
    });
</script>
```

##### 多重值

```html
<div :style="{ display: ['-webkit-box', '-ms-flexbox', 'flex'] }"></div>
```

说明：这样写只会渲染数组中最后一个被浏览器支持的值。

## 条件渲染

根据 `true/false`  的判断来决定是否 **显示/隐藏** 元素。

### v-if/v-else/v-esle-if

语法：

```html
<p v-if="[true/false]"></p>
<p v-else></p>
```

> 等价于 `if(true) {..} else if(..){} else {}`

作用：**如果 `v-if` / `v-else-if`  为 `true` ，则显示 `v-if / v-else-if`  所在的元素，否则显示 `v-else`  所在的元素。**

注：**`v-if/v-else/v-else-if`  内部是通过 移除/添加 元素的形式来控制显示/隐藏的**。

示例：

```html
<div id="app">
    <p v-if="show">成功状态1</p>
    <p v-else-if="show2">成功状态2</p>
    <p v-else>失败</p>
    <button @click="show=!show">切换</button>
</div>

<script>
    const app = new Vue({
        el : '#app',
        data : {
            show : true,
            show2 : true
        }
    });
</script>
```

#### template 共同渲染

当多个元素块是根据同一个条件来共同渲染时，可以使用 `<template>`  元素包裹，并添加 `v-if`  指令来控制这多个元素块的显示/隐藏。此时 ，` <template>`  会被视为不可见的元素，**最终的渲染结果将不包含 `<template>`  元素，仅仅是在 Vue 处理这一个元素块的时候做一个包含作用**。

示例：

```html
<div id="app">
    <!-- template 元素不会被渲染到浏览器上，但它可以作为根元素决定它包裹的 3 个元素的控制显示/隐藏 -->
    <template v-if="show"> 
        <h4>Title</h4>
        <p>Paragraph 1</p>
        <p>Paragraph 1</p>
    </template>
    <button @click="show=!show">切换</button>
</div>

<script>
    const app = new Vue({
        el : '#app',
        data : {
            show : true
        }
    });
</script>
```

#### key 管理复用元素

Vue 会尽可能高效地渲染元素，它**通常会复用页面中已有元素而非重新渲染新的相同元素**。

> 例如：
>
> **当页面上有两个 HTML 结构完全相同的 `template` 元素块，Vue 只会渲染第一个 `template` ，接下来用户更新 v-if 值的操作只会替换 `template`  中 子元素显示的内容，而不是新建元素。**
>
> 如下：

```html
<template v-if="loginType === 'username'">
  <label>Username</label>
  <input placeholder="Enter your username">
</template>
<template v-else>
  <label>Email</label>
  <input placeholder="Enter your email address">
</template>
```

> 在上面的代码中，`loginType`  将不会清除用户输入的内容，因为两个模板使用了相同的元素，`input`  在切换显示/隐藏时不会被替换掉——仅仅是替换它的 `placeholder` 值而已。

这么做虽然能让 Vue 变得非常快，但是在有些场景下却不是很适用的。

故 ，Vue 提供了一种方式来表达 "**这两个元素是完全独立的，不要复用它们**"。只需为它们添加一个 `key`  属性即可。

- `key`：**给元素设定一个唯一标识，告诉 Vue 这是独立元素，不可复用**。

```html
<template v-if="loginType === 'username'">
  <label>Username</label>
  <input placeholder="Enter your username" key="username-email">
</template>
<template v-else>
  <label>Email</label>
  <input placeholder="Enter your email address" key="email-input">
</template>
```

> 注： label 标签还是会复用，因为它没有添加 key 属性声明。

### v-show

语法：

```html
<p v-show="[true/false]"></p>
```

作用：**若取值为 `true`，则显示元素，否则隐藏元素**。

注：**`v-show`  内部是通过为元素设定 `style="display:none;"`  的形式来控制显示/隐藏的**。

示例：

```html
<div id="app">
    <p v-show="show">显示</p>
    <button @click="show=!show">切换</button>
</div>

<script>
    const app = new Vue({
        el : '#app',
        data : {
            show : true
        }
    });
</script>
```

### 对比

**`v-if` 是真正的 条件渲染，因为它会确保在切换显示/隐藏过程中，`template` 块内的事件监听器和子组件都被适当地销毁和重建**。

**`v-if`  也是懒加载 的：如果在初始渲染时条件为 false，则什么也不做——直到条件为真时，才会开始渲染 `template` 块。**

相比之下， `v-show`  就简单得多——不管初始条件是什么，元素总是会被渲染，并且只是简单的 CSS 样式切换 [display]。

性能对比：**一般来说，`v-if` 有更高的切换开销，而 `v-show` 有更高的初始渲染开销。因此，如果需要非常频繁地切换，则使用 `v-show`  比较好；如果在运行时条件很少改变，则使用 `v-if`  比较好。**如果不需要立即执行某个组件的渲染，可以使用 `v-if` 来跳过渲染它，从而使得加载速度更快一些。



## 列表渲染

### 描述

Vue 提供了类似于 `for` 循环的遍历指令 `v-for` ，通过 `v-for` 可以遍历某个数组/对象，根据数组/对象的长度来渲染出对应个数的 DOM 元素，并将数组/对象中的属性元素提取出来作为渲染的新元素的内容存在。

### v-for

`v-for` 可以对 `new Vue()` 中 `data` 的某个实例 **数组/对象** 进行**循环遍历**，并引用输出它们的属性值展示在界面中。

注：**不推荐 v-if 与 v-for 属性作用在同一个元素上， v-for 比 v-if 有更高的优先级**。

#### 数组

##### 语法

数组形式的语法有以下两种：

###### ① `in` 提取

```html
<ul>
    <li v-for="(item,index) in items" :key="index">
        <label>索引：{{ index }}</label>
    	<p>元素：{{ item }}</p>
    </li>
</ul>
```

###### ② `of` 提取

> `of` 可以替代 `in` 作为迭代符，它更符合 JavaScript 迭代器的语法。

```html
<ul>
    <li v-for="(item,index) of items" :key="index">
        <label>索引：{{ index }}</label>
    	<p>元素：{{ item }}</p>
    </li>
</ul>
```

注：**`item` 与 `index` 可以只取其一**，采用下列语法：

```html
<ul>
    <li v-for="item in items" :key="index">
        <label>索引：{{ index }}</label>
    	<p>元素：{{ item }}</p>
    </li>
</ul>
```

##### 参数说明

- `items`：被迭代的**数组对象**。
- `item`：**数组项**。
- `index`：**索引值**
- `:key` ：**强制将 index 字符串转换为 index 索引值，作为 li 元素的唯一标识**，确保每个遍历渲染出来的 li 元素都是唯一、完全独立的，不会被复用。

###### key 的用法

​	在使用每个 `v-for` 的时候都必须要添加一个 `key` 来提升性能优化，并作为元素的标注。**最好建议使用数据的 id 作为 key 值**，至于 **index 索引在动态添加的列表中是不具备唯一性的**，因为 index 索引是根据元素的个数顺序来定义的，在动态添加元素之后，`v-for` 的index 会顺移到上一位，从而导致 index 索引与 元素个体不匹配。

##### 示例

```html
<div id="app">
    <ul>
        <li v-for="(person,index) in persons" :key="index">
            <label>{{ index }}</label>
            ----
            <span>{{ person.name }} : {{ person.age }}</span>

            <button @click="deleteP(index)">删除</button>
        </li>
    </ul>
</div>

<script>
    const app = new Vue({
        el : '#app',
        data : {
            persons : [
                { name : 'Kally',age : 10 },
                { name : 'Jack',age : 13 },
                { name : 'Swith',age : 15 },
                { name : 'Bob',age : 9 }
            ]
        },
        methods : {
            deleteP (index) {
                //删除 index 指向的元素，并触发视图更新，将 persons 更新结果重新渲染到界面
                this.persons.splice(index,1);
            }
        }
    });
</script>
```

#### 数组更新检测

##### 重写方法

注意：**Vue 不会深度监视数组/对象内部的数据结构， 如果只是单纯针对数组中的元素进行操作，那么更新后的数组不会触发视图更新，只是单纯的在 Vue `data` 内存栈中修改了数组的元素内容而已**。

例如：

```javascript
methods : {
    updateP(value){
        this.persons[0] = value;
    }
}
```

> 以上代码，**Vue 本身只是监视了 persons 本身，没有监视 persons 数组内部数据结构的改变，所以不会触发视图更新**。

针对这一点，**Vue 重写了数组中一系列能修改数组内部数据的方法，在保留原功能的前提下，使得它们能触发视图更新**。

这些被封装的方法如下：

- **`push()`**
- **`pop()`**
- **`shift()`**
- **`unshift()`**
- **`splice()`**
- **`sort()`**
- **`reverse()`**

也就是说，**只有数组调用以上方法，数组本身发生了变化，才会触发视图更新**。【先调用原生，后更新视图】。

而对于其他情况，则有如下解决办法：

##### 重新赋值

面向对于**执行后会返回新数组**的方法操作如 `concat()` ，则需要通过**重新赋值**的形式才会让 Vue 内存中的数组更新。

```javascript
concatArr() {
   let arr = [100, 200, 300];
   let newArr = this.list.concat(arr); 
   //执行后返回一个新数组，并不会触发数组的视图更新，因为并没有改变 this.list 数组本身的内容
   console.log(newArr);

   this.list = newArr; //需要重新赋值，才会触发响应式
},
```

##### this.$set(arr,index,value)

> 作用：**向当前 Vue 实例中某个属性修改/插入值**。通常用于数组下标成员的值更新。

场景：若要**对数组的下标进行修改值**，则不会触发视图更新，因为**数组下标的成员在 Vue 内部不是响应式**的。

解决办法是通过 **this.$set() 方法来让该数组下标的成员变为响应式的**。

语法：

```javascript
this.$set(this.arr,0,10);
```

> 参数：**this.$set(<要修改的数组>、<下标>、<要修改的值>)**

示例：

```vue
<template>
  <div>
    <ul>
      <li v-for="item,index in list" :key="index">{{item}}</li>
    </ul>

    <button @click="list.push(8)">push</button>
    <button @click="list.reverse()">reverse</button>

    <button @click="concatArr">concat</button>
    <button @click="findAndUpdate">findAndUpdate</button>
  </div>
</template>

<script>
  export default {
    name: 'ArrayDemo',
    data() {
      return {
        list: [1, 2, 3, 4, 5, 6, 7]
      }
    },
    methods: {
      concatArr() {
        let arr = [100, 200, 300];
        let newArr = this.list.concat(arr); 
        //执行后返回一个新数组，并不会触发数组的视图更新，因为并没有改变 this.list 数组本身的内容
        console.log(newArr);

        this.list = newArr; //需要重新赋值，才会触发响应式
      },
      findAndUpdate() {
        // this.list[0] = 500; 
        /* 直接对数组的某个下标成员更新值是不会触发 Vue 的响应式。这是由于 JavaScript 的限制。
          需要通过 this.$set() 来手动响应式。 */

        this.$set(this.list, 0, 500); //手动插入一个值，让该值变为响应式的，便可以触发视图更新。
      }
    }
  }
</script>
```



#### 对象

##### 语法

```html
<ul>
    <li v-for="(value,key,index) in items" :key="index">
        <label>索引：{{ index }}</label>
        <p>属性名：{{ key }}</p>
    	<p>属性值：{{ value }}</p>
    </li>
</ul>
```

作用：遍历 items 对象的属性并输出。

##### 参数说明

- **`value` ：对象的属性值**
- **`key`：对象的属性名**
- **`index`：每次遍历的 `index` 索引值**

##### 示例

```html
<div id="app">
    <ul>
        <li v-for="(value,key,index) in smoke" :key="index">
            <label>烟品：</label>
            <p>
                编号：{{index}}---
                <span>{{ key }} : {{ value }}</span>
            </p>
        </li>
    </ul>
</div>

<script>
    const app = new Vue({
        el: '#app',
        data: {
            smoke: {
                name: '大前门',
                price: 8,
                color: 'lightgreen',
                englishName: 'DAQIANMEN',
                smokeNumber: 20
            }
        }
    });
</script>
```

#### 对象更新检测

Vue 规定只有在 `data` 属性中声明的变量才是响应式的（能触发视图更新），如果是在运行期间为 `data` 中的对象添加了成员，那么该成员是不会触发视图更新的。

解决办法：

##### 重新赋值

可以为 `data` 中的对象进行重新赋值，以达到替换原本定义在 Vue 中响应式队列的 obj 变量的栈引用来实现动态添加成员。

```vue
<template>
  <div>
    {{obj}}
    <button @click="addAttr">addAttr</button>
  </div>
</template>

<script>
  export default {
    name: 'ArrayDemo',
    data() {  return {  obj: { name: 'Jack', age: 18 } } },
    methods: {
      addAttr() {
        // this.obj.height = 180; //运行期间添加的 height 是无法推入到 Vue 中 Watcher 检查的。

        // 通过重新赋值，替换原本定义在 Vue 中响应式队列的 obj 变量的栈引用来实现动态添加成员
        this.obj = {
          ...this.obj,
          height: 180
        }
      }
    }
  }
</script>
```

##### this.$set(obj,name,value)

> **Vue 对于数据的双向数据绑定是在一开始渲染时进行初始化的，后继新增的属性 Vue 是不会自动添加响应式**，这时候就需要 `$set()` 方法来手动为新增的属性添加响应式，使其拥有 `get()`、`set()` 方法。

作用：**向 Vue 的响应式队列添加一个属性，对该属性进行双向数据绑定。**

参数：

- **`obj`：要修改的变量**
- **`name`：要添加的属性名**
- **`value`：属性值**

```vue
<template>
  <div>
    {{obj}}
    <button @click="addAttr">addAttr</button>
  </div>
</template>

<script>
  export default {
    name: 'ArrayDemo',
    data() {  return {  obj: { name: 'Jack', age: 18 } } },
    methods: {
      addAttr() {
        // this.obj.height = 180; //运行期间添加的 height 是无法推入到 Vue 中 Watcher 检查的。
          
        // 手动添加为响应式成员，触发视图更新
        this.$set(this.obj, 'height', 180);
      }
    }
  }
</script>
```



#### 数值

也可以使用 ` 数值` 来充当迭代对象，**Vue 会将数值从小到大依次迭代出数值内容**。

语法：

```html
<ul>
    <li v-for="n in 10" :key="n">
		{{ n }} <!--1 2 3 4 5 6 7 8 9 10-->
    </li>
</ul>
```

#### v-for 的更新原理

在原生 JavaScript 语言底层当中，当一个数组变量更新了内部成员之后，往往会重新赋值，将原来的全部数组成员都替换一遍。

而这样的操作行为在与用户互动的页面上是非常频繁的，对于基于 **双向数据绑定 **概念实现的框架项目是非常消耗性能的。

于是便衍生出了**虚拟 DOM （Virtual DOM）**的概念，它是针对于数据状态频繁更新的一种性能优化方案。

> 虚拟DOM：==**一种以对象形式描述真实 DOM 结构的画像数据，体现为 树 tree 结构**==。

##### 底层逻辑

以 `v-for` 循环渲染数组为例，起初 `v-for` 会按照 Vue 一开始根据原数组给出的虚拟 DOM 结构渲染出真实 DOM 在页面上展示。

在运行过程中，一旦用户发生更新行为；**Vue 内部会先根据更新后的数组画出一份新虚拟 DOM 树结构，再与一开始的旧虚拟 DOM 树结构进行对比，通过执行 `diff` 算法，对比并标记出哪些部分是可以复用的，哪些部分是需要更新的**，到最后 render 渲染阶段只需要对那些标记为不可复用的虚拟 DOM 结构渲染为真实 DOM，`v-for` 就地更新即可。

如图：

![](media/v-for 更新底层逻辑.png)

### 虚拟DOM

渲染 DOM 是浏览器中非常消耗性能的一项工作。在运行过程中，频繁操作 DOM 势必会引起大量的重排和重绘 Repaint，从而引发了一系列的性能问题。

为尽量减少操作 DOM 结构从而优化页面性能，从最开始便由 React 引入了虚拟 DOM (Virtual DOM) 的概念。

虚拟DOM：**本质上是一个描述真实 DOM 信息（节点属性、内容、成员关系等）的 JavaScript 对象。它以对象的形式描述一个 DOM 的结构与关系并组成一个与真实 DOM 结构类似的 DOM Tree 树**。

- 虚拟DOM的目标是通过配合 diff 算法 在内存中对比变化部分，然后给真实 DOM 打补丁【更新】。 

> 真实DOM结构：
>
> > 目标：在 document 对象上，渲染到浏览器上显示的标签。
>
> ![](media/真实DOM结构.png)

> 虚拟DOM结构：
>
> ![](media/虚拟DOM结构.png)

#### 为什么不直接使用真实 DOM 对比？

之所以不直接使用真实 DOM Tree 来做对比操作，是因为浏览器封装的 DOM API 中对每个转化的 HTML 标签都默认初始化了至少 297 个属性。这意味着当使用两份 DOM Tree 进行对比，每个 DOM 都要进行至少 297 次的遍历对比，且因为含有父子关系，再加上递归等操作，这反反复复在性能上并没有多大的提升，所以采用属性个数更少的虚拟 DOM 来做算法对比是最高效的行为。

简而言之，**真实 DOM 属性过多，遍历太耗时，不利于性能提升**。

### diff 算法

**`diff` (different) 算法** 是一套用于新旧虚拟 DOM Tree 比较不同的算法。通过 diff 算法找出新旧两份虚拟 DOM Tree 之间的不同并将它们进行替换、删除等操作。

`diff` 算法会首先进行：

#### 根节点-同级比较

- **根元素变了，整个  DOM 树 直接删除重建**

![](media/diff 算法-同级比较1.png)

- **根元素不变，属性改变则更新属性**

![](media/diff 算法-同级比较2.png)



#### 有无 key ?

当使用数组循环渲染一组数据，在运行过程中动态更新了数组成员时，对于有 key 和无 key 的对比计算是截然不同的。

- `diff` 算法的核心原则：**能复用则复用，实在不能复用才更新**。 

基于这个理念，Vue 为标签提供的 **`key` 属性也是用于标记某个标签是否可复用**。

概念：**`diff` 算法在执行对比时，`diff` 算法并不会关心某个区域内的 DOM 节点之间是否有关联，每个 DOM 节点之间是互相独立的，只看是否可复用**。

`diff` 算法分 2  种情况：

#### 无 key 情况

- **当 DOM 节点没有定义 key 属性时，则==判断新旧虚拟 DOM 的节点内容是否一致==，最大限度尝试就地修改 / 复用相同类型的元素**。 

比如以下示例：

```vue
<template>
  <div>
    <ul>
      <li v-for="item,index in list">
        {{item}}
        <input type="text">
      </li>
    </ul>

    <button @click="addIndex">addIndex</button>
  </div>
</template>

<script>
  export default {
    name: 'KeyDemo',
    data() {
      return {
        list: ['一', '二', '三'],
      }
    },
    methods: {
      addIndex() {
        this.list.splice(1, 0, '四')
      },
    }
  }
</script>
```

> 当点击了按钮之后，会是如下结果：
>
> ![](media/diff 算法-无key情况.gif)
>
> 可以发现，当事先在 input 中输入了 123 对应源数组 `['老大','老二','老三']`  列表之后，再往数组中添加了一个 '新来的'，发现新成员对应 input  位置中的数据并不会变化。
>
> 这正是因为 `diff` 算法的复用原则导致，看下图：
>
> ![](media/v-for 更新底层逻辑2.png)
>
> 计算过程：
>
> - 同级比较根节点不变，往下判断子节点。循环遍历数组发现前三个 li 的 DOM 不变，直到第四个 li 往后添加一个新的。只不过因为数组渲染的字符串变了，就会往后顺延，导致了第二个 li 开始，显示的数据发生了变化。
> - 而之所以 input 的位置没有变化是因为 input 根据数组进行 for 循环，单对于 input 来说**它不会关注数组内的值，只会关注数组的长度**，因为 **diff 算法检查到它们并没有差异，所以便不会更新这几个 Input，而是让它们原地复用**。

没有 key 判断新旧虚拟DOM 的两个节点内容是否一致；有 key 则基于 key 属性来比较新旧虚拟 ODM，没有 key 的节点会被移除。

#### 有 key 情况

- **当 DOM 节点定义了 key 属性时，则==判断新旧虚拟 DOM 的节点 key 是否一致==，不一致则根据数据更新，否则原地复用，同时移除 key 不存在的元素**。

注意： ==**key`一定要是唯一且不重复的字符串或数值，否则无效**==。

##### key 为索引

注意：**如果给定 `key` 的值是数组下标 index，那相当于没给，执行的结果还是与无 key 的情况一样。唯一的作用是可以防止 eslint 检测报错**。

原因：这是因为当数组长度发生变化，`v-for` 重新渲染时，`diff` 算法并不关心数组的内容变化，而是看 key 的值是否一致，那新旧虚拟 DOM 节点还是会按照数组的索引顺序进行对比，由于没有可以唯一性的对比，从而无效。

如下所示：

![](media/diff 算法-有key情况-key为索引.png)

> 由上图可以看出，新旧两份虚拟 DOM 之间，都是根据数组的索引长度来赋值 key，那么只会在最后一个添加 li，前 n 项永远都会是一致的，所以无法根据新数组的数据检测出某个 li 是否需要发生更新。导致到最后是根据数组的内容来相应赋值更新。

##### key 为 id

- **当 `key` 为唯一且不重复的 `id` 值时，相当于给了每个 DOM 节点唯一的标记。`diff` 算法在计算过程中有了唯一判断的依据，便可以通过每个 DOM 节点的 `key` 结合更新后的数组数据来判断是否可复用**。

示例：

```vue
<template>
  <div>
    <ul>
      <li v-for="item in list" :key="item.id">
        {{item.name}}
        <input type="text">
      </li>
    </ul>

    <button @click="addIndex">addIndex</button>
  </div>
</template>

<script>
  export default {
    name: 'KeyDemo',
    data() {
      return {
        list: [
          { id: 50, name: '老大' },
          { id: 31, name: '老二' },
          { id: 10, name: '老三' },
        ],
      }
    },
    methods: {
      addIndex() {
        this.list.splice(1, 0, { id: 19, name: '新来的' })
      },

      arr: ['老大','新来的','老二','老三']
      
    }
  }
</script>
```

> 执行结果：
>
> ![](media/diff 算法-有key情况-key为id.gif)

如图所示：

![](media/diff 算法-有key情况-key为id.png)

#### 小结

`diff` 算法的执行步骤：

- **根元素**
  - **改变：删除当前 DOM 树重新建立**
  - **未变、属性改变：更新属性**
  - **未变、子元素/内容改变：**
    - **无 key：就地更新**
    - **有 key：按 key 比较更新**



## 事件处理

### 事件绑定

Vue 通过 `页面指令`  为元素绑定一个事件，并传入对应的回调函数。

#### 语法

事件绑定有两种语法：

`v-on`：

```vue
<button v-on:[name]="callback"></button>
```

`@`：

```html
<button @[name]="callback"></button>
```

- **`v-on`  和 `@`  修饰符都有相同的作用，用于为元素绑定一个指定的事件监听**。

注意：**Vue 中的`v-on`  和 `@`   事件都是 DOM 0级监听器，即 `onclick`**。

##### 动态事件绑定

借助 `v-bind` 的语法，Vue 除了动态参数绑定之外，还提供了 `动态事件绑定` 的功能，与 `:[]` 一致。

```vue
<button @[event]="callback" :[attr]="operate">click me</button>

<!--<button type="submit">click me</button>-->

data() {
   return {
      event: 'focus',
      attr: 'type',
      operate: 'submit'
    }
  },
```

#### 事件回调

事件监听绑定的回调可以是一段 JavaScript 代码，也可以是一个事先定义好的回调函数。

事件回调可以传入参数，也可以直接指定函数名：

> 表达式，仅限于一条表达式

```vue
<button @click="count++"></button>
```

> 不传入参数

```html
<button @click="login"></button>
```

> 传入自定义参数

```html
<button @click="login('username')"></button>
```

注：事件回调可定义在 `data`  属性，也可定义在 `methods` 回调存储中

##### $event 事件对象

描述：**当前触发事件的对象**。

- **不传入参数时，默认 Vue 会给事件回调传入一个 `$event`  事件对象**：

```html
<button @click="login"></button>

<script>
	new Vue({
        el : '#app',
        data : {
            login (event) {//默认传入一个事件对象
				console.log(event.target); // button 元素                
            }
        }
    });
</script>
```

- **若传入多个参数，需显式声明为 `$event` 表示为事件对象，且可在随意位置**  ：

```html
<button @click="login('name',$event)"></button>

<script>
	new Vue({
        el : '#app',
        data : {
            login (name,event) {//默认传入一个事件对象
				console.log(name,event.target); // name,button 元素                
            }
        }
    });
</script>
```

### 事件修饰符

在原生 JavaScript DOM 编程中，元素的事件触发存在着一些问题与行为，例如嵌套元素的`事件冒泡`，及`阻止默认行为`。

这在原生 JavaScript 的事件编程中，也有对应的解决方案，即 `e.stopPropagation()`  / `e.preventDefault()` 。

而 Vue 为了秉承尽量无 DOM 操作的原则，特别在 ` 事件绑定指令`  上添加了针对的 `事件冒泡`  修饰符和 `阻止默认行为` 修饰符：

#### .capture 启用事件捕获

描述：遵循 DOM 2级监听器 的事件捕获机制 （addEventListener），当嵌套元素定义相同事件时，由顶层元素向下传递事件。

##### 语法

```html
<div v-on:click.capture="doThis">
	<div v-on:click="check"></div>
</div>
```

> 当用户点击时，先执行 `doThis` ，再执行 `check`。即 > 事件捕获 -> 目标元素。
>
> > 在存在嵌套元素同时定义了同一个类型的事件时。
> >
> > ​      默认开启 DOM2级监听器的事件冒泡机制，即触发子元素事件的同时向上依次冒泡给顶层父元素来接受处理，这时候可以为父元素开启事件捕获来处理
> >
> > ​      只有当子元素开启停止冒泡行为时，才会只触发子元素事件，而不会冒泡上去

#### .stop 阻止事件冒泡

描述：嵌套元素中，父元素的事件触发范围【例如：点击事件】会包裹着它的子元素，这样，当用户点击子元素触发点击事件时，对应的父元素的点击事件也会触发，从而导致事件触发由下层冒泡到上层。

##### 语法

```html
<button @click.stop="login"></button>
```

作用：**阻止 `button`  元素的 `login` 回调事件冒泡**。

> 当然，用原生 JavaScript 也是可以的：
>
> > W3C：
> >
> > ```javascript
> > methods : {
> >     login(event) {
> >         event.stopPropagation();
> >     }
> > }
> > ```
> >
> > IE :
> >
> > ```javascript
> > methods : {
> >     login(event) {
> >         event.cancelBubble = true;
> >     }
> > }
> > ```

示例：

```html
<div id="app">
	<div style="width: 200px;height: 200px;background-color: red;" @click="test1">
		<div style="width: 100px;height: 100px;background-color: blue" @click="test2" @click.stop="test2"></div>
	</div>
</div>

<script>
	new Vue({
		el : '#app',
		methods : {
			test1 (){
				alert('outer');
			},
			test2 (){
				alert('inner');
			}
		}
	});
</script>
```

#### .prevent 阻止默认行为

描述：阻止 `event`  事件对象的默认行为，例如，定义点击事件，阻止默认行为后，变为不可点击。

##### 语法

```html
<button @click.prevent="login"></button>
```

作用：**阻止 `button`  元素定义的 `click` 事件的默认行为**。

> 当然，用原生 JavaScript 也是可以的：
>
> > W3C：
> >
> > ```javascript
> > methods : {
> >     login(event) {
> >         event.preventDefault();
> >     }
> > }
> > ```

##### 串联写法

Vue 提供的事件修饰符可以链式写法来定义：

```html
<div>
	<button @click.stop.prevent="login">
        登录
    </button>
</div>
```

##### 简化写法

**由于 Vue 提供的事件修饰符相当于 DOM 事件处理时执行的一条语句**，所以，在为元素绑定事件的同时只定义事件修饰符而不给定回调，也可以做到对应的事件处理功能。

例如：阻止表单提交的默认行为：

```html
<form v-on:submit.prevent></form>
```

> 以上语句没有给定回调函数的进一步处理，但可以直接做到阻止表单的默认提交行为。

#### .passive 不阻止默认行为

Vue 给`addEventListener` 中的 `passive` 选项提供了 `.passive` 修饰符。

```html
<div v-on:scroll.passive="onScroll">...</div>
```

作用：**提前告诉浏览器不阻止事件的默认行为。**

> 使用 `.passive` 修饰符能极大提升移动端的性能。
>
> 注意：**不要把 `.passive` 和 `.prevent` 修饰符一起使用，否则浏览器会报错。因为 `.passive`与 `.prevent` 作用相反，会造成冲突。**

##### 原理

-  **`.passive`  修饰符还是会执行事件指定的回调函数（默认方法）**，之所以还会有阻止事件默认行为的说法原因是：

> 浏览器默认只会在内核线程执行到 `addEventListener` 事件监听器指向的 JavaScript 代码时，才会知道函数内部是否会调用 `e.preventDefault()` 方法来阻止事件的默认行为，所以浏览器本身无法对频繁触发事件的业务场景进行优化。由于浏览器的这个默认行为， 使得用户的手势事件无法快速产生出结果，会导致页面无法快速执行滑动逻辑，从而造成页面卡顿。
>
> 简单点说：**每次事件触发，浏览器都会执行一遍事件回调函数，在回调函数中检查是否有 `e.preventDefault()` 阻止该次事件的默认行为，性能消耗较大，而给定 `.passive` 则是告诉浏览器不需要额外去执行回调函数来检查了，我们并没有使用 `e.preventDefault()` 阻止此次默认行为**。
>
> 这种优化场景下，**一般应用 滚动、手势等频繁触发的事件中。因为在滚动监听过程中，移动每个像素都会产生一次事件，浏览器每次都会用内核线程去查询是否有 `e.preventDefault()` 而导致页面卡顿。通过 `passive` 提前告知浏览器将内核线程查询的动作跳过，从而大大提升滑动的流畅度**。

#### .self 目标事件

描述：**只有当 `event.target`  是当前元素本身时才会触发处理函数**。

即**不是子元素向上冒泡传递过来的，而是用户准确地点击在了元素本身的情况**。

##### 语法

```html
<div v-on:click.self="doThat"></div>
```

等价于：

```javascript
if (event.target !== event.currentTarget) return
```

##### 书写顺序

使用修饰符时，顺序很重要；因为代码会以书写的顺序执行。

因此，**用 `v-on:click.prevent.self`  会阻止所有的点击，而 `v-on:click.self.prevent`  只会阻止对元素自身的点击**。

#### .once 单次触发

描述：**只会触发一次事件**。

##### 语法

```html
<div v-on:click.once="doThis"></div>
```

注：**`.once` 修饰符还能被用到自定义的组件事件上**。

#### `.native` 原生事件

作用：为子组件添加 .native 表示为子组件的根元素添加原生事件，而不是为子组件的实例添加事件；这样在作用域的角度下，就能拿到父组件的回调进行使用。相当于事件委托

可以理解为：**在父组件的作用域上，为子组件绑定事件，并调用父组件定义的回调方法**。

示例：

> 父组件为子组件委托绑定事件：

```vue
	<div id="app">
        <el-form></el-form>
    </div>
    <script>
		// 创建一个子组件
        Vue.component("el-form", {
          template: `<div class="form-box">
              <el-button @click.native="add"></el-button>
            </div>`,
          data() {
            return {};
          },
          methods: {
            add() {
              console.log("添加");
            },
          },
        });

        Vue.component("el-button", {
          template: `<button class="btn">按钮</button>`,
        });
    </script>
```

> 子组件自己定义事件：

```vue
	<div id="app">
        <el-button></el-button>
    </div>
    <script>
        Vue.component(`el-button`,{
            template: `<button @click="onCLick">Click Me</button>`,
            methods: {
                onCLick: ()=> {
                    console.log('me');
                }
            }
        });

        const vm = new Vue({
            data: {}
        }).$mount('#app');
    </script>
```



#### 原理

> `addEventListener()` 有 3 种语法：
>
> ```javascript
> addEventListener(type, listener)
> addEventListener(type, listener, options)
> addEventListener(type, listener, useCapture)
> ```
>
> 原理：`v-on` 对应 `addEventListener()` 建立事件监听器，Vue 提供的事件修饰符都对应设置 `addEventListener()` 的第三个参数 `options` 的 4 个属性：
>
> ```javascript
> addEventListener(type, listener, options)
> 
> /*
> options: {
> 	captrue: Boolean, // 是否启动事件捕获
> 	once: Boolean, // 执行触发一次之后便销毁
> 	passive: Boolean, // 是否一直执行 e.preventDefault() 
> 	signal: Object
> }
> */
> ```
>
> ```javascript
> addEventListener(type, listener, useCapture = true)
> 
> /* 等价于 */
> addEventListener(type, listener, {
>     capture: true
> })
> ```
>
> MDN 文档：https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#parameters

### 键盘按键修饰符

在原生 DOM 的 `keyup `事件中，通常会判断用户按下的键及对应的 `keyCode` 值，并做出相应处理。

如：

```javascript
test8 (e){
    if(e.keyCode == 13) { //如果按下的键是 Enter 回车键
        alert(e.target.value); //输出对应目标元素的值
    }
}
```

#### 语法

Vue 专门为这段判断代码简化了定义，直接通过 ` 页面指令` 的形式来实现。

有两种方式，

##### `keyCode` 方式：

```html
<input type="text" @keyup.13="test"/>
```

##### 别名方式：

```html
<input type="text" @keyup.enter="test"/>
```

注：`test`  为 `keyup` 事件回调。

###### 别名列表

Vue 支持的别名列表如下：

- `.enter` ：回车键
- `.delete` ：删除键
- `.tab` ：Tab 键
- `.esc` ：ESC 退出键
- `.space` ：空格键
- `.up` ：方向 ↑ 键
- `.down`：方向 ↓ 键
- `.left`：方向  ← 键
- `.right`：方向 → 键

###### 别名设置

可以通过全局变量 `config` 来设置自定义按键别名：

```javascript
Vue.config.keyCodes.f1 = 112;

//可以使用 v-on:keyup.112 = ""
```

#### Vue.config.keyCodes 全局键位

作用：**为 `v-on` [keyup、keydown、keypress...] 键盘事件自定义全局键位别名**。避免键位冲突。

```javascript
// 自定义全局键位别名
Vue.config.keyCodes = {
  /**
   * - 1、一些特殊键位是使用 2 个 keyCode 组成的，例如 、，则需要 [] 数组来定义包含
   * - 2、定义多个值的响应，也可使用 [] 数组包含来匹配 keyCode
   */
  enter: [229, 220],
  'back-space': 107, // 不可使用驼峰式写法
  add: 8
}
```

使用：

```vue
<input type="text" @keyup.enter.add.back-space="keyUpHandle" />
```

### 系统修饰键

​	修饰键：**指通过系统按键与其他按键一起组合完成的某些特定操作**，例如 `Ctrl+C` 。

Vue 中，可以通过如下修饰符来实现仅在按下相应按键时才触发鼠标或键盘事件的监听器：

- **`.ctrl`**
- **`.alt`**
- **`.shift`**
- **`.meta` ：Windows 键**

> 即 `.ctrl` 按下之后，可以再点击鼠标/键盘上任意键来触发对应事件监听。

注意：在 `keyup` 事件中， **`.ctrl` 等修饰键必须保持处于按下状态**，只有在按住 `Ctrl`  的情况下，释放其他按键，才会触发 `keyup.ctrl`  。

示例：

```html
<div id="app">
	<div style="width: 200px;height: 200px;background-color: red;" @click.ctrl="test1">
		<div style="width: 100px;height: 100px;background-color: blue" @click.ctrl="test2"></div>
	</div>
</div>

<script>
	new Vue({
		el : '#app',
		methods : {
			test1 (){
				alert('outer');
			},
			test2 (){
				alert('inner');
			}
		}
	});
</script>
```

#### `.extract` 精确修饰符

Vue 的修饰键存在一个问题：**用户不仅按下了事件触发定义的修饰键，还按下了其他不同的键，事件一样会被触发**。

如：

```html
<!-- 用户按下 enter 和 ctrl 键的同时，又按下 alt 或其他按键时，onClick 事件一样会被触发 -->
<button v-on:enter.ctrl="onClick">A</button>
```

为此，Vue 新增了一个 `.extract` 修饰符，用于**精确的保证有且仅有按下了 事件修饰符 对应的按键才会触发事件监听**。

如：

```html
<!-- 有且只有鼠标按下 且 Ctrl 被按下的时候才触发 -->
<button v-on:click.ctrl.exact="onCtrlClick">A</button>
```

也可单独定义：

```html
<!-- 没有任何系统修饰符被按下的时候才触发 -->
<button v-on:click.exact="onClick">A</button>
```

### 鼠标按钮修饰符

如下：

- `.left`
- `.right`
- `.middle`

描述：只有**当鼠标对应的左、右、中键按下时触发事件**。

示例：

```html
<div style="width: 200px;height: 200px;background-color: red;" @click.middle="test1"></div>

<script>
	new Vue({
		el : '#app',
		methods : {
			test1 (){
				alert('outer');
			}
		}
	});
</script>
```

注：若为鼠标右键，则先触发事件监听，再执行鼠标右键默认的行为【打开功能目录】。

### 为什么在 HTML 中监听事件？

你可能注意到这种事件监听的方式违背了关注点分离 (separation of concern) 这个长期以来的优良传统。但不必担心，因为所有的 Vue.js 事件处理方法和表达式都严格绑定在当前视图的 ViewModel 上，它不会导致任何维护上的困难。实际上，使用 `v-on` 有几个好处：

1. 扫一眼 HTML 模板便能轻松定位在 JavaScript 代码里对应的方法。
2. 因为你无须在 JavaScript 里手动绑定事件，你的 ViewModel 代码可以是非常纯粹的逻辑，和 DOM 完全解耦，更易于测试。
3. 当一个 ViewModel 被销毁时，所有的事件处理器都会自动被删除。你无须担心如何清理它们。

## 表单输入绑定

### 基础用法

#### 描述

在 Vue 实例应用中，可以通过 `v-model` 指令在表单 `<input>`、`textarea`、`<select>` 输入控件元素上创建双向数据绑定。它会根据控件类型自动选取正确的方法来更新元素。它负责监听用户的输入事件以更新数据。

> 注：**v-model 是双向数据绑定（视图更新数据源、数据源更新视图），v-bind 是单向数据绑定（数据源更新视图，视图不可更新数据源）**。

注：**`v-model`  会忽略所有表单元素的 `value`、`checked` 、`selected`  属性的初始值而总是将 Vue 实例的数据作为数据来源，所以在使用`v-model` 定义表单控件输入值时，应该在 `new Vue()` 实例中的 `data`  选项中声明初始值**。

`v-model`  在内部为不同的输入元素使用不同的 `value` 值属性并抛出不同的事件：

- `text`  和 `textarea`  元素使用 `value` 属性和 `input` 事件
- `checkbox`  和 `radio` 元素使用 `checked` 属性和 `change` 事件
- `select`  元素使用 `selected`  属性和 `change`  事件

#### 自动收集数据

在表单中使用 `v-model`  可以实现 `自动收集数据` 的效果，它存在于 Vue 实例的 `data` 属性中。

示例：

```html
<div id="app">
    <form action="#" method="post" @submit.prevent="login">
        <div>
            姓名：<input type="text" v-model="username">
        </div>
        <div>
            密码：<input type="password" v-model="pwd">
        </div>
        <div>
            性别：
            <input type="radio" id="female" value="女" v-model="sex">
            <label>女</label>
            <input type="radio" id="man" value="男" v-model="sex">
            <label>男</label>
        </div>
        <div>
            爱好：
            <input type="checkbox" id="basketball" value="basketball" v-model="hobby">
            <label>篮球</label>
            <input type="checkbox" id="football" value="football" v-model="hobby">
            <label>足球</label>
            <input type="checkbox" id="pingpangball" value="pingpangball" v-model="hobby">
            <label>乒乓球</label>
        </div>
        <div>
            <label>城市：</label>
            <select v-model="cityId">
                <option :value="city.id" v-for="(city,index) in citys" :key="index">{{city.name}}</option>
            </select>
        </div>

        <div>
            <label>介绍：</label>
            <textarea v-model="desc" cols="30" rows="10"></textarea>
        </div>

        <div>
            <input type="submit" value="注册">
        </div>
    </form>
</div>

<script>
    const app = new Vue({
        el: '#app',
        data : {
            username : '',
            pwd : '',
            sex : '女',
            hobby : ['football'],
            citys : [
                { id : 0, name : '请选择' },
                { id : 1, name : '北京' },
                { id : 2, name : '上海' },
                { id : 3, name : '广州' }
            ],
            cityId : '1',
            desc: ''
        },
        methods : {
            login() {
                console.log(this.username,this.pwd,this.sex,this.hobby,this.citys,this.desc);
            }
        }
    });
</script>
```

##### checkbox 复选框

```vue
<input type="checkbox" v-model="check" true-value="yes" false-value="no">
<input type="checkbox" v-model="check" true-value="yes" false-value="no">
<input type="checkbox" v-model="check" true-value="yes" false-value="no">

<!-- 输出一个数组 check: [yes,yes,no] -->
```

说明：默认情况下，`checkbox` 复选框选中与未选中的值是 `true` 和 `false`，**Vue 专门提供了 `true-value` 和 `false-value` 来规定 `checkbox` 复选框选中与未选中之后的自定义值**。

- true-value：选中的值
- false-value：未选中的值

###### vm.toggle

每个选中的实例

#### @submit 

描述：表单提交事件。

语法：

```html
<form action="" method="" @submit="login" >
	...    
</form>
```

作用：当点击提交按钮时，触发 `login` 事件，并作出相应处理。

过程如图：

![](media/v-model 表单自动收集数据.png)

### 修饰符

#### `.lazy` 

描述：在默认情况下， `v-model`  会在每次 `input` 输入事件触发后将 `<input>` 输入框的值与数据进行同步。

> 也就是，在用户输入的时候就更新 `new Vue()` 实例  中 `data`  属性对应的数据。【**边输入，边同步**】

- 可以通过添加 `.lazy`  修饰符，从而**变为在 `change` 事件触发之后再进行同步**。

> 即，等**用户输入完毕，离开 `<input>` 控件之后，再更新 `data`  属性中对应的数据**。【**输入完毕，再同步**】

示例：

```html
<input type="text" v-model.lazy="username">
```

> 等用户输入完毕，去下一个控件时，再更新 `username`  的值。

#### `.number` 

作用：**自动将用户输入的值转换为数值类型**。

语法：

```html
<input type="text" v-model.number="age">
```

> 这很有用，因为就算 `type=number`  时，HTML 输入元素的值也总是返回字符串，如果这个值无法被 `parseFloat()`  解析时，则会返回原始值。

#### `.trim`

作用：**自动过滤用户输入的值的首尾空白字符**。

语法：

```html
<input type="text" v-model.trim="address">
```

注：对应的界面显示的字符串也会去除首尾空白字符，因为它取用的就是 `data` 中去除之后的值。

## 过渡/动画

### 描述

Vue 在插入、更新、移除DOM 时，提供多种不同方式的应用过渡效果。包括以下工具：

- 在 CSS 过渡和动画中自动应用 class
- 可以配合第三方 CSS 动画库，如 Animate.css
- 在过渡钩子函数中使用 JavaScript 直接操作 DOM
- 可以配合使用第三方 JavaScript 动画库，如 Velocity.js

### 单组件过渡

Vue 提供了 `transition`  的封装组件，**该组件用于包裹要实现过渡效果的单个元素**。在下列情形下，可以给任何元素/组件添加进入/离开过渡：

- 条件渲染（使用 `v-if`）
- 条件展示（使用 `v-show`）
- 动态组件
- 组件根节点

> 也就是说，在 `transition`  元素内，所有使用了 **`v-if` 、`v-show`** 的元素都可添加过渡动画效果。

如：

```html
<transition name="v"></transition>
```

注：**`name` 属性是用于定义 `class` 切换时的唯一标识**。

当插入或删除包含在 `transition`  组件中的元素时，Vue 将会做以下处理：

- 自动嗅探目标元素是否应用了 CSS 过渡/动画，若是，则在适当的时机添加/删除 CSS 类名
- 如果过渡组件提供了  JavaScript 钩子函数，这些钩子函数会在适当时机被调用
- 如果以上两者都没有，则 DOM 操作（插入/删除）在下一帧立即执行。
  - 注意：此处指浏览器逐帧动画机制，和 Vue 的 `nextTick` 概念不同

#### 多元素过渡

注意：**`<transition>` 组件内部只能存在显示一个元素，若使用了 `v-if`  可以定义多个元素，但最后在页面上也是只能显示其中一个**。

```html
<transition name="fade">
	<p>
        show
    </p>
</transition>
```

```html
<transition name="fade">
	<p v-if="show" :key="show">show</p>
    <p v-else :key="hidden">hidden</p>
</transition>
```

> **若未定义 `v-if` ，Vue 会提示需要使用 `<transtion-group>` 组件来包裹，实现多个元素的过渡效果**。

### 过渡的类名

**Vue 主要是通过在 `transition` 元素中为需要的 HTML 元素切换多个 `class` 类名来实现 HTML 元素的过渡/动画效果。**

而在进入/离开的过渡中，会有以下 6 个 `class`  类名切换：

注：**`v`  是 `transition`  组件的 `name` 属性所指定的，用来标识每个过渡的组件所应用的 `class`  样式**。

- **`v-enter` ：定义进入过渡的开始状态。**

  > 在元素被插入之前生效，下一帧移除

- **`v-enter-leave`：定义进入过渡生效时的状态。**

  > 在整个进入过渡的阶段中使用，在元素被插入之前生效，在过渡/动画完成之后移除。这个类可以被用来定义进入过渡的过程时间、延迟和曲线函数。

- **`v-enter-to` ：定义进入过渡的结束状态。**

  > 在元素被插入之后下一帧生效（与此同时 `v-enter` 被移除），在过渡/动画完成之后移除。

- **`v-leave` ：定义离开过渡时的开始状态。**

  > 在离开过渡被触发时立即生效，下一帧被移除

- **`v-leave-active` ：定义离开过渡生效时的状态。**

  > 在整个离开过渡的阶段中应用，在离开过渡被触发时立刻生效，在过渡/动画完成之后移除。这个类可以被用来定义离开过渡的过程时间，延迟和曲线函数。

- **`v-leave-to` ：定义离开过渡的结束状态。**

  > 在离开过渡被触发之后下一帧生效（与此同时 `v-leave` 被移除），在过渡/动画完成之后移除。

如图：

![](media/Vue 过渡效果.png)

对于这些在过渡中切换的类名来说，

- **如果你使用一个没有名字 `name` 的 `<transition>`，则 `v-` 是这些类名的默认前缀**。
- **如果你使用了 `<transition name="my-transition">`，那么 `v-enter` 会替换为 `my-transition-enter`。**

`v-enter-active` 和 `v-leave-active` 可以控制进入/离开过渡的不同的缓和曲线。

Vue 提供的过渡方式有以下几种：

### CSS 过渡

通过 CSS 切换 Vue 提供的 6个 class 来实现过渡效果：

```html
<style> 
        .fade-enter-active,
        .fade-leave-active {
            /*进入/离开的整个状态过程*/
            transition: all 0.5s ease 0s;
        }
        .fade-enter,
        .fade-leave-to {
            /*准备进入/离开后的状态*/
            opacity: 0;
        }

        .fade-leave,
        .fade-enter-to {
            /*进入中/准备离开的状态*/
            opacity: 1;
        }
</style>

<body>
    
    <div id="app">
        <!-- 
            过渡组件，用于包裹要实现过渡/动画效果的组件元素
            name : 定义 CSS 切换过渡类名时的前缀标识（fade-enter,...），
                   若未定义 name，则默认使用 v- 作为前缀标识（v-enter）【容易造成CSS 类样式重名】
        -->
        <button @click="show = !show">淡入/淡出</button>
        <transition name="fade">
            <p v-show="show">Please Waiting</p>
        </transition>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script>
        const vm = new Vue({
            el : '#app',
            data : {
                show : true
            }
        });
    </script>
</body>
```

#### 动画

动画的执行和定义与过渡类似，也是通过定义 `<transition>` 组件为目标元素设定样式切换。

示例：

```html
    <style>
        .bounce-enter-active {
            animation: bounce .5s ease;
        }
        .bounce-leave-active {
            animation: bounce .5s ease reverse;/*reverse : 反转，将动画的执行顺序反转过来执行*/
        }
        @keyframes bounce {
            0% {
                transform: scale(0);
            }
            50% {
                transform: scale(1.5);
            }
            100% {
                transform: scale(1);
            }
        }
    </style>
<body>
    <div id="app">
        <button @click="show = !show">放大/缩小</button>
        <transition name="bounce">
            <p v-show="show">所见皆是星河</p>
        </transition>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script>
        const vm = new Vue({
            el : '#app',
            data : {
                show : true
            }
        });
    </script>
</body>
```

### 自定义过渡类名

Vue 可以通过自定义过渡类名结合第三方动画库 `animate.css`  来实现 `transition`  组件的过渡效果：

支持以下命名：

- **`enter-class`** 准备进入 过渡状态  >>  `v-enter` 
- **`enter-active-class`**  进入-离开过渡的整个状态   >>  `v-enter-active`
- **`enter-to-class`**  准备进入 -- 进入的过渡状态 >> `v-enter-to` 
- **`leave-class`**  准备离开 过渡状态  >>  `v-leave`
- **`leave-active-class`**  离开-进入过渡的整个状态 >> `v-leave-active` 
- **`leave-to-class`**  准备离开 - 离开的过渡状态  >>  `v-leave-to`

```html
<link href="https://cdn.bootcdn.net/ajax/libs/animate.css/3.5.2/animate.min.css" rel="stylesheet">

<div id="app">
    <button @click="show = !show">淡入/淡出</button>
    <!-- 此处的 name 仅仅相当于 transition 组件的唯一标识 -->
    <transition name="custom-class-transition" 
        enter-active-class="animated fadeInLeft" leave-active-class="animated fadeOutDown">
        <p v-if="show">所见皆是星河</p>
    </transition>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
<script>
    const vm = new Vue({
        el : '#app',
        data : {
            show : true
        }
    });
</script>
```

### JavaScript 钩子函数过渡

Vue 在 `methods` 中提供了一系列的事件回调与 `transition`  组件上对应的事件属性进行过渡事件绑定：

进入中：

- **`enter`：进入过渡中**
  - **`before-enter` ：进入过渡之前**
  - **`after-enter` ：进入过渡之后**
  - **`enter-cancelled` ：进入过渡状态过程结束**

离开时：

- **`leave`：离开过渡**
  - **`before-leave` ：离开过渡之前**
  - **`after-leave`：离开过渡之后**
  - **`leave-cancelled`：离开过渡状态过程结束**

#### 参数

以上回调函数提供了两个形参： `el` 、`done` ：

- **`el` ：当前应用过渡效果的元素**
- **`done` ：用于避免 `enter`  和 `leave`  两个过渡钩子函数的同步问题。（存在于两者执行）**。

#### 语法

声明 JavaScript 钩子：

```html
<transition 
	v-on:before-enter="beforeEnter" v-on:enter="enter" v-on:after-enter="afterEnter"
	v-on:enter-cancelled="enterCancelled" v-on:before-leave="beforeLeave" v-on:leave="leave"
	v-on:after-leave="afterLeave" v-on:leave-cancelled="leaveCancelled"></transition>
```

> methods : 

```javascript
methods : {
    /*进入时*/
    beforeEnter(){
        /*进入过渡之前*/
    },
    enter(el,done){/*进入过渡中*/
        done(); //结合 CSS 样式使用时，回调函数 done 是可选的。
    },
    afterEnter(){/*进入过渡后*/
        
    },
    enterCancelled(){/*进入过渡状态结束*/
        
    },
        
    /*离开时*/
    enterLeave(){
        //离开过渡之前
    },
    leave(el,done){
        /*离开过渡中...*/
        done();
    },
    afterLeave(){
        /*离开过渡之后*/
    },
    leaveCancelled(){
        /*离开过渡状态结束*/
        //leaveCancelled 只用于 v-show 中
    }
}
```

`methods`  中的这些钩子函数可以结合 CSS `transitions/animations`  使用，也可以单独使用。

注：当使用 JavaScript 钩子函数过渡时，**在 `enter`  和 `leave`  中必须调用 `done()`  回调函数**。否则，它们将会被同步调用，立即结束过渡。

- **对于仅使用 JavaScript 钩子函数过渡的元素添加 `v-bind:css="false"`  ，Vue 会跳过 CSS 检查，同时避免在过渡时 CSS 影响**。

##### 示例

```html

<body>
    <div id="app">
        <transition name="callback" v-bind:css="false" @before-enter="beforeEnter" @enter="enter" @leave="leave">
            <p v-if="show">所见皆是星河</p>
        </transition>
        <button @click="show = !show">toggle</button>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/velocity/1.2.3/velocity.min.js"></script>
    <script>
        const vm = new Vue({
            el: '#app',
            data: {
                show: true
            },
            methods: {
                beforeEnter(el) {//进入过渡之前
                    el.opacity = 0;
                    el.style.transformOrigin = 'left';
                },
                enter(el, done) {
                    //进入过渡中...
                    Velocity(el, { opacity: 1, fontSize: '1.4em' }, { duration: 300 });
                    Velocity(el, { fontSize: '1em' }, { complete: done });
                },
                leave(el, done) {
                    //离开过渡时...
                    Velocity(el, { translateX: '15px', rotateZ: '50deg' }, { duration: 600 })
                    Velocity(el, { rotateZ: '100deg' }, { loop: 2 })
                    Velocity(el, {
                        rotateZ: '45deg',
                        translateY: '30px',
                        translateX: '30px',
                        opacity: 0
                    }, { complete: done })
                }
            }
        });
    </script>
</body>
```

### 属性

#### duration

作用：显性设定 `transition`  组件的**过渡持续时间**。以 ms 毫秒为单位。

语法：

```html
<transition :duration="3000"></transition>
```

- 从进入到离开，整个过渡的持续时间为 3000ms。

```html
<transition :duration="{ enter : 500,leave : 800 }"></transition>
```

- 开始进入过渡持续 500ms，离开过渡持续 800ms。

#### mode 过渡模式

场景：当使用两个 `transition`  组件分别对应两种状态 `显示/隐藏`，由于 `transition` 的默认行为：**进入和离开同时发生**，所以会出现上一个过渡元素还未彻底离开时，下一个元素就提前显示了。

> 示例：
>
> ```html
> <div id="app">
> 	<transition-group name="fade" mode="out-in">
> 		<button key="on" v-show="show" @click="show = !show">on</button>
> 		<button key="off" v-show="!show" @click="show = !show">off</button>
> 	</transition-group>
> </div>
> ```

同时生效的进入和离开的过渡不能满足所有要求，为解决这个问题，**Vue 提供了一种 `mode`  属性表示为过渡模式**，用来定义 多个`transition`   之间的过渡方式，以实现交替过渡。

参数：

- **`in-out`：新元素先进行过渡，完成之前当前元素过渡离开**。（不常用）
- **`out-in` ：当前元素先进行过渡，完成之后新元素过渡进入**。

`mode`  会创建一个 `span`  元素来包裹设定了 `mode`  属性的 `<transition>`  组件：

![](media/transition mode 过渡模式.png)

语法：

```html
<transition-group name="fade" mode="out-in">
</transition-group>
```

### 列表过渡

**`<transition>`  组件只能为单个元素设定过渡效果，若需对多个元素应用过渡效果时，需使用 Vue 提供的 `<transition-group>`  组件来实现**。

若为 `<transition>` 定义了多个元素的过渡，Vue 会报出以下错误：

![](media/单组件过渡-错误.png)

#### 语法

```html
<transition-group name="list">
    <span v-for="item in items" v-bind:key="item" class="list-item">
      {{ item }}
    </span>
</transition-group>
```

##### tag 属性

作用： `<transition-group>`  组件默认会渲染出 `<span>` 元素来作为列表的父元素，若想指定为其他元素，可通过 `tag`  属性来实现。

语法：

```html
<transition-group name="list" tag="p">
    <span v-for="item in items" v-bind:key="item" class="list-item">
      {{ item }}
    </span>
</transition-group>
```

#### 示例

```html
<head>
    <style>
        .list-item {
            margin-left: 10px;
        }

        .list-enter-active,
        .list-leave-active {
            transition: all 1s ease 0s;
        }

        .list-enter,
        .list-leave-to {
            opacity: 0;
            transform: translateY(30px);
        }
    </style>
</head>

<body>
    <div id="app" :class="['list']">
        <button @click="add">add</button>
        <button @click="remove">remove</button>
        <transition-group name="list" tag="p">
            <span v-for="(item,index) in items" :key="index" :class="['list-item']">
                {{item}}
            </span>
        </transition-group>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script>
        const vm = new Vue({
            el: '#app',
            data: {
                items: [1, 2, 3, 4, 5, 6, 7, 8, 9],
                nextItem: 10
            },
            methods: {
                randomIndex() {
                    return Math.floor(Math.random() * this.items.length);
                },
                add() {
                    this.items.splice(this.randomIndex(), 0, this.nextItem++);
                },
                remove() {
                    this.items.splice(this.randomIndex(), 1);
                }
            }
        });
    </script>
</body>
```



## 过滤器

### 描述

过滤器的作用是对数据进行过滤/转换，得到最终想要的数据。

注意：并没有对原本数据进行改变，而是产生一个新的数据。

Vue 允许自定义过滤器来实现一些自己的操作，常见于对字符串格式化。**过滤器可以被用在 `{{}}` 表达式 `v-bind`  表达式**。

### 定义方式

Vue 实现自定义过滤定义有以下两种方式：

#### filters 属性

描述：定义在 `new Vue()` 实例之中，接收一个回调函数。

语法：

```javascript
filters : {
    <filterName> : funciton (value) {
        return ...;
    }
}
```

作用：定义 `filterName` 用于定义过滤器别名，接收一个 `callback` 回调函数，并传入 `value` 原本数据，在回调中格式化出处理，并最终 `return`  返回过滤后的数据。

#### Vue.filter(name,callback)

描述：定义在 `new Vue()` 实例之外，为 Vue 的原型方法。

语法：

```vue
Vue.filter('<filterName>',callback(value));
```

作用：定义 `filterName` 用于定义过滤器别名，接收一个 `callback` 回调函数，并传入 `value` 原本数据，在回调中格式化出处理，并最终 `return`  返回过滤后的数据。

注意：**此方法一定要在 `new Vue()` 实例初始化之前声明调用**。

### 使用

**Vue 中的过滤可用在 `{{}}` 输出表达式 和 `v-bind`  数据绑定指令中，对其中包含的数据对象进行过滤处理**。

#### {{}} 表达式

语法：

```html
<p>
    {{<data> | <filter(data)>}}
</p>
```

说明：

- `data` ：原本数据
- `filter(data)` ：过滤器，并传入 `data` 原本数据进行过滤处理
  - 注：也可以不传入 `data` ，它会自动将 `data` 作为参数传入 `filter` 回调中。

示例：

```html
<div id="app">
    <p>当前时间：{{date}}</p>
    <p>中国时间：{{ date | dateFilter }}</p>
    <p>中国时间：{{ date | dateFormat }}</p>
</div>

<script src="https://cdn.bootcdn.net/ajax/libs/moment.js/2.29.1/moment.min.js"></script>
<script>
	Vue.filter('dateFilter',function (value) {
		return moment(value).format('YYYY-MM-DD HH:mm:ss');
	});
	new Vue({
		el : '#app',
		data : {
			date : new Date()
		},
        filters : {
            dateFormat : function (value) {
                return moment(value).format('YYYY-MM-DD HH:mm:ss');
            }
        }
	});
</script>

```

#### v-bind 指令

语法：

```html
<input type='text' v-bind:value="data | filter">
```

说明：

- `data` ：原本数据
- `filter` ：过滤器，并传入 `data` 原本数据进行过滤处理。

示例：

```html

<div id="app">
    <p>当前时间：{{date}}</p>
    <input v-bind:value="date | dateFilter">
    <input v-bind:value="date | dateFormat">
</div>

<script src="https://cdn.bootcdn.net/ajax/libs/moment.js/2.29.1/moment.min.js"></script>
<script>
	Vue.filter('dateFilter',function (value) {
		return moment(value).format('YYYY-MM-DD HH:mm:ss');
	});
	new Vue({
		el : '#app',
		data : {
			date : new Date()
		},
        filters : {
            dateFormat : function (value) {
                return moment(value).format('YYYY-MM-DD HH:mm:ss');
            }
        }
	});
</script>
```

### 串联过滤

Vue 支持**多个过滤器同时对一个数据进行格式化处理，返回不同的过滤后数据**。

语法：

```html
{{ message | filterA | filterB }}
```

```html
<input type='text' v-bind:value="message | filterA | filterB" >
```

示例：

```vue
<div id="app">
    <p>当前时间：{{date}}</p>
    <p>中国时间：{{ date | dateFilter }}</p>
    <p>中国时间：{{ date | dateFormat }}</p>
    <p>中国时间：{{ date | dateFilter | dateFormatter }}</p>
</div>

<script src="https://cdn.bootcdn.net/ajax/libs/moment.js/2.29.1/moment.min.js"></script>
<script>
	Vue.filter('dateFilter',function (value) {
		return moment(value).format('YYYY-MM-DD HH:mm:ss');
	});
    Vue.filter('dateFormatter',function (value) {
		return moment(value).format('HH:mm:ss');
	});
	new Vue({
		el : '#app',
		data : {
			date : new Date()
		},
        filters : {
            dateFormat : function (value) {
                return moment(value).format('YYYY-MM-DD HH:mm:ss');
            }
        }
	});
</script>
```

### 注意点

- `filters` 中的 this 指向为 window，因为是在页面作用域上执行的。

## 混入 Mixins

**混入 `Mixins` 是一种代码复用的思想，在组件化的过程中对组件之间可复用的部分再进行一次抽象化，将组件的公共逻辑或者配置提取出来，哪个组件需要用到时，直接将提取的这部分混入到组件内部即可**。这样既可以减少代码冗余度，也可以让后期维护起来更加容易。

注意：只能提取 `<script>` 内的公共逻辑或者配置，不可提取 `<template>` 和 `<style>` 中的内容。

- **每个组件内混入的`Mixins` 数据和方法都是独立、互不影响的，即使它们混入的是相同的数据配置。**
  - 即**一个组件中改动了mixin中的数据，另一个引用了mixin的组件不会受影响**。

### 定义

`Mixins` 是一个对象，包含了 Vue 组件中所有的数据配置，如 `data`、`methods`...等等。**`Mixins` 与组件相同的属性、方法会进行合并，不同的配置会保留**。

```javascript
export const mixins = {
  data() {
    return {
      msg: "我是小猪课堂",
    };
  },
  computed: {},
  created() {
    console.log("我是mixin中的created生命周期函数");
  },
  mounted() {
    console.log("我是mixin中的mounted生命周期函数");
  },
  methods: {
    clickMe() {
      console.log("我是mixin中的点击事件");
    },
  },
}
```

```vue
<template>
  <div>mixin中的数据：{{ msg }}</div>
</template>
<script>
import { mixins } from "../mixin/index";
export default {
  mixins: [mixins],
};
</script>
```

### 优缺点

#### 优点

- 提高代码复用性
- 无需传递状态
- 维护方便，只需要修改一个地方即可

#### 缺点

- 命名冲突
- 滥用的话后期很难维护
- 不好追溯源，排查问题稍显麻烦
- 不能轻易的重复代码

### 全局混入

通过 **`Vue.mixin()`** 方法全局注册 `mixin`。

```javascript
Vue.mixin({
    data(){ return {} },
    created(){}
    //...
})
```

### 局部混入

通过组件的 **`mixins`** 配置多个独立的  `mixin`。

```javascript
import { mixin1,mixin2 } from '@/common/mixins'

export default {
    mixins: [mixin1,mixin2,...]
}
```

### 合并策略

由于 `mixins` 与 组件的配置相同，所以为了避免冲突，Vue 内部预设了一个合并策略。如下：

- 生命周期：**先执行 mixin 中生命周期函数中的代码，然后在执行组件内部的代码**
- data 数据：**当 mixin 中的 `data` 数据与组件中的 `data` 数据冲突时，组件中的 `data` 数据会覆盖 mixin 中数据**
- methods 方法：**当 mixin 中的某个 methods 方法与组件相同时，调用组件的同名方法**

#### `Vue.config.optionMergeStrategies` 自定义选项合并策略

自定义 `option` 选项将使用默认策略，即组件简单地覆盖 `mixin` 已有值。如果想让自定义 `option` 选项以自定义逻辑合并，可以向 `Vue.config.optionMergeStrategies` 添加一个函数。

参数：

- **`parent`：合并的组件**
- **`child`：合并的 `mixins`**

返回值：**根据业务逻辑返回一个值给组件的某个自定义 `option` 选项进行覆盖。**

```javascript
Vue.config.optionMergeStrategies.custom = (parent, child, vm) => {
  console.log(parent, child) // home mixins
  return 'father' // 
}
```

`mixins`：

```javascript
export default {
  name: 'Son',
  custom: 'mixins'
}
```

`home.vue`：

```vue
<script>
import son from '@/mixins/index'

export default {
  mixins: [son],
  custom: 'home'
}
</script>
```

## directive 自定义指令

Vue 支持我们创建自定义指令，以适应不同的应用场景。

自定义指令可分为 `全局指令 `  和 `局部指令`  两种：

### 全局指令

描述：指所有 Vue 实例都可以使用到的指令，通过使用 `Vue.directives()`  原型方法来注册一个全局指令。

#### Vue.directive()

语法：

```javascript
Vue.directive('<Name>',{
  bind (dom, options, vnode) {},
  inserted (dom, options, vnode) {},
  update (dom, options, vnode) {},
  componentUpdated (dom, options, vnode) {},
  unbind (dom, options, vnode) {}
});
```

作用：注册一个 **全局指令**。

```vue
<div v-指令名:[属性名].[修饰符]="handle"></div>
<!-- handle: 可以是值，也可以是函数  -->

<!-- 例如：v-on:click.native="test" -->
```

注意：注册的指令**必须默认以 `v-` 为前缀**。

### 局部指令

描述：指只能在当前 Vue 实例中使用的指令，通过使用 `directives`  属性来注册一个局部指令。

#### `directives`  属性

```javascript
export default {
  name: 'Employees',
  directives: {
    ['指令名']: {
      bind (dom, options, vnode) {},
      inserted (dom, options, vnode) {},
      update (dom, options, vnode) {},
      componentUpdated (dom, options, vnode) {},
      unbind (dom, options, vnode) {}
    }
  },
}
```

作用：在当前组件内内使用**注册一个局部指令**。其他 `new Vue()` 实例访问不到。

```vue
<div v-指令名:[属性名].[修饰符]="handle"></div>
<!-- handle: 可以是值，也可以是函数  -->

<!-- 例如：v-on:click.native="test" -->
```

注意：注册的指令**必须默认以 `v-` 为前缀**。

### 生命周期

所有的自定义指令都有一个生命周期流程，其中主要包含 5 个回调函数。它们都统一接收 3 个参数：

![](media/事件修饰符语法.png)

#### 参数

自定义指令的生命周期回调都统一接收 3 个参数：

- **`dom`：==v-xx 指令所在 DOM 元素对象==**
- **`options`：给定 v-xxx 指令的相关属性**。主要包括：
  - **`name`：指令名**
  - **`rawName`：指令的全名，包含 `v-` 前缀**
  - **`arg`： 属性名**
  - **`def`：注册的生命周期函数列表**
  - **`value`：指令的值**。可以是 string 字符串、boolean 布尔 或 function 函数等类型
  - **`expression`：指令的 `value` 值的字符串形式**，即 `v-click="test"` 的字符串 `test` 
  - **`modifiers`：指令的修饰符列表**。
    - **修饰符可以有多个，且都会赋值为 `true`，可用来做分支功能判断**。
- **`vnode`**：**v-xx 指令所在当前组件的虚拟 DOM 实例对象**
  - 注意：==**在 directives 指令的生命周期函数中无法获取到 this，可通过 vnode.context  属性获取到当前组件的实例对象**==。

> ```html
> <dom v-[name]:[arg].[modifiers...]="[expression]"></dom>
> ```

#### bind(dom,options,vnode)

作用：**`v-xx`指令绑定到所在 DOM 之前执行**。相当于 `beforeMount()`。

```javascript
export default {
  name: 'Employees',
  directives: {
    on: {
      bind (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之前执行
      },
    }
  },
}
```

#### inserted(dom,options,vnode)

作用：**`v-xx`指令绑定到所在 DOM 之后执行**。相当于 `mounted()`。

```javascript
export default {
  name: 'Employees',
  directives: {
    on: {
      bind (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之前执行
      },
      inserted (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之后执行
      },
    }
  },
}
```

#### update(dom,options,vnode)

作用：**`v-xx` 指令所在组件更新时触发**。

它会额外接收 2 个参数：

- **`oldArg`**：**更新时的 arg 指令属性名**
- **`oldValue`**：**更新时的 value 指令属性值**

```javascript
export default {
  name: 'Employees',
  directives: {
    on: {
      bind (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之前执行
      },
      inserted (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之后执行
      },
      update (dom, options, vnode) {
          // 在 v-on 指令所在组件更新时执行。会额外接收 options.oldArg 和 options.oldValue 参数
      },
    }
  },
}
```

#### componentUpdated(dom,options,vnode)

作用：**`v-xx` 指令所在组件更新（包括子组件）完成后触发**。

它会额外接收 2 个参数：

- **`oldArg`**：**更新时的 arg 指令属性名**
- **`oldValue`**：**更新时的 value 指令属性值**

```javascript
export default {
  name: 'Employees',
  directives: {
    on: {
      bind (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之前执行
      },
      inserted (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之后执行
      },
      update (dom, options, vnode) {
          // 在 v-on 指令所在组件更新时执行。会额外接收 options.oldArg 和 options.oldValue 参数
      },
      componentUpdated (dom, options, vnode) {
          // 在 v-on 指令所在组件更新完成后执行。会额外接收 options.oldArg 和 options.oldValue 参数
      },
    }
  },
}
```

#### unbind(dom,options,vnode)

作用：**`v-xx` 指令所在组件销毁之前触发**，相当于 `beforeDestroy`。常用于一些善后处理。

```javascript
export default {
  name: 'Employees',
  directives: {
    on: {
      bind (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之前执行
      },
      inserted (dom, options, vnode) {
          // 在 v-on 指令绑定在 <div> 之后执行
      },
      update (dom, options, vnode) {
          // 在 v-on 指令所在组件更新时执行。会额外接收 options.oldArg 和 options.oldValue 参数
      },
      componentUpdated (dom, options, vnode) {
          // 在 v-on 指令所在组件更新完成后执行。会额外接收 options.oldArg 和 options.oldValue 参数
      },
      unbind (dom, options, vnode) {
          // 在 v-on 指令所在组件销毁之前执行。
      },
    }
  },
}
```

## 插件

### 描述

插件通常用来为 Vue 添加全局功能。插件的功能范围没有严格的限制——一般有以下几种：

- 添加全局方法或者 属性。
- 添加全局资源：指令/过渡/过滤器等。
- 通过全局混入来添加一些组件选项。
- 添加 Vue 实例方法，通过把它们添加到 `Vue.prototype`  上实现。
- 一个库，提供自己的 API，同时提供上面的提到的一个或多个功能。

### 步骤

想要开发一个 Vue 插件，需定义一个内部属性包含 `install` 方法的对象，该对象作为构造器给 `Vue.use()` 进行构建。

在 `Vue.use()`  执行后，会执行插件的 `install()` 方法，并执行相关处理。

#### install() 入口

```javascript
install(Vue, options) {}
```

> 在 `install()`  函数内部可通过传入的 Vue 类添加全局方法、属性、指令，mixins ，vm 实例方法等...

参数：

- `Vue` ：当前 Vue 构造器对象
- `options` ： 执行 `install` 时，Vue 内部自动传入的相关参数

作用：用于给外部 Vue 实例安装这个插件应用。

示例：

```javascript
const plugin = {
    install(Vue, options) {
        // 插件内部逻辑...
    }
}

export default plugin
```

通过全局方法 `Vue.use()`  来安装并使用插件，它需要在调用 `new Vue()` 之前完成。

#### Vue.use() 注入插件

作用：为当前 Vue 应用安装全局资源，例如插件。

语法：

```javascript
Vue.use(pluginName, options);
```

- `pluginName` ：插件名
- `options` ：插件内部所需要的参数

注：Vue 会自动阻止多次注册相同插件，届时即使多次调用也只会注册一次插件。

示例：

```javascript
const Mui = {
  install(Vue, options = {}) {
    Vue.MButtonVersion = "0.0.1"; // 全局属性

    console.log(options); // { theme: 'primary', size: 'small' }

    // 实例方法
    Vue.prototype.$message = (options = {}) => {
      console.log("message", options);
    };

    // 全局方法
    Vue.message = (options = {}) => {
      console.log("message", options);
    };

    // Vue指令、Vue组件、全局 mixin...
  },
};

export default Mui;
```

`main.js`：

```javascript
Vue.use(Mui, { theme: "primary", size: "small" });
```



## 虚拟 DOM   & Diff 算法

### DOM 树

> ​	DOM 是**浏览器**中的概念。**一种由浏览器本身提供的应用程序接口，可以由多个脚本语言来进行操作，例如JavaScript，TypeScript，VBScript以及Script.NET 等脚本语言。浏览器厂家按照标准化的DOM规范来制定各自浏览器产品对于页面元素的操作规范，而脚本语言则负责用对象来表示页面上的元素，并在自己的语言中添加了操作DOM对象的API，然后通过浏览器环境实现操作页面元素【DOM】的过程**。

在浏览器渲染网页的过程中，启动一个渲染线程来构建产生 **DOM Tree  （DOM 树）** 和 **Style Tree （样式树）**；通过 Tree 的结构来描述网页的结构与样式整体。

当浏览器读取到 HTML 的结构时，会建立一个 DOM  Tree 来追踪所有节点内容，如同编写一张家族谱一样。

![](media/dom-tree.png)

> 可以看出，在网页中，不论是元素、文字、注释都表示一个节点，且节点都具备发散性，拥有各自的子节点，DOM Tree 根据层级关系来表示 HTML 页面的结构。

一个网页呈现的过程：

- **1、浏览器请求服务器获取页面HTML代码**
- **2、浏览器先在内存中，解析DOM结构，并在浏览器内存中， 渲染出一颗 DOM 树**
- **3、浏览器把DOM 树，呈现到页面上。**

### 虚拟 DOM

全称【**Virtual Docuemnt Object Model**】，**通过采用JS对象来模拟页面上的DOM元素及它们的层级关系，实现 高效控制页面的渲染操作**。

如下示例：

```html
<div class="main">
    <p class="p">
        p标签
    </p>
</div>
```

转化为 虚拟 DOM 结构：

```javascript
{
    tag: "div",
    props: {
        class: 'main'
    },
    children: [
        {  
        	tag: 'p',
            props: {
                class: 'p'
            },
            text: 'p标签'
        }
    ]
}
```

#### 两者的本质区别

- **DOM是由浏览器【产品】提供的接口概念。表示页面上的元素，并提供了操作元素的API**

- **虚拟DOM是一种编程思想，按照DOM元素的组成结构，使用JS对象形式模拟出虚拟DOM的概念**。

- 虚拟 DOM 的出现是**为了更好的通过 JavaScript 脚本语言来控制 HTML 视图层的更新及维护，也更具有灵活性**。

- 通过 虚拟 DOM 可以实现 **按需渲染页面** 

  > 所谓的按需渲染页面，指的是**只重新渲染更新的数据所对应的页面元素，其他没有更新过的数据不需要重新渲染，以此达到性能调优**。

#### 按需渲染页面

​	结合前者对 DOM Tree 的介绍，**在页面获取到新数据之后会对应生成各自的 虚拟 DOM Tree 通过 Diff 算法进行差量对比；Vue 底层会对新旧 DOM Tree 存在差异的地方做个标记，以示需要重新渲染，对比完之后，只需将新数据替换到持有标记的旧 DOM 位置上即可完成按需渲染页面。**

如图：

![](media/React 虚拟DOM概念【新旧DOM树】.png)

#### 手写虚拟DOM

```javascript
/**
 * 手写虚拟 DOM h()函数
 * @returns {Object} vnode 虚拟 DOM
 * @param {String} sel 标签名
 * @param {Object} data 标签属性集
 * @param {String|Object|Number} children 子节点（文本节点、标签节点）
 */
import vnode from './vnode'

export default function (sel, data, children) {
  if (typeof children === 'string' || typeof children === 'number') {
    return vnode(sel, data, children, undefined, undefined)
  } else if (Array.isArray(children)) {
    let child = []
    for (const item of children) {
      child.push(item)
    }
    return vnode(sel, data, undefined, child, undefined)
  }
}
```

`vnode.js`：生成虚拟 DOM 数据结构

```javascript
export default function (sel, data, text, children, elm) {
  let key = data.key
  return {
    children,
    data,
    elm,
    key,
    sel,
    text
  }
}
```

使用：

```javascript
const vnode1 = h('p', {}, [h('span', {}, 'span')])
```



### Diff 算法

#### 介绍

Diff 全称为 different 【不同】。

**Diff 算法是一种通过将真实 DOM 数据化（虚拟 DOM）之后，通过 JavaScript 编程能力对虚拟 DOM Tree 和 真实 DOM Tree 两者之间进行差量化对比，从而找寻到最优解的性能优化方案，最大限度地减少浏览器重绘、回流的性能消耗**。

> 概念：**在浏览器渲染页面过程中， GPU 进程会根据 `DOM Tree` 和 `Style Tree` 进行页面绘制，在用户每次修改 DOM 之后，浏览器都会根据用户的操作重新生成一份新的 `DOM Tree` 和 `Style Tree`，然后再交由 GPU 进行重绘，这意味着每次 DOM 渲染都会启动浏览器重绘机制，从而消耗 GPU 一定的性能，故在网页的性能优化方案中才会有尽量减少 DOM 操作的建议；**
>
> **但计算机处理数据是非常快的，如果将真实 DOM 的结构设想为一个 JavaScript 对象数据（虚拟 DOM），在每次页面操作 DOM 之后，先在脚本中将新旧 `DOM Tree` 的差异对比出来，最后再一次性将差量替换到原有的页面上渲染，那么就能最大程度地减少浏览器的重绘操作，从而提高页面性能**。而后者的设想，就是 Diff 算法的实现理念。

- Diff 算法的由来借鉴了 **`snabbdom`** 和 **`virtual-dom`** 库的实现

- **虚拟 DOM 的本质就是一份数据**

#### snabbdom

`snabbdom` 是一个虚拟 DOM 和 `Diff` 算法的实现库，类似于 React、Vue 等框架相关的虚拟 DOM 都是基于 `snabbdom` 库来实现的。

- 下载、安装

```shell
npm install snabbdom --save
```

> https://github.com/snabbdom/snabbdom

##### 开始使用

引入所需的工具函数：

```javascript
// 按需引入需要的模块
import  {
  init,
  classModule,
  propsModule,
  styleModule,
  eventListenersModule,
  h,
} from 'snabbdom';

// init(): 初始化函数，根据所给定的配置模块来充实 patch() 函数的功能
const patch = init([
  classModule, // 给 DOM 替换 class 类名的工具模块
  propsModule, // 给 DOM 替换 props 属性的工具模块
  styleModule, // 给 DOM 替换 style 样式 和 animation 动画样式的工具模块
  eventListenersModule, // 给 DOM 定义与替换 事件 的工具模块
]);
```

- **`patch(dom,vdom)`：监听真实 DOM 和 虚拟 DOM 改变并做出 `Diff` 算法对比替换的工具函数**

##### 生成虚拟 DOM 并替换

真实 DOM：

```javascript
const container = document.getElementById("container"); // 真实 DOM 节点
```

虚拟DOM：

- **`h(name,props,children)`：根据所给参数生成一个虚拟 DOM**
  - **`name`：标签名**
  - **`props`：标签属性，包括但不限于 `style`、`class`、`id`、自定义属性等等...**
  - **`children`：子节点**
    - **文本节点**
    - **`[]`：标签子节点，同样使用 `h()`进行生成** 

> 相当于 Vue `render(createElement | h)` 选项的 `createElement() || h()` 方法。

```javascript
// h() 根据所给参数生成虚拟 DOM 节点
const vnode = h('div', {} , '你好') // 虚拟 DOM 节点
```

进行 `Diff` 算法对比替换，最后在页面 `container` 位置上进行渲染：

```javascript
patch(container, vnode);
```

###### vnode 虚拟 DOM 结构

- `h()` 方法生成的虚拟 DOM 结构如下：

```javascript
{
  children: undefined,
  data: {},
  elm: 'div',
  key: undefined,
  sel: 'div',
  text: '你好'
}
```

- **`children`：子节点**
- **`data`：数据**
- **`elm`：渲染的真实DOM**
- **`key`：唯一标识，用于 Diff 算法对比替换**
- **`sel`：标签名**
- **`text`：文本节点内容**

##### Diff 算法 对比替换规则

`snabbdom` 的 `Diff` 算法对比替换规则，**主要以是否设置了 `key` 为首要标准**。

**若想执行 `Diff` 算法对比替换提高页面性能，必须为虚拟 DOM 节点添加 `key` 属性作为唯一标识**

> **当 `patch()` 方法执行对新旧 虚拟 DOM 节点对比替换时，`key` 会作为节点的唯一标识进行标记，有助于寻找被替换的节点位置、内容，从而提升效率。**
>
> > 这也是为什么 Vue 的 `v-for`  循环必须设定 `:key` 属性，这是为了在替换节点的过程中，对节点进行标记，有助于替换子节点的内容。

```javascript
const vnode = h('div',{ key: 'xxx' }, 'xxx')
```

###### **标签名相同、内容不同**

- 未设置 `key` 属性：**暴力删除旧节点、创建插入新节点**
- 设置了 `key` 属性：**复用旧节点，替换旧文本内容**

示例：

> 未设置 `key`：

```javascript
const vnode1 = h('div', {}, '你好') // 旧节点

const vnode2 = h('div',{}, 'Hello!') // 新节点

patch(vnode1, vnode2) // 暴力删除、创建插入
```

> 设置了 `key`：

```javascript
const vnode1 = h('div', { key: '1' }, '你好') // 旧节点

const vnode2 = h('div',{ key: '2' }, 'Hello!') // 新节点

patch(vnode1, vnode2) // 将 vnode1 的旧文本内容 替换为 vnode2 的新文本内容
```



![](media/diff算法-规则1.png)

###### 层级不同

- **Diff 算法 只能同级比较，不能跨级比较**
- **若层级不同，不论是否设置 key 属性，都暴力删除旧节点同层级，创建插入新节点同层级**

示例：

```javascript
const vnode3 = h('ul', {}, [
  h('li', {}, 'a'),
  h('li', {}, 'b'),
  h('li', {}, 'c')
])

const vnode4 = h('ul', {}, [
  h('div', {}, [h('li', {}, 'a'), h('li', {}, 'b'), h('li', {}, 'c')])
])

patch(vnode3, vnode4)
```

```html
<ul>
    <li>a</li>
    <li>b</li>
    <li>c</li>
</ul>

<!-- 被替换为 -->
<ul>
    <div>
        <li>a</li>
        <li>b</li>
        <li>c</li>
    </div>
</ul>
```

如图：

![](media/diff算法-规则2.png)

###### 层级、标签相同、位置不同

- 未设置 `key` 属性：**暴力删除旧节点、创建插入新节点**
- 设置了 `key` 属性：**遍历旧节点，根据新旧节点同级的 key 属性进行标签、内容对比：**
  - **若标签名不同：暴力删除旧节点，创建插入新节点**
  - **若标签名相同、内容不同：复用旧节点、替换新节点内容**

示例：

```javascript
const vnode5 = h('ul', {}, [
  h('li', { key: '1' }, 'a'),
  h('li', { key: '2' }, 'b'),
  h('li', { key: '3' }, 'c')
])

const vnode6 = h('ul', {}, [
  h('li', { key: '2' }, 'b'),
  h('li', { key: '3' }, 'c'),
  h('li', { key: '1' }, 'a')
])

patch(vnode5, vnode6)
```

```html
<ul>
   <li key="1">a</li>
   <li key="2">b</li> 
   <li key="3">c</li> 
</ul>

<!-- 被替换为 -->
<ul>
   <li key="2">b</li>
   <li key="3">a</li> 
   <li key="1">c</li> 
</ul>
```

如图：

![](media/diff算法-规则3.png)

Diff 算法依据 新旧DOM树对比的过程中，以层级逐渐由外往内的进行依次对比，这些不同层级的对比过程，主要为以下算法：

#### 对比方式

##### Tree Diff 

​	描述：在新旧DOM树的对比过程中，首先对新旧DOM树的HTML结构逐层进行对比，例如 html > head  > ... || body >.... ，这个过程就叫 Tree Diff 【树不同对比】。

##### Component diff

​	描述：在进行 Tree Diff 时，新旧DOM树对应的每一层中，组成此层的组件之间进行对比，例如新旧DOM树中 body 层的轮播图组件进行对比看是否相同，叫做 Component Diff 【组件不同对比】。

​	如果对比前后，组件的类型相同，则暂时认为此组件不需要更新；

​	如果对比前后，组件的类型不相同，则需要移除旧组件，创建新组件，并追加到页面上。

##### Element Diff 

​	描述：在每个层中进行组件对比时，如果两个组件类型相同，则需要向内对元素级别进行对比。这叫做 Element Diff【元素不同对比】。

流程如图：

![](media/Diff 算法.png)

#### 手写 Diff 算法核心

`Diff` 算法的核心功能是：**将传入的旧节点转化为虚拟节点，与新虚拟节点进行对比、替换之后，插入到旧节点所在位置上进行页面更新。**

##### 实现原理

- **先将传入的  `oldVNode` 旧节点转化为虚拟 DOM 节点，好进行对比，得到`oldVNode` 和 `newVNode` 两份虚拟 DOM 节点对象。**

- **先进行根节点对比：**

  - **新旧根节点不同：则直接完全删除旧节点、再根据新虚拟节点的结构创建真实 DOM ，并插入到旧节点所在的位置上**

  - **新旧根节点相同：**

    - **判断 新节点是否有 `children` 子节点（标签）**

      - **没有：则直接将新节点的子节点（文本内容）覆盖旧节点的内容**

        > **代表更新的是标签内的文本内容**

      - **有：判断新节点与旧节点 是否都有 `children` 子标签节点数组**

        - **新节点有 `children`，旧节点没有 `children`：**

          - **代表旧节点是只有一层文本内容的单级节点，而新节点有多个子标签节点**

          >**清空旧节点内容，遍历新节点的子节点数组，并转换为真实 DOM 一一添加到旧节点内，更新页面。**

        - **新节点与旧节点都有 `children` 【diff 算法核心规则】**

          > **代表新节点与旧节点都创建指针遍历对方的子节点数组，进行对比**

          **当新节点与旧节点都有多个子节点时，此时需要创建两份数组，并设立两边的头指针和末尾指针 4 个变量指针，对两边进行遍历对比、主要有 6 个 `if/else` 分支逻辑判断，当上一个条件不通过时，则直接进入下一个规则，以此类推。**

          - **1、判断新旧节点中，两边子节点数组第 0 项 是否相等**
            - **两边第一项相等：则新旧两边数组头指针 ++，继续下一项判断。**
            - **若中途第 n 项不相等，则进入下一条规则**

          ![](media/diff算法-新旧子节点对比规则1.png)

          - **2、若第一个条件不通过，代表两边第一项不相等，则通过末尾指针变量判断两边最后一项是否相等。**
            - **两边最后一项相等：则新旧两边数组末尾指针 --，继续往上一项判断。**

          ![](media/diff算法-新旧子节点对比规则2.png)

          - **3、若第二条规则不通过，则比较旧节点数组的第一个，新节点数组的最后一个是否相等**
            - **相等：旧节点数组头指针 ++，新节点数组末尾指针 --，依次交叉对比**

          ![](media/diff算法-新旧子节点对比规则3.png)

          - **4、若第一个旧子节点与最后一个新子节点不相等，则将判断旧子节点最后一个和新子节点第一个是否相等。【与上一条相反】**

            - **相等：旧子节点数组末尾指针 -- ，新子节点数组头指针 ++，依次交叉对比**      

            ![](media/diff算法-新旧子节点对比规则4.png)

          - **5、若前面的规则都不通过，即代表新旧两边的子节点数组都是乱序、个数不同且不相等的。此时就会进入更复杂的查找机制**

            - **此时两边数组的指针都是 0 ，即第一项。**
              - **先拿旧子节点数组指针去遍历新子节点数组的成员，若查找到值相等的成员**
                - **将新子节点数组的第一个成员添加到页面上，同时，拿新子节点数组指针去遍历旧子节点数组成员，若查找到与第一个新子节点值相等的旧子节点成员，则将此旧子节点成员的值设为 `undefined`，同时，新子节点数组指针 ++ ，依次类推；**
              - **之后，当再次拿旧子节点数组指针去遍历新子节点数组，遇到了相等的数据项时，（此时为第一条规则，因为被添加到页面的成员都不允许参与对比了），则旧子节点数组指针 ++，新子节点数组指针 ++。**
              - **之后，在旧子节点数组指针变化过程中，会挑过 `undefined` 值的成员，并指针 ++ ，直到成员值 `!== undefined` 时，再拿此旧子节点成员去遍历。以此类推**
                - **直到旧子节点有剩余时，则进行删除；新子节点成员有剩余时，则创建插入。**

![](media/diff算法-新旧子节点对比规则5.png)

##### 示例

`patchVNode.js`：

```javascript
/**
 * 虚拟/真实 DOM 对比替换函数（diff 算法规则）
 * 核心功能：将旧节点转化为虚拟节点，与新虚拟节点进行对比、替换之后，插入到旧节点所在位置上进行页面更新。
 * @returns {VoidFunction} 替换后的虚拟DOM
 */
import vnode from './vnode'
import createElement from './createElement'
import updateChildren from './updateChildren'

export default function (oldVNode, newVNode) {
  // 先将真实 DOM 转化为虚拟 DOM ，好进行对比
  if (oldVNode.sel === undefined) {
    oldVNode = vnode(
      oldVNode.tagName.toLowerCase(), // sel
      {}, // data
      undefined, // text
      [], // children
      oldVNode, // elm
      undefined // key
    )
  }

  // 根节点判断：判断新旧虚拟节点的同级节点是否是同一个
  if (oldVNode.sel === newVNode.sel) {
    // 根节点相同
    patchVNodeChild(oldVNode, newVNode)
  } else {
    // 根节点不同，则暴力删除旧节点，创建插入新节点

    // 根据 newVNode 新虚拟节点创建新的真实 DOM 节点
    let newVNodeElm = createElement(newVNode)

    // 拿到旧 DOM 节点删除，再将新 DOM 节点 newVNodeElm 插入到 oldVNodeElm 原来的位置上
    let oldVNodeElm = oldVNode.elm
    if (oldVNodeElm) {
      oldVNodeElm.parentNode?.insertBefore(newVNodeElm, oldVNodeElm)
    }
    oldVNodeElm.parentNode?.removeChild(oldVNodeElm)
  }
}

// 根节点相同，判断子节点的逻辑函数
function patchVNodeChild (oldVNode, newVNode) {
  /**
   * 有如下 n 种情况：
   */
  // 新节点没有 children ，给的是 text 文本，直接覆盖旧节点的文本内容 [标签相同、文本内容不同、没有子标签]
  if (newVNode.children === undefined) {
    if (newVNode.text !== oldVNode.text) {
      oldVNode.text = newVNode.text
    }
  } else {
    // 新节点有 children 子节点

    // 新节点有 children ，旧节点也有 children ，则需要深度遍历判断新旧子节点
    if (oldVNode.children !== undefined && newVNode.children.length > 0) {
      // diff 算法核心：共分为 6 个分支逻辑判断，从上往下，依次判断，上一个条件不满足则进行下一个规则的检索
      updateChildren(oldVNode.elm, oldVNode.children, newVNode.children)
    } else {
      //新节点有 children，旧节点没有 children，则将旧节点的内容清空，替换为新节点的子标签数组
      oldVNode.innerHTML = ''
      for (const child of oldVNode.children) {
        oldVNode.elm.appendChild(createElement(child))
      }
    }
  }

  return oldVNode
}
```

`updateChildren.js`*：

```javascript
import createElement from './createElement'
import patchVNode from './patchVNode'

/**
 * 新旧子节点数组的逻辑判断
 * @param {Element} oldParentElm 旧的真实 DOM 根节点，用于渲染页面时进行替换，最后会将生成的真实 DOM 渲染到旧 DOM 的位置上
 * @param {Element} oldChildren 旧的虚拟子节点数组
 * @param {Element} newChildren 新的虚拟子节点数组
 */
export default function (oldParentElm, oldChildren, newChildren) {
  let oldStartIdx = 0 // 旧子节点数组头指针
  let newStartIdx = 0 // 新子节点数组头指针

  let oldEndIdx = oldChildren.length - 1 // 旧子节点数组末尾指针
  let newEndIdx = newChildren.length - 1 // 新子节点数组末位指针

  let oldStartVNode = oldChildren[0] // 旧子节点数组头成员
  let newStartVNode = newChildren[0] // 新子节点数组头成员

  let oldEndVNode = oldChildren[oldEndIdx] // 旧子节点数组末尾成员
  let newEndVNode = newChildren[newEndIdx] // 旧子节点数组末尾成员
  // 对新旧两个子节点数组进行遍历，对比两边数组成员是否满足条件相等，若两边数组的指针都到底了则结束循环
  // 相等：通过 patchVNode() 进行新旧虚拟节点对比，同时将对比成功的虚拟 DOM 插入到旧DOM 位置上
  while (oldStartIdx <= oldEndIdx && newStartIdx <= newEndIdx) {
    // 健壮性判断，如果遍历旧子节点时，有子节点数据为 undefined，则旧子节点数组头指针 ++，继续往下遍历判断
    if (oldStartVNode == undefined) {
      oldStartVNode = oldChildren[++oldStartIdx]
    } else if (oldEndVNode == undefined) {
      // 若最后一个旧子节点为 undefined，则旧子节点数组头指针 --，指针回溯重新遍历
      oldEndVNode = oldChildren[--oldStartIdx]
    } else if (sameVNode(oldStartVNode, newStartVNode)) {
      // 第一个旧子节点和第一个新子节点对比是否相等
      patchVNode(oldStartVNode, newStartVNode)
      // 两边相等，则可以将新节点的真实 DOM 替换为旧节点的真实 DOM （不变）
      if (newStartVNode) newStartVNode.elm = oldStartVNode?.elm
      // 最后，将头指针后移一位，第一个子节点指向为下一个，表示前面的子节点已经通过条件，不再参与对比
      oldStartVNode = oldChildren[++oldStartIdx]
      newStartVNode = newChildren[++newStartIdx]
    } else if (sameVNode(oldEndVNode, newEndVNode)) {
      // 最后一个旧子节点和最后一个新子节点对比是否相等
      patchVNode(oldEndVNode, newEndVNode)
      // 两边相等，则可以将新节点的真实 DOM 替换为旧节点的真实 DOM （不变）
      if (newEndVNode) newEndVNode.elm = oldEndVNode?.elm
      // 最后，将末尾指针前移一位，最后一个子节点指向为末尾的前一个，表示两边末尾子节点已经通过条件，不再参与对比
      oldEndVNode = oldChildren[--oldEndIdx]
      newEndVNode = newChildren[--newEndIdx]
    } else if (sameVNode(oldStartVNode, newEndVNode)) {
      // 第一个旧子节点和最后一个新子节点对比是否相等
      patchVNode(oldStartVNode, newEndVNode)
      // 两边相等，则可以将最后一个新节点的真实 DOM 替换为第一个旧节点的真实 DOM
      if (newEndVNode) newEndVNode.elm = oldStartVNode?.elm
      // 由于第一个旧子节点匹配到的是最后一个新子节点，为了页面渲染时两边排序正确，需要将这第一个旧子节点的真实DOM移动到旧子节点数组的最后一个，与新子节点数组顺序对等
      oldParentElm.insertBefore(oldStartVNode.elm, oldEndVNode?.elm.nextSibling)
      // 最后，将旧子节点头指针后移一位，新子节点末尾指针前移一位，表示两边的第一个和最后一个对比相等，不再参与对比
      oldStartVNode = oldChildren[++oldStartIdx]
      newEndVNode = newChildren[--newEndIdx]
    } else if (sameVNode(oldEndVNode, newStartVNode)) {
      // 最后一个旧子节点和第一个新子节点对比是否相等
      patchVNode(oldEndVNode, newStartVNode)
      // 两边相等，则可以将第一个新节点的真实 DOM 替换为最后一个旧节点的真实 DOM
      if (newStartVNode) newStartVNode.elm = oldEndVNode?.elm
      // 由于最后一个旧子节点匹配到的是第一个新子节点，为了页面渲染时两边排序正确，需要将这最后一个旧子节点的真实DOM移动到旧子节点数组的第一个，与新子节点数组顺序对等
      oldParentElm.insertBefore(oldEndVNode.elm, oldStartVNode?.elm.nextSibling)
      // 最后，将旧节点末尾指针前移一位，新子节点头指针后移一位，表示两边的最后一个和第一个对比相等，不再参与对比
      oldEndVNode = oldChildren[--oldEndIdx]
      newStartVNode = newChildren[++newStartIdx]
    } else {
      // 以上条件都不满足，进行查找
      /**
       * keyMap: 临时创建一份用于存储有设置 key 属性的虚拟节点的对象，用于存储子节点的 index 下标位置
       *
       */
      const keyMap = {}
      // 通过旧子节点数组拿取到拥有 key 属性的子节点 map
      /**
       * [{ key: 'a',elm: '...' },{ key: 'b',elm: '...' },{ key: 'c',elm: '...' }...]
       * =>>
       * { a:0,b:1,c:2 }
       */
      for (let i = oldStartIdx; i <= oldEndIdx; i++) {
        if (oldChildren[i] === undefined) {
          continue
        }
        const key = oldChildren[i].key
        if (key) keyMap[key] = i
      }

      // 通过新子节点的 key 判断，旧子节点 map 中是否有相同的新子节点数据
      let idxInOld = keyMap[newStartVNode.key]
      if (idxInOld) {
        // 如果旧子节点中有当前遍历到的新子节点
        // elmMove: 当前遍历到的旧子节点
        const elmMove = oldChildren[idxInOld]
        // 通过 patchVNode() 将新子节点的数据替换到 elmMove 临时变量中
        patchVNode(elmMove, newStartVNode)
        // 原有的旧子节点数组中，对标当前遍历的旧子节点设为 undefined
        oldChildren[idxInOld] = undefined
        // 将最终具备相等的新子节点数据的 elmMove 临时变量的真实 DOM，插入到旧 DOM 中的顺位第一个子节点标签后面
        oldParentElm.insertBefore(elmMove.elm, oldStartVNode.elm)
        /**
         * 简单理解：当新子节点数组中存在有与旧子节点相等的节点数据时，创建一个临时变量 elmMove，将相等的新子节点数据复制到临时变量中，
         * 之后，将原来的旧子节点数据设为 undefined，最后将 elmMove的真实DOM（相等的新子节点）插入到页面中的旧 DOM 的第一个子节点标签后面
         * 然后新子节点数组头指针 ++
         */
      } else {
        // 若旧子节点中没有当前遍历到的新子节点，则说明此新子节点是一个新的节点，需要创建，且插入到第一个旧子节点的后面
        oldParentElm.insertBefore(
          createElement(newStartVNode),
          oldStartVNode.elm
        )
      }
      // 遍历的同时，新子节点数组头指针 +1，即拿每个旧子节点都遍历一次新子节点数组
      newStartVNode = newChildren[++newStartIdx]
    }
  }

  // 循环结束，若有剩余则新增/删除
  if (oldStartIdx > oldEndIdx) {
    // 如果旧子节点数组头指针大于末尾指针，则表示新子节点数组有多余的，则根据新子节点数组头指针遍历末尾指针将剩余的部分新子节点数组进行新增
    const before = newChildren[newEndIdx + 1]
      ? newChildren[newEndIdx + 1].elm
      : null
    for (let i = newStartIdx; i <= newEndIdx; i++) {
      oldParentElm.insertBefore(createElement(newChildren[i]), before)
    }
  } else {
    // 如果旧子节点数组头指针小于末尾指针，则表示旧子节点数组有剩余的，则根据头指针遍历末尾指针将剩余的部分旧子节点数组进行删除
    for (let i = oldStartIdx; i <= oldEndIdx; i++) {
      oldParentElm.removeChild(oldChildren[i].elm)
    }
  }
}

// 根据 key 属性判断新旧子节点是否为同一个
function sameVNode (oldVNode, newVNode) {
  return oldVNode.key === newVNode.key
}
```

`createElement.js`：

> 根据虚拟 DOM 结构创建真实 DOM 节点：

```javascript
/**
 * 创建真实 DOM 节点 createElement() 函数
 * @returns {Element} dom 真实DOM
 *
 * @param {Object} vnode 虚拟节点
 * 根据虚拟节点结构创建对应的真实 DOM 节点
 */

export default function createElement (vnode) {
  // 创建节点
  let domNode = document.createElement(vnode.sel)

  // 判断子节点 children 是否为 undefined
  if (vnode.children === undefined) {
    // children: undefined，则代表最后一层节点，没有子节点，取文本内容
    domNode.innerText = vnode.text
  } else if (vnode.children instanceof Array) {
    // children: []，代表有子节点，遍历子节点数组，递归进行创建真实 DOM，重复上面的逻辑判断操作
    for (const child of vnode.children) {
      let childDom = createElement(child)
      domNode.appendChild(childDom)
    }
  }

  // 补充 vnode 虚拟节点的属性
  vnode.elm = domNode
  return domNode
}
```

使用：

```javascript
import h from './utils/h'
import patchVNode from './utils/patchVNode'

let container = document.getElementById('container')

const vnode1 = h('ul', {}, [
  h('li', { key: 'a' }, 'a'),
  h('li', { key: 'b' }, 'b'),
  h('li', { key: 'c' }, 'c'),
  h('li', { key: 'd' }, 'd'),
  h('li', { key: 'e' }, 'e')
])

const vnode2 = h('ul', {}, [
  h('li', { key: 'c' }, 'c'),
  h('li', { key: 'b' }, 'b'),
  h('li', { key: 'e' }, 'e'),
  h('li', { key: 'a' }, 'a'),
  h('li', { key: 'd' }, 'd')
])

patchVNode(container, vnode1)

document.querySelector('#btn').addEventListener('click', () => {
  patchVNode(vnode1, vnode2)
})
```

## render() 渲染函数

### Vue 组件渲染方式

Vue2 根据 SFC 单组件文件和 `Vue.component()` 提供了 4 种方式来创建生成 `.vue` 组件的视图层，分别是 ：

选项式：

- **`template` 属性：直接通过字符串的形式编写 HTML 代码来生成视图区域**

  ```javascript
  Vue.component('btn',{
  	name: 'btn',
  	template: `<button>123</button>`
  })
  ```

- **`el` 属性 / `$mount()` 方法：初始化，指定某个标签的 `id` 作为渲染根容器，替换 `template` 属性**

  ```javascript
  Vue.component('app',{
  	name: 'App',
      el: '#box'
  })
  
  /* 效果等价 */
  
  const app = new Vue({ data: {} })
  app.$mount('#box')
  ```

  > 注意：
  >
  > - **在初始化 Vue 根实例时，要么使用 `el`，要么使用 `$mount`，后者可以延迟挂载**
  > - **既有 `el `也有 `template` 时，`template` 的优先级高于`el `**

- **`render(createElement){}`： Vue2 提供的渲染函数，可通过 `createElement` 方法使用函数式来定义虚拟 DOM 的结构，并动态生成 HTML 视图。**

  ```javascript
  Vue.component('div',{
      name: 'div',
      render(createElement){
          return createElement('h','一个 p 标签',{ attrs: { ... } })
      }
  })
          
  /* 对应生成： */
  <p>一个 p 标签</p>
  ```

  **通过 `render()` 函数返回的都是虚拟 DOM 节点，所以在渲染过程中， `render(){}` 优先级大于 `template` 属性。**

SFC 单文件：

-  **`<template>` ：在 SFC  单文件组件中，直接 通过 `<template>` 模板标签来定义组件的 HTML 视图，优先级大于一切。**

> 执行优先级：**`<template>` 组件模板标签   >  `render(){}` 虚拟 DOM 渲染函数  >  `template` 字符串模板属性**
>
> > 注意：
> >
> > - **当 `.vue` 组件中定义了 `<template>` ，改变了 `data` 值，不会触发 `render(){}` 渲染函数；**
> > - **若没有 `<template>` 模板标签，修改了 `data` 值，会触发 `render(){}` 渲染函数进行重绘**。

#### 内部解析渲染流程

![](media/template 标签渲染过程.jpeg)

由图上可以看出，**`<template>` 标签的代码会先经过 `@vue/compiler-core` 插件转化成 AST 树之后被封装成一个 `render()` 函数，最后渲染到页面上。**

### 介绍

Vue 推荐使用 `<template>` 模板标签来创建组件的 HTML 视图层，但在一些业务场景中，如果需要**完全的 JavaScript  能力来控制视图层的渲染，那么可以使用 `render(){}` 渲染函数来实现，它在渲染阶段时执行，比 `<template>` 模板更接近编译器，内部是通过生成虚拟 DOM 给 Vue 的响应式初始化**。

> 更多的情况是：**过多的 `v-if / v-else` 来定义业务逻辑，导致了 `<template>` 内代码冗长，重复性大，所以通过编程能力来解决这类问题是最适合不过的**。

```vue
<script>
export default {
    render(createElement){
        // 也可以写成 h('div',{},'xxx') 或 h('div','xxx')
        return creatElement('div',{},'xxx') // 生成 虚拟DOM
    }
}
</script>
```

作用：**使用`createElement()` 函数，通过传入的数据模型生成一个 VNode节点，render 函数得到这个 VNode 节点之后，转换为 AST 抽象树，返回给 Vue.js 的 mount 函数，转成真实 DOM 节点，并挂载到根节点上，最后渲染到 HTML 页面中。**

注意：**使用 `render()` 方法的 `.vue` 子组件一定不能有 `<template>` 标签，否则会渲染为空白（因为 `<template>` 标签的优先级大于 `render()`）。**

> **`createElement()` 方法返回的并不是一个真实 DOM，而是一个 `createNodeDescription` 对象，它用于给 Vue 描述在页面上应该渲染一个什么样的节点及节点的属性描述信息，这样的节点被称为 `虚拟节点 （Virtual Node）`，简称为 `VNode`。**
>
> 注：*`h()` 是 `createElement()` 方法的简写，作用是生成虚拟 DOM （VNode）。*

#### 响应式

![](media/响应式原理.png)

> 由此图可以看出，**`render()` 函数在 Vue 响应式过程中，扮演着最终的页面渲染角色。主要负责对数据的变化进行虚拟 DOM 更新，最后再借由虚拟 DOM 更新页面**。

#### 组件中引入使用

使用 `render()` 函数来生成一个子组件，可以是一个**没有 `<template>` 的 `.vue` 组件**或是一个**符合 Vue 选项的 `.js` 文件**。

定义子组件：

- `dom.vue` 方式：

```vue
<script>
export default {
  name: 'dom',
  props: {
      text: String
  },
  render (h) {
    return h(
      'div',
      {
        class: 'main'
      },
      this.text
    )
  }
}
</script>
```

- `dom.js` 方式：

```javascript
export default {
  name: 'dom',
  render (h) {
    return h(
      'div',
      {
        class: 'main'
      },
      '我是一个div'
    )
  }
}
```

组件中引入：

```vue
<template>
  <dom></dom>
</template>

<script>
import dom from '@/components/dom'
export default {
  components: {
    dom: dom
  }
}
</script>
```



### createElement() 函数

#### 语法

```js
/**
	@returns {VNode}
	@params {String | Object | Function} <tagName> 标签名
	@params {Object} 标签的属性描述信息
    @params {String | Array} 标签的子节点
    		String : 表示为文本节点
    		Array : 表示为多个子标签虚拟节点，由 createElement() 创建
*/
createElement(<tagName>,<attrs>,<children>)
```

##### 示例

###### 单文本节点

```javascript
createElement('div',{ class: 'div' },'我是一个div')
/*生成*/
<div class="div">我是一个div</div>

createElement('div','我是一个div')
/*生成*/
<div>我是一个div</div>
```

###### 多个子标签节点

```javascript
createElement('div',{ class: 'div' },['我是一个div',createElement('我是一个p',{},'p')])
/*生成*/
<div>
	我是一个div
	<p>我是一个p</p>
</div>

createElement('ul',{}, this.list.map(item =>createElement("li",item)))
/*生成*/
<ul>
	<li></li>
	<li></li>
	<li></li>
</ul>
```

###### 子组件节点

```javascript
// 也可以插入子组件
createElement('div',{},[createElement(ChildComponent,{ props: { name: 'child-name' } })])
/*生成*/
<div>
	<child-component name="child-name"/>    
</div>
```

##### 示例

```vue
<script>
export default {
  name: "CreateElement",
  data() {
    return {
      list: [1, 2, 3, 4, 5],
    };
  },
  render(h) {
    /**
     * h() 是 createElement 的简写
     * h(tag, attrs, children) 方法有三个参数:
     *  1. tag: 标签名
     *     -- String：字符串，即 HTML 标签
     *     -- Object：对象，即 Vue 组件
     *  2. attrs: 属性
     *  3. children: 子节点
     *     --- String：字符串，即文本节点
     *     --- Array：子节点数组，包含采用多个 h() 进行构建的子节点
     *    标签渲染的顺序按照数组中的顺序进行渲染，第一个若为字符串，则渲染父节点的文本节点，否则渲染为父节点的子节点
     */
    return h(
      "div",
      {
        attrs: {
          id: "render",
          class: "form-panel",
        },
      },
      [
        "这是一个表单",
        h(
          "ul",
          {},
          this.list.map((item) => h("li", {}, item)),
        ),
        h("p", {}, "Hello World!"),
      ],
    );
  },
};
</script>

```

#### props 属性描述

**`createElement()` 函数可以生成 DOM 原生标签或者 Vue 子组件**，第二个参数（组件/标签属性描述信息）参数如下：

##### DOM 原生属性

```javascript
{
    /* -------------- DOM 原生标签相关 ---------------- */
    /* 与 v-bind:class 的写法一致 */
    'class': {
        main: true,
        pager: false
    },
    /* 与 v-bind:style 的写法一致，接收字符串、对象或对象数组 */
    style: {
        marginTop: '12px',
        color: () => ''
    },
    /* DOM 标签的原生属性，类似于 id、dataset、aria-xx ... */
    attrs: {
        id: 'main',
        dataset: {
            
        }
    },
    /* DOM 标签的原生 API，如 innerHTML、innerText..等等，等价于 v-html 、v-text... */
    domProps: {
        innerHTML: '<div>我是一个 div </div>'
    },
    /* DOM 的事件监听器定义，但不支持 v-on:keyup.enter 的事件修饰符，需要在事件回调函数中自定义处理或使用替换字符 */
    on: {
        click: (e) => {
            console.log(e.target)
        },
        keyup: (e) => {
            if(e.keyCode === 20) {
                //...
            }
        } 
    },
}
```

> 示例：
>
> ```javascript
> export default {
>   name: 'dom',
>   render (h) {
>     return h(
>       'form',
>       {
>         class: 'form-wrapper',
>         style: {
>           width: '100%',
>           marginTop: '15px'
>         },
>         attrs: {
>           id: 'form',
>           action: 'http://localhost:8080/',
>           method: 'post',
>           enctype: 'multipart/form-data'
>         },
>         domProps: {
>           dataset: {
>             type: 'submit'
>           }
>         },
>         on: {
>           submit: e => {
>             console.log(e)
>           }
>         }
>       },
>       [
>         h('input', {
>           class: 'input',
>           style: { width: '100%', height: '35px' },
>           attrs: {
>             name: 'userName',
>             placeholder: '请输入用户名',
>             autocomplete: 'off'
>           },
>           on: {
>             change: e => {
>               console.log(e)
>             }
>           }
>         })
>       ]
>     )
>   }
> }
> ```
>
> 生成如下 DOM 结构：
>
> ```html
> <form id="form" action="http://localhost:8080/" method="post" enctype="multipart/form-data" class="form-wrapper" style="width: 100%; margin-top: 15px;">
>     <input name="userName" placeholder="请输入用户名" autocomplete="off" class="input" style="width: 100%; height: 35px;">
> </form>
> ```

##### 组件相关属性

```javascript
{
    /* -------  组件相关 ------------ */
    /* 子组件的 props 参数，当 h() 第一个参数为组件时，props 属性生效 */
    props: {
        handler: () => {
            console.log('这是一个组件')
        }
    },
    /* 仅用于组件定义原生事件监听器，等价于 @click.native="" */
    nativeOn: {
        click: () => {}
    },
    /* 自定义指令集 */
    directives: [
        /* 使用 v-custom-directive:foo.bar="1+2" */
        {
            name: 'custom-directive', // 指令名
            rawName: 'v-customDirective:foo.bar', // 指令参数结构
            value: '2', // expression 表达式计算的结果值
            expression: '1 + 1', // 指令的表达式，可以是 String | Boolean | Function
            arg: 'foo', // 属性名
            modifiers: { // 描述符
                bar: true
            }
        }
    ],
    /* 该组件的作用域插槽。格式为 props => VNode | Array<VNode> */
    /* 注：render() 的插槽必须是提前给好要渲染的实体，给予外部直接通过 this. */
    scopedSlots: {
        /* 默认插槽 */
        default: props => createElement('span',props.text),
        /* 具名插槽 */
        customName: props => createElement('div',props.text)
    },
    /* 如果该组件是作为其他组件的插槽组件，则 slot 需指令插槽名称 */
    slot: '',
    // 组件的 key 属性
    key: '',
    // 组件的 ref 属性
    ref: '',
    /* 如果 render() 函数中给定了多个相同的 ref，那么 refInFor 必须设为 true，且 ref 结果为一个数组 */
    refInFor: true
}
```

> 示例：
>
> `component-a.vue`：
>
> ```javascript
> <script>
> import iButton from './i-button/index.vue'
> /* 根据已有的 directives 和 i-button 渲染一个按钮组件 */
> export default {
>   name: 'componentA',
>   render: function (h) {
>     return this.$createElement(iButton, {
>       props: {
>         className: 'i-btn',
>         text: '提交',
>         type: 'button'
>       },
>       nativeOn: {
>         click: e => {
>           console.log(this.$refs) // submitBtn: [VueComponent]
>           console.log('button 点击了', e)
>         }
>       },
>       directives: [
>         {
>           name: 'hasRole',
>           rawName: 'v-hasRole:button.submit',
>           arg: 'button',
>           modifiers: {
>             submit: true
>           },
>           expression: function () {
>             return [0, 1, 2, 3, 4, 5].filter(item => item >= 2)
>           },
>           value: [0, 1, 2, 3, 4, 5].filter(item => item >= 2)
>         }
>       ],
>       key: 'btn'
>     })
>   }
> }
> </script>
> 
> ```
>
> 渲染结果：
>
> ```html
> <component-a 
>              className="i-btn" 
>              type="button" text="提交" 
>              @click.native="(e) => {/*...*/}" 
>              v-hasRole:button.submit="[0, 1, 2, 3, 4, 5].filter(item => item >= 2)" 
>              key="btn">
> </component-a>
> ```

#### 设置 ref 

若想要为 `render()` 函数渲染的组件设置 `ref`，使用 `h()` 是无法通过 `this.$refs` 获取到的，需要使用 `this.$createElement()` 方法替换。

> 原因：Vue 在创建实例时，通过 `render()` 函数来渲染 DOM 树，而在 `render()` 方法中又通过 `createElement()` 方法来渲染子组件或标签，此时标签或子组件还在渲染过程中，而 `ref` 是用于组件注册时引用组件信息的，但 `ref` 本身又是作为 `createElement()` 的渲染结果返回，在初始化渲染时子组件还并未渲染完成，所以无法访问 `createElement()` 为子组件定义的 `ref`。 

解决办法：**将 `h() || createElement()` 替换为 `this.$createElement()` 方法。**

注意点：**`this.$createElement()` 定义的 `ref` 只在子组件内部使用，在父组件外是无法通过 `this.$refs` 访问到的。**

> 问题：**若 `render()` 方法无法访问 `this`，需使用 `function (){}` 定义，不能使用箭头函数 `()=>{}`，因为箭头函数没有作用域就没有 `this`。**

```vue
<script>
import iButton from './i-button/index.vue'
export default {
  name: 'componentA',
  render: function (h) {
    return this.$createElement(iButton, {
      nativeOn: {
        click: e => {
          // 访问当前组件的 refs 
          console.log(this.$refs) // submitBtn: [VueComponent]
          console.log('button 点击了', e)
        }
      },
      key: 'btn',
      ref: 'submitBtn',
      refInFor: true
    })
  }
}
</script>
```

##### $createElement()

作用：**Vue 实例的 `createElement()`，为当前组件创建 `VNode` 并渲染。**

> 内部调用的是 `createElement()`方法。

#### 插槽

##### 原生 HTML 标签

前提：由于 `createElement()` 可以渲染原生 HTML 标签 和 Vue 组件两种：

- Vue 组件可以通过定义 `<slot>` 标签和传入 `scopedSlots` 属性来实现插槽效果；
- 但是原生 HTML 标签并没有这个操作；所以 **`createElement()` 支持在渲染原生 HTML 标签时不需要声明 `slot` 插槽，而直接由外部父组件传入子节点，由 `this.$slots.default` 进行接收，最后作为根节点的子节点内容传入即可**。

```vue
<script>
export default {
  render(h) {
    console.log(this.$slots) // {default: [VNode, VNode]}
    return h('div', {}, this.$slots.default)
  }
}
</script>
```

```vue
<son>
  <!-- 直接传入子节点，由 <son> 的 $slots.default 接收 -->
  <p>123</p>
  <p>456</p>
</son>
```

##### 组件

`render()` 函数提供了 **`scopedSlots` 属性来向要渲染的组件传递插槽内容**。

- **`default`：渲染默认插槽内容**
- **`xxx`：渲染具名插槽内容**

```vue
<template>
	<render-son name="Jack"></render-son>
</template>

<script>
import son from './son'
export default {
  components: {
    son,
    'render-son': {
      props: {
        name: {
          type: String,
          default: '123456'
        }
      },
      render(h) {
        const self = this
        return h(son, {
          scopedSlots: {
          	// 渲染 <son> 组件并传递默认插槽的内容为 <span> Jack </span>，接收 props 的内容来填充。
            default: function () {
              return h('span', this.name)
            },
            // 渲染具名插槽的内容
            scopeSlot: function () {
              return h('span', 'span')
            }
          }
        })
      }
    }
  }
}
</script>
```

##### 作用域插槽

- **如果要用渲染函数向父组件中传递作用域插槽，可以利用 VNode 数据对象中的 `scopedSlots` 字段，根据指定插槽名称作为一个方法传入数据过去，就是一个作用域插槽了**

定义：

```vue
<script>
export default {
  render(h) {
    return h('div', {}, [
        this.$slots.default,
        h('footer',{},this.$scopedSlots.footer({ title: '底部栏' }))
    ])
  }
}
</script>
```

使用：

```vue
<template>
	<render-son name="Jack">
    	<header>头部栏</header>
        <template #footer="scope">
			<footer>{{scope.title}}</footer>
		</template>
    </render-son>
</template>
```



#### $vnode

作用：**返回当前模板生成的 VNode 虚拟 DOM 对象**。其中包含了 DOM 结构之外，Vue 还对其封装了其他的相关属性。

```javascript
console.log(this.$vnode) // VNode {tag: 'vue-component-4-Son', data: {…}, children: undefined, text: undefined, elm: main, …}
```

#### 使用 v-model 双向数据绑定

由于 `createElement()` 并没有 `v-model` 的双向数据绑定，所以需要手动实现双向数据绑定操作。

子组件：

```vue
<script>
export default {
  name: 'iInput',
  props: {
    value: {
      type: String,
      default: ''
    },
    type: String,
    placeholder: String
  },
  render(h) {
    const self = this
    return h('input', {
      domProps: {
        value: self.value,
        placeholder: self.placeholder
      },
      on: {
        input: function (e) {
          self.$emit('input', e.target.value)
        }
      }
    })
  }
}
</script>
```

父组件：

```vue
<template>
	<i-input :value="userName" @input="setInputValue" type="text" placeholder="请输入用户名"></i-input>
</template>

<script>
export default {
    data(){
        return  {
            userName: ''
        }
    },
    methods {
    	setInputValue(e) {
            this.userName = e
        }
	}
}
</script>
```

#### 事件 & 按键修饰符

​	由于 `createElement()` 函数中的 `on` 属性提供了对应的修饰符来替换 Vue 组件 `<template>` 中提供的 `.passive`、`.capture` 和 `.once` 事件修饰符。

- **`&`：等价于 `.passive`**
- **`!`：等价于 `.capture`**
- **`~`：等价于 `.once`**

示例：

```javascript
{
    on: {
        '&click': (e) => {}, // 等价于 v-on:click.passive
        '!click': (e) => {}, // 等价于 v-on:click.capture
        '~click': (e) => {}, // 等价于 v-on:click.once
        '~!click': (e) => {} // 等价于 v-on:click.capture.once 或 v-on:click.once.capture
    }
}
```

```javascript
<script>
export default {
  render(h) {
    return h('div', {
      on: {
        '&click': function (e) {
          console.log('v-on:click.passive')
        },
        '!mouseenter': function () {
          console.log('v-on:mouseenter.capture')
        },
        '~mousemove': function () {
          console.log('v-on:mousemove.once')
        },
        '~!mouseover': function () {
          console.log('v-on:mouseover.once.capture')
        }
      }
    })
  }
}
</script>
```

#### 手写 createElement 函数

```javascript
/**
 * 自定义实现 createELement() 渲染函数
 * @param {String} tag 标签名
 * @param {Object} props 属性集
 * @param {String | Array | Object} children 文本节点 | 子标签
 */

function h(tag, props, children) {
  var el

  if (typeof tag !== 'string') return

  el = document.createElement(tag)

  // 遍历 props 属性集
  for (const key in props) {
    if (Object.hasOwnProperty.call(props, key)) {
      const element = props[key]

      switch (key) {
        case 'class':
          el.className = element
          break
        case 'style':
          bindStyle(el, element)
          break
        case 'dataset':
          bindDataSet(el, element)
          break
        default:
          // 绑定事件，onClick：截取 onC 之后的字符并小写化
          if (/^on[A-Z]/.test(key)) {
            el.addEventListener(key.slice(2).toLowerCase(), element)
          } else {
            el.setAttribute(key, element)
          }
      }
    }
  }

  if (typeof children !== 'object') {
    el.innerHTML = children
  } else {
    // 绑定子标签
    for (const key in children) {
      if (Object.hasOwnProperty.call(children, key)) {
        const element = children[key]
        if (typeof element === 'string') {
          // 文本子节点
          el.appendChild(document.createTextNode(element))
        } else {
          // h() vnode 子标签
          el.appendChild(element)
        }
      }
    }
  }

  return el // 返回 vnode 对象
}

// 遍历绑定 style 样式对象
function bindStyle (el, object) {
  for (const key in object) {
    if (Object.hasOwnProperty.call(object, key)) {
      const element = object[key]
      el.style[key] = element
    }
  }
}

// 遍历绑定 dataset 对象
function bindDataSet (el, object) {
  for (const key in object) {
    if (Object.hasOwnProperty.call(object, key)) {
      const element = object[key]
      el.setAttribute(`data-${key}`, element)
    }
  }
}

const node = h(
  'div',
  {
    id: 'main',
    class: 'main',
    style: { fontSize: '12px', color: 'red' },
    dataset: {
      data: '123'
    },
    onClick: function () {
      console.log('点击事件')
    }
  },
  [
    '我是一个 div',
    h('p', { style: { fontSize: '26px', color: 'blue' } }, [
      '我是一个p标签',
      h('span', { style: { color: 'blue' } },'我是一个span标签')
    ])
  ]
)

document.body.appendChild(node)
```

### renderError() 渲染错误函数

作用：**当 `render()` 函数渲染出错时，为保证质量提供的备选方案输出**。语法与 `render()` 一致，也是返回虚拟 DOM。

注意：**`renderError()` 方法只在开发者环境下工作。**这个功能配合 hot-reload 非常实用。

```javascript
new Vue({
  render (h) {
    throw new Error('oops')
  },
  renderError (h, err) {
    return h('pre', { style: { color: 'red' }}, err.stack)
  }
}).$mount('#app')
```

### Vue.compile() 模板编译

作用：**将一个模板字符串编译成 `render()` 函数，提供给 Vue 实例渲染。**

注意：**`Vue.compile()` 是 `render()` 函数底层实现的 API ，只在 完整版的 `vue.js` 中可用，日常开发中所使用的仅仅是 Vue 的核心库，是削减版，少了很多底层相关的方法。**

> 需自己通过引入 `https://cdn.bootcdn.net/ajax/libs/vue/2.7.14/vue.min.js` 完整版的才有 `Vue.compile()` 方法。

```javascript
var res = Vue.compile('<div><span>{{ msg }}</span></div>')

new Vue({
  data: {
    msg: 'hello'
  },
  render: res.render,
  staticRenderFns: res.staticRenderFns
})
```

## JSX

### 介绍

JSX 全称 `JavaScript + XML`，即在 JavaScript  中写 XML 语言，**JSX 是一种 JavaScript 的扩展**。因为 JavaScript 的语言特性，所以 **JSX 既具备了 JavaScript 的灵活性，同时又兼具了 HTML 的语义化和直观性**。在重复率高、活度强的组件采用 JSX 来编写非常合适。

#### 为什么需要 JSX？

> 因为渲染同一段内容，若使用 `createElement()` 方法来生成，那么编写的代码过于繁杂，且可读性会比较差，而 JSX 是直接以 XML 的格式来编写一段生成的内容，更人性化、且更具可读性。
>
> 如下：
>
> > 假设要生成这段 HTML 代码：
> >
> > ```html
> > <p class="p">
> >     哈哈哈
> >     <span class="span">嘿嘿嘿</span>
> > </p>
> > ```
> >
> > > 使用 `createElement()` 代码：
> > >
> > > ```javascript
> > > render(h){
> > >     return h('p',{ class: 'p' },['哈哈哈',h('span',{ class: 'span' },'嘿嘿嘿')])
> > > }
> > > ```
> > >
> > > 使用 `JSX` 代码：
> > >
> > > ```jsx
> > > render(){
> > >     return (<p class="p">
> > >    			 哈哈哈
> > >     	<span class="span">嘿嘿嘿</span>
> > > 	</p>)
> > > }
> > > ```
> >
> > 可以看出，`JSX` 代码一目了然且更方便。

#### 依赖库

在 Vue 2 中，JSX 的编译需要依赖 `@vue/babel-preset-jsx` 和 `@vue/babel-helper-vue-jsx-merge-props` 这两个包。前面这个包来负责编译 JSX 的语法，后面的包用来引入运行时的 `mergeProps` 函数。

> Vue 2.6+ 版本不需要这两个包了。

```shell
npm install @vue/babel-plugin-transform-vue-jsx @vue/babel-helper-vue-jsx-merge-props babel-plugin-syntax-jsx --save-dev
```

##### babel.config.js 配置

```javascript
module.exports = {
  "presets": ["@babel/preset-env"],
  "plugins": ["@vue/babel-preset-jsx"]
}
```

#### 开始使用

JSX 采用 `.jsx` 作为文件后缀名，在使用上符合 Vue2 的 options 语法即可，其他照常引入。

```jsx
export default {
  name: "UseJSX",
  props: {},
  render() {
    return <span>111</span>;
  },
};
```

```vue
<template> <UseJSX></UseJSX> </template>

<script>{
import UseJSX from './UseJSX'
export default {
    components: {
        UseJSX
    }
}
</script>
```

### 语法

注意：**JSX 必须只有一个根节点。除了可渲染 HTML 标签之外，也可渲染 自定义组件。**

#### {} 文本/变量插值

- **JSX 中文本/变量使用 `{}` 单大括号进行解析输出。**

  > *Vue 使用 `{{}}` 双大括号*

```javascript
const name = 'Vue'
const element = <h1>Hello, { name }</h1>
```

#### class 绑定

固定绑定：

```jsx
render(){
    return <form class="form"></form>
}
```

动态绑定：

```jsx
<!-- 单个类名绑定 -->
<form class={ name === '0' ? 'form' : 'form-none' }></form>

<!-- 数组写法，可绑定多个类名 -->
<form class={['container', name === '0' ? 'form' : 'form-none']}></form>

<!-- 模板字符串写法，可绑定多个类名 -->
<form class={`container ${name === '0' ? 'form' : 'form-none}`}></form>
             
<!-- 对象写法，可绑定多个类名 -->
<form class={{ container: true, dark: this.isDark }}></form>
             
<!-- 也可以通过 computed\methods... 等选项来绑定类名 -->
```

#### {{ key:value }} style 样式绑定

样式绑定**需使用 `{{}}` 插值表达式来解析，属性名采用驼峰式写法，值使用 "" 双引号**。

> `import` 引入样式，可直接使用

```jsx
import "./style.scss"

render(){
    return <form class="form" style={{ marginTop: "15px" }}></form>
}
```

#### 条件渲染

- 使用 **`if/elseif`、`switch`** 或者**三元表达式 ** 等语句在外部判断 `return` 的 JSX。

```jsx
export default {
  props: {
    type: String
  },
  render () {
    const { type } = this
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
const element = icon ? <span class="icon"></span> : null;

<!-- 注: if/switch 只能在HTML标签外书写 -->
<div class="body-item left flex-center" style={{ flex: '3' }}>
   { this.isDark ? <img src={this.icon} alt="icon" /> : null }
</div>
```

#### 循环渲染

> **JSX 本质上是 JavaScript ，只不过是支持了 XML 的语法及对应的语法糖而已，所以在 JSX 中可以同时编写 JavaScript 和 XML 代码。**
>
> 注意：**JavaScript 的代码需包含在 `{}`  表达式中执行。**

- 使用 `for` 循环或 `map()` 循环变量来渲染 JSX

```jsx
import './style.css'

export default {
  data () {
    return {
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
  },
  render () {
    const { skills } = this

    return (
      <ul>
        {
          skills.map(skill => {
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

#### 属性绑定

##### key={value} 单个绑定

- **使用 `key={value}` 的形式为组件的某个属性绑定值**。等价于 `v-bind:key="value"`。

```jsx
<span class={'none'}></span>
```

##### {...attrs} 批量绑定

- **使用 `{...attrs}` 解构的形式为组件绑定多个属性值，`attrs` 必须是一个对象**。等价于 `v-bind="value"`。

```jsx
const attrs = { class: 'has', style: { marginLeft: '15px' } }

<span {...attrs}>已经有数据了哦！</span>
<!-- 等价于 class="has" style="margin-left: 15px;" -->
```

#### 事件绑定

##### onXxx={} 普通事件

- **采用 `onXxx` 驼峰式写法命名，`{}` 单插值表达式绑定回调方法**

```jsx
export default {
  methods: {
    submit (e) {
      console.log('提交', e)
    }
  },
  render () {
    return (
      <form class='form-wrapper' style={{ marginTop: '15px' }}>
        <button onClick={this.submit}>提交</button>
      </form>
    )
  }
}
```

- **`$event` 传参需包裹一个函数进行接收才能传递到方法体内**

```jsx
export default {
  methods: {
    submit (e, info) {
      console.log('提交', e, info)
    }
  },
  render () {
    const { submit } = this
    return (
      <form class='form-wrapper' style={{ marginTop: '15px' }}>
        <button onClick={$event => submit($event, 'info')}>提交</button>
      </form>
    )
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

#### v-show 指令

- **`JSX`  支持 `v-show` 指令。**

```jsx
<button v-show={this.show}></button>
```

#### v-model

- **`JSX`  支持 `v-model` 指令。**

```jsx
<input type="text" v-model={this.name}></input>
```

- 手动实现 `v-model`

```jsx
<input value={this.name} onInput={this.handleInput}></input>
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
        <header>{this.$slots.default ? this.$slots.default : '默认内容' }</header>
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

#### methods 中返回 JSX

- **可以定义`method`，然后在`method`里面返回`JSX`,然后在`render`函数里面调用这个方法，不仅如此，`JSX`还可以直接赋值给变量**。

```jsx
export default {
  methods: {
    renderFooter () {
      return <footer> 底部栏 </footer>
    }
  },
  render () {
    const header = <header>头部栏</header>
    return (
      <main>
        {header}
        {this.renderFooter()}
      </main>
    )
  }
}
```

#### 自定义组件

`JSX` 除了可以渲染标签外，也可以直接渲染组件。

- 只需要导入进来，**不用再在components属性声明了**，直接写在 `JSX` 中：

```jsx
import MyComponent from './my-component'

export default {
  render() {
    return <MyComponent>hello</MyComponent>
  },
}
```

## functional 函数式组件

### 概念

函数式组件是**一种没有任何 `data`数据状态 （Stateless）、没有上下文实例 `this`（Instanceless）、没有生命周期方法的纯展示型组件，它只接受外部传入的一些 `props` 参数。**

#### 特点

- **没有管理任何状态**
- **没有监听任何传递给它的状态**
- **没有生命周期方法**
- **只接收一些prop的函数**

#### 优点

- **快速，轻量**
- **渲染性能高**
  - **因为函数式组件只是函数，适合只依赖于外部数据传递而变化的组件**

#### 适用场景

- 一个简单的展示组件
- “高阶组件”用于接收一个组件作为参数，返回一个被包装过的组件
- v-for循环中每项通常都是很好的候选项

### functional 选项

Vue 提供了一个 **`functional` 选项**表示当前组价是一个函数式组件。取值：`[true|false]`

注意：**设定了 `funcitional` 选项的组件，不能有 `<template>` 模板标签，只能通过 `render()`函数来返回组件展示内容**。 

```vue
<script>
export default {
    functional: true,
    render(){
        
    }
}
</script>
```

注：**对函数式组件添加的 `ref` 引用，父组件是无法访问到的。**

### context 上下文对象

**当使用 `functional: true` 时，`render()` 就会有第二个参数 `context`，作为函数式组件的上下文对象进行传参。**

```javascript
export default {
    functional: true,
    render(h,context) {
        console.log(context) 
        // FunctionalRenderContext {data: {…}, props: {…}, children: Array(1), parent: VueComponent, listeners: {…}, …}
        return h('div',context.props.name)
    }
}
```

#### 属性参数

`context` 对象包含如下属性：

注意：**其实 `context` 的参数大部分都来自于 `createElement()` 的第二个参数 数据对象 中的内容。**

##### props 外部属性

作用：**函数式组件定义并接收到的所有 `prop` 属性**。

```vue
<script>
export default {
  functional: true,
  props: {
    name: String
  },
  render(h, ctx) {
    console.log(ctx.props.name) // Jack
    return h('div', {}, ctx.props.name)
  }
}
</script>
```

```vue
<i-article name="Jack"> </i-article>
```

##### parent 父组件引用

作用：**返回函数式组件的父组件实例引用。**

```vue
<script>
export default {
  functional: true,
  render(h, ctx) {
    console.log(ctx.parent) //  VueComponent {_uid: 2, _isVue: true, __v_skip: true, _scope: EffectScope, $options: {…}, …}
    return h('div', {}, ctx.parent.$data.name) 
  }
}
</script>
```

##### listeners 事件监听

作用：**返回父组件在函数式组件上注册的 `v-on` 事件监听器。**

- **`listener` 是 `data.on` 的别名**

```vue
<script>
export default {
  functional: true,
  render(h, ctx) {
    console.log('listener', ctx.listeners) //  {click: ƒ}
    console.log('data.on', ctx.data.on) //  {click: ƒ}
    return h('div', {}, ctx.props.name)
  }
}
</script>
```

```vue
<i-article @click="getDom"> </i-article>
```

##### injections 属性注入

作用：**若父组件与函数式组件使用了 `provide/inject` 进行通信传值，则会做一个 `inject` 的副本到 `context.injections` 属性中。等价于 `this.xxx`。**

```vue
<script>
export default {
  functional: true,
  inject: ['isSSR'],
  render(h, ctx) {
    console.log('injections', ctx.injections) // injections: {isSSR: () => true}
    return h('div', {}, ctx.props.name)
  }
}
</script>
```

```vue
<template>
  <i-article></i-article>
</template>

<script>
import article from './article'

export default {
  components: {
    'i-article': article
  },
  provide: {
    isSSR: () => true
  }
}
</script>
```

##### children DOM 子节点

前提：**当使用 `createElement()` 渲染原生 HTML 标签式，外部父组件传入的子节点会被视为默认插槽的内容放入到 `this.$slots.default` 当中，而函数式组件就是将 `this.$slots.default` 变为了 `context.children` ，它会包含了默认插槽的 VNode 子节点数组。**

> **同时会同步更新 `$slots` 、`slots()`  和 `scopedSlots` 3 个属性的内容，添加一个 `default` 对象，表示默认插槽实例。**

注意：这种操作**只适用于原生 HTML 标签。**

```vue
<script>
export default {
  functional: true,
  render(h, ctx) {
    console.log(ctx.childen)  // children: [VNode, VNode]
    return h('div', {}, [ctx.props.name, ctx.children])
  }
}
</script>
```

```vue
<i-article>
  <!-- 直接传入子节点，由 <i-article> 的 contenxt.children 接收 -->
  <p>123</p>
  <p>456</p>
</i-article>
```

##### slots() / scopedSlots 组件插槽

如果函数式组件中 `render()` 渲染的是带插槽的组件，那么以下参数就是有意义的：

- **`slots() / $slots / scopedSlots`：返回函数式组件中 `createElement()` 的 `scopedSlots` 属性定义的所有插槽组件实例对象**

###### slots() 和 scopedSlots 的区别

描述：两个作用差不多，区别在于 **`scopedSlots` 返回的是插槽的渲染函数，`slot()` 返回的是插槽的 VNode 节点数组。**

> 最主要的是：**`scopedSlots` 需要用来传递作用域插槽的数据，所以返回值的一个个函数**

```vue
<template>
  <div>
    <slot></slot>
    <slot name="other"></slot>
  </div>
</template>
```

```vue
<script>
import oSon from './oSon'

export default {
  functional: true,
  components: { oSon },
  props: {
    name: String
  },
  render(h, ctx) {
    console.log(ctx.scopedSlots) // { default: f(),other: f() }
    console.log(ctx.slots()) // { default: [VNode],other: [VNode] }
    console.log(ctx.props) // {name: 'Jack'}
    console.log(ctx.data)
    /**
     * {key: 'son1', ref: 'son', attrs: {age: '18'}, scopedSlots: {…}}
     */
    return h(oSon, ctx.data, ctx.slots().default)
  }
}
</script>
```

```vue
<son ref="son" name="Jack" age="18" key="son1">
  <p>123</p>
  <template v-slot:other>
    <p>456</p>
  </template>
</son>
```

###### slots() 和 children 的对比

为什么同时需要 `ctx.children`  和 `ctx.slot()` 两个属性？

先看这段代码：

```vue
<my-functional-component>
  <p v-slot:foo>
    first
  </p>
  <p>second</p>
</my-functional-component>
```

> 其中，`ctx.slots().default` 与 `ctx.children` 是一样的，都是接收的 `<p>second</p>` 标签，区别在于 `createElement()` 方法的定义，`createElement()` 方法**可以根据 `ctx.slots().default` 是否包含其他具名插槽来判断渲染的是不是组件，否则就是渲染原生 HTML 标签**。

##### data 组件内置属性

描述：`data` 会根据 `createElement()` 方法渲染的根节点分为原生 HTML 标签和组件 2 种来填充内容。

- **相当于 `createElement(name,{},children)` 的第二个参数 `{}` 数据对象。**

注意：**外部传入的属性会传递给 `context.data` 属性，且要作为 `createElement(name,ctx.data)` 第二个参数传入。**

> 由此可以看出，**先执行父组件，再执行子组件，子组件得到父组件传入的内容后再开始使用 `render()` 函数渲染，这一步需要我们显式传递 `ctx.data` 。**

###### 原生 HTML 标签

```vue
<script>
export default {
  name: 'iArticle',
  functional: true,
  props: {
    name: String
  },
  inject: ['isSSR'],
  render(h, ctx) {
    console.log('标签的 attrs 属性', ctx.data)
    /**
     * attrs: {id: 'main'}
       normalizedStyle: {}
       on: {click: ƒ}
       staticClass: "a"
       staticStyle: {margin-top: '10px'}
     */
    // 将外部传入的属性传入给 h() 函数对根节点进行渲染
    return h('div', ctx.data, [ctx.props.name, ctx.children])
  }
}
</script>
```

```vue
<i-article @click="getDom" class="a" style="margin-top: 10px" id="main"> </i-article>
```

###### 组件

```vue
<template>
  <div>
    <slot></slot>
    <slot name="other"></slot>
  </div>
</template>
```

```vue
<script>
import oSon from './oSon'

export default {
  functional: true,
  components: { oSon },
  props: {
    name: String
  },
  render(h, ctx) {
    console.log(ctx.scopedSlots) // { default: f(),other: f() }
    console.log(ctx.slots()) // { default: [VNode],other: [VNode] }
    console.log(ctx.props) // {name: 'Jack'}
    console.log(ctx.data)
    /**
     * {key: 'son1', ref: 'son', attrs: {age: '18'}, scopedSlots: {…}}
     */
    return h(oSon, ctx.data, ctx.slots().default)
  }
}
</script>
```

```vue
<son ref="son" name="Jack" age="18" key="son1">
  <p>123</p>
  <template v-slot:other>
    <p>456</p>
  </template>
</son>
```

**注：若父组件为函数式组件标签设定了 `ref`，父组件是无法获取该 `ref` 引用的，而是会保存到函数式组件的 `context.data.ref` 属性中。**



## 异常捕获机制

### errorCaptured() 错误捕获钩子

单组件的错误处理钩子，定义在 Vue 的选项中。

作用：**捕获子组件的错误并处理。当子组件发生错误时，会将错误对象向上传递，若父组件定义了 `errorCaptured()` 错误捕获钩子，则会在此处停止并处理**。

注意：**`errorCapture()` 只能捕获子组件，而无法捕获组件本身发出的错误。**

#### 参数

`errorCaptured()` 钩子函数接受 3 个参数：

- **`error`：错误对象**
- **`vm`：发生错误的组件实例**
- **`errorInfo`：错误信息**

```javascript
export default {
    data(){
        return {
            
        }
    },
    errorCapture(error,vm,errorInfo) {
        console.log(error,vm,errorInfo) // SyntaxError: Unexpected toke... VueComponent{}... [Vue warn]: Error in v-on handler...
    }
}
```

#### 错误传递规则

- 默认情况下，**若项目中定义了全局的错误处理函数 `Vue.config.errorHandler` ，则一切组件发生的错误都会传递给 `errorHandler` 进行处理，但也会先经过父组件的 `errorCapture()` 钩子进行触发**。
- 假设一个深度子组件的路由链路中，父组件都定义了 `errorCapture()` ，则会根据组件层次顺序，**由内向外依次触发 `errorCapture()` 钩子函**数。
- **`errorCapture()` 可以 `return false` 来阻止错误实例向上传递**。表示为 “这个错误已经在这里被解决了，上面的不需要处理了”。它会阻止任何因这个错误而触发的 `errorCapture()` 和 `Vue.config.errorHandler()` 钩子。

### 全局异常捕获处理

#### Vue.config.errorHandler

作用：Vue 项目中的**全局异常捕获处理器**。可以将所有接口请求异常、js 代码异常拦截并捕获，以回调处理。

```javascript
/**
 * @param {Object} err  错误对象
 * @param {Object} vm   Vue 组件实例
 * @param {String} info 错误信息
 */
Vue.config.errorHandler = function (err, vm, info) {
  // `info` 是 Vue 特定的错误信息，比如错误所在的生命周期钩子
}
```

注：

- 当 `errorHandler` 是 `undefined` 时，被捕获的错误会通过 `console.error` 输出。
- 若被捕获的异常代码是 Promise 链，则会拦截 `.catch` 代码块的执行而在 `errorHandler` 中处理。

##### 示例

`main.js`：

```javascript
// 全局异常捕获处理器
/**
 * @param {Object} err  错误对象
 * @param {Object} vm   Vue 组件实例
 * @param {String} info 错误信息
 */
const errorHandler = (err, vm, info) => {
  console.log(err, vm, info);
  console.log(err.isAxiosError);
  if (err.isAxiosError) {
      console.log('axios 接口请求错误了')
  } else {
      console.log('js 代码逻辑出错了')
  }
};

Vue.config.errorHandler = errorHandler;

// 定义实例方法，方便调用
Vue.prototype.$throw = (error, vm, info) => errorHandler(error, vm, info);
```

`Home.vue`：

```javascript
methods: {
  // js 代码异常捕获
  keyUpHandle(e) {
    try {
      const a = '0'
      a = '2'
    } catch (error) {
      this.$throw(error, this, '发生错误了')
    }
  },
  // axios 代码异常捕获
  testAxiosError() {
    request({
      url: '/users',
      method: 'get'
    })
      .then(res => {
        console.log(res)
      })
      .catch(error => {
        // 被 errorHandler 拦截，不会执行到这一步
        console.log(error)
      })
  }
}
```

`axios.js`：

```javascript
import axios from 'axios';
axios.defaults.headers['Content-Type'] = 'application/json;charset=utf-8';

const service = axios.create({
  baseURL: 'localhost://3001',
  timeout: 10000
});

service.interceptors.request.use(
  config => {
    return config;
  },
  error => {
    vm.$throw({ isAxiosError: true, error: error }, vm, 'axios 接口请求错误');
  }
);

service.interceptors.response.use(
  response => {
    return response;
  },
  error => {
    // 将错误抛给 errorHandler 处理
    vm.$throw({ isAxiosError: true, error: error }, vm, 'axios 接口请求错误');
  }
);

export default service;
```

#### Vue.config.warnHandler

作用：**捕获来自 `[Vue warn]` 的错误日志并做处理**。

- 注意：`warnHandler` 只会在开发者环境下生效

```javascript
Vue.config.warnHandler = (msg,vm,trace) => {
 	// 	...
}
```

- **`msg`：错误信息**
- **`vm`：组件实例**
- **`trace`：发生错误的组件位置**

示例：

`Home.vue`：

> 假设使用了一个从未声明过的 name 变量。

```vue
<template>
	<div>
        {{ name }}
    </div>
</template>

<script>
export default {
    data(){
        return {}
    }
}
</script>
```

声明了 `errorHandler` 钩子函数之后，可以这么处理：

```javascript
Vue.config.warnHandler = (msg, vm, trace) => {
  console.log(msg, vm, trace);
};
```

## Vue.observable() 原子性数据管理

对于 Vue 多个组件中共享的数据进行统一管理，Vue 提供的方案有 `pinia`、`Vuex`、`Store` 等方式，而在 2.6 版本之后，Vue 推出了 `Vue.observable()` 这个 API，它也可以**用来管理组件之间的共享数据**，并进行全局统一管理。

与 `Vuex` 的区别在于：

- **`Vuex` ：面向大型一点的项目，比较好操作**
- **`Vue.observable()`：最小化组件共享单元，即若只有非常少量的数据需要共享管理时使用 Vuex 难免会造成资源浪费，所以 `Vue.observable()` 便可以站出来充当这个管理角色。**

> 同时，`Vuex` 和 `Vue.observable()` 是可以互相影响的，在 Vuex 中改动，`Vue.observable()` 监听的数据也会随之一起改动。

### 定义数据监听

```javascript
import Vue from 'vue'

export const state = Vue.observable({
  count: 0
})
```

### 模板使用数据

注意：**使用 `Vue.observable()` 监听的数据，必须使用 `computed()` 进行响应式化之后才可以在 `<template>` 模板中使用，否则报错**。

```html
<template>
  <main>
    <p>{{ count }}</p>
  </main>
</template>

<script>
import { state } from '@/store'

export default {
  custom: 'home',
  computed: {
    count: () => state.count
  },
  created() {
    console.log(state) // { count: 0 }
  },
}
</script>
```



## Vue 全局成员

### Vue.config 全局配置

> `Vue.config` 是 Vue 的全局配置对象，可以用于配置 Vue 项目运行的一些基础规则及相关公共属性。

它主要有如下几项配置属性：

#### Vue.config.slient

作用：**取消所有 Vue 内部报错的警告及错误日志**。默认为 false

类似这样的 `[Vue warn]` 警告日志输出：

![](media/Vue.config.slient 警告日志.png)

```javascript
Vue.config.silent = true
```

#### Vue.config.devtools

作用：是否允许可以通过 `vue-devtools` 插件调试代码。开发环境默认为 `true`，生产环境默认为 `false`。

- `vue-devtools`：一款用于调试 Vue 组件代码的Chrome 插件。常见于浏览器控制台的 `Vue` 选项。

```javascript
// 务必在加载 Vue 之后，立即同步设置以下内容
Vue.config.devtools = true
```

#### Vue.config.keyCodes

作用：**自定义全局键位别名**

#### Vue.config.productionTip

作用：**是否隐藏 Vue 在启动时的生产环境提示**。默认为 false。

```javascript
Vue.config.productionTip = true
```

#### Vue.config.ignoredElements

当在 `<template>` 模板中使用了 Vue 从未注册过的组件元素名，则会抛出一个 `Unknown custom element` 的警告。`Vue.config.ignoredElements` 属性可以定义一列组件名，让 Vue 不检测这些未注册的组件名。

作用：**忽略 Vue 没有注册的组件元素**。

```javascript
Vue.config.ignoredElements = ['组件名',...]
```

##### 示例

> 例如 `<i-comp>` 组件没有注册：
>
> ```vue
> <template>
> <div>
>  <input type="text" @keyup.enter.add.back-space="keyUpHandle" />
>  <i-comp></i-comp>
> </div>
> </template>
> ```
>
> 那么可以这样配置：
>
> ```javascript
> Vue.config.ignoredElements = [
>  'i-comp',
> 'span-comp',
>  // 忽略所有 "ion-" 开头的组件元素
>  /^ion-/
> ]
> ```
>
> 报错解决。

#### Vue.config.preformance

> *仅适用于 Vue 2.5 以下的版本。*

作用：设置为 `true` 以**在浏览器开发工具的性能/时间线面板中启用对组件初始化、编译、渲染和打补丁的性能追踪**。可用于**性能监控**。

- 注：只适用于开发模式和支持 [`performance.mark`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/mark) API 的浏览器上。 

```javascript
//通过环境配置 performance是否可用
Vue.config.performance = process.env.NODE_ENV !== 'production'
```

Chrome需要安装插件：

![图片描述](https://segmentfault.com/img/bV9bqt?w=1132&h=774)

##### Vue Performance Devtool 插件

> `Vue Performance Devtool` 是一个浏览器扩展，用于检查Vue组件的性能。它基于Vue使用`window.performance`API收集的度量来统计检查Vue组件的性能。
>
> > 文档：https://www.5axxw.com/wiki/content/g0h7ew

要使用这个 performance devtool 扩展，您需要允许 vue-devtools 检查和性能

```js
Vue.config.devtools = true
Vue.config.performance = true

Vue.config.performance = process.env.NODE_ENV !== 'production'
```

用处：

- 移除或卸载未使用的组件实例。
- 检查操作开始后阻塞或需要更多时间的内容。
- 检查哪些组件的加载时间更长。

描述：

通过插件 Vue performance 可以看到每个组件的时间分配：

![demo](https://www.5axxw.com/images_oss/9m/75add73d-000b-412e-98dd-cbcfcf888548.png?x-oss-process=style/logo)

- `Init`：在beforeCreate和created周期花费的总时长。
- `Render`: 在js中创建实例的时长。
- `Patch`: 页面渲染的时长。

### 全局静态 API

#### Vue.nextTick()

描述：Vue 是数据双向动态绑定的。有时候，当调用会造成 DOM 重新渲染的方法之前，修改了数据，可能 DOM 还未更新完成，就导致渲染差异。即 DOM 渲染的速度跟不上最新的数据。

这时候就可以通过将要操作更新的 DOM 的数据操作代码放在 Vue 提供的 `this.$nextTick` 方法中执行，以求得最新渲染的 DOM 和数据操作。

作用：**将回调代码延迟到下次 DOM 更新周期结束之后执行**。即 ==**异步更新**==。

> 通俗的说，就是==**等组件的 DOM 更新完成之后才执行 $nextTick  中的回调代码，从而能保证回到函数能操作到最新的 DOM 元素**==。

##### 步骤

```javascript
// 修改数据
vm.msg = 'Hello'
// DOM 还没有更新

Vue.nextTick(function () {
  // DOM 更新了
})

// 作为一个 Promise 使用 (2.1.0 起新增，详见接下来的提示)
Vue.nextTick()
  .then(function () {
    // DOM 更新了
  })
```

##### 示例

```vue
<input type="text" v-if="inputVisible" @focus="inputFocus" ref="inputRef" />

<script>
methods: {
    showInput(){
        //切换布尔值，展示文本框
        this.inputVisible = true;
        //等到文本框渲染出来之后，再获取 DOM 来操作 focus() 方法。
        this.$nextTick(() => {
            this.$refs.inputRef.focus();
        });
    }
}
</script>
```

##### 为什么不用 updated ?

Vue 的**`updated()` 生命周期钩子也是能在等待 DOM 更新完毕之后再执行相应的代码操作**。功能上与 `this.$nextTick()` 是一样的。

> 那为什么不用 `updated()` 呢？

原因：

- 由于 **`updated()` 钩子的定义是全局、唯一固定**的，一旦 data 数据发生变化就会执行回调函数，往往会连累一些其他的公共内容也随之改变。
- 而 **`this.$nextTick()` 的定义则是局部、随时随地**的，它并不会影响到其他的公共内容，可以做到**什么地方都可以用**的形式。

##### $nextTick()

作用：**等价于 `Vue.nextTick()`，是 `Vue.nextTick()` 的实例调用方式，每个 Vue 实例对象都有 `$nextTick()` 方法**。

```javascript
this.userName = '123' // 修改数据

this.nextTick(() => { // 在这里获取最新的 DOM
    console.log(this.$refs.p)
})
```

#### Vue.set(target,key,value)

作用：**根据某个已有的 `data` 对象，添加/修改一个响应式属性**。

> 注：**Vue 不允许在 `data` 上添加没有提前声明的属性**。即对于已经创建的实例，**Vue 不允许动态添加根级别的响应式 property**。但是，**可以使用 `Vue.set(object, propertyName, value)` 方法向嵌套对象添加响应式 property**。

```javascript
Vue.set(this.json, 'name', 'Jack') // 添加
Vue.set(this.json, 'id', '2') // 修改
console.log(this.json) //  { id: 2,name: 'Jack' }

// Vue.set(this.$data, a, '23') // 错误：不支持新增根级的响应式属性
```

- **由于 Vue2.x 的数据劫持是通过 `Object.defineProperty` 去实现的，缺陷之一就是无法检测到对象属性的新增或删除，从而无法触发视图更新**。但可以通过 `Vue.set()` 来解决这个问题。 

```javascript
export default {
    data(){
        return {
            arr: [{ v: 1 }, { v: 2 }, { v: 3 }]
        }
    },
    methods: {
        change() {
          // this.arr[0].age = 2 // 无法为数组中的对象添加属性
          Vue.set(this.arr[0], 'age', '2') // 这个可以
          console.log(this.arr)
        },
    }
}
```

注意：**必须在 Vue 实例创建完成之后才有这个效果，在实例未完成创建之前即 `created`、`mounted` 钩子中为数组中的对象添加属性是有效的**。

##### $set()

作用：**等价于 `Vue.set()`，是 `Vue.set()` 的实例调用方式，每个 Vue 实例对象都有 `$set()` 方法**。

```javascript
this.$set(this.arr[0], 'age', '2') // 这个可以
```

#### Vue.delete(target,key)

作用：**在当前已创建 Vue 实例上的`data` 选项中，删除指定 `target` 响应式对象上的 key 属性**。

```javascript
this.$delete(this.arr[0],'age') // 删除 array[0] 的 hobby 属性
```

##### $delete()

作用：**等价于 `Vue.delete()`，是 `Vue.delete()` 的实例调用方式，每个 Vue 实例对象都有 `$delete()` 方法**。

```javascript
this.$delete(this.arr[0], 'age')
```

#### Vue.version

作用：**返回当前 Vue 核心库的版本号。**

```javascript
console.log(Vue.version) // '2.7.14'
```

## vm  $实例成员

### 实例属性

#### $el

作用：返回 Vue 实例使用的根 DOM。

```vue
<div id="app"></div>

<script>
	const vm = new Vue({
        el: '#app',
        data: {}
    })
    
    console.log(vm.$el) // <div id="app"></div>
</script>
```

#### $root

作用：**返回当前组件树的根实例对象**。如果当前实例没有父实例，则 `this.$root` 返回实例本身。

```javascript
console.log(this.$root) // Vue {_uid: 0, _isVue: true, __v_skip: true, _scope: EffectScope, $options: {…}, …} app
```

#### $options

作用：**返回当前组件实例的所有 option 选项成员、this 实例的内部属性及方法**等。

- `option`：即组件的`data(){}`、`methods`、`name` 等必要组成部分，都称为 option 选项。

**Vue 组件实例在初始化之后，选项配置都会被存储在实例的 `$options` 中，包括自定义选项**，我们可以通过 `this.$options` 来访问所有其他选项，来组成更多的编码逻辑。

```vue
<script>
export default {
  name: 'comp',
  props: ['msg'],
  data() {
    return {
      name: 'Comp',
      text: '这是一个 Comp 组件'
    }
  },
  custom: 'app', // 自定义选项
  activated() {
    console.log('activated')
  },
  filters: {
    filterStatus() {
      return 'status'
    }
  },
  created() {
    console.log(this.$options.name) // comp
    console.log(this.$options.data()) // {name: 'Comp', text: '这是一个 Comp 组件'}
    console.log(this.$options.activated) // [ƒ activated()]
    console.log(this.$options.components) // comp : ƒ VueComponent(options)
    console.log(this.$options.filters) // {filterStatus: ƒ}
    console.log(this.$options.propsData) // {}
    console.log(this.$options.custom) // app
    // ...
  }
}
</script>
```

Vue 也支持自定义 option，且同样可以通过 `this.$options` 获取到：

```vue
<script>
export default {
  route: '/comp',
  created() {
    console.log(this.$options.route) // /comp
  }
}
</script>
```

##### 案例

> 1、在 `methods` 中调用 filters 过滤器方法。
>
> > - `filters` 过滤器方法无法直接通过 `this` 调用，那么可以通过 `this.$options.filters` 来获取到。
> >
> > ```javascript
> > export default {
> >     methods: {
> >         getDetail() {
> >             this.$api.getDetail({
> >                 id: this.id
> >             }).then(res => {
> >                 let capitalize = this.$options.filters.capitalize
> >                 this.title = capitalize(res.data.title)
> >             })
> >         }
> >     }
> > }
> > ```

> 2、一键重置 data 数据
>
> > ```vue
> > <script>
> >  export default {
> >      data() {
> >          return {
> >              // 表单
> >              form: {
> >                  input: ''
> >              }
> >          }
> >      },
> >      methods: {
> >          // 重置表单方法
> >          retset() {
> >              this.form = this.$options.data().form;
> >          }
> >      },
> >  }
> > </script>
> > ```

#### $isServer

作用：**判断当前 Vue 应用是否运行于服务器中**。用于 SSR 兼容处理。

```javascript
console.log(this.$isServer) // false
```

#### $ssrContext

作用：**访问组件中的服务器端渲染上下文(SSR context) 对象**。

### 实例方法

#### $forceUpdate()

作用：当 `data` 中没有提前声明某个对象属性，在后续操作中为其动态添加了对象属性之后，由于 Vue 本身的缺陷，无法及时检测到数据变化，此时可以使用 **`this.$forceUpdate()` 对页面进行强制刷新，来触发动态添加数据之后的页面 DOM 更新，但只会刷新组件本身，不会刷新子组件**。

```vue
<template>
  <main>
    <p>
      {{ app }}

      <button @click="addAttrs">addAttrs</button>
      <button @click="reloadPage">reloadPage</button>
    </p>
  </main>
</template>

<script>
export default {
  data() {
    return {
      app: {
        name: 'app'
      }
    }
  },
  methods: {
    addAttrs() {
      this.app.version = '2.7.14'
    },
    reloadPage() {
      this.$forceUpdate()
    }
  },
  errorCaptured(error, vm, errorInfo) {
    console.log(11111111111111, error, vm, errorInfo)
  }
}
</script>
```

注意：官方说如果业务场景需要用 `$forceUpdate()` 方法 ,那么99%是你的操作有问题，如上 data 里不提前声明对象的属性，之后添加属性时**正确的做法是用 `vm.$set()` 方法**，所以 `$forceUpdate` 请慎用。

#### **$createElement**

作用：**用来创建 `VNode`  虚拟 DOM。**

别名：**`$_c()`**

> 内置 `createElement()` 方法

#### $destroy()

作用：手动完全销毁一个组件实例，清理它与其它实例的连接，解绑它的全部指令及事件监听器。

- 会触发 `beforeDestroy()` 和 `destroyed()` 钩子。

```javascript
this.$destroy()
```

# 生命周期理解

## 生命周期图示

先看生命周期图示：

![](media/Vue 的生命周期.png)

每一个 Vue 实例在创建与运行的过程中，都会经历一系列的初始化、执行、销毁过程，例如 Vue 实例在初始化时，需要设置数据监听、编译模板、将虚拟 DOM 数据挂载到真实 DOM 并在数据变化时更新 DOM 等操作。

在这几个阶段中也会运行一些叫做 **`生命周期钩子` **的回调函数，用于提供给用户在 Vue 生命周期的不同阶段加入自己代码的机会。

> 钩子：回调函数的别名，是软件内部提供给外部的一个接口应用。

这也意味着，我们可以在 `new Vue()` 实例加载的过程中，调用这些 `生命周期钩子` 函数，在其中加入自己的代码，以实现一些不同的效果。

## Vue 实例到底做了什么事？

在了解 Vue 实例的生命周期之前，先了解 Vue 实例从初始化到创建的时候都做了一些什么处理。

Vue 实例最主要的工作是：**将模板内容编译，替换掉原有的 HTML 节点**。 【**数据观察 --> 模板编译 --> 替换原始内容**】

- 模板内容：由 `template`  决定
- 编译：将模板编译成真实的DOM，渲染到原有节点上（虚拟 DOM 挂载）
- 原有节点：通过 `el` 指向

Vue 实例内部的主要工作 就是上面三步。【组件也是 Vue 实例】

> 示例：

```html
<div id="app"></div>

<script>
	const vm = new Vue({
        el: '#app',
        data : {
            msg : 'info'
        },
        template: '<div>{{msg}}</div>'
    });
</script>
```

> **Vue 首先会读取 `template`  属性中的模板内容，接着编译其中包含的 vue 表达式，结合 `data` 属性完成数据替换，渲染出一个 虚拟 DOM 树，最后将编译好的模板内容（虚拟DOM）替换到 `el`  属性指定的HTML 节点位置上（真实DOM），这个过程也叫虚拟DOM的挂载**。

## 生命周期钩子

### 钩子函数、回调函数的区别

#### 钩子函数

一般认为，钩子函数是回调函数中的一种，但其实两者是有差异的，即 **执行时机不同**。

钩子（Hook）概念源于 Windows 的消息处理机制，通过设置钩子，应用程序对所有消息事件进行拦截，然后执行钩子函数。

- **钩子函数是当满足一定条件时就立即执行的函数，它会首先拿到控制权，在捕获消息期间第一时间执行。**  
  - **钩子函数是系统级消息的处理，系统内部定义当达到某些阶段时放出钩子让用户来定义处理方法，并在系统内部自动执行**。

![](media/钩子函数.png)

**钩子函数在消息刚发出，没到达目的窗口前就先捕获了该消息，先得到控制权执行钩子函数，所以它也可以对该消息进一步处理。**

![](media/钩子函数的处理过程.png)

#### 回调函数

**回调函数则是虽然满足条件，但还需等待消息捕获结束之后，最后一个执行。**

![](media/回调函数.png)

**回调函数其实是调用者将回调函数的指针传递给了调用函数，当调用函数执行完毕后，让调用函数通过函数指针来调用回调函数。**

​	图示：

![](media/回调函数的处理过程.png)

Vue 内部通过在不同阶段的时间点放出指定钩子函数让外部去定义处理方式，以实现更多的应用效果。

生命周期的执行阶段如下：

### 初始化阶段

> **`beforeCreate`  ---- `created`  ：创建实例之前，初始化一些事件对象**

#### beforeCreate 

- 初始化 `Event` 事件对象及 `Vue` 的生命周期初始化的准备

  - 观察页面上的指令数据，准备为其渲染并提供数据绑定

注：<font color="red">**`beforeCreate`  阶段中，`data`  属性还未初始化，所以若调用 `data`  属性内的值会输出 `undefined`**</font> 。

#### created

- 初始化 **响应式** 系统【双向数据绑定】
  - 在此阶段中，**完成 `data`  属性中数据状态的初始化**

场景：

> 1、如果需要发送 ajax 请求从后台拿数据，建立在 created 里。
>
> 2、如果要完成 data 数据的初始化，建立放在 created 里。

注：<font color="red">**完成对 `$data`  的代理，实现通过 `this` 来访问`data`  中的数据**</font>。

> `$data`  ：是 `vm`  实例中的一个代理对象，用于代理用户对 `data`  属性中数据状态的操作，也等同于 `data` 。
>
> 只不过是为了能够**让外部通过 `$data`  来代理操作 `data`  中的数据状态**。

##### $data 代理

> `$data`  ：它是一个 **Observer 观察者对象**，Vue 在 `created` 阶段会劫持 `data`  中的所有属性，并通过 `Object.defineProperty()`  将劫持到的属性转换为具备 `getter/setter`  属性的对象，从而实现数据绑定的功能，并最后将转换后的所有属性都存储到 `$data`  中，可以说 **`$data`  是 `data`  的 Observer 封装实现**。
>
> > - set ：监听数据状态。当 `msg`  数据状态发生改变时，会被 `set msg()`  方法捕获到，并做出实时更新。
> > - get：获取数据

![](media/$data 代理.png)

##### 示例

```javascript
const vm = new Vue({
    el: '#app',
    data: {
        msg: 'info'
    },
    template: '<div>{{msg}}</div>',
    beforeCreate(){
        console.log('beforeCreate',this.$data); // beforeCreate undefined
    },
    created(){
        console.log('beforeCreate',this.$data); // {obj Observer}  info
    }
});
```

##### 部分源码解读

初始化阶段：

![](media/beforeCreate-created 阶段源码初始化操作.png)

> initState : 初始化数据代理

数据代理的部分实现过程：

![](media/数据代理部分源码解读-1.png)

![](media/数据代理部分源码解读-2.png)

![](media/数据代理部分源码解读-3.png)

![](media/数据代理部分源码解读-4.png)

- `vm`  对象结构如下： 

![](media/数据代理部分源码解读-4--data 属性绑定到 vm 对象一级成员.png)

### 编译阶段

> **`created`  --- `beforeMount`  ：【创建完 Vue 实例 ----> 挂载数据之前】**

在此阶段，Vue 会判断是否给定 `el`  属性：

- 若给定 `el`  属性 > 

  - 则判断是否给定 `template`  属性 > 
    - 若未给定 `template`  属性，则直接以 `el` 属性指向的 HTML 节点作为模板，对该模板内容中包含的 vue 表达式进行编译
    - 若给定 `template` 属性，则将 `template`  作为模板内容，并渲染成 `render`  函数，同时将 `template`  模板内容替换 `el` 所在的 HTML 节点位置。

- 若未给定 `el`  属性，则当 `vm.$mouted(el)`  方法执行之后，再判断是否给定 `template` 属性，重复上一步操作。

  > **`vm.$mouted(el)` ：通过 `vm` 实例对象手动挂载 `el` 属性**。

### 挂载阶段

> **`beforeMount`  ---- `mounted`  ：【挂载之前 ---> 挂载完毕】**

在此阶段中，会将初始化好的 `data`  数据结合 `template` / `el`  指向的模板内容编译成虚拟DOM，并将数据挂载到真实DOM上。

- 根据 `el`  指定元素的模板，在内存中创建一个 `$el` 对象，其中包含了 `el` 元素及需要**初始化渲染**的数据

  - Vue 规定，在内存中将所有数据渲染到 `$el` 完毕之后，再一次性将最终初始化渲染完毕的虚拟 DOM `$el` 挂载到真实界面 `el` 上，执行视图更新。


示例：

```javascript
<div id="app"></div>

const vm = new Vue({
    el : '#app',
    data : {
    	msg : 'adad'
    },
    template : '<div>{{msg}}</div>',
    created(){
        //初始化 data 数据完成
        //跟 data 数据相关操作，放在 created() 里
        console.log('created',this.$el); // undefined
    },
    beforeMount(){
        //建立 $el 对象，准备渲染 el 属性指向的 HTML 原始节点
        console.log('beforeMount',this.$el); // <div id="app"></div>
    },
    mounted (){
        //将 el 属性指向的 HTML 原始节点编译成虚拟DOM，并将虚拟DOM 渲染到页面上成为真实DOM
        //跟 DOM 操作相关，放在 mounted() 里
        console.log('mounted',this.$el); // <div>adad</div>  -- 虚拟DOM -> 挂载到页面上成为真实DOM
    }
});
```

输出结果：

![](media/挂载阶段-1.png)

#### beforeMount

- <font color="red">**为 `vm `实例对象创建 $el 属性，并将 `el` 属性指向的 HTML原始节点挂载到它身上，准备接收 `template` 的模板内容并编译成虚拟DOM**</font>。

#### mounted

- <font color="red">**完成对挂载在 `$el` 属性上的模板内容的编译，此时的 `$el`  就是一层编译好的虚拟DOM，并最终将虚拟DOM 渲染到页面上成为真实DOM**</font>。

##### `created`  和 `mounted`  的区别

- **在 `created`  中，不能操作 DOM**。

  ​	换句话说，**不能操作 `$el` 虚拟DOM**。

  ​	就算在此处对 `el` 指向的原始节点进行了操作，到最后 `mounted`  挂载阶段时，也会被 生成的 `$el`  虚拟DOM 替换。

- **在 `mounted`  中，可以操作`$el` 虚拟DOM**

  - > 此时 `created`  执行完毕，`$data` 数据代理被初始化完毕，也可以操作 `$data`  对内部的 `data`  属性做出修改。

#### 手动挂载*

在 `beforeMount`  挂载阶段之前， Vue 内部首先会判断传入的 `option`  参数是否包含 `el`  属性：

- 若存在，则直接进入下一个对 `template`  属性的判定，并且最终会自动编译模板内容为 `$el` 并挂载到 `el`  指定的真实DOM上。

- <font color='red'>**若没有，原则上，`beforeMount`  和 `mounted`  阶段钩子不会被触发！**</font>

     【因为没有 `el`  属性指向真实DOM的渲染位置，`$el`  虚拟DOM即使编译完成也没有用武之地】

  - **只有当在外部通过 `vm`  实例调用了 `$mount(el)`  方法手动为 `$el`  指向虚拟DOM 的渲染位置【等同于 `el` 】 时，beforeMount 钩子阶段 才会有条件被触发**。

小结：没有 `el` ，不会触发 `mounted`  相关钩子函数。只有当外部调用 `vm.$mount(el)`  会触发相关钩子函数。

##### $mount(el)

语法：

```javascript
<div id="app">原始节点位置</div>

const vm  = new Vue({
    data : {
        info : 'abcd'
    },
    template : '<div>{{info}}</div>'
});

vm.$mount('#app'); //手动为 template 编译后的 `$el`  虚拟DOM 指定渲染位置
```

描述：当 Vue 实例的 `option`  参数没有 `el`  属性时，为 `$el`  属性来指定渲染位置。

##### 面试题*

问题：Vue 实例传入的 `option`  中 `el`  属性是必选参数吗？

答案：

​	`el`  属性不是必选参数。

解析：

​	从本质上来说， `el` 只是一个用于为 `template` 模板内容编译生成的 `$el` 虚拟DOM 指向页面挂载位置的属性。它存在于 `options` 参数中，只是为了简化开发者的代码编写。即使没有指定 el，也可以在外部通过 `vm` 实例对象调用 `$mount()` 方法来手动指向 `$el` 虚拟DOM的在页面上的挂载位置

#### beforeMount --> mounted 过程

**在 `beforeMount`  阶段到 `mounted`   挂载完毕阶段的执行过程中，Vue 定义了 `render()`  函数的执行**。

> **render() 函数： Vue 用于将模板内容编译成虚拟DOM 的函数。**

它会先判断 Vue 实例的 `option` 是否存在 `template`  属性：

- 若存在，则将 `template`  属性中定义的模板内容传入到 `render()` 函数中进行编译和解析
- 若不存在，则直接将 `el`  所指向的真实DOM作为模板内容传入到 `render()` 函数中

最后，将编译的虚拟 DOM 挂载到真实DOM 上。

##### render 渲染自定义

> **render 函数决定了最终页面的渲染结果**。

`render` 函数可以自定义：

- **若自定义，Vue 会调用自定义的 `render` 函数，并将该函数 `return`  的内容作为最后的虚拟 DOM 数据内容**。
- 若没有，则按照 Vue 的默认规则来渲染虚拟 DOM

示例：

```javascript
const vm = new Vue({
    el: '#app',
    data: {
        msg: 'adad'
    },
    template: '<div>{{msg}}</div>',
    created() {
        //初始化 data 数据完成
        //在此处可以操作 data 数据
        console.log('created', this.$el);
    },
    beforeMount() {
        //建立 $el 对象，准备渲染 el 属性指向的 HTML 原始节点
        console.log('beforeMount', this.$el);
    },
    render(createElement){ // 渲染虚拟 DOM
        console.log('render in invoked');
        return createElement('h1',this.msg);
        /*
        createElement() : Vue 提供的用于创建并渲染虚拟 DOM 的函数。
           h1: 创建的虚拟 DOM
           this.msg : 虚拟DOM 的数据
        */
    },
    mounted() {
        //将 el 属性指向的 HTML 原始节点编译成虚拟DOM，并将虚拟DOM 渲染到页面上成为真实DOM
        //在此处可以操作 DOM
        console.log('mounted', this.$el);
    }
});
```

![](media/render 函数渲染结果.png)

### 持续更新阶段

在 `mounted`  阶段中，Vue 会启动每个属性成员相应的 Watcher 监听者，监听每个 `data`  属性中数据状态的改变，一旦某个数据状态发生改变，则会重新执行 `render` 函数，重新渲染虚拟DOM，并将改变后的数据重新挂载到真实DOM 上。

在此更新阶段，Vue会提供两个钩子函数 ：

#### **beforeUpdate**

> 更新之前

在 `mounted`  阶段中，若改变了 `data`  属性管理的数据状态，先会进入到 `beforeUpdate`  阶段，接着重新向上执行一次 `render`  渲染函数，将指定改变的属性成员重新编译进模板内容中，重新渲染/替换 `$el`  虚拟DOM的内容，接着挂载到真实DOM 上，最后进入下一个 `updated`  钩子函数。

若自定义了 `render` 函数，则会执行自定义 `render`  渲染函数。

注意：**在 Vue 实例初始化的过程中，只有在 `mounted`  阶段中对 `data`  的数据状态改变时，才会触发 `beforeUpdate`  钩子。在其他例如 `created`、`beforeMount`  钩子中修改 data 数据，不会触发 `beforeUpdate` 钩子**。

示例：

![](media/beforeUpdate 阶段.png)

![](media/beforeUpdate阶段-render重新执行.png)

#### **updated**

> 更新后

- 在更新完数据之后，触发此钩子函数。

注：**Vue 生命周期钩子中 `beforeCreate`/`created`/`beforeMount` /`mounted` 只会执行一次，`beforeUpdate` /`updated` 会执行多次**

### 销毁阶段

> **`beforeDestory`  --- `destoryed`  ：【销毁前 ---> 销毁后】**

当执行 `vm.$destory`  方法，切换组件或关闭页面时，Vue 会销毁当前实例并进入销毁阶段执行钩子函数。

#### 过程解释：

> - 当 `vm`  Vue 实例对象调用了 `$destory()` 方法后，Vue 实例进入销毁阶段
>
>   > 可调用 **`beforeDestory()`**  【销毁之前】钩子回调，对准备销毁的 Vue 实例作出处理
>
> - 卸除 监视器、子组件和 事件监听器 等
>
> - 销毁完成
>
>   > 可调用 **`destoryed`**  【销毁完毕】钩子回调，对已经销毁的 Vue 实例作出处理

#### $destory()

作用：销毁当前 Vue 实例对象 `vm`。

示例：

```javascript
methods : {
    destoryVM (){
        //销毁当前 Vue 实例对象 vm
        this.$desroty();
    }
}
```

## 小结

Vue  的生命周期分为 初始化、视图更新、销毁三个阶段。

其中，**初始化阶段只执行一次，视图更新阶段执行 n 次【每次 data 数据变化，都会执行】，销毁阶段只执行一次**。

Vue实例有一个完整的生命周期，也就是从开始创建、初始化数据、编译模板、挂载Dom、渲染→更新→渲染、销毁等一系列过程。我们称这是Vue的生命周期。通俗说就是Vue实例从创建到销毁的过程，就是生命周期。 

​	每一个组件或者实例都会经历一个完整的生命周期，总共分为三个阶段：初始化、运行中、销毁。 

### 面试解释（重点）

阐述 Vue 生命周期的执行过程：

> 实例、组件通过new Vue() 创建出来之后会初始化事件和生命周期，然后就会执行 `beforeCreate` 钩子函数，这个时候，数据还没有挂载呢，只是一个空壳，无法访问到数据和真实的dom，一般不做操作。挂载数据，绑定事件等等

> 然后执行 `created` 函数，这个时候已经可以使用到数据，也可以更改数据，在这里更改数据不会触发updated函数，在这里可以在渲染前倒数第二次更改数据的机会，不会触发其他的钩子函数，一般可以在这里做初始数据的获取 。 接下来开始找实例或者组件对应的模板，编译模板为虚拟dom放入到render函数中准备渲染

> 然后执行 `beforeMount` 钩子函数，在这个函数中虚拟dom已经创建完成，马上就要渲染,在这里也可以更改数据，不会触发updated，在这里可以在渲染前最后一次更改数据的机会，不会触发其他的钩子函数，一般可以在这里做初始数据的获取 ； 接下来开始render，渲染出真实dom

> 然后执行`mounted` 钩子函数，此时，组件已经出现在页面中，数据、真实dom都已经处理好了,事件都已经挂载好了，可以在这里操作真实dom等事情...  当组件或实例的数据更改之后，会立即执行 `beforeUpdate` ，然后vue的虚拟dom机制会重新构建虚拟dom与上一次的虚拟dom树利用diff算法进行对比之后重新渲染，一般不做什么事儿 ； 当更新完成后，执行 `updated`，数据已经更改完成，dom也重新render完成，可以操作更新后的虚拟dom； 

> 当经过某种途径调用 `$destroy` 方法后，立即执行 `beforeDestroy`，一般在这里做一些善后工作，例如清除计时器、清除非指令绑定的事件等等；组件的数据绑定、监听...去掉后只剩下dom空壳，这个时候，执行 `destroyed`，在这里做善后工作也可以。
