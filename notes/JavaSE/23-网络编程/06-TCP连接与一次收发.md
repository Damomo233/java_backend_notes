# Lecture 6：TCP 连接与一次收发

## Learning Objectives

- 分清监听连接的 `ServerSocket` 与读写数据的 `Socket`。
- 用一对数据流发送和接收一个字符串，定位连接和读取各自的等待点。

## Prerequisites

理解 TCP 是双向字节流，能使用输入流、输出流和自动关闭资源的语法。

## 1. 服务端为什么要用两种套接字

```text
客户端                                        服务端
                                     new ServerSocket(...) 开始监听
new Socket(host, port) ── 建立连接 ──> accept() 取出已建立的连接
客户端 Socket                           服务端的连接 Socket
输出流 ─────────── 一条消息 ───────────> 输入流
```

**监听套接字（ServerSocket）** 负责接受新连接。每次 `accept()` 返回一个独立的 **连接套接字（Socket）**，它提供输入和输出流。关闭某条连接后，监听套接字仍可继续接收新连接。

## 2. 在一台机器上走完一次收发

```java
import java.io.*;
import java.net.*;

class TcpOnce {
    public static void main(String[] args) throws Exception {
        InetAddress host = InetAddress.getByName("127.0.0.1");
        try (ServerSocket listener = new ServerSocket(0, 8, host);
             Socket client = new Socket(host, listener.getLocalPort());
             Socket peer = listener.accept()) {
            peer.setSoTimeout(2000);
            DataOutputStream out = new DataOutputStream(client.getOutputStream());
            DataInputStream in = new DataInputStream(peer.getInputStream());
            out.writeUTF("取号 17");
            out.flush();
            System.out.println(in.readUTF());
            System.out.println(peer.getRemoteSocketAddress()
                                   .equals(client.getLocalSocketAddress()));
        }
    }
}
```

第一行输出 `取号 17`，第二行输出 `true`。服务端眼里的远端地址与端口，正是客户端使用的本地地址与端口。关闭外层的 `Socket` 时，它关联的流也会关闭。

**为何一个线程也能完成演示？** 创建监听套接字后，操作系统就能完成握手并将已建立的连接排队，随后程序调用 `accept()` 取出连接。如果把 `accept()` 放在创建客户端之前，同一个线程会先停下来等待，无法走到发起连接的那一行。

## 3. 从停住的位置判断原因

| 停在何处 | 等待的对象 | 处理办法 |
|---|---|---|
| `connect` | 建立连接 | 核对目标地址、端口和监听状态，可指定连接超时 |
| `listener.accept()` | 待取出的新连接 | 确认客户端已发起连接，需要时给监听器设置超时 |
| `in.readUTF()` | 一条完整的长度前缀消息 | 检查发送格式和刷新操作，给连接设置读取超时 |

`peer.setSoTimeout(2000)` 只影响该连接上阻塞的读取。要给连接建立设置时限，可以先 `new Socket()`，再调用 `connect(new InetSocketAddress(host, port), 2000)`。

**双方要用同一种格式。** `writeUTF` 会在文本之前写长度。用 `readLine` 去读这段数据可能读到额外字符，或一直等待根本没有发送的换行符。
