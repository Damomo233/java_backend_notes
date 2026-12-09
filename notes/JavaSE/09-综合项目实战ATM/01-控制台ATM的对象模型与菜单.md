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

## 2. 三大类架构

建立account类。

```java
public class Account {
    private String cardId;
    private String userName;
    private char sex;
    private String passWord;
    private double balance;
    private double limit;

    public String getCardId() {
        return cardId;
    }

    public void setCardId(String cardId) {
        this.cardId = cardId;
    }

    public double getLimit() {
        return limit;
    }

    public void setLimit(double limit) {
        this.limit = limit;
    }

    public double getBalance() {
        return balance;
    }

    public void setBalance(double balance) {
        this.balance = balance;
    }

    public String getPassWord() {
        return passWord;
    }

    public void setPassWord(String passWord) {
        this.passWord = passWord;
    }

    public char getSex() {
        return sex;
    }

    public void setSex(char sex) {
        this.sex = sex;
    }

    public String getUserName() {
        return userName + (sex == '女' ? "女士" : "先生");
    }

    public void setUserName(String userName) {
        this.userName = userName;
    }
}

```     

建立ATM类。由于ATM要处理批量账号，需构建可动态调整的数组容器ArrayList<ATM>。

```java
import java.util.ArrayList;
import java.util.Scanner;

public class ATM {
    private ArrayList<Account> accounts = new ArrayList<>();        // 用arraylist来创建account数组（容器）
    private Scanner sc = new Scanner(System.in);


    /** 启动ATM页面 **/
    public void start(){
        while (true) {
            System.out.println("=======欢迎进入ATM页面==========");
            System.out.println("1.用户登录");
            System.out.println("2.用户开户");
            System.out.println("请选择1或2：");
            int num = sc.nextInt();

            switch(num){
                case 1:
                    break;
                case 2:
                    break;
                default:
                    System.out.println("没有该操作，请重新选择。");
            }
        }


    }
}
``` 

建立Test类，创建ATM对象并启动

```java
public class Test {
    public static void main(String[] args) {
        ATM atm = new ATM();        // 创建ATM对象
        atm.start();
    }
}
```


