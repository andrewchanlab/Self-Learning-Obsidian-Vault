---
title: "2026-12-08 - Flask - Learning Point 133"
tags:
  - learning
  - flask
created: 2026-12-08
---

# Reading Flask Extensions Before Trusting Them: A Five-Minute Audit Checklist

## English

Flask's ecosystem is large and uneven. Some extensions are maintained by the core team, some by single authors, and some are abandoned but still installed because they were the obvious choice three years ago. Before you add one to a project, a five-minute read of its source will tell you more than its README. The goal is not to distrust every package, but to know what it actually does. Extensions are small, by design — Flask's `init_app` contract encourages a compact surface — so auditing one is usually feasible in a sitting.

Start with `init_app`. Every well-behaved Flask extension exposes a function that takes the app and wires itself in. Read it and ask: what does it register? Does it add a `before_request` hook? A `teardown_appcontext` handler? A CLI group? A blueprint? Each of these has consequences. A `before_request` hook that opens a database connection will run on every request, including `/static/...` and `/favicon.ico`, unless it explicitly skips them. A `teardown_appcontext` handler that commits a session will commit at the end of every app context, including ones you push manually in tests or CLI commands. Knowing what gets registered tells you what will surprise you later.

Next, look at how the extension stores per-app state. The correct pattern is to attach state to the app object or to `app.extensions`, keyed by the extension's name, so that multiple apps can coexist in the same process (important for tests and for apps created by factories). If the extension stores state in a module-level global, then two apps in the same process share it, and your tests will mysteriously interfere with each other. This is not always a bug in the extension — some extensions genuinely need process-wide state — but it must be a deliberate choice, not an accident. A module-level `_connection` is a red flag; `app.extensions['myext']` is the green flag.

Then examine how it uses `current_app` and `request`. Extensions that call `current_app` outside of a request or app context will raise `RuntimeError: Working outside of application context`. Good extensions guard against this or document it. Extensions that call `request` inside `init_app` are almost certainly broken, because `init_app` runs at startup, not per-request. A quick grep for `current_app` and `request` in the source, and checking whether each use is inside a view or a hook, will reveal a lot about the extension's maturity. The same grep for `g` will tell you whether it stores request-scoped state correctly (on `g`) or incorrectly (on the app).

Finally, check the extension's dependencies. Flask extensions are supposed to be thin; if one pulls in a large framework, a second web server, or a specific ORM, that is a signal about how opinionated it is and how hard it will be to remove later. Read `setup.py` or `pyproject.toml` and look at the dependency list. A single-purpose extension that depends only on Flask and the standard library is easy to swap out. One that drags in three other frameworks is a commitment. The point of the audit is not to reject extensions, but to know what you are signing up for before the codebase depends on it. Five minutes now saves a migration later.

## 中文

Flask 生態系很大，品質也參差不齊。有些擴充套件由核心團隊維護，有些由單一作者維護，有些則已被放生，卻因為三年前是顯而易見的選擇而仍被安裝著。在把它加進專案之前，花五分鐘讀它的原始碼，比讀 README 能告訴你更多。目的不是懷疑每個套件，而是知道它到底做了什麼。擴充套件在設計上本來就小——Flask 的 `init_app` 契約鼓勵精簡的表面——所以稽核一個通常一次坐下來就能完成。

從 `init_app` 開始。每個行為良好的 Flask 擴充套件都會暴露一個接收 app 的函式，把自己接進去。讀它，然後問：它註冊了什麼？加了 `before_request` hook 嗎？`teardown_appcontext` 處理器？CLI 群組？Blueprint？每一個都有後果。一個會開資料庫連線的 `before_request` hook，會在每個請求上執行，包括 `/static/...` 與 `/favicon.ico`，除非它明確跳過。一個會提交 session 的 `teardown_appcontext` 處理器，會在每個 app context 結束時提交，包括你在測試或 CLI 指令裡手動 push 的那些。知道它註冊了什麼，就知道它之後會在哪裡讓你驚訝。

接著看它如何儲存 per-app 狀態。正確的模式是把狀態掛在 app 物件或 `app.extensions` 上，以擴充套件名稱作鍵，這樣同一個行程裡可以共存多個 app（對測試與由 factory 建立的 app 很重要）。如果擴充套件把狀態存在模組層級的全域變數，那麼同一個行程裡的兩個 app 就會共用它，你的測試就會莫名其妙地互相干擾。這不一定是擴充套件的 bug——有些擴充套件確實需要行程層級的狀態——但它必須是刻意的選擇，不是意外。模組層級的 `_connection` 是紅旗；`app.extensions['myext']` 是綠旗。

然後檢查它如何使用 `current_app` 與 `request`。在請求或 app context 之外呼叫 `current_app` 的擴充套件會丟擲 `RuntimeError: Working outside of application context`。好的擴充套件會防範這點或寫進檔案。在 `init_app` 裡呼叫 `request` 的擴充套件幾乎肯定壞了，因為 `init_app` 在啟動時執行，不是每個請求。在原始碼裡快速 grep `current_app` 與 `request`，確認每一處使用是在 view 還是 hook 裡，就能看出這個擴充套件成熟到什麼程度。同樣 grep `g`，就能知道它是否正確地把請求範圍的狀態存在 `g` 上（正確）還是存在 app 上（錯誤）。

最後，檢查擴充套件的依賴。Flask 擴充套件理應很薄；如果某個套件拉進一個大型框架、第二個 web 伺服器、或特定 ORM，那就是一個訊號，說明它有多主觀、之後要移除有多難。讀 `setup.py` 或 `pyproject.toml`，看依賴清單。只依賴 Flask 與標準函式庫的單一用途擴充套件很好換掉。拉進三個其他框架的，則是一項承諾。稽核的重點不是拒絕擴充套件，而是在程式碼庫依賴它之前，先知道自己在簽什麼約。現在花五分鐘，之後省一次遷移。

## Key Takeaway

Read an extension's init_app, its state storage, and its dependency list before adopting it, because those three things determine how it will behave in tests, in production, and when you try to remove it.

## Related Concepts
- Flask extension contract
- application factory pattern

## Diagram
```mermaid
flowchart TD
    A[Read init app] --> B[Check registered hooks]
    B --> C[Assess request impact]
    A --> D[Check per app state]
    D --> E[App extensions keyed]
    D --> F[Module global state]
    F --> G[Shared across apps]
    E --> H[Safe for factories]
    G --> H
```
