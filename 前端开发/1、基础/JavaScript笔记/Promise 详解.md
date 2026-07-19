# Promise 详解

## 简介

Promise 是 ECMAScript 6 版本引入的一种专门用于异步编程的解决方案，它最大的好处就在于解决了 `回调地狱` 的问题，且它的指定回调和错误处理都非常灵活。

从语法上来看，Promise  就是一个构造函数，可以封装异步任务，对异步任务执行的结果进行处理。

```javascript
new Promise((resolve,reject)=> {
    //异步任务
})
.then(()=> {
   //结果处理 
})
.catch(()=> {
   //错误处理
});
```

在 Promise 之前，都是单纯的使用回调函数来处理异步操作。

### 为什么要用 Promise？

#### 1、指定回调函数的方式更灵活

- 旧方案：必须在启动异步任务之前指定回调函数
- Promise：启动异步任务之后，返回 Promise 对象，给 Promise 对象绑定回调函数，并且可根据情况绑定多个回调函数 `.then()` ，来对异步任务的结果进行处理

#### 2、支持链式调用，可以解决回调地狱的问题

回调地狱：**回调函数嵌套使用，外部回调函数异步执行的结果是嵌套的回调执行的条件**。

如图：

![](js-media/回调地狱.jpg)

回调地狱的缺点：

- 代码层层嵌套，不利于阅读
- 每层都对结果进行异常处理，不方便进行异常处理

解决方案：使用 Promise 链式调用，**以同步的方式写异步代码**。

## 转化 Promise

### util.promisify()

这是 Node.js  中 `util`  包中的一个方法。

作用：将要执行的任务封装成 Promise 的风格形式返回。

示例：

```javascript
//util.promisify() 形式
//将 fs.readFile 这个异步任务封装成 return new Promise 的形式，而非传统的回调
const mineReadFile2 = util.promisify(fs.readFile);

mineReadFile2('./src/content.txt')
    .then((v)=>{
        console.log(v.toString());
    },(e)=>{
        console.log(e);
    })
```

等价于：

```javascript
const fs = require('fs');
const util = require('util');

//普通封装形式
function mineReadFile(path) {
    return new Promise((resolve, reject) => {
        fs.readFile(path, (err, data) => {
            if (err) reject(err);
            resolve(data);
        });
    });
}

mineReadFile('./src/content.txt')
    .then((v)=>{
        console.log(v.toString());
    },(e)=>{
        console.log(e);
    })
```

## Promise 工作流程

如图：

![](js-media/Promise 工作流程.png)

## Promise 的API

### 构造函数

```javascript
Promise(excutor)
```

- `excutor`  函数：执行器 `(resolve,reject) => {}` 
- `resolve` 函数 ：异步任务成功调用的函数
- `reject` 函数：异步任务失败调用的函数

说明： `excutor` 执行器会在 Promise 内部立即同步调用，同时异步操作在执行器中执行。

也就是说，**Promise 中的 `(resolve,reject) => {}`  执行器内的代码会与 Promise 外部的代码同步调用，其执行器不会计入到异步队列中，同理，其内部的异步任务也会在执行器内部执行**。

### Promise.prototype.then()

```javascript
then(onResolve,onRejected)
```

- `onResolve` ：成功的回调函数
- `onRejected` ：失败的回调函数

说明：**每一次的 `then()` 方法都会返回一个新的 Promise 对象**。

### Promise.prototype.catch()

```javascript
catch(onRejected)
```

- `onRejected` ：失败的回调函数

其实 `catch()` 的内部就是在 `then()` 方法基础上实现的。

### Promise.resolve()

```javascript
let p = Promise.resolve();
```

作用：返回一个 **成功/ 失败  的Promise 对象**。

说明：

- **若传入的参数为 非 Promise 类型的值，则 `resolve()`  的执行结果都为  成功 的 Promise 对象**
- **若传入的参数为 Promise 对象，则传入的 Promise 对象的异步执行结果决定了 `resolve()`  返回的 Promise 对象是 成功/ 失败。**

### Promise.reject()

```javascript
let p = Promise.reject();
```

作用：返回一个 **失败  的Promise 对象**。

说明：传入的数值即为失败的结果值，**不论传入的是什么类型的值，最终的返回结果永远都是 失败 reject 的 Promise 对象**。

### Promise.all()

```javascript
let p = Promise.all([...promises])
```

作用： `all()`  传入一个 Promise 对象数组。

返回：一个新的 Promise 对象。

Promise 状态：若传入的全部 Promise 对象都为成功则返回的 Promise 对象状态为成功，否则若有一个 Promise 失败，则为失败。

结果：若为成功，则结果为全部 Promise 执行结果组成的数组；若为失败，则结果为失败的 Promise 的结果。

#### 示例

```javascript
let p1 = new Promise((resolve,reject)=> {
    resolve('OK');
});

let p2 = Promise.resolve('Succsss');
let p3 = Promise.resolve('Hello');

const p = Promise.all([p1,p2,p3]);
console.log(p);
```

![](js-media/Promise.all() 执行结果.png)

### Promise.race()

```javascript
let p = Promise.race([...promises])
```

作用： `race()`  传入一个 Promise 对象数组。

返回：一个新的 Promise 对象。

Promise 状态：以传入的多个 Promise 中第一个完成的Promise 的状态为准。

结果：以传入的多个 Promise 中第一个完成的Promise 的结果作为结果。

#### 示例

```javascript
let p1 = new Promise((resolve,reject)=> {
    resolve('OK');
});

let p2 = Promise.resolve('Succsss');
let p3 = Promise.resolve('Hello');

const p = Promise.race([p1,p2,p3]);
console.log(p);
```

![](js-media/Promise-race().png)

## Promise 的关键问题

### 如何修改 Promise 状态

在代码中，Promise 状态的修改，主要是通过 3 种方式：

##### resolve()

将 Promise 的状态从 `pending`  改为 `fullfilled`  成功。

##### reject()

将 Promise 的状态从 `pending`  改为 `rejected`  失败。

##### throw Error

抛出错误，将 Promise 的状态从 `pending`  改为 `rejected`  失败。

示例：

```javascript
let p1 = new Promise((resolve,reject)=> {
    throw 'err'; //pending => rejected
});

let p2 = new Promise((resolve,reject)=> {
    resolve('ok'); // pending => fullfilled
});

let p3 = new Promise((resolve,reject)=> {
    throw 'err'; //pending => rejected
});
```

### 多个回调问题

**一个 Promise  通过 `then` 指定多个成功/失败 回调时，当 Promise 状态发生改变时，对应的回调都会执行**。

```javascript
let p1 = new Promise((resolve,reject)=> {
    throw 'err'; //pending => rejected
});

//当 p1 对象状态改变时，以下所有定义的 then 回调都会执行。
p1.then((v)=> {
    console.log(v);
})

p1.then((v1)=> {
    console.log(v1);
})
```

