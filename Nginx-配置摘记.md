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
