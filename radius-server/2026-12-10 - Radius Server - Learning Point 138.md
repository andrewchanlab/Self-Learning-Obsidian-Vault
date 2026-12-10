---
title: "2026-12-10 - Radius Server - Learning Point 138"
tags:
  - learning
  - radius-server
created: 2026-12-10
---

# Coexisting With the Legacy: Running RADIUS Beside TACACS+ and Other AAA Protocols

## English

RADIUS is often described as if it were the only AAA protocol in the building, but in most real networks it shares the estate with at least one other. The most common neighbour is TACACS+, which predates RADIUS in some deployments and remains widespread for device administration: logging into a router or switch console, running privileged commands, and auditing who changed what. Understanding why both exist, and where the boundary should sit, is a genuinely useful piece of network literacy.

The core difference is architectural. RADIUS bundles authentication and authorization into a single request-and-reply exchange, which suits "may this user onto the network, and with which VLAN" perfectly. TACACS+ separates authentication, authorization, and accounting into distinct exchanges, and its authorization step can be consulted per command. That per-command granularity is exactly what a network engineer needs when the question is not "can you log in" but "can you run reload on this core switch at 2 a.m." TACACS+ also encrypts the entire payload rather than just the password field, which is a meaningful difference when the traffic crosses untrusted segments.

The practical consequence is that most organisations end up running both, and the interesting engineering is in how they share identity. Typically both protocols point at the same directory or the same identity provider, so a person has one account, but the policy that decides network access lives in the RADIUS tier while the policy that decides command privilege lives in the TACACS+ tier. Keeping those two policy sets in sync is a real operational burden; if someone leaves the company, both systems must revoke them, and the revocation paths are usually different.

A second neighbour is the modern web identity stack. Some environments now use SAML or OIDC for user-facing application access while RADIUS handles the network layer, and the two must agree on who exists. Directory group membership becomes the shared vocabulary: a group like "staff" drives both the RADIUS VLAN assignment and the SSO application entitlement. The design principle is to keep the authoritative identity source single and let each protocol be a consumer of it, rather than letting each protocol grow its own user list.

There is also a temptation to use one protocol for everything because it is simpler to operate. That usually fails on the details: RADIUS has no natural way to express per-command authorization, and TACACS+ has no natural way to carry EAP. Recognising which protocol is shaped for which job, and accepting that a mature network runs more than one, is more useful than picking a favourite.

## 中文

RADIUS 經常被講到好似大廈入面唯一嘅 AAA 協議，但喺大部分真實網路，佢至少同另一個協議共存。最常見嘅鄰居係 TACACS+，喺部分部署入面比 RADIUS 更早出現，而且喺裝置管理方面仍然非常普遍：登入路由器或交換機嘅 console、執行特權指令、審計邊個改咗乜嘢。理解兩者為何並存、界線應該劃喺邊，係一項真正有用嘅網路素養。

核心差異係架構。RADIUS 將認證同授權綁成一次請求與回覆嘅交換，非常適合回答「呢個使用者可唔可以上網、用邊個 VLAN」。TACACS+ 就將認證、授權、計費分成唔同嘅交換，而佢嘅授權步驟可以逐條指令查詢。呢種逐指令嘅細緻度，正正係網路工程師需要嘅：問題唔係「你登唔登入到」，而係「你可唔可以喺凌晨兩點喺呢部核心交換機執行 reload」。TACACS+ 亦會加密整個 payload，而唔止密碼欄位，當流量經過唔可信網段時，呢個係有意義嘅分別。

實際後果係大部分機構最後兩者都跑，而真正有趣嘅工程在於佢哋點樣共享身份。通常兩個協議都指向同一個目錄或同一個身份提供者，所以一個人只有一個帳戶，但決定網路存取嘅政策住喺 RADIUS 層，而決定指令許可權嘅政策住喺 TACACS+ 層。保持兩套政策同步係真實嘅運維負擔；如果有人離職，兩個系統都要撤銷，而撤銷路徑通常唔同。

第二個鄰居係現代 Web 身份堆疊。有啲環境而家用 SAML 或 OIDC 處理面向使用者嘅應用存取，而 RADIUS 處理網路層，兩者必須對「邊個存在」有共識。目錄群組成員資格就成為共同詞彙：一個叫「staff」嘅群組同時驅動 RADIUS 嘅 VLAN 指派同 SSO 嘅應用授權。設計原則係保持權威身份來源單一，讓每個協議做消費者，而唔係各自養自己嘅使用者清單。

亦有一種誘惑，就係為咗運維簡單而用一個協議做曬所有嘢。但通常會喺細節上失敗：RADIUS 冇自然方法表達逐指令授權，TACACS+ 亦冇自然方法承載 EAP。認清邊個協議係為邊種工作而設計，並接受成熟網路會跑多過一個協議，比揀一個「最愛」有用得多。

## Key Takeaway

RADIUS and TACACS+ are shaped for different jobs, and the real engineering work is keeping their shared identity source and revocation paths consistent rather than choosing one.

## Related Concepts
- TACACS+
- AAA protocol boundaries

## Diagram
```mermaid
flowchart TD
    A[User One Account] --> B[Shared Directory]
    B --> C[RADIUS Tier]
    B --> D[TACACS Plus Tier]
    C --> E[Network Access Policy]
    D --> F[Command Privilege Policy]
    E --> G[VLAN Assignment]
    F --> H[Per Command Control]
    G --> I[Network Devices]
    H --> I
```
