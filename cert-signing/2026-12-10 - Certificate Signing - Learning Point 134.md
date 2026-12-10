---
title: "2026-12-10 - Certificate Signing - Learning Point 134"
tags:
  - learning
  - cert-signing
created: 2026-12-10
---

# The Signature Does Not Travel Alone: Metadata, Logs, and What Rides Alongside the Certificate

## English

When a CA signs a certificate, the signature is the cryptographic core, but the certificate is not the only artefact that leaves the CA. Depending on the CA and the protocol used, you may also receive a Certificate Transparency (CT) receipt, an OCSP responder URL, a chain bundle, and possibly an ACME order record. Understanding which of these is signed, which is merely asserted, and which is fetched later is essential for reasoning about trust.

Certificate Transparency is the clearest example. When the CA signs your certificate, it also submits a precertificate to one or more public CT logs. The logs return Signed Certificate Timestamps (SCTs), which prove the certificate was logged at a particular time. Those SCTs are then embedded in the final certificate (as an extension) or delivered as a TLS extension during the handshake. The SCT is not part of the CA's signature over the TBS — it is a separate signature by the log operator, over a different structure. So a certificate can carry two independent cryptographic statements: one from the CA saying 'this name belongs to this key', and one from a log saying 'this certificate existed at time T'. Both matter, and they fail independently.

OCSP is similar in spirit but different in mechanics. The CA embeds an OCSP responder URL in the certificate's AIA extension. That URL is not signed content in the sense of being part of the TBS — well, it is inside the TBS, so the CA does sign it, but the response you get from the responder is signed by the CA separately, at query time. The certificate's signature says nothing about the current revocation status; only the OCSP response does. This is why a certificate can be perfectly signed and still be rejected: the OCSP response says revoked, and the verifier believes the responder more than it believes the static certificate.

A subtler point: the CA's signature does not cover the delivery channel. If you download a certificate over HTTPS from the CA's portal, the TLS session protects the transfer, but the certificate itself could in principle have been tampered with in transit and still verify — because the signature is over the TBS, and any tampering with the TBS would break the signature. So the signature does protect the payload; what it does not protect is the metadata around it, such as the filename, the accompanying chain bundle, or the ACME order URL. Those must be validated by other means.

The practical lesson is to treat the certificate as one item in a larger bundle of trust artefacts. When something breaks, check each independently: does the signature verify against the expected issuer? Do the SCTs verify against a known log? Does the OCSP response say good? Is the chain complete? Each of these is a separate check with its own failure modes, and the CA's signature is only one of them. A certificate that passes the signature check but fails the SCT check, or has a stale OCSP response, or is missing an intermediate, is still unusable — even though the signature is mathematically flawless.

## 中文

當 CA 簽署一張憑證時，簽章是密碼學上的核心，但憑證並不是唯一離開 CA 的產物。視乎 CA 與所用協定，你可能還會收到 Certificate Transparency（CT）收據、OCSP 回應者 URL、鏈 bundle，甚至一條 ACME 訂單記錄。搞清楚哪些有被簽署、哪些只是被聲稱、哪些是之後才抓取的，對於推理信任至關重要。

Certificate Transparency 是最清楚的例子。當 CA 簽署你的憑證時，它同時會把一張預憑證（precertificate）提交到一個或多個公開 CT 日誌。日誌會回傳 Signed Certificate Timestamps（SCT），證明該憑證在某個時刻已被記錄。這些 SCT 之後會嵌入最終憑證（作為一個擴充欄位），或在握手時以 TLS 擴充形式傳遞。SCT 並不屬於 CA 對 TBS 的簽章的一部分——它是日誌營運者對另一個結構所作的獨立簽章。所以一張憑證可以帶著兩個獨立的密碼學陳述：一個來自 CA，說「這個名稱屬於這把金鑰」；另一個來自日誌，說「這張憑證在時刻 T 存在過」。兩者都重要，而且會各自獨立地失敗。

OCSP 精神上相似，但機制不同。CA 在憑證的 AIA 擴充欄位裡嵌入一個 OCSP 回應者 URL。那個 URL 不是「被簽署內容」意義下的簽署內容——嗯，它確實在 TBS 之內，所以 CA 確實簽了它，但你在查詢時從回應者取得的回應，是 CA 另外簽署的。憑證的簽章對目前的撤銷狀態一無所知；只有 OCSP 回應才知道。這就是為何一張憑證可以簽得完美無瑕卻仍被拒絕：OCSP 回應說已撤銷，而驗證者相信回應者多於相信那張靜態憑證。

更微妙的一點：CA 的簽章並不覆蓋傳遞通道。如果你透過 HTTPS 從 CA 的入門網站下載憑證，TLS 工作階段保護了傳輸，但憑證本身理論上可以在傳輸途中被篡改而仍然驗證通過——因為簽章是對 TBS 所作的，任何對 TBS 的篡改都會破壞簽章。所以簽章確實保護了酬載；它不保護的是酬載周圍的元數據，例如檔名、附帶的鏈 bundle、或 ACME 訂單 URL。那些必須用其他方法驗證。

實務上的教訓是：把憑證視為一大束信任產物中的一項。出問題時，逐項獨立檢查：簽章是否對預期的簽發者驗證通過？SCT 是否對已知日誌驗證通過？OCSP 回應是否說良好？鏈是否完整？每一項都是獨立檢查，各有自己的失敗模式，而 CA 的簽章只是其中一項。一張通過簽章檢查但 SCT 檢查失敗、或 OCSP 回應過期、或缺了中繼憑證的憑證，依然不能用——即使簽章在數學上完美無瑕。

## Key Takeaway

A signed certificate is one artefact among several — CT receipts, OCSP responses, and chain bundles are separate, independently verifiable statements that ride alongside the signature.

## Related Concepts
- Signed Certificate Timestamps (SCTs)
- OCSP response signing

## Diagram
```mermaid
flowchart TD
    A[CA signs certificate] --> B[CA submits precertificate to CT logs]
    A --> C[CA embeds OCSP URL in AIA]
    B --> D[Log returns SCT]
    D --> E[SCT embedded in certificate or TLS extension]
    C --> F[Verifier fetches OCSP response]
    F --> G[CA signs OCSP response at query time]
    A --> H[CA signature over TBS]
    E --> I[Two independent signatures]
    G --> I
    H --> I
```
