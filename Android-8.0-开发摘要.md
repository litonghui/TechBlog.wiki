### Android 8.0 发布有一段时间了，从官方定义的 Android O 新特性概括两点为 [[Fluid Experience]] （流畅性） 和 [[Vitals]] （核心功能），对于它新特性不做过多解释，作为开发同学，我们往往关注是新系统又有什么限制？基于安全上的新方法？哪些方法被抛弃？
#### 一，[[getPackageSizeInfo]] 方法废弃
##### 在PackageManager 中 提供了一个获取安装包资源的方法，
     public void getPackageSizeInfo(String packageName, IPackageStatsObserver observer) 
