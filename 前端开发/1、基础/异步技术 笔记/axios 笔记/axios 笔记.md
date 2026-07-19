# axios

## 简介

axios 是一个基于 Promise 的 ajax 封装，即使用 Promise 的语法化来对 ajax 的异步请求操作进行改进的 HTTP 库，可以用在 浏览器 和 Node.js 中。axios 内部封装了对 `XMLHttpRequest`  对象的操作。

它可以进行：

- 从 浏览器 创建 XMLHTTPRequest
- 从 Node.js 创建 http 请求
- 支持 Promise API
- 拦截请求和响应
- 转换请求数据和响应数据
- 取消请求
- 将 请求/响应 自动转换 JSON 数据
- 客户端支持防御 XSRF

axios 的许多 API 与 jQuery 的 ajax 函数很像或基本一致，但是由于 jQuery 本身过于庞大且不支持 Webpack 的打包过程，所以当想要轻便的使用 ajax 进行异步请求时，可以选择 axios 来实现。

ajax 是基于 MVC 框架的思想来构造的，axios 是基于 MVVM 框架的思想来构造的。

## 基本使用

### 安装

npm :

```javascript
npm install axios
```

bower :

```javascript
bower install axios
```

cdn :

```javascript
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
```

### 发送请求

#### axios(url)

作用：直接传入 `url`  ，发送默认 GET 请求。

```javascriot
axios('http://localhost:3000/post')
	.then(res=> {
    	....
	});
```

#### axios(url[,config])

作用：传入 `url`  请求地址来发送 GET 请求，也可传入 `config`  配置指定请求参数。

```javascript
axios('http://localhost:3000/post')
	.then(res=> {
    	....
	});
```

#### axios(config)

作用：构建一个 `axios`  异步请求对象，传入对应的参数执行异步请求。

`axios`  构造函数，会返回一个 Promise 对象，接收 `res`  和 `data`  参数，分别指向 `响应体`  和 `错误信息`。

```javascript
axios({
    ...
})
.then(res=> {
    ...
},err => {
    ...
});
```

> 等价于 **`axios.request(config)`** 

#### config 请求参数

  `axios`  的构造函数可以传入一个 `config`  配置对象【属性名、属性含义固定，可用于某个操作的初始化】。

常用参数如下：

##### url

描述：请求地址。

类型：String。

##### method

描述：请求方式

取值：`GET/POST/PUT/DELETE`

##### data

描述：POST 请求体

取值：`{}`

##### params

描述：GET 请求参数

取值： `{}`

##### paramsSerializer

描述：序列化 `params`  参数。

说明：当请求的 `params`  内容格式/顺序与想要的不一致时，可以通过 `paramsSerializer`  传入回调对 `params`  中的内容进行自定义排序/修改格式等操作，最终会将处理后的 `params`  传回给 `request` 请求对象。

取值：`function(){}` 

示例：

```javascript
axios({
    url : 'xxx',
 	method : 'POST',
    params : {
        ID : '1231',
        title : 'type',
        author : 'Jack'
    },
    paramsSerializer: function (params) {
        return Qs.stringify(params, {arrayFormat: 'brackets'});
    }
})
```

##### headers

描述：指定请求头。

```javascript
axios({
    url : 'xxx',
    headers : {
        'Content-Type' : 'application/json;charset=utf-8'
    }
})
```

##### withCredentials

描述：是否跨站点访问控制请求。默认为 `false`。

取值 ： `true/false` 。

##### responseType

描述：响应体内容类型。

取值：`stream/json/string` 等

示例：

```javascript
axios({
  method: 'get',
  url: 'http://bit.ly/2mTM3nY',
  responseType: 'stream'
})
  .then(function (response) {
    response.data.pipe(fs.createWriteStream('ada_lovelace.jpg'))
  });
```

##### responseEncoding

描述：响应体编码集。

取值：`utf-8`

##### maxContentLength

描述：指定 `Node.js`  环境下发送的 http 请求可接受的最大响应体长度。

取值：`number`

##### maxBodyLength

描述：指定发送的 http 请求内容的最大体积。

##### maxRedirects

描述：指定 `Node.js` 环境下 http 请求**最大重定向数**。

##### decompress

描述：指定是否主动解压缩响应体。默认为 `true`。

取值：`true/false`

#### 事件监听

##### onUploadProgress

作用：监听/处理上传进度事件。

##### onDownloadProgress

作用：监听/处理下载进度事件。

#### 响应体结构

说明 每个请求返回的 `response` 响应体的统一结构。如图：

![](axios-media/response 响应对象.png)

每个 `response` 响应体都会包含如下属性：

##### data

描述：响应体内容。

##### status

描述：响应状态码。

##### statusText

描述：响应状态码对应的文本。

##### headers

描述：响应头

##### config

描述：生成此响应的请求所提供的 `config` 配置项。

##### request

描述：生成此响应的请求对象。

### GET 请求

axios 的请求发送有两种方式：

一、通过构造函数，传入 `method`  属性来指定请求方式

二、通过调用 `axios.xxx()`  函数来发送请求。

约定俗成：**请求查询数据，【不给参数：查询全部，给参数：过滤查询】。**

#### 无参 GET 请求

`axios` 默认发送 **GET 无参请求**，若想要指定请求方式，则传入 `method` 属性并指定请求方式即可。

##### 构造函数：

```javascript
axios({
    url : '<请求地址>'
});
```

> 等价于

```javascript
axios({
    url : '<请求地址>',
    method : 'get'
});
```

##### 调用 API ：

```javascript
axios.get('<url>')
    .then(res => {
    	...
	});
```

#### 有参 GET 请求

##### 构造函数：

传入 `params`  属性，指定 GET 请求携带的参数。

```javascript
axios({
    url : '<请求地址>',
    method : 'get',
    params : {
        <key> : '<value>'
    }
});
```

> 等价于

```javascript
axios({
    url : '<请求地址>?<key>=<value>',
    method : 'get'
});
```

##### 调用 API:

```javascript
axios.get('<url>',{params : {<key> : <value>} })
	.then(res => {
    	....
	});
```

#### 示例

```javascript
<script src="https://cdn.bootcdn.net/ajax/libs/axios/0.21.1/axios.js"></script>
<script>
    axios({
        url : 'http://localhost:3000/posts/',
        method : 'get',
        param : {
            id : '3'
        }
    }).then(res=> {
        console.log(res);
    }).catch( err => {
    	console.err(err);
	});
</script>
```



### POST 请求

约定俗成： **查询指定数据。若没有，则插入【若插入重复，则报错】，并返回新插入的数据条。**

#### 无参 POST 请求

##### 构造函数：

```javascript
axios({
    url : '<请求地址>',
    method : 'post'
});
```

##### 调用 API ：

```javascript
axios.post('<url>')
	.then(res => {
    	...
	});
```

#### 有参 POST 请求

##### 构造函数：

传入 `data` 属性，指定 POST 请求携带的参数。

```javascript
axios({
    url : '<请求地址>',
    method : 'post',
    data : {
        <key> : '<value>'
    }
});
```

##### 调用 API ：

注：**`axios`  的 POST 请求体默认使用 `application/json`  格式传递**，故需后台加以处理。

