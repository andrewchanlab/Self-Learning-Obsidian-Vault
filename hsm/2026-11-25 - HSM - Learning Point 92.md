---
title: "2026-11-25 - HSM - Learning Point 92"
tags:
  - learning
  - hsm
created: 2026-11-25
---

# The HSM as a Multi-Party Computation Partner: Split Knowledge Without Splitting the Key

## English

A common misconception is that when two or three people must cooperate to use a key, the key itself must be split into fragments that each person holds. In practice, most HSMs solve the problem differently: the key exists whole only inside the tamper boundary, and the humans hold credentials rather than key material. The HSM enforces a policy that says, in effect, 'this key may only be used when two of these three named identities have authenticated on this token or appliance.' The key never leaves the vault, and no single custodian ever possesses a piece of it. This is why the phrase 'split knowledge' is subtly misleading — what is actually split is authority, not the secret.

The mechanism behind this is usually a combination of role-based access control and quorum enforcement over distinct authenticated users on the token or appliance. In PKCS#11 terms, note that `C_Login` logs a user in **for the token**, and that login state applies to *all* sessions of that application on that token — it is explicitly not per-session. A second `C_Login` with a different user does not add a second quorum vote: it returns `CKR_USER_ALREADY_LOGGED_IN` or `CKR_USER_ANOTHER_ALREADY_LOGGED_IN`. The multi-user quorum mechanism is `C_LoginUser` (PKCS#11 v3.0+), a different API. In vendor terms, AWS CloudHSM calls this **quorum authentication** (three crypto officers, a quorum of two, each logging in with distinct credentials), while Thales Luna's native `MofNSS` feature is M-of-N **key splitting** used for key custody — a different mechanism from quorum authentication. The important architectural point is that the enforcement lives inside the boundary. If the check were performed by the client software, an attacker who controlled the client could simply skip it. Because the HSM is the one refusing, the guarantee holds even if the calling application is compromised.

Contrast this with classic secret sharing (Shamir or XOR-based), where the key is mathematically divided into shares and reassembled at the moment of use. Shamir splitting is genuinely useful — for example when you must move a key into a new HSM, or when a backup needs to be recoverable by a quorum. But for day-to-day use, splitting the key and reassembling it in software means the whole key briefly exists in memory outside the vault, which is exactly what the HSM was bought to prevent. Modern designs therefore reserve secret sharing for export and recovery ceremonies, and use quorum authentication for ordinary operations.

A useful analogy is a bank vault with two locks and two managers. The money is not cut in half; the vault is simply designed so that both locks must turn. Each manager holds a different key to a different lock, and neither can open the vault alone. The HSM is the vault, the credentials are the lock keys, and the policy is the rule that says 'both locks or nothing.' The money — the cryptographic key — stays whole and untouched inside.

One practical consequence: quorum policies must be designed carefully around availability. If a two-of-three policy is enforced and two custodians are unreachable during an incident, the HSM will refuse to sign, and no amount of escalation will change its mind. Good operational design pairs a strict quorum for high-value keys with a documented break-glass procedure — typically a separate, tightly audited path involving additional custodians — so that the security control does not silently become an outage.

## 中文

一個常見的誤解是：當兩三個人必須合作才能使用某條金鑰時，金鑰本身必須被切成碎片，由每人各持一份。實務上，大多數 HSM 用另一種方式解決這個問題：金鑰只以完整形態存在於防篡改邊界之內，人手上持有的是憑證，而不是金鑰材料。HSM 執行一項政策，效果上等於「只有當這三個具名身分中的兩個已在同一個 token／裝置上完成認證，才可使用這條金鑰」。金鑰從不離開金庫，任何單一保管人都不曾持有它的一部分。這就是為何「分割知識」（split knowledge）這個說法其實有點誤導——真正被分割的是許可權，而不是秘密。

背後的機制通常是角色為本的存取控制，加上對 token／裝置上「不同已認證使用者」的法定人數強制執行。用 PKCS#11 的術語來說，要注意 `C_Login` 是替 **token** 登入，而登入狀態會套用到該應用在該 token 上的*所有*工作階段——它明確地不是以工作階段為單位。用另一個使用者再呼叫一次 `C_Login` 並不會多投一票法定人數：它會回傳 `CKR_USER_ALREADY_LOGGED_IN` 或 `CKR_USER_ANOTHER_ALREADY_LOGGED_IN`。多使用者的法定人數機制是 `C_LoginUser`（PKCS#11 v3.0 以上），那是另一支 API。在廠商的用語裡，AWS CloudHSM 稱之為 **quorum authentication**（三位 crypto officer，法定人數為二，各自以不同憑證登入），而 Thales Luna 的原生功能 `MofNSS` 是用於金鑰保管的 M-of-N **金鑰分割**——那是與法定人數認證不同的機制。關鍵的架構重點是：檢查發生在邊界之內。如果檢查由客戶端軟體執行，控制客戶端的攻擊者大可跳過它。正因為拒絕的是 HSM 本身，即使呼叫的應用程式被攻陷，保證依然成立。

對比經典的秘密分享（Shamir 或 XOR 為本），那裡金鑰在數學上被分成若干份額，並在使用一刻重新組合。Shamir 分割確實有用——例如當你必須把金鑰搬進新的 HSM，或備份需要由一群保管人共同恢復時。但就日常使用而言，把金鑰切開再在軟體中重組，意味著整條金鑰會短暫存在於金庫以外的記憶體中，而這正是購置 HSM 所要防止的事。因此現代設計把秘密分享保留給匯出與恢復儀式，日常操作則採用法定人數認證。

一個有用的比喻是設有兩把鎖、兩位經理的銀行金庫。鈔票並沒有被切成兩半；金庫只是設計成必須轉動兩把鎖。每位經理各持一把不同鎖的鑰匙，誰也無法獨自開啟金庫。HSM 就是金庫，憑證就是鎖匙，政策就是「兩鎖齊開，否則免談」的規則。鈔票——即密碼金鑰——完整無缺地留在裡面。

一個實際後果是：法定人數政策必須小心設計，兼顧可用性。若強制執行三取二政策，而在事故期間有兩位保管人聯絡不上，HSM 會拒絕簽署，任何升級處理都改變不了它的決定。良好的營運設計會為高價值金鑰配以嚴格法定人數，同時備有明文記錄的緊急破窗程式——通常是一條涉及額外保管人、受到嚴密審計的獨立路徑——以免安全控制無聲地變成停機事故。

## Key Takeaway

Quorum control in an HSM splits authority rather than the key, so the secret stays whole inside the boundary while humans supply the missing approvals.

## Related Concepts
- Secret sharing
- Role-based access control

## Diagram
```mermaid
flowchart TD
    A[Custodian One Credential] --> C[HSM Token]
    B[Custodian Two Credential] --> C[HSM Token]
    D[Custodian Three Credential] --> C[HSM Token]
    C --> E{Quorum Policy Check}
    E -->|Met| F[Key Used Inside Boundary]
    E -->|Not Met| G[Operation Refused]
    F --> H[Key Never Leaves HSM]
```
