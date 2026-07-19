# 基本项目模块封装

## token 处理

> 因为 Cookie 本身存在不能存储的限制，所以需要频繁请求，为减轻服务器的压力。出现了 token 的概念，让后端生成一个长期的 token，存储在用户本地，下次请求时就携带过去由后端校验。

### 封装 token 本地存储

在众多项目中，由于 Cookie 的限制，经常需要用到 token 来进行登录验证。为简化 token 操作，我们通常需要建立一个 `utils/auth.js` 在里面封装对 token 本地化存储的统一处理逻辑。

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

#### Vuex 结合 localstorage 

Vuex 的特点：

- 数据是响应式的
- 数据是保存在内存中的，访问速度比较快；但无法长期保存，且页面一刷新数据就没了

localStorage 的特点：

- 数据是保存在本地的，可以长期保存，但频繁访问比较慢
- 数据不是响应式的

Vuex 和 localStorage 在保存数据方面各有长短，所以在真实项目开发中，我们可以将两者综合起来使用。

- **使用 Vuex 作为媒介传递数据，将获取到的数据保存到 localStorage 中，同时赋值给 Vuex 中，这样就同时保存了两份同样的数据，且该数据是响应式的，可自由操作的**。

`store/index.js`

```javascript
// 初始化 vuex 的
// 导入 vue & vuex
import Vue from 'vue'
import Vuex from 'vuex'
// 导入操作 token 的方法
import { getToken, setToken } from '@/utils/auth.js'
Vue.use(Vuex)
// 创建仓库对象
const store = new Vuex.Store({
  state: {
    // 存储token：
    token: getToken() || {} // 为了防止出现 token 不存在，页面报错的问题
  },
  mutations: {
    // 设置 token
    setToken(state, token) {
      // 将 token 保存到 vuex 中（state）
      state.token = token
      // 将 token 保存到 localstorage 中
      setToken(token)
    }
  }
})

// 暴露出去
export default store
```

`promission.js`：

```javascript
this.$store.commit("setToken", res.data.data);
```

## 封装 axios

由于在项目中会有很频繁的 Ajax 请求，为统一处理请求的发送及后续配置操作。将 axios 的初始化及配置都统一封装在 `utils/request.js` 中。

`utils/request.js`：

```javascript
// 封装 axios
import axios from 'axios'

// 创建 axios 的副本对象
const instance = axios.create({
  baseURL: 'http://ttapi.research.itcast.cn/', //统一请求的接口地址
})

// 暴露副本对象
export default instance
```

### 请求拦截添加 token 校验

在与后端配合进行接口的交互，为简化对 token 的发送，通过 axios 提供的 `interceptors` 拦截器在每次发送请求之前为其 `header` 头信息中添加一个 `Authorization` 校验配置。

```javascript
// 导入 store
import store from '@/store'
....
// 添加一个请求拦截器：
//  请求拦截器：每次发送网络请求时会执行
instance.interceptors.request.use((config) => {
  // config：当前请求的所有的信息
  // 得到 token
  const token = store.state.token.token
  // 判断 token 是否存在
  if (token) {
    // 将 token 添加到请求头中
    config.headers.Authorization = `Bearer ${token}`
    // Bearer : 基础校验
  }
  // 成功的回调
  return config
}, (error) => {
  // 失败的回调
  return Promise.reject(error)
})
```

### token 和 refresh_token

登录成功之后服务器会返回两个 `token` 相关的数据。

`token`：

+ 用来做身份认证的，好让服务器知道你是谁，但是token是有有效期的。当 `token` 失效之后，需要重新登录
+ 用户视角：操作着页面，突然需要重新登录，用户体验不好
+ 有效期一般很短，一般为一天。

`refresh_token`：

+ 它也是一个加密后的 token，用于在token过期后，用于后台验证而获取新的用户 token
  + 【一旦发送 refresh_token ，代表 token 过期了】
+ 有效期一般比较长，如十天半个月的。

#### 校验是否过期

为了解决 `token` 每 `2` 小时过期一次的问题：

+ 监听服务器的响应是否出错 
+ 判断是否是 token 失效，即返回的状态码是否为 401 
  + 是：通过 `refresh_token` 获取新的 `token`
  + 否：不用理会

##### 401 状态码 Unauthorized

401 状态码表示未通过校验。

#### token 失效解决方案

一旦 `token` 过期，服务器会返回 401 的错误码。可以使用 axios 自带的响应拦截器，拦截器 401 错误信息。

在 `axios.interceptors.response.use` 中判断

+ 是否是 `token` 失效
  + 判断错误的状态码是否为 `401`
  + 如果是 `401` ，发送一个请求传入 `refresh_token` ，告知服务器需要得到新的 `token`
  + 再将原来的 `token` 替换掉

​    而由于 axios 具有请求拦截器，它便会拦截到携带有 `refresh_token` 的请求从而将其处理掉，导致 refresh_token 永远也无法被服务器获取，从而没法获取到新的 token。所以我们需要重新创建一个 axios 的 instance 副本对象，单独为其建立一个专门发送 refresh_token 的请求方法，和一个响应拦截器。

> 即 一个 axios 装载请求拦截器，一个 axios 装载响应拦截器。

`utils/request.js`：

```javascript
// 再创建一个 axios 的副本（负责更新 token）
const refInstance = axios.create({
  baseURL: 'http://toutiao.itheima.net/'
})

//  响应拦截器：每次网络请求返回内容后会执行
instance.interceptors.response.use(response => {
  // 响应正常会触发这个回调（正常的状态码：200, 201, 204）
  return response
}, async error => {
  // 响应错误时会触发这个回调（错误的状态码：400，404, 401, 500）得到错误的状态码。
  const status = error.response.status
  if (status === 401) {  // 判断错误的状态码是否是 401
    // 说明是 token 失效，得到 refresh_token
    const refresh_token = store.state.token.refresh_token
    // 根据 refresh_token 去服务器中得到新的 token
    // 注意点：在这不能用 instance ，因为它一旦发送请求会触发自己的请求拦截器，
    // 会将请求头中的 Authorization 用过期 token 覆盖
    const res = await refInstance({
      url: '/v1_0/authorizations',
      method: 'PUT',
      headers: {
        Authorization: `Bearer ${refresh_token}`
      }
    })
    // 将新的 token 替换掉原来的 token
    store.commit('setToken', {
      token: res.data.data.token,
      refresh_token: refresh_token
    })
    console.log('token 更新成功');
  }
  return Promise.reject(error)
})
```

#### token 无感刷新

​	解决了 `token` 失效之后，页面依旧无法正常请求数据，只有手动刷新页面之后，功能才能正常，导致用户体验不好。所以在 `token` 更新之后，重新请求之前因为 token 过期而出错的请求。

- 在 axios  的响应拦截器中接收的 config 参数包含了之前错误请求的所有信息，那么便可以 return 回去利用此 error.config 再重新请求一次。

`utils/request.js`：

```javascript
const instance = axios.create({ baseURL: 'xxx' });

// 再创建一个 axios 的副本（负责更新 token）
const refInstance = axios.create({
  baseURL: 'http://toutiao.itheima.net/'
})

//  响应拦截器：每次网络请求返回内容后会执行
instance.interceptors.response.use(response => {
  // 响应正常会触发这个回调（正常的状态码：200, 201, 204）
  return response
}, async error => {
  // 响应错误时会触发这个回调（错误的状态码：400，404, 401, 500）得到错误的状态码。
  const status = error.response.status
  if (status === 401) {  // 判断错误的状态码是否是 401
    // 说明是 token 失效，得到 refresh_token
    const refresh_token = store.state.token.refresh_token
    // 根据 refresh_token 去服务器中得到新的 token
    // 注意点：在这不能用 instance ，因为它一旦发送请求会触发自己的请求拦截器，
    // 会将请求头中的 Authorization 用过期 token 覆盖
    const res = await refInstance({
      url: '/v1_0/authorizations',
      method: 'PUT',
      headers: {
        Authorization: `Bearer ${refresh_token}`
      }
    })
    // 将新的 token 替换掉原来的 token
    store.commit('setToken', {
      token: res.data.data.token,
      refresh_token: refresh_token
    })
    console.log('token 更新成功');
      // 重新请求之前报错的请求
	return instance(error.config) // .then
  }
  return Promise.reject(error)
})
```

#### 解决 refresh_token 过期失效

`refresh_token` 相较于 `token` 有效期会比较长一些，但也会失效过期，一般返回 403 状态码。

我们可以在更新 token 的代码中，用 `try catch` 判断 refresh_token 是否还生效中，如果失效了，则跳转到登录页面。

`utils/request.js`：

```javascript
+ import { Toast } from 'vant'
+ // 导入 router
+ import router from '@/router'


//  响应拦截器：每次网络请求返回内容后会执行
instance.interceptors.response.use(response => {
  // 响应正常会触发这个回调（正常的状态码：200, 201, 204）
  return response
}, async error => {
  // 携带失效 token 发送的网络请求
  console.dir(error);
  // 响应错误时会触发这个回调（错误的状态码：400，404, 401, 500）
  // 得到错误的状态码
  const status = error.response.status
  // 判断错误的状态码是否是 401
  if (status === 401) {
    // 说明是 token 失效
    // 得到 refresh_token
    const refresh_token = store.state.token.refresh_token
    // 根据 refresh_token 去服务器中得到新的 token
    // 注意点：在这不能用 instance ，因为它一旦发送请求会触发自己的请求拦截器，
+    try {
      // 会将请求头中的 Authorization 用过期 token 覆盖
      const res = await refInstance({
        url: '/v1_0/authorizations',
        method: 'PUT',
        headers: {
          Authorization: `Bearer ${refresh_token}`
        }
      })
      // 将新的 token 替换掉原来的 token
      store.commit('setToken', {
        token: res.data.data.token,
        refresh_token: refresh_token
      })
      // 重新请求之前报错的请求
      return instance(error.config) // .then
 +   } catch {
 +     // 说明 refresh_token 也失效了
 +     // 跳转到登录页面，并且提示过期
 +     Toast.fail('登录已经过期')
 +     // 跳转到登录页面
 +     router.push('/login')
 +     // 返回一个错误信息
 +     return Promise.reject(new Error('refresh_token 已过期'))
 +   }
  }
  return Promise.reject(error) // .catch
})
```



## 导航守卫权限校验

### 登录权限校验

在项目中，部分页面需要登录之后才能够访问到的，所以我们需要在进入页面之前进行登录判断。

是否登录的依据是：**是否存在 `token`**：

+ 存在 `token`：说明已登录，可以直接访问对应的页面
+ 不存在 `token`：说明未登录，跳转到登录页面

同时也需要整理出哪些页面的数据访问需要 token，哪些页面不需要就能展示。

#### 实现

在 `beforeEach()` 前置路由导航中进行判断路由是否需要登录：

+ 需要
  + 再判断是否存在 token：
    + 存在：`next()` 向后执行
    + 不存在：`next('/login')`跳转到登录页面
+ 不需要
  + `next()` 向后执行

```javascript
import store = '@/store';

const token = store.state.token.token;

router.beforeEach((to,form,next) => {
    if(to.path == '/mine') {
        //判断 token 
        if(token){ //已经登录
            next(); //直接跳转
        } else { //未登录
            next('/login'); //跳转到登录页面
        }
    } else {
        next(); //直接跳转
    }
})
```

#### 登录后回到之前的页面

​	将来如果访问的页面是需要登录的页面`（/mine`），由于我们还没有登录，直接访问会跳转到登录页面。此时登录成功之后，我们并不想进入首页，而是**希望重新回到跳转登录之前访问的页面**`(/mine)`。

##### 解决方案

+ 在跳转到登录页面时，我将我们要访问的页面的路径保存到浏览器的地址栏中，由 `url` 查询参数接收并保存。

> 如：`/login?url=/layout/mine`。访问 `/mine` 时要登录，在登录之后重新回到 `/mine` 路由页面。 

+ 登录成功之后，判断是否有保存的路径
  + 有：直接跳转到保存的路径中
  + 无：直接跳转到首页

```javascript
import store = '@/store';

const token = store.state.token.token;

router.beforeEach((to,form,next) => {
    if(to.path == '/mine') {
        //判断 token 
        if(token){ //已经登录
            next(`/login?url=${to.path}`); //将登录之前准备访问的页面保存到 url 地址栏上。登录成功之后进行 push 跳转。
        } else {  //未登录
            next('/login'); //跳转到登录页面
        }
    } else {
        next(); //直接跳转
    }
})
```

登录成功后，得到路径中参数 `url`

+ 如果存在 `url`：跳转到 `url` 对应的路由中
+ 如果没有 `url`：跳转到首页

```javascript
// login.vue 中
methods: {
    loginSubmit(){
        ...
        // 登录成功，得到路径中的参数
        const url = this.$route.query.url;
        if(url){ // 跳转到 url 对应的路径中
           this.$router.push(url);
        } else { // 跳转到首页
           this.$router.push('/')
        }
    }
}
```

#### 退出之后登录回到前页面

`index.vue`：

> 退出之后存储当前所在的页面，等下次登录之后便判断 `/login?redirect=xx` 的值来回跳。

```javascript
this.$confirm('您确定退出该网站吗?', '温馨提示').then(() => {
  // 点击确定后执行的处理
  // 删除token
  // 删除用户信息
  this.$store.commit('user/logout')
  this.$message.success('退出成功')
  this.$router.push('/login?redirect=' + this.$route.fullPath)
})
.catch(() => {// 点击取消后的处理})
```

`login.vue`：

> 调用登录接口 `user/toLogin` 之后判断浏览器的地址栏是否有 `/xxx?redirect=xxx` 的回跳地址记录，有则跳转回该页面，没有则跳转至首页。

```javascript
submit () {
      this.$refs.form.validate(async result => {
        if (result) {
          this.loading = true
          try {
            await this.$store.dispatch('user/toLogin', this.form)
            this.loading = false
            // 如果有回跳地址就取回跳地址，没有就使用/
            const redirect = this.$route.query.redirect || '/'
            this.$router.push(redirect)
          } catch {
            this.loading = false
          }
        } else {
          console.log('验证失败')
        }
      })
    }
```



## 图片资源的引入注意事项

在 Vue 项目中使用图片资源引入的时候，需要注意以下几点：

#### \<template> 中

- 可以引入`绝对路径`、`相对路径`、`@/` 占位符的路径

```vue
<template>
  <div class="dashboard-container">
    <img src="C:/Desktop/hr/src/assets/common/head.jpg" alt="" />
    <img src="@/assets/common/head.jpg" alt="" />
    <img src="../assets/common/head.jpg" alt="" />
  </div>
</template>

以上三种方式都能正常引入
```

> 原因： Webpack 在编译打包项目的时候会将 HTML 中的 image 标签内容通过 loader 进行加载成 base64 的编码内容（可配置），最终打包为 dist 目录在浏览器中运行。

#### \<script> 中

