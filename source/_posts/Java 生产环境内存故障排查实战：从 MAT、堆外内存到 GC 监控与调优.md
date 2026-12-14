---
title: Java 生产环境内存故障排查实战：从 MAT、堆外内存到 GC 监控与调优
date: 2026-12-15 01:00:00
categories: 
  - JVM
tags: 
  - JVM排障
  - 性能优化
cover: /images/api-integration-architecture-cover.webp
description: 本文旨在通过实际案例，帮助开发者理解 Java 生产环境中的内存故障排查方法，包括 MAT、堆外内存、GC 监控与调优。
keywords: [JVM, 性能优化, 问题排查]
toc: true
toc_number: true
comments: true
copyright: true
---
## 一、前言
在 Java 生产环境中，内存问题往往比想象中复杂。

有时候，Java Heap 使用率持续上涨，Full GC 频繁发生，最终导致服务响应变慢；有时候，Java Heap 看起来一切正常，但进程 RSS 却不断增长，最终触发容器 OOM；还有一些场景，GC 频率明显增加，P99 延迟也随之上升，但真正的问题可能并不在 GC，而是业务代码产生了大量短生命周期对象。

这些问题有一个共同特点：**单独观察某一个指标，很难准确判断故障根因。**

例如：

+ Heap Used 增长，不一定意味着内存泄漏。
+ RSS 增长，不一定意味着 Java 堆内存增长。
+ Full GC 后内存没有明显下降，不一定就是内存泄漏。
+ YGC 频率增加，不一定需要立即调整年轻代大小。
+ GC 暂停时间增加，也不一定是业务 P99 上升的直接原因。

本文结合《深入浅出 Java 虚拟机》第13、14、15篇的学习内容，以及一次模拟生产故障排查演练，梳理一套可以迁移到实际项目中的 JVM 内存故障排查方法。

整个排查过程遵循一个原则：

**先观察现象，再建立假设，通过证据缩小范围，最后定位到具体代码和资源生命周期。**

需要说明的是，文中的综合故障属于模拟案例，数据和排查结果均为教学演练，不代表真实生产事故。

---

## 二、MAT：从对象引用关系寻找内存问题
当 Java Heap 出现异常时，Heap Dump 是分析对象存活情况的重要证据。

但拿到 Heap Dump 后，应该从哪里开始？

MAT（Memory Analyzer Tool）提供了几个非常重要的分析视角。

### 2.1 Shallow Heap 与 Retained Heap
Shallow Heap 表示对象自身占用的堆内存，不包含它引用的其他对象。

Retained Heap 则关注对象图中的支配关系。

假设存在如下对象引用：

```latex
GC Roots
   |
   v
  Map
   |
   v
ConnectionContext
   |
   v
 List
   |
   v
 ByteBuf
```

如果 Map 支配了 ConnectionContext 以及后续对象，那么 Map 的 Retained Heap 就可能非常大。

例如：

| 对象 | Shallow Heap | Retained Heap |
| --- | ---: | ---: |
| Map | 8MB | 1.2GB |
| ConnectionContext | 1KB | 100MB |
| List | 2KB | 80MB |


这意味着 Map 自身虽然只占用 8MB，但它可能通过引用关系支配大量其他对象。

这里需要特别注意：

Retained Heap 不是对象自身大小，也不是执行 remove 或 clear 后必然能够释放的精确内存承诺。它反映的是对象图中的支配关系，实际回收还要考虑其他 GC Roots 引用路径。

### 2.2 MAT 三个核心功能
**Histogram：**

按照类统计对象数量和内存占用。

适合回答：

+ 哪些类的对象数量异常？
+ 哪些对象占用空间较大？
+ 是否存在某类对象数量持续增长？

**Dominator Tree：**

按照支配关系分析对象。

适合回答：

+ 哪个对象间接持有大量内存？
+ 哪个对象的 Retained Heap 最大？
+ 哪个容器可能成为大量对象无法回收的原因？

**Path to GC Roots：**

分析对象为什么仍然存活。

适合回答：

+ 对象被谁引用？
+ 为什么业务已经结束，对象仍然无法回收？
+ 是否存在静态集合、线程变量或长生命周期对象持有短生命周期对象的问题？

