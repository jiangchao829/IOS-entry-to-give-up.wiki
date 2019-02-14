使用 SQLite 时常规的优化方案无非是
* 缓存 sqlite3_prepare 编译结果
* 使用 WAL 模式
* 采用多线程模式，单写多读
* 合理安排事务

补充部分:这部分有深度了了，⼤大致了了解⼀一下吧，UIView 的 layer 树形在系统内部被系 统维护着三份 copy 1.逻辑树，就是代码⾥里里可以操纵的，例例如更更改 layer 的属性等等就在这⼀一份 2.动画树，这是⼀一个中间层，系统正是在这⼀一层上更更改属性，进⾏行行各种渲染操作。 3.显示树，这棵树的内容是当前正被显示在屏幕上的内容。这三棵树的逻辑结构都是 ⼀一样的，区别只有各⾃自的属性 

底层 16、main()之前的过程有哪些? 1)dyld 开始将程序⼆二进制⽂文件初始化 2)交由ImageLoader 读取 image，其中包含了了我们的类，⽅方法等各种符号 (Class、Protocol 、Selector、 IMP) 3)由于runtime 向dyld 绑定了了回调，当image加载到内存后，dyld会通知runtime进 ⾏行行处理理 4)runtime 接⼿手后调⽤用map_images做解析和处理理 5)接下来load_images 中调⽤用call_load_methods⽅方法，遍历所有加载进来的 Class，按继承层次依次调⽤用Class的+load和其他Category的+load⽅方法 6)⾄至此 所有的信息都被加载到内存中 7)最后dyld调⽤用真正的main函数 
注意:dyld会缓存上⼀一次把信息加载内存的缓存，所以第⼆二次⽐比第⼀一次启动快⼀一点 

8:runloop的mode是⽤用来做什什么的?有⼏几种mode? 
model:是runloop⾥里里⾯面的模式，不不同的模式下的runloop处理理的事件和消息有⼀一定的 差别。 

系统默认注册了了5个Mode: 
(1)kCFRunLoopDefaultMode: App的默认 Mode，通常主线程是在这个 Mode 下运⾏行行的。 
(2)UITrackingRunLoopMode: 界⾯面跟踪 Mode，⽤用于 ScrollView 追踪触摸滑 动，保证界⾯面滑动时不不受其他 Mode 影响。 
(3)UIInitializationRunLoopMode: 在刚启动 App 时第进⼊入的第⼀一个 Mode，启 动完成后就不不再使⽤用。 
(4)GSEventReceiveRunLoopMode: 接受系统事件的内部 Mode，通常⽤用不不 到。 
(5)kCFRunLoopCommonModes: 这是⼀一个占位的 Mode，没有实际作⽤用。 注意iOS 对以上5中model进⾏行行了了封装

23、不不⼿手动指定autoreleasepool的前提下，⼀一个autorealese对象在什什么时刻释放? (⽐比如在⼀一个vc的viewDidLoad中创建) 分两种情况:⼿手动⼲干预释放时机、系统⾃自动去释放。 1. ⼿手动⼲干预释放时机--指定autoreleasepool 就是所谓的:当前作⽤用域⼤大括号结束时 释放。 
2. 系统⾃自动去释放--不不⼿手动指定autoreleasepool 
⾃自定义的 NSOperation 和 NSThread 需要⼿手动创建⾃自动释放池。⽐比如: ⾃自定义的 NSOperation 类中的 main ⽅方法⾥里里就必须添加⾃自动释放池。否则出了了作⽤用域后，⾃自动 释放对象会因为没有⾃自动释放池去处理理它，⽽而造成内存泄露露。 

29、串串⾏行行并⾏行行，异步同步的区别? 
先来说⼀一个队列列和任务:
队列列分为串串⾏行行和并⾏行行
任务的执⾏行行分为同步和异步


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


CALayer Core Animation Layer 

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
我们为NSTimer/CADisplayLink对象指定target时候，虽然传入了弱引用，但是造成的结果是：强引用了弱引用所引用的对象，也就是最终还是强引用了对象，而刚好对象又强引用了NSTimer/CADisplayLink对象。这样以来，循环引用还是没有解决。
引入中间对象，在这个对象中弱引用self，然后将这个对象传递给timer的构建方法
循环引用依然存在，但是因为类对象无需回收，所以能解决问题
DELLOC中释放time
iOS7以后，Timer 有个属性叫做 Tolerance (时间宽容度,默认是0)，标示了当时间点到后，容许有多少最大误差。

下面说下dispatch_time，支持纳秒级别
dispatch_time_t when = dispatch_time (DISPATCH_TIME_NOW, 1);// 还没这么用过1纳秒的延迟

* NSProxy本身是一个抽象类，它遵循NSObject协议，提供了消息转发的通用接口，NSProxy通常用来实现消息转发机制和惰性初始化资源。不能直接使用NSProxy。需要创建NSProxy的子类，并实现init以及消息转发的相关方法，才可以用。
YYWeakProxy继承了NSProxy，定义了一个弱引用的target对象，通过重写消息转发等关键方法，让target对象去处理接收到的消息。在整个引用链中，Controller对象强引用NSTimer/CADisplayLink对象，NSTimer/CADisplayLink对象强引用YYWeakProxy对象，而YYWeakProxy对象弱引用Controller对象，所以在YYWeakProxy对象的作用下，Controller对象和NSTimer/CADisplayLink对象之间并没有相互持有，完美解决循环引用的问题
