## 移动Web开发

## 移动站点

移动站点指的是每个网站的移动端网站站点，**通常在正常域名前面加个m.【mobile】** 表示某个网站的移动端站点，例如：v.baidu.com【PC端的百度视频网站】 >  m.v.baidu.com【移动端的百度视频网站】

## 开发现状

在手机端浏览器发展到如今，随着Google浏览器占用市场的份额越来越大，手机端浏览器支持Webkit内核的也越来越多，迄今为止，基本上只有Webkit内核的手机浏览器了，所以在做样式兼容的时候，基本上只需要适配兼容Webkit内核即可【Firefox内核已退出手机端市场】。

## 流式布局

在开发移动Web项目时，一般为移动端页面布局的方式基本上都是流式布局形式。

流式布局：

​	指的是非固定像素布局，通过使用百分比单位设定元素宽高，使元素能够根据用户设备的宽高而自适应宽度，从而让元素中的内容随着设备宽高的变化而向两边填充，形成一种流状布局的页面。**流式布局也叫百分比自适应布局。**

## viewport 视口【重点】

viewport 称为视觉窗口，简称视口。

#### 定义

问题：

​	在进行移动端开发时，往往会碰到，明明已经让元素百分比自适应宽度了，当真正到移动设备显示的时候，元素的宽度却很大，并不是按照正常的百分比来显示网页。

原因：

​	这是因为在移动端设备的浏览器当中，**网页内容并不是基于浏览器**来设定元素宽度的，而是在浏览器与元素之间还隔着一层 容器，叫 viewport 容器，**这个容器只存在于移动端设备当中**，用于承载着网页内容，也就是说在移动端中真实的网页内容是基于 viewport层容器来自适应宽度的。

​	所以其实移动端设备的浏览器承托的其实是 viewport 层容器，然后 viewport 层容器承托 真实的网页内容。在主流设备中 viewport容器默认初始宽度为980px，而当我们将元素设定为100%宽度时，就会随着其虚拟父层 viewport容器的980px而自适应宽度为980px了。

如图释义:

![](viewport定义.png)

定义：

​	**viewport层容器是一个虚拟的容器，只存在于移动端设备当中。**

作用：

- 在移动端中用于承载真实网页，PC端没有viewport虚拟容器，PC端的网页内容直接基于浏览器宽度而自适应宽度。
- viewport容器可以进行缩放
- viewport容器可以设置缩放尺寸比例，一般为1.0，指的是让viewport层容器缩放到与设备宽度一致的比例
- viewport 容器可以规定是否允许用户缩放在viewport容器内的真实网页内容

#### 适配参数

要想让viewport与流式布局达到移动端设备的适配。

只需完成以下三点适配需求即可：

1、网页的宽度与viewport一致 > viewport 容器宽度与移动端浏览器宽度一致【与设备宽度一致】

2、网页内容的缩放比与PC端保持一致，也就是PC端网页内容怎么显示，移动端也一样怎么显示，一般宽度缩放比例为1.0

3、不允许用户自行缩放，视口禁止缩放。

以上三点都对应着 viewport 容器的三个主要适配功能。

viewport 容器的功能参数设定是通过 <meta /> 标签来完成的。如：

 标准化配置：

```html
<meta name="viewport"/>
<!-- 表示声明一个viewport容器，要准备对此网页上的 viewport容器进行一定的功能设定-->
```

一般将此语句设定在 <meta charset="UTF-8"> 后面，表示优先让浏览器执行 <meta name="viewport" /> 此语句，优先渲染网页显示模式。

#### 标准化参数

<meta name="viewport"/> 一般有以下五个常用参数，表示设定  viewport 容器不同的功能。
- width：	设置viewport视口的宽度
  - width: 320 : 表示设定当前移动端网页的viewport 容器 宽度固定为320px【这种方式不可扩展】
  - width：device-width：表示viewport容器宽度默认为设备宽度一致
- initial-scale：设置viewpor视口的默认缩放比
  - initial-scale：0-1为缩小。>1为放大。一般为 initial-scale=1.0，表示为viewport容器缩放比例与设备宽度成正比，相当于PC端一样。
- user-scalable：设置viewport视口是否允许用户自行缩放
  - 0 ： 表示禁止用户自行对 viewport 容器缩放
  - 1： 表示允许用户自行对 viewport 容器缩放
- minimum-scale：viewport视口与设备宽度之间的最小允许缩放比
  - 取值相对于initial-scale 的参数值。例如：minimum-scale= 1.0
- maximum-scale：viewport视口与设备宽度之间的最大允许缩放比
  - 取值相对于initial-scale 的参数值。例如：maximum-scale= 1.0

## 非主流分析【重点】

在一般情况下 <meta name="viewport"  content="width=device-width,initial-scale=1.0,user-scale=0"/>已经能解决适配大多数的移动开发了，但是在有些特殊情况下，却需要由不同的处理方式，也就是非主流标准配置，非标准化配置通常都是用于解决页面中的一些问题而存在的。例如：

#### 图片失真问题

例如，视口缩放比是0.5，网页的宽度是设备的宽度等。像这种情况，一般都是用来解决页面中图片图表失真导致图片模糊的问题的，提高页面的清晰度和显示的细腻度。 

##### 缘由：

