# ios 一些知识面的总结
## iOS 设备会始终使用双缓存，并开启垂直同步
卡顿产生的原因和解决方案

在 VSync 信号到来后，系统图形服务会通过 CADisplayLink 等机制通知 App，App 主线程开始在 CPU 中计算显示内容，比如视图的创建、布局计算、图片解码、文本绘制等。随后 CPU 会将计算好的内容提交到 GPU 去，由 GPU 进行变换、合成、渲染。随后 GPU 会把渲染结果提交到帧缓冲区去，等待下一次 VSync 信号到来时显示到屏幕上。由于垂直同步的机制，如果在一个 VSync 时间内，CPU 或者 GPU 没有完成内容提交，则那一帧就会被丢弃，等待下一次机会再显示，而这时显示屏会保留之前的内容不变。这就是界面卡顿的原因。
从上面的图中可以看到，CPU 和 GPU 不论哪个阻碍了显示流程，都会造成掉帧现象。所以开发时，也需要分别对 CPU 和 GPU 压力进行评估和优化
CPU 资源消耗原因和解决方案
对象创建
对象调整
对象销毁
布局计算
Autolayout
文本渲染
图片的解码
图像的绘制
 GPU 资源消耗原因和解决方案
纹理的渲染
视图的混合 (Composing)
图形的生成。

## RunLoop相关
一个 RunLoop 包含若干个 Mode，每个 Mode 又包含若干个 Source/Timer/Observer。每次调用 RunLoop 的主函数时，只能指定其中一个 Mode，这个Mode被称作 CurrentMode。如果需要切换 Mode，只能退出 Loop，再重新指定一个 Mode 进入。这样做主要是为了分隔开不同组的 Source/Timer/Observer，让其互不影响。
CFRunLoopSourceRef 是事件产生的地方。Source有两个版本：Source0 和 Source1。
· Source0 只包含了一个回调（函数指针），它并不能主动触发事件。使用时，你需要先调用 CFRunLoopSourceSignal(source)，将这个 Source 标记为待处理，然后手动调用 CFRunLoopWakeUp(runloop) 来唤醒 RunLoop，让其处理这个事件。
· Source1 包含了一个 mach_port 和一个回调（函数指针），被用于通过内核和其他线程相互发送消息。这种 Source 能主动唤醒 RunLoop 的线程，其原理在下面会讲到。
CFRunLoopTimerRef 是基于时间的触发器，它和 NSTimer 是toll-free bridged 的，可以混用。其包含一个时间长度和一个回调（函数指针）。当其加入到 RunLoop 时，RunLoop会注册对应的时间点，当时间点到时，RunLoop会被唤醒以执行那个回调。
CFRunLoopObserverRef 是观察者，每个 Observer 都包含了一个回调（函数指针），当 RunLoop 的状态发生变化时，观察者就能通过回调接受到这个变化。可以观测的时间点有以下几个：
typedef CF_OPTIONS(CFOptionFlags, CFRunLoopActivity) {
    kCFRunLoopEntry         = (1UL << 0), // 即将进入Loop
    kCFRunLoopBeforeTimers  = (1UL << 1), // 即将处理 Timer
    kCFRunLoopBeforeSources = (1UL << 2), // 即将处理 Source
    kCFRunLoopBeforeWaiting = (1UL << 5), // 即将进入休眠
    kCFRunLoopAfterWaiting  = (1UL << 6), // 刚从休眠中唤醒
    kCFRunLoopExit          = (1UL << 7), // 即将退出Loop
};
1
2
3
4
5
6
7
8	typedef CF_OPTIONS(CFOptionFlags, CFRunLoopActivity) {
    kCFRunLoopEntry         = (1UL << 0), // 即将进入Loop
    kCFRunLoopBeforeTimers  = (1UL << 1), // 即将处理 Timer
    kCFRunLoopBeforeSources = (1UL << 2), // 即将处理 Source
    kCFRunLoopBeforeWaiting = (1UL << 5), // 即将进入休眠
    kCFRunLoopAfterWaiting  = (1UL << 6), // 刚从休眠中唤醒
    kCFRunLoopExit          = (1UL << 7), // 即将退出Loop
};
上面的 Source/Timer/Observer 被统称为 mode item，一个 item 可以被同时加入多个 mode。但一个 item 被重复加入同一个 mode 时是不会有效果的。如果一个 mode 中一个 item 都没有，则 RunLoop 会直接退出，不进入循环。
动态修改 C 语言函数的实现
Objective-C 作为基于 Runtime 的语言，它有非常强大的动态特性，可以在运行期间自省、进行方法调剂、为类增加属性、修改消息转发链路，在代码运行期间通过 Runtime 几乎可以修改 Objecitve-C 层的一切类、方法以及属性。
真正绝对意义上的动态语言或者静态语言是不存在的。
C 语言往往会给我们留下不可修改的这一印象；在之前的几年时间里，笔者确实也是这么认为的，然而最近接触到的 fishhook 使我对 C 语言的不可修改有了更加深刻的理解

## route 相关
假如基础组件做了个 API 接又升级，这个升级会对原有的接又做改动，自然就会升一个中位 的版本号，比如原先是 1.6.19，那么现在就变成 1.7.0 了。而我们在 Podfile 里都是用 ~ 指定 的，这样就会出现主工程的 pod 版本升上去了，但是壳工程没有同步到，然后群里就会各种 反馈编译不过，而且这个编译不过的长尾有时能拖上两三天。 
然后我们就想了个办法，如果不在壳工程里指定基础库的版本，只在主工程里指定呢，理论 上应该可行，只要不出现某个基础库要同时维护多个版本的情况。但实践中发现，壳工程有 时会莫名其妙地升不上去，在 podfile 里指定最新的版本又可以升上去，所以此路不通。 
还有一个问题是 pod update 时间过长，经常会在 Analyzing Dependency 上卡 10 多 分钟，非常影响效率。后来排查下来是跟组件的 Podspec 有关，配置了 subspec，且依赖比 较多。 
然后就是 pod update 之后的编译，由于是源码编译，所以这块的时间花费也不少，接下去会 考虑 framework 的方式。 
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

## GCD 和NSOperation 区别
那这两者直接有什么区别呢?
1. GCD是底层的C语言构成的API，而NSOperationQueue及相关对象是Objc 的对象。在GCD中，在队列中执行的是由block构成的任务，这是一个轻量级的 数据结构;而Operation作为一个对象，为我们提供了更多的选择; 
2. 在NSOperationQueue中，我们可以随时取消已经设定要准备执行的任务(当 然，已经开始的任务就无法阻止了)，而GCD没法停止已经加入queue的block(其 实是有的，但需要许多复杂的代码); 
3. NSOperation能够方便地设置依赖关系，我们可以让一个Operation依赖于 另一个Operation，这样的话尽管两个Operation处于同一个并行队列中，但前者 会直到后者执行完毕后再执行; 
4. 我们能将KVO应用在NSOperation中，可以监听一个Operation是否完成或 取消，这样子能比GCD更加有效地掌控我们执行的后台任务; 
5. 在NSOperation中，我们能够设置NSOperation的priority优先级，能够使同 一个并行队列中的任务区分先后地执行，而在GCD中，我们只能区分不同任务 队列的优先级，如果要区分block任务的优先级，也需要大量的复杂代码; 
6. 我们能够对NSOperation进行继承，在这之上添加成员变量与成员方法， 提高整个代码的复用度，这比简单地将block任务排入执行队列更有自由度，能 够在其之上添加更多自定制的功能。 


