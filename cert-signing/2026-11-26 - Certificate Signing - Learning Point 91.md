---
title: "2026-11-26 - Certificate Signing - Learning Point 91"
tags:
  - learning
  - cert-signing
created: 2026-11-26
---

# Signing the Wrong Thing: How a Correct Signature Can Certify a Lie

## English

A signature proves that whoever holds a particular private key agreed to a particular set of bytes. It does not prove that those bytes are true. If a CA signs a certificate binding the name www.example.com to a key that an attacker controls, the resulting signature is mathematically flawless — and completely wrong. This is the distinction between cryptographic integrity and semantic correctness, and it is the single most important thing to understand about what a certificate signature can and cannot promise.

Several real attack classes exploit exactly this gap. Mis-issuance is the simplest: a CA is tricked, by a flawed domain-validation process or by social engineering, into signing a certificate for a domain the requester does not control. The signature is genuine; the binding is false. Subordinate CA abuse is a variant: a legitimate intermediate CA is compromised, and the attacker uses its signing authority to mint leaf certificates for any name. Again, every signature verifies. Name-constraint violations are a third: an intermediate certificate carries a nameConstraints extension saying it may only sign for .internal.example, but a buggy or malicious CA ignores that constraint and signs for a public domain anyway. The signature is valid; the policy it was supposed to respect was not.

This is why the modern PKI has so many non-cryptographic safeguards layered around signing. Certificate Transparency (CT) logs make most publicly trusted TLS server certificates visible to everyone — those issued after the CT policy took effect and covered by Chrome's and Apple's SCT requirements — so a mis-issued certificate for your domain can usually be detected by monitoring the logs even though its signature is perfectly valid. CAA (Certification Authority Authorization) DNS records let a domain owner declare which CAs are allowed to issue for that name, giving CAs a chance to refuse before they sign. Baseline Requirements impose validation procedures that a CA must follow before signing. None of these are cryptographic; all of them exist because the signature alone cannot tell you whether the CA did its job.

A useful way to think about it: a signature is like a notary's stamp. The notary's stamp proves that a notary witnessed the document being signed. It does not prove that the document's contents are accurate, that the signer had the right to sign, or that the notary was not bribed. Certificates work the same way. The signature is a statement by the CA — 'I, the holder of this signing key, assert that this name belongs to this public key' — and the trustworthiness of that statement depends entirely on the CA's diligence, honesty, and operational security, none of which the signature itself can attest to.

For engineers, the practical lesson is to stop treating 'the certificate verifies' as equivalent to 'the certificate is trustworthy for this purpose'. Verification answers a narrow question about bytes and keys. Trustworthiness answers a broader question about who signed, under what policy, with what oversight, and whether anything has happened since. When you design systems that rely on certificates, ask both questions separately. When something goes wrong, ask which of the two actually failed — because the remediation is completely different.

## 中文

簽名證明嘅係：持有某條私鑰嘅人，同意咗某一組位元組。佢唔證明嗰組位元組係真嘅。如果一個 CA 簽發一張憑證，將 www.example.com 呢個名綁定到攻擊者控制嘅一條金鑰，出嚟嘅簽名喺數學上完美無瑕——同時完全錯誤。呢個就係密碼學完整性同語意正確性之間嘅分別，亦係理解憑證簽名能夠同唔能夠承諾啲乜嘅最重要一點。

有幾類真實攻擊正正利用呢個缺口。錯誤簽發（mis-issuance）最簡單：CA 因為有缺陷嘅網域驗證流程或者社交工程而被騙，為一個申請人根本唔控制嘅網域簽發憑證。簽名係真嘅；綁定係假嘅。中繼 CA 濫用係另一個變體：一個合法嘅中繼 CA 被入侵，攻擊者就用佢嘅簽署權限為任何名字鑄造 leaf 憑證。同樣，每一個簽名都驗證通過。違反 name constraint 係第三種：一張中繼憑證帶有 nameConstraints 擴展，講明佢只可以為 .internal.example 簽發，但有 bug 或者惡意嘅 CA 照樣為公開網域簽發。簽名有效；佢本應遵守嘅政策就冇遵守到。

呢個就係點解現代 PKI 喺簽署周圍加咗咁多非密碼學嘅防護。憑證透明度（Certificate Transparency，CT）日誌令大部分公開信任嘅 TLS 伺服器憑證（喺 CT 政策生效之後簽發、又受 Chrome／Apple SCT 要求涵蓋嘅嗰批）都對所有人可見，所以就算一張為你網域錯誤簽發嘅憑證簽名完美有效，都可以透過監察日誌偵測到。CAA（Certification Authority Authorization）DNS 記錄讓網域擁有人聲明邊啲 CA 有權為嗰個名簽發，令 CA 有機會喺簽署之前拒絕。Baseline Requirements 規定 CA 喺簽署之前必須遵循嘅驗證程序。呢啲全部唔係密碼學嘅；佢哋存在嘅原因，正正係因為簽名本身講唔出 CA 有冇做好佢份工。

一個好用嘅思考方式：簽名就好似公證人嘅印章。公證人嘅印章證明有個公證人見證咗文件被簽署。佢唔證明文件內容準確、唔證明簽署人有權簽署、亦唔證明公證人冇被收買。憑證都係咁運作。簽名係 CA 嘅一個聲明——「我，呢條簽署金鑰嘅持有人，主張呢個名字屬於呢條公鑰」——而呢個聲明有幾可信，完全取決於 CA 嘅勤勉、誠實同營運安全，呢啲嘢簽名本身都證明唔到。

對工程師嚟講，實際嘅教訓係：唔好再將「憑證驗證通過」等同於「憑證喺呢個用途上可信」。驗證只係回答一條關於位元組同金鑰嘅狹窄問題。可信度就回答一條更闊嘅問題：邊個簽、根據咩政策、有咩監管、之後有冇發生過咩事。當你設計依賴憑證嘅系統，要分開問呢兩條問題。當出咗事，要問清楚究竟係邊一方失敗——因為補救方法完全唔同。

## Key Takeaway

A valid signature only proves the CA's key approved these bytes; whether the name-to-key binding is actually true depends on CA diligence and policy, which the signature cannot certify.

## Related Concepts
- Mis-issuance
- Certificate Transparency

## Diagram
```mermaid
flowchart TD
    A[Attacker requests cert for domain] --> B[CA validates weakly or is tricked]
    B --> C[CA signs certificate binding name to attacker key]
    C --> D[Signature verifies perfectly]
    D --> E[Cryptographic integrity holds]
    E --> F[Semantic binding is false]
    F --> G[Mis-issuance attack succeeds]
    G --> H[CT logs CAA and audits detect]
    H --> I[Non cryptographic safeguards respond]
```
