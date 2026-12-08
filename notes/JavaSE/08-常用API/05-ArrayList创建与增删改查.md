# Lecture 5：ArrayList 创建与增删改查

## Learning Objectives

- 用泛型指定列表的元素类型，区分元素数量和内部容量。
- 根据方法返回值选择读取、插入、覆盖和删除操作。
- 判断 `ArrayList<Integer>` 的两个 `remove` 重载。

## Prerequisites

会声明和遍历数组，理解索引、构造器和方法重载。

## 1. 可变大小的列表

**ArrayList** 是通过可扩容数组实现的有序列表。与数组相比，**集合大小可变，**开发中用的更多。元素按位置排列，允许重复值和 `null`。数组创建后长度固定，`ArrayList` 的元素数会随插入和删除变化。内部容量表示当前能容纳多少元素，`size()` 返回现有元素数。

`new ArrayList<String>(10)` 创建的仍是空列表，直接访问索引 0 会越界。尖括号内指定元素类型，`new ArrayList<>()` 可以从赋值目标推断右侧的类型参数。基本类型要用包装类，例如使用 `ArrayList<Integer>` 保存整数。

## 2. 创建Arraylist的对象       

Arraylist list1 = new Arraylist() //任意数据类型都可以是list1的元素
Arraylist<String> list2 = new Arraylist<String>() //只有String类型可以是list2的元素
Arraylist<String> list2 = new Arraylist<>()     // 从jdk1.7开始可以这么写，也推荐这么写

## 3. 常用方法和索引范围

| 方法 | 效果 | 返回值 |
| --- | --- | --- |
| `add(e)` | 在末尾追加，e代表可添加所有类型的数据 | `true` |
| `add(i, e)` | 插入到位置 `i`，后续元素右移 | 无 |
| `get(i)` | 读取位置 `i` | 该位置的元素 |
| `set(i, e)` | 替换已存在的元素，大小不变 | 被替换的旧元素 |
| `remove(i)`，其中 `i` 为 `int` | 删除该位置的元素，后续元素左移 | 被删除的元素 |
| `remove(object)` | 删除第一个相等元素，后续元素左移 | 是否找到并删除 |
| `size()` / `isEmpty()` | 查询元素数 / 是否为空 | `int` / `boolean` |

`get`、`set` 和按索引删除都要求 `0 <= i < size()`。插入允许 `i == size()`，此时等同于追加。索引越界会抛出 `IndexOutOfBoundsException`。

## 3. 操作过程与删除重载

```java
import java.util.ArrayList;

public class ListOperations {
    public static void main(String[] args) {
        ArrayList<String> shelves = new ArrayList<>();
        shelves.add("Map");
        shelves.add("Tools");
        shelves.add(1, "Local");
        System.out.println(shelves.get(1));
        System.out.println(shelves.set(2, "Repair"));
        System.out.println(shelves.remove(0));
        System.out.println(shelves.remove("Lost"));
        System.out.println(shelves + " / " + shelves.size());

        ArrayList<Integer> codes = new ArrayList<>();
        codes.add(1);
        codes.add(8);
        codes.add(1);
        System.out.println(codes.remove(1));
        System.out.println(codes.remove(Integer.valueOf(1)));
        for (int i = 0; i < codes.size(); i++) {
            System.out.println(codes.get(i));
        }
    }
}
```

运行输出如下。

```text
Local
Tools
Map
false
[Local, Repair] / 2
8
true
1
```

第一次对 `codes` 调用 `remove` 时，实参 `1` 是 `int`，删除的是索引 1 处的 `8`。第二次传入 `Integer` 对象，列表删除第一个值为 1 的元素。