NSOperation相对于GCD: 
1，NSOperation拥有更多的函数可用，具体查看api。NSOperationQueue 是在 GCD基础上实现的，只不过是GCD更高一层的抽象。 
2，在NSOperationQueue中，可以建立各个NSOperation之间的依赖关系。 3，NSOperationQueue支持KVO。可以监测operation是否正在执行 
(isExecuted)、是否结束(isFinished)，是否取消(isCanceld) 
4，GCD只支持FIFO的队列，而NSOperationQueue可以调整队列的执行顺序(通 过调整权重)。NSOperationQueue可以方便的管理并发、NSOperation之间的优 先级 

## 逆向相关
面试官意思是怎么防止别人反编译你的app 
1.本地数据加密 
2.URL编码加密 
3.网络传输数据加密 
4.方法体，方法名高级混淆 
5.程序结构混排加密 
6.借助第三方APP加固，例如:网易云易盾 

Hash在iOS中的应用分析整理
￼

## runtime相关
class_getName(object_getClass(obj)
kvo拿到她的真实类
class ViewController
libobjc class NSKVONotifying_ViewController

类对象中有类方法和实例方法的列表，列表中记录着方法的名词、参数和实现，而selector本 质就是方法名称，runtime通过这个方法名称就可以在列表中找到该方法对应的实现。 这里声明了一个指向struct objc_method_list指针的指针，可以包含类方法列表和实例方法列 表 
具体实现 
在寻找IMP的地址时，runtime提供了两种方法 
而根据官方描述，第一种方法可能会更快一些


预编译  编译  汇编  链接
## :::::::::锁::::::::::
Mutex Lock 互斥锁

MUTual-EXclude Lock，互斥锁。 它是理解最容易，使用最广泛的一种同步机制。顾名思义，被这个锁保护的临界区就只允许一个线程进入，其它线程如果没有获得锁权限，那就只能在外面等着

Reader-Writter Lock 读写锁
Reader-Writter Lock的特性是这样的，当一个线程加了读锁访问临界区，另外一个线程也想访问临界区读取数据的时候，也可以加一个读锁，这样另外一个线程就能够成功进入临界区进行读操作了。此时读锁线程有两个。当第三个线程需要进行写操作时，它需要加一个写锁，这个写锁只有在读锁的拥有者为0时才有效。也就是等前两个读线程都释放读锁之后，第三个线程就能进去写了。总结一下就是，读写锁里，读锁能允许多个线程同时去读，但是写锁在同一时刻只允许一个线程去写。

spin lock 空转锁
由于临界区短，线程需要等待的时间也短，即便轮询浪费CPU资源，也浪费不了多少，还省了context切换的开销。 由于实时性要求比较高，来不及等待context切换的时间，那就只能浪费CPU资源在那儿轮询了。
不过说实话，大部分情况你都不会直接用到空转锁，其他锁在申请不到加锁时也是会空转一定时间的，如果连这段时间都无法满足你的请求，那要么就是你扔的线程太多，或者你的临界区没你想象的那么短。
 semaphore 信号量
场景：比如有3台打印机，有5个线程要使用打印机，那么semaphore就会先记录好有3台，每成功被申请一次，就减1，减到0时，后面的申请就会被拒绝。
它也可以用mutex和条件变量来实现，但实际上还是用semaphore比较方便。

二元信号量
可以被任何线程获取和释放

互斥量
只能被一个线程持有和释放

临界区
仅仅限于本线程 信号量和互斥量 系统的任何进程都是可见的

读写锁
允许同时读  但是不能同时写

条件变量
类似一个栅栏 

￼
 https://blog.csdn.net/qq_24754061/article/details/72780229
https://www.jianshu.com/p/c4820b159159


commeMode是否就支持了所有场景呢？介绍完 runloop 的 private mode 之后，答案显然易见了。即使将 NSTimer 加入了 common mode，当 runloop 在使用任何 private mode （比如上面提到的 _kCFStreamBlockingOpenMode）时，你所设置的 NSTimer 任务还是会被冷落，被延后执行。

const在 * 左边表示 修饰的值为 不可变的
const在 * 右边表示 修饰的值的指针为 不可变的
const * const 同时有表示 指针和值都是不可变的

￼


	取消GCD任务
   第一种：dispatch_block_cancel
     iOS8之后可以调用dispatch_block_cancel来取消（需要注意必须用dispatch_block_create创建dispatch_block_t） 

￼

https://zhangbuhuai.com

## copy相关
下一个问题：向 immutable 对象发送copy消息一定会得到一个新对象吗？
No！下面的测试栗子所做的事情是分别向不可变的NSString、NSArray、NSDictionary以及NSSet对象发送copy消息，得到几个新的对象，新对象显然是 immutable 的，问题是：这些新对象真的是新对象吗？如下栗子分别把新老对象的地址给打印出来：
答案很明了！NSString、NSArray、NSDictionary以及NSSet，这是我们最常用的四个含有 mutable 版本的类型；向这些类型的 immutable 对象发送copy消息，这些对象会直接返回本身，而不是返回一个新创建的对象。

一般来说，「深拷贝」和「浅拷贝」这两个概念是分析集合类型才会谈及的。深拷贝的意思是：在拷贝对象时，将其底层数据也一并复制过去。Foundation 框架中所有集合类型在默认情况下都执行浅拷贝，也就是说，只拷贝容器对象本身，而不复制其中数据。这样做的原因在于，容器内的对象未必能拷贝，而且调用者也未必想在拷贝容器时一并拷贝其中每一个对象
## AFN 源码查看
AFN:同步创建request
    dispatch_sync(url_session_manager_creation_queue(), ^{  // mark 1
        dataTask = [self.session dataTaskWithRequest:request];
    });
    
    [self addDelegateForDataTask:dataTask completionHandler:completionHandler];  // mark 2
    
    return dataTask;
}
这段代码是在 AFNetworking 框架的AFURLSessionManager.m中定义的，用于创建 Data Task（NSURLSessionDataTask实例），这短短几行代码的逻辑是：
1. mark 1以同步派发的方式提交任务 – 创建一个NSURLSessionDataTask实例；
2. mark 2处被阻塞；
3. NSURLSessionDataTask实例创建完成，继续执行mark 2及后续代码；
曾经对这几行代码比较疑惑：为什么使用dispatch_sync派发任务呢？
现在是能够理解了，上述url_session_manager_creation_queue()函数返回的其实是一个 serial dispatch queue，这种组合（dispatch_sync+串行队列）即所谓的串行同步队列。串行同步队列常被用来保护临界资源，确保临界资源的线程安全，作用类似于同步锁，估摸着dataTaskWithRequest:并不是一个线程安全方法。
#
## const操作符
记得本科 C 语言老师教过一种简单的记忆方法：const 总是修饰其左边的东东，如果其左边没有东东，则修饰右边的东东。
如何理解呢？对于char const * label2而言，const 的左边是 char，所以 const 修饰的是 char 本身，即内容本身，所以表示“label1 指向的内容是常量，不可变”；对于const char * label1而言，const 左边没有东东，所以它修饰右边的东东，即 char，所以表示“label2 指向的内容是常量，不可变”；对于char * const label3，const 左边的东东是*，所以修饰的是指针，即表示“label3 指针本身是常量，不可变
## 一些技术点
Router（降级 解析 复制参数）
 hybird （原声和H5交互）
 RX（响应式）
 组件化（模块拆分 保证输入输出。单侧）
