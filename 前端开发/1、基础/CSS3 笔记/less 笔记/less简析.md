# less

less 全称叫 lessCSS，是**CSS预处理器**当中的一种，还有其他例如SASS，styules，autoprefixer【用于移动端的CSS编写，可以自动为CSS属性自动添加私有前缀，能够更好维护CSS文件中的CSS模块】等。它使用类似CSS的语法，为CSS赋予了动态语言的特性，如变量，继承，运算，函数等，更方便CSS的编写与维护。

less可以在多种语言，环境下使用，例如：浏览器端，桌面客户端，服务器端。

less通过依附于Node.js 环境下，从而能够实现可以在多种环境下使用，用户安装Node.js在当前系统中【Windows/Linux】并通过使用Node.js 自带的npm指令安装less插件，安装好less插件之后，并可以使用less对指定的CSS文件进行预编译。该CSS文件必须与less语法进行编写，并后缀名为.css ，编译后的css 文件会变成为.less 文件，与CSS文件有相同的效果，但是.less 文件是动态赋值的形式。

使用Node.js 环境运行less并对CSS文件进行预编译处理，就好比在JVM环境下的Java语言对 .java 文件预编译成为.class 字节码文件一样。less语言依附于Node.js 环境就相当于Java语言依附于JVM环境一样。

## less 简介/原理

### 简介

在CSS早期发展的时候，与HTML一样被应用于Web应用中，当时的CSS与HTML一样，是一种**非程序式的标记性语言**，但是两者都是静态语言，不能进行逻辑运算，变量维护等工作，在less还没有出现的时候，许多前端工作者编写的CSS语言，基本上都会有很多的代码哝余，例如说:display:block; 这一句就得很多元素样式使用，这就造成了CSS代码超级哝余，并且由于是静态语言，不能属性复用，不能动态更改CSS属性值，这就导致了后期CSS文件无法维护，CSS代码已经写死了，而这一切问题都源于是CSS 语言是一门非程序语言，没有变量，没有函数，没有作用域..

而为了解决此问题，让CSS文件能够灵活的运用在Web应用当中，减少CSS代码的哝余，让其CSS代码易于维护，提出了less，SASS等相关的动态CSS预处理器。less基于CSS语言的语法基础上，为CSS语言引入了变量，函数，作用域【Scope】，Mixin【混入】以及运算等动态语言才具备的功能。从而大大简化了CSS的编写，并且降低了CSS的维护成本。less的出现使得CSS由静态语言开始向动态语言转变，让CSS也能够以更少的代码做更多的事情。

### 原理

本质上，less包含一套自定义的语法以及一个解析器，用户根据这些语法定义自己的样式规则，这些规则最终会通过解析器，编译生成对应的CSS文件，less并没有裁剪CSS原有 的特性，更不是用来取代CSS的，而是在现有的CSS 语法的基础上，为CSS加入程序式语言的特性。

### less安装

在按照less之前，必须要有Node.js 环境，所以首先前往Node.js 官网下载相对应系统版本的Node.js 。

1、<https://nodejs.org/en/>   安装好Node.js 环境后，

2、通过自带的 npm 工具输入指定的 npm 指令安装less。

```npm
npm install -g less
```

3、【当*.css文件目录下】输入 less预编译命令，生成了less文件即代表less安装成功。

```less
lessc *.less *.css 
```

## less 自动编译配置

在使用less之前，由于less的预编译步骤是通过 cmd 控制台 使用 lessc 命令来对某个CSS文件进行.less 的预编译处理，这就会导致一次编写一次编译，测试很麻烦。这时候我们可以借助前端编译工具，Hbuilder，Sublime，WebStorm等专门的前端编译工具来简化对 .less 预编译器的编译操作，让编译器来完成预编译工作【lessc 命令的输入】，当在编译器保存一次之后，编译器会自动在控制台默认输入一次 lessc *.less *.css 来完成自动编译。

### Hbuilder 编译器

1、首先，电脑里面应该有less编译环境才可以，如果没有用node安装一下less即可（前提是有安装node）

执行命令行 npm install -g less

安装完后的位置大致在

![](less media\less自动编译.png)

2、打开Hbuilder 编译器工具，找到 工具 > 预编译器设置 

