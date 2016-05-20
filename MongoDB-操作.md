####在操作MongoDB 数据库过程中，把遇到问题整理一下：
+   Mongo运行错误：Failed to connect 127.0.0.1:27017,reason:errno:

###### _在Windows cmd 中直接运行 mongo 报上面错误，通过网上查找发现是未开启数据库服务，运行下面命名，数据库连接正常_

      mongod --dbpath D:\MongoDB\data    