网络
强制升级
模型转换 （隔离。有待商榷）
多了莫名其妙的url，app的某些请求被重定向了，原因可能是DNS被劫持了，我们正在接入HTTPDNS来解决这个问题。
## bugly作用
* 异常 App在运行过程中发生的崩溃、卡顿、ANR、错误，统称为异常。 
* 崩溃 用户在使用App过程中发生一次闪退，计为一次崩溃。 
* 卡顿 用户在使用App过程中发生卡顿现象，计为一次卡顿，卡顿时间默认是5s，也支持自定义时间。 
* ANR 用户在使用App过程中出现弹框，提示应用无响应，计为一次ANR，ANR仅用于Android平台应用。 
* 错误 主动上报的Exception、Error，或脚本(如C#、Lua、JS等)错误，统称为错误
。 
## Model隔离 
方法1两个model 2框架自带的转换功能 这样后台更改字段影响也不是很大
## 点击事件的原理
手指触摸屏幕：首先IOKit接受事件 通过mach port传递到app 激活runloop 出发souce1事件（souce1是苹果注册触发系统事件的）souce1内部调用了souce0 souce0内部将IOHIDEvent事件转化为UIevent 传递给uiwindow hittest 逆向递归便利 找到了就执行 找不到响应者链条传递一知道UIAppliacation 被忽略 runloop进入休眠

mach port 进程端口，各进程之间通过它进行通信。
SpringBoad.app 是一个系统进程，可以理解为桌面系统，可以统一管理和分发系统接收到的触摸事件
手势识别器比UIResponder具有更高的事件响应优先级

## ==
==操作符只是比较了两个指针所指对象的地址是否相同，而不是指针所指的对象的值
所以最后一个为0
************************** https://gmtc.geekbang.org *******************

## 苹果是如何让iOS12加速的
（1）改进预加载功能)
CPU响应机制升级
怠速模式-加快频率(智能化加快，智能化降到合适的怠速水平）
Auto-layout（自动布局）功能升级
自动备份存储技术

## 重复资源（主要指图片）不是指命名重复而是内容相同。
fdupes 是Linux下的一个工具，可以在指定的目录及子目录中查找重复的文件。fdupes通过对比文件的MD5签名，以及逐字节比较文件来识别重复内容
C++有命名空间 pod里的不同工程 存在相同的方法。可以编译通过 但是运行gg

## GCDTimer与NStimer对比
①NSTimer 需要一个运行的Runloop 来处理其定时任务, MainThread是一直启动并运行的,所以在自定的线程如果使用NSTIme必须手动开启并运行子线程的Runloop
②NSTimer 必须调用 invalidate 来停止其定时任务,并且NSTimer 对其Target是强引用,要注意Target 与 - NSTimer间造成的循环引用造成的内存泄漏(可以封装成一个类方法来解决此问题)
③NSTimer 的创建和 invalidate必须放在相同的线程中进行
④GCDTimer 是基于GCD实现的,使用的时候只要我们把任务提交给相应队列就好
⑤GCDTimer 在使用时要注意 dispatch_resume（obj） dispatch_suspend(obj) -dispatch_source_cancel(obj）API 的使用
⑥GCDTimer 在对文件资源定期进行读写操作时很方便,其他与NSTimer使用场景差不多

##  图形渲染原理 
提到纹理本质上就是一张图片，因此 CALayer 也包含一个 contents 属性指向一块缓存区，称为 backing store，可以存放位图（Bitmap）

## MMKV--基于 mmap 的 iOS 高性能通用 key-value 组件
今年上半年时候看到微信开发团队的这么一篇文章MMKV--基于 mmap 的 iOS 高性能通用 key-value 组件，文中提到了用mmap实现一个高性能KV组件
是这两段代码却在特定的场景下发生crash，发生异常的原因在于子类在没有重写方法的情况下，子类先于父类进行了swizzle的操作。iOS使用中方法名称SEL和方法实现IMP是分开存放的，使用结构体Method将两者关联到一起

## 交换方法
交换方法会将两个method中的imp进行交换。而在理想情况下，父类先于子类完成了swizzle，原有方法保存了swizzle之后的imp，这时候子类再进行swizzle就能正确调用。下图标识了SEL和IMP的关联，箭头表示IMP的调用次序
JORDAN SMITH大神给出了一种很巧解决方案.UIApplication有一个next属性,它会在applicationDidFinishLaunching之前被调用,这个时候通过runtime获取到所有类的列表,然后向所有遵循SelfAware协议的类发送消息
## defer
Swift 里的 defer 大家应该都很熟悉了，defer 所声明的 block 会在当前代码执行退出后被调用。正因为它提供了一种延时调用的方式，所以一般会被用来做资源释放或者销毁，这在某个函数有多个返回出口的时候特别有用。比如下面的通过 FileHandle 打开文件进行操作的方法：

## OS开发中较常见的两类锁:
1. 互斥锁: 同一时刻只能有一个线程获得互斥锁,其余线程处于挂起状态.
2. 自旋锁: 当某个线程获得自旋锁后,别的线程会一直做循环,尝试加锁,当超过了限定的次数仍然没有成功获得锁时,线程也会被挂起.
自旋锁较适用于锁的持有者保存时间较短的情况下,实际使用中互斥锁会用的多一些.
四种锁分别是:
NSLock、NSConditionLock、NSRecursiveLock、NSCondition
## 图片渲染到屏幕发生了啥
因此，在将磁盘中的图片渲染到屏幕之前，必须先要得到图片的原始像素数据，才能执行后续的绘制操作，这就是为什么需要对图片解压缩的原因。
事实上，解压缩后的图片大小与原始文件大小之间没有任何关系，而只与图片的像素有关
* 使用 CGBitmapContextCreate 函数创建一个位图上下文；
* 使用 CGContextDrawImage 函数将原始位图绘制到上下文中；
* 使用 CGBitmapContextCreateImage 函数创建一张新的解压缩后的位图
## 按钮点击和手势
也就是说，一个UIControl子类(UIButton/UISwitch)方法，其响应事件的方式不同于普通的UIView，它们的事件处理由UIApplication单例直接控制！尽管文档中提到其事件处理部分仍可能使用UIResponder响应链逻辑，但其事件分发与普通的UIView完全不同

、手势响应是大哥，点击事件响应链是小弟。单击手势优先于UIView的事件响应。大部分冲突，都是因为优先级没有搞清楚。
就是按钮的点击 和添加一个手势。会走手势。不走按钮本身的点击
## Fishhook
Fishhook是facebook出品的，可以用来Hook C函数的一个开源库。它的主要接口就一个： （hook 胡可）
这是常见的 UIView 和 CALayer 的关系：View 持有 Layer 用于显示，View 中大部分显示属性实际是从 Layer 映射而来；Layer 的 delegate 在这里是 View，当其属性改变、动画产生时，View 能够得到通知。UIView 和 CALayer 不是线程安全的，并且只能在主线程创建、访问和销毁
##  FBRetainCycleDetector
FBRetainCycleDetector 在对象中查找强引用取决于类的 Ivar Layout，它为我们提供了与属性引用强弱有关的信息，帮助筛选强引用
FBRetainCycleDetector 在对关联对象进行追踪时，修改了底层处理关联对象的两个 C 函数，objc_setAssociatedObject 和 objc_removeAssociatedObjects，在这里不会分析它是如何修改底层 C 语言函数实现的，如果想要了解相关的内容，可以阅读下面的文章
关于如何动态修改 C 语言函数实现可以看动态修改 C 语言函数的实现这篇文章，使用的第三方框架是 fishhook。
## 消息转发
1. 在对象类的 dispatch table 中尝试找到该消息。如果找到了，跳到相应的函数IMP去执行实现代码；
2. 如果没有找到，Runtime 会发送 +resolveInstanceMethod: 或者 +resolveClassMethod: 尝试去 resolve 这个消息；
3. 如果 resolve 方法返回 NO，Runtime 就发送 -forwardingTargetForSelector: 允许你把这个消息转发给另一个对象；
4. 如果没有新的目标对象返回， Runtime 就会发送 -methodSignatureForSelector: 和 -forwardInvocation: 消息。你可以发送 -invokeWithTarget: 消息来手动转发消息或者发送 -doesNotRecognizeSelector: 抛出异常。

+ (BOOL)resolveInstanceMethod:(SEL)sel{
    NSString *methodName = NSStringFromSelector(sel);
    if ([methodName isEqualToString:@"sendMessage:"]) {
        return class_addMethod([self class], sel, (IMP)sendMsg, "v@:@@@@");
    }
    return NO;
}
void fooMethod(id obj, SEL _cmd)  
{
    NSLog(@"Doing foo");
}

+ (BOOL)resolveInstanceMethod:(SEL)aSEL
{
    if(aSEL == @selector(foo:)){
        class_addMethod([self class], aSEL, (IMP)fooMethod, "v@:");
        return YES;
    }
    return [super resolveInstanceMethod];
}



- (id)forwardingTargetForSelector:(SEL)aSelector
{
    if(aSelector == @selector(foo:)){
        return alternateObject;
    }
    return [super forwardingTargetForSelector:aSelector];
} 

- (void)forwardInvocation:(NSInvocation *)invocation
{
    SEL sel = invocation.selector;

    if([alternateObject respondsToSelector:sel]) {
        [invocation invokeWithTarget:alternateObject];
    } 
    else {
        [self doesNotRecognizeSelector:sel];
    }
}

## bug追踪
当需要回滚时，说明已经发生了启动crash，此时根据日志内容，也有不同的处理方式：
* 日志文件是空文件 这种情况是最危险的情况，如果日志文件为空，说明文件已经建立，但是还没有产生任何方法调用。很有可能在fishhook的处理过程中存在crash，此时应该直接关闭监控方案，即便不是它的原因，并且快速增发版本
* 日志文件不为空 如果日志文件不为空，说明成功的监控到了crash，此时应该同步上传日志文件，快速反馈到业务方及时止损。首先止损手段都应该采用同步的方式，保证应用能够继续运行，根据情况不同，止损的回滚方式包括以下：
1. 如果crash发生在并不干扰正常业务执行的功能组件中，可以通过A/B线上开关关闭对应的功能，前提是功能组件使用开关控制
2. 崩溃处代码已经干扰正常业务执行，但是错误代码短，可以尝试通过服务器下发patch包动态修复错误代码，但是patch包要提防引入其他问题
3. 在A/B Test和patch包都无法解决问题的情况下，假如项目采用了合理的组件化设计，通过路由转发来使用h5完成应用的正常运行
4. 缺少动态修复的手段且crash不干扰正常业务执行，考虑停止一切插件、辅助组件运行
5. 缺少动态修复的手段，包括1, 2, 3的方案。可考虑通过第三方越狱市场提供逆向包，提示用户下载安装
6. 缺少动态修复的手段，包括1, 2, 3的方案。增发版本快速止损，使用Test Flight分批次快速让用户恢复使用

santa0000
2018-12-25 19:05:17
理论上可变参数的函数可以使用x0~x18存参数，所以都要保存
同时，当参数是浮点型时，还会使用到你的浮点寄存器d0~d31，所以也要保存起来
## 头条app 逆向
如图，首页的ViewController就是AWEFeedTableViewController。
carrier_region	CN
key	value
mcc_mnc	46001
方案一：通过Hook第三方网络库AFNetWorking或内部封装的NetService类来修改carrier_region字段
iOS系统的CoreTelephony.framework的CTCarrier类提供了carrier_region、mnc和mcc的获取。通过Hook他们来实现土突破地区限制。

https://juejin.im/post/5c19a38ae51d453e0a209256?utm_source=gold_browser_extension


## 片MD5识别重复图片
1. 通过请求下载大图
2. 使用工具压缩图片
3. 查找删除重复图片
4. 查找复用相似图片
通常来说，出现重复图片的原因包括模块间需求开发没有打通或是缺少统一的图片命名规范。通过图片MD5摘要是识别重复图片的最快方法

## CALayer如何添加点击事件
两种方法: convertPoint和hitTest:，hitTest: 返回的顺序严格按照图层树的图层顺
堆空间的存在主要是为了延长对象的生命周期，并使得对象的生命周期可控

## 为什么会存在堆空间
如果试图用栈空间取代堆空间，显然是不可行的。栈是向低地址扩展的数据结构，是一块连续的内存的区域。这句话的意思是栈顶的地址和栈的最大容量是系统预先规定好的，如果申请的空间超过栈的剩余空间时，将出现栈溢出，发生未知错误。因此，能从栈获得的空间较小。而堆是向高地址扩展的数据结构，是不连续的内存区域。这是由于系统是用链表来存储的空闲内存地址的。堆的大小受限于计算机系统中有效的虚拟内存。由此可见，堆获得的空间比较灵活，也比较大。 但是栈空间比堆空间响应速度更快，所以一般类似int、NSInteger等占用内存比较小的通常放在栈空间，对象一般放在堆空间。
如果试图用数据区（全局区）取代堆空间，显然也是不可行的。因为全局区的生命周期会伴随整个应用而存在，比较消耗内存，生命周期不像在堆空间那样可控，堆空间中可以随时创建和销毁。
代码区就不用想了，如果能够轻易改变代码区，一个应用就无任何安全性可言了

## 缓存 NSDateFormatter
、performSelector:afterDelay:的坑

上述代码的执行结果并非 1 2 3 ，而是 1 3。原因是performSelector: withObject: afterDelay:的本质是往 RunLoop中添加定时器，而子线程默认是没有启动RunLoop。performSelector: withObject: afterDelay:接口虽然和performSelector:系列接口长得很类似。但前者存在于RunLoop相关文件，后者存在于NSObject相关文件。


struct __AtAutoreleasePool {
    __AtAutoreleasePool() { // 构造函数，在创建结构体的时候调用
        atautoreleasepoolobj = objc_autoreleasePoolPush();
    }
    ~__AtAutoreleasePool() { // 析构函数，在结构体销毁的时候调用
        objc_autoreleasePoolPop(atautoreleasepoolobj);
    }
    void * atautoreleasepoolobj;
 };

## 如何对 NSMutableArray 进行 KVO
NSMutableArray的 KVO，官方为我们提供了如下方法:
//添加元素操作
[[self mutableArrayValueForKey:@"arr"] addObject:item];
//移除元素操作
[[self mutableArrayValueForKey:@"arr"] removeObjectAtIndex:0]


## 被忽略的UIViewController两对API
@property(nonatomic,Â readonly,Â getter=isBeingPresented)Â BOOLbeingPresentedÂ 
;@property(nonatomic,Â readonly,Â getter=isBeingDismissed)Â BOOLbeingDismissedÂ
## 抗压缩优先级
如果想让左边 label 自适应，右边 label 拉升，可以设置控件拉升阻力(即抗拉升)，拉升阻力越大越不容易被拉升。所以只要 label1 的拉升阻力比 label2 的大就能达到效果。
//UILayoutPriorityRequired = 1000 
    [label1 setContentHuggingPriority:UILayoutPriorityRequired
                              forAxis:UILayoutConstraintAxisHorizontal];
//    //UILayoutPriorityDefaultLow = 250
    [label2 setContentHuggingPriority:UILayoutPriorityDefaultLow
                              forAxis:UILayoutConstraintAxisHorizontal];


Content Hugging Priority：拉伸阻力，即抗拉伸。值越大，越不容易被拉伸。
Content Compression Resistance Priority：压缩阻力，即抗压缩。值越大，越不容易被压缩

## 设置代码只在 Debug 下起效
pod 'RongCloudIM/IMKit', '~> 2.8.3',:configurations => ['Debug']

## 为什么会有深拷贝和浅拷贝之分
上图中观察可知只有不可变 + 不可变组合的时候才出现浅拷贝，其他三种情况都是深拷贝。原因在于，两个不可变对象内容一旦确定都是不可变的，所以不会彼此干扰，为了节省内容空间，两个对象可以指向同一块内存。而其他三种情况，都有可变对象的存在，为了避免两个对象之间的彼此干扰，所有会开辟额外的空间

## 为什么数组下标从零开始
数组下标最确切的定义应该偏移（offset），如果用 a 来表示数组的首地址，a[0] 就是偏移为 0 的位置，也就是首地址，a[k] 就表示偏移 k 个 type_size 的位置，所以计算 a[k] 的内存地址只需要用这个公式：a[k]_address = base_address + k * type_size
但是，如果数组从 1 开始计数，那我们计算数组元素 a[k]的内存地址就会变为：a[k]_address = base_address + (k-1)*type_size
对比两个公式，不难发现，从 1 开始编号，每次随机访问数组元素都多了一次减法运算，对于 CPU 来说，就是多了一次减法指令。数组作为非常基础的数据结构，通过下标随机访问数组元素又是其非常基础的编程操作，效率的优化就要尽可能做到极致。所以为了减少一次减法操作，数组选择了从 0 开始编号，而不是从 1 开始

## 为什么量子密码学会有取代传统加密方法的趋势
关于互质关系
如果两个正整数，除了1以外，没有其他公因数，我们就称这两个数是互质关系（coprime）。
量子密码学是基于量子形态做加解密，如果想破解必须要介入到量子状态中，但是量子传输过程中可监听到监听者的介入。目前量子密码仍处于研究阶段，并没有成熟的应用，量子很容易收到外界的干扰而改变状态
## 引用计数是怎么管理的
在arm64架构之前，isa 就是一个普通的指针，存储着Class、Meta-Class对象的内存地址。从arm64架构开始，对isa进行了优化，变成了一个共用体（union）结构，还使用位域来存储更多的信息。 isa 的结构如下:
￼
## weak 原理说明
一个对象可能会被多次弱引用，当这个对象被销毁时，我们需要找到这个对象的所有弱引用，所以我们需要将这些弱引用的地址（即指针）放在一个容器里(比如数组)。当对象不再被强引用时需要销毁的时候，可以在SideTable中 通过这个对象的地址找到引用值，清空引用值。同时， SideTable结构中还有weak_table_t结构，该结构也是一个散列表，key 为对象地址，value 为一个数组，里面保存着指向该对象的所有弱指针。当对象释放的时候，先清空引用哈希表RefcountMap对应的引用值，遍历弱指针数组，依次将各个弱指针置为 nil。

## 什么是User Agent

User Agent中文名为用户代理，简称 UA，它是一个特殊字符串头，使得服务器能够识别客户使用的操作系统及版本、CPU 类型、浏览器及版本、浏览器渲染引擎、浏览器语言、浏览器插件等。网站在手机端 app 打开和直接在浏览器中打开看到的内容可能不一样，是因为网页可以根据 UA 判断是 app 打开的还是浏览器打开的。

## UIScrollView 原理
UIScrollView继承自UIView，内部有一个 UIPanGestureRecongnizer手势。 frame 是相对父视图坐标系来决定自己的位置和大小，而bounds是相对于自身坐标系的位置和尺寸的。改视图 bounds 的 origin  视图本身没有发生变化，但是它的子视图的位置却发生了变化，因为 bounds 的 origin 值是基于自身的坐标系，当自身坐标系的位置被改变了，里面的子视图肯定得变化， bounds 和 panGestureRecognize 是实现 UIScrollView 滑动效果的关键技术点


## --verbose 和 --no-repo-update


verbose意思为 冗长的、啰嗦的，一般在程序中表示详细信息。此参数可以显示命令执行过程中都发生了什么。

pod install或pod update可能会卡在Analyzing dependencies步骤，因为这两个命令会升级 CocoaPods 的 spec 仓库，追加该参数可以省略此步骤，命令执行速度会提升


## dataSource 和 delegate 的本质区别  （输入 输出）
普遍开发者得理解是：一个是数据，一个是操作。如果从数据传递方向的角度来看，两者的本质是数据传递的方向不同。dataSource 是外部将数据传递到视图内，而 delegate 是将视图内的数据和操作等传递到外部。实际开发封装自定义视图，可以参照数据传递方向分别设置 dataSource 和 delegate

## 变种 MVC
真正的 MVC 应该是苹果提供的经典UITableView的使用，实际开发中经常在 Cell 中引入Model，本质上来说不算是真正的 MVC ，只能算是 MVC 的变种


## 函数指针和 Block
相同点:

二者都可以看成是一个代码片段。
函数指针类型和 Block 类型都可以作为变量和函数参数的类型（typedef定义别名之后，这个别名就是一个类型）。

不同点：

函数指针只能指向预先定义好的函数代码块，函数地址是在编译链接时就已经确定好的。从内存的角度看，函数指针只不过是指向代码区的一段可执行代码，而 block 本质是 OC对象，是 NSObject的子类，是程序运行过程中在栈内存动态创建的对象，可以向其发送copy消息将block对象拷贝到堆内存，以延长其生命周期。

补充:指针函数和函数指针的区别
指针函数是指带指针的函数，即本质是一个函数，函数返回类型是某一类型的指针。它是一个函数，只不过这个函数的返回值是一个地址值。


## 内存(堆内存)回收是什么意思
NSObject *obj = [[NSObject alloc] init];

代码对应的内存布局如下，obj 指针存在于栈取，obj 对象存在于堆区。obj 指针的回收由栈区自动管理，堆区的内存需要开发者自己管理(MRC)情况。所谓的堆内存回收并不是指将 obj 对象占有的内存给挖去或是将空间数据清空为0，而是指 obj 对象原本占有的空间可以被其他人利用(即其他指针可以指向该空间)。其他指针指向该空间时，重新初始化该空间，将空间原有数据清零。

## IP 和 MAC
IP 是地址，有定位功能；MAC 是身份唯一标识，无定位功能；有了 MAC 地址为什么还要有 IP 地址？举个例子，现在我要和你通信（写信给你），地址用你的身份证号，信能送到你手上吗？ 明显不能！身份证号前六位能定位你出生的县，MAC 地址前几位也可以定位生产厂家。但是你出生后会离开这个县(IP 地址变动)，哪怕你还在这个县，我总不能满大街喊着你的身份证号去问路边人是否认识这个身份证号的主人，所以此刻需要借助 IP 的定位功能

##  对称（AES）和非对称（RSA）

## 、什么是线程不安全？线程不安全的本质原因？
不能确定代码的运行顺序和结果，是线程不安全的。线程安全是相对于多线程而言的，单线程不会存在线程安全问题。因为单线程代码的执行顺序是唯一确定的，进而可以确定代码的执行结果。
线程不安全的本质原因在于：表面展现在我们眼前的可能是一行代码，但转换成汇编代码后可能对应多行。当多个线程同时去访问代码资源时，代码的执行逻辑就会发生混乱。如数据的写操作，底层实现可能是先读取，再在原有数据的基础上改动。如果此时有一个读操作，原本意图是想在写操作完毕之后再读取数据，但不巧的这个读操作刚好发生在写操作执行的中间步骤中。虽然读操作后与写操作执行，但数据读取的值并不是写操作的结果值，运气不好时还可能发生崩溃。

## App 启动流程
APP 启动分为冷启动和热启动，这里主要说下冷启动过程。冷启动分为三阶段: dyld 阶段、runtime阶段、main函数阶段，一般启动时间的优化也是从这三大步着手。

dyld阶段：dyld（dynamic link editor）是Apple的动态链接器，可以用来装载 Mach-O 文件（可执行文件、动态库等）。启动APP时，dyld 首先装载可执行文件，同时会递归加载所有依赖的动态库。
runtime 阶段：首先解析可执行文件，之后调用所有类和分类的+load方法，并进行各种objc结构的初始化（注册Objc类 、初始化类对象等等）。到此为止，可执行文件和动态库中所有的符号(Class、Protocol、Selector、IMP …)都已经按格式成功加载到内存中，被runtime 所管理。
main函数阶段：所有初始化工作结束后，dyld就会调用main函数
## super 本质
super 调用底层会转换为objc_msgSendSuper函数的调用，objc_msgSendSuper 函数接收 2 个参数 objc_super 结构体和 SEL ，objc_super结构如下
四十四、自旋锁 & 互斥锁
线程安全中为了实现线程阻塞，一般有两种方案：一种是让线程处于休眠状态，此时不会消耗 CPU 资源；另一种方案是让线程忙等或空转，此时会消耗一定的 CPU 资源。前者属于互斥，后者属于自旋

## 多线程—线程的5种状态
线程从创建、运行到结束总是处于下面五个状态之一：新建状态、就绪状态、运行状态、阻塞状态及死亡状态。


## “当一个系统的攻击成本远远高于攻击所带来的收益时，这个系统就相对安全了”


## 不要手贱写 “== YES” 和 “!= YES”
在 BOOL 为 bool 类型的时候，只有真假两个值，其实是可以写 “== YES” 和 “!= YES” 的。我们先举个例子：
BOOL a = 2;
if (a) {
    NSLog(@"a is YES");
} else {
    NSLog(@"a is NO");
}
if (a == YES) {
    NSLog(@"a == YES");
} else {
    NSLog(@"a != YES");
}
在 64-bit 设备我们将得到结果：
a is YES
a == YES
看上去没什么毛病，完美！
但是在 32-bit 设备我们将得到结果
这是为什么呢？因为在 32-bit 设备上 BOOL 是 signed char 类型的。ObjC 对数值类型做 (a) 这种真假判断时为 0 则假、非 0 则真，所以我们可以得到 a is YES 这种结果。但是对数值类型做 (a == YES) 这种判断时逻辑是什么样的，想必不用我说大家也猜到了，代码翻译出来就是类似这样的

## static
static关键字会把一个变量的生命周期变成和程序的生命周期等同，这个感觉不用多介绍了，大家应该都懂的。
static变量对每个编译单元都是内部可见且分别独立的

## extern
extern关键字也是一个存储类型（storage class）。extern和static的不同点在于全程序共用一个变量而非每个编译单元有自己的独立变量，用了extern关键字之后变量将变得真正意义的全局可见。

## 关于HTTP 1.1和HTTP长连接
HTTP 1.0中，默认进行的都是短连接。一个HTTP请求会产生一个TCP连接，请求结束后就会关闭这个TCP连接。而自HTTP 1.1开始，默认进行的都是长连接。在一个HTTP请求结束之后，客户端和服务端之间的TCP连接并不会立即断开，而是按照约定的Keep-Alive时长维持一定时间的连接状态。这样在下一次HTTP请求发生时，如果TCP连接还存在就会复用之前的TCP连接，省去重新建立TCP连接的时间

## SDWebImage里的问题
在SDWebImage中遇到此问题的现象：有些图片一旦请求失败一次就再也没法刷出来。
归根结底在于SDWebImage维护了一个failedURLs列表，请求失败的图片URL都会被加入到这个表中。下次请求的时候如果没有带上SDWebImageRetryFailed选项，SDWebImage就会自动忽略这些URL直接返回错误

## 网络各个协议：TCP/IP、SOCKET、HTTP等
网络七层由下往上分别为物理层、数据链路层、网络层、传输层、会话层、表示层和应用层。
其中物理层、数据链路层和网络层通常被称作媒体层，是网络工程师所研究的对象；
传输层、会话层、表示层和应用层则被称作主机层，是用户所面向和关心的内容。
http协议对应于应用层
tcp协议对应于传输层
ip协议对应于网络层
三者本质上没有可比性。  何况HTTP协议是基于TCP连接的

## NSString（或NSArray，NSDictionary）经常使用copy关键字，为什么？ 
用@property声明的NSString（或NSArray，NSDictionary）经常使用copy关键字，为什么？如果改用strong关键字，可能造成什么问题？
1. 因为父类指针可以指向子类对象,使用 copy 的目的是为了让本对象的属性不受外界影响,使用 copy 无论给我传入是一个可变对象还是不可对象,我本身持有的就是一个不可变的副本.
2. 如果我们使用是 strong ,那么这个属性就有可能指向一个可变对象,如果这个可变对象在外部被修改了,那么会影响该属性.
copy 此特质所表达的所属关系与 strong 类似。然而设置方法并不保留新值，而是将其“拷贝” (copy)。 当属性类型为 NSString 时，经常用此特质来保护其封装性，因为传递给设置方法的新值有可能指向一个 NSMutableString 类的实例。这个类是 NSString 的子类，表示一种可修改其值的字符串，此时若是不拷贝字符串，那么设置完属性之后，字符串的值就可能会在对象不知情的情况下遭人更改。所以，这时就要拷贝一份“不可变” (immutable)的字符串，确保对象中的字符串值不会无意间变动。只要实现属性所用的对象是“可变的” (mutable)，就应该在设置新属性值时拷贝一份。

## NSCache
 NSCache 类，在我们实现缓存的时候还是应该尽可能的使用 NSCache 类而不是直接使用 NSDictionary 类。NSCache 相对于 NSDictionary 来说，有以下 3 个特点：
1. 可以限定缓存内容的数量和总大小等等，在内存紧张时也会自动进行清理操作。
2. 对内容的读取是线程安全的，不用手动进行线程锁等操作。
3. 不会对 key 值产生一次 copy（key 值不一定要使用实现 NSCopying 协议的类）

## 渲染相关
这点有点老生常谈了。iOS 的 UI 元素如果背景色是透明的，那么很可能会需要进行 alpha 混合。在 iOS 模拟器中打开对应的选项就可以进行查看哪些 UI 元素触发了 alpha 混合
可以看到右图里一堆红色和绿色，绿色的就是不需要进行 alpha 混合的元素。为什么这些元素不需要进行 alpha 混合呢？对应左图可以看出来，这些元素都是被设置过背景色的（灰色或者蓝色），所以这些元素在渲染时会有更好的性能。
要命的是 iOS 的 UI 元素大部分情况下默认背景色都是透明色，所以就需要我们在背景色时白色时也手动设置一下，就可以取得更好的性能了，简单但却有效
如果你为 UILabel 设置了实色背景色后发现边框出现了细细的黑线……不要惊慌，iOS 的常见坑而已……
iOS 针对浮点数的宽高绘制经常容易出问题，这个细线就是表现之一。所以说我们计算出的文本元素宽高，需要进行一次取整，使用系统的 ceil 函数就可以做到
但是很凑巧的是，UILabel 并不需要外套一个 UIView 就能实现 padding 的效果！这个方法就是重载 UILabel 的 drawTextInRect: 方法。具体代码如下：
@implementation VVLabel

- (void)drawTextInRect:(CGRect)rect
{
    UIEdgeInsets padding = UIEdgeInsetsMake(self.paddingTop, self.paddingLeft, self.paddingBottom, self.paddingRight);
    [super drawTextInRect:UIEdgeInsetsInsetRect(rect, padding)];
}

@end
我们可以在 drawTextInRect: 真正的执行逻辑前，把它的绘图区域进行偏移后再进行绘制，就可以简单实现 padding 的效果了。
睡着越切 写一些自己的方法避免 比如腾开源的一个库。自己已经fork

## 你不一定完全明白的 copy
经常会看到一些童鞋在写 property 的时候对于 NSString 的访问属性设置成 copy，问起原因，一般是说：安全啊，重新拷贝一份，免得调用时对象被修改。而事实却是：** 对非易变的 (immutable) 的对象进行 copy 往往只是单纯的返回 retainCount+1 后的相同对象而已 **。原因很简单，对于大部分 immutable 对象而言(尤其是系统对象)，其内部的变化对我们是透明的，我们无法直接操作内部对象。这样就带来一个便利：即使只是单纯的 retain 对象仍旧是线程安全的，并且省去了深拷贝带来的性能影响。(顺带吐槽下 C++ 对 const 限定相当恶心，效果又很差，可以轻易被破坏)
[新的更新：其实上面的说法是有问题的，因为虽然属性是 NSString，但是外部可以赋 NSMutableString 进来，这样就触发了另一个问题：如果只是单纯 retain 这个 NSMutableString，相应的值就会随着 NSMutableString 的改变而改变。所以使用 copy 作为 NSString 的访问属性是最安全和合适的：在传入值是 NSMutableString 时返回当前指针的不可变拷贝，而传入 NSString 时只做 retain…… 看山是山，看山不是山，到看山还是山…… 悲剧的轮回啊]


## SQLite 支持如下三种线程模型
* 单线程模型 这种模型下，所有互斥锁都被禁用，同一时间只能由一个线程访问。
* 多线程模型 这种模型下，一个 连接 在同一时间内只有一个线程使用就是安全的。
* 串行模型 开启所有锁，可以随意访问

综上所述，要保证数据库使用的安全，一般可以采用如下几种模式
* SQLite 采用单线程模型，用专门的线程/队列（同时只能有一个任务执行访问） 进行访问
* SQLite 采用多线程模型，每个线程都使用各自的数据库连接 （即 sqlite3 *）
* SQLite 采用串行模型，所有线程都共用同一个数据库连接。
因为写操作的并发性并不好，当多线程进行访问时实际上仍旧需要互相等待，而读操作所需要的 SHARED 锁是可以共享的，所以为了保证最高的并发性，推荐
* 使用多线程模式
* 使用 WAL 模式
* 单线程写，多线程读 （各读线程都拥有对应的数据库连接)
* 避免长时间事务
* 缓存 sqlite3_prepare 编译结果
* 多语句通过 BEGIN 和 COMMIT 做显示事务，减少多次的自动事务消耗

##  +load + initialize
调用时机	被添加到 runtime	收到第一次消息
调用顺序	父类->子类->分类	父类->子类
调用次数	1 次	多次 （子类没实现会调用父类）
分类方法	都会被调用到	分类方法会覆盖，只有唯一的一个方法会被调用
显示调用 super	不需要	不需要
 
## iOS 32位下 BOOL 实际上并不是 bool，而是 signed char，则导致使用 runtime 做 model => json 时容易出错，当定义 BOOL 为真时，json value 为 1 而不是 true。

## SQLite 时常规的优化方案
* 缓存 sqlite3_prepare 编译结果
* 使用 WAL 模式
* 采用多线程模式，单写多读
* 合理安排事务

## UIView 的 layer 树
补充部分:这部分有深度了了，⼤大致了了解⼀一下吧，UIView 的 layer 树形在系统内部被系 统维护着三份 copy 1.逻辑树，就是代码⾥里里可以操纵的，例例如更更改 layer 的属性等等就在这⼀一份 2.动画树，这是⼀一个中间层，系统正是在这⼀一层上更更改属性，进⾏行行各种渲染操作。 3.显示树，这棵树的内容是当前正被显示在屏幕上的内容。这三棵树的逻辑结构都是 ⼀一样的，区别只有各⾃自的属性 

##  main()之前的过程有哪些?
 1)dyld 开始将程序⼆二进制⽂文件初始化 2)交由ImageLoader 读取 image，其中包含了了我们的类，⽅方法等各种符号 (Class、Protocol 、Selector、 IMP) 3)由于runtime 向dyld 绑定了了回调，当image加载到内存后，dyld会通知runtime进 ⾏行行处理理 4)runtime 接⼿手后调⽤用map_images做解析和处理理 5)接下来load_images 中调⽤用call_load_methods⽅方法，遍历所有加载进来的 Class，按继承层次依次调⽤用Class的+load和其他Category的+load⽅方法 6)⾄至此 所有的信息都被加载到内存中 7)最后dyld调⽤用真正的main函数 
