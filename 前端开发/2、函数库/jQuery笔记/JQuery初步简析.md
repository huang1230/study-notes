## JQuery初步简析

JQuery是应用于前端设计与开发的主流框架之一。

目前主流前端框架：

prototype,extjs,dojo,mootools..

~~~
YUI(Yahoo User Intergace)：

 	Yahoo! User Interface Library(简称yui) 是一个使用JavaScript编写的工具和控件库。它利用DOM脚本,DHTML和AJAX来构造具有丰富交互功能的Web程序。yui也包含几个核心的CSS文件。yui中的所有组件已经以开源的形式发布，它们遵循[BSD](http://developer.yahoo.com/yui/license.txt)协议并且可以免费使用。【此框架一般用于前端UI设计】
~~~

~~~
	angularjs：

	诞生于2009年，由Misko Hevery 等人创建，后为Google所收购。是一款优秀的前端JS框架，已经被用于Google的多款产品当中。AngularJS有着诸多特性，最为核心的是：MVW（Model-View-*Whatever*）、模块化、自动化双向数据绑定、语义化标签、依赖注入等等。
~~~

~~~
	Vuejs：一套用于构建用户界面的 渐进式框架。
~~~

而JQuery是应用于JavaScript编程语言的一种轻量级开发框架，其中包含的是JavaScript语言组成的函数库，并简化了其函数的调用形式。如：

~~~javascript
<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
		//直接通过$()函数来指向指定对象，ready代表读取完这个文档，css代表样式，在JQuery框架中，不需要使用on进行监视。
		//$(document).ready(){} == window.onload  意思： $指向document对象，调用ready函数，意为document对象读取完之后执行的函数
				$(document).ready(function(){
					$('div').click(function(){
						$(this).css('width','20px');
						
					});
				});
			
			console.log('a');
		</script>
如果项目当中加载了其他框架，与 $ 函数名称冲突，可以直接使用 jQuery 关键字来代替。
JQuery的主要作用就在于便于操作DOM节点对象。通过$() 表达式来完成DOM对象的操作
~~~

载入JQuery框架的方式有两种：

一、直接将JQuery源码文件封装并通过<script src='路径'>来引入JQuery源码并进行使用。

二、通过CDN 来动态载入JQuery框架源码，CDN指的是每个主流浏览器，如Chrome，Firefox等使用的JQuery框架的地址。

## JQuery入口函数

在页面嵌入JQuery框架的步骤：

第一步，引入JQuery框架源码

~~~javascript
<script src="../JQuery/jquery-3.3.1.js"></script>
~~~

第二步：**使用 $(【DOM节点对象】) 指定具体的节点对象开始书写框架代码**。

需要注意的是，如果$() 是第一层，代表脚本外层框架，相当于是 window.onload()  因为，$() 可以指向DOM任何节点对象，也就是说JavaScript中的任何内置对象，自定义对象，选择器对象以及变量都可以使用此表达式来指向，而使用$() 指向指定对象之后，如:$('div') 那么此表达式 就等于 div 此节点对象。如：

~~~javascript
$(document).ready(
    //document代表文档，所以是指向此文档中的第一层基类对象【window】
    $('input').click(function(){
        //指向 input 标签，此表示为标签选择器，指向input此节点对象。而在私用
    })
)
结构：$(docuemnt).ready([具体操作DOM对象的代码])
也可以直接使用 $(function(){})，其会默认前面有一层document框架。
<body>
	<input id  = 's' type = 'text' name = 'in' value = 'check me'/>
</body>
~~~

细节：

需要注意的是虽然 $(document).ready() 的效果 ==  window..onload() = function(){}

但是如果同时加载多个 $(document).ready()框架与同时加载多个 window..onload() = function(){}事件函数，那么多个 $(document).ready()框架中的内容会照常执行，其内容会原样输出，但是多个 window..onload() = function(){}事件函数却是会依据代码自上由下的顺序执行最后一个 window..onload() = function(){}事件函数。因为**JS的注册事件会因为同名函数而覆盖**，但是jQuery并不会。如：![](jquery-media\QQ截图20181130111206.png)

原因：

一、执行时间：

**window.onload()  函数是要等待HTML文档中的所有元素包含图片的资源加载完毕，也就是完全显示在页面上才会执行。**

**$(document).ready() 函数是只要HTML 的DOM结构绘制完毕就可以执行，也就是指HTML当中的元素节点加载完毕，不需要等待其元素所需的样式，资源数据加载。即可执行。**

二、编写个数不同：

window.onload() 函数不能编写多个，如有多个，那么只会执行一个。

$(document).ready() 函数 可以同时编写多个，并且都可以执行。

三、简化写法

window.onload() 没有简化写法

$(document).ready()  可以简写成 $(function(){});

入口函数的真正意义就是创建一个单独的全局作用域，在此作用域中，与其他作用域的元素不发生变量命名以及引用【作用域链查找元素】冲突

#### $ 是一个函数

 其实整个jQuery源码的结构都是自执行的匿名函数所包含的源码，(function(){...})(...) 在 ... 其中的源码都是jQuery 的源码，依靠外部的匿名函数结构当被引入时则直接执行。同时，在jQuery源码中有一句很重要的代码

```javascript
 jQuery = function (){...}    
 window.jQuery = window.$  = jQuery 
```

以上代码表明着，jQuery是一个函数，并且通过window对象往其中添加jQuery以及$ 属性，让其 与 jQuery对等，由此得出，其	 是一个函数

#### jQuer与原生JS的规范限制

​	当调用事件函数的时候，如果调用的DOM对象是由原生js对象所指向的，这时候想要让其拥有事件函数的执行，那么还是需要遵循原生js的事件调用规范。

​	如: **childNodes[0].click(function(){})。childNodes是属于原生js 的语言表达式，不能使用JQuery框架的函数体。**

​	如果是由JQuery框架提取解析出来的DOM对象，那么就可以让其遵循JQuery调用事件函数的规范来执行其函数体的调用。

​	如：**$('div').onclick()=function(){}。$('div')是JQuery框架的表达式，不能使用原生js 的style 等字样来调用元素的属性，否则会报出 undefined异常。**如 $("div").style  === undefined

​	也就是说哪种规范调用出来的对象那么让其调用函数体的时候，就需要让其遵循其本身编程语言的规范。

而除了调用函数体，调用DOM对象属性有语言限制之外，其他如变量存储，提取没有冲突。如：

```javascript
var name = $('div:last')[0];
console.log(name);//Obejct div /没毛病
```

#### 多库共存

在一个HTML文档当中，可以同时引入不同版本的多个jQuery库，在相同属性的情况下，后面的JQ库会覆盖前面的JQ库的属性的值。 

查看jQuery版本

```javascript
jQuery/$.fn.jQuery   / 	 jQuery/$.prototype.jQuery
```

$$$的操作权后引入的jQuery文档，因为后引入的jQuery文档中的$$覆盖了前面的jQuery中的$。

如果在同一个HTML文档中，引入了多个版本的jQuery文件，这时候必会造成$$$标示符的冲突，这时候还是只能使用最后一个引入的jQuery文档中的$$，而为了在引入多个jQuery文档的情况下，分别使用不同版本的$来操作，这时候可以使用以下方式来解决：

**$$$.noConflict(); 取消jQuery文档中的$$$的操作权。**

 一旦使用此方法取消了某一个jQuery文档中的$的操作权，那么就可以一个jQuery文档使用$$，其他jQuery文档使用jquery标识符来一起工作。

代码示例：

```javascript
 <script type="text/javascript" src="../jQuery/jquery-3.3.1.js" ></script>
	  <script type="text/javascript" src="../jQuery/jquery-1.9.1.min.js" ></script>	
<script>
			$(function (){
				console.log($.fn.jquery)
          // 取消之前，输出版本"1.9.1"，$操作权还是在jquery-1.9.1.min.js手上
				$.noConflict()
		/*由于此时的 $ 操作权是1.9.1.min.js文档中的。所以是取消1.9.1-min.js文档中的$操作权，
		 * 此时1.9.1-min.js文档则不能使用$操作了
		 */
				console.log($.fn.jquery)
          //取消之后，输出版本"3.3.1"，$操作权变成在jquery-3.3.1.js手上了		
			})
		</script>
```

解决方案

```javascript
//如果还想使用jquery-1.9.1.min.js文档中的与$相等的操作权，那么可以通过以下方式
				var _$_  =  $.noConflict()
                //输出"1.9.1"，noConflict()函数可以返回一个$的操作权，可以让用户自定义一个名称替代其$ 的名称以接手其操作权。
                (function ($){
                    console.log($.prototype.jquery)
                    //也可以再定义一个自执行函数，在此作用域中，还可以照常使用$来操控
                }(_$_))
				console.log($.prototype.jquery)//输出"3.3.1"
//				_$_: jquery-1.9.1.min.js 版本使用
//				$: jquery-3.3.1.js 版本使用
```



## jQuery之DOM选择器

jQuery当中为CSS选择器封装了一些只在jQuery当中能使用的选择器，如下：

jQuery的 $() 可以充当入口函数，DOM选择器等操作，而在使用其DOM选择器的功能时，$$() 是一个伪数组的元素集合列表。

### 元素集合

​	在整个HTML 文档中，将每个相同类型的元素聚在一起视为元素集合，例如，HTML文档中有4个div，那么这4个div在使用$() 选择器选择出来之后，会存储在一个伪数组类型的元素集合列表中用于选择，可以充当为数组来操作元素列表。如：

![](jquery-media\QQ截图20181130173628.png)

![](jquery-media\QQ截图20181130173941.png)

这是因为 $() 表达式操作的是DOM节点对象，但是DOM节点对象在DOM结构当中可能会有多个，例如：**可能会有多个div的id = ' active' ，$('#active')  ==  ObjectColletion[div1,div2...]**

所以可能在一次性指向的时候会有多个DOM对象指向，这时候就需要集合用于装载，所以意味着**$() 是个数组容器，可以对其进行遍历**。

#### addBack();

**此函数的作用是将在堆栈中的元素集合添加到当前集合列表中。**

**  指的就是，一般使用选择器匹配一些元素的时候，这些被匹配成功的元素都暂时存放至一个元素集合当中，之所以被称为是堆栈中的元素集合，是因为在使用选择器进行匹配的时候要调用每一个元素检查是否符合条件，这就是JavaScript堆栈的形式。    **

简单理解，就是添加一个HTML列表中的元素到一个指定元素集合当中。

```html

```

![](jquery-media\QQ截图20181206165809.png)

```html
<script>
			$(function(){
				$('#bg').click(function(){
					$('p:eq(2)').nextAll().addBack().css('background-color','skyblue');
					//$('p:eq(2)') 第三个 p 元素；  
              //nextAll() 所选元素后面的所有同胞元素，此函数不包括所选的元素本身，
		//所以使用addBack() 代表将$('p:eq(2)')第三个元素也加入到匹配的元素集合列表中
					
				})
			})
		</script>
	</head>
	<body>
		<p>taobao</p>
		<p>Tmall</p>
		<p>JD</p>
		<p>Yahoo</p>
		<p>Facebook</p>
		<p>拼夕夕</p>
		<button id="bg">单击</button>
	</body>
```



#### jq对象与DOM对象的转换

jQuery对象可以通过$() 创建一个DOM对象并产生一个jQuery对象返回，通过 $$("<div></div>") 的格式在HTML文档中创建一个<div> 标签，在jQUery源码中创建并返回一个DOM对象，而如果使用表达式 var s  = $("<div></div>") 则返回一个div元素的jQuery对象。

### 基本选择器

JQuery的DOM选择函数$() 除了可以选择DOM节点对象之外，还可以将其变为选择器来指向具体对象。如下：

#### id选择器：

**格式:【$('#id名称')】.函数()**

```javascript
<script>
	$(function(){
    //id 选择器： 将操作对象指向拥有具体id名称的DOM对象
        $('#out').click(function(){
			$(this).css('border','1px solid #000');
            //DOM对象单个样式修改
            $(this).css({
                'border' : '2px solid pink',
                'color' : 'red'
            });
            //DOM对象多个样式修改，采用字面量对象的形式来完成{}，多个属性使用逗号隔	        开，格式：{'样式名称':'样式值'}
        })
	})

</script>
<body>
	<input id = 'out' type = 'text' name = 'oi' value ='0'/>
</body>
```

#### class类选择器 ：

**格式：【$('.Classname')】.函数()**

~~~javascript
<script>
    $(document).ready(function(){
        $('.a').focus(function(){
            $(this).siblings().css({
                'width' : '10px',
                'height' : '20px',
            });
        })
	}))
