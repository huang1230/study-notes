# 源码分析

### 准备知识

#### [].slice.call()

作用：将伪数组转换为真数组。

```javascript
//1、[].slice.call(obj) 将伪数组转换为真数组
// 伪数组：不是 Array 的实例，有着数组的部分特性【有 length 属性，可迭代】，一般为 Object 对象类型
const lis = document.querySelectorAll('li');
console.log(lis instanceof Array,lis[1].innerHTML,lis.forEach); // false "B" forEach(){ [native code] }
//转为真数组
const lis2 = Array.prototype.slice.call(lis);
/*
 * [].slice.call() / Array.prototype.slice.call() 对比：
 *   后者更有效率，因为前者的 [] 是个实例对象，需要在内存中创建，且还得根据原型链查找 call 方法，比较消耗内存。
 *   而后者，直接可以根据 prototype 对象属性查找到 call 方法。
 * */
console.log(lis2 instanceof Array,lis2[1].innerHTML,lis2.forEach); 
// false "B" forEach(){ [native code] }
```

#### Object.defineProperty(obj,'',{});

作用：为对象重新定义一个属性。

```html
<script>
    /*2、
      Object.defineProperty(obj,'',{});
        作用：为对象重新定义一个属性
        参数：要添加属性的对象 obj, 属性名，属性描述对象
        描述：Vue 的 数据绑定原理 就是通过 Object.defineProperty() 方法来实现的，由于这是 ES5 语法，不支持 IE8，所以 Vue 项目不能运行在 IE 8环境下。
        {} : {
            configurable : 是否可以被重定义
            enumerable : 是否能被遍历
            writable : 是否可被写
            value : 属性值，初始值为 undefined
            get() : 回调函数，根据其他相关的属性动态计算得到当前属性值
            set() : 回调函数，监视当前属性值的变化，更新其他相关的属性值
        }
    */
    let obj = {
        firstName : 'A',
        lastName : 'B'
    }
    Object.defineProperty(obj,'fullName',{
        configurable : false,
        enumerable : true,
        writable : true,
        value : 'C'
    });
    const names = Object.keys(obj);
    console.log(names);

    Object.defineProperty(obj,'fullName2',{
        get () {
            return this.firstName + '-' + this.lastName;
        },
        set (value) {
            const names = value.split('-');
            this.firstName = names[0];
            this.lastName = names[1];
        }
    })

    const names2 = Object.keys(obj);
    console.log(names2);
</script>
```

#### documentFragment

作用：为实现高效批量更新视图。

```html
<script>
    //documentFragment : 文档碎片（高效处理批量更新元素）
    // document : 对应显示的页面，包含 n 个 element，一旦更新 document 内部的某个元素，界面随之渲染更新。界面渲染次数较多。
    /* documentFragment ： 内存中保存 n 个 element 的容器对象（不与界面关联），
        若更新 fragment 中的某个 element ，界面不会立马更新，而是等 fragment 中所有 element 都更新完毕之后，再一次性将所有 element 渲染到页面上。
        以减少界面渲染次数来达到性能最优化。
    */
    const ul = document.querySelector('ul');
    // 1、 创建 fragment 容器
    const  fragment = document.createDocumentFragment();
    // 2、取出 ul 中所有子节点保存到 fragment 容器中
    let child;
    while(child = ul.firstChild){
        fragment.appendChild(child);
        // appendChild：首先会从 ul 身上移除获取到的 firstChild 元素，添加为 fragment 容器中的子节点，等待更新操作。
    }
    // 3、更新 fragment 中所有 li 的文本
    Array.prototype.slice.call(fragment.childNodes).forEach(node => {
       if(node.nodeType == 1){
           node.textContent = 'atguigu';
       }
    });
    // 4、将更新完的 fragment 中的内存插到 ul 中
    ul.appendChild(fragment);
</script>
```

### 数据代理

#### 描述

数据代理：**通过一个对象代理另一个对象中属性的操作[读/写]。**

```
例如：a 对象包含 b ，外部通过 a.xx 来操作，而 a 内部则是 a.b.xxx ，以此实现外部通过 a 来实际操作 b 的代理行为。
```

在 Vue 中，data 对象的所有属性的读写操作都由 vm 对象来完成，在 vm 对象中，包含了 _data 属性，该属性内部就是 data 对象的内容，vm 通过操作 _data 来间接操作外部的 data 对象数据。

基本实现流程：

- 通过 `Object.defineProperty()`  给 vm 添加 data 对象内的属性及对应的属性描述符
- 所有添加的属性都包含 `getter/setter` 
- `getter/setter`  内部去操作 data 中对应的属性数据

如图：

![](/vue-media/vm 的 data 数据代理.png)

#### 实现过程

Vue 内部先通过 `Object.keys()`  将 data 属性的所有属性名遍历出来之后调用 `proxy`  代理方法对每个传入的 data 数据项通过 `Object.defineProperty()`  重定义 `getter/setter`  方法，之后外部每次调用 vm 来修改/获取数据时，都是通过 `proxyGetter/proxySetter`  来完成，以此来实现数据代理。

如图：

![](/vue-media/vm 数据代理实现过程.png)

示例：

> MVVM.js :

```javascript
/*相当于 Vue 构造函数*/
function MVVM(options) {
    // 将配置对象 options 保存到 vm 中
    this.$options = options || {};
    // 将 data 对象保存到 vm 和变量 data 中。
    var data = this._data = this.$options.data;
    // 保存 vm
    var me = this;

    // 数据代理
    // 实现 vm.xxx -> vm._data.xxx
    // 遍历 data 中所有的属性
    Object.keys(data).forEach(function(key) { // key 是data的某个属性名
        me._proxyData(key); //对指定的属性实现代理
    });
}

MVVM.prototype = {
    constructor: MVVM,

    /*实现指定属性代理的方法*/
    _proxyData: function(key, setter, getter) {
        //保存 vm
        var me = this;
        // 通过属性描述符给 vm 添加指定属性名的属性
        setter = setter || 
        Object.defineProperty(me, key, {
            configurable: false, //不能重新定义
            enumerable: true, // 可枚举遍历
            //当通过 vm.xxx 读取属性时调用，从 data 中获取对应的属性值返回。 代理 读 操作。
            get: function proxyGetter() {
                return me._data[key];
            },
            //当通过 vm.xxx = value 时，value 被保存到 data 中对应的属性上。 代理 写 操作。
            set: function proxySetter(newVal) {
                me._data[key] = newVal;
            }
        });
    }
};
```