在引入变量时：

- 可以使用绝对路径

- **相对路径 、`@/` 占位符路径 只能通过 `require()` 进行动态引入**

> 原因：Webpack 在对 JavaScript 代码打包的时候，
>
> - 会对 `'@/assets/' ` 类似的内容识别为字符串而不会解析成绝对路径
> - 相对路径中，由于打包后的 dist 没有 assets 目录，所以会找不到图片资源
>

正确使用方式：

> 通过 `require()` 加载：

```javascript
data () {
  return {
    head: require('@/assets/common/head.jpg'),
  }
},
```

#### CSS 中

- 可以使用绝对路径、相对路径

- **`@` 占位符必须替换为 `~@` 占位符**，

  - > `~`开头的引用并非一个别名，而是可以将`~`后边的内容当做一个**模块**请求被解析，所以其后边甚至可以放一个node模块

```css
.bgn {
  background-image: url('~@/assets/common/head.jpg');
    /* 等价于 require(’@/assets/common/head.jpg’) */
}

.bgn2 {
  background-image: url('../../assets/common/head.jpg');
}
```

CSS 中

# 移动端项目

## 屏幕适配

### rem 适配方案

#### amfe-flexible

> `amfe-flexible` 也就是 `flexible`

​	`flexible` 是一个手淘团队开发出的一个用来适配移动端的 js 插件。它会根据用户设备的屏幕宽度将 \<html> 标签的 `font-size` 动态转为对应的 font-size 大小，而我们只需要根据 \<html> 标签上的 font-size 书写对应的 `rem` 布局 CSS 样式即可。

原理：`flexible` 插件会将屏幕分成 10 份，即**将屏幕宽度 px / 10 = rem 的基准值**。

> 比如，屏幕宽度是 414px / 10 = 41.4 px (1 rem)这就是 rem 的基准值。

##### 下载并引入

GitHub 地址：https://github.com/amfe/lib-flexible

```bash
npm install amfe-flexible --save-dev
```

在 `main.js` 中引入：

```javascript
import 'amfe-flexible'
```

这样就不需要再大量的编写 `@media` 媒体查询代码了，只需要像正常编写CSS代码就行。

核心是这两句代码：

```javascript
const deviceWidth = document.documentElement.clientWidth || document.body.clientWidth;
document.querySelector('html').style.fontSize = deviceWidth / 7.5 + 'px';
```



#### postcss-pxtorem 屏幕兼容

​	在开发移动端项目时需要对各种不同宽度的屏幕进行 `rem` 适配，但是将来我们得到的移动端的设计稿是以宽度为：375px 为标准设计的，我们从设计稿中只能得到 px，无法直接得到 rem，所以我们就需要`postcss-pxtorem` 插件来进行处理。

​	解决方案：从设计稿中测量出具体的长度 px，之后直接使用 px 作用单位。再使用 `postcss-pxtorem` 插件，将 px 转为 rem 单位使用`amfe-flexible` 插件，设置 rem 的基准值

##### 引入并使用

先下载：

```bash
npm install postcss postcss-pxtorem --save-dev
yarn add postcss postcss-pxtorem
```

去项目根目录，创建 `postcss.config.js`，添加以下配置：

```js
module.exports = {
  plugins: {
    'postcss-pxtorem': {
      rootValue: 37.5, // 设置基准值
      propList: ['*'], // 所有css属性只要带px都转rem
    },
  },
};
```

### v-scale-screen 大屏兼容

当遇到开发展示多张图表的大屏项目时，普通的 `rem` 适配方案已经不再合适，它会使得项目维护变得繁琐且整体效果并不好。

于是，便推出了**通过 CSS 的 `transform：scale` 缩放方案来进行整体适配，即在页面大小发生变化时，通过 `transform：scale` 对整个页面的元素都进行自适应缩放，达到适配大屏的效果，因为图表基本都是图片，所以 `scale` 缩放方案无疑是最合适的**。

- 推荐使用 `v-scale-screen` 库

#### 介绍

- `v-scale-screen`：大屏自适应容器组件，可用于大屏项目开发，实现屏幕自适应，可根据宽度自适应，高度自适应，和宽高等比例自适应，全屏自适应。

> GitHub：https://github.com/Alfred-Skyblue/v-scale-screen

#### 下载、安装

```shell
npm install v-scale-screen
```

#### 语法

- `Vue2.x`：

```html
<template>
  <v-scale-screen width="1920" height="1080">
    <div>
      <chart>....</chart>
    </div>
  </v-scale-screen>
</template>
```

```javascript
// main.js
import Vue from 'vue'
import VScaleScreen from 'v-scale-screen'

Vue.use(VScaleScreen)
```

- `Vue3`：

```vue
<template>
  <v-scale-screen width="1920" height="1080">
    <div>
      <v-chart>....</v-chart>
      <v-chart>....</v-chart>
      <v-chart>....</v-chart>
      <v-chart>....</v-chart>
      <v-chart>....</v-chart>
    </div>
  </v-scale-screen>
</template>

<script>
import { defineComponent } from 'vue'
import VScaleScreen from 'v-scale-screen'

export default defineComponent({
  name: 'Demo',
  components: {
    VScaleScreen
  }
})
</script>
```

注：使用时请将 `body` 样式设置为 `overflow: hidden;`。

#### 属性

| 属性               | 说明                                                         | 类型                             | 默认值 |
| ------------------ | ------------------------------------------------------------ | -------------------------------- | ------ |
| width              | 大屏宽度                                                     | `Number` or `String`             | 1920   |
| height             | 大屏高度                                                     | `Number` or `String`             | 1080   |
| autoScale          | 自适应配置，配置为 boolean 类型时，为启动或者关闭自适应，配置为对象时，若 x 为 true，x 轴产生边距，y 为 true 时，y 轴产生边距，启用 fullScreen 时此配置失效 | Boolean or {x:boolean,y:boolean} | true   |
| delay              | 窗口变化防抖延迟时间                                         | Number                           | 500    |
| fullScreen         | 全屏自适应，启用此配置项时会存在拉伸效果，同时 autoScale 失效，非必要情况下不建议开启 | Boolean                          | false  |
| boxStyle           | 修改容器样式，如居中展示时侧边背景色，符合 Vue 双向绑定 style 标准格式 | Object                           | null   |
| wrapperStyle       | 修改自适应区域样式，符合 Vue 双向绑定 style 标准格式         | Object                           | null   |
| bodyOverflowHidden | 启用后body的样式会自动设置为 `overflow: hidden`              | Boolean                          | true   |

### vw/vh 适配方案

由于早年前的 `rem` 适配方案是通过改变 `font-size` 大小进行适配，虽然在之前是一个很合适的方案，但它也有一些缺点：

- 经常要因为设计稿（普遍是 750*1334）或其他因素要对元素的宽高大小等参数进行 `rem/px` 换算，一般为 比例系数为100，即 `100px = 1rem`。
- 虽然 `rem` 换算已经是比较方便了，但并不是适合所有项目，有些项目可能换算比例系数是50、16、30等等，这样就造成了很多参数已经严重超出口算力所能及的范畴了，于是后面推出的 `px-to-rem`或者`px2rem`就是为了解决这个问题
- 代码不够简洁，不能一眼懂

所以推出了更合理的 `vw/vh` 适配方案。

> https://www.cnblogs.com/zhangnan35/p/12682925.html

#### postcss-px-to-viewport 插件

`postcss-px-to-viewport` 插件是一款 `PostCss` 插件。

> 由于 `viewport` 单位得到了众多浏览器的支持，故 `rem` 适配方案已经被摒弃，取而代之的是 `vw/vh` 适配方案。

- 原理：

> 它将 `px` 转换成视口单位  `vw`，众所周知，`vw` 本质上还是一种百分比单位，`100vw即等于100%`，即`window.innerWidth`

##### 下载、安装

```shell
yarn add postcss-px-to-viewport -D
```

##### 语法

1. 在项目根目录下添加`.postcssrc.js`文件
2. 添加如下配置：

```javascript
module.exports = {
  plugins: {
    autoprefixer: {}, // 用来给不同的浏览器自动添加相应前缀，如-webkit-，-moz-等等
    "postcss-px-to-viewport": {
      unitToConvert: "px", // 要转化的单位
      viewportWidth: 750, // UI设计稿的宽度
      unitPrecision: 6, // 转换后的精度，即小数点位数
      propList: ["*"], // 指定转换的css属性的单位，*代表全部css属性的单位都进行转换
      viewportUnit: "vw", // 指定需要转换成的视窗单位，默认vw
      fontViewportUnit: "vw", // 指定字体需要转换成的视窗单位，默认vw
      selectorBlackList: ["wrap"], // 指定不转换为视窗单位的类名，
      minPixelValue: 1, // 默认值1，小于或等于1px则不进行转换
      mediaQuery: true, // 是否在媒体查询的css代码中也进行转换，默认false
      replace: true, // 是否转换后直接更换属性值
      exclude: [/node_modules/], // 设置忽略文件，用正则做目录名匹配
      landscape: false // 是否处理横屏情况
    }
  }
};
```

```javascript
/* eslint-disable */
// https://github.com/michael-ciniawsky/postcss-load-config
module.exports = {
	plugins: [
		require('postcss-px-to-viewport')({
			unitToConvert: 'px', // 要转化的单位
			viewportWidth: 1920, // UI设计稿的宽度
			unitPrecision: 6, // 转换后的精度，即小数点位数
			propList: ['*', '!letter-spacing'], // 指定转换的css属性的单位，*代表全部css属性的单位都进行转换
			viewportUnit: 'vw', // 指定需要转换成的视窗单位，默认vw
			fontViewportUnit: 'vw', // 指定字体需要转换成的视窗单位，默认vw
			selectorBlackList: ['nowrap'], // 指定不转换为视窗单位的类名，
			minPixelValue: 1, // 默认值1，小于或等于1px则不进行转换
			mediaQuery: true, // 是否在媒体查询的css代码中也进行转换，默认false
			replace: true, // 是否转换后直接更换属性值
			exclude: [/node_modules/], // 设置忽略文件，用正则做目录名匹配
			landscape: false // 是否处理横屏情况
		})
	]
}
```

##### 需要注意的配置

- `propList`: 当有些属性的单位我们不希望转换的时候，可以添加在数组后面，并在前面加上!号，如`propList: ["*","!letter-spacing"]`,这表示：所有css属性的属性的单位都进行转化，除了`letter-spacing`的
- `selectorBlackList`：转换的黑名单，在黑名单里面的我们可以写入字符串，只要类名包含有这个字符串，就不会被匹配。比如`selectorBlackList: ['wrap']`,它表示形如`wrap`,`my-wrap`,`wrapper`这样的类名的单位，都不会被转换

## 搜索结果高亮

在移动端的搜索下拉框中出现的搜索结果高亮匹配显示，只需要下面这一行代码即可：

```javascript
lighHight(text){ //text: 搜索的内容
    let lis = this.$refs['ul'].$el.children.map(li => {
        li.innerHtml = li.innerText.replace(`<span style="color:red;">${text}</span>`,text); //匹配到内容并高亮
    })
}
```

## 聊天客服

聊天客服的实现核心在于 WebSocket 协议。通过为双方建立全双工通信，使得用户端可以随时接收来自服务端的数据。

WebSocket 如图：

![](media/websocket与http.png)

### 聊天信息渲染为数组

以数组的形式存储聊天数据，并在页面中使用 `v-for` 进行遍历循环：

```vue
<tempalte>
	<!-- 聊天区域 -->
    <div class="chat">
      <div class="item" v-for="(item, index) in chatList" :key="index">
        <van-image class="img" :class="{ right: item.isme }" round src="xx.xx"></van-image>
        <div class="con" :class="{ right: item.isme }"> {{ item.t }} </div>
      </div>
    </div>
</tempalte>

<script>
    export default {
        data() {
            return {
                // 输入框中的内容
                msg: "",
                // 聊天的数组
                chatList: [
                    { isme: false, t: "你好啊！" },
                    { isme: true, t: "你好！" },
                ],
            };
        },
    }
</script>
```

### 实时滚动到底部

每次发送信息之后，需要及时滚动到底部以展示发送的信息。

```javascript
submit() {
    // 点击之后将输入框中的内容添加到 chatList 中
    if (this.msg) {
        this.chatList.push({
            isme: true,
            t: this.msg,
        });
        this.msg = "";
        this.$nextTick(() => {
            // 滚动到最后面
            this.$refs.chat.scrollTop = this.$refs.chat.scrollHeight;
        });
    }
},
```

### 使用 socket.io 库完成聊天功能

WebSocket 提供了 `socket.io` 的 JavaScript 库，它简化并兼容了 WebSocket 协议的编码实现。

- 下载第三方包：

```bash
# 下载socket.io 客户端版本，我们的项目只用的上客户端(建议版本)
npm i socket.io-client
# 下载socket.io 全套（包括端服务端用的和客户端用的）（不建议）
npm i socket.io
```

+ 建立服务器的连接

  ```js
  let socket = io('http://toutiao.itheima.net', {
      query: {
          token: 用户token
      },
      transports: ['websocket']
  })
  ```

+ 收消息

  ```js
  socket.on('message', function (data) {})
  ```

+ 发消息

  ```js
  socket.emit('message', {
      msg: '消息内容',
      timestamp: '发送消息的时间戳'
  })
  ```

#### 实现

