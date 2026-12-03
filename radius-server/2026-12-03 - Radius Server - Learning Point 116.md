---
title: "2026-12-03 - Radius Server - Learning Point 116"
tags:
  - learning
  - radius-server
created: 2026-12-03
---

# The Secret Life of an Access-Request: What the Server Can Verify Before It Trusts Anything

## English

Every RADIUS Access-Request carries a 16-byte field called the Request Authenticator, and it is the first thing a server should look at — before it parses a single attribute. The Request Authenticator is not a random nonce the client picks freely: it is an MD5 hash computed over the packet's Code, Identifier, Length, the 16 zero bytes in the authenticator position, the attribute list, and the shared secret. This means the server can recompute it and detect tampering or a wrong shared secret immediately. If the hash does not match, the packet is discarded silently — no Access-Reject, no error reply — because replying would leak information to an attacker who does not know the secret.

The consequence is subtle and important: an Access-Request is authenticated as a whole, but only in the direction client-to-server. The server proves nothing to the client at this stage. That asymmetry is why RADIUS alone cannot defend against a rogue NAS that knows its own shared secret — the NAS can craft any Access-Request it likes, including a User-Name it invented. The Request Authenticator protects integrity and confirms knowledge of the secret, not the honesty of the sender.

A second wrinkle: in an Access-Challenge flow, the Request Authenticator of the follow-up Access-Request is computed differently. It is derived from the previous server Challenge plus the new packet contents, which binds the continuation to the earlier exchange. A server that does not track this binding correctly can accept a replayed challenge response. This is one reason the State attribute exists — it carries an opaque token the server can use to look up the conversation it started.

Finally, the Request Authenticator is also the seed for hiding the User-Password attribute. The password is XORed with an MD5 chain keyed on the shared secret and the Request Authenticator, so two identical passwords sent in two different requests produce different ciphertext on the wire. That is the only reason User-Password is not trivially readable by anyone with a packet capture — and it is why reusing a Request Authenticator across requests would be catastrophic. Good servers and good NASes treat it as a one-time value.

## 中文

每一個 RADIUS Access-Request 都帶有一個 16 位元組的欄位，稱為 Request Authenticator（請求認證碼），而這正是伺服器應該第一眼檢查的東西——在解析任何一個屬性之前。Request Authenticator 並不是客戶端可以隨便亂挑的隨機數：它是用 MD5 對封包的 Code、Identifier、Length、認證碼位置上那 16 個零位元組、屬性列表，以及共享密鑰一起計算出來的雜湊值。這代表伺服器可以自行重算，立即偵測出封包被篡改，或者共享密鑰根本是錯的。若雜湊對不上，封包會被靜靜丟棄——不回 Access-Reject，也不回任何錯誤——因為一旦回覆，就等於向不知道密鑰的攻擊者洩漏了資訊。

這個設計的後果細膩而重要：Access-Request 是以整體方式被認證的，但僅限於客戶端往伺服器這個方向。在這個階段，伺服器並沒有向客戶端證明任何東西。這種不對稱正是為什麼單靠 RADIUS 無法防禦知道自身共享密鑰的惡意 NAS——NAS 可以任意捏造 Access-Request，包括憑空發明一個 User-Name。Request Authenticator 保護的是完整性、確認對方知道密鑰，而不是確認發送者誠實。

還有一個微妙之處：在 Access-Challenge 流程中，後續 Access-Request 的 Request Authenticator 是用不同方式計算的。它是由前一次伺服器發出的 Challenge 加上新封包內容推導而來，把這次延續綁定到先前的交換上。若伺服器沒有正確追蹤這個綁定，就可能接受被重放的 challenge 回應。這也是 State 屬性存在的理由之一——它攜帶一個不透明的權杖，讓伺服器能查回自己當初開啟的那段對話。

最後，Request Authenticator 同時也是隱藏 User-Password 屬性的種子。密碼會與一條以共享密鑰和 Request Authenticator 為鍵的 MD5 鏈做 XOR，所以同一個密碼在兩個不同請求中送出，在網路上會產生不同的密文。這是 User-Password 沒有被任何抓到封包的人直接讀取的唯一原因——也是為什麼在不同請求間重複使用同一個 Request Authenticator 會是災難性的。好的伺服器和好的 NAS 都會把它當成一次性數值來對待。

## Key Takeaway

The Request Authenticator lets the server verify integrity and secret knowledge in one shot, but it proves nothing about the client's honesty — that asymmetry underpins every trust decision in RADIUS.

## Related Concepts
- Shared secret
- Access-Challenge state binding

## Diagram
```mermaid
flowchart TD
    A[Access Request arrives] --> B[Read Request Authenticator]
    B --> C[Recompute MD5 hash]
    C --> D{Hash matches}
    D -->|No| E[Discard silently]
    D -->|Yes| F[Parse attributes]
    F --> G[Verify password seed]
    F --> H[Check State binding]
```
