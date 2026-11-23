---
title: "2026-11-21 - Certificate Signing - Learning Point 77"
tags:
  - learning
  - cert-signing
created: 2026-11-21
---

# Delegated Signing: Intermediate CAs, Sub-CAs, and the Blast Radius of a Signed Signer

## English

When a root CA signs an intermediate CA certificate, it is not just signing a name-to-key binding; it is delegating the authority to sign further certificates. This is a powerful and dangerous act. The intermediate's certificate typically carries a basicConstraints extension with CA:TRUE and a pathLenConstraint field that limits how many further CA certificates may appear beneath it. If pathLenConstraint is 0, the intermediate may sign end-entity certificates but not further CAs. If it is absent, the intermediate may chain indefinitely. The root's signature on the intermediate is effectively a promise: 'I vouch that this key will only be used within these constraints.' If those constraints are wrong or missing, the root has handed out a blank cheque.

This is why the compromise of an intermediate CA is treated so seriously. An attacker holding an intermediate's private key can mint certificates for any domain the intermediate is permitted to cover, and those certificates will chain up to a trusted root and verify perfectly. The root's signature on the intermediate is still valid; nothing about the math is broken. The only remedy is revocation of the intermediate, which is slow and imperfect because revocation checking is unreliable in practice. This asymmetry — signing an intermediate is cheap, un-signing it is expensive — is the core risk of delegated signing.

Enterprises often run their own sub-CAs beneath a public or private root for exactly this reason: it lets them issue many certificates without exposing the root key. The sub-CA's key sits on a server that issues certificates automatically, while the root key stays offline in an HSM. The security property is compartmentalisation: a compromise of the issuing sub-CA does not compromise the root. But the trade-off is that the sub-CA becomes a high-value target, and its constraints must be tight. Name constraints (permitted and excluded subtrees) can restrict a sub-CA to specific DNS suffixes, which limits the damage if it is compromised. Without name constraints, a sub-CA can sign for anything.

A practical consequence is that when you audit a certificate chain, you should look not only at the leaf but at every CA certificate in the path. Does each intermediate have CA:TRUE? Does it have a pathLenConstraint appropriate to its role? Does it have name constraints if it is meant to be scoped? Is its own signature algorithm still acceptable? A chain can verify end-to-end while containing an intermediate that is over-privileged or signed with a deprecated algorithm. Verification tools check the math and the basic constraints; they do not check whether the delegation was wise. That judgement is yours.

## 中文

當根 CA 簽署一張中繼 CA 憑證時，它不只是簽署一個名稱到金鑰的繫結，而是在授予進一步簽署憑證的許可權。這是一個強大而危險的行為。中繼憑證通常帶有 basicConstraints 擴充套件，其中 CA:TRUE 與 pathLenConstraint 欄位限制了它之下可以再出現多少張 CA 憑證。如果 pathLenConstraint 為 0，該中繼可以簽署終端實體憑證，但不可以再簽署 CA。如果該欄位不存在，中繼可以無限延伸鏈。根對中繼的簽章實際上是一項承諾：「我保證這把金鑰只會在這些約束之內使用。」如果那些約束錯誤或缺失，根就等於發出了一張空白支票。

這就是為何中繼 CA 被入侵會被如此嚴肅對待。持有中繼私鑰的攻擊者可以為該中繼被允許覆蓋的任何網域鑄造憑證，而那些憑證會鏈上一個受信任的根並完美驗證透過。根對中繼的簽章仍然有效；數學上沒有任何東西被破壞。唯一的補救是撤銷該中繼，而這既緩慢又不完美，因為現實中撤銷檢查並不可靠。這種不對稱——簽署一張中繼很便宜，取消它卻很昂貴——就是委託簽署的核心風險。

企業常常在公開或私人根之下執行自己的子 CA，正是因為這個原因：它讓企業可以簽發大量憑證而不暴露根金鑰。子 CA 的金鑰放在自動簽發憑證的伺服器上，而根金鑰則離線存放在 HSM 中。安全屬性是區隔化：入侵簽發子 CA 不會入侵根。但取捨是子 CA 成為高價值目標，其約束必須收緊。名稱約束（permitted 與 excluded subtrees）可以將子 CA 限制在特定 DNS 字尾，從而在被入侵時限制損害範圍。沒有名稱約束，子 CA 可以為任何東西簽署。

一個實際後果是：當你審核憑證鏈時，你不應只看葉憑證，而應看路徑中每一張 CA 憑證。每個中繼都有 CA:TRUE 嗎？它有適合其角色的 pathLenConstraint 嗎？如果它本應被限定範圍，它有名稱約束嗎？它自己的簽章演演算法仍然可接受嗎？一條鏈可以端到端驗證透過，卻包含一張許可權過大或用已棄用演演算法簽署的中繼。驗證工具檢查數學與基本約束；它們不檢查這次委託是否明智。那個判斷是你的。

## Key Takeaway

Signing an intermediate CA is delegating the power to sign — so the constraints on that delegation (CA:TRUE, path length, name constraints) matter as much as the signature itself.

## Related Concepts
- basicConstraints and pathLenConstraint
- Name constraints

## Diagram
```mermaid
flowchart TD
    R[Root CA Offline HSM] -->|signs| I[Intermediate CA CA TRUE]
    I -->|pathLen 0| E[End Entity Certificates]
    I -->|pathLen absent| S[Further Sub CAs]
    S -->|issues| E2[More End Entity Certificates]
    C[Compromised Intermediate Key] -->|mints| F[Forged Certificates]
    F -->|chains to| R
    I -->|revocation needed| V[Revocation Slow and Unreliable]
```
