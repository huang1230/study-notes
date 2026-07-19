# Vue Router 3

## 路由

### 基本概念

**路由的本质是一种对应关系，比如说我们在输入 url 地址时，浏览器就会去请求 url 地址对应资源，那么 url 地址与真实的资源之间就是一种对应的关系，这就是路由**。

> 路由 => 网址 （http://www.xxx.com/aaa/bbb）

路由根据页面的构建方式不同，分为 `前端路由`  和 `后端路由`：

#### 后端路由

> 由服务端进行实现，并完成资源的分发；一般适合于**多页面应用**。

概念：根据不同的 url 请求，返回对应不同的内容。

本质：url 地址与真实资源之间的对应关系。

图示：

![](media\后端路由.png)

#### 前端路由

> **依靠 url 地址栏的 hash 值（锚链接）变化进行实现**

概念：由前端来维护一个路由规则。根据不同的用户事件，显示不同的页面内容。

本质：用户事件与事件处理函数之间的对应关系。

图示：

![](media\前端路由.png)

#### 区别

- 后端渲染：存在性能问题，若用户重复提交表单，则会导致页面不停的刷新。
- Ajax 前端渲染：提高性能，但是不支持浏览器的前进/后退操作。
- SPA 单页面应用：整个网站只有一个主页面，主要依据 ajax 来局部更新界面，同时支持浏览器的前进/后退功能。
  - 实现原理之一：**基于 url 地址的 hash 【hash 的变化会导致浏览器记录访问历史的变化，但是 hash 的变化不会触发新的请求，（内部通过 window.location / window.history 对象来实现对 url hash 值变化的监听与本地浏览器历史记录的前进/后退操作）】**
  - 最核心的技术是前端路由

## Vue 路由机制

### 三个基本概念

#### route

描述：一条路由，即一个**对应关系**，可由 `{}` 对象表示。

#### routes

描述：一组路由，**多个 `route`  的组合**，形成一个数组。

#### router

描述：一个机制，相当于一个**管理者**，它来**管理路由**。

因为 routes 只是定义了一组路由，它放在哪里都是静止的。当用户点击了 HOME 按钮之后，router 到 routes 中寻找对应的 route ，找到对应的 home 内容 ，并最终显示在页面上。

### 目录结构

一般情况下，Vue 规定在项目中的 `src`  目录下，

- 创建 `views`  目录用于存放用来显示页面内容的页面组件

  > 有时候也会是 `./components` 目录

- 创建 `router` 目录用于存放定义 `vue-router` 路由器的 `.js`  文件。

前端路由：无非是元素的显示和隐藏，当页面中显示 `<home>`  内容时，隐藏 `<about>`  内容，反之一样。

#### views 显示组件

路由：即 组件路由链接 — 要引用显示的组件。故需要 创建 `views`  目录，并定义好要引用显示的组件内容。

图示：

![](media\views 路由目录.png)



## 开始使用

定义好页面组件之后，就可以在 `vue-router.js`  文件中为项目中的页面组件配置好对应的访问路由，并交给它来统一的路由管理。

Vue  规定，单独创建 `router` 目录下 `index.js`  入口文件来定义与维护 router 路由器。

### 安装

```shell
npm install vue-router -S
```

在当前项目的 `src` 目录下创建 `router` 目录，并定义 `index.js` 入口文件。该文件中编写的都是 VueRouter 路由配置。

![](media\router 路由项目结构.png)

### 初始化

> `router/index.js`

```javascript
/*
* 路由器模块
* */
import Vue from 'vue';
import VueRouter from 'vue-router';

Vue.use(VueRouter); //挂载 VueRouter 插件到 Vue 全局实例上。

//暴露并维护 VueRouter 路由器对象
export default new VueRouter({
    //定义路由映射，path : 路由链接，component : 访问该链接时显示的对应组件内容
    routes: [
        {...}
    ]
});
```

- **routes** ： **维护一组当前项目所有的 route 路由信息列表**。包括 route 路由的链接，引用的组件，重定向等...

  > **routes 中的一个 {} 对象代表一个 route 路由，也对应一个路由组件（导航到组件、重定向）**

#### 挂载到 Vue 实例

`main.js` 

```javascript
import Vue from 'vue';
import App from './App.vue';
import router from './router';

Vue.config.productionTip = false;

new Vue({
    render : h => h(App),
    router //将 router 路由对象挂载到当前全局 Vue 实例上
}).$mount(app);
```

当 router 成功挂载后，**项目 `url` 尾部会追加 `/?#/` hash 字符**。

## 路由映射

一切准备就绪，就可以在组件上使用一系列定义好的路由了。

页面中所有内容都是组件化的，我们只要把路径和组件对应起来就可以了，然后在页面中把组件渲染出来。

通过 Vue  提供的 `<router-link>` 和 `<router-view>`  标签来完成：

### `<router-link>`

语法：

```html
<template>
	<div id="app">
        <router-link to="/home">Home</router-link> <!--会渲染出一个 <a href="/home"> Home </a> -->
    </div>
</template>
```

> 相当于一个**不跳转的 `<a href='/xxx'>XX</a>`  链接。** 它可以在不重新加载页面的情况下更改 URL，处理 URL 的生成以及编码

#### to 跳转链接

作用：**目标路由的 URL 链接，由匹配到该 URL 的组件内 `<router-view>` 接收并显示**。

执行过程：**当用户点击 `<router-link>` 标签时，它的 `to` 属性会在已注册的`router` 路由列表中，寻找与 `path` 选项匹配的组件，最后把组件渲染到 `<router-view>`  标签所在的位置上**。

> 所有的一切都是在 URL 上都是基于 hash 实现的。

```vue
<router-link to="/home"></router-link>

<!-- 等价于 -->
this.$router.push('/home')
```

```vue
<router-link :to="{ name: 'user', params: { username: 'erina' }}">
  User
</router-link>

<!-- 等价于 -->
router.push({ name: 'user', params: { username: 'erina' } })
```

#### tag 命名

有时候想要 `<router-link>` 渲染成某种标签，例如 `<li>`。 于是我们使用 `tag` prop 类指定何种标签，同样它还是会监听点击，触发导航。

```vue
<router-link to="/foo" tag="li">foo</router-link>
<!-- 渲染结果 -->
<li>foo</li>
```

#### active-class 激活样式

作用：**当点击激活 `<router-link>` 标签时，添加的 `class` 类样式**。

