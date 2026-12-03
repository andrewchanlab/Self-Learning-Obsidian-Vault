---
title: "2026-12-04 - Meilisearch - Learning Point 120"
tags:
  - learning
  - meilisearch
created: 2026-12-04
---

# Relevance Testing as an Engineering Discipline: Golden Queries, Assertions, and Regression Suites

## English

Search relevance is usually treated as a feeling — you type a query, squint at the results, and decide whether they look right. That works for one person on one afternoon, but it collapses the moment you have two engineers, three months of setting changes, and no record of what "right" used to mean. The engineering answer is to turn relevance into a test suite: a fixed set of queries with expected properties, run automatically against every settings change, so that a regression is caught by a failing test rather than by a user complaint.

The simplest form is a golden query file. You collect a handful of representative queries — the head queries that dominate traffic, a few tail queries that are known to be hard, and the zero-result queries you have already investigated. For each you record an expectation, but the expectation should be a *property*, not an exact ranked list. Exact lists are brittle: adding a synonym or changing a ranking rule will reshuffle positions and break every test for reasons that are often improvements. Properties are stable: "the top result's id is in this set", "this document appears in the first ten", "the query returns at least one hit", "no result has a relevance score below X". These assertions survive legitimate tuning while still catching genuine breakage.

A second layer is differential testing. Instead of asserting absolute outcomes, you snapshot the top-N results for a corpus of queries before a change, then diff after the change and review the delta. This is the search equivalent of a visual regression test: it does not tell you which version is correct, but it shows you exactly what moved. In practice most relevance work is deciding whether a diff is an improvement or a regression, and having the diff mechanically generated means you spend your judgement on the decision rather than on gathering the evidence. Store the snapshots as JSON fixtures in the repository so the diff is reviewable in a pull request.

A third layer is metric-based evaluation, which requires labelled judgements. You take a sample of queries, have a human mark which documents are relevant (graded, ideally: perfect, relevant, marginal, irrelevant), and then compute a ranking metric over the engine's output. The classic choices are precision at k (of the top k results, what fraction are relevant), recall at k (of all relevant documents, what fraction appear in the top k), mean reciprocal rank (how high the first relevant result sits), and normalised discounted cumulative gain, which rewards putting the most relevant items highest. Each measures a different thing; precision@k is the workhorse for search-as-you-type because users rarely look past the first screen.

The hard part is not computing the metric, it is maintaining the judgements. Labels go stale as the corpus changes, and a small judgement set can be gamed by accident — you tune until the metric improves and discover you have overfitted to thirty queries. The mitigation is to keep a held-out set you do not tune against, to refresh labels when documents are added or removed, and to treat the metric as a smoke alarm rather than a target. The point of the whole exercise is not a number to put on a dashboard; it is the ability to change a ranking rule on a Friday afternoon and know, within minutes, whether you have made search better or worse.

## 中文

搜尋相關性通常被當成一種感覺 —— 你打個查詢、瞇眼睇下結果、然後決定佢哋睇落啱唔啱。呢個做法對一個人、一個下午係行得通嘅，但一旦你有兩個工程師、三個月嘅設定改動、而且冇記錄「啱」以前係咩意思，佢就會崩潰。工程學嘅答案係將相關性變成一個測試套件：一組固定嘅查詢加期望屬性，喺每次設定改動時自動跑，咁樣回歸就會被一個失敗嘅測試捉到，而唔係被用戶投訴捉到。

最簡單嘅形式係 golden query 檔案。你收集一小撮有代表性嘅查詢 —— 佔據大部分流量嘅頭部查詢、幾個已知好難嘅長尾查詢、同埋你已經調查過嘅零結果查詢。對每個查詢你記錄一個期望，但期望應該係一個「屬性」，而唔係一個精確嘅排名清單。精確清單好脆弱：加一個同義詞或者改一條排名規則就會重新洗牌位置，並以往往係改善嘅原因弄壞每一個測試。屬性就穩定：「第一名結果嘅 id 喺呢個集合入面」、「呢份文件出現喺頭十名」、「查詢至少回傳一個結果」、「冇任何結果嘅相關性分數低過 X」。呢啲斷言可以喺合理調校下存活，同時仍然捉到真正嘅破損。

第二層係差異測試（differential testing）。與其斷言絕對結果，你喺改動之前為一批查詢快照頭 N 個結果，改動之後做 diff 並審閱差異。呢個係搜尋版嘅視覺回歸測試：佢唔會話你知邊個版本正確，但佢會清楚顯示乜嘢移動咗。實務上大部分相關性工作都係判斷一個 diff 係改善定回歸，而機械化咁產生 diff 意味住你將判斷力花喺決定上，而唔係花喺收集證據上。將快照以 JSON fixture 形式存入版本庫，咁 diff 就可以喺 pull request 入面被審閱。

第三層係基於指標嘅評估，需要標註判斷。你抽樣一批查詢，由人手標記邊啲文件相關（最好分級：完美、相關、邊緣、唔相關），然後喺引擎輸出上計算一個排名指標。經典選擇有 precision at k（頭 k 個結果入面有幾多比例相關）、recall at k（所有相關文件入面有幾多比例出現喺頭 k 名）、mean reciprocal rank（第一個相關結果排得幾高）、同埋 normalised discounted cumulative gain（獎勵將最相關嘅項目排最高）。每個指標量度唔同嘅嘢；precision@k 係 search-as-you-type 嘅主力，因為用戶好少會睇過第一屏。

難嘅部分唔係計指標，而係維護判斷。隨住語料變化，標籤會過時，而一個細嘅判斷集可以喺唔覺意之間被「玩」—— 你調校到指標改善，然後發現你已經過度擬合咗三十條查詢。緩解方法係保留一個你唔會用嚟調校嘅 held-out 集、喺文件增刪時更新標籤、並將指標當成煙霧警報而唔係目標。整個練習嘅重點唔係一個放上儀表板嘅數字；而係喺星期五下晝改一條排名規則之後，可以喺幾分鐘內知道你到底令搜尋變好咗定變差咗。

## Key Takeaway

Turn relevance into automated tests using property-based assertions, snapshot diffs, and a small labelled judgement set, so tuning becomes measurable rather than a matter of taste.

## Related Concepts
- Offline evaluation metrics such as precision@k and nDCG
- Regression testing settings changes

## Diagram
```mermaid
flowchart TD
    A[Collect Golden Queries] --> B[Define Property Assertions]
    B --> C[Run Suite On Settings Change]
    C --> D{Assertions Pass}
    D -->|No| E[Regression Caught By Test]
    D -->|Yes| F[Snapshot Top Results]
    F --> G[Diff Before And After]
    G --> H[Review Delta For Improvement]
```
