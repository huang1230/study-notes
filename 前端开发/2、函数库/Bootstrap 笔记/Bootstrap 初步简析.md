## Bootstrap 初步简析

​	Bootstrap 是HTML 5 规范中最主流的一款组件工具【框架】。

​	它是由Twitter 公司的两名技术人员开发出的一个基于 HTML，CSS，JavaScript 的开源框架。此框架可用于快速的构建基于 PC 以及 移动端设备的Web 页面需求。

​	2010年6月，Twitter 内部工程师经历多个方案之后，最终bootstrap 被确定下来，于2011年8月发布。经过长时间的迭代升级，由最初的CSS驱动项目发展成为内置许多JavaScript插件和字符图标的多功能 Web 前端的开源框架。【也就是说bootstrap工具库中内置许多Web 页面开发根据用户需求而认定的字符图标以及JS插件使用】

​	Bootstrap 最重要的部分就是它的**响应式布局**，通过这种布局可以一个页面同时兼容PC 端，PAD端以及移动端的页面访问，页面可根据用户的终端设备分辨率而自动缩放页面的内容分辨率从而达到适应用户设备的显示。【在以前，一个页面会为了 不同的终端而建立其不同的页面】



## Bootstrap 特点

Bootstrap 之所以非常流行，得益于它的许多功能以及特点。如下：

- 跨设备，跨浏览器
  - 它可以兼容所有现代浏览器，包括IE9以下。
- 响应式布局
  - 不但可以支持PC端的各种分辨率的显示，还支持移动端PAD，手机等屏幕的响应式切换。
- 提供全面的组件
  - Bootstrap 提供了实用性很强的组件，包括：导航，标签，工具条，按钮等一系列的组件，方便开发者调用。
- 内置jQuery 插件
  - Bootstrap 也提供了很多jQuery插件，方便开发者实现Web中各种常规特效。
- 支持HTML 5 ，CSS3 
  - HTML 语义化标签【多媒体标签..】，CSS3 属性都有很好的支持性
- 支持 LESS 动态样式
  - LESS 使用变量，嵌套，操作混合编码，编写更快，更灵活的CSS属性。它与Bootstrap可以有很好的配合。

## Bootstrap 目录结构

Bootstrap 中文官网下载地址：<https://v3.bootcss.com/> 

下载解压完之后，结构如下：

![](bootstrap-media\20190411111212.png)

主要分为三大目录：CSS，JS，fonts【字体图标】

1、CSS目录中，有四个CSS后缀的文件，其中包含 min 字样的为压缩版本，一般使用这个；不包含min 字样属于未压缩版本。而map后缀的为CSS源码映射表，在一些特定的浏览器工具中使用。

2、JS目录包含三个文件，压缩与未压缩的JS文件以及 npm.js  此JS文件用于引入其他需要的JS文件

3、fonts 目录包含了不同后缀的字体文件。

在使用Bootstrap 时首先引入其Bootstrap.css/Bootstrap.js 以及jquery文件。

```html
<link rel="stylesheet" href="css/bootstrap.css" />
<script type="text/javascript" src="../jQuery/jquery-1.9.1.min.js" ></script>
<script src="js/bootstrap.js"></script>
```

或者使用CDN 库

```html
<!-- 新 Bootstrap 核心 CSS 文件 -->
<link href="https://cdn.staticfile.org/twitter-bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet">

<!-- 最新的 Bootstrap 核心 JavaScript 文件 -->
<script src="https://cdn.staticfile.org/twitter-bootstrap/3.3.7/js/bootstrap.min.js"></script>
```



# 全局CSS 样式

Bootstrap 中基于Web开发的一些共性需求，经过多个方案之后，统一确定了在网页开发当中，最常用标准的标签的一些CSS规范，并将其全部收集至Bootstrap工具库中，方便开发者调用，在这些被重构了样式的标签中，基本上一被使用就会被bootstrap.css 进行样式修改。

#### Normalize.CSS 【重置样式】

重置样式【Reset CSS】指的为了让页面中的样式在所有浏览器上保持一致，所以划分一块CSS 区域首先对一些标签进行样式修订，并被修改了样式的标签都适用它。

但是由于Bootstrap 已经在源码中引入了 Normalize.css 的重置样式，所以没必要再引入此CSS文件。

## 排版样式

#### 页面主体<.body>

Bootstrap 将全局 font-size 样式统一设置为 14px ,line-height 行高设置为1.42857【即20px】，颜色被设置为 #333；

如：Bootstrap 在bootstrap.css 文件中对body进行了初始化定义，为其添加了自认为合理的CSS样式属性以便于开发者能够简洁的编写代码而实现一些常规特效。

![](bootstrap-media\QQ截图20190411145512.png)

#### 段落元素 <.p>

<.p> 段落元素被设置等于1/2 行高【10px】

##### 重构样式：

**lead  表示 段落突出**

代码示例：

创建包含段落突出的文本

```html
<p class="lead">Bootstrap 框架 </p>
<p>Bootstrap 框架 </p>
```

效果：

![](bootstrap-media\QQ截图20190411145555.png)



#### 标题<.h1>~<.h6>

Bootstrap  分别对标题元素<.h1>~<.h6> 进行了CSS样式的重构。

代码示例：

```html
<p>Bootstrap 框架 </p>
<h1>Bootstrap 框架</h1>
<h2>Bootstrap 框架</h2>
<h3>Bootstrap 框架</h3>
<h4>Bootstrap 框架</h4>
<h5>Bootstrap 框架</h5>
<h6>Bootstrap 框架</h6>
<span class="h1">Bootstrap 框架</span>
```

同时，如果想要让某个行级元素拥有类似于<.h1>~<.h6> 的样式，可以通过普通内联元素定义，**class=(h1~h6)** 来实现相同的功能，如:  <span class = "h1">Bootstrap 框架</span>

效果：

![](bootstrap-media\QQ截图20190411150735.png)

##### 副标题元素<.small>

在标题元素<.h1>~<.h6>当中可以使用<.small> 标签作为副标题进行嵌套，同时，bootstrap 对<.small> 标签的文本颜色设置为#777，行高为1，粗度为400。

而且，在h1~h3 中的small 元素大小只占父元素的65%，那么通过计算，h1~h3下的small元素分别为23.4px,	19.5px,15.6px。h4~h6 下的small元素大小只占父元素的75%，分别为13.5px,10.5px,9px。

代码示例

```html
		<p>Bootstrap <small>框架</small> </p>
		<h1>Bootstrap <small>框架</small></h1>
		<h2>Bootstrap <small>框架</small></h2>
		<h3>Bootstrap <small>框架</small></h3>
		<h4>Bootstrap <small>框架</small></h4>
		<h5>Bootstrap <small>框架</small></h5>
		<h6>Bootstrap <small>框架</small></h6>
```

效果：

![](bootstrap-media\QQ截图20190411151721.png)

#### 内联文本元素

##### 标记文本<.mark>

<.mark>Bootstrap 框架</mark>

也可以通过为元素添加**.mark  类样式**来实现与<,mark>标签相同的功能

语法：

```html
<p>Bootstrap <mark>框架</mark></p>
<p>Bootstrap <span class="mark">框架</span></p>
```

效果：

![](bootstrap-media\QQ截图20190411154646.png)

##### 各种加线条的文本 

- <del>Bootstrap 框架</del>  删除的文本 
- <s>Bootstrap 框架</s> 无用的文本 
- <ins>Bootstrap 框架</ins> 插入的文本
-  <.u>Bootstrap 框架</u> 效果同上，下划线文本

##### 各种强调的文本 

- <small>Bootstrap 框架</small> 标准字号的 85% 
- <strong>Bootstrap 框架</strong> 加粗 700 
- <em>Bootstrap 框架</em>  倾斜

##### 设置文本对齐

- <p class="text-left">Bootstrap 框架</p> 居左 
- <p class="text-center">Bootstrap 框架</p> 居中 
- <p class="text-right">Bootstrap 框架</p> 居右 
- <p class="text-justify">Bootstrap 框架</p> 两端对齐，支持度不佳 
- <p class="text-nowrap">Bootstrap 框架</p> 不换行

##### 设置大小写 

- <p class="text-lowercase">Bootstrap 框架</p>  小写 
- <p class="text-uppercase">Bootstrap 框架</p>  大写 
- <p class="text-capitalize">Bootstrap 框架</p>  首字母大写

##### 缩略语

<abbr class="initialism">Bootstrap 框架</abbr> 

Bootstrap 并没有对addr标签做出样式重构，但是专门为其定制了一个initialism类样式，此类样式会将abbr元素中 内容转换为大写形式。text-transform:uppercase;

效果：

![](bootstrap-media\QQ截图20190411155344.png)

##### 地址文本

Bootstrap 设置地址标签，将其**去掉了倾斜**，设置了行高，底部 20px 。

语法：

```html
<address> 
    <strong>Twitter, Inc.</strong><br>
    795 Folsom Ave, Suite 600<br>
    San Francisco, CA 94107<br> 
    <abbr title="Phone">P:</abbr> (123) 456-7890
</address>
```

##### 引用文本

默认样式引用，增加了做边线，设定了字体大小以及内外边距。

同时可以使用.blockquote-reverse  .pull-right  两个类样式来设定<blockquote> 标签的位置取反

语法：

```html
<blockquote>Bootstrap 框架</blockquote>
<blockquote class="blockquote-reverse">Bootstrap 框架</blockquote>
```

效果：

![](bootstrap-media\QQ截图20190411160725.png)

##### 列表排版

Bootstrap 并没有对 <ul><li> 元素进行重构，但是却为其储备了一些样式用于重构。

重构样式：

- **.list-unstyled :  移除默认样式**
- **.list-inline:  将li元素设置成内联元素【inline-block】**

语法：

```html
<ul class="list-unstyled list-inline"> 
	<li>Bootstrap 框架</li> 
	<li>Bootstrap 框架</li> 
	<li>Bootstrap 框架</li> 
	<li>Bootstrap 框架</li> 
	<li>Bootstrap 框架</li> 
</ul>
```

效果：

![](bootstrap-media\QQ截图20190411161153.png)



水平排列描述列表<dl>

重构样式：
**.dl-horizontal : 将dt 与 dd 元素内联在一行**

语法：

```html
<dl class="dl-horizontal"> 
	<dt>Bootstrap</dt> 
	<dd>Bootstrap 提供了一些常规设计好的页面排版的样式供开发者使用。</dd>
</dl>
```

##### 代码 

内联代码

使用code元素包含一些文本内容，那么Bootstrap 会将这些内容视为代码，并将其重构样式。

语法：

```html
<code>&lt;section&gt;</code>
```

效果：

![](bootstrap-media\QQ截图20190411161452.png)

用户输入

Bootstrap 对 <kbd> 元素进行了样式重构，只要是其中的内容都会将其改变样式。

语法：

```html
press <kbd>ctrl + ,</kbd>
```

效果：

![](bootstrap-media\QQ截图20190411161720.png)

代码块

Bootstrap 对<pre> 元素进行了样式重构，在其中的内容会以容器的形式进行显示。

语法：

```html
<pre>&lt;p&gt;Please input...&lt;/p&gt;</pre>
```

效果：

![](bootstrap-media\QQ截图20190411161805.png)

## 表格与按钮

Bootstrap 为 table 表格以及button 按钮标签进行了样式重构，并设定了一些类样式，方便开发者为其自定义设置样式。

### table 表格

#### 重构样式

##### 表格样式

| 类样式名          | 描述                                                         |
| ----------------- | ------------------------------------------------------------ |
| .table            | 定义一个基本的表格样式                                       |
| .table-bordered   | 表格出现边框                                                 |
| .table-condensed  | 缩小表格中行之间的间距大小                                   |
| .table-hover      | 当鼠标悬停在表格中<tbody>下的某行时，某行出现背景色          |
| .table-responsive | 为表格的父元素设置响应式，当屏幕宽度小于768px 时，表格出现边框 |
| .table-striped    | 表格的行与行之间的间隔行出现背景色                           |

注意：以上所有的类样式都是基于有.table 类样式的前提下，所以首先得为表格设置 .table 类样式。

语法：

```html
<body class="table-responsive ">//作用于表格的父元素
    
<table class="table table-bordered table-condensed table-hover table-striped">
```



##### 行样式

适用于 <tr> 标签，可单独为行进行一些样式修改。

语法：

```html
<tr class="success">
```

| 类样式名 | 描述                                        |
| -------- | ------------------------------------------- |
| active   | 鼠标悬停在行或单元格上                      |
| success  | 表示成功选择某行的动作【行背景色为 green】  |
| info     | 表示普通的信息提示动作【行背景色为 blue】   |
| warning  | 表示警告或用户注意信息【行背景色为 orange】 |
| danger   | 表示危险或负面影响的动作【行背景色为 red】  |
| sr-only  | 隐藏当前行                                  |

代码示例：

```html
<body class="table-responsive ">
		<!--
			table 定义一个基本的表格样式
			table-bordered : 表格出现边框
			table-condensed : 缩小表格中行之间的间距大小
			table-hover : 当鼠标悬停在表格中某行时，某行出现背景色
			table-responsive: 为表格的父元素设置响应式，当屏幕宽度小于768px 时，表格出现边框
			table-striped: 表格的行与行之间的间隔行出现背景色
		-->
		<table class="table table-bordered table-condensed table-hover table-striped">
			<thead>
				<tr>
					<th>编号</th>
					<th>姓名</th>
					<th>年龄</th>
					<th>性别</th>
				</tr>
			</thead>
			
			<tbody>
				<tr class="warning">
					<td>1</td>
					<td>Alan</td>
					<td>19</td>
					<td>男</td>
				</tr>
				<tr>
					<td>2</td>
					<td>Alex</td>
					<td>23</td>
					<td>男</td>
				</tr>
				<tr>
					<td>3</td>
					<td>Bruce</td>
					<td>22</td>
					<td>男</td>
				</tr>
			</tbody>
		</table>
	</body>
```

效果：

![](bootstrap-media\QQ截图20190411164904.png)

### 按钮

Bootstrap 为按钮类型的标签设置的重构样式适用于大部分标签。

除了button 元素本身之外，其他元素可通过此类样式**.btn  将元素转换为按钮形状。**

可抓换为按钮的元素：

- <.a href="###" class="btn btn-default">Link</a> 
- <.button class="btn btn-default">Button</button>
-  <.input type="button" class="btn btn-default" value="input">

注意事项： 

- (1).针对组件的注意事项 虽然按钮类可以应用到 <a> 和 <button> 元素上，但是，导航和导航条组件只支持 <button> 元素。
-  (2).链接被作为按钮使用时的注意事项 如果 <a> 元素被作为按钮使用 -- 并用于在当前页面触发某些功能 -- 而不是用于 链接其他页面或链接当前页面中的其他部分，那么，务必为其设置 role="button" 属性。
-  (3).跨浏览器展现 
	 ​	我们总结的最佳实践是：强烈建议尽可能使用 <button> 元素来获得在各个浏览器上 获得相匹配的绘制效果。 另外，我们还发现了 Firefox < 3.0 版本的浏览器上出现的一个 bug，其表现是：阻止我们为基于 <input> 元素所创建的按钮设置 line-height 属性，这就导致在 Firefox 浏览器上不能完全和其他按钮保持一致的高度。

#### 重构样式

##### 提示信息类

以下类样式作用在元素身上时，只会以改变元素的背景色来告诉用户相关信息。

语法：

```html
<button class="btn btn-default btn-info">
  Bootstrap
</button>
```

样式表：

| 类样式名    | 描述                   |
| ----------- | ---------------------- |
| bth-default | 默认样式               |
| btn-success | 表示成功动作           |
| btn-info    | 表示一般的信息         |
| btn-warning | 表示警告信息           |
| btn-danger  | 表示危险信息           |
| btn-primary | 将元素设置为首选项样式 |
| btn-link    | 将元素设置为链接样式   |

代码示例：

```html
<a class="btn btn-default">默认按钮</a>
<input type="button" value="成功样式"  class="btn btn-success"/>
<button class="btn btn-info">一般信息</button>
<button class="btn btn-warning">警告信息</button>
<button class="btn btn-danger">危险信息</button>
<button class="btn btn-link">链接</button>
<button class="btn btn-primary">首选项</button>
```

效果：

![](bootstrap-media\QQ截图20190411171005.png)

##### 尺寸大小

以下类样式是Bootstrap 为 按钮元素专门设置大小宽高的类样式。

语法：

```html
<button class="btn btn-lg">
    Bootstrap
</button>
```

**普通按钮 默认为中型大小。**

样式表

| 类样式名 | 描述                     |
| -------- | ------------------------ |
| btn-lg   | 将按钮元素设置为最大尺寸 |
| btn-sm   | 将按钮元素设置为较小尺寸 |
| btn-xs   | 将按钮元素设置为最小尺寸 |

代码示例：

```html
<button class="btn btn-lg">大型按钮</button>
<button class="btn ">默认大小</button>
<button class="btn btn-sm">比较小</button>
<button class="btn btn-xs">超级小</button>
```

效果：

![](bootstrap-media\QQ截图20190411171824.png)

##### 状态类

激活状态

**.active : 将按钮元素设置为正在按下的状态。**

语法：

```html
<button class="btn active">
    Bootstrap
</button>
```



禁用状态

**.disabled : 将按钮元素禁用【颜色变灰】**

语法：

```html
<button class="btn disabled">
    Bootstrap 
</button>
```

效果：

![](bootstrap-media\QQ截图20190411172312.png)

##### 块级按钮

.btn-block ： 将行级按钮元素设置为块级元素，占满一行内容。

语法：

```html
<button class="btn btn-block">Bootstrap</button>
```

效果：

![](bootstrap-media\QQ截图20190411172541.png)



## 表单

Bootstrap 对于表单以及其子元素控件的重构比较多，会很方便的开发表单的样式。而input元素的所有type类型基本上都支持这些重构样式。

#### 重构样式

##### 基本格式

.form-group：单独定义一个div容器，包含一个/多个控件并视为一组，使用此div容器以及.form-group 类样式与其他组隔开

.form-control : 将子控件转换为块级元素，占满一行。

代码示例：

```html
<form class="form-group">
	<!--每个控件视为一组-->
	<div class="form-group">
		<label>邮箱地址</label>
		<input  class="form-control" type="email"  placeholder="请输入您的邮箱地址"/>
	</div>
			
	<div class="form-group">
		<label>密码</label>
		<input type="password" class="form-control" placeholder="请输入您的密码"/>
	</div>
</form>
```

效果：
![](bootstrap-media\QQ截图20190411175910.png)

##### 内联表单 

.form-inline ： 让表单左对齐浮动起来，所有的子元素都居于一行，呈现出inline-block的内联块结构。

语法：

```html
<form class="form-inline">
    
</form>
```

注意：当屏幕小于768px时，表单会恢复原本样式。

效果：

​	![](bootstrap-media\QQ截图20190411180408.png)

##### 表单合组

此重构样式针对的是 input 类型的输入控件，可根据输入的类型来设定 input 输入控件元素的类型并将其合并在一起表示为一个输入组。此输入组主要的目的就是用于提高用户体验。

组合样式：

- 父容器：input-group
  - ​	子容器：input-group-addon 
  	 ​	输入控件：form-control
  	 ​	子容器：input-group-addon 

语法：

```html
<div class="input-group"><!--表示一个输入组的组成-->
    <div class="input-group-addon"> ￥ </div> <!--表示前面的字符图标-->
    <input type="number" class="form-control"/>  <!--输入控件-->
    <div class="input-group-addon"> .00</div> <!--表示后面的字符图标-->
</div>
```

效果：

![](bootstrap-media\QQ截图20190411181505.png)

##### 水平排列

让表单内的元素水平排列

基本格式：

```html
<form class="form-horizontal"> 
    <div class="form-group"> 
        <label class="col-sm-2 control-label">电子邮件</label> 此元素占据大约10/2的部分
        <div class="col-sm-10"> 
           <input type="email" class="form-control" placeholder="请输 入您的电子邮件"> 
            此元素占据当前行最后剩余的部分
        </div> 
    </div>
</form> 
```

​	Bootstrap定义了form-horizontal 类样式属性作用于<form> 元素身上，目的是为了，通过子元素设定 control-label 类样式表示为与父元素的样式同步【也就是说只要父元素设置了form-horizontal 类样式，某个子元素设定了 control-label 类样式，那么此子元素的类样式就会随着父元素的类样式改变而改变】，并且每个元素通过栅格系统【col-sm】 来设定在当前行中，每个子元素所占的位置大小。