</script>
<div class ='a'></div>
<div class ='b'></div>
~~~

#### 组合选择 器

格式：**【$('.a,.b').函数体()】** 使用逗号隔开

~~~javascript
<script>
	$(function(){
        $('.sra,.sky,.di').css(
            {
                'font-size' :'12px';
            }
        );
	})
</script>
<span class = 'sea' >海</span>
<span class = 'sky' > 天</span>
<span class  = 'di'>地</span>
~~~

#### this 当前对象选择器 

**格式：$(this).函数体()**

如果使用this来充当选择的对象，那么指向的就是调用此this的上层环境对象。

~~~javascript
<script>
	$(function(){
        $('#check').click(function(){
            $(this).css('color':'red');//
            //需要注意的是，使用this充当选择器，需要由上层环境对象支持。
        })
	})
</script>
<body>
	<div id='check'>
</body>
~~~

#### ***  **全局选择器 

**格式：【$('*').函数体()】**

~~~javascript
<script>
	$(function(){
        $('*').css('color':'red');//所有对象都改变样式
	})

</script>
<body>
	<p>设定</p>
</body>
~~~

### 层次选择器

#### 后代选择器

**格式 ： $('父元素 子元素') 意为 .. 的 ...只要此父元素下有指定的子元素就会使用此选择器执行。**

~~~javascript
<script>
	$(function(){
        $('#il li').focus(function(){
            console.log(this);
        })
	})
</script>
<ul id='il'>
    <li><li>
    <li><li>
    <li><li>
</ul>
~~~

#### 子元素选择器

**格式： $('父元素 > 子元素') 意为 ..的.. ，与后代选择器不同 的是，这里的目标更精确是指下一个，也就是DOM结构中父元素下一个的子元素 必须是指定的子元素才会生效。**

~~~javascript
<script>
	$(function(){
        $('#il > li ').click(function(){
		 var name =  $(this).parent().attr('id');
            //获取指定DOM对象的父元素的指定attributes属性
		           console.log(name);
        })
	})
</script>
<ul id='il'>
    <li><li>
    <li><li>
    <li><li>
</ul>
~~~

#### 相邻元素选择器

**格式：$('.a + .d').函数体()** 会查找到 .a 对象**后面**最接近的类为 .d 样式的对象作为目标。不分层级

~~~javascript
<script>
	$(function(){
        $('.a + .aa').css('color','red');
        //查找到离.a元素最近的类样式为 .aa 的元素作为目标
	})
</script>
<span id='a'></span>
<input id='aa' type='submit'></input>
~~~

#### 兄弟选择器

**格式：【$(' p ~ span')】.函数体()**  会查找到 p 元素 **同胞**中的span 元素作为目标

**需要注意的是 ，如果查找的目标与元素一致，如$('p ~ p ') 那么就除了自身其他的 p 元素都被选中。**

~~~javascript
<script>
	$(function(){
        $('p ~ span').click(function(){
            $(this).attr('id');
        })
	})
</script>
<p></p>
<span></span>
~~~

### 过滤选择器

#### :first  首元素 选择器

指定DOM的第一个对象。

**格式：$('p:first'); ** **== $('p').first()**

代表在  p 元素列表中的将第一个 p 元素作为目标



#### :last 尾元素 选择器

指定DOM的最后一个对象 

**格式：$('p:last');**    **== $('p').last()**    

代表在  p 元素列表中的将最后一个 p 元素作为目标



#### :even 偶数下标元素选择器

 指定DOM中索引为**偶数**的所有对象 

**格式：$('p:even');  索引从0开始 ** 

代表所有元素索引为偶数的  p 元素作为目标



#### :odd   奇数下标元素选择器

指定DOM中索引为**奇数** 的所有对象 

**格式：$('p:odd');  索引从0开始 ** 

代表所有元素索引为奇数的 p 元素作为目标



#### :eq(index)  下标索引选择器

使用具体的索引选中具体的DOM对象作为目标。

**格式：$('p:eq(2)');  索引从0开始**    **== $('p').eq(2)**    

 代表选择  索引为 2 的 p 元素作为目标



#### :gt(index)  下标索引[大]选择器

将元素索引大于具体index索引值的所有元素对象作为目标

**格式：$('p:gt(2)');  索引从 0 开始**

代表选择 p 元素列表中索引大于 2  的 所有 p 元素作为目标选择



#### :lt(index) 下标索引[小]选择器

将元素索引小于具体index索引值的所有元素对象作为目标

**格式：$('p:lt(2)');   索引从 0  开始**

代表选择 p 元素列表中索引小于 2  的 所有 p 元素作为目标选择。

如：

![](jquery-media\QQ截图20181130172113.png)

#### : header 标题过滤选择器

**格式：【$(':header').函数体()】** 会寻找到所有<h1>~<h6> 之间的所有标题DOM对象

~~~javascript
<script>
	$(funtion(){
        $(':header').css('color','red');
		//寻找到所有h1 ~ h6之间的所有DOM节点对象
	})
</script>
<h1></h1>
<h2></h2>
<h3></h3>
<h4></h4>
~~~

### 子元素选择器

####  : nth-child(n) 子元素选择器a

**格式: 【$('子元素:nth-child(2).函数体()')】**

此选择器的含义是，将指定父元素下的指定子元素作为选择目标。

但是需要注意的是nth-child(number) 此选择器是不限制类型，不同元素的。

且这个子元素选择器，其子元素父元素一定会有相对应的孩子此选择器才会有效。

例如: div:nth-child(1){}  代表其是父元素下的div元素，并且其是它父元素的第 n 个孩子元素。否则无效。**简单理解就是：div 这个子元素它的父元素一定是它父元素下的第一个位置并且类型是div的元素。**

~~~javascript
<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			p:nth-child(1){//p元素是它父元素下的第一个位置，并且类型元素 为 p。
				color: #ccc;
				
			}
		</style>
	</head>
<body>
	<span>
		<p>ad</p>
	</span>
</body>
~~~

#### : nth-of-type(n)  子元素选择器

**格式：【$('子元素:nth-of-type(n)').函数体()】**

使用此选择器只会关注选择指定子元素的类型，并且不管此子元素同级下有多个元素，只要不是指定的类型就无效，也就是说，此子元素不一定会在父元素下，但是一定是指定的类型元素。

如：div:nth-of-type(2); div这个子元素可以不在它父元素之下，但是在div元素的第二个位置上一定是一个div类型的元素。如：

![](jquery-media\QQ截图20181201002243.png)

### 表单过滤选择器

此选择器一般只针对于表单标签下的一些子标签。

#### :input 选取所有的输入框

**格式: 【$(':input').函数体()】**

代表选取所有input输入框DOM对象

~~~html
<script src="../JQuery/jquery-3.3.1.js"></script>
	<script>
			$(function(){
				$(':input').css('width','250px');
			})
	</script>
	</head>
	<body>
		<form action="#" method="post">
			<input type="text" />
		</form>
	</body>
</html>
~~~



#### :password 选取所有的密码输入框

**格式 :【$('input:password').函数体()】**

代表选取所有input标签下的所有密码输入框DOM对象

~~~html
<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				$(':password').css('border-bottom-color','red');
                //选择属性带有password的元素作为目标
			})
		</script>
	</head>
	<body>
		<form action="#" method="post">
			<input type="password" />
		</form>
	</body>
~~~

#### :text 选取所有的文本输入框

**格式 :【$('input:text').函数体()】**

代表选取所有input标签下的所有文本输入框DOM对象

~~~html
<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				
				$(':text').css('border-bottom-color','red');
			})
		</script>
	</head>
	<body>
		<form action="#" method="post">
			<input type="text" />
		
		</form>
	</body>
~~~

#### :radio 选取所有的单选框

**格式 :【$('input:redio').函数体()】**

代表选取所有input标签下的所有单选框DOM对象

~~~html
<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				
				$(':radio').css('width','200px');
                //选择带有radio属性的input标签作为目标
			})
		</script>
	</head>
	<body>
		<form action="#" method="post">
			<input type="radio" />
			<input type="radio" />
		</form>
	</body>
~~~



#### :reset 选取所有的重置按钮对象

**格式 :【$('input:reset').函数体()】**

代表选取所有input标签下的所有重置按钮DOM对象

~~~html
<script>
		$(function(){
			$(':reset').css('border-bottom-color','red');
               //选择属性带有reset的元素作为目标
		})
</script>
		<form action="#" method="post">
			<input type="reset" />
		</form>
~~~



#### :submit 选取所有的提交按钮对象

**格式 :【$('input:submit').函数体()】**

代表选取所有input标签下的所有提交按钮DOM对象

~~~html
<script>
		$(function(){
			$(':submit').val('提交');//输入值作为submit提交按钮的value值
		})
</script>
		<form action="#" method="post">
			<input type="submit" />
		</form>
~~~



#### :button 选取所有的点击按钮对象

**格式 :【$('input:button').函数体()】**

代表选取所有input标签下的所有点击按钮DOM对象

~~~html
<script>
		$(function(){
				$(':button').attr('name','asind');//选择所有带有button属性的input标签，并将其的attributes改变。
		})
</script>
		<form action="#" method="post">
			<input type="button" />
		</form>
~~~



#### :checbox 选取所有的复选框按钮对象

**格式 :【$('input:checkbox').函数体()】**

代表选取所有input标签下的所有提交按钮DOM对象

~~~html
<script>
		$(function(){
			$(':submit').val('提交');//输入值作为submit提交按钮的value值
		})
</script>
		<form action="#" method="post">
			<input type="submit" />
		</form>
~~~



#### :file 选取所有的文件上传框对象。

**格式 :【$('input:file').函数体()】**

代表选取所有input标签下的所有文件上传框DOM对象

~~~html
<script>
		$(function(){
			$(':submit').val('提交');//输入值作为submit提交按钮的value值
		})
</script>
		<form action="#" method="post">
			<input type="submit" />
		</form>
~~~



### 表单属性选择器

