# Vue 3.0

## 介绍

Vue 3.0 是 vuejs 开发团队于2020年着手研发的一款新框架，相较于 Vue 2.0 做出了很大的变动，它内部极大优化了底层逻辑，使得Vue应用更快、更便捷。对于语法上也做出了一些改动。Vue 3.0随着两年来的不断更新迭代，如今已经发展成了一线项目中技术选型的首选，重点就在于除了它自身内部底层的优化，同时还完美搭配了 TypeScript 超集语言来构建应用。

它带来的变化主要表现在：

- 性能提升
  
  - 首次渲染更快
  - diff 算法更快
  - 内存占用更少
  - 打包体积变小

- 更好的 TypeScript 支持

- `Composition API` 组合式 API 语法
  
  > 在 Vue 2.x 版本开发较为复杂的组件时，逻辑难以复用，组合式 API 的出现可以较好的解决此问题
  
- **函数式编程思想**：Vue3 内部借鉴了很多函数式编程思想，即通过**一个小函数构建一个功能，并将功能所需的参数暴露给外部使用功能，在函数内部封装作用域**，以此达到**高内聚、低耦合**的作用。Composition API 语法就是很好的实现。

  > ```typescript
  > function useLocalStorage(key: string) {
  >       const setItem = (value: any) => localStorage.setItem(key, JSON.stringify(value))
  >       const getItem = () => JSON.parse(localStorage.getItem(key) || 'null')
  >   
  >       return { setItem, getItem }
  > }
  > ```

相关阅读：

- Vue3 技术文档：https://cn.vuejs.org/
- Vue3 技术集合：https://vue3js.cn/
- Vue3 设计理念：https://vue3js.cn/vue-composition/

### 破坏性语法更新

Vue3.0 的语法大部分是可以对 Vue2.x 进行向下兼容的，但是也有一些Vue2.x 的语法在 Vue3 中被移除了。如下：

- Vue 的实例方法 `$on` 被移除（eventBus 实现不再支持，可使用第三方插件替代）
- 过滤器 filter 被移除（可使用 methods 替代）
- .sync 语法被移除（和 v-model 合并）

## 开始使用

### create-vue

创建一个 Vue3 项目可以通过如下命令生成：

```shell
$npm create vue@latest
```

这个指令会安装并执行 `create-vue` ，它是 **Vue 官方的项目脚手架工具**，在生成过程中会提示一系列项目配置选项。

> 注：`create-vue` 默认以 `vite` 脚手架进行构建。

### devtools 开发工具的安装与配置

注：在 devtools 6.0 之前，Vue2 与 Vue3 的 devtools 不是同一个工具，它们有两个版本，且**不能同时开启，在 `Vue2` 中使用不带 `beta` 的版本，`Vue3` 中则使用带 `beta` 的版本**。

> `beta`：测试阶段的不稳定版本。

![](media/v3/devtools 版本对比.png)

#### 下载、安装

可以在 `https://devtools.vuejs.org/guide/installation.html#chrome` 中选择安装最新版 chrome 插件，**`Vue.js devtools 6.5.0` 同时兼容 Vue3 和 Vue 2 两个版本**。

![](media/v3/devtools 6.5.0.png)

直接进入Google 商店下载 `vue devtools` 稳定版本，并安装到扩展程序，开启“允许访问文件地址” 选项。

![](media/v3/devtools 选项.png)

#### 配置

最最最重要的一步：

- 如果 `vue.config.js` 没有配置 Webapck 的 `exteranls` 打包优化选项，那么 node 默认使用 Vue3 的生产环境来运行服务，此时 `devtools` 默认是不会打开的。

那么可以做如下配置来对环境的动态对比：

`vue.config.js`：

```javascript
chainWebpack: config => {
    config.externals({
      vue: 'Vue'
    });
  }
```

`index.html`：

```html
<div id="app"></div>
<% if (process.env.NODE_ENV==='production' ) { %>
<script src="https://cdn.bootcdn.net/ajax/libs/vue/3.2.47/vue.global.prod.min.js"></script>
<% } else { %>
<script src="https://cdn.bootcdn.net/ajax/libs/vue/3.2.47/vue.global.min.js"></script>
<% } %>
```

此时，浏览器会出现 `development` 开发环境的相关提示：

![](media/v3/development 开发提示.png)

如果这样浏览器还是没有 `Vue` 选项，那么就是 `main.js` 手动配置打开了：

`main.js`：

```javascript
const win = window;

if (process.env.NODE_ENV === 'development') {
  if ('__VUE_DEVTOOLS_GLOBAL_HOOK__' in win) {
    win.__VUE_DEVTOOLS_GLOBAL_HOOK__.Vue = app;
  }
}
```

`main.ts`：

```typescript
const win:any = window

if (process.env.NODE_ENV === 'development') {
    if ('__VUE_DEVTOOLS_GLOBAL_HOOK__' in win) {
        win.__VUE_DEVTOOLS_GLOBAL_HOOK__.Vue = app
    }
}
```



## 脚手架搭建环境

Vue3 的开发环境搭建可以有两种方式：`vue-cli` 和 `vite`。

### vue-cli 方式

1、与搭建 Vue2.x 项目一样，直接 `vue create xxx` 来创建项目。只不过选择的 options 不一样。如下：

```shell
vue create xxx
```

2、 选择 Manually select features

3、 vuex 和 vue-router 进行手动安装

4、 选择 3.x的vue.js版本

5、 Use class-style component syntax？ —>n

6、选择TypeScript处理工具和css预处理器

7、 选择eslint对代码进行检测

8、 eslint检测时机

9、 配置文件的选择

10、 配置是否形成预设

采用 `vue-cli` 脚手架创建的 `Vue3` 项目，目录结构基本上与 Vue2.x 是一致的。

![](media/v3/目录结构.png)

#### vue.config.js

##### defineConfig()

> Vue 3.x ：采用 **`defineConfig()` 工厂函数**来创建一个 `config` 文件，但其中的内容配置是一样的。

```javascript
const { defineConfig } = require('@vue/cli-service')
module.exports = defineConfig({
  transpileDependencies: true,
  lintOnSave: false
})
```

### vite

> Vue CLI 已处于维护状态。

#### 介绍

Vite 是一种新型前端构建工具，能够显著提升前端开发体验。