```vue
<template>
  <div class="zhi">
    <!-- 聊天区域 -->
    <div class="chat" ref="chatList">
      <div class="item" v-for="(item, index) in chatList" :key="index">
        <van-image class="img" :class="{ right: item.isme }" round src="xx.xx"></van-image>
        <div class="con" :class="{ right: item.isme }">
          {{ item.t }}
        </div>
      </div>
    </div>
    <!-- 输入框区域 -->
    <van-search class="input" v-model="msg" show-action left-icon="" placeholder="说点什么" @search="submit">
      <template #action>
        <div @click="submit">提交</div>
      </template>
    </van-search>
  </div>
</template>

<script>
  import io from 'socket.io-client';

  export default {
    name: 'Custom',
    data() {
      return {
        // 输入框中的内容
        msg: "",
        he: 'https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fpic.jj20.com%2Fup%2Fallimg%2Fmn02%2F022420152S4%2F200224152S4-5.jpg&refer=http%3A%2F%2Fpic.jj20.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=jpeg?sec=1641711357&t=432633c617c691b75441a765c2729f61',
        me: 'https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fpic.jj20.com%2Fup%2Fallimg%2Fmn02%2F022420152S4%2F200224152S4-5.jpg&refer=http%3A%2F%2Fpic.jj20.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=jpeg?sec=1641711357&t=432633c617c691b75441a765c2729f61',
        chatList: [
          // isme：当前对话是属于小智还是我（小智：false, 我：true）
          // t：聊天的内容
          { isme: false, t: '你好啊！' },
        ],
        socket: null
      };
    },
    methods: {
      // 1.0 点击右侧的提交按钮时会触发
      // 2.0 在输入框中点击回车按钮会触发
      submit() {
        // 点击之后将输入框中的内容添加到 chatList 中
        if (this.msg) {
          // 将消息发送到服务器
          this.socket.emit("message", {
            msg: this.msg,
            timestamp: Date.now(),
          });
          this.chatList.push({
            isme: true,
            t: this.msg,
          });
          this.msg = "";
          this.$nextTick(() => {
            // 滚动到最后面
            this.$refs.chatList.scrollTop = this.$refs.chatList.scrollHeight;
          });
        }
      },
    },
    created() {
      //建立连接
      this.socket = io('http://toutiao.itheima.net', {
        query: {
          token: 'dwjidwjio'
        },
        transports: ['websocket']
      });

      //监听服务器
      this.socket.on("message", (data) => {
        console.log(data);
        // 将内容添加到聊天列表中
        this.chatList.push({
          isme: false,
          t: data.msg,
        });
        // 自动滚动到底部
        this.$nextTick(() => {
          // 滚动到最后面
          this.$refs.chatList.scrollTop = this.$refs.chatList.scrollHeight;
        });
      });
    }
  };
</script>

<style lang="scss">
  .zhi {
    font-size: 16px;

    .chat {
      position: fixed;
      top: 46px;
      bottom: 54px;
      left: 0px;
      right: 0px;
      background-color: #eee;
      overflow: auto;

      .item {
        overflow: hidden;
        margin: 10px;

        .img {
          float: left;
          width: 40px;
          height: 40px;
          margin-right: 10px;

          &.right {
            float: right;
            margin-right: 0px;
            margin-left: 10px;
          }
        }

        .con {
          float: left;
          border: 1px solid #3196fa;
          max-width: 70%;
          padding: 10px;
          background-color: #e0effb;

          &.right {
            float: right;
            border: 1px solid #c5e2d4;
            background-color: #9eea6a;
          }
        }
      }
    }

    .input {
      position: fixed;
      bottom: 0px;
      left: 0px;
      width: 100%;
      padding: 10px;
    }
  }
</style>
```



## 记录滚动位置

在此之前，首先了解下 `onscroll` 事件和 `scrollTop` 属性的使用：

### onscroll 元素滚动事件

​	描述：当元素的滚动条滚动时触发的时间。

```javascript
[DOM|window|document].onscroll = function (e) {
    ...
}
```

#### onscroll 事件的定义与触发条件

​	`onscroll` 事件可以被任何元素绑定，包括 `DOM 元素 `、`window 元素`、`document 元素`。

​	**默认初始情况下，只有 `window` 对象拥有 `onscroll` 事件的定义与触发条件**。这是因为 `window` 对象包含的页面默认是当页面高度过大时自动出现滚动条，即 `window `对象自带 `overflow: scroll` 属性，同时它也具备固定的 `height` 高度，所以可以触发 `onscroll` 事件。

​	也就是说，==**只有定义了 overflow: auto|scroll; 内容超过出现滚动条、且给定了 height 的元素本身，才能定义与触发 onscroll 事件**==。*滚动条必须要出现，且滚动条是属于这个元素本身的*。

例如：

```html
<div id="wrap" style="height: 100px;overflow: auto;">
    <div id="inner" style="height: 200px;"></div>
</div>
```

> 因为外层 wrap 元素的高度小于内层 inner 元素的高度，故当设置 overflow: auto; 时会出现滚动条，当拖拽滚动条时就会触发 wrap 的 `onscroll` 事件，而不是 inner 的 `onscroll` 事件。即**这个滚动条是属于 wrap 元素的，所以才会触发它的 `onscroll `事件**。

### scrollTop 距离顶部偏移值

​	描述：**获取元素距离顶部的偏移值**。

​	注意：==**scrollTop 属性必须是设置了 overflow : auto | scroll 属性的 DOM 元素才可以拥有**==。

> 同理， `scrollHeight`、`scrollWidth`、`scrollLeft` 也是一样的。

- window 和 document 对象没有 `scrollTop` 属性。

![](media/scrollTop 属性.png)

例如：

```html
<div id="wrap" style="height: 100px;overflow: auto;">
    <div id="inner" style="height: 200px;"></div>
</div>
```

> 只有 wrap 元素才有 `scrollTop` 属性，同时可以触发 `onscroll` 事件。

#### 兼容性问题

> 获取整个 document 文档的 scrollTop：
>
> > ```javascript
> > //IE -- FF/CH
> > var scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
> > ```

### 实现思路

业务场景：项目开发中，**组件被 `<keep-alive>` 缓存下来后，用户点击按钮切换到其他组件页面再回来时应该还是之前浏览的位置**。

- 在盒子滚动的时候，实时记录它的当前滚动高度 `scrollTop`，在组件被激活时【activated】再把保存的滚动条高度赋值给要定位的元素即可。

```vue
<template>
  <div>
    <keep-alive> <!-- 将数据缓存下来，返回定位时不需要再次刷新请求 -->
  	  <div ref="listCom" style="overflow-y: scroll;height: 100vh;"> <!-- 这里是关键。-->
        <!-- list 滑动列表 -->
      </div>  
  	</keep-alive>
  </div>
</template>

<script>
  export default {
    name: 'List',
    data() {
      return { scrollTop: 0 }
    },
    mounted() {
      //为可滚动，要被定为的元素，定义 onscroll 事件
      this.$refs.listCom.onscroll = () => {
        console.log('scroll', this.$refs.listCom.scrollTop);
        this.scrollTop = this.$refs.listCom.scrollTop;
      }
    },
  }
</script>
```

> **在移动端项目，可以给定 height: 100vh。保证有 height 属性的同时也满足了页面 height 非固定的条件，防止页面无法滑动**。

- 在组件被激活时再把保存的滚动条高度赋值给要定位的元素。

```vue
<script>
  export default {
    name: 'List',
    data() {
      return { scrollTop: 0 }
    },
    mounted(){ .... },
    activated() {
      // 激活时再把之前的滚动条的高度赋值给滚动条，让它滚到对应的位置
      this.$refs.artList.scrollTop = this.scrollTop;
    },
  }
</script>
```

### 关于计算 offsetWidth 和 offsetHeight 的问题	

​	案例：为元素定义一个 mousemove 事件，在事件中通过获取元素的 offsetWidth 和 offsetHeight 来计算出 e.offsetX 的值位置，此时可以发现鼠标移动会有卡顿现象。

​	原因：这是因为每次 mousemove 鼠标移动事件触发后，**浏览器都会调用内部的渲染进程去计算页面该元素的 offsetWidth 和 offsetHeight ，这相当于是直接用硬件的资源去计算，非常消耗性能**，所以尽量在 mousemove 之前一次性就获取到元素的 offsetWidth 和 offsetHeight 值并处理，这样仅仅只调用一次硬件资源。

## 虚拟键盘挡住输入框问题

可以使用 `scrolIntoView()` 方法来解决：

`document.activeElement`： 可以获取到当前点中的元素，`document.active.scrollIntoView()` 方法可以使元素自动滚动到屏幕可视区。

#### `scrollIntoView()`

接收参数：

```javascript
[window|dom].scrollIntoView({
   behavior: "smooth", // smooth | auto  滚动行为
   block: "center", // start | end | center 屏幕滚动到指定区域
})
```

示例代码：

```javascript
export default {
  methods: {
    setInputStyle(footer, refsInput) {
      document.querySelectorAll('input').forEach(input => {
        input.onclick = function() {
          // addEventListener 会覆盖 vantui 行为，onclick 可以定义多个
          // 当 input 框获取焦点时，自动吸顶
          this.scrollIntoView()
        }
      })

      let refs = refsInput
      refs.forEach(input => {
        let field = undefined
        try {
          field = this.$refs[input].$el.querySelector('textarea')
        } catch (error) {
          field = this.$refs[input].$el.querySelector('input')
        }
        field.addEventListener('click', callback)

        function callback(e) {
          if (navigator.userAgent.match(/(iPhone|iPod|Android|ios)/i)) {
            focusInput()
          }
        }
      })

      /*屏幕的高度*/
      let docHeight = window.innerHeight
      function focusInput() {
        window.addEventListener('resize', function() {
          if (docHeight > window.innerHeight) {
            /*安卓手机当键盘弹起时设置页面的高度为屏幕的高度*/
            document.querySelector(`.${footer}`) && (document.querySelector(`.${footer}`).style.display = 'none')
            document.getElementsByTagName('body')[0].setAttribute('height', window.innerHeight + 'px')
          } else {
            /*当键盘收起时*/
            document.querySelector(`.${footer}`) && (document.querySelector(`.${footer}`).style.display = 'block')
            document.getElementsByTagName('body')[0].setAttribute('height', '100%')
          }
        })
      }
    }
  }
}

```

解决方案二：

```javascript
 window.addEventListener('resize', function () {
      console.log('resize', document.activeElement.tagName)
      if (document.activeElement.tagName == 'INPUT' || document.activeElement.tagName == 'TEXTAREA') {
        window.setTimeout(function () {
          document.activeElement.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
          })
        }, 0)
      }
    })
```

解决方案三：

- `针对于 `window.onresize` 的防抖节流操作，并加以优化：

```javascript
methods: {
        /**
     * @param {*} fn 要执行的函数体
     * @param {*} delay 延迟 n 毫秒再执行
     * 实现原理：用户触发行为事件执行 debounce() 函数，定义一个 timer 变量用于存储定时器，第一次会存储一个定时器，之后再次执行检查到 timer != null 时，代表有定时器执行，这时候会将其执行完，不做出反应，在 delay 期间，用户怎么点击都不会有反应，等到 500ms 之后 setTimeout 函数体执行完毕，再次重置 time = null 时，才可继续进行生效，此时用户才可继续点击做出反应。
     */
    debounce(fn, delay = 500) {
      let timer = null
      return (...args) => {
        if (!timer) {
          timer = setTimeout(() => {
            // 重置 this 指向
            fn.apply(this, args)
            timer = null
          }, delay)
        }
      }
    },
    setInputStyle(input) {
      document.querySelectorAll('input').forEach(input => {
        input.onclick = function () {
          // addEventListener 会覆盖 vantui 行为，onclick 可以定义多个
          // 当 input 框获取焦点时，自动吸顶
          this.scrollIntoView()
        }
      })

      let field = this.$refs[input][0].$el.querySelector('input')
      field.addEventListener('click', callback)

      function callback(e) {
        if (navigator.userAgent.match(/(iPhone|iPod|Android|ios)/i)) {
          focusInput()
        }
      }

      /*屏幕的高度*/
      /**
       * docHeight: 获取的是在虚拟键盘还没提升起来时的屏幕高度，用 docHeight 变量接收先暂存起来用以对比，后面进行比对的是虚拟键盘升起来之后的当时屏幕高度，这期间做了一个毫秒的时间差。
       */
      let docHeight = window.innerHeight
      function focusInput() {
        // 执行防抖节流
        window.addEventListener('resize', this.debounce(resizeHandle, 500), false)
      }
      function resizeHandle() {
        // 当升起来之前的屏幕高度 > 当时屏幕高度时 === 虚拟键盘抬起
        if (docHeight > window.innerHeight) {
          /*安卓手机当键盘弹起时设置页面的高度为屏幕的高度*/
          document.querySelector('.van-submit-bar').setAttribute('style', 'display: none')
          document.getElementsByTagName('body')[0].setAttribute('height', window.innerHeight + 'px')
          // 执行 scrollIntoView() 函数，将激活到的元素 activeElement 滚动到可视化顶部区域【start】
          window.setTimeout(function () {
            document.activeElement.scrollIntoView({
              behavior: 'smooth',
              block: 'start'
            })
          }, 0)
        } else {
          /*当键盘收起时*/
          document.querySelector('.van-submit-bar').setAttribute('style', 'display: block')
          document.getElementsByTagName('body')[0].setAttribute('height', '100%')
        }
      }
    },
}
```

# Gitee Pages 项目发布上线

​	使用 `gitee` 将自己写好的项目发布出来，一般以 `[项目名].gitee.io` 命名域名。

+ 1.0 将自己写的项目进行打包

+ 2.0 将自己写的项目提交到 `gitee` 上

  + 将项目中的文件 `.gitignore` 中的 `/dist` 注释： `# /dist`
  + 将项目提交到 `gitee` 中

+ 3.0 发布项目：

  + 在 `gitee` 的项目中找到 `服务`

  + 在 `服务` 下找到 `gitee pages`，并且进入

    + 如果第一进入要进行实名认证：
      + 姓名 & 身份证号 & 身份证正面照 & 身份证反面照 & 手持身份证照
    + 提交信息后，等待一个工作日，才能通过

  + 发布项目：

    选择对应的部署分支和部署目录即可。

之后便可以使用 `http://[项目名].gitee.io` 的形式来访问你的公共项目了。

# 项目打包成 APP

+ 1.0 安装一个开发工具： `HBuilderX`
+ 2.0 创建一个新的项目：

  + 项目的类型：`5+App ` 【html 5 +】

  + 项目的名称：`hmtt`

+ 3.0 将我们打包好的 dist 目录中的内容替换掉项目中的内容
+ 4.0 在 `manifest.json` 中进行配置

  + 基础配置：
    + 应用标识（App）中：点击右侧的 “重新获取按钮”
      + 这步需要一个帐号：如果没有建议大家注册一个，按照引导完成身份证明
  + 图标配置：
    + 自动生成图标：`浏览 -> 选择一张图片 => 自动生成所有的图标并替换`
      + 注意点：图片的类型一定要是 `png`
+ 5.0 点击`发行 -> 原生 App 云打包`
+ 最后进行实名认证

# 自动全局注册组件

​	Vue 项目中使用 `Vue.component()` 方法进行注册一个组件，采用 `Vue.use()` 注册一个插件。但是在很多情况下，两者是可以相互配合使用以达到一些提升效率的方案，例如全局自动注册组件，即**建立一个插件，利用 Vue.use() 会自动执行传入插件的 install() 方法进行初始化构造的机制，在插件的 install() 方法中编写 `Vue.component()` 组件注册步骤，来实现此功能**。

### Vue.use() 使用方法

​	`Vue.use()` 方法要求注入的插件内部必须包含有`install()` 方法，因为 `Vue.use()` 就是利用执行插件的 `install` 方法来实现初始化加载的，即 `install()` 方法相当于插件的构造函数。通常是如下结构：

`Plugin.js`：

```javascript
export default {
    install(Vue,options){
        //Vue : 全局 Vue 实例
        //options : 要注入到 Vue.prototype.xxx 实例身上的选项
        ...
        Vue.component('组件名',组件)
    }
}

//也可以是这样
export default function (Vue,options){
   //Vue : 全局 Vue 实例
   //options : 要注入到 Vue.prototype.xxx 实例身上的选项
   ...
   Vue.component('组件名',组件)
}
```

