Welcome to the FxqApplication wiki!
# fxqLib 模块主要功能：
## customView:
1. AutoAdjustSizeTextView 自动调整字体大小的TextView
2. AutoExpandedListView 自动扩展（解决滑动冲突）的ListView
3. AutoScrollViewPager 自动循环滚动的ViewPager
4. AutoVerticalScrollTextview 自动垂直滚动效果的Textview
5. CustomDividerGridView 自定义网格布局的GridView
6. CustomRangeSeekBar 自定义可拖动的水平SeekBar
7. RoundProgressBar 自定义圆形ProgressBar，可设置分段不同效果（粗细、颜色）
## ANRWatchDog:封装后的ANR捕捉框架。
使用ANR-WatchDog + BroadcastReceiver的混合方式；也可使用ANR-WatchDog + FileObserver的混合方。考虑到目前大部分android手机都是android 5.0以上的系统，由于权限问题，FileObserver方式效果不理想，所以采用前者的混合当时

#fxqJavaApt 自定义注解模块
#fxqRouter　结合fxqJavaApt，自定义页面路由实践
