---
title: "2026-11-20 - Flask - Learning Point 79"
tags:
  - learning
  - flask
created: 2026-11-20
---

# Sending Files Without Blocking: send_file, X-Sendfile, and the Offload Pattern

## English

Flask's send_file is deceptively simple: give it a path and it returns a response streaming that file. Under the hood it sets Content-Length, guesses a Content-Type from the extension, handles Range requests for partial downloads and video seeking, and generates an ETag and Last-Modified so conditional GETs work. That is a lot of correct behavior for one call, and it is usually the right choice for small-to-medium files. But the streaming happens inside your Python worker process, which means every byte of every download occupies a worker that could be serving other requests.

This is the core tension. A Gunicorn worker serving a 500 MB video for two minutes is a worker not answering anyone else. With a handful of workers, a few slow downloads can stall your whole app. The pattern that solves this is offloading: let the reverse proxy (Nginx, Apache) serve the bytes and let Flask just tell it which file to send. Nginx understands the X-Accel-Redirect header — Flask returns a response with that header pointing to an internal Nginx location, and Nginx takes over the transfer. Apache has a similar mechanism with X-Sendfile. The file never passes through Python, so the worker returns to the pool immediately.

The trade-off is that you lose Flask's access control at the byte level. With offloading, the proxy serves whatever file you name, so the authorization check must happen in Flask before you emit the header, and the internal location must not be reachable directly by clients. You map a logical name (like a file ID) to a real path in Flask, check permissions, then emit the internal redirect. If you get that mapping wrong, you have built a file disclosure bug. This is why offloading is a deliberate architectural choice, not a default.

There are also correctness details inside send_file worth knowing. Passing conditional=True (the default in modern Flask) enables Range and conditional request handling, which is what lets a browser resume a download or a video player seek. If you serve user-uploaded files, never build the path by concatenating request data — resolve to a stored path and validate it is inside your upload directory, because path traversal via .. or symlinks is a real attack. And set as_attachment=True with a download_name when the browser should save rather than render, especially for anything that could execute as HTML.

For a prototype, send_file is fine. For a service that serves large files to many users, the offload pattern is the difference between a responsive app and one that mysteriously hangs whenever someone downloads a big report. Know which regime you are in before you ship.

## 中文

Flask 的 send_file 看似簡單：給它一個路徑，它就回傳一個串流該檔案的回應。在底層，它會設定 Content-Length、依副檔名猜測 Content-Type、處理 Range 請求以支援部分下載和影片拖曳，並產生 ETag 和 Last-Modified 讓條件式 GET 得以運作。一次呼叫就做到這麼多正確的行為，對小到中型檔案來說通常是正確選擇。但串流是在你的 Python worker 行程內發生的，代表每一次下載的每一個位元組都佔用一個本可服務其他請求的 worker。

這就是核心矛盾。一個 Gunicorn worker 花兩分鐘服務 500 MB 的影片，就是一個不回應其他人的 worker。只有少數幾個 worker 時，幾個慢速下載就能讓整個應用程式卡住。解決這個問題的模式叫解除安裝（offload）：讓反向代理（Nginx、Apache）來送位元組，Flask 只告訴它要送哪個檔案。Nginx 認得 X-Accel-Redirect 標頭——Flask 回傳一個帶有該標頭、指向 Nginx 內部 location 的回應，Nginx 就接手傳輸。Apache 有類似的機制叫 X-Sendfile。檔案從不經過 Python，所以 worker 立刻回到池中。

代價是你失去了 Flask 在位元組層級的存取控制。解除安裝時，代理會送出你指定的任何檔案，所以授權檢查必須在你發出標頭之前於 Flask 內完成，而且該內部 location 不能被客戶端直接觸及。你在 Flask 裡把一個邏輯名稱（例如檔案 ID）對應到真實路徑、檢查許可權，然後發出內部重導向。如果這個對應做錯了，你就造出了一個檔案外洩漏洞。這就是為什麼解除安裝是刻意的架構選擇，而不是預設行為。

send_file 內部還有一些值得知道的正確性細節。傳入 conditional=True（現代 Flask 的預設值）會啟用 Range 和條件式請求處理，這正是讓瀏覽器能續傳下載、影片播放器能拖曳的原因。如果你要送使用者上傳的檔案，絕不要用串接請求資料的方式組出路徑——要解析到一個儲存的路徑，並驗證它位於你的上傳目錄之內，因為透過 .. 或符號連結進行的路徑穿越是真實的攻擊。而當瀏覽器應該儲存而非渲染時，設定 as_attachment=True 並附上 download_name，尤其是任何可能被當成 HTML 執行的東西。

對原型來說，send_file 沒問題。對一個要服務大量使用者、傳送大檔案的服務來說，解除安裝模式就是「有反應的應用程式」和「只要有人下載大報告就神秘卡住」之間的差別。出貨前先搞清楚你身處哪個情境。

## Key Takeaway

send_file is correct for small files, but large downloads should be offloaded to the reverse proxy via X-Accel-Redirect or X-Sendfile so Python workers are never tied up streaming bytes.

## Related Concepts
- X-Accel-Redirect
- Range requests and conditional GET

## Diagram
```mermaid
flowchart TD
    A[Client requests file] --> B[Flask route handles request]
    B --> C[Check authorization and map file ID to path]
    C --> D{Offload enabled}
    D -->|No| E[send_file streams bytes through Python worker]
    D -->|Yes| F[Return X Accel Redirect header to proxy]
    F --> G[Proxy serves file from internal location]
    E --> H[Worker busy for whole transfer]
    G --> I[Worker freed immediately]
    H --> I
```