注意:dyld会缓存上⼀一次把信息加载内存的缓存，所以第⼆二次⽐比第⼀一次启动快⼀一点 

## runloop的mode是⽤用来做什什么的?有⼏几种mode? 
model:是runloop⾥里里⾯面的模式，不不同的模式下的runloop处理理的事件和消息有⼀一定的 差别。 

系统默认注册了了5个Mode: 
(1)kCFRunLoopDefaultMode: App的默认 Mode，通常主线程是在这个 Mode 下运⾏行行的。 
(2)UITrackingRunLoopMode: 界⾯面跟踪 Mode，⽤用于 ScrollView 追踪触摸滑 动，保证界⾯面滑动时不不受其他 Mode 影响。 
(3)UIInitializationRunLoopMode: 在刚启动 App 时第进⼊入的第⼀一个 Mode，启 动完成后就不不再使⽤用。 
(4)GSEventReceiveRunLoopMode: 接受系统事件的内部 Mode，通常⽤用不不 到。 
(5)kCFRunLoopCommonModes: 这是⼀一个占位的 Mode，没有实际作⽤用。 注意iOS 对以上5中model进⾏行行了了封装

## autoreleasepool
不手动指定autoreleasepool的前提下，⼀一个autorealese对象在什什么时刻释放? (⽐比如在⼀一个vc的viewDidLoad中创建) 分两种情况:⼿手动⼲干预释放时机、系统⾃自动去释放。
 1. ⼿手动⼲干预释放时机--指定autoreleasepool 就是所谓的:当前作⽤用域⼤大括号结束时 释放。 
