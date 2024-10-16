在Java中，发生了OutOfMemoryError(OOM) 不一定会导致整个JVM退出，是否退出取决于发生OOM错误的线程和错误的处理逻辑。这是一个复杂的问题，具体行为会因应用程序实现方式、错误发生的情景以及错误处理策略而异。

#### 情况分析

1. 主线程中未处理的OOM
* 如果在主线程中发生OOM且没有捕获，JVM通常会终止程序并退出，这是因为JVM中没有其他存货的非守护线程来保持程序运行。

2. 子线程中未处理的OOM
* 在非主线程中，如果OOM发生且没有被捕获，该线程会停止执行，但是如果其他非守护线程仍在运行，JVM不会退出。

3. 捕获并处理OOM
* 如果在代码中捕获并且正常处理了OOM错误，JVM则可以继续执行其余的程序代码。合适的错误处理可能包括释放内存资源或者提示用户进行适当的操作。

#### 示例代码
```java
public class OOMExample{
    public static void main(String[]args)throws InterruptedException{
        Thread thread1 = new Thread(() ->{
            try{
                oomMethod();
            }catch(OutOfMemoryError e){
                //handled oom in thread, jvm will not exit.
            }
        });

        Thread thread2 = new Thread(() -{
            oomMethod();//子线程不做处理
        });
        thread1.start();
        Thread.sleep(3000);
        thread2.start();
        Thread.sleep(3000);
        try{
            oomMethod();
        }catch(OutOfMemoryError e){
            // Handled OOM in main, JVM will continue;
        }
        oomMethod();//主线程中没有处理OOM，JVM会退出
       
    }

    public static void oomMethod(){
    int a [] = new int[Integer.MAX_VALUE];//分配过大的数组，触发OOM

    }
}
```