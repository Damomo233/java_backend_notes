# Lecture 2：Callable 与 FutureTask 的结果传递

## Learning Objectives

- 用 `Callable<V>` 描述带返回值的计算。
- 分清开始计算、等待结果、计算失败和等待被中断。

## Prerequisites

理解泛型、受检异常、`Runnable` 和 `Thread.start()`。

## 1. 返回值要交给谁

`Thread`/`Runnable.run()` 返回 `void`（无返回值）。主线程想取得后台计算的整数时，可以让 **Callable** 的 `call()` 返回整数，再由 **FutureTask** 保管计算结果或异常。`Callable`是泛型，需声明线程结束后要返回的数据类型。`FutureTask`同理。

```text
主线程构造 Callable<Integer>
         ↓ 包装
FutureTask<Integer> ──交给 Thread──→ run() 调用 call()
         ↑                               │
         └────────── 保存结果或异常 ←───────┘
主线程调用 get() 读取完成结果
```

`FutureTask` 同时实现了 `Runnable` 和 `Future` 的契约。前者让线程可以执行它，后者让调用者能查询状态和取结果。单独一个 `Callable` 不能直接传给要求 `Runnable` 的构造器。

## 2. 先启动两项计算，再合并

```java
import java.util.concurrent.*;

public class Totals {
    static FutureTask<Integer> subtotal(int from, int to) {
        Callable<Integer> job = () -> {
            int sum = 0;
            for (int i = from; i <= to; i++) sum += i;
            return sum;
        };
        return new FutureTask<>(job);
    }

    public static void main(String[] args) throws Exception {
        FutureTask<Integer> left = subtotal(1, 4);
        FutureTask<Integer> right = subtotal(5, 8);
        new Thread(left).start();
        new Thread(right).start();
        System.out.println(left.get() + right.get());
    }
}
```

左边累加出 10，右边累加出 26，主线程打印 `36`。每项计算使用独立的局部变量。即使右侧先算完，主线程仍按表达式顺序先取左侧结果。

**执行顺序** 如果把 `left.get()` 放到启动右侧之前，两个计算就无法重叠。若只构造任务、从未执行它，也无人取消它，无超时的 `get()` 会一直等下去。 


```mermaid
flowchart LR
    S("开始") --> A("Task A 5s")
    S --> B("Task B 2s")
    A --> C("汇总结果")
    B --> C
    C --> D("完成 5s")

    style A fill:#ffcccc,stroke:#e57373,stroke-width:2px,color:#000
```
- 假设：left 线程需要5秒完成，返回10。 right 线程需要2秒完成，返回26。

| 时间 | 主线程 main | 子线程 left | 子线程 right |
|---|---|---|---|
| 0s | 启动两个子线程 | 开始计算 | 开始计算 |
| 0s | 调用 `left.get()`，阻塞等待 | 计算中 | 计算中 |
| 2s | 仍然阻塞等待 | 计算中 | 完成，保存结果26 |
| 5s | `left.get()` 返回10 | 完成，保存结果10 | 已完成 |
| 5s | `right.get()` 直接返回26 | 已完成 | 已完成 |
| 5s | 输出36 | 已完成 | 已完成 |

- 假设 left 需要2秒，right 需要5秒。

| 时间 | 主线程 main | 子线程 left | 子线程 right |
|---|---|---|---|
| 0s | 调用 `left.get()`，阻塞等待 | 计算中 | 计算中 |
| 2s | 获得10，调用 `right.get()`，再次阻塞 | 已完成 | 计算中 |
| 5s | 获得26，输出36 | 已完成 | 已完成 |

## 3. get 的几种结局

| 情况 | 调用者看到什么 | 处理要点 |
|---|---|---|
| 正常完成 | 返回结果 | 再次读取同一结果不会重新计算 |
| `call()` 抛异常 | `ExecutionException` | 用 `getCause()` 检查原始异常 |
| 等待者被中断 | `InterruptedException` | 传给上层或恢复中断标记并结束等待 |
| 任务已取消 | `CancellationException` | 按取消处理 |
| 限时等待到期 | `TimeoutException` | 决定继续等待还是请求取消 |

`get(1, TimeUnit.SECONDS)` 限制本次等待时间。超时后任务仍可能在算。`cancel(true)` 会在允许时尝试中断执行线程，耗时计算也需要配合检查中断。`isDone()` 涵盖成功、失败和取消，单看它无法判断结果是否可用。

一句话概括：任务并发执行，结果顺序获取（如果存在多个 get()，主线程按照代码顺序依次调用），未完成则阻塞，已完成则直接取。**子线程的完成顺序与主线程获取结果的顺序可以不同**。
