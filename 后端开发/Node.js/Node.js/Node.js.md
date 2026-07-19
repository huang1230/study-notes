# **Node**.js

## 简介

​	Node.js 是2009年由作者Ryan Dahl 编写并开源出版、它不是一门语言，也不是库。

​	Node.js 是一个基于 **Google V8引擎** 的 **JavaScript 运行时环境**。就像浏览器的 JS 执行环境。

​	不过，**Node.js 是运行在浏览器环境外的 JavaScript 运行环境【基于V8引擎】**。

​	在以往，只有浏览器环境才能编译与执行 JavaScript 代码来实现页面的交互；但是如今 Node.js  的推出，让 JavaScript 可以基于另一种运行环境而直接运行在服务器端。实现浏览器与服务器之间都统一使用 JavaScript 这一编程语言来实现交互。

​	在浏览器中，JavaScript 环境主要由ECMAScript 、DOM、BOM三部分组成，用于操作HTML页面元素与用户交互流程。

​	而 Node.js 内部并不支持DOM / BOM 程序接口【没有document，window等对象的支持】，因为Node.js 运行于服务器环境下，**封装**了 JavaScript 运行环境【Google V8引擎】与一些服务器级别的API，例如网络通信，数据库操作以及文件操作等等。

​	**Node.js 中的 JavaScript 除了不支持DOM、BOM之外，其他的基本数据类型，内置对象那些都有。**

​	更明确的说，Node.js 是一套用来编写高性能网络服务器的 JavaScript 工具包。Node.js 是一个可以快速构建网络服务及应用的平台，此平台的架构是基于 Google V8引擎的。也就是说，Node.js 其实是对 Google V8引擎作出了封装。V8引擎执行 JavaScript 的速度非常快，性能非常好。

​	其中，**Google V8引擎 就是 JavaScript 的 V8虚拟机。**可以用于解析与执行 JavaScript 代码。

### Node.js 下载/安装

- 官网：https://nodejs.org/en/ 
- 选择版本号【稳定版/开发版】
- 下载好后，一直点`next`即可
- 检测Node.js 是否安装成功，打开`cmd` 控制台输入：`node --verion/-v` 查看是否有版本号输出。有则安装成功，没有则安装失败。

#### 一些资源

- 《深入浅出 Node.js》 ：偏向于 底层理论，没有任何实战性内容，比较适合理解底层原理。
- 《Node.js 权威指南》：API讲解，没有业务，也没有实战
- JavaScript 标准参考教程：http://javascript.ruanyifeng.com/  【阮一峰大神的讲解】
- Node.js 入门：https://www.nodebeginner.org/index-zh-cn.html
- 官方API文档：https://nodejs.org/dist/latest-v9.x/docs/api/ 【dist:资源目录，可选择版本】
- 中文文档【版本比较低】：http://nodeclass.com/api/node.html
-  Node.js中文社区【CNODE】：https://cnodejs.org/
- CNODE 新手入门：https://cnodejs.org/getstart

#### 卸载Node.js 

1、进入资源管理器，卸载 Node.js 本身，删除 node.js 目录。

2、手动删除  C:\Program Files\nodejs\node_modules 目录 【这个目录是存储 Node.js 自带的 cli 脚手架与 npm 包管理器工具的】

3、手动删除  C:\User\你\node_modules\ 目录【用于存储全局第三方包资源】

只有以上这样才能彻底删除 Node.js 



### Node.js  的主要特性

​	Node.js 内部是一个**事件驱动与非阻塞式IO**模型的应用程序服务框架，Node.js 以其速度而闻名，因为它是非阻塞式的 IO。非阻塞式意味着一个请求不会等待另一个请求结束【异步】。异步这一特性使得 Node.js 成为当前吞吐量【请求/响应】最大的框架，而Java应用服务器由于**多线程机制**通常阻塞每个绑定到线程的请求，只要没有更多线程可用，服务器会停止接收请求。

#### 为什么是Node.js ?

​	Node.js 可以说是任何中小型项目的完美选择。如果你用了 TypeScript 而不是简单的 JavaScript ，那么你更将打开一个全新的世界，拥有无限的可能。这是因为 TypeScript 是 “可缩放的JavaScript”，而JavaScript 早期并不是专门用于后端开发的语言，甚至到目前为止，它仍不太适合用于后端开发。

​	JavaScript 不能成为合适的后端开发语言的主要原因之一就是 **缺少类型检查**。它在高度模块化的架构中会变得异常复杂。

​	模块化是 Node.js 中构建系统的主要方法，而且Node.js 本身也是模块化的【基于CommonJS 规范】。因此，对于构建其上的应用程序来说，自然适合遵循类似的路径。另一方面，TypeScript 是"JavaScript 的超集"，当涉及到服务端使用 Node.js 时，它添加了大量的“语法糖”。其中之一就是 类型检查，而 JavaScript 缺乏这一特性。

#### Node.js 实现并发？

​	Node.js 通过依赖一个名为**事件循环机制【Event Loop】**的运行时结构来实现其“特性”。

​	事件循环机制是每个Node.js 应用程序的核心，因为Node.js 通过它可以实现高输入和输出【IO】。它的工作方式是高度依赖于**异步编程概念**来实现应用程序无阻塞。即：请求/语句2不等待1完成，并且请求/语句3不等待请求/语句2 完成，然后才能继续。这同样适用于需要由运行时执行的每个其他任务。

#### Node.js 设计模式

​	所有 Node.js 应用程序都是基于 “ **观察者【observer】** " 设计模式设计的。因此，对于 Node.js 开发人员来说，了解这个设计模式是如何工作的是非常重要的，特别是如果来自不同的环境将这种模式抽象出来的情况。

​	当然，你也不用担心这个模式的难度。在 Node.js 中有几种编程方式供选择。 Node.js 7.6 基于新的 JavaScript 规范【ES6】已经实现，这个技术被称为 异步/等待【Promise / async await】。开发者必须确保至少使用 Node.js 7.6及更高版本。

​	就像其他技术一样，Node.js 也有其优点和缺点。

Node.js 的主要优点是 Node.js 在吞吐量【请求/响应处理】方面速度非常快。缺点是在构建大型企业级应用时，如果你用的是 JavaScript 而不是 TypeScript ，在可维护性方面会变得异常复杂。

因此，TypeScript 才是实现企业级应用的标准。

​	虽然 Node.js 可以应用于服务器，但是由于Node.js 出现的时长只有短短的10年左右。它自身的语言特性，社区，提供的库等方面都还不太成熟，所以它不适合用于大型项目开发的独立后台编程语言，更多的是用于**中间层**，结合其他成熟的后台语言【如：Java】及带有的框架集【如：SSM,SpringBoot等微服务框架】来开发整个项目。

#### 	为什么要用中间层

性能：

​	后端出于 **性能** 和别的原因，提供的数据接口所返回的 **数据格式也许不太适合前端 直接使用**。
前端所需的 **排序功能**、 **筛选功能** ，以及到了【views】视图层的 **页面展现**，也许都需要 **对接口** 所提供的 **数据进行二次处理** 。这些处理虽可以放在前端来进行，但也许数据量一大便会浪费浏览器性能。因而现今，增加node端便是一种良好的解决方案，在 Node.js 构建的中间层中对后台数据接口返回的数据处理为适合前台使用的格式，并最终返回给前台直接使用。

安全性：

​	其次，中间层的主要作用就是用于**封装主服务端的核心模块**。在以往的前后端开发模式中是存在有安全隐患的，以前的前端是直接访问后台数据的，这相当于是直接将后台的隐私信息全部暴露给了前台，这对于服务器端来说是不利的。为此，使用 Node.js 来封装服务端的后台数据接口，**介于前台与后台之间**。当前台想要发送请求时，Node.js 代表的中间层来负责接收请求并由中间层自己去访问后台的数据，并将后台数据进行一定的处理后返回给前台，这就相当于在前后台的数据交互中多个一层来代理两者之间的数据交互操作。

​	**其目的就是为了保护服务端的数据，同时降低主服务器的复杂度，主服务器只需要提供数据接口即可，让中间层来负责承担缓存，代理，请求/响应【IO】处理等事务**。

​	Node.js 所代表的中间层很像代理，但是它却比代理能做的更多，它除了能代理请求/响应处理之外，还能用于做**缓存**处理，也就是说后台发送给前台使用的数据可以在中间层中停留，当前台想要再次调用此数据时，直接在中间层中拿取即可，提高了 Web服务器的性能效率，及安全性。

于是最近流行的项目构建流程：【Vue /React/Angular】 + Node.js + 【SSM+SpringBoot微服务】

- ​	Vue等前端框架配合 Ajax 搭建前台页面与用户交互流程。
- ​	Node.js 搭建数据交互中间层，实现前后台交互的处理以及缓存应用。
- ​	Spring全家桶搭建后台程序数据接口以及微服务架构。
- ​	Linux 系统搭建Web服务器【Apache：构建IP，域名等虚拟主机 】与 指定类型【关系型，文件型】数据库存储大量数据，由后台程序的数据传输协议请求操作数据【例如：JDBC】。

现如今，企业项目的前后端构建已经从高耦合逐渐向前后端分离方向发展。

#### Node.js的优点

#####       1、基于V8虚拟机，可构建高性能服务器

​       V8引擎本身使用了一些最新的编译技术。这使得用Javascript这类脚本语言编写出来的代码与用C这类高级语言写出来的代码性能相差无几，却节省了开发成本。对性能的苛求是Node的一个关键因素。 Javascript是一个事件驱动语言，Node利用了这个优点，编写出可扩展性高的服务器。Node采用了一个称为“事件循环(event loop）”的架构，使得编写可扩展性高的服务器变得既容易又安全。提高服务器性能的技巧有多种多样。Node选择了一种既能提高性能，又能减低开发复杂度的架构。这是一个非常重要的特性。并发编程通常很复杂且布满地雷。Node绕过了这些，但仍提供很好的性能。

#####       2、单线程

​      Node.js可以在不新增额外线程的情况下，依然可以对任务进行并行处理 —— Node.js是单线程的。它通过事件轮询（event loop）来实现并行操作，对此，我们应该要充分利用这一点 —— 尽可能的避免阻塞操作，取而代之，多使用非阻塞操作。

#####       3、可利用Javascript进行后台开发

​      虽然让Javascript运行于服务器端不是Node的独特之处，但却是其一强大功能。不得不承认，浏览器环境限制了我们选择编程语言的自由。任何服务器与日益复杂的浏览器客户端应用程序间共享代码的愿望只能通过Javascript来实现。虽然还存在其他一些支持Javascript在服务器端 运行的平台，但因为上述特性，Node发展迅猛，成为事实上的平台。

#####       4、非阻塞IO

​      Node采用一系列“非阻塞”库来支持事件循环的方式。本质上就是为文件系统、数据库之类的资源提供接口。向文件系统发送一个请求时，无需等待硬盘（寻址并检索文件），硬盘准备好的时候非阻塞接口会通知Node。该模型以可扩展的方式简化了对慢资源的访问， 直观，易懂。尤其是对于熟悉onmouseover、onclick等DOM事件的用户，更有一种似曾相识的感觉。

#####       5、RESTful API

RESTful API 是针对于目前前后端开发应用程序所整理的一套互联网应用程序API设计规范。

> API：数据接口。

网络应用程序，分为前端和后端两个部分。当前的发展趋势，就是前端设备层出不穷（手机、平板、桌面电脑、其他专用设备......）。

因此，必须有一种统一的机制，方便不同的前端设备与后端进行通信。这导致API构架的流行，甚至出现["API First"](http://www.google.com.hk/search?q=API+first)的设计思想。[RESTful API](http://en.wikipedia.org/wiki/Representational_state_transfer)是目前比较成熟的一套互联网应用程序的API设计理论。我以前写过一篇[《理解RESTful架构》](http://www.ruanyifeng.com/blog/2011/09/restful.html)，探讨如何理解这个概念。

**RESTful API 是一种架构或思想，它声明了接口设计原则和约束条件，统一开发规范，便于团队协作开发**。

###### 一、协议

API与用户的通信协议，总是使用[HTTPs协议](http://www.ruanyifeng.com/blog/2014/02/ssl_tls.html)。

###### 二、域名

应该尽量将API部署在专用域名之下。

> ```javascript
> https://api.example.com
> ```

如果确定API很简单，不会有进一步扩展，可以考虑放在主域名下。

> ```javascript
> https://example.org/api/
> ```

###### 三、版本（Versioning）

应该将API的版本号放入URL。

> ```javascript
> https://api.example.com/v1/
> ```

另一种做法是，将版本号放在HTTP头信息中，但不如放入URL方便和直观。[Github](https://developer.github.com/v3/media/#request-specific-version)采用这种做法。

###### 四、路径（Endpoint）

路径又称"终点"（endpoint），表示API的具体网址。

在RESTful架构中，每个网址代表一种资源（resource），所以网址中不能有动词，只能有名词，而且所用的名词往往与数据库的表格名对应。一般来说，数据库中的表都是同种记录的"集合"（collection），所以API中的名词也应该使用复数。

举例来说，有一个API提供动物园（zoo）的信息，还包括各种动物和雇员的信息，则它的路径应该设计成下面这样。

> - https://api.example.com/v1/zoos
> - https://api.example.com/v1/animals
> - https://api.example.com/v1/employees

###### 五、HTTP动词

对于资源的具体操作类型，由HTTP动词表示。

常用的HTTP动词有下面五个（括号里是对应的SQL命令）。

> - GET（SELECT）：从服务器取出资源（一项或多项）。
> - POST（CREATE）：在服务器新建一个资源。
> - PUT（UPDATE）：在服务器更新资源（客户端提供改变后的完整资源）。
> - PATCH（UPDATE）：在服务器更新资源（客户端提供改变的属性）。
> - DELETE（DELETE）：从服务器删除资源。

还有两个不常用的HTTP动词。

> - HEAD：获取资源的元数据。
> - OPTIONS：获取信息，关于资源的哪些属性是客户端可以改变的。

下面是一些例子。

> - GET /zoos：列出所有动物园
> - POST /zoos：新建一个动物园
> - GET /zoos/ID：获取某个指定动物园的信息
> - PUT /zoos/ID：更新某个指定动物园的信息（提供该动物园的全部信息）
> - PATCH /zoos/ID：更新某个指定动物园的信息（提供该动物园的部分信息）
> - DELETE /zoos/ID：删除某个动物园
> - GET /zoos/ID/animals：列出某个指定动物园的所有动物
> - DELETE /zoos/ID/animals/ID：删除某个指定动物园的指定动物

###### 六、过滤信息（Filtering）

如果记录数量很多，服务器不可能都将它们返回给用户。API应该提供参数，过滤返回结果。

下面是一些常见的参数。

> - ?limit=10：指定返回记录的数量
> - ?offset=10：指定返回记录的开始位置。
> - ?page=2&per_page=100：指定第几页，以及每页的记录数。
> - ?sortby=name&order=asc：指定返回结果按照哪个属性排序，以及排序顺序。
> - ?animal_type_id=1：指定筛选条件

参数的设计允许存在冗余，即允许API路径和URL参数偶尔有重复。比如，GET /zoo/ID/animals 与 GET /animals?zoo_id=ID 的含义是相同的。

###### 七、状态码（Status Codes）

服务器向用户返回的状态码和提示信息，常见的有以下一些（方括号中是该状态码对应的HTTP动词）。

> - 200 OK - [GET]：服务器成功返回用户请求的数据，该操作是幂等的（Idempotent）。
> - 201 CREATED - [POST/PUT/PATCH]：用户新建或修改数据成功。
> - 202 Accepted - [*]：表示一个请求已经进入后台排队（异步任务）
> - 204 NO CONTENT - [DELETE]：用户删除数据成功。
> - 400 INVALID REQUEST - [POST/PUT/PATCH]：用户发出的请求有错误，服务器没有进行新建或修改数据的操作，该操作是幂等的。
> - 401 Unauthorized - [*]：表示用户没有权限（令牌、用户名、密码错误）。
> - 403 Forbidden - [*] 表示用户得到授权（与401错误相对），但是访问是被禁止的。
> - 404 NOT FOUND - [*]：用户发出的请求针对的是不存在的记录，服务器没有进行操作，该操作是幂等的。
> - 406 Not Acceptable - [GET]：用户请求的格式不可得（比如用户请求JSON格式，但是只有XML格式）。
> - 410 Gone -[GET]：用户请求的资源被永久删除，且不会再得到的。
> - 422 Unprocesable entity - [POST/PUT/PATCH] 当创建一个对象时，发生一个验证错误。
> - 500 INTERNAL SERVER ERROR - [*]：服务器发生错误，用户将无法判断发出的请求是否成功。

状态码的完全列表参见[这里](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)。

###### 八、错误处理（Error handling）

如果状态码是4xx，就应该向用户返回出错信息。一般来说，返回的信息中将error作为键名，出错信息作为键值即可。

> ```javascript
> {
>  error: "Invalid API key"
> }
> ```

###### 九、返回结果

针对不同操作，服务器向用户返回的结果应该符合以下规范。

> - GET /collection：返回资源对象的列表（数组）
> - GET /collection/resource：返回单个资源对象
> - POST /collection：返回新生成的资源对象
> - PUT /collection/resource：返回完整的资源对象
> - PATCH /collection/resource：返回完整的资源对象
> - DELETE /collection/resource：返回一个空文档

###### 十、Hypermedia API

RESTful API最好做到Hypermedia，即返回结果中提供链接，连向其他API方法，使得用户不查文档，也知道下一步应该做什么。

比如，当用户向api.example.com的根目录发出请求，会得到这样一个文档。

> ```javascript
> {"link": {
> "rel":   "collection https://www.example.com/zoos",
> "href":  "https://api.example.com/zoos",
> "title": "List of zoos",
> "type":  "application/vnd.yourformat+json"
> }}
> ```

上面代码表示，文档中有一个link属性，用户读取这个属性就知道下一步该调用什么API了。rel表示这个API与当前网址的关系（collection关系，并给出该collection的网址），href表示API的路径，title表示API的标题，type表示返回类型。

Hypermedia API的设计被称为[HATEOAS](http://en.wikipedia.org/wiki/HATEOAS)。Github的API就是这种设计，访问[api.github.com](https://api.github.com/)会得到一个所有可用API的网址列表。

> ```javascript
> {
> "current_user_url": "https://api.github.com/user",
> "authorizations_url": "https://api.github.com/authorizations",
> // ...
> }
> ```

从上面可以看到，如果想获取当前用户的信息，应该去访问[api.github.com/user](https://api.github.com/user)，然后就得到了下面结果。

> ```javascript
> {
> "message": "Requires authentication",
> "documentation_url": "https://developer.github.com/v3"
> }
> ```

上面代码表示，服务器给出了提示信息，以及文档的网址。

###### 十一、其他

（1）API的身份认证应该使用[OAuth 2.0](http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html)框架。

（2）服务器返回的数据格式，应该尽量使用JSON，避免使用XML。

### Google V8 引擎

>​	Google V8 是Google的开源高性能JavaScript和WebAssembly引擎，用C ++编写。它用于Chrome和Node.js等。它实现[ECMAScript](https://tc39.es/ecma262/)和[WebAssembly](https://webassembly.github.io/spec/core/)，并在Windows 7或更高版本，macOS 10.12+以及使用x64，IA-32，ARM或MIPS处理器的Linux系统上运行。V8可以独立运行，也可以嵌入到任何C ++应用程序中。
>
>> WebAssembly	简称 Wasm，是基于堆栈虚拟机的二进制指令格式。
>
>> 事实上，WebAssembly 最大的优点莫过于可大幅度提升 Javascript 的性能。
>
>> ​	WebAssembly 的设计目标：定义一个可移植，体积紧凑，加载迅速的二进制格式为编译目标，它可以用来编译C、C++、Rust、JavaScript等高级语言为二进制数据，而此二进制格式文件将可以在各种平台（包括移动设备和物联网设备）上被编译，然后发挥通用的硬件性能以原生应用的速度运行，其次，WebAssembly 还支持在 Web上部署客户端和服务端应用程序。
>
>> 也就是说，**WebAssembly 可以将 JavaScript 的代码编译成二进制字节码文件在各个平台上运行，或者将JavaScript 结合其他例如C、C++等高级语言共同编译成二进制字节码文件运行，从而提升应用程序的性能。**
>
>> ​	就像 Java 的 jre跟 jdk，jre是Java的运行时环境【引擎】，也就是 **JVM虚拟机**；负责编译`.java`文件为`.class`二进制字节码文件在计算机中执行，而 jdk 就是Java的开发环境，其实就是Java API库，负责提供内置对象，数据类型等等API的接口等工具为开发人员适用以开发 Java 应用程序。

​	也就是说，Node.js 依赖于 Google V8 引擎实现了一个可以**跨多系统终端的 JavaScript 环境**；

​	Google V8 引擎内部支持 JavaScript 编程语言来实现开发，内置 WebAssmbly引擎来实现跨平台运行。其次，Google V8引擎也提供了IO文件流，http协议服务，网络通信服务 及数据库操作等后台程序才能做到的功能，它提供了一定的API来为 JavaScript 语法开发后台应用程序，实现前后台都是JavaScript编程语言在控制。

​	而这一切，都是前台的浏览器引擎与后台的 Google V8引擎在实现处理。

​	浏览器提供了 JavaScript 引擎，在客户端 ，JavaScript 可以用浏览器提供的 XMLHTTPRequest 对象结合来实现网络通信向服务器发送请求的技术方案  ajax，而服务器端也是使用基于 V8 引擎的 JavaScript 来接收请求，并访问后台返回数据【或直接访问数据库】。这一过程的实现，都是基于前后端 JavaScript 的引擎都实现了同一个 HTTP 传输协议来完成的。如图：

![](Node.js-media\JavaScript前后端引擎之间的实现过程.png)

## nvm 版本管理

全称 Node.js Version Management 【Node.js 版本管理工具】

为了解决 Node 各个版本之间存在不兼容现象，nvm 可以让你在同一台机器上**安装和切换不同版本的 Node.js**。

### 下载、安装

  可在[此 github](https://github.com/coreybutler/nvm-windows/releases)上下载最新版本,本次下载安装的是windows版本。打开网址我们可以看到有两个版本：

- nvm-noinstall.zip：绿色免安装版，但使用时需进行配置。
- nvm-setup.zip：安装版，推荐使用

### 测试

安装完后，cmd 输入 `nvm` 指令，查看是否安装成功。

![](Node.js-media/nvm.png)

### 基本指令

#### `nvm list [n]`

查看本地安装的所有 Node.js 版本。

> list 可简写成 ls

可选参数 `n` ：

- `-romote` 列出所有可安装的 Node 版本号 

#### `nvm install <v> [arch]`

安装指定版本 <version> 的 Node.js。

可选参数`[arch]`

- 安装 32 位 / 64 位的 Node

#### `nvm use <v>`

使用指定版本 <version> 的 Node.js。

#### `nvm uninstall <v>`

卸载指定版本 <version> 的 Node.js。

#### `nvm arch` 

显示 Node 是运行在 32 位还是 64 位。

#### `nvm on`

开启 Node.js 版本管理。

#### `nvm off `

关闭 Node.js 版本管理。

#### `nvm version`

> version 可简写成 v

显示 nvm 版本号。

#### `nvm proxy [url]`

设置下载代理。

- 可选参数 `[url]`
  - 显示当前代理。将url设置为none则移除代理。

#### `nvm node_mirrot [url]`

设置node镜像。默认是https://nodejs.org/dist/。

如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。

#### `nvm npm_mirror [url]`

设置npm镜像。https://github.com/npm/cli/archive/。

如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。

## node 命令

node 命令是 Node.js 自身内置的命令行，它不同于 `npm` 包管理命令集。

`node` 命令只服务于 Node.js 本身。主要有以下功能：

### 常用功能

#### 查看版本

```shell
node --version 
```

#### 编译、执行`.js` 文件

如果要对某个 编写好的`.js` 文件编译执行，需要执行`node` 命令的目录**同步**到 `.js`文件的目录中，`node` 命令才能在当前目录找到对应的`xxx.js` 文件并编译，执行。

注：按 `tab` 键自动补齐文件名。

 ```shell
node xxx.js
 ```

### REPL 交互式环境

REPL 是一个Node.js 集成的一种交互式运行环境。它既可用于独立程序也可很容易地被集成到其它程序中。

它的全称是：

- Read：等待输入，并读取输入的代码
- Eval：执行输入的代码，求值
- Print：输出执行结果
- Loop：等待输入，以循环以上三个步骤

简而言之，REPL 交互式环境就是可以提供代码编写以及执行代码的平台环境。

在这个环境中我们可以很方便地做一些简单的应用程序的调试。类似于浏览器的控制台【也是一个REPL环境】。

进入REPL环境：直接 在 `cmd` 控制台，任何路径下输入 `node` 命令回车即可进入REPL 交互式环境。

这个面板是处于 Node.js 环境下的。

```shell
node 回车键 
> ......【编写JS代码】
```

在REPL环境中，我们可以定义，操作变量，函数以及一些逻辑表达式等等，就像正常的编写代码一样。

如图：

![](Node.js-media/node命令.png)

   

- Ctrl+C 两次退出编辑面板。

#### 基础命令

- .break：书写一个多行函数的中途想要放弃该函数的书写或重写该函数时候，该命令可以返回到命令提示符的起点处。或者是按下两次的ctrl+c
- .clear：清除REPL运行环境上下文对象中保存的所有变量与函数。
- .exit：退出REPL运行环境。
- .help：显示所有基础命令。
- .save：REPL环境中输入的所有表达式保存到一个文件中。
- .load：把文件中的所有表达式载入到REPL的环境中。

### nodemon 自动重启服务

通过使用一个 基于Node.js 开发 的一个第三方命令行工具`nodemon `，来帮助频繁修改代码后重启服务器问题。

安装到 node 全局环境：

```shell
$ npm install --global nodemon
//在任意目录都可以执行此命令，也就是说，所有需要 --global 来安装的包都可以在任意目录下执行。
```

使用：

未安装 `nodemon` 工具之前，编译执行 `.js` 文件都是，通过 `node` 命令来完成的，这个命令的执行，在每次文件代码修改完毕之后，都需要手动重新执行一遍命令，重新开启服务器。

```shell
$node ./app.js
```

而有了 `nodemon` 工具之后，就可以通过 `nodemon` 指令来代替 `node` 指令。通过`nodemon` 指引编译执行的文件，它会监听文件代码的改动。只要此文件的代码修改并 Ctrl+S 保存之后，就会自动帮我们重启服务器。

```shell
$nodemon ./app.js
```

## npm 

​	npm 是世界上最大的开源库生态系统，就像Java 的 maven【jar包管理库】一样。

​	基于 Node.js 开发的一个资源包管理系统，存储的资源大多数都涉及前端开发的插件，库，框架等等。例如：less，jquery，zepto.js 等等。

​	`npm` 包管理工具出现的主要目的就是为了让开发人员不必去各种库官网去下载相应的资源，只需要输入指定命令及资源名即可下载安装，提高开发效率。

​	在 npm 中以**包** 为单位存储资源。通过在`cmd` 控制台中，输入 `npm` 工具自带的命令集来下载资源、或操作 `npm` 包管理工具。

​	在安装Node.js 的时候默认会自动安装 `npm` 包管理系统在用户计算机的`/AppData/Roming/npm` 路径下，此路径存储的不仅是 `npm` 工具所用到的文件；同时，通过`npm` 工具下载的资源都会默认存储到 `npm/node_module` **全局目录**下。可以通过指令修改资源安装路径为**局部目录**。

### 概述

​	npm 是集成在 Node.js 环境中的 包管理工具。全称为 node package manager 【node 包管理工具】

​	npm 官网：https://www.npmjs.com/  

​	它就像一个类似于GitHub的代码托管平台，它与GitHub不同的是，npm主要采用命令行的形式实现开发人员之间的代码共享，GitHub则是通过网站的形式实现代码共享。

​	npm 将每个开发人员上传准备共享的代码应用程序放置在一个巨大的注册表【数据库】中【单位/应用程序包】，存储好相应的信息，每当其他用户通过命令行访问npm 想要在线下载 npm 中的应用程序包时都会内部通过HTTP协议来连接到 npm 官方的注册表中，按照用户输入的命令，查看用户想要下载的资源，并给予用户通过网络直接下载的权利。

​	例如：

```shell
 npm install -g 资源名
```

使用 -g 管理员权限将资源安装到系统全局环境中也就是当前用户的APPData目录下，否则安装到当前目录下

一次性安装多个资源：

```shell
npm install 资源名1 资源名2 资源名3
```

npm 所下载的所有资源都会存储在当前目录的 `node_modules` 目录中，这个目录是npm 目录的第三方资源库所在地。

### 作用

- 允许用户从npm服务器下载别人编写的第三方包到本地使用。
- 允许用户从npm服务器下载并安装别人编写的命令行程序到本地使用。
- 允许用户将自己编写的包或命令行程序上传到NPM服务器供别人使用。

除了 npm 还有很多命令行的工具。如：javac、gulp、Git、webpack等等。



### 基本命令

npm 除了有一个网站，它还是一个单独的命令行应用程序，所以也有版本的概念。

查看 npm 包管理工具的版本号

```shell
npm -v
```

更新 npm 为最新版本

```shell
npm -g install npm
```



### 常用命令

##### 初始化

- npm init ： 初始化 `package.json` 包说明文件
  - npm init -y ：可以跳过向导，快速生成 `package.json` 包说明文件，所有选项采用默认。

##### 安装

- npm install 【install 可简写成 i 】   ： 
  - 一次性将 `package.json` 文件中的`dependencies` 属性中所有的依赖项包全部安装。
- npm install 包名   ：  单纯的只下载某个第三方资源包
- npm install 包名@x.x.x ： 安装指定版本的第三方包。
- npm install --save 【--save 可简写成 -S】：
  - 下载且保存依赖项（`package.json` 中的 `dependencies `  属性中）	可简写成 npm i  包名 -S
  - 等同于 npm install --no-save
- npm install --save-dev 【-dev 可简写成 -D】
  - 下载且保存依赖项（`package.json` 中的 `devDependencies`  属性中）	可简写成 npm i  包名 -D

`npm i xx -S` 和 `npm i xx -D` 的区别：

- `npm i xx -S`  即 `npm install xx --save` : 表示将第三方模块依赖项写入到 `dependecies` 属性中。
  - `dependecies` 属性中的第三方模块只用于**开发环境**。

- `npm i xx -D` 即 `npm install xx --save-dev` ：表示将第三方模块依赖项写入到 `devDependencies` 属性中。
  - `devDependencies` 属性中的第三方模块只用于**生产环境**。
- 生产环境与开发环境的理解：
  - 例如 开发一个前端项目，在项目中需要使用 gulp 来构建项目的开发与本地运行环境，这时第三方模块就要放到 `devDependencies`  属性中。 
  - gulp 是你用来压缩代码、打包等的工具，程序实际运行并不需要这个功能，所以放在 `dev` 里 就 ok 了。
  - 你写程序需要用来 `element-ui`，生产环境运行项目时，肯定会需要用到 `element-ui`，所以这时就可以将 `element-ui` 的依赖项写入到 `devDependencies`  。
  - 简单理解就是：在本地开发项目测试时用到的插件就可以放入`dependecies` ，而需要上线与其他后台、数据库交接实现项目发布运行时，就需要将用到的插件放入到 `devDependencies` 属性中。

##### 卸载

- npm uninstall 包名：
  - 单纯的卸载某个资源包，如果有 `dependencies`依赖项则会保存依赖项信息。可简写成  npm un 包名
- npm uninstall --save 包名
  - 卸载资源包的同时清除在 `dependencies` 中的依赖项信息。可简写陈 npm un -S 包名

##### 查看 

###### 模块列表查看

- npm list <packagename>
  - 查看某个模块是否已安装
- npm list --depth=0
  - 深度查看当前项目中 (node_modules) 安装了哪些第三方模块
  - –depth 表示深度，我们使用的模块会有依赖，深度为零的时候，不会显示依赖模块
- npm list --depth --global
  - 查看全局环境中安装了哪些第三方模块
  - npm 的全局环境就是 npm 所默认安装的位置【AppData 目录下】

###### 配置信息查看

- npm config set registry=https://registry.npm.taobao.org

  - 设置 npm 的某个配置信息 ,例如 registry 属性

- npm config get registry # https://registry.npmjs.org/

  - 单独查看 npm 的某个配置信息，例如 registry 属性

- npm  config list

  - 实时查看 npm 的简要配置信息

  - ```shell
    #; cli configs
    #metrics-registry = "https://registry.npmjs.org/"	//服务器映射地址
    #scope = ""
    #user-agent = "npm/6.4.1 node/v8.16.0 win32 x64"	// npm 版本
    
    #; builtin config undefined
    #prefix = "C:\\Users\\Administrator\\AppData\\Roaming\\npm"	// npm 工具安装所处的全局环境
    
    #; node bin location = C:\Program Files\nodejs\node.exe	//执行 npm 的应用程序 node.exe
    #; cwd = C:\Users\Administrator	
    #; HOME = C:\Users\Administrator
    ```

- npm config ls -l

  - 查看 npm 的详细配置信息

###### 模块信息查看

- npm info <package name>

  作用：查看某个未安装的第三方包的详细信息，包括它的版本号、简介内容、更新时间等等信息。适用于在不知道安装某个第三方包时的具体哪个版本时。

##### 使用帮助

- npm help ： 查看 npm 命令使用帮助
- npm <命令>  --help ： 查看某个命令的使用帮助。例如 ： npm instanll --help
- npm docs ： 查看官网文档

##### 资源检索

- npm search vue ：检索 vue 的资源，可指定 `--registry` 源镜像网站

##### link 链接全局

`package.json` 中的 **`bin` 属性可以通过 `key:value` 的形式将当前项目的某个可执行文件映射到命令行中使用**。

```json
{ 
	"bin": {
        "zyues": "./act.config.js"
    }
}
```

在命令行中输入 `act`，便可执行 `./act.config.js` 文件进行处理。该文件首行必须是 ：

```shell
#!/usr/bin/env node
```

代表在 Node.js 的环境下运行。但此时，`zyues` 命令由于没有被 Node.js 全局的环境变量所识别到，所以会报出如下错误：

![](./Node.js-media/npm link2.webp)

这时候就**可以通过 `npm link`，将当前项目发送一个全局链接到 Node.js 的安装目录下进行全局命令注册，便于全局启动项目**：

![](./Node.js-media/npm link.webp)

这样，再次输入 `act` 命令就可以执行当前项目的 `./act.config.js` 文件了。

### cnpm

由于 npm 存储包文件的服务器是在国外，有时候国内访问会被墙，速度很慢。

所以，淘宝开发团队便自行开发了一个镜像资源网站，将 npm 在国内做了一个备份。叫做 cnpm。

cnpm 是 `npmjs.org` 在国内的镜像资源网站 ： 淘宝镜像网站【http://npm.taobao.org】，可以用 cnpm 来代替npm 使用。

cnpm  与国外的服务器同步频率为 10 分钟一次，也就是说 cnpm  会在 每 10分钟对 npm 服务器进行一次更新的备份，以达到与国外的 npm 服务器资源同步的效果。

使用 cnpm 的好处是下载内容时会比较快，但是下载的包可能不是最新的。

安装 cnpm :

```shell
npm install --global cnpm

#-- global 表示安装到全局，而非当前目录，不能省略，否则不管用。可以简写成 -g
```

示例：

```shell
//使用国外服务器下载资源，速度较慢
$npm install jquery --save

//使用国内淘宝镜像服务器下载资源，速度较快
$cnpm install jquery --save
```

如果不想安装 `cnpm` 但是又想使用淘宝的服务器来下载，可以在每次使用 `npm` 下载资源包输入以下指令：

```shell
npm install jqeury --registry=https://registry.npm.taobao.org
```

表示**临时**将 `npm` 的资源映射网址改为 淘宝的镜像服务器。

也可以将 `npm` 的  `registry` 这个属性**永久性**的改为淘宝的镜像服务器：

```shell
npm config set registry=https://registry.npm.taobao.org
# 配置 npm 的 registry 属性的内容为 淘宝的镜像服务器网站
```

注意：npm 与 cnpm 不能混合使用，一个项目使用 cnpm 就得使用到底，不能中途改为 npm 命令，否则会出现混乱。如果发生这种情况，则将 `node-modules` 目录删除，再重新执行 `npm/cnpm  install` 名即可。

### node_module 目录

这个目录是专门用于存放项目中通过 `npm `工具下载的所依赖的第三方库资源。

一个项目有且仅有一个 `node_modules` 目录。

一旦输入了 npm 安装指令:

```shell
npm install 资源名
```

Node.js 会自动创建 `node_modules` 目录并将下载的资源存放在其中。

同时，此`node_modules` 目录还需要依赖 `package.json ` 包说明文件在项目中使用。

### package.json 包说明文件

​	在每一个项目根目录中，必须要有一个 `package.json ` 文件。

​	这个文件的作用是描述当前项目所依赖的第三方信息，以及项目中的其他各种信息，相当于项目使用说明书。

​	可以通过 `npm init` 初始化项目的 `package.json ` 说明文件，并在控制台中通过向导来完成 `package.json` 说明文件对于当前项目的配置信息。

​	示例：

```shell
$ npm init
```

输入后会有以下向导，通过这些向导自定义输入并配置当前项目的说明信息。

> Press ^C at any time to quit. // Ctrl+C 退出 package.json 文件的编写配置向导

- package name: (src) 	【项目名称，默认为当前目录名 】

  - 注意：此属性值，不能与第三方模块名称相同，否则会起冲突！

- version: (1.0.0)  【项目版本号，默认为1.0.0】

- description:      【项目的描述信息】

- entry point: (index.js)    【加载项目的入口文件，如果不输入回车下一步，默认以 index.js 为入口文件】

  - 在 `package,json ` 文件中会以 `main` 属性展示。如：

  - ```shell
    "main": "index.js"
    ```

- main : 表示当前项目的入口文件。可以被外部引用。【如果是 私有项目，则可以不需要此配置项】

- test command:    【当前项目的测试命令，可输入多个】

  - 在 `package,json ` 文件中会以 `scripts`属性展示。如：

  - ```javascript
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1",	//默认指令
        "build": "babel src -d dist" 
         //自定义的指令，前面是 npm run 运行的指令属性名，后面是最终运行的指令
     }
    ```

  - `scripts` 属性中都是项目的脚本运行测试指令，可通过 `npm run build` 来运行测试指令。

- git repository:       【如果当前项目放置在了 GitHub上，可在此输入 项目的 GitHub链接地址】

  - 在 `package,json ` 文件中会以 `repository`属性展示。如：

  - ```javascript
    "repository": {
        "type": "git",
        "url": "null"
    }
    ```

  - type ： 是项目放置的代码托管平台，url ： 是项目在代码托管平台所使用的 url 链接地址。

- keywords:      【项目的关键词，如果想要被搜索到此项目，可在此为项目配置关键词】

- author:           【项目的作者】

- license: (ISC) :    【项目开源许可，直接回车即可【默认以 ISC 为标准】

- private : true / false ，表示当前项目是否是私有项目，true 则不会发布到 npm 的线上仓库中。

- `bin`：表示

示例：

```javascript
{
  "name": "project",
  "version": "0.0.1",
  "description": "这是一个测试项目",
  "main": "index.js",
  "scripts": {
    "test": "babel src -d dist"
  },
  "repository": {
    "type": "git",
    "url": "null"
  },
  "author": "huangkaijun",
  "license": "ISC"
}
```

以上是 `package.json` 最基本的配置信息，其中并没有表示存放在 `node_modules` 目录的第三方库依赖项配置信息。

如果想要为每个下载的 第三方资源库，在 `package.json `文件中自动生成此第三方资源库的依赖项，则在下载、安装资源的同时，加入 `--save` 指令。 

如：

```shell
$npm install <资源名> --save
```

	>【npm 5 之前要加 `--save` ，npm 5 之后不用加 ，直接 `npm install`， npm 会自动添加依赖项到 `package.json` 的 `dependencies` 依赖项中。】

`--save` 指令作用：将当前下载的第三方资源信息配置到 `package,json `说明文件中。

且自动添加到 `dependencies`依赖项属性中，表示为当前项目中所依赖的此第三方资源包信息。例如：

```javascript
//自动添加此属性，此属性表示为 前端项目的所依赖第三方资源包的描述。
"dependencies": {
  "jquery": "^3.4.1"
}
```

> `dependencies` 属性下的第三方包依赖项的版本号中的 `^` 代表当前项目使用的第三方包依赖项可以进行更新，当项目移植到其他地方时，执行 `npm i` 指令重新安装第三方包资源时，会自动下载，安装此第三方包的最新版本为当前项目所用。

而如果不小心删错了 `node_modules` 目录，只需要执行 `npm install` 指令，Node.js 会自动 按照 `dependencies` 属性当中，所有第三方依赖项重新下载回来。 

### package-lock.json 第三方包记录文件

同时，在 npm 5 之后，在 `npm install --save`之后，还会自动创建一个 `package-lock.json ` 配置文件，【npm 5之前的旧版本没有】。

这个文件主要有以下作用：

- 用来记录当前项目中所使用到的所有第三方包的详细信息，包括下载地址，版本号等信息。
  - 在整个项目中，每个依赖的第三方资源包它们都会各自有依赖的其他第三方，这就导致了 `node_modeles` 目录其实会存放很多个第三方包及对应的 `package.json `， 这样 Node.js 想要查找某个第三方包的信息就会比较麻烦。
  - 且如果 `node_module` 目录被误删了，`package-lock.json` 文件还存在的话，重新执行 `npm install` 指令恢复 `node_module `目录中的资源所使用的时间会比借助 `package.json` 更快的多。
  - 在 `npm install` 之后，Node.js 会自动到 `package-lock.json` 文件中查找当前项目所记录的第三方包的信息，其中就有下载地址，那么Node.js 就会直接 通过这些第三方包的下载地址，去重新加载误删的资源；`package-lock.json ` 文件恢复资源的速度是 `package.json` 文件的三倍左右。

- `lock` 锁：锁定`node_module`中 第三方资源包的版本号，防止自动升级更新。
  - 在不通过 【@】标识符指定第三方包的具体版本号之前，使用 `npm install` 会自动将所下载的第三方包的最新版本。
  - 如果项目当中，某些使用的是比较低一点的版本，由于升级包可能会造成一定的问题影响，为了避免此问题，`package-lock.json` 就起到了锁定版本的作用。有了 `package-lock.json` 文件记录下项目中使用过的第三方包的版本号后会将其锁定，当再次使用 `npm install` 下载同样的第三方包时，不会下载此包的最新版本，而是下载 `package-lock.json `所记录并索引的版本。以此保障项目的一定安全性。

`package-lock.json` 文件基本初始结构如下：

```javascript 
{
  "name": "project",
  "version": "0.0.1",
  "lockfileVersion": 1,
  "requires": true,
  "dependencies": {
      //对项目所依赖的 jquery 第三方资源进行更详细的描述
    "jquery": {
      "version": "3.4.1",	//版本号
      "resolved": "https://registry.npmjs.org/jquery/-/jquery-3.4.1.tgz", //下载地址
      "integrity": "sha512-36+AdBzCL+y6qjw5Tx7HgzeGCzC81MDDgaUP8ld2zhx58HdqXGoBd+tHdrBMiyjGQs0Hxs/MLZTu/eHNJJuWPw=="
    }
  }
}
```

- 建议每个项目的根目录都有一个 `package.json` 和 `package-lock.json` 文件
- 建议执行 `npm install 包名` 的时候，都加上 `--save` 指令。 目的是用来保存依赖项信息。

### npm 修改全局环境配置

#### 为什么要修改配置？

`npm` 默认全局包安装在 `C:\Users\Administrator\AppData\Roaming\npm` 目录下，一旦为 `npm` 安装过多的全局包，会给 C 盘造成负担，且当系统重装时，C盘清空，所有环境变量都失效了，不好管理，故我们可以通过自定义配置 `npm` 的全局环境，让第三方全局包安装到我们想要的目录下。

#### 修改 npm 配置

1、输入 命令 `npm config ls` 查看当前 `npm` 的相关配置信息。

```shell
npm config ls
```

![](Node.js-media/npm-prefix信息.png)

由于是第一次安装，所以只能看到 `prefix` 的路径，如果有使用 `npm` 安装过包后，会看到 `prefix` 和 `cache` 两个路径。

- **prefix ：`npm` 全局包路径**

- **cache ：`node` 缓存信息**

2、在欲安装全局包的目录下，创建 `node_global` 和 `node_cache` 两个目录，对应 `prefix` 和 `cache` 配置信息的路径。

如图：

![](Node.js-media/npm-cache-gloabal目录.png)

注：一定要到 `Nodejs` 安装目录下的`node_modules\npm` 中，否则无效。

3、修改 `npm` 配置信息

输入指令

```shell
npm config set prefix "D:\nodejs\node_modules\npm\node_global"
npm config set cache "D:\nodejs\node_modules\npm\node_cache"
```

也可以到 `C:\User\Administor\AppData\Roming\\.npmrc` 文件中修改，作用一致。

之后，可以输入 `npm config ls` 查看配置是否修改成功。

![](Node.js-media/npm-config.png)

4、修改配置成功之后，需要修改环境变量，否则无法安装第三方包。

#### 配置环境变量

1、新建一个 `系统变量`，变量名 `NODE_HOME`，变量值 `D:\nodejs`

![](Node.js-media/node_home.png)

2、在 `Path` 变量中，新建下列变量值：

`%NODE_HOME%`

`%NOED_HOME%\node_modules`

`%NODE_HOME%\node_modules\npm\node_global\`

![](Node.js-media/node_Path.png)

至此，配置完毕，以后的第三方包都会安装到 `D:\nodejs\node_modules\npm\node_global` 此目录下。

### npx

#### 概述

npx 是 执行 Node 软件包的工具，它从 npm 5.2 版本开始，就与 npm 捆绑在一起。

旨在提高从 npm 注册表使用软件包时的体验，npm 使得它非常容易地安装和管理托管在注册表上的依赖项。

就像 npm 极大地提升了我们安装和管理包依赖的体验，在 npm 的基础上，npx 让 npm 包中的命令行工具和其他可执行文件在使用上变得更加简洁。它极大的简化了我们之前使用纯粹的 npm 时所需要的大量步骤。

比如：有些包需要用命令行调用，但不需要全局安装，这时 npx 就起作用了

Node 自带 npm 模块，所以可以直接使用 npx 命令。

若不能用，可手动安装。

```shell
npm install -g npx
```

#### npm 与 npx 的区别

- npm 是一个依赖包管理工具
- npx 是辅助 npm 对已安装的依赖包在执行上进行管理的工具

#### 主要特点

##### 本地 bin 寻址

在 Npm 中，如果一个包的 `package.json` 文件中配置了 `bin`选项后，当它被安装的时候，就会在 `node_modules/.bin` 下面有相应的指令，方便用户调用执行。如图：

![](Node.js-media/node_modules.bin.png)

比如，项目内部安装了测试工具  `mocha`。

```shell
npm install --save-dev mocha
```

一般来说，调用 Mocha，有以下几种情况可以执行：

- **手动 node 命令到 `.bin`指定 mocha 模块执行**

```shell
node node_modules/.bin/mocha **/*.test.js
```

- **配置`$PATH` 别名，将`.bin` 文件的地址写入到该环境变量中**：

```shell
#配置 zsh 别名：alias n='PATH=$(npm bin):$PATH'
n mocha **/*/test.js
```

- **将 mocha 指令写入到 `package.json` 文件的`scripts ` 后，自动寻址node_modules/.bin**

```shell
# { scripts: { "test": "mocha **/*.test.js" }}
npm test
```

以上几种情况是 npm 常用的方式。

而 npx 就是想解决这个问题，让项目内部安装的模块用起来更方便，只要像下面这样调用就可以了，npx 会自动为安装的模块寻址。

```shell
$ npx mocha --version
```

npx 的原理很简单，就是**运行的时候，会到 `node_modules/.bin` 路径和环境变量 `$PATH` 里面，检查命令是否存在**。

###### 注意点

由于 npx 会检查环境变量 `$PATH` ，所以系统命令也可以调用：

```shell
$ npx ls 
# 等同于 ls
```

注意：Bash 内置的命令不在 `$PATH` 里面，所以 npx 不能用。例如 `cd`。



##### 避免安装全局模块

除了调用项目内部模块，npx 还能避免全局安装的**远程模块**。

比如 `webpack` 此模块是全局安装，npx 可以运行它，而且不进行全局安装，不用担心长期污染。

```shell
$ npm i -D webapck 
#等同于..
$ npx webpack ...
```

> 上面代码运行时，npx 将 `webpack` 下载到一个临时目录，使用之后再删除。所以，以后再次执行上面的命令，会重新下载 `webpack` 。
>
> > 同时，在**下载临时依赖包之后会自动运行**。
> >
> > 注意：只要 npx 后面的模块没有安装到本地，就会下载同名模块，并自动运行。

下载全局模块时，npx 允许指定版本：

```shell
$ npx uglify-js@3.1.0 main.js -o ./dist/main.js
```

> 指定使用 3.1.0 版本的 `uglify.js`

###### --no-install 参数

若想让 npx 强制使用本地模块，不下载远程模块，可使用 `--no-install` 参数。

> 如果本地不存在该模块，则会报错

```shell
$ npx --no-install http-server
```

> 使用本地安装的 `http-server` 模块

###### --ignore-existing 参数

若忽略本地的同名模块，强制安装使用远程模块，可使用 `--ignore-existing` 参数。

```shell
$ npx --ignore-existing create-react-app
```

> 本地已经安装了 `ceate-react-app` 模块，但就想用远程的。



##### 使用不同版本的 Node

可以指定 Node 版本、命令的版本，解决了不同项目使用不同版本的命令的问题

利用 npx 可以下载模块这个特点，也可以指定某个版本的 Node 运行脚本。即使用 npm 的 `node` 模块。

```shell
$ npx node@0.12.8 -v
# v0.12.8
```

> 上面命令会使用 0.12.8 版本的 Node 执行脚本。
>
> 原理是从 npm 下载这个版本的 Node，使用后再删掉。
>
> 某些场景下，这个方法用来切换 Node 版本，要比 nvm 【Node 版本管理器】要方便。

注意：**npx <模块> <command>  中的 <command> 指令是指在安装了 <模块> 之后，使用该模块的指令**。

例如：使用指定 Node 来运行 npm 脚本：

```shell
$ npx -p node@8 npm run build
```



###### -p 参数

**用于指定 npx 所要安装的模块**。后面可添加模块指令一并执行。

```shell
$ npx -p node@0.12.8 node -v
# v0.12.8 
```

> 上面命令先指定安装 `node@0.12.8` ，然后再执行 `node -v` 命令

-p 参数对于需要安装多个模块的场景很有用：

```shell
$ npx -p lolcatjs -p cowsay [command]
```



###### -c 参数

如果 npx 安装多个模块，默认情况下，所执行的命令之中，只有第一个可执行项会使用 npx 所安装的模块，后面的可执行性还是会交给 Shell 解释，即使用 npm 全局安装的模块。

```shell
$ npx -p lolcatjs -p cowsay 'cowsay hello | lolcatjs'
# 报错
```

> 以上代码中，`cowsay hello | lolcatjs` 会报错，原因是 第一项 `lolcatjs` 由 npx 解释，而第二项命令 `lolcatjs` 由 Shell解释，但 `lolcatjs` 并没有全局安装。

**-c 参数可以将所有命令都用 npx 解释**

```shell
$ npx -p lolcatjs -p cowsay -c 'cowsay hello | lolcatjs'
```

-c 参数的另一个作用，是**将环境变量带入所要执行的命令**。

举例来说，npm 提供当前项目的一些环境变量，可以用下面的指令查看：

```shell
$ npm run [env | grep] npm_
```

-c 参数可以把这些 npm 的环境变量带入 npx 命令

```shell
$ npx -c 'echo "$npm_package_name"'
```

> 上面代码会输出当前项目的项目名。



#### 执行 GitHub 源码

npx 还可以执行 GitHub 上面的模块源码：

```shell
# 执行 Gist 代码
$ npx https://gist.github.com/zkat/42adjwio5

# 执行 仓库 代码
$ npx github:piuccio/cowsay hello
```

注意：远程代码必须是一个模块，即拥有 `package.json` 和入口脚本。

### npm 模块依赖升级

在一些旧项目中，可能存在依赖版本过低的问题。针对这一问题，可以使用 `npm-check-updates` 模块升级工具来解决。

#### npm-check-updates 工具

它可以检查当前旧项目的 `package.json`  文件中所描述的依赖包是否是最新版本，并显示在控制台由用户选择依赖升级。

首先进行安装：

```shell
npm install -g npm-check-updates
```

安装完成之后，在当前旧项目根目录下执行：

```shell
>ncu
```

也可以借助 `npx` 执行工具来辅助完成执行：

```shell
>npx npm-check-updates
```

> 以上指令会检查当前旧项目依赖包的版本信息。

![](Node.js-media/ncu 依赖升级检查.png)

再执行：

```shell
>ncu -u
```

> 该指令会更新 `package.json`  文件的依赖项版本为最新版本。

最后再执行 `npm install` 直接安装最新版本的依赖包即可。

## bower

bower 也是一个类似于 npm 、 yarn	的包管理工具，bower 包管理的指令使用几乎与 npm 相同。

全局下载、安装：

```shell
$ npm i bower -g
```

使用指令：

```shell
$bower i jquery
```

使用 `bower` 包管理工具下载、安装的第三方包，都是比较全，版本比较新的。

区别：

由于 JavaScript 分为 前台与后台运行，所以相应的基于 JavaScript 的第三方包也会由前台使用的与后台使用的之分。

- bower 比较倾向于前端页面**直接引用**的第三方包资源。

- bower 包工具的缺点在于，速度很**慢**。

- 而 npm 、yarn 比较倾向于后台**直接编译运行**的第三方包资源。

  - yarn 工具是 Facebook 公司出版的一款包管理工具，挺火热，但是最近几年 yarn 的速度大大下降，所以不常用。

  - 安装：

  - ```shell
    $npm i yarn -g
    使用
    $yarn add xxx #添加资源
    ```

注意：bower 在安装某些包时，需要配合 `git` 包来进行下载。

## yarn

Yarn 是 Facebook, Google, Exponent 和 Tilde 开发的一款新的 JavaScript 包管理工具。就像我们可以从官方文档了解那样，它的目的是解决这些团队使用 npm 面临的少数问题.

### 安装

​	首先必须先安装好 NodeJS，之后可以去 yarn 官网下载 mis 安装程序安装。由于 NodeJS 自带了一个包管理器 npm，所以安装 yarn 更简单的方法是直接使用 `npm install -g yarn` 即可。

```shell
npm install -g yarn
```

安装之后，可检查版本：

```shell
yarn --version
```

### 基本命令

#### global 全局命令

`global` 是 yarn 用于控制作用域权限的参数，在任何输入的 `yarn` 命令中若加入了 `global` 参数则代表对全局生效，否则是对当前项目生效。

- 检查当前 yarn 的 bin 的位置

```shell
yarn global bin
```

- 检查当前 yarn 的全局安装位置

```shell
yarn global dir
```

#### 初始化

等同与 `npm init`，执行输入信息后，会生成package.json文件。

```shell
yarn init
```

#### config 配置项

- 显示所有配置项

```shell
yarn config list
```

- 显示某配置项

```shell
yarn config get <key>
```

- 删除某配置项

```shell
yarn config delete <key>
```

- 设置配置项

```shell
yarn config set <key> <value> [-g|--global]
```

> 修改当前 yarn 的全局安装位置：`yarn config set global-folder "D:\Software\yarn\global"`

#### install 安装包

> yarn install 不等于 npm install ，这是单纯为整体的一个安装进行操作。

- 安装 `package.json` 里所有包，并将包即它所有依赖项保存进 `yarn.lock`

```shell
yarn install
```

- 安装一个包的单一版本 

```shell
yarn install --flat
```

- 强制重新下载所有包

```shell
yarn install --force
```

- 只安装 `dependencies` 里的包

```shell
yarn install --production
```

- 不读取或生成 `yarn.lock`

```shell
yarn install --no-lockfile
```

- 不生成 `yarn.lock`

```shell
yarn install --pure-lockfile
```

- 强制重新下载所有包

```shell
yarn install --force
```

- 只安装 `dependencies` 里的包

```shell
yarn install --production
```

#### add 添加包

- 全局添加一个依赖包。

```shell
yarn global add [package]
```

- 在当前项目中添加一个依赖包，会自动更新到 `package.json` 和 `yarn.lock` 文件中

```shell
yarn add [package]
```

- 安装指定版本，这里指的是主要版本，如果需要精确到小版本，使用 `-E` 参数

```shell
yarn add [package]@[version]
```

- 安装某个 tag  (比如 **`beta`**，**`next`** 或者 **`latest`** )

```shell
yarn add [package]@[tag]
```

- 加到 `devDependencies`

```shell
yarn add --dev/-D
```

- 加到 `peerDependencies`

```shell
yarn add --peer/-P
```

- 加到 `optionalDependencies`

```shell
yarn add --optional /-O
```

- 安装包的精确版本。例如： yarn add foo@1.2.3 会接受1.9.1版，但是yarn add foo@1.2.3 --exact直接说1.2.3版

```shell
yarn add  --exact /-E
```

- 安装包的次要版本里的最新版。例如：yarn add foo@1.2.3 --title 会接受1.2.9，但不接受1.3.0

```shell
yarn add  --title /-T
```

#### remove 移除包

- 移除一个包，会自动更新 `package.json` 和  `yarn.lock`。

```shell
yarn remove [packageName]
```

#### publish 发布包

- 发布/登录/登出，一系列NPM Registry操作

```shell
yarn publish/login/logout	
```

#### upgrade 更新包

- 更新【项目中|全局】某个依赖包

```shell
yarn upgrade <package> [global]
```

#### info 包信息

- 可以用来查看某个模块的最新版本信息

```shell
yarn info [package]
```

#### run 运行脚本

- 用来执行在 `package.json` 中 `scripts` 属性下定义的脚本

```shell
yarn run [command] [<args>]
```

#### cache 缓存

- 列出已缓存的每个包

```shell
yarn cache list
```

- 返回全局缓存的目录位置

```shell
yarn cache dir
```

- 清除缓存

```shell
yarn cache  clean
```

- 相应修改 yarn 的缓存位置

```shell
yarn config set cache-folder "D:\Software\yarn\cache"
```

- 全局添加一个依赖包。

```shell
yarn global add [package]
```

- 全局添加一个依赖包。

```shell
yarn global add [package]
```

### yarn 与 npm 的对比

#### 命令对比

![](Node.js-media/yarn 基本命令.webp)

|NPM| YARN|说明|
| ---- | ---- | ---- |
|npm init|	yarn init|	初始化某个项目|
|npm install / link |	yarn install/link|	默认的安装依赖操作|
|npm install taco --save|	yarn add taco|	安装某个依赖，并且默认保存到package|
|npm uninstall taco --save|	yarn remove taco|	移除某个依赖项目|
|npm install taco --save-dev|	yarn add taco --dev|	安装某个开发时依赖项目|
|npm update taco --save|	yarn upgrade taco|	更新某个依赖项目|
|npm install taco --global|	yarn global add taco|	安装某个全局依赖项目|
|npm publish/login/logout|	yarn publish/login/logout|	发布/登录/登出，一系列NPM Registry操作|
|npm run/test|	yarn run/test|	运行某个命令|





## 模块化系统

由于 Node.js 的出现之时，ESM【ECMAScript Module】语法还没有出现，所以Node.js 一开始支持的模块规范是基于 CMD的【CommonJS规范】，直到后面 ES6 出现后，Node.js 才支持 ESM 语法。ESM 的性能比CMD强。

Node.js 以模块化编程为开发思路。所有的 `.js` 文件都是基于模块来进行开发的。按照任务不同将其封装为多个模块，多个模块之间互不影响，可以相互引用。

**早期Node.js 基于 CommonJS 规范，使用同步加载的原理来加载模块文件并执行。**也就是说在 `.js` 文件中引入模块文件之后，会立马执行被引入的模块文件中的内容，而后面的 `js` 代码则等待，直到模块文件内容执行完毕，再接着往下执行。

>Node.js 中的 JavaScript 是基于ES6规范的。在ES6规范中，提供了模块化编程的语法，**import export**。这两个关键字都是用来编写模块化文件的。表示为 引入模块内容，导出模块内容。

> CommonJS ，AMD，CMD，UMD，ES6 官网支持都是用来解决 JavaScript 的模块化问题。
>
> 其中 CommonJS ，AMD，CMD，UMD 都是民间的开发人员开发出来的，
>
> 只有 ES6 才是官方开发标准。
>
> CMD 与 AMD 最大的区别在于 **CMD 是同步加载，AMD 是异步加载【Async】**，两者都是用来定义模块文件的写法规范。

浏览器使用`require.js【AMD】` \ `sea.js【CMD】`  这两个 第三方库，通过 `<script>` 标签引入并执行，但是这样需要考虑模块与模块之间的依赖的加载顺序问题。

Node.js 的模块系统主要分为三种模块：

### 内置核心模块

​	Node.js 为 JavaScript 提供了一些服务器级别的API，这些API绝大多数都被封装到了一个具名的核心模块中。例如操作文件的 `fs` 模块，http 服务构建的 `http` 模块，操作系统信息的 `os` 模块等等。这些核心模块其实是以对象的形式存在着，内部封装着方法以及属性，提供给外部使用。如果外部想要引入这些模块来使用其中的API。可以通过`require()` 方法传入模块名来引入并接收使用。

```javascript
var fs = require('fs')
var http = require('http')
```

### 自定义模块

​	其实所谓的模块文件就是一个个`.js `文件，每个 `.js` 文件对于外部来说都是一个模块文件。它可以用来被外部引用，也可以在内部引用其他的模块文件【`.js`文件】。

​	那就是说，如果想要自定义模块文件，其实就是编写多个`,js `文件，并用 Node.js 提供的方法 `require()` 来引入其他模块文件即可使用。【类似于 java 的 import java.lang.util....】。

​	`require()` 方法传入的是其他模块文件的路径地址。

​	同时它还有一些特点：

- ​		相对路径必须加 `./` 才能识别，否则报错
- ​		可以省略引入的`.js` 文件的 `,js`后缀名，直接传入路径+文件名即可。
- ​       采用同步加载机制，`require()` 引入的`.js` 文件会先执行，其他内容等待它执行完毕再执行。
- ​       传入路径名的时候，需要注意：
  - 直接传入模块名，代表引入Node.js 中的内置核心模块。
  - 所以，要引用自定义模块，必须加上 `/` 路径。

示例：

a.js 

```javascript
console.log('a start')

require('./b')   //执行 b.js 这个模块文件中的内容、

// require('./b.js') 后面的 .js 后缀名可以省略。因为Node.js认为模块文件只会是 '.js' 文件。
//如果不加 / 这样的路径格式的话，
// require('b') 那么这样的格式Nodes.js 会认为你要引入 内置核心模块 ，就会报错【原因：没有这个名称的内置模块】
//Error: Cannot find module 'b'

console.log('a end')//等待 b.js 文件的内容执行完毕后再执行。
```

b.js

```javascript
console.log('b start')

console.log('b end')
```

结果：

```javascript
a start
b start
b end
a end
```

可以发现，Node.js 中的 `require()` 方法引入并同步执行模块文件内容的方式，很像在浏览器中，使用`<script src="...">` 标签引入 `.js ` 文件的形式【引入`.js `文件会立马执行】。

### 第三方模块

第三方模块通常指的是第三方的库，插件等等，引入到 Node.js 环境中当做模块使用。

通常都是需要自己手动 `npm` 指令下载、安装到 `node_modules` 目录中去。并在文件当中通过 `require()` 方法引用。

例如：art-template 第三方模板引擎

```javascript
var teamplate = require('art-template')
```

### 模块作用域

​	浏览器的 ` <script>` 标签引入并执行 JS 文件不同之处在于，浏览器引入的所有 JS 文件都处于一个全局作用域中，意味着 所有`<script>` 标签引入的 JS 文件都要注意同名污染问题。它们相当于都存在于一个域下。

​	**而 Node.js 中没有全局作用域，只有模块作用域。**也就是说，每个模块文件之间都是默认封闭的，各自为作用域，互不影响，在模块文件内部的对象访问不到外部，外部也访问不到内部的对象。

示例:

a.js

```javascript
var foo = 'address'

function getDate(){
    console.log(new Date())
}
console.log(foo)
//address

getDate()   //2019-08-14T08:03:50.163Z
```

b.js

```javascript
//访问 a.js 文件的 foo 变量以及调用 a.js 文件的 getDate() 函数
console.log(foo)    //foo is not defined [当前模块作用域没有 foo 这个变量]

//getDate()   //getDate is not defined
```

由以上代码可以发现，Node.js 规定每个模块文件之间是不能进行互相访问的，它们不处于同一模块作用域中。

在浏览器当中这样的情况会可以直接访问到【处于同一作用域】。



### 引入

模块系统统一使用 `require()` 方法来导出某个模块文件中的成员，包括内置模块，自定义模块，第三方模块。

此方法共有两个作用：

- 引入模块文件中的代码并执行，多个 `require()` 方法基于 CommonJS 规范会同步执行，后者等待前者执行完毕再执行。

- 引入模块中导出的内部成员，在当前模块文件中使用这些成员来操作。

基本格式：

```javascript
var fs = require('fs')	// 引入某个模块文件中的成员，以fs 变量接收，并可在当前模块文件中使用，
require('download') 	//执行某个模块文件的代码【就像浏览器的 <script> 标签一样】
```

#### 模块查找机制

##### 核心模块

核心模块的本质就是文件。

核心模块文件在下载 Node.js 初期，就已经被编译到 二进制文件 Node.exe  当中集成了，只需要按照模块名称来加载即可。	

```javascript
var fs = require('fs')
var http = require('http')
```



##### 自定义模块

自定义模块的存储方式一般为自定义。

在使用 `require()` 方法传入路径来引用自定义模块的时候，有多重形式，分别如下：

- `./` 当前 目录，不可省略
- `../`   上一级目录，不可省略
- `/xxx`  /  表示的是当前文件模块所属磁盘根目录。几乎不用
- `d:w/xx` 绝对路径。不用。

同时，在传入标识符后，模块文件的 `.js`  后缀名可以省略。

##### 第三方模块

凡是第三方模块都需要通过 `npm` 来下载、安装。当使用 `npm` 指令下载某个第三方资源时，Node.js  会在指令当前路径创建一个 `node_modules` 目录专门用于存放第三方库资源。

在 `node_modules` 目录当中通常有一大堆的文件，这是在由于 npm 下载的库也会依赖一些其他的库，所以 npm 将所有库各自所依赖的库都下载过来。

使用第三方模块，跟引入内置模块一样，在 `require()`  方法中传入第三方模块名即可。

第三方模块与核心模块的引用方式一样，但是它们 的模块名是绝对不可能一致的，所以能同时使用。

```javascript
var template = require('template')
```

查找规则：

​	第三方模块存放在 `node_modules` 目录中。一个项目有且仅有一个 `node_modules` 目录。

​	当使用 `require()` 方法引入某个模块名之后，Node.js 内部就会根据传入的第三方模块名去 `node_modules` 目录当中查找；

​	如果查找到指定第三方模块则进入此目录，并在第三方模块目录中查找  `package.json` 包说明文件，此说明文件是专门用于描述第三方模块库的信息的；

​	在 `package.json` 文件中查找到 `main` 属性，根据main 属性指定的 入口文件【默认为  index.js】去执行当前目录下的 `.js`入口 文件。【入口文件的作用是集成所有子模块并在一起对外暴露。】

​	也就是说，第三方模块文件其实最终加载的是这个入口文件，这个入口文件加载了其他所有的子文件，集成在一起执行。

​	注意：如果 `package.json` 文件的 `main` 属性没有指明入口文件 或者干脆 `package.json` 文件都不存在的话，那么 Node.js 默认以 当前目录的 `index.js` 作为入口文件加载执行。

​	如果`index.js` 入口文件也没有，`package.json ` 包说明文件也没有，则 Node.js 会持续往上目录查找，直到磁盘根目录停止，如果找到则引用，没有找到则报错： Cannot Found module xxx。

【注意，在往上一级目录查找的时候，并不会在上级目录中的某个目录内部查找。】

​	所以，通常 `node_modules`  目录建立在 项目的根目录中，方便其他子目录引用。

##### 优先从缓存加载

指的是当模块文件a 引入的另一个模块文件b中，加载了模块文件c ，而模块文件 a 也要加载模块文件 c【两个加载一个模块文件】，当回执到 模块文件a 的时候，遇到加载 模块文件c 的代码，并不会重复与执行加载模块文件c，而是引用模块文件c导出的内部成员。

目的：为了避免重复加载模块，提高模块加载效率。

示例：

a.js

```javascript
require('./b') //加载 b模块
var c = require('./c')  
// b 模块中加载过了 c模块，并不会重复加载与执行 c模块，而是引用 c模块导出的内部成员
console.log(c)
```

b.js

```javascript
console.log('b 被加载了')
require('./c')  //加载 c 模块
```

c.js

```javascript
console.log('c 被加载了')

exports.age = 123
```

结果：

```javascript
a 被加载了
c 被加载了
{ age: 123 }
```

由以上结果可以看出，a.js 模块文件，并没有再一次的加载 c.js 模块文件，而是到 b.js 加载过的缓存中引用 c.js 模块导出的内部成员。



### 导出

#### exports 对象

​		之前提到，Node.js的模块系统规定，模块文件中**只有模块作用域，没有全局作用域**，从而使得模块文件之间不能直接访问对方的内部成员，模块文件内部成员对于外部都是封闭式的。而如果真的想要获取到某个模块文件中的内部成员的话，可以使用`exports` 对象。

​	Node.js 都会为每个模块文件都内置一个 `exports` 对象。默认情况下这是个 {} 空对象。

​	这个对象的主要作用是通过使用对象属性调用的形式，将当前模块文件的某些内部成员挂载到此对象身上，并对外暴露。

​	外部就可以通过 `require()` 方法获取到对方模块文件中使用  `exports` 对象挂载的内部成员。

​	由此可以发现，`require()`  方法有两个主要作用：

- ​	引用指定模块文件的内容，如果模块文件中有直接执行的方法，则会直接执行代码。
- ​	获取模块文件中，使用 `exports` 对象挂载对外暴露的内部成员，**绕过模块作用域的限制**。

示例：

mode.js

```javascript
console.log('123456')
// 如果此模块被引用，此语句会直接执行

//将 foo 变量和 getSize() 函数挂载到 exports 对象身上，可以对外暴露，
//外部可以通过 require() 方法来获取 exports 对象身上的属性成员【也就是模块文件暴露的颞部成员】
//默认情况下，exports 对象是 {} ，因为没有挂载任何属性成员。

exports.foo = 123

exports.getSize = function (x,y){
    return x + y
}
```

use.js

```javascript
//引入模块文件
var mod = require('./mode') 
//引用exports对象，并且直接执行 mode.js 文件中的可执行代码

console.log(mod)
//输出 exports对象：{ foo: 123, getSize: [Function] }

//结果：
//123
//{ foo: 123, getSize: [Function] }
```



#### module.exports 对象

exports 对象用于导出模块文件当中的多个内部成员，但是如果只想要导出模块文件中的一个内部成员，且直接通过 `require() ` 方法来引入的就是导出的成员本身【函数，字符串...】。

这时候就可以使用 `module.exports` 对象来完成，可以通过**赋值**的方式直接导出某个内部成员。

基本格式：

```javascript
module.exports = function add(x,y){
    return x + y
}
```

且一个模块文件只能有一个 `module.exports` 对象导出内部成员，否则后者会覆盖前者。

示例：

b.js

```javascript
var name = 'jack'

module.exports  = function getName(){
    return name
}

module.exports  = function getName(){ //后者覆盖前者
    return name + 'Switz'
}
```

a.js

```javascript
var name = require('./14-module.exports 对象')
console.log(name)	//[Function: getName]
console.log(name()) //jackSwite 【被覆盖了】
// 获取到模块文件中导出的单个成员本身，也就是说 name 就是 getName() 这个函数本身，可以直接执行
```

其实，`module.exports` 对象也可以变相的导出多个成员，就是导出一个对象，对象中存储多个内部成员，最终导出就是这个对象本身。如：

```javascript
module.exports = {
    name : '',
    setName : function (name){
        this.name = name
    },
    getName : function (){
        return name
    }
}
/*结果
{
  name: '',
  setName: [Function: setName],
  getName: [Function: getName] 
}
*/ 
```

### 原理解析

其实在每个模块文件当中都有一个  `module`  全局对象，这个全局对象包含了 `exports` 子对象，`exports` 子对象默认为一个空对象，主要用于导出模块文件中的内部成员。

每个模块文件默认会在文件的最后一行，将 `module.exports` 返回，从而暴露给外部。

这样当其他模块文件想要通过 `require()`  方法引入模块文件中的内部成员时，就能接收到 `exports` 对象本身及挂载在此对象身上的多个内部成员。

类似于以下结构：

```javascript
var module = {
    exports: {}
}

return module.exports
```

以上代码可以发现，`exports` 与 `module.exports` 之间的差别就在于前者没有被 `module` 对象显式引用。

这是因为 Node.js 发现原来的 `module.exports.xxx = xxx` 的格式太过于繁杂，为了简化开发，从而重新单独定义一个 `exports` 对象来顶替 `module.exports` 这个对象的作用。

类似于此结构：

```javascript
var exports = module.exports
```

可以发现，**`exports` 只不过 是 `module.exports`的简写格式。它们两者之间是一致的，拥有同样的属性，类型以及作用。** 看如下代码：

```javascript
console.log(exports === module.exports) //true

exports.add = 123
module.exports.fun = 46

console.log(exports)    //{ add: 123, fun: 46 }
console.log(module.exports)    //{ add: 123, fun: 46 }

exports.name = 123
//等价于
module.exports.name = 123
```

以上代码可以看出，`exports`对象其实与 `module.exports` 对象是一体的，两者之间的数据更改对于对方来说都是相互的，它们之间可以进行混合使用，用哪一个都可以最终实现导出内部成员的效果。 

不过，如果想要使用在模块文件中导出单独的一个内部成员，只能是通过 `module.exports` 来赋值进行，`exports` 对象是行不通的。

这是因为虽然 `exports` 对象 是 `module.exports` 对象的另一种表达方式；在模块文件内部是以以下格式来实现两者之间的关系建立的：

```javascript
var  exports = module.exports
//exports 对象拥有了 module.exports 对象的堆内存引用地址，可以在此堆空间中增删改查属性。
```

基于以上代码， `exports` 对象才拥有了 `module.exports` 对象的堆空间引用地址，从而可以在其中存储属性。

但是要注意关键点在于，模块文件暴露给外部的对象是 `module.exports` 对象，`exports` 对象只是拥有了一份 `module.exports` 对象引用地址的拷贝而已，可以说，`expoets` 只是 `module.exports` 的 ' 打工仔 ' 。如：

```javascript
return module,exports //返回给外部的是 module.exports 这个对象，并不是 exports 对象
```

如果当 `exports` 对象通过对象赋值的形式想要将自身变成某个单独内部成员，这样 `exports` 对象就与 `module.exports`  对象毫无引用关系，且模块文件最终返回的是 `module.exports` 对象，根本不会管`exports` 对象。

```javascript
exports = {}	//exports 对象的引用变为了 {} 对象的堆空间地址。
//无关
return module.exports //真正返回的是 module.exports 对象的堆空间数据 
```

所以，使用`exports` 对象以对象赋值的形式来完成导出单个内部成员的效果是行不通的，模块文件最终返回的是 `module.exports` 对象。理解如图：

![](Node.js-media/module.exports 对象导出原理简析.png)

### CommonJS 规范 与 ES6 Module 规范的区别

#### 规范概念区别

CommonJS/AMD/CMD 是一种 JavaScript 的包管理规范，民间开发。

​		只是为了解决Javascript文件之间的依赖与引用问题。

​		可以被其他人所开发的工具等所借鉴。例如：Node.js

ES6 Module 是官方规范。

​		仅限于实现了 ECMAScript 规范的超集语言使用。

​		例如：TypeScript，JavaScript，CoffeeScript，VBScript等。

##### 关键字区别

CommonJS ：

- 引入：

```javascript
var http = require('./http')
```

- 导出：

```javascript
exports.http = 123
//or
module.exports.http = 123
```

ES6 ：

- 引入：

```javascript
import http from './http.js'
```

- 导出：

```javascript
let http = 123
export default http
```

##### 使用区别

CommonJS：

- 导出：

导出多个：

```javascript
exports.xxx = xxx
//or
module.exports.xxx = xxx
```

导出一个：【会覆盖】

```javascript
module.exports = xxx
//注意：不可使用 exports = xxx。
//因为 exports 是 module.exports 的一个引用【exports = module.exports】 主要为了简写语法。
```

ES6 Module：

- 导出：

导出多个：

```javascript
export xxx
export xxx
//export 实际上只能同时导出一个，但可以通过多次编写来导出多个
```

导出一个：

```javascript
export xxx
//or
export default xxx //这种方式只能写一次，代表默认引用
```



## http 模块

​	在Node.js 中可以很简单，轻松的构建一个 用于接收请求，返回响应的Web服务器，它专门提供了一个`http` 核心模块，用于编写服务器后台的 接收请求 > 返回响应 这一过程的服务器编程。

> http.Server继承了net.Server，此外，http客户端与http服务端的通信均依赖于socket（net.Socket）

​	`http`模块 是构建Web服务器的核心模块，使用`require()` 函数引入。会返回一个 `http` 对象，通过 `http` 对象调用 `http` 模块内的API，可以很轻松的以几行代码的形式就构建一个 请求/ 响应 操作的过程。

```javascript
var http = require('http') //返回 http 对象
```

#### createServer(callback) 

作用：由 `http` 对象调用，返回一个可用于构建 Web服务器程序进程 的 `server` 对象。由`server` 对象调用请求/响应的API来轻松实现 请求/响应的过程。

```javascript
const server = http.createServer()
```

返回`server` 对象之后，就可以由这个对象来构建服务器过程了。

同时，此方法在创建服务的时候，也可以传入一个`callback` 回调函数，此回调函数作为请求监听事件存在，接受`req、res` 请求/响应对象。在此回调函数中对 用户的请求做出处理。

示例：

```javascript
const http = require('http')
const fs = require('fs')

http.createServer((req, res) => {
    fs.readFile(`./public/${req.url}`, 'utf-8', function (err, data) {
        console.log(req.url) ///art-template/index.js
        if (err) {
            res.writeHeader(404)
            res.write('404 Not Found..')
            res.end()
        } else {
            res.writeHeader(200) //编写响应头信息
            res.write(data)
            res.end()
        }
    })
}).listen(3000)
```



#### server.listen(num,callback)

作用：绑定服务器**进程**的端口号，当Web服务器启动成功会执行 callback 回调函数。

​	端口号也就是后台服务应用程序的入口。客户端除了需要指明服务器的域名之外，还需要知道Web服务器所开启的端口，端口才是进入Web服务器数据接口的主要入口。就像Tomcat 的 8080端口。

```javascript
server.listen(3000,function(){
    console.log('服务器启动成功....，可以通过 http://127.0.0.1:3000/ 来访问构建的Web服务器')
    //打印服务器启动日志信息
})
```

当客户端访问此端口号时，就会触发 `request` 请求监听事件，并处理客户端的访问请求。

当Web 服务器创建成功后，会占用当前打开的`cmd` 控制台，**这是一个进程，这个进程需要占用一个端口号来对外提供接口用于客户端访问，并进行进程【应用程序】之间的网络通信**，表示Web服务器的端口号以及事件处理的地方，在这个 `cmd` 控制台中已经变成了这个新构建 的Web服务器的专属控制台了。所有此端口号下的事件驱动处理信息以及日志信息都会输出到此 `cmd` 控制台上，在此过程中，是不允许输入内容的，只能打印内容。

如图：

![](Node.js-media/http%20%E6%9C%8D%E5%8A%A1.png)

就像Tomcat 服务器一样：

![](Node.js-media/tomcat.png)

**注意：如果 Ctrl+c 或 直接关闭了 `cmd` 控制台，相当于是直接关闭了启动的 Web服务器。且如果又重新打开了一个控制台启动同一端口的服务器，则会报错，提示端口号被占用。**

###### ip 地址

ip 地址：每个计算机中只有一个物理网卡，网卡在计算机中会自带一个地址，这个地址就叫做 ip 地址。

​		用于在同一个局域网中标识某个计算机用户，就是相当于计算机的名片，是网络中设备的标识，用于暴露在外给其他设备识别。

​	`ip 地址就好比在一个社区当中【局域网】的人，别人想要找到他得依靠一个依据，那就是这个人的名字【单个计算机在局域网中的 ip地址 标识】，别人可以依靠他的名字来找到这个人并与其聊天。【在局域网中，通过 ip 地址定位到具体的单个计算机，并进行网络通信】`

​	缺点：不易记忆，可使用主机名结合。

​	本地回环地址：127.0.0.1，用于用户访问本机，主机名：localhost

> 127.0.0.1 是每个计算机在本地的默认 ip 地址，**在不联网的情况下**，只能自己访问自己的本地文件。对应的域名是 localhost，可在 host 文件中配置本机记忆的不同域名以及与之相匹配的  ip 地址。
>
> 如果计算机一旦装上宽带，联网了，那么计算机就有一个新的ip 地址，用于与其他局域网的计算机通信了，同时这个新的 ip 地址也可以用于访问本地文件，只不过最主要的是用来访问局域网。



###### ip地址与域名的关系

​	由于在日常使用中，通过像`198.168.41.121` 这样的 ip 地址来定位某个计算机，很难被普通用户记住【每个计算机都有自己不同的 ip地址，也就是不同的数字组成】，提出了 **域名** 的概念，域名是指用字符串语义化的形式来代替 ip 地址的输入与定位，用户只需要通过输入某个 ip 地址对应匹配的域名字符串即可访问到此 ip 地址下 的计算机。例如 baidu.com，sina.com.cn。相比较 ip 地址，域名更容易被用户记住。

​	而想要在公网或局域网中，让用户通过输入域名即可访问对应的 ip 地址来定位，还需要有 **域名解析** 的概念。

###### 域名解析

​	域名解析指的是在计算机当前所在最近的局域网中设定一个 **DNS 服务器**，DNS服务的作用就是用来做域名解析。当某个计算机想要对外其他用户提供访问权限以及一定的服务功能，让其他用户可以通过域名或  直接 ip 地址来访问这台计算机时【例如某个网站】。可以将计算机自己的 ip 地址放置在 DNS 服务器中，DNS服务器使用一定的格式存储：【198.168.41.121: baidu.com】。

​	且为每个计算机内置一个 DNS 解析服务，也就是在联网的情况下，当某个用户输入域名时，计算机内置的 DNS服务会去最近的 DNS 服务器中查找用户输入的域名是否存在，如果存在则返回 对应的 ip 地址给用户的计算机，并与此 ip 地址匹配的计算机进行网络通信，从而实现域名解析过程。



###### 端口号

​	其实服务器也是一个计算机，只不过它专门用于对外提供某项特定服务，且24小时不关机。与客户端不同的区别就在于它体积量大，永不待机，可提供数据接口等。

​	那么可以得知，客户端与服务器之间的交互其实就是两台计算机之间的交互。

​	而在计算机当中，如果某个应用程序【进程】想要进行网络通信，就必须占用一个端口号。

​	**端口号是用于标识进程的逻辑地址。**就像 ip 地址标识计算机一样，端口号就是用于标识计算机中某个联网的进程。**一切联网的进程都必须占用一个端口号为自己所用，用于在网络通信中识别进程**。也就是说端口号的作用是在网络通信中充当本机某个具体进程的名片。

​	服务器是一台计算机，它的目的就是专门为一个软件【也叫应用程序，进程】提供后台数据服务，例如Apache，QQ服务器，微信服务器等，这些服务器内部其实就是维护了一个相应进程的后台程序以及端口号来接收其他客户端的请求并返回响应数据。

​	也就是说，在客户端发送请求给服务器时，其实是向具体 ip 地址对应的服务器下的某个具体端口号对应的进程进行数据交互，进程的端口号可以进行网络通信，接收请求，返回响应。而客户端方面，它们在发送请求的时候也是借助了本机进程占用的端口号向服务器指定的端口号发送请求数据，服务器通过识别出客户端中某个发送请求过来的进程的端口号来返回给这个端口号响应数据。

​	**简而言之，客户端某个软件与软件对应的后台服务器端之间的数据交互其实就是端口号与端口号之间的交互。**

- 数字 0-65536 为有效端口 ，其中0-1024都为系统进程默认端口或保留端口。
- 其中 80 端口号是所有计算的默认联网端口号，【IIS 互联网信息服务】



###### Content-Type 内容类型

响应体中文乱码问题：

​	原因：在服务器端默认发送的数据内容是 UTF-8编码的，但是浏览器不知道你是 UTF-8编码的内容，在浏览器不知道服务器响应内容的编码的情况下， 会默认以操作系统的默认编码去解析，我们所使用的中文操作系统编码集是GBK。所以，浏览器 拿着GBK编码去解析UTF-8的内容，从而导致解析格式不正确，中文乱码。、

​	解决方法：就是在客户端与服务器数据交互之间，通过共同基于的HTTP协议中设定数据交互的格式，编码集等。告诉对方返回的数据内容是什么类型的。

​	其中，HTTP 中的  **Content-Type** 响应头，就是用于告诉客户端，响应体的内容类型。

​	不同资源对应不同的内容类型。

​	Content-Type 依据响应体的内容类型而设定不同的头信息，告诉浏览器以什么样的格式来解析响应体。在设定响应体内容类型的同时，也要设定此响应体的编码集。使用 key : value 的形式设定响应体的 响应头信息。

常用内容类型。例如：

- **text/plain;charset=utf-8; 	普通纯文本内容**
- **text/html;charset=utf-8;     HTML格式文本内容**
  - **HTML 格式在服务器看来就是一堆带点标签格式的文本内容，但是浏览器不这么认为，它会以HTML格式来解析HTML文件并渲染到页面上，所以为了让浏览器不把HTML 内容当成纯文本内容解析，得使用特定的格式。**
- **application/json;charset=utf-8;    JSON 格式内容**
- **image/jpeg、image/png;   图片是二进制数据，不是字符串，所以不需要指定字符编码集**
- **text/css;charset=utf-8;  CSS 格式文本内容。**
- **application/x-javascript; charset=utf-8;**   **JavaScript 脚本文件**
- **application/x-www-form-urlencoded  POST 方式提交，以 key:value的形式对提交的表单进行 url 转码**
- **text/xml;charset=utf-8;   XML 格式文本内容**
- **multipart/form-data  将提交的表单处理为一条消息，可传输单个/多个文件、键值对等数据，以 boundary 将数据分割成多部分分批次提交**



###### 重要

**开源中国社区：https://www.oschina.net/**

**工具网站：http://tool.oschina.net/	其中包含有编程语言的开发文档，HTTP协议的相关 Mime-Type表，HTTP 状态码详解，ASCII对照表等工具，极为好用。**

##### 简写形式

createServer() 方法旨在创建一个Web服务构建对象，`.listen()()` / `.on()` 都是属于同一个 `http` 对象的方法，所以可以采用简写形式与链式写法来一次性完成创建Web服务对象 >  注册请求监听事件  >  绑定端口号 整个过程。

如：

```javascript
var http = require('http')

http.createServer(function(req,res){
    //传入请求监听事件回调，自动完成构建Web服务对象，与请求监听事件的过程。
})//绑定端口号
.listen(3000,function(){
    console.log('running....')
})
```



#### server.on('request',callback)

作用：由`server` 对象调用。注册一个 `request` 请求监听事件。这是一个兼请求与响应一体的函数。当客户端通过此服务器进程提供的端口号发送请求访问当前开启的服务程序进程时，触发此事件，服务器进程对请求做出处理并返回响应体。

只要当客户端向服务器发送了请求，则会触发 `request` 请求事件，并执行 callback 回调函数，对请求做出处理。

callback 回调函数接收两个参数：request、response。

- **request： 客户端发送过来的请求对象，可以使用此对象获取请求信息，例如请求路径。**
- **response：服务端返回的响应对象，用于给客户端返回响应体。**

```javascript
server.on('request',function (request,response){
    console.log('收到客户端的请求')
})
```

##### request 请求对象

此对象封装了客户端发送过来的请求体，可以利用此对象来处理请求。

###### request.method

作用：用于获取当前客户端请求的请求方式。GET、POST、PUT、DELETE等...

​	其实 DELETE 请求 就相当于 GET 请求，PUT 请求 就相当于 POST 请求。

###### **request.url**

作用：基于当前域名与端口号，返回客户端要访问该后台全局中的某个具体资源路径。默认以 ` /`  开头。表示当前端口号下的根路径。直接访问端口号会直接返回 `/`。

例如最终会返回客户端访问的路径： `http:127.0.0.1:3000/login `中的 `/login` 这一具体资源路径。

```javascript
server.on('request',function (request,response){
    console.log('请求该后台中的某个具体资源路径'+request.url)
})
```

如图：

![](Node.js-media/request.url.png)

`/login` 表示客户端请求该后台的具体资源路径。它会自动省略 `/login` 前面的域名以及端口号`http:127.0.0.1:3000`。

`/favicon.ico`：这是**网站的标签页 icon 图标**。浏览器默认在每一次请求后台资源的时候，都会请求一次该网站的 icon 图标。例如：

![](Node.js-media/favicon.ico.png)



###### request.headers

作用：以 {} 对象形式返回 `request` 请求对象发送过来的请求头信息列表。

- 其中包含了端口，连接状态，内容长度，内容类型等头信息。

示例：

```javascript
const http = require('http')

http.createServer((req,res)=> {
    console.log(req.headers)    //打印出发送过来的请求头信息
}).listen(3000)
```

头信息：

```sqlite
{ 
  host: 'localhost:3000',	//域名+端口号
  connection: 'keep-alive',	//会话状态
  'content-length': '13725',	//内容长度
  'cache-control': 'max-age=0',		//该请求的缓存时间
  'upgrade-insecure-requests': '1',
  origin: 'null',	//从哪里开始发起的 POST 请求【起点】
  'content-type': 'multipart/form-data; boundary=----WebKitFormBoundary70vYx8LGXnbM9ZWD',
  //内容类型：文件二进制数据
  'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/76.0.3809.132 Safari/537.36', //用户代理信息
  'sec-fetch-mode': 'navigate',
  'sec-fetch-user': '?1',
  accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3',	//告诉 Web服务器可接受什么类型的数据内容
  'sec-fetch-site': 'cross-site',
  'accept-encoding': 'gzip, deflate, br', //文件类型
  'accept-language': 'zh-CN,zh;q=0.9,und;q=0.8'  //语言
 }
```

###### req.aborted

​	请求是否被中止

###### req,complete

​	请求是否完成、中止、销毁

###### req.destroyed

​	请求是否被 destory() 方法销毁

###### req.httpVersion

​	http 协议版本

###### req.socket

​	返回 http 代理对象，以Socket 对象形式展示，其中包含所有的连接信息

###### req.trailers

​	请求/响应预告片对象，只在 end() 事件中填充

###### request.destory()

​	销毁该请求

###### request.statusCode

​	请求状态码

###### request.path

​	请求绝对路径



##### response 响应对象

作用：返回给客户端的响应体，可以使用此对象对响应体做出一些属性设置等处理。

###### res.statusMessage

​	编写响应信息

###### res.statusCode

​	编写状态码

###### res.flushHeaders()

​	刷新响应头

###### res.setTimeout(mess,callback)

​	如果在指定时间 mess 内，服务器没有响应，则触发 callback 回调函数

###### response.writeHead(status,headers)

作用：写入响应状态码，并制定响应头信息 headers。

```javascript
res.writeHead('200',{'Content-Type' : 'text/html'});
```

###### **response.write()**

作用：写入响应体内容，返回给客户端，可以重复多次调用，返回不同的响应体内容。

```javascript
server.on('request',function (request,response){
	console.log('请求的具体资源路径'+request.url)
	console.log('收到客户端请求')
	response.write('响应体1')
	response.write('响应体2')
	response.write('响应体3')
})
```

response.write() 需要一个 end() 函数来结束此次请求的会话，并将最终多次写入的响应体内容一并返回给客户端，否则客户端会一直等待。

###### **response.end()**

作用：结束当前请求、响应会话。将response.write() 函数写入的响应体内容一并返回给客户端。

如果没有调用此函数来结束会话，那么客户端会一直等待响应体，且response.write() 写入的响应体内容也不会返回给客户端。

```javascript
server.on('request',function (request,response){
	console.log('请求的具体资源路径'+request.url)
	console.log('收到客户端请求')
	response.write('响应体1')
	response.write('响应体2')
	response.write('响应体3')
    response.end()
})
```

但是，一般情况下，以上方式过于繁琐。

**基本上是一个请求对应一个响应，不会出现一个请求对应多个响应体的情况。**

所以，**response.end() 函数它也可以接受响应体内容，表示一次性返回响应体给客户端并立即结束会话。**

**注意：返回的响应体必须是二进制数据或者字符串。**

```javascript
server.on('request',function (request,response){
	console.log('请求的具体资源路径'+request.url)
    response.end('响应体1响应体2响应体3')	//返回响应体，并立即结束会话。
})
```

结果：

```javascript
响应体1响应体2响应体3
```



###### res.setHeader(key,value)

作用：设置响应头的头信息，用于在与客户端的数据交互之间告诉浏览器响应体的信息。

例如：Content-Type 内容类型。

示例：

```javascript
var http = require('http')
var fs = require('fs')

const server = http.createServer()

console.time('j')
server.listen(3000, function () {
    console.log('服务器启动成功', console.timeEnd('j'))

})


server.on('request', function (req, res) {
    let url = req.url

    if (url === '/') {
        readFiles('../../lib/index.html', 'text/html;charset=utf-8',res)
    } else if (url === '/img') {
        readFiles('../../lib/女神7.jpg', 'image/jpeg;',res)
    } else if (url === '/json') {
        readFiles('../../lib/main.json', 'application/json;charset=utf-8',res)
    } else if (url === '/css') {
        readFiles('../../lib/main.css', 'text/css;charset=utf-8',res)
    } else if (url === '/js') {
        readFiles('../../lib/main.js', 'application/x-javascript;charset=utf-8',res)
    } else {
        readFiles('../../lib/data.txt', 'text/plain;charset=utf-8',res)
    }
})

//读取服务器下的文件资源，并返回给客户端
function readFiles(src, content_type,res) {
    fs.readFile(src, function (err, data) {
        if (err) {
            res.setHeader('Content-Type', 'text/plain;charset=utf-8')
            res.end('404 NotFound!!!')
        } else {
            res.setHeader('Content-Type', content_type)
            res.end(data)
        }
    })
}
```

###### 重定向

重定向通过使用 `response` 对象的 `statusCode` 属性将会话状态码改为 302 【临时重定向】

重定向状态码：

- 301 【永久重定向】：浏览器会记忆某个设定了 301永久重定向状态码的页面，当下次在此访问此页面时会直接跳转到重定向的另外一个页面中，而不会请求此页面。
- 302 【临时重定向】：浏览器不会记忆，当下次在此访问此页面时还是会继续访问，直到遇到 重定向 代码并执行。

- **statusCode ：response 对象的属性，用于设定响应头信息。**

后再通过 `response.setHeader('Location','重定向路径')` 方法设定 响应头`Location` 重定向到某个路径中。

示例：

```javascript
res.statusCode = 302	//临时重定向
res.setHeader('Location','/') //重定向到 / 根路径
```



#### request(options,callback)

作用：使用 Node 创建一个 `.js` 客户端，该函数可以向指定服务器发送一个请求。

注：该函数返回一个 `req` 请求对象，在会话完毕之后，可以调用 `req.end()` 结束这次会话。

参数：

- options：请求参数列表。包含
  - host：域名【localhost】
  - port：端口号
  - path：请求资源路径。注意：要加上 / 路径
- callback：当客户端发送请求后，触发该回调函数，用于等待接受服务器返回的响应体，并对其进行处理
  - 参数：
    - response：响应体。该对象可以注册监听事件来对响应体进行处理
      - response.on('data',callback(<data>)) 
        - data：不断接收响应体数据，在此过程中，对 response 响应体进行处理。【边接收，边处理】
      - response.on('end',callback)
        - 响应体数据接收完毕，触发此事件，作出最后处理

示例：

client.js

```javascript
const http = require('http');

var options = { //请求参数
    host: 'localhost',
    port: '3000',
    path: '/index.html' //注意：要加上 / 路径
}

var callback = function (response) {

    let body = '';
    response.on('data', (data) => {//不断接收响应体数据，并对其进行处理
        body += data;
    });

    response.on('end', () => {//响应体接收完毕，触发该事件，作出最后处理
        console.log('response is over');
        console.log(body);
    });

}

var req = http.request(options,callback); //向服务器发送请求，并传入相应请求参数，以及 对 response 响应体处理的回调函数
req.end(); //结束会话s
```



#### 多重 URL 资源路径判断

由于，没有设定任何资源路径的情况下，不管客户端访问什么具体资源路径，`server.on()` 事件都会默认返回`/` 根路径的响应体，所以为了根据客户端不同的请求路径来设定不同的响应体返回，可以用多重判断来解决。

示例：

```javascript
//注册请求监听事件
server.on('request',function (request,response){
    let url = request.url
    console.log('客户端要请求的具体资源路径：  '+url)
    if(url === '/'){ //首页
        response.end('index page')
    }else if(url === '/login'){//登录页面
        let json = [
            {
                name:"IT行业薪资Top5",
                data: {
                   0: 'Java',
                   1: "Python",
                   2: "C++",
                   3: "JavaScript",
                   4: "Go"
                },
                index: 0
            }
        ]
        response.end(JSON.stringify(json))  //传入的响应体数据必须是二进制 或 字符串类型
    }else if(url === '/regesiter'){ //注册页面
        response.end('用户注册')
    }else { //该后台没有其他其他资源路径，返回 404 页面
        response.end('404 NotFound...')
    }
})
```



#### 统一处理静态资源

​	在客户端接收到服务端发送过来的页面当中，都会有很多拥有 `src` 、`href` 属性的外链资源，例如，图片，js 文件、css 文件等。这些都属于**静态资源**。服务器可以通过内部判断来控制哪些资源可见，哪些资源不可见。

​	在请求完页面之后，浏览器会由上往下解析DOM元素，当解析这些外链标签时，浏览器则会向服务器发送第二次请求【遇到一次发送一次】，根据外链标签所指定的路径向服务器索要所需的静态资源；但是，**由于服务器的资源默认都是不可见的**，如果服务器没有事先对某个路径下的静态资源做出统一的公开处理，则外部无法直接通过路径访问服务器的资源，就会导致这些静态资源会一直处于挂载【pending】状态，从而页面一直处于加载状态。

​	所以，按照约定，为了统一方便管理公有资源与非公有资源，通常将公有的`.html` 网站页面放置在 `view（视图）` 目录中【页面==视图】，静态资源放置在 `public || static` 目录中，表示所有的静态资源都属于共有资源，可以被浏览器通过`/public || /static` 这样的路径 直接访问到。

​	而其他的资源都属于服务器当中的资源，对于外部是隐私的不可访问。

同时，`public` 目录当中存储的是 js 文件、css 文件、img 图片文件，第三方库文件甚至是 font字体库，所以要建立相应的目录来存储分别进行统一管理。

`public` 目录结构例如：

![](Node.js-media/%E7%9B%AE%E5%BD%95%E8%A7%84%E8%8C%83.png)

定义好项目的目录结构规范后，要在`.html` 文件中对所有含有`src` / `href` 属性的标签所请求的资源路径，一定要加上`/public` 根目录。如：

```html
<script src='/public/js/main.js'></script>
<link rel='stylesheet' href='/public/css/main.css'></script>
<img src='/public/img/main.jpg'>
```

`src` 与 `href` 属性所对应的请求路径中的  `/`  表示资源请求的 URL 的根路径，因为所有的资源都是通过 URL 标识来获取的，也就是说在浏览器在请求资源时，`/public` 根目录会与 `http://127.0.0.1:8080`  进行组合：`http://127.0.0.1:8080/public/` 这样就相当于在对应服务器下的 `public` 目录中寻找资源。

**注意：静态资源名建议不要使用中文命名，如果不得已要使用中文命名静态资源的话，那么可以通过 `decodeURI()` 方法将请求的 url 路径 中含有中文名称的静态资源进行转码。 **

示例：

客户端：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>统一管理静态资源</title>
    <!-- 请求静态资源 -->
    <link rel="stylesheet" href="/public/lib/bootstrap-3.3.7/dist/css/bootstrap.min.css">
    <script src="/public/lib/jquery-3.1.1.min.js"></script>
    <script src="/public/lib/bootstrap-3.3.7/dist/js/bootstrap.min.js"></script>
</head>
<body>
    <!--注意：静态资源名，建议不要使用中文命名！！！-->
    <img src="/public/img/ns1.jpg" alt="404">
</body>
</html>
```

服务端：

```javascript
var http = require('http')
var fs = require('fs')

http.createServer(function(req,res){
    let url = req.url
    if(url === '/'){
        fs.readFile('./views/index.html',function(err,data){
            if(err){
                return res.end('404 NotFound...')
            }
            res.end(data)
        })
         
    }else if(url.indexOf('/public/') === 0){
		//如果静态资源名是中文的，那么需要进行解码。
        url = decodeURI('.'+url,'utf-8')	
  //注意：这里的 url 地址前面一定要加 . ，表示为./public/xxx 当前目录下的 public 目录下的xxx 资源
        //统一管理静态资源的访问处理，页面中的 src \ href 属性访问了 /public 目录下的 静态资源后对其请求做出统一处理
        fs.readFile(url,function (err,data){
            
            if(err){
                return res.end('404 NotFound...')
            }
             res.end(data)
        })
    }
    
})
.listen(3000,function(){
    console.log('running....')
})
```

#### 处理跨域请求

想要处理前台 ajax 发送的跨域请求，可以通过 `response` 响应对象设定 `Access-Control-Allow-Origin:*` 头信息，以允许某些域名的  ajax 跨域访问。

跨域访问其实指的是，后台作为服务器可以被其他计算机通过 ajax 技术访问，但是由于其他计算机与服务器本身所在的域名不同，于是会出现，某台计算机【客户端】跨域访问另一台计算机【服务器】的情况。这时候就需要通过 CORS 来解决此问题。

同时，如果设定为 `*`  ，代表所有域名都可以访问本台服务器，需要进行过滤，指定一些信任的域名，只有信任的域名才能通过跨域访问本台服务器。

这个就需要借助 `req.header` 请求头对象中的 `origin` 属性，此属性代表客户端【其他计算机】以何种域名为起点向本台服务器发送的跨域请求，后台可通过`origin` 属性来匹配是否为信任的域名，从而实现域名过滤。

示例：

```javascript
const http = require('http')

//配置服务器信任的域名
let AllowOrigin = {
    'http://localhost:3000/' : true,
    'https://localhost:3000/' : true,
    'http://www.baidu.com:3000/' : true
}

http.createServer((req,res)=> {
    let {referer} = req.headers
    if(AllowOrigin[referer]){
        //如果发送过来的请求体中的 origin 属性代表的域名是此服务器信任的域名，此允许它进行跨域访问。
        
        res.setHeader('Access-Control-Allow-Origin','*')
    }else {
        res.write('不可访问')
        res.end()
    }
}).listen(3000)
```



### POST 通信请求处理

由于 POST 请求方式的请求体有时候容量会比较大，所以HTTP 规定POST请求方式的 请求体数据需**分次**传输，这就意味着 POST 请求是 **异步 【async】**的。

为此， `request` 请求对象专门为处理 POST 请求的大容量请求体数据设定了监听事件，用于处理 POST 请求体。

- **GET =>  同步 【request 一次性处理】 &&  POST => 异步 【通过 request.on 监听事件，分段处理】**

##### request.on('data',buffer)

作用：POST 请求监听事件。`data` 表示通过 `request` 请求对象监听 POST 请求方式的数据传输过程。

​	其次传入一个 回调函数，回调函数传入 `buffer` 参数。

​	`buffer` 参数 表示的是客户端以 **buffer 二进制** 传输过来的 POST 请求体。在数据传输完毕之前，此事件一直生效。

##### request.on('end',callback)

作用：结束 POST 请求监听事件。

​	`end` 表示由 `request.on('data')` 创建的 POST  方式数据监听事件，通过此事件来结束。并传入 `callback` 回调函数，此回调函数用于结束  POST 传输过程中结束时的操作。

示例：

```javascript
const http = require('http')
const querystring = require('querystring')

http.createServer((req,res)=> {
    let arr = []    //定义用于存储 POST 数据的数组
    //监听 POST 数据的传输过程
    req.on('data',buffer=> {
        //buffer : POST  请求体的二进制格式数据
        console.log(buffer) //<Buffer 75 73 65 72 6e 61 6d 65 3d 61 64 6d 69 6e 26 70 77 64 3d 31 32 33 34 35 35 36>
        arr.push(buffer)    //通过数组，分段存储 POST 请求数据
    })

    //结束正在监听的 POST 数据传输事件
    req.on('end',()=> {
        let buffer = Buffer.concat(arr) 
        //将分段存储的 POST 请求数据通过 Buffer 类重组成一个完成的 buffer 数据。
        console.log(querystring.parse(buffer.toString()))  
        // 将二进制字符串数据，解析成字符串对象类型：{ username: 'admin', pwd: '1234556' }
        
        res.setHeader('Content-Type','text/plain;charset=utf-8')
        res.write('传输成功...')
        res.end()
    })

}).listen(3000)
```

注意：通常情况下，不要将 `buffer` 二进制的  POST 请求数据以 `toString()` 的形式来操作字符串，否则会有意外发生。

#### POST 分类

其实 POST请求体分为两种数据类型，客户端用户除了填写表单中的用户参数数据之外，还有可能会请求文件、上传文件等数据，这些都是通过 POST 方式来完成的。于是， POST 的数据传输 有以下分类：

- 请求体参数：字符串类型，可以使用 `querystring` 模块来处理。
- 请求体文件数据：前面提到，在文件操作时，不能使用 字符串来操作，否则完蛋。所以需要对 POST 请求体中的文件数据，单独采用 Buffer 二进制格式进行处理。



#### 处理 POST 文件数据

由于 Node.js  本身并不具备有直接操作POST 请求内容中包含的文件二进制数据的功能，所以需要自己进行原生处理。

当客户端 <form> 表单提交文件数据后，最终 HTTP 数据传输的结构如下图：

![](Node.js-media/POST文件数据内容.png)

POST 传输过来的数据包，以 `--`  表示开头与结尾。

由以上结构可以看出，POST 传输文件的数据格式是以 `<分隔符>\r\n字段信息\r\n\r\n内容\r\n<分隔符>\r\n...--`的格式来完成数据格式的定义的。

所以，我们就可以借助`<分隔符>` 来实现字符串数据的拆分。

```javascript
/**
 * buffer: 要拆分的二进制 数据
 * demit: 拆分的依据【数据中的某段重复语句】,例如 分隔符
 */
exports.bufferSplit = function(buffer,demit){
    //let buffer = Buffer.alloc(buffer) //初始化  buffer 数据对象
    let arr = [] //用于存储最终拆分出来的数据段

    while((n = buffer.indexOf(demit))!=-1){ //如果demit分隔符字段在buffer 数据块中还能寻找到，不为 -1 ，则证明还可以继续拆分

        arr.push(buffer.slice(0,n)) // 拆分从当前 buffer 数据条中的 0 索引位置直到找到的 demit 字段处位置中间的所有数据，不包括 demit 分隔符自身
        buffer =  buffer.slice(n+demit.length) // n + demit.length  相当于分隔符的位置，到分隔符本身长度，相当于是将分隔符去除
    }

    arr.push(buffer)
}
```

这是为 Buffer 类实现的原生 `split` 方法【Buffer 类没有 split 方法】，同时将此方法作为模块导出给入口文件使用。入口文件 `index.js` 定义了路由方法，来引用此方法。

同时，POST 数据包的分隔符可以通过 `req.headers['content-type']`  属性获取。

示例：

```javascript	
const http = require('http')

http.createServer((req,res)=> {
    console.log(req.headers)    //打印出发送过来的请求头信息
}).listen(3000)
```

结果如图：

![](Node.js-media/req.headers.png)

这时候就可以借助 `req.headers` 属性来实现 POST 数据包的匹配来实现拆分获取分隔符之间的数据字段。

但是需要注意：`req.headers['content-type']` 中的 `boundary` 后面对应的数据包分隔符前面只有 4个 `-`，而真实的传递过来的数据包分隔符有 6 个`-`，所以、在获取匹配字段时，需在前面加 2 个 `-` 才能匹配成功。



##### 原生文件上传案例

```javascript
const http = require('http')
const bufferSplit = require('bufferSplit')
const fs = require('fs')

http.createServer((req, res) => {

    let boundary = '--' + req.headers['content-type'].split('; ')[1].split('=')[1]
    //console.log(boundary) //------WebKitFormBoundaryFjPBNWxtnaMymFl7
    
    let arr = []
    req.on('data', buffer => {
        arr.push(buffer)
    })

    req.on('end', () => {
        
        let buffer = Buffer.concat(arr) //Buffer 类数据重组分段传输过来的 二进制数据【文件】
        let result = bufferSplit.bufferSplit(buffer, boundary) //按照解析出来的 分隔符【boundary 】 来拆分 buffer 二进制数据格式 
        /**
         * result : ["",数据...,数据...,"--"]
         * 将首尾去除【多余数据】
         */
        result.pop()
        result.shift()

        //将首尾去除之后，对得到的 result 结果数组进行遍历，对每个结果成员【包含字段信息，文本内容】分别处理
        result.forEach(item => {
            // item: 遍历到的每个成员【字段信息，\r\n\r\n，内容】

            item = item.slice(2, item.length - 2) //每个 item 成员都使用 "" 包含，所以需要将每个包裹 item 成员的 双引号去除。

            let n = item.indexOf('\r\n\r\n') //每个 iten 成员【字段信息、成员】 之间都会有 \r\n\r\n 特殊字符相隔，利用此字符 将字段信息与内容拆分。

            let info = item.slice(0, n).toString() //字段信息  Content-Disposition: form-data; name="username"

            //由于 每个字段信息与数据内容之间都会有 \r\n\r\n 四个字节数据内容间隔，例如 字段信息 \r\n 数据内容，将其去除，只取数据内容本身
            let data = item.slice(n + 4) //数据内容  ...


            if (info.indexOf('\r\n') != -1) {
                /**
                 * 如果有换行，代表是文件，文件的字段信息有两段。分别是
                 * 'Content-Disposition: form-data; name="filename"; filename="db.txt"'    -- 此字段信息包含了 提交元素的主要参数。
                 * 'Content-Type: text/plain'       -- 定义了提交元素的内容类型
                 *  */
                //取出 第一个字段信息的 请求参数内容 xx = xx。 按照 ;  字符分隔
                let NameArr = info.split('\r\n')[0].split('; ')
                /**
                 * 得出结果：
                 * [ 'Content-Disposition: form-data',
                 * 'name="filename"',
                 *  'filename="db.txt"' ]
                 */

                // 将结果数组中的后两个索引元素【请求参数】，进行 = 符号的分隔,结果：[ 'name', '"filename"' ] [ 'filename', '"db.txt"' ]
                let name = NameArr[1].split('=')[1]

                let filename = NameArr[2].split('=')[1]
               // console.log(name,filename)  //最终结果："filename" "db.txt"

                //之后，将得到的 结果将 "" 去除、
                name = name.substring(1,name.length-1)
                filename = filename.substring(1,filename.length-1)
                // console.log(name,filename)  //最终结果：filename db.txt

 //根据最终拆分出来的结果参数，通过 fs 模块，将用户上传的文件信息写入到本地服务器中的 upload 目录下。
                fs.writeFile(`./upload/${filename}`,data,err=> {
                    res.setHeader('Content-Type','application/json;charset=utf-8')
                    if(err){
                        res.write('{status : 500,msg : "上传失败"}')
                        res.end()
                    }else {
                        res.write('{status : 200,msg : "上传成功"}')
                        res.end()
                    }
                })

            } else {//如果不匹配 \r\n ，代表字段信息没有换行，则是普通的请求参数文本信息: Content-Disposition: form-data; name="username" 
                let name = info.split('; ')[1].split('=')[1]
                name = name.substring(1,name.length-1) // 去除 "" 双引号
                //得到最终结果
               //console.log(name)   //username  \r\n【换行】  password
            }

        })
    })
}).listen(3000)
```

以上是原生 node.js 处理 POST 形式的文件上传以及其他请求参数的简单示例处理，可以看出，原生的代码处理起来非常麻烦，所以可以通过使用第三方包 `multiparty` 模块来简洁实现。

#### multiparty 模块

 此模块是一个第三方模块，专门用于处理 **POST** 请求方式发送过来的请求体数据，包含 文件数据，请求参数等。

npm 中的文档官网：https://www.npmjs.com/package/multiparty

下载、安装：

```shell
$npm i multiparty --save
```

引用：

```javascript
const multiparty = require('multiparty')
```

实现简单的POST 数据处理【包括文件数据，其他数据等】：

```javascript
const http = require('http')
const multiparty = require('multiparty')

http.createServer((req,res)=> {
    //multiparty.Form() : 初始化 multiparty 模块对象
    let form = new multiparty.Form({
        uploadDir : './upload' //上传的文件存储位置
    })

    form.parse(req) //将 request 请求对象绑定到 multiparty 模块实例对象身上

    //绑定 普通 POST 数据的监听事件。 field 事件
    /**
     * name ： 请求参数 key
     * value : 请求参数 key 对应的 value 值
     */
    form.on('field',(name,value)=> {
        console.log('字段：',name,value)
    })

    //绑定  POST 文件数据的监听事件。   file 事件
    /**
     * name : 请求参数 key
     * file : 上传的文件信息列表，以对象形式返回。
     */
    form.on('file',(name,file)=> {
        console.log('文件内容：',name,file)
    })

    //资源处理完毕事件 close，用于处理当 POST 数据处理完成后的业务。
    form.on('close',()=> {
        console.log('POST 表单解析完成')
    })
}).listen(3000)
```

结果：

```javascript
//POST 普通数据信息
字段： username admin
字段： password 233

//POST 文件数据信息
文件内容： filename { fieldName: 'filename', //请求参数
  originalFilename: '路线.txt',	//文件名
  path: 'upload\\pZ-jp-KcD5oIuX4jjExicbZ_.txt',	//在服务器中存储的路径，会以加密形式命名文件
  headers: //此文件信息的请求头信息
   { 'content-disposition': 'form-data; name="filename"; filename="路线.txt"',//文件头信息
     'content-type': 'text/plain' }, //文件内容乐行0
  	 size: 1408 //文件内容大小
   }
```

- 注意：以 `multiparty` 模块存储的文件会以加密的形式存储在服务器的指定目录中。如`pZ-jp-KcD5oIuX4jjExicbZ_.txt`

- 注意：普通 POST 数据与 POST 文件数据是分别为两种不同的处理，`close` 事件也会分别为两种数据进行分别监听。

## fs 模块

`fs` ： 意为 file-system 【文件系统】的简写，这是一个关于文件操作的核心模块，其中内部封装的是Node.js 关于操作文件的全部API。所以，在 Node.js 中要想操作文件，就必须引入 `fs` 这个模块。

```javascript
var fs = require('fs')
```

require() 函数：以 字符串的形式传入模块名以引用指定模块的内容。

引入指定模块之后，`fs` 这个变量就拥有了所有全部操作文件的API方法。可以直接通过`fs` 这个变量来调用。从这里可以看出，`require('fs')` 这个模块其实引入的是一个对象，这个对象中封装了文件操作的全部API，然后通过 `export` 对外暴露，当外部通过 `require` 函数引用这个模块的时候，就会将包含有文件操作API的对象返回给外部，这时可以使用一个变量来接收，这个变量就成为了文件操作的对象。

#### API

Node.js 提供了一些文件操作的API，可以通过模块引入的对象来调用，如下：

##### readFile(path,code,callback)

作用：读取给定 path 路径参数下的文件。并执行 callback 回调函数，在回调函数中对读取的文件进行处理。

code：第二个参数表示读取出来的 data 数据以某种字符集转码。例如：utf8、utf-8。

callback 回调函数接收两个参数：error【第一个参数】、code【第二个参数 【可选】】、data【第三个参数】：

- **error：如果读取失败，以{} 对象的形式输出错误信息，错误类型为Error，如果读取成功，error 则为 null。**

  - 错误信息如：

    ```json
    { Error: ENOENT: no such file or directory, open 'C:\Users\Administrator\Desktop\Projects\lib\data>.txt'
      errno: -4058,
      code: 'ENOENT',
      syscall: 'open',
      path: 'C:\\Users\\Administrator\\Desktop\\Projects\\lib\\data>.txt' }
    ```

- **data：读取到的文件内容数据，并默认以16进制的形式显示，如果读取失败则为 undefined。**

**注意：Node.js 有一个规范，在给定路径字符串的时候，相对路径一定要有`./` 在路径的前面，表示当前根目录。**

示例：

文件内容：

```javascript
hello world

你好
```

JS 文件：

```javascript
var fs = require('fs')

fs.readFile('../../lib/data.txt',(error,data)=> {
	console.log(data) //16进制：<Buffer 68 65 6c 6c 6f 20 77 6f 72 6c 64>
	console.log(error) //null
    console.log(data.toString()) //转为十进制数据内容。
    //hello  world 你好
})

fs.readFile('../../lib/data.txt','utf8',(error,data)=> {
	console.log(data) //16进制：<Buffer 68 65 6c 6c 6f 20 77 6f 72 6c 64>
	console.log(error) //null
    console.log(data) 
 //如果 readFile() 方法第二个参数 指定了字符集，则不需要将其手动 toString()转换为十进制的字符串了。
    //hello  world 你好
})
```

data 获取到的数据内容，默认以16进制的形式显示【<Buffer 68 65 6c 6c 6f 20 77 6f 72 6c 64>】，如果想要让其以十进制的形式查看，可以通过`data.toString()` 的形式来实现。

###### 错误处理

​	由于readFile() 函数中的 data 参数在文件读取失败后会返回 undefined。但是偏偏在文件读取成功时，data 需要通过 toString() 方法才能返回正确的文件内容。所以为了避免在文件读取失败后，没有进行任何判断处理的情况下， 直接使用 data.toString() 会导致程序的错误执行的问题。

​	可以做出如下简单的错误处理：

```javascript
var fs = require('fs')

fs.readFile('../../lib/data.txt',function (error,data){
    if(error){ //null 为false，有对象为true。
       console.log('文件读取失败')
    }else {
        console.log(data.toString())
    }
})
```

##### writeFile(path,content,callback)

作用：给定一段 content 内容，写入到指定 path 参数路径中，不论成功与否，最终都会执行 callback 回调函数。

​		注：如果path 参数路径中有同名的文件，则覆盖同名文件的内容，否则创建新的文件以写入给定的 content 参数内容，

callback 会回调函数接收一个 error 参数。用于告知程序内容是否写入成功。

- ​		如果给定的 content 内容写入成功则为 null，否则以 {} 对象的形式返回错误信息。

**注意：在给定文件写入路径参数 path 时，必须遵守所在系统文件命名的格式。否则会直接触发 error 错误。** **例如：Windows 文件命名不可包含<>?等特殊字符。**

示例：

```javascript
var fs = require('fs')

fs.writeFile('../../lib/data>.txt','大家好，我是渣渣辉，是兄弟就来砍我',function (error){
	if(error){
		console.error('文件写入失败')
	}else {
		console.log('文件写入成功')
	}
})
```

##### readdir(path,callback)

作用：传入指定 path 目录路径。并执行 callback回调函数对读取到的目录列表进行处理。

callback 回调函数接收 err 、files 两个参数：

- **err：当目录读取发生错误时，产生错误对象。**
- **files：以数组形式返回读取到的目录列表。【可使用数组API对目录列表进行处理】**

示例：

```javascript
var fs = require('fs')
//将资源路径变量化。
var wwwPath = 'C:\\Users\\Administrator\\Desktop\\Projects\\lib'

//读取文件目录列表，err: 错误对象，files：以数组形式返回读取到的目录列表
fs.readdir(wwwPath,function(err,files){
    console.log(files)
})

// 结果：[ 'data.txt','index.html','main.css','main.js','main.json','女神7.jpg' ]
```

##### stat(filepath,callback(err,stat))

作用：检测传入进来的 `filepath` 路径下的文件属性并返回。

- 通常用来检测此路径下的文件是否存在。

参数列表：

- `filepath`: 要操作的文件的路径。
- `callback`：当检测文件完毕后执行的回调。此回调接收两个参数：
  - `err`：检测过程中出错，例如，文件不存在等。
  - `stat`：返回文件的属性，包括文件名，路径，大小，类型等。

示例：

```javascript
const http = require('http')
const  fs = require('fs')

fs.stat('./upload/db.txt',(err,stat)=> {
    console.log(stat)
})
```

结果：

```javascript
Stats {
  dev: 3425935767,
  mode: 33206,
  nlink: 1,
  uid: 0,
  gid: 0,
  rdev: 0,
  blksize: undefined,
  ino: 7599824371251409,
  size: 68648790, //大小
  blocks: undefined, 
  atimeMs: 1568083304886.8533,
  mtimeMs: 1568083252159.9622,
  ctimeMs: 1568083252159.9622,
  birthtimeMs: 1567486430637.5845,
  atime: 2019-09-10T02:41:44.887Z,
  mtime: 2019-09-10T02:40:52.160Z,
  ctime: 2019-09-10T02:40:52.160Z,
  birthtime: 2019-09-03T04:53:50.638Z }
```

##### unlink(filepath,callback)

作用：删除指定传入 `filepath` 路径的文件。同时删除外部对文件的引用。

示例：

```javascript
const fs = require('fs')

fs.unlink(path.resolve(__dirname,'index,js')) //删除相对于本项目绝对路径中的 index.js 文件。
```



### 全局成员【路径符】

在每个`.js`文件模块中，除了有`module`、`exports` 两个全局对象之外，其实还有其他全局成员，各司其职。

例如，专门用于操作文件路径的。

`__dirname`：用于**动态**获取当前文件模块所属目录的绝对路径。

`__filename`：用于动态获取当前文件的绝对路径。

以上两个成员都是每个文件模块自带的全局成员，直接调用即可。

示例：

```javascript
var path  = require('path')

console.log(__dirname)  
//C:\Users\Administrator\Desktop\Projects\src\node.js练习\path模块练习

console.log(__filename)
//C:\Users\Administrator\Desktop\Projects\src\node.js练习\path模块练习\01-常用API.js
```



### 文件操作路径与模块操作路径

**`./ `文件操作路径符：表示相对于 node 命令指定的终端路径。**

也就是说，`./`  并不是相对于当前操作的文件所处的目录，而是相对于执行 node 命令的终端路径。

例如：

情况一：a.txt 在 `code/foo` 路径下，但是终端路径上是 相对于`assect/code` 目录，如果在此处执行 node 命令，那么被执行的 `.js` 文件中的所有 `./` 文件操作路径符都是相对于 `assect/code` 这个目录中 去查找是否有指定的文件。

情况二：`a.js` 作为入口文件 中使用 `.`/路径符  require() 了 `b.js` 文件，`b.js` 文件的真实路径是在 `code/foo`中，但是此时 node 执行  `a.js` 的路径是在 `accest/code` 上一级甚至更高级的目录，由于`./` 是相对于终端路径的，所以内部会在 `accest/code` 路径中查找`b.js` 文件，由此，引发一些细节上的问题。

注意：在模块路径操作中，`./` 文件路径操作符与 `./` 模块路径操作符是不一致的，引入自定义模块的 `./` 操作符就是相对于当前文件所属目录而言的，不受 执行 node 命令的终端路径影响。

这是 Node.js 特别设定的规范。

所以，在文件操作中，使用相对路径是不可靠的，因为在 Node 中文件操作的路径被设计为相对于执行 node 命令所处的终端路径（不是 bug，有使用场景）。

为了解决这个问题，只需要通过 `__dirname` 或者 `__filename` 两个全局成员来实现将相对路径变为绝对路径即可。且在拼接路径的过程中，为了避免手动拼接带来的一些低级错误，所以通常使用`path.join()` 方法来辅助拼接，让相对路径变为**动态的绝对路径**。

示例：

```javascript
var fs  = require('fs')
var path = require('path')

//__dirname : C:\Users\Administrator\Desktop\Projects\src\node.js练习

fs.readFile(path.join(__dirname),'/a.txt',function(err,data){
    //C:\Users\Administrator\Desktop\Projects\src\node.js练习\a.txt
    if(err){
       console.log(err)
    }else {
        console.log(data)
    }
})
```



#### 路径形式

在文件操作路径中，总有以下几种形式：

- ./data/a.txt  `./ ` 相对于当前目录，可以省略 。
- data/a.txt  相对于当前目录、
- /data/a.txt   绝对路径，相对于文件模块所属磁盘的根目录 ，等同于 C:/data/a.txt
- C:/data/a.txt  绝对路径

注意：在文件操作中，如果想使用相对路径，要么加`./`   要么不加`./ `  ，不能单独只留`/` ，会表示为绝对路径。

模块操作路径

在自定义的模块操作路径中，一定不能省略 `./` ，如果省略了则表示为 磁盘根目录。

```javascript
//绝对路径
require('/data/foo.js') //如果磁盘根目录没有，则会报错

//相对路径
require('./data/foo.js')  //在当前目录中查找
```

### 流

流的概念指的是不断的连续的执行某件事物的过程。例如，网络通信，读写文件，在这过程中产生二进制数据的操作是连续的，所以叫做流操作。

流操作是所有服务器语言都具备的一种重要功能，主要目的是为了节省资源，提高服务器性能。

最典型的流操作便是 读写文件流的过程，`Node.js`  使用 `fs` 模块中提供的 `readFile 、writeFile`方法来完成读写文件的操作，但是这两种方法有一个弊端：一次性完成，也就是说，**这两个方法在操作过程中二进制数据的读写是一次性完成，只有当所有的二进制数据读写完毕之后才继续下一步**，而这也意味着其他操作必须等待 读写文件的操作执行完毕才能继续。于是会给服务器带来以下缺陷：

- 占用内存：`fs` 模块的读写操作需要一次性完成，如果服务器同时面对多个用户的读写操作，无疑会给服务器的内存带来很大损耗。
- 资源分布不均匀：`fs` 模块的流操作是等待所有二进制数据读写完毕才能反馈给外部，外部才能继续下一步的操作，这就导致了在`fs`模块操作的过程中，客户端的请求会一直等待，导致两者从来都是一个忙、一个闲。

于是，便出现了性能更强的流操作，实现 **读一块，发一块** 的概念，**让流操作过程中，读取一部分然后发给请求，让请求先处理这一部分，**以此循环，直到所有的二进制数据被操作完毕。

##### createReadStream(url)

作用：创建一个读取流。读取传入的指定 `url` 路径下的文件的二进制数据。

示例 ：

```javascript
let rs = fs.createReadStream('./upload/db.txt') //读取 db.txt 文件的数据
```

##### createWriteStream(url)

作用：创建一个写入流。将传入的二进制数据编写到指定 `url` 下的文件中。

示例：

```javascript
let ws = fs.createWriteStream('./upload/db2.txt')//写入数据到 db2.txt 文件中
```

##### pipe(ws)

`rs : createReadStream(url) 简称`

`ws: createWriteStream(url) 简称`

作用：对接`读写流`。由 `rs ` 返回的读取流对象实例操作，参数为 `ws` 返回的写入流对象实例。表示为 **将读取出来的二进制数据写入到指定写入流中。**

实例：

```javascript
const fs = require('fs')

let rs = fs.createReadStream('./upload/db.txt') //读取 db.txt 文件的数据

let ws = fs.createWriteStream('./upload/db2.txt')//写入数据到 db2.txt 文件中

rs.pipe(ws)//对接起来，将读取出来的 db.txt 文件数据写入到 db2.txt 文件中
```

##### 事件

###### rs.on('error',callback)

作用：当读取流发生错误时，执行 `callback` 回调。

- 注意 ：如果没有注册此出错事件，那么当读写流发生错误时，服务器会检测到 读写流抛出的错误而直接奔溃。如果注册了此事件，读写流的错误会被事件检测到并作出相应的处理。

###### ws.on('finish',callback)

作用：当写入流，写入文件数据完成时，执行 `callback` 回调。

示例：

```javascript
const fs = require('fs')

let rs = fs.createReadStream('./upload/db.txt') //读取 db.txt 文件的数据

let ws = fs.createWriteStream('./upload/db2.txt')//写入数据到 db2.txt 文件中

rs.pipe(ws)//对接起来，将读取出来的 db.txt 文件数据写入到 db2.txt 文件中

rs.on('error', (err)=> {//注册 读取错误事件
    throw err
})

ws.on('finish',()=> {//注册写入完毕事件
    console.log('写入完成')
})
```

在现实业务开发中，读写流是很常用的操作，通常用于边读边写，例如压缩文件。

压缩文件是一种典型的边读边写的操作，读取源文件，写入压缩后的文件。而Node.js 提供了 `zlib` 模块来实现压缩功能。

### `zlib` 模块

此模块专门提供了用于压缩数据的操作。通常配合 读写流操作来完成。

表示为**将响应数据压缩后返回给客户端，以节省资源，提高性能**。

引入：

```javascript
const zlib = require('zlib')
```

创建压缩对象：

```javascript
let gz = zlib.createGzip()
```

`gz` 对象是一个创建好的可用于压缩二进制流数据的对象。

-  注意：`gz` 对象只能写入到`xx.gz`后缀名的压缩文件类型。 

文件压缩过程：**读取流将数据交给 压缩对象，压缩对象对数据进行压缩过滤之后交给写入流写入到指定文件中**。

示例：

```javascript
const fs = require('fs')
const zlib = require('zlib')

let rs = fs.createReadStream('./upload/db.txt') //读取 db.txt 文件的数据
let gz = zlib.createGzip()//创建 压缩对象。
let ws = fs.createWriteStream('./upload/db.gz')//写入数据到 db2.txt 文件中

rs.pipe(gz).pipe(ws) 
//读取流对接 压缩对象【将读取到的数据给 压缩对象】 => 压缩对象对接 写入流【压缩对象将内部二进制数据交给写入流写入到指定压缩文件中】

rs.on('error', (err)=> {
    throw err
})

ws.on('finish',()=> {
    console.log('写入完成')
})
```

配合 HTTP 压缩文件案例：

```javascript
const http = require('http')
const  fs = require('fs')
const zlib = require('zlib')
const url = require('url')

http.createServer((req,res)=> {
    let {pathname} = url.parse(req.url,true)
    console.log(pathname)
    fs.stat('./'+pathname,(err,stat)=> {
        if(err){//如果出错，则表示文件不存在会欧其他意外发生
            res.writeHead(404)
            res.write('not found')
            res.end()
        }else {//文件存在，则进行压缩文件操作
            let rs = fs.createReadStream('./'+pathname) //注意：这里代表的是读取指定路径的文件，所以文件路径一定要正确。
            rs.on('error',(err)=> {})//用来预防其他意外错误情况的发生，例如 文件读取过程中断等
            res.setHeader('content-encoding','gzip')//设置 响应输入流中的数据内容类型
            let gz = zlib.createGzip()
            rs.pipe(gz).pipe(res)//往 响应输入流中写入压缩后的文件数据返回给客户端。
        }
    })
}).listen(3000)
```

- 注意：其实 `request` 跟 `response` 是一组读写流。`request` 代表读取流，`response` 代表写入流。
- `content-encoding`: 代表后台发送的响应数据是什么类型的。默认不设置是 字符串。
  - `defalte` ：未加密，压缩的二进制文件数据。
  - `gzip`：返回的是压缩文件。如果不设置此属性，那么客户端访问之后会下载后台返回的 压缩文件。

## querystring 模块

`querystring `  模块是用于解析 `req` 请求对象中的请求体的，主要用于解析 `get` 请求方式的请求体。

引入：

```javascript
const querystring = require('querystring')
```

使用此模块，首先得通过 `req.url` 将请求路径，通过`split()` 方法 按照 `?` 符号分割、重组之后，才能使用 `querystring.parse()` 将 `req.url` 解析出来的路径字符串解析成 **对象** 返回。

#### querystring.parse()

作用：将 `get` 请求参数字符串解析成对象并返回。例如：'name=huang&age=19 '  => {name:'huang‘,age : 19}

- 由于 POST 请求参数没有 `?` 符号，所以通常使用 querystring 模块来解析 POST的请求体参数内容

示例：

```javascript
const http = require('http')
const querystring = require('querystring') //引入
http.createServer((req,res)=> {
    let [url,query] = req.url.split('?') 
   //解构赋值，将 req.url 的 get 请求路径按照 ? 分割成两部分 一部分是请求路径，一部分是 get 的请求参数
    console.log([url,query]) //[ '/', 'name=huangkaijun&age=09' ]
    let get = querystring.parse(query) //将分割出来的 query 字符串，解析成对象返回
    console.log(get)    //{ name: 'huangkaijun', age: '09' }
}).listen(3000)
```

不过 `querystring` 模块操作 `get` 的 url 请求路径比较麻烦，所以可以使用 `url` 模块来进行更简便的操作。

`querystring.parse()` 方法是将 `xx=xx&xx=xx` 格式的字符串数据转行为 JSON对象，而还提供了一个 `stringify()` 方法可以反向操作。

#### querystring.stringify(json)

作用：将传入的 JSON 对象转换为 `xx=xx&xxx=xxx`格式的字符串。

示例：

```javascript
const querystring = require('querystring')
console.log(querystring.stringify({ name:'huang',age : 19 }))
//name=huang&age=19
```

#### querystring.unescape(string)

作用：解码由 escape() 函数编码的字符串。

## assert 模块

此模块的主要作用是`断言` ，断言是一种**测试**功能，主要用来内部程序执行过程中使用，判断某段程序的执行结果是否脱离预期，以此来测试程序某些不可控制的异常情况。

-  assert模块的API为 locked（已锁）状态，也就是说，这个模块的API将不会再有添加或修改了。

assert 的作用类似于 `try{}catch(){}`  ，用来测试某个程序执行表达式的结果是否符合预测可能会发生错误的结果。如果表达式执行的结果与预测的错误结果相同，则执行 `assert` 抛出错误信息，以及相应的错误栈。

注意：一旦 `assert` 断言测试操作抛出 error 异常，则中断程序执行。

引用：

```javascript
const assert = require('assert')
```

#### 常用 API

##### assert(value,message)

>  assert.ok(value[, message])

作用：传入指定 `value` 程序表达式，如果此表达式执行的结果是 false，则输出第二个参数 `message` 内容。

- message : 程序执行的错误信息，包括执行的调用栈。
- assert()是assert.ok()的简写方式，两者用法一样。
-  如果value的值为true，那么什么也不会发生。如果value为false，将抛出一个信息为message的错误。

示例：

```javascript
const assert = require('assert')

function add(x,y){
    assert(x + y == 12,'程序错误')
    //规定 x + y 不能等于 12 否则程序错误
    return x + y
}

add(0,12)
```



##### assert.equal(actual,expected,msg)

作用：相当于使用 **==** 运算符比较两个参数值 `actual` 和 `expected` 是否相等，如果相等不返回任何值，如果不相等，则返回 `msg `属性的 AssertionError ，若 msg 为 undefined，则为默认的错误信息。

注：

- == 运算符只是数值相等，并不比较类型相等。
- `equal()` 方法不能比较数组、JSON 等数据类型的数据，即不能深度比较，数组和 JSON 的子对象不能比较

- 与 `assert.notEqual(actual, expected[, message]) `相反。

示例：

- 第一种情况：【两者引用一致】

```javascript
var obj = { name : 'ui' }

var obj2 = obj
assert.equal(obj,obj2,'两者不相等') //obj 与 obj2 同时引用一个对象地址，所以为 true
```

- 第二种情况：【两者引用不一致】

```javascript
var obj = { name : 'ui' }

var obj2 = { name : 'ui' }

assert.equal(obj,obj2,'两者不相等') 
//AssertionError [ERR_ASSERTION]: 两者不相等
```

由此可以看出，其实 `assert.equal(actual,expectedmsg)` 还会判断传入的两者之间的引用是否一致，不一致则 为 false，抛出错误信息，一致则通过判断。

- 第三种情况：【两者引用一致，但是后者修改属性值】

```javascript
var obj = { name : 'ui' }

var obj2 = obj
obj2.name = 'uio'

assert.equal(obj,obj2,'两者不相等') //true 
```

虽然 obj2 后期的 name 值修改为了 uio，但是由于obj 与obj2 引用的是同一个内存地址的值，所以 obj.name == 'uio'，所以为 true



##### assert.strictEqual(actual, expected[, message])

作用：equal()方法的严格版本，相当于===全等运算符，不仅比较数据值是否相等，还比较数据类型是否相同。

- assert.notStrictEqual(actual, expected[, message])
  - 用法与assert.strictEqual()一样，判断条件为是否完全相等(===)。

示例：

```javascript
assert.strictEqual('1',1,'strict equal'); // 是否 === 全等 【比较数值、数据类型是否相等，不能深度比较】
assert.notStrictEqual('1',1,'not strict equal');// 是否 === 全等 【比较数值、数据类型是否相等，不能深度比较】
```



##### assert.deepEqual(actual, expected, message)

作用：判断传入的 `actual` 是否 `===` 等于 `expected` 【判断两者的值、内部成员以及内部成员的值类型是否 === 相等】，如果两者其一不相等，则抛出 `msg` 错误信息。

注：

- 比较数值、数据类型是否相等、可以深度比较、可以对数组、JSON 数据的子对象进行逐一比较

- assert.notDeepEqual(actual, expected[, message])
  - 用法与assert.deepEqual()一样，判断条件为是否不完全相等(!==)。

示例：            

```javascript
var obj3 = { name : 'ui' }

var obj4 = obj3

obj3.name = 123
assert.deepEqual(obj3,obj4,'两者不严格相等')

```

与 `assert.equal()` 原理相等。



##### assert.ifError(value)

作用：判断传入的 `value` 值，如果为 true 则抛出 `value `，为 false 则不作为。

示例：

```javascript
assert.ifError(true)    // 抛出错误信息：true
```



## url 模块

url 模块是专门用于解析与操作 url 地址的一个内置模块。

引入使用：

```javascript
var url = require('url')
```

这个模块内置了一些专门用于操作 url 路径字符串的API 方法。如：

#### 常用API

##### url.parse(url,falg)

作用：将一段 `http://127.0.0.1:3000/public?nama=jack...` 的 url 地址根据其特性以及作用拆分成不同的子段，并作为属性存储在一个对象中返回。

使用：

```javascript
var url = require('url')

var path = 'https://127.0.0.1:3000/markets/qbb/index?name=jack&scm=Alltimenow';

var pathObj = url.parse(path)

console.log(pathObj)
/*url 对象
Url {
  protocol: 'https:',
  slashes: true,
  auth: null,
  host: '127.0.0.1:3000',
  port: '3000',
  hostname: '127.0.0.1',
  hash: null,
  search: '?name=jack&scm=Alltimenow',
  query: 'name=jack&scm=Alltimenow',
  pathname: '/markets/qbb/index',
  path: '/markets/qbb/index?name=jack&scm=Alltimenow',
  href: 'https://127.0.0.1:3000/markets/qbb/index?name=jack&scm=Alltimenow' }
  */
```



###### 子属性

url.parse() 解析 url 对象返回的 url 对象中的属性都代表 url 地址不同的定义与作用。如：

- protocol ：传输协议
- slashes：
- auth：
- host： ip 地址 + 端口号
- port ： 端口号
- hostname： ip 地址
- hash：# 符号后面的内容
- search：url 路径所带的请求参数【包含 ? 符号】
- query：url 路径所带的请求参数 【不包含 ? 符号】
- pathname：请求的资源路径。如：`/pinglun`
- path：请求的资源路径 + 请求参数。如：`/pinglun?name=xxx`
- href：整个 url 地址。例如：`http://127.0.0.1:3000/pinglun?name=xxx`

以上属性都可以通过 url.parse() 对象以属性调用的方式来返回。

同时，url.parse() 第二个参数为 boolean 类型，如果传入 true。则会将 query 【请求参数】属性转换为一个对象

如：

```javascript
var url = require('url')

var path = 'https://127.0.0.1:3000/markets/qbb/index?name=jack&scm=Alltimenow';
 
var pathObj2 = url.parse(path,true)
console.log(pathObj2.query)
 //请求参数对象：{ name: 'jack', scm: 'Alltimenow' }
```

#### 留言本小案例

采用 art-template 模板引擎，http 模块，fs 模块，url 模块完成留言本小案例。

首页.html

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>首页</title>
  <!-- 
    浏览器收到 HTML 响应内容之后，就要开始从上到下依次解析，
    当在解析的过程中，如果发现：
      link
      script
      img
      iframe
      video
      audio
    等带有 src 或者 href（link） 属性标签（具有外链的资源）的时候，浏览器会自动对这些资源发起新的请求。
   -->
  <!-- 
      注意：在服务端中，文件中的路径就不要去写相对路径了。
      因为这个时候所有的资源都是通过 url 标识来获取的
      我的服务器开放了 /public/ 目录
      所以这里的请求路径都写成：/public/xxx
      / 在这里就是 url 根路径的意思。
      浏览器在真正发请求的时候会最终把 http://127.0.0.1:3000 拼上

      不要再想文件路径了，把所有的路径都想象成 url 地址
    -->
  <link rel="stylesheet" href="/public/lib/bootstrap-3.3.7/dist/css/bootstrap.min.css">
</head>

<body>
  <div class="header container">
    <div class="page-header">
      <h1>示例 <small>子标题</small></h1>
      <!-- /post 是留言板网页的请求路径，src / href 属性会再次向服务器发送请求并触发请求监听事件，根据服务器内部设定的请求路径来根据相应的网页-->
      <a class="btn btn-success" href="/post">发表留言</a>
    </div>
  </div>
  <div class="comments container">
    <ul class="list-group">
      {{ each comment }}
      <li class="list-group-item">
        {{ $value.name }} 说：
        <span class="pull-right" style='font-size: 10px;color:#ccc;'>{{ $value.time }}</span>
        {{ $value.message }}
      </li>
      {{ /each }}
    </ul>
  </div>
</body>

</html>
```

留言板.html

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>留言板</title>
  <!-- 请求静态资源 -->
  <link rel="stylesheet" href="/public/lib/bootstrap-3.3.7/dist/css/bootstrap.min.css">
</head>

<body>
  <div class="header container">
    <div class="page-header">
      <!-- / 是首页的请求路径-->
      <h1><a href="/">首页</a> <small>发表评论</small></h1>
    </div>
  </div>
  <div class="comments container">
    <!-- 
      以前表单是如何提交的？
      表单中需要提交的表单控件元素必须具有 name 属性
      表单提交分为：
        1. 默认的提交行为
        2. 表单异步提交

        action 就是表单提交的地址，说白了就是请求的 url 地址
        method 请求方法
            get
            post
     -->
    <form action="/pinglun" method="get">
      <div class="form-group">
        <label for="input_name">你的大名</label>
        <input type="text" class="form-control" required minlength="2" maxlength="10" id="input_name" name="name" placeholder="请写入你的姓名">
      </div>
      <div class="form-group">
        <label for="textarea_message">留言内容</label>
        <textarea class="form-control" name="message" id="textarea_message" cols="30" rows="10" required minlength="5" maxlength="20"></textarea>
      </div>
      <button type="submit" class="btn btn-default">发表</button>
    </form>
  </div>
</body>

</html>

```

逻辑处理【app.js】：

```javascript
var http = require('http')
var fs = require('fs')
var template = require('art-template')
var url = require('url')

//数据
var comments = [{
        name: 'jack',
        message: '今天天气不错',
        time: getTime(new Date())
    },
    {
        name: 'Switch',
        message: '我想要个女朋友....',
        time: getTime(new Date())
    },
    {
        name: 'Blue',
        message: '我什么时候能拥有甜甜的恋爱...',
        time: getTime(new Date())
    }
]

//日期转换，年、月、日、时、分
function getTime(date){
    let year = date.getFullYear() 
    let month = parseInt(date.getMonth())+1
    let day = date.getDate()
    let hours = date.getHours()
    let minutes = date.getMinutes()

    return year + '年' + month + '月' + day + '日' + hours + '时'+ minutes + '分'
}



http.createServer(function (req, res) {
    //将 url 请求地址转换为 url对象并返回。同时设定为 true。将 url 地址中的请求参数也转换为对象。{xxx:xxx}
    let pathObj = url.parse(req.url, true)

    //取出请求资源路径。如： /pinglun。
    //如果不使用 url 对象的话，那么在数据交互的时候，req 对象中的 url 属性会将 /pinglun?name=xxx 一并返回，不好操作。
    let pathname = pathObj.pathname

    if (pathname === '/') { //请求首页
        fs.readFile('./views/index.html', function (err, data) {
            if (err) {
                return res.end('404 NotFound...')
            }

            //对留言板首页进行数据 渲染
            let mode = template.render(data.toString(), {
                comment: comments
            })
            res.end(mode) /**将数据渲染结果返回给客户端接收 */
        })

    } else if (pathname.indexOf('/public/') === 0) { //请求静态资源
        //如果静态资源名是中文的，那么需要进行解码。
        pathname = decodeURI('.' + pathname, 'utf-8')
        //统一管理静态资源的访问处理，页面中的 src \ href 属性访问了 /public 目录下的 静态资源后对其请求做出统一处理
        //只有当服务器处理了，静态资源才能进一步访问到正确的资源存放路径
        fs.readFile(pathname, function (err, data) {
            if (err) {
                return res.end('404 NotFound...')
            }
            res.end(data)
        })
    } else if (pathname === '/post') { //请求留言板网页
        fs.readFile('./views/post.html', function (err, data) {
            if (err) {
                return res.end('404 NotFound...')
            }
            res.end(data)
        })
    } else if (pathname === '/pinglun') { //发表留言处理逻辑

        // 使用 url 对象将 取出请求参数对象并实时加载到存储留言数据的数组中【comment】。
        let comment = pathObj.query //请求参数
        comment.time = getTime(new Date()) //设定留言的时间
        comments.unshift(comment) //将请求参数加载到 存储留言数据的数组中

        //实时存储留言数据完毕后，返回空响应，
        //并通过 response 对象使用 statusCode 属性 将会话状态码改为 302 【临时重定向，301永久重定向】 
        // 并设定响应头信息 Location : /   规定浏览器进行重定向到首页中【/ 路径】
        res.statusCode = 302    //设定会话状态码为临时重定向
        res.setHeader('Location','/')   //规定重定向到 首页【/ 资源路径 】
        res.end() //返回空响应，以结束会话

    } else {
        //如果客户端的请求的路径 不是以上几种，则为 404页面
        fs.readFile('./views/404.html', function (err, data) {
            if (err) {
                return res.end('404 NotFound...')
            }
            res.end(data)
        })
    }

})
.listen(3000, function () {
    console.log('running....')
})
```



## path 模块

`path` 模块是专门用于操作路径的一个模块，它是 Node.js 中开发比较常用的一个内置模块。

引用：

```javascript
var path = require('path')
```

`path` 模块内置了很多 API，专门用于操作 路径：

### 常用 API 

##### path.basename(path,ext)

作用：传入 `path` 字符串路径，返回`path` 路径中包含的文件名+后缀名。如果传入第二个参数，则单纯返回不加后缀名的文件名。

注意：`ext` 参数必须与 `path` 路径要操作文件名的后缀名相同，否则无法正常解析。

```javascript
var path = require('path')

var src = 'C:/a/b/c/index.js'
console.log(path.basename(src)) //index.js 不传入第二个参数

console.log(path.basename(src,'.js')) //index,传入第二个参数，表示去除 index.js 的 .js 后缀名。
```

##### path.dirname(path)

作用：根据传入的 `path` 路径参数，返回其中包含的文件路径【不加后面的文件名】。

```javascript
var path = require('path')

var src = 'C:/a/b/c/index.js'
console.log(path.dirname(src)) //C:a/b/c
```

##### path.extname(path)

作用：根据传入的 `path` 路径参数，返回其中包含的文件的**后缀名**。

```javascript
var path = require('path')

var src = 'C:/a/b/c/index.js'
console.log(path.extname(src)) //.js
```

##### path.isAbsolute(path)

作用：判断传入的 `path` 参数是否是绝对路径，是返回 true， 不是返回false。

```javascript
var path = require('path')

var src1 = 'C:/a/c/index.js'
var src2 = '/index.js'  // 【/】 是根目录
var src3 = './index.js'

console.log(path.isAbsolute(src1))  //true

console.log(path.isAbsolute(src2))  //true

console.log(path.isAbsolute(src3))  //false
```

##### path.parse(path)

作用：解析所传入的 `path` 字符串路径参数 为**{} 对象**格式并返回。

```javascript
var path = require('path')

var src = 'C:/a/b/c/index.js'
console.log(path.parse(src))

/*
{ root: 'C:/',
  dir: 'C:/a/b/c',
  base: 'index.js',
  ext: '.js',
  name: 'index' }
*/
```

结果：

- `root`： 根目录
- `dir`： 目录结构【不包含文件名】
- `base` ：文件名+后缀名
- `ext` ：后缀名
- `name` ：文件名

##### path.join([...paths])

作用：路径拼接。将所传入的**任意**个数 的`path`字符串参数，组合成一条完整的 `path`路径返回。同时会根据所在系统上自动转义斜杠为当前系统的文件路径。Windows 是 `/`  ，MacOS、Linux(Unix) 是 `\`。

```javascript
var path = require('path')

console.log(path.join('C:/a','b','c','d','w'))  
//C:\a\b\c\d\w
```

##### path.resolve(url,...rest)

它的本质作用其实也是跟 `path.join` 一样，也是**路径拼接**。 

作用：解析传入的指定 `url` 路径为想要得到的最终组合的完整路径字符串。

​	后面的 `...rest`参数可以同时指定多个，表示的是当解析第一个 `url` 参数时，可以指定`url` 路径是否跳转、替换【替换的是字符串】、或者直接在 `url` 路径中指定某个具体路径。...rest 参数会根据传入的路径的格式来解析为当前路径、绝对路径、相对路径等等

例如：解析 `/str/root/a` 下的 `/c` ，实际上解析的是 `/root/c` 路径，如果此时加入了 `../` 表示返回上一级目录进行组合。`/str/root` 这就会跳转到 `/c`的上一级目录`/root/` 中，并最终返回此路径。

后续的 `...rest` 参数与第二个参数的使用一致。

示例：

```javascript
console.log(path.resolve(__dirname,'../src')) 
//解析出 __dirname 当前目录的上一级目录，并使用 `src` 组合成最终想要得到的目录，即使此目录并不存在【它只是个字符串】
//C:\Users\Administrator\Desktop\Projects\src\node.js练习\src

console.log(path.resolve('/root/c','../'))  
//解析出 /root/c 当前目录的上一级目录 C:\root 
// /root/c 表明当前使用的是 /c 目录，所以要替换 /c 目录，需要加上 ../ 表示在 /root 目录替换 /c 目录，否则，就是在 /c 目录下组合添加一个子目录、

console.log(path.resolve('/root/c','../a')) //C:\root\a     替换 /c 目录为 /a

console.log(path.resolve('/root/c','a'))   //C:\root\c\a    添加 /c 目录下的子目录 /a

console.log(path.resolve('/root/a','../c','build','../','strict'))

// 后续的参数与第二个参数的使用一致。
// 解析 /root/a 为 /root/c 并添加 build 子目录，在跳转为上一级 /root/c ,再添加一个 strict 子目录，最终返回
//C:\root\c\strict
```

它也可以像 `path.join()` 方法一样解析出当前相对路径的绝对路径。如：

```javascript
console.log(path.resolve(__dirname,__filename))
//解析出完整的当前文件名所在的目录绝对路径。
//C:\Users\Administrator\Desktop\Projects\src\node.js练习\path模块练习\01-常用API.js
```

## os 模块

##### 概述

​	此模块提供了一些基本的系统操作函数

### API

##### os.tmpdir()

​	操作系统的默认临时文件夹

##### os.endianness()

​	CPU 的字节序，可能是 BE 或 LE

##### os.hostname()

​	操作系统的主机名

##### os.type()

​	操作系统名

##### os.platform()

​	编译时的操作系统名

##### os.arch()

​	操作系统的 CPU 架构，例如 x64、arm、ia32 ..

##### os.release()

​	操作系统的发行版本

##### os.uptime()

​	操作系统运行的时间，以 s 秒为单位

##### os.loadavg()

​	一个包含 1、5、15 分钟平均负载的数组

##### os.totalmen()

​	系统内存总量，单位为 字节

##### os.freemem()

​	操作系统空闲内存量，单位为 字节

##### os.cpus()

​	一个对象数组，包含所安装的每个CPU的 内核信息：型号、速度、时间等【四核则返回 四个】

##### os.networkInterfaces()

​	网络接口列表【网卡信息】

##### os.userInof()

​	用户信息

##### os.version()

​	系统版本

## net 模块

此模块提供了一些用于底层的网络通信的小工具，包含了创建服务器/客户端的方法。

当客户端与服务端之间的数据交互时，不想通过 HTTP 协议进行传输的时候，就可以通过此 `net` 模块来进行其他的网络通信。

这是由于 HTTP 协议的弊端：

​	HTTP 协议 名为超文本传输协议，其实也是基于文本字符串的形式传输二进制数据，这就造成了在传输二进制数据时，要将二进制转换为 字符串类型的数据 ，从而在此过程中可能会发生一些多余的数据，导致数据量哝余过大。

基于以上弊端，在某些必要情况下，不需要通过字符串转换二进制数据的时候，就可以不选择 HTTP 协议来进行传输，而是通过其他协议来直接传输二进制数据。例如：`net` 模块。

其实 HTTP 是基于 net 而产生的，这是由于早期的网络通信协议模型来决定的。

#### 网络模型

在互联网诞生早期的时候，计算机之间的网络通信规范不统一，导致许多计算机之间都不能互相通信，于是电气工程师协会推出了一个网络通信的 `七层参考模型` ，简称 OSI。

OSI 七层参考模型：

```tex
物理层 > 数据链路层 > 网际层(IP) > 传输层(TCP) > 会话层 > 表现层 > 应用层(HTTP)
```

>- 物理层：电线电压，材质组成等物理套件。
>
>- 数据链路层【内网协议】：这是在计算机未与其他计算机进行公网通信时，所实施的内网通信，手机 > 电脑 => 路由器之间的交互。
>
>- 网际层【IP 外网协议】：基于内网协议的路由器向公网中的其他计算机发起外网协议的 IP 通信。
>
>- 传输层【TCP 传输控制】：基于多个计算机之间的 IP 通信链接，进行 TCP 的**包**数据传输。主要保证了计算机传输数据的质量。
>  - 由于 TCP 协议虽然数据质量有保证，但也由于此，所以包传输速度慢。
>  - 于是另一种传输协议 UDP 出现了。
>    - UDP 协议也是与 TCP 一样的包传输协议，UDP  协议的包传输 速度快，但不保证质量。
>
>- 会话层：两台计算机之间互相通信要保留的对方的基本信息，可以通过保留的基本信息识别对方 IP 地址是谁。
>
>- 表现层：在计算机网络通信时，屏蔽各个网络之间的不同，让所有的网络在此层中表现一致。也就是说只要达到了此层的计算机通信，都会忽略计算机底层的通信是如何实现的，而直接 让双方通信，不被外界干扰。
>
>- 应用层【HTTP】：规定计算机之间的通信，如何传输，传输什么类型的数据等规范【于是有了基于 HTTP 协议的计算机通信】。

但是早期的七层参考模型，也只是一个参考模型，在实际上并没有七层，而是 五层标准模型：

```tex
物理层 > 数据链路层 > 网际层(IP) > 传输层(TCP) > 应用层(HTTP)
								net 		http
```

在 应用层(HTTP) 中就已经把 会话层与表现层所实现了。

之所以说，`HTTP` 是基于 `net` 实现的，就是因为 `net` 是基于 TCP 层实现的，而`HTTP` 是在 TCP 层后面的应用层实现的，也就是说，有了 `net` 实现，才有了 `http` 实现。

- `net` 是采用二进制数据传输，而 `http` 是基于二进制数据之上，对二进制数据进行字符串类型转换的规范。

所以，在不适合采用 `http` 协议的情况下，可以采用 `net` 来进行传输。

### 创建 TCP 服务

#### net.createServer([options],[connectionListener])

作用：创建一个 TCP 服务器，自动触发 callback 回调函数。该函数会返回一个 `net.Server`对象。用于操作服务应用。

注：参数 `connectionListener `自动给 `connection` 事件创建监听器。

##### connectionListener(connection) 回调函数

- 参数：connection 连接对象
  - **connection.on('end') 注册监听 客户端关闭连接 事件**
  - **connection.write(); 向客户端发送响应体**
  - **connection.pipe(connection); 连接数据传输管道**
  - **connection.end() 在连接关闭时，向客户端发送最后一个响应体**

示例：

```javascript
var server = net.createServer((connection) => {// 创建 TCP 服务器，并返回 net.Server 服务对象
    console.log('client connected');

    connection.on('end', () => { // 注册监听 客户端关闭连接事件
        console.log('客户端关闭连接');
    });

    connection.write('Hello World'); // 向客户端发送响应
    connection.pipe(connection);  // 连接 数据传输 管道
    connection.end('Server is closed');
});
```



#### net.Server 服务对象

作用：通常用于创建一个 TCP 或 本地服务器。

##### API 方法

###### server.listen(ports[,host],callback)

作用：监听指定端口 `ports` 和 主机 `host` 的连接，并执行 `callback` 回调函数。

注：若端口为 0 时，随机分配一个端口号。

示例：

```javascript
var server = net.createServer((connection)=>{...}); // 返回 net.Server 服务对象
server.listen(3000,'localhost', () => { // 绑定端口号
    process.stdout.write('Server at running...');
});
// or
server.listen(3000, () => { // 绑定端口号
    process.stdout.write('Server at running...');
});
```

###### server.close([callback])

作用：服务器停止接收新的连接，保持现有连接，并执行 callback 回调函数。这是异步函数，当所有连接都结束时服务器会关闭，并触发 `close` 事件。

示例：

```javascript
var server = net.createServer((connection)=>{...}); // 返回 net.Server 服务对象
server.close(() => {
    console.log('Server is closed');
});
```

###### server.address()

作用：操作系统返回绑定的地址、 协议族名和服务器端口号。

示例：

```javascript
console.log( server.address() );
// 输出如下 { port: 3000, family: 'IPv4', address: '127.0.0.1' }
```

###### server.getConnections(callback)

作用：异步获取服务器当前活跃连接的数量。当 socket 发送给子进程后才有效。

callback 参数：

- err：错误对象
- count：活跃连接的数量

示例：

```javascript
var server = net.createServer((connection)=>{...}); // 返回 net.Server 服务对象
                                             
server.getConnections((err,count)=>{
    if(err) return;
    console.log(count); // 0
});
```

##### 事件监听

###### server.on(< status>,callback) 

作用：该方法是 `net.Server` 对象用于注册监听某些状态的事件，并执行 `callback` 回调函数。

该事件有以下状态可以监听：

- `listening` ：当服务器调用 server.listen 后触发该事件 

```javascript
var server = net.createServer((connection)=>{...}); // 返回 net.Server 服务对象
server.listen(3000, 'localhost', () => { // 绑定端口号
    process.stdout.write('Server at running...');
});

server.on('listening', () => { // 当服务器调用 server.listen 后触发该事件
    console.log('listening');
});
```

- `connection` ：当服务器与客户端连接成功后触发该事件
  - socket 参数：传输过程中的 Socket 对象

```javascript
server.on('connection', (socket) => { // 当服务器与客户端连接后 触发 该事件
    console.log('connection');
    console.log(socket);
    /*
    Socket {
  connecting: false,
  _hadError: false,
  _parent: null,
  _host: null,
  _readableState: ReadableState {
    objectMode: false,
    highWaterMark: 16384,
    buffer: BufferList { head: null, tail: null, length: 0 },
 ....
    */
});
```

- `close`： 服务器关闭时【调用 server.close()】会触发该事件。若存在连接，此事件不会触发，直到所有的连接关闭

```javascript
server.close(() => { //关闭服务器
    console.log('Server is closed');
});

server.on('close', () => { //服务器关闭时【调用 server.close()】会触发该事件。若存在连接，此事件不会触发，直到所有的连接关闭
    console.log('close');
});
```

- `error`：发生错误时触发该事件

```javascript
server.on('error', () => { //发生错误时触发该事件
    console.log('error');
});
```



### 创建 TCP 连接

概述：用于客户端向服务器发送 TCP 连接。

#### net.createConnection(options,[connectionListener])

作用：初始化创建一个端口为 `port` 和 主机为 `host` 的TCP 连接。`host` 默认为 `localhost` 。

注：参数 `connectListener` 将会作为监听器添加到 `connect` 事件。并返回 `net.Socket` 对象。

> 注意：connectionListener 不是回调函数。

示例：

```javascript
var socket = net.createConnection(3000, 'localhost'); // 创建一个 TCP 连接，并返回 net.Socket 对象

socket.on('connect',()=> { // 当客户端创建连接后触发该事件。即调用net.createConnection() 方法。
    console.log('客户端已经与服务器创建连接');
});
```

#### net.connect(options,[connectionListener])

作用：返回一个新的 `net.Socket` 对象。并连接到指定的地址和端口。当 `Socket` 建立连接时，会触发 `connect` 事件。

示例：

```javascript
var client =  net.connect({ port: 3000 }, () => { 
    // 新建一个 TCP 连接，并连接到指定地址和端口，返回 net.Socket 对象。
    console.log('New Socket');
});

client.on('connect', () => { // 当客户端创建连接后触发该事件。即调用net.createConnection() 方法。
    console.log('客户端已经与服务器创建连接');
});
```



#### net.Socket 连接对象

概述：`net.Socket` 对象是 TCP 和 UNIX Socket 的抽象。`net.Socket` 实例实现了一个双工流接口。它们可以在用户创建客户端【使用 connect() 】 时使用，或者由 Node 创建它们，并通过 `connection` 服务器事件传递给用户。

##### 事件监听

###### socket.on(<status>,callback)

作用：该方法是 `net.Server` 对象用于注册监听某些状态的事件，并执行 `callback` 回调函数。

该事件有以下状态可以监听：

- `lookup`：在解析域名后，连接前，触发该事件，对 UNIX Socket不可用。

```javascript
var client = socket.connect(3000, () => { // 新建 Socket 连接
    console.log('Client opening');
});

client.on('lookup',()=>{ // 在连接前触发该事件
    console.log('准备建立连接');
});
```

- `connect`：成功建立 socket 连接时触发。

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('lookup', () => { // 解析域名后，连接前，触发该事件
    console.log('准备建立连接');
});

socket.on('connect',()=> { // Socket 连接建立成功后触发该事件
    console.log('连接建立成功');
})
```

- `data` ：当接收到 socket 另一端【服务端】的数据时触发该事件。
  - 参数`res`：服务端发送过来的数据。

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('data', (data) => { //当接收到 数据时，触发该事件
    /**
     * 服务端：
     * connection.write('Hello World'); // 向客户端发送响应
     * connection.end('Server is closed'); // 在服务器关闭时，向客户端发送最后一个响应体
     */

    console.log(`客户端：收到服务端数据: ${data}`);
    
     /**
      * 结果：
      * 客户端：收到服务端数据: Hello World
      * 客户端：收到服务端数据: Server is closed
      */

});
```

- `end`：当 socket 另一端【服务端】发送 FIN 包【调用 server.end()】时，触发该事件。

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('end',()=>{//当服务端调用了 end() 方法后，触发该事件。
    /**
     * 服务端
     * connection.end('Server is closed'); // 在服务器关闭时，向客户端发送最后一个响应体
     */
    console.log('客户端结束');
});
```

- `timeout`：当 `socket` 空闲超时【调用 socket.setTimeout(xx)】时触发该事件。
  - 注：仅是表明 `socket`已经空闲。若要关闭，用户必须手动关闭连接【调用 socket.close()】

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.setTimeout(3000); //设置 socket 多少ms 后处于空闲状态

socket.on('timeout',()=> { //当 `socket` 空闲超时【调用 server.setTimeout(xx)】时触发该事件。
    console.log('服务端处于空闲状态');
});
```

- `drain`：当写缓冲为空时触发该事件，可用于控制上传。

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('drain', () => { // 当写缓冲为空时触发该事件，可用于控制上传。
    console.log('缓冲区为空');
});
```

- `error`： 当发生错误时触发该事件

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('error', () => {
    console.log('发生错误');
});
```

- `close`：当 `socket` 完全关闭时触发。参数 `had_error` 是 布尔值，它表示是否因为传输错误导致 `socket`关闭。

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('close',(had_error)=> {
    console.log('连接关闭');
});
```



服务端：

```javascript
const { Socket } = require('dgram');
const net = require('net'); // 网络通信模块

var server = net.createServer((connection) => {// 创建 TCP 服务器，
    console.log('client connected');

    connection.on('end', () => { // 注册监听 客户端关闭连接事件
        console.log('客户端关闭连接');
    });

    connection.write('Hello World'); // 向客户端发送响应
    connection.pipe(connection);  // 连接 数据传输 管道
    connection.end('Server is closed'); // 在服务器关闭时，向客户端发送最后一个响应体
});

server.listen(3000, 'localhost', () => { // 绑定端口号
    process.stdout.write('Server at running...');
});


server.on('listening', () => { // 当服务器调用 server.listen 后触发该事件
    console.log('listening');
});

server.on('connection', (data) => { // 当服务器与客户端连接后 触发 该事件
    console.log('connection');
    // console.log(data);
});

server.on('close', () => { //服务器关闭时【调用 server.close()】会触发该事件。若存在连接，此事件不会触发，直到所有的连接关闭
    console.log('close');
});

server.on('error', () => { //发生错误时触发该事件
    console.log('error');
});
```



##### 方法

###### new net.Socket([options])

作用：创建一个新的 `Socket` 对象。

```javascript
var socket = new net.Socket(); // 创建 Socket 连接对象
```

###### socket.connect(port[,host],[,connectionListener])

作用：指定端口 port 和 主机 host，创建 socket 连接 。参数 host 默认为 localhost。

>  通常情况不需要使用 net.createConnection 打开 socket。只有你实现了自己的 socket 时才会用到。

示例：

```javascript
var client = socket.connect(3000, () => { // 新建 Socket 连接
    console.log('Client opening');
});


client.on('connect', () => { // 注册监听 连接 事件，并执行回调函数
    console.log('Client connect');
    socket.write('dajiwjo');
});
```

###### **socket.connect(path[, connectListener])**

作用：打开指定路径的 unix socket。

###### socket.setEncoding(code)

作用：设置传输时用的编码

示例：

```javascript
socket.setEncoding('utf-8'); //设置编码集
```

###### socket.write(data,code)

作用：在 socket 上发送数据。第二个参数 `code` 指定了字符串的编码。默认为 utf-8 编码。

示例：

```javascript
socket.write('dajiwjo');
```

###### socket.end(data,encoding)

作用：半关闭 Socket 实例。并发送 `data` 数据给对方，可设定 `encoding` 编码集。

```javascript
var socket = net.createConnection(3000, 'localhost');

socket.end('你好，我是客户端');
```

###### socket.pause()

作用：暂停读取数据。就是说，不会再触发 `data` 监听事件。对于控制上传很有用。

###### socket.resume()

作用：恢复读取数据。调用 `socket.pause()` 后调用。

###### socket.setTimeout(time,callback)

作用：当 `socket` 闲置时间超过 `time` 毫秒时，将 `socket` 设置为 超时，并执行 `callback` 回调函数。

```javascript
socket.setTimeout(0); //设置 socket 多少ms 后处于空闲状态

socket.on('timeout', () => { //当 `socket` 空闲超时【调用 server.setTimeout(xx)】时触发该事件。
    console.log('服务端处于空闲状态');
});
```

###### socket.address()

作用：操作系统返回绑定的地址，协议族名和服务器端口。

返回的对象有 3 个属性，比如{ port: 12346, family: 'IPv4', address: '127.0.0.1' }。

示例：

```javascript
console.log( socket.address() );
// 输出如下 { port: 3000, family: 'IPv4', address: '127.0.0.1' }
```

###### socket.destroy()

作用：当 `Socket` 连接发生错误时，可调用此方法用来处理错误。确保没有 I/O 活动在此 TCP 连接上。销毁 此 `Socket`。

调用该方法，`socket.destroyed` 会返回 true。

示例：

```javascript
var socket = net.createConnection(3000, 'localhost');
socket.destroy(); //销毁该 socket
console.log(socket.destroyed);  // true
```



##### 属性

###### socket.bufferSize

作用：返回 要写入缓冲区的字节数

###### socket.remoteAddress

作用：远程的 IP 地址字符串 例如：'74.125.127.100' or '2001:4860:a005::68'。

###### socket.remoteFamily

作用：远程 IP 协议字符串，比如 'IPv4' or 'IPv6'。

###### socket.remotePort

作用：远程端口号

###### socket.localAddress

作用：网络连接绑定的本地接口 远程客户端正在连接的本地 IP 地址，字符串表示。例如，如果你在监听'0.0.0.0'而客户端连接在'192.168.1.1'，这个值就会是 '192.168.1.1'。

###### socket.localPort

作用：本地端口地址

###### socket.bytesRead

作用：接收到的字节数

###### socket.bytesWritten

作用：发送的字节数

示例：

```javascript
const net = require('net');

var socket = net.createConnection(3000, 'localhost');

socket.on('connect', () => {
    console.log(socket.bufferSize); //返回 要写入缓冲区的字节数
    console.log(socket.remoteAddress); // 远程的 IP 地址字符串 例如：'74.125.127.100' or '2001:4860:a005::68'。
    console.log(socket.remoteFamily); // 远程 IP 协议字符串，比如 'IPv4' or 'IPv6'。
    console.log(socket.remotePort); // 远程端口号
    console.log(socket.localAddress); //网络连接绑定的本地接口 远程客户端正在连接的本地 IP 地址，字符串表示。例如，如果你在监听'0.0.0.0'而客户端连接在'192.168.1.1'，这个值就会是 '192.168.1.1'。
    console.log(socket.localPort); //本地端口地址
    console.log(socket.bytesRead); // 接收到的字节数
    console.log(socket.bytesWritten); //发送的字节数
});
/**
 *  0
    127.0.0.1
    IPv4
    3000
    127.0.0.1
    54751
    0
    0
 */
```

###### socket.desotryed

作用：当前 socket 是否被销毁。

#### 其他方法

##### net.isIP(ip)

作用：判断输入的是否是IP地址，IPv4 返回 4，IPv6 返回 6 ，其他情况返回 0

```javascript
console.log(net.isIP('172.20.26.5')); // 4
```

##### net.isIPv4(ip)

作用：判断输入的是否是 IPv4 地址，返回 true / false

```javascript
console.log(net.isIPv4('172.22.45.156')); //true
```

##### net.isIPv6(ip)

作用：判断输入的是否是 IPv6 地址，返回 true / false

```javascript
console.log(net.isIPv6('fe80::ad2d:2dfc:ddb8:b165%18')); //true
```



## process 模块

此模块的作用是检索出当前正在运行的应用进程与系统底层所相关的信息。包括系统用户名，系统内核，环境变量，系统名称，系统安装目录等信息。

> process 模块与 node 的全局对象 process 作用一致

由于在真实开发中，某个应用发布后，用户使用时，在本地会需要有一个开发配置文件，表示为服务器名称，服务器临时文件往哪写，服务器用户名密码等，这套配置文件，前台环境，服务器环境都会有不同的一套。而这样就需要自动的切换配置，例如应用在本地是一套配置，在服务器又是另一套配置。

而实现这一操作的最简单，直接的方式就是判断出应用当前所处环境的不同，可通过 `process.env` 属性来检索出当前所处系统环境，以此来进一步判断应用是处于开发环境【Windows】还是生产环境【Linux】，并作出相应的处理。

#### `process.env` 

作用：检索出当前系统的环境变量信息，包括环境变量路径，系统内核等。

##### os

作用：返回当前系统的内核名称。

通过检索出当前系统的 `os` 属性信息来判断当前应用进程所处的环境并作出相应的配置处理。

不同环境使用的不同配置信息如：

开发环境：

```spreadsheet
//数据库相关配置
module.exports = {
	DB_HOST : 'localhost',//域名
    DB_PORT : 3306,//端口
    DB_USER : 'Admin',//用户
    DB_PASSWORD : '123123',//密码
    DB_NAME : 'test' //使用的数据库名
}
```

生产环境：

```csharp
const path = require('path')
//数据库相关配置
module.exports = {
	DB_HOST : '21.56.107.11',//域名
    DB_PORT : 3306,//端口
    DB_USER : 'root',//用户
    DB_PASSWORD : '123456',//密码
    DB_NAME : 'main', //使用的数据库名
    
    HTTP_PORT : 8080, //后台使用的端口可能不一致
    HTTP_ROOT : path.resolve(__dirname,'../static/'),//后台服务使用的静态资源存储位置
    HTTP_UPLOAD :path.resolve(__dirname,'../static/upload')//后台访问使用的上传文件存储位置。
}
```

用于应用判断当前所处环境的脚本代码：

```javascript
const process = require('process')

let mode = (process.env.OS == 'Windows_NT'?'dev':'prod')
//判断当前所处的系统环境内核是否是 Windows_NT ，是则表示处于开发环境，否则表示处于生产环境

module.exports = {
    mode,
    ...(mode=='dev'?require('./config.dev'):require('./config.prod'))
    //展开运算符：相当于将 JSON 对象中的内容暴露出来给外部看到，可以随时赋值。
}
```

但是仅仅依靠判断当前系统的信息来识别出应用服务运行的环境是不可靠的，有时候有可能生产机遇开发机都是同一个系统。

所以，更好的情况是，通过启动服务时，依据输入启动指令的参数来判断启动哪种模式的。也就是说一个参数代表一种启动模式。

这就需要用到 `process.argv` 属性了。

#### process.argv

作用：以数组形式返回终端输入的指令所运行的文件所在路径。包括附加参数，以此可以追溯用户所使用到的文件。

示例：

```javascript\
const process = require('process')

console.log(process.argv)
```

输入指令：

```shell
node .\35-process.argv属性.js --dev
# node 指令  参数 参数
```

结果：

```java
[ 'C:\\Program Files\\nodejs\\node.exe',// node 指令运行文件
  'C:\\Users\\Administrator\\Desktop\\Projects\\src\\node.js练习\\35-process.argv属性.js',
 //被运行的文件所在位置
  '--dev' ]//给定的附加参数。
```

#### 其他属性

##### process.version

​	Node 的版本号

##### process.versions

​	包含了 Node 的版本和依赖

##### process.execPath

​	返回执行当前脚本的 Node.exe 的绝对路径

##### process.exitCode

​	进程退出时的代码

##### process.pid

​	当前进程的进程号

##### process.title

​	当前正在运行的进程的名称.exe

##### process.arch

​	当前系统的 CPU 架构

##### process.platform

​	应用程序所在的系统平台  'darwin', 'freebsd', 'linux', 'sunos' 或 'win32'

##### process.stdin

​	标准输入流

##### process.stdout

​	标准输出流

###### write()

​		输出内容到终端

##### process.stderr

​	标准错误流

示例：

```javascript
const process = require('process');

console.log(process.version); //Node 的版本号
console.log(process.versions); //包含了 Node 的版本和依赖
console.log(process.env.OS); // 返回一个对象，成员为当前 Shell 的环境变量
console.log(process.execPath); // 返回执行当前脚本的 Node.exe 的绝对路径
console.log(process.exitCode); // 进程退出时的代码
console.log(process.pid); // 当前进程的进程号
console.log(process.title); // 当前正在运行的进程的名称.exe
console.log(process.arch); // 当前系统的 CPU 架构
console.log(process.platform); // 应用程序所在的系统平台  'darwin', 'freebsd', 'linux', 'sunos' 或 'win32'
console.log(process.stdin); //标准输入流
console.log(process.stdout); // 标准输出流
console.log(process.stderr); //标准错误流

process.on('exit', (code) => {
    console.log('退出码：'+code);
});

process.stdout.write('dajdiwo'); //输出数据到终端

console.log(process.argv);
```



## 启动器

由于 Node.js 本身基于 Power Shell 控制台来运行服务，一旦控制台窗口关闭，那么服务就会被强制停止退出，在真正的应用开发中，这个是不允许的，所以出现了 `启动器`这个东西。

启动器的作用：帮助我们启动某个 `xxx.js` 应用服务，一次启动，终身运行，除非我们自己手动关闭或者计算机出问题，否则启动器服务是不会停止的，即使服务器重启了，相应的服务也会跟着自动重启。

这样在 Linux 开发 Node.js 服务的时候，就不需要我们自己手写 启动脚本了，比较简便。

常见的启动器，使用相对简单的有 `forever` 启动器。

### forever 

这个启动器是  Node.js 使用的服务启动器，使用起来相对简单。使用此启动器之后，启动，停止服务就不需要 `node` 临时命令了，而是使用 `forever` 本身提供的指令。

下载、全局安装：

```shell
$ npm i forever -g
```

#### 基本指令

使用 `forever` 编写 Shell 指令，所有的指令操作都是基于 `forever` 指令来进行的。

启动服务：

```shell
$ forever start server.js
```

在服务应用文件所在目录下，启动指定的 服务应用文件。一经启动，终生运行。

可选参数：

- `-l C:/xxx/info.log`  ：规定当前启动的服务应用中 `console.log()` 日志信息输出的位置。

- `-e C:/xxx/err.log` ：规定当前启动的服务应用中 `err` 错误信息输出的位置。

- `-a` ：规定输出新的日志信息时，不要清除之前的日志信息，而是往后添加。

示例：

```shell
$ forever start server.js -l C:/info/info.log -e C:/err/error.log -a
```

注意：以上指令可添加到 `package.json` 的 `scripts` 指令集列表属性中，直接一步执行。

重启服务：

```shell
$ forever restart server.js
```

如果应用服务的文件修改了。使用此指令重启服务。

停止单个服务：

```shell
$ forever stop server.js
```

在指定目录下，停止某个正在运行的	服务。

停止全部服务：

```shell
$ forever stopall
```

此操作会停止正在运行的全部服务，谨慎使用。

查看服务列表：

```shell
$ forever list
```

此操作会列出正在运行的所有服务列表，列表信息包括启动的服务应用文件，启动时间等。

## 模板引擎

​	随着 Web 发展，前端应用变得越来越复杂，基于后端的 JavaScript【Node.js】 也开始崭露头角，此时 JavaScript 被寄予了更大的期望，与此同时，JavaScript MVC  思想也开始流行起来。JavaScript 模板引擎作为数据与界面分离工作中最重要的一环，越来越受开发者关注。近一年来在开源社区更是百花齐放，在 Twitter，淘宝网，新浪微博，QQ空间等大型网站中都能看到它的身影。

模板引擎：是一个可以提高前端页面代码维护性，可读性的一种解决方案，它起到数据和视图分离的作用，模板对应视图，关注如何展示数据，在模板外头装备的数据，关注哪些数据可以被展示。也就是说，**将HTML 标签元素，与标签元素中的数据进行分离处理，降低HTML标签元素 与 数据之间的耦合性。**

​	在前后端进行数据交互的时候，前端页面DOM元素的渲染使用模板引擎，能大大简化给页面元素渲染数据的格式，使得页面元素的数据渲染所使用的代码与逻辑，更加分离且易维护，通常使用于字符串拼接方面的替代。

在以往，前端页面DOM元素的数据渲染，都是字符串拼接，甚至循环字符串拼接的方式来完成的。如：

HTML 页面元素【要渲染的模板】：

```html
<p> 个人信息展示 </p>
<!--准备在下面渲染个人资料列表数据-->
```

JavaScript 数据渲染代码：

```javascript
//数据
var label = ['姓名:', '年龄:', '爱好:']
var data = ['jack', '19', '唱跳、Rap、篮球']
	
for (let i = 0; i < label.length; i++) {
	document.body.innerHTML += label[i] + '<li class="item">' + data[i] + '</li>'
}
```

以上是非常简单的只有几个元素的数据渲染，如果有几十甚至几百行的DOM元素数据渲染，那么使用字符串拼接的方式来完成动态的元素数据渲染，这样的代码**耦合性太强，很难维护，且可读性很差**。

所以，随着前端技术发展，和前端处理能力增强，越来越多的 渲染逻辑在浏览器中实现，由此出现前端模板引擎，仿照后台模板引擎方法，定义前端模板语言，实现前端模板引擎。

虽然，使用了前端模板性能上会比原先的字符串拼接慢一点，但是与它带来的益处根本不值一提。在很简单的页面上没必要使用模板引擎，但是当页面元素代码量大的情况下，就必须使用模板引擎来统一管理页面元素的数据渲染方式了，它可以大大的解放代码的编写量，且易于后期维护拓展。

​	只不过在后期的Angular，Vue，React等框架中已经内置了自己的模板引擎，所以不必要再引入新的模板引擎了。但是如果没有使用框架架构前端项目的话，数据渲染依然要使用第三方的模板引擎。

### art-template 模板引擎

​	artTemplate 是新一代 javascript 模板引擎，它采用预编译方式让性能有了质的飞跃，并且充分利用 javascript 引擎特性，使得其性能无论在前端还是后端都有极其出色的表现，简单，好用，且它提供了一套语法，用户可以写一个模板区块，每次根据传入的数据，生成对应数据产生的HTML片段，渲染不同的效果。

在 chrome 下渲染效率测试中分别是知名引擎 Mustache 与 micro tmpl 的 25 、 32 倍。

- art-template 官网：https://aui.github.io/art-template/
- art-template API官网：http://aui.github.io/art-template/zh-cn/docs/api.html

##### 特性

- 性能卓越、执行速度通常是 Mustache 与 tmpl 的 20多倍；
- 支持运行时调试、可精确定位异常模板所在语句；
- 对Node.js 、Express 友好支持，即可以在前端中使用 `<script>` 标签直接引用的形式在浏览器中直接运行，也可以在Node.js 环境中编写。
- 支持 include 语句；
- 可在浏览器端实现按路径加载模板
- 支持预编译，可将模板转换为非常精简的 js 文件
- 模板语句简洁、无需前缀引用数据，有简洁版本与原生语法版本可选、
- 支持所有主流浏览器

#### 语法

##### 表达式

`{{ 数据 }}` 符号包裹起来的语句则为模板的逻辑表达式，也叫 mustache 语法/ 八字胡语法。

一切都是使用 `{{ }}` 的格式来使用渲染数据。

##### 输出表达式

- 在元素中输出数据：`{{ name }}`
- 不输出数据： `{{ #name }}`

如：

```html
<li>{{ name }}</li>
<li>{{ #name }}</li>
```

##### 运算表达式

art-template 支持标准的 JavaScript 运算表达式，可以在渲染模板页面的时候，根据条件进行数据渲染。

```javascript
{{value}} 
{{data.key}} 
{{data ['key']}} 
{{a？b：c}} 
{{a || b}} 
{{a + b}}
```

可以使用`$data`括号表示法来访问模板的第一类变量（例如关键字，保留字等）：

```
{{$ data ['user list']}}
```

##### 条件表达式

使用 `{{ if name}}` /  `{{ else if name }}` /  `{{ else }}`  / `{{ /if }}`的格式用于进行 if/ else 判断。其中嵌套DOM元素，一般用于判断某个数据是否为要渲染的数据，不为空则输出到DOM元素，为空则不输出，进行其他处理。

如：

```javascript
{{ if admin}} 如果是 admin 则渲染 admin 数据，其他的不渲染。
 <p>账户：admin</p>
{{ else if id }}
 <p>编号：id</p> 
{{ else }}
 <p> 查无此人 </p> 所有条件都不成立，渲染这个数据
{{ /if }}	//结束 if/else 语句
```

也可以 判断 值是否等于 xxx 。例如：

```javascript
{{ if student.sex == "男"}}
    <label>
         <input type="checkbox" name="sex" value="男"> 男
    </label>
{{ else }}
    <label>
        <input type="checkbox" name="sex" value="女"> 女
    </label>
{{ /if }}
```



##### 遍历表达式

无论数组或者对象都可以使用 `each` 进行遍历。

格式：

```javascript
{{ each <数组变量> as <数据项> <下标> }}
DOM 元素
{{ /each}} //结束each 遍历
```

示例：

```javascript
{{ each list as value index}}
<span>{{index}} · {{ value.user }}</span>
{{ /each }}
```

也可以缩写成：

```html
{{each list}}
<li>{{$index}} · {{$value.user}}</li>
{{/each}}
```

##### 引入子模板

在整个前端项目页面中，有很多相同的地方，例如头部导航栏，底部区域，都是常见的统一一致的区域组件，这些区域组件为了提高代码复用性，可以将页面上**共用**的部分事先设定为一个子模板，用于引入到其他页面当中，减少代码量的书写。

可以通过 `{{ include 子模板名}}` 的格式来引入某个子模板的内容。例如：`{{ include './top.html' }}`

引入的这些 HTML 内容会被解析并按照由上往下的顺序，渲染在页面的指定部分位置上。

同时，子模板默认共享当前数据，所以也可以指定子模板中的某个数据 ：`{{ include 子模板名 变量名}}`。

简洁写法：

```javascript
{{ include 子模板名}}
{{ include 子模板名 变量名}}
```

```html
{{ include './top.html' }}	<!--引入头部导航栏组件-->
<h1></h1>
<div>
    ...
</div>
{{ include './footer.html' }}   <!--引入底部组件-->
```



##### 模板继承

在一个页面中，可能有一个页面需要另一个页面的基本结构与大部分内容。也就是说两个页面之间的HTML 结构特性很相似，很多地方是重复的，这时候就可以将一个代码重复量大的页面设定为一个 **父级模板**，且由于两个页面之间并不是完全相同的，所以父级模板中也需要通过 `{{ block 模块名 }}{{ /block }}` 设定一些继承它的页面留一些`坑`，也就是空白，让其他子页面来添加子页面专属的内容。

最终，父级模板用于给其他子级模板页面通过 `{{ extend '父级模板.html' }}`的语法继承其中的 HTML 结构内容。同时父级模板内也可以使用其他的引擎渲染语法来拓展内容。

语法：

其他模板：

父级模板：

`{{ block 'id' }} 默认内容 {{ /block }}` ：

- 此格式父级使用为设定空白内容，给子级页面添加空白缺陷，同时提供 `id` 号给子级页面方便引用，其中  `{{ block id}} 默认内容 {{ /block}}` 格式中间的内容为默认内容，如果子级页面没有引用这个空白模块，那么以父级页面事先设定好的默认 HTML 内容为标准渲染。
- 最后，子级使用通过 父级模板中 设定的 `id` 来添加对应部分的专属于子级模板页面自己的内容。

父级页面 `layout.html`：

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <!-- 子页面继承后待写部分 -->
    {{ block 'head' }} 
        <link rel="alternate" href="atom.xml" type="application/atom+xml" title="Atom"> 	{{ /block }}
</head>
<body>
    <!-- 引入头部组件子模板 -->
    {{ include './top.html' }}

    <!-- 子页面继承后待写部分 -->
    {{ block 'content'}} 
        <!-- 否则使用默认内容 -->
        {{ each jobs }}
        <select name="" id="" disabled="disabled">
            <option value="{{ $index }}">{{ $value.name }}</option>
        </select>
        {{ /block }}
    {{ /block }}

    <!-- 引入底部组件子模板 -->
    {{ include './footer.html' }}

    <!-- 子页面继承后待写部分 -->
    {{ block 'script' }}
        <script src="node_module/bootstrap/lib/bootstrap.min.js"></script>
    {{ /block }}
</body>
</html>
```

子级页面 `son.html`：

```html
<!--子页面继承后根据 id 找到待写部分，填入属于子页面自己的内容-->
{{ block 'head' }}
	<link rel="stylesheet" href = '../../bootstrap.min.css'>
{{ /block }}

<!--继承内容-->
{{ extend './layout.html' }}

{{ block 'script' }}
	<script src = '../../bootstrap.min.js'>
{{ /block }}
```

继承 `./layout.html` 中的所有内容。并完成待写部分的填补。

##### 辅助方法

art-template 模板引擎可以通过 `template.helper` 来创建一个公用的辅助方法。

如：

```javascript
template.helper('dateFormat', function (date, format) {
 // ..
 return value;
});
```

使用辅助方法：

```javascript
{{time | dateFormat:'yyyy-MM-dd hh:mm:ss'}}  
```

支持传入参数与嵌套使用：

```javascript
{{time | say:'cd' | ubb | link}} 
```

art-template 是一个JavaScript引擎，所以即可在浏览器中使用，还可在服务端使用。





#### 浏览器使用

##### 下载、安装

GitHub 资源：https://github.com/aui/artTemplate

下载后，如果想要在浏览器中使用，直接 `<script>`引入核心 js 文件 即可。

```javascript
<script src='node_modules/art-template/lib/template-web.js'>
```

引入之后，需要一定的规范格式，才能正确地将数据导入并渲染。

##### 基本使用

引入核心 js 文件之后，通过 `<script>` 标签定义一个数据渲染的模板，将其 type 改为 `text/template` ，并为此`<script>` 标签设置一个 id 。如：

```html
<script type='text/template' id='tpl'>...</script>
```

这个 `<script>` 标签其中编写的就是 `{{ }}` 表达式与 HTML 结构，接收另一个用于定义渲染数据的 `<script>` 标签中的数据变量过来使用，完成数据渲染。

当为 `<script>` 标签设定 `type="text/template"` 之后，后期 atr-template 模板引擎会依靠此type 标记来知道哪个`<script>` 标签中要使用 atr-template 模板引擎的语法进行数据渲染。

而此 `<script> `的 id 就是用于精确定位此标签【可能会有多个】。

**模板引擎不关注内容，只关注`<script>` 模板标签中使用的 `{{}} ` 逻辑表达式。**

##### 渲染格式

art-template 的 数据渲染主要在另一个单独的 `<script>` 标签中，在其中并通过内置方法`template(id,data)` 设定数据的格式，来进行  **模板标签** 与 **数据标签** 之间的数据传输。

template() 方法接收两个参数：

- id：准备要渲染数据的模板 `<script>` 标签的 id 
- data：以对象形式传入，此对象中的数据会传入到 参数 id 指定的 `<script>` 标签区域中，为其所用。

**同时，该方法还可以将   模板标签 与 数据标签 中所渲染的最终数据结果返回。**

```javascript
var ret = template('tpl',{name: 'jack',age:'19'...})
```

**注：data 中的数据属性名，与 id 对应的`<script>` 标签中所用到的 `{{}}` 渲染数据变量名必须一致。**

示例：

```javascript
<!--核心文件-->
<script src="../../node_modules/art-template/lib/template-web.js"></script>

<!--模板标签-->
<script type="text/template" id='tpl'> 
   大家好，我叫 {{ name }} // 对应 template() 中数据对象的 name 属性。
   我今年 {{ age }}岁了	// 对应 template() 中数据对象的 age 属性。
   我的爱好是：
   //遍历 love 数组
    {{ each love }}
        {{$value}}
    {{ /each }}
</script>

<!--渲染数据标签-->
<script>
    var ret = template('tpl',{
        name: 'jack',
        age: 19,
        love: ['唱跳','Rap','篮球']
    })
    console.log(ret)
</script>
```

ret 输出结果：

```javascript
大家好，我叫 jack
我今年 19岁了
我的爱好是：唱跳 Rap 篮球
```



#### Node.js 使用

模板引擎最早出现在 后台程序中，只不过随着前端应用的发展， 前端项目越来越复杂，从而也借鉴了后端的模板引擎的概念开发出了前端的模板引擎。

##### 下载、安装

在Node.js 中使用 art-template 模板引擎，可以通过 npm 指令来下载、安装。

```shell
npm install art-template --save
```

默认将此模板引擎的资源库安装到 `node_modules` 目录中。

##### 基本使用

在Node.js 中使用模板引擎，主要是用 **模板引擎内置的 API方法**来完成动态数据渲染。

首先，将下载、安装好的 `art-template ` 模板引擎库，通过使用 `require()` 方法将其当做是模块来引入即可。其中传入的就是 `art-template` ，Node 会在 `require()` 方法中传入的模块名在 `node_modules` 资源库中查找并引用。

```javascript
var template = require('art-template')
```

接着使用返回的 template  对象调用模板引擎内置的 API方法来完成数据渲染。

##### API 方法

###### render(source,data)

作用：完成应用模板与数据对象之间的数据传输与渲染。

此方法接收两个参数：

- source：含有 HTML 标签 + `{{  }}` 表达式的 .html 模板，用于接受 data 参数内容并初始化 .html 模板
- data： 数据渲染对象，其中定义的属性会传入到 source 模板中创建的 `{{  }}` 表达式引用
- 模板中`{{}}` 逻辑表达式引用的变量名与 data 数据对象中的属性名必须一致。

注意：render() 方法接收的第一个模板文件内容参数，必须是字符串格式【因为如果是 `fs`模块 读取 html 文件的内容是二进制数据文件】。

同时，此方法也会返回最终的数据渲染结果。

示例：

HTML 页面动态渲染、替换：

通过使用 `fs` 文件操作模块，将存储在服务器端的 HTML 页面读取过来并进行模板引擎的数据渲染、替换，并最终将数据返回。

HTML 页面【模板】

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{{ title }}</title>
</head>
<body>
    <p>{{ home }}</p>
    <ul>
        <li>姓名： {{ name }}</li>
        <li>年龄：{{ age }}</li>
        <li>住址： {{ address }}</li>
        <li>性别： {{ sex }}</li>

        <li>爱好：
            {{ each hobby}}
            <span>{{ $value }}</span>
            {{ /each }}
        </li>
    </ul>
    
    <script>
    // 模板引擎不关注你写的什么内容，他只关注是否有 {{ }} 它想要的格式，只要有这个格式且属性名存在，就会引用，并进行数据渲染
        var foo = `{{ title }}`
        console.log(foo) // 个人资料首页
    </script>
</body>
</html>
```

数据渲染.js：

```javascript
//引入模板引擎核心文件
var template = require('art-template')

//引入 http 网络服务构建模块
var http = require('http')

//引入文件操作模块
var fs = require('fs')

//创建服务应用对象
const server = http.createServer()

//绑定 Web服务应用端口号
server.listen(3000,function(){
    console.log('running....')
})

//监听请求事件
server.on('request',function(req,res){
    
    //读取 HTML 模板文件内容
    fs.readFile('12-渲染模板.html',function(err,data){
        if(err){
            console.log('读取失败```')
        }else {

            //进行数据渲染，替换
           var ret =  template.render(data.toString(),{
                title:"个人资料首页",
                home: '我的资料',
                name : 'jack',
                age: 19,
                address: '湖南省郴州市嘉禾县',
                sex: '男',
                hobby: ['唱歌','跳舞','打篮球']
            })

            //将最终的渲染结果返回给客户端
            res.end(ret)
        }

    })

})

```

渲染结果：

![](Node.js-media/%E6%B8%B2%E6%9F%93%E6%A8%A1%E6%9D%BF.png)

#### 区别

##### 客户端渲染

客户端的页面数据渲染，主要是在客户端请求过来的页面当中完成。

过程：

- 首先在服务器端中完成`html`模板页面内容的编写及定义 ajax 请求内容，并定义数据接口。
- 服务端在客户端访问的时候，会首先将页面内容字符串返回给客户端
- 客户端接收到页面内容后，由上往下解析，将所有的 DOM 元素解析完之后，遇到 ajax 请求，会发起第二次异步请求
- 在 ajax 异步请求中接收服务端的数据接口返回的响应数据并完成最终的数据渲染。

这样，当客户端第一次访问的时候，首先优先加载出页面的DOM元素与样式，而不是空白页，提高用户体验，之后再通过 ajax 实现异步请求的数据渲染，在用户看着有样式的页面中逐渐将页面中的数据内容渲染完毕。

优点：

- 数据量小时，采用异步请求，局部刷新页面快速，用户体验好
- 节约流量，客户端已经编写好接受数据的静态模板，服务器只需要返回对应的数据条即可，数据量并不大。
- 性能均衡，客户端负责接收与解析渲染数据，服务端负责返回页面字符串与数据即可。

缺点：

- 多次请求，资源比较浪费，速度会慢一点
- 客户端渲染，不利于 SEO搜索引擎优化 ，搜索引擎【爬虫】只能爬到静态页面，不能爬到 ajax 请求的数据，那么也就是说，搜索引擎搜索到的只能是还未完成数据渲染的静态模板页面。其中并没有什么内容可以爬取。

##### 服务端渲染

服务端的页面数据渲染，主要都是在服务端中完成，客户端只需要接收渲染完成的页面即可。

过程：

- 在服务端编写好 `html` 模板页面内容，定义数据接口。
- 使用  `http` 模块创建Web服务器，并使用`server.on()`注册请求监听事件
- 当客户端访问页面的时候，请求监听事件触发，在内部通过 `fs` 文件操作模块，读取事先编写好的 `.html` 模板页面内容。
- 在事件内部操作数据接口完成模板页面的数据渲染，最终通过 `response ` 响应对象返回渲染完毕的`.html` 页面给客户端接收。
- 客户端直接接收数据渲染完毕的模板页面，将其解析显示在浏览器中即可。

从始至终模板页面编写，读取，数据渲染的整个过程都是在服务器端中完成的，客户端只需要接收页面显示即可。

优点：

- 一次请求，速度较快。

缺点：

- 一次请求数据量过大时，请求的是一整个渲染好的页面，从而会有延迟，用户体验较差
- 利于 SEO，由于服务器返回给客户端的是已经渲染好的页面，其中内容都已经有了，所以 SEO搜索引擎就可以爬取到页面中的内容。



##### 利弊分析

​	首先，在分析两者之间的利弊权衡时，要考虑到 SEO 搜索引擎的优化，SEO 搜索引擎只能爬取到静态网页，不能爬取动态生成的数据【ajax】。所以：

- ​	客户端的 ajax 请求接收到的数据，很难被搜索引擎爬取到，这意味着，用户很难搜索到客户端 ajax 请求的渲染数据，不利于SEO优化。
- ​    服务端直接将所有数据返回给客户端，搜索引擎可以爬取到其中的全部数据内容，这意味着，用户可以搜索到其中的所有数据内容。

在前端项目当中，通常会考虑两者之间的利弊权衡，为了考虑安全，利益最大化，通常会分别两者结合的方式，面对不同的场景，来采用不同的数据渲染方式。

​	` 例如：一个电商网站，电商网站的商品数据一定要能被用户搜索到，用户才能知道这个网站是有这个商品的，为了提高利益最大化，商品页面就需要 采用服务端渲染数据的方式，将所有商品数据都一并渲染完毕后再返回给客户端显示，目的是为了SEO优化，不过商品页面数据量一般都非常大，所以加载会比较慢，用户体验较差；` 

​	 `而在商品中的商品评论列表或其他局部列表中，评论内容并不需要暴露给搜索引擎，实现SEO优化，所以为了提高用户体验，评论列表可以采用客户端渲染数据的 方式来完成，评论列表采用 ajax 异步刷新的方式来完成加载，所以速度比较快，用户体验较好。`

`所以，综上所述，一个真正的大型网站，既不是纯异步也不是纯服务端渲染出来的，通常两者结合使用。`

所以，一个真正的网站在编写页面与数据渲染方式时，要考虑到很多方方面面的问题，例如：性能，用户体验，安全性，同时也要考虑项目的最大利益化等等。



### ejs 模板引擎

`ejs` 模板引擎官网：https://ejs.bootcss.com/

ejs 模板引擎也是一个非侵入式的 JavaScript 模板引擎。

它不会过于改变 HTML 结构，而是只对数据关心，这点与 art-template 引擎一样。不过它更倾向于后台渲染。

- 侵入式：会以模板引擎自己的语法方式来编写 HTML 结构以及 数据的渲染，由它自己来管理 HTML 结构。
  - 侵入式的模板引擎极其难以维护，一旦页面需要更改模板引擎，那就是大出血。例如：pug【jade】 。

- 非侵入式：不会改变 HTML 结构，只对服务器返回的数据关心。
  - 非侵入式的模板引擎后台相对于侵入式模板引擎容易维护得多，它操作的只有数据，并不会管 HTML 结构，所以在页面更换数据渲染方式的时候，只需要将模板引擎自己的语法更换即可。

ejs 模板引擎主要面向于服务器端渲染。可以直接基于 Node.js 身上进行后台的数据渲染。

ejs 模板引擎渲染页面分为两端，服务端调用模板引擎的API传递数据，客户端编写模板引擎静态语法接收数据。

注意：使用 `ejs` 模板引擎渲染的页面以`ejs` 为后缀名。

#### 后台传递数据

在 Node.js 中，ejs 模板是一个第三方模块，需要引入使用。

下载：

```shell
npm i ejs -D
```

引用：

```javascript
const ejs =  require('ejs')
```

`require('ejs')` 解析出来的 `ejs` 模板引擎对象提供了一个 API，专门用于传递与检索数据。

##### ejs.renderFile(file,data,callback)

作用：渲染指定 `file` 页面文件，传入`data` 渲染数据，并执行 `callback` 回调函数。

参数列表：

- `file`：渲染的页面文件路径。
- `data`：以变量形式传入给模板页面的数据，以 {} JSON 格式传入。会被前台的 `<%= %>`标签接收并解析。
- `callback`：渲染页面文件调用的回调函数，接收 `err`、`data`两个参数
  - `err`：当渲染失败或出错时产生的错误对象。
  - `data`：渲染完毕后的最终页面数据。

基本格式：

```javascript
const ejs = require('ejs')

ejs.renderFile('./index.ejs',{ name:'huang',age:123,list:[1,2,3] },(err,data)=> {
    if(err){
      throw new Error('渲染失败')
    }else {
      console.log(data)
    }
})
```



此方法可以适用于后台渲染，但必须配合 `ejs` 在前台的语法才能实现模板引擎渲染效果。

#### 前台模板引擎语法

`ejs` 模板引擎最大的特点就在于，它提供的标签语法可以用来执行 JavaScript 代码。

同时，`ejs` 模板引擎的语法跟 JSP 与 PHP 混合开发的语法基本上很像。

`ejs` 提供了一些标签用于接收后台传入的数据输出，执行 JS 代码等操作，但是需要注意：`ejs` 模板引擎并不会识别 HTML 标签，HTML标签在它眼里只是字符串。

###### `<% code %>`

**流程控制标签**

作用：编译并**执行传入的 `code` JavaScript 代码**，并可在当前页面中使用。

注意：此标签中的 JavaScript 代码编译过后，会在 HTML 结构中消失，只留下编译出来的变量结果。

示例：

```ejs
<div>
    <% for(let i =0;i<=list.length;i++){  %> <!--list 是后台传入的数组变量。-->
	<ul>
       <li> <%= list[i] %> </li> <!--输出遍历后的内容。--> 
    </ul>
    <%} %>
</div>
```



###### `<%= content %>`

**输出标签(原文输出HTML标签) **

作用：接收服务器返回的**变量**并以字符串形式将变量中的数据**输出**到页面上。

注意：`ejs` 模板引擎会将页面内容都视为字符串，所以此标签输出的文本内容可以添加到任何地方，包括 HTML标签的属性值。前提是有数据接收。

例如：`<div class="<%= name%>">`...

示例：

```ejs
<div class='<%= class.div %>'>
    <span><%= data.name %></span>
    <span><%= data.age %></span>
</div>
```

###### <%- content%>

**输出标签(不转义)**

作用：如果不想输出的变量内容被转义，可以使用此标签实现。

示例：

```ejs
<% var name = "littledu" %>
<div>
    Hello, My Name is <%-name %>
</div>
```



###### `<% content-%>`

**输出标签(HTML会被浏览器解析)**

作用：由于以上两个标签在执行完毕之后，都会留下空行等空白区域，因为 `ejs` 当 HTML标签是字符串，所以会按照编写模板时的格式来原样输出。

而在每个 `<%%> ` 标签后加上 `-`，代表在 `<%%>` 标签中的内容输出完毕之后，**消除留下的空白区域**。相当于是识别 HTML标签并解析成合理的格式。

示例：

```ejs
<% 
  let name = '黄开军'
  let age = 13 
-%>
```



###### <% include ./xx %>

**模板嵌套继承标签**

作用：会将传入的 `xx.ejs` 页面文件原样输出到当前页面文件中。有利于模板复用。

注意：传入的 `./xxx.ejs` 是一个文件路径。

示例：

header.ejs

```ejs
<header>
	<ul>
    	<% each user in users%>
        <li> <%= user.name %></li>
        <% each %>
    </ul>
</header>
```

index.ejs

```ejs
<!DOCTYPE html>
<html>
    <head>
        <meta charset='utf-8'>
        <title>Document</title>
    </head>
    
    <body>
        <% include ./header.ejs %> <!--将 header.ejs 的内容输出到当前页面文件中渲染显示。-->
        ...
    </body>
</html>
```

###### <%#  content%>

**注释标签**

作用：注释内容。在此标签中写入的 `content` 内容，不会被`ejs` 模板引擎解析。

示例：

```ejs
<% 
  let name = '黄开军'
  let age = 13 
-%>
 <%# JavaScript 代码%>
```



#### 小案例

index.js

```javascript
const ejs = require('ejs')
                //渲染指定页面
ejs.renderFile('./14-ejs.ejs',{ //传入数据
    ip : 'localhost',
    list: ['huang','kai','jun']
},(err,data)=> {
    if(err){
        throw new Error(err)
    }else {
        console.log(data) //返回渲染后的页面字符串内容。
    }
})
```



index.ejs

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    <% for(let i =0;i<list.length;i++){ -%>
        <p><%= list[i] -%></p>
    <% } -%>

    <%= ip %>

    <% 
    let name = '黄开军'
    let age = 13 
     -%>

     <%# JavaScript 代码%>

     用户名：<input type="text" value="<%= name%>">
     年龄：<input type="text" value="<%= age%>">

     <% include ./server1.js %>
    
     <!--公共模板继承-->
     
</body>
</html>
```



## Express 

#### 概述

​	由于 Node.js 中原生  `http` 模块在项目应用开发中有些方面表现不足无法满足开发的需求，例如页面的多个请求 都是 `http` 模块一步步的写出来的，通常一个项目的组成可能多个页面及路径存放在服务器中，且每个页面可能都会有几十个左右的 css、js、img 等静态资源的请求。

​	那么此时如果都使用原生 `http` 模块进行开发， 无疑代码量会比较庞大，开发效率较低，所以为了提高开发效率，衍生了 Express 快捷的Web开发框架。

​	Express 是一个快捷，开源、小巧灵活的基于Node.js 的第三方 Web开发框架。

​	Express  内部高度封装了 Node.js 的 原生`http` 模块，为Web和移动应用程序提供了一组强大的功能。Express 借助无数的 HTTP 实用程序方法和中间件来轻松构建 Web API。

​	Express 是的作者是 Node.js 社区当中的一个大神 Tj Holowaychuk 简称 tj。它编写了很多涉及到多种编程语言的开发框架，例如 GO、Node.js 、C 等等。他开发出来的框架在社区当中都很人欢迎。且除了 Express 框架之外，基于Node.js 的 Koa 也是由他开发出来的。只不过现在 Express 已经不再由他维护，而是专门的一个组织 expressjs 来维护。

​	Express 官网：http://expressjs.com/

​	注意：Express  是基于 ES6 的 Promise + Generator 来实现异步事件驱动的操作的。但是由于ES6的发展，async await 的出现取代了 Generator ，所以原班人马又开发出了 `koa` 框架，`koa` 框架是基于Promise + async await 语法的，是最新版的框架。

#### 安装

在基于Node.js 的环境下，使用 `npm ` 指令创建项目以及初始化 `package.json` 文件之后，开始下载、安装 Express 第三方框架。

安装：

```shell
$ npm install express --save
```

使用：

 直接通过 `require()` 方法将 `express ` 当做是第三方模块引用。

```javascript
var express = require('express')
```

引入 `express` 模块之后，就可以开始轻松的使用它内部封装的API来构建Web服务。

### 常用API 

#### express()

直接通过 `express` 模块返回接收的 变量执行。

作用：构建并返回一个基本的 Web 服务对象。等同于 **http.createServer()**。

通常规范将构建返回的 Web服务对象命名为 `app` 。

示例：

```javascript
var  express =  require('express')
var app = express() // 构建一个Web服务对象 

//等同于
//var app = http.createServer()
```

基于返回 `app` 服务对象来构建Web应用程序的开发，例如：请求监听事件与绑定端口号

#### app.listen(port,callback)

等同于` server.listen()` 。

作用：为构建的Web 服务应用程序绑定端口号，并在服务应用程序启动成功后执行回调函数。

示例：

```javascript
app.listen(3000,function(){
    console.log('running....')
})
```



#### 基本路由

**路由其实指的是 URL路径 `/xxx` 与回调函数，两者之间的映射关系。**  

一组 url 对应一个回调函数，称为单条路由，多组则称为多条路由。

##### route

在 Web 开发中，单个路由 也叫 “ route ” ，是指 **根据 url ，分配**到**对应的处理程序**。

例如：

```javascript
/users        ->  getAllUsers()
/users/count  ->  getUsersCount()
```

这就是两条路由，当访问 `/users` 的时候，会执行 `getAllUsers()` 函数；当访问 `/users/count` 时，会执行 `getUsersCount()` 函数。

`就好比一个客户【客户端】要出门坐车去一个指定的地方【访问一个已知 url 资源路径】拿东西【请求数据】，客户告诉司机要去某某大厦【告诉服务器客户端要访问 url 地址：`/xxx`】，司机知道后立马启程赶往某某大厦，并将东西拿给客户【接收到客户端要访问的 url 地址，并执行对应的回调函数处理请求并返回响应体】。`

总而言之，路由是一种URL -> 处理函数的映射概念。

其次， 设定一条 route 路由的时候，不仅仅是根据 URL 的不同，还会根据 URL地址请求的方式是否匹配。

请求方式共分为两种方式：get / post ：

get / post  两种方式都是属于不同的路由，即使 url 资源路径一样，但是实际上是两条路由。也就是说，一个 `/users` 可以同时定义 get 和 post 两种处理方式。这样就可以利用不同的请求方法让一个请求路径使用多次。

如果一个 url 只定义了 get 请求方式处理函数的路由，那么当客户端用 post 方式请求时，则会找不到正确的路由。

##### router 

​	而服务器一般会提供多个 url 资源路径 `/xxx` 给客户端访问，客户端访问了某个 url 资源路径后，服务器根据请求的 url 路径，执行对应的回调函数进行请求处理，这也就意味着会出现多条路由；

一个项目的组成肯定会有多个模块，包含 入口模块，其他组件模块等等，其中肯定会定义很多条路由方法，为了让各个模块独立，单个，各司其职，也就是一个模块专门做一件事，实现**模块分离**，以更好的管理多条路由与函数之间的映射关系处理，Express 提出了 **router** 对象概念。目的是为了提高项目的可维护性，以及开发效率。

router 可以理解为是一个路由容器或者说是一种机制，也叫路由映射表，它管理了一组 route 路由。

**将所有的 url -> 回调函数的路由方法提取出来，全部定义到一个模块当中，并创建 router 路由容器对象，将所有的路由方法都挂载到它身上，通过 router 统一管理，定义，分配多组路由方法，最终导出给入口模块使用，通过app.use() 将路由容器挂载到服务器对象身上，当有客户端请求则调用 router 路由容器对象并在其中寻找相应 url 对应的路由处理方法。**

使用 express 对象来创建一个 router 容器对象：

```javascript
var express = require('express')
//创建路由容器
var router = express.Router()
```

简单来说，route只是进行了 URL 和函数的映射，而在当接收到 一个 URL之后，去路由映射表查找对应的函数，这个过程是由 router 来处理的。



###### 示例

router.js 路由容器：

```javascript
var express = require('express')
var Student_handle = require('./student')

//创建路由容器,进行管理，分配多组路由方法
var router = express.Router()

//请求首页
router.get('/',function(req,res){
    Student_handle.find(function(err,data,next){ // 文件操作模块 : callback(null,JSON.parse(data))
        if(err) next(err)

        //进行数据渲染
        res.render('index.html',{
            students: data
        })
    })
})

//请求添加学生页面
router.get('/students/new',function(req,res){
    res.render('new.html')
})

//处理添加学生数据渲染
router.post('/students/new',function(req,res){
    //req.body: 用户以 post 方式提交的 学生表单数据
    //传入 req.body 数据与回调函数，回调函数的作用是用来接收异步文件操作 方法 save 的回执结果【err 是否=== null】。
    //由此可以发现，回调的真正作用是拿到异步操作的结果并对结果进行处理。
    new Student_handle(req.body).save((err,ret,next)=> {
        if(err){
            // 如果文件操作方法 save 操作失败 返回了err 错误对象，则直接 500报错给客户端
            next(err)
        }
        //如果传入的 err 对象为 null， 则表示文件操作方法 save 操作成功，则重定向到首页显示最新的学生列表数据。
        res.redirect('/')
    })
})


//请求渲染编辑学生页面
router.get('/students/edit',function(req,res,next){
    //根据学生传入的 id 读取到此学生的信息，并将学生信息渲染到页面中，在页面上由用户按照信息进行修改。
    Student_handle.findOne({_id : req.query.id},(err,info)=> {
        if(err){
            next(err)
        }
        res.render('edit.html',{
            student : info
        })
    })
})

//处理编辑学生信息的表单请求
router.post('/students/edit',function(req,res,next){
   //将表单提交的 学生信息传入 updateById() 方法中，并存储到文件中，最终重定向到首页
   Student_handle.updateOne({ _id : req.body.id.replace(/^\s*|\s*$/g,"") },req.body,(err,ret)=> {
        if(err){
            next(err)
        }
        res.redirect('/')
   })
})

//删除学生信息
router.get('/students/delete',function(req,res,next){
    //根据 id 删除指定学生数据，并重新写入文件，最终根据返回结果判断是否报错或者是重定向到首页
    Student_handle.deleteOne({ _id : req.query.id},(err)=> {
        if(err){
            next(500)
        }
        res.redirect('/')
   })
 })

 //全局错误处理中间件
router.use(function(err,req,res,next){
    res.status(500).send({
        err_code : 500,
        message : err.message
    })
})

module.exports = router
```



app.js 入口模块：

职责：

- 创建服务

- 一些服务相关配置
  - art-template 模板引擎
  - body-parser 解析 post 表单 请求体的配置
  - 提供 `express.static()`静态服务

-  挂载路由容器到 app 服务对象身上

- 监听端口启动服务	

```javascript
var  express = require('express')
var bodyParse = require('body-parser') 
var router  = require('./router')   //引入路由模块

//构建服务对象
var app = express()

//模板配置，只要是以  html 为后缀名的文件都是用 art-template 模板引擎来数据渲染
app.engine('html',require('express-art-template'))

//body-parse 解析 post 表单请求体 application/x-www-form-urlencoded 兼容表单提交
app.use(bodyParse.urlencoded({ extended : false}))
// 兼容body-parse插件的 json 数据 
app.use(bodyParse.json())

//注意。引擎配置必须在 挂载 router 路由容器之前完成。
//提供静态服务,只要用户使用 /public/ 路径来访问资源，即可直接访问服务器下的 public 目录下的所有静态资源
app.use('/public/',express.static('./public'))

//挂载路由容器到 app 访问对象身上，只要当有客户端访问则立即调用 router 路由容器并从中查找请求 url 路径对应的路由处理方法。
app.use(router)

//绑定端口号，启动服务
app.listen(3000,function (){
    console.log('running')
})
```

router.js 

​	职责：

- 专门包装多组路由方法，并导出给入口模块使用。

```javascript
var express = require('express')

//路由模块：专门定义路由方法，并统一由  router 路由容器调用，管理，分配。并最终导出给 app.js 入口模块的 app 服务对象 使用

//由 express 对象 创建一个路由容器，由路由容器来定义 多组路由方法
var router = express.Router()

router,get('/',function(req,res){
    res.render('index.html')
})

router,get('/student',function(req,res){
    res.send('student page')
})

//导出给 app 服务使用
module.exports = router 
```



##### 路由设计

在架构一个Web项目程序的时候，需要预先设计出项目当中整个使用到的多组路由关系，根据请求方法、请求路径、 是否有 get 参数 、是否有 post 参数，作用等几个方面来设计好一组路由，并最终完成处理代码实现。

例如：

| 请求方法 | 请求路径       | get 参数     | post 参数  | 作用                                 |
| -------- | -------------- | ------------ | ---------- | ------------------------------------ |
| GET      | /              |              |            | 访问首页                             |
| POST     | /students_code |              | name='xxx' | 访问 name 参数所表示的学生的成绩信息 |
| GET      | /Seach         | keyword,pvid |            | 访问/Seach 路径，并返回渲染页面      |
| POST     | /Seach         |              | id、price  | 在/Seach 的渲染页面下进行表单提交    |

【其中/Seach 路径分别使用了两次 GET POST 各定义一个处理方法，根据使用情况而使得资源路径可以重复使用，例如 get 的时候为访问某个url 地址，post 的时候是在此  url 地址下进行表单数据的提交与处理，而不用重新再去一个  url 地址来处理。】

​	最终以一张表的形式最终罗列出整个项目所使用到 的资源路径的作用，方式等等描述，以更好的架构整个项目的 Web开发。

#### 路由处理方法

路由处理方法主要有 get  和 post 两种，这两种分别代表着不同的客户端请求方式的处理。它们都等同于 `server.on()`方法。

##### app.get(url,callback)

等同于 `server.on()`。

作用：为一个 url 资源路径绑定一个回调事件。当客户端以 `get` 方式请求了设定的`url`  资源路径后，执行回调函数，并进行请求处理。

**一个 `app.get() ` 对应一个 `url ` 请求路径的事件处理；多个 url 请求处理，开启多个 app.get()。**

**如果客户端访问了一个此Web服务下不存在的 url 资源路径，此方法会自动返回 404 的错误提示页面内容。**

`callback`回调接收三个参数 `req、res、next`：

- `req`：请求对象
- `res`：响应对象
- `next`：表示**下一步**。它是一个执行方法，用于**指向下一个相同类型的路由中间件。**
  - **同时，这是一个 Promise 化的执行方法，可以将当前中间件所有属性抛给下一个相同请求方式，请求路径的中间件来使用。**
- 同时，**相同类型**的 `中间件`方法之间可以在 `req` 和 `res`两个对象身上互相传递值。
  - 也就是说上一个 `get() ` 中 `req、res` 定义的值，通过 `next()` 方法执行传递过后，会赋值给下一个 `get()` 中间件中的 `req、res` 对象身上。
- 也就是说，**其实每个相同的中间件之间就是 Promise 对象的传递。而 next() 就是相当于 `then()`。**
- `next()` 方法除了代表下一步之外，还会将上一级的路由方法中，req 和 res 中的所有属性带给下一级路由方法中的 `req` 和 `res` ，且会**覆盖**。

`next()` 执行原理如图：

![](Node.js-media/next()执行原理.png)

示例：

```javascript
app.get('/aa',(req,res,next)=> {
    console.log('a')
    req.usertype = 'client' //往当前中间件身上定义属性，
    res.send('a')
    next()//Promise 化，将当前中间件中的所有属性抛给下一个
})

app.get('/bb',(req,res,next)=> {
    console.log('c')//并没有执行，请求路径不相同。
})

app.get('/aa',(req,res,next)=> {
    console.log(req.usertype)//client。接收到上一个抛出的中间件所有属性
    console.log('b')
})
```

如果没有给定任何参数，代表只要是 `get` 请求都会由此中间件来负责：

```javascript
app.get((req,res,next)=> {
    if(req.url=='/list'){
       ...
    }
    res.send(...)
})
```



##### app.post(url,callback)

作用：为一个 url 资源路径绑定一个回调事件。当客户端以 `post`方式请求了设定的资源路径后，执行回调函数，并进行请求处理。

**一个 `app.post() ` 对应一个 `url ` 请求路径的事件处理；多个 url 请求处理，开启多个 app.post()。**

**如果客户端访问了一个此Web服务下不存在的 url 资源路径，此方法会自动返回 404 的错误提示页面内容。**

`callback`回调接收三个参数 `req、res、next`：

- `req`：请求对象
- `res`：响应对象
- `next`：是一个执行方法，用于指向下一个相同类型的路由中间件。
  - 可以发现，其实 `next()` 就是一个 Promise 对象化的操作，可以抛给下一个相同请求方式，请求路径的中间件。

示例：

```javascript
app.post('/',function (req,res){
    res.send('访问 首页')
})

app.post('/port',function (req,res){
    res.send('访问 /port 资源')
})

app.post('/pinglun',function (req,res){
    res.send('访问 /pinglun 资源')
})
```

由以上可以得知，其实 Express的 get()  post() 都是基于 Promise 化的两个中间件，两者之间可以互相传递信息值，以完成分布式的整体工作。

如果没有给定任何参数，代表只要是 `get` 请求都会由此中间件来负责：

```javascript
app.post((req,res,next)=> {
    console.log(req.body)
    res.send(...)
})
```

**`get` `post ` `use` 都是属于中间件，中间件的最大用处就在于用来负责某个请求相应的 IO 过程，同时它们本质上都是一个个 Promise 对象，可以互相联系、传值。**

###### body-parser解析 POST 普通数据

在 Express 中并没有为 `app.post()` 方法内置获取 POST 请求体的属性，需要引入一个第三方包 `body-parser` 才能获取。

- **注意：``body-parse` 模块只能处理普通 POST 数据。**

下载、安装：

```shell
$ npm install --save body-parser
```

下载好 `body-parser` 第三方包之后，需要借助 express 对象的` app.use() `方法进行配置，才能正常使用。

配置：

```javascript
var express = require('express')
//0.引入 body-parser 模块
var bodyParse = require('body-parser')

//1.结合 app.use() 方法配置 body-parser 第三方包。
// parse application/x-www-form-urlendcoded 兼容表单提交数据。
app.use(bodyParse.urlencoded({ extended : false }))
//parse application/json 兼容 json 格式数据
app.use(bodyParse.json())
```

**配置好 `body-parser` 第三方包后，Express 会自动在 `app.post()` 方法中为 request 请求对象内置一个 `req.body` 属性。**

###### req.body 属性

- **req.body ： 以 {} 对象的形式返回客户端发送过来 post 请求体中的请求参数。**

示例：

```javascript
var express = require('express')
//引包
var bodyParse = require('body-parser')

var app = express()

app.listen(3000,function(){ console.log('running...') })
app.engine('html',require('express-art-template'))

//配置 body-parser 第三方包 以获取 post 体参数 
app.use(bodyParse.urlencoded({ extended : false }))
app.use(bodyParse.json())
//说明：解析 post 表单中带有 URL编码格式与 JSON格式的请求数据。

app.get('/',function(req,res){	//请求3000端口号，默认返回首页
   res.render('01-获取post请求体参数.html') 
})

//使用，app.post() 方法中的request对象会多出来一个 body 属性
//可以用来获取 客户端发送过来的 post 请求体参数，以对象形式返回。
app.post('/post',function(req,res){
    console.log(req.body)
    res.send(req.body)
     //首页【/ 路径】post 表单提交的数据: {"name":"huang ","age":"123456"}
})
```

手动实现 `body-parse` 模块的 `urlencoded()`功能：

```javascript
const querystring = require('querystring')

module.exports = {
    urlencoded(){
        return (req,res,next)=>{
            let arr = []
            req.on('data',buffer=>{
                arr.push(buffer)
                console.log(buffer)
            })

            req.on('end',()=>{
                let post = querystring.parse(Buffer.concat(arr).toString())

                req.body = post
                next()
            })
        }
    }
    /*
    //返回 urlencoded 函数，此函数中又包含一个回调函数。回调函数在 server 中return 并执行。
    在内部使用 原生的 req 请求对象的 POST 普通数据的监听事件，并最终将解析出来的POST 普通数据赋值给一个 req 新的属性 body 
    并通过 next() 方法将 req 的body 属性以及数据以 Promise 的形式传递给下一个 路由方法
    */
}
```



###### multer 解析POST 文件数据

`multer` 模块的主要功能是解析POST 中包含的**文件**数据。 `body-parse` 模块面向的是 POST 普通数据，而它面向的是 POST 文件数据，通常情况下，都是两者配合使用以完成 POST 数据的解析。

- **它是用于处理`multipart / form-data`的中间件。**

下载、安装：

```shell
$ npm i multer -D
```

引用：

```javascript
const multer = require('multer')
```

下载好此模块后，需要进行中间件配置，以 `app.use()` 方法初始化全局的 `req` 属性配置：

```javascript
let obj = multer({ dest: './static/upload' }) //上传的文件存储位置
app.use(obj.any()) //表示服务器 任何类型的文件都可以解析接收。
```

配置好之后，`obj.any()`  方法会在接下来的路由中间件中 ，为`req` 对象添加一个 `files` 属性。

###### req.files 属性

**作用：以对象形式返回解析出来的上传的文件信息。**

示例：

```javascript
const express = require('express')
const multer = require('multer')

const app = express()
app.listen(3000)

let obj = multer({ dest : './upload' })//规划出 文件上传的路径
app.use(obj.any()) //表示上传的任何类型的文件都可以接受

app.post('/res',(req,res)=> {
    console.log(req.files)
    /*[ { fieldname: 'files',
    originalname: '传智播客ajax后续实例课程效果演示.html',
    encoding: '7bit',
    mimetype: 'text/html',
    destination: './upload',
    filename: 'fd4f179c050d99c5d7a090ee046735cb',
    path: 'upload\\fd4f179c050d99c5d7a090ee046735cb',
    size: 979 } ]
    */
})
```



Express 框架中的 `request/response` 对象底层与原生 `http` 模块是一样的，只是有些 response 对象的AP 有所不同 ，同时Express框架所提供的处理方式更加简洁。

##### request 对象

###### req.query 属性

作用：以对象形式返回客户端发送过来的请求体中的请求参数。Express 内置的 request 对象属性。

注意：这个属性只能在 `app.get()` 请求方法中使用。

在原生 `http` 模块中，先是通过` url` 模块通过 `url.parse()`方法解析出客户端的 url 请求地址，并且第二个参数要设定为 true，最终 url.query 属性才能获取请求体中的请求参数。

示例：

```javascript
app.get('/',function (req,res){
    //req.query 以对象形式返回请求中的请求参数
    console.log(req.query) //{ name: 'jack', age: '19' }
    res.send('访问 首页')
})
```



##### response 对象

###### res.send(data)

等同于 `res.write() + res.end()`。

- 注意：由于 `res.send()` 是 `res.write()  +  res.end()` 的组合，意味着 `res.send()` 会关闭响应输入流，所以在 `res.send()` 后面是不能再执行 `res.wirte()` 的，不过在其之前可以【还未关闭】。

作用：返回 data 响应体给客户端并自动结束会话。

示例：

```javascript
app.get('/pinglun',function (req,res){
    //自动根据响应体的内容，设定 ContentType 内容类型响应头信息。
    res.send('访问 /pinglun 资源')	//返回响应体
})
```

**注意： Express 框架中 的 response 对象会按照响应体的内容，而自动设定 `Content-Type` 响应头信息。**也就是说不需要自己特别地为响应体做出 `res.setHeader(Content-Type,text/html;charset=utf-8`)` 这样的响应体内容类型处理了。

**注意：send() 方法会自动设置响应头信息，所以不要与 `res.setHeader('Content-Type')` 一起混用。后者只能跟 res.end() 配合使用。**

###### 重定向

**res.redirect( url )**

作用：重定向到某个 url 路径去。内部会将 statusCode 改为 302，Location 响应头改为 传入的指定 url 路径。且会自动结束会话。

示例：

```javascript
res.redirect('/')
//重定向到 / 路径中【 / 路径 通常为首页】。
```

###### res.json(obj)

作用：将 传入的 `obj` JSON 格式的对象转为字符串，返回给客户端。**相当于  JSON.stringify()。**

示例：

```javascript
return res.status(200).json({
     status_code : 0,
     message : "注册成功!"
})
```

**注意：服务器重定向针对异步请求无效！！！**

​	**服务端： 同步重定向**

​	**浏览器：同步、异步重定向**

##### 404 处理

在 Express 当中，如果客户端访问了服务器根本没有设定的路径，默认会返回 `Can not Get/Post /xxx` 的响应体，而如果想要为项目配置 404 页面，让客户端在请求不存在页面时，返回好看点的 404 页面或做出处理。可以在单独在所有路由方法之后加一个中间件函数 `app.use()`，并传入一个带有 `req、res对象` 的回调，此回调的作用就是 处理404页面。

示例：

```javascript
app.get('/xxx',function (req,res){
   
})

//中间件方法
app.use(function (req,res){
   //所有未处理的请求都按照 404 在这里进行处理。
})
```



#### 静态资源统一处理

​	在之前，由于服务器默认不允许任何目录资源通过客户端输入路径来直接访问，所以要单独为某个路径下的静态资源进行统一处理，比较费时费力，而Express 框架中封装了这种统一处理静态资源的API，如下：

###### app.use(url,dir)

作用：公开当前 Web 服务器下某个目录资源并对外提供能直接访问的 url 地址，让客户端可以直接通过给定的 url 地址来直接访问公开的资源。

url： 针对于客户端可以访问公开静态资源要输入的 url 路径。可以自定义，也可以与真实的文件目录名相同。例如：/public/ || /static /。

dir：传入 `express.static(文件目录)` 方法，作用：真正的公开某个在服务器下的资源文件目录。

​	**注意：express.static() 方法传入的是真实存在Web服务器下的文件目录路径，并不是 url 路径，所以一定要加上文件路径标识符`./`，表示在当前目录中查找到 `/static` 目录并将其公开。**

可使用此方法 来公开多个静态资源目录。

示例：

```javascript
app.use('/static/',express.static('./static/'))
//用户可通过 /static/ 来访问 由 express.static() 方法真实公开的 ./static/ 文件目录下的静态资源。

app.use('/public/',express.static('./static/'))
//这样也可以，/public/ 是针对于客户端访问要输入的url 路径，而后者是Web服务器自己要真实公开的文件目录名。
```

以上方式，是服务器规定客户端一定要以 `/public/` 路径才能访问到公开的静态资源。

而 app.use() 方法还有一种方式：省略第一个 url 参数，只定义要公开的资源目录。例如：

```javascript
app.use(express.static('./static'))
```

这种方式的定义，就是客户端只要输入 `/static` 目录下的静态资源名，例如 `xx.js` 就可以直接访问这个 `js` 资源，不需要在前面添加什么特定的 url 资源路径符【有多重目录还得需要加目录结构】。

不过为了更好的保护公开资源的目录路径，所以一般配合 `path` 模块的 `join()` 方法与 全局成员`__dirname` 来实现公开资源的绝对路径设置。如：

```javascript
app.use('/public/',express.static(path.join(__dirname,'./public/')))
// url 路径名	文件所处的绝对路径。dirname + /public/  使用 path.join()将两者组合起来。	
```



### 使用模板引擎

想要在 Express 框架中结合模板引擎使用，例如 art-template 模板引擎，需要安装一些依赖项以及配置。如：

##### 安装依赖项

```shell
$ npm install --save art-template //安装art-template模板引擎
$ npm install --save express-art-template // 安装 art-template 在 Express 框架中的依赖项。
```

##### 引擎配置

安装好 art-template 模板引擎对于 Express 框架的依赖项之后 ，需要通过 express 这个模块对象来进行一些引擎配置设置，才能正常使用。如：

```javascript
var express = require('express')
var app = express()

//模板引擎设置
app.engine('html',require('express-art-template'))

//## 以下代码可以省略：以下代码的作用主要是用于设置 Express 的一些默认约定。
var path = require('path')
app.set('view',{
    debug: process.env.NODE_ENV! == 'production'
})
app.set('views',path.join(__dirname,'views'))
app.set('view engine','html')
//##

//使用路由【就是正常使用】
app.get('/',function(req,res){
    //使用模板引擎进行数据渲染。
    res.render('index.html',{
        user: {
            name : "aui",
            tags : ['art','template','nodejs']
        }
    })
})
```

以上代码中，这一句代码是最关键的：

```javascript
app.engine('html',require('express-art-template'))
```

**第一个参数 `html` 表示当渲染以 `.html` 结尾的文件时，使用 `art-template` 模板引擎进行数据渲染。** 如果想渲染其他的文件，则更改第一个参数即可。

>不过 Express 希望要以 `art-template` 模板引擎渲染的文件都以 `.art` 为后缀名，目的是为了更好的一眼知道这个 `.art` 文件是被 `art-template` 模板引擎渲染的，但是这种方式没有必要。



`express-art-template` 是专门用来在 Express 中将 `art-template` 模板引擎整合到 Express 环境中的。

只要引用了 `express-art-template` 就不需要引用 `art-template` 模板引擎了，但是也必须安装。

因为 `express-art-template` 内部依赖了 `art-template` ，在引入 `express-art-template` 的同时会一并加载`art-template` 模板引擎模块。

##### res.render(page,data)

作用：传入 data 模板数据对传入的指定 page 页面进行数据渲染【结合 art-template 模板引擎】。

如果只有第一个 page 参数，则表示此页面不需要数据渲染，直接将页面返回给客户端显示。

res.render(url,data) 方法是 Express 对象提供给 response 对象调用的，在默认情况下，此方法不可以被使用，只有当配置了模板引擎才能使用此方法来对指定页面进行数据渲染。

注意：由于Express 约定开发人员将所有的 html 视图文件都放入 `views` 目录中，所以 page 参数只需要模板页面名即可，它默认会去当前项目中的 `views` 目录中查找，不需要文件路径，例如： xxx.html，否则报错。

而如果要寻找的 `html` 视图文件，还有一层 `admin `目录，则也需要加上`admin/xxx.html`目录名。

此外，如果想修改所有视图的默认约定存储位置 `views` 为其他目录，可以这样：

```javascript
app.set('views',path.join(__dirname,'./views'))
//注意：第一个参数一定为 views，默认以 views 目录 的绝对路径为数据渲染的 html页面的存储位置
```



重写留言板小案例：

```javascript
var express = require('express')

//启动服务
var app = express()

//绑定端口号
app.listen(3000,function(){console.log('running...')})

//统一处理静态资源公开
app.use('/public/',express.static('./public'))

//模板引擎设置，规定以 html 为后缀名的 则以 art-template 模板引擎来渲染。
app.engine('html',require('express-art-template'))

//日期格式化
function getTime(date){
    let year = date.getFullYear()
    let month = parseInt(date.getMonth()) + 1
    let day = date.getDate()
    let hours = date.getHours()
    let minutes = date.getMinutes()

    return year + '年' + month + '月' + day + '日' + hours + '时' + minutes + '分'
}

//渲染数据
var comments = [
    {
        name: 'Blue',
        message: '我什么时候能拥有甜甜的恋爱...',
        time: getTime(new Date())
    },
    {
        name: 'Jack',
        message: '你想多了····',
        time: getTime(new Date())
    },
    {
        name: 'Swiper',
        message: '传统手艺不能丢！！！女朋友有游戏好玩吗？',
        time: getTime(new Date())
    }
]

app.get('/',function(req,res){//请求首页，有数据渲染，则传入数据对象给 index.html 首页解析
    res.render('index.html',{
        comment : comments
    })
})

app.get('/post/',function(req,res){//留言板，没有数据渲染直接返回页面给客户端
   res.render('post.html')
})

app.get('/pinglun/',function(req,res){//发布留言处理
    let data = req.query
    data.time = getTime(new Date())
    comments.unshift(data)
    
    //重定向到首页【/ 路径】
    res.redirect('/')
})
```

### Cookie/Session 

Cookie 与 Session 都是客户端与服务端之间交互时，用来保存用户请求/响应的数据的。但是它们之间也有本质性的区别：

##### Cookie 

Cookie  是存储在浏览器的，在请求服务器的时候，会作为某种用户凭据发送给服务器。

- cookie 的数据大小一般不超过 4k。

**Cookie 最大的作用是作为用户凭证【客户端与服务器之间交流过程中，浏览器用户相对于服务器的凭证】。**

由于 HTTP 是无状态的，在客户端与服务端之间交互时，HTTP 自己并不会根据业务做出某些操作来控制交互过程中的一些状态。例如：某些交互的关键性数据的增删改查存等操作。所以就有 `域` 的概念，`域 ` 就是一个容器用于存储交互过程中产生的一些关键性数据，域有多个，Cookie 就是 其中之一。

Cookie 域 的主要作用是用来存储交互过程中产生的用户凭证，例如 Session-ID，以及其他不重要的数据。

**Cookie 数据 存储于 浏览器中。由浏览器来控制网站交互过程中 产生的Cookie 数据。**

​	就好比用户名，用户一登录某个网站不需要重新登录就直接登录之前的操作状态，这就是浏览器操控 Cookie 所产生的效果，不需要重新登录，请求一次服务器，同时也给服务器减轻了压力。

但是，由于 Cookie 是存储在客户端的，安全性并没有保障，很多时候，用户可以伪造浏览器的 Cookie 数据，在网站中通过伪造的 Cookie 数据来进行一些操作。服务器只会检测 Cookie 数据是否符合，并不会看是谁在操作。所以 **Cookie 域并不能存储关键性的隐私数据**。

​	例如：用户的权限状态【用户是否是一个会员，如果使用 Cookie 来控制用户是否是一个会员，那么用户可以伪造代表用户是会员的 Cookie 数据发送给服务器，服务器检测到这个用户请求自带的 Cookie 数据表示这个用户是会员( 其实并不是 )，依然会给这个假用户会员权限】。

为此，出现了 Session 域。

##### Session 

Session 域是存储在服务器上的，主要用来存储客户端与服务器之间交互过程中产生的一些重要的关键性数据。

​	例如：用户权限控制数据。在网站权限过滤过程中，都是依靠对象来存储一个用户的数据，其中之一的属性就是表示这个用户是不是会员，而这个权限属性就是存储在服务器上的关键性数据。之后，下次用户再登录请求的时候，服务器会在 Session 域中检测此用户的权限属性并控制此用户是否是会员，客户端只需要拿着这个属性来显示用户是否是会员即可。

同时，Session 在存储用户的关键性数据之后，会留一个 Cookie 数据在浏览器中，这个 Cookie 数据就是用来访问服务器 中指定 Session 数据的钥匙，这个钥匙就是浏览器以 Cookie 的形式访问服务器中的 Session 数据。这个 Cookie 数据是服务器动态给定的，它只是一个钥匙，真正的数据在服务器中，所以起到了保护网站交互中产生的关键性数据的效果。

​	而如果用户手动把浏览器留的 Cookie 数据给删除了，那么在下次登录的时候，浏览器需要重新获取用户数据登录，以致于服务器需要重新检测此用户是否是会员。

**简单理解就是 ：在网站交互中，Cookie 用来记录用户名，实现登录状态持久化效果，Session 用来保存登录的用户的关键性隐私数据，浏览器通过Cookie 保存的用户数据来访问服务器中保存的用户的关键性隐私数据来操控用户的某些关键状态。**

注意：默认 Session 是内存存储的，服务器一旦重启，Session 就会丢失。真正的生产环境中会把 Session 持久化存，也就是服务器不会关闭。

###### Session 原理

> ​	客户端在第一次请求服务器后，服务器会发送一个专属于当前用户操作的一个 Session-ID 给当前用户，并将此 Session-ID 保存到缓存数据库中，表示为用户状态信息，之后在每次用户登录的时候，浏览器会将此用户的 Session-ID 发送给服务器，服务器按照给定的 Session-ID在缓存数据库中查询对应的用户登录状态信息，并返回给客户端，客户端根据得到的用户信息作出相应的处理。

Session 原理如图：

![](Node.js-media/Session-ID%E8%BF%87%E7%A8%8B.png)

###### Session 的本质

​	Session 其实本质上也是 cookie ，只不过在 Session 之前，返回给客户端的 cookie 是存储着用户的真实数据，但因为用户可以通过浏览器的开发者工具【F12】来直接操作修改 Cookie 数据，而导致用户数据不安全，所以出现了 Session。在出现Session之后，要求将用户的真实数据存储在后台，然后新建一个 Session-ID 以 cookie 的形式返回给客户端，此时 cookie 中存储的就是 Session-ID，用户发送给服务器查询并获取对应的用户真实数据。

​	Session-ID 值不可篡改【没有规律不可逆破解，加密可按照规律可逆破解】，而一旦篡改则无法匹配。

浏览器Session-ID 如图：

![](Node.js-media/%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84Session-ID.png)

#####  两者的关系

###### Cookie

Cookie 存储在浏览器，其实在某种程度上来说是**极其不安全**的。

> 【用户可以直接通过浏览器 F12 键的 Application 下的 cookies 选项来修改 cookie 值发送给服务器。】

小卖部场景：

`小卖部【服务器】搞活动“满十瓶，送一瓶”`

`为了方便小卖部知道哪些顾客的积分情况、规定顾客在小卖部买水的时候【请求服务器】，都会送给他一张积分卡【返回Cookie】，积分卡放在顾客身上，由顾客保管【Cookie 存储在浏览器中】。`

`在每次来小卖部买东西的时候，顾客都带他的专属积分卡【Cookie】来让小卖部为其添加积分【刘篮球直接引用存储的 cookie 进行数据请求】。直到满十瓶。`

以上的场景案例中，存在一种很大的隐患：

`积分卡存储在顾客身上，顾客随时可以积分造假，对于小卖部来说这是不安全的。【就好比 Cookie 存在浏览器中，用户使用浏览器可以对 Cookie 进行篡改并私自以此 Cookie 请求服务器】`

于是，便出现了 Session 的概念。

###### Session 

Session 是存储在服务器中的，在隐私程度上做了一定的保障。

将 真实的数据存储到服务器中，让浏览器带着验证凭据来匹配查询数据，在某种程度上保证了数据的安全性。

但是 Session 并不是独立存在的，它其实是 基于 Cookie 存在的。也就是说，其实服务器返回给浏览器的 Cookie 中包含着存储着真实数据的 Session 的 ID编号，以此 `Session-ID`在请求服务器时进行匹配并拿到真实数据。

- 注：Session-ID 也叫 token

小卖部场景：

`为了防止用户积分卡造假的问题，小卖部改变了之前的计划，将积分卡放在小卖部中，并写在专门记录的本子上【Session 域】。`

`同时，在顾客第一次来买水的时候，给他一个编号，让顾客以后带着编号来记录积分。【服务器返回专属 Cookie 给浏览器，浏览器自己拿着 Cookie【包含着 Session-ID】 请求服务器中存储的真实数据】`

`顾客在去小卖部买水的时候，报上自己的专属编号，小卖部则在本子中查询是否有对应的编号并给予积分记录。【浏览器带着 Cookie 请求服务器 Session 域中的 Session-ID 并匹配拿到数据】`

以上案例，子一定程度上保证了用户隐私数据的安全性，但是也还是会有一些可能的隐患：**Session 劫持**。

###### Session 劫持

指的是 在客户端与服务器交流过程中，服务器返回给客户端的 Cookie 中包含的 `Session-ID` 被其他人知道，并使用了此 `Session-ID` 进行登录及一系列操作，从而拿到了不属于他的真实数据。

小卖部场景：

`顾客 A 的积分卡编号，告诉了 顾客B，而顾客B为了占便宜，在小卖部买水的时候报了顾客 A 的积分卡编号，从而使用了 只属于顾客A的满十瓶，送一瓶的特权拿到了不属于顾客B的水。`

Session 劫持的隐患对于服务器来说，可以通过Session-ID的生命周期缩短等计划来进行规范。

#### cookie-parser

Express 默认不支持 cookie 的操作，需要用到第三方包 `cookie-parser` ，这个是专门为 Express 提供的后台操作 Cookie 数据的资源包。

下载：

```shell
$npm i cookie-parser -D
```

引用：

```javascript
const cookie = require('cookie-parser')
```

##### 配置

 在使用此模块之前，需要通过`app.use()` 中间件为所有的 `req` 对象绑定一个 `cookies` 属性，让其能够返回客户端发送过来的 cookie 数据集。

```javascript
app.use(cookie()) //为所有 中间件配置 cookie 属性。
```

##### `req.cookise`

为所有中间件配置好 `cookie` 属性之后 `request` 对象就可以操作 cookie 对象了。

作用：以对象形式返回客户端发送过来的 cookie 数据集。

示例：

```javascript
const express = require('express')
const cookie = require('cookie-parser')
const app = express()

app.listen(3000)
app.use(cookie())
app.get('/a', (req, res) => {
    console.log(req.cookies)//  { ad: 'adada' }
    res.send('ok')
})

```

##### response.cookie(key,value,init)

作用：设置一个 Cookie数据返回给客户端。其中传入的值有 `key`、`value` 、`init`配置 等信息。

参数列表：

- `key` ： 返回的 cookie 键、
- `value` ：cookie 键对应的cookie 值。
- `init`： 以`{}` 形式保存关于此 cookie  的相关配置信息。例如 来源路径，主域名，生命周期等等常用配置。
  - `domain` ：**设置保存此 cookie 的主域名**。也就是此 cookie 从哪发出。归属于哪个主域名站点。
    - **cookie 本身是不能从一个域名到另一个域名进行跨域请求访问的。**
    - 但是网站分为主域名与子域名两种。
      - 例如 www.baidu.com 【主域名】 >  baidu.com.cn【子域名】
    - **子域名可以访问主域名，而主域名不能访问子域名。**
    - 一般情况下，所有关键的 cookie 数据都是保存于 主域名的，这样能保证所有子域名都能够进行 cookie 访问，否则因为主域名不能访问 子域名的限制而导致 cookie 无法发出。
  - `path`：**设置此 cookie 保存的在某个主域名下的具体路径。**通常设置为 `'/'` 。表示保存在根路径。
    - path 属性与 domain 属性相反，规定 cookie 不能向下访问。
    - 也就是说，某个保存了 cookie 数据的路径只能访问上一层路径，不能访问下一层路径。
  - `maxAge`：**设置 此 cookie 存在的最大生命周期**。当本地时间过了此规定的生命周期后，此 cookie 会自动销毁。【以毫秒为单位】。

基本格式：

```javascript
res.cookie('count',13)
```

示例：

```javascript
const express = require('express')
const cookie = require('cookie-parser')
const app = express()

app.listen(3000)
app.use(cookie())
app.get('/a', (req, res) => {
    console.log(req.cookies)
    res.cookie('ad','adada',{
        domain : 'localhost',//此 cookie 保存的主域名
        path : '/',//此 cookie 在某个主域名下保存的具体路径位置
        maxAge : 18*86400*1000 //此 cookie 将保存 14天后自动销毁
    })

    res.send('ok')
})

```

##### cookie 签名

由于 cookie 本身的限制性，导致数据极其不安全，但是客户端与服务器之间的通信又是基于 cookie 的，为此，出现了 `cookie 签名`的规范。希望以此来保证某些关键性 cookie 数据 的一定安全性。

cookie 签名是由后台来控制的。

签名：

​	其实就是为 cookei 添加某个认证凭证的约束。用来验证cookie数据是否被修改过。

​	在服务器返回 cookie 时，会为此 cookie 添加一个约束再返回给客户端，此约束就是一种凭证。

​	凭证的作用就在于浏览器与服务器交互的过程中，如果其他人修改了签名后的 cookie 数据，浏览器再次发送给服务器的时候，检测出已签名的 cookie 数据是被修改过的，则认为此 cookie 数据是不安全的，无法匹配，从而不接受此 cookie 的请求。

- 通常需要签名的 cookie 都是关键性数据。
  - 因为添加了签名值的 cookie 数据体积量会大幅度增加，在交互时，产生的流体积也会相应庞大起来，比较耗费资源。

###### 使用

随着 cookie 签名概念的推出，就需要为某些关键性 cookie 的配置也需要做出相应的修改。

cookie 签名本质上是一种字符串值，可以后台自定义设置，且不对外公开。由 `cookie()` 初始化方法来定义。

通常都会将为 cookie 签名的字符串值进行加密操作。

如：

```javascript
const cookie = require('cookie-parser')
app.use(cookie('Hge8415tejeasedgHJIirhiw7')) //签名值。
```

- **只要后台在添加 cookie 返回的时候，此字符串值，会添加到 cookie 的 `value` 值中，返回给浏览器。**

###### res.cookie() 签名特殊配置

同时，在通过 `res.cookie()` 添加 cookie 时，需要进行一些额外的配置。

- `httpOnly`：规定此 cookie 只能由后台来操作，前台浏览器无法显示。主要用于保存关键性的 cookie 数据。例如：`已签名`的 cookie 。取值 ： true/ false。
- `secure`：设置安全性 cookie 。表示只有当通信协议为 `https` 时，此cookike 才能使用。取值 : true / false 
  - 这是由于  `https` 安全性协议 出现， 为配合此协议 cookie 也出现了此配置。
- `signed` ： 规定此 cookie 是否需要`签名` ，取值 true 【签名】 / false 【不签名】。
  - 一旦设置为 true，那么 `app.use(cookie('Hge8415tejeasedgHJIirhiw7'))` 中的加密字符串值，就会添加到此返回的 cookie 数据条中。表示为已签名的 cookie 。

如：

```javascript
res.cookie('ad','adada',{
        domain : 'localhost',
        path : '/',
        maxAge : 18*86400*1000, //保存 14天
    	httpOnly : true,
        // secure : true,
        signed : true
})
```

添加了 签名值的 cookie 数据，其 `value` 值会有对应的改变。如：

![](Node.js-media/cookie 签名.png)

`key` :  ad，`value` ：`s%3Aadada.bFCrX44CiNbzwmvOmanJfbCrHpkkKo2puJFDKSxtV7s`



配置信息：

- `s`  ：代表此 cookie 值是已签名的 cookie。
  - 浏览器会将后台设定的签名值与此 cookie 后带的一堆加密签名值进行二次验证匹配，以确保无误。
- `%3A`: 这是一个 URI编码的`:` 符号。
- ` adada.` ：cookie 真实数据。后面随着的 `.`  符号代表后面接着的是 此cookie的 签名值字符串。
- `bFCrX44C..`：加密后的 cookie 签名值字符串。

最终格式：`value` ：`s: 值.签名值字符串`。

###### `req.signedCookies`

作用：专门返回已签名后的 cookie 数据集。以对象形式返回。

示例：

```javascript
app.use(cookie('Njihr45e1j231yrkjrh'))
app.get('/a', (req, res) => {
    console.log(req.cookies) //未签名
    console.log(req.signedCookies)//已签名
    res.send('ok')
})
```

结果：

```javascript
{ ad: 'aaa' }
```

如果用户在浏览器中修改了 签名后的 cookie 数据，那么 `req.signedCookies` 返回的 value 值 会变成 `false`。

如：

```javascript
{ ad: false }
```

`false` ： 此 cookie 数据被其他人修改过，无法通过匹配，从而无法拿到真实数据。以此保障 cookie 数据的安全性。

cookie 是需要配合 Session 来完成数据信息的交互。

#### cookie-session

由于 cookie 的安全性极差，这时候就需要 Session 来将重要数据存储在后台，同时提供 Session-ID 给浏览器。

Session-ID 是后台返回给前台的，添加到指定 cookie 身上，让 cookie 带着 Session-ID（也叫 token） 【钥匙】来访问并匹配，以获取到真实的 Session 数据。

由于 Session-ID 可能会被劫持而导致数据不安全，所以此模块自带 Session-ID 加密。

下载：

```shell
$npm i cookie-session -D
```

引用：

```javascript
const cookieSession = require('cookie-session')
```

##### 配置

Session 主要有两种配置信息：

- `keys` ： 设置 Session-ID，通常为了提高数据的安全性，都会设置一个循环 Session-ID，也就是用数组定义多个 Session-ID，不同的用户 cookie 添加不同的  Session-ID。
  - 注意：Session-ID 不加密，只是 Session-ID 在浏览器表示的是一堆转换后的乱码，代表的是 ID 编号值，对应后台保存的用户数据。

- `maxAge`： 返回的每个 Session-ID 的生命周期。为了防止 Session-ID 被其他人劫持，所以一般将 Session-ID的有效期都设置为比较短的时间，例如 20 分钟。

Session-ID 与 签名 cookie 很像，只不过 Session-ID 能更好的存储体积量大的数据，而 签名 cookie 只能是存储一些体积量小的数据。

如：

```javascript
app.use(cookieSession(
	keys : ['hdfUIo23IO2','Ji3Gieghiweqio2','WIH5ihjGWj2'],
    maxAge : 20*60*1000
))
```

Session 数据通常存储在数据库、内存当中，其中 Express 可以通过 `mysql-session` 模块来完成在 MySQL数据库存储 Session 数据。	

##### 基本操作

Express 中的 Session 存储在 request 对象中，以  `req.session` 表示。

而在在 JavaScript 的角度看，Session 表示为一个对象，根据  JavaScript 的语法，对象的增删改查只需要对象本身通过属性调用符【 **.** 】来操作即可。

- 增加/修改 Session 对象的数据：req.session.xxx =  xxx
- 访问 Session 对象中的数据 ：req.session.xxx
- 清除 Session 对象中的数据： req.session = null
  - 但是这种方法不严谨，虽然 req.session 中的 xxx 属性值没了，但是属性还在，所以需要更严谨的做法：
  - **delete req.session.xxx**

示例：

```javascript
const express = require('express')
const cookieSession = require('cookie-session')

var app = express()
app.listen(3000)

app.use(cookieSession({
    keys : ['ghuiod2io','HJioghiop23IHJ','hjHJIG9O23IOrOiohP'],
    maxAge : 20*60*1000
}))
app.get('/a',(req,res)=> {

    if(!req.session['view']){
        req.session['view'] = 1 // 新建一个当前用户的 Session 值。代表用户第一次访问。
    }else {
        req.session['view']++ //更改当前用户的 Session值，以记录用户的访问次数
    }

    req.session['amount']  = 99.8
    console.log(req.session) //{ view: 19, amount: 99.8 }
    
    res.send(`欢迎您第${req.session['view']}次访问本站，您当前可用余额为 ${req.session['amount']}`)
})
```



#### express-session

Express 默认不支持 Session ，需要使用到 第三方包 `express-session`。这个是专门为 Express 提供的操作 Session 数据的资源包。

下载：

```shell
npm install express-session
```

引用：

```javascript
var  session  = require('express-session')
```

##### 配置

在使用 `express-session` 之前，需要通过 `app.use()` 中间件将此第三方包的功能绑定到当前 `app` 服务器对象身上。同时如果引用了  `router` 路由容器，一定要在 `aap.use(router)` 之前配置好。

```javascript
app.use(session({
  secret: 'keyboard cat',
  resave: false,
  saveUninitialized: true
}))
```

配置项：

- secret 【加密】: 
  - 在保存用户输入的密码时，虽然已经可以通过第三方包`blueimp-md5` 来进行多重加密，但是由于Session 存储数据的时候，会发配一个 Cookie 给浏览器用于访问 Session中的数据，有可能还会有人通过恶意伪造 Cookie 数据来匹配 Session。所以为了更进一步得提高 Session 数据的安全性，在 保存的 Session 数据后面加一个特殊的字符串，这样就算其他人伪造了同样的Cookie 数据，但是在 Cookie 【钥匙】 与 Session 【锁】匹配的过程中，由于伪造的 Cookie 数据并没有新加的特殊字符串，所以无法匹配，最终避免 假 Cookie 数据拿到真 Session 数据。
- resave ：...
- saveUninitialized：true  
  - 在默认为 true  的情况下，即使后台没有存储用户的 Session 数据，在每一次刷新都会自动分配一个 Cookie 数据给浏览器，且每个自动分配的 Cookie 数据都不一样。
  - 如果为 false，则必须在用户登录后，后台存储了用户的 Session 数据的时候，才会给浏览器分配一个 Cookie 数据，这个 Cookie 数据是持久化的，每次刷新都不会改变。且每次删除了 Cookie数据，用户都需要重新登录，获取一次 Cookie。所以，通常为了数据持久化，都设置为 false。

配置上以上中间件后，即可在 `request` 对象中调用 `session` 对象了。

##### 基本操作

Express 中的 Session 存储在 request 对象中，以  `req.session` 表示。

而在在 JavaScript 的角度看，Session 表示为一个对象，根据  JavaScript 的语法，对象的增删改查只需要对象本身通过属性调用符【 **.** 】来操作即可。

- 增加/修改 Session 对象的数据：req.session.xxx =  xxx

- 访问 Session 对象中的数据 ：req.session.xxx
- 清除 Session 对象中的数据： req.session = null
  - 但是这种方法不严谨，虽然 req.session 中的 xxx 属性值没了，但是属性还在，所以需要更严谨的做法：
  - **delete req.session.xxx**

示例：

```javascript
const express = require('express')
const session  = require('express-session')
const app = express()

app.listen(3000)
app.use(session({
    secret: 'keyboard cat',
    resave: false,
    saveUninitialized: true
  }))

app.get('/a', (req, res) => {
    console.log(req.session) //返回客户端发送过来的 Session 信息。
    res.send('ok')
})

```

结果：

```javascript
Session {
  cookie:
   { path: '/',
     _expires: null,
     originalMaxAge: null,
     httpOnly: true } }
```



## 中间件

### 概念

​	在服务端与客户端之间的整个交互过程当中，数据的IO 【请求/响应】处理，服务端要对客户端请求的数据根据业务逻辑与需求来进行分类地，不同地，针对性的统一处理，并最终返回给客户端处理好的数据。

​	而在数据处理的过程当中，服务器统一预先设定多个处理方法【handle】，用来专门应对不同的数据处理，每个处理方法都对应不同的数据处理方式，且每个处理方法之间是独立的，互不影响，它们各司其职。这些处理方法就是数据请求过程中的一个个**处理环节**。

​	在Node.js 中，其实中间件就是一个个处理环节，且本质是**函数体**，这些函数体经过封装之后，作为`模块` 统一被服务器的请求入口文件引用，并根据 `CommonJS` 规范来进行模块同步加载处理。

​	也就是说，这封装好的一个个`模块`就是多个不同的`中间件` ，中间件顾名思义就是在客户端与服务端 **之间** 针对于数据进行针对性处理的不同处理环节【处理模块】。中间件按照业务需求定义不同的执行顺序，且通过 `require()` 方法同步加载到服务端入口文件，当客户端有请求发送过来之后，先统一按照进行规范化处理，之后按照业务需求对请求数据采用不同的中间件来针对性处理。

例如，客户端以 get 方式请求数据，就封装一个专门处理 `get` 请求方式的数据，还有 `post` 请求方式等等... 

​	`就好比自来水厂的工作原理模式：自来水厂掌握着大量的水源【数据】，日常用户需要使用自来水厂经过水源过滤处理之后的干净水【客户端请求服务端数据】，在这个用户使用自来水的过程中，自来水厂需要根据自来水特性设定不同的处理环节，例如加絮凝剂 -> 反应沉淀池 -> 过滤池 -> ... -> 用户使用自来水【服务端设定多个中间件处理环节处理请求数据】。这整个过程中，自来水厂设定的处理水源的处理环节，在编程中就叫做【中间件】，中间件专门应对不同的数据处理方式，就好比数据处理环节，且多个处理环节【中间件】之间少了谁都不行，数据都会有问题。直到最终经过多个中间件的处理，没问题的数据返回给客户端使用。`

如图：

![](Node.js-media/中间件流程.png)

形象理解如图：

![](Node.js-media/中间件流程理解.jpg)

### 简介	

​	**中间件** 在 Node.js 中被广泛使用，它通常泛指一种特定的**设计模式**，一系列的**处理单元**，过滤器和处理程序，以**函数**的形式存在，连接在一起，形成一个异步队列，来完成对数据的任何预处理和后处理。

​	它的优点在于**灵活性**：使用中间件我们可以用极少的操作就能得到一个插件，用最简单的方法就能将新的过滤器和处理程序扩展得到一个现有系统上。

​	在Node.js 中，原生的 `http` 模块并没有 `req.query 【get 请求处理】` 、`req.body【post 请求处理】` 、`cookie` 、`session`、以及 `模板引擎`，这些都是通过第三方插件来完成封装并为我们所用的，第三方插件通过封装了插件的底层实现，以 `模块` 的形式存在，并提供一些接口被开发人员引入、使用，从而开发人员在现有 Node.js 环境中能够以 API 调用的形式就能完成一个插件的扩展、绑定并使用，这些第三方插件就是`中间件`。它们都是专门针对于不同需求来实现的解决方案，插件之间互不影响，可统一绑定到当前 Node.js 服务中使用。

​	中间件以模块的形式存在，分别使用`.js` 文件存储，并统一被`中间件管理器`  管理。

​	中间件的本质就是一个请求处理方法，把用户从请求到响应的整个过程分发到多个中间件中去处理，目的是为了提高代码的灵活性，动态可扩展的可维护性。

#### 中间层与中间件

中间层是一种概念性的解决方案，主要面向于项目后台开发过程中，负责分担主服务器的一些工作，例如缓存，代理，用户请求/响应【IO吞吐量】等，让主服务器能降低复杂度的同时，提高性能以及数据的安全性。

而中间件则是一种`库`，是在服务器端辅助实现某种操作提供的 API 库，通常为内置库或者第三方库。

所以、中间层与中间件是两种截然不同的东西。

### Express 的中间件

​		Express是一个路由和中间件Web框架，它具有自己的最小功能：Express应用程序本质上是一系列中间件函数调用。中间件其实就是为 Express  完成一些特定功能的内置包，第三方包等资源。

​		由此可以发现，Express 其实就是一堆中间件集成的Web开发框架，由于集成插件的特性，造成了 Express 是一个极简、轻量级的框架。同时，Express 本身并不具备某些特定功能，而是通过引入第三方资源包再为 Express 构建的应用程序添加此功能，从而实现功能强大，耦合性低的应用程序服务，想用就引入，不想用就不用，而不是一开始就自带，显得应用程序臃肿。

中间件介绍官网：http://expressjs.com/en/guide/using-middleware.html

中间件本质上是一个方法，通过定义中间件方法来实现对数据的处理环节定义。

在 Express 当中通过使用 `app.use()` 特定方法来新建一个中间件，并在新建的中间件中对不同请求进行针对性处理。

**中间件按照定义顺序而同步执行，当有请求进来，会按照中间件的定义顺序，执行第一个中间件。而后者中间件等待前者中间件执行完毕，且被前者的中间件指向匹配之后再执行，否则请求一直等待在前者中间件中。**

#### app.use(url,callback)

作用：新建、配置中间件，传入一个 `callback` 回调函数，回调函数内部是专门用于处理请求数据相关的配置。

如有对某个 `url` 请求路径有特殊性要求，可以传入 第一个参数 `url` 路径，并通过 `callback` 对其专门处理。

参数列表：

- req ：request 请求对象
- res ：response 响应对象
- next ：本身是一个方法，用于匹配下一个符合条件的中间件，将执行权移交给下一个匹配的中间件，被指向是下一个中间件将被执行。

在Express 中，中间件分为多个种类：

> - 多个不同类型的中间件定义形成中间件队列，以同步形式执行。

如果没有给定 `url` 和 `callback` 参数则代表，所有的请求都会经过此中间件，可以用来处理所有解析经过此请求的操作。就像处理静态服务一样：

```javascript
app.use(express.static('./static/'))
//只要是请求了 static 路径的请求都会由此中间件负责。
```



#### 万能匹配中间件

描述：

​	这种类型的中间件不关心请求的 url 路径、请求方法。

​	只要当客户端有请求发送过来，就立即执行此类型的中间件，并在`callback` 回调内部处理 `request` 请求，也可直接返回 `response` 响应。

```javascript
app.use(function (req,res,next){
    console.log(1)
    res.send('1')
})
```

如果想要让请求往下一个中间件执行处理，可执行 `next()` 方法，来指向下一个 `app.use()`。

**注意：在`next()`执行权移交的过程中，前者中间件不能使用 `res.send()` 结束会话返回响应，否则会报错。**

`如果 app.use() 中间件 没有 通过 next()方法指向下一个 app.use() 中间件，那么当前请求则会一直停在当前中间件中`

例如：

正确示例：

```javascript
app.use(function (req,res,next){
    console.log('1')
    next()//指向下一个 app.use() 中间件
})

app.use(function (req,res,next){
    res.send('2') //被执行，开始执行，在此中间件中返回响应
})
```

错误示例：

```javascript
app.use(function (req,res,next){
    res.send('1') //又结束响应
    next()  //又要执行下一个中间件对 请求做处理。
    //两者冲突，抛出错误 Error: Can't set headers after they are sent.
})
app.use(function (req,res,next){
    res.send('2')
})
```



#### 特定路径中间件

描述：

​	规定只有当 `url`请求路径符合 `app.use()` 方法给定的第一个 `url` 路径参数时，才会进入此中间件执行，否则一辈子都不会进入。

​	通过 `app.use()` 方法，传入第一个参数 `url` ，此参数代表客户端要访问的请求路径**开头**。也就是说客户端只要以 `/xxx` 开头的请求路径发送请求过来，则进入定义了 `/xxx` 的特定中间件中执行处理。

​	同时，特定中间件中的 `request` 对象的 `url` 属性，会返回 `/xxx` 后面的请求子路径。

​	在匹配路径中间件的过程中，会判断特定中间件规定的 `url` 路径是否匹配，如果不匹配则**向后**继续判断下一个中间件是否匹配，在匹配的过程中，如果中间件匹配则进入并执行。

示例：

客户端输入 `url` 地址：http://localhost:3000/a

```javascript
app.use('/a',function (req,res,next){
    console.log(req.url)    //返回 /a 后面的剩余子路径：/b/c/d/adw
    res.send('1')    
})
```

两种类型的中间件的混合使用也会有不同的情况发生。如：

###### 情况一：

​	注意：按照同步加载的规则，如果特定中间件前面有`万能中间件`，那么首先会执行前者，且如果前者没有调用 `next()` 方法，那么就算客户端的 `url`请求 路径符合特定中间件规定的路径，那也不会执行后者。

而如果前者执行了 `next()【不执行 res.send()方法】` ，且用户输入的 `url` 请求路径的开头与 特定中间件规定的 `/xxx` url 路径匹配的话，才会执行此特定路径中间件。

示例：

用户输入 `url` 路径地址：http://localhost:3000/a

```javascript
app.use(function (req,res,next){//被执行
    console.log('222')
    //res.send() 如果执行了此方法，结束会话，同样执行不到任何下一个 app.use
    //next() //只有调用此方法，且 /a 符合下一个 app.use() 方法，下一个 /a 的中间件才会被执行
})

app.use('/a',function (req,res,next){//前者未调用 next() 方法，此中间件未被执行，即使用户输入了 /a 开头的 url 请求路径，也不会执行它
    console.log(req.url)   
    res.send('1')    
})
```

###### 情况二：

​	如果同时定义了`/a`、`/b` 这两个路径参数的中间件，且用户同时输入了`/a/b`的请求路径，那么按照**哪个 url 路径开头则进入对应的特定中间件的规则来执行。**

示例：

用户输入 `url` 路径地址：http://localhost:3000/a/b

```javascript
app.use('/a',function (req,res,next){	// url 地址 /a 先开头，此中间件首先被执行，后者不会执行。
    console.log('a')
    next()
})

app.use('/b',function (req,res,next){ // /b 在 /a 后面，此中间件不会被执行。
    console.log('b')
})
```

###### 情况三：

如果在匹配顺序的过程中，多个中间件中间掺杂着`万能中间件`，那么此 `万能中间件`一定会被执行。

用户输入 `url` 路径地址：http://localhost:3000/a/b

```javascript
app.use('/a',function (req,res,next){
    console.log('a')
    next()
})

app.use('/b',function (req,res,next){
    console.log('b')
    next()
})

app.use(function (req,res,next){//一定会被执行。来者不拒
    console.log('c')
})

# 输出：a c
```



###### 情况四：

注意：如果同时定义了多个相同 `url` 地址的特定路径中间件，后者不会覆盖前者，而是按照同步执行顺序两者都会被执行。

- 同一个请求所经过的中间件都是同一个请求对象、响应对象。也就是说，多个相同 `url` 地址的特定路径中间件可以共享同一个 `request`  和 `response`  对象。

示例：

用户输入  `url` 地址：http://localhost:3000/a/b/a/d/adw 

```javascript
app.use('/a',function (req,res,next){ //同一个请求经过的中间件，共享请求与 响应对象
    req.foo = 'bar'
    console.log('a')
    next()
})

app.use('/a',function (req,res,next){//同一个请求经过的中间件，共享请求与 响应对象
    console.log(req.foo) // bar
    console.log('a 2')
    next()
})

app.use('/b',function (req,res,next){
    console.log('b')
    next()
})
 
app.use(function (req,res,next){
    console.log('c')
})

# 输出： a -> a 2 -> c
```

由此可以发现：多个中间件互相都是独立的，毫无关系的，只要定义了并符合条件都会执行，即使代码相同。



#### 路由级别中间件

严格类型的中间件，会根据请求方法，请求路径的不同来设定不同的中间件以及处理方法，其实就是常用的 `app.get()` 以及 `app.post` 两者，或其他不常用的，例如：`app.put、app.delete` 等...。

也就是说 ，其实 `app.get` 和 `app.post ` 两个都是中间件，它们也具备中间件的所有功能以及特性，只不过它们是比较严格的。

>  第一种不分请求方法、请求路径的中间件，第二种区分请求路径，第三种区分请求方法、请求路径。

#####  基本使用

`app.get()` 方法可以使用 `next()` 方法来指向下一个中间件。同时 `app.get()` 方法也可以与 `app.use()` 混合使用，且多个相同的 `app.get()` 方法不会被覆盖，而是按照定义顺序同样执行。

示例：

`url `  地址：http://localhost:3000/

```javascript
app.use(function (req, res, next) {//触发
    console.log('1')
    next()
})

app.get('/', function (req, res, next) {	//触发
    console.log('get /')
    next()
})
	
app.use(function (req, res, next) {//触发
    console.log('2')
    next()
})


app.get('/', function (req, res, next) {//触发
    console.log('get / 2')
    next()
})

app.get('/a', function (req, res, next) {//不触发，不符合规范 /a
    console.log('get /a')
    next()
})

/**
 *  1
    get /
    2
    get / 2
 */
```



#### 处理404 中间件

为整个前端项目服务配置一个 404 页面，当客户端访问的 `url` 地址都不匹配中间件绑定的所有路由方法时，返回 404 页面。

基本格式：`app.use(function(req,res){})`

注意：处理  404 的中间件，只有一个 `callback` 回调参数，且这个回调参数，也只接受 `req` `res` 两个参数。代表 404 页面的处理。

注意：此中间件写在 `app.use(router)` 路由绑定中间件后面。

示例：

```javascript
//模板引擎设置，以 html 为后缀名的文件都使用 art-template 模板引擎来渲染。
app.engine('html',require('express-art-template'))

//配置 body-parse ，解析表单 post 请求体
app.use(bodyParse.urlencoded({ extended : false}))
app.use(bodyParse.json())
//说明：解析 post 表单中带有 URL编码格式与 JSON格式的请求数据。

//注意。引擎配置必须在 挂载 router 路由容器之前完成。
app.use(router)

//统一配置 404 页面中间件
app.use(function(req,res){
    res.render('404.html')
})
```



#### 错误对象处理中间件

在 `router`  路由容器中，为每组路由方法都统一配置一个全局错误对象处理中间件，当某组路由方法发生错误时，会自动查找此中间件来进行错误处理。

注意：错误对象处理中间件必须接受四个参数 `err,req,res,next` ，四个参数必不可少，否则少一个参数就被视为其他中间件了。

基本格式：

```javascript
app.use(function(err,req,res,next){
    res.send({
        err_code : 500,
        message : err.message
    })
})
```

在使用全局错误处理中间件的时候，当`get`、`post` 路由方法发生错误时，可以通过 `next(err)`，将 `err` 错误对象通过 `next()` 方法传递给全局错误处理中间件。

也就是说，当 `next() ` 方法传入参数时，视为错误处理。它只会查找当前域下的错误处理中间件，即使在代码顺序中，有其他的中间件掺杂，也不会查找其他的中间件，而是只进入错误处理中间件【前提是错误处理中间件的参数个数正确】。

示例：

路由方法：

```javascript
//删除学生信息
router.get('/students/delete',function(req,res,next){
    //根据 id 删除指定学生数据，并重新写入文件，最终根据返回结果判断是否报错或者是重定向到首页
    Student_handle.deleteOne({ _id : req.query.id},(err)=> {
        if(err){
            next(500) //找到当前域下的错误处理中间件，并统一处理错误对象。
        }
        res.redirect('/')
   })
 })
```

错误处理中间件：

```javascript
 //全局错误处理中间件
router.use(function(err,req,res,next){
    res.status(500).send({
        err_code : 500,
        message : err.message
    })
})
```

#### 内置中间件

从版本4.x开始，Express不再依赖于[Connect](https://github.com/senchalabs/connect)。之前包含在Express中的中间件功能现在位于不同的模块中; 查看[中间件功能列表](https://github.com/senchalabs/connect#middleware)。

Express具有以下内置中间件功能：

- [express.static](http://expressjs.com/en/4x/api.html#express.static) 提供静态资源处理服务，如HTML文件，图像等。
- [express.json](http://expressjs.com/en/4x/api.html#express.json) 使用JSON有效负载解析传入的请求，也就是解析 JSON 格式的请求。
  - **注意：适用于Express 4.16.0+**
- [express.urlencoded](http://expressjs.com/en/4x/api.html#express.urlencoded)  使用URL编码的有效负载解析传入的请求，也就是解析 URL编码的请求。
  - **注意：适用于Express 4.16.0+**



#### 第三方中间件

经常使用的第三方资源包：

- [body-parser](http://expressjs.com/en/resources/middleware/body-parser.html)
- [cookie-parser](http://expressjs.com/en/resources/middleware/cookie-parser.html)
- [session](http://expressjs.com/en/resources/middleware/session.html)
- [cookie-session](http://expressjs.com/en/resources/middleware/cookie-session.html)
- [connect-rid](http://expressjs.com/en/resources/middleware/connect-rid.html)
- [compression](http://expressjs.com/en/resources/middleware/compression.html)
- .....等等

## Koa

#### 概念

​	Koa 也是一种快捷，简便的基于 Node.js 的第三方Web开发框架，它是同一个原先 Express 框架的开发团队开发出来的。所以 koa 框架与 express 框架很像，只不过是在 Express 的某些特性方面进行了优化应用，从而使得 Koa 能够更好的面向于大型Web应用的开发。

​	Express 由于 自身的特性限制【router 路由中间件始终挂载在 server 服务器对象本身】，而往往大型应用都会有很多层路由，这就导致了 Express 在进行路由设计时，一大堆没有明确性关系的路由方法写在一起，导致路由结构混淆，从而并不适合于大型应用的开发。

例如：

```javascript
app.get('/',(req,res)=>{})
...
```

​	koa 框架针对于此进行了优化，将 router 路由中间件的部分，从服务器对象身上分离提取出来作为一个独立的模块运行，并让路由容器之间有了父子级的关系，使得在进行大型应用开发的时候，能够对Web应用所使用到的路由更好的架构，让开发者有一个很清晰的思路。

Express 与 koa 的区别：

Express ： 基于 封装回调的形式来编写异步操作，但始终是回调形式，容易造成回调代码结构混乱且不易维护。

koa ： koa 是基于 Promise 异步代码同步化编写的形式来进行代码操作。同时，它也分为几种版本：

- v1 ：基于 Generator / yield 形式的异步操作
- v2：【过渡版本】 基于 Generator / async 形式的异步操作
- v3：基于 async / await 形式的异步操作。

下载：

```shell
npm i koa -D
```

引用：

```javascript
const koa = require('koa')
```

#### 创建基本服务

新建服务：通过 `new` 的形式创建一个新的服务器对象。

```javascript
let server = new koa()//返回一个服务器对象。
```

##### server 对象

此对象是一个初始化后的服务器对象，用于构建服务应用。可以用于监听服务应用的端口号，全局环境上下文等。

###### server.listen()

监听端口号：还是与以前一样，通过 `listen()` 方法来完成。

```javascript
server.listen(3000)
```

###### server.use(router)

作用：为当前服务应用绑定一个主路由中间件，让服务应用能够拥有客户端路径请求的接收处理权限。

示例：

```javascript
const koa = require('koa')
const Router  = require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()//新建一个 路由

router.get('/a',async (ctx,next)=> { //添加路由处理方法。
    console.log(ctx.id) //123

    ctx.body = '123'
})
server.use(router.routes())//为当前服务应用绑定一个主路由中间件。
```



###### server.context

作用：路由中间件回调中 `ctx` 参数的 `prototype` 原型。可以通过此属性为 `ctx` 对象添加实例属性。

`ctx` 对象是每个定义好的路由回调的环境上下文对象，其中定义了该此路由所涉及到的请求、响应等等属性。`server.context` 属性添加的属性内容，会自动分配到 `ctx` 对象身上并在路由回调中使用。

示例：

```javascript
const koa = require('koa')
const Router  = require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()

server.context.id = '123' //为 ctx 对象添加属性。

router.get('/a',async (ctx,next)=> {
    console.log(ctx.id) //123

    ctx.body = '123'
})
server.use(router.routes())
```



### 中间件

koa 天生不带路由中间件对象，不能像 Express 那样使用服务器对象直接 `app.get()` 形式来创建一个路由方法。

且前面提到，koa 与 Express 最大的区别就在于，koa 将路由中间件对象从服务器对象身上分离出来，单独作为一个模块运行，这就意味着，koa 框架想要创建路由设计，就需要引入对应的路由模块来完成。

#### `koa-router` 路由模块

此模块是 koa 框架从 服务器对象身上分离出来的路由中间件独立模块，让路由中间件可以脱离服务器对象的限制，自行按照特定的方式来完成路由结构的设计，而不需要像 Express 一样，一切路由设计都需要通过 服务器对象来完成，而导致一大堆的 `app.get()、app.post()` 方法在同一处地方出现，容易导致代码结构混乱，且开发思路不清晰。

下载：

```shell
npm i koa-router -D
```

引用：

```javascript
const Router = require('koa-router')
```

##### 创建路由

将引入的 `koa-router` 模块作为对象直接通过 `new Router()` 的形式新建一个路由对象。

此路由对象就代表一个路由中间件，可以进行 `get`、`post`、`use` 等路由方法的设计。
示例：

```javascript
const Router = require('koa-router')
let router = new Router() //新建一个路由对象。
```

- 注意：只有 `new Router()` 返回新建的路由对象，才能使用 `get` ,`post` ,`use`等中间件路由方法。

###### router.get(url,callback)

作用：`GET` 形式的路由中间件，任何 `url` 路径的 `GET` 形式都会由此路由方法来控制。并执行 `callback` 回调处理。

参数列表：

- `url` ：请求路径。

- `callback` ： 请求路径的回调处理。此回调函数接收两个参数 `ctx`、`next`。
  - 与 Express 不同的是 ： Express 的路由方法是 接收 `req,res,next` 三个参数分别代表`请求`、`响应`、`下一步`，而 `koa-router` 模块的路由，则是 `ctx、next` 分别代表 `环境上下文对象`，`下一步`。
  
  - `ctx`： `环境上下文对象`，代表此路由中间件的全局环境。其中包含着请求、响应对象及其他相关属性。
    
  - `next`：下一步操作，这是一个方法，调用此方法会调用下一个路由执行。
  
    - koa 中的next 方法使用，需要配合 `await` 关键字来完成【因为执行的下一步路由回调由 async 来引导】。
  
    - ```javascript
      const koa = require('koa')
      const Router = require('koa-router')
      
      let server = new koa()
      server.listen(3000)
      
      let app = new Router()
      app.get('/',async (ctx,next)=> {
      
          ctx.body = '123'
      
          await next() //抛给下一个同类型，同路径的路由中间件处理
      })
      
      app.get('/',async (ctx,next)=> {
      
          console.log(ctx.body) //123
          ctx.body += '456' //123 456 字符串拼接
      })
      
      server.use(app.routes())
      ```

示例：

```javascript
router.get('/a',async (ctx,next)=> {
    console.log(ctx.req.url)    //返回请求路径。/a
    console.log(ctx.req.method) //返回请求方法 GET HEAD 

    ctx.res.write('111') // 返回响应体内容。这是 node.js原生 response 对象的内容。
    
    ctx.body = 'ok' //返回响应体。
    ctx.body += '200' //通过字符串拼接的形式添加响应内容到 body 响应体队列中并返回给客户端。
})
```

- 注意：koa 框架只是对原先 Node.js 进行了封装，其中Node.js 原生的 `req`、`res` 原有的功能还是会有。

###### router.post(url,callback)

作用：`POST`形式的路由中间件，任何 `url` 路径的 `POST`形式都会由此路由方法来控制。并执行 `callback` 回调处理。

参数列表：与 `GET` 方式一样。

示例：

```javascript
router.post('/a',async (ctx,next)=> {
    console.log(ctx.req.url)    //返回请求路径。/a
    console.log(ctx.req.method) //返回请求方法 GET HEAD 
    ctx.res.write('111') // 返回响应体内容。
    
    ctx.body = 'ok' //返回响应体。
    ctx.body += '200' //通过字符串拼接的形式添加响应内容到 body 响应体队列中并返回给客户端。
})
```



###### router.all(url,callback)

作用：不管客户端是以何种方式访问，都会经过 `router.all()` 中间件定义的配置及处理。

通常此方法用来做客户端与服务器之间文件请求交流时的缓存及其他配置。

参数：

- `url` : 指定客户端请求的路径。
  - `''` ：空字符串，代表当前路由的`/` 根路径。例如 直接访问`admin/`
  - `'*'`：代表当前路由中间件下的所有路径。
  - `'xxx'` ： 代表具体的请求路径访问。

示例：

```javascript
const koa = require('koa')
const Router = require('koa-router')
let server = new koa()
server.listen(3000)

let router = new Router()

router.all('/a',async (ctx,next)=> { //单个
    console.log(ctx.query)

    ctx.body = '1'
})

router.all('',async (ctx,next)=> { //请求 / 根路径
    console.log(ctx.query)

    ctx.body = '1'
})

router.all('*',async (ctx,next)=> { //所有路径都会处理。
    console.log(ctx.query)

    ctx.body = '1'
})

server.use(router.routes())
```

同时，可以用此方法来对当前路由中间件做出统一错误处理。

**路由统一错误处理**

利用 `all()` 方法中 `*` 参数，可以统一管理当前路由所有的路径，以及 `next()` 方法指向下一个路由中间件的特性，为当前路由中间件所有路径都统一处理错误。

示例：

```javascript
const koa = require('koa')
const Router = require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()

router.all('*',async (ctx,next)=> {//统一管理此路由容器下的所有路由中间件的请求处理。
    try {
        await next() //代表下一个路由中间件。
    } catch (error) {
        ctx.throw('123')
    }
})

router.get('/add',async (ctx,next)=> {//统一管理此路由容器下的所有路由中间件的请求处理。
    ctx.body = 102
    //此处的错误会被上级 all() 接收并处理。
})

server.use(router.routes())
```



###### router.use(url,router)

作用：将子路由中间件到指定对象身上。例如：将新建好的 router 子路由绑定到其他主路由身上。

注意：主路由对象调用。

- `all()` 方法主要面向于路由中间件方面的统一管理。

- `use()` 方法主要面向于多个中间件之间的绑定处理。

参数列表：

- `url` ：子路由的请求路径，表示当请求指定 `url`  路径时，则由后面传入的子路由 `router` 来负责处理。
- `router`：绑定到主路由身上的子路由。通过 `router.routes()` 方法来映射出子路由的路由结构本身。

示例：

```javascript
userRouter.use('/admin',adminRouter.routes())
//当用户访问 /admin 路径时，由 adminRouter 此子路由对象来负责处理响应。
```

其实`use(url,requre('./router/admin'))` 形式的路由组合，其实是 url 与后面路由中间件 提供的路由路径字符串拼接：

```javascript
admin.get('/admin',async ...)
```

```javascript 
server.use('/',require('/admin'))
```

最终组合成：`//admin` 的路由路径字符串。路由其实就是一个字符串。

###### router.routes()

作用：返回路由对象本身的路由结构。

- 用于配合主路由调用`router.use()` 方法并传入子路由调用 `router.routes()`。
- 表示为 将子路由绑定到主路由身上，作为它的下级存在。

注意：由子路由对象调用。

示例：

```javascript
const koa = require('koa') //引入 koa框架模块
const Router = require('koa-router') // 引入 router 路由中间件模块，专门用于创建路由对象，进行路由结构设计

let server = new koa() //新建一个服务器对象
server.listen(3000)//绑定端口号

let router = new Router()  //新建一个路由对象，此路由对象可以用于设计一系列 get post use 形式的路由方法。

router.get('/a',async (ctx,next)=> {
    ctx.body = 'ok' //返回响应体。
    ctx.body += '200' //通过字符串拼接的形式添加响应内容到 body 响应体队列中并返回给客户端。
})

server.use(router.routes()) 
//子路由通过 routes() 方法返回自身的路由结构，并被主路由对象通过 `use()` 方法将子路由绑定到主路由身上，子路由成为主路由的下级。
```



#### ctx 对象

`环境上下文对象`，代表此路由中间件的全局环境。其中包含着请求、响应对象及其他相关属性。

此对象是一个路由中间件中最重要的对象，它表示一个路由中间件的环境上下文，用于处理响应，请求等操作。

同时它在 koa 中封装了许多 原生 Node.js 中的属性，例如 `request`、`response` 等。

##### 属性

- `ctx.request` ： 请求对象。包含客户端的请求信息，如 请求参数、路径等。
- `ctx.response` ： 响应对象。包含服务端路由的处理方法，如响应体，响应内容等。
- `ctx.body` ：响应体队列。用于返回响应体并结束当前会话。
  - 且可以通过 `ctx.body+=xxx`字符串拼接的形式将多个响应体内容添加到 body 当前路由响应体队列中返回给客户端。
  - 相当于 `res.send()`
- `ctx.method`：返回客户端的请求方法。
- `ctx.url`：返回客户端的包含请求参数的请求路径。
- `ctx.path`：返回客户端不包括请求参数的请求路径。
- `ctx.query`：返回客户端的 GET 形式的请求参数
- `ctx.ip`：返回客户端的主机 ip 地址
- `ctx.headers`：以数组形式返回客户端的请求头信息列表。
- `ctx.state`：返回指定状态码给客户端。例如 `ctx.state = 200`。
  - 注意：状态码不能随意设定，否则 `koa`将以无法识别而将状态码改为它认识的状态码数值。
- `ctx.message`：返回服务器返回给客户端的文本信息内容。

示例：

```javascript
const koa = require('koa')
const Router =  require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()

router.get('/',async ctx=> {
    ctx.state = 200

    console.log(ctx.path) // /
    console.log(ctx.query)  //{ name: '2' }
    console.log(ctx.url) // /?name=2
    console.log(ctx.headers) 
    /**
     * { host: 'localhost:3000',
    connection: 'keep-alive',
    pragma: 'no-cache',
    'cache-control': 'no-cache',
    'sec-fetch-mode': 'cors',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/77.0.3865.90 Safari/537.36',
    accept: '*\/*',
    'sec-fetch-site': 'cross-site',
    referer: 'http://localhost:3000/?name=2',
    'accept-encoding': 'gzip, deflate, br',
    'accept-language': 'zh-CN,zh;q=0.9,und;q=0.8',
    cookie: 'ada=www' }
    */
    console.log(ctx.message) //Not Found
    console.log(ctx.method) //HEAD 
    console.log(ctx.ip) //::1 == localhost
    console.log(ctx.state) // 200
 
    ctx.body = '123' //返回响应体。
})
server.use(router.routes())
```



##### 方法

###### ctx.throw(code,msg)

作用：当程序发生错误时，调用此方法返回给客户端传入的 `code`响应状态码以及 `msg` 响应信息，最终结束会话。

示例：

```javascript
let router = new Router()

server.context.id = '123' //为 ctx 对象添加属性。

router.get('/a',async (ctx,next)=> {
    console.log(ctx.id) //123
    if(ctx.id!=='1235'){
        ctx.throw(500,'Server Error') //返回错粗信息以及错误状态码给客户端
    }else {
        ctx.body = '123'
    }
})
```

###### ctx.assert(conditions,code,msg)

作用：当表达式不满足传入的 `conditions` 参数时，则抛出错误 ，并传入 `code` 状态码以及 `msg` 错误信息给客户端，并结束当前会话。

`ctx.assert(conditions,code,msg)`  === `if(!表达式){ctx.throw()}`

示例：

```javascript
let router = new Router()

server.context.id = '123' //为 ctx 对象添加属性。

router.get('/a',async (ctx,next)=> {
    ctx.assert(ctx.query.user , 400,'user is required')
 //如果客户端 GET 方式传入的 user 不存在，则抛出 400 状态码，并输出错误信息给客户端，并结束当前会话。
    ctx.assert(ctx.query.pass , 400,'pass is required')

    ctx.body = 'ok'
})
```

###### ctx.redirect(url)

作用：重定向到指定路径去。

注意：在调用此方法执行重定向之后，页面是不会做任何停留的。意味着重定向之前的 `ctx.body` 不会显示。

示例：

```javascript
router.get('/reg',async (ctx,next)=> {
    ctx.redirect('/login')     //重定向到 /login 路径去
})

router.get('/login',async (ctx,next)=> {
    ctx.body = '请先注册'  
})
```

###### ctx.attchment(filepath)

作用：下载指定 `filepath` 路径下的文件给客户端。

此方法不能单独运行，需要配合 `koa-send` 模块来完成文件下载的功能。

`koa-send` 模块：是一个静态文件服务的中间件，可用来实现文件下载功能。

下载：

```shell
npm i koa-send -D
```

引用：

```javascript
const send = require('koa-send')
```

 `koa-send` 模块获取到 `send` 对象，此对象是一个构造方法，接收两个参数 `ctx`、`path`。

- `ctx`：当前路由中间件的环境上下文对象。

- `path`：要返回给客户端下载的文件路径。

由此 `send(ctx,path)` 方法初始化后的文件，可直接传输给客户端进行下载。

同时，此 `send()` 方法会返回一个 Promise，所以需要 `await` 关键字进行接收。

示例：

```javascript
const koa = require('koa')
const Router = require('koa-router')
const send = require('koa-send')

let server = new koa()
server.listen(3000)

let router = new Router()

router.get('/upload/:filename',async (ctx,next)=> {
    let name = ctx.params.filename //获取到用户输入的文件名 【路由参数】
    console.log(name)
    let path = `upload/${name}` //组合 path 文件路径

    ctx.attachment(path) //执行文件下载操作
    await  send(ctx,path) //将文件传输给客户端

})
server.use(router.routes())
```





#### 多级路由

在一个大型 Web应用开发中，往往会有很多个路由，并且，多个路由之间可能都会有上下级关系，而这些有关系的路由就被称为主路由 、子路由。从而呈现出路由的层级关系。

> 例如：`/user` 路由代表用户访问，而用户分为多种：企业用户 `/company` 、个人用户 `/admin` ；
>
> 这两个路由按理来说是归属于 `/user` 路由来管理的，这三个路由之间就有了层级关系，而多级路由需要一种规范来进行统一管理，开发。koa 将 router 路由独立出来作为一个模块来开发的好处就体现在这里。



多级路由结构如图：

![](Node.js-media/多级路由结构.png)

基于以上路由结构，koa 框架通过将 Express 中的路由中间件分离出来，独立作为一个模块运行，可以很好的使用多级理由模式的开发，实现路由分发的效果。路由分发就是由一个主路由统一管理它下面的多个子路由。

多级路由结构的设计开发，能够很好的适应一个大型Web应用的整体数据接口开发，而不导致混淆。

通常，在开发中，将负责路由的模块作为一个独立模块在目录中 `routers`， 其下面的都是多级路由的目录文件。

路由目录结构：

>​											company.js 【企业用户模块】
>
>​						users >>>   index.js 【整合模块】
>
>​											 admin.js 【管理员用户模块】
>
>routers >>>   image >>>  ...
>
>​						...



主要通过 `use()` 主子路由关系绑定 与  `routes()` 两个方法来完成。

示例：

`/` 根路由

```javascript
const koa = require('koa')
const Router = require('koa-router')

let server = new koa()//创建服务
server.listen(3000)//绑定端口

let routerServer = new Router()//新建主路由，根路径的主路由。

routerServer.get('/',async (ctx,next)=> {//绑定路由路径处理方法
    ctx.body = '首页'
})

routerServer.use('/user',require('./routers/user')) //绑定 user 主路由到 / 根路由身上，/user

server.use(routerServer.routes()) //将 根路径 路由对象绑定到 服务器对象身上，使得服务器对象拥有路由路径的请求权限。
```



`/user` 主路由

```javascript
const Router = require('koa-router')

let userRouter = new Router()

userRouter.get('/',async (ctx,next)=> {
    ctx.body = '用户系列'
})

userRouter.use('/company',require('./company'))
 //绑定 company 子路由到 user 主路由身上。使得他们两个之间有层级关系，当用户访问 user/company 路径时，由 company 这个子路由来负责处理。
userRouter.use('/admin',require('./admin'))

module.exports = userRouter.routes() //将主路由 user 对外暴露，给服务器对象 / 根路径绑定。
```



`/company` 子路由：

```javascript
const Router = require('koa-router')

let companyRouter = new Router()//新建路由对象

companyRouter.get('/',async (ctx,next)=> {//绑定路由路径处理方法
    ctx.body = '企业用户'
})

companyRouter.get('/a',async (ctx,next)=> {//绑定路由路径处理方法
    ctx.body = '企业用户： a'
})

module.exports = companyRouter.routes() //将此子路由对外暴露
```



`/admin` 子路由：

```javascript
const Router = require('koa-router')

let adminRouter = new Router()//新建路由对象

adminRouter.get('/',async (ctx,next)=> {//绑定路由路径处理方法
    ctx.body = '管理员'
})

adminRouter.get('/a',async (ctx,next)=> {//绑定路由路径处理方法
    ctx.body = '管理员用户： a'
})

module.exports = adminRouter.routes() //将此子路由对外暴露给外部引用。
```

#### 路由参数

在请求路径时，主要有两种方式定义路径的自带参数：

- `http://xxx/xx?id=xxx` ： urlencoded 方式。通过使用 `?xx=xx&&xx=xx` 的形式将参数传递给后台。
- `http://xxx/参数` ：params 方式。将参数直接像路径一样定义，表示直接将路径参数传递给后台。
  - 这种方式的参数，在后台会作为一个形参来接收，并进行相应处理。

第二种方式就叫做路由参数，路由参数形式，通常使用在有大量链接的网站时，为每个资源都定义一个 id，将 id 作为路径访问，等同于访问此链接的资源。

>  例如 :  `http://bilibili.com/av415648` ，其中的 `av415648`  就是一个视频资源的位置。直接由路径来跳转。在后台，这是一个定义好的形参。

而在 koa 当中，定义持有路由参数的路由可通过 `/xx/:id/` 的形式来完成，并通过 `ctx.params` 属性来获取 `id` 参数。

- urlencoded 方式的路由参数，由 `ctx.query` 属性来获取。

##### ctx.params

作用：获取客户端请求的路由参数，以对象形式返回。

`/:id/` ：其中的 `id` 在路由方法当中，表示一个形参，可以用于接收与获取。表示用户点击的资源的跳转链接。

示例：

```javascript
router.get('/user/:id/',async (ctx,next)=> {
    console.log(ctx.params) //{ id: '515645' }

    let {id} = ctx.params
    ctx.body  = 'ok' + id //ok515645
})
```

#### 多个路由参数

路由参数还可以定义多个，例如：`http://xxx/参数1/参数2/参数3`。

且以上形式定义的多个参数，在用户访问时，必须全部都有值，否则会访问不到。

注意：定义的多个参数，形参名不能相同。

示例：

```javascript
const koa = require('koa')
const Router = require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()
router.get('/user/:id/',async (ctx,next)=> {
    console.log(ctx.params) //{ id: '515645' }

    let {id} = ctx.params
    ctx.body  = 'ok' + id //ok515645
})

router.get('/user/:id/:id1/:id2/',async (ctx,next)=> {
    console.log(ctx.params) //{ id: '515645', id1: 'dwa48568', id2: '456465' }

    let {id,id1,id2} = ctx.params
    ctx.body  = `ok ${id}_${id1}_${id2}` //ok 515645_dwa48568_456465
})

server.use(router.routes())
```

##### urlencoded 形式与 params 形式的区别

urlencoded 形式 ：

好处：

- 灵活：`?xx=xx&xx=xx` 的形式中，多个参数之间的顺序可以随意更改，而不会发生错误。
- 可省略：`?xx=xx&xx=xx` 的形式中，多个参数之间的参数可以省略，但需要后台做出处理。

坏处：

- 不利于 SEO【搜索引擎搜索】：由于 `?xx=xx`形式的路由，请求参数是不固定的，所以不利于 SEO 爬取。

params 形式 ：

坏处：

- 不灵活：`/xx/参数1/参数2/参数3` 的形式中，多个参数之间一定要有顺序规定，不能写反。
- 不可省略：`/xx/参数1/参数2/参数3` 的形式中，多个参数不能省略其中之一，否则会访问不到。

好处：

- 利于 SEO 【搜索引擎爬取】：由于 `/xx/参数1/参数2`形式的路由请求，参数是固定的，有利用 SEO 来爬取。

注意：两者可以混合使用：`http://xxx/参数1/参数2?xx=xx&xx=xx`



#### koa-static 模块

koa 框架本身并不天生具备有提供静态服务处理的能力，它在 基于 Express 框架的 `app.static()` 的基础上将其抽取出来作为一个单独的模块运行。

通过此单独的模块可以完成静态服务的统一处理。

下载：

```shell
npm i koa-static -D
```

引用：

```javascript
const static = require('koa-static')//返回一个处理静态服务的对象
```

##### 统一处理静态服务

获取到 `koa-static` 模块返回的静态服务对象之后，就可以结合 `server.use()` 中间件将静态服务应用开发配置绑定到当前服务应用对象身上，使得当前服务可以开放指定目录下的静态资源。

`static(url,init)`

作用：开放当前服务下指定 `url`  目录下的文件静态资源。同时可以传入指定配置 集`init` 为当前服务所开放的静态资源进行一些限制及其他。

参数列表：

- `url`：开放的指定静态资源路径。
- `init`：静态资源配置参数
  - `maxage`：规定当前服务应用开放的静态资源在客户端缓存的有效期。以 ms 毫秒为单位。
  - `index`：规定客户端访问 `/` 根路径时，返回指定页面给客户端，通常为首页。

示例：

```javascript
const koa = require('koa')
const static = require('koa-static')

let server = new koa()
server.listen(3000)

server.use(static('./static',{ //统一处理静态资源
    maxAge : 86400*1000,
    index : 'index.html'
}))
```

##### 各类型缓存配置

`koa-static` 模块可以像 `Nginx` 服务器一样向客户端使用到的不同类型的静态资源分别进行缓存配置代理。

通过路由中间件的 `router.all()` 方法来实现，中间件其实就是服务器实现各种功能的组件部分，它可以帮服务器做很多事情。

使用 `router.all()` 来区分各类型文件的缓存配置，表示为**当客户端访问此路由时下所需要的文件的缓存配置**。

基本格式：

```javascript
router.all(filetype,static(url,init))
```

由于 `router.all()` 方法是不管客户端发送任何请求都会经过此方法处理，所以 `all()` 方法都相当于是一层过滤器，可以用来检测与代理所有客户端发送过来的请求并对其进行处理。 

- `filetype`：客户端请求的文件类型。

- `static(url,init)`：单独对此类型文件的请求进行 `maxAge` 缓存的配置处理。

为每个类型的文件单独配置好缓存处理之后，最终将此中间件的配置通过`use()` 方法绑定到当前服务应用身上。

示例：

```javascript
const koa = require('koa')
const static = require('koa-static')
const Router = require('koa-router')

let server = new koa()
server.listen(3000)

let router = new Router()

router.all(/(\.jpg|\.png|\.gif)$/i,static('./static',{ ///图片文件缓存 60 小时
    maxAge : 60*86400*1000,
}))
router.all(/(\.ccc)$/i,static('./static',{//css 文件缓存 1小时
    maxAge : 1*86400*1000,
}))
router.all(/(\.html|\.htm|\.xhtml)$/i,static('./static',{//HTML 文件缓存60小时
    maxAge : 60*86400*1000,
}))
router.all('*',static('./static',{//其他文件缓存 10小时
    maxAge : 10*86400*1000,
}))

server.use(router.routes()) 
//将缓存配置绑定到当前服务应用身上。让当前服务应用拥有缓存静态资源的功能。
```



#### koa-better-body 模块

这个模块是一个功能齐全的 POST 请求数据解析模块，添加了对各种 POST 数据类型的解析组成，例如 JSON 格式解析，文件上传数据解析，表单数据解析等等功能集成在同一个模块中，而不需要单独引用其他模块。

下载：

```shell
npm i koa-better-body -D
```

引用：

```javascript
const body = require('koa-better-body')
```

`koa-better-body` 模块 `require()` 执行解析后会返回一个 `body` 对象，此对象需要通过 `server.use()` 方法绑定到 服务应用对象身上，表示将为当前服务应用添加解析 POST 数据的功能。

###### `body(init)`

作用：初始化解析 POST 数据的功能应用。 

- `init` 参数：当前POST 数据解析服务应用模块的初始化配置。
  - `uploadDir`：指定文件上传路径
  - `keepExtensions`：上传存储的文件是否需要添加扩展名。 true：为文件添加扩展名。false：不添加。

示例：

```javascript
const body = require('koa-better-body')

server.use(body({
    uploadDir : './upload', //指定文件上传路径
    keepExtensions: true //规定上传的文件是否添加扩展名
}))
```

为当前服务应用配置好 POST 数据解析的功能之后，`koa-better-body` 模块会在 每个中间件的`ctx.request` 请求对象身上，添加几个主要属性用于表示 POST 数据请求的获取以及解析功能，其中 `fields` 是最常用的。



###### ctx.request.files

作用：以数组形式返回客户端上传的文件信息。包含文件名，来源，上传路径等等。

示例：

```javascript
const koa = require('koa')
const body = require('koa-better-body')
const Router = require('koa-router')

let server = new koa()
server.listen(3000)

server.use(body({
    uploadDir : './upload', //指定文件上传路径
    keepExtensions: true //规定上传的文件是否添加扩展名
}))

let router = new Router()

router.post('/upload',async (ctx,next)=> {
    console.log(ctx.request.files) //POST 文件数据
    ctx.body = 'ok'
    /*
    [ File {
    domain: null,
    _events: {},
    _eventsCount: 0,
    _maxListeners: undefined,
    size: 29938,
    path: 'upload\\upload_61ccde7652e16dab29299da4104a121b.jpg',
    name: '女神5.jpg',
    type: 'image/jpeg',
    hash: null,
    lastModifiedDate: 2019-09-20T04:38:47.581Z,
    _writeStream: [Object] ]
    */
})

server.use(router.routes())
```



###### ctx.request.fields

作用：以对象形式返回POST 请求包含的 POST 普通数据、POST 文件上传数据列表。

- POST 普通数据参数以 `{key:value}`键值对形式存在。
- POST 文件数据参数以数组形式存在。其中数组封装的是 `File` 对象封装的上传的文件信息。

注意：此模块会自动将客户端上传的文件自动保存到指定的 `uploadDir` 目录中，且在解析 POST 文件数据时，并不需要我们手动解析。

示例：

```javascript
const koa = require('koa')
const body = require('koa-better-body')
const Router = require('koa-router')

let server = new koa()
server.listen(3000)

server.use(body({
    uploadDir : './upload', //指定文件上传路径
    keepExtensions: true //规定上传的文件是否添加扩展名
}))

let router = new Router()

router.post('/upload',async (ctx,next)=> {
    console.log(ctx.request.fields)
    /*
    { username: 'admin',
        files:
        [ File {
                domain: null, //上传的来源域名
                _events: {},
                _eventsCount: 0,
                _maxListeners: undefined,
                size: 17236,    //文件大小
                path: 'upload\\upload_261bc4f10710410053dbdade2f62dd49.jpg', //上传路径
                name: '女神3.jpg', //文件名
                type: 'image/jpeg', //文件类型
                hash: null, 
                lastModifiedDate: 2019-09-20T04:33:27.993Z, //上次修改时间
                _writeStream: [Object] //输入流对象
            }  
        ] 
    }
    */
    ctx.body = 'ok'
})

server.use(router.routes())
```

#### Cookie 操作

koa 框架本身是自带 cookies 操作的，所以并不需要引入其他第三方模块。

koa框架将 cookies 的操作都放置在 `ctx` 对象身上。

##### ctx.cookies

作用： koa 框架中用来 cookie 的对象。在 koa 中任何针对于 Cookie  的设置，获取都是基于此对象来完成的。

###### ctx.cookies.set(key,value,init)

作用：设定一对配置好的 cookie 数据并返回给客户端。

参数列表：

- `key` ： cookie 的键。
- `value`： cookie 的值。
- `init`：返回的 cookie 数据的配置项。
  - `domain` ：**设置保存此 cookie 的主域名**。也就是此 cookie 从哪发出。归属于哪个主域名站点。
    - **cookie 本身是不能从一个域名到另一个域名进行跨域请求访问的。**
    - 但是网站分为主域名与子域名两种。
      - 例如 www.baidu.com 【主域名】 >  baidu.com.cn【子域名】
    - **子域名可以访问主域名，而主域名不能访问子域名。**
    - 一般情况下，所有关键的 cookie 数据都是保存于 主域名的，这样能保证所有子域名都能够进行 cookie 访问，否则因为主域名不能访问 子域名的限制而导致 cookie 无法发出。
  - `path`：**设置此 cookie 保存的在某个主域名下的具体路径。**通常设置为 `'/'` 。表示保存在根路径。
    - path 属性与 domain 属性相反，规定 cookie 不能向下访问。
    - 也就是说，某个保存了 cookie 数据的路径只能访问上一层路径，不能访问下一层路径。
  - `maxAge`：**设置 此 cookie 存在的最大生命周期**。当本地时间过了此规定的生命周期后，此 cookie 会自动销毁。【以毫秒为单位】。

示例：

```javascript
const koa = require('koa')

let server = new koa()
server.listen(3000)

server.use(async (ctx,next)=> {
    ctx.cookies.set('usesr','blue',{
        path : '/',
        domain : 'localhost',
        maxAge : 1*86400*1000
    })

    ctx.body = 'ok'
})
```

###### cookie 签名

如果要想为 cookie 配置签名机制，防止 cookie 被恶意篡改，需要为 `server` 服务应用对象添加一个 `keys` 属性，且 `keys` 属性的值就是签名值。

**server.keys** 属性：为 `ctx.cookie.set()`  方法返回的 cookie 数据配置循环签名值，以数组形式设定。

设置好签名值之后，同时需要额外添加一些签名配置项。如：

- `httpOnly`：规定此 cookie 只能由后台来操作，前台浏览器无法显示。主要用于保存关键性的 cookie 数据。例如：`已签名`的 cookie 。取值 ： true/ false。
- `secure`：设置安全性 cookie 。表示只有当通信协议为 `https` 时，此cookike 才能使用。取值 : true / false 
  - 这是由于  `https` 安全性协议 出现， 为配合此协议 cookie 也出现了此配置。
- `signed` ： 规定此 cookie 是否需要`签名` ，取值 true 【签名】 / false 【不签名】。

**注意：koa 默认 cookie 不可被前端获取，所有要单独设置 `httponly` 属性为 false，表示为可被前端 JS 获取。**

示例：

```javascript
const koa = require('koa')

let server = new koa()
server.listen(3000)
server.keys = [ //添加密钥
    'ghauighauhghau',
    'isgiowshgosrh',
    'isjioghroihsrioh'
]

server.use(async (ctx,next)=> {
    ctx.cookies.set('usesr','blue',{
        signed : true, //签名
        path : '/',
        domain : 'localhost',
        maxAge : 1*86400*1000
    })

    ctx.body = 'ok'
})
```



###### ctx.cookies.get(key,init)

作用：通过指定 `key` 键获取客户端请求中对应的 cookie 值。

示例：

```javascript
server.use(async (ctx,next)=> {
    ctx.cookies.set('user','blue',{
        path : '/',
        domain : 'localhost',
        maxAge : 1*86400*1000
    })
    
    console.log(ctx.cookies.get('user')) //blue
    ctx.body = 'ok'
})
```

此方法可以获取客户端中所有的 cookie 数据，包括已签名的 cookie 。

但它是不会做任何匹配的，也就是说不管是什么 cookie 它都会获取，从不检测签名 cookie  的匹配。

如果想要进行 cookie 签名匹配，根据匹配结果再获取已签名的 cookie ，需要在第三个参数添加 `signed` 属性，表示在获取签名 cookie 时，检测签名 cookie 的值是否匹配，如果匹配则返回 cookie 值，否则返回 undefined。

示例：

```javascript
const koa = require('koa')

let server = new koa()
server.listen(3000)
server.keys = [ //添加密钥
    'ghauighauhghau',
    'isgiowshgosrh',
    'isjioghroihsrioh'
]

server.use(async (ctx,next)=> {
    ctx.cookies.set('usesr','blue',{
        signed : true, //签名
        path : '/',
        domain : 'localhost',
        maxAge : 1*86400*1000
    })
    console.log(ctx.cookies.get('usesr',{signed: true})) //blue
    //{signed: true} 在获取 cookie 数据时，对 cookie 进行签名匹配检测。
    ctx.body = 'ok'
})
```

#### Session 操作

koa 框架中，并不自带 Session，需要引入 `koa-session` 第三方模块来完成。

##### `koa-session` 模块

此模块的作用是让服务应用具备有发送 Session-ID 操作的功能。

同时，此模块规定当前服务应用发送的 cookie 必须具有签名值。所以，**`server.keys` 属性必须设定。**

下载：

```shell
npm i koa-session -D
```

引入：

```javascript
const session = require('koa-session')
```

`koa-session` 解析出来的 `session` 对象，需要通过 `server.use()` 方法将其绑定到 `servser` 服务应用中，使其具有 Session 操作的功能。同时给定相应参数项，让 Session  操作的功能更加丰富。

###### session(init,server)

作用：初始化 Session 操作的配置项，并绑定到 server 服务应用身上。

参数列表：

- `init`：session 数据的配置项
  - `maxAge`: Session-ID 的生命周期。
  - `renew`：当 Session-ID 的 `maxAge`有效期到了之后，规定是否自动续期。true：自动续期，false：不自动续期。
  - `key`：修改 koa 返回给客户端的 Session-ID 的 key 值表示。默认为 `koa:sess`。
- `server`：传入当前服务应用对象，以取得 `server.keys` 属性中定义的 cookie 签名值到 session 对象中。

示例：

```javascript
const session = require('koa-session')

server.keys = [
    'ahugiahgui',
    'aghj9eahgui',
    'hjasiohs'
]

server.use(session({
    maxAge : 20*86400*1000,//有效期
    renew : true //自动续期 Session-ID 的有效期。
}),server)//取得 keys 属性中设定的 cookie 签名值列表。
```

将 `session` 对象绑定到 `server` 服务应用对象身上之后，会在 `ctx` 对象身上添加一个 `session` 属性，用以操作 Session。

###### ctx.session

作用：这是一个存储 Session 的对象，用以增删改查客户端发送过来的 Session 列表。

- 增：ctx.session.xxx = xxx

- 改：ctx.session.xxx = xxx

- 删：想要删除Session，只需要删除对应服务器发送给客户端的**Cookie钥匙**即可。

  - 例如：

  - ```javascript
    ctx.cookies.set('koa:sess.sig', {
                signed: false,
                maxAge: 0
            })
    ```

  - 

- 查：ctx.session.xxx

示例：

```javascript
const koa = require('koa')
const session = require('koa-session')

let server = new koa()
server.listen(3000)

server.keys = [
    'sgjaioghaoi',
    'sdghioawhgo',
    'shjioshsfihjoshj'
]
server.use(session({
    maxAge : 20*86400*1000,
    signed: true,
    renew : true
},server))

server.use(async (ctx,next)=> {
    if (ctx.path === '/favicon.ico') return;

    if(!ctx.session['view']){
        ctx.session['view'] = 1 //如果客户端携带的 Session-ID 中没有 view 属性对应的值，代表第一次访问。【也可能是擅自篡改 Session-ID导致不匹配】
    }

    ctx.session['view']++ //每访问一次 ++ 一次

    ctx.body = `欢迎您第 ${ctx.session['view']}次到访本站`
})
```

koa 返回给客户端的 Session-ID 数据，分别为：

- `koa:sess`：Session-ID 值。
- `koa:sess.sig` :  阻止其他用户恶意篡改 Session-ID

#### 全局统一处理错误

由于 Promise 是使用 `try/catch` 语法来检测错误，而在日常开发中，有很多地方都需要 `try/catch`检测错误，为了统一管理错误的检索，并节省代码书写，可以使用`server.use()` 来统一管理 `try/catch` 语句。

>  表示为：每次客户端请求时，都会经过`server.use()` 过滤，在 `server.use()` 方法内部书写`try/catch`。同时，利用 `next()` 方法等同于下一个路由中间件的特性来指向下一个路有中间件的处理，那么每个经过 `server.use()` 中间件的客户端请求都会进行一次 `try/catch` 的处理，除非其他中间件自定义了 `try/catch`语法，否则都会由 `server.use()` 来统一管理错误。

示例：

```javascript
const koa = require('koa')
let server = new koa()
server.listen(3000)

server.context.db = require('./libs/database') 

server.use(async (ctx,next)=> {
    try {
        await next() //抛给下一个路由处理，并统一管理下一个路由的错误处理。  next() == 下一个路由。
    } catch (error) {
        ctx.throw(500,error)
    }
})

//将 db 【mysql 数据库连接对象】添加到 ctx 实例对象属性身上，使得 db 数据库操作变成局部操作。而不是引用全局成员。
server.use(async (ctx,next)=> {
    let data = await ctx.db.query('SELECT  * FROM users')
    ctx.body = data
})
```

原理如图：

![](Node.js-media/全局统一处理错误.png)



#### koa-ejs 模板引擎模块

在 koa 中使用 `ejs` 模板引擎来渲染页面数据，需要使用到 `koa-ejs` 第三方模块来完成。

此模块是 koa 框架中专门用于支持 `ejs` 模板引擎后台渲染的第三方模块，它提供了一些常用的 API 来实现服务端渲染的操作。

下载：

```shell
npm i koa-ejs -D
```

引用 ：

```javascript
const ejs = require('koa-ejs')
```

由 `require('koa-ejs')` 解析出来的 `ejs` 对象，需要与 `server` 对象一起绑定，从而让服务应用有后台渲染的功能，

###### `ejs(server,init)`

与其他中间件模块不同的是，`ejs` 不是被动地被`server` 服务对象绑定，而是 `ejs` 自己去主动绑定到 `server` 对象身上。所以 `ejs()`方法传入的是 `server` 对象。

参数列表：

- `server`：服务应用对象。
- `init`：配置 `ejs` 在渲染模板引擎时的一些配置项。
  - `root`：要渲染的模板引擎文件的主目录路径位置。通常以绝对路径为主。
  - `layout`：模板引擎文件所在的子目录位置，通常为 false，表示没有子目录。
    - 如果不为false，则需要给定字符串路径。
    - 表示在当前 `root` 属性表示为文件主目录下再创建一个子目录来保存模板引擎文件。
  - `viewExt`：模板引擎文件的后缀名。通常为`ejs`。
  - `cache`：规定服务器是否缓存模板引擎文件。false：不缓存，true：缓存。
  - `debug`：规定在模板文件渲染完毕之后是否输出渲染结果。通常为 false 不输出。

示例：

```javascript
const koa = require('koa')
const ejs = require('koa-ejs')
const path = require('path')

let server = new koa()
server.listen(3000)

ejs(server,{
    root : path.resolve(__dirname,'template'),//当前文件路径相对于 template 文件的绝对路径。
    layout: false,//不为模板页面文件添加子目录
    viewExt : 'ejs',//模板页面文件的后缀名
    cache: false, //不缓存模板页面文件
    debug : false //不输出渲染结果、
})
```

为当前服务应用对象 `server`，配置好 `ejs` 模板引擎之后，当前服务应用就可以使用 `ejs` 模板引擎来渲染数据了。

###### ejs.render(filepath,data)

`ejs` 模板引擎提供了一个 API ，用来在后台进行渲染页面数据。

作用：传入要渲染的模板页面路径 `filepath`，以及此模板页面所需的数据 `data`。

注意：由于渲染页面是异步操作，所以需要加上 `await` 关键字来规范。

示例：

index.ejs

```ejs
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>

<body>

    <form action="http://localhost:3000" method="post">
        用户名: <input type="text" name="user" value="<%= user.name%>">
        密码 : <input type="password" name="pwd" value='<%= user.password%>'>
        <input type="submit" value="提交">
    </form>

    <ul>
        <% for(let i=0;i<list.length;i++){%>
            <li><%= list[i]%></li>
        <% }%>
    </ul>

</body>

</html>
```

server.js

```javascript
const koa = require('koa')
const ejs = require('koa-ejs')
const path = require('path')

let server = new koa()
server.listen(3000)

ejs(server,{
    root : path.resolve(__dirname,'template'),//当前文件路径相对于 template 文件的绝对路径。
    layout: false,//不为模板页面文件添加子目录
    viewExt : 'ejs',//模板页面文件的后缀名
    cache: false, //不缓存模板页面文件
    debug : false //不输出渲染结果、
})

server.use(async (ctx,next)=> {
    await ctx.render('index',{//渲染数据到 index.ejs 页面文件中。
        user: {
            name : '黄开军',
            password : 123456
        },
        list : [
            1,2,3,4,6,7
        ]
        
    })
})
```



## Node.js - Mongoose

### 简介

Mongoose 是一个可以让我们使用 Node.js 语言来操作数据库的模块。

Mongoose 基于 Node 内部库 `mongodb` 的基础上进行了封装，使得其操作更简化、流畅，并提供了更多的功能。

Mongoose 是一个对象文档模型（ODM）库，即指将MongoDB 数据库中的一个个文档数据映射成 JavaScript 的一个个对象来操作，通过面向对象的形式来操作数据库。

Mongoose  官网：https://mongoosejs.com/

#### 说明

由于 Node.js  与 MongoDB 都是基于 JavaScript 编程语言实现的后台与数据库工具，所以使用Node.js 来操作 MongoDB 数据库会有很好的语法支持。

在Node.js 中操作 MongoDB 数据库主要有以下方式：

- 使用官方原生提供的工具协议，它就叫 MongoDB：

MongoDB[Node.js]：

Node.js的官方MongoDB驱动程序

官网：https://www.npmjs.com/package/mongodb

不过由于这个原生提供的协议比较麻烦，所以一般项目开发都不用。

#### Mongoose 的好处

- 可以为文档事先创建一个模式结构（Schema）
- 该 Schema 模式结构规定了文档存储的方式以及数据类型，在插入时，可以对模型/集合中的对象/文档进行验证。
- 数据可以通过类型转换转换为对象
- 可以使用中间件来应用业务逻辑挂钩
- 比 Node 原生的 MongoDB 驱动更容易

#### 内置对象

Mongoose 模块本身内部提供了几种新的对象，分别用来映射数据库中的某些类型。

##### Schema

模式对象。Schema 对象定义约束了数据库中文档的存储结构，可以提供进一步验证。

##### Model

模型对象。作为集合中的所有文档表示，相当于 MongoDB 数据库中的集合 collection。

##### Document

文档对象。表示集合中的某个具体文档，相当于 MongoDB 中集合的某个具体文档。

> 创建的顺序：Schema [定义模式，约束集合] > Model [通过集合来创建文档] > Document

### 下载、安装

下载、安装：

```shell
$ npm install mongose --save
```

下载好之后，可以使用模块化编程来引用。

```javascript
var mongose = require('mongoose')
```

### 开始使用

#### 连接数据库

##### mongoose.connect()

###### 语法

使用 导出的`mongose` 对象通过调用 `connect` 方法来连接数据库，有以下两种语法：

方式一：

> 不使用登录验证

```mysql
mongoose.connect('mongodb://<ip地址>:<端口号>/<数据库>',{ useNewUrlParser : true,useUnifiedTopology : true});
```

> mongose.connect('mongodb://localhost:27017/test', { useNewUrlParser : true,useUnifiedTopology : true })

方式二：

> 使用登录验证

```mysql
mongoose.connect('mongodb://<用户名>:<密码>@<ip地址>:<端口号>/<数据库>?authSource=admin',{ useNewUrlParser : true,useUnifiedTopology : true})
```

> mongoose.connect('mongodb://root:123456@localhost/case?authSource=admin',{useNewUrlParser : true, useUnifiedTopology : true});

###### 参数

- `localhost` ：本地。
- `test`：默认连接的数据库是 `test` 数据库。
  - 即使数据库不存在也可以连接，只要给它插入文档，即可直接创建。
- `27017`：MongoDB 数据库服务默认端口号，可省略。
- `{ useNewUrlParser: true }` ：表示使用最新的 URL 解析器来解析数据库的连接。
- `{ useUnifiedTopology : true }` ：表示使用新的监听引擎来构造数据库连接。

###### 问题解决

如果 `mongoose.connect()` 连接时报错 `Authentication failed` ，则在 `<数据库>` 参数后加个 参数 `?authSource=admin`。

```mysql
mongodb://order:123456@localhost:27017/OrderSystem?authSource=admin
```

- `?authSource=admin` ：表示该用户的权限来源，即该用户所属的数据库 

#### Promise 赋值传递

```javascript
mongose.Pormise = global.Promise
```

作用：将当前全局的 `Promise `对象传递给 `mongose `对象，使得 `mongose `对象可以采用**链式调用异步的形式进行数据库操作**。其实这句代码是默认的，即使不写，`mongose` 也会隐式的加上这一句。

#### 断开连接

##### mongoose.disconnect()

```mysql
mongoose.disconnect();
```

作用：主动断开 与 MongoDB 数据库的连接。

#### 事件监听

在 mongoose 对象中，有一个属性为 `connection` ，该对象表示的是数据库连接。

通过监听该对象的状态，可以监听MongoDB 的连接与断开，并在此过程中执行回调函数作出相应处理。

##### 连接出错事件

```javascript
mongoose.connection.on('error',function (err){});
```

作用：当 MongoDB 数据库连接**出错**后触发该事件，并执行回调函数，传入 `error` 错误对象。

##### 连接成功事件 

```mysql
mongoose.connection.once('open',function (){});
```

作用：当 MongoDB 数据库连接成功后触发该事件，并执行回调函数。

##### 连接断开事件

```mysql
mongoose.connection.once('close',function (){});
```

作用：当 MongoDB 数据库连接**断开**后触发该事件，并执行回调函数。

#### 开启索引

默认情况下，mongoose 不允许用户使用某些功能，例如 建立索引。需要通过 `mongoose.set()` 方法来自定义配置想要的功能。

##### mongoose.set()

语法：

```javascript
var mongoose = require('mongoose');
mongoose.set(func,bool);
```

作用：传入指定参数配置，以允许/禁用数据库中的某些功能。

参数：

- `func` ： 要开启的功能，由 Mongoose 自己内部设立常量。
- ` bool` ：是否允许/禁用。取值 true / false。

###### 示例

> 允许使用索引：

```mysql
mongoose.set('useCreateIndex',true);
```

#### 小示例

```javascript
var mongoose = require('mongoose');

// 创建连接
mongoose.connect('mongodb://localhost/case',{ useNewUrlParser : true });

// 事件监听
mongoose.connection.on('error',function (err){
	console.log('连接错误：', err);
});

mongoose.connection.once('open',function (){
    console.log('数据库连接成功....');
});

mongoose.connection.once('close',function (){
    console.log('数据库连接断开...');
});

// 断开数据库连接
mongoose.disconnect();
```

### Schema 设计集合结构

​	`mongoose` 为了增强数据的完整性，集合的存储结构清晰，内部不能有脏数据，通过使用 `Schema` 模型对象来专门定义集合的数据存储结构、类型限制、以及约束等功能，从而为集合专门设计结构。

​	**每个 Schema 模型都映射到MongoDB集合，并定义该集合中文档的形状。**

​	通过 new 的形式创建 `Schema` 模型对象并传入设计好的数据存储结构，并最终将设计好的结构传入给要新建的集合对象，这个`Schema`  对象设计的结构是可以为多个集合使用的。 

#### 语法

Schema 初始化有以下两种语法，前者有约束，后者没约束。

```javascript
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
```

方式一：

```javascript
new Schema({
	<字段名> : {
		type : <字段值类型>,
		<约束> : <约束值>
	}
});
```

方式二：

```javascript
new Schema({
	<字段名> : <字段值类型>
});
```

#### 预定义关键字

##### 约束

在MongoDB 数据库中，约束分为非空约束、唯一约束、检查约束、默认约束这几个，使用如下关键字来表示这些约束。

- **`required` ： 非空约束，取值 true / false。**

- **`default ` : 默认约束。**

- **`enum`：检查约束。取值为 `[a,b,c....]`。**
- **`unique`：唯一约束。取值 true / false**。

##### 值修饰

在 mongoose 中，可以通过一些属性对插入后的值进行一定的调整，这样即使用户插入的数据内容有点偏差，也会及时改正。

- **`trim` ：去除两边的空格。取值 true / false 。**
- **`lowercase` ：转换为小写字符。取值 true / false。**
- **`uppercase` ：转换为大写字符。 取值 true / false。**

- **`max`：规定 int 字段的值最大为 m。**

- **`min` ：规定 int 字段的值最小为 n。**

- **`maxlength`：规定字段值的最大长度为 x。**

- **`minlength`：规定字段值的最小长度为 y。**

- **`match` ：传入一个 RegExp 正则表达式，用于检测传入值是否符合条件**。

  - > match : /^s(*)$/

##### 类型修饰

- **`index` ：是否为索引。取值 true / false。**

##### 存取定义

- `set(val)` 
- `get(val)`

##### 自定义验证

- **`validate` ： 该修饰符的值是一个函数，函数内部是用于自定义该字段的类型约束的内容**。

  - > validate : function (value){...}

  - value : 该字段的插入值

```javascript
var mongoose = require('mongoose')
const  Schema = mongoose.Schema
//获取Schema 模型、架构对象。通过 mongoose 获取专门用于设计数据结构的 Schema 对象为所有集合共享

//为用户集合创建对应的数据存储结构以及数据约束
var userSchema = new Schema({
    //姓名 ：String类型，非空约束
    name : {
        type : String,
        required : true
    },
    //密码 ： Number 类型，非空约束
    password : {
        type : Number,
        required : true
    },
    //性别 ： String 类型，检查约束只能为 男 、 女，默认为 男
    sex : {
        type : String,
        enum : ['男','女']
        default : '男'
    },
    //地址：Array 类型，共有现居地址，户籍所在地址 两个分别使用String类型存储
    address : {
        type : [
        	{ type : String },
    		{ type : String }
        ]
    },
    //生日：Date 类型，默认为 现在的时间。
    birthday : {
        type : Date,
        default : Date.now
    }
})
```

以上结构就是专门为 用户方面信息存储的 集合设计的数据存储结构与约束，设计好集合结构之后，便使用 `mongoose.model()` 方法将 `userSchema`数据存储结构匹配到合适的集合。

### Model 创建集合模型

`mongose`对象通过调用 `model` 方法来创建某个集合数组，并映射集合数组中的文档对象【键值对】的存储结构。

#### mongoose.model()

##### 语法

```javascript
mongoose.model(modelName,modelSchema);
```

- `modelName` ：**集合名**。会在数据库中建立相同名称的集合。
  - mongoose 会在内部将传入的集合名词中的大写字母转换为小写字母，并加上复数形式，例如 User -> users。
- `modelSchema`：**集合映射的 Schema 模式**，即存储结构。

最终会返回一个文档模型实例，用于当做构造器，操作存入该集合【构造器】内部的文档数据。

作用：该方法会在 MongoDB 数据库中映射一个 名称为 `modelName` 的集合，并设计该集合的存储结构为 `modelSchema`。

##### 示例

```javascript
var Schema = mongoose.Schema;
var catSchema = new Schema({
    name : {
        type : String,
        required : true
    },
    age : {
        type : Number,
        required : true
    },
    color : {
        type : String,
        enum : ['黑色','白色']
    }
});

const Cat = mongoose.model('cat',catSchema);
```

最终该示例会在数据库中创建一个名为 `cats` 的集合，并建立好相应的字段结构。

#### 创建文档

在 mongoose 中，使用指定的 `Schema` 架构创建好的 `Model` 集合会被视为一个可重用的模型，该模型可通过**面向对象 new 的形式创建多个集合实例对象**，并传入相应的字段数据。

相当于**以一个集合模型为模板创建多个文档实例数据**，这些集合实例对象就是存储到数据库中集合数组的一个个文档数据对象。

假设有一个已经设定好的 Model 模型 `Animal 动物`，它可以被视为一个抽象类，通过 `new Animal()` 可为其创建多个具体的应用类。例如 `Tiger 老虎`、`lion 狮子`等。

##### 示例 

初始化 mongoose 连接配置：

```javascript
var mongoose = require('mongoose');

//创建连接
mongoose.connect('mongodb://root:123456@localhost:27017/case', { useNewUrlParser: true, useUnifiedTopology: true });

// 允许该数据库建立字段索引
mongoose.set('useCreateIndex',true);

// 事件监听
mongoose.connection.on('error',(error)=>{
    if(error){
        console.log('连接出错');
    }
});

mongoose.connection.once('open',()=>{
    console.log('连接成功');
});

mongoose.connection.once('close',()=>{
    console.log('连接断开');
});
```

建立 Schema 存储架构：

```javascript
/**
 * 设计一个模型 Animal ，该模型具有以下字段及类型约束 Schema：
 *  id : Number, -- 文档编号
 *  name : String, -- 名称
 *  age : Number, -- 年龄
 *  bodySize : Number, -- 大小
 *  weight : Number, -- 体重
 *  species : String -- 种类
 */

 var Schema = mongoose.Schema;

// 定义 AnimalSchema 存储结构
 var AnimalSchema = new Schema({
     id : {
        type : Number,
        required : true, // 必填字段
        unique : true, // id 为唯一值
        default : 001, // 默认 id 编号初始值为 001
        index : true // 设置为索引
     },
     name : {
         type : String,
         required : true,
         trim : true
     },
     age : {
         type : Number,
         required : true,
         min : 0, // 年龄最小为 0 岁
         max : 100, // 年龄最大为 100 岁
         default : 1
     },
     bodySize : {
         type : Number,
         required : false,
         min : 1
     },
     weight : {
         type : Number,
         required : false
     },
     species : {
         type : String,
         required : true,
         enum : ['哺乳动物','卵生动物','两栖动物','其他动物'] // 可取值必须为这几个之一，否则插入错误
     }
 });
```

创建若干集合文档实例，并插入数据：

```javascript
/**
 *  映射架构到指定集合中，命名数据库集合名为 Animals，并将其存储结构映射为 AnimalSchema
 */
var AnimalModel = mongoose.model('Animal',AnimalSchema);

/**
 * 创建若干集合实例，并最终插入到数据库 Animals 集合中
 * */

var Triger = new AnimalModel({
    id : 001,
    name : '老虎',
    age : 5,
    bodySize : 3.5,
    weight : 300,
    species : '哺乳动物'
});

var Lion = new AnimalModel({
    id : 002,
    name : '狮子',
    age : 3,
    bodySize : 3.0,
    weight : 270,
    species : '哺乳动物'
});

var Crocodile = new AnimalModel({
    id : 003,
    name : '鳄鱼',
    age : 9,
    bodySize : 3.0,
    weight : 570,
    species : '两栖动物'
});

Triger.save().then((err)=>{
    console.log(err);
});

Lion.save().then((err)=>{
    console.log(err);
});

Crocodile.save().then((err)=>{
    console.log(err);
});
```



### Document 文档操作

在 mongoose 中，通过使用 `Model`  集合模型来操作文档，最终生成到数据库中。

**Document 对象是 Model 的实例。**

#### 插入文档

在 mongoose 中插入文档主要是通过 `create() `  和 `save()` 这两种方法。

##### model.create()

作用：该方法由 **Model 静态调用**。用于创建一个/多个文档实例，并将其插入到对应的 Model 模型集合中。

语法：

```javascript
model.create(<docs>,<callback>);
```

参数：

- `doc` ：实体文档数据
- `callback`：回调事件，当插入过程中出现错误触发该事件。

示例：

```mysql
var Cat = mongoose.model('car',catSchema);

//往 Cat 集合中插入文档数据
Cat.create([{
    name : '汤姆猫',
    age : 15,
    color : '橘色'
}],function (err,ret){
    if(!err) {
		console.log('插入成功');
    }
    #ret : 存入的文档数据
});
```

##### new model().save() 

作用：该方法由**Model 创建出的文档实例对象**调用，用于将文档实例中存储的数据存入到 MongoDB 数据库对应的集合中。

语法：

```javascript
new model(<doc>).save(<callback>);
```

参数：

- `doc` ：要插入的文档数据。

- `callback` 回调函数。该回调接收 `err` 、`ret` 两个形参：
  - `err` ： 当操作数据**失败**后，回调**接收到 err 错误对象**，并返回给调用者 [model ] 处理
  - `ret`：当操作数据**成功**后，回调**接收到存入的真实对象数据**，并返回给调用者 [model ] 处理

此外，此方法会返回一个 `Promise `对象，表示可以使用 `then()` 方法**链式调用**的形式来进行多次存储的异步操作。

> ES6 之后，`mongoose` 自动支持了`Promise` 的链式调用以及箭头函数语法，可简写成以下写法：

```javascript
var admin = new UserModel({...});
admin.save().then(()=> {
    console.log('success') // resolve ：如果存入成功则输出 success
})
```

示例：

```javascript
var User = mongoose.model('User', userSchema)

var admin = new User({
    name: 'jack',
    age: 19
}) //创建文档实例的同时，返回一个Promise对象

//存储数据的链式调用
//admin : Promise 对象 & MongoDB文档实例对象
admin.save()
    //success : { _id: 5d5e7e847be52142d4016519, name: 'jack', age: 19, __v: 0 } 存入的文档实例对象
    .then((success) => {
        //再次进行一次数据库的文档数据存储操作。
        return new User({
            name: 'Alan',
            age: 29
        }).save()

    }, (err) => { throw new Error('操作失败')  })
    .then((success) => {
        //再次进行一次数据库的文档数据存储操作。并返回 Promise 对象，以便再次进行 then() 链式调用。
        return new User({
            name: 'Alan',
            age: 29
        }).save() 

    }, (err) => { throw new Error('操作失败') })
```

##### 两者使用区别

- create() 

由 Model **类本身静态调用**，相当于是 Model  使用一个方法来构造一个文档数据出来。

```javascript
AnimalModel.create({...})
```

- save()

由 Model **实例动态调用**，集合的实例就是一个个文档，之后的一切操作以这个 Document 实例为主。

```mysql
new AnimalModel({...}).save();
```

最终两者的作用一致，只不过一个作为集合本身创建，一个作为文档实例创建。。



#### 查询数据

##### Model.find()

语法：

```mysql
Model.find(<conditions>,[projection],[options],[callback]);
```

作用：查找所有符合条件的文档数据，以数组形式返回。

###### 参数

- **`conditions`** ： **查询条件**， `{ k : v }` 形式。
- **`projection`** ：**投影**。选择某个字段是否隐藏/输出。
  - 方式一 ： **`{ k : 0 / 1 }`**。
    - **0 ：隐藏，1 ：输出**。
  - 方式二 ： **`"j  -k"`**。
    -  **j : 要输出的字段， `-k` ：要隐藏的字段**
    - `_id` 字段默认会输出，需要使用 `-_id` 来隐藏。
- `options` ： 查询选项，**可以用来过滤查询结果**。例如 `skip` 、`limit` 等。
- `callback(err,ret)`：回调函数。将查找到的数据以数组形式返回
  - `err`：如果查找**出错**则输出 err 错误对象。
  - `ret` ：如果查找**成功**则以**数组形式返回**查找到的所有文档数据列表

###### 示例

> 查询全部：

```javascript
AnimalModel.find({},function (err,ret){
    if(!err){
        console.log(ret);
    }
});
```

> 普通条件查询：

```javascript
AnimalModel.find({species : '哺乳动物'},(err,ret)=> {
    if(!err){
        console.log(ret);
    }
});
```

> 投影查询：（只输出 name age 字段，隐藏 _id 字段）

- 方式一：

```javascript
AnimalModel.find({species : '哺乳动物'},'name age -_id',null,(err,ret)=> {
    if(!err){
        console.log(ret);
    }
});
# [ { age: 5, name: '老虎' }, { age: 3, name: '狮子' } ]
```

- 方式二：

```javascript
AnimalModel.find({ species: '哺乳动物' }, { name: 1, age: 1, _id: 0 }, (err, ret) => {
    if (!err) {
        console.log(ret);
    }
});
# [ { age: 5, name: '老虎' }, { age: 3, name: '狮子' } ]
```

> 过滤查询：（跳过 1 条，只取一条）

```mysql
AnimalModel.find({ species: '哺乳动物' }, "name age -_id", { skip: 1, limit: 1 }, (err, ret) => {
    if(!err){
        console.log(ret);
    }
});
# [ { age: 3, name: '狮子' } ]
```

##### Model.findOne()

语法：

```javascript
Model.findOne(<conditions>,[projection],[options],[callback]);
```

作用：查询符合条件的第一个文档数据并返回。

> 参数与 `find()` 同上

示例：

```javascript
AnimalModel.findOne({ species: '哺乳动物' }, (err, ret) => {
    if (!err) {
        console.log(ret);
    }
});
```

##### Model.findById()

语法：

```javascript
Model.findById(<Id>,[projection],[options],[callback]);
```

作用：查找与指定 `Id` 匹配的文档。

> 剩下参数与 `find()` 同上

示例：

```javascript
AnimalModel.findById('5ff717a2518a1d3bcc3cffd9', (err, ret) => {
    if (!err) console.log(ret);
});
```

##### Promise 链式查找

由于 ES6之后，`mongoose` 模块全面支持了异步编程中的 Promise 对象，所以，在涉及到所有的文档实例的API调用时，方法都会返回一个 Promise 对象，可以进行 `then()` 方法的链式调用继续并行执行某些异步任务【所有的数据库操作都异步的】。使得代码结构更简洁。

示例：

```javascript
//查找数据的链式调用
User.find({ name: 'mongodb' },(err,data)=> {
    if(data){ 
        console.log(data) //输出查找到的数据，后面不再进行链式调用
        
    }else { //如果没有查找到，代表没有 name : mongodb 的文档实例
        //则创建 name : mongodb 的文档实例存入到 User 集合中。
 //并返回一个容器其中包含 new User()的 文档实例可以操作 find，findOne等API，同时包含 Promise 对象， 
        //可以便于 后面的 then() 链式调用，进行多个异步任务的操作
        return new User({ name : 'mongodb', age : 10}).save()   
        
    }
}).findOne({ name : 'jack' },(err,data)=> {
    if(data){
        return new User({ name : 'jack', age : 18}).save()   
    }else {
        console.log(data)
    }
})
```



#### 更新数据

##### Model.updateOne()

语法：

```javascript
Model.updateOne(<conditions>,<doc>,[options],[callback]);
```

作用：更新符合匹配条件的第一个文档。

###### 参数

- **`conditions` ：查询条件**
- **`doc` ：修改内容。**
  - **使用 `$set` 运算符来设置**
  - **直接传入 `{ K : V }` 修改内容**
- **`options` ：配置参数**
- **`callback(err,ret)` ： 回调函数**
  - **`err` ： 当修改出错时，返回错误对象**

示例：

```javascript
AnimalModel.updateOne({name : '老虎'},{ $set : { age : 16 }},(err)=> {
    if(!err) return;
}); 

AnimalModel.updateOne({name : '老虎'},{ age : 1 },(err)=> {
    if(!err) return;
}); 
```

> { n: 1, nModified: 1, ok: 1 }

- n : 更新失败的数据条数
- nModified : 未更新的数据条数
- ok : 更新成功的数据条数

##### Model.updateMany()

语法：

```javascript
Model.updateMany(<conditions>,<doc>,[options],[callback]);
```

作用：更新符合匹配条件的多个文档。

> 参数同 `updateOne()` 一致。

示例：

```javascript
AnimalModel.updateMany({age : { $gte : 0 }},{ age : 10 },(err)=> {
    if(!err) return;
});
```

> 更新 age 字段值 大于等于 0  的若干文档为 age : 10。

##### Model.findOneAndUpdate()

语法：

```javascript
Model.findOneAndUpdate(<conditions>,<update>,[options],[callback]);
```

作用：根据传入的 `conditions` 条件参数查找集合下符合条件的**第一条**文档数据，并将其内容更新为传入的 `update` 内容，并最终执行 `callback` 回调，返回更新处理后的数据。

参数：

- `conditions `：查询条件。若查找到多条，则更新第一条。
- `update`：更新内容，将此更新内容与查找到的文档数据进行**替换更新**。
  - **注意：如果是更新操作，则 update 必须使用 `$set`  来包裹要更新的内容。例如：`{$set: {sex:1}}`**
- `options `：默认情况下，**findOneAndUpdate 在执行后返回更新之前的文档数据**。
  - 附加参数 `{new :true}` ，表示返回**更新之后**的文档。
- `callback(err,ret) `：回调函数。
  - `err` ：若更新失败，则返回 err 错误对象
  - `ret` ： 若更新成功，则根据`options` 选项参数，返回更新之前的文档数据，或更新之后的文档数据。

示例：

```javascript
// 条件，更新，选项，回调
User.findOneAndUpdate({ name : 'jack' },{$set:{ sex:'女',address: ['没有','不存在']}},{new:true},(err,data)=> { 
    if(err){
        return err
    }
    console.log(data)
})

/*
{ sex: '女',
  address: [ '没有', '不存在' ],
  _id: 5d5e0c7d7469f727408d8180,
  name: 'jack',
  password: 123456,
  birthday: 2019-08-22T03:31:09.574Z,
  __v: 0 }
*/
```

> 以上代码：在 `User` 集合中查找 `name : jack` 的文档数据，并将其中的 `sex` 属性替换为 `女`，`address` 属性替换为 `['没有','不存在']`，设定参数为 `new: true`，最终 `callback` 回调返回更新之后的文档数据。

##### Model.replaceOne() 

语法：

```javascript
Model.replaceOne(<conditions>,<update>,[options],[callback]);
```

作用：查询与匹配条件相符合的文档，并替换为 `update`  内容。

> 参数与 `updateOne()` 同上。

示例：

```mysql
AnimalModel.replaceOne({ name : '老虎' },{ species : "两栖动物" },(err)=> {
	if(err)return;
});
```

> 找到 {name : '老虎'} 的文档，替换为{ species : '两栖动物'}

#### 删除数据

##### Model.remove()

语法：

```javascript
Model.remove(<conditions>,[callback]);
```

作用：查找到匹配的**若干**文档并将其删除。

###### 参数

- `conditions` ：查询条件
- `callback(err)` ：回调函数
  - `err` ：当删除过程中出现错误时，返回该 err 对象。

示例：

```mysql
AnimalModel.remove({ name : '鳄鱼' },(err)=> {
    if(err) {
        console.log(err);
    }
});
```

##### Mode.deleteOne()

语法：

```javascript
Model.deleteOne(<conditions>,[callback]);
```

作用：查找到匹配的**一个**文档并将其删除。

> 参数与 `remove()` 同上。

示例：

```javascript
AnimalModel.deleteOne({ name : '狮子' },(err)=> {
    if(err) {
        console.log(err);
    }
});
```

##### Model.deleteMany()

语法：

```javascript
Model.deleteMany(<conditions>,[callback]);
```

作用：查找到匹配的**多个**文档并将其删除。

> 参数与 `remove()` 同上。

示例：

```javascript
AnimalModel.deleteMany({ species : '哺乳动物' },(err)=> {
    if(err) console.log(err);
});
```

###### 删除所有

若 `deleteMany` **不传入 `condition` 查询条件**，则表示删除所有。

```javascript
AnimalModel.deleteMany((err)=> {
    if(err) console.log(err);
});
```

#### Document 内置方法

Document 被视为数据库的集合中一个个文档数据，在 mongoose 中被视为Model模型的 一个个实例对象，每个文档都可通过面向对象的形式来操作自己内部存储的数据。

##### equals(doc)

作用：**比较当前文档与传入 `doc` 文档的内容是否相同。**

示例：

```javascript
var AnimalModel = require('./AnimalModel');

AnimalModel.findOne({ name: '老虎' }, (err, doc) => {
    if (!err) {
        // doc ：查询到的一个文档对象，可在此内部通过 mongoose 为每个 document 对象提供的API来操作其内部数据
        var paraDoc = {
            "_id": "5ff7cace37c3f3359c0f7824",
            "id": 1,
            "age": 5,
            "name": "老虎",
            "bodySize": 3.5,
            "weight": 300,
            "species": "哺乳动物",
            "__v": 0
        };
        console.log(doc.equals(paraDoc));
    }
});
```

##### toJSON()

作用：将当前文档内容转换化为标准的 JSON 格式返回。

示例：

```javascript
AnimalModel.findOne({ name: '老虎' }, (err, doc) => {
    if (!err) {
        console.log(doc.toJSON());
        /*
        {
          id: 1,
          age: 5,
          _id: 5ff7cace37c3f3359c0f7824,
          name: '老虎',
          bodySize: 3.5,
          weight: 300,
          species: '哺乳动物',
          __v: 0
        }
        */
    }
});
```

##### toObject()

作用：将当前文档内容转换为 Object 对象形式返回。

注：转换为 JavaScript 对象之后，`mongoose` 的Document 方法和属性就不能再使用了。

> 在某些情况下，例如想使用 JavaScript 的语法 `delete` 来删除当前文档的字段是发现不可行，这是因为当前文档还不属于 JavaScript 对象的范畴，无法对其应用，这时就需要用到 `toObject()` 方法将其转换为 JavaScript 对象来进行操作了。

示例：

```javascript
AnimalModel.findOne({ name: '老虎' }, (err, doc) => {
    if (!err) {
        console.log(doc.toObject());
        /*
        {
          id: 1,
          age: 5,
          _id: 5ff7cace37c3f3359c0f7824,
          name: '老虎',
          bodySize: 3.5,
          weight: 300,
          species: '哺乳动物',
          __v: 0
        }
        */
    }
});
```

##### update()

语法：

```javascript
doc.update(<update>,[options],[callback])
```

作用：修改当前文档的字段内容。

参数：

- `update` ：修改内容
- `options` ：修改选项
- `callback` ：回调函数

主要有两种方式：

- 使用 `$set` 运算符，或不同。

```mysql
AnimalModel.findOne({ name: '老虎' }, (err, doc) => {
    if (!err) {
        doc.update({ name : '老虎爱大米'},(err)=> {
            if(!err) console.log('修改成功...');
        });
    }
});

AnimalModel.findOne({ $set : { name: '老虎' } }, (err, doc) => {
    if (!err) {
        doc.update({ name : '老虎爱大米'},(err)=> {
            if(!err) console.log('修改成功...');
        });
    }
});
```

- 面向对象形式

> 直接通过 `.属性` 的形式修改，之后再 `save()` 保存插入到数据库即可。

```mysql
AnimalModel.findOne({ name: '老虎爱大米' }, (err, doc) => {
    if (!err) {
        doc.name = '老鼠爱大米';
        doc.save();
    }
});
```

##### save()

语法：

```javascript
doc.save([callback])
```

作用：将当前文档的内容保存到数据库中。

示例：

```javascript
AnimalModel.findOne({ name: '老虎4' }, (err, doc) => {
    if (!err) {
        doc.name = '老鼠爱大米';
        doc.save();  // 将当前文档内容保存到数据库中
    }
});
```

##### remove()

语法：

```mysql
doc.remove([callback])
```

作用：删除当前文档。

示例：

```javascript
AnimalModel.findOne({ name: '老鼠爱大米' }, (err, doc) => {
    if (!err) {
        doc.remove(); // 删除当前文档
    }
});
```

##### get()

作用：获取当前文档的指定字段值。

```javascript
AnimalModel.findOne({ name : '狮子'},(err,doc)=>{
    if(!err) {
        console.log(doc.get('age'));
    } 
});
```

```javascript
doc.age;
```

##### set()

语法：

```mysql
doc.set(<name>,<value>);
```

作用：设置指定字段 `name` 的值为 `value`。

```javascript
AnimalModel.findOne({ name : '狮子'},(err,doc)=>{
    if(!err) {
        doc.set('bodySize',6)
    } 
});
```

```javascript
doc.bodySize = 6;
```

##### id

作用：获取当前文档的 `_id` 字段值。

> 等同于 doc._id

```javascript
doc.id; // == doc._id;
```



## Node.js - MySQL

mysql 数据库提供的模块是可以给任何框架使用的，它们互相之间并不影响。例如 koa、express。

Node.js 来操作数据库其实也是异步的【经过网络】。

这是因为为了提高网站的服务器性能以及用户体验，数据库与前端主机都不是在同一个服务器上，前端主机指的是能直接提供给用户页面访问的服务器，用户访问的页面数据正是从前端主机向数据库所在的服务器中通过网络拿取的。所以Node.js 操作数据库将来也会是经过网络来完成。

使用 Node.js 来操作MySQL 数据库非常简单，首先，安装第三方包。

Node.js 支持的MySQL 第三方包就叫做 `mysql`，直接下载、安装即可：

```shell
$ npm install --save mysql
```

下载好之后，即可开始使用。

引包：

```javascript
var mysql = require('mysql')
```

#### 连接数据库

连接 mysql 数据库配置：

通过 `createConnection()` 来创建 mysql 数据库的连接与配置信息：

- host : ip 地址 + 端口号【可选，默认3309】。
- user ： 数据库账户，默认 root。
- password：账户密码。
- database：要创建连接的数据库。
- port：MySQL 数据库的端口号。默认 3306

```javascript
//初始化连接 mysql 数据库的配置
var connection = mysql.createConnection({
  host     : 'localhost',
  user     : 'root',
  password : '123456',
  database : 'test'
})

//正式连接 mysql 数据库
connection.connect()
```

注意：此方法一次只能执行一次 SQL 操作，如果有多个 请求 同时执行 SQL 会造成阻塞状态。所以必须为其配置连接池。

#### 连接池

##### `createPool(limit,init)`

作用：作用与 `createConnection()` 方法一致。不过此方法内部会**自动配置连接池**，不需要我们自己手动配置。

`limit`：

 固定值：`connectionLimit`：连接池创建的个数。默认10个；

`init` ：连接的域名，用户名、密码、数据库名。

示例：

```javascript
//初始化连接 mysql 数据库的配置
var connection = mysql.createPool(
	connectionLimit : 10,
	{
  		host     : 'localhost',
  		user     : 'root',
  		password : '123456',
  		database : 'test'
	})

//正式连接 mysql 数据库
connection.connect()
```



#### 关闭数据库

```javascript
//关闭 mysql 数据量的连接
connection.end()
```

以上操作，就是 Node.js 对于 mysql 数据库的 从配置，连接、到关闭的过程。

在其中就是对 mysql 数据库的操作过程，通过`mysql` 模块提供的操作 mysql 数据库的 API 调用来实现操作 mysql 数据库。

#### 简单的增删改查

在 Node.js 中对于 mysql 数据库的增删改查，都是通过同一个方法API `query()`来实现的。

##### connection.query(sql,callback)

作用：操作 mysql 数据库进行简单的增删改查SQL 处理。所有 的增删改查的简单语句都可以使用此方法来实现。

传入 `sql` 语句，并执行 `callback` 回调函数，对结果集进行处理。

参数列表：

- `sql `: `insert `, `delete`,`update`,`select` 的增删改查语句。以字符串形式传入。
- `callback`：执行传入的 `sql` 语句后执行的回调函数，接收结果集并返回给 `connection`调用者处理。
  - 此 回调函数接收三个参数：`error`，`results`，`fields`
  - `error` ： 错误对象，SQL 语句 执行错误后产生错误对象返回
  - `results `：执行 `sql` 语句成功后返回的结果集。
    - select  查询语句以数组形式返回查询的数据列表。
    - update  更新语句以对象形式返回更新处理后的结果，包括影响条数，状态码等。
    - insert  插入语句以对象形式返回更新处理后的结果，包括影响条数，状态码等
    - delete  删除语句以对象形式返回更新处理后的结果，包括影响条数，状态码等
  - `fields`：字段值，在执行成功后，为 undefined。

示例：

```javascript
//引包
var mysql  = require('mysql');
//初始化连接 mysql 数据库的配置
var connection = mysql.createConnection({
  host     : 'localhost',
  user     : 'root',
  password : '123456',
  database : 'test'
});
 
//正式连接 mysql 数据库
connection.connect();
 
//执行语句 
// error ： 错误对象，SQL 语句 执行错误后产生错误对象返回
// results ：
//      select  查询语句以数组形式返回查询的数据列表，
//      update  更新语句以对象形式返回更新处理后的结果，包括影响条数，状态码等
//      insert  插入语句以对象形式返回更新处理后的结果，包括影响条数，状态码等
//      delete  删除语句以对象形式返回更新处理后的结果，包括影响条数，状态码等
connection.query('delete from book where bookName = "三国演义" ', function (error, results, fields) {
  if (error) throw error;
  console.log('The solution is: ', results);
  console.log(fields)
});
 
//关闭 mysql 数据量的连接
connection.end();
```

**此方法会返回一个结果数组。**

虽然原生 `mysql` 模块的 `query` 方法能解决大部分 SQL 操作，但是 `query()` 方法的回调形式的，在真实的业务开发中，在执行此方法之前会有很多层判断，这就会导致了 `回调地狱`。如：

```javascript
if(pathname == '/reg'){//注册
        let {username,pwd} = query

        //判断用户名、密码是否为空
        if(!username || !pwd){
            res.write('用户名或密码不能为空')
            res.end()
        }else if(username.length>16 || pwd.length > 16){//判断用户名、密码长度是否符合规范
            res.write('用户名和密码只能在16个字符以内')
            res.end()
        }else {
            //查询数据库中用户名是否已存在
            mysqlConnection.query(`select * from users where username = '${username}'`,(err,results)=> {
                if(err){
                    res.write('数据库错误')
                    res.end()
                }else {//插入数据
                    mysqlConnection.query(`insert into users values('${username}','${pwd}')`,err=> {
                        if(err){
                            res.write('数据库错误')
                            res.end()
                        }else {
                            res.write('注册成功')
                            res.end()
                        }
                    })
                }
            })
        }
```

从以上结构可以看出，最终是否确定能注册的 SQL 操作上嵌套有 三层以上的局部代码，结构很复杂。

为此，便出现了 `co-mysql` 模块

### `co-mysql`模块

这个模块是专门用于解决 `mysql` 模块中 `query()` 方法导致的异步回调嵌套问题的。

此模块不是一个全新的模块，而是基于 `mysql` 模块上封装并简化了 `mysql` 模块的异步回调操作形式，使得回调代码拥有 Promise 而趋向于**同步化**，结构更清晰。

其实它最初是为了实现 `co` 库以及 `koa` 库而出现的。

安装：

```shell
$npm i co-musql -D
```

引入：

```javascript
const mysql = require('mysql')
const co = require('co-mysql')
```

- 注意：`co-mysql` 模块必须在 `mysql` 之后引入。

##### 封装 `mysql `模块

使用 `co-mysql` 最主要的作用就是让 `mysql` 模块的操作Promise 化【同步结构化】。

通过使用 加载出来的对象执行：

```javascript
const mysql = requeire('mysql')
const co = require('co-mysql')

const mysqlConnection  = mysql.createPool( connectionLimit:10,
     {host:'localhost', user : 'root',password : '123456',database : 'grade'})

const db = co(mysqlConnection) //封装创建好的 mysql 连接对象。
```

封装好之后得出的 `db` 对象就可以进行另外一种形式的代码编写方式，通过使用 Promise 化来编写类似于同步代码的异步代码。当然，`mysql` 模块的方法还是照样使用。

示例：

```javascript
if (pathname == '/reg') { //注册
        let {  username, pwd } = query

        //判断用户名、密码是否为空
        if (!username || !pwd) {
            res.write('用户名或密码不能为空')
            res.end()
        } else if (username.length > 16 || pwd.length > 16) { 
            //判断用户名、密码长度是否符合规范
            res.write('用户名和密码只能在16个字符以内')
            res.end()
        } else {
            //查询数据库中用户名是否已存在
            try {
         let data = await db.query(`select * from users where username = '${username}'`)
                if (data.length > 0) { //代表有结果，用户名已存在
                    res.write('用户名已存在')
                } else {
                    await db.query(`insert into users values('${username}','${pwd}')`)
                    res.write('注册成功')
                }
            } catch (error) {
                res.write('数据库错误:'+error)
            }
            res.end()
        }
    }
```

两者的代码对比可以看出，后者的代码结构简洁且清晰了不少。

### 占位符插入数据

由于直接类似于`${}` 形式的插入数据，很容易造成 `SQL 注入` 问题，于是 `mysql` 模块本身提供了 `占位符`插入数据的形式。`query()` 方法通过`?`占位符来表示插入的单个数据单位，紧随着后面的是以数组形式传入的每个参数。如：

```javascript
await db.query(`INSERT INTO product VALUES(?,?,?,?)`, [id+1, name, price, count])
```

插入顺序以数据库字段的定义顺序为标准。

### koa 操作 mysql 

koa 框架操作mysql，其实就此除了 mysql 的操作不变，其他都会变。

同时为了更好的使用 初始化好的 mysql 连接对象，通常将 `db` 添加到 `server.context` 属性中，作为每个路由中间件的 `ctx` 对象的属性来操作。使得 mysql 数据库操作变成局部操作，而不是引用全局成员。

示例：

database.js：

```javascript
const mysql = require('mysql')
const co = require('co-mysql')

let connection = mysql.createPool({
    //连接池
    host : 'localhost',
    user : 'root',
    port : 3306,
    password : '123456',
    database : 'users_nodejs'
})

let db = co(connection) //封装 mysql 数据库的 query 操作，使其 query 方法的回调操作偏向于 Promise 同步化。

module.exports = db
```

index.js

```javascript
const koa = require('koa')

let server = new koa()
server.listen(3000)

server.context.db = require('./libs/database') 
//将 db 【mysql 数据库连接对象】添加到 ctx 实例对象属性身上，使得 db 数据库操作变成局部操作。而不是引用全局成员。

server.use(async (ctx,next)=> {
    
    try {
        let data = await ctx.db.query('SELECT  * FROM users')
        ctx.body = data
    } catch (error) {
        ctx.throw(500,error)
    }
    
})
```



## md5 加密

通过使用  第三方包 `blueimp-md5`  对客户端用户输入的密码等其他关键信息，进行**加密**，并存储到数据库，这样不管是开发人员还是谁看到用户的密码都只是一串加密后的字符串。提高数据的安全性。

### 描述

JavaScript MD5实现。兼容Node.js等服务器端环境，RequireJS，Browserify或webpack等模块加载器以及所有Web浏览器。

### 用法

#### 客户端

在HTML标记中包含（缩小的）JavaScript [MD5](https://en.wikipedia.org/wiki/MD5)脚本：

```html
< script src = “ js / md5.min.js ” > < / script > 
```

在应用程序代码中，通过 使用字符串作为参数调用**md5**方法来计算字符串的（[hex](https://en.wikipedia.org/wiki/Hexadecimal) -encoded） [MD5](https://en.wikipedia.org/wiki/MD5)哈希：

```javascript
var  hash  = md5 （' value '） //  “2063c1608d6e0baf80249c42e2be5804”  
```

#### 服务器端

以下是如何在服务器端使用带有[Node.js](http://nodejs.org/)的JavaScript MD5模块的示例。

创建一个新目录并添加**md5.js**文件。或者，使用[npm](https://www.npmjs.org/)安装**blueimp-md5**软件包：

```shell
npm install blueimp-md5
```

添加具有以下内容的文件**server.js**：

```js
require('http')
  .createServer(function(req, res) {
    // The md5 module exports the md5() function:
    var md5 = require('./md5'),
      // Use the following version if you installed the package with npm:
      // var md5 = require("blueimp-md5"),
      url = require('url'),
      query = url.parse(req.url).query
    res.writeHead(200, { 'Content-Type': 'text/plain' })
    // Calculate and print the MD5 hash of the url query:
    res.end(md5(query))
  })
  .listen(8080, 'localhost')
console.log('Server running at http://localhost:8080/')
```

使用以下命令运行该应用程序：

```shell
node server.js
```

**注意：通过加密的数据，在匹配解析的时候，都需要以同样的形式加密。意为加密数据与加密数据匹配。**



#### 要求

JavaScript MD5脚本没有依赖关系。

#### API

计算给定字符串值的（[hex](https://en.wikipedia.org/wiki/Hexadecimal) -encoded） [MD5](https://en.wikipedia.org/wiki/MD5)哈希值：

```js
var  hash  = md5 （' value '） //  “2063c1608d6e0baf80249c42e2be5804”  
```

计算给定字符串值和键的（[hex](https://en.wikipedia.org/wiki/Hexadecimal) -encoded ） [HMAC](https://en.wikipedia.org/wiki/HMAC) -MD5哈希值：

```js
var  hash  = md5 （' value '，' key '） //  “01433efd5f16327ea4b31144572c67f6”   
```

计算给定字符串值的原始[MD5](https://en.wikipedia.org/wiki/MD5)哈希值：

```tsx
var  hash  = md5 （' value '，null ，true ）   
```

计算给定字符串值和键的原始[HMAC](https://en.wikipedia.org/wiki/HMAC) -MD5哈希值：

```tsx
var  hash  = md5 （' value '，' key '，true ）   
```

## nodemailer 邮箱验证

 nodemailer 是 Node.js 中比较常用的用于发送邮件的一种中间件。主要实现步骤如下：

注意：其实邮箱验证就是通过POP3/SMTP等服务从一个邮箱发送内容给另一个邮箱去。

#### 前提

1、发件人邮箱必须自身账户关闭QQ安全中心的邮箱保护。

2、在邮箱设置 > 账户 > 开启 下列服务：如下图：

![](Node.js-media/POP3-SMTP服务开启.png)
3、生成授权码，用于通过SSL协议与POP3/SMTP等服务发送邮件的发件人进行登录验证。如下图所示：

这样，发件人邮箱就可以通过SSL协议，使用SMTP服务进行邮件发送了。

【**实际上是QQ邮箱服务商，帮助开启了SMTP服务的账户代收发邮件。**】

#### 安装

```shell
npm install nodemailer -s-d 
npm install nodemailer-smtp-transport -s-d
```

#### 使用

涉及知识点：

- [ ] **SMTP是一种提供可靠且有效的电子邮件传输的协议。SMTP是建立在FTP文件传输服务上的一种邮件服务，主要用于系统之间的邮件信息传递，并提供有关来信的通知。**

- [ ] **SMTP 服务器地址：实际上就是代收发服务器地址,是由邮箱服务商提供的。例如：QQ邮箱。**
- [ ] **SSL(Secure Sockets Layer 安全套接层)，及其继任者传输层安全（Transport Layer Security，TLS）是为网络通信提供安全及数据完整性的一种安全协议。**

##### createTransport({...})

一、创建 SMTP 服务连接池，就跟数据库连接池一样可以进行回收的协议连接。主要是通过一些选项来配置好要应用的邮箱平台的主机认证，以 QQ 邮箱为例：

```javascript
//开启一个 SMTP 连接池
var transport = nodemailer.createTransport({
    host : 'smtp.qq.com', //QQ邮箱的 smtp 服务器地址
    secure : true, //使用 SSL 协议
    secureConnection : false, //是否使用对 https 协议的安全连接
    port : 465, //QQ邮件服务所占用的端口
    auth : {
        user : '1046129660@qq.com', //开启 smtp 服务的发件人邮箱，用于发送邮件给其他人
        pass : 'onswkaecuymfbchh' //SMTP 服务授权码
    }
})
```

##### 参数配置

创建好连接池之后，就需要为发送邮件功能进行配置一些参数信息。如下：

```javascript
var mailOption = {
    from : '1046129660@qq.com', //发件人
    to : 'xxx@qq.com', //收件人
    subject : 'xxx注册验证', //标题
    html : '<b>欢迎注册 xxx 系统</b>' //正文，可使用 HTML 格式进行渲染
}
```

##### sendMail(mailOption,call)

开始发送邮件，通过传入 mailOption 参数配置进行邮件发送，同时根据邮件发送情况执行回调函数 call。如下：

```javascript
await transport.sendMail(mailOption,function (err,res)=>{
   if(err){//执行错误
   	  console.log(err) 
   } else {
       console.log(res) //执行成功， 会返回响应体内容。
       /*{ accepted: [ '1046129660@qq.com' ],
          rejected: [],
          envelopeTime: 264,
          messageTime: 2171,
          messageSize: 392,
          response: '250 Ok: queued as ',
          envelope: { from: '1046129660@qq.com', to: [ '1046129660@qq.com' ] },
          messageId: '<dba06217-8e6e-c845-facd-0e8158e9a642@qq.com>' }
          Message Send :124253
		*/
   }     
	transport.close(); // 如果没用，则关闭连接池
})
```

#### 常见错误记录

##### 501

```
Error: Mail command failed: 501 mail from address must be same as authorization user
```

错误原因：授权码认证账号与发件人账号不一致。

解决：

```javascript
auth : {
   user : '1046129660@qq.com', //开启 smtp 服务的发件人邮箱，用于发送邮件给其他人
}
// user 和 from 账号内容必须一致。
var mailOption = {
    from : '1046129660@qq.com', //发件人
}
```

*tip : 如果 from 关键字写错，也会报此错误。*

##### 535 

```javascript
Error: Invalid login: 535 Error: ÇëÊ¹ÓÃÊÚÈ¨ÂëµÇÂ¼¡£ÏêÇéÇë¿´: http://service.mail.qq.com/cgi-bin/help?subtype=1&&id=28&&no=1001256
```

错误原因：发件人邮箱没有开启POP3/SMTP服务或没有输入正确的授权码。

解决方法：

1、进入发件人邮箱账户 设置 > 账户 > 开启 SMTP/POP3服务

2、生成授权码，将生成的授权码输入到 pass 关键字中。



#### 小案例

```javascript
const koa = require('koa')
const Router = require('koa-router')
const nodemailer = require('nodemailer')
const smtpTransport = require('nodemailer-smtp-transport');

const server = new koa()

server.keys = [ // Cookie 签名
    'ahugiahgui',
    'aghj9eahgui',
    'hjasiohs'
]

// 开启一个 SMTP 连接池
var transport = nodemailer.createTransport({
    host: 'smtp.qq.com', //qq 的 smtp 服务器地址
    secure: true, // 使用 SSL
    secureConnection: false, // 是否使用对 https 协议的安全连接。
    port: 465, //QQ 邮件服务所占用的端口'
    auth: {
        user: '1046129660@qq.com', // 开启 smtp 的邮箱，用于发送邮件
        pass: "onswkaecuymfbchh"
    }
})

let router = new Router()
router.get('/',async (ctx,next)=> {
    ctx.body = 'ok'
})

router.get('/getEmail', async (ctx, next) => {
    let {
        ema
    } = ctx.query
    var code = "";
    while (code.length < 5) {//校验码
        code += Math.floor(Math.random() * 10);
    }

    var mailOption = {
        from: '1046129660@qq.com', //发件人
        to: '1046129660@qq.com', //收件人
        subject: 'XX 注册验证码', //标题
        html: "<h1>欢迎注册XX系统，您本次的注册验证码为：" + code + "</h1>" //正文
    }

    //开始发送邮件
    await transport.sendMail(mailOption,function (err,response){
        if(err){
            console.log(err)
        }else {
            console.log(response)
            console.log("Message Send :"+code)
        }
        transport.close(); // 如果没用，关闭连接池
    })
    
    ctx.body = 'ok'
})
server.use(router.routes())

server.listen(3001,function (){
    console.log('Running....')
})
```



## morgan 日志记录

morgan是express默认的日志中间件，也可以脱离express，作为node.js的日志组件单独使用。本文由浅入深，内容主要包括：

- morgan使用入门例子
- 如何将日志保存到本地文件
- 核心API使用说明及例子
- 进阶使用：1、日志分割 2、将日志写入数据库
- 源码剖析：morgan的日志格式以及预编译

### 入门例子

首先，初始化项目。

```bash
npm install express morgan
```

然后，在`basic.js`中添加如下代码。

```js
var express = require('express');
var app = express();
var morgan = require('morgan');

app.use(morgan('short'));
app.use(function(req, res, next){
    res.send('ok');
});

app.listen(3000);
```

`node basic.js`运行程序，并在浏览器里访问 [http://127.0.0.1:3000](http://127.0.0.1:3000/) ，打印日志如下

```bash
➜  2016.12.11-advanced-morgan git:(master) ✗ node basic.js
::ffff:127.0.0.1 - GET / HTTP/1.1 304 - - 3.019 ms
::ffff:127.0.0.1 - GET /favicon.ico HTTP/1.1 200 2 - 0.984 ms
```

### 将日志打印到本地文件

morgan支持stream配置项，可以通过它来实现将日志落地的效果，代码如下：

```js
var express = require('express');
var app = express();
var morgan = require('morgan');
var fs = require('fs');
var path = require('path');

var accessLogStream = fs.createWriteStream(path.join(__dirname, 'access.log'), {flags: 'a'});

app.use(morgan('short', {stream: accessLogStream}));
app.use(function(req, res, next){
    res.send('ok');
});

app.listen(3000);
```

### 使用讲解

#### 核心API

morgan的API非常少，使用频率最高的就是`morgan()`，作用是返回一个express日志中间件。

```js
morgan(format, options)
```

参数说明如下：

- format：可选，morgan与定义了几种日志格式，每种格式都有对应的名称，比如`combined`、`short`等，默认是`default`。不同格式的差别可参考[这里](https://github.com/expressjs/morgan/#predefined-formats)。下文会讲解下，如果自定义日志格式。

- options：可选，配置项，包含

  ```
  stream（常用）
  ```

  、

  ```
  skip
  ```

  、

  ```
  immediate
  ```

  。

  - stream：日志的输出流配置，默认是`process.stdout`。
  - skip：是否跳过日志记录，使用方式可以参考[这里](https://github.com/expressjs/morgan/#skip)。
  - immediate：布尔值，默认是false。当为true时，一收到请求，就记录日志；如果为false，则在请求返回后，再记录日志。

#### 自定义日志格式

首先搞清楚morgan中的两个概念：format 跟 token。非常简单：

- format：日志格式，本质是代表日志格式的字符串，比如 `:method :url :status :res[content-length] - :response-time ms`。
- token：format的组成部分，比如上面的`:method`、`:url`即使所谓的token。

搞清楚format、token的区别后，就可以看下morgan中，关于自定义日志格式的关键API。

```js
morgan.format(name, format);  // 自定义日志格式
morgan.token(name, fn);  // 自定义token
```

### 自定义format

非常简单，首先通过`morgan.format()`定义名为`joke`的日志格式，然后通过`morgan('joke')`调用即可。

```js
var express = require('express');
var app = express();
var morgan = require('morgan');

morgan.format('joke', '[joke] :method :url :status');

app.use(morgan('joke'));

app.use(function(req, res, next){
    res.send('ok');
});

app.listen(3000);
```

我们来看下运行结果

```bash
➜  2016.12.11-advanced-morgan git:(master) ✗ node morgan.format.js
[joke] GET / 304
[joke] GET /favicon.ico 200
```

### 自定义token

代码如下，通过`morgan.token()`自定义token，然后将自定义的token，加入自定义的format中即可。

```js
var express = require('express');
var app = express();
var morgan = require('morgan');

// 自定义token
morgan.token('from', function(req, res){
    return req.query.from || '-';
});

// 自定义format，其中包含自定义的token
morgan.format('joke', '[joke] :method :url :status :from');

// 使用自定义的format
app.use(morgan('joke'));

app.use(function(req, res, next){
    res.send('ok');
});

app.listen(3000);
```

运行程序，并在浏览器里先后访问 http://127.0.0.1:3000/hello?from=app 和 http://127.0.0.1:3000/hello?from=pc

```bash
➜  2016.12.11-advanced-morgan git:(master) ✗ node morgan.token.js 
[joke] GET /hello?from=app 200 app
[joke] GET /favicon.ico 304 -
[joke] GET /hello?from=pc 200 pc
[joke] GET /favicon.ico 304 -
```

### 高级使用

#### 日志切割

一个线上应用，如果所有的日志都落地到同一个本地文件，时间久了，文件会变得非常大，既影响性能，又不便于查看。这时候，就需要用到日志分割了。

借助`file-stream-rotator`插件，可以轻松完成日志分割的工作。除了`file-stream-rotator`相关的配置代码，其余跟之前的例子差不多，这里不赘述。

```js
var FileStreamRotator = require('file-stream-rotator')
var express = require('express')
var fs = require('fs')
var morgan = require('morgan')
var path = require('path')

var app = express()
var logDirectory = path.join(__dirname, 'log')

// ensure log directory exists
fs.existsSync(logDirectory) || fs.mkdirSync(logDirectory)

// create a rotating write stream
var accessLogStream = FileStreamRotator.getStream({
  date_format: 'YYYYMMDD',
  filename: path.join(logDirectory, 'access-%DATE%.log'),
  frequency: 'daily',
  verbose: false
})

// setup the logger
app.use(morgan('combined', {stream: accessLogStream}))

app.get('/', function (req, res) {
  res.send('hello, world!')
})
```

#### 日志写入数据库

有的时候，我们会有这样的需求，将访问日志写入数据库。这种需求常见于需要实时查询统计的日志系统。

在morgan里该如何实现呢？从文档上，并没有看到适合的扩展接口。于是查阅了下`morgan`的源码，发现实现起来非常简单。

回顾下之前日志写入本地文件的例子，最关键的两行代码如下。通过`stream`指定日志的输出流。

```js
var accessLogStream = fs.createWriteStream(path.join(__dirname, 'access.log'), {flags: 'a'});
app.use(morgan('short', {stream: accessLogStream}));
```

在`morgan`内部，大致实现是这样的（简化后）。

```js
// opt为配置文件
var stream = opts.stream || process.stdout;
var logString = createLogString();  // 伪代码，根据format、token的定义，生成日志
stream.write(logString);
```

于是，可以用比较取巧的方式来实现目的：声明一个带`write`方法的对象，并作为`stream`配置传入。

```js
var express = require('express');
var app = express();
var morgan = require('morgan');

// 带write方法的对象
var dbStream = {
  write: function(line){
    saveToDatabase(line);  // 伪代码，保存到数据库
  }
};

// 将 dbStream 作为 stream 配置项的值
app.use(morgan('short', {stream: dbStream}));
app.use(function(req, res, next){
  res.send('ok');
});

app.listen(3000);
```

### 深入剖析

morgan的代码非常简洁，从设计上来说，morgan的生命周期包含：

> token定义 --> 日志格式定义 -> 日志格式预编译 --> 请求达到/返回 --> 写日志

其中，token定义、日志格式定义前面已经讲到，这里就只讲下 **日志格式预编译** 的细节。

跟模板引擎预编译一样，日志格式预编译，也是为了提升性能。源码如下，最关键的代码就是`compile(fmt)`。

```js
function getFormatFunction (name) {
  // lookup format
  var fmt = morgan[name] || name || morgan.default

  // return compiled format
  return typeof fmt !== 'function'
    ? compile(fmt)
    : fmt
}
```

`compile()`方法的实现细节这里不赘述，着重看下`compile(fmt)`返回的内容：

```js
var morgan = require('morgan');
var format = morgan['tiny'];
var fn = morgan.compile(format);

console.log(fn.toString());
```

运行上面程序，输出内容如下，其中`tokens`其实就是`morgan`。

```bash
function anonymous(tokens, req, res
/**/) {
  return ""
    + (tokens["method"](req, res, undefined) || "-") + " "
    + (tokens["url"](req, res, undefined) || "-") + " "
    + (tokens["status"](req, res, undefined) || "-") + " "
    + (tokens["res"](req, res, "content-length") || "-") + " - "
    + (tokens["response-time"](req, res, undefined) || "-") + " ms";
}
```

看下`morgan.token()`的定义，就很清晰了

```js
function token (name, fn) {
  morgan[name] = fn
  return this
}
```

