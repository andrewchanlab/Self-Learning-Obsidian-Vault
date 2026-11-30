---
title: "2026-11-26 - MinIO - Learning Point 91"
tags:
  - learning
  - minio
created: 2026-11-26
---

# Idle Timeouts, Keep-Alive, and Why Long Uploads Die at the Proxy

## English

A surprisingly common MinIO support question is some version of: 'large uploads fail after exactly five minutes, but small ones work fine.' The bytes are fine, the credentials are fine, the bucket policy is fine. What is broken is a timeout somewhere between the client and the server, and understanding the timeout chain is the fastest way to fix it. Every hop in the path, from the client's HTTP library to the reverse proxy to the load balancer to MinIO itself, can impose its own idle and request timeouts, and the effective timeout is the smallest of them.

Start with the client. Most HTTP libraries have a default read or write timeout measured in seconds or tens of seconds. A library that expects responses in milliseconds will happily kill a slow PUT after thirty seconds. In Go's net/http, for example, the client's Timeout field covers the entire request including reading the body, so a large upload needs it set generously or left to a context deadline. Python's requests library has no default timeout at all, which is arguably worse: a stalled upload hangs forever. Whatever client you use, know its default and set it deliberately for large objects.

Next is the reverse proxy. Nginx has `client_body_timeout` and `proxy_read_timeout`, both measured in seconds of inactivity between successive read operations, not total request duration. A long upload that streams steadily will not trip an idle timer as long as bytes keep flowing; an upload that pauses (because the client is buffering, or the network hiccups) can. HAProxy has `timeout client` and `timeout server` with the same idle semantics. The trap is thinking of these as 'maximum upload time' when they are actually 'maximum silence'. A ten-gigabyte upload can succeed if it streams continuously, and a one-megabyte upload can fail if the client stalls for the timeout window.

Then there is MinIO itself. It has its own read and write timeouts configurable through the Admin API, and its defaults are usually generous enough that they are not the problem. But if you have tuned them down for some reason, or if a load balancer in front is terminating idle connections, MinIO will see a broken pipe and abort the upload. The server side usually logs this clearly, so if the client sees a connection reset and the server log shows a closed connection, the culprit is upstream, not MinIO.

The practical fix is a combination of three things: raise the client timeout for large objects, raise the proxy idle timeouts to comfortably exceed the longest expected pause (not the longest expected upload), and use multipart upload for anything large enough to be at risk. Multipart upload is the real answer because it breaks one long-lived connection into many short PUTs, each of which can be retried independently. A five-minute idle timeout is no longer a threat if each part finishes in thirty seconds. The timeout chain is not something to fight, it is something to design around, and multipart is how you design around it.

## 中文

一個出奇地常見嘅 MinIO 支援問題係咁樣嘅：「大檔案上傳啱啱好五分鐘就失敗，但細檔案冇事。」位元組冇事，憑證冇事，bucket 策略都冇事。壞咗嘅係客戶端同伺服器之間某處嘅 timeout，而理解成條 timeout 鏈就係最快嘅修復方法。路徑上每一跳，由客戶端嘅 HTTP 庫、到反向代理、到負載平衡器、再到 MinIO 本身，都可以施加自己嘅閒置同請求 timeout，而有效嘅 timeout 就係佢哋之中最細嗰個。

先講客戶端。大部分 HTTP 庫都有預設嘅讀或寫 timeout，以秒或者幾十秒計。一個預期回應係毫秒級嘅庫，會好樂意喺三十秒後殺死一個慢嘅 PUT。例如 Go 嘅 net/http，client 嘅 Timeout 欄位覆蓋成個請求包括讀取 body，所以大檔案上傳要嘛設得寬鬆，要嘛交由 context deadline 控制。Python 嘅 requests 庫預設完全冇 timeout，某程度上更差：一個卡住嘅上傳會永遠掛住。無論你用邊個客戶端，都要知道佢嘅預設值，並且為大 object 刻意設定。

跟住係反向代理。Nginx 有 `client_body_timeout` 同 `proxy_read_timeout`，兩者都以連續讀取操作之間嘅閒置秒數計，而唔係成個請求嘅總時長。一個穩定串流嘅長上傳，只要位元組持續流動就唔會觸發閒置計時器；一個會停頓嘅上傳（因為客戶端喺緩衝，或者網路有陣痛）就會。HAProxy 有 `timeout client` 同 `timeout server`，閒置語義一樣。陷阱係將呢啲諗成「最長上傳時間」，但佢哋實際上係「最長靜默時間」。一個十 GB 上傳只要持續串流就可以成功，而一個一 MB 上傳如果客戶端停頓超過 timeout 視窗就會失敗。

然後係 MinIO 本身。佢有自己嘅讀寫 timeout，可以透過 Admin API 設定，而預設值通常夠寬鬆，唔會係問題所在。但如果你因為某啲原因調細咗，或者前面有個負載平衡器終止閒置連線，MinIO 就會見到 broken pipe 並中止上傳。伺服器端通常會清楚記錄，所以如果客戶端見到連線重置而伺服器日誌顯示連線被關閉，罪魁禍首就喺上游，唔係 MinIO。

實際嘅修法係三樣嘢嘅組合：為大 object 調高客戶端 timeout，將代理嘅閒置 timeout 調高到舒服地超過預期最長停頓（而唔係預期最長上傳），並且對任何大到有風險嘅嘢用 multipart upload。Multipart upload 先係真正答案，因為佢將一條長命連線拆成好多個短 PUT，每個都可以獨立重試。如果每部分三十秒內完成，五分鐘閒置 timeout 就唔再係威脅。Timeout 鏈唔係用嚟對抗嘅，係用嚟繞住設計嘅，而 multipart 就係你繞住佢設計嘅方法。

## Key Takeaway

Large upload failures are almost always the smallest timeout in the chain, and multipart upload sidesteps the problem by replacing one long connection with many short retryable ones.

## Related Concepts
- Multipart Upload and Lifecycle Policies
- The Reverse Proxy in Front

## Diagram
```mermaid
flowchart TD
    A[Client HTTP library] --> B[Reverse proxy]
    B --> C[Load balancer]
    C --> D[MinIO server]
    A --> E[Client timeout]
    B --> F[Proxy idle timeout]
    C --> G[Load balancer idle timeout]
    D --> H[Effective timeout is smallest]
```
