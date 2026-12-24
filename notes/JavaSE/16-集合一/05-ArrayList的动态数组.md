# Lecture 5：ArrayList 的动态数组

## Learning Objectives

- 区分列表的 `size()` 与底层数组容量。
- 从定位、元素搬移与扩容三个步骤解释操作成本。

## 1. 底层数组保存元素引用

**动态数组（Dynamic Array）** 用普通数组存储元素，在空间不足时更换为更大的数组。`size()` 记录当前有多少个元素，容量表示无需更换数组时最多能放多少个元素。即使后面还有空槽，`get(size())` 仍越界。

```text
索引         0     1     2     3     4
内部数组   [ 甲  | 乙  | 丙  | 空  | 空 ]
size = 3，容量 = 5，下一个追加位置 = 3
```

`get(i)` 和 `set(i, e)` 直接定位数组槽位。按值查找需要逐项比较。中间插入需要把后续元素整体右移，中间删除则将后续元素左移，末尾删除无需移动其余元素。

## 2. 扩容只在原容量不足时发生

在 OpenJDK 17 中，默认构造的 `ArrayList` 使用共享空数组，第一次逐个追加时才分配长度为 `10` 的数组。容量不足时，正常情况下优先增加旧容量的一半。如果批量添加所需的最小容量更大，扩容会满足实际需求。扩容复制原有的元素引用，列表索引和被引用对象都保持原有关系。增长规则属于实现细节，调用代码应按 `List` 的行为编写。

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListGrowthDemo {
    public static void main(String[] args) {
        ArrayList<Integer> data = new ArrayList<>();
        data.ensureCapacity(20);
        System.out.println(data.size());

        for (int value = 0; value < 12; value++) {
            data.add(value);
        }
        data.addAll(List.of(12, 13));
        data.add(1, 99);
        System.out.println(data.remove(2));
        System.out.println(data.size() + " / " + data.get(1));
    }
}
```

输出 `0`、`1` 和 `14 / 99`。`ensureCapacity` 预留容量，不增加元素数量。插入 `99` 后，原来位置 `1` 的 `1` 右移到索引 `2`，随即被删除。

## 3. 从操作理解时间成本

| 操作 | 成本 | 原因 |
| --- | --- | --- |
| `get(i)`、`set(i, e)` | `O(1)` | 直接访问槽位 |
| 末尾追加一个元素 | 摊还 `O(1)` | 大部分追加只写一个槽，偶发扩容需要 `O(n)` 复制 |
| 中间插入或按索引删除 | 最坏 `O(n)` | 可能搬移大量后续元素 |
| `contains(o)`、`indexOf(o)` | 最坏 `O(n)` | 按值顺序扫描 |

**摊还（Amortized）** 表示一串连续操作的总成本平均到每一步。数组按比例增长，历次复制的元素总量与最终元素数同阶，因此连续追加 `n` 个元素的总成本为 `O(n)`。

总结： Arraylist根据index查元素很快，但增删改都很慢。按照内容查也很慢。
