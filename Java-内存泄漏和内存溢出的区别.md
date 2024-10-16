### 背景
内存泄漏和内存溢出是两个常见的内存问题，它们的性质和原因不同，但都可能对应用程序的性能和稳定性产生严重影响。

#### 内存泄漏

* 定义
> 内存泄漏指的是程序未能释放已经不再使用的对象或者资源，从而导致内存的浪费，在Java中，内存泄漏通常由于对象的引用没有被正确的清除，使得垃圾回收无法回收这些对象所占用的内存。

* 特点
> 不会立即导致程序崩溃，但会缓慢地消耗内存，最终可能导致内存不足。
> 在Java应用中，常常由于集合类中保留了不再使用的对象引用而产生。

**示例代码**

```java
import java.util.ArrayList;
import java.util.List;

public class TestMemory {

	public static void main(String[] args) {
		List<Object> list = new ArrayList<>();
		while(true) {
			Object obj = new Object();
			list.add(obj);
			
			//其它操作
			
			// 忘记下面的操作,导致JVM没办法去清理
			//list.clear();
			
		}
	}

}
```

#### 内存溢出

```java
public class TestMemory {

	public static void main(String[] args) {
		int [] a = new int[Integer.MAX_VALUE];// 尝试分配过大的数组
	}

}
```
在这个例子中，程序视图分配伊特巨大的数组，这通常会导致 `java.lang.OutOfMemoryError: Requested array size exceeds VM limit` 错误

#### 总结区别
**内存泄漏**是因为不再使用的对象无法被垃圾回收，持续消耗内存，引起资源浪费，但不一定立马回让程序崩溃。

**内存溢出**是程序视图使用超过可用最大内存资源，导致程序失败。




