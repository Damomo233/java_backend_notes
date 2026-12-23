# Lecture 4：用 UDP 收发一条消息

## Learning Objectives

- 用 `DatagramSocket` 和 `DatagramPacket` 在本机收发一条中文消息。
- 从收到的数据报中取出有效内容、发送地址和发送端口。

## Prerequisites

会使用字节数组和字符集，理解 UDP 保留数据报边界。

## 1. 套接字和数据包各管什么

**数据报套接字（DatagramSocket）** 绑定本地端点，负责收发。**数据报对象（DatagramPacket）** 描述本次操作使用的字节范围和对端信息。

| 阶段 | 数据区 | 地址和端口 |
|---|---|---|
| 发送前 | 要发出的字节及长度 | 填写目标地址和目标端口 |
| 接收前 | 准备好接收缓冲区，指定最大接收长度 | 可以留空 |
| 接收后 | 从偏移量开始的有效字节 | 变成实际发送方的地址和端口 |

## 2. 先绑定接收端，再发送

为了在一个进程里观察两端，下面先创建两个套接字。数据报到达后可以暂存在系统的接收队列里，因此这里可以先调用 `send`，再调用 `receive`。

```java
import java.net.*;
import static java.nio.charset.StandardCharsets.UTF_8;

class UdpOnce {
    public static void main(String[] args) throws Exception {
        InetAddress host = InetAddress.getByName("127.0.0.1");
        try (DatagramSocket server = new DatagramSocket(0, host);
             DatagramSocket client = new DatagramSocket(0, host)) {
            server.setSoTimeout(2000);
            byte[] data = "茶A".getBytes(UTF_8);
            DatagramPacket out = new DatagramPacket(
                    data, data.length, host, server.getLocalPort());
            client.send(out);

            byte[] buffer = new byte[32];
            DatagramPacket in = new DatagramPacket(buffer, 4, 20);
            server.receive(in);
            String text = new String(in.getData(), in.getOffset(),
                                     in.getLength(), UTF_8);
            System.out.println(text + " / " + in.getLength());
            System.out.println(in.getAddress().getHostAddress());
            System.out.println(in.getPort() == client.getLocalPort());
        }
    }
}
```

`茶` 占 3 个 UTF-8 字节，`A` 占 1 个。发送长度要用 `data.length`，写成字符串的 `length()` 会只发出前两个字节，把汉字切断。

```text
茶A / 4
127.0.0.1
true
```

接收区从下标 4 开始，最多容纳 20 字节。这次只写入下标 4～7。按整个 32 字节数组解码会混进无关数据，即使数组恰好是新建的，也会读出多余的空字符。

## 3. 怎样把回信送回去

服务端可以直接使用 `in.getAddress()` 和 `in.getPort()` 构造回包的目标。此时客户端必须保持原套接字打开，并在该套接字上接收。

**常见错误** 是把回包发给 `server.getLocalPort()`。这个值属于服务端自己。另一个容易误判的地方是 `send` 正常返回只能说明本地发送调用完成，无法据此断定对方已经读到数据。例子为接收设置了 2 秒超时，超时会抛出 `SocketTimeoutException`。
