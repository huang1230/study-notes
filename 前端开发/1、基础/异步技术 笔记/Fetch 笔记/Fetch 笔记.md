# Fetch

## 概念

​	Fetch API 是浏览器提供的获取资源的另外一种类似于 ajax 的 JavaScript 接口，用于通过使用 HTTP 进行数据通信交互，使用比原生 xhr 【XMLHttpRequest 】对象更简洁的语法来访问与操作 HTTP 协议管道的部分，例如，请求与响应。

- Fetch 是基于 Promise 设计的。

​	在以往，JavaScript 想要异步通信都是通过 xhr 提供的 ajax 技术来实现的，但是由于原生 xhr 实现一个请求通信的操作太过繁杂 `【至少四个基本步骤：创建 xhr 对象 > xhr.open() 初始化连接 > xhr.send() 传递数据 > xhr.onreadystatechange() 绑定响应监听事件】`，于是 Fetch API 提供了一种更好的替代方法，可以使用很简洁的语句实现 原生 xhr 多行代码才能实现的功能，且由于其简洁的语法，进而很容易被其他语言所接受。同时，Fetch 也实现了 CORS 与 HTTP 新的扩展定义，以取代它们原来那种分离的定义。

​	Fetch 是一种现代的概念，等同于 XMLHTTPRequest 。它提供了许多与 XMLHTTPRequest 相同的功能，但是被设计成更具可扩展性和高效性的技术方案【基于 Promise 异步编程化】。

- [Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker_API) 是大量使用Fetch的API的一个示例。

​	Fetch 在内部以对象形式实现了 HTTP 的组成【Request，Response，Head ，Body 组成了HTTP 协议传输的基本功能特性】，在 Fetch 当中，它们都以对象形式存在。

​	同时 Fetch  提供了用于全局初始化异步请求的 `global fetch ` 方法。

​	除此之外，Fetch 符合ES6  特性，将请求实现了基于 Promise 的异步化，也就是说 Fetch 可以进行 then() 链式异步编程，同时支持 async/await语法。

>  可以说，在 JavaScript  中，只要涉及到异步，就一定有 Promise。

**注意：Fetch 不是对 ajax 的进一步封装，而是原生 js 建立的没有使用 XMLHTTPRequest 的另一种独立的技术方案。**

### 传统 XHR 与 Fetch 对比

由于 传统的 XMLHttpRequest 是一个设计粗糙的 API，不符合关注分离（Separation of Concerns）的原则，配置和调用方式非常混乱，而且基于事件的异步模型写起来也没有现代的 Promise，generator/yield，async/await 友好。

Fetch 的出现就是为了解决 XHR 的问题，拿例子说明：

XHR 发送请求：

```javascript
var xhr = new XMLHttpRequest();
xhr.open('GET', url);
xhr.responseType = 'json';

xhr.onload = function() {
  console.log(xhr.response);
};

xhr.onerror = function() {
  console.log("Oops, error");
};

xhr.send();
```

使用 Fetch 后，顿时看起来好一点

```javascript
fetch(url).then(function(response) {
  return response.json();
}).then(function(data) {
  console.log(data);
}).catch(function(e) {
  console.log("Oops, error");
});
```

使用 ES6 的箭头函数后：

```javascript
fetch(url).then(response => response.json())
  .then(data => console.log(data))
  .catch(e => console.log("Oops, error", e))
```

可以看出， Fecth API的 实现与传统 xhr 的实现代码简洁很多，且结构更加清晰。

现在看起来好很多了，但这种 Promise 的写法还是有 Callback 的影子，而且 promise 使用 catch 方法来进行错误处理的方式有点奇怪。不用急，下面使用 async/await 来做最终优化：

