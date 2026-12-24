# Lecture 10：JDK 动态代理与调用转发

## Learning Objectives

- 分清接口、目标对象、代理对象与调用处理器各自的职责。
- 用 Proxy.newProxyInstance 创建代理，正确转发参数与返回值。

## Prerequisites

理解接口多态、Lambda 表达式和 Method.invoke。

## 1. 为什么调用者只需要知道接口

打印店要在打印之前检查设备，在清理队列之前确认队列状态。调用者只想发出 `print` 或 `clear` 请求。可以让**代理对象（Proxy）** 统一接收请求，完成准备工作，再让目标对象执行真正的操作。

```text
调用者持有 Printer
      ↓
代理对象 → InvocationHandler.invoke → 目标对象
      ↑                                  │
      └────────────── 返回结果 ───────────┘
```

JDK 动态代理在运行时生成实现指定接口的对象。这里代理和目标都能作为 `Printer` 使用，代理无需继承具体的 `ShopPrinter`。

## 2. 为两种方法安排不同的准备工作

```java
import java.lang.reflect.*;

interface Printer {
    String print(String title);
    void clear();
}

class ShopPrinter implements Printer {
    public String print(String title) { return "已打印 " + title; }
    public void clear() { System.out.println("队列已清空"); }
}

public class PrintDemo {
    static Printer wrap(Printer target) {
        InvocationHandler handler = (proxy, method, args) -> {
            if (method.getDeclaringClass() == Object.class) {
                return switch (method.getName()) {
                    case "equals" -> proxy == args[0];
                    case "hashCode" -> System.identityHashCode(proxy);
                    default -> "PrinterProxy";
                };
            }
            switch (method.getName()) {
                case "print" -> System.out.println("检查设备");
                case "clear" -> System.out.println("检查队列");
            }
            try {
                return method.invoke(target, args);
            } catch (InvocationTargetException e) {
                throw e.getCause();
            }
        };
        return (Printer) Proxy.newProxyInstance(
                Printer.class.getClassLoader(), new Class<?>[]{Printer.class}, handler);
    }

    public static void main(String[] args) {
        Printer p = wrap(new ShopPrinter());
        System.out.println(p.print("清单"));
        p.clear();
    }
}
```

输出如下。

```text
检查设备
已打印 清单
检查队列
队列已清空
```

### 2.1 创建时提供三个参数

| 参数 | 本例的选择 | 用途 |
|---|---|---|
| 类加载器 | `Printer.class.getClassLoader()` | 能找到代理要实现的接口 |
| 接口数组 | `new Class<?>[]{Printer.class}` | 确定代理对外提供哪些方法 |
| 调用处理器 | `handler` | 决定收到调用后如何处理 |

### 2.2 调用时又有三个参数

执行 `p.print("清单")` 时，`proxy` 是 `p`，`method` 对应接口里的 `print(String)`，`args[0]` 是 `"清单"`。执行无参的 `p.clear()` 时，`args` 可以为 `null`。

处理器通过外部变量 `target` 找到真正的打印机。返回 `method.invoke` 的结果，调用者才能收到打印回执。

## 3. 避免再次进入处理器

如果写成 `method.invoke(proxy, args)`，调用会再次进入同一个处理器，最终可能导致栈溢出。打印 `proxy` 也会调用 `toString()`。

`equals`、`hashCode` 和 `toString` 同样会到达处理器。本例为它们单独定义了对象身份比较、身份哈希和固定名称，避免触发打印业务。接口里如果有多个同名重载，要根据参数类型进一步区分。
