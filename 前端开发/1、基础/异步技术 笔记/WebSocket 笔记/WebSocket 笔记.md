# WebSocket 

首先了解下 Socket 与 WebSocket 的区别：

### Socket 与 WebSocket 

软件通信有七层结构，下三层结构偏向与数据通信，上三层更偏向于数据处理，中间的传输层则是连接上三层与下三层之间的桥梁，每一层都做不同的工作，上层协议依赖于下层协议。基于这个通信结构的概念。

Socket 其实并不是一个协议，是应用层与 TCP/IP 协议族通信的中间软件抽象层，它是一组接口。当两台主机通信时，让 Socket 去组织数据，以符合指定的协议。TCP 连接则更依靠于底层的 IP 协议，IP 协议的连接则依赖于链路层等更低层次。

WebSocket 则是一个典型的应用层协议。

总的来说：Socket 是传输控制层协议，WebSocket 是应用层协议。

### 概念

WebSocket 是 HTML5新推出的一种可在单个 TCP连接中进行**双向通信` [客户端 <> 服务端]`**的协议。简称  `ws`。

> 双向通信：客户端可以主动请求服务端，服务端也可以主动给客户端发送响应。

WebSocket 实现双向通信，让客户端与服务端之间的数据交互变得更加简单，它允许服务端向客户端推送数据。

且在 WebSocket 底层 API 中，浏览器与服务端只需要完成一次握手，两者之间就可以直接创建**持久性**的连接，并进行双向数据传输。 

> 持久性连接：当浏览器发送请求后，会一直处于长连接状态， 等待服务端推送数据过来，一次长连接请求占用一个服务端的通信资源

WebSocket 的出现，让双向通信成为了许多网站使用的通信技术应用，通常用于客户端与服务端之间的实时消息推送应用。

#### 实时消息推送

在以往的时候，网站为了实现服务端自动推送数据给浏览器，都是通过 `Ajax 轮询` 以及 `Loop Poll` 来实现的。

###### Loop Poll

`Loop Poll` 指的是通过采用**阻塞式模型轮询**的方式来进行请求通信【一直打电话，没回应就不挂电话】。

也就是说，客户端发起连接后，如果没消息，就一直不返回 `Response` ，直到有响应才返回，之后客户端再次建立连接，周而复始。

场景：

`客户端：啦啦啦，有没有新信息，没有的话就等有了才返回给我吧（Request）`

`服务端：额。。 等待到有消息的时候。。来 给你（Response）`

`客户端：啦啦啦，有没有新信息，没有的话就等有了才返回给我吧（Request） -loop`

##### Ajax 轮询

`Ajax 轮询` 指的是为 `ajax  `请求程序设定一个定时器【setInterval || setTimeout】，让 `ajax `在特定的时间间隔中，通过浏览器向服务端发送一次 HTTP 请求，然后由服务端返回最新的数据给客户端。

>  简而言之就是，客户端主动定时向服务端发送请求并接收最新数据。

这种传统的 `Ajax 轮询`方式有很明显的缺点：

- 浏览器需要不断的向服务端发送HTTP请求，然而 HTTP 请求有时候可能会有较长的头部字段，但是真正需要的数据可能只有其中的一小部分，显然这会造成带宽等资源的浪费。
- 且由于 ajax 是单向的，客户端不停地发送、断开请求，会增加服务器的压力，影响性能方面的提升。

#### HTTP 特性

从以上的 `Ajax轮询` 与 `Loop Poll` 实现可以看出，其实这两种方式就是在不断的建立 HTTP 连接，然后等待服务端处理，可以看出 HTTP 协议的另一个特点：**被动性**。

何为被动性呢？其实就是指 服务端不会主动联系客户端，只能由客户端发起。

HTTP 的被动性导致了一些缺陷：

- `ajax轮询` 需要服务器有很快的处理速度和资源。（速度）**处理不停断开、连接请求的速度**。

- `long poll `需要服务器有很高的并发，也就是说同时接待客户的能力。（场地大小）**处理多个客户的挂起。**