效果：

![](bootstrap-media\QQ截图20190411184234.png)

##### 设置下拉列表

.form-control：设置下拉列表为块级元素以及圆角边距等..

语法：

```html
<select class="form-control">
	<option>1</option>
	<option>2</option>
	<option>3</option>
	<option>4</option>
</select>
```

效果：

![](bootstrap-media\QQ截图20190411185226.png)

##### 单选框/复选框

设置复选框组，在一行显示

.checkbox ： 作用于div父容器，如：<div class="checkbox">  此类样式以及div父容器下的input:checkbox 总体视为一个复选框组。

.disabled：将元素设置为禁用元素

语法：

```html
<div class="checkbox"><!--此一行视为一个复选框组-->
    
	<label> 
        <!--注意：需要使用label标签将复选框控件包含，因为label标签会将其中的内容视为一个整体。-->
		<input type="checkbox" value="Alan" />Alan
	</label>
    
	<label>
		<input type="checkbox" value="Alan" />BUCuse
	</label>
    
    <label>
		<input type="checkbox disabled" value="Alan" />已禁用
	</label>
    
    <div class="radio"> 各自一行
        <label>
       	 	<input type="radio" value="Eli" />Eli
        <label>
    </div>
         
</div>
```

效果：

![](bootstrap-media\QQ截图20190411190655.png)

内联选框

.checkbox-inline：设置选框元素在一行显示

语法：

```html
<div class="checkbox" >
	<label class="checkbox-inline">
		<input type="checkbox" value="Alan" />Alan
	</label>
				
	<label class="checkbox-inline">
		<input type="checkbox" value="Alan" />Alan
	</label>
</div>

```

##### 校验状态

Bootstrap规定表单中的某些元素，在某些动作成功完成之后【例如：校验电子邮箱成功】，可以为当前输入控件显示不同特效以表示不同的状态。

样式表

| 类样式名    | 描述     |
| ----------- | -------- |
| has-error   | 错误状态 |
| has-success | 成功状态 |
| has-warning | 警告状态 |

语法：

```html
<div class="form-group has-success">
	<label class="control-label">
		密码
	<input type="text" class="form-control" placeholder="请输入您的密码" value="成功"/>
	</label>
</div>
		
<div class="form-group has-error">
	<label class="control-label">随着父元素的样式改变而改变
		密码
	<input type="text" class="form-control" placeholder="请输入您的密码" value="失败"/>
	</label>
</div>
		
<div class="form-group has-warning">
	<label class="control-label">
		密码
	<input type="text" class="form-control" placeholder="请输入您的密码" value="警告"/>
	</label>
</div>
```

效果：

![](bootstrap-media\QQ截图20190411205346.png)

##### 额外添加字符图标

作用：文本框右侧内置字符图标

- .glyphicon：表示子元素要添加字符图标
  - 状态：这些状态会自动生成相对应的字符图标显示，如：glyphicon-ok:成功状态是一个 √
    - glyphicon-ok:成功状态
    - glyphicon-warning-sign：警告状态
    - glyphicon-remove：错误状态
    - .....等等
- form-control-feedback：表示字符图标要绝对定位到当前页面上【此类样式也可以使子元素与父元素同步CSS样式】
- .hasfeedback：作用于父元素身上。表示子绝父相，定义了form-control-feedback属性的字符图标会绝对定位，所以需要此属性给父元素一个相对定位，让字符图标定位到父元素身上。

语法：

```html
<div class="form-group has-success has-feedback">
	<label>密码</label>
	<input type="text" class="form-control " placeholder="请输入您的密码"/>
	<span class="glyphicon glyphicon-ok form-control-feedback"></span>
</div>
```

效果：

![](bootstrap-media\QQ截图20190411210941.png)

##### 设置尺寸

.input-lg：设置当前input元素为最大尺寸

.input-sm：设置当前input元素为最小尺寸

注：默认为中等尺寸

语法：

```html
<input type="button" class="btn btn-default input-lg" value="最大 "/>
<input type="button" class="btn btn-default" value="默认中等"/>
<input type="button" class="btn btn-default input-sm" value="最小"/>
```

效果：

![](bootstrap-media\QQ截图20190411191511.png)



## 图片

Bootstrap为图片类型的元素准备的重构样式主要有以下几种：

- .img-rounded：为图片添加圆角边框
- .img-circle：根据图片的宽高设定图片为椭圆~圆的形状
- .img-thumbnail：为图片元素添加边框以及圆角
- .img-responsive：为图片元素添加响应式，图片会随着随着屏幕的缩放而缩放

语法：

```html
<img src="../html/collection2.jpg" class="img-rounded" />
<img src="../html/collection2.jpg" class="img-circle" />
<img src="../html/collection2.jpg" class="img-thumbnail" />
<img src="../html/collection2.jpg" class="img-responsive"/>
```

# 栅格系统【重点】

Bootstrap 为Web开发提供了一套响应式，移动设备优先的流式栅格系统。主要运用了HTML/CSS3的视口技术：

【<meta name="viewport" content="width=device-width,use-scalable=no,initial-scale=1.0"/>  用于设置屏幕和设备等宽以及是否运行用户缩放等问题】，以及Bootstrap 自带的流式栅格布局方式来完成一个网页的响应式布局开发。

### 布局容器

Bootstrap 使用的布局方式主要有两种：固定宽度/100%宽度。这些布局方式都需要为页面内容添加一个div父容器，并根据布局方式给定父容器相应的类样式来完成对应的布局。

##### 响应式固定宽度布局：

给定页面内容一个.container父容器。

**此布局方式就是将此容器中的内容限制在1200px宽度 以内。**

语法：

```html
<div class="container">
    ...页面内容
</div>
```

此div容器会产生一个15px的margin以及padding边距，使得父容器看起来像是水平居中在页面中心，内容看起来像是容器内部水平居中，并且它不会随着页面的缩放而适应屏幕宽高。

效果：

![](bootstrap-media\QQ截图20190414133854.png)

##### 100%宽度流式布局：

给定页面内容一个.container-fluid 父容器。

语法：

```html
<div class="container-fluid">
   ...页面内容
</div>
```

**此div容器不管页面如何缩放，宽度永远是占满100%的空间。**

**注意：由于 padding 等 属性的原因，这两种容器类不能相互嵌套。只能各自放置。** 

### 工作原理

Bootstrap 的栅格系统将整个页面以行【row】与列【col】的方式进行布局，在页面中，栅格系统规定一行的内容最多分为12列，超出12列的内容会以换行显示，并且增加当前行父容器的高度以适应内容。

如图：

![](bootstrap-media\QQ截图20190414134216.png)

工作要点如下：

- “行（row）”必须包含在 .container （固定宽度）或 .container-fluid （100% 宽度）中，以便为其赋予合适的排列（aligment）和内补（padding）。 
- 通过“行（row）”在水平方向创建一组“列（column）”。 
- 你的内容应当放置于“列（column）”内，并且，只有“列（column）”可以作为 行（row）”的直接子元素。 
- 类似 .row 和 .col-xs-4 这种预定义的类，可以用来快速创建栅格布局。 Bootstrap 源码中定义的 mixin 也可以用来创建语义化的布局。 
- 通过为“列（column）”设置 padding 属性，从而创建列与列之间的间隔（gutter）。
  通过为 .row 元素设置负值 margin 从而抵消掉为 .container 元素设置的 padding， 也就间接为“行（row）”所包含的“列（column）”抵消掉了 padding。
-  负值的 margin 就是下面的示例为什么是向外突出的原因。在栅格列中的内容排成 一行。
-  栅格系统中的列是通过指定 1 到 12 的值来表示其跨越的范围。例如，三个等宽的列 可以使用三个 .col-xs-4 来创建。 
- 如果一“行（row）”中包含了的“列（column）”大于 12，多余的“列（column）” 所在的元素将被作为一个整体另起一行排列。 
- 栅格类适用于与屏幕宽度大于或等于分界点大小的设备 ， 并且针对小屏幕设备覆 盖栅格类。 因此，在元素上应用任何 .col-md-* 栅格类适用于与屏幕宽度大于或等于分 界点大小的设备 ，并且针对小屏幕设备覆盖栅格类。因此，在元素上应用任何 .col-lg-* 不存在， 也影响大屏幕设备。

**注意：此布局系统，即使两个.container容器不在一个区域内，但是如果一个.containe容器中有剩余空间，可能会让后面的.container 容器中的列元素内容进行补充。**

如图：

![](bootstrap-media\QQ截图20190414145800.png)

#### 行列布局

Bootstrap 通过给元素添加类样式的方式来创建常用的栅格布局方式，以行列布局方式为主。

使用 .row 创建一个响应式行：

```html
<div class="container"> 
    <div class="row"> ... </div>
</div>
```

使用 .col-md-* 创建相应的列元素。【只能在 .row 行元素下才能有行列布局的效果】

```html
//创建最多 12 列的响应式行
<div class="container a" >
    <!--一行12列-->
	<div class="row">
		<div class="col-md-1 a" >1</div>
		<div class="col-md-1 a" >2</div>
		<div class="col-md-1 a" >3</div>
		<div class="col-md-1 a" >4</div>
		<div class="col-md-1 a" >5</div>
		<div class="col-md-1 a" >6</div>
		<div class="col-md-1 a" >7</div>
		<div class="col-md-1 a" >8</div>
		<div class="col-md-1 a" >9</div>
		<div class="col-md-1 a" >10</div>
		<div class="col-md-1 a" >11</div>
		<div class="col-md-1 a" >12</div>
		<div class="col-md-1 a" >13</div>
	</div>
    
   <!--一行五列-->
	<div class="row">
		<div class="col-md-2 a" >1</div>
		<div class="col-md-2 a" >2</div>
		<div class="col-md-2 a" >3</div>
		<div class="col-md-3 a" >4</div>
		<div class="col-md-3 a" >5</div>
	</div>
</div>
```

.col-md-* 类样式以1-12 分别设定列元素的宽度，根据一行最多排列12列的规定，1~12 由大到小，各自占据相应的大小。

注意：列元素默认都会有内容左右两侧会有padding:15px;  的内边距。

Bootstrap.css 源码：

![](bootstrap-media\QQ截图20190414140125.png)



#### 栅格参数

在现实中，由于用户终端设备的屏幕大小不同，而导致分辨率不同，一般分为四种：

- 手机屏幕【<768px】
- 平板小屏幕【>=768px <=992px】 
- 桌面显示器 中等屏幕【>=992ppx  <= 1200px】 
- 大屏幕 大桌面显示器【>=1200px】

针对于用户不同设备现实分辨率的不同会影响页面元素的排列问题，Bootstrap的栅格系统分别为以上四种屏幕的大小而设置了四种列元素的类样式来适应用户的终端设备宽度。

列元素水平排列的样子：

![](bootstrap-media\QQ截图20190414175412.png)

##### .col-xs-*

此类样式针对的是手机屏幕的分辨率，与栅格系统一样，一共可以分为12列， 表示为当用户为手机屏幕时.container 容器的自适应宽度为自动，会默认为总是水平排列。但是设置了此类样式之后可以设定手机屏幕的列元素排列方式，

##### .col-sm-* 

此类样式针对的是小型屏幕【平板】的分辨率，与栅格系统一样，一共可以分为12列， 表示为当用户为平板屏幕时.container 容器的自适应宽度为750px【当小于750px时，列元素会自动水平排列】。但是设置了此类样式之后可以设定平板屏幕的列元素排列方式。

##### .col-md-* 

此类样式针对的是中型屏幕【小桌面显示器】的分辨率，与栅格系统一样，一共可以分为12列， 表示为当用户为小桌面显示器屏幕时.container 容器的自适应宽度为970px【当小于970px时，列元素会自动水平排列】。但是设置了此类样式之后可以设定小桌面显示器屏幕的列元素排列方式。

##### .col-lg-* 

此类样式针对的是大型屏幕【大桌面显示器】的分辨率，与栅格系统一样，一共可以分为12列， 表示为当用户为大桌面显示器屏幕时.container 容器的自适应宽度为1170px【当小于1170px时，列元素会自动水平排列】。但是设置了此类样式之后可以设定大桌面显示器屏幕的列元素排列方式。

栅格参数表【总结】：

![](bootstrap-media\QQ截图20190414145220.png)



建议：一般为了能够让网页适应多个终端设备的分辨率，以上四种类样式都会同时设置给列元素。

##### 案例

```html
<div class="container a">
	<div class="row">
	<!--
	表示为：
	col-xs-6: 当分辨率为手机屏幕时【<=768px】 列元素以每行两列的【12/6=2】形式展示
	col-sm-3: 当分辨率为平板屏幕时【>=768px <=992px】 列元素以每行四列【12/3=4】的形式展示 
	col-md-1: 当分辨率为小桌面屏幕时【>=992px <=1200px】 列元素以每行12列【12/1=12】的形式展示 
	col-lg-1: 当分辨率为小桌面屏幕时【>=1200px】 列元素以每行12列【12/1=12】的形式展示
	 -->
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
		<div class="col-xs-6 col-sm-3 col-md-1 col-lg-1 a">text</div>
	</div>
</div>
```

#### 列偏移

有时候如果不想让一行当中的列元素都占满一行的空间，需要留一点空隙，并且想要让列元素向某个方向偏移，让空隙留到中间，此时就可以通过col-?-offset-* 的类样式来控制。

？：根据列元素的排列方式而定，例如：md【col-md-offset】

*：代表偏移多少个列元素的距离。最大12列，最小1列。

案例：

```html
<div class="container">
    <div class="row">
		<div class="col-md-5 a">ewew</div>
		<div class="col-md-5 col-md-offset-2 a">ewew</div>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414151609.png)

#### 列嵌套

列元素当中也可以嵌套其他列元素，当列元素被嵌套时，可被看做是一个 row 行元素，在其中的嵌套内容，也可以分为12列的模式进行排列。

案例：

```html
<div class="row">
	<div class="col-md-5 a">ewew</div>
	<div class="col-md-7 a"><!--可看做是一行，其中的嵌套内容可以分为12列-->
			<div class="col-md-4 a">eee</div>
			<div class="col-md-4 a">eee</div>
			<div class="col-md-4 a">eee</div>
	</div>
</div>
```



效果：

![](bootstrap-media\QQ截图20190414152037.png)

#### 列换位

当想要将已有的列元素进行换位时，可以通过以下列样式完成：

- col-?-push-* 列元素向左移动
- col-?-pull-*  列元素向右移动



原理：以上两个类样式一般为组合使用，意为一个列元素向右/向左移动多少位。一般直接取用移动方向的列元素占据的位数，意为直接取代移动方向位置处的列元素的位置。

案例：

```html
<div class="row">
	<div class="col-md-7 col-md-push-5 a">左</div>
    <!--直接向右移动5个位，直接取代下面元素的位置-->
	<div class="col-md-5 col-md-pull-7 a">右</div>
    <!--直接向左移动7个位，直接取代上面元素的位置-->
</div>
<!--互相移动对方所占据的位置，以此进行互换位置-->
```

效果：

![](bootstrap-media\QQ截图20190414152617.png)



# 样式辅助类

Bootstrap在布局方面提供了一些细小的辅助样式，用于文字颜色以及背景色设置，显示/关闭图标等等功能。

#### 情景文本颜色

通过设置以下样式，可让文本内容获得更友好的颜色，让用户体验更舒适。

样式表：

| 样式名       | 描述   |
| ------------ | ------ |
| text-muted   | 柔和灰 |
| text-primary | 主要蓝 |
| text-success | 成功绿 |
| text-info    | 信息蓝 |
| text-warning | 警告黄 |
| text-danger  | 危险红 |

案例：

```html
<p class="text-muted"> Bootstr 框架</p>
<p class="text-primary"> Bootstr 框架</p>
<p class="text-success"> Bootstr 框架</p>
<p class="text-info"> Bootstr 框架</p>
<p class="text-warning"> Bootstr 框架</p>
<p class="text-danger"> Bootstr 框架</p>
```

效果：

![](bootstrap-media\QQ截图20190414153642.png)

#### 情景背景色

通过设置以下样式，可让文本内容的背景获得更友好的颜色，让用户体验更舒适。

样式表：

| 样式名     | 描述   |
| ---------- | ------ |
| bg-primary | 主要蓝 |
| bg-success | 成功绿 |
| bg-info    | 信息蓝 |
| bg-warning | 警告黄 |
| bg-danger  | 危险红 |

案例：

```html
<p class="bg-muted"> Bootstr 框架</p>
<p class="bg-primary"> Bootstr 框架</p>
<p class="bg-success"> Bootstr 框架</p>
<p class="bg-info"> Bootstr 框架</p>
<p class="bg-warning"> Bootstr 框架</p>
<p class="bg-danger"> Bootstr 框架</p>
```

效果：

![](bootstrap-media\QQ截图20190414154239.png)

#### 关闭按钮

.close 使用此类样式获取一个关闭按钮

案例：

```html
<button class="close" >&times;</button>
```

#### 倒三角符号

.caret 使用此类样式获取一个倒三角符号

案例：

```html
<span class="caret" ></span>
```

#### 快速浮动

.pull-left : 元素向左浮动【!improtant】

.pull-right : 元素向右浮动【!improtant】

案例：

```html
<span class="pull-left">左</span>
<span class="pull-right">右</span>
```

#### 块级居中

.center-block : 块级元素水平居中。【其实就是margin:x auto;display:block;】

案例：

```html
<div class="center-block">Sublime</div>
```

#### 显示/隐藏

.show : 元素显示

.hidden : 元素隐藏

案例：

```html
<span class="show ">DOM</span>
<span class="hidden ">DOM</span>
```

#### 清除浮动【常用】

.clearfix ： 清除某个浮动区域带来的浮动影响【前面的元素浮动没有实体位置，后面的实体元素会因为流式布局而导致样式往前占据了浮动的元素的位置处，从而导致样式，元素分离】。

注：这个元素可以放在需要清除浮动区域的元素前面。

案例：

```html
<span class="pull-left">左</span><!--浮动了，没有实体位置-->
<span class="clearfix"></span><!--注意：清楚浮动的元素要没有内容-->
<span class="">右</span>
<!--前面的元素浮动没有实体位置，此元素的背景等样式会飘到上面这个元素的位置上。所以可以在中间插一个清楚浮动的元素。-->
```

# 响应式工具

在媒体查询时【终端设备扫描】，针对用户不同终端设备的屏幕大小，有时候需要显示/隐藏部分内容，这时候响应式工具就提供了这种解决方案。

响应式工具根据在给元素预先设定样式，以待在媒体查询时，根据用户的设备而决定是否隐藏/显示部分内容。

### 显示

响应式工具为显示元素提供了以下样式：

- **.visible-xs-* ：在屏幕大小<=768px【手机屏幕】时，元素显示***
- **.visible-sm-*：在屏幕大小>=768px  & <=992px【平板屏幕】时，元素显示**
- **.visible-md-*：在屏幕大小 >=992px & <= 1200px【小桌面屏幕】时，元素显示**
- **.visible-lg-*：在屏幕大小>= 1200px【大桌面屏幕】时，元素显示**

*：  在元素被隐藏之后再次显示时，要根据情况而决定显示以什么类型的元素显示在页面上。

- 取值：
  - block:以块级元素显示
  - inline:以内联行级元素显示
  - inline-block:以内联块级元素显示

### 隐藏

响应式工具为隐藏元素提供了以下样式：

- **.hidden-xs：在屏幕大小<=768px【手机屏幕】时，元素隐藏**
- **.hidden-sm：在屏幕大小>=768px  & <=992px【平板屏幕】，元素隐藏**
- **.hidden-md：在屏幕大小 >=992px & <= 1200px【小桌面屏幕】时，元素隐藏**
- **.hidden-lg：在屏幕大小>= 1200px【大桌面屏幕】时，元素隐藏**

### 总结

![](bootstrap-media\QQ截图20190414161831.png)

### 案例

```html
<div class="visible-lg-block hidden-xs box">大桌面屏幕显示，手机屏幕隐藏</div>
<div class="visible-md-block hidden-xs box">小桌面屏幕显示，手机屏幕隐藏</div>
<div class="visible-sm-inline-block hidden-lg box">平板桌面显示，大桌面屏幕隐藏</div>
<div class="visible-xs-block hidden-md hidden-lg hidden-sm box">仅限于手机屏幕显示</div>
```



# 组件【重点】

Bootstrap 为网页开发提供了一些小组件，专门用于提供网页一些小功能。

### 字符图标组件

Bootstrap 为 开发者免费提供了263种字符图标使用，可以通过参考中文官网的链接查看：

http://v3.bootcss.com/components/#glyphicons

图标如下：
![](bootstrap-media\QQ截图20190414183140.png)

字符图标组件的使用需要到此网站中找到想要的字符图标，并复制下面的class类样式到指定的元素中即可使用。

.glyphicon ： 代表某个元素将是一个字符图标。

一般字符图标使用<i>，<span> 标签来完成创建。也可以结合按钮使用。

举例：

```html
<button class="btn btn-default">
	<i class="glyphicon glyphicon-alert"></i>
