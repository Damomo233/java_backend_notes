# Lecture 9：Comparable 与 Comparator 对象排序

## Learning Objectives

- 为对象定义自然顺序，并按不同业务字段提供临时排序规则。
- 正确返回比较值，处理并列值和多字段排序。

## Prerequisites

了解泛型接口、对象数组和 `Arrays.sort`。

## 1. 自然顺序与外部比较规则

对于数列中的元素为对象的，该如何排序？

**自然顺序（Natural Ordering）** 由类型实现 `Comparable<T>` 并在 `compareTo(T other)` 中定义。`Arrays.sort(objects)` 使用自然顺序，数组元素需要能相互比较。

```java
public class Student implements Comparable<Student>{        // 注意应用implement接口
    private String name;
    private double height;
    private int age;

    // 指定比较规则
    // this  o
    @Override
    public int compareTo(Student o) {
        // 约定1：认为左边对象 大于 右边对象 请您返回正整数
        // 约定2：认为左边对象 小于 右边对象 请您返回负整数
        // 约定3：认为左边对象 等于 右边对象 请您一定返回0
        // 按照年龄升序排序。
//        if(this.age > o.age){
//            return 1;
//        }else if(this.age < o.age){
//            return -1;
//        }
//        return 0;
        // return this.age - o.age; // 升序
        return o.age - this.age; // 降序
    }

    public Student() {
    }

    public Student(String name, double height, int age) {
        this.name = name;
        this.height = height;
        this.age = age;
    }
}

```
```java
public class ArraysTest2 {
    public static void main(String[] args) {
        // 目标：掌握如何对数组中的对象进行排序。
        Student[] students = new Student[4];
        students[0] = new Student("蜘蛛精", 169.5, 23);
        students[1] = new Student("紫霞", 163.8, 26);
        students[2] = new Student("紫霞", 163.8, 26);
        students[3] = new Student("至尊宝", 167.5, 24);

        // 1、public static void sort(类型[] arr)：对数组进行排序。
//        Arrays.sort(students);   .sort()无法直接排序
//        System.out.println(Arrays.toString(students));

        // 2、public static <T> void sort(T[] arr, Comparator<? super T> c)
        // 参数一：需要排序的数组
        // 参数二：Comparator比较器对象（用来制定对象的比较规则）
        Arrays.sort(students, new Comparator<Student>() {
            @Override
            public int compare(Student o1, Student o2) {
                // 制定比较规则了：左边对象 o1   右边对象 o2
                // 约定1：认为左边对象 大于 右边对象 请您返回正整数
                // 约定2：认为左边对象 小于 右边对象 请您返回负整数
                // 约定3：认为左边对象 等于 右边对象 请您一定返回0
//                if(o1.getHeight() > o2.getHeight()){
//                    return 1;
//                }else if(o1.getHeight() < o2.getHeight()){
//                    return -1;
//                }
//                return 0; // 升序
                 return Double.compare(o1.getHeight(), o2.getHeight()); // 升序
                // return Double.compare(o2.getHeight(), o1.getHeight()); // 降序
            }
        });
        System.out.println(Arrays.toString(students));
    }
}    
```


**比较器（Comparator）** 把排序规则放在对象类型之外。`Arrays.sort(objects, comparator)` 使用传入的比较器，即使元素已经实现了 `Comparable`。同一类对象可以用不同的比较器按价格、日期或优先级排序。

| 比较结果 | 对排序结果的影响 |
| --- | --- |
| 负数 | 左侧元素应排在右侧之前 |
| 零 | 两个元素在当前规则下并列 |
| 正数 | 左侧元素应排在右侧之后 |

比较器必须保持方向一致和传递性。如果 `a` 在 `b` 之前，`b` 又在 `c` 之前，那么 `a` 必须在 `c` 之前。比较整数时使用 `Integer.compare` 或 `Long.compare`，避免相减溢出。浮点数使用 `Double.compare` 可以得到对 `NaN` 和带符号零也一致的顺序。

## 2. 用同一批对象切换排序

```java
import java.util.Arrays;
import java.util.Comparator;

public class TicketSorting {
    private static final class Ticket implements Comparable<Ticket> {
        private final String code;
        private final int priority;

        Ticket(String code, int priority) {
            this.code = code;
            this.priority = priority;
        }

        @Override
        public int compareTo(Ticket other) {
            return code.compareTo(other.code);
        }

        @Override
        public String toString() {
            return code;
        }
    }

    public static void main(String[] args) {
        Ticket[] tickets = {new Ticket("C", 1), new Ticket("B", 3), new Ticket("A", 3)};
        Ticket[] byCode = tickets.clone();
        Arrays.sort(byCode);

        Arrays.sort(tickets, new Comparator<Ticket>() {
            @Override
            public int compare(Ticket left, Ticket right) {
                return Integer.compare(right.priority, left.priority);
            }
        });

        System.out.println(Arrays.toString(byCode));
        System.out.println(Arrays.toString(tickets));
    }
}
```

自然顺序输出 `[A, B, C]`。按优先级降序输出 `[B, A, C]`。对象数组的排序是稳定的，`B` 与 `A` 的优先级相同，保留这次排序开始前的相对位置。

## 3. 明确并列和缺失值

需要固定并列顺序时，可以在优先级相等后再比较编号。例如 `Comparator.comparingInt((Ticket t) -> t.priority).reversed().thenComparing(t -> t.code)` 按优先级降序、编号升序排列。允许空元素时，可以用 `Comparator.nullsLast(rule)` 明确定义 `null` 的位置。

比较结果为零表示按当前规则并列，对象的 `equals` 可以不同。将规则用于 `TreeSet` 或 `TreeMap` 时，比较为零会参与元素或键的等价判断，需要根据使用目的决定比较字段。