在早期的时候，一个移动端的普通显示屏幕，例如 iPhone3，那时候的屏幕像素显示技术，1px 就等于 1个物理像素点，也就是说iPhone3物理分辨率【宽高】为320*480 ，那么其中屏幕中的内容就是由320 * 480个物理像素点拼凑而成的，这时候还能以肉眼在屏幕上看到颗粒，那些一个个的颗粒就是一个个的物理像素点。

而在往后，iPhone4 出现的时候，移动端的显示技术已经提升到了高清显示屏【视网膜屏，retina屏】，retina屏幕显示技术将更多的像素点压缩到一块屏幕中显示，以展示更细腻的页面效果。retina屏的屏幕，将1px可容纳的数量扩展到了两个物理像素点，显示的更为清晰，由此，虽然iPhone4 物理分辨率还是320*480 ，但是其真实的像素分辨率却已经达到了 640 * 960 翻了一倍。

而在现今，已经发展到了1px可以放置3个物理像素点的超清显示屏幕，例如iPhone6 Plus，而它的真实分辨率也变成了1242 * 680 的高度，但是其设备宽高是 414 * 680 也就是说，以414 * 680 宽高的设备存储1242 * 680 压缩三倍后的网页以超清显示，而不至于图片渲染由于设备分辨率过高而失真。

##### 原因：

​	之所以图片会出现失真问题是因为图片的宽高是固定的，当被用于不同设备渲染到屏幕上时，由于其屏幕显示的不同而导致图片渲染的不同，例如，老设备的屏幕1px=1物理像素点，会按照1:1 的形式渲染图片的物理像素宽高，也就是假设图片宽高为100px * 200px 那老设备就会开辟一个 100px * 200px 的区域给图片渲染并且以1:1 的形式贴合图片渲染。

​	而高清设备的屏幕 1px = 2 物理像素点，这时候图片如果还是按照1:1 的形式渲染那么就会失真，因为原先1px单位的容量到了高清屏幕已经变为了1px 有两个物理像素容量， 这样就会使得图片像素的内容在高清屏幕上进行像素分配，高清屏幕1px 需要2个物理像素点，你却以1:1 的形式给了它1个物理像素点，这时候完全渲染出来，每个px 单位的区域都还有一半的区域没有进行内容填充，就会导致图片失真。

这时候就可以通过viewport 的非主流配置来进行相应的缩放比例渲染，例如：iPhone4的时候，让其缩放比例为initial-scale:0.5，因为iPhone4屏幕所采用的是高清屏，1px = 2个物理像素点。但是缩放比例为0.5的话，那么真实网页的宽度就是以当前设备的宽度再加一倍，例如：iPhone4 设备宽高320px ，真实网页宽度 为 640px ，这其实就是相当于肉眼看不到的网页溢了一半出来，但是由于width：device-width 视口宽度等于设备宽度，这就相当于是将640px 的网页压缩显示在了 320px 的设备屏幕上显示，而由此可以解决由高清屏引发的图片失真问题。

超清屏同理，initial-scale:0.3

### 标准化的图片失真

在标准化 viewport 的图片图标失真问题都是通过压缩图标，图片宽高大小一倍甚至更多来解决图片失真问题的。

例如某个图表宽高大小为 400 * 400 ，那么在将其导入进HTML文件时，为其设定size宽高大小为 200 * 200，

**压缩其一倍的大小**，质量不变，也能解决图片失真问题。

如：

```css
/*压缩图标，避免图表失真问题*/
background: url(data:image/png;base64,iVBORw0KGgoA...) no-repeat;
background-size: 25px 20px;
```



## 移动开发CSS规范

### 样式管理

在进行移动端开发时，有许多的HTML标签在移动端都会有其不同的显示效果或者有特殊的显示效果，这时候可以通过以下方式来进行书写CSS文件。

同时编写一个CSS文件，除了元素自身特有的类样式之外，还有其他两种CSS分类：重置样式，公用样式。

#### 重置样式 reset css

​	**指的是可能会重复用到的CSS样式，一般为给*,html,body等大范围的标签设定样式这时候只需一个引入的CSS文件中为其设定即可，不需要在每个CSS文件中都为其设定样式**

#### 公用样式 common css

 	**公用样式指的是可以给任何元素使用的类样式，都是在元素转换为某个特定状态下时给定的CSS类样式，例如active，选中时的样式**

例如：

```css
/*reset css 重置样式：指的是可能会重复用到的CSS样式，一般为给*,html,body等大范围的标签设定样式
 	这时候只需一个引入的CSS文件中为其设定即可，不需要在每个CSS文件中都为其设定样式
 * */
*,
::before,
::after {
	margin: 0;
	padding: 0;
	
	/*针对移动端*/
	box-sizing: border-box;
	/*兼容低版本的手机端浏览器，现在手机端浏览器基本上都是基于Webkit内核了*/
	-webkit-box-sizing: border-box;
	/*清除移动端特有的点击时高亮背景色样式，将其设置为透明色【也可以根据需求设定为其他颜色】*/
	-webkit-tap-highlight-color: transparent;
}
body {
	font-size: 14px/1.5;
	color: #333333;
	font-family: "微软雅黑",sans-serif;
}
ul,ol {
	list-style: none;
}
a {
	text-decoration: none;
}
input,textarea {
	border: none;
	outline: none;
	resize: none;
	/*清除input在移动端中特有默认的立体阴影效果样式*/
	-webkit-appearance: none;
}

/* common css 公用样式
 	公用样式指的是可以给任何元素使用的类样式，都是在元素转换为某个特定状态下时给定的CSS类样式，例如active，选中时的样式
 * */
.f_left {
	float: left;
}
.f_right {
	float: right;
}
.clearfix::before,
.clearfix::after {
	content: "";
	display: block;
	height: 0;
	visibility: hidden;/*隐藏，但是还是占着实际位置*/
	clear: both;/*清除浮动*/
}

```