![](less media\QQ截图20190722154332.png)3、配置less 编译器指令，最终完成less自动编译配置

![](less media\QQ截图20190722154523.png)

## less语法

### 注释

less 文件的注释可使用 /* */ 和 // 两种方式对内容进行注释，其中 /**/ 中的内容会实时编译到指定的 .css 文件中 ，但是// 单行注释中的内容由于CSS文件不支持这种语法，所以并不会编译到CSS文件中。

同时，在less 文件中每保存一次就会自动将less文件中所编写的内容实时的编译到对应的CSS 文件。如图：

![](less media\QQ截图20190722190757.png)

### 变量

less 中的变量语法，与动态语言的变量语法 很相似，声明的变量名基本上遵循以下书写原则：

- 1、必须以 @  符号开头声明
- 2、不能以数字开头
- 3、不能包含特殊字符

变量声明格式：

```less
@less变量名: CSS属性值;
```

变量使用：

使用 @  符号声明的less 变量，基于CSS样式的规范，将less声明的变量给定适合的CSS属性当中，并实时编译成对应的CSS属性。如：

less 文件：

```less
//声明变量
@mainColor: #333;


//使用变量
body {
    color: @mainColor;
}
```

编译的CSS文件：

```css
body {
  color: #333;
}
```

![](less media\QQ截图20190722191215.png)

由此，在使用了 less 进行变量形式的语法对CSS文件进行声明后，可有效帮助开发者对CSS文件进行维护。

【如果未使用 less，当需要对整体的布局样式进行统一修改时，这时候就要一步一步的针对某个元素样式进行修改，非常消耗时间与人力】

### 数组

less 的数组概念与其他编程语言一样，也是有下标，索引的 list 数组。

格式：

```less
@数组名: 属性值1，属性值2，属性值3，属性值4，...
```

代码示例：

```less
@deviceWidthList: 320px,360px,375px,384px,400px,414px,424px,480px
```



### Mixin【混入，函数】

Mixin 是less当中的一大特性，Mixin 表示的是混合样式，此特性规定less可以使用函数，样式类继承的形式来完成某个元素样式的计算以及动态赋值。

Mixin 将动态样式分为两种形式来设定：

#### 样式类名 【继承】

这种形式的CSS样式在less文件当中，将每个 .class 类样式视为一个父类，可供其他类样式调用并继承其中的内容，形式组合样式类【也叫混入样式，生动点叫 子类】。

**同时要继承样式类CSS内容的混合样式类，必须以 .class() 的形式调用样式类，获取其样式类中的CSS内容，最终实时编译并组合到CSS文件中。**

如：

less 文件：

```less
/* 声明样式类，每一个类样式都视为一个类，可供其他样式类继承CSS内容，并最终组合成一个混合样式类*/
/* 父类 */
.f_left {
    float: left;
}
.f_right {
    float: right;
}
.b_left {
    border-left: 1px solid red;
}

/* 混合样式【子类】*/
.FLBL {
    .f_left();
    .b_left();
}
```

编译后的CSS 文件：

```css
/* 父类 */
.f_left {
    float: left;
}
.f_right {
    float: right;
}
.b_left {
    border-left: 1px solid red;
}

/* 混合样式【子类】*/
.FLBL {
    float: left;
    border-left: 1px solid red;
}
```

如图：

![](less media\QQ截图20190722202555.png)

问题：

​	以样式类继承的形式来完成元素类样式的样式动态组合，存在一个弊端，那就是在调用 样式类的时候，必须要使用CSS的规范，预先先写一遍，虽然在less文件中，这些都视为父类，可供其他样式类继承，但是由于是遵循了CSS样式的编写规范，那些在less文件中的样式父类都会一并编译到CSS文件中，从而形成代码哝余，不推荐使用。

#### 函数 样式类

由于样式类继承的形式有存在代码哝余的问题，所以，这时候出现了 函数 调用的形式进行定义样式类。

函数样式类形式的less动态编译特性，采用 JavaScript 当中的函数定义形式，与样式类继承一样将每个类样式都视为一个函数，**通过使用 .class(){..} 的格式定义**，但是这样的形式与样式类继承的形式相比较好处在于，函数样式类定义的由于调用继承的类样式没有遵循CSS样式规范，所以并不会被编译到CSS文件中，从而避免了代码哝余问题。如：

