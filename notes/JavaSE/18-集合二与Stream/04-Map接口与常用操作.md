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
public class MapTest1 {
    public static void main(String[] args) {
        // Map<String, Integer> map = new HashMap<>(); // 一行经典代码。 按照键 无序，不重复，无索引。
        Map<String, Integer> map = new LinkedHashMap<>(); // 有序，不重复，无索引。
        map.put("手表", 100);
        map.put("手表", 220); // 后面重复的数据会覆盖前面的数据（键）
        map.put("手机", 2);
        map.put("Java", 2);
        map.put(null, null);
        System.out.println(map);        // {手表=220, 手机=2, Java=2, null=null}

        Map<Integer, String> map1 = new TreeMap<>(); // 可排序，不重复，无索引
        map1.put(23, "Java");
        map1.put(23, "MySQL");
        map1.put(19, "李四");
        map1.put(20, "王五");
        System.out.println(map1);     
    }
}    
```

具体方法使用如下：
```java
public class MapTest2 {
    public static void main(String[] args) {
        // 1.添加元素: 无序，不重复，无索引。
        Map<String, Integer> map = new HashMap<>();
        map.put("手表", 100);
        map.put("手表", 220);
        map.put("手机", 2);
        map.put("Java", 2);
        map.put(null, null);
        System.out.println(map);
        // map = {null=null, 手表=220, Java=2, 手机=2}

        // 2.public int size():获取集合的大小
        System.out.println(map.size());

        // 3、public void clear():清空集合
        //map.clear();
        //System.out.println(map);

        // 4.public boolean isEmpty(): 判断集合是否为空，为空返回true ,反之！
        System.out.println(map.isEmpty());

        // 5.public V get(Object key)：根据键获取对应值
        int v1 = map.get("手表");
        System.out.println(v1); //220
        System.out.println(map.get("手机")); // 2
        System.out.println(map.get("张三")); // null

        // 6. public V remove(Object key)：根据键删除整个元素(删除键会返回键的值)
        System.out.println(map.remove("手表")); //220
        System.out.println(map);        

        // 7.public  boolean containsKey(Object key): 判断是否包含某个键 ，包含返回true ,反之
        System.out.println(map.containsKey("手表")); // false
        System.out.println(map.containsKey("手机")); // true
        System.out.println(map.containsKey("java")); // false
        System.out.println(map.containsKey("Java")); // true

        // 8.public boolean containsValue(Object value): 判断是否包含某个值。
        System.out.println(map.containsValue(2)); // true
        System.out.println(map.containsValue("2")); // false

        // 9.public Set<K> keySet(): 获取Map集合的全部键。
        Set<String> keys = map.keySet();    
        System.out.println(keys);       // [null, Java, 手机]

        // 10.public Collection<V> values(); 获取Map集合的全部值。
        Collection<Integer> values = map.values();  
        System.out.println(values);     //  [null, 2, 2]

        // 11.把其他Map集合的数据倒入到自己集合中来。(拓展)
        Map<String, Integer> map1 = new HashMap<>();
        map1.put("java1",  10);
        map1.put("java2",  20);
        Map<String, Integer> map2 = new HashMap<>();
        map2.put("java3",  10);
        map2.put("java2",  222);
        map1.putAll(map2); // putAll：把map2集合中的元素全部倒入一份到map1集合中去。
        System.out.println(map1);       // {java3=10, java2=222, java1=10}， 后来的java2覆盖了前面的
        System.out.println(map2);       // {java3=10, java2=222}
    }
}    
```
