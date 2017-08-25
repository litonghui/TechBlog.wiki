#### Android 开发中会将布局文件，图片文件，动画等资源文件存储在res文件夹下,对于资源的统一管理，常见的获取方式如下：
##### 1，通过R.xxx 方式获得

##### 2，getResources().getIdentifier(String name, String defType, String defPackage) 方式获得
###### 通过资源name 返回资源标示符，defType 为资源类型，如 id、drawable、string 等等，defPackage 资源所在包名，如果是系统资源写android