#### :checked 对所已选择的单选/复选框作为选择目标

**格式：【$('input:checked').函数体()】**

~~~html
<script>
		$(function(){
		console.log($(':checked').isPrototypeOf());
            //将每个已选中的选项input作为选择目标。
            //isPrototypeOf():Boolean值，作用：返回指定DOM对象是否是某个对象的原型
		})
</script>
		<form action="#" method="post">
			篮球：<input type="checkBox" checked= "checked"/>
			足球：<input type="checkBox" checked= "checked"/>
		</form>
~~~



#### option : selected 匹配在下拉列表中所有已选中的选项

**格式：【$(‘option:selected’).函数体()】**

~~~javascript
<script>
	$(function(){
        console.log($('select:selected').val());
        /输入在下拉列表中被选中的option的value值。
	})
</script>
<select>
	<option select="selected" value="BYD">卡尔本茨</option>
	<option value="Audi">奥迪</option>
</select>
~~~

#### :enabled 匹配所有可用元素

默认HTML页面当中所有的DOM对象都是可用的。

**格式: 【$(':enabled').函数体()】**

~~~html
<script>
		$(function(){
			console.log($(':enabled').__proto__);
            //返回DOM结构中所有可见元素的DOM对象以及其构造器等属性信息。
		})
</script>
		<form action="#" method="post">
			<input type="submit" />
		</form>
~~~

#### :disabled 匹配所有不可用元素

注意：想要让HTML页面当中的是元素标签不可用，可以添加属性**disabled="disabled" 【元素不可用】**

**格式: 【$(':disabled').函数体()】**

~~~html
<script>
	$(function(){
       console.log(jQuery.type($(':disabled')));//返回Object
        //返回所有显示属性为 disabled的DOM对象的对象类型。
        jQuery.type(obj);
        /参数obj： 返回指定DOM对象的所属类型。
        //注意：jQuery也可以表示为 $
	})
</script>
<input type="text" name="a"/>
<input type="text" name="b" disabled= "disabled"/>
~~~



#### : visible 可见元素选择器

**格式: 【$(':visible ').函数体()】**

此选择器会将HTML中可见的元素作为选择目标【默认元素可见】

#### 【元素】: hidden 隐藏元素选择器

**格式：【$('input:hidden').函数体()】**

此选择器会将隐藏的元素作为选择目标。需要注意的是，此选择器需要由指定的元素标签作为选择。如："$('input:hidden')"  代表选择输入框显示属性为hidden的DOM对象作为目标。

~~~html
<script>
	$(function(){
				$('input:hidden').add('em').val('jajj').css('color','red').attr('type','text');

	/*链条属性处理
	 * add(obj) 内部添加指定DOM子元素对象，val(string) 设置value值  css({...}) 	 * 设置CSS样式属性 attr(..) 设置DOM对象的HTML属性
	 这是因为 . 都是由第一个 &(obj) 所调用的。
	 */
	})
</script>
<input type="hidden" name="out" maxlength="15"/>
~~~

注意：在使用属性选择器的时候，如果前面加了指定的元素，那么此元素DOM对象都会选择。

**如： $('input:hidden') 。除了hidden属性的input。其他所有的input都会选择。**

### 属性选择器

此选择器规则是可以指定DOM对象的具体HTML行内属性作为选择目标。

#### **元素[attr] **

**将有attr属性的具体DOM对象作为选择目标**

~~~html
<script>
	$(function(){

    $('p[color]').css('color','red');

    /此选择器不需要DOM对象对具体的属性有赋值。只需要有此属性即可。

})

</script>
<p color>哈撒给</p>
~~~

#### 元素[attr=attri]

**将DOM对象的属性的属性值是具体规范的具体DOM对象选择目标**

```html
<script>
	$(function(){

    $('p[color=red]').css('color','red');
	/将 p 元素中color属性为red的元素作为选择目标
})

</script>
<p color='red'>哈撒给</p>
```

#### 元素[attr!=attri]]

**将DOM对象属性不为指定属性值的具体DOM对象作为选择目标。**

```html
<script>
	$(function(){

    $('p[color!=red]').css('color','red');
	/将 p 元素中color属性不为red的元素作为选择目标
})

</script>
<p color='red'>哈撒给</p>
```

#### 元素[attr^=attri]]

**将DOM对象属性的开头属性值是具体指定规范的具体DOM对象作为选择目标。**

```html
<script>
	$(function(){
	$('p[font^=16px]').css('font-size','18px');
        /将font属性第一个属性值为 16px 的 p 对象作为选择目标
})

</script>
<p font='16px,red,'黑体',bolder'>哈撒给</p>
```

#### 元素[attr$=attri]

**将DOM对象属性中的结尾属性值是具体指定规范的具体DOM对象作为选择目标**

```html
<script>
	$(function(){
	$('p[font^=bolder]').css('font-weight','100');
    	/将font属性的结尾属性值为bolder 的  p 元素作为选择目标
})
</script>
<p font='16px,red,'黑体',bolder'>哈撒给</p>
```

#### 元素[attr~=attri]

**选择具有attr属性并且其val值旁边的连接符为' - ' 的元素**

```html
<script>
	$(function(){
		$('input[ac~=China]').css('name','sj');
		/选择ac属性的val值包含有China并且其val值旁边为 - 分隔符的input元素
    })
</script>
<input type="text" ac='action-China'>
```

#### 元素[attr|=attri]

**选择具有 attr属性并其val值旁边的连接符为空格的元素**

```html
<script>
	$(function(){
		$('input[ac|=China]').css('name','sj');
		/选择ac属性的val值包含有China并且其val值旁边为空格分隔符的input元素
    })
</script>
<input type="text" ac='action China'>
```

#### 元素[attr * = attri]

**选择具有attr属性并且包含有任意位置的attri值的元素**

~~~html
<script>
	$(function(){
        $('input[ac*= action]').click(function(){
            console.log($(this).__proto__());
        })
    })
</script>
<input type="text" ac='action China'>
~~~

### 其他选择器

#### 父元素:has (obj) 

**选择是否有指定[obj]子元素的父元素作为选择目标，需要注意的是，不是选择其子元素，选择的是父元素。**

```html
<script>
	$(function(){
        $('div:has(input)').css('border-redius','50%');
	})
</script>
<div><!--选择此div作为目标修改其样式-->
	<input type="text"/>
</div>
<div></div>
```

#### 父元素: empty()

**选择内容为空的父元素作为选择目标。注意：不能有子元素，文本DOM可以忽略。**

```html
<script>
	$(function(){
		var span = $('<span>哈哈哈</span>').css('border','2px solid red');
        //创建一个span元素
		//$('<span>哈哈哈</span>') 
        //会创建一个HTML元素并且返回一个其对应的JQuery对象。
		$('p:empty').append(span);
        //选择一个空白的 p 元素为其添加一个span子元素
		})
</script>
<p></p>//空白p元素，文本DOM不计入其中
```

#### 父元素: parent()

**选择出有内容的元素。与empty()相反。也就是父元素中只要有内容就会作为选择目标**

```html
<script>
	$(function(){
        $('div:parent()').css('border','1px solid red');
      })
</script>
<div>
    <p>
        哈哈哈
    </p>
</div>
<div>
    //空元素，不会被选择
</div>
```

#### 父元素:contains(text)

**选择含有指定内容的父元素作为选择目标，注意：样式选择器也可以作为条件**

```html
<script>
    $(function(){
        $('p:contains("aaa")').css('color','red');
        /选择元素内容中含有aaa 的p 元素作为选择目标
    })
</script>
<p>
    aaa
</p>
```

#### 父元素:not(obj)

**选择除了指定元素之外的所有元素，注意：指定元素，可代表元素的也可使用样式名称作为替代DOM对象**

```html
<script>
    $(function(){
        $('div:not(#ssa)').css('color','red');
        /选择除了 id 为ssa 的元素的其他所有元素作为选择目标
    })
</script>
<div id="ssa"></div>
<div id="sadw"></div>
<p>
    aaa
</p>
```

## jQuery之DOM节点操作

### DOM 节点内容操作

#### 属性操作

**attr() 设置DOM对象的属性**

**removeattr() 删除DOM对象的指定属性，可选择多个**

```html
<script>
    $(functon(){
      	$('div').attr({
			'width':200px,
        	'height':200px,
        	'border-color':red
    	})
    	//设置属性
    	$('div').removeAttr('border-color height');
    	//删除属性，选择多个使用空格隔开
      })
</script>
<div>
    aaa
</div>
```

##### boolean类型的属性操作

**在jQuery1.6之后，针对于checked，selected，disabled 这些boolean类型的HTML标签属性来说，不能使用 attr() 方法来操作，而是使用 prop() 方法。**

$().prop("checked",true/false); 设置boolean类型的标签属性。

代码示例：

```javascript
$(function (){
    $("#bt").prop("checked",true);
})
```



#### 内容操作

**.html()**

**获取到指定元素的HTML页面格式内容。**例如: <Strong></Strong>

设置修改指定元素的HTML格式内容。.html('obj')，但是需要注意的是，使用此函数设置，那么在指定创建的时候就需要按照HTML5 的格式来设定。

**.text()** 

**返回元素中的文本内容**，不会解析标签。

```html
<script>
    $(function(){
        $('div:eq(0)').html('<Strong>哈撒给</Strong>');
        /返回标签内容
        //设置span中内容，也就是其子元素
        $('div:parent').text();/asdsad
        //返回文本内容，标签不会解析
    })
</script>
<div>
	<span>asdsad</span>
</div>
```

#### **样式操作**

**css(属性名)  获取元素的  行内样式    。**

**css('属性名','属性值'); 设置元素的单个样式。**

**css({‘属性名’:'属性值','属性名'，'属性值'}) 设置多个样式。**

**addClass('类样式名称')为指定元素添加类样式。** 

**removeClass(‘类样式名称’) 删除元素指定的类样式。**

**toggleClass('类样式名称')。切换样式。如果元素有此样式不添加，如果有此样式则添加此样式。**

```html
<style>
		._js_ {
			width: 100px;
			height: 200px;
			background-color: #ccc;
			padding: 10px;
			border: 2px solid red;
			margin: 20px;
		}
		._js {
			width: 100px;
			height: 200px;
			background-color: #aaa;
			padding: 10px;
			border: 1px solid ccc;
			margin: 20px;
		}
	</style>
	<script src="../JQuery/jquery-3.3.1.js"></script>
	<script>
		$(function(){
			$('div').addClass('_js_');//添加样式
				setInterval(function(){
					$('div').removeClass('_js_')//删除样式
					$('div').toggleClass('_js')
                    //切换样式，如果元素没有此样式添加，有则无效
				},1000);
		})
	</script>
	<body>
		<div></div>
	</body>
```



#### 宽高操作

**width();设置或获取元素的宽度【不包括内外边距以及边框】**

**height(); 设置或获取元素的高度【不包括内外边距以及边框】**



**innerWidth(); 设置获取元素的高度【包括边框】**

**innerWidth(true)代表转换为对象类型的函数**

**innerHeight();设置或获取元素的高度【包括边框】**

**innerWidth(true)代表转换为对象类型的函数**



**outerWidth(); 设置或获取元素的高度【包括元素的内容，内边距+边框】，**

