# How to use:
Simplified-Chinese Only...
目前只支持中文说明。。。
[http://gad.qq.com/article/detail/7173953](http://gad.qq.com/article/detail/7173953)

本工具目前只支持是用来**内存分布整理**，并不能用来内存详细分析，如果有内存分析需求，必须使用自带的Unity Profiler的Memory部分，或移步**MemoryProfiler**:
[https://bitbucket.org/Unity-Technologies/memoryprofiler](https://bitbucket.org/Unity-Technologies/memoryprofiler)


***

# 2016.11.16 更新：
现在支持导出到txt格式：
点击Go-Profiler工具栏的Save Snapshot as .txt,可以保存为txt格式。反之也可以通过.txt文件加载。
需要注意的是工具栏的两个参数
* saveDetails表示是否保存内存元素的个体信息。
例如 Assets/Texture2D/UIAtlasxx.png，如果不保存内存元素个体信息，就只保存到Assets/Texture2D到这一层。
* minSize表示将要保存的内存元素的最小值的阈值，小于minSize的内存元素将不会被保存。

打开百度脑图，即可将.txt文件导入到脑图
[http://naotu.baidu.com ](http://naotu.baidu.com )

注意：导出到百度脑图的txt文件最好不要勾选saveDetails，因为没有意义。同样地也可以限制minSize的大小，来达到忽略冗杂的低容量内存的目的，让脑图看起来更轻便。

Contact Me:
QQ:529419853
Email:[mailto://529419853@qq.com](Or send a email to me)