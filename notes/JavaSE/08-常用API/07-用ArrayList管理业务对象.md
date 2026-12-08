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

## 2. 代码录入


```java
public class Food {
    private String name;
    private double price;
    private String disc;        //描述

    public Food(String name, double price, String disc) {
        this.name = name;
        this.price = price;
        this.disc = disc;
    }

    public Food() {
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }

    public String getDisc() {
        return disc;
    }

    public void setDisc(String disc) {
        this.disc = disc;
    }
}
```     

```java
import java.util.ArrayList;
import java.util.Scanner;

public class FoodOperator {

    /** 每创建一个 FoodOperator 对象，Java 就给它创建一个空的菜品列表，
     并把这个列表的引用存进它的 foodlist 字段里。**/
    private ArrayList<Food> foodlist = new ArrayList<>();

    public void addFood(){
        // 创建一个菜品对象，封装菜品信息
        Food food =  new Food();

        Scanner sc = new Scanner(System.in);
        System.out.println("请您输入该菜品名称");
        String name = sc.next();
        food.setName(name);

        System.out.println("请您输入该菜品价格");
        double price = sc.nextDouble();
        food.setPrice(price);

        System.out.println("请您输入该菜品描述");
        String disc = sc.next();
        food.setDisc(disc);

        // 更新集合中的菜品信息
        foodlist.add(food);


    }
    
    public void showFood(){
        if(foodlist.size() == 0){
            System.out.println("还没有上架菜品，请商家菜品！");
            return;
        }
        for (int i = 0; i < foodlist.size(); i++) {
            Food f = foodlist.get(i);
            System.out.println(f.getName());
            System.out.println(f.getPrice());
            System.out.println(f.getDisc());
            System.out.println("======================");

            
        }
    }

    //负责展示页面
    public void start(){
        while (true) {
            System.out.println("请选择功能:");
            System.out.println("1. 添加菜品信息");
            System.out.println("2.展示菜品信息");
            System.out.println("3.退出");
            Scanner sc = new Scanner(System.in);

            System.out.println("请选择你的操作：");
            int num = sc.nextInt();
            switch(num){
                case 1:
                    addFood();
                    break;

                case 2:
                    showFood();
                    break;

                case 3:
                    System.out.println("下次光临！");
                    return;     // 用return完全退出

                default:
                    System.out.println("请重新输入选择：");

            }
        }


    }
}

```     

```java
public class FoodTest {
    public static void main(String[] args) {
        FoodOperator operator = new FoodOperator();
        operator.start();

    }
}

```



菜单和录入方法共用一个 `Scanner`。多个扫描器读取同一个输入流时，其缓冲区可能提前取走另一处逻辑要读取的内容。把新增操作放在校验结束后，浏览就只会看到已完整录入的记录。

`退出` 分支中的 `return` 结束 `run` 方法，外层菜单循环随之结束。采用传统 `switch` 写法时，仅退出 `switch` 的 `break` 会让外层循环继续。列表保存在内存中，退出进程后这些记录随进程结束而消失。
