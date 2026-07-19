# WebView

**WebView 是一个用来展示网页的 `view` 组件，它使用 webkit 渲染引擎来展示 HTML 页面，支持前进后退等基于浏览历史，放大缩小，等更多功能。**它更像是一种容器的存在，**WebView 是在手机中内置了一款高性能 `Webkit` 内核浏览器**，在 SDK 中封装的一个组件，不过没有提供地址栏和导航栏，只是单纯的展示一个网页界面。例如微信小程序、手机端的 Native 原生APP、甚至于一些网络机顶盒的页面展示与交互也是由WebView容器来承载的。

> **`WebView` 可以简单理解为页面里的 `iframe` 。原生 `app` 与 `WebView` 的交互可以简单看作是页面与页面内 `iframe` 页面进行的交互。就如页面与页面内的 `iframe` 共用一个 `Window`  一样，原生与 `WebView` 也共用了一套原生的方法。**

### 使用webview的好处？

原生APP是将页面的布局设计，以及业务代码打包然后用户下载安装使用，而WebView是通过加载html文件来进行页面的展示，当需要更新页面布局的或者业务逻辑变更时，如果是原生的APP就需要修改前端内容，升级打包，重新发布才可以使用最新的。

而通过WebView方式的页面则只需要修改html代码或者js文件（如果是从服务器端获取，只要新的文件部署完成），用户重新刷新就可以使用更新后的，无需通过下载安装的方式完成升级。

## 与 APP Native 的交互

其实目前使用频率最多的，还是客户端内嵌的WebView，小到我们地铁里用手机看的一篇公众号文章，大到我们使用App中的一些重要交互流程，其实都是WebView打开m页去承接的。

目前 JavaScript 与客户端 Native 常见的交互方式有2种：JSBridge、Schema 协议。

### JSBridge

​	`JSBridge` 简单来讲，主要是 给 **`JavaScript 提供调用 Native 功能的接口`**，让混合开发中的『前端部分』可以方便地使用地址位置、摄像头甚至支付等 `Native` 功能。

​	它的用途不只是『调用 Native 功能』这么简单宽泛。实际上，JSBridge 就像其名称中的『Bridge』的意义一样，是 Native 和非 Native 之间的桥梁，它的核心是 **`构建 Native 和非 Native 间消息通信的通道`，而且是 `双向通信的通道`**。

![image-20230820210611452](./media/image-20230820210611452.png)

> 所谓 `双向通信的通道`:
>
> - JS 向 Native 发送消息 : 调用相关功能、通知 Native 当前 JS 的相关状态等。
> - Native 向 JS 发送消息 : 回溯调用结果、消息推送、通知 JS 当前 Native 的状态等。

#### 一个原生应用调用html页面的过程？

**JavaScript 是存在于一个单独的 JS Context 环境下的（WebKit 引擎、JSCore）。JS Context 与原生APP运行的环境是天然隔离的**，所以 JS 与 原生环境之间的通信交互类似于 RPC（Remote Procedure Call）远程通信，两者之间每进行一次通信都可以看做为一次RPC 调用。

可以把 WebView 中的 JS Context 与 原生运行环境比做为：

- **JS Context：客户端**
- **原生 APP 运行环境：服务端**

![](./media/JS Context与原生APP运行环境的交互流程.awebp)

在 JSBridge 的设计中，可以把前端看做 RPC 的客户端，把 Native 端看做 RPC 的服务器端，从而 JSBridge 要实现的主要逻辑就出现了：`通信调用（Native 与 JS 通信` 和 `句柄解析调用`。（如果你是个前端，而且并不熟悉 RPC 的话，你也可以**把这个流程类比成 JSONP 的流程**。）

#### 具体实现

表现形式：当我们在Native 内通过 WebView 容器打开 HTML 页面时，**会在全局的 window 对象上注入一个 Bridge 对象**，这个 Bridge 对象里面包含了我们与 Native 原生APP 交互的各种方法，例如设置页面标题、获取网络信息、打开摄像头、扫码等功能。

实现原理：**通过在 WebView 与 Native 两者之间建立一个 JSBridge 桥进行通信，由 WebView 代替我们去与 Native 原生 APP进行交互，原生 APP 事先写好对应的功能接口，并对外暴露之后，由 WebView 接受与发送相对应的事件去进行通信，WebView 在这里起到一个中间层的角色。**

##### WebView 的 JS（客户端） 

```javascript
/**
 * JSContext 作用域下的JSBridge，
 */
window.connectWebViewJavascriptBridge = function (callback) { 
	//...
}
```

##### 原生 APP（服务端）

###### Android

> Android 4.4 之前：采用了不同版本的 webkit 内核，估H5的许多特性API 都不支持，直到 **Android 4.4 之后，原本基于 Webkit 内核的 WebView 变成了基于 Chromium 内核，不仅大大提升了WebView 组件的性能，同时也支持了 H5**。

> 语言：**JavaScript 调用 Java （Kotlin）**

在 Android WebView，要实现 JS 调用 Java，有 3 种方法：

- `JavascriptInterface`

