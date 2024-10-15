当Java应用程序遇到OOM(OutOfMemoryError) 错误时，通常意味着程序超出了可用的内存容量，这可能由于内存泄漏或者配置不足导致，下面是详细的排查过程和示例，帮助诊断和解决这种问题

#### 排查步骤
**1. 确认OOM错误类型**
首先，需要明确是哪种OOM

   * java.lang.OutOfMemoryError: Java heap space: 堆内存不足。
   * java.lang.OutOfMemoryError: Metaspace: 元空间不足(jdk8+)。
   * java.lang.OutOfMemoryError: GC overhead limit exceeded: GC时间过长。

**2. 收集诊断信息**

  * Error 日志， 找到OOM发生时的日志片段
  * Heap dump, 获取堆转储文件(可以使用 -XX:+HeapDumpOnOutOfMemoryError)来自动生成
  * GC 日志: 启用GC日志以分析垃圾回收活动

**示例参数**

```js
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath:/path/to/dump -Xlog:gc*:file=gc.log:time
```

**3. 分析Heap Dump**

使用工具分析堆转储文件，找出内存泄漏的来源或者占用空间最多的对象
**工具** ： Eclipse Memory Analyzer(MAT)

**分析步骤：**
1. 加载Heap Dump: 使用MAT 打开生成的转储堆文件
2. 查找大对象：使用MAT的"Histogram" 视图查看占用内存最大的对象类型
3. 查找泄漏一点：使用"Leak Suspects Report" 功能自动分析可能的内存泄漏点

**示例分析**
通过MAT发现`java.util.ArrayList` 实例占用了大量的内存，并继续深入查看应用路径


**4. 分析和识别问题代码**

检查代码中可能导致OOM的地方
1. 大对象集合： 导致内存占用过大的大型集合(如List, Map)
2. 长生命周期对象: 一些不必要的对象拥有比预期更长的生命周期

常用问题场景
1. 缓存未清理： 使用自定义缓缓存，没有合适的过期或者清理机制
2. 无限增长的数据结构：例如无限的请求数据存在集合中

**5. 优化代码和配置**

**解决方法**
1. 优化数据结构: 使用合适的数据结构和集合类
2. 清理长生命周期对象：确保不再需要的对象能够被GC及时回收
3. 调整JVM参数，如果应用确实需要更多内存，适当调整堆的大小

**示例代码修复**
假设源代码存在问题

```java
List<String> largeList = new ArrayList<>();
public void processData(List<String>data){
    largeList.addAll(data);//增长无限制
}
```

修复后
```java
private static final int MAX_SIZE = 10000;
public void processData(List<String>data){
    if(largeList.size + data.size() > MAX_SIZE){
        largeList.clear();//  清理或者采取措施避免无限增长
    }
    largeList.addAll(data);
}
```

**配置调优**

适当增加堆大小以适应应用的需要(如果合理)

```js
-Xmx4g -Xms2g
```

**示例全面讲解**
场景：一个Java web 应用程序在高负载测试中抛出 `java.lang.OutOfMemoryError: Java heap space`

**步骤回顾**
1. 调整JVM参数以捕捉OOM：

```js
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath:/path/to/dump -Xlog:gc*:file=gc.log:time
```

2. 收集Heap Dump 在OOM发生时的转储文件
3. 使用MAT分析
   * 打开堆转储， 查看Histogram， 发现Session对象占用了大量的内存
   * 通过Dominator Tree 分析，发现Session没有及时失效

4. 问题识别：
   * 应用存在session 管理模块，问争取释放过期的session
   * 永不过期的session导致内存耗尽

5. 代码优化
   * 实现Session超时机制
   * 在每次请求后，或者固定的时间间隔清理过期的session