### 移动端特有属性

1、点击时默认高亮元素灰色背景色

```css
-webkit-tap-highlight-color: transparent;
/*清除移动端特有的点击时高亮背景色样式，将其设置为透明色【也可以根据需求设定为其他颜色】*/
```

2、input 元素默认有立体阴影效果

```css
-webkit-appearance: none;
/*清除input在移动端中特有默认的立体阴影效果样式*/
```

3、兼容移动端盒子模型

```css
/*针对移动端*/
box-sizing: border-box;
/*兼容低版本的手机端浏览器，现在手机端浏览器基本上都是基于Webkit内核了*/
-webkit-box-sizing: border-box;
```

### 设计版心容器

在设计一个移动端的布局时，通常都会有一个标准化的设计稿，设计当前网页的布局方式以及内容，而这种设计稿也是基于用户常用的设备宽高而设定的。一般有以下两种设计稿。

640px 大小的设计稿：在早期，iPhone4出现的时候，手机屏幕由普通屏幕转换为了高清屏幕，这时候为了避免图片不失真而出现了 viewport 非标准化配置 initial-scale=0.5，让640px 大小的网页内容压缩在320px大小的设备宽度下进行显示，以避免图片失真。

750px 大小的设计稿：与上同理，由于如今的手机宽高越来越大，基本上设计稿也会随着手机宽高潮流的大小而变化，如今最为适应的就是 750px 的设计稿。标准参考设备 iPhone6。

CSS 规范

```css
/*版心容器*/
/* 此版心容器只在320px-640ox之间的移动端设备自适应*/
.jd_container {
	/*宽度为当前容器宽度100%*/
	width: 100%;
	
	/*最大宽度640px ，与设计稿的大小有关，也可以根据现今手机宽度潮流改为750px
	 * 此元素最大宽度为640px，如果设备宽度大于了640px，那么此元素的宽度永远定格为640px
	 目的：为了保证图片不失真，因为640px 相对于 320px 的设备为一倍，在320px 左右大小宽度的设备能很完美的显示图片而不至于失真
	 * */
	max-width: 640px;
	/*此元素最小宽度为320px，如果设备宽度小于了320px，那么此元素的宽度永远定格为320px
	 目的：保证网页布局不会因为宽度太小，例如150px 而导致网页布局奔溃
	 * */
	min-width: 320px;
	margin:  0 auto;
}
```



## touch事件【重点】

touch事件指的是手机对触屏设备的操作所触发的事件，touch事件是移动端的特有事件，触屏设备例如Android，IOS才有的事件。

注意：

**给元素绑定touch事件时，最好不要使用 以 ‘on’ 开头的 DOM 0 级事件绑定方式**，如 ontouchstart ，因为on 事件绑定方式会存在有兼容性问题，并且当第二次为同一个元素绑定同一个touch事件时，之前绑定过的touch事件**会被覆盖**。

**所以最好使用 addEventListener() / attachEvent()  的兼容性事件绑定方式来为元素绑定touch事件。**

代码示例：

```javascript
window.onload = function (){
	var div = document.querySelector("div")
	if(window.addEventListener){
		div.addEventListener("touchstart",function (){
			console.log("touchstart")
		})
	}else {
		div.attachEvent("touchstart",function (){
			console.log("touchstart")
		})
	}
}
```



touch事件按照操作流程细分为以下几种事件：

#### touchstart 事件

手指刚刚触摸到屏幕时，触发的事件

代码示例：

```javascript
var div = document.querySelector("div")
if(window.addEventListener){
	div.addEventListener("touchstart",function (){
		console.log("touchstart")
	})			
}else {
	div.attachEvent("touchstart",function (){
		console.log("touch")		
    })				
}
```



#### touchmove 事件

手指在屏幕上滑动时，持续触发此事件。

代码示例：

```javascript
var div = document.querySelector("div")
if(window.addEventListener){
	div.addEventListener("touchmove",function (){
		console.log("touchmove")
	})			
}else {
	div.attachEvent("touchmove",function (){
		console.log("touchmove")		
    })				
}
```



#### touchend 事件

手指离开屏幕时，触发的事件。

代码示例：

```javascript
var div = document.querySelector("div")
if(window.addEventListener){
	div.addEventListener("touchend",function (){
		console.log("touchend")
	})			
}else {
	div.attachEvent("touchend",function (){
		console.log("touchend")		
    })				
}
```



#### touchcancel 事件

被迫终止滑动时，触发的事件【不常用】。

指的是当手指还正在滑动时，突然被另外一个程序或者脚本打断用户的滑动过程，从而触发的事件。

代码示例：

```javascript
var div = document.querySelector("div")
if(window.addEventListener){
	div.addEventListener("touchcancel",function (){
		console.log("touchcancel")
	})			
}else {
	div.attachEvent("touchcancel",function (){
		console.log("touchcancel")		
    })				
}
```



#### 滑动效果分析

滑动效果的实现：

**根据依据就在于父操作子，使用一个祖父容器固定宽高，一个超长的ul 容器，由 这个超长的  ul 容器来配合touch事件实现滑动效果，从而达到控制 ul 容器里面的 li 元素的滑动。看似滑动的是 li 元素，其实滑动的是 ul 容器**

