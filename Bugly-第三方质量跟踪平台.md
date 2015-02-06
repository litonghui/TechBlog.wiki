# [Bugly ](http://bugly.qq.com/)
####在移动开发中，由于各种原因，经常会出现ANR,为了让开发者迅速获取奔溃信息，腾讯开发第三方[SDK(Bugly)](http://bugly.qq.com/whitebook)（[Bugly iOS](http://bugly.qq.com/iossdk)，[Bugly Android ](http://bugly.qq.com/androidsdk)），迅速跟踪查找奔溃信息。
### 对于Bugly Android 可发可以参考[Bugly Android 使用文档](http://bugly.qq.com/androidsdk)，总结一下自己在实现第三方SDK中遇到的问题
####1，在添加权限和添加sdk之后可以实现追踪简单的奔溃日志，其中appId 是会根据不同的项目生产不同的id，开发者需要正确提供id，否则无法获得奔溃信息。
####2，如果要更加详细统计奔溃奔溃，渠道号，需要添加如下代码：

	private void crashReport(){
		Context appContext = this.getApplicationContext();
		String appId = "xxxxxxxx";
		boolean isDebug = true;// true 代表调试阶段
		UserStrategy strategy = new UserStrategy(getApplicationContext()); //App的策略Bean
		strategy.setAppChannel( "myChannel");     //设置渠道
		strategy.setAppVersion(getVersionName());      //App的版本
		strategy.setAppReportDelay(5000);  //设置SDK处理延时，毫秒
		CrashReport.initCrashReport(appContext, appId, isDebug,strategy);
		
	}
#####     _其中获取版本号，可通过如下方法：_

	/**
	 * 获取版本号
	 * @return
	 */
	public static String getVersionName(Context context){
		// 显示当下的版本信息
		String versionName=null;
        try {
            PackageManager pm = context.getPackageManager();
            String pkgName = context.getPackageName();
            versionName=String.valueOf(pm.getPackageInfo(
                    pkgName, PackageManager.GET_UNINSTALLED_PACKAGES).versionName);
        } catch (NameNotFoundException e) {
            e.printStackTrace();
           
        }
        return versionName;
	}

#####     _其中获取渠道号，可通过如下方法：_

       待定。。。
    