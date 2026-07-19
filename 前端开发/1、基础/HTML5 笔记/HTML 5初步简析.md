

## HTML 5初步简析

## 简介

Html为超文本标记语言，也叫网页语言，用于在浏览器当中，通过此语言规定的标签规则来将纯文本数据转换为超出文本范畴的数据，如加颜色，图片等等数据来让浏览器内核编译为此数据。此语言也是网页语言当中最基础的语言机制。格式类似于早期的XML，所以后面也有XHTML的出现。

HTML 5  是HTML语言的第五次重大更新，在之后，基本大多数主流浏览器都支持H5，至于IE9+以上支持，但是IE8及以下则不支持。

HTML5的更新包括改变了用户与文档的交互方式，多媒体标签的新增，本地Web存储的新特性以及二维三维的动画特效，以及canvas画布标签的增加【淘汰了Flash动画插件】的等新特性。相对于HTML 4 而言，HTML5 的语法更简洁。

## !DOCTYPE 文档模式

​	文档模式是在IE5.5 的时候提出来的，文档模式的概念指的是按照HTML页面当中含有不同的元素的让浏览器按照不同的方式解析。一般此概念都是由文档模式切换!DOCTYPE 来完成的。最初的时候，主要有 混杂模式 与 标准模式 两种文档模式概念。

文档模式 的组成 主要有：顶级元素 可用性  “注册//组织//类型 标签 定义//语言" "URL" 

```html
顶级元素 ：!DOCTYPE   这是XML结构化文件指定DTD文件的语法标签，用于声明一个DTD文件引入，作用就好比HTML 中的<link> 标签一样引入一个CSS文件。而!DOCTYPE 引入的DTD文件其实是一个接口对象，其定义了此HTML文件的语法规则与规范。

可用性  ：   PUBLIC ： 说明此文件是公共的，相对于私有文件来说，是任何人都可以访问的。

“注册//组织//类型 标签 定义//语言" ： "-//W3C//DTD HTML 4.01 Transitional//EN"   ：

指定此XHTML文件使用的DTD版本号，- / + 表示的是 后面的指定组织//W3C 是否由国际标准化ISO注册，+代表名称已注册，-代表组织名未注册。W3C 并非注册的ISO组织，所以 注册项 为 - 。

URL： 指定所用的DTD对象的IP地址位置。可以通过document.doctype.ststemid 获取。一个DTD文档包含有元素定义的规则，元素之间关系的规则，元素可使用的属性以及可使用的实体和符号规则。
```

​	文档模式的作用：浏览器通过读取HTML对外暴露的适合解析类型的文档模式来切换相应的文档模式解析并渲染此HTML文件中的代码并显示在浏览器上。也就是说文档模式的作用就是告诉浏览器该HTML文件的类型，让浏览器解析器知道该使用哪个规范来解析此HTML文件。

​	文档模式主要影响的是HTML文件中CSS与JS代码的执行与渲染效果。而文档模式针对的是含有一些特殊元素的HTML页面进行特别的解析，如某个HTML页面当中元素主要都是框架集<frameset> 那么 对于这种HTML页面最适合的解析模式就是框架集文档模式。依次类推，按照HTML文档的含有元素的特性以不同的模式来解析并执行渲染，能够最大化的保证其加载速度与渲染效果。

​	混杂模式：又称怪异模式或兼容模式，是指浏览器用自己的方式解析代码。 

​	标准模式：让浏览器的解析行为更接近标准行为，也就是按照 W3C 标准解析代码。 

 	而如果在HTML文档当中没有任何的文档模式声明(没有书写!DOCTYPE 语句)，浏览器默认开启混杂模式进行解析HTML文件。

常用的具体声明：

#### XHTML 规范化

XHTML 是指用 XML 格式应用的方式来定义的HTML。

XHTML 使用 DTD 语法来约束 HTML 的书写方式，定义 HTML 的结构与语法。

XHTML 是与 html4.01 几乎是相同的。

XHTML是更严格，纯净的 HTML 版本。

例如：

```html
<!DOCTYPE  HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
"http://www.w3.org/TR/html4/strict.dtd">
```

这其实就是 XHTML 的约束规范化。

### 【html 4 以后】标准模式声明

<html 4.01 严格型>

```
<!DOCTYPE  HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
"http://www.w3.org/TR/html4/strict.dtd">
```

<html 5>

在HTML5 中，对文档模式的声明进行了优化，直接 <!DOCTYPE HTML> 就为标准模式。

而在之后，IE又推出了所谓的准标准模式，准标准模式与标准模式的差异不大，有很多都是符合W3C 标准的。准标准模式主要分为 过渡性 与 框架集性 来进行触发。

​	准标准模式声明：

<html 4.01 框架集型>

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN"
"http://www.w3.org/TR/html4/frameset.dtd">
```

<html 4.01 过渡型>

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
```

分辨文档混杂模式与标准模式的方式:

1、

```javascript
if(document.compatMode == "CSS1Compat") {

    console.log("标准模式");

}else {

    console.log("混杂模式");

}
```

2、

```javascript
console.log(document.documentMode);
// 返回当前HTML文档使用的文档模式的版本号，也就是IE浏览器的版本号,注意：此属性为IE私有属性，只有IE浏览器兼容
```

3、如果!DOCTYPE 文档模式声明 有过渡的DTD以及对应的URL ，那么为标准模式。

如：<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">

如果有过渡的DTD 但是没有对应的URL，那么为混杂模式。

如：<!DOCTYPE  HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN">

注：除了HTML类型之外，XML类型也有几种。

### <.html> 文档标签

此标签表示一个HTML文档，在JS中表示documentElement对象。

此表示定义了一个HTML文档的开始与结束，所有HTML代码都在此处编写，此元素可告知浏览器其自身是一个 HTML 文档。 

常用属性：

| 属性名 | 取值        | 描述                                                         |
| ------ | ----------- | ------------------------------------------------------------ |
| lang   | en,fr,az... | 规定标签元素中内容的语言类型。                                                                  lang 属性在以下标签中无效：   <base>, <br>, <frame>, <frameset>, <hr>, <iframe>, <param> 以及 <script>。 |



## 头部标签集

<head> 头部标签是所有头部元素的容器，可以包含脚本，指示浏览器在何处寻找样式表，脚本等资源，其子标签可提供元信息等。如以下:


### <.title> 标签

此标签定义的是整个页面的标题，在浏览器上则表现为：

- 定义浏览器工具栏中的标题
- 提供页面被添加到收藏夹时显示的标题
- 显示在搜索引擎结果中的标题

```html
语法：<title>京东</title>
```

### <.base> 标签

<base> 标签为当前文档中的所有链接标签规定默认链接地址以及打开目标方式(target)

```html
语法：<base href="Ensemble.des.WebClient/index.html"></base>
<base target="_blank"></base>
```

### <.link> 元素

<link> 标签的真实定义是外部引入一个文档，并通过rel 属性声明此文档与当前HTML文档之间的关系。例如：

< link rel = "stylesheet" href="..."/> 声明引入文档与当前HTML文档的关系为，引入文档为当前HTML文档的样式集文件

< link rel = "next" href="..."/> 声明引入文档与当前HTML文档的关系为，引入文档为当前HTML文档的下一个文本文件显示在HTML文档中。

```html
语法:<link rel="stylesheet" type="text/css" href="plugin.css" />
```

##### @import 和 link 的区别

- link 是HTML支持的标签，通常用来引入外部样式表，当然也可以引入其他的文件，例如，网站的 icon 图标等。


- @import 是CSS 5.0及以上本身支持的一种语法，用来引入其他的样式表加载进当前 @import 的样式表文件当中。

- link 在页面渲染时，会随着HTMl 标签的顺序加载，而  @import 只有在加载了当前含有 @import 的CSS样式表加载后才加载。

- link 的优先级高于 @import
- @import 只有 IE5 以上才能识别，而 link 是HTML标签，无兼容问题。

### 元数据标签<.meta>【重点】

​	<meta>标签代表 元数据标签。表示的是此标签专门用于描述当前网页上的一些重要信息给外部访问。在当前页面与后端进行网页交互的时候，都会有相应的请求头与响应头，<meta>标签负责的就是当前HTML标签的头信息描述，此标签可以通过定义一些属性来设定当前网页与外部交互时所需的规范。例如：Content-Type=text/html;charset=UTF-8 表示的就是服务端解析当前页面数据所需的编码为UTF-8。除此之外，在网页与后台服务端之间进行数据交互，例如：后台传送一个页面给客户端时，这时候后台服务端要知道服务端下存储的网页是否符合客户端的请求所需，是不是客户端想要的那个网页，服务端就要读取网页中的信息描述，服务端就是通过<meta>标签所提供的信息来了解到当前页面的主要包含信息。

​	<meta> 标签所定义的信息内容不会显示在页面上，但是机器可以识别。此标签常用于定义页面的说明，关键字，最后修改日期和其他的元数据。这些数据将服务于浏览器(如何布局和重载页面)，搜索引擎和其他网络服务。<meta> 标签始终位于<head> 头标签中，以便浏览器引擎读取。

<meta> 标签主要有 name 和 http-equiv ,charset ，scheme几种属性：

注意：

全局属性name 在<meta> 元素中有着特殊的含义，另外，在同一个<meta> 标签中，`name`, `http-equiv` 或者 `charset` 三者中任何一个属性存在时，`itemprop` 属性不能被使用。 

#### charset 属性

此属性直接声明该文档所使用的字符编码，**但是此声明可以被任何一个元素的 lang 属性【定义该元素中的内容的字符集】覆盖。**

语法：

```html
<meta charset="UTF-8">
```

建议 ：

尽量使用UTF-8。

不应该使用不兼容ASCII编码的编码集，以避免不必要的风险，如果浏览器不支持此不规范的编码集，会导致HTML页面渲染出错。比如`JIS_C6226-1983`, `JIS_X0212-1990`, `HZ-GB-2312`, `JOHAB`,ISO-2022 系列,EBCDIC系列 等文字。

注意：

- 开发者必须禁用`CESU-8`, `UTF-7`, `BOCU-1` 或 `SCSU` 这些字符集，因为这些字符集已经被证实存在跨站脚本攻击（XSS）的风险。
- 开发者应尽量避免使用 `UTF-32`字符集对网页进行编码，因为不是所有的HTML5编码算法能够将其与 `UTF-16` 编码区分开来。

#### name 属性

作用：主要用于描述网页，比如网页的关键词，叙述等。与之对应的属性值为content，content属性中的内容是对name属性中填入的内容类型的具体描述，便于搜索引擎抓取。

语法：

```html
<meta name="参数"  content="具体的描述..">
```

##### 常用参数：

name 属性中可以填入很多 自定义/系统参数值，其中网页开发中最常用的参数如下：

##### keywords 【网页的关键字】

作用：用于告诉搜索引擎，当前页面的关键字，搜索引擎可通过抓取此参数中content的内容将整个页面给用户展示。

举例：

```html
<meta name="keywords" content="Linux ，文科生，前端...">
```

##### description【网站内容描述】

作用：用于告诉搜索引擎，当前网页的主要内容。

举例：

```html
<meta name="description" content="文科生， 热爱前端与编程。" >
```

##### viewport【移动端视口】

​	此参数主要用于视口技术。

​	视口技术是HTML5,CSS3新增的一个新特性技术，此技术主要是用于解决当PC端的网页显示内容与手机端的显示内容等不同设备之间的渲染效果，如果网页源码没有使用视口来进行规范，那么当手机端使用此PC端的网页显示的时候，分辨率就会按照PC端的规范来解析，此时手机端的网页渲染效果就会很差，这时候就需要使用视口来解决此问题，当使用了视口技术来规范的网页源代码其就会在设备进行解析显示的时候根据用户使用的设备自动按照其设备的分辨率来进行解析相应的网页显示。

视口代码：

```css
<meta name="viewport" content = "width=device-width,initial-scale = 1.0,
user-scalable = no" > 
```

此行代码为固定，不需要更改。释义：

| 值              | 可能值                               | 描述                                                         |
| --------------- | ------------------------------------ | ------------------------------------------------------------ |
| `width`         | 一个正整数或者字符串 `device-width`  | 以pixels（像素）为单位， 定义viewport（视口）的宽度。        |
| `height`        | 一个正整数或者字符串 `device-height` | 以pixels（像素）为单位， 定义viewport（视口）的高度。        |
| `initial-scale` | `一个0.0` 到`10.0之间的正数`         | 定义设备宽度（纵向模式下的设备宽度或横向模式下的设备高度）与视口大小之间的缩放比率。 |
| `maximum-scale` | `一个0.0` 到`10.0之间的正数`         | 定义缩放的最大值；它必须大于或等于`minimum-scale`的值，不然会导致不确定的行为发生。 |
| `minimum-scale` | 一个`0.0` 到`10.0`之间的正数         | 定义缩放的最小值；它必须小于或等于`maximum-scale`的值，不然会导致不确定的行为发生。 |
| `user-scalable` | 一个布尔值（`yes`或者`no`）          | 如果设置为` no`，用户将不能放大或缩小网页。默认值为` yes`。  |

width=device-width ------  要求设备的浏览器自动按照设备的宽度进行渲染

initial-scale  = 1.0 -------网页效果渲染初始比例1.0  网页放置在设备上后，表示不放大不缩小，以页面100%的比例进行渲染。

user-scalable = no ----- 表示禁用用户放大、缩小页面【如使用手指进行缩放页面】

用了以上这条代码的网页，基本上代表当前网页为响应式布局，可根据用户终端设备的分辨率而改变网页的分辨率渲染效果。

拓展：

meta 标签新增 minimal-ui 属性，让网页在加载时便可隐藏顶部的地址栏与底部的导航栏【IOS】 

##### robots 【定义搜索引擎爬虫的索引方式】

作用：用来告诉爬虫哪些页面需要索引，哪些页面不需要索引。可设定多个参数值。

语法：

```html
<meta name="robots" content="index, follow">
```

content的参数主要为all,none,index,noindex,follow,nofollow默认为all。

具体参数描述如下：

| 参数名       | 描述                                                         |
| ------------ | ------------------------------------------------------------ |
| none         | 搜索引擎将忽略此网页，等价于noindex,nofollow.                |
| noindex      | 搜索引擎将不索引此网页                                       |
| nofollow     | 搜索引擎不继续通过此网页的链接索引搜索其他的网页             |
| all          | 搜索引擎将索引此网页与继续通过此网页的链接索引搜索其他的网页。等价于index，follow |
| index        | 搜索引擎将索引此网页                                         |
| follow       | 搜索引擎将继续通过此网页的链接索引其他的网页                 |
| noarchive    | 阻止搜索引擎缓存页面内容                                     |
| nosnippet    | 阻止在搜索引擎结果页面中显示页面的任何描述                   |
| noimageindex | 阻止此页面显示为索引图像的引用页面                           |
| noydir       | 阻止使用Yahoo Directory描述（如果有）作为搜索引擎结果页面中页面的描述 |
| nocache      | 同义词 `noarchive`作用相等                                   |

##### author【作者】

作用：	用于标注当前网页的作者信息。

举例：

```html
<meta name="author" content="Linux,5685165@qq.com">
```

##### generator【网页制作软件】

作用：用于标注当前网页是使用什么工具制作的。

举例：

```html
<meta name="generator" content="Sublime Text3" >
```

##### copyright【版权】

作用：用于标注当前网页的版权信息。

举例：

```html
<meta name="copyright" content="Linux"> 表示该网站为Linux个人版权所有
```

##### revisit-affer 【搜索引擎爬虫重访时间】

作用：如果页面不是经常更新，为了减轻爬虫对服务端带来的压力，可以设置一个爬虫的重访时间。如果重访时间过短，爬虫将按他们定义的默认时间来定义。

举例：

```html
<meta name="revisit-after" content="7 days" >
```

##### renderer【双核浏览器渲染方式】

作用：renderer 是为了双核浏览器准备的，用于指定双核浏览器默认以何种方式渲染页面。例如360浏览器。

举例：

```html
<meta name="renderer" content="webkit"> 默认以webkit内核进行渲染
<meta name="renderer" content="ie-comp"> 默认以IE兼容模式进行渲染
<meta name="renderer" content="ie-stand"> 默认以IE标准模式进行渲染
```

##### application-name Web应用名称

作用：定义正运行在该网页上的Web应用名称，也就是该网站的名称，如：优酷网； 

注意：简单的网页不需要定义此属性。

浏览器会根据此属性来区分该网页上的一些应用。与<title> 元素不同的是，<title> 元素更多的是定义当前HTML的文档信息或状态，而application-name 更多的是定义Web应用程序的名称。

举例：

```html
<meta name="application-name" content="优酷网">
```



#### http-equiv 属性

这个属性的主要作用是用来定义HTTP 参数，用于设定客户端与服务端之间数据传输时所互相遵循的HTTP协议规范，也就是当前网页的HTTP头信息。

语法格式：

```html
<meta http-equiv="参数" content="具体的描述">
```

##### 常用参数：

##### Content-Type【编码集】

