# Lecture 1：线程启动与 Runnable 任务

## Learning Objectives

- 判断一段代码由哪条线程执行。
- 用子类、匿名内部类和 Lambda 表达任务，区分任务复用与线程复用。

## Prerequisites

熟悉方法调用、继承、接口及 Lambda 表达式。

## 1. 从一条执行路径开始

**线程（Thread）** 是进程中独立调度的一条执行路径。启动 Java 程序时，主线程进入 `main`。主线程依次调用两个耗时方法时，第一个方法返回后，第二个才会开始。若把其中一项放到新线程，主线程就能继续向下执行。

```java
/**
 * 1、让子类继承Thread线程类。
 */
public class MyThread extends Thread{
    // 2、必须重写Thread类的run方法
    @Override
    public void run() {
        // 描述线程的执行任务。
        for (int i = 1; i <= 5; i++) {
            System.out.println("子线程MyThread输出：" + i);
        }
    }
}
```

```java
// main方法是由一条默认的主线程负责执行。
    public static void main(String[] args) {

        // 创建MyThread线程类的对象代表一个线程
        Thread t = new MyThread();
        // 启动线程（自动执行run方法的）
        t.start();  // main线程 t线程

        for (int i = 1; i <= 5; i++) {
            System.out.println("主线程main输出：" + i);
        }
    }

```
让类继承`Thread`类，重写`run`方法。main方法（主线程里）创建子线程，通过`start()`方法启动子线程此时（多核）CPU会并发处理不同线程。直接调用子线程的`run`方法仍会按顺序执行主线程不同方法

### 1.1 同一个 run 方法由谁执行

```java
public class Launch {
    static class Reporter extends Thread {
        Reporter() { super("report"); }

        @Override public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Reporter worker = new Reporter();
        worker.run();
        worker.start();
        worker.join();
        System.out.println("done");
    }
}
```

直接调用 `run()` 时，主线程进入这个普通方法。`start()` 启动新线程，由新线程执行 `run()`。`join()` 让主线程等到它结束。在标准命令行启动下，三行输出依次为 `main`、`report`、`done`。

| 操作 | 执行效果 | 能否重复 |
|---|---|---|
| `new Reporter()` | 构造对象 | 可以构造多个对象 |
| `worker.run()` | 当前调用者执行方法体 | 可以调用多次 |
| `worker.start()` | 增加一条独立执行路径 | 每个线程对象只能成功启动一次 |

**易错点** 同一个对象即使已经结束，再次 `start()` 也会抛出 `IllegalThreadStateException`。如果把 `join()` 移走，`done` 和 `report` 的先后就没有保证。连续几次看到相同顺序也很正常。

## 2. 把任务交给线程

让类实现**Runnable接口** 重写`run`方法。实现它的类还可以继承其他父类。`Thread(Runnable target, String name)` 把任务和执行它的线程联系起来。再创建Thread对象通过`start()`方法启动线程。

```java
public class MyRunnable implements Runnable{
    // 2、重写runnable的run方法
    @Override
    public void run() {
        // 线程要执行的任务。
        for (int i = 1; i <= 5; i++) {
            System.out.println("子线程输出 ===》" + i);
        }
    }
}


public class ThreadTest2 {
    public static void main(String[] args) {
        // 3、创建任务对象。
        Runnable target = new MyRunnable();
        // 4、把任务对象交给一个线程对象处理。
        //  public Thread(Runnable target)
        new Thread(target).start();

        for (int i = 1; i <= 5; i++) {
            System.out.println("主线程main输出 ===》" + i);
        }
    }
}
```
Runnable/普通类无法运行`start`方法，需要创建thread对象。输出结果为:

```text
主线程main输出 ===》1
主线程main输出 ===》2
子线程输出 ===》1
主线程main输出 ===》3
主线程main输出 ===》4
子线程输出 ===》2
子线程输出 ===》3
主线程main输出 ===》5
子线程输出 ===》4
子线程输出 ===》5
```
此方法也可用匿名内部类方法：

```java
 // 简化形式1：
        new Thread(new Runnable() {
            @Override
            public void run() {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("子线程2输出：" + i);
                }
            }
        }).start();

        // 简化形式2：
        new Thread(() -> {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("子线程3输出：" + i);
                }
        }).start();

        for (int i = 1; i <= 5; i++) {
            System.out.println("主线程main输出：" + i);
        }
```

### 2.1 两个线程拿到同一个任务对象

把 `named` 分别传给两个新线程，两个线程有各自的方法调用栈，却都能访问这个任务对象的字段。`run()` 内的局部计数器各有一份。若把计数器改成任务的实例字段，两个线程就会读写同一个值，需要重新考虑同步。 


## 此章可对应DOTE4260 Process Analysis概念：   

| Operations Management | 多线程 / 计算机系统 |
|---|---|
| Worker（工人） | Thread（线程） |
| Machine（机器） | CPU 核心（可类比） |
| Job（订单） | Task（任务） |
| Waiting Line（等待队列） | BlockingQueue（阻塞队列） |
| Work in Process（在制品） | 系统中尚未完成的任务 |
| Processing Time（加工时间） | 任务处理时间 |
| Throughput（吞吐量） | 单位时间完成的任务数 |
| Bottleneck（瓶颈） | 限制系统吞吐量的资源 |
| Capacity（产能） | 系统最大可持续处理能力 |
| Utilization（利用率） | CPU、线程池等资源利用率 |
