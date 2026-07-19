# Vue Router 4

`vue-router 4` 是专门为了适配 Vue3 所推出的最新语法糖版本，它相较于 `Vue Router 3.x` 在用法上发生了一些变化。

## 安装、下载

```shell
npm install vue-router@4
```

## 挂载 Vue

在 Vue3 中的 `main.js` 中引入 Vue 依然是采用 `.use()` 方法进行导入：

```javascript
import router from './router'

const app = createApp(App).use(router).mount('#app')
```

## 构建路由配置表

VueRouter4 为了贴合 Vue3 函数式编程的语法，也为其添加了一些新特性的语法：

### createRouter(options) 初始化

作用：**通过传入的 `options` 路由配置，初始化一个路由配置对象**。

```javascript
import { createRouter } from 'vue-router'

const routers = createRouter({})
      
export default routers
```

### history 路由模式 

Vue-Router4 定义**路由模式由 `mode` 改为了 `history` 命名**，接受的值是由 `vue-router` 提供的函数库来定义路由模式：

#### createWebHashHistory() Hash 模式

```javascript
import { createRouter,createWebHashHistory } from 'vue-router'

const routers = createRouter({
    history: createWebHashHistory()
})
      
export default routers
```

#### createWebHistory() history 模式

```javascript
import { createRouter,createWebHistory } from 'vue-router'

const routers = createRouter({
    history: createWebHistory()
})
      
export default routers
```

##### 配置 base 基路径

- **`createWebHistory()` 函数接收一个 `String | Array` 的参数，用来表示在服务器上的基本路径**。
- **效果等价于 `base` 选项配置**

> Vue-Router4 用此方式来替换了 `base` 选项。
>
> > **`base` 参数用于配合 `vue.config.js` 的 `publicPath` 参数来声明在服务器上 Nginx 访问 Vue 项目页面的路径**。

```javascript
import { createRouter,createWebHistory } from 'vue-router'

const routers = createRouter({
    history: createWebHistory('/vue-test') // 服务器路径：https://example.com/vue-test
})
      
export default routers
```

- nginx：

```nginx
location /vue-test {
  try_files $uri $uri/ /index.html;
}
```

#### createMemoryHistory() 内存模式

- 创建一个**基于内存的浏览器 history 记录**。主要目的是为了**处理服务端渲染**。

```javascript
import { createRouter,createMemoryHistory } from 'vue-router'

const routers = createRouter({
    history: createMemoryHistory()
})
      
export default routers
```

### scrollBehavior() 滚动行为

在 Vue Router 4 中，**`scrollBehavior()` 方法的取值由 `{  x:0,y:0 }` 改为了 `{ left: 0, top: 0 }`，作用一致**。

```javascript
const router = createRouter({
  scrollBehavior(to, from, savedPosition) {
    // 始终滚动到顶部
    return { top: 0,left: 0 }
  },
})
```

## 组合式API

### useRoute() 当前路由

Vue3 则通过 `vue-router` 提供的 `useRoute()` 函数返回的 `route` **当前路由对象**来实现。

```javascript
import { useRoute } form 'vue-router'

setup(){
    const route = useRoute()
    
    console.log(route.fullPath)
}
```

### useRouter() 全局路由

Vue3 则通过 `vue-router` 提供的 `useRouter()` 函数返回的 `router` **全局路由对象**来实现。

```javascript
import { useRouter } form 'vue-router'

setup(){
    const router = useRouter()
    
    console.log(router)
}
```

### useLink()

`VueRouter4` 将 `<router-link>` 标签可接受的属性都封装在 `useLink()` 函数中，可借由返回的属性来动态配置 `<router-link>` 标签的属性值：

```javascript
import { RouterLink, useLink } from 'vue-router'
import { computed } from 'vue'

export default {
  name: 'AppLink',

  props: {
    // 如果使用 TypeScript，请添加 @ts-ignore
    ...RouterLink.props,
    inactiveClass: String,
  },

  setup(props) {
    const {
      // 解析出来的路由对象
      route,
      // 用在链接里的 href
      href,
      // 布尔类型的 ref 标识链接是否匹配当前路由
      isActive,
      // 布尔类型的 ref 标识链接是否严格匹配当前路由
      isExactActive,
      // 导航至该链接的函数
      navigate
      } = useLink(props)

    const isExternalLink = computed(
      () => typeof props.to === 'string' && props.to.startsWith('http')
    )

    return { isExternalLink, href, navigate, isActive }
  },
}
```

### 导航守卫

#### onBeforeRouteUpdate(to,from,next)

作用：在**当前路由 URL 被改变，但组件被复用时**调用。

> 例如：对于一个**带有动态参数的路径** /foo/:id，在 /foo/1 和 /foo/2 之间跳转的时候，由于会渲染同样的 Foo 组件，因此组件实例会被复用。而这个钩子就会在这个情况下被调用。

```javascript
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'
import { ref } from 'vue'

export default {
  setup() {
    // 与 beforeRouteUpdate 相同，无法访问 `this`
    onBeforeRouteUpdate(async (to, from) => {
      //仅当 id 更改时才获取用户，例如仅 query 或 hash 值已更改
      if (to.params.id !== from.params.id) {
        userData.value = await fetchUser(to.params.id)
      }
    })
  },
}
```

#### onBeforeRouteLeave(to,from,next)

作用：在==**即将离开当前路由**==时执行。

> `onBeforeRouteLeave()` 守卫通常用来**禁止用户在还未保存修改前突然离开**。该导航**可以通过 `next(false)` 来取消**。

```javascript
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'
import { ref } from 'vue'

export default {
  setup() {
    // 与 beforeRouteLeave 相同，无法访问 `this`
    onBeforeRouteLeave((to, from) => {
      const answer = window.confirm(
        'Do you really want to leave? you have unsaved changes!'
      )
      // 取消导航并停留在同一页面上
      if (!answer) return false
    })
  },
}
```

