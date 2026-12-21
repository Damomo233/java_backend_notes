# Lecture 1：Properties 配置的读写

## Learning Objectives

- 读写文本中的字符串配置，并为读写两端指定相同字符集。
- 区分缺失、空值和不合法的值，按条件更新已有配置。

## 1. 用键值对表达扁平配置

**属性文件（Properties File）** 把一个键映射到一个字符串值，适合表示应用名称、启用开关和重试次数等配置。需要表示多个对象及它们的嵌套关系时，可以使用 XML 的元素层级。

```properties
! 本地作业程序配置
任务名称=日报
retry.limit=2
retry.enabled=true
```

`#` 和 `!` 可以作为行首注释标记，也允许前置空白。常用 `=` 分隔键和值，未转义的冒号或空白也能充当分隔符。含空格的键可以用反斜杠转义。同一个键出现多次时，以最后加载的值为准。点号是键名里的普通字符，`retry.limit` 会作为一个完整键处理。`.properties` 是命名约定，符合键值语法的 `.txt` 文件也可用 `Properties.load` 读取。

## 2. 在 Java 中读取和解释值

| 操作 | 行为 |
| --- | --- |
| `load(Reader)` | 读入属性，合并到当前对象 |
| `getProperty(key)` | 查找字符串值，找不到返回 `null` |
| `getProperty(key, fallback)` | 查找失败时再返回传入的默认值 |
| `stringPropertyNames()` | 返回字符串属性名集合，包括可见的默认属性 |
| `setProperty(key, value)` | 按字符串键设置或替换条目 |
| `store(Writer, comments)` | 将当前对象自身的条目写回流 |

`new Properties(defaults)` 可以关联一张默认表。查找时先看当前表，再看默认表。判断当前表是否已有某个键时用 `containsKey`。默认表里的条目不会被 `store` 一起写出。优先使用 `setProperty`，继承来的 `put` 允许非字符串对象，可能导致存盘失败。

### 2.1 编码与数值校验

字节流重载 `load(InputStream)` 和 `store(OutputStream, ...)` 使用 ISO-8859-1 规则，中文可以用 Unicode 转义表示。直接保存 UTF-8 中文文本时，用显式 UTF-8 的 `Reader` 和 `Writer`。读取和保存方法均由调用方关闭传入的流。

`getProperty` 返回字符串。`retry.limit=` 会得到空串，无法通过整数解析。缺失时可以采用默认值。用 `Integer.parseInt` 转换后，再检查业务允许的范围。

## 3. 更新已有键并重新载入验证

将上面的属性保存为 UTF-8 的 `job.properties`，运行以下示例。它将已存在的重试次数更新为 4，生成单独的快照文件。

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Properties;
import static java.nio.charset.StandardCharsets.UTF_8;

public class JobConfig {
    static Properties load(Path path) throws IOException {
        Properties values = new Properties();
        try (var reader = Files.newBufferedReader(path, UTF_8)) {
            values.load(reader);
        }
        return values;
    }

    public static void main(String[] args) throws IOException {
        Properties config = load(Path.of("job.properties"));
        if (config.containsKey("retry.limit")) {
            config.setProperty("retry.limit", "4");
        }

        Path snapshot = Path.of("job-snapshot.properties");
        try (var writer = Files.newBufferedWriter(snapshot, UTF_8)) {
            config.store(writer, "Job settings");
        }

        Properties saved = load(snapshot);
        int limit = Integer.parseInt(saved.getProperty("retry.limit", "2").trim());
        if (limit < 0) {
            throw new IllegalArgumentException("retry.limit must be non-negative");
        }
        System.out.println(saved.getProperty("任务名称") + " / " + limit);
    }
}
```

输出为 `日报 / 4`。若删除原文件中的重试次数，快照仍缺少该键，重新读取时使用默认值 `2`。

**注意**　`store` 会重新序列化，可能改变条目顺序并写入时间注释。原文件的注释和排版不会随 `load` 保存在对象中。正式更新原文件时，可先在同目录写临时文件，写完并关闭后再替换，避免写入中断时留下截断的配置。