```javascript
axios.post('<url>',{ '<key>' : '<value>' })
	.then(res => {
    	...
	});
```

当然，也可以在前台传递 POST 请求体的同时，不传入对象，而是传入 `key=value`  的字符串参数。

```javascript
axios.post('<url>', '<key>=<value>' )
	.then(res => {
    	...
	});
```

#### 示例

```html
<script src="https://cdn.bootcdn.net/ajax/libs/axios/0.21.1/axios.js"></script>
<script>
    axios({
        url : 'http://localhost:3000/posts/',
        method : 'post',
        data : {
            id : '3',
            title : 'hybrid',
            author : 'huang'
        }
    }).then(res=> {
        console.log(res);
    }).catch( err => {
    	console.err(err);
	});
    
    axios.post('http://localhost:3000/posts',{ id : 5 , title : 'haun', author : '133' })
        .then( res => {
            console.log(res);
        })
		.catch( err => {
    		console.log(err);
		});
</script>
```

### 并发请求

并发请求：多个请求一并发送，并同时处理多个响应。

#### axios.all([axiosArr])

作用：传入由多个 `axios` 请求组成的数组 `axiosArr` ，以同时执行多个请求，并返回由多个响应体组成的数组结果。

同时，`axios.all()` 方法返回的 响应体数组 ，有以下两种方式来处理：

##### 一、方式一

```javascript
axios.all([
    axios.get('http://localhost:3000/posts'),
    axios.get('http://localhost:3000/posts',{params : { id : 1 }})
]).then(res=> {
   console.log(res.data); 
   /*
   Array(2)
    0: {data: Array(7), status: 200, statusText: "OK", headers: {…}, config: {…}, …}
    1: {data: Array(1), status: 200, statusText: "OK", headers: {…}, config: {…}, …}
   */  
});
```

##### 二、方式二

通过调用 `axios.spread()`  函数来对 `axios.all()`  返回的响应体数组拆分为对应的形参，以便针对性处理：

```javascript
axios.all([
    axios.get('http://localhost:3000/posts'),
    axios.get('http://localhost:3000/posts',{params : { id : 1 }})
]).then(
	axios.spread((res1,res2) => {
        console.log(res1); //第一个请求返回的响应体
        //0: {data: Array(7), status: 200, statusText: "OK", headers: {…}, config: {…}, …}
        console.log(res2); //第二个请求返回的响应体
        //1: {data: Array(1), status: 200, statusText: "OK", headers: {…}, config: {…}, …}
    })
);
```

### 全局配置

为提高开发效率，减少重复代码量，`axios` 提供了一个全局对象 `axios.defaults` ，用于存储与配置 `axios` 在应用过程中重复编码的内容，在内部将存储的 重复内容 自动加载到 `axios` 对象中执行。

#### axios.defaults

作用：**存储一些公共变量**，能让程序在编写时，自动加载对应的内容，减少代码重复量。

通常有一些常见的公共配置项：

##### baseURL

作用：公共 url 根地址，一般为 `http://<域名>/` 。

##### timeout

作用：超时监视器，一旦 `axios`  请求超过了 `timeout` 指定的时间 `ms` ，则视为超时请求，触发错误事件处理。

#### 示例

```javascript
axios.defaults.baseURL = 'http://localhost:3000/';
axios.defaults.timeout = 5000;

axios.get('posts')
.then(res => {
    console.log(res);
})
.catch(err => {
    console.log(err);
});
```

### axios 的实例化

一个 Web 项目中通常有许多的异步请求，对于同一个路径范围下的 多个请求操作，可以将其统一归类为一块。

通过 **面向对象 的思想对 `axios`  进行实例化，创建一个 `axios`  的实例对象，专门对某个路径范围进行请求操作，以提高代码维护性**。

#### axios.create(config)

作用：创建一个 `axios` 实例对象，其中包含有对 `baseURL` 、`timeout`  等属性的指向。

说明：

- 根据指定配置创建一个新的 `axios`  ，每个 axios 对应一个接口路由，并持有对应的配置，**一个 axios = 一个 router**。
- 新 `axios`  只是没有 `取消请求` 和 `批量发请求`  的方法，其余的都一致
- 为什么要设计这个语法？
  - 需求：项目中有部分接口需要的配置与另一部分接口的配置不太一样时。`axios.create()`  可以解决。
  - 解决：创建 2 个不同的 `axios`  ，每个都有自己的特定配置，分别应用到不同要求的接口中。

注：返回的 `axios`  实例，在语法上，建立请求与 `axios()` 无异。

##### config 配置参数

作用：传入对应的参数，以完善当前创建的 `axios` 实例对象，让其有正确的请求指向。

通常设定以下配置项：

- **`baseURL`** ：请求路径范围
- **`timeout`** ：超时时间，`ms` 单位

#### 示例

```javascript
let PostRouter = axios.create({
    baseURL : 'http://localhost/posts/',
    timeout :5000
});

PostRouter({
    url : '',
    method : 'post',
    data : {
        id : 6,
        title : 'PostRouter',
        author : 'create'
    }
}).then(res=> {
    console.log(res);
    //{data: {…}, status: 201, statusText: "Created", headers: {…}, config: {…}, …}
});
```

### 拦截器

作用：**用于在发送 请求/响应 的同时 给予一些额外的操作处理。**

描述：**将已发送的 请求/响应 劫持下来，暂时阻断其 请求/响应 操作的同时，为其添加一些配置项，并作出对应处理**。

#### 适用场景

一般情况下，利用拦截器劫持请求的特点，可以实现以下功能：

- 发送请求过程中，实时添加请求加载动画，提高用户体验
- 在请求的过程中，强制登录

axios 提供了两种方向的拦截器：请求方向 / 响应方向。

#### 请求拦截

##### axios.interceptors.request.use(request ,err)

作用：拦截已发送的请求，并传入 `request `  回调。

描述：此时的 `request ` 参数就是劫持下来的 request 请求对象，可以在此回调中，对已暂时阻断的 `request ` 请求对象 进行操作。

注意：拦截之后，一定要 `return request ` ，将劫持下来的 `request ` 请求对象 返回给外部，否则外部一直无法接收到 请求，从而报错。

注：只能对 axios 发出的单个请求拦截，不可拦截 axios.create 创建的 router 请求。

示例：

```javascript
axios.interceptors.request.use(request  => {
    //进入请求拦截器范围
    console.log(request);
    return request; //放行请求
},err => {//错误事件处理
    console.log(err);
});

axios.get('http://localhost:3000/posts').then(res=> {
    console.log(res);
});
```

拦截的 `request ` 请求对象如图：

![](axios-media/axios 拦截请求对象.png)

#### 响应拦截

##### axios.interceptors.response.use(response,err)

作用：拦截已返回的响应，并传入 `response`  回调。

描述：此时的 `response` 参数就是劫持下来的 response 响应对象，可以在此回调中，对已暂时阻断的 `response` 响应对象 进行操作。

注意：拦截之后，一定要 `return response` ，将劫持下来的 `response` 响应对象 返回给外部，否则客户端一直无法接收到响应，而报错。

示例：

```javascript
axios.interceptors.response.use(response => {
    //进入响应拦截器范围
    console.log(response.data);
    return response; //放行响应
},err => {//错误事件处理
    console.log(err);
});

axios.get('http://localhost:3000/posts').then(res=> {
    console.log(res);
});
```

