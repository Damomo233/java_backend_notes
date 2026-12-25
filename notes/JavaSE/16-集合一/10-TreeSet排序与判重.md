# Lecture 10：TreeSet 的排序与判重

## Learning Objectives

- 使用自然顺序或 `Comparator` 排列元素。
- 解释为什么比较结果为 `0` 会导致元素被合并，并设置次级排序条件。

## 1. 排序规则同时决定集合中的唯一性

`TreeSet` 使用基于红黑树的 `TreeMap` 保存元素。第一个元素为根节点，查找与添加沿树按比较结果定位，遍历按排序规则输出，基础查找、添加和删除为 `O(log n)`。Integer/Double的自然顺序是数值升序，字符串按 UTF-16 代码单元逐个比较，公共前缀相同则较短的字符串在前。对于自定义的类的对象，TreeSet默认无法直接排序。

| 比较结果 | 在排序中的含义 |
| --- | --- |
| 小于 `0` | 第一个元素排在第二个之前 |
| 大于 `0` | 第一个元素排在第二个之后 |
| 等于 `0` | 两者在集合中占用同一个位置 |       

## 2. 设置自然顺序或集合专用顺序

方法1：类实现 `Comparable<T>` 并重写 `compareTo` 后，可以用无参构造的 `TreeSet` 采用自然顺序。
方法2：调用`TreeSet`集合有参构造器，可以设置`Comparator`对象，用于指定比较规则。

数值比较优先使用 `Integer.compare`、`Double.compare` 或 `comparingInt`，以免做差发生溢出或丢失精度。元素必须能按所选规则互相比较。

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class SortedMembersDemo {
    record Member(String id, int points) implements Comparable<Member> {
        @Override
        public int compareTo(Member other) {
            int byId = id.compareTo(other.id());
            return byId != 0 ? byId : Integer.compare(points, other.points());
        }
    }

    public static void main(String[] args) {
        Member first = new Member("B", 80);
        Member second = new Member("A", 80);
        Member third = new Member("C", 95);

        Set<Member> natural = new TreeSet<>(Set.of(first, second, third));
        natural.forEach(member -> System.out.print(member.id()));
        System.out.println();

        Comparator<Member> byPoints = Comparator.comparingInt(Member::points).reversed();
        Set<Member> collapsed = new TreeSet<>(byPoints);
        collapsed.add(first);
        System.out.println(collapsed.add(second));

        Set<Member> ranking = new TreeSet<>(byPoints.thenComparing(Member::id));
        ranking.addAll(natural);
        ranking.forEach(member -> System.out.print(member.id()));
        System.out.println();
    }
}
```

自然顺序输出 `ABC`。只比较积分时，两位 `80` 分成员比较结果为 `0`，第二次添加输出 `false`。补充编号作为同分时的比较条件后，排行榜输出 `CAB`。

### 2.1 比较规则的边界

为了遵守 `Set` 的相等约定，让比较结果为 `0` 与 `equals` 一致。只比较积分会使不同成员共享同一个树节点，`contains` 也会把同分成员视作已存在。参与排序的字段在元素留在树中时应保持稳定，否则原位置可能与新顺序不符。自然顺序下 `null` 无法比较，若确实要容纳 `null`，可以明确传入支持它的比较器，例如 `Comparator.nullsFirst(Comparator.naturalOrder())`。
