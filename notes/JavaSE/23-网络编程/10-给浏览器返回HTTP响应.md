# Lecture 10：给浏览器返回 HTTP 响应

## Learning Objectives

- 看懂浏览器发送的简单 GET 请求，区分请求头结束与连接结束。
- 构造带中文正文的 HTTP/1.1 响应，按实际编码计算长度。

## Prerequisites

理解 TCP 双向字节流，会使用字符集把字符串编码成字节。

## 1. 浏览器期待什么格式

在浏览器里访问 `http://127.0.0.1:8080/menu` 时，浏览器充当客户端。建立 TCP 连接后，下面是一个简化的 HTTP/1.1 请求。

```http
GET /menu HTTP/1.1
Host: 127.0.0.1:8080
Connection: close

```

第一行依次是方法、请求目标和协议版本。接着是首部字段，用一个空行结束首部区。这个 GET 请求没有正文，读取空行后就可以返回菜单。如果一直读到流末尾，浏览器可能还在等响应，两端就会互相等待。

## 2. 先算正文，再写首部

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 13
Connection: close

<p>菜单</p>
```

| 部分 | 浏览器如何理解 |
|---|---|
| 状态行 | HTTP 版本为 1.1，状态码 200 表示成功 |
| `Content-Type` | 按 UTF-8 解码，按 HTML 解释 |
| `Content-Length` | 读取 13 个正文**字节**，不包含首部和分隔空行 |
| `Connection: close` | 本次响应结束后关闭连接 |

`<p>` 和 `</p>` 合计 7 个 ASCII 字节，“菜单”占 6 个 UTF-8 字节。正文没有额外换行。首部行用 `\r\n` 结束，最后一个字段之后再写一次 `\r\n` 形成空行。

## 3. 实现一个只处理一次访问的服务

保存为 `MenuServer.java`，运行后在浏览器中打开程序打印的地址。示例仅监听本机，约定接收简单、无正文的 GET 请求。

```java
import java.io.*;
import java.net.*;
import static java.nio.charset.StandardCharsets.*;

class MenuServer {
    static void respond(Socket peer) throws IOException {
        peer.setSoTimeout(3000);
        BufferedReader input = new BufferedReader(
                new InputStreamReader(peer.getInputStream(), ISO_8859_1));
        String request = input.readLine();
        if (request == null || !request.startsWith("GET ")) return;
        String line;
        while ((line = input.readLine()) != null && !line.isEmpty()) {
            // 这个固定页面不需要使用各字段的值
        }
        if (line == null) return;  // 首部尚未完整到达

        byte[] body = "<p>菜单</p>".getBytes(UTF_8);
        String headers = "HTTP/1.1 200 OK\r\n"
                + "Content-Type: text/html; charset=UTF-8\r\n"
                + "Content-Length: " + body.length + "\r\n"
                + "Connection: close\r\n\r\n";
        OutputStream out = peer.getOutputStream();
        out.write(headers.getBytes(US_ASCII));
        out.write(body);
        out.flush();
    }

    public static void main(String[] args) throws Exception {
        InetAddress host = InetAddress.getByName("127.0.0.1");
        try (ServerSocket server = new ServerSocket(0, 8, host)) {
            System.out.println("http://127.0.0.1:" + server.getLocalPort() + "/menu");
            try (Socket peer = server.accept()) {
                respond(peer);
            }
        }
    }
}
```

端口由系统分配，实际访问时以打印值为准。`respond` 写响应，外层 `try` 负责关闭连接。这里直接写出字节，使用 `writeUTF` 会在状态行前多出两个长度字节，破坏浏览器期待的格式。

## 4. 页面看起来不对时先检查什么

- **一直等待**。检查有没有发出首部末尾的空行，声明的长度是否超过实际正文长度。
- **中文乱码**。确认编码正文时使用的字符集与 `Content-Type` 中声明的一致。
- **刷新失败**。示例只调用了一次 `accept()`，处理完就退出。要反复访问，需要让监听器继续接受连接。

该例只展示一种请求和固定响应。它没有实现完整的请求校验、首部大小限制、请求正文处理或长连接复用。实际 Web 应用可交给成熟的 HTTP 服务器处理这些细节。
