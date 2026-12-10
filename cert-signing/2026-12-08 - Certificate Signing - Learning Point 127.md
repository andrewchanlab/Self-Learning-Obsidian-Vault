---
title: "2026-12-08 - Certificate Signing - Learning Point 127"
tags:
  - learning
  - cert-signing
created: 2026-12-08
---

# Signing Without a Public CA: What Changes When You Are Both Issuer and Verifier

## English

When you run your own CA — for a lab, an internal service mesh, or a development environment — you take on both roles that a public CA normally splits: you sign, and you decide what to trust. This changes the problem in subtle ways. A public CA's signature is valuable because millions of clients already trust its root; your self-run CA's signature is valuable only to clients that have been told to trust your root. The math is identical — the same RSA or ECDSA signature over the same TBS bytes — but the trust anchor is under your control, which means the entire security model shifts from "can I get a public CA to sign this?" to "who has my root certificate installed, and what happens if my signing key leaks?"

The first practical consequence is that you must distribute your root deliberately. On Linux, that often means dropping a PEM file into /usr/local/share/ca-certificates/ and running update-ca-certificates; on macOS, using the security add-trusted-cert command or the Keychain Access UI; on Windows, importing into the Trusted Root Certification Authorities store. Each of these is a policy decision with consequences: once installed, that root can sign for any name, and clients will believe it. In a lab that is fine; on a shared workstation it is a small but real expansion of the attack surface. Treat your lab root the way a public CA treats its root — keep the signing key offline or in a separate directory with restrictive permissions, and never reuse it for anything outside the lab.

The second consequence is that you control the certificate's fields end to end. You can set SANs, EKUs, name constraints, and validity periods to whatever your test scenario needs — including deliberately broken configurations you would never ship. This is enormously useful for learning: you can issue a certificate with the wrong SAN and watch the browser reject it, issue one with a critical unknown extension and watch a strict client refuse it, or issue one with a very short validity window and watch the renewal machinery kick in. You can also create a subordinate CA from your root and practise the chain-building and name-constraint behaviour that public CAs rarely expose to you.

The third consequence is operational discipline. A public CA has an audit trail, a revocation service, and a formal key ceremony; your lab CA has whatever you build. At minimum, keep a record of which root and intermediate signed which leaf, store the CA private key with a passphrase and file permissions that reflect its power, and have a plan for what happens when you need to rotate the root — because every client that installed the old root will need the new one. The signature is the same math either way, but the meaning of "trusted" is entirely a function of who installed what. Understanding that distinction is the core lesson of running your own CA: signing is easy, and trust distribution is the hard part.

## 中文

當你自己營運一個 CA——無論是為了實驗室、內部 service mesh，還是開發環境——你就同時承擔了公共 CA 通常分開的兩個角色：你負責簽署，也負責決定要信任什麼。這會微妙地改變問題的性質。公共 CA 的簽章之所以有價值，是因為數以百萬計的用戶端早已信任它的根憑證；你自營 CA 的簽章，只對那些被明確告知要信任你根憑證的用戶端有價值。數學完全相同——同樣是對同樣的 TBS 位元組做 RSA 或 ECDSA 簽章——但信任錨掌握在你手上，這意味著整個安全模型從「我能否讓公共 CA 簽這張憑證？」轉變為「誰安裝了我的根憑證？我的簽署金鑰一旦外洩會怎樣？」

第一個實務後果，是你必須刻意分發你的根憑證。在 Linux 上，通常是把 PEM 檔放進 /usr/local/share/ca-certificates/ 並執行 update-ca-certificates；在 macOS 上，用 security add-trusted-cert 指令或「鑰匙圈存取」介面；在 Windows 上，則匯入「受信任的根憑證授權單位」存放區。每一個動作都是帶後果的政策決定：一旦安裝，該根憑證就能為任何名稱簽署，而用戶端都會相信。在實驗室裡這沒問題；在共用工作站上，這就是攻擊面一次雖小但真實的擴張。請像公共 CA 對待自己的根憑證那樣對待你的實驗室根憑證——把簽署金鑰離線保存，或放在權限嚴格的獨立目錄，並且絕不把它用於實驗室以外的任何用途。

第二個後果，是你從頭到尾掌控憑證的欄位。你可以把 SAN、EKU、名稱限制與有效期限設定成測試情境所需的任何值——包括你永遠不會正式上線的故意錯誤設定。這對學習極其有用：你可以簽發一張 SAN 錯誤的憑證，看著瀏覽器拒絕它；簽發一張帶有未知 critical 擴展的憑證，看著嚴格的用戶端拒絕它；或簽發一張有效期極短的憑證，看著續期機制啟動。你也可以從根憑證建立下級 CA，練習公共 CA 鮮少讓你看到的鏈建立與名稱限制行為。

第三個後果是營運紀律。公共 CA 有稽核軌跡、撤銷服務與正式的金鑰儀式；你的實驗室 CA 則只有你自己建立的東西。最低限度，請記錄哪個根與中繼 CA 簽了哪張葉憑證、為 CA 私鑰設定密碼短語與反映其權限的檔案權限，並想好根憑證需要輪替時怎麼辦——因為每個安裝了舊根憑證的用戶端，都需要換成新的。兩種情況下簽章都是同樣的數學，但「受信任」的意義完全取決於誰安裝了什麼。理解這個區別，就是自營 CA 的核心課題：簽署很容易，信任分發才是難的部分。

## Key Takeaway

Running your own CA changes the hard problem from getting a signature to distributing and protecting a trust anchor, because you are now both signer and policy-maker.

## Related Concepts
- Trust anchor distribution
- Local test CA

## Diagram
```mermaid
flowchart TD
    A[Need Certificate] --> B[Self Run CA]
    B --> C[Sign TBS Bytes]
    C --> D[Issued Certificate]
    B --> E[Root Certificate]
    E --> F[Distribute Root]
    F --> G[Client Trust Store]
    G --> D
    D --> H[Client Verifies]
```
