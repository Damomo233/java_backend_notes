# Lecture 2：对象引用、别名与 null

## Learning Objectives

- 预测对象创建、引用赋值及字段修改后的状态。
- 判断两个引用变量是否指向同一个对象。
- 区分字段默认值、空引用和对象的可达性。

## Prerequisites

会用 `new` 创建对象、用点号访问字段，并了解数组的共享引用。

## 1. 引用如何连接变量与对象

**引用（Reference）** 是 Java 用来定位对象的值。分析 `Tray first = new Tray()` 时，可以把方法的局部变量画在栈帧里，把对象及其字段画在堆里，再用箭头表示引用关系。图中的名称用于区分实例。Java 代码无需知道引用在 JVM 中的具体表示。

| JVM 逻辑区域 | 在这条语句中的作用 |
|---|---|
| 栈帧 | 本次调用的局部变量 `first` 保存引用 |
| 堆 | 保存本次创建的 `Tray` 实例和它的字段 |
| 方法区 | 保存类级结构与方法代码。实例方法执行时读取当前对象的字段 |

对象的实例字段在构造期间先取得类型对应的默认值，然后执行显式初始化。整型默认值为 `0`，浮点型为 `0.0`，`boolean` 为 `false`，`char` 为 `\u0000`，引用类型为 `null`。如果字段初始化器或构造器已经给字段赋值，创建完成后读到的是更新后的值。

## 2. 创建新对象与复制引用  

ReferenceDemo.java, main方法先到方法区，main方法提取到栈内存运行。  

main里first / spare都是**变量**，变量会开辟一块内存空间放在**栈内存**里，该储存空间储存new出来的对象的地址。    该变量就会去找对应对象。

new出来的**对象**Tray()会开辟一块内存空间放在**堆内存**里 + 拥有自己的地址。对象开辟出来的内存空间里还会存放对象拥有的属性，属性会有默认值。该内存空间还会储存类class的地址信息，该class 地址所指的class目前在方法区里。该class地址就会去找对应class所拥有的属性/方法。

如果一个变量储存的是地址，那么这个变量就是引用类型的变量。

```java
public class ReferenceDemo {
    static class Tray {
        String label;
        int slots;
    }

    public static void main(String[] args) {
        Tray first = new Tray();
        Tray spare = new Tray();
        System.out.println(spare.label + " " + spare.slots);
        first.slots = 4;

        Tray alias = first;
        alias.slots = 6;
        System.out.println(first.slots + " " + spare.slots);
        System.out.println(first == alias);

        alias = spare;
        alias.slots = 2;
        System.out.println(first.slots + " " + spare.slots);

        first = null;
        System.out.println(first == null);
    }
}
```

输出如下。

```text
null 0
6 0
true
6 2
true
```

`Tray alias = first` 复制引用值。此时 `first` 和 `alias` 是同一个对象的**别名（Alias）**。`first == alias` 判断引用是否指向同一个实例，也可用于判断两个引用是否都为 `null`。

```text
first ──┐
        ├──> Tray A (slots = 6)
alias ──┘
spare ─────> Tray B (slots = 0)
```

| 语句 | 变化 |
|---|---|
| `new Tray()` 执行两次 | 创建两个对象，各有自己的 `slots` |
| `alias.slots = 6` | 修改 `first` 和 `alias` 共同引用的对象 |
| `alias = spare` | 将 `alias` 改为引用备用托盘，两个对象的字段值均保持原值 |
| `alias.slots = 2` | 修改备用托盘 |

## 3. 空引用与垃圾回收

`null` 表示引用没有指向对象。检查 `first == null` 可以正常执行，而此时读取 `first.slots` 或调用 `first` 的实例方法会抛出 `NullPointerException`。分别检查引用和字段值，可区分“没有托盘”和“托盘的格子数为零”。

将某个变量置为 `null` 只会清除这个变量保存的引用。其他变量、数组元素或仍可达的对象字段可能继续引用该对象。堆内存中的对象失去所有可达路径（没有任何变量引用）后会被判定为内存中的"垃圾"。java存在自动垃圾回收机制，会自动清除掉垃圾对象，具体何时回收由运行时决定。

**注意** `Object` 的默认 `toString()` 由类名、`@` 和哈希码的十六进制表示组成。用 `==` 判断两个引用的对象身份。