作用：用于设定当前网页使用的字符编码集，便于浏览器解析与渲染页面。

```html
<meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
//旧的HTML，不推荐

<meta charset="utf-8"> //HTML5设定网页字符集的方式，推荐使用UTF-8
```

##### X-UA-Compatible

作用：用于指定浏览器该以何种浏览器版本来渲染页面。【一般设置为最新模式】

举例：

```html
<meta http-equiv="X-UA=Compatible" content="IE=edge,chrome=1">
指定IE和Chrome 都使用最新模式来渲染页面
```

**注意：一般先使用X-UA-Compatible声明，再使用 viewport 声明。表示的是优先告诉浏览器用最新的引擎来解析HTML文件，并且告诉浏览器这是个移动端页面。**

##### cache-control 【缓存机制】

作用：指定浏览器如何缓存某个响应以及缓存多长时间。

举例：

```html
<meta http-equiv="cache-control" content="no-cache">
```

此参数有多个参数值可选：

| 参数值   | 描述                                                         |
| -------- | ------------------------------------------------------------ |
| no-cache | 先发送请求，与服务端确定该资源是否被更改，如果未被更改，则使用缓存 |
| no-store | 不允许响应体缓存，每次都要上服务端去请求，下载完整的响应体。【安全措施】 |
| public   | 缓存所有响应体，但并非必须，因为max-age也可以实现相同效果    |
| private  | 只为单个用户缓存，因此不允许在任何中继进行缓存。             |
| maxage   | 表示当前请求开始，该响应在多久内能被缓存和重用，而不去服务端重新请求。                            例如：maxage=60表示响应可以再缓存和重用60秒 |

用法2：

说明：用于禁止当前页面在移动端浏览时，被百度自动转码。虽然百度的本意是好的，但是转码效果很多时候却不尽人意。所以可以在head中加入例子中的那句话，就可以避免百度自动转码了。

举例：

```html
<meta http-equiv="Cache-Control" content="no-siteapp" />
```

##### expires 【网页到期时间】

作用：用于设定网页的到期时间，过期后网页必须重新到服务端重新获取。

举例：

```html
<meta http-equiv="expires"	content="Sunday 26 October 2016 01:00 GMT" >
表示在这个时间点，该网页在用户再次访问时就需要重新去服务端获取
```

##### refersh【重定向】

作用：指定网页在指定，自动刷新页面并跳转到URL指定的网址。

重定向举例：

```html
<meta http-equiv="refersh" content="2;URL=http://www.baidu.com" >
表示2秒后跳转至百度页面
```

刷新页面举例：

```html
<meta http-equiv="refresh" content="5" />
```



##### Set-Cookie 【Cookie设定】

作用：如果网页过期，那么这个网页在本地缓存的cookies也会被自动删除。content指定要自动删除的cookies。

语法：

```html
<meta http-equiv="Set-Cookie" content="name,data" >
```

举例：

```html
<meta http-equiv="Set-Cookie" content="User=Lxxyx; path=/; expires=Sunday, 10-Jan-16 10:00:00 GMT">
表示当网页过期时，以上格式匹配的cookies数据将被自动删除。
```

##### Content-Language 【内容语言】

作用：告知浏览器当前页面所使用的语言。

语法：	

```html
<meta http-equiv="Content-language" content="zh-cn"> 中文
```



#### Scheme 属性【不推荐】

此属性专门用于指定浏览器在解析<meta> 标签设定的content值时所要使用的格式。此属性一般与content属性一起使用。但是此属性支持度不高。

### <.style>标签

此标签的作用是定义一个内联样式表，在当前HTMl文档中直接引用此样式表为标签元素添加CSS属性。

```html
语法:
<style>
    *{padding:0;margin:0;}
</style> 
```

## 统一属性

大多数HTML标签中都可以拥有属性来扩张功能或者美化自身，而这些属性分类不外乎以下四种：

| 属性  | 值                 | 描述                                     | 举例              |
| ----- | ------------------ | ---------------------------------------- | ----------------- |
| class | *classname*        | 规定元素的类名（classname）              | class="pligin"    |
| id    | *id*               | 规定元素的唯一 id                        | id="main"         |
| style | *style_definition* | 规定元素的行内样式（inline style）       | style="border:1;" |
| title | *text*             | 规定元素的额外信息（可在工具提示中显示） | title="Hello"     |

## 方向标签集 【H5】

在 HTML 中除了某些 Unicode 字符之外，还提供了**特定的标签和属性来控制 DOM 元素双向方向的文字显示**。这是为了避免 Unicode  字符串因不可见而导致的维护问题。

### dir 属性

`dir` 属性可以控制元素的左右显示渲染。它们就像其他的属性一样，可以被用在块级元素或内联元素中，并控制该区域的方向属性。

- **`dir=rtl` （right to left）： 控制元素从右到左显示**
- **`dir=ltr` （left to right）： 控制元素从左到右显示**
- **`dir=auto`：`auto` 值会根据元素内的第一个字符而设定排序，若第一个字符是从右到左的排列，则 `dir=rtl`，否则为 `ltr`**

示例：

> 正常大写英文字母
>
> ```html
> <p>APPLE</p>
> ```
>
> - 覆盖方向属性后的字符
>
> ```html
> <p><bdo dir="rtl">APPLE</bdo></p>
> <!-- ELPPA -->
> ```

### \<bdi> 双向标签

`<bdi>` 标签是HTML  5 新出的一个标签，**适用于当一段文字中某个文本不知道具体方向排列时用于告诉浏览器具体方向。**

- 中英文很少用，因为它们的书写方式都是有规律的从左往右。但类似于阿拉伯和希伯来语言，则会很适用。

- `<bdi>` 标签会告诉浏览器隔离文本的跨度，且可能与周围文本的方向相反。

```html
<bdi dir="ltr">The apple is called تفاحة in Arabic.</bdi>
```



## 网站布局标签集【H5】

​	在以前的网站开发当中，由于div容器的对于浏览器内核的兼容性很好，并且是块级元素能够存储很多内容，所以以往基本上都是使用div来进行网页的结构化布局。但是，当网页当中所有的内容都使用同一种容器div来存储布局，外部展示的全都是div的时候，这样并不能直观的感受到某个部分布局标签中的主体功能是什么，只能通过直接查看内容来解决。所以，为了让开发人员更加清晰的开发出网页结构以及让用户更加明确的知道某个部分是干什么的，HTML 5 将网页结构划分为头部，导航，主体以及底部等部分，分别为其定义了专门的标签header，nav，main，footer等..。开发人员在开发网页结构的时候，按照某部分使用某个专门标签装载在其中编写内容即可，不需要全部使用 div ，代码更加简洁，网页结构更加清晰。

以下是HTML5 新增的语义标签：

**语义化标签指的是一看标签名就知道作用的标签。**

注意：以下标签都属于**块级元素**，所以还是会产生**流式布局**的情况。

| 标签名  | 描述                                            |
| ------- | ----------------------------------------------- |
| nav     | 定义导航链接的容器【导航部分】                  |
| main    | 定义文档中主体内容的容器【主体】                |
| footer  | 定义文档或节的页脚【底部】                      |
| aside   | 定义内容之外的内容（比如侧栏）【左边/右边侧栏】 |
| article | 定义独立、完整的页面容器。【文章】              |
| section | 定义文档中的节【分块处理】                      |
| header  | 定义文档或节的页眉【头部】                      |
| details | 定义额外的细节                                  |
| summary | 定义 details 元素的标题                         |

##### article 元素

article 字面意思为 “文章”，它可以在网页中表示为一个独立的，有完整内容的容器，能更好的支持语义化代码书写规范，同时 article 能支持插件的插入。

代码示例：

```html
<body>
    <header>网页标题部分</header>
    <main>
        <!-- 主体内容部分 -->
        <article>
            <!-- 独立容器，文章容器部分 -->
        </article>
    </main>
    <footer>
        底部
    </footer>
</body>
```



##### section 元素

section 字面意思为 “部分”，表示将网页内容进行**分块**，或者文章分段处理。

注意点：

- 不要将 section 元素作为设置样式的页面容器，它更多的是使页面语义化。【这是由 div 元素来做的。】

- section  是用来分块使用的，通常不推荐没有标题内容的部分来使用 section 定义。
- section  内最好不要嵌套独立、完整的 article 元素。
  - 因为 article 表示为 整个文章，而 section 则表示为将文章进行分块。

代码示例：

```html
<body>
    <header>网页标题部分</header>
    <main>
        <!-- 主体内容部分 -->
        <article>
            <!-- 独立容器，文章容器部分 -->
            <!-- 这是一个文章 -->
            <h1>文章标题</h1>
            <p>文章主体内容</p>
            <!-- 这是文章中的一部分 -->
            <section>
                <h1>部分内容标题1</h1>
                <p>部分内容1</p>
            </section>
            <section>
                <h1>部分内容标题1</h1>
                <p>部分内容1</p>
            </section>
        </article>
    </main>
    <footer>
        底部
    </footer>
</body>
```

##### nav 元素

nav 元素是一个可以作为页面导航的链接组，其中的导航元素链接到其他页面或页面的其他部分。并不是所有连接组都要被放进 nav 元素中，只需要将主要的、基本的链接组放进 nav 元素中即可。

应用场景：

- 传统导航条【顶部】
- 侧边栏导航
- 页内导航
- 翻页操作

简而言之，一切需要导航操作的都可以使用 nav 元素。

注意点：

- 不要使用 menu 【菜单】 元素来代替 nav 元素。

代码示例：

```html
<body>
    <!-- 顶部导航 -->
    <nav>
        <ul>
            <li>
                <a href="#">首页</a>
            </li>
            <li>
                <a href="#">开发文档</a>
            </li>
        </ul>
    </nav>

    <main>
        <article>
            <header>
                <h1>文章标题1</h1>
                <small>副标题</small>
                <!-- 页内导航 -->
                <nav>
                    <ul>
                        <li>
                            <a href="#">HTML 5 的历史</a>
                        </li>
                        <li>
                            <a href="#">CSS3 的历史</a>
                        </li>
                    </ul>
                </nav>
            </header>
            <section>
                <!-- 文章块 -->
                <h1>HTML5 历史</h1>
                <p>...</p>
            </section>
            <section>
                <!-- 文章块 -->
                <h1>CSS3 历史</h1>
                <p>...</p>
            </section>
        </article>
    </main>

    <!-- 页面底部部分 -->
    <footer>
        <p>
            <small>版权声明：@Copyright ...</small>
        </p>
    </footer>
</body>
```

##### header 元素

header 元素是一种具有引导和导航作用的结构元素，通常用来放置整个页面或页面内的一个内容区块的**标题**部分，但是也可以放置其他内容，例如数据表格，搜索表单，logo图片等。

注意点：

- header 元素可以出现多次。

代码示例：

```html
<header>
 	<nav>
    	<ul>
            <li>xxx</li>
        </ul>
    </nav>
</header>

<main>
	<article>
    	<header>
        	<h1>
                文章标题。
            </h1>
        </header>
        <section>
            文章内容
        </section>
    </article>
</main>
```

##### footer 元素

footer 元素可以作为其上层父级内容区块或者一个根区域的脚注。footer 常包含其相关区域的脚注信息，如作者，相关阅读，版权信息等。

代码示例：

```html
<header>
 	<nav>
    	<ul>
            <li>xxx</li>
        </ul>
    </nav>
</header>

<main>
	<article>
    	<header>
        	<h1>
                文章标题。
            </h1>
        </header>
        <section>
            文章内容
        </section>
    </article>
</main>

<footer>
	脚注内容...
</footer>
```

##### hgroup 元素

hgroup 元素是将标题及其子标题进行分组的元素。hgroup 通常将 h1~ h6 的标题元素进行分组，譬如一个内容区块的标题及其子标题算一组。

注意点：

- 当只有一个 h1 ~ h6 标题元素时，可以不使用 hgroup 元素，反之，则需要对多个 h1 ~ h6 元素进行分组。

代码示例：

```html
<header>
	<hroup>
    	<h1>
            主标题
        </h1>
        <h2>
            子标题
            <small>
            	<time datetime='2017-02-09'>2017-02-09</time>
            </small>
        </h2>
    </hroup>
</header>
```

##### address 元素	

address 元素用来在文档中呈现联系信息，包括文档作者或文档维护者的名字、他们的网站链接、电子邮箱、真实地址、电话号码等。address 应该不只用来呈现电子邮箱或真实地址，还用来展示跟文档相关的联系人的所有联系信息。

```html
<footer>
    <div>
        <address>
            <a href="">联系人：151599496</a>
            <a href="">公司地址</a>
        </address>
    </div>
</footer>
```



#### time 元素与微格式

##### 微格式（ microformat ）

作用：**指的是在网页中，为现有的 HTML 元素添加元数据和其他属性说明，以增强标签语义化。**

说明：微格式是HTML5之前出现的，由于HTML 中缺少相应的语义化标签，很难突出人、地点或日期等类型的信息。为了解决这个问题，有一组开发人员决定开发一套标准的命名约定和标记模式来表示这些数据。这些命名约定基于 vCard（电子名片）和iCalendar（日历数据交换）等现有的数据格式，现在称为微格式（microformat)。 

###### rel 

rel 属性是微格式方法用来增强标签语义化常用的属性之一。

作用：用来为元素添加附属信息，说明HTML 元素的作用、结构、目标等信息，以便于增强标签的语义化。

例如：

```html
<a href="http://www.5icool.org" rel="homepage" >Web Design Blog</a>
```

上面的链接标记 a 包括 rel = 'homepage' 属性，表示这个 a 链接的目标页面是 首页。通过为已有的链接元素添加语义化属性，以此为这个元素添加了具体的结构和意义。



##### time 元素

由于HTML 与 微格式 混合使用，机器码在编码过程中发生了歧义，主要是微格式的属性表达信息与实际HTML标签不符。

于是，HTML 5 便出现了 time 这种无歧义的标签，力求无论是在标签实体还是微格式的属性表达信息方面都将语义化最大化。

**实际作用： time 元素主要是用来表示一组强调语义的时间串**。例如：文章的发布时间。

说明：time 元素可以表示为 24小时之内的某个时刻或者日期，允许存在时间差。

###### datetime 属性

datetime 属性：**是用来在机器码编码的时候给机器阅读、理解的。**就像微格式中 rel 的表达信息也是用来给机器阅读与理解这个标签到底是用来干嘛的。

datetime 属性中的内容可以是网页实际呈现的内容，也可以是可能出现时间差的内容。

示例：

```html
<time datetime="2017-02-19">2017-02-19</time>
<!-- T: 表示一个空格符 -->
<time datetime="2017-02-19T20:00">2017-02-19</time>
<!-- Z: 表示使用 UTC 时间格式 -->
<time datetime="2017-02-19T20:00Z">2017-02-19</time>
<!-- + 09:00 : 表示服务器与当地使用用户的时差是多少 -->
<time datetime="2017-02-19T20:00+09:00">2017-02-19</time>
```

###### pubdate 属性

pubdate 属性：**用来特别强调的时间内容。**取值：true、false、pubdate 或直接不给值。

如果一个网页中出现了多个 time 标签，但是有一个 time 标签是最重要的，则可以使用 pubdate 属性来标记。

代码示例：

比如：在文章区域中，文章的发布时间与其他时间相比，文章的发布时间显然更为重要。

```html
<article>
    <header>
        <h1>文章标题</h1>
        <p>
            发布时间：
            <time datetime="2017-01-03" pubdate>2017-01-03</time>
        </p>
        <p>
            其他时间：
            <time datetime="2017-01-01">2017-01-01</time>
        </p>
    </header>
</article>
```



H5网页布局新方式：

CSS 

```css
		<title>H5的网页布局</title>
		<style>
			*{padding: 0;margin: 0;}
			header {
				width: 100%;
				height: 65px;
				background-color: red;
			}
			nav {
				width: 100%;
				height: 45px;
				background-color: green;
			}
			main {
				width: 100%;
				height: 550px;
				background-color: #CCCCCC;
			}
			main > article {
				width: 85%;
				height: 100%;
				background-color: cornsilk;
				float: left;
			}
			main > aside {
				width:  15%;
				height: 100%;
				background-color: deepskyblue;
				float: right;
			}
			footer {
				width: 100%;
				height: 60px;
				background-color: pink;
			}
		</style>
	</head>
```

HTML 

```html
	<body>
		<header>标题</header>
		<nav>导航栏</nav>
		<main>
			<article>左边内容</article>
			<aside>右边侧栏</aside>
		</main>
		<footer>底部</footer>
	</body>
```



效果：

![](h5-media\QQ截图20190312192559.png)

以上为使用HTML5 新增的语义标签来完成网页的布局，本质上的功能，结构一致，但是HTML代码的可读性，直观性更加强大。

#### 兼容性问题：

虽然HTML5 新增的语义标签为网页结构的布局带来了进一步的改变，但是对于浏览器还是会存在一些兼容性问题。例如：IE8及以下：

