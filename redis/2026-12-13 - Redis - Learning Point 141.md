---
title: "2026-12-13 - Redis - Learning Point 141"
tags:
  - learning
  - redis
created: 2026-12-13
---

# The Redis Client Protocol in Practice: Sending Commands by Hand and Reading Replies

## English

Most people meet Redis through a library, so the wire format stays invisible. But understanding what a client actually sends makes debugging far easier. Redis uses a simple text-based protocol called RESP (REdis Serialization Protocol). Every command is sent as an array of bulk strings: the client first writes the array header with a count of elements, then for each element writes its byte length followed by the bytes and a carriage-return line-feed pair. So the command SET user:1 alice becomes roughly the bytes for an array of three elements, then the three strings in turn. Because the length is declared up front, Redis never has to scan for a delimiter inside your data — a value containing spaces, newlines, or even null bytes is unambiguous.

The replies use a different first byte to tell the client what kind of answer it got. A plus sign means a simple status reply such as OK. A minus sign means an error, and the rest of the line is the human-readable message. A colon means an integer reply, which is what INCR or DEL return. A dollar sign means a bulk string: a length, then the raw bytes, with a special length of negative one meaning a nil reply for a missing key. An asterisk means an array, whose elements are themselves typed replies, which is how commands like MGET or LRANGE return multiple values. This type-tag design lets a client parse a reply without knowing in advance which command produced it.

You can see all of this yourself with a raw socket. Connecting with a tool like netcat or telnet to the Redis port and typing a protocol line directly, followed by the arguments, is enough to run a command. On the server side, `redis-cli MONITOR` streams every command the instance receives, which is invaluable when a client library is doing something surprising — you can see the exact arguments and their order. To inspect the bytes on the wire rather than the decoded commands, `tcpdump` on the Redis port or `redis-cli --pipe` (which reads raw RESP from stdin) are the practical tools. Watching a single GET round trip in raw form makes the cost of pipelining obvious: the request and the reply are each a small number of bytes, and the wall-clock time is dominated by the network trip, not the encoding.

The protocol is also why some client behaviours exist. Because a bulk string declares its length, a client can pre-allocate a buffer of exactly the right size, and it must read the trailing line-feed after the payload. Because errors are a distinct type rather than an exception in the stream, a client has to decide whether to surface them as exceptions, return values, or log lines — and libraries differ. And because the protocol is line-oriented for the header but binary-safe for the payload, a client that mishandles the length prefix will corrupt data containing newline bytes.

The practical takeaway is that RESP is deliberately boring. It is not a serialization format for your objects; it is a framing format for commands and replies. When you see a confusing error from a client, or a reply that looks truncated, dropping to the raw protocol with a small script or redis-cli's raw mode usually reveals in seconds whether the problem is your data, your client, or the connection. Understanding the framing turns Redis from a black box into a server you can talk to directly.

## 中文

大部分人透過客戶端程式庫接觸 Redis，所以線路格式一直隱形。但了解客戶端實際送出什麼，對除錯有極大幫助。Redis 使用一套簡單的文字協定，稱為 RESP（REdis Serialization Protocol，Redis 序列化協定）。每條命令都以「bulk string 陣列」的形式送出：客戶端先寫出陣列標頭與元素數量，然後對每個元素寫出它的位元組長度、接著是位元組本身，再加一組回車換行。所以 SET user:1 alice 這條命令，大致上就是一個三元素陣列的位元組，接著是三個字串。因為長度事先宣告，Redis 永遠不必在你資料裡尋找分隔符——即使值裡有空格、換行、甚至 null 位元組，也不會有歧義。

回覆則用不同的首字元告訴客戶端收到哪種答案。加號代表簡單狀態回覆，例如 OK。減號代表錯誤，該行其餘部分是給人看的訊息。冒號代表整數回覆，INCR 或 DEL 就是回這種。錢號代表 bulk string：先長度、再原始位元組，長度為負一則代表鍵不存在時的 nil 回覆。星號代表陣列，其元素本身也是帶型別的回覆，MGET 或 LRANGE 這類命令就是這樣回傳多個值。這種「型別標籤」設計，讓客戶端不必事先知道是哪條命令產生回覆，也能解析。

你可以用原始 socket 親自看到這一切。用 netcat 或 telnet 這類工具連上 Redis 埠，直接輸入協定行與參數，就足以執行一條命令。在伺服器端，`redis-cli MONITOR` 會串流顯示實例收到的每一條命令，當客戶端程式庫行為出乎意料時，這非常有用——你可以睇到確切的參數同埋次序。若果想睇線路上實際傳輸嘅位元組而唔係解碼後嘅命令，實際工具係用 `tcpdump` 捉 Redis 埠，或者用 `redis-cli --pipe`（由標準輸入讀取原始 RESP）。把一次 GET 往返以原始形式看清楚，就能明白管線化的成本：請求與回覆各自只是少量位元組，真正耗時的是網路往返，而非編碼。

協定也解釋了某些客戶端行為的由來。因為 bulk string 宣告了長度，客戶端可以預先配置剛好大小的緩衝區，而且必須在讀完內容後再讀掉結尾的換行。因為錯誤是串流中一種獨立型別，而非例外，客戶端必須自行決定要把它當例外拋出、當回傳值、還是寫進日誌——各程式庫做法不同。也因為標頭是行導向、內容卻是二進位安全，客戶端若處理錯長度前綴，就會破壞含換行位元組的資料。

實務上的重點是：RESP 刻意設計得很無聊。它不是你的物件的序列化格式，而是命令與回覆的「框架」格式。當你看到令人困惑的客戶端錯誤，或看起來被截斷的回覆，用一支小腳本或 redis-cli 的原始模式降到協定層，通常幾秒內就能看出問題出在你的資料、你的客戶端、還是連線。理解這層框架，Redis 就從黑盒變成一個你能直接對話的伺服器。

## Key Takeaway

RESP is a length-prefixed, type-tagged framing protocol, and reading it raw is the fastest way to diagnose client problems.

## Related Concepts
- Bulk strings and nil replies
- Pipelining and round-trip cost

## Diagram
```mermaid
flowchart TD
    A[Client builds command] --> B[Write array header count]
    B --> C[Write length and bytes per element]
    C --> D[Redis reads full command]
    D --> E[Redis executes command]
    E --> F[Redis sends typed reply]
    F --> G[Client reads first byte]
    G --> H[Client parses reply by type]
```
