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
## 第14条：理解"类对象"的用意
"类对象"也是对象 他也有isa指针 存放类的"元数据"比如类方法就存在其中 

每个实例都有一个指向Class的对象的指针，用来表明其类型，而这些Class对象则构成了类的集成结构

如果对象无法在编译期确定，那么就应该使用类型信息查询方法来探知

尽量使用类型信息查询方法确定对象类型，而不要直接比较类对象，因为某些对可能实现了消息转发功能
## 第15条 用前缀避免命名空间冲突
没有命名空间 是OC一直被吐槽的地方 还有没有范型 没有重写等 苹果默认以两个字母作为前缀 我们尽量不要使用两个 之前就发生过和apple爸爸一样的前缀而且后面也一样 只能自己改了^_^
## 第16条：提供："全能初始化方法"
 这个看习惯吧 不过最好这样写 少暴漏一些属性对外 可以使用适配器模式类解决
## 第17条 实现description方法
实现了这个方法对dubug调试的时候 打印类的属性时很方便
## 第18条 尽量使用不可变对象
设计类时 属性尽量时readOnly 如果想要改变的话 可以对外暴漏一些方法
## 第19条 使用清晰而协调的命名方式
由于没有命名空间 造成的后果就是OC的类名 属性名字 方法名字 让你觉得”又臭又长“

起名时遵从OC的命名规范 这样创建出来的接口更容易为开发者理解

方法名字言简意骇 从左至右读起来像个日常用语的句子不好

方法名里不要使用缩略后的类型名称

给方法起名时第一要务就是确保其风格和你自己的代码或工程相符
第20条：为私有方法加前缀
给私有方法的名称加上前缀 这样可以很容易的将其同公共方法区分开

不要单用一个下划线作为私有方法的前缀 因为这种做法是预留给apple用的
## 第21条 理解OC的错误类型
只有发生了可是程序崩溃的严重错误时 才使用异常

在错误不严重的情况下 可以指派delegate来处理错误 也可以吧错误信息放在NSError对象里 返回给调用者
## 第22条：理解NSCoying协议
若想自己的所写的对象具有拷贝功能 需实现NSCopying协议

如果自定义的对象分为可变和不可变版本 那么就要实现NSCopying和NSMUtableCopying协议

复制对象是需要决定采用浅拷贝还是深拷贝 一般情况下应该尽量执行浅拷贝

如果你所写的对象需要神拷贝 那么你可以考虑新增一个专门执行神拷贝的方法
## 第24条 将类的实现代码分散到便于管理的数个分类中
使用分类机制把类的实现代码划分称为容易管理的小块

将视为“私有”的方法归入名叫Private的分类中 以隐藏实现细节
## 第25条总是为第三方类的分类名称加前缀
总之就是因为OC中没有命名空间
## 第26条 勿在分类中生命属性
苹果默认不提供分类中添加属性 但是你可以通过objc_runtime_set和 objc_runtime_get 广联对象来实现
## 第27条 使用“class-continuation分类” 隐藏实现细节
如果某属性在主接口中声明为readonly 而类的内部又要设置方法修改此属性 那么就在“class-continuation分类”将其扩展改为 readwrite
## 第28条 通过协议提供匿名对象
这就是我们常用的deletage
## 第29条 理解引用计数
通过引用计数来管理内存 详细我会在其他的书籍阅读中解释
## 第30条 以ARC简化引用计数
RAC管理的方法就是 在合适的地方插入retain和release 

只负责管理OC对象 尤其注意coreFoundation的对象不归ARc管理 开发者必须适合调用CFRetain 或者CFRelease
## 第31条 在dealloc方法中只释放引用并移除监听
应做的就是释放指向其他对象的引用 取消原来订阅的KVO和nSNOtificationCenter等 不要执行异步操作
## 第32条 编写“异常安全代码”留意内存管理问题
捕获异常时 一定要注意将try块内创立的对象清理干净

默认情况下ARC不生成安全处理异常所需要的清理代码 开启编译标志后 可以生成这种代码 不过会导致app变大 而且会降低运行效率
## 第33条 以弱引用避免保留环
这就是常用来解决循环引用的一种方式
## 第34条 以“自动释放池块”降低内存峰值
其实就是在遍历的时候 如果遍历的对象占内存比较多 遍历次数很多的话 建议在遍历的循环中手动加一个自动释放池 比如遍历多个大图的数组
##第35条 用’僵尸对象‘调试内存管理问题
就是将xocde的僵尸对象开关打开 然后编译器会自动检测僵尸对象
## 第36条 不要使用retainCount
ARC下 retainCount方法纠正是废弃了 在ARC下使用该方法会导致编译报错
## 第37条 理解‘块’这一概念
block也是一个对象 有isa指针 有三种类型 里面descriptor结构体中 又包含了copy和dispose结构体 前者用于保留捕获的对象 后者则将之释放 

