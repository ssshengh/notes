# 技术笔记

在 Obsidian 中打开仓库根目录，进入[笔记目录](./笔记目录.base)即可按文件夹浏览、查看最近编辑的笔记或查找待补的图片。新建的 Markdown 笔记会自动出现在目录中。

[欢迎](./欢迎.md) · [创建链接与同步笔记](./创建链接.md)

## Android

- **Jetpack Compose**　[Compose 简介](./android/Jetpack/Compose%20简介.md) · [Compose 状态](./android/Jetpack/状态.md) · [MaterialTheme](./android/Jetpack/组件/MaterialTheme.md) · [Compose 原理](./android/Jetpack/Compose%20原理.md) · [Compose 动画入门](./android/Jetpack/动画/Compose动画入门.md)（待写）
- **组件**　[生命周期组件基础](./android/lifecyle/基础.md) · [Lifecycle 与 ViewModel](./android/Jetpack/Lifecycle%26ViewModel.md) · [Android 依赖注入](./android/Jetpack/依赖注入.md) · [Fragment](./android/UI/Fragement.md) · [Android 权限申请](./android/permissions/基础.md)
- **Kotlin**　[泛型](./android/Kotlin/泛型.md) · [反射](./android/Kotlin/反射.md) · [委托模式与 by](./android/Kotlin/委托模式与%20by.md) · [Kotlin 编译器](./android/Kotlin/Kotlin编译器相关文档.md)
- **协程与 Flow**　[Kotlin 异步](./android/异步/kotlin%20异步.md) · [Coroutine 进阶手册](./android/异步/Coroutine%20进阶手册.md) · [Flow](./android/异步/Flow.md) · [Flow 进阶手册](./android/异步/Flow%20进阶手册.md)
- **RxJava**　[RxJava 简介](./android/RxJava/简介.md) · [RxJava 设计模式及心智模型](./android/RxJava/设计模式及心智模型.md) · [RxJava 使用场景](./android/RxJava/一些场景.md)
- **架构**　[MVI](./android/架构/MVI.md) · [MvRx](./android/架构/MvRx.md) · [MvRx 简介与示例](./android/架构/MvRx/简介及使用例子.md) · [MvRx 心智模型](./android/架构/MvRx/MvRx心智模型.md)
- **视图与交互**　[视图加载与 inflate](./android/UI/视图inflate.md) · [View 三过程](./android/UI/View三过程.md) · [触摸事件与嵌套滚动](./android/触摸事件/Touch事件概述.md) · [RecyclerView 使用及渲染原理](./android/UI/List%20相关/RecyclerView使用及渲染原理.md) · [LinearLayout 的坑](./android/UI/LinerLayout%20的坑.md) · [TextView 相关问题](./android/UI/TextView相关.md)
- **绘制与动画**　[渲染线程](./android/UI/渲染线程写法.md) · [Glide 原理](./android/UI/图片相关/Glide%20原理.md) · [圆角](./android/UI/圆角.md) · [自定义带边框圆角布局](./android/UI/一个带边框的自定义圆角%20Layout%20实现.md) · [Android 动画入门](./android/UI/Android动画入门.md) · [动画示例](./android/UI/动画小%20case.md)
- **构建与跨语言调用**　[Gradle 基础](./android/gradle/基础知识.md) · [Gradle 插件](./android/gradle/插件.md) · [Gradle Transform](./android/gradle/transform.md) · [Android 中使用 Rust 库](./android/Android中使用Rust库/基础.md)
- **性能与面试**　[Perfetto](./android/profile/工具.md) · [稳定触发 GC](./android/profile/稳定触发%20GC.md) · [面试参考](./android/八股文/参考文件.md) · [多进程通信](./android/八股文/多进程通信.md)（待写） · [Android 知识指导（PDF）](./android/八股文/Android知识指导.pdf)

## Rust

- **语言与内存**　[Rust 内存布局](./rust/language/Rust%20内存布局.md) · [底层抽象结构](./rust/language/较为底层的抽象结构.md) · [手动操作内存时的指针选取](./rust/language/手动操作内存时的指针选取.md) · [零拷贝](./rust/language/零拷贝.md) · [魔法参数系统](./rust/language/魔法参数系统.md)
- **并发基础**　[缓存与内存顺序](./rust/并发数据结构/基础知识.md) · [内存模型与屏障](./rust/并发数据结构/附录.md) · [守护线程](./rust/并发数据结构/damen线程.md)
- **并发数据结构**　[BackOff](./rust/并发数据结构/BackOff.md) · [SeqLock](./rust/并发数据结构/SeqLock.md) · [工作窃取队列](./rust/并发数据结构/work_steal_queue.md) · [信号量](./rust/并发数据结构/信号量.md)
- **异步**　[无栈协程（PDF）](./rust/异步/无栈协程.pdf) · [异步代码里的阻塞](./rust/异步/异步代码里的阻塞.md) · [异步任务取消](./rust/异步/cancel.md)

## OpenGL

- **图形管线**　[OpenGL 简介](./OpenGL/基础/1.简介.md) · [初次接触 OpenGL](./OpenGL/基础/2.初次接触%20OpenGL.md) · [图形管道](./OpenGL/基础/3.图形管道.md) · [GLSL 与 VBO](./OpenGL/基础/4.GLSL及更多属性的VBO.md) · [纹理](./OpenGL/基础/5.纹理.md)
- **移动端**　[OpenGL ES 2.0 简介](./OpenGL/基础/OpenGL%20ES2.0/简介.md) · [OpenGL ES 参考文档](./OpenGL/基础/OpenGL%20ES2.0/参考文档.md)

## 后端

- **JVM**　[用 Rust 实现 JVM](./后端/JVM/readme.md) · [解析 class 文件](./后端/JVM/解析class文件.md) · [用 nom 解析 class 文件](./后端/JVM/使用nom解析.class文件.md) · [ASM](./后端/JVM/ASM.md) · [ASM（旧稿）](./后端/JVM/ASM（旧稿）.md)
- **Spring**　[IoC 简介](./后端/spring/ioc/ioc简介.md) · [IoC 使用](./后端/spring/ioc/ioc使用.md) · [BeanName 生成原理](./后端/spring/ioc/BeanName生成原理.md) · [Bean 作用域](./后端/spring/ioc/Bean作用域.md) · [条件注解](./后端/spring/ioc/条件注解.md) · [切面与动态数据源](./后端/spring/切面及动态设置数据源/切面.md)
- **Redis**　[Redis 基本使用](./redis/使用.md) · [简单动态字符串 SDS](./redis/data_structure/sds.md) · [Redis 字典](./redis/dict/数据结构.md)（待写）
- **草稿**　[未命名](./后端/Untitled.md)

## 网络与稳定性

- **RTC**　[RTC 基础](./RTC/RTC基础.md) · [TLS](./RTC/TLS.md) · [QUIC 协议](./RTC/Quci%20协议.md)
- **Android 稳定性**　[ANR 触发原理](./稳定性/基础/Anr%20触发原理.md) · [Native Crash 入门](./稳定性/基础/NativeCrash%20入门.md)

## 算法与随笔

- **动态规划**　[动态规划的五个问题](./算法%204/DP/DP%20五问题.md) · [基础路径问题](./算法%204/DP/路径DP/基础路径问题.md)
- **随笔**　[允许奇迹发生](./一些想法/允许奇迹发生.md) · [杂记](./杂记.md)