官网：[https://vitejs.cn/vite3-cn/]()

#### 为什么更推荐使用 `vite`？

**Vue-CLI 的底层是基于 Webpack 工具对项目进行依赖管理、源码转义、压缩等操作，然后套个 Vue 的壳子运行在浏览器上**。

源于 Webpack 的弊端：**在项目一开始启动时，会先经过源码抓取串联、拼接、babel 转编译、压缩等等一系列的工具处理之后，最后整合为浏览器能识别的代码，所以开发阶段每次项目第一次启动时都比较慢，需要加载一段时间才可以正常运行**。

- Webpack 启动流程：

![](media/v3/Webpack启动流程.png)

> Webpack **会先通过 `entry` 入口配置去查找引用的所有 `route` 组件依赖，从组件依赖中查找引用的所有第三方库依赖，以此形成一个依赖树的结构，最后一起将所有 `module` 模块中的代码进行转义（ES6 -> ES5）、压缩、源码抓取拼接等一系列处理操作之后最终合成一个 `Bundle` 资源提供给 `Server` 开发服务器运行在浏览器中**。
> 
> 这样就导致了**开发者在开发阶段必须等待资源加载完成才能启动项目**，虽然**后期提出了`HMR` 模块热更新，但也仅仅面向于中小型项目会有不错的开发体验提升**；如果 `module` 模块依赖数以成千上万计时，就会造成每次启动、更新项目时都会重新打包、解析一遍而导致每次更新都会等待1-2 分钟才生效的糟糕体验，尽管可通过 `cache-loader` 进行优化，但也治标不治本。
> 
> 说白了，Webpack 的引用解析机制导致了它无法很好的应对大型项目那庞大
> 
> 的依赖体系的处理；Webpack 是继 `RollUp`、`Parcel` 之后，一个成熟的构建工具，但由于自身缺陷，所以也可能在未来被其他工具替代。
> 
> 故 Vue-CLI 也随之逐渐被放弃，而转向新生代构建工具-----`vite` 

##### vite 的优势

vite 假设项目都是运行在现代浏览器中，所以它是直接使用 ES6 的 `import/export` 进行依赖管理，而不需要像 Webpack 一样额外将ES6 转义为 ES5 代码。

- vite 启动流程：

![](media/v3/vite启动流程.png)

> vite 是先启动本地开发服务器，在**启动过程中，会根据项目所设定的 `route` 路由进行代码模块分割；之后根据客户端发起的 HTTP 请求中，要获取的目标来查找对应要渲染的组件 `route `以及相关依赖 `module` 模块进行异步按需引入**；在这个过程中，vite 假定 `module` 模块都是 ES6 代码，不需要额外进行处理；如果遇到了 ES5 代码，则额外使用 `ESBuild （Go 语言编写的JS 语言转义器）` 工具将 ES5 代码转义为 ES6 代码，最后由原生 ESM 语法  `import/export` 统一对引用的依赖进行管理。
> 
> 总结有这几个亮点：
> 
> - 根据 `route` 路由对代码进行分割，按需异步引入
> - 支持原生 ESM 模块化语法 （`import/export`）
> 
> 当构建生产版本时，传统浏览器可以通过插件 [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) 来支持，它将自动生成传统版本的 chunk 及与其相对应 ES 语言特性方面的 polyfill。

#### 开始使用

> 注意：    Vite 需要 [Node.js](https://nodejs.org/en/) 版本 14.18+，16+

##### 下载、安装

```shell
npm create vite@latest
```

```yarn
yarn create vite
```

> 该命令会默认下载 `vite`，并执行指令创建 `vite` 项目

##### 选择构建的项目

`vite` 支持构建除了 Vue 之外的多种框架项目，如 `React`、`Svelet`、`Lit` 等等。

![](media/v3/vite 构建指令.png)

##### 目录结构

指令选择完毕，只是创建了对应的文件，还需要手动 `npm i` 安装依赖。

![](media/v3/vite 目录结构.png)

> - `index.html`：渲染入口
>   - 采用 `<script type=module></script>` 的形式支持 ESM 导入导出语法，引入 `main.js` 来构建项目
> - `vite.config.js`：`vite` 项目配置文件
>   - 采用 `defineConfig()` 方法构建整个项目的配置
> - `style.css`：全局样式文件



## 创建一个应用

Vue3 更趋向于原生 JS 的体现，Vue2.x 基本采用的是 `new Object()` 的对象形式来创建，而 **Vue3 则摒弃了 `new xxx()` 的形式**，大量**采用了工厂函数的形式**对其做了封装处理，外部则可以通过**链式调用**来实现更简洁的语法糖，俗称**函数式编程**，目前流行的一种编程实现方式。

### 初始化应用

#### createApp(options)

作用：**创建一个 Vue 实例对象**。

##### 语法

###### browser 环境

> **浏览器环境不支持  `import/export` 的语法，所以可通过 Vue 全局对象来调用 `createApp()` 方法来构建**。作用是一致的。

```javascript
const app = Vue.createApp({
    data(){
        return {}
    }
})
```

`app` 是一个 Vue 实例对象 ( Proxy )，**可同时在一个页面上创建多个 Vue 实例对象，不同的 Vue 实例管理不同节点上的内容输出，以传入的 `data` 状态对象作为媒介**。

###### esm 环境【默认】

> **采用 `import/export` 语法进行初始化，会经过 babel 编译成浏览器能识别的语法。**

```html
<script type="module">
import { createApp } from 'vue'

const app = createApp({
    data(){
        return {}
    }
}) 
</script>
```

> CDN  导入 `esm` 版本：
> 
> ```html
> <script type="importmap">
>     {
>         "imports": {
>             "vue": "https://unpkg.com/vue@3/dist/vue.esm-browser.js"
>         }
>     }
> </script>
> ```
> 
> - **`importmap`： 导入映射表，用于浏览器支持 `import` 按需导入资源到 HTML 文件中；目前只有基于 Chromium 的浏览器支持导入映射表 `importmap`。**

##### data 必须是一个函数

注意：**`createApp()` 创建是一个组件实例，所以 `data` 必须是一个函数体，不同于 Vue2的 `new Vue()` 而是可以直接以对象的形式书写。**

> **因为 `createApp()` 同 `Vue.component()` 一样是创建一个组件，而 `new Vue()`是创建一个全局的实例。**

#### mount(dom)

作用：**将 vm 实例对象挂载到页面中的指定某个 dom 节点容器中。**

```html
<div id="app">
    {{ name }}
</div>
```

```javascript
import { createApp } from 'vue'

const app = createApp({
    data(){
        return {
            name: 'app'
        }
    }
}).mount('#app')
```

```javascript
const app = Vue.createApp({}).mount('#app')
```

> 将 `app` 实例对象挂载到 `#app` DOM 节点容器上，表示为**将 `#app` 节点中的内容输出交由 Vue 进行管理**。**当 Vue 自上而下读取到页面上的 `#app` DOM 节点时，会交由 Vue 来处理该节点内部编写的 `mustache` 指令等相关语法进行特殊处理。其他部分则正常渲染。**
> 
> - **当 App 根组件没有设置 `template` 选项时，Vue 将自动使用 `'#app'` 容器的 `innerHTML` 作为模板**。

##### 多根元素

> **`<template>` 模板中，Vue 3.x 支持多个根组件，Vue2.x 只允许存在一个根组件**
> 
> 当根组件没有设置 `template` 选项时，Vue 将自动使用 `mount(‘#app’)`容器的 `innerHTML` 作为模板。

Vue3：

```html
<template>
  <nav>
    <router-link to="/">Home</router-link>
    <router-link to="/about">About</router-link>
  </nav>
  <router-view/>
</template>
```



#### .use() 挂载

**Vue3 将 `Vue.use()`  改为了 `.use()`的形式来挂载某个插件，即带有 `install()` 方法安装的插件都需要用 `.use()` 进行装载**。

`plugin.js`：

```javascript
import Skeleton from './Skeleton'

export default {
    install(vm) {
        console.log('vm 实例',vm)
        vm.component(Skeleton.name,Skeleton)
    }
}
```

`main.js`：

```javascript
import App from 'App.vue'

import plugin from '@/plugin'

createApp(App).use(plugin)
```

由此可见，Vue3 中无论是 `.vue` 单组件还是 `.js` 带有 `install()` 方法的对象都可以使用 `.use()` 作为第三方包来注册挂载。

- Vue2 的写法：

```javascript
Vue.use(plugin); //注册插件
```

#### 示例

> Vue 3.x：采用了 `createApp()` 工厂函数，内部将引入的 Vue 对象进行一次 `new Vue()` 构建并返回给外部**链式调用**。
> 
> `.mount()` 方法应该**始终在整个应用配置和资源注册完成后被调用**。同时请注意，不同于其他资源注册方法，它的**返回值是根组件实例**而非应用实例。

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'

// createApp() 工厂函数 => 内部实现了 new Vue()
createApp(App).use(store).use(router).mount('#app')
// const app = createApp(App)
// app.use(store).use(...)

// .use() 等价于 Vue.use() 的缩写
// .mount('#app') 等价于 render() => $mount('#app')
```

### Vue3 的差异化

#### 可侦听数组更新

```html
<div id="app">
  {{ arr }}
  <button @click="changeArr">changeArr</button>
</div>
```

前面提到，**Vue2 对于通过索引对数组成员进行更新的这种操作是无法检测到的**：

```javascript
const app = new Vue({
    el: '#app',
    data: {
      arr: [1, 2, 3, 4, 5]
    },
    methods: {
      changeArr() {
        this.arr[0] = 2 // 无法检测到
        this.$set(this.arr, 0, 2) // 必须使用 $set 将该数组索引的成员重置为响应式
      }
    }
})
```

但 **Vue3 得益于 Proxy 的帮助，可以拦截到通过索引对数组成员更新的操作来进行响应式处理**：

```javascript
const app = Vue.createApp({
    data() {
      return {
        arr: [1, 2, 3, 4, 5]
      }
    },
    methods: {
      changeArr() {
        this.arr[0] = 2 // 可以检测到
      }
    }
}).mount('#app')
```

##### 源数组更新方法

不过，还是需要注意：

- 同 Vue2 一致，**只有对源数组发生变化的方法才可以被 `Proxy` 检查到**，如：
  - **`push()`**
  - **`pop()`**
  - **`shift()`**
  - **`unshift()`**
  - **`splice()`**
  - **`sort()`**
  - **`reverse()`**

```javascript
const app = Vue.createApp({
    data() {
      return {
        arr: [1, 2, 3, 4, 5]
      }
    },
    methods: {
      changeArr() {
        this.arr[0] = 2 // 可以检测到
      },
      ope() {
        this.arr.map((item) => '1')
        console.log(this.arr) // Proxy [1,2,3,4,5]

        this.arr.push(6)
        console.log(this.arr) // Proxy [1,2,3,4,5,6]
      }
    }
}).mount('#app')
```

- 对于返回一个数组副本的方法 **（concat\filter\map\slice）**，如果想要**将这个数组副本赋值给一个响应式的数组变量 `reactive`**，可以有如下方式：
  
  > 注意：**`reactvie` 响应式变量不能直接 `=` 赋值，因为 `=`会改变响应式变量的引用，`reactive` 需要保持同一个引用**。
  
  - **通过 `...` 展开运算符**，将数组副本通过 **`push\splice...`** 等改变数组成员的方法进行赋值
    
    ```typescript
    const arr:number[] = reactive([1,2,3,4,5]);
    
    let list:number[] = [6,7,8,9,10];
    
    // 通过 push\splice 结合 ... 展开运算符方法为 arr 响应式变量数组进行扩容
    arr.push(...list); // 往 arr 数组尾部添加成员
    arr.splice(0, arr.length, ...list); // 清空 arr 数组，并赋予新值
    ```
  
  - **如果真的需要 `=` 重新赋值，可以将 `reactive` 响应式成员转为 `ref` 来定义**
    
    ```typescript
    const arr = ref<number[]>([1,2,3,4,5]); 
    // 注意：arr 不能赋予 number[] 类型，因为 arr 应该接受的是 ref<number[]> 类型，若设置为 number[]，则无法使用 .value 获取到 arr 的实例
    
    arr.value = arr.value.concat(...list); // 为 arr 通过 concat 合并一个数组，通过 = 赋值
    ```

#### 不支持 filter

**Vue3 已经移除了 `filter` 过滤器**，同时 `Vue2.7` 版本也准备移除了，所以对于 `filter` 的替换可以使用 `methods` 方法或者 `watch` 监听来弥补。

## API 风格

Vue3 同时兼容**选项式 API**和**组合式** API 的写法。

### options API 选项式 （VOA）

Vue 2.x 中使用的一种开发方式。顾名思义就是 **Vue 预设好各种 option，每个 option 都有固定的位置及相关作用，进行填鸭式开发**。我们在开发时将想用的相关变量、方法放入特定的 option 选项对象中即可。例如 变量一定要放到`data` 中、方法一定要放到`methods`中等等。 当应用大了的时候，就需要上下来回翻找相关的代码，**功能比较分散**。

特点：**所有 `data` 中的属性都会成为响应式的状态，并且暴露在 `this` 中，可通过 `this.xxx` 来引用。**

> Vue2

```vue
<script>
export default {
    name: 'xxx',
    // 响应式状态，会存储到 this 上
    data(){
        return  {
            name: 'App'
        }
    },
    // 更改某些响应式状态及触发更新的函数存放处
    methods: {
        increment(){}
    }
}
</script>
```

### setup(props,context) 混合式

要在组件模板中使用响应式状态，需要在 `setup()` 入口钩子函数中定义并返回。

- **混合式 API 的入口函数，它会在组件实例创建之前被调用，并且可以访问组件的 props、context 等属性。**
- 它是**选项式API 向上兼容组合式API的语法**。即在选项式API（Options API）中集合组合式API语法（Composition API），其中**组合式API的语法存于 setup() 入口函数中**，以用于编写渐进增强的新特性代码，其他不变

> 简单来说，**选项式 API 与 组合式 API 混用时，可以使用 `setup()` 钩子函数。**

特性：

- setup() 钩子函数内编写组合式API语法，如：ref、reactive、computed、watch、watchEffect、onMounted、onUpdated、onUnmounted 等。
- **在 setup() 内通过 `reactive`、`ref` 等组合式API语法定义的响应式变量，需要在函数底部通过 `return` 返回一个作用域对象**，该作用域对象内的响应式变量**会暴露给外部的 `this` 和 `<template>`模板**，否则无法在模板中使用
- **setup() 只能对外输出成员数据，绑定到 this，但不能访问其他选项钩子中的成员。而其他选项钩子函数可以访问 setup() 中 return 返回的任意成员数据。**

#### 语法

- **`setup(){ return {} }`**

```vue
<template>
  <div>
    {{ count }}
    <button @click="add">add</button>
  </div>
</template>

<script>
import { ref } from 'vue'
export default {
  name: 'Job',
  setup() {
    const count = ref(0)
    function add() {
      count.value++
    }
    console.log(this) // undefined
    // count 响应式变量和 add 方法会暴露给组件实例 this 及 template 模板使用。
    return { count, add }
  },
  /**
   * setup() 只能对外输出成员数据，绑定到 this，但不能访问其他选项钩子中的成员。
   * 而其他选项钩子函数可以访问 setup() 中 return 返回的任意成员数据。
   */
  methods: {
    show() {
      console.log(this.count) // 0
    }
  }
}
</script>
```

#### 特点

- `setup()` 是**SFC的一个组件钩子，只能在组件中使用，不能在 `createApp()` 初始化函数中传入**。

- `setup()` 钩子函数是一个新的**option 组件选项**，作为选项API的组件中**组合式API的入口**。

- **比 `beforeCreate()` 生命周期钩子更早执行【组件创建之前】**，**故 `setup()` 钩子函数中不能使用 `this`，`this` 会指向 undefined**。
  
  - 这是因为 **Vue 会在编译前处理 `setup()` 钩子函数中存放的代码**。

- `setup()` 钩子函数**只执行一次**

- 由于 `setup()` 中的 `this` 无法指向组件实例，所以当`data`、`methods` 等选项与 `setup()` 钩子同时使用时，**`setup()` 函数中是无法找到 `data`、`methods` 等组件选项中的成员的**。

#### 注意点

- **Vue 3摒弃了 `beforeCreate()` 和  `created()` 钩子函数，由 `setup()` 继承 `beforeCreate()` 和 `created()` 的功能，前者的代码可以一并放入到 `setup()` 钩子中编写**。
- **`setup()` 钩子的调用发生在 `data()` 、`computed`、`methods` 之前，所以它们无法在 `setup()` 中获取。**

#### 风格区别

- `data` 状态变量

> ```javascript
> data() {
>     return {
>         name: '123'
>     }
> }
> ```
> 
> ```javascript
> const name = ref('123')
> 
> return { name }
> ```

- `methods` 方法

> ```javascript
> methods: {
>     handleClick(){}
> }
> ```
> 
> ```javascript
> function handleClick(){}
> 
> return { handleClick }
> ```

#### props 数据

当外部对组件传入了 `props` 属性数据后，需**先通过 `props` 选项声明**，并**由 `setup(props, context)` 中的 `props` 形参获取**。

```html
<Demo :msg="`hello`"></Demo>
```

```vue
<script lang="ts">
export default {
    name: "Demo",
    props: ['msg'],
    setup(props, context) {
        console.log(props) // Proxy { msg: 'hello' } 
    }
}
</script>
```

#### context 上下文

`setup(props,context)` 中的 `context` 形参表示一个**组件的上下文环境对象**，其中包含了 **`attrs`、`emit()`、`slots`、`expose`** 等属性。用于常见的组件操作。

```vue
<template>
  <SetupApi :msg="`hello`" @setupOpen="setupOpen">
    <div>default slot</div>
    <div slot="head">default slot</div>
  </SetupApi>
</template>

<script setup lang="ts">
function setupOpen(val: unknown) {
    console.log("setupOpen", val);
}
</script>
```

```vue
<script lang="ts">
export default {
    name: "SetupApi",
    setup(props, context) {
        // context: 包含了组件的attrs、插槽、emit 事件等
        context.emit("setupOpen", "hello world");
        console.log(context.slots);
    }
}
</script>
```

### composition API 组合式（VCA）

也叫 `组合式 API`。Vue3 中使用的一种新的开发方式。它的特点是**将一个功能所涉及到的所有东西（变量、方法）都放在一块函数作用域中维护**。比如 功能A 相关的响应式数据都放在一起，这样不管应用多大都可以快速定位到某个功能的所有代码，维护方便，即便功能逻辑复杂，也可以对其进行逻辑拆分处理，**功能比较集中**。

特点：它是函数式编程思想很好的实现，即所有功能都在内部封装好一并暴露给外部，**所有响应式状态都以函数返回的结果组合在一起，可根据模块进行区分，同时 `<script>` 标签会添加 `setup` 属性作为标识**。

核心思想：**直接在函数作用域中定义响应式状态变量，并将从多个函数中得到的状态组合起来处理复杂问题**。这种形式更加自由、灵活。贴合**函数式编程思想**。

注意：

- **`<script setup>` 只适用于 SFC 单文件组件中**。它是 `setup()` 混合式API的语法糖。
- **模板中的表达式和 `<script setup>` 中的代码处在同一个作用域中，可以直接使用**

> > **`setup` 是一个标识，用于告诉 Vue 这里的代码需要在编译前进行一些处理，以便更简洁的使用组合式API**。
> 
> ```vue
> <script setup>
> import {ref,onMounted} from 'vue'
> 
> // 响应式状态
> const count = ref(0)
> 
> // 更新响应式状态的函数
> function add(){
>     count.value++
> }
> 
> // 生命周期钩子
> onMounted(() => {
>     console.log(`mounted`)
> })
> </script>
> ```

对比如图：

![](media/v3/opstionAPi与compositionAPI对比.png)

#### \<script setup> 语法糖

Vue3 对不同类型的组件文件提供了不同的写法，其中 **`setup()` 是针对于 options API  与 composition API  混合式开发时使用的，而若想纯粹使用 composition API，可以使用 Vue 在单文件组件【Single File Component】中提供的 `<script setup>`  语法糖来实现**。

优势：在 `setup()` 函数中手动暴露大量的状态和方法非常繁琐，当使用单文件组件（SFC）时，我们可以使用 `<script setup>` 来大幅度地简化代码。

> 注：**`<script setup>` 是 `setup()` 的语法糖，最终会被编译成 `setup()` 语法。**

`index.vue`：

```vue
<template>
  {{ obj.age }}
  <button @click="increment">add</button>
</template>

<script setup>
import { reactive } from 'vue'

const obj = reactive({ name: 'hkj', age: 23 })

function increment() {
  obj.age++
}

// 自动将 obj、increment 暴露给模板与 this 实例，不需要 return 
</script>
```

#### 获取应用实例

由于 **`setup()` 中无法使用 `this`**，Vue3 推出了替补方案 **`getCurrentInstance()`** 方法，该方法可以**获取组件应用实例状态**来做进一步处理。

##### getCurrentInstance()

```javascript
import { getCurrentInstance } from 'vue'

const { root,attrs,props,slots,refs } = getCurrentInstance()
```

###### root

作用：返回根组件对象。等价于 `this.$root`。

###### attrs

作用：返回根组件的 `attrs` 属性集。等价于 `this.$attrs`。

###### props

作用：返回当前组件接收的 props 属性集。

###### slots

作用：返回当前组件接收的 slot 插槽集。等价于 `this.$slots`。

###### refs

作用：返回当前组件内的所有 `ref` DOM。等价于 `this.$refs`。

```javascript
import { getCurrentInstance, onMounted, ref } from 'vue'

const a = ref(null)

onMounted(() => {
  console.log(getCurrentInstance().refs) // {a: div}
})
```

###### proxy/ctx

相当于 `this` 实例。

```javascript
const self = getCurrentInstance().proxy
const self2 = getCurrentInstance().ctx

let { $,$data,$props,$scope,$attrs... } = self || ctx
// $: 组件对象
```

### 两种风格的使用场景

两种风格都能覆盖大部分的场景，只是同一个底层系统所提供的不同接口而已。

- `options API` ：选项式 API 以**组件实例 `this` 为中心围绕**，将响应式相关的细节抽象出来，并强制按照各种选项来组织代码。更适用于构建简单的应用，写法规则基本上固定死了，只需填鸭式编写应用的功能逻辑代码即可。
- `composition API`：**组合式 API 的核心思想是在函数作用域中定义响应式状态变量，并将从多个函数中得到的状态组合起来处理复杂问题**。功能代码以函数为基点可抽象为多个模块组合起来，以函数式编程的形式开发，更易于维护。这种方式更加灵活且自由。

**特别注意：**

1. 选项式 API 和组合式 API 俩种风格是可以并存的关系 并不是非此即彼
2. 需要大量的逻辑组合的场景，可以使用 Composion API 进行增强

## 响应式系统API

Vue3 提供了 `reactive()` 和 `ref()` 方法来生产符合 Vue 底层渲染规则的响应式状态变量。这两个方法都是 Vue3 库里自带的一个方法，需要通过 `import` 按需引入。

> Vue2/3 的响应式系统区别：
> 
> - **Vue2：只要写入到 `data` 中的都是响应式变量，都需经过响应式处理**
> - **Vue3：分为响应式变量和普通数据变量，响应式变量通过按需引入的 `reactive()` 和 `ref()` 方法包装，普通变量则直接定义。可以择优而选。**

### reactive(obj)

作用：**通过 `reactive()` 包裹的普通变量会具有响应式；会返回一个源数据的 `Proxy` 代理副本对象，它内部封装了 getter/setter 方法用于提供给外部间接操作数据，并会自动追踪响应式变量内部属性的变化，且在变化时触发视图更新** 。

应用场景：适合创建一个**深层嵌套的复杂对象/数组类型**数据，**不能用于基本类型的数据**，如字符串、数字、布尔值等

#### 语法

##### 选项式

- **将创建的响应式状态、方法通过 `return` 暴露给外部使用。**

```vue
<script>
import { reactive } from '@vue/reactivity'
export default {
  setup() {
    // const person = { name: 'jack', age: 13 } // 非响应式

    const person = reactive({ name: 'jack', age: 13 }) // 响应式
    function changePerson() {
      person.name = 'Jack' // Proxy {name: 'Jack', age: 13}
    }

    return { person, changePerson } // 返回响应式变量、方法
  }
}
</script>
```

##### 组合式

- 定义的响应式状态变量、方法外部可以直接使用。

```vue
<script setup>
import { reactive } from 'vue'

const person = reactive({ name: 'jack' })
function changePerson(){
    person.name = 'Jack'
}
</script>
```

##### 为什么用 const 接收？

`reactive()/ref()` 方法返回的都是**源数据的 `Proxy` 代理对象**，**使用 `const` 接收之后便不可以随意对其响应式变量的引用内存地址进行修改；外部也只能通过返回的 Proxy 代理副本对象进行get/set操作，虽然不可重新赋值，但 `const` 却允许对其响应式对象的属性进行修改**。

- 使用 `const` 来定义响应式变量的做法，更像是遵守**数据不可变原理**的准则。 

#### 代理对象 vs 源数据

假设有一个原始对象 `raw` 和一个 `reactive(raw)` 代理对象：

```vue
<script>
import { reactive } from '@vue/reactivity'
export default {
  setup() {
    const raw = { name: 'Jack' }
    const rawProxy = reactive(raw)
  }
}
</script>
```

- `reactive()` 方法返回的是**原始对象的一个 `Proxy` 代理对象**，它们两个之间是**不相等**的：

```javascript
const raw = { name: 'Jack' }
const rawProxy = reactive(raw)

console.log(raw) // {name: 'Jack'}
console.log(rawProxy) // Proxy {name: 'Jack'}
console.log(raw === rawProxy) // false
```

- **只有 `Proxy` 代理对象是响应式的，原始对象并不会触发视图更新**。

#### 单例模式 & 缓存机制内部原理

在 Vue3 内部，规定 `reactive()` 创建的**响应式变量引用必须是唯一性**的，内部源码通过**单例模式**和**缓存机制**来确保**同一个原始对象永远只有一个对应的 Proxy 响应式代理对象**。

> 先看代码：
>
> ```typescript
> const raw = { name: "Jack" };
> const rawProxy = reactive(raw);
> 
> console.log(reactive(raw) === rawProxy); // true
> console.log(reactive(rawProxy) === rawProxy); // true
> ```
>
> 从上面代码可以看出，一个已经被 `reactive()` 函数包装过的响应式变量 `rawProxy`，在与通过 `reactive()` 重新包装过的变量做比较时结果都为 `true`。

这是因为 Vue3 要保证**数据一致性**的原则：

- **同一个原始对象只会有一个对应的 `reactive` 代理对象 Proxy**
- **对已代理的对象再次调用 `reactive` 不会被重复包装**
- **保持原始数据引用一致性原则，避免创建多个重复的代理实例**

##### 内部原理解析

```typescript
const raw = { name: "Jack" };
const rawProxy = reactive(raw);

console.log(reactive(raw) === rawProxy); // true
```

> 内部流程：
>
> 1、`const rawProxy = reactive(raw);`：
>
> ​	第一次调用 `reactive(raw)` 时，**创建一个新的 Proxy 对象来包装原始对象 `raw`，并通过 `WeakMap` 类添加 【原始对象 `raw` : 代理对象 `rawProxy` 】两者的引用映射关系**，以此**缓存这个新的 Proxy 对象**。（**`raw` 引用为键，`rawValue`引用为值**）
>
> > `WeakMap` 是一个**存储 <key,value> 键值对的 Map 类型**。
>
> 2、`reactive(raw) === rawProxy`：【检查缓存】
>
> ​	第二次调用 `reactive(raw)` 时，Vue 会在 **WeakMap 缓存列表中查找是否已经为变量 `raw` 创建过 Proxy**，发现**已经存在**，**返回之前为变量 `raw` 创建过的同一个 Proxy 对象 `rawProxy`**，故两者严格相等。

```javascript
console.log(reactive(rawProxy) === rawProxy); // true
```

> 当**`reactive()` 传入一个已经是 Proxy 类型的变量** `rawProxy` 时：
>
> - `reactive()` 函数**首先会检查传入的对象是否已经是 `reactive` 响应式对象**
> - 如果**是**，**直接返回 `rawProxy` 它本身【自反性检查】**，不会再创建新的 Proxy
> - 所以 **`reactive(rawProxy)` 返回的就是 `rawProxy` 本身**，故两者严格相等。

##### 简单总结

```javascript
// 第一次调用
rawProxy = reactive(raw) // 创建新的 Proxy，并加入 WeakMap 列表缓存

// 后续调用
reactive(raw) // 发现 WeakMap 缓存列表中已经有 raw 变量的 Proxy 代理引用映射，返回同一个 Proxy

// 调用 reactive(proxy)
reactive(rawProxy) // 检测到已经是 Proxy，直接返回它本身
```

##### 相关部分源码解释

Vue3 的 `reactive()` 函数引用一致性机制，可以参照以下简化版的源码实现逻辑：

```typescript
// 检查目标是否已经是响应式对象
function isReactive(target) {
  return target && target.__v_isReactive; // Vue 内部标记
}

function reactive(target) {
    // 如果已经是 reactive 对象，直接返回
    if(isReactive(target)) {
        return target;
    }
    
    // 普遍变量，检查缓存
    const existingProxy = weakMap.get(target);
    // 从 WeakMap 缓存列表中根据传入的变量 target 获取相应的 proxy 代理对象引用
    // 如果存在，代表 target 已经被 reactive() 函数包装过，返回该变量缓存的同一份 Proxy 对象引用
    if(existingProxy) {
        return existingProxy;
    }
    
    // 以上条件都不通过，代表 target 是一个没有被 reactive() 函数包装过的新普通变量
    // 创建并返回一份新的 Proxy 对象，并存入 WeakMap 缓存
    const proxy = new Proxy(target, handlers);
    weakMap.set(target, proxy); // { 原始对象 target 引用【键】 : Proxy 代理对象引用【值】 } 形成映射关系
    return proxy;
}
```

##### 好处

1. **性能优化**：避免重复创建 Proxy 对象
2. **内存管理**：使用 WeakMap 避免内存泄漏
3. **数据一致性**：确保对同一个原始对象的操作都通过同一个代理
4. **避免无限递归**：防止代理嵌套代理导致的问题



#### 浅析响应式实现原理

Vue3 内部的 **`reactive()` 方法是通过ES6 新增的 `Proxy` 代理和 `Reflect`  反射类来实现对一个原生 JS 对象的响应式代理思想**。

实现过程： 

- `Proxy` 会通过 **`new Proxy(data,{})` 创建传入变量的代理对象**，就跟 `Object.defineProperty()` 一样，只不过后者更有优势
- **内部利用 `Reflect` 类重构 `get()`、`set()` 属性方法**
- 之后对外一切的修改操作都会**由 `Proxy` 代理对象拦截并完成处理，不会接触到原始对象**。代理对象可以监听到我们想要对对象做出哪些操作。

示例代码：

```javascript
function reactive(target = {}){
    if(typeof target !== 'object' || target === null) {
        // 不是对象或数组，直接返回
        return target
    }

    // 生成代理配置
    const proxyConf = {
        get(target, key, receiver){
            ...
            Reflect.get(target, key, receiver)
        },
        set(target, key, val, receiver){
            ...
            Reflect.set(target, key, val, receiver)
        },
        deleteProperty(target, key){
            ...
            Reflect.deleteProperty(target, key)
        }
    }
    // 这里的操作等价于 Object.defineProperty(data,{ get(){},set(){}... })

    //生成代理对象
    const observed = new Proxy(target,proxyConf)
    return observed
}
```

从以上代码可以看出，**`Reflect` 类相当于替代了 `Object` 类的对于原始属性的操作，使得 `Object` 类专注做一个数据结构**，为 JS 服务，避免大而全不利于编程。

#### 局限性

##### 只能包装引用类型

1、**`reactive()` 函数不能对基本数据类型（string\number\boolean...）包装，只能包装引用数据类型（对象、数组）**

> 换句话说，`reactive(0)`、`reactive('string')` 是无效的，只会被当成 `let s = 'string'` 的普通变量来处理，而非响应式变量。

```vue
<template>
  {{ message }}
  <button @click="changeMsg">changeMsg</button>
</template>

<script>
import { reactive } from '@vue/reactivity'
export default {
 setup() {
   let message = reactive('HelloWorld')  // 无效、等价于 let message = 'HelloWorld'，非响应式变量
   function changeMsg() { // 视图不会有任何反应
     message = 'Mes'
   }

   return { message, changeMsg }
 }
}
</script>
```

2、以下三种情况会失去响应性：

##### 不能 = 赋值

- **`reactive()` 包装的响应式状态不能通过 `=` 赋值运算符操作，即不可改变它的引用地址**

```vue
<script>
import { reactive } from '@vue/reactivity'
export default {
  setup() {
    const person = reactive({ name: 'jack', age: 13 })
    function changePerson() {
      // person.name = 'Jack'
      person = {} // 无法直接改变变量的引用地址，会报错
    }

    const state = reactive({ age: 0 })
    state = reactive({ age: 1 }) // 上面的引用 ({ age: 0 }) 将不再被追踪（响应性连接已丢失！）

    return { person, changePerson }
  }
}
</script>
```

##### 不能解构

- **不能将响应式状态的属性解构至本地变量**

```javascript
let state = reactive({ age: 0,name: 'Jack' })

// age 失去了响应式连接，变成了一个普通的原始 JS 变量
let age = state.age
age++ // 这个操作不会触发视图更新

// name 失去了响应式连接
let { name } = state
name = 'Switch' // 这个操作不会触发视图更新，也不会影响 state.name
```

##### 不能传递对象属性

- **不能将响应式状态的局部属性传入函数中**

```javascript
const student = reactive({ name: 'Jack', increment: 0 })

function addIncrement() {
    // student.increment 断开了响应式连接
    callSome(student.increment)
}

function callSome(num = 0) {
    num++
    console.log(num) // 1
    console.log(student) // Proxy {name: 'Jack', increment: 0} 不会触发 student 响应式变量的更新
}
```

- **`reactive` 定义的变量不能在 `setup()` 中解构出去**

>  **因为 `reactive()` 要确保数据引用唯一性，解构出去的部分属性会改变引用，故从而失去响应式，可通过 `toRefs()` 来手动转换**。

```vue
<div>
    {{name}} 
    <!--Jack: 可以输出，但是失去了响应性，form.name 变成了一个普通变量 -->
</div>

<script>
import { reactive, toRefs } from 'vue'
export default {
    setup(){
        const form = reactive({ name: 'jack' })

        // return { ...form,name: form.name } // 建议最好不要这么使用
        // 可以使用 toRefs() 将解构出来的普通变量转化为响应式对象
        return { ...toRefs(form) } // form 内的变量具备了响应性
    }
}
</script>
```

##### 总结

- **`reactive()` 返回的响应式对象，只能对属性进行修改、不能传值副本**。

> 因为 Vue 的**响应式系统是通过属性访问进行追踪的**，因此我们必须**始终保持对该响应式对象的相同引用**。意味着我们**不可以随意地“替换”一个响应式对象，因为这将导致对初始引用的响应性连接丢失**。
> 
> 同时`reactive()` 函数借鉴了 React 框架的数据不可变思想，React 框架也是基于数据驱动视图开发的，只不过内部核心思想是**数据不可变**，即**不能通过 `=` 等号赋值运算符去直接改变应用内一个响应式状态的引用地址，而是需要重新创建一个新的响应式状态并返回给它进行修改赋值操作**。

#### ref 和 reactive 结合

当 **`reactive()` 创建的响应式对象中存在 `ref()` 创建的属性**时，那么则**修改外部的 `ref` 会同时影响到 `reactive()` 内的 `ref` 属性**。因为它已经把引用传递给了该响应式对象的内部属性，视为同一份。

```javascript
const item = ref(0)

const obj = reactive({
    name: 'name',
    item: item
})

// 修改 obj.item 和 item.value 都会影响到另外一个 ref 变量
```

#### 工具函数

##### shallowReactive() 浅层响应式

在 Vue3 中，**默认声明的 `reactive` 响应式变量都是深层响应性的，即可以监听深层对象与数组的变化**。

- `reactive()` 方法是返回一个具备**深层响应性**的状态变量。

> Vue 2.x 不可以自动监听数组与深层嵌套对象的变化。

- `shallowReactive()` 方法返回的是一个**浅层响应性**的状态变量。即跟 Vue 2.x 一样的**只有对象顶层成员才会被 Vue 监听到**。

```typescript
const state = shallowReactive({
  name: "Jack",           // 第一层：响应式
  age: 20,                // 第一层：响应式
  author: {               // 第一层：响应式
    name: "王五",         // 深层：非响应式
    info: {               // 深层：非响应式
      city: "北京"        // 深层：非响应式
    }
  }
});
```

###### 更新机制

在 Vue3 中，`shallowReactive()` 的更新机制如下：

- 初次渲染更新：**第一层属性与其他深层嵌套属性会一起更新并渲染到视图。**【第一层 + 深层一起更新 ✓】

  > 此时，**Vue 内部的模板会为每个对象属性都建立响应式依赖追踪的标记**。这个追踪机制是**颗粒度**的，即模板渲染会**为对象中每个属性都建立依赖追踪**。

- 后续更新：

  - **如果在更新了第一层属性数据的同时更新了其他深层嵌套的属性**，那么**深层嵌套的属性会随着第一层属性数据的更新动作而一起更新**。【改第一层 + 深层 → 深层随第一层更新 ✓】

    > 因为**第一层属性数据更新触发了完整的模板渲染过程，Vue 会重新读取所有属性的值并重新建立追踪，所以 Vue 会将整个建立了追踪的对象属性都更新一遍**。

  - 如果**只单独更新了某个深层嵌套属性**，由于其**不具有响应式**，**值会改变，但视图可能不会更新**。【只改深层 → 无效 ✓】

    > 这个更新行为之所以可能无效，是因为**深层嵌套属性的依赖追踪**可能后续因为**低频访问已经被 Vue 内部优化掉**了

###### 标记清理

```
Vue 内部有一个优化机制：标记清理（Mark and Sweep）风格的依赖清理
```

过程：

1、**第一次执行模板渲染会为响应式对象的每个属性都建立响应式依赖追踪的标记；**

2、**到后续，Vue 会根据 `shallowReactive()` 类型的响应式对象内部结构，只留下第一层的响应式依赖追踪，其余深层嵌套属性的依赖追踪标记都会被清理掉**

3、**直到当第一层属性变化触发重新渲染时，深层属性会通过新的访问重新建立依赖**

> 注意：如果改动的**第一层属性数据未赋予新值**，那么连带着的**深层嵌套属性也不会更新**。

如此循环

###### 代码测试

```typescript
// 假设有一个响应式对象如下：
const article = shallowReactive({
  title: "Vue3 响应式原理", // 第一层 （响应式）
  time: "2026-03-11", // 第一层 （响应式）
  // 第一层（响应式）
  author: {
    name: "张三", // 第二层（非响应式）
    age: 18, // 第二层（非响应式）
    address: {
      province: "北京", // 第三层（非响应式）
      city: "北京", // 第三层（非响应式）
      age: 18, // 第二层（非响应式）
    },
  },
});
```

执行如下方法：

```typescript
// 第一次执行
function firstChange() {
  article.author.name = "李四"; // ✓ 生效（依赖还在）
  article.author.age = 10; // ✓ 生效（依赖还在）
}

// 第二次执行（只改深层，同样的值）
function secondChange() {
  article.author.name = "赵六"; // ✗ 可能无效（依赖被优化）
  article.author.age = 20; // ✗ 可能无效（依赖被优化）
}

// 第三次执行（改第一层+深层）
function thirdChange() {
  article.title = "新书名"; // ✓ 触发重新渲染
  article.author.name = "张三"; // ✓ 在这次渲染中生效
  article.author.age = 30; // ✓ 在这次渲染中生效
}

// 第四次执行（改第一层+深层，但是未赋予新值）
function fourthChange() {
  article.title = "新书名"; // ✗ 不会触发重新渲染
  article.author.name = "李四"; // 无效
  article.author.age = 31; // 无效
    
  article.author = { name: "李四", age: 31, address: {} };
  // ✓ 强制改动第一层属性，会触发重新渲染，但由于它存在深层嵌套属性，所以不推荐这么做
}
```

##### isReactive() 类型守卫

作用：检查一个对象是否是由 [`reactive()`](https://cn.vuejs.org/api/reactivity-core.html#reactive) 或 [`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 创建的代理。

```typescript
interface State {
    name: string;
    gender: number;
}

const state: State = reactive<State>({ name: 'Jack', age: 18 });

function checkState<T extends State>(state: T) { // T 类型收窄为 State
  if (isReactive(state)) { // true
    state.count++;
  }
}

checkState<State>(state)
```

#### 为什么解构之后会失去响应式？

首先理解什么是响应式：**当数据变化后，自动更新使用它的地方**【视图】，这个过程就是响应式。

先看 Vue 通过 Proxy 实现变量响应式的基本逻辑：

```typescript
const state = reactive({ name: "Jack" });

state = new Proxy({ name: Jack }, {
    get(target, key) {
        // 1、依赖记录，有人在用这个值
        track(target, key)
        // 2、返回值
        return target[key]
    },
    set(target, key, value) {
        // 1、修改值
        target[key] = value
        // 2、通知：这个属性变了
        trigger(target, key)
        return true
    } 
})
```

- **`track()` ：依赖记录收集**；

  - **依赖：哪个函数在用这个 Proxy 数据，这个函数就是它的依赖**。

  比如如下代码：

  ```typescript
  // 比如这个渲染函数
  function render() {
    // 这里用到了 state.name
    document.getElementById('app').textContent = state.name;
  }
  ```

  > 可以理解：**render() 函数依赖 state 响应式变量，那么 render 这个函数就会作为 state 响应式变量的依赖记录到 Vue 内部统一的记录表中**

  - **依赖记录表**：

  Vue3 内部维护了一个专门用于记录依赖的表，其中**包含了每个 Proxy 响应式变量所依赖的函数**，即谁在用这个 Proxy 属性

  ```typescript
  // Vue 内部有一个巨大的记录表
  const dependencyMap = {
    // 哪个对象
    state: {
      // 哪个属性
      name: [
        // 谁在用这个属性
        render,
        watchFunction,
        computedFunction
      ],
      age: [
        renderFunction,
        anotherFunction
      ]
    }
  }
  ```

  > 当 state.name 属性改变时，就会去 dependencyMap 这个表去找到 `render` 这个函数，并重新执行它。

所以，**当外部通过 `.` 语法去访问 `state.name` 响应式变量属性时，会被 Proxy 的 `get` 函数拦截，并执行函数内部的 `track()` 函数，用于收集依赖记录，最后再返回 `state.name`的值**。

正常的响应式变量访问链条：

```typescript
[访问state.name] → [state Proxy] --(get 拦截)--> [track() 记录依赖] --(返回)--> [值]
        ↑                            ↓
    [你写的代码]                [下次更新时能找到你]

// 当你修改 state.name：
state.name = "John"

// 链条：
[访问state.name] → [state Proxy] --(set 拦截)--> [找到依赖] --(执行)--> [你的代码]
```

也就是说，**响应式的过程其实是一条依赖追踪的链式效果，而要产生响应式效果必须经过 Proxy 拦截，进行依赖记录之后再返回值**。

但**解构的本质是值传递**，相当于**读取 Proxy 某个属性的值赋予了解构后的变量**，这个解构变量**只是一个普通的值，没有 Proxy**

```typescript
// 你写的解构
const { name } = state;

// 实际上等价于
const name = state.name;  // 读取当前值

// 过程：访问 state.name，触发 Proxy get 返回 "Jack"，将 "Jack" 赋值给 name 变量。

// 结果：
console.log(name); // "Jack"（普通字符串）
```

**后续再访问这个变量的时候不经过 Proxy 拦截**，故**无法产生响应式效果**。

解构后的链条：

```typescript
// 解构时
const name = state.name
// 过程：
[state Proxy] --(get拦截)--> [返回 "Jack"] --(赋值)--> [变量 name]

// 此时：
// - 变量 name 就是一个普通字符串 "Jack"
// - 和 state 没有任何关系了

// 后续使用 name
console.log(name)
// 过程：
[name 变量] --(直接读取)--> [字符串 "Jack"]
// 没有经过 Proxy！没有依赖记录！没有响应式！

// 后续修改 name
name = "John"
// 过程：
[name 变量] = "John"
// 这只是修改了一个普通变量，和 state.name 无关！
```

可以理解为：**解构后的变量只是一个普通变量，它本身已经与响应式变量没有关系了，主动断开了响应式依赖追踪的链条，后续访问都只是返回普通的基本值**。

##### toRefs 如何让变量重新具备响应式？

而之所以可以通过 `toRefs/toRef` 重新具备响应式，是因为 **`toRefs()` 其实是返回一个可以建立解构变量和响应式变量的 “连接器”**。

- `const { name } = toRefs(state)`：**会为解构变量 `name` 创建一个 `getter/setter` 拦截器，并在其内部去访问响应式变量 `state.name`**。

  ```typescript
  // toRefs 不是返回值，而是返回"连接器"
  const { name } = toRefs(state);
  
  // 相当于：
  const name = {
    get value() {
      return state.name;  // 每次访问都通过 state
    },
    set value(val) {
      state.name = val;   // 每次修改都通过 state
    }
  };
  
  // 使用时：
  effect(() => {
    console.log(name.value); // 通过 getter → state.name → 有响应式
  });
  
  name.value = "John"; // 通过 setter → state.name → 触发更新
  ```

所以，**`toRefs` 其实是让普通变量 `name` 具备了访问响应式变量 `state.name` 的权限，当外部访问 `name` 时，其实访问的是 `state.name`**，从而**达到重新具备响应式**的效果。

##### 总结

Vue3 会**为每个响应式变量添加 `getter/setter` 拦截函数**：

- **在 `getter` 内部封装了一个 `track()` 依赖收集函数**，用于**将响应式变量所依赖的目标记录到对应的 Map 表**中，每次正常**通过 `.`语法访问响应式变量**时，会**经过 `getter` 函数拦截**，并**执行 `track()` 依赖记录**，后**返回最新值**。
- 同理，**每次改变响应式变量值的时候，会由 `setter` 函数拦截，并通过 `trigger()` 函数通知每个依赖记录表中的依赖函数，让它们拿到最新值，从而实现实时更新**。（如 RenderFunction 会拿到响应式变量最新值去更新视图）

而**解构某个响应式变量**之后，变量是**直接读取响应式变量的值**，通过值传递机制将值赋予解构变量，它**包含的就只是一个基本值，没有 Proxy**；每次**通过 `.` 语法访问解构变量**时，**不会经过 Proxy 拦截**，**自然不会有后续的响应式依赖追踪链条的执行过程，也自然不会有响应式效果**。

- [x] 所以**响应式效果的核心重点**就在于**是否有 Proxy 拦截**。

当通过 **`toRefs()`** 将**普通变量与某个响应式变量连接在一起后**，每次**外部访问普通变量，其实内部访问的是响应式变量**，从而**会经过 Proxy 拦截**，自此**让这个普通变量具备响应式效果**。

> 流程图解：
>
> ```typescript
> // 正常访问链条：
> [你的代码] → [.语法] → [Proxy get] → [track记录依赖] → [返回值]
>     ↑                                            ↓
>     └─────────── [trigger通知更新] ← [setter拦截] ← [修改值]
> 
> // 解构后访问链条：
> [你的代码] → [解构变量] → [直接读取值] → [结束]
>             (没有经过 Proxy)
> 
> // toRefs 后的访问链条：
> [你的代码] → [ref.value] → [getter] → [访问原响应式变量] → [Proxy get]
> ```



### ref()

由于 `reactive()` 方法的种种局限性，Vue3 提供了更好的 `ref()` 方法实现响应式。

#### 语法

作用：**可以创建任意值类型的响应性状态变量**。

```javascript
import { ref } from 'vue'

const str = ref('string')
const bool = ref(true)
const num = ref(0)
const obj = ref({ name: 'Jack',age: 0 })
const arr = ref([1,2,3,4,5])
```

#### 包装/解包

##### 包装

- 创建响应式：**`ref()` 方法会将传入的参数包装为一个带 `value` 显式属性的 `ref` 对象。**即 **`ref()` 函数将普通变量在内部通过 `reactive()` 包装成了响应式变量**。`ref 是 Reflect 的简称`。

```javascript
import { ref } from 'vue'

const message = ref('helloWorld')
```

- 访问和修改：ref() **返回的是一个包含 `value` 属性的对象**，因此需要通过 **`xxx.value` 属性来读取或修改 `ref` 的值**。它是**响应式的**，之后对于**任何值的修改都是对 `value` 属性操作**

```typescript
function changeMsg() {
   message.value = 'HelloWorld'
   console.log(message) 
   // RefImpl {__v_isShallow: false, dep: Set(1), __v_isRef: true, _rawValue: 'HelloWorld', _value: 'HelloWorld'}
}
```

###### 结合 TypeScript

通常情况下，**`ref()` 会根据传入的值进行自动类型推导**，这也是比较推荐的写法。例如：

```typescript
import { ref } from 'vue';

interface State {
  count: number;
}

const state = ref({ count: 0 });  // 自动推断类型
// 或
const state = ref<State>({ count: 0 });  // 显式指定泛型
```

如果一定要严谨的写法，显式声明 `ref()`  变量的类型：

- **`ref()` 返回的是一个 `Ref<>` 类型**，所以需要提前导入 `Ref` 这个类型，并且给响应式变量声明为 **`Ref<类型>`**。

```typescript
import { ref, type Ref } from 'vue'; // 由于 Ref 是一个类型，所以需要 type 关键字标识

interface State {
  count: number;
}

// 对象类型
const state: Ref<State> = ref<State>({
  count: 0,
});
```

##### 解包

`ref()` 的解包机制是 Vue 3 响应式系统中一个非常重要的特性，它让我们在使用 ref 时更加便捷。

描述：**解包**是指自动获取 `ref` 对象的 `.value` 值，而不需要显式地写 `.value`。

###### template 模板中的解包

当 `ref` 响应式变量在 `<template>` 模板中作为**顶层属性**被使用时，它们会被 **"自动解包"**，即**不需要显示调用 `value`**，而是**直接书写变量名**即可。

```vue
<template>
    {{ count }} <!-- count.value = 1 -->

    {{ obj.count }} <!-- obj.count.value = 2 -->

    <!-- 事件处理中也会自动解包 -->
    <button @click="count++">增加</button>  <!-- 直接操作 count -->
</template>
<script>
import { ref } from 'vue'
const count = ref(1)
const obj = { count: ref(1) }
// 若是 ref 对象自己修改值，则需要显式添加 .value
obj.foo.value += 1  // obj.foo += 1 => foo 会被转化为普通属性并 +1 
</script>
```

注意：当结合 TypeScript 使用时，由于**在 `<template>` 模板中会自动解包 `ref()` 变量**，它的**类型也从 `Ref<>` 变为了具体的值类型**，所以如果**编写了一个接收 `Ref<>` 类型的函数在模板中使用时是无效的**，需通过嵌套函数传递类型。

```vue
<template>
 <button @click="setUser(user)">修改用户</button> 
 <!-- 由于 user 已经被自动解包，类型从 Ref<User> 变为了 User，所以无法传递给 setUser 函数使用 -->

 <!-- 需通过嵌套函数传递使用 -->
 <button @click="setUserForUserType">修改用户</button>
</template>

<script setup lang="ts">
import { ref, type Ref } from 'vue'
interface User {
    name: string;
    age: number;
}
    
const user: Ref<User> = ref<User>({ name: 'Jack', age: 18 })

function setUser(user: Ref<User>) {
    user.value.name = 'Tom';
}

// 在 script 中，user 的类型是 Ref<User>
function setUserForUserType() {
    setUser(user)
}
</script>
```

###### 在 reactive 对象中的解包

在 **reactive() 对象**中**存在 ref() 变量成员**时，则该**ref() 变量会被解包**，不需要通过 .value 访问

```typescript
const userRef = ref({ name: "张三", age: 18 });
const userReactive = reactive({
  gender: "男",
  user: userRef, // reactive 对象中的 ref 属性会自动解包
});

console.log(userReactive.user.name, userReactive.user.age); // 直接访问 ref 属性的值，不需要 .value
```

###### 在数组集合中的不解包

**当 `ref` 变量作为 `reactive()` 数组或 Map 集合的成员时，不会进行自动解包**，操作需加上 `.value`属性：

```javascript
const array = reactive([ref('App')])
console.log(array[0].value) // 'App'

const map = reactive(new Map([['count', ref(0)]]))
console.log(map.get('count').value) // 0
```

#### 处理响应性

`ref()` 完美解决了 `reactive()` 方法带来的诸多局限性，例如以下情况并不会像 `reactive()`一样丢失响应性：

- `ref()` 返回的状态变量**可以被 `=` 赋值运算符替换**

```javascript
const obj = ref({ name: 'Jack' })

function change() {
   obj.value = { name: 'Switch' }
}
```

> 注意**：一定是替换 value 属性，否则就是将 obj 的引用地址改变了，那就失去了响应性**

- 通过为**部分对象属性使用 `ref()` 包装可以被解构、传参**

```javascript
const arr = [{ age: ref(1) }, { age: ref(2) }]

function addArrAge({ age }) {
    age.value++
}
```

- 当 ref() 返回的响应式变量**被解构、部分传参时，会失去响应式**，需**使用 toRefs() 重新建立响应式关系**。

```typescript
interface User {
  name: string;
  age: number;
  gender: string;
}
const user: Ref<User> = ref<User>({
  name: "张三",
  age: 18,
  gender: "男",
});

/**
 * 由于 toRefs() 内部是让 userName\userAge 与 user.value.name\user.value.age 建立了响应式关系，
 * 因此修改 userName\userAge 的值，会自动同步到 user.value.name\user.value.age
 */

const { name: userName, age: userAge } = toRefs(user.value);
function changeUserAttr() {
  userName.value = "王五";
  userAge.value = 22;
}
```

#### Ref 内部实现-源码解析

当我们在使用 `ref()` 对基本原始值和对象类型进行包装时可以发现，基本值返回的是原始值，对象类型返回的是 Proxy，但两者都具备响应式；这是因为 `ref()` 函数内部采用的 `RefImpl` 类对两个不同类型的值做了区分处理，使得两者在使用上都具备一致性，减少了使用成本。

##### RefImpl 类

这个类是 Ref 类型内部实现响应式的基类。先看它的简化版源码实现：

```typescript
function toRactive(value) {
    return isObject(value) ? reactive(value) : value;
}

class RefImpl<T> {
    private _value: T; // 存储 Ref 响应式变量的值，用于 getter/setter
    private _rawValue: T; // 存储原始值，用于每次 setter 判断是否更新值
    
    private dep?: Set<ReactiveEffect> = undefined; // 依赖记录容器，用于收集记录该响应式变量的依赖
    
    public readonly __v_isRef = true; // 标记这是一个 ref
	public readonly __v_isShallow = false; // 标记这是一个浅层响应式的 ref
    
	constructor(value: T, __v_isShallow: boolean = false) {
        this.__v_isShallow = __v_isShallow; // 在创建响应式变量时声明它是否为浅层响应式
        
        /* 存储变量的原始值，用于 setter() 判断是否更新值。 */
        this._rawValue = __v_isShallow ? value : toRaw(value);
        
        /*
          存储变量的响应式值：
          	Ref 内部会判断传入的值类型：
          	  - 基本类型值（number\string...）：直接返回原始值
          	  - 对象类型：调用 reactive() 为其进行响应式初始化
          于是，外部访问 ref 变量时，访问基本值就会返回基本值，访问对象就会返回 Proxy，就是因为 Ref 内部的响应式其实是通过 reactive() 来实现的。
        */
        this._value = __v_isShallow ? value : toReactive(value);
    }
    
    get value() {
        track(); // 收集依赖
        return this._value; // 返回响应式值
    }
    
    set value(newVal) {
        if(hasChanged(newVal, this._rawValue)) {
            // 更新原始值（用于下次判断）
            this._rawValue = newVal;
            // 更新内部值（如果是对象则转换为响应式）
      		this._value = this.__v_isShallow ? newVal : toReactive(newVal);
            
            trigger(this.dep); // 触发更新，通知其他使用到的依赖实时更新响应式变量的值
        }
        
        return true;
    }
}
```

由以上代码可以看出，其实 Ref 内部与 Reactive 内部实现比较相似：

##### 理解

每次通过 `ref()` 创建一个响应式变量时：

- 首先会**经过 `new RefImpl()` 类**做一层封装并初始化为它的实例：

  - 它内部封装了 **`_value` 存储响应式值**、`_rawValue` 存储变量的原始值、`__v_isShallow` 存储变量是否为浅层响应式的标记、**`__v_isRef` 标记它是一个 Ref、`dep` 推送通知更新的依赖记录表（Set集合）**

  - 在初次创建时，`new RefImpl()` 类会初始化它的状态：

    - **存储 `ref()` 传递过来的变量原始值给 `_rawValue`**

    - 接着**判断 `ref()` 响应式变量传入的值的类型**，并作出区分处理

      - 如果是**基本类型的值（number\string）**，直接**返回给原始值 `_value` 作为响应式值**

      - 如果是**对象类型的值**，则**由 `reactive()` 函数进行响应式处理，并返回一个 Proxy 对象给 `_value` 作为响应式值**

        > 这是关键的一步，这就是为什么外部访问 Ref 变量时，会出现基本值和 Proxy 的区别所在了。

    ```
    创建 ref
        ↓
    new RefImpl(value)
        ↓
    存储 _rawValue = value
        ↓
    判断 value 类型
        ├→ 基本类型 → _value = value
        └→ 对象类型 → _value = reactive(value) → Proxy
        ↓
    返回实例 { __v_isRef: true, dep: Set(), ... }
    ```

    ![](media/v3/RefImpl 内部解构.png)

- 之后外部通过 `.` 语法**访问 Ref 变量**时，会**由 `RefImpl` 类的 `get` 函数拦截，并执行 `track()` 收集记录函数**，最终**返回最新的响应式值 `_value`**

  ```
  访问 .value
      ↓
  get value()
      ↓
  track(this, 'get', 'value')
      ├→ 检查是否有 activeEffect
      ├→ 有 → 将 effect 添加到 dep
      └→ 无 → 跳过收集
      ↓
  return _value
  ```

- 若外部想要**改变 Ref 变量的值**时：

  - 先**判断传入的新值与旧值是否一致**，若**一致则无需更新，直接返回原值**；若**不一致，代表需要更新，会重新走一遍赋值流程，并调用 `trigger(dep)` 函数，将收集依赖记录表传递给每个依赖这个 Ref 变量的地方，通知它们及时更新响应式变量值**

  ```
  修改 .value = newVal
      ↓
  set value(newVal)
      ↓
  比较 newVal 与 _rawValue
      ├→ 相同 → 直接返回
      └→ 不同 → 更新 _rawValue = newVal
          ↓
          _value = toReactive(newVal)
          ↓
          trigger(this, 'set', 'value')
              ↓
              dep.forEach(effect => {
                  effect.scheduler?.() 或 effect.run()
              })
  ```

  

#### 工具函数

##### toRef(obj,attr) 响应式对象连接

作用：**返回一个对象，该对象会与 `obj.attr` 响应式属性建立响应式关系，从而让该对象具备了响应式，且两者的更新会同步到彼此**。

```typescript
const dic = { title: ref("title") };
const title = toRef(dic, "title"); 
// 将 title 普通变量与 dic.title 响应式变量建立响应式关系，这样 title 也变成了响应式变量

// 由于 title 与 dic.title 建立了关系，所以两者任一改动都会同步给对方。
function addIncrement() { 
  title.value += "1";
  console.log(title); // title1
  console.log(dic.title.value) // title1
}
```

##### toRefs(obj) 响应式对象属性连接

作用：**返回一个对象，该对象会与 `obj` 响应式变量建立响应式关系，从而让该对象具备了响应式，且两者的更新会同步到彼此**。

> 注：参数 `obj`  不能是 `ref()`、普通对象。一般为 `reactive()` 定义的变量。

```javascript
const wrapper = reactive({ num: 0 });
console.log(wrapper);

const wrap = toRefs(wrapper);
console.log(wrap, wrapper); // {num: ObjectRefImpl}  Proxy(Object) {num: 0}

// 当对 wrap.num 作出更新时，会同步到 wrapper.num
function changeWrap() {
  wrap.num.value++;
}
```

> 常用于 `setup()` 中 `return ` 返回一个数组集合，想使用 `...`  聚合运算符却要其数组成员都是响应式的操作：
>
> - **`toRefs()` 方法会递归 `obj` 对象中的属性并将其逐个用 `ref()` 包含一遍转化为响应式变量**，**`...` 扩展运算符解构 `reactive(obj)` 变量时，会使得 obj 变量的属性成员失去响应性**，故需要 `toRefs()` 来逐个递归转化一遍。
>
> ```javascript
> import { reactive, toRefs } from "vue";
> setup() {
>     let obj = reactive({
>       list: [],
>       newS: [],
>       moods: [],
>     });
> 
>     return { ...toRefs(obj) };
> }
> ```
>
> 这样写模板中直接写入 {{ list }} 就可以了 ， 不用 {{ obj.list }}，修改数据的时候还是 obj.list = 'aaa' 

##### isRef(obj) 类型守卫

作用：**检查 `obj` 值是否为 ref 类型**。

```typescript
import { isRef } from 'vue'

const reacNum = reactive({ num: 1 });
const refNum = ref({ num: 1 });

console.log(isRef(reacNum), isRef(refNum)); // false true
```

##### unref(val) 返回原始值

作用：**若传入参数 `val` 是 ref 变量，则返回`.value` 内部值，否则返回 `val` 参数本身**。

>  是 `val = isRef(val) ? val.value : val` 的语法糖

```javascript
const nums = ref(0)
console.log(unref(nums), unref(0)) // 0 0
```

##### shallowRef() 浅层响应式

默认情况下，因为 Ref 变量是经过 `reactive()` 函数进行响应式处理的，所以它是深层响应式的，若想创建一个浅层响应式的 Ref 变量，需通过 `shallowRef()` 函数实现。

> 通常配合 `triggerRef()` 一起使用。

作用：**创建一个浅层响应式 Ref 对象，且只有第一层属性 `.value` 是响应式的，而嵌套属性 `.value.xx` 不是响应式的**。

也就是说：**只有改变 `.value`才会触发更新，而改变 `.value.xx` 不会触发更新**。

```typescript
const state = shallowRef({ count: 0 });

state.value.count = 1; // 不会触发更新

state.value = { num: 0 }; // 会触发更新
```

所以，这个**浅层响应式的视角是 `shallowRef` 这个变量本身，它的第一层属性是 `.value`**，故**只能对 `.value` 作出处理才会触发更新**。

###### 应用场景

- 大型数据可视化展示：

  ​	由于 `ref()` 会深层递归目标对象的所有属性结构来实现响应式，对于处理大型数据的场景中，这无疑很耗费性能；故此，可以通过 `shallowRef()` 来定义这个大型数据的结构，避免不必要的响应式转换，从而提升渲染性能；后续若想更新数据中的嵌套属性，则可以使用 `triggerRef()`来强制更新一次即可，不需要像 `ref()` 那样每次改动都检查更新一遍全部结构。

##### triggerRef(shallowRef) 强制触发浅层响应式更新

由于 `shallowRef()` 的限制，Vue3 推出了 `triggerRef()` 函数，专门用于**手动触发 `shallowRef` 更新**。

核心作用：**当修改了 `shallowRef` 的内部属性但不想替换整个 `.value` 时，强制触发响应式更新**。

```typescript
const state = shallowRef({ count: 0 });

state.value.count = 1; // 经过 triggerRef() 函数的强制更新，state.value.count 就能更新值了

triggerRef(state);
```

注意：**`triggerRef()` 函数需要与更新 `shallowRef` 属性值的代码处于同一作用域中**才有效果。

#### 为什么要出现 Ref 语法糖？

- Vue3 代理对象用的是 Proxy ，Proxy 的问题在于：它的代理目标**必须是「引用类型」**，**「基本类型」无法被代理**。所以 Ref 是为了解决「代理基本类型」而诞生的，这也是为了**让 JavaScript 的数据类型在响应式设计上统一它们的封装行为，后续可方便管理**。

Vue 直接定义了包装对象和默认 value 属性，并封装成统一方法：

```javascript
function ref(val){
    const wrapper = {
        value: val
    }
    return reactive(obj)
}
```

这样的话，把外部传入的值 val 包装到 wrapper 里面，并且属性值都用 `value` 来获取，**统一了包装对象和获取属性「value」值，无论咱写的基本类型是什么，都会被包装起来**，并且指定 value 的值为**「基本类型的值」**。

在做 wrapper 包装函数的时候，还通过 

```javascript
Object.definedProperty(wrapper, '__v_isRef', {
    value: true
})
```

设置了**` __v_isRef` 属性不可枚举，也不可写，默认值为 true**。所以我们后面就可以通过 `__v_isRef` 这个属性来**判断当前数据是不是 Ref** 了。

#### 原理解析

**`reactive()` 方法局限性之一的不能定义基本数据类型是源于 JavaScript 没有针对于所有数据类型的 “引用” 机制**。即*没有类似于 Java 的包装类*。

> **JavaScript  为一个变量赋值了基本数据类型（string、boolean、number...），那么那个变量的值就始终存在于栈内存中，不会随着代码而动态改变值。即不能像 Object 引用类型一样缓存到堆内存中，后期修改只要不改变引用地址，都可以基于堆内存的内容去随意改动**。故 Vue 自己实现了一个 `ref()` 包装方法。

```javascript
let message = 'world'  // => 'world'

let str = ref('hello') // => { value: 'hello' }
```

> 将值封装在一个对象中，看似没有必要，但其实为了**Vue 框架在操作状态的响应式时保证 JavaScript 中不同数据类型变量的行为统一**，这是很必要的操作。因为**在 JavaScript 中，类似于 Number 、String、Boolean 等基本数据类型是通过值传递【栈】而非引用传递【堆】**。
> 
> 可以理解为 >>> Vue 的 `ref()` == Java 的包装类
> 
> 归结原因：**栈指向改变了，所以响应性就失去了，从而不会触发视图更新**。
> 
> 如图所示：
> 
> ![](media/v3/实现 ref() 的原因.png)

### readonly() 只读属性

作用：**将传入的变量深层递归转化为一个只读的 Proxy 代理对象，这个代理对象的属性值都是只读不可写的，一旦为其进行修改操作则会报错**。

#### 语法

```typescript
import { readonly } from "vue";

const state = readonly({
  foo: 1,
  bar: {
    baz: 2,
  },
});

/*
const state: {
    readonly foo: number;
    readonly bar: {
        readonly baz: number;
    };
}
*/

// state.foo = 2 // error
// state.bar.baz = 3 // error
// state.bar = {} // error
// state = {} // error
```

#### isReadonly(obj) 类型守卫

作用：判断传入的参数 `obj` 是否为只读属性。

```javascript
const re = readonly({ name: 'Jack' })
isReadonly(re) // true
```

#### shallowReadonly() 浅层只读

`readonly()` 对响应式变量的操作是深层的；**而 `shallowReadonly()` 函数只有根层级的属性变为了只读，其他子成员还是可写的**。

##### 语法

```javascript
const state = shallowReadonly({
  foo: 1,
  nested: {
    bar: 2
  }
})

// 更改状态自身的属性会失败
state.foo++

// ...但可以更改下层嵌套对象
isReadonly(state.nested) // false

// 这是可以通过的
state.nested.bar++
```

### computed() 计算属性

Vue3 摒弃了 `computed` 选项，而将其转为了 `computed()` 内部函数来按需导入。

语法：**接收一个 `getter` 函数，返回一个计算后的 ref 响应式变量，这个 ref 变量的值会根据其 `computed()`函数中依赖的响应式数据自动更新**。

简单理解：**计算属性是基于响应式数据派生的值**，所以它**本身也是响应式**的。

特性：

- **`computed()` 只会依赖响应式数据，普通数据变化无法触发依赖更新**
- **若 `computed()` 只给了 `getter` 函数，则它默认是只读的，不能直接修改，只能通过修改其依赖的响应式数据来间接修改**

```javascript
import { reactive, computed } from 'vue'

// 源数据
const state = reactive({
  firstName: "张",
  lastName: "三",
  age: 18,
});

// fulleName: 派生数据
const fullName = computed(() => {
  // 注意不要在 computed 中修改依赖的响应式变量值，否则会导致无限循环！
  return state.firstName + state.lastName;
});

function changeName() {
  state.firstName = "李";
  console.log(fullName.value) // 李三
  // fullName.value = '赵四'; // error: fulleName 是只读的属性
}
```

#### 缓存

上面的代码将其写成一个 `function` 方法也是一样的效果，方法与 `computed()` 计算属性的区别就在于：

- **`computed()` 函数返回的 `ref` 值会基于它依赖的响应式变量而缓存**。即**一个计算属性只有在它依赖的响应式变量发生更新时才会重新计算**，意味着只要源不变，无论多少次访问都会返回之前的结果值，而不用像 `{{}}` 方法那样重复执行 `getter()` 函数。

相比之下，方法调用**总是**会在重渲染发生时再次执行函数。

故，`computed()` 计算函数比方法更节省资源。

##### dirty 脏数据标识

原理：由于当响应式变量发生变化时不一定立即就访问计算属性，为了性能考虑，Vue3 **为每个 computed 计算属性内部内部封装了一个 `dirty` 的标记，默认为 `true`，即首次需要计算，这是一个用于后续判断是否重新计算的标记**。

过程：

- **首次访问计算属性时，检测到 `dirty:true ` => 执行计算，缓存计算结果，并设置 `dirty:false`  表示不重新计算，已有缓存**，后续只需要拿取缓存结果即可。

- 之后**当响应式变量发生变化**时，**先标记 `dirty:true` 表示缓存已失效，但不会立即执行计算**，等**下次访问这个计算属性** 时判断：

  - **`dirty: true`** ：表示**缓存失效 → 重新计算 → 更新缓存 → 再次 `dirty = false` → 返回新值**

  - **`dirt: false`**：表示**缓存有效，不需要重新计算，直接返回原值**

以此达到性能优化。

#### setter/getter

**计算属性默认是只读的**。但支持为其设定 **`setter/getter`**，两者都是回调函数类型，**当该计算属性发生某些变化时触发，并执行对应的 `get/set`  操作。**

##### 描述

- **计算属性默认只有 `get()`  方法**，但当有需要时，**可以为计算属性定义一个 `set()`  拦截器，这样计算属性就变成了可读可写的**。

##### get()

作用：当`计算属性`被**`引用`**时，返回该计算属性的值。

注意： **不要在 getter 中做异步请求或者更改 DOM**！

```javascript
import { computed } from 'vue'

const fullName = computed({
  // getter
  get() {
    return firstName.value + ' ' + lastName.value
  }
})
```

##### set(value)

作用：**监视**`计算属性`的属性值变化，一旦发生改变，立即触发 `set()` 回调函数，并传入 新值 `value` ，作出相应处理。

```javascript
const firstName = ref("John");
const lastName = ref("Doe");

// get/set：设定 info 计算属性为可读写的
const info = computed({
  // 返回 info 的计算属性值
  get() {
    // 注意：不要在此处编写DOM操作！
    return firstName.value + " " + lastName.value;
  },
  // 监视计算属性的变化，一旦变化，就执行 set 函数，并传入新值 newVal
  set(newVal) {
    // 当修改 info 计算属性的值时，修改 firstName 和 lastName 的值
    [firstName.value, lastName.value] = newVal.split(" ");
  },
});

// 改变 info 计算属性的值，会触发对应 setter 函数
function changeInfo() {
  info.value = "Tom Jerry";
}
```

> 当 `firstName` 或者 `lastName` 被更新，则会调用 `fullName` 的 `setter` 并返回 `getter` 的计算结果。

#### 无法获取异步值

- **`computed()`计算属性的值是页面一开始渲染便计算引用的，所以无法直接获取异步请求的值**。
  - 可用 `watch()/watchEffect()` 来弥补

#### 内部依赖关系原理

假设有以下代码：

```typescript
const fullName = computed(() => state.value)
```

在 Vue 内部：

- `fullName` 计算属性的值依赖于 `state` 响应式变量 => **`fulleName` 依赖于 `state`**
- **`state` 响应式变量的 `track()`依赖收集器会添加 `fullName` 这个依赖记录** =>  **`fullName` 是 `state` 的依赖项 (dependent)**

内部逻辑：**`state` 响应式变量会添加对 `fulleName` 计算变量的依赖追踪，当 `state` 响应式变量发生更新时，会触发 `trigger()` 函数通知 `fullName` 这个依赖项，`fullName` 收到通知后会重新计算并实时更新值**。从而达到响应式变量变化时，会自动触发计算属性的值更新的缓存效果。

类比理解：

- **你（fullName）** 关注 **天气数据（state）**
- **天气数据（state）** 记录了关注它的人（你）
- 当天气（state）变化时，系统会**通知你（fulleName）**更新

##### 内部实际执行流程

```typescript
const state = ref('hello');

const fullName = computed(() => state.value);

// 1、首次访问 fullName.value
console.log(fullName.value);
/** 执行流程：
1、调用并执行 fullName 的 getter 函数，发现要访问 state.value
2、访问 state.value，被 state 所属父类 RefImpl 的 getter 拦截器拦截下来
3、RefImpl.getter 函数内部会执行 `track()` 函数将当前 fullName 的 effect 添加到依赖记录表 dep 中；表示 state 有一个 fullName 这个计算属性的依赖项。
4、返回计算结果（state.value） 给 fullName
*/

// 2、修改 state 响应式变量
state.value = 'world';
/** 执行流程：
1、调用 state 的 setter
2、state 的 setter 遍历 dep 依赖记录表，找到 fullName 的 effect
3、执行 fullName 的 effect，先通过 dirty:true 标记为需要重新计算
*/

// 3、再次访问 fullName.value
/** 执行流程：检测到 dirty: true，重新运行 getter 函数，拿到最新的响应式变量结果 'world' 返回。
*/
console.log(fullName.value); // 'world'
```

流程如图：
<img src="media/v3/响应式变量与计算属性的依赖更新关系.png" style="zoom:60%;" />

#### onTrack & onTrigger 

Vue3 中，`computed()` 计算属性函数额外提供了 **`onTrack()`** 和 **`onTrigger()`** 钩子函数，用于**计算属性变量在初始化/后续追踪响应式数据依赖时的回调处理**。

语法：**只能在 `computed()` 只提供了 `getter` 函数的情况下定义**。

- **`onTrack(e)`**：**当计算属性被响应式变量追踪为依赖时调用，传入一个追踪其依赖的响应式变量的集合**。
- **`onTrigger(e)`**：**当计算属性的响应式变量依赖发生变化时调用（计算属性更新时），传入一个追踪其依赖的响应式变量的集合**。

```typescript
const width = ref(0);
const height = ref(0);

const volume = computed(() => `${width.value} | ${height.value}`, {
  // 在 volume 首次定义时会执行一次。
  onTrack(e) {
    console.log("onTrack", e);
    // 第二次 setVolume 执行后，onTrack 会于 onTrigger 之后再执行一次。
    // onTrack {effect: ComputedRefImpl, target: RefImpl, type: 'get', key: 'value'}
  },
  onTrigger(e) {
    console.log("onTrigger", e);
    // onTrigger {effect: ComputedRefImpl, target: RefImpl, type: 'set', key: 'value', newValue: 1, …}
  },
});

function setVolume() {
  width.value++;
  height.value++;
  console.log(volume.value);
}
```

注意：**`onTrack()` 和 `onTrigger` 只能在开发环境下使用，生成环境会被自动移除**。



### watch() 监听器函数

作用：**实时监听响应式数据变化，并执行相关的回调函数（副作用处理）**。

#### 语法

`watch()` 默认是懒侦听的，即当监听的响应式变量 `params`发生变化时，才会执行回调函数。

- **`params`：监听的目标**
- **`(newVal,oldVal) => {}`：`params` 改变时触发回调函数（副作用），传入 `newVal` 新值 和 `oldVal` 旧值**
- **deep: **
  - **true 开启深度监听**
  - **1/2/3...：监听到第 n 层属性**

- **immediate：初始化完成后，立即执行一次回调函数**
- **once: true/false 只监听一次**
- **onTrack/onTrigger：调试器依赖函数，与 `computed`的作用一致**
- **flush：调整回调函数的刷新时机**

```javascript
watch(
    params,
    (newVal,oldVal) => {},
    { deep: Boolean, immediate: Boolean, once: Boolean, flush: 'post', onTrack: Function, onTrigger: Function }
)
```

#### 使用场景

`watch()` 根据不同的类型值有不同的写法：

```javascript
import { ref, watch } from 'vue'
```

##### 响应式数据类型

###### 对象整体

若监听的是**一整个响应式变量的数据变化**，则**直接传入变量名**即可。 **`ref/reactive` 使用一致，`ref` 变量在 `watch()`中会自动解包**。

```javascript
const count = ref(0);
watch(count, (newVal, oldVal) => {
  console.log(`count changed from ${oldVal} to ${newVal}`);
});

const person = ref({ name: "jack" });
watch(
  person,
  (newVal, oldVal) => {
    console.log(newVal);
  },
  { deep: true }, // 监听复杂对象类型时，需要设置 deep 为 true
);

function changeName() {
  person.value.name = "rose";
}

const form = reactive({ title: "reactive", num: 100 });
watch(form, (newVal, oldVal) => {
  console.log(`form changed from ${oldVal} to ${newVal}`);
});
```

###### 具体属性

若监听的是**响应式对象中的某个具体属性**，则需要使用 **`()=>` `getter` 函数获取到具体属性值（不能使用 deep）**，才能监听。

```javascript
// ref-需手动解包
watch(
  () => person.value.name,
  (newVal, oldVal) => {
    console.log(`person.name changed from ${oldVal} to ${newVal}`);
  },
);

// reactive
watch(
  () => form.title,
  (newVal, oldVal) => {
    console.log(`form.title changed from ${oldVal} to ${newVal}`);
  },
);
```

##### 计算属性

```javascript
const firstName = ref("Hello");
const lastName = ref("World");

const fullName = computed(() => firstName.value + lastName.value);
watch(fullName, (newVal, oldVal) => {
  console.log(`fullName changed from ${oldVal} to ${newVal}`);
});
```

两者是等价的：

> **可使用 `watch()` 监听 2 个响应式变量的计算结果值【使用一个 `getter` 函数接收】。当其中一个变量的值更新时，则会触发 `watch()` 的回调函数。**

```typescript
watch(
  () => firstName.value + lastName.value,
  (newVal, oldVal) => {
    console.log(`fullName changed from ${oldVal} to ${newVal}`);
  },
);
```

##### 同时监听多个

当监听**多个数据源**时，需使用**数组包裹**，且**回调函数接收两个数组，数组中是每个数据源的新值/旧值**【根据**声明监听的变量顺序一一对应**】。

```typescript
const firstName = ref('hello');
const lastName = ref('world');

watch(
  [firstName, lastName],
  ([newFistName, newLastName], [oldFirstName, oldLastName]) => {
      
  },
  { immediate: true }
)
```

#### flush 执行时机

`flush` 是 Vue 3 中 `watch` 和 `watchEffect` 的一个重要选项，用于**控制回调函数的执行时机**。

##### pre 组件更新之前执行

默认情况下，**`watch()` 和 `watchEffect()` 中的回调都是在组件更新之前被调用【`onBeforeUpdated()` 钩子之前】，这意味着你在监听器回调中访问的 DOM 是被 Vue 更新之前的状态**。

原因：**当组件发生视图更新时，Vue 内部会采用最科学的计算方式将每个视图刷新请求都合并成一个个 `tick`子任务；由于每个 `tick` 子任务都会刷新一次视图，极其消耗性能，故 Vue 最终只会执行一次（类似于防抖机制）。`updated()` 和 `watch()` 中的回调都是事件函数，Vue 会将它们都放入执行队列中，但默认会先执行 `watch()` 回调，故会获取到更新执行的 DOM** 。

*Vue 2其实也是这种机制，Vue 2使用 this.\$nextTick()去获取组件更新完成之后的DOM，在watchEffect里就不需要用this.$nextTick()*

> 如：
>
> ```javascript
> const arr = ref([1, 2])
> 
> watch( arr, () => { console.log('watch', document.getElementById('div')?.textContent) }, { deep: true })
> 
> onBeforeUpdate(() => { console.log('beforeUpdate')})
> onUpdated(() => { console.log('updated')})
> 
> /* 依次输出结果：
> watch undefined
> beforeUpdate
> updated
> */
> ```

##### post 组件更新之后执行

若想要**访问 Vue 更新之后的 DOM 元素** ，**可指定 `{ flush: 'post' }`  参数，表示 `watch()` 回调在 `onBeforeUpdate()` 之后执行**。

```typescript
watch(arr,() => { console.log('watch', document.getElementById('div')?.textContent) }, { deep: true, flush: 'post' })

/* 依次输出结果：
beforeUpdate
watchEffect [DOM]...
updated
*/
```

> 作用：类似于 `this.$nextTick()`。

##### sync 同步执行

表示**同步执行**，即响应式数据变化后立即执行回调。具有较大风险，不推荐使用。

##### 执行时机

```
// 数据变化时的执行流程
count.value = 1
         ↓
    ┌────────────────────┐
    │ 1. sync 立即执行回调  │ ← 同步执行，立即触发
    └────────────────────┘
         ↓
    ┌────────────────────┐
    │ 2. 组件开始更新     │
    └────────────────────┘
         ↓
    ┌────────────────────┐
    │ 3. pre 执行回调      │ ← 组件更新前
    └────────────────────┘
         ↓
    ┌────────────────────┐
    │ 4. 更新 DOM         │
    └────────────────────┘
         ↓
    ┌────────────────────┐
    │ 5. post 执行回调     │ ← 组件更新后
    └────────────────────┘
```

##### 使用情况

- 90% 的情况使用默认的 `flush: 'pre'`
- 需要操作 DOM 时使用 `flush: 'post'`
- 只在确实需要**立即同步更新**其他响应式数据时使用 `flush: 'sync'`

#### onCleanup 清理副作用

`onCleanup` 是 Vue3 中用于**处理副作用清理的核心机制**，它**作为 `watch` / `watchEffect` 中回调函数的第三个参数提供**。

```typescript
watch(count, (newVal, oldVal, onCleanup) => {})
```

> `onCleanup` 其实内部就是通过 **`onWatcherCleanup(fn, false, effect)`** API 注册了一个副作用清理函数。

##### 什么是副作用？

副作用即指会对外部环境产生影响的操作，如下：

```typescript
// 异步请求
fetch('/api/data')  // 网络请求副作用

// 定时器
setTimeout(() => {}, 1000)  // 时间副作用

// DOM 操作
document.querySelector('.element')  // DOM 副作用

// 事件监听
window.addEventListener('resize', handler)  // 事件副作用

// 控制台输出
console.log('message')  // I/O 副作用
```

清理副作用可以

1、避免内存泄漏

2、统一管理异步操作的取消和清理

3、防止竟态条件，确保只有最新的结果被使用

##### 什么时候需要用到？

当 `watch()` 中包含有如下操作时，需要用到 `onCleanup` 清理副作用：

1、有**异步操作**（fetch, setTimeout, setInterval）

2、添加了**全局事件监听**（addEventListener）

3、创建了**外部资源**（WebSocket, 图表实例）

以上这些情况是必须要使用 `onCleanup` 及时清理副作用，保证每次运行时的准确性；其他情况如同步操作、简单DOM操作则并不需要。

##### 执行机制

**在 `watch()` 首次执行时会先注册`onCleanup`，等下一次再次触发 `watch()` 时，则会执行上一次注册的 `onCleanup` 回调函数执行相关的副作用清理代码**。

示例：

```typescript
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newVal, oldVal, onCleanup) => {
  console.log(`开始执行: ${newVal}`)
  
  // 注册清理函数
  onCleanup(() => {
    console.log(`清理函数执行: ${newVal}`)
  })
  
  console.log(`结束执行: ${newVal}`)
})

// 执行顺序演示
count.value = 1  
// 输出: 开始执行: 1
// 输出: 结束执行: 1

count.value = 2  
// 输出: 清理函数执行: 1  ← 先执行上一次的清理
// 输出: 开始执行: 2
// 输出: 结束执行: 2

count.value = 3  
// 输出: 清理函数执行: 2
// 输出: 开始执行: 3
// 输出: 结束执行: 3

// 组件卸载时，会执行最后一次的清理函数
// 输出: 清理函数执行: 3
```

图解：

```
第一次触发 watch
┌─────────────────────────────────────┐
│ watch 回调执行                       │
│ ├─ 注册清理函数 A                   │
│ └─ 执行主要逻辑                      │
└─────────────────────────────────────┘
           ↓
第二次触发 watch
┌─────────────────────────────────────┐
│ 1. 执行清理函数 A（上一次注册的）    │
│ 2. watch 回调执行                    │
│    ├─ 注册清理函数 B                 │
│    └─ 执行主要逻辑                   │
└─────────────────────────────────────┘
           ↓
第三次触发 watch
┌─────────────────────────────────────┐
│ 1. 执行清理函数 B（上一次注册的）    │
│ 2. watch 回调执行                    │
│    ├─ 注册清理函数 C                 │
│    └─ 执行主要逻辑                   │
└─────────────────────────────────────┘
           ↓
组件卸载
┌─────────────────────────────────────┐
│ 执行清理函数 C（最后一次注册的）     │
└─────────────────────────────────────┘
```

出于这个机制，我们可以假设以下使用场景：

##### 使用场景

- 竞态条件：

假设页面有一个搜索框，通过 `watch()` 监听这个搜索框的输入并发送相关的搜索请求；当用户不断输入时，通常会先发送一个请求A（搜索 'a'），紧接着发送第二个请求B（搜索 'ab'），若此时请求B的速度快于 请求A，则请求B会先返回结果并显示在页面上，但随后请求A的结果也返回了，则会覆盖请求B的结果显示在页面上，导致搜索框是 `ab`（请求B），但显示的却是搜索`a` （请求A）的结果。

```typescript
const keyword = ref('')
const results = ref([])

// ❌ 没有清理的代码
watch(keyword, async (newKeyword) => {
  // 请求1: 输入 "a" → 慢请求（2秒）
  // 请求2: 输入 "ab" → 快请求（1秒）
  const response = await fetch(`/api/search?q=${newKeyword}`)
  const data = await response.json()
  
  // 问题：请求2先返回，显示 "ab" 的结果
  // 然后请求1返回，覆盖为 "a" 的结果 ❌
  results.value = data
})

// ✅ 有清理的代码
watch(keyword, async (newKeyword, oldKeyword, onCleanup) => {
  let cancelled = false
  
  onCleanup(() => {
    cancelled = true  // 标记为取消
  })
  
  const response = await fetch(`/api/search?q=${newKeyword}`)
  const data = await response.json()
  
  // 只有未被取消时才更新
  if (!cancelled) {
    results.value = data
  }
})
```

- 内存泄漏：

```typescript
// ❌ 没有清理，导致内存泄漏
watch(shouldWatch, (enabled) => {
  if (enabled) {
    // 每次 enabled 变为 true 都会添加新的监听器
    window.addEventListener('resize', handleResize)
    // 但从不移除，导致内存泄漏
  }
})

// ✅ 正确清理
watch(shouldWatch, (enabled, old, onCleanup) => {
  const handleResize = () => {
    console.log('窗口大小改变')
  }
  
  if (enabled) {
    window.addEventListener('resize', handleResize)
  }
  
  onCleanup(() => {
    window.removeEventListener('resize', handleResize)
  })
})
```

> 每次 `watch()` 触发都会建立一个事件监听器，则在每次触发回调后，销毁上一次建立的事件监听器，防止内存泄漏。

- ...

#### 手动控制监听器

Vue3.5之后，**`watch()` 监听器函数会返回一个对象**，该对象包含 **`pause` 、`resume`、`stop`** 三个函数，可以通过解构获得，分别代表**暂停、重启、停止**三个作用，可供我们灵活选择 `watch()` 的工作时机。

##### pause 暂停监听

作用：**暂停期间不管`watch`监听的响应式变量如何改变，它的回调函数都不会触发**。

##### resume 恢复监听

作用：**恢复 `watch` 监听，此时会主动执行一次 `watch`的回调函数。**

##### stop 永久停止

作用：**永久停止 `watch` 监听，将 `watch()` 回调从监听的响应式变量的订阅者集合中删除，后续无论如何改变响应式变量值，都不会触发 `watch`回调 **。

```typescript
const step = ref(0);

const { pause, resume, stop } = watch(step, (newVal, oldVal) => {
  console.log(`step changed from ${oldVal} to ${newVal}`);
});

// pause(); - 暂停监听
function pauseHandle() {
    pause()
}

// resume(); - 恢复监听
function resumeHandle() {
    resume()
}

// stop() - 停止监听
function stopHandle() {
    stop()
}

// 只需要 stop
const unWatch = watch(step, (newVal, oldVal) => {
  console.log(`step changed from ${oldVal} to ${newVal}`);
});

unWatch(); // 执行 stop
unWatch = null; // 及时释放
```

###### 注意点

在Vue3中，同步代码创建的 `watch()` 监听函数会自动绑定到所属宿主身上，随着组件的销毁而销毁。但**若 `watch()` 是放置在 `setTimeout()` 这样的异步任务中时，则无法绑定宿主组件，必须手动关闭监听器，以防内存泄漏**。

```vue
<script setup>
import { watch } from 'vue'

// 它会自动停止
watch(count, () => {})

// ...这个则不会！
setTimeout(() => {
  watch(count, () => {})
}, 100)
</script>
```



### watchEffect() 自动监听

作用：**传入并立即运行一个 `effect()` 依赖函数，并将该函数内所使用到的所有响应式变量都声明为依赖项，当依赖项发生变化时则执行该回调函数**；，适用于**多个响应式变量同时监听并易于维护**的需求场景。也不需要传入 `deep、immediate` 属性。【 **`watchEffect` 默认 `immediate: true`** 】

#### 语法

```javascript
watchEffect((onCleanup) => { // onCleanup 副作用清理函数
    /* 当这里引用的响应式变量发生更新时，执行该回调函数 */
})
```

> `watch()` 函数只会追踪明确传入的某些响应式变量，而不会关心回调函数中的内容。而当一个场景需要监听多个响应式变量的变化时，`watch()` 维护的代码会比较繁琐。如下：
>
> ```javascript
> import { ref, watch } from 'vue'
> 
> const count = ref({ num: 0 })
> const data = ref(null)
> 
> watch([() => count.value.num], async (newVal) => {
> if(newVal > 0){
>  const res = await fetch('http://xxx')
>  data.value = await res.json()
> }
> }, { deep: true, immediate: true })
> ```
>
> 如上代码的功能是指：当 `count.value.num` 更新时，请求一次接口并及时更新 `data`。
>
> 可以使用 `watchEffect()` 函数来简化代码：
>
> ```javascript
> watchEffect(async () => {
>     if(count.value.num > 0){
>         const res = await fetch('http://xxx')
>         data.value = await res.json()
>     }
> })
> ```
>
> 看上去 `watchEffect()` 函数的代码变得很简洁了。
>
> 说明：**`watchEffect()` 会自动追踪 `count.value.num` 作为响应式依赖，每当 `count.value.num` 变化时，回调会再次执行**。有了 `watchEffect()`，我们不再需要明确传递一个响应式变量作为源值。

#### 区别

- `watch()` ：**只关心明确传入监听的数据源**。它不会追踪任何在回调中访问到的东西。另外，**仅在数据源确实改变时才会触发回调。适用于少量数据源监听**
- `watchEffect()`：**自动追踪`effect`函数内所有访问到的响应式变量。当回调中的响应式变量发生更新时，会自动触发回调。适用于多量数据源监听**

#### watchPostEffect() 更新后置监听

等价于：`watch(param,() => {}, { flush: 'post' })` ，**是[`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 使用 `flush: 'post'` 选项时的别名**。

作用：**在组件更新时，`watchPostEffect()` 监听回调中访问的始终是更新之后的 DOM 。**

```javascript
watchPostEffect(() => { ... })
```

等于：

```javascript
watchEffect(() => {}, { flush: 'post' })
```

#### watchSyncEffect() 同步监听

等价于：`watch(param,() => {}, { flush: 'sync' })` ，**是[`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 使用 `flush: 'sync'` 选项时的别名**。

作用：**在响应式依赖更新后，`watchSyncEffect()` 监听回调会立即执行。**

```javascript
watchSyncEffect(() => { ... })
```

等于：

```javascript
watchEffect(() => {}, { flush: 'sync' })
```



### 通用函数

#### isProxy(val) 是否为 Proxy

作用：判断传入参数 `val` 是否为 `reactive()`、`readonly()`、`shallowReactive()`、`shallowReadonly()` 创建的 Proxy 代理对象。

```javascript
console.log(isProxy(ref(0))) // false
console.log(isProxy(readonly({ s: 1 }))) // true
console.log(isProxy(reactive({ name: 'App' }))) // true
console.log(isProxy(shallowReactive({ age: 0 }))) // true

const student = { name: 'Student', age: 1, class: { c_name: '高中1班' } }
console.log(isProxy(shallowReadonly(student))) // true
```

#### nextTick() DOM 更新

**当改变响应式状态之后，DOM 会自动更新，但并不是同步的，Vue 会将它缓冲到 `update` 更新周期钩子执行完后的阶段，以确保你无论做出多少次响应式状态改变，到最后都只会更新一次DOM【防抖节流】**。

> 若要等待一个状态改变后的 DOM 更新完成，你可以使用 [nextTick()](https://cn.vuejs.org/api/general.html#nexttick) 这个全局 API：

```javascript
import { nextTick } from '@vue/runtime-core'

async function increment() {
  state.count++
  await nextTick(() => {
    // 访问更新后的 DOM
  })
}
```



## 响应式系统原理*

### effect()

### effectScope()

#### 响应式依赖追踪机制



### Proxy 响应式原理

对 `data` 状态变量的响应式处理中，Vue2 内部采用的是 `Object.defineProperty()` 方法对 `data` 状态变量进行拦截处理，但 `Object.defineProperty()` 有诸多缺点：

- **一次只能拦截监听对象的一个状态变量，若监听的对象变量是一个嵌套结构，则需要对其内部的属性进行递归处理，较消耗性能**
- **不能监听数组索引成员的变化，导致 Vue2 需要对数组处理的 `push、pop、shift、unshift、splice、sort、reverse`等方法进行重写来弥补**
- **初始化后，无法响应式对象新添加的属性，故重写了 `$set()` 方法来弥补**
- ....

对于以上 `Object.defineProperty()` 方法的限制，使用 Vue2 开始时就需要注意这方面的细节处理。但得益于 ES6 推出了 `Proxy` 概念，Vue3 对 `data` 变量的响应式处理在内部进行了重构，将 `Object.defineProperty()` 替换为 `Proxy` 对象来对 Vue 的状态变量进行响应式处理。

> Proxy：代理对象。创建一份源对象的完整拷贝实例与调用者进行交互处理。
> 
> > Vue3 使用`Proxy` 在内部对监听的状态变量的 `getter/setter` 属性进行了封装处理，
> > 在这其中，Proxy 对象起到了一个**中间层** 的作用，`Proxy`代理对象包装了 `data` 原始数据对象，并设定条件，对外暴露代理对象，让用户必须经过代理对象才能间接性的操作原始数据。
> > 也就是说，之后 Vue 每次对 `data` 状态变量的操作，其实是对该变量的 `Proxy` 代理副本进行交互。`Proxy` 在响应调用者操作的同时，也会对源数据进行更新。
> 
> 对比 `Object.defineProperty()` ，`Proxy` 有如下优点：
> 
> - **可监听深层次的对象，不需要额外单独对嵌套对象的属性进行递归监听处理，只要改变了对象，就会触发 Proxy 更新**
> - **可监听数组的变化**

#### 示例

##### `Proxy`

> 直接统一监听 `obj` 对象的所有属性。

```javascript
var obj = { name: '' }

var vm = new Proxy(obj,{
    get(obj,key){
        //...额外处理
        return obj[key]
    },
    set(obj,key,value){
        //...额外处理
        obj[key] = value
    }
})
```

##### `Object.defineProperty()`

> 一次只能监听对象的一个变量。

```javascript
var obj = { name: '' }
Object.defineProperty(obj,name,{
    value: '',
    enumerable: true,
    writable: true,
    //...
    get(key){
        return obj[key]
    },
    set(obj,key,value){
       //...额外处理
       obj[key] = value
    }
})
```



## class 和 style 样式绑定

### :class 绑定

#### 语法

- 返回变量

```vue
<div
  class="static"
  :class="{ active: isActive, 'text-danger': hasError }"
></div>
```

```javascript
const isActive = ref(true)
const hasError = ref(false)
```

- 返回对象

```vue
<div :class="classObject"></div>
```

```javascript
const classObject = reactive({
  active: true,
  'text-danger': false
})
```

- 返回计算属性

```javascript
<div :class="classObject"></div>
```

```javascript
const isActive = ref(true)
const error = ref(null)

const classObject = computed(() => ({
  active: isActive.value && !error.value,
  'text-danger': error.value && error.value.type === 'fatal'
}))
```

- 返回数组

```vue
<div :class="[{ active: isActive }, errorClass]"></div>
```

```javascript
const activeClass = ref('active')
const errorClass = ref('text-danger')
```

#### 在组件上使用

- **只有一个根元素**

> 对于只有一个根元素的组件，绑定了 `:class` 之后，会将类名**绑定到根元素上**。

```vue
<!-- 子组件模板 -->
<p class="foo bar">Hi!</p>

<!-- 在使用组件时 -->
<MyComponent class="baz boo" />
```

```vue
<p class="foo bar baz boo">Hi!</p>
```

- **有多个根元素**

> 当有多个根元素时，需指定某个根元素来接收 `class` 。**可以通过组件的 `useAttrs()` hook 函数来获取透传的属性集合，并由 v-bind="attrs" 绑定到指定位置上**。

```vue
<MyComponent msg='hello' class="baz" />
```

```vue
<template>
  <div>Sub Component</div>
  <!-- 属性透传：通过 useAttrs 获取到父组件传递下来的属性集合，并由 v-bind="attrs" 绑定到指定位置上 -->
  <div v-bind="attrs">attrs</div>
</template>

<script setup lang="ts">
import { useAttrs } from "vue";

const attrs = useAttrs(); // Proxy { msg: 'hello', class="baz" }
</script>
```

### :style 绑定

#### 语法

- 返回对象

```vue
<div :style="styleObject"></div>
```

```javascript
const styleObject = reactive({
  color: 'red',
  fontSize: '13px'
})
```

- 返回数组

```vue
<div :style="[baseStyles, overridingStyles]"></div>
```

- 自动添加前缀：

```javascript
<div :style="{ display: ['-webkit-box', '-ms-flexbox', 'flex'] }"></div>
```

> 数组仅会渲染浏览器支持的最后一个值。在这个示例中，在支持不需要特别前缀的浏览器中都会渲染为 `display: flex`。



## ref 模板引用指令

Vue3 提供的 `ref()` 方法除了**可以声明响应式变量之外，绑定到组件/元素上还可以返回一个组件/元素实例**，等价于Vue2 的`this.$refs.xxx`。

具体操作如下：

### 语法

要使用模板引用时，需通过 `ref` 指令和 `ref()`方法两者共同实现：

- **`ref` 指令：定义到组件/元素身上，它的值是 `ref()` 方法的同名响应式变量** 
- **`ref()` 方法：定义并接收一个组件/元素的实例，它是 `RefImpl` 类型的，它的变量名必须与 `ref` 指令的值两者一致** 

示例：

```vue
<div ref="divRef"></div>

<script setup>
import { ref } from 'vue';
    
const divRef = ref(); // 模板指令名 ref="divRef" 必须与变量名 divRef 两者一致，
</script>
```

> 在Vue3 内部，**`ref="divRef"` 和 `const divRef` 是同一个引用**。即 `ref="divRef"` === `const divRef`。

注意点：

- **`ref()` 必须为无参或者 null**
  
  - > 设置为 null 是一种增强保守语法，如果没有 DOM 元素则赋值为 null

- **`ref.value` 引用必须等组件挂载后（ `onMounted()` 钩子中）才能获取真实 DOM 。**

> `ref()` 返回的 DOM 标签会被封装位 `ImRef` 对象，可以像变量一样操作 `xx.value` 来获取真实DOM。

- **当为多个元素定义同一个 `ref()` 响应式变量名时，采取就近原则，只为最后一个元素声明模板引用**

  ```vue
  <div ref="liRefs">1</div>
  <div ref="liRefs">2</div>
  <div ref="liRefs">3</div>
  <div ref="liRefs">4</div>
  <div ref="liRefs">5</div>
  <div ref="liRefs">6</div>
  <div ref="liRefs">7</div> <!-- liRefs 最后获取到的只是这个 -->
  ```

#### 选项式

```vue
<div ref="key"></div>

<script>
import { ref } from 'vue'
export default {
    setup(){
        const key = ref() // 一定要于 ref="key" 的 key 一致

        return { key }   // 一定要于 ref="key" 的 key 一致
    }
}
</script>
```

#### 组合式

```vue
<div ref="key"></div>

<script setup>
import { ref } from 'vue'

const key = ref()

onMounted(() => {
    console.log(key.value) // <div></div>
})
</script>
```

### ref 引用组件实例

描述：`ref()` 操作组件实例与 DOM 标签一致，只不过作用领域不一样。**`ref()` 操作组件实例大多数是为了调用子组件内部定义的方法**。

> - **若是组件，则需通过 `xx.value.$el` 访问真实 DOM**
> - **若是 DOM 标签，则直接 `xx.value` 访问**

总结：**只要 `ref(null)` 、`ref=""`、`setup() {} return` 三者的变量名都相同，不管在哪定义都可以**。

```vue
<child ref='child'></child>

<script>
import { ref } from 'vue'
export default {
    setup(){
        const child = ref()
        console.log(child) // RefImpl {__v_isShallow: false, ... VueInstance 组件实例
        onMounted(() => {
          // 注意：ref.value 引用要获取真实 DOM 必须在渲染完成即 onMounted 钩子中执行。
          console.log(child.value.$el) // <div> 获取组件的真实 DOM
          child.value.seeMsg('hello') // 执行组件的方法
          // 父组件不能访问子组件的私有变量
          console.log(child.value.message) // message
        })

        return { child }   
    }
}
</script>
```

注意：由于Vue3 采取了**子组件数据对父组件不可见**的设计模式，所以**通过 `ref` 引用的子组件实例无法直接访问它的属性/方法**，需在子组件中**提前通过 `defineExpose` 声明要暴露给父组件的属性/方法**，这样父组件才能访问到。而如果引用的子组件是采用的 Vue2 写法，则全部暴露。

### ref 的更多用法

#### ref([]) 同类型数组

可以用于 **v-for** 指令，**通过 ref 属性为数组中的每个元素定义一个响应式变量**，使用**数组接收**，可以**同时获取多个 DOM 元素或组件实例**。

缺点：*无法判断具体某一个是我们想要的元素*。

```vue
<ul>
    <li v-for="i in items" :key="i" ref="item">{{ i }}</li>
</ul>

<script setup>
const items = ref([1, 2, 3, 4, 5, 6])

const item = ref([])
onMounted(() => {
    console.log(item.value) // Proxy {0: li, 1: li, 2: li, 3: li, 4: li, 5: li}
})
</script>
```

#### ref=(el) => el 

**Vue 3 的 `ref` 属性可以接收一个函数，该函数会在模板解析完成后被调用，并传入 DOM 元素或组件实例作为 `el`参数**。

- `el`：**当前 `ref` 属性绑定的元素**

注意：该用法**不需要 `onMounted()` 等 DOM 渲染完成，故优先级很高**。

> 可以利用此回调函数，将返回的 `el` 元素变量保存起来用于后面使用。

```vue
<input :ref="(el) => { /* 将 el 赋值给一个数据属性或 ref 变量 */ }">
```

示例：

```vue
<div :ref="findEl"></div>

<script setup>
import { ref } from 'vue'

function findEl(el) { // el: findEl 函数绑定的 DOM 元素
    console.log(el) // <div></div>
}
</script>
```

##### 接收多个动态 ref

作用：**通过定义一个函数接收传入的 el，用于一次性绑定多个同名 `ref`，由一个数组接收**。

```html
<div :ref="setItemRef"></div>
<div :ref="setItemRef"></div>
<div :ref="setItemRef"></div>
<div :ref="setItemRef"></div>
```

```javascript
const fieldItems = ref(new Set())
const setItemRef = (el) => fieldItems.value.add(el)

console.log(fieldItems) // Set(4) {Proxy(Object), Proxy(Object), Proxy(Object), Proxy(Object)}
```

注：**定义 `fieldItems` 数组用来接收多个 `ref` 对象，定义 `new Set()` 用于避免重复添加，通过 `ref` 会传入 `el` 给 `setItemRef` 函数，最后 `push` 进 `fieldItems` 数组中**。

### useTemplateRef() 声明模板引用

在 Vue3.5 之前，都是通过 `ref="X"` 和 `const X = ref()` 两者结合来完成 DOM 模板实例引用的。这种写法会导致如下问题：

- **变量名和 ref 模板字符串重复**：`ref="myInput"` 和 `const myInput = ref()` 实际上表示同一个东西，但写法割裂
- **不符合直觉**：初学者容易误写成 `:ref="myInput"`（像 React 那样），导致绑定失败
- **类型推断弱**：TypeScript 无法自动推断出具体的 DOM 元素类型

于是，Vue 3.5 引入了 **`useTemplateTef()`** 方法，它是一个组合式函数，用**字符串参数来代替 ref 变量名匹配，能更直观、简洁的获取模板引用**。

> 它解决了旧版 `ref` 语法中“变量名必须和字符串匹配”的奇怪设计，让代码更符合直觉。

#### 语法

作用：**`useTemplateRef('name')` 会返回一个浅层 ref 对象，并将 `<template>` 中某个 DOM 元素的 ref 属性与 `name` 字符串关联**。

```vue
<input type="text" ref="inputRef" />

<script setup lang="ts">
import { onMounted, useTemplateRef } from "vue";

const inputDom = useTemplateRef("inputRef"); // 直接使用字符串匹配，不需要变量名一致

onMounted(() => {
  console.log(inputDom.value); // <input />...
});
</script>
```

**核心变化**：模板中 `ref="inputRef"` 与脚本中 `useTemplateRef('inputRef')` 通过**共同的字符串**关联，变量名不再受约束。

> 所以在 Vue 版本支持的情况下，强烈推荐使用 `useTemplateRef()` 来获取模板引用。

#### 自动类型推断

`useTemplateRef()` 的一个重大改进就是自动类型推断，对比 `ref()`：

- `ref()` 旧版本写法：**只能推断出它是一个 `Ref` 类型，需手动标注泛型 ref<>()，无法准确使用代码提示**。

```vue
<input type="text" ref="inputRef" />

<script setup lang="ts">
import { ref } from 'vue';
    
const inputRef = ref(); // 类型：Ref<any>

// 需手动标注 DOM 类型
const inputRef = ref<HTMLInputElement>();
</script>
```

- `useTemplateRef()` 新版本写法：**能根据匹配的 DOM 元素准确推断出它是一个 HTMLInputElement 类型，从而准确的使用代码提示**。

```vue
<input type="text" ref="inputRef" />

<script setup lang="ts">
import { onMounted, useTemplateRef } from "vue";

// ✅ 自动推断类型：inputDom.value 是 HTMLInputElement
const inputDom = useTemplateRef("inputRef");
    
// 使用时有完整的类型提示
const validateEmail = () => {
  if (emailInput.value) {
    const value = emailInput.value.value  // 自动补全 .value 属性
    console.log(value)
  }
}
</script>
```

这种自动推断基于 IDE 和 `vue-tsc` 对模板的静态分析，能准确识别出 `ref` 绑定的元素类型。

#### ref 同类型数组

`useTemplateRef()` 定义的字符串模板引用在 **`v-for` 生成的多个 DOM 元素中也会自动产生一个数组来接收**，支持动态切换，不需要手动声明为 `[]`。

```vue
<template>
  <ul>
    <li v-for="item in 10" :key="item" ref="liRefs">
      {{ item }}
    </li>
  </ul>
</template>

<script setup lang="ts">
import { onMounted, useTemplateRef } from "vue";

const liRefs = useTemplateRef("liRefs");

onMounted(() => {
  console.log(liRefs.value); // Proxy[li, li, li...]
});
</script>
```

#### 对比 ref()

| 特性       | 旧版 `ref()`               | 新版 `useTemplateRef()`       |
| ---------- | -------------------------- | ----------------------------- |
| 关联方式   | 变量名必须匹配 ref 字符串  | 参数字符串匹配，变量名自由    |
| 类型推断   | 需手动标注泛型             | 自动推断 DOM 类型             |
| 代码直观性 | 变量名和字符串重复，较奇怪 | 类似 `getElementById`，更直观 |
| 动态 ref   | 需手动处理数组 ref([])     | 支持动态切换，无需更改        |

#### 注意事项

- `useTemplateRef()` 只能在**组合式 API 中使用**，即 `setup()` 或 `<script setup>` 语法糖
- **与旧版共存**：旧版 `ref` 语法仍然有效，两者可以混用

## 内置指令

### v-memo 性能优化

`v-memo` 指令是Vue3 3.2 版本推出的一个用于大型数据处理场景下对于渲染性能优化的内置指令，本质上是**手动控制虚拟 DOM 更新颗粒度**的工具，用于优化**超大列表**或**频繁重渲染**的场景。

默认情况下，在有一个大型列表渲染场景中，当列表中其中一项数据发生了改变，那么 Vue3 内部会对比整个大型列表的虚拟DOM，就算有其他没变的数据项，也会重新创建/更新它们对应的DOM树；这无疑会产生极大的性能开销。

于是，Vue3 随后便提出了 `v-memo` 指令，它是一个**精细化性能优化工具**，它的核心作用是**有条件的跳过虚拟DOM的更新**，通过**跳过不必要的虚拟 DOM 比较**，从而显著提升大型列表或复杂组件树的渲染性能。

#### 基本概念

语法：**`v-memo="[expression]"`**

场景：**通常与 `v-for` 一起配合使用，且必须声明 `key` 属性**。

描述：`v-memo` 指令**首次绑定会缓存当前节点及其子节点的渲染结果**，并**接收一个依赖项数组**，**只有当数组中的依赖项数据发生变化时，当前元素及其子元素才会重新渲染；否则复用之前的缓存结果，跳过整个更新过程**。

注意：

1、`v-memo` 的依赖项数组，**必须是一个内联数组，不能通过变量赋值**。即 `v-memo="[]"` 这样的写法，不能 `v-memo="xxx"`。

2、**数组中的依赖项通常是 v-for 列表组件中的最小必要数据**，即**发生改变后会影响渲染的数据项**。`v-memo` 通过依赖这个数据项的变化来产生效果。

> 例如：`list [{ id: 0,name: 'ss', selected: true }...]` 中的 selected 就是一个依赖项响应式数据。通过改变 `selected` 数据来改变列表视图的更新。
>
> 同理，依赖数组中的表达式也会被收集为依赖，只有它们变化时才重新渲染

3、不要滥用：绝大多数场景不需要 `v-memo`。Vue 的默认 diff 已经很快。只有在**实测发现性能瓶颈**（如千条以上复杂项、频繁更新）时才考虑

#### 示例

```vue
<div v-for="item in list" :key="item.id">
  <!-- 这部分很耗性能，但其实只要 selected 不变就不需要重新渲染 -->
  <div v-memo="[item.selected]">
    {{ item.name }} - {{ item.selected ? '选中' : '未选中' }}
    <!-- 假设这里有大量复杂的子组件或计算 -->
  </div>
  <button @click="toggleSelect(item.id)">切换</button>
</div>
```

**没有 v-memo 时**：点击按钮切换某个 `item.selected`，Vue 会对比整个列表的虚拟 DOM，即使其他 999 条的 `name` 没变，也会重新创建/更新它们对应的 DOM 树（虽然 Vue 有 diff 算法，但在极端复杂场景下仍有开销）。

**加上 `v-memo="[item.selected]"` 后**：**Vue 会为每个 `v-memo` 包裹的区块生成一个“缓存”**。只有当该条数据的 `selected` 发生变化时，才重新渲染这个区块。如果 `selected` 没变，Vue 直接复用之前的 DOM，连 diff 都不做。

符合大部分静态、局部动态的渲染场景。

#### 精细化更新策略

`v-memo` 可以作用于 `v-for` 的任何位置上，可根据每个子组件的稳定性和渲染成本，灵活选择是否使用 `v-memo`，分为全局和局部策略。

##### 全局更新策略

描述：作用于**根节点**上；即**整个区域都依赖某个数据更新，且其他字段数据不会变化或者变化了也不需要更新**

```vue
<div v-for="item in list" :key="item.id" v-memo="[item.status]">
    <!-- 缓存整个 div及其子节点，只要 item.status 发生了变化，整个 div 都会重新渲染，否则复用之前的DOM缓存结果 -->
</div>
```

效果：

1、只有当 `item.status` 变化时，这个 div 才会重新渲染。

2、如果 `item.status` 没变，即使 `item` 的其他字段（如 `name`、`age`）变了，这个 div 也**完全不会更新**。

**风险**：如果你在这个 div 内部展示了 `item.name`，但 `v-memo` 只依赖 `item.status`，那么当 `name` 变化时，界面**不会更新**——这是一个常见的坑。

##### 局部更新策略

描述：作用于**子节点**上；即**只有部分区域依赖某个数据更新，其他区域正常响应式更新**

```vue
<div v-for="item in list" :key="item.id">
    <div v-memo="[item.status]">
        <!-- 只缓存这个 div，当 item.status 发生变化时重新渲染，否则复用之前的DOM缓存结果 -->
    </div>
    <!-- 其余部分只要 item 数据发生了变化都会重新渲染 -->
</div>
```

效果：

1、外层 div 没有 v-memo，所以**每次父组件更新时，整个 v-for 都会走完整的 diff 流程**

2、但内层 div 被缓存了，只有当 `item.status` 变化时才会重新渲染

3、内层 div 之外的内容（比如注释中的“其余部分”）**不受缓存保护**，每次都会重新渲染/更新



#### 与 `v-once` 的区别

当设定 `v-memo='[]'` 一个**空依赖项数组**时，它的作用**等同于 `v-once` ，即只渲染一次**，不会起到任何作用；即使**数据发生了变化，元素永远都不会重新渲染**。

区别如下：

| 指令     | 行为                         | 适用场景                   |
| :------- | :--------------------------- | :------------------------- |
| `v-once` | 只渲染一次，之后永不更新     | 纯静态内容                 |
| `v-memo` | 条件性更新，依赖变化时才更新 | 大部分静态、部分动态的内容 |

#### 适用场景

- 大型列表（超过 100 项）
- 列表项包含复杂的子组件或大量 DOM 节点
- 列表数据频繁变化，但只有少数项会改变（大部分静态、部分动态的内容）
- 表格、树形控件、虚拟滚动列表



## directive 自定义指令

Vue 支持我们创建自定义指令，以适应不同的应用场景，Vue3 的 `directive` 指令语法与 Vue2 的指令语法有些许差别。

自定义指令可分为 `全局指令 `  和 `局部指令`  两种：

### 注册

#### 全局指令

Vue3 的全局指令通过 `vue`实例提供的 **`directive()` 方法**来安装全局指令。

```javascript
import { createApp } from 'vue'

const app = createApp(App)

app.directive('name',{})
```

#### 局部指令

##### 选项式

Vue3 的选项式局部指令注册语法与 Vue2 一致，也是通过 **`directive` 选项**来定义的。

```javascript
export default {
    directive:{
        name: {}
    }
}
```

注：只有当所需功能必须通过 DOM操作来实现时，才应该使用指令，否则最好使用 `v-bind` 内置指令来完成业务，这样会对性能优化比较友好。

```vue
<div v-指令名:[属性名].[修饰符]="handle"></div>
<!-- handle: 可以是值，也可以是函数  -->

<!-- 例如：v-on:click.native="test" -->
```

注意：注册的指令**必须默认以 `v-` 为前缀**。

##### 组合式

`<script setup>` 语法下，直接使用对象的形式定义并传入对应的生命周期即可：

- 需注意：**指令变量的命名以 `vXxx` 的形式**。

```vue
<p v-focus></p>

<script setup>
// 使用 v-focus 指令 
const vFocus = {
    mounted: (el) => {
        //...
    }
}
</script>
```

### 指令钩子

`全局指令` 和 `局部指令` 都接收统一的钩子函数（都是可选的），针对不同的渲染阶段做出不同的业务处理。

#### 语法

```javascript
const myDirective = {
  // 在绑定元素的 attribute 前
  // 或事件监听器应用前调用
  created(el, binding, vnode, prevVnode) {
    // 下面会介绍各个参数的细节
  },
  // 在元素被插入到 DOM 前调用
  beforeMount(el, binding, vnode, prevVnode) {},
  // 在绑定元素的父组件
  // 及他自己的所有子节点都挂载完成后调用
  mounted(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件更新前调用
  beforeUpdate(el, binding, vnode, prevVnode) {},
  // 在绑定元素的父组件
  // 及他自己的所有子节点都更新后调用
  updated(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件卸载前调用
  beforeUnmount(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件卸载后调用
  unmounted(el, binding, vnode, prevVnode) {}
}

export { myDirective }
```

```javascript
import myDirective from '@/directive'

app.directive('dir',myDirective)
```

##### created(el,binding,vnode,prevVnode)

作用：**在指令绑定到 DOM 元素的 attribute 之前执行**

##### beforeMount(el,binding,vnode,prevVnode)

作用：**在元素被插入到 DOM 树之前执行**

##### mounted(el,binding,vnode,prevVnode)

作用：**在指令绑定的 DOM 元素被挂载渲染完成后执行**

##### beforeUpdate(el,binding,vnode,prevVnode)

作用：**绑定的DOM 元素更新之前执行**

##### updated(el,binding,vnode,prevVnode)

作用：**在绑定的 DOM 元素及其所有子节点更新完成之后执行**

##### beforeUnmount(el,binding,vnode,prevVnode)

作用：**在绑定的 DOM 元素被卸载之前执行**

##### unmounted(el,binding,vnode,prevVnode)

作用：**在绑定的 DOM 元素被卸载之后执行**

#### 参数

这几个指令钩子都接受如下参数：

##### el

- **指令绑定挂载的DOM 元素**

##### binding

该参数接收以下若干子参数，用于指令交互时进行逻辑判断：

- `value`：传递**给指令的值**
  - 如：`v-test="str"` 的 `str`
- `oldValue`：**之前的旧值**，仅在 `beforeUpdate` 和 `updated` 钩子中可用
- `arg`：传递给**指令的属性名**
  - 如：`v-test:foo` 中的 `foo`
- `modifiers`：传递**给指令的修饰符对象**
  - 例如：`v-test.foo.bar` ，修饰符对象为 `{ foo: true, bar: false }` 
- `instance`：使用**该指令的 `vm` 组件实例**
- `dir`：**一个指向当前指令的引用，可以用来直接调用指令的方法（包含对应的指令钩子）**

##### vnode

- **挂载的虚拟 DOM 元素**

##### prevVnode

- **当真实 DOM 有更新时，返回更新之前的 虚拟 DOM 元素**。**仅在 `beforeUpdate` 和 `updated` 钩子中可用**。

示例：

> 图片懒加载

```javascript
import { useIntersectionObserver } from '@vueuse/core'

export default {
    install(app) {
        app.directive('img-lazy', {
            created(el, binding) {
                let load = require('@/assets/images/loading.gif')
                el.src = load
            },
            mounted(el, binding, vnode, prevVnode) {
                const { stop } = useIntersectionObserver(el, ([{ isIntersecting }]) => {
                    if (isIntersecting) {
                        setTimeout(() => {
                            el.src = binding.value
                        }, 500)
                        el.onerror = () => {
                            let load = require('@/assets/images/loading.gif')
                            el.src = load
                        }

                        stop() // 中止监听
                    }
                })
            }
        })
    }
}
```

```javascript
import directive from '@/directives'

createApp(App).use(store).use(router).use(directive).mount('#app')
```

```vue
<img v-img-lazy="img.url" alt="" />
```

- 结合 TypeScript

> 需按照 hook 写法，导出给 `main.ts` 使用：
>
> ```typescript
> import { type Directive, type App } from "vue";
> 
> const MFocusDirective: Directive = {
>   created(el: HTMLElement, binding: DirectiveBinding<any, string, any>, vnode, prevVnode) {
>     console.log(el, binding, vnode, prevVnode);
>   },
>   // ...
> };
> 
> // 导出注册函数
> export function useRegisterFocusDirective(app: App) {
>   app.directive("m-focus", MFocusDirective);
> }
> ```
>
> `main.ts`：
>
> ```typescript
> import { createApp } from "vue";
> import App from "./App.vue";
> import { useRegisterFocusDirective } from "@/components/06-directive/index";
> 
> const app = createApp(App);	
> 
> useRegisterFocusDirective(app); // 注册自定义指令
> 
> app.mount("#app");
> ```



### 简化写法

Vue3 的指令使用次数最多的是 **`mounted()` 和 `updated()`** 两个钩子，**如果只想使用这两个钩子，除此之外不需要其他的钩子的话，可以直接传递一个函数来定义一个指令**。

```java
app.directive('name',(el,binding) => {
    //...
})
```

- 该**指令只会在 `mounted()` 和 `updated()` 触发时执行**。

### 在组件上使用

注意：**当在单根组件上使用自定义指令时，它会始终应用于组件的根节点**，和透传 attributes 类似。

```vue
<MyComponent v-demo="test" />
```

```vue
<!-- MyComponent 的模板 -->

<div> <!-- v-demo 指令会被应用在此处 -->
  <span>My component content</span>
</div>
```

**当应用到多根组件上时，指令会被忽略且抛出警告**。和 `attributes` 不同，**指令不能通过 `v-bind="$attrs"` 来传递给另外一个元素**。

- 不推荐在组件上使用指令。 



## 组件化

### SFC

Vue 的单文件组件 (即 `*.vue` 文件，英文 Single-File Component，简称 **SFC**) 是一种特殊的文件格式，使我们能够将一个 Vue 组件的 `<template>`模板、`<script>`逻辑、`<style>` 样式 3 个部分都封装在单个文件中。

Vue SFC 是一个框架指定的文件格式，因此必须交由 [@vue/compiler-sfc](https://github.com/vuejs/core/tree/main/packages/compiler-sfc) 编译为标准的 JavaScript 和 CSS，一个编译后的 SFC 是一个标准的 JavaScript(ES) 模块，这也意味着在构建配置正确的前提下，你可以像导入其他 ES 模块一样导入 SFC。

```javascript
import MyComponent from './MyComponent.vue'

export default {
  components: {
    MyComponent
  }
}
```

SFC 中的 `<style>` 标签一般会在开发时注入成原生的 `<style>` 标签以支持热更新，而生产环境下它们会被抽取、合并成单独的 CSS 文件。

#### 组件定义

##### 基本方式

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <button @click="count++">You clicked me {{ count }} times.</button>
</template>
```

##### JS 方式

>  除了基本的 3 部分之外，可以使用 `options API` 提供的相关渲染函数（`template`、`render`）来定义组件

```javascript
import { ref } from 'vue'

export default {
  setup() {
    const count = ref(0)
    return { count }
  },
  template: `
    <button @click="count++">
      You clicked me {{ count }} times.
    </button>`,
  // 或者 `template: '#my-template-element'`
  render(h){
      return h('button',{...},'You clicked me')
  }
}
```

### 注册

#### 全局组件

##### app.component(name,options)

语法：

> 使用 `createApp()` 创建的全局组件实例 `app` 注册全局组件：
> 
> - **`name`：组件名**
> - **`options`：组件选项**
> 
> 还可以**链式调用**。

```javascript
const app = createApp(App)

app.component('view',{
    template: `<div>view</div>`
}).component('map',{
    render(h){
        return h('div',{},'view map')
    }
})

app.mount('#app')
```

#### 局部组件

##### 选项式 API

使用 `componens` 选项注册局部组件，并命名：

```vue
<script>
import child from './child.vue'
export default {
    components: {
        'child': child
    }
}
</script>
```

##### 组合式 API

只需 `import` 引入，直接在 `<template>` 模板中编写即可，不需要额外注册，会自动以 `import` 的命名来补全组件名称。

```vue
<template>
    <child></child>
</template>

<script setup>
import child from './child.vue'
</script>
```

#### defineComponent 组件类型辅助

Vue3 推出了 `defineComponent()`，它是一个类型辅助函数，用于**在定义组件时提供更好的 TypeScript 类型推断和 IDE 支持**。

特点：

- 不改变组件的运行时行为
- 为组件选项（data、emit、props...）提供更好的 TypeScript 类型推断
- 让 IDE 能提供更准确的代码提示

注意：**`<script setup>` 中不需要 `defineComponent`，它自带 TypeScript 类型推断**，语法更简洁。

> ` defineComponent` 在运行时几乎没有性能开销，它只是在编译时提供类型信息，编译后，`defineComponent`会被移除，所以无需担心性能问题。

主要是以下两种写法时需要：

- Options API：

```vue
<script>
import { defineComponent } from 'vue'

export default defineComponent({
  // 组件名称
  name: 'MyComponent',
  // 数据
  data() {
    return {
      count: 0, // TypeScript 推断为 number
      message: 'Hello' // TypeScript 推断为 string
    }
  },
  	
  // 计算属性
  computed: {
    doubleCount(): number { // 自动推断返回类型
      return this.count * 2
    }
  },
  
  // 方法
  methods: {
    increment() {
      this.count++ // ✅ TypeScript 知道 this.count 是 number
    },
  }
})
</script>
```

- Composition API: 

```vue
<script>
import { defineComponent, ref, computed } from 'vue'

export default defineComponent({
  name: 'MyComponent',
  
  // props 定义
  props: {
    title: { // TypeScript 自动推断为 string
      type: String, 
      required: true
    },
    count: {  // TypeScript 自动推断为 number
      type: Number,
      default: 0
    }
  },
  
  // emits 定义
  emits: ['update', 'delete'],  // TypeScript 自动推断为 [string, string]
  
  // setup 函数
  setup(props, { emit }) {
    const localCount = ref(props.count)
    const doubleCount = computed(() => localCount.value * 2)
    
    const increment = () => {
      localCount.value++
      emit('update', localCount.value)
    }
    
    return {
      localCount,
      doubleCount,
      increment
    }
  }
})
</script>
```

##### 使用建议

- 使用 `<script setup>` → 不需要 `defineComponent`
- 使用普通 `<script>` + TypeScript → 推荐 `defineComponent`
- 使用普通 `<script>` + JavaScript → 可选 `defineComponent`
- 需要显式组件名称 → 使用 `defineComponent`

##### 应用场景

###### 定义 Props\Emits 类型

```vue
<script lang="ts">
interface User {
  id: number;
  name: string;
  email: string;
}

import { defineComponent, type PropType } from "vue";

export default defineComponent({
  name: "SetupApi",
  data() {
    return {};
  },
  props: {
    // 基础类型
    title: {
      type: String,
      default: "",
    },

    // 复杂类型（采用 PropType）
    user: {
      type: Object as PropType<User>,
      default: () => ({ name: "", age: 0 }),
    },

    // 联合类型
    status: {
      type: String as PropType<"active" | "inactive" | "pending">,
      default: "pending",
    },

    // 函数类型
    onClick: {
      type: Function as PropType<(id: number) => void>,
      required: false,
    },
  },

  emits: {
    // 验证 emit 参数
    "update:value": (value: string) => {
      return typeof value === "string";
    },
    close: null, // 无参数验证
  },

  setup(props, { emit }) {
    // ✅ props 有完整的类型提示
    console.log(props.user.name); // TypeScript 知道是 string
    console.log(props.status); // TypeScript 知道是 'active' | 'inactive' | 'pending'

    const handleInput = (event: Event) => {
      // ✅ emit 有完整的类型提示
      emit("update:value", (event.target as HTMLInputElement).value);
    };

    return { handleInput };
  },
});
</script>
```

通过 `defineComponent()` 方法即可让 IDE 支持 TS 类型推断机制，效果如图：

<img src="media/v3/defineComponent 类型推断提示2.png" style="zoom:80%;" /><img src="media/v3/defineComponent 类型推断提示.png" style="zoom:80%;" />

###### 定义函数式组件

```typescript
import { defineComponent, h } from "vue";

export default defineComponent({
  props: {
    msg: {
      type: String,
      default: "Hello World",
    },
  },
  setup(props, { slots }) {
    console.log(props.msg);
    const defaultSlot = slots.default?.();
    return () => h("div", null, [props.msg, ...(defaultSlot ?? [])]);
  }
})
```

###### 定义复杂组件

```typescript
import { defineComponent, ref, computed, watch, onMounted } from 'vue'
import type { PropType } from 'vue'

interface Todo {
  id: number
  text: string
  completed: boolean
}

export default defineComponent({
  name: 'TodoList',
  
  props: {
    initialTodos: {
      type: Array as PropType<Todo[]>,
      default: () => []
    },
    filter: {
      type: String as PropType<'all' | 'active' | 'completed'>,
      default: 'all'
    }
  },
  
  emits: {
    'update:filter': (filter: string) => true,
    'todo:added': (todo: Todo) => true,
    'todo:completed': (id: number) => true
  },
  
  setup(props, { emit }) {
    const todos = ref<Todo[]>([...props.initialTodos])
    const newTodoText = ref('')
    
    const filteredTodos = computed(() => {
      switch (props.filter) {
        case 'active':
          return todos.value.filter(t => !t.completed)
        case 'completed':
          return todos.value.filter(t => t.completed)
        default:
          return todos.value
      }
    })
    
    const addTodo = () => {
      if (!newTodoText.value.trim()) return
      
      const newTodo: Todo = {
        id: Date.now(),
        text: newTodoText.value,
        completed: false
      }
      
      todos.value.push(newTodo)
      emit('todo:added', newTodo)
      newTodoText.value = ''
    }
    
    const toggleTodo = (id: number) => {
      const todo = todos.value.find(t => t.id === id)
      if (todo) {
        todo.completed = !todo.completed
        emit('todo:completed', id)
      }
    }
    
    const changeFilter = (filter: typeof props.filter) => {
      emit('update:filter', filter)
    }
    
    watch(todos, (newTodos) => {
      localStorage.setItem('todos', JSON.stringify(newTodos))
    }, { deep: true })
    
    onMounted(() => {
      console.log('TodoList mounted')
    })
    
    return {
      todos,
      newTodoText,
      filteredTodos,
      addTodo,
      toggleTodo,
      changeFilter
    }
  }
})
```



### 成员私有化

当使用 `ref` 引用组件实例时：

```vue
<template>
  <div>
    <child-option ref="options"></child-option>
    <child-setup ref="setups"></child-setup>
  </div>
</template>

<script setup>
import childOption from './child-option'
import childSetup from './child-setup'
import { onMounted, ref } from 'vue';

const options = ref()
const setups = ref()

onMounted(() => {
  console.log(options.value.item) // <span>
  console.log(setups.value.item) // undefined
})
</script>
```

> 选项式 API-组件实例 `options`：
> 
> ![](media/v3/选项式API-组件实例.png)
> 
> 组合式API-组件实例 `setups`：
> 
> ![](media/v3/组合式API-组件实例.png)

由此可以看出：

- 如果子组件使用的是**选项式 API，则子组件所有的状态变量、方法全都是公开的，父组件可自由访问**。
- 若子组件使用的是 **`<script setup>` 语法**，则默认情况下**组件内的所有变量、方法都是私有成员**。即**父组件不可随意访问子组件的内部成员**，需**子组件额外通过 `defineExpose()` 方法来显式暴露给父组件才可以调用**。

#### 私有成员

**Vue3 对每个使用了 `<script setup>` 语法糖的 SFC 子组件引入了`私有性`的概念**。即一般情况下，**父组件不能获取子组件的变量、方法，必须先由子组件主动通过 `defineExpose()` 方法暴露私有成员，父组件才可以访问**。

即：

- **`变量、方法`：私有成员 (private)**

而根据 SFC 的写法，分为 2 种写法：

#### 选项式

##### ctx.expose() 暴露私有成员

使用 **`setup()` 方法中的 `ctx` 上下文对象包含一个 `expose()` 方法，可以对外暴露内部私有成员**：

```javascript
export default {
    setup(props,ctx){
        ctx.expose({
            key: value
        })
    }
}
```

#### 组合式

##### defineExpose(obj) 暴露私有成员

> 注：在 Vue3  中，所有以 `define` 命名的方法都是 `<script setup>` 的全局方法，不需要额外 `import` 引入，可直接使用。

###### 语法

> **`obj`：要暴露的内部私有成员。**

```javascript
defineExpose({
    key: value
})
```

> **若 `value` 是 `ref` 对象，则会自动解包赋值给 `key`。**

示例：

```vue
<script setup>
import { ref } from 'vue'

const a = 1
const b = ref(2)

defineExpose({
  a,
  b
})
</script>
```

### 组件通信

#### 父传子 props

##### 选项式

特点：**一旦 `props` 被解析完成后，`setup()` 会被当做组合式 API 的入口执行，`props` 会作为第一个参数传入到 `setup()` 中**。

```vue
<template>
  {{ message }}
</template>

<script>
import { toRef } from 'vue'
export default {
  props: ['message'],
  setup(props, context) {
    console.log(props.message) // HelloWorld
  }
}
</script>
```

###### 注意事项

- **子组件单独解构 `setup(props)` 中 `props` 内部值是不具备响应式的，需通过 `toRef()/toRefs()` 将 `props` 与普通变量建立连接**。
  - 这样就具备了两个响应式变量：
  - `props.message` 由父组件操控，`msg` 变量由子组件自己操控。
- 需要将某个 `prop` 传到一个外部函数中并保持响应性，同理

```vue
<template>
  {{ message }}
  {{ msg }}
</template>

<script>
import { toRef } from 'vue'
export default {
  props: ['message'],
  setup(props, context) {
    console.log(props.message) // HelloWorld
    // const msg = props.message // 没有响应式
    const msg = toRef(props, 'message') // 建立响应式连接，msg == prop.message，也具备了响应式
    // 子组件自己不能更新 props 的属性值，toRef() 关联了 props 之后，会同步更新父组件传入的 props 并显示到子组件中。

    function changeMsg(){
        msg.value = 'Hello'
    }
    return { msg,changeMsg }
  }
}
</script>
```

###### 传值原则

Vue3 还是遵循 Vue2 的单向数据流原则，**传递的 `props` 不可随意修改，（注：发生引用地址改变会报 `target is readonly` 警告），而如果是修改对象内部局部的变量值，视图会刷新，看上去可行，但也违背了单向数据流的原则**。

```javascript
export default {
    props: ['obj'],
    setup(props){
        props.obj.age = 123 // 修改局部变量，在子组件是可行的，但不会传递给父组件
        props.obj = { name: 123 } // 直接修改引用地址，会报 target is readonly 警告
    }
}
```

故。**Vue2 通过 `this.$emit()` 来子传父来修改 `props` 数据，而 Vue3  则通过 `setup()` 函数的第二个参数 `context.emit()` 来实现**。

而如果想要将 `props` 的属性作为组件的局部数据使用，则需要通过 `ref()` 重新定义一个返回：

```javascript
// 像下面这样做就使 prop 和后续更新无关了
const counter = ref(props.obj.count)
```

##### 组合式

使用 `<script setup>` 的组件，需使用 **`defineProps()`** 方法来定义组件的`props` ，它是一个**宏函数，不需要导入**。

###### defineProps()

语法：

- 数组：**定义多个不声明类型的 `props` 属性**

> 返回值 `props` 是一个 `reactive` 对象，可通过 `props.title` 访问接收到的属性值。

```javascript
const props = defineProps(['name','title'])

console.log(propx.name)
```

- 对象：**定义多个声明类型的 `props` 属性**

```javascript
const props = defineProps({
    name: {
        type: String,
        default: ''
    },
    title: {
        type: [String,Number], // 多选类型
        required: false,
        validator(value) {
          // The value must match one of these strings
          return ['success', 'warning', 'danger'].includes(value)
        },
        default(){
            return 'default'
        }
    }
})
```

注意：**`props` 属性值不能修改，声明的props的值是只读 `readonly` 的**。

##### TypeScript 写法

- Vue 3.2 运行时声明：

```typescript
import type { PropType } from "vue";
import type { User } from "@/types";

const props = defineProps({
    msg: {
         type: String,
         default: "",
    },
    user: {
         type: Object as PropType<User>,
         required: true,
         default: () => ({ name: "", age: 0 }),
    },
    list: {
         type: Array as PropType<number[]>,
         default: () => [],
    },
    isShow: {
         type: Boolean,
         default: false,
    },
});
```

- Vue 3.3+ 纯类型声明：

在 Vue3.3 中新引入了纯类型声明的语法，即**通过 `defineProps<>()` 泛型的方式来纯粹声明一个 props 接收的类型。**

```vue
<script setup lang="ts">
// 纯 TypeScript 类型，简洁高效
const props = defineProps<{
  msg: string;
  user: User;
  list: number[];
  isShow: boolean;
}>();

// 或者使用 interface
interface Props {
  msg: string;
  user: User;
  list: number[];
  isShow: boolean;
}
const props = defineProps<Props>();
</script>
```



#### 事件通信 emit

##### 选项式

描述：**`setup(props,context)` 钩子的第二个参数 `context` 上下文对象包含了 `emit` 方法，用于子组件向父组件传递通信数据**。 

###### 语法

作用：**触发父组件绑定的通信事件并传递数据。**

> 等同于Vue 2 的 `this.$emit(name,data)` 方法

```javascript
setup(prop,{ emit }){
    emit('change',value) // 向父组件声明绑定的 @change 事件传递 value 值
}
```

##### emits 事件声明选项

- Vue 官方建议在组件中所有的 `emit`事件都要在 `emits` 选项中声明好。 

它有2种用法 ：对象、数组。

###### 声明事件

作用：**声明父子组件通信时所绑定的事件名称**。在 `ctx.emit('事件名')`  中体现。

Vue3 规定，**用以父子组件 prop 通信的事件名需在子组件中通过 `emits` 选项事先声明，然后再以父组件绑定到子组件标签身上，由此 `ctx.emit('')` 才可以向该事件传递值给父组件**。

```vue
<child @change-data="changeData"></child>
```

```vue
<script>
export default {
  name: 'child',
  emits: ['change-data'], // 向父组件传递声明绑定的事件名称 【@change-person】，用以接收 emits 事件传递的值
  props: {
    person: {
      type: Object,
      default: () => ({})
    }
  },
  setup(prop, ctx) {
    const person = prop.person

    function changePersonChild() {
      ctx.emit('change-data', { name: 'child2', age: 19 }) // 向父组件传递值
    }

    return { person }
  }
}
</script>
```

###### 事件校验

 `emits` 选项接受对象写法，对象里面可以配置带校验 `emit`事件，为 `null`的时候代表不校验；

**校验的时候，会把emit事件的参数传到校验函数的参数里面。当校验函数不通过时，控制台会提出一个警告，但 `emit` 事件会继续执行**。

注意：校验的事件函数需要返回一个 Boolean 值来判断校验是否通过。

```vue
<template>
  <button @click="$emit('change',{name: 'change' })">change</button>
  <button @click="$emit('update',{name: 'update' })">update</button>
</template>

<script>
export default {
  emits: {
    change: null, // 不校验
    update: (target) => { // 需要返回一个 Boolean 值，false: 校验不通过，触发控制台警告，true: 校验通过
      if (typeof target !== 'string') {
        return false
      } else { 
        return true
      }
    }
  }
}
</script>
```

##### 组合式

###### defineEmits()

描述：使用 `defineEmits()` 宏方法来定义

```javascript
const emit = defineEmits(['enlarge-text'])

emit('enlarge-text')
```

###### 事件校验

`defineEmits()` 也可以定义对象形式的校验函数：

> 与 选项式的 `emits` 参数作用一致。

```javascript
const emit = defineEmits({
  // 没有校验
  click: null,

  // 由 emit('submit', value) 传递过来的数据，会先经过校验函数，校验函数返回 true，则数据会传递给父组件，否则不会传递
  submit: ({ email, password }) => {
    if (email && password) {
      return true
    } else {
      console.warn('Invalid submit event payload!')
      return false
    }
  }
})

function submitForm(email, password) {
  emit('submit', { email, password })
}
```

##### TypeScript 写法

- Vue 3.2 运行时声明：

```typescript
const emit = defineEmits({
  sayHi: null, // 没有校验函数，不会传参
  changeText: (value) => {
    return value;
  },
});

function changeTextHandle() {
  emit("changeText", "子组件传递的数据"); // 注意。函数名必须相同
  emit("sayHi", "hello world");
}
```

- Vue 3.3+ 纯类型声明：

在 Vue3.3 中新引入了纯类型声明的语法，即**通过 `defineEmits<>()` 泛型的方式来纯粹声明一个 emits 接收的类型。**

语法：

```typescript
defineEmits<{
    <事件名>: [], // 无参列表，当声明为无参时；emit() 不可以传入任何参数
    <事件名>: [value: string] // 参数列表：[参数名: 参数类型]，emit() 必须传入一个 value 参数
}>();
```

> 主要作用是为了类型安全，可以让开发者在编码时及时提示类型错误

```typescript
const emit = defineEmits<{
  sayHi: [];  // 无参函数
  "change:text": [value?: string]; // 事件名称：[参数名: 参数类型,...]
}>();

function changeTextHandle() {
  emit("change:text", "子组件传递的数据");
  emit("sayHi");
}
```

#### 依赖注入 provide/inject

Vue3 提供了 `provide()` 和 `inject()` 两个方法来实现多级组件之间的通信。

在此之前，Vue2 多级通信可以通过 `eventBus 事件总线`  和 `provide/inject` 两种方式来实现。而 Vue3 移除了 `eventBus` 功能，所以只能通过 `provide()/inject()` 方法来实现了。

![](media/v3/依赖注入.png)

##### provide(key,value)

作用：**在 `setup()` 函数中，父组件向子组件注入指定数据**。

语法：

```javascript
import { provide } from 'vue'

provide('数据名',value)
```

###### 依赖只读

如果想父组件 `provide` 注入的依赖是只读的，不能被子组件修改，则可以通过 `readonly()` 方法包裹之后再通过 `provide()` 传入下去：

```javascript
import { ref, provide, readonly } from 'vue'

const count = ref(0)
provide('read-only-count', readonly(count))
```

###### 注意事项

- **`provide()` 在传递数据时，只能定义在 `setup()` 一层作用域中，不能在嵌套的 `function` 中定义**，否则会报出如下警告：

> 这是错误的示例：
> 
> ```javascript
> import { provide } from 'vue'
> setup(){
>     function setData(){
>         provide('name',data) // 不可行！
>         // 会报出警告： [Vue warn]: provide() can only be used inside setup().
>     }
> }
> ```

###### 全局 app.provide()

`provide()` 除了可以给组件提供依赖之外，还可以在整个**全局层面提供依赖**：

```javascript
import { createApp } from 'vue'

const app = createApp({})
app.provide('key',value)
```

在应用级别提供的数据**在该应用内的所有组件中都可以注入**。在编写插件的时候很有用。

##### inject(key)

作用：**在 `setup()` 函数中，子组件取出父组件注入的依赖数据**。

```javascript
import { inject } from 'vue'

const data = inject('数据名')
```

###### 默认值

如果 **`inject` 注入的是一个未声明的依赖数据，则可以给定一个默认值**，让其避免发出警告：

```javascript
const data = inject('message',() => String('message'))
```

#### 子传父 v-model

实现组件之间通信的方式中，通过 `v-model` 也可以实现父子组件的通信。

- 常用于**自定义组件中某个固定值的传递，通常是自定义组件中子组件传递动态值给上层的父组件使用**。

##### 语法

与 Vue2 的 `v-model` 语法糖的区别：

- **Vue2 的 `v-model` 是 `:value`  + `@input` 的语法糖**
  
  - ```vue
    <channle :value="active" @input="(value) => (active = value)"></channle>
    ```

- **Vue3 的 `v-model` 是 `:modelValue` + `@update:modelValue` 的语法糖**

`v-model` 实现父子组件的通信如下示例：

> 父组件：

```vue
<child v-model="num"></child>
```

> 子组件：
> 
> - 通过 **`props` 接收 `modelValue` 并定义好类型**
> 
> - 通过 **`emits` 选项定义要向父组件传递值的自定义事件 `['update:modelValue']`**。
> 
> - 通过 **`setup(props,ctx)` 方法中的第二个参数 `ctx.emit('update:modelValue',num)` 调用自定义事件，并传递值** 
>   
>   表示**将 `modelValue` 的值实时通过 `update:modelValue` 事件传递给父组件 `v-model` 指令绑定的 `num` 变量**

- 选项式：

```javascript
export default {
    props: {
        modelValue: {
            type: Number,
            default: 0
        }
    },
    emits: ['update:modelValue'],
    setup(props,{ emit }) {
        const childNum = ref(0)

        function setNum(){
            emit('update:modelValue',childNum.value) // 将 childNum 的值通过 update:modelValue 传递给父组件的 num 变量
        }

        return { childNum,setNum }
    }
}
```

- 组合式：

```vue
<script setup lang="ts">
const props = defineProps(["modelValue"]);

const emit = defineEmits(["update:modelValue"]);

const updateValue = () => {
  emit("update:modelValue", 100);
};
</script>
```

##### 语法糖

前面提到，与 Vue2 的 `v-model` 类似，Vue3 的 `v-model` 内置指令也是一个语法糖（简写形式）。只不过它是 `modelValue` + `@update:modelValue` 的形式。

所以，上面父组件的 `v-model` 是以下代码的简写：

```vue
<child :modelValue="num" @update:modelValue="num = $event"></child>
```

###### $event 的取值

Vue 中 **`@` 自定义事件中接收的默认参数 `$event` 的取值**：

- 如果是**鼠标、键盘等浏览器默认的 BOM 事件，则 `$event` 则为 BOM 事件对象**
- 如果是**子组件自定义事件的传值，则 `$event` 的取值则是子组件传递过来的数据值**

##### 多 v-model 替换 .sync

> 回顾：在 Vue2 中，**`v-model` 对应的是被绑定元素的 `value` 属性和 `@input` 事件简写，但元素有且仅有一个 `value` 属性；故，当想要对父子组件绑定多个标签属性的双向绑定操作时，可以借助 `.sync` 来实现，`.sync` 可以在组件上绑定任意个数、任意名称的标签属性，并产生对应的 `@update:属性名` 的自定义事件，从而实现多属性的双向数据通信**。 

而在 Vue3 中，**摒弃了 `.sync` 修饰符**，取而代之的是**多 `v-model` 的语法**。

###### 语法

描述：**多 `v-model` 指可以在一个组件上定义多个 `v-model` 指令，且可以为其指定参数名，子组件只需声明对应的 `props` 和在 `emits` 选项上声明对应的 `@update:属性名` 事件即可**。

- **默认当只有一个 `v-model` 时，属性名为 `modelValue`。**

>  1、子组件定义多个 props 属性、多个 emit 自定义事件,
>
>  2、父组件通过 v-model:xxx 绑定多个 v-model，对应子组件的 props 属性和 emit 自定义事件
>
>  3、子组件通过 emit('update:xxx', xxx) 将数据传递给父组件 v-model:xxx="xxx" (:xxx="xxx") 绑定的响应式变量 xxx

```vue
<child v-model="num" v-model:test="test" v-model:query="query"></child>
```

子组件：

```javascript
export default {
    props: {
        modelValue: String, // 对应 v-model
        test: String, // 对应 v-model:test
        query: String // 对应 v-model:query
    },
    emits: ['update:modelValue','update:test','update:query'],
    setup(props,ctx) {
        const num = ref('测试')

        // 执行对应的事件并传递值
        ctx.emit('update:modelValue',num.value)
        ctx.emit('update:test',num.value)
        ctx.emit('update:query',num.value)
    }
}
```

##### defineModel() 新特性

Vue 3.4 推出了 `defineModel()` 组合式函数，**用于简化 `v-model` 双向绑定的实现。它让自定义组件的 `v-model` 声明变得极其简洁，告别了过去繁琐的 props 和 emit 写法。**

###### 语法

```typescript
const count = defineModel<类型>({
    default: <默认值>, // 必填，否则报错，因为 defineModel 返回的 value 可能是 undefined。
    required: <是否必填> // true/false
})
```

###### 对比旧版本写法

父组件：

```vue
<Sun v-model="count"></Sun>

<Sun :model-value="count" @update:model-value="count = $event"></Sun>
```

- 新版本写法：**`defineModel()`**

> 子组件：
>
> ```typescript
> const value = defineModel<number>({ default: 0 }); // 直接一行搞定！！！
> 
> /**
>  * 等价于：
>  * const props = defineProps<{ modelValue: {
>  *  type: number,
>  *  default: 0
>  * } }>();
>  *
>  * const emit = defineEmits<{ "update:modelValue": [value: number] }>();
>  * emit('update:modelValue', 0)
>  */
> ```

- 旧版本写法：**`props` + `emits`**

> 子组件：
>
> ```typescript
> // 旧版本写法：
> const props = defineProps<{ modelValue: number }>(); // 定义 props 接收
> const emit = defineEmits<{ "update:modelValue": [value: number] }>(); // 定义 props 对应的 emits 事件传递数据
> 
> // 每次更新都要手动触发
> const updateCount = (value: number) => {
>   emit("update:modelValue", value);
> };
> ```
>
> 这种写法的问题：
>
> - **重复代码**：需要同时声明 props 和 emits
> - **手动同步**：每次修改都要手动触发 emit
> - **多个 v-model 更繁琐**：需要写多份代码

###### 复杂类型

当父组件传递的数据是**复杂对象/数组类型**时，对应的 **`defineModel<类型>({ default: () => {} })`** 中类型和 `default` 默认值需要有所改变。

- 对象类型：

```vue
<!-- 父组件 -->
<Sun v-model="person"></Sun>

<script setup>
const person = ref({ name: '张三', age: 0 })
</script>
```

```typescript
// 子组件
interface Person {
  name: string;
  age: number;
}
const person = defineModel<Person>({ default: () => {} });
```

- 数组类型：

```vue
<!-- 父组件 -->
<Sun v-model="arr"></Sun>

<script setup>
const arr = ref([1, 2, 3]);
</script>
```

```typescript
// 子组件
const arr = defineModel<number[]>({ default: () => [] });
```

###### 多 v-model 

语法：

- **`defineModel<类型>(<选项>)`：对应 `v-model` - `modelValue` 的关联**

- **`defineModel<类型>(<name>, <选项>)`：对应 `v-model:<name>`，`<name>` 指定命名关联**

当面临父组件对子组件设定了多个 `v-model` 时：

```vue
<!-- 父组件使用 -->
<template>
  <UserForm 
    v-model="user.firstName"
    v-model:lastName="user.lastName"
    v-model:email="user.email"
    v-model:age="user.age"
  />
</template>
```

子组件：

```typescript
/* 默认 v-model */
const modelValue = defineModel<string>({ default: "" }); // 对应 v-model -- modelValue
// 两者是相等的
const modelValue = defineModel<string>('modelValue', { default: "" }); // 对应 v-model -- modelValue

/* 具名 v-model */
const lastName = defineModel<string>("lastName", { default: "" }); // 对应 v-model:lastName
const email = defineModel<string>("email", { default: "" }); // 对应 v-model:email
const age = defineModel<number>("age", { default: 0 }); // 对应 v-model:age
```

###### 带修饰符的 v-model

当父组件的 `v-model` 带有修饰符时，**会自动存储到 `defineModel()` 函数返回的 `ModelRef` 实例对象中 `modifiers`属性身上**，我们可以**通过 `[]` 将其解构出来**，并**重写它的 `set()` 拦截方法**，作出处理。

语法：

```vue
<!-- 父组件使用 -->
<template>
  <UserForm 
    v-model.uppercase="user.firstName"
    v-model:lastName.trim="user.lastName"
  />
</template>
```

```typescript
// 子组件
// v-model.uppercase
const [modelValue, modifiers] = defineModel<string>({ // modifiers: { uppercase: true }
  set(value) { // 拦截到的赋值
    if (modifiers.uppercase) {
        return value.toUpperCase()
    }
    return false;
  },
});


// v-model:lastName.trim
const [lastName, modifiers] = defineModel<string>("lastName", { // modifiers: { trim: true }
  set(value) {
    if (modifiers.trim) {
        return value.trim()
    }
    return false;
  },
});
```

> 可以看出，`defineModel` 会返回一个 `Ref` 类型的 Proxy 对象：
>
> - 其中 **`v-model` 默认会在 `Ref` 对象中构建一个 `modelValue` 属性**来存储值
> - 其次 **`v-model:lastName` ，则是构建一个 `lastName` 属性**来存储值
>
> 其余的修饰符则创建对应的属性添加到 Proxy 对象身上，如 `trim`、`uppercase`、...，由此可以得出，还可以为 `v-model` 定义自定义修饰符来作出我们自己的操作处理。

###### 自定义修饰符的 v-model

原理操作与内置修饰符的 `v-model` 一致：

```vue
<!-- 父组件使用 -->
<template>
  <UserForm 
    v-model:lastName.trim.check="user.lastName"
  />
</template>
```

```typescript
const [lastName, modifiers] = defineModel<string>("lastName", { // modifiers: { trim: true, check: true }
  set(value) {
    if (modifiers.trim) {
      return value.trim();
    }

    if (modifiers.check) { // 自定义修饰符
      return value.replace(/[^a-z]/g, "");
    }

    return false;
  },
});
```

###### 与 reactive/ref 的概念区别

```typescript
// ref/reactive: 管理数据（状态）
const count = ref(0)        // 这是我的数据
const user = reactive({     // 这也是我的数据
  name: '张三',
  age: 18
})

// defineModel: 简化父子组件通信（props + emit 的语法糖）
const value = defineModel()  // 这是接收父组件的数据，并自动同步回去
```

**简单说：**

- **`ref/reactive` = 我自己的内部私有数据**
- **`defineModel` = 父组件给我的数据，我要能改它**

| 工具             | 作用              | 数据流向 | 使用场景     |
| :--------------- | :---------------- | :------- | :----------- |
| **ref/reactive** | 创建响应式数据    | 自己用   | 组件内部状态 |
| **defineModel**  | 简化 props + emit | 父子通信 | 封装表单组件 |

### 异步组件

概念：**为了防止首屏加载过慢，将某些一开始用不到的组件设置为延迟加载，只有用到它们的时候才会从服务器上下载到本地并按需加载**，这就是异步组件。

`defineAsyncComponent` 是 Vue 3 提供的用于**异步加载组件**的函数，主要用于优化应用性能。

#### defineAsyncComponent(options)

作用：**传入 `options` 选项定义异步组件**。返回一个 `Promise` 对象，可在外部进行定义。

```javascript
import { defineAsyncComponent } from 'vue'

const AsyncComp = defineAsyncComponent(() => {
  return new Promise((resolve, reject) => {
    // ...从服务器获取组件
    resolve(/* 获取到的组件 */)
  })
})
```

##### 语法

它有2种用法：

- 无参：**直接定义异步组件的懒加载函数**：

```javascript
defineAsyncComponent(() => import('./top'))
```

- 有参：**可自由定义加载、错误提示组件的选项对象**：

```javascript
defineAsyncComponent({
    loader: () => import('./top'),
    loadingComponent: loading,
    errorComponent: error,
    delay: 1000,
    timeout: 3000
})
```

> 注意：**`loadingComponent` 和 `errorComponent` 不可使用 `() => import()` 引入。**

> - **`loader`：要加载的异步组件**
> - **`loadingComponent`：异步组件加载完成之前显示的加载中组件**
> - **`errorComponent`：异步组件请求超时、出错时显示的错误组件**
> - **`delay`：等待 `delay` ms 之后显示 `loadingComponent` 加载中组件。默认 `200ms`**
> - **`timeout`：超过给定时间，则会显示错误组件。默认值：`Infinity`**

##### 风格

###### 选项式

```vue
<script>
import { defineAsyncComponent,ref } from 'vue'
import bottom from './bottom'
export default {
  components: {
    top: defineAsyncComponent(() => import('./top')),
    center: defineAsyncComponent(() => import('./center')),
    bottom
  },
  setup() { 
    const currentCom = ref('bottom')

    function changeCom(com) { 
      currentCom.value = com
    }

    return { currentCom,changeCom }
  }
}
</script> 
```

###### 组合式

注意：**组件实例对象需使用 `markRaw()` 方法格式化才能被识别加载**。

```vue
<script setup>
import { defineAsyncComponent,markRaw,ref } from 'vue'
import bottom from './bottom'
const top =  defineAsyncComponent(() => import('./top'))
const center = defineAsyncComponent(() => import('./center'))
const currentCom = ref(markRaw(bottom))

    function changeCom(com) { 
      switch (com) {
        case 'top':
          currentCom.value = markRaw(top)
          break;
        case 'center':
          currentCom.value = markRaw(center)
          break;
        case 'bottom':
          currentCom.value = markRaw(bottom)
          break;
      }
    }
</script>
```

##### 使用场景

- 大型组件按需加载：

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

// ✅ 大型图表组件，只在需要时加载
const HeavyChart = defineAsyncComponent(() => import('@/components/HeavyChart.vue'))

// ✅ 富文本编辑器，体积大，按需加载
const RichTextEditor = defineAsyncComponent(() => import('@/components/RichTextEditor.vue'))

const showChart = ref(false)
const showEditor = ref(false)
</script>

<template>
  <div>
    <button @click="showChart = true">显示图表</button>
    <HeavyChart v-if="showChart" />
    
    <button @click="showEditor = true">编辑内容</button>
    <RichTextEditor v-if="showEditor" />
  </div>
</template>
```

- 路由级别的懒加载：

```typescript
<!-- router/index.ts -->
import { defineAsyncComponent } from 'vue'

const routes = [
  {
    path: '/dashboard',
    name: 'Dashboard',
    // ✅ 使用 defineAsyncComponent 实现路由懒加载
    component: defineAsyncComponent(() => import('@/views/Dashboard.vue'))
  },
  {
    path: '/user/profile',
    name: 'UserProfile',
    component: defineAsyncComponent(() => import('@/views/UserProfile.vue'))
  }
]
```

- 自定义加载-错误处理：

```vue
<template>
  <AsyncComponent></AsyncComponent>
</template>

<script setup lang="ts">
/**
 * difineAsyncComponent 使用场景：
 * - 大型组件按需加载，提升页面加载速度
 */
import { defineAsyncComponent } from "vue";
import LoadingComponent from "./loading.vue";
import ErrorComponent from "./error.vue";

// const LargeComponent = defineAsyncComponent(() => import('./Chart.vue'));

const AsyncComponent = defineAsyncComponent({
  // 要加载显示的组件
  loader: () => import("./largeComponent.vue"),

  // 加载过程中显示的组件
  loadingComponent: LoadingComponent,

  // 延迟显示 loading 的时间（默认 200ms）
  delay: 0,

  // 加载失败显示的组件
  errorComponent: ErrorComponent,

  // 加载超时时间，超时后显示错误组件
  timeout: 3000,

  // 指定组件是否应该被 suspense 包装，重试
  suspensible: true,

  // 加载错误处理
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) {
      // 重试最多 3 次
      console.log(`第 ${attempts} 次重试...`);
      retry();
    } else {
      fail();
    }
  },
});
</script>
```

#### Suspense 组件内置

Vue3 提供了 `<Suspense>` 内置组件可以用来**搭建异步组件加载的过程【骨架屏】**：

- **#default： 要显示的异步组件**
- **#fallback：加载过程中显示的加载中组件**

```vue
<template>
  <Suspense>
    <template #default>
      <center></center>
    </template>
    <template #fallback>
      <loading></loading>     
    </template>
  </Suspense>
</template>

<script setup>
import { defineAsyncComponent } from 'vue'
import loading from '../loading.vue';
const center = defineAsyncComponent(() => import('../center'))
</script>
```

## 透传 Attributes

### Attributes 属性继承

Vue 规定，当父组件传递属性给一个子组件时，没有被子组件使用  `props` 接收的属性，都会被收集到 `$attrs` 属性集合中，其次，自定义事件则被收集到 `$listeners` 事件监听器集合中。

#### 单根组件

- 当一个组件**以单个元素为根作渲染时**，**没有被 props 接收的 attribute** 会**自动被添加到根元素上**。

```vue
<MyButton class="large" />

<!-- 渲染结果： -->
<button class="large">click me</button>
```

- 如果一个子组件的根元素已经有了 `class` 或 `style` 属性，它会**和从父组件上继承的值合并**。

#### 多根组件

- **多根组件不会自动绑定，会抛出一个运行时警告，需通过 `v-bind="$attrs"` 来手动绑定**。

```vue
<header>...</header>
<main v-bind="$attrs">...</main>
<footer>...</footer>
```

### listener 事件监听器

Vue3 **将 `$attrs` 和 `$listener` 合并在一起存储到 `useAttrs()` 中**了，**采用 `onXxx` 命名**。

![](media/v3/useAttrs().png)

```vue
<Sun msg="hello world" title="子组件" @update:title="updateTitle"></Sun>
```

```vue
<template>
  <div>Sun</div>
</template>

<script setup lang="ts">
import { useAttrs } from "vue";

// 没有被子组件通过 props 接收的属性，都会被收集到 attrs 中
const attrs = useAttrs();
console.log(attrs);
// Proxy { msg: 'hello world', title: '子组件', onUpdate:title: fn() }
    
console.log(attrs["onUpdate:title"]);
</script>
```

### 禁用 attrs 继承

如果你**不想要**一个组件自动地继承 attribute，你可以在组件选项中设置 `inheritAttrs: false`。

#### 选项式

```java
export default {
  inheritAttrs: false
}
```

#### 组合式

需使用 `defineOptions()` 宏函数来定义：

```javascript
defineOptions({
  inheritAttrs: false
})
```

### 访问 $attrs

#### 选项式 $attrs

- 没有 `setup()` 和 `<script setup>` 。**直接通过 `this.$attrs` 来访问**。

```javascript
export default {
    created(){
        console.log(this.$attrs)
    }
}
```

#### 混合式 ctx.attrs

- 使用 `setup()` 混合式，它第二个参数 **`context` 上下文对象包含了 `attrs` 属性**。

```javascript
export default {
    setup(props,ctx){
        console.log(ctx.attrs)
    }
}
```

#### 组合式 useAttrs()

- 使用了 `<script setup>`  语法。需通过 `useAttrs()` 方法来导入对应的 `attrs` 属性集。

```vue
<script setup>
import { useAttrs } from 'vue'

const attrs = useAttrs()
</script>
```

## slot 插槽

### 概念

`<slot>` 元素是一个**插槽出口** (slot outlet)，标示了父元素提供的**插槽内容** (slot content) 将在哪里被渲染。

- 插槽的内容由父组件提供，子组件只需负责提供入口即可。

```vue
<FancyButton>
  Click me! <!-- 插槽内容 -->
</FancyButton>
```

```vue
<button class="fancy-btn">
  <slot></slot> <!-- 插槽出口 -->
</button>
```

![](media/v3/slots 插槽.png)

### 作用域

插槽内容可以访问到父组件的数据作用域，因为插槽内容本身是在父组件模板中定义的。

插槽内容**无法访问**子组件的数据。Vue 模板中的表达式只能访问其定义时所处的作用域，这和 **JavaScript 的词法作用域规则是一致**的。

也就是说：**父组件模板中的表达式只能访问父组件的作用域；子组件模板中的表达式只能访问子组件的作用域**。

```vue
<span>{{ message }}</span>
<FancyButton>{{ message }}</FancyButton>
```

### 默认插槽

- 在外部没有提供任何内容的情况下，可以为插槽指定默认内容。 

```vue
<button type="submit">
  <slot>
    Submit <!-- 默认内容 -->
  </slot>
</button>
```

`Submit` 是当外部父组件没有传入内容时，则会进行渲染的默认值。

```vue
<SubmitButton />
```

### 具名插槽

需要一种方式将多个插槽内容传入到各自目标插槽的出口。此时就需要用到**具名插槽**了。

#### 定义

这类**带 `name` 的插槽被称为具名插槽 (named slots)。没有提供 `name` 的 `<slot>` 出口会隐式地命名为“default”**。

```vue
<header>
  <slot name="header"></slot>
</header>
```

#### 传入

##### v-slot

要为具名插槽传入内容，我们需要**使用一个含 `v-slot` 指令的 `<template>` 元素**，并将目标插槽的名字传给该指令：

```vue
<BaseLayout>
  <template v-slot:header>
    <!-- header 插槽的内容放这里 -->
  </template>
</BaseLayout>
```

###### 简写

```vue
<BaseLayout>
  <template #header>
    <h1>Here might be a page title</h1>
  </template>
</BaseLayout>
```

编译之后的 JavaScript 代码：

```javascript
// 传入不同的内容给不同名字的插槽
BaseLayout({
  header: `...`,
})

// <BaseLayout> 渲染插槽内容到对应位置
function BaseLayout(slots) {
  return `<div class="container">
      <header>${slots.header}</header>
    </div>`
}
```

![](media/v3/slots 具名插槽.png)

#### 动态插槽名

使用 `v-slot:[name]` 来指定动态插槽名：

```vue
<base-layout>
  <template v-slot:[dynamicSlotName]>
    ...
  </template>

  <!-- 缩写为 -->
  <template #[dynamicSlotName]>
    ...
  </template>
</base-layout>
```

### 作用域插槽

#### 定义

为了**让父组件访问到子组件的数据变量，可由子组件向一个插槽的出口上传递 attributes 属性给外部父组件**接收并使用：

```vue
<!-- <MyComponent> 的模板 -->
<div>
  <slot :text="greetingMessage" :count="1"></slot>
</div>
```

#### 接收

```vue
<MyComponent v-slot="slotProps">
  {{ slotProps.text }} {{ slotProps.count }}
</MyComponet>
```

![](media/v3/slots 作用域插槽.svg)

编译之后的 JavaScript 代码：

```javascript
MyComponent({
  // 类比默认插槽，将其想成一个函数
  default: (slotProps) => {
    return `${slotProps.text} ${slotProps.count}`
  }
})

function MyComponent(slots) {
  const greetingMessage = 'hello'
  return `<div>${
    // 在插槽函数调用时传入 props
    slots.default({ text: greetingMessage, count: 1 })
  }</div>`
}
```

#### 具名作用域插槽

定义：

```vue
<slot name="header" message="hello"></slot>
```

接收：

```vue
<MyComponent>
  <template #header="headerProps">
    {{ headerProps }}
  </template>
</MyComponent>
```

### 访问 $slots

若想要访问组件内传入的 `slots` 插槽对象，则可以使用如下方式访问：

#### 选项式

##### ctx.slots

- 由 **`setup()`的 `ctx` 上下文对象包含了 `slots` 对象，用来访问传入的插槽对象**：
  - **`default`：默认插槽构造函数**
  - **`[name]`：具名插槽构造函数**

```vue
<template>
  <slot></slot>
  <slot name="header"></slot>
</template>

<script>
import { ref } from 'vue'
export default {
  setup(props, { slots}) { 
    console.log('slots',slots)
    /** Proxy(Object) { header: ƒ, default: ƒ} */
  }
}
</script>
```

- `slots.default` 是一个构造函数，可以用来 `render()` 函数中传入渲染。

#### 组合式

##### useSlots()

- `<script setup>` 语法使用 `useSlots()` 方法来返回：

```vue
<script setup>
import { useSlots } from 'vue'

const slots = useSlots()
console.log('slots setup',slots) /** Proxy(Object) { header: ƒ, default: ƒ} */
</script>
```

## 生命周期

每个 Vue 组件实例在创建时都需要经历一系列的初始化步骤，比如设置好数据侦听，编译模板，挂载实例到 DOM，以及在数据改变时更新 DOM。在此过程中，它也会运行被称为生命周期钩子的函数，让开发者有机会在特定阶段运行自己的代码。

Vue3 支持响应式和组合式 API，所以它会有 2 套生命周期的流程：

- 选项式：包含有 `beforeCreate()` 和 `created()` 的钩子，与 Vue2 相同。

- 组合式：`setup()` 包含了 `beforeCreate()` 和 `created()` 为一体。 

### 概念

流程：**当 Vue 开始渲染组件时，首先进入 `setup()`  钩子，告诉编译器开始编译 `setup()` 函数内的变量、方法为响应式**。**在该函数内，无法调用 `this` 是因为 `setup()` 是函数式编程，不便于 `this` 指向，它会在编译期间告诉编译器在 `setup()` 函数内对其内容进行提前声明、编译**。之后随着应用被创建、渲染触发相应的生命周期钩子（`onBeforeMount`、`onMounted`、`onBeforeUpdate`、`onUpdated`、`onBeforeUnmount`、`onUnmounted`...） 。

如图所示：

![](media/v3/生命周期.png)

注意：**Vue3 的生命周期钩子都是一个个按需引入的函数，可多次调用（不推荐）**。

#### 对比表

与 Vue2 生命周期钩子的对比表：

| Vue2              | 描述        | Vue3                |
| ----------------- | --------- | ------------------- |
| `beforeCreate()`  | 应用实例被创建之前 | `setup()`           |
| `created()`       | 应用实例已被创建  | `setup()`           |
| `beforeMount()`   | 应用被渲染之前   | `onBeforeMount()`   |
| `mounted()`       | 应用已被渲染    | `onMounted()`       |
| `beforeUpdate`    | 页面被更新之前   | `onBeforeUpdate()`  |
| `updated()`       | 页面已被更新    | `onUpdated()`       |
| `beforeDestory()` | 应用被销毁之前   | `onBeforeUnmount()` |
| `destoryed()`     | 应用已被销毁    | `onUnmounted()`     |
| `activated()`     | 页面被访问时    | `onActivated()`     |
| `deactivated()`   | 页面离开时     | `onDeactivated()`   |

由上表可以看出，除了 `beforeCreate()` 和 `created()` 钩子被 `setup()` 替代之外，其他的钩子都有相同的作用，只是命名不同而已。

流程：

```typescript
/**
 * Vue3 的生命周期：
 * 初始化阶段：(只执行一次)
 * 1、先进入 setup() 完成对响应式数据的初始化。并请求一些数据。
 * 2、在 setup() 完成之后，进入 onBeforeMount()，此时组件还未挂载到 DOM 上。
 * 3、在 onBeforeMount() 完成之后，进入 onMounted()，此时组件已经挂载到 DOM 上。
 *
 * 数据更新阶段：(重复执行)
 * 1、响应式数据更新之后，进入 onBeforeUpdate() 准备更新组件视图，此时组件还未更新。
 * 2、在 onBeforeUpdate() 完成之后，进入 onUpdated()，此时组件已经更新。
 *
 * 卸载阶段：(只执行一次)
 * 1、在组件卸载之前，进入 onBeforeUnmount()，此时组件还未卸载。
 * 2、在 onBeforeUnmount() 完成之后，进入 onUnmounted()，此时组件已经卸载。
 */
```

如图所示：

<img src="media/v3/Vue2-3生命周期对比流程图.png" style="zoom: 25%;" />

### 钩子函数

#### setup() 选项式

`setup()` 钩子是**在选项式组件中使用组合式 API 的入口**，通常只在以下情况下使用：

##### 使用

​    1、需要在非 SFC 单文件组件中使用组合式 API 时。

```javascript
export default {
    setup(){},
    //...
}
```

> 对于 SFC 单文件组件，更推荐使用 `<script setup>` 语法。

​    2、需要在基于选项式 API 的组件中集成基于组合式 API 的代码时。

> 在 `setup()` 函数中返回的对象会暴露给模板和组件实例。
> 
> **其他的 option 选项也可以通过 `this` 组件实例来获取 `setup()` 暴露的属性**。

```javascript
export default {
    setup(){
        const count = ref(0)

        // 返回值会暴露给模板和其他的选项式 API 钩子
        return {
          count
        }
    },
    mounted(){
        console.log(this.count) // 0
    },
    //...
}
```

##### 返回渲染函数

- **`setup()` 也可以被视为 `render()` 函数，返回一个渲染函数来制作一个组件**，在渲染函数中可以直接使用在同一作用域下声明的响应式状态。 

```vue
<script>
import { h,ref } from 'vue'
export default {
  setup() { 
    const name = ref('render')
    return () => h('div',{class: 'add'},name.value)
  }
}
</script>
```

> 等价于 Vue2 的：
> 
> ```vue
> <script>
> export default (){
>     data(){
>         return {
>             name: 'render'
>         }
>     },
>     render(h){
>         return h('div',{ class: 'add' }, this.name )
>     }
> }
> </script>
> ```

#### 组合式

以下生命周期钩子函数都可以**通过 `import` 按需导入后在 `setup()` 方法中直接使用**。

##### onBeforeMount()

作用：在**组件被挂载之前**被调用。

描述：当这个钩子被调用时，**组件已经完成了其响应式状态的设置，但还没有创建 DOM 节点**。它即将**首次执行 DOM 渲染过程**。

> 注意：**这个钩子在服务器端渲染期间不会被调用。**

```vue
<template>
  <div ref="dom"></div>  
</template>

<script setup>
import { onBeforeMount,ref } from 'vue'

const name = ref('name')
const dom = ref(null)

onBeforeMount(() => console.log('组件被渲染之前', name.value,dom.value)) // 组件被渲染之前 name null
</script>
```

注：**`onBeforeMount()` 钩子中能访问变量、但不能访问 `ref` DOM** 。

##### onMounted()

作用：在**组件挂载完成后**执行

描述：

- 其所有**同步子组件都已经被挂载** (不包含异步组件或 `<Suspense>` 树内的组件)
- 其**自身的 DOM 树已经创建完成并插入了父容器中**。

> 注意：**这个钩子在服务器端渲染期间不会被调用。**

```javascript
<template>
  <div ref="dom"></div>  
</template>

<script setup>
import { onMounted,ref } from 'vue'

const name = ref('name')
const dom = ref(null)

onMounted(() => console.log('组件被渲染之后', name.value,dom.value)) // 组件被渲染之前 name <div></div>
</script>
```

注：**在 `onMounted()` 钩子中能访问变量、`ref` DOM**。

##### onBeforeUpdate()

作用：在**组件即将因为响应式状态变更而更新其 DOM 树之前**调用。

描述：这个钩子**可以用来在 Vue 更新 DOM 之前访问 DOM 状态**。在这个钩子中更改状态也是安全的。

> 注意：**这个钩子在服务器端渲染期间不会被调用。**

```javascript
<template>
  <div ref="dom">{{ name }}</div>  
  <button @click="changeHTML">changeHTML</button>
</template>

<script setup>
import { onBeforeUpdate,ref } from 'vue'

const name = ref('name')

function changeHTML() { 
  name.value = '123'
}

onBeforeUpdate(() => { 
  console.log(dom.value) // <div>123</div>
})
</script>
```

##### onUpdated()

作用：在**组件因为响应式状态变更而更新其 DOM 树之后**调用。

描述：

- **父组件的 `onUpdated` 更新钩子将在其子组件的 `onUpdated` 更新钩子之后调用。**
- **若需要访问更新之后的 DOM，可引入 `nextTick()` 方法访问。**

> 注意：**这个钩子在服务器端渲染期间不会被调用。**
> 
> 注意：**不要在 updated 钩子中更改组件的状态，这可能会导致无限的更新循环**！

```javascript
<template>
  <div ref="dom">{{ name }}</div>  
  <button @click="changeHTML">changeHTML</button>
</template>

<script setup>
import { onUpdated,ref,nextTick } from 'vue'

const name = ref('name')

function changeHTML() { 
  name.value = '123'
}

onUpdated(() => { 
  nextTick(() => {
      console.log(dom.value) // <div>123</div>
  })
})
</script>
```

##### onBeforeUnmount()

作用：在**组件实例被卸载之前**调用。

描述：组件实例依然还保有全部的功能。

> 注意：**这个钩子在服务器端渲染期间不会被调用。**

```vue
<script setup>
import { onBeforeUnmount, onUnmounted } from 'vue'

let timer = setInterval(() => { 
  console.log('1')
},500)

onBeforeUnmount(() => { 
  console.log('组件被卸载之前',timer) // 组件被卸载之前 13
})

onUnmounted(() => { 
  clearInterval(timer)
  console.log('组件被卸载之后',timer) // 组件被卸载之前 13
})
</script>
```

##### onUnmounted()

作用：在**组件实例被卸载之后**调用。

描述：

- 其所有子组件都已经被卸载。
- 所有相关的响应式作用 (渲染作用以及 `setup()` 时创建的计算属性和侦听器) 都已经停止。

> 注意：**这个钩子在服务器端渲染期间不会被调用。**

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue'

let intervalId
onMounted(() => {
  intervalId = setInterval(() => {
    // ...
  })
})

onUnmounted(() => clearInterval(intervalId))
</script>
```

注：可在 `onUnmounted()` 钩子中进行**清理定时器、DOM 事件监听器**等操作。

### `<keep-alive>`  组件钩子

当组件被 **`<keep-alive>`** 内置组件包裹时，会产生`onActivated()` 和 `onDeactivated()` 钩子函数，对应**页面被访问时**和**页面离开时状态**，可做出不同的处理。

#### onActivated()

作用：**组件被激活时调用**。

> 即**被 `<keep-alive>` 包裹的组件显示时触发该钩子事件**

```vue
<template>
  <keep-alive :max="1">
    <child v-if="show"></child>
  </keep-alive>
</template>

<script setup>
import { onActivated } from 'vue'

onActivated(() => { 
  console.log('组件被激活')
})
</script>
```

#### onDeactivated()

作用：**组件被隐藏、未激活时调用**。

> 即**被 `<keep-alive>` 包裹的组件隐藏时触发该钩子事件**

```vue
<template>
  <keep-alive :max="1">
    <child v-if="show"></child>
  </keep-alive>
</template>

<script setup>
import { onDeactivated } from 'vue'

onDeactivated(() => { 
  console.log('组件被激活')
})
</script>
```

### 父子组件的渲染顺序

#### 初始化阶段

1. **父组件先进入 setup()**，完成父组件的响应式数据状态初始化，**接着进入 onBeforeMount()**，此时父组件还未挂载到 DOM 上
2. 在父组件的 onBeforeMount() 完成之后，**进入子组件的 setup()**，完成子组件的响应式数据状态初始化，**接着进入子组件的 onBeforeMount()**，此时子组件还未挂载到 DOM 上
3. 在子组件的 onBeforeMount() 完成之后，**进入子组件的 onMounted()**，此时子组件已经挂载到 DOM 上
   1. 若子组件是被 `<keep-alive>` 内置组件包裹的，那么**子组件紧接着执行 onActivated()** 钩子
4. **在子组件的 onMounted() 完成之后，进入父组件的 onMounted()**，此时**父子组件都已经挂载到 DOM 上**

流程图解：

```typescript
[父组件 setup] 
[父组件 onBeforeMount]
  ↓
[子组件 setup]
[子组件 onBeforeMount]
[子组件 onMounted]        // 注意：子组件先挂载完成
[子组件 onActivated]
  ↓
[父组件 onMounted]        // 父组件等待所有子组件挂载完成后才挂载
```

#### 数据更新阶段

1. 无论是父组件还是子组件更新了响应式数据，**父组件都会先进入 onBeforeUpdate()**，此时父组件还未更新
2. 在父组件的 onBeforeUpdate() 完成之后，**进入子组件的 onBeforeUpdate()**，此时子组件还未更新
3. 在子组件的 onBeforeUpdate() 完成之后，**进入子组件的 onUpdated()**，此时子组件已经更新
4. 在子组件的 onUpdated() 完成之后，**进入父组件的 onUpdated()**，此时父子组件都已经更新

流程图解：

```typescript
[父组件 onBeforeUpdate]
  ↓
[子组件 onBeforeUpdate]
[子组件 onUpdated]        // 子组件先更新完成
  ↓
[父组件 onUpdated]        // 父组件等待所有子组件更新完成后才更新
```

#### 卸载阶段

1. 先进入**父组件的 onBeforeUnmount()**，此时父组件还未卸载
2. 接着**进入子组件的 onBeforeUnmount()**，此时子组件还未卸载
   1. 假设子组件是被 `<keep-alive>` 内置组件包裹的，那么**子组件紧接着执行 onDeactived()** 钩子
3. 在子组件的 onBeforeUnmount() 完成之后，**进入子组件的 onUnmounted()**，此时子组件已经卸载
4. 在子组件的 onUnmounted() 完成之后，**进入父组件的 onUnmounted()**，此时父子组件都已经卸载

流程图解：

```typescript
[父组件 onBeforeUnmount]
  ↓
[子组件 onBeforeUnmount]
[子组件 onDeactived]
[子组件 onUnmounted]      // 子组件先卸载完成
  ↓
[父组件 onUnmounted]      // 父组件等待所有子组件卸载完成后才卸载
```

总体流程如图所示：

<img src="media/v3/Vue3 父子组件渲染流程顺序图.png" style="zoom:25%;" />

![](media/v3/Vue3 父子组件渲染流程顺序图2.png)

## hooks 组合式函数

### 逻辑复用思想

​    逻辑复用的概念与设计一直是编程语言在实际应用场景中所无可避免且极力推荐的思想，通过逻辑复用能使得一个应用在维护与编写方面省事又省力。

​    由于面向对象编程一直会附着有 `副作用` 的隐患，因此在前端中，一直尝试使用函数式编程来替换面向对象编程的行为以避免产生副作用。

> 什么是副作用？
> 
> 副作用是面向对象编程当前方法会受到上下文状态的影响，在大量逻辑中，常常出现依赖状态的场景，也会随之出现问题。因为如果一个方法接受多个参数，在传参过程中往往出现意外的概率会随着参数的增多而增多。
> 
> 面向对象编程：
> 
> ```javascript
> class Components {
>       data: {
>             id1: 111,
>             id2: 333,
>             magic: 'hello'
>       }
>       methods: {
>             helloWord: (id) => {
>               const someMagic = this.id + this.id2 * id1;
>               aler(someMagic + magic);
>             }
>       },
> }
> class Components2 {
> // 我该如何复用？
>  }
> ```
> 
> 在以上代码中，`helloWord` 方法的计算结果依赖于对象内部隐藏的 `id1`、`id2` 状态，可以通过继承来解决，而函数式编程的话，**可以封装成一个函数随处调用。缺点是无法是一个纯函数（无状态依赖）**。
> 
> > 函数式编程：
> > 
> > ```javascript
> > function add() {
> >        id1 = 1;
> >        id2 = 3
> >        return function (id) {
> >            return id1 + id2 * id;
> >        }
> > }
> > add()(1) // 4
> > add()(2) // 7
> > ```
> > 
> > 而函数式编程可以通过 `function ` 嵌套 `function` 再将变量闭包的形式将变量写死在外层函数作用域中以此产生一个无副作用的函数方法，理论上证明了任何带状态的面向对象逻辑，都能转换成函数调用，但计算代价非常昂贵，状态本质上是内存换计算。函数式编程目前只是特定场景结合使用，没有成为主流。

#### 解决方案

**面向对象的副作用，导致我们无法使用纯函数来解决对象之间带状态逻辑的复用**。在传统编程语言中（C++、Java），可以使用多继承机制来解决这类复用方案。但前端灵活的特性，主流生态圈一直是排斥传统编程，除了前端大型软件，完全传统的纯面向对象编程方案非常少被运用。

于是，在 hook 出来之前，先行者 React 就逻辑复用这块先后提出了 `HOC`、`Mixin` 等方案。

**高阶组件的本质上是利用父子组件可嵌套的特性，把带状态的逻辑提升到父组件中，通过组件进行传递。Vue 也可以做到，但 JSX 语法的使用在 Vue 中并不频繁，HOC 也并不方便，所以 Vue 最早是引入了 `Mixin` 混入作为组件状态逻辑代码复用的方案**。

##### Mixin 的弊端

但是 `Mixin` 混入方案也存在诸多问题，例如：

- 涉及到**覆盖**的问题。组件内的 `data`、`filter`、`methods` 等里面的内容会覆盖 `Mixin` 文件中**同名**的 `data`、`filter`、`methods`。
- **隐式传入**、变量来源不明确，方法来源不明确、不利于阅读、使代码变得难以维护。

于是，在 Vue3 中，结合 `composition API` 与前面提到的尽量贴近函数式编程与原生 JS 的实现，Vue3 像 React 16 一样推出了 `hooks` 的概念。

- 关于 hooks 的思考：https://zhuanlan.zhihu.com/p/562959687

### hooks 概念

在 `Vue3` 中，**`自定义 hooks` 取代了 `mixin 混入` 的逻辑复用方案**。

区别在于：

- **`Mixin` ：是基于 `option API` 写法的面向对象编程**
- **`hooks` ：是一个个原生 JS 函数**

> `hook` 函数不是 “真” 函数。**函数就是子程序，它是一段可以实现固定运算功能的同时，具备一个入口和一个出口，函数定义在任何编程语言中都是相通的。**而 `hook` 概念则是**前端专有**，其内核是把多继承包装成函数的写法，解决了传统多继承的一些问题。

### 自定义 hook 写法

思路：结合 `compotison API`  的规范，**`hook` 是一堆复用的函数，将 `setup()` 中可复用的逻辑代码抽离成为若干个函数，在通过 `return ` 将依赖返回给外部，再由子组件引入并作为 `setup()` 的成员给子组件全局使用**。

#### 命名规范

- **封装多个 `hook` JS 文件的文件夹命名为 `hooks`，存放到 `src`目录下**。=> `src/hooks/xxx.js`
- **每个 `hook` 函数都必须以 `useXxx` 命名**。【与 React 类似】

#### 案例

假设未 `hook` 之前，`setup()` 是这样的：

```vue
<script>
import { ref } from 'vue'
export default {
  name: 'hooks',
  setup(prop, ctx) {
    const items = ref([])
    const add = function () {
      items.value.unshift({
        i: undefined,
        dom: null,
        value: Math.random() * 1000
      })
    }

    const setItemRef = function (el, index) {
      items.value[index].dom = el
      items.value[index].i = index
      return `item_${index}`
    }

    const spans = ref([])
    const content = ref('')
    const addSpan = function () {
      spans.value.unshift(content.value)
    }

    const setSpanStyle = function (el, index) {
      // ref 接收到的 dom 元素，在每次添加时即可获取到当前元素来操作。
      el.style = 'border: 1px solid #ccc;font-size: 15px;padding: 10px;'
      console.log(el)
    }

    return { items, setItemRef, add, spans, content, addSpan, setSpanStyle }
  }
}
</script>
```

这里主要有两个功能模块，将 `setup()` 中可复用的逻辑代码抽离成一个个 `hook` 函数，并封装到某个 JS 文件给项目的全局的组件使用，这个文件夹通常命名为 **`hooks`**。

![](media/v3/hooks文件夹.png)

再将函数暴露给外部，组件内则直接引入并编写到 `setup()` 中即可。

`useSet.js`

```javascript
const useSetLiItems = items => { // items: 接收依赖状态
  const add = function () {
    items.value.unshift({
      i: undefined,
      dom: null,
      value: Math.random() * 1000
    });
  };

  const setItemRef = function (el, index) {
    items.value[index].dom = el;
    items.value[index].i = index;
    return `item_${index}`;
  };

  return { add, setItemRef }; // 暴露子函数
};

const useSetStyle = (spans, content) => {
  const addSpan = function () {
    spans.value.unshift(content.value);
  };

  const setSpanStyle = function (el, index) {
    // ref 接收到的 dom 元素，在每次添加时即可获取到当前元素来操作。
    el.style = 'border: 1px solid #ccc;font-size: 15px;padding: 10px;';
    console.log(el);
  };

  return { addSpan, setSpanStyle };
};

export { useSetLiItems, useSetStyle }; // 暴露 hook 函数
```

`index.vue`

```vue
<script>
import { ref } from 'vue'
import { useSetLiItems, useSetStyle } from '@/hooks/useSet' // 导入 hooks 函数
export default {
  name: 'hooks',
  setup(prop, ctx) {
    /* 依赖状态 */
    const items = ref([])
    const spans = ref([])
    const content = ref('')

    /* hook 函数 */
    const { setItemRef, add } = useSetLiItems(items)
    const { addSpan, setSpanStyle } = useSetStyle(spans, content)

    // 将组件用到的依赖与函数都暴露给 template 使用
    return { items, setItemRef, add, spans, content, addSpan, setSpanStyle }
  }
}
</script>
```

`hooks` 的思想正应对了这个 `composition API` 概念模型：

![](media/v3/hooks特点.png)

#### 避免 hooks 嵌套

`hook` 是一个带状态的函数（非纯函数），每一个 `hook` 内部的状态都会增加一定的复杂度，如果 `hook` 内部再引用其他 `hook` ，相当于一个组件向上继承了多个状态，这会很容易导致意外的发生，存在比较大的隐患。

![](media/v3/hooks嵌套.png)

所以**尽量将每个 `hook` 都细分为细而小的功能子函数，避免嵌套**。

- 设计原则：

`hook` 设计原则应该和传统 class 类相似，**高度内聚**。组件中哪些行为和状态是需要分离出去成为独立的模块，有一个比较基本的判断标准，**分离出去的模块对原组件零依赖，和组件交互通过纯粹的函数接口进行通信即可**。

## 内置组件

### Teleport 传送门组件

`<Teleport>` 组件是 Vue3 的新特性，主要用来将<u>**一个标签/组件的部分 DOM 模板以完整状态传送到DOM 树的任意位置，同时保持组件逻辑上的父子关系。**</u>

#### 语法

Vue3.x 中的组件模板应该属于组件，我们想把**这个模板的内容移动到当前组件之外的 DOM 中**，就可以使用 Teleport。

```vue
<template>
  <div class="app">
    <h1>当前组件</h1>
    
    <!-- Teleport 将内容传送到 body -->
    <Teleport to="body" disabled="false">
      <div class="modal">
        这个 div 会渲染在 body 下，而不是在 .app 内
      </div>
    </Teleport>
  </div>
</template>

<!-- 渲染结果 -->
<!-- 
<body>
  <div class="app">...</div>
  <div class="modal">...</div>  ← 传送过来的
</body>
-->
```

> 由此可以看出，**`<Teleport>` 组件是将原先组件的 DOM 标签移除，再复制到 `to` 目标容器位置下渲染**。

##### 参数

- **`to`：要传送的目标 DOM 容器。可以是一个 CSS 选择器或一个 Element 对象**
  - `body`：HTML 标签
  - `.container`、`#app`...：CSS 选择器
  - `to="targetElement"` - `const targetElement = document.getElementById('#app')`：指向 DOM 元素的变量

- **`disbaled`：是否禁用 `<Teleport>` 组件，可用于控制传送的时机**
  - **`true`：禁止传送；保留在原位置**
  - **`false`：开启传送；传送到 `to` 属性指向的 DOM 容器下** 

作用：**当 `disbaled: false` 时，会将 `<Teleport>` 组件下包含的 DOM 模板传送到 `to` 属性指定的 DOM 容器下渲染**。

> 注意：**`#modal` 传送到的目标容器必须是在 `<Teleport>` 组件之前定义**，否则会报出警告：
>
> > Failed to locate Teleport target with selector "#container". Note the target element must exist before the component is mounted - i.e. the target cannot be rendered by the component itself, and ideally should be outside of the entire Vue component tree.
> >
> > > 表示：**使用选择器“#container”定位传送目标失败。注意，目标元素必须在组件被挂载之前存在——也就是说，目标不能由组件本身呈现，理想情况下应该在整个Vue组件树之外。**

#### 应用场景

假设页面中有一个播放器组件，当用户向下滚动时，需要将大屏播放器移动到页面底部的小窗口继续播放，并且播放的视频状态不变，一般的做法是将组件的状态全部存储起来，然后在小窗口处重新渲染一个；但 Vue3 推出的 `<Teleport>` 组件可以**<u>在通过一定条件下让一个内部组件以完整状态传送到页面的另一个地方去</u>**。

如图所示：

![](media/v3/Teleport 组件应用场景.png)

注意： **`<Teleport>` 只是改变了页面 DOM 的渲染结构，它不会影响原先组件之间的父子逻辑关系，照常处理 `props`属性或监听事件** ；

#### 多个 Teleport 共享目标

- **一个DOM 容器可以接收由多个 `<Teleport>` 组件传送过来的子组件渲染，只需自上而下进行包含渲染**。

```vue
<Teleport to="#modals">
  <div>A</div>
</Teleport>
<Teleport to="#modals">
  <div>B</div>
</Teleport>
```

渲染的结果为：

```vue
<div id="modals">
  <div>A</div>
  <div>B</div>
</div>
```

#### 示例

##### 全局模态框组件

`modal.vue`：

```vue
<template>
  <!-- 案例：一个全局模态框组件，将其渲染到 body 标签下，避免被父容器样式影响  -->
  <Teleport to="body">
    <Transition name="fade">
      <div v-if="visible" class="modal-overlay" @click="handleClose">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3>{{ title }}</h3>
            <button class="close-btn" @click="handleClose">×</button>
          </div>

          <div class="modal-body">
            <slot />
          </div>

          <div class="modal-footer">
            <button class="btn-cancel" @click="handleClose">取消</button>
            <button class="btn-confirm" @click="handleConfirm">确认</button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup lang="ts">
import { Teleport, watch } from "vue";

const props = defineProps<{
  visible: boolean;
  title?: string;
}>();

const emit = defineEmits<{
  "update:visible": [value: boolean];
  confirm: [];
}>();

const handleClose = () => {
  emit("update:visible", false);
};

const handleConfirm = () => {
  emit("confirm");
  handleClose();
};

// 阻止 body 滚动
watch(
  () => props.visible,
  (newVal) => {
    if (newVal) {
      document.body.style.overflow = "hidden";
    } else {
      document.body.style.overflow = "";
    }
  },
);
</script>
```

`index.vue`：

```vue
<template>
  <Modal
    :visible="visible"
    @update:visible="updateVisible"
    @confirm="confirm"
  ></Modal>

  <button @click="visible = true">打开弹窗</button>
</template>

<script setup lang="ts">
import Modal from "./modal.vue";
import { ref } from "vue";

const visible = ref(false);

const updateVisible = (value: boolean) => {
  visible.value = value;
};

const confirm = () => {
  visible.value = false;
};
</script>

<style scoped></style>
```

效果如图：

![](media/v3/Teleport 全局模态框组件.png)

由此可以看出，对于编写**一些不影响局部样式的全局 UI 组件库，使用 `<Teleport>` 组件去渲染非常好用**，例如一些 UI 库（Element Plus）。

### Suspense 处理异步组件

`<Suspense>` 组件是 Vue3 的新特性，主要用来**异步组件的加载优化**，面向于类似**骨架屏**的应用场景。

- 它**可以在页面的组件树中让父组件等待多个嵌套的异步子组件渲染完成，并在等待时占位渲染一个加载中状态**。

#### 应用场景

当一个组件需要依赖异步数据来加载渲染时，通常需要等待其数据加载完成之后才会渲染显示，这时为了提升用户体验，通常会先用一个 `Loading` 状态的组件来占位显示加载中，等待数据加载完成后才隐藏 `Loading` 加载中组件，对应显示内容组件。而 `<Suspense>` 组件则可以替代这种场景，通过内置组件来一步完成。

假设有以下组件树：

```vue
<Father>
    <AsyncChild> <!-- （组件有异步的 setup()） -->
        <AsyncSubChild></AsyncSubChild> <!-- （异步组件） -->
        <Loading></Loading> 
    </AsyncChild>
    <Loading></Loading>
</Father>
```

在这个组件树中，假设 `<AsyncChild>` 和 `<AsyncSubChild>` 都是异步组件，要解析出它们，首先得等待一些异步资源，此时的做法是先使用 `<Loading>` 组件显示加载中状态；如果没有 `<Suspense>` 组件，则它们每个都需要各自处理自己的加载中、报错和完成状态；但是由于数据是不同步的，所以有时候会出现一个 `<Father>` 组件中出现多个加载中状态，且在不同时间显示出子组件内容。

而若使用了 `<Suspense>` 组件后，则可以促使页面**等待整个组件树中的所有异步组件依赖获取到结果时，才在顶层中显示加载中或完成状态**。

> 可以理解为：
> 
> - 没有 `<Suspense>` 组件：**组件树中的异步子组件各自等待异步结果，并各自处理加载中、完成状态**。【原理等同于多个 `Promise`】
> - 有 `<Suspense>` 组件：**组件树等待所有异步子组件获取结果之后再渲染内容，并统一处理所有异步子组件的加载中、完成状态**。【原理等同于`Promise.all()` 】

#### 语法

```vue
<Suspense>
    <Component #default></Component>
    <template #fallback>
        Loading...
    </template>
</Suspense>
```

`<Suspense>` 组件有 2 个插槽：

- **`#default`：默认插槽**
- **`#fallback`：加载中的占位插槽**

注意：**`#default` 和 `#fallback` 插槽都只允许一个直接子节点**。

##### #default 默认插槽

作用：**用于装载异步组件**。

描述：**当异步组件返回的 Promise 为完成态时，隐藏 `#fallback` 加载中状态，显示 `#default` 默认插槽的组件内容**。

```vue
<Suspense>
    <Child></Child>
</Suspense>
```

##### #fallback 加载中状态

作用：**用于装载加载中状态的占位组件**。

描述：**当 `#default` 的默认插槽组件中的异步资源没有被完全解析时，会先展示 `#fallback` 插槽中的加载中、报错、延迟状态组件**，用来提升用户体验。

```vue
<Suspense>
    <Child></Child>
    <template #fallback>
        Loading 加载中...
    </template>
</Suspense>
```

#### 内部过程

##### 过程

1. 在 `<Suspense>` 组件**初始渲染**时，会**首先在内存中渲染 `#default` 默认插槽的内容**；
2. 在这个期间，**若遇到其中某个子组件需要等待异步资源解析，则整个 `<Suspense>` 组件树都会进入 `pending 挂起`  状态，在 `pending 挂起` 状态期间展示的是 `#fallback` 后备内容**。
3. **只有等到所有嵌套的异步子组件中的异步资源被全部解析完成时，`<Suspense>` 组件就会进入 `fulfilled 完成` 状态，此时将展示 `#default` 默认插槽的内容，`#fallback` 后备内容则会被隐藏**。

##### 额外情况

- 而如果在初次渲染时，异步子组件没有异步资源的加载解析，则 `<Suspense>` 组件会直接进入 `fulfilled 完成` 状态。

- 进入 `fulfilled 完成` 状态后，只有当默认插槽中的根节点被替换时，`<Suspense>` 才会回到挂起状态。组件树中新的更深层次的异步依赖**不会**造成 `<Suspense>` 回退到挂起状态。 

- 发生回退时，后备内容不会立即展示出来。相反，`<Suspense>` 在等待新内容和异步依赖完成时，会展示之前 `#default` 插槽的内容。这个行为可以通过一个 `timeout` prop 进行配置：在等待渲染新内容耗时超过 `timeout` 之后，`<Suspense>` 将会切换为展示后备内容。若 `timeout` 值为 `0` 将导致在替换默认内容时立即显示后备内容。 

#### 接受的组件类型

`#default` 和 `#fallback` 插槽中的异步组件只能是以下 2 种类型：

- **使用 `async/await` 修饰的 `setup()` 异步组件**
- **`defineAsyncComponent()`定义的异步组件**

##### async/await 异步组件

###### async setup() 选项式

- **`async setup()` 表示该组件是异步的**，需要等待异步资源加载完成后才显示。

> **`async setup()` 会返回一个 Promise ，用于 `<Suspense>` 统一处理该组件的状态。**

```vue
<template>
  <Suspense>
    <async-a></async-a>
  </Suspense>
</template>
```

```javascript
export default {
  async setup() {
    const res = await fetch(...)
    const posts = await res.json()
    return {
      posts
    }
  }
}
```

###### await setup 组合式

- **使用 `<script setup>` 语法时，直接使用顶层 `await` 则表示该组件是异步的**。

> 最后会被编译成 `async setup()`：

```vue
<template>
  <Suspense>
    <async-a></async-a>
  </Suspense>
</template>
```

```vue
<script setup>
const ref = await fetch('...')
</script>
```

###### 注意点

> 注意：**只有在 `<Suspense>` 组件内，SFC 组件才可以使用 `async` 修饰 `setup()` 钩子为异步组件**。
> 
> > 否则会报错：`[Vue warn]: setup function returned a promise, but no <Suspense> boundary was found in the parent component tree. A component with async setup() must be nested in a <Suspense> in order to be rendered. `
> > 
> > > 表示：**`setup 函数返回了一个promise`，但是在父组件树中没有找到 `<Suspense>` 边界。带有 `async setup()`的组件必须嵌套在`<Suspense>`中才能呈现**

##### defineAsyncComponent 异步组件

```vue
<template>
  <Suspense>
    <async-a></async-a>
  </Suspense>
</template>
```

```javascript
import { defineAsyncComponent } from 'vue'

const AsyncComp = defineAsyncComponent(() => {
  return new Promise((resolve, reject) => {
    // ...从服务器获取组件
    resolve(/* 获取到的组件 */)
  })
})

export default {
    setup(){
        return { AsyncComp }
    }
}
```

###### suspensibe 选项

使用 `defineAsyncComponent()` 宏函数定义的异步组件默认是 **`suspensibe`** 状态的。

当作为 `<Suspense>` 的子组件时，会被当做它的一个异步依赖；这种情况下，**加载状态是由 `<Suspense>` 组件来控制的，而该组件自己的加载、报错、延迟等选项都将会被忽略**。

- **由 `defineAsyncComponent()` 生成的组件可以在选项中指定 `suspensible: false`  表示不被 `<Suspense>` 组件控制，并让组件自己来控制加载中状态**。

```javascript
import { defineAsyncComponent } from 'vue'

const AsyncComp = defineAsyncComponent({
    suspensible: false,
    loader: () => import('./top'),
    loadingComponent: loading,
    errorComponent: error
})
```

#### 浅析原理

众所周知，Vue 的组件模板最后都会编译成 JavaScript 代码执行，而 `<Suspense>` 组件及其内部嵌套的所有异步子组件都会转化为 `Promise` 状态，最后以 `Promise` 的状态来规整组件状态并进行渲染处理的操作。

> **当子组件使用 `async setup()` 、`<script setup> await` 或 `defineAsyncComponent()`  时，会被 `<Suspense>` 组件视为一个异步依赖**，通过 Promise 来处理异步状态

简而言之，**`<Suspense>` 组件规定视其异步子组件为 `Promise` 状态的子组件**。

##### 示例

Suspense 父组件：

```vue
<template>
  <Suspense>
    <A>
      <B></B>
    </A>
    <template #fallback>
      <Loading></Loading>
    </template>
  </Suspense>
</template>

<script setup>
import A from './A.vue'
import B from './B.vue'
import Loading from './Loading.vue'
</script>
```

异步子组件 A：

```vue
<template>
  <slot></slot>
  <span>{{ A }}</span>
</template>

<script setup>
function getName() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('A')
    }, 1500)
  })
}

const A = await getName()
</script>
```

异步子组件 B：

```vue
<template>
  <div>{{ B }}</div>
</template>

<script setup>
function getDOM() { 
  return new Promise((resolve) => { 
    setTimeout(() => { 
      resolve('B')
    },1500)
  })
}

const B = await getDOM()
</script>
```

## 全局成员

### version 当前版本



### config 全局应用配置

### 辅助函数

> Vue3 新增了一些 use 相关的 hooks 辅助函数，这些辅助函数可以帮助我们更方便地使用 Vue3 的组合式 API。
>  * useAttrs：获取组件的属性
>  * useSlots：获取组件的插槽
>  * useCssModule：获取组件的样式
>  * useCssVars：获取组件的 CSS 变量
>  * useSSRContext：获取 SSR 上下文
>  * useTemplateRef：获取模板引用
>  * useModel：获取 v-model 双向绑定
>  * useTransitionState：获取过渡状态
>  * useHost：获取宿主元素
>  * useShadowRoot：获取 Shadow DOM 根元素

#### useId()

作用：生成一个 `v-`开头的 唯一 id。

> 这个功能对于客户端与服务端都是稳定的，因此可以安全地在 SSR 应用中使用，不会导致激活不匹配。

```typescript
import { useId } from "vue";

console.log(useId()); // v-0
console.log(useId()); // v-1
console.log(useId()); // v-2
console.log(useId()); // v-3
```

```vue
<template>
  <form>
    <label :for="id">Name:</label>
    <input :id="id" type="text" />
  </form>
</template>
```

若想**改变 id 前缀**，可通过 **`app.config.idPrefix` 属性**来实现：

```typescript
app.config.idPrefix = "haung"; // 全局组件id前缀，必须在app.mount之前定义

app.mount("#app");
```

注意：**必须在 `app.mount()` 挂载之前使用**。



## 项目相关

### jsconfig.json 环境配置

#### 是什么？

目录中出现 `jsconfig.json` 表明该目录是 JavaScript 项目的根目录，`json` 选项指定了`idea` 工具及在编译过程中，可以对JavaScript 项目所在目录下的 `js` 代码做个性化支持。

`jsconfig.json` 是 `tsconfig.json` 的一个子集文件：

- `jsconfig.json`：JavaScript 的配置文件
- `tsconfig.json`：TypeScript 的配置文件

#### 为什么要有？

因为 VSCode 的 JavaScript 主要在两种环境下运行：

- `Scope-no jsconfig.json`：即没有 `jsconfig.json` 文件。在VSCode 打开的 js 文件会被视为独立的单元，只要两个 js 文件之间没有 `import` 显式引用，则他们会被视为不存在通用的上下文。
- `Explicit Project-with jsconfig.json`：即存在 `jsconfig.json` 文件。JavaScript 项目通过 jsconfig.json 文件定义。 目录中出现这样的文件表明该目录是 JavaScript 项目的根目录。文件本身可以列出属于项目的文件，也可以通过配置来排除。

#### 配置项

##### compilerOptions

作用：Vscode 编译器选项。

子选项：

| 属性                           | 描述                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| nolib                        | 不要包含默认的库文件(lib.d.ts)                                                                                              |
| target                       | 指定要使用的默认库(lib.d.ts)。值为 "es3", "es5", "es6", "es2015", "es2016", "es2017", "es2018", "es2019", "es2020", "esnext". |
| module                       | 在生成模块代码时指定模块系统。值为“ amd”、“ commonJS”、“ es2015”、“ es6”、“ esnext”、“ none”、“ system”、“ umd”                           |
| moduleResolution             | 指定如何解析导入模块。值为“node”和“classic”                                                                                     |
| checkJs                      | 启用 JavaScript 文件的类型检查                                                                                             |
| experimentalDecorators       | 为提议的 ES 装饰器提供实验支持                                                                                                 |
| allowSyntheticDefaultImports | 允许从没有默认导出的模块进行默认导入。这不影响代码，只是进行类型检查                                                                                |
| baseUrl                      | 解析非相关模块名称的基础目录                                                                                                    |
| paths                        | 指定相对于 baseUrl 选项计算的路径映射                                                                                           |

```javascript
{
    "compilerOptions": {
        "target": "es5", //     指定要使用的默认库
        "module": "esnext", //     在生成模块代码时指定模块系统
        "baseUrl": "./", // 解析非相关模块名称的基础目录
        "moduleResolution": "node", // 指定如何解析导入模块
        "paths": {
            // 使用 @/xxx 路径别名时，可以 Ctrl+鼠标左键 跳转到指定文件。vue.config.js 配置的 alias 别名无法跳转
            "@/*": ["src/*"]
            // 指定相对于 baseUrl 选项计算的路径映射
        },
        "lib": ["esnext", "dom", "dom.iterable", "scripthost"] // 额外的库文件
    }
}
```

###### **使用 webpack 别名**

要使用 webpack 别名，智能感知需要使用 glob 模式指定路径键。

例如，使用 `ClientApp` 别名:

```json
{
 "compilerOptions": {
 "baseUrl": ".",
 "paths": {
  "ClientApp/*": ["./ClientApp/*"]
 }
 }
}
```

然后用化名

```jsx
import Something from 'ClientApp/foo';
```

##### exclude 排除

`exclude` 属性(glob 模式)告诉编译器**哪些文件不是源代码的一部分**，可以优化性能。

```javascript
{
     "compilerOptions": {
     "module": "commonjs",
     "target": "es6"
     },
     "exclude": ["node_modules"]
}
```

##### include 包含

`include` 属性(glob 模式)**显式地设置项目中的文件**。

如果没有 include 属性，则默认情况下包含包含目录和子目录中的所有文件。 如果指定了 include 属性，则只包含这些文件。

```javascript
{
     "compilerOptions": {
     "module": "commonjs",
     "target": "es6"
     },
     "include": ["src/**/*"]
}
```

提示: `exclude` 和 `include` 中的文件路径相对于 `jsconfig.json` 的位置。

#### **最佳的使用方案**

只要有可能，就应该排除包含不属于项目源代码的 JavaScript 文件的文件夹。 如果工作区中没有 jsconfig.json，VS Code 将默认排除 `node_modules` 文件夹。

下面是一个表格，将常见的项目组件映射到建议排除的安装文件夹:

| 组件                         | 排除的目录                    |
| -------------------------- | ------------------------ |
| node                       | 排除 node_modules 文件目录     |
| webpack webpack-dev-server | 排除 dist 文件目录             |
| bower                      | 排除 bower_components 文件目录 |
| ember                      | 排除 tmp 及 temp 文件目录       |
| jspm                       | 排除 jspm_packages 文件目录    |

#### `tsconfig.json` 配置

当tsc用于将ES6 JavaScript向下级编译为旧版本时，jsconfig.json中的以下编译器选项适用：

| 选项                    | 描述                                                         |
| --------------------- | ---------------------------------------------------------- |
| module                | 指定模块代码生成。 值为“commonjs”，“system”，“umd”，“amd”，“es6”，“es2015” |
| diagnostics           | 显示诊断信息。                                                    |
| emitBOM               | 在输出文件的开头发出UTF-8字节顺序标记（BOM）。                                |
| inlineSourceMap       | 使用源映射发出单个文件，而不是使用单独的文件。                                    |
| inlineSources         | 在单个文件中将源与源图一起发出; 需要设置--inlineSourceMap。                    |
| jsx                   | 指定JSX代码生成：“保留”或“反应”?。                                      |
| reactNamespace        | 指定在针对'react'JSX发出的目标时为createElement和__spread调用的对象。         |
| mapRoot               | 将位置指定为字符串中的uri，其中调试器应该找到映射文件而不是生成的位置。                      |
| noEmit                | 不发起输出。                                                     |
| noEmitHelpers         | 不在编译输出中生成自定义辅助函数，如__extends。                               |
| noEmitOnError         | 如果报告任何类型检查错误，不发起输出。                                        |
| noResolve             | 不将三斜杠引用或模块导入目标解析为输入文件。                                     |
| outFile               | 连接并将输出发送到单个文件。                                             |
| outDir                | 将输出结构重定向到目录。                                               |
| removeComments        | 不向输出发出注释。                                                  |
| rootDir               | 指定输入文件的根目录。用于通过--outDir控制输出目录结构。                           |
| sourceMap             | 生成相应的'.map'文件。                                             |
| sourceRoot            | 指定调试器应该找到JavaScript文件而不是源位置的位置。                            |
| stripInternal         | 不为具有'@internal'注释的代码发出声明。                                  |
| watch                 | 监听输入文件。                                                    |
| emitDecoratorMetadata | 在源中为装饰声明发出设计类型元数据。                                         |
| noImplicitUseStrict   | 不在模块输出中发出“use strict”指令。                                   |

### .prettierrc.js 代码格式化

`prettierrc.js` 是 Eslint + Prettier 的格式化配置文件。

```javascript
module.exports = {
    useTabs: true, // 是否使用 Tab 制表符
    tabWidth: 2, // 首行缩进
    printWidth: 100, // 折行的字符数
    singleQuote: true, // 是否使用单引号（代替双引号）
    jsxSingleQuote: true, // 是否使用单引号（代替双引号）
    trailingComma: 'none', // 是否使用尾逗号，有三个可选值"<none|es5|all>"
    semi: false // 是否自动尾加 ; 分号
}
```

### husky + lint-staged 提交配置

### Webpack 相关

#### 全局注入 less/scss 文件

1、安装 `style-resources-loader` 插件。

```javascript
vue add style-resources-loader
```

2、选择项目使用的预处理器：

![](media/v3/vue-resources-loader选项.png)

3、`vue.config.js` 注入 plugin 插件并编写路径：

```javascript
const { defineConfig } = require('@vue/cli-service')
const path = require('path')

module.exports = defineConfig({
    lintOnSave: process.env.NODE_ENV === 'production',
    pluginOptions: {
        'style-resources-loader': {
            preProcessor: 'less',
            patterns: [path.join(__dirname, '/src/styles/variables.less')]
        }
    }
})
```

### @vueuse/core 库

这个库是专门为 Vue3 的相关业务场景提供了一些解决方案的库，内置了大量的 `hooks` 函数。

#### 导航栏吸顶

##### useWindowScroll()

作用：实现顶部导航栏滑动吸顶。

- `useWindowScroll()` 会返回 `x,y` 两个变量，分别代表滚动的 `scrollLeft` 和 `scrollTop` 距离。

> 直接在导航栏上判断 `y` 是否大于某个阈值即可。

```vue
<template>
    <!-- 当 y 具体顶部 80px 时，显示导航栏 -->
    <nav :class="{ show: y > 80 }"></nav>
</template>

<script>
import { useWindowScroll } from '@vueuse/core'

setup(){
    const { y } = useWindowScroll()

    return  { y }
}
</script>
```

#### 组件数据懒加载

##### 应用场景

​    Vue 组件内`created`、`mounted` 等钩子函数的执行原则是当组件渲染时，**跟着组件的初始化过程走自动执行，开发者无法控制**。而如果一个页面的组件过多（例如商城首页）时，往往会一次性发送很多个请求，导致页面首次加载会很久，这对于页面的性能来说是不合理的浪费，用户体验也比较差。于是，便提出了**`组件数据懒加载`**的解决方案。也可理解为，**组件懒请求**。

##### 解释

​    组件数据懒加载：**只有组件正式进入到视口（用户视野范围内）中时，才会发起组件内部的 `ajax` 请求，否则不请求数据，只渲染组件页面。**

优点：

- 提高页面渲染性能
- 减轻了服务器的压力

如何编写？**`@vueuse/core` 库中的 `useIntersectionObserver` 函数就实现了监听组件是否进入可视区域的功能**。

##### useIntersectionObserver(target,fn)

- 文档：https://vueuse.org/core/useIntersectionObserver/

作用：**监听指定 DOM 元素 `target`是否进入页面的可视化区域**，接着执行 `fn` 回调函数。

###### 语法

```vue
<div ref='target'> Hello! </div>

<script>
import { useIntersectionObserver } from '@vueuse/core'
export default {
    setup(){
        const target = ref(null) // 被监听的 DOM 元素

        const { stop } = useIntersectionObserver(target, ([{ isIntersecting }]) => {
            // isIntersecting : [true|false] 。 true 代表组件进入可视化区域，false 代表组件未进入可视化区域
            // stop：一旦组件被渲染，useIntersectionObserver() 会一直执行，为了避免组件重复进入可视化区域而发送重复请求，在获取到第一次数据之后，就可以执行 stop() 方法来中止监听。
            if(isIntersecting){ // 组件进入可视化区域
                ajax() // 发送请求
                stop() // 中止监听
            }
        })

        return { target }
    }
}
</script>
```

参数：

- **`target`：被监听的 DOM 元素**
- **`fn`：回调函数**
- `threhold`： **贴边的阈值。取值 0.0 - 1。0 ：表示一旦刚刚贴近元素边缘则监听立即为 `true`。**
  - `threshold` 容器和可视区交叉的占比（进入的面积/容器完整面积） 取值为0-1 之间，默认比0大，所以需要滚动较多才能触发进入可视区域事件

返回值： `option` 对象：

- **`isSupported`：当前浏览器是否支持此方法**
- **`stop`：中止请求的方法，（`useIntersectionObserver` 一旦执行，会一直监听）**

###### fn 回调函数的参数

- **`result`：返回一个带有 `isIntersecting` 的数组，需进行解构。【其中 `target` 是被监听的 DOM 元素】**
- **`option`：`useIntersectionObserver` 的内置选项**

#### 图片放大镜

图片放大镜效果在电商网页上是一个非常经典的功能，常用于商品详情中展示。

##### 实现逻辑

- HTML 结构：
  
  - 一个展示图，宽高一致（400*400）
  - 一个可显示/隐藏的预览大图，宽高一致（400*400）
  - 一个可随着鼠标移动的滑动蒙层（200*200）
  
  假设两个容器的宽高都是一致的，蒙层容器的宽高是父容器宽高的一半

![](media/v3/放大镜.png)

前提：

- 蒙层的位置是随着鼠标的移动而移动，所以首先需要获取到鼠标实时的坐标值 `{  x,y }`，而 `@vueuse/core` 库提供了 `useMouseInElement()` 函数来获取这些参数。

##### useMouseInElement(target)

此方法会一直监听鼠标移动的事件，同时实时获取到 **鼠标距离网页左上角的 `x,y` 轴，和鼠标距离 `target` 指定元素容器左上角的 `elementX，elementY` 轴参数**，最后**返回一个 `isOutside` 参数来判断鼠标是否移出 `target` 容器外**。

> 鼠标坐标值的计算：
> 
> - `x`：距离网页左上角的 `scrollLeft` 值
> - `y`：距离网页上边的 `scrollTop` 值
> - `elementX`：鼠标距离 `target`容器左上角的 `scrollLeft` 值
> - `elementY`：元素距离 `target` 容器上边的 `scrollTop` 值
> - `isOutside`：鼠标是否移出图片展示容器

###### 实现过程

通过 `watch()` 实时监听 `elementX` 和 `elementY` 鼠标距离容器位置的参数改变。

- 最大有效可移动范围计算：

> 假设展示容器的宽高是 `400*400`，蒙层滑块的宽高是 `200*200`：
> 
> - **`elementX`  和 `elementY` 都是以蒙层滑块的中心点向左上角做距离计算的**，所以在判断蒙层滑块距离父容器左上角的`left` 和 `top` 实时位置应该是 ：
>   - `left = elementX  - 蒙层盒子宽度一半(100) `
>   - `top = elementY - 蒙层盒子高度一半(100)`
> - 而移动范围则是`(蒙层容器的宽度 - 50%)  +  父容器剩余可移动范围（400 - 100）`
>   - `100 < elemengX < 300`
>   - `100 < elementY < 300`
> 
> ![](media/v3/放大镜可移动范围计算.png)
> 
> ![](media/v3/放大镜可移动范围计算2.png)
> 
> - 有效移动范围内的换算关系：
>   - `left = 滑块中心点距离左侧距离 - 蒙层滑块宽度一半`
>   - `top =  滑块中心点距离顶部距离 - 蒙层滑块宽度一半`
> 
> ![](media/v3/放大镜可移动范围计算3.png)

```javascript
import { ref, watch } from 'vue'
import { useMouseInElement } from '@vueuse/core'
export default {
    name: 'GoodsImage',
    props: {
        images: {
            type: Array,
            default: () => []
        }
    },
    setup() {
        const currentIndex = ref(0)

        const target = ref(null)
        /**
         * elementX : 鼠标距离展示容器左上角的 left 值
         * elementY : 鼠标距离展示容器左上角的 top 值
         */

        const left = ref(0)
        const top = ref(0)
        const { elementX, elementY, isOutside } = useMouseInElement(target)
        watch([elementX, elementY], () => {
            // x 轴
            if (elementX.value < 100) {
                left.value = 0
            } else if (elementX.value > 300) {
                left.value = 200
            } else {
                left.value = elementX.value - 100
            }

            // y 轴
            if (elementY.value < 100) {
                top.value = 0
            } else if (elementY.value > 300) {
                top.value = 200
            } else {
                top.value = elementY.value - 100
            }
        })
        return { currentIndex, target, left, top }
    }
}
```

```vue
<!-- 蒙层滑块容器 -->
<div class="layer" :style="{ left: left + 'px', top: top + 'px' }"></div>
```

- 控制大图背景移动

> 前提：
> 
> 1、大图的小图的比例是 2:1
> 
> 故计算公式应该为**小图的定位距离 * 2，大图背景的移动始终是跟着小图走的**。

###### 最终代码

```vue
<template>
    <div class="goods-image">
        <div
            class="large"
            v-show="!isOutside"
            :style="[
                {
                    backgroundImage: `url(${images[currentIndex]})`,
                    backgroundPositionX: `${bg.x}px`,
                    backgroundPositionY: `${bg.y}px`
                }
            ]"
        ></div>
        <div class="middle" ref="target">
            <img :src="images[currentIndex]" alt="" />
            <div class="layer" :style="{ left: left + 'px', top: top + 'px' }" v-show="!isOutside"></div>
        </div>
        <ul class="small">
            <li
                v-for="(img, i) in images"
                :class="{ active: currentIndex === i }"
                :key="i"
                @mouseenter="currentIndex = i"
            >
                <img :src="img" alt="" />
            </li>
        </ul>
    </div>
</template>

<script>
import { ref, watch } from 'vue'
import { useMouseInElement } from '@vueuse/core'
export default {
    name: 'GoodsImage',
    props: {
        images: {
            type: Array,
            default: () => []
        }
    },
    setup() {
        const currentIndex = ref(0)

        const target = ref(null)
        /**
         * elementX : 鼠标距离展示容器左上角的 left 值
         * elementY : 鼠标距离展示容器左上角的 top 值
         */

        const left = ref(0)
        const top = ref(0)
        const bg = ref({ x: 0, y: 0 }) // 大图x\y 轴数据
        const { elementX, elementY, isOutside } = useMouseInElement(target)
        watch([elementX, elementY], () => {
            // x 轴
            if (elementX.value < 100) {
                left.value = 0
            } else if (elementX.value > 300) {
                left.value = 200
            } else {
                left.value = elementX.value - 100
            }

            // y 轴
            if (elementY.value < 100) {
                top.value = 0
            } else if (elementY.value > 300) {
                top.value = 200
            } else {
                top.value = elementY.value - 100
            }

            // 大图是小图的2倍，所以这里 * 2 只是做一个 background-position 的位置还原。
            bg.value.x = -left.value * 2
            bg.value.y = -top.value * 2
        })
        return { currentIndex, target, left, top, bg, isOutside }
    }
}
</script>

<style scoped lang="less">
.goods-image {
    width: 480px;
    height: 400px;
    position: relative;
    display: flex;
    .large {
        position: absolute;
        top: 0;
        left: 412px;
        width: 400px;
        height: 400px;
        z-index: 500;
        box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        background-repeat: no-repeat;
        background-size: 800px 800px;
        background-color: #f8f8f8;
    }
    .middle {
        width: 400px;
        height: 400px;
        background: #f5f5f5;
        .layer {
            width: 200px;
            height: 200px;
            background: rgba(0, 0, 0, 0.2);
            left: 0;
            top: 0;
            position: absolute;
        }
    }
    .small {
        width: 80px;
        li {
            width: 68px;
            height: 68px;
            margin-left: 12px;
            margin-bottom: 15px;
            cursor: pointer;
            &:hover,
            &.active {
                border: 2px solid @xtxColor;
            }
        }
    }
}
</style>
```

### 表单校验

在不使用 `elementUI` 、`vantUI` 等封装好的 UI 库时，还有其他专门针对表单校验规则的插件，如 `async-validate`、`vee-validate` 等。其中`async-validate` 更多的是关注组件自己的变量，而 `vee-validate` 自带了封装的 `Form` 和 `Field` 并按照它给定的语法来编写规则。

#### vee-validate

作用：这是一个自带`Form` 和 `Field` 表单组件的校验库。支持 Vue2\3。

文档：https://vee-validate.logaretm.com/v4/guide/components/validation#form-level-validation 

##### 安装

```shell
yarn add vee-validate@next
```

##### 引入表单组件

`vee-validate` 自带了 `Form` 和 `Field` 组件，不需要我们再对表单输入框进行二次封装，直接取用即可。

```javascript
import { Form,Filed } from 'vee-validate'

export  default {
    components: {
        Form,Field
    }
}
```

```vue
<Form>
    <Field></Field>
</Form>
```

- `<Form>` 组件会被渲染为 `<form>` 标签
- `<Field>` 会被渲染为 `<input/>` 标签

##### 定义校验规则

`Form` 组件可定义 `validation-schema` 属性，用来接收该表单的校验规则对象。

- 定义表单对象，**建议使用 `reactive()` 方法来保持响应性**。

- 校验规则对象定义语法：
  
  - 表单校验规则对象是**一个普通的 JS 对象，其校验属性是一个函数体，它会接收一个 `value` 参数，表示该校验属性对应表单对象属性的 `value` 值**。
  - 同时**返回 `[true| false]` 来表示该表单属性是否校验通过**。

```java
export default {
    setup(){
        // 定义表单对象，建议采用 reactive() 来保持响应式
        const formData = reactive({
            account: '',
            password: ''
        })

        // 定义表单校验规则对象
        const rules = {
            // 对应表单项属性的校验函数
            account: (value) => {
                if(!value) return '请输入用户名'
                return true
            },
            password: (value) => {
                if(!value) return '请输入密码'
                return true
            }
        }

        return { formData,rules }
    }
}
```

- 注：**`<Form>` 组件的校验规则对象与表单对象的属性名需一致**。

```vue
<Form :validation-schema="rules" autocomplete="off">
    <Field name="account" v-model="formData.account"></Field>
    <Field name="password" v-model="formData.password"></Field>
</Form>
```

- **`<Field>` 组件通过 `name` 属性来绑定校验规则属性的指向**

##### 校验错误提示

`Form` 组件提供了 **`v-slot="{ error }"`  的 `slot` 定义来返回 `errors` 错误信息对象**。

- 当校验通过时， `errors` 是空对象
- 当校验不通过时，`errors` 是一个包含`表单属性名 : 错误信息` 的对象

可通过判断错误信息对象是否为空，来显示/隐藏自定义错误提示内容：

```vue
<Form :validation-schema="rules" v-slot="{ errors }">
    <Field name="account" v-model="formData.account" placeholder="请输入用户名" :class="{ 'error': error.account }" ></Field>
    <div class="error" v-if="errors.account">
      <i class="iconfont icon-warning" />{{ errors.account }}
    </div>
</Form>
```

##### 绑定自定义组件

当想要使用 `Field` 绑定到一个特定的自定义组件，而非一个 `input` 浏览器原生标签时，可通过 **`as`** 属性来指定渲染的自定义组件，并做出相同的配置与操作。

例如：想要使用 `<Field>` 绑定到 `<checkbox>` 自定义组件上，但同时又拥有与 `input` 标签相同的功能与配置。

```vue
<Field as="checkbox" v-model="formData.isAgree">
    <span>我已同意</span>
</Field>
```

- **`<Field>` 会渲染成 `chekbox` 组件的样子，同时让其具备输入校验的功能。**

##### 表单校验方法

`vee-validate` 插件支持**给 `Form` 组件绑定一个 `ref` ，并在 `setup()` 中调用 `<Form>` 组件对象中的 `validate()` 方法来做出整个表单的 `Field` 输入校验**。

###### validate()

- `validate()` 方法返回一个 Promise 对象，其中包含：
  - **`errors`错误对象集**
  - **`results`：表单属性集**
  - **`valid` 是否通过校验**

通过判断 `valid` 属性来校验表单是否全部通过校验，以进一步做业务处理。

```vue
<Form ref="fm" :validation-schema="rules">

</Form>
```

```java
setup(){
    const fm = ref(null)
    async function login(){
        const { valid } = await fm.value.validate()

        // 表单校验通过
        if(valid) {
             // ...   
        }
    }

    return { fm }
}
```

### Svg-Icon 组件封装

`<svg>` 标签是大型项目中经常会用到的一种技术，它可由JS 细节化操作，比 `img` 图片标签更灵活，且不需要请求数据，更利于性能优化。它常常被用来作为项目中一些小型的 `icon` 字体图标来展示。

而由于 `svg` 可能会被大量使用，所以最好是将其作为一个通用组件封装起来。

#### 组件封装

```vue
<template>
  <!-- 如果是外部链接的 svg 资源，则使用 div 包裹 -->
  <div v-if="isExternal" :style="externalIconStyle" class="svg-external-icon svg-icon" :class="className" v-on="$attrs"></div>
  <!-- 如果是项目内部的 svg 资源，则直接用 svg 标签展示 -->
  <svg v-else class="svg-icon" :class="className" aria-hidden="true" v-on="$attrs">
    <use :xlink:href="iconStyle" />
  </svg>
</template>

<script setup>
/**
 * svg: <svg></svg> 图标只需传入对应的 <use xlink:href=""></use> 值即可
 */
import { computed, defineProps } from 'vue'
import { isExternal as external } from './validate'

const props = defineProps({
  icon: {
    // svg 引用的名称，由 svg-sprite-loader 插件解析之后的 symbolId 来决定，通常为 `name` ： 即 svg 文件名
    type: String,
    default: ''
  },
  // svg 图标的额外自定义类名
  className: {
    type: String,
    default: ''
  }
})

/**
 * 判断是否为外部链接的 svg 图标
 */
const isExternal = computed(() => external(props.icon))

/**
 * 外部图标的样式
 */
const externalIconStyle = computed(() => {
  return {
    mask: `url(${props.icon}) no-repeat 50% 50%`, // mask: svg 图标的背景
    [`-webkit-mask`]: `url(${props.icon}) no-repeat 50% 50`
  }
})

/**
 * 项目内部 svg 资源的样式
 * icon: svg 文件名
 * #icon-${icon}: 根据 id 来找到对应的 svg 图标
 */
const iconStyle = computed(() => `#icon-${props.icon}`)
</script>

<style lang="scss" scoped>
.svg-icon {
  width: 1em;
  height: 1em;
  vertical-align: -0.15em;
  fill: currentColor; // fill 颜色填充：currentColor 根据 color 属性来指定
  overflow: hidden;
}

.svg-external-icon {
  background-color: currentColor;
  mask-size: cover; // 背景填充
  display: inline-block;
}
</style>
```

> `validate.js`：
> 
> ```javascript
> // 判断是否是以 https|mailto|tel 开头的外部链接资源
> export function isExternal(path) {
>   return /^(https?:|mailto:|tel:)/.test(path);
> }
> ```
> 
> `main.js`:
> 
> ```javascript
> import SvgIcon from '@/components/Svg-Icon'
> 
> const app = createApp('#app')
> app.component('Svg-Icon',SvgIcon)
> 
> ...
> ```
> 
> ```vue
> <svg-icon icon="info"></svg-icon> <!--本地 info.svg -->
> <svg-icon icon="http://res.ldgsunday.club/user.svg"></svg-icon> <!-- 外部 svg 资源 -->
> ```

#### svgo 压缩

`svgo` 是用于压缩指定文件的库。**可通过 `svgo.yml` 配置文件来压缩某个目录下的所有 `svg` 图标，同时可以清除它们的 `fill` 或其他属性**。

- **清除了 `svg` 的 `fill` 属性，后续可动态通过 `color` 来填充**。

安装：

```shell
npm install --save-dev svgo
```

假设`src/icons/` 下有一个 `svg` 目录存有 `svg` 文件，和 **`svgo.yml`** 配置文件：

![](media/v3/svgo.png)

##### svgo.yml 配置文件

```yaml
# replace default config

# multipass: true
# full: true

plugins:
    # - name
    #
    # or:
    # - name: false
    # - name: true
    #
    # or:
    # - name:
    #     param1: 1
    #     param2: 2

    - removeAttrs: # 删除 svg 标签的以下属性
          attrs:  
              - "fill"  # fill 颜色填充
              - "fill-rule"  # 颜色填充规则
```

- 配置运行指令：

```javascript
"script": {
    "svgo" "svgo -f src/icons/svg --config=src/icons/svg"
}
```

`npm run svgo` 运行压缩结果：

![](media/v3/svgo 压缩结果.png)

#### 批量引入 svg 资源

- **通过 `require.context()` 方法找到指定 `svg` 目录并给定 `.svg` 后缀名来引入所有的 `svg` 文件，最后统一引入到项目中**。

`icons/index.js`：

```javascript
const req = require.context('./svg',false,/\.svg$/) // requireAll([目录],false,[文件名后缀])

// requireContext.keys(): ['./info.svg','./user.svg']
const requireAll = requireContext => requireContext.keys().map(requireContext) // 在 ./svg 目录下查找到的所有 svg 文件

requireAll(req) // 批量引入到项目中
```

`main.js`

```javascript
import '@/icons'
```

注：**`requireAll()` 引入的都是一个个 `Module` 对象，代表一个个文件模块，如果引入的结果是一个个 `data/xml; base64...` 字符串则代表引入失败**。

```javascript
console.log(requireAll(req));
```

![](media/v3/requireAll()-svg.png)

#### Webpack 打包优化

##### svg-sprite-loader 压缩

> 一个用于创建 svg 雪碧图的 Webpack Loader。

简介：**`svg-sprite-loader` 会把你引入的 `svg` 塞到一个个 `symbol` 中，合成一个大的 `svg`，最后将这个大的 `svg` 放入 `body` 中。`symbol` 的 `id` 如果不特别指定，就是你的文件名**。

通过 `svg-sprite-loader` 插件将指定目录下的 `svg` 图片进行打包并配置其 `symbolId`，给后续 `requireAll()` 进行引用。

`vue.config.js`：

```javascript
const { defineConfig } = require('@vue/cli-service');
const path = require('path');

function resolve(dir) {
  return path.join(__dirname, dir);
}
module.exports = defineConfig({
  chainWebpack: config => {
    // set svg-sprite-loader
    config.module.rule('svg').exclude.add(resolve('src/icons')).end();
    config.module
      .rule('icons') // 目录名
      .test(/\.svg$/) // 查找的文件后缀名
      .include.add(resolve('src/icons')) // 指定目录下
      .end()
      .use('svg-sprite-loader')  // 使用的 loader
      .loader('svg-sprite-loader')
      .options({ // 为每个 svg 图标对象配置 id
        symbolId: 'icon-[name]'
      })
      .end();
  }
});
```

### 子组件未及时渲染接口数据

vue3 使用的是组合式API，他的 `setup`函数是执行在`beforeCreate`这个生命周期之前的。父组件通过 `props`正常赋值传给子组件是不会发生数据不实时响应。

但是当数据是请求后端获取的数据时，就会出现数据不实时响应。因为在获取数据之前子组件已经加载，渲染完成了。所以这个时候接受父组件的异步数据不会实时更新。

要解决这个问题就得用到watch监听函数了，利用watch监听父组件传过来的值，当值发生变化时，执行相应的操作。

需要注意的是：

```javascript
watch(() => form.value,(val) => {},{ deep: true,immediate: true })
```

**`watch` 监听的必须是 `() => form.value` 回调函数写法，这样能不断执行并返回改变后接收到的数据，如果是 `[form.value]` 的格式则无法监听到。**

# Vuex4

## 使用 Vuex

Vue4 的语法与 Vue3 基本一致，只是在某些部分贴近了 `composition API` 而做出了部分改动。

### 安装

```shell
npm install vuex@latest
```

> Vue3 更偏向于使用 `Pinia` 【Vuex5 的集成】

### createStore() 初始化

> Vue 3.x：采用 `createStore()` 函数来代替 `new Vuex.Store()` 构建。内部配置不变。

```javascript
import { createStore } from 'vuex'

export default createStore({
  state: {
  },
  getters: {
  },
  mutations: {
  },
  actions: {
  },
  modules: {
  }
})
```

### 挂载 Store

- 在 `main.js` 中通过 `.use()` 挂载到全局

```javascript
import store from './store'

const app = createApp(App).use(store).mount('#app')
```

### 访问 Store

- 使用 `useStore()` 导出 Store 实例对象，即等同于 `this.$store`。

```javascript
import { useStore } from 'vuex'

setup() {
    const store = useStore()

    console.log(store.state.count) // 1
    store.commit('add',1)

    return {}
}
```

#### 响应式处理

当在 `setup()` 对 `store` 中的数据进行解构时，会使得 `store.state` 的数据失去响应性：

```javascript
import { useStore } from 'vuex'

setup(){
    const store = useStore()

    return { 
        count: store.state.count // 会失去响应式
    }
}
```

可使用以下 2 种方案解决：

- 不解构，导出 `store.state` 

```javascript
import { useStore } from 'vuex'

setup(){
    const store = useStore()

    return { 
        state: store.state
    }
}
```

```vue
<template>
    <div> {{state.count}} </div>
</template>
```

- 使用 `toRefs()` 重置响应性：

```javascript
import { useStore } from 'vuex'
import { toRefs } from 'vue'
setup(){
    const store = useStore()

    return { 
        ...toRefs(store.state)
    }
}
```

```vue
<template>
    <div>{{ count }}</div>
</template>
```
