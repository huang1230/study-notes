# ECMAScript6【2015】

#### ECMAScript 简介

​	ECMA 是欧洲计算机制造商协会(European Computer ManufacturersAssociation，简称ECMA，是一个很具有权威性的计算机协会。

​	在JavaScript 发展历程当中，最早期 NetScape 公司 开发出的JavaScript 1.0 版本，它想让全世界都知道这门语言并使用，于是提交给了 ECMA协会一个草案，想要以此提高JavaScript的知名度以及权威，并成为脚本语言的国际化标准规范，之后ECMA 协会便组成了一个技术委员会，共同商讨制定了一个脚本语言的规范 叫做： ECMAScript。自此第一版的 JavaScript1.0 成为了 第一个实现 ECMAScript的脚本语言，所以，在当时 JavaScript 也叫 ECMAScript。不过这个规范也是不断发展的，第一版规范叫做 ECMA-262，现在则以 es+ 年份来命名，基本上 ECMAScript 每年发布一次新规范，至2015年，ESCMAScript 已经发展到 ES6 版本了。

##### 概念

​	ECMAScript规范定义了一种脚本语言实现应该包含的内容，但因为它是可扩充的，所以类似于JavaScript，TypeScript，VBScript等脚本语言【超集】实现并提供的功能与这个最小集【ECMAScript】相比可能变化很大。JavaScript 和 JScript等与ECMAScript 相容，但包含超出 ECMAScript 的功能。 

​	可以说，ECMAScript 是 JavaScript ，TypeScript 等脚本语言的标准化规范，JavaScript，TypeScript等脚本语言是ECMAScript 的实现与拓展。这就好比诸葛亮【ECMAScript】设想了一个作战方案【标准化规范】，由多个将领来完成这个作战方案的实现【JavaScript，TypeScript等脚本语言实现ECMAScript 的标准化规范】。

**从ES6开始，JavaScript正式由弱类型语言开始转向强类型语言发展，所以ES6引入了很多强类型语言的新特性。**

#### ES6 兼容包

ES6 作为新一代的标准，多多少少对于各个浏览器之间会有一定的兼容性问题存在，这时候可以通过GitHub中，查看ES6的兼容情况。

ECMAScript 6 兼容性表：<http://kangax.github.io/compat-table/es6/> 

此外，如果浏览器不想升级，实在是低版本的话，可以通过ES6兼容包来处理。

ES6兼容包：<https://github.com/paulmillr/es6-shim> 

### ES6环境支持

在ES6出现之后，由于 版本更新可能存在于兼容的问题，所以很多大型平台都推出了自己的专属于 用于编译ES6 代码的JavaScript 编译器。如下：

#### Traceur 编译器

Google 提供了一种解决ES6 兼容性问题的方案，那就是使用 **Traceur 编译器**为浏览器提供加载并运行 ES6的环境。将以下代码插入到 head 标签中，让浏览器识别并加载 Traceur 编译器，开启 ES6的环境支持。

```html
<head>
    <!--第一个是加载Traceur的库文件，-->
   <script src="https://google.github.io/traceur-compiler/bin/traceur.js"></script>
	<!--第二个和第三个是将这个库文件用于浏览器环境-->
   <script src="https://google.github.io/traceur-compiler/bin/BrowserSystem.js"></script>
   <script src="https://google.github.io/traceur-compiler/src/bootstrap.js"></script>
   
    <!--第四个则是加载用户脚本，这个脚本里面可以使用ES6代码-->
    <script type="module">
   		import './Greeter.js';
   </script>
</head>
```

##### 插入 ES6 脚本

```html
<script type="module">
    class Calc {
        constructor (){
            console.log('Calc constructor')
        }
        add (a,b){
            return a + b
        }
    }
    
    var c = new Calc()
    console.log(c.add(4,5)) // 9
</script>
```

Traceur 编译器解决ES6 的兼容性处理概念：

​	**将插入 ES6 脚本的 <script>标签 中的 type 值 由 "text/javascript"  改为 "module"。**

​	**目的：type="module" 是 Traceur 编译器 识别 ES6 代码的标识，Traceur 编译器会自动根据所有  type="module" 的 ES6 代码编译为 ES5 标准，让浏览器认为这是 ES5 代码并运行。从而达到浏览器执行 ES6代码的目的**

​	而其他 type="'text/javascript "中的 js 代码，仍旧使用原本的标准运行。

##### 按照 Traceur 模块

作为命令行工具使用时，Traceur编译器 是一个 Node 模块，所以需要使用 npm 工具安装，

```go
npm install -g traceur
```

安装成功后就可以使用 Traceur 编译器专属命令 【traceur】来编译 ES6的 JS脚本文件了

运行  ES6脚本

```javascript
traceur calc.js
```

##### 命令行语法

如果要将ES6脚本转为ES5保存，要采用下面的写法。

```java
$ traceur --script calc.es6.js --out calc.es5.js
```

上面代码的--script选项表示指定输入文件，--out选项表示指定输出文件。

为了防止有些特性编译不成功，最好加上--experimental选项。

```javascript
$ traceur --script calc.es6.js --out calc.es5.js --experimental
```

命令行下转换生成的文件，就可以直接放到浏览器中运行。



##### Node.js环境的用法

Traceur的Node.js用法如下（假定已安装traceur模块）。

```javascript
var traceur = require('traceur');
var fs = require('fs');
// 将ES6脚本转为字符串
var contents = fs.readFileSync('es6-file.js').toString();

var result = traceur.compile(contents, {
	filename: 'es6-file.js',
	sourceMap: true,
	// 其他设置
	modules: 'commonjs'
});

	if (result.error)
	throw result.error;

// result对象的js属性就是转换后的ES5代码
fs.writeFileSync('out.js', result.js);
// sourceMap属性对应map文件
fs.writeFileSync('out.js.map', result.sourceMap);
```



#### Babel 编译器

Babel 编译器是现如今比较广泛使用的 JavaScript 转码器【编译器】，它是由一个志愿者团队开发出来的。

它的作用与Traceur 编译器一致，也是为了让ES6的代码通过Babel 转码器转码成 ES5的代码，再提交给浏览器执行，解决低版本浏览器对于ES6代码的兼容性问题。

Babe 中文官网：https://www.babeljs.cn/

##### 使用

Babel 编译器有两种使用方式：

###### 方式一【不推荐】

直接在客户端【浏览器】环境下编译并运行。

通过在 GitHub 官网上https://github.com/baixuexiyang/babel-browser.git 下载相应的Babel 包，找到其中的 `browser.min.js `，在页面的 <head> 标签范围内使用 <script> 引入并使用。

```javascript
<head>
	<meta charset="UTF-8">
	<title>babel</title>
	<script src="js/browser.min.js" charset="UTF-8"></script>
</head>
<body>
	<script type="text/babel">
		{
			let num = 12
			console.log(num))
		}
	</script>
</body>
```

Babel 编译器解决ES6 的兼容性处理概念：

​	**将插入 ES6 脚本的 <script>标签 中的 type 值 由 "text/javascript"  改为 "text/babel"。**

​	**目的：type="text/babel" 是 Babel 编译器 识别 ES6 代码的标识，Babel 编译器会自动根据所有  type="babel" 的 ES6 代码通过 Babel 编译器转码为 ES5 标准的代码，再最终提交给浏览器执行。**如：

```javascript
// 转码前 ES6
input.map(item => item + 1);

// 转码后 ES5
input.map(function (item) {
	return item + 1;
});
```

上面的代码使用了ES6的箭头函数，这个特性还没有得到广泛的支持， Babel将其转换为 普通函数，就能在现有的JavaScript 环境【浏览器】中执行了

但是，使用第一种方式来运行ES6代码，会有以下问题：

- 将JS文件放在 浏览器中编译并执行，会延迟浏览器的加载速度，如果JS文件很大，那么用户体验会很差。

所以，一般不推荐 第一种方式使用 Babel编译器转码ES6脚本。



###### 方式二【推荐】

使用 Node.js 在服务器上按照 Babel 编译器，让ES6 脚本文件在服务器上编译后，在给浏览器执行，提高浏览器的加载速度。

首先，先安装好Node.js 环境之后，执行如下命令，搭建Node.js 环境下的项目。

##### 命令行安装

###### package.json

项目全局配置文件：package.json

```npm
$ npm init -yes
```

这个命令的作用是为当前项目初始化一个 package.json 配置文件。

作用：配置当前前端项目工作目录下的 安装好的 Babel编译器的运行选项。

工作环境指的是当前前端项目所在的目录就是当前项目的工作环境。package.json 只能安装类似于此的顶层全局环境中，为此环境下的所有前端项目共享。

例如：Projects。假设这个是一个前端项目的根目录，此 Projects 目录下都是此前端项目所需要或对外提供的各种文件资源，在此目录生成 package.json 作为此前端项目的全局配置文件，以配置当前项目的选项。

![](js-media/项目目录.png)



package.json 中配置的都是脚本选项，也就是说，可以通过 cmd 脚本的形式执行 package.json 中的内容，我们可以在 package.json 文件中的`"scripts"`属性中定义一个自己的命令，这个命令中表示的是 babel 的统一编译指令，外部可以通过 cmd 运行 自己定义的这个命令脚本来运行其中表示的 命令执行。

例如：Babel的编译脚本：

```javascript
babel src -d dist: 将 src 目录的源文件编译到 dist 文件目录中。
```

以上这个是Babel 编译器用于编译源文件的脚本命令，可在 package.json 中配置，并通过 `num run `命令来运行此 babel 指令，这个指令对当前项目目录全局有效。

```javascript
{
  "name": "Projects",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
	"build": "babel src -d dist"	// build 后面的是 babel编译器的指令
 	//新增加一个自己的命令属性 build，可通过 cmd 控制台使用 npm run 命令来运行 build 选项中的指令
      // babel: babel 编译器的编译执行命令
      // src: 未编译的源文件
      //-d: 往哪个目录输出源文件，后面接目标文件目录名
      //dist: 将 src 目录下的文件编译转码到 dist 此目录中。
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "@babel/cli": "^7.5.5",
    "@babel/core": "^7.5.5",
    "@babel/preset-env": "^7.5.5"
  }
}
```



###### @babel  资源安装

package.json 中配置 Babel编译器的命令就得首先安装好 Babel 编译器在当前 项目根目录中【Projects】。

Babel 编译器所需资源：

```shell
$ npm install @babel/core @babel/cli @babel/preset-env -D
```

@babel/core ： Babel 编译器的核心库

@babel/cli： Babel 编译器的执行命令集

@babel/preset-env：Babel 编译器的预设配置库【指导 babel 怎么编译】

​	安装好以上资源之后，就可以对当前项目目录下的 package.json 配置文件对Babel编译器要编译输出的JS 脚本文件进行 设置。



##### .babelrc 配置文件

安装好 Babel 编译器，并配置好项目全局环境配置：package.json 文件之后。想要让 Babel 正常编译，还得有一个全局配置文件`.babelrc`。

`.babelrc`：这个是Babel 编译器专属的配置文件，里面是一个 json 格式的配置选项。

作用：该配置文件用来设置转码规则与使用的 babel 插件，声明 此 Babel 编译器的转码规则，只有为 Babel编译器设定了转码规则，Babel 才能按照`.babelrc`配置文件中 给定的转码规则 正常编译转码。

例如转码规则 ：`@babel/preset-env`，将此规则写进 `.babelrc` 配置文件中，Babel 即可编译 ES6源文件。

```javascript
{
	'presets':['@babel/preset-env'],
    'plugins':[]
}
```

注：

> - ​	Babel 插件补丁命名为 `@babel` 开头的都是配置在 `presets` 属性中，表示为补丁。
> - ​    Babel 插件补丁命名为 `babel-plugin`  开头的都是配置在  `plugins` 属性中，表示为插件。



##### Babel 基本使用

安装了 Babel编译器所需的库，配置好了全局配置文件 `package.json`，写好了 Babel专属预设配置文件 `.babelrc`。就可以正式的进行简答的ES6代码转码编译工作了。

编译前：ES6语法【src/index.js】

```javascript
{
	let num = 10
	let con = (num)=> {
		console.log(this.num)
	}
}
```

`npm run build` 执行编译：

![](js-media/QQ截图20190808002208.png)

成功编译后：ES5语法【dist目录/index.js】

```javascript
"use strict";

var _this = void 0;

{
  var num = 10;

  var con = function con(num) {
    console.log(_this.num);
  };
}
```

真实使用在 HTML文件中：

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>index</title>
		<script src="../dist/index.js"></script>
	</head>
	<body>
	</body>
</html>
```

由以上使用流程，可以发现，Babel 编译的实现原理：

​	`Babel实现原理: 其实就是将 src 源文件目录写的ES6脚本文件，通过 Babel 编译成ES5代码，放置在 dist 资源目录中，最终在 HTML 引用 dist 目录下的编译后的ES5 脚本文件即可。这样看似开发者使用的是ES6语法写的 JS脚本代码，其实最终是以 ES5语法在浏览器中运行的，ES5语法可以兼容很多低版本浏览器，所以这样就可以有效解决ES6的兼容性问题。`

Babel 编译器可以通过结合 Gulp ，Webpack等前端项目打包工具来实现整个前端项目的开发运行。



##### @babel/polyfill 

以上 Babel 的基本用法，基本上可以兼容IE7+以上的低版本浏览器，但是不能兼容IE6-以下的低版本浏览器。

​	如果前端项目还想要兼容 IE6 及以下的浏览器版本，可以通过安装 `@babel/polyfill` 插件来实现更低版本的兼容。

作用：检测当前ES 脚本运行的浏览器平台的版本，如果浏览器平台版本过低，则使用``来填充此低版本浏览器所不具备的高版本浏览器的功能，从而实现浏览器更低版本的兼容。

安装

```javascript
$ npm i @babel/polyfill
```



##### 转码规则

除了`@babel/preset-env`，官方还提供了如下转码规则，都可安装并写进 `.babelrc`配置文件中，用来规范Babel编译器不同的转码规则：

- ES2015转码规则

  ```javascript
  $ npm install --save-dev babel-preset-es2015
  ```

- react转码规则

  ```javascript
  $ npm install --save-dev babel-preset-react
  ```

- ES7不同阶段语法提案的转码规则（共有4个阶段），选装一个

  ```javascript
  -- npm install --save-dev babel-preset-stage-0
  
  -- npm install --save-dev babel-preset-stage-1
  
  -- npm install --save-dev babel-preset-stage-2
  
  -- npm install --save-dev babel-preset-stage-3
  ```

- 安装好以上其中的转码规则后，写进`.babelrc` 配置文件中：

  - ```javascript
    {
        "presets": ["es2015","react","stage-2"],
        "plugins": []
    }
    ```



##### Babel 工具

###### babel-cli 转码

Babel提供babel-cli工具，用于命令行转码。

**安装**

```javascript
$ npm install --global babel-cli
```



##### Babel 基本命令行

###### 转码结果输出到标准输出

```javascript
$ babel example.js
```

###### 转码结果写入一个文件

**--out-file 或 -o 参数指定输出文件**

```javascript
$ babel example.js --out-file compiled.js
```

或者

```javascript
$ babel example.js -o compiled.js
```

###### 整个目录转码

**--out-dir 或 -d 参数指定输出目录**

```javascript
$ babel src --out-dir lib
```

或者

```javascript
$ babel src -d lib
```

###### 文件生成

**-s 参数生成source map文件**

```javascript
$ babel src -d lib -s
```

上面代码是在全局环境下，进行Babel转码。这意味着，
如果项目要运行，全局环境必须有Babel，
也就是说项目产生了对环境的依赖。
另一方面，这样做也无法支持不同项目使用不同版本的Babel。

解决上面问题的办法是将**babel-cli**安装在项目之中。

##### Babel 插件

######  babel-cli

**安装**

```javascript
$ npm install --save-dev babel-cli
```

然后，**改写package.json**。

```javascript
{
	// ...
	"devDependencies": {
		"babel-cli": "^6.0.0"
	},
	"scripts": {
		"build": "babel src -d lib" //这里将整个目录都转码到一个文件中
	},
}
```

转码、编译的时候，就执行下面的命令。

```javascript
$ npm run build
```



###### babel-node

babel-cli工具自带一个babel-node命令，提供一个支持ES6的REPL环境。
它支持Node的REPL环境的所有功能，而且可以直接运行ES6代码，不需要进行转码处理。
它不用单独安装，而是随babel-cli一起安装。然后，执行babel-node就进入REPL环境。

**进入REPL环境**

```javascript
$ babel-node
```

- 1.直接在REPL环境中运行ES6代码，可以执行
  (x => x * 2)(1)
  // 2

- 2.除了在在REPL环境中运行ES6代码之外，babel-node命令可以直接运行ES6脚本。

  - 将上面的代码放入脚本文件es6.js，然后直接运行。

  - ```javascript
    $ babel-node es6.js 	//输出：2
    ```

  


###### babel-node 

**安装**

```javascript
$ npm install --save-dev babel-cli
```

之后，**改写package.json**

```json
{
	"scripts": {
		"script-name": "babel-node script.js"
	}
}
```

上面代码中，使用babel-node替代node，这样script.js本身就不用做任何转码处理。



###### babel-register

babel-register模块改写require命令，为它加上一个钩子。
此后，每当使用require加载.js、.jsx、.es和.es6后缀名的文件，就会先用Babel进行转码。

**安装**

```javascript
$ npm install --save-dev babel-register
```

使用时，必须首先加载babel-register。

**使用**
首先将babel-register require进来，然后将需要编译的文件require进来

```javascript
require("babel-register");
require("./index.js");
```

然后，就不需要手动对index.js转码了，babel-register已经自动对文件进行转码

需要注意的是，babel-register只会对require命令加载的文件转码，而不会对当前文件转码。
另外，由于它是实时转码，所以只适合在开发环境使用。



### let 命令

ES6 与之前ES版本最大的不同就在于，从 ES6开始，为JavaScript 等弱类型脚本语言逐渐引入强类型语言的特性，如：局部变量，块级作用域，常量等等...

let 命令 与 var 命令一样用于声明变量。

​	 let 与  var 的不同之处：

​		**let 命令 声明的是 局部变量， 只在所处的局部作用域以及块级作用域中有效；**

​		**var 命令声明的是 全局变量，可在任何地方引用。**

代码示例：

```javascript
<head>
		...
		<script src="js/traceur.js"></script>
	</head>
	<body>
		<script type="module">
            //全局作用域
			{
				//块级作用域
				var a = 10
				let b = 20
				console.log(b)  // 20
			}
			console.log(a)  // 10
			console.log(b)  // Uncaught ReferenceError: b is not defined
		</script>
	</body>
```

##### let 不存在变量提升

在 ES6 之前，声明变量都是 通过 var 关键字来完成的，而且会发生变量提升的现象，值为 undefined。

而在 ES6 之后，有了 let 命令来声明局部变量，且 let 声明的局部变量不存在 变量提升 的现象，let 声明的变量必须在 声明之后使用，否则报错。

如下代码：

```javascript
console.log(foo) //undefined
var foo = 10

console.log(bar) // Uncaught ReferenceError: Cannot access 'bar' before initialization
								// 翻译：无法在初始化之前访问“bar”
let bar = 10
console.log(bar) // 10
```

变量提升的原理：

​	将 var 定义的变量隐式地放在 作用域顶端先 声明变量体，后面为预先声明的变量体再进行内存赋值。

​	基于以上原理，var 定义的 foo 变量才会打印出 undefined ，表明在 window 全局作用域中，有 foo 这个变量，只不过没有进行赋值而已；

​	但是提前打印  let 声明的 bar 局部变量， 最终报错Uncaught ReferenceError: Cannot access 'bar' before initialization【无法在初始化之前访问变量 bar】，这表示在当前作用域中没有 bar 这个局部变量。这就代表 let 声明的局部变量并不会进行变量提升， 从而也不会第一时间将 bar 变量提前声明，

##### let 解决 for 循环闭包

ES5 代码示例：

```javascript
var a = []
for(var i =0;i<10;i++){
	var s = i  //全局变量
	a[i] = function (){
		console.log(s) //引用全局变量
	}
}
			
a[3]()  // 9【最终值】
```



###### for 循环的闭包原理

​	在ES6之前，for循环体中，变量是使用 var 定义的，而 var 定义的是全局变量。

​	如果此时在for 循环体中有内部函数体 引用了 for 循环体中 var 声明的全局变量，由于var 定义的是全局变量，在全局环境中只有这一个，声明一次便不会再创建新的同名变量，且由于 JS 是单线程的，执行完 for 循环体中的代码，再执行内部函数体中的代码，这时候，全局变量 s 已经被赋予新的值 i ++。

​	而内部函数体随着 for 循环不断地引用这个唯一变量，所以也会随着 for循环到最后一次，从而拿到 s 变量存储的 for 循环最终值。这时候 for循环执行完毕，JS 引擎才继续让下走，执行外部引用了 for 循环体中的内部函数体的代码，这时候 内部函数体引用内存中 s 变量， s 变量存储的是 for 循环的最终值，从而返回给外部的是 for 循环的最终值。

​	**说白了，for 循环这么久，改变且引用的只是同一个变量，当外部调用 引用了 for 循环全局变量的内部函数体的时候，此时内部函数体中引用的 for 循环全局变量是 最终值。**

原理如图：

![](js-media/var 闭包原理简析.png)

ES6 代码示例：

```javascript
var a = []
for(let i =0;i<10;i++){
	let s = i // 局部变量
	a[i] = function (){
		console.log(s) // 引用局部变量
	}
}
			
a[3]() //3
```

与 ES5 示例代码不同的是， for循环体中引用的 s 变量 是 let 命令声明的。

原理：

​	这是因为 s 变量是由 let 声明的局部变量，局部变量与全局变量不同之处在于，**局部变量随着作用域访问一次，创建一次新的局部变量使用，当作用域中的代码执行完毕，JS引擎退出所处的 作用域，局部变量便被释放**，但全局变量由于所处全局作用域，JS引擎无论何时都是身处全局作用域，所以只要声明一次，除非手动赋值为 null ，否则便不会被释放。

​	从这可以看出，由于 for 循环由 var 定义全局变量会发生闭包问题就在于 内部函数体与 for 循环引用的都是同一个全局变量，但是 由 let 声明for 循环体中的变量，外部函数体相对于 for 循环体中是两个不同的作用域，当外部函数体引用 for 循环体内部的局部变量是相当于是访问了不同的作用域，这时候，let 会创建一个新的局部变量 s 来存储当前 i 的值，并由内部函数体返回给外部。

​	**说白了，外部代码每次访问的都是，let 在内存中新创建的变量，从而才能拿到 for 循环的实时值**

原理如图：

![](js-media/let 解决闭包原理简析.png)



##### let 的暂时性死区

let 的 暂时性死区指的是

​	只要在块级作用域内存在let 命令，它所声明的变量就被绑定到这个区域，不再受外部的影响。

ES6 规定，如果区块中存在 let 命令 和 const 命令，这个区块对这些命令声明的变量，从一开始就形成了封闭作用域，凡是在声明之前就使用这个变量，就会报错。

代码示例：

```javascript
<script type="module">
	var a = 100
	{
		console.log(a) //Cannot access 'a' before initialization
        
        //以上是 局部变量 a 的暂时性死区。
		let a = 10
		console.log(a)
	}
</script>
```

以上代码中，声明了 全局变量 a ，局部变量 a ，但是在块级作用域中，局部变量 a 在还没有使用 let 声明的时候就使用提前使用，导致报错 Cannot access 'a' before initialization，这是因为， 在编译期间，编译器检测到块级作用域 有let 命令声明 a 为局部变量的代码。

​	**按照ES6的规定，如果局部作用域中 变量将会被 let 声明为局部变量，那么此变量就不能在声明前使用，否则报错。而在一块就被成为 let 命令的暂时性死区。**

同时，局部变量 a 没有打印出 全局变量 a 的值，而是直接报错，代表这个局部作用域不会被外界同名变量所影响，一切按照 let 声明的值而定，而不再受外部的影响也是说，**在局部作用域中，引擎优先查找同名的局部变量。**

##### let 不允许重复声明

ES6 规定，在同一模块内，如果let 定义了一个变量，那么就不能再使用var 和 let 再定义一个同名变量， 否则报错Uncaught SyntaxError: Identifier 'a' has already been declared【标识符“a”已经声明】

这是因为ES6规定，模块内，let 声明的局部变量拥有最高级，让局部变量在局部作用域中发挥自己的作用，var 定义的全局变量的作用是让它在全局作用域中生效，而不是跟 let 声明的局部变量抢地盘。

代码示例：

```javascript
<script type="module">
	{
		var a = 10
		var a = 20
		console.log(a) // 20
	}
			
	{
		var a = 10
		let a  = 10
		console.log(a) 
        // 报错Uncaught SyntaxError: Identifier 'a' has already been declared
		// 标识符“a”已经声明
	}
</script>
```



### 块级作用域

##### 定义

**ES6规定 以 {} 作为 作用域的划分，每个 {} 中的内容都算是一个块级作用域。而let 的有效域就在于每个 {} 开辟的块级作用域中。**

代码示例：

```javascript
<script>
    function (){//函数作用域
     let num = 20
        if(true){//块级作用域
            let num = 10
             console.log(num)  //10
        }
        console.log(num)  //20
    }
</script>
```

##### 问题

在ES5 版本及以前，只有全局作用域和函数作用域，没有块级作用域，而这也导致了很多不合理的场景。例如：

###### 变量引用方面

1、内层变量可能会覆盖外层变量：

````javascript
<script type="text/javascript">
	var time = new Date()
		function fun (){
			console.log(time) // undefined
			if(false){
				var time = "hello world"  //变量提升
		}
            /*应该是：
                function fun (){
                    var time //undefined
                    console.log(time)
                    if(false){
                        var time = 'hello world'
                    }
                }
            */
	}

	fun()
</script>
````

以上代码，定义了全局变量 time ，由fun 函数引用，但是却打印出 undefined。

原因：

​	这是因为 在函数作用域当中，如果出现var 定义的变量，会将其进行变量提升，由于没有块级作用域的情况下，即使 var time = "Hello world" 是在 if 区块内的代码，也归属与函数作用域，从而导致了 time 被提前声明，而打印出 undefined 值。

2、用来计数的循环变量泄漏为全局变量

```javascript
<script>
	var string = 'hello world'
		for(var i=0;i<string.length;i++){
			console.log(string[i])//...
		}
			
	console.log(i) // 12
</script>
```

以上代码可以看出， for 循环执行完毕之后，还依旧能访问到 用来计数的 i 变量，这是因为 用来计数的 i 变量为 var 定义的全局变量，始终都在内存当中存在着，并未被释放，所以如果在其他地方想要使用 i 作为变量名，势必会造成一些影响。

解决方案：

```javascript
<script>
	var string = 'hello world'
		for(let i=0;i<string.length;i++){
			console.log(string[i])//...
		}
			
	console.log(i) // i is not undefined
</script>
```

把 用来计数的 i 变量使用let 定义为局部变量，这样当 for 循环完毕，退出 for 循环体的块级作用域后，作为所属的局部变量 i 就会被释放。



###### 函数引用方面

函数引用覆盖问题：

ES5

```javascript
function fun(){
	console.log('i am outside')
}
(function FUN(){
	if(true){
		function fun(){
			console.log('i am inside')
		}
	}
				
	fun()
}())
// 输出 i am inside
```

在没有块级作用域之前，if 区块内的 fun() 函数被当做是FUN 函数作用域中的成员。由于函数提升的问题，FUN() 自执行函数内部函数会覆盖同名的全局函数，从而打印出 i am inside。

ES6

```javascript
function fun(){
	console.log('i am outside')
}
(function FUN(){
	if(true){
		function fun(){
			console.log('i am inside')
		}
	}
				
	fun()
}())
// 输出 i am outside
```

在ES6 之后，添加了块级作用域的概念，如此， if 区块也算作是一个块级作用域，在 if 区块内的 fun() 局部函数，只能在 if 区块范围内的局部作用域中执行，而 if 区块外则会按照作用域链查找法，由函数内向函数外全局查找 fun() 函数并执行。

### const 命令

const 命令专门用于定义常量，一旦常量被声明，便不可二次赋值为其他的引用地址，否则报错。

**注意：const 定义的对象不可以修改其引用的地址，但可以修改 const 对象内部的属性结构。**

```javascript
<script>
    { 
    	const Pi = 3.14  //常量
    	Pi +2
    	console.log(Pi) //3.14，并未赋值
    }
</script>
```



const 声明的常量不存在有 变量提升的现象，与let 定义的局部变量一样，不能在未定义之前使用，否则报错。

```javascript
<script>
    {
        console.log(Pi) // Cannot access 'pi' before initialization
        const Pi = 3.14
    }
</script>
```

const 命令也只能在当前局部作用域中有效。

```javascript
{
    const a = 10
    console.log(a)  //10
}
console.log(a) //a is not undefined
```



const  命令不可重复声明。

```java
{
    const b = 10
    var b = 10
    console.log(b)   // Identifier 'b' has already been declared
}
```



#### const 对象

由 const 定义的对象和数组常量，可以在后期给对象添加属性，给数组添加或删除子元素。。

```javascript
const obj = {}
//添加属性
obj.name = 'huang'
obj.age = 10

console.log(obj.name)  'huang'
console.log(obj.age)	10

const arr = []
//添加元素
arr.push({name:'huang',age:12})
console.log(arr.length) //1
```

这些之所以能够执行成功，是因为const 存储的是对象或者数组在内存中的地址，后期给对象或者数组添加属性，只不过是给对象和数组的内存加大容量以及引用对象而已，并没有直接改变 const 常量引用的对象或者数组的地址

如果是 obj = {} 后期又对 const  定义的 obj 常量进行重新赋值，那么就等于是切换内存中对象地址的引用到一个新对象地址上，这就触发了 const 不能二次更改值的规范， 从而报错。

```javascript
<script type="module">
	const obj = {} //{} 对象地址:0x123
	obj.name = 'Hello'
	obj.age = 12
			
	console.log(obj)
			
	obj = {} //新对象地址：0x668
	// Uncaught TypeError: Assignment to constant variable.
</script>
```

#### const 冻结对象

使用以上的 普通方式 定义 const 常量对象，并没有达到完全冻结的效果，其对象内部的值还是能够改变的，但可以通过Object.freeze() 函数来完成冻结对象以及其属性的操作，让对象属性也成为常量不可更改。

```javascript
var obj = Object.freeze({
	name:"huang",
	age: 12
})
obj.name = 10
console.log(obj) //{name: "huang", age: 12}
console.log(obj.name)  // 'huang' 。对象的属性没有更改
```

这个方法可以抽取为一个函数，以达到彻底冻结 const 对象的效果。代码示例：

```javascript
var constantize = (obj) => {
    Object.freeze(obj)
    Object.keys(obj).forEach((key,value) => {
        if( typeof obj[key] === 'object'){
        	contantize( obj[key] )    //进行递归冻结
        }
    } )
}
```



#### 跨模块化常量

​	当项目功能越来越多，代码量也会越来越多，后期的维护会更大，传统的非模块化编程模式容易导致代码冲突和依赖等问题，而模块化编程的诞生正是为了解决此类问题。然而，在ES6之前，原生JavaScript是不支持模块化的，因此就出现了一系列的JavaScript库来实现此功能，这些库主要遵循以下三种规范：① CommonJS② AMD③ CMD 。

​	ES6之后便引入的模块化编程的概念，从而能够实时的编写模块代码来完成功能之间的交互。

​	在每个模块之间都会有各自的变量，常量，函数等组件功能，这时候就得需要通过 export 和 import 关键字来完成这些操作了。

代码示例：

模块文件 module.js

```javascript
export const intVariantName = 100
export const FloatVariantName = 3.14
export const CharVariantName = 'zhangsan'
//声明准备输出到其他模块的常量
```

引用文件 ：

```javascript
import * as variant from './module.js'  //导出指定模块.js 文件中的所有组件使用
console.log(variant.intVariantName) //100
console.log(variant.FloatVariantName) // 3.14
console.log(variant.CharVariantName) // 'zhangsan '
```

#### 阿里面试真题

##### const 真的不能修改数据吗？

> `const` 定义的常量它面向的是对方的引用地址，只要引用地址不变，其中的堆内容如何改变 `const` 都是无法察觉的。
>
> 也就是说，`const` 定义基本类型不可以修改，定义数组、对象等引用类型，可以修改其内部成员。
>
> 解决方案：通过 `Object.freeze()` 方法将对象进行浅冻结（只冻结一层），或通过递归操作进行深度冻结。

```javascript
/* 递归-深度冻结对象 */

function constTize(obj){
    if(Object.isForzen(obj)){ // 判断对象是否被冻结
        return obj
    } 
    // 遍历对象的内部子对象，判断是否是对象，同时将其进行一次冻结操作
    Object.keys(obj).forEach(item => {
        // 当判断 obj[item] 为对象时，则进行递归冻结操作
        typeof obj[item] === 'object' && (obj[item] = constTize(obj[item])) 
    })
    return Object.freeze(obj) // 如果只有一层，则直接冻结
}


const obj = {
    a: {
        b: 2
    },
    c: [1,2,3]
}

obj = constTize(obj)
```



### 可选链式操作符

#### 描述

可选链式操作符是 ES11 出来的新特性。

在程序中，一般为了保证程序能正常运行，在调用某个对象时，会对该对象或其属性进行三目判断，判断该对象是否存在，并对不同结果进行处理。

如：

```javascript
const dbHost = config && config.db && config.db.host;
```

如以上通过三目运算符判断调用的 `config` 对象及其属性是否存在，以保证程序正常运行，而若 `config`  对象的属性结构层次过多，就意味着以上这种代码会写很多，对于代码可读性很不友好，故 ES 11 针对于 此 提出了 可选链式操作符。

#### 语法

可选链式操作符适用于调用对象属性时进行判断其是否存在的情况，语法如下：

```javascript
<对象>?.<属性>
```

**`?`： 判断前面的对象是否存在，若存在则直接调用，并执行下一步；若不存在，则直接返回 undefined。**

示例：

```javascript
//普通判断
function main(config){
    const dbUserName = config && config.db && config.db.user && config.db.user.username
    console.log(dbUserName);
}

//可选链式操作符
function main1(config){
    // ? : 判断前面的对象是否存在，若存在则执行调用，若不存在，则返回 undefined。
    const dbUserName = config?.db?.user?.username;
    console.log(dbUserName);
}

const config = {
    db : {
        host : '172.56.68.200',
        user : {
            username : 'root',
            password : '123456'
        }
    },
    cache : {
       host : '192.168.110.56',
       username : 'admin'
    }
};

main(config); //root
main1(config); //root
```



### ** 幂运算符【ES7】

ES7 为JavaScript 新增了一个运算符，**幂运算符【****】，幂：求**两个数之间的 n 次方**，代替了 Math.pow() 方法

```javascript
console.log(4**5)	//1024
```

### 全局对象属性

​	全局对象指的是最顶层的对象，在浏览器环境中指的是 window 对象，在Node.js 环境中指的是 Global对象。在JavaScript语言中，所有全局变量都是全局对象的属性。【Node 比较特殊，这一条只对 REPL 环境适用，模块环境必须显示声明成 Global 对象的属性】

​	ES6规定，var 和 function 命令声明的全局变量，都属于全局对象的属性，但是 let ，const，class 命令在全局作用域中声明的变量，不属于全局对象的属性，因为 let ，const，class 命令声明的变量主要面向于块级作用域，在全局作用域中不生效。

​	且由于在全局作用域中声明的变量属于全局对象的属性，所以通用写法，可以使用 this 来指向全局对象的属性，而不造成混淆。

浏览器环境使用 window 来隐式添加与使用全局成员。

```javascript
var varName = "varValue"
console.log(window.varName) //"varValue"
console.log(this.varName)  //"varValue"
```

Node.js 环境 使用 global 来隐式添加与使用全局成员。

```javascript
var varName = "varValue"
console.log(global.varName) //"varValue"
console.log(this.varName)  //"varValue"
```



虽然let 和 const 命令声明的变量不属于全局对象的属性，但是在普通模式下，还是依然操作在全局作用域下使用 let 和 const 声明的变量。



```javascript
let LetVlaue = 'letValue'
console.log(window.LetValue)	//  undefined
console.log(this.LetValue)		// undefined
console.log(LetValue)
```

注意：

​	由于 let 命令声明的是局部变量，不属于全局对象属性，所以无法使用全局对象来指向let定义的变量，但是直接操控变量名来输出，不显式指向父级对象，JS引擎会依据变量查找法由上往下依次查找 LetValue 这个变量直到找到为止。

而如果使用 **'use strict' 严格模式**，那么let 声明的变量是不能在全局作用域中使用的。

```javascript
'use strict'
let LetVlaue = 'letValue'
console.log(window.LetValue)  //undefined
console.log(this.LetValue)		//undefined
```

**注意：使用 <script type='module'> 的格式进行书写的ES6代码。浏览器检测不到 window对象。故无法显式使用 window 对象**

### 变量的解构赋值

解构【Destructuring】 指的是ES6允许按照一定的模式，从数组和对象中提取值，对声明的变量进行赋值，这过程叫做 解构。

解构按照形式又分为数组解构赋值，对象解构赋值，字符串解构赋值，函数参数解构赋值，布尔值解构赋值，数值解构赋值六种结构方式。

解构赋值顾名思义就是左右两边相同类型结构匹配的变量名与变量值互相赋值。

#### 数组解构赋值

​	描述：多个变量的赋值可以通过数组中的多个子元素按照变量的定义顺序来赋值，从而达到简化编写声明多个变量并赋值的过程。

##### 基本方式

在ES5之前，多个变量的生命以及赋值通常都是，一个变量声明占据一行，当有多个变量声明时，就会有很多行，比较占用空间。如：

ES5

```javascript
var a =  5;
var b =  4;
var c =  3;
....
```

为了简化以上声明变量赋值的过程，ES6通过数组结构的方式来完成一次性定义多个变量并赋值。

ES6

```javascript
var [a,b,c]  = [5,4,3]

console.log(a) //5
console.log(b) //4
console.log(c) //3
```

以上是ES6声明多个变量赋值的新方式，以两边都是数组的形式定义变量名以及对应的变量值，按照声明的变量顺序来进行赋值。同时如果想要取出指定变量的值，直接指定变量名即可。

##### 嵌套声明

在声明多个变量的  []  中括号语法中，可以使用 [] 嵌套来定义声明变量

```javascript
var [first,[ [bar] , me]] = [1,[ [2] ,5]]
console.log(first) //1
console.log(bar) // 2
console.log(me) //3
```

但是一个变量名只能对应一个属性值，**不可以为其定义数组以及 {...} 对象之类的值，只能定义单一的属性值，否则报错**，且即使为其定义了数组值，也只能取数组中的第一个索引值作为该变量的属性值。如：

```javascript
var [first,[ [bar] , me]] = [1,[ [2,3,4] ,5]] // 相当于 [1,[ [2] ,5]]
console.log(first) //1
console.log(bar) // 2
console.log(me) //3

/*定义了对象作为变量的值*/
var [first,[ [bar] , me]] = [1,[ {name:'huang',age:123} ,5]]
// 报错： Uncaught TypeError: undefined is not a function
```

##### 不声明变量名（不解构某个成员）

基于多重声明方式的基础上，在定义多个变量的时候，可以不写变量名，直接跳过到下一个声明的变量，但是按照顺序取值的规则，不写变量名的值也要为其写上值，不然后面的值会因为前面缺值而导致前移，造成每个变量的值不对应。而缺点就在于没有变量名可以调用对应的变量值。

```javascript
var [, , three]  = [1,2,3]
console.log(three)  // 3
```

如果不按照顺序补充对应的值，那么则取不出对应的值。

```javascript
var [, , three]  = [3] //这个值是第一个声明代表变量的，只不过那个家伙没有声明变量名，取不出这个值
console.log(three)  // undefined
```

##### 多重声明

可以使用 ... 变量名 表示可能要定义很多个变量， 使用 ...变量名 方式定义的变量值最终会根据所赋的多个值形成一个数组，给 ...变量名 引用。

```javascript
var  [head, ...end] = [0,1,2,3,4,5,6,7,8,9]
console.log(head)  // 0
console.log(end)  //[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

一般这种方式都定义在最后面，避免影响后面的变量。

##### 不完全结构

等号左边的模式，只匹配一部分的等号右边的数组

如果通过结构方式定义的变量，没有为其赋值，那么定义的变量名的值则为undefined。

情况一、

```javascript
var [temp] = []
console.log(temp) //undefined
```

情况二、

```javascript
var [first,end] = [100]
console.log(first) //100
console.log(end)  // undefined
```

##### 指定默认值

如果解构赋值声明的变量的值有可能存在有空值的情况下，为了避免报错，ES6 允许以预先为声明的变量准备指定默认值的形式，当该变量没有对应的值时则使用默认值。如果有，则取用给定的变量值。

格式：

```javascript
var [temp = 'string',strTemp = 'strTemp'] = [,'str'] //第一个索引的值相当于 undefined

console.log(temp) // 未给定对应的变量值，采用默认值。string
console.log(strTemp) // 采用给定的值，默认值失效。str
```

注意：ES6内部使用严格相等运算符【===】判断一个位置是否有值，所以，如果一个数组成员不严格等于 undefined，默认值是不会生效的【也就是说只要变量值不是 undefined，默认值就不会生效】。

未给定变量值，相当于隐式 undefined，如果给定的变量值是 显式undefined的话，那么也会是一样的结果。

```javascript
var [str = 'string', String = 'String']  = [undefined,'Str']
console.log(str) // string【默认值】
console.log(String) //Str
```

如果是不完全结构，则以顺序来设定变量的值。

```    javascript
var [x = 'aaa',y] = ['bbb']

console.log(x)   // bbb
console.log(y)   // undefined
...
```

以上就是数组解构赋值的多种形式，可以看出基本上是遵守两边都是数组的 原则，而等号右边不是数组或者可遍历对象的话，则会报错。

```javascript
var [temp] = 1 // Uncaught TypeError: 1 is not iterable
var [temp] = false  	// Uncaught TypeError: false is not iterable
var [temp] = NaN		// Uncaught TypeError: NaN is not iterable
var [temp] = undefined  // Uncaught TypeError: undefined is not iterable
var [temp] = null	 	// Uncaught TypeError: null is not iterable
```

##### 使用场景

###### 变量交换

通过数组解构赋值的语法，来完成两个变量之间的值互换。

```javascript
{
    let a = 1,b = 2
    [a,b]  = [b,a]
    
    console.log(a) //2
    console.log(b) //1
}
```

###### 变量动态赋值

利用ES6的数组解构赋值语法，通过定义函数动态创建变量要获取到的值，从而完成动态赋值。

```javascript
{
    function fn(){
        return [1,2]
    }
    let [a,b] = fn()
    
    console.log(a) //1
    console.log(b) //2
}
```

如果没有ES6解构赋值的语法的话，那么想要实现数组的元素一一对应多个 变量的操作，需要将索引与变量的顺序一一对应才赋值，比较麻烦。



#### 对象解构赋值

对象解构赋值与数组解构赋值的不同处是，**对象解构赋值声明的多个变量名其实对应的是一个对象的多个属性值。**

等号左右两边使用对象简写形式 {} 进行互相赋值操作。

```javascript
let a,b
({a,b} = {a:1,b:2})

console.log(a) //1
console.log(b) //2
```

##### 默认值

如果声明变量名没有对应的属性值，那么可以预先指定默认值避免值为 undefined

对象解构赋值的默认值指定与数组解构赋值的方式一致。都是通过 变量名  =  默认值 的格式来完成

```javascript
let {a = 10,b = 5} = {a:3}

console.log(a,b) //3,5 
```

##### 多重赋值

对象解构赋值很多时候都用在前后端进行数据交互时的接收数据方面了，通常利用 ES6语法来完成对服务器返回的JSON数据的解析并赋值来完成接收数据的操作。

```javascript
{
    // JSON数据
    let metaData = {
        title :'abc',
        test:[{
            title: 'test',
            desc: 'description'
        }]
    }
    
    //定义解构变量，准备解析JSON数据并赋值
    let {title: esTitle,test: [{title:cnTitle,desc:descOption}]} = metaData
    console.log(esTitle) //abc
	console.log(cnTitle) //test
	console.log(descOption) //description
}
```

需要注意的是：如果接受的对象是一个有多重结构的对象，那么就得按照这个对象的结构以及属性名来获取对应属性值，否则接收不到对象的属性值数据。

​	这就好比，模拟出一份与数据对象一模一样的对象结构给来对应数据对象的属性值，对上了就能接收，对不上就接受不了。



### 正则扩展

ES6 为JavaScript 的正则表达式新增了几项特性： 

​	RegExp  构造函数的变化，正则匹配方法API的扩展。 

​	修饰符的增加：u 修饰符，y 修饰符，s 修饰符【未实现】



#### 构造函数的变化

ES5中，RegExp构造函数的定义方式只有两种：

- ​	var regex =  new RegExp('xyz','i')  两个参数，一个指定正则表达式，一个指定正则过滤修饰符
  ​	var regex2 = new RegExp( /xyz/i ) 一个参数，将正则表达式跟正则过滤修饰符定义在一起创建。

而在 ES6之后，为 RegExp对象的构造函数增加了一种新的构造方式：

- var regex3 =  new RegExp( /xyz/ig,' i ' )
  - 两个参数，第一个参数将正则表达式跟正则过滤修饰符【可同时设置两个】定义在一起创建，第二个参数是修饰符，代表会覆盖第一个参数之中的修饰符。

```javascript
{
	let regex = new RegExp('/xyz/','i')
	let regex2 = new RegExp(/xyz/i)
	console.log(regex.test('xyz123'),regex2.test('xyz123')) //false true
				
	let regex3 = new RegExp(/xyz/ig,'i')
	console.log(regex3.flags)  // i 
	// regex3.falgs : 返回当前正则对象的修饰符列表。
}
```



#### 修饰符新特性

##### y 修饰符

y 修饰符的作用于 g 修饰符相同，都是全局查找，以正则表达式字符串进行全局匹配。

不同之处：g 修饰符只要被匹配的字符串中有符合正则表达式的字符串就返回 true

​		   y 修饰符必须要在第一次匹配成功出的下一个字符开始进行第二次匹配，从第一次匹配成功的字符串后一个字符开始计算如果接下来的字符串没有匹配成功正则表达式，则返回 false。

同时，ES6为 y 修饰符的判断，新增了一个 sticky 属性用于判断 y修饰符是否开启。

######  sticky 属性

​	**作用：检测该正则对象是否启用了 y 修饰符规则，开启 返回true， 否则返回false**

示例：

```javascript
{
	let str = 'bbb_bb_b'
				
	let regex_g = /b+/g
	let regex_y = /b+/y
				
	console.log(regex_g.exec(str),regex_y.exec(str))  // "bbb" "bbb"
	//第一次匹配，两个都成功匹配到字符串，成功返回被匹配到的字符串对象
				
	console.log(regex_g.exec(str),regex_y.exec(str)) // "bb"  null
	//第二次匹配：g 修饰符匹配成功，y 修饰符匹配失败，返回null
				
	/*原因: 
		g 修饰符只要在 "bbb_bb_b" 中查找到符合 b+ 的正则表达式即为 true,
		y 修饰符必须在第一次匹配成功到的 "bbb" 字符串在 "bbb_bb_b" 字符串中所处的位置的后一个开始进行匹配计算,也就是连带 " _ "符号一起匹配,
		从而导致不符合 b+ 正则表达式,返回 null*/
    
    console.log(regex_g.sticky,regex_y.sticky) //false true
	// 检测该正则对象是否启用了 y 修饰符规则，开启 返回true， 否则返回false
}
```



##### u 修饰符

 u 代表的是 Unicode编码。

​	作用：专门用于匹配带有 Unicode 编码的字符串，只要字符串中带有 Unicode编码字符，那么就得使用 u 修饰符，否则JS引擎解析不出 Unicode编码，从而导致匹配失败。

Unicode字符转义：

​	ES6专门为匹配Unicode编码字符的正则表达式提供了转义操作，使用 {} 包裹Unicode编码字符代表这一块内都会被JS引擎认为是 Unicode编码进行解析，后期可配合 u 修饰符进行Unicode编码字符匹配。

```javascript
var a = /\u{61}/u // 61 代表 小写字母 a
```

注意事项：

1. ​	**【.】 匹配符并不是能匹配所有的字符，而是只能匹配 2 个字节以下的字符，超过2个字节以上就得使用 u修饰符来完成匹配了。**
   . ​	**如果要匹配的字符大于2个字节，那么就必须使用 u修饰符，否则根本无法匹配成功。**



示例：

```javascript
{
	console.log('u-1',/^\uD83D/.test('\uD83D\uDC2A'))
	/* true :
	 原因：这是因为 \uD83D\uDC2A 被解析为四个字节，而正则表达式 \uD83D 是以两个字节来完成匹配的，
	 	这就相当于匹配了两次，从而完成了两次两个字节的匹配，最终返回 true
	 * */
	console.log('u-2',/^\uD83D/u.test('\uD83D\uDC2A'))
	/*
	  false ：
	  原因：
	  	因为 u 修饰符将 \uD83D 正则表达式视为一个字节去匹配 \uD83D\uDC2A 字符串，
	  	第一次匹配 一个字节体量的正则表达式匹配两个字节体量的字符，自然匹配失败，所以返回 false。
	 * */
	
	console.log(/\u{61}/.test('a'))
	/*
	 false:
	 * 原因：因为如果在正则表达式中，带有 Unicode 编码的字符，使用了 {} 进行包裹，那么普通的修饰符是解析不出这个Unicode编码的
	 * ，连正则表达式都没解析出来，故而返回 false。
	 * */
	
	console.log(/\u{61}/u.test('a'))
	/*
	 true
	 * 原因：
	 * 	因为如果在正则表达式中，带有 Unicode 编码的字符，使用了 {} 进行包裹，那么就必须使用 u 修饰符来解析这个 Unicode编码
	 * 	解析出来为 字符 a 的Unicode编码后，匹配自然成功， 返回true。
	 * */
	
	let s = '𠮷'
	console.log('u-1',/^.$/.test(s))
	/*
	 false 
	 * 原因：因为 '𠮷' 字符体量是四个字节，【.】统配符只能匹配 2个字节以下的字符，否则匹配不成功。故而染回false
	 * */
	
	console.log('u-2',/^.$/u.test(s))
	/*
	 true 
	 * 原因：因为【.】统配符在 u修饰符的辅助下，可以匹配超过两个字节的字符， 进而返回true
	 * */
	
}
```

【.】统配符的缺点：

​	虽然【.】统配符能匹配 2个字节以下的所有字符，但是对于换行符，段落分隔符，行分隔符，回车符它也还是匹配不了。



##### s 修饰符

这个修饰符也叫 dotAll 模式。

作用：专门针对换行符，段落分隔符，行分隔符，回车符的特殊字符进行匹配处理，可将其视为 `.*` 通配符处理。不需要单独使用 `/s` 之类的进行匹配。

示例：

```javascript
    let str = `<ul>
    <li>
        <a>肖生克的救赎</a>
        <p>上映时间：2019-06-13</p>
    </li>
    <li>
        <a>阿甘正传</a>
        <p>上映时间：2012-02-11</p>
    </li>
</ul>`;

    //普通模式
    let reg = /<li>\s+<a>(.*?)<\/a>\s+<p>(.*?)<\/p>/;

    //dotAll 模式，所有\s换行符，\p 分隔符都以 .* 通配符处理
    let reg1 = /<li>.*?<a>(.*?)<\/a>.*?<p>(.*?)<\/p>/gs;

    const res = reg.exec(str);

    console.log(res);

    let res2;
    while(res2 = reg.exec(str)){
        console.log(res2);
    }
```

#### 命名捕获分组

在正则表达式中， `()`  代表分组捕获，意为当 `()`  中的正则匹配到值时则单独作为一个分组的值返回。

在 ES9 之前，RegExp 仅仅只返回值，而如今，可以通过为 `()`  **起别名**来达到分组索引，并将 `()`  分组匹配到的值保存到 `groups`  属性中。

语法：

```javascript
const xx = /(?<name>.*)/g;
```

描述：为 `(.*)`  这个正则命名为 `name`  ，当 匹配到 `.*` 时，则将匹配到的内容放置在 `groups`  属性中以 `name` 为名保存。

示例：

```javascript
let str = '<a href="http://www.auguigu.com">尚硅谷</a>';

const reg = /<a href="(?<href>.*)">(?<text>.*)<\/a>/g;
//为两个分组分别取名 href 和 text 

const res = reg.exec(str);
    
console.log(res);
```

![](js-media/正则命名捕获分组.png)

#### 反向断言

正反断言：即**根据匹配目标前后的内容进行唯一性识别**，判断其前/后的内容是否是要匹配的目标。

##### 正向断言

语法：

```javascript
const x = /\d+(?=bos)/g;
```

作用：只匹配**后面**的内容为 `bos`  的 `\d+` 数字返回。

##### 反向断言

语法：

```javascript
const x = /(?<=bos)\d+/g;
```

作用：只匹配**前面**的内容为 `bos` 的 `\d+`  数字返回。

示例：

```javascript
let str1 = 'JS521314156么么哒555啦啦啦';

const reg1 = /(?<=哒)\d+/g; //匹配前面为 哒 的数字
const reg2 = /\d+(?=啦)/g;  //匹配后面为 啦 的数字

const res1 = reg1.exec(str1);
const res2 = reg2.exec(str1);

console.log(res1); //555
console.log(res2); //555
```



### 字符串扩展

#### Unicode 扩展

鉴于ES5对Unicode编码字符的解析处理不到位，ES6针对于Unicode编码字符的处理进行了优化与完善。

##### Unicode 编码字节数计算

​	**Unicode 字符2个字节为一个长度值，中文是4个字节，英文是2个字节。**

​	Unicode编码以 \u0xFFFF 为计数标准，其中FFFF四位代表着Unicode字符2个字节以下的字符组成，也就是说 \u 后面的字符如果超过了四位，则代表超过了两个字节，以四个字符组成为两个字节，多出来的额外计算，如果没有超过四位，则代表这个Unicode字符是两个字节以下。

```javascript
console.log('\u0061')  //  a
console.log('\u20BB7') // ₻7 没有解析出正确的字符
```

如果想要让超过了两个字节位数的Unicode编码字符正常解析，则通过 **{}  符号将\u 后面的字符包裹起来进行解析。**

```javascript
console.log('\u{20BB7}')	// 𠮷  解析正常
```

##### 新增API

###### codePointAt()

在ES5中，针对于Unicode编码字符的解析处理，通常都是使用 charCodeAt() 方法来完成。

charCodeAt(index)

​	作用：根据Unicode字符对象操作，给定字符串中的指定索引字符取值，每次以 两个字节为单位取值。

​	缺点：每次都以固定的2个字节为一个单位进行取值，如果碰到中文字符，那么就会将中文字符拆分成两份进行解析，不好处理。

为此，ES6提供了  codePointAt(index)  方法。

​	作用：根据所给定的在字符串中的索引位置，自动计算出Unicode字符的字节长度，并以得出的字节数为单位来进行解析，也就说如果给定的索引目标是中文字符，那就按照中文字符的四个字节数为单位进行解析，反之，如果是英文字符就以两个字节为单位进行解析。

这样就能避免，不管是中文字符还是英文字符都能以对应的字节数进行解析，比较好处理。

示例：

```javascript
{
	let s = '𠮷'
	console.log(s.length)  //2 【2个字节为一个长度值，中文是4个字节，英文是2个字节】
	console.log(s.charAt(0))  //�
	console.log(s.charAt(1))  //�
				
	console.log(s.charCodeAt(0))  //55362
	console.log(s.charCodeAt(1))	//57271
	/*charCodeAt() 每次以 两个字节为单位取值*/
				
	let s2 = '𠮷a'
	console.log(s.length)  /3
	console.log(s.codePointAt(0))	// 134071
	console.log(s.codePointAt(0).toString(16)) //  20bb7  === \u{20BB7}【𠮷】
	console.log(s.codePointAt(1))
	console.log(s.codePointAt(1).toString(16))
	/*codePointAt: 自动计算出字符的字节数，以得出的字符的字节数单位来解析字符*/
}
```



###### String.formCodePoint()

作用：能解析 2 个字节以上的Unicode字符为正常字符

```javascript
var str = String.fromCodePoint('0x20BB7')
console.log(str)  //𠮷
```



ES5中，一般通过使用 String.formCharCode() 方法来解析 Unicode字符。

```javascript
var str = String.fromCharCode('0x20BB7')
console.log(str)  //ஷ 
```

作用：解析Unicode字符为正常字符

缺点：不能解析超过2个字节以上的Unicode字符	

为此。ES6提供了 新API **formCodePoint()** 。

##### 遍历接口

在ES5之前，遍历带有Unicode 编码字符的字符串，通常使用普通 for 循环来完成Unicode编码字符的提取。如：

```javascript
{
	let str = "\u{20BB7}abc"
				
	for(let i=0;i<str.length;i++){
		console.log('es5:',str[i])
		// � � a b c
	}
}
```

但是，普通for循环遍历带有Unicode编码字符的字符串，**不能对两个字节以上的Unicode字符解析**，为此，ES6提供了新方式。

###### for (let code of str){}

ES6 针对于遍历Unicode字符串提供了一种新型的 for 循环体系，这个for循环体系可以针对2个字节以上的Unicode字符进行解析。

基本格式：

```javascript
for(let code of str){
    console.log(code)
}
```

- code: 接收遍历过来的Unicode字符
- str: 带有Unicode字符的字符串

**for (let code of str){}  类似于 for(let str in arr){} 的结构。但是for (let code of str){} 循环可以进行多个值遍历与接收**

 示例：

```javascript
{
	let codes = "\u{20BB7}abc"
				
	for(let code of codes){
		console.log('es6:',code)
		//𠮷 a b c
	}
    
    for(let [index,value] of [1,2,3,4,5,6].entries()){										console.log(index + ':' + value)
	}
}
```



#### 新增API

ES6为字符串对象新增了一些API，如下：

##### includes(char)

作用：判断字符串中是否存在某个字符。有返回true， 没有则返回false。

```javascript
let str = 'string'
console.log(str.includes('r')) //true
```

##### startsWidth(str)

作用：判断某个字符串是否以指定的字符或字符串为开头，匹配正确返回 true，匹配错误返回false。

```javascript
let start = 'String Nodes'
console.log(start.startsWith('Str'))	//true
```



##### endsWidth(str)

作用：判断某个字符串是否以指定的字符或字符串为结尾，匹配正确返回 true，匹配错误返回false。

```javascript
let start = 'String Nodes'
console.log(start.endsWith('Nodes'))	//true
```



##### repeat(num)

作用：按照给定倍数，复制指定字符串 num 次，并返回复制后的字符串结果。

```javascript
let chars = 'abc'
console.log(chars.repeat(3))		//复制 3 次，abcabcabc
```



##### padStart(length,char)

作用：根据给定字符char 对字符串前面部分进行补白处理，规定补白之后的字符串为指定 length 长度。

简单理解就是，对字符串进行判断补全操作，一般应用于 日历中，例如：'1' 字符串，表示的日期为 ‘01’，这时候可以使用padStart，规定2个长度，并给定补全的值是 '0'，只要字符串长度低于 给定的length长度值，也就是单位为个数就进行补全操作。

```javascript
console.log('1'.padStart(2,'0')) //01
//进行补白操作，'1’字符串前面补一个0字符，字符串总长度为2
```



##### padEnd(length,char)

与padStart ()作用相反。

作用：根据给定字符char 对字符串后面面部分进行补白处理，规定补白之后的字符串为指定 length 长度。

简单理解就是，对字符串进行判断补全操作，一般应用于 日历中，例如：'0' 字符串，表示的日期为 ‘10’，这时候可以使用padEnd，规定2个长度，并给定补全的值是 '1'，只要字符串长度低于 给定的length长度值，也就是单位为个数就进行补全操作。

```javascript
console.log('1'.padEnd(2,'0')) //10
//进行补白操作，'1’字符串后面补一个0字符，字符串总长度为2
```

##### trim()

作用：清除传入字符串 **首尾两侧** 的**空白**。

##### trimStart()

作用：清除传入字符串 **开始处** 的**空白**。

##### trimEnd()

作用：清除传入字符串 **末尾处** 的**空白**。

##### trimLeft()

作用：清除传入字符串 **左侧** 的**空白**。

##### trimRight()

作用：清除传入字符串 **右侧** 的**空白**。

示例：

```javascript
let str = '   165 668    ';
console.log(str.trim());        //165 668
console.log(str.trimStart());   //165 668    
console.log(str.trimEnd());     //   165 668
console.log(str.trimLeft());    //165 668    
console.log(str.trimRight());   //   165 668
```

##### matchAll()

作用：用于批量匹配正则字符串，该方法返回一个 Iterator 可迭代结果，并包含有 `next()` 方法用于迭代匹配结果。

也可使用 `...` 扩展运算符，`for ... of`  循环来迭代出匹配结果。

示例：

```javascript
let str = `<ul>
    <li>
        <a>肖生克的救赎</a>
        <p>上映时间：2019-06-13</p>
    </li>
    <li>
        <a>阿甘正传</a>
        <p>上映时间：2012-02-11</p>
    </li>
</ul>`;    

let reg1 = /<li>.*?<a>(.*?)<\/a>.*?<p>(.*?)<\/p>/gs;
const result = str.matchAll(reg1);
console.log(result); //RegExpStringIterator {}
console.log([...result]);
/*
 * 0: "<li>↵        <a>肖生克的救赎</a>↵        <p>上映时间：2019-06-13</p>"
   1: "肖生克的救赎"
   2: "上映时间：2019-06-13"
 * */
```

#### 模板字符串

​	描述：通过使用指定格式设定一个模板，专门用于格式化解析字符串，通常使用该模板来动态解析字符串数据，并最终返回格式化后的字符串数据。

基本格式：

```javascript
`${name} , ${datas}`

//name , age :代表要接收字符串数据的变量名
```

`` : 设定字符串模板的特殊符号，用于包裹准备格式化字符串的变量，代表要创建一个字符串模板，使用变量存储一个字符串模板。

`${}` :  用于在字符串模板中，使用 ${} 包裹起来代表创建一个可接收并解析字符串数据的变量名，其可用于指定某个变量，代表要接收此变量中的字符串数据用于格式化。【类似于JSP的EL 表达式】

且在设定格式化变量名的时候，模板格式化变量名必须与已有的变量名相同，否则接收不到数据。【内部会查找这个变量，并获取这个变量中的字符串数据】

**注意：字符串模板只能接收并解析字符串数据，其他的解析不了**

示例：

```javascript
let name = 'Karry'
let age = '25'
let formatter = `i am ${name},${age}` 
//指定了 name 与 age 变量。接收这两个变量的字符串数据，并用于格式化

console.log(formatter)  // i am Karry,25
```

简单案例【动态解析格式化数据】：

```javascript
{
	let Person = [
		{
			name : "黄开军",
			info: "湖南软件职业学院"
		},
		{
			name : "Karry",
			info: "北京市海淀区"
		},
		{
			name : "Jack",
			info: "江苏省南京市"
		}
	]
					
	for(let i = 0;i<Person.length;i++){
		let name = Person[i].name
		let info = Person[i].info
		let format = `i am ${name},${info}`
		console.log(format)
		/*
		 i am 黄开军,湖南软件职业学院
		 i am Karry,北京市海淀区
		 i am Jack,江苏省南京市
		 * */
	}
}
```



#### 标签模板

标签模板其实不是模板，而是函数调用的一种特殊形式，使用 `` 来调用指定函数。"标签"指的是函数，紧随其后的是函数的参数列表。 

**专门用于解析并处理 字符串模板的格式化变量标签 ${name}，传入的参数也是模板格式化标签 **

如：

```javascript
let a = 5,b = 10

tag `Hello ${a+b} world ${a+b}`

```

```javascript
let a = 5,b = 10

function tag (s,v1,v2,v3){
    // s 是一个数组，用于返回传入的模板字符串的结果，类型为数组
	// v1 v2 v3 参数 分别对应着传入的字符串格式化标签 ${a+b},${a+b},${a-b}
    
	console.log(s)		// ["Hello ", " world ", "", raw: Array(3)]
	console.log(v1)		// 15
	console.log(v2)		// 15
	console.log(v3)		// -5
	return  s + v1 + v2
	// 使用 + 连接，相当于将所有传入的字符串模板中的格式化标签结果，使用 逗号分隔的形式串联起来
	
}
console.log(tag `Hello ${a+b} world ${a+b} ${a-b}`)	//Hello , world ,1515
//这个标识名tag,它是一个函数。整个表达式的返回值，就是tag函数处理模板字符串之后的返回值。函数tag会依次接收到多个参数。
```



##### 使用场景

###### 过滤HTML字符串

作用：防止用户输入恶意内容

示例：

```javascript
function SaferHTML(templateData){
    var s = templateData[0];
    var i;
    for(i = 1;i<arguments.length;i++){
        var arg = String(arguments[i]);

        //sender里面可能有特殊字符，进行转义
        s += arg.replace(/&/g,"&amp;")
                .replace(/</g,"&lt;")
                .replace(/>/g,"&gt;");
        s += templateData[i];
    }
    console.log(i);//2，表示这个循环只执行了一次，因为templateData[0]="<p>",arguments这个数组只有${sender}这个元素，后面一长串字符都是templateData[2];
    return s;
}
var sender = '<script>alert("abc")</script>';
var message = SaferHTML`<p>${sender} has sent you a message.</p>`;
console.log(message);
```

![img](https://images2015.cnblogs.com/blog/1019970/201705/1019970-20170509202046816-943851740.png)



###### 多语言转换【国际化处理】

作用：

```javascript
var book = {
    title:"shiji",
    author:"simaqian"
};
var book1 = {
    title:"sanguo",
    author:"luo"
};
var myBooks = [book,book1];
function hashTemplate(templateData){
    var s = "";
    var i = 0;
    while(i<templateData.length){
        s += templateData[i++];
        if(i<arguments.length){
            s += arguments[i];
        }
    }
    return s;
}
var libraryHtml = hashTemplate`
    <ul>
        #for book in ${myBooks}
            <li><i>${book.title}</i> by ${book.author}</li>
        #end
    </ul>
`;
console.log(libraryHtml);
/*
    <ul>
        #for book in [object Object],[object Object]
            <li><i>shiji</i> by simaqian</li>
        #end
    </ul>
*/
```



#### String.raw

ES6还为原生的String对象提供了raw方法 

String.raw  是一个函数，往往用来充当模板字符串的处理函数，返回一个反斜线都被转义（即反斜线前面再加一个反斜线）的字符串，对应于替换变量后的模板字符串 

只不过它的调用方式有两种，一种是 ``   一种是 ()。前者调用方式可以直接进行字符串模板的编译解析操作。而后者调用方式则传入参数需要有 raw 属性才能被内部解析。

###### String.raw``

String.raw`` 方法可以作为处理模板字符串的基本方法，它会将所有变量替换，并对反斜线不进行转义，方便下一步作为字符串使用 

​	ES6 提出了字符串模板，但是由于默认的字符串数据当中如果函数有换行符等特殊符号，会自动转义并执行换行操作，而为了避免字符串模板解析出来的数据发生此问题，保持字符串数据的完整性，不将换行符等符号转义并执行，就提出了 String.raw API、

```javascript
console.log(String.raw`Hi\n${1+2}`)  //保持字符串数据完整性，不进行转义换行操作
//Hi\n3
console.log(`Hi\n${1+2}`) //默认将 \n 转义换行。
/*
* Hi
* 3
*/
```

###### String.raw()

String.raw()方法也可以作为正常的函数使用，这时，其第一个参数应该是一个具有raw属性的对象，且raw属性的值应该是一个数组。 

raw()  的作用：将传入的指定字符串进行串插操作。如：

```javascript
String.raw({raw: 'test'},0,1,2)  //  't0e1s2t'

//等同于
String.raw({raw:['t','e','s','t']},0,1,2)
```



### 数值扩展

ES6 为Number对象表示的数值方法进行了扩展以及改变了一些静态方法的所属对象【将一些方法移到了其他对象下】。

###### 多进制写法

ES6中的二进制写法，以 0b【B】开头后面跟1,0

```javascript
{
    console.log(0B111110111) //503
}
```

八进制写法：以0o 开头后面跟进制。

```javascript
{
    console.log(0o767)   //503
}
```

#### Number.MAX_SAFE_INTEGER

ES6 为Number对象新增的常量，表示可存储的最**大**数值上限。

#### Number.MIN_SAFE_INTEGER

ES6 为Number对象新增的常量，表示可存储的最**小**数值上限。

一般使用这两个常量来判断指定数值是否可以存储在内存中。

```javascript
console.log(Number.MAX_SAFE_INTEGER) //9007199254740991
console.log(Number.MIN_SAFE_INTEGER) //-9007199254740991
```

**注意：如果存储的数值超过了以上两个上下限，那么可能会出现存储数值不正确的情况，会有一定危险性。**

#### 新增API

##### Number.isIngeter(num)

作用：判断传入的数值是不是整数，是整数返回true， 非整数返回false。

**注意：此函数接收的参数必须是一个数值【Number类型】！**，有时候可能对于 字符串类型的数值，JS引擎内部会自动将其转换为数值类型， 但是此函数并不会做此操作，它只会检测参数类型是否 === number

```javascript
console.log(Number.isInteger(20))		// true
```

此外，如果传入的参数是有小数点的，但是数值大小等于整数，例如：22.0 ，这样的数值其实也是可以通过的。

```javascript
console.log(Number.isInteger(22.0))		// true
```

可以看出，此函数内部是将传入的数值参数中的整数去除查看是否有小数点剩余的数值，如果没有代表是整数 返回true，有代表是浮点数  返回false。

##### Number.isSafeInteger(num)

作用：判断传入的数值是否在有效上下限数值范围内，如果在有效上下限数值范围外，则返回false。

此函数传入的数值必须 === number 类型，也就是数值，例如 '20' 这种数值内容的字符是不可行的。

```javascript
console.log(Number.isSafeInteger(10))  //true
```

##### Math.trunc(num)

作用：将传入的参数【浮点数】进行取整，并返回整数。

```javascript
console.log(Math.trunc(4.5))		//4
```

##### Math.sign(num)

作用：判断传入的参数数值，是否是整数，负数，非整数或0。

注意： 此函数如果传入数值内容的字符串，那么内部会将其自动转换为数值类型进行判断。例如: '50' 。

整数： 返回1 ，负数：返回 -1，非整数：返回NaN，0 ： 返回 0

```javascript
console.log(Math.sign(10))		//1
console.log(Math.sign('10'))	//1
console.log(Math.sign(-10))		//-1
console.log(Math.sign(0))		//0
console.log(Math.sign('foo'))	//NaN
```

##### Math.abrt(num)

作用：计算并返回传入的数值参数的立方根数值。

```javascript
console.log(Math.cbrt(8))  //2 【8的立方根是2】
```

### 数组扩展

ES6针对于数组的操作主要是API方面的扩展以及【...】运算符。

#### ... 展开运算符 

ES6新增了一个运算符 【...】，这个运算符主要是针对于数组使用。

作用：将定义好的数组中的元素列表分割成多个独立的单值并返回。

```javascript
let arr = [1,2,3,4]
console.log(...arr)
console.log(...[1,2,3,4])
//1 2 3 4 : 解析出来的1 2 3 4这四个数组元素，都成为了独立的值可单独进行操作。
```

它也可以用于 合并多个数组到一个数组中，原理：先将多个数组使用 展开运算符【...】 展开，赋值给一个数组。

```javascript
{
	let list = [1,2,3,4]
	let list2 = [5,6,7,8]
	let list3 = [9,10,11,12]
	let sumArr = [...list,...list2,...list3] 
    // 在一个数组中，将所有数组 的成员解析展开出来，并存储到同一个新数组中。
	console.log(sumArr)
	// [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
}
```



#### 新增API

##### 实例对象API

###### arr.map(func)

作用：映射并遍历整个 arr 数组，传入一个回调函数，数组的所有成员都依次调用此回调函数，根据函数结果返回一个新数组。

传入的回调函数有两种调用形式。

- **arr.map(function(item){..})** 

item: 遍历到的每个子元素，可以对 item 子元素做出运算操作并返回一个新数组。

```javascript
{
    let arr = [1,2,3,4,5]
	let arrhou =arr.map(function (item){
		return  item + 1	//每个子元素 + 1
	})
    console.log(arrhou)// [2, 3, 4, 5, 6]
}
```

- **arr.map(function (elem,index,arr) {})**

参数列表：

elem : 当前数组本身

index： 遍历到的每个子元素的索引值

arr：遍历到的每个子元素

```javascript
{
    let list = [1,2,3,4,5]
	let listhou = list.map(function (elem,index,list){
		console.log(list)	//数组本身
		// [1,2,3,4,5]
		console.log(index)	// 元素当前索引
		// 0 1 2 3 4 
		console.log(elem + 1)	// 遍历到的每个元素
		// 2 3 4 5 6 
	})
}
```

map 和 forEach 的区别：

- `forEach` ：迭代一个数组，接收 `item` 和 `index` 两个参数，返回 `undefined`
- `map`：迭代一个数组，接收 `item` 和 `index` 两个参数，可以每次循环之后 `return` 一个数组项，最终返回一个新的数组

###### arr.reduce(func)

作用：**从左到右【从第一个成员到最后一个成员】**遍历数组的所有成员并依次累加值，最终返回一个累加值。

reduce() 函数接收一个func 回调函数，回调函数中可接受以下四个参数：

function(x , y, startindex, arr) {} 参数列表：

- x :	当前数组第一个成员【必选】

- y :	当前数组第二个成员 【必选】

- startindex : 设定遍历的初始索引位置 【可选】

- arr ： 数组本身【可选】

```javascript
let list = [1,2,3,4,5,6]
let sum = list.reduce(function (x,y){
	console.log(x,y)
	return x + y
	// 1 2 
	// 3 3
	// 6 4
	// 10 5
	// 15 6
	// 累加最终值：21
})
```



###### arr.reduceRight(func)

作用：**从右到左【从最后一个成员到第一个成员】**遍历数组成员并依次累加值，最终返回一个累加的值。【与reduce 相反】

reduceRight() 函数接收一个func 回调函数，回调函数中可接受以下四个参数：

function(x , y, startindex, arr) {} 参数列表：

- x :	当前数组第一个成员【必选】

- y :	当前数组第二个成员 【必选】

- startindex : 设定遍历的初始索引位置 【可选】

- arr ： 数组本身【可选】

```javascript
let  list  = [1,2,3,4,5]
let  sum = list.reduceRight(function (x,y){
	console.log(x,y)
	return x + y
	/*
	 5 4
	 9 3
	 12 2
	 14 1
	 最终累计值：15
	 * */
})
```



###### arr.filter(func)

作用：过滤数组的所有成员。参数是一个回调函数，其中定义过滤子元素的条件，数组的所有成员都会依次调用此回调函数，并最终根据条件过滤返回一个新数组。

注：**`filter()` 方法会创建一个新数组，新数组中的元素是通过检查数组中符合条件的所有元素。即 `filter()` 会对 `return` 后面的元素进行 `true` / `false` 判断，如果为 `true` 则添入新的 `filter` 数组中，`false` 则不会**。

> **filter 中的函数体 ： () => item.id ，会对 `item.id` 判断，如果不为空则为 true 返回新数组，否则 false**。

filter() 函数有两种参数形式：

- **arr.filter(funciotn (item){})**

item : 遍历到的数组成员

```javascript
{
	let list = [2,3,4,5,6,7,9,90]
	let arr = list.filter(function (item){
		return (item > 5) // 过滤数组元素  大于 5 的元素，并将 大于5的数组成员装进新数组中返回
	})
	console.log(arr)	//[6, 7, 9, 90]
}
```

- **arr.filter(fun (item){},obj)**

fun：回调函数

​	item ： 遍历到的每个数组成员

obj ： 传入一个对象，用于 绑定函数中的 this，这个对象中的所有属性都可以在 fun 回调函数中使用，并且当传入一个对象， fun 回调函数中的 this 就指向这个 对象。

```javascript
{
    let chart = [8,12,3,564,7,45,594]
	let lis = list.filter(function (item){
					
		// 依次判断数组成员是否大于 5
		return item > this.max // this => obj
		// 传入了一个对象， 当前环境上下文为 此对象
	},{max : 5})
    
	console.log(lis)
}
```

###### arr.some(func)

作用：接收 func 回调函数参数，依次判断数组中的成员是否符合某种条件。

func 回调函数接收三个参数：

- **elem：遍历到的数组成员**

- **index：遍历到的数组成员索引值**

- **arr：数组本身**

**some() 方法只要数组中的其中一个成员返回true，整个 some() 方法返回的都是true**

```javascript
{
	let  list = [1,2,3,4,5,6]
	let falg = list.some(function (elem,index,arr){
		return arr[index] > 3 // elem > 3
	})
	console.log(falg)	
    //true ，只要一个数组成员值，大于 3 ，返回true， 那么整个 some() 方法都返回true。
}
```

###### arr.every(func)

作用：接收 func 回调函数参数，依次判断数组中的成员是否符合某种条件。

func 回调函数接收三个参数：

- **elem：遍历到的数组成员**

- **index：遍历到的数组成员索引值**

- **arr：数组本身**

**every() 方法只要数组中的必须所有成员都返回true，整个 every() 方法才是true**

```javascript
{
	let list = [0,123,54,897,4]
	let falg = list.every(function (elem){
		return typeof elem === 'number'
	})
	console.log(falg)	
    //true ，必须数组所有成员的 类型都是 number ，那么整个 every() 方法才返回true。
}
```



###### arr.forEach(func)

作用：遍历数组中的成员，但是不返回任何值，只是单纯的遍历功能。

注意：只要是可迭代遍历的对象都会内置 forEach() 函数 ，例如 Map，Array。

参数列表：

func：回调函数，可在其中对遍历到的数组成员进行操作。

```java
{
    let chart = [8,12,3,564,7,45,594]
    chart.forEach(function (item){
		console.log(item) // 8 12 3 564 7 45 594
	})
}
```

###### arr.flat(num)

作用：**降维数组，可将二维数组，降为 一维数组 返回**。可传入 `num`  表示降维的**深度**，默认为 1， 即 1 层。

若要 三维数组 降维 成 一维数组，则传入 2，代表 3 => 1 ，降低 2 层。

示例：

```javascript
const array = [1,2,3,4,[4,5]];// 二维数组
const array1 = [1,2,3,4,[5,6,[7,8,9]]]; //三维数组

console.log(array.flat()); // [1, 2, 3, 4, 4, 5]
// 传入 2 表示将 三维数组 降低为 一维数组。
console.log(array1.flat(2)) //[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

###### arr.flatMap(func)

作用：**将`arr` 降低为 一维数组，再传入 `func`  迭代回调，对 `arr`  每个具体数组元素进行运算操作。**

适用场景：若 `arr` 是二维甚至三维数组，在迭代数组元素的同时，可事先将其降低为 一维数组再针对于具体单个数组元素的值进行运算操作，否则无法进行。

示例：

```javascript
const result = [1,2,3,4,5].flatMap(item => [item * 10]);
console.log(result); // [10, 20, 30, 40, 50]
```

###### arr.sort(func)

作用：对 arr 数组进行排序。

规则：若不传入 `func`  排序回调，则默认**以该数组包含有 number 数值类型的元素进行数值的从小到大排序**。

- `func`  排序回调：

  > 可根据 a,b 前后两个元素的对比进行排序。
  >
  > 若 a-b **运算**返回**正数**，则是**从大到小**排序
  >
  > 若 a-b **运算**返回**负数**，则是**从小到大**排序。

  - `a` ：**上一个元素**
  - `b`：**下一个元素**

排序示例：

```javascript
// 正序 
this.orderList.sort((a, b) => {
   //若为正数，则 a 前项后移，b 后项前移，若为负数，则 a b 两项不动
   return a.price - b.price;
})

//反序 ：前项后移，后项前移
this.orderList.sort((a, b) => {
    //若为正数，则 b 后项前移，a 项后移，若为负数，则 a b 两项不动
    return b.price - a.price;
})
```



##### 静态API

###### Array.of(arr)

作用：将传入的参数列表重构成一个数组并返回。

如果没有传入参数，则返回一个空数组

```javascript
let arr = Array.of(1,0,5,8,9)
console.log(arr)  //(5) [1, 0, 5, 8, 9]
			
let empty = Array.of()
console.log(empty)  // []
```

###### Array.from(arr,callback)

此函数一共有两种形式使用，一种是只传入一个参数的，一种是传入两个参数。如下：

###### Array.from(arr)

作用：将传入的集合列表重构成JS中真正的数组对象。

描述：不是看起来是列表就是数组，例如：通过DOM API操作获取到的元素列表其实一开始还不是真正的数组无法进行数组操作，只有经过JavaScript的一定处理后才能转换为真正的JS数组在JS脚本中使用数组的API进行操作。

例如：

```javascript
let pList = document.querySelectorAll("p")
console.log(pList)	
/* NodeList(6) [p, p, p, p, p, p] 
	* 注意：这里是Nodelis，不是Array，
	* 这表明这只是一个元素列表，并不是真正的元素数组，不能使用数组的API进行操作。
 * 例如：*/
console.log(pList.push('p')) // pList.push is not a function
```

转化为真正的数组结构：

```javascript
//转为数组
let pArr = Array.from(document.querySelectorAll("p"))
console.log(pArr)	// (6) [p, p, p, p, p, p]
console.log(pArr.push('p')) //7
```

###### Array.from(arr,callbak)

作用：

arr : 用于映射的数组。

callback：用于遍历并操作传入的数组中的每一个元素，最终返回一个被更新数值后的 新数组。类似于 map 函数。

```javascript
let newArr = Array.from([1,3,5],function (item){return item * 2 })
				/*item : 对应着遍历到的数组的元素，可对其实时更新值并返回给原数组*/
console.log(newArr) //(3) [2, 6, 10]
```

###### Array.fill()

此函数一共有两种形式使用，一种是只传入一个参数的，一种是传入两个参数。如下：

###### Array.fill(item)

作用：将数组中的所有元素都替换成传入此函数的元素。

```javascript
var replaceArr = [10,10,25].fill(7) //将所有元素替换为7
console.log(replaceArr)		//(3) [7, 7, 7]
```

###### Array.fill(item,startIndex,endIndex)

作用：类似于replace 函数的作用，将数组中指定起始位置startIndex 到 结束位置 endIndex，中的所有元素都替换为指定元素 item。

```javascript
var indexReplace = [1,2,5,4,5,6].fill(3,2,3)  
// 将起始索引为2 开始直到索引位置为3之间的元素替换为3
console.log(indexReplace) //(6) [1, 2, 3, 4, 5, 6]
```

###### Array.keys()

作用：返回数组所有遍历到的元素的索引，从 0 开始。一般配合  for(let .. of ..){} 循环配合

```javascript
for(let key of [1,2,3,4,5,6].keys()){
	console.log(key) //0,1,2,3,4,5
}
```

###### Array.values()

作用：返回数组所有遍历到的元素。一般配合  for(let .. of ..){} 循环配合.

```javascript
for(let value of [1,2,3,4,5,6].values()){
	console.log(value) //1,2,3,4,5,6
}
```



###### Array.entries()

作用：返回数组遍历到的所有元素的 索引 与其 对应的 value值。一般配合  for(let .. of ..){} 循环配合

```javascript
for(let [index,value] of [1,2,3,4,5,6].entries()){
    //[index,value] 一次性接受多个遍历的数值
	console.log(index + ':' + value)
	/*
	 * 0:1
	 * 1:2
	 * 2:3
	 * 3:4
	 * 4:5
	 * 5:6
	 * */
}
```

###### Array.copyWithin()

作用：从当前数组中选择指定两个索引位置处的元素作为替换元素，替换指定索引处以及后一个索引处位置的两个元素。

参数列表：Array.copyWithin( replaceIndex,itemstartIndex,itemendIndex)

replaceIndex：要被替换的元素的位置，紧随其后一个元素也会被替换。

itemstartIndex: 从当前数组中选择开始位置索引的元素

itemendIndex：从当前数组中选择结束位置索引的元素，

```javascript
console.log([1,2,3,4,5].copyWithin(0,3,4))	//  [4, 5, 3, 4, 5]
/*
 * 选择索引位置为 3 【4】，和索引位置为4 【5】的两个元素作为替换元素，准备替换索引为 0 以及紧随其后一个索引的元素为索引为3的值和索引为4的值。
 * */
```

###### Array.find(callback)

作用：传入回调函数，回调函数中定义元素的匹配规则，回调函数中接收 item 形参表示遍历到的每个数组子元素，可以使用 item 去定义匹配规则。最终会返回数组中符合条件的元素。

```javascript
var ret = findArr.find(function (item){ 
    return item > 3
})
console.log(ret)  //4
/*
item : 遍历 findArr数组的每一个元素
查找当前数组 findArr 中 item 元素 > 3 的结果列表中的第一个元素。
*/
```

###### Array.findIndex(callback)

作用：传入回调函数，回调函数中定义元素的查找规则，最终查找并返回当前数组中匹配的第一个元素的索引值。

```javascript
let findArr = [1,2,3,4,5,6]
console.log(findArr.findIndex(function (item) { return item > 3})) // 3
/*
查找当前数组 findArr 中 item 元素 > 3 的结果列表中的第一个元素的索引值
*/
```

手动实现 find() 方法和 findindex() 方法：

```javascript
Array.prototype.myfind = function (condition){
    //一开始进入此方法就会默认遍历该数组实例对象。  【this 指向调用原型方法的实例对象】
    for(let i = 0;i < this.length;i++){
        
        //传入的回调中有 item 与 index 两个形参，
        //item : this[i] 遍历到的每个元素，
        //i : 数组元素下标索引值
        // 如果condition()中 条件是 return item === 3 就是表示  this[i] === 3 为true则 return
        if(condition(this[i],i)){ 
            // return this[i]  //将元素返回
            return  i //表示返回当前元素的索引
        }
        
    }
}

//使用
var  item = [1,2,3,4,5,6,7].myfind(function (item,index){
    return item > 5
    // this[i] > 5?
})

console.log(item)   //6
```

由此可以发现，其实 find() 和 findindex() 两者内部实现原理都差不多，只是前者返回元素，后者返回索引下标。

###### Array.includes(item)

作用：判断当前数组中是否包含指定元素，有返回true， 没有则返回 false。

注意：includes() 函数可以对 NaN 类型进行匹配判断，而这在ES5中是会语法报错的。

```javascript
let inArr = [1,2,3,NaN]
console.log(inArr.includes(1))  //true
console.log(inArr.includes(NaN))	// true
```



### 对象扩展

ES6 对于对象的声明，属性声明，运算符以及方法API都进行了修改以及扩展。

#### 对象简写表示法

##### 属性

ES5，使用 key : value 的形式定义对象的属性。

```javascript
let name = 'huang'
let age = '125'
let objES5 = {
	name: name,
	age : age
}
console.log(objES5)		//{name: "huang", age: "125"}
```

ES6，则直接通过引用外部变量的方式来完成属性的动态定义。

```javascript
let name = 'huang'
let age = '22'
let objES6 = {
	name,
	age  // 引用变量名来为对象创建属性。
}
console.log(objES6)		//{name: "huang", age: "22"}
```



##### 方法

ES5：也是通过使用 key : value 的方式来完成定义的。

```javascript
let objES5 = {
	hello : function (){
		console.log('hello world')
	}
}
objES5.hello()		//hello world
```

ES6，则是直接类似于函数表达式直接声明对象中的方法即可。

```javascript
let objES6 = {
	hello(){
		console.log('hello world')
	}
}
objES6.hello()		//hello world
```



#### 属性表达式

在定义一个对象的时候，如果想要让对象的值暂时固定为某个值。

ES5，使用 key : value 的方式来完成。

```javascript
let obj = {
    name : 'huang',
    age : 15
}
```

ES6，虽然也是使用 key : value 的形式来完成，但是属性的 key 需要使用 [] 中括号包裹起来，中括号中的属性名，将指向指定变量的值作为这个属性的属性名，从而实现属性名的动态设定，随着变量值的改变而改变对象的 属性名。

```javascript
let name = 'huang'
let Obj_es6 = {
	[name] : 'huang'  //将指定变量的值作为对象的属性名来动态设定
}

console.log(Obj_es6)	//{huang: "huang"}
```

关于属性表达式的调用

由于对象使用属性表达式来动态编写属性名，此时就不能以固定的属性名来调用此属性了，且属性表达式是引用某个动态变量的值，那么如果想要调用对象的动态属性，可以引用被属性表达式引用的变量来作为条件查找属性。

```javascript
{
	let name = 'names'
	let obj = {
		[name]: 'huang',
		age :15
	}
	console.log(obj[name])
}
```



#### 新增API

##### Object.is(item,item)

item: 互相判断的值。

作用：**内部使用 === 运算符**对函数传入的两个参数值进行相等比较，如果相等返回true，否则返回false。

```javascript
console.log(Object.is('132','132'))		//true
```

##### Object.assign(item,item)

作用：传入两个对象，将第一个对象的属性值**浅拷贝【只拷贝属性值的引用地址，不拷贝引用结构】**给第二个对象.。**最终返回复制的对象，其中包含两个对象的属性值**。

item：要进行拷贝的两个对象。

```javascript
console.log(Object.assign({a:'123'},{b:'456'}))		//{a: "123", b: "456"}
```

Object.

### 函数扩展

ES6 为函数部分新增了参数默认值，rest参数，扩展运算符，箭头函数，this绑定，尾调用等特性。

#### 参数默认值

ES6规范函数在定义形参列表时，可以给形参预先设定默认值，如果调用函数时没有传入指定实参值，那么函数形参可以使用默认值来替代。

```javascript
function abs(x, y = "default"){
	console.log(x , y)
}
abs('this is')  //this is default
abs('hello','world') //hello world
```

#### 形参作用域

**形参列表所处在的作用域是函数作用域，也正因此形参是局部变量。**

​	ES6规定函数形参可以设定默认值，如果此时形参a的默认值设定为当前形参列表中形参b同名的变量名。而由于形参同属于一个函数作用域中，按照**变量查找法，先在当前作用域查找是否有此变量，有则引用，没有则向上查找，【注：形参也算是变量】**。所以，JS引擎就会将形参a设定的默认值指向同属于同一个作用域的形参b。

```javascript
function test(x,y = x){
	console.log(x,y)
}
test('我是 x 形参')
// 我是 x 形参 我是 x 形参
```

而如果没有设定与其他同名的变量，则向上引用外币变量。

```javascript
{
    let vue = '外部变量vue'
	function test2(x , y = vue){
		console.log(x,y)
	}
	test2('内部形参 x ')
	//内部形参 x  外部变量vue
}
```

#### rest 参数

ES6为函数形参列表定义数量提供了rest参数功能，指的是 **可变长度的形参列表，可同时定义并传入多个实参。**

rest 参数使用 【...形参名】 格式进行表示，【...】代表的是未知长度，可能会有多个数量。

注意：rest 参数之后不能再定义形参，否则会编译报错，因为rest参数已经是个未知长度的数组了。后面再加个参数就没必要了。

rest 参数列表会将传入的实参列表转换为数组，可以内部使用for 循环对rest参数进行遍历。

可以发现， rest参数与函数内部属性 arguments 作用很像，只不过 rest参数没有 argument[0] 的问题。

```javascript
function rest(...args){
	for(let v of args){
		console.log(v)
	}
}
rest(1,2,3,4,5,6,7,8,9)
// 1 2 3 4 5 6 7 8 9
```



#### 箭头函数【重点】

ES6为函数的定义开创了一个革命性的重要创新，ES6规定以简短的格式描述一个函数定义的过程。

也就是说 **箭头函数就是函数的简写形式**。

箭头函数既然是函数的简写形式，必然是拥有着函数的大部分特性，包括但不限于函数名，形参列表，函数体。

##### 基本格式

```javascript
/*箭头函数定义*/
let 函数名  = 形参列表 => 函数体

/*调用*/
函数名(形参)
```

箭头函数规定以 = 作为形参列表与函数名之间的连接标识，以 => 作为形参列表与函数体之间的连接标识。

以上格式等同于：

```javascript
function 函数名(形参列表){ 函数体 }
```

可以发现，其实箭头函数与真实函数的定义代码差别在于，**箭头函数没有 function 关键字，以 【=>】取代【{}】 作为函数体的标识，箭头函数体的执行与普通函数一样，使用 函数名() 格式。。**

示例：

```javascript
{
	let func = v => v * 2
	/* 函数名   形参    返回值 */
	console.log(func(5)) //10
}
```

等同于：

```javascript
{
    function func(v){
        return v *2
    }
    console.log(func(5))  //10
}
```

##### 关于-形参

箭头函数的形参列表定义：

单个形参，只需要定义形参名即可。

```javascript
let func1 = v => v * 5
console.log(func1(5))  //25
```

如果有多个形参列表，则使用 ()  包裹，代表有此箭头函数多个形参。如果不使用 () 包裹则会报错。

```javascript
let func2 = (v,x) => v / x
console.log(func2(10,5))	//2
```

如果没有形参，则直接使用 空括号 () 表示无形参。

```javascript
let func3 = ()=> 5
console.log(func3())	//5
```

形参默认值，箭头函数的形参默认值与普通函数定义的格式一样。

```javascript
let foo = (a = 1,b = 2) => {
	console.log(a,b)
}
foo()  //1 2
```

形参解构赋值，可以将形参的赋值，使用解构赋值模式来完成。【注：这不是默认值，是不可改变的】

```javascript
let foo = ([a,b] = [1,2]) => {
	console.log(a,b)
}
foo()  //1 2
```



##### 关于-函数体

箭头函数的函数体形式有三种写法，分别对应着返回值，返回字面量对象以及函数体。

###### x = x => x*y

描述：**直接编写运算过程代表箭头函数是最终结果是一个 return 返回值。**

注意：只写返回值格式的箭头函数，不加 return，否则会报错

```javascript
let foo = ()=> 5 * 10
console.log(foo())  //50
```

###### x = x => ({})

描述：**使用 ({.. : ..}) 格式来返回一个字面量对象。**

```javascript
let foo = ()=> ({name: '2',age: 10})
console.log(foo())		//{name: "2", age: 10}
```

###### x = x => {...}

描述：**使用 {}  定义多行代码的函数体，并在其中编码函数体的逻辑代码。**

```javascript
let foo2 = ()=> {
	console.log(1)
}
foo2()  //1
```



##### 作为 回调函数使用

箭头函数相当于是一个函数的简写形式 function(){} ，所以箭头函数也可以用来当做 回调函数 CallBack使用。

```javascript
let lis = [1,2,3,4,5]

lis.map((item,index) => {
	console.log(item + ':' + index)
	/* 1:0	 2:1  3:2  4:3  5:4 */
})
```

##### 箭头函数的 this

​	在箭头函数出现之前，每个新定义的函数都有它自己的 `this`值（在构造函数的情况下是一个新对象，在严格模式的函数调用中为 undefined，如果该函数被作为“对象方法”调用则为基础对象等）。`this`被证明是令人厌烦的面向对象风格的编程。 **但是箭头函数不是函数，它通常作为回调函数使用，所以它没有自己的this。箭头函数中的 this 表示为调用它的宿主环境对象。**

箭头函数的this定义：**箭头函数的this是在定义函数时绑定的，不是在执行过程中绑定的。简单的说，函数在定义时，this就继承了定义函数的对象。**

​	也就是说，**箭头函数 的this 是继承于上一个作用域的对象。也就是说谁定义了箭头函数，箭头函数中的 this 就指向谁。**

​	所以，这会很好的解决匿名函数和setTimeout和setInterval的this指向问题。我们不用再去给其用that变量存储this。

例如：

```javascript
{
	function foo(){
		console.log(this)
		this.head = ()=> {
			console.log(this)
		}	
	}
	let fun = new foo()	//foo {} foo 函数 的 this 执行 foo 函数对象自己
	fun.head()		
    //箭头函数的 this 由于只能用于回调 函数，所以只能指向上一层调用它的对象。foo {head: ƒ}
}
```

以及

```javascript
{
	let a = 10
	function test2(){
		this.a = 22
		return ()=>{ console.log(this.a) }	//当 test2() 函数执行回返回 这个箭头函数并输出this
	}
				
	var x = new test2()()	//test2()函数 自执行，22
}
```



##### 缺陷

虽然箭头函数给函数定义带来了许多方便，但是由于 箭头函数存在有以下缺点：

- **没有自己的 this，**【箭头函数不会创建自己的 this,它只会从作用域链的上一层继承this，普通函数对象会有自己的this 属性，指向函数对象自己**】**
- **没有 arguments属性**
- **没有 super 或 new.target 属性 **
- **不能作为构造器使用**
- **没有 prototype 属性**
- **不能使用 yield 命令，因此箭头函数不能作为 Generator 函数**

例如：

```javascript
{
	let arrow = (...args)=> {
		console.log(this)  // window
		console.log(this.arguments)  //undefined 【没有arguments 属性】
	}
				
	arrow(1,2,3,4)
				
	let arr = new arrow(1,2,3,4)		
	// arrow is not a constructor 【arrow 不能作为构造器使用】
}
```

所以必须结合程序的实际设计过程来决定究竟是使用箭头函数还是普通函数来定义。

##### 不适用场景

###### 1、作为对象的方法

由于箭头函数不能绑定 this，那么箭头函数中的 this 永远是上一层的父对象的this，作为对象的属性时，this的指向则不再是对象本身了，这就造成了意想不到的结果  。

```javascript
var a = "name"
var obj  = {
	[a]: 'huangkaijun',
	hello: (e)=>{
		console.log(this) //Window 这就代表方法内部不能指向自己的属性
	}
}
obj.hello()
```

2、动态绑定 this，在通常情况下， 如果使用DOM绑定事件处理函数，希望函数中的this绑定DOM对象，但是如果使用了箭头函数，则this的指向就会出乎意料、

```javascript
document.querySelector("p").addEventListener("click",()=>{
	console.log(this) //Window 
})
				
document.querySelector("div").addEventListener("click",function (){
	console.log(this) //<div>ww</div> 
})
```

3、作为原型方法

由于箭头函数的this指向上一层作用域的对象，那么如果将箭头函数作为某个对象的原型方法， 恰好使用到了 this，那么由于箭头函数的this不绑定当前对象，从而会导致对象调用自己的方法返回的却不是自己。

```javascript
{
	function Person (name){
		this.name = name
	}
				
	Person.prototype.say = function (){
		console.log(this)
					// 打印出构造函数自己
	}
	Person.prototype.isay  = ()=> {
		console.log(this)
	}
				
	let person = new Person('黄开军')
	person.say()		// Person {name: "黄开军"}
	person.isay()		// Window
}
```



#### :: 双冒号运算符

​	箭头函数可以绑定 this 对象，很大程度上减少了函数显式绑定 this 对象的写法（call , apply , bind）。但是箭头函数不是所有场合都适用的，所以ES7提出了 **函数绑定运算符** 的概念，**用来取代call , apply , bind调用**。

函数绑定运算符使用并排的双冒号【::】定义。

双冒号左边是一个对象，右边是一个函数。该运算符会自动将左边的对象作为上下文环境【this对象】，绑定到右边函数里面。也就是说，右边函数的 this 就指向了 左边的对象。这等同于【call,apply,bind】函数的作用。

示例：

```javascript
foo::bar;
// 等同于
bar.bind(foo);
 
foo::bar(...arguments);
// 等同于
bar.apply(foo, arguments);
 
const hasOwnProperty = Object.prototype.hasOwnProperty;
function hasOwn(obj, key) {
  return obj::hasOwnProperty(key);
}
```

如果双冒号左边为空，右边是一个对象的方法，则等于将该方法绑定在该对象上面。

```javascript
var method = obj::obj.foo;
// 等同于
var method = ::obj.foo;
 
let log = ::console.log;
// 等同于
var log = console.log.bind(console);
```

双冒号运算符的运算结果，还是一个对象，因此可以采用链式写法。

```javascript
import { map, takeWhile, forEach } from "iterlib";
 
getPlayers()
::map(x => x.character())
::takeWhile(x => x.strength > 100)
::forEach(x => console.log(x));
 
// 例二
let { find, html } = jake;
 
document.querySelectorAll("div.myClass")
::find("p")
::html("hahaha");
```



#### 尾调用

尾调用是函数式编程中的思想，并不是新特性，而是一个编程设计思想。

尾调用指的是在函数体最后一句代码是函数，通俗地说，**函数 a 的函数体的最后一句代码是调用函数b并返回函数b的结果**。

作用：尾调用的最主要的用处就在于性能提升，在之前，多个函数之间互相嵌套调用可以使用函数递归来完成，但是函数递归调用非常消耗性能，所以被废弃了，自此，函数的尾调用就出现了。

使用场景：当某个程序中，会出现不得不多个函数之间互相嵌套调用，但是又当心性能消耗问题的时候，可以使用函数尾调用思想来完成。

尾调用示例：

```javascript
{
	function a(vue = 10){
		console.log('a:',vue)
	}
				
	function b(){
		return a(10)
	}
	b()  //a: 10
}
```

以上尾调用的代码，虽然看似执行了一个函数，其实是执行了两个函数，并执行的这个函数返回的结果是另外一个函数的结果。

### Symbol 数据类型

在ES6之前，对象的属性名只能是字符串，这样很容易造成字符串的冲突。

为此，ES6中引入了一种新的基本数据类型   Symbol。

#### 概念

Symbol 数据类型表示的是 **标识某个变量的值唯一**，也就是说，通过Symbol创建的某个变量，JS引擎会为这个Symbol变量添加一个唯一性标识ID，并存储在Symbol注册表中，表示这个标识变量的值是唯一的，独一无二的。

Symbol的作用也仅仅是为变量添加一个唯一性的标识ID，不能为其赋值。

例如：某个变量的值在程序设计中是统一唯一的，且有多个模块引用这个变量，这时候就可以使用Symbol 数据类型将此变量预先设定为唯一值标识。

#### Symbol 注册表

**Symbol全局注册表是一个类似全局作用域的共享环境，也就是说你不能假设目前环境中存在哪些键** 

![](js-media/Symbol注册表.png)

#### 创建Symbol变量

ES6 创建Symbol变量有两种形式：

##### Symbol()   

1、直接使用 Symbol(variable)  函数调用的形式，为变量添加唯一性标识ID。

如果传入参数代表此唯一变量的**键【key】,也可以是该Symbol变量的描述**，可以被Symbol注册表引用并查找，如果没有传参代表此唯一变量没有键可被引用。

```javascript
let  name = Symbol() 
console.log(name) //Symbol()

const PROP_NAME = Symbol('first-name')
console.log(PROP_NAME) // Symbol(first-name) 键：first-name
```

原理如图：

![](js-media/Symbol.png)

##### Symbol.for(variable)

2、使用 Symbol.for(variable) 格式创建Symbol变量，传入的参数表示这个唯一变量的**键【key】,也可以是该Symbol变量的描述**。
键的作用：用于标识 Symbol 变量，可以避免同名冲突的同时，也可用于通过键查找对应的Symbol变量。
如果使用 Symbol.for(variable) 没有传入键，那么键的值为 undefined。

```javascript
let aoo = Symbol.for('first-name')
console.log(aoo) 	// Symbol(first-name)	键：first-name

let uns = Symbol.for()
console.log(uns)	// Symbol(undefined)  键： undefined
```

实现过程：
	Symbol.for() 方法首先会在全局Symbol注册表中，查找键为 'first-name'的Symbol是否存在，如果存在，直接返回已有的Symbol；否则，创建一个新的Symbol，并使用这个键在Symbol注册表中注册，随机返回新创建的 Symbol。
后续如果再传入同样的键调用 Symbol.for() 会返回相同的 Symbol。

而如果同时创建了两个相同键的Symbol，其实是后者引用的前者Symbol变量的值，从而相比较会返回true。

```javascript
let uid = Symbol.for('uid')	 //定义Symbol变量
let uids = Symbol.for('uid') // 引用已有的Symbol变量

console.log(uid === uids)	//true

```

#### typeof 检测 symbol

由于 Symbol 是一个基本数据类型，就像string， number一样，所以如果使用`typeof ...` 检测Symbol变量的话，返回的是 其包装类型 `symbol`。

```javascript
let aoo = Symbol('first-name')
console.log(typeof aoo) 	//symbol
```

#### 唯一性比较

​	**由于 Symbol变量是唯一的，所以如果将两个 Symbol 变量相互进行严格比较，那么必会返回 false【两个都是唯一的，不会相等】。**

```javascript
let aoo = Symbol()
let aoos = Symbol()
let aoosw = Symbol('first-name')

console.log(aoo === aoos) 	// false
console.log(aoos === aoosw)	//false
```

#### 检索Symbol 键

##### Symbol.keyFor(symbol)

作用：传入Symbol变量，在Symbol全局注册表中检索并返回与其对应的键。

**注意：此函数不能检索 Symbol('..') 格式创建的Symbol变量的键**

```javascript
 {
	let  uuid = Symbol('name')
	let uid = Symbol.for('name')
	console.log(Symbol.keyFor(uuid))	//undefined
	console.log(Symbol.keyFor(uid))		//name
}
```

#### Symbol.iterator 迭代属性

ES6 规定，默认的 Iterator 接口部署在 Symbol.Iterator 属性中，或者说，一个数据结构只要有 Symbol.iterator 属性就可以认为是 “可遍历的（Iterator）”

原生具备 Iterator 接口的数据结构如下：

- Array 
- Map
- Set
- String
- TypedArray
- 函数的 arguments 对象
- NodeList 对象

如图：

![](js-media/每个对象的[Symbol.iterator]迭代接口.png)

=> 注意：Object.keys({a:123}) 之所以能被迭代，是因为此方法返回的是 Array 数组结构。

代码示例：

```javascript
JavaScript的可迭代对象
1）数组Arrays
 
console.log([][Symbol.iterator])
  
for(let x of ['a','b'])
    console.log(x)
 
2）字符串Strings
console.log(""[Symbol.iterator])
for(let x of "abc")
    console.log(x)
 
3）Map
let map = new Map().set('a', 1).set('b', 2);
console.log(map[Symbol.iterator]);
for (let pair of map) {
    console.log(pair);
}
 
4）Set
let set = new Set().add('a').add('b');
for (let x of set) {
    console.log(x);
}
 
 
5）arguments
function printArgs() {
    for (let x of arguments) {
        console.log(x);
    }
}
printArgs('a', 'b');
 
6）Typed Arrays
 
7）Generators，ES6新增加
```



#### Symbol 类型强制转换

由于Symbol类型没有与其他数据类型逻辑等价的值，所以**不能将 Symbol强制转换为 string 或 number 类型**。

在使用 console.log() 时来输出Symbol的内容时，内部会调用Symbol的toString()方法并输出有用的信息。也可以像下面那样直接使用 String() 构造函数进行自动包装来获取相同的字符串内容。

```javascript
let  uid = Symbol.for('uid'), desc = String(uid)
console.log(desc) //Symbol(uid)
```

String()函数调用了uid.toString()方法，返回字符串类型的Symbol描述内容，但是，如果将Symbol与一个字符串拼接会导致程序抛出错误： 

```javascript
let uidDesc = Symbol.for('uid') + ''; //报错
```

同样也不能转为数字类型 :

```javascript
let uidSum = Symbol.for('uid') /1; //报错
```

**只有在使用逻辑操作符时，Symbol可以正常运行，因为Symbol与JS的非空值类似，其等价布尔值为true。**



#### Symbol 对象API

##### Symbol.hasInstance

- 一个在执行instanceof时调用的内部方法，用来检测对象的继承信息。
- Symbol.hasInstance方法只接受一个参数，即要检查的值。如果传入的值是函数的实例，则返回true：

```javascript
let arr = []
console.log(arr instanceof Array)	//true

//等价于
console.log(Array[Symbol.hasInstance](arr))	//true
```

本质上，ES6只是将instanceof操作符重新定义为此方法的简写语法，现在引入方法调用以后，就可以随便改变instanceof的运行方式了：

```javascript
function MyObject(){
    // empty
}
Object.defineProperty(MyObject, Symbol.hasInstance,{
    value : function(v){
          //console.log(v);   //MyObject {}
          return false;
    }
})
let obj = new MyObject();
console.log(obj instanceof MyObject );  // false
/*
* obj实际上是MyObject的实例，但是我们将Symbol.hasInstance的返回值硬编码为false以后
* 即使使用instanceof运算符也只是返回false
*/
```

我们可以按照自己的喜好任意重构Symbol.hasInstance，但是改写源码会造成不可预期的后果，所以请在必要的情况下只改写自己声明的函数Symbol.hasInstance属性

##### Symbol.isConcatSpreadable

- 一个布尔值，用于表示当传递一个集合作为Array.prototype.concat()方法的参数时，是否应该将合集内的元素规整到同一层级。
- JS数组的concat方法被设计用于拼接两个数组，不但接受数组参数，也可以接收非数组参数：

```javascript
let colors1 = ['red'];
let colors2 = ['green'];
let color3 = 'black';
console.log(colors1.concat(colors2, color3)); //["red", "green", "black"]
```

JS规范声明，凡是传入了数组的参数，就会自动将他们分解为独立元素。
Symbol.isConcatSpreadable属性是一个布尔值，如果该属性值为true，则表示对象有length属性和数字键，故它的数值型属性值应该被独立添加到concat调用的结果中。这个属性默认情况下不会出现在标准对象中，它只是可选属性，用于增强作用于特定对象类型的concat方法的功能，有效简化其默认特性：


```javascript
let collection = {
      0:'Hello',
      1:'World',
      length:2,
      [Symbol.isConcatSpreadable]:true
}
let message = ['Hi'].concat(collection);
console.log(message.length); //3
console.log(message); //["Hi", "Hello", "World"]

// 假设将 [Symbol.isConcatSpreadable]:false改为这样，那么运行结果就变为了：
/ * 
* console.log(message);
* ['Hi', {
*       0:'Hello',
*       1:'World',
*       length:2,
*       [Symbol.isConcatSpreadable]:true
* }]
* /
```

##### Symbol.match

- 一个在调用String.prototype.match()方法时调用的方法，用于比较字符串。
- 接受一个字符串类型的参数，如果匹配成功则返回匹配元素的数组，否则返回null。

##### Symbol.replace：

- 一个在调用String.prototype.replace()方法时调用的方法，用于替换字符串的子串。
- 接受一个字符串类型的参数和一个替换用的字符串，最终依然返回一个字符串。

##### Symbol.search 

- 一个在调用String.prototype.search()方法时调用的方法，用于在字符串中定位子串。
- 接受一个字符串类型的参数，如果匹配到则返回数字索引，否则返回 -1 。

##### Symbol.split

- 一个在调用String.prototype.split()方法时调用的方法，用于分割字符串。
- 接受一个字符串参数，根据匹配内容将字符串分解，并返回一个包含分解后片段的数组。

##### Symbol.toPrimitive

- 该方法被定义在每一个标准类型的原型上，并且规定了当对象被转换为原始值时应该执行的操作。
- 该方法接受一个值作为参数，该值在规范中被称为“类型提示(hint)”,分别是：number、string或default，对应的返回分别是数字、字符串活无类型偏好的值。
  对于大多数标准对象，数字模式有以下的特性，根据优先级的顺序排列如下：
  1.调用valueOf()方法，结果为原始值，则返回；
  2.否则调用toString()方法，结果为原始值，则返回；
  3.如果再无可选值，则抛出错误。
  对于大多数标准对象，字符串模式有以下优先级排序：
  1.调用toString()方法，结果为原始值，则返回；
  2.否则调用valueOf()方法，结果为原始值，则返回；
  3.如果再无可选值，则抛出错误。
  在大多数情况下，标准对象会将默认模式按数字模式处理（除了Date对象，在这种情况下，会将默认模式按字符串模式处理）

```javascript
function Temperature(degrees){
    this.degrees = degrees;
}
Temperature.prototype[Symbol.toPrimitive] = function(hint){
    switch (hint){
        case 'string' : 
                return this.degrees + '\u00b0' ; //degrees symbol
        case 'number':
                return this.degrees;
        case 'default':
                return this.degrees + '度'
    }
}
var freezing = new Temperature(32);

console.log( freezing/2 ) //16
console.log(String(freezing) ) //32°
console.log( freezing + '!' );  //32度!
```

##### Symbol.toStringTag

- 一个在调用Object.prototype.toString()方法时使用的字符串，用于创建对象描述。

##### Symbol.unscopables

- 一个定义了一些不可被with语句引用的对象属性名称的对象集合。

##### description

- 返回 Symbol 对象的文本内容。

#### Symbol的小扩展

```javascript
let firstName = Symbol('欧阳不乖');
let lastName  ='Hello';
let person = {
    [firstName]:'爱谁谁',
    [lastName]:'World'
}

console.log( person.firstName ); // undefined
console.log( person[Symbol('欧阳不乖')] ) //undefined
console.log( person[firstName] ); // 爱谁谁

console.log( person.last ); // undefined
console.log( person[lastName] ); // World

console.log( firstName ); // Symbol('欧阳不乖')
console.log( Symbol('欧阳不乖') ); // Symbol('欧阳不乖')
console.log( firstName==Symbol('欧阳不乖') ); // false

console.log( String(Symbol('欧阳不乖'))+'yes' ); //Symbol(欧阳不乖)yes

console.log( Symbol('欧阳不乖')=== Symbol('欧阳不乖')  ); //false
console.log( Symbol('欧阳不乖')== Symbol('欧阳不乖')  ); //false

console.log( Object.is( Symbol('欧阳不乖'), Symbol('欧阳不乖')) );  //false
```


#### 用处

Symbol 变量通常结合属性表达式作为对象的唯一动态属性名使用，代替常量以及将Symbol变量定义为类的私有属性/方法。

【属性表达式是根据变量的动态赋值而动态更改对象属性名，但是如果给变量设定为Symbol类型，变量值唯一，从而对象的属性名也是唯一的了。】。

在对象中使用Symbol变量作为对象的属性，那么对象的属性名就会变为 Symbol(...)。如：

```javascript
{
	let name  = Symbol.for('abc')
	let abc = 'sd'
	let obj = {
		[name]: 'huang',
		abc: 'add'
	}
				
	console.log(obj)	//{abc: "add" , Symbol(abc): "huang"}
}
```

同时，获取对象中的Symbol属性，可以通过 obj[变量名] 引用预先定义好的Symbol变量名来获取到对象中对应的的Symbol属性。【前提是预先定义了Symbol变量，否则无法取到值】

```javascript
{
	//预先标识这两个常量值是唯一的
	const PROP_NAME = Symbol('first-name')
	const PROP_AGE = Symbol('age')
	console.log(PROP_NAME)
				
	let obj = {
		/*使用Symbol唯一变量作为对象的唯一属性名*/
		[PROP_NAME] : '黑龙江',
		[PROP_AGE] : '15'
	}
	console.log(obj[PROP_NAME],obj[PROP_AGE])		//黑龙江 15
}
```



##### 遍历Symbol属性

如果对象中定义了Symbol属性，那么使用 for in循环 和 for of 循环 是无法获取到Symbol属性的，这两个 for循环的作用仅仅只是获取普通属性。

```javascript
{
	/*一个人的背景组成，以下属性是唯一的：
		姓名，户籍，性别等等属性都是相对于自身来说是唯一的属性，
		而 age年龄会随着时间增长，所以值不唯一。*/
	const PROP_NAME_F = Symbol('first-name')	// 首姓
	const PROP_NAME_L = Symbol('last-name')		// 姓名
	const PROP_ADDRESS = Symbol('address')		// 户籍地址
	const PROP_SEX  = Symbol('sex')		// 性别
					
	let person = {
		[PROP_NAME_F] : 'Alex',
		[PROP_NAME_L] : 'Class',
		[PROP_ADDRESS] : '湖南省郴州市',
		[PROP_SEX] : '男',
		age : 19,
		school: '湖南软件职业学院'
	}
				
	for(let [index,value] of Object.entries(person)){
		console.log([index,value])
		// ["age", 19] 
		// ["school", "湖南软件职业学院"]
		// 只取出了非Symbol属性 age, school。
	}
}
```

以上代码可以看出，for 循环不能取出对象中的Symbol属性，为此ES6提供了以下两种API来获取对象的Symbol属性：

###### Object.getOwnPropertySymbols(obj)

作用：取出对象中的Symbol属性名列表，并返回一个Symbol属性名的数组。

**注意：只取对象中的Symbol属性名。后期可根据Symbol属性名来获取Symbol属性值**

```javascript
{
	/*一个人的背景组成，以下属性是唯一的：
		姓名，户籍，性别等等属性都是相对于自身来说是唯一的属性，
		而 age年龄会随着时间增长，所以值不唯一。*/
	const PROP_NAME_F = Symbol('first-name')	// 首姓
	const PROP_NAME_L = Symbol('last-name')		// 姓名
	const PROP_ADDRESS = Symbol('address')		// 户籍地址
	const PROP_SEX  = Symbol('sex')		// 性别
					
	let person = {
		[PROP_NAME_F] : 'Alex',
		[PROP_NAME_L] : 'Class',
		[PROP_ADDRESS] : '湖南省郴州市',
		[PROP_SEX] : '男',
		age : 19,
		school: '湖南软件职业学院'
	}

    let SymbolArr = Object.getOwnPropertySymbols(person)
    console.log(SymbolArr) \
    //[Symbol(first-name), Symbol(last-name), Symbol(address), Symbol(sex)]
}
```

根据Symbol属性名获取Symbol属性值：

```javascript
{
	/*一个人的背景组成，以下属性是唯一的：
		姓名，户籍，性别等等属性都是相对于自身来说是唯一的属性，
		而 age年龄会随着时间增长，所以值不唯一。*/
	const PROP_NAME_F = Symbol('first-name')	// 首姓
	const PROP_NAME_L = Symbol('last-name')		// 姓名
	const PROP_ADDRESS = Symbol('address')		// 户籍地址
	const PROP_SEX  = Symbol('sex')		// 性别
					
	let person = {
		[PROP_NAME_F] : 'Alex',
		[PROP_NAME_L] : 'Class',
		[PROP_ADDRESS] : '湖南省郴州市',
		[PROP_SEX] : '男',
		age : 19,
		school: '湖南软件职业学院'
	}

    let SymbolArr = Object.getOwnPropertySymbols(person)
    //[Symbol(first-name), Symbol(last-name), Symbol(address), Symbol(sex)]
    
    /*既然是数组，那么可以使用数组的遍历方式，forEach() 函数来完成*/
	SymbolArr.forEach((item)=> {
		console.log(item,person[item])
		/*
		 * 
		 * Symbol(first-name) "Alex"
		 * Symbol(last-name) "Class"
		 * Symbol(address) "湖南省郴州市"
		 * Symbol(sex) "男"
		 * */
	})
}
```



###### Reflect.ownKeys(obj)

Reflect 是ES6中引入的新对象，表示反射对象。

此对象提供了一个API用来遍历对象中的**所有属性，包括Symbol属性**。并以**数组**形式返回。

原理：使用Reflect 的反射机制解析出对象的所有结构并可以从中操作对象。

**注意：此方式先非Symbol属性，后取Symbol属性。**

```javascript
{
	/*一个人的背景组成，以下属性是唯一的：
		姓名，户籍，性别等等属性都是相对于自身来说是唯一的属性，
		而 age年龄会随着时间增长，所以值不唯一。*/
	const PROP_NAME_F = Symbol('first-name')	// 首姓
	const PROP_NAME_L = Symbol('last-name')		// 姓名
	const PROP_ADDRESS = Symbol('address')		// 户籍地址
	const PROP_SEX  = Symbol('sex')		// 性别
					
	let person = {
		[PROP_NAME_F] : 'Alex',
		[PROP_NAME_L] : 'Class',
		[PROP_ADDRESS] : '湖南省郴州市',
		[PROP_SEX] : '男',
		age : 19,
		school: '湖南软件职业学院'
	}

    let reflectKeys = Reflect.ownKeys(person)
	reflectKeys.forEach(function (item){
		console.log(item,person[item])
		/*
		 * age 19
		 * school 湖南软件职业学院
		 * Symbol(first-name) "Alex"
		 * Symbol(last-name) "Class"
		 * Symbol(address) "湖南省郴州市"
		 * Symbol(sex) "男"
		 * */
					
	})
}
```



#### 应用场景

##### 1：使用Symbol来作为对象属性名(key)

在这之前，我们通常定义或访问对象的属性时都是使用字符串，比如下面的代码：

```javascript
let obj = {
  abc: 123,
  "hello": "world"
}

obj["abc"] // 123
obj["hello"] // 'world'
```

而现在，`Symbol`可同样用于对象属性的定义和访问：

```javascript
const PROP_NAME = Symbol()
const PROP_AGE = Symbol()

let obj = {
  [PROP_NAME]: "一斤代码"
}
obj[PROP_AGE] = 18

obj[PROP_NAME] // '一斤代码'
obj[PROP_AGE] // 18
```

随之而来的是另一个非常值得注意的问题：就是当使用了Symbol作为对象的属性key后，在对该对象进行key的枚举时，会有什么不同？在实际应用中，我们经常会需要使用`Object.keys()`或者`for...in`来枚举对象的属性名，那在这方面，Symbol类型的key表现的会有什么不同之处呢？来看以下示例代码：

```javascript
let obj = {
   [Symbol('name')]: '一斤代码',
   age: 18,
   title: 'Engineer'
}

Object.keys(obj)   // ['age', 'title']

for (let p in obj) {
   console.log(p)   // 分别会输出：'age' 和 'title'
}

Object.getOwnPropertyNames(obj)   // ['age', 'title']
```

由上代码可知，Symbol类型的key是不能通过`Object.keys()`或者`for...in`来枚举的，它未被包含在对象自身的属性名集合(property names)之中。所以，利用该特性，我们可以把一些不需要对外操作和访问的属性使用Symbol来定义。

也正因为这样一个特性，当使用`JSON.stringify()`将对象转换成JSON字符串的时候，Symbol属性也会被排除在输出内容之外：

```javascript
JSON.stringify(obj)  // {"age":18,"title":"Engineer"}
```

我们可以利用这一特点来更好的设计我们的数据对象，让“对内操作”和“对外选择性输出”变得更加优雅。

然而，这样的话，我们就没办法获取以Symbol方式定义的对象属性了么？非也。还是会有一些专门针对Symbol的API，比如：

```javascript
// 使用Object的API
Object.getOwnPropertySymbols(obj) // [Symbol(name)]

// 使用新增的反射API
Reflect.ownKeys(obj) // [Symbol(name), 'age', 'title']
```

##### 2：使用Symbol来替代常量

先来看一下下面的代码，是不是在你的代码里经常会出现？

```javascript
const TYPE_AUDIO = 'AUDIO'
const TYPE_VIDEO = 'VIDEO'
const TYPE_IMAGE = 'IMAGE'

function handleFileResource(resource) {
  switch(resource.type) {
    case TYPE_AUDIO:
      playAudio(resource)
      break
    case TYPE_VIDEO:
      playVideo(resource)
      break
    case TYPE_IMAGE:
      previewImage(resource)
      break
    default:
      throw new Error('Unknown type of resource')
  }
}
```

如上面的代码中那样，我们经常定义一组常量来代表一种业务逻辑下的几个不同类型，我们通常希望这几个常量之间是唯一的关系，为了保证这一点，我们需要为常量赋一个唯一的值（比如这里的'AUDIO'、'VIDEO'、 'IMAGE'），常量少的时候还算好，但是常量一多，你可能还得花点脑子好好为他们取个好点的名字。

现在有了`Symbol`，我们大可不必这么麻烦了：

```javascript
const TYPE_AUDIO = Symbol()
const TYPE_VIDEO = Symbol()
const TYPE_IMAGE = Symbol()
```

这样定义，直接就保证了三个常量的值是唯一的了！是不是挺方便的呢。

##### 使用Symbol定义类的私有属性/方法

我们知道在JavaScript中，是没有如Java等面向对象语言的访问控制关键字`private`的，类上所有定义的属性或方法都是可公开访问的。因此这对我们进行API的设计时造成了一些困扰。

而有了`Symbol`以及`模块化机制`，类的私有属性和方法才变成可能。例如：

- 在文件 a.js中

```javascript
const PASSWORD = Symbol()

class Login {
  constructor(username, password) {
    this.username = username
    this[PASSWORD] = password
  }

  checkPassword(pwd) {
      return this[PASSWORD] === pwd
  }
}

export default Login
```

- 在文件 b.js 中

```javascript
import Login from './a'

const login = new Login('admin', '123456')

login.checkPassword('123456')  // true

login.PASSWORD  // oh!no!
login[PASSWORD] // oh!no!
login["PASSWORD"] // oh!no!
```

由于Symbol常量`PASSWORD`被定义在a.js所在的模块中，外面的模块获取不到这个Symbol，也不可能再创建一个一模一样的Symbol出来（因为Symbol是唯一的），因此这个`PASSWORD`的Symbol只能被限制在a.js内部使用，所以使用它来定义的类属性是没有办法被模块外访问到的，达到了一个私有化的效果。



### Set集合

ES6 中引入了集合的概念，集合主要分别两种表现形式 Set 和 Map，都是用来存储数据的容器，只不过两者之间内部的数据结构以及存取方式不同。

#### 概念

Set 集合内部数据结构是数组形式的，由于普通的Array数组存储的数据是可重复的，为了满足存储无重复数据的数组结构，ES6引入了Set集合。

**特性：**

- **内部数据结构为  数组结构，元素唯一，无重复值 **
- **Set 集合不会添加重复的成员**
- **Set 构造函数可以接受所有可迭代对象【数组】作为参数并将其构造成无重复数据的Set数组** 
- **Set集合可以存入任何类型的元素，同时，key 与 value 都指向同一个元素。**

##### 基本格式

Set 集合对象的定义方式主要有两种：

1、new Set() ; 

此方式定义的Set 集合内部是一个空数组，可以后期为其添加元素

```javascript
let list = new Set()
```

2、new Set(arr);

此方式将可迭代的数组对象作为参数传入Set集合当中，将此其构建成 无重复值的Set集合。

如果传入的数组中有重复值，Set集合内部会自动将其 **去重**。

```javascript
let arr = new Set([1,2,3,1,2,3])

//自动去重
console.log(arr)
// 0: 1	 1: 2	2: 3
```

注意：Set集合内部成员之间是否重复，是通过 `Object.is()` 方法进行严格相等判断【===】。所以如果传入的数组中有数值内容的字符串，例如`'2'`，它会进行 ===  判断，判断出 `'2' `类型是string，与 `2 ` 的number类型不匹配，代表两个值之间并不重复，两者则会存储。



##### 常用属性/方法

##### size 属性

作用：返回当前Set集合的长度值。

```javascript
let arr = new Set([1,2,3,1,2,3])

console.log(arr)
// 0: 1	 1: 2	2: 3
console.log(arr.size)		//size: 3
```


##### add(item) 

作用：为当前Set集合添加子元素。

注意：如果添加的子元素在当前Set集合中已存在，会添加无效。

```javascript
{
	let list = new Set()
	list.add(1)
	list.add(2)
	list.add(2)
	list.add(1)
	list.add('2')
	// 存储了两个重复值
	console.log(list) //Set(2) {1, 2,'2'} 
}
```

同时，add() 方法可以使用链式编程的形式进行一步多次调用添加子元素、

```javascript
{
	let list = new Set()
	list.add(1).add(2).add(3).add(4).add(5)
	console.log(list)
	// Set(5) {1, 2, 3, 4, 5}
}
```

##### has(item)

作用：判断当前Set集合是否存在有元素item，如果有返回true，没有则返回false。

```javascript
{
	let arr = [1,2,3,4,5,6]
	let list = new Set(arr)
	console.log(list.has(2)) //true
}

```

##### delete(item)

作用：删除当前Set集合当中指定 key 的元素，删除成功返回true，删除失败返回 false。

```javascript
{
	let arr = [1,2,3,4,5,6]
	let list = new Set(arr)
	list.delete(1)
	console.log(list)	// Set(5) {2, 3, 4, 5, 6}
}

```

##### clear()

作用：清空当前Set集合

```javascript
{
	let arr = [1,2,3,4,5,6]
	let list = new Set(arr)
	list.clear()
	console.log(list) //Set(0) {}
}
```

#### 遍历Set集合

Set集合内部结构是数组结构，所以可以使用for 相关循环对Set集合进行遍历迭代。

Set集合的遍历是插入时的顺序。

##### for .. of ... 循环

```javascript
for(let key of list.keys()){
	console.log('keys',key)
	// keys 1 keys 2 keys 3 keys 4 keys 5 keys 6
}
				
for(let value of list.values()){
	console.log(value)
	// 1 2 3 4 5 6
}
				
for(let item of list.entries()){
	console.log(item)
	//  [1, 1]  [2, 2]  [3, 3]  [4, 4]  [5, 5]  [6, 6]
}
```

##### forEach() 循环

```javascript
list.forEach(function (item){
	console.log(item)
	// 1 2 3 4 5 6
})
```

#### Set集合与数组

##### 区别

Set集合与数组类似，但Set集合成员的值都是唯一的，没有重复的值。
Set 集合可以通过遍历方法操作集合中的每一个成员，但不能像数组那样通过索引访问集合中的成员。
Set 集合与 Array数组的区别：

```javascript
const arr = [1,2,3,4,5,6]
const list = new Set(arr)

console.log(list)
/*
	Set(6) {1, 2, 3, 4, 5, …}
	size: (...)
	__proto__: Set
	[[Entries]]: Array(6)
	0: 1
	1: 2
	2: 3
	3: 4
	4: 5
	5: 6
	length: 6
*/

console.log(arr)
/*
	(6) [1, 2, 3, 4, 5, 6]
	0: 1
	1: 2
	2: 3
	3: 4
	4: 5
	5: 6
	length: 6
	__proto__: Array(0)
*/
```

从以上输出结果，可以看出
Set集合更倾向于对象形式，拥有自己的属性，方法来丰富性的操作数组元素。
而数组更倾向于轻便化的存储数据元素。

##### Set集合与数组的转换

通过使用 展开运算符（…）或 Array.from() 函数即可将带有数组的Set集合转换为普通的 Array数组对象。
展开运算符（…）

```javascript
{
	const arr = [1,2,3,4,5,6]
	const list = new Set(arr)
				
	console.log([...list])
	// (6) [1, 2, 3, 4, 5, 6]
}

```

Array.from()

```javascript
{
	let data = [1,2,3,4,5,6]
	let list = new Set(data)
				
	let arr = Array.from(list)
	console.log(arr)
	// [1, 2, 3, 4, 5, 6]
}
```

#### weakSet集合

WeakSet集合 相当于是Set集合的缩小版。内部结构也是数组结构。但是其只能存储**对象形式**的元素。

特性：

- **WeakSet集合只能存储对象【{..}】形式的元素，不能存储类似于string，boolean，number等基本数据类型的值。**
- **WeakSet集合在存储元素的时候，不会检测存入元素的引用情况，因此也不会与 垃圾回收器 关联。**
  - 很多对象在存储元素的时候，内部都会进行检测该元素是否为null【为null 都会被垃圾回收器回收】，如果检测存入元素的值为 null，那么对象很可能不会存入此元素。但是 weakSet是个例外，weakSet集合在存入元素的时候，内部并不会检测存入元素是否为 null，是否即将被垃圾回收器回收，它只管存入元素。

与Set集合的区别：

- **WeakSet集合 没有size属性，无法返回WeakSet集合的长度值**
- **WeakSet集合没有 clear() 函数，无法一次性清空内容**
- **WeakSet集合不能遍历**
- **WeakSet 集合不能通过传参的形式初始化数组，只能通过add() 函数来添加元素**
- 除此之外，Set集合有的，WeakSet集合也有



##### 基本格式

```javascript
{
	let weaklist = new WeakSet()
	let obj = {
		name : 'huang',
		age : 12
	}
	weaklist.add(obj)
	console.log(weaklist)
	//  WeakSet {{…}} value: {name: "huang", age: 12}
}
```



### Map集合

#### 概念

Map集合是ES6新引入的一种数据结构，用于存储数据的容器。
	JavaScript的新对象，本质上是键值对的集合【Hash结构】，但是传统上只能使用字符串当做键。这给它的使用带来了很大的限制。
	为了解决这个问题，ES6提供了 Map数据结构。它类似于对象，也是键值对的集合，但是‘键’的范围不限于字符串，各种类型的值（包括对象）都可以当做键。也就是说，Object结构提供了“字符串-值”的对应，Map结构提供了“值-值”的对应，是一种更完善的Hash结构实现。

如果需要使用 键值对形式的数据结构，Map 比 Object更适合。

特性：

- **Map集合内部是hash 哈希数据结构**
- **以二维数组的格式存储元素，该二维数组的成员是一个个存储键值对的子数组，例如：['a',123]**
- **map集合存入的 key 传统上只能存储字符串类型，但是实际上可以存储任何类型**

- **具有极快的查找速度**



##### 基本格式

Map 集合对象的定义方式主要有两种：

1、new Map() ; 

无参方式定义的Map 集合内部是一个空容器，可以后期为其添加元素

```javascript
let maps = new Map()
```

2、new Map([ [key,value] ... ]);

传参方式将可迭代的键值对对象作为参数传入Map集合当中。
传入的参数以二维数组的形式传入，其中的每个数组子元素以 key : value 键值对的形式定义Map集合的值。

格式：**new Map([ [key,value] ... ])**
Map集合内部以 【=>】 表示 【:】 以此表示 key value 之间的关系。

```javascript
let map = new Map([['a',123],['b',456]])

console.log(map)
/*
	0: {"a" => 123}
	1: {"b" => 456}
*/

```


##### 原理

​	之所以以二维数组的形式传入给Map集合构成最终的键值对形式的数据，是因为Map集合内部其实是将传入的二位数组分别拆分为若干个子数组，将子数组中的key value两个元素数据，使用键值绑定的方式绑定到指定对象中作为属性存在，并最终以字面量对象的形式返回最终的 map 键值对数据。
自定义Map集合，部分实现过程如下：

```javascript
function MyMap(){
	this.maps = new Array()
	this.put = function (arr){
						
		for(let i = 0;i<arr.length;i++){
							
			for(let j = 0;j <1;j++){
				let obj = {}
				obj[arr[i][0]] = arr[i][1]
				this.maps.push(obj)
				console.log(this.maps)
				/*
				 0: {a: 123}
				 1: {b: 456}
				 **/
			}
							
		}
						
	}
					
}
				
let arr = new MyMap()
				
let list = [['a',123],['b',456]]
arr.put(list)

```

由此可以看出，**其实Map集合返回的最终结果，其数据结构还是数组，只不过数组中存储的是键值对形式的字面量对象**。如图：
![](js-media/Map集合.png)

#### 常用属性/方法

Map集合常用的属性以及方法与Set大部分相同。如下：

##### size属性

作用：返回当前Map集合的长度值。

```javascript
{
	let maps = new Map([['a',123],['b',456]])
	console.log(maps.size) //2
}

```

##### set(key,value)

作用：以 key : value 的键值对形式为当前Map集合添加元素。

```javascript
{
	let maps = new Map([['a',123],['b',456]])
	console.log(maps)	//Map(2) {"a" => 123, "b" => 456}
	maps.set('c',789)
	maps.set('d',010)
	console.log(maps)	//Map(4) {"a" => 123, "b" => 456, "c" => 789, "d" => 8}
}

```

由于 set() 方法返回的是Map集合自身，所以可以使用链式写法：

```javascript
{
	let maps = new Map()
	maps.set('a',123).set(2,234).set(NaN,456).set({name:123},567).set(['a','b'],678).set(true,789).set(undefined,8910)
	console.log(maps)		//Map(6) {"a" => 123, 2 => 234, NaN => 456, {…} => 567, Array(2) => 678, …}
}

```

注意：

- **如果对同一个键多次赋值，后面的值将覆盖前面的值。**
- **如果读取一个未知的键，则返回undefined。**
- **只有对同一个对象的引用，Map 结构才将其视为同一个键。这一点要非常小心。**

##### get(key)

作用：根据指定 key 键查找并返回当前Map 集合中的指定元素。如果找不到key，返回undefined

```javascript
{
	let maps = new Map([[1,123],[2,234],[3,345],[4,456]])
	console.log(maps.get(1))		//value :123
}

```

##### has(key)

作用：判断Map集合中是否存在指定 key 值，有返回true， 没有则返回false。

```javascript
{
	let maps = new Map([[1,123],[2,234],[3,345],[4,456]])
	console.log(maps.has(2))		// 查找是否有2的key 值，返回 true
}
```

##### delete(key)

租用：根据 key 删除Map集合中对应的键值对元素。

```javascript
{
	let maps = new Map([[1,123],[2,234],[3,345],[4,456]])
	console.log(maps)		// Map(4) {1 => 123, 2 => 234, 3 => 345, 4 => 456}
	maps.delete(1)
	console.log(maps)		// 删除指定元素，Map(3) {2 => 234, 3 => 345, 4 => 456}
}	

```

##### clear()

作用：清空当前Map集合。

```javascript
{
	let maps = new Map([[1,123],[2,234],[3,345],[4,456]])
	maps.clear()
	console.log(maps)		//清空Map集合 Map(0) {}
}

```

#### 深入Map集合取值

先看代码：

```javascript
{
	const map = new Map()
	map.set(['a'],123)
	console.log(map.get(['a'])) //undefined
}

```

​	从以上代码可以看到，map 集合预先以 ['a']设定为 key  存储在map集合当中了，但是 get(['a']) 并没有取到对应的value值。其实代码的 set() 、get() 方法表面上看着是同一个值，其实内部它们是两个值，在JS语法中，即使不写let ,var 等关键字也是可以创建对象的，所以两个['a'] 之间其实是两个数组对象，在内存中的引用地址是不一样的，故而在Map集合内部为两个 key 值。
由上可知，Map的键实际上是跟内存地址绑定的，只要内存地址不一样，就视为两个键。这就解决了同名属性碰撞【clash】问题，我们在扩展别人的库的时候，如果使用对象作为键名，就不用担心自己的属性与原作者的属性同名。
​	如果Map集合的键是基本数据类型，则只要两个值之间严格相等【===】，就视为同一个键，例如 0 和 -0 值一样，类型一样而视为同一个键。另外 null和undefined 是两个不同键，虽然NaN不严格相等于自身，但Map集合也将它视为一个键。

#### 遍历方法

Map 集合对象原生自带三个遍历器生成函数和一个遍历方法。如下：

- **keys() : 返回键名的遍历器**
- **values() : 返回键值的遍历器**
- **entries() : 返回键值对的遍历器**
- **forEach() : 返回Map的所有成员**

另外： **Map 结构的默认iterator 迭代器接口（Symbol.iterator属性），就是 entries() 方法。**

注意：Map 的遍历顺序就是插入顺序。

示例：

```javascript
{
	let list = [['a',123],[2,234],[NaN,456],[{name:123},567],[['a','b'],678],[true,789],[undefined,8910]]
	let maps = new Map(list)
	
	//遍历
	for(let key of maps.keys()){ //获取 key值
		console.log(key)
		/*
		 a  2   NaN   {name: 123}   (2) ["a", "b"]   true   undefined
		 * */
	}
	
	for(let value of maps.values()){	// 获取value 值
		console.log(value)
		/**
		 *123  234 345 456 567 567 789 8910 
		 */
	}
	
	for(let [key,value] of maps.entries()){ //获取键和值
		console.log(key,value)
		/*
		 * a 123  2 234   NaN 456   {name: 123} 567   (2) ["a", "b"] 678   true 789   undefined 8910
		 */
	}
	
	maps.forEach((item)=> { //获取value 值
		console.log(item)
		/**
		 *123  234 345 456 567 567 789 8910 
		 */
	})
}

```

#### WeakMap 集合

WeakMap 相当于是Map集合的缩小版。内部结构也是Map结构。但是其只能存储对象形式的元素。

特性：

- **WeakMap集合只能存储对象【{..}】形式的元素，不能存储类似于string，boolean，number等基本数据类型的值。**
- **WeakMap集合在存储元素的时候，不会检测存入元素的引用情况，因此也不会与 垃圾回收器 关联。**
  - 很多对象在存储元素的时候，内部都会进行检测该元素是否为null【为null 都会被垃圾回收器回收】，如果检测存入元素的值为 null，那么对象很可能不会存入此元素。但是 weakSet是个例外，weakSet集合在存入元素的时候，内部并不会检测存入元素是否为 null，是否即将被垃圾回收器回收，它只管存入元素。

与Map集合的区别：

- **WeakMap集合 没有size属性，无法返回WeakMap集合的长度值**
- **WeakMap集合 没有clear() 函数，无法一次性清空内容**
- **WeakMap集合 不能遍历**
- **WeakMap集合 不能通过传参的形式初始化数组，只能通过add() 函数来添加元素**
- 除此之外，Set集合有的，WeakMap集合也有



##### 基本格式

```javascript
{
	let obj  = {
		name:123,
		age : 123
	}
	let weakmap = new WeakMap()
	weakmap.set(obj,123)
	console.log(weakmap) //WeakMap {{…} => 123}
}
```

### Iterator 迭代接口

Iterator 是一种专门用于迭代数据结构的接口。它可以用于迭代遍历任何数据结构的成员。

内部类似于单线链表数据结构。

其中 for .. of 循环之所以能够实现不同的数据结构，也能统一遍历出成员，就是因为 for .. of 循环内部是以 Iterator 接口为底层实现的迭代过程。

 其实在ES6中，原生内置了具有`[Symbol.iterator]`属性数据类型有：数组、某些类似数组的对象（如`arguments`、`NodeList`）、`Set`和`Map`。它们都可以直接通过调用属性的方式调用[Symbol.iterator] 接口来迭代数组中的元素。如：

![](js-media/QQ截图20190801220042.png)

[Symbol.iterator] 接口其实是一个函数【values()】，执行此函数后会返回一个 迭代器对象，可以使用迭代器对象对数组进行迭代操作。

同时，ES6也为 itrerator 接口提供了 arr.next() API。

##### arr.next()

一般配合 while 循环来使用。

作用：返回迭代到的每一个元素，并在即将迭代下一个元素时，判断该数组是否还有下一个元素，以 done 属性表示，false 代表还有元素，true代表已经没有元素，可以停止迭代。由 Iterator 接口调用。

```javascript
{
	let arr = [1,2,3,4,5,6,7,8,9]
	let it = arr[Symbol.iterator](); //返回迭代器 对象
				
	while(it.next().value !=undefined){ //判断是否还有下一个元素
		console.log(it.next())		//输出下一个元素
	}
}
```

如图：![](js-media/迭代.png)

注意：由于Map集合的结构过于复杂且查找元素的方式不确定，所以 Map集合并没有内置 [Symbol.iterator] 接口

但是可以自己根据 Map结构 实现Iterator 接口的功能。

##### 自定义重写 Iterator 接口

```javascript
{
	let obj = {
		// 数组数据
		start: [1,2,3],
		end: [4,5,6],
		//定义 iterator 接口函数
		[Symbol.iterator](){ 
			/* 必须与 原始的 [Symbol.iterator] 同名。因为 for .. of 循环就是通过调用 数组本身自带的[Symbol.iterator] 接口以及此接口以及 next() 函数从而达到遍历数组的。这相当于是重写 该数组的[Symbol.iterator] 接口函数*/
						
			let index = 0	//初始化index，从索引 0 开始遍历数组
			let arr  = this.start.concat(this.end)	
            // 将start 与end 两个数组合并成一个数组 [1,2,3,4,5,6]
            
			let len = arr.length // 存储数组长度，用于迭代时判断是否还有函数。
			return {
				// 将next() 函数对外暴露，用于 for .. of 循环自主调用。
				next(){
					if(index < len){ //如果 当前索引 小于数组长度代表还有下一个元素。
						return  {
							value : arr[index++],
							done: false  //代表还有下一个元素的标识。
						}
					}else {
						return {
							value: arr[index++],
							done: true	//代表已经没有下一个元素的标识
						}
					}
				}
			}
		}
	}
				
	// 测试
	for(let item of obj ){
		//在迭代的同时，调用数组本身的[Symbol.iterator]() 函数以及next() 函数遍历元素本身。
		console.log(item) // 1 2 3 4 5 6
	}
}
```

### 四大数据结构对比

#### Map-Array 结构对比

Map 和 Array都是ES中存在的两种不同的数据结构，它们都是用于存取操作数据的容器对象。为了方便分析出哪种数据结构在哪种场景下比较适用，先对两者进行横向与纵向对比两个方面对比出两者之间的区别等。

##### 横向对比

横向对比指的是通过增，删，改，查四个方面操作元素，从中看出Map和Array两种数据结构的开发代码成本以及速度性能。

###### 增

```javascript
{
//增
let map = new Map()
let arr = new Array()
				
map.set('a',123)	//插入元素，如果 key 同名则进行覆盖
arr.push({'a':123}) // 后面插入元素	
arr.unshift({'b':456}) //前面插入元素
				
console.log(map)	// Map(1) {"a" => 123}
console.log(arr)	
/*
 (2) [{…}, {…}]
 0: {b: 456}
 1: {a: 123}
 * */

}
```

Map：对于元素的增加操作方法单一。

Array：对于元素的增加操作方法丰富，可以选择性的对数组中的元素进行顺序插入操作等。

###### 查

```javascript
let map = new Map()
let arr = new Array()
				
map.set('a',123)	//插入元素，如果 key 同名则进行覆盖
arr.push({'a':123}) // 后面插入元素	
arr.unshift({'b':456}) //前面插入元素

console.info(map.has('a'))	//如果查到元素，返回true
console.info(arr.find(item => item.a)) //如果查到元素，返回查找到的元素对象
```

Map：查找速度快，只需要根据 key 值找到其对应的 value 值即可进行判断。

Array：由于数组结构 是按照索引来进行查找元素，所以查找速度较于Map结构较慢，但实用性较强。

###### 改

```javascript
//改
let map = new Map()
let arr = new Array()
				
map.set('a',123)	//插入元素，如果 key 同名则进行覆盖
arr.push({'a':123}) // 后面插入元素	
arr.unshift({'b':456}) //前面插入元素

map.set('a',456)	// 设定同名键，将同名键的值进行覆盖
arr.forEach((item) => item.a? item.a=2 :'')	//如果 找到 a 元素则将其属性值改为2，否则返回''

console.info(map)		// Map(1) {"a" => 456}
console.info(arr)		
/*
* (2) [{…}, {…}]
* 0: {b: 456}
* 1: {a: 2}
*/
```

Map：操作代码成本低，修改元素的机制简单，只需要找到同名键，对其进行覆盖赋值。

Array：操作代码成本较高，需要将数组进行一次遍历，在遍历的过程中进行判断，判断正确才能修改指定元素的值。

###### 删

```javascript
//删
let map = new Map()
let arr = new Array()
				
map.set('a',123)	//插入元素，如果 key 同名则进行覆盖
arr.push({'a':123}) // 后面插入元素	
arr.unshift({'b':456}) //前面插入元素

map.delete('a')				//找到指定 key 键对应的键值对数据，将其删除，
let index = arr.findIndex(item => item.a)
arr.splice(index,1)
// 先使用findindex()方法查找整个数组中是否有 a 元素，有 则返回 a 元素的索引，然后根据要删除的元素的索引使用splice() 方法将其删除。
console.info(map)	// Map(0) {}
console.info(arr)	// [{b: 456}]
```

Map：删除元素速度快，代码成本低，只需要找到指定key键的元素将其删除即可，一行搞定。

Array：删除元素速度慢，代码成本高，Array首先得查找整个数组挨个遍历判断，如果符合条件则返回元素的索引，再根据索引使用 splice() 方法将元素删除，多行代码。

##### 对比结论

执行速度：Map快，Array慢。

开发代码成本：Map 简洁，Array 复杂。

#### Set-Array 结构对比

Set集合是数组结构的另一种版本，为了区分Set集合结构与数组结构之间的性能，使用场景以及多方面差别，先对两者进行横向与纵向对比两个方面对比出两者之间的区别等。

##### 横向对比

横向对比指的是通过增，删，改，查四个方面操作元素，从中看出Set和Array两种数据结构的开发代码成本以及速度性能。

###### 增

```javascript
{
    let set = new Set()
	let arr = new Array()
	//增
	set.add({'a':1}).add({'b':2})			
	arr.push({'a':1})	
	arr.push({'b':2})	
	console.log(set)	
	/*
	 * [[Entries]]: Array(2)
		0: Object
		1: Object
	 */
	console.log(arr)	
	/*
	* (2) [{…}, {…}]
		0: {a: 1}
		1: {b: 2}
	 */
}
```

Set：操作速度55开，但是Set集合可以使用链式写法来节省开发代码成本。

Array：操作速度55开，但是代码成本较Set高。

###### 查

```javascript
//查
let set = new Set()
let arr = new Array()

let va = {'a':1}
set.add(va).add({'b':2})			
arr.push({'a':1})	
arr.push({'b':2})

console.log(set.has(va)) //true
console.log(arr.find(item => item.a))	// {a: 1}
```

Set：查找速度55开，开发代码成本较低

Array：查找速度55开，开发代码成本较高，但实用性也较高。

###### 改

```javascript
let set = new Set()
let arr = new Array()

let va = {'a':1}
set.add(va).add({'b':2})			
arr.push({'a':1})	
arr.push({'b':2})

set.forEach(item=> item.a? item.a = 666 : '')
arr.forEach(item => item.a? item.a = 888 : '')

console.log(set)
// value: {a: 666} value: {b : 2}
console.log(arr)
//  0: {a: 888}	1: {b: 2}
```

Set : 执行速度55开，开发代码成本55开

Array：执行速度55开，开发代码成本 55开

###### 删

```javascript
//删
let set = new Set()
let arr = new Array()

let va = {'a':1}
set.add(va).add({'b':2})			
arr.push({'a':1})	
arr.push({'b':2})

set.forEach(item => item.a? set.delete(item): '')	//删除第一个元素
let index = arr.findIndex(item => item.a)
arr.splice(index,1) //删除第一个元素

console.log(set)
/*value: {b: 2}*/
console.log(arr)
/*{b: 2}*/
```

Set：删除速度55开，如果Set是存储的元素是存储在变量当中，通过引用变量名来存储元素，

​		而不是直接将元素值的表现形式【例如：{name:123}】存储进去，开发代码成本会低很多，

​		反之，开发代码成本55开。

Array：删除速度55开，开发代码成本55开。

##### 对比结论

Set：执行速度 55开，开发代码成本**选择性**【看存储的变量是否是引用的变量名来存储元素】低。

Array：执行速度 55开，开发代码成本高。

#### Map-Set-Object对比

##### 横向对比

###### 增

```javascript
let map = new Map()
let list = new Set()
let obj = {}
				
let item = {name:'huang'}
				
//增
map.set('name','huang')
list.add(item)
obj['name'] = 'huang'

console.log(map,list,obj)
//Map(1) {"name" => "huang"} Set(1) {{…}} {name: "huang"}
```

Map: 开发代码 成本55开，语义化较强。

Set: 开发代码 成本55开，语义化较强。

Object: 开发代码 成本55开，语义化较弱。

###### 查

```javascript
let map = new Map()
let list = new Set()
let obj = {}
				
let item = {name:'huang'}

// 查
console.log({
	maps: map.has("name"),
	set: list.has(item),
	objs: 'name' in obj
})
//{maps: true, set: true, objs: true}
```

Map: 开发代码 成本55开，语义化较强。

Set: 开发代码 成本55开，语义化较强。

Object: 开发代码 成本55开，语义化较弱。

###### 改

```javascript
let map = new Map()
let list = new Set()
let obj = {}
				
let item = {name:'huang'}

//改
map.set('name','huangkaijun')
item.name = 'huangkaijun'
obj['name'] = 'huangkaijun'
console.log(map,list,obj)
// Map(1) {"name" => "huangkaijun"} Set(1) {{…}} {name: "huangkaijun"}
```

Map: 开发代码 成本55开，语义化较强。

Set: 开发代码 成本55开，语义化较强。

Object: 开发代码 成本55开，语义化较弱。



###### 删

```javascript
let map = new Map()
let list = new Set()
let obj = {}
				
let item = {name:'huang'}

//删
map.delete('name')
list.delete(item)
delete obj.name
console.log(map,list,obj)
// Map(0) {} Set(0) {} {}
```

Map: 开发代码 成本55开，语义化较强。

Set: 开发代码 成本55开，语义化较强。

Object: 开发代码 成本55开，语义化较弱。

从而以上代码可以发现，Set集合对于元素的操作成本取决于 存储元素的方式，如果引用变量来存储元素，那么直接对引用的变量的值进行操作即可实现Set集合中对应的元素的 值 更新。

##### 对比结论

从增删改查，四个方面的代码编写可以看出，虽然Object与Map，Set两种数据结构的成本差不多，但是Object由于简写形式的语义化较差，可读性不是很好。

#### 小结论

在程序开发中：

- **优先使用 Map结构  存储数据，尤其是复杂性的数据结构。**

- **如果在存储数据的过程中要对数据保持唯一性，则选择Set 集合。**

逐渐放弃传统的Object 以及 Array数组。



### Proxy 代理对象

​	代理：顾名思义，就是代替某个对象与调用者进行交互处理。

​	作用：能保护程序中存储了原始数据的对象不直接对外暴露，这样用户就无法直接对原始数据进行操作，从而 提高数据的安全性。

​	在某些情况下，程序并不想直接对外暴露存储了原始数据的对象，否则用户就能直接对原始数据进行操作，那么对于整个程序而言为了保护数据隐私性，这样的操作是不可行的。

​	于是ES6提供了 Proxy 代理对象，让代理对象先拦截用户的操作，按照业务代理对象设定一些条件，只有当用户满足了条件，才能让用户进一步的通过代理对象【代替原始数据对象】对原始数据进行间接性操作，从而达到保护数据隐私性的功能。

​	过程：代理对象通过封装原始数据对象，且在代理对象中添加一些条件，可以有效保护一定的原始数据，最后将代理对象对外暴露抛出给用户使用，以拦截【代理】外部对内部原始数据对象的某些操作。这样，用户想要操作原始数据对象，其实操作的是代理对象，然后由代理对象来内部操作原始数据对象。而经过这一层封装之后，用户想要对原始数据进行操作必须经过代理这一层，通过代理所设定的条件，才能在代理的辅助下进行操作原始数据对象， 否则外部用户根本访问不到内部的原始数据对象。由此可见，Proxy 对象起到了一个**中间层** 的作用，它的作用主要就是用于保护存储了原始数据的对象，提高数据安全性，加强了业务逻辑，并面向用户进行更丰富，方便的数据操作。

​	**简而言之：代理对象包装了原始数据对象，并设定条件，对外暴露代理对象，让用户必须经过代理对象才能间接性的操作原始数据。**

运行机制如图：

![](js-media/Proxy 代理过程.png)

#### 基本格式

Proxy 对象的创建方式，通过new Proxy() 格式来完成。

##### **new  Proxy(obj , conditions);**

- obj : 要映射代理的的原始数据对象

- conditions：传入一个空对象，这个对象是传入的原始数据对象的**映射**对象。
  - 映射对象中中定义的是对原始数据对象的重载方法，在方法内部通过原始数据对象对原始数据进行操作、并将映射对象赋值给 引用变量，自此引用变量就是代理对象，通过对外暴露此引用变量给用户使用，实现代理功能。

```javascript
{
    //个人信息资料 数据
	let data = {
		id : '001',
		name : '黄开军',
		age: 15,
		school: "湖南软件职业学院",
		sex : '男'
	}
    let agent = new Proxy(data,{...})
}
```

##### 实现过程

new  Proxy() 提供了两个参数：

​	第一个参数是原始数据对象，用于被第二个参数映射属性结构的。

​	第二个参数是新创建的映射对象，其中Proxy() 内部会将传入的原始数据对象的属性结构与属性值的引用地址映射给第二个参数新键的映射对象，自此映射对象与原始数据对象两者同时拥有相同的属性结构与属性值的引用地址，属性结构映射完成后，在映射对象中，重载对数据操作的方法，最后将此映射对象赋值给声明的变量，此变量就相当于是映射对象。这样由于映射对象也引用了原始数据对象的属性值地址，所以当外部使用引用变量【映射对象】进行操作时，也是能够通过映射对象映射的属性值引用地址来实时更新内存中的属性数据。

原理如图：

![](js-media/代理映射对象简析.png)



#### 支持拦截的方法

Proxy 代理对象通过以下方法都是用户能会对对象发生操作的行为，进行分别拦截，以下方法都可以定义在Proxy 的映射对象中，作为重载拦截用户的相关操作。【注：必须同名。】，可以看出，这些方法都是Object 或者其他对象自带的方法，而在Porxy 的映射对象中通过重载的方式，改变原始数据对象的相关操作细节 。

- **get(target, propKey, receiver)**：拦截对象属性的读取，比如`proxy.foo`和`proxy['foo']`。
- **set(target, propKey, value, receiver)**：拦截对象属性的设置，比如`proxy.foo = v`或`proxy['foo'] = v`，返回一个布尔值。
- **has(target, propKey)**：拦截`propKey in proxy`的操作，返回一个布尔值。
- **deleteProperty(target, propKey)**：拦截`delete proxy[propKey]`的操作，返回一个布尔值。
- **ownKeys(target)**：拦截`Object.getOwnPropertyNames(proxy)`、`Object.getOwnPropertySymbols(proxy)`、`Object.keys(proxy)`、`for...in`循环，返回一个数组。该方法返回目标对象所有自身的属性的属性名，而`Object.keys()`的返回结果仅包括目标对象自身的可遍历属性。
- **getOwnPropertyDescriptor(target, propKey)**：拦截`Object.getOwnPropertyDescriptor(proxy, propKey)`，返回属性的描述对象。
- **defineProperty(target, propKey, propDesc)**：拦截`Object.defineProperty(proxy, propKey, propDesc）`、`Object.defineProperties(proxy, propDescs)`，返回一个布尔值。
- **preventExtensions(target)**：拦截`Object.preventExtensions(proxy)`，返回一个布尔值。
- **getPrototypeOf(target)**：拦截`Object.getPrototypeOf(proxy)`，返回一个对象。
- **isExtensible(target)**：拦截`Object.isExtensible(proxy)`，返回一个布尔值。
- **setPrototypeOf(target, proto)**：拦截`Object.setPrototypeOf(proxy, proto)`，返回一个布尔值。如果目标对象是函数，那么还有两种额外操作可以拦截。
- **apply(target, object, args)**：拦截 Proxy 实例作为函数调用的操作，比如`proxy(...args)`、`proxy.call(object, ...args)`、`proxy.apply(...)`。
- **construct(target, args)**：拦截 Proxy 实例作为构造函数调用的操作，比如`new proxy(...args)`。

#### 业务过程

用户想要操作数据的方式无非**增，删，改，查**四个操作或更多，那么可以针对这四个操作，设定相应的条件并内部代替原始数据对象对进行业务操作。

```javascript
{
	//个人信息资料 数据
	let data = {
		id : '001',
		name : '黄开军',
		age: 15,
		school: "湖南软件职业学院",
		sex : '男'
	}
				
	//Proxy代理对象实现对原始数据对象的代理过程
	let agent = new Proxy(data,{
		// data: 映射data 原始数据对象副本，由Proxy 代理对象通过此映射的原始数据对象来操作原始数据。
					
		// 拦截【代理】用户对原始数据的设置
		set(target,key,value){
						
			//如果要设置的是 name 属性的 value 值，则返回设置后的结果，其他属性不可设置 value 值
			if(key === 'name'){
				return target[key] = value
			}else  {
				return target[key]
			}
		},
		// 拦截【代理】用户对原始数据的提取
		get(target,key){
			return target[key]
		},
		// 拦截【代理】用户对原始数据的查询
		has(target,key){
			//如果要查询单数据是 name 属性数据，可返回name 属性，其他属性不可查询
			if(key === 'name'){
				return target[key]
			}else  {
				return false
			}
		},
		// 拦截【代理】用户对原始数据的删除
		delete (target,key){
			// 如果要删除的是 age 属性数据，则直接删除，其他属性不可删除。
			if(key.indexOf('age')> -1){
				delete target[key]
				return  true
			}else {
				return  target[key];
			}
		},
        // 拦截【代理】用户对原始数据的遍历。
        //例如：Object.keys()\Object.getOwnPropertySymbols以及Object.getOwnPropertynames等
		ownKeys(target){
            return Object.keys(target).filter(item => item!='name')
            // 过滤name 属性，不返回 name属性，从而保护 name 属性
        }			
	})
				
	//使用者【用户】
				
	console.log(agent.name)	
    //返回 '黄开军' , 相当于是 data.name，由Proxy代理对象来代替原始数据对象 data 来操作原始数据
				
	agent.age  = 19
	agent.id = '002'
	console.log(agent) 
    //  Proxy {id: "001", name: "黄开军", age: 15...} 修改失败
				
	agent.name = '黄开军哈哈'
	console.log(agent)	
    // Proxy {id: "001", name: "黄开军哈哈", ...} 修改成功
				
	console.log('name' in agent)	//  true
				
	delete agent.school
	console.log(agent)	
    // Proxy {id: "001", name: "黄开军哈哈", age: 15, sex: "男"} 删除成功
				
    console.log(Object.keys(agent)) // ["id", "age", "sex"]
/*
	其实Proxy 对象中传入的第二个参数对象,是原始数据对象的映射对象,其中封装的是重载了原始数据对象的增删改查相关操作方法,当在外部代理对象直接使用关键字或者运算符对原始数据想要进行操作时,内部调用的是映射对象重载后的相关操作方法.例如:以上代码重载了data 原始数据对象的增删改查四个方法,JS引擎会将映射后的 原始数据对象【也就是Proxy()的第二个参数】赋值给引用Proxy 对象的 变量.从而实现代理对象代替原始数据对象操作原始数据的过程。
* */
				
}
```



### Reflect 反射对象

#### 概念

ES6中引入的一个新对象，它是为了更好的**操作对象**所提供的新API。

ES6将很多Object的方法移植到了Reflect 对象当中，而在 Reflect 对象内部从Object对象移植过来的方法，有些方法都进行了一些更改，而在为了确保前后端兼容性，某些方法会同时存在于Object 对象和 Reflect 对象当中。

Reflect 不是函数对象，所以不可构造【不可以使用 new 运算符】，也不能将 Reflect对象当做是函数来调用【Reflect()】。

它是由ES6的新语法 `class` 类构建的，并没有对外提供构造函数，Reflect 类的成员全部都是**静态**的。它的静态方法基本上都是用于操作对象的。

Reflect 对实现了 Object 对象的大部分特性，可以用来解析某个对象内部结构并对其进行读写操作，但是这和Object对象有很多相似的地方。

​	而为什么要把Object的方法移植到 Reflect 对象身上，是因为为了更好的将 JavaScript 语言中的概念分类，例如说，专门让 Object对象定义 对象的组成，专门让Reflect 对象定义对象的操作以及解析对象内部结构等等，目的就是为了让对象的功能明确分类，提高对象属性的可扩展性与维护性。以前的javaScript 语言很多情况下都将大多数功能堆积到一个对象身上，不好维护，也不好实现模块分离。

#### 改变语法

Reflect对象的出现，也让很多老式的语法格式以及实现过程发生了改变了。如：

##### 1、将老式方法报错的情况改为返回false：

老式写法：

```javascript
try {
    Object.defineProperty(target,property,attributes)
    //success
}catch (e){
    // failure
}
```

新式写法：

```javascript
if(Reflect.definneProperty(target,property,attributes)){
    // success
}else {
    // failure
}
```

增加可交互性。



##### 2、让 Object 对象的某个语法变为函数行为：

判断对象是否存在某个属性：

老式写法

``` javascript
'name' in obj; //true
```

新式写法

```javascript
Reflect.has(obj,'name')	//true
```

加强了语义化。

#### 静态API

Reflect的很多API方法都与 Proxy 相同，绝大部分都是从Object对象移植过来的，如下：

##### get(target,key,receiver)

作用：根据给定 target 目标对象以及key 键获取对应的 value 值。

```javascript
{
	let obj = {
		name : 'huang'
	}
				
	console.log(Reflect.get(obj,'name'))	
    //返回：huang，获取 obj 对象中的 name 属性对应的 value值
}
```



##### set(target,key,value,receiver)

作用：为 target 目标对象，根据给定的 key 和 value 参数，添加一个新的属性。添加成功返回true，失败返回false。

```javascript
{
	let obj= {
		name : 'huang'
	}
				
	Reflect.set(obj,'age',123)
	console.log(obj)	//{name: "huang", age: 123}
}
```



##### has(target,key)

作用：判断 target 目标对象是否存在 key 键，有返回true，没有则返回false。

```javascript
{
	let obj= {
		name : 'huang'
	}

	console.log(Reflect.has(obj,'name'))		//true
}
```



##### ownKeys(target)

作用：返回 包含 target 目标对象的所有成员【继承的属性不算】的数组

```javascript
{
	let handle = new Array([1,2,3,4])
				
	console.log(Reflect.ownKeys(handle))
	// (2) ["0", "length"]
}
```



##### defineProperty(target,oldattr,newattr)

作用：修改 target 目标实例对象的 oldattr 属性的值为 newattr。

```javascript
{
	let name = 'huangkaijun'
	let obj = {
		name : 'hangdle'
	}
	console.log(obj)	// {name: "hangdle"}
				
	Reflect.defineProperty(obj,'name',{value: 'names'})
				
	console.log(obj) //{name: "names"}
}
```



##### deleteProperty(target,key)

作用：删除target 目标对象的指定 key 对应的属性。

```javascript
{
	let obj = {
		naem: 'huang',
		'first-name' : 'kaiakiakai'
	}
				
	Reflect.deleteProperty(obj,'first-name')
	console.log(obj)	//{naem: "huang"}
}
```

老式写法：

```javascript
delete obj.name;
```



##### coustructor(target,arguments,newTarget)

作用：根据 target 构造函数，实例化一个对应的实例对象并返回。【相当于 new target()】

```javascript
{
	function Person(name){
		this.name = name
	}
				
	let person = Reflect.constructor(Person,['name'])
	console.log(person)
	/*
		ƒ Person(name){
		this.name = name
	}
	*/
}
```

new  的写法

```javascript
let person = new Person()
```



##### getPrototypeOf(target)

作用：获取 target 实例对象的原型。对应Object.getPrototypeOf(target)

```javascript
{
	function Person(name){
		this.name = name
	}
				
	let person = Reflect.constructor(Person,['name'])
				
	console.log(Reflect.getPrototypeOf(person))
	// ƒ () { [native code] } 【function 原型】
}
```



##### setPrototypeOf(target,newProto)

作用：为 target 目标实例对象设置一个新的 newProto 原型。

对应Object.setPrototypeOf(target, newProto)方法

```javascript
{
	let time = new String()
	Reflect.setPrototypeOf({},null)
	console.log(time.__proto__.__proto__.constructor)
	// 按照原型链向上查找，__proto_ 显式原型 查找 prototype 隐式原型，最终通过 constructor 输出该原型 的构造函数类_
	// ƒ Object() { [native code] } 
}
```



##### apply(func, thisAge,target )

作用：绑定继承指定对象 thisAge 的特定方法 func 到 target 目标对象身上。

等同于`Function.prototype.apply.call(fun, thisArg, args)`

老写法

```javascript
{
	let array = [1,2,3,4,5,6,7]
				
	let small = Math.min.apply(Math,array)	//1
	let big = Math.max.apply(Math,array)	//7
	let type = Object.prototype.toString.call(small)	// '[object number]'
				
	console.log(small,big,type) // 该数组的最小值，该数组的最大值，该数组的 类型
				
}
```

新写法

```javascript
{
	let array = [1,2,3,4,5,6,7]
				
	let small = Reflect.apply(Math.min,Math,array)	//1
	let big = Reflect.apply(Math.max,Math,array)	//7
	let type = Reflect.apply(Object.prototype.toString,small,array) 	
    // '[object number]'
				
	console.log(small,big,type) // 该数组的最小值，该数组的最大值，该数组的 类型
}
```



##### `Reflect.isExtensible(target)` 

作用：判断 target对象 是否可扩展



##### `Reflect.preventExtensions(target)` 

作用：阻止target 对象的扩展性



##### `Reflect.getOwnPropertyDescriptor(target, prop)` 

作用： 获取target 对象的属性和prop的描述器



##### `Reflect.freeze({...} )` 

作用：冻结对象的指定属性并返回此冻结的对象。



#### 代理+反射使用场景

Proxy 代理对象与 Reflect 反射对象通常结合用来操作数据对象的更改与保护等操作。

代码示例：

代理器

```javascript
function validator(target,validator){
    // Person构造函数调用此函数的时候，返回一个代理对象
    return new Proxy(target,{
        _validator: validator, // 传入配置项【内含类型判断函数】
        
        // 重载原始数据对象的 set() 函数，让代理映射对象来拦截用户对数据更新的操作
        set(target,key,value,proxy){
            
            if(target.hasOwnProperty(key)){	// 判断传入的数据对象中是否有 key 值，如果有为true
               
                let va = this._validator[key]	
               //调用类型判断函数，判断当前传入的 key 值是否符合条件
               
               if(!!va(value)){// 如果 传入的 key 值条件为true
                   console.warn(`${key} 的值变成了 ${value}` ) 
       // ${key} 在当前作用域中查找 key 变量【包括形参】，并提取此变量的内容【类似于JSP的EL 表达式】
                   
                   return Reflect.set(target,key,value,proxy)
                   // 则正式通过 Reflect.set() 为原始数据对象更改属性值。
               }else {
                   throw Error(`不能将${key} 设置到 ${value} `)	//否则抛出错误信息
               }
                
            }else {
                throw Error(`${value} 不存在`)	// 否则抛出错误信息
            }
        }
    })
}
```

配置选项

```javascript
const personValidators = {
    // 定义类型判断函数。
    // 一个人的属性构成，name 属性必须为 string类型
    name(val){
        return typeof val === 'string'
    },
    // 一个人的属性构成，age 属性必须为 number 类型 并且 大于 18
    age(val){
        return typeof val === 'number'  && val > 18
    }
}
```

原始数据对象构造类

```javascript
// 原始数据对象构造类
class Person{
	//定义一个人的构成。有 name 名称属性， age 年龄属性
  constructor (name,age){
		this.name = name
		this.age = age
		return validator(this,personValidators)
		//this 指向当前创建的实例对象。
		 /* 在 Person 类对象构造时，调用代理器函数，返回一个代理对象，那也就是说，在Person初始化一个实例对象的时候，Person的实例对象就已经被代理器开始代理其中构造Person实例对象传入的 name 属性 与 age 属性被作为原始数据存在。*/
	}
}
```

实例对象【代理对象】操作

```javascript
const person = new Person('lilei',30)
// person：代理对象。
console.info(person)

// 代理对象更改属性数据
person.name = 'Han meimei'

console.info(person)
```

实现过程：

​	预先定义存储原始数据的原始数据对象的构造器，构造器中调用 代理器函数并将代理器生成的代理对象返回给外部，代表表面上构造了一个Person 实例对象，其实是构造了一个Person实例对象的代理对象， 代替 person  实例对象进行数据更改等相关操作。映射对象内部重载了 person 原始数据对象 关于设置原始数据属性 set() 的方法，那么当想要通过 person 设置或修改 person的原始数据就必须要经过 代理对象的拦截，并通过 类型判断函数的条件才能最终使用 Reflect 反射出 person 内部属性的 set() 函数，最终使用 Reflect.set() 函数对 person 原始数据进行设置或更改操作。

实现步骤：

​	**想要修改数据 > person  代理对象拦截 > 内部进行类型判断 >  Reflect.set() 更新数据  > 数据更新完成。**

#### 观察者模式

Proxy  代理 与Reflect 对象结合起来使用，可以实现 **JavaScript的观察者模式**。

JavaScript  观察者模式：在数据发生改变时，对应的处理函数自动执行。函数自动观察数据对象，一旦对象有变化，函数就会自动执行。

代码如下：

```javascript
    class Friend{ //配置选项
      constructor(age){
        this.age=age
      }
    }

    let friend=new Friend("chen")
    //proxy 代理
    let changeValueProxy=new Proxy(friend,{
      // set(target,property,value,receiver){
      set(target,property,value,receiver){
        if(property==="age"){
          console.log(`age从${target[property]}转变成${value}`)
        }
        // Reflect.set方法设置target对象的name属性等于value。
        //如本例是 age，则设置 friend（target） 的 age 属性（property）
        //为 value
        //如果不写这个，则 friend 的 age 值依然是 chen
        Reflect.set(target,property,value,receiver)
        //这样写也可以
        // Reflect.set(friend,"age",value,receiver)

      }
    })
    
    changeValueProxy.age="jin"
    console.log(friend)
```





### 异步编程

异步编程是不管是ES6还是 ES5之前都是ES 最重要的特性之一，正因为异步编程的实现，Script等脚本语言才能在实际应用中实现强大的功能交互与开发，而为了能够让Script 等脚本语言在项目开发中更好的实现某些强大的功能与效率，ES6为异步编程添加了许多新语法，解决方案等新特性，以 Promise ，Generator 为主。

在理解异步之前，先理解同步的概念。

#### 同步/异步 概念

##### 为什么要使用异步?

​	由于javascript是`单线程`的，只能在JS引擎的主线程上运行的，所以js代码只能一行一行的执行，不能在同一时间执行多个js代码任务，这就导致如果有一段耗时较长的计算，或者是一个ajax请求等IO操作，如果没有异步的存在，就会出现用户长时间等待，并且由于当前任务还未完成，所以这时候所有的其他操作都会无响应【同步】。

##### 同步

​		在 JavaScript 当中，事件任务的调用执行顺序都是在 **任务队列容器【先来的先加载，后来的后加载】**中定义的，在任务队列中，事件任务都是以排队的形式分布，它们会按照代码中声明的顺序进行排队，JS的设计模式是单线程的，单线程的意思就是一次只完成一个任务，如果有多个任务，那么就必须排队，一个一个的执行，而这些乖乖排队的函数任务 也叫作 **同步任务**。

​	同步：指的就是后一个任务等待前一个任务执行完毕后，再执行，执行顺序与任务的排列顺序一致。

​	所以在程序执行中，如果用户想先执行某个操作，等一会再执行另外一个操作，这时由于单线程的同步机制，用户想要预先执行的这个操作必须要等待前面一个操作完成后，才能执行，这样可能会在程序中发生**阻塞**的情况。

看案例：

##### 同步阻塞案例

同步阻塞就是在执行的过程当中，主线程会一直盯着同步任务是否已经完成，未完成让其他任务先等着，完成了就执行下一个任务，在此过程中需要消耗时间来等待任务完成。

JS中的同步阻塞示例：

```javascript
{
	//这是一个阻塞式函数，将一个文件复制到另外一个文件上。
	function copyfile(afile,bfile){
		let result = copyfile(afile,bfile)
		return  result
	}
	//调用`copyfile` 函数，将一个大文件复制到另外一个文件中，将耗时一小时。意味着这个函数的结果将在一个小时后返回。
				
				
	console.log('start copying ---')
	let a = copyfile('A.txt','b.txt')	// 这行程序将耗时一小时
	if(a){
		console.log('Finished!')	// 这行程序将在一小时后执行
	}else {
		throw new Error('Copy File Failed--')	// 这行程序将在一小时后执行
	}
	console.log('处理一下别的事情')	// 这行程序将在一小时后执行
	console.log("Hello World, 整个程序已加载完毕，请享用"); // 这行程序将在一小时后执行
				
}
//  最终报错：Maximum call stack size exceeded【超过最大调用堆栈大小】
```

​	以上案例可以看出，因为`copyfile`函数返回值的过程需要漫长的时间，所以线程也无法继续执行下去，只能等待。所以可以看出，同步执行 发生的阻塞情况极大的影响了整个程序的执行效率以及耗时，用户体验就跟个傻逼一样。这时候就需要**异步**来解决此问题。

##### 异步

​	异步：也叫 **非阻塞模式加载**，专门用来解决一些在某种特定情况下才执行的行为。指的是在主线程运行程序的时候，能够脱离当前主线程的调用，由另外一种机制来代理执行此任务，两者之间互不影响，在此期间，主线程并不会管异步任务的执行，而当异步任务执行完毕之后，会主动通知主线程异步任务执行完毕。同时，在另外一个机制执行异步任务的时候，还可以让异步任务执行 **异步微任务**。

​	打个比方，所有人都在排队买票，每个人都是一个任务，排到张三的时候，张三说现在还不能确定买哪一个车次的票，需要等到明天才能决定，所以我先在这里等着。这种同步情况肯定是不合理的，会造成阻塞。最好的办法就是让张三站在一边，先想好买什么票，再开始排队，这样就不耽搁大家时间了。像这种执行某任务，它不能马上完成或者要满足某个条件才能完成的任务，就叫做 **异步任务**。

​	异步微任务：由异步任务调用出来的 ，它基于异步任务，但是又与异步任务有着不相同的其他小任务。

​	这就好比张三在排队的时候，退出排队另想买票时间的时候，处于等待状态【在任务队列中同步等待】，突然领导跟你打电话跟你交代任务，先暂停怎么买票的想法与老板打电话【执行异步微任务】，你打完电话之后，就继续想怎么买票的事情【还处于异步任务中】，最终在第二天到了【遇到并执行异步任务】，终于买好票了【异步任务执行完毕】，张三就直接回家休息了【弹栈】，这整个过程就是异步的操作。

##### 异步非阻塞式案例

```javascript
console.log("程序时间："+new Date().getTime());
setTimeout(function () {
     console.log("暂停一秒："+new Date().getTime());
}, 1000);
console.log('这是暂停一秒之后的时间：'+new Date().getTime());
```

以上代码体现了异步非阻塞式的情况，在主线程中，定时器设定了一个异步任务并执行，在此期间，主线程并不会管定时器是否已经完成，它会接着去执行下一步的代码，当定时器的异步任务执行完毕之后会主动通知主线程异步任务执行完毕。

这就是非阻塞【**不需要程序等待任务完成，而是直接跳过需要等待的任务，执行下一个任务。】**

##### 同步、异步、阻塞与非阻塞的故事理解

`老张爱喝茶，废话不说，煮开水。
出场人物：老张，水壶两把（普通水壶，简称水壶；会响的水壶，简称响水壶）。
1 老张把水壶放到火上，立等水开。（同步阻塞）
老张觉得自己有点傻
2 老张把水壶放到火上，去客厅看电视，时不时去厨房看看水开没有。（同步非阻塞）
老张还是觉得自己有点傻，于是变高端了，买了把会响笛的那种水壶。水开之后，能大声发出嘀~~~~的噪音。
3 老张把响水壶放到火上，立等水开。（异步阻塞）
老张觉得这样傻等意义不大
4 老张把响水壶放到火上，去客厅看电视，水壶响之前不再去看它了，响了再去拿壶。（异步非阻塞）
老张觉得自己聪明了。`

`所谓同步异步，只是对于水壶而言。
普通水壶，同步；响水壶，异步。
虽然都能干活，但响水壶可以在自己完工之后，提示老张水开了。这是普通水壶所不能及的。
同步只能让调用者去轮询自己（情况2中），造成老张效率的低下。`

`所谓阻塞非阻塞，仅仅对于老张而言。
立等的老张，阻塞；看电视的老张，非阻塞。
情况1和情况3中老张就是阻塞的，媳妇喊他都不知道。虽然3中响水壶是异步的，可对于立等的老张没有太大的意义。所以一般异步是配合非阻塞使用的，这样才能发挥异步的效用。`



##### 结论

- **同步或非同步，表明着是否需要将整个流程按顺序地完成**

- **阻塞或非阻塞，意味着你调用的函数会不会立刻告诉你结果**
- **一个非阻塞式的函数，可以给编程带来很多便利，可以在长时间IO操作的同时，干很多事情，给编程带来许多灵活性，大大提高了程序效率。**



#### 实现异步

​	但是JS是单线程的，那么是如何实现同步任务跟异步任务同时执行的呢？

​	答案是 `事件轮询机制（Event Loop）`

​	其实JS运行的环境在浏览器，且浏览器内部是多线程的，那么 JS 可以借助浏览器内部为程序中的异步任务开辟一个子线程，专门用于调用当前执行栈中正在执行的主任务【函数】中的异步任务。

​	也就是说JS提供给开发者的模式是单线程模式，但是在浏览器内部的处理机制是多线程同时运行的，相当于是浏览器内部专门为异步任务开辟了一条新的队列，异步任务则在这边这个队列中执行，JS 的调用栈还是继续执行它的 Event Loop。

​	为什么 JS 不用多线程？

`这主要跟javascript的历史有关，js最开始只是为了处理一些表单验证和DOM操作而被创造出来的，所以主要为了语言的轻量和简单采用了`单线程`的模式。`多线程模型`相比`单线程`要复杂很多，比如多线程需要处理线程间资源的共享问题，还要解决状态同步等问题。如果JS是多线程的话，当你要执行往div中插入一个DOM的操作的同时，另一个线程执行了删除这个div的操作，这个时候就会出现很多问题，我们还需要为此增加锁机制等。`

原理：

​	JavaScript 写好的事件任务是排成一个队列【单线程】进入浏览器的，在浏览器这个执行环境下开始执行的时候，遇到同步立刻执行【主线程】，遇到异步开辟新的线程【子线程】。主线程上所有同步任务执行完毕，去循环子线程执行异步任务。

实现过程：

​	当JS脚本加载到浏览器，JS引擎首先会对JS 脚本进行预编译，在此阶段中，JS引擎会将检测到的 同步任务 以及 CallBack 异步任务分别放进任务队列容器中，并按照队列顺序【先加载先调用，后面的等待】的形式将第一个 同步任务推进调用栈中，使用主线程来执行函数，如果里面没有异步任务，那么就继续执行，如果检测到了异步任务，浏览器会开辟一个子线程，主线程会将异步任务放置在子线程当中等待合适时机被子线程调用执行，如：用户点击了某个控件产生回调函数。而在此过程当中，主线程会不断的检查查看任务队列容器中是否还有事件任务，如果有则继续拿取，这样不断循环，称之为 Event Loop 事件循环机制。

对于`任务队列`，其实是有更细的分类。其被分为 `微任务（microtask）队列` & `宏任务（macrotask）队列`

```javascript
宏任务: setTimeout、setInterval等，会被放在宏任务（macrotask）队列。

微任务: Promise的then、Mutation Observer等，会被放在微任务（microtask）队列。

Event Loop的执行顺序是：

首先执行执行栈里的任务。
执行栈清空后，检查微任务（microtask）队列，将可执行的微任务全部执行。
取宏任务（macrotask）队列中的第一项执行。
回到第二步。
注意： 微任务队列每次全执行，宏任务队列每次只取一项执行。
```



原理如图：

![](js-media/同步异步机制【关于浏览器】.png)

#### JS 的异步

在JavaScript 中，实现异步操作的其实就是随处可见的**回调函数**。

回调函数是在满足了某种条件之后执行的任务，如果不满足就不执行，这就与同步任务不同，只要定义了同步任务必须执行，且其他同步任务必须等待此任务完成，回调函数不需要谁等它，它只要个触发条件。

而回调函数的表现形式主要有以下：

##### 1、定时器 & ajax

在操作某个对象的时候，对象会有固定的API来开发，这些API都有各自特定的功能且大多数都由回调函数作为参数，当对象执行了API之后，回调函数就会立即执行。

触发前提：必须为对象API定义了回调函数，只有定义了回调函数，那么回调函数就会随着事物执行了某个操作而触发回调函数，从而实现 异步辅助对象完成某个功能，不受主线程的影响。

回调函数的执行，最直观的例子就是 setTimeout定时器 以及 Ajax 数据交互操作。

定时器设定一个回调函数，规定在 n 秒后执行这个回调函数：

```javascript
setTimeout(function (){
	let hello = 'hello world'
    
	console.log('1 s 后输出 内容'+ `${hello}`) 
    //1 s 后输出 内容hello world
},1000)
```

##### 2、事件绑定

事件控制通常使用在操作 DOM元素的时候定义。

DOM 事件规定用户在操作DOM元素的时候满足某种条件则执行回调函数 来处理相关业务。例如:用户点击onclick, 鼠标移入 onmouseover...  等等状态。

```javascript
{
	document.querySelector('div').onclick = (e)=>{
		throw new Error('点击元素，执行回调函数')
		//Uncaught Error: 点击元素，执行回调函数
	}
}
```

##### 3、观察者模式

观察者模式也叫 发布/订阅模式，可以通过 Proxy 与 Reflect 实现代理监听异步操作。

```javascript
{
	// 代理器
	function validator(target,validator){
		// 返回一个代理对象
		return new Proxy(target,{
			_validator: validator, // 传入配置项【内含类型判断函数】
			set(target,key,value,proxy){	
                // 重载原始数据对象的 set() 函数，让代理映射对象来拦截用户对数据更新的操作	
				if(target.hasOwnProperty(key)){ 
                    // 判断传入的数据对象中是否有 key 值，如果有为true       	
					let va = this._validator[key] 
                	//调用类型判断函数，判断当前传入的 key 值是否符合条件
				    if(!!va(value)){ // 如果 传入的 key 值条件为true
				         console.warn(`${key} 的值变成了 ${value}` ) 
	// ${key} 在当前作用域中查找 key 变量【包括形参】，并提取此变量的内容。【类似于JSP的EL 表达式】
				               		
                          return Reflect.set(target,key,value,proxy) 
                        // 则正式通过 Reflect.set() 为原始数据对象更改属性值。 
				                   
					}else {
				  		throw Error(`不能将${key} 设置到 ${value} `) //否则抛出错误信息
					}        
				}else {
				    throw Error(`${value} 不存在`)	// 否则抛出错误信息
			 	}
			}		        
		})
	}
				
	//配置项
	const personValidators = {
		// 定义类型判断函数。
		// 一个人的属性构成，name 属性必须为 string类型
		name(val){
			return typeof val === 'string'
		},
		// 一个人的属性构成，age 属性必须为 number 类型 并且 大于 18
		age(val){
			return typeof val === 'number'  && val > 18
		}
	}
				
	// 原始数据对象构造类
	class Person{
		//定义一个人的构成。有 name 名称属性， age 年龄属性
		constructor (name,age){
			this.name = name
			this.age = age
			return validator(this,personValidators)
			//this 指向当前创建的实例对象。
	 /* 在 Person 类对象构造时，调用代理器函数，返回一个代理对象，那也就是说，在Person初始化一个实例对象的时候， Person的实例对象就已经被代理器开始代理其中构造Person实例对象传入的 name 属性 与 age 属性被作为原始数据存在。*/
		 }
	 }
				
	 const person = new Person('lilei',18)
		// person：代理对象。
	 console.info(person)
		// 代理对象更改属性数据
	 person.name = 'Han meimei'
	 console.info(person)
}
```

#### 封装异步函数API

​	如果 需要获取异步操作【例如定时器】中的某些成员内容，需要通过在异步操作中传入回调函数来实现。

​	因为其他代码是不会等待异步操作执行完毕的，所以可以通过外部定义一个回调函数，回调函数中定义获取异步操作的成员内容，并传入异步操作内部伴随着异步操作执行完毕，最终获取异步操作的结果。

**回调函数 的本质：以传参的形式获取异步操作的结果并在函数体中对结果进行处理。回调函数设定参数，传递给其他函数，其他函数将执行结果作为参数传递给回调函数，回调函数接收到结果之后进行处理。**

​	简单理解就是，回调函数是  **上层传递定义，下层调用**

示例：

```javascript
function fn(callback){
    //其实在内部 callback 形参是这样定义的。
    //function callback(data){ 
    //	console.log( data )
	//}
    
    setTimeout(function(){
        var data = '123'
        callback(data)	//获取 data 异步结果
        //当定时器执行完毕后，callback() 被执行，而它已经在内部获取到 data 数据了，所以伴随着定时器结束而最终获取到 异步操作结果。
    },1000)
}

fn(function(data){
    console.log(data)
})
```

###### 深入一点

回调操作中，**把传递回调的视为使用者，把接收回调的视为封装者。使用者操作的是结果，封装者操作的是数据。** 

​	一些程序可能比较繁杂会需要用到异步操作，所以单独将其封装出来，并设定形参列表为回调函数，之后，使用者定义好回调函数的结果处理内容，并传递给封装者封装的函数中，封装者封装的函数中定义了异步操作用于处理某些功能并最终返回执行结果，或成功，或失败，而回调函数中也定义结果形参用于接收封装者函数的异步执行结果，并对其进行处理。

​	**在使用者的角度上，回调函数仅仅是接受了结果，并对其进行处理，从封装者的角度上，封装了异步执行的操作及返回异步执行结果，它会接收一个使用者传递过来的回调函数，封装者执行回调并将执行结果传递给回调函数，让使用者定义并传递过来的回调函数对结果进行处理。**

示例：

```javascript
var fs = require('fs')
//使用者要传递给封装者 异步操作的数据
var data = {
    "name" : "huangkaijun",
    "age" : "19" 
}

//使用者
function load(){
    ajax(data,function(err){
        if(err){
            console.log('执行失败了')
        }else {
            console.log('执行成功了')
        }
    })
}
load()

//封装者
function ajax(data,callback){
    //使用者将数据与回调函数传递给封装者使用，让封装者对数据进行操作处理。
    //定义异步操作，将数据写入 index.json 文件中
    fs.writeFile('./index.json','utf8',function (err,data){
        if(err){
            return callback(err) //将执行失败的结果通过 callback 回调返回给使用者，
        }
        callback(null)  //将执行成功的结果通过 callback 回调返回给使用者
    })
}
```

由此可以发现，**使用者与封装者之间沟通的桥梁是回调，使用者将数据给封装者进行数据的异步操作，封装者操作完数据之后，将异步操作的执行结果通过回调返回给使用者，使用者通过回调，对接收到的执行结果做出处理。**

概念如图：

![](js-media/回调的原理关系.png)

###### 封装 ajax

```javascript
function get(url, data, callback) {
     let xhr = new XMLHttpRequest()
     //get 方式，请求路径，是否异步
     xhr.open('get', url, true)
     xhr.onreadystatechange = function () {
     	if (this.status == 4) {
          callback(this.responseText) //通过回调将数据返回给外部使用者
     	}
	 }
	//请求参数
 	xhr.send(data)
}

get('data.json',{name:123},function (json){ //接收到异步操作的响应数据
     console.log(json)
})
```



#### 回调函数 的不足

虽然使用函数与事件控制两种形式已经满足了很多异步操作。但同时回调函数也有一些问题：

##### 一、“回调地狱”

因为回调函数的特点：回调函数是作为异步任务的参数定义的，将回调函数嵌套在异步任务身上。如果此时需要有多个回调函数嵌套的情况，比如说后一个请求需要上一个请求的返回结果，过去的常规操作都是使用 CallBack 回调函数来层层嵌套，但当嵌套过多，就会出现 CallBack hell 问题【代码结构混乱，无法正常进行错误捕捉和处理【try catch 错误捕捉通常在回调函数中使用】，后期维护性查。】。例如：

```javascript
function doSomething(params){
    //第一个 get 异步
    $.get(url,function (result){
        //第二个 定时器异步
        setTimeout(function (){
            startAsyncProcess(function (){
                //第三个 post 异步，response 需要前面第一个 $.get() 异步执行操作的结果
                $.post(url,function (response){
                    //回调 接收到 response 参数，开始工作
                    if(response.good){
                        //第四个 异步操作，需要第三个的 response 的 good 参数才会执行。
                       	setStateasGoodResponse(function(){
                            console.log('Hooray!')
                        })
                    }
                })
            })
        },2000)
    })
}
```

从以上代码结构可以发现，共有四个异步操作再执行，后者需要前者的异步执行结果，由于异步执行，JS 单线程并不会等待的关系，**为了保证执行顺序能够符合业务逻辑**，而不是谁先抢到线程权谁就先执行，所以回调函数必须设定在异步操作内部来接收结果集，于是就造成了回调函数互相嵌套的情况，也叫作回调地狱。代码极其难维护，晦涩。

二、回调函数的执行不符合自然语言的线性思维方式，不容易理解，也就是代码结构不直观，没有体现出层次感，可读性差。

三、控制反转（控制权在其他人的代码上），假如我们的程序中使用的异步任务是别人的库，我们把对应的回调函数传进去，我们并不能知道异步任务在调用回调函数之外做了什么事情，不易于程序后期维护。

综上所诉，ES6为了提供多层回调函数嵌套的代码结构简洁，易读，同时维护性强，提供了 Promise对象及语法。

### Promise 异步对象

##### 概念

​	Promises 的概念是由 CommonJS 小组的成员在 Promises/A 规范中提出来的。

​	首先，Promise 中文翻译为 “承诺”，表示**承诺最终将返回一个结果，无论成功 还是失败**。以往的异步任务是不会返回成功还是失败结果的，只有同步函数可以，而有了Promise 就可以根据异步任务最终的结果 成功或失败 设定不同的处理方法【handle】，从而增强程序的可扩展性。

​	准确的说，Promise 对象是一个代理对象【代理一个返回值】，它是通过代理异步任务中回调函数的返回值，简化异步流程控制的新规范，强调异步任务的完成状态具有原子性。且可以定义回调函数之间互相串联调用的简化方式，所以如果使用到 多个回调函数嵌套关联的情况下，使用 Promise 对象可以使得代码结构更简洁，易读，可控性强。

**形象理解：Promise 是一个容器，内部存储着一个异步任务，内部使用特定语法接收异步的两种执行结果【resolve 成功，rejected 失败】，并 return 对外抛出Promise 对象实例，外部可以继续通过 Promise对象实例的 then() 方法 来进行 Promise 的链式操作，从而实现并行的多异步回调代码结构，解决回调地狱的问题。Promise 不是异步，但是内部是封装异步任务的**

#### Promise 对象的状态

Promise 的实例化对象中 **`[[PromiseState]]`**  属性中存储着 Promise 对象的当前状态。

 	Promise 虽然作为代理者可以接收异步任务的返回结果值并操作，但是异步任务的返回结果在 Promise 创建初是未知的，不确定回调函数是否能执行成功返回一定结果值。

​	`就好比小花马上就要过她生日了，然后她的好闺蜜小丽承诺说在她生日的时候会送给她一件漂亮的衣服给她。小花获得了小丽给她的承诺。但是，天知道这承诺会不会实现的，未知的因素很多，不能绝对的认为这 小丽给小花的 Promise 就一定能够实现。`

于是，Promise 对象根据异步操作的结果设定了三种状态：

- 等待中【pending】

- 完成，已定型【fullfilled/resolve】

- 失败【rejected】

由于ES6规定 Promise 的设计具有**原子性【注：原子性指的是整个程序中的所有操作要么完成，要么全部不完成，操作过程中不可中断，结果不可改变】**， Promise 的状态之间不能相互转换，只有异步执行的结果才能决定当前 Promise 的状态，所以任何操作都不能改变当前 Promise 的状态，只有一开始的从 pending 等待异步结果到后面的根据异步结果判断 异步执行成功【fullfilled 】 或 异步执行失败【rejected】来转为相依的 Promise 状态。

如图：

![](js-media/Promise 状态.png)

可以这样理解：

`小丽给小花的承诺是在小花生日之前，小花并不知道小丽到底能不能送他衣服，这时候就是 Promise 现在的 pending 等待结果状态。然后到了小花生日那天，只有两种可能：`

`要么小丽真的送给小花衣服了，实现了承诺。小丽给小花的 Promise 的状态就从 pending 变成了fulfilled【完成】`

`要么小丽把小花的生日给忘了，没有给小花送衣服，没有实现到承诺，小丽给小花的Promise状态就从pending变成了rejected。`

`这些状态不能从fulfilled或rejected变成pending的，毕竟时间不能倒回去啊，而fulfilled和rejected之间也不能转换，因为已经发生的状态是既定的了，承诺实现了就是实现了，没实现就是没实现，不能从实现又变成没实现的。`



###### Promise /A 规范图解

![](js-media/Promise 规范图解.png)



#### Promise 的结果值

于 Promise 实例化对象中的 **`[[PromiseResult]]`  属性中存储着 Promise 内部执行的异步任务 【成功/失败】 的结果**。

通过 `resolve()`  和 `reject()` 两个方法可以改变 `[[PromiseResult]]` 中存储的结果值。

#### Promise 基本格式

Promise 对象通过 new Promise(resolve,reject) 的形式创建，Promise对象内部用于**控制异步任务的声明与执行**。

ES6 允许为异步操作的成功和失败分别绑定相应的处理方法（handlers）。 这让异步方法可以像同步方法那样返回值，但并不是立即返回最终执行结果，而是一个能代表未来出现的结果的 Promise对象。

也就是说 ，Promise() 构造函数会接收两个 callback 回调函数，使用**resolve** / **reject** 接收。

Promise 对象中的	**resolve** / **reject** 分别代表Promise对象中异步任务的执行结果： **执行成功【fullfilled】** / **执行失败【rejected** 】。且resolve  / reject 中可以设定参数，作为当前Promise 对象中异步任务执行的返回结果传递给下一个 Promise对象，而下一个Promise对象 的构造器设定两个参数，会接收两个 callback 回调函数，两个 callback 回调函数也会设定一个参数，用于接收上一个 Promise对象异步任务返回的执行结果，根据这个参数代表的返回结果在callback 回调函数中进行对应的数据。

​	**Promise对象之间，异步任务执行成功获取到的数据通过 resolve 传递，异步任务执行失败所自定义的处理结果通过 reject 传递**

​	同时，根据Promise 对象内部设定的异步任务执行后返回的结果，从最开始的 **pending【等待】** 改变为 **resolve** 【成功】/ **reject【失败】** 其中一种状态，并执行 Promise 对象传入的两个 callback 回调函数中对应的状态回调，在回调中做出状态改变的处理。

实现过程：

​		当异步任务执行成功，则调用 resolve() 参数将 Promise 对象的状态改为 **fullfilled**【成功】，并执行 then() 方法中传入的对应回调函数 ，反之，如果异步任务执行失败，则调用 reject() 函数将 Promise 对象的状态改为 **rejected** 【失败】，并执行 then() 方法中设定的回调函数。

特点：异步任务的结果只能被 resolve一次，且内部始终以异性的形式执行代码。

基本格式示例：

```javascript
var promise = new Promise((resolve,reject) => {
    console.log('Promise 构造器会立即执行')
    //定义异步任务
    setTimeout(function (){
        if(true){
            resolve('异步执行成功')	
       //将 Promise 状态改为 fullfilled 【成功】，将字符串 '异步执行成功' 抛给下一个 Promise 对象，
            //代表异步任务执行成功
        }else {
            reject('异步执行失败')	
          //将 Promise 状态改为 rejected【失败】，将字符串 '异步执行失败' 抛给下一个 Promise对象，
            //代表异步任务执行成功
        }
    },1000)
})
```



#### Promise 对象的优势

前面提到，Promise 可以有效的解决 传统的异步流程控制代码所带来的代码结构可读性差，维护性差等问题，而这些问题都可以使用 Promise对象自带的方法以及语法来完成。

##### 链式调用

通过使用 **then()** 方法来完成异步任务之间的**串联调用**，使得代码变得扁平化，可读性提高。

###### then(resolve,reject)

​	其实是一个 Promise 对象，内部其实是 return new  Promise(resolve,reject) {} 的形式，它会返回一个新的Promise对象，可以继续调用 then()方法。以此，当 上一个then()方法中的异步任务执行完毕之后，以返回新的 Promise 对象来调用下一个 then() 实现**链式调用**，便于互相传递状态数据，同时链式写法接近于同步写法，更符合线性思维。

此外，它接收两个参数 **onFulfilled** 和 **onRejected**，这两个参数作为回调函数传入 then() 方法中。分别用于接收并处理上一个 then() 方法返回的成功 / 失败的结果数据。如果想要将自身异步任务中更新后的数据传递给下一个 then() 方法继续使用，可以通过 resolve / reject 参数

当在使用 then() 方法链式调用时，resolve 参数中的内容会传递给下一个 then() 方法中的参数作为结果。

参数列表：

- onFulfilled(success)：

- 描述：当上一个Promise对象的异步任务执行成功， 改变为 **fullfilled** 状态时，执行此回调函数。

  - 参数：
    - success：接收上一个 then() 方法返回的异步任务执行**成功**的结果数据

- onRejected(error)：

  - 描述：当上一个Promise对象的异步任务执行失败， 改变为 **rejected**状态时，执行此回调函数。
  - 参数：
    - error：接收上一个 then() 方法返回的异步任务执行**失败**的结果数据

  就好比**ajax**请求成功就会调用**success函数**，请求失败则调用**error函数**。

​	 then() 函数通过后者异步回调使用前者异步回调返回的结果来实现链式调用的这个过程，可以使用 **链式继承**的方式来理解，后者的异步回调继承了前者回调拥有的结果数据，且后者可以自己使用结果数据并对其进行扩展性操作，最后再抛给下一个异步任务继承。

​	链式调用中的then() 方法的回调函数中的 resolve 参数 与 reject 参数，在 then() 返回了 resolve 成功结果 或 reject 失败结果后，它后面的所有 then() 方法都对这结果数据有**共享**功能，它们都可以拿到前面某个 then() 方法返回的结果数据。只是在拿取接收的时候，需要按照声明时执行栈调用的顺序，先声明执行的先可以拿到前面返回的结果数据，后来的只能等着前面的 then() 方法执行完毕并将结果数据传递给它，否则只能一直等着，类似于同步原则。

`就好比把链式调用中的所有的 then() 方法的 resolve 与 reject 理解成两条线:`

`一条是 resolve, 专门用于传输 then() 方法的成功结果数据,一条是 reject，专门用于传输失败结果数据;`

`注意：在这两条线上的 then() 方法对结果数据都是共享的，本应都可以拿到，只不过有个先来后到的同步规则，先来的先吃，后来的只能等着，先来的吃完了再给后来的吃，直到最后一个吃完。`

`如果在这条线上，有哪个 then() 方法做出了结果数据更新，那么传递给同处于这条线上下一个 then() 方法的就是当前 then() 方法更新后的结果数据。这两条线的终端源头是第一个声明的Promise 对象`

​	如果不想让结果数据`断流`或者更新结果数据传递给下一个 then() 方法，那么在自己当前 then() 方法中两个回调函数都必须返回一个对应的 Promise对象，以保存结果数据流向后者，否则后者压根接收不到前者返回的结果。

此外，如果 不想将then() 中更新的数据传递给下一个 then() 方法，直接不写 resolve 以及 rejected即可。

###### 基本格式

```javascript
//成功结果线A：resolve
//失败结果线B：reject

cook()//结果数据源头
.then(
      success=>{ return new Promise((resolve,reject)=> { resolve(success)} )} //A
      ,error=>{ return new Promise((resolve,reject)=> { reject(error)} )}	//B
)
.then(
      success2=>{ return new Promise((resolve,reject)=> { resolve(success2) })}  //A
      ,error2=>{ return new Promise((resolve,reject)=> { reject(error2)  })}	//B
)
.then(
    success3=> { return new Promise((resolve,reject)=> { resolve(success3) } )}	//A
    ,error3=>{ console.log(error3) })	//B
```

串联调用流程如图：

![](js-media/链式调用的结果传递.png)

###### 初次体验

传统的回调函数嵌套方式：

```javascript
firstAsync(function(data){
    //处理得到的 data 数据
    return data
    secondAsync(function(data2){
        //处理得到的 data2 数据
        return data2
        thirdAsync(function(data3){
              //处理得到的 data3 数据
              return data3
        });
    });
});
```

Promise  方式：

```javascript
function cook(){
	return new Promise((resolve,reject)=>{
        //定义异步任务
		setTimeout(function (){
			if(false){
				resolve('执行成功')	
                   //接收异步任务执行成功后获取到的数据，并通过 resolve() 传递给下一个 then()
			}else {
				reject('执行错误')	
                 //检测到异步任务执行失败，通过reject() 将 失败信息 传递给下一个 then()
				//必须在异常抛出之前将异步任务执行获取到的结果抛给下一个
				throw new Error('cook() 异步任务执行失败')
			}
		},1000)
	})
}

//使用
cook()
.then( successdata=>{//接收 cook() 方法返回的 resolve() 成功结果数据
	return new Promise((resolve,reject)=>{
		//cook() 函数中异步任务返回的成功结果数据：'执行成功'
		console.log(successdata)	
		if(true){
			resolve('更新 cook() 的成功结果数据，并传递给下一个 then()')
		}else {
			// 第一个 then() 的异步任务失败结果。
			reject('传递给下一个的失败结果')
		}
	})
},error=> {
    /* error: 接收 cook() 方法返回的失败结果数据,但不对其更新，
    	继续抛给下一个 then() 让它们去处理这个	失败结果*/
})
```



###### Promise 封装Ajax 案例

```javascript
//Promise 封装 Ajax
function fetch(method,url,data){
    //  当程序执行时，会返回一个 Promise 对象。
	return new Promise((resolve,reject)=>{
        //定义 Ajax 异步任务
        
		// 注意：这里使用let 定义局部变量，会发生暂时性死区
		var method = method ||  "GET"
		var data = data || null
		let xhr = new XMLHttpRequest()				
		xhr.open(method,url,data)
		xhr.setRequestHeader('Content-Type','application/json;charset=utf-8')
		xhr.onreadystatechange = function (){
			if(xhr.status === 200 && xhr.readyState === 4){
				console.log('执行成功,接收到数据了')
				//成功执行，将Promise 由pending状态改为 fullfilled 【成功】，
          // 并执行接收到的回调resolve()，resolve() 中传入的数据都会返回给 then() 方法中对应的回调
				resolve(xhr.responseText)
			}else {
			//失败抛出错误，将Promise 由 pending状态改为 rejected【失败】
         //并执行 接收到的回调 reject()，reject() 中传入的字符串都会返回给 then() 方法中对应的回调
				reject('执行错误')
                throw new Error('对面给你发送一条信息：不好意思，就不给你数据，略略略...')
            }
		}
		xhr.send(data)
	})
}
				
//使用  ftech() === Promise 对象
fetch("POST",'http://localhost:8080/Test/info.json',null).then( result =>{
	//console.log(decodeURI(result))	// {name: '黄开军',age: 123,address: '湖南省郴州市'}
	return result	
    //如果想让后面的异步任务接收此异步函数处理出来的结果数据，那么一定要将其 return 出去
}).then( successData => { // 执行成功的回调，对应resolve(xhr.responseText)
	console.log(successData)	// {name: '黄开军',age: 123,address: '湖南省郴州市'}
	//接收上一个异步任务返回的data数据 ，并使用data数据初始化某个标签
	let ul = document.createElement('ul')
	let li = document.createElement('li')
	li.innerText = successData
	ul.appendChild(li)
	document.body.appendChild(ul)
					
},errorInfo => {	// 对应 reject('执行错误')
	console.log(errorInfo)	//'执行错误'
})
```

json  文件：

```json
{
	name: '黄开军',
	age: 19,
	address: '湖南省郴州市',
	sex: '男'
}
```

成功效果：

![](js-media/fullfilled成功.png)

失败效果：

![](js-media/rejected失败.png)

【注：直接访问Tomcat下的资源，没有为JSON文件设定编码集，所以出现乱码。】

##### 异常捕捉

在传统的回调函数嵌套方式中，由于多重嵌套 CallBack导致了代码缩进问题，且由于**异步回调中，回调函数的执行栈与原函数分离开【主线程管主任务，子线程管异步任务】**，导致外部无法捕捉异步任务中可能发生的异常。为此，ES6 为Promise 对象提供了 更好的异常捕捉的语法。

传统异常捕捉方式：

```javascript
function fetch(callback) {
    setTimeout(() => {
        throw Error('请求失败')
    }, 2000)
}
 
try {
    fetch(() => {
        console.log('请求处理') // 永远不会执行
    })
} catch (error) {
    console.log('触发异常', error) // 永远不会执行
}
 
// 程序崩溃
// Uncaught Error: 请求失败
```

###### Promise 方式：

相比回调函数的错误无法在外部捕捉的问题，Promise 能够为一连串的异步调用提供错误处理。

当异步发生异常导致异步任务失败时，会调用 reject()  函数，并将 Promise 对象的状态改变为 rejected【失败】

注意：**then() 链式调用的过程中，就算异步任务抛出了异常，后面的 then() 方法还是依然会执行异步任务**。

Promise 有两种方式来捕捉异常。

【为测试，使用 reject方法将Promise 对象的状态手动改为 rejected ，以便捕捉异常】

###### .cath() 方法

​	作用：捕获 Promise 对象中的异步任务可能会发生的异常。

​	描述：.catch() 方法就跟 then() 方法的第二个参数一样，专门处理 rejected 状态，只不过，如果then() 方法后面定义了 .catch() ，那么 then() 方法就可以忽略第二个参数位置，直接定义第一个参数，专门处理 fullfilled 状态的回调。 

​	同时，.catch() 方法接收一个 reject 参数，作用也是用于接收上一个 then() 方法中，由 reject() 函数抛出的失败结果，用于在 .catch() 方法中对这个失败结果进行处理。

​	过程：.catch() 方法跟在 then() 方法的屁股后面调用，当前面的 then() 方法中的某个异步任务执行失败，执行了 reject() 函数，Promise 状态变为 rejected 【失败】时，后面的 .catch() 方法就会生效并做出处理。

示例：

```javascript
function OpenTheBox(falg){
	console.log('尝试打开箱子')
	return new Promise((resolve,reject)=> {
		setTimeout(function (){
			if(falg){
				resolve('打开成功')
			}else {
				reject('没有钥匙')
				throw new Error('打开失败...')
			}
		},1000)
	})
}
				
function Opening(data){
	console.log('总结经验：',data)
	console.log('去拿钥匙...')
	var pro = new Promise((resolve,reject)=> {
		console.log('准备尝试第二次开箱...')
		setTimeout(function (){
			console.log('成功开箱')
	// 如果 then() 方法中更新的数据不想传递给下一个 then() 方法，直接不写 resolve 以及 rejected
		})
	})
	return pro // 返回 Promise对象
}
				
OpenTheBox(false) //故意传递 false，直接让异步任务执行失败，好进行异常捕捉
.then(success=> {
	console.log(success)
}).catch(failed=> {	// 捕获到程序错误
	Opening(failed) //第一次打开箱子失败，第二次准备
})
```

结果：![](js-media/Promise catch()方法示例.png)

.catch() 方法除了能捕捉 reject 抛出的失败结果之外，还能另外一个作用：

​	当 then() 方法执行 resolve 回调【then() 方法第一个参数】过程中发生了异常，此时不会阻塞 JS，而是会自动进到 .catch() 方法中进行捕获处理。

​	前提是 resolve 回调中，使用了 `throw` 关键字将异常抛出，否则 .catch() 也捕捉不到。

```javascript
function eat(){
	console.log('孩子开始吃饭...')
	return new Promise((resolve,reject)=> {
		console.log('吃饭中...')
		setTimeout(function (){
			console.log('孩子说吃完了..')
			resolve(false)	// 故意传递false
		},1000)		
	})
}
				
eat()
.then(success => {
	console.log('家长检查桌子...')
	if(success !== true){
		console.log('发现了垃圾桶里的饭菜！！')
		throw new Error('没吃完，被拖出去揍了一顿...')		//抛出异常
	}else {
		console.log('确实吃完了，乖孩子...')
	}
}).catch(error => {
	console.log(error) //捕捉 resolve状态回调中抛出的异常，避免 JS 阻塞
})
```

效果：![](js-media/Promise .catch()方法作用2.png)



第二种方式：

​	在链式调用 then()方法过程中，于专门接收 reject失败结果的回调函数中对上一个 then() 方法返回的失败结果进行处理。 

```javascript
function fect(){
	return new Promise((resolve,reject)=>{
		setTimeout(function (){
			reject('请求失败')	//将 Promise 状态改为 rejected【失败】
		},1000)
	})
}
			
fect()
.then(
	function (success){
		console.log('请求处理')
		console.log(data)
	},
	function (error){
		console.log('请求异常')
		throw new Error(error)	
        //抛出失败结果，但是不返回 Promise对象，那么这个 reject 失败结果就断流了，即使后面定义了 				then()方法也接受不到这个 error 失败结果
	}
)
```

使用 .catch() 捕获错误是非常有用的，它能够帮助我们在开发中识别代码错误。

因为如果使用第一种回调的方式，发生的错误会被吞噬掉，无法处理；而如果使用Promise 对象的.catch() 方法，就可以轻松的在内部及时处理错误。

###### 多层捕获

为了更精确的针对于某种类型的错误处理，可以使用更多的 .catch() 方法，精确到错误类型来捕获。

精确捕获的 .catch() 方法有两个参数，error，callback。

error：错误类型，给定指定类型，.catch() 方法会针对于这种类型的错误进行捕获预处理。

callback：根据error给出的指定错误进行针对性捕获的回调处理。

格式：

```javascript
fect()
.then(()=>{
    return type()
})
.catch(TypeError,(e)=> {
    //专门捕获类型错误。
})
.catch(ReferenceError,(e)=> {
    //专门捕获语法错误
})
.catch((e)=> {
    //统一捕获
})
...
```



##### 并行执行异步

Promise 对象提供了一个静态API：Promise.all()，这个API提供了**并行执行异步操作**的能力。

###### Promise.all()

​	all() 方法写在then()方法的前面。

​	描述：当程序中有多个 then() 方法使用回调执行异步任务时，这时候由于一个 then() 方法只能返回一个Promise对象，一个Promise对象中的 resolve 与 rejected 只对一个异步任务负责接收结果，那么不可避免的要定义多个then() 来链式调用。

​	所以如果不想定义多个 then() 方法来指定对应的多个回调，那么可以使用 all() 方法先把所有的异步任务回调放进 all() 方法中，让 all() 方法来并行执行回调；等到最后所有 then() 方法的回调执行完毕之后，再将所有回调产生的 resolve() 成功结果 或 reject() 失败结果以数组的形式传递给下一个 then() 方法。

此时的 then() 只需定义一个回调函数及对应参数用于接收 all() 方法传递过来的结果数组，并对结果集做出处理。

​	实现：

​		all() 方法接收一个数组参数，数组接收多个 then() 方法的回调函数，all() 方法通过将全部回调存储到数组中一并执行，最终将所有回调产生的结果存储在此数组中，一并传递给 后面的then()方法。

​	简而言之就是，先执行所有状态回调，再将所有结果传递给then() 方法处理。

示例：

```javascript
//异步任务1
function watch(){
	console.log('进入电影院')
	return new Promise((resolve,reject)=> {
		console.log('开始看电影...')
		setTimeout(()=> {
			resolve('看完了...')
		},1000)
	})
}
			
//异步任务2
function wash(){
	console.log('把碗放进洗碗池...')
	return new Promise((resolve,reject)=> {
		console.log('开始洗碗....')
		setTimeout(()=> {
			resolve('洗碗完毕....')
		},1000)
	})
}
/*
进入电影院
开始看电影...
把碗放进洗碗池...
开始洗碗....
*/	

// 并行执行异步任务
Promise.all([watch(),wash()])
.then((result)=> {
    // result: Promise.all() 方法执行完数组中的所有异步任务的回调之后产生的所有结果数据【数组形式】。
	console.log(result)	//["看完了...","洗碗完毕...."]
})
```

以上代码可以看出。

​	只需定义一个 then() 方法便可以对所有异步任务的结果进行统一管理，且代码结果比较清晰，易懂。

​	不过链式写法与并行执行各有各的好处，结合实际场景而写。



###### Promise.race()

​	race() 的用法与all() 一样，只不过 all() 方法是等所有异步操作都执行完毕后才执行 then()方法的回调，一次性将所有异步任务的结果传递给 then() 方法，而race() 方法则是只要有一个异步任务执行完毕，就立刻执行 后面的then()回调对其产生的结果进行处理。

​	且注册在 race() 数组中的回调列表，只要有一个回调执行完毕返回了结果，就会统一改变Promise 的状态，从而其他的回调也不会再返回 resolve / reject 结果了，只会执行逻辑代码。

```javascript
//异步任务1
function watch(){
	return new Promise((resolve,reject)=> {
		console.log('开始看电影...')
		setTimeout(()=> {
            resolve('看完了...')
        })
	})
}
			
//异步任务2
function wash(){
	console.log('把碗放进洗碗池...')
	return new Promise((resolve,reject)=> {
		console.log('开始洗碗....')
		setTimeout(()=> {
            resolve('洗碗完毕....')
        })
	})
}
			
			
// 并行执行异步任务
Promise.race([watch(),wash()])
.then((result)=> {// result: 逐个接收 从race() 方法传递过来的异步任务执行结果。
	console.log(result)	//'看完了....'
})
/*\
	进入电影院
	开始看电影...
 	把碗放进洗碗池...
	开始洗碗....
	看完了...【结果】
 * */
```

由以上代码中，race() 分步执行异步任务的结果可以看出，由于racde() 方法 规定，一个回调执行完毕统一改变状态，所以导致了最后只接收到一个结果。

###### 小案例

Promise.all()

```javascript
//加载所有图片
function LoadImg(src){
	return new Promise((resolve,reject)=> {
		let img = document.createElement('img')
		img.src = src
		img.onload = ()=> {
			resolve(img) //请求图片成功返回图片对象
		}
		img.onerror = (err)=> {
			reject(err)
		}
	})
}
			
//遍历所有请求成功的图片对象，并将其渲染到页面上
function showImgs(imgs){
	imgs.forEach((img)=> {
		document.body.appendChild(img)
	})
}
			
//使用,请求三个图片
Promise.all([
	LoadImg('https://img.awesomes.cn/ts/j0/574360223.png'),
	LoadImg('https://img.awesomes.cn/ts/r2/3743844886.jpg'),
	LoadImg('https://img.awesomes.cn/ts/t4/4500412720.png')
]).then(showImgs)// 请求完之后，先不渲染，等到最后所有的图片请求成功再 通过 then() 统一渲染
```

案例中的 imgs.forEacht() 只适用于 all() 方法，它返回的是数组，但race() 返回的是单个对象。

Promise.race()

```javascript
//加载所有图片
function LoadImg(src){
	return new Promise((resolve,reject)=> {
		let img = document.createElement('img')
		img.src = src
		img.onload = ()=> {
			resolve(img) //请求图片成功返回图片对象
		}
		img.onerror = (err)=> {
			reject(err)
		}
	})
}
				
//使用,加载三个图片
Promise.all([
	//当其中一个执行完毕，立马返回 resolve / reject 结果给 then()
	LoadImg('https://img.awesomes.cn/ts/j0/574360223.png'), 
	LoadImg('https://img.awesomes.cn/ts/r2/3743844886.jpg'),
	LoadImg('https://img.awesomes.cn/ts/t4/4500412720.png')
]).then(img=> {
	document.body.appendChild(img) //只渲染一个图片
    // race() 只会返回一个结果，数组中的其他回调则不响应 resolve / reject 结果
})
```

###### Promise.allSettled()

参数：该方法传入一个 Promise 数组。

描述：与 Promise.all() 方法差不多的用处，只不过 `allSettled()`  方法始终都会返回 `resolve`  成功状态，而 `all()`  则是视情况而定，一旦有 `reject` 失败状态就一定会报错，除非所有异步操作都是 `resolve` 

适用场景：当在批量执行异步操作时，若想要所有异步操作的结果一致都是 `resolve`  成功状态，则使用 `all()` ，而若不注重每个异步操作的结果是否包含有 `reject` ，只关心异步操作完毕后的下一步处理，就使用 `allSettled()` 。

示例：

```javascript
const p1 = new Promise((resolve,reject)=> {
    setTimeout(()=> {
        resolve('人数 -1');
    },1000);
});

const p2 = new Promise((resolve,reject)=> {
    setTimeout(()=> {
        reject('出错了！！！');
    },1000);
});

console.log(Promise.allSettled([p1,p2]));
```

![](js-media/Primise.allSettled().png)

#### Promise.finally()

用于Promise对象的链式调用中，**finally()** 是一个函数，可以接收任何一个参数。

作用：不管Promise 对象中的异步任务执行是否成功还是失败，都会执行 `.finally()` 函数体中的内容。

注意：`.finally()` 不会改变 Promise 的状态。

```javascript
function read(){
	console.log('上课了...')
	return new Promise((resolve,reject)=> {
		setTimeout(function (){
			if(true){
				resolve('读书')
			}else {
				reject('玩手机')
			}	
		},1000)
	})
}
				
read().then(success=>{
	console.log(success)
},err=>{
	console.log(err)
}).finally(()=> console.log('下课了....')) //这条语句无论如何都会执行
// 读书  下课了...
```



#### Promise 的不足

##### 1、每个 then() 都是一个独立的作用域

​	加入有很多 then() 方法，就会创建很多个独立的作用域，那么就只能通过外面包裹一层函数作用域的闭包来共享状态数据。

##### 2、无法取消单个 then() 

​	当Promise 链中任意一个 .then() 方法中有语句执行错误后，尽管经过 catch() 方法的错误处理，但还是不会中断整个 Promise 链的执行。

##### 3、无法得知进度

​	由于 Promise 只能从 pending 转换为 fullfilled 或 rejected 状态，这其中的过程，无法得知 pending 阶段的进度。

### Generator 异步方案

​	Generator 是ES6中提供的偏高级一点的异步编程解决方案，它与 Promise 两者之间都面向于不同的异步编程应用场景，目的是为了更好的解决不同的异步问题。

#### 概念

​	之前的Promise 解决异步编程主要是通过 then() 方法链式调用来实现，这会创建多个 Promise 对象以及对应的异步任务，而 Generator 则是通过使用特定的语法将多个异步任务绑定到 Generator "函数体"中，借助外部的操作逐个引用内部绑定的多个异步任务执行，并最终接收异步任务的结果。

Generator 通过使用 function* 名称(){}的格式声明，内部通过使用特定关键字【yield】来绑定不同的异步任务。

基本格式：

```javascript
function* 函数名(){...}
```

> 这种格式的声明看上去与普通的函数声明很像。

普通的函数声明

```javascript
function 函数名(){...}
```

Generator  声明与普通的函数声明对比可以发现，Generator 的 function 声明 多个一个 【*】，但是 它并不是函数，不是函数！！！ ，这是 ES6 为 Generator 专门制定的声明语法，以此来区别于普通函数的声明差异。

#### Generator 区别

​	Generator 有个很重要的特性就是 声明前 与 执行后的区别。

生成 Generator 

```javascript
function* gen(){}
let g  = gen()
```

前面提到Generator 的声明看上去虽然与普通函数声明很像，先来做个 Generator 未执行前的对比：

```javascript
{
	function* gen(){}
	function foo(){}
	console.log(typeof gen)	//function
	console.log(typeof foo)	// function
	console.log(typeof gen)	//function 
	console.log(typeof foo)	// function 
}
```

从以上对比可以发现，Generator 声明未执行前，内部数据类型也是普通的 function，这就代表 Generator 也是 基于Function 类的构造器创建的 function 子类，但是它到底与 普通的 function 有何区别呢？

首先，在Generator 的 function 声明后面加个【*】这没什么可说的，只是为了让JS引擎区别于 普通函数 与 Generator 函数之前的声明差异，让JS引擎知道这个是 Generator 函数。

而至于它与普通function 函数之间最大的区别，关键就在于 Generator  执行后的结果了，看执行后对比：

```javascript
{
	function* gen(){}
	function foo(){}
	console.log(typeof gen())	//object
	console.log(typeof foo())	// undefined
	console.log(typeof gen())	//object 
	console.log(typeof foo())	// undefined 
}
```

从以上对比中， 因为普通函数执行返回的是函数体内部的运算内容， foo() 普通函数的函数体内部压根没有运算内容返回，自然返回 undefined。

但是，Generator 执行后却返回了一个 object 数据类型的对象。这代表 Generator 通过【 () 】函数运算符 执行后会生成一个 object类型的对象。

从这可以看出 Generator  与普通函数 是有实际性的差异的。确切的来说 Generator 表面上看上去是 普通函数  function 声明，内部其实是另外一个 object 的数据类型，只不过是在 Generator 执行后才会生成。

但是 Generator 返回的是到底是个什么对象呢？

在此之前我们首先来看 ES6 为 Generator 定义的目标：为了解决异步编程的某种解决方案。

Generator 通过内部绑定多个异步任务，Generator 再自己生成转换为遍历器遍历自己身上绑定的多个任务，借助外部逐个**遍历**执行内部的异步任务，并最终对返回的异步任务结果做出处理。

那也就是说，Generator 其实是一个**遍历器生成器**，它执行后所生成的就是 **[Symbol.Iterator] 遍历器对象**。



#### Generator 生成Iterator

上面提到Generator 其实就是一个遍历器生成器，ES6为 Generator 内置了 [Symbole.iterator] 遍历接口，用于自己遍历自己定义的异步任务。

```javascript
{
	function* gen(){}
	console.log(gen()[Symbol.iterator])	
    // f [Symbol.iterator]() { [native code] }
}
```

从以上代码中发现，如果 gen()执行后没有 [Symbol.iterator] 那么只会输出 undefined，但是 gen() 执行后却生成了`f [Symbol.iterator]() { [native code] }`，这就更加表明了，Generator 内置了[Symbol.iterator] 接口，并且是在 Generator 函数执行后生成。

而既然有了 [Symbol.iterator] 接口，那么 Generator 借助外部遍历 自身绑定的多个异步任务，自然是通过 [Symbol.iterator]接口的 next()  方法。

##### next() 方法

作用：由 [Symbol.iterator] 对象调用某个可迭代的数组对象中的内容，调用一次，遍历一次。

代码示例：

```javascript
{
	function* gen(){}
	let itea = gen() // itea: 生成的 [Symbol.iterator]  遍历器对象，用于遍历 Generator 自身
	console.log(itea.next())	//{value: undefined, done: true}
}
```

通过对象属性表达式 实现另外一种形式的 Generator :

```javascript
{
	let obj = {}
// 对象属性赋值，将对象内置一个 [Symbol.iterator] 遍历器接口，并将此接口赋值为一个 Generator
	obj[Symbol.iterator] = function* (){
		yield 'a'
		yield 's'
	}
				
	for(let value of obj){
		console.log(value) // ‘a'  'b'
	}
}
```

Generator 生成的Iterator 遍历器，主要目的是用于 next() 遍历内部通过特定语法【yield】绑定的多个异步任务，并将结果返回。

除此之外，Generator的 prototype 原型还提供了另外两种方法 return() 和 throw()。



##### return() 方法

作用：由Generator 生成的Iterator 遍历器对象调用，直接以 return 的形式返回与结束 Generator 的异步任务。最终返回一条结果 {value:undefined,done:true}。

```javascript
{
	function* G1(){
		yield 'a'
		yield 'b'
	}

	console.log(G1().return())	//{value: undefined, done: true}
}
```



#### yield 关键字语法

yield 是一个 Generator 内部专属的 关键字，用于定义并绑定 Generator 内部的异步任务。

yield 后面接的是异步任务，可以使用 yield 绑定多个异步任务。

且如果yield前面有声明变量，那么则会将 yield后绑定的异步任务的返回结果赋值给 yield 前面声明的变量。

Generator 内部毕竟是个函数，它可以同时将 同步代码与异步代码写在同一个函数体中。

```javascript
{
	function* gen(){
        //同步代码
        let count = 10
        let kays = 'name'
        
        //异步代码
		let num = yield 100	// num = 100
		yield (function (){
			setTimeout(function (){
				console.log(this)
			},1000)
		})()
		return 300
	}
				
	let g = gen()
	console.log(g.next())	//第一步
	g.next()	// 第二步
	console.log(g.next())	//第三步
}
```

Generator 在执行之后并不会立即执行内部的代码，而是处于暂停状态。

```javascript
{
	function* gen(){
		yield 'a'
        return 'b
	}
				
	let g = gen()
	console.log(g)	//gen {<suspended>} suspended: 暂停
}
```

​	当外部使用 next() 开始遍历的时候，会激活刚才的暂停状态，开始执行 Generator 内部的代码语句，而当遇到 **yield **绑定的异步任务之后，会执行 yield 后面声明的异步任务代码，**且 Generator 会立即进入暂停状态**。、

​	Generator 暂停后，先执行yield 绑定的异步任务，并将执行结果返回给Generator 生成的 Iterator 遍历器对象。最终以遍历器对象来输出执行结果格式 `{value:' a',done:true} `，其中 **value 存储异步执行结果**，done 代表是否还有下一个异步任务，其中 【false 表示目前处于一个暂停状态，异步任务尚未执行完毕，还可以再继续往下执行】，而当 Iterator 遇到 return ，预示着即将执行结束，最终会返回 {value:undefined, done: true}，true 表示已经执行结束，无法再继续往下执行了。

##### 小总结

- Generator 不是函数！
- Generator 执行生成 Iterator 遍历器对象后不会立即执行，而是进入 暂停状态【<suspended>】
- 每次 next() 会打破暂停状态，执行 yield 绑定的异步任务，直到遇到下一个 yield 或 return

- 遇到 yield 时，会执行 yield 后面绑定的异步任务，并返回结果，然后再次进入暂停状态，此时 done: false

- 遇到 return ，会返回值，执行结束，done:true

- 每次 next() 的执行结果永远都是 {value: xxx, done: ...} 的形式。



#### next()与yield参数传递

之前提到，外部的 next() 遍历到 yield 执行异步任务，yield可以将执行结果返回给 next() ,让 next() 输出结果{value: xxx,done: boolean}。

```javascript
function* G(){
    yield 100
}
cosnt g = G()
console.log( g.next() ) 	//{value: 100,done:false}
```

这算是 next() 与 yield 之间的其中一种方向的参数传递。

它们之间还有一种方向的参数传递，是**由外部的next() 传递参数给 内部的 yield 定义的变量**。例如：

```javascript
{
	function* G(){
		const r1 = yield 100
        console.log('r1',r1)	// r1 111
        
		const r2 = yield 200	
        console.log('r2',r2)	// r2 222
        
		const r3 = yield 300
		console.log('r3',r3)	// r3 333
	}
				
	const g = G()
	g.next('111')
	g.next('222')
	g.next('333')
				
	//console.log(g.next())	// {value: 100, done: false}
	//console.log(g.next())	// {value: 200, done: false}
	//console.log(g.next())	// {value: 300, done: false}
}
```

从以上代码可以看出，**g.next('111')中的 '111' 参数其实是传递给 yield   前面定义的 const r1 这个常量，并不是 yield 后面绑定的 100【异步任务】**。

这就表明着，其实 yield 前面与后面定义的变量其实毫无关系，它们各自存储各自的值，互不影响。而由于 next() 的执行原则：只能遍历并执行一次。所以只能 yield前面与后面定义的变量 只能被外部的next() 遍历其中一个。

且需要注意的是： **g.next() 中的参数是传递给 上一个已经执行完了的 yield 语句前面的变量，而不是即将执行的 yield 前面的变量。**



#### Generator 的this

​	由于 Generator 的声明写法与 普通的function 函数很像，从而产生混淆，所以有可能会使用Generator 像创建普通函数那样创建 Generator ，可能还会对其通过new  的形式执行构造函数创建实例。

```javascript
function* G(){}
const g = G()
```

> 但是，Generator 并不是函数！更不是构造函数！

所以以下写法并不会成功，反而报错。

```javascript
function* G() {
    this.a = 10
}
const g = G()

console.log(new G())	//报错
console.log(g.a) // 报错
```

因为只有构造函数能返回 this，而 Generator 返回的是一个Iterator 遍历器对象，两者并不相同。

#### yield* 语法

如果有这样一个需求，将三个不同的Generator【G1() , G2() , G3()】 串联嵌套在同一个 Generator 中，并一次性操作三个Generator的所有异步任务与执行结果。

这时候可以通过yield的另外一种语法： **yield*** 。

作用：允许 绑定Generator 为异步任务到一个Generator中 ，并可被此Generator 生成的 Iterator 遍历器对象使用 next() 遍历执行。

```javascript
{
	function* G1(){
		yield 'a'
		yield 'b'
		yield* G2() // 使用 yield* 语句 执行G2() 【Generator】 
	}
	function* G2(){
		yield 'c'
		yield 'd'
	}
				
	for(let i of G1()){
		console.log(i) // a b c d
	}
}
```

yield 与 yield* 的区别：

**yield 后面绑定 JS 对象，yield* 后面绑定 Generator。**

相同的是：它们都可以按照 yield 的规则来遍历执行。如果有多个 Generator 串联使用的话，通过 yield* 会很方便【例如 Koa 源码中】。

#### thunk 函数

thunk 函数是一个设计概念，它通过封装带有异步回调的普通函数，对外暴露 异步回调 作为参数绑定，来实现外部对异步回调的操作。此外，thunk 函数是Generator 实现异步操作必不可少的一部分，它可以与 Generator 结合，让 Generator 与 异步操作产生联系，使得普通函数的异步操作更具有逻辑性，且易于维护。那也就是说，thunk 函数是一个小规范。

举例：

下面有个node.js 的普通函数，功能是读取文件：

```javascript
fs.readFile('data1.json','utf-8',(err,data) => {
    ...
})
```

以上这个写法就是将三个参数都传递给 fs.readFile 这个方法，其中最后一个参数的  callback 回调函数。

这种函数叫做 多参数函数，可以针对这种函数，使用 thunk 函数的设计模型来进行改造。

封装成 thunk 函数：

```javascript
const  thunk = function (fileName,codeType){
    // 返回一个只接受 callback 参数的函数
    return function (callback){
        fs.readFile(fileName,codeType,callback)
    }
}

const readFileThunk = thunk('data1.json','utf-8') // 返回回调函数
readFileThunk((err,data)=> {
    //  异步操作【获取文件内容】.... 
})
```

从以上代码中可以看出。

​	**thunk函数的设计模型 就是将一个普通函数的异步回调操作与 属性参数之间分开处理，经过对传统的异步操作函数进行封装，得到一个只有一个 callback 参数的函数，而这个封装出来的函数就是 thunk 函数，其中定义了异步操作任务。**

##### 使用 thunkify 库

thunkify 库是第三方提供的一个 JS 库，可以直接用于 thunk 函数的封装操作，不需要自己手动封装一个普通函数为 thunk 函数的过程。

它也只有一个方法：**thunkify(func)**

func：带有异步操作的函数，将其传入 thunkify() 方法中，将其自动封装成一个 thunk 函数。

使用：

- 安装：npm i thunkify --save

- 引入：const thunkify  =  require('thunkify')

通过使用 thunkify 库，可以将之前的代码简写成几行。

```javascript
const thunk = thunkify(fs.readFile) // 封装带有异步操作参数的普通函数
const readFileThunk = thunk('data1.json','utf-8')
readFileThunk((err,data) => {
    // 异步操作【获取文件内容】...
})
```

##### Generator 结合 thunk 函数

在使用 thunkify 库将普通函数封装成 thunk 函数之后，直接使用 Generator 的语法机制即可直接对 thunk 函数返回的 callback 函数【内部定义异步操作任务】绑定并遍历执行。

```javascript
const fs = require('fs')

fs.readFile('data1.json', 'utf-8', (err, data) => {
    // 获取文件内容
})

const readFileThunk = thunkify(fs.readFile)
const gen = function* (){
    const r1 - yield readFileThunk('data1.json')	//读取第一个文件内容
    console.log(r1)
    
    const r2 = yield readFileThunk('data2.json')	//读取第二个文件内容
    console.log(r2)
}

const g = gen()

// 试着打印 g.next() 这里一定要明白 value 是一个 thunk函数 
// console.log( g.next() )  // g.next() 返回 {{ value: thunk函数, done: false }} 

// 下一行中，g.next().value 是一个 thunk 函数，它需要一个 callback 函数作为参数传递进去
g.next().value((err, data1) => {
    // 这里的 data1 获取的就是第一个文件的内容。下一行中，g.next(data1) 可以将数据传递给上面的 r1 变量，此前已经讲过这种参数传递的形式
    // 下一行中，g.next(data1).value 又是一个 thunk 函数，它又需要一个 callback 函数作为参数传递进去
    g.next(data1).value((err, data2) => {
        // 这里的 data2 获取的是第二个文件的内容，通过 g.next(data2) 将数据传递个上面的 r2 变量
        g.next(data2)
    })
})
```

由以上代码可以发现，thunk 函数的封装在一定程度上简化了某个可能会重复执行的异步操作函数的实现代码以及过程。

​	通过使用 thunk函数封装并隔离出 普通异步操作函数所需的属性参数以及 callback 回调，那么后期只需要传入属性参数即可重复使用相同的 callback 回调进行异步操作。

##### 自驱动流程

之前的代码中，读取文件内容都是一行行手写的，可以通过 Generator 来实现自驱动的流程，让它自动执行。

```javascript
const fs = require('fs')

//自动流程管理的函数
function fun(generator){
    //创建 Generator 生成的 Iterator 遍历器
    const g = generator()
    function next(err,data){
        const result = g.next(data)	//返回{ value： thunk函数,done: boolean}
        if(result.done){
            //result.done 表示是否已经结束，如果为true，那么就直接return 
        	return;   
        }
        result.value(next)
 		//result.value 是一个 thunk函数，需要一个 callback 函数作为参数，而 next() 就是一个 callback形式的参数
    }
    next()
}

//定义 Generator
const readFileThunk = thunkify(fs.readFile)
const gen = function* (){
    const r1 = yield readFileThunk('data1.json')
    console.log(r1.toString())
    
    cosnt r2 = yield readFileThunk('data2.json')
    console.log(r2.toString())
    
}

//启动执行
run(gen)
```

以上代码与之前的代码原理是一样的，只不过这里的代码把流程驱动给封装起来了。代码流程如下：

- 最后一行`run(gen)`之后，进入`run`函数内部执行
- 先`const g = generator()`创建`Generator`实例，然后定义一个`next`方法，并且立即执行`next()`
- 注意这个`next`函数的参数是`err, data`两个，和我们`fs.readFile`用到的`callback`函数形式完全一样
- 第一次执行`next`时，会执行`const result = g.next(data)`，而`g.next(data)`返回的是`{ value: thunk函数, done: ... }`，`value`是一个`thunk`函数，`done`表示是否结束
- 如果`done: true`，那就直接`return`了，否则继续进行
- `result.value`是一个`thunk`函数，需要接受一个`callback`函数作为参数传递进去，因此正好把`next`给传递进去，让`next`一直被执行下去

#### co 库

刚才我们定义了一个`run`还是来做自助流程管理，是不是每次使用都得写一遍`run`函数呢？———— 肯定不是的，直接用大名鼎鼎的`co`就好了。用`Generator`的工程师，肯定需要用到`co`，两者天生一对，难舍难分。

使用之前请安装`npm i co --save`，然后在文件开头引用`const co = require('co')`。`co`到底有多好用，我们将刚才的代码用`co`重写，就变成了如下代码。非常简洁


```javascript
const fs = require('fs')

// 定义 Generator
const readFileThunk = thunkify(fs.readFile)
const gen = function* () {
    const r1 = yield readFileThunk('data1.json')
    console.log(r1.toString())
    const r2 = yield readFileThunk('data2.json')
    console.log(r2.toString())
}
const c = co(gen)
```


而且`const c = co(gen)`返回的是一个`Promise`对象，可以接着这么写

```javascript
c.then(data => {
    console.log('结束')
})
```



##### co 库和Promise

刚才提到`co()`最终返回的是`Promise`对象。如果使用`co`来处理`Generator`的话，其实`yield`后面可以跟`thunk`函数，也可以跟`Promise`对象。

`Promise`：


```javascript
const fs = require('fs')

const gen = function* () {
    const r1 = yield readFilePromise('data1.json')
    console.log(r1.toString())
    const r2 = yield readFilePromise('data2.json')
    console.log(r2.toString())
}

co(gen)
```

可以发现使用Promise 效果是一样的。




#### koa 与 Generator

[koa](https://github.com/koajs/koa) 是一个 nodejs 开发的 web 框架，所谓 web 框架就是处理 http 请求的。开源的 nodejs 开发的 web 框架最初是 [express](https://github.com/expressjs/express)。

我们此前说过，既然是处理 http 请求，是一种网络操作，肯定就会用到异步操作。express 使用的异步操作是传统的`callbck`，而 koa 用的是我们刚刚讲的`Generator`（koa `v1.x`用的是`Generator`，已经被广泛使用，而 koa `v2.x`用到了 ES7 中的`async-await`，不过因为 ES7 没有正式发布，所以 koa `v2.x`也没有正式发布，不过可以试用）

koa 是由 express 的原班开发人员开发的，比 express 更加简洁易用，因此 koa 是目前最为推荐的 nodejs web 框架。阿里前不久就依赖于 koa 开发了自己的 nodejs web 框架 [egg](https://github.com/eggjs/egg)

国内可以通过[koa.bootcss.com](http://koa.bootcss.com/)查阅文档，*不过这网站依赖了 Google 的服务，因此如果不***，估计会访问会很慢*。


##### koa 中如何应用Generator

koa 是一个 web 框架，处理 http 请求，但是这里我们不去管它如何处理 http 请求，而是直接关注它使用`Genertor`的部分————中间件。

例如，我们现在要用 3 个`Generator`输出`12345`，我们如下代码这么写。应该能看明白吧？看不明白回炉重造！


```javascript
let info = ''
function* g1() {
    info += '1'  // 拼接 1
    yield* g2()  // 拼接 234
    info += '5'  // 拼接 5
}
function* g2() {
    info += '2'  // 拼接 2
    yield* g3()  // 拼接 3
    info += '4'  // 拼接 4
}
function* g3() {
    info += '3'  // 拼接 3
}

var g = g1()
g.next()
console.log(info)  // 12345
```


但是如果用 koa 的 中间件 的思路来做，就需要如下这么写。

```javascript
app.use(function *(next){
    this.body = '1';
    yield next;
    this.body += '5';
    console.log(this.body);
});
app.use(function *(next){
    this.body += '2';
    yield next;
    this.body += '4';
});
app.use(function *(next){
    this.body += '3';
});
```

解释几个关键点

- `app.use()`中传入的每一个`Generator`就是一个 中间件，中间件按照传入的顺序排列，顺序不能乱
- 每个中间件内部，`next`表示下一个中间件。`yield next`就是先将程序暂停，先去执行下一个中间件，等`next`被执行完之后，再回过头来执行当前代码的下一行。因此，koa 的中间件执行顺序是一种[洋葱圈模型](https://eggjs.org/zh-cn/intro/egg-and-koa.html#midlleware)，不过这里看不懂也没问题。
- 每个中间件内部，`this`可以共享变量。即第一个中间件改变了`this`的属性，在第二个中间件中可以看到效果。

##### koa 应用机制的实现

加入我们自己实现一个简单的 koa ———— MyKoa ，那么仅需要几十行代码就可以搞定上面的问题。直接写代码，注意看重点部分的注释


```javascript
class MyKoa extends Object {
    constructor(props) {
        super(props);

        // 存储所有的中间件
        this.middlewares = []
    }

    // 注入中间件
    use (generator) {
        this.middlewares.push(generator)
    }

    // 执行中间件
    listen () {
        this._run()
    }

    _run () {
        const ctx = this
        const middlewares = ctx.middlewares
        co(function* () {
            let prev = null
            let i = middlewares.length
            //从最后一个中间件到第一个中间件的顺序开始遍历
            while (i--) {
                // ctx 作为函数执行时的 this 才能保证多个中间件中数据的共享
                //prev 将前面一个中间件传递给当前中间件，才使得中间件里面的 next 指向下一个中间件
                prev = middlewares[i].call(ctx, prev);
            }
            //执行第一个中间件
            yield prev;
        })
    }
}
```

最后我们执行代码实验一下效果

```javascript
var app = new MyKoa();
app.use(function *(next){
    this.body = '1';
    yield next;
    this.body += '5';
    console.log(this.body);  // 12345
});
app.use(function *(next){
    this.body += '2';
    yield next;
    this.body += '4';
});
app.use(function *(next){
    this.body += '3';
});
app.listen();
```



#### 使用场景

##### 状态机

Generator 这种通过逐个遍历来实现异步操作的特性，特别适合用于 `状态机` 的实现。

顾名思义，就是为对象 生产某些状态，区别就在于这些状态是无限循环的，对象可以通过 状态机 来实时定义与改变 状态并处理不同的操作。

```javascript
{
	function* statement(){
		while(1){
			yield 'loading'	//执行
			yield 'success' //成功
			yield 'failed'	// 失败
			yield 'closeed'	// 结束
		}
	}
				
	let states = statement() 
				
	console.log(states.next())	//{value: "loading", done: false}
	console.log(states.next())	//{value: "success", done: false}
	console.log(states.next())	//{value: "failed", done: false}
	console.log(states.next())	//{value: "closeed", done: false}
	console.log(states.next())	//{value: "loading", done: false}
}
```

注意：这些状态永远都不会结束，只会在已有的状态中无限循环改变。



##### 斐波那契数列

通过使用解构赋值 结合 Generator 的 yield 暂停，执行的特性，可以很好的使用简单的几行代码实现斐波那契数列。

```javascript
{
	//实现斐波那契数列
	function* fibonacci(){
		let [prev,curr] = [0,1]
		for(;;){
			// [0,1] = [1,0+1] > [1,1] = [1,1+1] > [1,2] = [2,2+1] ...
			[prev,curr] = [curr,prev + curr]
			// 返回累加的值 curr: 1 2 3 5 8 13 21 34 55 89 ...
			yield curr
		}
	}
				
	for(let i of fibonacci()){
		if(i > 1000){
			break
		}
		console.log(i)	// 1 2 3 5 8 13 21 34 55 89 ...
	}
}
```



##### 异步应用实例比较

相较于之前的Promise 对象，通过 then() 方法链式调用实现异步操作的方式，Generator 的异步操作实现代码更加优雅，简洁，易读。例如：

Promise ：

```javascript
{	
	//加载所有图片
	function LoadImg(src){
		return new Promise((resolve,reject)=> {
			let img = document.createElement('img')
			img.src = src
			img.onload = ()=> {
				document.body.appendChild(img)
				resolve(img) //请求图片成功返回图片对象
			}
			img.onerror = (err)=> {
				reject(err)
				return false
			}
		})
	}
				
	//使用,加载三个图片
	LoadImg('https://img.awesomes.cn/ts/j0/574360223.png') //加载第一个图片
	.then(img=> {
		return LoadImg('https://img.awesomes.cn/ts/r2/3743844886.jpg')	//加载第二个图片
	}).then(img=> {
		return LoadImg('https://img.awesomes.cn/ts/t4/4500412720.png') //加载第三个图片
	})
}
```

Generator ：

```javascript
{
	function LoadImg(src){
		let img = document.createElement('img')
		img.src = src
		img.onload = ()=> {
			document.body.appendChild(img)
		}
		img.onerror = (err)=> {
			throw new Error('Failed')
		}
	}
				
	function* Showimg(){
		yield LoadImg('https://img.awesomes.cn/ts/j0/574360223.png')
		yield LoadImg('https://img.awesomes.cn/ts/r2/3743844886.jpg')
		return LoadImg('https://img.awesomes.cn/ts/t4/4500412720.png')
	}
    
	let img = Showimg()
	img.next() //加载第一个图片
	img.next() //加载第二个图片
	img.next()	//加载第三个图片
}
```

Promise 与Generator 两者实现代码相比较，可以看出 Generator 的更加简洁，易读。

##### 抽奖小环节控制

使用Generator 能够很好的实现抽奖计数与事件控制的异步操作，当用户点击一次抽奖按钮，内部开始执行抽奖的异步逻辑操作。

```javascript
function draw(count){
	//点击抽奖后的逻辑代码
	console.info(`还剩余${count}次`)
}
				
function* residue(count){
 	// 如果 count 次数值大于0 的话，则--，并执行异步任务	draw()，输出剩余次数
	while(count>0){
		count --
		yield draw(count) //异步任务
	}
}
// 初始化抽奖次数【通过传参的方式初始化 count 次数值，没有污染全局环境】
let star = residue(5)
				
let btn  = document.createElement('button')
btn.id = 'start'
btn.textContent=  '点击抽奖'	//文本内容
document.body.appendChild(btn)
				
//绑定事件
document.querySelector('#start').addEventListener('click',function(){
	//按钮点击，执行Generator 中的 yield 定义的 draw() 异步任务，输出剩余抽奖次数。
	star.next()
},false)
```



##### 长轮询

需求： 服务器的数据状态会定期变幻，前端需要定时的去后台获取当前服务器的数据状态，但是由于HTTP 是无状态的连接，所以以往有两种做法：

一种是：WebSocket ，但是WebSocket 兼容性不好，所以不太常用。

一种是：长轮询操作， 通过Promise 结合 Generator 来实现定时访问的异步操作，定时访问后台的数据状态。可以使得代码很简洁。

长轮询：

```javascript
{
	let ajax = function* (){
		yield new Promise((resolve,reject)=> {
			// Ajax 异步操作，每隔 200 毫秒进行一次 Ajax 访问
			setTimeout(function (){
				// 假设 Ajax 异步任务操作成功，返回成功数据
				resolve({code: 1})
			},200)
   	 	})
	}
	/*
	 * Generaotr 通过使用 yield 绑定一个 Promise对象,，Promise对象中定义 Ajax的定时异步访问操作，并将Promise 对象存储在 value 属性中返回
 	 * Generator 执行生成 遍历器后，外部可以通过 next() 遍历出一个 Promise对象，因此还可以利用 Promise对象的 then() 链式调用的特性，
 	 * 来循环调用 next() 返回新的Promise对象 并执行Promise对象内部的 Ajax异步访问操作，以此实现长轮询效果
	*/
				
	let pull = function (){
		let generator = ajax() // 生成 Iterator 遍历器对象
		let step = generate.next()	
        //遍历Generator 内部的 yield异步 ，会返回一个 Promise 对象来定义并执行Ajax异步访问操作
		/* step【Generator 遍历器】
		* value: 【Promise 对象】*/
					
		step.value.then(success=> {	
            // {value: Promise(),done:false} >>> 等同于 Promise.then(..)
			if(success.code !=0){
	/* 如果返回的数据状态，不符合需求。则每隔 1000 毫秒再执行一次 用于next()，返回新的Promise对象以及
	 *  Promise对象内部定义的 Ajax定时异步访问操作，如此长轮询*/
				setTimeout(function (){
					console.info('wait...')
					pull()	//再执行一次 
				},1000)
			}else {
				// 如果返回的数据状态，达到需求，则进一步处理。【以下为例，直接输出】
				console.log(success)
			}
		})
	}
}
```



#### Generator 的本质

在前面的代码中可以看到 Generator 总是和 callback 异步回调 结合使用，但其实 Generator 和 callback 根本没有任何关系，它只是通过一些复杂的方式强行将两者产生联系，让 Generator 处理一些异步的操作，所以也应证，**Generator 只是异步编程的一种解决方案**。

##### 本质

其实 Generator的本质是 **暂停【 {<suspended>}】**，只有 Generator 才能让一段程序到指定位置处先暂停，启动，再暂停，再启动这样的流程，而这些都是只有 Generator 才有的特性。

正因为 Generator 暂停的特性使得它能很容易就与异步操作产生联系。因为在处理一些异步操作时，例如：开始读取文件，暂停一下，等着文件读取完，然后再干嘛....，这样的异步操作需求，在通过使用 Generator 的暂停特性后很容易就能产生一些符合此需求的异步操作解决方案，使得 Generator 与 异步操作形影不离。

不过，它们之间各自的本质并没有变化，单线程还是单线程，callback 还是 callback ，这一切都不会因为 Generator 的出现而改变，只不过 Generator 在一些异步编程的场景中能够结合 callback 做出很简洁，强大且适用的解决方案而已。

##### 和 callback 的结合

在之前的Promise 内容中得知，Promise 是利用了 callback 才能实现，而 Generator 也是如此，它也必须利用callback 才能实现。那也就是说，**Promise 与 Generator 都是依靠的 callback 的运用机制才能实现异步操作**。

拿以下代码示例：

```javascript
function* (){
    yield readFileThunk('data1.json') 	// 打印第 1 个文件内容
    
    yield readFileThunk('data2.json') 	// 打印第 1 个文件内容
}
```

从以上代码可以看出，如果 yield 后面绑定的是 thunk函数，thunk函数需要一个 callback 参数作为回调执行业务逻辑，再如果 yield 后面绑定的是 Promise对象，那还是需要一个 callback 回调参数包含 resolve / reject 两个参数作为Promise对象的参数在内部进行异步操作。

因此， **Generator 离不开 callback，Promise 离不开 callback，异步也离不开 callback。**



### async / await 异步语法

async / await 是ES8【2017】中 Generator 编程新出的语法糖。

它的出现取代了 ES6 的 function* / yield 的语法机制。不过原理还是与原来的 yield 语法差不多，只不过是部分写法与运行机制不同，相较于 yield，async 与 await 比较占优势。

也就是说，在ES8中，Generator 的异步操作已经不再使用 function* 来声明 Generator 函数而使用 async 关键字，不再使用 yield 来绑定异步任务，而是用 await 来绑定。

​	async / await 出现的意愿还有一个就是：为了能够让多个异步操作绑定执行的代码更加语义化，逻辑结构简洁，可以**像写同步代码一样去写异步代码**，在 async / await未出现之前，异步操作的代码都是一个个 callback 函数嵌套，可读性与同步代码之间差距很大， 所以async / await 出现就可以尽量实现让异步代码像同步代码一样编写的足够简洁，易读。

#### async 

作用：声明一个 Generator 。类似于 ES6的 function*。不同的是 async  写在 function前面。

```javascript
async function Gen(){...}
```

说明：用 `async` 关键字声明 的函数 **返回值是一个 Promise 对象**，且该 Promise 对象的**结果由 `async`  函数的返回值决定**。

返回值：

- 若 `async`  函数返回的是 非 Promise 类型数据，则 `async` 函数返回的是一个 成功状态 的 Promise，结果为 `async`  函数的返回值
- 若 `async`  函数返回的是 Promise 类型数据，则以该 Promise 为准。
- 若 `async`  函数 `throw`  抛出异常，则返回一个 失败状态 的 Promise，结果为 `throw` 抛出的异常内容。

示例：

```javascript
async function main (){
    return '123';
}

console.log(main());
```

![](js-media/async 函数返回值.png)

#### await

作用：**绑定一个异步任务，通常为一个 Promise 对象，也可以是其他值**。写法和作用与yield 一样

说明：await 关键字，意为 **暂停、等待 **。当编译器检测到 await 关键字之后，不会停留会直接执行下一步的代码，并且会**将 await 后面声明的异步任务推入任务容器队列中进行等待，直到异步任务执行完毕接收到结果**。

```javascript
async function Gen(){
    let data = await new Promise((resolve,reject) => {
        resolve('ok');
    });
    
    console.log(data); //ok
}
```

##### 返回值

- 若 `await`  绑定的是 Promise，则 `await`  关键字提取并返回 Promise 的结果值。
- 若 `await`  绑定的是其他基本值，则直接返回该基本值。

示例：

```javascript
async function main (){
   let r = await new Promise((resolve,reject)=> {
       resolve('ok');
   });

   let q = await '123';
   console.log(r,q); // ok 123
}
```

所以，**await 关键字的作用除了能声明异步任务之外，还可以解析出 异步任务的执行结果**。

##### 注意

- `await`  必须写在 `async`  函数里，但 `async`  函数可以没有 `await`  关键字
- 如果 `await` 绑定的 Promise  失败了，则抛出异常，需通过 `try...catch`  来处理。

#### 特性

**使用 async 关键字语法 声明的函数可以像普通函数一样执行，但返回一个 Promise对象。**

意味着 async 声明的 Generator 函数执行后**可以依照 Promise 对象的用法进行 then() 方法的链式调用**。

```javascript
{
    //async 声明
	async function Gen(){
        //同步代码
		let num = 10
        
        //异步代码
        //await 绑定异步任务
		let data = await (function (){
			console.log('异步任务',num)
		})()
	}
			
    Gen() //直接执行
    
    //进行then() 方法链式调用执行
	Gen().then(success=> {
		console.log(1)
	},err=> {
		console.log(2)
	})
	//异步任务 10
	// 1
}
```

从以上代码可以看出，async / await 的新语法结构内部是结合了 Promise 对象来进行异步的声明与操作。

#### 异常捕获

async / await 不能像Promise 对象那样 显式的使用 `reject` 结合 `throw` 关键字来进行异常抛出，但是 async / await 语法 可以使用 **try{} catch(e){}** 语法来捕获异常。

```javascript
{
	async function Gen(){
		let num = 40
        
        //异常预处理
		try{
			let data = await (function (){
				if(false){
					num += 10
					console.log('num:',num)
				}else {
					throw new Error('Failed for update the num .. ')
				}
			})()
		}catch(e){ // e: throw 抛出的异常对象
			// 捕获 throw 关键字抛出的异常对象 e , 并输出异常信息
			console.log(e)	//Failed for update the num .. 	
		}
	}
				
	Gen()	//执行
}
```



#### 内部特性

async / await 代码：

```javascript
async function Gen(){
		let num = 40
		try{
			let data = await (function (){
				if(false){
					num += 10
					console.log('num:',num)
				}else {
					throw new Error('Failed for update the num .. ')
				}
			})()
		}catch(e){ // e: throw 抛出的异常对象
			// 捕获 throw 关键字抛出的异常对象 e , 并输出异常信息
			console.log(e)	//Failed for update the num .. 
						
		}
    
    	alert(1)
	}
				
Gen()
```

其实在编译器内部，async /  await 在一个大函数体中编写的代码， 会被按照不同的代码特点剖成多个子部分来分别运行。如下：

```javascript
//第一部分：同步代码部分
function Gen_1(){
    let num = 10
}

//第二部分：异步代码部分
function Gen_2(){
    try{
		let data = await (function (){
			if(false){
				num += 10
				console.log('num:',num)
			}else {
				throw new Error('Failed for update the num .. ')
			}
		})()
	}catch(e){ 
		console.log(e)	//Failed for update the num .. 				
	}
}

//第三部分：其余代码
function Gen_3(){
    alert(1)
}
```



####  为什么取代？

之所以为什么在ES8之后，就使用 async / await 新语法取代了 yield 旧语法。主要看一下两者对比：

- 执行方式：
  - 早先的Generator 执行需要使用 Iterator 遍历器【next() 等方法】；
  - 而async 自带 遍历器，可以直接与普通函数直接执行一样，执行 async 声明的函数。
- 语义化：
  - async的语义更加清楚，async 代表异步，await 代表暂停，等待；
  - 而早期Generator 的yield 语法就没那么直接了
- 异步任务类型绑定：
  - 早期的Generator 中 yield后面只能绑定 thunk 函数 或 Promise 对象；
  - 而 async 函数后面可以是Promise 对象或者基本类型的值【会自动转换为 resolve 的Promise对象】
- 返回值：
  - 早期的Generator返回 Iterator 遍历器，需要外部使用 遍历器 结合 next() 方法来逐个遍历异步任务执行并返回执行结果；
  - async 只需要返回Promise 对象，在 async 内部已经做好了遍历器的操作，不需要自己手动的遍历异步任务。相比较于 yield 语法更加简洁，操作更加方便。

#### 示例

**`async/await` 语法的出现最大的特性就在于解决了 `回调地狱` 的问题，使得异步代码可以像同步代码一样编写**。 

##### 读取文件

> 回调形式：
>
> ```javascript
> //回调形式
> fs.readFile('./resource/1.txt',(err,data1)=> {
>  if(err) throw err;
>  fs.readFile('./resource/2.txt',(err,data2)=> {
>      if(err) throw err;
>      fs.readFile('./resource/3.txt',(err,data3)=> {
>          console.log(data1 + data2 + data3);
>      })
>  })
> });
> ```
>
> `async/await`  语法：
>
> ```javascript
> const fs = require('fs');
> const util = require('util');
> const mineReadFile = util.promisify(fs.readFile);
> 
> //async/await 形式
> async function main(){
>  let data1 = await mineReadFile('./resource/1.txt');
>  let data2 = await mineReadFile('./resource/2.txt');
>  let data3 = await mineReadFile('./resource/3.txt');
>  console.log(data1 + data2 + data3);
> }
> main();
> ```

### Decorators 类装饰器

#### 简介

Decorators 类装饰器是ES7的一个提案，目前 Babel 转码器已经支持。

装饰器在编译期间可以对类和属性做出注释和修改，它在Angular2.0 中非常实用，可以用来定义组件，指令以及管道，并且可以与 框架的依赖注入机制配合使用。

从本质上说，类装饰器的最大作用是修改类预定好的方法成员，或者给某个类结构添加一些元数据【静态成员】。

#### 使用前提

​	由于ES6中的类装饰器的语法比较特殊，Decorators 并未标准化，所以很多浏览器都不兼容，因此在使用类装饰器之前，需要某个编译器安装补丁插件转化 Decorators 的代码来解决兼容问题。例如 Babel 编译器。

否则可能会出现以下错误
![在这里插入图片描述](js-media/babel 错误.png)

###### 安装 babel 插件

通常使用 Babel编译器的话，就安装`@babel/plugin-proposal-decorators` 这个补丁插件到项目全局环境中。

```javascript
npm install -D @babel/plugin-proposal-decorators
```

检测是否成功安装在当前项目 的Babel 编译器环境中，可以为Babel编译器使用，可以进入当前项目目录的 `node_modules` 此目录中查看是否有与插件同名的文件夹，如果有则代表已经安装成功在 Babel编译器中了。

为了能够更好的兼容超低版本 的浏览器，也可以为 Babel 编译器安装 `@babel/ployfill` 兼容补丁。

```javascript
npm i @babel/ployfill
```

这个不是插件是补丁，需要在 `node_modules/@babel` 此目录【专门用于存储 Babel 编译器补丁】查看是否有同名的文件夹，有则代表安装成功，可引用。

所需要的两个插件补丁安装成功之后，就需要通过 `.babelrc` 此配置文件为 Babel 编译器配置这两个补丁，扩展 Babel编译器的转码规则。

###### 配置

**配置.babelrc 文件或package.json文件的 babel 字段值（两者二选一，不要都配置，否者会报找到两个配置文件的错）**

- `.babelrc`  ：

```json
{
    //预设配置库，兼容补丁
	'presets':['@babel/preset-env'],	
    //类装饰器兼容插件
	'plugins':[["@babel/plugin-proposal-decorators", { "legacy": true }]]
}
```

注意：

> - ​	Babel 插件补丁命名为 `@babel` 开头的都是配置在 `presets` 属性中，表示为补丁。
> - ​    Babel 插件补丁命名为 `babel-plugin`  开头的都是配置在  `plugins` 属性中，表示为插件。



- 配置 `package.json` 文件的 babel 字段值：

```json
 babel: {
	"plugins": [
	    ["@babel/plugin-proposal-decorators", { "legacy": true }],
	 ]
  }
```

类装饰器兼容编译所需要的插件以及补丁安装配置好之后，即可开始使用。



#### 概念

描述：类装饰器也叫作**注解【依赖注入机制】**。类装饰器只是一种语法糖而已，本质上是一个**函数**。

>​		`	语法糖：也译为糖衣语法，是由英国计算机科学家彼得·约翰·兰达（Peter J. Landin）发明的一个术语，指计算机语言中添加的某种语法，这种语法对语言的功能并没有影响，但是更方便程序员使用。通常来说使用语法糖能够增加程序的可读性，从而减少程序代码出错的机会。它可以给我们带来方便，是一种便捷的写法，编译器会帮我们做转换；而且可以提高开发编码的效率，在性能上也不会带来损失。`



​	**类装饰器使用 【@】 创建类装饰器，使用 function 函数定义装饰器的内容，声明装饰器内容的过程中，就跟声明普通函数一样。**

基本格式：

```javascript
let 装饰器名 = function(){}	//定义装饰器的内容
@装饰器名	//使用
```

作用：通过函数传参的形式专门用于修改某个类的行为，它预先在函数内为类定义一些针对于类属性成员的处理，之后通过特殊语法绑定到类身上之后，在编译期间装饰器内定义的成员处理会视为直接对目标类成员进行处理，达到限制或扩展类的功能，且只能在类的范畴中使用。

>  注意：Decorators 装饰器不能用于函数，因为存在函数提升，类是不会提升的，所以没有这方面的问题。



Decorators 修饰器的最大作用就是提高代码的可复用性，维护性。

装饰器会预先给某些特定的类定义一些属性，功能等，让类如果想要增加这些功能直接引用 Decorators 修饰器即可，不需要为每个类都重新写一遍相同共有的功能，装饰器会在不改变原有类的功能的基础上，增强其功能。

> ​	`这个就好比房子装修【类增强功能】，有几套房子都需要装修，这些房子的装修风格都大同小异【多个类需要增设相同的功能】，这时候就由装修公司来负责这几套房子的装修【创建 Decorators 类装饰器修饰类】，当装修完毕之后，房子主人就可以继续使用自己的房子【类装饰完毕，各自使用】。`

​	从以上特性来看，装饰器的作用很像**继承** 机制，继承机制主要的目的也是为了实现某个功能的扩展。

​		但是相较于通过继承的方式来扩充对象的功能，装饰器显得更加灵活，首先，我们可以动态为类选定某个或多个装饰器，而不用固定继承某个类来实现某个功能点，同时绑定在类身上的装饰器是没有父子级联系的，不会有牵扯，而继承则会出现父子级关系。其次，继承的方式可能导致子类繁多，仅仅为了增加某个单一的功能点，继承就显得多余了。

类装饰器主要能够装饰类的两种成员：静态成员，方法成员。如下：



##### 静态修饰

作用：为目标类增加或修改一些静态成员。

​	静态属性修饰器函数，接收一个 target 参数 ，表示目标类本身，在函数体内部直接对 target 的操作等同于编译期间 JS引擎直接对目标类的操作一致。

​	类装饰器通过定义一个用于修饰静态成员的函数，向函数体内部传入 target 参数【代表目标类】，在声明期间预先为 target 参数修改或增加一些静态成员【相当于后期给目标类修改或增加静态成员】，并将装饰器绑定给目标类。到了预编译期间时，JS引擎会首先解析目标类身上绑定的装饰器，将装饰器函数体内部的成员代码解析为类的成员，并绑定到目标类的身上，由此实现类的装饰。

格式：将创建好的`@decorator`类装饰器定义在类结构体外部，但注意必须要在 `class` 的前面一行。

基本格式

```javascript
let 注解名 = function (target){
    target.xxx = xxx
    // 为target 目标类增加一些元数据【静态成员】
}
@注解名 // 创建装饰器并绑定到类身上
class 类名{}
```

示例：

```javascript
//类装饰器
{
	function typename(target){
		target.hi = 'hello'	//相当于 类.hi = 'hello'
	}
	
	@typename	//绑定类装饰器，为Person类添加元数据【静态成员】
	class Person{}
    
	// hi，Person类的静态成员
	console.log(Person.hi) //hello
}
```

同时，可以为类同时绑定多个装饰器，为类增加更多的功能。

```javascript
{
	//动态设置类属性
	let color = (color)=> {
		//注意：返回的装饰器函数不能使用箭头函数。
		return function (target){
			target.color = color
		}
	}
	
	//固定增加类静态成员属性
	let boxName = function (target){
		target.Name = 'Music Box'
	}
	
	//为类的原型增加某个静态成员,在 类创建实例对象后可用.
	let falg = function (target){
		target.prototype.falg = true
	}
	
	// 一次性为类绑定多个装饰器,增加不同的功能
	@boxName
	@falg
	@color('red')	//通过传参的形式来动态设定装饰器要修饰的类的属性值
	class Moble{}
	
	//创建类实例
	let mo = new Moble()
	
	console.log(Moble.color) //red	[类属性]
	console.log(Moble.Name) //Music Box [类属性]
	console.log(mo.falg)	//true [实例对象属性,基于原型]
}
```



##### 方法修饰

类装饰器除了可以修饰类的静态属性成员之外，还可以修饰类的方法属性成员。

方法成员装饰器函数接收三个参数：target, attrName ,descriptor ，分别表示：

- target：目标类方法的构造器。

- attrName ：目标类的方法名。

- descriptor ：方法属性的属性描述对象，可以以此对方法成员进行一定的权限控制，如可遍历，可更新值等。

格式：方法装饰器定义在类结构体内部，且必须要在装饰的类方法前一行，表示为方法装饰器绑定此类方法。

基本格式：

```javascript
let @方法装饰器名 = function (target,attrName,descriptor){
    	console.log(target)	//方法的构造器函数	{constructor: ƒ, xxx: ƒ}
		console.log(attrName)	// 方法名	xxx()
		console.log(descriptor)	//方法成员属性描述对象	
        // descriptor对象原来的值如下
  		// {
  		//   value: xxx(),
  		//   enumerable: false,
  		//   configurable: true,
  		//   writable: true
  		// };
}
class 类名{
    @方法装饰器名
    方法名(){}	//要被修饰的类方法成员
}
```

其实类方法装饰器内部是借助了 Object.defineProperty() 方法来实现的。

Object.defineProperty() 也传递对象的三个参数分别对应对象自身，属性【方法】名，属性描述对象。所以，其实类方法装饰器内部是借助了此方法来完成对类方法成员的属性描述修改操作的。

```javascript
let writable = function (target,attrName,descriptor){...}

// 类似于
Object.defineProperty(类名, 属性【方法】名, {enumerable: false...【属性描述对象】});
```



###### 示例

单个绑定

```javascript
function Writable(value){
	return function (target,attrName,descriptor){
		descriptor.enumerable = value
		//手动传参设置该方法成员的 enumerable 元属性为 false，不可遍历
	}
}

class Person{
	@Writable(false)
	hi(){
		console.log('hello')
	}
}
let p = new Person()
```

同时，如果想要为同一个类方法成员绑定多个方法装饰器，绑定的多个装饰器会按照声明顺序由上往下进入方法本身绑定，但执行则是按照装饰器的进入顺序，先来的先执行，也就是从下往上。

```javascript
{
	//装饰器1
	function writable(value){
		return function(target,attrName,descript){
			descript.writable = value
		}
	}
	
	//装饰器2
	function attr(id){
		console.log('evaluated', id)
		return (target,attrName,descript)=> { console.log('id',id) }
	}
	
	
	class Book{
		@attr('123')
		@attr('456')
		@writable(false)
		time(){
			console.log('1123')
		}
	}
	
	let b = new Book()
	/**
	 evaluated 123
	 evaluated 456
	 id 456
	 id 123
	 */
}
```

上面代码中。@attr('456')，先进入，但是内层装饰器 @attr('123') 先执行。

除此之外，类装饰器还可以起到注释的作用，也就是让装饰器名趋向**语义化**，让开发人员一看就知道这个方法哪些权限被装饰器禁用了等等。

```javascript
@testable
class Person {
  @readonly	// 只读，不可修改值
  @nonenumerable	//不可遍历
  name() { return `${this.first} ${this.last}` }
}
```

除了注释，装饰器还能用来类型检查。所以，对于类来说，这项功能相当有用。从长期来看，它将是JavaScript代码静态分析的重要工具。



#### core-decorators.js 库

`core-decorators.js `是一个第三方模块库，提供了一些常见的装饰器，通过这些装饰器可以在开发中使用以更好地理解装饰器。

安装：

```javascript
npm i【install】 core-decorators
```



##### **@autobind**

autobind装饰器使得方法中的this对象，绑定原始对象。

```javascript
import { autobind } from 'core-decorators';

class Person {
  @autobind
  getPerson() {
    return this;
  }
}

let person = new Person();
let getPerson = person.getPerson;

getPerson() === person;
// true
```

##### **@readonly**

readonly装饰器使得属性或方法不可写。

```javascript
import { readonly } from 'core-decorators';

class Meal {
  @readonly
  entree = 'steak';
}

var dinner = new Meal();
dinner.entree = 'salmon';
// Cannot assign to read only property 'entree' of [object Object]
```

##### **@override**

override装饰器检查子类的方法，是否正确覆盖了父类的同名方法，如果不正确会报错。

```javascript
import { override } from 'core-decorators';

class Parent {
  speak(first, second) {}
}

class Child extends Parent {
  @override
  speak() {}
  // SyntaxError: Child#speak() does not properly override Parent#speak(first, second)
}

// or

class Child extends Parent {
  @override
  speaks() {}
  // SyntaxError: No descriptor matching Child#speaks() was found on the prototype chain.
  //
  //   Did you mean "speak"?
}
```

##### **@deprecate**

 **(别名@deprecated)**

deprecate或deprecated装饰器在控制台显示一条警告，表示该方法将废除。

```javascript
import { deprecate } from 'core-decorators';

class Person {
  @deprecate
  facepalm() {}

  @deprecate('We stopped facepalming')
  facepalmHard() {}

  @deprecate('We stopped facepalming', { url: 'http://knowyourmeme.com/memes/facepalm' })
  facepalmHarder() {}
}

let person = new Person();

person.facepalm();
// DEPRECATION Person#facepalm: This function will be removed in future versions.

person.facepalmHard();
// DEPRECATION Person#facepalmHard: We stopped facepalming

person.facepalmHarder();
// DEPRECATION Person#facepalmHarder: We stopped facepalming
//
//     See http://knowyourmeme.com/memes/facepalm for more details.
//
```

##### **@suppressWarnings**

suppressWarnings装饰器抑制decorated装饰器导致的console.warn()调用。但是，异步代码发出的调用除外。

```javascript
import { suppressWarnings } from 'core-decorators';

class Person {
  @deprecated
  facepalm() {}

  @suppressWarnings
  facepalmWithoutWarning() {
    this.facepalm();
  }
}

let person = new Person();

person.facepalmWithoutWarning();
// no warning is logged
```



#### 实现自动发布事件

我们可以使用装饰器，使得对象的方法被调用时，自动发出一个事件。

```javascript
import postal from "postal/lib/postal.lodash";

export default function publish(topic, channel) {
  return function(target, name, descriptor) {
    const fn = descriptor.value;

    descriptor.value = function() {
      let value = fn.apply(this, arguments);
      postal.channel(channel || target.channel || "/").publish(topic, value);
    };
  };
}
```

上面代码定义了一个名为publish的装饰器，它通过改写descriptor.value，使得原方法被调用时，会自动发出一个事件。它使用的事件“发布/订阅”库是[Postal.js](https://github.com/postaljs/postal.js)。

它的用法如下。

```javascript
import publish from "path/to/decorators/publish";

class FooComponent {
  @publish("foo.some.message", "component")
  someMethod() {
    return {
      my: "data"
    };
  }
  @publish("foo.some.other")
  anotherMethod() {
    // ...
  }
}
```

以后，只要调用someMethod或者anotherMethod，就会自动发出一个事件。

```javascript
let foo = new FooComponent();

foo.someMethod() // 在"component"频道发布"foo.some.message"事件，附带的数据是{ my: "data" }
foo.anotherMethod() // 在"/"频道发布"foo.some.other"事件，不附带数据
```



#### 实现Mixin 模式

在装饰器的基础上，可以实现Mixin模式。所谓Mixin模式，就是对象继承的一种替代方案，中文译为“混入”（mix in），意为在一个对象之中混入另外一个对象的方法。

请看下面的例子。

```javascript
const Foo = {
  foo() { console.log('foo') }
};

class MyClass {}

Object.assign(MyClass.prototype, Foo);

let obj = new MyClass();
obj.foo() // 'foo'
```

上面代码之中，对象Foo有一个foo方法，通过Object.assign方法，可以将foo方法“混入”MyClass类，导致MyClass的实例obj对象都具有foo方法。这就是“混入”模式的一个简单实现。

下面，我们部署一个通用脚本mixins.js，将mixin写成一个装饰器。

```javascript
export function mixins(...list) {
  return function (target) {
    Object.assign(target.prototype, ...list);
  };
}
```

然后，就可以使用上面这个装饰器，为类“混入”各种方法。

```javascript
import { mixins } from './mixins';

const Foo = {
  foo() { console.log('foo') }
};

@mixins(Foo)
class MyClass {}

let obj = new MyClass();
obj.foo() // "foo"
```

通过mixins这个装饰器，实现了在MyClass类上面“混入”Foo对象的foo方法。

不过，上面的方法会改写MyClass类的prototype对象，如果不喜欢这一点，也可以通过类的继承实现mixin。

```javascript
class MyClass extends MyBaseClass {
  /* ... */
}
```

上面代码中，MyClass继承了MyBaseClass。如果我们想在MyClass里面“混入”一个foo方法，一个办法是在MyClass和MyBaseClass之间插入一个混入类，这个类具有foo方法，并且继承了MyBaseClass的所有方法，然后MyClass再继承这个类。

```javascript
let MyMixin = (superclass) => class extends superclass {
  foo() {
    console.log('foo from MyMixin');
  }
};
```

上面代码中，MyMixin是一个混入类生成器，接受superclass作为参数，然后返回一个继承superclass的子类，该子类包含一个foo方法。

接着，目标类再去继承这个混入类，就达到了“混入”foo方法的目的。

```javascript
class MyClass extends MyMixin(MyBaseClass) {
  /* ... */
}

let c = new MyClass();
c.foo(); // "foo from MyMixin"
```

如果需要“混入”多个方法，就生成多个混入类。

```javascript
class MyClass extends Mixin1(Mixin2(MyBaseClass)) {
  /* ... */
}
```

这种写法的一个好处，是可以调用super，因此可以避免在“混入”过程中覆盖父类的同名方法。

```javascript
let Mixin1 = (superclass) => class extends superclass {
  foo() {
    console.log('foo from Mixin1');
    if (super.foo) super.foo();
  }
};

let Mixin2 = (superclass) => class extends superclass {
  foo() {
    console.log('foo from Mixin2');
    if (super.foo) super.foo();
  }
};

class S {
  foo() {
    console.log('foo from S');
  }
}

class C extends Mixin1(Mixin2(S)) {
  foo() {
    console.log('foo from C');
    super.foo();
  }
}
```

上面代码中，每一次混入发生时，都调用了父类的super.foo方法，导致父类的同名方法没有被覆盖，行为被保留了下来。

```javascript
new C().foo()
// foo from C
// foo from Mixin1
// foo from Mixin2
// foo from S
```



#### 实现Trait 模式

Trait也是一种装饰器，效果与Mixin类似，但是提供更多功能，比如防止同名方法的冲突、排除混入某些方法、为混入的方法起别名等等。

下面采用[traits-decorator](https://github.com/CocktailJS/traits-decorator)这个第三方模块作为例子。这个模块提供的traits装饰器，不仅可以接受对象，还可以接受ES6类作为参数。

```javascript
import { traits } from 'traits-decorator';

class TFoo {
  foo() { console.log('foo') }
}

const TBar = {
  bar() { console.log('bar') }
};

@traits(TFoo, TBar)
class MyClass { }

let obj = new MyClass();
obj.foo() // foo
obj.bar() // bar
```

上面代码中，通过traits装饰器，在MyClass类上面“混入”了TFoo类的foo方法和TBar对象的bar方法。

Trait不允许“混入”同名方法。

```javascript
import { traits } from 'traits-decorator';

class TFoo {
  foo() { console.log('foo') }
}

const TBar = {
  bar() { console.log('bar') },
  foo() { console.log('foo') }
};

@traits(TFoo, TBar)
class MyClass { }
// 报错
// throw new Error('Method named: ' + methodName + ' is defined twice.');
//        ^
// Error: Method named: foo is defined twice.
```

上面代码中，TFoo和TBar都有foo方法，结果traits装饰器报错。

一种解决方法是排除TBar的foo方法。

```javascript
import { traits, excludes } from 'traits-decorator';

class TFoo {
  foo() { console.log('foo') }
}

const TBar = {
  bar() { console.log('bar') },
  foo() { console.log('foo') }
};

@traits(TFoo, TBar::excludes('foo'))
class MyClass { }

let obj = new MyClass();
obj.foo() // foo
obj.bar() // bar
```

上面代码使用绑定运算符（::）在TBar上排除foo方法，混入时就不会报错了。

另一种方法是为TBar的foo方法起一个别名。

```javascript
import { traits, alias } from 'traits-decorator';

class TFoo {
  foo() { console.log('foo') }
}

const TBar = {
  bar() { console.log('bar') },
  foo() { console.log('foo') }
};

@traits(TFoo, TBar::alias({foo: 'aliasFoo'}))
class MyClass { }

let obj = new MyClass();
obj.foo() // foo
obj.aliasFoo() // foo
obj.bar() // bar
```

上面代码为TBar的foo方法起了别名aliasFoo，于是MyClass也可以混入TBar的foo方法了。

alias和excludes方法，可以结合起来使用。

```javascript
@traits(TExample::excludes('foo','bar')::alias({baz:'exampleBaz'}))
class MyClass {}
```

上面代码排除了TExample的foo方法和bar方法，为baz方法起了别名exampleBaz。

as方法则为上面的代码提供了另一种写法。

```javascript
@traits(TExample::as({excludes:['foo', 'bar'], alias: {baz: 'exampleBaz'}}))
class MyClass {}
```

### 面向对象

##### 语言的发展简史

最早期的时候，还没有出现什么语言之类的，大多数都是直接操作硬件相关的东西，没有一点编程概念。

那时候最基本的**机器语言**就是` 0 1  `之间组合使用来完成一些需要控制硬件的二进制字节编程； 

之后，由于大量的 `0 1` 组合起来语言过于晦涩，一般人压根看不懂，就出现了**汇编语言**，汇编语言指的是通过一些看得懂的英文单词或字母来代表一堆`0 1`之间的二进制字节数据与控制，但是这样也并没有太大的改变。

之后便出现了一些**低级语言**，低级语言指的是直接操作计算机底层硬件设备的语言，例如C++。低级语言最大的特点就是以**面向过程【函数】**的形式来开发一些软件，内部直接以函数为单位编写开发过程，每个函数都是直接操作计算机底层的代码，很多例如内存操控，硬件操控的过程以及其中的很多细节都是由自己实现的，这就造成了如果要开发一个比较大型的软件程序，所有的事情和细节都是自己做，就会显得特别的繁琐，开发效率不高，而有时候为了提高开发效率就得需要用到别人开发并封装好的库，插件等为自己使用在编程中，虽然低级语言也能有一定的封装概念，但是以函数单位来封装实现过程，看不出函数之间的直接联系性，会导致整个库太乱，没有统一性。

于是，后来便出现了 **高级语言**，高级语言都是以**面向对象**的形式开发的，它不直接跟计算机底层打交道，提供给开发人员使用是已经封装好了的对象 API，在对象API 内部语言自己已经实现了操作底层的过程与细节，不需要开发者自己想计算机底层的实现细节，而是由语言自己来代劳。例如：Java，Python，JavaScript等等。

​		面向对象最大的特性就在于**封装** ，面向对象可以把一些针对于同一件事物的处理，例如函数，数据等作出统一的封装，将其统一归纳到一个对象当中，外部直接使用这个对象即可针对于某种事物的处理，例如，处理数组，直接使用 Array，处理时间，直接使用 Date() 对象。这些对象都是封装了针对于数组、时间等事物的操作所需要的属性，API方法等。

当多个对象组合在一起共同实现同一个事物功能的时候，就叫做**模块系统**，模块最主要的作用就是应用于一个大一点的程序功能开发。也就是说，当程序中需要实现一个大一点的功能交互，这时候一个对象往往是实现不了的，即使实现了也会使得这个对象很臃肿，耦合度太高，不好维护，于是便将实现一个大功能的过程拆分成多个小功能，分别使用多个对象来实现并封装这拆分后的多个小功能，并最终统一组合起来，形成模块。

再往后，多个模块组成在一起，统一用于大型应用程序开发时，这叫做**框架**。框架是基于很多个模块组成的，其中每个模块都面向不同的功能实现及处理，开发者只需要按照框架给出的模块使用方案就能应对大多数功能开发。从而使用框架，架构一整个应用程序项目的开发过程。

最后，便是系统接口【API】，例如，百度地图的实现API等，开发者只需要引入并按照API给出的规范调用即可，不需要管API中的实现过程。

>  机器语言->汇编语言-> 低级语言【面向过程】->高级语言【面向对象】->模块系统-> 框架->系统接口【API】

#### ES5的面向对象

在ES6出现之前，其实JavaScript并不算是一个真正的面向对象的语言，可以说它是一个半面向对象，伪面向对象的语言。主要原因如下：

- 1、**没有明确的类概念，没有统一的写法**。JavaScript 是以函数作为类构建实例对象的，也就是说 函数就是类，且JavaScript 还是一个基于原型的语言，所以原型也算是某个事物对象的类。例如：

  - ```javascript
    function Foo(){}
    var foo = new Foo();
    通过 函数的形式来构造函数对象，它既是类，又是构造函数。
    Foo.prototype 是Foo的原型。它可以像类一样定义Foo类的实例方法与实现Foo类的继承机制。
    ```

  - 以上两种都可以创建一个对象。像 var obj = new Object() 它只是Object类的实例对象而已，并不算做是类，Object类也是 function Object(){} 来构建的。

- 2、**方法独立于类之外定义**，在JavaScript中，类实例方法的写法有多种，且可以直接通过原型在外部为类添加实例方法。例如：

  - ```javascript
    function Person(){
    	this.name = name
        //实例方法在 Person类内部声明【不怎么正规】
    	this.age = function (){
    		console.log('age')
    	}
    }
    
    //实例方法独立于 Person类外部声明。【正规写法】
    Person.prototype.show = function(){
    	console.log('show')
    }
    				
    let p = new Person()
    p.age() //age
    p.show() //show
    ```

  - 以上写法中，使用 prototype 原型来为类定义实例方法，虽然是面向原型的规范写法，但是不统一。

由于开发规范不统一，在需要用到别人的库，接口之类的，就会出现统一规范问题。虽然都是基于原型的面向对象编程，但是基于原型的面向对象编程有两种甚至以上的写法可以创建一个对象以及定义实例方法。

为此，ES6提出了类的统一概念。使用统一写法来定义与使用类。

说白了，基于原型的缺点就是开发规范不统一，基于类的则可以实现统一开发规范。

#### 类

ES6为加强 **模块化编程**的设计思想，引入了 `类`的概念。JavaScript 实现 类 的概念没有TypeScript 好。

在ES6出现之前，JavaScript 是基于原型的面向对象编程语言。

而现在，JavaScript 即是基于类，也是基于原型的面向对象编程语言。

##### 概念

​	类指的是 某个事物的分类，在现实生活中表示一个物品的种类分布，例如：冰箱是一个电器类的物品。

​	类通过抽取出多个事物之间拥有共同特性的部分组成一个模糊化的大致分类【顶层类】，又根据每个事物之间的不同点，设定此大类下的多个子类，它可以有很多子类来继承它原有的共同特性，同时，多个子类又会根据它们各自的不同点扩展它们自身的功能，类体系从而逐渐庞大，功能分布丰富，明确。依次类推组成一个事物的分类体系，来声明这些类的作用以及描述。

​	类 在程序当中，非常适合模块化编程。因为类是一个独立的事物，就好比一个个独立的模块，它们之间相互分离，互不影响，有各自的任务以及功能，但是因为继承关系，每个模块之间都会有一定的联系，从而实现高内聚，低耦合的思想概念。

###### 基本格式

类的 定义通过 `class` 关键字来完成。

```javascript
class 类名{
    ..类成员
}
```

##### 构造器

构造器是一个函数，是类专门用于创建**实例对象**的一种语法，使用 `constructor` 关键字定义。

同时，根据构造器函数参数的设定，构造器也分为无参构造与有参构造

###### 无参构造

无参构造指的是 类的构造器函数不需要传参，类默认是空成员。

```javascript
{
	class Perspn {
		constructor(){}
	}
				
	let p = new Perspn()
	console.log(p)	//Perspn {}
}
```



###### 有参构造

有参构造指的是 类的构造器函数需要传入一定的参数列表，传入的这些参数都会作为构造函数创建的实例对象

的成员属性。在设定构造器函数参数的同时，可以为参数分别定义默认值【可选】，如果在创建实例对象时，不传参，那么这些默认值就会作为该实例对象的成员属性。

**注意：一个类只能创建一个显式构造器函数，不可创建一个无参构造，一个有参构造。**

此外，在构造器函数体中设定属性，为避免发生 this 指向冲突，必须有 `this` 指向属性。

```javascript
{
	class Perspn {
		constructor(name = 'huangkaijun',age = 12,address= '湖南省郴州市'){
			this.name = name
			this.age = age 
			this.address = address
		}
	}
				
	let p = new Perspn()
	console.log(p)	//Perspn {name: "huangkaijun", age: 12, address: "湖南省郴州市"}
    
    let ps = new Person('黄开军',19,'湖南省郴州市')
    console.log(ps)	//Perspn {name: "huangkaijun", age: 12, address: "湖南省郴州市"}
}
```

如果使用 【....】扩展运算符设定参数列表，那么最终会返回一个数组作为该实例对象的成员。

```javascript
{
	class Person{
		constructor(name,age,...args){
			this.name = name
			this.age = age 
			this.args = args
		}
	}
				
let jack = new Person('jack',18,'湖南省郴州市嘉禾县','湖南软件职业学院','男','湖南省湘潭市雨湖区')
	console.log(jack)
	/*
	 age: 18
	 args: (4) ["湖南省郴州市嘉禾县", "湖南软件职业学院", "男", "湖南省湘潭市雨湖区"]
	name: "jack"
	 * */
}
```



##### 实例对象

​	类 是一种广泛性的概念，它需要有一个实体来实现它的基本概念组成，从而借助这实体做很多事情，这个实体就叫做实例对象。指的是 类的实例。同时，每个实体又因为环境，属性等各种因素而互不相同，每个实例对象之间都有自己的隐私属性，且它们之间互不联系，只有同一个概念，它们是归属于某个类的。

实例对象可以说就是类的表现形式，多个实例之间互不相同，互不影响。

​	就好比人，是一个分类，什么样的东西被称作人：有头，身体，手脚，会说话，高智商等等特性加起来统称为人这一概念，但是世界上有很多拥有这种特征的人，它们虽然属于一个分类，但是因为一些细微的差异，例如肤色，身高，五官，胖瘦等等差别，它们互相之间又不相同。

```javascript
{
    //类
	class Person{
		constructor(name,age,...args){
			this.name = name
			this.age = age 
			this.args = args
		}
	}
				
    // 实例对象		构造器
	let jack = new Person('jack',18,'湖南省郴州市嘉禾县','湖南软件职业学院','男','湖南省湘潭市雨湖区')
	
	let mongo = new Person('mongo',18,'湖南省郴州市北湖区','湖南软件职业学院','男','湖南省湘潭市雨湖区')

	let nodes = new Person('nodes',18,'湖南省永州市蓝山县','湖南软件职业学院','男','湖南省湘潭市雨湖区')
	
}
```



##### 继承 extends

###### 概念

​	一个大类，要分成多个小类，首先必须小类要拥有大类的基础特性，小类再由自己发挥扩展自己的特性。而大类与小类之间的关系就叫做**父子类**。父类指的是大类，所有子类的基础特性都是来自于父类，就像儿子的基因的来自于爸爸的。而父子类之间实现关系，就得通过**继承**来完成，继承使用 `extends`  关键字来实现。

继承指的是 某个类继承另外一个类，那么他们之间的关系就是父子类关系，子类实现父类，拥有父类所有的非私有成员，并且子类还可以扩展自己的成员。一般都是小类继承大类。

ES6 基于类的继承方式是固定的使用 `extends`，而ES5 基于原型的基础方式却有三种不等【原型链继承，call() 构造函数继承，组合继承】。

###### 基本格式

```javascript
class 父类名 {
    
}

class 子类名 extends 父类名{
    constructor(){}
}
```

继承了父类的子类拥有父类的所有非私有成员，这样由子类构建的实例对象同时拥有父类与子类两者的属性。

```javascript
{
	class Parent{
		constructor(gene= 'parent'){
			this.gene = gene
		}
	}
				
	class Child extends Parent{} //引用父类构造函数的参数作为实例对象的成员属性
				
	let child = new Child()
	console.log(child) 	Child {gene: "huangkaijun"}
}
```

##### 构造器 / super()

如果父类的构造器参数列表设定了默认值，那么子类在构建实例对象时，且没有设定自己的构造器时，会引用父类的构造器参数值作为实例对象的属性成员。

但是如果子类也为构造器定义了构造器，在创建子类实例对象的时候，会与父类的构造器起冲突。

这时候就必须使用 `super()` 函数来区分开父类与子类的构造器。

super() 函数：代表着父类的构造器函数，如果父类构造器有参数，那么super()也要给其设定参数，在子类设定了自己的构造器时，默认会隐式调用 super() 函数来执行父类的构造器。

此外，super() 必须放在子类构造器函数体的第一行，否则会报错。

如果子类与父类的构造器有同名参数，那么优先使用子类的形参作为实例对象的属性成员。

```javascript
{
	class Parent{
		constructor(name= 'huangkaijun'){
			this.name = name  
		}
	}
				
	class  Child extends Parent{
		constructor(name = 'hhh'){ //父类与子类构造器有同名参数，默认优先使用子类的参数值。
			super(name) // 必须写在第一行，指向父类构造器函数。
			this.name = name  //必须有 this 指向，避免发生当前环境上下文的 this指向冲突
		}
	}
				
	let person = new Child('黄开军')
	console.log(person)	//{name: "黄开军"}
}
```



##### getter/setter

为了保护类成员的隐私性，ES6为类提供了 getter/setter 概念。

  getter/setter 指的是类对外提供的两个属性，外部可以通过调用这两个属性来操作某个实例对象中的某个属性做出针对性读取与 设置操作。

getter 使用 `get `关键字， setter 使用 `set` 关键字，两者使用对应的关键字来定义其是 getter 与 setter。

最终格式：如： get  属性名(){...} ，getter ，setter 的。可以看出，它们的命名格式很像函数，但它们不是函数！它们是属性，外部可以通过 obj.get 属性名  来调用它们并产生对应的功能。

同时，由于它们是被当做属性调用的，所以 getter/setter 两个属性名的命名很强调语义化！它们命名规范必须遵守 `get属性名 / set属性名` 规范，属性名必须与已有的成员属性同名，代表设置/获取的 是哪个成员属性的值。

###### 基本格式

```javascript
{
	class Person{
		constructor(name = 'huang'){
			this.name = name
		}
		get getName(){
			return  this.name
		}
		set setName(value){
			this.name = value 
		}
	}
				
	let person = new Person('黄开军')
	console.log(person.getName) //黄开军
    
	person.setName = '火凤凰..'
	console.log(person.getName)	//火凤凰..
}
```

##### 公有/私有属性

公有属性：可被外部任意访问，直接书写即可。

私有属性：不可被外部访问，只能内部暴露，使用 `#`  作为前缀命名。

示例：

```javascript
class Person {
    name; // 公有属性
    #age; // 私有属性
    #weight; // 私有属性
    constructor(name = 'huang',age = 16,weight = 62){
        this.name = name;
        this.#age = age;
        this.#weight = weight;
    }
	//暴露私有属性
	intro(){
        console.log(this.name);
        console.log(this.#age);
        console.log(this.#weight);
    }
}

const man = new Person();
man.intor();
// huang  16 62
```



##### 静态成员

​	静态成员指的是**类成员**，在内存中，类的静态成员都放置 在**静态共享区**，所有该类的实例对象都共享同一个静态成员，可以对此静态成员操作。但是是**由类直接调用**，而不是实例对象。**静态成员专属于类，它不由实例对象掌控，而是由类本身自己掌控，所以也叫类成员。**

​	就好比爸爸【父类】有一把门的钥匙【静态成员】，但这个钥匙是唯一的【唯一】，爸爸的儿子们都可以使用打开那个门【共享】，但是儿子们也只能是使用这把钥匙，它归根底是爸爸的财产【专属于类的成员，由类自身掌控】。

**静态成员使用 `static` 关键字定义**。

###### 静态方法

静态方法的定义 `static 方法名(){}`

```javascript
{
	//类
	class Person{
		constructor(name = '黄开军'){
			this.name= name 
		}
		static hi(){
			console.log('Hello World！！！')
		}
	}
				
	Person.hi()	//Hello World！！！
	Person.age = 123 // 直接定义静态成员，简单的一批
				
	console.log(Person.age)	//123
}
```

**注意：ES6还没有实现静态属性的概念，只是ES7的提案。**

​	因为JavaScript 不像强类型语言一样声明一个事物必须先有类，对象才能在对象中定义成员，JavaScript是直接使用 类.属性名 就可以为类定义一个属性，极其简单。如下：

```javascript
Person.age = 123 // 直接定义静态成员，简单的一批
```



#### 基于类与基于原型 区别

##### 基于 prototype 原型

定义类：

```javascript
function Person(){
    //即是类，也是构造函数
}
```

往类身上添加实例方法：

```javascript
Person.prototype.show = function(){}
//往Person类的原型空间中添加 show 实例方法，会被Person类创建的实例对象继承取用。
```

继承：

- 一、原型链继承：

```javascript
function Person(){
    // 父类
}
function Worker(){
    //子类
}

Worker.prototype = new Person()	//将Worker子类的原型空间指向 Person类
Worker.prototype.constructor = Person
//将Worker 子类的原型空间的构造器指向Person父类，让Worker 子类的原型空间继承Person父类的原型空间。
```

- 二、call() 方法的构造函数继承【call() 方法是Function 原型的方法，用于两者之间继承】：

```javascript
function Worker(){
    Person.call(this,...args) //Worker类 继承 Person类
}
```

- 三、组合继承：【原型链继承于call() 方法继承一起使用】

```javascript
function Person(name,age){//父类
    this.name = name
    this.age = age
}

function Worker(name,age,work){//子类
    Person.call(this,name,age) //继承Person父类已有的 name 和 age 属性。
}

//在原型空间中继承
Worker.prototype = new Person()
Worker.prototype.constructor = Person
```

类创建实例对象：

```javascript
var  p = new Person()
```

缺点：操作过程繁琐，多个写法不统一。



##### 基于 class 类

定义类：

```javascript
class Person{
    constructor(){} //显式构造函数
}
```

往类身上添加实例方法：

```javascript
class Person{
    constructor(){}
    
    //实例方法
    getName(){
        
    }
}
```

继承：

```javascript
class Worker extends Person(){
    constructor(){
        super() //继承父类属性
    }
}
```

类创建实例对象：

```javascript
let worker = new Worker()
```

优点：操作过程简洁，规范统一。



#### 基于类 VS 基于原型的语言

###### 概念

基于类的面向对象编程语言，比如 C# 和 Java，是构建在两个不同实体的概念之上的： 即 类 和 实例。

> 类【class】：定义了所有用于具有某一组特征对象的属性(可以将 Java 中的方法和变量以及 C#的成员都视为属性)。类是抽象的事物，而不是其所描述的全部对象中的任何特定的个体。例如 Empolyee 类可以用来表示所有雇员 这一事物特征的集合。

> 实例【instance】：类的实例化体现；或者说，是类的一个成员。例如，Victoria 是 Employee 类的一个实例，表示一个特定的雇员个体。实例具有和其父类完全一致的属性，继承于父类。

基于原型的语言【如 JavaScript】并不存在这种区别：它只有对象。基于原型的语言具有所谓 原型对象【prototype object】的概念。原型对象可以作为一个模板，新对象可以从中获取原始的属性。任何对象都可以指定其自身的属性，既可以是创建时，也可以是运行时创建。而且，任何对象都可以作为另一个对象的原型【prototype】，从而允许后者共享前者的属性。综合来说就是，原型不是一个固定的个体，所有对象都可以是别人的原型，它可以在对象创建中指定，也可以在对象创建完成，对象运行时，为其指定原型。

###### 定义类

在基于类的语言中，需要一个特定的**类定义符【class】**定义类。在定义类时，允许定义特殊的方法，成为构造器【constructor】，来创建类的实例。在构造器方法中，可以指定实例的属性的初始值以及一些其他的操作。最终可以通过 new 操作符结合 constructor 构造器方法来创建类的实例。

```java
class Employee{//Employee 类
    constructor(name,age){//Employee 类的构造器函数
        this.name = name
        this.age = age
        //Employee 类实例对象的共有属性
    } 
    hello(){..} //Employee 类实例对象的共有方法
}

let employ =  new Employee('jack',19) //创建Employee 的实例对象
```



JavaScript 也遵循类似的模型，但却不同于基于类的语言。在JavaScript中只需要定义构造函数来创建具有一组特定的初始属性和属性值的对象。任何 function 函数都可以作为构造器， 另一个方面说，  function 函数自己本身 就是 constructor 构造函数。最终它也可以通过 new 操作符和 function 构造函数来创建新对象。

```javascript
function Employee(name,age){ //即是Employee类，也是Employee类的构造函数
    this.name = name 
    this.age = age
    //Employee类实例对象的共有属性
}

Employee.prototype.hello = function (){...} //Employee 类实例对象的共有方法，继承于原型空间

let employee = new Employee('jack',19) 	//创建 Employee 类的实例对象
```



###### 子类和继承

基于类的语言是通过对类的定义来创建类的层级结构的。在类定义中，可以指定新的类是一个现存的类的**子类**。子类将继承父类的全部属性，并可以添加新的属性或者修改继承的属性。例如 假设 Employee 类 只有 name 和 age 属性，而 Manager 是 Employee 类的子类并自行添加了 reports 属性。这是 Manager 子类自己的实例将有 name、age 和 reports 三个属性。

```java
class Employee{
    constructor(name,age){
        this.name = name
        this.age = age
    }
}

class Manager extends Employee{
    constructor(name,age,reports){
        super(name,age) // 继承父类的 name、 age 属性
        this.reports = reports //自己的 reports 属性
    }
}
```



JavaScript 通过将 **构造器函数 与 原型对象相关联的方式来实现继承**。这样，可以创建一个完全一样的 Employee-- Manager 示例。不过这过程中会使用略微不同的术语。首先，定义 Employee 构造器函数，指定 name 和 age 属性；然后，定义 Manager 构造器函数，指定 reports 属性。最后，将一个新的 Employee **类实例对象** 赋值给Manager 类的 prototype 原型属性，**基于原型的类实例对象都是从原型空间中继承属性的，相当于是将Manager 类的原型空间存储 Employee 对象**。这样，当创建一个新的 Manager 对象时，它将从原型空间中存储的 Employee 对象中继承 name 、age 属性。

**基于原型的 function 关键字，没有 new 的时候是普通函数，可以直接执行其中的逻辑代码，new 了之后即创建 function 定义的类实例对象。**

```javascript
function Employee(name,age){
    this.name = name
    this.age = age
}

function Manager(name,age,reports){
    this.name = name
    this.age = age
    this.reports = reports
}

Manager.prototype = new Employee('jack',19)
//Manager 的 prototype 原型空间中存着 Employee 对象，Manager 的实例对象从自己的原型空间中找到 Employee 对象，并从中获取 name 、 age 属性。
Manager.prototype.constructor = Employee
//Manager 的 prototype 原型空间的 constructor 构造器指向 Employee类，代表 Manager 的原型空间是由 Employee 构造函数构建的，从而Manager 实例对象可以通过 __proto__ 属性向上寻找 Employee的原型空间并在其中查找与继承 Employee 构造函数的属性，明确继承关系。
```

###### 两者比较

基于类【Java】 和 基于原型【JavaScript 】的对象系统的比较。

| 基于类的（Java）                                             | 基于原型的（JavaScript）                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 类和实例是不同的事物                                         | 所有对象均为实例                                             |
| 通过类定义符`class`来定义类；通过【无参/有参】构造器方法来实例化类 | 通过 `function `构造器函数来定义和创建一组对象               |
| 通过 new 操作符创建单个对象                                  | 相同。                                                       |
| 通过类定义来定义现存类的子类，从而构建对象的层次结构         | 指定一个对象作为原型且与构造函数一起构建对象的层次结构       |
| 遵循类链继承属性                                             | 遵循原型链继承属性                                           |
| 类定义指定类的所有实例的所有属性。无法在运行时动态添加属性。 | 构造器函数后原型指定初始的属性集。允许动态地向单个对象或整个对象集添加或移除属性。 |



### 模块化设计

#### 简述

​	在当今的网页开发中，网页越来越像桌面程序，需要一个团队分工协作，进度管理，单元测试等...开发者也不得不使用软件工程的方法，管理网页的业务逻辑。

​	JavaScript 的模块化编程设计，也成为了一个迫切的需求。理想情况下，开发者只需要实现核心的业务逻辑，其他都可以加载到别人已经写好的模块。

​	但是，ES5的 JavaScript 并不是一个模块化编程语言，它不支持 类概念，所以难以实现 模块化编程。好在，ES6已经正式加强 JavaScript 对于 类概念 和 模块化设计。

​	【类似于 TypeScript ：一个基于 ES6规范的 超集语言，实现了ES6的绝大部分规范，由其是 类 和 模块化 相关的概念规范，TypeScript 也正在向强类型语言发展】

#### 概念

​	所谓的模块化设计，指的是 将每个解决了问题或实现某种功能的一块代码，使用作用域概念将其封装到某个域当中存储并对外提供接口以便使用，是一块独立性很强的代码，这样做的目的是防止全局变量污染，如果不采用模块化设计的话，那么所有函数，变量都创建在全局作用域中，难免造成变量命名冲突，内存耗能过高，变量相互污染等问题，这样好类似于Java等强类型语言的 类模块化设计【使用类实现并封装一个功能】。

​	简单来说，模块就是实现特性功能的一组方法。

​	ES6的 模块化设计规范叫做 **ESM【ECMAScript Module 】规范**。

​	ESM规范的性能比 CMD，AMD等规范强【因为 ESM 是官方的】。

#### ES5的模块化设计

##### 一、原始写法

只要将不同的函数【包含变量，方法等内容】简单地放在一起，就算是一个模块

```javascript
function m1 (){
    ...
}
function m2 (){
    ...
}
```

以上的 m1() 和 m2()  函数，两个函数实现某个特定功能，组成一个模块，使用的时候，直接调用就行了。

缺点：由于建立在全局作用域中，“污染” 了全局变量，无法保证不与其他模块发生变量名冲突，而且实现了功能模块的两个函数成员之间也看不出直接关系。



##### 二、对象写法

为了解决 "全局变量污染" 的问题，可以把一个模块封装到一个对象中，所有的模块组成成员【函数，变量】都放在这个对象里面。

```javascript
var model = new Object ({
    _conut : 0,
    foo : function (){
        //...
    },
    foo2 : function (count){
    	_count ++ ;
    	return _count;
	}
})
```

上面的 foo() 和 foo2() 函数，都封装在了 model 对象里，这个对象就被视为是一个模块，使用的时候，就是调动这个对象中的某个属性。

```javascript
model.foo()
```

但是，对象写法容易暴露内部成员，内部状态容易被外部改写。比如：外部代码可以直接改变内部计数器的值。

```javascript
model._count = 5
```



##### 三、自执行函数写法

使用 IIFE【自执行函数】，可以达到不暴露内部成员的目的。

使用自执行函数封装变量，方法，当想要用这个功能模块时，直接只需用 model() ，返回一个对象。

​	这个对象中包含自执行函数编写的模块的内部成员，但是这只是一个创建了另一个内存存储的对象，这个对象只是拥有了自执行函数模块中的成员值，并不直接关联到自执行函数模块中的内部成员，所以外部无法通过此对象直接对自执行函数模块中的内部成员进行修改值。

```javascript
var model = (function (){
   var _count = 0
   
   var foo = function (){
       
   }
   
   var foo2 = function (){
       
   }
   
   return {
       foo : foo,
       foo2 : foo2
   }
    
})()
```

使用上面的写法，外部代码无法直接对内部的 _count 变量操作。

```javascript
console.info(model._count) //undefined
```

而自执行函数也是 JavaScript 常用的功能模块基本写法。【就像很多框架，都是以自执行函数来完成对功能模块的封装以及定义】



##### 四、放大模式

如果一个模块很大，必须分成几个部分，或者一个模块必须继承另一个部分来实现剩余的功能，这时，就有必要采用 ”放大模式“。

放大模式指的是，自执行函数内部实现对 功能模块的加载存储到一个对象中，并对外提供接口返回这个对象。外部接收这个对象，这个对象经过了某个自执行函数的加载洗礼，自身存储了很多新的方法。这个对象就代表着那个自执行函数模块。

```javascript
var model1 = (function (mod){
    
    mod.count = 0
    
    mod.foo = function (){
        //..
    }
    
    return mod
})(model1)
```

使用：

```javascript
var model2 = model1(model2)
// 为model2 对象添加了一个 foo() 函数

console.log(model2.foo()) //function foo(){....}

由此，如果使用了多个接口模块，那么一个对象可以通过这些接口模块，来完成所有模块功能的添加一个定义。
```

上面的代码为 model1 模块添加了一个新方法 foo()，然后返回给新的 model2 模块。



##### 五、宽放大模式

在浏览器环境中，模块的各个部分可能来自于网上获取，有时无法知道哪个部分会先加载。如果采用上一步的写法，则有可能第一个执行的部分会加载一个空对象，这时候就要采用 “宽放大模式”。

```javascript
var model1 = (function (mod){
    //...
    return mod
})(window.model1 || {})
```

与 “放大模式” 相比，“宽放大模式” 的参数可以是空对象，这样避免了有时发生参数的空指针错误。



##### 六、输入全局变量

独立性是模块的重要特点。模块内部最好不要与程序的其他部分直接交互。

为了在模块内部调用全局变量，必须要对外提供参数列表，显式地将其他全局变量输入模块中。

```javascript
var model1 = (fucntion ($,YAHOO){
              
     //...
              
})(jQuery,YUI)
```

上面的mode1 模块需要使用 jQuery库 和 YUI库，就把两个库【看做是两个模块】当做参数输入进 model1 模块中。这样做除了能保证模块之间的独立性，还是得模块之间的依赖关系变得明显。

虽然ES5的也可以实现一定的模块化设计，但是由于ES5 本身不支持模块化语法，因此ES5 很难实现多个模块的定义与使用维护。为此，ES6 推出了模块化语法，配合同时推出的类概念来实现JavaScript 应用程序的模块化编程设计。

#### 模块系统演化简史

​	模块对于一个高级语言来说是个非常重要的组成部分，它可以极大的提高程序的开发效率，可维护性等特点。Java的模块叫 包【package】，Python，JavaScript等就叫模块【Module】

在早期，JavaScript 并不支持模块化语法，但是有些大型项目又不得不使用模块化的概念来完成一个大型项目的开发。为此，有些非官方人员自主开发了  CommonJS 模块系统。

CommonJS ：

​		主要用于服务端，模块同步加载。它主要是定义如何使用模块，如何引用模块，如何定义模块之间的关系等等特性，是一套很完整的模块化系统。Node.js 是模块化编程是基于 CommonJS 规范的，用法如下：

```javascript
index.jsconst {bullshit} = require('./bullshit');
console.log(bullshit());
bullshit.jsfunction someBullshit() { 
    return "hafu hafu";
}
modules.export = { bullshit: someBullshit};
```

而且 require() 是动态加载模块的，完全就是模块中 modules.export 变量的传送门，这也就意味着更好的灵活性（按条件加载模块，参数可为表达式 etc.）。

但是CommonJS  有一个很大的缺点，它的**实现是同步的，不支持按需加载**，也就是说程序要使用CommonJS 模块系统，必须将其中的模块全部加载完毕才能执行下一个操作，这对于程序开发来说是一个性能弊端。

所以后来又开发了 AMD 【Asynchronous Model Definition 异步模块定义】。

AMD：

​		主要用于浏览器端，模块异步加载（还是用的回调函数）。这个模块系统是基于 CMD 的基础上，将CMD的同步概念优化成了 异步概念，从而可以支持按需加载，也就是程序使用此模块系统可以选择性的加载其中哪些模块而不需要等待。在性能上做出了很大的提升，由于 AMD是基于 CMD 的基础上开发的，所以AMD的语法与 CMD的语法几乎相同。

它可以给模块注入依赖、动态加载代码块等。具体实现有 RequireJS。用法如下：

```javascript
index.jsrequire(['bullshit'], words => { 
    console.log(words.bullshit());
});
bullshit.jsdefine('bullshit', ['dep1', 'dep2'], (dep1, dep2) => { 
    function someBullshit() { 
        return "hafu hafu"; 
    } 
    return { bullshit: someBullshit };
});
```

可惜不能在 Node.js 中直接使用，而且模块定义与加载也比较冗长。

ES6 开始支持模块化语法

​		直到ES6 提出支持模块化开发之后，AMD与CMD都相继退出市场，但是ES6的模块化实现原理与CMD是大致相同的，只不过语法方面不同而已。

>  没有模块 -> ConmonJS -> AMD -> ES6支持模块化 



#### ES6的模块化设计

​		ES6的模块化，它将每个模块都视为一个`.js` 文件，这个就叫做 `模块`文件，多个模块文件组成从而实现大型应用程序的开发。

不过，虽然ES6 有了模块化的语法，但是现在各大浏览器其实都不支持ES6 推出的模块化语法。从而不能单纯地在浏览器环境当中进行模块化开发。但是，这个问题可以通过 **Webpack** 来解决。Webpack 是基于Node.js 开发的一个JavaScript 编译器，它更像是一个项目的打包工具，因此，浏览器不支持ES6 中模块化语法的问题，可以通过 Webpack 编译`.js`模块文件中的模块化语法，从而实现模块化开发。

##### 使用前提

由于 浏览器不支持ES6语法的模块化，所以要通过 一些编译工具 例如 Webpack将ES6语法的模块化代码转码为ES5+CommonJS的规范才能在浏览器中运行。实现如下：

在安装好Webpack 以及 Babel 的前提下。

安装Babel 转码依赖插件：

```javascript
$ yarn add --dev babel-loader babel-core babel-preset-env webpack
```

配置 webpack.config.js：

```javascript
var path = require('path');
module.exports = { 
	entry: './src/index.js', 
	output: { 
		filename: 'bundle.js', 
		path: path.resolve(__dirname, 'dist') 
	}, 
	module: { 
	rules: [ { 
			   test: /.js$/, 
			   exclude: /node_modules/, 
			   use: { 
			       loader: 'babel-loader', options: { presets: ['env'] } 
			   } 
			} 
		] 
	}
};
```

配置好之后，即可开始通过 Webpack 使用ES6的模块化语法进行模块化开发。



#### ES6 模块化语法

模块化的开发无非两种情况：

- 定义模块文件内容，并将其内容**导出**提供给外部引用。
- 程序执行文件**引用**定义好的模块文件并使用其提供的内容以及功能。

##### export 导出 

export :  ES6新增的关键字，用于模块化开发。
作用：将`.js`模块文件的内容 **导出**，提供给外部使用。
注意：模块文件中每个要导出的内容，最前面必须要有 `export` 关键字指引，表示为可以被外部引用，否则被视为不对外提供的隐私内容。
语法：

```javascript
export 内容;
```

示例：

```javascript
//导出变量
export let name = 'jack';	

//导出多个变量
let [a,b,c] = [12,5,8]
export {a,b,c}

//导出函数
export let getName = function (name){
	return name;
}

//导出 class类
export class Person{}
```

###### 默认成员  default

`export`还提供了 `default` 关键字，表示默认成员，一旦此模块文件被引用，默认成员 100% 会被引用。

`export` 与 `export default` 的区别：

- `export default` 在一个模块中只能有一个或干脆没有，而`export` 在一个模块中可以有多个。

- `export default ` 的对象、变量、函数、类，可以没有名字。export的必须有名字。

`export default` 语法必须要以下形式导出：

```javascript
let age = 99
export default age 	// age:默认成员
```

`export default` 导出的函数**可以没有名字**：

- 注：`export` 导出的函数必须要有名字。

```javascript
export default function (){
    console.log('1')
}
```



##### import 导入 

import :  ES6新增的关键字，用于模块化开发。
作用：引入某个`.js` 模块文件中，使用`export`关键字声明为**导出**的内容，将其用于当前程序执行文件中使用。

基本语法：

```javascript
import 引入的内容 as 模块名 form '路径'
```

import 由 三个必要部分组成：引入的内容，模块名，模块文件路径。分别表示：

-  模块文件路径：前面使用 `from` 关键字连接，表示要引用此路径中的模块文件内容。

   - 注意：模块文件路径中，必须有 `./` URL路径字符作为前提，表示当前目录。因为Webpack在编译时会基于 Node.js 的规则解析 `./` 为当前目录并寻找指定的模块文件，否则将会在根目录中寻找。
   - 且 路径中指定的`.js` 模块文件的后缀名`.js` 可以忽略，直接给定文件名即可。
-  模块名：从模块文件路径中引用出来的内容，需要有一个对象来引用，作为引入内容的父级标识，使用 `as` 关键字连接。如，`模块名.xxx`。以免出现同名污染问题。

   - ​	这就好比 Java 中的 `java.lang.util.List` 这样的命令就是为了方便查找引入的内容。
-  引入的内容：指定要引入模块文件中的哪些内容。

基本用法：

###### 引入全部内容

通常是【`*`】，代表引入该模块文件中的全部`export`内容。【包括默认成员。】

```javascript
import * as modu  from './model'
```

###### 引入单个内容

描述：要引入的内容名对应模块文件中`export` 定义的内容名一致。好比某个变量名。

```javascript
import name as mode from './model'
```

###### 默认成员引入

描述：如果模板文件中有 `default ` 默认成员，那么可以使用**简写语法**来引用默认成员。

```javascript
import 默认成员名 from '路径'
//等同于
import default as 默认成员名 from '路径'
```

以上语法，**只会引入 被 `default` 关键字定义的默认成员，其他成员不会引用。**

###### 选择性引入

描述：如果要一次性选择多个模板文件中的内容，可以使用【{}】来包裹，同时在【{}】引入的内容列表中，可以通过 【**as**】关键字为引入的变量列表取**别名**，之后这些变量就是通过别名来引用了。

```javascript
// 变量名列表 as 别名 
import {a,b,c as list,[...],name as Name} from '路径'
```

###### 只引入，不执行

```javascript
import './model'
```

以上语法，运行模块代码，但不引入任何成员

 当然也可以引入 CSS 的样式文件：

```javascript
import './index.css'
```

这样引入的 `index.css` 文件的样式成员都可以在 JS 文件中使用。

如：

index.css :

```css
.avator {
    width : 200px;
    height : 2000px;
}
```

index.js:

```javascript
import './index.css'

var dom = document.querySelector('#mi')

dom.classList.add('.avator')
```



###### 动态 import()

在一开始，一般项目都会写一个 入口文件 【app.js】，该入口文件中使用大量的 `import`  来引入该项目中所有需要的模块，这意味着即使某些模块一开始没有使用也会被加载，这无疑会影响项目的运行效率。

为此 ES11 提出了 动态 import，将 import  关键字当做函数【**import()**】 使用时，会作为**异步引入**的行为，**延迟**引入模板文件。

以此**按需加载/懒加载**某些模块文件，提高项目的运行效率。

同时，import() 由于是异步执行的，所以最终会**返回一个 Promise 对象**，其包含的结果就是 `import()` 引入的**模块文件对象 `Module`** 。

​	异步引入的目的：为了减少程序执行文件的体积，如果是同步的会将模块文件所有内容全部引入，那样程序执行文件的体量将非常大，性能会大大下降。

语法：

```javascript
import('路径').then(module => {
    module.xxx;
})
```

示例：

hello.js

```javascript
export function hello (){
    console.log('hello');
}
```

app.js

```javascript
const btn = document.getElementsByTagName('button')[0];

btn.addEventListener(()=> {
    //动态引入 hello.js 模块
    import('./hello').then(module => {
        module.hello();
    })
})
```

index.html

```html
<script src='./app.js' type='module'></script>
```



# 大厂面试真题

#### `async/await`  与 `Promise` 的区别与关联？

`async/await` 的作用：

- `async` 与 `await` 必须成对出现
- 实现 `异步变同步` 的写法

- `Promise` 返回的结果除了 `then()`  回调接收之外，也可以使用 `await` 接收结果

```javascript
function demo(second) {
  return new Promise(resolve => {
    setTimeout(() => resolve(second), second);
  });
}

async function caller() {
  let res = await demo(2000);
  console.log(res); // 2000

  demo(2000).then(res => {
    console.log(res); // 2000
  });
}

caller()
```



#### `async/await` 是否能取代 `Promise` ？

> 答案：`async/await` 不能取代 `Promise`。
>
> 原因：**因为 `Promise.all()` 可以实现`并发`操作**。

案例：

​	假设有一个并发场景，同时有3个请求发送过来，并对这些请求做出统一的处理。

​	这时候如果使用 `async/await` 则会造成后一个等待前一个 `await` 之后才执行导致线程卡死。而  `Promise.all()` 可以在全部请求执行完毕之后，将结果一次性返回并进行处理。

- `async/await` 串行实现`线程休眠`操作 

```javascript

```

- `Promise.all()` 实现`并发`操作

```javascript

```

### JS 中 map 与 forEach 的区别？

`map()` 和 `forEach()` 都是 ES6 中新增的实例方法，在使用方式上大同小异，但是本质上的细节会有很大的区别：

#### map() 的定义

- `map()` 方法会返回一个新数组，数组中的元素为原始数组元素调用 `map()` 处理之后得到的值
- `map()` 方法会按照数组顺序依次处理元素
- `map()` 不会对空数组检测
- `map()` 不会改变原数组

#### forEach() 的定义

- `forEach()` 用于调取数组中的每个元素，并将元素传递给回调函数
- `forEach()` 不会对空数组检测

参数上：

`map()` 和 `forEach()` 的回调函数都是接收 3 个参数 `value 元素值`、`index 索引`、`array 数组本身`。

```javascript
let arr = [1,2,3,4]

arr.forEach((value,index,array) => {})

arr.map((value,index,array) => {})
```

#### 区别

- **`map()` 执行速度比 `forEach()` 快**
- **`map()` 会返回一个新数组，不会对原数组产生影响（只对 value 参数操作的话）**。**`forEach()` 不会产生新数组，返回一个 `undefined`**
- **`map()` 方法因为返回数组，所以可以链式调用，`forEach()` 不能**
- **`map()` 方法里可以 `return`，`return` 的值会覆盖当前遍历的元素值，但不影响原数组，而是克隆生成一个新数组副本来覆盖。而 `forEach()` 中不能 `return、break`，会报错**。

简而言之：**`forEach()` 仅仅适合用于不打算改变数组数据，只是想遍历数据做一些简单的事情时比较方便**。而 `map()` 啥都适合。

#### 示例

```javascript
let arr = [1, 2, 3, 4, 5]

let forEachRes = arr.forEach((value, index, array) => {
	console.log(`value: ${value}---index: ${index}---array: ${array}`)
	return []
})

console.log(forEachRes) // undefined

let mapRes = arr
	.map((value, index, array) => {
		console.log(`value: ${value}---index: ${index}---array: ${array}`)
		return Math.ceil(Math.random() * 10)
	})
	.sort((a, b) => a - b)

console.log(mapRes) // [ 2, 3, 5, 5, 10 ]
```

#### 注意

上面提到 **`map()` 和 `forEach()`  方法都不会影响原数组的原则，但前提是基于所有的操作都是对回调函数的 `value` 参数来进行的**。如：

```javascript
let arr = [1, 2, 3, 4, 5]

arr.forEach((value, index, array) => {
	// arr[index] += 1
	value += 1
})

console.log(arr) // [ 1, 2, 3, 4, 5 ]

let arrMap = [1, 2, 3, 4, 5, 6]
arrMap.map((value, index, array) => {
	// arrMap[index] += 1
	value += 1 // [ 1, 2, 3, 4, 5, 6 ]
})

console.log(arrMap)
```

如果是下面这样，则还是会影响原数组：

```javascript
let arr = [1, 2, 3, 4, 5]

arr.forEach((value, index, array) => {
	arr[index] += 1  // [ 2, 3, 4, 5, 6 ]
	// value += 1
})

console.log(arr) // undefined

let arrMap = [1, 2, 3, 4, 5, 6]
arrMap.map((value, index, array) => {
	arrMap[index] += 1  // [ 2, 3, 4, 5, 6, 7 ]
	// value += 1
})

console.log(arrMap)
```

> 从上面代码可以看到，**如果是拿 `arr` 原数组本身来操作，那还是会影响到原数组本身的**。