</button>
<button class="btn btn-default">
	<span class="glyphicon glyphicon-align-justify"></span>
</button>
```

效果：

![](bootstrap-media\QQ截图20190414183558.png)

### 下拉菜单组件

格式：使用一个div容器包裹一个触发下拉展开的按钮以及ul列表子菜单。

**.dropdown ： 定义一个向下展开的下拉菜单元素。作用于父容器身上。**

**.dropdown-menu：定义子菜单随着父容器的样式改变。作用于子菜单元素身上。**

**data-toggle：Bootstrap 自定义的触发JavaScript脚本的属性。当前取值：dropdown**

基本格式举例：

```html
<div class="dropdown">
	<button class="btn btn-default" data-toggle="dropdown">下拉菜单
		<span class="caret"></span><!--倒三角图形-->
	</button>
	<ul class="dropdown-menu">
		<li><a href="#">首页</a></li>
		<li><a href="#">资讯</a></li>
		<li><a href="#">关于</a></li>
		<li><a href="#">我的</a></li>
	</ul>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414184726.png)



#### 向上的下拉菜单 dropup

.dropup：设置一个向上展开的下拉菜单。

举例：

```html
<div class="dropup">
	<button class="btn btn-default" data-toggle="dropdown">下拉菜单
		<span class="caret"></span><!--倒三角图形-->
	</button>
	<ul class="dropdown-menu">
		<li><a href="#">首页</a></li>
		<li><a href="#">资讯</a></li>
		<li><a href="#">关于</a></li>
		<li><a href="#">我的</a></li>
	</ul>
</div>
```

设置的倒三角元素也会倒置。

#### 子菜单对齐【不常用】

.dropdown-menu-left：设置子菜单居左对齐。【默认】

.dropdown-menu-right：设置子菜单居右对齐。

注意：由于是absolute 定位，所以子菜单会直接在右边显示，不会管父元素在哪里。

举例：

```html
<div class="dropdown">
		<button class="btn btn-default" data-toggle="dropdown">下拉菜单
			<span class="caret"></span><!--倒三角图形-->
		</button>
		<ul class="dropdown-menu dropdown-menu-right">
			<li><a href="#">首页</a></li>
			<li><a href="#">资讯</a></li>
			<li><a href="#">关于</a></li>
			<li><a href="#">我的</a></li>
		</ul>
</div>
```



#### 菜单标题

.dropdown-header：设置子菜单项中的标题元素。作用于菜单项【li】元素身上。

不需要加超链接【因为不点击它】。

举例：

```html
<div class="dropdown">
	<button class="btn btn-default" data-toggle="dropdown">下拉菜单
		<span class="caret"></span><!--倒三角图形-->
	</button>
	<ul class="dropdown-menu">
		<li class="dropdown-header">网站导航</li>
		<li><a href="#">首页</a></li>
		<li><a href="#">资讯</a></li>
		<li><a href="#">关于</a></li>
		<li><a href="#">我的</a></li>
	</ul>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414185752.png)

#### 子菜单分割线

.divider ： 为子菜单项与其他子菜单项之间设置一个分隔线。作用于子菜单项元素【li】身上。

注意：单独使用一个li元素来设置此样式。

举例：

```html
<div class="dropdown">
	<button class="btn btn-default" data-toggle="dropdown">下拉菜单
		<span class="caret"></span><!--倒三角图形-->
	</button>
	<ul class="dropdown-menu">
		<li class="dropdown-header">网站导航</li>
		<li><a href="#">首页</a></li>
		<li><a href="#">资讯</a></li>
		<li><a href="#">关于</a></li>
        <li class="divider"></li><!--分割线-->
		<li><a href="#">我的</a></li>
	</ul>
</div>
```

注意：此属性自带height高度，如果当多个子菜单项元素增加了此属性，有可能会导致下拉菜单组件内容由于宽高外溢的问题奔溃。

效果：

![](bootstrap-media\QQ截图20190414190435.png)

#### 子菜单项禁用

.disabled：让某个子菜单项禁用。

语法：

```html
//设置菜单的禁用项
<li class="disabled"><a href="#">产品</a></li>
```



#### open 默认显示

.open：此属性为.dropdown 属性创建的下拉菜单组件的默认属性，表示默认显示此下拉菜单组件。

语法：

```html
<div class="dropdown open ">
    ...
</div>
```



### 按钮组件

.btn-group ：使用一个div容器，将多个按钮组合并联在一起，形成按钮组，左右侧的子按钮会有圆角。

举例：

```html
<div class="btn-group">
	<button class="btn btn-default">左</button>
	<button class="btn btn-default">中</button>
	<button class="btn btn-default">右</button>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414193843.png)



#### 按钮组大小

.btn-group-* ： 设置当前按钮组的大小，会连带着子按钮元素一起更改大小。

* 【*】 ： 取值
  * lg：大型按钮组
  * md：中型按钮组
  * sm：小型按钮组

#### 按钮组管理器

.btn-toolbar ： 使用一个div 容器包裹由.btn-group 定义的几个按钮组合并在一行，方便管理。

举例：

```html
<div class="btn-toolbar">
	<div class="btn-group">
		<button class="btn btn-default">左</button>
		<button class="btn btn-default">中</button>
		<button class="btn btn-default">右</button>
	</div>
	<div class="btn-group">
		<button class="btn btn-default">左</button>
		<button class="btn btn-default">中</button>
		<button class="btn btn-default">右</button>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415144941.png)

#### 嵌套按钮分组

使用.btn-group 创建的按钮分组中，可以再次使用.btn-group 创建一个按钮分组，其中可以写入一些其他内容。例如：下拉菜单dropdown、

举例：

```html
<div class="btn-group">
	<button class="btn btn-default">左</button>
	<button class="btn btn-default">中</button>
	<button class="btn btn-default">右</button>
	<div class="btn-group"><!--代表下拉菜单的dropdown类样式改成btn-group-->
		<button class=" btn btn-default dropdown-toggle" data-toggle="dropdown">
			<!--dropdown-toggle 改变下拉菜单按钮的圆角以适应按钮组-->
			下拉菜单
			<span class="caret"></span>
		</button>
		<ul class="dropdown-menu">
			<li class="dropdown-header">网站导航</li>
			<li><a href="#">首页</a></li>
			<li><a href="#">资讯</a></li>
			<li class="divider"><a href="#">关于</a></li>
			<li><a href="#">我的</a></li>
		</ul>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415144916.png)

#### 按钮组垂直排列

.btn-group-vertical ： 作用于按钮组的div父容器身上，可使得其下所有子按钮元素都垂直排列。

举例：

```html
<div class="btn-group-vertical">
	<button class="btn btn-default">左</button>
	<button class="btn btn-default">中</button>
	<button class="btn btn-default">右</button>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415145132.png)

#### 按钮组两端对齐

.btn-group-justified：作用于按钮组的div父容器身上。会使得其下**所有子按钮元素以百分比宽度的形式占满一行**

**但是子按钮元素是<a> 标签。**

举例：

```html
<div class="btn-group-justified">
	<a class="btn btn-default">左</a>
	<a class="btn btn-default">中</a>
	<a class="btn btn-default">右</a>
</div>
```

也可以使用<button> 来完成，但是要各自使用一个div.btn-group 来分组，比较麻烦。所以不推荐使用。

举例：

```html
<div class="btn-group-justified">
	<div class="btn-group">
		<button class="btn btn-default">左</button>
	</div>
	<div class="btn-group">
		<button class="btn btn-default">中</button>
	</div>
	<div class="btn-group">
		<button class="btn btn-default">右</button>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415145920.png)

#### 按钮式下拉菜单

按钮式的下拉菜单其实就是将专门定义下拉菜单的div父容器的组件类样式.dropdown 改成 ,btn-group 即可。

也可以将下拉菜单按钮使用另一个按钮元素分离出来，这样箭头图标可以点击，下拉菜单字样也可以点击，相当于是将下拉菜单与箭头图标分离出来形成了两个按钮。并使用.btn-group 分组。

举例：

```html
<div class="container">
	<div class="btn-group open"><!--将div容器的.dropdown 改成 ,btn-group -->
		<button class="btn btn-danger">下拉菜单</button>
		<button class="btn btn-danger dropdown-toggle" data-toggle="dropdown">
			<span class="caret"></span>
		</button>
		<ul class="dropdown-menu">
			<li class="dropdown-header">网站导航</li>
			<li class="active"><a href="#">首页</a></li>
			<li><a href="#">资讯</a></li>
			<li class="divider"></li>
			<li class="disabled"><a href="#">关于</a></li>
			<li><a href="#">我的</a></li>
		</ul>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415151332.png)

注：<!--向上弹出式-->
			<div class="btn-group open dropup">

### input 输入框组件

Bootstrap 对input 输入框元素的组件设定其实就是在input元素前后增加一些文本或者按钮，以增加表单对input控件的功能以及样式扩展。

#### 输入框基本样式

.form-control ：作用于<input> 元素身上。会使<input>元素依靠当前容器以100%宽度，圆角边距等形式展示。

举例：

```html
<div class="container">
	<input type="text" class="form-control" />
</div>
```

效果：

![](bootstrap-media\QQ截图20190415152710.png)

#### 输入框分组

.input-group ：作用于.div父容器身上。使用一个div 父容器将<input>元素包裹，此时在其中的<input>元素就成为了一个input输入框组。

#### 两侧添加文字

.input-group-addon：作用于由.input-group 分组的div容器下的子元素身上。在于<input>元素结合时，会与<input>元素在一行并联显示。

同时，此样式设定的文本元素在<input>上面则为左侧显示，下面则为右侧显示。

举例：

```html
<div class="container">
	<div class="input-group">
		<!--左侧显示-->
		<span class="input-group-addon">$</span>
		<input type="text" class="form-control" />
		<!--右侧显示-->
		<span class="input-group-addon">.00</span>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415152953.png)

#### 两侧添加复选框

在<input>元素两侧添加其他<input> 元素，直接像两侧添加文字一样即可，只不过是将两侧的<input>元素分设到表示添加两侧组件元素的 .input-group-addon 容器下。

举例：

```html
<!--两侧添加其他input 元素，例如：复选框CheckBox-->
<div class="input-group">
	<span class="input-group-addon"><input type="checkbox"/></span>
	<input type="text" class="form-control" />
	<span class="input-group-addon"><input type="range"/></span>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415154622.png)

#### 两侧添加按钮

.input-group-btn：作用于按钮的父容器身上，添加了此类样式的父容器表示要在input-group组中添加一个按钮元素。子元素为button或者其他按钮元素。

举例：

```html
<div class="input-group">
	<input type="text" class="form-control" />
	<span class="input-group-btn">
		<button class="btn btn-danger">提交</button>
	</span>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415155117.png)

#### 两侧添加下拉菜单按钮

在<input >元素两侧添加下拉菜单的按钮样式，只需要将表示下拉菜单的.dropdown 类样式改成 .input-group即可。

举例：

```html
<!--将.dropdown 改成 input-group-->
<div class="input-group"> 
    <span class="input-group-btn"> 
        <button class="btn btn-default dropdown-toggle" data-toggle="dropdown"> 
            下拉菜单 <span class="caret"></span> 
        </button> 
     </span> 
   <ul class="dropdown-menu"> 
       <li class="dropdown-header">网站导航</li> 
       <li><a href="#">首页</a></li> 
       <li><a href="#">资讯</a></li> 
       <li class="divider"><a href="#">产品</a></li> 
       <li class="disabled"><a href="#">关于</a></li> 
    </ul> 
    <input type="text" class="form-control"> 
</div>
```



效果：



#### 设置尺寸

.input-group-*：作用于.input-group 的div父容器身上，以改变当前input组的大小尺寸。默认不写为中大型。

* 取值：
  * .input-group-lg：最大型
  * .input-group-sm:中等
  * .input-group-xs:小型

举例：

```html
<!--大型-->
<div class="input-group input-group-lg">
	<input type="text" class="form-control" />
</div>
<!--默认：中大型-->
<div class="input-group">
	<input type="text" class="form-control" />
</div>
<!--中型-->
<div class="input-group input-group-sm">
	<input type="text" class="form-control" />
</div>
<!--小型-->
<div class="input-group input-group-xs">
	<input type="text" class="form-control" />
</div>
```

效果：

![](bootstrap-media\QQ截图20190415153559.png)





#### 并联输入框组

.form-inline：作用于多个<input>元素身上。可使得多个<input>元素贴在一起，没有边距的并联在一行。

注意：不能和form-control一起使用。

举例：

```html
<div class="input-group">
	<input type="text" class="form-inline"/>
	<input type="text" class="form-inline"/>
	<input type="text" class="form-inline"/>
</div>
```



效果：

![](bootstrap-media\QQ截图20190415155849.png)

### nav 导航组件

Bootstrap 提供了一套导航组件，用于实现Web页面开发的栏目操作、并不是单纯的指一个导航栏，而是各个区域的导航容器元素。

#### 基本样式

.nav ：作用于要变成导航部件的ul/ol父容器身上。直接让列表元素成为一个导航条。**这是所有要创建各种样式的导航元素的基本样式。**

.disabled : 作用于 li 元素身上。表示禁用此元素。

**基本格式：【ul/ol】> li > a** 

举例：

```html
<ul class="nav">
	<li><a href="#">首页</a></li>
	<li class="disabled"><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415162042.png)

#### 并联式导航

.nav-tabs：使用在.nav 父容器上，成为一个类似于标签列表形式的导航栏目。

举例：

```html
<!--并联式导航-->
<ul class="nav nav-tabs">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415162913.png)

##### 并联式导航两端对齐

.nav-tabs-justified : 作用于.nav-tabs容器上，与其同时使用，表示当前导航列表会以当前元素的真实宽高而决定整个导航条的宽高。

```html
<ul class="nav nav-tabs nav-tabs-justified">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```



效果：

![](bootstrap-media\QQ截图20190415164752.png)

#### 胶囊式导航

.nav-pills：使用在.nav 父容器上。

举例：

```html
<!--胶囊式导航-->			
<ul class="nav nav-pills">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415162918.png)

#### 垂直胶囊式导航

.nav-stacked：使用在.nav .nav-pills父容器上。

举例：

```html
<!--垂直胶囊式导航-->
<ul class="nav nav-pills nav-stacked">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415162922.png)

#### 导航两端对齐

.nav-justified ： 作用于导航列表元素的ol/ul 父元素身上。作用了此类样式的导航部件会占满一行空间，其中的子导航栏目会以百分比的形式分别分配空间占据。

举例：

```html
<!--导航两端对齐-->
<ul class="nav nav-pills nav-justified">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415163616.png)

#### 带有下拉菜单的导航

将下拉菜单元素添加到导航列表，其实就是将下拉菜单包裹进 li 元素即可。表示这个li 元素会是一个下拉菜单。

举例：

```html
<!--带有下拉菜单的导航-->
<ul class="nav nav-tabs">
	<li class="active"><a href="#">首页</a></li>
	<li><a href="#">资讯</a></li>
	<li><a href="#">简介</a></li>
	<li class="dropdown">
		<!--将下拉菜单装进li 元素中，这个li元素就是一个下拉菜单。-->
		<a href="#" data-toggle="dropdown">
			下拉菜单
			<span class="caret"></span>
		</a>
		<ul class="dropdown-menu">
			<li class="dropdown-header">网站导航</li>
			<li class="active"><a href="#">上</a></li>
			<li><a href="#">中</a></li>
			<li><a href="#">下</a></li>
			<li class="divider"></li>
			<li><a href="#">111</a></li>
		</ul>
	</li>
	<li><a href="#">关于</a></li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415164636.png)

#### 导航条子组件

导航条是网站中作为导航页头的响应式基础组件。

##### 基本格式

.navbar ： 表示要创建一个导航条。是导航条组件的基本格式。

. navbar-default ： 导航条的默认样式，会为导航条元素增加圆角边距，背景色等样式。

.navbar-brand：导航栏目的产品介绍以及首页链接图标。

举例：

```html
<!--基本样式-->
<nav class="navbar navbar-default">
	我是一个导航条
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415170054.png)

##### 反色调导航条

.navbar ： 设置一个**黑色的导航条**。

举例：

```html
<nav class="navbar navbar-inverse">
	我是一个导航条
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415170314.png)

##### 导航条列表组成

.navbar-header ： 表示一个导航列表的标题部分。

.navbar-nav：作用于.nav 容器身上，表示一个导航条的导航列表。

.navbar-brand：作用于.nav-header容器下的标题子元素身上，表示创建一个标题组件。【**会左浮动**】

.navbar-nav ： 作用于.nav 容器上【一般为ul/ol元素】，表示先创建一个导航部件的样式，再创建导航列表样式。

举例：

```html
<!--基本导航条-->
<nav class="navbar navbar-default">
	<div class="container">
		<!--使用一个布局容器，让其导航条限制在1200px中不会改变样式。-->
		<div class="navbar-header"><!--导航头-->
			<a href="#" class="navbar-brand">标题</a><!--标题-->
		</div>
		<!--导航列表-->
		<ul class="nav navbar-nav">
			<li class="active"><a href="#">首页</a></li>
			<li><a href="#">资讯</a></li>
			<li><a href="#">产品</a></li>
			<li class="disabled"><a href="#">我的</a></li>
			<li><a href="#">关于</a></li>
		</ul>
	</div>
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415171806.png)

##### 导航条表单

在导航条中使用表单组件。

.navbar-form ： 作用于<form >表单元素身上，表示要在navbar 导航列表中创建一个表单，作用了此类样式的表单子元素会自适应导航条的宽高样式。

举例：

```html
<!--导航条表单-->
<nav class="navbar navbar-default">
	<div class="container">
		<!--使用一个布局容器，让其导航条限制在1200px中不会改变样式。-->
		<div class="navbar-header"><!--导航头-->
			<a href="#" class="navbar-brand">标题</a><!--标题-->
		</div>
		<!--导航列表-->
		<ul class="nav navbar-nav">
			<li class="active"><a href="#">首页</a></li>
			<li><a href="#">资讯</a></li>
			<li><a href="#">产品</a></li>
			<li class="disabled"><a href="#">我的</a></li>
			<li><a href="#">关于</a></li>
		</ul>
        <!--直接添加 .navbar-form 样式即可，表示要在导航列表创建一个表单-->
		<form action="" class="navbar-form navbar-right">
			<div class="input-group">
				<span class="input-group-addon">
					<i class="glyphicon glyphicon-chevron-right"></i>
				</span>
				<input type="text" class="form-control" />
				<span class="input-group-btn">
					<input type="submit" class="btn btn-info" value="提交">
				</span>
			</div>	
		</form>
	</div>
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415172550.png)

##### 导航条按钮

.navbar-btn ：定义一个在.navbar 导航容器中的按钮。会与导航条的高度统一。

举例：

```html
<!--导航条按钮-->
<nav class="navbar navbar-default">
	<button class="btn btn-danger navbar-btn">aa</button>
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415191856.png)

##### 对齐方式

.navbar-right：设置在.navbar 导航列表容器中的子元素**右浮动**。

.navbar-left：设置在.navbar 导航列表容器中的子元素**左浮动**。

##### 导航条文本

.navbar-text：在.navbar容器中定义一个文本元素，会与导航条的行高一致。

##### 导航链接

.navbar-link：在.navbar 容器中定义一个链接元素，作用于<a>标签身上。注意：此类样式并不会使元素浮动，所以并不会与导航条的行高一致，需要与其他类样式一起设置，例如：.navbar-text【作为它的子元素会继承浮动效果】。

案例：

```html
<!--导航文本/链接-->
<nav class="navbar navbar-default">
	<p class="navbar-text">一段文本<a href="#" class="navbar-link">链接</a></p>
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415192553.png)

##### 导航条固定定位

