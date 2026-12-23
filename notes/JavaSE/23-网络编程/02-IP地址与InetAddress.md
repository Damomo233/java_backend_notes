# Lecture 2：IP 地址与 InetAddress

## Learning Objectives

- 分清主机名、IP 地址和完整的网址。
- 用 `InetAddress` 选择本机测试地址，判断一次可达性检查能说明什么。

## Prerequisites

了解字节、二进制和十六进制，知道通信双方需要地址与端口。

## 1. 读懂一个 IP 地址

**IP 地址（Internet Protocol Address）** 用于在网络中定位接口。一台主机可以同时拥有回环、有线、无线等多个接口的地址。

| 版本 | 位数 | 书写方式 | 示例 |
|---|---|---|---|
| IPv4 | 32 位 | 每 8 位一组，写成十进制 | `192.168.1.66` |
| IPv6 | 128 位 | 每 16 位一组，写成十六进制 | `2001:db8::42` |

IPv4 中的 `192` 来自二进制 `11000000`，即 128 + 64。IPv6 每组可以省略前导零，连续的全零组可以用一次 `::` 压缩。`2001:db8::42` 展开后是 `2001:0db8:0000:0000:0000:0000:0000:0042`。

### 1.1 选对访问范围

- **回环地址（Loopback）** 如 `127.0.0.1` 和 `::1`，流量留在本机。手机访问自己的 `127.0.0.1`，找到的也是手机自己。
- **私有地址** 如 `192.168.1.66`，可在不同局域网中重复使用。局域网内其他设备要访问电脑上的程序，服务需要监听相应接口。
- **公网地址** 可以在公网路由。能否访问某个服务还取决于监听状态与网络配置。

## 2. 从主机名到地址对象

`https://example.org:8443/books` 中，主机名是 `example.org`，端口是 `8443`，路径是 `/books`。传给 `getByName` 的是主机名或 IP 字面量。

**名称解析（Name Resolution）** 可以使用本地主机配置、缓存或 DNS。一个名称可能对应多个地址，多个名称也可能指向同一个地址。

```java
import java.net.InetAddress;

class AddressDemo {
    public static void main(String[] args) throws Exception {
        InetAddress local = InetAddress.getByName("127.0.0.1");
        System.out.println(local.getHostAddress());
        System.out.println(local.isLoopbackAddress());

        for (InetAddress address : InetAddress.getAllByName("localhost")) {
            System.out.println(address.getHostAddress());
        }
    }
}
```

前两行依次打印 `127.0.0.1` 和 `true`。后面的循环列出本机对 `localhost` 的解析结果。若服务只监听 IPv4，客户端却选中 `::1`，即使都在同一台机器上，也可能无法连接。

| 方法 | 返回的信息 | 容易忽略的地方 |
|---|---|---|
| `getLocalHost()` | 由本地主机名解析出的地址 | 不保证是回环地址，也不枚举所有网卡 |
| `getHostName()` | 主机名 | 可能触发反向查询，查不到时可能返回地址文本 |
| `getHostAddress()` | 数字地址文本 | 不带端口 |
| `isReachable(1000)` | 在指定毫秒数内尝试判断可达性 | 结果受系统权限和网络策略影响 |

## 3. 为什么能 ping 通却打不开页面

```powershell
ipconfig
ping 127.0.0.1
```

Windows 上，第一条命令列出接口配置，第二条检查回环地址的回应。即使菜单服务已经停止，回环仍可能应答。排查时依次确认**解析出的地址、服务监听的地址与端口、双方使用的应用协议**。仅凭可达性结果无法判断 HTTP 响应是否正确。
