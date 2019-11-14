###  获取屏幕分辨率  
adb shell dumpsys window displays 
###  获取连接的设备  
adb devices
###  远程连接  
 1. 首先连接设备
 2. adb tcpip 5555
 3. 等待设备连接
 4. adb connect ip（IP地址）
### 运行以下命令，强制系统进入闲置模式
1. adb shell dumpsys deviceidle enable
2. adb shell dumpsys deviceidle force-idle
### 准备就绪后，运行以下命令，使系统退出闲置模式
1. adb shell dumpsys deviceidle unforce
### 执行以下命令，重新激活设备
1. adb shell dumpsys battery reset