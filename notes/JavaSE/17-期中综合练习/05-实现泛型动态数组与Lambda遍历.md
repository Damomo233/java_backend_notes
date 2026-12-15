# Lecture 5：实现泛型动态数组与 Lambda 遍历

## Learning Objectives

- 维护动态数组的容量、逻辑大小与有效索引。
- 实现尾部追加、读取、删除和回调遍历。
- 用边界用例检查扩容和左移是否保留正确的元素顺序。

## Prerequisites

了解数组、泛型、`Arrays.copyOf` 和函数式接口。

## 1. 维护有效区间

用 `Object[]` 保存元素，`size` 记录已添加数量。`0 <= size <= elements.length` 始终成立。`[0, size)` 是有效区间，其他位置属于备用容量。由于 Java 不允许直接创建 `new E[]`，把数组藏在类内，通过 `add(E)` 约束写入类型，读取时在一个位置完成转换。

### 1.1 扩容与删除

- 追加时若数组已满，首轮分配 4 格，之后在旧容量的基础上增加一半。本例把增长策略当作实现细节；调用者按 `size()` 判断可读范围。
- 删除下标 `index` 时，右侧 `size - index - 1` 个元素连续左移一格。`System.arraycopy` 支持同一个数组内部的重叠复制。逻辑大小减一后清空旧末尾槽位，释放数组对该对象的多余引用。
- `Consumer<? super E>` 将每个元素依次交给调用方，可接收 Lambda、方法引用或兼容的 `Consumer`。这里的回调应避免在遍历途中增删同一个容器。

## 2. 实现并运行一个最小容器

```java
import java.util.Arrays;
import java.util.Objects;
import java.util.function.Consumer;

class CompactList<E> {
    private Object[] elements = new Object[0];
    private int size;

    void add(E element) {
        if (size == elements.length) {
            int nextCapacity = size == 0 ? 4 : Math.addExact(size, size / 2);
            elements = Arrays.copyOf(elements, nextCapacity);
        }
        elements[size] = element;
        size++;
    }

    @SuppressWarnings("unchecked")
    E get(int index) {
        Objects.checkIndex(index, size);
        return (E) elements[index];
    }

    E remove(int index) {
        E removed = get(index);
        int toMove = size - index - 1;
        if (toMove > 0) {
            System.arraycopy(elements, index + 1, elements, index, toMove);
        }
        size--;
        elements[size] = null;
        return removed;
    }

    int size() {
        return size;
    }

    void forEach(Consumer<? super E> action) {
        Objects.requireNonNull(action);
        for (int i = 0; i < size; i++) {
            action.accept(get(i));
        }
    }

    public static void main(String[] args) {
        CompactList<String> names = new CompactList<>();
        for (String item : new String[] {"青", "蓝", "白", "灰", "紫"}) {
            names.add(item);
        }
        System.out.println(names.remove(1));
        System.out.println(names.size());
        names.forEach(System.out::println);
    }
}
```

第五次追加触发扩容，删除第 2 项后先输出 `蓝` 和 `4`，随后遍历得到 `青、白、灰、紫`。再检查空容器读取、删除末尾、删除后追加和 `get(size())`。即使底层还有空位，`size()` 也已经在有效区间之外。单次扩容和删除靠前的元素可能耗时 `O(n)`，按比例扩容时尾部追加的摊还耗时为 `O(1)`。