```javascript
Vue.use(Plugin)

// Vue.use() 会获取到 组件.default 导出的默认对象，若是一个对象，则查找 install() 方法执行，若是一个 function 函数，则直接执行。
```

### require.context() 方法【重点】

> 它是实现自动注册组件功能的重点。

​	作用：一个 Webpack 提供的 API 方法，**通过 `require.context()` 函数可以获取一个上下文，通常用来简化大量频繁的引入组件操作**。

​	`require.context()` 接收三个参数：

- **`directory`：要查找的目录路径**
- **`isFindSub?`：是否查找子目录**
- **`regExp`：要匹配的文件正则表达式**

```javascript
const req = require.context('./component',true,/\.vue$/)
```

过程：`require.context()` 执行后会返回一个 `req` 对象，该 `req` 对象中存在有一个 `keys()` 方法成员，

#### keys() 文件路径数组

​	作用：**它会返回一个 `require.context()` 方法在指定目录下查找到的所有文件路径数组**。

```javascript
const req = require.context('./component',true,/\.vue$/)

console.log(req.keys()) 
// ['./component/SvgIcon.vue','./component/Form/Login.vue','./component/Channel.vue'...]

req.keys().forEach(item => {
    ...
})
```

在拿到所有待注册组件的文件路径之后，便可以传给 `req` 对象本身进行一个 `import` 解构导出操作。

#### `req()` 导出

​	`require.context()` 方法返回的 `req` 对象本身也是一个路径解构函数，它**接收一个路径参数（包含有 export 导出的 .js 文件），它会根据此路径找到对应的 `js` 文件并进行解构成一个对象形式，可通过对象形式来提取出 export 导出的 default 、或其他内容**。

```javascript
const com = req('./component/Form/Login.vue').default 
// 等价于 import { default as com } from './component/Form/Login.vue'
```

在拿到指定路径的组件对象之后，便可以使用 `Vue.component()` 进行注册了：

```javascript
const req = require.context('./component',true,/\.vue$/)

console.log(req.keys()) 
// ['./component/SvgIcon.vue','./component/Form/Login.vue','./component/Channel.vue'...]

req.keys().forEach(item => {
   const com = req(item).default // 等价于 
   Vue.component(com.name,com)
})
```

### 案例：

`plugin.js`：

```javascript
export default {
  install (Vue, options) {
    Vue.prototype.$root = options.root
	
    //获取到 /components/ 目录下的所有 .vue 文件的路径字符串
    const req = require.context('../components/', true, /\.vue$/)
    console.log(req.keys()) // ['./Banner/BannerItem/index.vue', './Banner/index.vue', './Login.vue']

    // 遍历组件路径，进行全局注册
    req.keys().forEach(item => {
      const com = req(item).default
      Vue.component(com.name, com)
    })
  }
}
```

`main.js`：

```javascript
// 执行 `plugin.js` 的 install() 方法运行全局自动注册组件的功能
Vue.use(register, { root: true })
```

`Home.vue`：

```vue
<Login></Login>
<Banner></Banner>
<BannerItem></BannerItem>
```

# 请求节流

axios 提供了一个 `CancelToken` 配置项，用于在项目中取消中止某个 axios 请求，并将其状态设置为 `canceled`。

当用户的设备网络比较慢，但用户却手贱在很短的时间内发送了很多个同类型的请求，比如分页的索引，这时候为了考虑到服务器的压力，我们可以在请求的时候对齐进行限制，对短时间内触发的多个同类型请求，只保留最后一个，前面的请求全部通过 `CancelToken` 钩子函数取消，用户最终只会看到他最后一次点击所发送的请求而得到结果。

`request.js`：

> 实现思路：在 `axios.interceptors` 请求拦截器中初始化 `CancelToken` 对象，（由于可能存在多个不同的请求），将其存储于一个 `cancelArr`数组中。在请求发起经过 interceptors 请求拦截器时，先对该请求的 URL 和 Method 属性进行判断是否在 `cancelArr` 数组中存在过，即重复请求，如果有则直接取消上一个即存储在 `cancelArr` 数组中的同类型 axios 请求。

```javascript
...
const _axios = axios.create({
  baseURL: process.env.VUE_APP_BASE_API
})

let cancelArr = []
_axios.interceptors.request.use((config) => {
    // 判断是否有同类型请求
    cancelArr = cancelArr.filter((item) => {
        // 有同类型请求，直接取消，并将取消的 axios 请求成员从 cancelArr 数组中删除
        if(item.url === config.url && item.method === config.method) {
            item.fn()
            return false
        }
        return true
    })
    
    // 存储已发送的请求
    config.cancelToken = new axios.CancelToken((fn) => {
        cancelArr.push({
            url: config.url,
            methos: config.methos,
            fn: fn
        })
    })
    
    return config
})
...
```

同时，在用户切换页面时，将上一个页面发送的所有请求都取消，以此达到节流效果。

> 实现思路：将 axios 的取消请求的方法暴露出去，在导航守卫中取消上一个页面的所有请求。

`request.js`

```javascript
// 先将取消请求的方法暴露出去
export function cancelAll(){
    cancelArr = cancelArr.filter((item) => {
        item.fn()
        return false
    })
}
```

`router.js`

```javascript
import { cancelAll } from '@/utils/request'

router.afterEach((to,from,next) => {
    cancelAll()
    ...
})
```

# ElementUI 相关

## el-table 渲染转换数据

ElementUI 的 `el-table` 组件在进行数据渲染的时候，经常会遇到要渲染的数据是需要进行二次转换的情况，例如，{性别 1 = 男}...。

比较常见的有 4 种方法：

转换规则：

```javascript
hireType: [ { id: 1, value: '正式' }, { id: 2, value: '非正式' }]
```

### :formatter 

ElementUI 自带的转换属性。

```vue
<el-table-column label="聘用形势" sortable prop="employment" :formatter="formatter" />

<script>
export default {
    methods: {
        // row: 行数据
        // column: 列数据
        // cellValue: 传入的字段数据
        // index: 索引值
        formatter(row,column,cellValue,index){
            const result = hireType.find(item => item.id === cellValue)
            return result ? result.value : '-'
        }
    }
}
</script>
```

#### filter 过滤器

缺点：无法对异步获取的数据进行更新，容易出问题

```vue
<el-table-column label="聘用形势" sortable prop="employment">
	<template v-slot="{ row }">
        <div>
            {{ row.employment || formatterOfEmployment }}
        </div>
    </template>
</el-table-column>

<script>
export default {
    filter: {
        formatterOfEmployment(str) {
            const result = hireType.find(item => item.id === cellValue)
            return result ? result.value : '-'
        }
    }
}
</script>
```

#### directives 自定义指令

缺点：代码量过多

```vue
<el-table-column label="聘用形势" sortable prop="employment">
	<template v-slot="{ row }">
        <div v-formatValue="row.employment"></div>
    </template>
</el-table-column>

<script>
export default {
    directives: {
        formatValue: {
            inserted(dom,options,vnode){
                vnode.context.formatter(options.value)
            }
        }
    },
    methods: {
        formatter(value){
            const result = hireType.find(item => item.id === value)
            return result ? result.value : '-'
        }
    }
}
</script>
```

#### 获取数据时转换 [推荐]

缺点：当处理数据转换的逻辑计算所用时间超过了 ElementUI 渲染的时间时，会导致渲染不及时而报错。

```vue
<el-table-column label="聘用形势" sortable prop="employmentFormatter">
	<template v-slot="{ row }">
        <div v-formatValue="row.employment"></div>
    </template>
</el-table-column>

<script>
export default {
    created(){
        this.getData()
    },
    methods: {
        getData(){
            getList().then(res => {
                res.data.rows.forEach(item => {
                    const result = hireType.find(item => item.id === value)
            		item.employmentFormatter = result ? result.value : '-'
                })
            })
        }
    }
}
</script>
```

## 自定义指令绑定DOM 事件

通过 `dom.contains()` 方法来判断用户点击的区域是否在某个 DOM 元素内，实现一些业务逻辑。比如下拉列表的显示/关闭。

`index.js`：

```javascript
export default {
    outClick: {
        inserted(dom,options,vnode){
            vnode.context.fn = (e) => {
                //如果用户鼠标 e 点击的元素不是 dom 区域内，则调用相关的钩子[关闭]
                if(!dom.contains(e.target)){
                    options.value()
                }
            }
            document.addEventListener('click',vnode.context.fn)
        },
        unbind(dom,options,vnode){
            document.removeEventListener('click',vnode.context.fn)
        }
    }
}
```

`index.vue`：

```vue
<div v-outClick="treeCloseEvent"><!--传入钩子-->
   <el-input v-model="form.departmentName" readonly @focus="focusEvent" />
   <el-tree v-if="treeShow" :data="treeData" :props="{ label: 'name' }" @node-click="nodeClick" />
</div>

<script>
export default {
    data(){
        return {
            treeShow: true
        }
    },
    methods: {
        treeCloseEvent(){
            this.treeShow = false
        }
    }
}
</script>
```

# Vue 性能优化

## 渲染--静默刷新

Vue的渲染有个小缺点：

- 对象：只能监听并刷新原有属性，后继动态新增的属性无法自动更新
- 数组：Vue 只能监听修改原数组的方法，其他修改操作无法监听。如利用下标修改成员值。

这是因为 Vue 在第一次渲染时，会为对象中的属性添加响应式，这样才能实现双向数据绑定，而后继的就需要手动操作。

通常有两种方式：

### `$set(obj,name,value)`

- 对象：`$set(obj,name,value)`
- 数组：`$set(arr,index,value)`

这是 Vue 官方提供的专门用于解决监听没有响应式的属性，让我们对传入的 obj 属性手动添加响应式，使其能够正常修改和自动更新值。

```javascript
this.obj = {a : 1}
// this.obj.b = 1 这是不会被监听到改动的
this.$set(this.obj,'b',2)
```

```javascript
this.arr = [1,2,3]
// this.arr[0] = 2 这是不会被监听到改动的
this.$set(this.arr,0,2)
```

### v-if 切换值--还原初始化

以下这段代码是重点，有很多应用场景：

- 利用 **`v-if` 切换值会让组件重新渲染、对应的数据会被初始化重置**的原理：
  - 一步将在组件后继新增的属性添加响应式
  - 还原组件的数据状态

```vue
<button @click="reset">还原</button>
<!--
	v-if 会重新渲染 <div> 元素，里面的 Son 组件所包含的数据状态会被重置
-->
<div v-if="blo">
    {{obj}}
    <Son></Son>
</div>

<script>
export default {
    data(){
        return {
            obj: {
                a: 1
            }
            blo: true
        }
    },
    methods: {
        reset(){
            this.obj.b = 2 //无法被 Vue 监听到
            
            //在这里切换组件的状态，从而静默刷新组件所包含的数据，obj.b 也会被添入到此组件的响应式队列中
            this.blo = false
            this.$nextTick(() => {
                this.blo = true
            })
        }
    }
}
</script>
```

## 懒加载/渲染组件

​	在项目开发中，当一个页面有很多个组件，但有些组件却不是必要首次加载的，只有当用户点击时才会加载显示，类似这种的组件就可以实现**组件在使用时才加载渲染，不使用时则冻结**的效果，以此来提高页面性能。

​	主要通过 异步组件 + 动态组件 来实现。

#### 异步组件 + 动态组件

```vue
<template>
	<div>
        <!-- 只有 com 变化时，才加载渲染 -->
        <component :is="com" :info="info"></component>
        <button @click="toggleCom">懒加载 info 组件</button>
    </div>
</template>

<script>
export default {
    components: {
        // 异步懒加载组件：import() 属于运行时调用方法，所以相比于 import xxx from ... 编译期间执行的语法会更晚执行。类似于 require() 方法
        info: () => import('@/components/info.vue')
    },
    data(){
        return {
            com: '' // 初始化默认不加载与渲染 info 组件
        }
    },
    methods: {
        toggleCom(){
            this.com = 'info'
        }
    }
}

</script>
```

## 分页容量数据持久化

当使用列表分页时，通常会遇到对分页的 `pageSize` 进行持久化，这样一来每次请求都符合用户习惯来发送对应长度的列表。

`index.vue`：

```vue
<script>
import jsCookie from 'js-cookie'
export default {
    data(){
        return  {
            paging: {
                pageNum: 0
                pageSize: jsCookie.get('pageSize') || 10
            }
        }
    },
    methods: {
        changePageSize(size) {
            this.paging.pageSize = size
            jsCookie.set('pageSize',size)
        }
    }
}
</script>
```

# Excel 导入导出功能

## Excel 导入功能

### vue-template-admin upload 组件解析

> 知名的 Vue 后台管理系统框架 `vue-template-admin` 内封装了一个 Upload 上传组件，可以使用它来实现导入导出功能。

`upload.vue`：

