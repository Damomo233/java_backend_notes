# Lecture 5：TCP 请求应答与唯一性检查

## Learning Objectives

- 设计能在同一条 TCP 连接上重复使用的请求和响应格式。
- 区分登记、查询和身份认证，找出重复登记的并发风险。

## Prerequisites

能从 `Socket` 取得输入输出流，了解 `DataInputStream`、`DataOutputStream` 和 `Map`。

## 1. 先把双方的读写顺序对齐

一个展厅需要给展台登记名称，并允许按编号查询。**应用层协议（Application Protocol）** 约定一条消息包含哪些字段、字段顺序和结束条件。TCP 提供有序字节流，连续两次写入可能由对端一次读到，也可能分多次到达。

| 操作 | 客户端依次写入 | 服务端依次读取 | 返回一个 UTF 字符串 |
|---|---|---|---|
| 登记 | `writeInt(1)`、编号、名称 | `readInt()`、两次 `readUTF()` | `OK` 或 `TAKEN` |
| 查询 | `writeInt(2)`、编号 | `readInt()`、一次 `readUTF()` | `FOUND 名称` 或 `MISSING` |
| 退出 | `writeInt(0)` | `readInt()` | `BYE`，结束会话 |

编号和名称均用 `writeUTF` 写入，长度信息随字段一起传递。另一端用 `readUTF` 配对读取。`flush()` 把缓冲的数据向下游提交，消息边界由字段格式决定。

## 2. 一条连接只创建一对数据流

下面的 `serve` 负责一个会话。主方法用内存字节流依次送入四个请求，便于单独检查协议。换到网络上时，将已连接套接字的输入、输出流传给同一方法即可。

```java
import java.io.*;
import java.util.concurrent.*;

public class Booths {
    private final ConcurrentMap<String, String> names = new ConcurrentHashMap<>();

    void serve(InputStream input, OutputStream output) throws IOException {
        var in = new DataInputStream(input);
        var out = new DataOutputStream(output);
        while (true) {
            int op = in.readInt();
            String reply;
            switch (op) {
                case 1 -> {
                    String id = in.readUTF();
                    String name = in.readUTF();
                    reply = names.putIfAbsent(id, name) == null ? "OK" : "TAKEN";
                }
                case 2 -> {
                    String name = names.get(in.readUTF());
                    reply = name == null ? "MISSING" : "FOUND " + name;
                }
                case 0 -> reply = "BYE";
                default -> throw new IOException("未知命令 " + op);
            }
            out.writeUTF(reply);
            out.flush();
            if (op == 0) return;
        }
    }

    public static void main(String[] args) throws IOException {
        var requests = new ByteArrayOutputStream();
        var client = new DataOutputStream(requests);
        for (String name : new String[]{"青松", "白桦"}) {
            client.writeInt(1);
            client.writeUTF("B7");
            client.writeUTF(name);
        }
        client.writeInt(2);
        client.writeUTF("B7");
        client.writeInt(0);

        var replies = new ByteArrayOutputStream();
        new Booths().serve(new ByteArrayInputStream(requests.toByteArray()), replies);
        var result = new DataInputStream(new ByteArrayInputStream(replies.toByteArray()));
        for (int i = 0; i < 4; i++) System.out.println(result.readUTF());
    }
}
```

**运行结果**

```text
OK
TAKEN
FOUND 青松
BYE
```

第二次登记失败，查询仍返回第一次的名称。即使编号已存在，服务端也必须读完本次名称。若提前返回 `TAKEN`，残留的名称字节会被当成下一条命令的一部分。

网络客户端可以每发完一条就 `flush`，读完应答再发下一条。退出时读到 `BYE` 就结束外层循环。只跳出 `switch` 可能又回到菜单。连接由调用者用 `try` 管理，遇到未知命令或半条消息就断线时应结束该会话，避免从错误的位置继续解码。

## 3. 为什么先查询再写入会重复登记

| 时刻 | 线程 A | 线程 B |
|---|---|---|
| 1 | 查到 B7 空闲 | |
| 2 | | 也查到 B7 空闲 |
| 3 | 写入青松并报告成功 | |
| 4 | | 写入白桦并报告成功 |

两次成功应答对应一个最终值。让所有会话共享同一个 `Booths` 实例，`putIfAbsent` 将检查与插入合成一次**原子操作（Atomic Operation）**。若每条连接都新建一张表，就无法跨连接判断重名。

## 4. 从内存登记到持久化

示例中的映射只保存在内存里。若要让展台名称在重启后仍可查询，可以用 `Properties` 保存小规模的公开配置。

1. 单进程内让所有访问同一文件的线程共用一把锁。锁内用 `load` 读取最新状态，检查编号是否存在。
2. 只在编号空闲时调用 `setProperty`，用 `store` 写入新快照并关闭写入器，再替换原文件。写入失败时不能返回成功。
3. 查询也要读取一致的状态。多进程共同写入时，单个 JVM 的锁管不到其他进程，可让数据库的唯一约束裁决重复写入。

## 5. 如果命令换成注册和登录

同一套请求应答结构可以承载不同的操作。上面的展台名称是公开信息，不能直接充当口令。账号场景需要重新约定命令表和服务端行为。

| 命令 | 服务端的判断 | 状态变化 |
|---|---|---|
| 注册 | 标识是否可用，账号记录能否成功保存 | 成功后新增记录，重名时保留原记录 |
| 登录 | 账号是否存在，提交的凭据能否通过验证 | 成功后给当前会话关联身份，失败时保持未登录 |
| 退出 | 会话是否仍在运行 | 清理本次会话并关闭连接，账号记录保留 |

查到用户名只能说明账号存在。登录时由服务端完成凭据验证，客户端接收结果。可以依次检查首次注册、同名注册、错误凭据登录和重新连接后登录，分别观察唯一性、身份判断和持久化是否生效。