> 注：async/await 是非常新的 API，属于 ES7，目前尚在 Stage 1(提议) 阶段，这是它的[完整规范](https://github.com/lukehoban/ecmascript-asyncawait)。使用 [Babel](https://babeljs.io/) 开启 [runtime](https://babeljs.io/docs/usage/runtime/) 模式后可以把 async/await 无痛编译成 ES5 代码。也可以直接使用 [regenerator](https://github.com/facebook/regenerator) 来编译到 ES5。

```javascript
async function test(){
    try {
      let response = await fetch(url);
      let data = await response.json();
      console.log(data);
    } catch(e) {
      console.log("Oops, error", e);
    }
}
```

duang~~ 的一声，使用 `await` 后，**写异步代码就像写同步代码一样爽**。**`await` 后面可以跟 Promise 对象，表示等待 Promise `resolve()` 才会继续向下执行**，如果 Promise 被 `reject()` 或抛出异常则会被外面的 `try...catch` 捕获。

Promise，generator/yield，await/async 都是现在和未来 JS 解决异步的标准做法，可以完美搭配使用。这也是使用标准 Promise 一大好处。最近也把项目中使用第三方 Promise 库的代码全部转成标准 Promise，为以后全面使用 async/await 做准备。

另外，Fetch 也很适合做现在流行的同构应用，有人基于 Fetch 的语法，在 Node 端基于 http 库实现了 [node-fetch](https://github.com/bitinn/node-fetch)，又有人封装了用于同构应用的 [isomorphic-fetch](https://github.com/matthew-andrews/isomorphic-fetch)。

> 注：同构(isomorphic/universal)就是使**前后端运行同一套代码**的意思，后端一般是指 NodeJS 环境。

总结一下，Fetch 优点主要有：

1. 语法简洁，更加语义化
2. 基于标准 Promise 实现，支持 async/await
3. 同构方便，使用 [isomorphic-fetch](https://github.com/matthew-andrews/isomorphic-fetch)

### 对比 Axios 的区别

Fetch 和 Axios 都是基于 Promise 开发的异步技术库，旨在为了更友好、便捷的进行异步交互的开发。

而它们两个之间的区别就在于：

- Fetch 是基于原生 xhr 接口的一个内部演进的实现。
  - 即直接在浏览器内部就实现了 Fetch ，设计的前景和思路都更适合现代或者未来的浏览器模式。使用起来很流畅。
  - 但对于开发体验来说，Fetch 的 API 设计比较繁琐，且目前还并没有被完美支持，仅限于高版本的主流浏览器，所以要想兼容，还额外需要一个 polyfill 【补丁】。
- Axios 则是一个外部实现的第三方异步请求库。
  - 在 API 设计与使用上，它比 Fetch 更友好、更简便。
  - 它是已经封装好了的一个外部库。而 Fetch 则是原生实现，若想要简便开发，还需要二次封装，这必然需要付出一些成本。
  - 唯一的不足就在于 Axios 比 Fetch 额外多一个外部资源的引用。

所以，在项目技术选型上：

- 对于健壮完整的数据请求层有要求。比如拦截器、Cancel 请求等等。那选择 Axios。
- 对于贴近浏览器官网无需依赖第三方库，或者更颗粒度的请求处理。那选择 Fetch。

## 基本使用

Fetch API 是绑定在全局环境(GlobalScope)的一个接口对象，它提供了一个全局方法 `fetch()`，用来**发送请求和获取资源**。

### fetch(resource,init)

此方法在不同环境下，由不同的对象所指向 => 

- `Window` ：浏览器环境下 
- `WorkerGlobalScope` ：其他环境下，如  Node.js。

格式：

```javascript
fetchResopnsePromise = await fetch(resource,init)
//所有的异步操作都可以使用 await 来声明。表示等待 Promise 状态为 resolved 时继续下一步。
```

作用：启动从网络获取资源的过程，**返回**一旦响应可用就满足的 **Promise**，一旦 `resolved 【成功状态】` 则内部 `[[PromiseValue]] ` 属性自动解析为 `Response` 响应对象，如果为 `rejected【失败状态】` ，则没有响应对象。

- resolved 状态 ==> response  响应对象。`意味着此方法可以使用 then()来控制流程。`

#### 参数列表：

- `resource`： 请求的资源 `URL` 路径，也可以是一个 `Request` 对象。

- `init` ：定义发送的请求对象的内部属性组成。如：请求方式，请求头等信息。以对象 `{}` 形式传入

  - method ： 请求方式，GET || POST。
  - headers： 请求头信息。
  - body ： 请求体信息。可以是 `bolb`二进制数据。
  - `mode`：请求的模式。
    - `cors `：`同源策略下进行跨域请求` ，
    - `no-cors ` ： `禁用同源策略的情况下进行跨域请求`
    - `same-origin` ：`正常，同源策略`
    - 最终的头信息：`Sec-Fetch-Mode: cors `
  - `cache` ：请求的缓存模式。
  - `redirct` ：请求的重定向模式，属性如下：
    - `follow` ：自动跟随后台返回的 `Location` 响应头来重定向。【默认】
    - `error` ：如果发生重定向，则中止错误。
    - `manual` ：手动重定向。
  - `referrer`：请求发送的起点域名。指定 `client`或 `URL`。默认是  `client`。
  - `credentials` ：规定是否允许发送 cookie 请求，默认禁用。
  - `include` ：允许发送带凭据【cookie】的请求。
    - `same-origin` ：规定请求URL与 发送请求的JS脚本 位于同一源时，才能发送 cookies
  - `omit`：禁止发送 cookie 请求【默认】。
  - 当接收到一个代表错误的 HTTP 状态码时，从 `fetch()` 返回的 Promise **不会被标记为 `reject`**，即使该HTTP状态码是 404 或 500 【HTTP 404 状态并不被认为是网络错误】。相反，它会将 Promise 状态标记为 `resolve` 【但是会将 `resolve` 返回的 `response.ok` 属性设置为 false】，仅有当出现网络故障或请求被 `abort()` 阻止时，Promise 状态才会被标记为 `reject` 并传回 `TypeError`，虽然这也可能因为权限或其它问题导致。
  - 成功的 fetch() 检查不仅要包括 promise 被 resolve，还要包括 [`Response.ok`](https://developer.mozilla.org/zh-CN/docs/Web/API/Response/ok) 属性为 true。


#### 特性

- 默认情况下，`fetch` 不会从服务器发送或接受任何 cookie 。

  - 而如果站点需要用到用户的 session 数据，则会导致发送一个未经服务器许可【没有 cookies 钥匙】的请求，从而无法获取真实的用户 session 数据。
  - 所以要让 `fetch()` 发送 cookies ，必须设定 `credentials ` 选项。

  示例：

  ```javascript
  window.onload = function () {
      //result ：返回的 Promise 对象。
      //初始化发送异步请求，读取 data.json 文件
    var result = await fetch('./data.json',{//请求对象组成
       method : "GET",
       headers : {
       "Content-Type": "application/json;charset=utf-8",
       "cookies" :"sJG7r4e461fhjioHUnhre417HJGWI56"
       },
       mode : 'cors',
       cache : 'no-cache'
        //resolved
     }).then(res=> {//res ：返回的 Promise 中的响应对象，其中包含响应头，响应体等信息。
         if(!res.ok){    //如果请求不成功
             throw new Error('500')
         }else {
            console.log(res)//返回的 Response 对象。
         }
   })      
  }  
  ```


结果如图【抽取的Response对象】：

  ![](fetch-media/fetch.png)

  

从 `fecth()` 方法返回的 Promise 对象中抽取出来的 `Response` 对象的结构可以看出，其实`fetch()` 方法是依靠着`Headers`、`Body` 、`Request` 和 `Response` 四个对象以及其他后台返回的属性组成的。

以 `Promise` 来实现高扩展性的异步请求，通过由以上四个对象来组成一个响应体的内容，实现异步请求的高效率，以及降低响应处理代码的耦合性【四个对象可以重组或分离使用】。

>  `Request` 请求对象可作为 `fetch()` 方法的请求路径，`fetch()` 方法发送请求接收到 `Promise` 对象后，抽取出 `Response` 对象，`Response` 由 `Headers` 、`Body` 对象以及其他属性组成。

为了更好的扩展 JavaScript 数据通信所使用到的各个部分的配合，JavaScript 将请求，响应以及头信息，体信息根据其特性分别封装成了一个可扩展的内置对象，并提供专门的 API 操作，通过这些内置对象，可在数据通信时，编写更高扩展性的业务。

## Response 对象

`Response` 对象表示一个请求的响应对象。在大多数情况下，是通过 其他 的API操作来返回一个 `Response` 对象并对其操作。例如：`fetch()`

### Response(body,init)

构造函数 ：`Response()` 通过 `new ` 的形式构建一个新的  `Response` 对象。

参数列表：

- `body` ：定义 `Response` 对象中的响应体内容。通常类型为：`Blob`，`BufferSource`，`FormData`等。
- `init【可选】` ：自定义 `Response` 对象中的状态设置。
  - `status` ：状态码。例如 200。
  - `statusText` ：与状态码关联的状态信息。例如 ：OK。
  - `headers`：定义该 `response` 响应体的响应头信息。通常以 `Headers` 对象来定义。以 `{}` 对象形式传入
- 注意：`init` 参数中的`headers` 属性，键值对必须全部是 `String` 类型或传入一个 `Headers` 对象。

如：

```javascript
let blob = new Blob()//以 Blob 作为 response 的主体内容
let res = new Response(blob,{
     'status' : '200',
     'statusText' : 'OK',
      'headers' : {
          'Content-Type' : 'application/json;charset=utf-8',
           'date': 'Wed, 24 Jul 2019 14:40:41 GMT',
           'last-modified' : 'Wed, 24 Jul 2019 14:29:11 GMT'
      }
})

console.log(res)
```

### 属性

#### headers

作用：返回当前 `response` 对象中的 `Headers` 响应头对象。对头部列表的操作由 返回的  `Headers` 对象来完成。

注意：只有当产生了数据通信的时候，`res.headers`返回的 `Headers` 对象列表才会有成员，否则为 null。

示例：

```javascript
 fetch('upload/data.json')
.then(res=> {
	let headers = res.headers   
    //返回 Headers 对象。其中包含 response 中的所有 headers 头部成员列表
	console.log(headers instanceof Headers) //true
     
	for(let [key,value] of headers.entries()){
        //以 Headers 对象来遍历操作 response 中的 header 响应头列表
		console.log([key,value] )
						/*
						["accept-ranges", "bytes"]
						["content-length", "997"]
						["content-type", "application/json"]
						["date", "Sat, 07 Sep 2019 08:18:10 GMT"]
						["etag", ""6cba239bb64d51:0""]
						["last-modified", "Fri, 06 Sep 2019 13:57:35 GMT"]
						["server", "Microsoft-IIS/10.0"]
						*/
	}
})
```

#### ok

作用：以 `true/ false` 表示该 `response` 响应是否成功。【成功状态码的范围：200-299】

通常以 `ok` 属性来判断并进行响应成功、失败的处理。

示例：

```javascript
 fetch('upload/data.json')
.then(res=> {
	if(res.ok){
       ...
    }else {
        ...
    }
})
```

#### redirected

作用：以 `true 、false`  表示当前响应是否是一个重定向的请求。

注意：`redirect` 属性可以改变 `redirected` 的值。可以通过 `redirected` 属性来检测、禁用重定向。

示例：

检测重定向：

```javascript
fetch('upload/data.json',{redirect : 'error'}) 
//redirect : error 表示这次会话请求的过程中，不允许后台重定向。
.then(res=> {
	if(res.redirected){
		console.log('后台要我们重定向要其他页面，发送其他页面的请求')
	}else {
		console.log('后台不用重定向，返回的是普通数据')
	}
})
```

禁用重定向：

```javascript
fetch('upload/data.json',{redirect : 'error'}) //前台禁用后台重定向
//redirect : error 表示这次会话请求的过程中，不允许后台重定向。
.then(res=> {
	res.json().then(json=>{
		console.log(json)
		//{comment: "用户数据表，...", user: Array(3), jobs: Array(5)}
	})
})
```

#### status

作用：返回该 `response` 响应对象的状态码。例如：200

#### statusText

作用：返回该 `response` 响应对象中状态码对应的状态消息。例如 ：200 : OK 

示例：

```javascript
fetch('upload/data.json',{redirect : 'error'}) //前台禁用后台重定向
//redirect : error 表示这次会话请求的过程中，不允许后台重定向。
.then(res=> {
	console.log(res.status) //200
    console.log(res.statusText) //OK
})
```

#### type

作用：返回该此 `response`的响应类型。可能会是以下值：

- `basic` : 标准值。**同源**响应【请求的是同协议，同域名，同端口下的资源】。
  - 带有所有的头信息，除了 `Set-Cookie` 和 `Set-Cookie2`
- `cors`：代表 `Response` 接收的是一个 `cors` 有效的跨域请求【非同源】。
- `opaque`：代表 `Response` 接收的是一个 `no-cors` 的跨域请求。
  - `no-cors`：代表请求不遵循 CORS 同源策略的情况下获取资源
- `error`：网络错误。代表响应出错。没有可用的描述信息。状态码为 0 ，headers 为空且不可变。
  - 通过`response.error()` 可获取该响应错误类型。

注意：`error` 表示的网络错误，在 `fetch` 中会被 Promise 拒绝。

示例：

`basic` 正常请求：

```javascript
fetch('http://localhost:3000/')
.then(res=> {
	console.log(res.type) //basic 正常响应。
})
```

`opaque` 请求：【`no-cors` 禁用同源策略】

```javascript
fetch('http://www.baidu.com/4d.json',{mode:'no-cors'})
.then(res=> {
	console.log(res.type) //opaque : no-cors 禁用 CORS 同源策略 的情况下依然跨域请求资源
})
```

- 注意：由于`opaque` 禁用了 CORS 同源策略，所以虽然可以拿到开放的服务器资源，但是 `res.ok` 属性会为 false。同时 `res.status` 属性也会为 0 。

#### url

作用：返回该此请求的 `url` 路径地址。

注意：如果有重定向，则返回重定向后的 `url` 地址。

示例：

```javascript
fetch('upload/data.json',{redirect : 'error'}) //前台禁用后台重定向
//redirect : error 表示这次会话请求的过程中，不允许后台重定向。
.then(res=> {
	console.log(res.url) //http://localhost/upload/data.json
})
```



#### body 

作用：返回一个 以`ReadableStream【读取流】` 对象封装的 `body` 成员，表示该次 `response` 的响应体内容。

通常`body` 属性的内容都是以 `Body` 接口实现的 `blob()`、`json()`、`text()`、`arrayBuffer()` 、`formData()` 方法来完成对流数据的读取。如果想要原生实现，可以通过 `ReadableStram` 读取流对象来完成。

示例：

过程：

使用`response.body`暴露响应的流，用`ReadableStream.getReader()`创建一个读取器，然后将其置入第二个自定义读取流中——有效的创建了一个完全相同的图片副本。

```javascript
const image = document.getElementById('target');

// 请求原始图片
fetch('./tortoise.png')
// 取出body
.then(response => response.body)
.then(body => {
  const reader = body.getReader();

  return new ReadableStream({
    start(controller) {
      return pump();

      function pump() {
        return reader.read().then(({ done, value }) => {
          // 读不到更多数据就关闭流
          if (done) {
            controller.close();
            return;
          }

          // 将下一个数据块置入流中
          controller.enqueue(value);
          return pump();
        });
      }
    }
  })
})
.then(stream => new Response(stream))
.then(response => response.blob())
.then(blob => URL.createObjectURL(blob))
.then(url => console.log(image.src = url))
.catch(err => console.error(err));
```



#### bodyUsed

作用：以`true\false` 判断该 `response` 中的`body` 响应体内容是否被读取。

-   `Body ` 接口的 `blob()`、`json()`、`text()`、`arrayBuffer()` 、`formData()` 方法都是读取响应体内容。

示例：

```javascript
fetch('upload/data.json') 。
.then(res=> {
	console.log(res.bodyUsed)	//false 未读取响应体
					
	let json = res.json() //读取响应体内容
					 
	console.log(res.bodyUsed) //true 已读取响应体
})
```

### 方法

#### clone()

作用：创建一个当前 `Response`对象的副本实例并返回。

- 内部其实是将初始化好的 `Response`对象的内部结构成员赋值给一个新对象作为副本。并开辟一个新的堆空间用以存储此副本。 

```javascript
fetch('http://localhost:3000/',{mode:'no-cors'}) 
.then(res=> {
	console.log(res)	
	//Response {type: "opaque", url: "", redirected: false, status: 0, ok: false, …}
					
	console.log(res.clone())//创建副本
	//Response {type: "opaque", url: "", redirected: false, status: 0, ok: false, …}
})
```

#### Response.error()

这是一个静态方法。

作用：当发生网络错误， `Response` 的 `type` 属性为 `error` 值时，可以启动该方法来获取响应错误类型。

- 此方法会返回一个绑定了网络错误的新 `Response` 对象。

注意：此方法并不被支持。

#### Response.redirect(url,staus)

这是一个静态方法。

作用：此方法会使得 `Response` 对象重定向到指定的 `url` 路径去。

参数列表：

- `url` ：重定向的路径地址。
- `status`  ：该重定向请求的 `Response` 的状态码。通常为 `302【临时重定向】 ` 和 `301 【永久重定向】`

示例：

```javascript
Response.redirect('https://www.baidu.com/',302)
```

error 错误例外：

- `RangeError`：指定的状态不是重定向状态【status 参数错误】。
- `TypeError ` ：指定重定向的 `URL` 路径参数无效。

## Request 对象

`Request` 表示一个请求对象，可以用来在数据通信时构建一个 `Request` 对象发送请求。

在大多数情况下，被用来作为其他 API 的操作返回。

### `Request(url,init) ` 构造函数

通过使用 `new `的形式构建一个 `Request` 请求对象。

参数列表：

- `url `路径参数 ：作为此次请求的路径。
- `init ` ：以 {} 对象形式传入请求对象的属性组成， 如：method，body，headers等信息。

如：

不带参：

```javascript
const url  = new Request('http://localhost:3000') //初始化某个请求对象。默认属性
```

带参：

```javascript
const url2  = new Request('http://localhost:3000',{
                method : "POST",
                body : { //请求参数
                    "name" : "huang"
                },
                cache : 'no-cache',
                mode : 'cors', //跨域请求
                credentials : "include"
            })
```

配合 `fetch()` 方法实现数据通信：

```javascript
let req = new Request('http:localhost:3000/',{method : "GET"})

await fetch(req) //将初始化后的 Request 请求对象传入 `fetch` 中用于执行异步请求操作。
.then(response=> {
     if(response.ok){
         console.log(response)
         console.log('success')
     }else {
         console.log('failed')
     }
}).catch(err=> {
   throw new Error(err)
})
```



### 属性

- method ：返回请求的方式【GET 、POST等】
- url ： 返回请求的 url 地址
- headers ： 以 `Headers` 对象封装来返回请求的头部信息。
- content ： 返回请求的上下文内容。
- referer ： 返回请求的 url 源头地址。
- refererPolicy ： 返回请求来源的策略。(例如：`no-referrer`)。
- mode ： 返回请求的模式。【例如： `cors`, `no-cors`, `same-origin`,` navigate`】
- credentials ： 返回请求的凭据属性。(例如： `omit`, `same-origin`).
- redirect ：返回重定向模式属性。它可能是一个` follow `，`error`或者`manual`。
- cache ： 返回请求的缓存模式。(例如： `default`, `reload`, `no-cache`).
- body：返回以`ReadbleSream` 封装的请求体内容。
  - 注意：body类型只能是一个`Blob`,`BufferSource`, `FormData`, `URLSearchParams`, `USVString【文本】`或者`ReadableStream`类型
- bodyUsed：存储一个 `boolean` 判断请求体是否已经被用于某个响应。

以上属性都可以用来，返回、设定等操作处理。

示例：

```javascript
const req  = new Request('http://localhost:3000',{
     method : "POST",
     body : { //请求参数
         "name" : "huang"
     },
     cache : 'no-cache', //该请求不可用于缓存
     mode : 'cors', //跨域请求
     credentials : "include" //该请求 可发送 cookie
   })
  console.log(req) //输出该初始化的 请求对象信息。

/*
    Request {method: "POST", url: "http://localhost:3000/", headers: Headers, destination: "", referrer: "about:client", …}
    bodyUsed: false
    cache: "no-cache"
    credentials: "include"
    destination: ""
    headers: Headers {}
    integrity: ""
    isHistoryNavigation: false
    keepalive: false
    method: "POST"
    mode: "cors"
    redirect: "follow"
    referrer: "about:client"
    referrerPolicy: ""
    signal: AbortSignal {aborted: false, onabort: null}
    url: "http://localhost:3000/"
    __proto__: Request
 */
```

​	同时 `Request` 对象内部实现了 `AbortConrtroller` 接口的`signal` 实例对象作为它的属性存在。

​	在外部通过初始化`AbortConrtroller`  接口调用 `abort()` 方法进行请求阻断时，`Request` 对象可通过它对应的内部属性 `signal`的 `aborted` 属性 来检测该请求是否已经被 `abort()` 阻断。以此来进行对请求的预处理。

示例：

```javascript
const req = new Request('http://localhost:3000',{})

if(req.signal.aborted){//true，未阻断请求
    ...
}else {
    console.log('request is aborted!') // false ，被阻断
}
```



### 方法

#### clone()

作用：创建一个当前 `Request` 对象的副本实例并返回。

- 内部其实是将初始化好的 `Request` 对象的内部结构成员赋值给一个新对象作为副本。并开辟一个新的堆空间用以存储此副本。 

```javascript
let req = new Request('http:localhost:3000',{})

let reqForClone = req.clone()

console.log(req)
console.log(reqForClone)
/**
* Request {method: "GET", url: "http://localhost:3000/", headers: Headers, destination: "", referrer: "about:client", …}
 * Request {method: "GET", url: "http://localhost:3000/", headers: Headers, destination: "", referrer: "about:client", …}
*/
```



## Headers 接口

`Headers` 是一个具有操作 HTTP 请求/ 响应头信息的接口对象，提供了操作 HTTP 头信息的 API ，例如：检索，添加。

`Headers` 是一个具有关联的 HTTP 头信息的数组列表，最初是空，由多个键值对对象【头键值对】组成。

在`Request` 、 `Response` 对象中 `Headers` 对象，作为 它们的`headers` 属性存在，通过 `Request.headers或Response.headers`属性可以获取 `Headers` 对象的实例，并操作当前 `Request` 、`Response` 对象的头部信息列表。

- 一个Headers对象也有一个关联的`Guard`，它具有不可变的值：`request`，`request-no-cors`，`response`或`none`。 这会影响 [`set()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Headers/set), [`delete()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Headers/delete), 和[`append()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Headers/append) 方法 改变 `header`.

构造函数 `Headers()` ，通过`new ` 的形式来创建一个 `Headers` 对象实例，表示头部信息列表。

有两种方式：

无参：

无参形式的构建，最初列表为 `null`，后期由 `append()` 方法来动态添加。

```javascript
let header = new Headers()
```

带参：

带参形式的构建，以 `{}` 对象形式传入多个 头部成员并初始化 `Headers` 列表。

```java
let head = new Headers({'Content-Type':'application/json;charset=utf-8'})
```



### 方法

`Headers` 接口提供操作头信息列表的 API 主要以 增 、删、改、查四种方向为主。如下：

#### append(key.value)

作用：传入一个 key , value 对应的键值对头信息添加到当前 `Headers` 列表的**末尾**。

通过此方法添加的头部成员，通过 `get(key)` 来获取。

示例：

```javascript
let head = new Headers()
head.append('Content-Type','text/plain;charset=utf-8')//添加一个 ContentType 头部成员
console.log(head.get('Content-Type'))
//text/plain;charset=utf-8
```

#### delete(key)

作用：删除指定 `key`对应的头部成员。

示例：

```javascript
let head = new Headers()

head.append('Content-Type','text/plain;charset=utf-8')//添加一个成员
console.log(head.get('Content-Type'))//text/plain;charset=utf-8

head.delete('Content-Type')//删除指定成员
console.log(head.get('Content-Type')) //null
```

### 取，改，查，遍历

**`Headers` 对象内部是一个数组，所以具备`set`、`has`、 `get`、`keys`、`values` 四个用于操作数组列表的 API。** 

如图：

![](fetch-media/Headers API.png)

`Headers` 是一个数组，意味着它也可以被用于`for..of` 语句遍历头部成员。

##### 遍历

`keys()` 、 `values()` 、`forEach` 、`entries()` API。

示例：

```javascript
let head = new Headers({
   'method': 'POST',
    'Content-Type': 'application/json;charset=utf-8',
    'cache': 'no-cache',
    'redirect': 'manual',
     'body': {
         'name': 'huang',
         'age': 19
      }
})

//keys() 遍历获取头部键 信息
for (let key of head.keys()) {
     //console.log(key)
      /*
      body cache content-type method redirect
     */
}

//values() 遍历获取头部值 信息
for (let value of head.values()) {
   //console.log(value)
   /*
        [object Object] 
        no-cache 
        application/json;charset=utf-8 
        POST 
        manual
  */
}

//foeEach() 遍历获取头部值 信息
head.forEach(item => console.log(item)) 
    /*
      [object Object] 
       no-cache 
       application/json;charset=utf-8 
       POST 
       manual
    */

//entries() 遍历获取 key value 键值对结果
for(let [key,value] of head.entries()){
    console.log([key,value])
     //["body", "[object Object]"]
     //["cache", "no-cache"]
     //["content-type", "application/json;charset=utf-8"]
     //["method", "POST"]
     //["redirect", "manual"]
}
```

#### 设置、获取

`set`、`get` 方法。

示例：

```javascript
let head = new Headers({
    'cache' : 'no-cache'
})

 head.set('cache','cache') //设置已存在的 cache 头的值为 cache

console.log(head.get('cache')) //取出 cache 头对应的 value 值
```

注意：在`Headers` 存在某个头成员的情况下，`set` 方法 与 `append` 方法有以下区别：

- `set()` 方法：以新值覆盖之前的旧值。
- `append()` 方法 ： 添加新成员到当前操作的 指定`key` 头成员对应的列表**末尾**【每个头成员都可以是数组】。

示例：

```javascript
let head = new Headers({'cache' : 'no-cache'})

head.set('cache','cache') //设置已存在的 cache 头的值为 cache

console.log(head.get('cache')) //取出 cache 头对应的 value 值

head.append('cache','no-cache') 
//往 cache 头成员列表末尾添加一个 新的 value 值，形成一个该头成员的数组

//遍历获取 key value 键值对结果
for(let [key,value] of head.entries()){
     console.log([key,value])
     //["cache", "cache, no-cache"]
}
```

### 注意点

为了保证通信的安全性，某些 HTTP 头成员，只能由 `用户代理` 来控制。

> 用户代理【User-Agent】：其实就是浏览器本身，意为代替用户进行底层的数据通信交互。
>
> - User-Agent: 
>
>   Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/76.0.3809.132 Safari/537.36 【用户代理（ 浏览器 ）信息】

无权限操作成员：

以下成员，不能由请求对象控制：

- `Accept-Charset`
- `Accept-Encoding`
- `Access-Control-Request-Headers`
- `Access-Control-Request-Method`
- `Connection`
- `Content-Length`
- `Cookie`
- `Cookie2`
- `Date`
- `DNT`
- `Expect`
- `Host`
- `Keep-Alive`
- `Origin`
- `Proxy-`
- `Sec-`
- `Referer`
- `TE`
- `Trailer`
- `Transfer-Encoding`
- `Upgrade`
- `Via`

禁止响应标头：

- `Set-Cookie` 或 `Set-Cookie2` 这两个头成员 不能由后台编程来控制。

## Body 接口

`Body` 对象代表响应/请求的 `正文` 对象。它被 `Request/Response` 对象所实现，用于表示请求体/响应体。

同时， `Body` 对象为 `Request/Response` 请求/响应对象提供了一个关联的字节流【ReadableStream】，用来表示`请求体/响应体`的主体内容。

ReadableStream ：字节读取流，用于 `Body` 对象在 `Request/Response` 对象中存储正文内容。

如图：

![](fetch-media/Body.png)

- 简单理解，`Request、Response` 的 `body `属性中的内容其实就是使用 `ReadableStream` 封装的。
- **Body 接口的所有属性、方法都是被 `Request`、`Response` 对象作为属性所实现的。**

#### 属性

body ：被作为 `Request、Response`对象的属性存在，用于获取 `ReadableStream` 封装的请求体/响应体正文内容。

bodyUsed ：被作为 `Request、Response`对象的属性存在，使用一个`Boolean`值指示是否通过 `arrayBuffer()`方法被标记为读取。【true：已读取 || false ：未读取】。

#### 方法

Body 对象提供了一些针对于操作**响应体**正文内容的 API 方法，全部由 `Response` 对象调用，以此来实现读取响应体正文内容的操作。

如图：

![](fetch-media/body对象提供的API.png)

- 注意：**以下所有方法都会将bodyUsed状态改为已使用【true】。**
- 以下方法，只能调用其一，不能一次性调用两个不同的方法来读取响应体，否则会报错 `TypeError`

如下：

##### arrayBuffer()

作用：专门用于读取 响应体中**固定长度**的原始二进制数据缓冲区。返回一个 `ArrayBuffer` 对象。

通过挂起一个流操作读取`response` 返回的响应体内容。返回一个 Promise 对象，此 Promise 中的 `resolve` 参数类型是 `ArrayBuffer`。

`arrayBuffer()` 方法返回的 `ArrayBuffer` 对象，其中包含三个属性：

- Int8Array：Int 类型 8位 二进制数据数组对象
- Uint8Array：Uint[Un int 非Int型] 类型 8位 二进制数据数组对象
- byteLength ：二进制数据固定长度。

最终可通过 Int8Array || Uint8Array 两个对象来转换为其他类型的数据，例如 String 类型。

![](fetch-media/ArrayBuffer.png)

示例：

ArrayBuffer 二进制数据 转为 String 类型。

```javascript
document.querySelector('input[type=button]').onclick = async function () {
     let res = await fetch('upload/db.txt') 
     let buf = await res.arrayBuffer() //返回 ArrayBuffer 对象
	 console.log(buf)
	/*
	ArrayBuffer(13) {}
		[[Int8Array]]: Int8Array(13) [104, 101, 108]	// Int 类型 8位 二进制数据
		[[Uint8Array]]: Uint8Array(13) [104, 101, 108, 108]	
		// Uint[Un int 非Int型] 类型 8位 二进制数据
		byteLength: 13	//长度
	*/
	let str = String.fromCharCode.apply(null, new Uint8Array(buf)) 
    //按照 Uint8Array 类型通过 apply()方法将 ArrayBuffer 数据解析为 String 类型。
	console.log(str) //hello world
}
```



##### blob()

作用：专门用于读取 响应体中**非固定长度**的原始二进制数据。例如：图片。返回一个 `Blob` 对象。

通过挂起一个流操作读取`response` 返回的响应体内容。返回一个 Promise 对象，此 Promise 中的 `resolve` 参数类型是 `Blob`。

> 通常都使用`blob()` 方法来完成对 `img ` 图片的请求【没有固定长度，二进制数据】，但是由于 res.blob() 方法返回的是不是直接可以被 `img` 标签的 `src` 属性直接引用的格式，需要通过 `URL.createObjectURL()`方法来构建一个适合直接被 `img` 标签引用的 `src` 路径格式。

示例 ：

```javascript
 <input type="button" value="渲染">
 <img alt="无法显示图片">
 <script>
     window.onload = function () {
         document.querySelector('input[type=button]').onclick = async function (){
             let res = await fetch('upload/qrcode_1537029859360.jpg')
             let data = await res.blob()
       //将 response 对象中的正文以 blob 格式解析并返回 Blob 对象，其中包含了size,type 属性。
             document.querySelector('img').src = URL.createObjectURL(data)
             //将 Blob 数据转化为可以直接被引用的 URL 路径格式。
             
             console.log(URL.createObjectURL(data))
             //blob:http://localhost/316bd9fe-acd9-4389-a300-68c79b9e6c26
   // Blob 解析出的二进制数据格式。会存储到 临时内存中，如果数据过大，则存储到硬盘中，过一会儿再删除。
         }
     }    
</script>
```

解析出的 Blob 对象结构如图：

![](fetch-media/blob.png)

注意：由 Blob 解析出的二进制数据格式。会以特殊格式存储到 临时内存中，如果数据过大，则存储到硬盘中，过一会儿再删除。同时，给定 `img` 标签的 `src` 属性也会是以临时存储的格式来定义。如图：

![](fetch-media/blob路径.png)



##### formData()

作用：专门用于读取 响应体中以**键值对**形式存在的表单数据。返回一个 `FormData`对象

通过挂起一个流操作读取`response` 返回的响应体内容。返回一个 Promise 对象，此 Promise 中的 `resolve` 参数类型是 `FormData`。



##### json()

作用：专门用于读取 响应体中 **JSON** 格式的正文内容，并将其解析为 `JSON` 对象返回。

通过挂起一个流操作读取`response` 返回的响应体内容。返回一个 Promise 对象，此 Promise 中的 `resolve` 参数类型是 `JSON`。

示例：

```javascript
document.querySelector('input[type=button]').onclick = async function () {
        let res = await fetch('upload/data.json') 
		let json = await res.json()  //将响应体以 JSON 格式解析，并返回最终的 JSON 对象。
		console.log(json)
}
```

![](fetch-media/Body.json().png)

##### text()

作用：专门用于读取响应体中**纯文本形式**的正文内容。返回一个 `String` 类型的文本内容。

通过挂起一个流操作读取`response` 返回的响应体内容。返回一个 Promise 对象，此 Promise 中的 `resolve` 参数类型是 `USVString【文本】`。

示例 ：

```javascript
document.querySelector('input[type=button]').onclick = async function () {
      let res = await fetch('upload/db.txt') 
	  let text = await res.text()  
      //将返回的 Response 响应体以纯文本格式解析，并返回最终的字符串内容。
	 console.log(text) //hello world
}
```



## 中止请求

如果想弃用某个已发送的请求，可通过 `AbortController` 接口对象来完成。

### AbortController 接口

 此接口是一个控制器对象，可以在某种情况下中止一个或多个DOM请求【其实是弃用】，类似于 xhr 的 `abort()` 方法。

初始化构造函数：

通过采用 `new ` 的形式构建一个 `AbortController ` 实例对象。

如：

```javascript
let controller = new AbortController()	//返回一个控制器对象实例 AbortController 
```

#### .signal 属性

作用：返回一个 `AbortController` 对象实例，可用于中止 DOM 请求。

示例：

```javascript
let ao = new AbortController() //构建一个控制器对象
console.log(ao.signal) //返回控制器对象实例。
/*
AbortSignal {aborted: false, onabort: null}
*/
```

返回的结果中：

- **aborted ： 代表是否中止了DOM请求操作，默认 false 未中止。**
  - **当执行了 `ao.abort()` 操作时，为 true。**

##### .abort() 方法

作用：中止某个 DOM 请求。

​	在不想要某个 DOM 请求的时候，可调用此方法来阻止当前已发送请求对应的响应的接收。

示例：

```javascript
window.onload = function () {
    let controller = new AbortController()  //初始化 AbortController 对象
    let signal = controller.signal  // AbortController 对象实例

    document.querySelector('#stop').addEventListener('click',async () => {
       controller.abort() //当按钮点击时，阻止请求发送。
       if(signal.aborted){ //true：代表中止成功
           console.log('Download aborted');
       }else {//false，中止失败
           console.log('Download failed');
       }
    })

    document.querySelector('#get').addEventListener('click', async () => {
       let result = await fetch('http://localhost:3000/json',{
           signal : signal
       }) //发送GET 请求。
       .then(response => {
            if (response.ok) { //请求通过
     // response.json() : 将 response 响应对象中的数据以 JSON 格式解析并返回。
                 console.log(response.json()) //输出返回的 json 数据
             }
        })
        .catch(err => {
             throw new Error(err)
        })
   })
}    
```

**注意**：当 `abort()`调用时，`fetch()`承诺不会抛出`AbortError` 错误。
