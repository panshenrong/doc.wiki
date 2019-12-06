当我们使用ConstraintLayout布局时，会发现无法使用match_parent，如果使用，设置后的控件会铺满整个屏幕。

**解决方案**：

如果想实现宽度match_parent，就设置宽度为0dp，再设置左约束和右约束；  
如果想实现高度match_parent，就设置高度为0dp，再设置上约束和下约束。
