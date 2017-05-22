最近在 Centos 服务器上同时启动 nodejs 的程序和 jenkins，其中nodejs 监听3000端口，jenkins 监听 8080 端口，想通过nginx 反向代理一下，通过二级导航指向不同程序。具体操作方式如下：
## nodejs 安装配置
#### 1.[下载nodejs](https://nodejs.org/zh-cn/download/)安装包，根据不同的系统选择不同的版本，在这里我们选择下载红线所示：![](https://github.com/litonghui/TechBlog/blob/master/nodejs_1%20.png)
#### 2.下载成功之后解压
     xz -d node-v6.10.3-linux-x64.tar.xz --解压为tar类型
     tar -xvf node-v6.10.3-linux-x64.tar  --解压
#### 3.解压成功之后找到bin目录，可以看到node,npm ，可以简单测试：
     [@sjs_232_143 bin]# ./node -v
     v6.10.3
     [@sjs_232_143 bin]# ./npm -v
     3.10.10
#### 4.配置环境变量：vim /etc/profile，添加红线所示内容保存之后 source /etc/profile 环境变量生效
![](https://github.com/litonghui/TechBlog/blob/master/nodejs_3.png)



