# Lecture 1：控制台 ATM 的对象模型与菜单

## Learning Objectives

- 将账户数据、业务流程和程序入口放到合适的类中。
- 用一个对象列表管理账户，用同一个 `Scanner` 读取菜单与业务输入。
- 沿调用顺序解释菜单循环如何分派操作。

## Prerequisites

了解类、实例字段、`ArrayList`、`Scanner` 和 `switch`。

## 1. 三个类的职责

| 角色 | 职责 | 典型成员 |
|---|---|---|
| 账户 `Account` | 表示一个账户的状态 | 卡号、姓名、性别、密码、余额、单笔取款限额 |
| 业务类 `ATM` | 管理账户并组织交互 | 账户集合、输入对象、开户和登录等方法 |
| 启动类 | 创建一个 ATM 实例并启动它 | `main` |

卡号用 `String` 保存，可以保留前导零。余额表示账户目前持有的金额，单笔限额约束一次取款，两者需要各自的字段。账户对象的字段可以设为 `private`，由方法公开必要的数据和操作。姓名和称呼有不同用途，原始姓名适合匹配，带称呼的文本适合展示。

### 1.1 列表跟随 ATM 实例

`ArrayList<Account>` 是 ATM 的**实例字段**。同一个 ATM 对象上的开户、登录和销户操作都访问同一个列表。列表若建在菜单循环体里，每轮都会得到一个新列表，之前录入的账户便无法查询。进程结束时，内存中的账户也随之消失。

```text
main → 创建 ATM → 进入欢迎菜单
                     ├─ 1 → 登录 → 验证通过 → 账户操作菜单
                     └─ 2 → 开户 → 欢迎菜单
```

## 2. 欢迎菜单负责分派

以下独立示例把两个业务入口简化为提示，用来观察菜单循环。输入流结束时，示例也会结束。

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class MenuDispatch {
    private static class Console {
        private final List<String> cardIds = new ArrayList<>();

        void run(Scanner input) {
            while (input.hasNext()) {
                switch (input.next()) {
                    case "1":
                        System.out.println(cardIds.isEmpty() ? "请先开户" : "请输入卡号");
                        break;
                    case "2":
                        if (!input.hasNext()) {
                            return;
                        }
                        cardIds.add(input.next());
                        System.out.println("账户数 " + cardIds.size());
                        break;
                    default:
                        System.out.println("未知选项");
                }
            }
        }
    }

    public static void main(String[] args) {
        try (Scanner input = new Scanner(System.in)) {
            new Console().run(input);
        }
    }
}
```

输入 `1 2 00000421 1 8`，依次得到“请先开户”“账户数 1”“请输入卡号”“未知选项”。每个 `break` 结束当前 `switch`，外层 `while` 继续消费下一条命令。完整业务可以把分支中的逻辑替换为方法调用，仍由同一个 ATM 实例持有账户列表。

### 2.1 统一输入的读取单位

这个菜单用 `next()` 读空白分隔的命令，因而 `alpha` 也能进入默认分支。若采用 `nextInt()`，可先用 `hasNextInt()` 判断，并在无效输入时消费该 token。若后续要用 `nextLine()` 读取整行，记得处理数字读取后留在当前行的换行，或统一按行读取后再解析。