PC 端可以依靠定位以及鼠标移动来实现滑动。

移动端则是依靠的是touch相关事件,根据触摸位置的改变，改变对应元素的位移translate，如果对应触摸位置【手指】滑动到了一定程度的距离之后，就产生其他效果。

实现要点：

- 监听触摸位置的改变、
- 获取当前触摸点的坐标
- 计算位移再进行滑动,当触摸位移达到一定距离时进行滑动效果

常见滑动效果代码示例：

##### 左右滑动【轮播图】

```javascript
var  banner = function (){
	var banner = document.querySelector(".jd_banner")
	var img_box = banner.querySelector(".jd_banner-img")
	var index = 1 // 当前图片的索引值
	var width = banner.offsetWidth // banner容器的宽度，每次图片轮播的距离
	
	var point = document.querySelector(".jd_banner-point").querySelectorAll("li")
	
	/*提取方法*/
	var addTransition = function (){
		img_box.style.transition = "all 0.5s"
		img_box.style.webkitTransition = "all 0.5s"
	}
	
	var removeTransition = function (){
		img_box.style.transition = "none"
		img_box.style.webkitTransition = "none"
	}
	
	var setTransfrom =  function (translateX){
		img_box.style.transform = "translateX("+translateX+"px)"
		img_box.style.webkitTransform = "translateX("+translateX+"px)"
	}
	
	/*1、无缝滚动*/
	var timer = setInterval(function (){
		index++
		
		/*设置过渡效果*/
		addTransition()
		
		//设置图片每次滑动的距离
		setTransfrom((-index * width))
		
		/*
		 * 实现原理：
		 * 1、无缝滚动的ul与li图片实际宽度是大屏幕几倍的，所以要通过调用li 元素的索引来切换每个li元素的位移。
		 * 2、由于无缝滚动图就是第一个元素为最后一个元素，最后一个元素为第一个元素包裹着才能实现无缝滚动，所以先创建index索引变量，初始值为1，
		 * 代表调用的是第一张图片。并其创建一个定时器，在其中index++
		 * 3、获取到装载图片的 ul 容器，其实实现位移的并不是li 元素，而是ul容器， 让ul容器每次位移一个li 元素的宽度，相当于
		 * 就是位移每个li元素，而移动的宽度决定与装载ul容器的banner 父元素。
		 * 4、获取到banner容器的width宽度，代表每次translateX唯一的距离
		 * 5、在定时器中对ul容器进行过度，translate 的样式设定。index 相当于是控制循环的最大值
		 * 6、设定ul 容器滑动的距离，而是取决于当前index 的值 * banner容器的宽度，也就是相当于，第一次 index 为 1 ,banner宽度为200px ,ul容器
		 * translateX 唯一200px，如果是第二次，index 为 2 【2*200 = 400】 ，第二次ul容器唯一 400px，而每个li元素的宽度也相当于是banner的宽度，所以
		 * 这就能实现每次位移增加一个 li 元素的宽度往前覆盖。由此类推。而由于是往左移动，为X轴负方向，所以是-index*width得出轮播图每次轮播的距离
		 * */
		
	},2000)
	
	/*当ul容器过渡效果结束之后，判断是否为最后一张图片，
	 * 如果是则【暂时清除最后一张图片的过度效果】，直接定义到第一张图片*/
	img_box.addEventListener("transitionend",function (){
		/*
		 * 注意：虽然这个方式可以让滚动到最后一张图片时定位到第一张图片重新滚动，
		 * 但是由于元素每次切换时都会自带过渡效果，所以最后一张切换到第一张图片的过程是有带过渡效果的，不美观，也没有实现无缝滚动的效果。
		 * 所以在最后一张图片转换到第一张图片的这个过渡过程中，将其过渡效果清除，而是直接显示第一张图片的形式切换到第一张图片。
		 * */
		/*
		 原理：在切换到最后一张图片时，利用倒数第二张图片切换到最后一张图片的过渡时间，将其瞬间定位到第一张图片，index = 1，
		 然后清除最后一张图片你的过渡效果。重点是【清除过渡效果】
		 * */
		if(index >= 8 ){/*无缝滚动*/
			index = 1
			/*清除过渡效果*/
			removeTransition()
			/*然后再位移过去，就相当于是直接定位到第一张图片的位置上，没有任何慢动作效果*/
			setTransfrom((-index * width))
		}else if(index <= 0) {/*无缝滑动*/
			index = 8
			/*清除过渡效果*/
			removeTransition()
			/*然后再位移过去，就相当于是直接定位到第一张图片的位置上，没有任何慢动作效果*/
			setTransfrom((-index * width))
		}
		/*经过处理的index范围为 1-8 ，正好对应点 li 元素的 0-7 索引，直接在其后面调用index*/
		points()
	})
	
	/*2、点图标样式切换*/
	var points = function (){
		/*遍历点 li 元素*/
		for(var i = 0;i < point.length;i ++){
			/*
			 通过元素的 classList 类样式数组获取到当前元素的所有类样式，再通过classList自带的remove() 方法删除指定类样式
			 * */
			point[i].classList.remove("now")
		}
		point[index-1].classList.add('now')
	}
	
	/*3、滑动效果*/
	/*
	 实现原理：
	 	滑动效果的实现是需要给banner容器绑定touchstart，touchmove，touchend三个touch事件，
	 	1、当用户第一次触摸时，启用touchstart事件记录下第一个触摸点的clientX位置，用作最后的滑动距离比较，并且关闭定时器，让图片先不滚动
	 	
	 	2、当用户进行滑动时，启用touchmove事件，记录下每次滑动产生的新触摸点的位置，然后使用当前的新触摸点的位置减去第一个触摸点的位置，如果得到的值为正值，代表
	 	用户是向右滑动，如果得到的值为负值，代表用户是向左滑动。最后使用得出的值加上(-index*width) 也就是最后图片随着手指滑动所位移的距离。
	 	
	 	3、当用户停止滑动时，启用touchend事件，并获取最后一个触摸点的位置，与第一个触摸点的位置进行比较，如果距离大于一定程度，则执行切换图片，否则吸附回边缘
	 * */
	var startX = 0
	var distanceX = 0
	var isMove =false
	banner.addEventListener("touchstart",function (e){
		clearInterval(timer)  // 每次即将要滑动时，清除定时器，让图片不切换
		startX = e.touches[0].clientX	/*记录第一个触摸点位置，用于后期比较判断*/
	})
	
	banner.addEventListener("touchmove",function (e){
		var moveX = e.touches[0].clientX	/*新触摸点位置*/
		/*新触摸点位置减去第一次触摸点位置，得出最终要判断用户滑动方向以及图片位移的最终值*/
		distanceX = moveX - startX 
		var translateX = (-index * width) + distanceX
		/*每次图片随着手指滑动时，清除其过渡效果，再使用新位移距离实时定位*/
		/*清除过渡*/
		removeTransition()
		/*实时定位*/
		setTransfrom(translateX)
		
		isMove = true  //滑动过可以进行判断
	})
	
	banner.addEventListener("touchend",function (){
		
		if(isMove){//滑动过
			/*
			 滑动结束后，使用计算滑动的最终值，判断此滑动值是否大于当前banner容器的宽度3/1，如果
			 大于则进行切换图片，否则吸附回边缘
			 * */
			/*5、 当滑动距离够了时，跳转到上一张/下一张*/
			if(Math.abs(distanceX) > width/3){
				
				if(distanceX >=0){// 用户向左滑动，下一张
					index --
				}else {//用户向右滑动，上一张
					index ++
				}
				
				/*添加过渡效果*/
				addTransition()
				/*实时位移*/
				setTransfrom((-index * width))
				
			}else {
				
			/*4、滑动距离不够时，吸附回边缘,也就是将最终滑动值赋值给translateX即可*/
				/*过渡效果*/
				addTransition()
				/*实时位移*/
				setTransfrom((-index * width))
			}
			
			/*滑动结束完之后，重置定时器与参数*/
			startX = 0
			distanceX = 0
			isMove =false
			
			clearInterval(timer)
			timer = setInterval(function (){
				index++
				addTransition()
				setTransfrom((-index * width))
			},2000)
		}
		
		
	})
}
```

