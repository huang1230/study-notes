# Vuex

## 介绍

### Vuex 是什么？

Vuex 是专门为 Vue.js 应用程序开发的**状态管理模式**。它采用**集中式存储管理应用的所有组件的状态**，并以相应的规则保证状态都以一种可预测的方式发生变更。

在传统的 Vue 项目开发中，面对复杂应用的多个组件之间的状态更新，可能会存在多个组件共享同一种状态【data 数据】的情况。

在以往的时候，组件之间的状态共享是通过 `props` 属性进行组件层次传递的形式来实现的，但是这种方式仅限于简单应用，对于复杂应用来说，在编写开发上面会比较繁琐，且不易于后期维护。所以，Vue  便借鉴 Redux 开发出了 Vuex 这一个独立插件。

Vuex 是 Vue 包含的一个插件库，不同于 Redux 独立于 React ，它对于 Vue 来说随处都产生着关联。

简单来说，Vuex 就是**面向一个 Vue 项目中对于多个组件的共享状态进行集中式的管理**。

> 即在外部对多个组件所涉及到的共享数据状态与事件行为进行一定的集中式的统一管理。

模式如图：

![](media\使用Vuex和不使用的区别.png)

### 状态自管理应用

Vue 开发的应用本身是**基于数据驱动理念**，即**根据数据状态的更新而自动渲染页面**。

且该数据驱动形式是**单向流**的；主要分为三部分：

- **state**：驱动应用的数据源【data 数据】
- **view**：以声明方式将 state 映射到视图 【{{}}】
- **actions**：响应在 view 上的用户输入导致的状态变化（包含 n 个更新状态的方法） 【methods 方法】

> 所谓的单向流：**指的是一个视图上定义多个用于更新数据状态的事件行为【方法】，当事件行为触发后，会产生对应更新的数据 状态state，并覆盖旧数据；同时，视图 view 会自动读取最新的数据状态 state，以渲染页面**。整个过程都是单向的。

单向数据流驱动：

![](media\单向流数据驱动.png)

### 多组件共享状态的问题

以前的多组件可能存在两个问题：

- 多个视图依赖同一个状态。
- 来自不同视图的方法需要变更同一状态

> 这样的场景可能会导致数据状态的更新行为冲突

以往的做法是：

- 将数据以及操作数据的行为定义在父组件上，并传递给需要的各个子组件（可能需要多级传递）

这样的做法会造成的问题：

> - 若嵌套组件层次太深，不仅代码编写繁琐，更不易于维护
>   - 每个子组件的上层父组件都需要编写额外的 porps 进行传递，即使该父组件并不需要这个数据
> - 可能存在重复定义，不易于数据状态与行为的统一管理。

于此，Vuex 就是用来解决这一问题而出现的。

#### store 状态管理模式

> 在 Vuex 未出现之前，多组件之间的共享状态管理是以 store 模式来实现的。
>
> store 模式的理念是**将每个组件的公用状态及对应的 action 事件行为都抽取出来放置在一起用以外部共享，形成一个巨大的状态共享树，进行集中式状态管理**。
>
> 而对于引用的组件来说，它们只需要定义两种状态：
>
> - 私有状态 privateState
>   - 存储只能组件自己访问到的属性状态
> - 共享状态 sharedState：store.state
>   - 引用 store 树中的共享状态。

##### store 状态管理模型图

![](\media\store 状态管理模型.png)

##### 示例

store：

```javascript
//store 集中状态管理对象
var store = {
    debug : true,
    //state 共享数据
    state : {
        message : 'hello'
    },
    //action 行为
    setMessageAction(newValue){
        ...
    },
    clearMessageAction(){
        if(this.debug) console.log('clearMessageAction triggered');
        this.state.message = '';
    }
}
```

组件：

```javascript
var vmA = new Vue({
    data : {
        privateState : {},
        sharedState : store.state
    }
});

var vmB = new Vue({
    data : {
        privateState : {},
        sharedState : store.state
    }
});
```