**outerWidth(true） 表示要应用上外边距【包括元素的内容，内边距，边框+外边距】。**

**outerHeight();设置或获取元素的高度【包括边框， 内边距】。**

**outerHeight(true） 表示要应用上外边距。**

```html
	<script src="../JQuery/jquery-3.3.1.js"></script>
	<script>
		$(function(){
			var $width = $('div').width();
            //获取元素的宽度
			var $height = $('div').height();
            //获取元素的高度
			var $innerwidth = $('div').innerWidth(true);
            //获取元素的宽度【包括内外边距,但不包括边框】
			var $innerheight = $('div').innerHeight(true);
            //获取元素的高度【包括内外边距,但不包括边框】
			var $outWidth = $('div').outerWidth(true);
            //获取元素的宽度【包括边框，但不包括外边距】,加上条件true 代表应用外边距
			var $outheight = $('div').outerHeight(true);
            //获取元素的高度【包括边框，但不包括外边距】,加上条件true 代表应用外边距
				
            $('div').html($width+"<br/>"+$height+"<br/>"+$innerwidth+"<br/>"+$innerheight+"<br/>"+$outWidth+"<br/>"+$outheight);
				console.log($('div').get().reverse());
            //返回数组中的指定元素
		})
	</script>
	<body>
		<div></div>
	</body>
```

![](jquery-media\QQ截图20181205211137.png)

#### 位置属性

****

**offset(); 返回一个对象，其中包含了元素与document页面边缘的距离**

**postion(); 获取子元素与定位的父元素之间的相对距离**

```javascript
<html>
	<div id="father" style="position:relative">
    	<div id="son" styl"postion:absolute;top:100px;left:65px"></div>   
    </div>
</html>
<script>
    $(function (){
        $('#son').offset();//{130px,85px}元素距离页面边缘的位置距离
        $('$son').postion();//{100px,65px} 子元素距离定位的父元素之间的相对位置距离
    })
</script>
```



**scrollLeft() 获取与设置元素距离body页面左边的距离**

**scrollTop() 获取与设置元素距离body页面顶部的距离**

~~~html
<script>
    $(function(){
        $('input:text').focus(function(){
            console.log($(this).scrollLeft());
            //获取input元素距离页面左侧的距离。
            console.log($(this).scrollTop());
            //获取input元素距离页面顶部的距离
        })
    })
</script>
<input type="text" value ='js'/>
~~~

### DOM节点操作

#### 包裹节点

**[内容].warp(‘元素’)**

**将指定内容单独使用指定元素包裹起来。**

```html
<script>
    $(function(){
        $('p').warp('.ad');
        /将此页面中的 p 元素中的内容单独包裹进指定的 div 元素中，注意：单独包裹指的是 一个 p 元素一个 div 的包裹起来、
    })
</script>
<div class="ad">
    
</div>
<p>
    华第十八
</p>
<p>
    就死哦啊的南海网ionio
</p>

```

**[内容].warpAll('元素');**

**将指定类型的元素整体包裹进一个元素当中。也就是指定类型的所有元素都被同一个元素包裹进。**

```html
<script>
    $(function(){
        $('p').warpAll('<div></div>')
        /所有的 p 元素被同一个 div 元素包裹起来
    })
</script>
<p>
    就爱速度呢我呢哦
</p>
<p>
    就爱速度呢我呢哦
</p>
```

**[内容].unwarp();**

**取消包裹。调用了此函数的内容，会将之前的包裹效果取消。**

```html
<script>
    $(function(){
        $('p').warpAll('<div></div>')
        /所有的 p 元素被同一个 div 元素包裹起来
        $('p').unwarp();// p 元素取消包裹，恢复自我
    })
</script>
<p>
    就爱速度呢我呢哦
</p>
<p>
    就爱速度呢我呢哦
</p>
```

**元素.wrapInner(‘元素’)**

**作用：将指定元素中的内容使用指定子元素包裹起来**

![](jquery-media\QQ截图20181205203140.png)

#### 修改节点

**  [元素].replaceWith('元素')    ** 

**将指定元素修改为被其他元素**

  **[元素].replaceAll('元素')**    

**使用指定元素替换为被选元素**

```html
<script>
			$(function(){
				$('#ad').click(function(){
					$('p').replaceWith('<a href=#>Check me </a>');
                    //将指定元素替换为所选元素
                    
					$('<h1> 是</h1>').replaceAll('input');
                    //将input元素替换为 h1 元素。
				})
			})
		</script>
	</head>
	<body>
		<p>准备替换</p>
		<input type="text" value="0" />
		<button id="ad">点击</button>
	</body>
```

#### 删除节点

**remove();  直接删除节点，  包括事件也直接删除    **

**detach();  直接删除节点，但是  保留事件    **

**empty(); 直接删除节点中的  内容会保留标签。    **

```html
	<script>
			$(function(){
				$('p').remove();
				//直接删除节点，包括此节点上绑定的事件
				$('span').detach();
				//直接删除节点，但是会保留其事件
				$('strong').empty();
				//删除节点中的内容。会保留标签
			})
		</script>
	</head>
	<body>
		<p> 海山部门明月</p>
		<span> 你是不是傻逼</span>
		<strong> 还在骗自己</strong>
	</body>
```

#### 克隆节点

**[元素].clone(true|false);**

**  true：代表在复制元素内容的同时也会复制其元素的事件处理程序。    **

**false【默认】：代表复制元素的时候不复制其元素的事件处理程序。**

```html
	<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				$('div').click(function(){
						            $(this).animate({borderRadius:'+=5px',fontSize:'+=5px'});
                    //+=5px 代表每次添加5px像素。
					$(this).clone(true).appendTo('body');
					//clone() 将指定DOM对象 克隆
                    //clone(true) ： 代表将其元素的内容也一并克隆。
   //由于clone() 函数将DOM对象也克隆出来代表重新生成一个DOM对象.所以此DOM对象也一并可以被添加或设置其中的属性值。
				})
			})
		</script>
	</head>
	<body>
		<div style="width: 50px;height: 50px;background-color: skyblue;">
			<p>海</p>
		</div>
	</body>

```

#### 追加节点

##### DOM 内部追加

**(选择器).append(内容)  父元素内部  向后    增加子元素。**

**(选择器).prepend(内容)  父元素内部  向前    追加子元素。**

**(内容).appendTo(选择器) 指定子元素内部      向后    追加到指定父元素。**

**(内容).prepend(选择器) 指定子元素内部   向前    追加到指定父元素。**

```html
<script>
    $(function(){
    	var i =1;
        $('#s').click(function(){
        	
            var message = '<li>'+$('input[name=hash]').val()+'</li><br/>';
            	$('ul').append(message);//将子元素向后添加到父元素的内容中
            	$('ul').prepend(i);//将子元素向前添加到父元素的内容中
            	i++;
        $('<span style="color:red">1</span>').appendTo($('ul'));
            //将指定内容向后添加到指定父元素中
         $('<span style="color:red">1</span>').prependTo($('ul'));
            //将指定内容向后添加到指定元素中。
        })
    })
<input type="text" name = "hash"/>
<button id="s">单击</button>
<ul style="list-style:none"></ul>
```

##### DOM 外部追加

**(选择器).after(内容); 将内容向前追加到父元素外部**

**(选择器).before(内容); 将内容向后追加到父元素外部**

**(选择器).insertAfter(内容); 将内容向前追加到父元素外部**

**(选择器).insertBefore(内容); 将内容向后追加到父元素外部**

```html
<script>
    
    $(function(){
        var i = 1;
        $('#ad').click(function(){
            $(this).after(i);//将内容向前追加到父元素外部
            i++;
            $(this).before("win");//将内容向后追加到父元素外部
            $(i).insertAfter($(this));//将内容向前追加到父元素外部
            $('win').insertBefore($(this));//将内容向后追加到父元素外部
           / (选择器).(内容)
           // (内容).(选择器)
        });
    })
</script>
<button id="ad"> Close</button>

```



### DOM元素遍历

#### DOM父元素遍历

**parent()** 

**获取指定元素的   直接父元素    DOM对象。**

```html
<script>
    $(function(){
        $('input').parent().addClass('_main');
        /parent() 返回子元素的直接父元素【li】

        $('input').parent('.father_one').removeClass('.father_one');
		/如果有多个重组的父子元素的相同标签结构，那么此时parent() 可以传入指向直接父元素的类型参数用于指定具体的父元素应用

    })
</script>
<div>
    <from>
    	<ul>
            <li>
            	<input type='text' name='in' value="0"/>
            </li>
            
            <li class="father_one">
            	<input type='text' name='in' value="0"/>
            </li>
        </ul>
    </from>
</div>
```



**parents()** 

**获取指定元素的所有祖先元素，   直到<html>根标签    **

```html
	<style>
			body * {/*body 以下的所有子元素都应用此CSS样式*/
				/*注意:body不算入css父子元素的样式选择当中*/
				width: 500px;
				height: 300px;
				border: 2px solid #000;
				background-color: #AAAAAA;
				padding: 20px;
				margin: 20px;
				list-style: none;
			}
		</style>
		<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				console.log($('span').parents());
				//返回此最底层元素以上的所有祖先元素，直到<html>根标签
			})
		</script>
	</head>
	<body>
		body 太祖父元素
		<div>
			div 曾祖父元素
			<ul>
				ul 祖父元素
				<li>
					li 父元素
					<nav>
						nav 儿子元素
						<span>span 孙子元素</span>
					</nav>
				</li>
			</ul>
		</div>
	</body>
```



![](jquery-media\QQ截图20181206001430.png)

**parentUntil();** 

**返回两个   被选元素    之间的所有祖先元素，也就是   最底层子元素与所选的祖先元素两个元素之间    存在的元素作为目标**

![](jquery-media\QQ截图20181206002602.png)

#### DOM后代子元素遍历

**children(); 返回被选元素的   所有直接子元素    **

**find();返回被选元素的   所有指定后代元素    **

```html
	<script>
			$(function(){
				$('title').text('DOM后代元素遍历');
				$('ul').children().css('list-style','none');
				//children() 返回 ul 下的直接子元素
				$('div').find('li').css('background-color','red');
				//选择 div 元素的指定 子元素
			})
		</script>
	</head>
	<body>
		<div>
			<ul>
				<li>
					<span>
						<input type="button" value="单击" />
					</span>
				</li>
			</ul>
		</div>
	</body>
```

#### DOM同胞元素遍历

**siblings(); 返回被选元素的  所有同胞元素列表    。也可以通过传参代表要寻找到具体的同胞元素。**

**next(); 返回被选元素的  下一个    同胞元素，这个函数只能返回旁边的邻居元素，而不是后面所有的同胞元素。**

**nextAll();返回被选元素的  所有跟随的同胞元素。    **

**nextUntil(); 返回  介于两个元素之间    的所有跟随的同胞元素。如果不添加指定的元素参数效果与 nextAll() 一样。**

**prev(); 返回被选元素的  上一个    同胞元素。**

**prevAll() ; 返回被选元素  前面所有的同胞元素。    **

**preUntil(); 返回  介于两个元素之间    的所有前面的元素，如果不添加指定的元素参数效果与 prevAll() 一样**

```html
<script>
	$(function(){
		$('#bt').click(function(){
		$('p[name = s]').text('Darkness Faded');
		$('p:eq(0)').next().text('This lonely place ');
             // next() 被选元素的下一个邻居元素
                    
		$('span').prev().text('I can`t wait to see you face ');
              //prev() 被选元素的上一个邻居元素
                    
		$('p:eq(1)').nextUntil('p:eq(2)').text('This powerful love is keeping we away');
            //nextUntil，两个被选元素之间的所有同胞元素
                    
		$('span').nextAll('p').text('I wanna see you face ');
            //nextAll() 指定元素后所有跟随的同胞元素，
           //也可以通过传参来指定后面的指定同胞元素
                    
		$('<p>See you vface</p>').insertAfter($('p:eq(2)'));
                    //insertAfter 将指定内容向后添加到元素外部
                    
		$(this).siblings().css({
				'border': '1px solid #ccc',
				'borderRadius':'5px',
				'background-color':'skyblue',
				'fontSize':'14px'
			});//siblings() 选择此元素的所有同胞元素
		})
		$('#bts').click(function(){
			$(this).prev().prevAll().clone(true).appendTo('body');
			//将当前元素的上一个元素(prev()) 的前面所有的同胞元素(prevAll()) 全部连带事件克隆(clone(true))并添加到页面[body]中
            
		$(this).prevUntil($('p:eq(2)')).replaceWith('<div></div>');
//prevUntil() 选择两个元素之间的所有位于前面的元素  replaceWith() 替换HTML元素类型。
				})
			})
		</script>
	</head>
	<body>
		<p name='s'>p 元素</p>
		<div>div 元素</div>
		<p>p 元素</p>
		<span>span 元素</span>
		<p>p 元素</p>
		<button id="bt" type="button">Check me </button>
		<button id="bts" type="button">Clone </button>
	</body>
