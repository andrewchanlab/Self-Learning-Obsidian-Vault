---
title: "2026-11-27 - MCP - Learning Point 105"
tags:
  - learning
  - mcp
created: 2026-11-27
---

# Graceful Degradation: Designing a Server That Fails Well

## English

Servers break. Upstream APIs go down, credentials expire, disks fill, rate limits bite. The question is not whether your MCP server will fail but what the model sees when it does. A server that returns an opaque 'internal error' leaves the model with nothing to reason about. A server that returns a structured, specific failure ('the calendar API returned 429, retry after 60 seconds') gives the model something to act on: it can wait, try a different tool, or tell the user.

MCP distinguishes between protocol errors and tool errors. A protocol error is a JSON-RPC error, meaning the request itself was malformed or the method does not exist; the client handles it at the transport level. A tool error is a successful JSON-RPC response whose content describes a failure the tool encountered. That second kind is the one the model actually reads and reasons about. Getting this distinction right matters: if you return every failure as a JSON-RPC error, the model may never see it, because the client treats it as a transport problem rather than a result.

The content of a tool error should be written for two audiences. The model needs a short, actionable summary: what failed, whether retrying might help, and what alternative exists. The human reading the transcript needs enough detail to debug. A good pattern is a concise human-readable message plus a structured field (an error code, a retry hint, a partial result) that the model can pattern-match on. Vague errors force the model to guess, and guessing leads to retry loops that burn tokens and time.

Degradation is not only about errors. It is also about returning partial results when the full result is unavailable. If a search tool can reach three of five backends, returning the three with a clear note that two were unreachable is far more useful than failing the whole call. Similarly, a tool that can return a cached answer when the live service is down is often better than returning nothing, provided the cache age is disclosed so the model can weigh it.

Finally, consider the shape of failure over time. A server that fails fast and cleanly is easier to reason about than one that hangs. Timeouts, circuit breakers, and clear 'service unavailable' responses let the host and the model make decisions instead of waiting. The best failure is one the model can recover from without the user ever noticing.

## 中文

Server 一定會壞。上游 API 掛咗、憑證過期、磁碟爆滿、rate limit 觸發。問題唔係你嘅 MCP server 會唔會失敗，而係佢失敗嗰陣模型見到啲乜。一個回傳「internal error」呢啲冇內容嘅錯誤嘅 server，等於乜都冇畀模型去推理。一個回傳結構化、具體失敗嘅 server（例如「calendar API 回傳 429，60 秒後重試」）就畀咗模型可以行動嘅資訊：佢可以等、可以試第二個工具、或者話畀使用者知。

MCP 區分協議錯誤同工具錯誤。協議錯誤係 JSON-RPC 錯誤，意思係請求本身格式有問題或者方法唔存在；client 喺 transport 層面處理佢。工具錯誤係一個成功嘅 JSON-RPC 回應，但佢嘅內容描述咗工具遇到嘅失敗。第二種先係模型真正會讀同推理嘅。搞清呢個區分好重要：如果你將所有失敗都當 JSON-RPC 錯誤回傳，模型可能永遠見唔到，因為 client 會當佢係 transport 問題而唔係一個結果。

工具錯誤嘅內容應該為兩個受眾而寫。模型需要一個簡短、可行動嘅摘要：乜嘢失敗咗、重試有冇用、有咩替代方案。睇 transcript 嘅人就需要足夠細節去 debug。一個好嘅模式係一句精簡嘅人話訊息，加一個結構化欄位（錯誤碼、重試提示、部分結果），等模型可以 pattern-match。含糊嘅錯誤逼模型去估，而估就會導致重試迴圈，燒 token 又燒時間。

降級唔止關於錯誤。佢亦關於喺完整結果攞唔到嘅時候回傳部分結果。如果一個搜尋工具去到五個後端其中三個，回傳嗰三個並清楚註明兩個連唔到，遠比成個呼叫失敗有用。同樣，一個喺實時服務掛咗嗰陣可以回傳快取答案嘅工具，通常好過乜都唔返，前提係要披露快取嘅年齡，等模型可以自己衡量。

最後，要考慮失敗隨時間嘅形狀。一個快速而乾淨咁失敗嘅 server，比一個吊死嘅 server 容易推理得多。Timeout、circuit breaker、同清楚嘅「service unavailable」回應，令 host 同模型可以作出決定而唔係乾等。最好嘅失敗，係模型可以自己復原、而使用者完全唔覺嘅嗰種。

## Key Takeaway

A tool failure should be a structured, model-readable result rather than an opaque error, because recovery depends on the model understanding what went wrong and what to try next.

## Related Concepts
- JSON-RPC error objects versus tool-level errors
- Partial results and circuit breakers

## Diagram
```mermaid
flowchart TD
    A[Tool call arrives] --> B{Request valid}
    B -->|No| C[JSON RPC protocol error]
    B -->|Yes| D[Tool runs]
    D --> E{Upstream failure}
    E -->|No| F[Return success result]
    E -->|Yes| G{Tool error result}
    G --> H[Structured failure with code and retry hint]
    G --> I[Partial results with note]
```
