---
title: "2026-12-09 - Encryption & Decryption - Learning Point 131"
tags:
  - learning
  - encryption
created: 2026-12-09
---

# Decryption Under Adversarial Input: Parsing Untrusted Ciphertext Safely

## English

Ciphertext arrives from the network, from disk, from a user upload, from another service — in every case it is attacker-controlled bytes until proven otherwise. A decryptor is therefore a parser of untrusted input, and it must be written with the same paranoia as an image decoder or a PDF reader. The failure mode is subtle: the cryptographic check happens at the end, but the parser has already walked the structure, allocated buffers, and possibly branched on values derived from the attacker's bytes. If the parser crashes, hangs, or leaks a distinguishable error before the tag check ever runs, the cipher is irrelevant — the attacker won the game in the parsing layer.

The first rule is to validate lengths before trusting them. A header might claim a 64-byte nonce and a 1-megabyte ciphertext; if the actual buffer is 100 bytes, reject immediately rather than allocating a megabyte and then reading past the end. Every length field should be checked against the remaining input size using saturating arithmetic, and the sum of all declared field lengths should be compared to the total buffer length before any copying happens. This is basic defensive parsing, but it is skipped surprisingly often because developers assume 'the ciphertext is produced by our own code, so it must be well-formed'. In a threat model where the attacker can craft ciphertexts, that assumption is false by construction.

The second rule is to authenticate before you act. With AEAD, the tag covers the ciphertext and the AAD, so the correct order is: parse the header, locate the tag and ciphertext, verify the tag, and only then interpret the plaintext. If you decrypt first and parse the plaintext second — for example, deserializing JSON or protobuf before checking the tag — you have handed the attacker a parser that runs on data they effectively control (because they can tamper with the ciphertext and hope the tag check is delayed). The whole point of encrypt-then-MAC and AEAD is to make the tag check the gatekeeper, not an afterthought.

The third rule is to bound resource usage. An attacker who can submit ciphertexts can submit many of them, and a decryptor that allocates memory proportional to a claimed length, or that performs expensive key derivation per request, becomes a denial-of-service amplifier. Set hard caps on ciphertext size, on plaintext size, and on the number of decryption attempts per identity per unit time. These limits are part of the cryptographic design, not an operational afterthought, because they determine whether the attacker can afford to run an oracle attack at all.

Finally, treat the plaintext as hostile too. Once decryption succeeds, the output is data that an attacker chose (if they crafted the ciphertext) or data from a compromised source (if the key leaked). Deserializing it, executing it, or feeding it to a template engine without validation turns a confidentiality problem into a remote code execution problem. The safe pattern is: verify tag, decrypt, then validate the plaintext against a strict schema before any interpretation. The cipher guarantees that the bytes are authentic to whoever holds the key — it does not guarantee that they are safe to process.

## 中文

密文嚟自網絡、嚟自磁碟、嚟自用戶上載、嚟自另一個服務——喺每一個情況，喺證明唔係之前，佢都係攻擊者控制嘅位元組。所以解密器係一個處理不受信任輸入嘅解析器，必須用同影像解碼器或者 PDF 閱讀器一樣嘅偏執去寫。失敗模式好微妙：密碼學檢查喺最後先做，但解析器已經行過結構、分配咗緩衝區、甚至根據攻擊者位元組推導出嚟嘅值分枝。如果解析器喺 tag 檢查未跑之前就崩潰、卡住、或者洩漏可區分嘅錯誤，密碼就無關重要——攻擊者喺解析層已經贏咗。

第一條規則係信長度之前先驗證長度。標頭可能聲稱有 64 bytes nonce 同 1 MB 密文；如果實際緩衝區得 100 bytes，即刻拒絕，而唔係分配 1 MB 然後讀過尾。每個長度欄位都要用飽和運算同剩餘輸入大小對照檢查，所有聲稱欄位長度嘅總和要喺任何複製發生之前同總緩衝區長度比較。呢啲係基本防禦性解析，但出奇地經常被跳過，因為開發者假設「密文係我哋自己程式碼產生，一定格式良好」。喺攻擊者可以偽造密文嘅威脅模型入面，呢個假設喺定義上就係假嘅。

第二條規則係行動之前先認證。用 AEAD 時，tag 覆蓋密文同 AAD，所以正確次序係：解析標頭、定位 tag 同密文、驗證 tag、然後先至解讀明文。如果你先解密再解析明文——例如喺檢查 tag 之前反序列化 JSON 或 protobuf——你就送咗一個解析器畀攻擊者，而佢跑喺攻擊者實際上控制嘅資料上面（因為佢可以篡改密文，希望 tag 檢查延遲）。先加密後 MAC 同 AEAD 嘅重點就係令 tag 檢查做守門人，而唔係後補。

第三條規則係限制資源使用。可以提交密文嘅攻擊者可以提交好多個，而一個按聲稱長度分配記憶體、或者每個請求都做昂貴密鑰推導嘅解密器，就變成阻斷服務放大器。對密文大小、明文大小、同每個身份每單位時間嘅解密嘗試次數設硬上限。呢啲限制係密碼學設計嘅一部分，唔係營運後補，因為佢哋決定咗攻擊者負唔負擔得起跑預言機攻擊。

最後，將明文都當成有敵意。解密成功之後，輸出係攻擊者揀嘅資料（如果佢偽造密文）或者嚟自已淪陷來源嘅資料（如果密鑰洩漏）。未經驗證就反序列化佢、執行佢、餵佢畀模板引擎，就將機密性問題變成遠端程式碼執行問題。安全模式係：驗證 tag、解密、然後喺任何解讀之前用嚴格 schema 驗證明文。密碼保證位元組對持有密鑰嘅人嚟講係真實嘅——佢唔保證處理佢哋係安全嘅。

## Key Takeaway

The decryptor is a parser of untrusted bytes, so validate lengths, verify the tag before acting, bound resources, and treat the resulting plaintext as hostile input too.

## Related Concepts
- Decryption Is an Attack Surface
- The Decryption Path Is Where Systems Break

## Diagram
```mermaid
flowchart TD
    A[Receive ciphertext bytes] --> B[Validate declared lengths]
    B --> C[Check sums against buffer size]
    C --> D[Parse header and locate tag]
    D --> E[Verify authentication tag]
    E --> F[Interpret plaintext]
    B --> G[Reject malformed input]
    C --> G
    E --> G
```