##### 上下滑动

```javascript
var left = document.querySelector(".cate_left")  //父容器
	var left_box = left.querySelector("ul")		 // ul子容器
	
	var startY = 0
	var distanceY
	var currentY = 0   /*核心点：记录用户每次滑动的最新位置，每次滑动之前，以上一次记录下来的最新位置为基准再进行滑动，否则每次都是从top:0px进行滑动*/
	left_box.addEventListener("touchstart",function (e){
		startY = e.touches[0].clientY
	})
	
	left_box.addEventListener("touchmove",function (e){
		var moveY =  e.touches[0].clientY
		distanceY = moveY - startY  /*用户滑动的距离*/
		var translateY = currentY + distanceY    /*最新一次滑动的位置加上用户滑动的距离等于这次滑动的距离以及位置基准*/
		console.log(distanceY)
		if(distanceY > 0){ 向下滑动为正值
			left_box.style.transform = "translateY("+(translateY)+"px)"
			left_box.style.webkitTransform = "translateY("+(translateY)+"px)"
		}else {向上滑动为负值
			left_box.style.transform = "translateY("+(translateY)+"px)"
			left_box.style.webkitTransform = "translateY("+(translateY)+"px)"
		}
		if(distanceY >= 50){
			
		}else if (distanceY <= 0){
			
		}
	})
	
	left_box.addEventListener("touchend",function (){
		/*每次手指离开后，记录下最新一次滑动的距离*/
		currentY = currentY + distanceY
	})
```



#### Event 对象

Event对象 在touch事件当中代表 一个手指在屏幕上的触摸点，因为每次触发一次touch事件，就相当于是产生了一个触摸点，这时候触摸点在此事件当中就是Event对象。

而Event 对象当中有三个需要重点关注的属性，这三个属性都是从不同方面来记录触摸点的个数集合，可通过这些属性,查看现在有多少个触摸点，也就是有多少个手指触摸到了屏幕，从而触发了touch事件。

**changedTouches  : 记录当前页面最新改变的触摸点集合的个数，所有touch事件都会有此属性，touchend会留下最后一次产生的触摸点**

注意：touchmove会产生很多触摸点，触摸点的产生与销毁基本上都是在一个点上，只要手指在触摸的同时移动了，那么就会根据新位置产生一个新的触摸点以及相应的Event 对象。

**targetTouches  :  记录当前指定元素上面的所有的触摸点的集合个数，touchend事件中会被销毁。**

**touches  :  记录当前页面上所有的触摸点的集合个数，touchend事件中会被销毁。**

##### Touch触摸点对象

