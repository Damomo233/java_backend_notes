# Lecture 7：用 ArrayList 管理业务对象

## Learning Objectives

- 用实体类型聚合名称、价格和描述，把多条记录保存在同一个列表里。
- 用菜单把新增、浏览和退出连接起来。
- 处理空列表、不完整输入和无效价格。

## Prerequisites

会定义构造器和私有字段，能创建与遍历 `ArrayList`，并能用 `Scanner` 按行读取文本。

## 1. 实体、列表和菜单各自保存什么

以展览活动登记为例。每一条活动有名称、费用和说明，适合封装成单个 `Exhibit` 对象。**登记操作对象**一直持有同一个 `ArrayList<Exhibit>`，所以连续录入的多项活动都能在下一次浏览时取出。

```text
新增 → 读取三项数据 → 检查字段 → 构造 Exhibit → add
浏览 → 判断列表是否为空 → 按顺序逐条展示
退出 → 结束 run 方法
```

每次成功录入都构造新的对象。若反复修改同一个可变对象并将其加入列表，多个位置会保存指向它的引用，浏览时就可能看到重复的最新值。

## 2. 从控制台录入和查询

示例把费用表示为整数分。输入采用逐行读取，名称和说明可以包含空格。一次新增操作先取得完整的三行，再执行校验和写入。

```java
import java.util.ArrayList;
import java.util.Scanner;

public class ExhibitConsole {
    private static class Exhibit {
        private final String name;
        private final int feeCents;
        private final String description;

        Exhibit(String name, int feeCents, String description) {
            this.name = name;
            this.feeCents = feeCents;
            this.description = description;
        }

        String display() {
            return name + " | " + feeCents + " 分 | " + description;
        }
    }

    private final ArrayList<Exhibit> exhibits = new ArrayList<>();

    private void add(Scanner input) {
        String[] fields = new String[3];
        for (int i = 0; i < fields.length; i++) {
            if (!input.hasNextLine()) {
                System.out.println("录入不完整");
                return;
            }
            fields[i] = input.nextLine().strip();
        }

        try {
            int feeCents = Integer.parseInt(fields[1]);
            if (fields[0].isEmpty() || feeCents < 0 || fields[2].isEmpty()) {
                System.out.println("字段无效");
                return;
            }
            exhibits.add(new Exhibit(fields[0], feeCents, fields[2]));
            System.out.println("已新增");
        } catch (NumberFormatException e) {
            System.out.println("费用需要是整数分");
        }
    }

    private void show() {
        if (exhibits.isEmpty()) {
            System.out.println("暂无活动");
        }
        for (Exhibit exhibit : exhibits) {
            System.out.println(exhibit.display());
        }
    }

    void run(Scanner input) {
        while (input.hasNextLine()) {
            String command = input.nextLine().strip();
            switch (command) {
                case "新增" -> add(input);
                case "浏览" -> show();
                case "退出" -> { return; }
                default -> System.out.println("请输入 新增、浏览 或 退出");
            }
        }
    }

    public static void main(String[] args) {
        try (Scanner input = new Scanner(System.in)) {
            new ExhibitConsole().run(input);
        }
    }
}
```

以 JDK 17 运行并输入下列各行。每次输入 `新增` 后，接着输入名称、费用和说明。

```text
浏览
新增
纸艺 工坊
1200
适合 初学者
新增
版画
900
自备围裙
浏览
退出
```

运行输出如下。

```text
暂无活动
已新增
已新增
纸艺 工坊 | 1200 分 | 适合 初学者
版画 | 900 分 | 自备围裙
```

菜单和录入方法共用一个 `Scanner`。多个扫描器读取同一个输入流时，其缓冲区可能提前取走另一处逻辑要读取的内容。把新增操作放在校验结束后，浏览就只会看到已完整录入的记录。

`退出` 分支中的 `return` 结束 `run` 方法，外层菜单循环随之结束。采用传统 `switch` 写法时，仅退出 `switch` 的 `break` 会让外层循环继续。列表保存在内存中，退出进程后这些记录随进程结束而消失。
