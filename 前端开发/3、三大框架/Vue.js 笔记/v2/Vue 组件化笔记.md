# Vue 的组件化

## 组件化概念

组件化是一种 App 架构思想，主要目的是为了以追求高可扩展性、高复用性的代码封装，区别是组件化是对整个 App 进行**二次封装**。

在谈及组件化之前，首先得理解 “模块化” 的概念。

模块化：**根据业务**将 app 项目拆分为多个不同的模块 ，也叫 module，负责不同的业务功能。例如：订单业务模块、个人中心模块等等。多个 module 组成了一个完整的 app ，而**模块化则是对 app 的第一次封装**。

> module 的目的是为了搭积木，随便拿出几个 module 组合起来就能上线一个 app。

组件化：app 经过模块化首次封装之后，每个模块内部又会**根据功能**来拆分为不同的组件。**对功能的封装，这就是组件化；一个功能就是一个组件**，例如 IO、数据库读写这些功能都是组件。组件化的目的是为了能够实现一处封装、处处使用，要求把维护性、复用性、扩展性做到极致。==**组件化就是对模块内的功能封装，实现 app 的二次封装**==。

- app 中的一切都是组件，基本上分为：基础功能组件、通用 UI 组件、基础业务组件。

图示：
![](media/工程组件化.webp)

可以这么理解：**从宏观上来看，一个 app 内有多个模块，一个模块内有多个组件，从微观上来看，大量的组件组成了一个 app**。

### SPA 单页面应用

single page application 单页面应用程序SPA，指的是**一个web网站只有唯一的一个HTML页面，所有的功能和交互都在这唯一的一个页面完成**；单页面应用程序将所有的功能局限在一个web页面中，只是在该页面初始化的时候加载响应的资源(HTML，JavaScript和CSS)

一旦页面加载完成了，**SPA不会因为用户的操作而进行页面的重新加载或者跳转，而是利用 JavaScript 动态变换HTML的内容**，实现页面与用户的交互【只有一个html网页】。

> SPA与组件化的最好应用就是通过在同一个 html 文件中将多个组件动态嵌入与切换来完成单页面的交互效果展示。

- 良好的交互体验
  - SPA的内容改变不需要重新加载整个页面（全局刷新）
  - 获取的数据通过AJAX异步实现
  - 没有页面之间的跳转，不会出现白屏
- 前后端分离
  - 后端专注于API接口，更容易实现API接口的复用
  - 前传专注于页面的渲染，有利于前端工程化
- 减轻服务器压力
  - 服务器只提供数据，不负责页面的合成和逻辑的处理，吞吐能力提高

SPA缺点

- 首屏加载慢
  - 路由懒加载， 代码压缩，CDN加速，网络传输压缩
- 不利于SEO（搜索优化）Search Engine Optimization
  - 可以使用SSR服务器端渲染

创建 SPA 项目的方案：

- 基于Vite创建SPA项目 ：只是支持Vue3.x， 不是基于webpack，运行速度快，功能小而巧，不建议企业开发使用 -----> 会慢慢变强
- 基于vue-cli创建 ： 都支持，基于webpack，运行速度较慢，功能大而全，建议企业开发的时候使用【高版本变为了@vue】

## 介绍

Vue.js 有两个重要概念实现，一个是数据绑定，另一个就是组件化。

**所谓组件化，就是把页面拆分为多个组件，每个组件依赖的JS、CSS、HTML、模板、图片等资源整合在一起开发和维护**。因为组件是资源独立的，所以组件在系统内部可复用，组件和组件之间可嵌套，若项目比较复杂，可大大简化代码量，且对后期的需求变更维护较好。

Vue 的组件化：

- 它提供了一种抽象，让我们可以开发一个个独立可复用的小组件来构造我们的应用。
- 任何的应用都可以被抽象成一个组件树。
- 每个组件都相当于一个独立的 `new Vue()` 实例，所以可以在同一个位置上复用同一个组件标签，同时，每个组件都会各自独立维护它的 `data`  数据状态，因为你**每用一次组件，都会创建一个新的 `new Vue()` 实例**。
- **每个组件都是一个独立的对象，所维护的都是对应 `.vue` 组件内定义的 `name` 、`data`、`methods` 等属性的对象。**

如图示：

![](media/Vue 的组件化.png)

> 释：每个方块都是一个组件，每个组件内都包含有它所依赖的 JS、CSS、HTML、模板、图片等资源，多个方块之间互相联系。

### Vue 的组件定义

**在 Vue 工程中，每个组件的文件名称以 `.vue`  作为后缀**。它共分为 `主组件`  和 `子组件 `  两种：

> 注：Vue的每个 `.vue` 单文件组件都是由 vue-loader 插件来解析的。
>
> vue-loader 的作用：**解析 `.vue` 单文件组件，在 style 标签中添加 `scoped` 属性，会自动在某个组件中所有标签上添加以 ==data-v== 开头的唯一 hash 标签属性**。

#### 根组件	

一般命名为 ：`App.vue` ，**用于集成其他子组件在一起整合**，并最终输出到主页面 `index.html`  中。

#### 子组件

一般存放于 `components`  目录下，**用于设定一些独立功能**，并暴露被主组件 `App.vue`  或其他子组件引用。

## SFC 组件构成

组件化有个特点：**组件是资源独立的，组件一切依赖的资源都是存放在一起的**。也叫 **SFC（Single file component）单文件组件**

所以，**一个 `.vue`  子组件中，都会由对应的 `<template>`  HTML 模板内容、`<script>`  及 `<style>`  三部分组成**。

如：

```html
<template>
	...
</template>

<script>
	...
</script>

<style lang="less" scoped>
	...
</style>
```

解释：

### \<template>

作用：用于定义当前子组件的模板内容，也可引用其他组件标签输出到模板内。

特性：==\<template> 是vue提供的容器标签，只是起到**包裹性质**的作用， 不会被渲染成真正的DOM元素， 也就是只要通过main.js渲染到el区域中才会生效==

> 注意：**每个 \<template> 内都有且仅有一个 HTML 根节点**。

#### $el 属性

作用：返回当前组件实例挂载的 `<template>` DOM 元素。自 `mounted` 钩子函数执行后生效。

```vue
<template>
  <div>
    {{ name }}
    {{ intro }}
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Jack',
      intro: '一个学生',
    }
  },
  mounted() {
    console.log(this.$el)
  }
}
</script>
```

![](media/$el属性.png)

### \<script>

> 【可选】

作用：用于规定子组件的功能行为、注册/引用其他子组件，配置并暴露当前子组件。

由于组件就是一个可复用的  `new Vue()` 实例，所以它们与 `new Vue()`  接收相同的选项，例如 `data` 、`compouted` 、`watch`、`method`  及生命周期钩子等。

注意： ==**el 属性例外，该属性不可以为组件所用**==。

#### name  选项

- 通过name为当前组件自定义一个名称【首字母大写】

后继 `this.$router` 的 `params` 传参路由选择都会通过 `name` 选项来匹配组件。

##### 匿名组件

> 没有设定 `name` 选项的未命名组件，会显示为 `<Anonymous Component>`。

#### data 选项

- vue 组件渲染期间需要用到的数据，它是一个函数，return 一个JavaScript对象，使用到的数据都存放在 return  的对象中，Vue会将它转换为响应式对象。

##### ==data 必须是一个函数==

> 注意：**组件的 `data`  必须是一个函数**。同时 `data`  函数必须返回一个 对象。
>
> 原因：因为在 Vue 中，**每个子组件都是一个拥有独立作用域的 Vue 实例，为确保子组件之间的变量不互相冲突，便以函数作用域的形式让每个 Vue 实例都维护一份 data 被返回对象的独立的拷贝，以避免全局污染**。
>
> > 在组件内部可通过 `this` 来直接访问 `data` 中的状态变量，以此来避免变量指向混淆。
>
> ```javascript
> Vue.component('button-counter',{
>  data (){
>      return  {
>          msg : 'this is a page'
>      }
>  }
> });
> ```
>
> 注： `data`  函数返回的对象数据状态可在注册的 `button-counter`  组件内调用输出。

#### $data 属性

组件实例创建后，可通过 `this.$data` 访问这个 `data(){}` 函数返回的响应式对象。同时，**组件实例也代理了对 `$data` 的操作。即 `this.a === this.$data.a`**。

```vue
<script>
export default {
  data() {
    return {
      name: 'Jack',
      intro: '一个学生'
    }
  },
  created() {
    this.log()
  },
  methods: {
    log() {
      console.log(this.$data) // Proxy {name: 'Jack', intro: '一个学生'}
    }
  }
}
</script>
```

##### 注意点

以 `_` 和 `$` 开头的 `data` 属性不会被 Vue 代理，因为这与 Vue 内置属性、方法的命名方式冲突，必须以 `this.$data._xxx` 来访问。

错误示例：

```vue
<template>
    <button>{{ $ads }}</button>
    <!-- TypeError: this.$ads is not a function -->
</template>

<script>
export default {
  data() {
    return {
      $ads: 1
    }
  }
}
</script>
```

正确示例：

> **以 `_` 和 `$` 开头的属性必须以 `$data` 来调用**。

```vue
<template>
    <button>{{ $data.$ads }}</button>
</template>

<script>
export default {
  data() {
    return {
      $ads: 1
    }
  }
}
</script>
```

### \<style>

> 【可选】
>
> 在 SPA 单页面应用中默认为全局样式【只有一个 index.html】

作用：用于设定当前子组件的 模板样式。

#### scoped

- 表示 `<style>`  内的样式**只在当前子组件内部中生效，不被其他子组件共享**。
- 若**不使用 `scoped`  ，则表示全局样式，可被其他子组件引用**。
- 它只会对**组件本身和子组件的最外层标签**起作用。

##### 底层实现原理

当对某个 `.vue` 子组件的 `<style>` 标签**设定了 `scoped` 属性之后**，`vue-loader` 插件会自动为该子组件下的所有标签都**自动添加上一个相同的以 ==data-v== 开头的唯一 hash 属性**，同时根据 **==CSS 属性选择器==**的样式规则单独来为标签设定局部CSS样式。

> 如图所示：a
>
> ![](media/scoped 底层实现原理.png)

相关说明：

- 使用 scoped 后，父组件的样式将不会渗透到子组件中。
- 同一子组件自动生成的[data-v-be498722]是相同的。
- 递归组件自动生成的[data-v-be498722]是相同的，所以设置的样式会应用到递归组件的所有对应标签。

##### /deep/ 深度样式

> scoped 有一个特点：**除了父组件所有的标签之外，只会对子组件的根节点标签添加上 对应相同的`data-v` 属性**。若想要在父组件中对子组件内部的其他深层级标签设置局部样式， 仅凭 scoped 是无法做到的。
>
> > 因为 **scoped 生成的 `p[data-v-d89wd]` 是属性选择器只能找到标签本身，它的子标签并不会继承**。

而 Vue 提供了 `/deep/` 字符来解决这个问题。

