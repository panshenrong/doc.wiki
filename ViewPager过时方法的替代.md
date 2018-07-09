setOnPageChangeListener 过时了怎么办？   
**把 setOnPageChangeListener改为 addOnPageChangeListener即可**

过时方法更改技巧：查看源码，看源码的提示信息

例如
<pre><code>
    /**
     * Set a listener that will be invoked whenever the page changes or is incrementally  
     * scrolled. See {@link OnPageChangeListener}.  
     *  
     * @param listener Listener to set   
     *   
     * @deprecated Use {@link #addOnPageChangeListener(OnPageChangeListener)}
     * and {@link #removeOnPageChangeListener(OnPageChangeListener)} instead.
     */
    @Deprecated
    public void setOnPageChangeListener(OnPageChangeListener listener) {
        mOnPageChangeListener = listener;
    }
</code></pre>
   

 <pre><code>mViewPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int position, float positionOffset
                    , int positionOffsetPixels) {

            }

            @Override
            public void onPageSelected(int position) {
                //选中页面后的回调
               
            }

            @Override
            public void onPageScrollStateChanged(int state) {

            }
        });</code></pre>