### 2.3 一个典型的对象泄漏案例
假设 MAT 分析发现：

```latex
GC Roots
   |
   v
static ConcurrentHashMap
   |
   v
ConnectionContext
   |
   v
List<ByteBuf>
   |
   v
DirectByteBuf
```

进一步检查发现：

+ Connection 已经关闭 30 分钟。
+ ConnectionContext 仍然存在于静态 Map 中。
+ ByteBuf 的引用计数仍然大于 0。

这时可以怀疑连接关闭后，业务上下文没有被及时清理，导致 ByteBuf 等资源仍然被持有。

但不能仅凭 refCnt > 0 就直接判定泄漏。

还需要确认：

1. 连接关闭时是否应该释放 ByteBuf？
2. 是否存在其他合法的 retain 引用？
3. 是否存在对应的 release 操作？
4. ConnectionContext 是否仍然承担其他业务职责？

最终应该结合对象引用链、Netty 引用计数以及业务生命周期判断。

### 2.4 一个重要认知：找到支配对象，不等于找到业务根因
假设 Map 的 Shallow Heap 只有 8MB，Retained Heap 却达到 1.2GB。

我们可以优先调查 Map 为什么持有这些对象，但真正需要修复的可能是：

+ 连接关闭时没有执行清理。
+ 缓存没有过期机制。
+ 业务状态没有正确转换。
+ 异常流程绕过了资源释放逻辑。

MAT 帮助我们找到对象之间的引用关系，真正的业务根因还需要回到代码中确认。

---

## 三、堆外内存：为什么 Heap 稳定，RSS 仍然增长？
这是生产环境中非常容易误判的一类问题。

先区分两个概念：

**Java Heap Used：** Java 堆中已使用的内存。

**RSS（Resident Set Size）：** 当前进程实际驻留在物理内存中的页面大小。

一个 Java 进程的 RSS 不仅包括 Java Heap，还可能包含：

+ Direct Memory。
+ Metaspace。
+ Java 线程栈。
+ JIT Code Cache。
+ JNI 分配的 Native Memory。
+ 第三方 Native 库分配的内存。
+ JVM 和 Native 内存分配器自身的内存。

因此：

```latex
Heap Used 稳定
    +
RSS 持续增长
    =
需要调查 Java Heap 以外的内存来源
```

### 3.1 BufferPoolMXBean：观察 Direct Memory
可以通过 BufferPoolMXBean 观察 JVM 暴露的 direct、mapped BufferPool 信息。

重点关注：

+ MemoryUsed
+ TotalCapacity
+ Count

例如：

```java
ManagementFactory.getPlatformMXBeans(
    BufferPoolMXBean.class
).forEach(pool -> {
    System.out.println("Name: " + pool.getName());
    System.out.println("MemoryUsed: " + pool.getMemoryUsed());
    System.out.println("TotalCapacity: " + pool.getTotalCapacity());
});
```

需要注意：Netty 等框架可能通过自己的 PooledByteBufAllocator 管理 Native 内存，不能假设 JVM 的 direct BufferPool 已经覆盖所有相关分配。

### 3.2 NMT：观察 JVM Native Memory
Native Memory Tracking（NMT）需要在 JVM 启动时开启：

```bash
-XX:NativeMemoryTracking=detail
```

常用命令：

```bash
jcmd <pid> VM.native_memory summary
```

```bash
jcmd <pid> VM.native_memory detail
```

```bash
jcmd <pid> VM.native_memory baseline
```

```bash
jcmd <pid> VM.native_memory summary.diff
```

其中 baseline 和 summary.diff 可以帮助我们比较一段时间内 Native Memory 的变化。

但 NMT 有一个重要边界：

**它主要追踪 JVM 自身能够识别和管理的 Native 内存分配，不保证覆盖第三方 JNI 库直接调用 malloc() 的全部内存。**

所以 NMT 稳定，并不能证明进程没有 Native 内存泄漏。

另外，NMT 本身也有一定性能开销，生产环境需要结合实际情况决定是否开启。

### 3.3 pmap 与 smaps：从操作系统视角观察进程内存
当 RSS 增长而 NMT 无法解释时，可以进一步观察进程内存映射。

```bash
pmap -x <pid>
```

