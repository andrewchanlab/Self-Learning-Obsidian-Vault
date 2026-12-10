---
title: "2026-12-09 - Elasticsearch - Learning Point 134"
tags:
  - learning
  - elasticsearch
created: 2026-12-09
---

# The `boost` Parameter Is Not a Score Multiplier You Can Reason About

## English

Most people assume that if you query field A with boost 2 and field B with boost 1, a match in A scores exactly twice as much as a match in B. That is wrong, and the reason is worth understanding. Boosts are applied to the score of each individual clause before the scores are combined, and BM25 scores are not linear — they are built from term frequency saturation, inverse document frequency, and field-length normalisation. A boost of 2 doubles whatever that clause scored, but if field A's text is much longer than field B's, its raw BM25 score may already be a fraction of B's, so doubling it changes little. Boosts are relative nudges within one query, not absolute weights across fields.

The second trap is that boosts are applied at query time and are invisible in the stored data. Two identical documents indexed with the same mapping will always produce the same base scores; only the query decides how those scores are weighted. This means you cannot 'bake in' importance by boosting at index time — that mechanism (index-time boosting) was deprecated and removed years ago, and the modern replacement is to influence relevance through field structure (separate fields, `copy_to`, multi-fields) or through `function_score` at query time.

The third trap is stacking. When you combine a `bool` query with multiple `should` clauses, each carrying its own boost, the final score is the sum of the boosted clause scores (plus any `tie_breaker` from `dis_max`). This means a document matching three low-boost clauses can outrank a document matching one high-boost clause, which is often surprising. If you want a clause to dominate, you need to either use `must` instead of `should`, or raise the boost substantially, or use `dis_max` with a `tie_breaker` so that the best clause wins rather than the sum.

Finally, boosts interact badly with `constant_score`. If you wrap a clause in `constant_score`, its score becomes exactly the boost value (default 1), and the underlying BM25 score is discarded. This is a good way to make a boost behave predictably: the clause contributes a fixed number, and you can reason about the arithmetic. It is also a good way to make relevance tuning debuggable, because you can see exactly how much each clause contributed.

The practical lesson is that boosts are a tuning dial, not a mathematical guarantee. Use `_explain` or the `explain: true` flag to see the actual per-clause scores, and treat any boost value as a hypothesis to be tested with real queries and real data, not as a specification.

## 中文

大部分人以為：如果對欄位 A 用 boost 2、對欄位 B 用 boost 1，那麼 A 的命中分數就會剛好是 B 的兩倍。這是錯的，而背後的原因值得理解。Boost 是在每個子句的分數被合併之前，套用到該子句的分數上；而 BM25 分數並非線性——它由詞頻飽和、逆文件頻率、以及欄位長度正規化組成。boost 2 會把該子句原本的分數加倍，但如果欄位 A 的文字比欄位 B 長得多，它原始的 BM25 分數可能本來就只是 B 的一小部分，加倍之後改變有限。Boost 是同一條查詢內的相對微調，不是跨欄位的絕對權重。

第二個陷阱是：boost 是在查詢時套用的，並不會寫入儲存的資料。兩份相同文件、相同 mapping，永遠會產生相同的基礎分數；只有查詢決定這些分數如何加權。這意味著你不能靠「索引時 boost」把重要性「烘焙」進去——那個機制（index-time boosting）多年前已被棄用並移除，現代的替代做法是透過欄位結構（獨立欄位、`copy_to`、multi-fields）或在查詢時用 `function_score` 去影響相關性。

第三個陷阱是疊加。當你用 `bool` 查詢組合多個 `should` 子句、每個各帶 boost，最終分數是各子句 boost 後分數的總和（加上 `dis_max` 的 `tie_breaker`）。這意味著命中三個低 boost 子句的文件，可能排名高於命中一個高 boost 子句的文件，這往往令人意外。若你想讓某個子句主導，你要麼用 `must` 而非 `should`，要麼大幅提高 boost，要麼用帶 `tie_breaker` 的 `dis_max`，讓最佳子句勝出而不是總和勝出。

最後，boost 與 `constant_score` 互動時要小心。若你把某子句包在 `constant_score` 裡，它的分數就變成剛好等於 boost 值（預設 1），底層 BM25 分數被丟棄。這是讓 boost 行為可預測的好方法：該子句貢獻一個固定數字，你可以直接做算術推理。這也是讓相關性調校可除錯的好方法，因為你能清楚看到每個子句貢獻了多少。

實務上的教訓是：boost 是調校旋鈕，不是數學保證。用 `_explain` 或 `explain: true` 標記去看每個子句的實際分數，並把任何 boost 值當成待驗證的假設，用真實查詢與真實資料去測試，而不是當成規格。

## Key Takeaway

Treat boosts as relative tuning dials within one query, verify them with _explain, and never assume a boost ratio translates into a score ratio.

## Related Concepts
- BM25 scoring
- function_score query

## Diagram
```mermaid
flowchart TD
    A[Query Time Boost] --> B[Clause A BM25 Score]
    A --> C[Clause B BM25 Score]
    B --> D[Boost Multiplies Clause Score]
    C --> E[Boost Multiplies Clause Score]
    D --> F[Scores Combined Sum]
    E --> F
    F --> G[Final Ranking]
    G --> H[Relative Nudge Not Absolute Weight]
```
