# Lecture 7：DateTimeFormatter、Period 与 Duration

## Learning Objectives

- 用 `DateTimeFormatter` 严格地解析日期，并将日期时间格式化成约定的文本。
- 选择日历间隔或经过时间，读懂间隔的字段和总量。

## Prerequisites

了解 `LocalDate`、`LocalDateTime` 和 `ZonedDateTime`。

## 1. 日期文本的格式化和解析

`DateTimeFormatter` 不可变且可安全共享（线程安全），替代了`SimpleDateFormat`类。`format(value)` 将时间值写成文本。解析时，通过 `LocalDate.parse(text, formatter)` 或 `LocalDateTime.parse(text, formatter)` 选择需要的结果类型。解析失败会抛出 `DateTimeParseException`。



| 写法 | 含义 |
| --- | --- |
| `uuuu` | ISO 年份，适用于无纪元字段的严格解析 |
| `yyyy` | 纪元内年份，严格解析时要留意纪元字段 |
| `MM` / `mm` | 月份 / 分钟 |
| `HH` / `hh` | 24 小时制 / 12 小时制，后者通常与 `a` 配合 |

`ofPattern(...)` 默认采用 `SMART` 解析。例如 `2025-02-29` 可能被调整到 `2025-02-28`。

时间格式化方法：1.创建格式化器对象formatter 2. 对格式化器formatter调用.format(时间对象)，或对时间对象调用.format(格式化器对象)


```java

// 1、创建一个日期时间格式化器对象出来。
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy年MM月dd日 HH:mm:ss");

// 2、对时间进行格式化
LocalDateTime now = LocalDateTime.now();
System.out.println(now);

String rs = formatter.format(now); // 正向格式化
System.out.println(rs);

// 3、格式化时间，其实还有一种方案。
String rs2 = now.format(formatter); // 反向格式化
System.out.println(rs2);

// 4、解析时间：解析时间一般使用LocalDateTime提供的解析方法来解析。
String dateStr = "2029年12月12日 12:12:11";
LocalDateTime ldt = LocalDateTime.parse(dateStr, formatter);
System.out.println(ldt);

```


## 2. Period 和 Duration 的单位

| 类型 | 衡量的内容 | 常用读取方式 |
| --- | --- | --- |
| `Period.between(startDate, endDate)` | 年、月、日组成的日历间隔 | `getYears()`、`getMonths()`、`getDays()` |
| `Duration.between(start, end)` | 由秒和纳秒组成的经过时间 | `toHours()`、`toMinutes()`、`getSeconds()`、`toMillis()` |

`Period.getDays()` 读取年、月部分之外的日字段。需要两个 `LocalDate` 之间的总日数时，可以用 `ChronoUnit.DAYS.between`。`Duration.toMinutes()` 返回整个间隔中的分钟数，省去不足一分钟的部分。跨时区或夏令时比较实际经过多久时，传入带时区的时间或 `Instant`。如果以 `LocalDateTime` 计算，结果依据本地时钟字段。结束早于开始时可以得到负间隔。

```java
import java.time.Duration;
import java.time.LocalDate;
import java.time.Period;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;

public class DateIntervals {
    public static void main(String[] args) {
        DateTimeFormatter format = DateTimeFormatter.ofPattern("uuuu/MM/dd")
                .withResolverStyle(ResolverStyle.STRICT);
        LocalDate day = LocalDate.parse("2024/03/09", format);
        ZoneId zone = ZoneId.of("America/New_York");
        ZonedDateTime start = day.atTime(12, 0).atZone(zone);
        ZonedDateTime nextDay = start.plus(Period.ofDays(1));

        System.out.println(format.format(nextDay.toLocalDate()));
        System.out.println(nextDay.toLocalTime());
        System.out.println(Duration.between(start, nextDay).toHours());
        System.out.println(start.plus(Duration.ofDays(1)).toLocalTime());
    }
}
```

输出 `2024/03/10`、`12:00`、`23`、`13:00`。当地时钟拨快一小时后，增加一个日历日仍是次日中午，实际只经过 23 小时。增加 `Duration.ofDays(1)` 固定前进 24 小时，到达次日 `13:00`。