所以 `ajax轮询` 和 `long poll` 都有可能发生这种情况：

`客户端：啦啦啦啦，有新信息么？`

`服务端：月线正忙，请稍后再试（503 Server Unavailable）`

`客户端：。。。。好吧，啦啦啦，有新信息么？`

`服务端：月线正忙，请稍后再试（503 Server Unavailable）`

`然后服务端在一旁忙的要死...`

#### 双向通信机制

于是，`Ajax 轮询`  以及 `Loop Poll`逐渐被 WebSocket 的**双向通信机制**所替代。

- 双向通信：客户端发送第一次请求后，双方建立 WebSocket 连接的快速通道，在基于此快速通道时，客户端会一直监测服务端，等待数据的接收，而服务端则会主动将最新的数据推送给客户端。
- 由于 HTTP 是超文本协议，内部传输的字符串数据，而 WebSocket 最初是字符串数据，但当 WebSocket 彻底连接成功，**协议升级**完成后会转换为二进制数据，不需要再对数据进行转换之类的操作，所以性能较于以往会更高很多。
- 虽然 WebSocket 是一对一的进行通信，一旦建立连接则会一直占用服务端连接通信的资源，如果同时有很多个客户端与服务端建立 WebSocket 连接，消耗资源是肯定的；但是相比较于 `ajax 轮询` 不停请求、断开的过程来讲，WebSocket 显然比 ajax 轮询更加节省资源。

如图：

Ajax 轮询过程 =============   WebSocket 双向通信过程

![](websocket-media/Ajax轮询与WebSocket过程.png)

从以上图中可以看出，WebSocket 建立连接时，客户端会在连接最初向服务端发送一次 HTTP 请求，之后再创建WebSocket的连接，但是 WebSocket 新协议 与传统的 HTTP 通信协议是什么关系？

### WebSocket 与 HTTP

WebSocket 是一种**基于 TCP【传输层】的应用层协议**，类似于 HTTP 协议，用于客户端与服务器之间交互通信。同时，WebSocket 协议 在 TCP传输层 包含的 TLS 协议之上运行。

> TLS ：**TCP  传输层安全性协议** （英语：Transport Layer Security，缩写作**TLS**）
>
> -  TLS 由两部分组成： TLS 记录协议（TLS Record） 和  TLS 握手协议（TLS Handshake）。
>
> SSL：**安全套接层**（Secure Sockets Layer，缩写作**SSL**）【TLS的前身】
>
> 它们是一种在 TCP 传输层中包含的协议，目的是为互联网通信提供安全及数据完整性的保障

WebSocket 是 HTML5 之后才推出的通信协议，和 HTTP 基本上没有任何关系，HTTP 协议本身并没有什么变化，只不过 HTTP 是不支持持久化连接的【自定义配置的长连接，循环连接除外】。

> HTTP 本身是独立的，只有 1.0 和 1.1 两个版本，和 HTML 没有直接关系。在 1.1 版本新推出了 `keep-alive` 头，将多个 HTTP 请求合并为一个 HTTP 请求。也就是说，在一个HTTP连接中，可以发送多个Request，接收多个Response。但是请记住 `Request = Response`， 在HTTP中永远是这样，也就是说一个request只能有一个response。而且这个response也是被动的，不能主动发起。

在某些应用场景下，HTTP 不支持长连接的这一缺陷就需要有人弥补。

这时候  HTML5 推出了 支持长连接的 WebSocket 新协议，WebSocket 协议的出现使得 HTTP 协议能够支持长连接，并利用 WebSocket 双向通信的特点来取代 传统的 `Ajax 轮询` ，从而实现性能更强的实时信息传递。

换句话说，**WebSocket 是基于 HTTP 协议的实现之后，对 HTTP 协议的另一种补充形式，从而产生的新协议**。

WebSocket 与 HTTP 之间有交集，但并不是全部，HTTP 与 WebSocket 两者组合成了一个更强的通信协议。

