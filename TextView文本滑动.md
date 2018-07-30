## 纵向滑动
**1. TextView中有个scrollbars属性，设置滑动方式vertical**    
**2. 支持对TextView的内容滑动，因此需要我们为Text设置setMovementMethod()方法于是再设置一下该方法
tv.setMovementMethod(ScrollingMovementMethod.getInstance());** 
<pre><code>&lt;TextView
        android:id="@+id/text_T"
        android:layout_width="match_parent"
        android:layout_height="150dp"
        android:layout_marginBottom="5dp"
        android:layout_marginLeft="15dp"
        android:scrollbars="horizontal"
        android:layout_marginTop="15dp"
	android:textColor="@color/app_red_color"
	android:text="垂直滑动垂直滑动垂直滑动垂直滑动垂直滑动"
	android:textSize="15sp" />
</code></pre>
<pre><code>tx.setMovementMethod(ScrollingMovementMethod.getInstance());</code></pre> 
## 横向滑动
因为TextView自带了换行属性，就算设置成horizontal，还是达不到预期效果，水平滑动并不能进行，滑动还是纵向的，既然这样不行那就换个控件，于是就想到的TextView的子类EditText，因为EditText在输入东西的时候设置不能换行的时候光标是不是一直后移动的？只要我设置不让编辑是不是就可以实现水平滑动呢？想都没想就直接去做了，直接设置editable=“false”（android2.2后是depreceated的），直接跑起来，但是效果不尽人意，因为这样设置和TextView没有任何区别还是一样不能滑动，既然editabl是被废弃的，那就用enable没有被废弃的，结果还是一样，但是如果通过focusable="false"同样不可编辑同时可以滑动，那这两者有什么区别吗？   
 **focusable 不可获得焦点。不可编辑；没有软键盘弹出；响应click事件。**  
 **editable  android2.2后是depreceated的**  
 **enable  不可编辑；没有软键盘弹出；不响应click事件**  
 扯远了，继续来看看横向滑动，将EditText的focusable属性设置为false可以达到想要的效果，但是还要注意一下，**隐藏光标：布局文件中设置cursorVisible="false"或者在activity中将et.setCursorVisible(false);**  
<pre><code>&lt;EditText
            android:id="@+id/redmin_text"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/dp15"
            android:background="@android:color/transparent"
            android:cursorVisible="false"
            android:focusable="false"
            android:singleLine="true"
            android:text="横向滑动。横向滑动。横向滑动。横向滑动"
            android:textColor="@color/app_red_color"
            android:textSize="14sp" />
</code></pre>