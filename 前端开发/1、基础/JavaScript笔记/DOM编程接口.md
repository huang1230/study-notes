## DOM 编程接口

​	DOM ，全称叫Document Object Model 。

​	**这是一个帮助JavaScript管理与操作HTML页面结构的规范程序接口。**

​	文档对象模型，此对象的作用是专门解析HTML文档，并将其中的标签转换为JavaScript当中的对象，JavaScript会根据此转换过来的HTML标签对象进行动态的数据交互。在最初的时候，主要是用于XML结构性的文件进行管理，后面由于发展，DOM经过扩展也可以应用与HTML文件当中，使得DOM成为了一种针对于XML但是经过扩展之后可以应用于HTML文件当中的一种应用程序接口，也就是说DOM并不是一个概念，这是一个接口的规范。DOM将整个XML/HTML页面映射为多层节点结构，HTML/XML页面中的每个组成部分都是其中的一个节点，这些节点又都是些不同的类型数据。简单理解就是：DOM 是一种规范，一种针对于有层次结构的文件进行如何管理，优化的概念性应用程序接口。
​	所以：DOM并不只是一个只针对于JavaScript的标准，很多其他语言也都实现了DOM，但是基于ECMAScript规范基础上的DOM确实成为了JavaScript中很重要的一部分。
在后来由于Netscape 与 微软对于DHTML(Dynameic HTML 动态HTML)定义的意见不同，负责定制Web通信标准的W3C(World Wide Web Consortium)组织开始着手于对DOM的规划。

### DOM版本等级

​	DOM根据不同时间与功能点的多少划分为三个等级，DOM1,2,3。
​	DOM1级是最初的DOM版本，DOM1级版本主要有两个部分组成：DOM核心与DOM HTML，DOM核心规定了如何映射基于XML结构的页面，以便优化对文档中任意部分的访问与操作。DOM HTML 则负责在DOM核心的基础上扩展对HTML页面当中节点对象的操作，并添加方法。
​	DOM2级，对DOM HTML中填充了鼠标，范围，遍历和用户界面事件等细分模块，同时又通过对象接口实现了对CSS的支持，同时针对于以往的DOM1级扩展可以支持XML命名空间。
​	DOM3级，新添加了两个模块：引入了以统一方式加载和保存文档的方法，在DOM加载和保存模块中定义；新增了验证文档的方法<!DOCTYPE HTML>，在DOM验证模块中定义。
​	于是到后面随着DOM对于X/HTML页面的不断扩展支持，许多Web浏览器开始兼容DOM标准。可以说，DOM是一个针对于X/HTML操作与管理的接口思想编程，正是因为DOM以统一方式管理与操作HTML文档中的内容，其他Web浏览器如IE，Chrome，Firefox等浏览器才能兼容不同的HTML文档进行渲染并加载显示。
可以说，他们的顺序是：Web浏览器兼容DOM > DOM操作X/HTML文档在Web浏览器上显示。

Script脚本语法规范由ECMAScript(欧洲计算机协会)规定，Script脚本中的DOM规范由W3C组织规定。

Document: 文档  指的是解析HTML文档。

Object ： 对象  专门用于创建JavaScript的环境中能运行的HTML标签对象

Model： 模型   统称。



原理如图：

![](js-media/DOM解析简介.png)

由于浏览器上默认执行JavaScript脚本的，所以当用户打开客户端解析HTMl文件的时候，JavaScript的DOM对象会自动将其HTML文档中的标签都解析成JavaScript的标对象，并与用户的操作进行数据交互，可以说，用户操作页面的数据其实是来源于JavaScript转换后的对象。

需要注意的是：

1、在HTML文档的标签被转换成JavaScript的对象之后，标签中的属性也会相应的 转换为JavaScript的对象的属性。

2、在HTML文档当中，标签是分层级存在的，例如<html><body>.. 等都是分为层次结构形式存在构建了一个HTML文档，而相应的，在HTML文档被解析成JavaScript对象之后，HTMl文档当中 的标签对象也会被解析成JavaScript中的层级对象，称为节点对象。

结构树如图:

![](js-media/HTMl结构树.png)



### documenElement对象

此对象表示为HTML页面节点对象，可以获取其HTML页面下的所有子标签节点对象的属性，如当body主体没有内容的时候，此时只能获取到其真实宽度，并不能获取到其真实高度，因为没有内容填充，高度为0，所以就可以通过所有子ELement节点对象的父对象documentElement进行获取。如：

document.documentElement.clientHeight/clientWidth;
通过HTML页面获取到其节点对象在进行获取其HTML页面的真实宽高度。即使其没有内容也一样可以获取。

### DOM 对象节点的操作

在HTML当中，所以的组成单元都可以看做是一个DOM的节点对象。比如：

1)Document  HTML文档节点

2) 文本内容节点

3) 标签节点等...

而DOM获取节点对象的操作一般都是设置或修改其节点对象当中的属性，内容，css样式等操作。

DOM可以理解为一个访问或操作HTML各种标签的实现标准。

在将标签转换为节点对象之后，可以通过节点对象的属性以及方法对具体的节点对象进行动态的属性更改，主要通过document对象来完成，如：

### 节点对象简介

#### 元素节点

​	在JavaScript DOM当中，由于HTML的标签是含有层次等级的，所以在节点对象当中也会由其子标签子节点等。

​	在DOM转化过程当中，由于每个节点对象都继承于Node此类，此类描述了节点对象的组成以及结构，JavaScript使用Node这个内置类，将HTML当中的标签以面向对象的形式转化为有类层级结构的对象体系。

其中parentNode 表示为父节点，childNode为子节点。

除此之外，每个节点都会根据HTML的标签原型来设置其节点对象的类型，值，以及节点等级。比如，<ul> 标签转换为节点对象，类型就为  UL 。

节点对象类型根据转换过来的HTML标签原型来设定其节点对象的类型。

获取节点类型

.nodeName

如：

![](js-media/QQ截图20181105221314.png)

节点分类等级

节点对象根据其内容，属性的设定，也会相应设置其节点是为何种节点对象。并且每个节点对象都会有其相应的等级划分。如：

元素【标签】节点  等级 ：1

属性节点  等级：2

空白节点  等级：3

注释节点【comment】  等级：8

节点对象的分类以及等级划分是依据其在HTML文档中的内容设定来决定的。

可以通过.nodeType获取节点对象的等级。

.nodeValue 获取到是节点对象的值，一般是undefined或null， 文本节点对象的值是其文本内容本身，属性对象的值是其设定的属性值。