.navbar-fixed-top：使.navbar 容器position:fixed;的形式固定在页面顶部，【注意：会有浮动效果，所以后面内容会"顶格"】

.navbar-fixed-bottom：使.navbar 容器position:fixed;的形式固定在页面底部，【注意：会有浮动效果，所以前面内容会"顶格"】

案例：

```html
<!--导航条固定定位-->
<nav class="navbar navbar-default navbar-fixed-top">
		<p class="navbar-text">一段文本<a href="#" class="navbar-link">链接</a></p>
</nav>
		
<nav class="navbar navbar-default navbar-fixed-bottom">
		<p class="navbar-text">一段文本<a href="#" class="navbar-link">链接</a></p>
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415193553.png)

##### 静态导航

.navbar-static-top：**使.navbar容器width:100%; 去掉圆角**显示在页面上。【.navbar类会有圆角】

案例：

```html
<nav class="navbar navbar-default navbar-static-top">
	...			
</nav>
```

效果：

![](bootstrap-media\QQ截图20190415193034.png)

### 路径组件

也叫面包屑导航。常用于内容的导航路径显示。

.breadcrumb：使当前列表元素直接变成一个路径导航栏。作用于父元素身上。

举例：

```html
<div class="container">
	<ol class="breadcrumb">
		<li><a href="#">首页</a></li>
		<li><a href="#">衣服</a></li>
		<li class="active">韩版大衣</li>
	</ol>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414163639.png)

### 分页组件

分页组件一般常用于提供内容展示的页面。可以为其提供翻页功能以及特效。

**.pagination ： 作用于列表li元素的父元素ul/ol，可使当前列表元素直接变成分页列表。**

**.active ： 作用于当前分页面的li元素，表示首选项。**

**.disalbled：禁用选项，代表不可翻页的选项li元素。**

**.pagination-?【lg | md | sm | xs】 ：设置当前分页列表的尺寸，作用于列表li元素的父元素ul/ol。**

**注意：必须是【ul | ol】 >li>a 的格式才会有效果。**

案例：

```html
<div class="container">
	<ul class="pagination pagination-sm">
		<li><a href="#">&laquo;</a></li>
		<li class="active"><a href="#">1</a></li>
		<li><a href="#">2</a></li>
		<li><a href="#">3</a></li>
		<li><a href="#">4</a></li>
		<li class="disabled"><a href="#">5</a></li>
		<li><a href="#">&raquo;</a></li>
	</ul>
</div>
```



效果：

![](bootstrap-media\QQ截图20190414165315.png)

##### 翻页效果

**.pager：作用于ol/ul 父元素身上。使得当前分页列表变成类似于【上一页/下一页】的样式。**

**.previous：代表上一页样式。作用于li 元素身上。左浮动效果**

**.next：代表下一页样式。作用于li 元素身上。右浮动效果**

**注意：必须是【ul | ol】 >li>a 的格式才会有效果。**

举例：

```html
<div class="container">
	<ul class="pager">
		<li class="previous">
			<a href="#">上一页</a>
		</li>
		<li class="next">
			<a href="#">下一页</a>
		</li>
	</ul>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414165926.png)

### 标签组件

作用：使元素变成一个标签。

- .label ： 使用此类样式代表元素会以标签的形式展示。
- . label-*：通过给定参数选择标签的展示样式。其实就是改变标签的背景色。
  - 取值：
    - label-default：默认色 【淡黑色】
    - label-success：绿色
    - label-info：蓝色
    - label-primary：
    - label-warning：黄色
    - label-danger：红色
  - 注：标签会随着父元素的大小而缩放大小。

举例：

```html
<div class="container">
	<h4> 首页<span class="label label-default">NEW</span></h4>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414170658.png)

### 徽章组件

.badge：创建一个类似于提示徽章的标签，一般适用于行级元素。**徽章样式组件的背景色会随着父元素的背景色改变而改变。**

举例：

```html
<div class="container">
	<!--未读提示信息徽章-->
	<a href="#">信息<span class="badge">12</span></a>
			
	<!--按钮中使用徽章-->
	<button class="btn btn-warning">提交
		<span class="badge">23</span>
	</button>
			
	<!--随着状态改变而适配徽章色调-->
	<ul class="nav nav-pills">
		<li class="active">
			<a href="#">首页<span class="badge">13</span></a>
		</li>
		<li class="affix">
			<a href="#">未读信息<span class="badge">51</span></a>
		</li>
	</ul>
</div>
```



效果：

![](bootstrap-media\QQ截图20190414172003.png)

### 巨幕组件

巨幕组件指的是一个很大的区域用于展示网站的关键性信息。

**.jumbotron ：让一个元素成为巨幕容器。作用于父元素身上。**

用法1：在一定的范围内，有圆角。

```html
<div class="container">
	<div class="jumbotron" style="background: url(../html/banner.jpg);background-size: contain;">
	<h2>前端</h2>
	<p>这是一个学习性的网站！</p>
	<span><a class="btn btn-danger">关于</a></span>
	</div>
</div>
```



缺点：背景不固定。

用法2：100%范围，没有圆角【常用】

```html
<div class="jumbotron" style="background: url(../html/banner.jpg);background-size: contain;">
	<div class="container" >
		<h2>前端</h2>
		<p>这是一个学习性的网站！</p>
		<span><a class="btn btn-danger">关于</a></span>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414173546.png)

### 页头组件

在页面上创建一个页头特效。作用于父容器。

案例：

```html
<div class="page-header"> 
    <h1>大标题 <small>小标题</small></h1> 
</div>
```

效果：

![](bootstrap-media\QQ截图20190414173823.png)

### 缩略图组件

缩略图组件指的是图片配合响应式布局的情况下，图片能够根据用户端口设备的分辨率而自动等比缩放图片大小以适应设备宽高。

格式：

使用一个div.thumbnail 容器包括一个img 图片标签。

举例：

```html
<div class="container">
	<div class="row">
		<div class="col-lg-3 col-md-4 col-sm-4 col-xs-6">
			<div class="thumbnail">
				<img src="../JS练习/images/shirt_3.jpg" />
			</div>
		</div>
		<div class="col-lg-3 col-md-4 col-sm-4 col-xs-6">
			<div class="thumbnail">
				<img src="../JS练习/images/shirt_3.jpg" />
			</div>
		</div>
		<div class="col-lg-3 col-md-4 col-sm-4 col-xs-6">
			<div class="thumbnail">
				<img src="../JS练习/images/shirt_3.jpg" />
			</div>
		</div>
		<div class="col-lg-3 col-md-4 col-sm-4 col-xs-6">
			<div class="thumbnail">
				<img src="../JS练习/images/shirt_3.jpg" />
			</div>
		</div>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414175557.png)

#### 扩展

为图片添加内容。

.caption ： 块级元素使用，一般配合图片以及响应式栅格系统使用【否则信息会至于左侧显示】，与图片处于一个父容器之后，使用此类样式会与图片组合在一起显示，并随着图片缩放而缩放。

举例：

```html
<div class="container">
	<div class="row">
		<div class="col-md-3">
			<div class="thumbnail">
				<img src="../JS练习/images/shirt_3.jpg" />
				<div class="caption">
					<h3>衣服</h3>
					<p>这是一件衣服!</p>
					<span> <a href="#" class="btn btn-danger"> 关于</a></span>
				</div>
			</div>
		</div>
	</div>
</div>
```

注意：要给定合理的列元素位宽，否则.caption容器显示的信息会偏移。

效果：

![](bootstrap-media\QQ截图20190414175935.png)

### 警告框组件

.alert ： 直接创建一个基本的警告框。

.alert-*：根据给定参数，改变警告框的背景色样式来代表提示不同的信息。

- 取值：	
  - alert-success ：绿色
  - alert-info：蓝色
  - alert-warning：黄色
  - alert-danger：红色

举例：

```html
<div class="alert alert-success">成功的警告框</div>
<div class="alert alert-info">提示信息的警告框</div>
<div class="alert alert-warning">警告的警告框</div>
<div class="alert alert-danger">危险信息的警告框</div>
```

效果：

![](bootstrap-media\QQ截图20190414181258.png)

#### 添加淡入淡出效果

.fade ：定义准备淡入淡出效果样式给元素。

.in：使元素可以真正实现淡入淡出效果。

```html
<div class="alert alert-danger fade in ">
	<button class="close" data-dismiss="alert">
		<span>&times;</span>
	</button>
	<p>警告:您的浏览器不支持此插件.....</p>
</div>
```



#### 扩展 

##### 带关闭按钮功能的警告框

**data-dismiss=“alert”：配合close 样式功能将alert样式的警告框关闭。用于调用JavaScript代码形成一个由标签触发的交互功能，其中的属性值表示的是close 要关闭的元素类**

```html
<div class="alert alert-success">成功的警告框 
    <span>
        <a href="#" class="close" data-dismiss = "alert">&times;</a>
    </span>
</div>
<div class="alert alert-info">提示信息的警告框
    <span>
        <a href="#" class="close" data-dismiss = "alert">&times;</a>
    </span>
</div>
<div class="alert alert-warning">警告的警告框 
    <span>
        <a href="#" class="close" data-dismiss = "alert">&times;</a>
    </span>
<div class="alert alert-danger">危险信息的警告框 
    <span>
        <a href="#" class="close" data-dismiss = "alert">&times;</a>
    </span>
</div>
```

效果：

![](bootstrap-media\QQ截图20190414181656.png)

##### 自适应超链接 alert-link

.alert-link ： 作用于 <a> 标签身上，如果是单纯的<a> 标签在.alert 警告框组件中并不会随着组件的样式而自适应，所以要通过此类样式来让超链接标签自适应.alert 父容器的样式。

举例：

```html
<div class="alert alert-danger">
	Bootstrap 官网，请到<a href="#" class="alert-link">官网</a>下载
</div>
```

效果：

![](bootstrap-media\QQ截图20190414181859.png)

### Well 组件【内嵌阴影】

Well组件其实就是设定一个元素的内阴影。让人感觉像是内嵌在页面上一样。

.well ： 定义内嵌效果给元素。

.well-[lg | sm ]：定义不同体型的元素内嵌效果。分别为：大型，小型，默认不写中型。

案例：

```html
<div class="container">
	<div class="well">Bootstrap</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415195123.png)

### 进度条组件

进度条组件一般是为当前工作进程或者动作的实时进度反馈。

.progress ：定义一个内嵌效果的进度条框，常用于div容器。

.progress-bar：定义一个进度条元素，是作为.progress 容器的子元素。**.progress容器表示一个进度条，.progress-bar表示当前进度条的进度**。它会随着当前元素本身的width宽度而改变进度条的样式，并且当前元素如果有文本内容，那么文本内容会根据进度条的width宽度而水平方向对齐，一般为居中。

注意：一个.progress容器中只能有一个.progress-bar进度条元素【除非想制作堆叠效果】。如果有多个.progress-bar进度条元素，则会一起显示在一个.progress容器中。

案例：

```html
<!--进度条-->
<div class="progress"><!--进度条框架-->
	<!--进度条元素-->
	<div class="progress-bar" style="width: 20%;">
		20%
	</div>
</div>
		
<div class="progress">
	<!--最小进度条元素-->
	<div class="progress-bar" style="min-width: 20px;">
		2%
	</div>
</div>
		
<div class="progress">
	<!--最大进度条元素-->
	<div class="progress-bar" style="width: 100%;">
		100%
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415200952.png)

#### 结合情景的进度条

进度条表示报告当前动作的进度，所以会有各种例如成功，失败等的信息用来提示用户。

.progress-bar-*：定义.progress-bar进度元素的颜色以表示不同的信息告知用户。

- 取值	：
  - .progress-bar-success：成功绿
  - .progress-bar-info：信息蓝
  - .progress-bar-warning：警告黄
  - .progress-bar-danger：危险红

案例：

```html
<div class="progress">
	<div class="progress-bar progress-bar-success" style="width: 60%;">
		成功的进度条
	</div>
</div>
		
<div class="progress">
	<div class="progress-bar progress-bar-info" style="width: 70%;">
		正在进行中的进度条
	</div>
</div>
		
<div class="progress">
	<div class="progress-bar progress-bar-warning" style="width: 70%;">
		可能有危险的进度条
	</div>
</div>
		
<div class="progress">
	<div class="progress-bar progress-bar-danger" style="width: 70%;">
		失败的进度条
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415201550.png)

#### 条纹状进度条

.progress-bar-striped：改变.progress-bar 进度条的样式为条纹状。

案例：

```html
<div class="progress">
	<div class="progress-bar progress-bar-danger progress-bar-striped" style="width: 70%;">
		失败的进度条
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415201842.png)

##### 条纹状进度条动画效果

.active ：在设置了.progress-bar-striped 样式的条纹状进度条添加了此样式之后，条纹会持续进行动画。

案例：

```html
<div class="progress">
	<div class="progress-bar progress-bar-danger progress-bar-striped active" style="width: 70%;">
		失败的进度条
	</div>
</div>
```

#### 堆叠效果

进度条的堆叠效果指的是多个.progress-bar 进度条元素同时设定在同一个.progress 进度条框中，各自显示不同的区域，以动画加载的形式提示用户告知进度信息。

案例：

```html
<div class="progress">
	<div class="progress-bar progress-bar-danger progress-bar-striped active" style="width: 10%;">
		10%
	</div>
	<div class="progress-bar progress-bar-warning progress-bar-striped active" style="width: 20%;">
		20%
	</div>
	<div class="progress-bar progress-bar-success progress-bar-striped active" style="width: 70%;">
		70%
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415202721.png)

### 媒体对象组件

媒体对象可以包含图片【常用】，视频或音频等媒体。以达到媒体对象和文本组合显示的样式效果。

.media ：定义一个媒体对象展示区域的div容器。是媒体对象组件的基本样式。

.media-left：媒体对象容器，用于装载媒体文件【图片，视频，音频】，会在.media 容器中居左显示。

.media-object：表示一个媒体对象本身，作为.media-left容器下的子元素

.media-body：定义媒体对象展示区域的说明文本内容容器，会在.media 容器中居右显示。

.media-heading：定义媒体对象展示区域的说明文本内容的标题部分。

注：其实也就是将媒体对象元素与文本内容在一行显示而已。

案例：

```html
	<div class="media">
		<div class="media-left">
			<img src="../html/collection2.jpg" class="media-object"/>
		</div>
		<div class="media-body">
			<h4 class="media-heading">标题</h4>
			<p>企鹅（学名：Spheniscidae）：有“海洋之舟”美称的企鹅是一种最古老 的游禽，
				它们很可能在地球穿上冰甲之前，就已经在南极安家落户。
				全世界的企鹅共有 17 种，大多数都分布在南半球。</p>
		</div>
	</div>
```

效果：

![](bootstrap-media\QQ截图20190415204718.png)

##### 排列方式

.media-top：设定媒体对象在当前.media容器中的对齐方式为**水平向上对齐**。

.media-middle：设定媒体对象在当前.media容器中的对齐方式为**水平居中对齐**。

.media-bottom：设定媒体对象在当前.media容器中的对齐方式为**水平向下对齐**。

#### 媒体对象列表

.media-list：定义一个由多个.media 媒体对象容器组成的媒体对象列表。通常为 ul > li 的格式。

案例：

```html
<ul class="media-list">
	<li class="media">
		<div class="media-left">
			<img src="../html/collection2.jpg" class="media-object"/>
		</div>
		<div class="media-body">
			<h4 class="media-heading">标题</h4>
			<p>企鹅（学名：Spheniscidae）：有“海洋之舟”美称的企鹅是一种最古老 的游禽，
				它们很可能在地球穿上冰甲之前，就已经在南极安家落户。
				全世界的企鹅共有 17 种，大多数都分布在南半球。</p>
		</div>
	</li>
				
	<li class="media">
		<div class="media-left">
			<img src="../html/collection2.jpg" class="media-object"/>
		</div>
		<div class="media-body">
			<h4 class="media-heading">标题</h4>
			<p>企鹅（学名：Spheniscidae）：有“海洋之舟”美称的企鹅是一种最古老 的游禽，
				它们很可能在地球穿上冰甲之前，就已经在南极安家落户。
				全世界的企鹅共有 17 种，大多数都分布在南半球。</p>
		</div>
	</li>	
	...
</ul>
```



### 列表组组件

列表组组件是用于显示一组列表的组件。

#### 基本样式

.list-group：定义一个列表组，作用于列表组的父容器身上。

.list-group-item：作用于每一个列表组中的li元素身上，表示是list-group列表组下的一个列表项目。

案例：

```html
<ul class="list-group">
	<li class="list-group-item">首页</li>
	<li class="list-group-item">产品</li>
	<li class="list-group-item">资讯</li>
	<li class="list-group-item">关于</li>
</ul>
```

效果：

![](bootstrap-media\QQ截图20190415210815.png)

#### 扩展

##### 列表项目带徽章元素

.badge：定义一个徽章元素。

列表项目链接以及首选项

. active : 定义首选项。

案例：

```html
<div class="list-group">
	<a href="#" class="list-group-item active">首页<span class="badge">5</span></a>
	<a href="#" class="list-group-item">产品</a>
	<a href="#" class="list-group-item">资讯</a>
	<a href="#" class="list-group-item">关于</a>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415211308.png)

##### 按钮式列表

在list-group中的button元素只要设置了.list-group-item样式，就不需要设置btn等样式了。

案例：

```html
<div class="list-group">
	<button class="list-group-item active">首页<span class="badge">5</span></button>
	<button class="list-group-item">产品</button>
	<button class="list-group-item">资讯</button>
	<button class="list-group-item">关于</button>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415211919.png)

#### 结合情景的列表

通过结合情景，设置列表项目的背景色来告知用户一些相关信息。

.list-group-item-* ：定义列表项目的情景背景色。

- 取值：
  - .list-group-item-success：成功绿
  - .list-group-item-info:信息蓝
  - .list-group-item-warning：警告黄
  - .list-group-item-danger：危险红

案例：

```html
<div class="list-group">
	<button class="list-group-item list-group-item-success">成功</button>
	<button class="list-group-item list-group-item-info">信息</button>
	<button class="list-group-item list-group-item-warning">警告</button>
	<button class="list-group-item list-group-item-danger">危险</button>
</div>
```

效果：

![](bootstrap-media\QQ截图20190415212418.png)

#### 定义列表项目中的内容

.list-group-item-text：在.list-group-item 列表项目中定制一个专属于列表项目元素的文本描述内容。

案例：

```html
<div class="list-group">
	<a href="#" class="list-group-item active"> 
		<h4>内容标题</h4>
		<p class="list-group-item-text">这里是相关内容详情！</p> 
	</a>
	<a href="#" class="list-group-item">
		<h4>内容标题</h4> 
		<p class="list-group-item-text">这里是相关内容详情！</p> 
	</a> <a href="#" class="list-group-item"> 
		<h4>内容标题</h4>
		<p class="list-group-item-text">这里是相关内容详情！</p> 
	</a> 
</div>
```



效果：

![](bootstrap-media\QQ截图20190415213025.png)



### 面板组件

面板组件其实就是用于装载内容的组件容器。

#### 基本样式

.panel：定义一个面板元素，是面板组件的基础样式。

.panel-default：基础样式，作用于.panel 面板容器元素身上，表示创建一个基本样式的面板容器。

案例：

```html
<div class="panel panel-default">
		...
</div>
```

效果：

![](bootstrap-media\QQ截图20190416154910.png)

#### 面板内容

.panel-body： 定义面板容器中的主体内容部分。

案例：

```html
<div class="panel panel-default">
	<div class="panel-body">
		内容
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190416155459.png)

#### 面板标题

.panel-heading：定义面板容器中的标题区域。

.panel-title：表示在.panel-heading 标题区域容器中的一个标题元素本身。

案例：

```html
<div class="panel panel-default">
	<div class="panel-heading">
		<h3 class="panel-title">我是一个 标题</h3>
	</div>
	<div class="panel-body">
		内容
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190416155936.png)

#### 面板底部

.panel-footer：表示在.panel 面板容器中定义一个面板底部区域的容器。

案例：

```html
<div class="panel panel-default">
	<div class="panel-heading">
		<h3 class="panel-title">我是一个 标题</h3>
	</div>
	<div class="panel-body">
		内容
	</div>
	<div class="panel-footer">
		我是底部内容
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190416160210.png)

#### 情景式面板

有时候在网页上弹出一些面板是为了告知用户一些提示信息，而更好的背景色样式能够更直观的体现出面板中的内容的重要性。

