---
title: "2026-11-25 - Certificate Signing - Learning Point 88"
tags:
  - learning
  - cert-signing
created: 2026-11-25
---

# Signing for Someone Else's Name: The Authorization Question Behind Every Signature

## English

A signature on a certificate answers exactly one question: did the holder of this private key sign these bytes? It does not answer the more important question: was that signer allowed to make claims about this name? The gap between those two questions is where most PKI failures live. A certificate for `www.example.com` signed by any key is cryptographically valid; it is only useful if the verifier's trust store contains the signer's root and the signer is authorised to vouch for that name.

This is why the CA/Browser Forum Baseline Requirements exist, and why they are so specific. A public CA is not merely a key holder; it is an entity that has been vetted by the CA/Browser Forum — a body led by the browser vendors, with root-program operators such as Apple and Microsoft vetting separately — to make binding statements about domain names and, for OV and EV certificates, about organisations. The signature is the mechanism, but the authorisation is the product. When a CA issues a certificate for a domain it does not control, the signature is still mathematically perfect — and the certificate is a security incident. Certificate Transparency exists to make issuance *publicly auditable and detectable*: logs are public and monitored, they produce inclusion proofs, and misissuance becomes visible to anyone watching, not just to the affected domain. Authorisation itself remains the CA's policy decision, enforced by the Baseline Requirements and the root program — CT is the detection and transparency mechanism, not the authorisation mechanism.

A useful analogy: a signature is like a rubber stamp. Anyone with the stamp can imprint a document. Whether the document has any authority depends on whether people recognise the stamp as belonging to someone with the right to issue that kind of document. A forged signature is a cryptographic failure; an unauthorised signature by a legitimate signer is an authorisation failure. The second is far more common in practice and far harder to detect from the certificate alone.

Internally, the same principle applies with different rules. An internal CA can sign anything its operators decide it should sign — including a certificate claiming to be `microsoft.com`. Your internal trust store will accept it; your browser, which does not trust your internal CA, will not. This is not a bug in the internal CA; it is a reminder that trust is scoped. The signature is universal, but the authority it carries is local to whoever put the signer's root in their trust store.

The practical implication: when you design a system that issues certificates, you are not designing a signing service. You are designing an authorisation system that happens to use signing. The questions that matter are who may request a certificate for which names, what evidence they must provide, how that evidence is checked, and how the decision is logged. The cryptography is the easy part; the policy is the hard part, and the signature cannot enforce a policy it was never told about.

## 中文

憑證上的簽章只回答一個問題：這把私鑰的持有者是否簽過這些位元組？它並不回答更重要的問題：那位簽署者是否有權對這個名稱作出宣稱？這兩個問題之間的落差，正是大多數 PKI 失敗所在。一張為 `www.example.com` 簽發的憑證，由任何金鑰簽署在密碼學上都是有效的；但唯有當驗證者的信任儲存庫含有簽署者的根憑證，且該簽署者被授權為該名稱背書時，這張憑證才有用。

這就是 CA/Browser Forum Baseline Requirements 存在的原因，也是它們如此具體的原因。公開 CA 不只是金鑰持有者；它是經 CA/Browser Forum 審核過的實體（該論壇由瀏覽器廠商主導，而 Apple、微軟等根憑證計畫營運者則各自另行審核），有權對網域名稱（以及 OV、EV 憑證中的組織資訊）作出具約束力的陳述。簽章是機制，授權才是產品。當一個 CA 為它並不控制的網域簽發憑證時，簽章在數學上依然完美——而這張憑證是一宗安全事件。Certificate Transparency 的存在，是為了讓簽發過程*公開可稽核、可被偵測*：日誌是公開且被持續監控的，它們提供納入證明，而誤簽發對任何在觀察的人來說都看得見——不只受影響的網域看得到。授權本身仍是 CA 的政策決策，由 Baseline Requirements 與根憑證計畫負責執行——CT 是偵測與透明機制，而不是授權機制。

一個有用的類比：簽章就像一枚橡皮圖章。任何持有圖章的人都能在文件上蓋印。文件是否具有權威，取決於人們是否認可這枚圖章屬於某個有權簽發該類文件的人。偽造的簽章是密碼學失敗；由合法簽署者作出的未授權簽章則是授權失敗。後者在實務中遠為常見，也遠更難單從憑證本身察覺。

在內部環境中，同樣的原則以不同的規則運作。內部 CA 可以簽發任何其營運者決定要簽發的憑證——包括一張自稱是 `microsoft.com` 的憑證。你的內部信任儲存庫會接受它；你的瀏覽器（它不信任你的內部 CA）則不會。這不是內部 CA 的錯誤，而是提醒你信任是有範圍的。簽章是普世的，但它所承載的權威，只對那些把簽署者根憑證放進信任儲存庫的人有效。

實際的意涵是：當你設計一個簽發憑證的系統時，你不是在設計一個簽章服務，而是在設計一個恰好使用簽章的授權系統。真正重要的問題是：誰可以為哪些名稱申請憑證、必須提供什麼證據、證據如何被查核、決策如何被記錄。密碼學是簡單的部分；政策才是困難的部分，而簽章無法執行一個它從未被告知的政策。

## Key Takeaway

A signature proves who signed, never whether they were allowed to — so certificate security is fundamentally an authorisation and policy problem wearing a cryptography costume.

## Related Concepts
- CA/Browser Forum Baseline Requirements
- Trust store scoping

## Diagram
```mermaid
flowchart TD
    A[Private Key Holder] --> B[Signs Certificate Bytes]
    B --> C[Cryptographically Valid Signature]
    C --> D{Signer Authorized For Name}
    D -->|Yes| E[Trust Store Recognizes Root]
    E --> F[Certificate Usable]
    D -->|No| G[Authorization Failure]
    G --> H[Security Incident]
    F --> I[Trust Established]
```
