---
title: "2026-11-24 - Encryption & Decryption - Learning Point 86"
tags:
  - learning
  - encryption
created: 2026-11-24
---

# Key Compromise Detection: Canaries, Transparency Logs, and Knowing You Have Been Breached

## English

Most cryptographic designs assume that if a key leaks, the attacker wins silently. But a surprisingly useful engineering question is: can we make a leaked key detectable? If you know a key has been compromised, you can rotate it, revoke certificates, warn users, and limit the damage. If you never find out, the attacker can read your traffic indefinitely. Detection does not prevent compromise, but it converts an open-ended breach into a bounded incident, and that is often worth designing for.

One family of techniques is the canary or tripwire key. You place a key that is never legitimately used for anything sensitive — for example, a decoy credential in a configuration file, or a signing key that should never sign anything. Any use of it is, by construction, unauthorised, so it produces a high-confidence alarm. This is the cryptographic analogue of a honeypot. It works best when the decoy is indistinguishable from the real thing, so an attacker who exfiltrates a directory of keys cannot tell which one is the trap. The limitation is coverage: canaries catch leaks of the specific keys you planted, not leaks in general.

A more systemic approach is certificate transparency and its analogues. Certificate Transparency (CT) is a public, append-only log of issued TLS certificates. A certificate authority must submit every certificate it issues to one or more logs, and the logs are designed so that entries cannot be silently removed or altered. Domain owners can monitor the logs for certificates issued for their domains that they did not request, which detects mis-issuance or a compromised CA. The same pattern — a public append-only log plus monitoring — generalises to any system where a central authority hands out credentials: if issuance is visible, unauthorised issuance is detectable.

Detection can also come from the inside. Key-use auditing (logging every operation a key performs, with the identity of the caller) does not stop a leak, but it makes anomalous use visible: a key that normally signs one document per hour suddenly signing thousands is a signal. The catch is that the audit log itself becomes sensitive — it reveals which keys exist and when they are used — so it needs its own protection. And an attacker who has compromised the host may be able to tamper with the logs, so high-assurance systems send audit records to a separate, append-only destination the compromised host cannot rewrite.

None of these mechanisms is free, and none is a substitute for the basics: short key lifetimes, rotation, and least privilege. Detection is a second line of defence, not the first. But the design question is worth asking explicitly at the start of any system that depends on long-lived secrets: if this key leaked tomorrow, would we ever know? If the answer is no, the system has a blind spot that no amount of stronger encryption will fix.

## 中文

大多數密碼學設計都假設：一旦金鑰洩漏，攻擊者就會無聲地勝出。但一個相當有用的工程問題是：我們能否令洩漏的金鑰變得可被偵測？如果你知道某把金鑰已被入侵，你就可以輪換它、撤銷憑證、警告使用者，並限制損害。如果你永遠不知道，攻擊者就可以無限期地讀取你的通訊。偵測不能防止入侵，但它能把一個無邊界的缺口轉化為有界的事件，而這往往值得在設計時納入考慮。

其中一類技術是金絲雀（canary）或絆線（tripwire）金鑰。你放置一把永遠不會被合法地用於任何敏感用途的金鑰——例如設定檔中的誘餌憑證，或一把本應永不簽署任何東西的簽署金鑰。任何對它的使用，在設計上必然是未經授權的，因此會產生高信心的警報。這是密碼學版本的蜜罐（honeypot）。當誘餌與真品無法區分時效果最好，這樣一個把整個目錄的金鑰外洩的攻擊者就分不清哪一把是陷阱。限制在於覆蓋範圍：金絲雀只能捕捉你特意放置的那些金鑰之洩漏，而非一般性的洩漏。

更系統性的做法是憑證透明度（Certificate Transparency, CT）及其同類機制。CT 是一個公開、只能追加的日誌，記錄所有已簽發的 TLS 憑證。憑證頒發機構必須把它簽發的每張憑證提交到一個或多個日誌，而日誌的設計令條目不能被悄悄移除或篡改。網域擁有者可以監察日誌，找出為其網域簽發但並非自己申請的憑證，從而偵測錯誤簽發或憑證頒發機構被入侵。同一模式——公開的只能追加日誌加上監察——可推廣到任何由中央機構派發憑證的系統：只要簽發是可見的，未經授權的簽發就可被偵測。

偵測也可以來自內部。金鑰使用審計（記錄金鑰執行的每一個操作，連同呼叫者的身分）不能阻止洩漏，但能令異常使用變得可見：一把平時每小時簽署一份檔案的金鑰，突然簽署數千份，就是一個訊號。問題是審計日誌本身也變得敏感——它揭示了哪些金鑰存在、何時被使用——所以它需要自己的保護。而且入侵了主機的攻擊者可能可以篡改日誌，因此高保證系統會把審計記錄送到另一個獨立的、只能追加的、被入侵主機無法改寫的目的地。

這些機制都不是免費的，也都不能取代基本功：短金鑰壽命、輪換、最小許可權。偵測是第二道防線，不是第一道。但在任何依賴長壽命秘密的系統開始設計時，這個問題值得明確問一句：如果這把金鑰明天就洩漏，我們會知道嗎？如果答案是「不會」，這個系統就有一個盲點，再強的加密也補不了。

## Key Takeaway

Designing for detectability — decoy keys, transparency logs, and key-use auditing — turns a silent, open-ended key compromise into a bounded, visible incident.

## Related Concepts
- Certificate Transparency
- Key rotation

## Diagram
```mermaid
flowchart TD
    A[Key Leak Occurs] --> B{Detection Method}
    B --> C[Canary Key Used]
    B --> D[Log Monitored]
    C --> E[High Confidence Alarm]
    D --> F[Unauthorised Issuance Found]
    E --> G[Rotate Revoke Warn]
    F --> G
    G --> H[Bounded Incident]
```
