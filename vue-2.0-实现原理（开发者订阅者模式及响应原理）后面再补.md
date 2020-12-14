    //订阅者
    class Dep{
    
    }
    
    //监听者
    class Watcher{
    
    }
    
    //遍历依赖
    class Observe{
        constructor(data){
            Object.keys(data).forEach(item=>{
                this.Directive(data,item,data[item])
            })
        }
    
        Directive(obj,key,val){
            let dep = new Dep();
            if(typeof val === 'object'){
                new Observe(val);
            }
    
            if(Array.isArray(val)){
    
            }
    
            Object.defineProperty(obj,key,{
                get(){
                    console.log(`获取属性${key}:值为${val}`);
                    return val
                },
                set(newVal){
                    if(newVal !== val){
                        console.log(`设置属性${key}:新值为${newVal}`);
                        val = newVal;
                        this.update('ss');
                    }
                },
            });
        }
    
        static update(){
            console.log("视图更新");
        }
    }
    
    class Vue {
        constructor(options){
            this.$data = options.data;
    
            this.proxyData(this.$data);
    
            new Observe(this.$data);
        }
    
        //代理访问data
        //this.a = this.$data.a;
        proxyData(data){
            if(typeof data === 'object'){
                Object.keys(data).forEach(key=>{
                    //当访问 this 下的 key属性 返回data里面的 key属性  实现代理
                    //设置也是一样
                    Object.defineProperty(this,key,{
                        get(){
                            return data[key]
                        },
                        set(newVal){
                            if(data[key] !== newVal){
                                data[key] = newVal;
                            }
                        }
                    })
                })
            }
        }
    }