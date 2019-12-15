##  Objective-C高级编程 全名是 Objective-C高级编程 iOS与OS X多线程和内存管理
本书书名的最上面写着一句话。这句很有意思：苹果源代码不会告诉你的(^_^)
## 本书只有三个知识点
第一章：自动引用计数

第二章：Blocks

第三章：Grand Central Dispatch

## 第一章：自动引用计数
### 内存管理/引用计数
ios内存管理的方式：

自己生成的对象，自己所持有

非自己生成的对象，自己也可以持有

不再需要自己持有的对象时释放

非自己持有的对象无法释放

### GNUstep 中alloc/retain/release/dealloc的实现
在Objective-C的对象中存有引用计数这一整数值

调用alloc或是retain方法后 引用计数加1

调用release后，引用计数减1

引用计数值为0时，调用dealloc方法废弃对象

### 苹果 内存管理和引用计数的实现
+alloc -> +allocWithZone -> class_creatInstance -> calloc

retainCount/retin/release 都调用了__CFDoExtensionREefOperation函数 

__CFDoExtensionREefOperation函数 是Core Foundation框架下的 所以是开源的 他方法内部实现如下：

首先取得对象相应的散列表 然后swict（op）函数按照retainCount/retin/release操作进行分发 调用不同的函数

Core Foundation：

retain_count -> CFBasicHashGetCountOfKey(table ,obj)

retain -> CFBasicHashAddValue(table ,obj)

release -> CFBasicHashRemoveValue(table ,obj)

apple：

retainCount -> __CFDoExtensionREefOperation(OPERATION_retainCount,self)

retain ->  __CFDoExtensionREefOperation(OPERATION_retain,self)

release ->  __CFDoExtensionREefOperation(OPERATION_relase,self)

可以看出apple就是调用了Core Foundation的方法

### 区别
GNNstep将引用计数保存在对象占用内存块头部的变量中，而苹果则是保存在引用计数表的记录中，GNUstep的实现看起来既简单又高效，而苹果的实现必然有它的好处

### 通过内存块头部管理的引用计数的好处：

少量代码即可完成

能够统一管理引用计数内存块与对象用内存块

### 通过引用计数表管理引用计数的好处

对象内存块的分配无需考虑与对象内存块头部

引用计数表各记录中存有内存块地址，可从各个记录追溯到各对象的内存块

第二条的这一特性在调试时很重要，即使出现故障导致对象占用的内存块损坏，但是只要引用计数表没有被破坏，就能确认各内存块的位置

另外利用工具检测内存泄漏时，引用计数表的各记录有助于检测各对象持有者是否存在

### autorelease
autorelease就是自动释放 看上去很像ARC，但是他实际更类似于C语言中的自动变量（局部变量）的特性

C语言的自动变量： 程序执行时 若某自动变量超出其作用域 该自动变量将被自动废弃

autorelaase的具体使用方法如下：

1 生成并持有NSAuoreleasePool对象

2调用已分配对象的autorelease实例方法

3 废弃NSAuoreleasePool对象

在Cocoa框架中 主线程的runloop对NSAuoreleasePool对象进行生成，持有和废弃处理 

但是当处理大量图片的时候 可以手动加一个@AuoreleasePool 原因很简单 自己想去吧哈哈

### autorelease的实现
GNUstep的实现：

[obj autorelease] -> [NSAutorereleasePoll addObject:self] ->此方法中获取最内侧的NSAutoreleasePool对象 并将其加入数组中

最后调用 [pool drain] 向pool的数组中的每一个对象调用一次release实例方法

苹果的实现：

objc_autoreleasePoolPush() -> [ojb autorelease] -> objc_autoreleasePoolPop

苹果pool的实现方式和GNUstep在存储pool的对象时 不太一样 据我所知 苹果用的双向链表加哨兵思想来处理的 而GNUstep是用NSMutableArray实现

### ARC规则
实际上‘引用计数内存管理’的本质部分在ARC中并没有变化。就想‘自动引用计数’这个名称表示的那样。ARC只是自动的帮助我们处理“引用计数”的相关部分

### 多有权操作符
__strong修饰符

表示对对象的‘强引用’ 持有强引用的变量在超出其作用域时被废弃，随着引用的实效，引用的对象会随之释放。ARC默认修饰符为__strong

__weak修饰符

看起来__strong修饰符编译器可以完美的进行内存管理，但是遗憾的是__strong会发生‘循环引用’的问题。__weak可以避免循环引用，因为他不会强引用对象

__unsafe_unretained修饰符


如其名，是不安全的所有权修饰符 。__unsafe_unretained 修饰符的变量不属于编译器的内存管理对象 与weak相同的是都不会持有对象，不同的是
weak会释放时会置为nil __unsafe_unretained不会 所以不安全
 
__autoreleasing修饰符

RAC中不能直接使用__autoreleasing修饰符 也不能用NSAutorelasePool类 只能用@autoreleaspoolP{} 替代

注意⚠️：编译器检查方法名字以alloc/new/copy/mutableCopy开头的方法 不会将对象注册到autorelasespool中 

注意⚠️：访问weak修饰符的变量时必须注册到autorelasepool中 原因防止访问时对象被释放 

## ARC规则
1 不能使用retain/release/reteinCount/autorelease

2 不能使用NSAllocateObject/NSzdeallocateObject

3 须遵守内存管理的方法命名规则

4 不要显示调用dealloc