- `/deep/` 字符：代表==**当前组件生成的 [data-v-d89wd] 占位符**==，后面紧随要修改的后代标签。以此生成一个 **==CSS 后代选择器==**。

简单理解：==**/deep/ 用于父组件设定子组件的样式**==。

###### 语法

```css
<style scoped>
/deep/ p { color: red; }
</style>
```

生成为：

> [data-v-d89wd] p { color: red; }

这样就能**以 `[data-v-d89wd]` 表示一个父元素，找到它下面的子元素 `p`** 来设定 CSS 样式。

###### 示例

> Sub.vue 【子组件】
>
> ```vue
> <template>
>   <div>
>     <span>Sub</span>
>   </div>
> </template>
> ```
>
> Deep.vue 【父组件】
>
> ```vue
> <template>
>   <div class="section">
>     <div class="component"> Component </div>
>     <Sub></Sub> <!--默认是找不到该子组件下的子标签的-->
>     <!--子组件，只会在根节点上生成 data-v-08e559c8-->
>   </div>
> </template>
> 
> <style scoped>
>   .component { font-size: 18px; color: blue; }
>     
>   /deep/ span { color: red; }
> </style>
> ```
>
> 效果图：
>
> ![](media/deep 的原理.png)

##### `>>>`  和 `::v-deep`

注：**`/deep/` 、`>>>`、`::v-deep` 三个都是深度作用选择器，在作用上是一样的，只不过根据环境不同而选择不同兼容的语法而已**。

顺序如下：

- **仅兼容 `css`：`>>>`**
- **仅兼容 Vue 2.x 及以下的 `css`、`less`、`sass` 等：`/deep/`**
- **支持 Vue 3.x 及以下的  `css`、`less`、`sass` ：`::v-deep`**

也就是说，`>>>` 是适配性最差的，不被 `sass` 等CSS 编译器所兼容，于是便采取了 `/deep` 方案；而后面推出了 Vue 3.x 版本，为了整体兼容，便出现了 `::v-deep` 语法糖。

#### lang

- 表示该 `<style>` 标签内应用的 **CSS 样式规范**。如 `less`、`scss`...
  - 会有相对应的 loader 来编译加载。

#### CSS module 

`CSS module` 是一种 CSS 预编译写法，它可以用在 `<style module>` 标签中。可用于设置局部动态样式，也可作为 `css scoped` 的替代方案。

语法：

```vue
<style module>
    .red {
        color: red;
    }
    .green {
        color: green;
    }
</style>
```

编译后的样式类名：

```vue
<style module>
    .uPnqZhAECB9E3TJ4lJe71_0 {
        color: red;
    }
    ._1efoXFIJDR5Muz99k-lDNY_0 {
        color: green;
    }
</style>
```

- `<template>` 模板中使用：

```vue
<template>
  <ul>
    <li v-for="(news, index) in newsArr" :key="index" :class="index % 2 == 0 ? $style['red'] : $style['green']">{{ news }}</li>
  </ul>
</template>
```

- `js` 调用：

```javascript
created(){
    console.log(this.$style)
    // {red: 'uPnqZhAECB9E3TJ4lJe71_0', green: '_1efoXFIJDR5Muz99k-lDNY_0'}
}
```

#### CSS BEM 约定

`BEM` 表示 `Block-Element-Modifier`。用于规定 CSS 样式类名的规范，避免与 HTML 元素命名混淆，以此提高代码可读性。

- `BEM` 由 块、元素、修饰符 三部分组成

语法：

```css
.card__item--blue {
   ...
}
/* 
其中：
	card : 块【父元素】
	card__item : 元素【子元素】
	card__item--blue : 元素【有差异的子元素】
*/
```

如：

```html
<div class="card">
  <h2 class="card__header">
    Card Header
  </h2>
  <ul class="card__list">
    <li class="card__item">
      List Item 1
    </li>
    <li class="card__item">
      List Item 2
    </li>
    <li class="card__item card__item--blue">
      List Item 3
    </li>
  </ul>
</div>
```

### vue-template-complier 插件

在 Vue 项目中，所有的 `.vue` 单文件组件都是通过 `vue-template-compiler` 插件来完成解析与加载的，它会将所有的 `.vue` 文件都编译成 JavaScript 代码交给浏览器去执行。

工作原理：vue-template-compiler是编译vue模板的包，**传入 \<template> 模板返回AST抽象语法树**。

```javascript
const compiler = require('vue-template-compiler')

const val = compiler.compile('<span class="active" :total="count">666</span>')
```

输出结果如下：

```javascript
const res = {
  ast: {
    type: 1,
    tag: 'span',
    attrsList: [ { name: 'total', value: 'count' } ],
    attrsMap: { class: 'active', ':total': 'count' },
    rawAttrsMap: {},
    parent: undefined,
    children: [ { type: 3, text: 666, static: true } ],
    plain: false,
    staticClass: '"active"',
    hasBindings: true,
    attrs: [ { name: 'total', value: 'count', dynamic: false } ],
    static: false,
    staticRoot: false
  },
  render: `with(this){return _c('span',{staticClass:"active",attrs:{"total":count}},[_v("666")])}`,
  staticRenderFns: [],
  errors: [],
  tips: []
}
```

> render函数回调用很多的函数，它是渲染时候用的的辅助函数。
>
> > 源码路径 https://github.com/vuejs/vue/blob/dev/src/core/instance/render-helpers/index.js
> >
> > ```javascript
> > export function installRenderHelpers (target: any) {
> >  target._o = markOnce
> >  target._n = toNumber
> >  target._s = toString
> >  target._l = renderList
> >  target._t = renderSlot
> >  target._q = looseEqual
> >  target._i = looseIndexOf
> >  target._m = renderStatic
> >  target._f = resolveFilter
> >  target._k = checkKeyCodes
> >  target._b = bindObjectProps
> >  target._v = createTextVNode
> >  target._e = createEmptyVNode
> >  target._u = resolveScopedSlots
> >  target._g = bindObjectListeners
> >  target._d = bindDynamicKeys
> >  target._p = prependModifier
> > }
> > ```
>
> 可是上面没有没有_c，我们继续寻找源码可以发现在 initRender 这里，路径 https://github.com/vuejs/vue/blob/dev/src/core/instance/render.js
>
> _c() :
>
> ```javascript
> vm._c = (a, b, c, d) => createElement(vm, a, b, c, d, false)
> ```
>
> createElement 用于创建虚拟节点 VNode。路径 https://github.com/vuejs/vue/blob/dev/src/core/vdom/create-element.js
>
> ![](media/f465547e54304540908a26ba4c7ed65c.png)
>
> VNode 可以在Vue实例上查看。
>
> ```vue
> <body>
>   <span id="app" class="active" :total="count">666</span>
>   <script>
>     var app = new Vue({
>       el: '#app',
>       data: {
>         count: 666
>       }
>     })
>     console.log(app)
>   </script>
> </body>
> ```

总结：==**vue 在渲染阶段会把模板编译为AST，然后根据AST生成render函数，底层通过调用render函数会生成VNode创建虚拟DOM**==。

## 注册组件

在 Vue 中可以通过自定义组件开发来实现一些特殊功能。

使用组件有三个步骤：

- 定义组件，即创建组件构造器
- 注册组件
- 使用组件

### 组件构造器

通过 `Vue.extend()`  全局方法**将得到一个静态化的 Vue 全局/局部组件 options 选项构造器**。

> **静态化：即未执行生成 Vue 实例的静态模板，仅仅只是一些包含有 `data`、`name`、`watch` ...等选项的代码基类而已。**

注：**由于 `Vue.extend()` 是编译一个组件构造器，不具备实例特性，所以不能使用在 `new Vue()` 的 `components` 中注册，需要先借助 `Vue.components` 注册到 Vue 全局之后，才能作为一个组件实例使用**。

#### Vue.extend() 全局继承

- `extends` 意为继承，可引入其他子组件实例继承它的内容来扩充当前组件。

> **`Vue.extend()` 可以理解为可动态扩充的纯 JavaScript 版 SFC 组件。通过 `template`  或 `el` 选项挂载 DOM 结构之后，创建一个组件实例，并扩充其他子组件混入其中，最后通过 `Vue.component()` 进行注册。**

语法：

```javascript
//子组件 constructor 构造器
const todoItem = Vue.extend({
    template: `<ul>
		<todoItem v-for="(item,index) in todoData" :key="index" v-html="item"><todoItem/>
	<ul/>`
});

//父组件 constructor 构造器
const Item = Vue.extend({
    template : `<li>{{text}}<li/>`,
    props: {
        todoData: {
            type: Array,
            default: []
        }
    },
    //局部注册子组件
    components: {
        todoItem: todoItem
    }
});

//注册到全局
Vue.component('item',Item);
```

```html
<div id="app">
	<item :todo-data="geoList"></item>
</div>

<script>
	new Vue({
        data: {
            geoList : [
                {id: 0,text: '蔬菜'},
                {id: 1,text: '水果'},
                {id: 2,text: '肉干'},
                {id: 3,text: '果干'},
            ]
        }
    }).$mount('#app');
</script>
```

作用：**定义一个组件构造器，传入`template`  为 HTML 模板，用于调用组件并将模板内容输出给页面上**。

需要注意的是，组件定义了之后不能直接使用，需要先注册一下组件。

##### propData 

`Vue.extend()` 方法构建的组件选项可以以 `new ` 的方式来创建实例，而 **Vue 提供了传参选项 `propData`，用于传入子组件 `prop` 选项中接收**。

```javascript
var Comp = Vue.extend({
  props: ['msg'],
  template: '<div>{{ msg }}</div>'
})

var vm = new Comp({
  propsData: {
    msg: 'hello'
  }
})
```

#### extends 局部继承

`Vue.extends()` 和 `extends` 选项具有相同的作用，都是用来**引入其他组件实例扩充本组件的功能**。

区别在于：

- **`Vue.extends()` 是全局扩充继承**
- **`extends` 选项是组件局部扩充继承，作用类似于 `mixins` 混入**

```vue
<div id="app">
  {{ message }}
  <button @click="changeValue">changeValue</button>

  {{ count }}
  <button @click="countAdd">countAdd</button>
</div>

<script>
// 扩充的对象，需符合 vm 实例选项语法
const common = {
  data: {
    key: 'common',
  },
  updated(){ // common 的 updated() 比 组件的 updated 更先执行
    console.log('common : updated')
  },
  methods: {
    changeValue(){
      this.message = '对的，你是'
      console.log('common : changeValue')
    },
    // 调用 common 扩充对象的方法
    countAdd(){
      this.count++
      console.log(this.count) // 1
    }
  }
}

// 被扩充的组件实例
const vm = new Vue({
  el: '#app',
  data: {
    functional: '构造器',
    message: '我是一个粉刷匠',
    count: 0
  },
  watch: {
    message (val) {
      console.log(val) // 不，你不是
    }
  },
  created(){
    console.log(this.key) // common
  },
  updated(){
    console.log('vm : updated')
  },
  methods: {
    // 若当前组件与扩充的 common 选项有同名的方法时，只会执行当前组件的方法
    changeValue(){
      this.message = '不，你不是'
      console.log('vm : changeValue')
    }
  },
  extends: common // 继承 common 外部对象的选项内容
})
</script>
```

