# Lecture 6：实体 JavaBean 与职责分工

## Learning Objectives

- 编写采用常见 JavaBean 属性约定的数据类。
- 通过构造器将数据对象交给负责判定的类。
- 解释数据更新后，持有同一引用的业务对象为何能读到新值。

## Prerequisites

理解私有字段、构造器、实例方法与共享引用。

## 1. 描述数据属性

**JavaBean（实体类）**  是 Java 中一种遵循特定规范的可重用组件类，主要用来把零散的数据或对象封装成一个统一的对象。其规则包括：1. 这个类中的**成员变量都要私有，并且要对外提供相应的getXXX，setXXX方法**。 2. 类中必须有一个公共的无参构造器。 

get/set方法的快捷创立方法：右键，选择generate - getter and setter, 选择所有需要用于设置和获取的字段。全部选中：按住shift拖动。

初始化的构造器也可以自动生成：右键，选则generate - constructor, 无参数构造器 - 下方"select none", 有参数构造器 - 选择所有需要用于设置和获取的字段。全部选中：按住shift拖动。    

Javabean的作用就是储存/读取对象数据，不能干别的。实际开发长敬场景中数据存储（实体类）和业务开发会分开设计

getter 无参并返回属性值，setter 接收同类型的值，通常返回 `void`。基本类型 `boolean` 的 getter 也可使用 `isXxx()`。有参构造器可与无参构造器并存，用于一次填写必需信息。


## 2. 将规则放到需要它的类

在阅读记录场景中，`ReadingEntry` 保存某一次阅读的数据，`ReadingGoal` 保存某项页数目标并据此判断阅读记录。目标规则可以独立于数据类变化。

```java
public class ReadingEntry {
    private String title;
    private int pagesRead;

    public ReadingEntry() {
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public int getPagesRead() {
        return pagesRead;
    }

    public void setPagesRead(int pagesRead) {
        this.pagesRead = pagesRead;
    }

    public static void main(String[] args) {
        ReadingEntry entry = new ReadingEntry();
        entry.setTitle("Ocean Atlas");
        entry.setPagesRead(19);

        ReadingGoal goal = new ReadingGoal(entry, 20);
        System.out.println(entry.getTitle() + " " + goal.isReached());
        entry.setPagesRead(20);
        System.out.println(entry.getTitle() + " " + goal.isReached());
    }
}
 ```    

 以下是业务类接收实体类数据的代码案例 此处业务类与Student的关系是组合（Composition），关键词是"has a",实现方式是将其他类的对象引用作为成员变量。

 ```java
public class StudentOperator {          // 定义业务类

    /** 这一行在定义成员变量（相当于类-StudentOperator的属性）。Student是数据类型，即前面定义的实体类。
    student	是成员变量的名称。
    可类比之前的变量定义：private int age; private String name; private Student student;**/
    private Student student;        
    

    /** 类比int age， 前面的Student是数据类型，studnet是形参变量名。此处为创建StudentOpertor的有参构造器，说明在创建StudentOperator对象时必须传入student数据类型，不能无参数传入**/
    public StudentOperator(Student student) {  
        
    //左边的是成员属性，对应private Student student，右边是形参变量名，即外部传入的引用。    
        this.student = student;     
    }

    //此处为设计StudentOperator类的方法，用于判定学生成绩及格与否。
    public void printPass() {
        if (student.getScore() >= 60) {
            System.out.println(student.getName() + "学生成绩及格");
        } else {
            System.out.println(student.getName() + "学生成绩不及格");
        }
    }
}
```


```java
public class Test {
    public static void main(String[] args) {        // Test类中的main方法
        // 目标：掌握实体类的书写要求、特点、应用场景
        Student s1 = new Student();     // 创建Student(javabean)类对象
        s1.setName("小红");                 
        s1.setScore(99);
        System.out.println(s1.getName());
        System.out.println(s1.getScore());

        StudentOperator operator = new StudentOperator(s1);     // // 创建Student(javabean)类对象
        operator.printPass();
    }
}
```

数据流方向： 参数s1 → StudentOperator的有参构造器 → 赋值给this.student，此处.student为StudentOperator类的一个属性，此属性创建于 private Student student
