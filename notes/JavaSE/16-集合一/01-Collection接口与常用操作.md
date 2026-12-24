# Lecture 1：Collection 接口与常用操作

## Learning Objectives

- 区分数组、`Collection` 与 `Map` 的数据组织方式。
- 使用 `Collection<E>` 的通用 API 增删、查询及转换元素。

## 1. 用集合保存一批元素

## Java 集合框架

```mermaid
flowchart TD
    A["Java 集合框架"] --> B["Map"]
    A --> C["Collection"]

    B --> D["ConcurrentHashMap"]
    B --> E["TreeMap"]
    B --> F["HashMap"]
    F --> G["LinkedHashMap"]

    C --> H["Set"]
    C --> I["List"]
    C --> J["Queue"]

    H --> K["HashSet"]
    H --> L["TreeSet"]
    K --> M["LinkedHashSet"]

    I --> N["ArrayList"]
    I --> O["LinkedList"]

    J --> P["Deque"]
    J --> Q["PriorityQueue"]

    P --> O
    P --> R["ArrayDeque"]

    classDef default fill:#032b4e,stroke:#16436a,color:#a8d5ff,stroke-width:1px,rx:10px,ry:10px;
```


**集合框架（Collections Framework）** 用接口描述数据如何组织，再由不同的实现类决定存储方式与操作成本。数组创建后长度固定，`ArrayList` 等可变集合则可以随增删改变元素数量。

| 类型 | 数据组织 | 常见实现 |
| --- | --- | --- |
| `Collection<E>` | 每次处理一个元素。`List` 有顺序，有索引，可重复，`Set` 约束元素唯一性 | `ArrayList`、`LinkedList`、`HashSet`、`LinkedHashSet`、`TreeSet` |
| `Map<K, V>` | 每个键对应一个值，键在映射中唯一 | `HashMap`、`LinkedHashMap`、`TreeMap` |

`Map` 属于集合框架，和 `Collection` 是独立接口。`Collection<String> words = new ArrayList<>();` 让编译器只暴露 `Collection` 的方法。`words.add("Java")` 可以调用，按索引的 `words.get(0)` 则需要 `List` 类型的引用。泛型参数使用引用类型，存整数可以写成 `Collection<Integer>`，加入 `int` 时会自动装箱。   

```java
import java.util.ArrayList;
import java.util.HashSet;

/**
 * 目标：认识Collection体系的特点。
 */
public class CollectionTest1 {
    public static void main(String[] args) {
        // 简单确认一下Collection集合的特点。
        ArrayList<String> list = new ArrayList<>(); // 有序 可重复 有索引
        list.add("java1");
        list.add("java2");
        list.add("java1");
        list.add("java2");
        System.out.println(list);       // [java1, java2, java1, java2]

        HashSet<String> set = new HashSet<>(); // 无序，不重复，无索引
        set.add("java1");
        set.add("java2");
        set.add("java1");
        set.add("java2");
        set.add("java3");
        System.out.println(set);        // [java3, java2, java1]

    }
}
```

## 2. 增删、查询与批量添加

| 方法 | 行为 |
| --- | --- |
| `add(E e)`、`addAll(Collection<? extends E> source)` | 添加一个元素或源集合的元素，集合发生变化时返回 `true` |
| `remove(Object o)` | 删除一个匹配的元素，找到并删除才返回 `true`。对 `List`，删除第一个匹配项 |
| `contains(Object o)` | 按集合的匹配规则查找。例如 `ArrayList<String>` 比较字符串内容且区分大小写 |
| `size()`、`isEmpty()` | 返回元素个数，或判断集合是否为空 |
| `clear()` | 清空当前集合 |

### 2.1 转成数组

`toArray()` 返回 `Object[]`。需要具体元素类型时，可以传入匹配的数组，例如 `toArray(new String[0])`，或在 Java 11 及以上使用 `toArray(String[]::new)`。转换得到的数组不会随着集合的增删而变化。引用类型元素仍指向原来的对象。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.List;

public class CollectionOperationsDemo {
    public static void main(String[] args) {
        Collection<String> cities = new ArrayList<>(List.of("苏州", "苏州", "南京"));
        System.out.println(cities.remove("苏州"));
        Collection<String> incoming = List.of("杭州", "宁波");
        cities.addAll(incoming);

        Object[] snapshot = cities.toArray();
        String[] names = cities.toArray(String[]::new);
        cities.clear();

        System.out.println(Arrays.toString(snapshot));
        System.out.println(Arrays.toString(names));
        System.out.println(cities.isEmpty());
    }
}
```

先输出 `true`，两份数组都显示 `[苏州, 南京, 杭州, 宁波]`，最后输出 `true`。删除只处理一个苏州，`addAll` 把源集合中的元素逐一加入目标集合，`clear` 只清空目标集合。这里通过 `new ArrayList<>(...)` 创建了可变副本，直接对 `List.of(...)` 的结果调用修改方法会抛出 `UnsupportedOperationException`。
