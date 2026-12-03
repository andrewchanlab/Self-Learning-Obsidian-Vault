---
title: "2026-11-27 - Certificate Signing - Learning Point 96"
tags:
  - learning
  - cert-signing
created: 2026-11-27
---

# Certificate Signing in a Non-Web World: Signing for Code, Email, and Documents

## English

Almost every discussion of certificate signing revolves around TLS, but the same X.509 machinery signs things that never touch a browser. Code signing certificates bind a publisher's name to a binary so that an operating system can decide whether to run it; S/MIME certificates bind an email address to a key so a mail client can encrypt to you or verify that a message really came from you. The mechanics are identical to TLS: a CSR proves possession of a private key, a CA hashes the to-be-signed (TBS) portion, signs it with its own key, and hands back a certificate whose extensions describe what the key may be used for. What changes is the Extended Key Usage (EKU) extension — a small OID field that says 'this key is for code signing' or 'this key is for email protection' rather than 'this key authenticates a TLS server'. A verifier that ignores EKU is a verifier that will happily accept a TLS certificate as proof of authorship, which is why well-built software checks it explicitly.

The trust model also shifts. For TLS, the relying party is a browser talking to a server it has never met, and the WebPKI rules (the CA/Browser Forum Baseline Requirements) keep lifetimes short and require Certificate Transparency logging. For code signing, the relying party is an operating system that may check a signature months or years after the binary shipped, so code signing certificates historically had much longer validity, and timestamping services were bolted on so a signature remains provably valid even after the certificate expires. That timestamp is itself a signature: a Time-Stamping Authority signs a hash of your signature plus the current time, letting a verifier say 'this binary was signed while the certificate was still valid', even if it is examined a decade later.

S/MIME has its own wrinkles. Because an email address is a name that can be reassigned (a company can hand a departed employee's address to someone new), the binding between name and key is weaker than for a domain, where control can be re-verified at any moment via DNS or HTTP challenges. A signature on an email therefore proves 'whoever held this key at signing time signed these bytes', not 'the human you think you are talking to'. This is the same gap that appears everywhere in PKI: the signature authenticates a key, and the certificate is only a claim that a CA once believed that key belonged to that name.

There is also a practical asymmetry in how these certificates are distributed. A TLS certificate is fetched fresh on every connection, so revocation has a fighting chance. A code signing certificate is often baked into a shipped installer and never re-fetched, so revocation is nearly useless — the binary either verifies or it does not, offline. This is why the industry moved toward short-lived code signing certificates and timestamping rather than relying on CRLs. The lesson generalises: the same signing operation produces very different security properties depending on how the verifier obtains and re-checks the certificate afterwards.

## 中文

幾乎所有關於憑證簽署的討論都圍繞 TLS，但同一套 X.509 機制也會簽署永遠不會接觸瀏覽器的東西。程式碼簽署憑證把發佈者的名稱綁定到二進位檔，讓作業系統可以決定是否執行它；S/MIME 憑證把電郵地址綁定到金鑰，讓郵件客戶端可以加密給你，或驗證訊息確實來自你。機制與 TLS 完全相同：CSR 證明擁有私鑰，CA 對待簽署（TBS）部分做雜湊，用自己的金鑰簽署，然後交回一張憑證，其擴充欄位描述這把金鑰可以用來做什麼。改變的是「擴充金鑰用途」（EKU）擴充欄位——一個小小的 OID 欄位，說明「這把金鑰用於程式碼簽署」或「這把金鑰用於電郵保護」，而不是「這把金鑰用來認證 TLS 伺服器」。忽略 EKU 的驗證者，會樂意把一張 TLS 憑證當作作者身分的證明，這正是設計良好的軟件會明確檢查它的原因。

信任模型也會轉移。對 TLS 而言，依賴方是從未見過伺服器的瀏覽器，而 WebPKI 規則（CA/Browser Forum 基準要求）保持短有效期並要求憑證透明度記錄。對程式碼簽署而言，依賴方是可能在二進位檔發佈數月或數年後才檢查簽章的作業系統，所以程式碼簽署憑證歷來有長得多的有效期，並且加上了時間戳服務，讓簽章即使在憑證過期後仍可證明有效。那個時間戳本身就是一個簽章：時間戳授權機構簽署你的簽章雜湊加上當前時間，讓驗證者可以說「這個二進位檔在憑證仍有效時被簽署」，即使十年後才檢查也成立。

S/MIME 有自己的麻煩。因為電郵地址是可以重新指派的名稱（公司可以把離職員工的地址交給新人），名稱與金鑰之間的綁定比網域弱，因為網域的控制權可以隨時透過 DNS 或 HTTP 挑戰重新驗證。因此，電郵上的簽章證明的是「在簽署時持有這把金鑰的人簽署了這些位元組」，而不是「你以為正在交談的那個人」。這與 PKI 中到處出現的落差相同：簽章認證的是一把金鑰，而憑證只是 CA 曾經相信那把金鑰屬於那個名稱的聲明。

這些憑證的分發方式也有實際的不對稱。TLS 憑證在每次連線時重新取得，所以撤銷還有機會發揮作用。程式碼簽署憑證則常常被烘焙進已發佈的安裝程式，永不重新取得，所以撤銷幾乎無用——二進位檔要麼驗證通過，要麼離線失敗。這就是業界轉向短效程式碼簽署憑證加上時間戳、而非依賴 CRL 的原因。教訓可以推廣：同一個簽署操作，會因為驗證者之後如何取得與重新檢查憑證，而產生非常不同的安全性質。

## Key Takeaway

The same X.509 signing operation secures code, email, and documents, but the EKU extension and the verifier's ability to re-check the certificate afterwards decide what the signature actually means.

## Related Concepts
- Extended Key Usage (EKU)
- Timestamping authorities

## Diagram
```mermaid
flowchart TD
    A[CSR proves private key] --> B[CA hashes TBS portion]
    B --> C[CA signs with its key]
    C --> D[Certificate issued with EKU]
    D --> E[EKU says code signing]
    D --> F[EKU says email protection]
    E --> G[OS verifies publisher]
    F --> H[Mail client verifies sender]
    G --> I[Timestamp proves validity]
    H --> I
```
