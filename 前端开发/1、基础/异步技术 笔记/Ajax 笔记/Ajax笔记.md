# Ajax

## 由来

在早期，Web程序的最初目的就是将一些数据存储在公共的服务器端，让所有网络用户都可以通过浏览器访问。而在当时，只有一些特定的方式【例如：表单提交，HTML中特定元素的href 和 src 属性等】，才能让浏览器发出对服务器的请求，从而获取服务端中的数据。那时候的网络编程并不能通过代码编程来控制浏览器与服务器之间的请求响应交互，JavaScript也没有网络编程的功能API。而为了让浏览器请求，并获取到服务器数据的方式更多，Web的功能更丰富，之后Google Suggest 提供了一套API，这套API专门提供了能够直接让代码来控制对浏览器与服务器之间交互的功能实现，由此来进行更多的访问方式，从而达到丰富Web的目的，这套API技术就叫 Ajax。

以往的表单默认提交行为是**同步**的，同步带来的问题是浏览器锁死，一直等待后台返回的表单数据处理响应结果，这样会导致用户一直等待，用户体验不好，所以为了提高用户体验，出现了 ajax 技术，采用异步编程的请求形式来完成不刷新页面的同时响应处理数据。

## 概述

​	Ajax (Asynchronous [异步] JavaScript and XML) ，最早出现在2005年的Google Suggest ，是在浏览器端中进行网络编程的技术方案，它使我们可以通过JavaScript，随着用户的操作实时的动态获取到服务端最新的内容而不用重新加载页面，让Web更能接近桌面应用程序的体验，并且也弥补了JavaScript编程语言不能进行网络编程【发送请求，接收响应】的缺点。

​	应用场景：如果没有JavaScript操作Ajax技术实时动态请求服务器获取到新数据返回客户端显示，那么用户一旦想要在当前网页获取到一些东西的实时信息，浏览器就必须重新请求一次，这意味着浏览器必须重新加载页面，如果当时用户的位置不在想要的实时信息的位置上，那么用户就很难获取到这些东西的实时信息，因为还要到指定位置上才有这些东西的链接处，才能发送对这个东西的实时信息的请求，所以Ajax技术的出现可以使用户在体验网页功能的时候，能够实时的看到所有事物的最新信息，而不用重新加载页面。

​	**简单理解就是，Ajax 是浏览器提供的一套API，它由JavaScript调用，通过JavaScript的代码编程从而控制请求与响应，实现异步网络编程。**

在早期，在使用Ajax进行数据传输的过程当中，使用的是XML文件的方式进行传递，但是在后来，随着JSON格式的普及渐渐被JSON取代。而之所以会被取代是因为JSON与XML虽然同样都是使用字符串以特定的格式来描述数据的构成，但是JSON却比XML结构简洁，轻量，占用的资源少，且传输速度快。对比：

XML

```xml
<Country>
    <name>America</name>
    <width>900</width>
    <populartion>2</populartion>
</Country>       
```

JSON

```html
Country : {
	"name":"America",
	"width":"900",
	"populartion":"2"
}
```

由以上可以看出，JSON格式比XML格式要好，所以后期，AJAX也改名为AJAJ【JSON】。

## 基本操作

Ajax技术操作是由JavaScript调用的，所以也应该写入到JS文件当中。

Ajax实现异步的网络编程的实现过程其实就是使用对象的概念，模拟出在现实生活中，用户打开浏览器，使用浏览器访问某个网页，发送请求，并等待服务端的响应以及接收结果这样的一个过程。

而在Ajax代码中则表示为使用一个代理对象，模拟现实中的浏览器，然后通过此代理对象的函数模拟出浏览器的相关动作，来完成请求与响应的操作。

### 核心API

XMLHTTPRequest  状态码：0 【创建代理对象初始化，与服务器搭建桥梁】

```
作用:
	在Ajax编程中，作为现实中浏览器的代理对象，其可以在内部程序中异步的代替浏览器对服务器进行请求与响应一系列的操作，浏览器只需要负责将Ajax编程中从服务器获取到的数据解析出显示给用户看即可。

使用Ajax技术发送的请求，在浏览器调试台上，请求的类型为 xhr (XMLHttpRequest)。
```

### 常用函数

open(*method*,*url*,*async*);  状态码：1

```
作用：表示代理对象打开浏览器并在地址栏上输入要请求的网址，同时设定请求的方式【get/post】。

参数：	规定请求的类型、URL 以及是否异步处理请求。

- *method*：请求的类型；GET 或 POST
- *url*：文件在服务器上的位置
- *async*：true（异步）或 false（同步）默认true。

语法：xhr.open("GET"，“http://www.baidu.com”);
```

send(request);  状态码：1

```
参数：request 请求体，代表客户端在发送的请求体包中所包含的自定义信息。由于 GET方式 无请求体，所以可传递null。

作用：表示代理对象输入网址后按下回车键正式对服务器发送请求。

语法：xhr.send(); 

注意：涉及到Ajax操作的页面不能通过文件的方式访问(文件协议。例如：file:///127.0.0.1:8020/优化.html)。

以上三步就代表着代理浏览器对象已经向服务器发送请求并准备接受响应了。
```

## 基本方法

| 方法                               | 作用                                                                                                                                             | 参数描述                                    |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| getAllResponseHeaders()          | 获取到所有服务器返回的响应中的响应头文件                                                                                                                           |                                         |
| getResponseHeader(headname);     | 获取指定头文件中的具体字段内容                                                                                                                                | headname【可选】  通过传递字段名称获取到响应头当中指定字段的具体内容 |
| setRequestHeader("key","value"); | 设置Ajax发送的请求头中的内容。                                                                                                                              |                                         |
| JSON.parse()                     | 将服务器返回过来的字符串数据转换为JSON的格式 并存储在伪数组当中。可以用于对响应数据做遍历操作。                                                                                             |                                         |
| xhr.abort()                      | 阻断 ajax 发送的请求。注意：这个通常是使用在不想要某个**已发送**的请求的情况下，但它不会阻止浏览器拿到响应，只可以控制 ajax 拿到响应后是否执行回调，对响应进行处理。【也就是说 abort() 方法其实是控制 ajax 请求的回调函数，并不能真正的阻断发送过去的请求。】 |                                         |

## 基本属性

| 属性           | 作用                                                         |
| -------------- | ------------------------------------------------------------ |
| **readyState** | 返回通信过程中的状态码，使用此状态码触发onreadystatechange事件。 |
| response       | 根据用户定义的responseType数据类型，规定客户端接收的数据类型，服务端通过读取此属性中了解到客户端接收到的数据类型而返回相应类型的数据 |
| responseText   | 获取到服务端发送过来的以字符串表现形式的响应体内容。除了XML格式的数据 |
| responseType   | 规定客户端接收的数据类型                                     |
| responseURL    | 获取到响应体数据的来源位置。如：“http://Ensemble.des.WebApplication/Demo.jsp” |
| responseXML    | 获取服务端返回的专门以XML格式表现形式的响应体数据。值：document |
| status         | 获取响应状态码，如：200 正常。                               |
| statusText     | 获取响应的状态码描述，如200：OK                              |

扩展：

如果用户定义了responseType的类型，那么response会根据定义的数据类型而改变其中存储的数据.
例如:responseType=json,则XMLHTTPRequest对象就会删除其他不对应的类型，如: 删除responseText/responseXML 

### responseType属性

| 取值                      | 描述                                                         |
| ------------------------- | ------------------------------------------------------------ |
| “”                        | 表示为空字符串形式，与text类型相同，规定服务器响应的类型是**DOMString字符串** |
| `"arraybuffer"`           | 表示规定服务器响应的数据类型是一个`ArrayBuffer`包含的二进制JavaScript数据 |
| `"bolb"`                  | 表示规定服务器响应的数据类型是一个Blob 包含二进制数据的对象  |
| `“document”`              | 表示服务端返回的是一个HTML/XML页面。                         |
| `"json"`                  | 表示规定服务器响应的数据类型是一个JSON格式的JavaScript对象   |
| `"text" `                 | 表示规定服务器响应的数据类型是一个纯文本DOMString 对象       |
| `moz-chunked-arraybuffer` | 与之类似`"arraybuffer"`，但数据是在流中接收的。使用此响应类型时，值 `response`仅在`progress`事件的处理程序中可用，并且仅包含自上次`progress`事件以来收到的数据，而不是自请求发送以来收到的累积数据。`response`在`progress`事件期间访问将返回到目前为止收到的数据。在`progress`事件处理程序之外，值`response`始终为`null`。 |
| `"ms-stream"`             | 这`response`是流式下载的一部分; 此响应类型仅允许下载请求，并且仅受Internet Explorer支持。 |

扩展：

```javascript
	Blob是一种JavaScript的对象类型。HTML5的文件操作对象，file对象就是Blob的一个分支或说一个子集。
Blob 是一个可以存储二进制文件的容器。 例如典型的BLOB是一张图片或一个声音文件。
```

