# Lecture 7：Object 与 Objects 的比较和判空

## Learning Objectives

- 重写 `toString()` 以提供可读的对象描述。
- 区分引用身份、值相等和哈希值。
- 使用 `Objects` 处理可能为 `null` 的参数。

## Prerequisites

熟悉方法重写、`null`、引用类型和 `String.equals`。查阅 Java API 时，先确认所属包、方法签名、返回值和参数的空值约定。

## 1. Object 提供所有对象共有的方法

`Object` 是 Java 类继承体系的根类。`toString()` 产生对象的字符串表示。默认结果形如 `包名.类名@十六进制哈希值`。用 `println` 输出普通非空对象时，会使用对象的 `toString()`，因此可重写它来显示排查问题时需要的字段。

快捷方式：在类中快速创建toString方法来打印实例所有的字段信息，可右键 → generate → toString，或直接些toS + enter。这样打印引用变量会默认打印toString方法里的内容，无需调用.toString()。

```java
 @Override
    public String toString() {
        return "Animal{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
```

```java
Animal a1 = new Animal("Cat", 8);
        // System.out.println(a1.toString());
        System.out.println(a1);
```

## 2. 为值对象定义相等规则

对两个引用使用 `==`，比较的是**引用身份**，即它们是否指向同一个对象，或是否都为 `null`。`Object.equals` 的默认行为也是比较身份。
```java
Animal a1 = new Animal("Cat", 8);
Animal a2 = new Animal("Dog", 8);
System.out.println(a1.equals(a2))   // false

```
若类需要按内容比较，需重写 `equals(Object)`，由类定义哪些字段共同决定相等。快捷方法是在类中输入 eq +enter，一直按回车即可。

```java
import java.util.Objects;

public class EqualityDemo {
    static final class BookKey {
        private final String title;
        private final int edition;

        BookKey(String title, int edition) {
            this.title = title;
            this.edition = edition;
        }

        @Override
        public String toString() {
            return "BookKey[" + title + ", " + edition + "]";
        }

        @Override
        public boolean equals(Object other) {
            if (this == other) {        // 1、判断两个对象是否地址一样，一样直接返回true.
                return true;
            }

            // 2、判断o是null直接返回false, 或者比较者的类型与被比较者的类型不一样，返回false
            if (other == null || this.getClass() != other.getClass()) {      // getclass也是object提供的方法
                return false;
            }

            // 3、o不是null，且o一定是相同类型的对象。就开始比较内容了
            BookKey key = (BookKey) other;      // 先把object转成相同类
            return this.edition == key.edition && Objects.equals(title, key.title);
        }

        @Override
        public int hashCode() {
            return Objects.hash(title, edition);
        }
    }

    public static void main(String[] args) {
        BookKey first = new BookKey("Java", 2);
        BookKey second = new BookKey("Java", 2);
        System.out.println(first);
        System.out.println(first == second);
        System.out.println(Objects.equals(first, second));
        System.out.println(first.hashCode() == second.hashCode());
    }
}
```

输出依次为 `BookKey[Java, 2]`、`false`、`true`、`true`。两个对象来自不同的 `new`，字段值相同，所以身份比较和字段比较给出不同结果。

### 2.1 equals 与 hashCode 的契约

`equals` 应满足自反、对称、传递与一致性，非空对象与 `null` 比较应返回 `false`。两个对象相等时必须有相同的哈希值。不同对象可能产生相同哈希值，因此判断相等仍需 `equals`。同一组字段同时参与 `equals` 和 `hashCode`，并避免在对象作为哈希键期间修改这些字段。

## 3. Objects 提供空值友好的静态方法

| 写法 | 行为 |
|---|---|
| `Objects.equals(a, b)` | 两引用相同则为真，其余情况在 `a` 非空时调用 `a.equals(b)` |
| `Objects.isNull(a)` | 等价于 `a == null` |
| `Objects.nonNull(a)` | 等价于 `a != null` |

数组也继承 `Object` 的相等行为。比较两个 `int[]` 的元素应使用 `Arrays.equals(a, b)`。
