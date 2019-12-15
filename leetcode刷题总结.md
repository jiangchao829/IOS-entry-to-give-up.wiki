[开始刷](https://leetcode-cn.com)

## 剑指offer
## 2019-12-15 首都图书馆

今天读了一点’剑指offer‘ 发现其中一个问题就是 如何设计一个Singleton模式

通常存在的问题就是 1多线程不安全 2多线程下工作效率不高

### 我发现ios的项目中单例模式用的也很多 但是仔细想想我们一般情况下的写的对吗

一般的写法 类的头文件中暴漏一个一个方法 + (instancetype)sharedInstance;  里面用gcd的once方法创建一个实例 这也是很多人写的并且是“一般情况下”也是可以的

那么问题来了。啥时候会出现非“一般情况” 我在读这里书中说要注意各种边界线的时候，我突然想起来之前工作中遇到的小插曲：

一个同事用网络库的时候 他”竟然“这样写：[[XXXNetwork alloc]init] 嗯 是的没错 我也不知道他为啥不使用单例 但是这也引发我的思考 你的单例模式写的并不好 因为不能避免一些“特殊情况”（sb(^_^)）的出现

### 那么真正的单例应该怎么写呢？

1:我们知道，在对象创建的时候，alloc 和 new 都会调用到 allocWithZone 方法，此时只需要重写 allocWithZone 方法即可。

2如果不慎调用了 copy 或 mutableCopy 方法就会导致程序运行崩溃，自定义的类，要实现 copy 就要默认实现 NSCopying 协议，同理实现 mutablecopy 就要实现 NSMutableCopying 协议。NSCopying 协议中有一个唯一的方法- (id)copyWithZone:(nullable NSZone *)zone; 需要实现，同样的，NSMutableCopying也有唯一一个方法- (id)mutableCopyWithZone:(nullable NSZone *)zone;需要实现