```
	ArrayBuffer是JavaScript中的一种数据类型，用来表示一个通用的、固定长度的二进制数据缓冲区。你不能直接操纵一个ArrayBuffer中的内容；你需要创建一个类型化数组的视图或一个描述缓冲数据格式的DataView使用它们来读写缓冲区中的内容. 
```

注意：

```
	当使用此属性改变响应的返回指定类型时，程序员要确保服务器实际发送与该格式兼容的响应体，如果不是与兼容的服务器返回数据responseType所设定的值，response会为null。
```

兼容

```
此属性兼容性不好，IE10+以上才兼容，所以不声明特定的数据，不需要使用。
```

## onreadystatechange 事件

语法：

```javascript
xhr.onreadystatechange =  function (){}
```

此事件的主要用来管理代理对象发送请求与接收响应的过程。

​	由于JS是单线程的，所以并不能直接使用函数返回值的形式来控制响应，并且由于客户端永远都不知道服务器何时才能返回需要的响应信息，所以AJAX 的API中采用了 事件 的机制来管理控制对服务器的响应的接收控制。

此事件触发的方式是两端【客户端/服务端】通信过程中状态改变而触发并调用回调函数。

使用此事件管理过程的方式是通过监听两端【客户端/服务端】之间的通信状态来决定如何管理请求体与响应体的数据信息。

两端之间的通信状态一般细分为	

​	创建代理对象xhr【打开浏览器】> 输入网址【调用open()函数】> 回车正式发送请求【send()函数】> 接收响应 > 接收完响应之后等5个过程..都为通信状态。而在onreadystatechange 事件中也专门为这些状态定制了其代表性的状态码【以0-4数值形式表示】，全部给予 **readyState** 属性来管理，其中每个状态码对应着过程中正在进行的状态，0-4 都可以通过readyState属性获取到。且过程状态的改变是随着函数的调用而改变的，这也就意味着onreadystatechange 事件注册在哪个状态函数的前面，那么能获取到的就是后面哪个状态函数的相应状态码，如果想获取第一个状态码，那么就在代理对象创建出来的时候就注册事件，获取到第一个状态。

4 代表通信过程中响应接收完毕已经可以随时调用响应内容的状态。所以一般在xhr.onreadystatechange 事件中处理服务端的响应内容都是需要有状态码为4的判断条件，**只有状态码为4才算通信过程结束，响应内容已发送过来**。

代码示例：

```javascript
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function (){
    //向"任务队列"中注册事件
    console.log(this.readyState);/输出1-4
    if(this.readyState != 4) return;//如果状态码不为4，代表通信过程还没结束，不处理。
    console.log(this.responseText); //状态码为4，代表通信过程已经结束，随时可以取用发送过来的响应内容。responseText = 响应体
}
xhr.open("GET","./read/index.html");
xhr.send();
//当状态码为 4 ，且响应码为200[正常] 的时候代表通信过程完结且OK。
```



### readyState属性 

此属性为代理对象XMLHTTPRequest的私有属性，保存并动态管理着表示两端之间通信过程中状态的相应状态码，因为某个具体状态代表着通信过程进展到了什么地步，所以状态码反应着在两端通信过程中什么状态下能做什么事。

| readyState | 状态             | 说明                                                     |
| ---------- | :--------------- | -------------------------------------------------------- |
| 0          | UNSENT           | 初始化创建XMLHTTPRequest代理对象，还没调用open()方法     |
| 1          | OPENED           | open()方法已经被调用，发送请求与服务器建立连接           |
| 2          | HEADERS_RECEIVED | send()方法已经被调用，可以获取到部分的状态行和响应头数据 |
| 3          | LOADING          | 响应体下载中，responseText 属性可能已经包含部分数据      |
| 4          | DONE             | 响应体下载完成，可以使用responseText 属性，获取完整内容  |

简写形式：xhr.onload = function (){} 由于一般readyState状态码为4的时候，才能操作完整的的响应体处理，所以为了更简便的代码编写，可以使用onload 事件来代替xhr.onreadystatechange事件，两个事件不同的是，前者只能操作 状态码为4时的情况，后者能操作所有状态。

但是此事件为HTML5 中提供的XMLHTTPRequest version2.0 定义的新规范，所以有时候会有兼容性问题。

### **遵循HTTP协议**

在使用Ajax技术操作客户端与服务端之间的通信过程中，由于是两端之间互相通信，所以其中操作的媒介Ajax技术必须遵循某个规范，如HTTP协议，在使用AJax操作请求报文的时候首先要明确服务端响应报文相对应接收的是什么格式，类型的请求体内容，服务端才好返回对应格式的数据给客户端。

并且需要注意的是：如果使用send() 函数传递请求体内容参考了一定的格式，那么就必须在请求头为其声明出对应的文本类型好让服务端识别的出。

​	如以下，传递请求体内容为 urlcoded 格式，就必须在请求头中为其Content-Type 文本类型 设置对应的application/x-www-form-urlencoded 格式。json: application/json

```javascript
var ajax = new XMLHttpRequest();
ajax.onload  =  function (){
	if(this.readyState == 4){
		console.log(this.responseText)
	}else {
		return;
	}
}
ajax.open("POST","../eval函数.html");//设置请求行
ajax.setRequestHeader("FOO","BAR")//设置请求头
ajax.setRequestHeader("Content-Type","application/x-www-form-urlencoded") //设置请求体内容对应的请求头类型
ajax.send("key=vaue&key=balue");
//传递请求体内容
```

### 版本兼容

在老版本的Ajax当中，使用的代理对象为ActiveXObject，这个对象一般为IE5/6的浏览器所沿用，而现在为了更好的兼容，必须检查浏览器是否对XMLHTTPRequest对象支持。

代码示例:

```javascript
var request;
if(window.XMLHttpRequest){
   request = new XMLHttpRequest();
}else {
    request = new ActiveXObject("Microsoft.XMLHTTP");
}
```

## 数据接口的概念

基于Web的数据接口指的是服务端存储的数据通过一定的编程控制，打造出一个接口编程应用在客户端与服务端之间的通信中，也可以说是根据检测客户端的请求报文来判断接口接收到的数据内容。当用户通过访问此URL地址上的资源并按照此接口的规范填写用户要访问的数据属性时，服务端接收到客户端发送的请求中包含有接口规范的属性数据，那么就会通过接口程序检测用户要访问的资源，最后将资源以JSON的格式返回给客户端显示。

举例说明：例如百度一下网址，输入关键字“Java”，访问百度服务器关于此关键字的内容，地址栏上会显示出 https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=1&tn=baidu&wd=Java 的语句，前面的URL段代表百度服务器的资源位置以及请求体所使用的引擎参数，后面的wd = Java 代表的是用户输入的关键字"Java"，其实这里就是百度提供给用户的一个数据访问接口，通过请求体中对用户输入的关键字进行检测，再在其服务器内部进行提起相关的数据，以JSON的形式返回给客户端解析并显示。

![](ajax-media\QQ截图20190207153309.png)

### GET请求--简单应用

代码示例：

```javascript
/*
 TODO: 访问后端某一JSP/PHP 文件，并将其文件中存储的数据转换为JSON格式返回给Ajax，并将其以DOM形式将数据存储在DOM中，显示在页面上*/
var xhr;
if(window.XMLHttpRequest){
	xhr = new XMLHttpRequest()
}else {
	xhr = new ActiveXObject("Microsoft.XMLHTTP")
}	
xhr.onreadystatechange = function (){
if(this.readyState != 4) return;
	var data = JSON.parse(this.responseText)
	/*在最初的时候，服务器发送过来的数据为字符串形式，没有对象概念，使用JavaScript解析成其对象的时候
//要使用JSON.parse() 函数将发送过来的JSON数据按个对其转换为字面量形式的对象，将其存入一个伪数组中。
如：[{id":1,"name":"A",'age':21},{id":1,"name":"B",'age':21}]*/
	var lis = document.getElementById("Ajax")
	for(var i = 0;i<data.length;i++){
		//转换为一个JSON伪数组之后，就遍历其由JSON格式转换过来的字面量对象并对其属性进行操作
		var li = document.createElement("li")
		li.innerHTML = data[i].name
		li[i].id = data[i].id
		lis.appendChild(li)
		//为每个新增加的DOM标签注册点击事件，并且由于闭包的原因，需要外部将JSON对象中的每个ID属性作为索引用于查找对象
		li.addEventListener('click',function (){
			//每个DOM对象点击产生事件之后又进行一次Ajax访问。
				var li_xhr = new XMLHttpRequest()
				li_xhr.open('GET','users.php?id='+this.id)
				//以URLencoded的方式传递ID参数，服务器根据发送的ID参数找到对应的数据对象
				li_xhr.send()
				li_xhr.onreadystatechange = function (){
				if(this.readyState != 4) return;
					var obj  = JSON.parse(this.responseText)
					alert(obj.age)
				}
			})
		}
	}
xhr.open("GET","users.php",true)
xhr.send(null)
```

