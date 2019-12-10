# 苹果官方文档 - Instruments使用指南 个人总结

instruments

## Leaks学习

Objective_C 有3种内存管理方法, 它们分别是

- MRR (Manual Retain Release, 手动保持释放)- ARC(Automatic Reference Counting, 自动引用数)- GC(Garbage Collection, 垃圾收集)

* 1>MRR ① 也称为 MRC(Manual Reference Counting, 手动引用计数) ② 由程序员自己负责管理对象生命周期,负责对象的创建和销毁.

* 2>ARC ① 采用和 MRR 一样的内存引用计数管理方法。 ② 在编译时会在适合的位置插入对象内存释放, (如 release, autorelease, 和 retain 等), ③ 程序员不用关心对象释放的问题, 苹果推荐在新项目中使用 ARC, 但在 iOS5之前的系统中不能采用 ARC

Allocations一般来做什么
Allocations对app优化非常有用，通常是拿来分析内存增加（不一定是内存泄漏）和app中各部分占用内存问题，当我们得知哪个内存占用比较多，我们直接进行优化即可减少内存占用问题

## time profile
时间分析工具用来检测应用CPU的使用情况，可以看到应用程序中各个方法正在消耗CPU时间，使用大量CPU不一定是个问题。客户端中动画就对CPU依赖就非常高，动画本身也是非常苛刻且耗费资源较多的任务。

Time Profiler帮助我们分析代码的执行时间，找出导致程序变慢的原因，告诉我们“时间都去哪儿了？”。

Time Profiler分析原理：它按照固定的时间间隔来跟踪每一个线程的堆栈信息，通过统计比较时间间隔之间的堆栈状态，来推算某个方法执行了多久，并获得一个近似值。其实从根本上来说与我们的原始分析方法异曲同工，只不过其将各个方法消耗的时间统计起来。
原始的性能分析方法

## Core Animation学习

注意点:

（1）使用真机调试。

（2）最好使用release包测试（release是发布版本，苹果会在release包中做很多优化工作，因此用release包测试出来的性能才是最真实的）。

Color Blended Layers (图层混合)

如果出现图层混合了，打开Color Blended Layers选项，那块区域会显示红色，所以我们调试的目的就是将红色区域消减的越少越好。那么如何减少红色区域的出现呢？只要设置控件不透明即可。UI label默认是透明的 

注意点：UIImageView控件比较特殊，不仅需要自身这个容器是不透明的，并且imageView包含的内容图片也必须是不透明的，如果你自己的图片出现了图层混合红色，先检查是不是自己的代码有问题，如果确认代码没问题，就是图片自身的问题，可以联系你们的UI眉眉～

Color Hits Green and Misses Red（光栅化

这个选项主要是检测我们是是否正确使用layer的shouldRasterize属性，shouldRasterize = YES开启光栅化。什么是光栅化？光栅化是将一个layer预先渲染成位图(bitmap)，再加入到缓存中，成功被缓存的layer会标注为绿色,没有成功缓存的会标注为红色，正确使用光栅化可以得到一定程度的性能提升。

适用情况：一般在图像内容不变的情况下才使用光栅化，例如设置阴影耗费资源比较多的静态内容，如果使用光栅化对性能的提升有一定帮助。

非适用情况：如果内容会经常变动,这个时候不要开启,否则会造成性能的浪费。例如我们在使用tableViewCell中，一般不要用光栅化，因为tableViewCell的绘制非常频繁，内容在不断的变化，如果使用了光栅化，会造成大量的离屏渲染降低性能。

如果你在一个界面中使用了光栅化，刚进去这个页面的所有使用了光栅化的控件layer都会是红色，因为还没有缓存成功，如果上下滑动你会发现，layer变成了绿色。但是如果你滑动幅度较大会发现，新出现的控件会是红色然后变成绿色，因为刚开始这些控件的layer还没有缓存。

注意点：

（1）系统给光栅化缓存分配了一个固定的大小，因此不能过度使用，如果超出了缓存也会造成离屏渲染。

（2）缓存的时间为100ms，因此如果在100ms内没有使用缓存的对象，则会从缓存中清除

Color Offscreen-Rendered Yellow（离屏渲染）

离屏渲染Off-Screen Rendering 指的是GPU在当前屏幕缓冲区以外新开辟一个缓冲区进行渲染操作。还有另外一种屏幕渲染方式-当前屏幕渲染On-Screen Rendering ，指的是GPU的渲染操作是在当前用于显示的屏幕缓冲区中进行。 离屏渲染会先在屏幕外创建新缓冲区，离屏渲染结束后，再从离屏切到当前屏幕， 把离屏的渲染结果显示到当前屏幕上，这个上下文切换的过程是非常消耗性能的，实际开发中尽可能避免离屏渲染。

触发离屏渲染Offscreen rendering的行为：

（1）drawRect:方法

（2）layer.shadow

（3）layer.allowsGroupOpacity or layer.allowsEdgeAntialiasing

（4）layer.shouldRasterize

（5）layer.mask

（6）layer.masksToBounds && layer.cornerRadius

这里有需要注意的是第三条layer.shouldRasterize ，其实就是我们本文讲的第三个选项光栅化，光栅化会触发离屏渲染，因此光栅化慎用。
第六条设置圆角会触发离屏渲染，如果在某个页面大量使用了圆角，会非常消耗性能造成FPS急剧下降，设置圆角触发离屏渲染要同时满足下面两个条件
Activity Monitor使用入门

Activity Monitor，官方解释为：（活动监视器）即实时显示CPU、内存和网络的使用情况，记录由虚拟内存大小测量的系统负载。用一句大白话来说，Activity Monitor类似Windows中的任务管理器，可以实时查看进程占用的CPU、内存的使用量。
