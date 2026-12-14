# Lecture 7：用 Deque 实现队列与栈

## Learning Objectives

- 使用同一个双端接口表示队列和栈。
- 按空容器时的返回约定选择读取或删除方法。

## 1. 队列与栈的出入方向

**队列（Queue）** 在先进先出（FIFO）的用法中从尾部加入、从头部移除。**栈（Stack）** 采用后进先出（LIFO），从同一端加入和移除。`Deque<E>` 支持操作两端，`LinkedList<E>` 实现了这个接口。

```text
队列   取出 ← [ 先到 | 后到 ] ← 加入
栈   加入与取出 ⇄ [ 栈顶 | 栈底 ]
```

| 意图 | 容器为空时返回 `null` | 容器为空时抛 `NoSuchElementException` |
| --- | --- | --- |
| 读队首或栈顶 | `peekFirst()`、`peek()` | `getFirst()`、`element()` |
| 移除队首或弹栈 | `pollFirst()`、`poll()` | `removeFirst()`、`pop()` |
| 读取或移除尾部 | `peekLast()`、`pollLast()` | `getLast()`、`removeLast()` |

队列用 `offerLast(e)` 或 `addLast(e)` 入队，栈用 `push(e)` 或 `addFirst(e)` 入栈。对可能有容量限制的 `Deque` 实现，`offerLast` 可以在无法插入时返回 `false`，`addLast` 此时抛出 `IllegalStateException`。

## 2. 从出队顺序验证行为

```java
import java.util.Deque;
import java.util.LinkedList;

public class DequeEndsDemo {
    public static void main(String[] args) {
        Deque<String> queue = new LinkedList<>();
        queue.offerLast("打印报告");
        queue.offerLast("打印发票");
        System.out.println(queue.pollFirst());
        System.out.println(queue.pollFirst());
        System.out.println(queue.pollFirst());

        Deque<String> undo = new LinkedList<>();
        undo.push("插入段落");
        undo.push("修改标题");
        System.out.println(undo.peek());
        System.out.println(undo.pop());
        System.out.println(undo.getFirst());
    }
}
```

队列依次输出 `打印报告`、`打印发票` 和 `null`。栈先查看、再弹出 `修改标题`，此时栈顶是 `插入段落`。避免把 `null` 当作业务元素加入双端队列，这样 `poll` 返回 `null` 就能明确表示没有任务。`ArrayDeque` 也提供相同的双端操作，且会拒绝 `null` 元素。
