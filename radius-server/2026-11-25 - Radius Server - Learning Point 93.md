---
title: "2026-11-25 - Radius Server - Learning Point 93"
tags:
  - learning
  - radius-server
created: 2026-11-25
---

# When the Answer Depends on the Question: Policy Evaluation Order and the Cost of Getting It Wrong

## English

A RADIUS server is often described as a decision point, but the decision is not a single comparison — it is an ordered walk through a policy tree, and the order matters as much as the rules themselves. FreeRADIUS makes this explicit with its section-based processing model: authorize, authenticate, preacct, accounting, post-auth, and so on, each running in sequence, each able to read and rewrite the request, and each able to short-circuit the rest by setting a control flag. The order matters and is easy to get wrong: in the shipped default virtual host, post-auth comes last, after the reply code has already been decided, while preacct and accounting only apply to Accounting-Request. Understanding this order explains a whole class of bugs that look mysterious until you see the sequence.

Consider a simple-looking question: should this user be allowed in? The answer may depend on group membership from LDAP, a time-of-day condition, a simultaneous-use count, and a device fingerprint, all of which are evaluated in the authorize section. If the LDAP lookup runs first and fails because the directory is slow, the whole request may be rejected before the time-of-day rule ever fires — even though the time-of-day rule would have rejected it anyway with a clearer reason. Swap the order and the directory lookup is skipped entirely for out-of-hours requests, saving a backend call and giving a better log message. Neither order is wrong in isolation; they produce different behaviour, different performance, and different audit trails.

The same pattern appears in the post-auth section, which is where reply attributes like Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id get attached for VLAN assignment. Two details are often misunderstood: post-auth runs after the reply code is determined rather than only after authentication succeeds — the default virtual host even has Post-Auth-Type REJECT and CHALLENGE sections, so it also runs on failure paths — and post-auth does not convert an Access-Accept into an Access-Reject. The reply code is decided earlier, by the Auth-Type chosen in authorize and authenticate; post-auth adds attributes to the reply that is already determined. A carelessly ordered post-auth policy can still leak VLAN attributes into a reject reply that the NAS then ignores or, worse, partially applies.

Failover is the other half of the story, but the default is stricter than it looks. By default, processing is strictly linear: if a module fails, the whole section fails immediately rather than quietly continuing. Sequential fallback — trying LDAP, then a local users file, then a token backend — is the specific `redundant { ... }` construct, which is configured failover rather than generic fall-through. The ordinary per-module semantics are the rcode rules: a module returning `notfound` (the user is not there) lets the section continue to the next module, while `reject` and `fail` stop it. That distinction matters, because a lookup that continues can silently move on to a backend with looser rules, and an account that should have been rejected by the directory may be accepted by a stale local entry. The default-deny principle is implemented by the Auth-Type you select (the default virtual host rejects unknown users by setting `Auth-Type := Reject`), not by appending a literal reject directive to the end of authorize.

The practical discipline is to treat the policy file as code: read it top to bottom, ask what happens when each module fails, and write negative tests. A radclient script that sends a request for a disabled account, a request from an unknown NAS, and a request at an out-of-hours time will surface ordering problems that a happy-path login never will. The policy tree is the part of RADIUS that most rewards careful reading, because it is the only part where the order of your own sentences quietly becomes the behaviour of your network.

## 中文

RADIUS 伺服器常被形容為決策點（decision point），但這個決策並不是單一比較——它是一次依序走過政策樹的過程，而順序的重要性不亞於規則本身。FreeRADIUS 用佢嘅 section 處理模型講得好明顯：authorize、authenticate、preacct、accounting、post-auth 等等，每一段依序執行，每一段都能讀取同改寫請求，都能透過設定 control flag 短路其餘部分。順序好重要而且好容易搞錯：喺出廠嘅 default virtual host 入面，post-auth 排最後，喺回覆代碼已經定咗之後先執行；而 preacct 同 accounting 只適用於 Accounting-Request。理解這個順序，就能解釋一整類看起來神秘、直到你看見序列才恍然大悟的 bug。

