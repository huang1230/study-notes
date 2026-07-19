# Pinia

## 介绍

`Pinia` 是 2019年 11月左右被设计出来，同时兼容Vue2、Vue3 的状态管理工具，类似于 Vuex。

`Pinia` 是 Vue 专属的库，主要用于管理跨组件/页面的全局共享状态。在语法上，更偏向于 Vue3 的 `composition API ` 语法来编写程序，对于单页应用来说，`Pinia` 的很好的选择，但对于 SSR 项目，`Pinia` 会存在安全漏洞。

> 中文文档：https://pinia.web3doc.top/

好处：

- dev-tools 支持
  - 跟踪动作、突变的时间线
  - Store 出现在使用它们的组件中
  - time travel 和 更容易的调试
- 热模块更换
  - 在不重新加载页面的情况下修改您的 Store
  - 在开发时保持任何现有状态
- 插件：使用插件扩展 Pinia 功能
- 为 JS 用户提供适当的 TypeScript 支持或 **autocompletion**
- 服务器端渲染支持   

## 与 Vuex 的区别

- `Pinia`：适用于小型单页应用，更方便快捷。
  - 具备 `state`、`getters`、`action` 三种概念结构，等同于组件中的`data`、`computed` 和 `method`。
  - 偏向于 `Vue3`  语法，`vite` 构建
- `Vuex`：适用于中大型单页应用
  - 具备 `state`、`getters`、`mutations`、`actions` 四种概念结构
  - 偏向于 `Vue2`  语法，`vue-cli` 构建

### 对比 Vuex

`Pinia` 一开始是为了探索 Vuex 的下一代是什么样子的，结合 Vuex 5 的核心团队想法，然而 `Pinia` 与 Vuex5 的大部分内容基本一致，最终使用 `Pinia` 代替了 Vuex 5，并成为了一个新的方案推出。

与 Vuex 相比，`Pinia` 的API语法更简洁、更贴近 Vue3 的 `composition API`  规范，同时，还能跟 TypeScript 做类型判断的支持。

#### 与 Vuex3.x/4.x 对比

> Vue 3.x => Vue2    Vue 4.x => Vue3

- `Pinia` 中**不存在 `mutation`** 的想法，它在 Vuex 中被认为是不必要的
- 无法额外封装库来支持 TypeScript 语言
- **不需调用注入函数，可以通过对象 `.` 语法来实现 `Pinia` 数据的操作**，更贴近原生写法
- **不再有 `modules` 的嵌套关系结构，`Pinia` 主打平面结构**，但也支持 Store 之间的交叉组合。
- **没有 `namespaced` 命名空间**。`Pinia` 的 Store 仓库都是默认各自独立的。

## 开始使用

### 安装

```shell
yarn add pinia
# 或者使用 npm
npm install pinia
```

> 提示：**如果使用的是 `Vue2`，则还需额外安装 `    ` 依赖包**

注意：**如果项目使用的是 `vue-cli` 构建，则需要额外安装 `vue-cli-plugin-pinia`。**

### 注入

#### Vue3 写法

```javascript
import { createPinia } from 'pinia'

const app = createApp(App)

app.use(createPinia())  // 装载 pinia 工具

app.mount('#app')
```

注意：**`createPinia` 一定要 `()` 执行**，否则会报错 `getActivePinia was called with no active Pinia. Did you forget to install pinia?`。

#### Vue2 写法

如果是 Vue2，则需要额外引入一个 `PiniaVuePlugin` 插件注入到 `new Vue()` 的根目录。

```javascript
import { createPinia,PiniaVuePlugin } from 'pinia'

Vue.use(PiniaVuePlugin)

const pinia = createPinia()

new Vue({
    el: '#app',
    ...
    pinia // 注意同一个 `pinia` 实例可以在多个 Vue 应用程序中使用
})
```

### defineStore() 创建 Store

`defineStore()` 方法是 `Pinia` 提供的用于创建 Store 仓库的构建函数，等同于 Vuex 的 ` new Store()`。

> `Store` 即状态管理对象。

#### 引入

```javascript
import { defineStore } from 'pinia'
```

#### 语法

`defineStore()` 接收两个参数：

- `name`： **仓库名称，唯一 id**。
  
  - **`Pinia` 实行扁平化管理全局状态；根据不同的属性及应用范围将涉及到的状态封装到一个子仓库中管理，并设定一个唯一标识名称 ID** 。
  - `Pinia` 使用它来将 store 连接到 devtools
  - 可以理解为，**`Pinia` 摒弃了 Vuex 的全局状态管理，而注重使用 Vuex 的 `module` 机制，可以创建多个 `store` 对应子仓库 `module`，即使是只有一个，也要创建对应名称的 `store` 子仓库**。

- `option`：一个 Setup 函数 或者 Option 配置对象

`src/store/index.js`：

```javascript
// 返回的引用对象命名为: useXxxStore
export const useXxxStore  = defineStore('main',{
    // ...options
})
```

注意：**`defineStore` 返回的是一个 `hook` 函数，为了统一 `hooks` 概念及用户习惯。`Pinia` 规定 `defineStore()` 创建的每个 `store` 子仓库都使用 `useXxxStore` 的命名规范**。表示为：

- `useXxxStore`：`use` 开头，`Store` 结尾，中间的 `Xxx` 表示具象化仓库名称。

理解如图：

![](media/pinia/pinia-仓库管理机制.png)

##### store -> options 配置

> `defineStore()` 的第二个参数

传入结构：

```javascript
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user',{
    state: () => {
        return { userName: '',age: 0}
    },
    getters: {
        getAge(state){
            return state.age + 1
        }
    },
    actions: {
        setUserName(name){
            // 这里的 this === state
            this.userName = name
        }
    }
})
```

参数配置：

- `state`：**状态对象。必须是一个函数，为了避免全局空间的数据污染。相当于组件的 `data(){}`。**
  - 跟 `vue2` 的 `data(){}` 一样。根组件的 `data` 是一个对象，而子组件必须是一个 `data(){}` 函数。也是为了避免组件之间的数据污染。
  - `Vuex` 的 `state` 选项是一个对象，是因为它依赖着 `root` 根对象，有 `namespace` 命名空间的配置选项。
- `getters`：**配置获取 `state` 状态的方法。相当于组件的 `computed`**。
- `actions`：**配置用以设置 `state` 状态的方法，通常会涉及到接口调用的异步代码，相当于组件的 `methods`**。

###### `Pinia` 与 `Vuex` 关系结构模型对比：

![](media/pinia/pinia与vuex的关系模型对比.png)

##### store -> setup 配置

> `defineStore()` 的第二个参数