IE9 兼容性问题： 会将HTML 5 新增的语义标签解析为行级元素，宽高失效【只基于文字的宽高】，所以要在每个语义标签上加入 display：block; 语句将其转换为块级元素。

IE8及以下  兼容器问题：完全不支持HTML5 ，IE8及以下的浏览器内核不认识这些新增的标签，所以这些语义标签以及其CSS样式全部无效。

解决方案：

解决IE8及以下针对于HTML5的兼容性问题的方式有两种：

手动创建对应的语义标签【既然IE8不认识就自己手动创建DOM标签节点，只不过手动创建DOM节点其默认为行级元素。】

```javascript
document.createElement("header")
document.createElement("nav")
document.createElement("main")
document.createElement("article")
document.createElement("aside")
document.createElement("footer")
```



方式二【推荐】：

引入第三方JS兼容性插件，html5shiv.min.js，此第三方插件针对的就是对于主流浏览器不支持HTML5所处理的插件。而考虑到IE9是支持HTML5 的，所以要对其进行判断，根据IE的版本，在页面上是否引入JS 插件。

```html
<!--[if lt IE 9]>
    <script type="text/javascript" src=".../Plugin/html5shiv.js"></script>
<![endif]-->
```



## 文本内容标签集

##### 标题/段落/换行/水平线

```html
<h1>~<h6> 字体从小到大
```

```html
<p>HELLO</p> 
```

```html
<br />
```

```html
<hr/>
```

#### 注释

```html
HTML的注释使用<!--注释内容-->来完成
```

##### 条件注释

```html
<!--[if IE 8]>
    .... some HTML here ....
<![endif]-->
```

有可能在HTML发生以上类似注释，此注释只有IE特有，只有当IE浏览器运行的时候才会执行此注释。

### 文本格式化标签

| 标签     | 描述                                  |
| -------- | ------------------------------------- |
| <b>      | 定义粗体文本。                        |
| <big>    | 定义大号字。                          |
| <em>     | 定义着重文字。                        |
| <i>      | 定义斜体字。                          |
| <small>  | 定义小号字。                          |
| <strong> | 定义加重语气。                        |
| <sub>    | 定义下标字。                          |
| <sup>    | 定义上标字。                          |
| <ins>    | 定义插入字。                          |
| <del>    | 定义删除字。                          |
| <s>      | *不赞成使用。*使用 <del> 代替。       |
| <strike> | *不赞成使用。*使用 <del> 代替。       |
| <u>      | *不赞成使用。*使用样式（style）代替。 |

### “计算机输出”标签

| 标签        | 描述                            |
| ----------- | ------------------------------- |
| <code>      | 定义计算机代码。                |
| <kbd>       | 定义键盘码。                    |
| <samp>      | 定义计算机代码样本。            |
| <tt>        | 定义打字机代码。                |
| <var>       | 定义变量。                      |
| <pre>       | 定义预格式文本。                |
| <listing>   | *不赞成使用。*使用 <pre> 代替。 |
| <plaintext> | *不赞成使用。*使用 <pre> 代替。 |
| <xmp>       | *不赞成使用。*使用 <pre> 代替。 |

### 引用和术语定义

| 标签         | 描述                                                         |
| ------------ | ------------------------------------------------------------ |
| <abbr>       | 定义缩写。<!--定义一个有提示框内容显示的组件，当用户鼠标移动到此处时显示title定义的内容。此标签可以用于很多标签-->例如：<abbr title="hahah"><input type="button"/></abbr> |
| <acronym>    | 定义首字母缩写。                                             |
| <address>    | 定义地址。                                                   |
| <bdo>        | 定义文字方向。                                               |
| <blockquote> | 定义长的引用。                                               |
| <q>          | 定义短的引用语。                                             |
| <cite>       | 定义引用、引证。                                             |
| <dfn>        | 定义一个定义项目。                                           |

### 对话框<.dialog>  标签

**< dialog > 标签是HTML5的新特性标签，此标签的作用是在页面当中显示一个<span style="color:red">静态的对话框</span>**

属性：open=“open”。dialog标签只有一个 open 属性，此属性的作用是将dialog标签显示在页面上与用户活动。如果不设置此属性 ，dialog对话框标签则将隐藏。如：

```html
<dialog open="open">这是一个静态的对话框</dialog>
```

但是需要注意的是< dialog > 标签只有Chrome与 Safari浏览器支持此元素标签。

## 超链接

```html
<a href="目标链接地址">百度一下</a>
```

使用<a > 标签表示创建一个网页的链接处，点击此链接可跳转到指定网页处

##### name属性【锚】

超链接属性可以设置name 属性在当前页面当中定义一个跳转处，也叫锚链接，锚链接中的内容可以是任何内容，当用户点击跳转处时会自动跳转到当前页面上指定锚标签的位置上。

```html
<a name = "tip">锚链接处

<a href = "#tip">点击此处会滚动到 `name=tip` 的 a 标签所在处
```

##### target属性

target属性表示以什么方式打开用户点击<a> 标签跳转的页面。

| 值          | 描述                                 |
| ----------- | ------------------------------------ |
| _blank      | 在新窗口中打开被链接文档。           |
| _self       | 默认。在相同的框架中打开被链接文档。 |
| _parent     | 在父框架集中打开被链接文档。         |
| _top        | 在整个窗口中打开被链接文档。         |
| *framename* | 在指定的框架中打开被链接文档。       |

#### download 属性【H5】

在之前的 a 标签的 href 属性如果 指定某个文件路径而不是 HTML 页面的话，代表访问服务器上个某个资源，为实现用户能下载此服务器上指定路径的文件资源，HTML5 为此增设了 download 属性。

作用：下载该域名下指定 Url 路径的文件。参数是 文件下载到用户本地时的默认文件名称。

 代码示例：

```html
<a href="Test/info.json" download='人员信息.json'></a>
```

使用起来很简单，直接根据 href 属性指定访问的服务器资源后，使用 download 属性为其设定默认名称即可。

> 注意：如果 a  标签没有设定 download 属性，那么代表直接在网页上访问文件，不会下载。

## 图像标签

图像标签可在页面上显示图片。

- src 属性来指定引用的图片的位置。

- alt属性 表示为图片的预备文本内容，当图片显示错误的时候由预备文本内容显示并提示用户。
- loading 属性：
- 指定浏览器是应立即加载图像还是延迟加载图像。
  - eager 立即加载 
  - lazy 延迟加载

| 标签   | 描述                         |
| ------ | ---------------------------- |
| <img>  | 定义图像。                   |
| <map>  | 定义图像地图。               |
| <area> | 定义图像地图中的可点击区域。 |

## 表格标签

| 表格       | 描述                   |
| ---------- | ---------------------- |
| <table>    | 定义表格               |
| <caption>  | 定义表格标题。         |
| <th>       | 定义表格的表头。       |
| <tr>       | 定义表格的行。         |
| <td>       | 定义表格单元。         |
| <thead>    | 定义表格的页眉。       |
| <tbody>    | 定义表格的主体。       |
| <tfoot>    | 定义表格的页脚。       |
| <col>      | 定义用于表格列的属性。 |
| <colgroup> | 定义表格列的组。       |

属性

| 属性名               | 描述                                          |
| -------------------- | --------------------------------------------- |
| cellspacing="10"     | 规定表格中单元<td>的内容之间的间距            |
| cellpadding="2"      | 规定表格中单元<td>的内容与边框之间的距离      |
| border=“1”           | 规定表格每个<td>单元的边框大小                |
| colspan="2"          | 规定表格中<td>单元可以跨多少行，默认1行       |
| rowspan="2">         | 规定表格中<td>单元可以跨多少列，默认1列       |
| align=“left  right ” | 规定表格中单元格中的内容的排列位置，靠左/靠右 |

## 列表标签

#### 无序列表

```html
语法: <ul><li></li></ul>
```

无序列表是一个项目的列表，此列项目使用粗体圆点（典型的小黑圆圈）进行标记。 

常用属性：

| 属性名 | 取值                         | 描述                             |
| ------ | ---------------------------- | -------------------------------- |
| type   | disc \|\| circle \|\| square | 实心圆 \|\| 空心圆 \|\| 实心方块 |

#### 有序列表

```html
语法: <ol><li></li></ol>
```

同样，有序列表也是一列项目，列表项目使用数字进行标记。

常用属性：

| 属性名 | 取值                      | 描述                       |
| ------ | ------------------------- | -------------------------- |
| type   | A、a、I、i、1、自定义顺序 | 根据给定的值表示序号       |
| start  | number                    | 根据给定值，表示序号的开头 |

#### 自定义列表

自定义列表不仅仅是一列项目，而是项目及其注释的组合。

自定义列表以 <dl> 标签开始。每个自定义列表项以 <dt> 开始。每个自定义列表项的定义以 <dd> 开始。

例如:

```html
<dl>
	<dt>Coffee</dt>
		<dd>Black hot drink</dd>
	<dt>Milk</dt>
		<dd>White cold drink</dd>
</dl>
```

![](C:\Users\win\AppData\Roaming\Typora\typora-user-images\image-20251204211312691.png)

## HTML字符实体

以下字符代表着，使用特定字符在网页上表示最终结果

| 显示结果 | 描述              | 实体名称          | 实体编号 |
| -------- | ----------------- | ----------------- | -------- |
|          | 空格              | &nbsp;            | &#160;   |
| <        | 小于号            | &lt;              | &#60;    |
| >        | 大于号            | &gt;              | &#62;    |
| &        | 和号              | &amp;             | &#38;    |
| "        | 引号              | &quot;            | &#34;    |
| '        | 撇号              | &apos; (IE不支持) | &#39;    |
| ￠       | 分（cent）        | &cent;            | &#162;   |
| £        | 镑（pound）       | &pound;           | &#163;   |
| ¥        | 元（yen）         | &yen;             | &#165;   |
| €        | 欧元（euro）      | &euro;            | &#8364;  |
| §        | 小节              | &sect;            | &#167;   |
| ©        | 版权（copyright） | &copy;            | &#169;   |
| ®        | 注册商标          | &reg;             | &#174;   |
| ™        | 商标              | &trade;           | &#8482;  |
| ×        | 乘号              | &times;           | &#215;   |
| ÷        | 除号              | &divide;          | &#247;   |

## URL编码字符表

由于某些特殊字符，使用输入法输入比较麻烦，可以使用以下编码来实现，特殊字符的显示：

| 字符 | URL 编码 |
| ---- | -------- |
| €    | %80      |
| £    | %A3      |
| ©    | %A9      |
| ®    | %AE      |
| À    | %C0      |
| Á    | %C1      |
| Â    | %C2      |
| Ã    | %C3      |
| Ä    | %C4      |
| Å    | %C5      |

## 表单标签集

#### <.form><./form> 

​	此标签的作用一般用于将表单范围当中的数据传输到指定目的地当中，通过action属性设置目的地。如果没有设置，则提交到当前页面所在的地址当中。

属性表

| 属性名             | 描述                                                         |
| ------------------ | ------------------------------------------------------------ |
| action="url目的地" | 设置在此<form>表单中的所有数据提交到的目的地，一般为服务端后台处理数据 |
| method="get/post"  | 设定此表单数据的提交方式，默认为get，因为在表单数据提交到指定的目的地的时候，会携带所有表单中的数据显示在地址栏当中，所以get方式安全性不高，并且get方式会有提交数据大小的限制。而通过post方式则可以将其提交的数据隐藏，不对外公布，安全性较高，且不限制提交数据的大小。 |

##### 上传文件

如果想要使用表单 <form> 来上传一个文件，需要添加一个特殊属性 `enctype` 。

- `enctype` ： 代表当前 <form>  表单提交的数据的编码类型，通过此属性规定该表单中提交的数据是什么类型的。 
  -  默认值是  `application/x-www-form-urlencoded` 。
    - 以  `xx=xx&xx=xx` 的 `url ` 格式的请求参数形式来传递数据，这种类型只能传输 **字符串类型** 的数据，无法上传文件类型的二进制数据。
  - 上传文件：`multipart/form-data`，表示 <form> 表单可以提交文件类型的 **二进制数据**。
  - 纯文本：`text/plain` ，表示 <form> 表单提交的请求参数之间没有 `&` 间隔符号，只是纯粹的 字符串数据：`name = xxx` ，多个请求参数之间换行展示。 

#### <.fieldset> 标签

此标签的作用：**将整个表单范围使用模型包围起来，并将其数据组合。**

**<.legend> 子标签：为 <fieldset> 元素组合起来的表单范围模型定义标题。**

效果：

![](h5-media\QQ截图20190312145130.png)

示例：

```html
<form action="eval函数.html">
	<fieldset>
		<legend> 注册表单 </legend><br />
		<input type="checkbox" formenctype="text/plain"/>
		<textarea>sajiojn </textarea>
		<input type="submit" value="提交" />
	</fieldset>
</form>
```

#### <.datalist> 标签【H5】

##### **<.option> 选项子标签。**

**<datalist> 标签为input输入控件设定预定义选项列表**。用户会在input控件中输入数据时看到<datalist> 预定义的选项由用户选择输入到input控件中。

**<input> 元素的list 属性必须引用<datalist> 标签的 id属性。**

作用：配合input 输入控件，设定选项，通过list 属性引用<datalist > 标签中的id 并选取其子标签<option> 的内容，以输入至input控件中。

此选项框类似于<select> ，只不过<datalist> 标签中的内容需要input 控件引用并且，内容显示更加简洁。

示例：

```html
<form action="eval函数.html">
			<input list="bor" />
    <!-- list 引用 datalist 标签的 id ，寻找其子标签设置的内容，输入到此input控件中。-->
			<datalist id="bor">
				<option>China</option>
				<option>Ameraction</option>
				<option>Japen</option>
				<option>Faris</option>
			</datalist>
    	<input type="submit" formnovalidate/>
</form>
```

![](h5-media\QQ截图20190312150417.png)

#### <.select> 选项框

##### <.option>选项子标签

此选项标签的作用能在页面上创建一个可供用户多项选择的选项框

```html
语法：
<select>
	<option>中国</option>
    <option>美国</option>
    <option>法国</option>
</select>
```



#### <.textarea> 文本域

文本域容器，此标签容器当中作为存储输入的数据之用，value可以作为未输入数据之前显示在网页上的数据，并且可以设定此文本域当中的最大容纳行数以及列数。

```html
语法 <textarea cols="10" rows="10" name="textarea" value="文本域">...</textarea>
```

#### <.button> 按钮

此标签可定义一个按钮在页面上，注意：此标签并没有提供发送数据的功能。

```html
语法:
<button value ="点击我"></button>
```

#### 表单属性集

| 属性           | 描述                                                         |
| -------------- | ------------------------------------------------------------ |
| accept-charset | 规定在被提交表单中使用的字符集（默认：页面字符集）。取值：utf-8,gbk... |
| action         | 规定向何处提交表单的地址（URL）（提交页面）。                |
| autocomplete   | 规定浏览器应该自动完成表单（默认：开启）。 取值：true/false  |
| enctype        | 规定被提交数据的编码（默认：）。                                                                                                   <br />1、application/x-www-form-urlencode ： 以 url 的形式发送数据                                                                  <br />2、multipart/form-data ：以 FormData 的形式传输数据，主要用于传输 File 文件类型。     <br />3、text/plain ：以纯文本的形式传输数据。 |
| method         | 规定在提交表单时所用的 HTTP 方法（默认：GET）。              |
| name           | 规定识别表单的名称（对于 DOM 使用：document.forms.name）。   |
| novalidate     | 规定表单不验证输入的数据。                                   |
| target         | 规定在何处打开 action 指定的目标 URL。（默认：_self【当前页面】）。 |

### < .input/> 标签 H5新特性

##### 按钮框

```html
		语法：<input type="submit" />
		<!--数据提交按钮-->
		
		语法：<input type="image" />
		<!--定义图像形式的提交按钮。-->
		
		语法：<input type="button" />
		<!--可单击按钮-->
		
		语法：<input type="reset" />
		<!--内容重置按钮-->
		
		语法：<input type="color" /><HTML5 新特性>
		<!--颜色选择器按钮，单击此按钮可弹出颜色编辑器-->
```

##### 文件选择

**<. input type="file" multiple />**

<!--文件上传按钮,作用：此组件的功能是能够浏览本地的文件并随着表单提交到服务器-->

属性表

