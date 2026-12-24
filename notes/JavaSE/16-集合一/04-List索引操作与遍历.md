# Lecture 4：List 的索引操作与遍历

## Learning Objectives

- 按索引读取、插入、替换与删除元素，并检查合法边界。
- 判断 `List<Integer>` 上 `remove` 的两个重载各删什么。

## 1. 位置与元素可以分别操作

**列表（List）** 维护元素序列，允许值重复。索引从 `0` 开始，会随前方元素的插入和移除而变化。两次添加相同的值仍会占据两个位置。

| 调用 | 合法索引 | 行为 |
| --- | --- | --- |
| `get(i)` | `0 ≤ i < size()` | 返回该位置的元素 |
| `set(i, e)` | `0 ≤ i < size()` | 替换元素并返回旧值，长度保持不变 |
| `add(i, e)` | `0 ≤ i ≤ size()` | 插入元素，原来从 `i` 开始的元素后移，等于 `size()` 时追加 |
| `remove(i)` | `0 ≤ i < size()` | 移除并返回该位置的元素，后续元素前移 |

越界会抛出 `IndexOutOfBoundsException`。空列表的 `add(0, e)` 合法，`get(0)`、`set(0, e)` 和按索引的 `remove(0)` 会越界。        

```java
public static void main(String[] args) {
        // 1.创建一个ArrayList集合对象（有序、可重复、有索引）
        List<String> list = new ArrayList<>();  // 一行经典代码
        list.add("蜘蛛精");
        list.add("至尊宝");
        list.add("至尊宝");
        list.add("牛夫人");
        System.out.println(list); // [蜘蛛精, 至尊宝, 至尊宝, 牛夫人]

        // 2.public void add(int index, E element): 在某个索引位置插入元素。
        list.add(2, "紫霞仙子");
        System.out.println(list);

        // 3.public E remove(int index): 根据索引删除元素,返回被删除元素
        System.out.println(list.remove(2));
        System.out.println(list);

        // 4.public E get(int index): 返回集合中指定位置的元素。
        System.out.println(list.get(3));

        // 5.public E set(int index, E element): 修改索引位置处的元素,修改成功后，会返回原来的数据
        System.out.println(list.set(3, "牛魔王"));
        System.out.println(list);
    }
```


## 2. 按遍历需求选择循环

| 需求 | 写法 |
| --- | --- |
| 需要位置，且列表支持高效随机访问 | 普通 `for` 配合 `get(i)` |
| 需要控制遍历，或通过游标删除当前项 | 显式 `Iterator` |
| 顺序读取元素并在需要时提前退出 | 增强 `for` |
| 对所有元素执行一个动作 | `list.forEach(action)` |

`ArrayList` 适合按索引循环。`LinkedList` 每次 `get(i)` 都要沿链接定位，完整扫描优先使用增强 `for` 或迭代器。

```java
public static void main(String[] args) {
    List<String> list = new ArrayList<>();
    list.add("糖宝宝");
    list.add("蜘蛛精");
    list.add("至尊宝");

    //（1）for循环
    for (int i = 0; i < list.size(); i++) {
        // i = 0 1 2
        String s = list.get(i);
        System.out.println(s);
    }

    //（2）迭代器。
    Iterator<String> it = list.iterator();
    while (it.hasNext()) {
        System.out.println(it.next());
    }

    //（3）增强for循环（foreach遍历）
    for (String s : list) {
        System.out.println(s);
    }

    //（4）JDK 1.8开始之后的Lambda表达式
    list.forEach(s -> {
        System.out.println(s);
    });
}

```