less 文件：

```less
/* 函数样式类，将每个类样式都视为一个 函数，以 .class(){} 的形式定义一个可被重复调用的样式类，从而避免了代码哝余问题*/

.f_left (){
  float: left;  
}
.f_right (){
    float: right;
}
.b_left (){
    border-left: 1px solid red;
}

/*组合样式类【调用】*/
.FLBL {
    .f_left();
    .b_left();
}
```

CSS 文件：

```css
.FLBL {
    float: left;
    border-left: 1px solid red;
}
```

由此可以发现，以函数的形式定义类样式，可供其他类样式调用，可有效避免代码哝余的问题，并达到编写一个组合样式到CSS文件中。

![](less media\QQ截图20190722202905.png)

#### 传参

通过使用 函数样式类 形式创建的类样式函数，在less 文件中，已经初步具备了 JS 函数的特性，代表着 less 文件中的类样式函数也可以像 正常的函数方法一样，设定形参，进行参数传递的功能。

##### 定义形参

在less函数中，定义形参的原则如下：、

- **1、以 @ 符号开头，如同定义变量一样。如： .class (@形参名: 默认属性值) {...}**
- **2、在定义好形参后，必须以 key : value 的形式第一时间 为 形参设定默认属性值，否则报错，主要用于当调用此 样式类样式的时候，如果没有给定参数，可以使用参数的默认属性值。**

如：

```less
/*格式*/
方法名 (@形参: 默认属性值) {
    CSS 内容...
}

/*如：*/
.FLBL (@direction: left) {
    float: @direction;
    border-right: 1px solid red;
}
```

##### 使用形参

当 样式类函数内部想要使用预先定义好的形参，可以有以下两种形式：

- 1、正常CSS 属性赋值：

  ```less
  .f_left (@deco: left){
      float: @deco; /*直接以 属性值的形式赋值调用*/
  }
  ```

- 2、将形参名设定为 CSS 属性名：

  由于在计算机当中的数据传递中，基本上最终都是以字符串的形式来传递，所以当less解析器将形参的属性值转译成字符串后，可以获取到属性值中的字符串内容，在适当的情况下，可作为CSS的属性名存在。

  而将形参的属性值设定为 CSS的属性名，还分别两种情况：

  - 单个CSS样式属性名：

    ```less
    .P_top (@deco: left) {
        position: absolute;
        top: 0px;
        @deco: 0px; 
        /*此时的 @deco 形参代表的是 left 值，可以直接使用此形参作为CSS的属性名进行声明*/
    }
    ```

  - 组合CSS样式属性名：

    例如：border-left 这样类型的组合CSS 样式属性，如果想要使用形参属性值作为组合CSS属性的名称的话，就需要通过 @{形参名} 的格式连接剩下的部分样式名来组合成一个最终的组合CSS样式属性。

    **格式：border-@{形参名} : ...;**

    ```less
    .border (@deco: left) {
        border-@{deco} : 1px solid red;
        /*最终转译成 border-left*/
    }
    ```

    如图：

    ![](less media\QQ截图20190722205010.png)

##### 传递实参

当定义好了 样式类函数之后，已经初步具备了函数的参数传递的特性，传递实参的形式跟普通的函数传参一样。

如：

less 文件：

```less
/*圆角边距方法*/
.borderRadius (@width : 10px) {
    border-radius: @width;
    -webkit-border-radius: @width;
    -moz-border-radius: @width;
    -ms-border-radius: @width;
    -o-border-radius: @width;
}

/*浮动方法*/
.f_left (@deco: left){
    float: left;
}

/*边框方法*/
.border (@deco: left,@width: 1px, @style : solid,@color: red) {
    border-@{deco}: @width @style @color;
}

.element {
    .borderRadius(15px);
    .f_left(left);
    .border(left,1px,solid,#FFF);
}
```

CSS 文件： 

```css
.element {
  border-radius: 15px;
  -webkit-border-radius: 15px;
  -moz-border-radius: 15px;
  -ms-border-radius: 15px;
  -o-border-radius: 15px;
  float: left;
  border-left: 1px solid #FFF;
}
```



### 嵌套

