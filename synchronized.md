# Synchronized作用以及实现原理

## Synchronized基本原理

Synchronized是java提供的一个关键字，其作用是保证程序在执行的时候，有且只有一个线程同时在同步代码块里面执行。其实现的根本依据是JMM的先行发生原则中的管程锁定规则：一个unlock操作先行发生于后面对同一个锁的lock操作。

## Synchronized的三种实现方式

* 修饰静态方法代码及其字节码：

  ```java
  public static synchronized void test() {
      System.out.println("hello world");
  }
  ```

  ```java
    public static synchronized void test();
      descriptor: ()V
      flags: ACC_PUBLIC, ACC_STATIC, ACC_SYNCHRONIZED
      Code:
        stack=2, locals=0, args_size=0
           0: getstatic     #2                  
           3: ldc           #3                  
           5: invokevirtual #4                   
           8: return
        LineNumberTable:
          line 6: 0
          line 7: 8
  ```

* 修饰实例方法代码及其字节码：

  ``` java
  public synchronized void test() {
      System.out.println("hello world");
  }
  ```

  ```java
    public synchronized void test();
      descriptor: ()V
      flags: ACC_PUBLIC, ACC_SYNCHRONIZED
      Code:
        stack=2, locals=1, args_size=1
           0: getstatic     #2                  
           3: ldc           #3                  
           5: invokevirtual #4                 
           8: return
        LineNumberTable:
          line 6: 0
          line 7: 8
        LocalVariableTable:
          Start  Length  Slot  Name   Signature
              0       9     0  this   Lcom/TestSynchronized;
  ```

* 修饰代码块代码及其字节码：

  ```java
  public void test() {
      synchronized (this) {
          System.out.println("hello world");
      }
  }
  ```

  ```java
    public void test();
      descriptor: ()V
      flags: ACC_PUBLIC
      Code:
        stack=2, locals=3, args_size=1
           0: aload_0
           1: dup
           2: astore_1
           3: monitorenter
           4: getstatic     #2                 
           7: ldc           #3                  
           9: invokevirtual #4                  
          12: aload_1
          13: monitorexit
          14: goto          22
          17: astore_2
          18: aload_1
          19: monitorexit
          20: aload_2
          21: athrow
          22: return
  	.........
  ```

  可以明显看到三种字节码不同的是，修饰代码块方式生成的字节码很长，但是没有ACC_SYNCHRONIZED这个flag。修改方法生成的字节码很短，具有ACC_SYNCHRONIZED这个flag，但是没有monitorenter和monitorexit这两个指令。

  那我们可以猜想，synchronized在底层的实现，就是通过monitorenter和monitorexit这两个指令实现的，而方法同步虽然是通过另外的方式(flag)去实现的，但是其最终还是通过monitorenter和monitorexit这两个指令实现的。需要注意的是，一个monitorenter为什么会对应着两个monitorexit呢？这是因为如果代码没有显示有try-catch的时候，编译的时候会自动生成try-catch，然后在抛出异常之前，执行一次monitorexit，避免在运行同步代码块的时候发生异常而没有释放锁。

## Synchronized实现数据结构
* 对象头（Header）
  HotSpot虚拟机中，对象在内存中存储的布局可以分为三块区域：对象头（Header）、实例数据（Instance Data）和对齐填充（Padding）。

  synchronized用的锁是存在java对象头里面的，而java对象头由mark word、指向类的指针和数组长度（如果当前对象为数组）三种数据类型所组成，其结构图如下（图片来自《java并发编程的艺术》）：

  ![header](image/synchronized/header.png)

* mark word

* 监视器(ObjectMonitor)

## 锁类型、锁升级、锁粗化
### 锁类型
* 自旋锁
* 偏向所
* 轻量级锁
* 重量级锁

### 锁升级过程

### 锁粗化

## wait/notify的原理

## 为什么wait/notify要在synchronized里面