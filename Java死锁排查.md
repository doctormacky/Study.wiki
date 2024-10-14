详细排查过程

**1. 识别死锁现象**

通常来说，所表现为应用挂起，不响应用户请求，或者CPU使用率下降

**2. 收集线程转储**

当应用出现不响应时，使用下面的方法搜集java线程转储(Thread Dump)

1. JVM命令： linux或者mac 上使用 `jstack`, 在windows使用`Ctrl+Break`
```js
jstack -l <pid> > threaddump.txt
```

2. IDE支持：使用Eclipse或者IntelliJ的调试功能来生成线程转储

**3. 分析线程转储**

从生成的线程转储中寻找"deadlock" 相关信息，Java会在发现死锁时显示类似如下的信息

```js
Found one Java-level deadlock
========================
"Thread-1":
waiting to lock monitor 0x000000000f8cba48  xxxxxx which is held by "Thread2"

"Thread-2"
waiting to lock monitor 0x000000000f8cba58 xxxxxx, which is held by "Thread1"

Java stack information for the threads listed above:
at com.example.MyClass.methodA

```

3. 使用调试工具
使用调试工具如Eclipse的线程调试功能，进一步定位死锁位置

4. 优化和验证

解决方案
A. 锁排序： 确保所有线程以相同的顺序申请锁
B. 使用Lock 接口： 用显示锁代替内置同步

```java
private final Lock lock1 = new ReentrantLock();
private final Lock lock2 = new ReentrantLock();

public void methodA(){

  lock1.lock();
  try{
      lock2.lock();
      try{
           xxxxx// operation
      }finally{
           lock2.unlock();
      }
  }finally{
      lock1.unlock();
  }
}

```