如图：

![](websocket-media/WebSocket 与 HTTP.png)

**WebSocket 虽然是新协议，但是它并不是相对独立的，它内部其实还是基于 HTTP 协议来进行某些特殊数据的交互。WebSocket 在连接的最初期间还是需要通过 HTTP 请求来交互信息，直到最后 WebSocket 彻底连接，协议升级之后才能正式使用 WebSocket 协议。**

区别：

WebSocket 是一个持久化协议，HTTP 是一个非持久化协议。

HTTP 的生命周期通过 Request 来界定，也就是 一个 Request 只能有一个 Response，且这个 Response 是被动的，不会主动发送信息。



## 基本使用

WebSocket 通信连接的基本创建，分为前台与后台。后台以 Node.js 为例。

### 前台建立连接

`WebSocket` 在 JavaScript 当中代表是一个对象。通过 `new` 的形式创建一个 `WebSocket` 对象实例，通过此对象实例来完成 `WebSocket` 的连接。

#### `WebSocket(url,[protocol])` ：构造函数。

接收两个参数 ：

- `url` ： 要指定连接的  `URL` 连接地址。
- `protocol ` ：可选。表示 `WebSocket` 可接收的子协议。

**WebSocket 是虽然是基于 HTTP 的部分实现的新协议，但是 `WebSocket` 本身也是一种通信手段，所以，由 `WebSocket` 发起的连接，以 `ws` 或 `wss` 代表协议名。**

- ws ：普通 WebSocket 协议
  - 如： `ws://localhost:2000/echo..`

- wss ：安全 WebSocket 协议
  - 如：` wss://localhost:2000/echo..`
- 就跟 http 与 https 一样的道理。

示例 ：

```javascript
const socket = new WebSocket('ws://localhost:3000/echo') 
//初始化一个 WebSocket 对象
```

初始化好一个 `WebSocket` 对象，并定义了请求的 `url` 地址后，就可以通过 `WebSocket` 对象本身提供的 API来进行建立连接了。

### 属性

#### readyState

表示当前 WebSocket 的连接状态，主要有以下值状态：

- 0 ：表示连接尚未建立
- 1：表示连接以建立，可以进行通信
- 2：表示连接正在进行关闭
- 3：表示连接已经关闭或连接不能打开

#### bufferedAmount

描述：表示已被 `send()` 方法加入传输队列中等待，但是还没有发出的 UTF-8 文本字节数【发送时会转换为二进制数据】。

### 方法

以下是 WebSocket 对象的实例方法。前后台均可使用。

#### send()

作用：使用 WebSocket 连接推送数据。

#### close()

作用：主动关闭当前 WebSocket 的连接

### 事件

#### onmessage(evt)

描述：客户端接收服务端数据时，触发此事件。对接收到的数据进行处理。

参数：

- `evt` ：表示接收到的服务端响应数据对象
  - `evt.data` 属性：表示接收到的响应数据。

示例：

```javascript
let sock = new WebSocket('ws://localhost:3000/') //初始化 WebSocket对象
sock.onmessage = function (evt){ 
   let received_msg = evt.data
   alert("数据已接收...")
}
```



#### onerror()

描述：通信发生错误时，触发此事件。通常为网络错误，连接故障等情况。

#### onclose()

描述：执行 `close()` 方法导致连接关闭时，触发此事件。

示例：

```javascript
ws.onclose = function(){ 
   // 关闭 websocket
   alert("连接已关闭...")
}
```



#### onopen()

描述：连接建立时，触发此事件。

作用：初始化 WebSocket 连接，进行一次握手规范之后，正式建立 WebSocket 连接，往 `new WebSocket()` 传入的 `url` 路径正式发送 WebSocket 请求。

通过此 `onopen()` 方法发送的握手请求，请求会一直处于 `pending` 准备状态，准备接受服务器的响应，接受 or  不接受。同时，`type` 也变为 `websocket`，表示该请求是 `WebSocket` 请求。如：

