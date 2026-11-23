---
title: "2026-11-22 - Flask - Learning Point 84"
tags:
  - learning
  - flask
created: 2026-11-22
---

# Logging Without Tears: app.logger, Handlers, and What Actually Reaches Production

## English

Flask gives every app a logger accessible as app.logger, and in debug mode it prints to stderr with a level of DEBUG. In production, though, the default configuration is nearly useless: the level is WARNING, there are no rotating handlers, and if you run under Gunicorn with multiple workers, each worker writes to the same stderr stream and lines interleave. The first practical step is to configure logging explicitly in your application factory: set app.logger.setLevel(logging.INFO), attach a StreamHandler or RotatingFileHandler, and set a formatter that includes a timestamp, level, logger name, and message. Doing this in code rather than relying on Flask's defaults makes the behaviour identical whether you run flask run, gunicorn, or a test.

A frequent surprise is that Flask's app.logger and Python's root logger are not the same object, and messages logged to app.logger do not automatically propagate to the root logger's handlers unless propagation is on and the root logger has a level that lets them through. If you configure logging with logging.basicConfig() and then wonder why your app.logger.info calls vanish, this is why. The cleanest pattern is to attach your handlers directly to app.logger (or to a named logger like 'myapp') and to set propagate=False if you do not want double output.

The real value of logging is context. A line like 'user logged in' is useless when you have ten thousand users; a line like 'user_id=42 action=login ip=203.0.113.7' is a fact you can query. Flask's request object is available inside a request context, so you can write a before_request hook that stashes request.method, request.path, and a request ID (generated per request and stored on g) and then a formatter that pulls those from the current context. That request ID is the thread that lets you correlate multiple log lines from one request, which is the single most useful debugging affordance you can add to a Flask app. Tools like structlog or python-json-logger build on this idea by emitting one JSON object per line, which log aggregators can index.

What you log matters as much as how. Never log passwords, session cookies, Authorization headers, or full request bodies that might contain them. A common leak is logging request.headers wholesale during debugging and forgetting to remove it — those headers include the Cookie header, which contains the session cookie. Log identifiers, not secrets. Log at the right level: DEBUG for developer-only detail, INFO for business events ('order 1234 created'), WARNING for recoverable oddities ('retrying database connection'), ERROR for failures that need attention, CRITICAL for 'the app cannot serve traffic'.

Finally, remember that exceptions are logged by Flask itself when they escape a view: in production the traceback goes to app.logger.error, which is why you must configure a handler or you will lose it. In debug mode you get the interactive debugger instead, which is wonderful on a laptop and catastrophic in production — never enable debug mode on a public server. When you cannot reproduce a bug locally, the log line is often the only witness you have, so treat logging configuration as part of the app, not an afterthought.

## 中文

Flask 會給每個應用一個記錄器，可透過 app.logger 取得，在除錯模式下它會以 DEBUG 等級印到 stderr。不過在正式環境中，預設設定幾乎沒用：等級是 WARNING、沒有輪替處理器，而且如果你在 Gunicorn 下跑多個 worker，每個 worker 都寫到同一個 stderr 串流，行與行會交錯。第一個實務步驟是在應用工廠裡明確設定日誌：設定 app.logger.setLevel(logging.INFO)、掛上 StreamHandler 或 RotatingFileHandler，並設定包含時間戳、等級、記錄器名稱與訊息的格式器。在程式碼裡做這件事而不是依賴 Flask 預設值，能讓行為在你用 flask run、gunicorn 或測試執行時都一致。

常見的驚訝是：Flask 的 app.logger 與 Python 的根記錄器不是同一個物件，記錄到 app.logger 的訊息不會自動傳播到根記錄器的處理器，除非開啟傳播且根記錄器的等級允許它們通過。如果你用 logging.basicConfig() 設定日誌，然後納悶為什麼 app.logger.info 的呼叫消失了，原因就在這裡。最乾淨的模式是把處理器直接掛到 app.logger（或名為 'myapp' 的具名記錄器），並在不想重複輸出時設定 propagate=False。

日誌真正的價值在於脈絡。一行「使用者已登入」在一萬個使用者時毫無用處；一行「user_id=42 action=login ip=203.0.113.7」則是你可查詢的事實。Flask 的 request 物件在請求脈絡內可用，所以你可以寫一個 before_request 掛鉤，把 request.method、request.path 與一個請求 ID（每個請求產生、存在 g 上）暫存起來，再用一個格式器從當前脈絡取出它們。那個請求 ID 就是讓你能把同一個請求的多行日誌串起來的線，也是你能替 Flask 應用加上的最有用的除錯助力。structlog 或 python-json-logger 之類的工具在此基礎上，每行輸出一個 JSON 物件，讓日誌聚合器能建立索引。

記錄什麼與怎麼記錄一樣重要。永遠不要記錄密碼、session cookie、Authorization 標頭，或可能包含它們的完整請求主體。常見的洩漏是在除錯時把 request.headers 整個記錄下來，然後忘記移除——那些標頭包含 Cookie 標頭，而裡面就是 session cookie。記錄識別碼，不要記錄祕密。在正確的等級記錄：DEBUG 給只有開發者需要的細節，INFO 給業務事件（「訂單 1234 已建立」），WARNING 給可復原的異常（「重試資料庫連線」），ERROR 給需要注意的失敗，CRITICAL 給「應用無法服務流量」。

最後，記得例外逃出檢視函式時是由 Flask 自己記錄的：在正式環境，traceback 會送到 app.logger.error，這就是為什麼你必須設定處理器，否則就會遺失它。在除錯模式下你拿到的是互動式除錯器，這在筆電上很棒、在正式環境卻是災難——永遠不要在公開伺服器上開啟除錯模式。當你無法在本機重現錯誤時，那行日誌往往是你唯一的證人，所以要把日誌設定當成應用的一部分，而不是事後補丁。

## Key Takeaway

Configure app.logger explicitly with handlers and a request-ID-aware formatter, log identifiers not secrets, and never confuse Flask's logger with the root logger.

## Related Concepts
- Python logging module configuration
- Request correlation IDs

## Diagram
```mermaid
flowchart TD
    A[App Factory] --> B[Set app logger level INFO]
    B --> C[Attach handler]
    C --> D[Set formatter timestamp level name message]
    D --> E[app logger handles records]
    E --> F[propagate False avoids double output]
    A --> G[before request hook stores method path request id on g]
    G --> H[Formatter pulls context into log lines]
```
