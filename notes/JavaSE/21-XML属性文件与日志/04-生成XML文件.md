# Lecture 4：生成 XML 文件

## Learning Objectives

- 让 XML 声明和实际字节编码保持一致。
- 用结构化写入处理动态文本和属性，回读验证数据。

## 1. 写出标签和文本

固定的小型文档可以先用 `StringBuilder` 拼好，再由 `BufferedWriter` 写出。拼接时要负责标签闭合、缩进和转义。动态文本如果直接放入标签之间，字符串里的 `&` 和 `<` 会与 XML 语法冲突。填充属性值时还要处理作为分隔符的引号。

使用 **XML 流写入器（XMLStreamWriter）** 时，代码分别传入元素名、属性、文本和结束位置。写入器负责把文本与属性里的特殊字符转义。数据传原始字符串，提前转义会造成二次转义。

## 2. 把一个标签对象写入 UTF-8 文件

```java
import java.nio.file.Files;
import java.nio.file.Path;
import javax.xml.stream.XMLOutputFactory;
import javax.xml.stream.XMLStreamWriter;

public class WriteLabel {
    public static void main(String[] args) throws Exception {
        Path destination = Path.of("label.xml");
        try (var output = Files.newOutputStream(destination)) {
            XMLStreamWriter xml = XMLOutputFactory.newFactory()
                    .createXMLStreamWriter(output, "UTF-8");
            try {
                xml.writeStartDocument("UTF-8", "1.0");
                xml.writeStartElement("label");
                xml.writeAttribute("id", "A\"7");
                xml.writeStartElement("title");
                xml.writeCharacters("待办 & 归档 <第3组>");
                xml.writeEndElement();
                xml.writeEndElement();
                xml.writeEndDocument();
            } finally {
                xml.close();
            }
        }
    }
}
```

写入器与文档声明都指定 UTF-8。`writeAttribute` 要在打开起始元素之后、写入文本或子元素之前调用。关闭 XML 写入器之后，外层 `try` 仍负责关闭文件流。

## 3. 回读检查语义

生成的文档可能没有缩进，等价的结构如下。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<label id="A&quot;7">
    <title>待办 &amp; 归档 &lt;第3组&gt;</title>
</label>
```

使用 XML 解析器再次打开文件，根元素的 `id` 应为 `A"7`，子元素 `title` 的文本应为 `待办 & 归档 <第3组>`。这样可以同时检查文档能否解析、特殊字符能否还原和中文编码是否一致。