### 改变状态和指定回调的执行顺序问题

问题：改变 Promise 状态和指定回调函数两者的执行谁先谁后？

**改变 Promise 状态是通过 `resolve()`  、`reject()` 和 `throw Error` 三种方式来实现的，而指定回调则是通过 `then()`  和 `catch()`  来实现的**。

在代码中，由于 Promise 内部有可能是异步，也可能是同步代码，所以在两者的执行顺序方面，会因此有所不同。

#### 解释

- 都有可能，正常情况下是先指定回调再改变状态，但也可以先改状态再指定回调

(1) **若 Promise 的内部是同步代码时，则先改状态，再指定回调**

```javascript
let p = new Promise((resolve,reject)=> {
    resolve('ok');
});

// 先 resolve 后 then
p.then((e)=> {
    console.log(v);
},(e)=> {
    
});
```

(2) **若 Promise 的内部是异步代码时，则先指定回调，再改变状态**

```javascript
let p = new Promise((resolve,reject)=> {
    setTimeout(()=> {
        resolve('ok');
    },1000);
});

// 先 then 后 resolve
p.then((e)=> {
    console.log(v);
},(e)=> {
    
});
```

① 如何先改状态、再指定回调？

- 在执行器 `(resolve,reject)=>{}`  中直接调用 resolve / reject ，即同步代码
- 延迟更长时间才调用 `then()` 

② 什么时候才能得到数据？【执行 then】

- 如果先指定的回调（异步），那当状态发生改变时，回调函数就会执行，取得数据
- 如果先改变的状态（同步），那当指定回调时，回调函数就会执行，取得数据

### then 方法结果由什么决定

解释：`then()` 方法执行会返回一个新的 Promise 对象，它的状态以及结果是**由 `then()`  指定的回调函数执行的结果决定。**

一般情况下，若 `then()` 方法没有返回任何类型的值，则其新 Promise 对象的状态则为 `pending`。

共分为三种情况：

#### throw Error

当 `then()` 方法 throw 抛出了异常，则返回的 Promise 对象状态为 `reject` 失败，其结果则是 `throw` 抛出的内容。

示例：

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

//result : 返回的新 Promise 对象
let result = p.then((v) => {
    throw '123';
}, (e) => {
    console.log(e);
});

console.log(result);
```

> 执行结果
>
> > Promise {<pending>}
> >
> > 1. __proto__: Promise
> >
> > 2. [[PromiseState]]: "rejected"
> >
> > 3. *[[PromiseResult]]*: "123"

#### 非 Promise 类型对象

当 `then()` 方法返回的是非 Promise 类型的对象，则返回的 Promise 对象状态为 `fulfilled`成功，其结果则是返回的值。

示例：

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

//result : 返回的新 Promise 对象
let result = p.then((v) => {
    return '123';
}, (e) => {
    console.log(e);
});

console.log(result);
```

> 执行结果
>
> > Promise {<pending>}
> >
> > 1. __proto__: Promise
> >
> > 2. [[PromiseState]]: "fulfilled"
> >
> > 3. *[[PromiseResult]]*: "123"

#### 返回 Promise 对象

当 `then()` 方法返回的是 Promise 类型的对象，则返回的 Promise 对象状态由 `then()` 中定义的 Promise 对象决定，结果也是如此。

示例：

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

//result : 返回的新 Promise 对象
let result = p.then((v) => {
    return new Promise((resolve,reject)=> {
        resolve('ok');
    });
}, (e) => {
    console.log(e);
});

console.log(result);
```

> 执行结果
>
> > Promise {<pending>}
> >
> > 1. __proto__: Promise
> >
> > 2. [[PromiseState]]: "fulfilled"
> >
> > 3. *[[PromiseResult]]*: "ok"

### Promise 如何串联多个任务

由于 `then()` 方法会返回一个新的 Promise 对象，根据此特性，可以利用链式 `then()` 来实现串联多个任务的操作。

##### 示例

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

p.then((v) => { // v: ok
    return new Promise((resolve, reject) => {
        resolve('success');
    });
}).then(v => { // v: success
        console.log(v); //success
}).then(v => { // v: undefined
    console.log(v); //undefined
});
```

注：**每次 `then`  接收上一个 `then()` 返回的结果，若上一个  `then()` 没有 `return`  任何值，则下一个 `then()` 则没有任何值输出。**

### 异常穿透

即在使用多个 `then()` 之后，在最后一行，统一使用一个 `catch()` 来处理前面多个 `then()`  处理过程中发生的错误。

示例：

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

p.then((v) => { // v: ok
    return new Promise((resolve, reject) => {
        resolve('success');
    });
}).then(v => { // v: success
        console.log(v); //success
}).then(v => { // v: undefined
    console.log(v); //undefined
}).catch(e => {
    console.warn(e); // 统一处理前面 then() 操作所抛出的错误
});
```

### 如何 中断 Promise 链

Promise 链，即**多个 `then()`  调用。**

在一般情况下，多个 `then()`  都会执行，若想在某种情况，中断某个 `then()` 后面的代码执行，只输出前 n 个 `then()` 的值时，有且只有一个方法，就是**在中断处的 `then()`  返回一个 空的 Promise 对象**。

原因：**因为空 Promise 对象的状态为 `pending`，会替换 then 返回的新 Promise，而 pending 状态的Promise 无法触发 `then()` 的 `onResolved` 和 `onRejected`  两个回调函数，于此中断 `then()` 链**。

> 至于 return false 不可行，是因为每个 then 都会返回一个新的Promise 对象，如若不是替换，则依旧会返回 Promise。

```javascript
let p = new Promise((resolve, reject) => {
    resolve('ok');
});

p.then(() => {
    return new Promise((resolve, reject) => {
        resolve('success');
    });
}).then(v => {
    console.log(1); //中断出，此后的 then 都不会执行。
    return new Promise(()=>{});
}).then(v => { // pending
    console.log(2);
}).then(v => { //pending
    console.log(3);
});
```

## 自定义封装 Promise

### ① 自定义构建函数

```javascript
//构造函数
function Promise(executor) {
    //初始化属性
    this['[[PromiseState]]'] = 'pending';
    this['[[PromiseResult]]'] = null;
}
```

### ② 自定义接口方法

Promise 含有实例方法 `all`、`then`、`race`、`catch`、`resolve`、`reject` 等主要方法，将其统统设定为接口方法。

接口方法：

```javascript
//定义接口方法
Promise.prototype.then = function (onResolved, onRejected) {}

Promise.prototype.catch = function (error) {}

Promise.all = function (promises) {}

Promise.race = function (promises) {}

Promise.resolve = function (data) {}

Promise.reject = function (reason) {}
```



### ③ 定义基本属性

```javascript
/** Promise 自定义封装 * */
/**
* 构造函数
* @param {function} excutor
* */