```

#### DOM 过滤元素遍历

**hasClass(class);判断指定元素是否包含有指定类样式，有则返回true，否则返回false**

````html
<script>
			$(function(){
				$('div').addClass('_com');
				$('#click').click(function(){
					if($('div').hasClass('_com')){
						//如果 div 元素有 _con  类样式返回 true
						$(this).wrap($('div'));
						//将button标签被 div元素包裹起来
					}	
				})
				
			})
		</script>
	</head>
	<body>
		<div>s</div>
		<button id="click"> 单击</button>
	</body>
````



**fiter('obj'); 过滤出与指定选择器匹配的元素。**

**not('obj'); 过滤出与指定选择器不匹配的元素。**

```html
	<script>
			$(function(){
				$('#bg').click(function(){
					$('div').filter('#ofmain').css({
						//filter()过滤出是否是指定选择器的元素 
						'width':'200px',
						'height':'100px',
						'background-color':'red'
					});
					$('div').not('#ofmain').css({
						//now(obj) 过滤出不是指定选择器的元素
						'width':'200px',
						'height':'100px',
						'background-color':'skyblue'
					});
				})
				
			})
		</script>
	</head>
	<body>
		<div id="ofsex"></div>
		<div id="ofmain">
			
		</div>
		<button id="bg">单击</button>
	</body>
```



**is('obj'); 判断被选元素是否是指定元素 ，是返回true 否则返回 false。**

```html
	<script>
			$(function(){
				$('#bg').click(function(){
					if($('p:eq(1)').is('#jss')){
				//is(); 判断所选元素是否是指定元素，是返回 true 否则返回 false
						$('p:eq(1)').add('<span></span>').text('true');
						//add('<span></span>') 添加一个HTML标签DOM对
					}
				})
			})
		</script>
	</head>
	<body>
		<p id="js"></p>
		<p id="jss"></p>
		<button id="bg">单击</button>
	</body>
```

**has(); 判断指定元素是否包含有指定子元素。**

```html
<script>
			$(function(){
				$('#samp').has('div').text('This is lonely place!');
				//has() 判断所选元素中是否包含有指定元素
			})
		</script>
	</head>
	<body>
		<samp id="samp">
			<div>s</div>
		</samp>
	</body>
```

## jQuery 之DOM事件

jQuery的事件使用与JavaScript语言的事件使用程序相同，只不过jQuery在定义事件的时候，**不需要加入'on'定义监视器**，其已经默认将其事件监听。其次，jQuery的事件除了可以定义回调函数之外，还可以定义数据，用于在此事件处理程序当中使用。如: **  $(this).click({name:'阿西吧'},function(){})    **

**  格式：事件('数据'，回调函数);    **

  **由于事件处理程序是由事件对象[event]产生的，所以在事件处理程序当中设定的数据也同样是由事件对象来管理的，也只能由事件对象来进行调用。而事件处理程序设定的数据都是存入在Event事件对象的data数据区域中的,而data数据区域当中的数据对象都是以json格式进行存储转换的**    

如：

~~~~html
<script>
	$(function(){
        $('div').click({name:'大王',address:'湖南'},function(e){
            console.log(e.data);
            console.log(e.data.name);
            console.log(e.data.address);
            e.data 
            // data 区域 事件对象用于存储事件处理程序中设定的数据值,其中可以存储函数，变量等数据。
        })
	})
</script>
~~~~

![](jquery-media\QQ截图20181206213244.png)

### mouseover () 鼠标经过事件

**此事件在鼠标移动到选取的元素以及其子元素上时都会触发**

### mouseenter() ;鼠标经过事件

**事件只在鼠标移动到选取的元素上时触发，在其子元素上并不会触发。**

```html
<script>
	$(function(){
		var x=0,y=0;
		$('#main').mouseover(function(){
			//mouseover 鼠标经过事件，此事件不管是经过被选元素上还是其子元素上都回生效。
				$(this).children('span').text(++x);
		})
		$('#main_two').mouseenter(function(){
			//mouseenter鼠标经过事件，此事件只有当鼠标经过被选择的元素上时才生效，子元素不算入其中。
				$(this).children('span').text(++y);
		})
	})
		</script>
	</head>
	<body>
		<div id="main" style="width: 300px;height: 200px;background-color: #ccc;float: left;">
            
				<center>mouseover:</center>
            
			<span style="display:block;width: 200px; height: 100px;background-color: skyblue;margin: 50px auto;">
			</span>
		</div>
		<div id="main_two" style="width: 300px;height: 200px;background-color: #ccc;float: right;">
            
				<center>mouseenter:</center>
            
			<span style="display:block;width: 200px; height: 100px;background-color: skyblue;margin: 50px auto;">
			</span>
		</div>
	</body>
```

### **focus();获取焦点事件** 

**  当元素获取焦点【当通过鼠标点击被选元素或者是通过Tab键定位到被选元素上时】，发生focus()事件。    **

**blur(); 当元素失去焦点时，发生失去焦点事件。**

```html
<script>
	$(function(){
		$('input[name=user]').focus(function(){
			$(this).css('border','1px solid skyblue');
		//focus() 获取焦点事件，当鼠标点击或者是Tab键定位到被选素上的时候产生focus事件
		})
		$('input[name=user]').blur(function(){
			$(this).css('border','1px solid red');
			})
		})
		</script>
	</head>
	<body>
		<input type="text" name='user' /><br />
		<input type="text" name='pwd' />
	</body>
```

### 统一注册/取消事件

#### **$(‘parent-selector’).on();【重点】**

**格式：$(‘parent-selector’).on('事件名','child-selector',{data数据},'自定义函数',map);**    

作用：.on注册事件的作用可以将一个或多个事件统一注册在多个元素身上。

.on统一注册事件

语法：$('元素')on('事件',function (){})

在使用.on()统一注册事件给自身时， 不支持**动态注册**，也就是说，只能在代码中事先定义好元素的on事件，不能在使用代码动态创建了元素之后，再使用.on()事件为其注册。

如：绑定一个事件

```javascript
<div id="father">
		<div id="son"></div>
</div>
<script>
	$(function (){
				$("#father").on('click',function (){
					console.log(this)
					console.log(1)
                    //绑定一个事件
				})
	})
			                
</script>
```

绑定多个事件，【以对象键值对的形式来传递表示】

```javascript
<div id="father">
		<div id="son"></div>
</div>
<script>
	$(function (){
                $("#father").on({
                    'click':function (){
                        console.log("鼠标单击事件")
                    },
                    'mouseover':function (){
                        console.log("鼠标移入事件")
                    }
                    ...
                })
                
	})	                
</script>
```



.on委托事件注册

**语法：$('父元素')on('事件','子元素列表',function (){})**

**使用父元素将多个事件注册，且同时定义到一个子元素身上，由子元素触发。而在事件处理程序当中，this则代表其子元素。，但是在使用.on事件给子元素注册事件时，支持动态注册**

```javascript
	<div id="father">
			<div id="son"></div>
		</div>
		<script>
			$(function (){
				$("#father").on('click','div',function (){
					console.log(this)
					console.log(2)
				})
			})
		</script>
```

委托注册原理：

由于是父元素注册事件，由子元素触发，按照事件冒泡的原理，当子元素与父元素注册了同一个事件的时候，子元素触发事件时会连带着父元素的事件一起触发，从而达到委托注册。

.on自定义事件

自定义事件的创建只需要提供自定义事件名称以及其回调函数即可，只不过需要没有触发时机【如单击，双击】

```javascript
$(function (){
 	$('#one').on('Close',function (){自定义回调函数})///自定义CLose事件
 })
```

#### $(‘selector’).off(); 

**作用：移除元素身上的一个或所有事件。无参数为移除所有注册的事件，给定指定事件名作为参数表示为移除此事件。**

参数：指定事件名。

取消元素使用 .on() 注册的事件的效果。

```html
	<script>
			$(function(){
	$('.log').on('click mouseover','p',{name:'sw',age:1},function(e){
					$(this).text(e.data.name);//this 代表子元素
				});
			})
        setTimeout(function(){
			$('.log').off();//取消此元素身上的所有事件
		},2000)
        setTimeout(function(){
			$('.log').off('click');//取消此元素身上的鼠标单击事件
		},4000)
		</script>
	</head>
	<body>
		<div class="log">
			<p>Hold on you!</p>
			<span>Hold on you!</span>
		</div>
	</body>
```

#### $('').trigger(EventName)事件触发

在一般情况下，JS的事件都是内置并且规定了触发时机的，例如鼠标单击/双击时触发，而当有时候JS内置的事件不够用或者对于需求开发来说并不够的时候，比如说要用户三次点击再触发某个事件，这时候就需要我们自定义事件，并且规定其触发时机，这时候就需要用到$('').trigger。

参数：EventName：自定义事件名。

此函数的作用：给定一个自定义或者内置的事件名称，当某个条件满足的时候由此函数来触发给定事件。

代码示例：

```javascript
<button id="btn">点三次触发</button>
		<div style="width: 100px;height: 100px;border: 1px solid red;"></div>
	
		<script>
			$(function(){
				//首先设置好要被触发的元素的自定义事件
				$('div').on('HTML',function (){
					$('div').css("background-color","red")
				})
				var i =0;
				$('#btn').on('click',function (){
					if(i==3){//条件满足
						$('div').trigger('HTML')//由元素来触发其事先定义好的事件
					}
					i++;
				})
				
			})
		</script>
