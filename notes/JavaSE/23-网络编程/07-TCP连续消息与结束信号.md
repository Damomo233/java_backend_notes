# Lecture 7：TCP 连续消息与结束信号

## Learning Objectives

- 在一条连接上连续传递多条消息，解释 `writeUTF` 如何划分边界。
- 区分一条空消息、正常结束、半条消息和等待超时。

## Prerequisites

会用 `ServerSocket.accept()` 取得连接，知道 TCP 按顺序交付字节。

## 1. 让接收者知道在哪里停下

**消息分帧（Framing）** 就是在连续字节中标明每一条消息的范围。常用办法有固定长度、分隔符和长度前缀。Java 数据流中的 `writeUTF` 使用长度前缀，适合两端都遵守该格式的短字符串通信。

```text
写入 "A"         写入 "茶"           写入 ""
00 01  41        00 03  E8 8C B6    00 00
长度   内容       长度   内容         长度为零
```

每个前缀由两个字节组成，高位在前，记录后面 **Modified UTF-8（修订版 UTF-8）** 的字节数。单条编码内容上限是 65535 字节。超出时 `writeUTF` 抛出 `UTFDataFormatException`。空字符和部分补充字符的编码与标准 UTF-8 有差异，跨语言通信要明确格式。

## 2. 发送完还要接收统计结果

下面用固定输入代替键盘。约定 `exit` 只退出本地输入循环，空字符串是一条有效消息，发送方关闭输出方向表示本批结束。

```java
import java.io.*;
import java.net.*;

class TcpBatch {
    public static void main(String[] args) throws Exception {
        InetAddress host = InetAddress.getByName("127.0.0.1");
        try (ServerSocket server = new ServerSocket(0, 8, host);
             Socket client = new Socket(host, server.getLocalPort());
             Socket peer = server.accept()) {
            client.setSoTimeout(2000);
            peer.setSoTimeout(2000);
            DataOutputStream out = new DataOutputStream(client.getOutputStream());
            for (String line : new String[]{"A", "茶", "", "exit"}) {
                if ("exit".equals(line)) break;
                out.writeUTF(line);
            }
            out.flush();
            client.shutdownOutput();

            PushbackInputStream source = new PushbackInputStream(peer.getInputStream());
            DataInputStream in = new DataInputStream(source);
            int count = 0;
            int first;
            while ((first = source.read()) != -1) {
                source.unread(first);  // 把长度前缀的首字节还给 readUTF
                System.out.println("[" + in.readUTF() + "]");
                count++;
            }
            DataOutputStream reply = new DataOutputStream(peer.getOutputStream());
            reply.writeInt(count);
            reply.flush();
            System.out.println(new DataInputStream(client.getInputStream()).readInt());
        }
    }
}
```

依次输出 `[A]`、`[茶]`、`[]` 和 `3`。`flush()` 推出缓冲中的数据。`shutdownOutput()` 让对端读完已有字节后看到流结束，同时保留本端接收结果的能力。直接关闭套接字输出流会连同套接字一起关闭。

## 3. 为什么要预读一个字节

| 到达情况 | 程序的观察结果 |
|---|---|
| 一条消息结束后，对方有序关闭发送方向 | 下一轮首字节读取返回 `-1`，退出循环 |
| 收到 `00 00` | `readUTF()` 返回空字符串，数量仍加一 |
| 收到 `00 03 41` 后流结束 | 已开始一条消息，还缺两个字节，`readUTF()` 抛出 `EOFException` |
| 对方没有继续发送，也没有关闭 | 读取等待，超过设定时限会抛出 `SocketTimeoutException` |

直接把所有 `EOFException` 都当作“正常下线”会掩盖消息中途被截断的问题。预读用来区分**边界处结束**和**帧内结束**。若连接必须复用来发送下一批，可以约定先传消息条数，避免每批都关闭输出方向。
