---
title: "2026-12-13 - Certificate Signing - Learning Point 143"
tags:
  - learning
  - cert-signing
created: 2026-12-13
---

# Certificate Signing Under Constraint: Signing Without Network, Without Time, and Without a Trust Store

## English

Almost every tutorial assumes the signer has network access, accurate time, and a trust store. In real deployments — factory floors, air-gapped labs, embedded devices, satellites, industrial control systems — at least one of those is false, and each absence changes how signing works. Understanding these constrained environments is a useful way to see which parts of signing are essential and which are merely convenient.

Consider an air-gapped CA. The signing key never touches a networked machine; CSRs are carried in on removable media, signed offline, and the resulting certificates carried back out. Nothing about the cryptography changes — a signature over a TBS is the same computation whether the machine has an IP address or not. What changes is the operational envelope: how you log what was signed, how you prevent a malicious CSR from being smuggled in, how you handle the gap between when the CSR was created and when it was signed. The signature itself carries no timestamp from the network — the NotBefore and NotAfter fields are chosen by the CA, not derived from any external clock. So an air-gapped CA with a wrong clock signs perfectly valid certificates that will fail everywhere else.

Now consider devices with no trust store. A microcontroller may have no OS, no filesystem, and no ability to store a root CA bundle. Yet it may need to verify a server certificate. The usual trick is to pin one or a few public keys directly into firmware — not the certificate, just the key or its hash. Verification then becomes a comparison, not a chain walk. This is not 'signing' being different; it is the verifier's job being radically simplified. The signature still proves the same thing, but the trust decision has been reduced to a hardcoded list. The trade-off is that rotation becomes a firmware update, which is why short-lived certificates and pinned keys are a poor match.

Time is the third constraint. Some devices boot with no RTC and no network, so their clock is arbitrary — often the Unix epoch or the firmware build date. A correctly signed certificate with a NotBefore of last week will be rejected as 'not yet valid' if the device thinks it is 1970. This is not a signature failure; it is a validity-window failure, and it is one of the most common field failures in embedded TLS. Solutions include trusting the first response from a known server to seed the clock, or building certificates whose validity window is deliberately wide — both of which weaken security in exchange for operability. Some systems use a signed timestamp from a trusted source to bootstrap the clock; that timestamp is itself a signature, so the whole thing becomes a small chain of trust starting from a hardcoded key.

What ties these together: the signature itself is a pure function of bytes and a key. It does not care about network, time, or trust stores. Everything else — DCV, revocation, clock checks, chain building — is policy layered on top. In constrained environments you strip away layers until only the math remains, and you discover which layers you were quietly depending on. That is why practising offline signing with a local test CA is such a good exercise: it forces you to notice every assumption you had been making about the environment around the signature.

## 中文

幾乎所有教學都假設簽署者具備網絡連線、準確時間和信任儲存庫。但在真實部署中——工廠車間、氣隙實驗室、嵌入式裝置、衛星、工業控制系統——至少有一項不成立，而每一項缺失都會改變簽署的運作方式。理解這些受限環境，是看清簽署中哪些部分不可或缺、哪些只是方便的好方法。

先考慮氣隙 CA。簽署金鑰永不接觸連網機器；CSR 以可移除媒體帶入、離線簽署、再把產生的憑證帶出。密碼學上完全沒有改變——對 TBS 的簽章，無論機器有無 IP 位址，都是同一個計算。改變的是操作範圍：如何記錄簽了什麼、如何防止惡意 CSR 被夾帶進來、如何處理 CSR 建立與簽署之間的時間差。簽章本身不帶任何來自網絡的時間戳——NotBefore 和 NotAfter 欄位由 CA 自行決定，不是從任何外部時鐘推導而來。因此，一個時鐘錯誤的氣隙 CA 會簽出完全有效、卻在其他地方全部失敗的憑證。

再考慮沒有信任儲存庫的裝置。一顆微控制器可能沒有作業系統、沒有檔案系統，也無法儲存根 CA 捆綁包，但它可能仍需驗證伺服器憑證。常見做法是把一或數把公鑰直接釘進韌體——不是憑證，只是金鑰或其雜湊。驗證於是變成一次比對，而不是走憑證鏈。這不是「簽署」不同了，而是驗證者的工作被大幅簡化。簽章仍然證明同樣的事，但信任決策已被縮減為一份硬編碼清單。代價是輪換需要更新韌體，這正是為何短效期憑證與釘選金鑰是糟糕的搭配。

時間是第三項限制。有些裝置開機時沒有 RTC 也沒有網絡，時鐘是任意的——往往是 Unix 紀元或韌體建置日期。一張正確簽署、NotBefore 為上週的憑證，若裝置以為現在是 1970 年，就會被以「尚未生效」拒絕。這不是簽章失敗，而是有效期窗口失敗，也是嵌入式 TLS 最常見的實地故障之一。解法包括信任來自已知伺服器的第一個回應來校時，或刻意建構有效期很寬的憑證——兩者都以安全性換取可操作性。有些系統使用來自可信來源的已簽署時間戳來引導時鐘；那個時間戳本身也是簽章，於是整件事就變成從硬編碼金鑰開始的小型信任鏈。

把這些串起來：簽章本身是位元組與金鑰的純函數，它不在乎網絡、時間或信任儲存庫。其他一切——DCV、撤銷、時鐘檢查、憑證鏈建立——都是疊在上面的政策。在受限環境中，你剝掉一層又一層，直到只剩數學，然後發現自己原來默默依賴著哪些層。這就是為何用本地測試 CA 練習離線簽署是極佳的練習：它強迫你注意到自己一直對簽章周遭環境所做的每一項假設。

## Key Takeaway

The signature is a pure function of bytes and a key; everything else — time, network, trust stores — is policy, and constrained environments show you exactly which layers you were depending on.

## Related Concepts
- Air-Gapped CA
- Embedded TLS Clock Bootstrap

## Diagram
```mermaid
flowchart TD
    A[CSR created on networked host] --> B[Carried on removable media]
    B --> C[Air gapped CA signs offline]
    C --> D[Signature over TBS unchanged]
    C --> E[NotBefore NotAfter chosen by CA clock]
    E --> F[Wrong clock yields valid but unusable certs]
    C --> G[Cert carried back out]
    G --> H[Device verifies by pinned key comparison]
```