以及通过.nodeName获取当前HTML页面所有内容的节点的类型。如：

节点类型

![](js-media/QQ截图20181105221653.png)



节点等级：

![](js-media/QQ截图20181105222404.png)

如果想去除空白节点，则直接连写标签。

#### 属性节点

节点对象的属性也会被转换成节点，表示为节点对象的属性节点，HTML标签由于有多个属性，所以一般都是属性节点列表。在JavaScript当中，可以通过.attributes()方法来获取当前节点对象的属性节点列表。如：

![](js-media/QQ截图20181105224215.png)

##### 属性操作

使用节点对象操作HTML标签的属性可以通过 获取到节点对象之后使用 .对象指向 点语法来完成。如: 

![](js-media/QQ截图20181105203348.png)

需要注意的是！！！ 除了获取ID getElementById ()方法是获取的是单个标签之外，其他都是获取的**节点对象数组！所以如果想要获取某个可能有多个存在的标签节点对象，那么就需要在其获取函数后加[ ]数组下标以指示要获取到哪个具体的标签节点对象来操作。**如：

![](js-media/QQ截图20181105203032.png)

加入[] 数组下标指示要获取具体的标签节点对象，如：

![](js-media/QQ截图20181105203147.png)

如果没有使用数组下标指示获取具体标签，那么是不能够设置属性之类的信息的。 

设置节点对象的属性也可以通过以下三个方法来设置：

**setAttribute();**// 设置当前节点对象的属性值

**getAttribute();**//获取挡墙节点对象指定的属性值

**removeAttribute();**//删除当前节点对象指定的属性值

代码示例：

![](js-media/QQ截图20181105203611.png)

#### 节点之间的关系

节点对象之间的关系通过HTML标签的结构来展现。并且依据节点之间的关系会有相应的函数进行返回对应的节点。

##### 父子关系节点

###### childNodes

标准的，它返回指定元素的子元素集合数组，**包括 HTML 节点、所有属性、文本**。

若第一个 HTML 节点前面有换行、空格符，则 firstChild 是文本节点，需要使用 nodeType 来判断并处理：

- **1 ： Element 节点**
- **2：属性节点**
- **3 ：文本节点**

**可以通过 `childNodes(i)` 来获取指定位置的节点，但 Firefox 浏览器不支持这样做**。

###### children

非标准的，它返回指定元素的子元素集合数组。但**只返回 HTML 节点**。

注意：**`<!---->`  也包含在 HTML 节点**。

**可以通过 `children(i)` 来获取指定位置的节点，但 Firefox 浏览器不支持这样做**。

###### parentNode 

获取当前节点对象的父节点。【W3C 标准】

###### parentElement

获取当前节点对象的父节点。【IE 私有】

> 当父节点的nodeType不是1，即不是element节点的话，它的parentElement就会是null。
>
> parentElement匹配的是parent为element的情况，而parentNode匹配的则是parent为node的情况。element是包含在node里的，它的nodeType是1

###### firstChild 

获取当前节点对象的第一个子节点。

###### lastChild

获取当前节点对象的 最后一个子节点。

###### removeChild

删除当前节点对象的指定的子节点。

###### removeattributes	

删除当前节点对象的所有属性节点。

代码示例：

##### 同胞关系

###### previousSibling 

获取当前节点对象的前一个同包子节点。

代码示例：

![](js-media/QQ截图20181105232337.png)

#### 创建/添加节点

JavaScript可以以面向对象的形式创建于删除节点对象。

创建于添加节点对象，主要通过以下函数来完成：

创建节点对象：

1、**createElement(tagname);** 使用此方式创建的标签节点，默认为行级元素。

在HTML页面中创建一个指定相应的标签名称并将其转化为节点对象。

添加节点对象：

2、**appendChild(name);** 此方法默认添加创建的节点对象都所有标签后面

向指定的标签位置添加指定的标签【节点对象】。

代码示例：

![](js-media/QQ截图20181105235918.png)

添加需要有一个基于位置，基于此位置然后将指定的节点对象添加到此处。

3、**insertChild(([新创建的节点对象]，[要被插入的节点对象]); );**

此方法默认添加创建的节点对象都所有标签前面。

向指定的标签位置前面插入指定的标签【节点对象】。

代码示例：

![](js-media/QQ截图20181106002017.png)

4、**createTextNode();** 创建文本节点对象。

该方法可以创建一个指定文本内容的文本节点对象。

等级：3 Value： 文本本身。

代码举例：

```javascript
var text = document.createTextNode('哈哈哈');
	 document.body.appendChild(text);
```

5、**createCommet();** 创建注释节点对象

该方法可以创建一个指定注释内容的注释节点对象

6、**document.createAttribute(属性名)**  创建元素的属性节点

#### 查找节点

1） 通过ID属性查找节点。

​	document.getElementById();【ID独立存在】

![](js-media/QQ截图20181105111147.png)

2）通过标签名称查找节点。

​	document.getElementsByTagName();

![](js-media/QQ截图20181105154056.png)

3）通过CLass属性查找节点。【HTML5新特性】

​	document.getElementsByClass。

![](js-media/QQ截图20181105164407.png)

4）通过name属性查找节点。

​	document.getElementsByName。

![](js-media/QQ截图20181105170820.png)

通过以上方法可以根据标签中的一些属性来查找其节点与对象进行数据交互。

##### H5 新查找节点的方法

在HTML 5规范出现之后，为了让JS查找元素更简便，提供了以下两中查找元素节点的方法：

**querySelector('DOM选择器');** 查找单个元素

**querySelectorAll('DOM选择器');**查找匹配的多个元素组成列表【数组】

注意：此方法是HTML 5 出现之后，提供的新增的查找元素的方法。

语法：

```javascript
document.querySelector("#domain");
//获取页面中id为domain的元素列表中的第一个DOM对象。

document.querySelector("#domain");
//获取页面中id为domain的元素列表
```

作用：获取当前DOM结构中指定的DOM对象。用法作用与jQuery的$('DOM选择器')类似。通过指定标签元素的选择器来获取到相应的js DOM对象。

**但是此方法只会返回相应的CSS选择器匹配的第一个DOM对象，如果想要获取到匹配此CSS选择器的所有元素，使用querySelectorAll()函数来完成。**



#### 内容操作

JavaScript可以通过以下方法来设置具体标签当中的内容。如：

1、innerText();

作用：设置当前节点对象当中的文本内容，需要注意的是只能设置**文本内容**，如果文本内容当中包含有标签，并不会解析。

代码示例：

![](js-media/QQ截图20181105210015.png)

2、innerHTML;

