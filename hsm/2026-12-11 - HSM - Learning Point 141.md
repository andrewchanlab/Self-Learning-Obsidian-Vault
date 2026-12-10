---
title: "2026-12-11 - HSM - Learning Point 141"
tags:
  - learning
  - hsm
created: 2026-12-11
---

# The Vault's Memory Hygiene: Why Zeroisation Is a Discipline, Not a Button

## English

People talk about 'zeroising' an HSM as if it were a single action: you press the button, the keys are gone, done. In reality, zeroisation is a property of the entire memory hierarchy of the device, and getting it right is one of the hardest engineering problems inside the box. An HSM contains several kinds of memory, each with different persistence and different erase semantics. There is battery-backed SRAM holding live key material and session state. There is flash or EEPROM holding the persistent key store, wrapped under the master key. There is DRAM holding working buffers, intermediate values, and stack frames during cryptographic operations. There is CPU cache, which holds fragments of whatever was just computed. There may be registers, DMA buffers, and scratch space inside the cryptographic co-processor. Zeroisation has to reach all of them, and each one fails differently.

Start with the working buffers. When the HSM performs a signature, the key is unwrapped into a buffer, used, and then the buffer is cleared. But 'cleared' in C usually means a memset that the compiler is allowed to optimise away if it can prove the buffer is never read again — a notorious problem known as dead-store elimination. Firmware authors work around this with explicit memory barriers, volatile pointers, or dedicated secure-zero routines, but the risk is real and has produced actual vulnerabilities in cryptographic libraries outside the HSM world. Inside the HSM, the same risk exists, compounded by the fact that the buffer might have been spilled to DRAM, copied into a DMA descriptor, or left in a cache line that the CPU has not yet evicted.

Now consider the persistent store. Keys are stored wrapped under a master key, and the master key itself is stored in a way that requires the device to be unlocked — typically by a split secret assembled from smart cards at startup, or by a battery-backed SRAM that is destroyed if the tamper sensors fire. True zeroisation of the persistent store means destroying the master key, because without it the wrapped ciphertext is useless. This is why HSM zeroisation is often described as 'destroying the root, not the leaves'. It is also why zeroisation can be fast: overwriting a few hundred bytes of master key material is enough to render terabytes of wrapped keys unrecoverable. The catch is that you have to be sure the master key is not also cached somewhere else — in a backup battery domain, in a redundant copy on a second flash chip, in a recovery blob on a smart card.

The tamper response path is where zeroisation becomes a physical protocol. When a sensor fires — a voltage anomaly, a temperature excursion, a mesh break, a clock glitch — the device has a bounded amount of time to destroy the master key before an attacker can extract it. That window is measured in microseconds to milliseconds depending on the vendor. The zeroisation circuit must therefore be independent of the main CPU, because the main CPU might be the thing under attack, and it must be powered by a source that the attacker cannot cut. This is why HSMs have a tamper battery, and why 'pull the plug' is a security event rather than a shutdown: the device is designed to zeroise on power loss precisely because it cannot trust that the loss was benign.

The lesson for anyone operating an HSM is that zeroisation is not a feature you invoke once and forget. It is a property you have to reason about every time you change the device's state: when you decommission a partition, when you return a leased cloud HSM, when you retire a backup card, when you upgrade firmware. The right question is never 'did we press the zeroise button' but 'is there any copy of the master key, in any memory domain, that we have not accounted for'. Auditors will ask for evidence, and the evidence is a procedure, not a light on the front panel.

## 中文

人們談論「清零」（zeroise）一部 HSM，好像它是一個單一動作：按下按鈕、金鑰消失、完事。實際上，清零是整個裝置記憶體階層的性質，也是盒子裡最難的工程問題之一。HSM 包含幾種記憶體，每種有不同的永續性和不同的抹除語意。有電池供電的 SRAM，存放使用中的金鑰材料和會議狀態。有快閃記憶體或 EEPROM，存放以主金鑰包裝的持久金鑰儲存區。有 DRAM，存放工作緩衝區、中間值和密碼學運算期間的堆疊框。有 CPU 快取，存放剛剛計算過的東西的碎片。還可能有密碼學協處理器內部的暫存器、DMA 緩衝區和暫存空間。清零必須觸及所有這些地方，而每一個地方的失敗方式都不同。

先看工作緩衝區。當 HSM 執行簽章時，金鑰會被解包裝到一個緩衝區、使用、然後清除。但在 C 語言裡，「清除」通常意味著一個 memset，而如果編譯器能證明該緩衝區之後不會再被讀取，它有權把它最佳化掉——這就是惡名昭彰的「死儲存消除」（dead-store elimination）。韌體作者會用明確的記憶體屏障、volatile 指標或專用的安全清零常式來繞過，但風險是真實的，而且在 HSM 以外的密碼學函式庫中確實產生過漏洞。在 HSM 內部，同樣的風險存在，而且更複雜：緩衝區可能已被溢位到 DRAM、被複製到 DMA 描述符，或留在 CPU 尚未逐出的快取行中。

再看持久儲存區。金鑰以主金鑰包裝存放，而主金鑰本身以一種需要裝置解鎖的方式儲存——通常是在開機時由智慧卡組裝的分割秘密，或是由防篡改感測器觸發時會被銷毀的電池供電 SRAM。持久儲存區的真正清零意味著銷毀主金鑰，因為沒有它，包裝後的密文毫無用處。這就是為何 HSM 的清零常被描述為「銷毀根，而不是葉」。這也是為何清零可以很快：覆寫幾百位元組的主金鑰材料，就足以令數 TB 的包裝金鑰無法復原。問題在於，你必須確定主金鑰沒有被快取在別的地方——備用電池域、第二顆快閃晶片上的冗餘副本、智慧卡上的復原 blob。

防篡改回應路徑是清零變成物理協議的地方。當感測器觸發——電壓異常、溫度越界、網格斷裂、時鐘毛刺——裝置只有有限時間在攻擊者提取主金鑰之前銷毀它。這個視窗視乎廠商，以微秒到毫秒計。因此清零電路必須獨立於主 CPU，因為主 CPU 可能正是被攻擊的物件，而且必須由攻擊者無法切斷的電源供電。這就是為何 HSM 有防篡改電池，也是為何「拔掉電源」是一個安全事件而不是關機：裝置被設計成在斷電時清零，正因為它不能假設斷電是善意的。

對任何營運 HSM 的人來說，教訓是：清零不是一個你叫一次就忘記的功能。它是你每次改變裝置狀態時都必須推理的性質：當你退役一個分割區、當你歸還租用的雲端 HSM、當你報廢一張備份卡、當你升級韌體。正確的問題永遠不是「我們有沒有按清零按鈕」，而是「主金鑰有沒有任何副本，存在於任何記憶體域中，而我們沒有交代清楚」。稽核員會要求證據，而證據是一套程式，不是前面板上的一盞燈。

## Key Takeaway

Zeroisation is a property of every memory domain in the device, not a single button, and the fastest reliable erase is destroying the master key rather than the wrapped leaves.

## Related Concepts
- Decommissioning an HSM: Zeroisation, Provenance, and the End of a Trust Anchor
- The HSM's Power and Reset Behaviour: Why Pulling the Plug Is a Security Event

## Diagram
```mermaid
flowchart TD
    A[HSM Memory Hierarchy] --> B[Battery Backed SRAM]
    A --> C[Flash EEPROM Key Store]
    A --> D[DRAM Working Buffers]
    A --> E[CPU Cache]
    A --> F[Crypto Coprocessor Scratch]
    B --> G[Zeroisation Sweep]
    C --> G
    D --> G
    E --> G
    F --> G
```
