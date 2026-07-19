## Sass

### 简介

Sass 是一款强化 CSS 的辅助工具，它在 CSS 语法的基础上增加了变量 (variables)、嵌套 (nested rules)、混合 (mixins)、导入 (inline imports) 等高级功能，这些拓展令 CSS 更加强大与优雅。使用 Sass 以及 Sass 的样式库（如 Compass）有助于更好地组织管理样式文件，以及更高效地开发项目。

#### 与 Less 的对比

Sass和 Less都属于CSS预处理器。

css预处理定义了一种新的语言，其基本思想是，用一种专门的编程语言，为css增加了一些编程的特性，将CSS作为目标生成文件，然后开发者就只要使用这种语言进行CSS的编码工作。通俗地说就是“用一种专门的编程语言，进行Web页面样式设计，再通过编译器转化为正常的CSS文件，以供项目使用”。

##### Sass

- 基于 Ruby 语言，在开发之前需要安装 Ruby

  - > Sass的安装需要安装Ruby环境，Less基于Javascript，是需要引入Less.js来处理代码输出css到浏览器，也可以在开发环节使用Less，然后编译成css文件，直接放在项目中。

- 使用 `$`  命名变量

- sass通过服务器进行处理

- **Sass功能较Less强大**

  - sass有变量和作用域
  - sass有函数的概念
  - 进程控制
    - 条件、循环遍历、继承、引用
  - 数据结构
    - 数组、map

##### Less

- 只需要引入 `.less`  文件即可使用。

- 使用 `@`  命名变量

- less通过客户端处理，解析速度比sass慢

- Less并没有裁剪CSS原有的特性，而是在现有CSS语法的基础上，为CSS加入程序式语言的特性。

- **Less和Sass处理机制不一样**

  > 前者是通过客户端处理的，后者是通过服务端处理，相比较之下前者解析会比后者慢一点。

#### sass 和 scss 的区别

sass 是早期 Ruby 开发出来的一种CSS预编译器语言，算是 scss 的早期版本。它的语法更接近于 Ruby 语言。

scss 则是 sass 3.0 之后提出的。它的语法更接近于 CSS 本身的语法。

![](sass-media/sass 和 scss 的区别.png)

### 安装

Sass 的安装主要有以下几种方式：

##### 基于 Node.js 环境

```shell
npm install -g sass
```

##### 基于 Ruby 环境

先安装 Ruby 环境，安装完成后需测试安装有没有成功,运行`CMD`输入以下命令：

```
ruby -v
```

使用 Ruby 自带的 RubyGems 源来安装

```shell
gem update --system //该命令请翻墙一下
gem -v
```

更换 gem 源来加速

```shell
//删除替换原gem源
gem sources --add https://gems.ruby-china.com/ --remove https://rubygems.org/
//打印是否替换成功
gem sources -l
https://gems.ruby-china.com
```

安装 sass：

```shell
//安装如下(如mac安装遇到权限问题需加 sudo gem install sass)
gem install sass
gem install compass
```

##### Windows 上安装

