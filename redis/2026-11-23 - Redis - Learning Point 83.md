---
title: "2026-11-23 - Redis - Learning Point 83"
tags:
  - learning
  - redis
created: 2026-11-23
---

# Numeric Semantics: Integers, Doubles, and the Edges of INCR and ZINCRBY

## English

Redis looks like it has one number type, but it really has three behaviors that show up in different commands. INCR and DECR work on 64-bit signed integers stored in the string value; if the string is not a valid integer, they fail with an error, and if the increment would overflow past the 64-bit boundary, they also fail rather than wrapping. That is a deliberate choice: silent wraparound is a classic source of catastrophic bugs, so Redis refuses. The practical consequence is that a counter's headroom is finite and known — roughly nine quintillion — which is plenty for view counts but not for arbitrary arithmetic.

Sorted set scores are double-precision floating point, and this is a different world. ZINCRBY adds a double to a score, and floating point addition is not associative: adding 0.1 a thousand times does not give exactly 100. For leaderboards where scores are whole numbers, this rarely matters because doubles represent integers exactly up to about 2^53. For scores built from accumulated fractional values, tiny drift accumulates, and two entries that should tie may differ in the last bits. If exact ties matter, round scores before writing them or store an integer scaled by a fixed factor.

Doubles also bring special values. Redis accepts inf and -inf as scores, which is useful for range queries — you can ask for everything above a threshold with +inf as the upper bound. NaN is rejected for scores, because a NaN in a sorted set would break ordering invariants. Understanding which special values are legal in which command saves you from confusing errors at exactly the wrong moment.

There is also the question of what a string that looks numeric actually is. The value "007" is not a valid integer to INCR: Redis's integer parser rejects leading zeros (only a bare "0" is allowed as the whole value), so "007" fails with "ERR value is not an integer or out of range", exactly like "7.0" — INCR only accepts a canonical integer string. If you need decimal counters, you cannot use INCR; you must read, parse, add, and write back, which is no longer atomic. The usual workaround is to keep an integer counter scaled by a factor, or to do the arithmetic in a Lua script or a Redis Function so the read-modify-write happens server-side.

A final edge: TTLs and expiry timestamps are also numbers, and clock or configuration mistakes can produce absurd values. When debugging counters that jump, check whether someone wrote a non-integer string into the key, whether an overflow error was being swallowed by a retry loop, and whether the score drift is coming from float accumulation rather than a logic bug.

## 中文

Redis 看起來只有一種數字型別，但實際上它在不同指令裡展現三種行為。INCR 和 DECR 作用於儲存在字串值裡的 64 位元有號整數；如果字串不是合法整數，它們會報錯；如果遞增會超過 64 位元邊界，它們同樣報錯，而不是迴繞。這是刻意的選擇：無聲迴繞是災難性 bug 的經典來源，所以 Redis 寧可拒絕。實務後果是計數器的餘裕有限且已知——大約九百京——對瀏覽次數綽綽有餘，但對任意算術則不然。

Sorted set 的分數是雙精度浮點數，這是另一個世界。ZINCRBY 把一個 double 加到分數上，而浮點加法不具結合律：把 0.1 加一千次不會剛好得到 100。對於分數是整數的排行榜，這很少造成問題，因為 double 在約 2^53 以內能精確表示整數。對於由累積小數值構成的分數，微小漂移會累積，兩個本該平手的項目可能在最後幾個位元不同。如果精確平手很重要，寫入前先四捨五入，或改用整數並乘以固定倍率儲存。

Double 還帶來特殊值。Redis 接受 inf 和 -inf 作為分數，這對範圍查詢很有用——你可以用 +inf 當上界，要求「某個門檻以上的全部」。分數不接受 NaN，因為 sorted set 裡的 NaN 會破壞排序不變式。了解哪些特殊值在哪個指令合法，能讓你在最不該出錯的時刻避免令人困惑的錯誤。

還有一個問題：看起來像數字的字串實際上究竟是什麼。值 "007" 對 INCR 而言唔係合法整數：Redis 嘅整數解析器會拒絕前導零（只有單獨一個 "0" 本身先算合法），所以 "007" 會以「ERR value is not an integer or out of range」失敗，同 "7.0" 一樣——INCR 只接受標準寫法嘅整數字串。如果你需要小數計數器，不能用 INCR；你必須讀取、解析、相加、寫回，而這就不再原子了。常見變通做法是維持一個乘以倍率的整數計數器，或在 Lua 腳本或 Redis Function 裡做算術，讓讀取—修改—寫入發生在伺服器端。

最後一個邊緣情況：TTL 與過期時間戳也是數字，時鐘或組態錯誤會產生荒謬的值。當你除錯跳動的計數器時，檢查是否有人把非整數字串寫進該鍵、是否溢位錯誤被重試迴圈吞掉、以及分數漂移是否來自浮點累積而非邏輯 bug。

## Key Takeaway

INCR is exact integer arithmetic that refuses to overflow, while sorted set scores are doubles that can drift — pick the numeric semantics your data actually needs.

## Related Concepts
- Sorted Set Scores Are Doubles: Precision, Ties, and Lexicographic Fallback
- Counting Visitors Without Counting Wrong: INCR, Overflow, and the Limits of Atomicity

## Diagram
```mermaid
flowchart TD
    A[Input string value] --> B{Valid 64 bit integer}
    B -->|No| C[INCR fails with error]
    B -->|Yes| D{Overflow past boundary}
    D -->|Yes| E[Refuse no wraparound]
    D -->|No| F[Increment and store integer]
    G[Sorted set score] --> H{ZINCRBY adds double}
    H --> I[Drift and inf allowed NaN rejected]
```
