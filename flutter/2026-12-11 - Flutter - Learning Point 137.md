---
title: "2026-12-11 - Flutter - Learning Point 137"
tags:
  - learning
  - flutter
created: 2026-12-11
---

# State Restoration: Surviving the OS Killing Your App in the Background

## English

On mobile, your app can be destroyed at almost any moment while in the background. The OS reclaims memory under pressure, and when the user returns, the process is recreated from scratch — a cold start, not a resume. Most developers discover this the hard way: a user fills in a form, switches to a messaging app, comes back, and everything is gone. Flutter has a mechanism for this, and it is called state restoration. It is not the same as persistence: it is a contract with the operating system to save a small amount of UI state so the app can be rebuilt into the same shape.

The entry point is RestorationMixin, which you mix into a State class. It gives you a RestorationBucket that is automatically saved and restored by the engine. Instead of holding a plain int for a counter, you hold a RestorableInt; instead of a String, a RestorableString. These restorable properties register themselves with the bucket and are serialised when the OS asks, then rehydrated on recreation. You also give the widget a restorationId — a stable string that identifies this piece of state across process lifetimes. Without a restorationId, the bucket has nothing to key on, and nothing survives.

Two details trip people up. First, restorationId must be unique among siblings and stable across runs — using an index in a list is fine, but using a random value or a timestamp is not. Second, restoration only fires if the platform actually asks for it: on Android you generally need to enable it in the activity, and on iOS the OS decides. In tests you can drive it explicitly with tester.restartAndRestore(), which simulates the kill-and-recreate cycle so you can assert that the counter, the scroll offset, or the text field contents came back.

What should you restore? The rule of thumb is: enough to reconstruct the screen the user was looking at, but not the whole world. Restore the selected tab, the scroll position of a list, the text in a draft, the current route. Do not try to restore large caches, network responses, or anything that can be re-fetched cheaply — you are writing into a bundle that the OS may snip if it gets too large, and restoring stale data can be worse than re-fetching fresh data. Restoration is a UX safety net, not a database.

It is also worth distinguishing restoration from the app lifecycle callbacks. didChangeAppLifecycleState tells you the app went to inactive, paused, or detached, and it is the right place to flush a draft to disk. Restoration handles the case where you never got that callback because the process was killed outright. Using both — restoration for reconstructable UI state, persistence for durable user data — gives you the resilience users expect without turning every screen into a serialisation exercise.

## 中文

在行動裝置上，你的 app 幾乎可以在任何時刻、在背景時被銷毀。作業系統在記憶體壓力下會回收它，而當使用者回來時，行程是從頭重建的——那是冷啟動，不是恢復。多數開發者是吃過苦頭才發現這點：使用者填好表單、切去通訊軟體、再回來，一切都不見了。Flutter 有一個機制處理這件事，叫做狀態還原（state restoration）。它不同於持久化：它是與作業系統的一份契約，儲存少量 UI 狀態，讓 app 能被重建回原本的形狀。

進入點是 RestorationMixin，你把它混入 State 類別。它給你一個 RestorationBucket，由引擎自動儲存與還原。與其用一個普通的 int 存計數器，你改用 RestorableInt；與其用 String，你用 RestorableString。這些可還原屬性會把自己註冊到 bucket，在 OS 要求時被序列化，然後在重建時被補水還原。你還要給元件一個 restorationId——一個穩定的字串，在多次行程生命週期之間辨識這份狀態。沒有 restorationId，bucket 就沒有鍵可用，什麼都活不下來。

有兩個細節常讓人栽跟頭。第一，restorationId 在兄弟之間必須唯一，且跨多次執行保持穩定——用清單中的索引可以，但用隨機值或時間戳就不行。第二，還原只有在平臺真的要求時才會發生：在 Android 上你通常得在 activity 裡啟用它，在 iOS 上則由 OS 決定。在測試裡你可以用 tester.restartAndRestore() 明確驅動它，模擬「被殺掉再重建」的迴圈，好讓你斷言計數器、捲動偏移或文字欄位內容真的回來了。

該還原什麼？經驗法則是：足以重建使用者當時正在看的畫面，但不是整個世界。還原選中的分頁、清單的捲動位置、草稿裡的文字、目前的路由。不要試圖還原大型快取、網路回應，或任何能便宜重新取得的東西——你寫進的是一個 OS 可能因為太大而裁掉的 bundle，而且還原過期資料可能比重新抓取新鮮資料更糟。還原是一層 UX 安全網，不是資料庫。

也值得把還原與 app 生命週期回呼區分開來。didChangeAppLifecycleState 告訴你 app 變成 inactive、paused 或 detached，那是把草稿寫進磁碟的正確時機。還原處理的則是行程被直接殺掉、你根本沒收到那個回呼的情況。兩者並用——還原處理可重建的 UI 狀態，持久化處理耐久的使用者資料——就能給使用者他們期待的韌性，又不必把每個畫面都變成序列化練習。

## Key Takeaway

State restoration is a contract with the OS to rebuild your UI after a process kill, distinct from persistence, and it only works when you give each piece of state a stable restorationId.

## Related Concepts
- RestorationMixin
- App Lifecycle

## Diagram
```mermaid
flowchart TD
    A[App in foreground] --> B[User sends app to background]
    B --> C[OS reclaims memory kills process]
    C --> D[User returns cold start]
    D --> E[Engine recreates widget tree]
    E --> F[RestorationMixin reads RestorationBucket]
    F --> G[RestorableInt and RestorableString rehydrate]
    G --> H[UI rebuilt to same shape]
```
