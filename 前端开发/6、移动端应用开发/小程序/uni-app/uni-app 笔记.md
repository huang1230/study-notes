# uni-app

## 背景

uni，读 `you ni`，是统一的意思。

**小程序技术最早是由 `DCloud` 于2012年开始研发，可用来优化 WebView 的功能和性能**，并加入W3C和HTML5中国产业联盟，推出了 `HBuilder` 开发工具。

2015年，**`DCloud` 正式发布自己的商业化小程序，称之为 `流应用（手机上的即开流应用）【一个性能无限接近于原生App 的 App】`**。

`DCloud` 之后将此技术标准捐给了HTML5 中国产业联盟，并大力推动宣传小程序与流应用的技术服务概念；**再之后，得益于 `DCloud` 团队的 WebView 体验优化经验，于 2016 年，微信团队开始着手开发自己的小程序业务、且制定了自己的技术标准**。

在小程序与流应用技术发展的过程当中，由于腾讯、大众点评、360等各大厂商因为利息纷争，导致技术标准难以统一，所以 `DCloud` 决心开发一个免费开源的框架。

既然各巨头无法在标准上达成一致，那么就通过这个框架为开发者抹平各平台差异。它就是 `uni-app` 框架。

现在，`uni-app` 已经是业内最风靡的应用框架，支撑着12亿活跃手机用户的庞大生态。

## 介绍

​	前面介绍到，小程序与流应用是 `DCloud` 公司研发并发布的，而在小程序发展初期，类似于腾讯、支付宝、字节跳动、360、快手等等各大产商都有自己的小程序开发语言及相关开发者工具平台，**虽然在语法上它们都大径相同，但是面对的平台不同意味着还需要开发者额外对小程序源码做出兼容性的处理，对于开发者来说这是比较繁琐且不必要的**，而为了解决此类问题，**统一小程序开发语法、平台及工具一体化的目标，DCloud 公司开发了 `uni-app` 小程序框架**。

​	而**因为 `DCloud` 公司本身是一个专注于开发手机端原生流应用的技术团队，在性能上并不输于手机的原生 App。所以从严格意义上来说，`uni-app` 并不是一个小程序框架，而是一个可以同时打造Android、IOS、小程序应用的开发框架**。

​	**`uni-app` 之后与 Vue 合作，让其在小程序的语法方面向 Vue 语法靠近，这样既统一了开发者使用的语言与技术栈，同时也能降低开发者的学习成本及公司的技术选型成本**。

​	`uni-app` 框架的出现，实现了通过一个框架打造**跨平台、语法统一**的**多端应用**。

