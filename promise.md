# promise 总结
promise 是ES6提供的一种异步编程解决方案，有三种状态 pending（进行中）、fulfilled（已成功）和rejected（已失败）,一旦状态从pending变成其他两种状态，则不可再发生变化；

## promise一些常用场景
### 1. import("/xxxx/xxx.json");
   ES6的import 导入一个模块 ，导入一个模块，返回一个promise，vue的路由懒加载就是使用这种方式完成的（[异步组件](https://cn.vuejs.org/v2/guide/components-dynamic-async.html)+jsonp）；
### 2. async/await; 
async 返回一个promise对象；
### 3. axios
   