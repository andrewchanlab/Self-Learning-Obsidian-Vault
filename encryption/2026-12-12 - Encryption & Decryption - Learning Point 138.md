---
title: "2026-12-12 - Encryption & Decryption - Learning Point 138"
tags:
  - learning
  - encryption
created: 2026-12-12
---

# Why Ciphertexts Are Fragile: Bit Errors, Corruption, and the Cost of Not Noticing

## English

A ciphertext is not a document you can edit; it is a rigid mathematical object where every bit is load-bearing. In a modern block cipher like AES, a single flipped bit in the input spreads through multiple rounds of substitution and permutation until, by the final round, roughly half the output bits differ. This is the avalanche effect, and it means that corruption does not degrade gracefully — it destroys everything downstream. If you flip one bit in an AES-GCM ciphertext block, the corresponding plaintext block becomes unrecognisable garbage, and because GCM authenticates the whole message, the tag check will fail and the entire decryption will be rejected. Compare this to a JPEG image: damage a few bytes and you get a glitchy stripe, but the rest of the picture survives. Encrypted data has no such resilience, because the cipher deliberately removed all structure that would let a reader localise damage.

This fragility is a feature, not a bug. If an attacker could flip bits in a ciphertext and predictably alter the plaintext, they could mount a malleability attack — for example, changing a bank transfer amount by XORing a known value into the ciphertext. Authenticated encryption (AEAD) schemes like AES-GCM and ChaCha20-Poly1305 exist precisely to detect this: any modification, however small, causes the authentication tag to fail and the decryptor to reject the message outright. The system should never return partial plaintext on a failed tag check, because that partial output is attacker-influenced data.

In practice, corruption comes from many sources: a failing disk sector, a truncated network packet, a bug in a chunking routine, a bit flip from cosmic rays in a data centre, or a programmer who wrote the ciphertext to a file opened in text mode and let newline translation mangle the bytes. Storage systems handle this with checksums at the filesystem or object-store level (for example, ZFS block checksums or S3 ETags), but those checksums protect the ciphertext blob, not the plaintext semantics. If your ciphertext is corrupted, you generally cannot recover the plaintext — you can only detect the problem and fall back to a backup or a re-encryption from the original source.

A subtle trap is partial-write scenarios. If a process crashes halfway through writing a new ciphertext over an old one, you can end up with a file that is neither the old nor the new version — a Frankenstein blob that fails authentication. Serious systems avoid this with atomic rename (write to a temp file, fsync, then rename over the target) or with append-only logs and versioned object storage. The lesson is that encryption does not just protect confidentiality; it converts every write into an all-or-nothing operation, and the surrounding system must be designed to respect that.

Finally, consider the human side. Because ciphertext is opaque, a corrupted ciphertext is indistinguishable from a valid one by inspection. You cannot open it in a text editor and see that something is wrong. This means error handling must be explicit: every decryption call should be checked, every failure should be logged with enough context to diagnose (key ID, ciphertext length, tag mismatch), and no code path should silently substitute an empty string or a default value for a failed decryption. Silent failure is how encrypted backups become unreadable for years before anyone notices.

## 中文

密文唔係一份你可以隨便編輯嘅檔案，而係一個 rigid 嘅數學物件，每一個 bit 都係承重嘅。喺現代分組密碼例如 AES 入面，輸入入面單單一個 bit 翻轉，會經由多輪 substitution 同 permutation 擴散開去，去到最後一輪，輸出大約有一半 bit 會唔同。呢個就係 avalanche effect（雪崩效應），意思係損壞唔會 gracefully 咁退化 — 而係會摧毀下游所有嘢。如果你喺 AES-GCM 密文區塊入面翻轉一個 bit，對應嘅明文區塊就會變成認唔出嘅亂碼，而且因為 GCM 會認證成條訊息，tag 檢查會失敗，成個解密會被拒絕。同 JPEG 圖片比較：壞幾個 byte 你會見到一條 glitch 嘅條紋，但係其餘畫面仍然生存。加密資料冇呢種韌性，因為密碼刻意移除咗所有可以令讀者定位損壞嘅結構。

呢種脆弱性係特性，唔係 bug。如果攻擊者可以翻轉密文入面嘅 bit 並且可預測咁改變明文，佢就可以發動 malleability attack（可塑性攻擊）— 例如將一個已知數值 XOR 入密文，去改動銀行轉賬金額。Authenticated encryption（AEAD）方案例如 AES-GCM 同 ChaCha20-Poly1305 就係正正為咗偵測呢樣嘢而存在：任何改動，無論幾細，都會令 authentication tag 驗證失敗，解密器會直接拒絕條訊息。系統喺 tag 檢查失敗嗰陣，永遠唔應該回傳部分明文，因為嗰啲部分輸出係受攻擊者影響嘅資料。

喺實際情況，損壞來源好多：壞咗嘅磁碟 sector、被截斷嘅網路封包、chunking 程式嘅 bug、資料中心入面宇宙射線引致嘅 bit flip，或者一個程式員用 text mode 開檔寫密文，令 newline 轉換搞亂咗啲 byte。儲存系統會用檔案系統或者 object-store 層面嘅 checksum（例如 ZFS block checksum 或者 S3 ETag）去處理，但係嗰啲 checksum 保護嘅係密文 blob，唔係明文語義。如果你嘅密文損壞咗，你一般冇辦法還原明文 — 你只能夠偵測到問題，然後 fallback 去 backup 或者由原本嘅來源重新加密。

一個微妙嘅陷阱係 partial-write 情境。如果一個 process 喺寫緊新密文覆蓋舊密文嘅中途 crash，你可能會得到一個既唔係舊版本又唔係新版本嘅檔案 — 一個 Frankenstein blob，會令 authentication 失敗。認真嘅系統會用 atomic rename（寫去 temp file、fsync、然後 rename 覆蓋目標）或者用 append-only log 同 versioned object storage 去避免呢個問題。教訓係：加密唔單止保護機密性；佢將每一次寫入變成 all-or-nothing 嘅操作，而周圍嘅系統必須設計到尊重呢一點。

最後，考慮人嘅一面。因為密文係不透明嘅，一個損壞咗嘅密文同一個有效嘅密文，用肉眼係分唔出嘅。你唔可以喺 text editor 開啟佢然後見到有嘢唔妥。呢個意味著錯誤處理必須明確：每一個解密呼叫都應該被檢查，每一個失敗都應該連同足夠嘅 context 記錄落嚟診斷（key ID、密文長度、tag mismatch），而且冇任何 code path 應該喺解密失敗嗰陣靜靜雞用空字串或者預設值代替。Silent failure 就係咁樣令加密備份變成幾年都冇人發現讀唔到嘅死檔。

## Key Takeaway

Ciphertext has no graceful degradation: every bit matters, so systems must treat decryption as all-or-nothing and never silently substitute defaults for a failed tag check.

## Related Concepts
- Authenticated Encryption (AEAD)
- Malleability and Bit-Flipping Attacks

## Diagram
```mermaid
flowchart TD
    A[Ciphertext Bit Flip] --> B[Avalanche Effect]
    B --> C[Plaintext Block Garbage]
    C --> D[Auth Tag Fails]
    D --> E[Whole Message Rejected]
    A --> F[No Graceful Degradation]
    F --> G[Structure Removed by Cipher]
    G --> H[Malleability Attack Prevented]
```