```vue
<template>
  <div class="uploadExcel">
    <input ref="excel-upload-input" class="excel-upload-input" type="file" accept=".xlsx, .xls" @change="handleClick" />
    <div class="left">
      <el-button :loading="loading" style="margin-left: 16px" size="mini" type="primary" @click="handleUpload"> 点击上传 </el-button>
    </div>
    <div class="right" @drop="handleDrop" @dragover="handleDragover" @dragenter="handleDragover">
      <span>将文件拖到此处</span>
    </div>
  </div>
</template>

<script>
import XLSX from 'xlsx'
export default {
  name: 'UpdateExcel',
  props: {
    beforeUpload: Function, // eslint-disable-line
    // 方法要返回boolean值，它可以定义解析excel前的限制条件，比如 size 文件大小限制
    onSuccess: Function // eslint-disable-line
    // 拿到解析excel后的回调函数
  },
  data() {
    return {
      loading: false,
      //最后要返回的数据格式
      excelData: {
        header: null,
        results: null
      }
    }
  },
  methods: {
    // 生成要解析完成后的数据结构，excelData 对象用于返回给外部接收
    generateData({ header, results }) {
      this.excelData.header = header
      this.excelData.results = results
      // props 方法：由外部传入并接收解析成功后的数据，并由外部来决定该如何处理
      this.onSuccess && this.onSuccess(this.excelData)
    },
    handleDrop(e) {
      // 由于浏览器存在文件拖入会默认开启一个新标签窗口来打开文件的行为，所以这里需要禁止冒泡给浏览器对象
      e.stopPropagation()
      e.preventDefault()
      if (this.loading) return
      //拿到拖入的文件对象数组
      const files = e.dataTransfer.files
      if (files.length !== 1) {
        // 只支持一个文件拖入
        this.$message.error('Only support uploading one file!')
        return
      }
      const rawFile = files[0] // 只使用第一个文件

      // 判断是否是 excel 文件
      if (!this.isExcel(rawFile)) {
        // 只支持excel文件
        this.$message.error('Only supports upload .xlsx, .xls, .csv suffix files')
        return false
      }
      // 开始解析excel
      this.upload(rawFile)
      e.stopPropagation()
      e.preventDefault()
    },
    handleDragover(e) {
      e.stopPropagation()
      e.preventDefault()
      //设置鼠标手势
      e.dataTransfer.dropEffect = 'copy'
    },
    handleUpload() {
      this.$refs['excel-upload-input'].click()
    },
    handleClick(e) {
      const files = e.target.files
      const rawFile = files[0] // only use files[0]
      if (!rawFile) return
      this.upload(rawFile)
    },

    upload(rawFile) {
      // 成功上传了，就重置 Input
      this.$refs['excel-upload-input'].value = null

      if (!this.beforeUpload) {
        // 如果父组件没有传入 beforeUpload 就直接解析 excel
        this.readerData(rawFile)
        return
      }
      // 如果传入了beforeUpload,它执行后要返回一个boolean值，如果boolean为true才开始解析
      const before = this.beforeUpload(rawFile)
      if (before) {
        this.readerData(rawFile)
      }
    },
    // 解析excel
    readerData(rawFile) {
      this.loading = true
      // 使用 xlsx 插件解析 excel 文件数据
      return new Promise((resolve, reject) => {
        const reader = new FileReader()
        // 读取文件完成后
        reader.onload = e => {
          const data = e.target.result
          // 读取 excel 文件内容，并形成一个数组返回【excel 由多个表格组成】
          const workbook = XLSX.read(data, { type: 'array' })
          // 返回第一个 excel 表格的名称
          const firstSheetName = workbook.SheetNames[0]
          // 根据 excel 表名称，返回对应的工作表格
          const worksheet = workbook.Sheets[firstSheetName]
          // 解析工作表格的头部数据
          const header = this.getHeaderRow(worksheet)
          // 解析工作表格的主体内容数据，并返回一个 json 格式
          const results = XLSX.utils.sheet_to_json(worksheet)
          // header头部数据  results:列表数据，传给 onSuccess 给外部接收并处理
          this.generateData({ header, results })
          this.loading = false
          resolve()
        }
        // 读取 excel 文件为数组流
        reader.readAsArrayBuffer(rawFile)
      })
    },
    // 解析表格头部行数据
    getHeaderRow(sheet) {
      const headers = []
      const range = XLSX.utils.decode_range(sheet['!ref'])
      let C
      const R = range.s.r
      /* start in the first row */
      for (C = range.s.c; C <= range.e.c; ++C) {
        /* walk every column in the range */
        const cell = sheet[XLSX.utils.encode_cell({ c: C, r: R })]
        /* find the cell in the first row */
        let hdr = 'UNKNOWN ' + C // <-- replace with your desired default
        if (cell && cell.t) hdr = XLSX.utils.format_cell(cell)
        headers.push(hdr)
      }
      return headers
    },
    // 判断是否是 excel 文件格式
    isExcel(file) {
      return /\.(xlsx|xls|csv)$/.test(file.name)
    }
  }
}
</script>

<style lang="scss" scoped>
.uploadExcel {
  display: flex;
  width: 800px;

  margin: 0 auto;
  border: 1px dashed #ccc;
  .excel-upload-input {
    display: none;
    z-index: -9999;
  }
  .left {
    flex: 1;
    height: 200px;
    display: flex;
    justify-content: center;
    align-items: center;
    border-right: 1px dashed #ccc;
  }
  .right {
    flex: 1;
    height: 200px;
    display: flex;
    justify-content: center;
    align-items: center;
  }
}
</style>
```

`import.vue`：

```vue
<template>
  <div class="import">
    <el-card>
      <h2 class="title">员工导入</h2>
      <UpdateExcel :before-upload="beforeUpload" :on-success="onSuccess" />
    </el-card>
  </div>
</template>
<script>
import moment from 'moment'
import { sysUserBatch } from '@/api/employees.js'
export default {
  methods: {
    beforeUpload(file) {
      return true
    },
    // excel 数据解析完成
    async onSuccess(obj) {
      // 将数据的中文的key转换成英文  1：数据循环  2：对象循环  拿到每一个key与value值，单独生成一个新对象添加到数组
      // 转换规则
      const temp = {
        入职日期: 'timeOfEntry',
        姓名: 'username',
        工号: 'workNumber',
        手机号: 'mobile',
        转正日期: 'correctionTime'
      }
      // 1:循环列表数据
      const newArr = obj.results.map(item => {
        const newObj = {}
        // 循环对象数据
        Object.keys(item).forEach(item2 => {
          // 产生一个以英文为key的对象
          if (item2 === '入职日期' || item2 === '转正日期') {
            newObj[temp[item2]] = this.changeDate(item[item2])
          } else {
            /*
            通过对象映射的方式：
                  item2 => '入职日期' 
                    temp['入职日期'] => timeOfEntry
                     newObj['timeOfEntry'] = xxx
            */
            newObj[temp[item2]] = item[item2]
          }
        })
        return newObj
      })
    },
    changeDate(num) {
      // excel时间特性：它是1900年开始，以天数计算时间到目前的总天数，以1开始为单位，以8点作为起始时间
      //  将天数转换成时间戳
      // 先将总天数转换成时间戳，-1天，-8小时后的时间戳
      const t = new Date((num - 1) * 24 * 60 * 60 * 1000 - 8 * 60 * 60 * 1000)
      // 这个时间就是1970到现在的时间值，js时间是从1970年开始计算，需要再减少70年
      t.setYear(t.getFullYear() - 70)
      return moment(t).format('YYYY-MM-DD')
    }
  }
}
</script>
<style lang="scss" scoped>
.import {
  padding: 20px;
  .title {
    text-align: center;
    margin-bottom: 30px;
  }
}
</style>
```

map 和 forEach 的区别：

- `forEach` ：迭代一个数组，接收 `item` 和 `index` 两个参数，返回 `undefined`
- `map`：迭代一个数组，接收 `item` 和 `index` 两个参数，可以每次循环之后 `return` 一个数组项，最终返回一个新的数组

#### Excel 时间转换

> 需要注意：Excel 表格内的日期转换规则与编程界通用的时间戳规则不一致。
>
> - excel：从 1900 年开始计算，结果以 天 为单位，从 1 开始算，以 8 点为时间开始点
> - js：从 1970 年开始计算，结果以 毫秒 为单位，从 0 开始算，以 24 点为时间开始点

从以上两者规则可以看出，差距很大，所以需要进一步的转换：

```javascript
methods: {
    changeDate(num){
    	// 将天数转换为时间戳
        // 先计算出 num 天数的时间戳（减去一天），最后再减去多出来的 8 小时的总值（Excel 以 8 点开始，num 的天数值相较于时间戳每天多出了 8 小时）
        const t = new Date((num - 1) * 24 * 60 * 60 * 1000 - (8 * 60 * 60 * 1000))
        // 设置年份（减去 Excel 多算的 70 年）
        t.setYear(t.getFullYear() - 70)
        return moment(t).format('YYYY/MM/DD')
	}
}
```

## Excel 导出功能

Excel 的导出功能通常是由后端来实现的，前端只负责将后端提供的接口下载文件即可。

但 `xlsx` 插件也提供了 Excel 的导出功能，使得前端也能自行实现导出：

`utils.js`：

```javascript
import { saveAs } from 'file-saver'
// 生成excel与解析excel数据
import XLSX from 'xlsx'

// 将json数据转换成excel并提供下载
// header：头部  ['姓名','转正时间'...]
// data:列表数据  [['张三'，‘2021-12-01’...]]
// filename:下载的文件名,默认是excel-list
export function export_json_to_excel({
  multiHeader = [],
  header,
  data,
  filename,
  merges = [],
  autoWidth = true,
  bookType = 'xlsx'
} = {}) {
  /* original data */
  filename = filename || 'excel-list'
  data = [...data]
  data.unshift(header);

  for (let i = multiHeader.length - 1; i > -1; i--) {
    data.unshift(multiHeader[i])
  }

  var ws_name = "SheetJS";
  var wb = new Workbook(),
    ws = sheet_from_array_of_arrays(data);

  if (merges.length > 0) {
    if (!ws['!merges']) ws['!merges'] = [];
    merges.forEach(item => {
      ws['!merges'].push(XLSX.utils.decode_range(item))
    })
  }

  if (autoWidth) {
    /*设置worksheet每列的最大宽度*/
    const colWidth = data.map(row => row.map(val => {
      /*先判断是否为null/undefined*/
      if (val == null) {
        return {
          'wch': 10
        };
      }
      /*再判断是否为中文*/
      else if (val.toString().charCodeAt(0) > 255) {
        return {
          'wch': val.toString().length * 2
        };
      } else {
        return {
          'wch': val.toString().length
        };
      }
    }))
    /*以第一行为初始值*/
    let result = colWidth[0];
    for (let i = 1; i < colWidth.length; i++) {
      for (let j = 0; j < colWidth[i].length; j++) {
        if (result[j]['wch'] < colWidth[i][j]['wch']) {
          result[j]['wch'] = colWidth[i][j]['wch'];
        }
      }
    }
    ws['!cols'] = result;
  }

  /* add worksheet to workbook */
  wb.SheetNames.push(ws_name);
  wb.Sheets[ws_name] = ws;

  var wbout = XLSX.write(wb, {
    bookType: bookType,
    bookSST: false,
    type: 'binary'
  });
  saveAs(new Blob([s2ab(wbout)], {
    type: "application/octet-stream"
  }), `${filename}.${bookType}`);
}
```

使用与实现：

> 假设
>
> 已有数据列表：
>
> - header: `['userName','mobile','timeOfEntry','employment','workNumber','departmentName','correctionTime']`,
> - result: `[{ userName: '黄开军',mobile: '17674123978',timeOfEntry: '2018/05/16',employment: '正式',workNumber: 'SC65',departmentName: '万达信息',correctionTime: '2018/07/29'},...]`
>
> 要导出的表格格式：
>
> - header: `['姓名','手机号','入职日期','聘用形式','工号',''组织名称,'转正日期']`
> - result: `[['黄开军','17674123978‘,'2018/05/16','正式','SC65','万达信息','2018/07/29'],...]`
>
> 最核心的地方就在于 `header`  头部数据的关系映射与转换规则。

```vue
<template>
	<div>
        <el-button @click="exportExcel">导出表格</el-button>
        <el-table :data="list">...</el-table>
    </div>
</template>

<script>
import {export_json_to_excel} from '@/utils'
    
export default {
    data(){
        return {
            list: [],
            
        }
    },
    methods: {
        // Excel 表格导出功能，（将el-table的数据导出）
        exportExcel(){
            // 创建数据转换规则
            const map = {
                '姓名': 'userName',
                '手机号': 'mobile',
                '入职日期': 'timeOfEntry',
                '聘用形式': 'employment',
                '工号': 'workNumber',
                '组织名称': 'departmentName',
                '转正日期': 'correctionTime'
            }
            
            // 当有分页的功能时，将 pageSize 设置为最大值，拿取到所有数据，并根据该数据进行转换处理
            const result = await sysUser({
                pageNum: 0,
                pageSize: 1000  //假设最大有 1000 条数据
            })
            
            // 对数据做映射提取的转换处理 [[...],[...]]
            const arr = result.map(item => {
                // 返回一个数组，并由 arr 接收并 push
                // ['黄开军','17674123978',...]
                return Object.keys(map).map(key => {
                   /* header[key] ==> header['姓名'] ==> item[header['userName']] ==> '黄开军' ...*/
                   return item[header[key]]
                })
            })
            
            // 最终由 XLSX 插件做导出处理
            import('@/utils.js').then(tool => {
                tool.export_json_to_excel({
                    header: Object.keys(header),  // 表格头部标题数据
                    data: arr,  // 表格列表数据
                    fileName: '用户列表'  // 导出的表格名称
                })
            }).catch((err) => {
                console.error('表格导出失败',err)
            })
        }
    }
}
</script>

```

## Excel 文件下载

Excel 文件下载的操作其实与 `<a>` 标签创建 `URL.createObjectURL(blob)` 流一样的原理，不同点在于：

请求体必须指定 ： `responseType: 'blob'`。否则会出现成功下载了却打不开的情况。

```javascript
//导出表格
export function exportTable(params){ 
  return axios({
    url: "/userlifetime/trend/export",
    method: "get",
    responseType: 'blob',
    params: params,
  });
}
```

```javascript
// 导出表格
exportTableHandle(dateTypeLabel, type) {
  exportTable().then(res => {
        // 需要修改类型，此处 type 类型对应 .xlsx
        const blob = new Blob([res], {type: 'blob'})
        const objectUrl = URL.createObjectURL(blob)
        const a = document.createElement('a')
        a.href = objectUrl
        a.download = `test.xlsx` // 文件名 ，
        // a.click()
        // 下面这个写法兼容火狐
        a.dispatchEvent(
            new MouseEvent('click', {
                bubbles: true,
                cancelable: true,
                view: window
            })
        )
        window.URL.revokeObjectURL(blob)
	})
},
```



# 上传功能

在项目开发中，上传文件的应用场景非常的多，一般情况下，上传的接口都是由公司内部自己开发一套适用于任何场景都可以使用的接口，但是这意味着该接口所涉及到的工作量与技术点就非常的多，且不稳定。于是大公司选择了前者自己研发，小公司则选择了性价比更高的第三方云存储服务，国内知名的云技术服务商基本上是 阿里云 和 腾讯云。以下是腾讯云存储 COS 基本使用流程：

## 腾讯云存储COS 

​	**对象存储（Cloud Object Storage，COS）**是由腾讯云推出的无目录层次结构、无数据格式限制，可容纳海量数据且支持 HTTP/HTTPS 协议访问的分布式存储服务。腾讯云 COS 的存储桶空间无容量上限，无需分区管理，适用于 CDN 数据分发、数据万象处理或大数据计算与分析的数据湖等多种场景。

> 首先进行登录注册 > 实名认证 > 公有读私有写

- 控制台：https://console.cloud.tencent.com/cos/bucket

  > 1. 创建存储桶对象，并完成相关配置项
  > 2. 存储桶 CORS 跨域访问控制：https://console.cloud.tencent.com/cos/bucket?bucket=hr-1305184603&region=ap-guangzhou&type=securityconfig&anchorType=corsSetting

- 产品 API 文档：https://cloud.tencent.com/document/product/436

- SDK 下载列表：https://console.cloud.tencent.com/cos/sdk  [也可 maven 配置 /  npm 下载]
- Secret 密钥管理：https://console.cloud.tencent.com/cam/capi

### 使用示例

- 安装 SDK ：

```bash
npm install --save cos-js-sdk-v5
```

- 使用：

`index.js`：

