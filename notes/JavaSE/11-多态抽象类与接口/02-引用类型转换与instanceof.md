# Lecture 2：引用类型转换与 instanceof

## Learning Objectives

- 区分隐式向上转型与显式向下转型。
- 判断强转何时能编译，何时会抛出 `ClassCastException`。
- 使用 `instanceof` 检查引用并调用子类型专有方法。

## 1. 转换引用的类型

**向上转型（Upcasting）/ 自动转换** 将子类型引用赋给父类型变量，例如 `Message message = new ImageMessage();`。这是**隐式**的扩大引用转换。变量可以访问的成员由 `Message` 决定，指向的仍是同一个 `ImageMessage` 对象。

**向下转型（Downcasting）/ 强制转换** 显式请求一个更具体的视角，例如 `ImageMessage image = (ImageMessage) message;`。编译器先检查转换是否允许。**运行时**，非空对象必须能赋给目标类型，例如目标类的子类对象也符合要求。检查失败会抛出 `ClassCastException`。两个互不相关的普通类之间直接强转，通常在编译时就会被拒绝。  
快捷键：var1属于Super class时， SubClass var2 = var1会报错。alt + enter, 快速变成SubClass var2 = (Subcalss)var1

## 2. 在专有操作前检查类型      

语法为var instanceof xxxclass，判断var是否属于xxxclass 或者它的子类，如果是，则返回为true       
具体判断的话画一个计算机内存示意图会清晰很多。如果某变量指向的实例对象是子类，但同时继承A类，那么该变量的instanceof判定既能通过A又能通过B



```java
class Message {}

class ImageMessage extends Message {
    void preview() {
        System.out.println("image preview");
    }
}

class TextMessage extends Message {}

public class MessageDemo {
    static void showPreview(Message message) {
        if (message instanceof ImageMessage) {
            ImageMessage image = (ImageMessage) message;
            image.preview();
        } else {
            System.out.println("no preview");
        }
    }

    public static void main(String[] args) {
        showPreview(new ImageMessage());
        showPreview(new TextMessage());
        showPreview(null);
    }
}
```

结果依次是 `image preview`、`no preview`、`no preview`。对 `null` 做 `instanceof` 检查得到 `false`。把 `null` 强转成引用类型仍得到 `null`，随后用该空引用调用实例方法才会抛出 `NullPointerException`。

### 2.1 Java 16 起可同时检查和绑定

可在上述方法中写 `if (message instanceof ImageMessage image)`，并在成立的分支里直接调用 `image.preview()`。变量 `image` 在编译器能确定匹配成功的位置可用，例如条件成立的分支和 `&&` 右侧。

## 3. 区分两种失败

| 操作 | 结果 |
| --- | --- |
| 对 `Message` 变量直接调用 `preview()` | 编译错误，因为 `Message` 没有这个方法 |
| 将保存了 `new TextMessage()` 的 `Message` 变量强转为 `ImageMessage` | 编译通过，运行时抛出 `ClassCastException` |
| 在 `instanceof ImageMessage` 为真后把同一个引用强转 | 转换成功 |

当每种消息都应该提供自己的预览方式时，可以在共同类型中定义并重写该行为。这样调用方可直接用多态完成预览。