#### 使用场景

- 开发中大型单页应用的时候，需要考虑如何更好的在组件外部管理状态。这时候 Vuex 就特别适合。
  - 对于多个组件共享的数据可以存储到 Vuex 中，而组件私有的数据就存储到各自的 data 里去即可
- 若只是一个小型的简单应用，只需一个 store 模式就足够了。

### 基本使用

#### 安装 vuex 依赖包

```shell
npm install vuex --save-dev
```

#### store.js 文件

在项目目录下创建一个 **`store.js`**  文件，这个 `store.js`  文件就是 Vuex 的核心文件，里面定义了状态管理的相关配置项：

```javascript
import Vue from  'vue';
import Vuex from "vuex"; //引入 Vuex

Vue.use(Vuex); //Vue.use() 挂载插件到 Vue 全局对象身上，可在全局使用。

//Vuex 提供了一个 Vuex.Store 构造函数，它会根据传入的相关 store 对象信息来创建对应的状态管理对象，并暴露给外部。
export default new Vuex.Store({
    state : {
        //存储项目中每个组件所共享的数据状态。
    },
    mutaions : {
        //存储直接更新 state 状态的回调函数
    },
    actions : {
        //存储会涉及到更新 state 数据状态的事件回调
    },
    modules : {
        
    }
});
```

#### 挂载到 Vue 实例中

```javascript
new Vue({
    el : '#app',
    render : h => h(app),
    //将创建的共享数据对象，挂载到 Vue 实例中，所有的组件就可以直接从 store 中获取全局的数据了。
    store
});
```

## 核心概念

Vuex 状态管理模型图：

![](media\vuex 状态管理模型.png)

从以上图中可以看出。Vuex 的组成主要有三部分：

- state：集中管理的数据状态对象
- mutations：用以定义直接接触 state 数据状态回调函数的对象
- actions：用以定义异步操作 state 数据状态回调的对象。也需要经过 `mutations` 的 `commit()` 方法才能访问 `state`数据。
- ...

> 过程解释：在 Component 组件的外部，Vuex 维护了一个包含有共享 state 、actions 的对象，这个对象可以理解为是一个 store。

### state 数据状态

state 提供唯一的**公共数据源**，所有共享的数据都要统一放在 Store 的 state 中存储。

```javascript
export default new Vuex.Store({
    state : {
        ...
    }
});
```

组件访问 state 中的全局数据，主要有两种方式：

> 注：**只是读取数据，若要 `state` 中的数据进行修改，需通过 `mutations` 定义的方法来完成**。

#### $store 对象

一旦 store 挂载到了 Vue 实例上，那么该实例上注册的每个子组件中都会添加一个 **`$store`**  对象，用来**访问 `store.js`  中的内容**。

语法：

```javascript
this.$store.state.xxx
```

> xxx ：共享数据的名称。

#### mapState([...])

通过从 Vuex 中按需导入 `mapState` 函数：

```javascript
import { mapState } from 'vuex';
```

通过刚导入的 `mapState` 函数，**将当前组件所需要的全局数据，映射为当前组件的 `computed`  计算属性**，并直接引用即可。

```vue
<template>
	<div>
		{{count}}
	</div>
</template>

computed : {
    ...mapState(['count'])
}
```

> mapState() 函数会生成一个数组，`...` 扩展运算符会将属性都扩展为 `computed` 能接受的格式。

##### 内部实现结构

`mapState` 的内部实现结构其实是利用了 ES6的 ...扩展运算符，使用一个函数返回一个包含 state 数据的对象：

```javascript
...mapState(['userInfo','isCheck'])

# ====
...{
    userInfo: {
        return xxx'
    },
    isCheck: {
        return true
    }
}
```

#### 示例

`store.js` 

```javascript
export default new Vuex.Store({
  state: {
    count: 0,
    name : 'Jack'
  },
})
```

`Addtion.vue`