| 属性名   | 描述                                               | 举例                                           |
| -------- | -------------------------------------------------- | ---------------------------------------------- |
| files    | JavaScript 属性：返回用户选择的文件列表【数组】    | document.querySelector("input:file").files[0]; |
| multiple | 标签属性：开启文件多选，可让用户同时选择多个文件。 | <. input type="file" multiple />               |
| accept   | 规定选择文件的类型                                 | 如：.jpg， .doc ，image/* ...                  |
| size     | 规定选择文件大小                                   |                                                |

##### **时间框<HTML5 新特性>**

```html
		语法：<input type="date"/>
		<!--日期控件：表示年，月，日-->
		语法：<input type="time" />
		<!--时间控件:表示时，分，秒-->
		语法：<input type="month" />
		<!--月份控件，只能选择某年的某月-->
		语法：<input type="datetime" />
		<!--时间与日期控件：表示年，月，日，时，分，秒，但是此空间由于兼容性不好，只有Safari浏览器支持，所以基本不用-->
		语法：<input type="datetime-local" />
		<!--日期与时间控件：表示年，月，日，时，分，秒-->
		语法：<input type="week" />
		<!--星期控件，只能选择某年的某星期-->
```

##### 选项框

```html
<!--选项框-->
		语法：<input type="checkbox"/>
		<!--复选框-->
		
		语法：<input type="radio" />
		<!--单选框-->
```

##### 数据输入框

```html
<!--数据输入框-->
		
		语法：<input type="email" />
		<!--邮箱输入框,此标签会内部默认提供邮箱验证的功能，要求必须包含@,以及域名，如果没有规范输入邮箱格式，则会组织提交数据	-->
		
		语法：<input type="number" />
		<!--数字输入/选择框，有上下删减， 选择数字的功能【只能输入数字，包含小数点，不能输入其他字符】-->
		
		语法：<input type="tel" />	
		<!--数字输入框。此组件内部并没有针对于数字的验证， 其本质目的是为了能够在移动端打开数字键盘，也就意味着用户只能通过点击此输入框弹出的数字键盘来输入数字，不能输入字符。常用于输入 手机号。-->
		
		语法：<input type="text" />
		<!--文本输入框-->
		
		语法：<input type="url" />
		<!--地址访问输入框，在使用此框输入地址的时候，其内部会对输入的网址进行验证，必须由http:// 做前提，否则报错-->
		语法：<input type="search" />
		<!--搜索框-->
```

##### **滑动条<HTML5 新特性>**

```html
语法：<input type="range" style="width: 200px;" />
		<!--滑动条，可以使用min 与 max 属性设置滑动数值范围-->
```

##### 隐藏输入框

```html
<!--其他-->
		语法：<input type="hidden" />
		<!--隐藏的输入框-->
```



#### input 标签原始属性集

##### value 显示属性

通用于所有要显示内容在页面上的元素，例如<input> <option>等

```html
语法：<input type="text" name="firstname" value="John">
显示John字符串在在页面上。
```

##### disabled 禁用元素

此属性规定可用于用户输入数据的标签，例如：<input> <textarea> 是否禁用其标签功能。

被此属性禁用的标签元素是不可用，不可点击，并且不可提交数据的，相当于废了。

```html
语法：
<input type="radio" disabled/><!--元素被禁用-->
```

##### readonly可读属性

设置input输入框的属性为只读，一般此属性配合value属性，当用户定义了value属性配合此属性之后，那么此输入框的值就不能后期被其他用户进行修改。

除非是使用JavaScript将其属性中的readonly属性消除之后，修改其value值。

```html
<input type="text" value="ajd" readonly><!--等同于readonly="readonly"-->
/ajd值不能被修改	
```

##### size属性

规定输入框中，用户输入的字段的尺寸大小【以字符为单位】

语法：

```html
<input type="text" size="4"/>
```

##### maxlength 属性

*maxlength* 属性规定输入字段允许的最大长度：

语法：

```html
<input type="text" maxlength="15"/>
```

##### width / height 属性

**此属性仅适用于 input type   =  "image"** 设置其图片宽高。

如：

```html
<input type="image" src="img_submit.gif" alt="Submit" width="48" height="48">
```



#### input 标签H5新增属性集

##### autocomplete 属性

此属性规定input标签中的数据输入值是否为自动完成。

on 为是，如果设置此参数，浏览器则基于上一次用户输入的值为当前input输入框的默认内容值

off 为取消，重新定义input标签中的值，由用户手动输入input标签中的值。

autocomplete 属性适用于 <form> 以及如下 <input> 类型：text、search、url、tel、email、password、datepickers、range 以及 color。 

**注意：默认情况下，input标签的内容刷新页面时不清空，设置此属性 autocomplete="off" 表明 刷新页面时，input标签内容清空。**

语法：

```html
<input type="text" maxlength="15" autocomplete="off"/>
```

##### autofocus 属性

autofocus 自动获取页面的焦点

autofocus="autofocus"  自动获取页面的焦点

```html
<input type="button" value="" autofocus="autofocus"/>	
	当input元素 的 aufocus 属性设置为自动获取焦点的时候，这时候在body页面上的所有按键事件都会优先为其启动。	
```

取消按键事件	: onkeydown="if(event.keyCode==32 || event.keyCode==13){return false;}"
				当页面上的指定元素按下了指定的键则不触发按键事件。【鼠标事件同理】
				注：如果元素设定了 autofocus="autofocus" ，此语句无效。

##### form 属性

此属性规定一个input元素所属的一个或多个表单

如果input元素位于form元素之外，那么使用form属性可以再次将此input元素内部属于指定的form元素内。

如果引用多个表单，那么使用空格分隔表单列表。

注意：被引用的表单元素必须设置id名称，以被input元素引用。

语法：

```html
<form id="form1">
    <input type="password"/>
</form>
<form id="form2">
    <input type="password"/>
</form>

<!--位于表单之外，但仍属于以上两个表单-->
<input type="text" form="form1 form2" />
```

##### min / max 属性

此属性规定input【number】 控件输入的最大与最小值。

如：设置用户输入的最小/最大值：

```html
<input type= "number" min="13" max= "555"/>
```

##### placeholder 属性

此属性规定input输入控件中默认设置的预期值，当用户输入新字段时自动消除预期值。

如：显示指定字段，等用户输入则清空：

```html
<input type="text" placeholder="W3CSchool" />
```

##### multiple  属性

参数：[true/false/multiple]

此属性规定input输入控件中允许有一个单位以上的值。

适用于 input type = "file/email" 时，可以让文件进行多选操作。

```html
<input type="file" multiple/>
```

##### pattern 属性

此属性规定input 输入控件当中的值对其进行正则表达式验证。

参数： pattern  = "[正则表达式]"

``` html
<input type="text" pattern = "[/d]+${1,10}" value="11561" />
```

##### required 非空属性

参数：[true/false/required]

此属性规定input输入控件当中的值不能为空，必须填写输入字段。

```html
<input type="text" required/>
```

##### step 属性

此属性规定 input 输入控件中的合法数字间隔。

示例：如果step="2 "  那么input 输入控件中的值，切换的时候，数字大小间隔必须为每次切换+2/-2。如：-2 0 2 4...

使用：一般情况下，step属性与min/max 属性合用，min/max 规定input【number】输入控件的数值最大小值，step 属性控制，数字切换大小间隔，以创建合法的数字范围。

step属性适用于number，date，range等以数值形式输入的input 控件类型。

如：

```html
<input type="number" min="-2" max = "16" step="2" />
```



#### 针对于数据传输的属性

在HTML5中，针对于表单提交数据验证的过程，针对于 input="submit" input="image" 等提交数据交互的控件对其新增了一些属性，用于覆盖或者加强其提交数据的方式与功能。这些属性一般都会覆盖<form>对应的属性，让input提交数据控件自己来完成进行数据提交与交互的功能。如下：

##### formcation 属性

此属性规定提交表单时输入控件的数据的文件URL。

**formaction 属性会覆盖 <form> 元素的 action 属性。**

formaction 属性适用于 type="submit" 以及 type="image"。

在当使用submit提交数据的时候，数据提交到的位置都是属于from 的 action=“URL” 位置处的。而如果为submit提交空间设置formcation="URL"属性 ，那么被设定的submit提交空间就会将数据提交到此属性设置的URL位置处。**这样一个表单中，就可以使用两个submit提交控件，提交两个URL位置的数据位置并进行处理。**

语法：

```html
<form action="action_page.php">
   <input type="submit" value="Submit"><br>
   <input type="submit" formaction="demo_admin.asp" value="Submit as admin">
  <!--这个submit提交空间，不会提交到action_page.php位置处，而是提交到demo_admin.asp此位置处。-->
</form> 
```

##### formmethod 属性

此属性定义了用以向<form>表单中action URL发送数据的http方法。

**设置此属性会覆盖<form> 元素中 的method 属性。**也就是input控件无视<form>规定的数据提交方式，自己定义数据提交方式get/post...

formaction 属性适用于 type="submit" 以及 type="image"。

如：

第二个提交按钮覆盖表单的method方法：

```html
<form action="index.php" method="get">
    <input type="submit"/>
    <input type="submit" formmethod="post"/><!--此控件以post方式提交数据-->
</form>
```

##### formnovalidate 属性

**设置此属性会覆盖<form> 表单的 novlidata 属性。**

如果设置为true，那么在此控件提交数据的时候，不对其提交的数据进行验证。

formnovalidate 属性可用于 type="submit"。 

如：两个提交数据的submit：

```html
<from novalidate action ="index.php">
    <input type="submit" />
	<input type="submit" formnovalidate /><!--此控件提交的数据不会被验证-->
</from>
```

##### formtarget 属性

formtarget属性规定提交表单数据后在何处显示接收到的响应

**formtarget 属性会覆盖 <form> 元素的 target 属性。**

formtarget 属性可与 type="submit" 和 type="image" 使用。

如：两个提交按钮，对应不同的目标窗口：

```html
<form target="_blank" action="index.php" >
    <input type="submit" />
    <input type="submit" formtarget="_blank"><!--以新窗口打开此控件接收到响应数据-->
</form>
```

##### formenctype 属性

formenctype 属性规定表单数据提交到服务端之后，以如何对其进行编码(仅针对 method="post" 的表单)

取值【三种编码方式】：

- application/x-www-form-urlencoded
- multipart/form-data
- text/plain

**formenctype 属性会覆盖<form> 表单的enctype属性**

formenctype 属性适用于 type="submit" 以及 type="image"。 

如：发送默认编码与编码为"application/json"【第二个提交按钮】的表单数据

```html
<form action ="index.php" method ="post" enctype="application/html">
    <input type="submit"/>
	<input type="submit" formenctype="application/json"/>
    <!--此控件提交的数据会以json 的格式解析编码-->
</form>
```



### Form  表单事件

常用于 form 表单元素中，由表单元素中的子标签触发的事件。

| 属性                                                         | 值     | 描述                                             |
| ------------------------------------------------------------ | ------ | ------------------------------------------------ |
| [onblur](http://www.w3school.com.cn/tags/event_onblur.asp)   | script | 元素失去焦点时运行的脚本。                       |
| [onchange](http://www.w3school.com.cn/tags/event_onchange.asp) | script | 在元素值被改变时运行的脚本。                     |
| oncontextmenu                                                | script | 当上下文菜单被触发时运行的脚本。                 |
| [onfocus](http://www.w3school.com.cn/tags/event_onfocus.asp) | script | 当元素获得焦点时运行的脚本。                     |
| onformchange                                                 | script | 在表单改变时运行的脚本。                         |
| onforminput                                                  | script | 当表单获得用户输入时运行的脚本。                 |
| oninput                                                      | script | 当元素获得用户输入时运行的脚本。【H5】           |
| oninvalid                                                    | script | 当元素数据验证不通过时运行的脚本。【H5】         |
| onreset                                                      | script | 当表单中的重置按钮被点击时触发。HTML5 中不支持。 |
| [onselect](http://www.w3school.com.cn/tags/event_onselect.asp) | script | 在元素中文本被选中后触发。                       |
| [onsubmit](http://www.w3school.com.cn/tags/event_onsubmit.asp) | script | 在提交表单时触发。                               |

##### oninput 事件【H5】

此事件会监听当前注册事件的表单元素，只要当前元素的内容发生改变就会触发此事件，与onkeyup事件不同的是，onkeyup事件是按键只要按下抬起触发，而oninput 事件是不管通过什么方式，只要元素中的内容改变就会触发。

注意：oninput 事件 IE9以下 不兼容。

代码示例:

```html
<form action="eval函数.html">
		<input type="text" id="text"/>
		<input type="submit" />
</form>
<script>
	window.onload  = function (){
		document.getElementById("text").oninput = function (){
			console.log(this.value)
		}
	}
</script>
```

 

##### oninvalid 事件【H5】

此事件表示当 input 为number ,email 等自带默认数据验证的输入控件在检测用户输入的数据不通过时触发的事件。

一般情况下，此事件用于在验证数据不通过时，自定义处理后续逻辑的场景。

代码示例：

```html
<form action="eval函数.html">
	<input type="rel" id="num"/>
	<input type="submit" />
</form>
<script>
	window.onload  = function (){
		document.getElementById("num").oninvalid = function(){
			this.setCustomValidity("请输入合法的手机号")//自定义设置元素的默认提示信息
		}
	}
</script>
```

##### onpropertychange 事件【IE专属】

此事件表示当 input 为 range 滑块时，用户进行不断的滑动滑块时实时触发的事件。

常用于滑块实时数据更新展示。

注意：此事件为 IE 浏览器专属事件。用来解决 oninput 的兼容性问题。

代码示例：

```html
<form action="" method="post" novalidate="novalidate">
	<input type="range" name="range" id="range" min="1" max="100" step="5" value="2" />
</form>
	
<script type="text/javascript">
	document.querySelector('#email').onpropertychange = function (e){
		console.log(e)
		document.querySelector('#tel').textContent = this.value
	}
</script>
```

#### 校验方法集



#### 校验属性集

validationCust

## 框架标签集

框架标签的主要作用是将整个页面分为若干份，并且使用cols属性以及rows属性设置其大小之后，通过src属性在整个页面显示不同的网页部分内容。每个被引用的HTMl文档都视为一个框架，每个框架之间各自独立。

缺点：

- 开发人员必须同时追踪多个文档
- 很难打印整个页面

#### <.frameset>框架集标签

这相当于是整个框架的父标签。使用此标签划定一个框架的区域，通过rows以及cols属性将网页页面分隔成若干个子页面。子页面可以显示其他网页，相当于是将整个网页分割。**这个标签就相当于是代替<body >在文档中显示页面。一个文档可以有多个<frameset>框架集标签，组成混合框架结构**

```html
语法：
<html>
    
<frameset rows="50%,* ">
	<frame src="/example/html/frame_a.html">
    
	<frameset cols="25%,75%">
		<frame src="/example/html/frame_b.html">
		<frame src="/example/html/frame_c.html">
	</frameset>
    
</frameset>
</html>

将网页分割成按行的形式分割成上下两部分，上部分占用50 的部分，下面则全部占用,剩余50。
```

想要设定多少个子框架页面，依据cols/rows 属性给定的参数有多少个，则将其分为多少个。cols划分的页面方向为垂直方向，rows划分的 页面方向为水平方向，参数使用逗号隔开。

> 注意：不能将 <body></body> 标签与 <frameset></frameset> 标签同时使用！不过，假如你添加包含一段文本的 <noframes> 标签，就必须将这段文字嵌套于 <body></body> 标签内。

- rows/columns 的值规定了每行或每列占据屏幕的面积。

属性表

| 属性名            | 描述                                                         |
| ----------------- | ------------------------------------------------------------ |
| cols="20%,30%50%" | 将整个页面按照垂直方向分为3部分。**注意：cols与rows不能同时运用在<frameset>框架集当中。只能按照其给定的垂直与水平方向，任选其一** |
| rows="20%,30%50%" | 将整个页面按照水平方向分为3部分                              |
| border="1"        | 设置框架之间边框的大小                                       |
| bordercolor="red" | 设置边框的颜色                                               |

#### <.frame>子框架页面

使用<.frameset>分隔完主要的部分之后，使用此子标签，引入页面位置。

**注意：框架标签不能使用在<body>中，因为<body>写入的是数据内容，而框架却是将页面分割，所以要将其去掉**
    而想要在同一个页面当中，将分隔后的框架页面，互相显示，比如，左边的超链接页面内容显示在右边，那么就将右边的框架的name值作为参数，设置为要显示的网页的target属性当中，就相当于是左边的超链接连接的页面打开的形式是右边的网页当中。

##### 防止拖动noresize

假如在框架页面中有一个可见边框，用户可以随意拖动其改变页面大小，为了避免此情况发生， 可以在<frame>不允许拖动的子框架页面上使用noresize属性。

**而在子框架引用的页面中也可以设定URL编码传入参数，当加载此页面时，向后台发送指定参数来进行一些数据交互**

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<!--<meta http-equiv="Refresh" content="5;url=http://www.baidu.com" />-->
		<title></title>
	</head>
	<!--
    	描述：注意：只要是使用<frameset>标签就不能使用<body>标签，需要将其去掉才能显示页面
    -->
	<frameset cols="20%,30%,50%">
			<frame src="../轮播图/轮播图.html" noresize="noresize"/><!--不允许拖动此页面-->
			<frame src="../Project/JSP/index.jsp" width="400px" height="300px"/>
			<frame src="../Project/JSP/Login.jsp?name=10" />
      		  <!--加载页面时，向后台发送参数进行数据交互-->
	</frameset>
</html>
```

属性表

| 属性名              | 描述                     |
| ------------------- | ------------------------ |
| width="200px"       | 设置单个子框架的宽度显示 |
| height="300px"      | 设置单个子框架的高度显示 |
| noresize=“noresize” | 防止子框架的边框被拖动   |

#### <.iframe>内联框架

前面提到<frameset>框架集标签不能与<body>标签同时出现，而为了能够让<body>标签显示一些数据，同时也能通过<frame>标签引用一些页面，出现了<iframe>标签，此<iframe>标签作用，属性都与<frame>标签类似，区别就在于能与<body>标签同时出现，并且不需要<frameset>框架集父标签的支持，可以单独出现。

**如果想要删除边框，可以使用frameborder=“0” 此属性来完成。**

而如果用户的浏览器不支持<iframe>标签，那么此标签则不可见。

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>iframe内联框架</title>
	</head>
	<body>
		<iframe src="../Project/JSP/Login.jsp" width="400px" height="500px" frameborder=“0” ></iframe>
	</body>
</html>
```

##### iframe 属性集

由于 iframe 框架中是一个全新的网页，不与当前网页发生任何交际，所以普通手段下，script 是无法拿到 iframe 标签中的 document 网页内容的，只能通过 iframe 框架标签本身自带的 **contentDocument** 属性来获取。

**iframe.contentDocument** :

这个属性会返回 iframe 框架中的 #document 对象，这个对象里面就包含了 html，head，body等 iframe 中嵌入的网页内容。

**iframe.contentWindow**

返回 iframe 框架所属的宿主环境对象。【Global】



#### <.noframes>标签

如果用户使用的浏览器不支持<frameset>框架标签，那么可以使用<noframes>标签嵌套于<body>显示在页面上，提示用户无法支持框架页面。如：

```html
<html>

<frameset cols="25%,50%,25%">
  <frame src="/example/html/frame_a.html">
  <frame src="/example/html/frame_b.html">
  <frame src="/example/html/frame_c.html">

	<noframes>
		<body>您的浏览器无法处理框架！</body>
	</noframes>

</frameset>

</html>

```

这里，使用了<noframes>标签之后，<body>标签与<frameset>标签就可以同时出现了，只不过<frameset>标签不可用。

## 进度条标签【H5】

#### <.progress> 标签

此标签会在页面上创建一个进度条样式的元素。并能根据给定的参数设定进度条的数值范围，进度等。

属性表

| 属性名  | 描述                   |
| ------- | ---------------------- |
| max  :  | 设置进度条的最大值     |
| value： | 设置当前进度条的进度值 |

代码示例：

```html
<progress max="100" value="50"></progress>
```



#### <.meter> 度量器标签

此标签会在页面上创建一个样式类似于进度条，实际上是一个度量器的标签，可根据给定的值来动态设置进度值。

属性表：

| 属性名 | 描述                               |
| ------ | ---------------------------------- |
| min    | 设置此度量器的最小范围值           |
| max    | 设置此度量器的最大范围值           |
| low    | 设置此度量器主观认为比较小的范围值 |
| high   | 设置此度量器主观认为比较大的范围值 |
| value  | 设置/获取当前度量器的度量值        |

low 与 high 属性将整个度量器划分为三个区间【低度量区间(low值以下)】【中合度量区间(low/high值区间)】【高度量区间(high值以上)】

代码示例：

```html
<meter min="0" max="100" low="30" high="90" value="91"></meter>
<meter min="0" max="100" low="30" high="90" value="31"></meter>
```



## 多媒体标签【H5重点】

在早期的时候，HTML还没有支持能在自身提供音视频播放的功能，所以那时候基本上都是以下两种方式来实现播放多媒体：

- 使用embed 标签配合<object> 【HTML插件助手】标签，引入多媒体文件地址来完成实现播放音视频的效果
- 使用第三方插件，例如Flash插件，安装第三方Flash播放器来完成的网页加载并播放音视频的效果。

#### HTML 4.01 多媒体标签

| 标签     | 描述                                         |
| -------- | -------------------------------------------- |
| <applet> | 不赞成。定义内嵌 applet。                    |
| <embed>  | HTML4 中不赞成，HTML5 中允许。定义内嵌对象。 |
| <object> | 定义内嵌对象。                               |
| <param>  | 定义对象的参数。                             |

但是以上两种方式都是需要第三方插件来辅助完成，比较耗费开发成本以及使用成本，并且苹果不支持Flash。

而在HTML 5 之后，为了加强HTML语言对于网页开发的功能，自己新增了多媒体标签，<audio><video>分别代表音频，视频标签。也节省了网页开发以及用户使用网站看视频的成本。

### <.audio> 音频标签

此标签的作用是在页面上创建一个可供支持音频播放的元素，然后引入并加载本地音频文件实现在网页上直接播放，无需安装第三方插件的功能。

兼容性：IE8及以下不支持，其他几乎都支持。

**提示：如果老浏览器不支持  audio 标签 ，那么可以在开始与结束标签内书写内容，这样如果浏览器不支持就可以显示其中的内容提示用户。**

属性表：

| 属性名       | 描述                                                         |
| ------------ | ------------------------------------------------------------ |
| **src**      | 用于引入需要播放的音频文件URL地址                            |
| autoplay     | 如果设置此属性，则在加载网页时，会**自动播放**<audio> 标签引入的音频文件 |
| **controls** | **必需**，音频控制器。如果不设置此属性那么音频播放器则不会显示，如果需要用户操作音频控制，那么就必需设置此属性，如果不想向用户展示播放按钮，则不需设置。 |
| loop         | 如果设置此属性，则在音频播放结束时自动循环播放音频           |
| muted        | 规定视频播放时，此音频文件应该被静音                         |
| preload      | 如果设置此属性，则在页面加载时进行加载音频文件，预备播放，如果设置了autoplay属性，此属性无效。 |

```html
语法：
<audio src="音频文件/Lenka - Blue Skies.mp3" controls="controls" autoplay="autoplay" loop="loop">您的浏览器不支持 audio 标签</audio>
<!--自动并循环播放音频文件-->
```

##### HTML 4.01 播放音频

注意：HTML  4 在现在也有很多网站在使用此规范的标签实现音视频的播放功能，同时<embed> 标签除了能够实现音频播放效果之外，还能实现加载外部动画文件在网页展示动画。例如：*.swf [flash文件] 

```html
语法： <embed src="音频文件/Lenka - Blue Skies.mp3" ></embed>播放音频文件
语法： <embed src = "animation/index.swf"></embed> 播放flash动画文件
```



### <.video> 视频标签

此标签的作用是在页面上创建一个可供播放视频文件的元素，然后根据给定的视频地址引入并在页面上实时加载，完成播放视频的功能。

**提示：如果老浏览器不支持  video 标签 ，那么可以在开始与结束标签内书写内容，这样如果浏览器不支持就可以显示其中的内容提示用户。**

兼容性：IE8及以下不支持，其他几乎都支持。

属性表

| 属性名   | 取值         | 描述                                                         |
| -------- | ------------ | ------------------------------------------------------------ |
| src      | 视频文件-url | 引入需要在网页上加载并播放的视频URl地址                      |
| autoplay | autoplay     | 如果设置此属性，则自动播放视频                               |
| controls | controls     | **必需**，视频播放控制器，相当于是开始按钮，如果不设置则不显示在页面就无法播放视频 |
| width    | number       | 设置视频控件的宽度                                           |
| height   | number       | 设置视频控件的高度                                           |
| loop     | loop         | 如果设置此属性，则会使视频循环播放                           |
| muted    | muted        | 规定视频静音                                                 |
| poster   | URL          | 当视频还未加载完或者用户点击开始按钮之前， 规定要显示的封面图片，一旦视频开始播放，则图片隐藏。如果未设置此属性，则默认显示视频的第一帧画面 |
| preload  | preload      | 如果出现该属性，则视频在页面加载时进行加载，并预备播放。如果使用 "autoplay"，则忽略该属性。 |

**注意：当设置视频控件的宽高时，一般只会设置宽度或者高度其一，如果同时设置了宽度或者高度，除非设置的宽高参数为等比例数值，否则视频控件最终显示的宽高并不会真正的按照所给定的宽高参数来实现缩放，并且就算是给定的宽高值是等比例数值，视频空间中的视频源也不一定按照需求给定缩放。所以，要么只设置宽，要么只设置高。**

代码示例：

```html
语法：<video src="video/1-1 导学.mp4" controls="controls" width="1000px" autoplay="autoplay" preload="auto" loop="loop" muted="muted" poster="video/logo.png"></video>
<!--自动播放+自动等待+循环播放+静音+展示图片-->
```



#### <.source> 标签

因为不同的浏览器支持的视频格式不一样，有可能会出现视频播放不支持，所以在使用<video> 标签进行视频播放的时候，考虑到浏览器是否支持，HTML5出现了< source> 标签，配合<video> 标签使用。

<source> 标签表示要播放的视频源，此标签为媒介元素<audio>,<video> 定义媒介资源。

兼容性：Internet Explorer 8 以及更早的版本不支持 <source> 标签。 

HTML5针对于浏览器对视频格式的支持度给出了以下两种方式解决：

- 准备多个格式的视频文件，使用<source> 标签引入，由浏览器来选择支持的视频格式来播放

- 直接在<video> 标签中写入用户提示信息，提示用户视频不可播放

  

属性表

| 属性名 | 取值           | 描述                                               |
| ------ | -------------- | -------------------------------------------------- |
| src    | 视频文件-url   | 规定媒介资源文件的URL地址                          |
| type   | video-typename | 规定媒介资源文件的 MIME  格式类型。例如mp4,flv.... |

使用以上属性，<source> 定义视频媒介资源的地址以及格式类型，让浏览器主观选择其支持的格式类型来播放。

举例：

```html
<video controls="controls">
   <!-- 两个源视频文件供浏览器选择-->
		<source src="video/1-1 导学.mp4" type="audio/mp4"></source>
		<source src="video/1-2 Redis初识.mp4" type="audio/mp4"></source>
		<!--描述：如果都不支持 -->
		您的浏览器不支持此格式的视频播放
</video>
```



### 音视频标签事件以及方法集

#### Media 事件

由媒介（比如视频、图像和音频）触发的事件（适用于所有 HTML 元素，但常见于媒介元素中，比如 <audio>、<embed>、<img>、<object> 以及 <video>）:

| 属性               | 值     | 描述                                                         |
| ------------------ | ------ | ------------------------------------------------------------ |
| onabort            | script | 在退出时运行的脚本。                                         |
| oncanplay          | script | 当文件就绪可以开始播放时运行的脚本（缓冲已足够开始时）。     |
| oncanplaythrough   | script | 当媒介能够无需因缓冲而停止即可播放至结尾时运行的脚本。       |
| ondurationchange   | script | 当媒介长度改变时运行的脚本。                                 |
| onemptied          | script | 当发生故障并且文件突然不可用时运行的脚本（比如连接意外断开时）。 |
| onended            | script | 当媒介已到达结尾时运行的脚本（可发送类似“感谢观看”之类的消息）。 |
| onerror            | script | 当在文件加载期间发生错误时运行的脚本。                       |
| onloadeddata       | script | 当媒介数据已加载时运行的脚本。                               |
| onloadedmetadata   | script | 当元数据（比如分辨率和时长）被加载时运行的脚本。             |
| onloadstart        | script | 在文件开始加载且未实际加载任何数据前运行的脚本。             |
| onpause            | script | 当媒介被用户或程序暂停时运行的脚本。                         |
| onplay             | script | 当媒介已就绪可以开始播放时运行的脚本。                       |
| onplaying          | script | 当媒介已开始播放时运行的脚本。                               |
| onprogress         | script | 当浏览器正在获取媒介数据时运行的脚本。                       |
| onratechange       | script | 每当回放速率改变时运行的脚本（比如当用户切换到慢动作或快进模式）。 |
| onreadystatechange | script | 每当就绪状态改变时运行的脚本（就绪状态监测媒介数据的状态）。 |
| onseeked           | script | 当 seeking 属性设置为 false（指示定位已结束）时运行的脚本。  |
| onseeking          | script | 当 seeking 属性设置为 true（指示定位是活动的）时运行的脚本。 |
| onstalled          | script | 在浏览器不论何种原因未能取回媒介数据时运行的脚本。           |
| onsuspend          | script | 在媒介数据完全加载之前不论何种原因终止取回媒介数据时运行的脚本。 |
| ontimeupdate       | script | 当播放位置改变时（比如当用户快进到媒介中一个不同的位置时）运行的脚本。 |
| onvolumechange     | script | 每当音量改变时（包括将音量设置为静音）时运行的脚本。         |
| onwaiting          | script | 当媒介已停止播放但打算继续播放时（比如当媒介暂停已缓冲更多数据）运行脚本 |

#### HTML5 Audio/Video 方法

| 方法                                                         | 描述                                    |
| ------------------------------------------------------------ | --------------------------------------- |
| [addTextTrack()](http://www.w3school.com.cn/tags/av_met_addtexttrack.asp) | 向音频/视频添加新的文本轨道             |
| [canPlayType()](http://www.w3school.com.cn/tags/av_met_canplaytype.asp) | 检测浏览器是否能播放指定的音频/视频类型 |
| [load()](http://www.w3school.com.cn/tags/av_met_load.asp)    | 重新加载音频/视频元素                   |
| [play()](http://www.w3school.com.cn/tags/av_met_play.asp)    | 开始播放音频/视频                       |
| [pause()](http://www.w3school.com.cn/tags/av_met_pause.asp)  | 暂停当前播放的音频/视频                 |

#### HTML5 Audio/Video 属性

| 属性                                                         | 描述                                                       |
| ------------------------------------------------------------ | ---------------------------------------------------------- |
| [audioTracks](http://www.w3school.com.cn/tags/av_prop_audiotracks.asp) | 返回表示可用音轨的 AudioTrackList 对象                     |
| [autoplay](http://www.w3school.com.cn/tags/av_prop_autoplay.asp) | 设置或返回是否在加载完成后随即播放音频/视频                |
| [buffered](http://www.w3school.com.cn/tags/av_prop_buffered.asp) | 返回表示音频/视频已缓冲部分的 TimeRanges 对象              |
| [controller](http://www.w3school.com.cn/tags/av_prop_controller.asp) | 返回表示音频/视频当前媒体控制器的 MediaController 对象     |
| [controls](http://www.w3school.com.cn/tags/av_prop_controls.asp) | 设置或返回音频/视频是否显示控件（比如播放/暂停等）         |
| crossOrigin                                                  | 设置或返回音频/视频的 CORS 设置                            |
| [currentSrc](http://www.w3school.com.cn/tags/av_prop_currentsrc.asp) | 返回当前音频/视频的 URL                                    |
| [currentTime](http://www.w3school.com.cn/tags/av_prop_currenttime.asp) | 设置或返回音频/视频中的当前播放位置（以秒计）              |
| [defaultMuted](http://www.w3school.com.cn/tags/av_prop_defaultmuted.asp) | 设置或返回音频/视频默认是否静音                            |
| [defaultPlaybackRate](http://www.w3school.com.cn/tags/av_prop_defaultplaybackrate.asp) | 设置或返回音频/视频的默认播放速度                          |
| [duration](http://www.w3school.com.cn/tags/av_prop_duration.asp) | 返回当前音频/视频的长度（以秒计）                          |
| [ended](http://www.w3school.com.cn/tags/av_prop_ended.asp)   | 返回音频/视频的播放是否已结束                              |
| [error](http://www.w3school.com.cn/tags/av_prop_error.asp)   | 返回表示音频/视频错误状态的 MediaError 对象                |
| [loop](http://www.w3school.com.cn/tags/av_prop_loop.asp)     | 设置或返回音频/视频是否应在结束时重新播放                  |
| [mediaGroup](http://www.w3school.com.cn/tags/av_prop_mediagroup.asp) | 设置或返回音频/视频所属的组合（用于连接多个音频/视频元素） |
| [muted](http://www.w3school.com.cn/tags/av_prop_muted.asp)   | 设置或返回音频/视频是否静音                                |
| [networkState](http://www.w3school.com.cn/tags/av_prop_networkstate.asp) | 返回音频/视频的当前网络状态                                |
| [paused](http://www.w3school.com.cn/tags/av_prop_paused.asp) | 设置或返回音频/视频是否暂停                                |
| [playbackRate](http://www.w3school.com.cn/tags/av_prop_playbackrate.asp) | 设置或返回音频/视频播放的速度                              |
| [played](http://www.w3school.com.cn/tags/av_prop_played.asp) | 返回表示音频/视频已播放部分的 TimeRanges 对象              |
| [preload](http://www.w3school.com.cn/tags/av_prop_preload.asp) | 设置或返回音频/视频是否应该在页面加载后进行加载            |
| [readyState](http://www.w3school.com.cn/tags/av_prop_readystate.asp) | 返回音频/视频当前的就绪状态                                |
| [seekable](http://www.w3school.com.cn/tags/av_prop_seekable.asp) | 返回表示音频/视频可寻址部分的 TimeRanges 对象              |
| [seeking](http://www.w3school.com.cn/tags/av_prop_seeking.asp) | 返回用户是否正在音频/视频中进行查找                        |
| [src](http://www.w3school.com.cn/tags/av_prop_src.asp)       | 设置或返回音频/视频元素的当前来源                          |
| [startDate](http://www.w3school.com.cn/tags/av_prop_startdate.asp) | 返回表示当前时间偏移的 Date 对象                           |
| [textTracks](http://www.w3school.com.cn/tags/av_prop_texttracks.asp) | 返回表示可用文本轨道的 TextTrackList 对象                  |
| [videoTracks](http://www.w3school.com.cn/tags/av_prop_videotracks.asp) | 返回表示可用视频轨道的 VideoTrackList 对象                 |
| [volume](http://www.w3school.com.cn/tags/av_prop_volume.asp) | 设置或返回音频/视频的音量                                  |

#### HTML5 Audio/Video事件

| 事件                                                         | 描述                                         |
| ------------------------------------------------------------ | -------------------------------------------- |
| abort                                                        | 当音频/视频的加载已放弃时                    |
| [canplay](http://www.w3school.com.cn/tags/av_event_canplay.asp) | 当浏览器可以播放音频/视频时                  |
| [canplaythrough](http://www.w3school.com.cn/tags/av_event_canplaythrough.asp) | 当浏览器可在不因缓冲而停顿的情况下进行播放时 |
| [durationchange](http://www.w3school.com.cn/tags/av_event_durationchange.asp) | 当音频/视频的时长已更改时                    |
| emptied                                                      | 当目前的播放列表为空时                       |
| ended                                                        | 当目前的播放列表已结束时                     |
| error                                                        | 当在音频/视频加载期间发生错误时              |
| [loadeddata](http://www.w3school.com.cn/tags/av_event_loadeddata.asp) | 当浏览器已加载音频/视频的当前帧时            |
| [loadedmetadata](http://www.w3school.com.cn/tags/av_event_loadedmetadata.asp) | 当浏览器已加载音频/视频的元数据时            |
| [loadstart](http://www.w3school.com.cn/tags/av_event_loadstart.asp) | 当浏览器开始查找音频/视频时                  |
| pause                                                        | 当音频/视频已暂停时                          |
| play                                                         | 当音频/视频已开始或不再暂停时                |
| playing                                                      | 当音频/视频在已因缓冲而暂停或停止后已就绪时  |
| [progress](http://www.w3school.com.cn/tags/av_event_progress.asp) | 当浏览器正在下载音频/视频时                  |
| ratechange                                                   | 当音频/视频的播放速度已更改时                |
| seeked                                                       | 当用户已移动/跳跃到音频/视频中的新位置时     |
| seeking                                                      | 当用户开始移动/跳跃到音频/视频中的新位置时   |
| stalled                                                      | 当浏览器尝试获取媒体数据，但数据不可用时     |
| suspend                                                      | 当浏览器刻意不获取媒体数据时                 |
| timeupdate                                                   | 当目前的播放位置已更改时                     |
| volumechange                                                 | 当音量已更改时                               |
| waiting                                                      | 当视频由于需要缓冲下一帧而停止               |

## 全屏接口事件【H5】

在HTML 5 当中针对于用户浏览页面的体验也做出了一些改善，提出了全屏接口的概念。

全屏接口指的是能够通过控件来操作浏览器中的网页全屏显示以及退出全屏等操作。

### requestFullScreen()全屏函数

语法：



```javascript
element.requestFullScreen();
// document.documentElement.requestFullScreen() 使得整个网页全屏显示。document.fullScreenElement 返回 null
// document.querySelector('img').requestFullScreen()  使得某个img 元素全屏显示 document.fullScreenElement 返回 img 元素
```

作用：**通过某个DOM元素调用，使得此DOM元素能够缩放至全屏显示。**

此全屏函数是HTML 5的全屏接口中的底层函数接口。其内部封装并实现了网页进行全屏显示的功能。

但是由于浏览器对于HTML5 的兼容性不同，所以由requestFullScreen()全屏函数又衍生出了针对于不同浏览器兼容的多个兼容全屏函数。这些衍生全屏函数都是使用浏览器的内核名作为前缀，内部使用requestFullScreen()全屏函数作为底层接口实现全屏操作的功能。

#### 兼容性全屏函数

兼容性全屏函数的书写方式都是以骆驼命名法来书写的。

##### **Chrome： webkitRequestFullScreen();**

##### **Firefox：mozRequestFullScreen();**

##### **IE9+：msRequestFullScreen();**

而在开发当中，为了使得网页在不同浏览器运行时，能够兼容性的作出全屏操作。需要对其进行能力测试兼容性判断处理。

兼容性处理代码示例：

```html
<video src="video/1-1 导学.mp4" controls="controls" loop="loop" autoplay="autoplay" width="600px"></video>
		<button id="Full">全屏显示</button>
	<script>
		window.onload = function (){
			/*全屏操作 兼容性处理*/
			document.querySelector("#Full").onclick = function (){
				if(document.querySelector("video").requestFullscreen){
					//默认全屏接口函数
					document.querySelector("video").requestFullscreen()
				}else if (document.querySelector("video").webkitRequestFullScreen){
					//Chrome 浏览器
					document.querySelector("video").webkitRequestFullScreen()
				}else if (document.querySelector("video").mozRequestFullScreen){
					//Firefox 浏览器
					document.querySelector("video").mozRequestFullScreen()
				}else {
					//IE9+ 浏览器
					document.querySelector("video").msRequestFullscreen()
				}
			}
        }
	</script>
