# BOM 编程接口

​	Browser Object Model 浏览器对象模型，此对象模型为JavaScript脚本提供了对客户端浏览器信息的一些操作信息的接口，此模型接口下的子对象都可以动态实现对浏览器的一些属性操作。

​	**这是一个帮助JavaScript能对浏览器做出一些操作的规范程序接口。**

其中定义了几个对象专门针对于浏览器进行操作。如：

## Window对象

window对象在JavaScript当中是所有DOM，BOM子对象的父节点，可以说window对象是**浏览器环境下** JavaScript对象体系中的**基类**，所有子对象都继承于它，它也可以调用任何的子对象。

> 而 window.globalThis 属性则指向 原生 JavaScript 对象体系的 GLobal 基类。

如：

```javascript
window.alert('asd');
window.location.href = 'http:www.baidu.com';
```

此对象提供了很多API，其中常用的API如下：

### API

#### window.open(url,name,features)

作用：创建一个新的浏览器窗口。

参数：

- url：新窗口网页的 url 地址。若省略，则为空白的新窗口。
- name：新窗口的名字。可以在代码中通过这个名字与新窗口进行通信。
- features：是一个以`,` 逗号分隔的字符串，定义了新窗口的各种属性。包括尺寸、浏览器功能等。

示例：

```javascript
window.onload = function (){
    window.open('./1.html','new windows','width=350,height=800'); //打开新的窗口
}
```

### 属性

#### innerHeight/innerWidth

作用：浏览器窗口的视口（viewport）宽高。

#### self

#### top



### location子对象

此对象可以操作浏览器的地址栏，按照脚本的数据来动态修改浏览器地址栏的信息。

如：

#### 属性

##### href

~~~javascript
location.href  = 'http:www.baidu.com';跳转到指定页面
~~~

作用：取得页面 URL，实现页面地址栏跳转到指定位置。

##### host

作用：设置或取得当前 URL 的主机名称和端口。

##### pathname

作用：设置或取得当前 URL 的路径部分。

##### search

作用：查询或设置当前URL的 `?` 号开始的字符串。

##### hash

作用：返回或设置 `#` 号开始的部分。

##### origin

作用：返回当前域名。

##### protocol

作用：返回当前网站所使用的通信协议（http\https）。

#### API

##### reload()

作用：刷新当前页面。

### history 子对象

返回当前浏览器的信息，操作浏览器的历史记录来改变当前浏览器显示的页面。

#### 属性

#### API

##### go()

- go(1); 表示在当前页面前进一步。

- go(-1);表示在当前页面后退一步。

- go(0) ；表示刷新当前页面

go() 函数当中包含着的是history对象存储的当前浏览器的是历史记录，通过操作历史记录来完成对浏览器当前页面的操作。

##### back() 

作用：表示在当前页面后退一步。

##### forward()

作用：表示在当前页面前进一步。 

代码示例：

![](js-media/QQ截图20181106150154.png)

### screen子对象

此对象可用于操作浏览器的屏幕分辨率。

#### 属性

##### width

获取当前浏览器的屏幕宽度。

##### height

获取当前浏览器的屏幕高度。

##### avaiWidth

获取当前浏览器可用的屏幕宽度【去除任务栏剩余的宽度】。

##### avaiHeight

获取当前浏览器可用的屏幕高度【去除任务栏剩余的高度】。

一般获取到的宽高都等同于自身主机上的分辨率。如：

![](js-media/QQ截图20181106144406.png)

### navigator 子对象

此子对象可以获取当前浏览器的一些属性信息。如：

##### appName

作用：返回浏览器内核名称【Netscape 网景公司的开源内核】。

##### appVersion

作用：返回浏览器和平台的版本信息。

##### platform

作用：返回运行浏览器的操作系统平台。

##### userAgent

作用：返回由客户端发送给服务器的User-Agent 头信息。

##### onLine

作用：检测浏览器当前是否为网络在线状态，返回true 则为在线状态，返回false 为离线状态。

代码实例：

![](js-media/QQ截图20181106145514.png)

### cookies 子对象

作用：通过window.cookie 对象存储用户信息等数据，或者也可以用作数据传输等操作。

cookie : 指的是在计算机中存储的小的文本文件的数据。一般生命周期为一次会话，【关闭浏览器/标签页关闭会话，没有设置生命周期的 cookie 清除】。