```vue
<template>
  <div>
    <p>当前 count 的值为：{{ $store.state.count }}</p>
    <p>当前 count 的值为：{{ name }}</p>
  </div>
</template>

<script>
export default {
  computed: {
    ...mapState(['name'])
  }
}
</script>
```

### mutations 委托

作用：`mutations`  对象中专门**定义用于操作 state 公共数据的函数，用以组件修改 state 数据**。

原因：*Vue.js 不建议在组件的 `@` 事件中直接操作 `this.$store`  来修改 state 共享数据，这样会破坏 Vuex 的集中性。*

- 故 Vue.js 提出了 **mutations 委托**的模式，**在 mutations 中集中定义对于 state 数据的操作函数，再对外暴露给组件，然后由组件来调用对应的 mutation 函数来完成对 state 数据的一系列操作**。

> 虽然这种方式操作起来繁琐一点，但是可以集中监控所有数据的变化，更易于维护。

注意：**只有 mutation 才有权限直接操作 state 数据**，且所有 mutations 定义的操作方法的**第一个形参一定是 `state` ，后续才是自定义传入的参数**。

语法：

- 第一个形参 `state` 是一个封装好的 store 对象，可以访问 state 的数据。

```javascript
export default new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    //第一个参数一定是 state，Vuex 内部会自动传入 state 实参。
    add (state) {
      state.count++
    },
    addN (state,step) {
      state.count += step
    }
  },
})
```

组件内访问 mutaion 函数的方式主要有以下两种：

#### $store.commit(name,[data])

作用：由组件内部的 `$store` 对象来调用某个 mutation 函数，用以间接操作 state 数据。**调用时，它会默认传递一个 `state` 实参**。

> 当 mutations 函数定义了形参时，可由 commit() 传入 data 实参值。

##### 示例

`Addtion.vue`：

```vue
<template>
  <div>
    <p>当前 count 的值为：{{ $store.state.count }}</p>
    <button @click='increment'>+1</button>
    <button @click='incrementN'>+N</button>
  </div>
</template>

<script>

export default {
  data () {
    return {}
  },
  methods: {
    increment () {
      this.$store.commit('add')
    },
    incrementN () {
      this.$store.commit('addN', 2)
    }
  }
}
</script>
```

#### mapMutations([...])

Vuex 提供了一个 `mapMutations`  函数。

作用：通过该函数可以将全局的 `mutations` 函数**映射到组件内部的 `methods`  属性中**，用以组件自行调用 mutation 方法来完成对 state 数据的操作。

```javascript
import {mapMutations} from 'vuex';

methods : {
    ...mapMutations(['add','addN']),
    increment(){
        this.add();
    }
}
```

##### 示例

`store.js`：

```javascript
export default new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    sub (state) {
      state.count--
    },
    subN (state, step) {
      state.count -= step
    }
  },
})
```

`Addtion.vue`：

```vue
<template>
  <div>
    <p>当前 count 的值为：{{ count }}</p>
    <button @click='subNumber'>-1</button>
    <button @click='subNumberN'>-1</button>
  </div>
</template>

<script>
import { mapState, mapMutations } from 'vuex'
export default {
  data () {
    return {}
  },
  computed: {
    ...mapState(['count'])
  },
  methods: {
    ...mapMutations(['sub', 'subN']),
    subNumber () {
      this.sub()
    },
    subNumberN () {
      this.subN(2)
    }
  }
}
</script>
```

### actions 异步任务

描述：actions 用以处理异步任务。

​	**如果需要通过异步操作变更 state 数据，必须通过 Action，而不能使用 mutation，但是在 Action 内还是要通过触发 mutation 的 commit 方式间接变更数据**。

>  这是因为 mutations 函数有一个规定，即**只可以编写同步代码，不可以定义异步任务**。

所以，==*相当于是 Action 定义异步任务，mutation 定义操作数据的方法，让 Action 去触发 mutation，表示对一个 state 数据的异步操作*==。

语法：

