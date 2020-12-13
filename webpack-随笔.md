### webpack-cli 主要作用
* 提供yargs命令集
* 组装合并 获取配置文件（webpack-config.js）的参数和命令行进行合并转换，最终生成的options和outputOptions
* 引入webpack模块 是否包含 --wacth 有就以监听形式运行webpack 没有就直接运行webpack (创建compiler对象)

### webpack和两个核心对象（compiler和compilation）都是继承于 Tapable ;

* Tapable是发布订阅的库，控制webpack的插件系统；
* Tapable提供了很多的hook 为插件提供挂载的钩子；