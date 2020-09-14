## 真实DOM和其解析流程

浏览器渲染引擎工作流程都差不多，大致分为5步，**创建DOM树**——**创建StyleRules**——**创建Render树**——**布局Layout**——**绘制Painting**。


![](https://upload-images.jianshu.io/upload_images/4345378-b7ccad3bc808783f.png?imageMogr2/auto-orient/strip|imageView2/2/w/624/format/webp)

 第一步，用HTML分析器，分析HTML元素，构建一颗DOM树(标记化和树构建)。

 第二步，用CSS分析器，分析CSS文件和元素上的inline样式，生成页面的样式表。

第三步，将DOM树和样式表，关联起来，构建一颗Render树(这一过程又称为Attachment)。每个DOM节点都有attach方法，接受样式信息，返回一个render对象(又名renderer)。这些render对象最终会被构建成一颗Render树。

第四步，有了Render树，浏览器开始布局，为每个Render树上的节点确定一个在显示屏上出现的精确坐标。

第五步，Render树和节点显示坐标都有了，就调用每个节点paint方法，把它们绘制出来。

通过JS来操作DOM是非常消耗性能的，其中主要的会消耗性能的点有：
1. 浏览器的 JavaScript 引擎与 DOM 引擎共享一个主线程。任何 DOM API 调用都要先将 JS 数据结构转为 DOM 数据结构，再挂起 JS 引擎并启动 DOM 引擎，执行过后再把可能的返回值反转数据结构，重启 JS 引擎继续执行。这种上下文切换很耗性能，类似的还有单机进程间调用、远程过程调用等。
2. 页面的回流与重绘

## 虚拟DOM
> 简单的理解，虚拟DOM就是与真实DOM树相对应的js对象。