```javascript
import COS from 'cos-js-sdk-v5'

// 实例化 COS 对象
const cos = new COS({
    SecretID: '',
    SecretKey: ''
})

// 上传配置
cos.putObject(
 {
    Bucket: 'hr-1305184603', // 存储桶名称
    Region: 'ap-guangzhou', // 存储桶所在地域
    Key: file.uid + '', // 上传的文件对象 id 唯一值，必须是字符串
    StorageClass: 'STANDARD', // 固定值
    Body: file, // 上传的文件对象
    onProgress: (progressData) => { // 上传进度事件
    	/*
    		progressData: {
    			loaded: 1005180, // 已上传文件大小
    			total: 1005180,  // 总上传文件大小
    			speed: 1100963.86,  // 总用时
    			percent: 1 // 进度 1: 完成, 0: 未开始
    		}
    	*/
    }
 },
 (err || data) => { // 上传结果回调函数
    // err 和 data ：二者存其一，有 err 代表上传失败，有 data 代表上传成功，接收一个返回值
    /*
    	data: {
        	ETag: "",  // 有效期标记
            Location: "hr-1305184603.cos.ap-guangzhou.myqcloud.com/1659251801441", // 上传成功的图片地址，可添加 http:// || https:// 前缀
            headers: {content-length: '0'}, // header 头部
            statusCode: 200 // 状态码
        }
    */
  }
)
```

## 上传组件封装

`uploadImg.vue`：

```vue
<template>
  <div class="uploadImg">
    <el-upload class="avatar-uploader" action="https://jsonplaceholder.typicode.com/posts/" :show-file-list="false" :before-upload="beforeAvatarUpload" :http-request="httpRequest" >
      <img v-if="value" v-globalImgerror="defaultImg" :src="value" class="avatar" @click.stop.prevent="isShow = true" >
      <i v-else class="el-icon-plus avatar-uploader-icon" />
    </el-upload>
    <!-- 删除按钮 -->
    <div v-if="value" class="del" @click="del">X</div>
    <!-- 预览 -->
    <el-dialog title="图片预览" width="500px" :visible.sync="isShow">
      <img style="width: 100%" :src="value" alt="">
    </el-dialog>
    <transition name="fade">
      <el-progress v-if="loading" :percentage="percentage" />
    </transition>
  </div>
</template>
<script>
import COS from 'cos-js-sdk-v5'
const cos = new COS({
  SecretId: 'AKIDNXR8bpeSF1JL8EyZopxRfdHgqGUeuEn8',
  SecretKey: 'HJ9mAbQEn7jgjY9swEI6yAamk7MN8hty'
})
export default {
  name: 'UploadImg',
  props: {
    value: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      defaultImg: require('@/assets/common/head.jpg'),
      loading: false,
      percentage: 0,
      isShow: false
      //   imageUrl: ''
    }
  },
  methods: {
    beforeAvatarUpload(file) {
      return true
    },
    httpRequest(res) {
      this.loading = true
      this.percentage = 0
      cos.putObject(
        {
          Bucket:
            'dhf481229-1305249343' /* 必须：存储桶，使用自己注册的存储桶 */,
          Region: 'ap-guangzhou' /* 存储桶所在地域，必须字段 */,
          Key: res.file.uid + '' /* 必须，要求是字符串 */,
          StorageClass: 'STANDARD', // 固定，不用修改
          Body: res.file, // 上传文件对象
          onProgress: (progressData) => {
            // 上传进度
            this.percentage = progressData.percent * 100
            if (progressData.percent === 1) {
              //   setTimeout(() => {
              this.loading = false
              //   }, 1000)
            }
            console.log(JSON.stringify(progressData))
          }
        },
        (err, data) => {
          // 上传成功的回调  err:代表错误，没有错误就代表成功  data：上传成功的接口返回值
          console.log(err || data)
          this.$emit('input', 'http://' + data.Location)
          //   this.imageUrl = 'http://' + data.Location
        }
      )
    },
    // 删除
    del() {
      this.$emit('input', '')
    }
  }
}
</script>
<style lang="scss" scoped>
.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}
.avatar-uploader .el-upload:hover {
  border-color: #409eff;
}
.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  line-height: 178px;
  text-align: center;
}
.avatar {
  width: 178px;
  height: 178px;
  display: block;
}
.uploadImg {
  position: relative;
  width: 178px;
  &:hover {
    .del {
      display: block;
    }
  }
  .del {
    position: absolute;
    top: 10px;
    right: 10px;
    cursor: pointer;
    display: none;
  }
  .fade-enter-active,
  .fade-leave-active {
    transition: all 0.5s;
  }
  .fade-enter {
    opacity: 0;
    // transform: translateY(-100px);
  }
  .fade-leave-to {
    opacity: 0;
    // transform: translateY(100px);
  }
}
</style>
```

`index.vue`：

```vue
<template>
  <div>
    <h3>上传v-model显示上传地址：{{ imgUrl }}</h3>
    <UploadImg v-model="imgUrl" />
    <el-upload class="avatar-uploader" action="#" :show-file-list="false" :on-success="handleAvatarSuccess" :before-upload="beforeAvatarUpload" :http-request="httpRequest">
      <img v-if="imageUrl" :src="imageUrl" class="avatar" />
      <i v-else class="el-icon-plus avatar-uploader-icon" />
    </el-upload>
  </div>
</template>
<script>
import COS from 'cos-js-sdk-v5'
const cos = new COS({
  SecretId: 'AKIDWquiGXXGNIyOZU9YicGfohNnxsXw5zd1',
  SecretKey: 'A4i6F8mHbfU3MPEn69wUnqdBUXLvFJ7f'
})
export default {
  data() {
    return {
      imgUrl: '',
      imageUrl: ''
    }
  },
  methods: {
    // 文件上传成功回调
    handleAvatarSuccess(res, file) {
      console.log(res, file)
    },
    // 上传之前回调
    beforeAvatarUpload(file) {
      const isPng = file.type === 'image/png' || file.type === 'image/jpeg'
      const isLF2M = file.size <= 1024 * 1024 * 2
      if (!isPng) {
        this.$message.error('请上传图片文件')
        return false
      }
      if (!isLF2M) {
        this.$message.error('文件不得超过 2m')
        return false
      }
      return true
    },
    //自定义上传配置回调
    httpRequest(res) {
      // res: 封装的文件对象
      console.log(res)
      cos.putObject(
        {
          Bucket: 'hr-1305184603' /* 必须：存储桶 */,
          Region: 'ap-guangzhou' /* 存储桶所在地域，必须字段 */,
          Key: res.file.uid + '' /* 必须，要求是字符串 */,
          StorageClass: 'STANDARD', // 固定，不用修改
          Body: res.file, // 上传文件对象
          onProgress: progressData => {
            // 上传进度
            console.log(progressData)
          }
        },
        (err, data) => {
          // 上传成功的回调  err:代表错误，没有错误就代表成功  data：上传成功的接口返回值
          console.log(err || data)
          this.imageUrl = 'http://' + data.Location
        }
      )
    }
  }
}
</script>
<style>
.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}
.avatar-uploader .el-upload:hover {
  border-color: #409eff;
}
.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  line-height: 178px;
  text-align: center;
}
.avatar {
  width: 178px;
  height: 178px;
  display: block;
}
</style>
```

# 生成二维码

二维码内部装载的是 Web 网址链接的跳转，常见的库有 `vue-qr`、`QRCode`。

## QRCode

`QRCode.js` 是一个用于生成二维码的 JavaScript 库。主要是通过获取 DOM 的标签,再通过 HTML5 Canvas 绘制而成,不依赖任何库。

语法：

```vue
<template>
	<canvas ref="qrcode"></canvas>
</template>

<script>
import qrCode from 'QRCode'
export default {
    mounted(){
        qrCode.toCanvas(this.$refs.qrcode,'http://www.baidu.com',{
            width: 128,
            height: 128
        })
    }
}
</script>
```

### 纠错等级

二维码容错率即是指二维码图标被遮挡多少后，仍可以被扫描出来的能力。容错率越高，则二维码图片能被遮挡的部分越多。

容错的原理是二维码在编码过程中进行了冗余，就像是123被编码成123123，这样只要扫描到一部分二维码图片，二维码内容还是可以被全部读到。

大多数情况下，强烈建议采用30%的容错率（对目前主流手机，在绝大多数扫描场景下，容错率越高，越容易被快速扫描!!!）

```javascript
correctLevel : QRErrorCorrectLevel.L, （7%）
correctLevel : QRErrorCorrectLevel.M, （15%）
correctLevel : QRErrorCorrectLevel.Q, （25%）
correctLevel : QRErrorCorrectLevel.H, （30%）
```

# 打印插件

浏览器本身自带打印页面功能，但是要自定义局部打印区域的话却是非常麻烦，而通过 `vue-print-nb` 就会变得很简单。

## vue-print-nb

### 使用

- 下载、引入

```java
npm install --save vue-print-nb
```

`main.js`：

```javascript
import print from 'vue-print-nb'

Vue.use(print)
```

> 语法：
>
> ​	给要打印的 dom 最外层父元素添加一个 id，再为触发打印行为的 button 定义 `v-print` 指令，并传入 `"{id: 'xxx'}"` 参数指向被打印的节点。

```vue
<template>
	<div>
        <div id="qrcode">
        	<canvas ref="qrcode"></canvas>    
    	</div>
        <button v-print="{id: 'qrcode'}">打印</button>
    </div>
</template>
```

# RBAC  权限设计

在以前，传统的公司权限设置是一个员工对应多个权限点，这个设计带来的是具备很大的灵活性可随意调动一个员工的任何权限，但是严重的弊端是不好管理、工作量极其庞大，所以便出现了 RBAC 权限设计概念。

RBAC ：主要是**将用户进行分类，按照用户分类的不同对应不同的权限，将这些用户具备的统一基础权限点抽象封装成角色，一个用户可以分配一个或多个角色，一个角色可以包含一个或多个不同的权限点，以此来方便用户的权限分配**。

在中后台系统管理中，权限管理功能是非常重要的一环，它决定着公司内部人员在使用该系统时根据不同的职位保证不同安全等级与权限的数据安全。

权限管理主要涉及到页面与页面按钮的权限校验，例如管理员、领导、普通职工所对应展示的页面是不同的，所持有的功能不同，按钮的权限也是不同的，有些角色具备增删改查，但有些角色只有查询功能等等，这些都是属于权限管理的内容。

## 关系定义

一般权限管理都涉及到角色表、权限功能表、菜单表至少三个，它们之间的关联为：

- 权限菜单表：与权限功能表定义具体的页面与按钮权限、与角色表关联定义角色所分配的菜单权限
- 角色表：与权限表关联，定义某些角色所具备的权限功能
- 用户表：与角色表关联，一个用户可以是一个或多个角色

> 权限-角色-用户 关系的定义：角色可以访问不同菜单展示页面/操作按钮，不同菜单页面、按钮具备不同权限。

![](media/权限管理表设计.png)

## 权限菜单管理

- `权限菜单表`：定义角色权限可访问的页面、按钮。

假设一个接口返回了以下权限菜单数据：

```json
/**
 字段描述：
 	id: 权限菜单 id
 	menuName: 菜单名称
 	icon: 菜单图标
 	sort: 菜单排序
 	link: 链接地址
 	show: [ true|false ] 是否可见
 	pid: 上级菜单权限
*/

```

为了方便在权限管理页面中展示，需要将其转换为树形结构：

```javascript
changeData(arr,pid){
	return arr.filter(item => {
		if(item.pid == pid) {
			item.children = this.changeData(arr,item.id)
			return true
		}
	})
}
```

## 角色管理

```javascript
/**
 字段描述：
 	r_id: 角色 id
 	roleName: 角色名称
 	description: 角色描述
 	holdPowers: [] 具备权限   ---> 存储权限菜单 id
 	createTime: 创建时间
*/

```

## 用户管理

```javascript
/**
 字段描述：
 	u_id: 用户id
 	userName: 用户名称
 	password: 密码
 	role_id: 角色 id
 	powers: 具备的各种权限
 		{
 			api: 接口权限列表
 			menus: 菜单页面权限列表
 			points: 权限点
 		}
 	createTime: 创建时间
*/

```

## 动态路由管理

在权限系统中，不同的角色具备不同权限页面的访问，对应的功能也不同。

而实现此功能的关键核心在于 **route 路由**：

将路由分为2部分：

- **`静态路由`：不需要权限的默认页面，任何用户都可以访问。例如：登录、首页、注册、404 等等...**
  - 一般存储于获取到的用户信息中，解析之后再对路由表进行控制
- **`动态路由`：需要权限的页面，不同的权限点具备对应路由页面的访问控制，来实现不同角色访问指定的页面。**

### 路由控制

事先制定好静态路由与动态路由：

静态路由 statusRoutes：

```javascript
export const staticRoutes = [
  {
    path: '/dashboard',
    name: 'Layout',
    component: () => import(/* webpackChunkName: "layout" */ '@/layout/index.vue'),
    children: [
      {
        path: '',
        name: 'Dashboard',
        component: () => import(/* webpackChunkName: "dashboard" */ '@/views/dashboard/index.vue'),
        meta: { title: '首页' }
      }
    ]
  },

  {
    path: '/login',
    name: 'Login',
    component: () => import(/* webpackChunkName: "login" */ '@/views/login'),
    meta: {
      title: '登录'
    }
  },
  {
    path: '/register',
    name: 'Register',
    component: () => import(/* webpackChunkName: "register" */ '@/views/register'),
    meta: { title: '注册' }
  },
  {
    path: '/404',
    name: '404',
    component: () => import(/* webpackChunkName: "404" */ '@/views/404'),
    meta: { title: 'Not Found' }
  }
]

const router = new VueRouter({
  base: '',
  mode: 'hash',
  routes: staticRoutes,
  scrollBehavior: () => {
    window.scrollTo({ y: 0 })
  }
})
```

动态路由 syncRoutes：

```javascript
export const syncRoutes = [
  {
    path: '/menus',
    // 组件是匹配到就会展示渲染到页面上，所以先渲染父组件，然后渲染子组件，子组件千万别定义 path ，否则会被重定向
    component: () => import(/* webpackChunkName: "layout" */ '@/layout/index.vue'),
    meta: {
      title: '菜单管理',
      power: 'role:system:menus'
    },
    children: [
      {
        path: '',
        name: 'Menu',
        component: () => import(/* webpackChunkName: "menu" */ '@/views/menu/index.vue')
      }
    ]
  },
  {
    path: '/roles',
    component: () => import(/* webpackChunkName: "layout" */ '@/layout/index.vue'),
    meta: {
      title: '角色管理',
      power: 'role:system:role'
    },
    children: [
      {
        path: '',
        name: 'Role',
        component: () => import(/* webpackChunkName: "role" */ '@/views/role/index.vue')
      }
    ]
  },
  {
    path: '/users',
    component: () => import(/* webpackChunkName: "layout" */ '@/layout/index.vue'),
    meta: {
      title: '用户管理',
      power: 'role:system:user'
    },
    children: [
      {
        path: '',
        name: 'User',
        component: () => import(/* webpackChunkName: "user" */ '@/views/user/index.vue')
      }
    ]
  },
  {
    path: '/setting',
    component: () => import(/* webpackChunkName: "layout" */ '@/layout/index.vue'),
    meta: {
      title: '网站设置',
      power: 'role:inter:setting'
    },
    children: [
      {
        path: '',
        name: 'Setting',
        component: () => import(/* webpackChunkName: "setting" */ '@/views/setting/index.vue')
      }
    ]
  }
]
```

