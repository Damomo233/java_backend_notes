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

```java
public class Test2SimpleDateFormat {
    public static void main(String[] args) throws ParseException {
        // 目标：掌握SimpleDateFormat的使用。
        // 1、准备一些时间
        Date d = new Date();
        System.out.println(d);

        long time = d.getTime();
        System.out.println(time);

        // 2、格式化日期对象，和时间 毫秒值。
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy年MM月dd日 HH:mm:ss EEE a");

        String rs = sdf.format(d);
        String rs2 = sdf.format(time);
        System.out.println(rs);
        System.out.println(rs2);
        System.out.println("-------------------------------------------------------------------");

        // 目标：掌握SimpleDateFormat解析字符串时间 成为日期对象。
        String dateStr = "2022-12-12 12:12:11";
        // 1、创建简单日期格式化对象 , 指定的时间格式必须与被解析的时间格式一模一样，否则程序会出bug.
        SimpleDateFormat sdf2 = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        Date d2 = sdf2.parse(dateStr);
        System.out.println(d2);
    }
}
```

## 3. 秒杀窗口的起止边界

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class Test3 {
    public static void main(String[] args) throws ParseException {
        // 目标：完成秒杀案例。
        // 1、把开始时间、结束时间、小贾下单时间、小皮下单时间拿到程序中来。
        String start = "2023年11月11日 0:0:0";
        String end = "2023年11月11日 0:10:0";
        String xj = "2023年11月11日 0:01:18";
        String xp = "2023年11月11日 0:10:57";

        // 2、把字符串的时间解析成日期对象。
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy年MM月dd日 HH:mm:ss");
        Date startDt = sdf.parse(start);
        Date endDt = sdf.parse(end);
        Date xjDt = sdf.parse(xj);
        Date xpDt = sdf.parse(xp);

        // 3、开始判断小皮和小贾是否秒杀成功了。
        // 把日期对象转换成时间毫秒值来判断
        long startTime = startDt.getTime();
        long endTime = endDt.getTime();
        long xjTime = xjDt.getTime();
        long xpTime = xpDt.getTime();

        if(xjTime >= startTime && xjTime <= endTime){
            System.out.println("小贾您秒杀成功了~~");
        }else {
            System.out.println("小贾您秒杀失败了~~");
        }

        if(xpTime >= startTime && xpTime <= endTime){
            System.out.println("小皮您秒杀成功了~~");
        }else {
            System.out.println("小皮您秒杀失败了~~");
        }
    }
}
```

按顺序输出 `小贾您秒杀成功了~~`、`小皮您秒杀失败了~~`。
Date类是时间对象类，.getTime()用于获取毫秒时间戳，并可直接用于时间比较。
SimpleDateFormat类将日期对象（Date）转换为特定格式的字符串，或者将格式化的日期字符串解析回日期对象。.parse()将String 文本转化为date对象，.farmat()将时间对象再转化为String。