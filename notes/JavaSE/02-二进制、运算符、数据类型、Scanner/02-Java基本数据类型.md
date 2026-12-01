# Lecture 2：Java 基本数据类型

## Learning Objectives

- 区分八种基本类型和引用类型。
- 用正确的字面量声明整型、浮点型、字符型和布尔型变量。

## 1. 八种基本类型

| 类别 | 类型 | 值的范围或表示 |
|---|---|---|
| 整数 | `byte`、`short`、`int`、`long` | 有符号 8、16、32、64 位整数 |
| 浮点 | `float`、`double` | 32 位单精度、64 位双精度 |
| 字符 | `char` | 16 位无符号 UTF-16 码元，0 到 65535 |
| 布尔 | `boolean` | `true` 或 `false` |

整数类型用固定宽度表示。例如 `byte` 从 −128 到 127，`int` 从 −2³¹ 到 2³¹−1。浮点数的可表示值离散，许多常见十进制小数只能近似表示。Java 语言规范并未给 `boolean` 变量规定一个统一的存储字节数。

## 2. 选择字面量写法

```java
byte minute = 59;
short altitude = 2400;
int count = 120_000;
long total = 3_000_000_000L; // 注意必须要写L/l，不写L的整数字面量默认为int类型
float ratio = 0.125F;       // 注意必须写要写F/f, 不写F/f的小数字面量默认为double
double price = 4.2;
char grade = '优';
boolean active = true;
String label = "温度";      // string: 是一种引用数字类型
```

常见无后缀整数字面量是 `int`，需要 `long` 字面量时写 `L`；普通带小数点的字面量默认是 `double`，需要 `float` 时写 `F`。`byte minute = 59` 可以编译，因为常量 59 落在 `byte` 范围内；用一个普通 `int` 变量给 `byte` 赋值时，编译器不会根据它碰巧保存的值自动缩窄。

### 2.1 容易混淆的写法

```java
char digit = '7';
String text = "7";
int value = 7;
```

这三项打印出来都可能看到 `7`。`digit` 是字符，`text` 是字符串引用，`value` 是整数。把 `digit` 转成 `int` 得到字符的编码数值 55。想表示整数七，直接写 `7`。
