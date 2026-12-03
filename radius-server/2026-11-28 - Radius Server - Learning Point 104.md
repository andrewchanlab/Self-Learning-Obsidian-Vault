---
title: "2026-11-28 - Radius Server - Learning Point 104"
tags:
  - learning
  - radius-server
created: 2026-11-28
---

# Why the RADIUS Server Usually Does Not Talk to the Database Directly

## English

A common beginner assumption is that a RADIUS server simply opens a connection to the user directory, checks the password, and answers. In practice, the server sits between two very different worlds: the network gear, which is impatient and expects an answer in milliseconds, and the identity store, which is slow, stateful, and often speaks a heavyweight protocol like LDAP or Kerberos. The RADIUS server's job is to absorb that mismatch. When a login arrives, it does not necessarily perform a fresh, expensive lookup; it may consult a local cache of identities, group memberships, or authorization attributes that was populated earlier.

Consider a campus with 40,000 students. If every Wi-Fi re-authentication triggered a full LDAP bind plus a group-membership expansion, the directory would be hammered by connection churn and expensive queries. Instead, the RADIUS tier typically maintains a pool of pre-established, authenticated connections to the directory, so that a login reuses a warm channel rather than paying the cost of a TCP handshake, TLS negotiation, and bind. That pooling is invisible to the user but it is the difference between a login that takes 40 milliseconds and one that takes 400.

Caching introduces its own hazards. A cached credential or group mapping is a stale copy of the truth. If an administrator removes a user from a group, the RADIUS server may keep honouring the old membership until the cache entry expires. This is why cache lifetimes are a policy decision, not a tuning afterthought: a short lifetime means fresher authorization but more directory load; a long lifetime means the opposite. Some deployments deliberately cache only the expensive, slowly-changing parts (group membership) while always re-checking the fast, security-critical part (the credential itself).

There is also a structural reason the RADIUS server rarely speaks directly to the directory for every decision: the directory is a single point of failure. If the LDAP cluster goes down, a well-designed RADIUS tier can continue serving already-cached sessions and known identities for a grace period, buying time for the directory to recover. A naive design that binds on every request inherits the directory's availability as its own, which is exactly the coupling good architecture tries to avoid.

Finally, the RADIUS server often needs information the directory does not hold in RADIUS-friendly form. Group membership in AD is a nested structure; RADIUS policies want a flat set of tags. So the server performs translation and normalisation, turning directory concepts into the attribute-value pairs the NAS understands. In this sense the RADIUS server is not a thin query proxy but an adapter and a buffer, and understanding that role explains most of its performance and failure characteristics.

## 中文

很多初學者會以為 RADIUS 伺服器只是開啟一條通往使用者目錄的連線，核對密碼，然後回覆。實際上，伺服器夾在兩個截然不同的世界之間：一邊是網路裝置，它 impatient、期望在毫秒內得到答案；另一邊是身分儲存庫，它緩慢、有狀態，而且往往使用 LDAP 或 Kerberos 這類重量級協定。RADIUS 伺服器的職責，就是吸收這種不匹配。當登入請求到達時，它未必會做一次全新而昂貴的查詢；它可能先查本地的身分、群組成員資格或授權屬性快取，而這些快取是早前預先填好的。

想像一間有四萬名學生的校園。如果每次 Wi-Fi 重新認證都觸發完整的 LDAP bind 再加群組成員展開，目錄就會被連線翻騰和昂貴查詢打爆。反之，RADIUS 層通常會維持一個預先建立、已認證的目錄連線池，令每次登入重用一條暖連線，而不必付出 TCP 握手、TLS 協商和 bind 的代價。這個連線池對使用者完全不可見，但它是 40 毫秒登入與 400 毫秒登入之間的分野。

快取本身也帶來風險。快取下來的憑證或群組對應，只是真相的過時副本。若管理員把某使用者從群組移除，RADIUS 伺服器可能會繼續沿用舊的成員資格，直到快取專案過期為止。這就是為何快取壽命是一個政策決定，而非調校上的後話：壽命短代表授權較新鮮但目錄負載較高；壽命長則相反。有些部署會刻意只快取昂貴而變化緩慢的部分（群組成員資格），而每次都重新核對快速且安全關鍵的部分（憑證本身）。

還有一個結構性原因，解釋為何 RADIUS 伺服器很少為每個決定直接與目錄對話：目錄是單點故障。若 LDAP 叢集倒下，設計良好的 RADIUS 層仍可在寬限期內，繼續服務已快取的 session 和已知身分，為目錄復原爭取時間。相反，一個每次請求都 bind 的天真設計，會把目錄的可用性變成自己的可用性，而這正是良好架構想避免的耦合。

最後，RADIUS 伺服器往往需要一些目錄並未以 RADIUS 友善形式儲存的資訊。AD 中的群組成員資格是巢狀結構；RADIUS 政策想要的卻是一組扁平標籤。因此伺服器要執行轉換與正規化，把目錄概念變成 NAS 理解的屬性值對。從這個意義上說，RADIUS 伺服器不是薄薄的查詢代理，而是轉接器與緩衝區；明白這個角色，就能解釋它大部分的效能與故障特性。

## Key Takeaway

The RADIUS server is an adapter and buffer between impatient network gear and a slow, stateful identity store, so caching and connection pooling are architectural necessities, not optimisations.

## Related Concepts
- Connection pooling to the identity store
- Cache staleness and authorization freshness

## Diagram
```mermaid
flowchart TD
    A[Login Request] --> B[RADIUS Server]
    B --> C{Cache Hit}
    C -->|yes| D[Local Cache]
    C -->|no| E[Connection Pool]
    E --> F[Directory LDAP]
    D --> G[Authorization Decision]
    F --> G
    G --> H[Access Granted]
```
