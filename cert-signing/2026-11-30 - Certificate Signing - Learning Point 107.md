---
title: "2026-11-30 - Certificate Signing - Learning Point 107"
tags:
  - learning
  - cert-signing
created: 2026-11-30
---

# Signed but Not Served: The Gap Between What the CA Signed and What Your Server Actually Sends

## English

There is a subtle but important distinction between the certificate the CA signed and the certificate your server actually presents on the wire. They are usually the same bytes, but not always, and the gap between them is a rich source of confusing failures. Understanding the gap means understanding what the server is responsible for assembling.

When a CA signs a certificate, it produces a single X.509 object: the leaf. That object contains the subject's name, public key, extensions, and the CA's signature. It does not contain the intermediate certificate that signed it, and it certainly does not contain the root. Yet a client verifying the connection needs the intermediate to build a path from the leaf up to a root it already trusts. So the server must send the leaf plus the intermediate — a chain — even though the CA only signed the leaf. The chain is assembled by the server operator, not by the CA.

This is why 'the certificate is fine but the browser says it's not' is such a common complaint. The leaf may be valid, correctly signed, and unexpired, but if the server sends only the leaf, the client has to guess at or fetch the intermediate, and many clients will simply fail. Conversely, sending the root is usually harmless but wasteful, and sending the chain in the wrong order (root first, leaf last) can confuse some clients. The signed object is one thing; the served bundle is another.

A second gap appears with re-encoding. A certificate can be stored as PEM (base64 text with header lines) or DER (raw binary). These are the same certificate, just wrapped differently. But if a tool re-encodes a certificate and something goes wrong — a stray newline, a truncated base64 block, a mixed line ending — the resulting bytes may parse as something slightly different or fail to parse at all. The signature is over the DER bytes of the TBS structure, so a faithful re-encoding preserves it; a corrupted one does not. This is why byte-exactness matters and why 'just copy the file' is safer than 'paste it into an editor and save'.

A third gap is between the certificate file and what the server process actually loads. Configuration reloads, symlink swaps, and container image rebuilds can all mean the file on disk is not the file in memory. A server that was started before a renewal may still be serving the old certificate until it is reloaded. Checking the certificate from the client side — not from the file on disk — is the only reliable way to know what is actually being served.

The lesson is that 'signed' describes an object, and 'served' describes a runtime behaviour. The CA's job ends at signing. Assembling the chain, encoding it correctly, loading it into the server, and confirming what actually goes out on the wire are all your job, and each one can fail independently of the signature.

## 中文

CA 簽咗嘅憑證，同你部伺服器實際上喺網絡上送出嘅憑證，係兩樣嘢——分別好細但好重要。通常佢哋係同一堆 bytes，但唔一定，而兩者之間嘅落差就係好多令人困惑嘅故障來源。要理解呢個落差，就要理解伺服器要負責組裝啲咩。

當 CA 簽一張憑證，佢產生嘅係單一個 X.509 物件：leaf。嗰個物件包含主體名稱、公鑰、擴展欄位，同埋 CA 嘅簽名。佢唔包含簽佢嘅中繼憑證，更加唔會包含根憑證。但客戶端要驗證連線，就需要中繼憑證先可以砌出一條由 leaf 通到佢已信任嘅根憑證嘅路徑。所以伺服器必須送出 leaf 加中繼憑證——一條鏈——即使 CA 只係簽咗 leaf。條鏈係由伺服器營運者砌嘅，唔係 CA 砌嘅。

呢個就係點解「憑證明明冇問題，但瀏覽器話有問題」咁常見。leaf 可能有效、簽名正確、未過期，但如果伺服器只送 leaf，客戶端就要自己估或者去攞中繼憑證，好多客戶端會索性失敗。反過來講，送埋根憑證通常無害但浪費，而用錯順序送鏈（根憑證行先、leaf 行尾）亦可能搞亂某啲客戶端。已簽署嘅物件係一回事；實際送出嘅 bundle 係另一回事。

第二個落差出現喺重新編碼。一張憑證可以用 PEM（帶標頭行嘅 base64 文字）或者 DER（原始二進位）儲存。佢哋係同一張憑證，只係包裝唔同。但如果某個工具重新編碼時出錯——多咗個換行、base64 區塊被截斷、行尾符號混合——出嚟嘅 bytes 可能解析成稍為唔同嘅嘢，或者完全解析唔到。簽名係針對 TBS 結構嘅 DER bytes，所以忠實嘅重新編碼會保留簽名；損壞嘅就唔會。呢個就係點解 byte 完全一致咁重要，亦係點解「直接複製檔案」比「貼入編輯器再儲存」安全。

第三個落差係憑證檔案同伺服器程序實際載入嘅內容之間。重新載入設定、切換 symlink、重建容器映像，都可能令磁碟上面嘅檔案唔係記憶體入面嗰個。一部喺續期之前啟動嘅伺服器，可能仲送緊舊憑證，直到佢被重新載入為止。由客戶端角度去檢查憑證——而唔係睇磁碟上面嘅檔案——係唯一可靠知道實際送緊咩嘅方法。

教訓就係：「已簽署」描述嘅係一個物件，「已送出」描述嘅係一個執行時行為。CA 嘅工作喺簽名之後就完。砌鏈、正確編碼、載入伺服器、確認實際上咩嘢出咗去網絡，全部都係你嘅工作，而每一項都可以獨立於簽名之外出錯。

## Key Takeaway

The CA signs a single leaf object; assembling the chain, encoding it, loading it, and confirming what the server actually sends are separate jobs that can each fail on their own.

## Related Concepts
- Certificate Chain Assembly
- PEM and DER Encoding

## Diagram
```mermaid
flowchart TD
    A[CA signs leaf certificate] --> B[Leaf X509 object]
    B --> C[Server operator assembles bundle]
    C --> D[Leaf plus intermediate chain]
    C --> E[Leaf only missing intermediate]
    C --> F[Root first wrong order]
    D --> G[Client builds path to trusted root]
    E --> H[Client fails verification]
    F --> H
    G --> I[Handshake succeeds]
```