#### 权限点-页面互联

能否实现权限与页面之间的互联，关键在于这行代码：

```javascript
meta: { title: '用户管理', power: 'role:system:user' }
```

权限表的字段数据如下：

```javascript
{
    icon: 'el-icon-user',
	identify: 'role:system:user',
	link: '/users',
	m_id: 2,
	menuName: '用户管理',
	parentId: null,
	path: '/users',
	show: true,
	sort: 4,
	type: 2
}
```

其中**权限表的 `indentify` 字段代表这个菜单项的权限点，对应 `router.js` 路由表中每个路由项的 `meta.power` 字段，两者匹配则代表是只有此具备此权限的角色才可以访问该路由页面**。以此实现权限点-页面互联。

#### 动态路由添加

1、为了节省代码与业务量，**一般在后台为用户分配角色的时候就会对应给用户指定的权限点和其他的接口权限列表等**。

> 即**获取用户信息之后，根据用户信息内的 `User > power.menus` 字段来判断该用户具备哪些权限点，可以访问哪些路由页面**。并将其存储在 Vuex 中，最后进行动态路由的添加。

```javascript
// 根据 role_id 找出对应菜单权限的权限点 identify 作为动态路由的标识存储到用户信息中。
let role = this.RoleList.filter((r) => r.roleName == this.checkedRole)[0]
this.userForm.role_id = role.r_id
this.userForm.powers = role.holdPowers

/**
userForm: {
 {
   "u_id" : 1,
   "userName" : "12",
   "password" : "1",
   "role_id" : 4,
   "powers" : [
   		{
   			api: [1,4,6], // 接口权限列表
   			menus: [1,2,3,5,6], // 菜单权限列表
   			pointe: [1,2,3,4,6] // 权限点列表
   		}
   ]
}   
}
*/
```

2、用户登录时，根据获取到的用户信息进行过滤

`permission.js`：

```javascript
const whitePages = ['/login', '/register', '/404', '/main/dashboard']

router.beforeEach(async (to, form, next) => {
  nProgress.start()
  if (to.meta.title) {
    document.title = `${to.meta.title}-权限管理系统`
  }
  let token = window.sessionStorage.getItem('token')
  if (token) {
    let menus = JSON.parse(window.sessionStorage.getItem('menus'))
    if (menus) {
      next()
    } else {
      await store.dispatch('user/getUserMenu') // 获取用户信息，进行动态路由添加
      next(to.fullPath) // action 是异步调用，所以 next() 会继续执行下去
      // 重新走一遍 /dashboard，而非 next() 直接执行下去，这样会转到上面的判断
    }
  } else {
    if (whitePages.includes(to.path.toLowerCase())) {
      next()
    } else {
      next(`/login?redirect=${to.fullPath}`)
    }
  }
})
```

`store/user.js`：

```javascript
import { login } from '@/api/user'
import { syncRoutes, default as router } from '@/router'

const state = {
  info: {},
  token: ''
}

const mutations = {
  SET_USERINFO(state, info) {
    window.sessionStorage.setItem('user', JSON.stringify(info))
    state.info = info
  },
  SET_TOKEN(state, token) {
    window.sessionStorage.setItem('token', token)
  }
}

const actions = {
  login(state, form) {
    return new Promise((resolve, reject) => {
      login(form)
        .then((res) => {
          state.commit('SET_USERINFO', res.data.user)
          state.commit('SET_TOKEN', res.data.token)
          resolve(res)
        })
        .catch(() => {
          reject()
        })
    })
  },
  getUserMenu(state) {
      //...
  }
}

export default {
  namespaced: true,
  state,
  actions,
  mutations
}
```

##### 重点代码解析

> **这里是重点！！！**

3、根据用户信息自带的 `power` 字段进行动态路由匹配，最后添加：

```javascript
getUserMenu(state) {
    let points = []
    // 挑出该用户的 identify 字段用以匹配路由
    state.state.info.powers.forEach((p) => {
      points.push(p.identify)
    })
    // 动态路由过滤：通过用户所具备的权限点匹配出对应的路由数组
    const myRoutes = syncRoutes.filter((item) => {
      return points.includes(item.meta.power)
    })
    window.sessionStorage.setItem('menus', JSON.stringify([...staticRoutes, ...myRoutes])) // 用作判断是否生成了用户的指定路由
    // addRoute  以先进先出的队列形式，动态推入一个路由到路由表中
    /**
     * 注意点：
     * 1、addRoute() 添加的动态路由并不会立即生效，需要再走一遍 beforeEach 导航守卫，将路由表重置一次，才会生效。所以在 beforeEach() 中需要 next(to.fullPath) ，将其重新走一遍，刷新一次路由表。
     *
     */
    myRoutes.forEach((route) => {
      router.addRoute(route)
    })
    /**
     * 需要注意，由于路由表是队列形式，由前到后进行匹配，动态添加的路由在队列末尾，当 404 在动态路由前时，会优先被 * 通配符捕捉到并转到 404，所以需将404手动添加到路由队列末尾。
     */
    router.addRoute({ path: '*', redirect: '/404' })
  }
```

### 菜单控制

动态路由配置好之后，就可以对页面的左侧菜单栏进行显示/隐藏的控制渲染。

#### 实现思路

1、由于左侧菜单栏是根据用户所具备的路由权限而动态生成的，所以需要将菜单项与路由表数据进行同步一致，当用户登录获取到权限点并生成动态路由时，也要相对应的同步菜单表。这里使用 Vuex 来统一管理 `routes` 菜单项。



> 这里主要记录在工作中遇到的问题以及相关的解决方案~
# 下载文件相关场景
## 本地同源下载

### 链接下载

> 场景：同源下载文件。
>
> 解决：只需要一个 `<a>` 、`<iframe>` 标签即可。
>
> > 之所以要 `<iframe>` 标签是因为 `<a>` 标签会进行跳转，所以需要在当前页面创建一个空的、隐藏的 `<iframe>` 标签，让 <a> 标签的 target 指向它，让用户无感的在内部进行下载。

```javascript
downloadFile(obj, name, suffix) {
   const url = window.URL.createObjectURL(new Blob([obj]))
   const iframe = document.createElement('iframe')
   iframe.name = 'iframe'
   iframe.style = 'display: none'
   document.body.appendChild(iframe)

   const link = document.createElement('a')
   link.style.display = 'none'
   link.href = url
   link.target = 'iframe' // --不刷新、跳转页面
   const fileName = parseTime(new Date()) + '-' + name + '.' + suffix
   link.setAttribute('download', fileName)

   document.body.appendChild(link)
   link.click()
   link.dispatchEvent(new MouseEvent("click"));
   window.URL.revokeObjectURL(url)

   document.body.removeChild(link)
},
```

### 文件流下载

场景：由后台来返回文件流，需要前台用 `ajax` 进行异步请求并处理

pdf：

```javascript
const downloads = () => {
   const url = pdf.url
   const filename = pdf.title
   const x = new XMLHttpRequest()
   x.open('GET', url, true)
   x.responseType = 'blob'
   x.onload = () => {
     // 会创建一个 DOMString，其中包含一个表示参数中给出的对象的URL。这个 URL 的生命周期和创建它的窗口中的 document 绑定。这个新的URL 对象表示指定的 File 对象或 Blob 对象。
     const url = window.URL.createObjectURL(x.response)
     const a = document.createElement('a')
     a.href = url
     a.download = filename
     a.click()
     a.dispatchEvent(new MouseEvent("click")); // 这里会触发两次 click，主要应对 IE
     window.URL.revokeObjectURL(url);
   }
   x.send()
}
```

图片：

```javascript
let url = "后端返回文件流的地址"
fetch(url,{method: 'get',headers:{'Content-Type': 'image/jpeg'}}).then(
    res=>res.blob().then(blob=>{
        var reader = new FileReader();
        reader.readAsDataURL(blob);   // 转换为base64，可以直接放入a标签href
        reader.onload = function (e) {
            var down = document.createElement('a');   // 转换完成，创建一个a标签用于下载
            down.download = name;
            down.href = String(e.target.result);
            // document.appendChild(down)
            down.click();
            down.dispatchEvent(new MouseEvent("click"));
            down.remove();
        }
    })
)
```

## 跨域下载文件

场景：后台返回一个不同服务器的文件链接（不限于包括图片、pdf文件），需要前端去下载到本地。这里引发了跨域问题。

解决方案：这个由前端去解决并不是很好，最好是可以让后台先下载好将 blob 数据流返回给前端去处理。

- 1、如果是固定的一个域名，建立一层 `nginx` 代理，前端访问代理服务器来绕过跨域问题
- 2、最好的方案：**由后台去下载好文件，然后返回文件流给前端去处理（跨域 => 同源）**。

处理代码如下：

#### 图片文件处理

```javascript
download(href, name) {
  let eleLink = document.createElement('a')
  eleLink.download = name
  eleLink.href = href
  eleLink.click()
  eleLink.remove()
},
downloadByBlob(url, name) {
  let image = new Image()
  image.setAttribute('crossOrigin', 'anonymous')
  image.src = url
  image.onload = () => {
    let canvas = document.createElement('canvas')
    canvas.width = image.width
    canvas.height = image.height
    let ctx = canvas.getContext('2d')
    ctx.drawImage(image, 0, 0, image.width, image.height)
    canvas.toBlob(blob => {
      let url = URL.createObjectURL(blob)
      this.download(url, name)
      // 用完释放URL对象
          URL.revokeObjectURL(url)
    })
  }
},
```

# 树形数据处理

## 递归算法处理

### 队列 => 树形

> 支持无限极子分类

```javascript
// array: 总数据，parentId：与后端事先约定好，表示一级目录
function transfer(array, parentId = null) {
  if (!array instanceof Array) {
    return []
  }
  let result = []
  /**
   * ||> 扁平化数组 => 树形数据
   * 1、每次执行都建立一个空数组，代表是某一级目录，传入数组的第一条数据，判断其 parentId 是否为 0 或为 空，如果是代表是一级目录。接着判断一目录是否有 children。
   * 将目录的 m_id 作为 parentId 的实参传入，接着循环整个 array数组，来找出它的子节点，以此类推、for 循环完毕返回对应的 result
   */
  for (let i = 0; i < array.length; i++) {
    let c = array[i]
    if (c.parentId === parentId) {
      result.push(c)
      let children = this.transfer(array, c.m_id)
      if (children.length) {
        c['children'] = children
      }
    }
  }
  return result
},
// 转换数据结构
function normalizer(node) {
  return {
    id: node.m_id,
    label: node.menuName,
    children: node.children
 }
}
```

### 移除子节点

> 如果前端树中有删除功能，当删除父节点时，父节点下的所有子节点也需要被删除，这种操作可以使用递归算法来解决

```javascript
// 递归遍历查找要删除的id result -> []
function getDelateIds(list, id) {
  list.forEach((item, index) => {
    let rowId = item["id"]
    if(rowId === id) {
      // 将目标id存放到结果集数组中
      deleteIds.push(id);
      // 遍历所有子节点
      const children = item.children;
      if(!!children) {
        children.forEach(sonItem => {
          this.getDelateIds(children, sonItem.id);
        })
      }
    }else {
      const children = item.children;
      if(!!children) {
        this.getDelateIds(children, item.id)
      }
    }
  })
  return deleteIds;
}
// list: 树形数据； id：要删除的节点id
getDeleteIds(list, id)
```

# 动态表单

根据 `element-ui` 的组件分析编写一个动态生成的表单。主要实现有 `Form、FormItem、Input、Radio`

## Form 组件

> 实现原理：`element-ui` 的 `Form` 表单组件结构相对较为简单，基本上只接收一个 `<slot/>` 还有 `model` 与 `rules` 数据即可。同时通过 `provide` 方法向子组件注入 `Form` 组件实例进行通信交互。
>
> - model：一个数据模型，传入给 `FormItem` 子组件接收并定义对应的回显与规则
>
> - rules：数据模型对应的规则，主要由 `async-validator` 第三方库的语法来定义校验
> - labelWidth：表示 `FormItem` 的 `label` 标签的统一 width 宽度大小

```vue
<template>
  <div class="a-form">
    <slot />
  </div>
</template>

<script>
export default {
  name: 'AsyncForm',
  props: {
    // 数据模型
    model: {
      type: Object,
      require: true
    },
    // 字段校验规则
    rules: {
      type: Object
    },
    labelWidth: {
      type: String,
      default: ''
    }
  },
  // 给所有下级注入 form 变量
  provide() {
    return {
      form: this
    }
  },
  data() {
    return {
      formItems: []
    }
  },
  created() {
    // 将 form-item 组件缓存起来用以调用它的方法
    this.$on('itemAdd', (item) => {
      this.formItems.push(item)
    })
  },
  methods: {
    /** *
     * @params [Function] callback 外部传入的回调函数
     * this.$refs[form].validator(callback) 外部调用原型
     */
    validate(callback) {
      // 统一校验方法: 遍历 formItems 子组件并手动调用它们的 validate 方法来进行校验，再由 Promise.all() 来统一接收校验结果。
      const tasks = this.formItems.map((item) => item.validate(item.v))
      let ret = true
      Promise.all(tasks).then((results) => {
        // Promise.all() 会返回多个 resolve/reject 结果，当一个结果为 false 时，代表有 form-item 的 input 输入错误，统一校验不通过，由 callback 接收并返回给外部处理
        results.forEach((valid) => {
          if (!valid) {
            ret = false
          }
        })
        callback(ret)
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.a-form {
  position: relative;
}
</style>
```

## FormItem 组件

> 实现原理：定义一个 `<slot/>` 接收 `Input、Radio` 等表单控件的渲染，同时定义 `validate` 事件接收来自 input 等子组件的 value 值校验回调。
>
> - prop：接收来自 `Form` 父组件的 `model` 数据模型，表示该 `FormItem` 组件对这个 `prop` 数据的相关操作定义
> - label：表示字段名称
> - labelWidth：表示`label` 字段的 `width` 属性，可用于覆盖 `Form` 组件定义的 `labelWidth` 

