---
title: "2026-11-20 - StreamLit - Learning Point 74"
tags:
  - learning
  - streamlit
created: 2026-11-20
---

# What Streamlit Cannot Express: The Honest Limits of a Script-Shaped Framework

## English

Streamlit is excellent at one shape of application: a single user, sitting in front of a form or a dashboard, driving a Python computation and reading the result. It is much weaker at other shapes, and knowing which ones saves weeks of fighting the framework. The most common mismatch is multi-step, stateful navigation — a checkout flow, a wizard, an onboarding sequence where step 3 depends on choices made in step 1 and the back button must behave. Streamlit's rerun model has no notion of history; there is no URL per step unless you build one with query params, and the browser's back button does not undo your script's state. You can emulate a wizard with session_state and st.rerun, but you are building a router by hand inside a framework that does not want one.

The second mismatch is fine-grained, low-latency interaction. A drawing canvas, a drag-and-drop board, a live collaborative editor, a game loop at 60 fps — all of these need the browser to respond without a server round trip. Streamlit's contract is the opposite: every interaction is an event sent to Python, a full script rerun, and a delta sent back. Fragments shrink the cost but do not remove the round trip. If the interaction needs to feel instant at the frame level, Streamlit is the wrong layer; a JavaScript frontend calling a small API is the honest answer, and Streamlit can still host the admin panel next door.

Third is anything that needs real authentication and authorisation as a first-class concern. Streamlit now does ship built-in authentication: `st.login()` starts an OIDC flow, `st.logout()` ends the session, and `st.user` exposes the signed-in identity, including `st.user["is_logged_in"]`. What it still does not have is a role or permission model — there is no built-in notion of who may see which page — so authorisation remains your application's job. You can also bolt on an OAuth flow with an external library and stash the user in session_state, but then every page and every cached function must check permissions itself. And watch the cache scope: by default `st.cache_data` uses `scope="global"`, which is process-wide and shared by all users, so a careless cache key can leak one user's data to another; passing `scope="session"` keeps entries per session and avoids that. Frameworks with a request object and middleware make authorisation structural; Streamlit still makes it your responsibility. That is not a reason to avoid it for an internal tool behind a VPN, but it is a reason to think hard before exposing it to the public internet with sensitive data.

Fourth is heavy concurrency and background work. Streamlit runs one script per session per event; there is no job queue, no worker pool, no way to say "start this long task and notify me when it finishes" without building it yourself with threads, a database, and polling. Long-running tasks block the session's script run, and the user stares at a spinner. The framework is not designed for fan-out; it is designed for one person asking one question at a time. If your app needs to process a thousand uploaded files overnight, that is a batch job with a Streamlit viewer on top, not a Streamlit app that does the processing.

None of this makes Streamlit bad. It makes it a tool with a shape, and the skill is recognising the shape early. The healthy pattern is to use Streamlit for the parts it is good at — exploration, internal tools, model demos, quick dashboards, glue between data sources — and to put a real web framework, a job queue, or a JavaScript frontend where the requirements genuinely demand them. The migration signal is usually a sentence like "and then the user clicks back" or "it needs to update without me clicking" — when you hear that, stop and ask whether you are fighting the framework's grain.

## 中文

Streamlit 喺一種應用形狀上非常出色：單一使用者，坐喺表單或者儀錶板前面，驅動一段 Python 計算然後讀結果。喺其他形狀上就弱得多，知道邊啲形狀可以幫你慳返幾個星期同框架搏鬥嘅時間。最常見嘅錯配係多步驟、有狀態嘅導航——結帳流程、嚮導、入門步驟，第三步取決於第一步嘅選擇，而返回掣必須正常運作。Streamlit 嘅重跑模型冇歷史概念；除非你用 query params 自己砌，否則每一步都冇獨立 URL，而瀏覽器返回掣唔會還原你指令碼嘅狀態。你可以用 session_state 加 st.rerun 模擬嚮導，但你其實係喺一個唔想要路由器嘅框架入面手工砌一個路由器。

第二種錯配係細粒度、低延遲嘅互動。繪圖畫布、拖放板、即時協作編輯器、60 fps 遊戲迴圈——全部都需要瀏覽器唔經伺服器來回就即刻回應。Streamlit 嘅合約剛剛相反：每次互動都係送事件去 Python、完整重跑指令碼、再送差異返嚟。Fragment 可以縮細成本但唔會消除來回。如果互動要喺逐格層面都覺得即時，Streamlit 就係錯嘅層；誠實嘅答案係一個 JavaScript 前端呼叫細細嘅 API，而 Streamlit 仍然可以喺隔籬託管管理面板。

第三種係任何需要真正身分驗證同授權作為一等公民嘅嘢。Streamlit 而家已經有內建驗證：`st.login()` 會啟動 OIDC 流程，`st.logout()` 結束登入，而 `st.user` 會提供已登入者嘅身分資訊，包括 `st.user["is_logged_in"]`。但佢仍然冇角色或權限模型——冇內建「邊個可以睇邊一頁」嘅概念——所以授權仍然係你應用程式嘅責任。你亦可以用外部程式庫加 OAuth 流程，並將使用者塞入 session_state，但之後每一頁同每個快取函式都要自己檢查許可權。仲要留意快取範圍：`st.cache_data` 預設用 `scope="global"`，即係整個程序共用，所有使用者共享，所以一個大意嘅快取鍵可以將一個使用者嘅資料洩漏畀另一個；傳入 `scope="session"` 就會按 session 分開存放，避免呢種情況。有請求物件同中介軟體嘅框架會令授權變成結構性；Streamlit 就令佢變成你嘅責任。呢個唔係叫你喺 VPN 後面嘅內部工具避開佢，而係叫你喺用敏感資料公開上網之前想清楚。

第四種係重度併發同背景工作。Streamlit 每個 session 每個事件跑一個指令碼；冇工作佇列、冇工作執行緒池、冇辦法講「開始呢個長任務，完成時通知我」而唔自己用執行緒、資料庫同輪詢砌出嚟。長時間任務會阻塞 session 嘅指令碼執行，使用者就望住個轉圈。框架唔係為扇出而設；佢係為一個人一次問一個問題而設。如果你嘅應用要通宵處理一千個上傳檔案，咁佢係一個批次工作加一個 Streamlit 檢視器，而唔係一個做處理嘅 Streamlit 應用。

以上種種都唔代表 Streamlit 差。佢只係一件有形狀嘅工具，而技巧係及早認出個形狀。健康嘅模式係用 Streamlit 做佢擅長嘅部分——探索、內部工具、模型示範、快速儀錶板、資料來源之間嘅膠水——而喺需求真正要求嘅地方放一個真正嘅 Web 框架、工作佇列或者 JavaScript 前端。遷移訊號通常係一句說話，例如「然後使用者撳返回」或者「佢要喺我唔撳掣嘅情況下更新」——當你聽到呢句，就停一停，問自己係咪逆住框架嘅紋理而行。

## Key Takeaway

Streamlit fits single-user, form-driven, rerun-tolerant apps; multi-step navigation, frame-level interactivity, first-class auth, and background job queues are the signals to reach for a different layer.

## Related Concepts
- Multi-step wizard navigation
- Background job queues

## Diagram
```mermaid
flowchart TD
    A[User Interaction] --> B[Event Sent to Python]
    B --> C[Full Script Rerun]
    C --> D[Delta Sent Back]
    D --> A
    C --> E[No History State]
    E --> F[Manual Router Needed]
    C --> G[Server Round Trip]
    G --> H[Not Instant Frame Level]
```