.panel-* ：定义.panel 面板容器的背景色，以提示用户不同的信息。

注意：背景色会作用到.panel-heading 面板标题中，以标题来体现情景背景色。

案例：

```html
<!--默认不写为没有情景-->
<div class="panel panel-default">
	<div class="panel-heading">
		<h3 class="panel-title">成功了</h3>
	</div>
</div>

<div class="panel panel-default panel-success">
	<div class="panel-heading">
		<h3 class="panel-title">成功了</h3>
	</div>
</div>
			
<div class="panel panel-default panel-info">
	<div class="panel-heading">
		<h3 class="panel-title">相关普通信息..</h3>
	</div>
</div>
			
<div class="panel panel-default panel-primary">
	<div class="panel-heading">
		<h3 class="panel-title">注重的信息</h3>
	</div>
</div>
			
<div class="panel panel-default panel-warning">
	<div class="panel-heading">
		<h3 class="panel-title">警告的信息</h3>
	</div>
</div>
			
<div class="panel panel-default panel-danger">
	<div class="panel-heading">
		<h3 class="panel-title">危险的信息</h3>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190416161107.png)

#### 扩展

在面板 中插入其他元素，可以使用无缝链接，例如：表格，列表。

案例：

```html
<div class="panel panel-default">
	<div class="panel-heading">
		<h3 class="panel-title">标题信息</h3>
	</div>
	<div class="panel-body">
		内容.........
	</div>
				
	<!--带表格的面板-->
	<table class="table">
		<tr>
			<th rowspan="2">首页</th>
			<th>产品</th>
			<th>关于</th>
		</tr>
		<tr>
			<td class="Link">EyHelper</td>
			<td>关于我们</td>
		</tr>
	</table>
				
	<!--带列表的面板-->
	<ul class="list-group">
		<li class="list-group-item list-group-item-heading list-group-item-text list-group-item-warning">
			Type Error：
		</li>
		<li class="list-group-item list-group-item-danger">危险信息1...</li>
		<li class="list-group-item list-group-item-danger">危险信息2...</li>
		<li class="list-group-item list-group-item-danger">危险信息3...</li>
	</ul>
    
	<div class="panel-footer">底部信息</div>
</div>
```



效果：

![](bootstrap-media\QQ截图20190416162102.png)

### 响应式嵌入组件

由于外部引入的媒体元素 不会随着页面缩放而自适应，所以Bootstrap 退出一套响应式嵌入组件，此组件中的样式可直接作用于<iframe>、<embed>、<video>和<object>元素。

根据被嵌入内容的外部容器的宽度，自动创建一个固定的比例，从而让浏览器自动确定 内容的尺寸，能够在各种设备上缩放。

使用一个div 容器包裹媒体元素，让其随着.div容器自适应宽度。

.embed-responsive ：基本样式，代表此容器内的内容都会进行响应式操作。

.embed-responsive-16by9：作用于.emben-responsive 媒体响应式容器中，代表此容器中的媒体对象元素会以宽度16  |  高度 9 的16:9 比例进行显示以及响应式操作。

.embed-responsive-4by3：：作用于.emben-responsive 媒体响应式容器中，代表此容器中的媒体对象元素会以宽度4  |  高度 3 的4:3 比例进行显示以及响应式操作。

.embed-responsive-item：在.embed 容器其中的一个媒体对象项目。

案例：

```html
<!--在此容器中的媒体对象会进行响应式操作、-->
<div class="embed-responsive embed-responsive-16by9">
	<embed src="../html/video/flash6921.swf" width="100%" height="500px"  type="application/x-shockwave-flash"></embed>
</div>
```



# 插件【重点】

Bootstrap 的插件功能主要都是由JavaScript 脚本组成的【组件是由CSS3 ， HTML5 标签组成 】。一般应用于用户与页面之间的交互操作。

## 模态框插件

模态框插件是一款在网页上比较常用的弹窗功能插件。

模态框插件的建立分为三层，统一使用div元素容器，分别为 ：

**modal 【模态框声明层】>  dialog 【窗口声明层】> content 【内容 >>  **当中又将内容分为三层显示**

**header 【标题层】 |  body 【主体层】 |  footer 【注脚层】 】**	

#### 基本样式

.modal ： 模态框声明层【最顶层】 ， 作用于.div 元素。

.modal-dialog：窗口声明层，作用于div元素，是.modal 模态框声明层的子层。

.modal-content：内容层，作用于div元素，是弹窗所有内容显示的区域。

以上三层是模态框的基本架构，呈嵌套形式。

其他：

.show ： 表示要显示这个弹窗，但是一般是由用户触发才显示，一般为hidden 隐藏。

语法格式：

```html
<div class="modal">
	<div class="modal-dialog">
		<div class="modal-content">
			弹窗内容...
		</div>
	</div>
</div>
```



#### 弹窗内容

弹窗中的内容都是在.content 内容层下定义的。

分别为  header 【标题层】 |  body 【主体层】 |  footer 【注脚层】 ，三个层都同级同胞元素，统一为.content 内容层的子元素。

.modal-header：标题内容部分。

- modal-title：.modal-header 标题区域容器的标题元素本身。一般为text文本内容。

.modal-body：主体内容部分。

.modal-footer：注脚内容部分。【内容默认右侧对齐】

举例：

```html
<div class="modal show">
	<div class="modal-dialog">
		<div class="modal-content">
			<div class="modal-header">
				<!--标题区域-->
				<h4 class="modal-title">标题内容</h4>
				<button	 class="close" data-dismiss="modal">
					<span>&times;</span>
				</button>
			</div>
					
			<div class="modal-body">
				<p>内容区域</p>
			</div>
            
			<div class="modal-footer">
				<!--注脚区域-->
				<button type="button" class="btn btn-default"> 注册</button> 
				<button type="button" class="btn btn-primary"> 登录</button> 
			</div>
		</div>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190416200627.png)

#### 激活弹窗

想要通过将隐藏的弹窗由其他元素触发显示，例如按钮。

就需要先为模态框组件元素定义一个id【用于精确定位到哪一个元素】，然后触发按钮使用data-toggle切换模态框组件的显示/隐藏，data-target 定位到模态框组件表示让此id的模态框组件切换显示/隐藏。

效果：弹窗点击空白区域可退出弹窗。

举例：

```html
<button class="btn btn-primary" data-toggle="modal" data-target="#myModal" tabindex="-1">点击弹窗</button>
```

#### 设置弹窗尺寸

弹窗的大小有三种，默认情况下是正常，还有 lg(大)和 sm(小) 。作用于.modal 模态框声明层上。

取值：

.modal-lg：最大型弹窗。

.modal-sm：小型弹窗。

语法：

```html
<div class="modal-dialog modal-lg"> 
<div class="modal-dialog sm-lg">
```

#### 设置淡入淡出效果 

.fade：设置弹窗的淡入淡出效果。作用于.modal 最顶层容器身上。

举例：

```html
<div class="modal fade" id="myModal">
```

#### 主体内容使用栅格系统布局

.modal-body：主体内容层中的内容可用栅格系统中的流式布局【.container-fluid 100%宽度】定义其中的元素内容。

举例：

```html
<div class="modal-body">
		<div class="container-fluid">
			<div class="col-md-4">欢迎您，</div>
			<div class="col-md-4">XXX</div>
			<div class="col-md-4">来到本站</div>
		</div>
</div>
```



效果：

![](bootstrap-media\QQ截图20190416202625.png)

#### 插件用法

Bootstrap 所有的插件都是使用JavaScript 和 jQuery 来实现的，所以可以通过其提供的多种方式来实现弹窗功能。

##### 基本用法

在HTML 标签上通过data-*属性引导JavaScript脚本代码运行。

data-toggle：表示触发的类型，例如模态框，使用 .modal 类样式来表示。例如：data-toggle="modal"

data-target：表示触发的节点。一个页面可能有多个.modal模态框，所以要使用此属性具体指定哪一个.modal模态框，参数：id。例如：data-target="#myModal"

如果触发弹窗的组件不是<button> 按钮，而是<a> 元素，其中data-target可替代为 href="#myModal"，但是比较麻烦，所以不怎么推荐。

举例：

```html
<button class="btn btn-primary" data-toggle="modal" data-target="#myModal" tabindex="-1">点击弹窗</button>
```



##### 参数用法

可以在HTML 标签上通过 多个 data-*属性声明来分别控制不同的效果。

参数列表：

- data-backdrop：

  - 取值：
    - true：表示弹窗背景存在黑灰透明遮罩，且单击空白背景可关闭弹窗。【默认值】
    - false：表示弹窗背景不存在黑灰 透明遮罩，且点击空白背景不可关闭 弹窗
    - static：表示弹窗背景存在黑灰透明遮罩，且点击空白不可关 闭弹窗

- data-keyboard：

  - 取值：
    - true：按 esc 键会关闭弹窗。
    - false：按 esc 键不会关闭弹窗。

- data-show【默认不自动加载  [页面初始化，弹窗显示]】

  - 取值：
    - true：初始化时，默认显示弹窗
    - false：初始化时，默认隐藏弹窗
  - 注：使用此属性来设定切换弹窗的显示/隐藏效果，会有一定的缓冲触发【按第一次只是准备显示弹窗，第二次才是真正显示弹窗】

- href 【实现远程加载content 弹窗内容】

  - 取值：

    - 如果值不是以 # 号开头，则表示一个 HTML 文档的URL地址，通过此属性，可以将此属性指定的HTML文档中的内容加载到 .modal-content 内容层容器中，并只加载一次，以header 【标题层】 |  body 【主体层】 |  footer 【注脚层】的形式。

      - 注：被加载的页面只需要header 【标题层】 |  body 【主体层】 |  footer 【注脚层】，三个层的内容即可，不需要其他【如果有其他元素会被一起加载进.modal-ontent 内容层中显示，除了head和body元素】。因为远程加载的页面就是将 .modal-content 内容层下的三个子层内容给加载进去。所以如果被加载的页面没有设定此三个层，那么也就无法友好显示加载过来的内容。

      - 举例：

      - 被加载的HTML【Bootstrap-RemoteLoading.html】

      - ```html
        <div class="modal-header">
        	<p class="modal-title">我是标题</p>
        </div>
        <div class="modal-body">
        	<div class="container-fluid">
        		<div class="col-md-4">欢迎您，</div>
        		<div class="col-md-4">XXX</div>
        		<div class="col-md-4">来到本站</div>
        	</div>
        </div>
        <div class="modal-footer">
        	注脚区域
        	<button type="button" class="btn btn-default"> 注册</button> 
        	<button type="button" class="btn btn-primary"> 登录</button> 
        </div>
        ```

      - 待加载内容的弹窗 HTML

      - ```html
        <div class="modal fade" id="myModal">
        	<div class="modal-dialog">
        		<div class="modal-content">
                    
        		</div>
        	</div>
        </div>
        		
        <button class="btn btn-primary" data-toggle="modal" data-target="#myModal" tabindex="-1" href="Bootstrap-RemoteLoading.html">点击弹窗</button>
        ```

      - 效果：

      - ![](bootstrap-media\QQ截图20190416210134.png)

      - 注意：实现远程加载内容之后，原先在.modal-content 内容层中的内容会被覆盖。

    - 如果值是以 #  开头，就是取代data-target的用法。

- 注：使用传参数用法来实现时， data-toggle="" data-target="" 还是要使用的。

举例：

```html
<button class="btn btn-primary"  
        data-backdrop="false"
        data-keyboard="false" 
        data-show="false" 
        href="Bootstrap-RemoteLoading.html"         
        data-toggle="modal"
        data-target="#myModal" >点击弹窗</button>

<!--解释：
		空白背景且点击不关闭
		按下 esc 不关闭 
		初始化隐藏，如果是按钮点击触发，第一次点击则无法显示，第二次显示。  
		加载一次 Bootstrap-RemoteLoading.html 到容器内--> 
```

###### JavaScript 传参方式：

除了给HTML 标签传入data-* 属性的参数来设定模态框的状态控制，还可以直接通过jquery通过传入相应参数来设定对应的 data-* 属性。

参数列表：

- backdrop ：  对应 data-backdrop 属性。
	 keyboard ：	对应 data-keyboard 属性。
- show：对应data-show 属性。
- remote：对应  href 属性。

寻找到.modal 模态框容器的 id ，使用 Bootstrap.js 中的modal () 函数 ，将参数以对象的形式传入。

注意：由于JS脚本一加载即执行的特性，所以如果show:true; 的话，弹窗会自动加载。

举例：

```javascript
<script>
	$(function (){
		$("#myModal").modal({
            show:true,
			backdrop:false,
			keyboard:false,
			remote:"Bootstrap-RemoteLoading.html"
		})
	})
</script>
```

##### 方法用法【弹窗显示】

使用jQuery 语言执行modal 函数并传入相应的参数来控制 .modal 容器的状态控制。

此参数专门用于控制弹窗的显示/隐藏状态。

参数表：

| 参数名称 | 使用方法          | 描述                                                     |
| -------- | ----------------- | -------------------------------------------------------- |
| toggle   | .modal('toggle'); | 触发时，反转切换弹窗状态【弹窗隐藏/显示，触发显示/隐藏】 |
| show     | .modal('show');   | 触发时，显示弹窗                                         |
| hide     | .modal('hide');   | 触发时，关闭弹窗                                         |

举例：

模态框 

```html
<div class="modal fade" id="myModal">
	<div class="modal-dialog">
		<div class="modal-content">
			<div class="modal-header">
				<!--标题区域-->
				<h4 class="modal-title">标题内容</h4>
				<button	 class="close" data-dismiss="modal">
					<span>&times;</span>
				</button>
			</div>
					
			<div class="modal-body">
				<div class="container-fluid">
					<div class="col-md-4">欢迎您，</div>
					<div class="col-md-4">XXX</div>
					<div class="col-md-4">来到本站</div>
				</div>
			</div>
			<div class="modal-footer">
				<!--注脚区域-->
				<button type="button" class="btn btn-default"> 注册</button> 
				<button type="button" class="btn btn-primary"> 登录</button> 
			</div>
					
		</div>
	</div>
</div>
```



触发器：

```html
<button class="btn btn-primary" id="btn">点击弹窗</button>
```



jQuery 代码：

```javascript
<script>
    $(function (){
        $("#btn").on("click",function (){
            $("#myModal").modal("show");
        })
    })    
</script>
```



为了避免自动加载，同时能够通过jQuery动态设定参数，可通过以下方式解决：

```javascript
<script>
$(function (){
	$("#btn").on("click",function (){
		$("#myModal").modal("show");
	})
})
$("#myModal").modal({
	backdrop:false,
	keyboard:false,
	show:false,//更改为false，不自动加载，在后期通过modal 函数动态传入参数来控制模态框的状态
	remote:"Bootstrap-RemoteLoading.html"
})
</script>
```



##### 事件方法

模态框为提供了5种事件来控制模态框状态发生改变时所进行的一些业务处理、分别为：弹出前，弹出后，关闭前，关闭后和远程加载完毕后刷新页面时。

事件表：

| 事件名          | 描述                                                         |
| --------------- | ------------------------------------------------------------ |
| show.bs.modal   | 在show参数执行前【弹窗弹出前】执行此事件                     |
| shown.bs.modal  | 在show 参数执行 后【弹窗弹出后】执行此事件                   |
| hide.bs.modal   | 在hide参数执行前【弹窗关闭前】执行此事件                     |
| hidden.bs.modal | 在hide参数执行后【弹窗关闭后】执行此事件                     |
| loaded.bs.modal | 在远程加载完成后执行，一般远程加载只执行一次，也就当页面加载了模态框时，其读取了remote/href 属性所指向加载的页面进行加载后就执行此事件。一般是当刷新页面时执行此事件。 |

举例：

```javascript
$("#myModal").on("show.bs.modal",function (){
	alert("弹窗弹出前触发")
})
$("#myModal").on("shown.bs.modal",function (){
	alert("弹窗弹出后触发")
})
$("#myModal").on("hide.bs.modal",function (){
	alert("弹窗关闭前触发")
})
$("#myModal").on("hidden.bs.modal",function (){
	alert("弹窗关闭后触发")
})
$("#myModal").on("loaded.bs.modal",function (){
	alert("远程加载页面动作完毕后触发")
})
```



## 警告框插件

警告框插件其实就是给警告框组件在用户对警告框做出一些动作时可以出发一些业务逻辑处理，例如：关闭警告框。

#### 基本架构

警告框插件既然是对警告框组件进行业务逻辑处理扩展的部件，所以首先结构肯定是一个警告框组件。

```html
<div class="alert alert-danger">
	<button class="close" data-dismiss="alert">
		<span>&times;</span>
	</button>
	<p>警告:您的浏览器不支持此插件.....</p>
</div>
```

如果使用JavaScript，可以代替data-dismiss，可扩展性高。作用于关闭按钮元素。

举例：

警告框组件：

```html
<div class="alert alert-danger fade in " id="alert">
    <!--给警告框容器设置 id ，以确定button 关闭按钮元素关闭的是哪个元素-->
	<button class="close">
		<span>&times;</span>
	</button>
	<p>警告:您的浏览器不支持此插件.....</p>
</div>
```



jQuery：

```javascript
$(function (){
	$(".close").on("click",function (){
		$("#alert").alert("close")
	})
})
```



#### 事件

警告框插件为alert警告框组件提供了两种方法用于逻辑交互。

| 事件名          | 描述                          |
| --------------- | ----------------------------- |
| close.bs.alert  | 当 close 方法被调用后立即触发 |
| closed.bs.alert | 当警告框被完全关闭后立即触发  |

举例：

```javascript
$("#alert").on("close.bs.alert",function (){
		alert("警告框正在关闭中...")
})
				
$("#alert").on("closed.bs.alert",function (){
	alert("警告框已经关闭了...")
})
```



## 下拉菜单插件

下拉菜单插件是下拉菜单组件的业务逻辑的JavaScript扩展。所以在使用下拉菜单插件时，首先得有下拉菜单组件。

### 基本格式

下拉菜单组件

```html
<div class="dropdown">
	<button class="btn btn-primary" data-toggle="dropdown">
		下拉菜单
		<span class="caret"></span>
	</button>
	<ul class="dropdown-menu">
		<li class="dropdown-header"><a href="#">首页</a></li>
		<li><a href="#">产品</a></li>
		<li><a href="#">关于</a></li>
		<li><a href="#">我的</a></li>
	</ul>
</div>
```



如果按钮在.dropdown外围，可以使用id定位法【data-target="id名"】来实现。

```html
<div class="dropdown" id="dropdown">
	<ul class="dropdown-menu">
		<li class="dropdown-header"><a href="#">首页</a></li>
		<li><a href="#">产品</a></li>
		<li><a href="#">关于</a></li>
		<li><a href="#">我的</a></li>
	</ul>
</div>
<button class="btn btn-primary" data-toggle="dropdown" data-target="dropdown">
		下拉菜单
	<span class="caret"></span>
</button>
```

### 事件

使用JavaScript 调用，没有属性，且方法并不好用，如：

dropdown() ：由下拉菜单触发器控件绑定，但是仍然要需要  data-* 属性。

- $('#btn').dropdown(); 
- $('#btn').dropdown('toggle');

下拉菜单插件提供了四种事件来处理下拉菜单控件的状态过程中的业务逻辑处理，分别为弹出前，弹出后，关闭前，关闭后。

| 事件类型           | 描述                                                         |
| ------------------ | ------------------------------------------------------------ |
| show.bs.dropdown   | 在 show 方法调用时立即触发。【弹出前】                       |
| shown.bs.dropdown  | 在下拉菜单完全显示出来，并且等 CSS 动画完成之后 触发【弹出后】 |
| hide.bs.dropdown   | 在 hide 方法调用时，但还未关闭隐藏时触发。【关闭前】         |
| hidden.bs.dropdown | 在下拉菜单完全隐藏之后，并且等 CSS 动画完成之后 触发。【关闭后】 |

举例：

```javascript
$(function (){
	$("#dropdown").on('show.bs.dropdown',function (){
		alert("下拉菜单弹出前触发")
	})
			
	$("#dropdown").on('shown.bs.dropdown',function (){
		alert("下拉菜单弹出后触发")
	})
			
	$("#dropdown").on('hide.bs.dropdown',function (){
		alert("下拉菜单关闭前触发")
	})
			
	$("#dropdown").on('hidden.bs.dropdown',function (){
		alert("下拉菜单关闭后触发")
	})
})
```



