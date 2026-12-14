---
title: "2026-12-12 - StreamLit - Learning Point 140"
tags:
  - learning
  - streamlit
created: 2026-12-12
---

# Session State Is Per-Connection, Not Per-App: What That Means for Shared Data

## English

The name `st.session_state` suggests a single shared dictionary, but it is not. Each browser connection gets its own session, and each session gets its own `session_state`. If two people open your app at the same time, they are not looking at the same dictionary — they are looking at two independent ones, each living in the server process but keyed to a different WebSocket connection. This is why a counter incremented in `session_state` does not tick up for everyone; it ticks up only for the person clicking. The isolation is intentional and is the whole point of the primitive: it lets you keep per-user form data, per-user selections, and per-user progress without writing any routing logic.

Because the state lives in server memory, its lifetime is tied to the connection, not to the browser tab in any permanent sense. Reload the page and you may get a new session with a fresh, empty state. Close the laptop, come back an hour later, and the server may have already reaped the old session. This is why `session_state` is a poor place to store anything you would be upset to lose — a half-completed survey, an uploaded dataset, a computation that took two minutes. It is a scratchpad for the current interaction, not a database. If the data matters beyond the next few minutes, it belongs in a file, a database, or an explicit export the user triggers.

The flip side is the shared state you actually want. Module-level variables, `st.cache_resource` objects, and connection pools live in the process, not the session, so they are visible to every user. That is exactly right for a database engine handle or a loaded machine-learning model — you do not want to reload a 2 GB model per visitor. But it is exactly wrong for anything user-specific. A common bug is putting a mutable list at module scope and appending to it inside a callback; every user's entries pile into the same list, and the app appears to leak data between visitors. The rule of thumb: if two users should not see each other's value, it goes in `session_state`; if they should share the cost of loading it, it goes in `cache_resource`.

There is a subtler consequence for testing and for reasoning about behaviour. Because each session is independent, an app can behave correctly for one user and incorrectly for two, and you will never see the second case in a single-browser test. Reproducing a 'the numbers are wrong' report often means opening two browser profiles side by side. The same isolation explains why a demo that looks perfect on your laptop can fall apart in a meeting where three people open the link at once — not because the code changed, but because the concurrency was always there and you never exercised it. Designing for the rerun model includes designing for the multi-session reality.

A useful analogy is a hotel, not a house. The building is the process; the rooms are sessions. Each guest gets a room with their own furniture (`session_state`), but the plumbing, the boiler, and the Wi-Fi router are shared (`cache_resource`, module globals). Confusing the two leads to either leaking guest belongings into the lobby or installing a boiler in every room. Once you internalise the split, most 'why does my app behave differently for my colleague' questions answer themselves, and the design of where to put a piece of data stops being guesswork.

## 中文

`st.session_state` 呢個名令人以為係一個共享字典，但其實唔係。每個瀏覽器連線有自己嘅 session，每個 session 有自己嘅 `session_state`。如果兩個人同時開你個 app，佢哋唔係睇緊同一個字典——佢哋睇緊兩個獨立嘅，各自住喺伺服器 process 但綁喺唔同嘅 WebSocket 連線。所以喺 `session_state` 加一嘅計數器唔會為所有人跳；只會為嗰個撳掣嘅人跳。呢種隔離係刻意嘅，亦正正係呢個 primitive 嘅重點：佢令你可以保留每位使用者嘅表格資料、選擇、進度，而唔使寫任何路由邏輯。

因為狀態住喺伺服器記憶體，佢嘅壽命綁喺連線，而唔係永久綁喺瀏覽器分頁。重新載入頁面，你可能會攞到一個新 session，狀態空空如也。合上電腦、一個鐘後返嚟，伺服器可能已經清走咗舊 session。所以 `session_state` 係一個差嘅地方去放任何你唔想失去嘅嘢——做咗一半嘅問卷、上載咗嘅資料集、用咗兩分鐘嘅計算。佢係目前互動嘅草稿紙，唔係資料庫。如果資料喺未來幾分鐘之後仍然重要，佢應該去檔案、資料庫、或者一個使用者主動觸發嘅匯出。

反面就係你真正想要嘅共享狀態。模組層變數、`st.cache_resource` 物件、連線池住喺 process，唔係 session，所以每位使用者都見到。對於資料庫引擎 handle 或者載入咗嘅機器學習模型，呢個完全正確——你唔想每位訪客都重新載入一個 2 GB 模型。但對於任何使用者專屬嘅嘢就完全錯。常見 bug 係喺模組層放一個可變 list，然後喺 callback 入面 append；每位使用者嘅專案都堆埋同一個 list，個 app 睇落好似喺訪客之間洩漏資料。經驗法則：如果兩個使用者唔應該見到對方嘅值，放 `session_state`；如果佢哋應該分擔載入成本，放 `cache_resource`。

對測試同推理行為有個更微妙嘅後果。因為每個 session 獨立，一個 app 可以對一個使用者行為正確、對兩個使用者行為錯誤，而你喺單一瀏覽器測試永遠見唔到第二種情況。重現「數字唔啱」嘅報告，好多時要開兩個瀏覽器 profile 並排。同樣嘅隔離解釋咗點解一個喺你部機完美嘅示範，喺會議度三個人同時開條連結就散曬——唔係因為程式碼變咗，而係併發一直都喺度，你只係從來冇試過。為 rerun 模型設計，包括為多 session 現實設計。

一個好用嘅比喻係酒店，唔係屋企。建築物係 process；房間係 session。每位客人有自己嘅房同傢俬（`session_state`），但水管、鍋爐、Wi-Fi 路由器係共享嘅（`cache_resource`、模組全域變數）。混淆兩者，就會唔係將客人嘅物品漏曬去大堂，就係每間房都裝一個鍋爐。一旦你內化咗呢個劃分，大部分「點解我個 app 對同事行為唔同」嘅問題都會自己解答，而將一份資料放邊度嘅設計亦唔再係靠估。

## Key Takeaway

session_state is per-connection scratch space, while cache_resource and module globals are per-process shared state — confusing the two is the source of most cross-user data bugs.

## Related Concepts
- WebSocket session lifecycle
- st.cache_resource vs session_state

## Diagram
```mermaid
flowchart TD
    A[Browser A opens app] --> B[Connection A]
    C[Browser B opens app] --> D[Connection B]
    B --> E[Session State A]
    D --> F[Session State B]
    E --> G[Per User Data A]
    F --> H[Per User Data B]
    G --> I[Server Process Memory]
    H --> I
```
