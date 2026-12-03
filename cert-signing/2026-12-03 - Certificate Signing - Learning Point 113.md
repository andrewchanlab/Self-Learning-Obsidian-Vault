---
title: "2026-12-03 - Certificate Signing - Learning Point 113"
tags:
  - learning
  - cert-signing
created: 2026-12-03
---

# Signing Twice: Re-Issuance, Duplicate Certificates, and What It Means to Have Two Valid Answers

## English

It is entirely possible — and common — for two different certificates to exist at the same time, both valid, both signed by the same CA, both covering the same names, and both pointing at the same public key. Nothing about that is a bug. The CA simply signed a second TBS (the to-be-signed portion of the certificate) with a new serial number and a new validity window. Understanding why this happens, and what it does and does not mean, clears up a lot of confusion around 're-issuance'.

There are three common reasons. First, you lost the certificate file but still have the private key and CSR; re-issuing gives you a fresh copy without touching the key. Second, you need a different validity window or a different set of SANs, but you want to keep the same key so that pinning or key-based configuration on clients keeps working. Third, a CA re-issues after a mis-issuance or a compliance event, sometimes with a new key and sometimes with the same one, and the old certificate may be revoked or may simply be left to expire. In all three cases the private key is the stable thing and the certificate is the disposable wrapper around it.

This is why 'the certificate' is not a good identity for a server. If you build a system that records certificate fingerprints as identifiers, re-issuance will look like a new server. If you build a system that pins to the public key (or its hash, often called a SPKI hash), re-issuance with the same key is invisible — which is exactly the property you want for smooth renewals, and exactly the property that makes key reuse a security question. Signing twice with the same key means a compromise of that key invalidates both certificates at once; signing twice with different keys means an attacker who steals one key only holds one valid certificate, but you now have to distribute two public keys to anything that pins.

Duplicate certificates also interact with revocation in a way that surprises people. Revoking one certificate does not revoke its twin. If you re-issued because of a key compromise, you must revoke every certificate that carries the compromised key, and you should assume clients that cached the old certificate will keep trusting it until it expires or until they check revocation. A signature on a re-issued certificate is not a retraction of the earlier one.

Practically, when you see two valid certificates for the same name, do not assume one is fake. Check the serial numbers, the validity windows, the public keys, and the CT logs. The interesting question is not 'which one is real' but 'why are there two, which one is deployed, and which ones should be revoked'. Re-issuance is a normal operation of a signing system; treating it as an anomaly is what causes outages.

## 中文

兩張不同的憑證同時存在——完全可能，而且很常見——兩者都有效、都由同一 CA 簽署、都覆蓋同一組名稱、都指向同一把公鑰。這不是錯誤。CA 只是用新的序號和新的有效期，對第二份 TBS（憑證中「待簽署」的部分）簽了名。理解這為何會發生，以及它意味著什麼、不意味著什麼，能釐清許多關於「重新簽發」（re-issuance）的困惑。

常見原因有三個。第一，你遺失了憑證檔案，但私鑰和 CSR 還在；重新簽發給了你一份新副本，而無需更動金鑰。第二，你需要不同的有效期或不同的 SAN 集合，但想保留同一把金鑰，好讓使用者端上的憑證鎖定（pinning）或基於金鑰的設定繼續運作。第三，CA 在誤簽發或合規事件之後重新簽發，有時配新金鑰，有時沿用舊金鑰，而舊憑證可能被撤銷，也可能只是任其到期。在這三種情況下，私鑰都是穩定的那一方，而憑證只是圍繞它的一層用完即棄的包裝。

這就是為何「憑證」不是伺服器的好身份標識。如果你建立的系統把憑證指紋記錄為識別碼，重新簽發就會看起來像一臺新伺服器。如果你建立的系統鎖定到公鑰（或其雜湊，通常稱為 SPKI 雜湊），那麼用同一把金鑰重新簽發就是隱形的——這正是你希望平滑續期時擁有的性質，也正是令金鑰重用成為安全問題的性質。用同一把金鑰簽兩次，意味著該金鑰一旦洩漏，兩張憑證會同時失效；用不同金鑰簽兩次，意味著偷到其中一把金鑰的攻擊者只持有一張有效憑證，但你現在必須向所有做鎖定的物件分發兩把公鑰。

重複憑證與撤銷的互動也常令人意外。撤銷其中一張憑證，並不會撤銷它的孿生兄弟。如果你是因金鑰洩漏而重新簽發，你必須撤銷所有攜帶該洩漏金鑰的憑證，並且應假設快取了舊憑證的使用者端會繼續信任它，直到它到期或直到它們檢查撤銷狀態為止。對重新簽發憑證的簽章，並不是對較早那張的撤回。

在實務上，當你看到同一名稱下有兩張有效憑證，不要假設其中一張是假的。檢查序號、有效期、公鑰，以及 CT 日誌。有趣的問題不是「哪一張是真的」，而是「為何有兩張、哪一張已部署、哪些應該被撤銷」。重新簽發是簽署系統的正常操作；把它當作異常，才會造成事故。

## Key Takeaway

Two valid certificates for the same name and key are normal — the signature on a re-issued certificate never retracts the earlier one, so revocation must be handled deliberately.

## Related Concepts
- Certificate re-issuance
- SPKI pinning

## Diagram
```mermaid
flowchart TD
    A[Private Key and CSR] --> B[CA signs TBS]
    B --> C[Certificate One]
    B --> D[Certificate Two]
    C --> E[Same Public Key]
    D --> E
    E --> F[Key Based Pinning]
    E --> G[Fingerprint Breaks]
    E --> H[Shared Key Risk]
```
