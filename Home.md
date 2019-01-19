Router（降级 解析 复制参数）
 hybird （原声和H5交互）
 RX（响应式）
 组件化（模块拆分 保证输入输出。单侧）
网络
强制升级
模型转换 （隔离。有待商榷）
多了莫名其妙的url，app的某些请求被重定向了，原因可能是DNS被劫持了，我们正在接入HTTPDNS来解决这个问题。
bugliy作用
* 异常 App在运行过程中发生的崩溃、卡顿、ANR、错误，统称为异常。 
* 崩溃 用户在使用App过程中发生一次闪退，计为一次崩溃。 
* 卡顿 用户在使用App过程中发生卡顿现象，计为一次卡顿，卡顿时间默认是5s，也支持自定义时间。 
* ANR 用户在使用App过程中出现弹框，提示应用无响应，计为一次ANR，ANR仅用于Android平台应用。 
* 错误 主动上报的Exception、Error，或脚本(如C#、Lua、JS等)错误，统称为错误。 
Model隔离 方法1两个model 2框架自带的转换功能 这样后台更改字段影响也不是很大
手指触摸屏幕：首先IOKit接受事件 通过mach port传递到app 激活runloop 出发souce1事件（souce1是苹果注册触发系统事件的）souce1内部调用了souce0 souce0内部将IOHIDEvent事件转化为UIevent 传递给uiwindow hittest 逆向递归便利 找到了就执行 找不到响应者链条传递一知道UIAppliacation 被忽略 runloop进入休眠

mach port 进程端口，各进程之间通过它进行通信。
SpringBoad.app 是一个系统进程，可以理解为桌面系统，可以统一管理和分发系统接收到的触摸事件
手势识别器比UIResponder具有更高的事件响应优先级


==操作符只是比较了两个指针所指对象的地址是否相同，而不是指针所指的对象的值
所以最后一个为0


************************** https://gmtc.geekbang.org *******************

刷题 leetcode
苹果是如何让iOS12加速的
（1）改进预加载功能)
CPU响应机制升级
怠速模式-加快频率(智能化加快，智能化降到合适的怠速水平）
Auto-layout（自动布局）功能升级
自动备份存储技术


重复资源（主要指图片）不是指命名重复而是内容相同。
fdupes 是Linux下的一个工具，可以在指定的目录及子目录中查找重复的文件。fdupes通过对比文件的MD5签名，以及逐字节比较文件来识别重复内容
C++有命名空间 pod里的不同工程 存在相同的方法。可以编译通过 但是运行gg
.GCDTimer与NStimer对比
①NSTimer 需要一个运行的Runloop 来处理其定时任务, MainThread是一直启动并运行的,所以在自定的线程如果使用NSTIme必须手动开启并运行子线程的Runloop
②NSTimer 必须调用 invalidate 来停止其定时任务,并且NSTimer 对其Target是强引用,要注意Target 与 - NSTimer间造成的循环引用造成的内存泄漏(可以封装成一个类方法来解决此问题)
③NSTimer 的创建和 invalidate必须放在相同的线程中进行
④GCDTimer 是基于GCD实现的,使用的时候只要我们把任务提交给相应队列就好
⑤GCDTimer 在使用时要注意 dispatch_resume（obj） dispatch_suspend(obj) -dispatch_source_cancel(obj）API 的使用
⑥GCDTimer 在对文件资源定期进行读写操作时很方便,其他与NSTimer使用场景差不多
在 图形渲染原理 中提到纹理本质上就是一张图片，因此 CALayer 也包含一个 contents 属性指向一块缓存区，称为 backing store，可以存放位图（Bitmap）
今年上半年时候看到微信开发团队的这么一篇文章MMKV--基于 mmap 的 iOS 高性能通用 key-value 组件，文中提到了用mmap实现一个高性能KV组件
是这两段代码却在特定的场景下发生crash，发生异常的原因在于子类在没有重写方法的情况下，子类先于父类进行了swizzle的操作。iOS使用中方法名称SEL和方法实现IMP是分开存放的，使用结构体Method将两者关联到一起
交换方法会将两个method中的imp进行交换。而在理想情况下，父类先于子类完成了swizzle，原有方法保存了swizzle之后的imp，这时候子类再进行swizzle就能正确调用。下图标识了SEL和IMP的关联，箭头表示IMP的调用次序
Swift 里的 defer 大家应该都很熟悉了，defer 所声明的 block 会在当前代码执行退出后被调用。正因为它提供了一种延时调用的方式，所以一般会被用来做资源释放或者销毁，这在某个函数有多个返回出口的时候特别有用。比如下面的通过 FileHandle 打开文件进行操作的方法：

JORDAN SMITH大神给出了一种很巧解决方案.UIApplication有一个next属性,它会在applicationDidFinishLaunching之前被调用,这个时候通过runtime获取到所有类的列表,然后向所有遵循SelfAware协议的类发送消息
通过Protocol或者URL获取对应的Module：
- (id)interfaceForProtocol:(Protocol *)protocol {
    Class class = [self classForProtocol:protocol];
    return [[class alloc]init];
}

- (id)interfaceForURL:(NSURL *)url {
    id result = [self interfaceForProtocol:objc_getProtocol(url.scheme.UTF8String)];
    NSURLComponents *cp = [NSURLComponents componentsWithURL:url resolvingAgainstBaseURL:NO];
    [cp.queryItems enumerateObjectsUsingBlock:^(NSURLQueryItem * _Nonnull obj, NSUInteger idx, BOOL * _Nonnull stop) {
        [result setValue:obj.value forKey:obj.name];//KVC设置
    }];
    return result;
}

OS开发中较常见的两类锁:
1. 互斥锁: 同一时刻只能有一个线程获得互斥锁,其余线程处于挂起状态.
2. 自旋锁: 当某个线程获得自旋锁后,别的线程会一直做循环,尝试加锁,当超过了限定的次数仍然没有成功获得锁时,线程也会被挂起.
自旋锁较适用于锁的持有者保存时间较短的情况下,实际使用中互斥锁会用的多一些.
四种锁分别是:
NSLock、NSConditionLock、NSRecursiveLock、NSCondition
因此，在将磁盘中的图片渲染到屏幕之前，必须先要得到图片的原始像素数据，才能执行后续的绘制操作，这就是为什么需要对图片解压缩的原因。
事实上，解压缩后的图片大小与原始文件大小之间没有任何关系，而只与图片的像素有关
* 使用 CGBitmapContextCreate 函数创建一个位图上下文；
* 使用 CGContextDrawImage 函数将原始位图绘制到上下文中；
* 使用 CGBitmapContextCreateImage 函数创建一张新的解压缩后的位图
也就是说，一个UIControl子类(UIButton/UISwitch)方法，其响应事件的方式不同于普通的UIView，它们的事件处理由UIApplication单例直接控制！尽管文档中提到其事件处理部分仍可能使用UIResponder响应链逻辑，但其事件分发与普通的UIView完全不同



、手势响应是大哥，点击事件响应链是小弟。单击手势优先于UIView的事件响应。大部分冲突，都是因为优先级没有搞清楚。
就是按钮的点击 和添加一个手势。会走手势。不走按钮本身的点击

Fishhook是facebook出品的，可以用来Hook C函数的一个开源库。它的主要接口就一个： （hook 胡可）
这是常见的 UIView 和 CALayer 的关系：View 持有 Layer 用于显示，View 中大部分显示属性实际是从 Layer 映射而来；Layer 的 delegate 在这里是 View，当其属性改变、动画产生时，View 能够得到通知。UIView 和 CALayer 不是线程安全的，并且只能在主线程创建、访问和销毁

FBRetainCycleDetector 在对象中查找强引用取决于类的 Ivar Layout，它为我们提供了与属性引用强弱有关的信息，帮助筛选强引用
FBRetainCycleDetector 在对关联对象进行追踪时，修改了底层处理关联对象的两个 C 函数，objc_setAssociatedObject 和 objc_removeAssociatedObjects，在这里不会分析它是如何修改底层 C 语言函数实现的，如果想要了解相关的内容，可以阅读下面的文章
关于如何动态修改 C 语言函数实现可以看动态修改 C 语言函数的实现这篇文章，使用的第三方框架是 fishhook。

1. 在对象类的 dispatch table 中尝试找到该消息。如果找到了，跳到相应的函数IMP去执行实现代码；
2. 如果没有找到，Runtime 会发送 +resolveInstanceMethod: 或者 +resolveClassMethod: 尝试去 resolve 这个消息；
3. 如果 resolve 方法返回 NO，Runtime 就发送 -forwardingTargetForSelector: 允许你把这个消息转发给另一个对象；
4. 如果没有新的目标对象返回， Runtime 就会发送 -methodSignatureForSelector: 和 -forwardInvocation: 消息。你可以发送 -invokeWithTarget: 消息来手动转发消息或者发送 -doesNotRecognizeSelector: 抛出异常。


