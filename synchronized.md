# Synchronized作用以及实现原理（待填充）

## Synchronized的三种实现方式
* 修饰静态方法
* 修饰实例方法
* 修饰代码块

## Synchronized实现原理
* 监视器(ObjectMonitor)
* 对象头
* mark word

## 锁类型以及锁升级
### 所类型
* 自旋锁
* 偏向所
* 轻量级锁
* 重量级锁

### 锁升级过程

## wait/notify的原理

## 为什么wait/notify要在synchronized里面