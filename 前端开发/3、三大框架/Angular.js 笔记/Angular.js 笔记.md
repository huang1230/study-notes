# Angular.js

## 介绍

### 背景

Angular.js 诞生于 2009 年，由 Misko Hevery 等人创建，后被 Google 所收购，被用于在 Google 的许多产品中。

如今，Angular.js 是 Google 开源的一个 JavaScript **结构化**框架。

- 是一个 JavaScript 框架。它是一个以 JavaScript 编写的库。它可通过 script 标签添加到 HTML 页面。

- 通过 **指令** 扩展了 HTML，且通过 **表达式** 绑定数据到 HTML。

- 是以一个 JavaScript 文件形式发布的，可通过 script 标签添加到网页中。

#### MVX 设计思想

Angular.js 的出现将前端框架带入了 MVX 时代。

MVX ：**MVC+MVP+MVVM**

**1.MVC：Model(模型)+View(视图)+controller(控制器)，主要是基于分层的目的，让彼此的职责分开。**

> View通过Controller来和Model联系，Controller是View和Model的协调者，View和Model不直接联系，基本联系都是单向的。
>
> 用户User通过控制器Controller来操作模板Model从而达到视图View的变化。

**2.MVP：是从MVC模式演变而来的，都是通过Controller/Presenter负责逻辑的处理+Model提供数据+View负责显示。**

> 在MVP中，Presenter完全把View和Model进行了分离，主要的程序逻辑在Presenter里实现。Presenter和View是没有直接关联的，是通过定义好的接口进行交互，从而使得在变更View的时候可以保持Presenter不变。

MVP模式的框架：Riot.js。

**3.MVVM：MVVM是把MVC里的Controller和MVP里的Presenter改成了ViewModel。Model+View+ViewModel。**

> View的变化会自动更新到ViewModel,ViewModel的变化也会自动同步到View上显示。
> 这种自动同步是因为ViewModel中的属性实现了Observer，当属性变更时都能触发对应的操作。

> View 是HTML文本的js模板
> ViewModel是业务逻辑层（一切js可视业务逻辑，比如表单按钮提交，自定义事件的注册和处理逻辑都在viewmodel里面负责监控俩边的数据）
> Model 数据层 对数据的处理（比如增删改查）

MVVM模式的框架有：AngularJS+Vue.js和Knockout+Ember.js后两种知名度较低以及是早起的框架模式。

#### 库与框架的区别

库：

- 一般都是封装了常用的方法作为 API 为外部调用
- 开发者需手动调用这些 API 来实现某些功能

框架：

- 框架都是提供一种 **规定/模式**
- 开发者需要按照它的规则去编写代码
- 框架会自动帮助我们去执行相应的代码

即 大而全为框架，小而精为库。

#### 版本发展

随着前端技术的不断迭代，如今的Angular 已经发展到了 10.x ，在诸多版本中，最大的分隔线是在 Angular 1.0 向 Angular 2.0 时的迭代。

Angular 1.0 ： 采用 JavaScript 语言编写。提供了**MVC（Model–view–controller）、自动化双向数据绑定、语义化标签、依赖注入、页面指令、模块化**等思想。

Angular 2.0 ： 采用 TypeScript 语言编写，并修改了 Angular 的很多不必要的特性。

由于 Angular 框架本身过于繁重，所以在大部分情况下，国内的项目都不愿意使用 Angular 作为开发框架，因为 Angular 规定一旦使用该框架编写，则后续就必须一直使用 Angular 作为应用框架，不可以使用新的其他框架，否则一切报废，这对于项目不断的版本更新来说，并不是件好事。

##### 相关网站

- AngularJS 1.x 官方网站
  - https://angularjs.org/
- AngularJS 2.x 官方网站
  - https://angular.io/