拦截的 `response` 响应对象如图：

![](axios-media/axios 拦截响应对象.png)

### 批量发送请求

由于 axios 返回一个 Promise，所以可通过 Promise.all() 来批量发送多个请求。

```javascript
function getUserAccount() {
  return axios.get('/user/12345');
}

function getUserPermissions() {
  return axios.get('/user/12345/permissions');
}

Promise.all([getUserAccount(), getUserPermissions()])
  .then(function (results) {
    const acct = results[0];
    const perm = results[1];
  });
```

### 取消请求

当一些不想要的意外请求发送时，`axios` 提供了能取消请求的功能操作。

#### cancelToken

作用：**取消令牌，`axios()` 构造函数的 config 配置，用于取消当前 `axios()` 发送的某个请求。**

描述：当设定了 `cancelToken`  配置之后，`axios()` 会为当前发送的请求记录一个 `token` 令牌，若想要取消某个请求，则直接利用该请求身上标记的 `token` 令牌将其取消即可。

`cancelToken`  配置项接收一个由 `axios.CancelToken` 类初始化的实例。

#### CancelToken 对象

描述： `CancelToken` 实例对象是 `axios` 的一个原型属性【Axios.CancelToken】。

说明：`CancelToken`  构造函数接收一个 `function` 回调函数，是一个  `executor` 执行器，它在内部将请求的 `token`  记录并返回。同时， 它接收一个 `c`  参数，**`c`  是一个专门用于取消请求的执行函数体，它包含了当前` axios`  已发送的请求的 `token` 令牌记录，可在外部定义一个接收取消请求功能的回调函数的变量，当想要取消请求时，在外部调用该 `c` 函数体即可**。

>  注意：必须是 `pending`  状态【发送中】 的请求才能被强制取消。

#### 实现过程

`axios`  提供了以下两种方式取消请求：

一、构造函数 方式

```javascript
const CancelToken = axios.CancelToken; // 简化 CancelToken 对象的写法
var cancel; // 接收取消请求功能函数的变量
axios({
    url : 'xxx',
    //为当前 axios 配置取消请求的功能，为每个请求记录一个 token 令牌，用于取消。
    cancelToken : new CancelToken(function executor(c) {
        // c : 是一个函数体，包含了当前已发送请求的 token 令牌记录，可用于取消该请求操作。
        cancel = c; //将拥有取消请求的功能传递给外部的 cancel 变量，外部即可根据情况来取消当前 axios 已发送的请求。
    })
})
```

二、调用 API 方式

```javascript
var cancel; // 接收取消请求功能函数的变量
axios.get('/xxx',{
    cancelToken : new axios.CancelToken(function executor(c) {
        cancel = c;
    })
})
```

注：`cancel()` 函数可以传入对应的 `statusText`  错误处理信息。

>  即 `cancel('强制取消请求')`。

#### 取消请求错误处理

**当请求被强制取消时，`axios` 中的 Promise 状态会更改为 `rejected` ，对应的 `axios` 会执行 `then` 链中的 `onRejected`  失败回调。**

此时 `onRejected` 失败回调中的  `error`  参数不再是 `Error` 对象，而是会变更为 `Cancel` 对象类型，同时 `message`  错误信息也是 `cancel()` 函数传递的 错误信息。

注：`Cancel` 对象中只包含 `message` 属性，而 `Error`  对象除了 `message` ，还有 `status`  及 `stack`  栈信息属性。

如：

Cancel 对象：

![](axios-media/Cancel 对象.png)

Error 对象：

![](axios-media/Error 对象.png)

#### axios.isCancel(c)

作用：判断传入的 `c`  是否是 `Cancel`  对象。

示例：

```javascript
axios.get('http://localhost:4000/pro')
    .then(
         response => {
			...
         },
         error => {
             if(axios.isCancel(error)){
                ...
             }
         }
       );
    });
```



#### 小案例1

server.js ：

```javascript
const express = require('express');
const cors = require('cors');

var app = new express();

//允许跨域访问
app.use(cors());

//为当前服务对象 app 添加能解析 urlencoded 格式的请求参数【GET】
app.use(express.urlencoded());

//为当前服务端对象 app 添加能解析 json 格式的请求体【POST】
app.use(express.json());

app.get('/pro', async (req, res) => {
    //设定假的延迟请求处理，即延迟返回响应
    setTimeout(() => {
        res.send([
            {id: 1, title: 'book', author: 'Jack'},
            {id: 2, title: 'chair', author: 'Jack'},
            {id: 3, title: 'cup', author: 'Jack'},
            {id: 4, title: 'computer', author: 'Jack'},
        ]);
    }, 1000 + Math.random() * 4000);
});

app.listen(4000, () => {
    console.log(`Server is running at 4000`);
});
```

客户端：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<script src="https://cdn.bootcdn.net/ajax/libs/axios/0.21.1/axios.js"></script>

<button id="btn1">发送请求</button>
<button id="cancel">取消请求</button>

<script>
    //接收用于取消某个请求的功能函数体，用于外部取消某个请求。
    var cancel = undefined;

    document.querySelector('#btn1').addEventListener('click', () => {
       const CancelToken = axios.CancelToken;
       axios.get('http://localhost:4000/pro',{
           // 为当前 axios 配置取消请求的功能
           // CancelToken : axios 中的一个原型属性，用于为当前 axios 配置取消请求的功能。
           cancelToken : new CancelToken(function executor(c) {//执行器，初始化 CancelToken 对象，同时记录请求的 token 令牌
               // c: 一个包含了当前已发送请求的 token 令牌的执行函数体，可用于取消该请求。
               cancel = c;
               // cancel: 将 c 传递给外部，可在外部执行 cancel() 取消指定请求。
           })
       }).then(
         response => {
             //当请求完成时，对应的包含了请求 token 的 cancel 执行函数体就可以释放了。准备接受下一个
             cancel = null;
             console.log('请求完成');
         },
         error => {
             //当请求失败时，对应的包含了请求 token 的 cancel 执行函数体就可以释放了。准备接受下一个
             cancel = null;
             console.log('请求失败',error.message,error);
             //若强制中断请求： error ： 会变为 Cancel 对象，同时， error.message 属性为 cancel() 函数传入的错误信息
             //若正常抛出异常：error : 为 Error 对象，包含 message 错误信息、status 错误状态码，stack 错误信息栈等内容
         }
       );
    });

    document.querySelector('#cancel').addEventListener('click',()=> {
       if(typeof cancel === 'function'){
           //强制取消请求，并传入对应的提示信息。
           cancel('强制取消请求');
       }
    });