```

### exitFullscreen() 退出全屏

语法：

```javascript
document.exitFullscreen();
```

作用：如果当前网页处于全屏显示状态，那么可以通过控件调用此函数来退出全屏显示状态，回归正常显示状态。

此函数是HTML 5 退出全屏功能操作的底层接口，其内部封装并实现了退出全屏状态的功能。

**注意：requestFullScreen()全屏函数由一个DOM元素调用，指的是将此DOM元素全屏显示，但是DOM元素全屏显示之后代表着整个HTML文档的内容也跟着进行了缩放，这时候想要将其全屏退出，就得将整个HTML文档都退出全屏，所以此函数是由 document 对象来调用的。**

同理，HTML5 由于不同浏览器的兼容性不同，所以也要针对于不同浏览器内核进行不同的兼容性处理。由此exitFullscreen() 退出全屏函数也衍生除了多个兼容性处理函数。这些衍生退出全屏函数，内部是基于exitFullscreen() 退出全屏函数为底层来实现退出全屏的功能，只不过是对不同浏览器做出了兼容性处理。

#### 兼容性处理函数

兼容性全屏函数的书写方式都是以骆驼命名法来书写的。

##### **Chrome： webkitExitFullScreen();**

##### **Firefox：mozExitFullScreen();**

**注意：IE9+ 并没有衍生的退出全屏操作兼容性处理函数**

而在开发当中，为了使得网页在不同浏览器运行时，能够兼容性的作出退出全屏操作。需要对其进行能力测试兼容性判断处理。

兼容性处理代码示例：

```html
<video src="video/1-1 导学.mp4" controls="controls" loop="loop" autoplay="autoplay" width="600px"></video>
		<button id="Full">全屏显示</button>
		<button id="cancelFull">退出全屏</button>
