# Lecture 8：Arrays 的复制、填充与排序

## Learning Objectives

- 查看数组内容，复制指定范围，并区分修改原数组和创建新数组的方法。
- 从下标生成新元素，用 `Arrays.sort` 对基本类型数组排序。

## Prerequisites

了解数组下标、默认值和静态方法。

## 1. 查看、截取与扩容

| 方法 | 返回结果与作用 |
| --- | --- |
| `Arrays.toString(a)` | 返回一维数组元素的字符串表示 |
| `Arrays.deepToString(a)` | 递归展示对象数组中嵌套的数组 |
| `Arrays.copyOf(a, length)` | 创建给定长度的新数组，截断或用默认值补齐 |
| `Arrays.copyOfRange(a, from, to)` | 创建长度为 `to - from` 的副本，包含 `from`，不包含 `to` |

`copyOfRange` 允许 `to` 超过原长度，超出部分补默认值。`from` 必须在 `[0, a.length]` 内，并且 `from <= to`。对象数组的副本复制元素引用，原数组和副本的元素可能仍指向同一个对象。

## 2. 按下标生成元素并原地排序

`Arrays.setAll(double[] array, generator)` 把元素**下标**传给生成函数，将返回值写回对应位置。`Arrays.fill(a, value)` 将相同的值写到每个位置。`Arrays.sort(a)` 直接排序数组。调用范围重载 `sort(a, from, to)` 时仍使用左闭右开区间。

```java
import java.util.Arrays;

public class ArrayTools {
    public static void main(String[] args) {
        int[] scores = {90, 75, 84};
        int[] copy = Arrays.copyOfRange(scores, 1, 4);
        int[] seats = new int[4];
        Arrays.setAll(seats, index -> 100 + index * 2);
        Arrays.sort(scores);

        System.out.println(Arrays.toString(copy));
        System.out.println(Arrays.toString(seats));
        System.out.println(Arrays.toString(scores));
    }
}
```

| 数组 | 输出 |
| --- | --- |
| `copy` | `[75, 84, 0]` |
| `seats` | `[100, 102, 104, 106]` |
| `scores` | `[75, 84, 90]` |

`setAll` 也可根据同一位置的旧值生成新值，例如 `i -> prices[i] * 0.8`。算法若依赖其他位置的旧值，应先复制数组再从副本读取。生成函数抛出异常时，数组状态可能已经改变。需要自定义对象的排序顺序时，可使用接收 `Comparator` 的重载。`int[]` 等基本类型数组没有接受 `Comparator` 的重载。