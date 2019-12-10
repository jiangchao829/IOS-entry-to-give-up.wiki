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