---
title: "2026-12-04 - Encryption & Decryption - Learning Point 116"
tags:
  - learning
  - encryption
created: 2026-12-04
---

# What Happens When the Key Is Wrong: Silent Garbage Versus Loud Failure

## English

Here is a question that separates toy cryptography from production cryptography: when you decrypt with the wrong key, what should happen? The naive answer is 'you get garbage'. That is true for unauthenticated encryption modes, and it is a serious problem. If you decrypt AES-CBC ciphertext with the wrong key, the block cipher will happily produce output — it has no way to know the key is wrong. You get random-looking bytes, and your program must somehow decide whether those bytes are a valid message. If your code says 'looks fine, here is your data', you have just handed an attacker a way to feed you arbitrary ciphertext and observe how you react. This is the seed of many real attacks, including padding oracles and format oracles.

Authenticated encryption changes the picture completely. With AES-GCM or ChaCha20-Poly1305, decryption computes a tag over the ciphertext and the associated data, and compares it to the tag that came with the message. If the key is wrong, the tag will not match, and the correct behavior is to fail loudly and return nothing — not a partial plaintext, not a warning, not a 'close enough'. The API should refuse to give you any plaintext at all when authentication fails. This is a deliberate design choice: it means an attacker who tampers with ciphertext or guesses keys learns only 'failed', not 'here is what your tampered input decrypted to'. The distinction between 'return garbage' and 'return an error' is the difference between a system that leaks information and one that does not.

The subtlety is in how you fail. If your error messages differ — 'bad tag' versus 'bad padding' versus 'unknown key' — you may have just rebuilt the oracle you were trying to avoid. A padding oracle attack works precisely because the server says one thing when padding is wrong and another when padding is right. Similarly, timing differences between 'wrong key' and 'right key but bad tag' can leak information. The safe pattern is a single, uniform failure: one error type, one message, one code path, and ideally constant-time comparison of the tag so the time taken does not depend on how many bytes matched. This is why cryptographic libraries expose a single 'authentication failed' exception rather than detailed diagnostics.

There is also the question of what to do with the key itself. If the decryptor's keyring does not contain the key identifier in the header, that is a different failure from 'key found but tag mismatch'. The first means 'I cannot even attempt this', the second means 'I attempted it and it is wrong or tampered'. Collapsing these into one error is often the right call for the caller, but internally you should log them separately so operators can tell a misconfigured keyring from an attack. The caller sees a uniform 'decryption failed'; the operator sees enough detail to debug. This separation of concerns — uniform outward, informative inward — is a recurring pattern in secure systems.

Finally, consider the case where the key is correct but the data is corrupt. A flipped bit in storage, a truncated file, a network glitch — these should also produce a clean failure, not a partial decryption that the application then acts on. This is why streaming decryption must buffer carefully: you cannot hand the application the first megabyte of plaintext before you have verified the tag over the whole message, or you have recreated the unauthenticated problem. Some formats solve this with per-chunk tags, so each chunk can be verified before being released, at the cost of slightly larger overhead. The general principle stands: decryption should either produce a fully verified plaintext or a clear failure, and never a plausible-looking guess.

## 中文

有一個問題能把玩具密碼學和生產級密碼學分開：當你用錯鑰匙解密時，應該發生什麼事？天真的答案是「你會得到亂碼」。對未驗證的加密模式而言這是真的，而這正是嚴重的問題。如果你用錯鑰匙去解 AES-CBC 密文，區塊加密器會照樣產出結果——它根本無法知道鑰匙錯了。你得到看起來隨機的位元組，而你的程式必須自己想辦法判斷這些位元組是不是有效訊息。如果你的程式說「看起來沒問題，這是你的資料」，你就等於給了攻擊者一條路：餵你任意密文，觀察你怎麼反應。這是許多真實攻擊的種子，包括填充預言機與格式預言機。

驗證加密徹底改變了局面。用 AES-GCM 或 ChaCha20-Poly1305 時，解密會對密文與附加資料算出一個標籤，再和訊息帶來的標籤比對。如果鑰匙錯了，標籤不會吻合，正確行為是大聲失敗、什麼都不回傳——不是部分明文，不是警告，也不是「差不多啦」。驗證失敗時，API 應該拒絕給你任何明文。這是刻意的設計選擇：它讓竄改密文或猜鑰匙的攻擊者只學到「失敗」，而不是「你這段被竄改的輸入解密出來長這樣」。「回傳亂碼」與「回傳錯誤」之間的差別，就是會洩漏資訊的系統與不會洩漏資訊的系統之間的差別。

微妙之處在於你怎麼失敗。如果你的錯誤訊息有分別——「標籤錯誤」對「填充錯誤」對「未知鑰匙」——你可能剛剛把你本想避免的預言機重新造了出來。填充預言機攻擊之所以成立，正是因為伺服器在填充錯誤時說一種話、填充正確時說另一種話。同樣地，「鑰匙錯」與「鑰匙對但標籤錯」之間的時序差異也可能洩漏資訊。安全的模式是單一、一致的失敗：一種錯誤類型、一種訊息、一條程式路徑，而且標籤比對最好用常數時間，讓耗時不取決於有多少位元組吻合。這就是為什麼密碼學函式庫通常只拋出單一的「驗證失敗」例外，而不是詳細診斷。

還有鑰匙本身的問題。如果解密器的金鑰環裡沒有標頭寫的那個鑰匙識別碼，那是和「找到鑰匙但標籤不符」不同的失敗。前者是「我連試都試不了」，後者是「我試了，結果是錯的或被竄改」。對呼叫者而言，把這兩種合併成一個錯誤往往是對的；但在內部你應該分開記錄，讓維運人員能分辨是金鑰環設定錯了還是遭到攻擊。呼叫者看到一致的「解密失敗」；維運人員看到足夠除錯的細節。這種「對外一致、對內詳盡」的分工，是安全系統裡反覆出現的模式。

最後想想鑰匙正確但資料損壞的情況。儲存時翻了一個位元、檔案被截斷、網路出錯——這些也應該產生乾淨的失敗，而不是讓應用程式拿到部分解密結果然後據此行動。這就是為什麼串流解密必須小心緩衝：你不能在驗證完整訊息的標籤之前，就把第一個百萬位元組的明文交給應用程式，否則你就重現了未驗證的問題。有些格式用每塊標籤來解決，讓每一塊在被釋出前都能先驗證，代價是稍微多一點額外開銷。通則不變：解密要嘛產出完整驗證過的明文，要嘛明確失敗，絕不產出看起來很像的猜測。

## Key Takeaway

Authenticated decryption must fail uniformly and loudly on a wrong key or tampered data, because returning plausible garbage or detailed error messages turns the decryptor into an oracle that leaks information.

## Related Concepts
- Authenticated encryption failure modes
- Padding oracle attacks

## Diagram
```mermaid
flowchart TD
    A[Ciphertext and Key] --> B{Encryption Mode}
    B --> C[Unauthenticated Mode]
    B --> D[Authenticated Mode]
    C --> E[Decrypt Produces Garbage]
    E --> F[Program Guesses Validity]
    F --> G[Oracle Leak Risk]
    D --> H[Tag Check Fails]
    H --> I[Loud Error No Plaintext]
```
