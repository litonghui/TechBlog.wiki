####WebView 作为H5加载的组件对每一位移动开发者都不是很默认，项目中或多或少的也用到了，但是真实了解有多少哪？下面从WebView 优点、H5 加载过程、Js 与 Java 相互通信、WebViewClient 和 WebChromeClient 以及常用的重要方法、开发中需要注意的问题这几个方面聊聊WebView 。
#### 一，WebView 特点
##### 移动端开发软件发布方式是以打包为主，包括Android 的APK、iOS 的IPA、WindowsPhone 的XAP等，这要发布形式相比于网页开发，新功能更新和软件修复及时性较差，虽然针对移动端软件修复不同系统都有各自的修复,比如基于Android 的Dexposed、ClassLoader，插件化都不是很成熟和方便，WebView 相比较可以更好的做到新功能发布和软件修复，当然更加推荐使用Hybrid 和  React Native 。
#### 二，H5 加载


     -------AndroidManifest-------

     <uses-permission android:name="android.permission.INTERNET" />

     -------Layout.xml-----------

     <WebView
        android:id="@+id/webview"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:layout_above="@id/back_button" >
     </WebView>

     -------XXXXActivity.java-----------

      mWebView = (WebView) findViewById(R.id.webview);
      if (!TextUtils.isEmpty(url)) {
           mWebView.loadUrl(url);
      }

#### 三，JavaScript 与 Java 
###### JavaScript 调用 Java 代码：

     -------JavaScript.js-----------

       <script type="text/javascript">
          function setPageTitle(title){
                window.webpage.onSetTitle(title);
             }
        </script>

     -------XXXXActivity.java-----------

        WebSettings webSettings = mWebView.getSettings();
        webSettings.setJavaScriptEnabled(true);
        JsInterface jsInterface = new JsInterface();
        mWebView.addJavascriptInterface(jsInterface, "webpage");


        public class JsInterface implements NonProguard{
         @JavascriptInterface
            public void onSetTitle(String title) {}
        }

        JsInterface 继承接口NonProguard ,在代码混淆时候，记得-keep class com.android.interfaces.NonProguard，否则JsInterface 类被混淆之后JavaScript 找不到该类，里面方法也就查找失败

###### Java 调用 JavaScript 代码：

#### 四，重要方法


* [WebViewClient](https://developer.android.com/reference/android/webkit/WebViewClient.html)
* [WebChromeClient](https://developer.android.com/reference/android/webkit/WebViewClient.html) 

#### 五，开发注意问题

* 内存泄露，造成ANR
* Js 漏洞，信息泄露


### 未完待会...