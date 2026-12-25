# Lecture 1：从 XML 到对象与 Stream 查询

## Learning Objectives

- 把 XML 属性和子元素映射成有类型的字段。
- 用同一组数据分别回答日期筛选、最大值和排序问题。

## Prerequisites

了解集合、Lambda 和 `LocalDateTime`。示例使用 JDK 17，类路径中需有 dom4j 2.1.4。

## 1. 先确定每条记录的边界

一份设备读数中，设备编号写在属性里，采集时间和测量值写在子元素里。每遇到一个 `sample`，就生成一个独立对象。

| XML 位置 | dom4j 读取方式 | Java 类型与理由 |
|---|---|---|
| `<sample id="07">` | `attributeValue("id")` | `String` 保留前导零 |
| `<at>2026-05-10 23:59</at>` | `elementTextTrim("at")` | `LocalDateTime` 能按时间比较 |
| `<value>9.80</value>` | `elementTextTrim("value")` | `BigDecimal` 从十进制文本直接构造 |

**对象映射（Object Mapping）** 把格式转换集中在读取阶段。若保留数值字符串，按字典序比较时 `"9.80"` 会排在 `"12.00"` 后面。若循环外只创建一个可变对象，重复加入列表的引用会指向同一份数据。

## 2. 把日期边界固定在循环外

假定当前时间是 5 月 11 日 10 点，查询“今天之前”的读数。两种筛选的区别落在今天零点到现在这一段。

| 采集时间 | 早于今天零点 | 早于当前时刻 |
|---|---|---|
| 5 月 10 日 23:59 | 是 | 是 |
| 5 月 11 日 00:00 | 否 | 是 |
| 5 月 11 日 09:30 | 否 | 是 |

用 `today.atStartOfDay()` 得到当天零点，`isBefore` 严格排除等于边界的值。下面用固定日期让结果可重复。实际运行时可在查询前取一次 `LocalDate.now()`，前提是设备和应用使用相同的本地时间约定。

## 3. 从根元素读取并查询

```java
import java.io.StringReader;
import java.math.BigDecimal;
import java.time.*;
import java.time.format.*;
import java.util.*;
import org.dom4j.Element;
import org.dom4j.io.SAXReader;

public class Samples {
    record Sample(String id, LocalDateTime at, BigDecimal value) {}

    static List<Sample> parse(String xml) throws Exception {
        var fmt = DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm")
                                   .withResolverStyle(ResolverStyle.STRICT);
        Element root = new SAXReader().read(new StringReader(xml)).getRootElement();
        List<Sample> rows = new ArrayList<>();
        for (Element e : root.elements("sample")) {
            String id = e.attributeValue("id");
            String at = e.elementTextTrim("at");
            String value = e.elementTextTrim("value");
            if (id == null || id.isBlank() || at == null || value == null) {
                throw new IllegalArgumentException("读数缺少必要字段");
            }
            rows.add(new Sample(id, LocalDateTime.parse(at, fmt), new BigDecimal(value)));
        }
        return rows;
    }

    public static void main(String[] args) throws Exception {
        var rows = parse("""
            <samples>
              <sample id="07"><at>2026-05-10 23:59</at><value>9.80</value></sample>
              <sample id="12"><at>2026-05-11 00:00</at><value>12.00</value></sample>
              <sample id="03"><at>2026-05-11 09:30</at><value>10.50</value></sample>
            </samples>
            """);
        var cutoff = LocalDate.of(2026, 5, 11).atStartOfDay();
        var byValue = Comparator.comparing(Sample::value);
        System.out.println(rows.stream().filter(s -> s.at().isBefore(cutoff))
                               .map(Sample::id).toList());
        System.out.println(rows.stream().max(byValue).map(Sample::id).orElse("空"));
        System.out.println(rows.stream().sorted(byValue.reversed())
                               .map(Sample::id).toList());
    }
}
```

`StringReader` 在这里读取程序内固定的 XML。`root.elements("sample")` 只选根下同名的直接子元素。时间格式中的 `MM` 表示月份，`mm` 表示分钟。严格解析会拒绝 2 月 30 日这样的日期。

**运行结果**

```text
[07]
12
[12, 03, 07]
```

## 4. 三个查询各自从哪里开始

- 第一行只保留早于零点的记录。若要找“今天之前的最高值”，应先按同一个截止时间过滤，再调用 `max`。
- 第二行在全部记录中取最大值。空流返回空的 `Optional`，`orElse` 给出替代文字。并列时这里只返回其中一条。
- 第三行把比较器反转，按数值降序产生新列表。`rows` 仍保持原来的顺序。

每个终结操作都会消费当前流。**可以重复使用列表**，每条查询从 `rows.stream()` 重新开始。只求最大值时遍历一遍即可，无须先把整张表排好序。