- 就跟组件的 `setup()`一样：
  - **`ref()` ：相当于 `state` 状态**
  - **`computed()`：相当于 `getters` 获取方法**
  - **`function 方法`：相当于 `actions` 方法**

```javascript
import { ref,computed } from 'vue'

export const useUserStore = defineStore('user',() => {
    const user = ref({ userName: 'jack' }) // state

    const userName = computed(() => user.value.userName) // getters

    const setUserName = () => { // actions
        user.serName.value = 'Jack'
    }

    return { user,userName,setUserName }  // 最终暴露给外部即可
})
```

### 使用 Store

Vue3 由于有 **`混合式`** 和 **`<script setup> 语法糖`** 两种组件写法，所以也分为两种形式：

#### setup() 中使用

在 `setup()` 中使用 Store，直接理解为 `hooks` 函数通过 `import` 引入即可。

```vue
<script>
import { useUserStore, useMenuStore } from '@/store/index'
export default {
  setup(prop, ctx) {
    const userStore = useUserStore()
    const menuStore = useMenuStore()
    console.log(userStore) // {$id: 'user', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
    console.log(menuStore) // {$id: 'menu', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
    return {}
  }
}
</script>
```

#### \<script setup> 语法糖中使用

```vue
<script setup>
import { useUserStore, useMenuStore } from '@/store/index'
const userStore = useUserStore()
const menuStore = useMenuStore()

console.log(userStore) // {$id: 'user', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
console.log(menuStore) // {$id: 'menu', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
</script>
```

#### Store 实例对象内部结构

##### `actions` 为啥能使用 `this`？

先看被封装的 Store 状态管理对象，Store 会成为一个 **Proxy 对象**：

![](media/pinia/pinia-store 状态管理对象内部结构.png)

以上这些 `$` 开头的属性都是 Store 实例对象的属性，可直接调用。

由此可以看出，**`pinia` 会将 `defineStore()` 方法传入的 `state`、`getters`、`actions` 配置最终都集成为 Store 对象的一级成员，所以在 `actions` 中才可以使用 `this`。**

其中：

- `defineStore()` 传入的第一个参数即唯一标识，会转化为 `$id`
- ``state`  状态数据会被封装到 **`$state`** 中，这些都是 Store 的实例对象数据，可直接调用。

#### 提取 state 状态

`Pinia` 封装的每个 Store 对象都会将每个状态集成为一级成员，可直接调用。没有 Vuex 类似的 `commit`、`dispatch` 等等规则。

- 可以直接将整个 `store` 返回给 `template` 使用：

```vue
<template>
  <div>
    <p>state: {{ userStore.age }}</p>
    <p>getters: {{ userStore.getUserName }}</p>
    <button @click="changeUser">修改 User</button>
  </div>
</template>

<script>
import { useUserStore } from '@/store/index'
export default {
  name: '',
  setup(prop, ctx) {
    const userStore = useUserStore()
    console.log(userStore.age) // state: 0
    console.log(userStore.getUserName) // getters: ''

    userStore.setUserName('Jack') // action 方法

    return { userStore }
  }
}
</script>
```

###### 注意事项：

- 在组件上使用：**Store 对象是用 `reactive()` 方法封装的，所以不需要像 `ref()` 一样为每个调用的变量后面添加 `.value`。**
- 而在 Store 定义时： **还是按照正常的 `ref() .value`语法来定义**。

```javascript
import { isReactive } from 'vue'

console.log(isReactive(userStore)) // true
```

### 保持 store 数据的响应性

需要注意：

> **由于 Store 对象是 `reactive()` 实现的，所以它的 `state` 、`getters` 成员数据不可以被解构到本地变量，不可以通过 `=` 赋值给本地变量，否则会失去响应性。不过 `actions` 方法是可以解构的**。

会失去响应性的操作：

```javascript
import { useUserStore } from '@/store'

const userStore = useUserStore()

const userName = userStore.getUsetName // 会失去响应性
const { userName,age } = userStore // 会失去响应性
```

如果想要**单独解构出 Store 对象中的 `state` 和 `getters` 成员数据，且保持响应性**，有两种方式：

#### computed()

第一种，比较麻烦：

> 通过 `computed()` 重新包装为一个计算变量。

```vue
<template>
  <div>
    <p>state: {{ userStore.age }}</p>
    <p>getters: {{ userStore.getUserName }}</p>
    <button @click="changeUser">修改 User</button>

    <p>state: {{ age }}</p>
    <p>getters: {{ userName }}</p>
  </div>
</template>

<script>
import { useUserStore } from '@/store/index'
import {  computed } from 'vue'
export default {
  name: '',
  setup(prop, ctx) {
    const userStore = useUserStore()
    // const userName = userStore.getUserName // 会失去响应性
    // const { userName, age } = userStore // 会失去响应性

    function changeUser() {
      userStore.setUserName('Jack') // action 方法
      userStore.setAge() // action 方法
    }

    // 这里使用 computed 会使得 userName 和 age 保持响应性
    return { userStore, changeUser,userName: computed(() => userStore.getUserName), age: computed(() => userStore.age) }
  }
}
</script>
```

#### storeToRefs()

第二种，可以通过 `Pinia` 提供的 **`storeToRefs()`** 方法来**保持它们的响应性**。重新包装一次 Store 对象，使其可以被解构。

```vue
<template>
    <p>state: {{ age }}</p>
    <p>getters: {{ userName }}</p>

    <button @click="changeUser">修改User</button>
</template>

<script>
import { useUserStore } from '@/store/index'
import { storeToRefs } from 'pinia'
export default {
  name: '',
  setup(prop, ctx) {
    const userStore = useUserStore()
    // const { userName, age } = userStore // 会失去响应性

    const { userName, age } = storeToRefs(userStore) // 具备响应性
    function changeUser() {
      userStore.setUserName('Jack') // action 方法
      userStore.setAge() // action 方法
    }

    return { changeUser, userName, age }
  }
}
</script>
```

## 核心概念

### State

**State 是 Store 的核心部分，用于存储共享的状态数据**。

在 `Pinia` 中，`state` 部分通常被定义为一个返回初始状态对象的函数体，这是为了让 `Pinia` 可以同时支持服务端与客户端的渲染。

- 且推荐是 `() => {}` 箭头函数的形式，这有利于 TypeScript 语言的类型推断语法。

> 为什么最好是一个函数体？
> 
> 原因：这是**为了避免在 SSR 服务端渲染中，页面发起交叉请求时，造成可能的数据空间污染，而设定一个函数作用域来规避这种情况的发生**。

#### 定义 State

##### option 选项语法

```javascript
export const useUserStore = defineStore('user', {
    state: () => {
        return  {
            userName: ''
        }
    }
})
```

##### setup 函数语法

```javascript
export const useUserStore = defineStore('user',() => {
    return {}
})
```

注：**一定要 `return` 返回**。

#### 访问 state

> 注：**若使用的是 Vue2，则在`Pinia` 中，`state` 实行的原则与 Vue2 的 `data` 选项一致，如果后面想为 `state` 添加新的数据，需通过 `Vue.set()` 方法来实现注入**。

默认情况下，可以直接通过 `store` 实例对象来直接访问与写入 `state` 状态。

```javascript
const userStore = useUserStore()