```javascript
export default new Vuex.Store({
    state : {
        count : 0
    },
    //只有 mutation 才有权限直接操作 state 数据
    mutations : {
        add (state){
            state.count++
        },
        add (state,step){
            state.count += step
        }
    },
    //定义异步任务，并触发对应的 mutation 函数，表示对某个 state 数据的异步操作
    actions : {
        addAsync (store) {
            setTimeout(()=> {
                store.commit('add')
            },1000)
        },
        addNAsync ({commit},step) {
            setTimeout(()=> {
                commit('addN',step)
            },1000)
        }
    }
});
```

> - state：就是一个 `$store` 实例对象，用以调用 commit() 提交对某个 mutation 的访问。
>
> - step : 自定义形参。【代表 mutation 函数也定义了形参】

在组件内触发 action 函数主要有两种方式：

#### $store.dispatch(name,[data])

作用：传入并触发执行 `action`  异步事件。在组件内通过 `dispatch()`  方法来触发对应的 Action  函数。

若 action 函数定义了形参，则在调用 `dispatch`  时传入对应的 data 实参。

```javascript
methods : {
    handler(){
        this.$store.dispatch('addAsync')
    },
    handler(){
        this.$store.dispatch('addNAsync',3)
    }
}
```

##### 小结

- **`commit()`  用以触发某个 `mutation` 函数**
- **`dispatch()`  用以触发某个 `action`  函数**

#### mapActions([...])

Vuex 提供了一个 `mapActions`  函数。

作用：通过该函数可以将全局的 `action` 函数**映射到组件内部的 `methods`  属性中**，用以组件自行调用 action 函数来触发执行。

语法：

```javascript
import {mapActions} from 'vuex';

export default {
    methods : {
        ...mapActions(['addAsync','addNAsync']),
        handler1 (){
            this.addAsync();
        },
        handler2 (){
            this.addNAsync(3);
        }
    }
}
```

### getters 暴露获取

作用：getters 用于对 Store 内的 state 数据进行加工处理形成新的数据，**类同于对象的 `get()` 方法**。

> 一般用于暴露可以直接获取的 state 属性给在组件内访问使用。

特性：

- **getters 可以对 state 已有的数据进行加工之后形成新的数据【包装】**，类似 Vue 的计算属性。
- **state 数据发生变化，getter 的数据也会随之变化**。

语法：

> 注：getter 函数的第一个参数一定是 `state` 。

```javascript
export default new Vuex.Store({
    state : {
        count : 0
    },
    //只有 mutation 才有权限直接操作 state 数据
    mutations : {
        ...
    },
    //定义异步任务，并触发对应的 mutation 函数，表示对某个 state 数据的异步操作
    actions : {
        ...
    },
    getters : {
        showCount: state => {
            return `当前最新的值是 ${state.count}`;
        }
    }
});
```

在组件内触发 getter 是方式主要有两种：

#### $store.getters.xx

直接引用 getters 中的方法即可。

```vue
<template>
	<div>
    	{{$store.getters.showCount}}
	</div>    
</template>
```

#### mapGetters([...])

Vuex 提供了一个 `mapGetters`  函数。

作用：通过该函数可以将全局的 `getter` 函数**映射到组件内部的 `computed`  计算属性中**，用以组件自行调用 getter 函数来触发执行。

语法：

```vue
<template>
	<div>
    	{{showCount}}
	</div>    
</template>

import {mapGetters} from 'vuex';

export default {
    computed : {
        ...mapGetters(['showCount'])
    }
}
```

### modules 模块化

​	当一个大型项目需要统一管理的 state 数据状态过多时，难免会造成变量冲突混乱的情况，为避免因为 state 中定义过多的数据状态和方法行为而 store 过于臃肿导致后期维护困难，故 Vuex 提供了 **modules 模块化 **的概念。

​	即**将有联系的 state 数据状态划分为一个个不同的模块，每个模块都有各自的 `state`、`actions`、`mutations` 等配置项进行维护，同时互相不影响冲突**，以此来方便管理大量的共享数据。

