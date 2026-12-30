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

**Runnable接口** 用 `void run()` 描述一件事。实现它的类还可以继承其他父类。`Thread(Runnable target, String name)` 把任务和执行它的线程联系起来。

```java
class Labels {
    static class PrintLabel implements Runnable {
        @Override public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }
    public static void main(String[] args) {
        Runnable named = new PrintLabel();
        Runnable anonymous = new Runnable() {
            @Override public void run() { System.out.println("B"); }
        };
        Runnable shortForm = () -> System.out.println("C");

        new Thread(named, "A").start();
        new Thread(anonymous).start();
        new Thread(shortForm).start();
    }
}
```

三个任务各执行一次，A、B、C 的输出顺序由调度决定。匿名内部类就地给出实现，Lambda 借助目标类型补全方法签名。需要保存构造参数或在多处复用逻辑时，可以像 `PrintLabel` 一样单独定义类。

### 2.1 两个线程拿到同一个任务对象

把 `named` 分别传给两个新线程，两个线程有各自的方法调用栈，却都能访问这个任务对象的字段。`run()` 内的局部计数器各有一份。若把计数器改成任务的实例字段，两个线程就会读写同一个值，需要重新考虑同步。
