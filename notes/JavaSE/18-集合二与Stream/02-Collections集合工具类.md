# Lecture 2：Collections 集合工具类

## Learning Objectives

- 使用 `Collections` 批量添加、洗牌和排序。
- 用自然顺序与自定义规则分别排序。
- 判断操作是否要求列表可写，以及比较结果为零时会发生什么。

## 1. 添加与洗牌

**`Collections`** 是 `java.util` 中提供集合操作的工具类。`Collection<E>` 描述容器遵守的接口，`Collections` 则提供静态方法来操作容器。

| 操作 | 参数与效果 |
|---|---|
| `Collections.addAll(target, elements...)` | 逐个向目标 `Collection` 添加元素，返回集合是否发生变化 |
| `Collections.shuffle(list)` | 随机重排原 `List`，保留原来的元素和数量 |
| `Collections.shuffle(list, random)` | 使用指定随机源，适合构造可复现的演示 |
| `Collections.sort(list)` | 按元素的自然顺序就地排序 |
| `Collections.sort(list, comparator)` | 根据给定的比较规则就地排序 |

`addAll` 要求目标支持添加。`shuffle` 与 `sort` 需要能替换列表中的元素，`List.of(...)` 创建的不可修改列表不适用。`Arrays.asList(...)` 支持替换元素，排序会同步反映到它使用的原数组，但它的长度固定。

## 2. 比较器与稳定排序

### 2.1 自然顺序和业务顺序

类型实现 `Comparable<T>` 时，`compareTo` 定义自然顺序。例如 `String` 可以按自身的字典顺序排序。需要按任务的优先级、价格等不同标准排列时，可以传入 `Comparator<T>`。比较结果的正负决定先后，零表示在当前规则下同一排序位置。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Random;

class CollectionOperations {
    record Job(String name, int urgency) {}

    public static void main(String[] args) {
        List<Integer> batches = new ArrayList<>();
        Collections.addAll(batches, 30, 10, 20, 10);
        Collections.shuffle(batches, new Random(13));
        Collections.sort(batches);
        System.out.println(batches);

        List<Job> jobs = new ArrayList<>(Arrays.asList(
                new Job("打包", 2), new Job("核对", 1), new Job("归档", 2)));
        Collections.sort(jobs, Comparator.comparingInt(Job::urgency));
        for (Job job : jobs) {
            System.out.println(job.name());
        }
    }
}
```

在 JDK 17 实测输出 `[10, 10, 20, 30]`，任务顺序为核对、打包、归档。`Job` 用 `record` 表示简单的数据对象。

### 2.2 稳定性与比较溢出

`Collections.sort` 保证**稳定排序（Stable Sort）**。打包和归档的优先级相同，排序后仍按它们在输入中的相对次序出现。排序会保留两项，重复项数量也保持原样。

整数比较可用 `Integer.compare(a, b)` 或 `Comparator.comparingInt(...)`，避免用 `a - b` 时出现溢出。若同优先级也要按名称排序，可以继续调用 `thenComparing(Job::name)`。