2. 系统⾃自动去释放--不不⼿手动指定autoreleasepool 
⾃自定义的 NSOperation 和 NSThread 需要⼿手动创建⾃自动释放池。⽐比如: ⾃自定义的 NSOperation 类中的 main ⽅方法⾥里里就必须添加⾃自动释放池。否则出了了作⽤用域后，⾃自动 释放对象会因为没有⾃自动释放池去处理理它，⽽而造成内存泄露露。 

## 、串行和并行，异步和同步的区别? 
先来说⼀一个队列列和任务:
队列分为串⾏行和并行
任务的执行分为同步和异步

## CALayer == Core Animation Layer 

## timer循环引用的原因
我们为NSTimer/CADisplayLink对象指定target时候，虽然传入了弱引用，但是造成的结果是：强引用了弱引用所引用的对象，也就是最终还是强引用了对象，而刚好对象又强引用了NSTimer/CADisplayLink对象。这样以来，循环引用还是没有解决。
引入中间对象，在这个对象中弱引用self，然后将这个对象传递给timer的构建方法
循环引用依然存在，但是因为类对象无需回收，所以能解决问题
DELLOC中释放time
iOS7以后，Timer 有个属性叫做 Tolerance (时间宽容度,默认是0)，标示了当时间点到后，容许有多少最大误差。