## 滚动监听插件

此插件一般配合导航组件使用，应用于导航插件时，主要目的是为了让导航锚点以及文本锚点能够定位，比如用户浏览器到了某个部分的内容，代表这部分内容的导航就应用样式表示已到此处。也就是用来根据滚动条所处在的位置自动更新导航项目，显示导航项目高亮显示。

#### 重要属性

滚动监听插件提供了几种重要的属性以适应项目滚动时进行实时导航定位。

以下属性都是作用于监听的滚动容器【内容区域】上。

导航部件通过以下属性对页面内容进行监听，当用户滚动到指定位置处时触发导航项目对应的锚点项目并高亮显示。

| 属性名      | 描述                                                         |
| ----------- | ------------------------------------------------------------ |
| data-offset | 默认值为 10，当导航项目距离 滚动容器【文本内容】10px以内时，高亮显示相对应的导航项目 |
| data-spy    | 设置 scroll，定义此属性将设置滚动容器监听。                  |
| data-target | 设置#nav，绑定指定监听的菜单，也就是指定当前文本区域是由哪个导航项目监听的【在只有一个菜单和一个滚动容器的时候，data-target 不设置也可以稳定实现滚动监听高亮。但是如果有多个菜单时，要具体关联其中一个，否则所有菜单都会触发监听】 |



#### 案例

HTML 导航项目：

实现内容区域与导航项目之间能够正确定位并检测到滚动到哪里，相对应的导航项目就高亮显示的依据就是 为文本内容的标题定义锚点，
			如：
			导航项目：	<li><. a href="#html5">HTML 5 </a></li>
			内容区域：	<h4 id="html5">HTML5</h4> 
			监听插件会检测导航部件navbar下每个导航项目的锚点定位是内容区域 的哪个元素，然后当用户滚动到导航项目指定的锚点内容区域后就直接将导航项目高亮显示

```html
<!--导航区域-->
<nav id="nav" class="navbar navbar-default">
	<a href="#" class="navbar-brand">Web 开发</a>
	<ul class="nav navbar-nav">
		<li><a href="#html5">HTML 5 </a></li>
		<li><a href="bootstrap">Bootstrap </a></li>
		<li class="dropdown">
		<a href="#" data-toggle="dropdown">Javascript <span class="caret"></span></a>
		<ul class="dropdown-menu">
			<li><a href="#jquery">jQuery</a></li>
			<li><a href="#yui">Yui</a></li>
			<li><a href="#extjs">Extjs</a></li>
		</ul>					
		</li>
	</ul>
</nav>
```

HTML  锚点文本内容

```html
<!--内容区域-->
		<div style="padding: 0 15px;height: 200px; overflow: auto; position: relative;" data-spy="scroll">
			<h4 id="html5">HTML5</h4> 
			<p>标准通用标记语言下的一个应用 HTML 标准自 1999 年 12 月发布的 HTML4.01 后，后继的 HTML5 和其它标准被束之高阁，为了推动 Web 标准化运动的发展，一些公司联 合起来，成立了一个叫做 Web Hypertext Application Technology Working Group （Web 超文本应用技术工作组 -WHATWG） 的组织。WHATWG 致力于 Web 表单和应用程序， 而 W3C（World Wide Web Consortium，万维网联盟） 专注于 XHTML2.0。在 2006 年，
				双方决定进行合作，来创建一个新版本的 HTML。</p> 
				
			<h4 id="bootstrap">Bootstrap</h4> 
			<p>Bootstrap，来自 Twitter，是目前很受欢迎的前端框架。Bootstrap 是基 于 HTML、CSS、JAVASCRIPT 的，它简洁灵活，使得 Web 开发更加快捷。[1] 它由 Twitter 的设计师 Mark Otto 和 Jacob Thornton 合作开发，是一个 CSS/HTML 框架。Bootstrap 提供了优雅的 HTML 和 CSS 规范，它即是由动态 CSS 语言 Less 写成。Bootstrap 一经推出 后颇受欢迎，一直是 GitHub 上的热门开源项目，包括 NASA 的 MSNBC（微软全国广播公司） 的 Breaking News 都使用了该项目。[2] 国内一些移动开发者较为熟悉的框架，如 WeX5 前端开源框架等，也是基于 Bootstrap 源码进行性能优化而来。[3] </p> 
			
			<h4 id="jquery">jQuery</h4> 
			<p>JQuery 是继 prototype 之后又一个优秀的 Javascript 库。它是轻量级的 js 库 ，它兼容 CSS3，还兼容各种浏览器（IE 6.0+, FF 1.5+, Safari 2.0+, Opera 9.0+）， jQuery2.0 及后续版本将不再支持 IE6/7/8 浏览器。jQuery 使用户能更方便地处理 HTML （标准通用标记语言下的一个应用）、events、实现动画效果，并且方便地为网站提供 AJAX 交互。jQuery 还有一个比较大的优势是，它的文档说明很全，而且各种应用也说得很详细， 同时还有许多成熟的插件可供选择。jQuery 能够使用户的 html 页面保持代码和 html 内容 分离，也就是说，不用再在 html 里面插入一堆 js 来调用命令了，只需要定义 id 即可。</p> 
			
			<h4 id="yui">Yui</h4> 
			<p>近几年随着 jQuery、Ext 以及 CSS3 的发展，以 Bootstrap 为代表的前端 开发框架如雨后春笋般挤入视野，可谓应接不暇。不论是桌面浏览器端还是移动端都涌现出 很多优秀的框架，极大丰富了开发素材，也方便了大家的开发。这些框架各有特点，本文对 这些框架进行初步的介绍与比较，希望能够为大家选择框架提供一点帮助，也为后续详细研 究这些框架的抛砖引玉。</p> 
			
			<h4 id="extjs">Extjs</h4> 
			<p>ExtJS 可以用来开发 RIA 也即富客户端的 AJAX 应用，是一个用 javascript 写的，主要用于创建前端用户界面，是一个与后台技术无关的前端 ajax 框架。因此，可以 把 ExtJS 用在.Net、Java、Php 等各种开发语言开发的应用中。ExtJs 最开始基于 YUI 技 术，由开发人员 JackSlocum 开发，通过参考 JavaSwing 等机制来组织可视化组件，无论 从 UI 界面上 CSS 样式的应用，到数据解析上的异常处理，都可算是一款不可多得的 JavaScript 客户端技术的精品。</p> 
		</div>
```

效果：

![](bootstrap-media\QQ截图20190417101055.png)

#### JavaScript方式 scrollspy()

如果使用JavaScript方式，可以去掉滚动内容容器的data-*属性，使用JavaScript的 **scrollspy 函数** 将offset、spy
和 target三个参数以对象的形式传入以设定【作用于滚动内容容器身上】。

举例：

```javascript
$('#content').scrollspy({
	offset:10,
	target:"#nav"
})
```



#### 事件

滚动监听插件提供了一种事件。定义：当某个导航项目被激活高亮显示后执行此事件。

activate.bs.scrollspy：每当一个新条目被激活后都将由滚动监听插件触 发此事件。

此事件作用于 nav 导航容器上。

举例：

```javascript
$("#nav").on("activate.bs.scrollspy",function (){
	alert("一个导航项目被激活了")
})
```



#### 更新容器 refresh

如果将滚动容器中的某个内容区域删除了，也能对导航项目进行实时锚点定位，那么可以通过 更新容器 DOM的方法：refresh 来完成。

思路：使用<section > 包裹锚点内容区域，并设定删除此区域的函数，当 使用此函数删除内容区域之后，再使用

$('#content').scrollspy('refresh');来更新 滚动内容容器。

注意：这个方法必须为滚动容器使用 data-* 声明式

HTML 滚动容器 ：

```html
<section class="sec">
	<h4 id="extjs">Extjs  <a href="#" onclick="removeSec(this)">删除</a></h4> 
	<p>ExtJS 可以用来开发 RIA 也即富客户端的 AJAX 应用，是一个用 javascript 写的，主要用于创建前端用户界面，是一个与后台技术无关的前端 ajax 框架。因此，可以 把 ExtJS 用在.Net、Java、Php 等各种开发语言开发的应用中。ExtJs 最开始基于 YUI 技 术，由开发人员 JackSlocum 开发，通过参考 JavaSwing 等机制来组织可视化组件，无论 从 UI 界面上 CSS 样式的应用，到数据解析上的异常处理，都可算是一款不可多得的 JavaScript 客户端技术的精品。</p> 
</section>
...
```

Javascript  脚本：

```javascript
function removeSec(e){
	$(e).parents(".sec").remove()
	$('#content').scrollspy('refresh');
	// 对内容区域监听进行实时更新
}
```

## 标签页插件

标签页插件的效果是当点击导航项目中的某个项目会在内容区域显示器相对应的内容描述，与滚动监听插件不同的是，标签页插件的内容区域是单独显示，并不是像滚动监听插件一样全部内容在一起通过锚点定位内容位置，但是标签页插件与滚动监听插件相同的是标签页插件也是需要id 与 锚点定位内容区域的。

### 基本格式

.tab-content：作用于内容区域容器上。

.tab-pane：作用于内容区域容器中的每个单独内容块。与tab-content结合会使得整个内容区域先默认隐藏，当标签页点击后，通过 id 寻找到其指向的内容并将其单独显示。

标签页

```html
<!--标签页区域-->
<ul class="nav nav-tabs">
	<!--data-toggle="tab" 列表的样式切换为 tab样式-->
	<!--href属性指向内容区域每个内容容器的id 定位-->
	<li class="active"><a href="#html5" data-toggle="tab">HTML 5</a></li>
	<li ><a href="#bootstrap" data-toggle="tab">Bootstrap</a></li>
	<li ><a href="#jquery" data-toggle="tab">jQuery</a></li>
	<li ><a href="#extjs" data-toggle="tab">Extjs</a></li>
</ul>
```



内容区域

```html
<!--内容区域-->
<div class="tab-content" style="padding: 10px;">
	<!--为每个内容区域单独设定id以便标签项目寻找-->
	<!--tab-pane：将内容默认隐藏-->
	<div id="html5" class="tab-pane">
		<p>标准通用标记语言下的一个应用 HTML 标准自 1999 年 12 月发布的 HTML4.01 后，后继的 HTML5 和其它标准被束之高阁，为了推动 Web 标准化运动的发展，一些公司联 合起来，成立了一个叫做 Web Hypertext Application Technology Working Group （Web 超文本应用技术工作组 -WHATWG） 的组织。WHATWG 致力于 Web 表单和应用程序， 而 W3C（World Wide Web Consortium，万维网联盟） 专注于 XHTML2.0。在 2006 年，双方决定进行合作，来创建一个新版本的 HTML。</p> 
	</div>
			
	<div class="tab-pane" id="bootstrap">
		<p>Bootstrap，来自 Twitter，是目前很受欢迎的前端框架。Bootstrap 是基 于 HTML、CSS、JAVASCRIPT 的，它简洁灵活，使得 Web 开发更加快捷。[1] 它由 Twitter 的设计师 Mark Otto 和 Jacob Thornton 合作开发，是一个 CSS/HTML 框架。Bootstrap 提供了优雅的 HTML 和 CSS 规范，它即是由动态 CSS 语言 Less 写成。Bootstrap 一经推出 后颇受欢迎，一直是 GitHub 上的热门开源项目，包括 NASA 的 MSNBC（微软全国广播公司） 的 Breaking News 都使用了该项目。[2] 国内一些移动开发者较为熟悉的框架，如 WeX5 前端开源框架等，也是基于 Bootstrap 源码进行性能优化而来。[3] </p> 
	</div>
			
	<div class="tab-pane" id="jquery">
		<p>JQuery 是继 prototype 之后又一个优秀的 Javascript 库。它是轻量级的 js 库 ，它兼容 CSS3，还兼容各种浏览器（IE 6.0+, FF 1.5+, Safari 2.0+, Opera 9.0+）， jQuery2.0 及后续版本将不再支持 IE6/7/8 浏览器。jQuery 使用户能更方便地处理 HTML （标准通用标记语言下的一个应用）、events、实现动画效果，并且方便地为网站提供 AJAX 交互。jQuery 还有一个比较大的优势是，它的文档说明很全，而且各种应用也说得很详细， 同时还有许多成熟的插件可供选择。jQuery 能够使用户的 html 页面保持代码和 html 内容 分离，也就是说，不用再在 html 里面插入一堆 js 来调用命令了，只需要定义 id 即可。</p> 
	</div>
			
	<div class="tab-pane" id="extjs">
		<p>ExtJS 可以用来开发 RIA 也即富客户端的 AJAX 应用，是一个用 javascript 写的，主要用于创建前端用户界面，是一个与后台技术无关的前端 ajax 框架。因此，可以 把 ExtJS 用在.Net、Java、Php 等各种开发语言开发的应用中。ExtJs 最开始基于 YUI 技 术，由开发人员 JackSlocum 开发，通过参考 JavaSwing 等机制来组织可视化组件，无论 从 UI 界面上 CSS 样式的应用，到数据解析上的异常处理，都可算是一款不可多得的 JavaScript 客户端技术的精品。</p> 
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190417192815.png)

### 设置淡入淡出效果

.fade：作用于每个子内容区域容器上，表示在切换显示/隐藏模式时添加淡入淡出效果。

.active：作用于第一个内容容器身上，表示默认显示。

.in：表示设置容器透明度为1。opacity:1;

举例：

```html
<div id="html5" class="tab-pane fade in active">
    ...
</div>
```



### JavaScript 方式

如果使用JavaScript来控制标签页对内容的切换，那么可以通过 tab()方法，此时<a> 标签即不需要使用data-target属性了。

举例：

```javascript
$(function (){
	$("#nav a").on("click",function (e){
		e.preventDefault()
//		传入参数show ,每点击一次标签页为其 href 属性指向的内容容器显示.
		$(this).tab("show")
	})
})
```



### 事件

标签页插件提供了两种事件，以便于开发使用。

| 事件类型     | 描述                        |
| ------------ | --------------------------- |
| show.bs.tab  | 在调用 tab 方法时执行此事件 |
| shown.bs.tab | 在显示整个标签时执行此事件  |

举例：

```javascript
$("#nav a").on("show.bs.tab",function (){
	alert("一个内容即将要展示...")
})
				
$("#nav a").on("shown.bs.tab",function (){
	alert("标签页指向的内容加载完毕。")
})
```



## 工具提示插件

工具提示指的是当用户鼠标移动到指定元素时，会显示相关的提示语框。

### 基本格式

tooltip：工具提示样式。使用data-toggle属性设置，实现工具提示插件的工具提示功能。**显示元素的 title 属性定义的内容**

注意：工具提示框会依据元素的类型来设定显示的位置，如果元素是块级元素，占据一行，提示框会显示在一行的水平居中处，如果元素是行级元素，则直接显示在元素的水平居中处。【也就是显示在元素宽度的居中处，块级元素占满一行，所以显示在一行的居中处，行级元素自身宽度等于内容宽高，所以显示在内容/元素的居中处】。

要实现鼠标移入元素，提示框显示的效果，还要配合JavaScript的函数来完成。

tooltip(); 工具提示函数，使用元素本身调用，配合data-toggle【data-toggle属性其实就是调用的此函数】属性。

举例：

```html
<span data-toggle="tooltip" title="超文本标识符">HTML 5</span>
<script>
	$("span").tooltip()
</script>
```

效果：

![](bootstrap-media\QQ截图20190417195134.png)

### 各种重要属性

工具提示插件为元素提供了很多属性来配合提示框的样式。具体如下：

data-animation ：默认true，在tooltip 元素身上定义提示框的淡入淡出动画，如果为false，则取消淡入淡出动画。

data-html：默认false，不允许提示内容格式为 HTML，如果设置为 true，那么元素的title相关属性设置的文本内容，如果出现 <b>..<b>这种HTML格式的内容，那么会将其直接解析为HTML DOM元素显示在页面上。

举例：

```html
<span href="#" data-toggle="tooltip" title="<button>超文本标识符</button>" data-html="true">HTML 5</span>
<!--将title属性定义的内容解析成HTML格式元素-->
```

效果：

![](bootstrap-media\QQ截图20190417202531.png)

##### data-placement：

​	默认值 top。

​	作用：设置提示框的位置。

​	可取值：left right bottom  和 auto。

​	描述：如果设置为 auto 提示框会自动调整合适的位置进行显示，如果是auto  left ，提示框则会尽量在左边显示，但如果左边不行就右边。

##### data-original-title ：

​	默认空字符串。

​	作用：设置提示语的内容。

​	描述：优先级比 title属性低，如果title 与 data-original-title 同时设置，那么优先选择 title  中的内容显示。

##### data-trigger ：

​	默认值 hover focus【表示鼠标悬停或元素获取焦点就显示提示框】。其他值为 click manual【自定义其他触发方式】。

​	作用：表示怎么触发 tooltip 提示框。

​	描述：设置 多个值 使用空格隔开，manual 手动不能和 其他值同时设置。

##### data-delay：

​	默认值  0。

​	作用：表示延迟触发 tooltip，以毫秒为单位。

​	描述：如果传数字则表示 show  或  hide  的毫秒数，不能同时传入两个数字。如果想要同时设置提示框的显示与隐藏的延迟时间，可以传入对象，结构为{show:500,hide:100}。

##### data-selector

​	 默认 空。

​	作用：可以选择绑定指定的选择器。

​	描述：如果一个页面中有多个相同元素，并且都有提示框的功能，此时就要通过此属性给指定的元素设定指定的提示框功能，让提示框只针对于指定元素有效。注意：此属性一般以JavaScript 的 tooltip 函数中使用，并且使用此属性指定一个元素，**还需要此元素的父元素来调用 tooltip() 函数，并判断是否有此元素存在，有则指定，没有则不指定。所以一般有多个有提示框功能的元素时，都给它加个父容器，以便判断**

​	举例：

HTML

```html
<section id="father">
	<strong rel="tooltip" data-toggle="tooltip" title="超文本标识符" style="margin-right: 50px;">HTML 5</strong>
	<strong data-toggle="tooltip" title="超文本标识符">HTML 5</strong>
</section>

```

JavaScript

```javascript
$("#father").tooltip({
	selector:"strong[rel=tooltip]"
})
```



##### data-container

​	默认值 false。

​	作用：将 tooltip 附加到特定的元素上。比 如组合按钮组提示，容器不够，可以附加 body 上。 container : 'body'

​	描述：表示如果提示框组件所在的依靠范围不够提示框显示从而导致了提示框提示的内容样式不够理想，这时候可以通过此属性设定将 提示框显示的依靠范围转为其他元素范围上。

​	举例：

​		使用前范例：

![](bootstrap-media\QQ截图20190417211956.png)

​		使用后范例：

HTML

```html
<section class="btn-group">
	<button class="btn btn-default" data-toggle="tooltip" title="超文本标识符"  >左		</button>
	<button class="btn btn-default" data-toggle="tooltip" title="超文本标识符"  >中		</button>
	<button class="btn btn-default" data-toggle="tooltip" title="超文本标识符"  >右		</button>
</section>
```

JavaScript 

```javascript
$("button").tooltip({
	container:"body"
    //将元素提示框显示的依靠范围提升到 body 范围
})
```

效果：

![](bootstrap-media\QQ截图20190417212355.png)



##### data-template

​	作用：更改提示框的 HTML 提示语的模版。

​	默认值为：<div class='tooltip'><div class='tooltip-arrow'></div><div class='tooltip-inner'></div></div>。

​	描述 ：此属性的值不更改，因为提示框的内容显示就是通过此属性来默认完成的。



##### 案例

提示框元素

```html
<a href="#" rel="tooltip" data-toggle="tooltip" title="超文本标识符"
   data-animation="true" data-html="false"  data-placement="auto" 
   data-trigger="hover focus" data-delay = "500" 
   data-template="<button>超文本标识符123</button>" >HTML 5 </a>
