# Lecture 10：Lambda 与函数式接口

## Learning Objectives

- 通过目标类型读懂 Lambda 的参数类型、返回类型和调用方式。
- 将函数式接口的匿名实现改写成 Lambda，正确应用省略规则。

## Prerequisites

了解接口、匿名内部类和 `Comparator`。

## 1. 目标类型给出方法签名

**函数式接口（Functional Interface）** 就是一个有且仅有一个抽象方法，但是可以有多个非抽象方法的**接口**。函数式接口可以被隐式转换为 lambda 表达式。带有`@FunctionalInterface`的接口，必定属于函数式接口。
格式为:
```java
(parameters) -> expression 或
(parameters) ->{ statements; }
```
Java 判定函数式接口时会忽略与 `Object` 公有方法签名匹配的抽象声明，并统一可合并的继承声明。

Lambda 的类型由赋值、传参或显式转换等上下文确定。抽象类即使只声明一个抽象方法，也无法作为 Lambda 的目标类型。只写 `var rule = x -> x + 1;` 时，编译器也缺少用来推断的函数式接口类型。


```java
    public static void main(String[] args) {
 
        Swimming s = () -> {
              System.out.println("学生快乐的游泳~~~~");
        };
        s.swim();
    }

interface Swimming{
    void swim();
}
```

## 2. 从完整写法到表达式体

| 参数和方法体 | 写法 |
| --- | --- |
| 无参数 | `() -> 42` |
| 一个参数且类型可推断 | `n -> n + 1` |
| 两个参数 | `(a, b) -> Integer.compare(a, b)` |
| 声明一个参数的类型 | `(int n) -> n + 1` |
| 多条语句并返回值 | `n -> { int squared = n * n; return squared + 1; }` |

参数类型可以省略不写。仅当单个参数省略类型时，才能省略它周围的括号{}。使用表达式体返回值时（almbda表达式只有一行代码，可以省略花括号，分号和 `return`。改成带花括号的语句体后，每条能完成计算的分支都要显式返回值。返回类型为 `void` 时，可以使用语句块，或使用允许单独作为语句的表达式，例如调用打印方法。

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.function.IntUnaryOperator;

public class LambdaRules {
    public static void main(String[] args) {
        int base = 40;
        IntUnaryOperator seatNumber = i -> base + i;
        int[] seats = new int[3];
        Arrays.setAll(seats, seatNumber);

        Integer[] priorities = {2, 5, 1};
        Comparator<Integer> descending = (a, b) -> Integer.compare(b, a);
        Arrays.sort(priorities, descending);

        System.out.println(Arrays.toString(seats));
        System.out.println(Arrays.toString(priorities));
    }
}
```

输出 `[40, 41, 42]` 和 `[5, 2, 1]`。创建 Lambda 后，`setAll` 或 `sort` 在执行自己的工作时调用对应的接口方法。

## 3. 捕获局部变量和 this

Lambda 可以使用 `final` 或**有效 final（Effectively Final）** 的局部变量。`base` 初始化后没有重新赋值，因此可以捕获。捕获可变对象的引用时，只要局部引用保持有效 final，仍可调用对象方法改动其内容。

Lambda 中的 `this` 沿用外围实例上下文。匿名内部类的 `this` 则指向这个匿名类实例。若旧实现使用了自己的字段或 `this`，改写时要检查行为。