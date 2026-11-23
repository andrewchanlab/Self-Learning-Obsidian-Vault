---
title: "2026-11-20 - Encryption & Decryption - Learning Point 73"
tags:
  - learning
  - encryption
created: 2026-11-20
---

# Decryption Is Not the Inverse of Encryption: Why the Key Is the Whole Story

## English

It is tempting to imagine decryption as pressing Ctrl+Z on encryption, but the two operations are asymmetric in ways that matter. Encryption takes plaintext of arbitrary length and produces ciphertext; decryption takes ciphertext and a key and must return exactly the original plaintext, or fail loudly. In a well-designed scheme, the decryption function is not a simple reversal of the encryption steps — it uses the same key schedule and round keys in the opposite order, and for block ciphers like AES the round function itself is not self-inverse, so decryption requires a distinct inverse round.

This asymmetry has practical consequences. First, decryption is where most real-world attacks land, because it is the only place where the key touches attacker-controlled data and where the result is checked against a known format. Padding oracle attacks, for example, exploit the fact that a decryption routine may reveal — through timing, error messages, or differing behaviour — whether the padding was valid. The attack does not break AES; it breaks the way the system handles decryption failures.

Second, decryption must be authenticated. If you decrypt and then check integrity, you have already processed attacker-controlled plaintext. The correct order (encrypt-then-MAC, or AEAD which does this internally) is to verify the tag first and only then produce plaintext. This is why libraries expose high-level APIs like AES-GCM decrypt that return either the plaintext or an error, and discourage hand-rolled composition of cipher and MAC.

Third, decryption is where key management becomes concrete. To decrypt a file years later, you need the exact key, the exact algorithm, the exact mode, the nonce/IV, and any associated data — if any of these is lost, the ciphertext is unrecoverable. This is why real systems store a small header alongside ciphertext: a version byte, an algorithm identifier, the nonce, and sometimes the key identifier. Reading that header is part of decryption, and getting it wrong is one of the most common operational failures.

Finally, decryption is a trust boundary. Once plaintext exists in memory, it can be swapped to disk, captured in a crash dump, or leaked through a buffer over-read. Secure systems minimise the window in which plaintext exists, zero buffers after use, and avoid logging decrypted content. The lesson is that decryption is not a mirror image of encryption — it is the point where the cryptographic contract is tested, and where most systems actually fail.

## 中文

好容易會想像解密就係喺加密度撳 Ctrl+Z，但呢兩個操作其實有好多重要嘅唔對稱。加密接收任意長度嘅明文並產生密文；解密接收密文同密鑰，必須準確返回原本嘅明文，否則就要大聲報錯。喺設計良好嘅方案入面，解密函數唔係加密步驟嘅簡單倒轉——佢用同一個密鑰調度同輪密鑰，但次序相反；而對於 AES 呢類分組密碼，輪函數本身唔係自逆嘅，所以解密需要一個獨立嘅逆輪。

呢種唔對稱有實際後果。第一，大部分真實世界嘅攻擊都落喺解密度，因為呢度係密鑰唯一接觸攻擊者控制嘅資料、而結果又要對照已知格式嚟檢查嘅地方。例如填充預言攻擊，就係利用解密程序可能透過時間差、錯誤訊息或者唔同行為，洩露填充係咪有效。呢個攻擊唔係破解咗 AES，而係破解咗系統處理解密失敗嘅方式。

第二，解密必須經過認證。如果你先解密再檢查完整性，你已經處理咗攻擊者控制嘅明文。正確次序（先加密後 MAC，或者 AEAD 內部已經做咗）係先驗證標籤，然後才產生明文。呢個就係點解函式庫會提供好似 AES-GCM 解密咁嘅高階 API，直接返回明文或者錯誤，並勸你唔好自己手動組合密碼同 MAC。

第三，解密係密鑰管理變得具體嘅地方。要喺幾年後解密一個檔案，你需要準確嘅密鑰、準確嘅演算法、準確嘅模式、nonce/IV，同埋任何關聯資料——缺少任何一樣，密文就無法復原。呢個就係點解真實系統會喺密文旁邊儲存一個細細嘅標頭：版本位元組、演算法識別碼、nonce，有時仲有密鑰識別碼。讀取呢個標頭係解密嘅一部分，讀錯咗係最常見嘅運維失誤之一。

最後，解密係一個信任邊界。一旦明文存在於記憶體，佢就可能被交換到磁碟、被 crash dump 捕捉，或者透過緩衝區越界讀取洩露。安全系統會盡量縮短明文存在嘅時間窗口，用完之後將緩衝區清零，並避免記錄解密後嘅內容。教訓係：解密唔係加密嘅鏡像——佢係密碼學契約受到考驗嘅地方，亦係大部分系統真正失敗嘅地方。

## Key Takeaway

Decryption is a distinct, attacker-facing operation where authentication order, header parsing, and memory hygiene decide whether a system is actually secure.

## Related Concepts
- Padding oracle attacks
- Encrypt-then-MAC

## Diagram
```mermaid
flowchart TD
    A[Ciphertext and Key] --> B[Verify Tag First]
    B --> C{Tag Valid}
    C -->|No| D[Fail Loudly]
    C -->|Yes| E[Inverse Rounds with Key Schedule]
    E --> F[Recovered Plaintext]
    F --> G[Check Known Format]
    G --> H[Use or Reject]
```
