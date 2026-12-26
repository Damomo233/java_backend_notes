# Lecture 10：Stream 管道与数据源

## Learning Objectives

- 识别流管道的数据源、中间操作和终结操作。
- 从集合、Map 的视图和数组建立流。
- 理解管道的惰性求值和单次消费。

## 1. 一条流管道如何工作

**流（Stream）** 表达对数据序列的一组处理步骤。集合负责持有元素，流负责描述元素如何被筛选、转换或统计。一条管道包含一个数据源、零个或多个中间操作，以及触发计算的终结操作。

Stream流大量的结合了Lambda的语法风格来编程，提供了一种更加强大，更加简单的方式操作集合或者数组中的数据，代码更简洁，可读性更好。

```text
获取集合的流 → 保留以「北」开头的站点 → 保留名称为 3 个字符的站点 → 收集为 List
```

中间操作通常在调用时组装管道。到终结操作启动时，流根据需要从源中读取元素并执行计算。对于有遇见顺序的来源，例如列表，单线程筛选和收集可以保留相对顺序。

```java
public class StreamTest1 {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        Collections.addAll(names, "张三丰","张无忌","周芷若","赵敏","张强");
        System.out.println(names);
        // names = [张三丰, 张无忌, 周芷若, 赵敏, 张强]
        //          name

        // 找出姓张，且是3个字的名字，存入到一个新集合中去。

        // 开始使用Stream流来解决这个需求。
        List<String> list2 = names.stream().filter(s -> s.startsWith("张"))
                .filter(a -> a.length()==3).collect(Collectors.toList());
        System.out.println(list2);
    }
}
```

实测依次输出 `[北河站, 北山站]`、`4`、`1`、`2`、`16`、`1`。筛选后的元素存放在收集得到的列表中，原列表仍有四项

## 2. 选择与数据结构匹配的入口

| 数据 | 获取流 | 流中的元素 |
|---|---|---|
| `List<T>` 或 `Set<T>` | `collection.stream()` | `T` |
| `Map<K,V>` | `map.keySet().stream()` | 键 `K` |
| `Map<K,V>` | `map.values().stream()` | 值 `V`，可重复 |
| `Map<K,V>` | `map.entrySet().stream()` | `Map.Entry<K,V>` |
| `String[]` | `Arrays.stream(tags)` 或 `Stream.of(tags)` | `String` |
| `int[]` | `Arrays.stream(stock)` | `IntStream` 中逐个 `int` |
| `int[]` | `Stream.of(stock)` | 一个 `int[]` 元素，结果类型为 `Stream<int[]>` |

Map 的三个入口都依附于原 Map，顺序取决于其实现。`HashMap` 和 `HashSet` 的迭代顺序没有保证。处理基本类型数组时，`IntStream` 提供 `sum()` 等直接计算的方法。

```java
public static void main(String[] args) {
        // 1、如何获取List集合的Stream流？
        List<String> names = new ArrayList<>();
        Collections.addAll(names, "张三丰","张无忌","周芷若","赵敏","张强");
        Stream<String> stream = names.stream();

        // 2、如何获取Set集合的Stream流？
        Set<String> set = new HashSet<>();
        Collections.addAll(set, "刘德华","张曼玉","蜘蛛精","马德","德玛西亚");
        Stream<String> stream1 = set.stream();
        stream1.filter(s -> s.contains("德")).forEach(s -> System.out.println(s));

        // 3、如何获取Map集合的Stream流？注意，Map无法直接获取Stream流
        Map<String, Double> map = new HashMap<>();
        map.put("古力娜扎", 172.3);
        map.put("迪丽热巴", 168.3);
        map.put("马尔扎哈", 166.3);
        map.put("卡尔扎巴", 168.3);

        Set<String> keys = map.keySet();
        Stream<String> ks = keys.stream();

        Collection<Double> values = map.values();
        Stream<Double> vs = values.stream();

        Set<Map.Entry<String, Double>> entries = map.entrySet();
        Stream<Map.Entry<String, Double>> kvs = entries.stream();
        kvs.filter(e -> e.getKey().contains("巴"))
                .forEach(e -> System.out.println(e.getKey()+ "-->" + e.getValue()));

        // 4、如何获取数组的Stream流？
        String[] names2 = {"张翠山", "东方不败", "唐大山", "独孤求败"};
        Stream<String> s1 = Arrays.stream(names2);
        Stream<String> s2 = Stream.of(names2);
    }
```

## 3. 流使用一次

流接上后续操作后，继续沿新的流变量使用。若已经调用了 `collect` 或 `count`，再次对同一管道执行终结操作通常会抛出 `IllegalStateException`。需要第二次计算时，从同一个源重新调用 `stream()`。执行期间应保持源稳定，也不要在 `filter` 或 `map` 中靠修改容器来积累结果。
