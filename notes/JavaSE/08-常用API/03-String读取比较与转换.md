# Lecture 3：String 的读取、比较与转换

## Learning Objectives

- 用长度和索引读取字符串，并确定截取区间。
- 区分内容比较、前缀检查、包含检查和替换。
- 识别 `split` 的正则分隔符和末尾空字段。

## Prerequisites

理解 `String` 的不可变性、数组下标和循环。

## 1. 常见字符串方法

| 方法 | 用途 | 边界 |
| --- | --- | --- |
| `s.length()` | 取得字符串元素数量 | 空字符串返回 0 |
| `s.charAt(i)` | 取得索引 `i` 处的 `char` | `0 <= i < length()` |
| `toCharArray()` | 把字符串转换成字符数组 `char[]` | 修改数组后，原文本仍保留 |
| `substring(begin, end)` | 截取左闭右开区间 `[begin, end)` | `begin == end` 时返回空字符串 |
| `substring(begin)` | 从 `begin` 截到末尾 | `begin == length()` 时返回空字符串 |       


常用写法：
1. 遍历字符串中的每个字符
```java
public class StringMethod {
    public static void main(String[] args) {
        String s = "Hello World!";

        // 方法1：
        for (int i = 0; i < s.length(); i++) {
            System.out.println(s.charAt(i));
        }

        // 方法2：
        char[] chars = s.toCharArray();
        for (int i = 0; i < chars.length; i++) {
            System.out.println(chars[i]);
        }

    }

}
```

### 1.1 一个字符可能占两个索引

`String` 的索引以 UTF-16 代码单元计。补充平面上的符号，例如 `🚲`，占两个 `char` 位置。`"A🚲".length()` 得到 3，`"A🚲".codePointCount(0, 3)` 得到 2。按 `char` 截断文本时应避免切开代理对。

## 2. 内容比较与匹配

| 方法 | 用途 | 特殊说明 |
| --- | --- | --- |
| `s1.equals(s2)` | 逐内容比较并区分大小写 | 空字符串返回 0 |
| `s1.equalsIgnoreCase(s2)` | 比较时忽略大小写，常用于 | `0 <= i < length()` |
| `toCharArray()` | 把字符串转换成字符数组 `char[]` | 修改数组后，原文本仍保留 |
| `substring(begin, end)` | 截取左闭右开区间 `[begin, end)` | `begin == end` 时返回空字符串 |
| `substring(begin)` | 从 `begin` 截到末尾 | `begin == length()` 时返回空字符串 |       


- `equalsIgnoreCase(other)` 比较时忽略大小写，适合规则明确的字母指令。需要语言环境相关的比较时，需要专门的排序和比较规则。
- `contains(fragment)` 查找连续片段，`startsWith(prefix)` 检查开头。两者都区分大小写。
- `replace(target, replacement)` 按字面文本替换匹配部分。若后续要使用处理后的文本，应保留返回值。

## 3. 截取、替换与切分示例

```java
import java.util.Arrays;

public class StringOperations {
    public static void main(String[] args) {
        String label = "BIN-207";
        System.out.println(label.length() + " / " + label.charAt(4));
        System.out.println(label.substring(0, 3) + " / " + label.substring(4));
        System.out.println(label.equalsIgnoreCase("bin-207"));
        System.out.println(label.startsWith("BIN") + " / " + label.contains("20"));
        System.out.println(label.replace("BIN", "SHELF") + " / " + label);

        String row = "West|12|";
        System.out.println(Arrays.toString(row.split("\\|")));
        System.out.println(Arrays.toString(row.split("\\|", -1)));
    }
}
```

运行输出如下。

```text
7 / 2
BIN / 207
true
true / true
SHELF-207 / BIN-207
[West, 12]
[West, 12, ]
```

`split` 的第一个参数是**正则表达式（Regular Expression）**。竖线在正则中有特殊含义，Java 字面量 `"\\|"` 会把 `\|` 传给正则引擎。单参数写法会丢弃末尾空字段。记录最后一列可以为空时，传入 `-1` 保留该字段。