![](websocket-media/WebSocket状态.png)

这是因为该次 `localhost` 的请求是基于 `websocket` 协议的。

示例：

```javascript
let sock = new WebSocket('ws://localhost:3000/') //初始化 WebSocket对象

sock.onopen = function (){//往 ws://localhost:3000/ 建立 WebSocket 连接通信。首先进行一次握手。
   alert('连接成功')
}
```

`WebSocket ` 对象 通过 `onopen()` 方法来创建连接与通信，但是此方法会首先发送 `一次握手的请求`。

`onopen()` 并不会一开始就执行，而是等到 客户端与服务端 一次握手之后，双方交换过确定信息，协商过后确定能建立 Socket 连接才会继续执行。

#### 何为一次握手规范?

WebSocket 前后台之间的交互是基于一次握手规范之后正式建立的。

一次握手：

​	当客户端想要向服务器发送 Socket 连接时，首先第一次发送其实是客户端申请服务器连接的请求，并不是直接创建两者之间的通信连接，而是首先询问服务器，`我[客户端]`能不能跟你创建连接，此时服务器会返回一个可以，或不可以的信息，根据此信息回馈，客户端的 Socket 最终确定是否正式建立 Socket 连接。

​	也就是说，Socket 连接是首先基于客户端与服务端两者之间协商同意的情况下才继续进行的。

就好比：

`记者小A【客户端】 跟 张总【服务端】见面：`

`记者小 A：你好，张总，我是来自 xxx 周刊的记者，我叫小A。我能采访一下你吗？【客户端申请 Socket 连接请求】`

`情况一：张总：你好，可以的【服务端可以进行 WebSocket 连接】`

`开始采访【双方正式 WebSocket 连接】：`

`记者小A：啦啦啦啦啦....`

`张总：哈哈哈哈哈哈`

`情况二：张总：不可以，我很忙【服务端拒绝进行 WebSocket 连接】`

`记者小A：再见，打扰了、、、、【申请 WebSocket 连接失败】`

过程如图：

![](websocket-media/一次握手规范.png)

前面提到，WebSocket 的首次连接是基于 HTTP 协议实现的，而WebSocket 遵循的 一次握手规范，其实就是由 HTTP 来完成的。也就是说，WebSocket第一次发送的其实是 HTTP 请求，该 HTTP 请求不同于普通的 HTTP请求，它新增加了三个 请求头信息。

> 这个就是Websocket的核心了，用于告诉 `Apache` 、 `Nginx` 等服务器：注意啦，我发起的是Websocket协议，快点帮我找到对应的助理处理~不是那个老土的HTTP。

如：

- `Sec-WebSocket-Extensions`：`permessage-defalte;client_max_window_bits`。
  - `WebSocket` 的一个描述信息。
- `Sec-WebSocket-Key` : `xxx==`。 
  - WebSocket 协议之间的认证信息。用于验证请求的服务器是否是一个 WebSocket 服务器
  - 它是一个 `base64 encode  `类型的值，这个是浏览器随机生成的。
  - `Sec-WebSocket-Key` 头的value值是一个只有 `WebSocket` 协议才会认识的值。
    - 如果对方服务器返回的信息，则代表对方服务器是一个 WebSocket 服务器。
    - 反之，则这个服务器并不是一个 WebSocket 服务器，压根就不能建立 WebSocket 连接通信。
    - 需要一个固定的值来匹配解析【WebSocket 作者写出的一种算法计算值】。
- `Sec-WebSocket-Version`: `13`。当前 WebSocket 协议的版本号。
  - 不同版本的 `WebSocket`协议，认证方式都不同。
  - 可以在多次 WebSocket 协议请求时，用来判断不同版本的 WebSocket 协议的不同处理方式。
- `Upgarde`：`websocket`。申请协议升级。
  - 代表客户端要将本次请求连接会话的协议由  `http` 协议升级为 `websocket` ，问服务端是否同意。
  - 服务器如果同意，则协议升级为 `websocket` 协议，并以 `websocket` 协议进行通信。
    - 同时`onopen()` 方法正式执行。
  - 如果服务器不同意，则协议升级失败，`websocket` 连接失败。