或者：

```bash
cat /proc/<pid>/smaps_rollup
```

重点观察：

+ 匿名内存区域是否持续增长。
+ 文件映射是否发生变化。
+ RSS 和 PSS 的变化。
+ 不同内存区域的驻留情况。

这一步的价值在于：从操作系统视角补充 JVM 自身监控无法解释的内存信息。

---

## 四、区分 Native 内存泄漏与分配器缓存
这里有一个非常重要的知识点。

Native 内存被释放，不意味着 RSS 一定会立即下降。

很多 Native 内存分配器会保留已经释放的内存，以便后续请求直接复用，减少频繁向操作系统申请和释放内存的开销。

因此需要区分：

1. 应用仍然持有的内存。
2. 已经释放、但由分配器缓存的内存。
3. 分配器向操作系统申请并保留的内存。
4. 最终驻留在物理内存中的页面。

不同分配器的指标定义不同，不能简单认为：

```latex
Allocator Reserved - Application Allocated
```

就等于实际 RSS 中的空闲缓存。

### 4.1 如何判断？
假设出现以下情况：

+ Heap 基本稳定。
+ Direct BufferPool 基本稳定。
+ NMT 增长不明显。
+ RSS 持续增长。

这时可以调查 Native allocator 的统计信息。

如果发现 Application allocated 持续增加，而 free cache 没有同步增加，说明应用当前仍然持有大量分配内存，值得继续调查资源生命周期。

如果应用分配量已经下降，但 allocator reserved 仍然维持高位，同时 RSS 不再持续增长，则可能是分配器保留内存用于复用。

这两种情况不能混为一谈。

**内存没有归还操作系统，不等于内存泄漏。**

判断是否泄漏，需要确认内存是否仍然被应用持有，以及它是否已经超过合理的业务生命周期。

---

## 五、GC 监控与调优：不要看到 YGC 增加就急于调整参数
第15篇最重要的启发是：GC 调优不能只看 GC 次数。

需要把以下指标放在同一时间轴上分析：

+ Allocation Rate。
+ YGC 频率。
+ Young GC Pause。
+ Full GC 次数和暂停时间。
+ GC 后存活对象大小。
+ Old Gen 使用量。
+ CPU 使用率。
+ QPS。
+ P95、P99。

### 5.1 Allocation Rate 上升意味着什么？
假设：

| 指标 | 正常状态 | 异常状态 |
| --- | ---: | ---: |
| Allocation Rate | 200MB/s | 1GB/s |
| YGC 后堆占用 | 600MB | 600MB |
| Old Gen | 稳定 | 稳定 |
| YGC 频率 | 较低 | 明显增加 |


这组数据有一个重要特征：

**对象分配速率明显上升，但 GC 后存活对象规模基本稳定。**

这说明新增分配的对象中，有相当一部分是短生命周期对象。

此时应该优先调查应用对象分配行为，而不是立即认定老年代空间不足。

### 5.2 年轻代空间不足，垃圾对象一定会晋升吗？
不一定。

假设年轻代中存在：

+ A：已经不可达的短生命周期对象。
+ B：仍然存活的临时对象。
+ C：长期存活的对象。

Young GC 时：

+ A 会被回收。
+ B 可能继续留在 Survivor，也可能因年龄等条件晋升。
+ C 可能已经处于老年代，也可能晋升。

真正可能增加老年代压力的是存活对象晋升，而不是垃圾对象直接进入老年代。

所以，年轻代空间不足主要意味着更频繁的回收以及可能增加的晋升压力，但不能简单理解为垃圾对象会进入老年代。

### 5.3 G1 年轻代调优需要注意什么？
如果可以增加最大堆，并且容器内存、机器物理内存都有足够余量，可以考虑增加堆空间。

如果不能增加最大堆，可以评估年轻代容量是否合理。

但 G1 会根据暂停时间目标和收集器策略动态调整年轻代大小。

年轻代越大，不一定越好。

它可能降低 Young GC 频率，但也可能增加单次回收的工作量和暂停时间。

所以调优应该建立在实际数据之上，而不是看到 YGC 频率增加就直接修改参数。

---

## 六、从 JVM 指标回到应用代码：定位对象分配热点
这部分是本次学习中最值得迁移到实际 Java 后端工作的内容。

