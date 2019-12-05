### 设置语言切换属性
在设置语言切换属性的时候，在4.2系统之前，只需要设置为  
android:configChanges="locale" 

但是在4.2之后，需要同时设置layoutDirection，即  
android:configChanges="locale|layoutDirection"  
[官方文档](http://developer.android.com/guide/topics/manifest/activity-element.html)