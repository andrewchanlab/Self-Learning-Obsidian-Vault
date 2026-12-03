---
title: "2026-12-02 - MCP - Learning Point 117"
tags:
  - learning
  - mcp
created: 2026-12-02
---

# When the Tool Surface Has a Personality: Consistency as a Design Property

## English

A tool surface is not a bag of unrelated tools; it is a vocabulary the model must learn to speak fluently. If one tool takes a parameter called `query`, another takes `q`, and a third takes `search_term`, the model has to remember three names for the same idea. If one tool returns results as a list of objects with `title` and `url`, and another returns them as a single string of newline-separated lines, the model has to parse two formats in its head. Each inconsistency is a small tax, paid on every call, forever. Consistency is not aesthetic polish — it is a measurable reduction in the cognitive load the model carries while choosing and using tools.

Think of it like a well-designed command-line interface. `git` uses the same flag conventions across dozens of subcommands; once you learn `-v`, you know it everywhere. A tool surface can do the same. Pick a convention for identifiers (`id`, not sometimes `uuid` and sometimes `key`). Pick a convention for pagination (`limit` and `offset`, or `cursor`, but not both across tools). Pick a convention for timestamps (ISO 8601 strings, always, in UTC). Pick a convention for errors (a structured object with a `code` and a `message`, always). Then apply it without exception, even when the underlying system disagrees. The server is a translator; it should translate into one dialect.

There is a deeper form of consistency that is harder to see: consistency of behaviour under stress. If one tool times out after thirty seconds and another waits patiently for five minutes, the model cannot form a reliable expectation of latency. If one tool retries internally and another surfaces the failure immediately, the model cannot form a reliable expectation of what an error means. These behavioural conventions are just as important as naming conventions, and they are much easier to break accidentally, because they live in code paths that are rarely exercised.

A useful exercise: write a one-page style guide for your server, as if onboarding a new engineer who will add the next ten tools. Cover naming, parameter shapes, result shapes, error shapes, latency expectations, and idempotency guarantees. Then check every existing tool against it. The gaps you find are the places where the model has been quietly guessing — and guessing wrong, because nothing in the surface told it the rule.

Consistency also pays off in testing. A surface with uniform conventions can be tested with uniform fixtures; a surface with ten special cases needs ten special tests. And when you eventually evolve the surface — adding tools, deprecating others — a consistent surface evolves in predictable ways. The model's mental model bends rather than breaks. The personality of the server, in other words, is not decoration. It is the thing that makes the surface learnable.

## 中文

工具表面不是一堆互不相關的工具，而是模型必須學會流利使用的詞彙表。如果一個工具用 `query` 這個參數，另一個用 `q`，第三個用 `search_term`，模型就得記住同一個概念的三個名字。如果一個工具把結果回傳成帶 `title` 和 `url` 的物件陣列，另一個回傳成以換行分隔的單一字串，模型就得在腦中解析兩種格式。每一處不一致，都是一筆小稅，每次呼叫都要繳，而且永遠要繳。一致性不是美觀上的修飾——它是可量度的認知負擔削減，減輕模型在挑選和使用工具時所背的負荷。

可以想像一個設計良好的命令列介面。`git` 在幾十個子命令之間沿用相同的旗標慣例；你學會 `-v` 之後，到處都認得它。工具表面也可以這樣做。為識別碼選定一種慣例（用 `id`，不要有時叫 `uuid`、有時叫 `key`）。為分頁選定一種慣例（`limit` 配 `offset`，或者 `cursor`，但不要在不同工具間混用）。為時間戳選定一種慣例（一律用 UTC 的 ISO 8601 字串）。為錯誤選定一種慣例（一律是帶 `code` 和 `message` 的結構化物件）。然後毫無例外地套用，即使底層系統不同意。伺服器是翻譯員，就應該翻譯成一種方言。

還有一種更難察覺、更深層的一致性：壓力下行為的一致性。如果一個工具三十秒就逾時，另一個卻耐心等五分鐘，模型就無法建立可靠的延遲預期。如果一個工具在內部重試，另一個立刻把失敗丟出來，模型就無法建立可靠的「錯誤代表甚麼」的預期。這些行為慣例跟命名慣例一樣重要，卻更容易在無意間破壞，因為它們住在很少被走到的程式路徑裡。

一個實用的練習：為你的伺服器寫一頁風格指南，就像要帶一位新工程師上手、而他接下來要加十個工具那樣。涵蓋命名、參數形狀、結果形狀、錯誤形狀、延遲預期和冪等保證。然後拿每一個現有工具去對照。你找到的落差，就是模型一直默默在猜、而且猜錯的地方——因為表面上的任何東西都沒有告訴它規則。

一致性在測試上也有回報。慣例統一的表面可以用統一的 fixture 來測；有十個特例的表面就需要十個特別的測試。而當你終於要演進這個表面——加工具、淘汰工具——一致的表面會以可預測的方式演進，模型的心智模型是彎曲而不是斷裂。換句話說，伺服器的個性不是裝飾，而是讓整個表面變得可學習的關鍵。

## Key Takeaway

Consistency in naming, shapes, and behaviour is a measurable reduction in the cognitive load the model carries.

## Related Concepts
- The Tool Surface Is a Public Interface
- Schema Fidelity

## Diagram
```mermaid
flowchart TD
    A[Tool Surface] --> B[Naming Conventions]
    A --> C[Pagination Conventions]
    A --> D[Timestamp Conventions]
    A --> E[Error Conventions]
    A --> F[Behaviour Under Stress]
    B --> G[One Learned Vocabulary]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H[Lower Cognitive Load]
```
