# Lecture 11：Stream 的中间操作

## Learning Objectives

- 组合过滤、排序和截取完成排名与选取。
- 选择在对象层还是字段层去重。
- 合并两条流并理解操作顺序如何改变结果。

## 1. 筛选、排序与截取

| 操作 | 对下游的影响 |
|---|---|
| `filter(predicate)` | 只传递条件为真的元素 |
| `sorted()` 或 `sorted(comparator)` | 按元素自然顺序或给定规则排序 |
| `limit(n)` | 保留至多前 `n` 项 |
| `skip(n)` | 跳过前 `n` 项，元素不足时得到空流 |
| `map(mapper)` | 将每个输入元素变换为一个输出元素，类型可以变化 |
| `distinct()` | 按当前元素的相等性去重 |

取最高的三项时，先按降序 `sorted`，再 `limit(3)`。两步交换后会先截取输入的前三项，只在这三项中排序。`limit` 和 `skip` 需要非负数量。若要取最低两项，使用升序 `sorted` 后 `limit(2)` 可以自然覆盖元素不足两项的情况。

## 2. 在需要的层级去重

```java
public static void main(String[] args) {
        List<Double> scores = new ArrayList<>();
        Collections.addAll(scores, 88.5, 100.0, 60.0, 99.0, 9.5, 99.6, 25.0);
        // 需求1：找出成绩大于等于60分的数据，并升序后，再输出。
        scores.stream().filter(s -> s >= 60).sorted().forEach(s -> System.out.println(s));

        List<Student> students = new ArrayList<>();
        Student s1 = new Student("蜘蛛精", 26, 172.5);
        Student s2 = new Student("蜘蛛精", 26, 172.5);
        Student s3 = new Student("紫霞", 23, 167.6);
        Student s4 = new Student("白晶晶", 25, 169.0);
        Student s5 = new Student("牛魔王", 35, 183.3);
        Student s6 = new Student("牛夫人", 34, 168.5);
        Collections.addAll(students, s1, s2, s3, s4, s5, s6);
        // 需求2：找出年龄大于等于23,且年龄小于等于30岁的学生，并按照年龄降序输出.
        students.stream().filter(s -> s.getAge() >= 23 && s.getAge() <= 30)
                .sorted((o1, o2) -> o2.getAge() - o1.getAge())
                .forEach(s -> System.out.println(s));

        // 需求3：取出身高最高的前3名学生，并输出。
        students.stream().sorted((o1, o2) -> Double.compare(o2.getHeight(), o1.getHeight()))
                .limit(3).forEach(System.out::println);
        System.out.println("----------------------------------------------------------------");

        // 需求4：取出身高倒数的2名学生，并输出。   s1 s2 s3 s4 s5 s6
        students.stream().sorted((o1, o2) -> Double.compare(o2.getHeight(), o1.getHeight()))
                .skip(students.size() - 2).forEach(System.out::println);

        // 需求5：找出身高超过168的学生叫什么名字，要求去除重复的名字，再输出。
        students.stream().filter(s -> s.getHeight() > 168).map(Student::getName)
               .distinct().forEach(System.out::println);

        // distinct去重复，自定义类型的对象（希望内容一样就认为重复，重写hashCode,equals）
        students.stream().filter(s -> s.getHeight() > 168)
                .distinct().forEach(System.out::println);

        Stream<String> st1 = Stream.of("张三", "李四");
        Stream<String> st2 = Stream.of("张三2", "李四2", "王五");
        Stream<String> allSt = Stream.concat(st1, st2);
        allSt.forEach(System.out::println);
}
```


### 2.1 对象相等与字段相等

直接调用 `distinct()` 按对象的 `equals` 语义判断。`Reading` 相等要求站点和读数都相同，因此同站点两次不同读数会保留。`map(Reading::station).distinct()` 以站名字符串为当前元素，只保留一个相同站名。给自定义类型定义相等性时，要配套实现一致的 `hashCode`。对于有遇见顺序的流，去重保留首次出现的代表元素。

### 2.2 拼接与全局去重

静态方法 `Stream.concat(first, second)` 生成一条拼接流，先连接第一条流的元素，再连接第二条流的元素。需要跨流消除重复时，把 `distinct` 放在拼接之后。拼接后沿新流继续处理。