</script>
</body>
</html>
```

CancelToken 对象执行过程如图：

![](axios-media/CancelToken 对象执行过程.png)

- 注：**由 `CancelToken`  对象强制取消的请求，其 `status`  状态码会由 `pending` 更改为 `canceled` 。**

如图：

![](axios-media/取消请求状态.png)

#### 小案例2

场景：同时发送多个请求，要求除第一个请求之外发送的请求都取消，只等待第一个请求成功才能继续发送请求。

> 即，第一个请求为 200，后续请求都为 `canceled`。	

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<script src="https://cdn.bootcdn.net/ajax/libs/axios/0.21.1/axios.js"></script>

<button id="btn1">发送请求</button>
<button id="cancel">取消请求</button>

<script>
    //接收用于取消某个请求的功能函数体，用于外部取消某个请求。
    var cancel = undefined;

    //请求拦截器处理
    axios.interceptors.request.use(config => {
        //在每个请求发送过来时，判断是否有未完成的请求
        if(typeof cancel === 'function'){
            //强制取消请求，并传入对应的提示信息。
            cancel('强制取消请求');
        }
        
        const CancelToken = axios.CancelToken;
        
        //统一为请求配置取消请求功能
        config.cancelToken = new CancelToken(function executor(c) {//执行器，初始化 CancelToken 对象，同时记录请求的 token 令牌
            // c: 一个包含了当前已发送请求的 token 令牌的执行函数体，可用于取消该请求。
            cancel = c;
            // cancel: 将 c 传递给外部，可在外部执行 cancel() 取消指定请求。
        });

        //释放请求
        return config;
    });

    //响应拦截器处理
    axios.interceptors.response.use(
        response => { //成功回调，直接清空所有
            cancel = null;
            return response;
        },
        error => {
            //判断出错的请求是否是 Cancel。
            // 若是，则为取消请求的错误处理，且中断当前 axios 请求的 Promise链，因为该请求取消了，不应该有 then 后续处理。
            if(axios.isCancel(error)){
                console.log('请求取消',error.message,error);

                //中断 Promise 链
                return new Promise(() => {});
            } else {
                //如果是普通错误处理，则清空未完成的请求。
                cancel = null;

                //同时将当前请求的状态改为 失败，让 axios 调用 失败回调，对普通错误进行处理。
                return Promise.reject(error);
            }
        }
    );

    document.querySelector('#btn1').addEventListener('click', () => {
        axios.get('http://localhost:4000/pro')
            .then(
                response => {
                    console.log('请求完成');
                },
                error => {
                    //响应拦截器传递了 失败 rejected 的状态，就会来这里处理普通错误
                    console.log('请求失败了');
                }
            );
    });

    document.querySelector('#cancel').addEventListener('click',()=> {
        if(typeof cancel === 'function'){
            //强制取消请求，并传入对应的提示信息。
            cancel('强制取消请求');
        }
    });
</script>
</body>
</html>
```



## Web API

此处的 API 指的是数据接口，即后台提供给前台访问的接口地址。

在创建 Web 项目初期，会对客户端与服务端之间每个请求/响应过程，设计出一套完整的路由，这套路由一般称为 REST API。

用于规范 两端之间的数据交互的一些规则。

### API 的分类

#### REST API

也叫：RESTful API。

##### 特点

- 发送请求进行哪个 CRUD 操作由 请求方式决定。
- 根据请求方式的不同，同一个请求路径可以进行多个操作
- 请求方式会用到 GET/POST/PUT/DELETE
  - GET：获取数据
  - POST：保存数据
  - PUT：更新数据
  - DELETE：删除数据

##### 浏览器预检

在浏览器发送某个请求之前，浏览器通常会每隔一段时间在该请求发送之前发送一次 `method`  为 `OPTIONS` 的请求。

`OPTIONS` 请求作用：为了检测当前浏览器与服务端之间是否存在 CORS 跨域问题，若存在，则解决，并返回 状态码 为 204 的响应头。

如图：

![](axios-media/OPTIONS 浏览器预检.png)

#### 非 REST API

也叫：RESTless

特点：

- 请求方式不决定请求的 CRUD 操作
- 一个请求路径对应一个操作
- 一般只有 GET/POST



### json-server

作用：可用于快速搭建一套 REST API 的路由。

GitHub 官网：https://github.com/typicode/json-server

#### 搭建 REST API

##### 基本步骤

```javascipt
npm install -g json-server
```

创建 `db.json` 并指定 API 路径:

```javascript
{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}
```

> 注：`db.json` 必须在首层目录下。

启动对 `db.json`  文件的监视：

```javascript
json-server --watch db.json
```

##### `db.json` 

作用：用于配置 `json-server` 服务的基本路由。

描述：**通过 `json` 格式来配置一些用于测试的路由及响应体，默认监视端口为 3000。**在访问期间，遵循 RESTful API 原则，可进行任意值的查询请求。

语法：

```javascript
{
    "请求路径" : <响应体>
}
```

##### 案例

`db.json` ：

```javascript
{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}
```

`index.html` ：

> // 利用 REST API 规范来对数据进行对应的操作。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <button id="get">GET 请求</button>
    <button id="post">POST 请求</button>
    <button id="put">PUT 请求</button>
    <button id="delete">DELETE 请求</button>
    <script src="https://cdn.bootcdn.net/ajax/libs/axios/0.21.1/axios.js"></script>
    <script>
        document.querySelector('#get').addEventListener('click',()=> {
            //请求查询数据，【不给参数：全部，给参数：过滤】
            axios.get('http://localhost:3000/posts')
                .then(res => {
                    console.log(res.data);
                });
        });

        document.querySelector('#post').addEventListener('click',()=> {
            //查询指定数据。若没有，则插入[若插入重复，则报错]，并返回新插入的数据条
            axios.post('http://localhost:3000/posts',{ "id": 3, "title": "json-server2", "author": "typicode2" })
                .then(res => {
                    console.log(res.data);
                });
        });

        document.querySelector('#put').addEventListener('click',()=> {
            //更新已有数据【替换】
            axios.post('http://localhost:3000/posts',{"title": "json-server...", "author": "typicode..." })
                .then(res => {
                    console.log(res.data);
                });
        });

        document.querySelector('#delete').addEventListener('click',()=> {
            //删除已有数据
            axios.post('http://localhost:3000/posts',{"title": "json-server...", "author": "typicode..."})
                .then(res => {
                    console.log(res.data);
                });
        }); 
    </script>
