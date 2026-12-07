# Lecture 2：switch 分支与穿透

## Learning Objectives

- 按选择值追踪传统 `case ...:` 的入口、穿透和退出。
- 用分组 `case` 为多个取值复用同一段逻辑。
- 识别选择值类型和 `case` 常量的限制。

## Prerequisites

掌握 `if-else` 和基本数据类型。下文沿用课程的传统冒号式 `switch`。

## 1. 从匹配的标签开始执行
switch 通过比较值来决定进入哪个分支
```java
String day = "周三";
switch (day) {
    case "周一":
        System.out.println("周会");
        break;
    case "周三":
        System.out.println("代码评审");
        break;
    default:
        System.out.println("无安排");
}
```

进入语句时求值一次，从匹配的 `case` 开始执行。这里匹配“周三”，打印“代码评审”，随后 `break` 退出这个 `switch`。若值为“周五”，从 `default` 开始执行。没有匹配且省略了 `default` 时，程序继续执行 `switch` 后的语句。

按分数划分区间或组合多个布尔条件时，可用 `if`。按菜单编号、状态码等离散取值选择路径时，`switch` 能直接列出匹配值。

## 2. 穿透与标签合并

### 2.1 缺少 break 会沿顺序继续

在上例中，如果删掉“周三”分支的 `break`，输入“周三”会先打印“代码评审”，再打印“无安排”。这就是**穿透（Fall-through）**。进入某个标签后，后续标签之间的语句按顺序执行，直到遇到 `break` 等跳转或走到语句末尾。后续标签的值无需再次匹配。

### 2.2 给多个值安排同一动作

```java
int day = 3;
switch (day) {
    case 2:
    case 3:
    case 4:
        System.out.println("安排评审");
        break;
    default:
        System.out.println("保持原计划");
}
```

`2`、`3`、`4` 从各自的标签进入，共用第一条输出和后面的 `break`。每个值都只打印一次“安排评审”。

## 3. 选择值与 case 标签的限制

- 在本课的 Java 17 传统写法中，选择值支持 `byte`、`short`、`char`、`int` 及相应包装类型，也支持枚举和 `String`。用 `long`、`float`、`double` 或 `boolean` 作为选择值无法编译。
- `case` 的值要兼容选择值的类型，且不能重复。整数和字符串标签可以用编译期常量表达式，枚举则写对应的枚举常量名。
- `final int REVIEW = 2;` 中的 `REVIEW` 是编译期常量，可以用作整数标签。普通局部变量以及用运行时结果初始化的 `final` 变量都不满足该要求。
- 在本节写法中，选择值为 `null` 会抛出 `NullPointerException`。处理可能为空的输入时，应先判断再进入 `switch`。


