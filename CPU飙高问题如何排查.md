1. 通过`top` 命令获取进程 `pid`

```js
top
```

2. 获取线程信息
使用 top -Hp <pid> 命令查看各个线程占用cpu的情况

```js
top -Hp <pid>
```

记录下占用cpu较高的线程id
![image](https://github.com/user-attachments/assets/fb39da2e-bfab-4199-a384-32a0e9e8aba9)

3. 转换线程id 为16进制
使用 printf 命令将线程id 19664转换为十六进制，结果为0x4cd0

```shell
printf "%x\n" <线程id>
```

4. 获取线程堆栈
使用jstack命令获取进程的线程对战信息


```shell
#得到线程堆栈信息中4cd0这个线程所在行的后面10行，从堆栈中可以发现导致cpu飙高的调用方法
jstack 19663|grep -A 10 4cd0
```

![image](https://github.com/user-attachments/assets/b5db8046-356d-4f77-a160-e91a21c4c734)

5. 代码分析
根据堆栈信息，查看相关的Java代码，一下是一些可能导致CPU飙高的实力

示例1. 死循环

```java
while(true){
    // 耗cpu操作
}
```

示例2. 频繁的垃圾回收

```java
List<Object>list = new ArrayList<>();
while(true){
    list.add(new Object(());
    if(list.size()>10000){
        list.clear();
    }
}

```
示例3. 不当的线程同步

```java
public class BadSync{
    private static final Object lock1 = new Object();

    private static final Object lock2 = new Object();
    
    public static void method1(){
        synchronized(lock1){
            synchronized(lock2){
                // operation
            }
        }
    }

    public static void method1(){
        synchronized(lock2){
            synchronized(lock1){
                // operation
            }
        }
    }
}

```

示例4: 密级的计算操作

```java
public long fibonacci(long n){
    if(n<=1){
        return n;
    }
    return fibonacci(n-1) + fibonacci(n-2);
}

//调用
long result = fibonacci(100);
```

6. 使用性能分析工具
可以使用诸如Arthas, JProfile等Java性能分析工具进行更深入的分析

7. 查看GC日志
如果怀疑是GC问题，可以查看GC日志
jstat -gcutil <pid> 1000

8. 检查系统资源
使用vmstat, iostat等命令检查系统资源使用情况， 排除是否为系统资源问题