注意：

- **若组件中有某个方法的名称与继承过来的方法名一样，则只会执行组件原本的方法，继承过来的方法是不会被执行的。**
- **`updated()` 方法执行优先级: 外部对象 > 组件本身。即扩展的 `updated` 方法比组件原生的`updated`方法先执行**

##### 与 `mixins` 的区别

> **`extends` 和 `mixins` 都是继承扩充外部的实例对象来扩充当前组件的功能。**

- **`mixins` 接收一个数组，可以继承扩充多个实例的内容**
- **`extends` 接收一个对象，只能继承扩充一个实例的内容**

封装Message插件示例：

`message.vue`

```vue
<template>
  <transition name="fade-slide">
    <div class="m-message" :class="type" v-show="visible">
      <span class="icon">{{ icon }}</span>
      <span class="text">{{ message }}</span>
      <span class="close" v-if="showClose" @click="hide">X</span>
    </div>
  </transition>
</template>

<script>
export default {
  name: "MMessage",
  props: {
    type: {
      type: String,
      default: "info",
    },
    message: {
      type: String,
      default: "",
    },
    duration: {
      type: Number,
      default: 3000,
    },
    showClose: {
      tyep: Boolean,
      default: false,
    },
  },
  data() {
    return {
      visible: false,
    };
  },
  computed: {
    icon() {
      const icon = {
        success: "✓",
        danger: "✗",
        warning: "!",
        info: "ℹ",
      };
      return icon[this.type] || "";
    },
  },
  methods: {
    show() {
      this.$nextTick(() => {
        this.visible = true;
        if (this.duration) {
          setTimeout(() => {
            this.hide();
          }, this.duration);
        }
      });
    },
    hide() {
      this.visible = false;
      setTimeout(() => {
        this.$destroy();
        this.$el.remove();
      }, 300);
    },
  },
};
</script>

<style lang="scss" scoped>
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.5s ease;
}

.fade-slide-enter-form {
  opacity: 1;
  transform: translateY(20px);
}

.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(0px);
}

.m-message {
  position: fixed;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  z-index: 9999;
  border-width: 1px;
  border-style: solid;
  border-radius: 4px;
  min-width: 380px;
  padding: 13px 15px 13px 20px;
  overflow: hidden;
  box-sizing: border-box;
  border-color: #ebeef5;
  background-color: #edf2fc;
  transition: opacity 0.3s, transform 0.4s, top 0.4s, -webkit-transform 0.4s;
  display: flex;
  align-items: center;

  span.icon {
    display: inline-block;
    vertical-align: middle;
    font-weight: bold;
  }

  span.text {
    padding: 0;
    font-size: 14px;
    line-height: 1;
    padding-left: 16px;
  }

  span.close {
    position: absolute;
    right: 26px;
    top: 50%;
    transform: translateY(-50%);
    cursor: pointer;
    transition: opacity 0.1s ease;
    color: #c0c4cc;
    font-size: 16px;

    &:hover {
      opacity: 0.7;
    }
  }

  &.success {
    background-color: #f0f9eb;
    border-color: #e1f3d8;
    color: #67c23a;
  }

  &.danger {
    background-color: #fef0f0;
    border-color: #fde2e2;
    color: #f56c6c;
  }

  &.warning {
    background-color: #fdf6ec;
    border-color: #faecd8;
    color: #e6a23c;
  }

  &.info {
    border-color: #ebeef5;
    background-color: #edf2fc;
    color: #909399;
  }
}
</style>
```

`message.js`

```javascript
/** 对外导出 MMessage 组件的实例功能 */
import Vue from "vue";
import MMessage from "./index.vue";

// 先创建消息组件的实例构造器
const MMessageConstructor = Vue.extend(MMessage);

// 用于存储当前消息组件实例，在使用时每次都创建新的，防止重复创建
let currentMsg = null;

// 创建消息组件的实例，传入 options 组件参数
const createMessage = (options) => {
  // 如果当前消息组件实例存在，则销毁
  if (currentMsg) {
    currentMsg.hide();
    currentMsg = null;
  }

  // 创建新的消息组件实例
  const instance = new MMessageConstructor({
    propsData: options,
  });

  // 将消息组件实例挂载到 body 上
  instance.$mount();
  document.body.appendChild(instance.$el);

  // 存储当前实例
  currentMsg = instance;

  // 显示当前消息组件
  currentMsg.show();

  return instance;
};

/**
 * 建立一个可对外导出的 message 的函数对象，该 message 对象包含了success\danger\warning\info等不同类型的消息方法
 * 当外部调用 message.xxx() 方法时，就会创建对应的消息组件实例
 */

// 处理 $message({}) || $message('xxx') 的情况
const MessageClass = function (options) {
  if (typeof options === "string") {
    return createMessage({ message: options });
  } else if (
    options &&
    typeof options === "object" &&
    Reflect.ownKeys(options).length > 0
  ) {
    console.log(options);
    return createMessage(options);
  }
};

// 处理 $message.xxx() 的情况
["success", "danger", "warning", "info"].forEach((type) => {
  MessageClass[type] = (options) => {
    return createMessage(options);
  };
});

// 关闭当前消息
MessageClass.close = () => {
  if (currentMsg) {
    currentMsg.hide();
    currentMsg = null;
  }
};

export default MessageClass;

// Vue.use 作为全局插件使用
export const Message = {
  install(Vue) {
    Vue.prototype.$message = Message;
  },
};
```

`App.js`

```javascript
import { Message } from "./plugins/m-ui";
Vue.use(Message);
```

```
this.$message({ type: "danger", message: "错误", duration: 0 });
this.$message("成功");
```

### 注册组件

**在使用自定义组件之前必须注册**，Vue 提供了 **全局注册**  和  **局部注册** 的 2 种方式：

未注册组件，在使用时会报错以下错误信息：

![](media/未注册组件报错信息.png)

#### 全局注册

通过 `Vue.component()`  全局方法注册一个全局组件。

##### Vue.component()

语法：

```javascript
Vue.component(tagName,componentConstruct);
```

作用：**将传入的 `componentConstruct`  组件构造器注册为一个组件，并为它取一个组件的标签名称**。

参数：

- `tagName` ：组件标签名，用于调用并挂载到 Vue 应用的 View 层展示。
- `componentConstruct` ：由 `Vue.extend()`  创建的组件构造器对象

注：**组件必须挂载到某个 Vue 应用中**，否则它不会生效。

##### 简写语法

Vue 的组件除了使用 `Vue.extend() > Vue.component()` 的顺序来创建之外，还可以使用  `Vue.component`  直接传入 `options` 参数来构造，效果是一样的。

```javascript
Vue.component('button-counter',{
    template : `<div v-on:click="counter">You clicked me</div>`
});
```

#### 局部注册

Vue.js 也支持局部注册，即**将一个 `.vue`  的单文件组件，引入到其他 Vue 组件内部使用 `components`  选项进行注册**。如：

```html
<script>
import HelloWrold from './component/HelloWorld';

export default {
    components : {
        //注册组件到当前组件上，可在此组件上引用 HelloWorld 来展示它的 template 模板输出内容
        HelloWorld
    }
}
</script>
```

##### 组件别名

当引入的子组件与 HTML 原生标签命名 一样时，为避免命名冲突，可采用组件别名的方式：

- 驼峰式写法：

```javascript
//<HelloWorld>
components : {
	HelloWorld
}
```

- `kebab-base` 写法：

```javascript
//<hello-world>
components : {
	'hello-world': HelloWorld
}
```

#### 区别

- **全局组件是挂载在 `Vue.options.components`  下**
- **局部组件是挂载在 `vm.$options.components`  下**

这也是全局组件能被任意使用的原因。

### 异步组件 import()

概念：将项目中的一些模块代码拆分成组件，只有当需要用到的时候才会进行加载。

一般都配合 Webpack 的 **`code-splitting`** 功能来使用：

```javascript
chainWebapck config => config.optimization.runtimeChunk('single')
```

> code-splitting：**代码拆分、将异步引入的代码拆分成多个独立模块进行懒加载。**

**主要是通过 `import()` 和 `require()` 方式返回一个 `Promise` 的函数来引导异步组件的引入方式，直到使用时才异步懒加载**。

> - `import() ` 是ES6 官方写法
> - `require()` 是 CommonJS 模块化写法

#### 全局注册

```javascript
Vue.component('async-com',() => import('@/components/async-com'))

Vue.component('async-com',(resolve) => require(['@/components/async-com'],resolve))
```

> 可以看出，`route.js` 路由文件中的组件都是异步引入的方式。

#### 局部注册

```javascript
// 同步引入
import MyComponent from  './MyComponent'

// 动态异步引入（懒加载）
components: {
    MyComponent: () => import('./MyComponent')
}
```

作用：动态引入组件的核心作用就是**优化首屏加载性能**，通过代码分割将不必要的代码延迟加载，提升用户体验。

正常情况下，**Webpack 会将所有同步执行的代码全装入一个 chunk 中进行打包，当遇到 `() => import() `  这种异步代码时，会跳过等使用到时再进行 chunk 分割打包，最终形成了一个`[app.hash]`主包和若干个 chunk 独立代码包。**并且，只有当组件真正被渲染时，才会加载这些文件。

```js
import Board from './components/Board' 
components: { 
  Board,  // 会随着当前文件一起打包到 app.[hash].js 主包中
  
  // 使用动态导入后，Webpack 会自动生成单独的 chunk 文件，如：0.js, 1.js 或 MyComponent.[hash].js
  HomePage: () => import('@/components/HomePage.vue'),
  UserProfile: () => import('@/components/UserProfile.vue'),
}
```

构建后的输出：

```
dist/
├── js/
│   ├── app.[hash].js          # 主入口文件
│   ├── 0.[hash].js            # HomePage 组件
│   ├── 1.[hash].js            # UserProfile 组件
│   └── 2.[hash].js            # SettingsPanel 组件
```

#### 应用场景

###### 1、合理划分懒加载边界，进行条件性加载

```js
export default {
  components: {
    // 首屏必需的组件，同步加载
    Header: Header,
    Footer: Footer,
    
    // 非首屏组件，懒加载
    ChartWidget: () => import('./ChartWidget.vue'),
    DataTable: () => import('./DataTable.vue'),
    UserProfile: () => import('./UserProfile.vue'),
    
    // 根据不同设备端口加载不同的组件视图
    NavigationMenu: () => {
     if (this.$store.state.isMobile) { // 手机端
         return import('@/components/MobileNav.vue')
     } else { // PC 端
         return import('@/components/DesktopNav.vue')
     }
  	}
  }
}
```

###### 2、路由懒加载

```js
/* 在 VueRouter 中，基本使用的都是路由级别的组件懒加载 */
const routes = [
	{
		path: '/dashboard',
		component: () => import('./components/dashboard')
	},
	{
        path: '/profile',
        component: () => import('./views/UserProfile.vue')
     }
]
```

###### 3、预加载关键组件