```

由以上可以发现，trigger() 事件触发器，往往是让代码来控制事件的触发流程，而不是依据事件的触发时机来控制。

### 多个事件绑定

#### 多个事件的函数映射

**元素的事件函数map映射:通过bind(事件:回调函数)的形式来完成。**

**所谓元素对象的事件映射，其实就是以key:value的映射键值对形式来定义事件与回调函数之间的关系，key: 事件,value: 回调函数。以此形式来完成多个事件的定义与触发。**如：

```html
	<script>
			$(function(){
				$('div').bind({
					mouseover:function(){
						$(this).css('border','2px solid blue');
						//mouseover:function(){}回调函数
					},
					mouseout:function(){
						$(this).css('border','2px solid pink');
					},
					click:function(){
						$(this).css('border','2px solid red');
					}
				})
				//所谓元素对象的事件映射，其实就是以key:value的映射键值对形式来定义事件与回调函数之间的关系，key: 事件,value: 回调函数。
				//以此形式来完成多个事件的定义与触发。
			})
		</script>
	</head>
	<body>
		<div style="width: 100px;height: 100px;background-color: #DAA520;">
			
		</div>
	</body>
```

#### 多个事件的链式写法

**由于事件也是对象，所以同样可以通过链式写法来完成多个事件的定义**。如:

```html
<script src="../JQuery/jquery-3.3.1-mini.js"></script>
<script>
	$(function(){
		$('p').mouseover(function(){
					$(this).css('color','red');
		}).mouseout(function(){
					$(this).css('color','');
		}).click({name:'海',age:15},function(e){
			$(this).html("<span>"+e.data.name+""+e.data.age+"</span>");
            //添加子元素
			$(this).wrap("<div></div>");//被指定元素包裹
			});
		})
		</script>
	</head>
	<body>
		<p>This is a lonely place!</p>
	</body>
```

![](jquery-media\QQ截图20181207112750.png)



#### bind(event,data,function(),map);

此函数可以一次性设定多个事件以及其处理程序。    

`要为元素定义的一个或多个事件，多个事件之间使用空格隔开。如：'mouseove mouseout'。   `

**data：      规定在其事件处理程序当中要传入的参数数据。【可选】    **

**function():      多个事件的回调函数。    **

**格式：[元素].bind('事件对象',{data数据},function(){回调函数})**

```html
<script>
	$(function(){
		$('p').bind('mouseover mouseout',{name:function(){return '黄开军';},age:function(){return 15;}},function(e){
			console.log(e.data.name());
			console.log(e.data.age());
			$(this).addClass('a');
			$(this).css('color',"gray");//灰色
		})
//bind() 函数。作用：可以为指定元素一次性绑定一个或多个事件，并且可以同时调用其回调函数。
//语法格式：[元素].bind('事件',{data数据},function(){回调函数},map 函数的映射)
		})
	</script>
</head>
<body>
	<div class="a">asd
		<span style="line-height: 100px;">haifnioandoaksndo</span>
		<input type="text"  style="height:20px;line-height: 100px;" />
		<!--//line-height 一般用于定义文字[行内元素]的之间的高度，也就是上下间距隔开的距离。用于行内元素的上效果一致.且如果行内元素没有设定高度，那么line-height会自动将其撑开
		-->
	</div>
	
</body>
```

#### $(selector).unbind(); 取消元素的事件处理程序

此函数的作用是取消被选元素的所有定义的事件以及其处理程序。

```html
<script>
	$(function(){
		$('div').bind('click',{name:'黄',age:15},function(e){
			$(this).text(e.data.name);
			setInterval(function(){
				$('div').css('background-color','#ccc');
					//$(this) == Object[window] ，
                	//这是因为每个function() 当中都是重新定义环境对象的，只有通过链式结构才能得知上层的具体环境对象。
				},500);
				$('div').css('background-color','red');
			})
			$('div').mouseout(function(){
				$('div').unbind();//鼠标离开时，清除此元素的所有事件处理程序
			})
		})
	</script>
	<body>
		<div style="width: 100px;height: 100px; background-color: red;"></div>
	</body>
```

#### $(selector).delegate();

**格式：$(selector).delegate(child-selector，event，data数据,function(){},map);**

**作用：通过父元素同时将多个事件绑定到其一个子元素身上。**

此事件与.on() 事件不同的是：  子选择器在前，事件对象在后。</span>

```html
<script>
		$(function(){
$('._main').delegate('span','click',{fly: 'I can to fly at sky！'},function(e){
				$(this).text(e.data.fly);
				//格式排列： delegate('子选择器','事件对象',data数据,回调函数,)
			})
		})
	</script>
	<body>
		<div class="_main">
			<span style='color:red;'>
				<button>cat</button>
			</span>
		</div>
	</body>
```

### .hover() 事件

此事件为鼠标经过事件，其定义当鼠标经过元素身上时要定义两个分别代表mouseenter()与mouseleave()事件的回调函数。也就是说hover() 一个事件就拥有着mouseenter() 与 mouseleave()两个事件的触发效果与定义事件处理程序的功能。如: hover() == mouseenter() & mouseleave() 。

注意：如果只定义一个函数，那么 mouseenter()  与 mouseleave() 两个事件都执行此函数。

**语法格式： $(selector).hover(inFuntion(鼠标经过),outFuntion(鼠标离开));**

$(selector).hover(...). 等同于 $( selector ).on( "mouseover mouseout", ...);

```html
<script>
$(function(){
	$('#color_main').hover(function(){
					clearInterval(timer);
					timer = setInterval(function(){
						var color = '#'+					  (Math.random()*0xffffff<<0).toString(16);//随机生成颜色码
						//环境对象：window ： 当前文件就代表window对象。
						//setInterval 是一个函数，在没有任何自定义DOM对象支持的情况下，所以默认函数的环境对象都为window对象。所以此处的this代表window对象。
						$('#color_main').css('background-color',color);
					},500);
					/鼠标经过事件的处理程序
				},function(){	
					clearInterval(timer);
					$('#color_main').css('background-color','');
        			/鼠标离开事件的处理程序
				})
			})
</script>
<div id="color_main"></div>
```

### .change() 表单子标签内容改变事件

```html
<script>
	$(function(){
		$('input[type=text]').change(function(){
	//change() 事件，当表单子标签对象内容发生改变的时候就会触发此事件，并执行处理程序
				$(this).css('border','2px solid #ccc');
			})
		})
</script>
<body>
	<input type="text" value="0"/>
</body>
```

### event事件对象的属性

### Event事件对象的属性

在事件当中，每次触发一个事件都会产生一个事件对象，以参数e表示，此对象中包含着的是事件触发的坐标，时机以及类型。其中还有存储数据区域CDATA。在用户传递自定义数据的时候，使用e.data获取。并且每个事件对象当中都将事件触发的类型以及时机为其分类。如：

鼠标事件

| e.which  | 获取到元素身上触发的事件的鼠标与键盘的ASCII值，鼠标左键为1 滚轮键为0 右键为2** |
| -------- | ------------------------------------------------------------ |
| e.button | 当触发鼠标单击事件时，判断用户按下的是三个鼠标左，中，右键，其分别代表0，1，2 |

键盘事件

| e.keyCode | 获取代表指定键盘按键的ASILL值。取值：ASILL值 |
| --------- | -------------------------------------------- |
| e.altKey  | 判断用户在触发事件时是否按下Alt键            |
| e.ctrlKey | 判断用户在触发事件时是否按下Ctrl键           |

通用

| e.data          | 获取用户在触发事件时传递的自定义参数信息数据                 |
| --------------- | ------------------------------------------------------------ |
| e.toElement     | 获取触发当前事件的元素标签以及其id名                         |
| e.originalEvent | 指向原生JS的事件对象，描述：在jQuery当中，已经对原生JS的Event事件对象做出了标准化处理，其中封装的是与原生JS事件对象不同的事件对象，而为了让用户还能使用到原生JS的事件对象，就将原生JS事件对象的所有属性封装到了.originalEvent此属性当中，如果用户还想使用原生JS的一些属性，可以通过此属性来指向。 |
| e.cancelable    | 判断事件是否已经触发e.preventDefault 而取消了默认行为，如果是则返回true，否则返回false |
| e.clientX       | 触发的元素在屏幕上的X轴位置，返回number值                    |
| e.clientY       | 触发的元素在屏幕上的 Y轴位置，返回number值                   |
| e.pageX         | 触发的元素在页面上的 Y轴位置，返回number值                   |
| e.pageY         | 触发的元素在页面上的 Y轴位置，返回number值                   |
| e.offsetX       | IE特有，鼠标相对于触发事件的元素位置，以元素盒子模型的左上角为参考点，如果有border， 可能出现负值【因为盒子模型不包括border】，返回其X轴值 |
| e.offsetY       | IE特有，鼠标相对于触发事件的元素位置，以元素盒子模型的左上角为参考点，如果有border， 可能出现负值【因为盒子模型不包括border】，返回其Y轴值 |

**e.type: 获取到当前触发的事件的类型，如键盘按下事件 :  type : 'keydown'.**

![](jquery-media\QQ截图20181208230625.png)

**e.target.nodeName; 获取到触发事件的元素名称，以大写形式显示**

![](jquery-media\QQ截图20181208232238.png)

**e.pageX; 获取到鼠标相对于最左侧的位置**

**e.pageY; 获取到鼠标相对于最顶部的位置**

```html
<script>
	$(function(){
		$('#keydown').keydown(function(e){
			//keydown 键被按下时
			var span = $('<span></span>');
			span.text(e.which).appendTo('body');
			$('input[type=text]').val("事件类型："+e.type);
			//e.type: 元素触发的event事件对象的类型属性
			//e.which 获取到元素身上触发的事件的鼠标与键盘的ASCII值，鼠标左键为1 滚轮键为0 右键为2
		})
		$('#keydown').keyup(function(e){
			if(e.ctrlKey == true){
		//获取键盘事件的内置属性 Ctrl shift alt 判断是否按下此三个键
				$('input[type=text]').val('');
				}
			})
		$('input[type=text]').change(function(e){
			$('input[type=text]').val('触发元素'+e.target.nodeName);
				// e.target.nodeName : 获取到触发事件的指定元素本身。以大写形式显示。
			})
			$('button').focus(function(e){
				var span = $('<span></span>');
				span.text(e.which).appendTo('body');
			})
			var span = $('<span></span>');
			$(document).mouseover(function(e){
				span.text("鼠标X轴："+e.pageX+"鼠标Y 轴"+e.pageY).appendTo('body');
					//e.pageX 获取到鼠标的X轴【相对于页面最左侧】
					//e.pageY 获取到鼠标的Y轴【相对于页面最顶部】
				})
			})
		</script>
	</head>
	<body>
		<input type="text" />
		<button id="keydown">Check this</button>
	</body>
```

#### 阻止元素的默认行为

**e.preventDefault();** 

调用此函数，当元素发生事件行为的时候会将其元素的功能取消。比如：取消<a 标签的链接功能，或者取消submit的提交数据功能。而阻止元素的默认功能有以下两种：

e.preventDefault(); 执行此函数，会取消用户

return false; 创建一个函数，当指定元素被选中时指向其功能，将函数return false会组织元素的功能行为

```html
<script>
			$(function(){
				$('a').click(function(e){
				e.preventDefault();
			//当a 元素发生点击事件，其默认的超链接动作开始时，组织a 标签元素的超链接动作
					//return false;//传统的阻止元素默认行为的方式。
				})
			})
		</script>
	</head>
	<body>
		<a href="http://www.baidu.com">
			<button>百度一下，你就知道</button>
		</a>
	</body>
