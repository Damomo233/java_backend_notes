# Lecture 2：String 创建、不可变性与常量池

## Learning Objectives

- 根据已有数据选择字面量或构造器。
- 区分字符串对象的内容和变量持有的引用。
- 判断字面量、常量表达式和运行时拼接的引用比较结果。

## Prerequisites

理解对象引用、构造器和数组。

## 1. 创建字符串

`java.lang.String` 表示文本，可以直接写字面量，也可以用构造器从字符或字节取得文本。

String中有许多的创建方法，常见的包括直接创建 + 构造器，详情如下：

| 已有数据 | 写法 | 含义 |
| --- | --- | --- |
| 直接双引号 | `String variable = "xxx"` | 直接引用相应字面量,variable 储存的是地址，打印会直接打印字符串内容 |
| 空文本 | `String variable = new String() ` 仅笔试须知。| 创建一个空白字符串对象，不含任何内容 |
| 已有字符串 |`String variable = new String("xxx") ` 仅笔试须知。 | 创建内容相等、引用不同的新字符串对象 |
| 字符数组 | `String variable = new String(char[])` | 把字符数组里的字符元素组合为字符串 |
| 字节数组 |`String variable = new String(byte[])` | 把byte数组里的byte元素解码为对应字符再组合为字符串 |

空字符串可以调用 `length()`，结果为 0。引用为 `null` 时调用实例方法会抛出 `NullPointerException`。

## 2. 不可变对象与引用赋值

**不可变性（Immutability）** 指对象创建后，其中的文本内容不能更改。给变量重新赋值只会改变该变量指向的对象。若另一个变量仍引用原对象，就能继续读到原来的内容。每次试图改变字符串对象实际上是新产生了新的字符串对象，变量每次都是指向了新的字符串对象，之前字符串对象的内容确实是没有改变的，因此说 String 的对象是不可变的。     

计算机原理：只要是以**双引号""（非常重要这个双引号）**方式写出的对象就会储存在**堆内存中的字符串常量池中储存**。

## 3. 字符串常量池与拼接

相同内容的字符串字面量会引用同一个驻留实例。字符串类型的编译期常量表达式也会按值复用驻留实例。但显式调用 `new String(...)` 会创建新对象。

e.g.1 String s2 = new String("a,b,c")是创建了两个变量，"a,b,c"是在字符串常量池中，new的新对象放在堆内存中    String s1 = "a,b,c" System.out.println(s1 == s2)输出的是false因为s2指向的是new出来的新对象。

e.g.2. 



```java
import java.nio.charset.StandardCharsets;

public class StringIdentity {
    public static void main(String[] args) {
        String sign = "NorthGate";
        final String direction = "North";
        String prefix = "North";

        System.out.println(sign == "NorthGate");
        System.out.println(sign == direction + "Gate");
        System.out.println(sign == prefix + "Gate");
        System.out.println(sign == new String(sign));
        System.out.println(sign.equals(prefix + "Gate"));

        String original = sign;
        sign += "-A";
        System.out.println(original + " / " + sign);

        char[] chars = {'东', '门'};
        String copied = new String(chars);
        chars[0] = '西';
        byte[] bytes = {(byte) 0xE5, (byte) 0x8C, (byte) 0x97};
        System.out.println(copied + " / " + new String(bytes, StandardCharsets.UTF_8));
    }
}
```

运行输出如下。

```text
true
true
false
false
true
NorthGate / NorthGate-A
东门 / 北
```

`direction` 是由常量表达式初始化的 `final String`，因此 `direction + "Gate"` 仍是编译期常量。带 `final` 的字符串如果通过方法返回值初始化，就不满足这个条件。业务规则需要判断文本内容时，调用 `equals`。