要真正的通过一次握手规范，就需要后台来解析由前台`WebSocket` 发送的特殊头信息并返回相应的信息给客户端，确定是否通过 一次握手规范，以及 `WebSocket` 的 `Sec-WebSocket-Key`认证信息。

只有当后台执行完`Upgrade:websocket`=>  `Sec-WebSocket-Version` => `Sec-WebSocket-Key` 这一整个过程，WebSocket的一次握手才算真正的通过。

### 后台建立连接

​	在 Node.js 后台，`WebSocket`的创建需要借助于 `net` 模块。

​	`net` 模块是基于 TCP 传输层的二进制数据通信模块，当脱离了 `http`应用层协议，需要其他更原始的协议层的时候就可以使用此 `net` 模块来完成二进制数据的交互【原始的性能更强，WebSocket 内部就是 二进制数据传输 ，HTTP 是将二进制转换为字符串传输的】。

通过 `net` 模块创建 WebSocket 服务：

```javascript
const net = require('net')
const crypto = require('crypto') //加密，Hash算法模块

//解析 HTTP头
function parseHeader(header) {
    let arr = header.split('\r\n').filter(line=> line)
    //过滤 \r\n ，每个头之间都会有 \r\n 间隔，将其解析最终返回数组
    
    arr.shift() //由于 HTTP 头信息的第一行是 GET 请求路径 HTTP1.1 这是个方法，并不是头信息，要过滤

    let headers = {}//最终的解析结果，以对象形式返回

    arr.forEach(line => {
        let [name,value] = line.split(':') 
        //每个头信息的 key value 值对应格式是 key : value ，将 key 和 value  分隔开
       
        name = name.replace(/\s+|\s+$/g,'').toLowerCase() 
        //过滤空格，并将 key 键转换为小写字母形式
        
        value = value.replace(/\s+|\s+$/g,'') //过滤 value值的空格

        headers[name] = value //添加最终解析完成的键值对数据【头信息】
    })
    
    return headers //返回最终解析的结果数组
}


let server = net.createServer(sock=> {

    //sock.once() 只有一次会话的监听事件，用于一次握手请求的处理。执行完即返回一次握手是否通过，则后续将不再执行。
    sock.once('data',buffer=> {
        //buffer : 客户端首次发送过来的 HTTP 请求，其中包含有 WebSocket 的特殊头信息
        let buf = buffer.toString()
         //由于 HTTP 协议是基于 字符串传输，所以直接字符串操作即可，但是之后的 WebSocket 协议通信则不能够以字符串类型进行解析，而是要解析二进制数据
         //因为 once() 方法只会执行一次，所以在此处可以使用
        let headers = parseHeader(buf)

        //进行 WebSocket 协议特殊头字段的过来以及认证
        //判断 客户端发送的 HTTP请求中是否有 upgrade 字段且是否为 websocket ：代表是否要进行协议升级
        if(headers['upgrade']!='websocket'){
            sock.end() //通信关闭，不进行 WebSocket 的协议升级，不允许一次握手通信建立

        }else if(headers['sec-websocket-version']!= '13'){ //判断客户端发送的 WebSocket 请求的版本是不是 13 ，如果不是，则无法进行正常解析 key 不允许建立连接
            sock.end()

        }else{//解析 Sec-WebSocket-Key 值，进行最终的 WebSocket 协议认证，如果认证成功，则代表可以进行 WebSocket通信，否则不可以
            /*websocket 的作者规定 解析sec-websocket-key 的认证信息需要如下步骤：
            1、key :http 请求中的 `sec-websocket-key` 的头信息值，用于对应验证。
            2、uuid : 一个 WebSocket 作者用于专门解析验证 `sec-websocket-key` 头信息的 id 算法数据，这是一个固定的值，'258EAFA5-E914-47DA-95CA-C5AB0DC85B11'。
                    如果符合则通过，否则代表不是 WebSocket 通信
            3、sha1(key + uuid) : 通过 crypto 模块将 得出的 key 值与 uuid 值进行加密
            4、result =>base64(sha1( key + uuid )) ： 将加密过后的值进行 base64编码转码，最终得到可以验证的值
            在以上过程中，如果其中一个步骤出错，则代表解析失败，则不能进行 WebSocket 通信【认为客户端发送过来的 Sec-WebSocket-Key 值并不是正确的】。
            */

            let key = headers['sec-websocket-key'] //取出 HTTP 请求头中包含的 `Sec-WebSocket-Key` 信息用于匹配验证
            let uuid = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11'   //固定的值，用于计算 `Sec-WebSocket-Key` 的值是否匹配，能否认证成功
            let hash = crypto.createHash('sha1')//创建命名为 sha1 的 Hash 签名算法

            hash.update(key + uuid) //将 key 值 与 uuid 连接在一起
            let key2 = hash.digest('base64') //以 base64 编码计算出结果

            // WebSocket 一次握手解析成功，返回指定的 HTTP头，表示 服务端返回认证信息，可以进行 WebSocket 连接。
            sock.write(`HTTP/1.1 101 Switching Protocols\r\nUpgrade: websocket\r\nConnection:upgrade\r\nSec-WebSocket-Accept:${key2}\r\n\r\n`) //返回最终解析成功的结果，一次握手成功。
            //101 状态码：告诉客户端协议已经切换，可以发送 WebSocket 请求了。
            //Upgrade：服务端切换的协议为 WebSocket
            //Connection：连接到的协议为 WebSocket
            //Sec-WebSocket-Accept：返回认证成功 Socket key 值，对应 Sec-WebSocket-Key。
        }
    })

    sock.on('end',()=> { //socket 连接关闭事件
        console.log('结束')
    })

})
server.listen(3000)
```

