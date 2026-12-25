# Lecture 8：Set 集合与 LinkedHashSet

## Learning Objectives

- 根据唯一性和迭代顺序选择 `Set` 的实现。
- 使用 `LinkedHashSet` 去重并保留首次出现的顺序。

## 1. 元素唯一性与迭代顺序是两件事

`Set` 无重复元素，无顺序，无索引，也就是说没有基于整数位置的 `get(i)`；添加重复元素时，`add` 返回 `false`，集合内容保持不变。判重和迭代顺序取决于实现。

| 实现 | 迭代顺序 | 如何判重 |
| --- | --- | --- |
| `HashSet` | API 未约定 | 哈希定位后判相等 |
| `LinkedHashSet` | 插入顺序 | 哈希定位后判相等 |
| `TreeSet` | 自然升序顺序或比较器指定的顺序 | 比较结果为 `0` |

`HashSet` 偶然按某种顺序输出时，业务仍需要显式选择有相应顺序保证的集合。              

```java
public static void main(String[] args) {
        // 1、创建一个Set集合的对象
        Set<Integer> set = new HashSet<>(); //  HashSet: 无序 不重复 无索引
    
        set.add(666);
        set.add(555);
        set.add(555);
        set.add(888);
        set.add(888);
        set.add(777);
        set.add(777);
        System.out.println(set);        // [888, 777, 666, 555]
    }
```
```java
public static void main(String[] args) {
        // 1、创建一个Set集合的对象
        Set<Integer> set = new LinkedHashSet<>(); //  有序 不重复 无索引

        set.add(666);
        set.add(555);
        set.add(555);
        set.add(888);
        set.add(888);
        set.add(777);
        set.add(777);
        System.out.println(set);        // [666, 555, 888, 777]
    }
```

```java
public static void main(String[] args) {
        // 1、创建一个Set集合的对象
        Set<Integer> set = new TreeSet<>(); //  可排序（升序） 不重复 无索引

        set.add(666);
        set.add(555);
        set.add(555);
        set.add(888);
        set.add(888);
        set.add(777);
        set.add(777);
        System.out.println(set);        // [555, 666, 777, 888]
    }
```

## 2. 哈希表负责查找，双向链接负责顺序

`LinkedHashSet` 在哈希结构之外维护一条串起所有元素的双向链表。每个元素之间按add顺序构建双向链表，挂在元素下的链表也有单链。查找和判重沿哈希路径，遍历则从最早加入的元素顺着链接走。同一元素再调用一次 `add` 会保留其位置，先删掉再加入则放到末尾。

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class OrderedDedupDemo {
    public static void main(String[] args) {
        List<String> visits = List.of("杭州", "苏州", "杭州", "宁波");
        Set<String> unique = new LinkedHashSet<>(visits);
        System.out.println(unique);

        System.out.println(unique.add("苏州"));
        unique.remove("杭州");
        unique.add("杭州");
        System.out.println(unique);
    }
}
```

初次去重得到 `[杭州, 苏州, 宁波]`。再次加入苏州返回 `false`，删除并重新加入杭州后得到 `[苏州, 宁波, 杭州]`。

## 3. 按业务需求选择容器

| 需要 | 常见选择 |
| --- | --- |
| 保留顺序和重复值，频繁按索引读取 | `ArrayList` |
| 保留序列，常在链表两端操作 | `LinkedList` |
| 元素唯一，常做成员判断 | `HashSet` |
| 元素唯一，按首次加入次序展示 | `LinkedHashSet` |
| 元素唯一，遍历同时需要排名或字典顺序 | `TreeSet`，并明确比较为零时如何判重 |