```

#### 阻止子元素的事件冒泡行为

**e.stopPropagation();** 

正常情况下，子元素拥有与父元素相同的事件，当子元素发生此事件时会产生事件冒泡行为，连带着父元素的相同事件一并触发。

此函数应用在子元素身上，可以避免子元素的事件发生冒泡行为连带着父元素的事件一并触发。

```html
	<script>
			$(function(){prev
				$('#outer').click(function(e){
					console.log($($(this)));
				})
				$('#inner').click(function(e){
					console.log($(this));
					e.stopPropagation();
				})
				$('#core').click(function(e){
					console.log($(this));
					e.stopPropagation();//阻止子元素的事件冒泡行为
				})
			})
		</script>
	</head>
	<body>
		<div id="outer" class="box">
			outer
			<div id="inner" class="box">
				inner
				<div id="core" class="box">
					core
				</div>
			</div>
		</div>
	</body>
```

### trigger('事件')

一般事件的定义都是被动触发所执行的，但是此函数能让事件主动触发并执行 CallBack 回调函数。

作用：在给元素定义了一个事件的前提下，操作元素执行此函数并给定指定事件名，表示为主动触发一次 该事件以及其 CallBack 回调函数，不需要触发介质。

代码示例：

```javascript
/*示例一：*/
$(window).on("resize",function (){
    console.log(1)
}).trigger("resize")
/*
本来要当窗口宽度发生变化时，才会执行 console.log(1)这条语句的回调函数，但是调用了 trigger("resize") 函数，并指定了 “resize” 事件之后，就出主动触发一次 resize 事件并执行回调函数。*/

/*示例二*/
$(window).on("click",fucntion (){
    console.log("click")
})
/*....【若干条语句后】....*/
$(window).trigger("click") 
// 哦豁，检测到 window 对象有绑定 click事件以及回调函数，直接主动触发 click 事件并执行回调函数
```

## 链式编程	

使用jQuery框架进行开发有一个很重要的编程方式，链式编程，此编程方式能够书写出一连串的代码来一次性完成许多操作。’

如：

```javascript
$(function (){
    $('#div').width(200).height(200).prevAll().css("width","200px")...
})
```

以上代码还可以往后书写使用一行代码将多个DOM元素的CSS属性一并设置完成。

原理：

在每个jQuery对象封装的简化方法如width()当中，都会返回一个伪数组，其中包含的是调用了简化方法【width()】DOM标签转换的jQuery对象，如果再往后进行.式书写，则会在此伪数组中查找其中的元素，以第一个元素为目标从中寻找jQuery的简化方法并调用，然后第二次，第三次以此类推，只要简化方法返回的还是jQUery对象那么就能一直往下进行链式编程。

代码示例

```javascript
		<div style="width: 100px;height: 100px;border: 1px solid red;"></div>
		<button id="btn">点三次触发</button>
		<div style="width: 100px;height: 100px;border: 1px solid red;"></div>
	
		<script>
			$(function (){
				
				console.log($('div').width(100))//[[div]...]
				console.log($('div').prevAll()[0])//伪数组中的第一个元素  <button id="btn">点三次触发</button>
			})
		</script>
```



### **end();**

**将匹配的元素/元素集合列表退回到上一次的状态。**

**将匹配的元素/元素集合列表退回到上一次指的就是   当使用选择器匹配指定元素的时候，如果匹配元素使用链式结构调用了一些函数使得元素产生了一些状态，此时使用了end() 就会退回一次函数的调用，让其上一次因为函数调而产生的状态取消，简单理解就是减少一次 end() 函数前面的函数调用。    ** 

```html
<script>
	$(function(){
	   $('#bg').click(function(){
        $('div').text('调用此函数使得div元素产生了状态的改变').css('background-color','skyblue').siblings('button').end().css('border','1px solid red');
// 相当于是将.siblings('button').end() 去掉。
//end()函数，使元素退回上一次的状态。此函数在哪个位置就会将其前面所调用的函数删除取消效果。
				})
			})
		</script>
	</head>
	<body>
		<div></div>
		<button id="bg">单击</button>
	</body>
```

![](jquery-media\QQ截图20181206191108.png)

### 显示迭代each()

此函数的作用：迭代遍历一个元素集合列表，为每一个遍历到的元素执行一次函数。相当于是foreach。

语法：$('selector').each(fucntion (index,element){})

参数：

index ： 遍历到的每个元素的索引值

element：遍历到的每个DOM元素，如果要调用jQuery方法，需要将其转换为jQuery对象$(element)

代码示例：

```javascript
<ul id="ullist">
			<li></li>
			<li></li>
			<li></li>
			<li></li>
			<li></li>
			<li></li>
		</ul>
  <script type="text/javascript" src="../jQuery/jquery-3.3.1.js" ></script>
	<script>
			$(function (){
				$('#ullist').children().each(function (index,element){
					$(this).width(300).height(20).css({
						"background-color":'pink',
						"opacity":index/10,
						"list-style":"none"
					})
				})
			})
		</script>
```

each() 方法的主要作用是为了遍历 DOM元素的伪数组，与 forEach() 函数不同的是，它可以兼容低版本浏览器，所以在权衡利弊之下，如果想要兼容低版本就使用 $().each() 方法，如果不需要则继续使用 forEach()

将 $() DOM元素伪数组转换为 JS 原生数组对象：

```javascript
[].slice.call($('div')).forEach(function(item,index){
    console.log(item)
})
```

之所以以上结果能够实现将 jQuery 的伪数组转换为原生JS的数组，是因为：

 `slice` 是 Array 原型对的实例方法，内部会对调用者 `[]` 进行一次循环，并最终将循环出来的  `item` 组成一个数组返回，并再次调用 `call` 方法指定jQuery的伪数组，将jQuery 伪数组中的每个伪元素的  this 都指向前面的 `[]` 这样就相当于是，借助 `[].call()` 来代替 jQuery 伪数组调用 `slice` 方法并最终返回数组。

## jQuery的动画特效

#### 隐藏与显示

**.hide(number,easing, function(){}); 隐藏元素。**

**.show(number, easing,function(){}); 显示元素。**

**number: 隐藏或显示元素需要的时间速度。【可选】**

可选值： 毫秒  	slow fast

**easing:  规定动画在元素的不同点上时的执行速度【可选】。**

默认值： swing : 开头/结尾慢，中间快

linear： 匀速移动

**function(){} : 当元素隐藏或显示时执行的回调函数。【可选】**

```html
		<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				$('#bg').click(function(){
					$('div:eq(0)').hide(2000,function (){
						name:function name(){
							alert($(this).__proto__.constructor);
							//constructor 返回元素的构造器内容
							//当hide() 函数执行完毕，元素完全隐藏的时候执行的回调函数
						}
						name();
					}).show(3000,function(){
						age:function age(){
							alert($(this).__proto__.isPrototypeOf());
						}
						age();
					});
					//链式写法： 2 秒之后隐藏元素  3 秒之后显示元素
					//由此可以发现：链式写法，其实是相对于每个调用的执行函数来说前面其实都是DOM对象本身，而并不是看上去的前面是函数在调用
					
				})
			})
		</script>
	</head>
	<body>
		<div style="width: 200px;height: 200px;border: 2px solid #885646;background-color: #ccc;">
			
		</div>
		<button id="bg">单击</button>
	</body>
```

**.toggle(number,function(){})；** 

hide() 和 show() 之间的切换，当元素第一次触发toggle() 事件的时候，效果为 hide() ，第二次为show() ；

number: hide() 与 show() 函数执行需要的时间。

function(){}. 当元素触发toggle() 函数的时候，无论是切换hide() 还是 show() 函数都会执行此回调函数。

```html
	<script src="../JQuery/jquery-3.3.1.js"></script>
		<script>
			$(function(){
				$('#bg').click(function(){
	//toggle() 切换hide() 与 show() 两个函数，第一次为 hide() 第二次为 show()
					$('#main').toggle(2000,function(){
						alert('a');
//toggle() 函数的执行回调函数。当元素触发toggle() 函数的时候 hide() 与 show() 函数切换时都会执行此回调函数。
					});
				})
			})
		</script>
	</head>
	<body>
		<div id="main"></div>
		<button id="bg">单击</button>
	</body>
```

#### 滑动动画效果

**.slideDown(number,function(){});让元素向下滚动显示出来。**

**.slideUp(number,function(){});让元素向上滚动显示出来。**

**.slideToggle(number,function(){}); 切换 .slideDown() 与 .slideUp() 两个函数。根据元素自身的显示状态而定，如果元素显示的，那么就切换为.slideUp() 函数，否则反之。**

number: 滑动动画效果执行的速度

function(){}: 滑动动画效果执行完毕后调用的回调函数。

```html
	<script>
			$(function(){
				$('title').text('滚动动画效果');
				$('.column a').click(function(e){
					$('.dialogs dialog').stop().slideToggle(2000);
					$('.dialogs').stop().slideToggle(2000,function(){//回调函数
						//slideToggle()  .slideDown() 与 .slideUp() 函数之间的切换。根据元素自身的状态而定，如果元素是显示的那么就切换为 .slideUp()  
						//否则切换为 .slideDown()
						alert('a');
					});
					e.preventDefault();
				})
				$('.dialogs a').click(function(e){
					$('.dialogs dialog').stop().slideToggle(2000);
					//由于  dialog 组件 不会随着父元素的显示顺序而控制，所以此处单独制定 dialog 标签的显示控制
					$('.dialogs').stop().slideToggle(2000);
					//.stop()避免同时多次执行动画效果
					e.preventDefault();//阻止元素的默认行为
				})
			})
		</script>
	</head>
	<body>
		<div class="column"> 
			<a href="http://www.baidu.com" style="color: skyblue;">查看</a>
		</div>
		<div class="dialogs">
			<a href="#">[x]</a>
			<dialog open="open" style="width:130px;height:100px;margin: 50px auto;border: 1px solid salmon;background-color: #428855;display: none;">
				钱不够<br />演员未定<br />剧本暂无<br />敬请期待！！！
			</dialog>	
		</div>
	</body>
