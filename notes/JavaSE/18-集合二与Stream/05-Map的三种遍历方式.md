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

## 2. 不同方式的遍历

增强for循环遍历keyset
```java
public class MapTest1 {
    public static void main(String[] args) {
        // 准备一个Map集合。
        Map<String, Double> map = new HashMap<>();
        map.put("蜘蛛精", 162.5);
        map.put("蜘蛛精", 169.8);
        map.put("紫霞", 165.8);
        map.put("至尊宝", 169.5);
        map.put("牛魔王", 183.6);
        System.out.println(map);
        // map = {蜘蛛精=169.8, 牛魔王=183.6, 至尊宝=169.5, 紫霞=165.8}

        // 1、获取Map集合的全部键
        Set<String> keys = map.keySet();
        // System.out.println(keys);
        // [蜘蛛精, 牛魔王, 至尊宝, 紫霞]
        //         key
        // 2、遍历全部的键，根据键获取其对应的值
        for (String key : keys) {
            // 根据键获取对应的值
            double value = map.get(key);
            System.out.println(key + "=====>" + value);
        }
    }
}
```

```java
public class MapTest2 {
    public static void main(String[] args) {
        Map<String, Double> map = new HashMap<>();
        map.put("蜘蛛精", 169.8);
        map.put("紫霞", 165.8);
        map.put("至尊宝", 169.5);
        map.put("牛魔王", 183.6);
        System.out.println(map);
        // map = {蜘蛛精=169.8, 牛魔王=183.6, 至尊宝=169.5, 紫霞=165.8}
        // entries = [(蜘蛛精=169.8), (牛魔王=183.6), (至尊宝=169.5), (紫霞=165.8)]
        //                                                         entry

        // 1、调用Map集合提供entrySet方法，把Map集合转换成键值对类型的Set集合
        Set<Map.Entry<String, Double>> entries = map.entrySet();
        for (Map.Entry<String, Double> entry : entries) {
            String key = entry.getKey();
            double value = entry.getValue();
            System.out.println(key + "---->" + value);
        }
    }
}
```     

lambda表达式：forEach方法
```java
map.forEach(( k,  v) -> {
              System.out.println(k + "---->" + v);
        });
```
这个方法用的多，底层原理实现相当于entrySet方法


### 2.1 视图随原 Map 变化

`keySet()`、`values()` 和 `entrySet()` 关联着原映射。例如在可修改的映射中，从键视图移除已有键也会移除对应映射。需要独立保存当前键时，可用 `new ArrayList<>(map.keySet())` 复制。

### 2.2 遍历中的结构变动

增强 `for` 和 `Map.forEach` 执行期间，应避免直接调用 `map.put` 添加新键或调用 `map.remove` 删除键。普通实现可能抛出 `ConcurrentModificationException`。示例通过同一个迭代器调用 `remove()`，每次 `next()` 后最多删除一次。迭代顺序随所选 Map 实现而定。