当 web 服务器向浏览器发送网页后，连接被关闭，服务器对忘记用户的一切。而为了让浏览器本地能记住用户的信息，以便于用户下次访问此页面时，不需要再验证当前用户信息。

Cookie 以 key : value 的键值对形式保存数据。如：

```javascript
username = 'Bill Gates'
```

当浏览器从服务器请求一个网页时，将该页要发送的 cookie 添加到请求中。这样服务器就获得了用户的信息数据并加以保存。



#### document.cookie

document.cookie 代表当前页面的所有 cookie 数据，类型为 string。

JavaScript 可以通过 document.cookie 对象来对 cookie 数据进行创建，读取，改变以及删除操作。如下：

##### 格式

document.cookie  对象一次性存储当前页面的所有cookie 字符串串数据，如果想要添加多条 cookie 字符串数据，使用  `; ` 分隔。

##### path 参数

作用：告诉浏览器此条 cookie 数据 属于什么路径。默认情况下，cookie 数据属于当前页。path=/【当前页】

```javascript
document.cookie = "username= Bill Gates; path=/"
/*path=/  告诉浏览器 username 这条cookie 数据属于当前打开的网页*/
```

##### expires 参数

作用：设定 当前cookie数据的过期时间【生命周期】，以 new Date() 的UTC时间格式给定过期时间参数。

```javascript
document.cookie = "username= Bill Gates; expirss = Sun,31 Dec 2017 12:00:00 UTC"
```

表示 document.cookie 所有的 cookie 数据 在 2017年12月31日星期天12点过期，清除。

##### 创建 cookie

```javascript
document.cookie = "username=Biil Gates"
```

添加有效日期【UTC 时间】。默认情况下，在浏览器关闭时，会清除此 cookie 数据

```javascript
document.cookie = "username= Bill Gates; expirss = Sun,31 Dec 2017 12:00:00 UTC"
```

注意：

 	JavaScript 创建的 cookie 数据的过期时间是以服务器时间为基准的，在浏览器得到服务器的 任何 HTTP 响应头后会将浏览器的时间与服务器同步。如：

![](js-media/QQ截图20190726145912.png)

原因：

​	使用 new Date() 获取的本地时间并不准确且安全性不高，与服务器相差很大。

​	因为本地时间可被用户修改，从而 new Date() 就成为了用户想要的时间了，而如果  cookie 使用本地时间作为过期时间，则可被人利用实现永久登录免验。



##### 读取 cookie

直接使用 document.cookie 可以获取当前页面从后台获取到的 cookie 数据，或者事先存储好的未过期的cookie 数据。以一条字符串形式返回全部 cookie 数据。

```javascript
var cookie = document.cookie
console.log(cookie)
// username=Bill Gates; path=/; key = value...
```

##### 改变 cookie

可以通过 document.cookie 来重新赋值。赋值之后**同名的cookie 数据**会被覆盖，从而达到改变 cookie数据的操作。

```javascript
document.cookie = 'username = Jar Global; path=/;'
```

其中的 旧 cookie 数据 `username = Bill Gates` 被覆盖。如果没有设定同名的 cookie 数据，那么重载的这份 cookie 数据会被当做新 cookie 添加到原有的 cookie 数据列表中。

##### 删除 cookie

删除 cookie 值不需要指定任何值，只需要将  cookie 中代表 过期时间的 expires 属性改成过去的时间即可。浏览器检测到 此条 cookie 数据已过期了就会自动删除。

```javascript
document.cookie = 'username=; expires = '+过去时间+'path=/'
```

在删除 cookie 数据的同时，应该指定这条 cookie 数据的路径，让浏览器通过此路径直接找到此 cookie 数据删除，反之，如果你不指定 path 路径，一些浏览器不会让你删除 cookie 数据。

##### 案例

设置 cookie 

```javascript
function setCookie(cname,cvalue,expdays){
	var d = new Date()
	d.setTime(d.getTime() + (expdays*24*60*60*1000))
	var expires = "expires="+d.toUTCString()
	document.cookie = cname + "=" + cvalue + ';' + expires + ';path=/'
}
// 名称，属性，过期天数
setCookie('username','huangkaijun',10)
console.log(document.cookie)
```

