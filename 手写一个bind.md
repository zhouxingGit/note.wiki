    Function.prototype.bind_ = function (obj) {
        let args = Array.from(arguments).slice(1);
    
        let fn = this;

        // 和call apply不同的是 bind不立即执行 而是返回一个匿名函数
        return function () {
            //二次调用也需要抓取arguments对象
            var params = Array.from(arguments);
    
            fn.apply(obj, args.concat(params));
        };  
    };
    
    function f(b,c) {
        console.log(this.a,b,c)
    }
    
    let obj = {
        a:1
    };
    
    f.bind_(obj)(1,2);
    f.bind(obj)(1,2);
    
    
    