其实， `http` 模块的 `createServer()` 与 `listen()` 等方法是从 `net` 模块的中继承得来的，不同在于：

- `http` 模块的 `req、res` 是 `http` 服务自己基于 Socket 连接中分别解析出来封装的请求与响应对象。
- `net` 模块的 `sock` 是原始的 socket 连接的二进制数据

`http` 继承 `net` 相当于 应用层 `http` 继承 传输层 `TCP `  是一样的。

一次握手规范通过，正式建立 WebSocket 连接之后，请求的路径资源等待时长会改变为 `Pending` 。如图：

![](websocket-media/WebSocket之Pending状态改变.png)

`Pending`：表示为客户端会一直等待服务端的数据返回，除非服务端断开，否则会一直等待最新数据的推送。

前台发送的 WebSocket 一次握手请求的 HTTP 头信息：

```json
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Protocol: chat, superchat
Sec-WebSocket-Version: 13
Origin: http://example.com
...
```

后台一次握手通过后返回的认证 HTTP 头信息：

```javascript
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
Sec-WebSocket-Protocol: chat
```



## socket.io 库

由于 WebSocket 原生的操作比较繁杂，且无法兼容低版本浏览器，于是推出了 `socket.io` 库。

这个库的优点：

- 简单、方便：封装了原生 WebSocket 的代码操作，使得代码更加简洁。
- 兼容 IE5 等低版本浏览器。
- 自动数据解析：`socket.io` 库提供的 API 内部会自动将请求过来的数据头，内容解析成合适的格式。
- 当 WebSocket 遇到意外断开时，`socket.io` 库内部会自动重连。
- 天生对协议交互的安全性做出了一定的处理，不需要自己来做协议交互的安全性处理工作。
- 自动对 WebSocket 的协议进行升级。
- 自动处理跨域请求。不需要后台自己设置 `Access-Control-Allow-Origin` 跨域头等配置信息。

安装依赖项：

```shell
$npm i socket.io -D
```

引入，使用 ：

`socket.io` 库可在后台与前台之间共用一套资源：

