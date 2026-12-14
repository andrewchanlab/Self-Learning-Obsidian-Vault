---
title: "2026-12-14 - Flask - Learning Point 151"
tags:
  - learning
  - flask
created: 2026-12-14
---

# Range Requests, Partial Content, and Resumable Downloads

## English

When you send a large file to a browser, the browser may not want all of it at once. A video player wants the first few megabytes to start playing, then more as needed. A download manager wants to resume an interrupted transfer. Both are possible because HTTP supports byte ranges: a client can ask for bytes 0 through 1048575 of a file using the Range: bytes=0-1048575 header, and a cooperative server replies with 206 Partial Content, a Content-Range header describing which slice it sent, and just those bytes.

Flask supports this for free when you use send_file. Werkzeug inspects the request's Range header, validates it against the file's size, and either returns the whole file (200) or a slice (206). It also handles the If-Range header, which lets a client say 'only send me the range if the file has not changed since this validator' — a mechanism that prevents a resumed download from stitching together bytes from two different versions of a file. If the client asks for a range beyond the file's end, the correct response is 416 Range Not Satisfiable with a Content-Range header indicating the actual size.

There are subtleties. First, send_file with conditional=True (the default in modern Flask) is what enables range support; if you disable it, ranges are ignored and you always get the whole file. Second, if you use the X-Sendfile offload pattern — where Flask tells Nginx to serve the file itself — range handling moves to Nginx, which does it correctly but with its own configuration. Mixing the two (Flask computing ranges and Nginx also doing so) produces nonsense. Third, if you generate content on the fly rather than serving a file on disk, range support is your responsibility: you must parse the Range header, compute the requested slice, and return 206 with the right Content-Range. Flask does not do this for you because it has no file to inspect.

A practical example: a PDF viewer in the browser fetches a document and issues range requests to jump to page 200. If your endpoint ignores Range and returns the whole file every time, the viewer still works but downloads the file repeatedly, which is slow and wasteful. If your endpoint returns 206 correctly, the viewer jumps instantly. The difference is invisible in small tests and glaring in production.

One last trap: range requests interact with compression. If a reverse proxy gzips a response, the byte offsets the client asked for no longer correspond to the compressed stream, and the server must either disable compression for ranged responses or handle it carefully. Most proxies do the right thing, but if you are debugging a corrupted download, check whether compression is in the path. The general lesson is that HTTP's features are compositional, and features that seem independent — ranges, compression, caching — can interfere in ways the specification anticipates but your configuration may not.

## 中文

當你把一個大檔案送給瀏覽器，瀏覽器未必想一次拿全部。影片播放器想先拿頭幾 MB 開始播，之後再按需要拿更多。下載管理員想續傳被中斷的傳輸。兩者都做得到，因為 HTTP 支援位元組範圍：客戶端可以用 Range: bytes=0-1048575 標頭要求檔案的 0 到 1048575 位元組，願意的伺服器就回 206 Partial Content、一個描述送了哪一段的 Content-Range 標頭，以及就那幾個位元組。

當你使用 send_file 時，Flask 免費支援這件事。Werkzeug 會檢查請求的 Range 標頭、對照檔案大小驗證，然後要麼回整個檔案（200），要麼回一段（206）。它也會處理 If-Range 標頭，讓客戶端可以說「只有在檔案自這個驗證器以來沒變過時，才送我這段」——這機制防止續傳把兩個不同版本檔案的位元組縫在一起。若客戶端要求的範圍超出檔案尾端，正確回應是 416 Range Not Satisfiable，並附上指出實際大小的 Content-Range 標頭。

當中有微妙之處。第一，send_file 的 conditional=True（現代 Flask 的預設值）才會啟用範圍支援；你把它關掉，Range 就被忽略，永遠拿到整個檔案。第二，若你用 X-Sendfile 解除安裝模式——Flask 叫 Nginx 自己送檔——範圍處理就搬到 Nginx 身上，它做得對，但有自己的設定。兩者混用（Flask 算範圍、Nginx 又算一次）只會產生無意義的結果。第三，若你是即時產生內容而非送磁碟上的檔案，範圍支援就是你的責任：你必須解析 Range 標頭、算出被要求的那一段、回 206 並附正確的 Content-Range。Flask 不會替你這樣做，因為它根本沒有檔案可檢查。

一個例項：瀏覽器裡的 PDF 檢視器抓取檔案，並發出範圍請求以跳到第 200 頁。若你的端點忽略 Range、每次都回整個檔案，檢視器仍然能用，但會反覆下載檔案，又慢又浪費。若你的端點正確回 206，檢視器就瞬間跳頁。這差別在小測試裡看不見，在生產環境卻很刺眼。

最後一個陷阱：範圍請求與壓縮會互動。若反向代理把回應 gzip 了，客戶端要求的位元組位移就不再對應壓縮後的串流，伺服器要麼對範圍回應停用壓縮，要麼小心處理。多數代理會做對，但若你在追查損壞的下載，先檢查路徑上有沒有壓縮。普遍的道理是：HTTP 的功能是可組合的，看似獨立的功能——範圍、壓縮、快取——會以規範預期得到、但你的設定未必預期得到的方式互相干擾。

## Key Takeaway

send_file gives you 206 Partial Content and resumable downloads for free, but only for real files on disk — generated content and proxied offloads shift range handling elsewhere.

## Related Concepts
- HTTP 206 Partial Content
- send_file and X-Sendfile

## Diagram
```mermaid
flowchart TD
    A[Client sends Range header] --> B[Werkzeug inspects Range]
    B --> C{File served by send_file}
    C -->|yes| D[Validate range against size]
    C -->|no| E[Range support is your job]
    D --> F{Range satisfiable}
    F -->|yes| G[206 Partial Content with Content Range]
    F -->|no| H[416 Range Not Satisfiable]
```
