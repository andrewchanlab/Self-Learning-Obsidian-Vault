---
title: "2026-11-20 - HSM - Learning Point 79"
tags:
  - learning
  - hsm
created: 2026-11-20
---

# The HSM in the Data Path vs the Control Path: Choosing Where Cryptography Sits

## English

When engineers first add an HSM to a system, the instinct is to put it directly in the request path: every TLS handshake, every database row decryption, every API token validation calls out to the vault. This works, and it is the simplest mental model, but it forces every request to pay the HSM's latency and makes the vault a hard dependency for availability. A more mature architecture distinguishes the data path — the hot, high-volume flow of user traffic — from the control path — the rare, high-consequence operations like key generation, certificate issuance, and root signing. Different operations belong on different paths, and mixing them is the most common source of both performance pain and security weakness.

The data path wants speed and graceful degradation. If the HSM is in the request path for every TLS handshake, a network hiccup to the vault becomes a site-wide outage, and the HSM's throughput ceiling becomes your throughput ceiling. The standard remedy is the envelope pattern: the HSM generates and protects a key-encryption key (KEK), and that KEK wraps short-lived data keys that application servers hold in memory. The HSM is touched only when a data key is created or rotated — minutes or hours apart, not milliseconds. The hot path then uses ordinary symmetric crypto in software, which is fast and, crucially, keeps working (within the lifetime of the cached data key) if the vault goes away.

The control path wants the opposite: ceremony, quorum, and audit. Operations like generating a root CA key, signing a firmware release, or rotating a KEK should be rare, deliberate, and witnessed. They can afford to be slow. Putting them on the same HSM as the hot path is a mistake because it couples two very different risk profiles: a denial-of-service against the busy device can block a once-a-year signing ceremony, and a mistake during a ceremony can take down production traffic. Separating them — often onto separate appliances or separate partitions with separate authentication — lets each be tuned for its own job.

There is a security argument too. The data-path HSM holds many short-lived, relatively low-value keys and is touched constantly by application code, so it has a large attack surface and a high chance of misconfiguration. The control-path HSM holds few, extremely high-value keys and is touched rarely by a small number of people under ceremony. If you merge them, the noisy, frequently-touched surface sits right next to the crown jewels. Keeping them apart means a bug in application code can at worst expose data keys, not the root of trust.

A useful test is to ask, for each cryptographic operation: what happens if this call is slow, and what happens if it fails? If the answer is 'users see errors' or 'the site goes down', it belongs on the data path and should be cached, batched, or moved out of the HSM's direct reach. If the answer is 'we stop and follow a procedure', it belongs on the control path and should be as deliberate and witnessed as possible. Drawing that line explicitly, and documenting which keys live on which side, is what separates an HSM deployment that scales from one that becomes the bottleneck everyone routes around.

## 中文

工程師第一次將 HSM 加入系統時，本能反應係將佢直接擺喺請求路徑：每個 TLS 握手、每次資料庫行解密、每次 API token 驗證都 call 一次 vault。咁做行得通，亦係最簡單嘅心智模型，但佢迫使每個請求都要付 HSM 嘅延遲，並且令 vault 成為可用性嘅硬依賴。更成熟嘅架構會區分「資料路徑」（data path）—— 即係熱門、高流量嘅用戶流量 —— 同「控制路徑」（control path）—— 即係罕見、高後果嘅操作，例如金鑰產生、憑證簽發、根簽署。唔同操作屬於唔同路徑，而將佢哋撈埋一齊，就係效能痛楚同安全弱點最常見嘅來源。

資料路徑想要速度同優雅降級。如果每個 TLS 握手都要經 HSM，去 vault 嘅網絡一有閃失就變成全站故障，而 HSM 嘅吞吐上限就變成你嘅吞吐上限。標準補救係信封模式（envelope pattern）：HSM 產生同保護一把金鑰加密金鑰（KEK），由 KEK 去包裝短期資料金鑰，應用伺服器將資料金鑰揸喺記憶體。HSM 只喺資料金鑰建立或輪換時被觸碰 —— 相隔幾分鐘或幾小時，而唔係幾毫秒。熱路徑之後就用普通軟件對稱加密，快，而且關鍵係：即使 vault 消失，喺快取資料金鑰嘅有效期內都仍然運作。

控制路徑想要嘅啱啱相反：儀式、法定人數、審計。產生根 CA 金鑰、簽署韌體發佈、輪換 KEK 呢類操作應該罕見、審慎、有見證。佢哋負擔得起慢。將佢哋擺喺同熱路徑同一部 HSM 係錯誤，因為咁樣會將兩種截然不同嘅風險特徵綁埋一齊：對繁忙裝置嘅阻斷服務攻擊可以阻塞一年一次嘅簽署儀式，而儀式期間嘅一個錯誤可以拖垮生產流量。分開佢哋 —— 通常用獨立設備或獨立分割區，各有獨立認證 —— 就令每一邊都可以為自己嘅工作調校。

仲有安全上嘅理由。資料路徑 HSM 揸住好多短期、相對低價值嘅金鑰，而且被應用代碼不斷觸碰，所以攻擊面大、設定錯誤機會高。控制路徑 HSM 揸住少量、極高價值嘅金鑰，只喺儀式下由少數人偶爾觸碰。如果你合併佢哋，嘈雜、經常被觸碰嘅表面就正正坐喺王冠珠寶隔籬。分開就意味住應用代碼嘅 bug 最多洩漏資料金鑰，而唔係信任根。

一個有用嘅測試係：對每個密碼學操作問 —— 如果呢個呼叫變慢會點？如果佢失敗會點？如果答案係「用戶見到錯誤」或「網站掛咗」，佢屬於資料路徑，應該被快取、批次處理，或者移出 HSM 嘅直接觸及範圍。如果答案係「我哋停低，跟程序做」，佢屬於控制路徑，應該盡量審慎同有見證。將呢條線明確畫出嚟，並記錄邊啲金鑰住喺邊一邊，就係一個可擴展嘅 HSM 部署同一個「人人繞過佢」嘅瓶頸之間嘅分別。

## Key Takeaway

Put fast, cacheable operations on the data path and rare, witnessed operations on the control path, and never let the crown jewels share an appliance with the hot traffic.

## Related Concepts
- Envelope encryption
- Key-encryption key (KEK)

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Data Path]
    B --> C[Software Crypto with Cached Data Key]
    C --> D{Data Key Valid}
    D -->|Yes| E[Fast Response]
    D -->|No| F[Control Path]
    F --> G[HSM Vault]
    G --> H[KEK Wraps New Data Key]
    H --> C
    F --> I[Rare Ceremonies and Audit]
    I --> G
```
