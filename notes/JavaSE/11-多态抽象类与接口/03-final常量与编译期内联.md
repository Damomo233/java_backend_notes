# Lecture 3：final、常量与编译期内联

## Learning Objectives

- 分辨 `final` 修饰类、方法、基本类型变量与引用变量的效果。
- 判断 `static final` 字段是否属于编译期常量。
- 解释公共常量改值后，旧调用方为什么可能继续使用旧值。

## 1. final 限制什么

| 位置 | 效果 |
| --- | --- |
| 类 | 说明该类是最终类，不能被继承，开发中很少用到 |
| 实例方法 | 子类仍可使用可访问的方法，禁止重写 |
| 静态方法 | 子类不能用同签名的静态方法隐藏它 |
| 变量 | 每个变量只能赋值一次，使用前须已赋值 |

局部变量可以先声明，再在互斥分支分别赋值。每条能继续使用该变量的执行路径都必须保证它已赋值且只赋值一次。空白 `final` 实例字段可在实例初始化过程或构造器中赋值，每条正常完成的构造路径都要覆盖。

// 1、final修饰类，类不能被继承
```java

final class A{}
//class B extends A{}
```     

       
// 2、final修饰方法，方法不能被重写
```java
class C{
    public final void test(){
    }
}
class D extends C{
//    @Override
//    public void test() {
//
//    }
}
```    
// 3、final可以修饰变量总规则：有且仅能赋值一次。不赋值和后边改赋值都会报错。变量分为1. 局部变量  2.成员变量，包括(2.1. 静态成员变量, 2.2. 实例成员变量)    

```java        
final int a;        
a = 12;
// a = 13; // 第二次赋值，出错了

final double r = 3.14;
// r = 0.1; // 第二次赋值，出错了

final int[] arr = {11, 22, 33};
// arr = null; // 第二次赋值，出错了
arr[1] = 222;

public static void buy(final double z){     // 局部变量
// z = 0.1;// 第二次赋值，出错了
}

```     
成员变量        
p.s. 实际开发中，类变量全部字母大写 + 搭配下划线
```java
class A{
    public static final String fruits1 = "苹果";    // 静态成员变量(类变量)
    //main方法里 fruits1 = "香蕉"会报错;

    private final String fruits2 = "西瓜"; // 实例变量，此用法没有意义，实际开发中一般不会给实例变量加final修饰
    A a = new A();
   // a.fruits2 = "菠萝"  会报错

}

```
// 4.final修饰的数组不能变引用地址，但是内部元素可以变

```java
final int[] arr = {11, 22, 33};
        // arr = null; // 改地址了，出错了
        arr[1] = 222;   // 编译成功
```



### 1.1 引用固定，对象仍可变

```java
public class FinalDemo {
    public static void main(String[] args) {
        final int limit = 3;
        final int[] counts = new int[limit];
        counts[0] = 7; // 修改数组的元素
        System.out.println(counts[0]);
    }
}
```

输出 `7`。再次给 `limit` 或 `counts` 赋值会导致编译错误。需要不可变对象时，还要限制对象内部状态的修改以及可变数据的暴露。

## 2. 字段命名与编译期常量

常量：使用 `static final`修饰的成员变量被称为常量，并按 `MAX_ATTEMPTS` 这样的格式命名。通常用于记录系统配置信息。访问权限按调用范围决定。**常量变量（Constant Variable）** 在 Java 语言中有更严格的条件，要求变量有 `final`、类型为基本类型或 `String`，并用**常量表达式**初始化。

```java
class Limits {
    static final int MAX_ATTEMPTS = 2 + 1;
    static final int RUNTIME_LIMIT = Integer.parseInt("3");
}

public class UseLimits {
    public static void main(String[] args) {
        System.out.println(Limits.MAX_ATTEMPTS);
        System.out.println(Limits.RUNTIME_LIMIT);
    }
}
```

两行都输出 `3`。读取 `MAX_ATTEMPTS` 时，编译器把值写进调用方字节码。初始化 `RUNTIME_LIMIT` 需要调用方法，调用方保留对字段的读取。用 `javap -c UseLimits` 对照可见，第一处直接装入整数，第二处使用 `getstatic`。

### 2.1 分开编译时的影响

把 `MAX_ATTEMPTS` 改为 `4` 只重新编译 `Limits`，早先编译的 `UseLimits` 仍可能输出 `3`。重新编译 `UseLimits` 才会更新其中的常量值。可能独立变化的配置适合通过方法或运行时配置读取。
