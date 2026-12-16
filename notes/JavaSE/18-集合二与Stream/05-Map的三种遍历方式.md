# Lecture 5：Map 的三种遍历方式

## Learning Objectives

- 按所需数据选择 `keySet()`、`entrySet()` 或 `forEach()`。
- 理解 `BiConsumer` 如何接收键和值。
- 使用映射视图进行安全删除。

## 1. 选择合适的遍历单位

| 方式 | 每次处理的数据 | 适用场景 |
|---|---|---|
| `keySet()` | 一个键 `K`，需要值时用 `get(key)` | 主要处理键，按条件读取值 |
| `entrySet()` | 一个 `Map.Entry<K,V>` | 同时需要键和值，或需要迭代器进行删除 |
| `forEach((key, value) -> ...)` | 交给 `BiConsumer` 的两个参数 | 简洁地对每一对执行操作 |

`forEach` 中的双参数 Lambda 实现 `BiConsumer.accept(k, v)`。`Map` 的默认实现以键值对为单位，具体实现类可以覆盖默认方法。只需处理值时可以直接遍历 `values()`。

## 2. 对同一张映射表遍历

```java
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Set;

class DeliveryTraversal {
    public static void main(String[] args) {
        Map<String, Integer> boxes = new LinkedHashMap<>();
        boxes.put("东站", 2);
        boxes.put("西站", 0);
        Set<String> liveKeys = boxes.keySet();

        for (String station : liveKeys) {
            System.out.println(station + "=" + boxes.get(station));
        }

        for (Iterator<Map.Entry<String, Integer>> it = boxes.entrySet().iterator();
                it.hasNext(); ) {
            Map.Entry<String, Integer> entry = it.next();
            if (entry.getValue() == 0) {
                it.remove();
            }
        }

        boxes.forEach((station, count) -> System.out.println(station + " 剩余 " + count));
        System.out.println(liveKeys);
    }
}
```

实测先输出 `东站=2` 和 `西站=0`。删除零件数的记录后，`forEach` 仅输出 `东站 剩余 2`，原来取得的键视图也变为 `[东站]`。

### 2.1 视图随原 Map 变化

`keySet()`、`values()` 和 `entrySet()` 关联着原映射。例如在可修改的映射中，从键视图移除已有键也会移除对应映射。需要独立保存当前键时，可用 `new ArrayList<>(map.keySet())` 复制。

### 2.2 遍历中的结构变动

增强 `for` 和 `Map.forEach` 执行期间，应避免直接调用 `map.put` 添加新键或调用 `map.remove` 删除键。普通实现可能抛出 `ConcurrentModificationException`。示例通过同一个迭代器调用 `remove()`，每次 `next()` 后最多删除一次。迭代顺序随所选 Map 实现而定。