userStore.age // 11
```

**注意：每个Store 都是 reactive() 函数封装的，内部会对所有 ref() 定义的 state 数据自动解包，所以在组件 setup() 种访问时，不需要加上 .value**。

#### 修改 state

`Pinia` 提供了 4 种方式来可以实现对 `state` 状态数据的修改操作。

##### . 直接修改

`Pinia` 的 Store 对象支持直接通过 `.`  语法来直接修改 `state` 的某个状态数据。

```javascript
const userStore = useUserStore()

userStore.age += 1 // 修改单个状态
```

##### 批量修改 $patch()

若遇到需要一次性修改多个 `state` 状态时，可通过 Store 实例对象的 `$patch()` 方法来实现

> Vuex 通常是定义多个 `mutaions`，这会比较麻烦。

它有两种写法：

###### 对象传参

```javascript
const userStore = useUserStore()

userStore.$patch({
    age: 18,
    name: 'Jack'
})
```

- **`$patch()` 方法会将 `userStore` 中同名状态的值修改为 `$patch()` 传入的值**。

###### 函数传参 (推荐)

对象传参的方式比较固定化，不适合逻辑复杂的情况。如果是需要对数组、对象本身进行计算后赋值，则需要函数的形式来完成。

> **传入的函数会接收一个 `state` 对象，它 === store 实例中的 state**。

```javascript
const userStore = useUserStore()

userStore.$patch((state) => { // state === userStore 中的 state
    state.age = 18
    state.name = 'Jack'
    state.address.push('湖南省郴州市') // 这种情况在对象结构上实现是比较麻烦的，用函数则会方便很多
})
```

##### actions 方法修改

通过`actions` 封装的方法来修改 `state` 中的状态数据是比较友好的。

`useUserStore.js`：

```javascript
export const useUserStore = defineStore('user',{
    state => () => { name: '',age: 0 },
    getters: {},
    actions: {
       setFields() {
           this.age = 18
           this.name = 'Jack'
       }
    }
})
```

##### $state 修改

Store 对象的 `state` 会被封装到实例的 `$state` 中，可以直接为其赋值来实现替换、新增原有 `state` 对应状态的操作。

```javascript
console.log(personStore) // { name: '黄开军',address: '' }  
personStore.$state = { name: 'Jack',age: 18 }
console.log(personStore) // { name: 'Jack',address: '',age: 18 }  

// 直接替换 $state 会同步到整个 personStore 对象上
```

注：**同名 `state` 会被覆盖，不同名则会新增到 `state` 状态上**。

注意：**并不能通过为 `$state` 赋值 `null | undefined` 来清除 `state` 状态，`Pinia` 会阻止这个行为。**

#### 替换 state

用 `createPinia()` 方法创建后的 `pinia` 实例对象，可以暂存起来，其中 `pinia.state.value` 是整个 Pinia 应用中所有 Store 的 `state` 状态数据。

```javascript
import { createPinia } from 'pinia'
window.pinia = createPinia()

console.log(window.pinia.state.value) // Proxy{person: {name: '黄开军', salary: '', address: Array(0)}}


const personStore = usePersonStore()

console.log(personStore.$state)  // undefined  被置空了
```

#### 监听 state

有两种方式：

##### $subscribe(fn,option)

Store 实例对象提供的 `$subscribe()` 方法可以监听 `state` 状态数据的改变，相当于 `watch`。

###### 语法

```javascript
personStore.$subscribe((mutation,state) => {
    // ...
})
```

###### 参数

`$subscribe()` 接收两个参数：

- **`fn`**：**回调函数，当 `state` 的某个状态数据改变时，则执行**。
  
   该回调函数接受 **`mutation` 和 `state`** 两个参数：
  
  - **`mutation`**：一个对象，其中包含：
    
    - **`events`**：一个数组 `[]` ，**存储 state 中每个属性的更改动作，可理解为 state 的修改记录**。有 n 个属性被修改/新增就有 n 个数组成员。
      
      其中包含：
      
      - **`key`：修改的 `state` 状态名**
      - **`newValue` ： 修改后的新值**
      - **`oldTarget`： 修改前属性所属的 state 对象**
      - **`oldValue`： 修改前的旧值**
      - **`target`：修改时属性所属的 state 对象**
      - **`type` ： `[set|add]`。**
        - 当前属性的修改动作，如果是**修改属性值则为 set，若是新增属性则是 add**。
    
    - **`storeId`**：当前 `store` 对象的**唯一标识名称** => `$id`
    
    - **`type`**： **`[direct | patch object | patch function]`**
      
      - 通过 **actions、直接 store.xx = 赋值**修改的则取值为 `direct`
      - 通过 **$patch() 并传入 option 选项对象**形式修改的，则取值为 `patch object`
      - 通过 **$patch() 并传入 setup() => {} 函数体**修改的，则取值为 `patch function`
    
    - **`payload`**： *只有 patch object 形式会触发*。**当前监听的 store 对象的 state 状态数据对象**。用来传递给 $patch() 方法
  
  - **`state`**：**当前监听的 store 对象的 state 状态数据对象**。

- **`option`**：默认情况下，**`$subscribe()` 方法会绑定到当前组件的生命周期上，一旦组件被卸载，`$subscribe()` 方法会停止监听并删除**。
  
  如果想要在**组件卸载之后依然保留 $subscribe() 的监听事件**，则传入第二个参数**` { detached: true }`**。
  
  > ```javascript
  > personStore.$subscribe((mutation,state) => {
  >     // ...
  > },{ detached: true }) // 组件销毁时，监听不会结束
  > ```

![](media/pinia/pinia-$subscribe() 参数的内部结构.png)

#### 重置状态

##### $reset()

作用：**将 Store 对象的 `state` 状态数据重置为初始化**。

```javascript
personStore.$reset()
```

##### 重写 $reset() 方法

注意：**`pinia` 中使用 `setup` 风格定义的 `store`不能使用`$reset()` 方法**，会报如下错误：

`Store is built using the setup syntax and does not implement $reset().`

如下图：

需要通过 `pinia.use()` 为 Store 扩充功能的同时，重写 `$reset()`方法：

```javascript
// 重写 pinia 的 $reset 方法，因为 setup 语法定义的 Store 无法使用 $reset() 方法
const app = createApp(App)
const pinia = createPinia()