假设出现：

+ Allocation Rate 从 200MB/s 增长到 1GB/s。
+ QPS 没有明显变化。
+ 请求体大小没有明显变化。
+ 接口调用比例没有明显变化。

那么就需要考虑：

**是不是单次请求创建了更多对象？**

可以使用下面的公式进行初步估算：

```latex
单请求平均分配量 ≈ Allocation Rate / QPS
```

如果 QPS 不变，而 Allocation Rate 增加，单请求平均分配量就可能增加。

### 6.1 通过 Arthas 缩小可疑范围
在生产环境只能使用 Arthas 的约束下，可以从方法调用、耗时和调用链入手。

观察方法调用情况：

```bash
monitor -c 5 com.example.OrderService createOrder
```

观察内部调用链：

```bash
trace com.example.OrderService createOrder
```

观察方法入参和返回值：

```bash
watch com.example.OrderService createOrder '{params,returnObj}' -x 2
```

需要明确：

+ monitor 可以观察方法调用次数和耗时。
+ trace 可以帮助定位调用链和耗时分布。
+ watch 可以观察方法参数和返回结果。

但这些命令不能直接提供方法级对象分配字节数。

因此，不能因为某个方法耗时高，就认定它是分配热点。

Arthas 的作用是帮助我们缩小调查范围，最终还需要结合代码审查和业务调用频率判断。

生产使用时应控制采样、输出量和观察时间，避免额外性能开销及敏感数据泄露。

### 6.2 一个对象分配热点示例
假设存在以下代码：

```java
public List<OrderDTO> convert(List<Order> orders) {
    List<OrderDTO> result = new ArrayList<>();

    for (Order order : orders) {
        OrderDTO dto = new OrderDTO();
        dto.setItems(new ArrayList<>());
        dto.setName(new String(order.getName()));
        result.add(dto);
    }

    return result;
}
```

假设：

+ 每次请求处理 1000 个订单。
+ 接口 QPS 为 800。

每次请求至少创建：

+ 1000 个 OrderDTO。
+ 1000 个 ArrayList。
+ 1000 个 String。

每秒约创建：

```latex
1000 × 3 × 800 = 2400000 个对象
```

也就是每秒约 240 万个对象。

这还没有考虑 ArrayList 扩容、其他业务对象以及底层数组分配。

其中：

```java
dto.setName(new String(order.getName()));
```

如果只是引用已有字符串，通常没有必要额外创建一个 String 对象。

可以改成：

```java
dto.setName(order.getName());
```

这样能够减少不必要的对象分配。

当然，前提是业务语义允许共享这个不可变 String 对象。

---

## 七、修复后如何证明优化有效？
定位到对象分配热点之后，不能只看修改后的代码，还需要通过实验验证。

建议在相同负载条件下进行优化前后对比。

### 7.1 JVM 指标
| 指标 | 验证目标 |
| --- | --- |
| Allocation Rate | 单位时间对象分配量是否下降 |
| YGC 频率 | 年轻代回收压力是否减轻 |
| GC Pause | GC 暂停是否改善 |
| GC 后存活量 | 对象存活特征是否改变 |
| CPU | 分配和 GC 带来的 CPU 消耗是否下降 |


### 7.2 业务指标
| 指标 | 验证目标 |
| --- | --- |
| QPS | 确保压测负载一致 |
| Avg RT | 平均响应时间是否改善 |
| P90/P95/P99 | 尾延迟是否改善 |
| 错误率 | 是否引入功能问题 |


### 7.3 实验条件
优化前后应该尽量保持：

1. 相同机器规格和 JVM 参数。
2. 相同业务数据和请求分布。
3. 相同并发模型和 QPS。
4. 相同压测持续时间。
5. JVM 预热完成后再采集数据。

还可以计算：

```latex
单请求平均分配量 = Allocation Rate / QPS
```

这样能够更直接地验证代码优化是否降低了单请求内存分配。

---

## 八、综合模拟案例：从 RSS 增长定位 JNI Native 内存泄漏
前面的知识点分别解决了对象引用、堆外内存和 GC 调优问题。

下面通过一次模拟故障演练，将这些知识串联起来。