触发touch事件之后产生的每个Event事件对象中的触摸点集合中所记录的每个触摸点对象当中，都会存有其触摸点所在的位置相关属性。

- **clientX /  clientY**【常用】
  - 基于当前视口的触摸点的X/Y轴坐标。
- **pageX / pageY **
  -  基于当前页面的触摸点的X/Y轴坐标，与clientX/Y的值一样。
- **screenX / screenY   **
  - 基于当前屏幕的触摸点的Y轴坐标。
  - 也就是加上设备屏幕所有的宽高来计算触摸点的X/Y轴坐标。

### jQuery的 touch事件

在使用 jQuery 为元素绑定touch事件的时候，由于jQuery对于原生JS的操作以及返回结果进行了一定的封装， **所以jQuery 返回的touch 事件中的 Event 对象当中其实并没有直接属性 touches**，但是毕竟只是框架，虽然没有直接返回 touches 属性，但是还是离不开原生JS的影子，所以**jQuery 将 原生JS 中 touch 事件的 原生Event 对象使用 originalEvent 属性 封装存储起来了，可以通过调用 originalEvent.touches[0] 获取达到 touch 事件的触摸点对象【相当于原生Event对象被jQuery包了一层进去】。**

如：

![](jQ的touch事件.png)

## 理解手势事件

代码示例：

```javascript
/**
* 手势事件理解：
* 所谓的手势事件其实就是，让元素绑定touchstart，touchmove，touchend三个事件时候，使用touchstart事件记录的第一个X/Y轴的触摸点
* 在touchmove事件中，获取多个X/Y轴的新触摸点存储起来
* 最后在touchend事件当中判断新触摸点与原始触摸点之间的距离是否大于指定距离，如果大于指定距离则执行手势   事件，否则不执行
* */
window.onload = function (){
	var startX = 0
	var startY = 0
	var distanceX = 0
	var distanceY = 0
	var isMove = false
	document.querySelector("div").addEventListener("touchstart",function (e){
		startX = e.touches[0].clientX
		startY = e.touches[0].clientY
	})
				
	document.querySelector("div").addEventListener("touchmove",function (e){
		var moveX = e.touches[0].clientX
		var moveY = e.touches[0].clientY
		distanceX = moveX - startX
		distanceY = moveY - startY
		isMove = true
	})
				
	document.querySelector("div").addEventListener("touchend",function (e){
		if(isMove){
						
			if(Math.abs(distanceX) >= 50){
				console.log('右滑')
			}else {
				console.log('左滑')
			}
						
			/*正上，下负*/
			if(Math.abs(distanceY) >= 50){
				console.log('上滑')
			}else {
				console.log('下滑')
			}
		}
	})	
} 
```



## click 事件

特点：click事件在移动端中会有 300 ms  的延迟，这是因为要腾出一定的时间给 touch事件执行，之后再去执行click事件。虽然这个特点能够让touch事件有充足的时间执行，但是这也造成问题。

问题：移动端的click事件，响应过慢，用户体验差。

这个问题可以由以下两种解决方案来避免。

解决方案：

#### 【1】 tap 方案

tap  事件是比 click 事件响应更快，且是由 touch事件衍生出来的问题解决方案。

其中，要想使用 tap 方案，一般都是通过引入 zepto.js 库使用。

tap  事件其实并不是一个真实的明面上可提供回调函数的事件对象，它是一个定义，用于解决问题的方案。

由于click 事件默认有 300 ms 延迟导致用户体验下降，所以这时候提出了 tap 事件的解决方案。

tap事件的满足条件有如下：

1、响应比 click 事件快

2、 不能有滑动

以上两个条件满足才能称之为是 tap 事件。

**其实 tap  事件本质上还是 touch事件，只不过是根据 touch事件的响应事件做了规定，如果低于 150 ms，且没有发生滑动事件，只是单纯的点击事件，那么这就是 tap 事件，反之，只能称之为普通的 touch 事件。**

由此可得知，tap 事件其实就是一个 问题处理程序方案。其中，以 zepto.js 库为例。

#### 【2】FastClick 插件

这是一个 第三方插件库，在移动浏览器上发生介于轻敲及点击之间的指令时，能够摆脱 移动端的 click 事件的300ms 的延迟，提高响应效率。

## IScroll 区域滚动插件

在移动端当中，不免有额很多地方都需要用到滑动效果，为此，IScroll插件很好的解决了此效果， 并提供了便捷的API使用。如：

页面结构：

```html
<div class="hot_category">
    <ul>
        <li>...</li>
        <li>...</li>
        <li>...</li>
        ....
    </ul>
</div>
```



初始化构造函数

```javascript
new IScroll(document.querySelector(".hot_category"),{
	scrollX:false,
	scrollY:true
})
```

**注意：IScroll.js 插件在Google的模拟器下是无效的，但是真机有效**

## 注意事项

#### 1、不用jQuery【除非必要】

原因：

- jQuery体积大，比较占用网络资源
- jQuery兼容了很多低版本浏览器，但是在手机端并没有这个必要，因为基本上手机端都是高版本浏览器

#### 2、关于移动端的定位

在移动端开发当中，如果元素使用了 position:absolute; 绝对定位，那么其 left/right/top/bottom ，最好别设置百分比！因为，百分比会随着宽高度的增加而增加， 到时候设备宽高比较大的时候，元素位置就会偏移过多，所以尽量使用，rem,px等矢量值来绝对定位。

## 响应式布局开发

