# Lecture 1：Math、System 与 Runtime

## Learning Objectives

- 用 `Math` 完成取整、极值、乘方和简单的随机区间映射。
- 区分当前时间和经过时间，读懂 JVM 提供的处理器与堆内存数据。

## Prerequisites

了解静态方法、基本数值类型和整数范围。

## 1. Math 的常用数值操作

所有方法：Math.xxx

| 方法 | 含义 | 示例结果 |
| --- | --- | --- |
| `abs(x)` | 取绝对值 | `abs(-7)` 得到 `7` |
| `ceil(x)` | 向正无穷取整，返回 `double` | `ceil(-3.2)` 得到 `-3.0` |
| `floor(x)` | 向负无穷取整，返回 `double` | `floor(-3.2)` 得到 `-4.0` |
| `round(x)` | 取最邻近整数，恰好在中点时选较大的整数 | `round(-3.5)` 得到 `-3` |
| `min(a, b)` / `max(a, b)` | 取较小值或较大值 | `max(8, 3)` 得到 `8` |
| `pow(a, b)` | 计算 `a` 的 `b` 次幂，返回 `double` | `pow(3, 2)` 得到 `9.0` |

`round(float)` 返回 `int`，`round(double)` 返回 `long`。`Math.abs(Integer.MIN_VALUE)` 仍得到负数，因为对应的正数超出 `int` 范围。需要该绝对值时可先将操作数扩大为 `long`。

`Math.random()` 返回 `[0.0, 1.0)` 内的 `double`。例如 `(int) (Math.random() * 6) + 1` 先生成落在 `[0, 6)` 内的数，再取整和平移，结果在 `1` 到 `6` 之间，包含两个端点。

## 2. System 的时钟与退出

- `System.currentTimeMillis()` 返回自 Unix 纪元（`1970-01-01T00:00:00Z`）起的毫秒数，可作为时间戳使用。系统时钟校准可能影响两次读数的差值。

```java
long time = System.currentTimeMillis();
        System.out.println(time);

        for (int i = 0; i < 1000000; i++) {
            System.out.println("输出了：" + i);
        }

        long time2 = System.currentTimeMillis();
        System.out.println((time2 - time) / 1000.0 + "s");

```

- `System.nanoTime()` 的起点由 JVM 定义。用两次读数相减测经过时间，得到纳秒单位的差值。
- `System.exit(status)` 结束当前 JVM，约定 `0` 表示正常终止，非零状态表示异常终止。业务方法需要提前结束时，可考虑 `return` 或异常。日常开发不要使用。

```java
public class SystemAndMathDemo {
    public static void main(String[] args) {
        long start = System.nanoTime();
        long sum = 0;
        for (int i = 1; i <= 100; i++) {
            sum += i;
        }
        long elapsed = System.nanoTime() - start;

        System.out.println(Math.round(-3.5));
        System.out.println(sum);
        System.out.println(elapsed >= 0);
    }
}
```

前两行输出 `-3` 和 `5050`。最后一行检查本次计算的经过时间，具体时长取决于运行情况。用短循环可以看清计时接口的用法，严谨的性能比较还需考虑 JVM 预热等因素。

## 3. Runtime 读取 JVM 资源

Runtime是单例类，对外只需提供一个对象表示运行环境。`Runtime.getRuntime()` 返回与当前 Java 应用关联的运行时对象。下表中的堆大小单位均为字节。

| 方法 | 如何读数 |
| --- | --- |
| `availableProcessors()` | 当前 JVM 可用的处理器数量，可能受运行环境的配额影响 |
| `totalMemory()` | JVM 当前可供对象分配使用的堆大小，可能变化 |
| `freeMemory()` | 当前堆中可用于后续分配的大致空间 |
| `maxMemory()` | JVM 尝试使用的堆上限 |

估算当前堆占用可使用 `totalMemory() - freeMemory()`，但两次读取之间的分配或垃圾回收会影响结果。以 MiB 展示时除以 `1024.0 * 1024`。`Runtime.exit(status)` 同样会启动 JVM 终止过程。
## 4. 启动和管理子进程

`Runtime.exec(...)` 启动外部程序并返回一个 `Process` 对象。命令和参数可以分别传给 `ProcessBuilder`，例如 `new ProcessBuilder("java", "-version").inheritIO().start()`。`inheritIO()` 让子进程沿用当前控制台的输入输出。可通过 `process.waitFor()` 等待结束并取得退出码。`process.destroy()` 请求结束该进程，可以用 `isAlive()` 检查它是否仍在运行。

```java
Runtime r = Runtime.getRuntime();
// 5、public long freeMemory() 返回Java虚拟机中的可用内存量
System.out.println(r.freeMemory()/1024.0/1024.0 + "MB");

// 6、public Process exec(String command) 启动某个程序，并返回代表该程序的对象。
// r.exec("D:\\soft\\XMind\\XMind.exe");
Process p = r.exec("QQ");    // → 已在环境中配置好
Thread.sleep(5000); // 让程序在这里暂停5s后继续往下走！！
p.destroy(); // 销毁！关闭程序！

```
