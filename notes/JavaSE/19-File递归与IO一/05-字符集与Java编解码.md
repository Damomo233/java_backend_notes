# Lecture 7：字符集与 Java 编解码

## Learning Objectives

- 区分字符、码点、UTF-16 代码单元与实际存储字节。
- 用明确的字符集编码和解码，识别乱码和不可表示的字符。

## 1. 从字符到字节
- ASCII（American Standard Code for Information Interchange）：美国信息交换标准代码，包括了英文、符号等。标准ASCII使用1个字节存储一个字符，首位是0，总共可表示128个字符。
- GBK（汉字内码扩展规范，国标），汉字编码字符集，包含了2万多个汉字等字符，GBK中一个中文字符编码成两个字节的形式存储。注意：GBK兼容了ASCII字符集。GBK规定：汉字的第一个字节的第一位必须是1。据此可识别汉字与字母混合的字符串字符码。
- UTF-8 编码是Unicode字符集的一种编码方案，采取可变长编码方案，共分四个长度区：1个字节，2个字节，3个字节，4个字节。英文字符、数字等只占1个字节（兼容标准ASCII编码），汉字字符占用3个字节。技术人员在开发时应使用UTF-8编码。
**Unicode** 为字符分配码点，**UTF-8** 规定这些码点怎样写成字节。例如 `A` 的码点是 U+0041，UTF-8 编码是单字节 `41`，十六进制表示。汉字 `中` 的码点是 U+4E2D，UTF-8 编码是 `E4 B8 AD`。

| 字符集或编码 | 要点 |
| --- | --- |
| ASCII | 7 位可编码 128 个值，包含字母、数字、标点及控制字符 |
| GBK | 保留 ASCII 范围的单字节表示，可用双字节表示其覆盖的汉字 |
| UTF-8 | 对 Unicode 标量值使用 1 至 4 字节，ASCII 的字节表示保持一致 |

### 1.1 UTF-8 的字节边界

单字节形如 `0xxxxxxx`。多字节的首字节前缀分别形如 `110xxxxx`、`1110xxxx`、`11110xxx`，后续字节以 `10` 开头。解码器据此判断还需要读多少字节。按任意字节数切块时，尾部可能只包含一个字符的前半段。

Java `String.length()` 统计的是 **UTF-16 代码单元**。例如 `"😀".length()` 是 2，码点数是 1，UTF-8 编码则占 4 字节。显示字符的个数还可能涉及组合字符。

## 2. 使用显式字符集 
### 2.1. Java代码完成对字符的编码
    
| String方法 | 说明 |
|---|---|
| `byte[] getBytes()` | 使用平台的默认字符集将该 String 编码为一系列字节，将结果存储到新的字节数组中 |
| `byte[] getBytes(String charsetName)` | 使用指定的字符集将该 String 编码为一系列字节，将结果存储到新的字节数组中 |        
    
### 2.2. Java代码完成对字符的解码    
| String方法 | 说明 |
|---|---|
| `String(byte[] bytes)` | 通过使用平台的默认字符集解码指定的字节数组来构造新的 String |
| `String(byte[] bytes, String charsetName)` | 通过指定的字符集解码指定的字节数组来构造新的 String |    

```java
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

class CharsetRoundTrip {
    public static void main(String[] args) {
        String text = "A中";
        Charset gbk = Charset.forName("GBK");
        byte[] utf8 = text.getBytes(StandardCharsets.UTF_8);
        byte[] legacy = text.getBytes(gbk);
        HexFormat hex = HexFormat.ofDelimiter(" ").withUpperCase();

        System.out.println(hex.formatHex(utf8));    // 41 E4 B8 AD
        System.out.println(hex.formatHex(legacy));  // 41 D6 D0
        System.out.println(new String(utf8, StandardCharsets.UTF_8)); // A中
        System.out.println(new String(legacy, gbk));                  // A中
        System.out.println(new String(legacy, StandardCharsets.UTF_8)); // A��
    }
}
```

示例使用 Java 17 的 `HexFormat`。直接打印 `byte[]` 的数值时，Java 的 `byte` 是有符号类型，高位为 1 的字节可能显示为负数，原始八个位保持一致。

### 2.3 默认字符集与替换

省略 charset 会使用 JVM 默认字符集。Java 18 起默认通常为 UTF-8，较早的 JDK 可能随平台和环境变化。对文件、网络协议或跨程序交换的数据，应明确编码约定。

便捷的 `new String(bytes, charset)` 会替换无效的输入序列，`getBytes(charset)` 也会替换无法编码的字符。需要发现并拒绝这些情况时，使用 `CharsetDecoder` 或 `CharsetEncoder`，将错误策略设为 `CodingErrorAction.REPORT`。
