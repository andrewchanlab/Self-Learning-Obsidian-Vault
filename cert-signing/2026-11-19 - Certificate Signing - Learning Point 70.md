---
title: "2026-11-19 - Certificate Signing - Learning Point 70"
tags:
  - learning
  - cert-signing
created: 2026-11-19
---

# Renewal and Rekeying: Why a Signed Certificate Has an Expiry Date at All

## English

A signature does not decay. The RSA or ECDSA math that validated a certificate on the day it was issued will validate it identically in ten years, assuming the algorithm is still considered safe. So why do certificates expire at all? The validity window is a deliberate operational and security control, not a cryptographic necessity. It bounds the damage from a compromised key, forces periodic re-verification of the identity behind the name, and gives the ecosystem a natural moment to retire weak algorithms and stale configurations. A certificate is a promise with a shelf life, and the shelf life is set by policy, not by math.

The most important consequence is that renewal is not the same as re-signing the same key. Best practice is to generate a fresh private key at every renewal — often called rekeying — and submit a new CSR containing the new public key. If the old key was silently copied to a backup server, an old disk image, or a developer's laptop, rekeying makes that copy useless the moment the new certificate is deployed. Reusing the key means a leak that happened years ago can still be exploited today, because the attacker holds the private key that matches a currently valid certificate. Rekeying is cheap; the alternative is carrying unknown risk forward indefinitely.

The operational side is where most outages actually happen. A certificate that expires at 03:00 on a Saturday does not care that nobody is on call. This is why automated renewal exists: ACME-based clients typically run as a scheduled job, check the remaining lifetime, and renew when the certificate is within a renewal window (commonly around thirty days before expiry, though the exact threshold is a client setting). The client then reloads or gracefully restarts the service so the new certificate is actually served. A renewal that succeeds but is never loaded is indistinguishable from a failure — the file on disk is new, the process in memory still holds the old one.

Watch for the subtle traps. First, clock skew: a certificate issued with a NotBefore a few minutes in the future will be rejected by clients whose clocks are slightly behind, so many clients tolerate small skew. Second, chain changes: a renewal may come back with a different intermediate than last time, so the full chain you serve must be updated too, not just the leaf. Third, wildcard and SAN changes: if you added a hostname, the CSR must include it, and a renewal that copies the old CSR will silently miss it. Fourth, monitoring: alert on days-remaining, not on expiry day, so there is time to react.

Finally, think about what renewal means for trust. Every renewal is a fresh assertion by the CA that, as of that moment, the name still belongs to the requester and the key is still under their control. That periodic re-assertion is the real value of short lifetimes — it turns a one-time identity check into a recurring one, and it means a mis-issued certificate is eventually forced out of circulation even if nobody notices it. Expiry is annoying precisely because it is doing its job.

## 中文

簽章本身不會衰減。今天驗證某張憑證的 RSA 或 ECDSA 數學，十年後只要演算法仍被視為安全，驗證結果會一模一樣。那麼憑證為何要過期？有效期間是刻意的營運與安全控制，不是密碼學上的必然。它限制金鑰外洩的傷害範圍、強迫定期重新確認名稱背後的身分，也給整個生態一個自然時機去淘汰弱演算法與過時設定。憑證是一份有保存期限的承諾，而保存期限由政策決定，不是由數學決定。

最重要的推論是：續期不等於用同一把金鑰重新簽一次。最佳實務是在每次續期時產生全新的私鑰——常稱為 rekeying（換鑰）——並提交內含新公鑰的新 CSR。如果舊金鑰曾被悄悄複製到備份伺服器、舊磁碟映像或開發者的筆電，換鑰會讓那份副本在新憑證部署的那一刻起失效。重用金鑰則意味著數年前的洩漏今天仍可被利用，因為攻擊者手上的私鑰仍對應著一張目前有效的憑證。換鑰很便宜；另一個選項是把未知風險無限期地帶著走。

真正造成事故的通常是在營運面。一張在週六凌晨三點到期的憑證，不會在意有沒有人待命。這就是自動續期存在的原因：以 ACME 為基礎的用戶端通常以排程工作執行，檢查剩餘壽命，並在憑證進入續期視窗時更新（常見是到期前約三十天，但實際門檻是用戶端設定）。用戶端接著重新載入或平順重啟服務，讓新憑證真正被提供出去。續期成功卻從未被載入，與失敗沒有分別——磁碟上的檔案是新的，記憶體裡的行程還握著舊的。

注意那些微妙的陷阱。第一，時鐘偏差：若憑證的 NotBefore 設在未來幾分鐘，時鐘稍慢的用戶端會拒絕它，因此許多用戶端容許小幅偏差。第二，鏈的變動：續期回來的可能是不一樣的中繼憑證，所以你提供的完整鏈也要更新，不能只換 leaf。第三，萬用字元與 SAN 的變動：若你新增了主機名，CSR 必須包含它，而沿用舊 CSR 的續期會悄悄漏掉。第四，監控：以剩餘天數告警，而不是等到期日才告警，才有時間反應。

最後，想想續期對信任的意義。每次續期都是 CA 重新聲明：截至此刻，該名稱仍屬於申請者、金鑰仍在其掌控之下。這種週期性的重新確認，正是短壽命的真正價值——它把一次性的身分查核變成持續性的，也讓誤發的憑證即使無人察覺，最終仍會被逼出流通。過期之所以惱人，正因為它確實在履行職責。

## Key Takeaway

Certificates expire by policy, not by math, and the right response to renewal is a fresh key plus an updated chain and an actual reload.

## Related Concepts
- rekeying
- ACME renewal window

## Diagram
```mermaid
flowchart TD
    A[Certificate Issued] --> B[Validity Window Starts]
    B --> C[Signature Validates]
    C --> D[Time Passes]
    D --> E[Renewal Window Nears]
    E --> F[Generate Fresh Key]
    F --> G[Submit New CSR]
    G --> H[Old Key Copy Useless]
```