pinia.use(({ store }) => {
  const originState = JSON.parse(JSON.stringify(store.$state));

  store.$reset = () => {
    store.$state = JSON.parse(JSON.stringify(originState));
  };
});

app.use(pinia)
```

#### map 映射状态

当使用 `setup()` 语法时，`Pinia` 的 `state` 属性值可以直接调用读取、写入操作。

但如果语法环境是 `Vue2` 的 `computed` ，则需要使用 `Pinia` 提供的 `mapState()` 和 `mapWritableState()` 方法来映射出对应 Store 的 `state` 状态数据来使用。

##### mapState(store,data)

作用：**将 `store` 对象的 `state` 状态数据映射为只读的 `computed` 计算属性**。

###### 语法

```javascript
computed: {
    ...mapState(store,['key']),
    ...mapState(store,{
        comKey: (state) => state.key,
        comValue(state){
            return state.value
        }
    })
}
```

###### 参数

- `store`：**`store` 实例对象**
- `data`： **`state` 状态数据映射出的可读计算属性集合**
  - **`data` 对象的属性成员需取值为 `(store) => {}` 函数体，用以接收 `store` 对象并返回对应的 `state` 状态数据**

###### 示例

```vue
<template>
    <div>
        {{ age }}
        {{ comName }}
        {{ comAge }}
    </div>
</template>
```

```javascript
import { mapState } from 'pinia'

export default {
    data(){
        return {
            counter: 2
        }
    },
    computed: {
        ...mapState(personStore,['age']), // 直接拿取 personStore.age 赋值给 age 。相当于 Vuex 的 `mapState()` 
        // 只读的计算属性
        ...mapState(personStore,{
            comName: (store) => store.name, // 将 personStore 的 name 数据赋值给 comName 计算属性
            comAge(store){
                // 可以访问 this，this => vm 实例对象
                return store.age + this.counter + 2
            }
        })
    },
    methods: {
        changeComAge(){
            this.comAge = 123 // Write operation failed: computed property "comSalary" is readonly.
        }
    }
}
```

##### mapWritableState(store,data)

作用：**将 `store` 对象的 `state` 状态数据映射为可读写的 `computed` 计算属性**。

```vue
<template>
    <div>
        {{ age }}
        {{ comName }}
    </div>
</template>
```

```javascript
import { mapWritableState } from 'pinia'

export default {
    computed: {
        ...mapWritableState(personStore,['age']), // 直接拿取 personStore.age 赋值给 age
        ...mapWritableState(personStore,{
            comName: 'counter' // 可以自定义赋值，也会成为一个计算属性
        })
    }
}
```

### Getters

Store 中的 `getters` 相当于是 `computed` 计算属性，可以**计算 `state` 值并返回给外部**。

- **建议使用 `() =>{}` 来 `getters` 的返回值。同时接收一个 `state` 作为参数，代表当前 Store 对象的 `state` 状态数据**。

#### 语法

##### option API  语法

> 在 `getters` 定义的函数中可以访问 `this`，通过 `this` 来访问其他成员（`state`、`action`、`getters`）。

```javascript
export const useUserStore = defineStore('user',{
    state: () => {
        return  {
            name: 'Jack'
        }
    },
    getters: {
        getUserName: (state) => state.name,
        getName: (state) => {
            return this.name + ‘Switch’
        }
    }
})
```

注意：**如果 `getters` 方法使用 `this`来计算返回值，则在 TypeScript 语言中则无法进行函数返回值的类型推断**。

##### setup 函数语法

```javascript
export const useUserStore = defineStore('user',() => {
    const name = ref('Jack')

    const getName = computed(() => {
        return name.value + 'Switch'
    })

    return { name, getName }
})
```

#### 访问其他 getter

可以通过 `this` 访问当前 Store 对象的其他 `getters` 方法。

```javascript
export const useUserStore = defineStore('user',{
    state: () => {
        return  {
            name: 'Jack'
        }
    },
    getters: {
        getUserName: (state) => state.name,
        getName: (state) => {
            return this.getUserName + state.name
        }
    }
})
```

#### getters 方法传参

`getters` 定义的方法一般只接受默认给定的 `state` 参数，而如果想要自己传入参数，则**需将 `getters` 方法的返回值定义为一个`() =>{}` 并自定义参数返回**。

```javascript
export const useUserStore = defineStore('user',{
    getters: {
       getUserInfo(state) {
           // 外部使用 userStore.getUserInfo(1)
           return (userId) => state.user.findIndex(userId)
       }
    }
})
```

注：**如果返回的是函数，则 `getters` 的数据不会被缓存**。

#### 访问其他 Store 的 getters

直接类似于在 `setup()` 中使用即可：

```javascript
export const useUserStore = defineStore('user',{
    getters: {
       getUserInfo(state) {
           // 直接在内部构建
           const personStore = usePersonStore()
           // 外部使用 userStore.getUserInfo(1)
           return (userId) =>  personStore.age + userId
       }
    }
})
```

#### 组件上使用

##### setup() 语法环境

在 `setup()` 语法环境上，`getters` 的调用直接像 `state` 数据一样。

```javascript
import { useUserStore } from '@/store/user'

setup(){
    const userStore = useUserStore()

    return { userStore }
}
```

```vue
<template> {{  userStore.getUserInfo(2) }} </template>
```

##### options API 语法环境

在 Vue2 的语法环境上使用时，则需通过 `mapState()` 方法映射给指定变量。就像 `state` 一样。

```javascript
import { mapState } from 'pinia'
import { useUserStore } from '@/store/user'

computed: {
    ...mapState(useUserStore,['name']),
    ...mapState(useUserStore, {
      getUserNameHandle: state => state.getUserName
    })
}
```

### Actions

`Actions` 相当于组件的 `methods`，通过 `actions` 属性定义，主要用以编写复杂的同步/异步逻辑业务代码。类似于 Vuex 的 `actions`。

> 区别：`Pinia` 的 `actions` 可以任意编写同步/异步代码，而 Vuex 建议 `actions` 用以编写带有数据请求的异步代码。

#### 语法

##### option 对象语法

```javascript
export const useUserStore = defineStore('user',{
    state: () => {
        return {
            userName: ''    
        }
    },
    actions: {
        // 同步代码
        setUserName(name){
            // 这里的 this === 当前 store 对象
            this.userName = name
        },
        // 异步代码
        async getUserAction(){
            let { data } = await getUser()
            this.userName = data.userName
            this.setUserName(data.userName) // 调用同一个 store 中的其他 action 方法
        }
    }
})
```

##### setup 函数语法

```javascript
export const useUserStore = defineStore('user',() => {
    const userName = ref('')

    function setUserName(name){
        userName.value = name
    }

    async function getUserAction(){
        let { data } = await getUser()
        userName.value = data.userName
        setUserName(data.userName)
    }

    return { userName,setUserName,getUserAction }
})
```

注：**`setup` 函数语法中的 `this` 指向 undefined ，所以不需要 this 引用**。

#### 访问其他 Store

在 `actions` 中访问其他 Store ，可以调取其他 Store 的 `state`、`getters` 、`actions` 成员数据，但不可以调用类似于 `$subscribe()` 、`$reset()` 这样的实例方法。

```javascript
export const useUserStore = defineStore('user', {
  state: () => {
    return {
      userName: ''
    };
  },
  actions: {
    async getUserAction() {
      let { data } = await getUser();
      this.userName = data.userName;
      this.setUserName(data.userName);

      // 访问其他 store 的 actions 方法
      const personStore = usePersonStore();
      personStore.setSalary(data.salary);
    }
  }
});