> 官网介绍：`uni-app` 是一个使用 [Vue.js](https://vuejs.org/) 开发所有前端应用的框架，开发者编写一套代码，可发布到iOS、Android、Web（响应式）、以及各种小程序（微信/支付宝/百度/头条/飞书/QQ/快手/钉钉/淘宝）、快应用等多个平台。
>
> - 技术官网：https://uniapp.dcloud.net.cn/

而在小程序框架的市场方面，与 `uni-app` 同台竞争过的还有如下框架：

- **`wepy`**：微信团队开发；只专注于微信小程序语法，目前已经退出市场

- **`mpvue`**：美团团队开发；同 `uni-app` 一样使用 `vue` 语法来开发小程序，但因为技术文档过于简陋，现也已经被淘汰。

- **`taro`**：京东团队开发；文档详细、同时支持 Vue2/3、ReactNative。但因为生态不如 `uni-app`，所以一直被后者压一头，但也是个很不错的小程序框架。

  - > 插件市场：`taro` 仅有 171 个插件，但 `uni-app` 有六千多个，完全打不过...

### 开发规范及运行原理

uni-app 基本开发语言包括 js、html、css 和 ts、scss 等编译器。

为了实现多端兼容，综合考虑编译速度、运行性能等因素，`uni-app` 约定了如下开发规范：

- 页面文件遵循 [Vue 单文件组件 (SFC) 规范](https://vue-loader.vuejs.org/zh/spec.html)，即每个页面是一个.vue文件
- 组件标签靠近小程序规范，详见[uni-app 组件规范](https://uniapp.dcloud.net.cn/component/)
- 接口能力（JS API）靠近小程序规范，但需将前缀 `wx`、`my` 等替换为 `uni`，详见[uni-app接口规范](https://uniapp.dcloud.net.cn/api/)
- 数据绑定及事件处理同 `Vue.js` 规范，同时补充了[应用生命周期](https://uniapp.dcloud.net.cn/collocation/App.html#applifecycle)及[页面的生命周期](https://uniapp.dcloud.net.cn/tutorial/page.html#lifecycle)
- 如需兼容app-nvue平台，建议使用flex布局进行开发

uni-app分`编译器`和`运行时（runtime）`。uni-app能实现一套代码、多端运行，是通过这2部分配合完成的。

编译器将开发者的代码进行编译，编译的输出物由各个终端的runtime进行解析，每个平台（Web、Android App、iOS App、各家小程序）都有各自的runtime。

> uniapp 的运行时 Runtime 分为 3 部分：
>
> - 基础框架
>   - 语法、数据驱动、js/排版/渲染引擎等
> - 组件
>   - 通过 uniapp 内置的组件，选择编译为各个不同平台的组件
> - API
>   - uniapp 内置了许多 API 接口规范，由 `uni` 进行调用

#### 编译器

- 编译器运行在电脑开发环境。一般是内置在HBuilderX工具中，也可以使用独立的cli版。
- 开发者按uni-app规范编写代码，由编译器将开发者的代码编译生成每个平台支持的特有代码
- 编译器分vue2版和vue3版
  - vue2版：基于`webpack`实现
  - vue3版：基于`Vite`实现，性能更快
- 编译器支持条件编译，即可以指定某部分代码只编译到特定的终端平台。从而将公用和个性化融合在一个工程中。

```jsx
// #ifdef  App
console.log("这段代码只有在App平台才会被编译进去。非App平台编译后没有这段代码")
// #endif
```

## 开始使用

### 构建项目

从头开始构建一个 `uni-app` 项目主要通过以下 2 种方式：

> `uni-app` 框架内置了 `Android`、IOS、Web 、各种小程序（微信/支付宝/百度/头条/飞书/QQ/快手/钉钉/淘宝）及快应用的编译引擎，所以可以借助其对应平台的脚手架来快速打包、编译成想要的平台原生代码，只需给出相应的打包命令即可。

#### HBuilderX 工具

直接新建项目 > 选择指定模板即可。

#### vue-cli 脚手架命令

> 使用 `vue-cli` 脚手架创建的 `uni-app` 项目在目录结构上遵循 Vue 项目的标准。

`uni-app` 在 `vue-cli` 脚手架中集成了 `dcloudio/uni-preset-vue` 插件，可以通过此插件直接在命令行创建 `uni-app` 项目：

> 创建正式版：

```shell
$ vue create -p dcloudio/uni-preset-vue [项目名]
```

它还有以下几种模板：

- `alpha` 版（对应HBuilderX最新alpha版）：

```shell
$ vue create -p dcloudio/uni-preset-vue#alpha [项目名]
```

- 使用 `Vue3/Vite` 版

  - `javascript` 语言：

  ```shell
  $ npx degit dcloudio/uni-preset-vue#vite [项目名]
  ```

  - `typescript`：语言：

  ```shell
  $ npx degit dcloudio/uni-preset-vue#vite-ts [项目名]
  ```

预设模板选择：

![](media/vue-cli 命令行模板.png)



目录结构：

![](media/目录结构.png)

### 目录结构分析

`uni-app` 的项目结构与Vue项目的结构基本大致相同，`uni-app` 在运行构建命令之后，会根据指令选择指定的编译器生成对应平台（小程序、Android、IOS）的代码。

一个uni-app工程，默认包含如下目录及文件：

```
┌─uniCloud              云空间目录，支付宝小程序云为uniCloud-alipay，阿里云为uniCloud-aliyun，腾讯云为uniCloud-tcb（详见uniCloud）
│─components            符合vue组件规范的uni-app组件目录
│  └─comp-a.vue         可复用的a组件
├─utssdk                存放uts文件
├─pages                 业务页面文件存放的目录
│  ├─index
│  │  └─index.vue       index页面
│  └─list
│     └─list.vue        list页面
├─static                存放应用引用的本地静态资源（如图片、视频等）的目录，注意：静态资源都应存放于此目录
├─uni_modules           存放uni_module
├─platforms             存放各平台专用页面的目录
├─nativeplugins         App原生语言插件
├─nativeResources       App端原生资源目录
│  ├─android            Android原生资源目录
|  └─ios                iOS原生资源目录
├─hybrid                App端存放本地html文件的目录
├─wxcomponents          存放小程序组件的目录
├─unpackage             非工程代码，一般存放运行或发行的编译结果
├─main.js               Vue初始化入口文件
├─App.vue               应用配置，用来配置App全局样式以及监听 应用生命周期
├─pages.json            配置页面路由、导航条、选项卡等页面类信息
├─manifest.json         配置应用名称、appid、logo、版本等打包信息
├─AndroidManifest.xml   Android原生应用清单文件
├─Info.plist            iOS原生应用配置文件
└─uni.scss              内置的常用样式变量
```

主要目录如下：

- **`pages`：小程序的页面**

- **`components`：uni-app 规定公共组件的存放目录，会通过 easycom 机制对该文件夹内的组件进行自动注册，直接在页面中引用即可**

- **`static`：小程序引入的各种静态资源**

- **`unpackage`：打包目录，存放着各个平台的打包文件**

  > 编译器就会把`static` 目录整体复制到最终编译包内。需要注意，如果static里有一些没有使用的废文件，也会被打包到编译包里，造成体积变大。
  >
  > 另外注意，static目录支持特殊的平台子目录，比如web、app、mp-weixin等，这些目录存放专有平台的文件，这些平台的文件在打包其他平台时不会被包含。
  >
  > 非 `static` 目录下的文件（vue组件、js、css 等）只有被引用时，才会被打包编译。

- **`App.vue`：对应生成小程序的 `app.js` 全局逻辑层和 `app.wxss` 全局样式**

```vue
<script>
/* 全局公共逻辑 */
export default {
  onLaunch: function () {
    console.log('App Launch')
  },
  onShow: function () {
    console.log('App Show')
  },
  onHide: function () {
    console.log('App Hide')
  }
}
</script>

<style>
/*每个页面公共css */
</style>
```

- **`main.js`：项目入口文件，主要用于 Vue 实例的初始化**

```javascript
import Vue from 'vue'
import App from './App'
import './uni.promisify.adaptor'

Vue.config.productionTip = false

App.mpType = 'app'

const app = new Vue({
  ...App
})
app.$mount()
```

- **`pages.json`：全局、局部页面的相关配置，包括（window、tabBar、navigator-bar） 等等。由 `uni-app` 提供的语法进行填写。**

  - **`globalStyle`：对应 `window`**
  - **`pages`：对应 `pages`：**
    - **`style`：对应子页面的 `window` 配置**

  ```json
  {
  	"pages": [ //pages数组中第一项表示应用启动页，参考：https://uniapp.dcloud.io/collocation/pages
  		{
  			"path": "pages/index/index",
  			"style": {
  				"navigationBarTitleText": "uni-app"
  			}
  		}
  	],
  	"globalStyle": {
  		"navigationBarTextStyle": "black",
  		"navigationBarTitleText": "uni-app",
  		"navigationBarBackgroundColor": "#F8F8F8",
  		"backgroundColor": "#F8F8F8"
  	}
  }
  ```

- **`manifest.json` 配置文件**

作用：**该配置文件用来配置 `uni-app` 项目生成指定平台代码的配置**。如：

```json
{
	"name": "", /* 项目名称 */
	"appid": "",
	"description": "", // 项目描述
	"versionName": "1.0.0", // 版本
	"versionCode": "100", // 版本 code
	"transformPx": false, // 是否转换 px 单位
	"app-plus": { /* 5+App特有相关 */
		"usingComponents": true,
		"splashscreen": {
			"alwaysShowBeforeRender": true,
			"waiting": true,
			"autoclose": true,
			"delay": 0
		},
		"modules": { /* 模块配置 */

		},
		"distribute": { /* 应用发布信息 */
			"android": { /* android打包配置 */
				"permissions": ["<uses-permission android:name=\"android.permission.CHANGE_NETWORK_STATE\"/>",
					"<uses-permission android:name=\"android.permission.MOUNT_UNMOUNT_FILESYSTEMS\"/>",
					"<uses-permission android:name=\"android.permission.READ_CONTACTS\"/>",
					"<uses-permission android:name=\"android.permission.VIBRATE\"/>",
					"<uses-permission android:name=\"android.permission.READ_LOGS\"/>",
					"<uses-permission android:name=\"android.permission.ACCESS_WIFI_STATE\"/>",
					"<uses-feature android:name=\"android.hardware.camera.autofocus\"/>",
					"<uses-permission android:name=\"android.permission.WRITE_CONTACTS\"/>",
					"<uses-permission android:name=\"android.permission.ACCESS_NETWORK_STATE\"/>",
					"<uses-permission android:name=\"android.permission.CAMERA\"/>",
					"<uses-permission android:name=\"android.permission.RECORD_AUDIO\"/>",
					"<uses-permission android:name=\"android.permission.GET_ACCOUNTS\"/>",
					"<uses-permission android:name=\"android.permission.MODIFY_AUDIO_SETTINGS\"/>",
					"<uses-permission android:name=\"android.permission.READ_PHONE_STATE\"/>",
					"<uses-permission android:name=\"android.permission.CHANGE_WIFI_STATE\"/>",
					"<uses-permission android:name=\"android.permission.WAKE_LOCK\"/>",
					"<uses-permission android:name=\"android.permission.CALL_PHONE\"/>",
					"<uses-permission android:name=\"android.permission.FLASHLIGHT\"/>",
					"<uses-permission android:name=\"android.permission.ACCESS_COARSE_LOCATION\"/>",
					"<uses-feature android:name=\"android.hardware.camera\"/>",
					"<uses-permission android:name=\"android.permission.ACCESS_FINE_LOCATION\"/>",
					"<uses-permission android:name=\"android.permission.WRITE_SETTINGS\"/>"
				]
			},
			"ios": { /* ios打包配置 */

			},
			"sdkConfigs": { /* SDK配置 */

			}
		}
	},
	"quickapp": { /* 快应用特有相关 */

	},
	"mp-weixin": { /* 微信小程序特有相关 */
		"appid": "wx3cd7c6a02bb762d4",
		"setting": {
			"urlCheck": false
		},
		"usingComponents": true
	},
	"mp-alipay" : {
        "usingComponents" : true
    },
    "mp-baidu" : {
        "usingComponents" : true
    },
    "mp-toutiao" : {
        "usingComponents" : true
    },
    "mp-qq" : {
        "usingComponents" : true
    }
}
```

### 页面规范

uni-app项目中，一个页面就是一个符合`Vue SFC规范`的 vue 文件。uni-app 中的页面，默认保存在工程根目录下的**`pages`目录**下。

uni-app 遵循 Vue 规范，规定一个页面包含如下内容：

- **`<template>` ：使用 `uni-app` 提供的各种内置组件（view、image 、button...），就像原生小程序一样，此外提供  `vue`的指令来编写逻辑**
- **`<script>`：除了生命周期之外，都可以使用 `vue2、3` 提供的 api 选项来编写逻辑**
  - **一般组件采用 `easycom` 机制，无需导入注册，直接使用组件标签即可。**

- **`<style>`：局部样式表**

```jsx
<template>
	<view>
    <!-- easycom 直接使用组件标签，无需导入注册 -->
		<my-com></my-com>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// 定义绑定在页面上的data数据
				// 多个data在这里继续定义。逗号分隔
			}
		},
		onLoad() {
			// 页面启动的生命周期，这里编写页面加载时的逻辑
		},
		// 多个页面生命周期监听，在这里继续写。逗号分隔
		methods: {
			// 多个方法，在这里继续写。逗号分隔
		}
	}
</script>
```

#### CSS 样式

注意：**uni-app 不支持 `*` 通配符选择器**。

##### rpx 尺寸单位

由于小程序是移动端框架，手机版型的宽高分辨率各不相同，**为了更好的统一适配移动端的屏幕，减少开发者对于 `px` 样式单位的换算**，WXSS 样式语言推出了 `rpx` 尺寸换算单位。

- **`1px = 2rpx`**

> 如果使用 CSS 的 px，则会将标签样式写死，容易造成页面样式留白、过宽等差异，这还需要开发者额外进行一次换算。
>
> > 如下：同一个元素，在不同宽度的屏幕下，如果使用px为尺寸单位，有可能造成页面留白过多。
>
> ![](media/wxss-css px效果.png)
>
> > 修改为 rpx 单位后：
>
> ![](media/wxss-css rpx效果.png)

- **在小程序编译后，`rpx`会对 `px` 进行一次换算。以 375 个物理像素为基准，即在 375 像素点宽的屏幕下，1rpx = 1px**。

> 如若手机端屏幕的物理像素超出了 375个，则进行适配换算。
>
> 例如：IPhone 6的屏幕宽度为 375，共有 750 个物理像素点，则换算公式为 `1rpx = 375px / 750px = 0.5px`。

注：**一般手机端的物理像素点都是 1px = 2 个像素点，高清点的就是 1px = 3 个像素点，超清则是 1px = 4 个像素点。以此类推，1px 所容纳的像素点越多，则屏幕越清晰**。

##### @import 引用的区别

- CSS：在 `index.css` 文件中，使用 `@import ‘’` 会再请求一个 `*.css` 文件，**但并不会合并到当前 `index.css` 文件中**。
- WXSS：在 `index.wxss` 文件中，使用 `@import ‘’` 会再请求一个 `*.wxss` 文件，**但编译后会合并打包到 `index.wxss` 文件中，只需下载一次**。

## pages.json 页面配置管理

`pages.json` 是工程的页面管理配置文件，包括：页面路由注册、页面参数配置（原生标题栏、下拉刷新...）、首页tabbar等众多功能。

> 注：每次新建页面，均需在`pages.json`中配置`pages`字段列表；未在`pages.json -> pages` 中注册的页面，`uni-app`会在编译阶段进行忽略。

它主要有如下配置：

### globalStyle 全局配置

描述：用于配置小程序的状态栏、导航条、标题、窗口背景色等等。主要有如下配置：

#### 导航栏相关

![](media/导航栏.png)

| 属性                           | 描述                   | 取值                          | 默认值  |
| ------------------------------ | ---------------------- | ----------------------------- | ------- |
| `navigationBarBackgroundColor` | **导航栏背景颜色**     | **十六进制的 #000000 颜色值** | #000000 |
| `navigationBarTextStyle`       | **导航栏标题文字颜色** | **`white/black`**             | white   |
| `navigationBarTitleText`       | **导航栏标题文字内容** |                               |         |
| `navigationStyle`              | **导航栏样式**         | `default|custom`              |         |

> 注：`navigation: custom` 表示为自定义导航栏样式，比如只保留右上角的胶囊按钮，但自Window 微信客户端3.0及IOS/Android 7.0 之后，便不再支持。

示例：

```json
{
  "pages": [
    "pages/index/index",
    "pages/logs/logs",
  ],
  "globalStyle": {
    "navigationBarBackgroundColor": "#333333",
    "navigationBarTextStyle": "white",
    "navigationBarTitleText": "我的第一个小程序",
    "backgroundColor": "#000",
    "backgroundColorTop": "#ccc",
    "backgroundColorBottom": "#333",
    "backgroundTextStyle": "dark",
    "enablePullDownRefresh": true
  },
}
```

#### 窗口背景相关

##### backgroundColor

描述：**窗口页面背景色**。取值为：  **十六进制的 #000000 颜色值**，默认值为： #fff

> 注：如果 `app.json` 中的 `backgroundColor` 不生效时，则可以在 `app.wxss` 样式文件中，为 `page` 组件设定背景颜色。
>
> ```css
> page {
> 	background-color: #000;
> }
> ```

![](media/窗口背景.png)

#### 下拉刷新相关

| 属性                    | 描述                                           | 取值         | 默认值 |
| ----------------------- | ---------------------------------------------- | ------------ | ------ |
| `enablePullDownRefresh` | **是否开启全局的下拉刷新动作**                 | boolean      | false  |
| `backgroundColorTop`    | **下拉刷新时，顶部窗口的背景色**               | #HexColor    | #fff   |
| `backgroundColorBottom` | **下拉刷新时，底部窗口的背景色**               | #HexColor    | #fff   |
| `backgroundTextStyle`   | **下拉刷新时，loading 图标的样式**             | `dark|light` | light  |
| `onReachBottomDistance` | **触发上拉触底事件触发的距离页面底部单位距离** | number       | 50px   |

注：**页面必须给定高度，且不能设置 `overflow:scroll` ，同时要开启 `enablePullDownRefresh`，`onReachBottomDistance` 选项才有意义**。

![](media/下拉刷新-顶部窗口.png)



### tabBar 底部栏配置

底部 tab 栏配置，可对为小程序底部配置可供用户切换子页面的 tab 选项。

tabBar 结构如下：

![](media/tabBar 结构.png)

#### 基本参数

| 属性              | 描述                            | 取值         |
| ----------------- | ------------------------------- | ------------ |
| `color`           | **tab 文字上的默认颜色**        | hexColor     |
| `selectedColor`   | **tab 文字选中后的高亮颜色**    | hexColor     |
| `backgroundColor` | **tabBar 底部栏的背景色**       | hexColor     |
| `borderStyle`     | **tabBar 底部栏的上边框的颜色** | hexColor     |
| `position`        | **tabBar 底部栏的位置**         | `bottom|top` |

#### list 

- **注册 tab 列表切换的子页面。**可设定如下参数：

##### 参数

| 属性               | 说明                                                         |
| ------------------ | ------------------------------------------------------------ |
| `pagePath`         | 子页面的路径，必须是已在 `pages` 选项下注册号的子页面        |
| `text`             | tab 的按钮文字                                               |
| `iconPath`         | tab 上方的 icon 图片路径，大小限制为 40kb，尺寸为 81*81。当  `position` 选项为 `top` 时，则不显示 icon 图片。仅支持本地图片 |
| `selectedIconPath` | 选中的 tab 上方的 icon 图片路径，大小限制为 40kb，尺寸为 81*81。当  `position` 选项为 `top` 时，则不显示 icon 图片。仅支持本地图片 |

示例：

```json
{
  "pages": [
    {
      path: "pages/index/index"
    },
    {
      path: "pages/logs/logs"
    }
  ],
  "globalStyle": {
    "navigationBarBackgroundColor": "#333333",
    "navigationBarTextStyle": "white",
    "navigationBarTitleText": "我的第一个小程序",
    "backgroundColor": "#000",
    "backgroundColorTop": "#ccc",
    "backgroundColorBottom": "#333",
    "backgroundTextStyle": "dark",
    "enablePullDownRefresh": true
  },
  "tabBar": {
    "color": "#000000",
    "selectedColor": "#666",
    "backgroundColor": "#aaa",
    "borderStyle": "white",
    "position": "bottom",
    "list": [
      {
        "pagePath": "pages/index/index",
        "text": "index"
      },
      {
        "pagePath": "pages/logs/logs",
        "text": "logs"
      }
    ],
    "custom": false
  },
}
```

#### tabBar 不显示问题 

当配置好了 `tabBar` 选项，但底部栏不显示时，可能是以下问题：

- `tabBar.list` 选项引用的页面是否在项目中存在。若页面存在，则查看路径是否出错
- 小程序的启动页必须在 `tabBar.list` 选项中
  - 若设置了 `entryPagePath` 选项，则依据此参数
  - 否则启动页默认为 `index`

#### custom 自定义 tabBar

- **是否可自定义 tabBar 底部栏**。默认 false。

**当设置为 `true` 之后，会隐藏默认的 tabBar 底部栏，而由开发者自己编写对应的组件去渲染。**

```json
{
  "pages": [
    {
      path: "pages/index/index"
    },
    {
      path: "pages/logs/logs"
    }
  ],
  "tabBar": {
    "custom": false
  }
}
```

### pages 页面配置

作用：**用于注册小程序所包含的页面及配置相关样式**。

- **`pages` 字段是一个数组，表示页面列表，每个数组项是一个配置对象，用于配置页面的样式。**

有如下配置：

```jsx
{
    "pages": [
        {
            "path": "pages/index/index",
            "style": { ... }
        }, {
            "path": "pages/login/login",
            "style": { ... }
        }
    ]
}
```

- **`path`：页面文件的相对路径位置**

#### style 页面样式配置

作用：**页面的相关样式配置，它会覆盖 `globalStyle` 全局页面样式配置。**

##### 导航栏

- **`navigationBarBackgroundColor`：导航栏背景色**
- **`navigationBarTextStyle`：导航栏标题文字、状态栏颜色。可选：`black/white`**
- **`navigationBarTitleText`：导航栏标题文字**
- **`navigationBarShadow`：导航栏阴影**
- **`navigationStyle`：导航栏样式**
  - **`default`：默认样式**
  - **`custom`：自定义样式，会取消默认的原生导航栏**

##### 上拉/下拉行为

- **`backgroundTextStyle`：下拉 loading 的样式，仅支持 dark/light**
- **`enablePullDownRefresh`：是否开启下拉刷新**
- **`onReachBottomDistance`：页面上拉触底事件触发时距页面底部距离 px**
- **`backgroundColorTop`：顶部窗口的背景色（上拉）**
- **`backgroundColorBottom`：底部窗口的背景色（下拉）**

##### 其他

- **`backgroundColor`：窗口的背景色**
- **`disableScroll`：设置为 true 则页面整体不能上下滚动（bounce效果），只在页面配置中有效**
- **`h5`：配置 h5 页面特有的样式**
- **`mp-weixin`：配置微信小程序 页面特有的样式**
- **`mp-alipay`：配置支付宝小程序 页面特有的样式**
- ...

#### 设置应用启动页

> **`pages` 字段数组的第一个数组成员默认被设定为小程序启动页/首页。**

```json
{
	"pages": [
		{
			"path": "pages/index/index", //名字叫不叫index无所谓，位置在第一个，就是首页
			"style": {
				"navigationBarTitleText": "首页" //页面标题
			}
		},
		{
			"path": "pages/my",
			"style": {
				"navigationBarTitleText": "我的"
			}
		},
	]
}
```

### condition 预编译模式配置

uni-app 提供了一种 **condition 编译模式的启动配置，可以让我们当没有为小程序设置页面栈的跳转逻辑时，可以在微信小程序开发者工具中自由选择编译的启动页**。仅用于**开发模式**，用于模拟直达页面的场景。

如图：

![](media/编译模式.png)

#### 参数

| 属性          | 类型       | 描述                                         |
| ------------- | ---------- | -------------------------------------------- |
| **`current`** | **Number** | **当前激活的页面，是 list 数组的页面索引值** |
| **`list`**    | **Array**  | **启动页面列表**                             |

##### list

| 属性        | 类型       | 描述                                                        |
| ----------- | ---------- | ----------------------------------------------------------- |
| **`name`**  | **Number** | **启动页面的预编译模式名称**                                |
| **`path`**  | **Array**  | **启动页面路径**                                            |
| **`query`** | **String** | **`?a=b` query 查询参数，可在页面中的 `onLoad` 函数中接受** |

```json
{
	"pages": [ //pages数组中第一项表示应用启动页，参考：https://uniapp.dcloud.io/collocation/pages
		{
			"path": "pages/index/index"
		},
		{
			"path": "pages/logs/logs",
			"style": {
				"navigationBarTitleText": "日志",
				"navigationBarTextStyle": "white",
				"navigationBarBackgroundColor": "#3F536E"
			}
		}
	],
	"condition": {
		"current": 0,
		"list": [
			{
				"name": "",
				"path": "pages/logs/logs",
				"query": "id=80"
			}
		]
	}
}
```

## Router 页面路由

小程序内部提供了 **`router` 路由机制**来管理页面的切换及访问功能。

- **可通过 `this.pageRouter` 和 `this.router` 来获得当前页面或自定义组件的路由器对象**。

```javascript
Page({
    data: {},
    onLoad(){
        console.log(this.pageRouter) // {navigateTo: ƒ, redirectTo: ƒ, switchTab: ƒ, navigateBack: ƒ, reLaunch: ƒ}
        console.log(this.router) // {navigateTo: ƒ, redirectTo: ƒ, switchTab: ƒ, navigateBack: ƒ, reLaunch: ƒ}
        console.log(this.pageRouter == this.router) // true
    }
})
```

### 编程式导航

#### pageRouter/router 路由对象

注：**`pageRouter` 和 `router` 是两个相同的对象**，它们都提供了`switchTab()`、`reLaunch()`等 5 个方法来支持路由的跳转控制。

这几个路由跳槽方法都接收一个 `options` 形参：

- **`url`：要跳转的 tab 子页面路径，以文件路径为准。**
- **`success(res)`： 路由跳转成功回调函数**
- **`fail(res)` ：路由跳转失败回调函数**
- **`complete(res)`：路由跳转完成回调函数**

> 注：`success` 、`fail`、`complete` 回调函数都会接收一个 `res` 形参，它内置了一个 `errMsg` 属性，表示接口调用返回的状态信息。
>
> - 成功：`{ errMsg: 'switchTab: ok' }`
> - 失败：`{ errMsg: 'xxx' }`

#### switchTab(option)

作用：**用于 `tabBar` 页面栈之间切换页面，会关闭其他非 `tabBar` 子页面，而不会销毁之前打开的 `tabBar` 页面栈**。

`app.json`：

```json
{
  "tabBar": {
    "list": [
      {
        "pagePath": "pages/index/index", // 这里配置好了 tab 子页面 index
        "text": "index"
      }
    ],
    "custom": false
  },
}
```

`deom.js`：

```javascript
Page({
    data: {},
    toPath(){
        this.router.switchTab({
          url: '/pages/index/index', // 跳转到 index 页面
          success: (res) => {
            console.log('成功跳转', res) // {errMsg: "switchTab:ok"}
          },
          fail: (error) => {
            console.log('跳转失败', error) //{errMsg: "switchTab:fail page "pages/index/index1" is not found"}
          },
          complete: (res) => {
            console.log(res) // {errMsg: "switchTab:ok"}
          }
        })
    }
})
```

#### reLaunch(option)

作用：**销毁当前页面，重新打开指定页面，会触发被销毁子页面的 `onUnload()` 方法**。

`demo.js`：

```javascript
Page({
    data: {},
    toPath(){
        this.router.reLaunch({
          url: '/pages/index/index?id=1&behavior=index', // 跳转到 index 页面
          success: (res) => {
            console.log('成功跳转', res) // {errMsg: "reLaunch:ok"}
          },
          fail: (error) => {
            console.log('跳转失败', error) //{errMsg: "reLaunch:fail page "pages/index/index1" is not found"}
          },
          complete: (res) => {
            console.log(res) // {errMsg: "reLaunch:ok"}
          }
        })
    }
})
```

`index.js`：

```javascript
Page({
    data: {},
    onLoad(query){
        console.log(query) // {id: "1", behavior: "index"}
    }
})
```

#### redirectTo(option)

作用：**关闭当前页面，重定向到页面栈内指定子页面**。

> 注：**`redirectTo()` 表示路由重定向，它会重新初始化当前页面的页面栈** 。

```javascript
Page({
    data: {},
    toPath(){
        this.router.redirectTo({
          url: '/pages/index/index?id=1&behavior=index', // 跳转到 index 页面
          success: (res) => {
            console.log('成功跳转', res) // {errMsg: "redirectTo:ok"}
          },
          fail: (error) => {
            console.log('跳转失败', error) //{errMsg: "redirectTo:fail page "pages/index/index1" is not found"}
          },
          complete: (res) => {
            console.log(res) // {errMsg: "redirectTo:ok"}
          }
        })
    }
})
```

#### navigateTo(option)

作用：**页面栈空间内子页面互相跳转，不会销毁之前的子页面。**

> 注：**当前页面发生路由跳转之前，页面栈初始化后第一层是当前页面，而`navigateTo()` 会向页面栈中 `push` 一层页面信息，后可通过 `navigateBack()` 进行回退操作。**
>
> 小程序页面右上角会出现返回上一级按钮：
>
> ![](media/返回按钮.png)

```javascript
Page({
    data: {},
    toPath(){
        this.router.navigateTo({
          url: '/pages/demo/demo2/demo2?id=1&behavior=index', // 跳转到 demo2 页面
          success: (res) => {
            console.log('成功跳转', res) // {errMsg: "navigateTo:ok"}
          },
          fail: (error) => {
            console.log('跳转失败', error) //{errMsg: "navigateTo:fail page "pages/demo/demo2/demo2" is not found"}
          },
          complete: (res) => {
            console.log(res) // {errMsg: "navigateTo:ok"}
          }
        })
    }
})
```

#### navigateBack(option)

作用：**关闭当前页面，返回页面栈中的上一页或多级页面。**

`option` 参数：

- `delta`：返回的页面数，若给定的值大于现有

> 注：**根据给定的 `delta` 参数，`navigateBack()` 会向页面栈中释放 n 层当前页面信息。** 可调用 `getCurrentPages()` 查看页面栈信息。

```javascript
// pages/demo/demo2/demo3/demo3.js
Page({
  onLoad(query) {
    console.log(query)
    console.log('demo3',getCurrentPages())
  },
  navigateBack(){
    this.pageRouter.navigateBack({
      delta: 1,
      success: (res) => {
        console.log('回退1个页面', res) // {errMsg: "navigateBack:ok"}
      },
      fail: (error) => {
        console.log('回退失败', error) //{errMsg: "navigateBack:fail page "pages/index/index1" is not found"}
      },
      complete: (res) => {
        console.log('回退操作完成',res) // {errMsg: "navigateBack:ok"}
        console.log(getCurrentPages())
      }
    })
  }
})
```

小结：

- **`navigateTo()` 和 `navigateBack()` 只能跳转非 tabBar 子页面**
- **`switchTab()`  只能跳转 tabBar 子页面**
- **`reLaunch()` 可以打开任意子页面**
- **`redirectTo()` 作为重定向替换任意子页面**

#### 细节问题

##### wx.redirectTo为什么比wx.navigateTo页面渲染快？

解释：redirectTo之所以快，估计微信底层重复使用了页面对象，类似于浏览器页面重定向刷新了当前页面，而navigateTo在栈中增加了页面，类似于浏览器新开了一个Tab或窗口，开销要大一些。

#### 项目问题

1、小程序初次加载，如果使用的是 `wx.redirectTo()` 则无法跳转到 `tabBar` 页面，需使用 `wx.switchTab()` 来完成。

> - **`wx.redirectTo()` ：仅限于当前页面栈的子页面跳转**
> - **`wx.swtichTab()` ：仅限于其他页面跳转到另一个 `tabBar` 的页面栈**

#### wx 宿主对象 API

除了页面实例本身提供了 `router` 路由对象来控制页面切换之外，`wx` 宿主对象也提供了同名的 5 个方法：

> **`wx`：小程序的宿主环境对象，相当于浏览器的 window，内置了许多全局 API ，可以在任意地方调用。**

##### wx.switchTab(option)

作用：**跳转到指定 tabBar 子页面**

- 与 `this.router.switchTab(option)` 一致+

##### wx.reLaunch(option)

作用：**跳转到任意子页面**

- 与 `this.router.reLaunch(option)` 一致

##### wx.redirectTo(option)

作用：**重定向到任意非 tabBar 子页面**

- 与 `this.router.redirectTo(option)` 一致

##### wx.navigateTo(option)

作用：**保留当前页面，并跳转到指定的非 tabBar 页面。**

- 与 `this.router.navigateTo(option)` 一致

##### wx.navigateBack(option)

作用：**关闭当前页面，返回上一页或多级页面。**

- 与 `this.router.navigateBack(option)` 一致

##### 与 `pageRouter/router` 的区别

`this.pageRouter`、`this.router`、`wx` 3 个对象都可以调用以上 5 个路由方法来实现页面跳转切换，在效果上基本一致，区别只有一个：

- 相对的文件路径不同：
  - **`this.pageRouter` 和 `this.router` 访问的是相对于`this` 即子页面所处的相对路径**
  - **`wx` 则是相对于跳转后页面所处的相对路径**

*通常情况下，使用 `this.pageRouter.navigateTo()` 代替 `wx.navigateTo()` 是最优的。*

例如：

> ```javascript
> /* pages/index/index.js */
> 
> Page({
>  onLoad(){
>      wx.navigateTo({ url: './new-page' })
> 
>      this.router.navigateTo({ url: './new-page' })
>  }
> })
> ```
>
> 假设在 `pages/index/index.js` 中调用了以上 2 个方法跳转 `new-page.wxml` 子页面。那么：
>
> - **`wx.navigateTo()` 先检索到目标路径的子页面，然后将其作为相对路径跳转过去**
> - **`this.router.navigateTo()` 直接以 `index.js` 文件所处的相对路径进行检索，之后跳转**

### 声明式导航

小程序提供了 `<navigator>` 组件来进行声明式导航操作，相当于 Vue 的 `<router-link>`。

#### \<navigator> 

描述：**页面导航链接**

##### 属性

- **`target`：跳转的目标平台**
  - **`self`：当前小程序**
  - **`miniProgram`：其他小程序**
- **`url`：跳转的目标链接【文件路径】**
- **`open-type`：跳转方式**
  - **`navigate`：对应 `wx.navigateTo()`**
  - **`redirect`：对应 `wx.redirectTo()`**
  - **`switchTab`：对应 `wx.switchTab()`**
  - **`reLaunch`：对应 `wx.reLaunch()`**
  - **`navigateBack`：对应 `wx.navigateBack()`**
  - **`exit`：退出当前小程序。仅页面处于其他小程序，且 `target=miniProgram` 时有效**
- **`delta`：当 `open-type="navigateBack" `时回退的层数**
- **` hover-class`：点击时的样式类**
- **`hover-stop-propagation`：是否阻止父元素也出现点击态**
- **` hover-start-time`：按住后多久出现点击态**
- **` hover-stay-time`：手指松开后点击态保留时间**

```html
<navigator url="/subpkg/course-detail/course-detail?id={{item.id}}" wx:for="{{course}}" wx:key="id" class="course-item" open-type="navigate" hover-stop-propagation hover-start-time="{{1000}}" hover-stay-time="{{1000}}" hover-class="hover">
      <image src="{{item.src}}" mode="center" />
</navigator>

<view class="btn-area">
  <navigator url="/page/navigate/navigate?title=navigate" hover-class="navigator-hover">跳转到新页面</navigator>
  <navigator url="../../redirect/redirect/redirect?title=redirect" open-type="redirect" hover-class="other-navigator-hover">在当前页打开</navigator>
  <navigator url="/page/index/index" open-type="switchTab" hover-class="other-navigator-hover">切换 Tab</navigator>
  <navigator target="miniProgram" open-type="navigate" app-id="" path="" extra-data="" version="release">打开绑定的小程序</navigator>
</view>
```

### 页面栈（路由记录）

#### 解释

> 页面栈：**在小程序中，子页面的跳转通过路由的形式来控制，而其跳转的历史记录会以栈的形式存储起来，先进后出，一层一层向上叠加，以此来实现路由前进、回退的功能。页面栈最多能存储 10 层。**
>
> 解释：**`页面栈的入口是小程序的每个 tabBar 选项，每个 tabBar 页面各自独立维护一个页面栈，而规定 tabBar 选项最多有5个，所以一个小程序最多有 5 个页面栈。【如果没有 tabBar ，则默认以启动页为页面栈】页面栈是一个栈数组，是相对于子页面本身自己跳转的动作而进行新增/删除操作的。`**
>
> **`它，更像是一条流水线。相对于页面栈来说，小程序窗口可以说是一个被视图层叠的容器，每当子页面在切换显示/隐藏时，新的子页面视图会覆盖旧子页面视图窗口的上方，随之会在当前页面栈数组中添加新记录【此时第 1 页和第 2 页都处于同一条页面栈中】；`**
>
> **`在页面栈初始化之后，默认第 0 个元素为当前子页面（视图窗口最底层），而如果在当前页面进行了路由跳转操作，页面栈拥有了第二条记录之后，对应的小程序左上角就会出现返回按钮，效果等同于 navigateBack({ delta: 1 }) ，每当返回 1 页，则相应的会在窗口容器内干掉最上方即用户能看见的第一层，暴露下面一层。而页面栈最多能存储 10 层，这代表同一条线上的子页面最多能跳转 9 个子页面，视图窗口也最多只能叠加 10 层子页面`**
>
> - 类似于 Vue-Router 的管理机制，通过 `push`、`pop` 等操作来管理路由记录。
>
> ![](media/子页面、页面栈、视图窗口容器的关系.jpg)

#### 出/入栈表现形式

- **`初始化` => `新页面入栈`**
- **`打开新页面` => `新页面入栈`**
- **`页面重定向` => `当前页面出栈、新页面入栈`**
- **`页面返回` => `页面不断出栈，直到目标返回页`**
- **`Tab 切换` => `页面全部出栈、只留下当前 Tab 页面`**
- **`重加载` => `页面全部出栈，只留下新的页面`**

注：

- **在同一个 `tabBar` 页面栈中，跳转使用 `wx.navigateTo()`，不同页面栈则使用 `wx.reLaunch()`**。
- **不同 `tabBar` 页面栈切换时，上一个页面并不会被销毁，而是缓存起来**

#### getCurrentPages()

作用：**获取当前页面栈。数组中第一个元素为首页，最后一个元素为当前页面的实例对象**。小程序中页面栈最多十层。

```javascript
Page({
    data: {},
    onLoad(){
        console.log(getCurrentPages()) // [Yi]
    }
})
```

##### 注意事项

- **不要尝试修改页面栈，会导致路由以及页面状态错误。**
- 不要在 `App.onLaunch` 的时候调用 `getCurrentPages()`，此时 `page` 还没有生成。

#### 页面栈记录流向示例

> 假设有 3 个子页面 `demo`、`demo2`、`demo3`，其中 `demo` 和 `demo2` 中调用 `navigateTo()` 方法跳转到下一层，`demo3` 页面则调用 `navigateBack()` 方法返回到 `demo2` 子页面，现在来看页面栈的记录过程：
>
> 流程如图：
>
> ![](media/子页面、页面栈、视图窗口容器的关系.jpg)
>
> > `app.json`：
> >
> > ```json
> > {
> >  "entryPagePath": "pages/index/index",
> >  "pages": [
> >   "pages/index/index",
> >   "pages/demo/demo",
> >   "pages/demo/demo2/demo2",
> >   "pages/demo/demo2/demo3/demo3"
> >  ],
> > }
> > ```
> >
> > > demo 子页面：
> > >
> > > `demo.wxml`：
> > >
> > > ```html
> > > <view class="demo">
> > > <button bindtap="navigateTo">navigateTo</button>
> > > </view>
> > > ```
> > >
> > > `demo.js`：
> > >
> > > ```javascript
> > > Page({
> > > onLoad(){
> > >    console.log('demo',getCurrentPages()) // demo [Yi]
> > > },
> > > navigateTo(){
> > >  this.router.navigateTo({
> > >    url: '/pages/demo/demo2/demo2',
> > >  })
> > > }
> > > })
> > > ```
> >
> > > demo2 子页面：
> > >
> > > `demo2.wxml`：
> > >
> > > ```html
> > > <button bindtap="navigateTo">navigateTo</button>
> > > ```
> > >
> > > `demo2.js`：
> > >
> > > ```js
> > > // pages/demo/demo2/demo2.js
> > > Page({
> > > onLoad(query) {
> > >  console.log('demo2',getCurrentPages()) // demo2 [Yi, Yi]
> > > },
> > > navigateTo(){
> > >  this.router.navigateTo({
> > >    url: '/pages/demo/demo2/demo3/demo3?id=1&behavior=index',
> > >  })
> > > }
> > > })
> > > ```
> >
> > > demo3 子页面：
> > >
> > > `demo3.wxml`：
> > >
> > > ```html
> > > <button bindtap="navigateBack">navigateBack</button>
> > > ```
> > >
> > > `demo3.js`
> > >
> > > ```javascript
> > > // pages/demo/demo2/demo3/demo3.js
> > > Page({
> > > onLoad(query) {
> > >  console.log(query) // {id: "1", behavior: "index"}
> > >  console.log('demo3',getCurrentPages()) // demo3 (3) [Yi, Yi, Yi]
> > > },
> > > navigateBack(){
> > >  this.router.navigateBack({
> > >    delta: 1
> > >  })
> > > }
> > > })
> > > ```

#### route 路由路径

作用：**返回当前子页面的路由路径字符串。**一般为**注册路径**。

```javascript
Page({
    data: {},
    onLoad(){
        console.log(this.route) // pages/demo/demo2/demo2
    }
})
```

### 页面路由通信

小程序提供了 `EventChannel` 对象**可以通过 `navigateTo()` 方法在双方页面之间建立数据交互通道**。

注：**只有 `navigateTo()` 方法植入了 EventChannel 对象，可以使用路由通信操作。**

#### EventChannel 对象

这是一个事件交互对象，可以**在路由跳转过程中建立通信通道，用来注册事件监听器、派发事件 实现路由通信操作**。

页面之间路由通信有 2 个场景

##### 当前页 -> 跳转目标页面

**当一个页面通过 `navigateTo()` 方法跳转到另一个页面时，可为当前页注册一个事件监听器， 并接收跳转目标页面传递过来的数据。**

###### `当前页`

- **`navigateTo()` 方法提供了 `events` 选项用来为当前页注册监听事件，并定义一个 `data`形参来接收被跳转页面传递过来的数据** 。

```javascript
Page({
  data: {},
  jump() {
    wx.navigateTo({
      url: "/pages/routerHandle/routerTarget/routerOrigin?key=value",
      // 为跳转目标页面监听一个 change 事件
      events: {
        change(data) {
          //  emit() 事件触发之后传递过来的数据
          console.log("change 事件触发了，跳转目标页面传递的数据", data); // {key: "custom-target"}
        },
      }
    });
  },
});
```

###### `跳转目标页面`

- **`跳转目标页面` 可通过 `this.getOpenerEventChannel()` 获取页面的事件通信对象，并调用 `emit()` 方法传入事件名来触发上一页监听的事件并传递数据过去。**

```javascript
Page({
  data: {},
  onLoad(query) {
    console.log(query); // {key: "value"}

    // 事件触发，向上一页传递数据
    const eventChannel = this.getOpenerEventChannel(); // 获取 eventChannel 路由事件通信对象

    eventChannel.emit("change", { key: "custom-target" }); // 触发上一个注册的 change 监听事件，并传递数据
  },
});
```

##### 跳转目标页面 -> 当前页

跳转目标页面也可以注册一个事件，当前页可传递数据到跳转目标页面去。

###### `跳转目标页面`

**跳转目标页面可通过获取 `EventChannel` 对象，并调用对应的方法注册监听事件，根据不同的方法，监听事件会有不同的行为**：

- **`on(name,callbak)`：跳转目标页面注册一个持续监听事件，指定事件名与回调函数，并定义 `data` 形参来接收其他页面路由跳转时传递过来的数据。**
  - **需通过 `off()` 手动销毁。**

注：**`on()` 方法，当页面每跳转一次都会触发一次此事件。**

```javascript
Page({
  data: {},
  onLoad(query) {
    console.log(query); // {key: "value"}
    // 事件触发，向上一页传递数据
    const eventChannel = this.getOpenerEventChannel(); // 获取 eventChannel 路由事件通信对象

    // 页面注册监听事件
    eventChannel.on("targetChange", (data) => {
      console.log("上一页传递过来的数据：", data);
    });
  },
});
```

- **`once(name,callback)`：作用与 `on()` 一致，只是触发一次便销毁，之后跳转便不会再触发。**
  - **需通过 `off()` 手动销毁。**

> EventChannel.once实际是借鉴addEventListener的once参数，表示事件处理函数在添加之后最多只调用一次，但这里emit时前一个页面在navigateTo的success中使用的，大部分情况是不会重复emit事件的。假设在A页面的emit中使用setInterval或其他方式重复触发事件，在B页面的once中的函数只响应第一次触发并执行。

```javascript
Page({
  data: {},
  onLoad(query) {
    console.log(query); // {key: "value"}
    // 事件触发，向上一页传递数据
    const eventChannel = this.getOpenerEventChannel(); // 获取 eventChannel 路由事件通信对象

    // 页面注册监听事件，只会触发一次
    eventChannel.once("targetChange", (data) => {
      console.log("上一页传递过来的数据：", data);
    });
  },
});
```

- **`off(name,callbak)`：传入指定当前页注册的监听事件的事件名并销毁，若不传入事件名，则销毁全部监听事件。**

```java
Page({
  data: {},
  onLoad(query) {
    console.log(query); // {key: "value"}
    // 事件触发，向上一页传递数据
    const eventChannel = this.getOpenerEventChannel(); // 获取 eventChannel 路由事件通信对象

    // 页面注册监听事件，只会触发一次
    eventChannel.once("targetChange", (data) => {
      console.log("上一页传递过来的数据：", data);
    });
      
    eventChannel.off("targetChange"); // 移除 targetChange 事件
  },
});
```

###### `当前页`

**当前页通过 `navigateTo()` 方法跳转到指定页面之后，在其 `success()` 成功回调中的 `res` 形参会多出一个 `eventChannel` 对象，可用来定义、触发事件。**

```javascript
Page({
  data: {},
  jump() {
    wx.navigateTo({
      url: "/pages/routerHandle/routerTarget/routerOrigin?key=value",
      success(res) {
        // 路由跳转成功后，触发目标跳转页面监听的事件并传递数据
        res.eventChannel.emit("targetChange", { key: "value" });
      },
    });
  },
});

```

### 页面通信方式

此下来对小程序页面之间的通信方式做个总结，小程序页面通信的方式主要有以下几种：

#### url 路由跳转传参 

- `navigateTo()` 方法跳转传参，被跳转页面通过 `onLoad()` 、`onLuanch()` 方法的 `query` 形参接收： 

传参：

```javascript
wx.navigateTo({
   //可以使用反引号，用${}的形式，里面可以写入js表达式
   url: `/pages/index/index?id=${id}`,
})
```

接收：

```javascript
onLoad: function (options) {
  //接收参数
  console.log(options.id); //打印上一页面传递的id值
},
```

#### eventChannel 通道传参

- `EventChannel` 对象为跳转页面与当前页建立一条通信通道，支持注册/触发监听事件：

```javascript
jumpChannel() {
    let that = this
    console.log('jumpChannel','111111111111111111111');
    wx.navigateTo({
      url: '../eventB/eventB',
      events:{
        someEvent:function(data) { //从其他页面返回的参数
          console.log('jumpChannel',data)
          that.setData({
            channelTxt:data.data
          })
        }
      },
      success:function(res) {  //向下一个页面传参
        res.eventChannel.emit('channelA',{data: 'content from first page'})
      }
    })
  },
```

```javascript
tap() {
    event.pub('home','this is new content')
    const eventChannel = this.getOpenerEventChannel()
    eventChannel.emit('someEvent',{data:'back from second page '})
    wx.navigateBack({
      delta: -1,
    })
  },
 
  /**
   * 生命周期函数--监听页面加载
   */
  onLoad: function (options) {
    var that = this
    const eventChannel = this.getOpenerEventChannel()
    // eventChannel.emit('someEvent',{data:'back from second page '})
    eventChannel.on('channelA',function(data) {
      console.log('eventB',data)
      that.setData({
        content:data.data
      })
 
    })
  },
```

#### App 全局变量传值

- **`app.js` 定义的全局变量是被所有页面共享的，所以可通过 `getApp()` 获取到全局实例之后获取全局变量并处理**。

定义：

```javascript
App({
  
  globalData:{
    data:'',
  }
})
```

获取：

```javascript
const app = getApp()
Page({
  onLoad: function (options) {
    //将全局变量进行赋值
    app.globalData.data = '二级页面'
    console.log(app.globalData.value);  //打印 二级页面
  }
})
```

#### storage 缓存传值

```javascript
wx.setStorageSync('goods', '新页面') 
let value = wx.getStorageSync('goods')
console.log(value); //打印 新页面
```

### 路由监听

#### wx.onAppRoute()

**`wx` API 提供了 `wx.onAppRoute()` 方法来监听小程序页面路由的跳转**。放置在 `app.js` 中，即可启动监听。（文档里没有，但是可用）

```javascript
App({
    onLaunch(){
        wx.onAppRoute((res) => {
           this.globalData.currentPath = res.path;

           // res : {webviewId: 182, path: "pages/category/index", query: {…}, openType: "appLaunch", scene: 1001, …}
        });
    }
})
```

传参：

- `cb(res)`：接收一个回调函数
  - `res`：路由实例对象

## 生命周期

uni-app 小程序除了支持 Vue 生命周期之外，还支持小程序自身的生命周期，小程序生命周期分为应用级和页面级2部分。

### 流程图

![](media/生命周期时序图.png)

> 从上图可以看出，小程序的页面生命周期包含了小程序本身和 Vue 本身的 两种生命周期混杂执行，不同的生命周期具备不同的功能。

### 应用级

应用级的生命周期钩子编写在 `App.vue` 文件中，主要有以下几个钩子：

#### onLaunch 初始化完成

作用：**小程序初始化构建完成时触发，全局只会触发一次**。

> 当用户初次/重新-刷新/进入小程序，会调用 `onLaunch()` 生命周期函数

它会接收一个启动参数：`option`，主要有如下属性：

- **`path`：小程序的启动页路径**。如 `pages/index/index`
- **`scene`：启动小程序的场景值**。如 1011
- **`query`：初始化完成时传入的参数**
- ...

```html
<script>
	export default {
		onLaunch: function(options) {
			console.log('App Launch', options)
			// {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>
```

#### onShow 显示

作用：小程序启动，从后台打开时（不销毁）触发。

> **也可以在其他地方通过 `wx.onAppShow()` 方法绑定监听**

- 接收的参数与 `onLaunch()` 一致。

```javascript
<script>
	export default {
		onLaunch: function(options) {
			console.log('App Launch', options)
			// {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onShow: function(options) {
			console.log('App Show')
      // {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>
```

#### onHide 隐藏

作用：**小程序隐藏时触发。**(点击右上角关闭按钮)

```javascript
<script>
	export default {
		onLaunch: function(options) {
			console.log('App Launch', options)
			// {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onShow: function(options) {
			console.log('App Show')
      // {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onHide: function() {
			console.log('小程序隐藏了')
		}
	}
</script>
```

#### onError(error)

作用：**小程序发生错误时触发。**

```javascript
<script>
	export default {
		onLaunch: function(options) {
			console.log('App Launch', options)
			// {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onShow: function(options) {
			console.log('App Show')
      // {path: "pages/index/index", query: {}, scene: 1001, referrerInfo: {}, mode: "default", …}
		},
		onHide: function() {
			console.log('小程序隐藏了')
		},
    onError: function(error) {
      console.log('小程序报错了，error:', error)
    }
	}
</script>
```

### 页面级

每个页面都会有一套属于自己的生命周期钩子。如下：

#### onLoad(query) 加载完成

作用：**子页面注册加载时触发，只会调用一次**。 ----> `created`

- **`query`：接收通过路由切换打开当前页面时传递过来的 router 路由参数**

```html
<template>
	<view class="content">
		<navigator :url="`/pages/logs/logs?${params}`">logs</navigator>
	</view>
</template>

<script>
	import qs from 'qs'
	export default {
		data() {
			return {
				params: ''
			}
		},
		onLoad(query) {
			this.params = qs.stringify({page: 'index', name: 'logsPage'})
		}
	}
</script>
```

```html
<script>
	export default {
		onLoad(query) {
			console.log('页面路由参数：', query) // 从上一层页面跳转时传递过来的参数：{page: "index", name: "logsPage"}
		},
	}
</script>
```

> 注：**`uni.redirectTo()` 方法的 `url` 参数是以文件路径来找到子页面路由的。后面可使用 `?key=value&key=xxx` 的形式来传递 `query `路由参数**。
>
> ```html
> <template>
> 	<view class="content">
> 		<button @click="toLogs">toLogs</button>
> 	</view>
> </template>
> 
> <script>
> 	import qs from 'qs'
> 	export default {
> 		data() {
> 			return {
> 				params: '?a=b&b=c'
> 			}
> 		},
> 		methods: {
> 			toLogs() {
> 				uni.redirectTo({
> 					url: '/pages/logs/logs' + this.params
> 				})
> 			}
> 		}
> 	}
> </script>
> ```

#### onReady() 渲染完成

作用：**页面初次渲染完成，可以进行数据交互时触发，子页面只会调用一次**。 ---> `mounted`

> **一般都是在 `onReady()` 方法中通过调用系统 API `uni.setNavigationBarTitle()` 方法来设置当前子页面的导航栏标题**。

- 只有当重新打开小程序的子页面时才会再次触发。

```html
<script>
	export default {
		data() {
			return {
				
			}
		},
		onLoad(query) {
			console.log('页面路由参数：', query) // 从上一层页面跳转时传递过来的参数：{page: "index", name: "logsPage"}
		},
		onReady() {
			uni.setNavigationBarTitle({ title: "我的日志" })
		},
		methods: {
			
		}
	}
</script>

```

#### onShow() 显示

作用：**页面显示时触发，可触发多次**。

注意：**tabBar 的页面会自动保存在内存中，所以在切换时只会触发 onShow 不会触发 onLoad。**

>  注：**与全局的 `onShow()` 作用类似。全局的 `onShow` 执行优先级更高。**

```html
<script>
	export default {
		data() {
			return {
			}
		},
		onShow() {
			console.log('页面显示了')
		}
	}
</script>
```

> 执行顺序：**`onLoad > onShow > onReady`**。

#### onHide() 隐藏

作用：**页面隐藏时触发，可触发多次**。（点击右上角关闭按钮）

> 注意：**如果全局和页面都同时定义了 `onHide()` 函数，且是在子页面关闭了小程序，那么只会执行全局的 `onHide()` 方法**。
>
> - **正常是在调用 `uni.navigateTo()` 或者底部 tab 切换子页面路由时，触发子页面的 `onHide()` 方法**。

```javascript
<script>
	export default {
		data() {
			return {
			}
		},
		onHide() {
			console.log('页面隐藏了')
		}
	}
</script>
```

#### onUnload() 页面卸载

作用：**当页面卸载时触发**。

- **通常为通过 `wx.redirectTo()` 和 `wx.navigateBack()` 方法切换到其他页面时触发**。

```html
<script>
	export default {
		data() {
			return {
				
			}
		},
		onUnload() {
			console.log('页面被卸载了')
		}
	}
</script>
```

#### 其他事件

##### onPullDownRefresh()

作用：**监听用户下拉刷新事件**。

注：**必须在`pages.json`全局配置中设置 `enablePullDownRefresh: true`才会生效**。

`pages.json`：

```javascript
{
  //...
	"globalStyle": {
		"enablePullDownRefresh": true,
    "onReachBottomDistance": 3000
	}
  //...
}
```

`index.vue`：

```html
<script>
	export default {
		data() {
			return {
			}
		},
		onPullDownRefresh() {
			console.log('用户下拉刷新了页面')
		}
	}
</script>
```

###### 手动下拉刷新 api

**可通过 `uni.startPullDownRefresh()` 来自动调用下拉刷新动作，与用户手动操作一致。当数据处理完之后，再调用 `stopPullDownRefresh()` 停止下拉刷新动作**。

```html
<template>
	<view class="content">
		<button @click="pullRefresh">pullRefresh</button>
	</view>
</template>

<script>
	export default {
		onPullDownRefresh() {
			console.log('用户下拉刷新了页面')
		},
		methods: {
			pullRefresh() {
				// 开始手动下拉刷新
				uni.startPullDownRefresh({
					success: () => {
						console.log('下拉刷新成功')
					},
					fail: () => {
						console.log('下拉刷新失败')
					},
					complete: () => {
						console.log('下拉刷新完成')
						setTimeout(() => {
							this.stopPullRefresh()
						}, 2000)
					}
				})
			},
			stopPullRefresh() {
				// 停止下拉刷新动作
				uni.stopPullDownRefresh()
			}
		}
	}
</script>
```

##### onReachBottom()

作用：**监听用户滑动触底事件**。

注：**页面必须设定高度，且不能设置`overflow: scroll`，否则不会触发**。

```html
<template>
	<view class="content">
		<view style="height: 1000rpx"></view>
	</view>
</template>

<script>
	export default {
		onReachBottom() {
			console.log('页面滑动到底了')
		}
	}
</script>
```

##### onPageScroll(distance)

作用：**监听页面滚动事件**。

- 接收一个 `distance` 参数，**包含 `scrollTop` 值，表示为滚动条距离页面顶部的偏移值 (px)**

```html
<template>
	<view class="content">
		<view style="height: 1000rpx"></view>
	</view>
</template>

<script>
	export default {
		onPageScroll(e) {
			console.log('页面滚动中...', e) // {scrollTop: 103}
		}
	}
</script>
```

注：建议需要的时候为子页面再定义此方法，不要定义空方法，另外，避免在 `onPageScroll()` 事件中频繁通过修改数据，否则会影响通信消耗。

#### 转发页面事件监听

小程序可通过内部提供的 API 接口来自定义转发给聊天好友、朋友圈、收藏等操作，这一系列操作都会被页面的事件监听并触发。

##### onShareAppMessage() 转发聊天好友

作用：**监听页面内 `<button open-type="share">` 和右上角的转发按钮触发的转发页面行为，并自定义转发卡片展示的内容。**

注：**只有当页面中定义了 `onShareAppMessage()` 监听事件，页面右上角才会出现 `转发` 按钮，否则不出现。**

###### 接收参数

> - **`from`：转发行为事件来源**
>   - **`button`：页面内转发按钮**
>   - **`menu`：右上角转发菜单**
> - **`target`：触发转发行为的 `button` 元素，若是右上角转发菜单触发则为 `undefined`**
> - **`webViewUrl`：页面中包含[web-view](https://developers.weixin.qq.com/miniprogram/dev/component/web-view.html)组件时，返回当前[web-view](https://developers.weixin.qq.com/miniprogram/dev/component/web-view.html)的url**

###### 自定义内容参数

> `onShareAppMessage()` 事件需返回一个 Object 对象，作为转发页面的自定义填充内容。
>
> 可定义如下参数：
>
> - **`title`：转发卡片标题**
>
> - **`path`：转发的页面路径**
>
> - **`imageUrl`：转发卡片封面图片**
>
>   > 注：若不指定 `imageUrl` 自定义转发图片的话，默认会取当前页面高度 80% 的图像作为转发图片。
>
> - **`promise`：若有 `promise` ，则优先使用 `promise` 返回的自定义转发内容，会覆盖根选项的 `title`、`path`、`imageUrl` 参数。**
>
>   - **而如果过了指定 `ms` 时间，还没有 `resolve()` 返回自定义内容，再使用上面的参数内容**

```javascript
Page({
  onShareAppMessage(from, target, webViewUrl) {
    console.log(from, target, webViewUrl); // {from: "button", target: {…}} undefined undefined
    const route = this.route; // 转发当前的页面路径
    return {
      title: "分享的测试页面",
      path: route,
      imageUrl:
        "https://i0.hdslb.com/bfs/face/a71b4dd6647ddf0c813bcf74e062edab9224cb0e.jpg@240w_240h_1c_1s.webp",
    };
  },
})
```

![](media/share 转发聊天好友-2819401.png)

##### onShareTimeline() 转发朋友圈

作用：**监听页面内右上角的转发朋友圈按钮触发的事件行为，并自定义转发朋友圈卡片展示的内容。**

注：**只有当页面中定义了 `onShareTimeline()` 监听事件，页面右上角才会出现 `转发朋友圈` 按钮，否则不出现。**

###### 自定义内容参数

> `onShareTimeline()` 事件需返回一个 Object 对象，作为转发页面的自定义填充内容。
>
> 可定义如下参数：
>
> - **`title`：转发卡片标题**
>
> - **`query`：转发的页面参数**
>
> - **`imageUrl`：转发卡片封面图片**
>
>   > 注：若不指定 `imageUrl` 自定义转发图片的话，默认会取当前页面高度 80% 的图像作为转发图片。

```javascript
Page({
  onShareTimeline() {
    return {
      title: "title",
      query: "id=1&name=query",
      imageUrl: "/assets/images/demo1.webp",
    };
  },
})
```

![](media/share 转发朋友圈.png)

##### onAddToFavorites() 收藏

作用：**监听页面内右上角的收藏按钮触发的事件行为，并自定义我的收藏卡片展示的内容。**

注：**只有当页面中定义了 `onAddToFavorites()` 监听事件，页面右上角才会出现 `收藏` 按钮，否则不出现。**

###### 自定义内容参数

> `onAddToFavorites()` 事件需返回一个 Object 对象，作为收藏的页面的自定义填充内容。
>
> 可定义如下参数：
>
> - **`title`：我的收藏展示的卡片标题**
>
> - **`query`：收藏的页面参数**
>
> - **`imageUrl`：我的收藏展示的卡片封面图片**
>
>   > 注：若不指定 `imageUrl` 自定义转发图片的话，默认会取当前页面高度 80% 的图像作为转发图片。

```javascript
Page({
  onAddToFavorites() {
    return {
      title: "title",
      query: "id=1&name=query",
      imageUrl: "/assets/images/demo1.webp",
    };
  },
})
```

![](media/页面收藏.png)

## 内置组件

uniapp 与 微信小程序一样提供了很多类似的内置组件给予我们使用，让我们根据不同场景来选择不同的内置组件实现效果。

API 文档：https://uniapp.dcloud.net.cn/quickstart.html

### 容器组件

#### view 视图容器

作用：**类似于 `html`中的 `<div>`，用于包裹各种元素内容，本身没有特定含义**。

属性：

- **`hover-class`：指定按下去时的样式类**
- **`hover-stop-propagation`：指定是否阻止事件冒泡**
- **`hover-start-time`：按住后多久出现点击态**
- **`hover-stay-time`：手指松开后点击态保留时间**

```html
<view hover-class="boxHover" hover-stop-propagation>view容器</view>
```

#### swiper 轮播图

小程序提供了 `<swiper>` 和 `<swiper-item>` 两个组件来实现轮播图的效果。

##### \<swiper> 容器

作用：**轮播图视图容器。内部只可放置 `<swiper-item>` 组件。**

```html
<swiper>
	<siper-item></siper-item>
</swiper>
```

可定义如下属性：

###### 属性

- **` indicator-dots`：是否显示指示点**

- **` indicator-color`：指示点颜色**

- **` indicator-active-color`：当前激活的指示点颜色**

- **`autoplay`：是否自动轮播**

- **`current`：默认当前激活轮播项的 `index` 索引**

- **`interval`：自动轮播时间间隔**

- **`duration`：滑动动画时长**

- **`circular`：是否无缝滚动**

- **`vertical`：是否为纵向轮播。默认 横向**

- **`previous-margin`：前边距**

- **` next-margin`：后边距**

- **`display-multiple-items`：同时显示的 `swiper-item` 数量**

- **`easing-function`：动画类型**

  | **default**        | **默认缓动函数** |
  | ------------------ | ---------------- |
  | **linear**         | **线性动画**     |
  | **easeInCubic**    | **缓入动画**     |
  | **easeOutCubic**   | **缓出动画**     |
  | **easeInOutCubic** | **缓入缓出动画** |

- **`bindchange`：轮播项改变时触发事件**

- **`bindanimationfinish`：动画结束时触发事件**

##### \<swiper-item> 轮播项

###### 属性

- `item-id`：轮播项的唯一标识符

```html
<view class="home-container">
    <swiper autoplay circular interval="{{1000}}" indicator-dots indicator-color="#000" indicator-active-color="#fff" vertical>
        <block wx:for="{{swipers}}" wx:key="id" wx:key="id" wx:for-index="index" wx:for-item="swiper">
            <swiper-item>
                <image src="{{swiper.src}}" mode="center" />
            </swiper-item>
        </block>
    </swiper>
</view>
```

#### \<scroll-view> 滑动容器

描述：**可供用户滑动的可滚动视图区域。**内置滑动的组件元素。

语法：

```html
<scroll-view>
	<view>1</view>
	<view>2</view>
	<view>3</view>
	<view>4</view>
</scroll-view>
```

接收如下属性：

##### 属性

- **` scroll-x`：横向滑动**
- **`scroll-y`：纵向滑动**
- **`show-scrollbar`：是否显示滚动条，需同时开启 `enhanced `属性**
- **`enhanced`：启用 scroll-view 增强特性**
- **`enable-flex`：是否开启 flex 布局**

```html
<view class="home-container">
    <view>
        <!-- 滚动视图容器 scroll-x: 左右滚动-->
        <scroll-view scroll-x class="course-container" show-scrollbar enhanced>
            <view wx:for="{{course}}" wx:key="id" class="course-item">
                <image src="{{item.src}}" mode="center" />
            </view>
        </scroll-view>
    </view>
</view>
```

注意：**`<scroll-view>` 容器必须设定CSS `height` 固定高度，且必须设定不换行 `white-space: nowrap;`。**

### 文本组件

#### text 文本元素

作用：文本组件。用于包裹文本内容。

属性说明

| 属性名      | 类型    | 默认值 | 说明         | 平台差异说明           |
| :---------- | :------ | :----- | :----------- | :--------------------- |
| selectable  | Boolean | false  | 文本是否可选 |                        |
| user-select | Boolean | false  | 文本是否可选 | 微信小程序             |
| space       | String  |        | 显示连续空格 | 钉钉小程序不支持       |
| decode      | Boolean | false  | 是否解码     | 百度、钉钉小程序不支持 |

注：默认情况下， `text` 标签内的文本内容有多个空格时只会显示一个，需要开启 `space` 属性才可显示多个空格。

**space 值说明**

| 值   | 说明                   |
| :--- | :--------------------- |
| ensp | 中文字符空格一半大小   |
| emsp | 中文字符空格大小       |
| nbsp | 根据字体设置的空格大小 |

### 媒体组件

#### < image> 图片

支持如下属性：

##### src

描述：**图片资源地址（本地、网络）**

```xml
<image src="https://img0.baidu.com/it/u=3986194998,2377885&fm=253&fmt=auto&app=138&f=JPEG?w=500&h=889" />
```

##### webp

描述：**是否解析 `webp` 格式的图片地址，只支持 http// 网络地址**。

```xml
<image src="https://img0.baidu.com/it/u=3986194998,2377885&fm=253&fmt=auto&app=138&f=JPEG?w=500&h=889" webp />
```

##### lazy-load

描述：**是否开启图片懒加载**

```xml
<image src="https://img0.baidu.com/it/u=3986194998,2377885&fm=253&fmt=auto&app=138&f=JPEG?w=500&h=889" webp lazy-load />
```

##### show-menu-by-longpress

描述：**是否支持可长按图片打开分享给外部或识别图片中二维码的菜单项**。

```xml
<image src="/assets/images/qrCode.png" lazy-load show-menu-by-longpress />
```

![img](media/image 组件图片长按识别菜单.png)

##### mode*

**图片的显示模式，可根据配置项对图片进行图片裁剪、缩放显示**，用于图片的等比例、自适应宽高等效果。

> 注意：
>
> - **`<image>` 组件默认宽度320px、高度240px**
> - `<image>` 组件进行缩放时，计算出来的宽高可能带有小数，在不同webview内核下渲染可能会被抹去小数部分

###### 缩放：

- **`scaleToFill`：图片完全填充到父容器，不保证等比例宽高缩放。【默认】**

```xml
<image src="/assets/images/banner.png" mode="scaleToFill" />
```

![img](media/image 组件-scaleToFill.png)

- **`aspectFit`：图片等比例宽高缩放，能让图片整体显示出来【常用】**

```xml
<image src="/assets/images/car.png" mode="aspectFit" />
```

![img](media/image 组件-aspectFit.png)

- **`aspectFill`：图片等比例宽高缩放，只显示中间的短块，而不显示图片整体**

```xml
<image src="/assets/images/car.png" mode="aspectFill" />
```

![img](media/image 组件-aspectFill.png)

- **`widthFix`：组件宽度不变，高度随图片高度而自动变化**

```xml
<image src="/assets/images/car.png" mode="widthFix" />
```

![img](media/image 组件-widthFix.png)

- **`heightFix`：组件高度不变，宽度随图片宽度而自动变化**

```xml
<image src="/assets/images/car.png" mode="heightFix" />
```

![img](media/image 组件-heightFix.png)

###### 裁剪：

> **裁剪模式的图片不会进行缩放**

- **`top`：只显示图片的顶部区域**
- **`top left`：只显示图片的左上角区域**
- **`bottom`：只显示图片的底部区域**
- **`bottom left`：只显示图片的左下角区域**
- **`bottom right`：只显示图片的右下角区域**
- **`left`：只显示图片的左侧区域**
- **`right`：只显示图片的右侧区域**
- **`center`：只显示图片的中间区域**

![img](media/image 组件-裁剪模式.png)

##### 事件

###### binderror

作用：**当图片加载出错时触发。**

```js
<image src="/assets/images/banner.pn1" mode="top left" @error="imageError" />
imageError(error) {
  console.log(error.detail); // {errMsg: "GET /assets/images/banner.pn1 404 (Not Found)"}
}
```

###### bindload

作用：**当图片加载完成时触发，可通过 `res.detail` 获取图片的宽高参数。**

```js
<image src="/assets/images/banner.png" mode="top" @load="imageOnLoad" />
imageOnLoad(res) {
  console.log(res); // detail: {width: 204, height: 204}
}
```

#### < video > 视频组件

用于播放视频。

支持以下属性：

##### src

作用：视频地址。

##### object-fit

描述：**当视频播放时如何填充展示。**

##### 事件

##### play

描述：**当视频播放时触发**。

##### fullscreenchange

描述：**当视频进入全屏时触发。**

##### 示例

###### 自动全屏播放

> 实现过程：
>
> - 一个 `<image>` 图片用于展示视频封面，上传视频文件时，会返回 `thumb` 第一帧的图片，
> - 一个 `<video>` 组件用于全屏播放视频，可通过 `wx.createVideoContext("i_video", this)` 来创建指定 `id` 的 `<video>` 组件进行视频播放操作

```xml
<!-- vant 文件上传 -->
<div class="upload-preview">
  <view class="preview-img-box" v-for="{{videoFirstImageLocal}}" :key="index"
    :style="{width: `${previewImageWidth}px`};height: ${previewImageHeight}px;" :tap="playVideo">
    <image class="image cover" :src="item.url" :data-index="index" mode="aspectFit" />

    <image src="/assets/images/sleepiness/challenge/image-del-icon.png" class="dele-icon" :tap="deleteHandle"
      :data-index="index" mode="aspectFit" />
    <image class="image cover video-icon" src="/assets/images/sleepiness/bofang.png" mode="aspectFit" />
  </view>

  <van-uploader accept="video" result-type="file" :max-count="maxCount" preview-size="60px" :max-size="maxSize"
    :after-read="afterRead" v-if="videoFirstImageLocal.length < maxCount">
    <view class="uploader-item" hover-class="hover">
      <image class="image cover" src="/assets/images/sleepiness/challenge/uploader-icon.png" mode="aspectFit" />
    </view>
  </van-uploader>
</div>

<video id="i_video" style="width: 0;height:0" :src="form.videos[0].url" object-fit="fit" v-if="play" />
```

**注意：`<video>` 一定要设置 `width:0;height:0` ，否则会出现小窗口**

```
Component({
  options: {
    addGlobalClass: true,
  },
  data: {
    loading: false,
    play: false,
    videoFirstImageLocal: [], // 本地预览的视频第一帧地址
    form: {
      videos: [], //线上视频地址
    },
  },
  methods: {
    deleteHandle(e) {
      const { index } = e.currentTarget.dataset;
      const { videoFirstImageLocal } = this.data;
      const { videos } = this.data.form;
      videoFirstImageLocal.splice(index, 1);
      videos.splice(index, 1);
      this.setData({ videoFirstImageLocal, form: { videos } });
      this.triggerEvent("deleteVideo", { video: this.data.videos }); // 子组件删除图片之后，将新数组传递给父组件接收
    },
    afterRead({ detail }) {
      const { file } = detail;
      wx.hideToast({
        noConflict: true,
      });

      wx.showLoading({
        title: "上传中...",
      });

      let timer = setTimeout(() => {
        const { videoFirstImageLocal } = this.data;
        const { videos } = this.data.form;
        videoFirstImageLocal.push({ url: file.thumb });
        videos.push({ url: file.url });
        this.setData({ videoFirstImageLocal, form: { videos } });
        clearTimeout(timer);
        wx.hideLoading();
      }, 500);

      this.triggerEvent("uploadVideo", { video: this.data.form.videos }); // 子组件上传图片之后，将新数组传递给父组件接收

      // wx.uploadFile({
      //   url: "https://example.weixin.qq.com/upload", // 仅为示例，非真实的接口地址
      //   filePath: file.url,
      //   name: "file",
      //   success(res) {
      //     const { photosLocal } = this.data;
      //     photosLocal.push(file.url);
      //     this.setData({ photosLocal });
      //   },
      //   fail(err) {
      //     console.log("err", err);
      //   },
      // });
    },
    // 开始播放视频（自动全屏）
    playVideo() {
      this.setData({ play: true });
      this.videoContext = wx.createVideoContext("i_video", this);
      this.videoContext.requestFullScreen({
        direction: 0,
      });
      this.videoContext.play();
      // this.videoContext.exitFullScreen(); //退出全屏
    },
  },
});
```

### button* 组件

描述：`<button>` 组件在小程序中的功能有很多，根据属性来决定大概划分为表单内和微信开放能力两种。

#### 基本属性

如下表：

| 属性名                       | 描述                           | 取值                                                         | 默认值       |
| ---------------------------- | ------------------------------ | ------------------------------------------------------------ | ------------ |
| **`size`**                   | **按钮的大小**                 | **- `default`：默认大小<br />- `mini`：小尺寸**              | default      |
| **`type`**                   | **按钮样式类型**               | **- `primary`：正常（绿色）<br />- `default`：默认（白色）<br />- `warn`：错误（红色）** | default      |
| **`plain`**                  | **背景是否透明，镂空**         | [true\|false]                                                | false        |
| **`disabled`**               | **按钮是否禁用**               | [true\|false]                                                | false        |
| **`loading`**                | **是否为加载中**               | [true\|false]                                                | false        |
| **` hover-class`**           | **点击时的样式类**             | **- `''`：自定义样式类<br />-  `button-hover`：默认点击态类<br />- `none`：没有点击态** | button-hover |
| **`hover-stop-propagation`** | **是否阻止父元素也出现点击态** | [true\|false]                                                |              |
| **` hover-start-time`**      | **按住后多久出现点击态**       | ms                                                           | 20           |
| **` hover-stay-time`**       | **手指松开后点击态保留时间**   | ms                                                           | 70           |
| **`lang`**                   | **指定返回用户信息的语言**     | **- `en`：英文<br />- `zh_CN`：简体中文<br />- `zh_TW`：繁体中文** | en           |

#### form-type 表单能力

- **`form-type`：用于在 `<form>` 表单内，通过 `form-type` 属性可指定`<button>` 点击时的功能。**

注意：**`<button>` 和 `<form>`必须在同一个页面/组件中才会生效，否则 `form-type` 无效** 

****

##### submit

> **若使用 `<button>` 进行表单提交时，需要在 `<input>` 等输入控件中添加 `name` 属性作为 `key`。**

作用：**表单提交动作，触发 `<form>`表单组件的 `bindsubmit`事件。**  

```html
<form bindsubmit="submit">
  <input name="input" type="text" value="{{form.value}}" placeholder="请输入" />
  <button loading="{{loading}}" form-type="submit" type="primary">提交</button>
</form>
```

##### reset

作用：**表单重置动作，触发 `<form>`表单组件的 `bindreset`事件。**

```html
<form bindreset="reset">
  <button  form-type="reset" type="primary">提交</button>
</form>
```

#### open-type 开放能力

描述：**微信系统向小程序的 `<button>` 植入了一系列调起设备中微信系统的本地接口，由`open-type` 属性来定义并触发。**

##### 获取用户信息

> *已废除，后期被 `wx.getUserProfile()` 方法替换，区别在于 `getUserInfo` 接口不会弹出授权窗口。*

###### getUserInfo 接口

```html
<button type="primary" open-type="getUserInfo" bindgetuserinfo="getUserInfoHandle">获取用户信息</button>
```

###### bindgetuserinfo 事件

作用：**当 `<button open-type="getUserInfo">`  点击时触发，获取用户信息，由  `event.detail` 属性接收。**

```javascript
Page({
  getUserInfoHandle(e) {
    console.log(e.detail); 
    // {errMsg: "getUserInfo:ok", rawData: "{"nickName":"微信用户","gender":0,"language":"","city"…GKSyXwibcPq4BWmiaIGu...
  },
})
```

返回值：

- `encryptedData`：包括敏感数据在内的完整用户信息的加密数据
- `signature`：使用 sha1( rawData + sessionkey ) 得到字符串，用于校验用户信息
- `iv`：加密算法的初始向量
- `errMsg`：操作信息
- **`rawData`：不包括敏感信息的原始数据字符串，用于计算签名**
- **`userInfo`：用户信息**
  - **`avatarUrl`：用户头像**
  - **`language`：使用的语言**
  - **`nickName`：用户昵称**
  - **`gender`：性别【0：未知，1：男，2：女】**
  - **`country`：用户所在国家**
  - **`province`：用户所在省份**
  - **`city`：用户所在城市**

##### 获取用户头像

> *等价于 `<open-data type="userAvatarUrl">` ，区别在于一个是 `<open-data>` 是获取后渲染到页面上，`chooseAvatar` 接口是返回 JS 数据。*

###### chooseAvatar 接口

> 会出现选择头像窗口。

```html
<button open-type="chooseAvatar" bindchooseavatar="chooseAvatarHandle">获取用户头像</button>
```

![](media/chooseAvatar 接口.png)

###### bindchooseavatar 事件

作用：**当 `<button open-type="chooseAvatar">`  点击时触发，获取用户信息，由  `event.detail` 属性接收。**

```javascript
Page({
  chooseAvatarHandle(e) {
    console.log(e.detail); // {avatarUrl: "http://tmp/qZ7ONPsN9iSdb100879c0ec31cf89a564986cf720986.jpeg"}
  },
})
```

##### 网页反馈

###### feedback 接口

作用：**打开微信反馈网页。**

```html
<button open-type="feedback">打开意见反馈页</button>
```

##### 授权设置页

###### openSetting 接口

作用：**打开微信授权设置页面。**

```html
<button open-type="openSetting" bindopensetting="openSettingHandle">打开微信授权设置页</button>
```

![](media/openSetting 微信授权设置页.png)

###### bindopensetting 事件

作用：**当 `<button open-type="openSetting">`  点击时触发，获取用户信息，由  `event.detail` 属性接收`用户已授权的设置`。**

```javascript
Page({
   openSettingHandle(e) {
    console.log(e.detail.authSetting); // {} 用户已授权的设置
  },
})
```

##### 获取用户手机号

###### getPhoneNumber 接口

作用：**调起授权手机号页面，获取用户绑定的手机号。**

```html
<button open-type="getPhoneNumber" bindgetphonenumber="getPhoneNumberHandle">获取用户手机号</button>
```

![](media/openSetting 微信授权设置页.png)

###### bindgetphonenumber 事件

作用：**当 `<button open-type="getPhoneNumber">`  点击时触发，由  `event.detail` 属性接收`用户已授权的手机号`。**

```javascript
Page({
   getPhoneNumberHandle(e) {
    console.log(e.detail); // {} 用户已授权的设置
  },
})
```

> `getPhoneNumber` 接口会将用户的手机号进行加密，可自行通过 `iv` 偏移量进行解密。
>
> ```javascript
> {
> code: "57d0a0514cf4667b043081e24564e2f72f694d0259a79d1de0decb5f1bc9c2ca",
> encryptedData: "+togBJ1MpyCl5Mvd0GOV0PwyugP4O8m7F5/XWIQq6I7/Bi6q+/9Hv2kw7gGJc126xUWD9UYP2nXaLULOVLfDDeNbkjEvT+8dnY9sFyYEB+2Y2TESEBCgDqdnLdWxVdMt/ZIb0iccQU75qxIi4ee/PXdxVxvv9PHiaY8WYDFWFZzHp0kP//SQgHtXVkIdK9+MECnKBUPpSopLwno1oecd3A==",
> errMsg: "getPhoneNumber:ok",
> iv: "D4j1iqe961jMMuc/z0EMwg=="
> }
> ```

##### 转发

###### share

作用：**将当前页面及相关信息转发给聊天好友。**

- **会触发页面定义的 `onShareAppMessage()` 事件，并自定义转发内容。**

```html
<button open-type="getPhoneNumber">获取用户手机号</button>
```

###### onShareAppMessage()

作用：**监听页面内 `<button open-type="share">` 和右上角的转发按钮触发的转发页面行为，并自定义转发卡片展示的内容。**

注：**只有当页面中定义了 `onShareAppMessage()` 监听事件，页面右上角才会出现 `转发` 按钮，否则不出现。**

- 接收参数：

> - **`from`：转发行为事件来源**
>   - **`button`：页面内转发按钮**
>   - **`menu`：右上角转发菜单**
> - **`target`：触发转发行为的 `button` 元素，若是右上角转发菜单触发则为 `undefined`**
> - **`webViewUrl`：页面中包含[web-view](https://developers.weixin.qq.com/miniprogram/dev/component/web-view.html)组件时，返回当前[web-view](https://developers.weixin.qq.com/miniprogram/dev/component/web-view.html)的url**

- 自定义内容参数：

> `onShareAppMessage()` 事件需返回一个 Object 对象，作为转发页面的自定义填充内容。
>
> 可定义如下参数：
>
> - **`title`：转发卡片标题**
>
> - **`path`：转发的页面路径**
>
> - **`imageUrl`：转发卡片封面图片**
>
>   > 注：若不指定 `imageUrl` 自定义转发图片的话，默认会取当前页面高度 80% 的图像作为转发图片。
>
> - **`promise`：若有 `promise` ，则优先使用 `promise` 返回的自定义转发内容，会覆盖根选项的 `title`、`path`、`imageUrl` 参数。**
>
>   - **而如果过了指定 `ms` 时间，还没有 `resolve()` 返回自定义内容，再使用上面的参数内容**

```javascript
Page({
  onShareAppMessage(from, target, webViewUrl) {
    console.log(from, target, webViewUrl); // {from: "button", target: {…}} undefined undefined
    const route = this.route; // 转发当前的页面路径
    return {
      title: "分享的测试页面",
      path: route,
      imageUrl:
        "https://i0.hdslb.com/bfs/face/a71b4dd6647ddf0c813bcf74e062edab9224cb0e.jpg@240w_240h_1c_1s.webp",
    };
  },
})
```

![](media/share 转发聊天好友.png)

## uni 系统 API

微信客户端在小程序系统中内置了 `wx` 对象，可直接调用 `wx.xxx()` 来获取微信原生能力的 API，例如微信登录、微信支付、地理位置获取等等。

详细文档：https://developers.weixin.qq.com/miniprogram/dev/api/

### 基础

#### wx.canIUse()

作用：**判断指定小程序的API、回调函数、参数、组件是否在当前 JS Core 的版本库可用。用于低版本兼容处理**

##### 语法

```
const hasApi = wx.canIUse('${API}.${method}.${param}.${option}') // 判断某个API的方法的参数的属性是否可用

const hasOption = wx.canIUse('${component}.${attribute}.${option}') // 判断某个组件的属性的选项是否可用
```

##### 参数说明

- **`${API}`：API 的名称**
- **`${method}`：API 的调用方式。取值（`return|success|object|callback`）**
- **`${param}`：参数或返回值**
- **`${option}`：参数的可选值或返回值的属性**
- **`${component}`：组件名字**
- **`${attribute}`：组件的属性**
- **`${option}`：组件属性的可选项**

##### 示例

```
// 内置对象相关
console.log(wx.canIUse("env")); // 判断wx对象的属性

// wx API 相关
console.log(wx.canIUse("setStorage")); // 判断 wx API
console.log(wx.canIUse("showToast.object.image")); // 判断 API 的参数

// 组件相关
console.log(wx.canIUse("button")); // 判断组件
console.log(wx.canIUse("button.plain")); // 判断组件的属性
console.log(wx.canIUse("swiper.easing-function.default")); // 判断组件属性的可选项
```

### 交互反馈

#### toast 提示框

##### wx.showToast(option)

作用：**显示微信提示框**。

```
wx.showToast({
    title: '',
    icon: '',
    duration: 2000
})
```

###### 参数

- **`title`：提示框标题，最多 7 个文字**
- **`icon`：提示框类型**
  - **`success`：成功**
  - **`error`：失败**
  - **`loading`：加载中**
  - **`none`：无状态**
- **`image`：自定义图标，会覆盖 `icon`**
- **`duration`：提示框显示的延迟时间**
- **`mask`：是否显示遮罩层**
- **`success`：调用成功回调函数**
- **`fail`：调用失败回调函数**
- **`complete`：提示框调用完成回调函数，无论成功/失败都会执行一次**

```
Page({
    onLoad(){
        wx.showToast({
          title: '登录成功', // 标题【最多 7 个文字】
          icon: 'success', // toast 提示类型 【success|error|loading|none】
          duration: 1000, // 提示延迟时间
          image: '/assets/images/avatar@2x.png', // toast 提示框的图片，会覆盖 icon 属性
          mask: true, // 是否显示蒙层
          success: () => {
              console.log('提示成功之后的回调')
          },
          fail: () => {
              console.log('提示失败之后的回调')
          },
          complete: () => {
              console.log('提示完成回调，调用 成功/失败 都会执行一次')
          }
        })
    }
})
```

![img](media/toast 提示框.png)

##### wx.hideToast(option)

作用：**隐藏 toast 提示框**。

```
wx.hideToast({
    noConflict: false, // 是否取消 loading 和 toast 的混用
    success: () => {}, // 调用成功回调
    fail: () => {}, // 调用失败回调
    complete: () => {} // 调用完成回调
})
```

#### modal 模态框

##### wx.showModal(option)

作用：**显示微信模态确认框**。

###### 语法

```
Page({
    onShow(){
        wx.showModal({
          title: '请确认', // 模态框标题
          content: '是否退出？', // 模态框内容
          showCancel: true, // 是否显示取消按钮
          cancelText: '再想想', // 取消按钮文字
          cancelColor: '#cccccc', // 取消按钮文字颜色
          confirmText: '确定', // 确认按钮文字
          confirmColor: '#000000', // 确认按钮颜色  
          editable: true, // 是否显示输入框
          placeholderText: '请输入退出原因', // 输入框 placerholder 文本
          success: (res) => {
            // showModal() 方法调用成功回调函数
            let { content,confirm,cancel } = res
            /**
             * content: 当 editable: true 时，用户输入的文本内容
             * confirm: true,  用户点击了确定按钮
             * cancel: true, 用户点击了取消按钮
             */
            if(content) {
                console.log('用户退出的原因：',content)
            }
            if(confirm){
                console.log('用户点击了确定按钮')
            } else if (cancel){
                console.log('用户点击了取消按钮')
            }
          },
          fail: (error) => {
              // showModal() 方法调用失败回调函数
              console.log('出错了',error)
          },
          complete: (res) => {
            // 模态框调用完成执行一次
            let { content,confirm,cancel } = res
            console.log('调用完成')
          }
        })
    }
})
```

![img](media/modal 模态框.png)

#### loading 加载框

##### wx.showLoading(option)

作用：**显示加载框**。

```
wx.showLoading({
	title: '加载中...', // 加载框标题
	mask: true, // 是否显示遮罩层
	success: () => {
		console.log('调用成功回调')
	},
	fail: () => {},
	complete: () => {}
})
```

注意：**`wx.showToast()` 和 `wx.showLoading()` 只能同时调用一个。**

![img](media/loading 加载框.png)

##### wx.hideLoading(option)

作用：**隐藏加载框**。

```
wx.hideLoading({
    noConflict: false, // 是否取消 loading 和 toast 的混用
    success: () => {}, // 调用成功回调
    fail: () => {}, // 调用失败回调
    complete: () => {} // 调用完成回调
})
```

#### actionSheet 菜单项

##### wx.showActionSheet(option)

作用：**显示菜单选择框**。

```
wx.showActionSheet({
    alertText: '请选择', // 警告文案
    itemColor: '#000000', // 菜单项文字颜色
    itemList: ['男','女','未知'], // 菜单项
    success: (res) => { // 成功回调
        console.log(res)
    },
    fail: (error) => { // 失败回调
        console.log(error)
    },
    complete: (res) => { // 完成回调
        console.log(res)
    }
})
```

![img](media/actionSheet 菜单项.png)

#### 路由监听

##### wx.enableAlertBeforeUnload(option)

作用：**开启路由监听，当页面返回时触发监听**。

```
Page({
  onLoad(query) {
    wx.enableAlertBeforeUnload({
      message: "确认要退出吗？",
      success() {
        console.log('返回上一页');
      },
      fail() {
        console.log('取消返回上一页');
      },
      complete() {
        console.log("complete");
      },
    });
  }
})
```

操作：**当点击确定按钮时会返回上一页，点击取消按钮时则不会返回上一页。**

![img](media/beforeUnload 路由回退监听.png)

只有以下动作才会触发：

- 当页面处于小程序页面栈内非首页页面/最底层页
- 用户点击导航栏上的返回键
- 全屏模式下的自绘返回键
- Android 的系统返回键

注意：

- **不会拦截手势导航的滑动返回操作**
- **此功能不会拦截用户要退出小程序的行为**

##### wx.disableAlertBeforeUnload(option)

作用：**关闭小程序页面返回确认框。**

```
wx.disableAlertBeforeUnload({
    success(){
        console.log('关闭了路由监听器')
    },
    fail(){
        console.log('关闭失败')
    },
    complete(){
        console.log('调用完成')
    }
})
```



### 节点操作

#### wx.createSelectorQuery()

作用：**创建并返回节点查询的实例对象来调用节点查询的相关 API**。

##### select(query) 单节点

作用：**获取某个节点，并返回包含节点信息的 `NodeRef`对象** 。

```
const query = wx.createSelectorQuery()

const box = query.select('.box')
console.log(box) // lN {_selectorQuery: {…}, _component: null, _selector: ".box", _single: true}
```

##### in(this) 组件内指向

- **在自定义组件内，`select()` 需额外调用 `in(this)` 方法才能获取到，否则会返回 null。**

```
const query = wx.createSelectorQuery()

const box = query.in(this).select('.box')
console.log(box) // lN {_selectorQuery: {…}, _component: null, _selector: ".box", _single: true}
```

##### boundingClientRect(callback) 组件属性

作用：**返回由 `select() 或 selectAll()` 查找匹配到的节点实例属性。**

- **接收一个 `callback(result)` 回调函数，其中 `result` 包含了节点对象的属性**。如 `width、height、bottom、top` 等...

```
const query = wx.createSelectorQuery()

const box = query.select('.box').boundingClientRect((result) => {
    console.log(result)
    // {id: "colorPicker", dataset: {…}, left: 58.20000076293945, right: 356.20000076293945, top: 0, …}
})
```

##### selectAll(query) 所有节点

作用：**查找并返回匹配的 `NodeRef` 节点对象数组**

```
const query = wx.createSelectorQuery()

const box = query.selectAll('.box')
console.log(box) // lN {_selectorQuery: {…}, _component: null, _selector: ".box", _single: true}
```

##### exec(callback) 并行执行

描述：**当使用 `selectAll()` 来找到多个节点时，为了保证执行同步，需通过 `exec()` 方法来接收最后匹配并解析到的所有节点实例属性。**

```
const query = wx.createSelectorQuery()

query.select('.box').boundingClientRect().exec((result) => {
    console.log(result)
    // [{id: "colorPicker", dataset: {…}, left: 58.20000076293945, right: 356.20000076293945, top: 0, …}...]
})
```

### 小程序相关

#### 获取小程序账号信息

##### wx.getAccountInfoSync()

作用：**获取当前小程序账号信息**

返回值：

- **`miniProgram`：**
  - **`appId`：小程序 appId**
  - **`envVersion`：小程序版本**
    - **`develop`：开发版本**
    - **`trial`：体验版**
    - **`release`：正式版**
  - **`version`：线上小程序版本号**
- **`plugin`：插件账号信息**
  - **`appId`：插件 appId**
  - **`version`：插件版本号**

```
const accountInfo = wx.getAccountInfoSync()

console.log(accountInfo)
// miniProgram: {appId: "wx3cd7c6a02bb762d4", envVersion: "develop", version: ""}
```

### 用户信息

#### wx.getUserProfile()

作用：**弹出信息授权窗口，返回用户的微信账号信息。**

> 注：**此接口用来替代 `wx.getUserInfo()` 接口，后者目前仅返回匿名个人信息。**

##### 语法

- **`desc`：获取账号信息的用途描述。（不超过 30 个字符）**
- **`lang`：显示用户信息使用的语言**
  - **`en`：英文**
  - **`zh_CN`：简体中文**
  - **`zh_TW`：繁体中文**
- **`success`： 接口调用成功回调**
- **`fail`：接口调用失败回调**
- **`complete`：接口调用完成回调**

```
wx.getUserProfile({
    desc: '调试',
    lang: 'zh_CN',
    success(info){
        // info: 用户个人信息
    }
})
```

![img](media/个人信息授权窗口.png)

##### 返回值

- `cloudID`：敏感数据对应的云 ID，开通[云开发](https://developers.weixin.qq.com/miniprogram/dev/wxcloud/basis/getting-started.html)的小程序才会返回，可通过云调用直接获取开放数据
- `encryptedData`：包括敏感数据在内的完整用户信息的加密数据
- `signature`：使用 sha1( rawData + sessionkey ) 得到字符串，用于校验用户信息
- `iv`：加密算法的初始向量
- `errMsg`：操作信息
- **`rawData`：不包括敏感信息的原始数据字符串，用于计算签名**
- **`userInfo`：用户信息**
  - **`avatarUrl`：用户头像**
  - **`language`：使用的语言**
  - **`nickName`：用户昵称**
  - **`gender`：性别【0：未知，1：男，2：女】**
  - **`country`：用户所在国家**
  - **`province`：用户所在省份**
  - **`city`：用户所在城市**

```
wx.getUserProfile({
  desc: "调试",
  lang: "en",
  success: (res) => {
    console.log("微信用户信息", res);
    this.setData({
      avatar: res.userInfo.avatarUrl,
      nickName: res.userInfo.nickName,
    });
  }
});
```

### 发起网络请求

#### wx.request(option)

作用：**小程序向服务器发起网络请求**。

##### 参数

- **`url`：请求服务器接口地址**

  > 小程序规定，`url` 必须为 `HTTPS`  协议的服务器接口地址，且 `wx.request` 请求的域名需要在小程序管理平台进行配置

- **`data`：请求参数，可以是 `String |  Object | ArrayBuffer`类型**

  > 注：`data` 参数的取值：
  >
  > - 当 `method: 'GET'` 时，会将数据通过 `encodeURIComponent` 进行一次编码
  > - 当 `method: 'POST'` 时
  >   - `header['content-type']` 为 `application/json` 的数据，会对数据进行 JSON 序列化
  >   - `header['content-type']` 为 `application/x-www-form-urlencoded` 的数据，会将数据通过 `encodeURIComponent` 进行一次编码

- **`header`：请求头。`Content-Type` 字段默认为 `application/json`**

- **`timeout`：请求超时时间。默认为 `60000ms`**

  > 注：**会覆盖 `app.json` 的 `networkTimeout` 字段配置项**。

- **`method`：请求方式。【`GET|POST|OPTION|PUT|UPDATE|DELETE|TRACE|CONNECT`】**

- **`dataType`：响应体数据格式**

  - **``json`：会将响应体内容通过 `JSON.parse()` 进行一次格式化解析**
  - **`其他`：不进行 `JSON.parse()`解析**

- **`responseType`：响应体数据类型**

  - **`text`：响应体的数据为文本【默认】**
  - **`arraybuffer`：二进制数据**

- **`success(res){}`：成功回调**

  > 注意：只要接收到服务器的响应体返回，无论 `statusCode` 状态码为多少都会进入 `success(){}` 成功回调函数中。

  - **`res`：响应体**
    - **`data`：响应体数据**
    - **`statusCode`：HTTP 状态码**
    - **`header`：响应头**
    - **`cookies`：服务器返回的 cookie**
    - **...**

- **`fail(error){}`：失败回调**

  - **`error`：错误信息对象**
    - **`errorMsg`：错误信息**
    - **`errno`：错误码。详见：https://developers.weixin.qq.com/miniprogram/dev/framework/usability/PublicErrno.html**

- **`complete(){}`：完成回调**

- **`enableHttp2`：【false】 是否开启 HTTP2。默认 HTTP3**

- **`forceCellularNetwork`：【false】是否在 WiFi 下使用移动网络发送网络请求**

- **`enableCache`：是否开启 `cache` 缓存**

- **`withCredentials`：请求时是否携带 cookie**

```
wx.request({
    url: '', // 请求接口地址
    data: {}, // 请求参数
    header: {}, // 请求头
    method: '', // 请求方式
    dataType: '', // 响应体的数据类型格式
    success(res){}, // 请求接口发送成功回调函数，会接收一个 res 响应体
    fail(error){}, // 请求接口调用失败回调函数，接收一个 error 错误对象
    complete() {}, // 请求接口调用完成回调函数
})
```

#### 注意事项

1. 每个微信小程序需要事先设置通讯域名，小程序**只可以跟指定的域名进行网络通信**
2. 网络接口允许与局域网 IP 通信，但要注意 **不允许与本机 IP 通信**
3. 域名不能使用 IP 地址（小程序的[局域网](https://developers.weixin.qq.com/miniprogram/dev/framework/ability/mDNS.html) IP 除外）或 localhost
4. 域名必须经过 ICP 备案

#### requestTask 请求实例对象

`wx.request()` 会返回一个 `requestTask` 对象，用于中断请求，关闭监听等等操作。

###### .abort()

作用：**中断网络请求**。

```
const requestTask = wx.request({
  url: 'test.php', //仅为示例，并非真实的接口地址
  data: {
    x: '' ,
    y: ''
  },
  header: {
    'content-type': 'application/json'
  },
  success (res) {
    console.log(res.data)
  }
})
requestTask.abort() // 取消请求任务
```

#### 请求代码封装

```
const BASEURL = "http://localhost:3000";

function request({ url, method = "GET", header, data = {}, title }) {
  return new Promise((resolve, reject) => {
    wx.showLoading({
      title: title || "拼命加载中...",
      mask: true,
    });

    const token = wx.getStorageSync("token");
    if (token) {
      header.token = token;
    }

    wx.request({
      url: `${BASEURL}${url}`,
      method: method,
      header: header || {
        "Content-Type": "application/json; charset=utf-8",
      },
      data: data,
      dataType: "json",
      responseType: "text",
      timeout: 20000,
      forceCellularNetwork: false,
      enableCache: false,
      enableHttp2: false,
      success(res) {
        resolve(res.data);
      },
      fail(error) {
        reject(error);
      },
      complete() {
        wx.hideLoading();
      },
    });
  });
}

wx.$request = request;

module.exports.request = request;
```



### 微信登录

授权微信用户登录到指定第三方小程序中的操作涉及到了 3 个角色的交互组成：**`小程序`、`微信服务器`、`第三方服务器`**。

#### 登录流程

主要有 3 个步骤：

- **小程序授权用户信息，通过 `wx.login()` 方法向微信服务器获取到微信用户的 `code` 登录凭证信息**
- **小程序可凭借 `code` 对第三方服务器发起请求，并传递微信用户的其他信息**
- **第三方服务器需提供接口来接收用户的 `code` 凭证及其他信息，将微信用户的 `code` 凭证与第三方小程序用户的 `id` 进行内部绑定，最后返回 `SessionID` 会话登录凭证给小程序，之后小程序根据此 `SessionID` 来保持登录态**

如图所示：

![img](media/登录流程.png)

#### wx.login()

作用：**为授权微信用户生成一个有效期为 5 分支的临时凭证 `code`。第三方小程序的服务器可通过此临时登录凭证 `code` 与小程序用户进行绑定。**

```
wx.login({
    timeout: 20000, // 超时时间
    success(res){
    	console.log(res.code); // 0d1ty6Ga1Kzy4F0LmkIa1JsPFC0ty6GU
    },
    fail(){},
    complete(){}
})
const { code } = await wx.login();
console.log(code); // 0d1ty6Ga1Kzy4F0LmkIa1JsPFC0ty6GU
```

#### 开发配置

由于小程序规定发送请求的服务器地址必须为 `https` 协议的线上域名，为了开发者方便调试接口，可在详情的本地设置中勾选不校验合法域名选项，这样就可以调试 `localhost` 本机IP 的接口了。

![img](media/请求域名开发配置.png)

注意：**小程序不存在跨域问题，同理 Node.js 也不存在，跨域 CORS 只存在于浏览器，是专属于浏览器的一种安全策略；如果小程序、Node.js 都可以请求，而浏览器报跨域错误，则肯定是服务端没有开启 CORS**。

##### 白名单配置

小程序只能对开发管理中的白名单列表中的域名进行请求。

https://mp.weixin.qq.com/wxamp/devprofile/get_profile?token=777787660&lang=zh_CN

![img](media/开发管理配置.png)

#### 示例

```
Page({
  data: {
    userInfo: {
      nickName: "",
      avatar: "",
    },
    code: "",
  },
  async wxLogin() {
    // 获取到微信用户信息
    const userInfo = await wx
      .getUserProfile({
        desc: "授权登录",
      })
      .catch((e) => console.log(e));

    const { nickName, avatarUrl } = userInfo.userInfo;
    this.setData({
      userInfo: {
        nickName: nickName,
        avatar: avatarUrl,
      },
    });

    // 获取到微信用户的临时登录凭证
    const { code } = await wx.login();
    console.log(code); // 0d1ty6Ga1Kzy4F0LmkIa1JsPFC0ty6GU

    wx.request({
      url: "http://localhost:3000/login",
      method: "GET",
      data: {
        ...this.code,
        ...this.userInfo,
      },
      dataType: "json",
      responseType: "text",
      success(res) {
        // 获取到小程序用户的 token 登录凭证
        console.log(res.data.token); // Bearer eyJhbGciOiJ...
      },
    });
  },
});

```

#### 缓存用户登录状态 SessionID

登录之后，为了保持小程序用户的登录态，在每次退出小程序之后再次进入时恢复之前的状态，可以将登录之后拿到的 `token` 缓存到本地。

```
login({
  ...this.code,
  ...this.userInfo,
}).then((res) => {
  if (res.token) {
    wx.setStorageSync("token", res.token);
    // 跳转到首页
    setTimeout(() => {
      // 同一个 tabBar 页面栈跳转使用 navigateTo() 不同页面栈跳转使用 reLaunch()
      wx.reLaunch({
        url: "/pages/home/home",
      });
    }, 1000);
  }
});
```



### 本地数据缓存

本地数据缓存是小程序存储在设备硬盘上的数据，可以利用本地数据缓存来存储用户在小程序上的操作。如重新打开小程序时恢复状态，提高页面渲染性能等。

> **小程序宿主环境会管理不同小程序的缓存数据，不同小程序的缓存数据是隔离分开的，上限是 10MB，如果缓存大小已经超过 10MB，则再次存入时会触发 `fail()` 失败回调**。
>
> 由于本地缓存是存放在当前设备，用户换设备之后无法从另一个设备读取到当前设备数据，因此用户的关键信息不建议只存在本地缓存，应该把数据放到服务器端进行持久化存储。

#### wx.setStorage()

作用：**将数据存储在本地缓存的指定 `key`中。**

> 除非用户或系统主动删除，否则数据将一直可以使用。
>
> 单个 `key` 空间最大存储长度为 1MB，所有数据最大存储长度为 10MB。

- **同步写法，没有返回值，需在 `success()` 回调函数中做下一步处理**

###### 语法

```
wx.setStorage({ 
    key: '', // 存储的 key 键 
    data: '', // 存储的 value 值
    encrypt: [true|false], // 是否对数据进行加密存储
    success(){}, // 存储成功回调
    fail(){}, // 存储失败回调
    complete(){} // 存储完成回调
})
```

##### wx.setStorageSync() 异步写法

描述：**没有返回值，可直接编写下一步代码**。

###### 语法

```
wx.setStorageSync(key,data)
```

![img](media/setStorage 本地数据缓存.png)

#### wx.getStorage()

作用：**根据指定 `key` 获取本地缓存的数据**

- **同步写法，没有返回值，需在 `success()` 回调函数中做下一步处理**

###### 语法

```
wx.getStorageSync({ 
    key: '', // 存储的 key 键 
    encrypt: [true|false], // 是否对数据进行加密存储
    success(res){
        // 存储成功回调，会将缓存数据放在 `res.data` 中返回
        console.log(res.data)
    },
    fail(){}, // 存储失败回调
    complete(){} // 存储完成回调
})
```

##### wx.getStorageSync() 异步写法

描述：**没有返回值，可直接编写下一步代码**。

###### 语法

```
const info = wx.getStorageSync(key)

console.log(info)
```

#### wx.removeStorage()

作用：**根据 `key` 键删除指定缓存数据。**

- **同步写法，没有返回值，需在 `success()` 回调函数中做下一步处理**

###### 语法

```
wx.removeStorage({ 
    key: '', // 存储的 key 键 
    success(res){
        console.log("删除 name 字段缓存成功")
    },
    fail(){}, // 存储失败回调
    complete(){} // 存储完成回调
})
```

##### wx.removeStorageSync() 异步写法

描述：**没有返回值，可直接编写下一步代码**。

###### 语法

```
wx.removeStorageSync(key)
```

#### wx.clearStorage()

作用：**清空本地数据缓存。**

- **同步写法，没有返回值，需在 `success()` 回调函数中做下一步处理**

###### 语法

```
wx.clearStorage({ 
    success(res){
        console.log("清空本地缓存成功")
    },
    fail(){}, // 存储失败回调
    complete(){} // 存储完成回调
})
```

##### wx.clearStorageSync() 异步写法

```
wx.clearStorageSync()
```

#### wx.getStorageInfo()

作用：**异步获取当前本地缓存的相关信息**

返回值：

- **`keys`：已存储的 `key`键列表**
- **`currentSize`：已存储的缓存列表长度**
- **`limitSize`：最大缓存数据大小**

```
wx.getStorageInfo({
   success(res) {
     console.log(res);
     /*
     {
         currentSize: 1
         errMsg: "getStorageInfo:ok"
         keys: (2) ["name", "user"]
         limitSize: 10240
     }
     */
   }
});
```

##### wx.getStorageInfoSync() 异步写法

```
const info = wx.getStorageInfoSync();

console.log(info);
 /*
     {
         currentSize: 1
         errMsg: "getStorageInfo:ok"
         keys: (2) ["name", "user"]
         limitSize: 10240
     }
*/
```

### 用户设备开放能力

#### 扫码

##### wx.scanCode(option)

作用：**调起微信客户端扫码功能。**

###### 语法

```
wx.scanCode({
    ...
})
```

###### 参数

- **`onlyFromCamera`：是否只能从相机扫码，不允许从相册中选取二维码图片。默认 false**

- **`scanType`：扫码类型**

  - **`barCode`：一维码**
  - **`qrCode`：二维码**
  - **`datamatrix`：Data Matrix 码**
  - **`pdf417`：PDF417 条形码**

- **`success(res){}`：扫码功能成功回调**

  **res 扫码结果对象：**

  - **`result`：所扫码包含的内容**
  - **`scanType`：所扫码的类型**
    - **`二维码`：`QR_CODE、DATA_MATRIX、PDF_417、WX_CODE`**
    - **`一维码`：`AZTEC、CODABAR、CODE_39、CODE_93、CODE_128、EAN_8、EAN_13、ITF、MAXICODE、RSS_14、RSS_EXPANDED、UPC_A、UPC_E、UPC_EAN_EXTENSION、CODE_25`**

- **`charSet`：所扫码包含的内容的字符集类型。【utf-8】**

- **`path`：当所扫码是当前小程序的码时，返回此字段，包含了小程序的 `path`**

- **`rawData`：原始数据，base64编码**

##### 示例

通常会结合 `app.js` 的 `onLaunch()` 回调的 `option.scene` 进入小程序的场景值来判断并进行处理。

`app.js`：

```
// app.js
const app = getApp();

App({
  onLaunch(option) {
    console.log(option);
    if (option.scene === 1001) {
      wx.showToast({
        title: "扫码进入",
        icon: "success",
      });
    }
  }
})
```

`demo.js`：

```
Page({
  scanCode() {
    wx.scanCode({
      success(res) {
        console.log(res); 
        // {charSet: "utf-8", result: "https://mp.weixin.qq.com/a/~~W54Upr1q5B8~czC0t54x7xhG00IFpWBHeQ~~", path: "", codeVersion: 6, errMsg: "scanCode:ok", …}
      },
    });
  }
})
```

#### 拨号盘

小程序提供了 `wx.makePhoneCall()` 方法可以拨打号码。

##### wx.makePhoneCall()

作用：**调起手机拨号盘，向某个电话号码拨号。**

```
wx.makePhoneCall({
    phoneNumber: '<电话号码>',
    success(res) {},
    fail(error) {},
    complete(res) {},
})
```

#### 发短信

##### wx.sendSms()

作用：**向某个电话号码发送一条短信。**

```
wx.sendSms({
  phoneNumber: "<电话号码>",
  content: "<短信内容>",
  success() {
    console.log("发送成功");
  },
  fail() {
    console.log("发送失败");
  },
  complete() {},
});
```

#### 剪贴板

##### wx.setCliboardData()

作用：**复制内容到系统剪贴板。并会 `toast` 提示 “内容已复制”。**

```
wx.setClipboardData({
  data: "这是一条复制的内容",
  success(res) {
    console.log(res);
    wx.getClipboardData({
      success(res) {
        console.log("剪贴板的内容", res.data);
      },
    });
  },
});
```

##### wx.getClipboardData()

作用：**获取系统剪贴板的内容。**

```
wx.getClipboardData({
  success(res) {
    console.log("剪贴板的内容", res.data);
  },
});
```

## 自定义 tabBar

默认情况下，小程序的底部 `tab` 栏是由 `app.json` 的 `tabBar` 配置项来决定的；

### custom 配置

而若想要**自定义编写底部 `tabBar` 栏的界面样式、交互行为等，则可以配置 `tabBar.custom`** 选项。

**当 `tabBar.custom` 设置为 true 时，会覆盖 `tabBar.list` 选项**。表示**小程序项目的 tabBar 底部栏由开发者自己定义而非使用系统默认的 tabBar 底部栏**：

```json
{
  "tabBar": {
    "color": "#999999",
    "selectedColor": "#60C5FF",
    "borderStyle": "white",
    "backgroundColor": "#ffffff",
    "position": "bottom",
    "list": [
      {
        "pagePath": "pages/index/index",
        "iconPath": "/assets/images/car.png",
        "selectedIconPath": "/assets/images/car-a.png",
        "text": "挪车"
      },
      {
        "pagePath": "pages/mine/mine",
        "iconPath": "/assets/images/mine.png",
        "selectedIconPath": "/assets/images/mine-a.png",
        "text": "我的"
      }
    ],
    "custom": true
  },
}
```

### 新建 custom-tab-bar 组件

小程序规定**需在项目根目录下创建 `custom-tab-bar` 目录，及对应的 `index.js`、`index.json`、`index.wxml`、`index.wxss` 文件，表示一个自定义组件/页面。**

- **注意：`custom-tab-bar` 目录一定要与 `pages` 目录同级，且子文件夹必须以 `index` 命名！！！**
- **系统会将 `custom-tab-bar` 目录下的 `index.wxml` 的页面内容作为组件来覆盖 tabBar 的内容渲染**。

![](media/custom-tab-bar目录.png)

### 切换页面交互

自定义 `tabBar` 栏由于是覆盖了系统默认的选项，所以需要自己编写用户点击 `tab`时切换页面以及缓存的相关业务逻辑。

#### 全局数据/方法

通过全局数据 `selectedIndex` 来管理 `tabBar` 栏的当前激活项：

> **`getCurrentTabBar`：全局方法。由每个打开的子页面调用，传入当前页面激活 index 索引及实例对象，用于配置 `custom-tab-bar` 组件的内部数据状态。**
>
> - **每个 tab 页下的自定义 tabBar 组件实例是不同的**，可通过自定义组件下的 `getTabBar` 接口，获取当前页面的自定义 tabBar 组件实例。

```javascript
App({
  onLaunch() {},
  // 全局方法：每次调用时传入当前选中的 tabBar item 下标，并设置其内部数据
  getCurrentTabBar(selectedIndex, that) {
    if (typeof that.getTabBar === "function" && that.getTabBar()) {
      this.globalData.selectedBarIndex = selectedIndex;
      that.getTabBar().setData({ selectedIndex: selectedIndex });
    }
  },
  globalData: {
    BASRURL: "http://localhost:3000",
    selectedIndex: 0,
  },
});

```

#### 子页面传递

> 每次点击 `tab` 打开对应的页面时，调用对应的 `getCurrentTabBar()` 全局方法，并传入相关的参数（当前选中下标，页面实例对象）。
>
> **注意：如需实现 tab 选中态，要在当前页面下，通过 `getTabBar` 接口获取组件实例，并调用 setData 更新选中态。**

```javascript
const app = getApp();

Page({
  data: {},
  onShow() {
    // 由于自定义 tabBar 是组件，所以每次进入子页面都会重新渲染，所以需要及时更新，之后该组件会缓存下来
    app.getCurrentTabBar(3, this);
  },
});
```

##### this.getTabBar()

作用：**获取当前子页面的 `custom-tab-bar` 组件实例对象。**

> 它可以向页面一样，调用  `setData()` 修改内部属性。

#### 自定义 `tabBar` 代码

```html
<view class="tab-bar">
  <block wx:for="{{list}}" wx:key="pagePath" wx:for-item="bar" wx:for-index="i">
    <view class="tab-bar-item" data-path="{{bar.pagePath}}" data-index="{{i}}" data-scanCode="{{bar.isSpecial}}" bindtap="switchTab">
      <image src="{{selectedIndex === i ? bar.selectedIconPath : bar.iconPath}}" mode="aspectFit" style="{{bar.style ? bar.style : ''}}" class="{{bar.isSpecial ? 'special-image' : ''}}" />
      <text style="color: {{selectedIndex === i ? selectedColor : color}};margin-top: {{ bar.isSpecial ? '44rpx': ''}};">{{bar.text}}</text>
    </view>
  </block>
</view>
```

```javascript
const app = getApp();

Component({
  data: {
    selectedIndex: 0,
    color: "#999999",
    selectedColor: "#60C5FF",
    list: [
      {
        pagePath: "/pages/index/index",
        iconPath: "/assets/images/car.png",
        selectedIconPath: "/assets/images/car-a.png",
        text: "挪车",
      },
      {
        pagePath: "/pages/scan-code/scan-code",
        iconPath: "/assets/images/scanCode.png",
        selectedIconPath: "/assets/images/scanCode.png",
        text: "扫码",
        isSpecial: true,
      },
      {
        pagePath: "/pages/mine/mine",
        iconPath: "/assets/images/mine.png",
        selectedIconPath: "/assets/images/mine-a.png",
        text: "我的",
        style: "width: 40rpx;",
      },
    ],
  },
  lifetimes: {
    attached() {
      // 每次切换页面栈，渲染 tabBar 时，由全局数据状态的 selectedTabBarIndex 配置当前激活高亮的 tabBar item。
      this.data.selectedIndex = app.globalData.selectedTabBarIndex;
    },
  },
  methods: {
    // 跳转页面栈
    switchTab(e) {
      // currentTarget 事件绑定到的元素，target: 行为触发到的元素
      let data = e.currentTarget.dataset;
      wx.hideToast({
        noConflict: true,
      });
      if (data.scancode) {
        // 扫码
        if (wx.canIUse("scanCode")) {
          wx.scanCode({
            onlyFromCamera: false, // 是否只支持相册选取码图片
            scanType: "qrCode", // 仅支持二维码
            success(res) {
              console.log(res);
            },
            fail(error) {
              wx.showToast({
                title: "扫码失败",
                icon: "error",
                duration: 1500,
              });
            },
          });
        } else {
          wx.showToast({
            title: "该机型暂不支持",
            mask: true,
            icon: "error",
          });
        }
      } else {
        // 全局数据状态设置当前高亮激活的 tabBar item 角标
        app.globalData.selectedTabBarIndex = data.index;

        // 跳转页面。关闭其他页面
        wx.switchTab({
          url: data.path,
          fail() {
            wx.showToast({
              title: "未知错误",
              icon: "error",
              duration: 1500,
            });
          },
        });
      }
    },
  },
});
```

![](media/custom-tab-bar界面效果.png)

## 自定义导航栏

### 导航栏的限制

- 导航栏除了胶囊按钮之外，原生导航栏只会出现 `返回上一页` 按钮和当用户打开的页面最底层是非首页时出现的 `返回首页` 按钮。
- 导航栏标题文字的颜色只有黑白
- 导航栏的布局无法改变，不能定制

### navigationStyle 配置

想要自定义导航栏，需在 `app.json` 或者子页面的 `.json` 文件中，**去除导航栏相关的配置，并设定 `navigationStyle: custom`**。

```
{
  "usingComponents": {},
  "navigationBarTitleText": "",
  "navigationStyle": "custom",
}
```

> 注：加上 `navigationStyle: custom` 配置后，原生导航栏已经消失，后退键也不会出现，需要自定义。
>
> 另外，早在2016年微信已经开始适配沉浸式状态栏，目前几乎所有的机型里微信都是沉浸式状态栏，也就是说去掉原生导航栏的同时，**整个屏幕已经成为可编程区域**。

### 计算导航栏高度

**自定义导航栏的核心点在于如何计算出导航栏的高度定位，由于不同机型、不同系统存在的差异化，可能导致导航栏的样式不统一**；故需要**通过一个能适配大多数机型系统的方法得到导航栏高度，这样才能精确定位后退按钮和其他按钮的位置，与原生胶囊按钮保持一致**。

- 常用方法：通过 **`wx.getSystemInfo()`** 和 **`wx.getMenuButtonBoundingClientRect()`** 分别获取到导航栏和胶囊按钮的信息来进行计算。

#### wx.getSystemInfo()

作用：**获取设备系统信息**。

有 同步 和 异步 两种语法：

- **`wx.getSystemInfo()`：同步**

```
wx.getSystemInfo({
  success (res) {
    console.log(res.version)
    console.log(res.platform)
  }
})
```

- **`wx.getSystemInfoSync()`：异步**

```
try {
  const res = wx.getSystemInfoSync()
  console.log(res.version)
  console.log(res.platform)
} catch (e) {
  // Do something when catch error
}
```

返回的结果中有一个 `statusBarHeight` 属性，可以用于确定导航栏与屏幕上分的距离。

##### statusBarHeight

作用：**返回手机系统上状态栏的高度，从而得出小程序导航栏在屏幕上方的距离值。**

```
const res = wx.getSystemInfoSync()
console.log(res.statusBarHeight) // 20
```

#### wx.getMenuButtonBoundingClientRect()

作用：**获取到小程序的胶囊按钮信息。**

**以屏幕左上角为原点**，它可以返回如下参数：

- **`width`：宽度**
- **`height`：高度**
- **`top`：上边界坐标**
- **`bottom`：下边界坐标**
- **`right`：右边界坐标**
- **`left`：左边界坐标**

```
const res = wx.getMenuButtonBoundingClientRect();
console.log(res);
// {width: 87, height: 32, left: 320, top: 24, right: 407, …}
```

此时，胶囊按钮的高度、距离 top 值也得到了，便可以计算出导航栏的真实高度定位了。

#### 计算公式

先看下图：

![img](media/自定义导航栏高度计算公式图例.png)

最终得出计算代码：

```
const { statusBarHeight } = wx.getSystemInfoSync() // 20 手机系统状态栏高度

const {top,height} = wx.getMenuButtonBoundingClientRect() // 24 32

const navigationBarHeight = (top - statusBarHeight) * 2 + height // 40 最终计算得出的导航栏高度
```

> 注：针对"wx.getMenuButtonBoundingClientRect()"获取错误或者获取数据为0的极少数情况，只能够去模拟，对于android，一般navigationBarHeight为48px，而对于ios一般为40px，所有机型的胶囊按钮高度是32px

### 示例

#### 全局逻辑层定义方法

导航栏高度的计算通常在 `App` 的 `onLaunch()` 方法中：

```
App({
  onLaunch() {
    this.getNavigationBarHeight();
  },
  // 获取导航栏高度
  getNavigationBarHeight() {
    const { statusBarHeight, platform } = wx.getSystemInfoSync();
    const { top, height } = wx.getMenuButtonBoundingClientRect();
    this.globalData.navigationBar.before.statusBarHeight = statusBarHeight; // 状态栏高度
    this.globalData.navigationBar.before.menuButtonHeight = height; // 胶囊按钮高度

    // 查看胶囊按钮数值是否获取成功
    if (top && top !== 0 && height && height !== 0) {
      const navigationBarHeight = (top - statusBarHeight) * 2 + height;
      this.globalData.navigationBar.navigationBarHeight = navigationBarHeight;
    } else {
      // 否则导航栏使用默认数值
      this.globalData.navigationBar.navigationBarHeight =
        platform === "android" ? 48 : 40; // 状态栏高度
    }
    // console.log(this.globalData.navigationBar);
    /**
     * {before: {statusBarHeight: 20, menuButtonHeight: 32}, navigationBarHeight: 40}
     */
  },
  globalData: {
    BASRURL: "http://localhost:3000",
    selectedIndex: 0,
    navigationBar: {
      before: {
        statusBarHeight: 0,
        menuButtonHeight: 0,
      },
      navigationBarHeight: 0,
    },
  },
});
```

#### 自定义导航栏组件

`navigator.js` 逻辑层代码：

```
const app = getApp();
const { before, navigationBarHeight } = app.globalData.navigationBar;

Component({
  data: {
    // 状态栏高度
    statusBarHeight: before.statusBarHeight + "px",
    // 导航栏高度
    navigationBarHeight: navigationBarHeight + "px",
    // 胶囊按钮高度
    menuButtonHeight: before.menuButtonHeight + "px",
    // 导航栏和状态栏高度
    navigationBarAndStatusBarHeight:
      before.statusBarHeight + navigationBarHeight + "px",
    currentPages: 0,
  },
  lifetimes: {
    attached() {
      // 获取当前页面栈数组，根据当前页面栈数组判断是否是最底层页面来动态显示返回上一页按钮
      this.setData({
        currentPages: getCurrentPages().length,
      });
    },
  },
  methods: {
    back() {
      if (this.data.currentPages.length === 1) {
        // 最底层页面
        wx.reLaunch({
          url: "pages/index/index",
        });
      } else {
        wx.navigateBack({
          delta: 0,
        });
      }
    },
  },
});
```

`navigator-bar`组件：

```
<view class="navigation-container" style="{{'height: ' + navigationBarAndStatusBarHeight}}">
  <!--空白来占位状态栏-->
  <view style="{{'height:' + statusBarHeight}}"></view>
  <!--自定义导航栏-->
  <view class="navigation-bar" style="{{'height:' + navigationBarHeight}}">
    <!-- 这里就是导航栏 你可以将你想要的样式放到这里-->
    <view class="navigation-buttons" wx:if="{{currentPages > 1}}" style="{{'height:' + menuButtonHeight}}" bindtap="back">
      <image class="nav-img" src='/assets/images/banner.png' />
    </view>

    <view class="navigation-title" style="{{'line-height:' + navigationBarHeight}}">{{title}}</view>
  </view>
</view>

<!--空白占位fixed空出的位置-->
<view style="height:{{navigationBarAndStatusBarHeight}}; background: transparent"></view>
```

`navigator-bar.scss`：

```
/* navigationBar.wxss */
.navigation-container {
    position: fixed;
    width: 100%;
    z-index: 99;
    top: 0;
    left: 0;
    background-color: transparent;
}

.navigation-bar {
    position: relative;
    display: flex;
    flex-direction: row;
    align-items: center;
}

.navigation-buttons {
    display: flex;
    align-items: center;
    margin-left: 20rpx;
    border: 1px solid rgba(0, 0, 0, 0.05);
    box-sizing: border-box;
    border-radius: 30rpx;
    background-color: transparent;
}

.nav-img {
    height: 32rpx;
    width: 32rpx;
}

.navigation-title {
    position: absolute;
    left: 208rpx;
    right: 208rpx;
    text-align: center;
    font-size: 32rpx;
    font-weight: bold;
    color: #000000;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
```

#### 子页面使用

注册 `navigator-bar` 自定义导航栏组件：

```
{
  // ...
  "usingComponents": {
    "navigation-bar": "/components/navigation-bar/navigation-bar"
  }
}
```

在想要自定义导航栏组件的页面引入使用：

```
<navigation-bar></navigation-bar>
```
