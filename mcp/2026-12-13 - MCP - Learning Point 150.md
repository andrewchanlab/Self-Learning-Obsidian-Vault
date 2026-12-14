---
title: "2026-12-13 - MCP - Learning Point 150"
tags:
  - learning
  - mcp
created: 2026-12-13
---

# When the Tool Surface Is the Only Documentation: Self-Describing Systems and Their Limits

## English

In most software, there are two artifacts: the code and the documentation, and they drift apart slowly and visibly. In an MCP server, the schema and description are both the documentation and the only thing the model will ever read. There is no README, no onboarding call, no Slack channel. This compression is powerful — it means a well-written tool can be used by any host without any integration work — but it also means every ambiguity in the description is a bug the model will hit, and every assumption you left implicit is a hole the model will fall into.

Consider a tool called `create_ticket` with fields `title`, `body`, and `priority`. The schema says `priority` is a string. The description says "the priority of the ticket". Nothing tells the model that valid values are `low`, `medium`, `high`, or that `high` triggers a pager, or that the team convention is to put the customer name in the title. A human reading a README would know; the model only sees the schema. The fix is not to write a longer description for every field; it is to notice which facts are load-bearing and put them where the model will read them. Enums for the priority, a sentence about the pager, an example title.

Self-description has a cost that is easy to underestimate. Every word in a description is tokens the model pays for on every turn, whether or not the tool is called. A server with twenty tools and a paragraph each is spending real context on documentation that may never be used. This pushes toward terse, high-signal descriptions, which in turn pushes toward schemas that carry more of the meaning structurally — enums, required fields, nested objects with obvious names — so the prose can be short.

There is a deeper limitation: a schema can describe shape but not behaviour. It can say `path: string` but not "this tool follows symlinks" or "this tool will fail if the file is over 10MB" or "this tool is eventually consistent and may return stale data for a few seconds". Behavioural facts are exactly the ones a model needs to reason about failure and retry, and they are exactly the ones the schema cannot carry. The description is the only place they can live, and it is under pressure to stay short.

The practical resolution is to accept that the tool surface is a compressed, lossy documentation format, and to be ruthless about which losses you can afford. Shape belongs in the schema. Small enumerations belong in the schema. Examples belong in the description. Behavioural caveats belong in the description, but only the ones that change what the model should do. Everything else — the architecture, the history, the team conventions — belongs in your internal docs, where humans read it, not in the tool surface, where it competes with every other tool for the model's attention.

## 中文

喺大部分軟件入面，有兩樣嘢：程式碼同文件，而佢哋會慢慢、明顯咁漂移。喺一個 MCP server 入面，schema 同描述同時係文件，亦係模型唯一會讀到嘅嘢。冇 README、冇 onboarding 通話、冇 Slack channel。呢種壓縮好有力——即係一個寫得好嘅工具，可以俾任何 host 用，唔需要任何整合工作——但同時亦意味住描述入面每一個含糊，都係模型會撞到嘅 bug；每一個你留低嘅隱含假設，都係模型會跌落去嘅窿。

想像一個叫 `create_ticket` 嘅工具，欄位有 `title`、`body`、`priority`。Schema 話 `priority` 係字串，描述話「the priority of the ticket」。完全冇嘢話俾模型知合法值係 `low`、`medium`、`high`，又或者 `high` 會觸發 pager，又或者團隊慣例係將客戶名放喺 title 入面。人類睇 README 會知；模型只見到 schema。修正方法唔係為每個欄位寫更長嘅描述，而係辨認邊啲事實係承重嘅，然後放喺模型會讀到嘅地方。priority 用 enum、加一句講 pager、加個 title 例子。

自我描述有個成本，好容易低估。描述入面每一個字，都係模型每個回合都要俾嘅 token，無論個工具叫唔叫。一個有二十個工具、每個一段描述嘅 server，就係喺度用真實嘅 context 去養一啲可能永遠用唔到嘅文件。呢個壓力推向精簡、高訊號嘅描述，而咁又推向用 schema 結構性咁承載更多意義——enum、必填欄位、名字明顯嘅巢狀物件——令到文字可以短。

仲有個更深嘅限制：schema 可以描述形狀，但描述唔到行為。佢可以話 `path: string`，但講唔到「呢個工具會跟隨 symlink」、「檔案大過 10MB 就會失敗」、「呢個工具係最終一致，可能幾秒內回傳舊資料」。行為性嘅事實，正正就係模型推理失敗同重試時最需要嘅，亦正正係 schema 承載唔到嘅。描述係佢哋唯一可以住嘅地方，而描述又受住要短嘅壓力。

實際嘅解法，係接受工具表面係一種壓縮、有損嘅文件格式，然後狠心咁判斷邊啲損失你負擔得起。形狀放喺 schema。細小嘅枚舉放喺 schema。例子放喺描述。行為性嘅注意事項放喺描述，但只限於會改變模型行為嗰啲。其他一切——架構、歷史、團隊慣例——放喺你內部文件，俾人讀，唔好放喺工具表面同其他工具爭奪模型嘅注意力。

## Key Takeaway

The tool surface is compressed, lossy documentation: put shape in the schema, load-bearing behaviour in the description, and everything else somewhere humans read.

## Related Concepts
- Schema fidelity
- The cost of a schema

## Diagram
```mermaid
flowchart TD
    A[Tool Schema and Description] --> B[Only Artifact Model Reads]
    B --> C[Model Infers Intent]
    C --> D[Ambiguity Causes Misuse]
    B --> E[Tokens Spent Every Turn]
    E --> F[Push Toward Terse Prose]
    F --> G[Shift Meaning Into Schema]
    G --> H[Enums Required Fields Examples]
    C --> I[Shape Described Behaviour Hidden]
```
