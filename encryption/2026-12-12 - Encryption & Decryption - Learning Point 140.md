---
title: "2026-12-12 - Encryption & Decryption - Learning Point 140"
tags:
  - learning
  - encryption
created: 2026-12-12
---

# Encryption Under Interruption: Partial Writes, Rollback, and the Crash-Consistency Problem

## English

A ciphertext is usually produced by a running program that can be interrupted at any moment — by a power loss, a kernel panic, a container being killed, a network timeout, or an operator hitting Ctrl-C. Encryption tutorials rarely mention this, but crash consistency is one of the hardest parts of building a real encrypted storage system, and getting it wrong turns a confidentiality feature into a data-loss incident.

Consider the simplest case: a program reads a plaintext file, encrypts it, and writes the ciphertext back to the same path. If the process crashes after truncating the file but before writing the full ciphertext, the file is now empty or partially written. The plaintext is gone (it was truncated), and the ciphertext is invalid (it was cut off mid-write). This is not a cryptographic failure — the cipher was fine — but it is a catastrophic data-loss event that a naive implementation will produce. The standard fix is the write-temp-then-rename pattern: write the new ciphertext to a temporary file in the same directory, fsync it to force it to disk, then atomically rename it over the original. On POSIX filesystems, rename within a directory is atomic, so a reader either sees the old file or the new one, never a half-written mixture.

Large files complicate this because they cannot be rewritten atomically in a single rename. Encrypting a 500 GB file means streaming the plaintext through the cipher and writing ciphertext incrementally. If the process dies at 60%, you have a 300 GB partial ciphertext that is useless — you cannot decrypt a truncated AEAD stream because the authentication tag is at the end and covers the whole message. Some systems solve this by chunking: split the plaintext into fixed-size chunks, encrypt each chunk independently with its own nonce and tag, and record the chunk index in the associated data so chunks cannot be reordered or dropped. Then a crash leaves some chunks written and others missing, and the reader can detect the gap by looking at the chunk indices. This is how many large-scale storage systems handle encrypted objects.

Rollback is the other half of the problem. Suppose you encrypt a database record, then the database crashes and recovers from a journal that contains the old ciphertext. The recovered state is consistent but stale — it does not reflect the most recent write. For encrypted data, this matters more than for plaintext because the old ciphertext decrypts to the old plaintext, and the application may not realise it is looking at stale data. Some systems attach a monotonically increasing version number or a timestamp to each ciphertext and reject anything older than the last known version, which turns a silent rollback into a loud error. The version must be inside the authenticated data, not just alongside the ciphertext, or an attacker can roll it back too.

There is also the question of what happens to the plaintext in memory during a crash. When a process dies, its memory pages are reclaimed by the kernel, but they may be written to swap or captured in a core dump. If the plaintext was a decrypted secret — a session key, a password, a private record — that secret may now be sitting in a swap file or a crash dump on disk, unencrypted. Serious systems disable core dumps for processes that handle secrets, mlock their memory pages so they cannot be swapped, and zero out buffers before freeing them. None of these are full protections (the kernel may copy pages for other reasons), but they raise the cost of accidental disclosure.

Finally, consider the interaction with replication and backups. If you encrypt a file, then replicate the ciphertext to three nodes, and one node crashes mid-replication, you may end up with three different versions of the ciphertext — one old, one new, one partial. A reader that picks a random replica may get any of them. The fix is to make the ciphertext self-describing: include a version byte, a key ID, and a content hash in the authenticated header, so that a reader can tell whether two ciphertexts are the same version and whether a partial write is detectable. This is the same principle as the write-temp-then-rename pattern, applied at the level of the whole storage system. The general lesson is that encryption does not exist in a vacuum — it lives inside a system that can fail at any point, and the encryption layer must be designed so that every failure mode is detectable rather than silently corrupting data.

## 中文

一條密文通常係由一個執行緊嘅程式產生，而呢個程式可以喺任何一刻被中斷 — 停電、kernel panic、container 被 kill、network timeout，或者操作員撳 Ctrl-C。加密教學好少提到呢點，但係 crash consistency 係建立真正加密儲存系統最難嘅部分之一，搞錯咗就會將一個機密性功能變成資料丟失事件。