<script>
window.onload  = function (){
    	/*退出全屏操作*/
		document.querySelector("#cancelFull").onclick = function (){
			//默认全屏接口函数
			if(document.exitFullScreen){
                document.exitFullScreen()
			}else if (document.webkitExitFullScreen){
				//Chrome 兼容性处理
				document.webkitRequestFullScreen()
			}else if (document.mozExitFullScreen){
				//Firefox 兼容性处理
				document.mozExitFullScreen()
			}
			//注意：IE9+ 并没有衍生的退出全屏操作兼容性处理函数
		}
} 
</script>
```



### fullScreenElement 属性

语法：

```javascript
document.fullScreenElement;
```

**作用：判断网页是否于全屏显示，返回触发了全屏显示状态的DOM元素标签。**

此属性是判断全屏显示功能的底层属性。

此属性是通过document对象来调用的，由document对象自己判断HTML文档是否为全屏显示状态【HTML 文档 == document】。

需要注意的是：此属性同样有兼容性问题，所以也同样衍生除了多了针对于浏览器兼容性处理的属性。

#### 兼容性属性

##### Chrome：webkitFullscreenElement

##### Firefox：mozFullscreenElement

##### IE9+ ：msFullscreenElement

**注意：只有当触发了全屏显示状态，才会对应返回触发此事件的DOM元素标签。**如图：

![](h5-media\QQ截图20190313224343.png)

兼容性处理代码示例：

```html
<video src="video/1-1 导学.mp4" controls="controls" loop="loop" autoplay="autoplay" width="600px"></video>
		<button id="Full">全屏显示</button>
		<button id="cancelFull">退出全屏</button>
		<button id="isFull">是否全屏</button>
<script>

</script>
```



## 拖拽事件接口【H5】

在HTML 5 之前，实现元素的拖拽功能，必须依靠代码的逻辑处理来控制，但是在HTML 5 之后，专门为元素定义了 拖拽事件接口，拖拽事件可以为除了img , a 标签之外的所有元素使用，使得元素自身可以被用户来随意拖动。

想要让元素启动可被拖拽的功能，要设置**draggable  =true** 属性，代表元素可被用户拖拽。

拖拽的概念：元素可以随着用户的鼠标按住并拖拽到指定目标元素区域中，并作为目标元素的子元素存在，或者是其他逻辑操作。

#### **draggable  属性  **

**取值 ：true /false**

作用：代表元素可被用户拖拽。

语法：

```html
<div draggable="true"></div>
```

由于拖拽元素的过程也细分为多个部分状态，如：开始拖拽，持续拖拽，结束拖拽等状态，所以为了让拖拽过程做出更多逻辑处理，HTML 5 为拖拽接口定义了多个拖拽事件：

拖拽元素到另一个元素身上，除了监听被拖拽元素是否为拖拽状态之外，也要监听目标元素是否已接收被拖拽元素的这个过程。

#### 被拖拽元素应用事件

| 事件        | 应用   | 描述                                                         |
| ----------- | ------ | ------------------------------------------------------------ |
| ondrag      | script | 当元素在被拖动的过程中时【未释放鼠标】**持续触发**           |
| ondragend   | script | 当用户结束拖动元素时触发，表现为**用户释放鼠标**             |
| ondragstart | script | 当元素开始被拖动时触发，表现为**用户点击，按住并开始移动鼠标** |



#### 目标元素应用事件

| 事件        | 应用   | 描述                                                         |
| ----------- | ------ | ------------------------------------------------------------ |
| ondragover  | script | 当被拖拽元素拖拽至**目标区域当中停留**时触发                 |
| ondragenter | script | 当被拖拽元素拖拽**进入至目标区域**时触发                     |
| ondragleave | script | 当被拖拽元素离开目标区域时触发，**并没有将被拖拽元素放入至目标区域中** |
| ondrop      | script | 当被拖拽元素拖拽至目标区域，**用户松开鼠标，拖拽结束**时触发。                      注意：浏览器默认行为不允许元素被拖拽，所以此事件在被触发时要通过e.preventDefault() 来阻止浏览器的默认行为，让元素能够进行拖拽并且接收被拖拽的元素到当前目标元素区域中。 |

#### 案例：

```html
<div id="this">
	<p draggable="true">被拖拽元素</p>
</div>
<div id="this" class="Angle"></div>
<script>
	window.onload = function (){
		var div1 = document.querySelector("#this")
		var p = document.querySelector("p")
		var div2 = document.querySelector(".Angle")
				
		/*被拖拽元素应用拖拽事件，监测其被拖拽过程*/
		p.ondragstart = function (){
			console.log("开始被拖拽...")
		}
		p.ondragend = function (){
			console.log("结束被拖拽...")
		}
		p.ondragleave  = function (){
			console.log("我被拖出了自己的位置外...")
		}
		p.ondrag = function (){
			console.log("正在被拖拽中...")
		}
				
		/*目标元素应用事件，监测是否有元素拖拽到本身区域中*/
		div2.ondragenter = function (){
			console.log("有元素被拖拽到我这里...")
		}
		div2.ondragover = function (e){
			console.log("有元素被拖拽到我这里，但没有放下...")
			e.preventDefault()
            //核心语句，在被拖拽元素被放下的时候，需要及时组织浏览器不能拖拽元素的默认行为
		}
		div2.ondragleave = function (){
			console.log("被拖拽的元素离开了我这里的可视区域....")
		}
		div2.ondrop = function (){
			this.appendChild(p)
			console.log("我接收了一个被拖过来的元素....")
		}
                
		/*第二个目标元素..*/
		div1.ondragover = function (e){
			console.log("有元素被拖拽到我这里，但没有放下...")
			e.preventDefault()
		}
				
		div1.ondrop = function (){
			this.appendChild(p)
			console.log("我接收了一个被拖过来的元素....")
		}	
	}
</script>
```

​	通过以上案例可以发现，如果以上面的形式来为页面上的每个元素都设置拖拽事件，每个元素一个事件集，这样代码太过哝余。

这时候要借助拖拽事件的DragEvent事件对象来改善：

### DragEvent 拖拽事件对象

此事件对象是HTML 5 中拖拽事件的专属事件对象，其除了拥有原始JS事件对象的属性之外，还为拖拽动作新增了一些属性，例如：

#### e.target

作用：触发当前拖拽事件的 HTML 元素。

#### e.dataTransfer

作用：拖拽对象用来传递数据的媒介。用于保存拖拽过程中的数据。

- 同时也提供了一些方法用于在拖拽元素和目标元素之间共享数据。 

##### .setData(type,data);

参数：

- type： 要存储的数据的数据类型，一般为 text/html，text/url-list

- data：要存储的数据

作用：

当发生拖拽事件时，通过此方法在当前触发的DragEvent事件对象中存储键值对数据。

语法：

```javascript
e.dataTransfer.setData("text/html",e.target.id);
//将当前触发事件的DOM元素的id以text/html格式 存储到此事件对象当中
```

##### .getData(type-name);

参数：

- type-name： setData(type,data);中的键

作用：

当发生拖拽事件时，可以通过此方法获取到setData(type,data);方法中存储的数据，通过键通过其数据值。

**注意：e.dataTransfer.getData(type-name);只能在document.ondrop事件中获取setData() 函数存储的数据。**

语法：

```javascript
document.ondrop = function (e){
	e.dataTransfer().getData("text/html");
}
//取出当前触发的拖拽事件过程中存储的以text/html 为数据类型的数据值。
```

`注意：触发一次，可存储一次，以当前触发事件过程为一次单位	`

​	这时候可以使用 document 对象 代表触发拖拽事件的触发者，这相当于是给整个页面都绑定了拖拽事件，之后可以使用 Event事件对象的 target 属性，`e.target : 返回触发事件的DOM元素本身。`

​	通过e.target 属性找到触发事件的DOM元素，针对其做出一些逻辑处理。这样只需要给document定义一次拖拽事件即可，在其之内的所有子元素都对拖拽事件有效。

​	而为了在不建立全局变量，影响全局执行环境的条件下，可以使用 `e.dataTransfer.setData(type,data);`

函数来存储DOM元素的数据类型以及其id名/class名，而后在处理目标元素的时候通过`e.dataTransfer().getData(type)`根据存储的键来获取到存储的指定DOM元素的id名/class名。

注意：

> 使用document来为整个HTML文档绑定拖拽事件，那么就会产生类似于事件冒泡的情况 : 仅限于
> document.ondragover 经过目标元素 
> document.ondragenter 进入目标元素 
> document.ondragleave  移动被拖拽元素.
>
> 	这些事件的共同特性：
> 	伴随着拖拽元素移动的时候会经过父级元素一直到<html> 最终父级【就好像是层级，从子元素一直到父元素，子元素想要脱离父元素必须经过父元素】，当这些父级被被拖拽元素移动到的时候都会触发以上三个事件。
> 	 并且以上情况，不能通过e.stopPropagation() 阻止事件冒泡 来解决。

##### .clearData(type)

作用：删除指定 `type`  键的数据。

##### .setDragImage(picpath,x,y)

作用：用于在拖拽过程中，修改鼠标指针的样式类型。

```javascript
e.dataTransfer.setDragImage(new Image('./img/icon.png'),0,0);
```

##### .files

作用：用于存储**拖拽的文件数据**。一般应用于拖拽图片上传。

#### 示例

```html
<div id="this">
	<p draggable="true" id="pEvent">被拖拽元素</p>
</div>
<div id="this" class="Angle"></div>
<div id="this" class="Angle2"></div>
<script>
	window.onload = function (){
		document.ondragstart = function (e){
			e.dataTransfer.setData("text/html",e.target.id)
			e.target.parentNode.style.borderWidth = "5px"
		}
		document.ondragend = function (e){
			e.target.parentNode.style.borderWidth = "1px"
		}
		document.ondragleave  = function (e){
	//注意：由document触发的ondragleave 事件会随着元素的移动经过哪个元素，哪个元素就会触发此事件
					
		}
		document.ondrag = function (e){
					
		}
				
		/*目标元素应用事件，监测是否有元素拖拽到本身区域中*/
		document.ondragenter = function (e){
		}
		document.ondragover = function (e){
			e.preventDefault()
            //核心语句，在被拖拽元素被放下的时候，需要及时组织浏览器不能拖拽元素的默认行为
		}
		document.ondragleave = function (e){
		}
		document.ondrop = function (e){
					e.target.appendChild(document.getElementById(e.dataTransfer.getData("text/html")))
            /*等用于document.getElementById("pEvent")*/
            
		console.log(e.dataTransfer.getData("text/html"))//输出DOM元素的id：pEvent
		}
	}
