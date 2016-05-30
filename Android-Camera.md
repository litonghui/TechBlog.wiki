#### &emsp;&emsp; 在社交软件中，文字传送已近不能满足用户需求，以图片、语音、视频为主的流媒体传送开始主导社交，以Android 图片上传为例，实现从相册选照片和拍照传照片的dome。
===================

#####  权限申请，在AndroidManifest 申请权限，涉及获取照相机权限，用于文件(图片)保存数据读写权限。
    <!-- 照相机权限 -->
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- 用于读取手机当前的状态-->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <!-- 写入扩展存储，向扩展卡写入数据，用于写入离线定位数据-->
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS" />
    <!-- 往SDCard写入数据权限 -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />