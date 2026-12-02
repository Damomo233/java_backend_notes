# Lecture 6：用 Scanner 读取键盘输入

## Learning Objectives

- 使用 JDK 提供的 `Scanner` 从标准输入读值。
- 区分按 token 读取和按行读取，识别常见输入错误。

## 1. 导入 API 并读取输入

JDK 的 API 提供可以直接使用的类和方法。导入 `java.util.Scanner` 后，用 `new Scanner(System.in)` 把读取对象连接到程序标准输入。交互式运行时，标准输入通常来自终端键盘。

```java
import java.util.Scanner;

public class InputDemo {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("请输入件数和商品代号：");
        int quantity = input.nextInt();
        String code = input.next();
        System.out.println(code + " × " + quantity);
    }
}
```

若输入 `3 pen`，按代码推导结果行为 `pen × 3`。默认分隔符是空白，因此两个值也可以分两行给出。`nextInt()` 期待有效的 `int`；输入诸如 `three` 的 token 会发生输入类型不匹配。可以先用 `hasNextInt()` 检查再读取。

## 2. 按 token 与按行读取

`next()` 跳过分隔符后读取一个 token。要保留名称里的空格，使用 `nextLine()` 读取一行剩余部分。`nextInt()` 之后立即调用 `nextLine()`，得到的是整数所在行的剩余内容。若整数后紧接换行，该结果为空字符串。

```java
Scanner input = new Scanner(System.in);
int seats = input.nextInt();
input.nextLine();              // 本输入协议明确要求人数单占一行
String group = input.nextLine();
```

第二行可以输入 `Blue Team`。当输入协议允许把名称写在人数同一行时，应保留第一次 `nextLine()` 的结果，而不是丢弃它。


## 3.  实例
```java
Scanner sc = new Scanner(System.in);

System.out.println("Enter your age:");
int age = sc.nextInt();                    // 读取下一个整数 token

System.out.println("Enter your name:");     // 读取下一个（也只有一个）字符串 token
String name = sc.next();

System.out.println("Age: " + age);
System.out.println("Name: [" + name + "]");

```
输入 20 Anna Liu，或者Line1 20, Line2 Anna Liu,  返回 Age:20 Name: ["Anna"]  

```java
Scanner sc = new Scanner(System.in);

System.out.println("Enter your age:");
int age = sc.nextInt();                    

System.out.println("Enter your name:");     
String name = sc.sc.nextLine();          // 读取一整行

System.out.println("Age: " + age);
System.out.println("Name: [" + name + "]");

```
输入 20 Anna Liu，返回 Age:20 Name: [ Anna Liu] (Anna前带空格)   
正常情况没法写两行，因为第一行int输入完按回车，nuextline提取到回车这个空字符并返回，因此答案是返回 Age:20 Name: []  

```java
Scanner sc = new Scanner(System.in);

System.out.println("Enter your age:");
int age = sc.nextInt();
sc.nextLine();                          // 消除回车，space影响

System.out.println("Enter your name:");
String name = sc.nextLine();

System.out.println("Age: " + age);
System.out.println("Name: [" + name + "]");

```
输入 20 Anna Liu，会继续下一步"Enter your name:"， 输入Anna Liu， 返回 Age:20 Name: ["Anna"]   
第一行20， 按回车第二行会继续下一步...， 输入Anna Liu， 返回 Age:20 Name: ["Anna"]  
因此有多次输入时，在输入与输入之间插入.nextspace可以规避空字符问题
