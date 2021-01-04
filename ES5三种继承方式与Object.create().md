    /*
    原型链继承

    缺点：
    1.Child实例可以重写Parent上的方法，从而影响到所有实例（包括Parent的实例）；
    2.Parent的私有属性和方法不能被Child继承为私有，所有实例公用；

    function Parent(height){
       this.uname = "parent";
       this.height = height;
    }

    Parent.prototype.getName = function (){
            return this.uname
    }

    function Child (){
        this.age = 30;
    }

    Child.prototype = new Parent();
    Child.prototype.constructor = Child;
    const child = new Child();

    console.log(child.getName());

    //Child的实例化对象可以重写Parent的原型方法 从而影响到所有Parent和Child的实例
    child.__proto__.__proto__.getName = "aaaa";
    console.log(child.getName);
    */

    /*
    call继承（构造函数继承）
    缺点：只支持继承私有属性，相比上一种，私有属性被继承为私有属性，但原型链上的东西都没有继承下来


    function Parent(height){
       this.uname = "parent";
       this.height = height;
    }

    Parent.prototype.getName = function (){
        return this.uname
    }

    function Child (){
        //使用call改变Parent里的this指向给Child赋能 只支持继承私有属性
        Parent.call(this);
        this.age = 30;
    }

    const child = new Child();

    console.log(child.uname)
    */


    /*
    组合继承 call+原型链 组合继承
    *
    缺点：一次继承执行了两次Parent

    function Parent(height){
       this.uname = "parent";
       this.height = height;
    }

    Parent.prototype.getName = function (){
        return this.uname
    }

    function Child (){
        //使用call改变Parent里的this指向给Child私有属性赋能
        //call执行了一次Parent
        Parent.call(this);
        this.age = 30;
    }

    //继承原型属性
    //new执行了一次Parent
    Child.prototype = new Parent();
    Child.prototype.constructor = Child;

    const child = new Child();

    console.log(child.uname)
   
    */

    /*
    组合寄生式继承


    function Parent(height) {
        this.uname = "parent";
        this.height = height;
    }

    Parent.prototype.getName = function () {
        return this.uname
    }

    function Child() {
        //使用call改变Parent里的this指向给Child私有属性赋能
        //call执行了一次Parent
        Parent.call(this);
        this.age = 30;
    }

    //继承原型属性
    //new执行了一次Parent
    Child.prototype = Object.create(Parent.prototype);
    Child.prototype.constructor = Child;

    const child = new Child();

    console.log(child)
    */


    /*
    Object.create(obj) 做了什么？
    */
    
    1.创建了一个空对象 {}
    2.将空对象的 __proto__指向 obj

    const obj = {
        a:1
    }

    function Create(obj){
        const o = {};
        o.__proto__ = obj;
        return o;
    }

    //考虑到__proto__一般不直接使用 上面的Create可以换一种方式
    function Create(obj){
        function Fn(){}
        //fn.__proto__ = Fn.prototype;
        Fn.prototype = obj;
        return new Fn();
    }

    
    //Child.prototype = Object.create(Parent.prototype);
    //右边的本质是创建了一个`{}`,{}.__proto__ = Parent.prototype
    //连在一起是  Child.prototype = {};  Child.prototype.__proto__ = Parent.prototype;

    console.log(Object.create(obj));
    console.log(Create(obj));