function Promise(executor) {
    //初始化属性
    this['[[PromiseState]]'] = 'pending';
    this['[[PromiseResult]]'] = null;

    /*
    * 由于 executor 回调函数是当前环境的全局对象来负责调用执行的，所以当 Promise实例化并执行时，
    * 其实是 window/global 来调用的resolve 和 reject 两个函数。
    * 这是因为，executor 是回调函数，JS 会将回调函数分离出来放入事件容器内单独执行，所以调用者是 Window。
    * 需要在此，将 this 指向记录下来，避免被全集对象覆盖
    * */
    const _this = this;

    //resolve 函数  data ：用户传入的成功结果值
    function resolve(data) {
        _this['[[PromiseState]]'] = 'fulfilled'; // 改变 Promise 对象结果值
        _this['[[PromiseResult]]'] = data; //改变 Promise 对象状态
    }

    //reject 函数  reason ：用户传入的失败结果值
    function reject(reason) {
        _this['[[PromiseState]]'] = 'rejected'; // 改变 Promise 对象结果值
        _this['[[PromiseResult]]'] = reason; // 改变 Promise 对象状态
    }

    /*
    * executor() : 执行器，需要传入两个参数 resolve,reject，用于在 executor 内部执行，
    * 即 executor 这个回调函数内是用户自定义实现了一些异步任务，而它需要通过调用 resolve, reject 两个函数来改变对象的状态/结果值
    * 而这两个函数是 Promise 自带的，所以需要封装这两个函数给予用户使用。
    * */
    //在 Promise 内部 excutor 执行器是同步调用的，即直接执行传入的 (resolve,reject)=> {} 回调
    executor(resolve, reject);
    // 传入这两个参数，这样外部就可以调用这两个函数了
}
```

内部执行过程如图：

![](js-media/自定义Promise内部执行过程.png)

### ④ 对象状态只能修改一次

Promise 规定：状态只能修改一次，从 `pending`  或变为 `fulfilled` ，或变为 `rejected` ，不能相互改变，所以需要对其进行判断。

> 判断 Promise 对象状态，Promise 规定状态只能改一次，要么 fulfilled ，要么 rejected
> 不能存在状态多次修改的情况，故需要对对象状态做出判断，若对象状态 PromiseState 为 pending 则代表未更改过状态，可以进行改变，否则不能

```javascript
...
//resolve 函数  data ：用户传入的成功结果值
function resolve(data) {
    if(this['[[PromiseState]]'] !== 'pending') return;
        
    _this['[[PromiseState]]'] = 'fulfilled'; // 改变 Promise 对象结果值
    _this['[[PromiseResult]]'] = data; //改变 Promise 对象状态
}

//reject 函数   reason ：用户传入的失败结果值
function reject(reason) {
    if(this['[[PromiseState]]'] !== 'pending') return;

    _this['[[PromiseState]]'] = 'rejected'; // 改变 Promise 对象结果值
    _this['[[PromiseResult]]'] = data; // 改变 Promise 对象状态
}
...
```

### ⑤ then 方法实现

定义：

```javascript
Promise.prototype.then = function (onResolved, onRejected) {
    //根据 promise 对象状态执行相应的回调函数，onResolved, onRejected 为用户传入的回调函数。
    if (this['[[PromiseState]]'] === 'fulfilled') {
        //将对象结果值传入给用户给定的回调，用于调用输出。 value=>{} value == this['[[PromiseResult]]']
        onResolved(this['[[PromiseResult]]']);
    } else if (this['[[PromiseState]]'] === 'rejected') {
        onRejected(this['[[PromiseResult]]']);
    }
}
```

使用：

```javascript
p.then(value => {
    console.log(value);
},reason => {
    console.log(reason);
});
```

#### Ⅰ then 异步任务处理

当 Promise 中存在异步任务时，由于代码是同步的，即自上而下，一步步执行。当执行完 `new Promise` 立马就会执行接下来的 `then` ，而 `then` 因为 Promise 内部的异步任务没有执行完成导致 Promise 状态仍旧为 `pending` ，从而没有任何值输出。

借此问题，可运用到 **`保存回调函数`** 的思想来实现。

事先为 Promise 初始化一个属性 `callback` ，该属性用于存储 `then`  方法中用户传入的 `onResolved` 和 `onRejected`  两个回调函数。

思路：

- **由于需要等待异步任务执行完毕，改变 Promise 状态之后，才能输出结果值，这意味着解释器走到 `then`  后，当异步任务执行完，会重新回到 Promise 内部处理异步任务的结果，并将状态改变**。
- 那么可以利用这个特性，在解释器执行到 `then` 时，将用户传入的 `onResolve`、`onRejected` 两个回调传入给 Promise 的 `callback` 属性，并在 `resolve` 和 `reject` 两个函数中判断这个属性是否存在，如果存在则代表 `then`  将用户传递的两个回调拿回来了。
- 最后，**只需等待异步任务执行完毕，解释器回到 Promise 内部准备调用 `resolve` 和 `reject`  函数改变状态时，执行 `callback`  属性中传入的 `onResolved` 和 `onRejected`   回调，对结果进行处理即可**。

总结：**在Promise 内部代替外部的 `then`  完成用户传入的回调执行**。

示例：

Promise .js :

> Promise 构造函数：
>
> ```javascript
> function Promise(executor){
> 
>  ...
> 
>  //初始化 callback 属性，用于存储 onResolve\onRejected 两个回调，处理异步任务的结果输出
>  this.callback = {};
> 
>  //resolve 函数  data ：用户传入的成功结果值
>  function resolve(data) {
> 
>      ...
> 
>      /*
>         * 当异步任务执行完毕，要调用 resolve 函数对 Promise 对象状态进行改变时，
>         * 先判断 then 是否将用户传入的 成功回调 拿回来了，若存在，则直接执行，使用用户传入的成功回调对结果值进行处理
>         * */
>         if(_this.callback.onResolved){
>             _this.callback.onResolved(data);
>         }
>     }
> 
>     //reject 函数   reason ：用户传入的失败结果值
>     function reject(reason) {
> 
>         ...
> 
>         /*
>         * 当异步任务执行完毕，要调用 reject 函数对 Promise 对象状态进行改变时，
>         * 先判断 then 是否将用户传入的 失败回调 拿回来了，若存在，则直接执行，使用用户传入的 失败回调 对结果值进行处理
>         * */
>         if(_this.callback.onRejected){
>             _this.callback.onRejected(reason);
>         }
>     }
> 
>     ...
> }
> ```
>
> then : 
>
> ```javascript
> Promise.prototype.then = function (onResolved, onRejected) {
> 
>     ...
> 
>     else if (this['[[PromiseState]]'] === 'pending'){
>         /*（保存回调函数）
>         *  Promise 状态为 pending ,意味着是异步任务，then 是无法输出异步任务的结果值的了，
>         * 那么它的工作则是将用户传入的 onResolved, onRejected 两个回调（v=>{},e=>{}）传递给 Promise 实例对象 的 callback 属性，
>         * 在 Promise 内部等待异步任务执行完毕，解释器回到Promise 内部时，在内部对异步任务的结果进行处理输出。这之后就不关 then 的事了。
>         *  */
>         this.callback = {
>             onResolved,
>             onRejected
>         }
>     }
> 
> }
> ```

使用：

```javascript
let p = new Promise((resolve, reject) => {
    setTimeout(()=> {
        resolve('a');
    },1000)
});

