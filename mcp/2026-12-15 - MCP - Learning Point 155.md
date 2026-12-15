---
title: "2026-12-15 - MCP - Learning Point 155"
tags:
  - learning
  - mcp
created: 2026-12-15
---

# Dry Run: Designing Tools That Can Be Tried Before They Are Trusted

## English

Most tools have exactly one mode: they do the thing. That is a problem, because the model's first call to a tool is always a guess. It does not know whether the parameter it chose means what it thinks, whether the scope is right, whether the operation will touch one row or ten thousand. The usual answer is a confirmation gate, but a gate only asks "are you sure?" — it does not tell the model what it is about to be sure of. A more useful pattern is to give the tool a dry-run mode: a flag that makes it compute and return exactly what it would do, without doing it.

A dry run is not a simulation of the tool; it is the tool's own planning step exposed as output. For a database migration tool, a dry run returns the list of statements it would execute and the estimated row counts. For an email tool, it returns the resolved recipient list, including the addresses that came from a group expansion, and the rendered subject line. For a deployment tool, it returns the diff of what would change. The key property is that the dry run is produced by the same code path as the real call, so it cannot drift out of sync with reality the way a hand-written description can. If the dry run is a separate implementation, it becomes a second source of truth and will eventually lie.

There are two ways to expose this. The first is a boolean parameter, `dry_run: true`, on the same tool. This keeps the tool surface small, but it has a subtle cost: the model must remember to set it, and the parameter is one more thing to get wrong. The second is a separate tool — `preview_deploy` alongside `deploy` — which makes the safe path the default discoverable path, since the model sees both names and can choose the read-only one first. The trade-off is tool surface size: every preview tool costs tokens in the schema budget and competes for selection attention. A reasonable compromise is a single tool with a mode parameter, plus a description that explicitly says to preview before executing.

Dry runs also change the economics of retries. A failed real call may have had partial effects, which makes retrying dangerous and forces the model into a cautious, slow recovery loop. A failed dry run had no effects at all, so the model can retry freely, adjust parameters, and iterate cheaply. This is the same reasoning behind idempotent reads, extended to writes: you are buying the ability to experiment. In a system where the model is uncertain about argument semantics, that ability is worth more than the round trip it costs.

One caveat: a dry run that returns too much detail is its own failure mode. If the preview of a bulk operation is a ten-thousand-line diff, it will blow the context budget and the model will learn nothing from it. Previews should be summarized by default — counts, samples, and the three most surprising changes — with a way to request more. And the dry run result should be shaped like the real result, so that the model's reading of the preview transfers directly to its reading of the outcome. Consistency between preview and result is what makes the preview trustworthy.

## 中文

大多數工具只有一種模式：直接做那件事。這是個問題，因為模型對一個工具的第一次呼叫永遠是一次猜測。它不知道自己選的引數是否真的代表它以為的意思、不知道範圍是否正確、不知道這個操作會改動一行還是一萬行。常見的答案是加入確認閘門，但閘門只會問「你確定嗎？」—— 它不會告訴模型它即將確定的是什麼。更有用的模式是給工具一個試執行（dry run）模式：一個旗標，讓它計算並回傳它將要做的每一件事，但實際上不做。

試執行不是工具的外部模擬，而是工具自身的規劃步驟被當成輸出暴露出來。對於資料庫遷移工具，試執行回傳它將執行的語句清單與估計的影響列數。對於寄信工具，它回傳解析後的收件人清單 —— 包括由群組展開而來的地址 —— 以及渲染後的主旨行。對於部署工具，它回傳即將變更內容的差異（diff）。關鍵性質是：試執行與真實呼叫走同一條程式碼路徑，因此它不會像手寫描述那樣逐漸與現實脫節。如果試執行是另一套獨立實作，它就成了第二個真相來源，最終一定會說謊。

有兩種方式暴露這個能力。第一種是在同一個工具上加一個布林引數 `dry_run: true`。這讓工具表面保持精簡，但有個隱微的代價：模型必須記得去設定它，而這個引數本身又多了一個可能出錯的地方。第二種是分成兩個工具 —— `preview_deploy` 與 `deploy` 並列 —— 這讓安全路徑成為預設可被發現的路徑，因為模型同時看到兩個名字，可以選擇先呼叫唯讀的那個。取捨在於工具表面的大小：每一個預覽工具都在 schema 預算中消耗 token，並在選擇時爭奪注意力。合理的折衷是單一工具加一個模式引數，並在描述中明確寫出「執行前應先預覽」。

試執行也會改變重試的經濟學。一次失敗的真實呼叫可能已經產生了部分效果，這使重試變得危險，並迫使模型進入謹慎、緩慢的復原迴圈。一次失敗的試執行則完全沒有任何效果，所以模型可以自由重試、調整引數、便宜地反覆迭代。這與冪等讀取背後的推理相同，只是延伸到了寫入：你買下的是「可以實驗」的能力。在模型對引數語意不確定的系統裡，這個能力比它花掉的來回往返更值錢。

一個告誡：回傳太多細節的試執行本身就是一種失敗模式。如果一個批次操作的預覽是一萬行的差異，它會撐爆 context 預算，而模型什麼也學不到。預覽預設應該被摘要 —— 計數、樣本、以及最令人意外的三項變更 —— 並提供一個要求更多細節的方式。此外，試執行結果的形狀應該與真實結果一致，這樣模型閱讀預覽時的理解才能直接轉移到結果上。預覽與結果之間的一致性，正是讓預覽值得信任的原因。

## Key Takeaway

A dry-run mode produced by the same code path as the real call lets the model verify its understanding at zero risk and makes retries cheap, but the preview must be summarized and shaped like the real result.

## Related Concepts
- Human-in-the-Loop
- Idempotency and Side Effects

## Diagram
```mermaid
flowchart TD
    A[Model first call is a guess] --> B[Tool offers dry run mode]
    B --> C[Same code path computes plan]
    C --> D[Return statements and row counts]
    C --> E[Return resolved recipients and subject]
    C --> F[Return deployment diff]
    D --> G[Model reviews outcome before acting]
    E --> G
    F --> G
    G --> H[Trusted real call executes]
```
