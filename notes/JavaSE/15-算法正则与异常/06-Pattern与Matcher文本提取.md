# Lecture 6：Pattern 与 Matcher 文本提取

## Learning Objectives

- 用 `Pattern` 表示规则，用 `Matcher` 查找一段文本中的匹配结果。
- 读取完整匹配、捕获组和对应的下标范围。
- 识别贪婪量词导致的跨记录匹配。

## Prerequisites

理解正则字符类、分组和量词，并会使用循环。

## 1. 整串验证与逐段提取

`Pattern.compile(regex)` 编译模式，`pattern.matcher(text)` 生成针对某份输入的匹配器。`matches()` 检查整个当前匹配范围，`find()` 在范围内寻找下一个匹配。通常可复用已编译的 `Pattern`，对每份新文本创建它自己的 `Matcher`。

| 方法 | 含义 |
|---|---|
| `matcher.find()` | 向后查找下一处匹配，返回是否找到 |
| `matcher.group()` / `matcher.group(0)` | 最新一次成功匹配的完整文本 |
| `matcher.group(1)` | 第一对捕获括号对应的文本 |
| `matcher.start()` / `matcher.end()` | 起始下标（包含）和结束下标（不包含） |

捕获组按左括号出现的先后从 1 编号。`(?:...)` 仅用于组织模式，不占编号。读取匹配内容前要确认 `find()` 已经成功，失败后访问 `group()` 会抛出 `IllegalStateException`。

## 2. 从结构化文本提取邮箱账号和号码

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

class TextExtractionDemo {
    public static void main(String[] args) {
        String text = "通知 邮箱=lin@example.com; 电话=010-23456789; "
                + "邮箱=kim@example.org; 电话=13800000000; 电话=400-123-4567;";
        Pattern fields = Pattern.compile(
                "邮箱=([a-z]+)@([a-z]+(?:\\.[a-z]+)+);"
                + "|电话=(1[3-9]\\d{9}|0\\d{2,3}-[1-9]\\d{6,7}|400-\\d{3}-\\d{4});");
        Matcher matcher = fields.matcher(text);
        while (matcher.find()) {
            if (matcher.group(3) != null) {
                System.out.println("号码 " + matcher.group(3));
            } else {
                System.out.println("账号 " + matcher.group(1) + "，域名 " + matcher.group(2));
            }
        }

        Matcher names = Pattern.compile("来访：(.+?)；").matcher("来访：小林；来访：小周；");
        while (names.find()) {
            System.out.println(names.group(1));
        }
    }
}
```

前五行依次给出账号 `lin`、座机、账号 `kim`、手机号和热线。没有参与当前分支的捕获组返回 `null`，因此可以用第三组来区分号码和邮箱。固定标签与结束分隔符帮助限定范围，例如更长的一串数字不会只取开头的 11 位作为一个电话号码。

## 3. 贪婪量词与勉强量词

在 `来访：小林；来访：小周；` 中，`.+` 默认先尽可能多地匹配，再回退到模式能成功的地方。用 `来访：(.+)；` 时，第一组会得到 `小林；来访：小周`。改为勉强量词 `.+?` 后，引擎从最少的字符开始尝试，遇到能完成匹配的第一个分号便停止。因此示例后两行分别输出 `小林` 和 `小周`。

如果规定名字字段中不能含分号，`来访：([^；]+)；` 可以直接把分隔约束写入模式。它同样要求字段至少含一个字符。