p.then(value => {
    console.log(value);
},reason => {
    console.log(reason); 
});
```

#### Ⅱ then 多个回调实现

当 Promise 指定了多个回调时，每个回调都要等待 Promise 的状态改变之后才能依次执行，并输出结果值。之前设定的 `callback`  属性来保存回调函数的思想仍旧可用，但是需要变更一下，因为 `callback` 是一个对象，且在 `then` 函数中设定的是通过 `=` 赋值来将用户传入的 `onResolved` 、`onRejected`  两个回调保存下来，这意味着当出现多个 `then`  时，后面的 `then`  传入的回调会覆盖前面的 `then`  赋值给 `callback` 属性的传入回调，这时，只会输出最后一个 `then ` 的回调处理结果。

于是，可以通过以**数组的形式保存多个 `then` 传入回调**的形式来实现多个 `then`  的结果值处理。

思路：设定 `callbacks` 属性为 `[]` 数组，在 `then` 函数中为每次调用时，将每次传入的回调 `push`进 `callbacks` 属性中，代表可以保存多个用户传入的回调，最后在 Promise 内的 `resolve` 和 `reject` 函数中对 `callbacks`  数组进行遍历，将对应的多个传入回调依次遍历出来并执行，最终实现多个 `then` 回调的结果处理。

示例：

Promise .js :

> Promise 构造函数：
>
> ```javascript
> function Promise(executor){
> 
> ...
> 
> //初始化 callbacks 属性，用于存储用户传入的 onResolve\onRejected 两个回调（一个/多个），处理异步任务的结果输出
> this.callbacks = [];
> 
> //resolve 函数  data ：用户传入的成功结果值
> function resolve(data) {
> 
>   ...
> 
>   /*
>         * 当异步任务执行完毕，要调用 resolve 函数对 Promise 对象状态进行改变时，
>         * 先判断 then 是否将用户传入的 成功回调 拿回来了，若存在，则直接执行，使用用户传入的成功回调对结果值进行处理
>         * 将用户传入的多个回调遍历出来，并执行输出，以实现多个 then 的回调
>         * */
>         _this.callbacks.forEach(item => {
>             item.onResolved(data);
>         })
>     }
> 
>     //reject 函数   reason ：用户传入的失败结果值
>     function reject(reason) {
> 
>         ...
> 
>         /*
>         * 当异步任务执行完毕，要调用 reject 函数对 Promise 对象状态进行改变时，
>         * 先判断 then 是否将用户传入的 失败回调 拿回来了，若存在，则直接执行，使用用户传入的 失败回调 对结果值进行处理
>         * */
>         _this.callbacks.forEach(item => {
>             item.onRejected(reason);
>         })
>     }
> 
>     ...
> }
> ```
>
> then : 
>
> ```javascript
> Promise.prototype.then = function (onResolved, onRejected) {
> 
>     ...
> 
>     else if (this['[[PromiseState]]'] === 'pending'){
>         /*（保存回调函数）
>         *  Promise 状态为 pending ,意味着是异步任务，then 是无法输出异步任务的结果值的了，
>         * 那么它的工作则是将用户传入的 onResolved, onRejected 两个回调（v=>{},e=>{}）传递给 Promise 实例对象 的 callback 属性，
>         * 在 Promise 内部等待异步任务执行完毕，解释器回到Promise 内部时，在内部对异步任务的结果进行处理输出。这之后就不关 then 的事了。
>         *  */
>         /*
>         * 不论设定一个/多个 then 回调，都可以保存到 callbacks 属性中保存下来，以便于实现多个 then 回调的结果值处理
>         * */
>         this.callbacks.push({
>             onResolved,
>             onRejected
>         });
>     }
> 
> }
> ```

使用：

```javascript
let p = new Promise((resolve, reject) => {
    setTimeout(()=> {
        resolve('a2222');
    },1000)
});

p.then(value => {
    console.log(value);
},reason => {
    console.log(reason);
});