示例：

```javascript
const moduleA = {
  state: () => ({ ... }),
  mutations: { ... },
  actions: { ... },
  getters: { ... }
}

const moduleB = {
  state: () => ({ ... }),
  mutations: { ... },
  actions: { ... }
}

const store = new Vuex.Store({
  modules: {
    a: moduleA,
    b: moduleB
  }
})
```

#### 命名空间

​	默认情况下， `state`、`actions` 等配置项都是处于全局命名空间下。也就是说，在外部可以直接以一级命名空间 `this.$store.xxx` 访问

```javascript
// 访问 state 数据
store.state.a // -> moduleA => state
store.state.b // -> moduleB => state
```

##### namespaced

​	**为了避免成员命名冲突**， Vuex 给**每个 module 模块都提供了 `namespaced` 选项**。默认为 false。

​	在开发中一定要给每个 store 模块设置 **`namespaced: true`**，让每个模块都具备属于自己的命名空间，**当访问某个具体的模块时，需要在访问路径前面加上 `xxx/ | xxx.`命名前缀**。

- **方法： `模块名/方法名`**
- **属性：`模块名.属性名`**

```javascript
const moduleA = {
  namespaced: true,
  state: () => ({ ... }),
  mutations: { ... },
  actions: { ... },
  getters: { ... }
}

const moduleB = {
  namespaced: true,
  state: () => ({ ... }),
  mutations: { ... },
  actions: { ... }
}

const store = new Vuex.Store({
  modules: {
    a: moduleA,
    b: moduleB
  }
})
```

#### 访问规则

##### state.模块名.属性名

```javascript
// 访问 state 数据
store.state.moduleA.a;
store.state.moduleB.b;
```

##### \[commit | dispatch]('模块名/方法名')

 由于 `commit` 和 `dispatch` 方法是通过传入字符串来充当方法名的，故以 URL 的格式来表示命名空间。

```javascript
store.commit('moduleA/a');
store.dispatch('moduleA/a');
```

##### getters['模块名/方法名']

由于 `getters` 是访问 state 数据，但定义的却是方法，所以采用 `[]` 语法无视变量命名规范，同时传入路径找到对应的方法。

```javascript
store.getters['moduleA/a']	
```

##### mapState()

```javascript
computed: {
    ...mapState('模块名',['state 属性名']);
}
```

##### mapMutations() / mapActions()

有两种方式：

- `. 语法`：

```javascript
methods: {
    ...mapMutations('模块名',['mutation 方法名']),
    ...mapActions('模块名',['action 方法名'])
}

//调用
this.方法名()
```

- `[] 语法`：

```javascript
methods: {
    ...mapMutations(['模块名/mutation 方法名']),
    ...mapActions(['模块名/action 方法名'])
}

//调用
this['模块名/action 方法名']()
```

###### 重命名

​	当 `methods` 中存在有与 `mutation ` 和 `action` 重名的方法时，可以为其重命名再扩展进入 `methods`：

```javascript
methods: {
    ...mapMutations('模块名',{
        '<newName>': 'mutation 方法明'
    }),
    ...mapActions('模块名',{
        '<newName>': 'action 方法明'
    })
}

//调用
this['模块名/<newName> 方法名']()
```

##### mapGetters()

```javascript
computed: {
    ...mapGetters(['模块名',['getters 方法名']);
}

//调用 
this.方法名()
```

#### modules 下的 actions

注册在 `modules` 配置中，每个模块的 `actions` 方法第一个形参都会接收一个 `store` 对象。

该 `store` 对象主要包含 **`state`、 `commit`、`dispatch`、`getters`、`rootState`、`rootGetters`** 这些属性。

```javascript
modules: {
    user: {
        actions: {
            setUserInfo({state,commit,dispatch,getters,rootState,rootGetters}){
                ...
            }
        }
    }
}
```

这些属性的使用方法如下：

##### state

