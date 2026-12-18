# Lecture 5：LocalDate、LocalTime 与 LocalDateTime

## Learning Objectives

- 按业务需要选择纯日期、纯时间或本地日期时间。
- 使用 `with`、`plus` 和 `minus` 调整值，并处理月末和跨午夜边界。

## Prerequisites

了解日期字段、对象方法以及 `Calendar` 的日历调整。

## 1. 根据字段选择类型

Date时间类 第一代； Calendar日期类 第二代； LocalDate/LocalTime/LocalDateTime 第三代。

为什么要学第三代？JDK8 新增的时间api有什么优势？
1. 设计更合理，功能丰富，使用更方便。
2. 都是不可变对象，修改后会返回新的时间对象，不会丢失最开始的时间。
3. 线程安全。
4. 能精确到毫秒、纳秒。

| 类型 | 保存的内容 | 常见用途 |
| --- | --- | --- |
| `LocalDate` | 年、月、日 | 生日、账单日 |
| `LocalTime` | 时、分、秒和纳秒 | 每天的营业时间 |
| `LocalDateTime` | 日期与时间字段 | 尚未指定时区的本地预约 |

LocalDateTime vs Date: 底层数据表示不同(LocalDateTime-储存LocalDate和LocalTime类型数据，这两个类有分别储存年月日时分秒 Date-储存Long数据表示毫秒时间戳)、可变性不同(LocalDateTime可以不修改原对象)、LocalDateTime不区分时区。

三种类型都可以用 `now()` 读取按系统默认时区解释的当前值，用 `of(...)` 从明确字段创建。它们不记录时区或 UTC 偏移。把一个 `LocalDateTime` 转成全球时间线上的时刻，需要指定时区或偏移。

读取日期字段时，`getMonthValue()` 返回 `1` 到 `12`，`getDayOfWeek()` 返回枚举 `DayOfWeek`。读取时间字段时，`getHour()` 返回 `0` 到 `23`，`getNano()` 返回当前秒内的纳秒数。

### 如何获取对象
```java
LocalDate ld = LocalDate.now(); // 年 月 日
    System.out.println(ld);


 // 1、获取日期对象中的信息
    int year = ld.getYear(); // 年
    int month = ld.getMonthValue(); // 月(1-12)
    int day = ld.getDayOfMonth(); // 日
    int dayOfYear = ld.getDayOfYear();  // 一年中的第几天
    int dayOfWeek = ld.getDayOfWeek().getValue(); // 星期几
    System.out.println(year);
    System.out.println(day);
    System.out.println(dayOfWeek);
```



## 2. 不可变的替换和调整

`withXxx` 设置指定字段，例如 `withYear(2026)`。`plusXxx` 和 `minusXxx` 根据原值计算相对变化。方法返回结果，原对象保留原来的值。若需要更新变量，用 `date = date.plusDays(1)` 接住结果。

```java
LocalDate ld = LocalDate.now(); // 年 月 日

// 2、直接修改某个信息: withYear、withMonth、withDayOfMonth、withDayOfYear
LocalDate ld2 = ld.withYear(2099);
LocalDate ld3 = ld.withMonth(1);
System.out.println(ld2);        //2099-12-18
System.out.println(ld3);        //2026-01-18
System.out.println(ld);         //2026-12-18

// 3、把某个信息加多少: plusYears、plusMonths、plusDays、plusWeeks
LocalDate ld4 = ld.plusYears(2);
LocalDate ld5 = ld.plusMonths(2);

// 4、把某个信息减多少：minusYears、minusMonths、minusDays、minusWeeks
LocalDate ld6 = ld.minusYears(2);
LocalDate ld7 = ld.minusMonths(2);
```

| 操作 | 输出 | 原因 |
| --- | --- | --- |
| 日期加一个月 | `2024-02-29` | 闰年二月的最后一天 |
| 再打印原日期 | `2024-01-31` | 原日期未改变 |
| 纯时间加 30 分钟 | `00:15` | 跨午夜时按一天循环 |
| 日期时间加 30 分钟 | `2024-02-01T00:15` | 时间进位推动日期更新 |

`LocalDate.of(2025, 2, 29)` 会抛出 `DateTimeException`。创建时必须给出有效日期，某些调整方法则会按自身规则把目标日期修正到该月的最后一天。

## 3. 拆分和比较

`dateTime.toLocalDate()` 与 `dateTime.toLocalTime()` 分别取出日期和时间。`date.atTime(time)` 可将两者组合。使用 `equals` 比较值，并用 `isBefore`、`isAfter` 判断先后。比较同一类型的两个相等值时，`isBefore` 和 `isAfter` 均为 `false`，闭区间比较应明确处理相等。

```java
    // 、判断2个日期对象，是否相等，在前还是在后： equals isBefore isAfter
        System.out.println(ld8.equals(ld9));// true
        System.out.println(ld8.isAfter(ld)); // true
        System.out.println(ld8.isBefore(ld)); // false
```

## 4. LocalDate,LocalTime 和LocalDateTime 可以互相转化

```java
LocalDate ld = ldt.toLocalDate();
LocalTime lt = ldt.toLocalTime();
LocalDateTime ldt10 = LocalDateTime.of(ld, lt);
```