# Lecture 6：用 Method 调用重载方法

## Learning Objectives

- 根据方法名和形参类型选择目标方法，解释反射调用的返回值。
- 判断异常发生在查找、传参还是方法体内部。

## Prerequisites

熟悉方法重载、返回类型和异常捕获。

## 1. 名字相同，先决定要哪个方法

**方法对象（Method）** 保存方法名、参数、返回类型等信息。`getDeclaredMethods()` 适合枚举，`getDeclaredMethod` 适合按签名查找。比如一个标签机既能打印默认标签，也能接收文字生成标签。

| 方法声明 | 查找时传入 | 调用时传入 |
|---|---|---|
| `void print()` | `"print"` | 接收对象 |
| `String print(String text)` | `"print", String.class` | 接收对象和一个字符串 |

返回类型可以通过 `getReturnType()` 读取，用它无法在 Java 源码里区分两个参数完全相同的重载。

## 2. 用 invoke 执行方法

```java
import java.lang.reflect.*;

class Labeler {
    public void print() {
        System.out.println("空白标签");
    }

    private String print(String text) {
        if (text.isBlank()) throw new IllegalArgumentException("标签为空");
        return "[" + text + "]";
    }
}

public class MethodDemo {
    public static void main(String[] args) throws Exception {
        Labeler machine = new Labeler();
        Method plain = Labeler.class.getMethod("print");
        Method named = Labeler.class.getDeclaredMethod("print", String.class);
        if (!named.trySetAccessible()) throw new IllegalAccessException();

        Object result = plain.invoke(machine);
        System.out.println(result);
        System.out.println(named.invoke(machine, "茶"));
        try {
            named.invoke(machine, " ");
        } catch (InvocationTargetException e) {
            System.out.println(e.getCause().getMessage());
        }
    }
}
```

输出如下。

```text
空白标签
null
[茶]
标签为空
```

第一行是方法内部打印的内容。第二行来自外层打印的 `result`，因为 `void` 方法通过 `invoke` 调用后返回 `null`。仅凭 `null` 无法反推出返回类型，返回引用的方法也可能主动返回 `null`。

### 2.1 接收对象和实参要分开

`named.invoke(machine, "茶")` 相当于在 `machine` 上执行选中的方法。第一个位置固定留给接收对象，静态方法可以填 `null`。若目标只接收一个 `String[]`，可写 `m.invoke(obj, (Object) words)`，防止数组被解释为多个可变参数。

## 3. 为什么两种参数错误要分开查

| 操作 | 是否进入方法体 | 异常 |
|---|---|---|
| 按 `Integer.class` 查找这个重载 | 否 | `NoSuchMethodException` |
| 给选好的字符串方法传整数 | 否 | `IllegalArgumentException` |
| 给选好的字符串方法传空白文本 | 是 | 外层为 `InvocationTargetException`，原因是 `IllegalArgumentException` |

排查时先看最外层异常。遇到 `InvocationTargetException` 就沿 `getCause()` 进入目标方法，保留原始异常和堆栈，才能看到真正失败的业务条件。
