# Lecture 2：迭代器、增强 for 与 forEach

## Learning Objectives

- 说明 `hasNext()` 与 `next()` 如何配合推进遍历。
- 根据是否需要控制流程，选择显式迭代器、增强 `for` 或 `forEach`。

## 1. 迭代器逐个读取元素
Collection还没有关注索引问题，所以遍历方式里无普通for循环。

**迭代器（Iterator）** 维护一次遍历的当前位置。集合通过 `iterator()` 返回游标对象，新游标从首个可读元素之前开始。`hasNext()` 只检查后面是否还有元素，`next()` 取出后移到下一个位置。空集合上 `hasNext()` 立即返回 `false`，耗尽后继续 `next()` 会抛出 `NoSuchElementException`。循环体里无意中调用两次 `next()` 会跳过元素，还可能在尾部越界。      

```java
    public static void main(String[] args) {
        Collection<String> c = new ArrayList<>();
        c.add("赵敏");
        c.add("小昭");
        c.add("素素");
        System.out.println(c);
        // c = [赵敏, 小昭, 素素]
        //                       it

        // 使用迭代器遍历集合
        // 1、从集合对象中获取迭代器对象。
        Iterator<String> it = c.iterator();
       System.out.println(it.next());       // 赵敏
       System.out.println(it.next());       // ...
       System.out.println(it.next());
        // System.out.println(it.next()); // 出现异常的
    }
```
使用循环结合迭代器自动遍历集合。注意取一个数打印一次，不要取两遍it.next()，非next()倍数个的元素会越界
```java
Collection<String> c = new ArrayList<>();
        c.add("赵敏");
        c.add("小昭");
        c.add("素素");
        System.out.println(c);
        // c = [赵敏, 小昭, 素素]

while (it.hasNext()){
    String ele = it.next();
    System.out.println(ele);

}
```

## 2. 增强 for 遍历集合与数组

`for (元素类型 变量 : 容器)` 将每次取得的元素交给循环变量。遍历 `Iterable` 时由 Java 使用迭代器，遍历数组时按索引读取。重新给循环变量赋值只改变局部变量。如果元素是可变对象，可以通过该变量调用对象方法修改对象状态。

增强for可用于集合和数组，用于数组时相当于for循环的便捷写法。快速写法为容器名.for(不是.fori)

```java
public static void main(String[] args) {
        Collection<String> c = new ArrayList<>();
        c.add("赵敏");
        c.add("小昭");
        c.add("素素");
        c.add("灭绝");
        System.out.println(c);
        // c = [赵敏, 小昭, 素素, 灭绝]
        //                      ele

        // 使用增强for遍历集合或者数组。
        for (String ele : c) {
            System.out.println(ele);
        }

        String[] names = {"迪丽热巴", "古力娜扎", "稀奇哈哈"};
        for (String name : names) {
            System.out.println(name);
        }

    }

```


## 3. 将逐元素操作传给 forEach

`Iterable.forEach(Consumer<? super E> action)` forEach接收Consumer接口，先new一个创建匿名内部类将每个元素交给 `action.accept(...)`。打印时可以先写 `value -> System.out.println(value)`，再用 `System.out::println` 表达同一动作。如果要遇到某个元素就结束整次遍历，使用支持 `break` 的循环。Lambda 中的 `return` 只结束当前一次回调。

```java
import java.util.Collection;
import java.util.Iterator;
import java.util.List;

public static void main(String[] args) {
        Collection<String> c = new ArrayList<>();
        c.add("赵敏");
        c.add("小昭");
        c.add("殷素素");
        c.add("周芷若");
        System.out.println(c);
        // [赵敏, 小昭, 殷素素, 周芷若]
        //                     s

        // default void forEach(Consumer<? super T> action):  结合Lambda表达式遍历集合：
//        c.forEach(new Consumer<String>() {
//            @Override
//            public void accept(String s) {
//                System.out.println(s);
//            }
//        });
//
//        c.forEach((String s) -> {
//                System.out.println(s);
//        });
//
//        c.forEach(s  -> {
//            System.out.println(s);
//        });
//
//        c.forEach(s  -> System.out.println(s) );

        c.forEach(System.out::println );
    }
```

