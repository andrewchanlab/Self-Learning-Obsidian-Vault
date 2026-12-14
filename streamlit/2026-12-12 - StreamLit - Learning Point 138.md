---
title: "2026-12-12 - StreamLit - Learning Point 138"
tags:
  - learning
  - streamlit
created: 2026-12-12
---

# Streamlit's Default Port, Address Binding, and the Localhost Trap

## English

When you type `streamlit run app.py`, the server does not bind to every network interface by default. It listens on port 8501 and, unless told otherwise, on the loopback interface only — meaning the app is reachable from `http://localhost:8501` on the same machine but not from another laptop on the office Wi-Fi. That default is a deliberate safety choice: a Streamlit script can run arbitrary Python, read local files, and hold credentials in memory, so exposing it to a network is a decision, not an accident. If port 8501 is already taken, Streamlit does not fail silently; it walks upward to the next free port and prints the actual URL in the terminal. That printed URL is the source of truth — copying an old bookmark from a previous run and wondering why nothing changed is a classic beginner confusion caused by a stale port.

To change the binding you have two routes. On the command line you can pass flags such as `--server.port` and `--server.address`, for example `streamlit run app.py --server.port 8080 --server.address 0.0.0.0`. The literal address `0.0.0.0` means 'listen on all interfaces', which is what you need inside a Docker container where the host's port mapping forwards traffic in. Alternatively you can put the same settings in `.streamlit/config.toml` under a `[server]` section, which is convenient for a project you run the same way every day. Command-line flags win over the config file, so the file becomes the default and the flag becomes the override.

A subtlety that trips people up: binding to `0.0.0.0` does not make the app secure, it just makes it reachable. Anyone who can route packets to that port can drive your script. There is no login screen unless you build one. For a quick demo on a trusted LAN that may be acceptable; on a public network it is not. The usual fix is not to expose Streamlit directly but to put a reverse proxy in front of it that terminates TLS and enforces authentication — which is why production deployments rarely rely on the default binding at all.

Another practical detail: the browser's address bar and the server's binding are two different things. If you bind to `127.0.0.1` but share your machine's LAN IP with a colleague, they will get a connection refused, not a helpful error. Conversely, if you bind to `0.0.0.0` behind a firewall that blocks the port, the app looks broken from outside while working perfectly on your own machine. When debugging 'it works for me', check three things in order: what address the server printed, what the process is actually bound to, and whether anything between the two is dropping the packets.

Finally, remember that the port is part of your app's identity to the browser. Cookies, WebSocket upgrade requests, and any hard-coded links you wrote all assume a particular origin. Moving from 8501 to 8080 can invalidate a session or break a redirect you set up manually. That is why pinning the port explicitly in config — rather than letting Streamlit pick the next free one — is worth doing as soon as an app stops being a throwaway experiment.

## 中文

當你輸入 `streamlit run app.py` 時，伺服器預設唔會綁定所有網絡介面。佢會監聽 8501 端口，而且除非你另有指示，否則只綁定 loopback 介面——即係話，個 app 只可以喺同一部機用 `http://localhost:8501` 開到，隔籬部手提電腦連同一個辦公室 Wi-Fi 都入唔到。呢個預設係刻意嘅安全選擇：Streamlit 腳本可以執行任意 Python、讀本機檔案、喺記憶體度揸住憑證，所以將佢曝露喺網絡係一個決定，唔係意外。如果 8501 已經被佔用，Streamlit 唔會靜靜雞失敗；佢會向上搵下一個空閒端口，並喺終端印出實際 URL。嗰個印出嚟嘅 URL 先係真相——照抄上一次 run 留低嘅書籤，然後奇怪點解冇反應，係典型嘅新手混淆，成因就係端口過期。

要改綁定有兩條路。喺命令列你可以傳 flag，例如 `--server.port` 同 `--server.address`，好似 `streamlit run app.py --server.port 8080 --server.address 0.0.0.0`。字面地址 `0.0.0.0` 意思係「喺所有介面監聽」，喺 Docker 容器入面你需要呢個，因為宿主機嘅端口映射要將流量轉入去。另一個做法係將同樣設定放喺 `.streamlit/config.toml` 嘅 `[server]` 段落，對於每日都用同一方式 run 嘅專案好方便。命令列 flag 會蓋過 config 檔，所以檔案係預設、flag 係覆寫。

有個好易中招嘅細節：綁定 `0.0.0.0` 唔會令個 app 安全，只係令佢可達。任何可以將封包路由到嗰個端口嘅人，都可以操控你嘅腳本。除非你自己建，否則冇登入畫面。喺受信任嘅內網做快速示範或者可以接受；喺公開網絡就唔得。慣常做法唔係直接曝露 Streamlit，而係喺前面放反向代理，負責 TLS 同強制認證——所以生產部署好少會靠預設綁定。

另一個實務細節：瀏覽器地址欄同伺服器綁定係兩件事。如果你綁 `127.0.0.1` 但將自己部機嘅 LAN IP 畀同事，佢會收到 connection refused，而唔係有用嘅錯誤訊息。反過來，如果你綁 `0.0.0.0` 但防火牆封咗個端口，個 app 喺外面睇落好似壞咗，但喺你自己機就完全正常。當你debug「我部機得」嘅時候，依次檢查三樣嘢：伺服器印咗咩地址、個 process 實際綁咗乜、同埋兩者之間有冇嘢掉包。

最後，記住端口係你個 app 喺瀏覽器眼中嘅身分一部分。Cookie、WebSocket 升級請求、同你手寫死嘅連結，全部都假設咗某個 origin。由 8501 搬去 8080 可以令 session 失效，或者整爛你手動設定嘅轉址。所以一旦個 app 唔再係用完即棄嘅實驗，就值得喺 config 明確釘死端口，而唔係畀 Streamlit 自己揀下一個空閒嘅。

## Key Takeaway

Streamlit binds to port 8501 on localhost by default for safety; changing the binding is a deliberate act with security and identity consequences.

## Related Concepts
- Reverse proxy deployment
- Docker port mapping

## Diagram
```mermaid
flowchart TD
    A[streamlit run app py] --> B[Default port 8501]
    B --> C{Port free}
    C -->|yes| D[Bind to localhost only]
    C -->|no| E[Walk upward to next free port]
    E --> F[Print actual URL in terminal]
    D --> F
    F --> G{Need remote access}
    G -->|yes| H[Set address 0 0 0 0 via flag or config]
    G -->|no| I[Use printed URL as source of truth]
```
