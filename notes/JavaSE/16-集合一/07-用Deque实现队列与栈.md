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

| 意图 | 队列 | 栈 |
| --- | --- | --- |
| 添加元素 | `addLast` | `addFirst()`、`push()` |
| 移除元素 | `removeFirst` | `removeFirst()`、`pop()` |



## 2. 从出队顺序验证行为
注意，队列和栈调用都是linkedlist类里的方法，不要搞多态

```java
import java.util.Deque;
import java.util.LinkedList;

public static void main(String[] args) {
        // 1、创建一个队列。
        LinkedList<String> queue = new LinkedList<>();
        // 入队
        queue.addLast("第1号人");
        queue.addLast("第2号人");
        queue.addLast("第3号人");
        queue.addLast("第4号人");
        System.out.println(queue);      // [第1号人, 第2号人, 第3号人, 第4号人]
        // 出队
        System.out.println(queue.removeFirst());        // 第1号人
        System.out.println(queue.removeFirst());        // 第2号人
        System.out.println(queue.removeFirst());        // 第3号人
        System.out.println(queue);                      // [第4号人]
        System.out.println("--------------------------------------------------");
        // 2、创建一个栈对象。
        LinkedList<String> stack = new LinkedList<>();
        // 压栈(push)
        stack.push("第1颗子弹");    // 源码就是addFirst()
        stack.push("第2颗子弹");
        stack.push("第3颗子弹");
        stack.push("第4颗子弹");
        System.out.println(stack);      // [第4颗子弹, 第3颗子弹, 第2颗子弹, 第1颗子弹]
        // 出栈(pop)
        System.out.println(stack.pop());        // 源码就是removeFirst()
        System.out.println(stack.pop());
        System.out.println(stack);          // [第2颗子弹, 第1颗子弹]
    }
```


