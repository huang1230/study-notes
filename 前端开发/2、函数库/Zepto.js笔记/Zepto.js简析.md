## Zepto 

Zepto 是一个轻量级，主要针对现代高级浏览器的JavaScript 库。

Zepto 的缘来主要是由于 jQuery 对于移动端开发的需求并不是很适用，比较大材小用，jQuery 相比较于移动端开发比较重量级，很多地方没必要用到，所以 在早期的时候，Zepto的作者想针对于移动端开发做出一个类库，但是由于当时大部分前端人员适用的类库都是 jQuery ，为了让前端开发人员更快入手这个框架，Zepto的作者将Zepto 的内置API以及操作原理都效仿 jQuery，让 Zepto.js 大部分操作都类似于 jQuery 。可以这么说，Zepto是缩水版的 jQuery ，而 Zepto 则主要用于移动端开发。

Zepto 库的设计目的是为了让 Zepto 提供 类似于 jQuery的API，但也并不是 100% 的覆盖jQuery，它的目的是为了有一个 5k - 10k【jQuery是 80k - 90k】的通用库【效仿 最火热框架 jQuery】，拥有轻量级的体积，下载快，执行速度也快，比较适用在移动端开发。这样前端开发人员只需要将精力放在适合的应用开发即可，不需要再重新学习一个新框架。

注意：由于Zepto 主要面向于移动端开发，所以对于各大主流浏览器的兼容性处理并不好，所以如果在有必要对其他浏览器做兼容时，还可以用回 jQuery。

**Zepto  API中文站 ： <https://www.html.cn/doc/zeptojs_api/> **

基本格式：

```html
<script src="zepto.min.js"></script>
```



## Zepto 模块

Zepto 采用模块化设计，将每个不同功能的模块进行分离，并提供API给开发人员使用。

所谓的模块化设计，其实就是将每个解决了问题或实现某种功能的一块代码，使用作用域概念将其封装到某个域当中存储并对外提供接口以便使用，这样做的目的是防止全局变量污染，如果不采用模块化设计的话，那么所有函数，变量都创建在全局作用域中，难免造成变量命名冲突，内存耗能过高，变量相互污染等问题，这样好类似于Java等强类型语言的 类模块化设计【使用类实现并封装一个功能】。

Zepto 框架主要共构建了以下几种模块：zepto，Ajax，Event，表单，IE【IE 10以下兼容】

**注意：如果`$`变量尚未定义【未引入jQuery】，Zepto就设置全局变量`$`指向它本身。** 

##### 模块分布

