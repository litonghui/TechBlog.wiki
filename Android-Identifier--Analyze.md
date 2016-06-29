#### &emsp;&emsp; Android 开发过程中，开发者迫于产品的淫威，需要实现一些特殊需要，比如获取Android 设备号进去登录校验等等，但同时设备号对用户而言是不愿意暴露的。对于Android 中唯一区别设备信息的有哪些，怎么获得，特别整理一下。
==================
#### &emsp; 1，IMEI 唯一标识每台Android设备的序号
##### &emsp;&emsp; 获取方式
       <uses-permission Android:name="android.permission.READ_PHONE_STATE" />
       TelephonyManager tm = (TelephonyManager) context.getSystemService(Context.TELEPHONY_SERVICE)
       String imei = tm.getDeviceId()
##### &emsp;&emsp; IMEI 特点
###### &emsp;&emsp; 1，在Android 6.0 对系统权限需要申请，READ_PHONE_STATE 被列为危险权限，如果冒然使用该权限只查询IMEI有点大材小用，用户也不一定授权，所以IMEI会不好获取。
###### &emsp;&emsp; 2，TELEPHONY_SERVICE 对于平板、电视等Android系统设备不一定能获得。
###### &emsp;&emsp; 3，系统bug可能获取不到IMEI信息
#### &emsp; 2，ANDROID_ID
##### &emsp;&emsp; 获取方式
       Settings.System.getString(mContext.getContentResolver(), Settings.System.ANDROID_ID
#### &emsp; 3，MAC
#### &emsp; 4，UUID













####参考文献：
##### &emsp;1，[获取Android设备唯一标识码](http://www.cnblogs.com/lvcha/p/3721091.html)
##### &emsp;2，[Android平台获取手机IMSI等](http://blog.csdn.net/zhanghao_hulk/article/details/8286916)
##### &emsp;3，[安卓应用都要获取IMEI](https://www.zhihu.com/question/24308330)