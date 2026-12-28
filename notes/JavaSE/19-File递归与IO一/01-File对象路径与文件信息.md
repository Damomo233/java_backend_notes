# Lecture 1：File 对象、路径与文件信息

## Learning Objectives

- 用绝对路径、相对路径和父子路径构造 `File`。
- 识别文件是否存在、是不是普通文件，以及元数据查询的返回值。

## Prerequisites

了解字符串转义、构造器和对象方法。

## 1. File 表示文件系统中的路径

**File** 是 `java.io` 中用于表示文件或目录路径的类。构造对象时，路径可以尚未存在。创建磁盘文件必须进一步调用 `createNewFile()` 等方法，需要读写内容时则打开对应的流。

| 构造方式 | 示例 | 适用场景 |
| --- | --- | --- |
| 单个路径字符串 | `new File("data/report.txt")` ，用的最多| 已得到完整的路径字符串 |
| 父路径字符串和子名称 | `new File("data", "report.txt")` | 父目录和文件名单独传入 |
| 父目录对象和子名称 | `new File(directory, "report.txt")` | 已持有父目录对象 |

```java
public static void main(String[] args) {
        // 1、创建一个File对象，指代某个具体的文件。
        // 路径分隔符
        // File f1 = new File("D:/resource/ab.txt");
        // File f1 = new File("D:\\resource\\ab.txt");
        File f1 = new File("D:" + File.separator +"resource" + File.separator + "ab.txt");
        System.out.println(f1.length()); // 文件大小

        File f2 = new File("D:/resource");
        System.out.println(f2.length());        // 只检测文件夹本身的大小，不包括文件夹中所含文件大小

        // 注意：File对象可以指代一个不存在的文件路径
        File f3 = new File("D:/resource/aaaa.txt");
        System.out.println(f3.length());
        System.out.println(f3.exists()); // false

        // 我现在要定位的文件是在模块中，应该怎么定位呢？
        // 绝对路径：带盘符的
        // File f4 = new File("D:\\code\\javasepromax\\file-io-app\\src\\itheima.txt");
        // 相对路径（重点）：不带盘符，默认是直接去工程下寻找文件的。
        File f4 = new File("file-io-app\\src\\itheima.txt");
        System.out.println(f4.length());
    }
```    

### 1.1 绝对路径与相对路径工作目录

Windows 下的 `D:\\code\\javasepromax\\file-io-app\\src\\itheima.txt` 从盘符根目录开始。Unix 类系统通常以 `/` 开头表示绝对路径。在 Java 字符串中写 Windows 反斜杠时需要转义，例如 `"D:\\data\\report.txt"`。组合目录和子名称时可让构造器处理分隔符。`"file-io-app\\src\\itheima.txt"` 是相对路径，不带盘符，默认是直接去工程下寻找文件的。

相对路径通常从 JVM 启动时使用的**工作目录（Working Directory）**解析。IDE 的运行配置、终端当前目录和测试启动目录可能各不相同。遇到找不到文件时，可以先打印 `getAbsolutePath()` 看程序实际在找哪里。

## 2. 检查类型，再读取元数据

```java
import java.io.File;
import java.time.Instant;

class FileInfo {
    public static void main(String[] args) {
        File file = new File(new File(args[0]), args[1]);
        System.out.println(file.getPath());
        System.out.println(file.getAbsolutePath());
        if (file.isFile()) {
            System.out.println(file.getName() + " " + file.length() + " bytes");
            System.out.println(Instant.ofEpochMilli(file.lastModified()));
        } else {
            System.out.println(file.isDirectory() ? "directory" : "missing or other");
        }
    }
}
```

执行时依次传入父目录和测试文件名。若文件内容是 ASCII 的 `abc`，没有行末换行，则大小字段为 `3 bytes`。最后一行是修改时间，取决于文件系统。

| 方法 | 结果与边界 |
| --- | --- |
| `exists()`、`isFile()`、`isDirectory()` | 分别检查路径是否存在、是否为普通文件、是否为目录 |
| `getName()`、`getPath()` | 返回末级名称和对象表示的路径 |
| `getAbsolutePath()` | 得到绝对路径字符串，仍可能保留 `..`，也无需路径存在 |
| `length()` | 文件长度以字节为单位，路径不存在也可能返回 0。目录长度的返回值无可移植含义 |
| `lastModified()` | 返回自 Unix 纪元起的毫秒数。路径不存在或查询发生 I/O 错误时返回 0 |

**常见错误**是把 `length() == 0` 当作文件不存在的依据。空文件也有零字节。检查与后续操作之间，文件状态仍可能发生变化，最终以实际打开或读取的结果为准。   

```java
public static void main(String[] args) throws UnsupportedEncodingException {
        // 1.创建文件对象，指代某个文件
        File f1 = new File("D:/resource/ab.txt");
        //File f1 = new File("D:/resource/");

        // 2、public boolean exists()：判断当前文件对象，对应的文件路径是否存在，存在返回true.
        System.out.println(f1.exists());

        // 3、public boolean isFile() : 判断当前文件对象指代的是否是文件，是文件返回true，反之。
        System.out.println(f1.isFile());

        // 4、public boolean isDirectory()  : 判断当前文件对象指代的是否是文件夹，是文件夹返回true，反之。
        System.out.println(f1.isDirectory());

        // 5.public String getName()：获取文件的名称（包含后缀）
        System.out.println(f1.getName());

        // 6.public long length()：获取文件的大小，返回字节个数
        System.out.println(f1.length());

        // 7.public long lastModified()：获取文件的最后修改时间。
        long time = f1.lastModified();
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
        System.out.println(sdf.format(time));

        // 8.public String getPath()：获取创建文件对象时，使用的路径
        File f2 = new File("D:\\resource\\ab.txt");
        File f3 = new File("file-io-app\\src\\itheima.txt");
        System.out.println(f2.getPath());
        System.out.println(f3.getPath());

        // 9.public String getAbsolutePath()：获取绝对路径
        System.out.println(f2.getAbsolutePath());
        System.out.println(f3.getAbsolutePath());
    }
```
