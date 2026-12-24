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


```java
 Collection<String> c = new ArrayList<>(); // 多态写法
    // 1.public boolean add(E e)：添加元素, 添加成功返回true。
    c.add("java1");
    c.add("java1");
    c.add("java2");
    c.add("java2");
    c.add("java3");
    System.out.println(c);

    // 2.public void clear()：清空集合的元素。
    //c.clear();
    //System.out.println(c);

    // 3.public boolean isEmpty()：判断集合是否为空 是空返回true,反之。
    System.out.println(c.isEmpty()); // false

    // 4.public int size()：获取集合的大小。
    System.out.println(c.size());

    // 5.public boolean contains(Object obj)：判断集合中是否包含某个元素。
    System.out.println(c.contains("java1")); // true
    System.out.println(c.contains("Java1")); // false

    // 6.public boolean remove(E e)：删除某个元素:如果有多个重复元素默认删除前面的第一个！
    System.out.println(c.remove("java1"));
    System.out.println(c);      

    // 把一个集合的全部数据倒入到另一个集合中去。
    Collection<String> c1 = new ArrayList<>();
    c1.add("java1");
    c1.add("java2");
    Collection<String> c2 = new ArrayList<>();
    c2.add("java3");
    c2.add("java4");
    c1.addAll(c2); // 就是把c2集合的全部数据倒入到c1集合中去。泛型类型要一致
    System.out.println(c1);     // [java1, java2, java3, java4]
    System.out.println(c2);     // [java3, java4]

```

### 2.1 集合转成数组

`toArray()` 返回 `Object[]`。需要具体元素类型时，可以传入匹配的数组，例如 `toArray(new String[0])`，或在 Java 11 及以上使用 `toArray(String[]::new)`。转换得到的数组不会随着集合的增删而变化。引用类型元素仍指向原来的对象。

```java
public static void main(String[] args) {
   

    // 7.public Object[] toArray()：把集合转换成数组
    Object[] arr = c.toArray();     // 可承接不同类型的元素
    System.out.println(Arrays.toString(arr));

    String[] arr2 = c.toArray(new String[c.size()]);        // 转成字符串类型数组
    System.out.println(Arrays.toString(arr2));

    
    
}

```