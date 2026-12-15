# Lecture 10：StringBuilder 与 StringJoiner

## Learning Objectives

- 用 `StringBuilder` 逐步构造字符串，再取得独立的 `String`。
- 用 `StringJoiner` 处理分隔符、前缀和后缀。
- 为数组格式化区分空引用、空数组和有元素的数组。

## Prerequisites

熟悉 `String`、数组与循环。

## 1. 用 StringBuilder 进行可变拼接

**StringBuilder** 持有**可修改**的字符序列，更适合做字符串的修改。`append(...)` 向末尾追加并返回当前对象，可以链式调用。`reverse()` 在原对象上反转内容(直接修改StringBuilder)，`length()` 返回当前序列的 UTF-16 代码单元数，`toString()` 取得独立的字符串结果。之后再修改构建器，已返回的字符串保持原值。

循环反复执行 `result = result + part` 往往需要为每轮的累积结果重新准备字符串。在循环前创建构建器，循环中追加，循环后统一转为 `String`，可以复用构建器的存储。少量固定的表达式仍可直接用 `+`。

## 2. 格式化数组，控制分隔符的位置

```java
import java.util.StringJoiner;

public class JoinDemo {
    static String withBuilder(int[] values) {
        if (values == null) {       // 必须判定传入数组非空
            return null;
        }
        StringBuilder text = new StringBuilder("[");    // 构建StringBuilder对象，括号里表示text变量里已经装好"["
        for (int i = 0; i < values.length; i++) {
            if (i > 0) {
                text.append(", ");
            }
            text.append(values[i]);
        }
        return text.append(']').toString();     // [-1,5]
    }

    static String withJoiner(int[] values) {
        if (values == null) {
            return null;
        }
        StringJoiner text = new StringJoiner(", ", "[", "]"); //StringJoiner(间隔符：a，前缀：b，后缀：c)
        for (int value : values) {
            text.add(Integer.toString(value));      // 添加方法是add("字符串"),不是append（）
        }
        return text.toString();
    }

    public static void main(String[] args) {
        int[] values = {3, -1, 5};
        System.out.println(withBuilder(values));
        System.out.println(withJoiner(values));
        System.out.println(withJoiner(new int[0]));
    }
}
```

两个方法都输出 `[3, -1, 5]`，第三行输出 `[]`。构建器在第二个元素起先补分隔符。拼接器通过 `add` 把分隔符放在元素之间，因此不需要在循环内判断位置。

### 2.1 空值契约

| 输入 | 上面两种方法的返回结果 |
|---|---|
| `null` | 空引用 `null` |
| `new int[0]` | 字符串 `"[]"` |
| `new int[]{7}` | 字符串 `"[7]"` |

未添加元素时，带前后缀的 `StringJoiner` 返回前缀与后缀的组合。可以用 `setEmptyValue` 自定义该输出。把 `null` 传给 `StringJoiner.add` 会加入字符序列 `"null"`。如果缺失元素需要跳过，应在调用 `add` 前筛选。

## 3. 选择拼接工具

| 需求 | 适合的工具 |
|---|---|
| 自由追加、插入或反转 | `StringBuilder` |
| 多个元素使用统一分隔符，需要简洁代码 | `StringJoiner` |
| 共享同一可变字符序列且需要方法级同步（线程安全的），和StringBuilder用法一样 | `StringBuffer` |
| 输出少量已知片段 | `String` 的 `+` |

`StringBuilder` 不提供线程同步。`StringBuffer` 的单次方法调用提供同步，多个调用组成的操作如果要求原子性，仍需协调。
