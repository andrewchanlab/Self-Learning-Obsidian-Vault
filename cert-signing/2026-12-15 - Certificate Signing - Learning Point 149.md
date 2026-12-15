---
title: "2026-12-15 - Certificate Signing - Learning Point 149"
tags:
  - learning
  - cert-signing
created: 2026-12-15
---

# Precertificates, Poison Extensions, and SCTs: The Two-Stage Signature Behind Certificate Transparency

## English

Certificate Transparency changes what a CA signs, and the trick is elegant: the CA produces a precertificate — a certificate containing a critical extension with the poison OID 1.3.6.1.4.1.11129.2.4.3 — submits it to CT logs, collects signed certificate timestamps (SCTs) as proof of logging, and then issues the real certificate with the SCTs embedded and no poison extension. The poison extension is deliberately critical and deliberately meaningless: because it is critical, any conformant client that somehow receives a precertificate will reject it, so a precertificate can be safely shown to logs without ever being usable on the wire.

The subtlety is that the precertificate and the final certificate are not the same object. The final certificate carries SCTs that the precertificate did not, and it lacks the poison extension, so the TBS bytes differ and the CA's signature over them differs too. That means the CT log's promise — "I have seen this certificate" — is a promise about a certificate that, strictly speaking, was never issued. How does that hold together? Because the SCT is computed over a specific structure derived from the precertificate's TBS, and the final certificate's TBS is constructed so that removing the poison extension and adding the SCT list reproduces a predictable relationship. The log's signature commits to the identity of the certificate that will be issued, not to the exact bytes you eventually download.

This is why SCTs are verified by a separate mechanism from the certificate signature itself. Each SCT is a signature by a log's key over a structure that includes a timestamp, the log's identity, and a hash of the precertificate's relevant fields. A browser does not need to trust the log the way it trusts a CA; it needs to see that enough independent logs signed, and that those logs are on the accepted list. The signature over the certificate and the signatures over the SCTs answer different questions: one says "this CA vouches for this name and key", the other says "multiple independent parties saw this issuance happen".

The poison extension also illustrates a general design pattern worth internalising: use a critical extension as a kill switch. Criticality means "if you do not understand this, refuse". A CA can therefore publish a certificate-shaped object that only logs and auditors are meant to read, knowing that browsers will hard-fail on it. The same reasoning explains why some test certificates carry unusual critical extensions — they are not bugs, they are deliberate barriers.

Finally, note the operational consequence: CT makes mis-issuance publicly visible, but it also makes issuance a two-signature, two-party process. The CA cannot simply sign and hand over a certificate; it must first get independent countersignatures. That is a meaningful architectural change, and it is why a CA's uptime now depends on log availability as much as on its own HSM.

## 中文

憑證透明度（Certificate Transparency）改變了 CA 簽署的對象，而當中的技巧相當巧妙：CA 先產生一張預憑證（precertificate）——一張含有 critical 擴充、其毒藥 OID 為 1.3.6.1.4.1.11129.2.4.3 的憑證——把它提交給 CT 日誌，收集作為記錄證明的已簽署憑證時間戳（SCT），然後簽發真正的最終憑證，內嵌這些 SCT 而不含毒藥擴充。毒藥擴充刻意設為 critical，也刻意毫無意義：由於它是 critical，任何符合規範的用戶端若真的收到預憑證，都會拒絕它，因此預憑證可以安全地展示給日誌，卻永遠無法在實際連線中使用。

微妙之處在於，預憑證與最終憑證並非同一物件。最終憑證帶有預憑證沒有的 SCT，又少了毒藥擴充，因此 TBS 位元組不同，CA 對它們的簽章也不同。這意味著 CT 日誌的承諾——「我見過這張憑證」——嚴格來說是關於一張從未真正簽發過的憑證的承諾。這如何自圓其說？因為 SCT 是對一個由預憑證 TBS 推導出來的特定結構計算的，而最終憑證的 TBS 被構造得使「移除毒藥擴充並加入 SCT 清單」能重現一個可預期的關係。日誌的簽章承諾的是將被簽發之憑證的身分，而不是你最終下載到的確切位元組。

這正是為何 SCT 的驗證機制與憑證簽章本身分開。每個 SCT 都是日誌金鑰對某個結構的簽章，該結構包含時間戳、日誌身分，以及預憑證相關欄位的雜湊。瀏覽器不需要像信任 CA 那樣信任日誌；它只需要看到有足夠多獨立日誌簽署過，且這些日誌在認可清單上。憑證上的簽章與 SCT 上的簽章回答的是不同問題：前者說「此 CA 為此名稱與金鑰背書」，後者說「多個獨立第三方見證了這次簽發發生」。

毒藥擴充同時說明了一個值得內化的通用設計模式：用 critical 擴充作為「終止開關」。Critical 的含義是「若你不理解此項，就拒絕」。因此 CA 可以發佈一個憑證形狀的物件，只供日誌與稽核者閱讀，明知瀏覽器會對它硬性失敗。同樣的推理也解釋了為何某些測試憑證帶有不尋常的 critical 擴充——那不是程式錯誤，而是刻意的屏障。

最後，注意其營運後果：CT 讓錯誤簽發公開可見，但也讓簽發變成一個需要兩個簽章、兩方參與的流程。CA 不能只是簽一簽就交出憑證；它必須先取得獨立的副署。這是一項意義重大的架構轉變，也解釋了為何 CA 的可用性如今既取決於自身 HSM，也同樣取決於日誌的可用性。

## Key Takeaway

CT turns issuance into a two-signature process, and the poison extension is a deliberate kill switch that makes a precertificate readable by logs but unusable by browsers.

## Related Concepts
- Certificate Transparency
- Signed Certificate Timestamps

## Diagram
```mermaid
flowchart TD
    A[CA builds precertificate] --> B[Poison extension added]
    B --> C[Submit precertificate to CT logs]
    C --> D[Logs return SCTs]
    D --> E[CA builds final certificate]
    E --> F[Poison removed SCTs embedded]
    F --> G[Client verifies SCTs]
    G --> H[Certificate trusted]
```
