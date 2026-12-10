---
title: "2026-12-08 - HSM - Learning Point 133"
tags:
  - learning
  - hsm
created: 2026-12-08
---

# The HSM as a Witness to Key Compromise: Detection, Disclosure, and the Limits of Silence

## English

An HSM is designed to keep secrets, but a well-run HSM programme also has to answer a harder question: how would you know if a key had been compromised? The device itself cannot tell you — a key that was extracted through a firmware flaw, a side-channel leak, or an insider with quorum access leaves no trace inside the vault, because the vault's job is to make the extraction invisible to itself. Detection therefore has to come from outside the boundary: from comparing what the audit log says against what the system actually did, from monitoring for requests that should never occur, and from watching for the telltale signs that a key is being used somewhere it was never meant to be.

Consider a signing key that is supposed to be used only by one service, from one host, at a rate of a few hundred signatures per minute. If the audit log suddenly shows that key being used from a different client identity, or at ten times the normal rate, or with a mechanism the service never selects, that is a signal — not proof of compromise, but a reason to investigate. The HSM's audit trail is the only place where these facts are recorded with any authority, because the application logs can be edited and the network logs can be forged. The vault's log is the one that was written by the device that actually performed the operation.

This is why mature programmes treat the HSM audit log as a security feed, not a compliance artefact. It is streamed to a separate system, hashed and chained so that gaps are detectable, and alerted on patterns rather than individual events. The log is also the basis for disclosure: if a key is suspected compromised, the log is what lets you bound the exposure — which operations, from which clients, in which window — and decide whether to rotate, revoke, or reissue. Without it, you are reduced to guessing the blast radius.

There is a hard limit here that is worth stating plainly. The HSM can witness what crossed its boundary, but it cannot witness what happened to a key after it left, because a properly designed HSM never lets the key leave. If the key was extracted through a flaw, the log will show ordinary-looking operations right up until the moment of extraction, and then nothing unusual at all. Detection in that case depends on external signals: certificate transparency logs showing unexpected issuance, downstream systems seeing signatures they did not request, or threat intelligence reporting the flaw. The vault cannot be its own whistleblower.

The practical posture is to assume compromise is possible and design for it. Keys should be rotatable without a ceremony that takes weeks. Certificates should be short-lived enough that a leaked key has a bounded useful life. The audit log should be good enough that when the question comes, you can answer it with evidence rather than assurances. The HSM protects the key; the surrounding system has to protect the truth about the key.

## 中文

HSM 的設計是為了保守秘密，但一個妥善執行的 HSM 計劃還必須回答一個更難的問題：你怎麼知道某個金鑰已被洩露？裝置本身無法告訴你——一個透過韌體缺陷、側通道洩漏，或者擁有法定人數許可權的內部人員而被提取的金鑰，在保險庫內不會留下任何痕跡，因為保險庫的職責就是讓提取對它自己隱形。因此偵測必須來自邊界之外：把審計日誌所說的與系統實際所做的作比較、監控本不應發生的請求，以及留意某個金鑰正被用在它從不該出現之處的蛛絲馬跡。

設想一個簽署金鑰，只應由某一個服務、從某一部主機、以每分鐘數百次簽章的速度使用。如果審計日誌突然顯示該金鑰被不同的客戶端身分使用，或者以正常速度的十倍使用，或者用該服務從不選擇的機制使用，那就是一個訊號——不是洩露的證明，而是調查的理由。HSM 的審計軌跡是這些事實被以任何權威性記錄下來的唯一地方，因為應用程式日誌可以被編輯，網路日誌可以被偽造。保險庫的日誌，是由實際執行該操作的裝置所寫下的那一份。

這就是為何成熟的計劃把 HSM 審計日誌當作安全資訊流，而不是合規產物。它被串流到另一個系統，經過雜湊與連結使缺口可被偵測，並針對模式而非個別事件發出告警。日誌也是披露的基礎：如果某個金鑰被懷疑洩露，日誌就是讓你界定曝險範圍——哪些操作、來自哪些客戶端、在哪個時間窗——並決定是否輪換、撤銷或重新簽發的東西。沒有它，你只能猜測爆炸半徑。

這裡有一個值得直說的硬性限制。HSM 可以見證什麼跨越了它的邊界，但它無法見證金鑰離開之後發生了什麼，因為設計良好的 HSM 永遠不讓金鑰離開。如果金鑰是透過缺陷被提取的，日誌會顯示看似正常的操作，直到提取的那一刻，然後完全沒有異常。在那種情況下，偵測取決於外部訊號：憑證透明度日誌顯示意外的簽發、下游系統看到它們並未請求的簽章，或者威脅情報報告該缺陷。保險庫不能當自己的吹哨人。

實際的姿態是假設洩露是可能的，並為此設計。金鑰應該可以在不需耗時數週的儀式下輪換。憑證應該短命到洩露的金鑰只有有限的有效壽命。審計日誌應該好到當問題來臨時，你能用證據而非保證來回答。HSM 保護金鑰；周邊系統必須保護關於金鑰的真相。

## Key Takeaway

An HSM can witness what crosses its boundary but never its own compromise, so detection and disclosure must be built from audit correlation, short-lived keys, and external signals.

## Related Concepts
- Audit log correlation and alerting
- Key rotation and blast-radius bounding

## Diagram
```mermaid
flowchart TD
    A[HSM Performs Operation] --> B[Audit Log Written by Device]
    B --> C[Stream to Separate System]
    C --> D[Hash and Chain Entries]
    D --> E[Detect Gaps and Tampering]
    E --> F[Alert on Usage Patterns]
    F --> G[Investigate Anomaly]
    G --> H[Bound Exposure and Decide Response]
```
