# Lecture 12：finally 与自动资源释放

## Learning Objectives

- 理解 `finally` 对正常返回和异常退出的影响。
- 用 try-with-resources 管理多个资源，读懂关闭顺序和被抑制异常。

## 1. finally 与显式关闭

进入 `try` 后，无论正常完成、执行 `return` 或异常传播，通常先执行 `finally`。进程被直接终止等情况下，`finally` 可能来不及运行。手动管理两个资源时，要处理获取第一项后获取第二项失败的情况，并确保关闭第二项抛出异常后仍尝试关闭第一项。在IO流中，final能防止is/os无法照常关闭。无论try-catch体系里有无return，finally都能保证其中的命令可被执行。

```java
try {
        System.out.println(10 / 2);
        // return; // 跳出方法的执行
        // System.exit(0); // 虚拟机
    }catch (Exception e){
        e.printStackTrace();
    } finally {
        System.out.println("===finally执行了一次===");
    }

    System.out.println(chu(10, 2));
```

如果 `finally` 自己执行 `return` 或抛出新异常，原有的返回动作或异常可能被取代。负责清理的 `finally` 应避免用 `return` 掩盖本来的结果。因此不推荐在finally中返回数据

```java
public static int chu(int a, int b){
        try {
            return a / b;
        }catch (Exception e){
            e.printStackTrace();
            return -1; // 代表的是出现异常
        }finally {
            
            return 111;
        }
}

System.out.println(chu(10, 2));     // 111

```
快捷方式：选中目标代码，ctrl + alt + T。一般来说为防止finally无法读取到io流，通常会在try-catch体系外进行io流初始化，并对finally进行空指针异常处理。


```java
public static void main(String[] args)  {
        InputStream is = null;
        OutputStream os = null;
        try {
            System.out.println(10 / 0);
            is = new FileInputStream("file-io-app\\src\\itheima03.txt");
            os = new FileOutputStream("file-io-app\\src\\itheima03copy.txt");
            }
            System.out.println("复制完成！！");
        } 

        catch (IOException e) {
            e.printStackTrace();
        } 
        
        finally {
            // 释放资源的操作
            try {
                if(os != null) os.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
            try {
                if(is != null) is.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    

```

## 2. try-with-resources 的执行顺序

资源对象需要实现 `AutoCloseable`，文件流实现的 `Closeable` 继承自它。Java 7 起可以在 `try (...)` 中声明资源。Java 9 起也可在括号中引用已声明且为 final 或 effectively final 的变量。    
`try-with-resource`中try里只能存放资源(继承`AutoCloseable`的类)，否则会报错

```java
public class MyConnection implements AutoCloseable{
    @Override
    public void close() throws Exception {
        System.out.println("~~~~已释放资源~~~~");
    }
}

public static void main(String[] args)  {
        try (
                // 1、创建一个字节输入流管道与源文件接通
                InputStream is = new FileInputStream("file-io-app\\src\\itheima03.txt");
                // 2、创建一个字节输出流管道与目标文件接通。
                OutputStream os = new FileOutputStream("file-io-app\\src\\itheima03copy.txt");

                // 注意：这里只能放置资源对象。（流对象）
                // int age = 21;
                // 什么是资源呢？资源都是会实现AutoCloseable接口。资源都会有一个close方法，并且资源放到这里后
                // 用完之后，会被自动调用其close方法完成资源的释放操作。
                MyConnection conn = new MyConnection();
                ){

            // 3、创建一个字节数组，负责转移字节数据。
            byte[] buffer = new byte[1024]; // 1KB.
            // 4、从字节输入流中读取字节数据，写出去到字节输出流中。读多少写出去多少。
            int len; // 记住每次读取了多少个字节。
            while ((len = is.read(buffer)) != -1){
                os.write(buffer, 0, len);
            }
            System.out.println(conn);
            System.out.println("复制完成！！");

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
```


