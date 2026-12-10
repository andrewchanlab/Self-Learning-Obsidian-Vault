---
title: "2026-12-07 - HSM - Learning Point 128"
tags:
  - learning
  - hsm
created: 2026-12-07
---

# The HSM as a Latency Tax on the Handshake: Session Resumption and Ticket Keys

## English

TLS is often described as a handshake, but most of the cost of that handshake is asymmetric cryptography: a key exchange and a signature. An HSM sitting in the path of a TLS terminator is asked to do exactly those expensive operations, and it does them at a rate measured in thousands per second rather than millions, because each operation crosses a physical boundary, waits for a queue slot, and returns a signed blob. The trick that keeps this affordable is not making the HSM faster; it is doing fewer HSM operations per connection. Session resumption is the canonical example: on a resumed handshake, the server does not need a fresh signature from the long-term private key, because both sides already share a session secret derived from an earlier full handshake. In TLS 1.2 this used session IDs or session tickets; in TLS 1.3 the analogous mechanism is the pre-shared key (PSK) mode, where the server can issue a ticket encrypted under a ticket key and the client presents it on the next connection. The important architectural point is where the ticket key lives. If the ticket key is a normal long-term key held in the HSM, you have moved the cost, not eliminated it: every resumption still needs an HSM operation to decrypt or authenticate the ticket. Many deployments instead keep the ticket key in process memory on the terminator, rotated frequently, precisely because ticket keys are short-lived and their compromise only affects forward secrecy for a bounded window. That is a deliberate trade: you accept a lower-value secret living outside the vault in exchange for removing the vault from the hot path of every resumption. The design lesson is that the HSM should protect the keys whose compromise is catastrophic and long-lived (the certificate's private key, the CA key that signs it), while short-lived, high-volume secrets should be handled by cheaper mechanisms with aggressive rotation. If you find yourself asking the HSM to sign every handshake, the right question is not 'how do I make the HSM faster' but 'why is this handshake not being resumed, and what would it cost me to make it resumable'.

## 中文

TLS 常被形容為一次「握手」，但握手的大部分成本來自非對稱密碼學：一次金鑰交換與一次簽章。若把 HSM 放在 TLS 終結點的路徑上，它被要求做的正是這些昂貴操作，而它的吞吐量是以每秒數千次、而非數百萬次來衡量，因為每次操作都要跨越物理邊界、排隊等候、再回傳一個已簽署的資料塊。讓這件事變得可負擔的竅門，不是把 HSM 變快，而是讓每個連線所需的 HSM 操作變少。會話恢復（session resumption）就是典型例子：在恢復式握手中，伺服器不需要用長期私鑰重新簽章，因為雙方已共享由先前完整握手推匯出的會話秘密。在 TLS 1.2 中這靠 session ID 或 session ticket；在 TLS 1.3 中對應機制是預共享金鑰（PSK）模式，伺服器可簽發一張以 ticket key 加密的票據，使用者端下次連線時出示它。關鍵的架構問題是：ticket key 放在哪裡。若 ticket key 是一把放在 HSM 內的長期金鑰，你只是把成本搬了位置，並未消除：每次恢復仍需要一次 HSM 操作來解密或驗證票據。許多部署反而把 ticket key 放在終結點的程式記憶體中，並頻繁輪換，正因為 ticket key 壽命短，其洩漏隻影響有限時間窗內的前向保密性。這是一個刻意的取捨：你容許一個價值較低的秘密活在保險庫之外，換取把保險庫從每次恢復的熱路徑上移除。設計教訓是：HSM 應保護那些一旦洩漏便災難性且長壽的金鑰（憑證私鑰、簽發它的 CA 金鑰），而短命、高流量的秘密應由更便宜的機制配合積極輪換來處理。若你發現自己要求 HSM 為每次握手簽章，正確的問題不是「如何讓 HSM 更快」，而是「為何這次握手沒有被恢復，讓它可恢復的代價是什麼」。

## Key Takeaway

Put long-lived, high-value keys in the HSM and keep short-lived, high-volume secrets like TLS ticket keys outside it with aggressive rotation, because the vault's cost is per-operation, not per-key.

## Related Concepts
- TLS session resumption
- Key rotation policy

## Diagram
```mermaid
flowchart TD
    A[Client Connects] --> B{Resumed Session}
    B -->|No| C[Full Handshake]
    C --> D[HSM Performs Signature]
    D --> E[Session Secret Derived]
    E --> F[Ticket Issued]
    B -->|Yes| G[Ticket Presented]
    G --> H[Ticket Key In Memory]
    H --> I[Resumption Without HSM]
    F --> G
```
