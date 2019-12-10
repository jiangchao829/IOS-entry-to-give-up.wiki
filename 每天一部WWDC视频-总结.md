# 9102年已经剩了不到1个月了 给自己定个小目标 坚持每天(或者2天)看一部WWDC视频  
# 2019-12-10

今天看的app后台执行任务的改进[Advances in App Background Execution](https://developer.apple.com/videos/play/wwdc2019/707/)
## 什么是后台执行？
简单的说 就是app不在前台执行时运行我们的代码
## 后台执行的三个关键因素
电源 性能 隐私
### 电源
因为后台的task也会消耗电源  (此次的改进 1:当你的后台task完成调用系统api 告知apple我完成了我的task apple会将你的app挂起 减少耗电2:将一些不是实时的task 放到了晚上用户休息充电的时候执行task)
### 性能
apple希望用户的尽可能流畅的运行 当一个app在前台运行时 后台可能有多个app在运行 后台运行的app有设置智能cpu和内存限制 如果超过的话 你的app被杀死的概率增大 （我想这一点很可能是ios13刚出来的时候 后台被频繁杀死的原因吧）
### 隐私
用户很关心自己的隐私数据 在前台的app他们看得到访问到的信息 但是不太会注意app后台的时候访问的数据 所以apple限制了api访问到数据信息

## api 变化
### Background Task Completion 
应用程序在被挂起之前有更多的时间在后台运行
### VoIP push notifications
推送可以增加VoIPPushes类型
### Background Pushes
一种新的推送push 类似于之前的静默推送 （我估计区别就是这个会上通知栏 视频里没有具体说）
### Discretionary Background URL Session
设置超时时间
config.timeoutIntervalForResource = 24 * 60 * 60
config.timeoutIntervalForRequest = 60
设置开始执行时间
task.earliestBeginDate =Date(timeIntervalSinceNow: 2 * 60 * 60）
告诉apple这个文件预计多大
task.countOfBytesClientExpectsToSend = 160
task.countOfBytesClientExpectsToReceive = 4096
##  New BackgroundTasks Framework
### Background Processing Tasks
就是可以将你的后台任务放到晚上用户不使用手机的时候执行 此时不会监控你对cpu的使用率 
### Background App Refresh Task
apple会记录用户打开你的app的时间习惯 然后在这个时间点之前允许你提前拉取数据
##  New BackgroundTasks Framework 工作原理
### BGTaskScheduler
BGTaskScheduler是系统的智能 和动态的活动调度枢纽 它监听着系统情况（包括电量 app 的使用 网络的连通性等）
你可以创建多个task 塞给BGTaskScheduler 然后BGTaskScheduler 会在合适的时机执行你的task 执行完成之后给你回调 当你处理完成回调后必须要调用 setTaskCompleted 然后挂起app
最后演示一个demo 并且告诉你怎么在控制台用命令来调试你的 BackgroundTasks （演讲人说具体的命令Google 一下就好^_^）