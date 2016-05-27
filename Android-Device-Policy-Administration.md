Android Device Policy Administration
==================

#### &emsp;&emsp; 最近看到一篇关于设备管理器 [Android Device Policy Administration Tutorial](https://newcircle.com/s/post/1291/android_device_policy_administration_tutorial) 文章，认真拜读一下，结合最近研究学习《Android Security Internals》 书中的相关设备管理介绍，学习总结如下：
#### Device Administration 设备管理
##### &emsp;&emsp; 在Android 2.2 系统以上引入Device Administration API,应用程序可以执行系统级别功能。如果应用程序被激活为设备管理程序，将拥有设备安全设置，不能被卸载。被授予特殊的权限，例如：锁屏、设置密码、设置存储设备加密、删除所有数据等等。
##### 在Android 4.4 版本支持如下权限：
* ***limit-password***  *设置密码规则，允许长度和字符*
* ***watch-login*** *监视屏幕解锁尝试次数，输入密码次数，次数过多锁定手机或删除所有数据*
* ***reset-password*** *更改屏幕解锁密码*
* ***force-lock*** *锁屏，控制锁屏方式和时间*
* ***wipe-data*** *删除所有数据，恢复出厂设置时候，系统会在不发出警告情况下删除手机上的数据*
* ***expire-password*** *设置锁屏密码的有效期，控制系统强制用户更改锁屏密码频率*
* ***encrypted-storage*** *设置存储设备加密，要求对存储的应用数据进行加密*
* ***disable-camera*** *停用相机，禁止使用所有设备相机*
* ***disable-keyguard-features*** *锁屏时警用某些功能*
* ***set-global-proxy*** *设置设备全局代理，请设置在启动政策的情况下使用设备全局代理。只有第一设备管理员才可设置有效的全局代理*

#### Implementation 
##### &emsp;&emsp; 现在我们知道设备管理器API 中允许用行动操作，来了解内部实现方式，相同于很多公共的Android API，在系统服务中被称为**DevicePolicyManager** ,

