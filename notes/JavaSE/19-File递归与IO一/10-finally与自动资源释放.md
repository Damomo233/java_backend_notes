# Lecture 12：finally 与自动资源释放

## Learning Objectives

- 理解 `finally` 对正常返回和异常退出的影响。
- 用 try-with-resources 管理多个资源，读懂关闭顺序和被抑制异常。

## 1. finally 与显式关闭

进入 `try` 后，无论正常完成、执行 `return` 或异常传播，通常先执行 `finally`。进程被直接终止等情况下，`finally` 可能来不及运行。手动管理两个资源时，要处理获取第一项后获取第二项失败的情况，并确保关闭第二项抛出异常后仍尝试关闭第一项。在IO流中，final能防止is/os无法照常关闭。无论try-catch体系里有无return，finally都能保证其中的命令可被执行。

```java
try {
        System.out.println(10 / 2);
        // return; // 跳出方法的执行
        // System.exit(0); // 虚拟机
    }catch (Exception e){
        e.printStackTrace();
    } finally {
        System.out.println("===finally执行了一次===");
    }

    System.out.println(chu(10, 2));
```

如果 `finally` 自己执行 `return` 或抛出新异常，原有的返回动作或异常可能被取代。负责清理的 `finally` 应避免用 `return` 掩盖本来的结果。

## 2. try-with-resources 的执行顺序

资源对象需要实现 `AutoCloseable`，文件流实现的 `Closeable` 继承自它。Java 7 起可以在 `try (...)` 中声明资源。Java 9 起也可在括号中引用已声明且为 final 或 effectively final 的变量。

```java
class ResourceOrder {
    static class Demo implements AutoCloseable {
        private final String name;

        Demo(String name) {
            this.name = name;
            System.out.println("open " + name);
        }

        @Override
        public void close() throws Exception {
            System.out.println("close " + name);
            throw new Exception("close failed: " + name);
        }
    }

    public static void main(String[] args) {
        try (var input = new Demo("input"); var output = new Demo("output")) {
            throw new Exception("read failed");
        } catch (Exception primary) {
            System.out.println(primary.getMessage());
            for (Throwable suppressed : primary.getSuppressed()) {
                System.out.println(suppressed.getMessage());
            }
        }
    }
}
```

### 2.1 哪一个异常向外传播

| 情况 | 结果 |
| --- | --- |
| 正常获得输入与输出资源 | 初始化按声明顺序，关闭按相反顺序 |
| 输出资源初始化失败 | 已成功初始化的非空输入资源仍会关闭 |
| 业务代码先抛出异常，关闭又抛出异常 | 业务异常向外传播，关闭异常加入 `getSuppressed()` |
| 业务代码正常，多个关闭操作都抛出异常 | 先发生的关闭异常向外传播，后续异常加入被抑制列表 |

示例先打开 `input`、`output`，再关闭 `output`、`input`。`catch` 先打印 `read failed`，之后打印两条关闭失败的消息。诊断 I/O 问题时，关闭期间的异常也能提示最后一次刷新或写入失败。