后台：

```javascript
const socket = require('socket.io')
```

前台：

```html
<script src='http://localhost:8080/socket.io/socket.io.js'></script>
```

前台页面引用的 `socket.io.js` ，当发送此 `socket.io.js` 文件请求时， 后台的 `socket.io` 库会自动将请求的 `socket.io.js` 文件返回给客户端。

### 基本使用

前面提到，WebSocket 协议并不是一个独立的协议，它在建立连接最初还是会基于 HTTP 协议下来交互信息，在 HTTP 的基础上来建立客户端与服务端之间的 WebSocket 连接。

创建好最顶层的 HTTP 服务后，就需要通过 `ws.listen(http)` 方法来监听 HTTP 服务，进行协议升级了。

### `socket.listen(http)`

作用： 传入创建好的`http` 服务对象，进行监听 `http` 服务。

**一旦前台发送了关于 `ws` 协议的请求后，`WebSocket` 会自动将此请求从 `HTTP` 手中抢过来，由  `WebSocket` 协议来负责 `ws` 协议的请求处理。相反，如果前台发送的是 `http` 协议，WebSocket 则不会管。**

> ws 协议：是专属于 WebSocket 协议的协议名，除了 `ws` ，还有 `wss`。
>
> 就像 HTTP  的 http \ https 一样，当使用 `ws` 来发送请求时，表示此请求是基于 WebSocket 协议的。

示例：

```javascript
const http = require('http')
const socket = requeire('socket.io')

const httpServer = http.createServer() //监听 http 协议的请求
let wsServer = socket.listen(app) //监听 ws 协议的请求
```

监听 `http` 服务完成之后，就可以通过 `socket.on('connection')` 正式开始进行 WebSocket 连接了。

### 创建连接

#### 前台

前台要使用 `socket.io` 这个库，需手动引入。

```html
<script src="http://localhost:3000/socket.io/socket.io.js"></script>
```

注意： `socket.io.js` 解析出来的对象是由前台控制的 WebSocket对象，默认以 `io` 为命名。

##### `io.conect(url)`

作用：前台向指定的`url` 地址 发送 WebSocket 请求。基于  `ws` 协议。

- 由此方法发送的 `ws` 协议请求，会被后台的 `WebSocket` 服务截取并处理。

示例：

```html
<script src="http://localhost:3000/socket.io/socket.io.js"></script>
<script>
  window.onload = function(){
     let sock = io.connect('ws://localhost:3000/') //发送 WebSocket 请求。
  }
</script>
```



#### 后台

##### `socket.on('connection',callback)`

作用：协议升级。初始化建立后台的 WebSocket 响应连接。

- 传入 `callback` 回调函数，在 WebSocket 连接完成后，在其中定义 `ws` 协议请求的处理工作。
- `callback` 回调接收一个 `sock` 参数。
  - `sock` ：**代表前后台 WebSocket 连接后交互时，产生的 WebSocket 对象**。
  - 通过此 `sock` 对象来完成数据的推送，请求处理工作。

示例：

```javascript
const http = require('http')
const socket = requeire('socket.io')

const httpServer = http.createServer() //监听 http 协议的请求
let wsServer = socket.listen(app) //监听 ws 协议的请求

wsServer.on('connection',sock=> {
    ...
})
```

在 `socket.on('connection')` 内部主要由 `sock.emit(name,callback)` 和 `sock.on(name,callback)`  两个方法来完成推送数据，接收请求的主要工作。

### 前后台数据通信

`sock.emit` 与 `sock.on(name)` 两个方法是互相对应的。

-  `sock.emit(name)` 代表推送数据【发送请求】。
-  `sock.on(name)` 代表接收请求【响应数据】

两者之间，在前后台都使用一套 API，且互相关联，例如：

- 后台通过 `sock.emit(name)` 推送数据，前台则通过 `sock.on(name)` 接收数据。
- 前台通过 `sock.emit(name)` 发送请求，后台则通过 `sock.on(name)` 接收请求。

