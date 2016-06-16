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

1. 年轻代选择