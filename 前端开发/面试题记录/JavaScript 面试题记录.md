# 面试题

## 笔试题

### 基础篇

#### + 运算符

1、写出以下代码的 `length`  输出：

```javascript
console.log(([] + []).length);
```

> 答案：0
>
> 解析：
>
> `+`  运算符只有两种操作：
>
> - 数值加法运算
> - 字符串拼接
>
> `[]`  不是数值，JS 引擎则会尝试调用 `[].toString()`  输出 `[]` 的字符串表现形式来做字符串拼接，而数组的 `[].toString()`  输出的是**数组的元素项**。且这里是两个空数组，故会输出两个 `""`   ，则变为了 `("" + "").length`，`"".length = 0` ，最终输出为 0 。   

2、写出以下代码的 `length`  输出

```javascript
console.log(({} + {}).length);
```

> 答案：30
>
> 解析：
>
> `+`  运算符只有两种操作：
>
> - 数值加法运算
> - 字符串拼接
>
> `{}`  不是数值，JS 引擎则会调用 `{}.toString()`  输出 `{}`  对象的字符串表现形式。**`{}`  是匿名对象，是一种数据类型，`{}.toString()`  就会输出对应数据类型的字符串 `[object Object]`** ，由此变为了 `("[object Object]" + "[object Object]").length`， 最终输出为 30。

#### 函数

1、写出下面代码的 `length`  输出：

```javascript
console.log((function (a,b,c){
    return a + b + c;
}).length);
```

> 答案：3
>
> 解析：
>
> **每个 `function`  函数都自带一个 `arguments`  属性。它是一个数组，用来存储传入的形参**，此时为 `[a,b,c]`。
>
> **故当调用匿名函数. `length`  时，代表获取这个函数的形参个数**。最终输出为 3。



#### 数组

1、写出下面 map 方法的结果：

```javascript
var arr = [1,2,3,4,5];
var rs = arr.map(parseInt);
```

> 结果：[1,NaN,NaN,NaN,NaN]
>
> 解析：
>
> 首先需要知道 parseInt() 方法的官方解释：
>
> ```javascript
> parseInt(string,radix) : 将传入的 string 转换为数字。
> 
> 参数:
> - string : 必需，要被解析的字符串
> - radix : 可选。表示要解析的数字的基数。该值介于 2 ~ 36 之间，表示解析的数字的进制。
> 如果省略该参数或其值为 0，则数字将以 10 为基础来解析。
> 如果它以 "0X" 或 "0x" 开头，将以 16 为基数，如果该参数小于 2 或 大于 36，则 parseInt() 将返回 NaN。
> ```
>
> 再看 `map()`  的调用方式：
>
> ```javascript
> map(item,index => {
>     //item: 数组项
>     //index: 元素下标索引
> });
> ```
>
> > `map`  不管是否显式传入参数，形参都会有 `item,index`  两个，而**若不显式给 `parseInt()`  传入对应的参数，则 `item,index` 都会作为形参传入给 `parseInt()`** 。以此变成了 `parseInt(item,index)` 。
> >
> > ```javascript
> > map(parseInt);
> > 
> > /*在内部执行，是这样的*/
> > 
> > map(item,index=> {
> >     parseInt(item,index);
> > })
> > ```
> >
> > 内部执行的过程为：
> >
> > ```javascript
> > map(item,index => {
> >     parseInt(item,index);
> >     /*
> >     parseInt(1,0) ==> radix 为 0。parseInt() 会以 10 进制转换 1。返回 1
> >     parseInt(2,1) ==> radix 为 1，小于 2。parseInt() 不能理解 1 进制（进制只有2 ~ 36），所以返回 NaN。
> >     parseInt(3,2) ==> radix 为 2。parseInt() 会以 2 进制转换 3。但 2 进制中没有 3 这个数，所以返回 NaN。
> >     parseInt(4,3) ==> radix 为 2。parseInt() 会以 3 进制转换 4。但 3 进制中没有 4 这个数，所以返回 NaN。
> >     ...
> >     */
> > });
> > ```
> >
> > 最终结果为 ： `[1,NaN,NaN,NaN,NaN]`。
> >
> > 注意：**在每一种进制中，不可能出现比它大的数**。

#### for 循环

1、输出以下代码 `k`  的值：

```javascript
var i = 0, j = 0;

for (; i < 10, j < 6; i++, j++) {
    k = i + j;
    console.log(k);
}

/*
过程：
1、var i = 0, j = 0;
2、k = i + j; console.log(k);
3、i++,j++;
4、i < 10,j < 6;
	只会取 j < 6 的结果值：
		if(j < 6) { 
			...
		} else { 
			break; 
		}  
*/
```

> 答案：10
>
> 解析：
>
> for 循环共分为四部分，按照指定顺序分别是 **`循环变量 i,j 定义 > 执行循环代码体 > 循环变量i,j ++ > 循环判断语句`**：
>
> > 过程：**先初始化循环变量，接着先执行一遍循环代码体，然后对循环变量 ++ 一次，最后判断循环变量 ++ 之后的值是否通过判断条件，如果通过则继续执行，否则跳出循环**。
>
> 注意：**JavaScript 的 for 循环可以定义多个判断条件，通过 `,`  逗号分开，但是只返回一个 boolean 结果值，所以 JS 引擎 只会取 `,` 逗号最右边的判断条件返回的 boolean 结果值作为这个 for 循环结束的判断依据**，也就是上面代码中的 `j < 6`。

## 概念题

### 基础篇

1、下列关于GBK和UTF8编码描述错误的是？

  A. GBK编码汉字占用2个字节
  B. UTF8编码占用3个字节
  C. GBK编码有包含中文简体和繁体字符
  D. UTF8编码有包含中文和繁体字符

答案：

> B

解析：

> UTF8 编码 中文汉字占 3 个字节，英文占 1 个字节。
>
> GBK 编码汉字占用 2 个字节，包含简体和繁体字符

------

2、下列哪种语法会创建宏任务？

  A. console.log

  B. setTimeout

  C. Promise 

  D. async/await

答案：

> B 

解析：

以下任务是宏任务：

![](./宏任务列表.png)

------