```js
/* 通过 webpackPrefetch: true 进行预加载 */
components: {
  UserProfile: () => import(/* webpackPrefetch: true */ './UserProfile.vue')
}
```

###### 4、通过命名 chunk 优化打包文件结构

```js
/* 通过 webpackChunkName 注释指定 chunk 名称，同一个 chunk 名会被分类打包到一起 */
components: {
  AdminPanel: () => import(/* webpackChunkName: "admin" */ './AdminPanel.vue'),
  UserDashboard: () => import(/* webpackChunkName: "user" */ './UserDashboard.vue'),
  
  // 多个组件打包到同一个 chunk
  FormInput: () => import(/* webpackChunkName: "forms" */ './FormInput.vue'),
  FormSelect: () => import(/* webpackChunkName: "forms" */ './FormSelect.vue'),
  FormCheckbox: () => import(/* webpackChunkName: "forms" */ './FormCheckbox.vue')
}
```

### 组件标签

组件是可复用的 Vue 实例，且带有一个 `name` 名字，可以在`<template>`中，把这个组件当做**自定义元素**来使用。

解释：是用于被其他组件引入后以 HTML 元素的形式调用并输出 `template`  模板内容的介质。

如下示例：

> 先创建一个子组件：

```javascript
Vue.component('button-counter',{
    template : `<div v-on:click="counter">You clicked me</div>`
});
```

这个全局子组件的组件标签就是 `<button-counter/>`，可在其他 `new Vue()` 实例中调用输出 `template`  中的内容。

> 注：每个组件都是可复用的 `new Vue()` 实例，所以也可被其他子组件引用。
>
> > 组件标签 采用 `kebab-case`  命名。

示例：

```html
<div id="app">
    <button-counter></button-counter>
</div>
<script>
    Vue.component('button-counter',{
        data : function (){
            return {
                    count : 0
            }
        },
        template : `<div v-on:click="count++">You clicked me {{count}} times;</div>`
    });

    const app = new Vue({el : '#app'});
</script>
```

> 最终的页面 HTML 结构：
>
> ```html
> <div id="app">
> <div>
>     You clicked me 0 times;
> </div>
> </div>
> ```

#### 组件别名

组件名除了可使用标准名称、`kebab-case`  风格之外，也可以在组件标签名与 HTML 原始标签名冲突时，为组件标签取个别名来避免。

```html
<template>
  <div class="container">
    <!--标准名称-->
    <Search></Search>
    <!--kebab-case 风格名称-->
    <user-main></user-main>
  </div>
</template>

<script>
  import Search from "./components/Search";
  import Main from "./components/Main";

  export default {
    name: "App",
    components : {
      Search,
      //由于 Main 标签与 HTML 原始标签命名冲突，所以需要为其取个别名
      UserMain : Main
    }
  }
</script>
```

## 组件通信

### 消息发布/订阅 模式

#### 概念

消息发布/订阅 模式，也称为**观察者模式**，它是一种`消息分发模型`：

- **首先设定多个终端负责订阅，即建立监听，等待回应【subscribe】**

- **一个终端负责发布，向一个或多个订阅终端传递消息，并触发订阅端的监听事件回调函数【publish】**
- 一次发布，执行多个订阅

以此达到 **一对多通信** 的模式

> 订阅者/发布者：类似于 JavaScript 中的 `addEventListener('click', callback)` 事件监听机制就采用了该模型。可以建立多个 `click` 事件，并传入相关的订阅回调函数，当用户点击了鼠标，执行了 `click` 操作时，则会执行全部已事先定义好的 `click` 事件回调。
>
> > 注意：Vue 的 **$on/$emit** 就是发布/订阅模型。
>
> ```javascript
> dom.addEventListener('click', () => {})
> dom.addEventListener('click', () => {})
> dom.addEventListener('click', () => {})
> 
> // 这里的 dom 相当于订阅者，传入的 callback 是触发的订阅事件回调，当 click 触发之后内部会执行发布操作，执行相关回调函数。
> ```

如图：

![](media/消息订阅-发布模型.png)

#### 自定义实现

`index.js`：

```javascript
/**
 * 发布订阅模型：
 * 概念：一对多，一个事件可以被多个订阅者订阅，当事件触发时，所有订阅者都会收到通知。
 *      类似于 addEventListener('click', fn) ，click 事件监听可以被多个函数订阅，当 click 事件触发时，所有订阅的函数都会执行。
 * 实现：
 *  1、建立一个事件调控中心对象 events，用于存储事件。以 key:value 形式存储，key 为监听事件名称，value 为事件数组。
 *  2、建立 subscribe 订阅事件，当外部调用 subscribe 时，将传入的监听事件名及事件回调函数存储到对应的事件对象中。
 *  3、建立 publish 发布事件，当外部通过某个事件名调用 publish 时，遍历事件名对应的事件数组，依次执行对应的事件回调函数。
 */

const EventEmitter = {
  // 事件调控中心
  events: {},
  // 订阅事件：传入事件名和事件回调函数，将事件回调函数存储到对应的事件数组中
  subscribe: function (eventName, callback) {
    // 如果事件不存在，则创建一个事件数组
    if (!this.events[eventName]) {
      this.events[eventName] = [];
    }
    // 添加订阅回调函数到事件数组中
    this.events[eventName].push(callback);

    return this.unsubscribe.bind(this, eventName, callback);
  },

  // 发布事件：传入事件名和事件参数。根据事件名，遍历事件数组，依次执行事件回调函数
  publish: function (eventName, ...args) {
    // 如果该事件存在，则遍历事件数组，依次执行事件回调函数
    if (this.events[eventName] && this.events[eventName].length > 0) {
      this.events[eventName].forEach((callback) => {
        callback(...args);
      });
      return true;
    } else {
      return false;
    }
  },

  /**
   * 取消订阅函数：外部需要调用一次 unsubscribe(eventName, callback)（callback 可选），根据事件名取消对应的订阅回调函数。
   * 1、当没有传入 callback 事件回调函数时，代表取消 eventName 该事件名下所有订阅回调函数
   * 2、当传入了 callback 事件回调函数时，代表取消 eventName 该事件名下指定对应的订阅回调函数
   *
   * 可以理解为：addEventListener('click', fn) 的 removeEventListener('click', fn)，其中 fn 必须为同一个对象
   */
  unsubscribe: function (eventName, callback) {
    let callbacks = this.events[eventName];
    if (!callbacks) return false;
    // 如果事件存在，则遍历事件数组，找到对应的事件回调函数，并删除
    if (callback) {
      // 根据 callback 事件对象进行对比，取消对应的订阅回调函数
      this.events[eventName] = callbacks.filter((cb) => cb !== callback);
    } else {
      // 没有传入事件回调对象，代表取消所有订阅回调函数
      delete this.events[eventName];
    }

    return true;
  },
};

export default EventEmitter;
```

Vue 组件之间的关系分为父子关系、兄弟关系，根据不同组件关系 Vue 提供了几种组件之间通信的方式：

### 父子组件通信

Vue 的组件通信机制：组件之间通信必须是父子关系组件之间传递数据，通常**由父组件传递给子组件，若有多层嵌套组件，则由 上一个组件传递给下一个组件，依次逐层传递下去**。

如图：

![](media/组件通信模式.png)

#### props (父 > 子)

描述：**当想要在一个组件内向另外一个嵌套的子组件传递数据时，可通过 `props`  选项来实现父子组件之间的通信。**

> ==**父组件 > 子组件 通信**==

作用：**子组件定义 `props` 数组列表定义要接收的外部传入数据，父组件通过 `v-bind:` 传入对应的数据值给子组件内部处理**。

![](media/父子组件通信结构.png)

##### 语法

- 简易版本：

  ```javascript
  Vue.component('button-counter',{
      props : ['title'],
      template : `<h3>{{ title }}</h3>`
  });
  ```

- 约束版本：

  ```javascript
  Vue.component('button-counter',{
      props: {
          title: {
          	required: true, //规定必须给 title 传值，否则报错
          	type: String,
          	default: '1'
          }
      },
      template : `<h3>{{ title }}</h3>`
  });
  ```

> 当一个 prop 被注册之后，就可以在组件标签上把数据作为一个自定义 attribute 传递进来：
>
> ```html
> <div id="app">
>     <blog-post title="我的第一个博客"></blog-post>
> </div>
> ```
>
> > 最终输出：
> >
> > ```html
> > <div id="app">
> >  <h3>我的第一个博客</h3>
> > </div>
> > ```
>

原理：**事先为子组件注册 porp 属性，当在父组件内引用子组件时，可作为组件标签上的属性使用，并为其传值，并在 `template`  模板内调用输出**。

##### 属性

- **required**：规定是否必须传入该 props 值。

- **type** ：规定 props 传值的数据类型。【Boolean、String、Object...】

  - **只接受单个类型值：`type: String`**
  - **接受多个类型值：`type: [String,Bumber]`**

- **default**：规定 props 参数的默认值。

- **validator**：验证函数，可接受一个回调函数来验证传入的 props 参数是否符合某种规范，并最终以返回 true / false 来告知是否验证通过。

  ```javascript
  props: {
    flag: {
      type: String,
      validator: str => ['success', 'primary', 'error', 'warning', 'info', 'default'].includes(str)
   }
  }
  ```

##### 特性

- 访问 props 属性就像访问 data 中的值一样，**直接通过 `{{}}`  输出表达式调用**即可。、
- 一个组件默认可以有任意数量的 prop，任何值都可以传递给 prop。

##### 示例

```html
<div id="app">
    <!--将相关数据传递给 prop 属性，会在调用 prop 属性的对应位置上输出-->
    <blog-post title="HashMap原理底层剖析" author="码农飞哥" content="HashMap底层数据结构：Entry数组+链表+红黑树（JDK1.8版本） Entry+链表（JDK1.7版本）......"></blog-post>
</div>
    
<script>
    Vue.component('blog-post',{
        //为组件注册一些 prop 属性
        props : ['title','author','content'],
        template : `
            <div id="main">
                <h1>{{ title }}</h1>
                <span>{{ author }}</span>
                <p>{{ content }}</p>
            </div>
        `
    });

    const app = new Vue({
       el : '#app'
    });
</script>
```

v-bind 绑定值传值：

> 组件标签也可以被视为一个 HTML 元素，可以使用 `v-`  语法来调用一些操作：

可以通过 `v-bind` 来动态传递 prop 数据：

```html
	<div id="app">
        <!--将相关数据传递给 prop 属性，会在调用 prop 属性的对应位置上输出-->
        <blog-post
            v-for="blog in blogs"
            v-bind:key="blog.id"
            v-bind:title="blog.title"
            v-bind:author="blog.author"
            v-bind:content="blog.content"
        ></blog-post>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script>
        Vue.component('blog-post',{
            //为组件注册一些 prop 属性
            props : ['title','author','content'],
            template : `
                <div id="main">
                    <h1>{{ title }}</h1>
                    <span>{{ author }}</span>
                    <p>{{ content }}</p>
                </div>
            `
        });

        const app = new Vue({
            el : '#app',
            data : {
                blogs : [
                    { id : 1,title : '[干货]手把手教你写一个安卓app', author : 'Vax_Loves_1314',
                        content : '最近有很多小伙伴在后台留言：......' },]
            }
        });
    </script>
```

