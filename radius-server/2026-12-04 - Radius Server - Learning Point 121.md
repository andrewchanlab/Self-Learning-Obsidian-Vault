---
title: "2026-12-04 - Radius Server - Learning Point 121"
tags:
  - learning
  - radius-server
created: 2026-12-04
---

# Choosing the Identity Backend: Local Files, LDAP, AD, and SQL Behind the Same RADIUS Front Door

## English

A RADIUS server almost never stores the truth about a user itself. It is a broker: it receives a request, decides which identity source should answer, asks that source, and translates the answer back into RADIUS attributes. The choice of backend — a local users file, LDAP, Active Directory, or SQL — shapes everything about how the deployment behaves under load, how it fails, and how much operational effort it costs.

The simplest backend is a flat file of users and passwords on the RADIUS server itself. It is fast, requires no network dependency, and is easy to reason about. Its weakness is scale and lifecycle: every password change is a manual edit, every new user is a ticket, and there is no audit trail beyond file history. Flat files are excellent for a handful of service accounts, lab equipment, or a break-glass account that must work when everything else is down, and poor for anything resembling a real user population.

LDAP and Active Directory move the truth to a directory that already exists for other reasons — email, file shares, single sign-on. The RADIUS server binds to the directory, searches for the user, and either verifies a password or, more commonly in 802.1X, retrieves attributes that drive policy. The trade-offs are real: every login now costs a directory round trip, so connection pooling and caching matter enormously; directory outages become network outages; and the schema of the directory constrains what policy can be expressed. Group membership in AD, for example, is a natural authorization signal, but nested groups and large membership lists can make lookups expensive if the query is not designed carefully.

SQL backends sit between the two extremes. They are common when the organization already runs a database for billing, guest management, or asset records, and they allow arbitrary schema — you can store per-user VLAN assignments, bandwidth caps, or expiry dates as columns. The cost is that the RADIUS server now depends on database availability and query performance, and a slow query under load can stall the entire authentication path. Indexing and connection pooling are not optional here; they are the difference between a working deployment and one that times out at peak.

A mature deployment often uses several backends at once, routed by realm or by policy: staff go to AD, guests to a SQL table, service accounts to a local file, and a fallback local account exists for emergencies. The RADIUS server's job is to make this routing invisible to the NAS, which sees only a single endpoint and a single shared secret. Designing that routing deliberately — and documenting which source answers which realm — is what separates a maintainable AAA tier from one that nobody dares to change.

## 中文

RADIUS 伺服器幾乎從不自己儲存使用者的真相。它是一個仲介：收到請求、決定該由哪個身分來源回答、去問那個來源，再把答案翻譯回 RADIUS 屬性。後端的選擇——本機使用者檔、LDAP、Active Directory 或 SQL——形塑了整個部署在高負載下的行為、失敗的方式，以及營運成本的多寡。

最簡單的後端是 RADIUS 伺服器上的一份使用者與密碼平面檔案。它速度快、不依賴網路、容易推理。弱點在於規模與生命週期：每次改密碼都得手動編輯、每個新使用者都是一張工單，除了檔案歷史之外沒有稽核軌跡。平面檔案非常適合少量服務帳號、實驗室裝置，或一個在其他一切掛掉時仍必須可用的緊急帳號，但對任何近似真實使用者族群的場景都很糟糕。

LDAP 與 Active Directory 把真相移到一個早已為了其他理由存在的目錄——電子郵件、檔案分享、單一登入。RADIUS 伺服器繫結到目錄、搜尋使用者，然後驗證密碼，或在 802.1X 中更常見地，取回驅動政策的屬性。取捨是真實的：每次登入現在都要付一次目錄往返，因此連線池與快取至關重要；目錄中斷就變成網路中斷；而目錄的結構描述限制了政策能表達什麼。例如 AD 中的群組成員資格是自然的授權訊號，但如果查詢設計不慎，巢狀群組與龐大的成員清單會讓查詢變得昂貴。

SQL 後端位於兩個極端之間。當組織已經為了計費、訪客管理或資產記錄而執行資料庫時，它很常見，並且允許任意結構描述——你可以把每位使用者的 VLAN 指派、頻寬上限或到期日存成欄位。代價是 RADIUS 伺服器現在依賴資料庫可用性與查詢效能，而高負載下一個緩慢的查詢就能拖住整條認證路徑。在這裡，索引與連線池不是選項，而是能運作的部署與尖峰時就逾時的部署之間的差別。

成熟的部署往往同時使用多個後端，依領域或政策路由：員工走 AD、訪客走 SQL 表、服務帳號走本機檔案，另外還有一個本機備援帳號以備緊急。RADIUS 伺服器的工作，是讓這種路由對 NAS 隱形——NAS 只看到單一端點與單一共用金鑰。刻意設計這種路由，並記錄哪個來源回答哪個領域，正是可維護的 AAA 層與沒人敢動的 AAA 層之間的分界。

## Key Takeaway

The backend choice decides how your AAA tier scales and fails; most mature deployments route several sources behind one RADIUS front door.

## Related Concepts
- LDAP Bind
- Connection Pooling

## Diagram
```mermaid
flowchart TD
    A[RADIUS Request] --> B{Choose Backend}
    B -->|Local| C[Local Users File]
    B -->|Directory| D[LDAP or AD]
    B -->|Database| E[SQL Database]
    C --> F[Verify or Fetch Attributes]
    D --> F
    E --> F
    F --> G[Translate to RADIUS Attributes]
    G --> H[RADIUS Response]
```