```

tooltip函数：

```html
$("a").tooltip()
```

效果：
![](bootstrap-media\QQ截图20190417205206.png)

##### JavaScript 方式

使用JavaScript 方式，将data-* 属性以对象的形式传入 tooltip 函数中，照样可以实现相同的效果。

格式：在使用传参的时候，每个data-* 属性的命名去掉 data- ，以后面的名称命名。 属性名: 属性值。

举例：

HTML

```html
<span data-toggle="tooltip" title="超文本标识符">HTML 5</span>
```



JavaScript

```javascript
$("span:eq(1)").tooltip({
	animation: true,//提示框添加淡入淡出效果
	trigger:"hover focus",//以鼠标悬停，获取焦点的方式触发显示提示框
	placement:"auto left",//提示框的位置默认自动设定，优先left左边
	delay : {show:500,hide:100}//提示框的显示延迟为500毫秒，隐藏为100毫秒
	//	注意:由于original-title 的 - 符号不符合命名规范,所以没有此属性添加
})
```

效果：

![](bootstrap-media\QQ截图20190417195134.png)

### 参数方法

工具提示插件在JavaScript提供了四种状态控制方法，可以通过这些方法控制提示框的状态。如下：

show：让提示框显示

hide：让提示框隐藏

toggle：显示/隐藏切换

destroy ：隐藏并销毁提示框。 

以上方法都是通过传参的形式传入到 tooltip()  函数中以调用相应功能。

举例：

HTML

```html
<span id="ones" data-toggle="tooltip" title="超文本标识符" data-trigger="click" >HTML 5</span>

<section id="sec" class="btn-group">
	<button class="btn btn-primary">显示提示框</button>
	<button class="btn btn-default">隐藏提示框</button>
	<button class="btn btn-info">提示框 显示/隐藏切换</button>
	<button class="btn btn-danger">隐藏并销毁提示框</button>
</section>
```

JavaScript

```javascript
			
//			显示提示框
			$("#sec > button:eq(0)").on("click",function (){
				$("#ones").tooltip("show")
			})
			
//			隐藏提示框
			$("#sec > button:eq(1)").on("click",function (){
				$("#ones").tooltip("hide")
			})
			
//			显示/隐藏切换 提示框
			$("#sec > button:eq(2)").on("click",function (){
				$("#ones").tooltip("toggle")
			})
			
//			隐藏并销毁提示框元素
			$("#sec > button:eq(3)").on("click",function (){
				$("#ones").tooltip("destroy")
			})
```



### 事件

提示框插件提供了四种事件，来控制当提示框状态改变时所做出的逻辑处理。

如：

分别表示为：显示前，显示后，隐藏前，隐藏后

| 事件类型          | 描述                           |
| ----------------- | ------------------------------ |
| show.bs.tooltip   | 在 show 方法调用时立即触发     |
| shown.bs.tooltip  | 在提示框完全显示给用户之后触发 |
| hide.bs.tooltip   | 在 hide 方法调用时立即触发     |
| hidden.bs.tooltip | 在提示框完全隐藏之后触发       |

举例：

HTML

```html
<span id="ones" data-toggle="tooltip" title="超文本标识符" data-trigger="click" >HTML 5</span>
```

JavaScript

```javascript
			$("#ones").on("show.bs.tooltip ",function (){
				alert("提示框即将显示")
			})
			
			$("#ones").on("shown.bs.tooltip ",function (){
				alert("提示框显示了")
			})
			
			$("#ones").on("hide.bs.tooltip ",function (){
				alert("提示框即将隐藏")
			})
			
			$("#ones").on("hidden.bs.tooltip ",function (){
				alert("提示框隐藏了")
			})
```



## 弹出框插件

弹出框插件指的是元素本身的更具体的描述信息，一般隐藏，只有当用户鼠标悬停或其他动作触发时才会显示。

### 基本格式

popover ：代表弹出框，使用初始化参数或data-toggle都使用此参数为值。

popover()：弹出框的初始化函数，使用此函数初始化弹出框的状态以及样式等配置。

元素的弹出框默认显示在右侧。

HTML

```html
<button class="btn btn-primary" data-toggle="popover" title="Bootstrap" data-content="这是一个弹出框">点击显示/隐藏弹出框</button>
```

JavaScript 初始化函数

```javascript
$("button").popover();//初始化函数
```

![](bootstrap-media\QQ截图20190417222120.png)

### 重要属性



弹出框插件有很多属性来配置提示的显示，并且弹出框插件的属性大致都与工具提示插件一样，具体如下：
弹出框依靠元素的 title 属性显示弹出框标题内容

##### data-animation

​	默认 true，在 popover 上应用一个 CSS fade 动画。 如果设置 false，则不应用。

##### data-html

​	默认 false，不允许提示内容格式为 html。如果设置 为 true，则可以设置 html 格式的提示内容。

##### data-placement

​	默认值 top，还有 bottom、left、right 和 auto。 如果auto会自行调整合适的位置，如果是auto left 则会尽量在左边显示，但左边不行就靠右边。 data-selector 默认 false，可以选择绑定指定的选择器。 data-original-title 默认空字符串，弹出框的标题。优先级比 title 低 title 默认字空符串，弹出框的标题。

##### data-trigger

​	默认值 click，表示怎么触发 popover，其他值为： hover、focus、manual。多个值用空格隔开，manual 手动不能和其他同时设置。

##### data-delay

​	默认值 0，延迟触发 popover(毫秒)，如果传数字则， 表示 show/hide 的毫秒数，如果传对象，结构为： {show:500,hide:100}

##### data-container

​	默认值 false，将 popover 附加到特定的元素上。比 如组合按钮组提示，容器不够，可以附加 body 上。 container : 'body'

##### data-template

​	更改提示框的 HTML 提示语的模版，默认值为：

​	<div class="popover">

​		<div class="arrow"></div>

​		<h3 class="popover-title"></h3>

​		<div class="popover-content"></div>

​	</div> 

##### title 

​	默认值为空、

​	作用：设置弹出框中的标题内容

##### data-content 

​	默认值为空。 

​	作用：设置提示框中的主体内容

##### data-viewport 

​	作用：设置外围容器的边际。

​	描述：可以设置提示框的显示依据为父容器的边框边际。

举例：

```html
<div id="fa">
	<button class="btn btn-primary" data-toggle="popover" title="Bootstrap" data-content="这是一个弹出框" data-viewport="#fa">点击显示/隐藏弹出框</button>
</div>
<script>
	$("button").popover();//初始化函数
</script>
```

范例：![](bootstrap-media\QQ截图20190417232928.png)

data-viewport 属性也可以通过JavaScript 方式完成，就可以将data-viewport属性去掉了,并且 通过padding 来设置提示框依据父容器边框的边距。

用法1：

```javascript
$("button").popover({
	viewport:"#fa"
	//指定父容器的 id ，让 id 指向的父容器来规定提示框的显示依据
});//初始化函数
```



用法2：

```javascript
$("button").popover({
		viewport:{
			selector:"#fa",
			padding:10
//			添加10px 的边距,提示框与父容器会以10px 的边距进行显示
		}
});//初始化函数
```

效果：

![](bootstrap-media\QQ截图20190417233424.png)

### JavaScript 方式

使用JavaScript 方式也可以实现同样的功能，通过传参的方式，将指定的参数以对象的形式传递给popover() 初始化函数。

具体参数如下：

//显示 $('button').popover('show'); 

//隐藏 $('button').popover('hide'); 

//反转显示和隐藏 $('button').popover('toggle'); 

//隐藏并销毁 $('button').popover('destroy');

举例：

提示框

```html
<div id="fa">
	<button class="btn btn-primary" data-toggle="popover" title="Bootstrap" data-content="这是一个弹出框">点击显示/隐藏弹出框</button>
</div>
```

控制按钮组

```html
<div id="Sele">
	<button class="btn btn-primary">显示提示框</button>
	<button class="btn btn-default">隐藏提示框</button>
	<button class="btn btn-info">显示/隐藏提示框</button>
	<button class="btn btn-danger">隐藏并销毁提示框</button>
</div>
```

JavaScript 

```javascript
			//	显示提示框
			$("#Sele > button:eq(0)").on('click',function (){
				$("#fa > button").popover("show")
			})
			
			//	隐藏提示框
			$("#Sele > button:eq(1)").on('click',function (){
				$("#fa > button").popover("hide")
			})
			
			//	显示/隐藏提示框
			$("#Sele > button:eq(2)").on('click',function (){
				$("#fa > button").popover("toggle")
			})
			
			//	隐藏并销毁提示框
			$("#Sele > button:eq(3)").on('click',function (){
				$("#fa > button").popover("destroy")
			})
```



### 事件

提示框插件提供了四种事件以便于在提示框状态改变时对其进行一些逻辑处理。

以下事件触发事件分别为弹出前，弹出后，隐藏前，隐藏后。

| 事件类型          | 描述                               |
| ----------------- | ---------------------------------- |
| show.bs.popover   | 在调用 show 方法时触发【弹出前】   |
| shown.bs.popover  | 在显示整个弹窗时时触发【弹出后】   |
| hide.bs.popover   | 在调用 hide 方法时触发【隐藏前】   |
| hidden.bs.popover | 在完全关闭整个弹出时触发【隐藏后】 |

举例：

提示框

```html
<div id="fa">
	<button class="btn btn-primary" data-toggle="popover" title="Bootstrap" data-content="这是一个弹出框">点击显示/隐藏弹出框</button>
</div>
```



JavaScript 

```javascript
//			事件
			$('#fa > button').on('show.bs.popover',function (){
				alert("弹出框即将显示...")
			})
			
			$('#fa > button').on('shown.bs.popover',function (){
				alert("弹出框显示了...")
			})
			
			$('#fa > button').on('hide.bs.popover',function (){
				alert("弹出框即将隐藏...")
			})
			
			$('#fa > button').on('hidden.bs.popover',function (){
				alert("弹出框隐藏了...")
			})
```



## 按钮插件

按钮插件的作用就是让按钮呈现出不同的状态，加强用户体验。

### 基本格式

data-toggle="button"：实现按钮的选中状态。

注：在 Firefox 多次页面加载时，按钮可能保持表单的禁用或选择状态。解决方案是： 添加 autocomplete="off"

案例：

```html
<button class="btn btn-default" data-toggle="button" autocomplete="off">按钮</button>
```

效果：

![](bootstrap-media\QQ截图20190418084330.png)

### 单选按钮样式

使用 div  > label  >  input  的格式进行创建一个友好的按钮组样式。

将 div 下的label 组视为按钮组，div 为 .btn-group ，使用data-toggle="buttons"，消除单选按钮的按钮样式，label 组可以设置为按钮的样式.btn .btn-default... 以表示为一个按钮组。


举例：

```html
<!--单选按钮-->
<div class="btn-group" data-toggle="buttons">
	<label class="btn btn-primary active">
		<input type="radio" name="sex" autocomplete="off" checked="checked" />男
	</label>
			
	<label class="btn btn-primary">
		<input type="radio" name="sex" autocomplete="off" checked="checked"/>女
	</label>
</div>
```

效果：

![](bootstrap-media\QQ截图20190418085217.png)

### 复选按钮样式

复选按钮样式与单选按钮样式一致，DOM结构，样式几乎没区别。

举例：

```html
<!--复选按钮-->
<div class="btn-group" data-toggle="buttons">
	<label class="btn btn-primary active">
		<input type="checkbox" name="sex" autocomplete="off" checked="checked" />体育
	</label>
	<label class="btn btn-primary active">
		<input type="checkbox" name="sex" autocomplete="off" checked="checked" />音乐
	</label>
	<label class="btn btn-primary active">
		<input type="checkbox" name="sex" autocomplete="off" checked="checked" />英语
	</label>
	<label class="btn btn-primary active">
		<input type="checkbox" name="sex" autocomplete="off" checked="checked" />美术
	</label>
</div>
```

效果：

![](bootstrap-media\QQ截图20190418085806.png)

### 加载状态样式

data-loading-text：表示可以通过 按钮插件提供的button() 方法动态更改按钮的内容。其中loading为自定义属性。

button()；按钮插件提供的方法，可以对按钮组件进行一些状态控制，例如：button("loading")则表示将掺有loading属性其对应的属性值变为按钮的内容。	

举例：

HTML

```html
<button id="myButton" class="btn btn-primary" data-loading-text="Loading" autocomplete="off"> 提交</button>
```

button() 方法

```javascript
$("#myButton").on("click",function (){
				var btn = $(this).button("loading")
				setTimeout(function (){
					btn.button("reset")
				},1000)
			})
```

效果：点击提交按钮后显示正在加载数据

![](bootstrap-media\QQ截图20190418094031.png)

### button()方法

按钮插件提供的JavaScript 方法，可以往其中传入参数以代替data-toggle属性。

参数分别为：

reset 重置按钮的状态为原始状态

toggle  代替 data-toggle="button" 属性，让按钮插件与按钮组件配合使用。

string：例如：button("loading")则表示将掺有loading属性其对应的属性值变为按钮的内容。	

举例:

```html
<div id="box" class="btn-group">
	<button class="btn btn-primary">选中按钮样式</button>
	<button class="btn btn-primary">重置按钮</button>
	<button class="btn btn-primary" data-loading-text="Loading">加载数据</button>
</div>
```

button()  方法

```javascript
			$("#box > button:eq(0)").on("click",function (){
				$(this).button("toggle")
			})
			
			$("#box > button:eq(1)").on("click",function (){
				$("#box > button:eq(2)").button("reset")
			})
			
			$("#box > button:eq(2)").on("click",function (){
				var btn = $(this).button("loading")
				setTimeout(function (){
					btn.button("reset")
				},1000)
			})
```



## 折叠插件

折叠插件指的是定义一个标签项目，标签中的子项目指定内容区域容器中的某个内容区域，当用户点击标签子项目时，其指向的内容区域会展开显示。

### 基本格式

data-toggle="collapce" ：表示标签项目控件实现的是折叠插件功能。

data-target="id名"：通过指定某个内容区域容器的 Id 名称，将其内容展示。

.collapse：表示要成为折叠插件控件【标签项目】所指定展开时执行的CSS效果样式，会将内容默认隐藏。

举例：

触发器

```html
<button class="btn btn-primary" data-toggle="collapse" data-target="#content"> 点击展开/隐藏内容 </button>
```

内容区域：

```html
<div class="collapse" id="content">
    <div class="well"> Bootstrap 是 Twitter 推出的一个用于前端开发的开源工具包。它由 Twitter 的设计师 Mark Otto 和 Jacob Thornton 合作开发,是一个 CSS/HTML 框架。目 前,Bootstrap 最新版本为 3.0 。 </div> 
</div>
```

效果：

![](bootstrap-media\QQ截图20190418192005.png)

### 手风琴折叠案例

实现手风琴折叠效果，需要通过面板组件panel 来共同实现。

思路：通过定义.panel-group面板组件组，每个子面板部件作为内容区域被指定子项目指向。

每个子面板部件添加一个 id ，被指定子项目的 href 属性指向，作用是 以便于定位，如第一个子项目href属性定位第一个面板内容的id名称 ，当点击第一个子项目时展示第一个内容区域。

data-parent="#.."：如果一个区域中，只能展示一个内容区域，让其他控件 的内容区域都隐藏【手风琴效果】，可以为每个控件添加此属性并填入 父容器的id名。默认值为 false。

data-toggle：如果前面加 data-*，设置'collapse'表示实现折 叠；如果是 JavaScript 中的属性，默认为 true， 实现反转。

.panel-collapse ：配合面板组件使用，实现面板作为内容区域，让其面板中的内容首先隐藏。

.collapse ：作用于内容容器上，表示为 display:none；将内容区域隐藏。

.in：作用于内容容器上，表示为用户点击控件时，为内容区域添加 display:block; 样式，先内容区域显示。



```html
<!--手风琴案例-->
<div class="panel-group" id="accordion">
    <!--第一个控件与其对应的内容区域-->
	<div class="panel panel-default">
		<div class="panel-heading">
			<a href="#collapseOne" data-toggle="collapse" data-parent="#accordion">
				<h4 class="panel-title">点击展示/隐藏第一个内容区域</h4>
			</a>
		</div>
        
        <div id="collapseOne" class="panel-collapse collapse">
			<div class="panel-body">
				这里是第一部分
			</div>
		</div>
	</div>
    
    <div class="panel panel-default">
		<div class="panel-heading">
			<a href="#collapseTwo" data-toggle="collapse" data-parent="#accordion">
				<h4 class="panel-title">点击展示/隐藏第二个内容区域</h4>
			</a>
		</div>
					
		<div id="collapseTwo" class="panel-collapse collapse">
			<div class="panel-body">
				这里是第二部分
			</div>
		</div>
	</div>
				
	<div class="panel panel-default">
		<div class="panel-heading">
			<a href="#collapseThree" data-toggle="collapse" data-parent="#accordion">
				<h4 class="panel-title">点击展示/隐藏第三个内容区域</h4>
			</a>
		</div>
					
		<div id="collapseThree" class="panel-collapse collapse">
			<div class="panel-body">
				这里是第三部分
			</div>
		</div>
	</div>
				
	<div class="panel panel-default">
		<div class="panel-heading">
			<a href="#collapseFour" data-toggle="collapse" data-parent="#accordion">
				<h4 class="panel-title">点击展示/隐藏第四个内容区域</h4>
			</a>
		</div>
					
		<div id="collapseFour" class="panel-collapse collapse">
			<div class="panel-body">
				这里是第四部分
			</div>
		</div>
	</div>
</div>
```

效果：

![](bootstrap-media\QQ截图20190418195659.png)

#### JavaScript 方式

折叠插件提供了JavaScript的实现方式，使用JavaScript方式之后，控件的data-toggle和data-parent可以去掉前面的data- 以对象的形式传入collapse() 函数中。

collapse ()：折叠插件的初始化函数，用于传参以及控制折叠插件的状态。作用于内容容器身上。

缺点：前几次点击会感觉有差异效果，多点几次就可以了。

举例：

```javascript
//将项目控件的data-parent: 属性都去掉。
$("#collapseOne,#collapseTwo,#collapseThree,#collapseFour").collapse({
		parent:"#accordion"
})
```

### 方法

折叠插件提供了一些方法以控制折叠组件的状态。

hide：表示隐藏内容区域

show：表示显示内容区域

toggle：表示显示/隐藏内容区域切换

举例：

控制器：

```html
<button class="btn btn-danger" data-toggle="collapse">显示第一块内容</button>
<button class="btn btn-danger" data-toggle="collapse">隐藏第一块内容</button>
<button class="btn btn-danger" data-toggle="collapse">显示/隐藏第一块内容</button>
```



控制流程：

```javascript
			//显示
			$('button:eq(0)').on('click', function () { 
				$('#collapseOne').collapse('show'); 
			});
			
			//隐藏
			$('button:eq(1)').on('click', function () { 
				$('#collapseOne').collapse('hide'); 
			});
			
			// 显示/隐藏切换
			$('button:eq(2)').on('click', function () { 
				$('#collapseOne').collapse('toggle'); 
			});
```



### 事件

折叠插件提供了四种事件。作用于内容区域容器身上，以控制当**内容区域的状态**改变时所对其进行的逻辑处理

分别表示 显示前，显示后，隐藏前，隐藏后

| 事件类型           | 描述                                       |
| ------------------ | ------------------------------------------ |
| show.bs.collapse   | 在 show 方法调用时立即触发 【显示前】      |
| shown.bs.collapse  | 折叠区完全显示出来是触发【显示后】         |
| hide.bs.collapse   | 在 hide 方法调用时触发【隐藏前】           |
| hidden.bs.collapse | 该事件在折叠区域完全隐藏之后触发【隐藏后】 |

举例：

```javascript
//其他雷同
$('#collapseOne').on('show.bs.collapse', function () { 
    alert('第一个内容展开了..'); 
});
```



## 轮播插件

轮播插件指的就是轮播器，可以通过轮播器实现轮播图效果。

### 基本格式

轮播插件的HTML 基本格式如下：

```html
<!--轮播器的父容器-->
<div >
    <!--表示轮播图下面的小导航按钮，用于切换图片-->
    <ol>
        <li></li>
        <li></li>
        <li></li>
    </ol>
    <!--用于放置图片的区域-->
    <div>
        <div><img src=""></div>
        <div><img src=""></div>
        <div><img src=""></div>
    </div>
    <!--用于设定左右切换的部件-->
    <a href="#"></a>
    <a href="#"></a>