### POST请求--简单应用

在使用AJax进行POST请求时，需要注意的是POST请求与GET请求方式的区别。

​	GET请求：将所有parameter参数与地址一起带给服务器，也就是将参数写入请求行，风险较大。

​	POST请求：将所有parameter参数写入到请求体中，风险较小，而既然请求体中的参数内容会有一些变化，也需要告知服务器请求体中的内容是什么类型，所以在使用POST请求的时候，必须设置相应的请求头：

**xhr.setRequestHeader("Content-Type","application/x-www-from-urlencoded");**

**此请求头表示的是，Content-Type：请求体内容类型，x-www-from-urlencoded 类型是自定义的万维网网络组织公认urlencoded格式**。

同时，使用POST请求，代表用户的参数内容都写入请求体，那么在调用send() 方法的时候就需要传入对应的参数体，给服务端解析并处理业务逻辑。

代码示例:

```javascript
<body>
	<div id="tip"></div>
	<div id="main">
		<p>用户名：<input type="text" id="username" /></p>
		<p>密码：&nbsp;&nbsp;&nbsp;<input type="password" id="pwd"  /><span id="show">查看</span></p>
			<button>登录</button>
	</div>
	<script type="text/javascript">
		
		function Ajax(){
			var xhr;
			var Show_div = document.getElementById("tip");
			var main_div = document.getElementById("main");
			var Show_pwd = document.getElementById("show");
			var User_name = document.getElementById("username").value;
			var Pwd = document.getElementById("pwd").value;
			if(window.XMLHttpRequest){
				xhr = new XMLHttpRequest();
			}else {
				xhr = new ActiveXObjet("Microsoft.XMLHTTP");
			}
			
			xhr.open("POST","http://localhost:8080/Ensemble.des.WebApplication/DemoOfAjax_06",true);
			//POST请求
			xhr.setRequestHeader("Content-Type","application/x-www-form-urlencoded");
			//注意：setRequestHeader()方法，必须编写在open()函数之后，send()函数之前，意为，发送请求之后，设置请求体之前先设置请求头。
			//设置POST专有的请求头
			xhr.send("username="+User_name+"&password="+Pwd);
			//向请求体传入参数
			xhr.onreadystatechange = function (){
				if(this.readyState != 4 ){return;}
				var data  =  this.responseText;
				if(this.status==500){
					alert("服务器参数错误");
				}else if(this.status == 200){
					Show_div.style.display = "none";
					alert(data);
				}
			}
		}
		
		document.getElementsByTagName("button")[0].onclick = function (){
			var Show_div = document.getElementById("tip");
			Show_div.style.display = "block";
			Ajax();
		}
		document.getElementsByTagName("span")[0].onclick = function (){
			var Pwd = document.getElementById("pwd");
			Pwd.type = "text";
		}
	</script>
</body>
```

## 同步模式与异步模式

**同步**指的是在代码中，**一个线程只能做一件事，就相当于单线程一样的由上至下的代码执行顺序，即使遇到某个耗时的事件，也会干等着事件结束才会执行接下来的代码**。

**异步**指的是在代码中，**一个线程可以同时做几件事，就好比多线程，当代码执行到可能耗时的事件时，线程并不会等着事件结束而是将耗时的事件交由其他线程管理，继续执行接下来的代码，将整个代码以最快的速度全部执行完毕**。

在Ajax当中，启动同步与异步模式的关键就在于**xhr.send()** 函数，此函数一共有三个参数：send(request,url,async)，**第三个参数表示为是否异步(boolean值)，其决定了Ajax的请求模式是同步或异步，默认为true值【异步模式】，false【同步模式】**。一旦开启同步模式，那么此Ajax请求就会以单线程的形式来完成请求，尽管通信过程中耗时并没有执行代码的时间长，也会等待耗时事件完成。

同时，xhr.send() 作用为发送请求，本身就是一个申请外部资源的事件【耗时】，所以此事件可能会遇到阻塞状态。

同步模式性能会减低很多，影响用户体验，所以不怎么使用。

代码示例：

```javascript
console.time('1')
var xhr = new XMLHttpRequest()
xhr.open("GET","04- 使用JSON练习数据传输.html",true)//异步模式
xhr.send(null);
console.timeEnd('1')
//用时：0.60986328125ms
			
console.time('2')
var xhr_sync = new XMLHttpRequest()
xhr_sync.open("GET","04- 使用JSON练习数据传输.html",false)//同步模式
xhr_sync.send(null);//在此处会遇到阻塞状态，等待结束才会执行接下来的代码。
console.timeEnd('2')
//用时：2: 11.90576171875ms
```

#### 事件注册时间问题

​	在使用send()函数开启同步模式之后，需要注意onreadychange事件的注册时机，由于同步模式下send()函数会造成**阻塞**状态，这时候**如果onreadychange事件注册在send()函数之后，那么此事件在操作的时候根本拿不到状态码，导致此事件不会被触发！**

​	因为当send()函数阻塞所有事物等待此函数结束之后才执行，这时候读取到了注册事件，但是send()函数已经执行完毕，通信过程已经结束，这样事件就拿不到状态码导致不会被触发。

解决方式：**将onreadychange事件注册在send()函数之前，先注册好事件，实时检测send()函数中状态的变化而更好地触发此事件**。

相反，在异步模式下由于send()函数交由其他线程处理，注册事件还是由主线程管理，所以在调用send()函数发送请求的过程中就已经注册好了此事件，这样在send()函数与服务端通信的过程中，onreadychange事件照常在执行，能够不断的监测send()函数中的状态码从而捕获。

代码示例：

​	错误示例：

```javascript
//同步模式
var xhr;
if(window.XMLHttpRequest){
	xhr = new XMLHttpRequest();
}else {
	xhr = new ActiveXObject("Microsoft.XMLHttp")
}
xhr.open("GET","users.php",false)
xhr.send(null)
xhr.onreadystatechange = function (){
	console.log(xhr.readyState)//没有输出，代表此事件不会被触发
}
```

​	正确示例：

```javascript
//同步模式
var xhr;
if(window.XMLHttpRequest){
	xhr = new XMLHttpRequest();
}else {
	xhr = new ActiveXObject("Microsoft.XMLHttp")
}
xhr.open("GET","users.php",false)
xhr.onreadystatechange = function (){
	console.log(xhr.readyState)//提前注册事件，输出4，可以拿到状态码
}
xhr.send(null)


//异步模式
var xhr2;
if(window.XMLHttpRequest){
	xhr2 = new XMLHttpRequest();
}else {
	xhr2 = new ActiveXObject("Microsoft.XMLHttp")
}
xhr2.open("GET","users.php",true)
xhr2.send(null)
xhr2.onreadystatechange = function (){
	console.log(xhr.readyState)//输出4
}
```

## 处理响应数据

### XML

在早期的时候，页面都是使用XML格式来进行样式渲染，虽然由于数据哝余的原因，XML格式已经过时很少用了，但是为了规范，在Ajax中还保留了对XML格式数据的处理方法。

#### xhr.responseXML

此属性是XMLHTTPRequest对象中**专门用于处理服务端返回的XML格式的响应体数据**。

其实浏览器在对XML格式的支持就跟HTML一样，还保留着XML对DOM节点的操作【因为HTML为XML演变而来的】，此属性其实内部解析是一个documentELement对象，浏览器在解析XML格式数据的时候，将其与HTML格式的数据一样的方式解析，对XML格式操作其实就是使用DOM对节点的操作来完成，由于XML格式相当于HTML格式，所以在XML格式中，第一个节点【根节点】就代表着document，可通过此根节点进行节点的操作从而逐步解析出XML格式中的节点数据。如：

XML格式源码

```html
//根节点
<person>
	//子节点
	<name>张三</name>
    <age>21</age>
    <home>湖南</home>
</person>
```
关系：responseXML== document ==根节点
表示为服务器返回的XML数据以DOM节点的形式解析，第一个根节点其实就相当于HTML中的<html> 根节点，所以此根节点在responseXML此属性中表示为document，依靠person此根节点来找出其子节点。

##### 代码示例

前端

```javascript
<script>
			var xhr;
			if(window.XMLHttpRequest){
				xhr = new XMLHttpRequest();
			}else {
				xhr = new ActiveXObject("Microsoft.XMLHttp")
			}
			xhr.open("GET","",true)
			xhr.send(null)
			xhr.onreadystatechange = function(){
				if(this.readyState !=4) return;
				console.log(this.responseXML.documentElement.children[0].innerHTML)
                //document  = 根节点。
                //输出 张三
			console.log(this.responseXML.documentElement.getElementsByTagName("name"))
                //像DOM节点一样操作
			}
</script>
```
后端

