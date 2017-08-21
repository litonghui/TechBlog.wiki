### 图片的底层或者四周设置蒙层效果，通常使用的是Shape方法，`Xml布局文件` 和 ` Shader 子类`BitmapShader,LinearGradient,RadialGradient,SweepGradient,ComposeShader组合渲染直接代码实现。
## Xml布局文件
##### FragmentLayout 中设置ImageView 和 普通View, 对普通View 设置一个蒙层背景由底部深色，渐变到透明覆盖在ImageView ,实现蒙层效果。代码如下：
    <?xml version="1.0" encoding="utf-8"?>
     <FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
       android:layout_width="match_parent" android:layout_height="150dp">
      <ImageView
        android:id="@+id/img_banner"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="fitCenter"
        android:background="@mipmap/icon_temp"/>
      <View
        android:id="@+id/overlay"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@drawable/trending_gradient_shape"/>
     </FrameLayout>
##### 对于drawable 中的 shape 设置渐变蒙层效果：
    <?xml version="1.0" encoding="UTF-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android"
           android:shape="rectangle" >
     <gradient android:angle="90"
        android:endColor="#00ffffff"
        android:startColor="#670032"
        android:centerColor="00ffffff"
        android:type="linear"/>
    </shape>
##### 其中
## Shader 子类
