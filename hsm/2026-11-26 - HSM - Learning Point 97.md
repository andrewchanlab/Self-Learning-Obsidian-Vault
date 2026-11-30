---
title: "2026-11-26 - HSM - Learning Point 97"
tags:
  - learning
  - hsm
created: 2026-11-26
---

# The HSM as a Key-Derivation Engine: HKDF, KDFs, and Deriving Many Keys From One

## English

An HSM does not have to store every key it uses. Often it stores one long-lived root key and derives others from it on demand, using a key derivation function (KDF) — a deterministic algorithm that takes a secret and some context (a label, a salt, an identifier) and produces a new key. HKDF (HMAC-based Key Derivation Function, defined in RFC 5869) is the de-facto standard: it extracts entropy from the input, then expands it into the number of output bytes you need — up to the RFC's limit of 255 × HashLen (8160 bytes with SHA-256). The derived keys are not stored; they are recomputed each time, inside the boundary, from the root.

This changes the HSM's storage and management profile dramatically. Instead of provisioning a thousand keys for a thousand tenants, you provision one root key and derive a per-tenant key using the tenant identifier as context. The root never leaves the vault; the derived keys exist only transiently in memory during an operation (in a pure derive-on-demand design; in practice most designs cache them for the life of a session, as described below). Revocation becomes a matter of policy — stop deriving for that tenant — rather than a matter of deleting material. Rotation of the root is a single event that cascades to every derived key, which is either a blessing (one ceremony rotates everything) or a curse (everything breaks at once) depending on how you stage it.

The security argument is that compromise of a derived key does not compromise the root, provided the KDF is sound and the context is unique. That last clause matters: if two tenants share a context string, they get the same derived key. Context must be unambiguous — length-prefixed, domain-separated, and never attacker-controlled. A common mistake is to derive a key from a user-supplied identifier without separating fields, so that tenant 'a' with id 'bc' and tenant 'ab' with id 'c' collide. The HSM will happily derive whatever you ask; the correctness of the context is your responsibility.

There is a deeper architectural benefit: derived keys can be scoped tightly. A key derived for 'encrypt database column X for tenant Y, valid until date Z' carries its constraints in its context. If the derivation is logged, you have a provenance trail: this ciphertext was produced by a key derived from root R with context C at time T. That is far more auditable than a flat key store where every key looks the same. The HSM becomes a factory rather than a warehouse.

The trade-off is that derivation is a computation, and computations cost cycles. If every operation re-derives a key, you pay for the KDF on every call. Most designs cache derived keys in volatile memory inside the boundary for the duration of a session, then discard them. The cache is the thing to reason about: it must be cleared on session close, it must not leak across sessions, and it must not be swapped to disk. In practice, the HSM's memory protection is what makes this safe — and it is why 'derive on demand' is a hardware feature, not just an algorithm.

## 中文

HSM 不必儲存它使用的每一個金鑰。它往往儲存一個長期根金鑰，並按需從它派生其他金鑰，所用的工具是金鑰派生函式（KDF）——一個確定性演算法，接受一個秘密與一些上下文（標籤、鹽、識別碼），並產生一個新金鑰。HKDF（基於 HMAC 的金鑰派生函式，定義於 RFC 5869）是事實上的標準：它先從輸入中提取熵，再擴充出所需的輸出位元組——上限為 RFC 規定的 255 × HashLen（以 SHA-256 計為 8160 bytes）。派生出的金鑰不被儲存；它們每次都在邊界內從根重新計算。

這大幅改變 HSM 的儲存與管理面貌。與其為一千個租戶 provision 一千個金鑰，你 provision 一個根金鑰，並以租戶識別碼作為上下文派生每個租戶的金鑰。根永不離開保險庫；派生出的金鑰只在操作期間短暫存在於記憶體（在純按需派生的設計中如此；實務上多數設計會在整個會話期間快取，見下文）。撤銷變成政策問題——停止為該租戶派生——而不是刪除材料的問題。根的輪換是單一事件，會級聯到每個派生金鑰，這視乎你如何分階段，可以是祝福（一次儀式輪換一切），也可以是詛咒（一切同時斷掉）。

安全論證是：只要 KDF 健全且上下文唯一，派生金鑰被攻陷並不會攻陷根。最後一句很重要：如果兩個租戶共用同一個上下文字串，它們會得到同一個派生金鑰。上下文必須無歧義——加長度前綴、做域分隔、永不接受攻擊者控制。常見錯誤是從使用者提供的識別碼派生金鑰而不分隔欄位，以致租戶「a」配 id「bc」與租戶「ab」配 id「c」碰撞。HSM 會樂意派生你所要求的任何東西；上下文的正確性是你的責任。

還有一個更深的架構好處：派生金鑰可以被緊緊界定。為「為租戶 Y 加密資料庫欄 X，有效至日期 Z」而派生的金鑰，把其約束帶在上下文裡。如果派生被記錄，你就有一條溯源軌跡：這段密文是由根 R 以上下文 C 在時間 T 派生出的金鑰所產生。這比一個扁平的金鑰庫——每個金鑰看起來都一樣——可審計得多。HSM 變成工廠，而不是倉庫。

取捨在於派生是一種計算，而計算消耗週期。如果每次操作都重新派生金鑰，你每次呼叫都要付 KDF 的代價。多數設計會在邊界內的揮發性記憶體中，於會話期間快取派生金鑰，然後丟棄。這個快取才是要推理的東西：它必須在會話關閉時清除，不得跨會話洩漏，不得被置換（swap）到磁碟。實務上，HSM 的記憶體保護正是令這安全的原因——也是為何「按需派生」是一項硬體功能，而不只是一條演算法。

## Key Takeaway

Deriving many keys from one root inside the HSM turns the vault into a key factory, but only if the derivation context is unambiguous and the in-boundary cache is handled carefully.

## Related Concepts
- HKDF (RFC 5869)
- Domain separation

## Diagram
```mermaid
flowchart TD
    A[Root Key In HSM] --> B[Context Label Salt ID]
    B --> C[KDF HKDF]
    A --> C
    C --> D[Derived Key In Memory]
    D --> E[Crypto Operation]
    E --> F[Discard Derived Key]
    C --> G[Recompute On Demand]
    G --> D
```
