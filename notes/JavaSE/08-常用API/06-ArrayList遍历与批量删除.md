# Lecture 6：ArrayList 遍历与批量删除

## Learning Objectives

- 逐步追踪列表删除后的索引变化。
- 用倒序循环或正序保持索引的方法删除全部匹配项。

## Prerequisites

能用 `ArrayList<String>` 保存文本，并通过 `get`、`size`、`remove` 和 `String.contains` 处理元素。

## 0. 案例 - 删除含“枸杞”的购物车订单：
现在假如购物车中存储了如下这些商品：Java入门，宁夏枸杞，黑枸杞，人字拖，特级枸杞，枸杞子。现在用户不想买枸杞了，选择了批量删除，请完成该需求。分析：
1. 后台使用 ArrayList 集合表示购物车，存储这些商品名。
2. 遍历集合中的每个数据，只要这个数据包含了“枸杞”则删除它。
3. 输出集合看是否已经成功删除了全部枸杞数据了。

## 1. 为什么正序循环会跳过元素

从左到右扫描 `[保留, 过期甲, 过期乙, 归档]`，在索引 1 删除 `过期甲` 后，`过期乙` 会移动到索引 1。若循环紧接着执行 `i++`，下一轮检查索引 2 的 `归档`，于是**漏删相邻项**。

| 时刻 | 索引 0 | 索引 1 | 索引 2 | 索引 3 |
| --- | --- | --- | --- | --- |
| 删除前 | 保留 | 过期甲 | 过期乙 | 归档 |
| 删除后 | 保留 | 过期乙 | 归档 | — |

遍历过程中已经知道命中的位置，直接用 `remove(i)` 删除该位置。按值删除需要重新查找第一次出现的位置。

## 2. 两种正确的遍历顺序

### 2.1 倒序检查

从 `size() - 1` 开始，检查范围每次向左缩小一个位置。删除只会改变已经检查过的右侧部分，左侧待检查位置仍保留原来的索引。空列表的起始索引为 `-1`，循环体不会执行。

### 2.2 正序时只在保留元素后前进

删除后继续检查当前索引，因为移入该位置的是下一个候选元素。每轮只有两种进展，保留时递增索引，删除时缩小列表。

```java
import java.util.ArrayList;
import java.util.List;

public class ExpiredLabels {
    static void removeBackward(ArrayList<String> labels) {
        for (int i = labels.size() - 1; i >= 0; i--) {
            if (labels.get(i).contains("过期")) {
                labels.remove(i);
            }
        }
    }

    static void removeForward(ArrayList<String> labels) {
        int i = 0;
        while (i < labels.size()) {
            if (labels.get(i).contains("过期")) {
                labels.remove(i);
            } else {
                i++;
            }
        }
    }

    public static void main(String[] args) {
        ArrayList<String> labels = new ArrayList<>(
                List.of("保留", "过期甲", "过期乙", "归档", "过期甲"));
        ArrayList<String> copy = new ArrayList<>(labels);
        removeBackward(labels);
        removeForward(copy);
        System.out.println(labels);
        System.out.println(copy);
    }
}
```

两种方式都删除了相邻项和重复项，保留其余元素的顺序。

```text
[保留, 归档]
[保留, 归档]
```

示例的列表元素均为有效文本。允许 `null` 的列表需要先明确它是否应被删除，再决定是否调用 `contains`。批量执行索引删除时，每次删除都可能移动后续元素。只需要按条件删除时，集合也提供 `removeIf`。增强 `for` 循环内部直接调用列表的结构修改方法，可能导致迭代失效。
