#### 简单的说，node js 是用JavaScript 语言做服务器开发，相比于流行的服务器语言（PHP、JAVA、C#、Python），node js 选择使用JavaScript语言主要考虑它更加成熟、速度快、性能好、开发人数也很多。
##### node.js 服务器开发原因
 非阻塞模式的IO处理，在高并发情况下可以很好处理资源耗尽问题。
* 事件驱动、异步编程，为网络服务而设计。JavaScript 匿名函数和闭包特性适合异步编程。
* 轻量、简单开发配置。

##### node.js 安装配置
##### node.js 重点概念解析
##### node.js 入门开发
* 文件读取， Node.js 文件系统（fs 模块）模块中的方法均有异步和同步版本，例如读取文件内容的函数有异步的 fs.readFile() 和同步的 fs.readFileSync()。异步的方法函数最后一个参数为回调函数，回调函数的第一个参数包含了错误信息(error)。
        
        //----文件读取封装类----- 新建js 文件命名localfile.js，添加如下代码：

        var rf = require('fs');
        function getfile(_filename,callback){
           rf.readFile('./data/'+_filename,'utf-8',function(err,data){
               if(err){
                   callback(err);//callback 也是JavaScript 语言特别常用的回调方式。
               }else{
                   callback(data);
               }
           })
        }
        module.exports.getfile = getfile;//Node.js 通过module.exports向外部导出getfile 方法，提供外部调用。

        //----文件读取使用类-----在index.js 添加调用：

        var reader = require('../models/localfile');
        var router = express.Router();
        router.use('/config.html?',function(req,res){
           reader.getfile('config.html',function(result){
             res.send(result);
           });
        });
        module.exports = router;
         
        //简单的例子，通过请求 XXXXXX/config.html? 接口返回 本地 config.html 的文件



* 网络请求
* 数据库连接