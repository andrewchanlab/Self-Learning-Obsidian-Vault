---
title: "2026-11-19 - Redis - Learning Point 71"
tags:
  - learning
  - redis
created: 2026-11-19
---

# OBJECT FREQ and LFU: Measuring How Often a Key Is Actually Used

## English

Most eviction policies in Redis are approximations of recency: LRU (least recently used) and its approximated variant look at when a key was last touched. But recency is a poor proxy for value. A key that is read once every hour but is essential to a checkout flow is more valuable than a key that is hammered in a tight loop for five minutes and then abandoned. LFU (least frequently used) eviction addresses this by tracking how often a key is accessed, not just when. To use it, set maxmemory-policy to allkeys-lfu or volatile-lfu. Then OBJECT FREQ <key> returns a counter — an integer from 0 to 255 — representing the key's access frequency, which you can inspect while debugging.

The counter is not a raw count. Redis uses a probabilistic counter: each access increments the counter by a small amount, and the increment probability decreases as the counter grows. This is deliberate. A raw 64-bit counter per key would add 8 bytes to every key, which on a server with hundreds of millions of keys is significant. The probabilistic counter fits in a few bits and still distinguishes 'hot' from 'cold' well enough for eviction. The counter also decays over time: a key that was hot last week but is cold today should not be protected forever. The decay rate is controlled by lfu-decay-time (in minutes) and lfu-log-factor (which tunes how quickly the counter saturates).

A subtlety: reads and writes both increment the counter, but you can tune the balance. The configuration lfu-log-factor controls saturation, while the per-key behavior is that a GET and a SET both bump the counter. This means a write-heavy workload can make a key look hot even if it is never read. If your workload is read-dominated and you want eviction to favor frequently-read keys, LFU is often a better fit than LRU, but you should verify with OBJECT FREQ rather than assume.

OBJECT FREQ only works when the eviction policy is LFU-based; otherwise it returns an error. This is a useful diagnostic: if you are unsure which policy is active, OBJECT FREQ failing tells you it is not LFU. Combined with OBJECT ENCODING (which reports the internal representation, such as listpack or hashtable), OBJECT IDLETIME (seconds since last access, for LRU policies), and OBJECT REFCOUNT (how many references exist), you get a small introspection toolkit for understanding why a particular key is or is not being evicted. These are cheap commands, but like all introspection they walk server state, so do not run them in a hot loop.

A practical workflow: when you suspect that a valuable key is being evicted under memory pressure, inspect OBJECT FREQ on it and on a few neighbors. If the valuable key has a low counter and a noisy neighbor has a high one, the policy is doing what it was told — the problem is the workload shape, not the policy. The fix might be to give the valuable key a longer TTL and a warmer access pattern, or to move it to a separate instance with a different policy. The mental model is that eviction is a policy decision, and OBJECT FREQ lets you see the input to that decision rather than guessing.

## 中文

Redis 中大多數淘汰策略都是「近期性」的近似：LRU（最近最少使用）及其近似變體看的是鍵最後被觸碰的時間。但近期性對價值而言是糟糕的代理指標。一個每小時只被讀一次、卻是結帳流程關鍵的鍵，比一個在五分鐘內被狂打迴圈、之後被遺棄的鍵更有價值。LFU（最不常使用）淘汰正是為此而生：它追蹤鍵被存取的頻率，而不只是時間。要使用它，把 maxmemory-policy 設為 allkeys-lfu 或 volatile-lfu。之後 OBJECT FREQ <key> 會回傳一個計數器——0 到 255 的整數——代表該鍵的存取頻率，除錯時可直接檢視。

這個計數器不是原始次數。Redis 使用機率式計數器：每次存取以很小的量遞增，且遞增機率隨計數器增大而下降。這是刻意的。每個鍵一個原始 64 位元計數器會讓每個鍵多 8 位元組，在數億鍵的伺服器上相當可觀。機率式計數器只佔幾個位元，仍足以區分「熱」與「冷」以供淘汰。計數器也會隨時間衰減：上週很熱、今天很冷的鍵不該被永久保護。衰減速率由 lfu-decay-time（分鐘）與 lfu-log-factor（調整計數器飽和速度）控制。

微妙之處：讀與寫都會遞增計數器，但你可以調整平衡。lfu-log-factor 控制飽和，而每個鍵的行為是 GET 與 SET 都會推升計數器。這意味著寫入密集的工作負載可能讓一個從未被讀取的鍵看起來很熱。若你的負載以讀為主、希望淘汰偏好常被讀取的鍵，LFU 通常比 LRU 更合適，但應該用 OBJECT FREQ 驗證而非假設。

OBJECT FREQ 只在淘汰策略為 LFU 系列時有效，否則回傳錯誤。這反而是有用的診斷：若你不確定目前策略，OBJECT FREQ 失敗就告訴你它不是 LFU。搭配 OBJECT ENCODING（回報內部表示，例如 listpack 或 hashtable）、OBJECT IDLETIME（距上次存取的秒數，適用 LRU 策略）與 OBJECT REFCOUNT（引用計數），你就有了一套小型自省工具，用來理解某個鍵為何被或不被淘汰。這些指令便宜，但如同所有自省，它們會走訪伺服器狀態，別在熱迴圈中執行。

實務流程：當你懷疑某個寶貴的鍵在記憶體壓力下被淘汰，檢查它與幾個鄰居的 OBJECT FREQ。若寶貴鍵計數低、吵鬧鄰居計數高，策略只是照指令行事——問題在工作負載形狀，不在策略。解法可能是給寶貴鍵更長的 TTL 與更熱的存取模式，或把它搬到使用不同策略的獨立實例。心智模型是：淘汰是策略決策，而 OBJECT FREQ 讓你看到該決策的輸入，而非憑空猜測。

## Key Takeaway

LFU eviction tracks access frequency with a compact probabilistic counter, and OBJECT FREQ lets you inspect that counter to understand why a key is or is not being evicted.

## Related Concepts
- Choosing the Right Eviction Policy Before Memory Runs Out
- OBJECT ENCODING and the Hidden Conversions That Change Memory and Speed

## Diagram
```mermaid
flowchart TD
    A[Client Access] --> B[Policy LFU]
    B --> C[Increment Counter]
    C --> D[Probabilistic Saturation]
    D --> E[Counter 0 to 255]
    E --> F[OBJECT FREQ]
    E --> G[Time Decay]
    G --> H[Eviction Decision]
```
