---
title: "2026-12-04 - HSM - Learning Point 120"
tags:
  - learning
  - hsm
created: 2026-12-04
---

# The Vault as a Witness to Itself: Integrity Measurement and Remote Attestation

## English

You cannot inspect an HSM's internals — that is the whole point of the sealed boundary. But that raises an awkward question: how does a remote party know that the device answering its requests is running the firmware it claims to run, with the configuration it claims to have? The answer is remote attestation, and it works by having the device produce a signed statement about its own state, using a key that only genuine firmware could hold.

The mechanism usually has three parts. First, the firmware is measured: a cryptographic hash is computed over the firmware image (and often over configuration and policy files) at boot, and the resulting digest is stored in a way that later code cannot silently alter. Second, the device holds an attestation key — an asymmetric key pair generated inside the boundary, whose private half never leaves — and uses it to sign a structure containing the measurement, a nonce supplied by the challenger, and possibly a version number. Third, the challenger verifies the signature against a certificate chain that traces back to the vendor's root, and checks that the measurement matches a known-good value. If either check fails, the device is not trusted.

The nonce matters enormously. Without it, an attacker could replay a previously captured attestation quote from a healthy device and present it as their own. The challenger generates a fresh random value for every attestation request, and the signed structure must contain that exact value. This is the same freshness principle used in challenge-response authentication, applied to the identity of a machine rather than a user.

Attestation also underpins something subtler: it lets you pin a policy to a specific firmware version. If a vulnerability is discovered in firmware 7.2, your relying parties can refuse to accept attestations from any device still reporting 7.2, forcing an upgrade. Conversely, if a device reports an unexpected measurement — perhaps because someone loaded a debug image or modified a policy file — the challenger can quarantine it automatically. The attestation becomes a continuous health check rather than a one-time gate.

There are limits worth understanding. Attestation proves what software is running; it does not prove that the software is free of bugs, nor that the hardware itself is genuine if the vendor's root of trust has been compromised. It also depends on the challenger having an out-of-band way to learn the expected measurements, which is an operational burden. And in a clustered deployment, every node must attest independently — a healthy cluster does not imply healthy members. Treat attestation as a strong signal about identity and configuration, not as a proof of correctness.

## 中文

你無法檢查 HSM 的內部——這正是密封邊界的重點。但這帶出一個尷尬的問題：遠端一方如何知道回應它請求的裝置，正在執行它聲稱的韌體、擁有它聲稱的配置？答案是遠端認證（remote attestation），做法是讓裝置用只有真品韌體才可能持有的金鑰，對自身狀態產生一份簽署聲明。

機制通常有三部分。第一，韌體被量測：開機時對韌體映像（通常還包括配置與政策檔案）計算密碼雜湊，並把得到的摘要存放在後續程式碼無法悄悄篡改的地方。第二，裝置持有一把認證金鑰——在邊界內產生的非對稱金鑰對，其私鑰部分永不離開——並用它簽署一個結構，內含量測值、挑戰方提供的隨機數（nonce），可能還有版本號。第三，挑戰方以追溯到廠商根憑證的憑證鏈驗證簽章，並檢查量測值是否符合已知良好值。任一檢查失敗，裝置就不被信任。

隨機數至關重要。沒有它，攻擊者可以重播先前從健康裝置擷取的認證報價，冒充成自己的。挑戰方每次認證請求都產生新的隨機值，而被簽署的結構必須包含該確切值。這與挑戰—回應認證所用的新鮮性原則相同，只是套用在機器的身分而非使用者身上。

認證還支撐一件更微妙的事：它讓你把政策釘在特定韌體版本上。若在韌體 7.2 發現漏洞，你的依賴方可以拒絕接受任何仍回報 7.2 的裝置的認證，迫使升級。反過來，若裝置回報非預期的量測值——也許因為有人載入了除錯映像或改了政策檔——挑戰方可以自動隔離它。認證於是成為持續的健康檢查，而非一次性的關卡。

有幾點限制值得理解。認證證明正在執行什麼軟件；它不證明軟件沒有漏洞，也不證明硬件本身是真的（若廠商的信任根已被攻破）。它還依賴挑戰方有帶外方式得知預期量測值，這是營運負擔。而在叢集部署中，每個節點都必須獨立認證——健康的叢集不代表成員健康。把認證視為關於身分與配置的強烈訊號，而非正確性的證明。

## Key Takeaway

Remote attestation lets an HSM prove what firmware it is running via a signed, nonce-bound measurement, turning the sealed vault into a verifiable identity rather than merely an opaque one.

## Related Concepts
- Remote attestation
- Measured boot

## Diagram
```mermaid
flowchart TD
    A[Firmware Boot] --> B[Measure Firmware Hash]
    B --> C[Store Digest Sealed]
    D[Challenger Sends Nonce] --> E[Attestation Key Signs Quote]
    C --> E
    E --> F[Send Signed Quote]
    F --> G[Verify Signature Chain]
    G --> H[Check Measurement And Nonce]
```
