# Lecture 4：while 与 do-while 循环

## Learning Objectives

- 根据判断发生的位置辨别循环体最少执行几次。
- 找出状态的初值、更新方式和退出边界。
- 根据循环条件和初次执行的要求选择循环形式。

## Prerequisites

会读布尔条件、`for` 循环和复合赋值。

## 1. while 在执行前判断

```java
int remaining = 3;
while (remaining > 0) {
    System.out.println(remaining);
    remaining--;        // 迭代语句，非常重要
}
System.out.println("完成");
```

每轮先比较 `remaining > 0`，为真时打印当前值并减 1。输出顺序是 `3`、`2`、`1`，然后是“完成”。若初值为 0，只输出“完成”。`remaining` 声明在循环外，退出后仍能读取其值。

如果漏掉 `remaining--`，初始条件成立后会一直成立。检查某个 `while` 能否退出时，沿着每条可能的路径检查它是否更新了相关状态，或是否有明确的跳出语句。

### 1.1 折纸案例中的停止条件

下面按课程模型计算，把每次对折视为厚度翻倍。高度和厚度都用毫米。

```java
double targetMm = 8_848_860;
double thicknessMm = 0.1;
int folds = 0;
while (thicknessMm < targetMm) {
    thicknessMm *= 2;
    folds++;
}
System.out.println(folds);
```

初始厚度低于目标，所以开始对折。第 26 次后约为 `6710886.4` 毫米，第 27 次后约为 `13421772.8` 毫米。第 27 次更新后再检查条件，厚度已达到目标，结果为 `27`。使用 `<` 表示达到目标就停止。

## 2. do-while 在执行后判断

```java
int attemptsLeft = 1;
do {
    System.out.println("检查一次");
    attemptsLeft--;
} while (attemptsLeft > 0);
```

进入时先执行循环体，再检查更新后的 `attemptsLeft`。这里输出一行，随后因条件为假退出。即使把初值改为 0，体内的操作也会先执行一次。末尾的 `while (...);` 需要分号。

当程序必须先展示一次选项、再根据选择决定是否重复时，可以考虑这种结构。操作需要先满足安全条件或业务前置条件时，应先检查该条件。

## 3. 根据问题选择形式

| 形式 | 条件判断 | 适合表达的场景 |
|---|---|---|
| `for` | 第一次执行前，每次更新后 | 初始化、边界和固定步长适合写在一起 or 知道循环几次|
| `while` | 第一次执行前，每轮结束后 | 先检查当前状态，次数由运行过程决定 or 不知道循环几次|
| `do-while` | 每轮执行后 | 初次操作必须执行，之后再决定是否重试 |

`for` 或 `while` 中变量的可见范围取决于声明的位置。声明在外层代码块的变量，可以在循环结束后继续读取。