5 使用@autoreleasepool代替NSAutoreleasePool

6 不能使用区域（NSZone）

7 对象变量不能作为C语言结构体（struct/union）的成员

8 显示转换“id”和“void *”

### 1 不能使用retain/release/reteinCount/autorelease
ARC中无效且无法使用这几个方法

### 2 不能使用NSAllocateObject/NSzdeallocateObject
一般都是[NSobject alloc] 生成并持有对象 如GNUstep实现 它通过NSAllocateObject函数来生成和持有对象的 同reatin一样 被禁止使用
### 3 须遵守内存管理的方法命名规则
用于生成对象并持有的方法必须遵循alloc new copy mutablCopy  init开始的方法更严格 该方法必须是实例方法且必须返回对象
### 4 不要显示调用dealloc
编译不过
### 5 使用@autoreleasepool代替NSAutoreleasePool
NSAutoreleasePool会编译不过
### 6 不能使用区域（NSZone）
不管ARC是否有效 NSzone 在现在的运行系统（OBJC2）的环境下已被单纯的忽略
### 7 对象变量不能作为C语言结构体（struct/union）的成员
C语言的规约上没有方法来管理结构体成员的生存周期，因为ARC把内存管理分配给编译器，所以编译器必须知道并管理对象的生命周期

如果非要将对象加入到结构体成员中 可强制转换为void* 或是__unsafe_unretained修饰符

### 8 显示转换“id”和“void *”
在MRC下 将id转化为void* 并不会出问题 并且 将void*变量赋值给id变量 调用其实例方法 运行时也不会有问题

但在ARC下 编译会错误 要进行特定的转换 如果单纯的赋值 则可以使用“__bridge” 

但是其安全性和赋值给__unsafe_unretained修饰符相近 甚至会更低 如果管理时不注意赋值对象的所有者 就会因悬垂指针而导致程序崩溃

__bridge 还有另外两种转换 ”__bridge_retained“和”__bridge_transfer“转换

”__bridge_retained“会使变量处于持有状态 造成对象不会被废弃

”__bridge_transfer“ 被转换的对象在该变量被赋值给转换目标后随之释放

”__bridge_retained“与retained类似 ，”__bridge_transfer“与release相似 

因此必须恰当的使用CFBridgingReatin/CFBRIDGINGRelease或者__bridge_retained/__bridge_transfer转换  要高度重视内存是否被释放的问题

## 属性
属性声明的属性                所有权修饰符
assign                      __unsafe_unretained

copy                        __strong修饰符（但是赋值的是被复制的对象）

reatin                      __strong修饰符

strong                      __strong修饰符

__unsafe_unretained         __unsafe_unretained修饰符

weak                        __weak修饰符

## ARC的实现

### __strong修饰符
id __strong obj = [[NSObject alloc] init] -> 

1: id obj = objc_msgSend(NSObject,@selector(alloc)) 2: objc_msgSend(obj,@selector(init)) 3 objc_release(obj)

例外：id __strong obj = [NSMutableArray array] -> 

1: id obj = objc_msgSend(NSMutableArray,@selector(array)) 2: objc_retainAutoreleaseReturnValue(obj) 3 objc_release(obj)

objc_retainAutoreleaseReturnValue 和 objc_releaseAutoreleaseReturnValue成对出现

objc_retainAutoreleaseReturnValue 与autorelease的不同： 前者会检查函数调用方的执行命令 如果成对出现 则不将对象注册到autoreleasepool中 

### __weak修饰符
id __weak obj = obj1 -> 

1:id obj1 2:objc_initWeak(&obj1,obj) 3: objc_desroyWeak(&obj1) 

obj1 = 0；-> objc_storeWeak(&obj1,0)

objc_storeWeak函数把第二个参数的赋值对象的地址作为键值 将第一参数附有weak修饰变量的地址注册到weak表中  如果第二个参数为0 则把变量的地址从weak表中移除 由于一个对象可以同时赋值给多个weak属性 所以一个键值 可注册多个变量的地址 （其实我理解的就是这个对象的地址 是key 因为这个对象在内存中的地址是唯一的  然后value就是数组 数组里面是waek指针的指针 二级指针才能保证将一级指针的value置为nil）

### __weak修饰符是怎么释放的？

1 objc_release

2 因为引用计数为0才执行dealloc

3 objc_rootDealloc 

4 object_Dispose 

5 objc_destructInstance 

6 objc_clear_deallocating 

对象再会最后调用objc_clear_deallocating 此方法做了以下操作：

1 从weak表中获取废弃对象的地址作为键值的记录

2 将包含在记录中的所有富有__weak修饰符变量的地址 赋值为nil（注意 这是二级指针）

3 从weak表中删除记录

4 从引用计数表中删除废弃对象的地址为键值的记录

所以大量的weak指针会消耗cpu 尽量少使用

### __weak修饰符 与autoreleasepool的关系
__weak修饰符会加入到autoreleasepool中延迟释放 在autoreleasepool释放前 可以放心使用 但是 大量的使用的话的 注册到autoreleasepool的对象大大的增加 因此使用weak变量时 最好先赋值给strong休息符的变量后再使用 （如果不是strogn修饰的话 你使用一次weak属性就会添加一次 如果用strong修饰的话 就只会加入一次）

### __autoreleasing修饰符

将对象赋值给__autoreleasing修饰符的变量等同于ARC无效时调用对象的autorelease方法 
