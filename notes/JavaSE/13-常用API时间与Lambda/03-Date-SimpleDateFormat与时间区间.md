# Lecture 3：Date、SimpleDateFormat 与时间区间

## Learning Objectives

- 在毫秒时间戳、`Date` 对象和日期字符串之间转换。
- 解析活动时间并正确处理开始、结束和区间外的下单时间。

## Prerequisites

了解 `long`、比较运算和 `System.currentTimeMillis()`。

## 1. Date 表示时间线上的一个时刻

`Date` 以毫秒精度表示一个时刻。`new Date()` 捕获构造时的当前时间，`new Date(millis)` 将给定时间戳封装成对象，`getTime()` 取出其中的时间戳(以毫秒计)。`setTime(millis)` 会改变当前对象。

`new Date(0)` 表示 `1970-01-01T00:00:00Z`。同一个对象在不同时区可显示为不同的本地日期和时间。比较两个 `Date` 时，可以使用 `before`、`after`、`compareTo` 或比较毫秒值。

```java
public static void main(String[] args) {
    // 目标：掌握Date日期类的使用。
    // 1、创建一个Date的对象：代表系统当前时间信息的。
    Date d = new Date();
    System.out.println(d);

    // 2、拿到时间毫秒值。
    long time = d.getTime();
    System.out.println(time);

    // 3、把时间毫秒值转换成日期对象： 2s之后的时间是多少。
    time += 2 * 1000;
    Date d2 = new Date(time);
    System.out.println(d2);

    // 4、直接把日期对象的时间通过setTime方法进行修改
    Date d3 = new Date();
    d3.setTime(time);
    System.out.println(d3);
}
```


## 2. 格式化和解析

**格式化（Formatting）** 把日期转成可读文本，**解析（Parsing）** 按给定模式把文本转换回日期。`SimpleDateFormat` 的格式和时区同时影响转换。`format(date)` 可以直接格式化 `Date`，纪元毫秒数也可以先用 `new Date(millis)` 封装再格式化。

| 字母 | 含义 |
| --- | --- |
| `yyyy`、`MM`、`dd` | 年、月、月中的日 |
| `HH`、`mm`、`ss` | 24 小时制小时、分钟、秒 |
| `SSS` | 毫秒 |

`MM` 与 `mm` 含义不同。`SimpleDateFormat` 默认宽松解析，可能将无效日期进位到下个月。`setLenient(false)` 拒绝此类非法日期，`parse(String)` 仍可能接受合法日期前缀后的多余字符。需要整串匹配时，可以用 `parse(String, ParsePosition)` 检查结果及最终索引。格式器内部有可变状态，多线程中应避免直接共享同一个实例。

## 3. 秒杀窗口的起止边界

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.TimeZone;

public class OrderWindow {
    public static void main(String[] args) throws ParseException {
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        format.setTimeZone(TimeZone.getTimeZone("Asia/Shanghai"));
        format.setLenient(false);

        long start = format.parse("2026-03-15 09:00:00").getTime();
        long end = format.parse("2026-03-15 09:10:00").getTime();

        for (String text : new String[] {
                "2026-03-15 08:59:59", "2026-03-15 09:00:00",
                "2026-03-15 09:10:00", "2026-03-15 09:10:01"
        }) {
            long order = format.parse(text).getTime();
            System.out.println(start <= order && order <= end);
        }
    }
}
```

按顺序输出 `false`、`true`、`true`、`false`。业务采用闭区间 `[start, end]`，两个端点都有效。连续时间段需要避免交界时刻重复归属时，可采用 `[start, end)`，把右侧比较改成 `order < end`。如果输入允许毫秒，结束时间 `09:10:00.000` 只包含这一毫秒。