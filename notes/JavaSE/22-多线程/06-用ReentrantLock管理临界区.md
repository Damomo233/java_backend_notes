# Lecture 6：用 ReentrantLock 管理临界区

## Learning Objectives

- 写出 `lock` 与 `unlock` 正确配对的结构。
- 区分锁忙、业务条件不满足和操作成功。

## Prerequisites

理解同步代码块、异常传播和 `finally` 的执行时机。

## 1. 显式锁的生命周期

**Lock** 是锁操作接口，**ReentrantLock** 是可重入的互斥锁。多个线程必须使用同一个锁实例。把它放在所保护对象的 `final` 字段中，可以避免中途替换。解锁需放在`finally`里。

```java
public class Account {
    private String cardId; // 卡号
    private double money; // 余额。
    // 创建了一个锁对象
    private final Lock lk = new ReentrantLock();

    public Account() {
    }

    public Account(String cardId, double money) {
        this.cardId = cardId;
        this.money = money;
    }

    // 小明 小红线程同时过来的
    public void drawMoney(double money) {
        // 先搞清楚是谁来取钱？
        String name = Thread.currentThread().getName();
        try {
            lk.lock(); // 加锁
            // 1、判断余额是否足够
            if(this.money >= money){
                System.out.println(name + "来取钱" + money + "成功！");
                this.money -= money;
                System.out.println(name + "来取钱后，余额剩余：" + this.money);
            }else {
                System.out.println(name + "来取钱：余额不足~");
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            lk.unlock(); // 解锁
        }
    }
}
```
返回路径都会经过 `finally`。try-catch中出现bug抛出异常时也会释放锁。

### 1.1 为什么获取锁放在 try 前面

`finally` 只负责释放本次成功获取的锁。尤其当获取动作可能因中断而失败时，若把获取动作放进同一个 `try`，失败后仍尝试释放，就可能抛出 `IllegalMonitorStateException`，掩盖原始问题。

## 2. 如果调用者不愿一直等

| 方法 | 竞争时的行为 |
|---|---|
| `lock()` | 等到获得锁 |
| `lockInterruptibly()` | 等待过程中允许响应中断 |
| `tryLock()` | 立即尝试，拿不到返回 `false` |
| `tryLock(50, TimeUnit.MILLISECONDS)` | 最多按指定时限尝试，允许中断 |

可以在 `Seats` 中增加一个立即返回的余量查询方法。

```java
java.util.OptionalInt tryRemaining() {
    if (!lock.tryLock()) return java.util.OptionalInt.empty();
    try {
        return java.util.OptionalInt.of(free);
    } finally {
        lock.unlock();
    }
}
```

空值表示这次未能取得锁，稍后可以重试。有值且为零才表示查询成功、余量为零。查询结果只能描述读取时刻，真正订座仍需在 `reserve` 内复查。

## 3. 可重入意味着什么

同一个线程已经持有锁时，还可以再次取得它。外层方法加锁后调用也会加锁的内层方法，持有次数依次经历 `0 → 1 → 2 → 1 → 0`。次数归零后，其他线程才有机会获得锁。

`synchronized` 同样支持重入，并自动释放监视器。需要限时、立即尝试或可中断等待时，显式锁提供了相应操作。`synchronized (lock)` 使用的是对象监视器，和 `lock.lock()` 使用的机制相互独立，不能混用来保护同一字段。