export const usePersonStore = defineStore('person', () => {
  const salary = ref(0);

  function setSalary(num) {
    this.salary = num;
  }

  return { salary, setSalary };
});
```

#### 组件上使用

##### setup() 语法环境

在 `setup()` 语法环境上，直接跟对象一样操作即可。

```javascript
import { userUserStore } from '@/store/user'

setup(){
    const userStore = useUserStore()

    userStore.getUserAction() // 调用 actions 方法

    return { userStore }
}
```

##### option API 语法环境

如果是在 `Vue2` 的 `options API` 语法环境上使用时，则需要通过 `Pinia` 提供的 `mapActions()` 来映射到 `methods` 中。

###### mapActions(store,data)

作用：**将 `store`对象的指定 `actions` 方法映射到 `methods` 选项中，或者自定义一个方法名接收**。

```javascript
import { mapActions } form 'pinia'
import { useUserStore } from '@/store/user'

export default {
    methods: {
        ...mapActions(useUserStore,['getUserAction']), // 使用原有的 action 方法名
        ...mapActions(useUserStore,{ getUserHandle: 'getUserAction' }) // 映射后命名为其他名称的 methods 方法
    }
}
```

```vue
<template>
    <button @click="getUserAction">获取用户信息</button>
    <button @click="getUserHandle">获取用户信息2</button>
</template>
```

#### 监听 Action

##### $onAction(callback)

作用：**监听当前 Store 实例的所有 `actions` 方法执行，一旦有 `actions`方法被调用，则执行 `callback` 回调函数。** 

##### 语法

```javascript
import { userStore } from 'pinia'

userStore.$onAction((name,store,args,after,onError) => {
    // 这里的代码会在 action 方法被执行之前执行，相当于 before()

    // action 方法执行完毕之后执行，会接收一个 result 结果变量
    after((result) => {})

    // action 方法返回 reject 时执行，代码执行错误
    onError(error => {})
})
```

##### 参数

`$onAction` 的 `callback()` 回调函数接收如下参数：

- `name`： **action 方法的名称**
- `store`：**store 实例对象**
- `args`： **action 方法传入的参数**
- `after`：**action 方法执行完毕之后执行，会接收一个result 结果变量**
- `onError`：**action 方法被 reject 时执行，代码执行错误**

注意：**`onError` 方法要执行，`action` 方法必须是带有 Promise 的状态**。

##### 示例

假设有以下 Store：

```javascript
export const useUserStore = defineStore('user', {
  state: () => {
    return {
      userName: ''
    };
  },
  actions: {
    getUserAction(name) {
      // 这里的 this === 当前 store 对象
      return new Promise((resolve, reject) => {
        if (name) {
          this.userName = name;
          resolve({ code: 200, data: name });
        } else {
          reject({ code: 500, info: 'name 不可为空' });
        }
      });
    }
  }
});
```

```javascript
import { useUserStore } from '@/store/user'
export default {
  setup(prop, ctx) {
    const userStore = useUserStore()
    userStore.getUserAction(‘name’) // action 方法执行

    userStore.$onAction(({ name, store, args, after, onError }) => {
      /**
       * name: 被监听 action 方法的名称
       * store: action 的 store 对象
       * args: action 方法传入的参数
       */
      console.log(name, store, args)
      // getUserAction Proxy {$id: 'user', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …} ['name']

      // 这里的代码会在被监听的 action 方法执行之前执行。相当于 before()
      const startTime = Date.now()
      console.log(`在 ${startTime} 时间段 getUserAction 准备执行了`)

      // 当 action 方法执行完毕后执行，接收一个 Promise 的 result 结果变量
      after(result => {
        console.log('getUserAction 执行完了。执行结果：', result) // 执行结果： {code: 200, data: 'name'}
      })

      // 当 action 方法被抛出 reject() 时执行，接收 error 错误信息对象
      onError(error => {
        console.warn('getUserAction 出错了', error) // {code: 500, info: 'name 不可为空'}
      })
    })
    return { userStore }
  }
}
```

## Plugins 插件

`Pinia` 支持额外的第三方插件来扩充 `Pinia` 的功能，**通过 `Pinia` 提供的 `pinia.use()` 方法来实现插件的注入**。

通过 `pinia.use()` 方法可以为Store对象：

- 添加新 `state` 状态
- 添加新选项，如 `state`、`getters`、`actions` 
- 实现本地持久化存储等功能

### pinia.use(context)

`pinia.use()` 方法是 `createPinia()` 创建 `pinia` 实例对象之后调用的方法，就如同 Vue3的 `app.use()` 一样。

#### 语法

- **传入的插件需是一个函数，会接收一个 `context` 参数代表上下文**。
  - `app`： **当前 Vue 实例对象**
  - `pinia`：**当前 Pinia 实例对象**
  - `store`：**当前扩展的 store 对象**
    - 注：**每次组件被初次渲染，对应的 Store 被创建时，都会被`plugin` 函数监听并识别，并将其传入 `context.store` 参数中，作为扩展的 Store 仓库**。
    - 如果该组件没有 Store 创建，则 `plugin` 函数不会被执行
  - `options`： **当前扩展的 store 对象的 options 选项，包括 actions、state、getters**

##### 示例

组件中，`userStore` 被创建：

> 则会作为被 `plugin` 函数扩展的 Store。

```javascript
import { useUserStore } from '@/store/user'

setup(){
    const userStore = useUserStore()
    return { userStore }
}
```

定义 `plugin` 函数：

```javascript
/**
 * @param { Object } context 上下文对象
 */