作用：设置当前节点对象的文本内容以及HTML标签。需要注意的是此方法不仅能设置文本内容，还可以设置修改当前节点对象的**标签**。

代码示例：

![](js-media/QQ截图20181105210127.png)

3、nodeValue;

设置或返回指定节点的节点值。节点值其实就是文本内容。

例：document.getElementsByTagName("BUTTON")[0].childNodes[0].nodeValue;

一般文本节点才使用此属性。

4、nodeName

返回指定节点对象的节点名称【HTML标签名】。

例：document.body.nodeName //输出 BODY

5、textContent

返回指定节点的文本内容

例：document.getElementById('mian').textContent

### CSS样式操作

JavaScript通过节点对象操作CSS样式，一般都基于小驼峰的规范来设定样式。

小驼峰规范指的是当某些属性值，会有特殊字符隔开以表示的时候，如font-size

这时候就需要另外一种形式来表示此属性。如：

代码示例：

![](js-media/QQ截图20181105210844.png)

也可以设置className，并读取其中的值。

![](js-media/QQ截图20181105212524.png)

##### element.classname

获取到DOM元素的CSS样式名

如果使用此属性设置DOM元素的CSS样式名，那么新样式会覆盖DOM元素的旧样式名

##### element.className

获取到DOM元素的CSS样式名列表

##### element.id

获取到DOM元素的id名

##### element.textContent

获取到DOM元素的文本内容（不包含HTML标签）。

#### 获取 CSS 样式列表

主流浏览器：

##### currentStyle() 

非主流浏览器：

##### getComputedStyle()

currentStyle() 与  getComputedStyle() 的作用都是用来获取element元素的CSS样式列表，任选其一作用一致但是由于浏览器兼容性的问题，所以要做以下兼容性处理：

```javascript
function  getStyle(obj,attr){ 

 	if(obj.currentStyle){//如果浏览器兼容此函数
         return obj.currentStyle[attr];
    }else{//如果浏览器不兼容此函数
         return getComputedStyle(obj,false)[attr];
	}
}
```

由于JavaScript没有针对于指定CSS3的属性值的方法获取，【类似于offsetWidth元素宽度】，但是JavaScript提供了部分通用方法用来获取CSS3的所有属性值，但是此类方法对于浏览器具有一定的兼容性，所以也分为主流浏览器以及非主流浏览器使用的方法。且一般此类方法由于是获取所有属性值，所以此方法返回的是CSS3属性数组。如：

getComputedStyle(element,false[固定])[attr];

currentStyle()[attr];

###### obj.style无法获取到CSS样式问题

原因：

​	这是因为原生js当中的obj.style. 只能获取到标签元素的内联样式【行内样式】，无法获取到内部或外部引入的CSS样式，如果想要到具体的CSS样式属性值可以使用**currentStyle() / getComputedStyle()** 两个函数来获取到完整的元素CSS样式值。
​    如果想要通过obj.style 来获取到style属性值，可以现在标签设置一个空的行内样式属性。

**需要注意的是通过.style.属性只能作用于内嵌式的样式。可获取内嵌样式和Tag样式的全部属性，通过id或class来选择样式的不能通过.style.属性获取样式信息**。也就是说想要通过JavaScript来完成对CSSStyle的样式修改，必须嵌入在其标签属性之后，也就是body标签中，而且如果是通过class以及id是不能获取到style属性的。

如：

![](js-media/QQ截图20181105191402.png)

##### 注意细节

需要注意的是：由于页面加载与解析的问题，有时候有可能还没当HTML页面没有记载完成，
​	但是JavaScript脚本中又要调用或操作还未加载成功的节点对象，此时就会导致of null 空异常。
​	可能出现这种情况的原因：
​		你获取这节点时，节点还没加载，
例如：你的JS写在head里面，取body里面的某一节点，这时候是取不到的。
	解决：这时候就需要将JavaScript脚本内嵌在HTML页面中。【内嵌式】

#### H5 增删改查CSS类

在HTML5 规范中，为了更简便的操作DOM元素的CSS样式列表，提供了classList 方法。

##### DOM.classList

作用：获取到当前DOM元素具备的所有CSS类样式列表，返回一个数组。

并且此方法提供了添加，删除，切换以及判断等针对于CSS样式操作的方法：

##### add("classname")

参数：classname --  要为当前DOM元素添加的Class类样式

**注意：一次只能添加一个类样式**

```javascript
语法：document.querySelector("#domain").classList.add("red")
//先使用classList方法获取到DOM元素的CSS类样式列表，然后再添加指定的CSS类样式
```

##### remove("classname")

参数：classname --  要为当前DOM元素删除的Class类样式

**注意：一次只能删除一个类样式**

```javascript
语法：document.querySelector("#domain").classList.remove("red")
//先使用classList方法获取到DOM元素的CSS类样式列表，然后再删除指定的CSS类样式
```

##### toggle("classname")

参数：classname --  切换当前DOM元素的CSS样式列表，如果当前DOM元素有给定的class类样式则删除，没有则添加。

**注意：一次只能切换一个类样式**

```javascript
语法：document.querySelector("#domain").classList.toggle("red")
//先使用classList方法获取到DOM元素的CSS类样式列表，判断是否有此red类样式，如果有删除，没有则添加
```

##### contains("classname")

参数：classname --  判断当前DOM元素是否包含给定classname参数表示的class类样式，返回true/false

**注意：一次只能判断一个类样式**

```javascript
语法：document.querySelector("#domain").classList.contains("red")
//先使用classList方法获取到DOM元素的CSS类样式列表，然后判断是否包含有red类样式，有返回true，没有返回false
```



案例：

CSS

```css
		<style>
			.red {
				color: red;
			}
			.green {
				color: green;
			}
			
		</style>
```

HTML

```html
		<ul>
			<li>Jiahe county, chenzhou city, hunan province, China</li>
			<li class="green">Jiahe county, chenzhou city, hunan province, China</li>
			<li>Jiahe county, chenzhou city, hunan province, China</li>
			<li class="red">Jiahe county, chenzhou city, hunan province, China</li>
		</ul>
		<button>为第一个li元素添加样式</button>
		<button>为第二个li元素删除样式</button>
		<button>为第三个li元素切换样式</button>
		<button>判断第四个li元素的CSS样式</button>
```

JavaScript

