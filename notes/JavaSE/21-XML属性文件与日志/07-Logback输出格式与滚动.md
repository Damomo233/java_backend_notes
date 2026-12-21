# Lecture 7：Logback 输出、格式与滚动

## Learning Objectives

- 在同一份配置中声明控制台与文件输出，并让 Logger 引用它们。
- 看懂消息格式与归档命名，限制日志归档的保留量。

## 1. Appender 决定写到哪里

**输出组件（Appender）** 接收已启用的日志事件，将事件写到一个目标。`ConsoleAppender` 可选 `System.out` 或 `System.err`。`RollingFileAppender` 将日志写入当前文件，并在满足策略时归档旧文件。`encoder` 用格式模板生成输出文本，再按配置的字符集转成字节。

| 模板标记 | 含义 |
| --- | --- |
| `%d{HH:mm:ss.SSS}` | 事件时间 |
| `[%thread]` | 产生事件的线程名 |
| `%-5level` | 级别，左对齐，最小宽度 5 |
| `%logger{36}` | 记录器名，按目标长度缩写 |
| `%msg%n` | 事件消息和换行 |

## 2. 控制台与滚动文件配置

把以下示例保存为类路径根目录的 `logback.xml`。可以用 [`BatchReport` 示例](06-日志门面与Logback入门.md) 触发事件。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <target>System.out</target>
        <encoder>
            <pattern>%-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/batch.log</file>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/archive/batch.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>7</maxHistory>
            <totalSizeCap>100MB</totalSizeCap>
        </rollingPolicy>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

在一次正常运行后，控制台和 `logs/batch.log` 都会显示开始和完成事件，文件额外包含时间与线程名。相对路径从 JVM 的当前工作目录解析。只声明 Appender 时，还需要用 `appender-ref` 将它接到会接收事件的 Logger 上。

## 3. 判断何时滚动

归档模式里的 `%d{yyyy-MM-dd}` 表示一天一个时间周期，`%i` 区分同一天内的多个分卷，`.gz` 指定压缩格式。达到大小阈值或跨过时间边界后，Appender 会在随后的日志写入过程中检查并触发滚动。短暂运行只有活动文件是正常结果。

`maxHistory` 控制保留的周期数，`totalSizeCap` 约束归档日志总大小。它们作用在归档清理上。部署前可先运行一遍确认活动文件的位置和权限，再分别检查归档是否滚动及清理策略是否生效。
