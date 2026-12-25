# Lecture 10：TreeSet 的排序与判重

## Learning Objectives

- 使用自然顺序或 `Comparator` 排列元素。
- 解释为什么比较结果为 `0` 会导致元素被合并，并设置次级排序条件。

## 1. 排序规则同时决定集合中的唯一性

`TreeSet` 使用基于红黑树的 `TreeMap` 保存元素。第一个元素为根节点，查找与添加沿树按比较结果定位，遍历按排序规则输出，基础查找、添加和删除为 `O(log n)`。Integer/Double的自然顺序是数值升序，字符串按 UTF-16 代码单元逐个比较，公共前缀相同则较短的字符串在前。对于自定义的类的对象，TreeSet默认无法直接排序。

| 比较结果 | 在排序中的含义 |
| --- | --- |
| 小于 `0` | 第一个元素排在第二个之前 |
| 大于 `0` | 第一个元素排在第二个之后 |
| 等于 `0` | 两者在集合中占用同一个位置 |       

## 2. 设置自然顺序或集合专用顺序

方法1：类实现 `Comparable<T>` 并重写 `compareTo` 后，可以用无参构造的 `TreeSet` 采用自然顺序。
方法2：调用`TreeSet`集合有参构造器，可以设置`Comparator`对象，用于指定比较规则。

数值比较优先使用 `Integer.compare`、`Double.compare` 或 `comparingInt`，以免做差发生溢出或丢失精度。元素必须能按所选规则互相比较。

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class Student implements Comparable<Student>{
    private String name;
    private int age;
    private double height;

    // 方法1： 
    @Override
    public int compareTo(Student o) {
        // 如果认为左边对象大于右边对象返回正整数
        // 如果认为左边对象小于右边对象返回负整数
        // 如果认为左边对象等于右边对象返回0
        // 需求：按照年龄升序排序、
        return this.age - o.age;
    }

    public Student() {
    }

    public Student(String name, int age, double height) {
        this.name = name;
        this.age = age;
        this.height = height;
    }
}    
```
方法2：注意，有多个比较器时，TreeSet**就近**选择自己**自带**的比较器对象进行排序;当要比较的字段相同时会舍弃后来相同字段所属对象
```java
public static void main(String[] args) {

        
       Set<Student> students = new TreeSet<>(new Comparator<Student>() {
           @Override
           public int compare(Student o1, Student o2) {
               // 需求：按照身高升序排序
               return Double.compare(o1.getHeight() , o2.getHeight());
           }
       });
        
        students.add(new Student("蜘蛛精",23, 169.8));
        students.add(new Student("紫霞",22, 169.8));
        students.add(new Student("至尊宝",26, 165.5));
        students.add(new Student("牛魔王",22, 183.5));
        System.out.println(students);   // [Student{name='至尊宝'...}, Student{name='蜘蛛精'...height=169.8}, Student{name='牛魔王'...}]
    }

```
简化写法    

```java
Set<Student> students = new TreeSet<>(( o1,  o2) ->  Double.compare(o1.getHeight() , o2.getHeight()));
```

## 3. Summary Collection
1、如果希望记住元素的添加顺序，需要存储重复的元素，**又要频繁的根据索引查询数据**？
- 用 ArrayList 集合（有序、可重复、有索引），底层基于数组的。（常用）   

2、如果希望记住元素的添加顺序，**且增删首尾数据的情况较多**？
- 用 LinkedList 集合（有序、可重复、有索引），底层基于双链表实现的。    

3、如果不在意元素顺序，**也没有重复元素需要存储，只希望增删改查都快**？
- 用 HashSet 集合（无序、不重复、无索引），底层基于哈希表实现的。（常用）   

4、如果希望记住元素的添加顺序，也没有重复元素需要存储，且希望增删改查都快？
- 用 LinkedHashSet 集合（**有序**、不重复、无索引），底层基于哈希表和双链表。   

5、如果要对元素进行排序，也没有重复元素需要存储？且希望增删改查都快？
- 用 TreeSet 集合，基于红黑树实现。