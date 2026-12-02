---
title: 'IOCP'
date: 2026-12-02 17:54:49
tags:
  - 'IOCP'
---

### I/O 的含义

在 IOCP 的语境里，最常见的 I/O 可以理解为由操作系统把数据从一个地方传到另一个地方。例如，读取文件时，数据从磁盘或系统文件缓存进入应用的内存缓冲区。网络接收时，系统把 socket 收到的数据放入应用提供的缓冲区。写入或发送时，缓冲区提供要传输的数据。

### 两个核心机制

- **用完成队列解耦 I/O 提交与完成处理。** 提交方发起异步 I/O。操作结束后，Windows 将完成包放入队列，工作线程通过 `GetQueuedCompletionStatus()` 取出结果并继续处理。
- **由内核控制工作线程并发，减少调度交接。** 例如端口并发值为 1 时，只要队列里还有完成包，正在运行的线程就能处理完一包后接着取下一包。需要唤醒线程时，Windows 按后进先出（LIFO）选最近进入等待的线程。该线程先前访问的数据可能还在 CPU 缓存里，这取决于实际的调度和缓存状态。

---

### CreateIoCompletionPort

创建 I/O 完成端口，或把一个支持重叠 I/O 的句柄关联到已有端口。关联后，该句柄的异步 I/O 完成通知就可以从这个端口取出。

```cpp
HANDLE CreateIoCompletionPort(
    HANDLE FileHandle,                 // 要关联的 I/O 句柄
    HANDLE ExistingCompletionPort,     // 目标完成端口
    ULONG_PTR CompletionKey,           // 取包时返回的句柄标识
    DWORD NumberOfConcurrentThreads    // 处理完成包的并发线程数上限
);
```

| 参数 | 可填值 |
| --- | --- |
| `FileHandle` | 支持重叠 I/O 的已打开句柄，或 `INVALID_HANDLE_VALUE`（创建空端口）。 |
| `ExistingCompletionPort` | `nullptr`（新建端口）或已有的 `port`。 |
| `CompletionKey` | 自定编号、转为 `ULONG_PTR` 的上下文指针，或 `0`。 |
| `NumberOfConcurrentThreads` | `0`（默认取逻辑处理器数）或正整数，仅创建时生效。 |

**初次创建 `port`**

```cpp
HANDLE port = CreateIoCompletionPort(INVALID_HANDLE_VALUE, nullptr, 0, 0);
```

成功时保存返回的端口句柄 `port`，后续连接都可以复用它。

**用 `port` 关联新的 `socketFd`**

```cpp
constexpr ULONG_PTR key = 101;
HANDLE result = CreateIoCompletionPort(
    reinterpret_cast<HANDLE>(socketFd), port, key, 0);
```

假设 `socketFd` 是新连接的 `SOCKET`。关联成功时 `result == port`。再接入一个连接时，传入它的 `socketFd` 和对应的 `key`，继续使用同一个 `port`。

两种调用失败时都返回 `nullptr`，可立即调用 `GetLastError()` 获取原因。

---

### OVERLAPPED

**同一个线程、同一个文件句柄，可以连续提交多笔异步读取。** 同步读取时，线程要等这次 `ReadFile` 返回才能发起下一次读取。用 `FILE_FLAG_OVERLAPPED` 打开文件后，`ReadFile` 可以在读取尚未完成时返回，同一个线程随即就能用这个句柄提交下一笔。

**每笔尚未完成的异步 I/O 都要有独立的 `OVERLAPPED`**。提交前将它零初始化。读取普通文件时，调用方通过其中的两个偏移字段指定**这笔读取从文件的第几个字节开始**。

```cpp
// 按 Windows SDK 的布局简写
struct OVERLAPPED {
    ULONG_PTR Internal;         // 输出用：系统填写，这笔 I/O 的状态
    ULONG_PTR InternalHigh;     // 输出用：系统填写，成功完成时实际传输的字节数
    union {
        struct {
            DWORD Offset;       // 输入用：文件起始偏移的低 32 位
            DWORD OffsetHigh;   // 输入用：文件起始偏移的高 32 位
        };
        PVOID Pointer;          // 与偏移字段共用存储，系统保留，不存业务指针
    };
    HANDLE hEvent;              // 输入用：可选的完成通知事件，通常使用 IOCP 时留空
};
```

