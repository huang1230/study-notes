# Mock.js

## 概念

随着前后端分离的概念越来越流行，前端逐渐脱离后端而不再依赖；在工作中，当前端人员调用后端接口时，发现后端接口还未编写完成，此时就可以通过 Mock.js 来模拟前端所需要的数据接口，它支持随机生成各种类型的数据（数字、字符串、图片....），从而独立开发，尽早完成该接口的任务。

## 引入

Mock.js 官网：http://mockjs.com/

安装：npm install mockjs
引入：const Mock = require('mockjs');
使用：var data = Mock.mock({...});
data：随机生成的 “假” 数据。

## 数据定义规范

Mock.js 根据输入项生成不同类型的数据，主要支持以下两种模式规范：

### 数据模板定义

语法：

"<name>|<rule>" : <value>

name : 数据项名
rule：规则
value：数据值

如下：

- String

	- ‘name|min-max’ ：string

	  随机生成 min - max 位数的 string 字符串。

		- 示例

		  var data = Mock.mock({
		      'string|1-3' : 's'
		  });
		  
		  console.log(data); //{ string: 'ss' }

	- 'name|count'：string

	  生成重复了 count 次数的 name 字符串。

		- 示例

		  var data = Mock.mock({
		      'name|2' : 'Jack'
		  });
		  
		  console.log(data); //{ name: 'JackJack' }

- Number

	- ‘name|+1'：number

	  在 number 的基础上每次自增 1 。
	  
	  注意：该模板符需要为数组列表时才有效。

		- 示例

		  var data = Mock.mock({
		    'list|1-10' : [{
		        "number|+1": 11
		    }]
		  });
		  
		  console.log(data); // { list: [ { number: 11 } ....] }

	- 'name|min-max' ：number

	  生成一个值范围在 min - max 的随机数。

		- 示例

		  var data = Mock.mock({
		    'name|1-100' : 33
		  });
		  
		  console.log(data); //{ name: 54 }

	- 'name|min-max.dmin-dmax'：number

	  生成一个大小在 min-max 的随机数，它会保留一个大小范围在 dmin-dmax 的小数。
	  
	  若 min-max 为固定的数，则在固定数后面添加一个 dmin-dmax  的小数。

		- 示例

		  var data = Mock.mock({
		      'count|1-100.1-10' : 10,
		      'num|123.1-10' : 10
		  });
		  
		  console.log(data); //{ count: 75.451497, num: 123.15 }

- Boolean

	- 'name|1' ： boolean

	  生成 true / false 的概率都是 2/1

	- 'name|2-4' ：boolean

	  生成的 true 的概率是 2，生成 false 的概率是 4,。

- Object

	- 'name|count'：object

	  只保留 count 条 object 类型的数据。

		- 示例

		  var data = Mock.mock({
		      'obj|1' : {
		          '33' : '上海市',
		          '2' : '北京市',
		          '21' : '郴州市'
		      }
		  });
		  
		  console.log(data); //{  obj: { '2': '北京市' } }

	- 'name|min-max'：object

	  只保留 min-max 条 object 类型的数据。

		- 示例

		  var data = Mock.mock({
		      'obj|1-4' : {
		          '33' : '上海市',
		          '2' : '北京市',
		          '21' : '郴州市'
		      }
		  });
		  
		  //obj: { '2': '北京市', '21': '郴州市' }

