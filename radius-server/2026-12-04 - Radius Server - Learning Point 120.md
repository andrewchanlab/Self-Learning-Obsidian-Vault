---
title: "2026-12-04 - Radius Server - Learning Point 120"
tags:
  - learning
  - radius-server
created: 2026-12-04
---

# Debugging a Login End to End: A Layered Method for Finding Where Access Breaks

## English

When someone cannot get on the network, the temptation is to open the RADIUS server's debug output and stare at it. That works sometimes, but a disciplined layered method finds the fault faster because RADIUS failures are rarely where they appear. The trick is to treat the login as a chain of independent handoffs and prove each link before moving to the next: supplicant to authenticator, authenticator to RADIUS, RADIUS to identity store, and RADIUS back to authenticator.

The first layer is the link between the client and the NAS: does the supplicant see the network, does it start EAP, does the switch see link-up and begin 802.1X? If the NAS never sends an Access-Request, the problem is upstream of RADIUS entirely — a supplicant misconfiguration, a port in the wrong authentication mode, or a certificate the client refuses. The tell is simple: no request in the server log. Confirming this early saves hours of reading server debug that was never going to show anything.

The second layer is NAS-to-RADIUS reachability and trust. The shared secret must match exactly on both sides, the UDP ports must be open, and the NAS must be configured as a client with the right source address. A mismatched secret produces a very specific signature: the server receives the request, tries to validate it, and either silently drops it or logs an authentication failure before any user lookup happens. If you see the request arrive but no user-processing lines, suspect the secret or the client definition, not the password.

The third layer is RADIUS-to-identity-store. Once the server has accepted the request as authentic, it must reach LDAP, Active Directory, or a local file. Failures here look different: the server logs a bind error, a timeout, or a 'user not found' that contradicts what the directory actually contains. Connection pool exhaustion under load produces intermittent, load-dependent rejects that are easy to mistake for bad passwords. Testing the identity backend directly — an LDAP search or a bind with the same credentials — isolates this layer cleanly.

The final layer is the return path: does the NAS receive the reply, and does it act on it? This is where authorization bugs hide. A reply that arrives but is dropped by a firewall rule, a NAS that ignores an attribute it does not understand, or a policy that returns Accept with no VLAN information all produce the same user-visible symptom — 'it doesn't work' — but require completely different fixes. Working layer by layer, and proving each one before moving on, turns a vague complaint into a specific, fixable fault.

## 中文

當有人無法上網時，人們往往會開啟 RADIUS 伺服器的除錯輸出盯著看。這有時行得通，但有紀律的分層方法能更快找到故障，因為 RADIUS 的失敗很少出現在它看起來的地方。訣竅是把登入視為一連串獨立的交接，並在前往下一環之前先證明每一環：從申請端到認證器、認證器到 RADIUS、RADIUS 到身分資料庫，再從 RADIUS 回到認證器。

第一層是客戶端與 NAS 之間的鏈路：申請端是否看到網路、是否啟動 EAP、交換機是否看到鏈路建立並開始 802.1X？如果 NAS 從未送出 Access-Request，問題就完全在 RADIUS 的上游——申請端設定錯誤、埠處於錯誤的認證模式，或客戶端拒絕接受的憑證。線索很簡單：伺服器日誌裡沒有請求。及早確認這一點，可以省下好幾個小時去讀那些根本不會顯示任何東西的伺服器除錯訊息。

第二層是 NAS 到 RADIUS 的可達性與信任。共用金鑰在兩邊必須完全一致，UDP 埠必須開放，NAS 必須以正確的來源位址註冊為客戶端。金鑰不符會產生非常特定的特徵：伺服器收到請求、嘗試驗證，然後不是默默丟棄，就是在任何使用者查詢之前記錄一筆認證失敗。如果你看到請求抵達，卻沒有任何處理使用者的日誌行，就該懷疑金鑰或客戶端定義，而不是密碼。

第三層是 RADIUS 到身分資料庫。一旦伺服器確認請求真實無誤，它就必須連上 LDAP、Active Directory 或本機檔案。這裡的失敗看起來不一樣：伺服器記錄繫結錯誤、逾時，或是一筆與目錄實際內容矛盾的「找不到使用者」。高負載下的連線池耗盡會產生間歇性、隨負載而變的拒絕，很容易被誤認為密碼錯誤。直接用相同憑證對身分後端做一次 LDAP 搜尋或繫結，就能乾淨地隔離這一層。

最後一層是回程：NAS 是否收到回覆，是否據此行動？授權錯誤就藏在這裡。回覆送達卻被防火牆規則丟棄、NAS 忽略它不認識的屬性、或政策回傳 Accept 卻沒有 VLAN 資訊，全都產生相同的使用者可見症狀——「就是不能用」——但需要完全不同的修法。一層一層地做，並在往前推進之前證明每一層，就能把含糊的抱怨變成具體、可修的故障。

## Key Takeaway

Prove each handoff in the login chain before moving to the next; the layer where the request disappears tells you more than any debug dump.

## Related Concepts
- Shared Secret Mismatch
- Connection Pool Exhaustion

## Diagram
```mermaid
flowchart TD
    A[Client cannot connect] --> B[Check supplicant to NAS]
    B --> C[Check NAS to RADIUS reachability and secret]
    C --> D[Check RADIUS to identity store]
    D --> E[Check RADIUS response to NAS]
    B -->|No Access Request| F[Fix supplicant or port mode]
    C -->|Request arrives no user processing| G[Fix secret or client definition]
    D -->|Bind error or timeout| H[Fix identity store connection]
```
