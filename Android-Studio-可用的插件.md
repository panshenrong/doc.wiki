对于一个Android开发，面对以下问题会非常痛苦。  
重复的findById。   
将复杂的Json字符串，解析成javaBean。  
调试接口的时候打断点十分麻烦。   
以上这些问题是每个Android开发都会遇到的“难处”，因为这些代码没有任何的“难度”，是重复的工作，而且比较容易出错。我写这篇博客的意图就是分享我自己开发中使用的工具和插件，解决以上“痛点”。     
 ## 1、常用插件      
 ### 1.1 Android ButterKnife Zelezny   
光标放在在引入布局文件的地方Alt+insert，选择Generate ButterKnife InJections    
 ### 1.2 GsonFormat
GsonFormat是将json字符直接转化成javaBean的一个插件。如果根据Json字符去手动添加成员变量，将会是一个重复并且容易出错的一个工作。当遇到非常复杂的Json字符时，可以说是一个比较痛苦的过程，那么使用GsonFormat将是一个非常不错的选择。
新建一个javaBean，Alt+insert，选择GsonFormat    
 ### 1.3 Android Parcelable code generator    
在Android中，序列化的方式有两种，Parccelable和Serializable。  
具体两种情况：https://www.jianshu.com/p/1e07d93954d0  
在Android中更推荐Parccelable。但是Parccelable实现起来麻烦。如果有了Android Parcelable code generator这个插件，繁琐的Parcelable实现也会变得简单。   
在需要序列化的JavaBean中，Alt+insert，然后一直点Ok就行了   
从此使用Parccelable序列化不再复杂。   
## 2 常用软件
### 2.1、Fiddler
这个是一款免费的Windows平台下的抓包工具。抓包工具就是将请求服务器的时候将数据包截取下来。   
在fiddler中可以非常直观的把请求的参数和返回的数据展示出来，简直就是接口调试神器！（不过有些加密过的请求无法被抓取）  
Fiddler下载地址：https://www.telerik.com/fiddler   
Fiddler手机抓包：http://blog.csdn.net/shimengran107/article/details/78644862   
还有一个抓包软件叫Charles，也非常受到开发者的欢迎。这个是付费版，免费版可以使用，只是每隔30分钟会重启一次。  
Charles下载地址：https://www.charlesproxy.com/    
 ### 2.2、Postman  
这是Google开发的模拟请求工具，在调试接口的时候非常方便，这软件个和抓包工具调试接口不同，它无需手机客户端发出请求。在调试接口时将所有的参数传入，并可模拟各种类型的请求，包括常用的Post和Get。     
Postman也可以作为Chrome插件使用。而且远远不止接口调试这些功能！   
Postman下载地址：https://www.getpostman.com/  