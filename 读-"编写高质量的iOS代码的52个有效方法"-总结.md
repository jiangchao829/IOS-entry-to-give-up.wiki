# 读编写高质量的iOS代码的52个有效方法
## 第2条 在类的头文件中尽量少的引入其他的头文件
因为可以加快编译速度 并且防止两个类头文件循环导入
## 第2条 多用字面量语法 少用与之等价的方法
多用 NSNumber *number = @1 NSarray *arr = @["jiang"。"chao"]
少用 NSNumber *number = [NSNumber numberWithINt:1]  NSarray *arr = [NSArray arrayWithObjects:@"jiang",@"chao",nil]
优势 简单明了 创建集合时 若有nil时 会抛出异常
## 第4条 多用类型常量 少用#define预处理命令
swift中 已经将#define禁止使用
多用 
static const NstimerInterval kAnimationDuration = 0.25

//header file
extern NSString *JIANGCHAOConstant;
//implementation file
NSString *const JIANGCHAOConstant = @"姜超啊"

少用
#define ANIMATION_DURATION 0.3
## 第5条用枚举表示状态 选项 状态码 
## 第6条 理解“属性”概念
属性通过偏移来计算内存区域 保证了 ABI的稳定
 atomic readwrite assgin strong weak  unsafe_unretained copy getter=<name> setter=<name>
## 第8条 理解 “对象等同性”
== 是指针的比较 并不是对象本身的比较  比如 ： NSSting *jiangOne = @"jiangchao" NSString *jiangTwo = [Nsstring stringWIthFormat:@"jiangchao"]   但是 当 jiangOne == jiangTwo  是 false  这也有字符串的一些知识相关 简言之 就是一个在常量区 一个在堆区 指针不一样
- (BOOL)isEqal:(id)object;
- (NSUInteger)hash;
官方定义：NSObject类对两个方法的默认实现是：当且仅当其“指针值”（pointer valve）完全相等时 这两个对象才相等 可以重写方法来自定义你的标准

##第10条 在既有的类中使用关联对象存放自定义数据 
void objc_setAssociatedObject(id object,void*key,id value,objc_AssociatedPolicy policy)
id objc_getAssociatedObject(id object ,void*key)
void objc_removeAssociatedObjects(id object)
其中 objc_AssociatedPolicy有5种声明
OBJC_ASSOCIATION_ASSIGN     assgin
OBJC_ASSOCIATION_RETAIN_NONATOMIC    nonatomic retain
OBJC_ASSOCIATION_COPY_NONATOMIC      nonatomic copy
OBJC_ASSOCIATION_RETAIN              retain
OBJC_ASSOCIATION_COPY                copy

## 第11条 理解objc_msgSend 的作用
OC中 除了内联函数 都是通过objc_msgSend来查找方法并执行的
void objc_msgSend(id self cmd,...)
这是个“参数个数可变的函数” 能接受两个或者两个以上的参数 
第一个参数代表接受者  第二个参数 代表选择子（SEL） 后续参数就是消息中的那些参数
特殊情况  
objc_msgSend_stet  如果待发送的消息要返回结构体 那么交给次函数调用
objc_msgSend_fpret 如果待发送的消息要返回浮点数 那么交给次函数调用
objc_msgSend_Super 如果要给超类发送消息  那么交给次函数调用
 其中 利用“尾调用优化”技术 令“跳至方法实现”这一操作变得简单 （如果一个函数的最后一个操作是调用另外一个函数 那么就可以运动这个技术 编译器会生成跳转至另一个函数所需的指令码 而且不会向调用堆栈中推入新的“栈帧” 只有当某函数的最后一个操作仅仅是调用其他函数而不会将其返回值令她作用时 才能执行“尾调用优化” 这个优化对objc_msdSend很关键 如果不这么做的话 每次调用OC方法之前 都需要为调用objc_msdSend函数准备“栈帧” 大家在“栈踪迹”中可以看到这种“栈栈” 另外若不优化  还会过早的发生“栈溢出”现象）
这就是为啥在调试的时候 栈‘回溯’信息中总是出现objc_msdSend
## 第12条：理解消息转发机制
当发生 ：unrecognized selector sent to instance 0X87 这是由doseNotReccongnizeSelctor 方法抛出 
当OC objc_msdSend 执行时 经过了 3大步 才会走到这个方法中

第一步： 动态方法解析
+ (BOOL)resolveInstanceMethod:(SEL)selector
+ (BOOL)resolveClassMethod:(SEL)selector
就是表示新增一个方法来处理此选择子 在执行转发机制之前 本来有机会新增一个处理此选择子的方法 假如调用了尚未实现的方法 就会调用这两个方法  但是使用的前提是 相关的代码已经写好 只等着运行的时候动态插在类里面就可以了 此方案常用来实现@dynamic属性 比如 CoreData运用的比较多

第二步：备援接受者
- （id） forwardingTargetForSelector:(SEL)selector
当前接受者还有第二次机会来处理未知的选择子 在这一步中 运行系统会问他：能不能把这条消息转给其他的接受者来处理 方法参数代表未知的选择子 若当前的接受者能找到备援对象 则将其返回 找不到 则返回nil 在一个对象内部 可能还有一系列其他对象 该对象可经由此方法将能够处理选择子的相关内部对象返回 这样的话 外界看来 好像是该对象亲自处理的这些消息

第三步 完整的消息转发
- （void）forwardInvocation:(Nsinvocation *)invocation
如果转发已经带到这一步的话  那么唯一能做的就是启用完整的消息转发机制  首先要创建NSInvocation 对象 把与尚未处理的那条消息有关的全部细节都封于其中 此对象包含了选择子 目标 以及参数 在出发NSInvocation对象时 “消息派发系统”将亲自出马 把消息指派给目标对象
## 第13条：用"方法调配技术"调试"黑盒方法"
method swizzle 这个被誉为ios的黑魔法 但是本书中只是简单了介绍下。并没有指出其中的一些细节 比如一个类的方法 被多次hook。被hook的方法是父类的 此时怎么hook？这些可以看我的之前的一个文章里面都有详细的介绍。传送门[OC方法交换swizzle详细介绍](https://github.com/jiangchao829/IOS-entry-to-give-up/wiki/OC方法交换swizzle详细介绍)

