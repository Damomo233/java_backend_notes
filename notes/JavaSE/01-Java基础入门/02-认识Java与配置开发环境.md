# Lecture 2：认识 Java 与配置开发环境

## Learning Objectives

- 了解 Java SE 与 Java 后端学习的关系。
- 安装课程使用的 JDK，并检查终端实际调用的是哪一套工具。
- 分清 JDK 安装目录、PATH 和 JAVA_HOME。

## 1. Java 用来做什么

Java 可用于开发服务器程序、桌面工具等。后端开发中，它经常负责接收请求、处理业务规则和访问数据库。这些能力建立在变量、流程控制、类与方法等语言基础上。

| 名称 | 主要用途 |
|---|---|
| **Java SE（Standard Edition）** | Java 语言、虚拟机和基础类库，是本课程学习的基础 |
| **Java EE（Enterprise Edition）** | 课程使用的企业应用平台名称，后续相关规范在 Jakarta EE 中发展 |
| **Java ME（Micro Edition）** | 面向资源受限的设备 |

**学习顺序：** 先熟悉 Java SE，再进入 Web 和框架。框架会组织应用开发，但其中的业务代码仍然使用 Java 的基本语法和类型系统。

## 2. 安装并核对 JDK

### 2.1 用哪个版本

本阶段课程采用 **JDK 17**。安装对应的 Windows JDK 后，记下安装目录。后续使用 IDEA 时，项目 SDK 也需要选择可用的 JDK。

### 2.2 验证编译器和启动器

打开新的命令提示符，分别执行：

```text
javac -version
java -version
```

第一条检查 **编译器**，第二条检查 **启动器实际使用的 Java 版本**。如果只能找到 java，或者两个命令的版本不一致，进一步检查命令的来源：

```text
where javac
where java
```

这里使用的是 Windows CMD 的命令。在 PowerShell 中可以显式使用 where.exe。多个 JDK 共存时，先核对实际命中的路径，再修改环境变量。

## 3. 命令行和环境变量

### 3.1 定位源文件

```text
dir
cd ..
cd /d "D:\你的代码目录"
```

dir 列出当前目录的文件，cd .. 返回上一级，CMD 的 cd /d 可以同时切换盘符和目录。路径里有空格时用双引号包住。编译前用 dir 核对源文件确实在当前目录。

### 3.2 PATH 和 JAVA_HOME

| 环境变量 | 指向或包含什么 | 用途 |
|---|---|---|
| **JAVA_HOME** | JDK 安装根目录 | 供需要定位 JDK 的工具读取 |
| **PATH** | 系统搜索可执行文件的一组目录，可加入 %JAVA_HOME%\bin | 允许在当前目录之外调用 java、javac 等命令 |

配置后重新打开终端，再检查路径和版本。仅设置 JAVA_HOME 并不会自动把工具加入 PATH。已经能正确识别命令时，先确认现有配置，避免重复添加旧 JDK 路径。
