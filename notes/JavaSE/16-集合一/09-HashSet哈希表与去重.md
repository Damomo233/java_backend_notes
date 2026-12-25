# Lecture 9：HashSet 的哈希表与去重

## Learning Objectives

- 从哈希值、桶与元素比较三个环节解释 `HashSet` 如何查找和判重。
- 为值对象保持 `equals` 与 `hashCode` 一致，并避免破坏集合中的定位条件。

## 1. 哈希值把元素引向候选桶

**哈希值（Hash Code）** 是 `hashCode()` 返回的 `int`。java所有对象都可以调用Object类下的hashcode方法。同一个对象参与判等的信息保持不变时，多次调用应返回相同值。两个相等的对象必须有相同哈希值。两个不同对象可能有相同哈希值，称为**哈希冲突（Hash Collision）**。

```java
public static void main(String[] args) {
        Student s1 = new Student("蜘蛛精",25, 169.5);
        Student s2 = new Student("紫霞",22, 166.5);
        System.out.println(s1.hashCode());      // -281121023
        System.out.println(s1.hashCode());      // -281121023
        System.out.println(s2.hashCode());      // 2072149404

        String str1 = new String("abc");
        String str2 = new String("acD");
        System.out.println(str1.hashCode());   // 96354
        System.out.println(str2.hashCode());   // 96354
    }
```

`HashSet` 使用 `HashMap` 存储元素，将元素作为内部映射的键。哈希表的增删查改性能都比较好。JDK8开始，哈希表 = 数组 + 链表 + 红黑树。以 OpenJDK 17 为例，它对元素的哈希值做一次高位混合，根据当前哈希值对数组长求余定位桶。余数相同的桶位相同。桶中有候选时，实现会检查哈希并比较引用或调用 `equals`。定位相同桶的不同元素可以共存，只有匹配到相等元素才拒绝重复加入。

```text
待加入元素 → hashCode → 定位桶 → 检查同桶候选
                               ├→ 有相等元素   保留已有元素
                               └→ 无相等元素   加入新元素
```

### 1.1 负载因子、扩容与树化

在 OpenJDK 17 中，默认桶数组第一次需要时分配 `16` 个槽，默认负载因子为 `0.75`。常规插入在元素数**超过**阈值时扩容。例如冲突未提前触发扩容时，阈值 `16 × 0.75 = 12`，插入第 `13` 个不同元素触发扩容。这里的阈值取决于元素数，桶可以容纳多个元素。

早期实现用数组和链表解决冲突。Java 8 起的实现引入红黑树桶。在 OpenJDK 17 的普通添加路径中，链表桶已有至少 `8` 项时再新增该桶元素会尝试树化，数组容量至少 `64` 才会转树，否则先扩容。二叉查找树靠左右子树的顺序逐层缩小范围，近乎有序的插入会使普通树退化成链。**红黑树（Red-Black Tree）** 通过旋转和颜色约束限制高度，帮助控制长冲突链的访问成本。哈希分布良好时，成员查询与增删通常接近常数时间。

## 2. 用业务身份定义相等

```java
import java.util.HashSet;
import java.util.Set;

public class HashMembershipDemo {
    public static void main(String[] args) {
        Set<Badge> badges = new HashSet<>();
        System.out.println(badges.add(new Badge("A-17", "沈川")));
        System.out.println(badges.add(new Badge("A-17", "沈老师")));
        System.out.println(badges.contains(new Badge("A-17", "访客")));

        System.out.println("Aa".hashCode() == "BB".hashCode());
        System.out.println(new HashSet<>(Set.of("Aa", "BB")).size());
    }

    static final class Badge {
        private final String id;
        private final String displayName;

        Badge(String id, String displayName) {
            this.id = id;
            this.displayName = displayName;
        }

        @Override
        public boolean equals(Object other) {
            return other instanceof Badge badge && id.equals(badge.id);
        }

        @Override
        public int hashCode() {
            return id.hashCode();
        }
    }
}
```

工牌的唯一身份是 `id`，因此第二次加入返回 `false`，第三次按同一个编号查询返回 `true`。`"Aa"` 与 `"BB"` 的哈希值相同，但字符串内容不同，所以两者都能留在集合中。若类沿用 `Object` 的默认 `equals`，两个独立创建的实例即使字段相同也会被视为两个元素。

### 2.1 保持集合中的键稳定

选择相同的业务字段实现 `equals` 和 `hashCode`。对象加入后如果参与哈希的字段发生变化，再用对象查找时可能得到另一个桶位置，导致 `contains` 或 `remove` 无法找到原元素。可以用 `final` 固定身份字段，或在修改前移除旧元素，修改后重新加入。

## 3. hashSet去重机制
HashSet默认不能对两个内容相同的不同对象进行去重。
```java
 public static void main(String[] args) {
    Set<Student> students = new HashSet<>();
    Student s1 = new Student("至尊宝", 28, 169.6);
    Student s2 = new Student("蜘蛛精", 23, 169.6);
    Student s3 = new Student("蜘蛛精", 23, 169.6);
    System.out.println(s2.hashCode());
    System.out.println(s3.hashCode());
    Student s4 = new Student("牛魔王", 48, 169.6);
    students.add(s1);
    students.add(s2);
    students.add(s3);
    students.add(s4);
    System.out.println(students);       // [Student{name='蜘蛛精'... }, Student{name='蜘蛛精'...}, Student{name='至尊宝'...}, Student{name='牛魔王'...}]     
    }


public class Student implements Comparable<Student>{
    private String name;
    private int age;
    private double height;

    @Override
    public String toString() {
        return "Student{" +
                "name='" + name + '\'' +
                ", age=" + age +
                ", height=" + height +
                '}';
    }

}


```

如果希望HashSet能判定两个内容一样的对象是重复的，必须重写hashcode()和equals()方法：右键 → generator → hashcode + equals，一直next

```java
    // 只要两个对象内容一样就返回true
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Student student = (Student) o;
        return age == student.age && Double.compare(student.height, height) == 0 && Objects.equals(name, student.name);
    }

    // 只要两个对象内容一样，返回的哈希值就是一样的。
    @Override
    public int hashCode() {
        // 姓名 年龄 身高计算哈希值的
        return Objects.hash(name, age, height);
    }
    
```