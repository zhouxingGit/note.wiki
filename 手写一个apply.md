    Function.prototype.apply_ = function (obj) {
        obj = obj || window;
    
        let args = Array.from(arguments).slice(1);
    
        obj.fn = this;
    
        let value = obj.fn(...args);
    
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
    
    
    console.log(f.apply_(obj,[3,4]));
    console.log(f.apply(obj,[3,4]));
