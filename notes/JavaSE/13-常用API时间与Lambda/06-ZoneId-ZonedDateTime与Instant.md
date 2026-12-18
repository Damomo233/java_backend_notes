# Lecture 6：ZoneId、ZonedDateTime 与 Instant

## Learning Objectives

- 按同一时刻转换地区显示时间，并理解地区时区与固定偏移。
- 在 `Instant`、纪元秒、纪元毫秒和 `Date` 之间转换。

## Prerequisites

了解 `LocalDateTime` 和纪元时间戳。

## 1. 地区时区和固定偏移

**UTC 偏移（UTC Offset）** 是某个时刻当地时间与 UTC 的差值，例如 `+08:00`。**时区（Time Zone）** 可以是一套地区规则，例如 `America/New_York`。同一地区在标准时间、夏令时或历史时期可以使用不同的偏移。

- `ZoneId.of("Asia/Shanghai")` 选择明确的地区规则，`ZoneId.systemDefault()` 读取运行环境的默认时区。
- `ZoneId.getAvailableZoneIds()` 可查看当前环境提供的地区标识。
- `ZoneId.of(String zoneID)`  把某个时区id封装成ZoneId对象。

- `ZonedDateTime now(ZoneId zone)` 获取某个时区的ZonedDateTime对象。
- `ZonedDateTime.now(Clock.systemUTC())` 世界标准时间。
- `local.atZone(zone)` 按指定时区解释本地日期时间。
- `zoned.withZoneSameInstant(otherZone)` 保持同一时刻并重算目标地区的日期、时间与偏移。
- `zoned.withZoneSameLocal(otherZone)` 尽量保留本地字段，重新解释后对应的时刻通常会变。

```java
// 1、ZoneId的常见方法：
// public static ZoneId systemDefault(): 获取系统默认的时区
ZoneId zoneId = ZoneId.systemDefault();
System.out.println(zoneId.getId());
System.out.println(zoneId);

// public static Set<String> getAvailableZoneIds(): 获取Java支持的全部时区Id
System.out.println(ZoneId.getAvailableZoneIds());

// public static ZoneId of(String zoneId) : 把某个时区id封装成ZoneId对象。
ZoneId zoneId1 = ZoneId.of("America/New_York");


// 2、ZonedDateTime：带时区的时间。

ZonedDateTime now = ZonedDateTime.now(zoneId1);
System.out.println(now);
```

## 2. Instant 表示时间线上的时刻

`Instant` 可通过 `now()`、`parse(...)`、`ofEpochSecond(...)` 或 `ofEpochMilli(...)` 创建。`getEpochSecond()` 取纪元秒部分，`getNano()` 取该秒内的纳秒部分，`toEpochMilli()` 取纪元毫秒数。`plusSeconds`、`plusNanos` 或相应的 `minus` 方法返回调整后的时刻。`isBefore` 和 `isAfter` 按时间线比较。`Instant` 支持纳秒精度，但系统时钟实际可提供的分辨率随运行环境变化。转换成 `Date` 或纪元毫秒时会丢失毫秒以下的信息。

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class ZoneConversion {
    public static void main(String[] args) {
        ZonedDateTime shanghai = LocalDateTime.of(2024, 7, 1, 12, 0)
                .atZone(ZoneId.of("Asia/Shanghai"));
        Instant instant = shanghai.toInstant();
        ZonedDateTime newYork = instant.atZone(ZoneId.of("America/New_York"));

        System.out.println(instant);
        System.out.println(newYork);
        System.out.println(shanghai.toInstant().equals(newYork.toInstant()));
    }
}
```

输出依次为 `2024-07-01T04:00:00Z`、`2024-07-01T00:00-04:00[America/New_York]`、`true`。`Z` 表示零偏移，同一次事件在两个地区有不同的时钟读数。

## 3. 夏令时缺口和重叠

纽约在 2024 年 3 月 10 日拨快时钟，当地 `02:30` 落入缺口。按该时区调用 `atZone` 会把它向后调整到 `03:30`。11 月 3 日回拨时钟，当地 `01:30` 会出现两次，`atZone` 通常选较早的偏移（此例为 `-04:00`）。已取得 `ZonedDateTime` 时，可用 `withLaterOffsetAtOverlap()` 选择第二次出现的 `01:30`。

预约系统若要求用户确认这些情况，可以检查 `zone.getRules().getValidOffsets(local)`。返回零个偏移表示该时刻不存在于本地时钟，一个表示唯一，两个表示需要选择。