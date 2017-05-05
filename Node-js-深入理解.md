## Node js 特性：
### 1. Event-driven Non-blocking I/O
#### 传统的web server多为基于线程模型。你启动Apache或者什么server，它开始等待接受连接。当收到一个连接，server保持连接连通直到页面或者什么事务请求完成。如果他需要花几微妙时间去读取磁盘或者访问数据库，web server就阻塞了IO操作（这也被称之为阻塞式IO).想提高这样的web server的性能就只有启动更多的server实例。
#### 相反的，Node.Js使用事件驱动模型，当web server接收到请求，就把它关闭然后进行处理，然后去服务下一个web请求。当这个请求完成，它被放回处理队列，当到达队列开头，这个结果被返回给用户。这个模型非常高效可扩展性非常强，因为webserver一直接受请求而不等待任何读写操作。（这也被称之为非阻塞式IO或者事件驱动IO）
###### 典型阻塞是I/O操作查询数据库,查询过程需要当前线程或者进程一直等待，直到数据库层完成查询处理。
      result = query('SELECT * FROM students where number = 1');
      do_with(result);
###### 事件驱动设计方式 相当于查询完成之后结果作为另外函数的参数
      query('SELECT * FROM students where number = 1'，function(result){
           do_with(result);
      })