---
title: "2026-12-04 - Flask - Learning Point 120"
tags:
  - learning
  - flask
created: 2026-12-04
---

# Serving Flask From a Unix Socket and Behind a Process Supervisor

## English

Almost every tutorial shows Flask bound to a TCP port like 127.0.0.1:8000, but a production Flask app is usually not reachable over TCP from the outside world at all. Instead, a WSGI server such as Gunicorn or uWSGI binds to a Unix domain socket — a filesystem path like `/run/myapp/gunicorn.sock` — and the reverse proxy (Nginx, Caddy, or a cloud load balancer) connects to that socket. The kernel hands the connection directly between processes with no TCP stack involved, which removes a layer of checksumming and port allocation and, more importantly, removes a network port that could be reached by anything else on the machine. This is a security property, not just a performance one: a Unix socket can be protected by ordinary filesystem permissions, so only the proxy user can connect.

The mechanics matter because they leak into your Flask code. When Flask builds URLs, it looks at the request's scheme, host, and the `SCRIPT_NAME`/`Host` headers to decide whether to emit `http` or `https` and which hostname to use. Behind a Unix socket, the proxy is the only thing that knows the public scheme and hostname, so it must forward them via headers like `X-Forwarded-Proto` and `X-Forwarded-Host`, and Flask must be told to trust those headers — typically by wrapping the app in Werkzeug's `ProxyFix` middleware. Without that, `url_for(..., _external=True)` will happily generate `http://localhost/...` links inside emails or redirects, and the bug only shows up in production because that is the only place the socket exists.

A process supervisor — systemd on Linux, launchd on macOS, or a container orchestrator's own supervisor — is what actually keeps the WSGI server alive. The supervisor owns the socket path, sets environment variables (which is how secrets should reach `app.config`), and restarts the process if it dies. With systemd, a common pattern is socket activation: systemd creates the listening socket and passes the file descriptor to Gunicorn, so restarts never drop a connection because the socket outlives the worker processes. Even without socket activation, the supervisor is the thing that decides the working directory, user, and umask, all of which affect whether the socket file is readable by the proxy.

There are real trade-offs. Unix sockets are local-only, so they do not work if your proxy and app are on different machines — there you need TCP, ideally bound to a private interface and firewalled. Some container runtimes make sharing a socket file across containers awkward, pushing teams back to TCP on a shared network namespace. And debugging is different: `curl` needs `--unix-socket /path/to.sock http://localhost/` to talk to the app directly, and tools that assume TCP will simply fail to connect. Knowing how to test the socket directly is the fastest way to separate "the app is broken" from "the proxy is misconfigured".

The mental model to keep is a chain of custody: the public network terminates at the proxy, the proxy terminates at a socket file, the supervisor owns that file, and the WSGI server accepts connections from it and hands each one to your Flask app as a WSGI environ. Each link in that chain can be inspected independently, and most production incidents are found by walking the chain from the outside in rather than by staring at Flask code.

## 中文

幾乎每個教學都把 Flask 綁在像 127.0.0.1:8000 的 TCP 埠上，但生產環境的 Flask app 通常根本不是從外界用 TCP 觸及的。取而代之的是，Gunicorn 或 uWSGI 這類 WSGI 伺服器會綁定到 Unix domain socket——一個像 `/run/myapp/gunicorn.sock` 的檔案系統路徑——然後反向代理（Nginx、Caddy 或雲端負載平衡器）連到那個 socket。核心直接在行程之間傳遞連線，完全不經過 TCP 堆疊，這省掉了一層 checksum 與埠口分配，更重要的是，它移除了一個機器上任何東西都能觸及的網路埠。這是安全性質，不只是效能性質：Unix socket 可以用普通的檔案系統權限保護，所以只有代理的使用者能連上。

這些機制之所以重要，是因為它會滲透進你的 Flask 程式碼。當 Flask 建構 URL 時，它會看請求的 scheme、host，以及 `SCRIPT_NAME`/`Host` 標頭，來決定要輸出 `http` 還是 `https`、要用哪個主機名。在 Unix socket 後面，只有代理知道對外的 scheme 和主機名，所以它必須透過 `X-Forwarded-Proto`、`X-Forwarded-Host` 這類標頭把它們轉發過來，而 Flask 必須被告知要信任那些標頭——通常是用 Werkzeug 的 `ProxyFix` 中介軟體包住 app。少了這個，`url_for(..., _external=True)` 就會在 email 或重定向裡開心地產生 `http://localhost/...` 的連結，而這個 bug 只會在生產環境出現，因為那是唯一存在 socket 的地方。

行程監督器——Linux 上的 systemd、macOS 上的 launchd，或容器編排器自己的監督機制——才是真正讓 WSGI 伺服器活著的東西。監督器擁有 socket 路徑、設定環境變數（這是密鑰應該傳進 `app.config` 的方式），並在行程死掉時重啟它。用 systemd 時，一個常見模式是 socket activation：systemd 建立監聽 socket，把檔案描述符傳給 Gunicorn，所以重啟永遠不會掉連線，因為 socket 比 worker 行程活得久。即使不用 socket activation，監督器也是決定工作目錄、使用者、umask 的東西，這些全都影響 socket 檔能不能被代理讀取。

當中有真實的取捨。Unix socket 只在本機有效，所以如果你的代理和 app 在不同機器上就不管用——那裡你需要 TCP，最好綁在私有介面並加上防火牆。有些容器執行環境讓跨容器的 socket 檔共享很麻煩，逼團隊退回到共享網路命名空間上的 TCP。而且除錯方式不同：`curl` 需要 `--unix-socket /path/to.sock http://localhost/` 才能直接跟 app 對話，假設用 TCP 的工具會直接連不上。知道怎麼直接測試那個 socket，是區分「app 壞了」和「代理設定錯了」最快的方法。

要記住的心智模型是一條保管鏈：公開網路終止於代理，代理終止於一個 socket 檔，監督器擁有那個檔案，而 WSGI 伺服器從它接受連線，並把每個連線當成一個 WSGI environ 交給你的 Flask app。這條鏈的每一環都可以獨立檢查，而大多數生產事故都是從外往內走這條鏈時找到的，而不是盯著 Flask 程式碼看。

## Key Takeaway

In production, Flask is usually reached through a Unix socket owned by a process supervisor and fronted by a reverse proxy, so forwarded headers and ProxyFix are what make external URLs and schemes come out correct.

## Related Concepts
- ProxyFix middleware
- WSGI server

## Diagram
```mermaid
flowchart TD
    A[Client Browser] --> B[Reverse Proxy]
    B --> C[Unix Domain Socket]
    C --> D[Gunicorn WSGI Server]
    D --> E[Flask App with ProxyFix]
    F[Process Supervisor] --> D
    F --> C
    F --> G[Environment Variables]
    G --> E
```