在平常的CSS 编写中，会出现很多类似于 .fa ul li ..{} 这样的父子元素列表的类选择器样式，很多时候父子元素的层次关系表现得并不是很清晰，可读性差。所以less为此提供了嵌套的语法解决可读性差的问题。

less 的嵌套语法主要面向于更加直观的体现CSS模块化样式，使用一个最顶级父容器使用{} 进行层级包含，进行子元素的类样式书写。如：

#### 基本格式

```less
.fa { /*父元素*/
    padding: 30px 0;
    
    ul { /*子元素，同时也是父元素*/
        list-style: none;
        padding: 0;
        margin-bottom: 0;
        
        li {/*子元素*/
            float: left;
            
            a {/*孙子元素*/
               display: block;
               font-size: 15px;
               color: red;
                
                span { /*曾孙子元素*/
                    color: blue;
                }
                
            }
            
        }
        
    }
    
}
```

效果如图：

![](less media\QQ截图20190722213507.png)

##### 伪元素 & 元素状态

在使用 less嵌套语法的时候，分别以 {} 来表示层级关系。但是除了元素的附加类样式，伪元素以及状态都是与元素本身所依附的，这时候，可以有以下两种方式来书写。

- 1、直接使用同级关系来定义

问题：层级关系不明确，不推荐使用。

less 文件：

```less
.fa {
    padding: 30px 0;
    ul {
        list-style: none;
        li {
            float :left;
        }
        
        li:hover {
            color: red;
        }
        
    }
    
}
```

CSS 文件

```css
.fa {
  padding: 30px 0;
}
.fa ul {
  list-style: none;
}
.fa ul li {
  float: left;
}
.fa ul li:hover {
  color: red;
}

```



- **2、使用 & 【表示 and 】 来连接父元素，将此层样式与父元素连接在一起【推荐】**
  - **作用：表示此层样式是父元素本身的依附样式。**

less  文件：

```less
.fa { /*父元素*/
    padding: 30px 0;
    
    ul { /*子元素，同时也是父元素*/
        list-style: none;
        padding: 0;
        margin-bottom: 0;
        
        li {/*子元素*/
            float: left;
            
            a {/*孙子元素*/
               display: block;
               font-size: 15px;
               color: red;
                
                &:hover {
                    color: deepskyblue;
                } 
                &::before {
                    content: "";
                    width: 0px;
                    height: 0px;
                }
                
                span { /*曾孙子元素*/
                    color: blue;
                }
                
            }
            
        }
        
    }
    
}
```

CSS 文件：

```css
.fa {
  /*父元素*/
  padding: 30px 0;
}
.fa ul {
  /*子元素，同时也是父元素*/
  list-style: none;
  padding: 0;
  margin-bottom: 0;
}
.fa ul li {
  /*子元素*/
  float: left;
}
.fa ul li a {
  /*孙子元素*/
  display: block;
  font-size: 15px;
  color: red;
}
.fa ul li a:hover {
  color: deepskyblue;
}
.fa ul li a::before {
  content: "";
  width: 0px;
  height: 0px;
}
.fa ul li a span {
  /*曾孙子元素*/
  color: blue;
}

```



### 导入 @import

#### **基本格式：@import  "less 文件名";**

LESS 中的@import 与 CSS 中的 @import 作用一致，也是将其他CSS 文件引入到当前CSS文件中运用。

不同的是：

​	CSS的 @import是引入，再浏览器执行CSS文件之后，再读取引入的CSS文件中的内容；

​	而less中的 @import 则是第一时间将所引入到的 LESS 文件编译后的CSS文件，按照 import 顺序编译并生成组合到当前less文件编译后的 CSS 文件中，这样就达到了 将所有模块化CSS文件进行整合的目的。

​	同时也实现了 高内聚，低耦合的开发思路。

##### 优点

1、只需要将整合后的一个CSS文件作为HTML页面中请求的唯一一个适用于整个页面的CSS文件即可，减少了资源请求次数。	

思路如图：

![](less media\整合思路.png)

2、体现了模块化设计与维护的设想，便于后期维护。将HTML页面中每个功能模块对应的CSS文件单独使用一个less 文件编写，编译并维护，如果想要对HTML 页面中的某一个功能模块的样式进行修改，只需要修改对应模块的 less 文件即可。

