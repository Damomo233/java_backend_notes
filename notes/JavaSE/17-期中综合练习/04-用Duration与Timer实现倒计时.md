# Lecture 4：用 Duration 与 Timer 实现倒计时

## Learning Objectives

- 从两个时间点求出有方向的时间差。
- 区分累计时长和天、时、分、秒各分量。
- 定时刷新读数，到达目标时间后取消定时器。

## Prerequisites

熟悉 `LocalDateTime`、方法重写和匿名内部类。

## 1. 计算剩余时间

`Duration.between(now, deadline)` 表示从当前时间到截止时间的间隔。交换两个参数会改变符号。`LocalDateTime.parse` 默认使用 `T` 分隔日期和时间。若输入使用空格，可以传入 `DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm:ss")`。

日历上的两个本地时间适用于同一时间基准下的演示。若业务需要跨时区或跨夏令时计算实际经过时间，先明确时区规则并把截止时间和当前时间转换成 `Instant`，再计算间隔。

### 1.1 总量和分量

以 `1 天 2 小时 3 分 4 秒` 为例，`toHours()` 返回 `26`，`toHoursPart()` 返回 `2`。同一行显示天、时、分、秒时，天数取 `toDays()`，其余用各自的 `Part` 方法。每个分量有单独的范围，正时长的小时分量为 `0–23`，分钟和秒分量为 `0–59`。

## 2. 每次刷新都读取当前时间

**定时任务（TimerTask）** 的 `run()` 提供一次刷新逻辑。`schedule(task, 0, 1000)` 以毫秒为单位，初始延迟为零，随后按固定延迟方式调度。任务可能晚于预期执行，因此每次用实际时间重新计算剩余时长。下面把显示策略定为“向上取整到秒，过期归零”。

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.Timer;
import java.util.TimerTask;

class DeadlineClock {
    static String display(Duration remaining) {
        long seconds = remaining.isNegative() ? 0 : remaining.getSeconds();
        if (!remaining.isNegative() && remaining.getNano() > 0) {
            seconds++;
        }
        Duration rounded = Duration.ofSeconds(seconds);
        return "%d 天 %02d 时 %02d 分 %02d 秒".formatted(rounded.toDays(),
                rounded.toHoursPart(), rounded.toMinutesPart(), rounded.toSecondsPart());
    }

    static void start(LocalDateTime deadline) {
        Timer timer = new Timer();
        timer.schedule(new TimerTask() {
            @Override
            public void run() {
                Duration remaining = Duration.between(LocalDateTime.now(), deadline);
                System.out.println(display(remaining));
                if (remaining.isZero() || remaining.isNegative()) {
                    timer.cancel();
                }
            }
        }, 0, 1000);
    }

    public static void main(String[] args) {
        start(LocalDateTime.now().plusSeconds(2));
    }
}
```

例如 `display(Duration.ofSeconds(93784))` 返回 `1 天 02 时 03 分 04 秒`。用小于一秒的正时长测试，会显示最后 `01 秒`。调度暂停可能跳过个别秒数。到期输出全零后调用 `timer.cancel()` 取消后续任务，默认的非守护定时线程也会退出。
