---
title: "2026-12-03 - HSM - Learning Point 117"
tags:
  - learning
  - hsm
created: 2026-12-03
---

# The HSM as a Key-Usage Auditor: Turning the Vault Into a Meter for Cryptographic Behaviour

## English

An HSM is often described as a place where keys live, but it is equally a place where key use is observed. Every operation that touches a key passes through the vault, and most HSMs can be configured to log not just that an operation happened, but which key, which mechanism, which caller, and when. That log is not merely forensic. It is a measurement instrument. If you know that a particular signing key is used 40 times an hour during business hours and never at night, you have a baseline. If the same key suddenly signs 4,000 times in ten minutes at 3 a.m., you have a signal. The HSM, because it sits between every use and the key, is the only component in the system that can produce this signal without relying on the application to report on itself.

The distinction that matters here is between auditing and metering. Auditing answers the question 'what happened?' after the fact, and it is the domain of the audit log. Metering answers the question 'how much, how often, and by whom?' continuously, and it is the domain of the counter. Many HSMs expose per-key usage counters that increment on every operation, and some allow you to configure hard limits — a key that may sign at most N times, or that expires after a certain number of uses. This is a capability that software key stores cannot replicate honestly, because a software store can always be patched to lie about its own counters. The HSM's counter lives inside the tamper boundary, which means it is as trustworthy as the key itself.

Usage limits are a surprisingly powerful security control. Consider a key that signs software updates. If the key carries a hard usage cap of, say, 200 signatures, then a compromised signing pipeline can only produce 200 malicious updates before the cap is hit and the operations start failing. That does not prevent the attack, but it bounds the blast radius and guarantees that the failure is loud. Similarly, a key that wraps data keys might be capped at a certain number of unwraps, so that an attacker who has stolen a data key and is trying to brute-force the wrapping key gets throttled by the vault itself. Note that hardware counters are cumulative totals, not time windows: the vault enforces a maximum number of uses and never resets the count, so a per-day or per-hour quota has to be added by an external scheduler on top of it. These limits are enforced by hardware, not by policy documents, and that is the whole point.

There is a subtler use, which is detecting drift. Keys have expected usage profiles — a TLS key signs many handshakes, a code-signing key signs a few dozen releases a year, a CA key signs certificates in bursts during enrolment season. When the observed rate diverges from the expected rate, either something has changed in the application or something has changed in the threat environment. A sudden spike in CA key usage might mean a runaway enrolment script, or it might mean someone is minting certificates they should not. The HSM cannot tell you which, but it can tell you that the shape of usage has changed, and that is often enough to trigger an investigation before damage spreads.

The practical discipline is to treat the HSM's counters and logs as a first-class data source, not an afterthought. Export them, aggregate them, alert on them. Build dashboards that show per-key usage over time, and set thresholds that reflect what normal looks like for each key. The vault already sees every cryptographic act; the work is to make that sight visible to the people who need it. An HSM that logs but nobody reads is a witness that is never called.

## 中文

HSM 常被形容為金鑰居住的地方，但它同樣是觀察金鑰使用的地方。每一次觸及金鑰的操作都經過保險庫，而大多數 HSM 都可以設定為記錄：不僅記錄某次操作發生過，還記錄是哪條金鑰、哪個 mechanism、哪個呼叫者、以及何時發生。那份日誌不僅是事後取證。它是一件量度儀器。如果你知道某條簽名金鑰在辦公時間每小時使用 40 次，而夜間從不使用，你就有了基線。如果同一條金鑰突然在凌晨三點的十分鐘內簽名 4,000 次，你就有了訊號。HSM 之所以能做到，是因為它坐在每一次使用與金鑰之間，是系統中唯一無需依賴應用程式自我報告、就能產生這個訊號的元件。

這裡重要的是審計與計量之分。審計事後回答「發生了什麼事？」，屬於審計日誌的範疇。計量則持續回答「用了多少、多頻繁、由誰用？」，屬於計數器的範疇。許多 HSM 提供逐金鑰使用計數器，每次操作就遞增，有些更讓你設定硬性上限——一條金鑰最多可簽名 N 次，或在使用若干次後到期。這種能力是軟體金鑰儲存無法誠實複製的，因為軟體儲存總可以被修改成對自己的計數器說謊。HSM 的計數器住在防篡改邊界之內，意味著它與金鑰本身一樣可信。

使用上限是出奇強大的安全控制。設想一條簽署軟體更新的金鑰。如果該金鑰有一個硬性使用上限，例如最多 200 次簽名，那麼一個被入侵的簽名流水線最多隻能產生 200 個惡意更新，之後上限觸及，操作開始失敗。這不能阻止攻擊，但它限制了爆炸半徑，並保證失敗會很響亮。同樣地，一條包裝資料金鑰的金鑰可以設為最多若干次解封，令一個已竊取資料金鑰、正試圖暴力破解包裝金鑰的攻擊者，被保險庫本身 throttled。要留意，硬體計數器係累計總數而唔係時間視窗：保險庫執行嘅係最多使用幾多次、並且永唔會重設計數，所以「每日／每小時」嘅配額要靠外層嘅排程器加上去。這些限制由硬體執行，而非由政策檔案執行，而這正是重點所在。

還有一個更微妙的用途，就是偵測漂移。金鑰有預期的使用輪廓——TLS 金鑰簽署大量握手，程式碼簽名金鑰一年簽署幾十個版本，CA 金鑰在招生季節成批簽發憑證。當觀察到的速率偏離預期速率，要麼應用程式變了，要麼威脅環境變了。CA 金鑰使用量突然飆升，可能是一個失控的招生指令碼，也可能是有人在鑄造不該鑄造的憑證。HSM 不能告訴你是哪一種，但它能告訴你使用形態已經改變，而這往往足以在損害擴散前觸發調查。

實際的紀律，是把 HSM 的計數器和日誌當作一級資料來源，而非事後補救。輸出它們、聚合它們、對它們告警。建立儀錶板顯示每條金鑰隨時間的使用情況，並設定反映每條金鑰「正常」樣貌的閾值。保險庫已經看見每一次密碼學行為；要做的工作是讓這份視野對需要它的人可見。一部有記錄卻無人閱讀的 HSM，是一個永遠不會被傳召的證人。

## Key Takeaway

Because every key operation passes through the vault, the HSM can meter per-key usage and enforce hardware limits — turning it into an honest auditor and a blast-radius bound, not just a key store.

## Related Concepts
- Logging, Audit Trails, and the HSM as a Witness
- The HSM as a Key-Use Meter

## Diagram
```mermaid
flowchart TD
    A[Application Request] --> B[HSM Boundary]
    B --> C[Key Operation]
    C --> D[Usage Counter]
    D --> E[Audit Log]
    D --> F[Limit Check]
    F --> G[Allow Operation]
    F --> H[Block Operation]
```
