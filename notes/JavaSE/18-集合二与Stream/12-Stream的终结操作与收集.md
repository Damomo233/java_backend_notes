# Lecture 12：Stream 的终结操作与收集

## Learning Objectives

- 选择遍历、计数、极值或收集来完成管道。
- 用 `Optional` 处理没有极值的情况。
- 明确转换为 Map 时的重复键策略，创建正确组件类型的数组。

## 1. 终结操作消耗管道

| 操作 | 结果或效果 |
|---|---|
| `forEach(action)` | 对元素执行动作，例如输出 |
| `forEachOrdered(action)` | 在流定义了遇见顺序时按该顺序执行 |
| `count()` | 元素个数，返回 `long` |
| `max(comparator)`、`min(comparator)` | 按比较器选择元素，返回 `Optional<T>` |
| `collect(collector)` | 按收集器定义的规则累积结果 |
| `toArray()`、`toArray(generator)` | 返回 `Object[]` 或由生成函数决定类型的数组 |

比较器定义了大小的含义。数据可能为空时，`max`、`min` 会返回 `Optional.empty()`。可以按需求使用 `ifPresent`、`orElse` 或 `orElseThrow`。直接调用 `get()` 在空结果时会抛出 `NoSuchElementException`。

## 2. 收集结果时保留业务规则

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;

class MeterResults {
    record Reading(String station, int power) {}

    static Map<String, Integer> maxByStation(List<Reading> data) {
        return data.stream().collect(Collectors.toMap(
                Reading::station, Reading::power, Integer::max));
    }

    public static void main(String[] args) {
        List<Reading> data = List.of(new Reading("北站", 12), new Reading("南站", 4),
                new Reading("北站", 18), new Reading("北站", 18));
        Comparator<Reading> byPower = Comparator.comparingInt(Reading::power);

        System.out.println(data.stream().filter(item -> item.power() >= 10).count());
        System.out.println(data.stream().max(byPower).map(Reading::power).orElse(0));
        System.out.println(data.stream().min(byPower).map(Reading::power).orElse(0));

        List<Reading> list = data.stream().collect(Collectors.toList());
        Set<Reading> set = data.stream().collect(Collectors.toSet());
        System.out.println(list.size() + " " + set.size());
        System.out.println(maxByStation(data).get("北站"));

        String[] stations = data.stream().map(Reading::station).distinct().toArray(String[]::new);
        System.out.println(Arrays.toString(stations));
    }
}
```

实测依次输出 `3`、`18`、`4`、`4 3`、`18` 和 `[北站, 南站]`。每次从原列表新建管道。`toList()` 收集器保留重复记录，`toSet()` 按元素相等性去重且不承诺迭代顺序。需要保留首次出现顺序的集合时，可以用 `Collectors.toCollection(LinkedHashSet::new)`。

### 2.1 两条记录生成同一个键

两参数 `Collectors.toMap(keyMapper, valueMapper)` 遇到重复键会抛出 `IllegalStateException`。即使先对整条记录 `distinct()`，北站 12 和北站 18 仍是不同对象，而它们映射到相同键。示例传入 `Integer::max`，令同一个站点保留较大读数。如果需要保留该站点的所有记录，可以使用 `Collectors.groupingBy(Reading::station)`。

### 2.2 构造有具体类型的数组

`toArray(String[]::new)` 把数组创建交给生成函数，长度由流决定。调用无参 `toArray()` 时得到的是 `Object[]`，即使元素全部是字符串也不能直接强转成 `String[]`。

### 2.3 收集器与 Stream.toList

`collect(Collectors.toList())` 的接口契约不保证返回列表的具体实现或可变性。Java 16 起的 `Stream.toList()` 返回不可修改列表。若明确需要可写的 `ArrayList`，可指定 `Collectors.toCollection(ArrayList::new)`。