##### `sock.emit(name,resource)`

作用：

- 后台推送数据给客户端。前台使用 `sock.on(name)` 接收。
- 前台发送请求给服务端。后台使用 `sock.on(name)` 接收。

参数列表

- `name` ：发送给对方的数据，以`name`键定义索引。
  - 也就是前台或后台通过此 `name` 值来接收对应的请求与数据
- `resource`：前后台给对方请求、发送的数据。

 `name` ：用来表示前后台 `sock.on(name)` 与 `sock.emit(name)`两个方法交互时的关联 `key` 键。**两者`name` 值必须统一。**

示例：

```javascript
const http = require('http')
const socket = requeire('socket.io')

const httpServer = http.createServer() //监听 http 协议的请求
let wsServer = socket.listen(app) //监听 ws 协议的请求

wsServer.on('connection',sock=> {
    //推送 `user` 关键字的数据给客户端，user 包含的数据有 username，age，address
   	sock.emit('user',{username:'xxx',age:13,address:'xxx'})
})
```

前台业务处理代码一样。

使用 `sock.emit(name)` 发送数据之后，对方需通过 `sock.on(name)` 接收对应的数据。

##### `sock.on(name,callback)`

作用：接收对方发送过来的指定 `name` 键的数据。

参数列表：

- `name` ：`sock.emit()`发送过来的 `name` 键索引对应的数据。
  - `sock.on()` 通过监听指定 `name`键来接收`sock.emit()`发送过来的对应数据。

- `callback` ：处理对方通过 `sock.emit()` 发送过来的数据。
  - 注意：`callback` 回调函数的形参个数以对方发送的数据个数为准。
  - 例如前台发送了 `a,b` 两个数据，后台则 `sock.emit('name',(ab)=> {})` 定义 `a、b` 两个形参。

示例：

```javascript
const http = require('http')
const socket = requeire('socket.io')

const httpServer = http.createServer() //监听 http 协议的请求
let wsServer = socket.listen(app) //监听 ws 协议的请求

wsServer.on('connection',sock=> {
    //推送 `user` 关键字的数据给客户端，user 包含的数据有 username，age，address
   	sock.emit('user',{username:'xxx',age:13,address:'xxx'})
    
    //专门接收 `user` 键所对应的数据请求，`user`键包含的数据字段有 username,age,address
    sock.on('user',(username,age,address)=> {
        ...
    })
})
```

前台业务处理代码一样。

### 基本案例

前台：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <script src="http://localhost:3000/socket.io/socket.io.js"></script>
</head>
<body>
    <script>
        window.onload = function(){
            // socket.io.js 解析出来的 WebSocket 控制对象： io
            let sock = io.connect('ws://localhost:3000/') //发送 WebSocket 请求。

            sock.on('timer',time=> console.log(time)) 
            //监听 `timer` 键的数据，后台可通过 sock.emit() 指定 `timer` 键推送数据过来。

//向后台发送 WebSocket 请求，发送的数据由`user`键指定。后台通过 sock.on() 接收 `user` 键的请求数据。
            sock.emit('user',{ username:'huang',age:19,address:'湖南省郴州市' })
        }
    </script>
</body>
</html>
```



后台：

```javascript
const http = require('http')
const socket = require('socket.io')

let httpServer = http.createServer().listen(3000)

httpServer.on('Request',(req,res)=> {
    res.setHeader('Access-Control-Allow-Origin','*')
})

let wsServer = socket.listen(httpServer)

wsServer.on('connection',sock=> {

    //每间隔 1s 往客户端发送 `timer` 键的数据，`timer` 键的对应数据内容为 new Date().getTime()
    setInterval(function (){
        sock.emit('timer',new Date().getTime())
    },1000)

    //监听前台发送过来的 `user` 键请求。并作出处理。【内部会自动解析成前台原先发送的数据类型】
    sock.on('user',(username,age,address)=> {
        console.log(username,age,address)   
    })
})

```