```javascript
<script>
			window.onload = function (){
				//添加样式
				document.querySelectorAll("button")[0].onclick  = function (){
					document.querySelectorAll("li")[0].classList.add("red")
				}
				//删除样式
				document.querySelectorAll("button")[1].onclick  = function (){
					document.querySelectorAll("li")[1].classList.remove("green")
				}
				//切换样式
				document.querySelectorAll("button")[2].onclick  = function (){
					document.querySelectorAll("li")[2].classList.toggle("red")
				}
				//判断是否包含指定样式
				document.querySelectorAll("button")[3].onclick  = function (){
					console.log(document.querySelectorAll("li")[3].classList.contains("red"))
				}
			}
		</script>
```

## JavaScript事件

JavaScript的事件指的是当用户与脚本页面产生一些动态的行为交互时【例如，用户鼠标单击，双击页面，按下键等】JavaScript脚本需要就用户的动作而做出相应的处理。

在JavaScript中事件大致分如下几类：

### 鼠标事件

鼠标事件指的是用户使用鼠标与脚本页面进行一些行为操作页面而发生的事件。

需要注意的是：JavaScript的事件的产生都是由JavaScript内置的事件对象进行操作的，JavaScript的事件对象Event 其管理着JavaScript程序当中任一定义的事件行为，当设定的事件被触发时JavaScript程序会自动生成一个事件对象并自动发生给指定触发地点的事件处理程序当中对触发的事件进行描述等操作。就好比Java的触发器，也是当事件发生时自动产生并发送一个对象给相应的处理方法参数区域中为其调用。

主要有以下触发分类：

onclick();		鼠标单击

代码示例：

![](js-media/QQ截图20181109155523.png)

ondbclick();		鼠标双击

代码示例：

![](js-media/QQ截图20181109155424.png)

onmouseover();	鼠标移入事件	onmouseout();	鼠标移出事件

代码示例：

![](js-media/QQ截图20181109160822.png)

onmousemove(); 鼠标移动事件

此事件一般都是通过获取事件对象当中的clintX,clintY,pageX,pageY 四个坐标属性来完成控制触发鼠标移动事件的区域的。由此属性获取当前鼠标的实时坐标。

clientX，clientY ： 客户端 X，Y轴

pageX，pageY：页面X，Y轴。

这两种属性的唯一区别就在于：

当浏览器页面出现滚动条的时候，clintX,clintY 属性计算 是基于客户端浏览器的显示窗口顶部开始计算的，此属性不包含浏览器出现滚动条占去的部分，

而pageX,pageY 属性计算是基于整个浏览器显示页面来计算的，此属性计算会包含浏览器滚动条出现的部分。

代码示例：

![](js-media/QQ截图20181109173802.png)

说明如图：

![](js-media/QQ截图20181113205940.png)

onmousedown(); 鼠标按下事件	onmouseup();	鼠标按键松开事件

使用此事件判断用户是按下左键还是右键的依据其实就是根据事件对象包含的事件属性当中的button属性来决定的，button属性代表鼠标三个键，0代表左键，1代表滚轮键，2代表右键，可判断button属性的值来得出用户是按下鼠标的具体键。而在事件处理程序当中，this代表触发事件的对象主体。

代码示例：

![](js-media/QQ截图20181109172231.png)

onscroll();		滚动事件【scroll】

鼠标滚动事件，可以通过对鼠标滚轮的滑动进行监视。

document.body.scrollTop; 	获取当前滚动条与body顶部相隔的距离

document.body.scrollLeft; 	获取当前滚动条与body最左侧相隔的距离

document.body,scrollHeight;	获取当前滚动条

document.body.scrollWidth;

代码示例：

![](js-media/QQ截图20181112193843.png)

##### onscroll 滚动事件

scrollTop : 获取上下滚动条偏移值。

scrollLeft ：获取左右滚动条偏移值。

scrollHeight ：对象实际可视化内容高度，等‘于 clientHeight。

scrollWidth :  对象实际可视化内容宽度，等于 clientWidth。

一直为0的问题：

```java
当页面设置了 DOCTYPE 时，则需要使用 document.documentELement ，若未设置，则使用document.body。否则document.body.scrollTop 值一直为 0.
为了兼容，可以写成 
    document.documentElement.scrollTop | document.body.scrollTop
```



### 键盘事件

在JavaScript当中，键盘事件的设定，其实是JavaScript脚本对键盘上的每个键都根据ASCII码约定好了代表指定键的约束，根据ASCII码来判断指定键。以此实现键盘事件。

而指定键的ASCII码获取是根据键盘事件对象中自带的keyCode属性来获取的，keyCode属性封装了键盘上的每个键的ASCII码。
其中键盘事件对象当中有三个比较特殊的键，Ctrl   Shift  Alt  这三个键都分别对应着CtrlKey ShiftKey  和AltKey 三个属性，其值默认为false，当用户按下此三个键，其值也会变为true 代表用户已按下相应的键。

keydown ();		键被按下事件

代码示例：

![](js-media/QQ截图20181112171122.png)

keyup();			键被抬起事件

此事件一般用于验证在输入框中需要连续输入的文字类似于此的连续按键的用户行为， 因为按键按下事件是针对于每个键被按下的时候进行检测，如果一个个的去验证太过于浪费按下事件的资源，所以直接让其连续按键的行为在结束的时候通过按键抬起事件判断出其连续按键行为中断，此时再判断其输入的文字进行验证。

代码示例：

![](js-media/QQ截图20181112172926.png)

### Event事件对象的属性

在JavaScript事件当中，每次触发一个事件都会产生一个事件对象，以参数e表示，此对象中包含着的是事件触发的坐标，时机以及类型。其中还有存储数据区域CDATA。在用户传递自定义数据的时候，使用e.data获取。

属性：

e.data	      获取用户在触发事件时传递的自定义参数信息数据

e.keyCode   获取代表指定键盘按键的ASILL值。取值：ASILL值

e.clientX   	触发的元素在屏幕上的X轴位置，返回number值

e.clientY		触发的元素在屏幕上的 Y轴位置，返回number值

e.pageX		触发的元素在页面上的 Y轴位置，返回number值

e.pageY		触发的元素在页面上的 Y轴位置，返回number值

e.altKey	   判断用户在触发事件时是否按下Alt键

e.ctrlKey	    判断用户在触发事件时是否按下Ctrl键

e.ShiftKey	 判断用户在触发事件时是否按下Shift键

e.toElement    获取触发当前事件的元素标签以及其id名

e.offsetX	IE特有，鼠标相对于触发事件的元素位置，以元素盒子模型的左上角为参考点，如果有border， 可能出现负值【因为盒子模型不包括border】，返回其X轴值

e.offsetY	IE特有，鼠标相对于触发事件的元素位置，以元素盒子模型的左上角为参考点，如果有border， 可能出现负值【因为盒子模型不包括border】，返回其Y轴值

