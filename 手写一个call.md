Function.prototype.call_ = function (obj) {
        obj = obj || window;
    
        let arg = Array.from(arguments).slice(1);
    
        obj.fn = this;
    
        let value = obj.fn(...arg);
    
        delete obj.fn;
    
        return value
    };
    
    
    const obj = {
        a: 1,
        b: 2
    };
    
    function f(a, b) {
        return this.a + this.b + a + b;
    }
    
    
    console.log(f.call_(obj,3,4));
    console.log(f.call(obj,3,4));