```vue
<template>
  <div :class="{ 'a-form-item': true, 'is-required': isRequired, 'is-error': isError }">
    <label :for="prop" class="a-form-item__label" v-if="label" :style="{ width: formLabelWidth !== '' ? formLabelWidth : labelWidth }">{{ label }}</label>
    <div class="a-form-item_content">
      <slot />
      <div class="a-form-item_error" v-if="status === 'error'" :class="{ show: isError, hide: !isError }">{{ message }}</div>
    </div>
  </div>
</template>

<script>
// # 文档：https://github.com/yiminghe/async-validator
import Schema from 'async-validator'
export default {
  name: 'AsyncFormItem',
  props: {
    // 字段
    prop: {
      type: String,
      default: ''
    },
    label: {
      type: String,
      default: ''
    },
    labelWidth: {
      type: String,
      default: ''
    }
  },
  provide() {
    return {
      formItem: this
    }
  },
  inject: ['form'], // 穿透接收 form 祖组件的值
  // 生命周期的调用规则：子组件优先、其次父组件
  data() {
    return {
      status: 'error', // 校验状态
      message: '', // 错误提示
      v: '', // input 子组件传上来的值
      formLabelWidth: this.form.labelWidth,
      isRequired: this.form.rules[this.prop][0]?.required, // 是否必填
      isError: false // 是否校验通过
    }
  },
  created() {
    // 接收 input 传入的值并通过 async-validator 库生成自定义校验规则
    this.$on('validate', this.validate)
  },
  mounted() {
    // 当 form-item 组件构建完成后，释放给 form 父组件，让父组件可以调用 form-item 的 validate 方法并统一处理校验结果返回值
    if (this.prop) {
      this.$parent?.$emit('itemAdd', this)
    }
  },
  watch: {
    // 每次外部动态生成表单，对 rules 更新时，再手动进行一次更新
    'this.form.rules': {
      deep: true,
      handler(newVal) {
        this.form.rules = newVal
      }
    }
  },
  methods: {
    // 根据传入的 value 字段创建规则
    validate(value) {
      // 将规则校验结果返回给 form 父组件的 validate 方法通过 Promise.all() 进行统一处理以在外部提示用户
      return new Promise((resolve) => {
        // 根据form-item 传入的 prop 字段找出 form 表单中对应的 rules 并以字段名动态构建校验规则
        //
        const descriptor = {
          [this.prop]: this.form?.rules[this?.prop]
        }
        this.v = value
        const validator = new Schema(descriptor)
        // 启用 n 字段的校验规则
        validator.validate({ [this?.prop]: this.v }, (errors) => {
          if (errors) {
            this.isError = true
            // 校验不通过
            this.status = 'error'
            this.message = errors[0]?.message
            resolve(false)
          } else {
            this.isError = false
            this.status = 'success'
            this.message = ''
            resolve(true)
          }
        })
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.a-form-item {
  margin-bottom: 18px;
  &::before,
  &::after {
    display: table;
    content: '';
    clear: both;
  }

  &.is-required .a-form-item__label::before {
    opacity: 1;
  }

  .a-form-item__label {
    line-height: 32px;
    text-align: right;
    vertical-align: middle;
    float: left;
    font-size: 14px;
    font-weight: 500;
    padding: 0 12px 0 0;
    -webkit-box-sizing: border-box;
    box-sizing: border-box;
    color: #606266;
    &::before {
      content: '*';
      color: #f56c6c;
      margin-right: 4px;
      opacity: 0;
    }
  }
  .a-form-item_content {
    width: 70%;
    line-height: 32px;
    position: relative;
    font-size: 14px;
    display: inline-block;
    vertical-align: top;
    &::before,
    &::after {
      display: table;
      content: '';
      clear: both;
    }
  }
}

.a-form-item_error {
  color: #f56c6c;
  font-size: 12px;
  line-height: 1;
  padding-top: 2px;
  position: absolute;
  top: 100%;
  left: 0;
}

.a-form-item.is-error {
  .a-form-item_error {
    color: #f56c6c;
    font-size: 12px;
    line-height: 1;
    position: absolute;
    top: 100%;
    left: 0;
    padding-top: 2px;
    opacity: 0;

    &.show {
      animation: showTip 0.5s 0s ease forwards;
    }

    &.hide {
      animation: hideTip 0.5s 0s ease forwards;
    }
  }
}

@keyframes showTip {
  0% {
    opacity: 0;
    transform: rotateX(90deg);
    transform-origin: top;
  }

  100% {
    opacity: 1;
    transform: rotateX(0);
    transform-origin: top;
  }
}

@keyframes hideTip {
  0% {
    transform: rotateX(0);
    transform-origin: top;
  }

  100% {
    opacity: 0;
    transform: rotateX(90deg);
    transform-origin: top;
  }
}
</style>
```

## Input 组件

> 实现原理：
>
> - type：input 的 type 类型
> - placeholder：input 的 placeholder 值
> - value：外部定义的 `v-model` 双向绑定值，通过 `value` 接收，由 `this.$emit('input',xx)` 对外返回，实现双向数据绑定，并调用父组件的 `validate` 事件传值进行校验

```vue
<template>
  <!-- @mouseenter="isMouseEnter = true" @mouseleave="isMouseEnter = false" -->
  <div class="a-input">
    <input class="a-input_inner" :type="type" :placeholder="placeholder" :value="inputVal" @blur="changeInput" autocomplete="off" style="width: 83%" />
    <!-- <i class="el-icon-circle-close close-icon" v-if="clearable" :class="{ show: isMouseEnter }"></i> -->
    <slot name="button"></slot>
  </div>
</template>

<script>
export default {
  name: 'AsyncInput',
  props: {
    type: {
      type: String,
      default: 'text'
    },
    placeholder: {
      type: String,
      default: ''
    },
    // clearable: {
    //   type: Boolean,
    //   default: false
    // },
    value: {
      // 接收 v-model 传给 input 的值 ，再通过 $emit('input') 向事件传递 value 值
      type: String | Number
    }
  },
  inject: ['card', 'form', 'formItem'],
  data() {
    return {
      inputVal: this.value
      // isMouseEnter: false
    }
  },
  created() {
    if (this.card.behavior == 'update') {
      this.formItem.validate(this.value)
    }
  },
  methods: {
    changeInput(e) {
      this.inputVal = e.target?.value
      // 实现双向数据绑定 value -> input 事件
      this.$emit('input', this.inputVal)

      // 通知父组件更新外部值，同时进行 validate 校验
      this.$parent?.$emit('validate', this.inputVal)
    }
    // clearInput() {
    //   this.isMouseEnter = false
    //   // this.inputVal = ''
    // }
  }
}
</script>

<style>
.a-form-item.is-error .a-input_inner,
.a-form-item.is-error .a-input_inner:focus {
  border-color: #f56c6c;
  transition: all 0.5s ease;
}
</style>

<style lang="scss" scoped>
.a-input {
  position: relative;
  font-size: 13px;
  display: inline-block;
  width: 100%;
  &::-webkit-scrollbar {
    z-index: 11;
    width: 6px;
  }
  &::-webkit-scrollbar-corner {
    background: #fff;
  }
  &::-webkit-scrollbar-thumb {
    border-radius: 5px;
    width: 6px;
    background: #b4bccc;
  }
  &::-webkit-scrollbar-track {
    background: #fff;
  }
  &::-webkit-scrollbar-track-piece {
    background: #fff;
    width: 6px;
  }
}

input[type='number'] {
  -moz-appearance: textfield;
}

.a-input--small .a-input_inner {
  height: 32px;
  line-height: 32px;
}

.a-input--suffix .a-input_inner {
  padding-right: 30px;
}

.a-input_inner {
  -webkit-appearance: none;
  background-color: #fff;
  background-image: none;
  border-radius: 4px;
  border: 1px solid #dcdfe6;
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
  color: #606266;
  display: inline-block;
  font-size: inherit;
  height: 32px;
  line-height: 32px;
  outline: 0;
  padding: 0 15px;
  -webkit-transition: border-color 0.2s cubic-bezier(0.645, 0.045, 0.355, 1);
  transition: border-color 0.2s cubic-bezier(0.645, 0.045, 0.355, 1);
  width: 100%;
}

button,
input {
  overflow: visible;
  font-family: sans-serif;
  font-size: 100%;
  line-height: 1.15;
  margin: 0;
}

.close-icon {
  height: 100%;
  position: absolute;
  right: 7px;
  top: 75%;
  transform: translateY(-50%);
  font-size: 15px;
  color: #999;
  cursor: pointer;
  opacity: 0;
  &:hover {
    opacity: 1;
    color: #666;
  }
  &.show {
    opacity: 1;
    transition: all 0.5s ease-in;
  }
}
</style>
```

## Radio 组件

### RadioGroup 父组件

> 实现原理：一个 `<slot/>` 接收 Radio 组件，定义 `value` 值 接收来自 Radio 组件的值，同时向外部的 `v-model` 传入。同时调用 `validate` 方法进行校验。

```vue
<template>
  <div role="radiogroup" class="a-radio-group">
    <slot></slot>
  </div>
</template>

<script>
export default {
  name: 'AsyncRadioGroup',
  props: {
    value: String
  },
  data() {
    return {
      v: ''
    }
  },
  inject: ['form', 'formItem'],
  created() {
    this.$on('changeRadio', (v) => {
      this.$emit('input', v)
    })

    this.$on('clearChecked', (radio) => {
      this.$children?.forEach((child) => {
        child.checked = false
      })
      radio.checked = true
    })

    this.$on('validate', this.formItem?.validate)
  },
  mounted() {
    this.$children?.forEach((child) => {
      if (child.label === this.value) {
        child.checked = true
      }
    })
  }
}
</script>

<style lang="scss" scoped>
.a-radio-group {
  display: inline-block;
  line-height: 1;
  vertical-align: middle;
  font-size: 0;
}
</style>
```

### Radio 子组件

> 实现原理：定义相关 `class` 样式，接收 `label`  prop 为 input:radio 的参数值，当切换 radio 值时调用相关的 `validate` 和 传值回调。

```vue
<template>
  <label role="radio" :tabindex="0" :class="{ 'a-radio': true, checked: checked }">
    <span class="a-radio__input">
      <span class="a-radio__inner"></span>
      <input type="radio" aria-hidden="true" :tabindex="-1" autocomplete="off" class="a-radio__original" :value="label" @click.stop="changeSelect" />
    </span>
    <span class="a-radio__label">
      <slot></slot>
    </span>
  </label>
</template>

<script>
export default {
  name: 'AsyncRadio',
  props: {
    label: {
      value: String
    }
  },
  data() {
    return {
      checked: false
    }
  },
  methods: {
    changeSelect() {
      this.$parent.$emit('clearChecked', this)
      this.$parent.$emit('changeRadio', this.label)
      this.$parent.$emit('validate', this.label)
    }
  }
}
</script>

<style lang="scss" scoped>
$color: #409eff;
.a-radio {
  color: #606266;
  font-weight: 500;
  cursor: pointer;
  margin-right: 30px;
  &.checked {
    .a-radio__label {
      color: $color;
    }
    .a-radio__inner {
      border: 1px solid $color;
      &::after {
        transform: translate(-45%, -55%) scale(2);
        background: $color;
      }
    }
  }
}

.a-radio,
.a-radio__inner,
.a-radio__input {
  position: relative;
  display: inline-block;
}

.a-radio,
.a-radio__input {
  line-height: 1;
  white-space: nowrap;
  outline: 0;
}

.a-radio,
.a-radio--medium.is-bordered .a-radio__label {
  font-size: 14px;
}

.a-radio__label {
  font-size: 14px;
  padding-left: 10px;
}

.a-radio__inner {
  border: 1px solid #dcdfe6;
  border-radius: 100%;
  width: 14px;
  height: 14px;
  background-color: #fff;
  cursor: pointer;
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
  &:hover {
    border: 1px solid $color;
  }
}

.a-radio__original {
  opacity: 0;
  outline: 0;
  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  margin: 0;
}

.a-radio__inner::after {
  width: 4px;
  height: 4px;
  border-radius: 100%;
  background-color: #fff;
  content: '';
  position: absolute;
  left: 50%;
  top: 50%;
  -webkit-transform: translate(-50%, -50%) scale(0);
  transform: translate(-50%, -50%) scale(0);
  -webkit-transition: -webkit-transform 0.15s ease-in;
  transition: -webkit-transform 0.15s ease-in;
  transition: transform 0.15s ease-in;
  transition: transform 0.15s eased-in, -webkit-transform 0.15s ease-in;
  transition: transform 0.15s ease-in, -webkit-transform 0.15s ease-in;
}
</style>
```

## List 组件

> 实现思路：主要就是多个 Input 组件以单数组的形式呈现。关键在于 `async-validator` 对于 array 数组的规则校验。
>
> 

```vue
<template>
  <div class="input-list">
    <div class="input-list-item">
      <async-input class="list-input" type="text" v-model="list[index]" :placeholder="`请输入`" v-for="(item, index) in list" :key="item + index">
        <template slot="button" v-if="index !== 0">
          <el-button class="btn" @click="remove(index)" size="small">
            <i class="el-icon-minus"></i>
          </el-button>
        </template>
        <template slot="button" v-else>
          <el-button class="btn" size="small" style="cursor: default">
            <i class="el-icon-minus" style="color: transparent"></i>
          </el-button>
        </template>
      </async-input>
    </div>
    <el-button class="btn" style="margin-left: 0" type="default" @click="add" size="small">
      <i class="el-icon-plus"></i>
    </el-button>
  </div>
</template>

<script>
import AsyncInput from '../AsyncInput'
import { warning } from '@/utils/tip'
export default {
  name: 'AsyncList',
  components: {
    'async-input': AsyncInput
  },
  props: {
    options: {
      type: Array
    },
    prop: {
      type: String
    }
  },
  data() {
    return {
      list: this.options
    }
  },
  watch: {
    list(newVal) {
      this.list = newVal
      this.formItem.validate(this.list)
    }
  },
  mounted() {
    if (this.card.behavior == 'update') {
      this.formItem.validate(this.list)
    }
  },
  inject: ['card', 'form', 'formItem'],
  methods: {
    add() {
      let flag = true
      if (this.card.behavior == 'update') {
        setTimeout(() => {
          this.formItem.validate(this.list)
        }, 0)
      }
      this.list.forEach((item, i) => {
        if (item == '') {
          flag = false
        }
        if (i == this.list.length - 1) {
          if (flag) {
            this.list.push('')
            // 根据数组成员动态加入 rules
            let rule = {
              [this.list.length > 1 ? this.list.length - 1 : this.list.length]: {
                type: 'string',
                required: true,
                validator: (rule, value, c) => {
                  if (value == '') {
                    c(new Error('请输入内容'))
                  } else {
                    c()
                  }
                }
              }
            }
            Object.assign(this.form.rules[this.prop][0].fields, rule)
          } else {
            warning('请检查列表的输入项')
          }
        }
      })
    },
    remove(index) {
      if (this.list.length > 1) {
        this.list.splice(index, 1)
        delete this.form.rules[this.prop][0].fields[index]
      }
    }
  }
}
</script>

<style lang="scss" scoped>
.list-input {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 7px;
}
.btn {
  border: none;
  margin-left: 7px;
  background: transparent;
  font-size: 15px;
  font-weight: 600;
  &:hover {
    background: #eee;
  }
}
</style>
```



## async-validator 详解

### Array 数组校验

```vue

```



### Object 对象校验