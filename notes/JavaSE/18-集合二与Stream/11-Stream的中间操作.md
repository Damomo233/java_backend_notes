# Lecture 11：Stream 的中间操作

## Learning Objectives

- 组合过滤、排序和截取完成排名与选取。
- 选择在对象层还是字段层去重。
- 合并两条流并理解操作顺序如何改变结果。

## 1. 筛选、排序与截取

| 操作 | 对下游的影响 |
|---|---|
| `filter(predicate)` | 只传递条件为真的元素 |
| `sorted()` 或 `sorted(comparator)` | 按元素自然顺序或给定规则排序 |
| `limit(n)` | 保留至多前 `n` 项 |
| `skip(n)` | 跳过前 `n` 项，元素不足时得到空流 |
| `map(mapper)` | 将每个输入元素变换为一个输出元素，类型可以变化 |
| `distinct()` | 按当前元素的相等性去重 |

取最高的三项时，先按降序 `sorted`，再 `limit(3)`。两步交换后会先截取输入的前三项，只在这三项中排序。`limit` 和 `skip` 需要非负数量。若要取最低两项，使用升序 `sorted` 后 `limit(2)` 可以自然覆盖元素不足两项的情况。

## 2. 在需要的层级去重

```java
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

class ReadingPipeline {
    record Reading(String station, int level) {}

    public static void main(String[] args) {
        List<Reading> readings = List.of(new Reading("北站", 82), new Reading("南站", 72),
                new Reading("北站", 95), new Reading("北站", 82), new Reading("东站", 50));

        Comparator<Reading> byLevel = Comparator.comparingInt(Reading::level).reversed();
        List<String> leadingStations = readings.stream()
                .filter(item -> item.level() >= 70)
                .sorted(byLevel)
                .map(Reading::station)
                .distinct()
                .limit(2)
                .collect(Collectors.toList());
        System.out.println(leadingStations);

        System.out.println(readings.stream().distinct().count());
        System.out.println(readings.stream().map(Reading::station).distinct().count());
        System.out.println(Stream.concat(Stream.of("北站", "南站"), Stream.of("南站", "东站"))
                .distinct().collect(Collectors.toList()));
    }
}
```

使用 JDK 17 实测依次输出 `[北站, 南站]`、`4`、`3` 和 `[北站, 南站, 东站]`。排序后先映射并去重，再截取，才能得到两个不同站点。若排序后直接 `limit(2)`，结果中的两条记录都来自北站。

### 2.1 对象相等与字段相等

直接调用 `distinct()` 按对象的 `equals` 语义判断。`Reading` 相等要求站点和读数都相同，因此同站点两次不同读数会保留。`map(Reading::station).distinct()` 以站名字符串为当前元素，只保留一个相同站名。给自定义类型定义相等性时，要配套实现一致的 `hashCode`。对于有遇见顺序的流，去重保留首次出现的代表元素。

### 2.2 拼接与全局去重

静态方法 `Stream.concat(first, second)` 生成一条拼接流，先连接第一条流的元素，再连接第二条流的元素。需要跨流消除重复时，把 `distinct` 放在拼接之后。拼接后沿新流继续处理。
