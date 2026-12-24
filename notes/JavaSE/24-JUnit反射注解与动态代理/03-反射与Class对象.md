# Lecture 3：反射与 Class 对象

## Learning Objectives

- 根据已有信息选择获取 Class 对象的方式。
- 分清实际类型、变量声明类型和成员的查找范围。

## Prerequisites

熟悉继承、多态、类名和包名。

## 1. 对象能告诉我们什么

**反射（Reflection）** 允许程序在运行时查询类型的结构，并在访问规则允许的范围内操作成员。`Class<?>` 表示某个具体类型的描述对象，问号表示调用方暂时不知道这个类型。

```text
对象 ── getClass() ──> Class<?>
                         ├─ Constructor  怎样创建实例
                         ├─ Field        哪些字段可以读写
                         └─ Method       哪些方法可以调用
```

例如，一个导出工具接收 `Object` 参数。它可以先查明传入的实际类型，再决定要读哪些字段。直接调用已经确定的方法时，普通调用能让编译器更早发现拼写和类型错误。

## 2. 获取类型的三条路径

```java
import java.util.ArrayList;
import java.util.List;

public class TypeDemo {
    public static void main(String[] args) throws ClassNotFoundException {
        List<String> items = new ArrayList<>();
        Class<?> a = ArrayList.class;
        Class<?> b = Class.forName("java.util.ArrayList");
        Class<?> c = items.getClass();

        System.out.println(c.getName());
        System.out.println(c.getSimpleName());
        System.out.println(a == b && b == c);
        System.out.println(c == List.class);
    }
}
```

输出如下。

```text
java.util.ArrayList
ArrayList
true
false
```

`items` 的声明类型是 `List<String>`，实际创建的是 `ArrayList`。前面三个表达式在这里得到同一个类型对象。`List.class` 描述接口，因此最后一次比较得到 `false`。

| 手上已有的信息 | 写法 | 注意点 |
|---|---|---|
| 编译时知道类型 | `ArrayList.class` | 不必先创建集合 |
| 运行时才得到名字 | `Class.forName(name)` | 单参数形式会触发类初始化，名称错误可能抛出 `ClassNotFoundException` |
| 已有实例 | `items.getClass()` | 接收对象不能为 `null` |

同名类如果由不同的定义类加载器加载，可能对应不同的 `Class` 对象。比较类型时只比较简名尤其容易出错。

## 3. 按范围查找成员

| 目标 | 公开成员，含继承而来的成员 | 当前类直接声明的成员，含非公开成员 |
|---|---|---|
| 字段 | `getFields()` | `getDeclaredFields()` |
| 方法 | `getMethods()` | `getDeclaredMethods()` |
| 构造器 | `getConstructors()` | `getDeclaredConstructors()` |

构造器不能继承，两列都只查当前类的构造器。复数方法得到数组，单数方法按名字或参数类型精确查找。拿到成员描述之后，实际读写或调用时还要满足访问条件。
