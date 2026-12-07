# Lecture 6：Random 与猜数字

## Learning Objectives

- 根据 `nextInt(bound)` 的上下界构造指定区间。
- 把一次性初始化与每轮输入、判断和退出放在对应的位置。
- 逐轮追踪猜测偏大、偏小和猜中的三条路径。

## Prerequisites

会用 `Scanner.nextInt()` 读取整数，了解 `if-else`、`while` 和 `break`。

## 1. 生成指定区间的随机整数

导入 `java.util.Random`，用 `new Random()` 创建一个伪随机数生成器，然后调用 `nextInt(bound)`。给定正整数 `bound`，结果从 0 到 `bound - 1`，两端都可能出现。若 `bound <= 0`，调用会抛出 `IllegalArgumentException`。 

一个快捷键使用方法：选中body需要的语句后按ctrl + alt + t，再选所需循环体/分支条件。

### 1.1 数清取值的个数，再平移起点

要生成包含两端的区间 `[low, high]`，先算出元素个数 `high - low + 1`（这是nextInt()里括号的数），再把从 0 开始的结果整体加上 `low`。下面的区间都能用正 `int` 表示这个元素个数。处理跨度很大的区间时，要先防止计算宽度时发生 `int` 溢出。


| 目标区间 | 调用 | 两端如何得到 |
|---|---|---|
| 0 到 9 | `random.nextInt(10)` | 0 和 9 |
| 1 到 10 | `random.nextInt(10) + 1` | `0 + 1` 和 `9 + 1` |
| 3 到 17 | `random.nextInt(15) + 3` | `0 + 3` 和 `14 + 3` |

例如，写成 `random.nextInt(17) + 3` 会生成 3 到 19。生成器也可能连续返回相同的值，多次调用无需产生互不重复的结果。

## 2. 猜数字游戏的状态与退出

```java
import java.util.Random;
import java.util.Scanner;

public class GuessNumber {
    public static void main(String[] args) {
        Random random = new Random();
        int target = random.nextInt(100) + 1;
        Scanner input = new Scanner(System.in);

        while (true) {                       // 不知道循环次数就用while循环，死循环直到猜对break
            System.out.println("请输入一个整数");       // 这个模板可以套在很多地方
            int guess = input.nextInt();

            if (guess < target) {
                System.out.println("猜小了");
            } else if (guess > target) {
                System.out.println("猜大了");
            } else {
                System.out.println("猜中了");
                break;
            }
        }
    }
}
```

`target` 在循环外只生成一次，因此每一轮的提示都基于同一个目标。循环内读取新的 `guess`，只在相等时执行 `break`。以下是目标恰为 42 时的执行路径示意。

| 当前输入 | 比较 | 输出与下一步 |
|---|---|---|
| 30 | 小于 42 | “猜小了”，继续读入 |
| 60 | 大于 42 | “猜大了”，继续读入 |
| 42 | 等于 42 | “猜中了”，退出循环 |

本例假设输入可以解析成 `int`，并且玩家最终会猜中。若要允许无效输入后重试，需要先检查下一项，再消费无法解析的 token 或在输入结束时退出。若还要求猜测落在 1 到 100，应在提示大小前检查范围。