##### 单向数据流

由父组件传递给子组件的 `props` 数据之间会形成一个**单向下行绑定**：**父级的 prop 的更新会自动流向到子组件中，但是反过来则不行**。这样会防止子组件意外变更父组件的数据状态，从而导致应用组件的数据流向有歧义。

> 通俗的说：父组件可以直接修改子组件的 prop，但子组件不可以直接修改父组件的 prop，必须通过自定义事件 `$on/$emit` 实现。

当每次父组件发生变更时，子组件所有的 prop 都会被刷新为最新的值，这意味着不应该在一个子组件内部改变 prop，否则 Vue 会报出控制台警告。

###### 不可以修改栈，只可以修改堆

------

由于父组件传递给子组件的 `props` 数据是单向数据流，所谓的**单向数据流即是A 将 A.name 变量在栈上的引用传递给 B 接收**， 由此 B 便可以访问到 A.name ，但**单向数据流不可以修改栈里的数据，只可以修改堆里的数据**。

所以，如果父组件传递给子组件的 `props` 数据是**基本类型数据**【String、Number、Boolean...】，则子组件修改 `props` 数据**会报错**，但如果是 **`object` 对象中的某个属性则不会报错**。因为**基本数据类型是存储在栈上的，而对象的属性是存储在堆上的**。

如下图：

> Father.vue：
>
> ```vue
> <son @textChange="handle" :count="count" :obj="obj"></son>
> 
> <script>
>   export default {
>     data() {
>       return {
>         count: 2,
>         obj: { name: 'Switch', age: 12 }
>       }
>     },
>   }
> </script>
> ```
>
> Son.vue：
>
> ```vue
> <template>
>   <div>
>     <!--报错：Avoid mutating a prop directly since the value will be overwritten whenever the parent component re-renders. Instead, use a data or computed property based on the prop's value. Prop being mutated: "count"-->
>     <!--基本数据类型-->
>     <button @click="count = 1">changeProp</button>
>     <button @click="obj = 'Jack'">changeObj</button>
> 
>     <!-- 对象引用类型 -->
>     {{obj}}
>     <button @click="obj.name = 'Jack'">changeObj</button>
>   </div>
> </template>
> 
> <script>
>   export default {
>     props: ['count', 'obj']
>   }
> </script>
> ```
>
> 原理如图：
> ![](media/单向数据流的修改底层.png)

##### $props

作用：访问组件实例中定义的 `props` 选项的成员内容。

```vue
<script>
export default {
  props: {
    student: {
      type: String,
      required: true,
      default: 'Jack',
      validator: (name) => ['Jack', 'Switch'].includes(name)
    }
  },
  created() {
    console.log(this.$props) // Proxy {student: 'Jack'}
  }
}
</script>
```

####  $root/\$parent / $children

Vue 提供了 `$parent` 和 `$children` 两个数据来获取对应的**父组件对象**和**子组件列表**。

##### $root

作用：获取**根组件实例**，访问根组件实例的属性、方法、自定义事件等等。

```javascript
this.$root > // VueComponent{...}
```

##### \$parent

作用：用于获取**父组件实例**，可访问父组件的属性、方法、自定义事件等。

```javascript
this.$parent > // VueComponent{_uid: 2....}
```

> 可以通过 `this.$parent.xx` 来获取并操作父组件的数据。
>
> ```javascript
> console.log(this.$parent.text = 'dwdwdw');
> ```

##### \$children

作用：获取**子组件对象列表**，可访问某个子组件的属性、方法、自定义事件等。

```javascript
this.$children > // [VueComponent,...]
```

> 可以通过遍历子组件对象来获取到子组件的属性相关数据来进行操作，它**会同步更新到子组件的数据**。
>
> ```javascript
>  console.log(this.$children[0].num);
> ```

#### parent 建立父子关系

`new Vue()` 构造器提供了 `parent` 选项，用于两个 `vm` 实例之间建立父子关系，定义于子实例选项中。

```javascript
// 通过 parent 选项为两个 vm 实例建立父子关系
const faVm = new Vue({ name: 'father' })

const childVm = new Vue({
  name: 'child',
  parent: faVm, // 将 childVm 的 $parent 指向 faVm，建立父子关系。
  created(){
    console.log(this.$parent.$options.name) // father
  }
})

// 同时会将 childVm 实例推入到 faVm 的 $children 子组件实例数组中
console.log(faVm.$children[0].$options.name) // child
```

- **`parent` 会将 childVm 的 $parent 指向 faVm，建立父子关系的组件实例引用，同时会将 childVm 实例推入到 faVm 的 $children 子组件实例数组中**

#### v-on 组件自定义事件 (子 > 父)

**父组件在子组件上 `@[事件名]="callback"` 定义一个事件，由子组件通过 `this.$emit('事件名', value)`  来调用父组件的事件函数**。

主要用于 ==**子组件 > 父组件 传递数据**==。

```vue
<button [@事件名 || v-on:事件名]="[回调函数]"></button>
```

如：

```vue
<!-- 父组件 -->
<son @textChange="textChange"></son>

<script>
export default {
    methods: {
        // 在父组件中定义监听事件，当子组件通过 this.$emit('changeTitle') 触发事件时，由父组件监听到事件并调用 changeTitleHandle 方法
        textChange(val){
            //val: 接收的数据
        }
    }
}
</script>
```

```vue
<!-- 子组件 -->
<script>
export default {
    created(){
      this.$emit('textChange', value)  
    }
}
</script>
```

### 当前组件内通信

#### $on()/$emit() 发布订阅模式

在 Vue 中，每个 Vue 实例都通过 JS 提供的 Event 类创建了自己的事件系统，它提供了`$on` 和 `$emit` **在同一个实例内部**工作。

作用：**用于当前组件内部进行 emit发布 / on订阅事件操作。**

##### $on() 订阅事件

使用 `script` 脚本代码执行过程中进行定义，用于动态接收某些数据的组件内部。

```javascript
this.$on('事件名',/*<回调函数>*/);
```

> 注意点：
>
> - **只能由定义了 `$on()` 的组件本身来执行 `$emit()` 传递数据给自身**。 
> - **事件回调函数可以是 `()=>` 或 `methods` 定义的 具名函数。**

###### _events 事件数组

作用：**查看当前组件中已注册的订阅事件列表。**

注意：**`_events` 对象只会存储由 `$on` 定义的事件，通过 `v-on/@` 绑定在组件上的事件不会存储。**

```javascript
this._events // {show: Array(1)} 一个 show 事件名维护一个事件数组，该数组中包含多个订阅函数
```

##### $emit() 发布事件

可采用 `$emit()` 方法来触发当前组件内通过 `$on('event')`注册的事件并发送数据给 `$on` 的事件处理函数。

```javascript
this.$emit('事件名',/*<发送的数据>*/);
```

如：

```javascript
this.$emit('textChange',this.count)
```

> 子组件：触发 `textChange` 事件，并传递 `this.count` 数据给 父组件的  `show` 回调函数接收处理。

- 调试方式：

可以在 `vue-tools` 中的 `Events` 中查看事件的触发记录。Vue 规定事件传递的数据主要有如下部分组成：

```java
component: <触发事件的组件>
event: <触发的事件名>
params: <传递的数据>
```

##### $off() 移除事件

```javascript
this.$off('<事件名>');
```

##### $once() 单次订阅

作用：**监听一个自定义事件，但是只触发一次。一旦触发之后，监听器就会被移除。**

```javascript
this.$once('name', () => {})
```

##### 示例

> ```vue
> <template>
>   <div class="app"></div>
> </template>
> 
> <script>
> export default {
>   name: "App",
>   data() {
>     return {
>       visible: false,
>     };
>   },
>   mounted() {
>     // 订阅事件
>     this.$on("show", (value) => {
>       console.log(value);
>       this.visible = value;
>     });
>     
> 	// 单次订阅
>     this.$once("hide", () => {
>         this.visible = false
>     })
> 
>     console.log(this._events);
>   },
>   methods: {
>     changeTitleHandle(title) {
> 	  this.$emit("show", true); // 发布事件并传入参数
>     },
>   },
>   beforeDestory() {
>     // 取消订阅事件
>     this.$off('show')
>     this.$off('hide')
>   }
> };
> </script>
> ```

### 兄弟组件通信

Vue 中组件之间的数据传递最常见的就是父子组件之间的传递。

父传子通过 `props` 向下传递数据给子组件；子传父子组件通过 `$emit()` 发送事件，并携带数据给父组件。但当兄弟组件或多层嵌套组件要通信时，就需要用到 ==**事件总线 EventBus**== 的概念。

#### EventBus

##### 概念

EventBus 又称事件总线，**设置一个全局的 Vue 实例，便可以在任何组件内调用 Vue 实例中的 `$on/$emit/$off/$once` 方法来完成事件通信**。

注意：**因为所有组件用的都是同一个全局 Vue 实例，所以任何组件都能互相访问到 `$on/$emit` ，不会有限制。**

##### 初始化

EventBus 的初始化有两种方式：

###### 方式一

> 新建一个 `eventBus.js` 文件，里面定义如下内容：

```javascript
import Vue from 'vue'
//因为是全局的一个'仓库'，所以初始化要在全局初始化
const EventBus = new Vue();

export default EventBus;
```

###### 方式二 

> 【推荐】，直接在 `main.js` 中定义一个全局的 EventBus 属性。

```javascript
//在已经创建好的Vue实例原型中创建一个EventBus
Vue.prototype.$EventBus = new Vue()   
```

##### 示例

> eventBus.js：
>
> ```javascript
> import Vue from 'vue';
> export default new Vue();
> ```
>
> A.vue
>
> ```vue
> <template>
>   <button @click="sendData">send</button>
> </template>
> 
> <script>
>   import bus from './eventBus';
>   export default {
>     data() {
>       return {
>         data: {
>           name: 'Huang KaiJun'
>         }
>       }
>     },
>     methods: {
>       sendData() {
>         //发送数据
>         // bus.$emit('shared', this.data);
> 
>         this.$EventBus.$emit('shared', this.data);
>       }
>     }
>   }
> </script>
> ```
>
> B.vue
>
> ```vue
> <template>
>   <div v-if="data">
>     {{data.name}}
>   </div>
> </template>
> 
> <script>
>   import bus from './eventBus';
>   export default {
>     data() {
>       return {
>         data: null
>       }
>     },
>     created() {
>       this.receive();
>     },
>     methods: {
>       receive() {
>         //接收数据
>         // bus.$on('shared', (publisher) => {
>         //   this.data = publisher;
>         // });
> 
>         this.$EventBus.$on('shared', (publisher) => {
>           this.data = publisher;
>         });
>       },
>     }
>   }
> </script>
> ```

### 祖孙组件通信 Provide / Inject

