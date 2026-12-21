# Lecture 6：日志门面与 Logback 入门

## Learning Objectives

- 区分应用调用的日志门面与实际负责输出的实现。
- 用占位符记录上下文，并在失败时保留异常栈。

## 1. 日志记录的内容

**日志（Log）** 是带运行上下文的事件记录。一次任务可以留下开始、结束和失败事件。由时间、级别、记录器名、任务标识和异常栈组成的记录，能帮助定位事件发生在哪个阶段。控制台与文件都可以是日志目标，目标和格式可通过配置调整。事件字段只记录排查所需的信息，避免写入凭据等敏感值。

## 2. SLF4J 与 Logback 的职责

```text
业务代码 → SLF4J Logger → Logback Classic → Logback Core 的输出组件
```

| 依赖 | 职责 |
| --- | --- |
| `slf4j-api` | 日志门面，提供 `Logger` 和 `LoggerFactory` |
| `logback-classic` | SLF4J 的日志实现，处理 Logger、级别和应用日志事件 |
| `logback-core` | 底层输出、编码和文件滚动等通用组件 |

`logback-access` 用于请求访问日志集成，普通 Java 类记录应用事件时只需上表的三个组件。使用构建工具时先检查依赖树，使用匹配的 SLF4J 与 Logback 版本，并让应用类路径中只有一个选定的日志实现。仅有接口时，日志调用可能退化为无操作。

## 3. 记录任务执行结果

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class BatchReport {
    private static final Logger LOG = LoggerFactory.getLogger(BatchReport.class);

    public static void main(String[] args) {
        String jobId = "report-12";
        LOG.info("开始分配任务，job={}", jobId);

        try {
            int workerCount = args.length == 0 ? 2 : Integer.parseInt(args[0]);
            if (workerCount <= 0) {
                throw new IllegalArgumentException("workerCount must be positive");
            }
            LOG.debug("workerCount={}", workerCount);
            LOG.info("分配完成，job={}，每个线程处理={} 条", jobId, 24 / workerCount);
        } catch (IllegalArgumentException failure) {
            LOG.error("分配失败，job={}", jobId, failure);
        }
    }
}
```

`getLogger(BatchReport.class)` 以类的全限定名作为记录器名。失败分支中的 `{}` 由 `jobId` 填充，末尾原样传入的 `failure` 让 Logback 保留异常堆栈。用 `2` 执行会显示每个线程处理 12 条。用 `0` 执行会记录分配失败和 `IllegalArgumentException`。

### 3.1 让运行时找到配置

常规项目将 `logback.xml` 放进 `src/main/resources`，构建后它应处于运行类路径的根目录。简易项目可把资源目录直接加入类路径，或把配置复制到编译输出的根目录。手工引入的 JAR 也必须同时处于编译与运行类路径。可以使用 [控制台与滚动文件配置](07-Logback输出格式与滚动.md) 的 `INFO` 级别观察输出。