响应式开发不同于流式布局开发，流式布局开发虽然能够很好的自适应某一个范围内的设备宽度的显示效果，但是随着移动设备的种类，屏幕宽高越来越繁杂，很多时候，流式布局开发的一套不怎么完美兼容另一个终端设备的显示，由此，在2010年由推特的前端工程师提出，响应式开发的概念。

#### 开发现状

在早期的时候，移动设备的种类无非就几种，宽高也是固定的差不多，那时候使用流式布局只需要面对一套设备宽高开发出对应样式兼容的移动端页面即可，但是随着设备的更新，迭代，设备种类越来越繁杂，手机宽高大小大多不一致，往期的PC端一套页面，手机端一套页面的移动开发方案已经不适用于现在的手机设备兼容了，于是提出了响应式开发。

响应式开发旨在利用CSS3新特性中的媒体查询技术 @media ，开发出一套能同时兼容多个终端设备，如PC端，IPad端，手机端等终端设备的页面。一套页面，兼容多个设备，比往期的一套PC端，一套移动端，更加节省开发成本。

注意：一般要适配响应式的页面都不会设计的内容太多，一般都比较简洁，否则内容太多不好兼容手机端。

### 开发原理

响应式开发的依据其实就是利用CSS3新特性中的 Media Query 【媒体查询技术 书写为 **@media**】。这项CSS技术，能够通过查询 screen 【终端设备】的宽度来指定某个宽度区间的网页布局。

一般来说，根据每个终端设备的宽度大概进行分类，常用分类如以下：

- 超小屏幕【手机端】 768px 以下
- 小屏设备【iPad 端】 768px-992px
- 中等屏幕【iPad Pro 端】 992px- 1200px
- 宽屏设备 【PC端】 1200px 

以上四种分类，指的是终端设备的大致宽度区间。利用CSS3 中的 @media 技术可以分别对其宽度进行特别的样式设定的。

### 媒体查询的实现原理

@media 语法：

```css
@meida screen and (min-width: 1200px){
	-- css内容...    
}
@语法	 目标【设备屏幕宽度】 【and条件衔接】  （【条件】）{
    当满足了以上条件时，这里面的CSS 内容才会生效。   
}
```

简写语法：【**默认情况下，@media 媒体查询默认查询的就是设备屏幕宽度**】

```css
@media (min-width: 1200px){
    -- css内容..
}
```

响应式CSS样式 

【以PC端优先】代码示例：

```css
.container {
	width: 1200px;
	height: 300px;
	margin: 0 auto;
	background-color: red;
}
/*PC 端---最小宽度1200px*/
@media only screen and (min-width: 1200px) {
	.container {
		width: 1300px;
		background-color: yellow;
	}
}

/*大屏 端-- 最小宽度992px and 最大宽度 不能超过 1200px*/
@media only screen and (min-width: 992px) and (max-width: 1200px){
	 .container {
	 	width: 950px;
	 	background-color: gray;
	 }
}

/*IPad 端-- 最小宽度768px and 最大宽度 不能超过 992px*/
@media only screen and (min-width: 768px) and (max-width: 992px){
	 .container {
	 	width: 760px;
	 	background-color: green;
	 }
}

/*手机端---最大宽度768px*/
@media only screen and (max-width: 768px) {
	 .container {
	 	width: 100%;
	 	background-color: blanchedalmond;
	 }
}
```

【以移动端端优先】简写代码示例：

```css
/*移动端*/
.container {
	width: 100%;
	height: 300px;
	margin: 0 auto;
	background-color: red;
}

@media (min-width: 768px){
	 .container {
	 	width: 760px;
	 	background-color: green;
	 }
}

@media (min-width: 992px){
	 .container {
	 	width: 950px;
	 	background-color: gray;
	 }
}

@media (min-width: 1200px) {
	.container {
		width: 1300px;
		background-color: yellow;
	}
}
/* 按照向上覆盖的原理书写*/
```



**注意：只有配合 viewport 层移动端的max-width: 768px才能使用，否则由于 viewport 层默认宽度为 980 / 920px ，而导致了会被max-width: 992px 识别并覆盖，所以要先修改 viewport 层的宽度才能让其响应。【由此可以得出， viewport 层的宽度 == body 的宽度 == 设备的宽度】**

注意：

**当编写的 @media 媒体查询语句是相同内容跟相同条件情况下，按照书写顺序由下至上进行CSS 样式覆盖。**

例如：

```css
.container {
    width: 1200px;
    height: 200px;
}
/* 向上覆盖 */
@media (min-width: 1200px){
    .container {
        width: 1170px;
        height: 200px;
    }
}
/* 向上覆盖 */
@media (min-width: 992px){
    .container {
        width: 970px;
        height: 200px;
    }
}
/* 向上覆盖 */
@media (min-width: 768px){
    .container {
        width: 100%;
        height: 200px;
    }
}
```



## 软件的生态圈

所谓一个软件，框架的生态圈其实指的就是在人们使用这个产品的过程当中，会有一定的反馈，可以根据反馈中看出人们使用产品的体验好坏而看出这个产品的完善性，可用性等特点，而且也可以从用户反馈中提取软件的Bug，开发人员即可不断地对软件进行更新迭代，修复Bug，而由此一步一步的逐渐完善软件产品，从而使软件产品逐渐强大起来，生态圈逐渐丰富指的也就是有许多人用，许多人反馈问题，这一整个过程就叫做生态圈。



