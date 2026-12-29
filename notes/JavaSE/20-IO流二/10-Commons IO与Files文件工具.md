# Lecture 10 — Commons IO 与 Files 文件工具

## Learning Objectives

- 用 `FileUtils` 执行文件及目录操作，区分 JDK 的 `Files` 与第三方依赖。
- 根据输入规模、覆盖策略和目标目录选择合适的 API。

## Prerequisites

了解 `Path`、`File`、字符集和文件复制。示例使用 JDK 17 和 Apache Commons IO。

## 1. 从操作意图选择工具

**Apache Commons IO** 提供 `org.apache.commons.io.FileUtils` 等工具类。项目使用 Maven 或 Gradle 时可声明 `commons-io:commons-io` 依赖。直接使用 JAR 时，编译与运行的类路径都需要能够找到它。

| 操作 | Commons IO | JDK |
| --- | --- | --- |
| 复制一个普通文件 | `FileUtils.copyFile` | `Files.copy` |
| 复制目录内容及子目录 | `FileUtils.copyDirectory` | 遍历目录树，对每个条目复制 |
| 删除目录树 | `FileUtils.deleteDirectory` | 按先子项后父目录的顺序删除 |
| 读写整份文本 | `readFileToString`、`writeStringToFile` | `Files.readString`、`Files.writeString` |

`Files` 操作 `Path`，表中 `FileUtils` 方法接受 `File`。本地路径可用 `path.toFile()` 转换。`Files.copy(source, target)` 可以复制目录条目，但不会复制其子项。     

### 如何导入commons-io框架到项目
① 在项目中创建一个文件夹（dir）：lib

② 将`commons-io-2.6.jar`文件复制到`lib`文件夹

③ 在jar文件上点右键，选择 Add as Library -> 点击`OK`

④ 在类中导包使用

## 2. 复制目录及其中的文本

```java
    public static void main(String[] args) throws Exception {

        // 用commons-io提供的方法 - 复制文件
       FileUtils.copyFile(new File("io-app2\\src\\itheima01.txt"), new File("io-app2/src/a.txt"));

       // 用commons-io提供的方法 - 复制文件夹（包括文件夹里的内容）
       FileUtils.copyDirectory(new File("D:\\resource\\dir1"), new File("D:\\resource\\dir2"));

       // 用commons-io提供的方法 - 删除文件夹
       FileUtils.deleteDirectory(new File("D:\\resource\\dir2"));

        // Java提供的原生代码 - 复制文件
        Files.copy(Path.of("io-app2\\src\\itheima01.txt"), Path.of("io-app2\\src\\b.txt"));

        // Java提供的原生代码 - 读写整份文本 
        System.out.println(Files.readString(Path.of("io-app2\\src\\itheima01.txt")));
    }
```


## 3. 先确认覆盖、边界和数据量

- 目标文件已经存在时，`FileUtils.copyFile` 可以覆盖。`Files.copy` 默认在目标文件已存在时失败，需要有意识地选择 `REPLACE_EXISTING`。已有目标目录中的额外文件可能保留在目录复制结果中。
- 复制目录前确认源和目标互不包含，尤其避免把归档目标放进源目录。递归删除针对整个目录树，调用前先确认解析后的目标路径。对含符号链接的目录，还要确认 API 的链接处理规则。
- `Files.readString(path)` 的默认编码是 UTF-8，也可显式给定字符集。`readString`、`readFileToString` 会将整份内容读入内存。大文件更适合流式处理。