在项目当中，若一个深层次嵌套的子组件想要获取到顶层父组件的 data 数据时，虽然可以通过不停的 `.$parent.$parent` 来实现，但是这样会造成代码逻辑混乱且不容易阅读。Vue 提供了 `Provide / Inject` 语法来解决此问题。

注意：**组件路由与 `provide/inject` 的执行顺序为：`provide -> inject -> $route 路由渲染`**。【**先加载数据，再加载路由**】

provide 与 inject 是成对出现的，其中：

- `provide` 表示要**注入给下级组件的数据集**。

- `inject` 表示**接收上级注入的数据集**。

> **理解：在父组件中通过 `provide`来注入变量到当前组件树，子组件中通过`inject`来接受组件树内的变量**

![](media/provide-inject.png)

#### provide 传递数据

父组件想要传递数据，可以有两种语法：

##### provide 对象

特点：**只能传递静态数据，无法访问当前 `this` 组件实例**，**子组件无法感知数据更新**

> 如果 `provide` 传递的是一个**基本变量（字符串、数字...）**，子组件注入后得到的是它的一个**副本**，当父组件对其进行改动时，子组件是**无法识别到响应**的。
>
> > 这是因为在 Vue 中的执行顺序为：**`data -> provide -> created -> mounted`** ，所以当 mounted 中改变 provide 的值时，子组件是无法及时感知的。

```js
provide: {
	name: 'Jack',
    // home: this.home // 不可行，无法访问到 this
}
```

##### provide() 函数

特点：**可以传递任何数据，可以访问到当前 `this` 组件实例，子组件可以感知到数据更新**

> 如果 `provide` 传递的是一个**响应式数据**，子组件则接收到该响应式数据的**引用**，当**值发生变化**时，**Vue 的响应式系统会自动更新所有注入该数据的子组件视图**。

```js
provide() {
    return {
        name: this.name
    }
}
```

#### inject 注入数据

作用：**在子组件中注入父组件通过 `provide` 传递的数据。**

```js
export default {
	inject: ['name'] // 要注入的 provide 数据 
}
```

## 组件透传

组件之间的事件通信主要有 9 种：

- **事件总线 EventBus** 
- **Vuex**
- **`props` 父 -> 子数据通信【单向】**
- **$on/$emit 当前组件内**
- **`@[event]/$emit` 子 -> 父事件通信【单向】**
- **`$parent/$childrens/$root`：父 <--> 子数据通信【双向】**
- **`provide/inject`：多层组件的数据通信【单向】**
- **`$refs`：父 -> 子组件通信【单向】**
- **`$attrs/$listener`：多层组件的事件通信【单向】**

### $attrs 属性集

概念：每个 Vue 实例的 `$attrs` 属性中**包含了父组件传递给子组件，且没有被子组件声明为 `props` 的所有 attribute ( class 和 style 属性除外)**。 

简单理解：**父组件传下来一堆属性，子组件没有被 `props` 接受的那些，都会自动收集到 `$attrs` 里**。

> 父组件：
>
> ```vue
> <template>
>   <div>
>     <m-input type="text" placeholder="请输入密码"></m-input>
>   </div>
> </template>
> ```
>
> 子组件：
>
> ```vue
> <template>
> 	<div class="input-container">
>         <input />
>     </div>
> </template>
> 
> <script>
> export default {
>     props: ['value'],
>     created(){
>         console.log(this.$attrs)
>         // { "type": "text", "placeholder": "请输入密码" } 父组件传入的非 props 的属性
>     }
> }
> </script>
> ```

#### v-bind="$attrs" 属性透传

作用：默认情况下，**`$attrs` 只会传递一层**，而**通过为孙子组件绑定 `v-bind="attrs"` 的语法，可以将 `$attrs` 中的属性集继续透传给它的子组件**。

> 父组件：
>
> ```vue
> <template>
> 	<son name="Jack" age="18" type="person"></son>
> </template>
> ```
>
> 子组件：
>
> ```vue
> <template>
>     <!-- 关键：通过 v-bind="$attrs" 和 v-on="$listeners" 透传 -->
>     <PassInput v-bind="$attrs" v-on="$listeners" />
> </template>
> 
> <script>
> export default {
>  props: {
>      type: String
>  },
>  created(){
>      console.log(this.type) // person
>      console.log(this.$attrs) // { name: 'Jack',age: 18 }
>  }
> }
> </script>
> ```
>
> 孙子组件：
>
> ```vue
> <script>
> export default {
>  created(){
>      console.log(this.$attrs) 
>      // { name: 'Jack',age: 18 }，若没有 `v-bind:="attrs"`，则该组件不会接收到这些数据
>  }
> }
> </script>
> ```

#### inheritAttrs 控制 $attrs 属性渲染位置

描述：默认情况下，子组件会将**没有被 props 声明接受的属性作为普通 HTML 属性渲染到根元素身上**，而通过为子组件设置 **`inheritAttrs: false`** 选项，则**可以自由给子组件的任意标签接收 `$attrs`并绑定**。

> 目的是为了**防止多余属性渲染到根元素上，让相关的属性合理绑定到指定的子组件元素身上，避免属性冲突**。

作用：

- **`true`： `$attrs` 属性默认绑定到子组件根元素身上。**

> 父组件：
>
> ```vue
> <template>
> <div>
> <m-input type="text" placeholder="请输入密码"></m-input>
> </div>
> </template>
> ```
>
> 子组件：
>
> ```vue
> <template>
> 	<div class="input-container">
> <input />
> </div>
> </template>
> ```
>
> ![](media/inheritAttrs1.png)

- **`false`：`$attrs`  属性可自由绑定到任意元素身上。**

```vue
<template>
  <div class="input-container">
    <input v-bind="$attrs" :value="value" @input="$emit('input')" />
  </div>
</template>

<script>
export default {
  props: ['value'],
  inheritAttrs: false
}
</script>
```

![](media/inheritAttrs2.png)

### $listeners 事件集

在 Vue2 中， `$attrs` 和 `$listener` 通常配合使用，两者配合使用可以实现完整的透传机制。

作用：**`$listeners` 是一个对象，包含了父组件传递给子组件的所有事件监听器（通过 `@/v-on` 绑定的那些事件）。**

> 原因：**由于 `$attrs` 只包含属性，不包含事件，若子组件想透传事件给下一个孙子组件，必须手动处理 `$listener` 。**

> 注意点：**若父组件为事件添加了 `.native` 修饰符，则该 `.native` 事件会直接绑定到子组件的根元素上，不会进入 `$listener` **。

父组件：

```vue
<template>
  <MiddleLayer
    @blur.native="handleNativeBlur" <!-- native 事件 -->
    @click="handleClick"     <!-- 原生事件 -->
    @custom-event="handleCustom"  <!-- 自定义事件 -->
  />
</template>
```

子组件：

> 在子组件内，可**通过 `$emit()` 调用父组件传递的事件回调**。

```vue
<template></template>

<script>
export default {
  name: "ChildComponent",
  created() {
    console.log("Child: ", this.$listeners); // 由父组件传递下来的事件监听器
    /**
		{click: ƒ, custom-event: ƒ}
	*/
	// 子组件可以通过 $emit 调用父组件的事件回调
	this.$emit('custom-event','hello world')
  },
};
</script>
```

#### v-on="$listeners" 事件透传

作用：通过**为子组件绑定 `v-on="$listeners"` 会将 `$listeners` 中的所有事件继续向下传递给更深层的子组件**。通常配合 `v-bind="$attrs"` 使用。

子组件：

```vue
<template>
  <div>
    <!-- 关键点：通过 v-on="$listeners" 把所有事件透传给 GrandSon 子组件 -->
    <GrandSon v-bind="$attrs" v-on="$listeners"></GrandSon>
  </div>
</template>

<script>
export default {
  name: "ChildComponent",
  created() {
    console.log("Child: ", this.$listeners); // 由父组件传递下来的事件监听器
    /**
		{click: ƒ, custom-event: ƒ}
	*/
	// 子组件可以通过 $emit 调用父组件的事件回调
	this.$emit('custom-event','hello world')
  },
};
</script>
```

孙子组件：

```vue
<script>
export default {
  name: "GrandSon",
  data() {
    return {};
  },
  created() {
    console.log("GrandSon:", this.$listeners);
    /** {click: ƒ, custom-event: ƒ} */

    // 子组件可以通过 $emit 调用父组件的事件回调
	this.$emit('custom-event','hello world')
  },
};
</script>
```

### 核心概念图解

```
父组件 (GrandParent)
    │
    ├─ 传递 :placeholder="xxx"
    ├─ 传递 :clearable="true"
    ├─ 传递 :defaultVal="value"
    └─ 传递 @change="handler"
    │
    ▼
子组件 (Parent) ← 只声明了 props: ['defaultVal']
    │
    ├─ $attrs = { placeholder: 'xxx', clearable: true }  ← 没被props接收的在这里
    ├─ $listeners = { change: handler }                   ← 事件监听器在这里
    │
    └─ 通过 v-bind="$attrs" 和 v-on="$listeners" 继续向下传递
        │
        ▼
      孙组件 (Child)  ← 可以直接使用这些属性和事件
```

![](media/$attrs-$listener 实现多层组件的事件通信.png)

## ref 组件引用 

### ref

作用：它用来指向并引用页面上的**一个子组件实例或DOM元素**。辅助开发者在不依赖 jQuery 的情况下，获取 DOM 元素或组件的引用。

注：==被 **ref** 标注的 DOM 元素/组件 会被绑定到父组件的 **$refs**   对象上，并通过父组件来访问子组件的实例对象==。

语法：

```vue
<button ref="<引用名>"></button> <!--引用 DOM 元素-->

<count-main ref="componentCount"></count-main> <!--引用子组件-->
```

> ref 为元素标注了一个属性名，并存储到内存中作为一个 button 元素的指向，同时 `$refs` 列表会在尾部添加一个 `ref` 的指向。

### $refs

描述：每个 Vue 的组件实例上，都包含一个 `$refs`  对象，里面存储着 **`ref`  属性引用指向的子组件实例对象组成的一个组件引用列表**，默认是一个 `{}` 空对象。

```javascript
this.$refs.xxx; //获取某个 DOM 元素/组件的引用

this.$refs.componentCount.xxx(); //访问 componentCount 组件的属性/方法
```

示例：

```vue
<template>
	<div>
        <form ref="loginForm"></form>
        <button @click="reset">reset</button>
    </div>
</template>

<script>
export default {
    data (){},
    methods : {
        reset(){
            console.log(this.$refs.loginForm);
        }
    }
}
</script>
```

![](media/$refs 组件引用.png)

### 为什么这么设计？

> 在 Vue 中，每个组件都看做是一个对象，通过对象互相包含的关系来完成组件之间的关联。
>
> 而 Vue 的特点之一就是将 DOM 元素也渲染成了对象【包括第三方库给的标签和 HTML 原生标签都会是一个组件对象】，就会有自己的属性和方法可以调用。完全实现了**一切皆对象**的形式来编码。

### 组件传值

