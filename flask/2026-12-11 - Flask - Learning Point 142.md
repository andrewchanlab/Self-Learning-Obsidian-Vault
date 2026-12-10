---
title: "2026-12-11 - Flask - Learning Point 142"
tags:
  - learning
  - flask
created: 2026-12-11
---

# When the Secret Key Changes: Sessions That Silently Vanish

## English

Flask's default session is a signed cookie. The browser holds the session data itself — a small serialized dict — and Flask signs it with the app's `SECRET_KEY` using itsdangerous. On each request, Flask takes the cookie, verifies the signature, and if the signature checks out, deserializes the payload back into `session`. There is no server-side session store by default. This design is elegant and stateless, but it makes the secret key a piece of infrastructure with consequences most people discover the hard way.

The most common failure: someone rotates `SECRET_KEY` — because it leaked, because they moved from a hardcoded string to an environment variable, because a new deployment generated a random one — and every logged-in user is silently logged out. The cookie is still sent by the browser, but the signature no longer verifies, so Flask discards it and starts a fresh empty session. There is no error, no log line by default, no 401. The user simply appears logged out. If your app stores a "remember me" token or a cart in the session, that data is gone too.

A subtler version: two app instances with different keys behind a load balancer. Worker A signs a session cookie; the next request lands on worker B, which cannot verify it and drops it. The user bounces between logged-in and logged-out depending on which worker answers. The symptom looks like flaky authentication, not a key problem, which is why it can take hours to diagnose. The fix is to make `SECRET_KEY` identical across all workers — a single value from the environment, not a per-process random value.

Flask 2.x and later added `SECRET_KEY_FALLBACKS`, a list of older keys that are accepted for verification but never used for signing. This lets you rotate keys without logging everyone out: add the old key to the fallback list, deploy, wait for cookies to expire or be re-signed with the new key, then remove the old key. It is the correct way to rotate a secret in production. Without it, rotation is a forced logout for every user.

The key is also not just for sessions. Flask uses it to sign flash messages, CSRF tokens (in Flask-WTF), and any other itsdangerous-signed value. Rotating it invalidates all of those at once. A good practice is to treat `SECRET_KEY` like a database password: generate it with a cryptographically secure random source, store it in a secret manager, never commit it, and when you must rotate, use fallbacks and a grace period. And remember: the cookie is signed, not encrypted — anyone with the cookie can read its contents, so never put secrets in the session.

## 中文

Flask 預設的 session 是一個簽章過的 cookie。瀏覽器自己持有 session 資料——一個小的序列化 dict——Flask 用 app 的 `SECRET_KEY` 透過 itsdangerous 對它簽章。每個請求，Flask 拿出 cookie、驗證簽章，如果簽章通過，就把 payload 反序列化回 `session`。預設沒有伺服器端的 session 儲存。這個設計優雅且無狀態，但它讓 secret key 成為一個有後果的基礎設施元件，而大多數人是痛過才發現。

最常見的失敗：有人輪替了 `SECRET_KEY`——因為它外洩了、因為他們從硬編碼字串搬到環境變數、因為新部署產生了隨機值——然後每個已登入的使用者都被無聲登出。瀏覽器還是會送 cookie，但簽章不再通過，所以 Flask 丟掉它並開一個全新的空 session。沒有錯誤、預設沒有 log、沒有 401。使用者就只是看起來登出了。如果你的 app 在 session 裡存「記住我」token 或購物車，那些資料也一起沒了。

更細緻的版本：負載平衡器後面有兩個用不同 key 的 app 實例。Worker A 簽了一個 session cookie；下一個請求落到 worker B，它驗不過就丟掉。使用者在已登入和已登出之間來回彈跳，取決於哪個 worker 回應。症狀看起來像不穩定的認證，而不是 key 的問題，這就是為什麼可能要花好幾小時才診斷出來。解法是讓 `SECRET_KEY` 在所有 worker 間完全相同——從環境來的一個值，而不是每個行程隨機產生的值。

Flask 2.x 之後加入了 `SECRET_KEY_FALLBACKS`，一個舊 key 的列表，只用於驗證、從不用於簽章。這讓你可以在不把所有人登出的情況下輪替 key：把舊 key 加進 fallback 列表、部署、等 cookie 過期或用新 key 重新簽章、然後移除舊 key。這是生產環境輪替 secret 的正確方式。沒有它，輪替就是強制所有使用者登出。

這個 key 也不只用於 session。Flask 用它簽 flash 訊息、CSRF token（在 Flask-WTF 裡）、以及任何其他 itsdangerous 簽章的值。輪替它會一次讓所有這些失效。好的做法是把 `SECRET_KEY` 當成資料庫密碼對待：用密碼學安全的隨機來源產生它、存在 secret manager 裡、永遠不要 commit、必須輪替時用 fallback 和寬限期。還要記得：cookie 是簽章過的，不是加密的——任何拿到 cookie 的人都能讀它的內容，所以永遠不要把機密放進 session。

## Key Takeaway

Flask's session is a signed cookie verified with SECRET_KEY, so changing the key silently logs everyone out — use SECRET_KEY_FALLBACKS and a shared key across workers to rotate safely.

## Related Concepts
- Signed cookies and itsdangerous
- Secret management in deployment

## Diagram
```mermaid
flowchart TD
    A[Browser Sends Session Cookie] --> B[Flask Reads Cookie]
    B --> C{Signature Verifies}
    C -->|Yes| D[Deserialize Into Session]
    C -->|No| E[Discard Cookie]
    E --> F[Fresh Empty Session]
    D --> G[User Logged In]
    F --> H[User Logged Out]
```
