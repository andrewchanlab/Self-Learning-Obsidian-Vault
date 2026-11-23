---
title: "2026-11-20 - Certificate Signing - Learning Point 74"
tags:
  - learning
  - cert-signing
created: 2026-11-20
---

# Signing Is a Policy Act, Not Just a Math Act: What the Signature Quietly Assumes

## English

It is tempting to think of certificate signing as a purely mathematical event: hash the TBS, apply the private key, done. But every signature is also an institutional act. When a CA signs, it is asserting a claim — 'this public key belongs to this name, under this policy, at this time' — and the signature is only meaningful because a whole apparatus of policy, audit, and browser acceptance stands behind it. Strip that away and the math still works; the trust does not.

Consider what the signature does not encode. It does not say the subject is honest, that the server is well-configured, that the domain owner intended this certificate, or that the CA followed its own rules. Those are policy claims, enforced by procedures: identity vetting for OV and EV certificates, domain control validation for DV, the CA/Browser Forum Baseline Requirements that cap validity periods and mandate specific extensions, and audits (such as WebTrust) that check the CA actually does what it says. The signature is the final, visible artefact of a long chain of human and organisational decisions.

This is why mis-issuance is such a serious event. If a CA signs a certificate for a domain it should not have, the signature is still mathematically perfect — every browser will verify it — but the claim behind it is false. Certificate Transparency (CT) exists precisely because the math cannot detect a lie: by forcing CAs to publish every certificate they sign into public, append-only logs, the ecosystem gains an audit trail that the signature alone cannot provide. A monitor can spot a certificate for your domain that you never requested, and the CA can be called to account.

A second implication: the trustworthiness of a signature depends on the trustworthiness of the signer, and that trust is delegated, not intrinsic. Your browser trusts a set of root CAs because the browser vendor decided to include them, based on audits and policy compliance. The CA then signs intermediates, which sign your leaf. At every hop, the signature is only as good as the policy that allowed that hop to exist. This is why 'signed by a trusted CA' and 'signed by any CA' are not the same statement, and why rogue or compromised CAs are a systemic risk rather than a local one.

For someone learning PKI, the practical takeaway is to read a certificate as a bundle of claims, not just a blob of bytes. Ask: who signed this, under what policy, with what validation, and is that signer still trusted? The signature proves the binding was made by the keyholder; it does not prove the binding is wise, intended, or still appropriate. Those are questions for policy, audit, and transparency — the human layer that makes the math mean something.

## 中文

很容易把憑證簽署想成純數學事件：對 TBS 做雜湊、套用私鑰、完成。但每一個簽名同時也是一個制度行為。當 CA 簽名時，它是在主張一個聲明——「這把公鑰屬於這個名稱，依這套政策，在這個時間」——而這個簽名之所以有意義，是因為背後有一整套政策、稽核與瀏覽器接納機制撐著。把那一整套拿掉，數學仍然成立；信任卻不成立。

想想簽名沒有編碼進去的東西。它沒有說主體誠實、伺服器設定良好、網域擁有人有意取得這張憑證，也沒有說 CA 遵守了自己的規則。那些是政策主張，靠程序來落實：OV 與 EV 憑證的身分審查、DV 的網域控制驗證、CA/Browser Forum 基準要求對有效期的上限與對特定擴展的強制規定，以及查核 CA 是否言行一致的稽核（例如 WebTrust）。簽名只是漫長的人與組織決策鏈條上，最後那個看得見的產物。

這就是誤發（mis-issuance）為何如此嚴重。如果 CA 為一個它本不該簽的網域簽了憑證，簽名在數學上依然完美——每個瀏覽器都會驗證通過——但它背後的主張是假的。憑證透明度（CT）之所以存在，正因為數學偵測不到謊言：強制 CA 把簽出的每一張憑證發佈到公開、只能追加的日誌裡，生態就得到一份簽名本身無法提供的稽核軌跡。監測者可以發現一張你從未申請、卻掛著你網域的憑證，CA 也就得為此負責。

第二個含意是：簽名的可信度取決於簽署者的可信度，而那份信任是被委派的，不是內在的。你的瀏覽器信任一組根 CA，是因為瀏覽器廠商依據稽核與政策遵循決定把它們納入。CA 再簽中繼憑證，中繼再簽你的葉憑證。每一跳，簽名的好壞都取決於允許那一跳存在的政策。這就是為何「由受信任 CA 簽發」與「由任何 CA 簽發」不是同一句話，也是為何流氓或被入侵的 CA 是系統性風險，而非局部風險。

對學習 PKI 的人來說，實用的結論是：把憑證讀成「一組主張」，而不是「一坨位元組」。問一問：是誰簽的、依什麼政策、做了什麼驗證、那個簽署者現在還受信任嗎？簽名證明這個綁定是由持鑰者做出的；它不證明這個綁定明智、出於本意，或仍然合適。那些是政策、稽核與透明度要回答的問題——讓數學變得有意義的那個人類層。

## Key Takeaway

A certificate signature is a policy claim wrapped in math; the math proves who signed, but only policy, audit, and transparency make that signature mean anything.

## Related Concepts
- Certificate Transparency
- CA/Browser Forum Baseline Requirements

## Diagram
```mermaid
flowchart TD
    A[CA Policy and Audit] --> B[Identity and Domain Vetting]
    B --> C[Sign TBS with Private Key]
    C --> D[Certificate Signature]
    D --> E[Browser Verifies Math]
    E --> F[Trust Accepted]
    C --> G[Certificate Transparency Log]
    G --> H[Public Audit Trail]
    H --> F
```
