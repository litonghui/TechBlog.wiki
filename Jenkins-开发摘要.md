##### 忘记账户和密码，无法登陆，解决方案：
查找config.xml ，一般jenkins 安装路径为/var/lib/jenkins/config.xml，但是用户可以修改路径，总之找到 jenkins/config.xml ，打开查找节点  < useSecurity>true< /useSecurity> 将true 改为false，保存之后重启jenkins。 重新启动jenkins : service jenkins restart刷新登陆不需要账号直接登陆。
##### 重新设置账号和密码。