# Lecture 8：TreeMap 的键排序与判重

## Learning Objectives

- 用自然顺序或 `Comparator` 决定 Map 的键顺序。
- 解释为什么比较结果为零会更新已有映射。
- 为相同的主排序字段设计适当的次级比较。

## 1. 键排序与查找

**`TreeMap<K,V>`** 基于红黑树按键组织映射。`containsKey`、`get`、`put` 和 `remove` 的时间复杂度是 `O(log n)`。遍历时按键的比较顺序访问条目，值跟随其键出现。列表索引与 Map 键是两种概念，`map.get(0)` 查找键 `0`。

| 构造方式 | 键的顺序 |
|---|---|
| `new TreeMap<>()` | 使用键的 `Comparable.compareTo`，各键必须可以相互比较 |
| `new TreeMap<>(comparator)` | 使用指定的比较器，可按需要定义升序、降序和次级规则 |

自然顺序不接受 `null` 键。显式比较器只有能够处理 `null` 时才可能允许空键。键作为树中的索引期间，参与比较的字段应保持稳定。

## 2. 比较为零代表同一个映射位置

```java
import java.util.Comparator;
import java.util.Map;
import java.util.TreeMap;

class TicketIndex {
    record Ticket(int priority, String id) {}

    public static void main(String[] args) {
        Ticket first = new Ticket(2, "T02");
        Ticket second = new Ticket(2, "T01");
        Comparator<Ticket> byPriority = Comparator.comparingInt(Ticket::priority);

        Map<Ticket, String> coarse = new TreeMap<>(byPriority);
        coarse.put(first, "待领取");
        System.out.println(coarse.put(second, "处理中"));
        System.out.println(coarse.size());

        Map<Ticket, String> sorted = new TreeMap<>(byPriority.thenComparing(Ticket::id));
        sorted.put(first, "待领取");
        sorted.put(second, "处理中");
        sorted.put(new Ticket(1, "T05"), "已完成");
        sorted.forEach((ticket, status) -> System.out.println(ticket.id() + " " + status));
    }
}
```

实测先输出 `待领取`、`1`，再依次显示 `T05 已完成`、`T01 处理中`、`T02 待领取`。前一张表只按优先级比较，两个优先级相同的工单比较为零。第二次插入更新了该位置的值。后一张表继续按编号比较，两个工单得到各自的条目。

### 2.1 比较规则对相等性的影响

比较规则宜与键的相等规则一致，即比较为零时两键也应当 `equals`。否则，`TreeMap` 仍按比较器工作，同一批键放入 `HashMap` 和 `TreeMap` 后却可能得到不同的条数。若只需要按优先级组织多个工单，可以用 `TreeMap<Integer, List<Ticket>>`，让优先级作键，让每个键独立关联多张工单。

### 2.2 自然顺序与显式比较器

对于 `String` 或 `Integer` 等已有自然顺序的类型，`new TreeMap<>()` 足以按升序遍历。自己的类型若有通用的自然顺序，可以实现 `Comparable<T>`。当顺序只对某个任务有意义时，将规则放在该 Map 的构造参数中更清楚。
