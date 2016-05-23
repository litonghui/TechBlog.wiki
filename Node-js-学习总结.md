#### 简单的说，node js 是用JavaScript 语言做服务器开发，相比于流行的服务器语言（PHP、JAVA、C#、Python），node js 选择使用JavaScript语言主要考虑它更加成熟、速度快、性能好、开发人数也很多。
##### node.js 服务器开发原因
 非阻塞模式的IO处理，在高并发情况下可以很好处理资源耗尽问题。
* 事件驱动、异步编程，为网络服务而设计。JavaScript 匿名函数和闭包特性适合异步编程。
* 轻量、简单开发配置。

##### node.js 安装配置
##### node.js 重点概念解析
##### node.js 入门开发
* 文件读取， Node.js 文件系统（fs 模块）模块中的方法均有异步和同步版本，例如读取文件内容的函数有异步的 fs.readFile() 和同步的 fs.readFileSync()。异步的方法函数最后一个参数为回调函数，回调函数的第一个参数包含了错误信息(error)。

        var rf = require('fs');

        function getfile(_filename,callback){
           rf.readFile('./data/'+_filename,'utf-8',function(err,data){
               if(err){
                   callback(err);
               }else{
                   callback(data);
               }
           })
        }
        module.exports.getfile = getfile;
        //Node.js 通过module.exports向外部导出getfile 方法，提供外部调用。
        




* 网络请求
* 数据库连接