e.originalEvent 指向原生JS的事件对象，描述：在jQuery当中，已经对原生JS的Event事件对象做出了标准化处理，其中封装的是与原生JS事件对象不同的事件对象，而为了让用户还能使用到原生JS的事件对象，就将原生JS事件对象的所有属性封装到了.originalEvent此属性当中，如果用户还想使用原生JS的一些属性，可以通过此属性来指向。

e.cancelable   判断事件是否已经触发e.preventDefault 而取消了默认行为，如果是则返回true，否则返回false

【用于兼容 IE 的事件冒泡机制】

e.button		当触发鼠标单击事件时，判断用户按下的是三个鼠标左，中，右键的哪个键，其分别代表0，1，2

e.type  获取触发的事件的类型， 如：click

e.target  返回触发当前事件的DOM元素，此DOM元素代表着页面上触发了事件的标签，此DOM元素当中也存储着其DOM元素的全局属性。

#### 偏移值总结

Chrome：

- e.pageX——相对整个页面的坐标
- e.layerX——相对当前坐标系的border左上角开始的坐标
- e.offsetX——相对当前坐标系的border左上角开始的坐标【IE 特有】
- e.clientX——相对可视区域的坐标
- e.x——相对可视区域的坐标

### 表单事件

表单事件的触发一般都是为在表单数据提交之后所产生的事件。

submit();			表单提交事件

此事件所检测的位置在于当用户点击提交按钮提交整个表单项数据的时候，对每个表单项的数据进行验证。通常此事件对象都是依据false or true 的返回值来判断用户提交的表单数据是否正确，如果验证不通过则不发送到服务器。

代码示例：

![](js-media/QQ截图20181112203241.png)

select();			监视文本框的文本被选中事件

代码举例：
![](js-media/QQ截图20181112204930.png)

focus();			获得焦点事件   blur();				失去焦点事件

焦点指的其实就是鼠标的光标点击的地方。获取焦点意思就是鼠标点击到指定的位置，失去焦点就是鼠标不点击此处点击了别处位置。

代码示例：

![](js-media/QQ截图20181112225723.png)

change();			下拉列表选择的内容改变事件

#### input : autofocus 自动获取页面焦点

```javascript
<input type="button" value="" autofocus="autofocus" onkeydown="if(event.keyCode==32 || event.keyCode==13){return false;}"/>	
	当input元素 的 aufocus 属性设置为自动获取焦点的时候，这时候在body页面上的所有按键事件都会优先为其启动。
		autofocus="autofocus"  自动获取页面的焦点
	onkeydown="if(event.keyCode==32 || event.keyCode==13){return false;}"
					当页面上的指定元素按下了指定的键则不触发按键事件。【鼠标事件同理】
					注：如果设定元素了autofocus="autofocus" ，此语句无效。
```



### 页面加载事件

onload()			页面加载完毕事件

### 移动端应用触摸事件

在JavaScript当中，在移动端新增了一个事件技术，用于捕捉到用户在移动端上手指触摸屏幕上产生的一些数据交互流程.

TouchEvent 触摸事件主要由以下三部分组成。

touchstart :  手指按下事件

touchmove : 手指在屏幕上移动事件

touchend :  手指离开事件 

当事件发生的时候，也可以通过此事件对象的**changedTouches** 属性来获取到事件焦点的位置以及属性信息。	 

其中TouchEvent触摸事件的实时XY轴坐标，表示为 pageX/pageY ， clientX/clientY等位置属性。可以利用此属性来实时获取到当前手指移动的具体位置以及按下的具体位置。

### 过渡结束事件

**transitionend 过渡结束事件**

**此事件会在元素transition过渡效果执行结束之后触发，前提是得为元素预先绑定此事件**

代码示例：

```javascript
document.querySelector("div").addEventListener("transitionend",function (){
	console.log('过渡结束...')
})
```

### 动画结束事件

**animationend 动画结束事件**

**此事件会在元素animation动画执行结束之后触发，前提是得为元素预先绑定此事件**

代码示例：

```javascript
document.querySelector("div").addEventListener("animationend",function() {
	console.log("动画结束...")
})
```



### oncontextmenu 事件

**此事件在用户右击鼠标时触发并让浏览器页面出现上下文菜单。**

事件类型：MouseEvent。鼠标事件对象。

一般作用于<  body oncontextmenu=""> 当中，此语法会依据整个浏览器页面进行制约用户在浏览器页面内右键鼠标的动作触发。如：

```php+html
<script>
    function clear(e){
        if(e.button==2){/禁用用户右键触发浏览器上下文菜单。
            return  false;
        }
    }
</script>
<body oncontextmenu="clear()">
    
</body>
```

也可使用 document.oncontextmenu 来指定。

注意：所有浏览器都支持oncontextmenu事件。但是contextmenu事件只有Firefox浏览器支持。

### 事件监听器

在页面发生事件之前，需要有一个标准来监视相应的事件，当指定监视的页面元素被触发时，JavaScript才能对其作出相应的处理方式。

事件监听器有如下分类：

#### DOM 0级监听器

HTML 监听指的就是将监听器作为节点对象的属性存在，与节点对象一起出现。首先获取其节点对象，然后通过节点对象添加其监听器属性。

- DOM 0级监听表现形式为【on...】后接监听的具体事件，如onclick(); on为HTML监听器，click() 为要监视的事件。

- DOM 0级监听指的就是将监听器绑定在指定的标签当中，监听器负责监听此标签上指定的事件。但是此方式不利在于此监听器与HTML标签耦合性太强，不利于分离。

代码实例：

![](js-media/QQ截图20181107202034.png)

代码示例：

![](js-media/QQ截图20181107202635.png)

#### DOM 2级监听器

DOM 2级 监听器的监听方式是通过调用函数的方式来完成的，通过获取要监视的节点对象，然后使用此节点对象设置相应的监听器函数监听此节点对象要监听的事件。主要是通过addEventListener()以及attachEvent()两个监听函数来完成。

##### **addEventListener()** 

语法：**addEventListener(event，function(){},useCaptrue)** : 

主流浏览器监听器函数：

此函数主要是用于监听当今主流浏览器上使用的HTML页面上的节点对象。**这是 W3C 实现的 DOM 2级监听器**。

参数：

- `event`： 要监听的事件。

- `function(){}`: 事件的处理函数。

- `userCaptrue `： **是否对其监听的事件使用捕获**。
  - **布尔值为true，则表示在捕获阶段调用事件处理程序；如果为false，则表示在冒泡阶段调用事件处理程序**

