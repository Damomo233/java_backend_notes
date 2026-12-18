# Lecture 4：Calendar 与传统日期 API

## Learning Objectives

- 读取和修改 `Calendar` 的日历字段，正确处理月份编号。
- 在日期调整、旧接口兼容和新代码中选择合适的时间类型。

## Prerequisites

了解 `Date` 和毫秒时间戳。

## 1. Calendar 用时区解释日期字段

`Calendar.getInstance()` 创建一个按当前时间初始化的日历。可以传入时区，固定年月日、小时等字段的解释方式。打印后可显示所有当前时间信息。`get(Calendar.YEAR)` 读取年，`get(Calendar.DAY_OF_MONTH)` 读取月中的日。`Calendar.MONTH` 从 `0` 开始，通常直接使用 `Calendar.JANUARY` 等常量，展示为普通月份时加 `1`。

| 操作 | 作用 |
| --- | --- |
| `set(field, value)` | 指定某个字段的值 |
| `add(field, amount)` | 按日历规则加减，必要时影响更大的字段 |
| `getTime()` / `setTime(date)` | 与 `Date` 互转 |
| `getTimeInMillis()` / `setTimeInMillis(value)` | 与纪元毫秒数互转 |

## 2. 跨月调整和输入校验

```java
import java.util.Calendar;
import java.util.TimeZone;

public class CalendarDemo {
    public static void main(String[] args) {
        Calendar calendar = Calendar.getInstance(TimeZone.getTimeZone("UTC"));
        calendar.clear();
        calendar.set(2024, Calendar.JANUARY, 31);
        calendar.add(Calendar.MONTH, 1);

        System.out.printf("%04d-%02d-%02d%n",
                calendar.get(Calendar.YEAR),
                calendar.get(Calendar.MONTH) + 1,
                calendar.get(Calendar.DAY_OF_MONTH));
    }
}
```

输出 `2024-02-29`。`add` 增加一个月后将原先的 31 日调整为目标月份的最后一天。`clear()` 清理工厂方法初始化的时间字段，后续只设年月日时不会沿用原来的小时、分钟和秒。

`Calendar` 默认宽松处理越界字段。例如把日期设置为 2024 年 2 月 30 日可能进位到 3 月 1 日。想拒绝无效值，可以调用 `setLenient(false)`，并通过 `getTimeInMillis()` 等操作触发字段解析。

## 3. 选择适合的表示

- 已有接口接收 `Date` 时，在接口边界使用 `Date.from(instant)` 或 `date.toInstant()`。`Date` 只能保留毫秒精度。
- 日历逻辑若已经通过 `Calendar` 接收时区和字段，可继续在边界转换。新的纯日期计算可使用 `LocalDate`，明确带时区的时间可使用 `ZonedDateTime`。
- `Date` 和 `Calendar` 均可变。频繁跨方法传递时，应留意调用方是否可能改动同一个对象。`java.time` 的常见日期时间值类型采用不可变设计，调整后应使用返回值。