### 常见奔溃：
#### 1，ListView header footer 增加错误，数据为0时，不使用header和footer。
    java.lang.IndexOutOfBoundsException
    Invalid index 0, size is 0
    java.util.ArrayList.throwIndexOutOfBoundsException(ArrayList.java:255)
    java.util.ArrayList.get(ArrayList.java:308)
    android.widget.HeaderViewListAdapter.isEnabled(HeaderViewListAdapter.java:164)
    android.widget.ListView.dispatchDraw(ListView.java:3307)
    android.view.View.draw(View.java:15234)
    android.widget.AbsListView.draw(AbsListView.java:4110)

#### 2，资源未找到
    android.content.res.Resources$NotFoundException: File res/drawable-xhdpi-v4/bg_pressed_blue.9.png from drawable resource ID #0x7f02001a
    at android.content.res.Resources.loadDrawable(Resources.java:1714)
    at android.content.res.Resources.getDrawable(Resources.java:581)
    at android.graphics.drawable.StateListDrawable.inflate(StateListDrawable.java:162)
    at android.graphics.drawable.Drawable.createFromXmlInner(Drawable.java:787)
    at android.graphics.drawable.Drawable.createFromXml(Drawable.java:728)
    at android.content.res.Resources.loadDrawable(Resources.java:1694)
    at android.content.res.Resources.getDrawable(Resources.java:581)
    at android.view.View.setBackgroundResource(View.java:7533)
    at com.androidtool.CleanReportActivity.addMoreNewsBtn(CleanReportActivity.java:274)
###### 这个crash有点不可理解的是.9图出现在drawable-xhdpi-v4 文件夹下，甚是不可思议，[查阅相关资料](http://stackoverflow.com/questions/33000239/why-android-4-2-will-try-to-fetch-resource-from-drawable-xhdpi-v4)，解释drawable-v4 for API 4-14, 低版本手机出现资源被归类到-v4包下；至于归到-v4包下缺没有找到，原因大概是图片太小 1像素，在density特别低的手机上解析宽高 为0了。