​	访问当前模块的 state 数据：

```javascript
actions: {
    setUser(store){
        store.state.['属性名'] = xxx;
    }
}
```

##### commit

​	由于存在**全局命名空间**与**模块命名空间**，所以可以在 `actions` 中访问当前与其他模块的 `mutations` 方法。

###### 当前模块

```javascript
actions: {
    setUser(store){
        store.commit('mutations 方法名')
    },
}
```

###### 其他模块 {root: true}

​	通过在第三个参数中**传入 `{ root: true }` 表示以全局模块的身份去访问其他局部模块的成员**。

```javascript
actions: {
    setUser(store){
        store.commit('模块名/mutations 方法名',['实参值' | null],{root: true})
    },
}
```

##### dispatch

###### 当前模块

```javascript
actions: {
    setUser(store){
        store.dispatch('actions 方法名')
    },
}
```

###### 其他模块 {root: true}

```javascript
actions: {
    setUser(store){
        store.dispatch('模块名/actions 方法名',['实参值' | null],{ root: true})
    },
}
```

##### getters

​	访问当前模块的 getters 数据：

```javascript
actions: {
    setUser(store){
        store.getters.<方法名>();
    }
}
```

##### rootState

​	描述：**`rootState` 可以访问到全局模块的 `state` 数据**。同时也可以以全局模块的身份去**访问其他局部模块的 state 数据**。

###### 当前模块

```javascript
actions: {
    setUser(store){
        store.rootState.<属性名>
    },
}
```

###### 其他模块

```javascript
actions: {
    setUser(store){
        store.rootState.<模块名>.<属性名>
    },
}
```

##### rootGetters

​	描述：**`rootState` 可以访问到全局模块的 `getters` 数据**。同时也可以以全局模块的身份去**访问其他局部模块的 getters 数据**。

###### 当前模块

```javascript
actions: {
    setUser(store){
        store.rootState.<'getters 方法名'>
    },
}
```

###### 其他模块

```javascript
actions: {
    setUser(store){
        store.rootState['模块名/ ']
    },
}
```

#### modules 下的 getters

其实模块内的 `getters` 定义的方法可以接收 4 个参数 **`state`、 `getters`、`rootState`、`rootGetters`** 。作用与上文一致：

```javascript
getters: {
    getUser(state,getters,rootState,rootGetters){
        ...
    }
}
```

## plugins 插件

Vuex 配置支持 `plugins` 选项，注入一些外部插件来扩展 Vuex 的功能。

### Vuex 数据持久化

​	**Vuex  中的数据由于是存储在 Vue 运行内存中的，存在一旦页面刷新 Vuex 数据便会被清空的问题**。

​	而我们的项目中都会有一些需要持久化存储的数据在应用中，例如 token，当从服务端获取到 token 之后需要每次请求的时候都会携带给后台验证，这意味着 token 需要持久化存储。以前的做法是*将 token 存储到 Cookie 中，通过建立 `auth.js` 配置在 Cookie 中封装对 token 的存取方法，从而实现一定的持久化功能*。

​	而由于 Cookie 中不便于存储过多的数据，所以更推荐于使用 `vuex-presistedstate` 插件来实现。

#### 存储在 Cookie 中（旧）

作用：**将 Vuex 的数据持久化存储到 Cookie 中**。

`auth.js`：

```javascript
// 封装操作 token 的方法
// 统一定义一个 token 的 key
const MYTOKEN = 'hash-token';
// 保存 token
export function setToken(value) {
  // localStorage 只能存储字符串，得到的 value 是一个对象，需要使用 JSON.stringify 将 value 对象转为字符串
  window.localStorage.setItem(MYTOKEN, JSON.stringify(value))
}

// 获取 token
export function getToken() {
  // 由于存入的是字符串，取出时需要将字符串转为对象，这里的 return 一定要，需要给外界使用到 token
  return JSON.parse(window.localStorage.getItem(MYTOKEN))
}

// 删除 token
export function delToken() {
  window.localStorage.removeItem(MYTOKEN)
}
```