## rem 适配布局

rem 是一种计算单位，可以在移动端都使用 rem 进行适配性布局。同时，与其相类似的还有 em 。

em : 基于父容器的字体大小来计算值。

​	例如：父容器的font-size: 16px; ，子容器的 font-size: 1em; 【1em = 16px】。也就是说 em 相对于父元素的字体大小作为 1em  大小的单位。

rem：基于页面根元素 <html/> 标签的字体大小来计算值【也就是整个页面的默认字体大小】。r ： root【根】

​	一般<html >标签内的字体大小默认为 16px，所以**默认 1 rem = 16px**。

适配方案：

​	由于 px 属于固定单位，一旦设定后期无法为响应式进行动态修订元素的 px 大小，所以在进行响应式开发时，已经不推荐使用 px 来作为元素的大小单位，而是使用 rem 进行自适应的适配布局。

​	rem 可以根据当前页面的字体大小来设定 rem 单位的值，在进行响应式开发时，可以事先根据设备宽高大小设定 <html> 标签的 font-size 字体大小值，最后使用 rem 来规定页面所有元素的大小单位，这样就能实现更改一个<html>元素的 字体大小值，从而更改页面中所有元素的宽高大小值，实现等比例缩放的自适应布局。

适配方案代码示例：

CSS 

```css
/*默认设备*/
html {
	font-size: 50px;
}
body {
	margin: 0;
	padding: 0;
	line-height: 1;
}
header {
	width: 100%;
	height: 1rem;
	border: 1px solid #FFF8DC;
	background: rgba(41,60,85,1);
	color: #FFF8DC;
	text-align: center;
	font-size: 0.4rem;
	line-height: 1rem;
	box-sizing: border-box;
}

/*根据设备大小，设定 html 标签的font-size大小，让页面中的 rem 单位以 html 的font-size做出适配，达到等比例缩放布局*/

/*移动端部分主流机型适配*/
@media only screen and (min-width: 320px) {
	html {
		font-size: 35px;
	}
}
@media only screen and (min-width: 360px) {
	html {
		font-size: 40px;
	}
}
@media only screen and (min-width: 410px) {
	html {
		font-size: 45px;
	}
}

/*IPAD 端  768px - 992px*/
@media only screen and (min-width: 768px) {
	html {
		font-size: 65px;
	}
}

/*大屏端  992px  - 1200px*/
@media only screen and (min-width: 992px) {
	html {
		font-size: 80px;
	}
}

/*超大屏端  1200px以上*/
@media only screen and (min-width: 1200px) {
	html {
		font-size: 50px;
	}
}
```

HTML 

```html
<html>
	<head>
		<meta charset="UTF-8">
		<meta name="viewport" content="width=device-width,user-scalable=no,initial-scale=1.0"/>
		<title>rem 适配布局</title>
	</head>
	<body>
		<header>
			瓢城网
		</header>
	</body>
</html>
```



由此可以发现，虽然 rem 适配布局可以完成一个 html 元素控制页面自适应效果，但是由于为了精确度，基本上需要适配很多种主流机型，才算是完好的 rem 适配布局项目。

## 移动端开发四大布局

在基于 viewport 的移动端开发中，主要有以下四种布局完成移动端的适配方案，布局方式也可以组合起来使用：

- 伸缩容器布局：
  - flex。将盒子定义为弹性盒子模型【display:flex;】，可根据 flex 属性规定弹性盒子之间所占据的行列大小【类似于bootstrap 栅格系统】。
- 流式布局：
  - 采用将元素的宽高设置为 % 百分比形式，按照不同设备的宽度大小不同从而进行百分比伸缩。
- 响应式布局：
  - 主要采用 @media 媒体查询技术分别对不同设备进行针对性处理。【超小屏还是使用的流式布局】
- rem 自适应布局：
  - 利用 rem 单位的特性【基于 html 根元素的 font-size 属性，默认font-size:16px，所以默认1rem = 16px】，但是后期可根据此特性更改 html 标签的 font-size 属性，将 页面中所有元素的宽高，边距布局值都设置为 rem 单位，这样就会随着 html 标签的font-size属性的改变，rem 的值也会随着改变，从而连着所有应用了 rem 单位的元素的内容，宽高都会随着改变，从而实现一连串的自适应等比例伸缩效果。
  - 其次，rem 自适应布局可结合流式布局、伸缩布局做移动端的整体适配。



## 关于响应式开发的注意事项

1，真机测试的时候，ajax请求一直返回error

   原因分析：

               1，请求成功，但是返回error：

                        在浏览器中模拟移动端测试，发现会提示请求头错误，这种情况多半是由于，访问前后端存在跨域的问题，在后端添加跨域处理，一般可以解决问题。

 

2，真机测试的时候，无法请求后台

                      在浏览器中，可以正常请求数据，在移动端真机测试，无法请求：

                             （1）检测移动端和服务器是否处于同一个局域网下面，（如果你的计算机有线，手机连接了光猫的wifi,则无法通讯），如果是笔记本，一般笔记本分享wifi,移动端连接，则可以正常通讯

                              （2）检测请求地址，应该为局域网内部ip

​				（3）检测是否开启了防火墙，防火墙一般会拦截此类外部请求

重点：

由于不同设备终端【等同于不同浏览器】的请求属于跨域请求，所以要为响应体设定跨域请求设置。如：

```java
response.setHeader("Access-Control-Allow-Origin", "*");//设置允许跨域请求的头属性
```