> 其实 `ref` 这样的设计，也可以实现组件之间的传值，通常可以用于**兄弟组件、父传子组件**之间进行数据通信。但**不可以子传父组件，因为组件的 `$refs` 并不能访问到父组件**。

```javascript
this.$refs.xxx.yyy; //访问组件的属性
this.$refs.[$parent|$children]?.xxx(); //访问组件的方法
```

## 动态组件

### 概念

Vue 的动态组件是指 **动态切换多个组件之间的显示与隐藏**。常用于根据变量值来切换显示不同业务场景的组件页面。

### \<component>

Vue 的内置提供了一个 **`<component>`** 标签表示组件的**占位符**，表示为要动态渲染的组件提前占据一定的空间位置，且该组件可以是一个 `.vue` 单文件组件 或 原生 HTML 标签。

```vue
<div>
    <!--组件内容的占位符-->
    <component></component>
    <!---xxx-->
</div>
```

#### is 指向

由于被渲染的组件是不确定的，所以要通过 `is` 属性来动态指向要渲染的组件， `is` 的属性值是组件名称。

> 一般是通过 data 声明一个变量来接收组件的名称，用 `:is` 动态绑定这个变量到 `<component>` 组件中来动态切换组件。

##### 语法

```vue
<component :is="<componentName>"></component>
```

注意：**切换的组件会被销毁且重新创建，其保存的所有内容都会被清除**。

###### 组件名称

注：`componentName` 可以是：

- 已全局/局部注册的**组件名称**

  > 注意：**要切换的组件名取决于 `components` 注册的组件别名，会自动忽略首字母大小写和 kebab-case 写法**

  ```vue
  <component :is="component"></component>
  
  <script>
    import E from './E.vue';
    import R from './R.vue';
  
    export default {
      data() {
        return {
          component: 'i-e', //要切换的组件名
        }
      },
      components: {
        'i-e': E,
        R
      },
    }
  </script>
  ```

###### options 组件选项

- 一个组件的 **options 选项对象**

  - ```vue
    <component :is="templateComponent"></component>
    
    <script>
     export default {
        data() {
          return {
            templateComponent: { // 组件 options 选项
              template: `<div>Template</div>`,
              data() {
                return {
                  name: 'Generator',
                }
              },
              activated() { //进入 keep-alive 组件时触发
                console.log(this.name);
              }
            }
          }
        }
      }
    </script>
    ```

#### 为什么不用 v-if ?

**Vue 中的 `v-if` 通过判断变量的条件也能达到动态切换组件显示隐藏的效果，而且也与 `<component>` 一样的效果**。无论是重新创建直至销毁组件以及钩子函数的执行情况两者都是一致的。只是因为采用`v-if` 来实现动态组件，在 `可读性` 与 `可维护性` 方面都不好，甚至会让代码变得越来越复杂，所以便出现了 `<component>` 来代替这一个业务功能的实现。

换句话说， **==\<component> 是 v-if  在动态控制组件显示隐藏功能的语法糖==，即简写形式**。

> `component` 是 `v-if` 的最优替代方案。

如下所示：

```vue
<div>
    <!-- component 实现 【只需写一行，只判断 curCom 一个变量的值即可】-->
    <component :is="curCom"></component>
    
    <!-- v-if 实现 【有几个就写几行】-->
    <com-a v-if="curCom == 'comA'"></com-a>
    <com-b v-if="curCom == 'comB'"></com-b>
    <com-c v-if="curCom == 'comC'"></com-c>
    <com-d v-else></com-d>
</div>
```

由以上代码可以看出，`v-if` 实现当有多个动态组件时，在代码的可读性和可维护性上会很差，所以采用 `component` 更为高效。

### \<keep-alive>

由于 `<component>` 在动态切换组件的时候，组件会被重复创建与销毁，对应的数据状态会被重置。

当我们想要保持某个组件的数据状态时，可以**使用 Vue 提供的 `<keep-alive>` 内置标签来对指定的组件实例进行缓存**。被缓存组件的数据状态会被临时保存到内存中，等到下次激活时可继续上一步的操作。

> 概念：**对于不显示的组件不是去销毁它，而是使它处理为待激活的状态，当需要显示时再去激活**。

注意：**`<keep-alive> `只能包裹一个单节点，后面的内容不显示；若想要包裹多个节点，需通过 `v-if/v-else` 条件判断**。

#### 语法

> 将要被缓存的组件使用 `<keep-alive>` 包裹：

```vue
<keep-alive>
	<component :is="curComponent"></component>
	<!--此处的组件实例会被缓存，而非销毁 -->
    <main><!-- 这一块内容不会被渲染 --></main>
</keep-alive>
```

#### 生命周期

`<keep-alive>` 插件提供了两个生命周期的钩子函数，对应不同的组件状态：

##### activated

作用：当组件实例进入 **`active` 激活**状态时，会触发 `actived` 钩子函数。

- **当组件切换显示的时候才进入  ==acitve 【激活】== 状态。**

##### deactivated

作用：当组件实例进入 **`inactive` 待激活**状态时，会触发 `deactived` 钩子函数。

- **被切换隐藏的组件并不会被销毁，而是进入到 ==inactive 【未激活】==  状态，数据被缓存，对应的 HTML 元素内容被替换。**

> ![](media/component 动态组件的状态.png)

#### 示例

> Index.vue
>
> ```vue
> <template>
>   <div>
>     <!-- 
>       当 component 需要频繁切换某个组件显示/隐藏时，若想要缓存隐藏组件的状态，可通过 keep-alive 包裹
>       keep-alive 包裹的组件，在切换时不会销毁，而是缓存起来，同时，keep-alive 也给缓存组件提供了两个钩子函数：
>       activated：组件被激活时调用
>       deactivated：组件被隐藏时调用
>     -->
>     <keep-alive>
>       <component :is="componentId"></component>
>     </keep-alive>
>     <button @click="changeComponent">切换组件</button>
>   </div>
> </template>
> 
> <script>
> import Vue from "vue";
> 
> Vue.component("ACom", {
>   template: `<div>我是A组件</div>`,
>   activated() {
>     console.log("A组件被激活了");
>   },
>   deactivated() {
>     console.log("A组件被隐藏了");
>   },
> });
> 
> Vue.component("BCom", {
>   template: `<div>我是B组件</div>`,
>   activated() {
>     console.log("B组件被激活了");
>   },
>   deactivated() {
>     console.log("B组件被隐藏了");
>   },
> });
> 
> Vue.component("CCom", {
>   template: `<div>我是C组件</div>`,
>   activated() {
>     console.log("C组件被激活了");
>   },
>   deactivated() {
>     console.log("C组件被隐藏了");
>   },
> });
> 
> export default {
>   name: "UseKeepAlive",
>   data() {
>     return {
>       componentId: "ACom",
>     };
>   },
>   methods: {
>     changeComponent() {
>       this.componentId = this.componentId === "ACom" ? "BCom" : "ACom";
>     },
>   },
> };
> </script>
> 
> <style lang=""></style>
> ```
>

当组件被 `<keep-alive>` 包裹时，只会执行第一次创建的 `created()` 和 `activated()` 钩子函数，后续切换状态时，相应的执行 `activated` 和 `deactivated`钩子。除非手动执行 `$destory()` 或离开当前页面，否则永远都不会销毁组件。

```vue
<template>
  <div>
    C
  </div>
</template>

<script>
  export default {
    created() {  // 第一次执行
      console.log('C 组件被创建');
    },
    activated() { //第一次执行，激活、激活、激活...
      console.log('C 组件被激活');
    },
    deactivated() { // 待激活、待激活、待激活...
      console.log('C 组件进入待激活');
    },
    beforeDestroy() { // 永远不会执行
      console.log('C 组件被销毁');
    },
  }
</script>
```

#### 条件缓存

`<keep-alive>` 提供了 `include` 和 `exclude` 属性允许**对组件进行过滤从而有条件地缓存**。在使用上，**二者选其一，不可同时存在**。

- 匹配规则：

**`<keep-alive>` 首先检查组件自身的 `name` 选项，若 `name` 不可用，则匹配它在 `components` 上的局部注册名称**。

注：**匿名组件不会被匹配**。

> - 匿名组件：**没有 `name` 选项的未命名组件，会显示为 `<Anonymous Component>`**。

##### include

取值：String | RegExp | Array

作用：**只对 `include`  匹配的组件进行缓存**。

```vue
<!-- String 逗号分隔字符串 -->
<keep-alive include="comA,comB">
	 <component :is="view"></component>
</keep-alive>

<!-- RegExp 正则表达式 (使用 `v-bind`) -->
<keep-alive :include="/comA|comB/">
	 <component :is="view"></component>
</keep-alive>

<!-- Array 数组 (使用 `v-bind`) -->
<keep-alive :include="['comA','comB']">
	 <component :is="view"></component>
</keep-alive>
```

##### exclude

取值：String | RegExp | Array 【组件名称 name 】

作用：**不会对 `exclude`  匹配的组件进行缓存**。 

> `exclude` 指向的组件的数据状态会被重复创建和销毁。

```vue
<!-- String 逗号分隔字符串 -->
<keep-alive exclude="comA,comB">
	 <component :is="view"></component>
</keep-alive>

<!-- RegExp 正则表达式 (使用 `v-bind`) -->
<keep-alive :exclude="/comA|comB/">
	 <component :is="view"></component>
</keep-alive>

<!-- Array 数组 (使用 `v-bind`) -->
<keep-alive :exclude="['comA','comB']">
	 <component :is="view"></component>
</keep-alive>
```

##### max

作用：限制最大缓存组件实例的个数。一旦达到了 `max` 个数，则在新实例创建之前，将已缓存组件中待激活状态最久的实例销毁掉。

```vue
<keep-alive :max="10">
  <component :is="view"></component>
</keep-alive>
```

#### 注意点

描述：和 `<transition>` 相似，`<keep-alive>` 是一个抽象组件：它自身不会渲染一个 DOM 元素，也不会出现在组件的父组件链中。

##### 与 `v-for` 一起使用时

注意：`<keep-alive>` 仅对**只有一个直属子组件** 的情况下生效。

- 当 `<keep-alive>` 下使用 **`v-for`** 循环了多个组件时，则永远**只会显示第一个组件**。

> 在 2.2.0 及其更高版本中，`activated` 和 `deactivated` 将会在 `<keep-alive>` 树内的所有嵌套组件中触发。

```vue
<template>
  <div>
    <keep-alive>
      <!-- 当 keep-alive 中包含了 v-for 循环组件时，只会对第一个直属组件生效，其他的并不会被 keep-alive 标签缓存 -->
      <div v-for="item in list" :key="item">
        {{item}}
      </div>
    </keep-alive>
  </div>
</template>
```

### 注册组件别名和 name 的区别

#### name 选项的作用

- `<keep-alive>` 默认以组件的 name 选项作为名称进行 `includes`  和 `exlude` 的匹配过滤。若未设定，则以 `components` 局部注册的别名替代。