- Array

	- 'name|1'：array

	  从 array 中随机挑选 1 个元素返回。

		- 示例

		  var data = Mock.mock({
		      'arr|1': [
		          'AMD',"CMD","UMD","ES6"
		      ]
		  });
		  
		  console.log(data); //arr: 'ES6'

	- 'name|count'：array

	  生成一个重复 count 次数的 array 新数组。
	  
	  注：count 必须 > 1，否则就变成了其他语法。

		- 示例

		  var data = Mock.mock({
		      'arrs|2' : [{
		          "person" : 'Jack'
		      }]
		  });
		  
		  console.log(data); //arrs: [ { person: 'Jack' }, { person: 'Jack' } ]

	- 'name|min-max'：array

	  生成一个重复次数为 min-max 的 array 新数组。

		- 示例

		  var data = Mock.mock({
		      'list|1-10': [
		          {
		              'name' : 'Jack',
		              'age' : 12
		          }
		      ]
		  });
		  
		  console.log(data); 
		  /**
		  list: [
		      { name: 'Jack', age: 12 },
		      { name: 'Jack', age: 12 },
		      { name: 'Jack', age: 12 },
		      { name: 'Jack', age: 12 }
		    ]
		   */

- Function

	- 'name':function

	  生成一个由 function 函数执行生成的数据。【可调用 Mock 的其他虚拟数据对象】

		- 示例

		  var data = Mock.mock({
		       'replace|1-5' : 'XS',
		       'get' : function (){
		           return this.replace;
		       }
		   });
		  
		  console.log(data); //{ replace: 'XSXS', get: 'XSXS' }

- RegExp

  - **'name' : regexp**

    生成一个符合 regexp 正则规范的随机数据。

  	- 示例

  	  ```javascript
  	  var data = Mock.mock({
  	       'number' : /([\d]){5,10}/g
  	   });
  	  
  	  console.log(data); //{ number: '2355553299' }
  	  ```

- Path

  通过 @ 占位符获取到当前 Mock 对象中指定绝对/相对路径下的数据值。

	- 绝对路径

	  支持通过 @/net/xx 的语法获取到当前 Mock 对象中指定对象绝对路径下的数据值。

		- 示例

		  var data = Mock.mock({
		       'replace|1-5' : 'XS',
		       'get' : function (){
		           return this.replace;
		       },
		       'net' : {
		           'a' : {
		               'b' : {
		                   'c' : {
		                       'name' : 'Jack'
		                   }
		               }
		           }
		       },
		       'absolutePath' : '@/get @/net/a/b/c/name'
		   });
		  
		  console.log(data); //{absolutePath: 'XSXSXS Jack'}

	- 相对路径

	  支持通过 @../../net/xxx 的语法获取到当前 Mock 对象中指定对象相对路径下的数据值。

		- 示例

		  var data = Mock.mock({
		       'replace|1-5' : 'XS',
		       'get' : function (){
		           return this.replace;
		       },
		       'net' : {
		           'a' : {
		               'b' : {
		                   'c' : {
		                       'name' : 'Jack'
		                   }
		               },
		               'relativePath' : '@../../../get @../../../absolutePath'
		           }
		       },
		       'absolutePath' : '@/get @/net/a/b/c/name'
		   });
		  
		  console.log(data); //net: { a: { b: [Object], relativePath: 'XSXSXS XSXSXS @net/a/b/c/name' } }

### 数据占位符定义