</script>
```

### 拖拽图片上传

> index.html:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>拖拽文件上传</title>
    <link rel="stylesheet" href="./index.css">
</head>
<body>
    <div class="main">
        <div class="drag-area">
            拖拽文件到此处
        </div>
        <button onclick="uploadImg()">上传</button>

        <ul class="allow-img-list"></ul>
    </div>
    <script src="./index.js"></script>
</body>
</html>
```

> index.js:

```javascript
//目标容器
var dragArea = document.querySelector('.drag-area');
var allowImgList = document.querySelector('.allow-img-list'); //图片显示列表
var allowImgs = []; //传入后端的图片数组数据
var fileSize = 1024 * 1024; //传入的图片大小限制

//元素进入
dragArea.addEventListener('dragenter', (ev) => {
    dragArea.style.border = '2px dashed blue';
    dragArea.style.color = 'blue';
});

dragArea.addEventListener('dragleave', (ev) => {
    dragArea.style.border = '2px dashed #ccc';
    dragArea.style.color = '#ccc';
});

//元素停留
dragArea.addEventListener('dragover', (ev) => {
    ev.preventDefault();
});

//拖拽结束
dragArea.addEventListener('drop', (ev) => {
    //当从外部拖拽图片到浏览器时，浏览器默认会直接打开图片显示，
    //所以当拖拽结束，用户释放鼠标时，阻止浏览器的默认行为，做出其他处理
    ev.preventDefault();

    //获取图片数据，ev.dataTransfer: 用于存储拖拽事件中发生的数据，包括外部拖入的图片
    //files: 存储外部拖入的文件数据，以数组形式存储
    let files = ev.dataTransfer.files;
    transferToBase64(files);
    //注意：ev.dataTransfer 中数据的获取是异步的，所以在拿取 files 文件列表后，对其的遍历不可使用 forEach ，需要用 for 循环。
});

function transferToBase64(files) {
    //获取图片的 Base64 格式数据，需要用到 FileReader 的 readAsDataUrl() 
    let reader = null;
    for (let i = 0; i < files.length; i++) {
        reader = new FileReader();
        /*
        reader.readAsText : 读取纯文本数据
        reader.readAsBinaryString : 读取二进制数据
        reader.readAsDataURL : 读取图片，并将其转换为 base64 格式的字符串数据
        */
        reader.readAsDataURL(files[i]); //异步操作
        //由于 readAsDatURL 是异步操作，所以需要 onload 同步监听读取图片转换的过程，并做出处理
        reader.onload = (e)=> {
            //e : 监听对象
            //e.target : reader 读取转换的图片文件数据对象
            //e.target.result : reader 转换后的图片 Base64 字符串数据
            let result = e.target.result;

            //判断图片数据大小是否超过限制 ： base64 字符串的长度就是图片二进制数据的大小
            if(result.length > fileSize){
                return;
            }

            //判断存储图片 base64 数据的数组列表中是否含有该拖入的图片，如果有代表重复拖入图片
            if(allowImgs.includes(result)){
                alert('请上传不超过 1m 大小的图片');
                return;
            }

            let li = `
                <li>
                    <img src="${result}" alt=""/>
                    <span class="close">x</span>
                </li>
            `
            allowImgList.innerHTML += li;
            allowImgs.push(result);
        }
    }

    //删除图片操作
    delImg();
}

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

//上传文件操作
function uploadImg(){
    console.log(allowImgs);
    allowImgs = [];
    allowImgList.querySelectorAll('li').forEach(li => li.remove());
}
```



## 地理定位接口【H5】

预知本事何从，参照官方接口...<http://lbsyun.baidu.com/> 

步骤：

1、选择具体项目功能，将买来的密钥填入代码文件即可使用。

如：

使用<script> 标签引入百度地图插件

```html
<script src="http://api.map.baidu.com/api?v=2.0&ak=您的密钥"></script>
```

2、创建地图容器元素

```html
<div id="map"></div>
<script>
	var map = new BMap.Map("map",{minZoom:4,maxZoom:8})
    //在HTML 页面上创建地图实例，并设置其最大/最小等级
</script>
```

### 百度地图基础API

网址：<http://lbsyun.baidu.com/jsdemo.htm#a1_2> 

#### 地图初始化配置：

​	map.setCurrentCity("北京"); 设置地图默认显示的城市。必须值

​	map.enableScrollWheelZoom(true);     //开启鼠标滚轮缩放

​	**map.centerAndZoom("上海",15);      // 初始化地图,用城市名设置地图中心点**

​	map.panTo(new BMap.Point(113.262232,23.154345));   //两秒后移动到指定Point位置，BMap.Point创建一个新的位置对象

​	map.setZoom(14);  //设置地图的缩放级别，最大19，最小0

​	map.disableDragging();     //禁止拖拽

​	map.enableDragging();   //开启拖拽

​	map.setMaxZoom() //设置地图最大缩放级别

​	map.setMinZoom() //设置地图最小缩放级别

​	new BMap.Map("allmap", {enableMapClick:true});//构造底图时，关闭底图可点功能

```javascript
var b = new BMap.Bounds(new BMap.Point(116.027143, 39.772348),new BMap.Point(116.832025, 40.126349));	
BMapLib.AreaRestriction.setBounds(map, b);//设置两点间的距离，当地图拖拽出此距离时会自动弹回
```

​	map.getBounds();   //获取可视区域

​		map.getBounds().getSouthWest();   //可视区域左下角

​		map.getBounds().getNorthEast();   //可视区域右上角

#### 地图控件配置：

**地图容器的控件都是通过map.addControl() 函数添加，通过map.removeControl() 删除。**

##### 缩放控件

缩放控件type有四种类型:

```javascript
*   BMAP_NAVIGATION_CONTROL_SMALL：仅包含平移和缩放按钮；

	BMAP_NAVIGATION_CONTROL_PAN:仅包含平移按钮；

	BMAP_NAVIGATION_CONTROL_ZOOM：仅包含缩放按钮
```

​	new BMap.ScaleControl({anchor: BMAP_ANCHOR_TOP_LEFT});// 左上角，添加比例尺

​	new BMap.NavigationControl();  //左上角，添加默认缩放平移控件

​	new BMap.NavigationControl({anchor: BMAP_ANCHOR_TOP_RIGHT, type: BMAP_NAVIGATION_CONTROL_SMALL}); //右上角，仅包含平移和缩放按钮



##### 缩略图控件

```javascript
// 百度地图API功能
	var map = new BMap.Map("allmap");
	map.centerAndZoom(new BMap.Point(116.404, 39.915), 11);

	var mapType1 = new BMap.MapTypeControl(
		{
			mapTypes: [BMAP_NORMAL_MAP,BMAP_HYBRID_MAP],
			anchor: BMAP_ANCHOR_TOP_LEFT
		}
	);

	var overView = new BMap.OverviewMapControl();
	var overViewOpen = new BMap.OverviewMapControl({isOpen:true, anchor: BMAP_ANCHOR_BOTTOM_RIGHT});
	//添加地图类型和缩略图
	function add_control(){
		map.addControl(mapType1);          //2D图，混合图
		map.addControl(overView);          //添加默认缩略地图控件
		map.addControl(overViewOpen);      //右下角，打开
	}
	//移除地图类型和缩略图
	function delete_control(){
		map.removeControl(mapType1);   //移除2D图，混合图
		map.removeControl(overView);
		map.removeControl(overViewOpen);
	}
```

##### 定位控件

```javascript
// 百度地图API功能
  var map = new BMap.Map("allmap");
  map.centerAndZoom(new BMap.Point(116.404, 39.915), 11);
  // 添加带有定位的导航控件
  var navigationControl = new BMap.NavigationControl({
    // 靠左上角位置
    anchor: BMAP_ANCHOR_TOP_LEFT,
    // LARGE类型
    type: BMAP_NAVIGATION_CONTROL_LARGE,
    // 启用显示定位
    enableGeolocation: true
  });
  map.addControl(navigationControl);
  // 添加定位控件
  var geolocationControl = new BMap.GeolocationControl();
  geolocationControl.addEventListener("locationSuccess", function(e){
    // 定位成功事件
    var address = '';
    address += e.addressComponent.province;
    address += e.addressComponent.city;
    address += e.addressComponent.district;
    address += e.addressComponent.street;
    address += e.addressComponent.streetNumber;
    alert("当前定位地址为：" + address);
  });
  geolocationControl.addEventListener("locationError",function(e){
    // 定位失败事件
    alert(e.message);
  });
  map.addControl(geolocationControl);
```

##### 城市列表控件

```javascript
var mp = new BMap.Map("allmap");
var point = new BMap.Point(116.404, 39.915);
mp.centerAndZoom(point, 14);
mp.enableScrollWheelZoom();
mp.enableInertialDragging();

mp.enableContinuousZoom();

var size = new BMap.Size(10, 20);
mp.addControl(new BMap.CityListControl({
    anchor: BMAP_ANCHOR_TOP_LEFT,
    offset: size,
    // 切换城市之间事件
    // onChangeBefore: function(){
    //    alert('before');
    // },
    // 切换城市之后事件
    // onChangeAfter:function(){
    //   alert('after');
    // }
}));
```

#### 地理位置

```javascript
var location = new BMap.Geolocation()//创建地理位置对象【会触发浏览器询问用户是否获取地理位置的提示警告】
location.getCurrentPosition(function (r){
	console.log(r.point)//【一旦同意会获取到当前 用户 的所在位置】
	bmap.centerAndZoom(new BMap.Point(r.point.lng, r.point.lat), 5)
})
```

#### 事件

##### 拖拽移动事件

显示用户拖动地图后地图中心的经纬度信息 

```javascript
var map = new BMap.Map("container")    
map.centerAndZoom(new BMap.Point(116.404, 39.915), 11);    
map.addEventListener("dragend", function(){    
    var center = map.getCenter()    
    alert("地图中心点变更为：" + center.lng + ", " + center.lat)    
})
```

##### 鼠标缩放事件

监听函数中this会指向触发该事件的DOM元素。 

如下示例，通过this得到地图缩放后的级别： 

```javascript
var map = new BMap.Map("container");    
map.centerAndZoom(new BMap.Point(116.404, 39.915), 11);    
map.addEventListener("zoomend", function(){    
    alert("地图缩放至：" + this.getZoom() + "级");    
});
```

##### 事件参数e

在标准的DOM事件模型中（DOM Level 2 Events），监听函数会得到一个事件对象e，在e中可以获取有关该事件的信息。同时在监听函数中this会指向触发该事件的DOM元素。

百度地图API的事件模型与此类似，在事件监听函数中传递事件对象e，每个e参数至少包含事件类型（type）和触发该事件的对象（target）。

API还保证函数内的this指向触发（同时也是绑定）事件的API对象。



```javascript
通过参数e得到点击的经纬度坐标：
var map = new BMap.Map("container");    
map.centerAndZoom(new BMap.Point(116.404, 39.915), 11);    
map.addEventListener("click", function(e){    
    alert(e.point.lng + ", " + e.point.lat)
    //当前地图初始化中心点位置的经纬度
})
```



## Web存储接口【H5】

随着页面元素内容的增加，功能越来越丰富，在页面上所产生的用户数据也越来越多，有一些必要的用户隐私数据需要缓存在当前浏览器页面上。而在早期的时候，使用Cookie来存储这些产生的数据，但是由于Cookie存储的容量只有4K左右，并且获取Cookie中存储的数据的方式比较繁琐，所以在HTML 5 之后出现了 Web存储概念的接口方案。

HTML 5 为浏览器的window对象接口，新增了**sessionStorage** 子对象，在页面中可以使用此对象来完成对用户数据的存储与获取功能：

### sessionStorage 对象

作用：**用来存储/获取用户在页面上产生的一些隐私数据到浏览器进程的临时缓存中**

此对象存储的容量为5MB左右。

语法：

```javascript
window.sessionSrotage
```

特性：

​	1、使用sessionStorage 对象存储的数据是缓存在当前打开的页面内存中，并不是存储在浏览器进程的总内存中。

​	2、存储的数据生命周期为页面作用域，一旦页面关闭，存储的数据会自动清除。

原理如图：

![](h5-media\QQ截图20190315153738.png)



### localStorage 对象

作用：**用来存储/获取用户在页面上产生的一些隐私数据到本地硬盘上**

此对象存储的容量为20MB左右。

语法：

```javascript
window.localStorage 
```

特性：

​	1、使用localStorage  对象存储的数据是存储在本地的硬盘上，并不会随着页面或者浏览器的关闭而清除数据。而这也意味着，如果开启了多个同一页面，其中一个页面删除了存储的数据，那么其他页面中的相同数据也会被清空。【原因：这是因为数据上存储在硬盘上的，硬盘的数据唯一，共享】

​	2、存储的数据生命周期为**永久**，localStorage  对象的数据存储在硬盘上，意味着除非手动清除，否则存储在硬盘上的数据将永久生效。

​	3、在加载页面的时候，localStorage对象还会读取浏览器所在的硬盘文件上存储的一些本地数据

### 区别与共同点：

- 存储数据：
  - sessionStorage 对象 将数据存储在页面子进程中的临时缓存中。
  -  localStorage  对象将数据永久存储在本地硬盘中。
- 数据的生命周期：
  - sessionStorage 对象存储的数据一旦页面关闭，数据即清除。
  -  localStorage  对象存储的数据生命周期永久，除非手动清除否则永久生效。

共同点：

- sessionStorage 对象 / localStorage  对象存储的数据所属都为当前用户打开的浏览器本身进程所在的内存/硬盘中，所以不同浏览器之间，数据不共享。

  

### 共同函数

sessionStorage 对象 / localStorage  对象 存储/获取与删除数据的方式主要通过以下函数来完成：

##### setItem(key,value)

作用：	**以键值对的形式存储用户所输入的数据。**

语法：

```javascript
window.sessionStorage.setItem("username",name)
window.localStorage.setItem("username",name)
```

特性：

**如果使用此方法往同一个键中存储了多个value值，那么后面的value值会覆盖前面的value值**

`使用此方法存储的用户隐私数据可在浏览器的Application栏中查看。`

如图：

![](h5-media\QQ截图20190315155251.png)

##### getItem(key)

作用：**通过给定的key键值获取以setItem(key,,value)方法存储在当前页面上的用户隐私数据值**

语法：

```javascript
window.sessionStorage.getItem("username")
window.localStorage.getItem("username")
```

特性：

如果给定的key值错误，则返回null值

##### removeItem(key)

作用： **通过给定key值，删除指定已存储在当前页面上的用户隐私数据。如果key值错误，不会报错但也不会删除此键的数据值。**

语法：

```javascript
window.sessionStorage.removeItem("username")
window.localStorage.removeItem("username")
```

##### clear()

作用：**清空所有在当前页面上存储的用户隐私数据键值对**

```javascript
window.sessionStorage.clear()
window.localStorage.clear()
```

案例：

```javascript
<input type="text" id="username"/><br />
<button id="Putname">设置数据</button>
<button id="getName">获取数据</button>
<button id="removeName">删除数据</button>
<button id="clearName">清空数据</button>
<script>
	window.onload = function (){
		/*设置数据*/
		document.querySelector("#Putname").onclick = function (){
			var username  = document.querySelector("#username").value
             //在浏览器所分配的缓存中存储数据
			window.sessionStorage.setItem("username",username)
            //在浏览器所在的本地硬盘文件上存储数据
            window.localStorage.setItem("username",username)
		}
			
		/*获取数据*/
		document.querySelector("#getName").onclick = function (){
            //获取存储在浏览器所分配的缓存的数据
			var name = window.sessionStorage.getItem("username")
            
             //获取存储在浏览器所处硬盘位置上的数据
            var localname = window.localStorage.getItem("username")
			alert(name)
            alert(localname)
		}
				
		/*删除数据*/
		document.querySelector("#removeName").onclick = function (){
            //手动清除在浏览器缓存中存储的数据
			window.sessionStorage.removeItem("username")
            
            //手动清除在浏览器所在硬盘上存储的数据
            window.localStorage.removeItem("username")
		}
				
		/*清空数据*/
		document.querySelector("#clearName").onclick = function (){
            //清空浏览器所在缓存上存储的数据
			window.sessionStorage.clear()
            //清空浏览器所在硬盘上存储的数据
            window.localStorage.clear()
		}
	}
</script>
```



## 应用程序缓存接口【H5】