- **默认值**：`"router-link-active"` (或者全局 [`linkActiveClass`](https://router.vuejs.org/zh/api/#linkactiveclass))【见下文】

```vue
<router-link to="/about" active-class="active">关于</router-link>

<style>
  .active {
    color: red;
  }
</style>
```

#### linkActiveClass 全局激活样式

作用：**在 `route.js` 中全局配置 `<router-link>` 默认的激活 Class 样式**。

- 默认值：`"router-link-active"`。

> 与之类似的有 `linkExactActiveClass`，用于精确激活 Class。

```javascript
export default new VueRouter({
    mode: 'hash', // hash 路由模式
    routes: [{...}],
    linkActiveClass: 'href-active'
})
```

#### custom 自定义模板

描述：`<router-link>` 默认是将内容包裹在一个渲染的 `<a>` 元素中。**可定义 `custom` 属性，表示整个  `<router-link>`  元素我们准备自定义。**

**但仅一个 `custom` 并不会起到什么作用，最终还是会包裹在一个 `<a>` 标签之内，所以需要配合使用 `v-slot` 来定制渲染内容**。 

##### 配合 v-slot 定制内容

> 在 `vue-router 3.x` 的时候，`<router-link>` 有个 `tag` 属性可以决定 `<router-link>` 渲染成什么元素，但从 `vue-router 4.x` 之后则是移除了 `tag` 属性，而提供了更具灵活性的 `v-slot`  来定制渲染的内容。

描述：与 `custom` 配合使用来定义 `<router-link>` 渲染内容。它会默认接收**内部传入**的以下 5 个参数：

- **`href`：解析后的跳转 `url`，等同于 `to` 的指向。**
- **`navigate`：导航链接函数，通过为元素定义 `@click="nagigate"` 事件来完成 `url` 的导航跳转【这是必须的】。**
- **`route`：规范化的 `route` 对象**
- **`isActive`：是否匹配 `url`**
- **`isExactActive`：是否精准匹配 `url`**

以上 5 个参数可以帮助我们完成相关内容的定制，

```vue
<router-link to="/about" custom v-slot="{ href,navigate,route,isActive,isExactActive }">
  <div>
    <p>
      {{href}}.
      {{navigate}}.
      {{route.name}}.
      {{isActive}}.
      {{isExactActive}}.
    </p>

    <button @click="navigate">{{route.fullPath}}</button>
  </div>
</router-link>
```

##### 仅 v-slot

- 若不定义 `custom`，而只给定 `v-slot`  则表示将定制的内容渲染在 `<a>` 标签之内。

```vue
<router-link to="/home" v-slot="{ route }">
  <span>{{ route.fullPath }}</span>
</router-link>

<!-- 渲染成 <a href="/home"><span>/home</span></a>。 -->
```

#### replace 重置历史记录

作用：在给 `<router-link>` 定义了 `replace` 属性后，**当点击时，会调用 `router.replace()` 而非 `router.push()` ，所以导航后不会留下历史记录**。

> 内部会调用 `window.history.replaceState()` 方法清空历史记录，则不会有后悔操作。 

> 对应的浏览器后退按钮不会被点击。

```vue
<router-link :to="{ path: '/abc'}" replace></router-link>
```

##### 原理

​	**`vue-router` 是基于浏览器 BOM API 提供的 `history` 对象来定义的 router 路由映射机制**。对应的 `pushState()` 方法来定义用户访问的记录，同理 `replaceState()` 则是清空访问记录等等。

![](media/history 对象对应 router 的方法.png)

> - `router.replace()`  == `history.replaceState()`
> - `router.push()` == `history.pushState()`

### `<router-view>`

作用：**定义组件显示部分**，即**点击 `<router-link>` 后，匹配的组件内容显示在什么地方**。可以理解为是一个 `route` 的**入口处**。

特点：

- 当**只有一个 `router-view`** 时，对应渲染路由配置的 **`component`** 属性指定的组件

语法：

```html
<template>
	<div id="app">
        <router-link to="/home"> Home </router-link>
        <router-view name="home"></router-view>
    </div>
</template>
```

```js
const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    {
      path: '/',
      component: () => import('@/components/Home.vue')
    },
  ],
})
```

#### 命名视图

当想要**同级展示**多个 \<router-view> 视图（不是嵌套展示）；可以使用命名视图来实现。

> 例如创建一个布局，有 `sidebar` (侧导航) 和 `main` (主内容) 两个视图，这个时候命名视图就派上用场了。你可以在界面中拥有**多个单独命名的视图，而不是只有一个单独的出口**，并且它可以让不同路由**复用相同的结构但填充不同的组件**。

##### name

**为 `<router-view>` 视图组件定义一个标识名称，会渲染对应的路由配置中 `components` 下相同名称的组件**；

- 一个组件对应一个名称，如果 `router-view` 没有设置名字，那么默认为 **`default`**。

在 `routes` 路由配置中，需使用 **`components`** 配置项，为同一个 `path` 注册多个显示组件来渲染 `<router-view>` 视图。

注意：

1、**`<router-view />`标签的 name 属性必须与 router 配置中 `components` 选项中的属性名一致，否则无法匹配到对应的组件**

2、**`<router-view />` 标签只会渲染在路由配置表中注册的组件**

```vue
<template>
  <div id="app">
    <router-view v-if="isLoginOrRegister"></router-view>

    <div class="body-container" v-else>
      <NavBar></NavBar>
      <keep-alive>
        <!-- 
          路由组件视图窗口：一个 router-view 代表一个窗口，一个 html 页面可以有多个 router-view 窗口，由 name 属性来区分。
          特点：
            1、router-view 的 name 必须与 router 配置中的 name 属性一致，否则无法匹配到对应的组件
            2、router-view 的 name 属性可以省略，默认为 default，即默认的 router-view
            3、router-view 的 name 属性可以是数组，表示多个 router-view，如：name="['LeftMenu', 'RightMenu']"
          如下：
            该页面会有一个 NavBar 顶部导航栏（在 router-view 外部，则会固定渲染在页面中），一个 SideBar 左侧导航栏，一个 MainContent 主内容区，
            分别对应不同的 router-view，并由不同的组件来渲染视图，同时外部也可以根据不同条件进行动态渲染

            4、同时也可以为 router-view 标签添加属性，如：:title="title"，表示将 title 的值传递给该组件，该组件可以通过 props 接收该值
        -->
        <router-view name="LeftSidebar" :title="title"></router-view>
        <main>
          <router-view />
        </main>
        <router-view name="RightSidebar"></router-view>
      </keep-alive>
    </div>
  </div>
</template>
```

```javascript
import Home from './Home.vue'
import LeftSidebar from './LeftSidebar.vue'
import RightSidebar from './RightSidebar.vue'

const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    {
      path: '/',
      components: {
        default: Home, // 渲染没有 name 的 <router-view>
        // LeftSidebar: LeftSidebar 的缩写
        LeftSidebar,
        // 它们与 `<router-view>` 上的 `name` 属性匹配
        RightSidebar,
      },
    },
  ],
})
```

#### v-bind 通信传值

`<router-view>`  本质上也是一个标签，所以也可以通过 `prop`  组件通信的方式来向它传递数据。

> App.vue ：

```html
<template>
	<div>
        <router-view :msg="abc"></router-view>
    </div>
</template>

<script>
export default {
  name: "App",
  data (){
    return {
      abc : 'abc'
    }
  }
}
</script>
```

> About.vue :

```html
<template>
  <div>
    About
    <div>
      <input type="text">
      {{msg}}
    </div>
  </div>
</template>

<script>
  export default {
    name: "About",
    props : {
      msg : String
    }
  }
</script>
```

#### 配合 `<keep-alive>` 

`<keep-alive>` 也常与 `<router-view>` 一起使用。表示**在动态切换视图组件时，缓存某些视图组件，避免视图切换时丢失数据**。

注意点：**一个`<keep-alive>` 只能包裹一个 `<router-view>`** ，若有多个 `<router-view>` 则需单独使用 `<keep-alive>` 进行包裹。

```vue
<keep-alive>
	<router-view />
</keep-alive>

<keep-alive>
	<router-view />
</keep-alive>
```

## 路由注册选项

### path 路由地址

作用：**用于路径匹配，它可以是一个具体的字符串、 `:id` 的动态匹配或正则表达式**。

Vue 的路由路径指的是**浏览器上的 url 地址**，当 route 监听到浏览器访问了与 `path` 匹配的 url 路径时，会做出对应的跳转操作。

```javascript
export default new VueRouter({
    routes : [
         //主页面路由，用户每次访问 / 根路径，都会重定向到 /login 登录页面。
        {
            path : '/',
            redirect : '/login'
        }
    ]
});
```

> - `path : '/' `：**监听 / 根路径**
> - `component : Home`：当浏览器访问 / 根路径时，导航对应的 Home 组件显示。

注意点：`vue-router` 在技术上会进行一定的模糊匹配，它会忽略 `path` 的大小写、是否后接 `/`。

> 例如：`/user` 会匹配到 `/user`、`/user/`、`/User`、`/User/`...

#### 动态路由参数 :id

描述：**将某部分 url 路径作为一个动态的参数值进行匹配**。

> 所有各不相同的 `:id` 路由都会共享一个组件页面。通常用于通过 id 值查询某条数据的详情。

```javascript
export default new VueRouter({
    routes: [
        { path: '/user/:id', component: User }
    ]
});
```

```vue
<router-link :to="{ name: 'UserPage', params: { id: 1 } }"></router-link>

<!-- this.$router.push({ name: 'UserPage', params: { id: 1 } }) -->
```

> **当使用到 `:id` 动态路由参数时，router 跳转需使用 `name` 属性来匹配而非 `path` ，并且对应的 `:id` 参数由 `params` 属性来传递**。

当匹配到 `/user/xxx` 路径时，**传入的 `:id` 值可通过 `this.$route.params.id` 访问**，可以在每个组件内使用：

> 注：`:id` 并不是唯一的名称， 也可以自定义，如 `:name`、`:p_id` 等。

```vue
<template>
	<div>
        {{$route.params.id}}
    </div>
</template>	
```

##### 多段 :id

你也可以注册多段 `动态路由参数`，传入的值都会设置到 `$route.params` 中。如：

| 模式                          | 匹配路径            | $route.params                          |
| ----------------------------- | ------------------- | -------------------------------------- |
| /user/:username               | /user/evan          | `{ username: 'evan' }`                 |
| /user/:username/post/:post_id | /user/evan/post/123 | `{ username: 'evan', post_id: '123' }` |

 示例：

```javascript
import Vue from "vue";
import VueRouter from 'vue-router';

Vue.use(VueRouter);

import User from '../components/User.vue';

export default new VueRouter({
  routes: [
    { path: '/user/:name', component: User },
    { path: '/user/:name/:message', component: User },
  ]
});
```

```vue
<template>
  <div> {{ $route.params }} </div>
</template>

<script>
  export default {
    name: 'User',
    created() {
      console.log(this.$route.params);
       // /#/user/aaa/bbb => params: {name: 'aaa', message: 'bbb'}
    }
  }
</script>
```

#### 监听 route 路由参数 

##### 监视 $route 对象

- 当使用动态路由参数时，**原来的组件实例会被复用**，因为多个路由都渲染同个组件，**这也意味着组件的生命周期钩子不会再被调用**。

若想要复用组件对于 url 参数的变化做出响应的话，可以通过 `watch` 监听 `$route` 对象的变化：

```javascript
const User = {
  template: '...',
  watch: {
    $route(to, from) {
      // 对路由变化作出响应...
    }
  }
}
```

> 相当于一个组件自己内的 `beforeEach` 路由导航守卫。

或使用 `beforeRouteUpdate` 导航守卫：

##### beforeRouteUpdate()

作用：**当前组件所在的 url 路由发生变化，组件被复用时触发** `beforeRouteUpdate` 钩子。

```javascript
const User = {
  template: '...',
  beforeRouteUpdate(to, from, next) {
    // 响应路由的变化...
    // 路由组件复用时，组件实例会被复用，因此组件的生命周期钩子不会被调用，但路由参数发生变化时，会触发该钩子函数
    // 该钩子函数会在当前路由改变，但是该组件被复用时调用，因此可以用于监听路由参数的变化
    // to: 即将要进入的目标路由对象
    // from: 当前导航正要离开的路由
    next(); //这是必须的
  }
}
```

#### *  任意路径

###### $route.params.pathMatch

描述：当使用了 `*` 通配符时，`$route.params` 会自动注入一个 `pathMatch` 属性，表示**由 `*` 之后剩余的 url 部分**。

##### 捕获 - 分隔路由

当路由的 path  选项包含有 `- ` 分隔符时，可配合 **`*` 对 `-` 前后的路由片段进行自定义设定**；

- 当匹配到完整路径时，**会将 `*` 表示的路径名设置到 `$route.params.pathMatch` 中**。

```javascript
export default new VueRouter({
  routes: [
    // 会匹配以 `/user-` 开头的任意路径
    { path: '/user-*', component: User },

    //会匹配所有路径
    { path: '*', component: 404 }
  ]
});
```

```vue
<template>
  <div> {{ $route.params }} </div>
</template>

<script>
  export default {
    name: 'User',
    created() {
      console.log(this.$route); 
      // /#/user-a/www/ccc => params: params: {pathMatch: "a/www/ccc"}
    }
  }
</script>
```

##### 404 页面

描述：**`*` 通配符通常用于 404 页面路由的注册，由于匹配优先级是以路由的定义顺序，所以404 需插入在路由列表末尾**。代表当所有 `path` 都无法匹配到时，则进入 404 页面。

```javascript
export default new VueRouter({
    routes: [
        { path: '/home', component: Home },
        { path: '/user', component: User },
        
        /**
         * *: 通配符，可适配任意路径，但只能放在路由的最后面，如 /user/*，表示 /user 下面的任意路径，但不会匹配 /user
         * 如果放在所有路由列表的末尾，则可以用于 404 ，表示前面的路径都无法匹配到，就返回 404 页面或者重定向到首页
         */
        { path: '*', component: 404 }
    ]
});
```

#### 正则匹配语法

`vue-router` 内置使用了 `path-to-regexp`  插件作为路由匹配引擎，所以支持很多的高级匹配模式。例如：动态路径参数、匹配零个或多个、自定义正则匹配等。

> `path-to-regexp` ：https://github.com/pillarjs/path-to-regexp/tree/v1.7.0

`vue-router` 中的 `path` 路径值可以是一个静态的字符串、类似 `:id` 的动态参数、正则表达式。也可以将它们结合在一起使用！

注意：**正则匹配的路由都会存储到 `$route.params.pathMatch` 变量中**。

##### 正则匹配

> 由任何正则表达式组成的路由路径：

```javascript
export default new VueRouter({
  routes: [
    // 匹配到 任意数字 的路由
    { path: '/message/(\\d+)', component: Message }
    
  ]
});
```

##### 正则限制 /:id 

> 由正则表达式来限定 `/:id` 的匹配规则：

```javascript
export default new VueRouter({
  routes: [
    // 匹配到 任意数字 的路由
    { path: '/message/:name(\\d+)', component: Message },
    
    // 匹配 x-xx 仅数字 ，注意：$route.params.pathMatch 仅存入 - 后面的 url 部分
    { path: '/message/:name-(\\d+)', component: Message },
      
    // /:orderId -> 仅匹配数字
  	{ path: '/:orderId(\\d+)' },
      
  	// /:productName -> 匹配其他任何内容
  	{ path: '/:productName' },
  ]
});
```

> 效果其实与 `'/message/(\\d+)'` 是一样的。

##### 可选、0 个或多个

###### + 一个或多个

> 匹配至少 1 个以上。

```javascript
export default new VueRouter({
  routes: [
    // 匹配 /x 、/x/x、/x/x/x ....  --> params: {orderId: 'w/a'}
    { path: '/message/:orderId+', component: Message },

    // 仅 匹配数字 /1、/1/2 ...
    { path: '/message/:orderId(\\d+)+', component: Message },
  ]
});
```

###### * 0 个或多个

> 注：0 个 代表 `/` 根路径。

```javascript
export default new VueRouter({
  routes: [
    // 匹配 / 、/x/x、/x/x/x ....  --> params: {orderId: 'w/a'}
    { path: '/message/:orderId*', component: Message },

    // 仅 匹配数字 /、/1、/1/1、/1/2 ...
    { path: '/message/:orderId(\\d+)*', component: Message },
    { path: '*', component: NotFound }
  ],
});
```

###### ? 可选

> 注：`*` 也代表可选，但 `?` 是不可重复的。

```javascript
import Vue from "vue";
import VueRouter from 'vue-router';

Vue.use(VueRouter);

import User from '../components/User.vue';
import Message from '../components/Message.vue';
import NotFound from '../components/404.vue';

export default new VueRouter({
  routes: [
    // 仅 匹配数字 / 、/1、/1/2 ...
    { path: '/message/:orderId(\\d+)?', component: Message }
    // ? 代表 :orderId(\\d+) 这部分可有可无。
  ]
});
```

### component 渲染组件

作用：**指定渲染显示的页面组件，对应某个路由路径**。

```javascript
import About from './components/About.vue';

export default new VueRouter({
    routes : [
         //当浏览器访问 /about 路径时，重定向到 /about 路径，并加载显示 About 组件（Component）
        { path : '/about', component : About }
    ]
});
```

#### 路由组件懒加载

当打包构建项目时，JavaScript 包会变得非常大，影响页面的加载。如果能把不同路由对应的组件分割成不同的代码块，然后当路由被访问的时候才加载对应组件，按需加载组件来提升页面的加载效率。

> 路由懒加载是**用来减少页面第一次渲染的压力**。

##### 传统的加载组件方式

```javascript
import Vue from 'vue';
import VueRouter from 'vue-router';
Vue.use(VueRouter);

//引入组件
import Home from '../components/Home.vue';
import Welcome from '../components/Welcome.vue';
import Login from '../components/Login.vue';

export default new VueRouter({
    routes: [
        {
           path: '/',
           component: Login
        },
        {
           path: '/home',
           component: Home
        },
        {
           path: '/welcome',
           component: Welcome
        }
    ]
    //当页面访问时，都会一次性加载全部组件。
});
```

##### CommonJS 懒加载方式

> 遵循 CommonJS 语法，采用 `require()` 方法按需引入组件。

```javascript
import Vue from 'vue';
import VueRouter from 'vue-router';

Vue.use(VueRouter);

//路由管理：设定 SPA 单页面应用中每个页面组件的跳转。
const router = new VueRouter({
    mode: 'hash', // 通过 JavaScript 监听 url 的 hash 值的方式来判断路由跳转
    routes: [
        {
            path: '/',
            redirect: '/login'
        },
        {
            path: '/login',
            //按需加载组件，只有在访问时才加载。
            component: resolve => require(['../components/Login.vue'], resolve)
        },
        {
            path: '/home',
            component: resolve => require(['../components/Home.vue'], resolve),
            redirect: '/welcome',
            children: [
                {
                    path: '/welcome',
                    component: resolve => require(['../components/Welcome.vue'], resolve)
                },
                {
                    path: '/users',
                    component: resolve => require(['../components/Users/Users.vue'], resolve)
                }
            ]
        },
        //表示当访问的路径不存在时，重定向到 /login 组件[页面]
        {
            path: '*',
            redirect: '/404'
        },
        {
            path: '/404',
            component: resolve => require(['../components/NotFound.vue'], resolve)
        }
    ]
});
```

##### import() 插件懒加载方式

① 安装 **`@babel/plugin-syntax-dynamic-import`**  依赖包

② 在 **`babel.config.js`**  配置文件中声明该插件：

```javascript
//生产环境所需插件
const prodPlugins = []

if (process.env.NODE_ENV === 'production') {
  //排除 console.error 和 console.warn 输出
  prodPlugins.push(["transform-remove-console", { "exclude": ["error", "warn"] }]);
}

module.exports = {
  presets: [
    '@vue/cli-plugin-babel/preset'
  ],
  "plugins": [
    ...prodPlugins,
    '@babel/plugin-syntax-dynamic-import'
  ]
}
```

③ 将路由改为**按需加载**的方式。

语法：

```javascript
const <组件名> = () => import(/* webpackChunkName: '<分组名>' '<组件所处目录>' */)
```

> - 分组名：Webpack 在打包时会将同一个分组的组件打包在同一个 `.js` 文件中。

###### 原理

```javascript
const Login = () => import(/* webpackChunkName: 'Login' */ '../components/Login.vue');
```

采用 `()=>{}`回调函数的方式进行懒加载，是指当用户访问到指定 `path`  时，会访问对应的 `component` 属性，再执行对应的回调函数，返回一个组件实例，给到 `Login` 接收，最后回馈给页面渲染。

示例：

```javascript
import Vue from 'vue';
import VueRouter from 'vue-router';

Vue.use(VueRouter);

const Login = () => import(/* webpackChunkName: 'Login' */ '../components/Login.vue');
const Home = () => import(/* webpackChunkName: 'Home' */ '../components/Home.vue');
const Welcome = () => import(/* webpackChunkName: 'Home' */ '../components/Welcome.vue');
const Users = () => import(/* webpackChunkName: 'Home' */ '../components/Users/Users.vue');
const Rights = () => import(/* webpackChunkName: 'Home' */ '../components/Power/Rights.vue');
const Roles = () => import(/* webpackChunkName: 'Home' */ '../components/Power/Roles.vue');
const Cate = () => import(/* webpackChunkName: 'Home' */ '../components/Goods/Cate.vue');
const GoodParams = () => import(/* webpackChunkName: 'Home' */ '../components/Goods/GoodParams.vue');
const List = () => import(/* webpackChunkName: 'Home' */ '../components/Goods/List.vue');
const AddGood = () => import(/* webpackChunkName: 'Home' */ '../components/Goods/AddGood.vue');
const OrderList = () => import(/* webpackChunkName: 'Home' */ '../components/Order/OrderList.vue');
const Report = () => import(/* webpackChunkName: 'Home' */ '../components/Reports/Report.vue');
const NotFound = () => import(/* webpackChunkName: 'Home' */ '../components/NotFound.vue');

const router = new VueRouter({
    mode: 'hash', // 通过 JavaScript 监听 url 的 hash 值的方式来判断路由跳转
    routes: [
        {
            path: '/',
            redirect: '/login'
        },
        {
            path: '/login',
            //按需加载组件，只有在访问时才加载。
            component: Login
        },
        {
            path: '/home',
            component: Home,
            redirect: '/welcome',
            children: [
                {
                    path: '/welcome',
                    component: Welcome
                },
                {
                    path: '/users',
                    component: Users
                },
                {
                    path: '/rights',
                    component: Rights
                },
                {
                    path: '/roles',
                    component: Roles
                },
                {
                    path: '/categories',
                    component: Cate
                },
                {
                    path: '/params',
                    component: GoodParams
                },
                {
                    path: '/goods',
                    component: List
                },
                {
                    path: '/goods/add',
                    component: AddGood
                },
                {
                    path: '/orders',
                    component: OrderList
                },
                {
                    path: '/reports',
                    component: Report
                }
            ]
        },
        //表示当访问的路径不存在时，重定向到 /login 组件[页面]
        {
            path: '*',
            redirect: '/404'
        },
        {
            path: '/404',
            component: NotFound
        }
    ]
});

//全局 router 对象挂载路由导航守卫
router.beforeEach((to, form, next) => {
    //判断用户访问的是否是 login 路径，如果是，则直接放行
    if (to.path === '/login') return next();

    //如果不是 login 路径，则获取 token 判断用户是否登录过
    const tokenStr = window.sessionStorage.getItem('token');
    //如果 token 值不存在，代表用户重来没有登录过
    if (!tokenStr) {
        return next('/login');
    }

    //判断用户是否是乱输入 url 地址。如果是，则直接跳转到 404 页面。
    const hasPath = router.getRoutes().filter(p => p.path === to.path);
    if (!hasPath) {
        return next('/404');
    }
    //否则代表登录过，有状态，则可以放行
    next();

});

//对每次跳转到目标路由后都做的操作【路由在跳转后，滚动条会默认处于上一个页面的位置，所以需要重新设定滚动条位置置顶】。
router.afterEach(() => {
    window.scrollTo(0, 0);
});

//向外暴露全局 router 路由对象。
export default router;
```

### name 命名路由

作用：为组件的 `path` 路由定义一个别名。

- 其实 `name` 就相当于给 `path` 取个别名，方便使用，路由并不是一定要设置 `name` 值。（若不设置 name 值，则默认为 default）。

注意：`vue-router` 的 `name` 和 组件自身的 `name` 是两个不同的概念，两者毫无关系。

#### 常见的用途

1、在 `$router.push()` 中与 `params` 配合完成指定动态参数的路由跳转。

```vue
<router-link :to="{ name: 'user', params: { userId: 123 }}">User</router-link>
<!-- 相当于： { path: '/user/:userId', name: 'User'} -->
```

这跟代码调用 `router.push()` 是一回事：

```js
this.$router.push({ name: 'user', params: { userId: 123 } })
```

2、获取组件的name值,以供页面使用

```vue
<!-- 路由代码配置 -->
{
  path:'/Yidong',
  component:Yidong,
  name:'我是移动name'
}

<!-- 页面渲染 -->
<template>
  <div class='container'>
    <h3>{{$route.name}}</h3>
  </div>
</template>
```

3、同个路由，渲染多个 \<router-view> 视图 

有时候，我们对于一个路由，采用多个视图来渲染，此时就需要视图 name 值来进行标记。
不过此时要注意 在路由对象中要把 `component` 改为 `components`对象。

```vue
<!-- 路由代码配置 -->
{
  path:'/Dianxin',
  components:{
    default: DianxinOne, //default 默认的router-view名字
    DianxinTwo: DianxinTwo,
    DianxinThr: DianxinThr
  },
  name:'Dianxin'     
},

<div>
   <el-main>
      <router-view></router-view> //渲染默认DianxinOne组件
      <router-view name="DianxinTwo"></router-view> //渲染DianxinTwo组件
      <router-view name="DianxinThr"></router-view> //渲染DianxinThr组件
   </el-main>
</div>
```

### redirect 重定向路由

作用：**将当前 url 路径重定向到另一个 url 路由路径**。

#### 语法

##### path

> 假如当前浏览器的 url 地址栏是 /about，要求重定向到 /home ,则会加载 /home 指定的组件。

```javascript
export default new VueRouter({
    routes : [
        { path : '/home', component : Home },
        //当页面访问 /about 路径时，重定向到 /home 路由。
        { path : '/about', redirect : '/home' }
    ]
});
```

##### name

```javascript
export default new VueRouter({
    routes : [
        { path : '/home', component : Home },
        //当页面访问 /about 路径时，重定向到 /home 路由。
        { path : '/about', redirect : { name: 'Home' } }
    ]
});
```

##### 方法

```javascript
export default new VueRouter({
    routes : [
       { path : '/home', component : Home },
       //当页面访问 /about 路径时，重定向到 /home 路由。
       { 
         path : '/about', 
         redirect : to => { // to : {name: 'about', path: '/about', hash: '', query: {…}, …}
            // 方法接收目标路由 (route)作为参数
            // return 一个字符串 / 路由对象
            return { path: '/home', query: { cityCode: '310000' } }
         }
       }
    ]
});
```

#### 相对重定向

根据 `path` 路由路径，重定向到同级的相对路由组件去。

```javascript
const routes = [
  {
    // 将总是把/users/123/posts重定向到/users/123/profile。
    path: '/users/:id/posts',
    redirect: to => {
      // 该函数接收目标路由作为参数
      // 相对位置不以`/`开头
      // 或 { path: 'profile'}
      return 'profile'
    },
  },
]
```

### alias 别名

作用：**给路由对象注册一个或多个别名**。**当 `redirect` 重定向或 `push` 跳转的时候，则 `path` 和 `alias` 定义的路径都可以访问，且 url 会被替换**。

```javascript
const routes = [
  {
    path: '/users',
    component: UsersLayout,
    children: [
      // 为这 3 个 URL 呈现 UserList
      // - /users
      // - /users/list
      // - /people
      { path: '', component: UserList, alias: ['/people', 'list'] },
    ],
  },
]
```

### components 命名视图

配合 `<router-view>` 的 `name` 属性完成多个视图组件的配置，实现同级展示多个 `<router-view>`。

```vue
<router-view></router-view> // default
<router-view name="NavBar"></router-view>
```

```javascript
{
    path : '/home',
    components: {
        default: Home,
        NavBar
    }
}
```

### children 嵌套路由

在嵌套路由中，父路由会显示一个完整的页面，而**子路由组件也会嵌套显示在父路由组件中**。

注意：**若为父组件定义了 `redirect`  重定向到指定子路由，则表示该父组件页面的默认 index 页面就是该子组件**。

```javascript
{
    path : '/home',
    component : Home,
    //定义当访问 /home 时，默认初始化显示的子路由组件
    redirect "/news"
    children : [
        {
            //注意： path 最左侧的 / 永远代表根路径。所以不能添加 / 
            path : 'news',
            component : News
        },
        {
            path : 'message',
            component : Message
        }
    ]
}
```

#### 多级路由的 \<router-view>

​	**`<router-view>` 可以理解为是每一级路由访问用来显示组件的 “门”**。

​	通常定义在父组件中，**为 `url` 访问提供一个入口处，子组件 插入显示提供一个预留位置**，整体表现为 **层次结构**。

​	过程：当 `url` 产生变化时， `path` 对 `/` 符号分割出多块子路由 `url`，根据顺序找到对应匹配组件的 `<router-view>` 进入，然后接着匹配下一个子路由 `url` 继续一步步进入到嵌套组件内，直到最后一级 `url` 前一个父组件显示的 `<router-view>` 位置处停下在此处渲染子组件。

- 如图所示：

![](media/router-view 多级路由.png)

#### Layout 嵌套布局

`vue-router` 提供的 `<router-view>` 可以借助 `children` 来做一个 `Layout` 嵌套布局的公共组件，实现页面中的局部刷新。

概念：

`Layout` 主要有三个部分：

- `NavBar.vue`：导航栏
- `SideBar.vue`：侧边栏
- `AppMain.vue`：页面主体，这部分是随着 url 的变化而动态改变的，所以里面必有一个 `<router-view>` 用于接收 url 不同的组件。

在 `Layout.vue` 中定义整体页面的结构并引入以上 3 个组件在指定的位置上，将 `Layout/index.vue` 组件 `/` 作为根路径的渲染页面。

##### 示例

目录结构如下：

![](media/Layout 布局结构.png)

![](media/Layout 布局.png)

`router/index.js`：

```javascript
export default new VueRouter({
  routes: [
    { path: '/',
      name: 'Layout',
      component: Layout,
      children: [
        {
          path: '/home',
          name: 'Home',
          component: Home
        },
      ]
    }
  ]
});
```

`Layout.vue`：

```vue
<template>
  <div class="wrapper">
    <div class="nav">
      <nav-bar></nav-bar>
    </div>
    <div class="container">
      <div class="side">
        <side-bar></side-bar>
      </div>
      <div class="main">
        <app-main></app-main>
      </div>
    </div>
  </div>
</template>

<script>
  import NavBar from './NavBar';
  import SideBar from './SideBar';
  import AppMain from './AppMain';

  export default {
    name: 'Layout',
    components: { NavBar, SideBar, AppMain },
  }
</script>
```

`AppMain.vue`：

```vue
<template>
  <div>
    <main class="main">
      <span v-if="$route.path !== '/home'">AppMain</span>
        
      <!-- 动态渲染的部分 -->
      <router-view></router-view>
    </main>
  </div>
</template>

<script>
  export default {
    name: 'AppMain'
  }
</script>
```

### props 路由组件传值

​	说明：**`vue-router` 允许我们在注册路由列表起初就为某个路由记录传入一组 `props` 属性参数，路由组件需事先定义 `props` 数组以待接收并处理**。

> 这么做主要是为了降低 `$route` 在组件代码中的耦合度，说白了就是简化 `$route.params.xx` 的写法。

主要有几种方式：

#### Boolean 方式

与动态参数配合，**将 `props` 定义为 true，路由组件接收的属性和值由 `/:id` 动态参数决定**。

```javascript
const User = {
  props: ['id'],
  template: '<div>User {{ id }}</div>',
  created(){
      console.log(this.id); // /:id 动态参数的值，等同于 this.$route.params.id
  }
}

const routes = [{ path: '/user/:id', component: User, props: true }]

export default new VueRouter({ routes })
```

- 没改之前是这样的：

  ```javascript
  const User = {
    template: '<div>User {{ $route.params.id }}</div>'
  }
  const routes = [{ path: '/user/:id', component: User }]
  ```

#### 传入对象方式

​	用于定义静态的 `props` 值，直接**在注册的时候就传入固定的 `props` 值**，路由组件负责接收。

```javascript
const User = {
  props: ['id', 'api'],
  template: '<div>User {{ id }} -- {{ api }}</div>',
  created(){
      console.log(this.id, this.api); 
      // id: 1, api: {name: 'js', key: 'api_1'}
  }
}

const routes = [{ 
    path: '/user',
    component: User, 
    props: { id: 1, api: [{ name: 'js', key: 'api_1' }] } 
}]

export default new VueRouter({ routes })
```

#### 函数方式

​	可以创建一个返回 `props` 的函数，该**函数接收一个 `route` 路由对象**，可**基于该 `route` 对象返回一些其他类型的内容**给组件接收。

注：这种方式允许你**自由定义接收组件的 props 的名称**。

```javascript
# 当 url = /#/user?name=props
const User = {
  props: ['query'], // 这个 props 的名称是自由定义的
  template: '<div>User {{ query }}</div>',
  created(){
      console.log(this.query); // {field: 'props'}
  }
}

const routes = [{ 
    path: '/user',
    component: User, 
    props: route => {
       console.log(route);
       return { query: { field: route.hash + route.query.name } } //要返回一个值作为 props 传递给组件接收
    }
}]

export default new VueRouter({ routes })
```

#### 命名 \<router-view> 视图方式

对于 `components` 有命名的视图配置中，需要为每个组件都定义 `props` 配置，以区分多个组件不同的配置：

```vue
<router-view></router-view>
<router-view name="Sidebar"></router-view>
```

```javascript
const routes = [
  {
    path: '/user/:id',
    components: { default: User, sidebar: Sidebar },
    props: { default: true, sidebar: false }
  }
]

export default new VueRouter({ routes })
```

### meta 元信息

作用：为路由对象附加一些**自定义数据**，可从 `$route.meta` 中获取。

**一个路由匹配到的所有路由记录会暴露为 `$route` 对象的`$route.matched` 数组**。我们需要遍历这个数组来检查路由记录中的 `meta` 字段，但是 Vue Router 还为你提供了一个 `$route.meta` 方法，它是一个非递归合并**所有 `meta`** 字段的（从父字段到子字段）的方法。

```javascript
const routes = [
  {
    path: '/user/:id',
    components: { default: User, sidebar: Sidebar },
    // 可在组建中从 this.$route.meta.xxx 中获取，用来进行一些判断、传值。
    meta: { title: '用户数据', icon: 'el-user-icon' }
  }
]

export default new VueRouter({ routes })
```

### sensitive 区分大小写

作用：**是否对路由的 `path` 进行大小写区分**。

取值：`true/false`

```javascript
const routes = [
  {
    path: '/user/:id',
    components: { default: User, sidebar: Sidebar },
    sensitive: false
  }
]

export default new VueRouter({ routes })
```

### strict 是否禁用尾部斜线

作用：在路由对象匹配时，**是否将浏览器 url 尾部添加的 `/` 斜线也包含在路由匹配规则内**。

取值：`true/false`。

```javascript
const routes = [
  {
    path: '/user/:id',
    components: { default: User, sidebar: Sidebar },
    strict: false
  }
]

export default new VueRouter({ routes })
```

## Route 路由对象

一个**路由对象 (route object)** 表示当前激活的路由的状态信息，包含了当前 URL 解析得到的信息，还有 URL 匹配到的**路由记录 (route records)**。路由对象是不可变 (immutable) 的，每次成功的导航后都会产生一个新的 `route` 对象。

- 组件内，**可使用 `this.$route` 访问**
- 导航守卫钩子函数内：`to`、`form`  都是路由对象

### 属性

#### $route.fullPath

描述：**完整的 `url` 绝对路径，包含 `query`、 `hash` 参数**。

```javascript
console.log(this.$route.fullPath); // fullPath: "/list/1?id=2"
```

#### $route.path

描述：匹配到的 路由 **url 路径，不包含 `query`、 `hash` 参数 **。

```javascript
console.log(this.$route.path); // path: "/list/1"
```

#### $route.params

描述：**动态路由参数**，由 `push({ params: {...} })` 或 `/:id`  来设定。

注意：**`$route.params` 的参数会在浏览器刷新后丢失，若想要传递刷新后不丢失的数据，需用 `query` **。

> 具体的请求资源段路径。如 `/search/1`  的 `/1`

```javascript
{ path : '/message/detail/:id', component : MessageDetail }
```

```html
<router-link :to="`/message/detail/1`">{{message.title}}</router-link>
```

```javascript
console.log(this.$route.params); // { id: 1 }
```

![](media\路由组件-$route 对象.png)

#### $route.query

描述：**浏览器 url 末尾的 GET 查询参数**。

> 路径携带的参数 。如 `/search/1?index=1` 的 `index=1`

```javascript
{ path : '/message/detail', component : MessageDetail }
```

```html
<router-link :to="`/message/detail?id=1`">{{message.title}}</router-link>
```

```javascript
console.log(this.$route.query); // { id: 1 }
```

#### $route.hash

描述： 已解码 URL 的 `hash` 部分。总是**以 `#`开头**。

```javascript
# /list#app-a

console.log(this.$route.hash); // hash: "app-a"
```

#### $route.matched

描述：**一个路由匹配到的所有路由记录会暴露为 `$route` 对象的`$route.matched` 数组**。即按照 `/` 分割后按照顺序匹配到的每一个路由记录都会存入 `$route.matched` 属性中，代表经过了 `n` 层访问过滤。

```javascript
this.$route.matched

/*
[
{path: '/home', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
{path: '/pageA', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
]
*/
```

#### $route.name

描述：路由配置中的 `name` 选项。

```javascript
{ path: '/home', name: 'Home', component: Home }

console.log(this.$route.name);  // name: 'Home'
```

#### $route.meta

描述：路由配置中的 `meta` 自定义信息。

```javascript
{ path: '/home', component: Home, meta: { title: '首页',icon: 'el-icon' } }

console.log(this.$route.meta);  // meta: {title: '首页', icon: 'el-icon'}
```



## 编程式路由导航

### 介绍

编程式：**指的是通过 JavaScript 语言编写的逻辑代码来实现路由跳转**。

Vue 提供了一些针对于路由导航的 API 方法来帮助我们实现路由的跳转操作。

Vue 提供了一个 `$router`  路由器对象来存储所有路由信息配置及对路由的操作方法。

### $router

Vue 提供的一个路由器对象，可用于记录路由，并对记录的路由操作。

- 存储在 `vm` 实例中，可由 `this` 调用。

```javascript
this.$router  //路由管理对象
```

`$router`  对于路由的操作是基于 **栈** 结构的原理，即**每次可 `push`  推进一个路由记录，在 `back`  取出上一个记录的路由**，依次循环，直到取出所有记录的路由。而对路由的操作，就相当于是对 `url`  地址的操作，对应的变换显示/隐藏的是路由路径映射的路由组件。

如图：

![](media\$router 编程式路由导航.png)

说白了，**`$router`  就是通过对 `url` 地址（路由路径）的操作来控制路由组件的显示**。

#### push(location,onComplete,onAbort)

作用：向 `history` 和 `url` 添加一个访问记录，并**跳转**到对应的组件页面显示。

> 内部使用 `history.pushState()` 来实现历史记录的添加。

##### 参数说明

###### location

作用：跳转的路径。

- `location`  是一个字符串：

```javascript
pushShow (id) { //记录路由
	this.$router.push(`/home/message/detail/${id}`);
}
```

- `location` 是一个对象：

```javascript
// 命名的路由，并加上参数，让路由建立 url
this.$router.push({ name: 'user', params: { username: 'eduardo' } })

// 带查询参数，结果是 /register?plan=private
this.$router.push({ path: '/register', query: { plan: 'private' } })

// 带 hash，结果是 /about#team
this.$router.push({ path: '/about', hash: '#team' })

// 只改变 hash
this.$router.push({ hash: '#bio' })
// 只改变 query
this.$router.push({ query: { page: '2' } })
// 只改变 param
this.$router.push({ params: { username: 'jolyne' } })
```

###### onComplete(route)

作用：**跳转完成执行的回调函数**，并接收一个跳转后的`route`。

```javascript
this.$router.push('/home', (route) => {
  console.log(route);
})
```

###### onAbort(failure)

作用：监听这次 `push()` 路由跳转之后，**由于某些意外发生而导致路由失败**的情况。

- 它会根据不同情况接收一个 `failure` 参数。

```javascript
this.$router.push('/home', (route) => {
  ....
},(failure) => {
  ....
})
```

##### 声明式 / 编程式

| 声明式                    | 编程式             |
| ------------------------- | ------------------ |
| `<router-link :to="...">` | `router.push(...)` |

> 当点击 `<router-link>` 时，这个方法会在内部调用，所以说，点击 `<router-link :to="...">` 等同于调用 `router.push(...)`。

##### path 和 params 不能一起使用

由于 `params` 相当于是动态路由参数 `/:id`，所以按照路由的 path 规则来说，**`path` 和 `params` 不能同时使用**。

注：**`params` 只能与 `name` 一起使用**，表示多个 `/:id` 动态参数渲染在同一个 `name` 组件中，并给定 `params` 匹配值。

```javascript
// `params` 不能与 `path` 一起使用
this.$router.push({ path: '/user', params: { username } }) // -> /user
```

##### 路由重复报错问题

> *NavigationDuplicated: Avoided redundant navigation to current location: "/xxx".*的解决方法

```javascript
//**解决 Vue 3.x 引入 promise 后多了resolve, reject两个成功/失败回调而出现的 push 方法问题。 */
//保存下来push方法 将来我们还会用到原push方法进行路由跳转
let originPush = VueRouter.prototype.push;

//接下来我们重写push|replace方法  
//第一个参数location参数像原push方法声明跳转的地方 resolve和reject传递成功与失败
VueRouter.prototype.push = function (location, resolve, reject) {
  if (resolve && reject) {
    //如果成功 调用原来的push方法
    originPush.call(this, location, resolve, reject);
  } else {
    originPush.call(this, location, () => { }, () => { });
  }
}
```

#### replace(location,onComplete,onAbort)

作用：跳转到指定的路径，只是**它在导航时不会向 history 添加新记录，而是替换当前位置的 url **。

> 内部使用 `history.replaceState()` 来实现历史记录的替换。

```javascript
replaceShow(id) {//替换路由
	this.$router.replace('/home');
}
```

也可以给 `$router.push()` 传入 `replace` 属性，实现相同的效果：

```javascript
this.$router.push({ path: '/home', replace: true });
```

##### 声明式 / 编程式

| 声明式                            | 编程式                |
| --------------------------------- | --------------------- |
| `<router-link :to="..." replace>` | `router.replace(...)` |

#### back(n)

作用：返回上 `n` 个路由的历史记录。相当于浏览器的 回退 按钮。

```vue
<button @click="$router.back()">back 回退取出</button>
```

#### go(n)

作用：采用一个整数作为参数，表示在历史堆栈中前进或后退多少步，类似于 `window.history.go(n)`。

```javascript
// 向前移动一条记录，与 router.forward() 相同
this.$router.go(1)

// 返回一条记录，与 router.back() 相同
this.$router.go(-1)

// 前进 3 条记录
this.$router.go(3)

// 刷新
this.$router.go(0)

// 如果没有那么多记录，静默失败
this.$router.go(-100)
this.$router.go(100)
```

#### forward(n)

作用：采用一个整数作为参数，表示在历史堆栈中前进多少步，类似于 `window.history.forward(n)`。

```javascript
// 向前移动一条记录
this.$router.forward(1);
```

### 导航中断检测

默认情况下，`<router-link>` 内部会调用一次 `$route.push()` 进行正常的路由跳转，但少数情况也会因为某些原因被拦截下来导致路由导航失败。如以下情况：

- 在导航守卫 钩子中调用 `next(false)` 中断了这次导航
- 在导航守卫 钩子中抛出了一个错误，或者调用了 `next(new Error())`
- 路由导航重复跳转，即用户已经处在想要导航去的路由页面了

> 当使用 `router-link` 组件时，**这些失败都不会打印出错误**。然而，如果你使用 `router.push` 或者 `router.replace` 的话，可能会在控制台看到一条 *"Uncaught (in promise) Error"* 这样的错误，后面跟着一条更具体的消息。

`vue-router` 为 `push()` 方法提供了检测的方案：

#### catch 检测导航故障

`push()` 方法是一个 Promise，所以可以通过 `catch()` 函数来检测导航的执行过程。

它会返回一个 `failure` 对象，它是一个 `Error` 实例，附带了一些额外的属性。要检查一个错误是否来自于路由器，可以使用 `isNavigationFailure` 函数。

- `isNavigationFailure(failure[, NavigationFailureType]) `：判断是否存在着指定的故障，第二个参数可省略，只判断是否存在路由故障。

> 注：如果返回结果是一个 `undefined` ，则说明导航被成功确认。

```javascript
import VueRouter from 'vue-router'
const { isNavigationFailure, NavigationFailureType } = VueRouter

// 正在尝试访问 admin 页面
const failure = this.$router.push('/admin');

if (failure) { //导航失败
	//辅助工具检查导航失败
	isNavigationFailure(failure);
	//辅助工具检查导航失败原因
	if (isNavigationFailure(failure, NavigationFailureType.aborted)) { //中断检测
		console.log('中断了');
	} else if (isNavigationFailure(failure, NavigationFailureType.redirected)) {
		console.log('重定向了');
	} else if (isNavigationFailure(failure, NavigationFailureType.cancelled)) {
		console.log('未完成导航时取消了');
	} else if (isNavigationFailure(failure, NavigationFailureType.duplicated)) {
		console.log('导航被取消，重复导航');
	}
} else {
	//导航成功
	console.info('导航成功');
}
```

##### NavigationFailureType 属性

它是一个常量，可以帮助开发者来区分不同类型的*导航故障*。主要有如下值：

- `redirected`：在导航守卫中调用了 `next(newLocation)` 重定向到了其他地方。
- `aborted`：在导航守卫中调用了 `next(false)` 中断了本次导航。
- `cancelled`：在当前导航还没有完成之前又有了一个新的导航。比如，在等待导航守卫的过程中又调用了 `router.push`。
- `duplicated`：导航被阻止，因为我们已经在目标位置了。

所有的导航故障都会有 `to` 和 `from` 属性，分别用来表达这次失败的导航的目标位置和当前位置。

## 路由导航守卫

### 介绍

作用：**用于控制某些特定路由路径的访问权限**。

`router.js`  有三个概念：

- `routes` ：**路由管理列表**
- `route`：**具体路由对象**
- `router`：**全局路由管理对象**

实现：通过为**全局 `router`  路由管理者和局部 `route` 路由对象挂载路由导航守卫**来控制某些特定 `route` 的访问权限。

- > 路由导航守卫主要是全局的、单个路由独享的、组件级的三种。

例如：若用户没有登录，直接通过输入 URL 地址访问特定页面的组件，那么需要重新导航到登录页面。

> 相当于一个路由过滤器，也可以用来配置 404 未找到页面。

### router 全局守卫

> 通常定义在组件外，为每个路由跳转所全局共享。

#### beforeEach((to,form,next))

描述：表示**路由即将改变前**触发的**钩子函数**。

`beforeEach` 接收一个回调函数，用以执行 route 导航过程中的一些业务逻辑处理。

```javascript
router.beforeEach((to,form,next) => {
    // ... 路由跳转之前的处理
})
```

##### 参数列表

- **to** ：**即将要进入的目标路由对象 (route)**。

- **form**：**当前导航要离开的路由 (从哪来)**。

- **next('/xxx')**：**放行函数**。这是必须要调用的方法，表示进入下一个指定的路由。

  > router.beforeEach() 表示为一个 Promise，next() 执行后会返回 resolve，表示成功。

  - **`next()`**： ==**直接进入要跳转的目标路由**==。
    - 若全部钩子执行完毕，则导航的状态为 **confirmed (确认的)** 。
  - **`next(false)`**： ==**中断当前的导航**==。 
    - 若浏览器的 URL 改变了(用户手动修改或浏览器后退按钮)，则 URL 地址会被重置为 `form` 路由对象的 `path` 地址。
    - 它会触发 `push(localtion,onComplete,onAbort)`  的 `onAbort` 导航中断监听事件。
  - **`next('/')` 或 `next({path:'/'})` 或 `next({name:'Home'})`** ：
    - ==**重定向到一个不同的路由。当前的导航会被中断，然后进行一个新的导航**==。可以向 `next()` 传入与 `router.push()` 相同的参数。
  - **`next(error)`** ：==**终止导航，同时抛出 Error 实例对象给 router.onError() 注册过的回调函数**==。
    - 可以在 `route.push()` 时用 `catch()`  对 Error 实例进行捕获并处理。

注意：一定要确保在业务逻辑上任何导航守卫中 **`next()` 最终只会被调用一次**。它可以出现多次，但是只能出现在所有 `path` 路径不重复的情况下，否则钩子永远都不会被解析或报错。

##### 示例

> `beforeEach()`  可以用来做路由导航守卫，在每次用户即将要跳转到某个路由时，对该目标路由做出判断，看是否合法【登录验证，乱输入验证，404 验证】，并加以对应的操作

```javascript
router.beforeEach((to, from, next) => {
  if (to.path == '/user') {
    next({ path: '/user/1'});
  } else if (to.path == '/home') {
    next(false); // 会触发 push(location,onComplete,onAbort) 中的 onAbort() 中断监听回调
  } else if (to.path == '/me') {
    next(new Error('不给你访问 Error'));
    /**
     * 1、会触发 push 中的 catch() 导航故障检测
     * 2、会抛出 Error 实例对象给 router.onError()
     */
  } else {
    next()
  }
})
```

##### Maximum call stack size exceeded 栈溢出问题

​	`vue-router` 提供的 **`beforeEach()` 全局前置守卫在每次调用 `next()`  发生路由跳转之后都会重新执行一次**。如果一个路由进入，然而 next() 却还是它本身，又一次发生了重复的导航，持续如此，就导致了栈溢出的问题。

```javascript
router.beforeEach((to,form,next) => {
   if(to.path == '/home') {
       next('/home') //又一次对 /home 进行导航之前的钩子处理 【Maximum call stack】
   } 
});
```

#### afterEach((to,from))

描述：表示**路由改变后**触发的**钩子函数**。

> `afterEach()`  钩子函数通常用来做：当从一个页面跳转到另一个页面时，滚动条会默认处于上一个页面的位置，这时候就可以调用 afterEach() 钩子来改变滚动条的位置为顶部，提升用户体验。

```javascript
router.afterEach((to,form)=> {
    // 路由跳转完成之后，将页面的滚动条定位到顶部
    window.scrollTo(0,0);
});
```

#### beforeResolve((to,form,next))

描述：当 **导航被确认** 时执行，它是导航过程中的最后一关。

​	由于 `vue-router` 从 3.x 之后引入了 Promise，从而具备了 `resolve` 和 `reject` 两个状态，当一个导航执行完毕无误后，会进入到 `beforeResolve()` 钩子，以确保导航无误，之后便将 `vm` 组件实例传递给组件的 `beforeRouteEnter()` 钩子进行处理。

```javascript
router.beforeResolve((to, form, next) => {
  console.log('导航被确认');
  next()
});
```

### route 独享守卫

`route` 的独享守卫主要是注入到单个路由组件内部，对其进行逻辑处理。

#### beforeEnter((to,form,next))

在路由配置中直接定义：

```javascript
const router = new VueRouter({
  routes: [
    {
      path: '/foo',
      component: Foo,
      beforeEnter: (to, from, next) => {
        // ...
      }
    }
  ]
})
```

> 可用于某个特定的路由进行导航处理。

#### 监视 $route

​	当**url 上的 query / params / hash 等参数改变时触发**。即 `$route` 的任何属性被改变时会触发该 `watch`。

```javascript
export default {
    data(){},
    watch: {
        '$route'(to,form){
           // ...对当前路由对象进行检测
        }
    }
}
```

#### 注意点

- **`beforeRouteUpdate()`  和 `watch => $route` 两者同时只会触发其中之一**。
  - 且  `watch => $route` 会触发 `beforeResolve()` 以被确认导航是否正常。
  - `beforeRouteUpdate()` 不会触发`beforeResolve()` 

### 组件内守卫

表示在单个路由组件内注册的导航守卫。

#### beforeRouteEnter(to,from,next)

作用：在==**即将进入当前路由之前**==执行。

​	==**beforeRouteEnter() 守卫内不能访问 this，因为新组件还没被创建**==。不过，你可以**通过传一个 `vm => {}` 回调给 `next()`来访问组件实例**。表示**在导航路由 url 还未被 `comfirm` 确定之前访问组件实例 `this`。 **即 ==**vm == this**==。

```javascript
beforeRouteEnter (to, from, next) {
  next(vm => {
    // 通过 `vm` 访问组件实例
  })
}
```

注意：*`beforeRouteEnter` 是唯一一个可以向 `next()` 传递回调函数为参数的导航守卫。*

> 对于 `beforeRouteUpdate()` 和 `beforeRouteLeave()`  来说， `this` 已经可用了，所以不支持传入 `vm => {}` 回调函数。

#### beforeRouteUpdate(to,from,next)

作用：在**当前路由 URL 被改变，但组件被复用时**调用。

> 例如：对于一个**带有动态参数的路径** /foo/:id，在 /foo/1 和 /foo/2 之间跳转的时候，由于会渲染同样的 Foo 组件，因此组件实例会被复用。而这个钩子就会在这个情况下被调用。

```javascript
beforeRouteUpdate (to, from, next) {
  this.name = to.params.name
  next()
}
```

#### beforeRouteLeave(to,from,next)

作用：在==**即将离开当前路由**==时执行。

> `beforeRouteLeave()` 守卫通常用来禁止用户在还未保存修改前突然离开。该导航可以通过 `next(false)` 来取消。

```javascript
beforeRouteLeave (to, from, next) {
  const answer = window.confirm('你真的想离开吗？您有未保存的更改！')
  if (answer) {
    next()
  } else {
    next(false)
  }
}
```

### 完整的导航解析流程周期

1. `url`改变，导航被触发
2. 在准备离开的组件里调用 `beforeRouteLeave()` 守卫钩子
3. 调用全局的 `beforeEach()` 守卫钩子
4. 在复用的组件里调用 `beforeRouteUpdate()` 守卫钩子
5. 在路由配置里调用 `beforeEnter()`  钩子
6. 解析异步路由组件
7. 在被激活的组件里调用 `beforeRouteEnter()` 钩子
8. 调用全局的 `beforeResolve()` 守卫钩子
9. 导航被确认
10. 触发 DOM 更新
11. 调用 `beforeRouteEnter()` 守卫钩子中传给 `next()` 的回调函数，将创建好的组件实例 `vm` 作为回调函数的参数传入

如图所示：

![](media/完整的导航解析流程.png)

## mode 路由模式

### 背景

SPA 单页面应用在移动互联网时代诞生，它的目标是**不刷新浏览器，而通过感知地址栏的变化来决定内容区域显示什么内容**。要达成这个目标，需要用到前端路由技术，具体来说有两种方式来实现： `hash` 和 `history`，这两种路由模式都会有对应不同的展现方式。

对于 Vue 这类渐进式前端开发框架，为了构建 SPA（单页面应用），需要引入前端路由系统，这也就是 Vue-Router 存在的意义。前端路由的核心，就在于 —— **改变视图的同时不会向后端发出请求**。

在路由配置中，可以通过 `mode`  配置项来切换：

```javascript
export default new VueRouter({
    mode: 'hash', // hash 路由模式
    routes: [{...}]
})
```

### hash 模式

`vue-router` 默认为 `hash` 模式。`url` 体现为 `http://localhost/#/xxx`。

> 说明：Hash 符号 `#` 原本的目的是用来**指示网页中某个锚点所在的位置**，并形成一个快速链接。
>
> 例如 `https://www.example.com/index.html#print`  即代表 `www.example.com` 的 `index.html` 的 `print` 位置，浏览器读取这个 URL 之后，会自动将可视区域滚动到 `print` 位置，通常使用 a 标签的 `name` 属性或者 div 标签的 `id` 属性指定锚点

#### 特点

- 在浏览器的 `url` 后会接一个 **`#`** 作为 `hash` 锚点来模拟一个完整的 URL
- 由于 **hash 改变【锚点变化】不会发送请求，不需要服务端的支持 **，所以当 URL 改变时，页面不会刷新
- **hash 值的改变，都会在浏览器的访问历史中增加一个记录**，因此在开发时，也可以通过浏览器的回退和前进按钮来控制hash的切换
- hash 模式**能兼容到 IE8**

```javascript
export default new VueRouter({
    mode: 'hash', // hash 路由模式
    routes: [{...}]
})
```

#### 实现原理

​	浏览器内部通过 `window.location.hash` 属性能够读取 hash 锚点位置，可以为 Hash 的改变添加 `hashchange` 事件；**每一次改变 hash ，都会在浏览器的访问历史中新增一个记录**。此外，**hash 虽然出现在 URL 地址栏中，但其并不会被包括在 HTTP 请求中，即 `#` 及之后的字符不会被发送到服务端进行资源或数据的查找请求**。`#` 符号是用来指导浏览器动作的，对服务端没有任何效果，因此改变 Hash 并不会重新加载页面。

​	实现原理：==**通过监听 hashchange 事件来实现，查找路由规则，之后前端 JS 把当前 hash 地址对应的路由组件渲染到浏览器中的指定区域进行替换**==。

```javascript
window.addEventListener('hashchange',() => {
    // 监听 hash 变化，点击浏览器的前进后退按钮会触发事件
});
```

​	详解：**通过改变 URL，在不重新请求页面的情况下，更新页面视图，从而动态加载与销毁组件**。简单来说就是，虽然地址栏的地址改变了，但它并不是一个全新的页面，而是之前的页面中某些部分做了修改。这也是 SPA 单页面的特点，其所有的活动都局限于一个 Web 页面中，非懒加载的页面仅在该 Web 页面初始化时加载相应的 JavaScript、HTML、CSS文件，一旦页面加载完成，SPA 不会进行页面的重新加载或跳转，而是利用 JavaScript 动态的变换 HTML，==**默认 hash 模式是通过锚点实现路由以及控制组件的显示与隐藏来实现类似于页面的交互**==。

### history 模式

#### 为什么有 history 模式?

​	首先，hash 本来是拿来做页面定位的，如果拿来做路由的话，原来的锚点功能就不能用了。其次，**hash 的传参是基于 url 的，如果要传递复杂的数据，会有体积的限制**；而 **history 模式不仅可以在 url 里放参数，还可以将数据存放在一个特定的对象中**。

#### 特点

- url 是正常的 `http://yoursite.com/user/id`
- `history`  模式底层利用到 H5 的新特性 **`(pushState() 和 replaceState())`**，只能兼容到 IE 10+
- `history` 模式的 SPA 项目，需要服务端做资源访问的额外配置；否则会出现刷新白屏。
  - 原因是 `history` 模式下，页面刷新时，==**浏览器会向服务器发出对这个地址的请求**==，而这个文件资源又不存在，故报 404。解决方案就是让后端增加一个覆盖所有情况的候选资源：==**如果 URL 匹配不到任何静态资源，则应该返回同一个 `index.html` 页面，这个页面就是你 app 依赖的页面**==

```javascript
export default new VueRouter({
    mode: 'history', // history 路由模式
    routes: [{...}]
})
```

#### 实现原理

> ​	HTML 5 提供了 History API 来实现 URL 的变化，其中主要的有 `history.pushState()` 和 `history.replaceState()` 。这两个 API 可在不进行刷新的情况下，操作浏览器的历史记录。
>
> ```javascript
> window.history.pushState(state,title,url) // 前进到指定的 URL ，不刷新页面
> window.history.replaceState(state,title,url)  // 用传入的 url 替换当前的路由，不刷新页面
> 
> # state: 需要保存的数据，该数据在触发 popstate 事件时，可以在 event.state 里获取
> # title: 标题。基本没用，通常传 null
> # url:   设定新的历史记录 url。新旧 url 的前缀必须是一样的，否则报错。
> ```

- ==**history原理： 利用H5的 history 中新增的 pushState() 、replaceState() 方法和 onpopstate 事件来监听URL变化来实现底层**==

```javascript
window.addEventListener('popstate',() => {
    // 监听浏览器前进后退事件，pushState 和 replaceState 方法不会触发
})
```

​	详解：`history` 模式是通过调用 `history.pushState()` 方法或者`replaceState()` 并且 监听 `popstate`事件来实现的。`history.pushState()`会追加历史记录，并更换地址栏地址信息，但是页面不会刷新，需要手动调用地址变化之后的处理函数，并在处理函数内部决定跳转逻辑；**监听 `popstate` 事件是为了响应浏览器的前进后退功能**。

### base 基路径

描述：代表**整个项目基本的路由请求的根路径**。

> 通常与 `history` 模式配合使用。

```javascript
export default new VueRouter({
    base: '/api/',
    mode: 'history',
    routes: [{...}],
})
```

- `base: '/api/'` ：那么**所有的请求都会在 url 域名后面加上 `/app/`**。如：`http://localhost:8080/app/`。

#### history 模式静态资源配置

由于 `history` 模式会向服务端发送资源的请求，那么就会涉及到服务端资源的位置查找与匹配。而资源怎么放、怎么匹配、url 路由怎么变化都是需要前后端进行统一配置的。这涉及到 `@vue/cli` 的 `publicPath` 、`vue-router` 的 `base` 和 `nginx` 的三个配置项。

- `publicPath` ：**控制静态资源的根访问路径**
- `base`：**控制路由跳转访问的根前缀**，即 url 开头部分
- `nginx`：**控制静态资源放在服务器上的真实位置**，反向代理

最简单的做法：==**publicPath、base、nginx 三者统一**==。

三者都是涉及到一个前端项目在打包完成且放在服务器上某个具体位置后如何访问的问题，主要有目录名、路径等。

#### publicPath 和 base 的区别

- `publicPath`： **表示整个 app 项目的源代码放在服务端的哪个目录位置，会表现在浏览器的 url 地址栏上，代表要请求该域名端口下的某个服务目录下的静态资源**。
- `base`：**表示控制每次发送请求的根路径，不会表现在浏览器的 url 地址栏上。即要请求哪个位置下的静态资源。**。

所以，当整个Web 项目的等静态资源都放在同一个目录位置下时，`publicPath` 和 `base` 要统一设置。**否则 `base` 根据要请求的静态资源而动态设定，`publicPath` 根据整个项目源代码放置的目录位置而设定**。

如图所示：

![](media/publicPath和base的区别.png)

##### 案例

假设服务器上的前端项目名为 `blog`，放在 `/` 根路径时：

`vue.config.js`：

> 实际静态资源路径：`http://localhost:8080/blog/static/js/7.js`
>
> > 设置成 /blog/，就表示绝对地址，在根目录下面的 /blog/ ，访问对应static中静态资源。如果配置 `“./”`，也是可以的，表示相对路径，当前路径下的静态资源，因为 nginx 和 router 配置了相同的，所以对应路径的静态资源肯定能找到。

```javascript
modules.exports = defineConfig({
    publicPath: '/blog/',
})
```

`router.js`：

> 实际路由跳转 ：`http://localhost:8080/blog/serve`
>
> > 路由跳转有统一的前缀，这样就能对应上 nginx 的地址，找到对应的页面。

```javascript
export default new VueRouter({
    base: '/blog/'
    mode: 'history', // hash 路由模式
    routes: [{...}]
})
```

`nginx`：

> 访问 /blog/ 路径时，返回 index.html 文件
>
> > 根目录不一定有 blog，一般会将项目放在统一固定地方，所以反向代理指一下。

```nginx
location /blog/ { 
	alias D:/mySelf/daima/vue/hppm-vue/dist/; 
	# root   html;
	index  index.html index.htm index.jsp;
	try_files $uri $uri/ /html/hppm/index.html;
}
```

更多后端配置案例，可在[官网文档](https://v3.router.vuejs.org/zh/guide/essentials/history-mode.html#%E5%90%8E%E7%AB%AF%E9%85%8D%E7%BD%AE%E4%BE%8B%E5%AD%90)中查找到....

| 类型       | 配置                  | 实际对应地址                                |
| :--------- | --------------------- | ------------------------------------------- |
| publicPath | publicPath:  '/blog/' | `http://localhost:8080/blog/static/js/7.js` |
| router     | base:  '/blog/'       | `http://localhost:8080/blog/servicePackage` |
| nginx      | location /blog/       | `http://localhost:8080/blog/`               |

### fallback 平稳回退

描述：**当浏览器不支持 `history.pushState()` 时，控制路由是否应该回退到 `hash` 模式？**默认为 `true`。

如果**设置为 `false`，则跳转后刷新页面，相当于 SSR （服务端渲染）多页应用**。

应用场景：可用于 IE9 以下环境的 SSR 服务端渲染应用，因为 ==**hash 模式下的 URL 不支持 SSR 服务端渲染**==。

```javascript
export default new VueRouter({
    mode: 'history',
    routes: [{...}],
    fallback: true
})
```

## 滚动行为

描述：在 SPA 单页面项目中，所有的视图都是在同一个 index.html 文件中通过 hash 或 history 改变来控制视图区域的渲染。**当切换到新路由时，想要页面滚动到指定位置或者保持原先的位置**，那么可以通过 `vue-router`提供的 `scrollBehavior` 选项来实现。

### scrollBehavior(to,form,savedPosition)

> 注意：`scrollBehavior` 选项只在支持 H5 新特性的浏览器上可用。

语法：

```javascript
const router = new VueRouter({
  routes: [...],
  scrollBehavior (to, from, savedPosition) {
    // return 期望滚动到哪个的位置
  }
})
```

#### 参数列表

- `to`：跳转的目标路由对象
- `form`：从哪来的来源路由对象
- `savedPosition`：仅当 `popstate` 事件触发【**点击浏览器的 前进/后退 按钮**】时才可用。代表**浏览器原生功能**

#### 返回值

​	`scrollBehavior() `方法**返回一个包含滚动位置信息的对象**，有以下写法：

- 滚动到指定位置：**`{x : number, y : number}`** 
- 滚动到指定元素位置：**`{ selector: string, offset? : { x: number, y: number }}`** 
  - **`selector` ：滚动行为参照的目标，如 to.hash**
  - **`offset`： 滚动到指定元素位置后，x/y 轴的偏移值**
- **{ `behavior:'smooth|auto'` }：表示平滑滚动，默认为 auto**

注：若返回一个如 `null`、`undefined`、`0`、`-0` 等在 Boolean 表示 false 的**falsy** 值 (虚值)，则不会发生滚动。

##### x/y 位置信息

> 让页面滚动到顶部：

```javascript
scrollBehavior (to, from, savedPosition) {
  return { x: 0, y: 0 }
}
```

##### 原生功能

> 直接返回内部给定的第三个参数 `savedPosition`，代表在按下 后退/前进 按钮时，就会像浏览器的原生表现那样：

```javascript
scrollBehavior (to, from, savedPosition) {
  if (savedPosition) {
    return savedPosition
  } else {
    return { x: 0, y: 0 }
  }
}
```

##### 滚动到锚点

```javascript
scrollBehavior (to, from, savedPosition) {
  if (to.hash) {
    return {
      selector: to.hash
    }
  }
}
```

#### 异步滚动

通过返回一个 Promise 异步事件来得到一个异步的位置信息：

```javascript
scrollBehavior (to, from, savedPosition) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve({ x: 0, y: 0 })
    }, 500)
  })
}
```

#### 平滑滚动

在返回的位置信息中提供一个 `behavior` 选项并给定 `'smooth'` 值，表示平滑滚动。

```javascript
scrollBehavior (to, from, savedPosition) {
  if (to.hash) {
    return {
      selector: to.hash,
      behavior: 'smooth',
    }
  }
}
```

## 解析/加密 query 查询参数

`vue-router` 默认提供了对浏览器 url 上 query 查询参数的解析与反解析行为。同时，它也支持在 `router` 配置中提供 `parseQuery()` 和 `stringifyQuery()` 两个方法给我们对 query 查询参数的操作处理进行自定义设定，比如对 `?xx=xx` 查询参数进行加密，后对其解密的一系列行为。

- **`parseQuery()` 和 `stringifyQuery()` 这两个方法会将每次 url 路由的跳转都拦截下来统一对 url 的 query|hash 等明文查询参数进行处理并返回给 route**。类似于 axios 的 interceptor 拦截器

### parseQuery 解密

作用：**解密地址栏 query 参数，它会接收一个内容如 `xxx=xx` 的字符串参数**。

```javascript
export default new VueRouter({
    mode: 'history',
    routes: [{...}],
	//解密
    parseQuery: (query) => {
    	// query: a=123         
    },
	//加密
    stringifyQuery: (obj) => {
    	// obj: {a: 123}
	}
})
```

注意： `parseQuery()` 解密方法**只会解析 `path` 参数** 或 **浏览器刷新时地址栏上的 `?xx=xx` 参数**；**不会对 `query` 属性进行处理**。如：

```javascript
this.$router.push({
    path: '/foo?a=123',
    query: {
        b: 345
    }
})
```

> 以上代码执行时，`parseQuery()` 方法不会对 `query: {b:345}` 进行解析，而是解析 `path: '/foo?a=123'` 中的 `a=123` 字符串，并作为参数传回。
>
> 地址栏：
>
> ```bash
> http://localhost:8081/foo?c3p1R2tZK1AvVENKZTZHRzh3TFhpUT09
> ```
>
> 在刷新后解析的query
>
> ```javascript
> {a: "123"}
> ```

### stringifyQuery 加密

作用： **序列化传入的 query 参数，序列化后在地址栏显示序列化之后的参数**。**它可以接收一个 `obj` 对象参数，表示解密后的内容**。

```javascript
export default new VueRouter({
    mode: 'history',
    routes: [{...}],
    //解密
    parseQuery: (query) => { ... },
    //加密
    stringifyQuery: (obj) => {
    	// obj: {a: 123}
	}
})
```

## VueRouter 成员

`vue-router` 在静态类到构造实例这一过程中注入了相关的一些属性及方法，以提供内部进行操作处理。

### VueRouter 类成员

`VueRouter` 构造函数本身提供的一些静态成员，主要放置一些静态常量，用于进行一些检测处理。

#### 类属性

VueRouter.version

##### VueRouter.START_LOCATION

​	返回一个初始路由对象，即路由开始的地方。可用于在导航守卫中用于区分初始导航。

```javascript
router.beforeEach((to, from, next) => {
  if (from === VueRouter.START_LOCATION) {
    // 初始导航
    console.log('初始导航');
  }
  next()
})
```

##### 



#### 类方法



### VueRouter 实例成员

前面提到，`vue-router` 提供了两个角色概念（`route` 和 `router` ），一个是具体的路由，一个是全局路由管理者。`vue-router` 为方便统一管理全局路由的操作处理，向 `router` 实例中注入了一些成员属性和方法。如下：

#### 实例属性

##### router.app

​	返回一个注入了 `router` 的**根组件实例对象**。常见于 SPA 单页应用。

```javascript
this.$router.app // => Vue {_uid: 0, _isVue: true, __v_skip: true, _scope: EffectScope, $options: {…}, …}
```

##### router.apps

​	返回一个包含多个注入了 `router` 的**根组件实例对象的数组**。常见于 SSR (服务端渲染)多页应用。

```javascript
this.$router.apps // => [Vue,...]
```

##### router.currentRoute

​	返回一个当前路由的 `$route` 路由对象。

```javascript
this.$router.currentRoute // => {name: 'Me', meta: {…}, path: '/', hash: '', query: {…}, …}
```

##### router.options

​	返回一个当前 VueRouter 应用的**路由配置 options  选项**对象。

```javascript
this.$router.options
/**
    fallback: true
    linkActiveClass: "active"
    mode: "hash"
    parseQuery: query => {…}
    routes: [{…}]
    scrollBehavior: (to, form, position) => {…}
    stringifyQuery: obj => {…}
*/
```

#### 实例方法

##### router.resolve

作用：**`$router.resolve()` 会解析传入的一个路由对象配置，然后返回对应的静态 `location` 路由信息对象**。你可以使用这个返回的 `location` 信息来对路由进行额外的操作。

语法：

```javascript
const {location,route,href} = router.resolve(location,current?,append?)
```

它接受 3 个参数：

- `location`：传入要静态解析的 `{path: '/home',query: {...}}` 路由信息
- `current`：当前默认的路由 (通常你不需要改变它)
- `append`：允许你在 `current` 路由上附加路径

返回的静态路由信息如：

- `href`：路由配置`{path: 'xxx'}` 最终解析组成的**路由跳转链接**
- `location`：路由配置`{path: 'xxx'}`**解析的 `$route` 实例对象**。可以分解为 `hash`、`params`、`query` 等路由信息
- `route`：路由`{path: 'xxx'}` **匹配到的路由组件对象**

###### 跳转新窗口

​	`$router.resolve()` 通常可以用来接收要传入的路由，然后打开新窗口。

```javascript
const {href} = this.$router.resolve({path: `/user/${userId}`});
window.open(href, '_blank'); // href: /user/1 打开新窗口跳转
```

##### router.onReady (SSR)

描述：在**`'/'`初始路由导航完成时**被触发调用。它会接收一个 `'/'` 初始导航配置 `route` 路由对象。

> *它可以有效确保 SSR 服务端渲染时，服务端与客户端保持的输出一致。*

```javascript
router.onReady((route) => {
  console.log('完成初始导航', route);
});
```

注：它在 `beforeEach()` 之后执行。

##### router.onError

描述：**全局路由导航失败监听事件**。它会传入一个`callback` 回调，该 `callback` 回调会在路由导航过程中出错时被触发调用。

如以下情形：

- **在路由守卫中抛出 `next(Error)`  时**
- 渲染一个路由的过程中，需要尝试解析一个异步组件时发生错误
- 错误在一个路由守卫函数中被同步抛出，即 `return new Error()`

```javascript
router.onError(failure => { // 全局路由错误监听 
  // failure：抛出的 Error 错误实例对象
  console.log('onError', failure);
});
```

## 嵌套路由的访问机制

当开发一个中后台管理系统的页面时，常常会遇到带有固定导航栏、头部、主体、底部的框架界面。如下示：

![](media/多级路由嵌套.png)

这种固定的骨架页面常常被称为 `Layout 骨架`。这种布局通常是顶部通栏、头部、底部区域是固定不变的或变化很少的，路由切换时变换的是中间的主体部分，为了节省代码编写，便可以通过**多级嵌套路由**的形式来实现这种布局。 

### 原理解释

 **`<router-view>` 对于`router` 路由对象来说就像一个“门”，它携带着一个路由信息先判断当前浏览器 url 是否为这个组件配置的 path 相同（检查自己手上的钥匙是不是匹配），相同的话，它会将当前路由对象 `route` 所代表的组件渲染到进入的 `<router-view>` 区域中**。

**任何组件都可以编写 `<router-view>`，但 `App.vue` 必须写一个 `<rouer-view>` ，表示为“庄园的大门”，这样页面才能正常显示（首先进入大门，才能进入其他房间的门），而其他组件编写的 `<router-view>` 在层级上是基于 `App.vue` 之上进行渲染的**。**其他组件的父子层级关系则是通过 `children`  配置属性来体现的，在每个父路由组件都必须编写一个 `<router-view>` 来提供路由对象所携带的子路由组件进行渲染**，路由的嵌套表现为**层级叠加**。

如图所示：

![](media/嵌套路由访问过程.png)



## 动态路由

### $router.addRoute() 添加路由

### $router.getRoutes() 获取路由

作用：**获取当前页面中注册的所有路由对象**。

```javascript
this.$router.getRoutes()

/*
[
{path: '/pageA', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
{path: '/home', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
]
*/
```

> 包括使用 `$router.addRoute()` 动态添加的路由对象。

```javascript
$router.addRoute({ path: '/home', component: () => import({ template: `<div>123</div>` }) })

this.$router.getRoutes()

/*
[
{path: '/pageA', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
{path: '/home', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
{path: '/home', redirect: undefined, name: undefined, meta: {…}, aliasOf: undefined, …}
]
*/
```

### matcher 重置重复路由

当项目中使用 `router.addRoute()` 动态添加路由时，可能会出现路由重复的问题。为避免报错，需通过新路由对象重新赋值 `matcher` 来重置路由表。

```javascript
const router = new VueRouter({})

export function resetRouter () {
  const newRouter = createRouter()
  router.matcher = newRouter.matcher // the relevant part
}

export default router
```