- 递归组件的应用：一个组件要用自己的时候，可以通过自己的名字来使用自己。

  ```vue
  <div>
      <div class="item" v-for="(item, index) in list" :key="index">
        <div class="item-title border-bottom">
          <span class="item-title-icon"></span>
          {{ item.title }}
          <!-- 当数据中有children属性时，说明他是一个多级菜单，对组件本身进行循环递归 -->
          <div v-if="item.children" class="item-children">
            <!-- 组件调用自己的 name 来渲染 -->
            <detail-list :list="item.children"></detail-list>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    name: 'DetailList',
    props: {
      list: Array
    }
  }
  </script>
  ```

- vue-tools 工具：vue-devtools 调试工具里显示的组件名称是由 Vue 中组件的 `name` 决定的

#### 组件别名的作用

当声明的组件没有定义 `name` 选项时，则以 `components` 局部注册时的名称为组件的名称进行一系列的操作。如：

-  `<keep-alive>` 识别并缓存
- vue-tools 工具调试：若组件没有 name，则以 `components` 局部注册的别名替代。
- 为了**能在 `<template>` 页面中以标签形式进行应用**。

## slot 插槽

### 概念

插槽（Slot）是 Vue 为**组件的封装者**提供的能力。允许开发者在封装组件的时候，把**不确定的、希望由使用者指定的部分**定义为插槽。

它是一块由外部来决定展示什么内容的部分区域，就像一个杯子的模型已经固定，但杯子里面装什么由用户决定。即 ==**插槽 == 占位符**==。

而 Vue 便是提供了 **`<slot>`** 内置标签来为 `.vue` 组件内部定义一个**待填充**的插槽部分。

### 语法

```vue
<slot></slot>
```

描述：**定义在 `<template>`  模板内，作为一个区域占位符接收外部传入的内容并分发给组件内部替换展示在页面上。**

> `<slot>` 是一个抽象组件，本身是一个占位符并不具备 HTML 标签的功能，但是它会将接收到的 DOM 结构替换并渲染到页面上。

示例：

> 外部：
>
> ```vue
> <navigation-link url="/profile">
>   Your Profile
> </navigation-link>
> ```
>
> navigation.vue：
>
> ```vue
> <a v-bind:href="url" class="nav-link">
>   <slot></slot>
> </a>
> ```
>
> 当组件渲染的时候，`<slot></slot>` 将会被替换为“Your Profile”。插槽内可以包含任何模板代码甚至是其它的组件。

#### 默认值

Vue 的 `<slot>` 提供了默认值的操作，即**当没有给 `<slot>` 传入自定义内容的时候，可以采用`<slot> `的默认值进行渲染** 。

而如果外部传入了自定义内容，则默认值会被**替换**为外部传入的自定义内容。

```vue
<template>
  <div>
    <slot>I am a child of my father</slot>
  </div>
</template>
```

> 当没有向 `<slot>` 传入内容时，则默认渲染 `I am a child of my father` 。

### 具名插槽

业务场景：当一个组件中需要定义多个 `<slot>` 插槽区块时，为了在外部传入内容时便于区分。Vue 为 `<slot>` 提供了==**name**==属性，表示一个 `<slot>` **插槽的唯一标识**，而在外部则可以通过 ==**v-slot**== 指令来匹配传入的插槽区块。

#### name

作用：`<slot>`插槽的**唯一名称**。用来定义额外的 `<slot>` 插槽。

```vue
<slot name="<Name>"></slot>
```

##### 匿名插槽

描述：**不带 `name` 的 `<slot>` 默认值为 `default`**，称为 **匿名插槽**。

```vue
<slot name="default"></slot>

<!--等同于-->
<slot></slot>
```

#### v-slot

作用：在向 `<slot name="xxx">` 具名插槽提供内容时，外部**需定义一个 `<tempalte>` 模板和 `v-slot` 指令并传入具名插槽的 `name` 值作为匹配条件**，`<template> ` 内包裹着要提供的节点内容。

##### 语法

```vue
<template v-slot:top>
	<!--渲染到 name="top" 的 <slot> 中-->
</template>

<template v-slot:default>
	<!--渲染到不带 name 的 <slot> 中-->
</template>
```

> 在 `<template>` 元素中的所有内容都将会被传入相应的插槽。
>
> 注：任何没有被包裹在带有 `v-slot` 的 `<template>` 中的内容都会被视为默认插槽的内容。

注意： **`v-slot` 只能添加在 `<template>` 上**。

##### # 简写形式

**`v-slot:` 可以简写成 `#`** ，作用是一样的。

```vue
<template #top>
	<!--渲染到 name="top" 的 <slot> 中-->
</template>

<template #default>
	<!--渲染到不带 name 的 <slot> 中-->
</template>
```

#### slot 属性 [v2.6 之前]

在 Vue @2.6 之前，插槽是使用 **`slot="xx"`** 的语法来传值，直到 Vue @2.6 之后，才让 **`v-slot` 取代了 `slot`** 指令。

```vue
<template slot="top">
	<button>
        change
    </button>
</template>

<button slot="top"> change </button>
```

### $slots 属性

Vue 实例对象提供了 `$slots` 属性，**存放了当前组件被插入的插槽组件实例，分为默认插槽与具名插槽。**

- **`this.$slots.default`：访问默认插槽组件实例，`v-slot:default` 指向，若外部没有传入默认内容，则无 default 属性**
- **`this.$slots.xxx`：访问具名插槽组件实例，`v-slot:xxx` 指向。**
- **`this.$slots[':xxx']` ：具名插槽组件实例，#:xxx 指向。**

```
<template>
	<SlotDemo>
		<template #header>标题</template>
		<span>默认内容</span>
		<template v-slot:footer></template>
	</SlotDemo>
</template>
```



```vue
<template>
  <div>
    <slot name="header"></slot>
    <slot></slot>
    <slot name="footer"></slot>
  </div>
</template>

<script>
export default {
  mounted() {
    console.log(this.$slots) 
    // { default: VNode{}, :header: Array(1), footer: Array(1) } // 返回当前组件插入的所有插槽组件实例
    console.log(this.$slots.default) // [VNode] 默认插槽指向的组件实例
    console.log(this.$slots[':header'], this.$slots.footer) // [VNode] 具名插槽指向的组件实例
  }
}
</script>
```

### 作用域插槽

#### 编译作用域

需要记住：**父级模板中的所有内容都是在父级作用域中编译的，子模板里的所有内容都是在子作用域中编译的。**

理解：**在哪里写的静态代码，就在哪里创建对应的编译作用域，从而只能访问该作用域范围内的数据成员**。

所以父组件**传入的 `<slot>` 填充内容是定义在父组件模板中，意味着==只能访问到父组件的作用域成员，而无法访问子组件的作用域==**。

示例：

> 父组件：
>
> ```vue
> <template>
>       <div>
>            <child class="child">
>              child 子组件: {{text}} <!--输出的是 father -->
>            </child>
>       </div>
> </template>
> 
> <!-- 父组件 -->
> <script>
> import child from './child.vue';
>    export default {
>      components: {
>        	child
>      },
>      data() {
>            return {
>              text: 'father'
>            }
>   }
> }
> </script>
>
> <!--子组件-->
><script>
> export default {
>   name: 'child',
>      data() {
>            return {
>              text: "children"
>         }
>   },
> }
> </script>
>    ```
>    
>    从以上代码可以看出，父组件和子组件都定义了 `text` 变量，但 `<child>` 中的内容是在父组件中定义的，所以访问的 `text` 变量也只能是父组件作用域中的 `text`，输出 `father`。
>    
>    不过 CSS 的样式却并不会受影响，因为 `<slot>` 接收的是 UI 结构，当渲染的时候会同子组件的 HTML 结构一起合并，从而享受子组件的 `<style>` CSS 样式规则。

#### #[name]="scope" | v-slot="scope" 语法

由于 Vue 中编译作用域的存在，**使得外部的 `<template>` 模板无法访问到子组件区域内的 `data` 数据**，为解决此问题，Vue 提出了作用域插槽的概念。

语法：

- **首先在子组件的 `<slot>` 插槽采用 `v-bind` 绑定要传值的属性。**
- **在父组件的 `<template>` 模板中使用 `#[name]="scope"` 语法糖来接收。此时的 `scope` 是一个包含了子组件变量的对象。**

在具名插槽中使用：

```vue
<template #[name]="scope"> {{scope}} </template>
```

在默认插槽中使用：

```vue
<template #default="scope"> {{scope}} </template>
```

或

```vue
<template v-slot="scope"> {{scope}} </template>
```

##### 示例

```vue
<template>
  <div>
    <child class="child">
      <!-- <template v-slot="scope"> -->
      <template #buff="scope">
        {{ scope }}
        <!-- { "msg": "I am a buff", "age": "18", "height": "180" } -->
      </template>
    </child>
  </div>
</template>
```

 ```vue
<template>
  <div>
    <slot name="buff" :msg="msg" age="18" height="180"></slot>
  </div>
</template>

<script>
  export default {
    name: 'child',
    data() {
      return {
        msg: 'I am a buff'
      }
    },
  }
</script>
 ```

#### slot-scope [v2.6 之前]

 在 Vue @2.6 之前，作用域插槽的 `scope` 变量值接收采用的是 **`slot-scope`** 旧语法糖。作用与 `#[name]="scope"` 一样。如：

```vue
<template slot="buff" slot-scope="scope">
   {{scope}}
   <!-- { "msg": "I am a buff", "age": "18", "height": "180" } -->
</template>
```





# Vue UI 组件库

Vue 生态系统中提供了多个 UI 组件库，其中最常用的是 `mint-ui`  和 `element-ui`  两个 UI 库。

## mint-ui

官网: http://mint-ui.github.io/#!/zh-cn

描述：饿了么开源的基于 Vue 的 **移动端** UI 组件库。

### 基本使用

#### 安装

npm :

```shell
npm install mint-ui -S
```

cdn :

```html
<!-- 引入样式 -->
<link rel="stylesheet" href="https://unpkg.com/mint-ui/lib/style.css">
<!-- 引入组件库 -->
<script src="https://unpkg.com/mint-ui/lib/index.js"></script>
```

#### 实现按需打包

即自定义动态引入 `mint-ui` 里的组件，而不需要全部引入。

- 首先下载 `babel-plugin-component` 插件

```shell
npm install babel-plugin-component -S
```

- 修改 `.babelrc`  配置

```json
"plugins": ["transform-runtime",["component", [
    {
    "libraryName": "mint-ui",
    "style": true
    }
]]]
```

#### 使用组件

`mint-ui`  中组件的使用只分为两步： `引入组件` 、`注册组件` 即可。

- 引入组件：

```javascript
import {Button} from 'mint-ui';
```

- 注册组件：

```javascript
Vue.component(Button.name,Button);
```

- 使用组件：

> 通常 `mint-ui`  中的组件注册后的组件标签都以 `mt-`  为前缀。

```html
<template>
	<mt-button></mt-button>
</template>
```

> `<mt-button>`  就相当于一个 HTML 元素了。

## element-ui

官网: https://element.eleme.cn/#/zh-CN

描述：饿了么开源的基于 Vue 的 **PC端** UI 组件库。



