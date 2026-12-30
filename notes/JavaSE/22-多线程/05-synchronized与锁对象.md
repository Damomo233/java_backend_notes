# Lecture 5：synchronized 与锁对象

## Learning Objectives

- 给同一份共享状态选择稳定的锁对象。
- 判断实例同步方法、静态同步方法与同步代码块何时互斥。

## Prerequisites

能识别共享字段，理解 `this` 与 `static` 的区别。

## 1. 锁对象决定谁需要排队

**临界区（Critical Section）** 是需要互斥执行的代码。`synchronized` 是 Java 中用于实现线程同步的关键字，可以通过它给代码块或方法加锁。this 对应的是同步锁，也被称为监视器锁（Monitor Lock）。快捷键：选中临界区所需代码，ctrl + alt + t, 选择synchronized即可快速上锁。

```java
synchronized (this) {
    // 临界区：需要保证线程安全的代码
}
```

进入 `synchronized (同步锁)` 之前，线程先取得该对象的监视器锁。其他试图取得同一把锁的线程要等待。正常返回或因异常离开代码块时，JVM 自动释放这次获得的锁。

### 1.1 把一次支取封装成一个操作

```java
public class Wallet {
    private int balance = 100;

    boolean draw(int amount) {
        if (amount <= 0) throw new IllegalArgumentException();
        synchronized (this) {
            if (amount > balance) return false;
            balance -= amount;
            return true;
        }
    }

    synchronized int remaining() { return balance; }

    public static void main(String[] args) throws InterruptedException {
        Wallet w = new Wallet();
        Runnable request = () -> System.out.println(w.draw(80));
        Thread a = new Thread(request), b = new Thread(request);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(w.remaining());
    }
}
```

金额是否合法只依赖参数，可以提前检查。余额是否足够取决于其他线程的操作，要在锁内判断。第一个进入的线程把余额改成 20，第二个取得同一把锁后能看见这个变化，只能返回 `false`。

**输出顺序** 两次请求各有一次 `true` 和 `false`，最后一行是 `20`。打印发生在 `draw` 返回之后，打印顺序未必等于扣款顺序。

## 2. 锁对象使用规范

| 写法 | 锁对象 | 
|---|---|
| `synchronized (this)` | 实例同步方法 | 
| `synchronized (类名.class)`, 如`Wallet.class` | 静态同步方法 | 

实例同步方法相当于用 `synchronized (this)` 包住整个方法体。静态同步方法使用声明该方法的类对象。若共享的是全局计数，给每个实例各加一把锁会让不同实例同时改写计数。

### 2.1 两种看似加锁的错误

- 每次进入方法都写 `synchronized (new Object())`，各次调用拿到不同对象，无法互斥。
- 多个账户共用一把全局锁，无关线程也会受到影响，本例中独立账户之间也必须排队。如果操作只涉及单个账户，可以让每个账户拥有自己的锁。

### 2.2 所有访问都要遵守同一约定

普通方法仍可以在别的线程持锁时运行。若增加一个无同步的 `setBalance`，它就能绕开保护。可以用 `private final Object guard = new Object()` 隔离外部干扰，此时包括查询在内的所有相关方法都要改用 `guard`。

临界区要覆盖完整的业务条件与更新。与共享数据无关的格式转换、慢速输出可以移到锁外。需要记录当时的余额时，先在锁内取快照。        


## 3. 同步方法
同步方法就是给方法加一个修饰词`synchronized`，其隐含同步代码块的方法，使得每次只能一个线程进入，执行完毕以后自动解锁，其他线程才可以进来执行。

```java
// 小明 小红线程同时过来的
    // 同步方法
    public synchronized void drawMoney(double money) {
        // 先搞清楚是谁来取钱？
        String name = Thread.currentThread().getName();
        // 1、判断余额是否足够
        if(this.money >= money){
            System.out.println(name + "来取钱" + money + "成功！");
            this.money -= money;
            System.out.println(name + "来取钱后，余额剩余：" + this.money);
        }else {
            System.out.println(name + "来取钱：余额不足~");
        }
    }
```

### 同步代码块 vs 同步方法
- 范围上：同步代码块锁的范围更小(需要处理的临界区代码少，性能更好)，同步方法锁的范围更大。
- 可读性：同步方法更好。因此用的更多。