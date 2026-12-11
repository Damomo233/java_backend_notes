# Lecture 3：this、成员变量与局部变量

## Learning Objectives

- 根据调用表达式找出实例方法中的 `this`。
- 解释字段、参数和局部变量同名时的名称解析。
- 区分变量的作用域、初始化和生命周期。

## Prerequisites

理解对象、引用和方法调用，能够读懂简单条件表达式。

## 1. this 表示当前对象

**`this`** 表示当前类的实例。this可用于实例方法的构建，来拿到当前对象。对于 `afternoon.hasAtLeast(3)`，方法体中的 `this` 指向 `afternoon` 引用的对象。两个对象执行同一方法体时，会各自读取自己的字段。构造器中的 `this` 指向正在初始化的实例。

System.out.println(this);           // 输出的是实例所在的地址.相当于方法中的this能接收实例所储存的地址      

this主要用于解决：变量名称冲突问题


```java
public class SeatCounter {
    private int available;

    void updateAvailable(int available) {
        this.available = available;
    }

    void printthis() {
        System.out.println(this);           // 输出的是实例所在的地址
    }

    boolean hasAtLeast(int available) {
        return this.available >= available;
    }

    int withExtraSeat() {
        int available = this.available + 1;
        return available;
    }

    public static void main(String[] args) {
        SeatCounter morning = new SeatCounter();
        SeatCounter afternoon = new SeatCounter();
        morning.updateAvailable(2);
        afternoon.updateAvailable(7);

        System.out.println(morning.hasAtLeast(3));
        System.out.println(afternoon.hasAtLeast(3));
        System.out.println(afternoon.withExtraSeat());
        System.out.println(afternoon.available);
    }
}
```

输出如下。

```text
false
true
8
7
```

`updateAvailable` 中，左边的 `this.available` 选中对象字段，右边的 `available` 取本次传入的参数。若写成 `available = available`，只会把参数原值赋回参数。`withExtraSeat` 中局部变量得到 `8`，字段仍是 `7`。

**注意** `main` 等静态方法没有当前实例，不能直接使用 `this`。静态方法可通过一个具体引用调用实例方法，如 `morning.hasAtLeast(3)`。

## 2. 成员变量与局部变量的区别

| 关注点 | 实例字段 | 局部变量与方法参数 |
|---|---|---|
| 声明位置 | 类体中，方法和构造器外 | 局部变量常见于方法体、构造器体或代码块。参数写在参数列表中 |
| 值从哪里来 | 有类型默认值，可由字段初始化器或构造器更新 | 局部变量读取前必须确定已赋值。参数在调用时取得实参的值 |
| 名称可使用的位置 | 在类体中可按作用域和访问权限使用，同名处可用 `this.字段` | 参数在对应方法或构造器体内。块中的局部变量通常从声明处到该块结束 |
| 状态归属 | 每个对象保存自己的实例字段 | 每次调用拥有自己的参数和局部变量。循环体内的声明随该块再次执行 |

按 JVM 的逻辑模型，实例字段随对象保存，方法调用的局部变量可通过栈帧来理解。若局部变量的值是引用，方法返回后，对象仍可能由其他变量或字段持有。

### 2.1 用确定赋值检查分支

```java
// 编译错误示例
static int capacity(boolean reserved) {
    int count;
    if (reserved) {
        count = 10;
    }
    return count;
}
```

`reserved` 为 `false` 时，`count` 在返回前没有赋值。给 `false` 分支补上符合业务含义的值，或让两个分支分别返回结果，即可满足确定赋值规则。