</body>
</html>
```



成功运行如图：

![](axios-media/json-server 运行成功.png)

## XHR 对象

XHR ，全称 XMLHttpRequest 对象，`XMLHttpRequest`（XHR）对象用于与服务器交互。通过 XMLHttpRequest 可以在不刷新页面的情况下请求特定 URL，获取数据。这允许网页在不影响用户操作的情况下，更新页面的局部内容。`XMLHttpRequest` 在 [AJAX](https://developer.mozilla.org/en-US/docs/Glossary/AJAX) 编程中被大量使用。

### ajax 请求与 http 请求

ajax 请求与 http 请求都是同为浏览器向服务端发出的请求类型，不同的地方就在于，ajax 与 http 在接收到响应之后的处理方式。

#### 区别

- ajax 是一种特殊的 http 请求，它也是遵循 HTTP 相关协议与服务端进行沟通的
- 对于服务端来说，ajax 与 http 没有任何区别，区别体现在浏览器端
- 只有 XHR 和 Fetch 发送的才是 ajax 请求，其他的请求类型都是 非  ajax 请求
- 浏览器处理方式：
  - 一般请求 ：例如表单、<a> 标签 ，浏览器会直接显示响应数据，即 刷新页面
  - ajax 请求：浏览器不会对界面进行任何更新操作，而是调用 ajax 引擎监视的回调传入返回的响应数据，由我们来处理结果。
- http 引擎 / ajax 引擎：
  - 引擎：即能够执行一些关键性操作的代码。在浏览器中，包含有 http 引擎 和 ajax 引擎，两个引擎之间分工合作，对于 ajax 请求由 ajax 引擎来处理，其他请求则交由 http 引擎来处理。

### XHR 的 API

##### XHRHTTPRequest()

创建 XHR 对象的构造函数。

#### 属性

##### status

响应状态码值。例如：200、404、501等。

##### statusText

响应状态文本。即 状态码对应的 文本。如 404 => 'Not Found'。

##### readyState

标识请求状态的只读属性。

- 0 ：初始化
- 1 ： open() 之后
- 2 ： send() 之后
- 3 ：请求中
- 4 ：请求完成

##### responseType

指定响应数据类型，若为 `json` ，则得到响应后自动解析响应数据。

##### timeout

指定请求超时时间，默认为 0 代表没有超时限制。

#### 方法

##### open(method,url[,async])

作用：初始化一个请求，传入 `method` 请求方式、`url` 请求路径、`async`  是否异步。

##### send(data)

作用：发送请求，传入携带参数 `data`。

##### onreadystatechange

作用：绑定 `readyState`  请求状态改变的回调。当 `readyState == 4 ` 时，即可对返回的响应做出处理。

##### abort()

作用：中断请求。

##### ontimeout

作用：绑定超时的监听。

##### onerror

作用：绑定请求网络错误的监听。

##### getResponseHeader(name)

作用：获取指定名称 `name` 的响应头值。

##### getAllResponseHeaders()

作用：获取所有响应头组成的字符串。

##### setRequestHeader(name,value)

作用：传入 `name` 键 、`value`  值，设置一个请求头。

## axios 封装

### ① 构造函数封装

#### 特点

1、函数的返回值为 Promise，成功的结果为 `response` ，异常的结果为 `error`。

2、能处理多种类型的请求：GET/POST/PUT/DELETE。

3、函数的参数为一个 `config`  配置对象：

大致配置如下：

````javascript
{
    url : string, //请求地址，必填
    method : string, // 请求方式，默认 GET，【可选】
    params : object, // POST 请求体
    data : object // GET 请求体
}
````

4、响应 JSON 数据自动解析为 `js`。

5、内部是基于 `XMLHttpRequest`  对象来完成的异步 ajax 请求操作过程。

#### 实现

按照以上特点，实现如下：

```javascript
/* axios 封装 */

//构造函数[传参默认值]
function axios({url, method = 'GET', params = {}, data = {}}) {
    return new Promise((resolve, reject) => {

        method = method.toUpperCase();
        //处理 query 查询参数 ?id=1&title='xxx'&...
        //若 浏览器 通过传入 params 参数的形式组合
        let queryString = '';
        //参数 字符串组合
        Object.keys(params).forEach(key => {
            queryString += `${key}=${params[key]}&`;
        });
        if (queryString) {
            //去掉最后一个 &
            queryString = queryString.substring(0, queryString.length - 1);
        }

        //发送异步请求，send() 方法为异步函数，可以写在 onreadystatechange 前面。
        const request = new XMLHttpRequest();
        request.open(method, url, true);

        if (method === 'GET' || method === 'DELETE') {
            request.send(params);
        } else if (method === 'POST' || method === 'PUT') {
            request.setRequestHeader('Content-Type', 'application/json;charset=utf-8');
            request.send(JSON.stringify(data));
        }

        /*
        * 绑定状态监听函数
        * 如果请求成功，则调用 resolve
        * 如果请求失败，则调用 reject
        * */
        request.onreadystatechange = function () {
            if (this.readyState !== 4) return;

            //请求完成，处理响应
            const {status, statusText} = request;
            if (status >= 200 && status <= 299) {
                // 状态码 200-299 表示请求成功
                /*
                * 准备返回 response 响应体，包含 data,status,statusText 三个属性
                * */
                const response = {
                    data : JSON.parse(request.response),
                    status : status,
                    statusText : statusText
                }
                //成功
                resolve(response);
            } else {
                //失败
                reject(new Error(`The request status error is ${status}`));
            }
        }
    });
}

```



## axios 源码分析

### 源码目录结构

如图：

![](axios-media/axios 目录结构.png)

### axios 和 Axios 的关系

Axios 是 `axios`  库封装的一个原型对象。

与 `axios` 不同的是，**`axios` 是对外暴露的使用者，而 `Axios` 是 功能的封装者**。

`Axios`  为 `axios` 提供了初始化配置、拷贝属性、方法等功能，但是对外抛头露面的却是 `axios`  。

> **`Axios`  就相当于一个 `axios` 的装配者，为 `axios`  安装齐全的功能。**

#### 特点

1、 **从语法上，`axios`  不是 `Axios` 的实例**。

```javascript
axios instanceof axios.Axios; // false
```

2、**从功能上，`axios` 是 `Axios` 的实例**。

3、**axios 是 Axios.prototype.request 函数 bind() 返回的函数**。

4、**axios 作为对象拥有 Axios 原型对象身上所有的属性、方法**。

#### 源码解析

##### `Axios.js` ：

```javascript
'use strict';

var utils = require('./../utils');
var buildURL = require('../helpers/buildURL');
var InterceptorManager = require('./InterceptorManager');
var dispatchRequest = require('./dispatchRequest');
var mergeConfig = require('./mergeConfig');

/**
 * Axios构造函数，初始化 defaults \ interceptors 属性
 */
function Axios(instanceConfig) {
  // 将指定的config, 保存为defaults属性
  this.defaults = instanceConfig;
  // 将包含请求/响应拦截器管理器的对象保存为interceptors属性
  this.interceptors = {
    request: new InterceptorManager(),
    response: new InterceptorManager()
  };
    
  //以上的 defaults interceptors 属性都会拷贝给 axios 对象。
}

/**
 * 用于发请求的函数
 * 我们使用的axios就是此函数bind()返回的函数
 */
Axios.prototype.request = function request(config) {
  /*eslint no-param-reassign:0*/
  // Allow for axios('example/url'[, config]) a la fetch API
  if (typeof config === 'string') {
    config = arguments[1] || {};
    config.url = arguments[0];
  } else {
    config = config || {};
  }

  // 合并配置
  config = mergeConfig(this.defaults, config);
  // 添加method配置, 默认为get
  config.method = config.method ? config.method.toLowerCase() : 'get';

  /*
      创建用于保存请求/响应拦截函数的数组
      数组的中间放发送请求的函数
      	   左边放请求拦截器函数(成功/失败)
           右边放响应拦截器函数
  */
  var chain = [dispatchRequest, undefined];
  var promise = Promise.resolve(config);

  // 后添加的请求拦截器保存在数组的前面
  this.interceptors.request.forEach(function unshiftRequestInterceptors(interceptor) {
    chain.unshift(interceptor.fulfilled, interceptor.rejected);
  });
    
  // 后添加的响应拦截器保存在数组的后面
  this.interceptors.response.forEach(function pushResponseInterceptors(interceptor) {
    chain.push(interceptor.fulfilled, interceptor.rejected);
  });
  

  // 通过promise的then()串连起所有的请求拦截器/请求方法/响应拦截器
  while (chain.length) {
    promise = promise.then(chain.shift(), chain.shift());
  }

  // 返回用来指定我们的onResolved和onRejected的promise
  return promise;
};