export function piniaPlugin(context) {
  console.log(context);
  /**
   * context:
   *  app:  {_uid: 0, _component: {…}, _props: null, _container: div#app, _context: {…}, …}
   *  pinia:  {_p: Array(2), _a: {…}, _e: Re, install: ƒ, use: ƒ, …}
   *  store: Proxy {$id: 'user', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
   *  options: {actions: {…}, getters: {…}, state: ƒ}
   */
}
```

`main.js` 注入：

```javascript
// 再使用 `pinia.use()` 方法注入此插件函数，扩充 store 功能
import { createPinia } from 'pinia'
const pinia = createPinia()
pinia.use(piniaPlugin)

// 再创建Vue3实例，将 pinia 注入到 Vue 项目中
const app = createApp(App)
app.use(pinia)
```

#### 添加新状态

`Pinia` 的 `plugins` 插件函数想要为 Store 添加新状态，有以下几种方式：

##### pinia.use() 直接添加

```javascript
pinia.use(() => ({ hello: 'hello' }))
```

**它会为每个 Store 都添加一个 `hello` 属性，同时在 `devtools` 工具上会自动被定义在 `customProperties`  集合中，视为自定义属性**。

![](media/pinia/pinia.use() 添加状态结果.png)

##### plugins 函数中添加

> 假设有这个 Store：

```javascript
export const usePluginTestStore = defineStore('pluginTest', () => {
  const name = ref('test')

  return { name }
})
```

在 `plugins()` 函数中添加，可以在 `store`  和 `store.$state` 两个对象上添加：

```javascript
export function piniaPlugin = ({ store }) => {
    store.version = '1.0.0'
    store.$state.version = '1.0.0'

    // 为了使 devtools 追踪到 name 属性，需通过 store._customProperties.add() 手动添加到 customProperties 区域
      if (process.env.NODE_ENV === 'development') {
        // 在添加您在 store 中设置的任何 keys
        context.store._customProperties.add('name');
      }
}
```

区别：

- **`store.version`：会在 Store 对象根实例上添加属性**
- **`store.$state.version`：会在Store 对象上的 `state` 属性上添加数据，且会被 `devtools ` 调试工具追踪。**
- **`store._customProperties.add('name')`：手动添加到 `devtools` 调试工具的 `comStomProperties` 区域中追踪**

![](media/pinia/store.$state 新增状态结果.png)

###### 注意事项

- 通过 `plugin.use()` 和 `plugins` 添加的 state 属性不会被 Store 实例的 `$subscribe()` 方法监听到。

```javascript
<script>
import { usePluginTestStore } from '@/store/plugin-test'
export default {
  name: '',
  setup(prop, ctx) {
    const pluginTestStore = usePluginTestStore()

    pluginTestStore.version = 123 // version: plugins 插件添加的，不会被 $subscribe 监听到
    pluginTestStore.name = 123  // pluginTestStore 自己的 state 数据，可以被 $subscribe 监听到

    pluginTestStore.$subscribe(() => {
      console.log('state 属性数据改变了')
    })
    return { pluginTestStore }
  }
}
</script>
```

##### devtools 调试工具追踪

Vue3 的新版 `devtools` 集成了对 `Pinia` 工具的支持。

同时由于 `pinia.use()` 可以扩充 Store 的缘故，`devtools` 为其新增了一个 **`comStomProperties`** 集合区域：

> **当使用 `pinia.use(() => ({}))` 直接添加、 `plugins` 中通过 `store._customProperties.add()` 新增的 Store 属性都会被添加到 `comStomProperties` 区域中，方便被 `devtools` 追踪并调试。**

![](media/pinia/pinia-devtools.png)

###### _customProperties 集合

这是一个 Set 集合，用以表示**后期动态扩充的属性集合**。可通过 Set 集合的方法来操作它。

存储在每个 Store 对象的根实例中。

```javascript
import { usePluginTestStore } from '@/store/plugin-test'
export default {
  setup(prop, ctx) {
    const pluginTestStore = usePluginTestStore()
    console.log(pluginTestStore._customProperties)  // Set(2) {'name', 'hello'}
    return { pluginTestStore }
  }
}
```

#### 添加外部库属性

##### markRaw(obj)

通过 `vue` 库提供的 **`markRaw()`** 函数，结合 `pinia.use()` 方法可以将其他第三方库导出的对象实例添加到 Store 对象的根实例上作为属性存在。

例如：`router` 路由对象实例：

```javascript
import { markRaw } from 'vue'
// 根据您的路由所在的位置进行调整
import { router } from './router'

pinia.use(({ store }) => {
  store.router = markRaw(router) // 添加 router 路由对象到
})
```

```javascript
import { usePluginTestStore } from '@/store/plugin-test'
export default {
  setup(prop, ctx) {
    const pluginTestStore = usePluginTestStore()

    console.log(pluginTestStore.router)  
    //router : {currentRoute: rn, listening: true, addRoute: ƒ, removeRoute: ƒ, hasRoute: ƒ, …}

    return { pluginTestStore }
  }
}
```

#### 添加新选项

**`defineStore()` 支持当使用 `setup` 函数语法时，可以传递第三个选项（第一个是 Store 的名称，第二个是选项），作为 Store 的自定义参数选项**，用于在 `plugins` 函数中接收应用。

- 注：若是 `options` 语法的话则是无效的。

```javascript
export const useUserStore = defineStore('user',
  () => {
    const userName = ref('');

    return { userName }
  },{
    hasUserName: false
})
```

`userStore` 定义了 `hasUserName` 自定义选项，可在 `plugins` 函数中接收并做出逻辑处理：

- **自定义参数可通过 `context.option` 获取**。

```javascript
export const userPlugin = async function ({ options,store }){
    if(options.hasUserName) { // options.hasUserName: false
        await getUserInfo()
    } else {
        store.currentUserName = store.userName
        if(process.env.NODE_ENV === 'development') {
            store._customProperties.add('currentUserName')
        }
    }
}
```

## 数据持久化存储

`Pinia` 的数据本地持久化存储方式有两种：

### @vueuse/core

`@vueuse/core`库中提供了 `useLocalStorage()` 和 `useSessionStrage()` 两个函数来实现对 `state` 数据的本地化存储，同时也不影响 Store 的 state 状态定义。

> 注：`@vueuse/core` 库只支付 Vue3 语法。

##### useLocalStorage(key,value)

- `key`：存储的键名
- `value`：存储的键值

```javascript
import { useLocalStorage } from '@vueuse/core';

export const usePersistStore = defineStore(
  'persist',
  () => {
    const token = useLocalStorage('token', 'ijdwiwj1iu2o1i02-aosdjw90');

    return { token };
  }
)
```

##### useSessionStorage(key,value)

```javascript
import { useSessionStorage } from '@vueuse/core';

