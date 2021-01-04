    (function (window) {
        function Promise(excutor) {
            this.status = "pending";//promise状态
            this.data = "";//接收成功和错误的返回值
            this.callbacks = [];//储存回调函数 一般在先改变状态 再指定then回调的时候用到
            const _this = this;

            //promise成功执行
            function resolve(value) {
                //promise只能改一次状态 一定要是pending的状态下 并且保持最终状态不可修改
                if (_this.status === "pending") {
                    _this.data = value;
                    _this.status = "fulfilled";

                    //异步执行成功回调
                    setTimeout(()=>{
                        _this.callbacks.forEach(cbObj => {
                            cbObj.onResolved();
                        });
                    })
                }
            }

            function reject(reason) {
                //promise只能改一次状态 一定要是pending的状态下  并且保持最终状态不可修改
                if (_this.status === "pending") {
                    _this.data = reason;
                    _this.status = "rejected";

                    //异步执行失败回调
                    setTimeout(()=>{
                        _this.callbacks.forEach(cbObj => {
                            cbObj.onRejected();
                        });
                    })

                }
            }

            //执行器函数 
            //注意这里是同步执行的代码  还未涉及到异步
            excutor(resolve, reject);
        }


        /*
        * 返回一个promise
        * 接收两个回调函数 异步执行
        * onResolved 前一个promise 成功时执行
        * onRejected 前一个promise 失败时执行
        * */
        Promise.prototype.then = function (onResolved, onRejected) {
            const _this = this;
            return new Promise((resolve, reject) => {
                function handler(callback) {
                    try {
                        // 判断前一个promise返回值的类型
                        const result = callback(_this.data);
                        if (result instanceof Promise) {
                            //返回值类型如果是一个promise 则等待promise执行完成后再判断其状态
                            //该promise的执行状态为then的最终返回状态
                            result.then(
                                value => resolve(value),
                                reason => reject(reason),
                            );
                        } else {
                            //返回值类型如果是一个普通值 则直接 resolve成功
                            resolve(result);
                        }
                    } catch (err) {
                        //接收代码执行出现的异常报错  返回reject(err)
                        reject(err);
                    }
                }

                /*
                * then接收一个promise 调用时可能有三种状态 “pending”“fulfilled”“rejected”
                * pending(进行中) 说明当前还接收的promise还未执行完成 此时需将回调函数先收集起来
                *   pending注：要注意的是 记得补全onResolved 和onRejected
                *              onRejected 如果没有的话，默认应 throw reason 以便于后面的错误接收
                *
                * fulfilled(已成功) 异步执行onResolved
                * rejected(已失败) 异步执行onRejected
                * */

                if (this.status === "pending") {
                    //要注意的是 记得补全onResolved 和onRejected
                    onResolved = typeof onResolved === "function" ? onResolved : value => value;

                    //onRejected 如果没有的话，默认应 throw reason 以便于后面的错误接收
                    onRejected = typeof onRejected === "function" ? onRejected : reason => {
                        throw reason;
                    };

                    this.callbacks.push({
                        onResolved() {
                            handler(onResolved);
                        },
                        onRejected() {
                            handler(onRejected);
                        }
                    });
                } else if (this.status === "fulfilled") {
                    //异步
                    setTimeout(()=>{
                        handler(onResolved);
                    })
                } else if (this.status === "rejected") {
                    //异步
                    setTimeout(()=>{
                        handler(onRejected);
                    })
                }
            });
        };

        //返回一个promise
        Promise.prototype.catch = function (onRejected) {
            this.then(null, onRejected);
        };

        //返回一个promise
        //当所有的promise都成功的时候才成功
        Promise.all = function (promises) {
            //这种数组定义方式 可以保持返回值的顺序
            let values = new Array(promises.length);
            let count = 0;
            
            return new Promise((resolve,reject)=>{
                //注意 all也是一个promise 挡状态由pending改为其他值的时候  状态为最终状态
                //其他的promise再返回失败的时候不会再修改 all状态
                promises.forEach((promise, index) => {
                    promise.then(
                        value => {
                            count++;
                            values[index] = value;//这种数组定义方式 可以保持返回值的顺序
                            //当所有都成功的时候  则all返回成功
                            if(count === promises.length){
                                resolve(values)
                            }
                        },
                        reason => {
                            //一个失败  则all返回失败
                            reject(reason)
                        }
                    );
                });
            });
        };

        //返回一个promise
        //只要有一个改变状态  则该状态为any的状态
        Promise.race = function (promises){
            return new Promise((resolve,reject)=>{
                promises.forEach((promise) => {
                    promise.then(
                        value => resolve(value),
                        reason => reject(reason)
                    );
                });
            });
        };

        //返回一个成功的promise
        Promise.resolve = function (value){
            return new Promise((resolve,reject)=>{
                resolve(value)
            });
        };

        //返回一个失败的promise
        Promise.reject = function (reason){
            return new Promise((resolve,reject)=>{
                reject(reason)
            });
        };

        window.Promise = Promise;
    })(window);