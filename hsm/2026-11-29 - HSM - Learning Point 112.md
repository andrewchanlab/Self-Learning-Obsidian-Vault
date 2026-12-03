---
title: "2026-11-29 - HSM - Learning Point 112"
tags:
  - learning
  - hsm
created: 2026-11-29
---

# The HSM as a Long-Term Liability: Why Cryptographic Agility Starts at the Vault

## English

An HSM is typically bought to last a decade, sometimes longer. The keys inside it may need to remain valid for twenty years — a root CA certificate, a notarised document signature, a long-lived code-signing identity. But the algorithms protecting those keys change on a much faster cycle. RSA-2048 was a safe default for years and is now being retired in many contexts. SHA-1 signatures are dead. Elliptic curves once considered strong are now avoided. The uncomfortable truth is that a device you bought in 2015 and intend to run until 2030 will live through at least one, probably two, algorithm transitions, and it cannot be upgraded by downloading a new library.

This creates a specific architectural problem. Suppose your HSM supports RSA and ECDSA but not the newer post-quantum signature scheme your organisation now wants to adopt. You cannot simply add a software module, because the whole point of the vault is that the key never leaves the tamper boundary. Your options are constrained: keep the old key in the old HSM for legacy verification, introduce a new HSM that supports the new algorithm, and run both in parallel for as long as the old signatures must remain verifiable. That overlap period is the expensive part, and it is measured in years, not months.

The practical response is cryptographic agility, which means designing so that the algorithm is a parameter rather than a hard-coded decision. In HSM terms this shows up in several places. Keys should carry explicit algorithm and usage attributes so that you can see at a glance what each one is for. Applications should not hard-code a single mechanism identifier; they should consult the device's capability list and the key's attributes before deciding how to proceed. Certificate hierarchies should be structured so that a new root can be introduced without invalidating everything beneath the old one overnight. And the key inventory should record, for every key, not just what it is but when it must stop being used and what will replace it.

The deeper lesson is that the HSM is not a neutral piece of infrastructure that quietly does what it is told. It is a long-lived constraint that shapes which algorithms you can adopt and how quickly. Choosing an HSM is partly a bet about the next fifteen years of cryptography, and the safest bet is one that keeps your options open: a device with a broad and updatable mechanism set, a vendor with a credible path to new algorithms, and an architecture where replacing the vault is a planned migration rather than an emergency.

## 中文

一臺 HSM 通常買來要用十年，有時更久。裡面的金鑰可能需要保持有效二十年——一條根 CA 憑證、一個公證過的檔案簽名、一個長壽的程式碼簽署身分。但保護這些金鑰的演演算法，汰換週期卻快得多。RSA-2048 曾是多年來安全的預設值，如今在許多場景正被淘汰。SHA-1 簽名已經死了。曾被視為夠強的橢圓曲線，現在也被避開。令人不安的事實是：一臺你在 2015 年買、打算用到 2030 年的裝置，將會經歷至少一次、很可能兩次的演演算法遷移，而它並不是下載一個新函式庫就能升級的。

這造成一個很具體的架構問題。假設你的 HSM 支援 RSA 與 ECDSA，卻不支援組織現在想採用的較新後量子簽名方案。你不能單純加一個軟體模組，因為保險庫的全部意義就在於金鑰永不離開防篡改邊界。你的選項受到限制：把舊金鑰留在舊 HSM 裡以供舊簽名驗證、引入一臺支援新演演算法的新 HSM，然後在舊簽名仍需可驗證的期間內，兩者並行運作。那段重疊期就是昂貴的部分，而它是以年、而非月來計算的。

實務上的應對方式是密碼學敏捷性，意思是把演演算法設計成一個引數，而不是一個寫死的決定。以 HSM 的語言來說，這會出現在幾個地方。金鑰應該帶有明確的演演算法與用途屬性，讓你一眼看出每一條是做什麼的。應用程式不應寫死單一機制識別碼；它們應該先查詢裝置的能力清單與金鑰屬性，再決定怎麼做。憑證階層應該設計成可以引入新的根，而不必一夜之間令舊根之下的一切失效。而金鑰清冊應該為每一條金鑰記錄的不只是它是什麼，還有它何時必須停用、以及將由什麼取代。

更深的教訓是：HSM 不是一件中性、安靜聽話的基礎設施。它是一個長壽的約束，塑造你可以採用哪些演演算法、以及能多快採用。選擇 HSM 有一部分是在對未來十五年的密碼學下注，而最安全的注，是讓你的選項保持開放的那一種：一臺機制集寬廣且可更新的裝置、一個對新演演算法有可信路線圖的廠商，以及一個把更換保險庫視為計劃性遷移、而非緊急事故的架構。

## Key Takeaway

Because HSMs outlive algorithms, cryptographic agility must be designed into the vault, the keys, and the applications from day one.

## Related Concepts
- Cryptographic agility
- Post-quantum migration

## Diagram
```mermaid
flowchart TD
    A[HSM purchased long term] --> B[Keys must stay valid for decades]
    B --> C[Algorithms change faster than device life]
    C --> D[New algorithm not supported in old HSM]
    D --> E[Key cannot leave tamper boundary]
    E --> F[Keep old HSM for legacy verification]
    E --> G[Introduce new HSM for new algorithm]
    F --> H[Run both in parallel for years]
    G --> H
```