例如：Chrome ， Firefox  ， edge ，IE9以上 等主流浏览器。

###### removeEventListener()

作用：删除 DOM2 级事件（addEventListener）。

参数：与 addEventListener() 一样。表示删除该元素绑定的对应事件的 DOM 2级事件处理程序。

```javascript
var div = document.querySelector('div');
var handler = function (){
    console.log('div');
}

div.addEventListener(div,handler,false); //为 div 元素添加 DOM 2级事件处理程序
div.removeEventListener(div,handler,false);// 为 div 元素删除 DOM 2级事件处理程序
```



##### **attachEvent()** 

语法：**attachEvent(event，function(){})**: 

非主流浏览器监听器函数：

event： 要监听的事件。

function(){}: 事件的处理函数。

此函数主要是用于监听当今非主流浏览器上使用的HTML页面上的节点对象。**这是 IE 实现的 DOM 2级监听器**。

例如：IE6,7,8等浏览器。

所以为了浏览器方便兼容监听器，一般在使用DOM2 级监听器的时候都要首先判断用户的浏览器类型。

> 目前只有IE和Opera支持attachEvent()。IE9支持addEventListener()，同时也兼容IE8的attachEvent()方法，但是IE9和IE8对attachEvent()的实现有点不同。

代码示例：

![](js-media/QQ截图20181112193929.png)

为了重复利用，将可能会用到的部分内容封装到工具函数当中。

需要注意的是：一个节点对象的事件同时设置两个并且属性相同，那么后面触发的事件会覆盖前面触发的事件的内容。就好比一个节点对象的属性被重新覆盖了。

**注意：在 JavaScript 的事件调用中， this 指向触发事件的对象（唯一特殊的是，IE 的 attachEvent() 事件中的 this 总是指向 window。）**

###### detachEvent()

作用：删除 IE DOM0级事件处理程序（attachEvent）。

参数：与 attachEvent() 一样。表示删除该元素绑定的对应事件的 DOM 2级事件处理程序。

```javascript
var div = document.querySelector('div');
var handler = function (){
    console.log('div');
}

div.attachEvent('onclick',handler); //为 div 元素添加 DOM 2级事件处理程序
div.detachEvent('onclick',handler);// 为 div 元素删除 DOM 2级事件处理程序
```



#### 细节注意：

细节1：

![](js-media/QQ截图20181112224636.png)

细节2：

需要注意的是，由于getElementsByTagName是获取到指定节点以及其包含的所有子节点，所以实际上，虽然获取到指定子元素只有相对应 HTML元素标签的个数，但是其还会包含有指定子节点下的所有标签元素以及空白标签，这就意味着，实际上节点集合不单单只有指定的子节点标签元素的个数还包含了有其包含的所有空白节点以及有效的标签元素【子节点】

![](js-media/QQ截图20181112230214.png)

需要注意的是，JavaScript的foreach并不是迭代，而是将数组中的所有元素一次性赋值给指定的变量。

### 事件冒泡

#### 概念

事件冒泡机制： 是 IE 开发团队提出来的概念，**即若嵌套元素都定义了相同的事件，事件触发时先由最底层的子元素接受事件并执行回调，接着继续向上逐层传递**。

- **一般发生于 DOM 0级监听器（on） 绑定的事件上。**

> IE9，chrome，Firefox，Opera，Safari都支持事件冒泡，并将事件冒泡到window对象。

代码如下：

```html
<body>
    <div class="div1"></div>

    <script>
        let div1 = document.querySelector('.div1');

        div1.onclick = function (e){
            console.log(1);
        }
        document.body.onclick = function (){
            console.log('body');
        }
        
    </script>
</body>
```

> 以上代码：当用户点击了 div 元素，click 事件会按照 `<div> --> <body>--> <html> --> document `的顺序进行传递，最后先输出 `1` 、后输出`body`。

#### 阻止事件冒泡

可通过以下两个方法来阻止元素的事件冒泡：

##### e.stopPropagation()

主流浏览器：通过事件对象的  **e.stopPropagation()**; 方法阻止。

##### e.cancelBubble = true

非主流浏览器：通过事件对象的 **e.cancelBubble == true**; 表达式来阻止。

### 事件捕获

事件捕获机制：是由 Netscape Communicator 团队提出的，即**若嵌套元素都定义了相同的事件，事件触发时先由最顶层元素接受事件并执行回调，接着继续向下逐层传递给子元素**。

- **一般发生于 DOM 2级监听器（addEventListener）绑定的事件上**。

> IE9，chrome，Firefox，Opera，Safari都支持事件捕获，但是IE8和IE8以下的版本只支持事件冒泡。尽管DOM2规范要求事件应该从document对象开始传播，但是现在的浏览器实现都是从window对象开始捕获事件。

代码如下：

```html
<body>
    <div class="div1">
        <div class="div2">
            <div class="div3"></div>
        </div>
    </div>

    <script>
        let div1 = document.querySelector('.div1');
        let div2 = document.querySelector('.div1');
        let div3 = document.querySelector('.div1');

        div1.addEventListener('click',(e)=> {
            console.log(1);
        },true);

        div2.addEventListener('click',(e)=> {
            console.log(2);
        },true);

        div3.addEventListener('click',(e)=> {
            console.log(3);
        },true);
        
    </script>
</body>
```

> 以上代码：当用户点击 `div1` 时，click 事件会按照 `document --> <html> --> <body> --> <div1>`  的顺序进行传递。
>
> 点击 `div3`，会依次输出 `1`、`2`、`3`。

### DOM 事件流

#### DOM 2 级监听器

**W3C 制定的 “DOM 2 级监听器（addEventListener/attachEvent）”  JavaScript 标准事件模型**的顺序如下：

```html
事件捕获阶段 -> 处于目标阶段【事件处理】 -> 事件冒泡阶段
```

如下图：

- **事件捕获 -  事件冒泡 之间的工作流是对立的**。

![](js-media/事件流.png)

> 首先发生的是事件捕获，然后是具体的目标元素接收到事件，最后是冒泡阶段。

代码如下：

```html
<body>
    <div class="div1"></div>

    <script>
        let div1 = document.querySelector('.div1');
        
        div1.addEventListener('click',()=> {//div -> body 事件冒泡
            console.log('event bubble');
        },false);

        document.body.addEventListener('click',()=> {//div -> body 事件冒泡
            console.log('event bubble');
        },false);

        document.body.addEventListener('click',()=> {//事件捕获
            console.log('event catch');
        },true);
        
    </script>
</body>
```

