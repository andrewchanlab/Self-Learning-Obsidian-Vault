---
title: "2026-11-20 - Radius Server - Learning Point 79"
tags:
  - learning
  - radius-server
created: 2026-11-20
---

# What the NAS Does With a Reject: The Half of the Conversation Nobody Documents

## English

Most RADIUS literature focuses on the Access-Accept: what attributes it carries, how VLAN assignment works, how Filter-Id gets applied. The Access-Reject gets far less attention, yet it is where the user actually experiences the system. A reject is not just "no" — it is a signal to the NAS to take an action, and the action differs wildly between vendors and configurations. Understanding that half of the conversation is what separates a deployment that fails gracefully from one that fails confusingly.

On a wired 802.1X port, a reject typically means the port stays in the unauthorised state, and the supplicant may be told to try again or to stop. On a wireless controller, a reject usually means the association is torn down and the client is deauthenticated, which the user sees as a disconnected Wi-Fi icon. On a VPN concentrator, a reject may produce a specific error message to the user, or it may simply drop the tunnel attempt silently. The RADIUS server cannot control any of this directly; it can only include a Reply-Message attribute, which some NASes display and others ignore entirely. That asymmetry is the single biggest source of "the logs say reject but the user sees nothing" tickets.

There is also the question of what happens after a reject. Some NASes implement a lockout: after N rejects in a window, the port or MAC is blocked for a period, which protects against password spraying but also locks out legitimate users who mistyped. Others retry indefinitely, which produces log noise and can trigger account lockout in the identity store. Still others fall back to a guest VLAN or a remediation VLAN, which is a policy decision the NAS makes on its own, not one RADIUS can dictate. If you want a specific behaviour, you have to configure it on the NAS, and you have to test it, because the default is rarely what you expect.

The reject also carries diagnostic information that is easy to waste. A well-designed server distinguishes between "unknown user", "wrong password", "account disabled", and "policy denied" in its internal logs, but sends the same generic Access-Reject to the NAS for all of them, because leaking the difference to an unauthenticated client is an enumeration risk. The Reply-Message attribute can carry a user-facing string, but only if the NAS is configured to show it, and only if the string does not leak whether the username exists. This is a genuine tension: helpful errors versus information disclosure. The usual resolution is a generic message to the user plus a correlation ID that support staff can look up in the server logs.

Finally, the reject is where fail-closed and fail-open policies become visible. If the RADIUS server is unreachable, the NAS must decide whether to reject (fail-closed) or accept (fail-open). Most enterprise deployments choose fail-closed for user ports and fail-open for critical infrastructure, but the decision is per-NAS and often undocumented. When you design a RADIUS deployment, spend as much time on the reject path as on the accept path: what the user sees, how long the lockout lasts, what the fallback VLAN is, and how support can tell the difference between "wrong password" and "server down". The accept path is the happy path; the reject path is the one your users will remember.

## 中文

大部分 RADIUS 文獻都聚焦在 Access-Accept：它攜帶哪些屬性、VLAN 指派怎麼運作、Filter-Id 如何被套用。Access-Reject 得到的關注少得多，但它才是使用者真正體驗系統的地方。拒絕不只是「不行」——它是給 NAS 的行動訊號，而這個行動在不同廠牌與設定之間差異極大。理解對話的這另一半，就是「優雅失敗的部署」與「令人困惑地失敗的部署」之間的分野。

在有線 802.1X 埠上，拒絕通常意味著埠維持在未授權狀態，而 supplicant 可能被告知重試或停止。在無線控制器上，拒絕通常意味著關聯被拆掉、使用者端被解除認證，使用者看到的就是 Wi-Fi 圖示斷線。在 VPN 集中器上，拒絕可能產生特定的使用者錯誤訊息，也可能只是默默丟棄隧道嘗試。RADIUS 伺服器無法直接控制這些；它只能附上 Reply-Message 屬性，有些 NAS 會顯示、有些完全忽略。這種不對稱是「日誌說拒絕、使用者卻什麼都沒看到」這類工單的最大來源。

還有一個問題是拒絕之後會發生什麼。有些 NAS 實作鎖定：在一個視窗內拒絕 N 次後，該埠或 MAC 被封鎖一段時間，這能防密碼噴灑，但也會鎖住打錯字的合法使用者。有些則無限重試，製造日誌噪音，還可能在身分儲存端觸發帳號鎖定。還有一些會退回訪客 VLAN 或修復 VLAN，這是 NAS 自己做的政策決定，不是 RADIUS 能指使的。如果你要特定行為，就得在 NAS 上設定，而且得測試，因為預設值很少是你預期的。

拒絕也攜帶了容易被浪費的診斷資訊。設計良好的伺服器會在內部日誌區分「未知使用者」、「密碼錯誤」、「帳號停用」、「政策拒絕」，但對 NAS 一律送出相同的通用 Access-Reject，因為把差異洩漏給未認證的使用者端會帶來列舉風險。Reply-Message 屬性可以攜帶給使用者看的字串，但前提是 NAS 被設定成顯示它，而且字串不能洩漏使用者名稱是否存在。這是真實的張力：有幫助的錯誤訊息對比資訊揭露。通常的解法是對使用者顯示通用訊息，外加一個關聯 ID，讓支援人員能在伺服器日誌裡查到細節。

最後，拒絕正是 fail-closed 與 fail-open 政策變得可見的地方。如果 RADIUS 伺服器不可達，NAS 必須決定要拒絕（fail-closed）還是接受（fail-open）。多數企業部署對使用者埠選 fail-closed、對關鍵基礎設施選 fail-open，但這個決定是逐臺 NAS 的，而且常常沒有檔案。設計 RADIUS 部署時，請在拒絕路徑上花跟接受路徑一樣多的時間：使用者看到什麼、鎖定持續多久、備援 VLAN 是什麼、支援人員如何分辨「密碼錯誤」與「伺服器掛了」。接受路徑是快樂路徑；拒絕路徑才是使用者會記住的那一條。

## Key Takeaway

The Access-Reject is where RADIUS hands control back to the NAS, and the NAS's behaviour on reject — lockout, fallback VLAN, silent drop — is a policy you must design and test, not assume.

## Related Concepts
- Fail-open vs fail-closed policy on the NAS
- Reply-Message and user-facing error disclosure

## Diagram
```mermaid
flowchart TD
    A[RADIUS Access Reject] --> B[NAS receives reject]
    B --> C[Wired 8021X port stays unauthorized]
    B --> D[Wireless controller deauthenticates client]
    B --> E[VPN concentrator shows error or drops silently]
    B --> F[Reply Message attribute optional]
    F --> G[NAS may display or ignore]
    B --> H[NAS post reject policy]
    H --> I[Lockout or retry or fallback VLAN]
```
