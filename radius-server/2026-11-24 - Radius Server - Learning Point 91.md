---
title: "2026-11-24 - Radius Server - Learning Point 91"
tags:
  - learning
  - radius-server
created: 2026-11-24
---

# The Three Ways a RADIUS Deployment Fails Quietly

## English

Most RADIUS outages are not loud. The server is up, the NAS is up, the network is up, and yet users cannot get on. These silent failures fall into a small number of patterns, and learning to recognise them is more useful than memorising configuration syntax. The first pattern is the missing or mismatched shared secret. RADIUS uses the shared secret to compute the Response Authenticator and, when present, the Message-Authenticator attribute. If the NAS and the server disagree about the secret, the server computes a different authenticator and silently discards the request. From the NAS side it looks like a timeout, so it retries, and then it may fail over to a secondary server that has the correct secret, producing a confusing pattern where logins work sometimes. The fix is to verify the secret on both sides, character by character, including trailing whitespace and case.

The second pattern is the attribute that the NAS does not understand. The RADIUS server returns a perfectly valid Access-Accept with an authorization attribute that the NAS either does not support or is not configured to honour. The NAS accepts the authentication but applies default port configuration. The user is 'authenticated' in the logs but lands in the wrong VLAN, or gets no VLAN at all, or is stuck in a quarantine state. This is especially common when a new attribute is added to the policy without checking that every NAS model in the fleet supports it. The diagnostic is to compare the RADIUS reply attributes against the NAS's documented support list, and to test on each NAS model, not just one.

The third pattern is the certificate problem that only shows up on some clients. In EAP-TLS or PEAP, the supplicant validates the RADIUS server's certificate against its trust store. If the certificate has expired, or the subject name does not match the configured server name, or the client does not trust the issuing CA, the supplicant aborts the EAP conversation before the inner identity is ever sent. The RADIUS server sees an incomplete conversation and logs it as a failure, but the actual cause is on the client side. This is why certificate lifecycle management is a first-class operational concern: a certificate that expires at 3 a.m. will break Wi-Fi for every client that has not been reconfigured, and the RADIUS logs will show only the symptom.

A fourth, subtler pattern is the state cache that has gone stale. Because the RADIUS server keeps its own session state for EAP, a NAS reboot or a network partition can leave orphaned entries. A subsequent login may collide with a stale entry, or the server may refuse to start a new conversation because it thinks one is already in progress. Restarting the RADIUS service clears the cache, which is why 'have you tried restarting it' sometimes works, but the real fix is to understand the cache lifetime and to make sure NAS and server timeouts are aligned.

Recognising these patterns requires reading logs from both ends. The RADIUS server's debug output tells you what it received and what it decided; the NAS logs tell you what it did with the decision. A useful discipline is to keep a small set of synthetic probes — a known-good user, a known-bad user, a known-expired certificate — and run them after every change. Silent failures are only silent if nobody is looking.

## 中文

大多數 RADIUS 故障都不是轟轟烈烈的。伺服器活著、NAS 活著、網路活著，使用者卻上不了網。這些無聲失敗可以歸納成少數幾種模式，學會辨認它們比背設定語法有用得多。第一種模式是共享金鑰缺失或不一致。RADIUS 用共享金鑰計算 Response Authenticator，有 Message-Authenticator 屬性時也用它。如果 NAS 與伺服器對金鑰的認知不同，伺服器算出來的就是另一個 authenticator，然後默默把請求丟掉。從 NAS 那邊看，這就像逾時，於是它重試，接著可能切換到次要伺服器——而那臺的金鑰是對的——於是就出現「有時候可以登入」這種令人困惑的模式。解法是兩邊逐一比對金鑰，連尾端空白與大小寫都要算進去。

第二種模式是 NAS 看不懂的屬性。RADIUS 伺服器回了一個完全合法的 Access-Accept，裡面帶著某個授權屬性，但 NAS 要嘛不支援、要嘛沒設定去理它。NAS 接受了認證，卻套用預設的連線埠設定。使用者在日誌裡「已認證」，卻落在錯的 VLAN、或根本沒 VLAN、或卡在隔離狀態。這種情況在有人把新屬性加進策略、卻沒確認機房裡每一款 NAS 都支援時特別常見。診斷方法是把 RADIUS 回覆的屬性拿來對照 NAS 官方支援清單，並且在每一款 NAS 上測試，而不是隻測一臺。

第三種模式是隻在某些使用者端上出現的憑證問題。在 EAP-TLS 或 PEAP 裡，supplicant 會拿自己的信任儲存庫來驗證 RADIUS 伺服器的憑證。如果憑證過期了、主體名稱與設定的伺服器名稱不符、或使用者端不信任發證的 CA，supplicant 會在內層身分送出之前就中止 EAP 對話。RADIUS 伺服器只看到一場沒講完的對話，記成一筆失敗，但真正的原因在使用者端那邊。這就是為甚麼憑證生命週期管理是一等一的營運課題：一張凌晨三點到期的憑證，會讓每一個沒有重新設定過的使用者端都連不上 Wi-Fi，而 RADIUS 日誌只會顯示症狀。

第四種更隱晦的模式，是過期的工作階段快取。因為 RADIUS 伺服器為了 EAP 自己維護工作階段狀態，一次 NAS 重開機或網路分裂就可能留下孤兒專案。後續的登入可能撞上過期專案，或伺服器以為對話已經在進行中而拒絕開新的。重啟 RADIUS 服務會清掉快取，這就是為甚麼「你試過重開嗎」有時真的有用；但真正的解法是理解快取存活時間，並讓 NAS 與伺服器的逾時對齊。

要辨認這些模式，必須兩端都讀日誌。RADIUS 伺服器的除錯輸出告訴你它收到甚麼、決定甚麼；NAS 的日誌告訴你它拿這個決定做了甚麼。一個好紀律是準備一小組合成探針——一個已知可用的帳號、一個已知該失敗的帳號、一張已知過期的憑證——每次變更後都跑一遍。無聲失敗之所以無聲，只是因為沒有人在看。

## Key Takeaway

RADIUS failures are usually quiet mismatches between the two ends, so diagnosis means reading logs from both the server and the NAS, not just one.

## Related Concepts
- Shared secret mismatch detection
- RADIUS debug logging on both ends

## Diagram
```mermaid
flowchart TD
    A[User cannot get on] --> B{Which silent failure}
    B --> C[Shared secret mismatch]
    B --> D[Unsupported NAS attribute]
    B --> E[Certificate trust problem]
    C --> F[Server discards request]
    F --> G[NAS sees timeout and retries]
    D --> H[NAS applies default port config]
    E --> I[Some clients reject server cert]
```
