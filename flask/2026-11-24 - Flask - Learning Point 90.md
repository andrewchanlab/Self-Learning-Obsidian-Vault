---
title: "2026-11-24 - Flask - Learning Point 90"
tags:
  - learning
  - flask
created: 2026-11-24
---

# safe_join, send_from_directory, and the Directory Traversal Line of Defence

## English

Any time a Flask app serves a file whose name comes from the URL, you are one string concatenation away from a directory traversal vulnerability. Consider a naive handler: path = os.path.join('uploads', filename); return send_file(path). If filename is '../../etc/passwd' or the URL-encoded equivalent, os.path.join happily walks up the tree and hands back a file outside uploads. Flask ships a helper specifically for this: werkzeug.security.safe_join(base, *paths) joins path segments under a base directory and returns None if the result would escape it. It normalises the path, rejects segments that resolve outside the base, and handles both POSIX and Windows separators. send_from_directory(directory, path) is built on top of it and is the recommended way to serve files from a known directory.

The reason this matters so much is that the attack surface is broader than it looks. Traversal payloads come URL-encoded (%2e%2e%2f), double-encoded, with backslashes on Windows, with Unicode lookalikes, and mixed with null bytes in some legacy stacks. Writing your own check — 'if .. in filename: reject' — is the classic mistake because it misses encodings and platform differences. safe_join does the comparison after normalisation, on the resolved path, so it catches the variants your string check would miss. It is not a magic bullet for every filesystem quirk, but it is a much better baseline than hand-rolled logic.

Even with safe_join, there are traps worth knowing. Symlinks inside the base directory can point outside it; safe_join checks the path string, not the resolved inode, so a symlink planted by an upload or an admin mistake can still escape. The defence there is to control what lands in the directory (never let user uploads create symlinks) and to serve from a directory that only contains files you trust. Another trap: case-insensitive filesystems, where 'File.txt' and 'file.txt' are the same file, can create surprising collisions if you generate names from user input. And absolute paths passed as the second argument are rejected by safe_join, which is correct but sometimes surprises people migrating from send_file.

There is also a performance and correctness reason to prefer send_from_directory over reading the file yourself. It uses send_file under the hood, which sets Content-Length, Last-Modified, ETag, and honours conditional requests (If-None-Match, If-Modified-Since) so browsers and CDNs can cache properly. It also supports the X-Sendfile offload pattern on servers that understand it, letting nginx stream the file instead of your Python worker. Hand-rolling open() and Response() throws all of that away and usually gets the MIME type wrong too.

The habit to build: whenever a filename appears in a route, ask 'where does this string come from, and what stops it from meaning something other than a filename?' If the answer is 'safe_join and a directory I control', you are in good shape. If the answer is 'I checked for ..', go fix it.

## 中文

任何時候，一個 Flask 應用要提供檔案，而檔名來自 URL，你就只差一次字串拼接就會有目錄遍歷（directory traversal）漏洞。想想這個天真的 handler：path = os.path.join('uploads', filename); return send_file(path)。如果 filename 是 '../../etc/passwd' 或它的 URL 編碼版本，os.path.join 會開心地往上走目錄樹，把 uploads 以外的檔案交出去。Flask 有一個專門的輔助函式：werkzeug.security.safe_join(base, *paths)，它把路徑片段接在某個基底目錄之下，如果結果會逃出該目錄就回傳 None。它會正規化路徑、拒絕解析後落在基底之外的路徑片段，並同時處理 POSIX 與 Windows 的分隔符。send_from_directory(directory, path) 就建在它之上，是從已知目錄提供檔案的建議做法。

這件事之所以重要，是因為攻擊面比表面看來更寬。遍歷 payload 會以 URL 編碼（%2e%2e%2f）、雙重編碼、Windows 上的反斜線、Unicode 相似字元，以及在某些舊堆疊中混入 null byte 的形式出現。自己寫檢查——「如果 filename 有 .. 就拒絕」——是經典錯誤，因為它漏掉編碼與平臺差異。safe_join 是在正規化之後、在解析後的路徑上做比較，所以能抓到你的字串檢查會漏掉的變體。它不是解決所有檔案系統怪癖的萬靈丹，但比手寫邏輯好得多。

即使有 safe_join，也有值得知道的陷阱。基底目錄內的符號連結（symlink）可以指向外面；safe_join 檢查的是路徑字串，不是解析後的 inode，所以一個由上傳或管理員失誤種下的 symlink 仍然可以逃出去。那裡的防線是控制甚麼東西會落到該目錄（永遠不要讓使用者上傳建立 symlink），並且從一個只包含你信任的檔案的目錄提供服務。另一個陷阱：大小寫不敏感的檔案系統，'File.txt' 和 'file.txt' 是同一個檔案，如果你用使用者輸入產生檔名，會造成意外碰撞。而作為第二個引數傳入絕對路徑會被 safe_join 拒絕，這是正確的，但有時會讓從 send_file 遷移過來的人意外。

還有一個效能與正確性的理由，讓你偏好 send_from_directory 而非自己讀檔。它底層用 send_file，會設定 Content-Length、Last-Modified、ETag，並尊重條件式請求（If-None-Match、If-Modified-Since），讓瀏覽器和 CDN 可以正確快取。它也支援在懂它的伺服器上用 X-Sendfile 解除安裝模式，讓 nginx 串流檔案而不是你的 Python worker。手寫 open() 和 Response() 會把這些全部丟掉，而且通常連 MIME type 都弄錯。

要養成的習慣：每當路由中出現檔名，就問「這個字串從哪裡來，甚麼阻止它代表檔名以外的意思？」如果答案是「safe_join 和一個我控制的目錄」，你就沒問題。如果答案是「我檢查過 ..」，就去修吧。

## Key Takeaway

Serve user-influenced filenames through send_from_directory, which is built on safe_join, rather than concatenating paths yourself.

## Related Concepts
- Path traversal attacks
- Conditional GET and caching

## Diagram
```mermaid
flowchart TD
    A[Request filename from URL] --> B[Decode and normalize]
    B --> C[safe_join base plus filename]
    C --> D{Resolved inside base}
    D -->|yes| E[send_from_directory serves file]
    D -->|no| F[Return None reject request]
    E --> G[Watch symlink escape risk]
    G --> H[Control uploads and permissions]
```
