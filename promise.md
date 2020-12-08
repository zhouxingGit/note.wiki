# promise 总结
promise 是ES6提供的一种异步编程解决方案，有三种状态 pending（进行中）、fulfilled（已成功）和rejected（已失败）,一旦状态从pending变成其他两种状态，则不可再发生变化；

## promise一些常用场景
### 1. import("/xxxx/xxx.json");
   ES6的import 导入一个模块 ，导入一个模块，返回一个promise，vue的路由懒加载就是使用这种方式完成的（[异步组件](https://cn.vuejs.org/v2/guide/components-dynamic-async.html)+jsonp）；
### 2. async/await; 
async 返回一个promise对象；
### 3. axios

## promise之then 回调函数
then 返回值是一个promise,他有两个回调函数，第一个回调函数是fulfilled时执行的，第二个是rejected时执行的；
* then的链式调用即是利用了then的返回值也是一个promise，可以无限then，可以这里理解 then是一个函数，then的入参是一个promise,输出也是promise；
* 当then输入一个 rejected 的时候，如果then有第二个回调函数，同时也有catch（promise.then(()=>{},()=>{console.log('then第二参')})).catch(err=>{console.log('catch')})，会输出'then第二参'，更推荐使用catch捕获而非第二个回调函数，如果没有第二个回调函数，会沿着链往下找catch;
* then的返回值如果是 string，number，{}等这些，都默认为 fulfilled

## promise之catch 回调函数
catch 和then不一样，他不会返回一个promise，用于捕获前面代码未处理的异常（有可能被前面的catch或者then的第二个回调函数捕获了）
## promise之finally 回调函数
不管前面的promise最终状态是什么，都会执行该回调函数

## promise包装(包装后的返回值都是promise)
### promise.all([p1,p2,p3]);
//所有的promise状态都为fulfilled的时候才返回fulfilled，否则返回rejected;
### promise.race([p1,p2,p3]);
//竞速 谁的状态先改变 状态就是这个改变的最终值，比如p3先变为rejected 则该包装的最终状态就是rejected;
### promise.any([p1,p2,p3]);
//只要有一个状态改变为 fulfilled 则该包装对象改为fulfilled 只有当所有promise都变成rejected 包装对象才变成rejected；
### promise.allSettled([p1,p2,p3]);
//等待所有promise状态都发生改变变成最终状态的时候，包装对象会变成 fulfilled 一般用于不关心返回值，只关心结束没结束的场景；

###  思考，promise.all如何防止一个请求返回rejected导致整个包装对象返回reject?

 * 这个场景下一般使用promise.allSettled()更加合适；
 * 如果一定要是用all,则可以对包装里面每个promise进行catch捕获，promise.all([p1.catch(()=>{return 'fail'}),p2.catch(()=>{return 'fail'}),p3.catch(()=>{return 'fail'})]),
   