```kotlin
class JSBridge{
 @JavascriptInterface //注意这里的注解。出于安全的考虑，4.2 之后强制要求，不然无法从 Javascript 中发起调用
 public void getNetInfomation(){
 // to do
    }
}
WebView webView = (WebView) findViewById(R.id.webview);
webView.addJavascriptInterface(new JSBridge();, "JSBridge");
```

- `WebViewClient.shouldOverrideUrlLoading()`

- `WebChromeClient.onXXX()`

  > 通过修改原来浏览器的 window某些方法，然后拦截固定规则的参数，然后分发给Java 对应的方法去处理
  >
  > - alert，可以被 WebView 的 `WebChromeClient.onJsAlert()` 监听
  >
  > - confirm，可以被 WebView 的 `WebChromeClient.onJsConfirm()` 监听
  >
  > - console.log，可以被 WebView 的 `WebChromeClient.onConsoleMessage()` 监听
  >
  > - prompt，可以被 WebView 的 `WebChromeClient.onJsPrompt()` 监听

由于是双向通信，所以 **原生APP 的Java 代码也可以调用客户端 WebView 中的 JavaScript 代码**：

```kotlin
webView.loadUrl("javascript:" + javaScriptString);

// or

webView.evaluateJavascript(javaScriptString, new ValueCallback<String>() {
    @Override
    public void onReceiveValue(String value) {
      // native代码
    }
});
```

###### IOS

在 IOS8 之前，苹果手机的 WebView 使用的 UIWebView，UIWebView长期以来存在某些问题：

- 加载速度慢
- 存在内存泄漏
- 内存占用多，内存优化困难
- 如果内存占用过多还可能因为占用过多被系统kill掉 在 WWDC 2014 大会上，IOS8推出了 WKWebView，WKWebView 是现代 Webkit API 在 iOS 8 和 OS X Yosemite 应用中的核心部分。它代替了 UIKit 中的 UIWebView 和 AppKit 中的 WebView，提供了统一的跨双平台 API。拥有 60fps 滚动刷新率、内置手势、高效的 app 和 web 信息交换通道、和 Safari 相同的 JavaScript 引擎。

IOS 通过 `WebViewJavaScriptBridge` 来注册：

> 语言：**JavaScript 调用 Swift**

```objective-c
jsBridge = [WebViewJavascriptBridge bridgeForWebView:webView];

...

[jsBridge registerHandler:@"scanClick" handler:^(id data, WVJBResponseCallback responseCallback) {
 // to do
}];
```

> Swift 通过 WKUserScript 向页面注入 Script 脚本：
>
> ```swift
> let source = "document.body.style.background = #777";
> // 注入脚本 在文档加载完成后执行
> let userScript = WKUserScript()
> let userScript = WKUserScript(source: source, injectionTime: .AtDocumentEnd, forMainFrameOnly: true)
> let userContentController = WKUserContentController()
> userContentController.addUserScript(userScript)
> 
> let configuration = WKWebViewConfiguration()
> configuration.userContentController = userContentController
> self.webView =WKWebView(frame: self.view.bounds, configuration: configuration)
> ```
>
> 对象可以以 JavaScript 源码形式初始化，初始化时还可以传入是在加载之前还是结束时注入，以及脚本影响的是这个布局还是仅主要布局。于是用户脚本被加入到 `WKUserContentController` 中，并且以 `WKWebViewConfiguration` 属性传入到 `WKWebView` 的初始化过程中。

### Schema Url

Bridge 只能在 Native APP 中交互，而Schema URL 不仅可以在Native APP 内交互，还可以跨APP 端通信。它是一个**伪协议的链接（统跳协议）**。

```
schema://path?params=abc
```

在 WebView 中，当m页面发起 Schema 请求时，Native APP 会去进行捕获，IOS 与 Android 端捕获到 schema url 请求通信之后，会根据 schema url 地址的跳转明文进行分析并处理，执行对应的业务功能。**IOS 与 Android 端会通过 schema url 找到相对应匹配的 App （Apple 不可重复，Android 遇到重复情况时，会弹窗让用户选择其中之一）然后将此App拉起，最后定向到App中的某个页面**。

> 当然现在市场上一些app，为了怕有流量流失，会对schema进行限制，只有plist白名单里的schema才能对应拉起，否则会被直接过滤掉。

## 总结

通信原理是 `JSBridge` 实现的核心，实现方式可以各种各样，但是万变不离其宗。这里，推荐的实现方式如下：

- `JavaScript` 调用 `Native` 推荐使用 **`注入 API`** 的方式。（ iOS6 忽略，Android 4.2 以下使用 `WebViewClient` 的 `onJsPrompt` 方式。）
- `Native` 调用 `JavaScript` 则直接执行拼接好的 `JavaScript` 代码即可。

对于其他方式，诸如 React Native、微信小程序 的通信方式都与上描述的近似，并根据实际情况进行优化。

以 React Native 的 iOS 端举例：JavaScript 运行在 JSCore 中，实际上可以与上面的方式一样，利用注入 API 来实现 JavaScript 调用 Native 功能。不过 React Native 并没有设计成 JavaScript 直接调用 Object-C，而是 **`为了与 Native 开发里事件响应机制一致`**，设计成 **`需要在 Object-C 去调 JavaScript 时才通过返回值触发调用`**。原理基本一样，只是实现方式不同。