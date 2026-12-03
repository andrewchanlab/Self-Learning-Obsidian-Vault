---
title: "2026-12-04 - HSM - Learning Point 121"
tags:
  - learning
  - hsm
created: 2026-12-04
---

# Watching the Vault Breathe: Side Channels in Timing, Power, and Cache

## English

The tamper boundary defends the key material, but it cannot fully hide the fact that computation is happening. Every cryptographic operation takes time, draws power, and touches memory in patterns that depend on the secret. These are side channels, and they are the reason HSM firmware is written with a paranoia that would look absurd in ordinary software.

Timing side channels are the most accessible. If an RSA implementation uses a naive modular exponentiation, the number of multiplications depends on the bits of the private exponent, so the total operation time correlates with the key. A classic countermeasure is Montgomery ladder exponentiation, which performs the same sequence of operations regardless of bit values, combined with blinding: multiply the input by a random value and correct for it afterwards, so the timing varies randomly rather than leaking the key. For elliptic-curve scalar multiplication, the analogous defence is constant-time, complete addition formulas that avoid branching on secret bits. In HSM firmware, 'constant-time' is a formal property that is tested, not an aspiration.

Power analysis is more invasive. Simple power analysis (SPA) reads a single trace and looks for obvious structure — a square-then-multiply pattern visible as a power bump reveals exponent bits. Differential power analysis (DPA) is statistical: collect thousands of traces, hypothesise a key bit, predict the intermediate value, and correlate. Countermeasures include randomising the order of operations, inserting dummy operations, and hardware-level noise generation. The tamper boundary's shielding and internal power regulation make external measurement harder, but a determined attacker with physical access can still probe.

Cache and microarchitectural channels matter mostly for software running inside the vault or for co-tenancy. If two partitions share a cache, one might infer the other's access patterns. HSM designs typically avoid shared caches between tenants, or flush state aggressively at partition boundaries. The general principle is that isolation must extend to microarchitectural state, not just memory addresses.

What should an application developer take from all this? First, that the HSM's constant-time guarantees only cover operations performed inside the boundary — your own code that handles plaintext, or that branches on error codes returned by the HSM, can leak information the vault carefully protected. Second, that the choice of mechanism matters: some modes and padding schemes are more side-channel-friendly than others, and the HSM's documentation will say which are recommended. Third, that side channels are a reminder the boundary is a physical and temporal thing, not a mathematical one — the vault hides the key, but it cannot hide that it is thinking.

## 中文

防篡改邊界保護金鑰材料，但它無法完全隱藏「正在進行運算」這件事。每個密碼操作都耗時、耗電，並以依賴秘密的模式存取記憶體。這些就是側通道（side channel），也是 HSM 韌體寫得比一般軟體偏執得多的原因。

時序側通道最容易接觸。若 RSA 實作採用樸素的模冪運算，乘法的次數取決於私密指數的位元，因此總操作時間與金鑰相關。經典對策是 Montgomery ladder 冪運算，無論位元值為何都執行相同序列的操作，再配合盲化（blinding）：把輸入乘上隨機值，之後再修正，使時間隨機變動而非洩漏金鑰。對橢圓曲線純量乘法，類似的防禦是恆定時間、完備的加法公式，避免依秘密位元分支。在 HSM 韌體中，「恆定時間」是被測試的形式性質，而非願望。

功率分析更具侵入性。簡單功率分析（SPA）讀取單一軌跡，尋找明顯結構——平方後相乘的模式在功率上形成可見的凸起，洩漏指數位元。差分功率分析（DPA）則是統計式的：收集數千條軌跡，假設某個金鑰位元，預測中間值，再做相關性分析。對策包括隨機化運算順序、插入虛擬運算、以及硬體層級的雜訊產生。防篡改邊界的遮蔽與內部電源調節讓外部量測更難，但擁有實體存取權的堅定攻擊者仍可探測。

快取與微架構通道主要對在金庫內執行的軟體、或對共租戶有意義。若兩個分割區共用快取，一方可能推斷另一方的存取模式。HSM 設計通常避免租戶之間共用快取，或在分割區邊界積極清除狀態。一般原則是：隔離必須延伸到微架構狀態，而不只是記憶體位址。

應用開發者該從中學到什麼？第一，HSM 的恆定時間保證只涵蓋邊界內執行的操作——你自己處理明文的程式碼，或依 HSM 回傳錯誤碼分支的程式碼，可能洩漏金庫小心保護的資訊。第二，機制選擇有關係：某些模式與填充方案比其他更側通道友善，HSM 檔案會說明哪些是建議的。第三，側通道提醒我們：邊界是物理與時間的東西，不是數學的東西——金庫藏得住金鑰，卻藏不住它在思考。

## Key Takeaway

The tamper boundary hides the key but not the act of computing, so constant-time code, blinding, and microarchitectural isolation are what keep the vault's thinking from being overheard.

## Related Concepts
- Side-channel attacks
- Constant-time cryptography

## Diagram
```mermaid
flowchart TD
    A[Secret Key Computation] --> B[Timing Variation]
    A --> C[Power Consumption]
    A --> D[Cache Access Patterns]
    B --> E[Timing Attack]
    C --> F[Power Analysis]
    D --> G[Cache Attack]
    E --> H[Key Leak]
    F --> H
    G --> H
```
