## Swiper 插件【重点】

**swiper 4 中文网：<https://www.swiper.com.cn/>** 

Swiper 是一个很强大的免费开源的基于纯JavaScript打造的**滑动特效插件**，有很多软件公司制造出的网站，手机APP都使用它来完成一些滑动的特效，它主要涵盖有各种各样的轮播图切换效果，tabs 页面切换效果，等等，主要面向于手机，平板电脑等移动设备【当然，其中有些内容，PC端使用效果也很好】。

Swiper 插件主要使用于移动端的网站、移动web apps，native apps和hybrid apps。主要是为IOS而设计的，同时，在Android、WP8系统也有着良好的用户体验，Swiper从3.0开始不再全面支持PC端。因此，如需在PC上兼容更多的浏览器，可以选择[Swiper2.x](http://swiper2.swiper.com.cn/)（甚至支持IE7）。 

Swiper 插件主要有两种： 基于 jQuery || Zepto 实现的版本 以及 纯JavaScript 实现的版本。

引入：

```html
<!DOCTYPE html>
<html>
<head>
    ...
    <link rel="stylesheet" href="dist/css/swiper.min.css">
</head>
<body>
    ...
    /*如果引入的是基于jQuery / Zepto 的Swiper 版本，那么首先得引入 jQuery || Zepto */
    <script src="dist/js/swiper.min.js"></script>
    ...
</body>
</html>
```



使用 Swiper  插件很容易就能实现一些移动端的滑动特效。例如：轮播图：

##### 轮播图示例

基本结构

```html
<div class="swiper-container"> 【banner容器】
    <div class="swiper-wrapper"> 【ul 容器】
        <div class="swiper-slide">Slide 1</div>【li 图片容器】
        <div class="swiper-slide">Slide 2</div>
        <div class="swiper-slide">Slide 3</div>
    </div>
    <!-- 如果需要分页器 -->【点盒子容器】
    <div class="swiper-pagination"></div>
    
    <!-- 如果需要导航按钮 -->
    <div class="swiper-button-prev"></div>
    <div class="swiper-button-next"></div>
    
    <!-- 如果需要滚动条 -->
    <div class="swiper-scrollbar"></div>
</div>
<!--导航等组件可以放在container之外-->
```

初始化swiper：：最好是挨着</body>标签 

```javascript
<body>
    ...
    <script>        
      var mySwiper = new Swiper ('.swiper-container', {
        direction: 'vertical', // 垂直切换选项
        loop: true, // 循环模式选项

        // 如果需要分页器
        pagination: {
          el: '.swiper-pagination',
        },

        // 如果需要前进后退按钮
        navigation: {
          nextEl: '.swiper-button-next',
          prevEl: '.swiper-button-prev',
        },

        // 如果需要滚动条
        scrollbar: {
          el: '.swiper-scrollbar',
        },
      })        
    </script>
</body>
```

或者这样（Jquery和Zepto）(推荐)

```javascript
<script>
$(document).ready(function () {
 ...
})
</script>
```

与 bootstrap 一样，swiper 仅仅需要为元素添加指定的类样式，以及HTML 结构，以及JavaScript的一些初始化函数即可使用某个特定的功能。