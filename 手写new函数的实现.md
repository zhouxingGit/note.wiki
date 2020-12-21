### new 一个函数时经历什么？

* 创建一个空对象
* 将空对象的原型(`__prooto__`)指向 构造函数的 `prototype`
* 在该对象的环境下执行构造函数，目的是使构造函数上的属性指向obj（继承）,下面使用了call改变this指向并执行
* 返回该对象  
  
  

   function Fn(Func,...arg) {
        const obj = {};
    
        obj.__proto__ = Func.prototype;
    
        Func.call(obj,...arg);
    
        return obj
    }
    
    function Func(a,b,c) {
        this.a = a;
        this.b = b;
        this.c = c;
    
        return this.a + this.b + this.c
    }
    
    let fn = Fn(Func,1,2,3);
    
    console.log(fn instanceof Func);
    console.log(fn.__proto__ === Func.prototype);