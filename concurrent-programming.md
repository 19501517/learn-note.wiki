# 并发编程问题及其解决方案，JMM概念及作用

### 并发编程问题
1. 现代多核cpu普遍存在多级高速缓存，L1和L2级别的缓存cpu之间不能共享，如果cpu1修改了属于自身的缓存没有及时写回主内存的话，cpu2则读不到最新的数据，导致数据的一致性问题。
2. 由于jvm指令重排、内存指令重排、cpu指令重排的情况，导致在程序的实际运行的顺序和编写程序时候定义的顺序不一致。如果重排的指令涉及到公共变量的读取或修改，那就会产生意料之外的情况，例如下面这个例子

```
private static int x = 0, y = 0;
private static int a = 0, b = 0;
public static void main(String[] args) {
   Thread t1 = new Thread(() ->{
        a = 1;
        x = b;
   });
   Thread t2 = new Thread(() ->{
        b = 1;
        y = a;
   });
   t1.start();
   t2.start();
}
```