可以使用 Windows 的包管理器 [Chocolatey](https://chocolatey.org/) 来安装：

```shell
choco install sass
```

### 基本指令

#### --version

输出版本号

#### -h[--help]

输出帮助

### 预编译

#### 手动

1、创建 `.scss`  文件

2、预编译 `.scss` 文件

`sass`  目录下，将 `css`  编译到指定 `css` 目录：

```shell
sass *.scss ./css/xxx.css
```

顶层目录下，具备 `sass`  和 `css`  目录：

```shell
sass sass/index.scss:css/index.css
```

执行之后，会在指定的 `css`  目录下生成对应的 `.css`  `.css.map`  文件。

![](sass-media/编译scss.png)

#### 自动监听

##### --watch

sass 提供了一个指令 `--watch`  ，它可以监视某个 `sass`  目录下的 `.scss`  文件

语法：

```shell
sass --watch sass:css
```

> 当被监视的目录下 `.scss`  文件发生改变时，会自动预编译到指定的 `css` 目录下

##### VSCode 插件

VSCode 提供了 `Sass/Less/Stylus/Pug/Jade/Typescript/Javascript Compile Hero Pro` 插件。

该插件会自动为当前所编写的 `.scss`  文件编译为 `.css`  文件，并自动生成到当前目录的 `dist` 目录下。

![](sass-media/自动预编译scss.png)

#### 转化 CSS 格式

##### --style

Sass 提供了 4 种代码风格：

- **nested：嵌套型**
- **compact：紧凑型**
- **expanded：扩展型**
- **compressed：压缩型**

> 默认是 `nested`  嵌套型。

这 4 种可以用来选择在预编译后的 `.css`  文件中的 CSS 代码格式。

```shell
sass --watch sass:css --style compact
```

示例：

源代码：

> index.scss

```css
body {
    margin: 0;
    padding: 0;
    p {
        align-self: start;
    }
    div {
        width: 200px;
    }
}
```

- nested 嵌套型：

  ```css
  
  ```

- compact 紧凑型：

  ```shell
  
  ```

- expanded 扩展型：

  ```shell
  
  ```

- compressed 压缩型：

  ```shell
  body{margin:0;padding:0}body p{align-self:start}body div{width:200px}
  ```


### 变量

命名方式：

```shell
$xxx: [值];
```

- **采用 `$` 作为前缀来命名一个变量。**

注意：**在 `.scss`  文件中，声明的变量必须是全局环境，即不可以放在任何 `{}`  符号中**。

### 嵌套

Sass 的嵌套与 Less 一样，及作用域的形式来编写父子元素之间的 CSS 样式。

最终会生成一段包含有大量后代选择器的 CSS 代码。

```shell
$reset-color: rgba(0, 0, 0, 0.5);
$bg-color: #eee;
$min-width: 960px;
$min-height: 700px;

body {
    margin: 0;
    padding: 0;
    background-color: $bg-color;

    p {
        align-self: start;
    }

    div {
        width: 200px;
    }

    div#main {
        width: $min-width;
        height: $min-height;
        background-color: $reset-color;
    }
}
```

![](sass-media/嵌套.png)

### & 调用父选择器

Scss 提供了 `&`  字符来表示调用父选择器，通常用于在嵌套当中**输出当前元素的父选择器字符**。

#### 示例一

& 为**当前父类设定同级样式**：

```scss
div {
    &:hover {
        background-color: red;
        .main {
            color: red;
        }
    }
}
```

> 在以上示例中，& 会输出 `div` 。

```css
div:hover .main {
  background-color: red;
}
```

如果不采用 `&`  字符，而直接输入 `:hover` ，则会变为后代选择器：

```css
div {
    :hover {
        align-items: center;
    }
}

/*----------*/
div :hover {
  align-items: center;
}
```

#### 示例二

& 字符**动态定义后代选择器前缀名称**：

> 在某些子元素的类名前缀是以父选择器为命名时，可以直接使用 `&` 字符来简写输出。

```scss
.app {
    & &-container { //& : app
        min-width: 760px;
    }
    &-main {
        min-height: 300px;
    }
}

/*---------------*/
.app .app-container {
  min-width: 760px;
}
.app-main {
  min-height: 300px;
}
```

### 嵌套属性

在原生 CSS 样式属性中，具备一些带有重复前缀的样式属性，例如 `font-xxx`、`border-xxx`。

Scss 为了提高开发效率，提供了嵌套属性的写法。

> 在一个可能会出现重复前缀的属性，为其定义一个 `{}`  作用域，内部直接编写具体的属性后缀即可完成一个重复属性的编写。

语法：

```scss
div {
    [key]: [value] {
        [xxx] : [xxx];
    }
}
```

示例：

```scss
.app {
    font: {
        family: Arial;
        size: 16px;
    }
    
    border: 1px solid red {
        left: 2px dashed blue;
        right: 2px dashed blue
    }
}
```

> 等价于：

```css
.app {
  font-family: Arial;
  font-size: 16px;
  border: 1px solid red;
  border-left: 2px dashed blue;
  border-right: 2px dashed blue;
}
```

### Mixin 混入

`mixin`  表示 `混入`。它所包含的寓意是 `向一个地方插入一段生成的值`。语法上，可以将其理解为 JavaScript 的一个函数，接收指定的形参，在 `mixin`  内部根据形参动态指定样式属性的值。

#### @mixin 声明

Scss 采用 `@mixin`  声明一个函数。

语法：

无参：

```scss
@mixin <名称> {
    color: red;
}
```

有参：

```scss
@mixin <名称>([形参1],[形参2]...){
    color: [形参1];
}
```

#### @include 引入

使用 `@mixin`  声明的函数，在其他 `.scss`  文件的类样式中可以通过 `@include`  来引入，并传入对应实参值来解析输出完整的样式。

```scss
@include <名称>([实参1],[实参2]);
```

> 以上语法是基于 @mixin 固定形参顺序来传入的，若想要不固定传入实参的顺序，可采用以下语法：

```scss
@include <名称>([实参2]: <value>...);
```

#### 示例

```scss
@mixin btn-init ($text-color, $background-color, $size) {
    color: $text-color;
    background-color: $background-color;
    font: {
        size: $size;
    }
}
.btn {
    padding: 5px 7px;
    &-warning {
        @include btn-init(#fff,yellow,12px);
    }
    &-info {
        @include btn-init($background-color: skyblue, $size: 12px, $text-color: #fff);
    }
}
```

> 生成：

```css
.btn {
  padding: 5px 7px;
}

.btn-warning {
  color: #fff;
  background-color: yellow;
  font-size: 12px;
}

.btn-info {
  color: #fff;
  background-color: skyblue;
  font-size: 12px;
}
```

### @extend 继承/同步

为避免重复编写某些 CSS 样式，Scss 提供了 `继承` 的概念。

通过 `@extend`  关键字，可以让一个类样式完全继承某个类样式的所有 CSS 代码以及相关的子选择器关系。

> 也就是，B 继承 A，A 自身的 CSS 样式和 A a 的子选择器也会给 B 类定义。

语法：

```scss
.A {
    height: 30px;
    .a {
        color: red;
    }   
}

.B {
    @extend .A; //继承 A 类的样式
    width: 30px; //B 类自己的样式
}
```

#### 示例

```scss
.A {
    height: 30px;
    .a {
        align-items: stretch;
    }
}

.B {
    @extend .A;
    width: 400px;
}
```

> 生成：

```css
.A, .B {
  height: 30px;
}

.A .a, .B .a {
  align-items: stretch;
}

.B {
  width: 400px;
}
```

### @import 导入

CSS 自带的 `@import` 关键字都会发出一次 http 请求相关路径的 CSS 文件，这无疑增加了服务器的压力。

而 Scss 则扩展了 `@import`   的功能：

**它规定每个分割的 `.scss`  子模块文件都以 `_`  下划线为开头命名【称为 Partials】，再到 入口的 `.scss`  主模块文件中通过 `@import`  引入，在编译期间，Scss 就会将所有的 `_`  下划线开头的 `.scss`  子模块文件导入到主模块 `.scss`  文件中，而不必再发出 http 请求**。

注：**以 `_` 下划线开头的 `.scss`  子模块，Scss 内部并不会主动去编译它，而是等在其他的 `.scss`  文件中 `@import` 导入之后才会去编译解析**。

语法：

```scss
@import "<子模块.scss名>";
```

注：**在 `@import` 引入的路径中，需要去除子模块的 `_` 前缀**。

#### 示例

![](sass-media/@import 子模块.png)

> `_base.scss` 子模块： 

```scss
.app {
    transition: all ease 2s;
    a {
        text-decoration: none;
        &:hover {
            color: red;
        }
    }
}
```

> `index.scss` 主模块：

```scss
@import "base";
```

> 生成：

```css
.app {
  transition: all ease 2s;
}

.app a {
  text-decoration: none;
}

.app a:hover {
  color: red;
}
```

### 注释

Scss 提供了 3 种注释：

- **`/**/` ：多行注释**
- **`//`  ： 单行注释**
- **`/*! */`  ：强制多行注释**

区别：

在 `compressed`  编译风格生成的 `.css`  文件中，会去除 `/**/` 多行和 `//` 单行注释的内容，而保留 `/*! */`  强制注释的内容。

> 其他编译模式则只去除 `//` 单行注释。
>
> > 原理： `.css`  文件中不存在 `//` 单行注释的语法。

### 数据类型

Scss 根据样式属性值的不同，提供了`数据类型`  的概念。

> 由此可以看出，Scss 想要将 CSS 尽量变成一个具备基本特性的编程语言。

可以通过以下指令来进入 REPL 交互环境，编写对应的测试脚本：

```shell
sass -i
```

```shell
C:\Users\10461>sass -i
>> type-of('213')
>> string
```

Scss 提供的数据类型分为：

#### number

#### color

#### list

#### string

