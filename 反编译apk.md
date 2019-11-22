### 操作步骤
1. 将apk放入apktool的目录
2. cmd 进入apktool目录
3. apktool  d appname.apk
4. 将 smali-2.3.4.jar 复制到解压出来的apk文件中，通过命令行定位到apk文件的目录，执行命令 java -jar smali-2.2.2.jar a smali 运行后在目录下生成了out.dex文件  
[反编译工具](https://github.com/panshenrong/doc/blob/master/apktool.rar)