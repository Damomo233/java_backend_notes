# Lecture 3：for 循环与累加

## Learning Objectives

- 按初始化、判断、执行和更新的顺序追踪 `for`。
- 确定循环边界，并用累加器保留跨轮次状态。
- 对比按步长直接生成数据和遍历后筛选数据。

## Prerequisites

掌握整数变量、比较、取余和复合赋值。

## 1. 追踪循环控制变量
快捷方式：fori自动补全for循环格式，把i的数字放进去就行
```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);      // 批量生成数据 
}
```

```text
初始化 → 判断条件 ── true ──> 执行循环体 → 更新 → 回到条件
                └─ false ─> 离开循环
```

初始化只执行一次。这个循环依次输出 `0`、`1`、`2`。更新到 `i = 3` 后，条件第一次为 `false`，这一轮没有输出。若初值已经等于 3，循环体执行零次。

从 0 开始且每轮加 1 时，`i < n` 对应 `0` 到 `n - 1`。从 1 开始时，`i <= n` 对应 `1` 到 `n`。在循环头声明的 `i` 可用于条件、更新和循环体，离开该 `for` 后超出作用域。也就是说在for循环以外如无声明变量i却直接使用i，则会报错，因为i只是local variable

## 2. 累加器保留前几轮的结果

```java
int total = 0;
for (int value = 1; value <= 100; value++) {
    total += value;
}
System.out.println(total);
```

**累加器（Accumulator）** 记录已经处理的数据之和。本例在进入循环前将其初始化为 0，每轮追加一个值。若把 `total = 0` 放到循环体开头，前几轮的结果会反复被清空。

| `value` | 累加前的 `total` | 累加后的 `total` |
|---|---:|---:|
| 1 | 0 | 1 |
| 2 | 1 | 3 |
| 99 | 4851 | 4950 |
| 100 | 4950 | 5050 |

最后一轮加上 100。等到 `value` 更新为 101，条件失败，输出 `5050`。

## 3. 直接生成奇数或遍历后筛选

```java
int byStep = 0;
for (int value = 1; value <= 100; value += 2) {
    byStep += value;
}

int byFilter = 0;
for (int value = 1; value <= 100; value++) {
    if (value % 2 != 0) {
        byFilter += value;
    }
}
System.out.println(byStep);
System.out.println(byFilter);
```

两个循环都累加 1 到 99 的 50 个奇数，分别输出 `2500`。第一个循环运行 50 轮，利用相邻奇数总是相差 2 的规律。第二个循环运行 100 轮，把是否累加交给 `if`，适合条件难以用固定步长表达的场景。对于可能为负的整数，`value % 2 != 0` 也能识别奇数，因为负奇数的余数可以为 `-1`。

