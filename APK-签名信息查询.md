##### APK 在市场发布之前需要签名，一般通过签名会生成一个签名文件，查看签名文件信息，需要通过keytool 命令查询：
###### 例如：
        keytool -list -v -keystore D:\AndroidStudio\Demo\tools.keystore -alias demo -storepass demo123 -keypass demo123

       别名: demo
       创建日期: 2017-8-22
       条目类型: PrivateKeyEntry
       证书链长度: 1
       证书[1]:
       所有者: CN=hui
       发布者: CN=hui
       序列号: 57119
       有效期开始日期: XXXXXXXXXXX, 截止日期: XXXXXXXXXXXXXXX
       证书指纹:
         MD5: XXXXXXXXXXXXXXXXXXXXXXX
         SHA1: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
         SHA256: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
         签名算法名称: SHA1withRSA
         版本: 3

