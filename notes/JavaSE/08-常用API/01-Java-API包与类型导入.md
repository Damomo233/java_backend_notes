# Lecture 1：Java API、包与类型导入

## Learning Objectives

- 根据 API 文档判断方法的调用方式、返回值和边界条件。
- 用 `package` 与 `import` 组织和引用类型。
- 用全限定名解决类名冲突。

## Prerequisites

能够定义类、调用构造器与实例方法，并用 `javac` 编译程序。

## 1. 如何阅读 Java API

**API（Application Programming Interface，应用程序接口）** 规定调用方可以使用哪些类型和操作，以及这些操作的行为约定。先通过全限定名定位类型，再检查构造器或方法的参数、返回值与异常。

以 `String` 的 `public String substring(int beginIndex, int endIndex)` 为例，调用时要提供一个字符串对象和两个 `int` 实参。返回值仍是 `String`，索引从 0 开始，结束位置不包含在结果中。参数顺序正确也可能越界，所以还要核对 `0 <= beginIndex <= endIndex <= length()`。

## 2. 包声明与简单类型名

**包（Package）** 为类型划分命名空间。`package museum.guide;` 声明当前源文件的所属包，放在 `import` 和类型声明之前。构建工具通常按包名在源码根下组织路径，例如 `src/museum/guide/Guide.java`。编译时，`javac -d out` 会在输出目录下建立对应的包目录。

同一个包下的类可互相访问; 访问其他包下的程序时需要导包，具体为写下类名后按回车 自动补充。   

自己程序中调用java提供的程序也要先导包才能使用。注意：Java.lang包底下的程序可以不导包直接使用

| 类型的位置 | 常用写法 |
| --- | --- |
| 当前包 | 直接使用简单名，例如 `Guide` |
| `java.lang` | `String`、`System` 等公开类型可直接使用 |
| 其他包 | 导入该类型后写简单名，或直接写全限定名 |

**全限定名（Fully Qualified Name）** 由包名和类型名组成，例如 `java.util.Date`。导入只影响当前源文件中的名称解析。跨包访问仍要满足访问权限，`import java.util.*;` 也不会导入子包中的类型。

## 3. 两个包有同名类型

把下面的程序保存为 `DateNames.java`。文件中同时使用了两个叫 `Date` 的类型。

```java
package museum.guide;

import java.util.Date;

public class DateNames {
    public static void main(String[] args) {
        Date arrival = new Date(5000L);
        java.sql.Date exhibitionDay = new java.sql.Date(12000L);

        System.out.println(arrival.getTime());
        System.out.println(exhibitionDay.getTime());
    }
}
```

可用 `javac -d out DateNames.java` 编译，再用 `java -cp out museum.guide.DateNames` 启动。运行输出如下。

```text
5000
12000
```

`import java.util.Date;` 允许这个文件把 `Date` 解析为 `java.util.Date`。另一种日期类型用完整名称指明。给同一个文件再添加 `import java.sql.Date;` 会产生简单名冲突。