#### 通过 vuex-persistedstate 插件

安装：

```bash
yarn add vuex-persistedstate
```

语法：

```javascript
import persistedstate from 'vuex-persistedstate'

export default new Vuex.Store({
    state,
    ...
    plugins: [
        new persistedstate({
            key: '<键名>',
            paths: ['<模块名>','<模块名.属性名>'],
            storage: [window.sessionStorage | window.localStorage ...]
        })
    ]
})
```

作用：**将 Vuex 的数据持久化存储到浏览器中，默认是 localStorage**。

##### key 键名

​	指定**存储在 `localStorage` 时的 key 键名**。默认为 `vuex`。

##### paths 持久化对象

- **`paths: ['模块名']`：持久化一个模块内的所有数据**
- **`paths: ['模块名.属性名']`：持久化一个模块内的单个数据**

##### storage 存储媒介

​	指定需要将 Vuex 数据存储在某个媒介中【localStorage（默认）、sessionStorage、Cookie....】

### Logger Plugin 日志插件

由于 `vue` 提供的 `devtools` 插件在调试 `Vuex` 数据的时候有时候会出现延迟问题，即修改了数据无法及时回显查看。

而为了实时查看、调试 `Vuex` 修改的数据状态，提供了 `Logger Plugin` 日志插件。该插件在每次修改了 `Vuex` 内的状态时都会输出一个日志。

如图：

![](media/v3/vuex-createLogger日志插件.png)

#### 导入

##### Vue2 写法

```javascript
import createLogger from "vuex/dist/logger"
```

##### Vue3 写法

```javascript
import { createStore,createLogger } form 'vuex'
```

`vuex.js`：

```javascript
const debug = process.env.NODE_ENV !== "production"; // 开发环境中为true，否则为false
 
export default new Vuex.Store({
    state,
    actions,
    mutations,
    plugins: debug ? [createLogger()] : [] // 开发环境下显示vuex的状态修改
});
```

#### 配置项

`createLogger` 日志插件提供了几个配置项：

```javascript
const logger = createLogger({
    collapsed: [true|false], // 是否自动展开记录的 mutation
    filter(mutaion,stateBefore,stateAfter) {
        // 若 mutaion 需要被记录，则直接返回 true。否则自定义 mutation 记录的行为与规则
        return [(false|xxx) | true] // mutation.type !== "aBlacklistedMutation"
    },
    transformer(state) {
        // 在开始记录之前转换状态
        // 例如，只返回指定的子树
        return state.subTree
    },
    mutationTransformer(mutation) {
        // mutation 按照 { type, payload } 格式记录
    	// 我们可以按任意方式格式化
		return mutation.type
    },
    logger: console // 自定义 console 日志输出实现，默认为 console 本身行为
})
```

## Vuex 4.x

`Vuex4.x` 版本是对应 `Vue 3.x` 版本所兼容的 Vuex 工具库。

- `Vuex3.x`：对应 `Vue 2.x`
- `Vuex4.x`：对应 `Vue 3.x`

`Vuex 4.x` 专门为Vue3 重写了很多新语法，内部根据原先的 `state`、`mutation`、`action` 等结构内置了许多 `useXXX()` hooks 函数并提供对等的功能。

### Vue3 中使用

#### useStore 引入 

Vue3 的 `setup()` 中不存在 `this`，所以无法直接编写 `this.$store` 来获取 `store` 对象。而 Vuex4 提供了 `useStore()` 函数来获取对等的 `store` 对象。

语法：

```javascript
import { useStore } from 'vuex'

setup(){
    const store = useStore()
    // store === this.$store
    console.log(store.state.app.version)
    store.dispatch('xx/xx',{})
}
```

`...mapState()` 的替换：

```javascript
import { computed } from 'vue'
import { useStore } from 'vuex'

const store = useStore()
	
const list = computed(() => {
    return store.state.app.list
})
```

