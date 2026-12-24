# Lecture 1：JUnit 单元测试与断言

## Learning Objectives

- 把方法的行为约定拆成可以独立运行的测试用例。
- 读懂断言失败时的预期值与实际值，定位下标偏差。

## Prerequisites

会定义静态方法，理解字符串长度、下标和 `null`。

## 1. 从一句约定得到四组输入

**单元测试（Unit Test）** 用可重复的输入检查一个小功能。以 `lastIndex` 为例，约定它返回字符串最后一个 UTF-16 代码单元的下标。没有可用下标时返回 `-1`，这里约定 `null` 也按这种情况处理。

| 输入 | 预期值 | 能发现哪类错误 |
|---|---:|---|
| `"tea"` | 2 | 把长度 3 当成末尾下标 |
| `"A"` | 0 | 把第一个合法下标误判为空 |
| `""` | -1 | 忘记处理长度为 0 的情况 |
| `null` | -1 | 在判空之前调用了 `length()` |

**断言（Assertion）** 把预期值写进测试。只打印 `3` 时，程序可以正常结束，读者还得自己检查结果。断言预期为 `2` 时，JUnit 会把偏差记为失败。

## 2. 写一个可单独运行的测试类

将 JUnit 4.13.2 和它的 Hamcrest 依赖加入测试类路径。使用 Maven 时可把 `junit:junit:4.13.2` 设为 `test` 范围的依赖。下面两个类可以放在同一个 `IndexTest.java` 文件里。

```java
import org.junit.Test;
import static org.junit.Assert.assertEquals;

class TextIndex {
    static int lastIndex(String text) {
        return text == null ? -1 : text.length() - 1;
    }
}

public class IndexTest {
    @Test public void threeLetters() {
        assertEquals("末尾下标", 2, TextIndex.lastIndex("tea"));
    }

    @Test public void singleLetter() {
        assertEquals(0, TextIndex.lastIndex("A"));
    }

    @Test public void emptyText() {
        assertEquals(-1, TextIndex.lastIndex(""));
    }

    @Test public void missingText() {
        assertEquals(-1, TextIndex.lastIndex(null));
    }
}
```

JUnit 4 默认运行器识别 `org.junit.Test` 标记的 `public void` 无参实例方法。可以选中一个方法运行，也可以运行整个类，无需编写 `main`。上面四个测试可以分别执行。

### 2.1 读懂一行断言

`assertEquals("末尾下标", 2, actual)` 依次接收失败提示、预期值和实际值。预期值要根据约定独立写出。把实现中的计算公式再抄一遍，两个地方很可能一起出错。

### 2.2 把失败留作回归测试

如果把实现中的 `- 1` 删掉，`threeLetters` 会报告 `expected:<2> but was:<3>`。先检查输入和约定，再沿失败行进入实现。修复后重跑整个类，确认空串和单字符也正确。

## 3. 根据返回类型选择检查方式

| 观察对象 | 常用断言 |
|---|---|
| 字符串内容、整数结果 | `assertEquals(expected, actual)` |
| 数组元素及顺序 | `assertArrayEquals(expected, actual)` |
| 是否为同一个实例 | `assertSame(expected, actual)` |
| 没有返回值的操作 | 检查调用后可观察的状态，例如集合大小 |

测试没有抛出异常，只能说明这条路径正常走完。测试能证明什么，取决于输入覆盖了哪些情况、断言检查了什么。