原理：直接在后台控制台手动输入XML格式的字符串，因为所有数据其实最终都是字符串，所以在控制台使用Scanner类输入XML格式的数据通过response返回的时候其实是可行的。只不过缺点是必须等待后台人员手动输入数据完毕按下回车返回给客户端。

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		response.setHeader("Content-Type", "application/xml;charset=utf-8");
		StringBuffer buf = new StringBuffer();
		Scanner san = new Scanner(System.in);
		buf.append(san.nextLine());
		response.getWriter().write(buf.toString());
	}
```
一般现在都不使用XML来进行通信之间的数据传输，因为数据哝余太多，导致解析，传输力度较大，但由于XML格式的功能适用性，一般都是将其作为客户端本机桌面应用程序的配置文件使用。

强调：

- 不管是服务端返回的响应数据是JSON还是XML，都只是一种数据协议而已，本质上都是将数据返回给客户端
- 服务端应该按照返回的数据类型设置一个合理的  Content-Type。

### 模板引擎

在Web项目开发当中，通常页面中的数据都是通过不断的与服务端产生通信请求发送数据到客户端，客户端根据数据的格式，使用DOM操作节点然后经过CSS渲染最终将数据美好的展现在页面上，但这也导致了一个问题，如果服务端返回的数据比较庞大，那么对于DOM节点的操作就会很复杂且重复，工作量比较大，所以为了简便数据渲染的步骤，提供了一种专门便于数据渲染开发的引擎。【数据渲染到页面其实就是将服务器的返回数据编写到指定标签中更新】如：

- [ ] artTemplate : https://aui.github.io/art-template/ 

  这个模板引擎是国内开发出的一款数据渲染引擎，通过事先定义一个模板，将数据的编写格式定义好之后，只需要通过其中的API操作就可以动态的将数据实时的编写入DOM标签中并渲染。就好比JSP中的EL表达式，不同的是：此引擎是事先自定义一个模板规范，规定数据的写入方式与格式；而EL表达式是符合某种统一标准让程序员按照此标准书写格式。

## Ajax请求操作的封装

### 基本封装

Ajax的请求操作过程主要是运行一些函数体，那么为了安全性起见以及完善Ajax请求操作的功能性，可以将Ajax的请求操作封装到一个具体的函数体中，并对外暴露出一些参数用于兼容AJax操作中所需要的实际参数。

代码示例:

```javascript
function ajax(method,url,parames，Done){
    method = method.toUpperCase()//兼容用户输入"post"/"get"
    
    //如果用户输入的参数是一个对象类型，那么就使用for循环遍历此对象中的属性，依次通过键获取指定的属性值
    if(typeof parames === "object"){
        var paraArr = []  //定义一个用于存储最后解析出来的字符串数据的数组
        for(var key in parames ){
            var value  = parames[key]  //依靠键取出值
            paraArr.push(key + '=' + value)  //通过字符串拼接： key = value 存储到数组中
        }
        parames = paraArr.join('&')  
        //再使用join() 函数将，每个元素位置的参数连接起来，形成： key = value & key2 = value2
    }
    //兼容处理
    var xhr = window.XMLHttpRequest?new XMLHttpRequest : new ActiveXObject("Microsoft.Http")
    
    if(method === "GET"){
      url += "?"+parames
        //对GET请求处理，由于GET请求有可能会加入参数，所以如果为method="GET"，那么代表用户有可能会输入接口参数，可以使用urlencoed格式对其进行规范处理。? 表示	资源+参数连接
    }
    
    xhr.open(method,url,true);
    var data = null
    if(method === "POST"){
       xhr.setRequestHeader("Content-Type","application/x-www-form-urlencoded")
        data = parames
        //对POST请求处理，如果method=”POST“，那么就一定要设置对应的请求头
        //data表示为请求体，如果method!="POST" ，那么为GET请求，send()函数可以不传入请求体，否则要将data的内容设置为用户传入的parames 请求体内容。
    }
    //parames 在GET请求表示urlencoded 参数。在POST请求表示请求体。
    xhr.send(data);
   
    xhr.onreadystatechange = function (){
        if(this.readyState != 4) return;
      // console.log(this.responseText)
        /*注意：在实现封装的过程中，不能主观的认为，要将响应的数据输出到控制台上，而是由调用者决定最终获取到的结果该怎么处理。所以，这里可以运用回调函数的概念，来通过函数之间的功能传递实现调用者决定封装体的代码中的数据该如何处理【当然，封装体中的代码也要对外配合，不自己决定如何处理，只提供数据】。简单理解就是封装者只实现对数据获取的功能并提供数据，而调用者则决定数据的处理方式，而处理方式就是通过回调函数的方式来告诉封装者。
        */
        Done(this.responseText)
        //执行到Done()函数，此函数设置参数为响应体
    }
}

