---
title: "2026-12-03 - StreamLit - Learning Point 112"
tags:
  - learning
  - streamlit
created: 2026-12-03
---

# Streamlit's Sidebar as a Shared Surface: Why Every User Sees Their Own Copy

## English

The sidebar in Streamlit is not a global panel. It is a per-session rendering target, meaning that when User A drags a slider in the sidebar to 42 and User B drags the same slider to 7, the two users are not fighting over a shared value. Each browser tab has its own session, its own session_state, and its own sidebar contents. This is easy to forget because the sidebar visually looks like a fixed part of the app, almost like a settings panel that belongs to the application rather than to the user. But the moment you open two browser tabs to the same Streamlit URL, you can watch the sidebar widgets diverge: moving a slider in one tab does not move it in the other.

The reason is that the sidebar is simply a container in the element tree, and the element tree is rebuilt from scratch on every script run for that session. When a widget in the sidebar is drawn, its value is stored in that session's widget state, keyed by widget identity. Two sessions have two separate widget state stores, so the same widget drawn in two sessions holds two independent values. The sidebar is not special in this respect; it just happens to be a container that the frontend renders as a left-hand column. Everything you know about session state applies: refresh the page and the session may persist via cookie, but open a new tab and you get a fresh session with default values.

This has a practical consequence for how you design apps that look like dashboards. If you want a setting to be shared across all users — say, a global feature flag, or a data refresh timestamp that everyone should see — the sidebar is the wrong place to store it. Store it in a server-side variable, a file, a database row, or a cache with a stable key, and have the sidebar merely display the current value rather than own it. Conversely, if you want per-user preferences, the sidebar is exactly right, because each session gets its own copy by default.

There is a subtlety when you use caching together with sidebar controls. If a cached function takes a sidebar widget's value as an argument, the cache key includes that value, so different users with different slider positions will get different cache entries. That is usually what you want for correctness, but it can inflate memory if the slider has many possible values and each one triggers a distinct expensive computation. A common pattern is to keep the number of distinct slider positions small, or to cache at a coarser granularity — for example, bucketing the slider value into ranges before passing it to the cached function.

Finally, remember that the sidebar's visual prominence invites users to treat it as the app's control panel, and that expectation is worth honouring. Put navigation, filters, and global parameters there, and keep the main area for results. But do not let the visual metaphor fool you into thinking the sidebar is shared state. It is a per-session view of per-session values, and any cross-user coordination has to happen somewhere else entirely.

## 中文

Streamlit 嘅 sidebar 唔係一個全域性面板。佢係一個按 session 劃分嘅渲染目標，意思係當使用者 A 將 sidebar 入面嘅 slider 拉到 42，而使用者 B 將同一個 slider 拉到 7，兩個使用者並唔係喺度爭奪一個共享值。每個瀏覽器分頁都有自己嘅 session、自己嘅 session_state、自己嘅 sidebar 內容。呢點好容易忘記，因為 sidebar 喺視覺上好似係應用嘅固定部分，幾乎似係屬於應用而唔係屬於使用者嘅設定面板。但當你開兩個瀏覽器分頁去同一個 Streamlit URL，你就會見到 sidebar 元件分道揚鑣：喺一個分頁拉動 slider 唔會令另一個分頁跟住動。

原因係 sidebar 只係 element tree 入面嘅一個容器，而 element tree 喺每個 session 每次 script 執行時都會由頭重建。當 sidebar 入面嘅元件被繪製，佢嘅值會存喺嗰個 session 嘅 widget state，用 widget identity 做 key。兩個 session 有兩個獨立嘅 widget state 儲存，所以同一個元件喺兩個 session 繪製就會持有兩個獨立嘅值。Sidebar 喺呢方面冇乜特別；佢只係一個前端會渲染成左手邊欄嘅容器。你對 session state 嘅所有認識都適用：refresh 頁面，session 可能經 cookie 保留，但開一個新分頁，你就會得到一個帶預設值嘅全新 session。

呢點對設計睇落似 dashboard 嘅應用有實際後果。如果你想一個設定喺所有使用者之間共享——例如一個全域性 feature flag，或者一個所有人都應該見到嘅資料重新整理時間戳——sidebar 就係錯嘅地方。將佢存喺伺服器端變數、檔案、資料庫行，或者一個有穩定 key 嘅 cache，而 sidebar 只係顯示當前值而唔係擁有佢。反過來講，如果你想要每個使用者嘅偏好，sidebar 就啱曬，因為每個 session 預設都會有自己嘅副本。

當你將 caching 同 sidebar 控制一齊用嗰陣有個微妙之處。如果一個 cached 函式將 sidebar 元件嘅值作為引數，cache key 就會包含嗰個值，所以 slider 位置唔同嘅使用者會得到唔同嘅 cache entry。呢個通常就係你為咗正確性想要嘅效果，但如果 slider 有好多可能值，而每個值都觸發一個唔同嘅昂貴計算，咁樣會令記憶體膨脹。一個常見做法係將 slider 嘅唔同位置數目保持細，或者喺更粗嘅粒度做 cache——例如將 slider 值分桶成範圍先至傳畀 cached 函式。

最後，記住 sidebar 嘅視覺顯眼程度會令使用者當佢係應用嘅控制面板，而呢個期望值得尊重。將導航、篩選器同全域性引數放喺嗰度，主區域留畀結果。但唔好畀呢個視覺比喻騙到你以為 sidebar 係共享狀態。佢係每個 session 值嘅每個 session 檢視，任何跨使用者協調都要喺完全另一個地方發生。

## Key Takeaway

The sidebar is a per-session container, not a shared control panel — cross-user settings must live in server-side storage, not in sidebar widget values.

## Related Concepts
- Layout Options: st.sidebar, st.columns, and st.expander Control Visual Structure
- Session State Persists Data Across Widget Interactions

## Diagram
```mermaid
flowchart TD
    A[Browser Tab A] --> B[Session A]
    C[Browser Tab B] --> D[Session B]
    B --> E[Sidebar Container A]
    D --> F[Sidebar Container B]
    E --> G[Widget State A value 42]
    F --> H[Widget State B value 7]
```
