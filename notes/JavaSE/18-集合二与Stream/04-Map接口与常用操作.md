# Lecture 4：Map 接口与常用操作

## Learning Objectives

- 按业务含义决定键与值的类型。
- 区分新增映射、覆盖旧值、缺少键和显式空值。
- 使用批量写入、删除与查询方法维护一张映射表。

## 1. 用键查找值

### 1.1 Map 集合体系结构

```mermaid
flowchart TD
    A["Map&lt;K, V&gt;"] --> B["HashMap&lt;K, V&gt;"]
    A --> C["..."]
    A --> D["TreeMap&lt;K, V&gt;"]
    B --> E["LinkedHashMap&lt;K, V&gt;"]

    classDef interfaceStyle fill:#E3F2FD,stroke:#2196F3,stroke-width:2px,color:#000
    classDef implementationStyle fill:#FFEBEE,stroke:#E57373,stroke-width:2px,color:#000

    class A interfaceStyle
    class B,C,D,E implementationStyle
```

- 🔵 蓝色：接口（Interface）
- 🔴 红色：实现类（Implementation Class）
- `K`：Key，键的类型
- `V`：Value，值的类型

**映射（Map）** 是双列集合，表示把一个键关联到一个值，又称作**键值对集合**，输出格式为{key1 = val1，key2 = val2...}。例如 `Map<String, Integer>` 可以把商品编号关联到库存。相同键最多有一个关联值，所有键不能重复，不同键可以关联相同库存。`size()` 返回当前映射条数，`get(key)` 按键查找。

`Map<K, V>` 提供共用操作。哈希表、插入顺序和键排序由实现决定。声明 `Map<String, Integer> stock = new LinkedHashMap<>()` 时，左边给出键值类型，右边决定迭代时的顺序。

### 1.2 Map 集合体系的特点


| 集合 | 有序性 | 键可否重复 | 值可否重复 | 有无索引 | 底层结构 |
|---|---|---|---|---|---|
| **HashMap**（最常用） | 无序 | 不可重复 | 可重复 | 无索引 | 数组 + 链表 + 红黑树 |
| **LinkedHashMap** | 有序（默认按插入顺序） | 不可重复 | 可重复 | 无索引 | 哈希表 + 双向链表 |
| **TreeMap** | 默认按键的自然顺序升序排列 | 不可重复 | 可重复 | 无索引 | 红黑树 |

## 2. 新增、覆盖和查询

| 方法 | 行为 |
|---|---|
| `put(k, v)` | 写入映射，返回先前的值，先前无映射时返回 `null` |
| `get(k)` | 返回键对应的值，缺键时返回 `null` |
| `getOrDefault(k, fallback)` | 缺键时返回默认值，已有键沿用其值 |
| `containsKey(k)` | 判断映射是否存在，值可以为 `null`，取决于实现 |
| `containsValue(v)` | 判断值是否出现，多个键可以指向同一个值 |
| `remove(k)` | 删除该键与值的映射，返回旧值或 `null` |
| `putAll(other)` | 复制另一张映射表的条目，同键覆盖 |
| `clear()`、`isEmpty()` | 清空映射、判断映射是否为空 |

```java
import java.util.LinkedHashMap;
import java.util.Map;

class InventoryLookup {
    public static void main(String[] args) {
        Map<String, Integer> stock = new LinkedHashMap<>();
        stock.put("A12", 4);
        System.out.println(stock.put("A12", 7)); // 返回修改前的库存
        stock.put("B30", null);                  // 商品已登记，库存未知

        System.out.println(stock.get("B30"));
        System.out.println(stock.containsKey("B30"));
        System.out.println(stock.getOrDefault("B30", 0));
        System.out.println(stock.getOrDefault("C41", 0));

        stock.putAll(Map.of("A12", 9));
        System.out.println(stock.remove("A12"));
        System.out.println(stock.size());
    }
}
```

实测依次输出 `4`、`null`、`true`、`null`、`0`、`9`、`1`。`LinkedHashMap` 允许空值，`Map.of(...)` 创建的映射只接受非空键和值，而且禁止写入。

### 2.1 缺键和已登记但未知

`get("B30")` 和 `get("C41")` 都会得到 `null`，但只有 `B30` 已登记。若业务需要区分，用 `containsKey` 补充判断。`getOrDefault` 只处理缺键。直接把可能为 `null` 的 `Integer` 赋给 `int` 会触发自动拆箱失败。

### 2.2 查看当前映射

`keySet()` 提供键集合，`values()` 提供值集合视图。`values()` 的类型是 `Collection<V>`，它允许看见重复的值。需要同时查看键和值时，使用 `entrySet()` 返回的键值对视图。
