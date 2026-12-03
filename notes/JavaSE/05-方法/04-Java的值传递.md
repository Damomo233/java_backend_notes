# Lecture 4：Java 的值传递

## Learning Objectives

- 说明基本类型与引用类型的实参都按值传递。
- 预测修改形参变量、修改对象和重新赋值的结果。
- 用数组示例区分共享对象与共享变量。

## Prerequisites

理解形参、数组引用、元素访问和调用栈。

## 1. 每次调用都把实参的值交给形参

**值传递（Pass by Value）** 指实参求值后，形参以该值的副本初始化。形参属于被调用方法，该方法给形参重新赋值时，调用者的变量保持原值。

```java
class PrimitiveParameter {
    public static void main(String[] args) {
        int level = 4;
        adjust(level);
        System.out.println(level);
        level = adjusted(level);
        System.out.println(level);
    }

    static void adjust(int input) {
        input += 3;
        System.out.println(input);
    }

    static int adjusted(int input) {
        return input + 3;
    }
}
```

输出依次为 `7`、`4`、`7`。首次调用只修改形参 `input`。第二次调用的结果由 `main` 显式赋给 `level`，于是 `level` 变成 `7`。

## 2. 引用值也会被复制

数组变量保存的是**引用值（Reference Value）**。把指向数组的变量作为实参时，调用者和形参各持有一份引用值，两份值都指向同一个数组对象。两个方法都可以通过自己的引用访问该数组。

```java
class ArrayParameter {
    public static void main(String[] args) {
        int[] readings = {12, 18, 24};
        revise(readings);
        System.out.println(readings[1]);
    }

    static void revise(int[] input) {
        input[1] = 20;
        input = new int[] {30, 40, 50};
        input[1] = 41;
        System.out.println(input[1]);
    }
}
```

方法内打印 `41`。返回后，`main` 打印 `20`。

| 执行到的位置 | `readings` 指向的对象 | `input` 指向的对象 |
|---|---|---|
| 进入 `revise` | 数组 A，第二项为 `18` | 同一个数组 A |
| `input[1] = 20` | 数组 A，第二项为 `20` | 同一个数组 A |
| 创建新数组并赋给 `input` | 数组 A，第二项为 `20` | 数组 B，第二项为 `40` |
| `input[1] = 41` | 数组 A，第二项为 `20` | 数组 B，第二项为 `41` |

### 2.1 读赋值语句的左边

`input[1] = ...` 写入数组对象的元素。调用者如果也持有指向该对象的引用，就能看到变化。`input = ...` 写入形参变量，只会改变被调用方法后续通过 `input` 访问哪个对象。若调用者需要新的引用，可以让方法返回它，再由调用者保存。

**注意。** 当实参为 `null` 时，形参拿到的也是 `null`。直接访问它的元素会抛出 `NullPointerException`。直接打印非空 `int[]` 时，`[I@...` 的后半段是哈希码的十六进制表示。数组内容需要另外遍历或格式化。
