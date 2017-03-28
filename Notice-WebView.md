#### 最近在WebView 开发中遇到一些小细节问题，记录一下，方便以后避免类似问题：
##### 1. 通过WebChromeClient 的onProgressChanged()设置progress，当newProgress==100或者onPageFinished()以后调用隐藏loading。但是遇到了一个问题，webview已经成功加载并且渲染成功，但是此时newProgress并不为100，也未成功回调onPageFinished()在过几秒之后才调用。这样造成的现象很显而易见webview加载出来的网页上有一个loading动画图。尴尬！！！
    public void onProgressChanged(WebView view, int newProgress) {} //显示更新加载进度
    public void onPageFinished(WebView view, String url)// 页面加载完成
##### 解决方案：LoadingView layout match_parent全部盖住这个页面 ，等onPageFinished()回调时候再invisible,不至于网页上出现loading动画图
     <FrameLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:background="#ffffff">
    <com.androidtool.home.branch.webview.HWebView
                android:id="@+id/webview"
                android:layout_width="match_parent"
                android:layout_height="match_parent"/>
    <com.androidtool.view.LoadingView
                android:id="@+id/loadingView"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:gravity="center"
                android:visibility="invisible"/>
    </FrameLayout>