# Lecture 5：用 Field 读写成员变量

## Learning Objectives

- 区分字段的声明信息与一个实例里保存的值。
- 选择正确的接收对象，判断字段能否安全地读写。

## Prerequisites

了解实例字段、静态字段、封装与自动装箱。

## 1. 字段属于哪个对象

**字段对象（Field）** 描述变量的声明位置、名字、类型和修饰符。同一个 `Field` 能读出不同对象的值。要知道一盏灯的亮度，还需要指定读取哪一盏灯。

```text
Field 描述 Lamp.level
    ├─ getInt(left)  → 左灯自己的亮度
    └─ getInt(right) → 右灯自己的亮度
```

`getDeclaredFields()` 能列出当前类直接声明的所有字段，包括静态字段。已知字段名时，直接用 `getDeclaredField("level")`，避免依赖数组下标。

## 2. 改变左灯，检查右灯

```java
import java.lang.reflect.Field;

class Lamp {
    public static final String UNIT = "%";
    private int level = 10;
}

public class LampDemo {
    public static void main(String[] args) throws Exception {
        Lamp left = new Lamp();
        Lamp right = new Lamp();
        Field f = Lamp.class.getDeclaredField("level");
        System.out.println(f.getName() + " / " + f.getType());

        if (!f.trySetAccessible()) {
            throw new IllegalAccessException(f.getName());
        }
        f.setInt(left, 65);
        String unit = (String) Lamp.class.getField("UNIT").get(null);
        System.out.println(f.get(left) + unit);
        System.out.println(f.getInt(right) + unit);
    }
}
```

输出如下。

```text
level / int
65%
10%
```

`setInt(left, 65)` 只写入 `left`。通用的 `get(left)` 返回 `Object`，这里实际得到装箱后的 `Integer`。`getInt(right)` 直接返回 `int`。静态常量 `UNIT` 属于类，读取时可以给 `get` 传 `null`。

## 3. 读写前检查三个条件

| 条件 | 容易出错的写法 | 后果 |
|---|---|---|
| 声明位置正确 | 用子类的 `getDeclaredField` 找父类私有字段 | `NoSuchFieldException` |
| 接收对象匹配 | 用 `f.get("left")` 代替 `f.get(left)` | 字符串不是灯实例，抛出 `IllegalArgumentException` |
| 写入类型匹配 | 用 `f.set(left, "65")` 写整数 | 不会自动解析数字字符串 |

实例字段的接收对象为 `null` 时还会抛出 `NullPointerException`。如果父类和子类声明了同名字段，字段的声明类决定了读到哪一份值。

**封装边界**　直接写字段会跳过 setter 中的范围检查。即使反射允许写入，`150` 也超出了百分比亮度的范围。业务代码应优先使用带校验的方法，扫描工具也应明确排除不需要修改的常量和内部状态。