下面说下dispatch_time，支持纳秒级别
dispatch_time_t when = dispatch_time (DISPATCH_TIME_NOW, 1);// 还没这么用过1纳秒的延迟

* NSProxy本身是一个抽象类，它遵循NSObject协议，提供了消息转发的通用接口，NSProxy通常用来实现消息转发机制和惰性初始化资源。不能直接使用NSProxy。需要创建NSProxy的子类，并实现init以及消息转发的相关方法，才可以用。
YYWeakProxy继承了NSProxy，定义了一个弱引用的target对象，通过重写消息转发等关键方法，让target对象去处理接收到的消息。在整个引用链中，Controller对象强引用NSTimer/CADisplayLink对象，NSTimer/CADisplayLink对象强引用YYWeakProxy对象，而YYWeakProxy对象弱引用Controller对象，所以在YYWeakProxy对象的作用下，Controller对象和NSTimer/CADisplayLink对象之间并没有相互持有，完美解决循环引用的问题
@interface WeakProxy : NSProxy
@property (weak,nonatomic,readonly)id target;
+ (instancetype)proxyWithTarget:(id)target;
- (instancetype)initWithTarget:(id)target;
@end

@implementation WeakProxy
- (instancetype)initWithTarget:(id)target{
    _target = target;
    return self;
}
+ (instancetype)proxyWithTarget:(id)target{
    return [[self alloc] initWithTarget:target];
}
- (void)forwardInvocation:(NSInvocation *)invocation{
    SEL sel = [invocation selector];
    if ([self.target respondsToSelector:sel]) {
        [invocation invokeWithTarget:self.target];
    }
}
- (NSMethodSignature *)methodSignatureForSelector:(SEL)aSelector{
    return [self.target methodSignatureForSelector:aSelector];
}
- (BOOL)respondsToSelector:(SEL)aSelector{
    return [self.target respondsToSelector:aSelector];
}
@end