// 将 'delete', 'get', 'head', 'options' 方法都加载到 Axios 对象身上，同时与 config 配置一起合并到 request 函数中。
utils.forEach(['delete', 'get', 'head', 'options'], function forEachMethodNoData(method) {
  /*eslint func-names:0*/
  Axios.prototype[method] = function(url, config) {
    return this.request(utils.merge(config || {}, {
      method: method,
      url: url
    }));
  };
});

// 将 'post', 'put', 'patch' 方法都加载到 Axios 对象身上，同时与 config 配置一起合并到 request 函数中。
utils.forEach(['post', 'put', 'patch'], function forEachMethodWithData(method) {
  /*eslint func-names:0*/
  Axios.prototype[method] = function(url, data, config) {
    return this.request(utils.merge(config || {}, {
      method: method,
      url: url,
      data: data
    }));
  };
});

module.exports = Axios;
```

##### `axios.js` ：

```javascript
//createInstance ：用于初始化 axios ，即 axios() 时，调用的其实是 createInstance()

function createInstance(defaultConfig) {
  /* 
  创建Axios的实例
      原型对象上有一些用来发请求的方法: get()/post()/put()/delete()/request()
      自身上有2个重要属性: defaults/interceptors
  */  
  var context = new Axios(defaultConfig);

  // axios和axios.create()对应的就是request函数
  // Axios.prototype.request.bind(context)
  var instance = bind(Axios.prototype.request, context); // axios

  // 将Axios原型对象上的方法拷贝到instance上: request()/get()/post()/put()/delete()
  utils.extend(instance, Axios.prototype, context); 

  // 将Axios实例对象上的属性拷贝到instance上: defaults和interceptors属性
  utils.extend(instance, context);

  return instance;
}

var axios = createInstance(defaults);

axios.Axios = Axios;

module.exports = axios;
```

#### 代码逐步分析

① 调用 `axios()` ，执行 `createInstance()`  初始化 `axios`。

```javascript
var axios = createInstance(defaults);
```

② 创建 `Axios`  实例，将已初始化好的 `Axios`  传递给 `context` 。

此时的 `context`  已拥有了 `defaults、interceptors` 属性，`delete\get\put\patch...` 等方法。

```javascript
var context = new Axios(defaultConfig);
```

③ 将 `Axios`  原型对象的 `request`  构建之后，返回给 `instance` ，`instance`  就是对外暴露的 `axios`  对象。

也就是说，外部用户可使用的 `axios` 对象，在源码内部一切执行的都是 `Axios.prototype.request`  这个函数的内容。

> `axios() === request()` 

```javascript
// axios和axios.create()对应的就是request函数
// Axios.prototype.request.bind(context)
var instance = bind(Axios.prototype.request, context); // axios
```

④ 重点：**将 `Axios` 身上的所有方法【request()/get()/post()/put()/delete()】、属性【defaults、interceptors】都拷贝到 `axios` 身上。**

> 注： `util` 是 `axios`  封装的工具包。

```javascript
// 将Axios原型对象上的方法拷贝到instance上: request()/get()/post()/put()/delete()
utils.extend(instance, Axios.prototype, context); 

// 将Axios实例对象上的属性拷贝到instance上: defaults和interceptors属性
utils.extend(instance, context);
```

> 此处，就是 `功能上，axios是 Axios 的实例`的体现。**axios 继承了 Axios 的所有方法、属性**。

#### debug 查看

如图：

![](axios-media/axios.js 源码分析.png)

#### instance 和 axios 的区别

这里的 instance 是指由 `axios.create()`  方法创建的对象。

instance：

```javascript
axios.create = function create(instanceConfig) {
  return createInstance(mergeConfig(axios.defaults, instanceConfig));
};
```

axios : 

```javascript
var axios = createInstance(defaults);
```

##### 相同点

- 都是一个能发任意请求的函数：`request(config)`
- 都有发特定请求的各种方法： `get()\post()\put()\delete()` 
- 都有默认配置和拦截器的属性： `defaults \ interceptors`

##### 不同点

- 两者拥有的配置很可能不一样

  -  `instance`  使用的是 `axios.create()`  传入的新配置

    ```javascript
    const instance = axios.create({...});
    ```

  - `axios` 是一开始就有的配置

    ```javascript
    axios({...})
    ```

- `instance`  没有 axios 后面添加的一些属性、方法 `create()\Cancel\isCancel\CancelToken` 

如下：

```javascript
// Factory for creating new instances
axios.create = function create(instanceConfig) {
  return createInstance(mergeConfig(axios.defaults, instanceConfig));
};

// Expose Cancel & CancelToken
axios.Cancel = require('./cancel/Cancel');
axios.CancelToken = require('./cancel/CancelToken');
axios.isCancel = require('./cancel/isCancel');
```

以上三个属性都是继 `axios.create()`  方法之后定义的，所以 由 `axios.create()`  创建的 `axios`  不存在有着三个属性。

### axios 的运行流程

#### 运行流程图

![](axios-media/axios 运行流程图.png)

解释：

调用 `axios()` 和 `axios.create()`   

​	=> 内部都是执行 `createInstance()`  返回 `axios`  

​	=> 外部传入 `config`  配置对象，根据情况执行 `axios()`  、`axios.get()/post()..等`  

​	=> 最终发送请求，执行的是 `Axios.prototype.request()`  函数  

​	=>  拦截 request 请求对象，作出处理 

​	=>   传入处理参数，调用  `dispatchRequest` ，通过 `adapter` 分发请求 

​	=> 根据结果 改变对应状态 `rejected/fulfilled`  => 拦截 response  响应，作出处理 

​	=> 最终调用 成功 `onResolved`  / 失败 `onRejected`  回调。

#### 整体流程

关键步骤：**`request(config)`  => `dispatchRequest(config)`  => `xhrAdapter(config)`** 

##### request(config)

作用：**负责 `axios`  的整个 请求/响应 处理过程。**

- **在内部将 请求拦截器 /  dispatchRequest(config)  / 响应拦截器 通过 Promise 链串联起来，返回 Promise。**

###### 拦截器串联

如下源码：

> Axios.prototype.request()：

```javascript
var chain = [dispatchRequest, undefined];
var promise = Promise.resolve(config);

// 后添加的请求拦截器保存在数组的前面
this.interceptors.request.forEach(function unshiftRequestInterceptors(interceptor) {
  chain.unshift(interceptor.fulfilled, interceptor.rejected);
});
// 后添加的响应拦截器保存在数组的后面
this.interceptors.response.forEach(function pushResponseInterceptors(interceptor) {
  chain.push(interceptor.fulfilled, interceptor.rejected);
});
  

// 通过promise的then()串连起所有的请求拦截器/请求方法/响应拦截器
while (chain.length) {
  promise = promise.then(chain.shift(), chain.shift());
}

