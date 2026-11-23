---
title: "2026-11-22 - HSM - Learning Point 83"
tags:
  - learning
  - hsm
created: 2026-11-22
---

# The HSM as a Protocol Participant: TLS Termination, Offload, and the Cost of Being in the Handshake

## English

An HSM can do more than hold a private key and sign a hash. It can be the endpoint that actually speaks TLS: the appliance terminates the connection, runs the handshake inside the tamper boundary, and hands the plaintext back over a protected internal link. This is sometimes called SSL offload or TLS termination at the vault. The appeal is obvious — the server's private key never leaves the module, so a compromised web server has nothing worth stealing. But the trade-off is architectural: the HSM is now in the data path of every connection, not just the occasional signing operation, so its latency budget and session limits become your web tier's latency budget and session limits.

Concretely, a TLS 1.3 handshake involves an ephemeral key exchange (typically ECDHE over X25519 or P-256), a signature over the handshake transcript using the server's long-term key, and then bulk symmetric encryption with AES-GCM or ChaCha20-Poly1305. The signature is the only part that strictly needs the HSM. The key exchange and the bulk encryption are usually done in software or in a dedicated crypto accelerator because they are far more numerous and far cheaper to do in general-purpose silicon. So a well-designed offload splits the work: HSM holds the long-term signing key and signs the CertificateVerify message; the front-end does the symmetric heavy lifting. If you push everything into the HSM, you hit its throughput ceiling immediately.

There is also a subtlety about session resumption and tickets. TLS 1.3 uses pre-shared keys and session tickets to skip the full handshake on reconnection. Those tickets are encrypted with a key that must be available to whichever node accepts the next connection. If the HSM is the only holder of that ticket-encryption key, every resumption becomes an HSM operation, which defeats the purpose. Most designs keep the ticket key in the front-end (or derive it from a key the HSM exports in wrapped form) and reserve the HSM for the long-term identity signature. Knowing which keys belong in the vault and which belong in the front-end is the whole game.

A practical example: a load balancer in front of a fleet of application servers can terminate TLS using a key held in an HSM over PKCS#11, but it will typically cache the derived session keys in its own memory and only call the HSM when a new full handshake occurs. That means the HSM's load scales with new connections per second, not with requests per second. If your traffic pattern is many short-lived connections (mobile clients, API calls without keep-alive), the HSM sees a handshake for every one of them and becomes the bottleneck. If your traffic uses long-lived connections, the HSM barely notices.

The educational point is that 'the HSM terminates TLS' is not a single design — it is a spectrum from 'HSM signs one message per handshake' to 'HSM does everything.' Each point on that spectrum has different throughput, different failure modes, and different blast radius when the HSM goes down. Choosing the right point requires understanding which operations are cheap in hardware and which are cheap in software, and which keys genuinely need the tamper boundary versus which are just convenient to keep there.

## 中文

HSM 唔止係一個「揸住私鑰、幫你簽個 hash」嘅盒仔。佢可以係真正講 TLS 嘅 endpoint：由裝置自己 terminate 連線，喺防篡改邊界入面完成 handshake，再經一條受保護嘅內部鏈路將明文交返出去。呢種做法有時叫 SSL offload 或者「喺 vault 度做 TLS termination」。好處好明顯——伺服器嘅私鑰永遠唔會離開模組，所以就算 web server 俾人攻陷，都冇乜嘢值得偷。但代價係架構上嘅：HSM 而家喺每一條連線嘅 data path 上面，唔再只係偶爾簽一次嘢，所以佢嘅延遲預算同 session 上限，就變成你個 web tier 嘅延遲預算同 session 上限。

具體嚟講，一個 TLS 1.3 handshake 包括：臨時 key exchange（通常係 X25519 或 P-256 上面嘅 ECDHE）、用伺服器長期私鑰對 handshake transcript 簽名、然後用 AES-GCM 或 ChaCha20-Poly1305 做 bulk 對稱加密。嚴格需要 HSM 嘅只有簽名嗰部分。Key exchange 同 bulk 加密通常喺軟體或者專用 crypto accelerator 度做，因為佢哋數量多好多，而且喺通用晶片上做便宜好多。所以設計得好嘅 offload 會分工：HSM 揸長期簽名鑰匙、簽 CertificateVerify 訊息；前端做對稱嘅粗重功夫。如果你將所有嘢都推入 HSM，你即刻撞到佢嘅 throughput 天花板。

仲有個微妙位：session resumption 同 ticket。TLS 1.3 用 pre-shared key 同 session ticket 嚟跳過完整 handshake。嗰啲 ticket 用一條鑰匙加密，而嗰條鑰匙要喺接受下一條連線嘅節點度有得用。如果 HSM 係唯一揸住 ticket 加金鑰匙嘅地方，咁每次 resumption 都變成一次 HSM 操作，完全違背初衷。大部分設計會將 ticket key 留喺前端（或者由 HSM 以 wrapped 形式匯出嘅鑰匙衍生出嚟），HSM 只負責長期身份簽名。邊啲鑰匙屬於 vault、邊啲屬於前端，就係成件事嘅關鍵。

實際例子：應用伺服器前面嘅 load balancer 可以透過 PKCS#11 用 HSM 揸住嘅鑰匙 terminate TLS，但佢通常會喺自己記憶體度 cache 衍生出嚟嘅 session key，只有全新完整 handshake 先至 call HSM。即係話 HSM 嘅負載跟「每秒新連線數」走，唔係跟「每秒請求數」走。如果你嘅流量模式係大量短命連線（手機 client、冇 keep-alive 嘅 API call），咁每一條連線都係一次 handshake，HSM 就變成瓶頸。如果你嘅流量用長命連線，HSM 幾乎唔覺。

教學重點係：「HSM terminate TLS」唔係單一設計，而係一個光譜——由「HSM 每個 handshake 簽一條訊息」到「HSM 做曬所有嘢」。光譜上每一點嘅 throughput、失敗模式、同 HSM 死咗之後嘅 blast radius 都唔同。要揀啱位，就要明白邊啲操作喺硬體度便宜、邊啲喺軟體度便宜，同埋邊啲鑰匙真係需要防篡改邊界、邊啲只係順手放埋入去。

## Key Takeaway

Putting an HSM in the TLS handshake is a spectrum from 'sign one message per handshake' to 'do everything', and the right point depends on which operations are cheap in hardware versus software.

## Related Concepts
- TLS handshake
- SSL offload

## Diagram
```mermaid
flowchart TD
    A[Client TLS Connect] --> B[HSM Terminates Handshake]
    B --> C[Ephemeral Key Exchange]
    B --> D[Sign CertificateVerify]
    D --> E[Long Term Key Inside HSM]
    C --> F[Front End Bulk Encryption]
    F --> G[Plaintext Over Protected Link]
    E --> H[Session Ticket Key In HSM]
    H --> B
```
