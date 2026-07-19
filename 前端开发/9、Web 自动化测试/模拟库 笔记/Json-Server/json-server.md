# json-server

## 概念

json-server 是为前端人员快速开发而用于模拟后台接口路由的一个服务工具。

### 使用场景

当前端人员开发完页面，需要调用后台接口，但后台接口还未编写完时，此时可通过 json-server ，让前端人员自己模拟所需要的接口并测试。

通常会使用 json-server 来模拟后台接口路由，Mock.js 来模拟接口返回的数据结构。

## 开始使用

### 全局安装

npm install -g json-server

### 接口 .json 文件编写

在项目目录下，创建一个 `xx.json`  文件，作为路由接口的配置信息，该 `.json` 文件中包含了 `接口路由` + `返回数据` 的组成。

- 格式

  {
  	'router 路由' : [{... 返回的响应数据}]
  }

### 启动 json-server

> json-server db.json

执行完这条指令之后，json-server 就会以 xx.json 文件提供的信息来启动对应的接口路由。

### 配置 json-server

支持以下配置：

{
	"port" : <端口号>,
	"watch": [true/false], //是否监听 xx.json  文件的更新
	"static" : <Server 提供的静态资源目录>
}

## Mock.js + json-server 实例

### Mock.js

//生成数据并写入到 db.json 文件中
const Mock = require('mockjs');

var data = Mock.mock({
    'users|10' : [
        {
            'id|+1' : 1,
            'username' : '@cname',
            'age' : '@natural(16,35)',
            'address' : "@county(true)",
            'phone' : '@integer(11)'
        }
    ],
    'address|10' : [
        {
            'home' : '@region'
        }
    ]
});

require('fs').writeFile('./db.json',JSON.stringify(data),(error,data)=> {
    if(error) return;
});

### db.json

{
    "users": [{
        "id": 1,
        "username": "邹秀英",
        "age": 17,
        "address": "山西省 运城市 新绛县",
        "phone": 4109942913729874
    }, {
        "id": 2,
        "username": "何磊",
        "age": 32,
        "address": "黑龙江省 黑河市 五大连池市",
        "phone": 177415510705307
    }, {
        "id": 3,
        "username": "邓军",
        "age": 33,
        "address": "云南省 西双版纳傣族自治州 景洪市",
        "phone": 3129072601175161
    }, {
        "id": 4,
        "username": "毛平",
        "age": 18,
        "address": "黑龙江省 伊春市 五营区",
        "phone": 7767859796007900
    },....
}

### json-server.json

{
    "port" : 3001,
    "watch" : true,
    "static" : ""
}

## 查询参数

当配置好 db.json 之后，即可正常输入 GET 请求参数来获取想要的数据段。

### . 深层访问

xx.xx ：当 json 数据为嵌套结构时，可通过来访问指定的属性数据。
示例：
localhost:3001/users?address.city='郴州'

### 分页

_page：页数
_limit：数据条数

示例：
http://localhost:3001/users?_page=1&_limit=5

### 排序

_sort：要排序的字段
_order：
desc：降序
asc：升序

示例：
localhost:3001/users?_sort=age&_order=desc

要指定多个排序字段，采用 ，逗号分隔。
示例：
localhost:3001/users?_sort=age,phone&_order=desc,asc

### 范围

_start：范围值开始
_end：范围值结束
_limit：数据条数
作用：返回字段值为 _start 到 _end 的 _limit 条数据。

示例：
GET /posts/1/comments?_start=20&_end=30

### 全文检索

q：检索字段
作用：返回符合 q 查询字段值的数据。

示例：
localhost:3001/users?q=邹秀英

### 条件过滤

- 范围大小

  _gte：等价于 >
  _lte：等价于 <
  
  示例：
  localhost:3001/users?age_lge=15&age_lte=25
  
  > 返回 age 值 > 15 且 < 25 的数据

- 排除

  _ne：要排除的字段值
  
  作用：通过 _ne 指定要排除的字段值，并返回其他数据。
  
  示例：
  localhost:3001/users?id_ne=1

- 模糊过滤

  _like ：要模糊查询的值。
  
  示例：
  localhost:3001/users?address_like=黑龙江省

### 数据库

/db：直接访问 /db 路径表示获取到所有数据。

### 主页

/：输入 / 直接访问主页，即 index.html。

通常静态资源文件目录为 public。

## 更多指令

### 替换端口

json-server --watch db.json 3004

作用：启动 db.json 文件为 3004 服务端口。

### 静态资源服务

默认情况下，当前项目目录的 ./public 为静态资源目录。
若想要配置其他目录，则输入：
json-server db.json --static ./some-dir

### 远程加载

json-server http://example.com/file.json 
将远程的 json 文件作为接口数据。

### JS 动态生成数据

由 .js 文件来生成随机接口数据，并指定为接口文件，而不再是 db.json。

示例：
module.exports = ()=> {
    const data = {users : []};
    for(let i = 0; i < 10; i++){
        data.users.push({id : i,name : `user ${i}`});
    }
    return data;
}

>>> json-server index.js