3、实现了 高内聚，低耦合的软件开发思路。

​	高内聚：将所有模块化less文件生成的CSS 文件通过 import 导入整合到一个CSS 文件中，统一使用，管理，能够轻易的对CSS 文件模块进行调度。

​	低耦合：通过使用less 一个文件管理一个模块的想法， 实现了CSS 模块之间的分离与维护，互不干涉，提升开发效率，便于后期维护与二次开发。

代码示例：
less 文件：

```less
@import '注释-变量';

@import 'Mixin';

@import '嵌套';

```

CSS 文件：

```css
/* 多行注释会被编译到对应的 CSS文件中*/
body {
  color: #333;
}
/* 样式类继承  形式*/
/*父类*/
.f_left {
  float: left;
}
.f_right {
  float: right;
}
.b_left {
  border-left: 1px solid red;
}
/*子类*/
.BLFL {
  /*通过调用样式类名来完成对样式类中CSS内容的调用及获取，并最终组合样式*/
  float: left;
  border-left: 1px solid red;
}
/*函数样式类  形式*/
/* 样式类函数*/
/*组合样式*/
.BLFL2 {
  float: left;
  border-left: 1px solid red;
}
/*圆角边距方法*/
/*浮动方法*/
/*边框方法*/
.element {
  border-radius: 15px;
  -webkit-border-radius: 15px;
  -moz-border-radius: 15px;
  -ms-border-radius: 15px;
  -o-border-radius: 15px;
  float: left;
  border-left: 1px solid #FFF;
}
...

```



### 运算

less 当中的运算主要面向于CSS 属性当中的数字进行运算，也就是说，即使CSS属性值当中有 %，#等特殊字符，less 也会将特殊字符剔除，只留数字进行运算，并最终将结果赋值给指定的CSS 属性中。

代码示例：

less 文件：

```less
@col: 100%;
@fontSize: 12px;

.col-xs-1 {
    width: @col / 12;
    font-size : @fontSize - 2;
}
```

CSS 文件：

```css
.col-xs-1 {
  width: 8.33333333%;
  font-size: 10px;
}
```



### 内置函数

less 在基本语法中，也引入了 一些内置函数专门用于操作CSS属性，这些内置函数通常都有参数传递来达到样式的修改。从而提升开发效率。

**less.js API 官网：<http://lesscss.cn/functions/>** 

**注意：在使用自定义函数或者内置函数时，一定要以 ; 符号结尾！！！**

部分内置函数举例：

less 文件：

```less
@charset 'utf-8';
/*获取指定图片文件的宽度*/
@width : image-width("../JS练习/images/shirt_1_big.jpg");

/*获取指定图片文件的高度*/
@height : image-height("../JS练习/images/shirt_1_big.jpg");

/*获取指定图片文件的尺寸【宽高】*/
@backSize : image-size("../JS练习/images/shirt_1_big.jpg");

body {
    width: @width;
    height: @height;
    background: url("../JS练习/images/shirt_1_big.jpg");
    background-size: @backSize;
}

```

CSS 文件:

```css
@charset 'utf-8';

body {
  width: 400px;
  height: 400px;
  background: url("../JS练习/images/shirt_1_big.jpg");
  background-size: 400px 400px;
}
```

![](less media\QQ截图20190722223532.png)

#### 常用内置函数

##### length(arr)

作用：返回指定元素数组的长度值。

格式：

```less
@arr: 320px,360px,600px;
@len: length(@arr)
```

##### extract(arr,index)

作用：获取指定数组中，index 索引下标的元素值。【下标 从 1 开始】

格式：

```less
@arr: 320px,360px,600px;
@FirstItem = extract(@arr,1);//该数组的第一个元素
```



### when 条件判断

less 当中并没有分支判断语句，但是它 支持 when 语法。

作用：当满足条件时指定函数内容，否则不执行，一般配合于函数自调用实现循环的操作。

格式：

```less
@deviceWidthList: 320px,360px,375px,384px,400px,414px,424px,480px,540px,640px,720px,750px;//length长度：12

.adapter(@index) when (@index <= length(@deviceWidthList)){ 
    /* 【相当于for(){}循环中的 index <= n 】,遍历数组【执行函数】12次*/
   
    @media (min-width: 320px) {
        html {
            font-size: 11px;
        }
    }
    
    //自调用【有 when 判断条件下，不会造成死循环】
    .adapter(@index + 1);
}
.adapter(1);
```





