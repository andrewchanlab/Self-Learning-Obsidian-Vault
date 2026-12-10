---
title: "2026-12-08 - MCP - Learning Point 134"
tags:
  - learning
  - mcp
created: 2026-12-08
---

# The Model's Belief About a Tool Is a Cache That Never Invalidates

## English

When a model reads a tool's description, it forms a belief about how that tool behaves. That belief is not stored anywhere explicit; it lives implicitly in the model's reasoning over the conversation. The important consequence is that this belief behaves like a cache with no invalidation policy. Once the model has decided that a tool 'returns a list of users' or 'takes a date in ISO format', it will keep acting on that assumption for the rest of the conversation, even if the server's actual behaviour has changed. If the tool starts returning a single user object instead of a list, the model will not notice unless the result contradicts its expectation loudly enough to force a re-read.

This is why live schema changes are so dangerous in an agentic setting. In a traditional API, a client that calls the wrong shape gets an immediate error, and the developer fixes the code. In an MCP conversation, the client is a language model that will happily misinterpret a subtly different response and keep going. The error may not surface for several turns, and by then the model has built further reasoning on a false premise. The failure is not a crash; it is a quiet drift into nonsense.

The mitigation is to treat the model's belief as a resource that the server is responsible for keeping accurate. There are a few practical techniques. First, keep tool descriptions and schemas stable within a session: if a tool must change shape, expose the new behaviour under a new tool name rather than mutating the old one mid-conversation. Second, when a tool's result deviates from what the model expects, return an error that explicitly names the mismatch, so the model is forced to update its belief rather than rationalise the anomaly. Third, include version information in the tool's description so that a model that re-reads it can tell whether its cached understanding is stale.

A useful analogy is a compiler that has already inlined a function. Once the compiler has substituted the function body at the call site, changing the original function has no effect on the compiled code. The model is doing something similar: it has inlined its understanding of the tool into its plan. To change the behaviour, you have to recompile, which in practice means starting a new session or explicitly re-reading the tool definition.

This also explains why servers that are 'helpfully' dynamic — returning different schemas depending on the user, the time of day, or the current data — can be surprisingly hard to work with. The model cannot tell whether a difference is meaningful or incidental. A server that presents a stable, predictable surface, even if that surface is slightly less expressive, is easier for the model to reason about, and therefore more reliable in practice.

## 中文

當模型讀到某個工具的說明，它會對該工具的行為形成一個信念。這個信念並沒有明確儲存在任何地方；它隱含地存在於模型對整段對話的推理之中。重要的後果是：這個信念的行為就像一個沒有失效策略的快取。一旦模型認定某工具「回傳使用者清單」或「接受 ISO 格式的日期」，它就會在對話餘下部分持續依此假設行動，即使伺服器的實際行為已經改變。若工具開始回傳單一使用者物件而非清單，除非結果強烈到足以迫使模型重新閱讀，否則模型不會察覺。

這就是為何在代理式情境下，即時變更結構描述如此危險。在傳統 API 中，呼叫錯誤形狀的客戶端會立刻收到錯誤，開發者修正程式碼。在 MCP 對話中，客戶端是一個語言模型，它會欣然誤解微妙不同的回應並繼續前進。錯誤可能好幾輪之後才浮現，而屆時模型已在錯誤前提上建立了更多推理。失敗不是當機，而是悄悄漂向胡言亂語。

緩解之道，是把模型的信念視為一項伺服器有責任維持準確的資源。有幾個實用技巧。第一，在同一工作階段內保持工具說明與結構描述穩定：若工具必須改變形狀，就以新的工具名稱暴露新行為，而不是在對話中途變更舊工具。第二，當工具結果偏離模型預期時，回傳明確指出不符之處的錯誤，迫使模型更新信念，而不是把異常合理化。第三，在工具說明中納入版本資訊，讓重新閱讀的模型能判斷自己快取的理解是否過時。

一個有用的類比是已經把函式內聯（inline）的編譯器。一旦編譯器在呼叫點替換了函式本體，更改原始函式對已編譯的程式碼毫無影響。模型做的事類似：它已把對工具的理解內聯進它的計畫。要改變行為，你得重新編譯，實務上就是開新工作階段或明確重新閱讀工具定義。

這也解釋了為何那些「貼心」的動態伺服器——依使用者、時段或當前資料回傳不同結構描述——可能出奇地難用。模型無法分辨差異是有意義的還是偶然的。一個呈現穩定、可預測介面的伺服器，即使表達力稍弱，也更容易讓模型推理，因而在實務上更可靠。

## Key Takeaway

A model's understanding of a tool is an implicit cache that never invalidates, so servers should keep their surface stable within a session and make deviations loud.

## Related Concepts
- Schema fidelity
- The model's working memory

## Diagram
```mermaid
flowchart TD
    A[Server Tool Schema] --> B[Model Reads Description]
    B --> C[Model Forms Belief]
    C --> D[Belief Cached In Reasoning]
    D --> E[Server Behavior Changes]
    E --> F[Result Differs From Belief]
    F --> G[Mismatch Error Forces Update]
    F --> H[Quiet Drift Into Nonsense]
```
