---
title: "2026-12-15 - Certificate Signing - Learning Point 147"
tags:
  - learning
  - cert-signing
created: 2026-12-15
---

# Certificate Policies and Policy OIDs: How a Signature Carries the Issuer's Rulebook

## English

A signature says a key signed some bytes; it says nothing about the rules the signer followed. That gap is filled by the certificatePolicies extension, which contains one or more policy OIDs — dotted object identifiers, like 2.23.140.1.2.1, that act as labels for a written set of issuance rules. When a CA signs your certificate, it is effectively declaring "this certificate was issued under policy X", and anyone who wants to know what X means can look up the CA's published Certification Practice Statement (CPS), the document describing how it verifies identities, protects its signing key, and handles revocation. The OID is a pointer; the CPS is the content.

RFC 5280 defines the mechanics. Criticality belongs to the extension as a whole, not to an individual policy: RFC 5280 lets the `certificatePolicies` extension itself be marked critical, but a single policy OID carries no critical bit of its own. The pointer to the CPS lives in the `cPSuri` policy qualifier, while the `userNotice` qualifier carries either a `noticeRef` (organisation plus notice number) or an `explicitText` string for human display. Two related extensions sit alongside it rather than inside it: `policyMappings` (`id-ce 33`) for cross-certification and `policyConstraints` (`id-ce 36`) for limiting which policies may be asserted further down a chain. In practice most publicly trusted certificates simply carry the CA/Browser Forum's domain-validated or organisation-validated policy OID, which is why the extension looks identical across thousands of unrelated sites.

Here is the part that surprises people: a verifier is not obliged to accept every policy. An application can be configured with an acceptable-policy set, and if the chain's policies do not intersect it, verification fails with a policy-related error even though every signature checks out. This is the mechanism behind the familiar "certificate policies" or "explicit policy required" errors in OpenSSL. It is also why enterprise and government PKIs can run on the same X.509 plumbing as the public web yet refuse to interoperate: their policies simply do not overlap.

Policy processing is genuinely fiddly, and RFC 5280's algorithm is long because policies must propagate through every intermediate. An intermediate can assert a policy, map one OID to another, or drop policies entirely, and the final effective set is the intersection of what each certificate in the path allows. This is why policy validation bugs have historically been a rich source of security findings: a verifier that mishandles the intersection can accept a certificate issued under a policy it was supposed to reject.

For a student, the practical takeaway is to treat the policy OID as metadata with teeth. Run openssl x509 -in cert.pem -noout -text and look at the Policies line, then trace it back to the CA's CPS. You will learn more about what a signature actually promises from that one document than from any amount of staring at the signature bytes themselves.

## 中文

簽章只說明某把金鑰簽過某些位元組，卻完全沒有交代簽署者遵循了甚麼規則。填補這個空隙的是 certificatePolicies 擴充欄位，內含一或多個政策 OID（物件識別碼，例如 2.23.140.1.2.1），它們就像一組書面簽發規則的標籤。CA 簽發你的憑證時，實際上是在宣告「本憑證依政策 X 簽發」；任何人想知道 X 是甚麼，都可以查閱該 CA 公開的認證實務宣告書（CPS）——一份描述它如何驗證身分、如何保護簽章金鑰、如何處理撤銷的檔案。OID 是指標，CPS 才是內容。

RFC 5280 定義了相關機制。critical 屬於整個擴充，而不是個別政策：RFC 5280 允許 `certificatePolicies` 擴充本身被標記為 critical，但單一政策 OID 並沒有自己的 critical 位元。指向 CPS 的指標位於 `cPSuri` 政策限定項，而 `userNotice` 限定項載有的是 `noticeRef`（組織名稱加告示編號）或供人閱讀的 `explicitText` 字串。另有兩個相關擴充與它並列而非包含在它之內：用於交叉認證的 `policyMappings`（`id-ce 33`），以及用於限制鏈上更下游可主張哪些政策的 `policyConstraints`（`id-ce 36`）。實務上，大多數公開信任的憑證只帶 CA/Browser Forum 的網域驗證或組織驗證政策 OID，這正是為何數以千計互不相干的網站，其擴充欄位看起來一模一樣。

令人意外的是：驗證者並無義務接受所有政策。應用程式可以設定一組可接受政策，若憑證鏈的政策與之沒有交集，驗證就會以政策相關錯誤失敗，即使所有簽章都正確無誤。這正是 OpenSSL 中常見的「certificate policies」或「explicit policy required」錯誤的來源。這也解釋了為何企業與政府 PKI 可以沿用與公開網路相同的 X.509 管道，卻拒絕互通：它們的政策根本沒有重疊。

政策處理相當繁複，RFC 5280 的演演算法之所以冗長，是因為政策必須在每一層中繼憑證中傳遞。中繼 CA 可以主張某項政策、把一個 OID 對映成另一個，或完全捨棄政策，而最終生效的政策集合，是路徑上每張憑證所允許者的交集。這正是政策驗證的漏洞歷來是安全研究溫床的原因：處理交集出錯的驗證者，可能接受一張本應被拒絕的政策所簽發的憑證。

對學生而言，實用的要點是把政策 OID 視為「有牙齒」的中繼資料。執行 openssl x509 -in cert.pem -noout -text，檢視 Policies 那一行，再追溯至 CA 的 CPS。從那一份檔案學到的「簽章究竟承諾了甚麼」，遠比盯著簽章位元組本身要多。

## Key Takeaway

A certificate's policy OID is a pointer to the issuer's written rulebook, and verifiers can reject a perfectly valid signature simply because the policies do not overlap.

## Related Concepts
- Certification Practice Statement
- RFC 5280 policy processing

## Diagram
```mermaid
flowchart TD
    A[Certificate Signature] --> B[Certificate Policies Extension]
    B --> C[Policy OID Label]
    C --> D[CA Certification Practice Statement]
    B --> E[Critical Flag and User Notice]
    B --> F[Policy Mappings and Constraints]
    A --> G[Verifier Acceptable Policy Set]
    G --> H[Policy Intersection Check]
    C --> H
    H --> I[Verify or Policy Error]
```
