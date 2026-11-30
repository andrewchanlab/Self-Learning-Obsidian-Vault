---
title: "2026-12-01 - Certificate Signing - Learning Point 93"
tags:
  - learning
  - cert-signing
created: 2026-12-01
---

# The Certificate Is a Snapshot, Not a Live Feed: What a Signature Freezes in Place

## English

A signature on a certificate is computed once, over a fixed set of bytes, at a moment in time. Everything the certificate says — the subject name, the public key, the validity window, the key usage flags, the SAN list — is frozen into those bytes the instant the CA's signing operation completes. The CA cannot later reach back in and amend a field, revoke a name, or extend the expiry without producing a completely new certificate with a completely new signature. This is the fundamental asymmetry of signing: it is a one-shot commitment, and the artefact you hold is a photograph of a decision, not a live connection to the CA's database.

This is why revocation exists as a separate mechanism entirely. If the signature were a live link, the CA could simply un-sign a certificate when a key leaked. Instead, the CA publishes a revocation notice through CRL or OCSP — a separate, unsigned-by-the-original-signature statement that says, in effect, 'ignore that photograph I gave you.' A client that never checks revocation will happily keep trusting a certificate whose key was compromised years ago, because the signature over the frozen bytes is still mathematically perfect.

Consider a concrete scenario: a certificate issued for www.example.com with a SAN for api.example.com. Six months later the company sells off the api.example.com domain. The CA cannot edit the SAN list. The old certificate still says the holder is authorised for api.example.com, and its signature still verifies. The only remedies are revocation (if the CA cooperates and the client checks) or waiting for expiry. This is a recurring real-world headache in mergers, divestitures, and cloud migrations.

The same frozen-bytes property explains why certificate fields sometimes look 'wrong' years after issuance — a company renamed, an address changed, a department dissolved. The certificate is not a database row; it is a signed assertion captured at a point in time. When you audit a certificate, you are reading a historical document, and the question 'is this still true?' is separate from 'is this signature valid?' The signature answers only the second question.

The practical lesson is to treat every certificate as having a shelf life not just in the NotAfter field but in its relevance. A certificate whose signature is valid until 2027 may be semantically stale by 2025 because the world it described has moved on. Signing freezes meaning; the world does not freeze with it.

## 中文

憑證上的簽章只計算一次，是對一組固定位元組、在某個時間點所做的承諾。憑證所說的一切——主體名稱、公鑰、有效期間、金鑰用途旗標、SAN 清單——在憑證授權單位（CA）完成簽署運算的那一刻，就全部凍結進那些位元組裡。CA 之後無法回頭修改某個欄位、撤銷某個名稱，或延長到期日，除非重新簽發一張全新的憑證，並附上全新的簽章。這正是簽章的根本不對稱性：它是一次性的承諾，而你手上拿到的是一張「決策的照片」，不是通往 CA 資料庫的即時連線。

這正是弔銷機制必須獨立存在的原因。如果簽章是即時連線，CA 只要在金鑰外洩時「取消簽署」就好。但實際上，CA 是透過 CRL 或 OCSP 發布弔銷通知——那是一份獨立於原簽章之外的宣告，意思等於「請忽略我先前給你的那張照片」。若使用者端從不檢查弔銷狀態，它會繼續信任一張金鑰多年前就已外洩的憑證，因為凍結位元組上的簽章在數學上依然完美無缺。

舉個具體情境：一張發給 www.example.com、SAN 包含 api.example.com 的憑證。半年後公司把 api.example.com 這個網域賣掉。CA 無法編輯 SAN 清單。舊憑證仍然寫著持有者對 api.example.com 有授權，而它的簽章依然驗證得過。唯一的補救方式是弔銷（前提是 CA 配合、且使用者端有檢查），或者等它到期。這是企業合併、分割、雲端搬遷時反覆出現的真實頭痛問題。

同樣的「凍結位元組」特性，也解釋了為何憑證欄位在簽發多年後有時看起來「怪怪的」——公司改名了、地址變了、部門解散了。憑證不是資料庫的一列；它是一份在某個時間點捕捉下來的已簽署斷言。當你稽核一張憑證時，你讀的是一份歷史檔案，「這是否仍然為真？」和「這個簽章是否有效？」是兩個不同的問題。簽章只回答第二個問題。

實務上的教訓是：把每張憑證都視為不只有 NotAfter 欄位所給的儲存期限，還有「相關性」的儲存期限。一張簽章有效到 2027 年的憑證，可能到 2025 年語意上就已經過時，因為它所描述的世界已經向前走了。簽章凍結了意義；世界不會跟著凍結。

## Key Takeaway

A certificate signature freezes a decision into bytes forever, so revocation and expiry are the only ways to 'un-say' what a valid signature still asserts.

## Related Concepts
- Certificate Revocation
- NotBefore and NotAfter

## Diagram
```mermaid
flowchart TD
    A[CA Decision] --> B[Fixed Byte Set]
    B --> C[Signature Computed]
    C --> D[Frozen Certificate]
    D --> E[Client Trusts]
    D --> F[Fields Cannot Change]
    D --> G[Revocation Needed]
    G --> H[CRL or OCSP Check]
```
