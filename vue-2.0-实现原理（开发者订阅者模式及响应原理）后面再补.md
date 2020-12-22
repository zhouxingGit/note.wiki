    let WATCH = null;//接收watcher

    //订阅者
    class Dep {
        constructor(){
            this.deps = [];
        }

        //添加一个监听者
        addDep(watcher){
            this.deps.push(watcher);
        }

        //通知更新
        notify(){
            this.deps.forEach(watcher=>{
                watcher.update();
            })
        }

    }

    //监听者
    class Watcher {
        //这里的key实际是没有的 为了演示一下获取一次options.data 添加一个watcher
        constructor(key,exp,vm,cb) {
            this.exp = exp;
            this.vm = vm;
            this.cb = cb;

            this.oldValue = this.getValue(key);
        }

        update() {
            this.cb();
            console.log("更新视图")
        }

        getValue(key){
            WATCH = this;//用一个全局对象去接收这个watcher

            const val = this.vm.options[key]; // 实际这个是另外的实现方式 获取这个属性的值是为了触发 Object.defineProperty里面的get实现自动订阅

            WATCH = null; //因为是同步函数 到这里 WATCH 已经加到 Dep 里面的 deps里去了 清空

            return val
        }
    }


    // 编译模板 这里不写了
    // 大致是遍历$el  找出元素中的 v-on:  v-model v-text {{}} 等指令花括号之类的
    // v-model 其实就是监听表单元素的 input方法
    class Compiler{
        constructor($el){
            this.eventListen();
        }

        //这里特指表单元素
        eventListen(el){
            //这里仅演示如何获取到新的值 实现双向绑定
            el.addEventListener("input",function (e) {
                let newVal = e.target.value;


            })
        }
    }


    class Vue {
        constructor(options) {
            this.$data = options.data;
            this.$el = options.el;

            this.proxyData(this.$data);

            new Compiler(options.el);

            this.observe(this.$data);
        }

        //代理访问data
        //this.a = this.$data.a;
        proxyData(data) {
            if (typeof data === "object") {
                Object.keys(data).forEach(key => {
                    //当访问 this 下的 key属性 返回data里面的 key属性  实现代理
                    //设置也是一样
                    Object.defineProperty(this, key, {
                        get() {
                            return data[key];
                        },
                        set(newVal) {
                            if (data[key] !== newVal) {
                                data[key] = newVal;
                            }
                        }
                    });
                });
            }
        }

        //遍历收集依赖
        observe(data){
            Object.keys(data).forEach(item => {
                this.Directive(data, item, data[item]);
            });
        }

        //收集一个依赖
        Directive(obj, key, val) {
            let dep = new Dep();
            if (typeof val === "object") {
                this.observe(val);
            }

            if (Array.isArray(val)) {

            }

            //val 闭包贮存变量
            Object.defineProperty(obj, key, {
                get:()=> {
                    console.log(`获取属性${key}:值为${val}`);
                    const target = WATCH;
                    target && dep.addDep(target);  //获取的时候收集watcher
                    return val;
                },
                set:(newVal)=> {
                    if (newVal !== val) {
                        console.log(`设置属性${key}:新值为${newVal}`);
                        this.observe(newVal);
                        val = newVal;

                        dep.notify();//触发订阅通知
                    }
                },
            });
        }
    }

