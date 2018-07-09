###  获取屏幕分辨率  
adb shell dumpsys window displays 
###  获取连接的设备  
adb devices
###  远程连接  
 1. 首先连接设备
 2. adb tcpip 5555
 3. 等待设备连接
 4. adb connect ip（IP地址）
 