export const usePersistStore = defineStore(
  'persist',
  () => {
    const token = useSessionStorage('token', 'ijdwiwj1iu2o1i02-aosdjw90');

    return { token };
  }
)
```

### pinia-plugin-persistedstate

`Pinia` 提供了 **`pinia-plugin-persistedstate` 插件来实现 `state` 数据的本地持久化存储的功能**。就跟 Vuex 的 `vuex-persistedstate` 插件一样。

- 技术文档：https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/why.html

#### 下载、安装

```shell
npm install pinia-plugin-persistedstate

yarn  add pinia-plugin-persistedstate
```

#### pinia.use() 注入

在 `main.js` 中通过 `Pinia` 提供的 `pinia.use()` 来注入到 `Pinia` 应用中。

```javascript
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

// 注册
const pinia = createPinia()
// 注入插件
pinia.use(piniaPluginPersistedstate)
```

#### 用法

`Pinia` 应用注入了 `pinia-plugin-persistedstate` 插件之后，新增了一个选项 `persist`。

##### persist 参数

`persist` 参数有如下写法：

###### 直接定义为 ture

作用：表示**默认将所有 `state` 数据缓存到本地，且命名为 `persist`。**

- *options 选项语法*：**支持`defineStore()` 在 `state`、`getters`、`actions` 之后传入第四个参数 `presist`。**

```javascript
import { defineStore } form 'pinia'

export const useUserStore = defineStore('user', {
    state: () => {
        return {
            userName: ''
        }
    },
    getters: {},
    actions: {},
    persist: true
})
```

- *setup 函数语法*：**支持 `defineStore()` 在 `() => {}` 函数体之后传入第三个参数 `presist`**，同时不会与 `plugins` 接收的第三个自定义参数冲突

```javascript
import { defineStore } form 'pinia'

export const useUserStore = defineStore('user', () => {
    const userName = ref('')

    return { userName }
},{ 
    persist: true, // pinia-plugin-persistedstata 插件的配置参数
    hasPersist: true // 自定义参数
})
```

###### 多选项配置

如果不想使用默认的 `{ persist: true }`，可传入`persist: {}`自定义参数，且可以定义如下参数：

> - **`key`**：指定**存储在 `storage`容器中的 key 键名**。**默认为 `store.$id`。即 Store 的名称**
> 
> - **`paths`**：**指定缓存的 `state` 属性集**
>   
>   - **`[]`：表示不缓存任何 `state` 属性，只传入一个 `{}` 空对象**
>   - **`null | undefined` ：表示缓存所有 `state` 属性**
>   - **`['name']`：缓存 `name` 属性**
> 
> - **`storage`**：**指定需要将 Vuex 数据存储在某个媒介中【localStorage（默认）、sessionStorage、Cookie....】**
> 
> - **`serializer`**：**指定缓存时使用的序列化/反序列化的方法**
>   
>   - 默认：`JSON.stringify()`序列化 和 `JSON.parse()` 反序列化
> 
> - **`beforeRestore`**：一个 `hook` 函数，**该函数会在 Store 的 `state` 数据从 `storage` 中恢复之前执行【执行 `$hydrate()` 方法】，且接收一个当前 `pinia-plugin-persistedstate` 插件的上下文对象作为参数**，用以在 `state` 恢复数据之前做一些限制性的业务操作
> 
> - **`afterRestore`**：一个 `hook` 函数，**该函数会在 Store 的 `state` 数据从 `storage` 中恢复之后执行【执行 `$hydrate()` 方法】，且接收一个当前 `pinia-plugin-persistedstate` 插件的上下文对象作为参数**，用以在 `state` 恢复数据之后做一些限制性的业务操作
>   
>   ​    注：`beforeRestore` 和 `afterRestore`在插件第一次缓存时都会执行。
> 
> - **`debug`**：**`[true|false (默认)]` 设置为 `true` 时，在持久化和恢复 `state` 数据之前发生的任何错误都将会通过 `console.error()` 输出日志**
> 
> 注意：**若传入 `{ persist: {} }`，则等同于 `{ persist: true }`**。

注：**只有当 `state` 数据状态改变时，才会触发 `pinia-plugin-persistedstate` 插件的缓存操作**。

- *setup 函数语法*：

```javascript
export const usePersistOptionsStore = defineStore(
  'persistOptions',
  () => {
    const appName = ref('persist-options-test');
    const version = ref('1.0.0');

    function changeState() {
      appName.value = 'persist-options-test-changed';
      appName.version = '1.0.1';
    }

    return { appName, version, changeState };
  },
  {
    persist: {
      key: 'persist-options-test', // 默认 ：persistOptions
      paths: ['appName'], // 默认缓存所有, []: 不缓存，只传入一个 {} 空对象，[null|undefined]: 缓存所有
      storage: window.sessionStorage, // 默认 localStorage
      beforeRestore: ctx => {
        // ctx 等价于 plugins 函数中的 context （pinia 上下文对象）
        console.log('state 从 storage 恢复之前', ctx);
      },
      afterRestore: ctx => {
        console.log('state 从 storage 恢复之后', ctx);
      },
      debug: true
    }
  }
);
```

与 Vuex 的 `vuex-persistestate` 插件的存储结构不同：

- 前者是**面向整个 Vuex 应用在 Storage 存储空间中定义一个对象，内部存储的是所有 `modules` 的数据**。

- 而 **`pinia-plugin-persistedstate` 插件则是以 Store 的个数来定义多个对象，并存储对应的 `paths` 指向的 `state` 状态属性**。

![](media/pinia/pinia-plugin-persistedstate 插件的效果.png)

###### 多 persist 配置

`pinia-plugin-persistedstate` 插件支持**同时为一个 Store 配置多个 `persist` 设置**，意为**将不同的 `state` 状态数据缓存到不同的空间中**。

- 此时 `persist` 是一个**数组**。

```javascript
export const useUserStore = defineStore('user',() => {
    const userName = ref('')
    const userToken = ref('')

    function setUserInfo() {
      userName.value = 'App';
      userToken.value = 'adjiw1s9adj0jdwojioDOW201';
    }

    return  { userName,userToken }
},{
    persist: [
        {
            key: 'userName',
            paths: ['userName'],
            storage: window.localStorage
        },
        {
            key: 'userToken',
            paths: ['userToken'],
            storage: window.sessionStorage
        }
    ] 
})
```

以上示例中，`userName` 属性会被存储到 `window.localStorage` 中，`userToken` 则会被存储到 `window.sessionStorage` 中。

#### 全局配置

##### createPersistedState()

`createPersistedState()` 提供了若干选项来设定对应的全局配置。如：

###### 全局持久化配置

作用：**该方法可以为 Pinia 项目中所有 Store 仓库提供全局 `persistedstae` 配置**。可以全局配置的选项：

- [`storage`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#storage)
- [`serializer`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#serializer)
- [`beforeRestore`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#beforerestore)
- [`afterRestore`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#afterrestore)

```javascript
import { createPersistedState } form 'pinia-plugin-presistedstate'
import piniaPersistedstatePlugin from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPersistedstatePlugin)
pinia.use(createPersistedState({
    storage: window.sessionStorage
}))
```

- **之后 Store 仓库通过 `pinia-plugin-persistedstate` 都会额外存储一份到 `window.sessionStorage` 中**。

注意：**单个 Store 自己的 `persist` 配置的任何选项都将覆盖 `createPersistedState` 全局配置中声明的对应项**。

###### 全局 key 配置

`createPersistedState()` 方法**可设定 `key` 选项，该选项为一个 `hook` 函数，接收一个 `id` 参数。该 `id` 参数是每个 Store 的 `$id` 属性**。

- 可通过 `key` 属性来设定全局统一 Store 的命名前缀/后缀。

```javascript
pinia.use(createPersistedState({
    key: id => `__persisted__${id}`
}))
```

注意：**`key` 属性会额外创建一个 `persisted__id` 的空间额外存储到指定的 `storage` 中**。

- **即在 `storage` 中有 Store 仓库自己的名称指定的 一份，还有一份是 `createPersistedState()` 的 `key` 属性命名的缓存**。

![](media/pinia/pinia-plugin-persistedstate 全局 key 配置.png)

###### 启动全部持久化

`createPersistedState` 可设定 **`auto : true` 选项**，意为**所有的 Store 仓库都默认被缓存下来**。必须**显式设定 `{persisted: false}` 才可以解除**。

```javascript
pinia.use(createPersistedState({
    auto: true
}))
```

```javascript
export const usePersistSetupStore = defineStore(
  'persistSetup',
  () => { return {} },
  { persist: false }
);
```

#### 实例方法

##### $persist() 手动强制持久化

前提：默认情况下，`pinia-plugin-persistedstate` 插件只有当 `state` 数据状态改变时才会缓存到指定的 `storage` 中。

若**想让其在初始化阶段就强制存储**，则可以调用 `pinia-plugin-persistedstate` 插件**为每个 Store 对象注入的 `$persist()` 方法来手动强制持久化存储**。

> **只有当 Store 的 `{ persist: true } `时，会自动为其注入一个 `$persist()` 方法，用以手动强制持久化存储操作。**

```javascript
export const useNotPersistStore = defineStore(
  'notPersist',
  () => {
    const data = ref({ name: 'Jack' }) // 默认情况下，这个第一次不会存储【状态改变之前】

    return { data, setData }
  },
  { persist: true }
)
```

```javascript
import { useNotPersistStore } from '@/store/presist'

