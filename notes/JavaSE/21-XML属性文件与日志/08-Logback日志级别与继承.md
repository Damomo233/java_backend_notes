# Lecture 8：Logback 日志级别与继承

## Learning Objectives

- 根据 Logger 的有效级别判断哪些事件会被接收。
- 区分级别继承、输出传播和每个 Appender 的过滤。

## 1. 默认阈值与级别

```text
TRACE < DEBUG < INFO < WARN < ERROR
```

| 级别 | 适合记录 |
| --- | --- |
| `TRACE` | 细粒度执行轨迹 |
| `DEBUG` | 开发或排错需要的诊断值 |
| `INFO` | 启动、完成等正常运行里程碑 |
| `WARN` | 值得检查且程序仍可继续的情况 |
| `ERROR` | 操作失败或需要关注的异常 |

当记录器的有效级别是 `INFO`，`INFO`、`WARN`、`ERROR` 事件能通过它的筛选。`ALL` 和 `OFF` 可作为最宽与最严的配置阈值。消息能否最终落盘还取决于是否有 Appender 和目标的过滤规则。

## 2. 名称层级与有效级别

Logger 名称按点号形成层级。未显式设置级别时，沿名称层级找到最近一个有显式级别的祖先，最终可回退到 `root`。

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder><pattern>%-5level %logger - %msg%n</pattern></encoder>
    </appender>
    <logger name="example.jobs" level="DEBUG"/>
    <root level="WARN">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

用以下程序观察这份配置。

```java
import org.slf4j.LoggerFactory;

public class LogLevels {
    public static void main(String[] args) {
        var jobs = LoggerFactory.getLogger("example.jobs.Export");
        var audit = LoggerFactory.getLogger("example.audit");

        jobs.trace("export trace");
        jobs.debug("export debug");
        audit.info("audit info");
        audit.warn("audit warning");
    }
}
```

控制台输出 `export debug` 和 `audit warning`。`example.jobs.Export` 继承 `example.jobs` 的 `DEBUG`，`example.audit` 继承 `root` 的 `WARN`。

## 3. 输出传播与目标过滤

通过级别判断的事件默认沿 Logger 层级传给祖先挂载的 Appender。上例的 `DEBUG` 已被子 Logger 接收，因此会交给根节点的控制台 Appender，传播时不会再按根级别筛一遍。

如果同一个 Appender 同时挂在子 Logger 与根节点上，默认传播可能造成重复输出。只挂在一侧即可。子 Logger 需要专用目标时可设 `additivity="false"` 并为自身挂载 Appender。如果希望控制台只接收 `WARN` 以上、文件接收 `DEBUG`，可以在两个 Appender 上分别设置阈值过滤器，并确保 Logger 的有效级别允许 `DEBUG` 事件被创建。
