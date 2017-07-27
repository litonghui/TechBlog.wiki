### 在使用nginx 时候出现问题，记录一下。

#### 1.在/etc/init.d/ 文件下找不到 nging  bash 脚本，具体体现执行结果如下                                                                                                      

    [@sjs_232_143 init.d]#  service nginx start
    Redirecting to /bin/systemctl start  nginx.service

#### 解决办法，[重定向启动](https://www.centos.org/forums/viewtopic.php?t=58317)nginx：
    [@sjs_232_143 init.d]# systemctl -l enable nginx
    ln -s '/usr/lib/systemd/system/nginx.service' '/etc/systemd/system/multi-user.target.wants/nginx.service'
    [@sjs_232_143 init.d]# systemctl -l start nginx
    [@sjs_232_143 init.d]#  service nginx start
    Redirecting to /bin/systemctl start  nginx.service
    [@sjs_232_143 init.d]#
#### 2. 查看nginx 安装路径：
    [@sjs_232_143 ~]# ps -ef|grep nginx
    root      2530     1  0 May19 ?        00:00:00 nginx: master process /usr/sbin   nginx -c /etc/nginx/nginx.conf
    root     15437 12435  0 15:29 pts/1    00:00:00 grep --color=auto nginx
    nginx    16551  2530  0 May19 ?        00:00:07 nginx: worker process
#### 其中master process 中的/etc/nginx 为nginx 的安装路径。    