## Bootstrap 的模块化设计

在Bootstrap 源码目录当中，有关于less 的目录。如下：

![](less media\QQ截图20190723104322.png)

Bootstrap 的模块化设计大致分布为：

- **变量.less 【专门定义会使用到的变量】**
- **函数.less 【专门定义会使用到的函数】**
- **引用变量/函数的功能模块.less  【定义HTML页面中所需的样式功能模块，并引用预定义好的变量/函数】**

Bootrap有关于 CSS 样式方便的设计与维护基本上是基于 less 的模块化设计，将每个功能模块样式分别使用less文件编写，并最后使用 bootstrap.less 进行整合，编译组合成最终的 bootstrap.css。

这么做的好处就在于，可以对某个功能模块直接进行修改，维护，最终再生成修改后的 bootstrap.css ，特别好维护。

### Bootstrap 定制 

Bootstrap 的定制指的是根据自身所开发的产品自定义修改 Bootstrap源码中的某些适合的功能样式，进而使用自定义修改后的 Bootstrap 进行开发。**而Bootstrap 定制通常分为有 向上定制  与  向下定制   两种自定义方式。**

##### 向下定制

向下定制指的是 自己手动下载 Bootstrap 源码，在其中的 less 模块文件中自己一步步修改，最终 使用 编译命令

lessc *.less *.css 来完成最终的bootstrap.css 定义。

向下定制借助了 Bootstrap 的 less 模块化设计，找到某个需要修改的功能模块.less 文件，对其中的某个变量/函数进行修改，之后再重新编译Bootstrap的整合模块  bootstrap.less 编译最终修改后的 bootstrap.css  使用到 项目中。

##### 向上定制

向上定制指的是通过 Bootstrap 官网的  定制地址：<https://v3.bootcss.com/customize/> ，分别对Bootstrap源码中的组件，插件，样式等模块进行修改， 最终由Bootstrap的服务器在线生成下载到本地使用。



### less.js 的使用

作用：帮助 *.less 文件直接放在浏览器当中运行调试，不需要先编译解析成 *. css 文件。

说明：less.js 是一个 less 的JS 插件，主要用于解析HTML中引入的 less 文件，在页面加载时，将 less 文件 编译生成为对应的css文件给页面使用。

实现步骤：

- 1、引入 less 文件，**并添加文件类型声明 type="text/less"，否则页面无法解析**。
  -  如：  <link rel='stylesheet' type='text/less'  href="less/main.less"/>
- 2、引入 less.js 文件，注：要先引入 less 文件，再引入 less.js 插件。

实现原理：

`less.js 插件的作用就在于将未编译解析的 less 文件，在页面执行渲染之时，会将 less 文件加载到 less.js 插件中，解析成对应的 css字符串，并将css 字符串追加到 <style> 元素中，最终追加到 <head> 元素中。`

代码示例：

less 

```less
@back: pink;
@fontSize : 50px;

body {
    font-size: @fontSize;
    background: @back;
    line-height: 1;
}
```

HTML

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<link rel="stylesheet" type="text/less" href="less/main.less" />
		<script src="js/less.min.js"></script>
	</head>
	<body>
	</body>
</html>
```



### 案例分析

#### rem 自适应布局案例

##### 实现思路

```less
根据项目开发所给予的设计稿，分为 640px  750px 两种最大设备宽度大小的设计稿，可根据此设计稿给定的最大设备宽度自适应

rem 自适应布局的完成要求：
1、 设备宽度【320px - 750px || 640px】
2、自适应变化宽高的基准值 【以 100px 为例】

按照以上两种要求实现全局元素宽高自适应布局
每个设备大小都会有其对应的 font-size 大小，而从这个 font-size大小组合基准值来确定全局元素的自适应宽高值

使用 当前设备宽度 / 设计稿的最大设备宽度【如 750px】 *  默认基准值 = 最终的基准值【这个基准值就代表着当前适应到的设备大小宽度的font-size 值】

以这个 font-size 值作为 html 根元素的 font-size 属性值 来完成 rem 自适应布局。