```

#### 淡入淡出效果

**fadeIn(speed,easing,function(){}); 淡入显示效果；**

**fadeOut(speed,easing,function(){}); 淡出隐藏效果；**

**fadeToggle(speed,easing,function(){}); 随着元素的显示状态而决定切换淡入或淡出效果。**

**fadeTo(speed,opcity,easing,function(){}); 执行淡入淡出效果的同时，设置其淡入/淡出的最终透明度，此函数的执行相对于元素的显示状态而定，如果元素为显示，那么fadeTo() 的功能则为隐藏，否则反之**  

speed: 淡入/淡出动画效果执行的速度。

easing:  淡入/淡出动画效果的运动类型。默认：swing 开头/结尾 速度慢，中间快。 linear：匀速执行

function(){}: 淡入/淡出动画效果执行完毕后调用的回调函数。

opcity: 元素执行淡入/淡出动画效果的透明度，取值0-1。

注意：fadeIn()/fadeOut() 的链式写法需要注意元素的显示状态，一般在元素显示的时候，是先隐藏 fadeIn() 再显示 fadeOut(); 淡入淡出效果，可以理解为元素 淡入，渐渐进入到页面中显示，淡出，从页面内部渐渐隐藏。

注意：如果fadeToggle() 函数设定了回调函数并执行了的话，那么其fadeToggle() 函数会在执行完回调函数之后停止切换淡入/淡出的动画效果。

```html
	<script>
			$(function(){
				$('title').text('淡入淡出效果');
				$('#bg').click(function(){
//					$('#main').fadeOut(2000).fadeIn(2000);
					//由于元素默认是显示，所以显示淡出隐藏，再淡入显示。
//					$('#main').fadeToggle(2000,function(){
//						alert('a');
//					});
					$('#main').fadeTo(2000,0.5,function(){
						alert('a');
						//根据元素的显示状态而定，此函数的执行效果，如果元素为显示。那么则指向淡出效果，如果元素隐藏，那么执行淡入效果。
					});
				})
			})
		</script>
	</head>
	<body>
		<div id="main" style="width: 200px ;height: 200px; background-color: #205206;border: 2px solid red;display: none;"></div>
		<button id="bg">单击</button>
	</body>
```

#### .animate() 自定义动画效果

格式语法：元素.animate(style,speed,easing,function(){});

style: 【必选】此参数规定元素执行动画效果的CSS3样式属性。以**小驼峰的形式书写**，**多个属性使用{}涵盖**，并且属性名称与属性值以**[ key :  value ] 键值对**的形式展现。

speed: 动画效果执行的速度，时间，以毫秒为单位。

easing： 动画效果执行的动画类型。swing 默认 。

function(){} ，动画效果执行完毕之后调用的回调函数。

```html
	<script>
			$(function(){
				$('#_main').click(function(){
					$('#main').animate({
						width:'500px',
						height:'500px',
						marginTop:'200px',
						opacity:'0.7'
					},3000,function(){
						alert('a');
						//动画结束时执行的回调函数
					});
				});
				$('#_mains').click(function(){
					$('#main').stop();
				})
			})
			$(this).backgroundColor
		</script>
	</head>
	<body>
		<button id="_main">单击</button>
		<button id="_mains">单击</button>
		<div id="main" style="background-color: red;"></div>
	
	</body>
```

注意：以下属性是在animate() 当中被支持能使用的：

```html
边框：
borderWidth
    * borderBottomWidth
    * borderLeftWidth
    * borderRightWidth
    * borderTopWidth
    * borderSpacing
外边距：
    * margin
    * marginBottom
    * marginLeft
    * marginRight
    * marginTop
内边距：
    * padding
    * paddingBottom
    * paddingLeft
    * paddingRight
    * paddingTop
宽高：
    * height
    * width
    * maxHeight
    * maxWidth
    * minHeight
    * maxWidth
字体：
    * font
    * fontSize（在animate函数的css参数指定并不同于标准css属性，例如这个css标准是：font-size。同理上面很多也是这样的情况）
位置：
    * bottom
    * left
    * right
    * top
首行缩进：
    * letterSpacing
    * wordSpacing
行高：
    * lineHeight
    * textIndent
背景/外边框：
         * backgroundPosition
         * outlineWidth
透明度：
     * opacity
除了以上属性可以被animate() 中使用，其他如Color，backgroundColor 等都不可使用
```

## 插件

在很多jQuery开发中，由于一些jQuery的方法不支持某些需求，例如: animate() 函数不支持backgroundColor 背景色的转换，这时候就需要用到插件来辅助完成。

插件库网址：http://www.jq22.com/

通过颜色等其他插件来辅助完成一些jQuery的功能扩展

在使用插件的时候，一般某个插件部分的功能函数调用名称就与CSS的选择器名称一致。

#### 自定义封装插件

##### 自定义背景色插件

代码示例：

```javascript
$(function ($){
	//实例方法：存储在jQuery对象的prototype原型当中，只有实例对象使用时通过__proto__查找到此属性
	$.fn.bgColor_in = function (color){
		$(this).css("backgroundColor",color)
		return  this
		//返回调用者对象，以可以使用JQuery对象进行链式编程
	}
	//静态方法：直接定义在jQuery对象身上。只有jQuery对象能使用
	$.bgColorin = function (color){
		$(this).css("backgroundColor",color)
		return  this
	}
}(jQuery))
//创建一个自执行函数【匿名函数】，当此JS文件被引入的时候会自动执行，不需要被调用。


<div id="main"></div>
		<script>
			$(function (){
				$('#main').width(100).height(100).bgColor_in("red")
			})
</script>
```

自定义封装插件的实现思想其实就是设定一个自执行函数，并且按照需求封装指定的参数以及其功能，再返回当前的this调用者，以表示jQuery对象可继续进行链式编程，由此，自执行函数的强大功能也体现出来，**自执行函数的优势：自动执行，不需要被调用，与函数作用一致。**

##### 自定义生成表格插件

代码示例：

```javascript
//自定义表格生成插件
/**
 * @param arrThead 表格头内容
 * @param arrTbody 表格主题内容
 * */
$(function ($){
	$.fn.tables = function (arrThead,arrTbody){
		var  table  = []
		table.push('<table border="1">')
		//表格头内容
		table.push('<thead>')
		table.push("<tr>")
		for(var i =0;i<arrThead.length;i++){
			table.push("<th>")
			table.push(arrThead[i])
			table.push("</th>")
		}
		table.push("</tr>")
		table.push('</thead>')
		//表格主题内容
		table.push("<tbody>")
		for(var p = 0 ; p<arrTbody.length;p++){
			table.push("<tr>")
			table.push('<td>'+(p+1)+'</td>')
			for(var key in arrTbody[p]){
				table.push("<td>")
				table.push(arrTbody[p][key])
				table.push("</td>")
			}
			table.push("</tr>")
		}
		table.push("</tbody>")
		table.push('</table>')
		this.html(table.join(""))
     //调用者为div元素，html组成div元素中的内容，利用join方法将其数组中的元素一个个按照列表拼接起来编写入div中组成表格
	}
}(window.jQuery))
/*
 实现思路：传递进方法中的每个参数都是以数组的形式传递的，表格头内容只需遍历其表格头数组并同时创建其相应的行列即可
 而表格体内容， 由于表格体内容是以对象的形式传递的，就将每个对象视为一行，其中的键值对属性内容视为一个个列，以此进行双重遍历。
 * */

//使用：
<div id="main"></div>
<script>
$(function (){
	$('#main').width(300).height(200).tables(["序号","姓名","年龄","虚岁"],[{
			name:"huang",age : 20, s:10},
			{name:"huang",age : 20, s:10},
			{name:"huang",age : 20, s:10}
	])
})
</script>

```



## 细节：

#### 一、根节点的应用范围

~~~
window：包括HTML页面，标题，滚动条，以及body等其他一些属性
~~~

~~~
document：HTML页面以及其中的一些元素DOM对象，包括body，head等头元素，document就相当于此HTML整个页面
~~~

~~~
body ：在显示页面中存在的范围之内
~~~

~~~javascript
getBoundingClientRect().top//获取元素在当前页面顶部的位置。
~~~

~~~
window.innerWidth
window.innerHeight 
获取浏览器窗口的宽高，需要注意的是会包含进控制台
~~~

~~~css
visibility： visible;[可见|默认] hidden[隐藏]...：设置元素的显示属性
~~~

```html
a.on {} 此CSS样式选择代表会将on 这个calss类样式只能应用到 <a> 标签上。on
li * {} 此CSS样式选择代表会将li 以及其之下的所有子元素都应用此样式。
```

```html
在JavaScript代码当中，如果定义了一个元素的事件，这时候又加载一个无回调函数的相同事件，此时会将此加载的无回调函数的空事件变为默认执行的事件，会自动去找到相同的同名事件的回调函数。
同名函数下属于一个对象，两个同名事件同时存在，共享一个回调函数。如：
<script>
	$(function(){
        $('div').click({name:'阿西吧',age:15},function(){
            console.log(name+':'+age);
        })//有回调函数的事件
        $('div').click();//空事件，当定义了空事件之后。执行到此处时会共享并使用上一个已定义回调函数的同名事件的事件处理程序。
	})
</script>

```

```html
	<div class="a">asd
			<span style="line-height: 100px;">haifnioandoaksndo</span>
			<input type="text"  style="height:20px;line-height: 100px;" />
			<!--//line-height 一般用于定义文字[行内元素]的之间的高度，也就是上下间距隔开的距离
				用于行内元素的上效果一致.且如果行内元素没有设定高度，那么line-height会自动将其撑开
			-->
		</div>
```

```html
	//注意：在原生js脚本语言当中，原生js 解析出来的window对象是一个默认的配置内置对象。
			/*
			 Window:
				<default properties>
				<prototype>: WindowPrototype { … }
			 * */
			//而如果HTML文档当中引入了jQuery文件的话，在浏览器解析DOM文档对象的时候，jQuery会自动将HTML文档当中的所有DOM对象以及结构都自动封装为含有jQuery支持的DOM对象。
			//而由此可以发现，jQuery框架就相当于是将整个js语言中解析的对象全部都包装起来了。如，jQuery的window对象：
			/*
			 Window:
				"$": function jQuery()
				jQuery: function jQuery()
				<default properties>
				<prototype>: WindowPrototype { … }
				所以原生js 的window对象并不等于jQuery的window对象。
			 * */
```

三目运算符的多重判断：

```javascript
				$(this).val() == '+'?alert('+'):($(this).val() == '-'?alert('-'):($(this).val() == '/'?alert('/'):($(this).val() == '*'?alert('*'):alert('f'))));
	/*
	 		三目运算符的多重判断：
	 		注意:错误区域的表达式要使用括号包裹才能算一个二重判断的表达式被三目运算符识别。
	条件？正确: (错误：(二次条件?正确:错误(三次判断?正确:错误(三次或以上....))))
	 * */
```

javascript:void(0); 的含义:

```javascript
javascript:void(0);一般常用于<a href="javascript:void(0);"></a> 此表达式代表的是当 a标签点击时不做任何反馈，单纯一个点击动作。就好比一个 死链接。
void 是JavaScript的一个关键字，作用：计算一个表达式，但是不返回任何值。
void 关键字可以用于定义一个不返回值的函数体。如：
<!--
void func()
javascript:void func()

或者

void(func())
javascript:void(func())
//-->
</script>
而 使用 void 关键字定义的变量或者函数体， 其返回值都为 undefined 。
```

href="#"与href="javascript:void(0)"的区别：

```
href="#" 定义可以作用于一个锚链接，如 定位到 name = '#top' ,在页面很长的时候会使用 # 来定位页面的具体位置，格式为：# + id。但是javascript=void(0)则直接让元素不做任何动作。相当于一个死链接。
```

```javascript
	//注意： 元素使用animation动画效果更改了元素的宽高等属性之后，之后就不能使用style.width/height 来指向执行动画效果后的元素进行重新定义宽高了
			//因为， animation动画效果定义的元素的宽高与styl.width/height 元素本身的真实宽高不相同，不能指向。
			//同理，想要前后期更改的元素属性相同，那么前后期元素
			//设定的属性格式语法都要相同才会被视为是同一个属性。
```

```css
注意：animate() 动画函数不支持 transform属性集的内容。
```

