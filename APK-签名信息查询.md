##### APK 在市场发布之前需要签名，一般通过签名会生成一个签名文件，查看签名文件信息，需要通过keytool 命令查询：
###### 例如：
        keytool -list -v -keystore D:\AndroidStudio\Demo\tools.keystore -alias demo -storepass demo123 -keypass demo123

