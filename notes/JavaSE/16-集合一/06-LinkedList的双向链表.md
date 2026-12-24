# Lecture 6：LinkedList 的双向链表

## Learning Objectives

- 读懂双向链表节点间的前驱和后继关系。
- 分开估算寻找节点与更新链接的成本。

## 1. 节点通过引用相连

**单向链表（Singly Linked List）** 的节点保存元素和下一个节点的引用。**双向链表（Doubly Linked List）** 又为每个节点增加前一个节点的引用，从而可以向两个方向遍历（上一个元素地址 + value + 下一个元素地址）。`LinkedList` 还保有首、尾节点引用。

```text
first                         last
  ↓                             ↓
null ← [ A ] ⇄ [ B ] ⇄ [ C ] → null
```

删除已找到的中间节点 `B` 时，将 `A.next` 接到 `C`，把 `C.prev` 接到 `A`。插入新节点时，需要更新新节点和两侧邻居的引用。添加或删除首尾元素时还要更新 `first` 或 `last`。空链表没有首尾节点，最后一个节点被移除后，两端都回到空状态。     

总结：链表的搜索相对较慢，无论是根据index还是value因为都得从头/尾部开查，但对于靠近首尾的元素极快因为java的LinkedList是双向链表。增删较快。     

| 方法名称 | 说明 |
|---|---|
| `public void addFirst(E e)` | 在该列表开头插入指定的元素 |
| `public void addLast(E e)` | 将指定的元素追加到此列表的末尾 |
| `public E getFirst()` | 返回此列表中的第一个元素 |
| `public E getLast()` | 返回此列表中的最后一个元素 |
| `public E removeFirst()` | 从此列表中删除并返回第一个元素 |
| `public E removeLast()` | 从此列表中删除并返回最后一个元素 |

## 2. 定位与增删的成本

| 操作 | `LinkedList` 的行为 |
| --- | --- |
| 获取或修改首尾元素 | 直接访问两端，`O(1)` |
| `get(i)`、`add(i, e)`、`remove(i)` | 从较近的一端沿节点定位。中间位置最坏 `O(n)`，定位后的链接调整是 `O(1)` |
| 用迭代器扫描 | 游标沿链接逐步推进，整个遍历 `O(n)` |
| 循环调用 `get(i)` 扫完整个列表 | 每轮重新定位，累计 `O(n²)` |

### 2.1 在游标附近修改列表

```java
import java.util.LinkedList;
import java.util.List;
import java.util.ListIterator;

public class LinkedNodesDemo {
    public static void main(String[] args) {
        LinkedList<String> stops = new LinkedList<>(List.of("东站", "施工段", "西站"));
        ListIterator<String> cursor = stops.listIterator();
        while (cursor.hasNext()) {
            if (cursor.next().equals("施工段")) {
                cursor.remove();
                cursor.add("接驳点");
                break;
            }
        }

        stops.addFirst("始发站");
        stops.addLast("终点站");
        System.out.println(stops);
    }
}
```

输出 `[始发站, 东站, 接驳点, 西站, 终点站]`。游标先找到目标，随后两次编辑都在游标附近完成。频繁按索引读取时 `ArrayList` 更适合。顺序扫描中需要通过现有游标频繁编辑时，双向链表可省去数组搬移。