const notPersistStore = useNotPersistStore()
notPersistStore.$persist() // 初始化阶段，将 state 数据存储到 storage 中
```

##### $hydrate() 强制恢复数据

每个配置了 `pinia-plugin-persistedstate` 插件的 Store 都会被注入一个 `$hydrate()` 方法用于强制恢复数据。

`$hydrate()` 方法会触发 `persist` 配置的 `beforeRestore` 和 `afterRestore` 监听钩子函数。

```javascript
export const useNotPersistStore = defineStore(
  'notPersist',
  () => {
    const data = ref({ name: 'Jack' });

    function setData() {
      data.value = { name: 'HuangKaiJun' };
    }
    return { data, setData };
  },
  {
    persist: {
      key: 'not-persist-test', // 默认 ：persistOptions
      paths: ['data'], // 默认缓存所有, []: 不缓存，只传入一个 {} 空对象，[null|undefined]: 缓存所有
      beforeRestore: ctx => {
        // ctx 等价于 plugins 函数中的 context （pinia 上下文对象）
        console.log('state 从 storage 恢复之前', ctx);
      },
      afterRestore: ctx => {
        console.log('state 从 storage 恢复之后', ctx);
      },
      debug: true
    }
  }
);
```

```javascript
import { useNotPersistStore } from '@/store/presist'

const notPersistStore = useNotPersistStore()
notPersistStore.$persist() // 初始化阶段，将 state 数据存储到 storage 中
function setDataInfo() {
  notPersistStore.setData()
  notPersistStore.$hydrate() // 从 storage 中恢复初始化的数据
  /**
   * 流程：
   *  初始化： data: { name: 'Jack' }
   *  setData => data: { name: 'HuangKaiJun' }
   *  $hydrate => data: { name: 'Jack' }
   */
}
```

或者你也可以调用时通过传入 **`{runHooks: false}`**  来避免触发 `beforeRestore` 和 `afterRestore` 监听钩子函数。

```javascript
notPersistStore.$hydrate({ runHooks: false }) // 不触发  `beforeRestore` 和 `afterRestore` 监听钩子函数
```

#### 局限性

##### 引用不会被持久化

由于数据将会被序列化，因此引用在刷新时将会丢失。 我们来看看下面这个例子：

```javascript
const a = {
  1: 'one',
  2: 'two',
  // ...
}
const b = a
```

在序列化之前， `a` 和 `b` 指向了同一个对象：

```javascript
a === b // -> true
```

在反序列化之后, `a` 和 `b` 是有着相同内容的不同对象：

```javascript
a === b // -> false
```

因此，`a` 和 `b` 之间的联系将会丢失。

解决方法

> 为了解决这个问题，你可以采取避免 `a` 或 `b` 被持久化的方法(使用 [`paths`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#paths) 选项)，并使用 [`afterRestore`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#afterrestore) 钩子在恢复数据后重新存储它们。这样 `a` 和 `b` 就又会有着相同的引用，两者之间的联系就恢复了。

##### 基本类型之外的将不会被持久化

由于数据将会被序列化，因此非基本类型（如 `Date`）不会以 `Date` 对象形式存储，而是作为 `string`。

解决方法

> 为了解决这个问题，你可以：
> 
> - 使用 [`afterRestore`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#afterrestore) 钩子在恢复数据后重新创建对象。
> - 使用自定义的 [`serializer`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#serializer) 来配置你想要持久化的数据类型。

##### 存储必须是同步的

当提供自定义 [`storage`](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/config.html#storage) 时，其方法必须是同步的，这是因为 Pinia 的状态订阅（[`$subscribe`](https://pinia.vuejs.org/zh/core-concepts/state.html#subscribing-to-the-state)）是同步的(与 mutations 一致)。

解决方法

> 如果要添加异步行为（例如使用 async storages），你可以尝试 [订阅 action (`$onAction`)](https://pinia.vuejs.org/zh/core-concepts/actions.html#subscribing-to-actions)。