#### Android客户端在开发WebView加载H5网页时候，经常碰到JavaScript与Java Native原生方法相互调用，如果不会使用调试，就会很不方便，在Google 的Chrome 浏览器中支持手机网页代码调试，不过Build.VERSION.SDK_INT >= 19。具体步骤如下：
1. 在onCreate 方法中打开调试功能：

       if (Build.VERSION.SDK_INT >= 19){
            WebView.setWebContentsDebuggingEnabled(true);
        }
2. 运行程序，通过USB连接电脑，在Chrome 中输入：chrome://inspect![](https://github.com/litonghui/CustomView/blob/master/resource/techblog/devices.png)
3. 点击inspect 进入调试。