// 返回用来指定我们的onResolved和onRejected的promise
return promise;
```

分析：

- `chain`  ：预先设定好用于装载拦截器回调函数的数组，并预先装入 `dispatchRequest`  和 `undefined`  两个元素
- 遍历请求拦截器，将请求拦截器中定义的  `filfilled`  成功回调  和 `rejected`  失败回调 装入`chain`**数组开头位置**
- 遍历响应拦截器，将响应拦截器中定义的  `filfilled`  成功回调  和 `rejected`  失败回调 推入`chain`**数组末尾位置**
  - 为什么 `chain` 数组要装入 `undefined`  值？
    - 这是因为之后要装入的元素都成双成对的 成功/失败 回调，为避免取元素【回调】时错位，使用 `undefined`  占位。

这样，以此形成以下的数组结构：

> 注：`chain` 中所有拦截器回调和 `dispatchRequest`  发请求对象，都共享同一个 `config`  配置对象。

chain 数组内容：

```javascript
chain : [
    fulfilled_1, rejected_1,
    dispatchRequest,undefined,
    fulfilled_2, rejected_2
]
```

Promise then 链回调串联：

```javascript
config 
	=> (fulfilled_1, rejected_1) // 请求拦截器定义的 成功/失败 回调
	=> (dispatchRequest,undefined)  //发请求对象
	=> (fulfilled_2, rejected_2) // 响应拦截器定义的 成功/失败 回调
	=> (onResolved, onRejected) // 使用者 then 定义的 成功/失败 回调
```

以上定义的回调，最终都会通过 `while`  循环将其遍历出来，并通过 `Promise.then` 串联起来。

###### request() 链处理过程

`request()` : 真正发送请求的函数，即从发送请求、拦截器、执行回调的一整个过程。

代码：

发送请求：

```javascript
const xhr = new axios({
    url : 'http://localhost:3000/posts',
    method : 'GET'
}).then(
    res=> {
        console.log(res)
    },
    error => {
        console.log(error);
    }
);
```

拦截器：

```javascript
axios.interceptors.request.use(
    config => {
        //进入请求拦截器范围
        console.log(config);
        return config;
    },err => {
        console.log(err);
    }
);

axios.interceptors.response.use(
    config => {
        //进入请求拦截器范围
        console.log(config);
        return config;
    },err => {
        console.log(err);
    }
);
```

内部配合 `request()` 发送请求函数，执行流程如下图：

![](axios-media/axios then串联 request请求流程.png)

##### dispatchRequest(config)

作用：`request()`  函数中调用该方法完成请求/响应数据类型的转换工作。

- 流程：**转换请求数据 => 调用 xhrAdapter() 发送请求 => 请求返回后转换响应数据 => 返回 Promise**。

###### 转换请求数据

> `dispatchRequest.js` ：

```javascript
module.exports = function dispatchRequest(config) {

  /* 
  如果请求已经被取消, 直接抛出异常
  */
  throwIfCancellationRequested(config);

  /* 
  合并config中的baseURL和url
  */
  if (config.baseURL && !isAbsoluteURL(config.url)) {
    config.url = combineURLs(config.baseURL, config.url);
  }
    
  /* 
  对config中的data进行必要的转换处理
  设置相应的Content-Type请求头
  */
  config.data = transformData(
    config.data,
    config.headers,
    config.transformRequest
  );

  /* 
  整合config中所有的header
  */
  config.headers = utils.merge(
    config.headers.common || {},
    config.headers[config.method] || {},
    config.headers || {}
  );
};
```

通过调用 `transformRequest`  函数完成  `data ` 数据类型的转换处理：

> `default.js` ：
>
> > `default.transformRequest`  属性：

```javascript
// 请求转换器
transformRequest: [function transformRequest(data, headers) {
  // 指定headers中更规范的请求头属性名
  normalizeHeaderName(headers, 'Accept');
  normalizeHeaderName(headers, 'Content-Type');

  if (utils.isFormData(data) ||
    utils.isArrayBuffer(data) ||
    utils.isBuffer(data) ||
    utils.isStream(data) ||
    utils.isFile(data) ||
    utils.isBlob(data)
  ) {
    return data;
  }
  if (utils.isArrayBufferView(data)) {
    return data.buffer;
  }
  if (utils.isURLSearchParams(data)) {
    setContentTypeIfUnset(headers, 'application/x-www-form-urlencoded;charset=utf-8');
    return data.toString();
  }
  // 如果data是对象, 指定请求体参数格式为json, 并将参数数据对象转换为json
  if (utils.isObject(data)) {
    setContentTypeIfUnset(headers, 'application/json;charset=utf-8');
    return JSON.stringify(data);
  }
  return data;
}]
```

###### 调用 `xhrAdapter() `  发送请求

> `dispatchRequest.js` ：

```javascript
var adapter = config.adapter || defaults.adapter;

return adapter(config).then(function onAdapterResolution(response) {
    throwIfCancellationRequested(config);

    /* 
    对response中还没有解析的data数据进行解析
    json字符串解析为js对象/数组
    */
    response.data = transformData(
      response.data,
      response.headers,
      config.transformResponse
    );

    return response;
  }, function onAdapterRejection(reason) {
		...
  });