ajax("GET","lib/time","id=2",function (res){
    console.log(res)
    //当封装体调用到此函数时，可以通过传参的形式访问到封装体中获取到的数据，然后在此处调用者决定该如何处理数据。
})
ajax("POST","lib/time","name=Gson&age=13")
```

以上是最基本的封装处理，其实原理就是将一些可变的必要参数暴露出来，让用户调用函数的时候自定义设置参数体并进行AJax请求操作。

### 回调函数的概念

​	回调函数指的就是**将函数看做是一件事情，函数体中的代码书写的过程就是事情的逻辑实现**。

调用者编写函数A中的相关逻辑处理，然后将函数A【调用者】作为参数传递给函数B【封装者】【其中，函数A中的逻辑处理是针对于函数B中的某个对象/数据】，**在函数B中调用函数A ，此时引擎指针指向函数A，执行函数A中的逻辑处理，函数A中可以访问到函数B中的数据并直接进行处理**。在此过程中，就是封装者封装一个可以实现某个特定功能的函数B并将数据保留并对外提供一个接口可以让其他用户传递函数进来处理这个保留的数据，调用者编写处理数据逻辑的函数A，传递给函数B，在函数B的作用域中访问特定数据，然后在函数A的作用域中按照调用者的意愿处理此数据。

​	在有些时候，回调函数的作用会比return 语句重要，return语句可以直接将数据返回或者进行其他处理，但是必须是要等此函数执行完毕有结果才能返回，而如果此时采用异步的操作，使用回调函数，让回调函数来操作结果，函数照样执行的同时结果交由另一个函数处理，这样数据处理的效率会比较高效。

​	传统函数以参数形式输入数据，并且使用返回语句返回值。**理论上，在函数结尾处有一个return返回语句，结构上就是：一个输入点和一个输出点。这比较容易理解，函数本质上就是输入和输出之间实现过程的映射**。

但是，**当函数的实现过程非常漫长，你是选择等待函数完成处理，还是使用回调函数进行异步处理呢？这种情况下，使用回调函数变得至关重要**，例如：AJAX请求。若是使用回调函数进行处理，代码就可以继续进行其他任务，而无需空等。实际开发中，经常在javascript中使用异步调用，甚至在这里强烈推荐使用！

​	**而回调函数其实也是在运用闭包以及作用域串联的概念，函数A作为参数传递给另一个函数B访问其中的变量，使得函数B的作用域保存下来之后让变量的生命周期延给予函数A访问并操作**。

​	而由此可以得知，回调函数最大的作用在于**可以在一个函数的执行完毕之前异步地执行其他事物，因为js代码会至上而下一条线执行下去，但是有时候我们需要等到一个操作结束之后再进行下一个操作，这时候就需要用到回调函数**。 如以下例子：

```javascript
var sm = 321
function ajax (callback){
   var xhr = window.XMLhttpRequest? new XMLHttpRequest : window.ActiveXObject?new ActiveXObject("Microsoft.XMLHttp"):undefined
   xhr.open("GET","lib/time",true)
   xhr.onreadystatechange = function (){
       if(this.readyState == 4 && this.status == 200){
            callback(this.responseText)  //responseText = 123
       }else {
           return;
       }
    }
   xhr.send()
    //可以不必等待此函数执行完毕再执行call() 函数，而是来两个函数一同 异步执行。
    ...
}
function call(res) {
    console.log(res)	//第2输出  123
}
console.log(sm)	//最先输出321
```

# jQuery的Ajax

在jQuery中，也针对于Ajax进行了一整套的技术方案封装，便于开发者使用。

## $.ajax()

此函数是jQuery中对于Ajax的底层接口，此函数提供了对AJax的请求功能的操作，并且通过传递一个对象，对象中存储的属性对应函数中设定的属性来完成全部操作。

还有其他例如`$.ajaxSetup()`【设置默认参数】，等函数都是以此$.ajax(url,[setting]);函数为底层接口实现的。

```javascript
$.ajax() 函数其实是jQuery对于原生JavaScript中的与浏览器XMLHTTPRequest对象进行ajax请求过程中的一些具体封装，主要目的是为了让用户使用JavaScript操作浏览器网络接口XMLHTTPRequest对象的时候代码能够更加简洁，操作目的能够更加明确，而由此之上，jQuery还提供了一些更加明确的ajax操作过程，如$.get()/ $.post() 等函数也是基于$.ajax()函数对于请求方式的不同而明确地制定的不同操作方式。
```

原理如图：

![](ajax-media\jQuery中的AJax对于原生JS的Ajax操作过程的升华.png)

jQuery 提供的Ajax请求操作，主要有两种底层方式，两者的区别只是参数的不同而已。如下：

### $.ajax(url,[setting])

方式一：

```javascript
格式：$.ajax(url,[setting])
```

```javascript
$.ajax("lib/time",{
    type:"GET",
    success : function (res){
        console.log(res)	
    }
})
```

### $.ajax({[setting]})

方式二：

```javascript
格式：$.ajax({//用户自定义对象，底层ajax()代码会根据此对象中符合的属性来进行相对应的操作})
```

```javascript
$.ajax({
    url:"lib/time",
    type:"GET",
    success : function (res){
        //res 代表服务端返回的响应体数据，此对象会根据响应体的类型而转换相应的类型到客户端。
        console.log(res)	
    }
})
```

此方式利用将AJax请求过程中所涉及到的url地址，请求方式以及回调函数等参数都以键值对的形式作为一个对象的属性并传送给jQuery源代码的函数中进行使用，jQuery$.ajax()函数源代码通过获取到用户传递过来的自定义对象中的属性来进行Ajax请求。

而既然需要抽取自定义对象中的指定属性来进行对应的实参使用，那么实参名就必须与`$.ajax源代码中使用到的变量名相同，所以jQuery`规定了用户在使用$.ajax() 函数进行传递自定义对象的时候要遵循设置与源代码变量名相同的原则。

### $.ajax()自定义对象参数名规范

| 参数名     | 描述                                                         | 案例                                                         |
| ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| url        | 设置ajax请求发送的后端资源目标地址                           | url:"http://Ensemble.des.WebApplication/time"                |
| type       | 设置请求方式，参数：GET / POST                               | type:"post"                                                  |
| data       | 设置请求体中的参数内容                                       | data:{id:1,name:zhangsan}                                    |
| dataType   | 设置服务端发送过来的响应体内容的数据类型。                       需要注意的是，一旦客户端设置了dataType属性指定请求体的数据类型，那么就不必关心服务端返回的Content-Type响应数据类型了，因为如果客户端没有设置dataType 属性，那么success函数中会自动检测服务端返回的响应数据类型从而转换为相应的数据类型，而如果假设客户端设置了dataType: json  客户端会主观的认为服务端返回的响应数据类型就是json,从而将其转换为json对象。 | dataType:"json/xml"                                          |
| beforeSend | 在所有ajax请求发送之前【open,send 函数执行之前】执行的回调函数，readyState 请求状态码为0 | brforeSend:function(xhr){...}                                |
| success    | 当请求过程成功【状态码为200】时，才会调用的回调函数。        | success:function (res){...} **res:代表服务端返回的响应数据，会将响应体内容自动转换为指定数据类型** |
| error      | 当请求过程中发生意外导致【状态码为404,502等，不为200时】错误时，才会调用的回调函数。 | error:function (xhr){...}                                    |
| complete   | 不论请求过程成功或失败，只要当请求过程整体完成时，就会执行的回调函数【由于整个请求过程中不论是成功或失败都还需要一些逻辑处理，所以交由此函数来完成】 | complete:function (xhr){...}                                   xhr 表示的是XMLHTTPRequest对象，其中包含了Ajax操作过程中的所有内容 |

代码示例：

```javascript
<html>
<head>
<meta http-equiv="Content-Type" content="application/json; charset=utf-8">
<title>07-jQuery-ajax简单应用</title>
</head>
<script
  src="https://code.jquery.com/jquery-1.12.4.js"
  integrity="sha256-Qw82+bXyGq6MydymqBxNPYTaUXXq7c8v3CwiYwLLNXU="
  crossorigin="anonymous"></script>

<body>
	<script>
			$.ajax({
				type:"post",
				url:"http://localhost:8080/Ensemble.des.WebApplication/jQuery_ajax",
				async:true,
				dataType:"json",
				beforeSend:function (xhr){
					console.log("初始化成功")
				},
				success:function (res){
					console.log(res)
					/*需要注意的是，res代表的是服务端返回的响应体数据，如果将响应体数据与字符串相连接，
					那么客户端检测时会认为其实一个字符串， 则success:函数不会对响应体数据进行数据类型的转换，要将其单独放出让其进行自动转换*/
				},
				error :function (xhr){
					console.log("404")
				},
				complete:function (xhr){
					console.log("请求过程完成")
				}
			});
	</script>
</body>
</html>
```

## AJax的快捷方法

jQuery在$.ajax() 此函数中，根据用户设定的请求方式的不同分别抽取出不同的操作方式并将其各自封装到不同的函数中，以提供给用户使用，以下快捷方法也都是以.ajax()函数为底层实现的操作过程，在开发中也是使用最频繁的两个函数。

#### $.get()

```javascript
格式：$.get(url,parames,,function(){...})
```

代码示例：

```javascript
$.get("Ensemble.des.WebApplication/jQuery_ajax",{id:1},function (res){
    console.log(res)
})
```

#### $.post()

```javascript
格式：$.post(url,parames,,function(){...})
```

代码示例：

```javascript
$.post("Ensemble.des.WebApplication/jQuery_ajax",{id:2},function (res){
    console.log(res)
})
```

$.get()/$.post() 两个ajax操作函数的区别就在于请求方式的不同而已，所有的逻辑操作都是相同的，而且function(res){} 回调函数相当于$.ajax()中的 success() 函数，只有当请求成功的时候才会执行，否则不执行。

​	注意：在使用这两个函数进行数据类型检测的时候，是依据服务端设置的ContentType属性而返回的响应数据类型而设置其接收的数据类型，由此可以得知，在使用以上两个函数时，服务端必须设置响应体的ContentType属性。

#### $.getJSON()

```javascript
格式：$.getJSON(url,parames,,function(){...})
```

代码示例：

```javascript
$.getJSON("Ensemble.des.WebApplication/jQuery_ajax",{id:3},function (res){
    console.log(res)
})
```

**作用：getJSON()此函数的特别之处在于，无论服务端返回的数据是什么类型的数据，此函数都会将响应体数据类型自动转换为json格式。**

**注意：getJSON 可能会由于返回的JSON格式不正确导致不执行回调函数，所以尽量少使用getJSON ,**
          **另外，由于浏览器对于链接的缓存机制，同一链接短时间内不会进行请求，所以最好在器URL地址后面添加一个随机数表示不同地址**

#### $.getScript()

```javascript
格式：$.getScript(url,callback)
```

代码示例：

```javascript
$.getScript("Ensemble.des.WebApplication/code/js/index.js",function (){
    console.log("载入成功")
})
```

**作用：通过HTTP GET的请求方式，向服务端进行一次AJax请求，并通过给定的url 地址获取到指定的JS 文件，并载入到当前的源页面当中执行，不过如果要远程载入JS文件，一般都需要通过延迟函数定时获取。**

## 异步更新页面【pjax】

​	在以往，没有出现异步更新技术之前，用户访问每一次网站都是访问一次刷新一次并获取其网站所需要的资源，尽管有些网站资源相同仅仅只是页面中部分内容不同而已，但还是一样的要获取到其所需的所有资源，这往往造成了多个资源的重复获取，会大大降低页面性能以及用户体验，所以为了更加节省资源的消耗，Ajax技术中出现了异步更新页面的技术，也被称为**pjax【配件】**。

```javascript
异步更新页面其实就是指在不刷新整体源页面的前提下,通过技术向服务端获取到指定的HTML文档，通过DOM技术获取到某个标签节点对象中的内容返回给客户端，再由Ajax通过DOM程序将获取到的实时内容编写入需要更新内容的源页面DOM标签中，从而实现源页面中指定部分内容的更新，尽可能少的获取资源。
```

### $("selector").load()方法

作用：此方法能在不刷新页面的同时，内部向服务端进行一次网络请求，根据用户给定的参数内容在获取到的HTML文档中筛选出指定的DOM内容插入源页面中，实现异步更新。

```jquery
语法：$('').load(url,[data],[callback])
```

参数：

| 参数            | 描述                                                         |
| --------------- | ------------------------------------------------------------ |
| **url**         | 需要获取并载入的HTML文档地址                                 |
| **data**        | 发送到服务端的 key / value 键值对数据。1.3版本可接受一个字符串【非 key / value 数据】【注意：当load方法转换为POST方式时，服务端必须设置相应的ContentType属性，否则服务端并不能检测出load方法发送的POST参数数据类型，而返回500错误】 |
| [**CallBack** ] | 载入成功时的回调函数，【无论Ajax请求是否成功，只要当请求完成(complete)后，回调函数(callback)就被触发】 |

概述：

需要注意的是：此方法默认为GET请求方式，如果附加参数 [data] 会自动转换为 POST方式。除此之外，在获取到指定某个地址的HTML文档时，可以通过DOM选择器来筛选出指定的HTML代码插入。

语法：url #main > .li  表示为获取到url 地址中的HTML文档后直接获取到#main 下的 li 标签中的内容。

哪个标签调用load方法，对应的标签内容会被替换为异步获取到的标签内容。

代码示例：

```javascript
	<script src="https://code.jquery.com/jquery-1.12.4.js"
  integrity="sha256-Qw82+bXyGq6MydymqBxNPYTaUXXq7c8v3CwiYwLLNXU="
  crossorigin="anonymous"></script>
	<body>
		<div id="main">
			<button>远程获取HTML文件</button>
			<div id="ad"></div>
		</div>
		<script>
			$(function (){
				$("#main").on("click",function (res){
					$(this).parent().load("../1.php #main > #span")
					// 按钮的父元素：div 调用了load() 方法，此元素中的内容会被替换为 ../1.html #main > #span 标签中的内容
                    /*
                    原理：
                    当按钮点击之后，button > div 调用了 load() 方法，内部进行一次Ajax请求，访问并获取到1.html 文档，并通过DOM选择器筛选出1.html文档中#main > #span 的对应元素中的内容，并将其替换为button > div  中的内容，而由此 div 中的内容实现异步更新。
                    */
					return false;
				})
			})
		</script>
	</body>
```

**其实load方法的实现原理，内部也是在使用Ajax的请求过程，只不过用户不可见，只对外暴露了一个load()方法以及参数而已。**

## 全局Ajax事件处理器

### 简述

​	在真实开发当中，每个页面可能会出现多个Ajax请求，而每个Ajax请求过程当中都将每个成功/失败等状态划分为complete，success，error等函数来进行相关的逻辑处理，但是如果一个页面中每个Ajax请求操作的时候，有几个状态的回调函数处理的都是同一个逻辑事件，那么这难免会出现大量的代码哝余，从而导致资源消耗，性能降低。

​	举例：当某个页面用户点击了某个链接，触发了Ajax请求，这时候beforeSend函数被触发，需要让用户知道正在进行Ajax请求，做出正在加载中...的提示，以及complete函数在请求完成加载完页面之后让用户知道请求已经完毕，如果这一系列操作在此页面中的每个AJax请求过程中都会被触发，那么就会有多个相同的功能在不同的代码域中编写，造成代码哝余。

而为了解决此问题，jQuery出现了，”全局事件处理函数 “ 这一概念。此概念指的是，在HTML【document】文档中注册一个全局事件，将多个AJax请求过程中所触发事件中的相同内容，抽取出来划分到其中，只要当对应的事件触发就到此处提取逻辑处理内容，这样节省了大量的代码编写。

简单理解就是：将每个局部区域的Ajax请求函数中的每个状态对应的回调函数都提升为全局事件。

**注意：全局事件绝对不会被跨域（cross-domain）脚本或 JSONP 请求触发。**

以下函数就对应着Ajax请求过程中每个状态将要触发的事件：

### 全局事件

把每个.ajax() 函数看作为一个局部区域，每个局域区域都有对应的Ajax请求过程中状态发生改变所触发的事件，如success，而全局事件处理器就是家那个每个.ajax() 局部区域中的每个对应事件都提升到全局区域当中，这样每个.ajax() 函数局部区域就不用编写对应的状态事件了。

| 全局事件                            | 描述                                                         |
| ----------------------------------- | ------------------------------------------------------------ |
| **$(document).ajaxStart()**【常用】 | 当此HTML文档中的Ajax请求刚开始时执行的事件。                 |
| **$(document).ajaxStop()**【常用】  | 当此HTML文档中的Ajax请求过程结束时执行的事件。               |
| $(document).ajaxSuccess()           | 绑定一个函数当 Ajax 请求成功完成时执行。 对应 .ajax() : success |
| $(document).ajaxError()             | Ajax请求出错时注册一个回调处理函数 。 对应 .ajax() : error   |
| $(document).ajaxComplete()          | 当Ajax请求完成后注册一个回调函数 。  对应 .ajax() :  complete |
| $(document).ajaxSend()              | 在Ajax请求发送之前绑定一个要执行的函数 。  对应 .ajax() : beforeSend |

代码示例：

```javascript
		$(document).ajaxStart(function (){
				$("#loading").fadeIn()
    //在此HTML文档中注册一个全局事件，当此文档中触发了Ajax请求就会触发此事件。以下同理
			}).ajaxStop(function (){
				$("#loading").fadeOut()
			}).ajaxError(function (){
				$("#loading").text("哦豁，出错了")
			})
			$(function (){
				$("#ajax").on("click",function (){
					$.post("load-Test.html")
				})
			})
			$(function (){
				$("#ajax").on("click",function (){
					$.post("load-Tes2t.html")
				})
			})
...
```

对比

```javascript
		$.ajax({
			type:"post",
			url:"",
			async:true,
			data:{id:1,name:'zhangsan'},
			dataType:"json",
			beforeSend:function (xhr){
				console.log("初始化成功")
			},
			success:function (res){
				console.log("响应数据")
				console.log($.JSObject(res))
				
			},
			error :function (xhr){
				console.log("404错误")
			},
			complete:function (xhr){
				console.log("请求过程完成")
			}
		});
		$.ajax({
			type:"post",
			url:"",
			async:true,
			data:{id:1,name:'zhangsan'},
    		dataType:"json",
			beforeSend:function (xhr){
        		console.log("初始化成功")
			},
			success:function (res){
				console.log("响应数据")
				console.log($.JSObject(res))		
			},
			error :function (xhr){
				console.log("404错误")
			},
			complete:function (xhr){
				console.log("请求过程完成")
			}
		});
....
```

由以上代码对比，可以发现，将每个.ajax() 请求过程中的每个状态事件都提升为全局函数，每个.ajax() 函数就必须再写类似于success:function (res) 的这样的代码了。

### Nprogress库

此为一个比较友好的JavaScript库，主要提供的功能就是配合Ajax请求实现页面**进度条**的显示以及操作。

使用：

使用Nprogress库为页面编写进度条的功能只需要将其对应的js以及css文件加入项目中引入使用即可。

代码库下载地址：http://ricostacruz.com/nprogress/

代码示例：

```javascript
<script src="https://code.jquery.com/jquery-1.12.4.js"
  integrity="sha256-Qw82+bXyGq6MydymqBxNPYTaUXXq7c8v3CwiYwLLNXU="
  crossorigin="anonymous"></script>
    <link rel="stylesheet" href="../css/nprogress.css" />
  <script src="../js/nprogress.js"></script>
	</head>
	<body>
		<button id="ajax">Ajax请求</button>
		<div id="loading"></div>
		<script>
			$(document).ajaxStart(function (){
				NProgress.start()//开始进度条
				//在此HTML文档中注册一个全局事件，当此文档中触发了Ajax请求就会触发此事件。以下同理
			}).ajaxStop(function (){
				NProgress.done()//结束进度条
			}).ajaxError(function (){
				NProgress.inc()//加快进度条
			})
			$(function (){
				$("#ajax").on("click",function (){
					$.post("load-Test.html")
				})
			})
		</script>
	</body>
```

# Ajax2.0

Ajax2.0 最大的区别就在于，ajax 表单的数据提交可以通过 `FromData` 对象来完成，使得代码更简洁。

## FormData 对象

此对象主要用于将表单数据编译成键值对，便于 `XMLHttpRequest` 对象来**异步**发送数据，但也可以用来发送独立于表单的其他键值对数据。说白了，`FormData` 对象内部就是一个存储了表单键值对数据的**数组**列表。

如果表单`enctype`  属性设置为 `multiparty/form-data` ，则会使用表单默认的 `submit()` 方法来发送数据，从而实现同样效果。

- `FormData` 对象的出现主要是可以限制表单自己**同步**提交，防止页面实时刷新一直等待后台响应，同时辅助 `XMLHttpRequest` 对象进行表单的异步提交流程控制，从而提高用户的体验。

构造函数 `FormData()`，通过使用 `new ` 的形式创建一个 `空` 的 `FormData` 对象：

```javascript
let formdata = new FormData()
```

想要让 `FormData` 对象来实现表单数据的提交，有两种方式：

- 直接将 `form` 表单作为 JavaScript 对象传入 `FormData` 对象构造函数中进行初始化。并借助`XMLHttpRequest` 对象来完成异步表单提交。

示例：

#### 原生 `xhr` 实现

HTML 表单：

```html
<form action="http://localhost:3000/" method="POST">
    用户名 : <input type="text" name="username" id=""><br>
    密码： <input type="password" name="pwd" id=""><br>
    <input type="file" name="filename" id=""><br>
    <input type="submit" value="提交">
</form>
```

`FormData` 对象结合 `XMLHTTPRequest ` 对象实现异步表单请求：

```javascript
<script>
   window.onload = function () {
		let form = document.querySelector('form')
        form.onsubmit = function (e) {//注册表单提交事件
          e.preventDefault()//阻止默认行为

         let formData = new FormData(form) 
         //初始化 form 表单为 FormData 对象，内部将 form 表单的所有子元素成员添加到数组列表中。

         let xhr = new XMLHttpRequest()
   //form 以对象的形式传入它拥有的属性 method 提交方式，action 提交值，enctype 表单内容类型等属性。
         xhr.open(form.method, form.action, true)
            
         //将 格式化后的 FormData 对象作为 请求参数传入 `xhr.send()` 方法中。
      //FormData 对象内部会自动将内部存储的表单子成员以适合的格式传入给 xhr 对象，以请求异步数据
         xhr.send(formData)
         console.log(form.method, form.action) //post  http://localhost:3000/
         xhr.onreadystatechange = function () {
            if (this.readyState == 4) {
               if (this.status == 200) {
                  console.log('成功')
               } else {
                  console.log('失败')
               }
            }
         }
      }
   }
</script>
```

后台 Node.js 监听表单数据提交【包括文件上传】：

```javascript
const http = require('http')
const multiparty = require('multiparty')

http.createServer((req,res)=> {
    //初始化 multiparty 对象，同时定义表单文件上传的存储位置。
    let form =new multiparty.Form({
        uploadDir : '../upload/'
    })

    form.parse(req)// 解析 `request` 请求对象中的数据
    
    //监听普通数据的表单提交
    form.on('field',(name,value)=> {
        console.log('field:',name,value)
    }) 

    //监听文件数据上传的表单提交
    form.on('file',(name,value)=> {
        console.log('file:',name,value)
    })

    //监听资源关闭事件
    form.on('close',()=> {
        console.log('OK')
    })
    
    //跨域头
    res.setHeader('Access-Control-Allow-Origin','*')
    res.end()
}).listen(3000,()=> console.log('running....'))
```

#### jQuery 实现

 jQuery  实现 `FromData` 的表单提交：

需要注意：

​	由于 `FormData` 初始化后的数据可以直接进行提交，不需要二次格式化。但 jQuery 内部会自认为将传入到 `data` 属性的请求参数数据，以它认为合理的格式处理。同时会自行篡改它认为合理的 `Content-Type` 属性，这时候就会导致内部报错。所以需要 为`$.ajax` 加上以下两个属性：

- `processData `：禁止 jQuery 内部对 FormData 对象数据的二次格式化
- `contentType` ：禁止 jQuery 内部篡改 Content-Type 属性。

加了以上两个属性之后，就可以正常发送请求了。示例：

```javascript
$(function (){
   $('form').on('submit',function (e){
        e.preventDefault()
        let fromData = new FormData(this)
        $.ajax({
           url : this.action,
           method : this.method,
           data : fromData,
           processData : false, // 禁止 jQuery 内部对 FormData 对象数据的二次格式化
           contentType : false //禁止 jQuery 内部篡改 Content-Type 属性。
        })
        .then(res=> {
           console.log(res)
        },err=> console.log(err))
   })
})
```

### 构建 `FormData` 表单对象

从零开始构建一个 `FormData` 表单对象，通过动态添加表单成员来丰富表单。这是另一种 `FormData`对象提交表单数据的实现方式。

前面提到，`FormData` 内部其实是一个存储了 表单成员的数组列表，`FormData` 对象内部以键值对的形式初始化表单的数据并添加到某个队列列表中。它其实是一个数组。拥有对表单成员的 `增删改查`操作。

注意：`FormData` 对象内部的成员主要有三种：`Blob`、`File`、`String`，如果成员类型不是 `Blob`，`File` ，则会自动转换为 `String` 类型。

- 一个 **Blob**对象表示一个不可变的, 原始数据的类似文件对象。
  - Blob表示的数据不一定是一个JavaScript原生格式。 `File`接口基于Blob，继承 blob功能并将其扩展为支持用户系统上的文件。

如图：

![](ajax-media/FormData对象结构.png)

#### 方法

##### 增加

- `append(key,value)` ：以 `key , value `的形式在当前初始化的 `FormData` 表单队列中**末尾处**添加一个表单成员。
  - key ：表单子控件的 `name` 属性
  - value ：表单子控件的 `value` 值，如果是 `file` 文件提交控件，则是 `files`文件列表。

##### 删除

- `delete(key) `：通过指定`key` 键删除对应的表单成员。这个 `key` 通常指表单控件的 `name`  属性。

##### 遍历

- `entries() ` ： 以 `key : value `的形式遍历出当前 `FormData` 对象的表单成员队列。
- `forEach(item)` ： 遍历出当前 `FormData` 对象内部表单成员队列中每个表单成员的 `value` 值。
- `keys()` ：遍历当前 `FormData` 对象内部表单成员队列中每个表单成员的 `key`值。
- `values()`：遍历当前 `FormData` 对象内部表单成员队列中每个表单成员的 `value` 值。

##### 获取

- `get(key)` ：获取指定 `key` 键指定的表单成员。
- `getAll()` ： 获取当前 `FormData` 对象内部表单成员队列的所有表单成员。

##### 设置

- `set(key,value)`：设置某个 `key【name属性】` 指定的成员的值为传入的 `value` 值

##### 检索

- `has(key)`：判断当前 `FormData` 表单队列中是否包含某个 `key` 对应的子成员【name 属性】。

> 以上所有方法其实就是基于 Array 接口的部分 API 实现。

通过以上方法，可以动态的实现一个表单的数据，并配合`XMLHttpRequest` 对象进行异步提交。

示例：

```javascript
document.querySelector('input[type=button]').onclick = function (){

   let formData = new FormData()

   //动态添加表单成员数据列表
   formData.append('username',document.querySelector('#username').value)
   formData.append('pwd',document.querySelector('#pwd').value)
   formData.append('files',document.querySelector('#files').files[0])

   let xhr = new XMLHttpRequest()
   xhr.open('POST','http://localhost:3000/',true)
   xhr.send(formData)
}
```



# 跨域

### 相关概念

跨域指的是，在不同源地址上的两个网站互相进行网络交互【AJax操作】，而此Ajax请求被称为**跨域请求**。

所谓同源指的是**协议，域名，端口**完全相同，这是一个网站的构成主体。如果两个页面之间的协议，域名，端口都相同，则两个页面视为同源，否则，视为不同源。

例如：

http://Ensemble.des.ad:8080/doc/index.html

https://Ensemble.des.ad:8020/doc/index.html

以上两个网站之间的关系为： 协议不同，域名相同，端口不同。视为不同源。

其中

- http/https 为双方网站遵循的网络传输协议
- Ensemble.des.ad  为两个网站在网络服务端上对应的域名
- 8080 : 为两个网站所提供的外部访问端口
- 其后为页面的具体位置

而在浏览器安全机制中，出于对每个网站页面的资源保护，制定出了**同源策略【SOP】**。

同源策略指的是**当两个页面之间的协议，域名，端口其中之一某个部分不同源时，则默认不允许两者之间进行Ajax请求操作，目的是为了保护被请求一方的网址的资源不被侵犯，只有当协议，域名，端口都相同时才能进行Ajax请求**。

实现原理：

​	**其实同源策略并不是规定两个网站不能进行Ajax请求相互操作，双方可以进行Ajax请求并且访问可以成功，但是浏览器会将此访问过程所产生的response响应体数据拦截，不被另一方所获取**。



### 解决方案

在常规情况下，其实并不能通过官方的规范语言，例如：JS，HTML，CSS等语言进行跨域请求，因为浏览器已经限制了响应数据的拦截。但是可以通过编写一些方案，技巧来实现跨域请求。

跨域请求的核心目的就是一个网站对另一个不同源的网站进行访问并获取到其数据，总结目标就是：将请求发送过去，将结果接收过来。

​	在常规的HTML标签中，例如：img link script iframe 等标签都可以进行表面上的跨域请求，能够拿到不同源网站的数据编写入HTML文档中，但是并不能通过代码的形式来获取以及控制其结果，也就是说虽然img等标签能够进行跨域请求，但是其返回的响应数据根本不能被我们所操控，因为在客户端获取到响应数据的同时，已经被浏览器所解析成对应的数据，比如img标签跨域请求其他网址的图片， 服务端返回图片数据，浏览器检测到服务端返回的数据为图片，且请求的对象为img标签，直接将其解析并渲染到页面上显示。但是 虽然结果已经被浏览器给拿去解析了，但是这些标签却可以进行跨域请求而不导致报错，这代表可以通过一些手段来改变获取结果的方式。可以通过JSONP的方式来完成。

### JSONP概念

JSONP， 全称为 JSON with Padding 。 这是一种可以解决跨域请求的方案。

原理：

​	由于 script img 等标签能够跨域请求并获取到不同源网站的数据结果，但是常规情况下并不能操控结果。这些标签的定义就是，访问服务端的某个文档，然后将其按照HTML5的规范进行相应的解析显示在页面上，例如script标签链入外部JS文件的过程就是将外部JS文件导入进当前页面并执行。

​	这表明，这些标签能访问服务端返回的数据，先不管返回的数据能不能直接获取到并操控它，只要是想要的数据即可。那么就让服务端与客户端之间配合，客户端事先定义好函数，然后让客户端借助` script `标签 访问服务端事先定义好的PHP文件，在真实开发中，PHP中返回的真实数据为json 格式，但是在最后传输会客户端的时候，利用字符串拼接将其改变为` foo({id:300})` 类似的字符串返回给客户端。客户端获取到此数据之后，利用 `script` 标签的特性，会将其当成为 JavaScript脚本执行，这样服务端返回的字符串数据与客户端事先定义好的函数名相同，会被直接执行，而在此函数中做出逻辑处理，直接将真实的数据结果取得。

实现过程如图：

![](ajax-media\JSONP实现原理过程.png)

简单理解：JSONP 其实就是  `<script>` 标签引起的跨域请求，`<script>` 标签由于是浏览器允许的标签，可以进行跨域请求，所以在 `<script>` 标签中定义响应数据的处理业务，后台请求到数据之后，根据数据执行相应的函数体。

### JSONP封装示例

前端

```javascript
	<script type="text/javascript" src="../jQuery/jquery-3.3.1.js" ></script>
	<body>
		<script>
			
			/*封装JSONP跨域请求过程*/
			function jsonp(url,params,callback){
				/*解析用户传入的自定义参数*/
				if(typeof params === 'object'){
					var tempArr = []
					for(var key in params){
						var value = params[key]
						tempArr.push(key + '=' + value)
					}
					params = tempArr.join('&')
				}
				/*随机产生函数名*/
				var func_name = "jsonp_" + Date.now() + Math.random().toString().substr(2)
		//func_name 代表的是随机产生的函数名，用于告诉服务端返回的函数名是什么，好用于客户端接收到JS函数包含的JSON数据之后直接调用
				
				/*使用script标记进行JSONP跨域请求*/				
				var script   = document.createElement("script")
				/*连带着随机函数名以及用户自定义参数以GTE方式请求访问服务端，服务端可通过用户自定义参数筛选出指定JSON数据，并依据
				 传递过去的随机函数名，返回正确的函数名，给予客户端后期调用*/
				script.src = url + '?' + params + '&' + func_name
				document.body.appendChild(script)
				
				/*客户端接收到服务端返回的带有随机函数名包含的JSON数据之后，在此执行此JS脚本*/
				/*window[func_name]指的是获取到全局变量func_name,并将其设置为 function函数类型，可以将window对象理解为一个伪数组
				 其中所有的全局变量，函数都是其元素之一*/
				
				
				window[func_name] = function (data){
					callback(data)
					//对外暴露一个用户的回调函数，由用户来指定获取到的响应数据该如何处理
					
					delete window[func_name]
					document.body.removeChild(script)
					//每次JSONP请求完毕，获取到响应数据并执行完毕之后，就将这些产生的随机函数删除，以免占用空间
				}
			}
			//通过 script 标记进行跨域请求
			/**
			 * 在同一个页面当中，可能存在有多个JSONP请求，这代表着，不仅仅只定义一个JSONP的回调函数，
			 * 而为了防止服务端返回的JS脚本中所存在的函数名与自定义回调函数的函数名冲突。可以通过随机数来创建函数名，
			 * 并将客户端自定义的随机回调函数名通过urlencode参数的方式发送给服务端。
			 * 需要注意的是：由于客户端发送JSONP请求之后，服务端返回的是JavaScript脚本，
			 * 所以要将其Content-Type 设置为application/javascript
			 * 将函数名通过GET参数的形式发送给服务端，这样服务端就能判断出客户端是否为JSONP请求，如果能够获取到GET请求后的
			 * 参数[函数名]，那么代表客户端发送的是JSONP请求，否则客户端发送的是普通的请求，只需返回JSON数据即可。
			 * */
			
			/*用户自定义访问跨域请求的地址，以及传入的参数，以及通过回调函数如何处理服务端返回的响应数据*/
			jsonp("http://localhost:8080/Ensemble.des.WebApplication/JSONP_demo",{id:13},function (res){
				alert(res)
			})
		
		</script>
```



服务端

```java
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		Map<String,String> map = new HashMap<>();
		map.put("id", "13");
		map.put("name", "Json");
		map.put("adress", "China");
		map.put("age", "13");
		//准备JSON数据，用于返回给客户端
		JSONObject json = JSONObject.fromObject(map);
		//request.getQueryString() 获取客户端发送过来的参数列表，只适用于GET方式，例如客户端请求的地址为http://localhost/testServlet?a=b&c=d&e=f，通过此方法获取到a=b&c=d&e=f.
		//获取? 后面的参数
		//getRequestURL() 获取客户端请求的URL，例如http://localhost:8080/Ensemble.des.WebApplication/JSONP_demo 获取到/Ensemble.des.WebApplication/JSONP_demo
		if(request.getQueryString()!=null) {
			//代表客户端发送的是跨域JSONP请求，则返回带有JS函数的JSON数据，用于客户端执行脚本提取出其中的JSON数据
			response.setHeader("Content-Type", "application/javascript");//注意：一定要设置Content-Type属性
			String  func_name = request.getQueryString();
			if(func_name.contains("&")) {//代表请求参数列表中包含有用户自定义参数进来
				func_name = request.getQueryString().substring(request.getQueryString().indexOf("j"), request.getQueryString().length());
				//由于可能客户端会发送参数，且由于request.getQueryString()是获取? 后面的所有参数，那么就需要将此参数列表进行截取出正确的不包含用户自定义参数的随机函数名
			}
			String  res = "typeof  "+ func_name +"=== 'function' && "+func_name+"("+json+")";//相当于    客户端发送过来要求匹配的JS函数名(...JSON数据)
			response.getWriter().write(res);
		}else {
			//代表客户端发送的是普通的请求,返回正常的JSON数据
			response.setHeader("Content-Type", "application/json");
			response.getWriter().write(json.toString());
		}
	}
```



jQuery实现JSONP

```javascript
$.ajax({
    url:"http://localhost:8080/Ensemble.des.WebApplication/JSONP_demo",
    dataType:"jsonp",
    jsonp: 'show', //要执行获取信息的函数名
    success : function (res){
        console.log(res)
    }
})
```

jQuery中的JSONP跨域请求操作，区别就在于只需要将接收的数据类型改变为 jsonp ，其内部操作就会变为JSONP的跨域请求方式。

### 总结

 	由于浏览器提供的XMLHTTPRequest对象不支持Ajax进行跨域的请求，所以为此出现了借助于script标记来实现跨域请求的JSONP方案来解决此问题，而在真实开发中，大多数情况下JSONP跨域请求会用的很频繁。

​	并且，其实跨域请求与Ajax操作毫无关系，跨域请求依据的是script标记能够跨域访问的特性来改变其获取响应数据结果的方式。

​	但是这种方式，导致了服务器与客户端之间数据交互的安全性问题，客户端可以不用经过服务器的允许就能随意的拿取服务器传送过来的数据，是一种不利情况，于是，被后来的 能跨域的 ajax 所取代。

### 跨域资源共享(CORS)

全称为 Cross  Origin  Resource Share 【CORS】

由于XMLHTTPRequest针对于Ajax请求操作不能进行跨域操作的限制，让编写跨域请求的操作过程变得繁琐复杂，在后来，出现了CORS【跨域资源共享】的概念。

此概念允许不同源之间的两个网站进行Ajax请求操作，只需要让服务端设置一个响应头，因为浏览器就是通过拦截响应体数据才导致不同源之间的网站不能进行Ajax请求操作，而自CORS概念出现之后，针对此进行了优化操作，新增了 Access-Control-Allow-Origin：*  这个响应头属性，此头属性代表的是是否允许该Ajax请求进行跨域请求，后面的 * 代表的是要被跨域访问的资源，可以自定义指定被跨域访问的资源地址，但一般为  * 代表全部。

而由此，**客户端代码照常编写，不需要进行JSONP的方式来完成跨域请求，只需要服务端在响应头加入此属性即可**。

语法：

```http
Access-Control-Allow-Origin：*  
允许所有源进行跨域请求
```

`*` ： 表示所有域名。可指定个别具体域名，来过滤某些域名，避免成为 JSONP。

代码示例：

前端

```javascript
$.get("http://localhost:8080/Ensemble.des.WebApplication/JSONP_demo",function (rws){
		console.log(rws)
})
```

后端

```java
response.setHeader("Access-Control-Allow-Origin", "*");//设置允许跨域请求的头属性
```

注意：表单的提交是可以直接进行跨域的，不需要后台设定 跨域的头信息，这是因为 ajax 是通过 浏览器来向服务器发送请求的，浏览器本身默认不允许某些第三方代码发起的跨域请求，会自动拦截。而表单提交的跨域请求，是浏览器默认的行为，浏览器允许表单进行跨域请求。

[^1]: dw