由于 rem 布局 是基于 html 跟元素 font-size 值来计算值的设定的。

而且通常的 以 max-width:768px; 在768px 以下的设备机型宽度差异很大，例如： 320px - 414px 这里就差了 将近100px的大小，为了更加完美的自适应大部分机型，

由此要对自适应的很多机型进行细分。以 750px的移动端设计稿为例。通常划分为如下机型：

320px, 360px, 375px, 384px, 400px, 414px, 424px, 480px, 540px, 640px, 720px, 750px

这就意味着要使用 @media 媒体查询技术对如上所有机型的 html 根元素的 font-size 属性值分别进行规划设定，从而完成  rem 自适应布局。`
```

##### 模块化设计

less 主要面向于 模块化设计：

 * 按照模块化的设计思路
 * 将 less 编译所用到的 变量，函数等都放置在各个不同的 *.less 文件当中，作为模块化设计，方便后期维护

变量模块 variables.less ：

```less
//全局变量

//设计稿大小值
@psdWidth: 750;

/*默认适配基准值，使用此基准值来完成对font-size 属性值的计算
 适配基准值默认为 100 表示为，html {font-size:16px;} 那么通过单位换算公式  16px / 750px * 100 = 2.1333... ，
 说白了，100的基准值就是给最终换算出来的 rem 值提一个小数点的，例如：0.4rem。
 * */
@baseSize: 100;

/*换算使用基准值*/
@bs: 100rem;

/*所需自适应的设备宽度大小值 【数组】*/
@deviceWidthList: 320px,360px,375px,384px,400px,414px,424px,480px,540px,640px,720px,750px;
//数组定义方式： @数组名: 数组元素1,数组元素2,数组元素3,...
```



函数模块 mixin.less：

方案一【不推荐】：

```less
@media (min-width: 320px) {
  html {
      font-size : 320px / @psdWidth * @baseSize;
  }
}
@media (min-width: 360px) {
  html {
      font-size : 360px / @psdWidth * @baseSize;
  }
}
@media (min-width: 375px) {
  html {
      font-size : 375px / @psdWidth * @baseSize;
  }
}
@media (min-width: 384px) {
  html {
      font-size : 384px / @psdWidth * @baseSize;
  }
}
...
```

解释：

`由于单独使用 @media 对每个设备宽度大小进行自适应，会出现一定的代码哝余，且没有特别好的维护性，所以这时候可以使用定义函数的形式来循环编写 CSS 代码。`

方案二【推荐，易维护】：

```less
/*
 参数说明+实现思路：
 * @index：数组下标索引【所需要自适应的设备宽度大小值的数组】
 * 执行一次 .adapter() 函数，如果当前给定的实参小于所需要自适应的设备宽度大小值的数组的长度，则函数生效执行，
 * 编写 @media CSS代码，使用extract() 函数配合 传入的 @index索引，提取出数组当中的设备大小宽度值【320px,360px...】 
 * 将其作为 min-width的媒体查询条件，以达到自适应效果
 * 使用 设备宽度大小值 / 设计稿宽度大小值 * 默认基准值 = 最终当前设备宽度的 rem 布局 所需要的 font-size基准值。
 * 并使用递归的操作，结合when条件判断，使其避免死循环的同时，实现循环执行函数输出CSS代码的功能。
 * */
.adapter(@index) when (@index <= length(@deviceWidthList)){ 
		/* @index <= 12,遍历数组【执行函数】12次*/
    
    @media (min-width: extract(@deviceWidthList,@index)) {
        	/*min-width: 320px || 360px || 375px ...*/
        html {
            font-size: extract(@deviceWidthList,@index) / @psdWidth * @baseSize; 
            	/* 320 / 750 * 100 = ...*/
        }
    }
    
    //自调用【有 when 判断条件下，不会造成死循环】
    .adapter(@index + 1);
}
```



适配器 adapter.less ：

```less
//注意：执行函数，后面必须以 ; 符号结尾，否则不生效，会报错。
.adapter(1);
```



整合模块 main.less：

```less
//先创建变量
@import "variables";

//之后创建并定义函数
@import "mixin";
    
//执行函数
@import "adapter";
    
//最终生成 main.css 给页面使用。
```

