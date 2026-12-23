# Lecture 5：UDP 循环接收与截断

## Learning Objectives

- 复用同一个接收缓冲区处理多次发送，避免读到上一次留下的字节。
- 区分主动退出、等待超时和数据报截断。

## Prerequisites

理解 `DatagramPacket` 的偏移量、有效长度和来源端口。

## 1. 为什么一个端口可以接收多个人的消息

未限定对端的 UDP 套接字可以接收不同发送方发往它的数据报。每次 `receive` 返回后，来源信息都对应本次收到的包。

```text
甲 端口 51001 ── "apple" ──┐
                          ├── 接收端 6666 ── 循环 receive
乙 端口 51002 ── "OK" ─────┘
```

若要把消息交给另一个线程，需要先复制有效字节和来源信息，或先解码成独立字符串。直接把同一个包对象反复交给工作线程，下一轮接收可能覆盖上一轮的数据。

## 2. 五个字节的缓冲区能装下什么

```java
import java.net.*;
import static java.nio.charset.StandardCharsets.UTF_8;

class UdpLoop {
    public static void main(String[] args) throws Exception {
        InetAddress host = InetAddress.getByName("127.0.0.1");
        try (DatagramSocket receiver = new DatagramSocket(0, host);
             DatagramSocket a = new DatagramSocket(0, host);
             DatagramSocket b = new DatagramSocket(0, host)) {
            receiver.setSoTimeout(2000);
            byte[] buf = new byte[5];
            DatagramPacket packet = new DatagramPacket(buf, buf.length);
            for (String line : new String[]{"apple", "OK", "1234567", "exit"}) {
                if ("exit".equals(line)) break;
                DatagramSocket sender = line.equals("OK") ? b : a;
                byte[] bytes = line.getBytes(UTF_8);
                sender.send(new DatagramPacket(bytes, bytes.length,
                                               host, receiver.getLocalPort()));
                packet.setLength(buf.length);  // 明确本轮可接收的上限
                receiver.receive(packet);
                String who = packet.getPort() == a.getLocalPort() ? "甲" : "乙";
                System.out.println(who + " " + new String(
                        buf, packet.getOffset(), packet.getLength(), UTF_8));
            }
        }
    }
}
```

这里每发一包就接收一包，便于观察数组变化。两个发送端独立运行时，到达次序由实际传输决定。

| 本轮输入 | 数组内容 | 有效长度 | 打印结果 |
|---|---|---|---|
| `apple` | `a p p l e` | 5 | 甲 apple |
| `OK` | `O K p l e` | 2 | 乙 OK |
| `1234567` | `1 2 3 4 5` | 5 | 甲 12345 |

### 2.1 短包之后为何还有旧字节

第二轮只写入两个字节。`setLength` 指定接收上限，并不清空数组。解码时读取 `getLength()` 指出的有效范围，就不会把旧的 `ple` 拼到新消息中。

### 2.2 长包剩下的两个字节去哪了

第三轮发生**截断（Truncation）**。尾部的 `67` 被丢弃，下一次接收会等待新的数据报。恰好装满和发生截断都可能得到长度 5。若协议要求最多接收 5 字节，可以准备 6 字节空间，收到超过 5 字节的包就整包拒绝。

**接收数组的容量不决定网络允许发送的上限。** 即使分配 64 KiB 数组，也要考虑协议首部和网络路径能承载的大小。中文被截断还可能产生不完整的字符。

## 3. 发送端退出后，接收端还在等什么

示例在发送之前检查 `exit`，所以它只是本地命令。独立运行的 UDP 接收端收不到结束通知。需要定时检查停止条件时，可以捕获接收超时并检查标志。一次超时只说明等待期内没有可取的数据报。