拷贝的是这些对象的指针变量 
## 第38条 为常用的块类型创建typedef
这种方式 使得block使用起来更加简单
## 第39条 用handle块降低代码分散程度 
用这个方式替代代理 
第40条 用块引用其所属对象时不要出现保留环
一种方式在合适的时机将block置为nil 还有一种方式就是 weak-strong-dance
## 第41条 多用派发队列 少用同步锁
派发队列可用来表述同步语意 这种做法要比使用NSLock对象更简单 

是用同步队列以及栅栏块 可以令同步行为更加高效
## 第42条 多用GCD 少用performSelector系列方法
performSelector ARC编译器无法插入适当的内存管理

performSelector系列方法处理的选择子太过局限了 选择子的返回值类型以及发送给方法的参数个数都受限制

如果想把任务放到另外一个线程上执行 最好不要用performSelector系列方法 而应该把任务封装到块里 然后用GCD处理
## 第43 条 掌握GCD以及操作队列的使用时机
取消某个操作

制定操作间的依赖关系

KVO监听NSOperation对象的属性

制定操作的优先级

重用NSOperation对象

如果要有这些需求的话 最好用NSOperation 
## 第44条 通过Dispatch Group机制 根据系统资源状况来执行任务
常用的就是 多个图片下载完成进行一系列的操作 fix：enter 和leave要一致
## 第45条 使用Dispatch_once来执行只需运行一次的线程安全代码
## 第46条 不要使用Dispatch_get_current_queue
如果往串行队列中重复添加任务会造成死锁 而此方法要是在主线程 参数还是主线程的话 就死活了 其他的串行队列也是如此
## 第47条 熟悉系统架构
作者的意思就是你不懂系统框架的原理的话 会很费劲 不光系统框架吧 不错的开源库也可以多读读
## 第48条 多用枚举块 少用for循环
遍历collection有四种方式 最基本的方法就是for循环，其次是NSEunmerator遍历法以及快速遍历发 最新最先进的方式是“块枚举法”

“块枚举法”本身就能通过GCD来并发执行遍历操作 无需另行编码实现 而采用其他遍历方式无法轻易实现这一点

若提前知道带遍历的collection含有何种对象 则应该修改块签名 指出对象的具体类型
## 第49条 对自定义的其内存管理语义的collection使用无缝侨界
就是使用CoreFoundation的对象的时候尽量通过无缝桥接技术
## 第50条 构建缓存时选用NSCache而非NSDictionary
NSCache可以提供优雅的自动删除功能 而且是“线程安全” 他与字典不同 不会拷贝键

可以给NSCache设置上限 用以限制缓存中的对象”总成本“但是不要把这个当成可靠的“硬限制”（hard limit） 他们仅对NScache起指导作用

将NSPurgeableData和NScache搭配使用 可实现自动清除数据的功能  也就是说NSPurgeableData对象所占内存被系统丢弃时 该对象自动也会从缓存中移除

如果缓存使用得当 那么应用程序的响应速度就能提高 只有那种“重新计算起来很费事的”数据 才值得放入缓存 比如那些需要从网络获取或者从资盘读取的数据

## 第51条 精简initialize与laod的实现代码
在加载阶段 如果实现了load方法 你们系统就会调用他 分类里也可以定义此方法 类的load方法要比分类先调用 与其他方法不同 laod方法不参与复写机制

首次使用某个类之前 系统会向其发送initialize消息 由于此方法遵守普通的复写规则 所以通常应该在里面判断当前要初始化的是那个类

laod和inittialize 方法都应该实现的精简一些 这有助于保持应用程序的响应能力 也能减少引入“依赖环“的几率

无法再编译期设定的全局变量 可以放在initialize方法里初始化

## 第52条 别忘了NSTimer会保留其目标对象
NSTimer对象会保留其目标 直到计时器本身失效为止 调用invalidate方法可令计时器失效 另外一次性的计时器再出发完成任务后也会失效

反复执行任务的计时器 很容易引入保留环 如果这种计时器的目标对象又保留了计时器本身 那肯定会导致保留环 这种环状保留关系 可能是直接发生的 也可能是通过对象里的其他对象简介发生的

可以扩充NSTimer的功能 用”块“来打破保留环 不过除非NSTimer将来在公共借口里提供此功能 否则必须创建分类 将相关实现代码加入其中
