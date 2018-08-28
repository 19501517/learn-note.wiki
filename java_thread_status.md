# java线程状态（非操作系统线程状态）
java线程状态分为六种，分别是NEW,RUNNABLE,BLOCKED,WAITING,TIME_WAITING和TERMINATED，六种状态可以从```Thread$State```类看到具体的描述信息，个人理解的各种状态解释如下：

### NEW
新建状态，源码中解释为Thread state for a thread which has not yet started，意思就是线程还没有进入运行的状态，也就是可以理解为，代码中刚把线程new好还没有调用run方法的时候的状态，但是此状态非操作系统线程状态的就绪状态。
### RUNNABLE
运行状态，源码的总结为Thread state for a runnable thread，即现在线程进入了可运行状态，但是值得注意的是，操作系统中线程的就绪状态和运行中状态，在java线程中均对应为RUNNABLE状态，也就是说，一个处于RUNNABLE状态的线程，它可能并未被操作系统真正在执行中，他可能由于时间片用完处于就绪状态。
### BLOCKED
阻塞状态，线程进入同步代码块或者同步方法的时候或者在同步代码块里面调用```Object.wait```，进入阻塞状态，获得锁之后会退出阻塞状态。
### WAITING
等待状态，线程调用了```Object.wait	```之类的等待方法会使线程进入等待状态，具体方法看下面状态图
### TIME_WAITING
超时等待状态，可以简单理解为带时间的WAITING状态，等待超过指定时间后，线程会重新进入运行。
### TERMINATED
终止状态，线程运行完毕。

## java线程状态切换状态图
![](image/java_thread_status/threadstatus1.png)