p.then(value => {
    alert(value);
},reason => {
    alert(reason);
});
```

#### Ⅲ 同步任务的 then 返回结果实现

原 Promise 规定 `then` 方法的返回结果有三种情况：

- 若 throw Error ：返回 `rejected` 失败状态的新 Promise 对象，Promise 结果且为 `throw`  抛出的错误内容。
- 若 返回 非 Promise 类型对象：返回 `fulfilled`  成功状态的 Promise 对象，Promise 结果且为 `return ` 的返回值。
- 若 返回 Promise  对象 ：直接返回，Promise 结果且为 `then` 返回的 Promise 对象的结果

根据以上三种情况的规定，重新设计 `then` 函数的封装：

前提：**`then` 返回的结果是根据第一个传入回调，即 `onResolved`  回调的返回结果来决定的（ `onRejected` 直接为失败）**，所以需要对 Promise 状态为 `fulfilled`  的传入回调进行相关处理。

首先，直接 `return` 一个新的 Promise对象，在新 Promise 中在 `[[PromiseState ]]`状态为 `fulfilled`  的判断中将 `onResolved`  回调的返回结果用一个变量接收，对该变量进行判断， `then`  传入的成功回调的返回结果是 Promise 类型还是非Promise 类型的数据：

- 若想要返回一个 Promise 类型的对象，则直接执行 `then` ，相当于是重复执行，直接执行 `resolve` 或 `reject`  设定 Promise 对应的状态，并传入对应的结果值即可，这样 `then` 返回的就是一个已经设定好状态的 Promise 了。
- 若想要返回一个非 Promise 类型的数据，则直接执行 `resolve`  函数，传入结果值，结果值就是 `then` 传入回调的返回结果，这样就返回了一个设定好状态及结果的 Promise。
- 若 `then` 成功回调 `throw` 抛出异常了，则直接利用 `try/catch`  的机制将其捕捉，并调用 `reject` 函数，改变为失败状态返回。

示例：

```javascript
Promise.prototype.then = function (onResolved, onRejected) {
    // then : 返回一个 Promise 对象，若 onResolved ，即用户传入的成功回调，没有任何返回值，则直接返回一个状态为 fulfilled，结果值为 undefined 的新 Promise
    return new Promise((resolve, reject) => {
        //根据 promise 对象状态执行相应的回调函数，onResolved, onRejected 为用户传入的回调函数。
        if (this['[[PromiseState]]'] === 'fulfilled') {
            try {
                //将对象结果值传入给用户给定的回调，用于调用输出。 value=>{} value == this['[[PromiseResult]]']
                let res = onResolved(this['[[PromiseResult]]']);

                /*
                * res : onResolved 的返回结果，即 then(v=>{ ...[结果值] })，对该结果值进行判断用户定义的 then 想要返回的结果数据类型是何种
                * */
                //若传入的 成功回调 返回的是一个 Promise 对象，则直接执行 then 方法，重复执行一次 resolve/reject 方法，设定要对应的状态及结果即可
                if (res instanceof Promise) {
                    res.then(v => {
                        resolve(v);
                    }, e => {
                        reject(e);
                    });
                } else {
                    //若传入的 成功回调 是一个非 Promise 数据，res 也就是返回结果值，则直接执行 resolve() ，改变 then 返回的 Promise 对象状态为 成功 即可
                    resolve(res);
                }
            } catch (e) {
                //若传入的 成功回调 throw 抛出了异常，则直接捕捉，并设定返回的新 Promise 对象的状态为 失败
                reject(e);
            }
        } else if (this['[[PromiseState]]'] === 'rejected') {
            onRejected(this['[[PromiseResult]]']);
        } else if (this['[[PromiseState]]'] === 'pending') {
            /*（保存回调函数）
            *  Promise 状态为 pending ,意味着是异步任务，then 是无法输出异步任务的结果值的了，
            * 那么它的工作则是将用户传入的 onResolved, onRejected 两个回调（v=>{},e=>{}）传递给 Promise 实例对象 的 callback 属性，
            * 在 Promise 内部等待异步任务执行完毕，解释器回到Promise 内部时，在内部对异步任务的结果进行处理输出。这之后就不关 then 的事了。
            *  */
            /*
            * 不论设定一个/多个 then 回调，都可以保存到 callbacks 属性中保存下来，以便于实现多个 then 回调的结果值处理
            * */
            this.callbacks.push({
                onResolved,
                onRejected
            });
        }
    });
}
```

![](js-media/Promise 同步 then 返回结果实现.png)

#### Ⅳ 异步任务的 then 返回结果实现

当 Promise  内部是异步任务时，由于当解释器执行到 `then` 时，Promise 状态还是 `pending` ，所以会进入到 `[[PromiseState]] === 'pending'`  的判断中处理：

```javascript
else if (this['[[PromiseState]]'] === 'pending') {
      this.callbacks.push({
          onResolved,
          onRejected
      });
}
```

而在此处，只是应对了多个 `then` 回调的处理，即：将多个回调函数保存到 `callbacks` 属性中，当异步任务完成，解释器回到 Promise 内部时，再对Promise 的状态进行处理，而这也造成了 `then` 返回的是 `pending` 状态的 Promise。

故，**需要在 `then`  中对 `pending `状态的 Promise 进行处理，根据传入的回调函数返回结果，来当场修改 `then` 要返回的新 Promise 的状态及结果值**。

```javascript
const _this = this;
...
else if (this['[[PromiseState]]'] === 'pending') {
	this.callbacks.push({
		onResolved: function () {
            //_this : 由于调用者是 callbacks ，获取不到 PromiseResult，所以需要提前保存 this 指向。
			let res = onResolved(_this['[[PromiseResult]]']);
  			try {
				if (res instanceof Promise) {
    				res.then(v => {
  						resolve(v);
					}, e => {
						reject(e);
					})
				} else {
					reject(res);
				}
			} catch (e) {
				reject(res);
			}
		},
        onRejected: function () {
            //_this : 由于调用者是 callbacks ，获取不到 PromiseResult，所以需要提前保存 this 指向。
			let res = onRejected(_this['[[PromiseResult]]']);
  			try {
				if (res instanceof Promise) {
    				res.then(v => {
  						resolve(v);
					}, e => {
						reject(e);
					})
				} else {
					reject(res);
				}
			} catch (e) {
				reject(res);
			}
		}
    }
```

#### Ⅴ 失败结果的处理 / then 函数代码优化

前面只有对 `pending` 和 `fulfilled` 状态的 Promise 处理，当 `then` 中调用的 Promise 状态为 `rejected` 时，并未作出处理，导致失败状态的 Promise 调用 `then` 之后返回的是 `pending`  状态的 新 Promise，故需要对其进行处理。

```javascript
// then : 返回一个 Promise 对象，若 onResolved ，即用户传入的成功回调，没有任何返回值，则直接返回一个状态为 fulfilled，结果值为 undefined 的新 Promise
Promise.prototype.then = function (onResolved, onRejected) {
    const _this = this;

    return new Promise((resolve, reject) => {
        //封装重复代码
        function callback(type) {
            try {
                //将对象结果值传入给用户给定的回调，用于调用输出。 value=>{} value == this['[[PromiseResult]]']
                let res = type(_this['[[PromiseResult]]']);
                //注：直接调用的函数，其调用者都是 window/global

                /*
                * res : onResolved 的返回结果，即 then(v=>{ ...[结果值] })，对该结果值进行判断用户定义的 then 想要返回的结果数据类型是何种
                * */
                //若传入的 成功回调 返回的是一个 Promise 对象，则直接执行 then 方法，重复执行一次 resolve/reject 方法，设定要对应的状态及结果即可
                if (res instanceof Promise) {
                    res.then(v => {
                        resolve(v);
                    }, e => {
                        reject(e);
                    });
                } else {
                    //若传入的 成功回调 是一个非 Promise 数据，res 也就是返回结果值，则直接执行 resolve() ，改变 then 返回的 Promise 对象状态为 成功 即可
                    resolve(res);
                }
            } catch (e) {
                //若传入的 成功回调 throw 抛出了异常，则直接捕捉，并设定返回的新 Promise 对象的状态为 失败
                reject(e);
            }
        }
        
        //根据 promise 对象状态执行相应的回调函数，onResolved, onRejected 为用户传入的回调函数。
        if (this['[[PromiseState]]'] === 'fulfilled') {
            callback(onResolved);
        } else if (this['[[PromiseState]]'] === 'rejected') {
            callback(onRejected);
        } else if (this['[[PromiseState]]'] === 'pending') {
            /*（保存回调函数）
            *  Promise 状态为 pending ,意味着是异步任务，then 是无法输出异步任务的结果值的了，
            * 那么它的工作则是将用户传入的 onResolved, onRejected 两个回调（v=>{},e=>{}）传递给 Promise 实例对象 的 callback 属性，
            * 在 Promise 内部等待异步任务执行完毕，解释器回到Promise 内部时，在内部对异步任务的结果进行处理输出。这之后就不关 then 的事了。
            *  */
            /*
            * 不论设定一个/多个 then 回调，都可以保存到 callbacks 属性中保存下来，以便于实现多个 then 回调的结果值处理
            * */
            this.callbacks.push({
                onResolved: function () {
                    /*
                    * 在 then 中对 pending 状态的 Promise 进行处理，then 返回的新 Promise 的状态是根据传入回调的返回结果而设定的，
                    * 故需要在此处对传入回调 onResolved/onRejected 的结果值进行判断，并作出对应的处理
                    * */
                    //_this : 由于调用者是 callbacks ，获取不到 PromiseResult，所以需要提前保存 this 指向。
                    callback(onResolved);
                },
                onRejected: function () {
                    callback(onRejected);
                }
            });
        }
    });
}
```

#### Ⅵ then 回调的异步执行

**then 方法的 成功/失败 回调其实是异步执行的**，也就是等所有同步代码执行完毕之后，再执行 `then`  中的 `onResolved` 和 `onRejected`  回调函数，为此，需要将 `then` 函数作出改进。

> 直接在改变状态的地方加个定时器，设为异步任务。

Promise  ：

```javascript
//resolve 函数  data ：用户传入的成功结果值
function resolve(data) {

    ...
    setTimeout(()=> {
        _this.callbacks.forEach(item => {
            item.onResolved(data);
        });
   });
}

//reject 函数   reason ：用户传入的失败结果值
function reject(reason) {

    ...
    setTimeout(()=> {
        _this.callbacks.forEach(item => {
            item.onRejected(reason);
        });
    });
}
```

then ：

```javascript
Promise.prototype.then = function (){
    ...
    //根据 promise 对象状态执行相应的回调函数，onResolved, onRejected 为用户传入的回调函数。
    if (this['[[PromiseState]]'] === 'fulfilled') {
        setTimeout(()=> {
            callback(onResolved);
        });
    } else if (this['[[PromiseState]]'] === 'rejected') {
        setTimeout(()=> {
             callback(onRejected);
        });
    }
    ...
}
```

### ⑥ catch 方法实现

#### 基本功能实现

`catch` 方法的作用就相当于是直接返回一个 失败状态 的Promise，所以直接在内部调用 `then` 即可。

```javascript
Promise.prototype.catch = function (onRejected) {
    // catch 捕捉到 Promise 抛出的异常，直接返回一个 失败状态  的Promise。
    return this.then(undefined,onRejected);
}
```

#### 异常穿透

异常穿透：设定多个 `then` ，若 Promise 内部 或 多个`then`  方法抛出异常，则直接由最后一行的 `catch` 来处理。

前提：一般情况下，异常穿透的多个 `then` 都不会传入第二个参数 `onRejected` ，而是统一由最后的 `catch` 来处理异常。利用这个特性，**当 `then` 不传入 `onRejected` 回调参数时，在 `then` 函数中对其判断，为避免由于 `onRejected` 为 `undefined` 而导致抛出 `undefined is not funtion` 异常，将 `onRejected` 重新赋值为一个回调，在新定义的 `onRejected` 中直接 `throw` 抛出异常即可**。

> 若多个 `then` 中有一个 `then` 传入了 第二个参数 `onRejected` ，那么直接交由它处理即可。

```javascript
Promise.prototype.then = function (onResolved, onRejected) {
    const _this = this;

    //若不传入 onRejected 失败回调，则直接抛出异常，由后面的 catch 来处理
    if(typeof onRejected !== 'function') {
        onRejected = reason => {
            throw reason;
        }
    }
	
    ...
}
```

原理如图：

![](js-media/catch 异常穿透处理过程.png)

#### 值传递

值传递：指的是 多个 `then` 中 `then` 可以不传入任何 成功/失败 回调，而依旧可以往下执行。

> 如：p.then().then(v=>{},e=> {})

值传递只需对第一个 成功回调 判断是否为 `undefined`，若是，则直接将 `onResolved`  重新赋值为一个 **带参数的回调（以适配后面 then 的 onResolved）**即可。

示例：

```javascript
//值传递，若不传入 onResolved 成功回调，则直接将其赋值为一个 带参数的回调即可，以适配下一个 then 的 onResolved
if (typeof onResolved !== 'function') {
    onResolved = value => value;
    // value => { return value; }
}
```

### ⑦ resolve 方法实现

resolve ：返回一个新 Promise ，接收一个参数，该参数决定了返回的 Promise 的状态及结果。

- 若传入非 Promise 类型数据，返回 成功状态 的Promise
- 若传入 Promise 对象，由传入的 Promise 来决定返回的 新 Promise 的状态及结果。

```javascript
Promise.resolve = function (value){
    return new Promise((resolve,reject)=> {
       if(value instanceof Promise){ // Promise 类型数据
          value.then(v=> {
              resolve(v);
          },e => {
              reject(e);
          })
       } else { // 非 Promise 类型数据
			resolve(value);           
       }
    });
}
```

### ⑧ reject 方法实现

reject：总是返回一个 失败状态 新 Promise ，接收一个参数，该参数决定了返回的 Promise 的结果。

```javascript
Promise.reject = function (reason){
    return new Promise((resolve,reject)=> {
        reject(reason);
    });
}
```

### ⑨ all 方法实现

> all ：接收一个 Promise 数组，返回一个新 Promise 。
>
> Promise 的状态：若传入的全部 Promise 对象都为成功则返回的 Promise 对象状态为成功，否则若有一个 Promise 失败，则为失败。
>
> 结果：若为成功，则结果为全部 Promise 执行结果组成的数组；若为失败，则结果为失败的 Promise 的结果。

思路：首先 `return `  一个Promise对象，在 Promise 对象内，对传入的 `promises`  数组进行遍历，将传入的 Promise 数组的每个 Promise 遍历出来，并执行 `then` ，这是因为若 Promise 状态改变就会调用对应的 `onResolved`/ `onRejected`，在这两个回调中就可以得知当前 Promise 是 成功/失败。在 Promise 对象 中 声明一个计数器、数组容器，若 Promise 执行 `onResolved` ，则计数器 +1，直到 计数器 `=` `promises.length`，代表全部 Promise 状态都为成功，则返回 成功的 Promise。同时数组容器也接收当前 Promise 的结果值 `value`，若当前 Promise 执行 `onRejected` ，则直接执行 `reject` ，返回失败状态的 Promise 即可。

```javascript
Promise.all =  function (promises){
    return new Promsie((resolve,reject)=> {
        let count = 0; //计数器，用于记录 成功状态 的Promise 个数
        let res = []; //Promise 结果数组容器，用于存储每个 成功状态的 Promise 的结果值
        for(let i = 0; i < promises.length; i++){
            promises[i].then(v=> {
                count ++; //若 Promise 执行 onResolved 回调，则代表当前 Promise 状态为 成功，则计数器 +1
                // 将当前 Promise 的结果值存入数组，之所以不用res.push() ，是因为可能当前 Promise 为失败，则索引错位。
                res[i] = v; 
                if(count === promises.length){ //若计数器长度 === 传入 Promise 数组的长度，代表全部 Promise 都为成功
                   resolve(res); //返回结果值为 全部成功状态 Promise 的结果组成的新Promise
                }
                
            },e=> {
                //若有 Promise 执行为失败，则直接返回一个 失败状态 的 Promise。
                reject(e);
            });
        }
    });
}
```

### ⑩ race 方法实现

> race ：返回一个 新 Promise，接收一个 Promise 数组。
>
> 状态：根据传入 Promise 数组的第一个改变状态的 Promise 的状态为准。
>
> 结果：根据传入 Promise 数组的第一个改变状态的 Promise 的结果为准。

思路：返回一个 Promise，在 Promise 中对  传入 `promises`  数组遍历，直接调用 `then`，并在对应 成功/失败 回调执行 `resolve`、`reject` ，于此来改变返回 Promise 的状态。

```javascript
Promise.race = function (promises){
    return new Promise((resolve,reject)=> {
        for(let i = 0; i < promises.length; i++){
            //根据第一个改变状态的 Promise 来决定返回新 Promise 的状态及结果
            promises[i].then(v=> {
                resolve(v);
            },e=> {
                reject(e);
            });
        }
    });
}
```

### 最终实现版本

#### function 版本

```javascript
/*
* Promise 自定义封装
* */
/**
 * 构造函数
 * @param {function} excutor
 * */

function Promise(executor) {
    //初始化属性
    this['[[PromiseState]]'] = 'pending';
    this['[[PromiseResult]]'] = null;

    //初始化 callbacks 属性，用于存储用户传入的 onResolve\onRejected 两个回调（一个/多个），处理异步任务的结果输出
    this.callbacks = [];
    /*
    * 由于 executor 回调函数是当前环境的全局对象来负责调用执行的，所以当 Promise实例化并执行时，
    * 其实是 window/global 来调用的resolve 和 reject 两个函数。
    * 这是因为，executor 是回调函数，JS 会将回调函数分离出来放入事件容器内单独执行，所以调用者是 Window。
    * 需要在此，将 this 指向记录下来，避免被全集对象覆盖
    * */
    const _this = this;

    //resolve 函数  data ：用户传入的成功结果值
    function resolve(data) {
        /*
        * 判断 Promise 对象状态，Promise 规定状态只能改一次，要么 fulfilled ，要么 rejected
        * 不能存在状态多次修改的情况，故需要对对象状态做出判断，若对象状态 PromiseState 为 pending 则代表未更改过状态，可以进行改变，否则不能
        * */
        if (_this['[[PromiseState]]'] !== 'pending') return;

        _this['[[PromiseState]]'] = 'fulfilled'; // 改变 Promise 对象结果值
        _this['[[PromiseResult]]'] = data; //改变 Promise 对象状态

        /*
        * 当异步任务执行完毕，要调用 resolve 函数对 Promise 对象状态进行改变时，
        * 先判断 then 是否将用户传入的 成功回调 拿回来了，若存在，则直接执行，使用用户传入的成功回调对结果值进行处理
        * 将用户传入的多个回调遍历出来，并执行输出，以实现多个 then 的回调
        * */
        setTimeout(()=> {
            _this.callbacks.forEach(item => {
                item.onResolved(data);
            });
        });
    }

    //reject 函数   reason ：用户传入的失败结果值
    function reject(reason) {
        if (_this['[[PromiseState]]'] !== 'pending') return;

        _this['[[PromiseState]]'] = 'rejected'; // 改变 Promise 对象结果值
        _this['[[PromiseResult]]'] = reason; // 改变 Promise 对象状态

        /*
        * 当异步任务执行完毕，要调用 reject 函数对 Promise 对象状态进行改变时，
        * 先判断 then 是否将用户传入的 失败回调 拿回来了，若存在，则直接执行，使用用户传入的 失败回调 对结果值进行处理
        * 将用户传入的多个回调遍历出来，并执行输出，以实现多个 then 的回调
        * */
        setTimeout(()=> {
            _this.callbacks.forEach(item => {
                item.onRejected(reason);
            });
        });
    }

    /*
    * executor() : 执行器，需要传入两个参数 resolve,reject，用于在 executor 内部执行，
    * 即 executor 这个回调函数内是用户自定义实现了一些异步任务，而它需要通过调用 resolve, reject 两个函数来改变对象的状态/结果值
    * 而这两个函数是 Promise 自带的，所以需要封装这两个函数给予用户使用。
    * */
    try {
        //在 Promise 内部 excutor 执行器是同步调用的，即直接执行传入的 (resolve,reject)=> {} 回调
        // 传入这两个参数，这样外部就可以调用这两个函数了
        executor(resolve, reject);
    } catch (e) {
        //异常处理，当用户传入的 executor 回调函数抛出异常时，调用 reject() 函数改变对象的状态及结果值
        reject(e);
    }
}

/*定义接口方法*/
// then : 返回一个 Promise 对象，若 onResolved ，即用户传入的成功回调，没有任何返回值，则直接返回一个状态为 fulfilled，结果值为 undefined 的新 Promise
Promise.prototype.then = function (onResolved, onRejected) {
    const _this = this;

    //若不传入 onRejected 失败回调，则直接抛出异常，由后面的 catch 来处理
    if (typeof onRejected !== 'function') {
        onRejected = reason => {
            throw reason;
        }
    }

    //值传递，若不传入 onResolved 成功回调，则直接将其赋值为一个 带参数的回调即可，以适配下一个 then 的 onResolved
    if (typeof onResolved !== 'function') {
        onResolved = value => value;
        // value => { return value; }
    }

    return new Promise((resolve, reject) => {
        //封装重复代码
        function callback(type) {
            try {
                //将对象结果值传入给用户给定的回调，用于调用输出。 value=>{} value == this['[[PromiseResult]]']
                let res = type(_this['[[PromiseResult]]']);

                /*
                * res : onResolved 的返回结果，即 then(v=>{ ...[结果值] })，对该结果值进行判断用户定义的 then 想要返回的结果数据类型是何种
                * */
                //若传入的 成功回调 返回的是一个 Promise 对象，则直接执行 then 方法，重复执行一次 resolve/reject 方法，设定要对应的状态及结果即可
                if (res instanceof Promise) {
                    res.then(v => {
                        resolve(v);
                    }, e => {
                        reject(e);
                    });
                } else {
                    //若传入的 成功回调 是一个非 Promise 数据，res 也就是返回结果值，则直接执行 resolve() ，改变 then 返回的 Promise 对象状态为 成功 即可
                    resolve(res);
                }
            } catch (e) {
                //若传入的 成功回调 throw 抛出了异常，则直接捕捉，并设定返回的新 Promise 对象的状态为 失败
                reject(e);
            }
        }

        //根据 promise 对象状态执行相应的回调函数，onResolved, onRejected 为用户传入的回调函数。
        if (this['[[PromiseState]]'] === 'fulfilled') {
            setTimeout(()=> {
                callback(onResolved);
            });
        } else if (this['[[PromiseState]]'] === 'rejected') {
            setTimeout(()=> {
                callback(onRejected);
            });
        } else if (this['[[PromiseState]]'] === 'pending') {
            /*（保存回调函数）
            *  Promise 状态为 pending ,意味着是异步任务，then 是无法输出异步任务的结果值的了，
            * 那么它的工作则是将用户传入的 onResolved, onRejected 两个回调（v=>{},e=>{}）传递给 Promise 实例对象 的 callback 属性，
            * 在 Promise 内部等待异步任务执行完毕，解释器回到Promise 内部时，在内部对异步任务的结果进行处理输出。这之后就不关 then 的事了。
            *  */
            /*
            * 不论设定一个/多个 then 回调，都可以保存到 callbacks 属性中保存下来，以便于实现多个 then 回调的结果值处理
            * */
            this.callbacks.push({
                onResolved: function () {
                    /*
                    * 在 then 中对 pending 状态的 Promise 进行处理，then 返回的新 Promise 的状态是根据传入回调的返回结果而设定的，
                    * 故需要在此处对传入回调 onResolved/onRejected 的结果值进行判断，并作出对应的处理
                    * */
                    //_this : 由于调用者是 callbacks ，获取不到 PromiseResult，所以需要提前保存 this 指向。
                    callback(onResolved);
                },
                onRejected: function () {
                    callback(onRejected);
                }
            });
        }
    });
}

Promise.prototype.catch = function (onRejected) {
    // catch 捕捉到 Promise 抛出的异常，直接返回一个 失败状态  的Promise。
    return this.then(undefined, onRejected);
}

Promise.resolve = function (value){
    return new Promise((resolve,reject)=> {
        if(value instanceof Promise){ // Promise 类型数据
            value.then(v=> {
                resolve(v);
            },e => {
                reject(e);
            })
        } else { // 非 Promise 类型数据
            resolve(value);
        }
    });
}

Promise.reject = function (reason){
    return new Promise((resolve,reject)=> {
        reject(reason);
    });
}

Promise.all =  function (promises){
    return new Promise((resolve,reject)=> {
        let count = 0; //计数器，用于记录 成功状态 的Promise 个数
        let res = []; //Promise 结果数组容器，用于存储每个 成功状态的 Promise 的结果值
        for(let i = 0; i < promises.length; i++){
            promises[i].then(v=> {
                count ++; //若 Promise 执行 onResolved 回调，则代表当前 Promise 状态为 成功，则计数器 +1
                // 将当前 Promise 的结果值存入数组，之所以不用res.push() ，是因为可能当前 Promise 为失败，则索引错位。
                res[i] = v;
                if(count === promises.length){ //若计数器长度 === 传入 Promise 数组的长度，代表全部 Promise 都为成功
                    resolve(res); //返回结果值为 全部成功状态 Promise 的结果组成的新Promise
                }

            },e=> {
                //若有 Promise 执行为失败，则直接返回一个 失败状态 的 Promise。
                reject(e);
            });
        }
    });
}

Promise.race = function (promises){
    return new Promise((resolve,reject)=> {
        for(let i = 0; i < promises.length; i++){
            //根据第一个改变状态的 Promise 来决定返回新 Promise 的状态及结果
            promises[i].then(v=> {
                resolve(v);
            },e=> {
                reject(e);
            });
        }
    });
}
```

#### class 版本

```javascript
/*
* Promise 自定义封装
* */
/**
 * 构造函数
 * @param {function} excutor
 * */

class Promise {
    constructor(executor) {
        this['[[PromiseState]]'] = 'pending';
        this['[[PromiseResult]]'] = null;
        this.callbacks = [];

        const _this = this;

        function resolve(data) {

            if (_this['[[PromiseState]]'] !== 'pending') return;

            _this['[[PromiseState]]'] = 'fulfilled'; // 改变 Promise 对象结果值
            _this['[[PromiseResult]]'] = data; //改变 Promise 对象状态

            setTimeout(()=> {
                _this.callbacks.forEach(item => {
                    item.onResolved(data);
                });
            });
        }

        function reject(reason) {
            if (_this['[[PromiseState]]'] !== 'pending') return;

            _this['[[PromiseState]]'] = 'rejected'; // 改变 Promise 对象结果值
            _this['[[PromiseResult]]'] = reason; // 改变 Promise 对象状态

            setTimeout(()=> {
                _this.callbacks.forEach(item => {
                    item.onRejected(reason);
                });
            });
        }

        try {
            executor(resolve, reject);
        } catch (e) {
            reject(e);
        }
    }

    then(onResolved, onRejected) {
        const _this = this;

        if (typeof onRejected !== 'function') {
            onRejected = reason => {
                throw reason;
            }
        }

        if (typeof onResolved !== 'function') {
            onResolved = value => value;
        }

        return new Promise((resolve, reject) => {
            function callback(type) {
                try {
                    let res = type(_this['[[PromiseResult]]']);

                    if (res instanceof Promise) {
                        res.then(v => {
                            resolve(v);
                        }, e => {
                            reject(e);
                        });
                    } else {
                        resolve(res);
                    }
                } catch (e) {
                    reject(e);
                }
            }

            if (this['[[PromiseState]]'] === 'fulfilled') {
                setTimeout(()=> {
                    callback(onResolved);
                });
            } else if (this['[[PromiseState]]'] === 'rejected') {
                setTimeout(()=> {
                    callback(onRejected);
                });
            } else if (this['[[PromiseState]]'] === 'pending') {
                this.callbacks.push({
                    onResolved: function () {
                        callback(onResolved);
                    },
                    onRejected: function () {
                        callback(onRejected);
                    }
                });
            }
        });
    }

    catch(onRejected) {
        return this.then(undefined, onRejected);
    }

    static resolve(value){
        return new Promise((resolve,reject)=> {
            if(value instanceof Promise){
                value.then(v=> {
                    resolve(v);
                },e => {
                    reject(e);
                })
            } else {
                resolve(value);
            }
        });
    }

    static reject(reason){
        return new Promise((resolve,reject)=> {
            reject(reason);
        });
    }

    static all(promises){
        return new Promise((resolve,reject)=> {
            let count = 0;
            let res = [];
            for(let i = 0; i < promises.length; i++){
                promises[i].then(v=> {
                    count ++;
                    res[i] = v;
                    if(count === promises.length){
                        resolve(res);
                    }

                },e=> {
                    reject(e);
                });
            }
        });
    }

    static race(promises){
        return new Promise((resolve,reject)=> {
            for(let i = 0; i < promises.length; i++){
                promises[i].then(v=> {
                    resolve(v);
                },e=> {
                    reject(e);
                });
            }
        });
    }
}
```