| 模块       | 默认是否引用 | 描述                                                         |
| ---------- | ------------ | ------------------------------------------------------------ |
| zepto      | 是           | 核心模块；包含许多方法 ，例如$.each()...                     |
| event      | 是           | 通过 `$on() ` 和 `$.off()` 处理事件                          |
| ajax       | 是           | XMLHttpRequest 和 JSONP 实用功能                             |
| form       | 是           | 序列化  &  提交 web表单                                      |
| ie         | 是           | 增加支持桌面的 Internet Explorer 10+ 和 Windows Phone8 的兼容 |
| detect     |              | 提供 `$.os`和 `$.browser`消息  ，通过BOM操作输出系统信息，类似于console.log(window.navagitor.userAgent) 操作系统 输出当前浏览器版本信息 |
| fx         |              | The `animate()`方法                                          |
| fx_methods |              | 以动画形式的 `show`, `hide`, `toggle`, 和 `fade*()`方法.     |
| assets     |              | 实验性支持从DOM中移除image元素后清理iOS的内存。              |
| data       |              | 一个全面的 `data()`方法, 能够在内存中存储任意对象。          |
| deferred   |              | 提供 `$.Deferred`promises API. 依赖"callbacks" 模块.  当包含这个模块时候, [`$.ajax()` ](https://www.html.cn/doc/zeptojs_api/#$.ajax)支持promise接口链式的回调。 |
| callbacks  |              | 为"deferred"模块提供 `$.Callbacks`。                         |
| selector   |              | 实验性的支持 [jQuery CSS 表达式](https://www.html.cn/jqapi-1.9/category/selectors/jquery-selector-extensions/) 实用功能，比如 `$('div:first')`和`el.is(':visible')`。 |
| touch      |              | 在触摸设备上触发tap– 和 swipe– 相关事件。这适用于所有的`touch`(iOS, Android)和`pointer`事件(Windows Phone)。 |
| gesture    |              | 在触摸设备上触发 pinch 手势事件。 【双指缩放事件】           |
| stack      |              | 提供 `andSelf`& `end()`链式调用方法                          |
| ios3       |              | String.prototype.trim 和 Array.prototype.reduce 方法 (如果他们不存在) ，以兼容 iOS 3.x. |

## Zepto 实现轮播图

<script> 模块引入【在使用 Zepto.js 的时候，默认情况下，Zepto包中支持的模块只有5个，如果想要用一些扩展性的模块，就必须再引入相关模块才能使用。】

```html
<!--Zepto 核心模块 主要用于一些简单的操作-->
<script src="asset/zepto-1.2.0.min.js"></script>
<!--selector Zepto CSS扩展性选择器模块-->
<script src="asset/selector.js"></script>
<!--fx Zepto动画扩展模块-->
<script src="asset/fx.js"></script>
<!--touch 手势事件模块，Zepto专门为移动端开发，封装了很多关于手势的事件，如双击，单击，轻触，左滑，右滑，长按等...-->
<script src="asset/touch.js"></script>
<!--在使用 Zepto.js 的时候，默认情况下，Zepto包中支持的模块只有5个，如果想要用一些扩展性的模块，就必须再引入相关模块才能使用。-->
<script src="js/index.js"></script>
```

js : 【与 jQuery 使用基本一致】

```javascript
//Zepto 的使用与 jQuery几乎完全一致,都是使用 $ 来代表全局变量
$(function (){
	/*轮播图*/
	/*
	 实现步骤
	 * 无缝轮播
	 * 点盒子对应
	 * 手势事件
	 * */
	Banner()
})
var Banner = function (){
	/*找到 banner 父容器，banner 父容器的作用在于，每次滚动的距离是由父容器的宽度来定义的【因为滚动图片的width 为100%】*/
	let $banner = $('.sn_banner')
	
	let $width = $banner.width()
	
	/*找到 ul 容器， ul 容器的作用在于，其实每次图片滚动，发生位移的并不是 li 元素，而是ul 容器，
	 * 每个 li img 的宽度为 ul 容器的 100% ，ul 容器的宽度也为 banner 父容器的100% ，这样ul 容器位移父容器的 100% 宽度，
	 * 其实也是位移 li img 元素的100%宽度【一个li元素占据整个 banner容器】，从而达到图片滚动的效果。
	 * */
	let $imgs = $banner.find('ul:first')

	/*点盒子容器*/
	let $point = $banner.find('ul:last')
	
	/*点 列表*/
	let $points = $point.find('li')
	
	/*图片索引*/
	let $index = 1;
	
	/*动画函数封装*/
	let ImgAnimation = function (){
		/*参数：动画CSS 属性，动画执行时间，动画执行速度，动画执行完毕后的回调函数*/
		$imgs.animate({'transform':'translateX('+(-$index * $width)+'px);'},200,'linear',function (){
			
			if($index >= 8){
				$index = 1
				/*当滚动到最后一张时，使用添加CSS属性的方式，让其瞬间位移到第一张，不添加动画*/
				
				$imgs.css({'transform':'translateX('+(-$index * $width)+'px);'})
			}else if($index <= 0){
				$index = 8
				/*当滚动到最后一张时，使用添加CSS属性的方式，让其瞬间位移到最后一张，不添加动画*/
				$imgs.css({'transform':'translateX('+(-$index * $width)+'px);'})
			}
			
			/*点盒子对应改变样式*/
			$points.removeClass('now').eq($index -1).addClass('now')
			/*先清除所有 now 样式，再根据 index 变量找到当前 点元素，并添加 now 样式*/
		})
	}
	
	/*定时滚动*/
	let timer = setInterval(function (){
		$index ++
		ImgAnimation()
	},1500)
	
	/*手势事件,Zepto.js 为移动端的手指事件,提供了许多种事件
	 * 例如：swipeLeft 左滑，swipeRight 右滑，touch 触屏，doubletouch 双击，longtouch 长按....
	 * */
	
	/*下一张 ，左滑*/
	$imgs.on('swipeRight',function (){
		$index --
		ImgAnimation()
	})
	
	/*上一张 ，右滑*/
	$imgs.on('swipeLeft',function (){
		$index ++
		ImgAnimation()
	})
}

```



