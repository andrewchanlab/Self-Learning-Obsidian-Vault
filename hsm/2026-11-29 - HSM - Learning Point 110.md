---
title: "2026-11-29 - HSM - Learning Point 110"
tags:
  - learning
  - hsm
created: 2026-11-29
---

# The HSM as a Guard Against Its Own Operator: Separation of Duties in Practice

## English

Most people imagine the attacker outside the wall. In an HSM deployment, the more realistic adversary is often the administrator who already has a login. This is why HSMs are built around the assumption that no single human should be able to do anything catastrophic alone. The device enforces this structurally rather than by policy document: a security officer creates users and assigns roles, a different set of people hold the credentials to activate the device, and yet another person may hold the key-encryption material needed at startup. The interesting part is that these separations are not advisory. If the HSM requires two of three smart cards to be inserted before it will leave its initialised-but-locked state, then a lone operator with root on every server in the data centre still cannot make the vault sign anything.

A concrete example makes the shape clearer. In a payment environment, one team might own the application that requests PIN translation, another team might own the HSM itself, and a third might own the audit review. The application team can call the HSM all day, but they cannot change what mechanisms are permitted for a given key. The HSM team can configure policy, but they cannot see the application's plaintext traffic. The audit team can read logs, but cannot alter keys. Compromise of any one team is survivable; compromise requires collusion, and collusion leaves a trail across multiple independent records.

The technical mechanism that makes this work is the role model combined with authenticated sessions. When you log in to a PKCS#11-style device you are assuming a role, and the role determines which objects you can see and which operations you can invoke. Crucially, some operations — like setting a key's usage attributes or changing the device's configuration — require a role that normal application sessions never hold. This is why good HSM deployments treat the application's credentials as low-privilege by design, and treat the administrator's credentials as something you use rarely, from a specific workstation, with a witness present.

There is a subtle failure mode worth understanding. Separation of duties collapses if the same person can both change policy and use the results. If an administrator can silently add a new mechanism to a key's permitted list, then call the key themselves through an application account they also control, the separation is theatre. Good designs therefore make policy changes visible and slow: they require quorum, they generate conspicuous audit events, and they often require a physical presence at the device rather than a remote session. The vault is not just protecting keys from outsiders; it is protecting the organisation from the concentration of power in one pair of hands.

## 中文

多數人想像的攻擊者在牆外。但在 HSM 部署裡，更現實的對手往往是那個已經有登入許可權的管理員。這正是為何 HSM 的設計前提是：不應該有任何單一人類可以獨自做出災難性的事。裝置是用結構來強制這件事，而不是靠一紙政策檔案：保安主任建立使用者並指派角色，另一批人持有啟動裝置的憑證，又可能有第三批人持有開機時所需的金鑰加密材料。有趣的地方在於，這些分隔不是建議性的。如果 HSM 要求插入三張智慧卡中的兩張，才會離開「已初始化但鎖定」的狀態，那麼一個在資料中心每臺伺服器上都有 root 的孤獨操作員，仍然無法令這個保險庫簽署任何東西。

一個具體例子可以把輪廓講清楚。在支付環境裡，一個團隊可能擁有發出 PIN 轉換請求的應用程式，另一個團隊擁有 HSM 本身，第三個團隊擁有稽核審查權。應用團隊可以整天呼叫 HSM，但他們不能改變某條金鑰允許使用哪些機制。HSM 團隊可以配置政策，但看不到應用程式的明文流量。稽核團隊可以讀日誌，但不能改動金鑰。任何一個團隊被攻陷都仍可存活；要攻陷整個系統需要串謀，而串謀會在多份獨立的紀錄上留下痕跡。

讓這件事行得通的技術機制，是角色模型加上已認證的工作階段。當你登入一臺 PKCS#11 風格的裝置時，你其實是在扮演某個角色，而角色決定你看得到哪些物件、可以呼叫哪些操作。關鍵在於，有些操作——例如設定某條金鑰的使用屬性，或更改裝置設定——需要一種正常應用程式工作階段永遠不會持有的角色。這就是為何良好的 HSM 部署會刻意把應用程式的憑證設計成低許可權，並把管理員憑證視為一種罕用、只在特定工作站、且有見證人在場時才動用的東西。

有一個值得理解的微妙失效模式。如果同一個人既可以改政策，又可以使用改動後的結果，職責分隔就會崩塌。若管理員可以悄悄把一個新機制加入某條金鑰的允許清單，然後透過一個他也控制的應用程式帳戶去呼叫該金鑰，那這種分隔只是做戲。因此好的設計會令政策變更顯眼而緩慢：需要法定人數、會產生醒目的稽核事件，而且往往要求在裝置現場親自操作，而不是遠端連線。保險庫不只是保護金鑰免受外人侵害；它同時保護組織，免於權力集中在同一雙手裡。

## Key Takeaway

An HSM's role model turns separation of duties from a written policy into a physical constraint on what any one person can do.

## Related Concepts
- Role-based access control
- Quorum authentication

## Diagram
```mermaid
flowchart TD
    A[Administrator Login] --> B[Assume Role]
    B --> C[Role Determines Objects]
    B --> D[Role Determines Operations]
    C --> E[Security Officer Creates Users]
    D --> F[Activation Needs Two of Three Cards]
    E --> G[Separate Teams Hold Credentials]
    F --> G
    G --> H[Collusion Required to Compromise]
```
