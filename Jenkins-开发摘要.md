##### 忘记账户和密码，无法登陆，解决方案：
查找config.xml ，一般jenkins 安装路径为/var/lib/jenkins/config.xml，但是用户可以修改路径，总之找到 jenkins/config.xml ，打开查找节点  < useSecurity>true< /useSecurity> 将true 改为false，保存之后重启jenkins。 重新启动jenkins : service jenkins restart刷新登陆不需要账号直接登陆。
##### 重新设置账号和密码。
##### 1.点击-系统管理-安全管理
![](https://github.com/litonghui/CustomView/blob/master/resource/techblog/jenkins_1.png)
##### 2.启动安全设置
![](https://github.com/litonghui/CustomView/blob/master/resource/techblog/jenkins_2.png)
##### 3.注册账号、设置密码
![](https://github.com/litonghui/CustomView/blob/master/resource/techblog/jenkins_3.png)
##### 4.设置安全矩阵并保存
![](https://github.com/litonghui/CustomView/blob/master/resource/techblog/jenkins_s.png)