考慮一個看似簡單的問題：這位使用者應該被允許進入嗎？答案可能取決於 LDAP 的群組成員資格、時段條件、simultaneous-use 計數、以及裝置指紋，而這些都在 authorize 段中評估。若 LDAP 查詢先跑，卻因為目錄很慢而失敗，整個請求可能在時段規則還沒觸發前就被拒絕——即使時段規則本來也會拒絕它，只是理由更清楚。把順序對調，非辦公時間的請求就完全跳過目錄查詢，省下一次後端呼叫，也給出更好的日誌訊息。單獨看，兩種順序都不算錯；它們產生不同的行為、不同的效能、不同的稽核軌跡。

同樣嘅模式出現喺 post-auth 段。Tunnel-Type、Tunnel-Medium-Type、Tunnel-Private-Group-Id 等回覆屬性就係喺呢度被附加，用於 VLAN 指派。有兩點好常被誤解：第一，post-auth 喺回覆代碼定咗之後執行，唔係淨係喺認證成功之後——default virtual host 甚至有 Post-Auth-Type REJECT 同 CHALLENGE 兩段，所以失敗路徑一樣會行到佢；第二，post-auth 唔會將 Access-Accept 轉成 Access-Reject。回覆代碼係更早之前就決定咗，靠 authorize 同 authenticate 揀選嘅 Auth-Type；post-auth 只係為已經定咗嘅回覆加屬性。不過一條順序粗心嘅 post-auth 政策，仍然可能令 VLAN 屬性洩漏進 reject 回覆，NAS 要麼忽略佢，要麼更糟地部分套用。

Failover 係故事嘅另一半，不過預設行為比表面睇落嚴格。預設情況下處理係嚴格線性嘅：如果一個模組失敗，成段會即刻停低，而唔係靜靜哋繼續落去。順序式後備——依序試 LDAP、本機 users 檔、token 後端——係特定嘅 `redundant { ... }` 結構，屬於設定出嚟嘅 failover，而唔係泛指嘅 fall-through。一般模組嘅語義係 rcode 規則：回傳 `notfound`（即係搵唔到呢個使用者）會令該段繼續去下一個模組，而 `reject` 同 `fail` 就會終止佢。呢個分別好重要，因為一個會繼續嘅查詢可以靜靜哋轉去一個規則較寬鬆嘅後端，一個本應被目錄拒絕嘅帳號，可能被一條過時嘅本機條目接受。Default-deny 原則嘅實現方式係你揀嘅 Auth-Type（default virtual host 對未知使用者會設 `Auth-Type := Reject`），而唔係喺 authorize 段尾加一句 literal reject。

實務上的紀律，是把政策檔當成程式碼來讀：從頭到尾讀一遍，問每個模組失敗時會怎樣，並寫負面測試。一支 radclient 指令碼，送出停用帳號的請求、來自未知 NAS 的請求、以及非辦公時間的請求，就能暴露 happy-path 登入永遠不會顯現的順序問題。政策樹是 RADIUS 中最值得仔細閱讀的部分，因為它是唯一一個你自己的句子順序，會默默變成整個網路行為的地方。

## Key Takeaway

In RADIUS policy, order is behaviour: the same rules in a different sequence produce different access decisions, different performance, and different audit trails — so read the policy tree top to bottom, remember that post-auth runs last and cannot turn an accept into a reject, and test the negative paths.

## Related Concepts
- FreeRADIUS unlang sections
- Default-deny and failover semantics (redundant, rcode handling)

## Diagram
```mermaid
flowchart TD
    A[Request Arrives] --> B[Authorize Section]
    B --> C{Policy Rule Fires}
    C -->|pass| D[Authenticate Section]
    C -->|fail| E[Reject Early]
    D --> F[Reply Code Decided By Auth Type]
    F --> G[Post Auth Section Runs Last]
    G --> H[Add Tunnel And VLAN Reply Attributes]
    G --> I[Post Auth Also Runs On Reject And Challenge Paths]
```
