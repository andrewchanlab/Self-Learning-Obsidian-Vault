---
title: "2026-12-02 - Encryption & Decryption - Learning Point 110"
tags:
  - learning
  - encryption
created: 2026-12-02
---

# Threat Modeling Before You Encrypt Anything

## English

The single most common cryptographic mistake is encrypting without asking what you are defending against. A threat model is a structured description of who might attack you, what they want, what capabilities they have, and what you are willing to spend to stop them. Without one, you cannot tell whether a design is adequate, overkill, or theater.

Start with the adversary. Is it a curious coworker with filesystem access? A stolen laptop? A cloud provider that hosts your database? A nation-state with the ability to compel the provider? A passive network observer? Each of these implies different capabilities. A stolen laptop means encryption at rest with keys not stored alongside the data. A malicious cloud provider means the keys must not be visible to the provider at all — which usually pushes you toward client-side encryption or hardware-backed key custody. A passive observer means transport encryption is enough; an active one means you also need authentication.

Next, ask what the adversary wants. Confidentiality of specific records? The ability to modify data undetected? The ability to correlate users over time? These map to different cryptographic properties: encryption for confidentiality, MACs or AEAD for integrity, padding or traffic shaping for metadata protection. Encrypting a database but leaving a plaintext index that reveals which rows exist is a common mismatch between the threat and the defense.

Then consider the cost side. Encryption has real operational costs: key management, rotation, latency, the risk of losing data because a key is lost, and the difficulty of searching or debugging encrypted data. A threat model helps you decide where encryption is worth the cost and where it is not — for example, encrypting a public configuration file buys you nothing, while encrypting a backup that leaves your premises is almost always worth it.

Finally, write the threat model down. A threat model that lives only in someone's head cannot be reviewed, cannot be revisited when the system changes, and cannot be handed to the next engineer. The document is the artifact; the encryption follows from it.

## 中文

最常見的密碼學錯誤，就是在加密之前沒有先問自己在防禦什麼。威脅模型（threat model）是對以下事項的結構化描述：誰可能攻擊你、他們想要什麼、他們具備什麼能力，以及你願意花多少代價去阻止他們。沒有威脅模型，你無法判斷一個設計是恰當、過度，還是做戲。

先從對手開始。是能存取檔案系統的好奇同事？是被偷的筆記型電腦？是代管你資料庫的雲端供應商？是能強迫供應商配合的國家級對手？是被動的網路觀察者？每一種都意味著不同的能力。被偷的筆記型電腦意味著靜態加密，且密鑰不與資料放在一起。惡意的雲端供應商意味著密鑰絕不能讓供應商看到——這通常把你推向用戶端加密或硬體支援的密鑰保管。被動觀察者意味著傳輸加密就夠了；主動的觀察者則意味著你還需要認證。

接著問對手想要什麼。是特定紀錄的機密性？是能在不被察覺的情況下修改資料？是能隨時間關聯使用者？這些對應到不同的密碼學性質：加密對應機密性，MAC 或 AEAD 對應完整性，填充或流量整形對應中繼資料保護。把資料庫加密卻留下一個揭露哪些列存在的明文索引，就是威脅與防禦之間的常見錯配。

然後考慮成本面。加密有真實的營運成本：密鑰管理、輪替、延遲、因密鑰遺失而丟失資料的風險，以及搜尋或除錯加密資料的困難。威脅模型幫助你決定哪些地方值得付這個成本、哪些地方不值得——例如，加密一個公開的設定檔毫無收益，而加密一個會離開你場所的備份則幾乎總是值得。

最後，把威脅模型寫下來。只存在某人腦中的威脅模型無法被審閱，無法在系統改變時重新檢視，也無法交接給下一位工程師。文件才是產出物；加密是從它推導出來的。

## Key Takeaway

Encryption without a written threat model is guessing — decide who you are defending against and what they want before choosing any algorithm.

## Related Concepts
- Encryption in the Real World: Threat Models, Compliance, and the Cost of Getting It Wrong
- The Adversary's Playbook: What Attackers Actually Try Before Touching the Math

## Diagram
```mermaid
flowchart TD
    A[Start Threat Model] --> B[Identify Adversary]
    B --> C[Adversary Capabilities]
    C --> D[Adversary Goals]
    D --> E[Map To Crypto Properties]
    E --> F[Estimate Operational Cost]
    F --> G[Decide Encrypt Or Not]
    G --> H[Design Adequate Defense]
```