**两个字段拼成一个 64 位字节偏移。** 计算式为 `(uint64_t(ov.OffsetHigh) << 32) | ov.Offset`。例如 `OffsetHigh = 1`、`Offset = 4096`，高位贡献 `1 × 2³²` 字节，低位贡献 4096 字节，所以这笔读取从文件的 **4 GiB + 4 KiB** 处开始。

**为什么异步读取要把位置放进请求里？** 同步调用 `ReadFile(..., nullptr)` 时，读取从文件句柄的当前位置开始，`SetFilePointerEx` 可以移动这个位置。用 `FILE_FLAG_OVERLAPPED` 打开文件后，`ReadFile(..., &ov)` 从这笔请求的 `Offset` 和 `OffsetHigh` 取起点，先调用 `SetFilePointerEx` 对这笔读取的起点没有作用。[微软对文件指针与重叠 I/O 的说明](https://learn.microsoft.com/zh-cn/windows/win32/api/fileapi/nf-fileapi-setfilepointerex#remarks)

例如，两个线程共用一个文件句柄，A 想读 0 字节处，B 想读 4096 字节处。若都先移动共享文件指针再读，B 可能在 A 移动后、读取前改掉位置。使用重叠 I/O 时，A 和 B 各自在自己的 `OVERLAPPED` 中填好偏移，两笔请求就可以同时在途。

**多笔请求同时在途时，业务要求的执行顺序由程序保证。** 例如，A 写入文件开头的 4 KiB，B 要读回这段新数据。即使先提交 A 再提交 B，Windows 也可能在 A 写完前执行 B。要保证 B 读到新数据，应在收到 A 的成功完成通知并确认写满 4 KiB 后，再提交 B。

---

### GetQueuedCompletionStatus

工作线程调用此函数，从 `port` 取出一个完成包。队列为空时，线程按指定的超时时间等待。

```cpp
BOOL GetQueuedCompletionStatus(
    HANDLE port,                // 输入：完成端口
    DWORD* bytes,               // 输出：实际传输的字节数
    ULONG_PTR* key,             // 输出：关联句柄时设置的标识
    OVERLAPPED** ppOverlapped,  // 输出：提交这笔 I/O 时传入的 OVERLAPPED 地址
    DWORD timeout               // 输入：最多等待多少毫秒
);
```

| 参数 | 调用时怎么填 |
| --- | --- |
| `port` | 传 `CreateIoCompletionPort()` 返回的端口句柄。 |
| `bytes` | 传 `DWORD` 变量的地址 `&bytes`。例如发送成功后，用它更新本次实际发送的字节数。 |
| `key` | 传 `ULONG_PTR` 变量的地址 `&key`，取回该句柄的 `CompletionKey`。 |
| `ppOverlapped` | 先声明 `OVERLAPPED* pOverlapped = nullptr`，再传 `&pOverlapped`。取到 I/O 完成包后，`pOverlapped` 指向当初提交的那个成员。 |
| `timeout` | `INFINITE` 表示一直等，`0` 表示立即返回，正整数表示最多等待的毫秒数。 |

**第三个参数用来认回连接。** 关联 `socketFd` 时如果填自定义编号 `101`，这个连接上多次 `WSASend()` 的完成包都会返回 `key == 101`。也可以在关联时填 `reinterpret_cast<ULONG_PTR>(conn)`，其中 `conn` 是有效的 `Connection*`。工作线程取包后用 `reinterpret_cast<Connection*>(key)` 找回同一个连接对象，访问它的连接状态。应用负责让该对象存活到相关完成包处理完毕。

**第四个参数用来认回具体请求。** 同一连接上可以同时有多笔发送，它们的 `key` 相同，各自的 `OVERLAPPED` 地址不同。要让工作线程从这个地址找回业务数据，有两点要记住。

- **应用必须建立这笔 I/O 的 `OVERLAPPED` 与实际缓冲区之间的对应关系。** 常用做法是把 `OVERLAPPED` 和缓冲区放进同一个 `Request`，或在 `Request` 中保存缓冲区指针。提交 `WSASend()` 时，`WSABUF.buf` 指定发送数据的位置。取包时，第四个参数只写回 `OVERLAPPED*`，由应用据此找回数据。
- **采用 `reinterpret_cast<Request*>(pOverlapped)` 直接转回请求对象时，`Request` 必须是标准布局类型，`OVERLAPPED` 必须是首个非静态数据成员。** 若用成员偏移恢复外层对象等其他方式，则按该方式定位 `Request`。每笔在途操作独占一个 `OVERLAPPED`，请求对象与缓冲区保持有效、地址稳定，直到完成处理结束。

```cpp
struct Request {
    OVERLAPPED overlapped{};  // Windows 跟踪这笔 I/O 使用的状态
    char data[1024];          // 这笔发送的实际数据
};
static_assert(std::is_standard_layout_v<Request>);
static_assert(offsetof(Request, overlapped) == 0);
```

假设这个端口的发送请求都使用上面的 `Request`。`req->data` 已填好 `len` 字节，`len` 类型为 `ULONG`，且在缓冲区容量内。下面摘出提交和成功取包两端的关键调用。

```cpp
// 提交方：传入数据地址和这笔操作的地址
WSABUF buf{len, req->data};
int rc = WSASend(socketFd, &buf, 1, nullptr, 0, &req->overlapped, nullptr);

// 工作线程：取回操作地址，找到原来的请求和数据
DWORD bytes = 0;
ULONG_PTR key = 0;
OVERLAPPED* pOverlapped = nullptr;
BOOL ok = GetQueuedCompletionStatus(port, &bytes, &key, &pOverlapped, INFINITE);
if (ok && pOverlapped) {
    auto* req = reinterpret_cast<Request*>(pOverlapped);
    // req->data 是原发送缓冲区，bytes 是本次实际发送的字节数。
}
```

提交端若收到 `SOCKET_ERROR`，立即检查 `WSAGetLastError()`。`WSA_IO_PENDING` 表示提交成功，其他错误表示提交失败。取包端若收到 `FALSE`，立即用 `GetLastError()` 取错误码。此时 `pOverlapped` 非空表示已取到一笔失败的 I/O，仍可找到对应请求。为空表示这次没有取到包，例如等待超时。

---

### 应用场景

- **TCP 建连**：服务端用 `AcceptEx()` 接受新连接，客户端用 `ConnectEx()` 发起连接。
- **TCP 收发**：`WSARecv()` 和 `WSASend()` 在已连接的 socket 上接收或发送字节流。
- **UDP 收发**：`WSARecvFrom()` 接收数据报并取得来源地址，`WSASendTo()` 向指定地址发数据报。
- **文件读写**：`ReadFile()` 和 `WriteFile()` 从本次请求指定的文件偏移开始读取或写入数据。
- **设备控制**：`DeviceIoControl()` 向驱动提交控制请求，例如查询磁盘容量。

**通用流程**

- **关联句柄。** 用 `FILE_FLAG_OVERLAPPED` 打开文件或设备，创建 socket 时可用 `WSASocketW` 指定 `WSA_FLAG_OVERLAPPED`。调用 `CreateIoCompletionPort` 把句柄关联到目标完成端口，每个句柄只需关联一次。

- **提交请求。** 每笔 I/O 使用独立的 `OVERLAPPED`。涉及数据收发时，通常用一个 `Request` 同时保存 `ov` 和缓冲区。例如调用 `ReadFile` 时，分别传入 `req.data` 和 `&req.ov`，前者指定数据写到哪里，后者标识这笔读取。

- **处理完成结果。** 工作线程调用 `GetQueuedCompletionStatus`，取回实际传输字节数 `bytes`、句柄标识 `key` 和原来的 `OVERLAPPED*`。读取成功时，系统已将数据写入提交时指定的缓冲区，工作线程用该指针找回 `Request`，即可处理 `data` 的前 `bytes` 个字节。
