---
title: "2026-11-24 - MinIO - Learning Point 86"
tags:
  - learning
  - minio
created: 2026-11-24
---

# Server-Side Encryption with SSE-S3: What MinIO Actually Does With Your Bytes

## English

Encryption at rest sounds like a single switch, but it hides a decision: who holds the key, and where does the encryption happen? MinIO supports several server-side encryption (SSE) modes, and the simplest one — SSE-S3 — is worth understanding because it is the default many teams reach for without thinking. In SSE-S3, the client sends plain bytes over TLS, and MinIO encrypts each object before writing it to disk. The client never sees a key. The server manages a master key (configured via environment variables or a KMS backend), derives a unique data key per object, encrypts the object with that data key, and stores the encrypted data key alongside the object's metadata. On read, MinIO fetches the encrypted data key, unwraps it with the master key, decrypts the object, and streams plain bytes back. From the client's point of view, nothing changed.

The important consequence is that the encryption is transparent to erasure coding. MinIO encrypts the object data first, then splits the ciphertext into shards, computes parity, and distributes those shards across drives. This means the shards on disk are ciphertext — an attacker who steals a drive gets nothing readable without the master key. It also means the erasure-coding math operates on encrypted bytes, which is fine because erasure coding does not care what the bytes mean. But it has an operational implication: if you lose the master key, you lose the data, even if every shard is intact. Backing up the key configuration is as important as backing up the drives.

SSE-S3 is not the only option, and the differences matter. SSE-KMS delegates key management to an external key management service, so the master key lives outside MinIO and can be rotated, audited, and revoked independently — useful for compliance regimes that require separation of duties. SSE-C is the opposite extreme: the client supplies the key on every request, and MinIO uses it transiently to encrypt or decrypt but never stores it; lose the client key and the data is gone. Client-side encryption moves the work entirely off the server, so MinIO only ever sees ciphertext and cannot even tell you what an object contains. The right choice depends on your threat model: SSE-S3 protects against stolen drives, SSE-KMS protects against a compromised MinIO admin, and client-side protects against a compromised server entirely.

A subtle point about metadata: with SSE-S3, the object's key, size, and user metadata are still visible to anyone with bucket access, because only the object *body* is encrypted. If your filenames themselves are sensitive (e.g., `patients/john-doe-mri.dcm`), encryption at rest does not hide them. This is why some teams combine SSE with key obfuscation — storing objects under random UUIDs and keeping the real names in a separate database. It is also why `mc stat` on an encrypted object still shows its size and key; the encryption is about the bytes, not the catalogue.

Finally, be aware of the performance and compatibility edges. Encryption adds CPU cost on every read and write, which matters on high-throughput clusters; modern CPUs with AES-NI make this cheap, but it is not free. Some S3 features interact awkwardly with encryption — for example, range requests on encrypted objects require the server to decrypt and re-encrypt the relevant blocks, and some checksum headers refer to the plaintext, not the ciphertext. Multipart uploads encrypt each part independently, then the parts are concatenated; the resulting object is still correctly encrypted, but the per-part data keys are managed separately. None of this is a reason to avoid SSE-S3, but it is a reason to test your specific workload — especially large objects, range reads, and multipart — before assuming encryption is a no-op.

## 中文

靜態加密聽起來像一個開關，但它藏著一個決定：誰持有金鑰，以及加密在哪裡發生？MinIO 支援幾種伺服器端加密（SSE）模式，而最簡單的那種——SSE-S3——值得理解，因為它是許多團隊不加思索就會選的預設值。在 SSE-S3 中，客戶端透過 TLS 送出明文位元組，MinIO 在寫入磁碟前把每個 object 加密。客戶端永遠看不到金鑰。伺服器管理一把主金鑰（透過環境變數或 KMS 後端設定），為每個 object 衍生一把唯一的資料金鑰，用該資料金鑰加密 object，並把加密後的資料金鑰連同 object 的 metadata 一起存放。讀取時，MinIO 取出加密的資料金鑰，用主金鑰解開，解密 object，再把明文位元組串流回去。從客戶端角度來看，什麼都沒變。

重要的後果是，加密對糾刪碼是透明的。MinIO 先加密 object 資料，再把密文切成 shard、計算 parity、把這些 shard 分散到各磁碟。這意味著磁碟上的 shard 是密文——偷走一顆磁碟的攻擊者在沒有主金鑰的情況下什麼也讀不到。這也意味著糾刪碼的數學運算在加密位元組上進行，這沒問題，因為糾刪碼不在乎位元組的意義。但它有營運上的含意：如果你丟了主金鑰，你就丟了資料，即使每個 shard 都完好無損。備份金鑰設定跟備份磁碟一樣重要。

SSE-S3 不是唯一選項，而差異很重要。SSE-KMS 把金鑰管理交給外部金鑰管理服務，所以主金鑰住在 MinIO 之外，可以獨立輪替、稽核、撤銷——對要求職責分離的法規很有用。SSE-C 是另一個極端：客戶端在每個請求上提供金鑰，MinIO 只用它暫時加密或解密，從不儲存；客戶端金鑰一丟，資料就沒了。客戶端加密把工作完全移出伺服器，所以 MinIO 只看得到密文，甚至無法告訴你 object 裡有什麼。正確選擇取決於你的威脅模型：SSE-S3 防被偷的磁碟，SSE-KMS 防被入侵的 MinIO 管理員，客戶端加密則完全防被入侵的伺服器。

關於 metadata 有個微妙的重點：用 SSE-S3 時，object 的 key、大小和使用者 metadata 對任何有 bucket 存取權的人仍然可見，因為只有 object 的「本體」被加密。如果你的檔名本身敏感（例如 `patients/john-doe-mri.dcm`），靜態加密並不會把它們藏起來。這就是為什麼有些團隊把 SSE 跟 key 混淆結合——用隨機 UUID 存 object，把真名放在另一個資料庫。這也是為什麼對一個加密的 object 跑 `mc stat` 仍然顯示它的大小和 key；加密是關於位元組，不是關於目錄。

最後，注意效能和相容性的邊緣。加密在每次讀寫都增加 CPU 成本，這在高吞吐叢集上有影響；有 AES-NI 的現代 CPU 讓它很便宜，但不是免費。有些 S3 功能跟加密互動起來很彆扭——例如對加密 object 做 range 請求，需要伺服器解密並重新加密相關區塊，而某些 checksum 標頭指的是明文，不是密文。Multipart 上傳獨立加密每個 part，然後把 part 串接起來；結果 object 仍然正確加密，但每個 part 的資料金鑰是分開管理的。這些都不是避免 SSE-S3 的理由，但都是先測試你特定工作負載——尤其大 object、range 讀取和 multipart——再假設加密是無操作的理由。

## Key Takeaway

SSE-S3 encrypts object bodies before erasure coding, so stolen drives yield ciphertext — but the master key becomes a single point of loss, and object keys and metadata remain visible.

## Related Concepts
- Client-side encryption and SSE-KMS
- The data path: how a PUT becomes bytes on disk

## Diagram
```mermaid
flowchart TD
    A[Client sends plain bytes over TLS] --> B[MinIO receives object]
    B --> C[Derive unique data key per object]
    C --> D[Encrypt object with data key]
    D --> E[Store encrypted data key in metadata]
    E --> F[Split ciphertext into shards]
    F --> G[Compute parity and distribute shards]
    G --> H[Read path unwraps key and decrypts]
```
