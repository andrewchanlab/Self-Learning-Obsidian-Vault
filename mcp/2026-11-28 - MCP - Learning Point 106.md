---
title: "2026-11-28 - MCP - Learning Point 106"
tags:
  - learning
  - mcp
created: 2026-11-28
---

# MCP and the Artifact Problem: Passing Large Things Without Stuffing the Context

## English

Most tool calls return small, tidy JSON: a number, a status, a short record. But real work often produces artifacts — a generated PDF, a 200 MB log extract, a rendered chart, a compiled binary, a 10,000-row CSV. In a plain request/response tool call, the only place for that artifact to go is the tool result, and the tool result flows straight into the model's context window. That is a category error: the model cannot read a binary blob, and even a giant text file will be truncated or will crowd out everything else. The artifact problem is the gap between "the tool produced something valuable" and "the model needs to see the bytes of it." These are almost never the same thing. The model usually needs a handle — a reference, a summary, a URI — not the payload itself.

MCP already gives you the vocabulary for this. A resource is identified by a URI and has a MIME type; it is designed to be referenced, not necessarily inlined. So the natural pattern is: the tool does the heavy work, writes the artifact somewhere addressable (a file path, an object-store key, an internal URL), and returns a small result that describes the artifact and points to it. The model sees "I created report.pdf, 14 pages, here is a two-sentence summary and a link," and the host or the user can open the real thing. Resources with subscriptions can even notify the client when the artifact changes, so a long-running render can be observed rather than polled.

There is a tradeoff. If you only ever return handles, the model may lose the ability to reason about the content — it cannot answer questions about the PDF if it never saw any of it. The pragmatic answer is layered: return a compact, model-legible digest (headings, row counts, the first few lines, a schema) alongside the handle, and let the host decide whether to fetch the full resource and feed a portion back. This is the same instinct as HTTP: you send headers and a body, and the body can be streamed or skipped. Treat the tool result as headers plus a pointer, and the resource as the body.

A concrete example: a data-analysis tool that runs a SQL query over a warehouse. Returning every row is wrong — the result set may be enormous. Returning only a count is also wrong — the model cannot sanity-check it. Returning a count, the column names and types, the first ten rows, and a resource URI for the full result lets the model reason, lets the user download the CSV, and keeps the context budget intact. The same shape works for images (return dimensions and a thumbnail reference), audio transcripts (return duration and a chunked resource), and code generation (return a diff summary and a file path).

The deeper lesson is that MCP's three primitives are not interchangeable substitutes — they are a division of labour. Tools do work and produce artifacts; resources make artifacts addressable; prompts wrap common workflows. Designing an artifact-heavy server well means deciding, for each output, which of those three the model actually needs at each moment, and refusing the lazy default of "just return everything as text." The servers that age best are the ones that treat the context window as a scarce, expensive channel and route bulk data around it.

## 中文

大部分工具呼叫都回傳細小、整齊嘅 JSON：一個數字、一個狀態、一小段記錄。但真實工作往往會產出「工件」（artifact）——一份生成嘅 PDF、一段 200 MB 嘅日誌節錄、一張畫好嘅圖表、一個編譯好嘅二進位檔、一個一萬行嘅 CSV。喺純粹嘅請求／回應式工具呼叫入面，呢件工件唯一可以去嘅地方就係工具結果，而工具結果會直接流入模型嘅上下文視窗。呢個係一個類別錯誤：模型根本讀唔到二進位 blob，就算係一大段純文字都會被截斷，或者擠走其他所有嘢。工件問題就係「工具產出咗有價值嘅嘢」同「模型需要睇到佢嘅位元組」之間嘅落差。呢兩件事幾乎永遠都唔係同一件事。模型通常需要嘅係一個把手——一個引用、一段摘要、一個 URI——而唔係負載本身。

MCP 本身已經提供咗呢套詞彙。資源（resource）由一個 URI 識別，有 MIME 類型，設計上就係俾人引用，而唔一定要內嵌。所以自然嘅模式係：工具做重活，將工件寫去一個可定址嘅地方（檔案路徑、物件儲存嘅 key、內部 URL），然後回傳一個細細嘅結果，描述件工件並且指向佢。模型見到「我建立咗 report.pdf，14 頁，以下係兩句摘要同一條連結」，而主機或者使用者可以打開真正嘅檔案。有訂閱功能嘅資源甚至可以喺工件改變時通知客戶端，咁一個長時間嘅渲染就可以被觀察，而唔使輪詢。

呢度有取捨。如果你永遠只回傳把手，模型可能會喪失推理內容嘅能力——如果佢由頭到尾都冇睇過份 PDF，佢就答唔到關於份 PDF 嘅問題。務實嘅答案係分層：回傳一段精簡、模型讀得明嘅摘要（標題、行數、頭幾行、schema），同時附上把手，再由主機決定要唔要抓取完整資源、餵一部分返去。呢個同 HTTP 嘅直覺一樣：你送標頭同主體，主體可以串流或者略過。將工具結果當成標頭加一個指標，將資源當成主體。

一個具體例子：一個喺資料倉儲上面跑 SQL 查詢嘅資料分析工具。回傳每一行係錯嘅——結果集可能極大。只回傳一個數都係錯嘅——模型冇辦法核對。回傳行數、欄名同類型、頭十行，再加一個指向完整結果嘅資源 URI，就俾模型推理、俾使用者下載 CSV，同時保住上下文預算。同一個形狀適用於圖像（回傳尺寸同縮圖引用）、音訊轉錄（回傳時長同分塊資源）、同程式碼生成（回傳 diff 摘要同檔案路徑）。

更深層嘅教訓係：MCP 嘅三個原語唔係可以互換嘅替代品——佢哋係一種分工。工具做嘢並產出工件；資源令工件可定址；提示（prompt）包裝常見工作流程。設計一個工件密集嘅伺服器，做得好就係要為每個輸出決定：模型喺嗰一刻實際需要邊一個原語，並且拒絕「總之全部當文字回傳」呢個懶惰嘅預設。最經得起時間考驗嘅伺服器，就係將上下文視窗當成稀缺、昂貴嘅通道，並且將大量資料繞過佢嚟路由嘅嗰啲。

## Key Takeaway

When a tool produces something big, return a handle and a digest, not the bytes — route the artifact through a resource URI and keep the context window for reasoning.

## Related Concepts
- MCP Resources
- Context window budgeting

## Diagram
```mermaid
flowchart TD
    A[Tool call runs heavy work] --> B[Artifact produced]
    B --> C[Write artifact to addressable store]
    C --> D[Build compact digest]
    D --> E[Return small result with handle]
    E --> F[Model sees digest and URI]
    F --> G[Host or user opens artifact]
    G --> H[Resource subscription notifies on change]
```
