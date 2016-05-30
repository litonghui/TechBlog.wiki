#### &emsp;&emsp; 在社交软件中，文字传送已近不能满足用户需求，以图片、语音、视频为主的流媒体传送开始主导社交，以Android 图片上传为例，实现从相册选照片和拍照传照片的dome。
===================

#####  申请权限，在AndroidManifest 申明权限，包括获取照相机权限，文件(图片)存储读写权限。
    <!-- 照相机权限 -->
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- 用于读取手机当前的状态-->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <!-- 写入扩展存储，向扩展卡写入数据，用于写入离线定位数据-->
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS" />
    <!-- 往SDCard写入数据权限 -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
##### AlertDialog 弹窗选择：照相和相册
        final AlertDialog dlg = new AlertDialog.Builder(this).create();
        dlg.show();

        Window window = dlg.getWindow();
        // 设置窗口的内容页面,shrew_exit_dialog.xml文件中定义view内容
        window.setContentView(R.layout.alertdialog);

        TextView tv_paizhao = (TextView) window.findViewById(R.id.tv_content1);
        tv_paizhao.setText("拍照");

        TextView tv_xiangce = (TextView) window.findViewById(R.id.tv_content2);
        tv_xiangce.setText("相册");