> 当用户点击 `div` 时，依次输出为 `event catch` -> `div` -> `event bubble` 。
>
> > 首先是正常的 body 捕获到触发的 click 事件【输出 event catch】，接着传递到具体的目标元素 div 触发事件【输出 div】，最后 div 会事件冒泡到 body 上【输出 event bubble】

注意：`addEventListener()`  的第三个参数表示：

- **true ：先进行捕获，执行事件处理**。依照 W3C。
- **false：当事件冒泡传递过来时，再执行事件处理。** 依照 (IE)。

无非先执行/后执行的区别。

#### DOM 0 级监听器

**DOM 2 级监听器（on） 的事件模型处理顺序总是按照事件冒泡机制来执行。**

即**如果都使用 `on`  监听器作为事件处理程序，那么始终按照事件冒泡的形式来处理**。

代码如下：

```html
<body>
    <div class="div1"></div>

    <script>
        let div1 = document.querySelector('.div1');
        
        div.onclick = function (){
            console.log('div');
        }

        document.body.onclick = function (){
            console.log('event bubble');
        }
        
    </script>
</body>
```

> 输出：`div`  --> `event bubble`。



### 事件委托

前言：

**动态生成的 DOM 元素之所以无法绑定事件，是因为 JS 在初次加载时就已经把对应的DOM 元素事件监听工作做完了，在事件监听的容器中已经包含了对应的 DOM 元素对象，而由用户交互而动态生成的 DOM 元素由于无法引起页面重载，所以自然无法再加入到事件监听容器中**。

解决方案：可以通过事件委托的方式来实现为动态生成的元素绑定事件。

事件委托原理：**以父元素的名义定义事件，但事件内部却是通过 e.target 实时获取到用户点击的子元素，并对该子元素进行操作处理**。

重点：**事件中触发的 Event 事件对象中的 e.target 这个对象可以实时获取当前页面点击的 DOM 元素对象，这就很灵性了，我们完全可以点击动态生成的 DOM 元素，并在事件委托函数中对该元素做出处理。**

```javascript
function delImg(){
    /*
    事件委托：为父元素定义点击事件，由于 e.target 可以获取当前点击的具体元素，所以可以以父元素的名义定义事件，但是获取的目标点击对象却是该父元素下的子元素，
        并对该子元素进行操作处理。比较适合应用于通过 JavaScript 动态生成的 DOM 元素。
    注：动态生成的 DOM 元素不能定义事件，因为动态生成过后，JS 文件已经都执行完毕了，对应设定的 DOM 监听的都已经在监听了，无法再对动态生成的 DOM 元素重新建立对应的事件监听。
    */
    allowImgList.addEventListener('click',(e)=> {
        let target = e.target; // 具体点击的子元素
        if(target.classList.contains('close')){ //说明点击的是 x 按钮
            target.parentNode.remove(); //删除 DOM 元素自身
        } else {
            return;
        }
    });
}
```



### 阻止默认行为

在一些例如 from 的 onsubmit ，onclick 等交互事件中，为了阻止浏览器的某些默认行为，可采用以下两种方式来实现：

#### e.preventDefault()

主流浏览器：通过事件对象的 **e.preventDefault();** 方法来阻止默认行为。

#### e.returnValue = false

非主流浏览器：通过事件对象的 **e.returnValue= false** 方法来阻止默认行为。

### 元素位置属性

在JavaScript当中，根据HTML页面的元素的宽高的构成以及与整个页面之间的距离来完成对HTML页面元素的宽高度的读取以及设置。

主要是针对于元素的Left以及Top值来设定。

其中，JavaScript有三组属性可以设置HTML页面元素的位置属性，并且都是要**配合HTML元素的定位属性来完成**。如下：

#### **读取子元素位置距离：**

offsetLeft ：获取到指定子元素与其父元素之间左侧的相隔距离。

offsetTop：获取到指定子元素与其父元素之间顶部的相隔距离。

代码示例：

![](js-media/QQ截图20181113111133.png)

##### style.left / top与 offsetLeft / Top 的区别

 1、安全性:

```
style.top 虽然也能获取到元素的位置值，但是由于会出现外部CSS引入的问题[style不能获取到外部CSS属性]，除非将指定的CSS样式设置为内联样式，否则获取到的是一个空字符串。这时候还是需要使用offsetLeft/Top来完成。


```

2、识别性：

```
2、style。left是 带有'px' 的 ，offsetLeft 不带有 'px'。


```

3、细节点：

```
 3、如果元素没有已设置了定位的父元素，那么元素的offsetLeft值则指向document页面的最左侧边缘。
 	也就是说 offsetLeft值其实是获取到子元素距离父元素之间的X轴的距离，而如果父元素没有定位，那么其子元素就会相对定位于 body页面，这时候子元素的offsetLeft值就以自元素相对于 body页面的左侧距离来计算。


```

一般offsetWIdth与offsetHeight 都被用于判断元素与body页面距离，这时候由于元素自身也占有一定空间，所以也是要加上元素自身的宽高属性才能正确的判断出元素距离body页面的真实距离的。

#### **读取子元素宽高**

offsetWidth：获取到指定子元素的宽度。【包括边框】

offsetHeight：获取到指定子元素的高度。【包括边框】

代码示例:

![](js-media/QQ截图20181113112123.png)

clientWidth：获取到指定子元素的宽度。【不包括边框】

clientHeight：获取到指定子元素的高度。【不包括边框】

代码示例：

![](js-media/QQ截图20181113112314.png)

如果想要设置子元素的宽高，照常设置Width以及Height属性。

#### **滚动条距离**

scrollTop：获取到当前HTML页面上的滚动条距离浏览器页面顶部之间的距离

scrollLeft：获取到当前HTML页面上的滚动条距离浏览器页面左侧之间的距离

注意：滚动条的值设置以及获取都是通过以上属性来完成。

### this 绑定 【重点】

由于触发 异步事件本身并不具备 this 绑定，在普通事件中，this 会指向事件的外层对象，【window 或 调用者】、而并不指向触发事件的元素本身。但可以通过以下方式来实现 this 绑定。

#### addEventListener() 方式

addEventListener() 除了具备兼容浏览器事件之外，还可以帮助元素进行 this 绑定。

**因为 this 指向最主要的就是 指向当前对象的外层调用者。**

>  div.addEventListener('click') ，其实内部是 div > addEventListener > onclick ,进行了三层调用.
>
>  function() 回调函数指向 调用 onclick  事件的 addEventListener ，
>
>  而 addEventListener  又是由 div 调用的，所以，function() 回调则会指向 div 元素本身。