- Mock.Random

  Mock.Random 是一个全局工具类。它提供了许多全局方法，用于随机生成各种数据。它有两种形式：
  在全局环境下，直接调用 Random.xxx() 方法随机生成对应类型的数据。
  当在 Mock.mock() 方法中（数据模板）使用时，就是通过 @ 占位符的形式来随机生成。

	- 全局方法

	  Mock.Random 工具类提供生成的基本数据类型/方法主要有以下几种：

		- Basic

		  基本数据类型：
		  boolean
		  natural（自然数。>= 0 的整数）
		  integer
		  float
		  character
		  string
		  range（整形数据）

			- Random.boolean( min?, max?, current? )

			  随机生成一个 true 为 min，false 为 max 概率的 boolean 数据，默认初始值为 current。
			  
			  示例：
			  
			  var Random = Mock.Random;
			  
			  var data = {
			      'i' : Random.boolean(8,2,false)
			  };
			  
			  console.log(data); //{ i: false }

			- Random.natural( min?, max? )

			  随机生成一个值大小为 min-max 的自然数。
			  
			  示例：
			  
			  var Random = Mock.Random;
			  
			  var data = {
			      'natural' : Random.natural(100,1000)
			  };
			  
			  console.log(data); //{ nutural: 662  }

			- Random.integer( min?, max? )

			  随机生成一个大小为 min-max 的数值。
			  
			  示例：
			  var Random = Mock.Random;
			  
			  var data = {
			      'integer' : Random.integer(-50,100)
			  };
			  
			  console.log(data); //{ integer: 15  }

			- Random.float( min?, max?, dmin?, dmax? )

			  随机生成一个大小为 min-max 的数值，它会保留 dmin-dmax 个小数位。
			  
			  示例：
			  var Random = Mock.Random;
			  
			  var data = {
			      'float' : Random.float(30,70,1,3)
			  };
			  
			  console.log(data); //{ float: 33.68   }

			- Random.character( pool? )

			  随机生成一个字符。
			  
			  可给定以下参数：
			  
			  lower：小写字母
			  upper：大写字母
			  number：数字字母
			  symbol：其他特殊字符
			  string 字符串：随机挑选一个字符返回
			  
			  示例：
			  var Random = Mock.Random;
			  
			  var data = {
			      'character' : [
			          Random.character('lower'),
			          Random.character('upper'),
			          Random.character('number'),
			          Random.character('symbol'),
			          Random.character('dwadwas')
			      ]
			  };
			  
			  console.log(data); //character: [ 'c', 'J', '1', '$', 'a' ]

			- Random.string( pool?, min?, max? )

			  随机生成一个个数为 min-max 的字符串。
			  
			   poor 参数可给定以下值：
			  lower：小写字母
			  upper：大写字母
			  number：数字字母
			  symbol：其他特殊字符
			  string 字符串：随机挑选一个字符返回
			  
			  示例：
			  var Random = Mock.Random;
			  
			  var data = {
			      'string' : [
			          Random.string('lower',5),
			          Random.string('upper',4),
			          Random.string('number',3),
			          Random.string('symbol',2),
			          Random.string('dwadwas',1)
			      ]
			  };
			  
			  console.log(data); //string: [ 'wlggr', 'EGIT', '184', '(*', 'w' ]

			- Random.range(start?, stop, step?)

			  生成一个数组项为 start - stop 值的数组，可指定每次添加都跳过 step 值。
			  
			  示例：
			  var Random = Mock.Random;
			  
			  var data = {
			      'range' : Random.range(1,10,2)
			  };
			  
			  console.log(data); //range: [ 1, 3, 5, 7, 9 ]

		- Date

		  日期数据类型。支持以下占位符：
		  yy：年
		  MM : 月
		  dd：日
		  HH：时
		  mm：分
		  ss：秒
		  
		  如：yyyy-MM-dd HH:mm:ss （年-月-日 时:分:秒）

			- Random.date( format? )

			  根据指定 format 日期格式随机生成一个日期字符串。
			  
			  注：仅支持  年月日。
			  
			  
			  示例：
			  var data = {
			      'date' : Random.date('yyyy-MM-dd'),
			      'date2' : Random.date('yy-MM-dd'),
			      'date3' : Random.date('y-M-d'),
			  }
			  
			  console.log(data); //{ date: '1973-04-28', date2: '93-12-17', date3: '03-3-17' }

			- Random.time( format? )

			  根据指定 format 日期格式，随机生成一个时钟日期字符串。
			  
			  A : 大写 PM（晚上）/AM（白天）
			  a ：小写 PM（晚上）/AM（白天）
			  它会根据生成的时间自动判断 PM or AM 。
			  
			  注：仅支持 时分秒。
			  
			  示例：
			  var data = {
			      'time' : Random.time('a HH:mm:ss'),
			      'time2' : Random.time('A H:m:s'),
			  }
			  
			  console.log(data); //{ time: 'pm 18:34:06', time2: 'AM 6:36:16'}

			- Random.datetime( format? )

			  根据传入的 format 日期格式生成一个随机的日期字符串。【年-月-日 时:分:秒】
			  
			  示例：
			  var data = {
			      'datetime' : Random.datetime('yyyy-MM-dd HH:mm:ss')
			  }
			  
			  console.log(data); //{ datetime: '2006-07-02 23:31:10'}

			- Random.now( unit?, format? )

			  生成一个表示当前时间的日期字符串。
			  unit ：表示只精确到某个部分时间段。
			  format：表示可显示的部分时间段。
			  unit 可传入以下参数值：
			  year
			  month
			  week
			  day
			  hour
			  minute
			  second
			  format 可传入以下参数值：
			  yyyy-MM-dd HH:mm:ss SS
			  
			  示例：
			  var data = {
			      'now' : [
			          Random.now(),
			          Random.now('year'),
			          Random.now('month'),
			          Random.now('week'),
			          Random.now('day'),
			          Random.now('hour'),
			          Random.now('minute'),
			          Random.now('second','yyyy-MM-dd HH:mm:ss SS'),
			      ]
			  }
			  
			  console.log(data); 
			  
			  /**
			  now: [
			      '2021-10-09 16:38:29',
			      '2021-01-01 00:00:00',
			      '2021-10-01 00:00:00',
			      '2021-10-03 00:00:00',
			      '2021-10-09 00:00:00',
			      '2021-10-09 16:00:00',
			      '2021-10-09 16:38:00',
			      '2021-10-09 16:38:29 000'
			    ]
			   */

		- Image

		  随机生成一个图片的网址字符串。

			- Random.image( size?, background?, foreground?, format?, text? )

			  随机生成一个图像网址字符串。
			  参数列表：
			  size：图像大小 （400x100）
			  background：图像背景色
			  foreground：字体颜色
			  format：图像后缀格式
			  text：图形文字
			  
			  示例：
			  var data = {
			      'image' : Random.image('400x200','#F3as62','#FFF','png','Hello')
			  }
			  
			  console.log(data); //{ image: 'http://dummyimage.com/400x200/F3as62/FFF.png&text=Hello' }

			- Random.dataImage( size?, text? )

			  生成一个只带 size 图像大小和 text 图像文本的图像网址字符串。

		- Color

		  随机生成一组 Color 颜色值。支持的解析规则有：rgb、hex、hsl。

			- Random.color()

			  随机生成一个 16进制的 颜色值。
			  
			  示例：
			  var data = {
			      'color' : Random.color()
			  }
			  
			  console.log(data); //{ color: '#79f2d5' }

			- Random.hex()

			  随机生成一个 16 进制的颜色值。
			  
			  示例：
			  var data = {
			      'hex' : Random.hex()
			  }
			  
			  console.log(data); //{ hex:: '#79f2d5' }

			- Random.rgb()

			  随机生成一个 rgb 规范的颜色值。
			  
			  示例：
			  var data = {
			      'rgb' : Random.rgb(),
			  }
			  
			  console.log(data); //{ rgb: 'rgb(121, 154, 242)' }

			- Random.rgba()

			  随机生成一个 rgba 规范的颜色值。
			  
			  示例：
			  var data = {
			      'rgba' : Random.rgba(),
			  }
			  
			  console.log(data); //{ rgb: 'rgb(121, 154, 242,0.90)' }

			- Random.hsl()

			  随机生成一个 hsl 规范的颜色值。
			  
			  示例：
			  var data = {
			      'hsl ' : Random.hsl (),
			  }
			  
			  console.log(data); //{ hsl : 'hsl(160, 82, 71)' }

		- Text

		  随机生成一段文本字符串。

			- Random.paragraph( min?, max? )

			  随机生成一篇英文文章内容。

			- Random.cparagraph( min?, max? )

			  随机生成一篇中文文章内容。

			- Random.sentence( min?, max? )

			  随机生成一条单词个数为 min-max 的英文句子。

			- Random.csentence( min?, max? )

			  随机生成一条字数为 min-max 的中文句子。

			- Random.word( min?, max? )

			  随机生成一块长度为 min-max 的英文文本字符串。

			- Random.cword( pool?, min?, max? )

			  随机生成一块长度为 min-max 的中文文本字符串。

			- Random.title( min?, max? )

			  随机生成一个单词个数为 min-max 的英文标题文本。

			- Random.ctitle( min?, max? )

			  随机生成一个字数为 min-max 的中文标题文本。

			- 示例

			  var text = {
			      '文章内容' : {
			          'paragraph' : Random.paragraph(),
			          'cparagraph' : Random.cparagraph()
			      },
			      '句子' : {
			          'sentence' : Random.sentence(),
			          'csentence' : Random.csentence()
			      },
			      '文本块' : {
			          'word' : Random.word(),
			          'cword' : Random.cword()
			      },
			      '标题' : {
			          'title' : Random.title(),
			          'ctitle' : Random.ctitle()
			      }
			  }
			  
			  console.log(text);
			  
			  /*
			  {
			   '文章内容': {
			    paragraph: 'Nymtix ctdl kenzkkwc tjnjk eaevyh dcftceautf yckhb wvvggmty ' +
			     'jsektuky xpmy rrkyb eybbjpss mbfpr zoqisiu bcxii luoab ' +
			     'tvwycjozvb. Owchyl rio uigckf jlhzh akvm vlmmundjo hhwxryui lnj ' +
			     'xyfwo aouc sbpqtkv zovmwrzy saik gege. Mvrfaargp rfnlowecn ' +
			     'mwrscliyv brbvpcsf ewqn fdfybmp sosuf kfhtnxv eevl dwvkswngb ' +
			     'rqmjnvdj tsqdn ntgzsigu.',
			    cparagraph: '划京难界元主精备具己今光题布治将。里单高何性决业年干油术全群装证。派使增形放领入造满越段表量将。般住处使须联能者子东值按你自按。达心相几元反主科府律数
			  定面影百。'
			   },
			   '句子': {
			    sentence: 'Irz loylsy khohdx xffbpgg ccwbi kpteg oqrml omvslgiljb opjrn ' +
			     'exoyov cynphsj mdqdyfavgc etqvejvsc oqjrvnqv orgmshg ucqdem ' +
			     'eftqpeek.',
			    csentence: '军器龙相接管结众造族近看月效表识必。'
			   },
			   '文本块': { word: 'woj', cword: '照' },
			   '标题': {
			    title: 'Oodwajx Axrlbckct Xviwfdwn Bpuc Skxvpv Ibsyrs Cdpmteuugt',
			    ctitle: '收音际点当进'
			   }
			  }
			  */

		- Name

		  随机生成一个中/英文名称。

			- Random.first()

			  随机生成一个英文名的姓。

			- Random.last()

			  随机生成一个英文名称的名字。

			- Random.name( middle? )

			  随机生成一个英文名称。

			- Random.cfirst()

			  随机生成一个中文姓。

			- Random.clast()

			  随机生成一个中文名。

			- Random.cname()

			  随机生成一个中文姓名。

			- 示例

			  var Name = {
			      '英文名' : {
			          'first' : Random.first(),
			          'last' : Random.last(),
			          'name' : Random.name()
			      },
			      '中文名' : {
			          'cfirst' : Random.cfirst(),
			          'clast' : Random.clast(),
			          'cname' : Random.cname()
			      }
			  }
			  
			  console.log(Name);
			  /*
			  {
			    '英文名': { first: 'Christopher', last: 'Lopez', name: 'Elizabeth Hall' },
			    '中文名': { cfirst: '孟', clast: '涛', cname: '谭刚' }
			  }
			  */

		- Web

		  随机生成一组 Web URL 地址组成的字符串。

			- Random.url()

			  随机生成一组 url 地址。

			- Random.domain()

			  随机生成一个网址域名。

			- Random.protocol()

			  随机生成一个协议。

			- Random.tld()
			- Random.email()

			  随机生成一组 Email 邮箱。

			- Random.ip()

			  随机生成一个 IP 地址。

			- 示例

			  var Web = {
			      'url' : Random.url(),
			      'domain' : Random.domain(),
			      'protocol' : Random.protocol(),
			      'tld' : Random.tld(),
			      'email' : Random.email(),
			      'ip' : Random.ip()
			  }
			  
			  console.log(Web);
			  /*
			  {
			    url: 'cid://eloeiq.ni/lojrjseltl',
			    domain: 'hetgxbmlli.org.cn',
			    protocol: 'gopher',
			    tld: 'pf',
			    email: 'c.ygcu@kfsklxq.pa',
			    ip: '135.163.232.31'
			  }
			  */

		- Address

		  随机生成一组地址字符串。

			- Random.region()

			  随机生成一个方向区域。

			- Random.province()

			  随机生成一个省份。

			- Random.city( prefix? )

			  随机生成一个城市。
			  
			  若 prefix 为 true，则为省份+城市。

			- Random.county( prefix? )

			  随机生成一个区县。
			  
			  若 prefix 为 true，则为省份+城市+区县。

			- Random.zip()

			  随机生成一个邮政编码。

			- 示例 

			  var Address = {
			      'region' : Random.region(),
			      'province' : Random.province(),
			      'city' : Random.city(),
			      'county' : Random.county(),
			      'zip' : Random.zip()
			  }
			  
			  console.log(Address);
			  
			  /*
			  {
			    region: '华东',
			    province: '上海',
			    city: '山南地区',
			    county: '青神县',
			    zip: '231677'
			  }
			  */

		- 其他

			- Random.capitalize( word )

			  返回一个 word 首字母大写的字符串。

			- Random.upper( str )

			  返回一个 word 字母大写的字符串。

			- Random.lower( str )

			  返回一个 word 字母小写的字符串。

			- Random.guid()

			  随机生成一串 uuid 加密字符串。

			- Random.id()

			  随机生成一串  id 字符串。

			- Random.increment( step? )

			  每次执行 increment 都 +1，可指定每次+1 所跳跃的 step 步数。

			- Random.pick(arr?)

			  从给定的 arr 数组中随机挑选一个数组项作为结果返回。
			  
			  示例：
			  var data = Random.pick(['男','女']);
			  console.log(data); // 男

			- 示例

			  var Other = {
			      'capitalize' : Random.capitalize('hello'),
			      'upper' : Random.upper('hello'),
			      'lower' : Random.lower('HELLO'),
			      'guid' : Random.guid(),
			      'id' : Random.id(),
			      'increment' : Random.increment()
			  }
			  
			  console.log(Other);
			  
			  /*
			  {
			    capitalize: 'Hello',
			    upper: 'HELLO',
			    lower: 'hello',
			    guid: '2124dABd-BA40-B1D0-298b-e44dF4896f89',
			    id: '350000200502091771',
			    increment: 1
			  }
			  */

	- 数据模板占位符

	  模板占位符：就是将 Random 类的全局方法变为了在 Mock.mock() 方法中使用。
	  只需将 Random. 替换为 '@' 字符即可，其他一切规则一致。

		- 示例

		  const Mock = require('mockjs');
		  
		  var data = Mock.mock({
		      'Basic' : {
		          'boolean' : {
		              '1' : '@boolean',
		              '2' : '@boolean(1,4,true)'
		          },
		          'natural' : {
		              '1' : '@natural',
		              '2' : '@natural(10000)'
		          },
		          'integer' : {
		              '1' : '@integer',
		              '2' : '@integer(100,200)'
		          },
		          'float' : {
		              '1' : '@float',
		              '2' : '@float(1,50,1,3)'
		          },
		          'character' : {
		              '1' : '@character',
		              '2' : "@character('lower')",
		              '3' : "@character('upper')",
		              '4' : "@character('number')",
		              '5' : "@character('symbol')",
		              '6' : "@character('jacks')"
		          },
		          'string' : {
		              '1' : '@string',
		              '2' : "@string(4)",
		              '3' : "@string('lower',5)",
		              '4' : "@string('upper',5)",
		              '5' : "@string('number',5)",
		              '6' : "@string('symbol',5)",
		              '7' : "@string('jacks',5)",
		          },
		          'range' : {
		              '1' : '@range',
		              '2' : "@range(1,10)",
		              '3' : "@range(1,10,2)"
		          }
		      },
		      'Date' : {
		          'date' : {
		              '1' : '@date',
		              '2' : "@date('yyyy-MM-dd')"
		          },
		          'time' : {
		              '1' : "@time",
		              '2' : "@time('HH:mm:ss SS')"
		          },
		          'datetime' : {
		              '1' : '@datetime',
		              '2' : "@datetime('yyyy-MM-dd HH:mm:ss SS')"
		          },
		          'now' : {
		              '1' : '@now',
		              '2' : "@now('year')",
		              '3' : "@now('month')",
		              '4' : "@now('week')",
		              '5' : "@now('day')",
		              '6' : "@now('hour')",
		              '7' : "@now('minutes')",
		              '8' : "@now('seconds')"
		          }
		      },
		      'Image' : {
		          '1' : '@image',
		          '2' : "@image('400x100','#FA56ac','#ccc','png','hello')"
		      },
		      'Color' : {
		          '1' : '@color',
		          '2' : "@hex()",
		          '3' : '@rgb',
		          '4' : '@rgba',
		          '5' : '@hsl'
		      },
		      'Text' : {
		          '1' : '@paragraph',
		          '2' : '@cparagraph',
		          '3' : '@sentence',
		          '4' : '@csentence',
		          '5' : '@word',
		          '6' : "@cword",
		          '7' : '@title',
		          '8' : '@ctitle'
		      },
		      'Name' : {
		          '1' : '@first',
		          '2' : '@last',
		          '3' : '@name',
		          '4' : '@cfirst',
		          '5' : '@clast',
		          '6' : '@cname'
		      },
		      'Web' : {
		          '1' : '@url',
		          '2' : '@domain',
		          '3' : '@protocol',
		          '4' : '@tld',
		          '5' : '@email',
		          '6' : '@ip'
		      },
		      'Address' : {
		          '1' : '@region',
		          '2' : '@province',
		          '3' : '@city',
		          '4' : '@county',
		          '5' : '@county(true)',
		          '6' : '@city(true)',
		          '7' : '@zip'
		      },
		      'Other' : {
		          '1' : "@lower('HELLO')",
		          '2' : "@upper('hello')",
		          '3' : "@capitalize('hello')",
		          '4' : '@guid',
		          '5' : '@id',
		          '6' : '@increment'
		      }
		  });
		  
		  console.log(data);

			- 结果

			  {
			      "Basic": {
			          "boolean": {
			              "1": true,
			              "2": false
			          },
			          "natural": {
			              "1": 4552353413646976,
			              "2": 4288022716564148
			          },
			          "integer": {
			              "1": -5231133154721740,
			              "2": 122
			          },
			          "float": {
			              "1": 6977575691788761,
			              "2": 13.74
			          },
			          "character": {
			              "1": "l",
			              "2": "n",
			              "3": "R",
			              "4": "6",
			              "5": "@",
			              "6": "s"
			          },
			          "string": {
			              "1": "u&[xJy",
			              "2": "WlRp",
			              "3": "ljnlq",
			              "4": "DFWGM",
			              "5": "50047",
			              "6": "$*^#",
			              "7": "ajkac"
			          },
			          "range": {
			              "1": [],
			              "2": [1, 2, 3, 4, 5, 6, 7, 8, 9],
			              "3": [1, 3, 5, 7, 9]
			          }
			      },
			      "Date": {
			          "date": {
			              "1": "2005-12-28",
			              "2": "2003-01-23"
			          },
			          "time": {
			              "1": "06:39:56",
			              "2": "00:33:00 271"
			          },
			          "datetime": {
			              "1": "1979-07-01 09:40:55",
			              "2": "1990-10-27 11:27:02 724"
			          },
			          "now": {
			              "1": "2021-10-11 09:28:05",
			              "2": "2021-01-01 00:00:00",
			              "3": "2021-10-01 00:00:00",
			              "4": "2021-10-10 00:00:00",
			              "5": "2021-10-11 00:00:00",
			              "6": "2021-10-11 09:00:00",
			              "7": "2021-10-11 09:28:05",
			              "8": "2021-10-11 09:28:05"
			          }
			      },
			      "Image": {
			          "1": "http://dummyimage.com/88x31",
			          "2": "http://dummyimage.com/400x100/FA56ac/ccc.png&text=hello"
			      },
			      "Color": {
			          "1": "#79baf2",
			          "2": "#def279",
			          "3": "rgb(226, 121, 242)",
			          "4": "rgba(121, 242, 191, 0.01)",
			          "5": "hsl(17, 82, 71)"
			      },
			      "Text": {
			          "1": "Rxemnots ivmzb zlmq budsiut lihrwm endtnvxl yogpjli wwifs blklef ztspf tfzppat rxbfqkdu wcon cxxiw. Pyhiq ilcc bdzbrqjd ekomfffpt byiutvyc rdizph uibgsej reueljbn ejkflxx nxxntlyh fsobfpsdo ipyuwkuwoj fhf tuxpsw vfvbvf. Ydfovosx rbnb ejweqv sgytoec hyiymw eghgq jrgmlg oduc ncysep gepb kyqlklnve gkynufjiv pjaq ohnngsire fmvzyegrcn ywingp.",
			          "2": "效中求日造多派身风院规采。百发共积电江人部相何山复维。律议实接积来据更重将且系么对铁。领品做六亲山养去单有置报。",
			          "3": "Pukcsyn idurqhtj whvin mdd tgbk evuglok kwdcgtkqwv swnobyqaym ttnen uxwf ceevrsxu iiz xpndwftuux bwyklqq refsph iocuhcjtqp kpdeywq szfttsd.",
			          "4": "即而阶子山自决非社感书斗县。",
			          "5": "peelgdf",
			          "6": "九",
			          "7": "Mqibogjkn Shuypki Aumplvjuk Iqqelbrw Mwimwniuhb The Ljlixln",
			          "8": "增果发派"
			      },
			      "Name": {
			          "1": "Shirley",
			          "2": "Anderson",
			          "3": "Anthony Young",
			          "4": "罗",
			          "5": "军",
			          "6": "段静"
			      },
			      "Web": {
			          "1": "mid://uqph.bt/bhgym",
			          "2": "jomorq.zr",
			          "3": "gopher",
			          "4": "gd",
			          "5": "t.hcclajsbv@vxmrrl.it",
			          "6": "111.160.163.124"
			      },
			      "Address": {
			          "1": "西南",
			          "2": "河北省",
			          "3": "上海市",
			          "4": "顺昌县",
			          "5": "辽宁省 营口市 老边区",
			          "6": "海南省 三亚市",
			          "7": "110417"
			      },
			      "Other": {
			          "1": "hello",
			          "2": "HELLO",
			          "3": "Hello",
			          "4": "EA7C9595-e70f-bdcc-5EaB-CC3f57dbB954",
			          "5": "370000200508262926",
			          "6": 1
			      }
			  }

