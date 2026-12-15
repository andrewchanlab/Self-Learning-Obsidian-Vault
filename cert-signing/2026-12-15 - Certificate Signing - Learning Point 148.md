---
title: "2026-12-15 - Certificate Signing - Learning Point 148"
tags:
  - learning
  - cert-signing
created: 2026-12-15
---

# CRLs, Delta CRLs, and Indirect CRLs: How Signed Lists Carry Revocation

## English

A certificate revocation list (CRL) is itself a signed object — a CA-signed list of serial numbers it has revoked, with its own thisUpdate and nextUpdate timestamps and its own signature. That is the crucial framing: revocation information is not a live query, it is a periodically re-signed document that you download and verify like any other signed artefact. The CRL's signature is checked against the same CA key that signed the certificates it lists, which means a CRL is only as trustworthy as the CRL distribution point (CDP) URL embedded in the certificate you are checking.

That CDP URL is a subtle trust decision. The certificate tells you where to fetch its own revocation data, so a verifier must decide how much to trust that pointer. RFC 5280 defines a cRLDistributionPoints extension that can name multiple URLs, and a separate issuingDistributionPoint extension on the CRL itself that scopes the list — for example, "this CRL only covers certificates issued by this particular intermediate" or "only covers end-entity certificates". A verifier must confirm the CRL it downloaded actually applies to the certificate in hand; a CRL signed by the right CA but scoped to a different distribution point is the wrong answer.

Full CRLs grow without bound, so RFC 5280 also defines delta CRLs: a small list of changes since a base CRL, identified by a BaseCRLNumber field. The verifier fetches the base once, then repeatedly fetches the much smaller delta. This is why CRL downloads can be surprisingly large in enterprise PKIs with tens of thousands of issued certificates, and why some CAs publish CRLs only every few days — the staleness window is part of the design, not an accident.

Indirect CRLs handle a different problem: a single CRL that lists revocations for certificates issued by several different CAs. The indirect-issuance signal is the `indirectCRL` boolean inside the CRL's `issuingDistributionPoint` extension, and the per-entry `certificateIssuer` extension says which CA each serial belongs to. This is common in large hierarchical PKIs where one repository serves many subordinate CAs. It also means the CRL's signer may not be the certificate's issuer, which is exactly the kind of assumption a naive verifier gets wrong.

In practice, CRLs are checked far less often than people assume, because they are large, cacheable, and frequently stale. That is why OCSP and OCSP stapling exist — but OCSP has its own availability and privacy problems, which is why many real deployments check CRLs only at issuance time or rely on short-lived certificates instead. Understanding CRLs well means understanding that revocation is a distribution problem dressed up as a cryptography problem.

## 中文

憑證撤銷清單（CRL）本身就是一個被簽署的物件——由 CA 簽署、列出它已撤銷之序號的清單，附有自己的 thisUpdate 與 nextUpdate 時間戳，以及自己的簽章。這個框架至關重要：撤銷資訊不是即時查詢，而是一份定期重新簽署的文件，你下載它、驗證它，就像驗證任何其他簽章產物一樣。CRL 的簽章以簽發它所列憑證的同一把 CA 金鑰來核對，這意味著 CRL 的可信度，完全取決於你所檢查那張憑證內嵌的 CRL 散佈點（CDP）網址。

那個 CDP 網址是一個微妙的信任決定。憑證告訴你該去哪裡取得它自身的撤銷資料，因此驗證者必須判斷該指標值得信任到甚麼程度。RFC 5280 定義了 cRLDistributionPoints 擴充，可列出多個網址；而 CRL 本身另有 issuingDistributionPoint 擴充來界定範圍——例如「本 CRL 只涵蓋此特定中繼 CA 所簽發的憑證」，或「只涵蓋終端實體憑證」。驗證者必須確認所下載的 CRL 確實適用於手上這張憑證；一張由正確 CA 簽署、但範圍指向另一個散佈點的 CRL，是錯誤的答案。

完整 CRL 會無止境地膨脹，因此 RFC 5280 亦定義了差異 CRL（delta CRL）：一份自基礎 CRL 以來變動的小清單，以 BaseCRLNumber 欄位識別。驗證者先取一次基礎清單，之後只重複取用體積小得多的差異清單。這就是為何在簽發了數萬張憑證的企業 PKI 中，CRL 下載量可能大得驚人，也是為何某些 CA 每隔幾天才發佈一次 CRL——這個陳舊窗口是設計的一部分，而非意外。

間接 CRL 處理另一個問題：以單一 CRL 列出多個不同 CA 所簽發憑證的撤銷情況。間接發出的訊號是 CRL 的 `issuingDistributionPoint` 擴充內的 `indirectCRL` 布林欄位，而個別項目上的 `certificateIssuer` 擴充則說明每個序號屬於哪個 CA。這在由一個儲存庫服務多個從屬 CA 的大型階層式 PKI 中很常見。它同時意味著 CRL 的簽署者未必是憑證的簽發者，而這正是天真驗證者會弄錯的那類假設。

實務上，CRL 被檢查的頻率遠低於人們想像，因為它們體積大、可快取、而且經常過時。這正是 OCSP 與 OCSP stapling 存在的原因——但 OCSP 本身也有可用性與私隱問題，因此許多真實部署只在簽發時檢查 CRL，或改用短有效期憑證。透徹理解 CRL，就等於理解：撤銷其實是一個披著密碼學外衣的散佈問題。

## Key Takeaway

Revocation data is a signed, periodically republished document with its own scope and staleness window, not a live lookup — and the certificate itself tells you where to fetch it.

## Related Concepts
- CRL distribution points
- Delta CRLs

## Diagram
```mermaid
flowchart TD
    A[Certificate With CDP URL] --> B[Fetch CRL From CDP]
    B --> C[Verify CRL Signature Against CA Key]
    C --> D[Check Issuing Distribution Point Scope]
    D --> E{Scope Matches Certificate}
    E -->|No| F[Reject Wrong CRL]
    E -->|Yes| G[Check ThisUpdate And NextUpdate]
    G --> H[Use Base CRL And Delta CRL]
```
