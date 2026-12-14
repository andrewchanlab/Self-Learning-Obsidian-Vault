---
title: "2026-12-14 - MCP - Learning Point 152"
tags:
  - learning
  - mcp
created: 2026-12-14
---

# Units, Encoding, and the Quiet Ambiguity of Numbers

## English

A tool schema can say a parameter is a number and still be wildly ambiguous. Is that number bytes or megabytes? Seconds or milliseconds? A Unix epoch or an ISO 8601 string? Celsius or Fahrenheit? The JSON Schema type system knows about numbers, strings, and booleans, but it knows nothing about units, and the model filling in the argument has only the description text to go on. When the description says 'size limit', the model may reasonably guess 1000 means a thousand bytes, a thousand kilobytes, or a thousand items. Every one of these guesses is a plausible reading of a badly specified contract.

The fix is to make units part of the name and the description, not something the reader must infer. Prefer parameter names like timeout_ms, size_bytes, or temperature_celsius over bare timeout, size, or temperature — the unit becomes impossible to miss and the model has less room to improvise. In the description, state the accepted range and the default explicitly, and give one worked example: 'timeout_ms: integer, milliseconds, between 100 and 30000; defaults to 5000.' A single concrete example does more for correctness than a paragraph of prose, because the model can pattern-match against it.

Encoding brings a parallel set of traps. Binary data in JSON has to be text, so it is usually base64-encoded; a model that forgets this will happily hand you a raw string and wonder why the server rejects it. Large numbers are another hazard: many JSON parsers in dynamically typed languages turn every number into a double-precision float, so identifiers beyond about 2^53 lose precision silently. If your tool deals with large integer IDs, snowflake-style keys, or monetary amounts in minor units, consider passing them as strings and saying so in the description, rather than trusting every hop in the chain to preserve exactness.

Dates deserve their own paragraph because they combine units and encoding. An ISO 8601 string with an explicit offset is unambiguous; a bare 'YYYY-MM-DD' is ambiguous about timezone and about whether it means a day, an instant, or a range. A Unix timestamp is unambiguous only if everyone agrees on seconds versus milliseconds — and they frequently do not. Pick one representation per field, document it, and be consistent across every tool in your server so the model does not have to relearn the convention on each call.

There is a deeper lesson here about what a schema can and cannot carry. JSON Schema can constrain shape, type, and even enumerated values, but semantics — what the number means — live only in the description and in the model's prior expectations. That means unit ambiguity is not a schema bug you can fix with a validator; it is a documentation and naming discipline. Treat every numeric field as if a stranger will read it with no context, because in effect that is exactly what the model is doing.

## 中文

一個工具結構描述可以註明某個參數是數字，卻依然極度含糊。那個數字是位元組還是百萬位元組？秒還是毫秒？Unix 紀元時間還是 ISO 8601 字串？攝氏還是華氏？JSON Schema 的型別系統認識數字、字串和布林值，卻對單位一無所知；而負責填寫引數的模型，只有描述文字可以依靠。當描述寫著「大小限制」，模型很合理地會猜 1000 代表一千位元組、一千 KB，還是一千個項目。以上每一個猜測，都是對一份規格不清的合約的合理解讀。

解決辦法是讓單位成為名稱和描述的一部分，而不是留給讀者去推斷。參數名稱寧可寫成 timeout_ms、size_bytes、temperature_celsius，也不要寫成光禿禿的 timeout、size、temperature——單位變得不可能看漏，模型也就少了即興發揮的空間。在描述裡明確寫出可接受範圍和預設值，並給一個具體例子：「timeout_ms：整數，毫秒，介乎 100 至 30000；預設 5000。」一個具體例子對正確性的幫助，勝過一整段文字，因為模型可以拿它來做模式比對。

編碼帶來另一組平行的陷阱。JSON 裡的二進位資料必須是文字，所以通常用 base64 編碼；忘記這一點的模型會若無其事地交給你原始字串，然後奇怪為何伺服器拒絕。大數字是另一個危險：許多動態型別語言的 JSON 解析器會把每個數字變成雙精度浮點數，於是超過約 2^53 的識別碼會無聲無息地失去精度。如果你的工具處理大整數 ID、snowflake 式主鍵，或以最小貨幣單位表示的金額，可以考慮用字串傳遞並在描述中說明，而不是信任鏈條上每一站都會保留精確度。

日期值得獨立一段，因為它同時牽涉單位和編碼。帶明確偏移量的 ISO 8601 字串沒有歧義；光禿禿的「YYYY-MM-DD」則在時區上有歧義，也在「它代表一日、一個瞬間，還是一個範圍」上有歧義。Unix 時間戳記只有在所有人都同意用秒還是毫秒時才沒有歧義——而大家經常不同意。每個欄位只選一種表示法、寫明它，並在伺服器內每一個工具保持一致，令模型不必每次呼叫都重新學習慣例。

這裡有一個更深的教訓，關於結構描述能承載什麼、不能承載什麼。JSON Schema 可以約束形狀、型別，甚至列舉值，但語意——那個數字到底代表什麼——只存在於描述文字和模型的既有預期之中。也就是說，單位含糊不是可以用驗證器修好的結構描述錯誤，而是一種命名與文件紀律。把每一個數值欄位都當成會被一個毫無背景的陌生人閱讀，因為實際上，模型正是那個陌生人。

## Key Takeaway

Put units in the parameter name and a worked example in the description, because JSON Schema constrains shape but never meaning.

## Related Concepts
- The Two Audiences of Every Tool Schema
- Tool Descriptions as Prompt Engineering

## Diagram
```mermaid
flowchart TD
    A[Tool schema says number] --> B[Model reads description]
    B --> C[Unit is ambiguous]
    C --> D[Model guesses bytes or megabytes]
    C --> E[Model guesses seconds or milliseconds]
    C --> F[Model guesses epoch or ISO string]
    D --> G[Bad arguments and server rejects]
    E --> G
    F --> G
    G --> H[Fix uses unit in name and example]
```