​	在早期，用户使用浏览器浏览一些页面，浏览器会对一些必要的页面缓存到本地上，使得页面访问速度加快，但是浏览器默认的**缓存机制是整个页面的内容要么都缓存，要么都不缓存**。这就导致了 选择性问题，如果只想缓存页面上的某个资源，例如：图片，这就无法行通。所以，在HTML 5  之后，出现了应用程序缓存接口的概念方案。

#### 概念

通过创建 cache manifest 文件，轻松创建对应的Web离线缓存版本，此文件的**本质其实就是一个文本文档**。

在此文本文档当中指定一些要缓存的页面URL路径或其中的图片资源URL路径，存储在本地中，当浏览器打开了页面对应的URL地址，会首先访问本地缓存的对应页面应用或者其页面应用当中的某些资源，如图片。这样，就算网络断开，用户打开此页面的时候，也能看到一些图片等资源的显示，而不是404。

#### 优势

创建cache manifest 文件缓存页面文档资源：

- 可以配置想要缓存的资源。例如：只缓存图片，视频等资源
- 网络断开时Web应用页面仍然可用。页面还能显示缓存的图片，视频等资源
- 在本地上读取缓存的资源，提升访问速度，增强用户体验。
- 减少对服务端的页面请求，减轻了服务端的压力。不需要再向服务端请求各种图片，视频等耗量大的资源，直接读取本地缓存的资源。



### Cache Manifest 基础

Cache Manifest 也叫 缓存清单文件，指的是此清单文件中存储的都是要进行缓存的指定页面资源的URL地址字符串。通过读取此缓存清单文件，获取到对应的资源URL地址，来实现引用本地缓存页面资源的功能。

##### manifest属性

语法：

```html
<html manifest="Cache Manifest 文件URL地址，建议以appcache为后缀名">
...
</html>
```

**manifest 文件的建议扩展名为 appcache 。**

如需对某个Web页面启用Web应用程序缓存，那么首先在HTML文档的<html> 标签上，定义 **manifest属性，并指定 Cache Manifest文件的本地位置。**

如：

```html
<!DOCTYPE HTML>

<html manifest="demo.appcache">
...
</html>
```

`每个定义了 manifest 属性的Web页面都会在被用户访问时自动缓存到用户的本地主机上。如果未指定 manifest属性，则页面不会被缓存【除非在 Cache Manifest 文件中直接指定了该页面】。`



#### Manifest 文件

##### 概念：

​	manifest 文件本质上是一个简单的文本文件，它告知浏览器被缓存的内容【以及不缓存的内容】，当浏览器读取此文件时会知道哪些页面被缓存到了用户的本地主机上，之后就直接读取本地缓存的页面显示在浏览器即可。

在作用上类似于配置文件，主要用于配置当前HTML文档中需要缓存的资源。

每个HTML文档单独有一个 Manifest 文件，代表其中需要缓存的资源。

**所有主流浏览器均支持应用程序缓存，除了 Internet Explorer。** 

##### 书写规范

​	manifest文件的编写分为三部分：

- ​	**CACHE MANIFEST  	-  表示manifest文件的开始 【必需在第一行，告知浏览器是个manifest文件】**
	 ​	CACHE 要缓存的页面都在此标题下编写。在此标题下列出的页面文件在首次加载【用户第一次访问】后进行缓存
  - 子属性：*  代表所有文件都需要被缓存
		 ​	NETWORK 	-在此标题下列出的文件需要与服务端连接，且不会被缓存
		 ​	FALLBACK	- 在此标题下列出的文件规定当页面无法访问时的回退页，【例如：404页面】
  - 子属性： /   代表所有文件中，找不到文件资源的都使用配置的指定资源替代。
  - 【 # 】：   注释处



##### 注意点

​	使用manifest 文件缓存的HTML文档部分资源会永久缓存直到以下情况才会更新缓存：	

用户清除浏览器缓存，导致缓存清单列表中缓存的资源被清除

manifest文件被修改，导致已缓存或准备需要缓存的资源无法找到，导致浏览器需要重新依据当前HTML文档中给定的资源URL路径重新向服务端请求、

由程序来更新manifest文件中的缓存清单列表内容

-    1.自动更新：浏览器除了在第一次访问 Web 应用时缓存资源外，只会在 cache manifest 文件本身发生变化（即使是注释变化）时更新缓存。而 cache manifest 中的资源文件发生变化并不会触发更新。

-  2.手动更新：开发者也可以使用 window.applicationCache 的接口更新缓存。方法是检测 window.applicationCache.status 的值，如果是 UPDATEREADY，那么可以调用 window.applicationCache.update() 更新缓存。示范代码如下。

  ```javascript
  if (window.applicationCache.status == window.applicationCache.UPDATEREADY) ｛
          window.applicationCache.update(); 
  ｝
  ```

- 在有时候有可能主机无法识别以 .appcache 为后缀名的文件，导致此文件读取不成功，缓存资源失败。

  - 这时候就需要在服务端上通过**IIS 互联网信息服务** 为 manifest 配置 manifest文件 所需的正确 MIME 类型，即 **"text/apche-manifest"** 。例如：在 windows 系统的 inetngr  组件程序 中配置对应的MIME类型。

  - 在电脑设置完MIME类型之后，如果Web项目处于Tomcat服务器下，就需要在Tomcat 服务器的conf 目录下的 web.xml 中添加 manifest 文件专属的MIME 类型。内容如下：

  - ```html
     <mime-mapping>
         <extension>manifest</extension>
         <mime-type>text/cache-manifest</mime-type>
     </mime-mapping>
     ```

##### 案例

HTML 文档

```html
<!DOCTYPE html>
<html>
	<head manifest="demo.appcache">
		<meta charset="UTF-8">
		<title>应用程序缓存接口</title>
	</head>
	<body>
		<img src="../JS练习/images/shirt_1.jpg" />
		<img src="../JS练习/images/shirt_2.jpg" />
		<img src="../JS练习/images/shirt_3.jpg" />
		<img src="../JS练习/images/shirt_4.jpg" />
	</body>
</html>

```



manifest 缓存清单文件

```php
CACHE MANIFEST

# CACHE MANIFEST 代表文件的开始，必须是整个文件的第一句，作用：告知浏览器这是个Manifest文件

#需要被缓存的资源，CHCHE关键字下指定的资源URL会在当前HTML文档被用户首次加载访问时缓存到用户本机主机上
CACHE:

#以下图片资源会被缓存到用户本地主机上
../JS练习/images/shirt_1.jpg
../JS练习/images/shirt_2.jpg


# 不需要被缓存的资源。NETWORK关键字下指定的资源URL，不会被缓存，在加载HTML文档时需要重新向服务端请求
NETWORK:

#以下资源不会被缓存
../JS练习/images/shirt_3.jpg

# 当HTML文档中的某些资源请求失败时，可以指定某些资源来替换显示在页面上，加强用户体验。
FALLBACK:

# 如果shirt_4.jpg 图片请求失败，那么就使用shirt_4_big.jpg来替换显示在页面上
../JS练习/images/shirt_4.jpg  ../JS练习/images/shirt_4_big.jpg

```

在应用中，如果资源的获取方式为 (form me) 表示是从浏览器的缓存中获取的资源，并没有进行本地缓存。而如果为( form disk cache ) 表示资源是从本地磁盘上获取的，这样才是成功的将资源进行本地缓存了，当浏览器访问这些资源时，直接从本地磁盘的缓存中获取。

如图：



未本地缓存

![QQ截图20190315191710](h5-media\QQ截图20190315191710.png)



已本地缓存

![](h5-media\QQ截图20190315192354.png)



##### 简单理解

​	其实使用Cache Manifest 文件来配置HTML文档的缓存资源，其实就是为每个HTML文档创建一个专属的配置表，此配置表中编写的是当前HTML文档中要缓存到用户本地主机上的资源，书写内容为待缓存资源的URL地址，用户通过浏览器访问此HTML文档时，浏览器读取到<html> 标签时，发现有个 manifest 属性，浏览器就得知这个HTML文档的某些资源在用户本地主机上是有缓存的，就会按照此属性给定的缓存清单文件URL地址，读取文件内容中的给定的已缓存的资源URL地址，通过给定的资源URL地址找到并直接引用此缓存直接加载在浏览器上显示给用户，不需要向服务端访问这些资源，其他没有配置的资源照常向服务端请求。



## 全局 事件/属性

### 元素全局属性

HTML的全局属性，适用于所有元素，并且能对其进行产生一些功能。

| 属性名                                                       | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| accesskey                                                    | 规定激活元素的快捷键。【以ASCII码为准】                      |
| class| 规定元素的一个或多个类名（引用样式表中的类）。               |
|contenteditable | 规定元素内容是否可编辑。**H5新特性**                         |
| contextmenu | 规定元素的上下文菜单。上下文菜单在用户点击元素时显示。**H5新特性**【禁用右键菜单】 |
| data-* | 用于存储页面或应用程序的自定义属性数据。**H5新特性**         |
| dir | 规定元素中内容的文本方向。取值：left right top bottom        |
| draggable | 规定元素是否可拖动。 取值： true/false       **H5新特性**    |
| dropzone | 规定在拖动被拖动数据时是否进行复制、移动或链接。 取值：true/false    **H5新特性** |
| hidden | 规定元素是否隐藏或不再相关。       **H5新特性**              |
| id    | 规定元素的唯一 id。                                          |
| lang | 规定元素内容的语言。 取值：en等...                           |
| spellcheck | 规定是否对元素进行拼写和语法检查。取值：true/false          **H5新特性** |
| style | 规定元素的行内 CSS 样式。                                    |
| tabindex | 规定元素的 tab 键次序。                                      |
| title | 规定有关元素的额外信息。取值：字符                           |
| translate | 规定是否应该翻译元素内容。 取值：true/false             **H5新特性** |

##### data-* 自定义属性

HTML 5 新增了data-* 属性，可以为标签自定义一个属性键值对，后期可以依靠此自定义属性来查找到想要的DOM元素。

命名规范：

- data- 开头
- data-后必须有一个以上字符，多个单词使用 -  连接
- 名称应该都是用小写，不要包含任何的大写字母
- 名称中不可包含特殊符号
- 名称中不可使用纯数字

示例：

```html
语法：
<p data-school-name =  "itcast">
    传智播客
</p>
```

取值：使用dataset("dataname")函数

参数：dataname -- 自定义属性名，使用JavaScript 通过此自定义属性名来获取到自定义属性值

**注意：在取值的时候，传入dataset() 函数的名称参数，只需要data - 后面的字符名称，并且必须以骆驼命名法连接来合法取值。**

```javascript
window.onload = function (){
	var dataname = document.querySelector("p").dataset["schoolName"];//school-name
	console.log(dataname) // itcast
}
```



### window 事件属性

针对于window对象触发的事件【应用于**<.body>** 标签中】

| 属性                                                         | 值         | 描述                                             |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------ |
| [onafterprint](http://www.w3school.com.cn/tags/event_onafterprint.asp) | script-url | 文档打印之后运行的脚本。                         |
| [onbeforeprint](http://www.w3school.com.cn/tags/event_onbeforeprint.asp) | script-url | 文档打印之前运行的脚本。                         |
| onbeforeunload                                               | script-url | 文档卸载之前运行的脚本。                         |
| onerror                                                      | script-url | 在错误发生时运行的脚本。                         |
| onhaschange                                                  | script-url | 当文档已改变时运行的脚本。                       |
| [onload](http://www.w3school.com.cn/tags/event_onload.asp)   | script-url | 页面结束加载之后触发。                           |
| onmessage                                                    | script-url | 在消息被触发时运行的脚本。                       |
| onoffline                                                    | script-url | 当文档离线【网络断开】时运行的脚本。             |
| ononline                                                     | script-url | 当文档上线【网络连通】时运行的脚本。             |
| onpagehide                                                   | script-url | 当窗口隐藏时运行的脚本。                         |
| onpageshow                                                   | script-url | 当窗口成为可见时运行的脚本。                     |
| onpopstate                                                   | script-url | 当窗口历史记录改变时运行的脚本。                 |
| onredo                                                       | script-url | 当文档执行撤销（redo）时运行的脚本。             |
| [onresize](http://www.w3school.com.cn/tags/event_onresize.asp) | script-url | 当浏览器窗口被调整大小时触发。                   |
| onstorage                                                    | script-url | 在 Web Storage 区域更新后运行的脚本。            |
| onundo                                                       | script-url | 在文档执行 undo 时运行的脚本。                   |
| [onunload](http://www.w3school.com.cn/tags/event_onunload.asp) | script-url | 一旦页面已下载时触发（或者浏览器窗口已被关闭）。 |

#### 网络状态改变事件【H5】

##### ononline 网络在线事件

此事件在电脑网络正常，页面打开时触发。

```javascript
语法: window.addEventListener("online")
```

##### onoffline 网络离线事件

此事件是在电脑网络断开时触发。

```javascript
语法: window.addEventListener("offline")
```

一般使用以上两个网络状态事件在真实开发中都是会做一些逻辑处理，比如：网络断开时页面提示用户。

代码示例：

```html
<dialog open="open" style="">哦豁，网络断开了!!!</dialog>
<script>
	window.onload = function (){
		//注意要加入onload事件，才能对页面加载时进行网络事件的触发
		document.body.ononline = function (){//网络连接时触发此事件
			document.querySelector("dialog").style.display ="none"
		}
		document.body.onoffline = function (){//网络断开时触发此事件
			document.querySelector("dialog").style.display = "block"
		}
	}
</script>
```



### Keyboard 【键盘】事件

| 属性                                                         | 值     | 描述                   |
| ------------------------------------------------------------ | ------ | ---------------------- |
| [onkeydown](http://www.w3school.com.cn/tags/event_onkeydown.asp) | script | 在用户按下按键时触发。 |
| [onkeypress](http://www.w3school.com.cn/tags/event_onkeypress.asp) | script | 在用户敲击按钮时触发。 |
| [onkeyup](http://www.w3school.com.cn/tags/event_onkeyup.asp) | script | 当用户释放按键时触发。 |

### Mouse 【鼠标】事件

由鼠标或类似用户动作触发的事件：

| 属性                                                         | 值     | 描述                               |
| ------------------------------------------------------------ | ------ | ---------------------------------- |
| [onclick](http://www.w3school.com.cn/tags/event_onclick.asp) | script | 元素上发生鼠标点击时触发。         |
| [ondblclick](http://www.w3school.com.cn/tags/event_ondblclick.asp) | script | 元素上发生鼠标双击时触发。         |
| [onmousedown](http://www.w3school.com.cn/tags/event_onmousedown.asp) | script | 当元素上按下鼠标按钮时触发。       |
| [onmousemove](http://www.w3school.com.cn/tags/event_onmousemove.asp) | script | 当鼠标指针移动到元素上时触发。     |
| [onmouseout](http://www.w3school.com.cn/tags/event_onmouseout.asp) | script | 当鼠标指针移出元素时触发。         |
| [onmouseover](http://www.w3school.com.cn/tags/event_onmouseover.asp) | script | 当鼠标指针移动到元素上时触发。     |
| [onmouseup](http://www.w3school.com.cn/tags/event_onmouseup.asp) | script | 当在元素上释放鼠标按钮时触发。     |
| onmousewheel                                                 | script | 当鼠标滚轮正在被滚动时运行的脚本。 |
| onscroll                                                     | script | 当元素滚动条被滚动时运行的脚本。   |

## SPA单页面应用

​	在传统的HTML页面跳转到另一个页面的时候，都是通过向服务器重新发送一个http请求，从服务器当中取得相应的网页资源再返回给客户端，在此过程当中，就会造成一定的资源消耗，网页跳转效率会比较低。

​	对于大限量带宽的PC端来说此损耗差别不是很大，但是对于移动端来说，此过程中的消耗就会导致在手机端进行跳转页面的时候出现卡顿的情况，而为了解决移动端此问题，出现了SPA(Single Page App)单页面原理思想。

SPA单页面的原理：

​	其实SPA单页面实现的原理就是将每个网页视为一个个单独的div，使用div层封装网页资源，然后对其多个封装了网页资源的div设置相应的统一类样式，此类样式当中的属性就是设置div的显示模式，当用户访问了某个div下的网页的时候，就将此div的类样式设置为其显示的类样式，其他用户没有指定访问的页面div就被隐藏，依次类推。这是只需要第一个用户访问此SPA单页面的时候，会一次性将所有的本网站下的所有子网页都一并解析出来并存储到手机端浏览器缓存当中，只要当用户选择点击了某个子网页所在的div，其就会显示。

​	原理如：

![](h5-media/QQ截图20181120210835.png)

# Title

## Title

### Title

#### Title

##### Title

###### Title

`Javascript`

> Hello `Javascript`

| 标题     | 标题         | 标题 |
| -------- | ------------ | ---- |
| **内容** | 内容         | 内容 |
| **内容** | `javascriot` |      |

*Hello World*

```typescript
import { ref } from 'vue';

const a = ref();
```



```javascript
window.onload = function (){
	var dataname = document.querySelector("p").dataset["schoolName"];//school-name
	console.log(dataname) // itcast
}
```

> [!NOTE] 
>
> d等我