考慮最簡單嘅情況：一個程式讀取明文件案、加密佢，然後將密文寫返同一個路徑。如果 process 喺 truncate 咗個檔案之後、但係未寫完完整密文之前 crash，個檔案而家係空嘅或者只寫咗一部分。明文冇咗（因為被 truncate 咗），而密文係無效嘅（因為寫到一半被截斷）。呢個唔係加密失敗 — 密碼本身冇問題 — 但係呢個係一個災難性嘅資料丟失事件，而天真嘅實作就會產生呢個結果。標準嘅修正方法係 write-temp-then-rename 模式：將新密文寫去同一個目錄入面嘅臨時檔案、fsync 強制寫入磁碟、然後 atomically rename 覆蓋原本嘅檔案。喺 POSIX 檔案系統上面，同一個目錄入面嘅 rename 係 atomic 嘅，所以讀者要麼見到舊檔案、要麼見到新檔案，永遠唔會見到寫到一半嘅混合物。

大檔案會令呢件事複雜化，因為佢哋唔可以喺單一 rename 入面 atomically 重寫。加密一個 500 GB 嘅檔案意味著要將明文串流過密碼並且增量咁寫密文。如果 process 喺 60% 嗰陣死咗，你就有 300 GB 嘅部分密文，完全冇用 — 你冇辦法解密一條被截斷嘅 AEAD stream，因為 authentication tag 喺最後，而且覆蓋成條訊息。有啲系統用 chunking 解決：將明文切成固定大小嘅 chunk、每個 chunk 用自己嘅 nonce 同 tag 獨立加密、並且喺 associated data 入面記錄 chunk index，咁 chunk 就唔可以被重排或者丟棄。咁樣 crash 之後會留下部分 chunk 寫咗、部分未寫，而讀者可以透過 chunk index 偵測到缺口。好多大型儲存系統就係咁樣處理加密物件。

Rollback 係問題嘅另一半。假設你加密咗一條資料庫記錄，然後資料庫 crash，由一個包含舊密文嘅 journal 恢復。恢復咗嘅狀態係一致但係過時嘅 — 佢唔反映最新嘅寫入。對於加密資料，呢點比明文更加重要，因為舊密文解密出嚟係舊明文，而應用程式可能唔知道佢睇緊過時資料。有啲系統會喺每條密文附加一個單調遞增嘅版本號或者 timestamp，並且拒絕任何比最後已知版本舊嘅嘢，咁就將一個靜默 rollback 變成一個響亮嘅錯誤。版本號必須喺 authenticated data 入面，而唔係只係喺密文隔籬，否則攻擊者連版本號都可以 rollback。

仲有一個問題：crash 嗰陣記憶體入面嘅明文會點。當一個 process 死咗，佢嘅記憶體頁會被 kernel 回收，但係佢哋可能會被寫入 swap 或者被捕獲喺 core dump 入面。如果明文係一個解密咗嘅秘密 — 一條 session key、一個密碼、一條私人記錄 — 嗰個秘密而家可能喺磁碟上面嘅 swap file 或者 crash dump 入面，未加密。認真嘅系統會為處理秘密嘅 process 停用 core dump、mlock 佢哋嘅記憶體頁令佢哋唔可以被 swap、並且喺 free 之前將 buffer 清零。呢啲都唔係完全嘅保護（kernel 可能因為其他原因複製頁），但係佢哋提高咗意外洩漏嘅成本。

最後，考慮同 replication 同 backup 嘅互動。如果你加密一個檔案、然後將密文複製去三個節點、而其中一個節點喺 replication 中途 crash，你可能會得到三個唔同版本嘅密文 — 一個舊、一個新、一個部分。隨機揀一個 replica 嘅讀者可能會攞到任何一個。修正方法係令密文自我描述：喺 authenticated header 入麵包含 version byte、key ID 同 content hash，咁讀者就可以分辨兩條密文係咪同一個版本、以及部分寫入係咪可偵測。呢個同 write-temp-then-rename 模式係同一個原則，只不過應用喺整個儲存系統嘅層面。一般嘅教訓係：加密唔存在於真空 — 佢活喺一個隨時可能失敗嘅系統入面，而加密層必須設計到每一個失敗模式都係可偵測嘅，而唔係靜默咁損壞資料。

## Key Takeaway

Encryption must be designed for interruption: atomic writes, chunked AEAD with authenticated indices, and version numbers inside the authenticated data turn crashes and rollbacks into detectable failures instead of silent corruption.

## Related Concepts
- Encrypting Files and Streams: Chunking, Seeking, and the Cost of Large Data
- Why Ciphertext Must Be Self-Describing

## Diagram
```mermaid
flowchart TD
    A[Read plaintext file] --> B[Encrypt plaintext]
    B --> C[Write ciphertext to temp file]
    C --> D[Fsync temp file to disk]
    D --> E[Atomic rename over original]
    E --> F[Reader sees old or new]
    C --> G[Crash before rename]
    G --> H[Partial ciphertext data loss]
```
