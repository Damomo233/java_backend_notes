# Lecture 7：HashMap 与 LinkedHashMap

## Learning Objectives

- 解释分桶、哈希冲突和相同键覆盖的关系。
- 用稳定的相等规则设计自定义键。
- 区分插入顺序与访问顺序。

## 1. HashMap 如何按键定位

**哈希表（Hash Table）** 用键的散列值确定要查询的**桶（Bucket）**，再在桶内判断键是否匹配。两个不同键可能进入同一个桶，这称为**哈希冲突（Hash Collision）**。冲突的键仍可同时保存。当键匹配已有条目时，`put` 覆盖该条目的值。和HashSet原理几乎一样，只是把存储的value变成entry对象（键值对）。

OpenJDK 17 的 `HashMap` 使用桶数组，桶内可以是链表，在容量和冲突程度满足条件时可以树化。扩容会调整桶分布。散列分布良好时，`get` 和 `put` 的平均成本通常接近常数，扩容增加单次插入成本。实现细节可能随 JDK 版本演进，迭代顺序无稳定保证。



### 1.1 自定义键的相等契约

- `a.equals(b)` 为 `true` 时，两者的 `hashCode()` 必须相同。
- 两个键的哈希值相同只能说明有可能冲突，还要判断相等性。
- 键在表中期间，参与比较的字段应保持稳定。修改会影响 `equals` 或 `hashCode` 的字段，随后可能无法按预期找到或移除条目。

下面用 Java 17 的 `record` 键。两个字段都参与生成的 `equals` 和 `hashCode`，它们由不可变的 `String` 和 `int` 表示。

```java
    public class Student implements Comparable<Student> {
    private String name;
    private int age;
    private double height;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Student student = (Student) o;
        return age == student.age && Double.compare(student.height, height) == 0 && Objects.equals(name, student.name);
    }
    }
```

```java
public class Test1HashMap {
    public static void main(String[] args) {
        Map<Student, String> map = new HashMap<>();
        map.put(new Student("蜘蛛精", 25, 168.5), "盘丝洞");
        map.put(new Student("蜘蛛精", 25, 168.5), "水帘洞");
        map.put(new Student("至尊宝", 23, 163.5), "水帘洞");
        map.put(new Student("牛魔王", 28, 183.5), "牛头山");
        System.out.println(map);        // 按照age重写equals，age相同就舍弃到最后一个，所以蜘蛛精只有 Student{name='蜘蛛精', age=25, height=168.5}=水帘洞}
    }
}
```

## 2. LinkedHashMap 如何记录顺序

`LinkedHashMap` 在哈希表之外，用一条贯穿条目的双向链表维护迭代次序。默认按首次插入顺序遍历，更新已有键的值会保留它的位置。选择访问顺序后，访问已有映射会把条目移向最近访问的一端。

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;

class KeyOrder {
    record DeviceKey(String site, int serial) {}

    public static void main(String[] args) {
        Map<DeviceKey, String> states = new HashMap<>();
        states.put(new DeviceKey("北站", 8), "待检");
        System.out.println(states.put(new DeviceKey("北站", 8), "正常"));
        System.out.println(states.size());

        Map<String, Integer> inserted = new LinkedHashMap<>();
        Map<String, Integer> accessed = new LinkedHashMap<>(16, 0.75f, true);
        for (Map<String, Integer> map : java.util.List.of(inserted, accessed)) {
            map.put("A", 1);
            map.put("B", 2);
            map.put("C", 3);
            map.get("A");
            System.out.println(map.keySet());
        }
    }
}
```

实测依次输出 `待检`、`1`、`[A, B, C]` 和 `[B, C, A]`。两个独立创建的 `DeviceKey` 值相等，第二次写入改动旧条目。访问顺序模式下，`get("A")` 影响迭代顺序。在该模式中遍历时，对同一 Map 调用 `get` 也可能造成结构变动。

| 实现 | 键如何查找 | 迭代顺序 |
|---|---|---|
| `HashMap` | 哈希定位，按键相等性匹配 | 无顺序保证 |
| `LinkedHashMap` | 哈希定位，按键相等性匹配 | 默认插入顺序，也可配置访问顺序 |

在常用 JDK 实现里，`HashSet` 用 `HashMap` 的键存放元素，`LinkedHashSet` 用 `LinkedHashMap` 的键保存成员及迭代次序。