```

###### 转换响应体数据

通过调用 `transformResponse`  函数完成  响应体 数据类型的转换处理：

> `default.js` :
>
> > `default.transformResponse` :

```javascript
// 响应数据转换器: 解析字符串类型的data数据
transformResponse: [function transformResponse(data) {
  /*eslint no-param-reassign:0*/
  if (typeof data === 'string') {
    try {
      data = JSON.parse(data);
    } catch (e) { /* Ignore */ } // 当响应体数据类型有问题时，也不能作出处理。
  }
  return data;
}],
```

##### xhrAdapter(config)

作用：创建 `XHR` 对象，根据 `config` 配置对象进行相应设置，发送特定请求，并接受响应数据，返回 Promise。

描述：`xhrAdapter() ` 这个步骤最主要的作用是封装 `XMLHttpRequest`  的异步操作，根据 `config` 配置对象发送异步请求，最后做出对应的成功响应 与 错误处理。

源码如下：

> ` \lib\xhr.js`：

```javascript
module.exports = function xhrAdapter(config) {
  // 返回一个promise
  return new Promise(function dispatchXhrRequest(resolve, reject) {
    
    var requestData = config.data;
    var requestHeaders = config.headers;

    // 创建XHR对象
    var request = new XMLHttpRequest();

    // 初始化请求
    request.open(config.method.toUpperCase(), buildURL(config.url, config.params, config.paramsSerializer), true);

    // 指定超时时间(单位ms)
    request.timeout = config.timeout;

    // 绑定请求状态改变的监听
    request.onreadystatechange = function handleLoad() {
      // request不存在或请求状态不是4, 直接结束
      if (!request || request.readyState !== 4) {
        return;
      }

      // 准备response对象
      var responseHeaders = 'getAllResponseHeaders' in request ? parseHeaders(request.getAllResponseHeaders()) : null;
      var responseData = !config.responseType || config.responseType === 'text' ? request.responseText : request.response;
        
      //设定 response 结构
      var response = {
        data: responseData,
        status: request.status,
        statusText: request.statusText,
        headers: responseHeaders,
        config: config,
        request: request
      };

      // 根据响应状态码来确定请求的promise的结果状态(成功/失败)
      settle(resolve, reject, response);

      // 将请求对象赋空
      request = null;
    };

    // 绑定请求中断监听
    request.onabort = function handleAbort() {
      if (!request) {
        return;
      }
      // reject promise, 指定aborted的error
      reject(createError('Request aborted', config, 'ECONNABORTED', request));

      // Clean up request
      request = null;
    };

    ...
    
    // 如果配置了cancelToken
    if (config.cancelToken) {
      // 指定用于中断请求的回调函数
      config.cancelToken.promise.then(function onCanceled(cancel) {
        if (!request) {
          return;
        }
        // 中断请求
        request.abort();
        // 让请求的promise失败
        reject(cancel);
        // Clean up request
        request = null;
      });
    }

    // 发送请求, 指定请求体数据, 可能是null
    request.send(requestData);
  });
};
```

其中 `xhrAdapter()` 的 Promise 状态码设定由 `settle()` 函数来指定：

```javascript
// 根据响应状态码来确定请求的promise的结果状态(成功/失败)
settle(resolve, reject, response);
```

> `settle.js` :

```javascript
module.exports = function settle(resolve, reject, response) {
  var validateStatus = response.config.validateStatus;
  
  //如果状态码正常，即成功状态码 200-299，则返回 成功 状态的 Promise。
  if (!validateStatus || validateStatus(response.status)) {
    resolve(response);
  } else {
    //否则返回 失败状态的 Promise。
    reject(createError(
      'Request failed with status code ' + response.status,
      response.config,
      null,
      response.request,
      response
    ));
  }
};
```

`validateStatus`：设定请求成功的状态码。`200-299` 。

位于 `defaults.js`  全局配置中：

> `default.js` :

```javascript
// 判断响应状态码的合法性: [200, 299]
validateStatus: function validateStatus(status) {
  return status >= 200 && status < 300;
}
```

### 如何取消未完成的请求

取消未完成的请求这一操作在 `\lib\cancel\CancelToken.js ` 源码中实现。

先看源码：

> `CancelToken.js` :

```javascript
function CancelToken(executor) {
  if (typeof executor !== 'function') {
    throw new TypeError('executor must be a function.');
  }

  // 为取消请求准备一个promise对象, 并保存resolve函数，用于暴露给外部 xhr.js 执行取消请求的功能。
  var resolvePromise;
  this.promise = new Promise(function promiseExecutor(resolve) {
    resolvePromise = resolve;
  });

  // 保存当前token对象
  var token = this;

  // 立即执行接收的执行器函数, 并传入用于取消请求的cancel函数
  executor(function cancel(message) { // cancel 就是外部axios的 cancelToken : new CancelToken(c) 的 c 参数
    // 如果token中有reason了, 说明请求已取消
    if (token.reason) {
      return;
    }
    // 将token的reason指定为一个Cancel对象
    token.reason = new Cancel(message);
    // 将取消请求的promise指定为成功, 值为reason
    resolvePromise(token.reason);
  });
}
```

- > 注：此处的 `cancel()`  回调就是外部的 `c`  参数：
  >
  > ```javascript
  > let cancel;
  > axios({
  >     url : 'xxx',
  >     cancelToken : new CancelToken(function executor(c) {
  >         // c: 一个包含了当前已发送请求的 token 令牌的执行函数体，可用于取消该请求。
  >         cancel = c;
  >         // cancel: 将 c 传递给外部，可在外部执行 cancel() 取消指定请求。
  >     })
  > })
  > ```
  >
  > 这里的 `c ` 回调形参 == `CancelToken.js` 中的执行器传入的回调 `executor(function cancel(message){}) ` 。

> `xhr.js` :

```javascript
// 如果配置了cancelToken
if (config.cancelToken) {
   // 指定用于中断请求的回调函数
   config.cancelToken.promise.then(function onCanceled(cancel) { // cancel === token.reason
      if (!request) {
        return;
      }
      // 中断请求
      request.abort();
      // 让请求的promise失败
      reject(cancel);
      // Clean up request 清除未完成 pending 状态的请求。
      request = null;
   });
}
```

#### 执行过程

- 在 `xhr.js`  中，首先判断 `config` 配置对象是否传入了 `cancelToken` 为当前 `axios` 发送的请求定义取消请求的功能。

- 接着调用 `CancelToken.js`  暴露出来的 `promsie` 来实现取消请求的功能。

  - `axios` 通过两个 Promise 来实现取消请求的操作。

    - **一个为  `axios`  发送请求的 Promise，一个则是 `CancelToken,js` 内部定义的 Promise。后者是一个只保存了 `fulfilled`成功 状态的 Promise ，目的是为了暴露给外部的 `xhr.js` 调用 `then` ，在成功回调中，实现取消请求的操作。**

    - ```javascript
      var resolvePromise;
      this.promise = new Promise(function promiseExecutor(resolve) {
        resolvePromise = resolve; //保存成功回调
      });
      ```

      - > 因为如果暴露的是 失败状态 的 Promise ，则会传递一个多余的回调【 then 默认第一个参数为 `onResolved` 成功回调】。

    - > **之所以暴露的是 Promise ，是因为可利用 `then`  链来传递对应的回调以及 失败原因 `reason` 。**

- 在 `CancelToken.js` 中，执行外部 `axios` 传入的 `executor` 执行器，并定义对应的 `cancel()` 回调，也就是外部 `axios`  中的 `c` 回调形参。

  - 首先创建了一个 `Cancel()` 对象，并传入 `message` 错误信息，`message` 即 外部的 `axios()`  执行的 `cancel('强制取消请求')`  取消请求传入的 `强制取消请求` 错误信息。

    - ```javascript
      let cancel;
      axios();
      cancel('强制取消请求'); //取消请求
      ```

    - 并作为 `token.reason`  存储，`token.reason` 为取消请求的提示信息，用于传入给暴露给外部 `xhr.js` 的 promise 成功回调中用于 `reject()`  修改失败状态函数的错误信息。

      - ```javascript
        // 将token的reason指定为一个Cancel对象
        token.reason = new Cancel(message);
        // 将取消请求的promise指定为成功, 值为reason
        resolvePromise(token.reason);
        ```

      - > 传递给外部 `xhr.js` 的提示信息 `cancel` ：

      - ```javascript
        reject(cancel);
        ```

  - 最后，`xhr.js`  通过调用 `request.abort()`  中断当前请求，同时执行`reject(cancel)`  将当前请求的 Promise 改为 失败状态，并清空当前 请求状态为 `pending` 的未完成的请求。


#### 简单理解

1、当配置了 `cancelToken`  对象时，保存 cancel 函数

​	⑴ 创建一个用于将来中断请求的 cancelPromise

​	⑵ 并定义了一个用于取消请求的 cancel 函数

​	⑶ 将 cancel 函数传递出来

2、调用 cancel() 取消请求

​	⑴  执行 cancel() 函数，传入错误信息 message

​	⑵  内部会让 cancelPromise 变为成功，且成功的值为一个 Cancel 对象

​	⑶  在 cancelPromise 的成功回调中中断请求，且让发送请求的 Promise 失败，失败的 reason 为 Cancel 对象

#### 代码执行过程图解

![](axios-media/axios 取消请求源码执行过程理解.png)