</div>
```



### 实现过程

##### 第一步【父容器】

​	为父容器添加 carousel slide 两个样式。

- .carousel ：表示将父容器实现position: relative; 相对定位效果。

- .slide：表示父容器为轮播插件，可以实现轮播效果，需要与子元素的其他属性配合使用。

- data-ride="carousel"：设定轮播器为当加载页面完自轮播。**默认每 5秒切换一次图片。**

  - 举例：

  - ```html
    <div class="carousel slide" data-ride="carousel">
    	...
    </div>
    ```

注意：为了防止图片之间有空白间距，有必要时可以为父容器添加width，属性值为图片的width值，以限定容器的大小为图片大小。

##### 第二步【内容区域】

​	为图片内容区域的div父容器添加.carousel-inner 类样式。再使用 div 将 img 包裹。

​	每个div都作为轮播项目中的子项目，子项目添加 item 类样式，表示.carousel-inner 容器下的子项目。

- .carousel-inner ：将每个图片元素定位到当前. carousel 顶部父容器身上。

- .item：作用于图片的直接父元素，表示设置图片轮播的动画效果。

- .active：表示显示图片，每当切换图片都会为相应的图片添加active样式。

  - 举例：

  - ```html
       <!--图片 区域-->
       			<div class="carousel-inner">
       				<div class="item active">
       					<img src="../html/image/lunbo_banner1.jpg" />
       				</div>
       				
       				<div class="item">
       					<img src="../html/image/lunbo_banner2.jpg" />
       				</div>
       				
       				<div class="item">
       					<img src="../html/image/lunbo_banner3.jpg" />
       				</div>
       				
       				<div class="item">
       					<img src="../html/image/lunbo_banner4.jpg" />
       				</div>
       			</div>
       ```



##### 第三步【导航按钮区域】

​	为 ol 导航按钮列表父容器定义.carousel-indicators类样式，设置导航列表为绝对定位，以及宽高等样式。

​	为 li 按钮列表元素分别定义data-target属性，指向.carousel 顶部父容器的 id 名称，表示导航按钮样式是在此容器下进行的、之后再为其分别添加data-slide-to属性，参数值为 i按钮元素的顺序，以0-*的次序添加。

- data-target="#myCarousel"属性： 表示将li 元素绑定到指定 id 定位处的容器下。

- data-slide-to="0"： 来向轮播底部创建一个原始滑动索引，data-slide-to="2"将把滑 动块移动到一个特定的索引，索引从 0 开始计数。表示按钮列表的样式以按钮顺序添加图片索引。

  - 举例：

  - ```html
    <!--导航按钮区域-->
    <ol class="carousel-indicators">
    		<!--导航按钮默认边框颜色为#fff,此处自行更改为#000-->
    	<li data-target="#myCarousel" data-slide-to="0" style="border-color: #000;"></li>
    	<li data-target="#myCarousel" data-slide-to="1" style="border-color: #000;"></li>
    	<li data-target="#myCarousel" data-slide-to="2" style="border-color: #000;"></li>
    </ol>
    ```

  


##### 第四步【左右侧切换按钮区域】

将切换按钮<a> 元素的 href 属性绑定为.carousel  顶部父容器 表示将切换按钮绑定到此容器下。

然后为其添加 data-slide 属性，左侧切换按钮属性值为 prev ，右侧切换按钮属性值为 next 。

最后为其添加.carousel-control  类样式，以及根据左右侧切换按钮分别添加left right 类样式。

- href="#myCarousel"  ：表示将切换按钮绑定到#myCarousel容器下

- data-slide=“prev”  |  data-slide=“next” ：设定切换按钮的翻页功能，prev代表上一页，next代表下一页。

- class="carousel-control left“ ：设置切换按钮为绝对定位，以及宽高等样式。

- 【&.laquo;】 表示 <  字符

- 【&.raquo;】 表示 >  字符

  - 举例：

  - ```html
    <!--切换按钮区域-->
    <a href="#myCarousel" data-slide="prev" class="carousel-control left">&laquo;</a>
    <a href="#myCarousel" data-slide="next" class="carousel-control right">&raquo;</a>
    ```

##### 第五步【文本内容区域】

​	在li 元素下使用一个 div容器设置.carousel-caption类样式并在其中设置文本内容。

.carousel-caption：表示在每个li元素定义一个文本容器。

##### 总代码案例

```html
<div id="myCarousel" class="carousel slide" style="width: 750px;margin: 0 auto;">
	<!--导航按钮区域-->
	<ol class="carousel-indicators">
		<!--导航按钮默认边框颜色为#fff,此处自行更改为#3C3C3C-->
		<li data-target="#myCarousel" data-slide-to="0" style="border-color: #3C3C3C;"></li>
		<li data-target="#myCarousel" data-slide-to="1" style="border-color: #3C3C3C;"></li>
		<li data-target="#myCarousel" data-slide-to="2" style="border-color: #3C3C3C;"></li>
			</ol>
    
	<!--图片 区域-->
	<div class="carousel-inner">
		<div class="item active">
			<img src="../html/image/lunbo_banner1.jpg" />
		</div>
				
		<div class="item">
			<img src="../html/image/lunbo_banner2.jpg" />
		</div>
				
		<div class="item">
			<img src="../html/image/lunbo_banner3.jpg" />
		</div>
				
		<div class="item">
			<img src="../html/image/lunbo_banner4.jpg" />
		</div>
	</div>
			
	<!--切换按钮区域-->
	<a href="#myCarousel" data-slide="prev" class="carousel-control left">&laquo;</a>
	<a href="#myCarousel" data-slide="next" class="carousel-control right">&raquo;</a>
</div>
```



最终效果：

![](bootstrap-media\QQ截图20190418213518.png)

### 自定义属性

轮播插件提供了三种自定义属性，如下：

##### data-interval

​	作用：设置每一次轮播切换的时间延迟。

​	描述：默认值 5000，幻灯片的等待时间(毫秒)。如果为 false，轮播将不会自动开始循环。

##### data-pause

​	作用：设置轮播图暂停轮播效果的方式。

​	描述：默认鼠标停留在幻灯片区域(hover)即暂停轮播，鼠 标离开即启动轮播。

##### data-wrap 

​	默认值 true，表示轮播是否持续循环。

举例：

```html
<div id="myCarousel" class="carousel slide" style="width: 750px;margin: 0 auto;"  	data-interval="1000" data-pause="hover" data-wrap="true" data-ride="carousel">
    ...
</div>
```



#### JavaScript方式

以上属性可以通过JavaScript的方式来完成设定，去掉data- ，通过以对象的形式传参到 carousel()初始化函数中。

carousel()：轮播插件的初始化函数，由.carousel 顶部容器调用。

举例：

```javascript
$("#myCarousel").carousel({
	// 设置轮播延迟
	interval:"1000",
	//设定暂停轮播的方式
	pause:"hover",
	//设定是否循环轮播
	wrap:true
})
```



### 方法

轮播插件提供了一些方法以便于控制轮播器的状态。如下：

以下方法都是通过.carousel 顶部容器调用 carousel() 函数传入参数进去实现相应的功能。

| 方法名 | 描述                                                |
| ------ | --------------------------------------------------- |
| cycle  | 设定轮播的顺序，默认从左到右                        |
| pause  | 暂停轮播                                            |
| number | 给定指定数值参数，直接跳转到指定图片上。索引从0开始 |
| prev   | 轮播到上一张图片                                    |
| next   | 轮播到下一张图片                                    |

举例：

控件：

```html
<button class="btn btn-danger">开始轮播</button>
<button class="btn btn-danger">暂停轮播</button>
<button class="btn btn-danger">跳转到第三张</button>
<button class="btn btn-danger">上一张</button>
<button class="btn btn-danger">下一张</button>
```



JavaScript 控制器：

```javascript
			//开始轮播
			$("button:eq(0)").on("click",function (){
				$("#myCarousel").carousel("cycle")
			})
			
			//暂停轮播
			$("button:eq(1)").on("click",function (){
				$("#myCarousel").carousel("pause")
			})
			
			//直接跳转到指定索引出图片
			$("button:eq(2)").on("click",function (){
				$("#myCarousel").carousel(2)
			})
			
			//上一张
			$("button:eq(3)").on("click",function (){
				$("#myCarousel").carousel("prev")
			})
			
			//下一张
			$("button:eq(4)").on("click",function (){
				$("#myCarousel").carousel("next")
			})
```



### 事件

轮播插件提供了两种事件，以控制当轮播器状态发生改变时的一些逻辑操作，分别表示为 轮播前，轮播后。

注意：以下事件图片是否轮播完毕/开始的依据其实是当图片轮播完毕之后才判断，图片轮播延迟结束，图片开始轮播。slide.bs.carousel事件触发，下一张图片轮播开始，slid.bs.carousel 事件触发，也就是说此两个事件的触发时间间距很小。

| 方法名称          | 描述                                                      |
| ----------------- | --------------------------------------------------------- |
| slide.bs.carousel | 当调用 slide 实例方式时立即触发该事件。【轮播一张图片前】 |
| slid.bs.carousel  | 当轮播完成一个幻灯片触发该事件。【轮播完一张图片后】      |

举例：

```javascript
//轮播前
$("#myCarousel").on("slide.bs.carousel",function (){
	alert("即将轮播下一张图片..")
})

//轮播后
$("#myCarousel").on("slid.bs.carousel",function (){
	alert("上一张图片已经轮播完毕..")
})
```



## Affix附加导航插件

附加导航插件指的是在页面上的某处附加一膈导航标签区域，一般为左右侧，然后与之对应的是左右侧的内容区域，其实跟导航组件是一个操作，也是标签子项目点击定位内容区域，只不过布局不一样。

### 基本格式

```html
<nav class="wjs_nav navbar navbar-default" data-spy="affix" data-offset-top="200">
   ...
</nav>
```

### 自定义属性

##### data-spy="affix"

​	作用：表示要为指定导航栏元素添加 Affix 附加行为。

​	描述：添加此属性默认为元素添加 position:fixed属性。但是不添加left/top 属性

##### data-offset-top

​	作用：当 Affix 元素滚动到距离顶部 top 多少px的偏移量时，导航栏产生吸附行为。

​	描述：默认不写为0，则导航栏元素总是处于吸附状态

##### data-offset-bottom

​	作用：当 Affix 元素滚动到距离底部 bottom 多少px的偏移量时，导航栏产生吸附行为。

​	描述：默认不写为0，则导航栏元素总是处于吸附状态

### Affix插件配合标签页插件

附加导航插件基本上都是使用HTML 标签来实现的，它分为三部分，巨幕部分，标签页部分，内容区域部分。另外此插件的实现还通过了栅格系统的布局。

div【顶部父容器】 >  

​	div[巨幕部分] 

​	div[内容父容器]	> 

​					   div [标签页部分]  >  ul  >  li >  a 

​					   div[内容区域部分] > p ....



#### 实现流程

以下都是基于.container 响应式容器下：

##### 第一步【巨幕部分】

​	设定一个 div 容器，为其添加.jumbotron 样式，并设定相应的高度。

.jumbotron  ： 实现文本内容padding 居中，并设置容器区域的背景色等样式。

​	举例：

```html
<!--顶部父容器-->
<div class="container">
    <!--巨幕部分-->
	<div class="jumbotron" style="height: 150px;">
		<h3>Bootstrap Affix 【巨幕部分】</h3>
	</div>
    <!--以下是标签页以及内容区域部分...-->
</div>
```

##### 第二步【标签页与内容区域部分】

​	标签页以及内容区域部分都处于一个栅格系统的.row行级div容器 下，标签页与内容区域部分属于同胞元素，目的是为了使用栅格系统为标签页以及内容区域布局。例如

```html
<div class="row">
    里面是标签页以及内容区域部分...
</div>
```

##### 	内容区域部分

​		内容区域部分只需要一个表示列级元素的div 父容器以及一些标题/文本元素即可。而为了实现标签锚点定位功能，标题部分各自创建相应的 id  名称 以便于被 标签子项目定位。

​	举例：

```html
<div class="col-xs-9"> <!--表示占据9列空间-->
		<h3 id="section-1">第一部分</h3>
		<p>标准通用标记语言下的一个应用 HTML 标准自 1999 年 12 月发布的 HTML4.01 后，后继的 HTML5 和其它标准被束之高阁，为了推动 Web 标准化运动的发展，一些公司联 合起来，成立了一个叫做 Web Hypertext Application Technology Working Group （Web 超文本应用技术工作组 -WHATWG） 的组织。WHATWG 致力于 Web 表单和应用程序， 而 W3C（World Wide Web Consortium，万维网联盟） 专注于 XHTML2.0。在 2006 年，双方决定进行合作，来创建一个新版本的 HTML。</p> 
					
	<h3 id="section-2">第二部分</h3>
	<p>Bootstrap，来自 Twitter，是目前很受欢迎的前端框架。Bootstrap 是基 于 HTML、CSS、JAVASCRIPT 的，它简洁灵活，使得 Web 开发更加快捷。[1] 它由 Twitter 的设计师 Mark Otto 和 Jacob Thornton 合作开发，是一个 CSS/HTML 框架。Bootstrap 提供了优雅的 HTML 和 CSS 规范，它即是由动态 CSS 语言 Less 写成。Bootstrap 一经推出 后颇受欢迎，一直是 GitHub 上的热门开源项目，包括 NASA 的 MSNBC（微软全国广播公司） 的 Breaking News 都使用了该项目。[2] 国内一些移动开发者较为熟悉的框架，如 WeX5 前端开源框架等，也是基于 Bootstrap 源码进行性能优化而来。[3] </p> 
				
	<h3 id="section-3">第三部分</h3>
	<p>近几年随着 jQuery、Ext 以及 CSS3 的发展，以 Bootstrap 为代表的前端 开发框架如雨后春笋般挤入视野，可谓应接不暇。不论是桌面浏览器端还是移动端都涌现出 很多优秀的框架，极大丰富了开发素材，也方便了大家的开发。这些框架各有特点，本文对 这些框架进行初步的介绍与比较，希望能够为大家选择框架提供一点帮助，也为后续详细研 究这些框架的抛砖引玉。</p> 
			
	<h3 id="section-4">第四部分</h3>
	<p>ExtJS 可以用来开发 RIA 也即富客户端的 AJAX 应用，是一个用 javascript 写的，主要用于创建前端用户界面，是一个与后台技术无关的前端 ajax 框架。因此，可以 把 ExtJS 用在.Net、Java、Php 等各种开发语言开发的应用中。ExtJs 最开始基于 YUI 技 术，由开发人员 JackSlocum 开发，通过参考 JavaSwing 等机制来组织可视化组件，无论 从 UI 界面上 CSS 样式的应用，到数据解析上的异常处理，都可算是一款不可多得的 JavaScript 客户端技术的精品。</p> 
</div>
```

效果：

![](bootstrap-media\QQ截图20190419103104.png)

##### 标签页部分

​		标签页部分的定义使用div >  ul > li >a  的格式。

​		其中div  属于标签页部分的直接父容器，使用col-xs-* 栅格系统的列级元素布局，目的是让标签页部分占据多少列的空间。**重要：为表示标签页部分的直接父容器添加 id 以被顶层父容器定位实现在滚动时标签页的定位效果。**

​		之后是 ul 标签列表部分，ul 是标签页元素本身，依据情况而定为其添加 nav nav-pills nav-stacked 等导航组件的类样式。重要：为 ul 列表元素添加data-spy="affix" 属性 表示实现附加导航功能，让其display:fiex 固定定位，之后再添加data-offset-top属性，根据情况而设定标签页列表在滚动时距离顶部多少px。

- ​		data-spy="affix"：附加导航插件的专属自定义属性，表示实现**固定定位**以及导航功能。
	 ​		data-offset-top | bottom ="150"：表示在滚动时，标签页距离顶部/底部150px偏移量。设置为top，在滚动时，标签页会定位在top顶部，如果是bottom，则反之定位到底部，只不过偏移量指的是定位到顶部/底部时，标签页与顶部/底部的距离。

			最后是li  标签子项目部分，标签子项目只需要添加文本内容以及 <a> 标签的href属性指向内容区域的锚点 id 名称即可。

举例：

```html
<!--直接父容器设置 id 以便于被顶部父容器定位-->
<div class="col-xs-3" id="myScrollspy">
	<ul class="nav nav-pills nav-stacked" data-spy="affix" data-offset-top="150">
		<li class="active"><a href="#section-1">第一部分</a></li>
        <!--实现对内容区域部分的锚点定位-->
		<li><a href="#section-2">第二部分</a></li>
		<li><a href="#section-3">第三部分</a></li>
		<li><a href="#section-4">第四部分</a></li>
	</ul>
</div>
```

效果：

![](bootstrap-media\QQ截图20190419103945.png)

##### 最后一步【顶部父容器】

​	在实现以上功能之后，还需要对最顶级的父容器<body> 标签进行一些属性设定。由于涉及到滚动监听插件的使用，所以将 data-spy="scroll" 与 data-target="标签页的id 名称" 添加到 <body> 标签身上，表示为要对 data-target 指向的标签页进行滚动监听。

##### 总代码

```html
<style>
//导航的 CSS 部分 
   <!--为了可以让标签页样式更加友好，可以自行设定，分别表示为 导航子项目的宽度，导航列表的top偏移量-->
    ul.nav-pills { 
        width: 200px; 
    } 
    ul.nav-pills.affix{ 
        top: 30px; 
    }

</style>

<body data-spy="scroll" data-target="#myScrollspy">
	<div class="container">
			<!--巨幕部分-->
		<div class="jumbotron" style="height: 150px;">
			<h3>Bootstrap Affix 【巨幕部分】</h3>
		</div>
			
	<!--标签页以及内容区域部分-->
	<div class="row">
		<div class="col-xs-3" id="myScrollspy">
		<ul class="nav nav-pills nav-stacked" data-spy="affix" data-offset-top="150px">
				<li class="active"><a href="#section-1">第一部分</a></li>
				<li><a href="#section-2">第二部分</a></li>
				<li><a href="#section-3">第三部分</a></li>
				<li><a href="#section-4">第四部分</a></li>
		</ul>
		</div>
        <div class="col-xs-9">
            <h3 id="section-1">第一部分</h3>
          <!-- 内容太多，以省略号代替-->
            <p>...</p> 

            <h3 id="section-2">第二部分</h3>
            <p>...</p> 

            <h3 id="section-3">第三部分</h3>
            <p>...</p> 

            <h3 id="section-4">第四部分</h3>
            <p>...</p> 
        </div>
	</div>
</div>
</body>
```

#### 注意

附加导航插件由于Boostrap 版本有时候CSS 样式不兼容的原因会导致一些问题，例如，滚动到顶部时，第一个标签没有样式，这时候可以使用更低版本的Bootstrap来解决此问题。如：Bootstrap-3.3.0。

### JavaScript  方式

使用JavaScript  方式可以data-spy="affix" data-offset-top="125" 这两个属性，通过affix() 函数将 参数以对象的形式传入。

affix() ：附加导航插件的初始化函数。由 ul 标签页元素调用

data-spy="affix"   ===  affix()  初始化函数。

举例：

```javascript
$("#labels").affix({
	offset : {
		bottom:0
        //偏移量除了可以设置top 之外，也可以设置bottom。
	}
})
```



### 事件

附加导航插件提供了六种事件，以便于控制在导航组件状态发生改变时对其进行一些逻辑处理。

注意：以下事件在Bootstrap-3.3.0 中没有，所有要使用新版本的Bootstrap来完成这些事件的定义与使用。

附加导航插件的事件触发都分别表示为 

| 事件名                  | 描述                                     |
| ----------------------- | ---------------------------------------- |
| affix.bs.affix          | 在导航组件定位结束之前立即触发           |
| affixed.bs.affix        | 在导航组件定位结束之后立即触发           |
| affix-top.bs.affix      | 在定位元素应用 affixed-top 效果之前触发  |
| affixed-top.bs.affix    | 在定位元素应用 affixed-top 效果之后触发  |
| affix-bottom.bs.affix   | 在定位元素应用affixed-bottom效果之前触发 |
| affixed-bottom.bs.affix | 在定位元素应用affixed-bottom效果之后触发 |

举例：

```javascript
//其他雷同
$("#labels").on("affixed-bottom.bs.affix ",function (){
	alert("导航列表定位到bottom处了")
})
```



# 屏幕阅读器

屏幕阅读器指的是方便盲人用户使用网页时为元素所特别设定的一些属性，会提示用户。

aria-expanded = "false"  表示当前元素是否要展开【一般用于collapse折叠插件】

一般以 aria- 开头的，基本上都是给屏幕阅读器使用的。

sr-only  ==>> screen read only 【只供屏幕阅读】，也是用户屏幕阅读器使用的，一般设定此样式的元素不会显示出来

role= “button”    此属性用于告知屏幕阅读器，当前元素的作用，当前元素是什么角色的元素，role="botton"，表示当前元素的角色为 button  按钮。	 