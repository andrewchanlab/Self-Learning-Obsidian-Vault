---
title: "2026-12-12 - Certificate Signing - Learning Point 138"
tags:
  - learning
  - cert-signing
created: 2026-12-12
---

# What the CA Never Sees: The Blind Spot in Every Signature

## English

When a CA signs a certificate, it is signing a set of bytes that describe a name and a public key — nothing more. It is not signing a promise that the server behind that key is honest, that the software running on it is patched, or that the domain owner actually intended this certificate to be used. Think of it like a notary stamping a document: the notary confirms the signature is real and the signer is who they claim, but never reads the contract for fraud. This is why a perfectly valid certificate can sit on a server that is actively phishing users — the math is flawless and the trust is still misplaced.

The blind spot starts at the CSR. The CA receives a public key and a requested subject name (plus SANs), and its job is to verify that the requester controls those names. It does this through domain control validation — a DNS TXT record, an HTTP file, or an email to a whois contact. That check proves control at a moment in time, not ownership forever, and certainly not good intentions. Once the challenge succeeds, the CA signs. It has no visibility into what the key will be used for, who will run the server, or whether the requester is a legitimate business or a criminal who bought the domain last week.

This is why the certificate ecosystem leans so heavily on adjacent controls. Certificate Transparency logs let anyone watch for certificates issued for names they own, catching mis-issuance after the fact. Revocation exists precisely because the signature cannot be un-signed when things go wrong. Browser warnings, HSTS, and CA/Browser Forum rules about maximum validity periods all exist because a signature that lasts a year is a one-year bet that nothing bad will happen — and the CA cannot audit that bet.

The practical lesson for anyone deploying certificates is to stop treating 'valid certificate' as a synonym for 'trustworthy server'. A green padlock means the connection is encrypted to a key that a CA vouched for, and that the name matches. It says nothing about whether the site will steal your password, whether the server is running an outdated library, or whether the operator is who you think. Security teams routinely have to explain this to executives who assume the padlock is a safety rating.

When you build your own internal CA, you inherit the same blind spot but without the public scrutiny. Your test CA will happily sign a certificate for any name you put in the CSR, because it has no policy engine and no domain validation step. That is fine for a lab, but it is a reminder that the signature's meaning is entirely determined by the policy the signer chose to enforce — and the verifier has no direct way to check that policy was followed.

## 中文

當憑證授權機構（CA）簽署一張憑證時，它簽的是一組描述名稱與公開金鑰的位元組，僅此而已。它並不是在保證該金鑰背後的伺服器誠實、軟件已修補，或者網域持有人真的打算把這張憑證用在這個用途上。可以想像成公證人蓋章：公證人確認簽名真確、簽署人身份無誤，但不會讀合約內容去查有沒有詐騙。這就是為何一張完全合法的憑證，可以安裝在一部正在釣魚的伺服器上——數學上毫無瑕疵，信任卻放錯了位置。

這個盲點由 CSR 開始。CA 收到一把公開金鑰與一個申請的主體名稱（加上 SAN），它的工作只是核實申請人控制那些名稱。它透過網域控制驗證來做——DNS TXT 記錄、HTTP 檔案，或寄到 whois 聯絡人的電郵。這個檢查證明的是某一刻的控制權，不是永久的擁有權，更不是善意。挑戰一旦通過，CA 就簽署。它完全看不到這把金鑰將會用來做甚麼、由誰營運伺服器，或者申請人是正當企業還是上星期才買下網域的罪犯。

這就是為何整個憑證生態如此依賴周邊控制。憑證透明度（Certificate Transparency）日誌讓任何人監察自己名下名稱有否被簽發憑證，在事後抓出錯誤簽發。撤銷機制之所以存在，正因為簽名一旦發出就無法「反簽」。瀏覽器警告、HSTS，以及 CA/Browser Forum 對最長有效期的規定，全都因為一張為期一年的簽名，等於賭一年內不出事——而 CA 根本無法審計這個賭注。

對任何部署憑證的人來說，實際的教訓是：不要再把「憑證有效」當成「伺服器可信」的同義詞。綠色鎖頭代表連線加密到一把 CA 背書過的金鑰，而且名稱吻合。它完全不說明網站會不會盜取你的密碼、伺服器是否跑著過時的函式庫，或者營運者是否你所想的人。安全團隊經常要向高層解釋這一點，因為高層以為鎖頭是安全評級。

當你建立自己的內部 CA，你繼承同一個盲點，卻沒有公開監督。你的測試 CA 會樂意為 CSR 中任何名稱簽署，因為它沒有政策引擎，也沒有網域驗證步驟。在實驗室裡這沒問題，但它提醒我們：簽名的意義完全由簽署者選擇執行甚麼政策來決定——而驗證者沒有直接方法去核實該政策有否被遵守。

## Key Takeaway

A CA signature only vouches for a name-to-key binding at one moment; everything else about the server is outside what the signature can prove.

## Related Concepts
- Domain Control Validation
- Certificate Transparency

## Diagram
```mermaid
flowchart TD
    A[CSR Public Key and Names] --> B[CA Domain Control Validation]
    B --> C[Control Proven at Moment]
    C --> D[CA Signs Certificate]
    D --> E[Signature Covers Name and Key Only]
    E --> F[No Visibility into Use or Intent]
    F --> G[Valid Cert on Bad Server]
    G --> H[Adjacent Controls CT and Revocation]
```
