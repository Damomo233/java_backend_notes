# Lecture 3：用 Dom4j 读取 XML

## Learning Objectives

- 从 `Document` 取得根元素并遍历指定的一级子元素。
- 区分元素名、属性、子元素文本和缺失值。

## 1. 从文件得到文档树

**Dom4j** 提供 Java XML 文档模型。将包 `org.dom4j:dom4j` 加入项目的编译与运行类路径后，可以用 `SAXReader` 把文件读成 `Document`，再取得根元素。从文件或字节流读取时，解析器按 XML 的编码规则解释字节。传入 `Reader` 时，字符已经由调用方解码。

```text
XML 文件 → SAXReader → Document → 根 Element
                                  ├─ Attribute
                                  └─ 子 Element → 文本、属性或子元素
```

## 2. 从当前元素逐级取值

| 方法 | 返回内容 |
| --- | --- |
| `getName()` | 当前元素的本地名称 |
| `elements()` / `elements("item")` | 全部或指定名称的一级子元素 |
| `element("item")` | 第一个匹配的一级子元素，缺失为 `null` |
| `attributeValue("id")` | 指定属性的值，缺失为 `null` |
| `attribute("id")` / `attributes()` | 单个属性对象或属性集合，可再读取名称和值 |
| `elementText("name")` | 指定一级子元素的文本，缺失为 `null` |
| `elementTextTrim("name")` | 读取对应子元素整理空白后的文本 |

`getText()` 和 `getTextTrim()` 作用于当前元素。Dom4j 的 `getTextTrim()` 还会把成段的内部空白折叠成一个空格。需要保留原有空白时用 `getText()`。同名节点可能有多个，读取列表时用 `elements(name)`，逐个处理。

## 3. 读取条目列表

把 [XML 文档结构中的目录示例](02-XML文档结构转义与CDATA.md) 保存为 `catalog.xml`。本例用 Dom4j 2.1.4 的 `createDefault()`，并关闭普通业务文档不需要的 DOCTYPE 支持。

```java
import java.nio.file.Path;
import org.dom4j.Document;
import org.dom4j.Element;
import org.dom4j.io.SAXReader;

public class ReadCatalog {
    public static void main(String[] args) throws Exception {
        SAXReader reader = SAXReader.createDefault();
        reader.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
        Document document = reader.read(Path.of("catalog.xml").toFile());
        Element catalog = document.getRootElement();

        for (Element item : catalog.elements("item")) {
            String id = item.attributeValue("id");
            String name = item.elementText("name");
            if (id == null || id.isBlank()) {
                throw new IllegalArgumentException("item requires an id");
            }
            System.out.println(id + ": " + (name == null ? "未命名" : name));
        }
    }
}
```

```text
P-17: 便签 & 索引
P-21: 未命名
```

`<name/>` 得到空串，缺少 `name` 元素得到 `null`。上面的判断只为缺失的名字提供默认值。若两种情况都需要兜底，再判断 `name.isBlank()`。需要返回业务对象时，可以在循环中把已检查的字段封装成对象并加入 `List`。整个文档树会驻留内存，处理很大的 XML 时可改用逐事件读取的方式。