- Google Material Design for Angular
  - [https://material.angularjs.org](https://material.angularjs.org/)
- Angular UI（Angular最大的第三方社区）
  - http://angular-ui.github.io/
- AngularJS中文社区
  - http://www.angularjs.cn/
- AngularJS中文社区提供的文档（不用FQ）
  - http://docs.angularjs.cn/api
  - http://www.apjs.net/

### 主要特点

##### 无 DOM 操作

**Angular 信奉将 DOM 操作和应用逻辑解耦，不推崇DOM操作，也就是说在NG中几乎找不到任何的DOM操作，它是在 Angular 内部来使用 DOM 来改变页面的值，开发者只需要关注应用逻辑业务即可**

> 在 Angular 中，为避免繁杂的 DOM 操作导致数据与业务之间相互交叉，使得代码比较繁重，便**主动让 开发者摒弃 DOM 操作**，自己通过提供一些页面指令 如 `ng-xxx`  通过绑定到 HTML 元素身上来 内部实现对 DOM 的操作。

##### 双向数据绑定

在 Angular 开发的Web 应用中，View 层 和 Model 层的数据是双向绑定的，其中之一发生改变，另一方也会随之发生变化。

##### 代码模块化

每个模块的代码都有自己独立的作用域 scope、model 、controller 等

##### 依赖注入

将属于后端语言的设计模式赋予前端代码、意味着前端的代码可以提高重用性和灵活性，在未来，可能会将大量操作放在客户端，服务端只需要提供数据来源以及其他客户端无法涉及的操作即可。

##### 测试驱动开发

Angular 一开始就以此为目标，使用 Angular 开发的应用可以很容易的进行单元测试和端对端测试，解决了传统 JavaScript 代码难以测试和维护的缺陷。

##### 页面指令

强大的 directive 可以将很多功能都封装成 HTML 元素的 tag 属性或 注释等，大大美化了 HTML 的结构，提高了可读性。

#### 能做什么 

Angular 适用于开发 SPA 单页面 Web 应用。类似的 Vue 也是如此【Vue 借鉴了许多 Angular 的设计思想】。

##### SPA

全称 Single Page Application 【单页面应用】。

特点：

- 将所有的活动都局限于一个页面
- 当页面中有部分数据发生了变化不会去刷新整个页面，而是局部刷新
- 通过监视 hashchange 事件，根据不同的 url 中的锚点值，去动态的发送 ajax 请求数据。

优点：

- 响应效果好、体验好
- 重用资源
- 方便统一控制和代码重用、若不想访问应用，在入口处控制一下即可

#### 与 jQuery 的比较

Angular 可以说是出现的第一款前端 MVC 框架，在此之前，构建前端应用最流行的是 jQuery 。

jQuery 注重的是 DOM 操作，在其内部封装简化了 DOM 操作，使得开发者节约了许多时间。

##### jQuery

- 一个函数库，提供了很多 API 方法，不需要使用大量的原生 js 代码来实现一些功能
- 不规定如何组织代码，只需要通过 script 标签引入即可使用
- 操作思想：先设计好页面，在此基础上进行简化 DOM 操作
- 适用场景：适用于大多数 Web 开发

##### angular

- 一个 MVC 框架，采用 Model、View、Controller 方式去组织代码，对后端开发人员很友好
- 将一个 HTML 页面分成若干个模块，每个模块都有自己的 scope 域、service 和 directive ，各个模块之间可以相互通信，整体结构清晰
- 操作思想：View 表示展示层【HTML】，它仅仅是一个框架，对 View 层的操作都是在其 HTML 模块所属的 directive 中完成的，一般情况下，很好自己写DOM 操作；只要监听 Model 层 ，Model 层发生变化 ，View 层 也会随之变化
- 适用场景：更适合用于 SPA 单页面应用开发，一些 CURD 的页面或管理类应用 也可以。

## 主要特性

### 表达式/指令

Angular 通过为 HTML 元素绑定一些指令作为 tag 属性来实现大部分操作。

#### 页面指令

页面指令都以 `ng-xx` 为命名。

##### ng-app

作用：告诉 Angular 核心它将接管当前标签所包含的整个区域，在此区域中，可以对其子标签使用 Angular 的表达式语法，进行数据操作；而若在没有包含 `ng-app` 的标签范围下，则 Angular 语法无效。

同时，`ng-app` 会为当前标签在 Angular 内部创建一个 `$rootScope`  根作用域对象，**当 Angular 执行时，会创建一块独立内存栈，其中存储的就是各种域及其值**。

通常 `ng-app`  绑定在 `<body> ` 标签，意味着 `<body>` 标签内的所有内容都可以被 Angular 所管理，即使用 Angular 语法。

```html
<body ng-app>
    ... <!--Angular 可作用域-->
</body>
```

###### $rootScope

根作用域对象，在 Angular 内部，它是一个容器。其中装载了 `ng-app` 根标签下所有使用 `ng-xx`  绑定的标签作为对象存在。

因为 Angular 规定所有 HTML 标签都有自己的 Scope 域，所以若使用 `ng-xx` 语法，则该标签的域会在 Angular 内存栈中存储并使用。

如图：

![](ng-media/$rootScope 根作用域对象.png)

##### ng-model

语法：

```html
<body ng-app>
    <input type='text' ng-model="username"/>
</body>
```

作用：关联当前 `input` 输入控件的 `value`  值，并作为 `$rootScope` 根作用域对象的属性存在；

**`ng-model` 可以关联 `input` 输入控件的值和 Angular 内存栈中的 `$rootScope` 对象，并在两者之间搭建流通道**。

> 在 Angular 内部，会创建一个 `username ` 对象作为 `$rootScope`  的属性，Angular 可以内部调用 `username`  属性的值来操作。

如图：

![](ng-media/ng-model.png)

##### ng-init

语法：

```html
<body ng-app ng-init="username='Jack'">
    ...
</body>
```

作用：为 **`$rootScope`**  初始化一个属性并传入初始值。可被任何其他的 指令/表达式 调用显示。



#### {{}} 表达式

语法：

```html
<input type="text" ng-model="username" />
<span>{{username}}</span>
```

作用：调用 **`$rootScope` 根作用域对象里的指定属性**并取值输出。

如图：

![](ng-media/{{}}表达式调用.png)

##### 表达式和语句的区别

表达式：通常会返回一个值，不能单独执行。如 一个变量名、一个数字...

语句：一串代码，可以执行，且以 `;` 分号结尾。如 `console.log();`...

##### 使用规范

前提：`{{}}` 表达式中操作的数据必须是当前域对象存在的属性。

可操作的数据：

- number/string/boolean
- undefined、NaN、null、Infinity 会解析为 空字符串 “”，不显示任何效果
- 对象的属性或方法
- 数组
- ...

示例：

```html
<body ng-app="myApp">
    <div ng-controller="myController">
        <p>{{'123'}}</p>
        <p>{{123}}</p>
        <p>{{true}}</p>
        <p>{{value}}</p>
        <p>{{value.split('').reverse().join('')}}</p>
        
        <!--以下数据会解析为 空字符串 “”-->
        <p>{{NaN}}</p>
        <p>{{null}}</p>
        <p>{{Infinity}}</p>
        <p>{{undefined}}</p>
    </div>
    <script>
        angular.module('myApp',[])
            .controller('myController',['$scope',function ($scope){ //初始化当前作用域对象 $scope。
                $scope.value = 'ABS';
            }]);
    </script>
</body>
```



### 双向数据绑定

#### 概念

数据绑定：数据从一个地方 A 传递到 另一个地方 B 的过程叫做数据绑定，这个过程由 框架自动完成。

Angular 是一个 MVC 框架，它通过指令和表达式，将 页面 及 数据分成 View 层 和 Model 层。

- View 视图层： HTML 页面（Angular 页面指令、表达式），主要负责管理页面显示，是用户可以直观看出来的。
- Model 模型层：也叫数据层，是存在于 Angular 的内存中（$rootScope 根作用域对象），主要负责管理页面中产生的数据，用户不可见。

> `ng-app`  管理页面的某个部分（View 视图层），并为其创建对应的 `$rootScope`  根作用域对象，存在于 Model 层中。

#### 双向数据绑定

在 Angular 中，页面和数据划分为 View 和 Model 两个部分，两个部分之间的数据可以相互流通、交换。即数据可以从 View 视图层 流向 Model 模型层，也可以从 Model 模型层 流向 View 视图层，这个过程就叫双向数据绑定。

- View 视图层： `ng-app`  管理的 HTML 页面部分
- Model 模型层：`ng-app`  创建的对应 `$rootScope` 根作用域对象

`ng-model`：当改变 View 中的数据，Model 层中的对应属性也会随之改变；

`{{}} 表达式`：当 改变 Model 层的数据，View 层显示的数据也会随之更新。

模型如图：

![](ng-media/双向数据绑定.png)

注：所有的数据都是先从 Model 层中创建再传入回 View 层中显示的。

### 作用域/控制器对象

在 Angular 中，根作用域是 `$rootScope` ，这好比当前页面所有数据的基类，用于管理该页面产生的所有数据，而按照编程规范，不可以在全局作用域内写入太多变量、属性，避免造成全局污染。

故此，Angular 提出了 **子作用域对象**。用来方便管理每个页面模块的数据，独立运行。

#### 作用域对象

在 Angular 中，作用域对象是一个 JavaScript 实例对象，意味着它是真实存在于Angular 内存栈中的，`ng-app` 指令默认会创建一个 根作用域对象 `$rootScope`，它就是一个 JavaScript 实例对象，其中包含的实例属性、方法等数据都与页面中的 指令和表达式关联。

#### 控制器对象

前面提到，Angular 提出了子作用域对象，用来独立页面中每个模块的数据，方便管理。对此，Angular 提供了 `ng-controller`  页面指令，用来创立一个独立的子域，其中包含该页面模块的数据，用来控制 Angular 应用数据的 实例对象。

##### ng-controller

语法：

```html
<div ng-controller='MyController'>
    ...子作用域
</div>
```

作用：指定一个写好的 JavaScript 构造函数，Angular 默认会自动 `new`  此构造函数来创建对应的实例对象，并执行该构造函数，初始化其中的属性、方法。

特点：Angular 会为该 `div`  创建一个子作用域对象 `$scope` ，作为 根作用域 `$rootScope`  的子对象存在，同时，该 `$scope`  也用于管理 `div ` 中声明的所有数据存入 `$scope`  子域中，并作为形参传入 构造函数中初始化内容，且命名必须为 `$scope` 。

注：`ng-init` 定义的是 `$rootScope` 的**全局属性**，`$scope` 作为 `$rootScope` 的子对象，可以继承并拿到 `ng-init ` 定义的属性及方法

示例：

```html
<body ng-app ng-init="age=13">
    <!--
        ng-app：创建一个根作用域对象 $rootScope 用来管理 body 里的所有 Angular 应用的数据
        ng-controller : 创建一个 子作用域对象 $scope，作为 $rootScope 的子对象存在，用于管理 div 页面部分的数据，
        而 div 中所有定义的类似于 ng-model 的属性都会存入到 $scope 子对象中，并作为形参传入到 MyController 构造函数中进行初始化，
        最终 Angular 会自动 new MyController() 构造函数的实例对象，并将其中初始化好的数据传回给 div 页面显示。
    -->
    <div ng-controller="MyController">
        <input type="text" ng-model="firstName">
        <input type="text" ng-model="lastName">
        <div>
            姓名：{{firstName}} + '-' + {{lastName}} <br>
            姓名：{{getName()}}
            年龄：{{age}}
        </div>
    </div>
    <script>
        function MyController($scope){ //形参命名必须为 $scope，否则报错
            $scope.firstName = 'Jack';
            $scope.lastName = 'Swith';
            $scope.getName = function (){
                return this.firstName + ' ' + this.lastName;
            }
            console.log(this);
            console.log($scope);
            $scope.age = 15; // 拿到 $rootScope 父对象的 age 属性并设定内容
        }
    </script>
</body>
```

> 检验当前是否是 实例对象，`console.log(this)` 即可，因为若是实例对象，则 this 一定是当前对象，若是自调用函数，则 this 一定是调用者，如 window。

如图：

![](ng-media/$scope子作用域对象.png)

$scope 实例对象详情：

![](ng-media/$scope 实例对象.png)

### 依赖注入

依赖注入是一种编程方式、思维，并不是某种技术。其组成部分只有依赖对象。

#### 依赖对象

描述：**假设一个特定的功能必需某个对象才能实现，那么这个被需要的对象就叫依赖对象**。

例如：事件 event 对象，若需要实现打印出当前元素的左偏移值，而这个值就是 `event.clientX`，否则无法获取到，那么 `event` 就是这个过程中的依赖对象。

```javascript
document.querySelector('#btn').onclick = function (event){
    console.log(event.clientX);
    // event 就是依赖对象。
}
```

#### 描述

依赖注入：顾名思义，即指**将依赖对象以形参的形式注入到函数中使用**，这种方式就叫做**声明式依赖注入**。

> Angular 中的 `$scope` 就是依赖对象，且以依赖注入的方式来进行使用。

条件：

条件：

- 定义一个局部作用域（函数），设定形参
- 定义一个局部作用域（函数），设定形参
- 在函数中，该形参起着决定性作用，没有这个形参则无法实现功能，那么这个形参就是依赖对象
- 外部将依赖对象传入到该函数中作为形参使用，以此完成某个特定的功能

以上过程，就是声明式依赖注入。

> 更直接的：回调函数有形参，即为依赖注入。

#### 声明式/命令式

在编程开发中，有两种开发方式，即声明式/命令式。**JavaScript 的一行行执行代码视为一条条命令**。

##### 命令式

更加注重**执行过程**，这种方式不会要求返回特定的结果，规定开发者按照某种特定的方式来编写代码，完成功能。

例如：

```javascript
//命令式：更加注重过程，不要求返回特定结果，只需要完成功能即可
var arr = [1,2,3,4,5];
var newArr = [];
for (let i = 0; i < arr.length; i++) {
    arr[i] += 10;
    newArr.push(arr[i]);
}
console.log(newArr); //[11,12,13,14,15]
```

##### 声明式

更加注重**执行结果**，这种方式要求必须返回某个结果用于后期扩展，不关注执行过程，它会在内部对命令进行局部包装。

例如：

```javascript
//声明式：更加注重执行结果，要求返回特定结果，以便后期扩展，它不关心执行过程，会对命令进行局部包装，最终返回一个执行结果
var arr = [1,2,3,4,5];
var newArr = arr.map(function (item,index){//在这里对命令进行局部包装，不怎么关心命令的执行过程
    return item + 10;
});
console.log(newArr); // [11,12,13,14,15]
```

> arr.map(...) ：会返回一个执行结果给外部接收，且对内部的执行过程进行包装，这方法就是 声明式的实现。

注：**命令式就是一条条 JavaScript 执行代码，没有任何可返回结果，声明式就是包装一条条 JavaScript 执行代码，最终返回执行结果**。

```javascript
//命令式
xxx...
yyy...
zzz...

//声明式
var xxx = ...;
var yyy = ...;
var zzz = ...;
```

### angular 全局对象

在 Angular 中对外提供了 `angular`  全局对象，该对象包含了许多 Angular 的应用 API，可定义服务、模块等等，类似于 jQuery 的 `$` 。

如：

![](ng-media/angular 对象.png)

### 模块化

Angular 为了完善管理页面中的数据，提供了模块化的思想。

模块化：将页面中的每个部分单独创建一个模块，该模块中可以应用  Angular 的语法及数据，这样是为了更方便地管理应用中的数据。

#### angular.module 模块对象

作用：与 `ng-app`  关联，为某个 HTML 页面部分创建一个模块，在该模块内可以定义服务、定义控制器等，统一管理应用中的数据。

语法：

```javascript
angular.module(name,[requires]);
```

参数：

- `name` ：模块名称
- `requeires`：传入的依赖模块对象数组。若为空，则传入 `[]`。

返回值：返回一个  `module`  模块对象。

##### 示例

```html
<body>
    <!--模块化：将 div 划分为一个模块，在其中可以定义服务、控制器等操作，用于单独区分作用域-->
    <div ng-app="myModule"> <!-- 引用模块 -->
        ...
    </div>
    <script>
        angular.module('myModule',[]); // 创建一个模块
    </script>
</body>
```

##### API

`module` 对象提供了一些 API ，用于定义模块内的一些操作。

> 注： `angular`  支持**链式调用**，即每个方法都会返回 `module`  对象本身。

###### module.controller 

描述：在 Angular 1.5 之前，为元素创建 `controller` 控制器是自己定义一个构造器函数并命名，再引用给 `ng-controller` 的，而在其之后，便不支持这种做法，而是统一交给 `module` 模块对象来创建。

语法：

```javascript
module.controller(name,function($scope){ // 创建一个控制器
    ....
});
```

参数：

- `name` ：控制器名称，给 `ng-controller` 引用
- `function(){}` ：控制器回调函数，其中初始化 `$scope` 的内容

> 注：`$scope` 依赖注入的形式不变，且命名不变。

作用：通过 `module` 模块对象创建一个控制器，定义控制器内容，并将该控制器引用给 `ng-controller`  使用。

示例：

```html
<body>

    <!--模块化：将 div 划分为一个模块，在其中可以定义服务、控制器等操作，用于单独区分作用域-->
    <div ng-app="myModule">
        <div ng-controller="myController">
            <input type="text" ng-model="empName">
            <span>姓名：{{empName}}</span>
        </div>
        <div ng-controller="myController2">
            <input type="text" ng-model="empName">
            <span>姓名：{{empName}}</span>
        </div>
    </div>
    <script>
        angular.module('myModule',[]) // 创建一个模块
            .controller('myController',function ($scope){ //定义该模块内的控制器
                $scope.empName = 'Jack';
            })
            .controller('myController2',function ($scope){
                $scope.empName = 'Siwth';
            });
    </script>
</body>
```

如图：

![](ng-media/模块化.png)

##### 压缩解决方案

在项目开发中，一般项目上线之前都会将代码进行压缩，而压缩的标准之一是将所有的实参、形参命令都改为 `abcd...`  字母，这就造成了 `$scope`  形参也会被改名，最终导致Angular 解析不了。

针对这一个问题，Angular 提出了 **`显式声明依赖注入`**  的解决方案，并提供了相应的 `controller`  控制器构造语法。

> **显式声明依赖注入：即直接指定要传入给函数的形参是什么命名。** 之前的也叫 隐式依赖注入。

```javascript
module.controller(name,['$scope',function ($scope){
    ...
}]);
```

规定在压缩代码时 Angular 会先找传入数组的第一个元素 `$scope`  作为 第二个元素 控制器构造回调的形参并注入，这样就不会被修改为 `abcd...`  字母了。

这是因为**数组中的内容是重要数据，压缩代码时不会被修改命名**。

示例：

```html
<div ng-app="myModule">
    <div ng-controller="myController">
        <input type="text" ng-model="empName">
        <span>姓名：{{empName}}</span>
    </div>
    <div ng-controller="myController2">
        <input type="text" ng-model="empName">
        <span>姓名：{{empName}}</span>
    </div>
</div>
<script>
    angular.module('myModule',[]) // Angular 会拿 $scope 作为 后续 function (){} 的形参注入。
        .controller('myController',['$scope',function ($scope){
            $scope.empName = 'Jack';
        }])
        .controller('myController2',['$scope',function ($scope){
            $scope.empName = 'Swith';
        }]);
</script>
</body>
</html>
```

## 常用指令

### 事件

#### ng-click

语法：

```html
<button ng-click="<function()>"></button>
```

作用：当 `button` 点击时，执行传入的 `function()`  事件函数。

描述：该点击函数会在 `module`  模块域中为 `$scope`  对象定义，以作为 `ng-click`  的触发事件。

示例：

```html
<body ng-app="myApp">
    <!--计算器-->
    <div ng-controller="myController">
        <div>
            <input type="text" ng-model="count">
            <input type="text" ng-model="price">
            <!-- ng-click : 点击事件，当 button 点击时触发 getTotalPrice() 事件函数-->
            <button ng-click="getTotalPrice()">计算</button>
            <p>总计：{{totalPrice}}</p>
        </div>
    </div>
    <script>
        angular.module('myApp',[])
            .controller('myController',['$scope',function ($scope){
                $scope.count = 1;
                $scope.price = 20;
                $scope.totalPrice = 20;
                $scope.getTotalPrice = function (){
                    $scope.totalPrice = $scope.count * $scope.price;
                }
            }]);
    </script>
</body>
```

#### ng-repeat

语法：

```html
<div>
    <ul>
        <li ng-repeat=“<param> in <array>”>...</li>
    </ul>
</div>
```

作用：遍历当前`$scope` 作用域对象中的数组对象成员，**每个遍历出来的数组成员都会创建一个属于 `$scope` 的子作用域**。

如图：

![](ng-media/ng-repeat子作用域.png)

##### 属性

###### $index

作用：显示当前遍历的数组成员下标值。

###### $first

作用：当前数组成员是否是数组的第一个数组元素。

###### $last

作用：当前数组成员是否是数组的最后一个数组元素。

###### $middle

作用：除了第一个/最后一个元素会返回 false，其他成员都返回 true。

###### $odd

作用：当前数组成员所属的下标值是否为奇数。

###### $even

作用：当前数组成员所属的下标值是否为偶数。

##### 示例

```html
<body ng-app="myApp">
    <div ng-controller="myController">
        <div>
            <ul>
                <li ng-repeat="person in persons">
                    {{person.username}}----{{person.age}}-下标: {{$index}} -
                </li>
            </ul>
        </div>
    </div>
    <script>
        angular.module('myApp',[])
        .controller('myController',['$scope',function ($scope){
            $scope.persons = [
                {username : 'huang1',age : 1236},
                {username : 'huang2',age : 1235},
                {username : 'huang3',age : 1234},
                {username : 'huang4',age : 1232},
                {username : 'huang5',age : 1231}
            ];
        }]);
    </script>
</body>
```

#### ng-bind

作用：解决 `{{}}`  表达式显示数据时出现闪屏的情况。

问题：由于浏览器从上往下的加载渲染机制，若引入 angular 的 `script`  标签写在了 `body`  标签的最底下，那么浏览器会首先加载一遍 页面中的内容再请求 angular ，如果用户的电脑网络不太好或者 CPU 处理器不太行，那么 `{{}} ` 表达式会直接被浏览器当做文本暴露出来，这显然是不太好的情况。故 angular 提出了 `ng-bind`  指令来解决该问题。

解决方案： `ng-bind`  将数据写在 html 标签的属性上，这是因为浏览器在加载内容时会首先看 html 标签，渲染完所有标签，之后再去加载 html 标签中的属性，angular 用这个加载特性，将要显示的数据放在  `ng-bind`  属性上，当浏览器加载完页面所有的标签时，再去读取 `ng-bind`  中的内容添加到相应的 html 标签内。

语法：

```html
<span ng-bind="<data>"></span>
```

#### ng-mouseenter

作用：鼠标移入事件，当鼠标移入到该元素时触发传入的回调函数。

语法：

```html
<div ng-mouseenter="enter()">
    ...
</div>
```

#### ng-mouseleave

作用：鼠标移出事件，当鼠标移出该元素时触发传入的回调函数。

语法：

```html
<div ng-mouseleave="leave()">
    ...
</div>
```

### 样式控制

#### ng-show

作用：控制元素**显示**，取值 true  / false。

语法：

```html
<div ng-show="true"></div>
```

#### ng-hide

作用：控制元素**隐藏**，取值 true / false。

语法：

```html
<div ng-hide="true"></div>
```

#### ng-class

作用：传入一个对象，引用预先定义的 class 类样式，取值 true / false，表示引用/禁用 该 class 类样式。

语法：

```html
<div ng-class="{aClass : true, bClass : false}">
    ...
</div>
```

#### ng-style

作用：引用 JavaScript 定义的 **样式对象** 为该元素控制样式。

语法：

```html
<div ng-style="myStyle">
    ...
</div>
<script>
	$scope.myStyle = {
        background : 'red',
        color : 'green'
    }
</script>
```

示例：

```html
<body ng-app="myApp">
    <div ng-controller="myController">
        <div ng-style="myStyle"></div>
    </div>
    <script>
        angular.module('myApp',[])
            .controller('myController',['$scope',function ($scope){
                $scope.myStyle = {
                    width : '100px',
                    height : '100px',
                    background : 'red',
                    color : 'green',
                    border : '1px solid red'
                };
            }]);
    </script>
</body>
```