### 8.1 故障现象
某交易平台订单查询服务：

| 项目 | 配置 |
| --- | --- |
| JDK | 11 |
| GC | G1 |
| 最大堆 | 8GB |
| CPU | 8核 |
| 容器内存限制 | 12GB |
| 实例数量 | 4 |


运行约 6 小时后出现：

+ P99 从 80ms 上升到 450ms。
+ RSS 从 5GB 增长到 10.5GB。
+ Heap Used 在 3GB～4GB 之间波动。
+ 偶尔发生 Full GC。
+ 容器接近内存限制。

第一步没有直接调整 JVM 参数，而是先建立两个候选假设：

1. Java 堆内存中的对象持续累积。
2. 堆外或 Native 内存持续增长。

### 8.2 获取 NMT 和 Native allocator 数据
模拟监控结果：

| 指标 | 6小时前 | 当前 |
| --- | ---: | ---: |
| NMT Total committed | 4.1GB | 4.5GB |
| Application allocated | 800MB | 4.2GB |
| Allocator free cache | 300MB | 250MB |
| Allocator reserved | 1.2GB | 4.6GB |


可以看到：

+ NMT 增长相对有限。
+ Application allocated 增长明显。
+ Allocator free cache 没有同步增长。
+ Allocator reserved 持续增加。

这使得 Native 应用分配成为重点怀疑方向。

但此时仍不能证明泄漏，因为还没有找到具体分配者和资源生命周期问题。

### 8.3 检查 JNI 调用
进一步检查发现：

+ 服务加载了三个第三方 Native 动态库。
+ JNI 全局引用数量基本稳定。
+ 某个 Native 库的 malloc 调用量持续增加。
+ 对应 free 调用量明显低于分配调用量。

这里需要注意，JNI 全局引用稳定只能降低 Java 全局引用泄漏的可能性，不能排除 Native malloc 泄漏。

于是继续分析 Native 分配调用栈。

### 8.4 定位具体代码
模拟 Native 调用栈：

| 调用路径 | 累计分配量 | 当前未释放量 |
| --- | ---: | ---: |
| OrderNative.parse() | 3.1GB | 2.8GB |
| ImageNative.decode() | 600MB | 100MB |
| CryptoNative.encrypt() | 300MB | 20MB |


重点嫌疑落在 OrderNative.parse()。

对应代码：

```cpp
NativeOrder* parseOrder(const char* data) {
    NativeOrder* order =
        (NativeOrder*) malloc(sizeof(NativeOrder));

    order->items =
        (NativeItem*) malloc(sizeof(NativeItem) * 1000);

    parseItems(data, order->items);

    return order;
}
```

Java 侧：

```java
public Order parse(byte[] data) {
    long nativePtr = parseOrder(data);
    return convertToJavaObject(nativePtr);
}
```

进一步检查发现：

+ Native 代码申请了 NativeOrder。
+ 同时申请了 items 数组。
+ Java 侧将 Native 指针转换为 long。
+ 调用结束后没有释放 Native 资源。
+ 仓库中存在 releaseNativeOrder 方法，但没有被该调用链使用。

这时，资源生命周期问题已经非常明确。

### 8.5 修复方案
可以使用 AutoCloseable 封装 Native 资源：

```java
public final class NativeOrderHandle
        implements AutoCloseable {

    private long nativePtr;

    public NativeOrderHandle(long nativePtr) {
        this.nativePtr = nativePtr;
    }

    @Override
    public synchronized void close() {
        if (nativePtr != 0) {
            releaseNativeOrder(nativePtr);
            nativePtr = 0;
        }
    }

    private static native void releaseNativeOrder(long ptr);
}
```

使用：

```java
try (NativeOrderHandle handle =
         new NativeOrderHandle(parseOrder(data))) {

    return convertToJavaObject(handle);
}
```

这里只是资源管理设计示例，实际实现还必须保证：

+ Native 侧 release 同时释放 items 和 NativeOrder。
+ 指针所有权明确，不能重复释放。
+ 转换过程异常时仍然执行释放。
+ 不存在其他线程或对象继续使用已经释放的指针。
+ release 操作自身是安全的。

尤其要注意：如果 convertToJavaObject 仍然依赖 Native 指针，必须保证转换完成前不能释放资源。