```javascript
document.querySelector("div").addEventListener("click",function (){
	console.log(this) //<div>ww</div> 
})
```

#### onclick(this) 方式

将 onclick 事件直接写到元素身上，并将 this 传入。 例如：<a onclick = "func(this)">

HTML :

```ejs
<a href="func(this)" />
```

JS :

```javascript
func(this) {
    console.log(this) // <a href="func(this)" ...>
}
```

此处传入的 this 就是 a 标签本身。

#### 混插方式

混插方式指的是直接将 `事件` 写到 标签元素的里面。那么 在 标签里面的 JS 代码则执行的是 标签元素本身。

```html
<input id='i1' type='button' >
　　document.getElementById('i1').onclick = function(){

　　　　this.style.width="200px";
　　　　// this 代指当前点击的标签 input
　　}
```

## FileList 与 File 对象

在 HTML  5 中，出现了 FileList 与 File 两个对象，用来表示用户选择的文件实体。

### FileList 对象

FileList 是用来装载多个 File 对象的数组集合。常见于  input 选择多个文件时，返回的 files 对象。

**document.querySelector('input').files 对象中返回的是一个 File 数组，即 FileList。**

```html
<input type='file' multiple/>

<script>.
    document.querySelector('input').onchange = function (){
        console.log(this.files)
        
        //
    }
</script>
```

如图：

![](js-media/FileList和File对象.png)

可以发现 input 选择的文件被记录到了  files 这个对象当中，**<span style="color:red;">这个是 FileList 对象，是一个只读对象，不能修改。</span>**

因为它不能修改，所以很难实现对已选中文件的删除操作。

**files 中存储的 File 对象记录了选中文件的  name 、lastModified、size、type等文件基本信息。**

**<span style="color:red;">可知 File 这个对象只存放了一些文件的信息，相当于是本地文件的索引，并不是把文件放进了 input 中，上传文件时它会自动去找到实际的本地文件。</span>**



## FileReader文件读取流【H5】

在HTML 5 当中，为了加强网页加载的效率，减轻服务端的负担，出现了FileReader对象，此对象可以操控流的概念来读取文件中的内容并为自己所用。

语法：

```javascript
var file = new FileReader()
```



#### result 属性

此属性为FileReader 对象的内置属性，当使用FileReader对象的读取流函数，读取完文件中的内容时，默认将最终获取到的数据存储到此属性当中。

语法：

```javascript
var reader = new FileReader()
reader.result
```

读取文件流主要通过以下方法来实现：

#### readAsText();  void 

语法：

```javascript
var file = new FileReader()
file.readAsText();
```

作用：此函数的作用所属能够读取文本文件【纯字符串】，并返回其中的文本字符串内容。默认编码为UTF-8。

#### readAsBinaryString();  void 

语法：

```javascript
var file = new FileReader()
file.readAsBinaryString();
```

作用：此函数的作用是能够读取任意类型的文件，返回二进制的字符串。一般使用此方法是将获取到的文件存储起来，传递给服务端，让服务端对传递过去的数据进行处理。

#### readAsDataURL();   void

参数：Blob blob ----  二进制文件对象 

语法： 

```javascript
$('input[type=file]').on('change',function(){
	var reader = new FileReader();
  	reader.onload = function(e){
  		console.log( reader.result);  //或者 e.target.result都是一样的，都是base64码
	}  
	reader.readAsDataURL(this.files[0])
//filses就是input[type=file]文件列表，files[0]就是第一个文件，这里就是将选择的第一个图片文件转化为base64的码
})     
//将文件对象传入函数中，读取其中的二进制数据，最后在读取完文件之后，将读取到的数据存储在result属性中
```

作用：**读取文件【图像或其他】中的内容，将最终读取到的数据转换为字符串形式数据【以data开头，base64编码格式，包含文件MIME类型的字符串】。这整个过程被称为DataURL方案。**

​	在以往，图片资源都是通过<img>标签的src属性访问请求服务端的资源，这意味着每次加载页面，都需要向服务端进行相关图片资源的请求，比较占用服务端资源并且减低了页面的加载速度。所以出现了 DataURL 方案。

​	DataURL 方案：

​	读取本地文件，先将读取到的二进制数据转换为base64编码的字符串形式，然后使用 data 开头 以及 文件的MIME 类型格式，与文件的二进制数据组成一段字符串。将这段字符串存储到result属性当中，一旦用户调用查看此文件显示在页面上，只需要调用result属性，由对应的标签来解析其中的base64编码格式的二进制数据将其解析为对应的格式文件显示在页面上。

DataURL 如：

![](js-media/QQ截图20190314152555.png)

这种格式的编码字符串，可以直接交给标签解析并显示在页面上【img标签都是通过解析图片文件的二进制数据将其转换格式并渲染到页面上显示】。

以此不需要再向服务端请求资源，直接引用本地的即可，这样减轻了服务端的压力，并且优化了页面的加载速度和执行效率。

#### abort();  

作用：中断FileReader流正在读取的状态。



#### 事件模型

由于读取文件，已经涉及到了IO流的概念，流在输入/输出文件的时候，都需要一个缓冲的时间过程，并且会有多种状态， 例如失败，成功，持续等。为此，FileReader对象 提供了一种事件模型机制，用来捕获文件读取中的状态，并对其进行处理。

| 事件        | 描述                                       |
| ----------- | ------------------------------------------ |
| onabort     | 读取文件过程中断时触发                     |
| onerror     | 读取文件过程中发生错误时触发               |
| onload      | 读取文件完成，并成功时触发                 |
| onloadend   | 读取文件过程完成时触发，无论成功还是失败。 |
| onloadstart | 开始读取文件时触发                         |
| onprogress  | 读取文件过程中持续触发                     |

##### 案例：

在页面上，即时预览图片

```html
<input type="file" multiple="multiple" id="myfile"/>
<img  />
<script>
	window.onload  = function (){
		var fileRead = new FileReader()//创建文件读取流对象
        
		document.querySelector("input").onchange = function (){
            
		//获取用户通过file控件选择的文件
		var file = this.files[0]
        
		//通过FIleReader 流对象读取此文件的内容，并将其内容转换为base64编码的DataURL字符串
		fileRead.readAsDataURL(file)
            
		//当读取文件过程完成时，捕获状态并处理回调函数
		fileRead.onload = function (){
            
			//将转换后的base64格式字符串【代表文件的二进制数据】，交给指定标签解析并显示在页面上
			document.querySelector("img").src = this.result
            
			}
		}
 	}
</script>
```

