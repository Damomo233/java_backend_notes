# Lecture 2：BigDecimal 与十进制运算

## Learning Objectives

- 根据输入来源选择 `BigDecimal` 的创建方式。
- 用明确的标度与舍入方式完成除法，并区分数值相等和对象相等。

## Prerequisites

了解 `double`、对象实例方法和十进制小数。

## 1. 构造十进制数

**标度（Scale）** 决定小数点的位置。`12.30` 可表示为整数 `1230` 乘以 `10⁻²`，其标度为 `2`。`BigDecimal` 对象不可变，运算和标度调整返回结果对象。

| 输入已经是什么 | 用法 | 含义 |
| --- | --- | --- |
| 十进制文本 | `new BigDecimal("0.10")` | 精确保存输入值与其标度 |
| 整数 | `BigDecimal.valueOf(10L)` | 直接从整数得到十进制值 |
| `double` | `BigDecimal.valueOf(0.1)` | 按 `Double.toString` 生成的十进制文本构造 |
| 要观察 `double` 的实际数值 | `new BigDecimal(0.1)` | 精确展开已存储的二进制浮点值，结果带较长小数尾部 |

实际开发常用BigDecimal a1 = BigDecimal.valueOf(double a)，这里的作用就是将 double 类型的数值转换为对应的 BigDecimal 对象。

`BigDecimal.valueOf(0.1 + 0.2)` 接收的是已经计算好的 `double`，因而保留 `0.30000000000000004`。需要十进制计算时，应先构造各操作数，再调用 `add` 等方法。

## 2. 四则运算与舍入

`add`、`subtract`、`multiply` 分别计算加、减、乘。`divide(divisor)` 要求商有有限的十进制表示，否则抛出 `ArithmeticException`。需要给出固定的小数位数时，调用 `divide(divisor被除数, scale精确几位, roundingMode舍入模式)`。除数为零时也会抛出 `ArithmeticException`。
快捷键： 不知道roundingmode怎么写就按ctrl + alt + space

将BigDecimal类转化为double类：double db1 = d3.doubleValue(); .doubleValue()类型

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class DecimalDemo {
    public static void main(String[] args) {
        BigDecimal price = new BigDecimal("12.35");
        BigDecimal total = price.multiply(BigDecimal.valueOf(3));
        BigDecimal share = total.divide(BigDecimal.valueOf(2), 2, RoundingMode.HALF_UP);

        System.out.println(total.toPlainString());
        System.out.println(share.toPlainString());
        System.out.println(price.toPlainString());
    }
}
```

输出依次为 `37.05`、`18.53`、`12.35`。中间值 `18.525` 保留两位小数时，`HALF_UP` 在中点处向远离零的方向舍入。`HALF_EVEN` 在中点处选择末位为偶数的相邻值，因此本例会得到 `18.52`。

`setScale(2, mode)` 可在输出或结算前统一标度。在哪一步舍入会影响结果。例如两份 `0.005` 各自按 `HALF_UP` 舍入后相加得到 `0.02`，先相加再舍入得到 `0.01`。

## 3. 比较数值和标度

`new BigDecimal("2.0").compareTo(new BigDecimal("2.00"))` 返回 `0`，因为两个数值相同。对应的 `equals` 返回 `false`，因为两者标度不同。判断金额是否落在上下限之间通常使用 `compareTo`，需要固定表示精度时也要明确标度。