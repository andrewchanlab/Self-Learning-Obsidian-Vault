---
title: "2026-11-29 - Flask - Learning Point 108"
tags:
  - learning
  - flask
created: 2026-11-29
---

# The Static Folder Is a Route: How Flask Serves Your Assets

## English

It is easy to forget that Flask serves static files at all, because you never wrote a route for them. By default, a Flask application created with Flask(__name__) registers a route at /static/<path:filename> whose endpoint is 'static' and whose view is the built-in send_static_file method. The files come from a folder named static sitting next to your application module, and url_for('static', filename='css/site.css') produces the URL for you. That is the entire mechanism: a normal Werkzeug rule with a path converter, plus a helper that resolves a filename safely inside a known directory.

Because it is a route, it inherits all the routing behaviour you already know. The static_url_path argument to the Flask constructor changes the URL prefix — Flask(__name__, static_url_path='/assets') means assets live at /assets/... while the folder on disk is still called static. The static_folder argument changes where the files live on disk, and passing static_folder=None disables the route entirely, which is exactly what you want if a reverse proxy or CDN serves your assets instead. In that setup you keep url_for('static', ...) in templates but point it at a different host, or you accept that the helper no longer knows where the files are.

The path converter is doing quiet security work. A <path:filename> segment accepts slashes, so requests like /static/css/site.css match, but Werkzeug normalises the path and rejects traversal attempts that try to climb out with ../ sequences. The underlying send_static_file uses safe_join against the configured static folder, so a request for /static/../../etc/passwd does not escape. This is not a licence to be careless — if you build your own file-serving route, you must replicate that check — but the default route is defended for you.

Development and production behave differently here, and the difference matters. flask run serves static files through the same Python process, which is fine on a laptop. In production, a reverse proxy like Nginx is usually configured to serve /static/ directly from disk, bypassing Python entirely — far faster, and it frees your workers to handle dynamic requests. If you do that, remember that Flask's own static route still exists unless you disable it; leaving both active is harmless but means two systems can answer the same URL, and cache headers may differ between them.

Caching is the other thing people forget. Flask's static route sets a conditional-GET-friendly response with a Last-Modified header based on file mtime, so browsers can revalidate with If-Modified-Since. It does not, by default, set long max-age values. For fingerprinted asset filenames — the kind a build tool generates — you want aggressive caching, and that is usually configured at the proxy layer or via a custom after_request hook on the static endpoint. Understanding that static files are just another route makes all of this a routing and headers question rather than a mystery.

## 中文

人很容易忘記 Flask 其實會提供靜態檔案，因為你從來沒有為它們寫過路由。預設情況下，用 Flask(__name__) 建立的應用程式會在 /static/<path:filename> 註冊一條路由，endpoint 是 'static'，view 是內建的 send_static_file 方法。檔案來自應用程式模組旁邊一個叫 static 的資料夾，而 url_for('static', filename='css/site.css') 會替你產生 URL。整個機制就是這樣：一條普通的 Werkzeug 規則加一個 path 轉換器，再加一個輔助方法，在一個已知目錄內安全地解析檔名。

正因為它是一條路由，它繼承了你已經熟悉的所有路由行為。Flask 建構子的 static_url_path 參數會改變 URL 前綴——Flask(__name__, static_url_path='/assets') 表示資源位於 /assets/... 之下，而磁碟上的資料夾仍然叫 static。static_folder 參數改變檔案在磁碟上的位置，而傳入 static_folder=None 會完全停用這條路由，這正是你想讓反向代理或 CDN 提供資源時所需要的。在那種設定下，你仍然在範本裡保留 url_for('static', ...)，但把它指向另一部主機，或者接受這個輔助方法已經不知道檔案在哪裡。

path 轉換器在默默地做保安工作。<path:filename> 這一段接受斜線，所以像 /static/css/site.css 的請求能夠匹配，但 Werkzeug 會正規化路徑，並拒絕試圖用 ../ 序列爬出去的穿越嘗試。底層的 send_static_file 會對已設定的 static 資料夾使用 safe_join，所以請求 /static/../../etc/passwd 無法逃逸。這不是讓你粗心大意的許可證——如果你自己建立檔案服務路由，你必須複製那個檢查——但預設路由已經替你防禦好了。

開發與生產在這裡行為不同，而這差異很重要。flask run 會透過同一個 Python 程序提供靜態檔案，在筆記型電腦上完全沒問題。在生產環境，像 Nginx 這樣的反向代理通常被設定為直接從磁碟提供 /static/，完全繞過 Python——快得多，而且讓你的 worker 專心處理動態請求。如果你這樣做，記住 Flask 自己的靜態路由仍然存在，除非你把它停用；兩者同時啟用無害，但意味著兩個系統可以回答同一個 URL，而快取標頭可能在兩者之間不同。

快取是人們忘記的另一件事。Flask 的靜態路由會設定一個對條件式 GET 友善的回應，帶有基於檔案 mtime 的 Last-Modified 標頭，所以瀏覽器可以用 If-Modified-Since 重新驗證。它預設不會設定很長的 max-age 值。對於帶指紋的資源檔名——即建置工具產生的那種——你會想要積極的快取，而那通常在代理層或透過 static endpoint 上自訂的 after_request 鉤子來設定。理解靜態檔案只是另一條路由，就能把這一切變成路由與標頭的問題，而不是一團謎。

## Key Takeaway

Static files are served by an ordinary route named 'static' that you can rename, relocate, disable, or offload to a proxy, and its path converter plus safe_join is what keeps traversal attacks out.

## Related Concepts
- safe_join and directory traversal defence
- Static and template folder discovery

## Diagram
```mermaid
flowchart TD
    A[Request to static URL] --> B[Werkzeug routing rule]
    B --> C[Path converter filename]
    C --> D[Traversal check and normalise]
    D --> E[send static file]
    E --> F[safe join inside static folder]
    F --> G[File served]
    B --> H[url_for static helper]
    H --> A
```
