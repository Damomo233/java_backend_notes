# Lecture 6：用 Debug 跟踪数组循环

## Learning Objectives

- 在 IntelliJ IDEA 中用断点暂停程序并逐步执行。
- 在循环中观察当前索引、数组元素和最大值的变化。
- 利用暂停位置与变量状态定位下标边界错误。

## Prerequisites

会在 IntelliJ IDEA 运行 Java 的 `main`，理解数组索引及用首项初始化最大值的写法。

## 1. 在关键状态变化处暂停

**断点（Breakpoint）** 用来在指定位置暂停程序。下面的片段可以放在 `main` 中。把断点设在 `int candidate = levels[index];` 所在行，观察当前索引和读取出的值。

```java
int[] levels = {-9, -5, -12, -2};
int largest = levels[0];
for (int index = 1; index < levels.length; index++) {
    int candidate = levels[index];
    if (candidate > largest) {
        largest = candidate;
    }
}
System.out.println(largest);
```

1. 在目标语句左侧的编辑器边栏单击，添加行断点。
2. 以 **Debug** 启动包含该片段的 `main`。
3. 暂停后展开 **Variables** 中的 `levels`，记录 `index` 和 `largest`。执行当前行后再查看新赋值的 `candidate`。
4. 用 **Step Over** 在当前方法中继续单步。用 **Resume Program** 运行到下一次断点或程序结束。

## 2. 对照变化表检查分支

下表按代码执行顺序推导，并用 JDK 17 的 `jdb` 逐步核对。暂停在读取语句时先检查「本轮之前」一列，跨过本轮比较与赋值后再检查最后一列。

| `index` | 读取值 `candidate` | 本轮之前的 `largest` | 比较后的 `largest` |
|---|---:|---:|---:|
| 1 | -5 | -9 | -5 |
| 2 | -12 | -5 | -5 |
| 3 | -2 | -5 | -2 |

JDK 17 运行该片段，控制台实测输出 `-2`。课程录像中的最值示例使用另一组输入，第一次比较时变量窗口显示首项已进入最大值变量，索引为 `1`。

## 3. 用最后一轮定位越界

若把条件改为 `index <= levels.length`，索引等于长度时仍会进入循环。将断点放在读取元素前，查看此时的 `index` 和数组长度，即可定位失败的原因。修正为 `index < levels.length` 后，循环只会访问数组范围内的下标。

**检查位置**也会影响观察结果。若把断点设在 `largest = candidate;`，只有走到更新分支时才会暂停。需要检查每一轮时，应选择循环体开头。


