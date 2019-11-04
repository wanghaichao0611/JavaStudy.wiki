# 多线程的基础知识和用法区别
1. 进程：进程是程序的一次执行的过程，是系统运行的基本单位。
1. 线程：与进程相似，但是线程比进程更小的执行单位。
1. java语言中实现多线程的方法有两种，一种是继承Java.lang包中的Thread类，另一个是用户自定定义的类中实现Runnable(callable有返回值)接口
1. 若直接适用Thread类，在类中this即指的是当前线程；若适用Runnable，要用Thread.currentThread()方法。
1. synchronized关键字的适用:同步语句或者同步方法。
1. 对于一个线程，基于对象调用wait()或notify()方法，该线程必须已经获得对象x的互斥锁，换句话说就是在同步代码块中使用.
1. join()方法限制当前线程继续往下执行直到结束后再往下执行。
1. sleep()和wait()的区别:都能使线程的阻塞，但是wait()放弃CPU的资源的同时交出了资源的控制权，而sleep()并不放弃CPU的资源占有，还有在同步代码块之间的区别。
1. run()方法不启动新的线程。strat()启动新的线程。public static void main(String[] args)的解析: static类加载时初始化，main(名字不一定是main)也是一个线程，所以执行新的线程的时候要使用start()方法.
1. Java有三种方法可以使正在运行的线程终止运行：①使用退出标志使线程正常退出②stop(),suspend(),resume(),过期的方法。③interrupt()终止线程.
1. yield()方法的作用是放弃当前CPU的资源，让其它任务去占用CPU时间，放弃的时间不确定，有可能甘冈放弃，马上又获得CPU时间片.
1.


