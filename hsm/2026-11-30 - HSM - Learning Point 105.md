---
title: "2026-11-30 - HSM - Learning Point 105"
tags:
  - learning
  - hsm
created: 2026-11-30
---

# The HSM as a Stateful Session Host: Login States, Handles, and What Happens When You Forget to Log Out

## English

Most people think of an HSM as a stateless function: send a key handle, get a signature back. In reality the device is a small stateful server, and much of its behaviour depends on which session you are in and what state that session is in. PKCS#11 defines three broad states — a public session, a user session after C_Login with the user PIN, and a read-only (SO) session for the security officer. Only a logged-in user session can touch private objects. A public session can see public keys and do verification, but C_Sign with a private key returns CKR_USER_NOT_LOGGED_IN. This is why a service that suddenly starts failing after a restart is often a service that forgot to call C_Login.

Sessions themselves come in two flavours. A read-only session can perform operations that do not modify the token, while a read-write session is needed to create or destroy objects. In a multi-threaded application each thread typically needs its own session handle, because PKCS#11 sessions are not generally safe to share across threads without vendor-specific locking. This is a common source of subtle bugs: two threads sharing one session handle can interleave operations and produce confusing errors, or worse, race on object creation. The fix is a session pool, sized to the device's session limit, with careful return-to-pool semantics.

Object handles are the other half of the state model. When you call C_FindObjects you get back a CK_OBJECT_HANDLE — an opaque integer that refers to a key inside the vault. That handle is only valid within the session that discovered it, and only until the session closes. If you cache handles across sessions or across process restarts, you will get CKR_OBJECT_HANDLE_INVALID. The right pattern is to look up objects by their CKA_LABEL or CKA_ID attributes at session start, then cache the handle for the life of that session, and re-look-up after any reconnect.

Logging out and closing sessions matter more than they look. C_Logout clears the user's authentication for that session, and C_CloseSession frees the session slot. If a client library crashes without closing sessions, the HSM can accumulate orphaned sessions until it hits its limit, at which point new connections fail with CKR_SESSION_COUNT. Many appliances have a session timeout that reaps idle sessions after some minutes, but relying on it is fragile. A robust client wraps every session in a try/finally that closes it, and monitors the device's session count as a health signal.

The mental model that helps most is to treat the HSM like a database connection with authentication state attached. You open a connection, authenticate, do work, and clean up — and the device remembers who you are for the duration. Once you see sessions as first-class, the weird errors (CKR_SESSION_HANDLE_INVALID, CKR_USER_NOT_LOGGED_IN, CKR_OBJECT_HANDLE_INVALID) stop being mysterious and start pointing at a specific lifecycle mistake in your code.

## 中文

大部分人會覺得 HSM 係一個無狀態嘅函式：畀個 key handle 佢，就攞返個簽名。但實際上，部機係一部細細嘅有狀態伺服器，佢好多行為都取決於你身處邊個 session、而嗰個 session 又處於咩狀態。PKCS#11 大致定義咗三種狀態——公開 session、用 user PIN 叫完 C_Login 之後嘅使用者 session、同埋保安主任用嘅唯讀（SO）session。只有登入咗嘅使用者 session 先掂得到私有物件。公開 session 睇得到公鑰、做得到驗證，但用私鑰叫 C_Sign 就會回 CKR_USER_NOT_LOGGED_IN。所以一個服務喺重啟之後突然開始失敗，好多時就係因為佢唔記得叫 C_Login。

Session 本身分兩種。唯讀 session 可以做唔改動 token 嘅操作，而要建立或者銷毀物件，就要用讀寫 session。喺多執行緒應用入面，每個執行緒通常要自己一個 session handle，因為 PKCS#11 session 一般唔可以跨執行緒共用，除非廠商有特別嘅鎖機制。呢個係好多隱晦 bug 嘅來源：兩個執行緒共用一個 session handle，操作可以交錯，產生令人費解嘅錯誤，甚至喺建立物件時出現競爭條件。解決方法係用 session 池，按部機嘅 session 上限設定大小，並且小心處理「用完放返落池」嘅語意。

物件 handle 係狀態模型嘅另一半。你叫 C_FindObjects，攞返一個 CK_OBJECT_HANDLE——一個不透明嘅整數，指住夾萬入面一條 key。呢個 handle 只喺發現佢嗰個 session 入面有效，session 一閂就作廢。如果你跨 session 或者跨程式重啟去快取 handle，就會撞到 CKR_OBJECT_HANDLE_INVALID。正確做法係喺 session 開始時用 CKA_LABEL 或者 CKA_ID 屬性去搵物件，然後喺嗰個 session 嘅壽命內快取個 handle，一旦重連就再搵過。

登出同閂 session 比表面睇落重要好多。C_Logout 會清除嗰個 session 嘅使用者認證，C_CloseSession 就會釋放個 session 位。如果客戶端函式庫崩潰而冇閂 session，HSM 就會累積孤兒 session，直到撞到上限，之後新連線就會以 CKR_SESSION_COUNT 失敗。好多裝置都有 session 逾時機制，幾分鐘後會回收閒置 session，但靠佢係好脆弱嘅。穩健嘅客戶端會用 try/finally 包住每個 session 確保閂到，並且將部機嘅 session 數目當成健康訊號去監察。

最幫到手嘅心智模型，係將 HSM 當成一個「附帶認證狀態嘅資料庫連線」。你開連線、認證、做嘢、清理——而部機喺呢段時間內記住你係邊個。一旦你當 session 係一等公民，嗰啲古怪錯誤（CKR_SESSION_HANDLE_INVALID、CKR_USER_NOT_LOGGED_IN、CKR_OBJECT_HANDLE_INVALID）就唔再神秘，而係指向你程式碼入面某個具體嘅生命週期錯誤。

## Key Takeaway

The HSM is a stateful session host: authentication state, session type, and object handles all live and die together, so lifecycle discipline in your client is a security concern.

## Related Concepts
- PKCS#11 sessions and login states
- Connection pooling and session limits

## Diagram
```mermaid
flowchart TD
    A[Application Starts] --> B[Open Session]
    B --> C{Login with PIN}
    C -->|yes| D[User Session]
    C -->|no| E[Public Session]
    D --> F[Sign with Private Key]
    E --> G[Sign Returns Not Logged In]
    F --> H[Find Objects Get Handles]
    H --> I[Handles Valid Only In Session]
```