### 8.6 修复后验证
模拟修复结果：

| 指标 | 修复前 | 修复后 |
| --- | ---: | ---: |
| Application allocated | 4.2GB | 800MB |
| Allocator reserved | 4.6GB | 4.6GB |
| RSS | 10.5GB | 8GB |


后续相同流量运行 6 小时，RSS 不再持续增长。

这里可以得出两个结论：

**第一，Native 内存泄漏得到了有效控制。**

Application allocated 明显下降，并且 RSS 不再持续增长，支持资源释放问题已经得到修复的判断。

**第二，RSS 没有完全回到初始值，并不代表修复失败。**

分配器可能继续保留已经释放的内存供后续请求复用。

如果 Application allocated 已经下降，RSS 趋于稳定，且分配器缓存处于合理范围，那么没有必要为了降低 RSS 数字而立即更换分配器。

只有当保留内存影响容器安全余量、复用效率或其他业务指标时，才应该进一步评估分配器参数或替换方案。

---

## 九、总结：一套可以迁移到生产环境的排障方法
通过这三篇文章和综合演练，可以将 JVM 内存排障整理成三个层次。

### 第一层：对象层
主要回答：Java Heap 中的对象为什么无法回收？

排查路径：

```latex
Heap Dump
   |
   v
Histogram
   |
   v
Dominator Tree
   |
   v
Path to GC Roots
   |
   v
业务生命周期分析
   |
   v
确认是否存在对象泄漏
```

### 第二层：进程层
主要回答：RSS 为什么增长？

排查路径：

```latex
Heap / RSS 对比
       |
       v
BufferPoolMXBean
       |
       v
NMT
       |
       v
pmap / smaps
       |
       v
Native allocator
       |
       v
JNI / Native 调用栈
       |
       v
确认资源分配与释放
```

### 第三层：时间与性能层
主要回答：内存分配和 GC 如何影响业务性能？

排查路径：

```latex
Allocation Rate
       |
       v
GC 频率与暂停
       |
       v
GC 后存活量
       |
       v
CPU / QPS / P99
       |
       v
应用对象分配行为
       |
       v
Arthas + 代码分析
       |
       v
同等负载优化验证
```

### 最后，记住五个排障原则
1. **不要根据单个指标下结论。** Heap、RSS、NMT、Direct Memory 的统计口径不同，必须结合分析。
2. **不要把对象数量多等同于内存泄漏。** 必须结合引用关系和业务生命周期。
3. **不要把分配器保留内存等同于内存泄漏。** 应用释放、分配器缓存和操作系统回收是不同层次。
4. **不要看到 GC 频繁就立即调参。** 先分析 Allocation Rate、GC 后存活量以及业务负载。
5. **不要只验证指标下降。** 还要验证资源生命周期、业务正确性、错误率和尾延迟。

我认为，真正掌握 JVM 故障排查，不是记住多少 JVM 参数或工具命令，而是建立一套能够迁移到陌生系统的证据推理能力。

当一个服务出现内存异常时，能够从进程指标出发，逐步定位到对象引用、Native 资源所有权，最终找到具体代码中的生命周期问题，这才是高级 Java 工程师应该具备的能力。

---

## 十、参考文章
1. [第13篇：工具进阶——如何利用 MAT 找到问题发生的根本原因](https://learn.lianglianglee.com/专栏/深入浅出%20Java%20虚拟机-完/13%20工具进阶：如何利用%20MAT%20找到问题发生的根本原因.md)
2. [第14篇：动手实践——让面试官刮目相看的堆外内存排查](https://learn.lianglianglee.com/专栏/深入浅出%20Java%20虚拟机-完/14%20动手实践：让面试官刮目相看的堆外内存排查.md)
3. [第15篇：预警与解决——深入浅出 GC 监控与调优](https://learn.lianglianglee.com/专栏/深入浅出%20Java%20虚拟机-完/15%20预警与解决：深入浅出%20GC%20监控与调优.md)

> 本文中的综合故障数据、代码排查过程及修复结果属于模拟教学案例。实际生产环境应结合具体 JDK、GC、Native allocator 和业务实现验证，不能直接将示例数据作为生产结论。
>
