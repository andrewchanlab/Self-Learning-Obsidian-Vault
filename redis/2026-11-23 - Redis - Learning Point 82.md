---
title: "2026-11-23 - Redis - Learning Point 82"
tags:
  - learning
  - redis
created: 2026-11-23
---

# AUTH, ACL Users, and the Default User: Who You Are When You Connect

## English

When a client opens a connection to Redis, it does not start as nobody — it starts as a user, and in older or default configurations that user is literally named default and has full permissions on every command and every key. The AUTH command with a single password authenticates as that default user. The newer form, AUTH username password, logs you in as a named ACL user defined with the ACL SETUSER command. Understanding this two-step history matters because a lot of documentation and a lot of running servers still live in the single-password world, and the mental model of "there is one password" hides the fact that permissions are attached to users, not to passwords.

ACLs are expressed as a set of rules attached to a user: which commands are allowed (with patterns like +get, -flushall, or +@read for whole command categories), which key patterns the user may touch (via ~pattern), and which Pub/Sub channels it may use (via &pattern). A read-only reporting service can be given +@read and ~report:* and nothing else, so even if its credentials leak, the blast radius is bounded to reading keys under one prefix. That is a genuinely different security posture from a single all-powerful password.

The default user cannot simply be deleted, but it can be neutered: ACL SETUSER default off disables it, or you can strip its permissions and give it a strong password. A common mistake is to create a restricted user, hand out its credentials, and forget that the default user is still enabled with no password on a freshly installed server — which is exactly the configuration that gets scanned and exploited within hours of exposure. Disabling or password-protecting default is the single highest-value hardening step.

There is an operational cost to ACLs. Every command is checked against the user's rules, which adds a small amount of work per call, and the rules themselves become configuration that must be versioned and deployed alongside your application. Rotating a password means updating both the server's ACL state and every client's configuration, ideally with a window where two passwords are valid. Redis supports having multiple passwords per user precisely to make rotation non-disruptive.

Practically, treat ACL rules like firewall rules: start from deny, add the minimum command categories and key patterns each service needs, and audit with ACL LIST and ACL WHOAMI. Combine this with TLS and with binding to private interfaces, because authentication without transport encryption still sends credentials in the clear across the network.

## 中文

當客戶端開啟一條連到 Redis 的連線，它並不是以「無名氏」身分開始——它一開始就是某個使用者，而在較舊或預設的組態裡，那個使用者就叫 default，對每個指令、每個鍵都有完整權限。只帶一個密碼的 AUTH 指令就是以該 default 使用者身分驗證。較新的形式 AUTH username password 則讓你以 ACL SETUSER 定義的具名 ACL 使用者登入。理解這段兩階段歷史很重要，因為大量文件與大量正在運行的伺服器仍停留在單密碼世界，而「只有一個密碼」的心智模型掩蓋了一個事實：權限是掛在使用者身上，不是掛在密碼上。

ACL 表現為附加在使用者上的一組規則：允許哪些指令（用 +get、-flushall 這類模式，或用 +@read 代表整個指令類別）、使用者可以碰哪些鍵模式（用 ~pattern）、以及可以使用哪些 Pub/Sub 頻道（用 &pattern）。一個唯讀的報表服務可以只被賦予 +@read 和 ~report:*，其他什麼都沒有，這樣即使它的憑證外洩，爆炸半徑也被限制在讀取某個前綴下的鍵。這與單一全能密碼是真正不同的安全態勢。

default 使用者不能直接刪除，但可以被閹割：ACL SETUSER default off 會停用它，或者你可以剝奪它的權限並給它一個強密碼。常見錯誤是建立一個受限使用者、把憑證發出去，卻忘了在全新安裝的伺服器上 default 使用者仍然啟用且沒有密碼——而這正是暴露在網路上幾小時內就會被掃描並利用的組態。停用 default 或為它設密碼，是價值最高的單一加固步驟。

ACL 有營運成本。每個指令都要對照使用者的規則檢查，每次呼叫會多一點工作量，而規則本身也變成必須與應用程式一起版控和部署的組態。輪換密碼意味著同時更新伺服器的 ACL 狀態與每個客戶端的組態，理想上還要有兩個密碼同時有效的窗口。Redis 支援每個使用者多個密碼，正是為了讓輪換不中斷服務。

實務上，把 ACL 規則當防火牆規則看待：從拒絕開始，只加入每個服務真正需要的最小指令類別與鍵模式，並用 ACL LIST 和 ACL WHOAMI 稽核。再搭配 TLS 與綁定私有介面，因為沒有傳輸加密的驗證，憑證仍會以明文在網路上傳送。

## Key Takeaway

Redis permissions belong to named users, not to a single password, so disabling or hardening the default user is the first thing to check.

## Related Concepts
- ACLs: Fine-Grained Permissions for Commands and Keys
- Connecting Safely: TLS, Auth, and the Default Configuration Trap

## Diagram
```mermaid
flowchart TD
    A[Client connects] --> B[Assigned default user]
    A --> C[AUTH password]
    C --> B
    A --> D[AUTH username password]
    D --> E[Named ACL user]
    B --> F[Default full permissions]
    E --> G[Rules commands keys channels]
    G --> H[Command checked against rules]
    F --> H
    H --> I[Allowed or denied]
```
