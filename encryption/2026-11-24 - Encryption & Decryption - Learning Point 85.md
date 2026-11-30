---
title: "2026-11-24 - Encryption & Decryption - Learning Point 85"
tags:
  - learning
  - encryption
created: 2026-11-24
---

# Key Erasure and the Lifecycle of a Secret in Memory

## English

A key is only secret while it exists. Most discussions of cryptography focus on generating keys and using them, but a surprising number of real compromises come from keys that were supposed to be gone and weren't. When you finish decrypting a file, the plaintext key may still be sitting in a buffer, in a copy the compiler made, in a swap file, in a core dump, or in the memory of a forked child process. Cryptographic hygiene includes deliberately destroying key material when it is no longer needed, and doing so in a way that the operating system and the compiler actually cooperate with.

The naive approach — overwriting the buffer with zeros in a loop — often does not work. An optimising compiler is allowed to notice that the buffer is never read again after the overwrite and eliminate the write entirely, because from the program's point of view it has no observable effect. This is a classic example of the compiler being correct and the programmer being wrong. Languages and libraries therefore provide explicit primitives: C11 added `memset_s`, which the standard requires not to be optimised away, and many crypto libraries ship a `secure_zero` or `explicit_bzero` function with the same guarantee. Using the ordinary `memset` for this purpose is a bug even though it looks right.

Even a correct zeroing routine cannot reach every copy. The OS may have paged the memory to disk (swap), so the secret persists in swap until overwritten. A core dump may capture it. A `fork()` duplicates the address space, so a child process holds its own copy. A garbage-collected language may move the object and leave the old bytes behind. Mitigations include locking memory pages so they cannot be swapped (for example `mlock` on Unix-like systems), disabling core dumps for processes that handle keys, and keeping key material in dedicated, non-copyable structures rather than ordinary strings or byte arrays.

Long-lived secrets deserve even more care. A key that must remain available for hours or days should live in a hardware security module or secure enclave where it can be used without ever being readable by the host's general-purpose memory. When that is not possible, minimise the number of copies, minimise the lifetime, and rotate the key often enough that a leak has bounded value. This connects directly to forward secrecy: if session keys are erased promptly, a later compromise of the machine cannot recover past traffic.

There is a cultural point here too. Key erasure is easy to forget because nothing visibly breaks when you skip it — the program works, the tests pass, and the vulnerability only appears in an incident report months later. Good practice is to make erasure the default in your key-handling types (a wrapper that zeroes on destruction), so that the safe path is also the path of least resistance. The secret's lifetime in memory is part of its security perimeter, just as much as its bit length.

## 中文

金鑰只有在存在時才是秘密。大部分關於密碼學的討論都集中在如何產生金鑰與使用金鑰，但為數不少的實際入侵事故，源於一些「本應已銷毀」卻仍然存在的金鑰。當你解密完一個檔案，明文金鑰可能仍留在緩衝區、編譯器複製出來的副本、置換檔（swap）、核心傾印（core dump），或 fork 出來的子行程記憶體裡。密碼學衛生包括在不再需要時刻意銷毀金鑰材料，而且要用作業系統與編譯器真正配合的方式去做。

最天真的做法——用迴圈把緩衝區覆寫成零——往往行不通。最佳化編譯器有權發現該緩衝區在覆寫之後不再被讀取，於是將整個寫入消除，因為從程式的角度來看它沒有可觀察的效果。這是「編譯器正確、程式設計師錯誤」的經典例子。因此語言與函式庫提供了明確的原語：C11 加入了 `memset_s`，標準規定它不得被最佳化掉；許多密碼學函式庫亦提供 `secure_zero` 或 `explicit_bzero` 等具相同保證的函式。用普通的 `memset` 來做這件事是個錯誤，即使它看起來很對。

即使清零函式正確，也無法觸及每一份副本。作業系統可能已把記憶體分頁寫到磁碟（置換），於是秘密會留在置換空間直到被覆寫；核心傾印可能把它捕捉下來；`fork()` 會複製位址空間，子行程因此持有自己的副本；具垃圾回收的語言可能移動物件，把舊的位元組留在原處。可行的緩解措施包括：鎖定記憶體分頁使其不可被置換（例如類 Unix 系統上的 `mlock`）、為處理金鑰的行程停用核心傾印，以及把金鑰材料放在專用、不可複製的結構中，而非普通的字串或位元組陣列。

長壽命的秘密更需小心。一個必須可用數小時甚至數天的金鑰，應存放在硬體安全模組（HSM）或安全隔離區（secure enclave）中，讓它可被使用但永遠無法被主機的一般記憶體讀取。若做不到，就應盡量減少副本數目、縮短壽命，並頻繁輪換金鑰，令洩漏的價值有上限。這與前向保密（forward secrecy）直接相關：若工作階段金鑰被及時銷毀，日後機器被入侵也無法還原過去的通訊。

這裡還有一個文化層面的重點。金鑰銷毀很容易被遺忘，因為跳過它時沒有任何東西會明顯壞掉——程式照跑、測試照過，漏洞要幾個月後才在事故報告中出現。良好的做法是讓銷毀成為金鑰處理型別的預設行為（例如一個在解構時自動清零的包裝型別），令安全路徑同時也是阻力最小的路徑。秘密在記憶體中的壽命，與它的位元長度一樣，都是其安全邊界的一部分。

## Key Takeaway

A key is only secret while it exists, so deliberate, compiler-proof erasure and memory hygiene are part of the cryptosystem, not an afterthought.

## Related Concepts
- Forward secrecy
- Hardware security modules

## Diagram
```mermaid
flowchart TD
    A[Key In Memory] --> B[Overwrite Attempt]
    B --> C[Compiler May Remove Write]
    C --> D[Use Secure Zero Primitive]
    D --> E[Copies Still Remain]
    E --> F[Swap Or Core Dump]
    E --> G[Forked Child Copy]
    E --> H[Lock Pages And Disable Dumps]
```
