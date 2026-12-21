# Lecture 5：DTD 与 XSD 文档约束

## Learning Objectives

- 区分 XML 良构检查与约束验证。
- 阅读 DTD 和 XSD 对子元素顺序、出现次数及类型的要求。

## 1. 良构文档也可能验证失败

`<stock>很多</stock>` 的标签匹配，XML 解析器可以读出这段文本。若约定库存为非负整数，同样一段 XML 就需要在启用约束验证时被拒绝。

| 能力 | DTD | XSD |
| --- | --- | --- |
| 规定元素和属性 | 支持 | 支持 |
| 指定子元素顺序和出现次数 | 支持 | 支持 |
| 将元素文本约束成非负整数等类型 | `#PCDATA` 表达字符数据 | 支持内置类型与自定义限制 |
| 描述命名空间 | 按名称写规则 | 支持 `targetNamespace` |

## 2. 用 DTD 约束结构

将下面的规则保存为 `products.dtd`。

```dtd
<!ELEMENT products (product+)>
<!ELEMENT product (name,stock)>
<!ELEMENT name (#PCDATA)>
<!ELEMENT stock (#PCDATA)>
```

`+` 表示至少一个，`*` 表示零个或多个，`?` 表示零个或一个。`(name,stock)` 要求子元素各出现一次并按指定顺序排列。XML 文档可用 `DOCTYPE` 引用同目录的 DTD。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE products SYSTEM "products.dtd">
<products>
    <product><name>笔记本</name><stock>很多</stock></product>
</products>
```

启用 DTD 验证后，这个例子可以通过，因为 `stock` 只要求字符数据。若交换 `name` 与 `stock` 的顺序，文档仍然良构，但 DTD 验证会失败。

## 3. 用 XSD 约束数据类型

下面的 `product.xsd` 为另一种结构定义了一条规则，命名空间是 `urn:example:product`。

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           targetNamespace="urn:example:product"
           elementFormDefault="qualified">
    <xs:element name="product">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="name" type="xs:string"/>
                <xs:element name="stock" type="xs:nonNegativeInteger"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

待验证的文件 `product.xml` 如下。

```xml
<product xmlns="urn:example:product">
    <name>笔记本</name>
    <stock>3</stock>
</product>
```

`xmlns` 让实例中的元素进入对应的命名空间。命名空间标识符用来匹配名称，验证器可以由应用直接指定本地 XSD。文档也可以用 `xsi:schemaLocation` 给出「命名空间 + 文件位置」提示，实际是否使用该提示取决于验证器的配置。

### 3.1 让 Java 显式执行验证

```java
import java.nio.file.Path;
import javax.xml.XMLConstants;
import javax.xml.transform.stream.StreamSource;
import javax.xml.validation.SchemaFactory;

public class ValidateProduct {
    public static void main(String[] args) throws Exception {
        var factory = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "");
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
        var schema = factory.newSchema(Path.of("product.xsd").toFile());
        var validator = schema.newValidator();
        validator.validate(new StreamSource(Path.of("product.xml").toFile()));
        System.out.println("商品数据有效");
    }
}
```

将库存改成 `-1` 或 `很多` 后，仍可解析成 XML，但验证器会抛出 `SAXException`。这个示例显式加载受信任的本地 XSD，并关闭验证过程中自动加载外部 DTD 与其他 Schema 的权限。
