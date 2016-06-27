# JVM之GC机制
* GC是垃圾回收（Gabage Collection）的缩写，用于回收内存中已不再使用的内存区域，整理内存空间，Java程序不需要应用本身手动进行GC，JVM虚拟机自动进行垃圾回收。了解GC机制首先需要了知晓JVM内存模型（重点为堆）的结构和内存分配策略。

* 堆的分代模型

堆的分代模型是现代JVM堆的主流模型（Hotspot等）
![堆的分代模式](https://github.com/dsqin/learn-road/blob/master/jvm_memory_heap2.png)

1.Eden区： 内存分配的优先区域，大多数对象均在此区域进行内存分配

2.Survior区：两个大小相同的区域，用于存放Eden区垃圾回收后存活的对象，始终保持一个Survior区是空的

3.Old区：用于存放Survior区超过一定年代的对象

* 堆内存分配原则

1. 优先从Eden区进行分配
2. 大对象和长期存活的对象直接进入老年代

> 大对象的大小限制可以通过参数：-XX:PretenureSizeThreshold设置

* GC过程

示例图：
![gc过程示例图](https://github.com/dsqin/learn-road/blob/master/jvm_gc_peroid.png)

1. 对象优先在Eden区进行分配（大对象除外）
2. 如果Eden区空间不足，进行young gc
3. 如果Survior from区已满，将进行一次gc，将from区的对象根据年代，一部分复制至Survior to区，一部分复制至Old区，并将From区清空；from区和to区交换职责
4. 如果步骤3中的Old区空间不足，则进行一次full gc，整理Old区的对象

> young gc的步骤为：将Eden区存活的对象复制至Survior From区，清空Eden区

> full gc的步骤为：将Old区的对象按照引用进行清理

* JVM GC优化

1.年轻代选择

响应时间优先的应用：设置尽可能的大，直到系统达到最低的响应时间 
吞吐量优先的应用：设置尽可能的大，因对响应时间要求低，对于硬件较强的应用可选择并行GC策略

2.年老代的选择

响应时间优先的应用:年老代使用并发收集器,所以其大小需要小心设置,一般要考虑并发会话率和会话持续时间等一些参数.如果堆设置小了,可以会造成内存碎 片,高回收频率以及应用暂停而使用传统的标记清除方式;如果堆大了,则需要较长的收集时间.最优化的方案,一般需要参考以下数据获得:
并发垃圾收集信息、持久代并发收集次数、传统GC信息、花在年轻代和年老代回收上的时间比例。

吞吐量优先的应用:一般吞吐量优先的应用都有一个很大的年轻代和一个较小的年老代.原因是,这样可以尽可能回收掉大部分短期对象,减少中期的对象,而年老代尽存放长期存活对象.
较小堆引起的碎片问题


> Serial”是一个单线程、stop-the-world、使用复制算法的收集器。

> “ParNew” 是一个多线程、stop-the-world、使用复制算法的收集器。和”Parallel Scavenge”不同，它可以和”CMS”收集器一起使用。比如说，”ParNew”做了同步需要，以便它能在CMS的并发阶段继续运行。

> “Parallel Scavenge” 是一个多线程、stop-the-world、复制算法的收集器。

> “Serial Old”是一个单线程 、stop-the-world、使用标记-清除-压缩的收集器。

> “CMS”是一个并发、短暂停的收集器。

> “Parallel Old”是多线程、使用压缩算法的收集器。

> UseSerialGC 是”Serial”+”Serial Old”

> UseParNewGC 是”ParNew”+”Serial Old”

> UseConcMarkSweepGC 是”ParNew”+”CMS”+”Serial Old”。大多数时候是使用”CMS”来手机老年代，当并发模式失败的时候使用”Serial Old”

> UseParallelGC 是”Parallel Scavenge”+”Serial Old”

> “CMS”是一个并发、短暂停的收集器。

> UseParallelOldGC 是”Parallel Scavenge”+”Parallel Old”