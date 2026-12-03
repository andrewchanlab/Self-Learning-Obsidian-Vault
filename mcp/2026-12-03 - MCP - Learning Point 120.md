---
title: "2026-12-03 - MCP - Learning Point 120"
tags:
  - learning
  - mcp
created: 2026-12-03
---

# The Tool Call as a Story the Model Tells Itself

## English

Inside a single model turn, before any tool is called, there is a moment of narration. The model reads the conversation, reads the tool descriptions, and produces a short internal account of what it is about to do: "the user wants the deploy status, so I will call `get_deploy_status` with the service name they mentioned." That account is not visible in the protocol — it lives in the model's reasoning, sometimes in a thinking trace, sometimes not at all — but it determines which tool is called, with what arguments, and how the result is interpreted. Understanding this narrative layer is the difference between designing tools the model can use and designing tools the model uses badly.

The narrative has a shape. It starts with a goal inferred from the conversation, moves to a candidate tool whose description seems to match, fills in arguments from context, and predicts an outcome. Every step can fail. The goal can be misread — the user said "check the deploy" meaning "is it healthy" while the model reads it as "show me the last deploy time." The tool match can be wrong — two tools both mention "deploy" and the model picks the one whose description is more vivid, not the one that actually answers the question. The arguments can be plausible but wrong — the service name from three turns ago is stale. The predicted outcome can be wrong — the model expects a status string and gets a structured object it does not know how to read.

A server that understands this narrative can design for it. Tool descriptions that name the question the tool answers, not just the action it performs, give the model a better match target: "returns the current health of a deployed service" is a stronger narrative hook than "queries deploy status API." Argument schemas that constrain the model's guesses — enums for status values, patterns for identifiers — reduce the space of wrong arguments. And result shapes that confirm or deny the model's prediction give it a signal to update on: a result that says "service is healthy, last checked 30 seconds ago" confirms the narrative; a result that says "service not found, did you mean X?" corrects it.

The narrative layer also explains why the same tool can succeed in one conversation and fail in another. The tool has not changed; the story the model is telling has. In a conversation where the user has been talking about a specific staging environment, the model's narrative fills in "staging" as the environment argument without being asked. In a conversation about production, it fills in "production." If the server's argument schema does not require an explicit environment, both calls succeed silently with different meanings, and the model may not notice the ambiguity until the results diverge. Making the environment a required, enumerated argument forces the narrative to be explicit, which is safer even if it costs a token or two.

Finally, the narrative is the model's only record of what it did. When the conversation grows long and earlier turns scroll out of context, the model's account of "I already checked the deploy status" is what it relies on, not the actual result. If the tool result was ambiguous or the model's summary of it was loose, the model's memory of its own action drifts from what actually happened. Servers cannot fix this directly, but they can make it harder to misremember: return results that are easy to summarise accurately, include the key facts prominently, and avoid burying the answer in a wall of structured data the model will paraphrase badly. A tool that returns ten fields when one matters is a tool that invites the model to remember the wrong one.

## 中文

在單一模型回合內、任何工具被呼叫之前，有一段敘述的時刻。模型讀對話、讀工具描述，然後產生一段簡短的內在敘事：使用者想知道部署狀態，所以我要用他提到的服務名稱呼叫 `get_deploy_status`。這段敘事在協議中不可見——它活在模型的推理裡，有時在思考軌跡中，有時完全沒有——但它決定了呼叫哪個工具、用什麼參數、以及如何解讀結果。理解這層敘事，就是「設計出模型會用的工具」與「設計出模型用得很糟的工具」之間的差別。

敘事有它的形狀。它從對話中推斷出的目標開始，移動到描述看似匹配的候選工具，從上下文填入參數，並預測結果。每一步都可能出錯。目標可能被誤讀——使用者說「檢查一下部署」意思是「它健康嗎」，模型卻讀成「給我看上次部署時間」。工具匹配可能出錯——兩個工具都提到「deploy」，模型選了描述更生動的那個，而不是真正能回答問題的那個。參數可能看似合理卻錯誤——三回合前的服務名稱已經過時。預測結果可能出錯——模型期待一個狀態字串，卻拿到一個它不知道怎麼讀的結構化物件。

理解這段敘事的伺服器可以為它設計。工具描述若能指出工具回答的是什麼問題、而非只講它執行什麼動作，就給了模型更好的匹配目標：「回傳某個已部署服務的當前健康狀態」比「查詢部署狀態 API」是更強的敘事鉤子。約束模型猜測的參數 schema——狀態值用 enum、識別碼用 pattern——能縮小錯誤參數的空間。而能確認或否定模型預測的結果形狀，則給它可更新的訊號：回傳「服務健康，30 秒前檢查」確認敘事；回傳「找不到服務，你是指 X 嗎？」則修正它。

敘事層也解釋了為什麼同一個工具在一個對話中成功、在另一個對話中失敗。工具沒變，變的是模型正在講的故事。在使用者一直談論某個特定 staging 環境的對話裡，模型的敘事會自動把 environment 參數填成 staging，沒人要求它這麼做。在談 production 的對話裡，它填 production。如果伺服器的參數 schema 不要求明確的 environment，兩次呼叫都會默默成功但意義不同，模型可能直到結果分歧才注意到歧義。把 environment 設為必填、列舉的參數，會強迫敘事變得明確，即使多花一兩個 token 也更安全。

最後，敘事是模型對「自己做了什麼」唯一的紀錄。當對話變長、早先的回合滑出上下文，模型依賴的是「我已經檢查過部署狀態」這套說法，而不是實際結果。如果工具結果模稜兩可，或模型對它的摘要鬆散，模型對自身行動的記憶就會與實際發生的事漸行漸遠。伺服器無法直接修正這點，但可以讓「記錯」變得更難：回傳易於準確摘要的結果、把關鍵事實放在顯眼處、避免把答案埋在一堆模型會轉述得很糟的結構化資料裡。當只有一個欄位重要時卻回傳十個欄位，就是在邀請模型記錯那一個。

## Key Takeaway

The model narrates its own tool use before calling anything, so design descriptions, schemas, and results to make that narration accurate — and to make it easy to remember correctly later.

## Related Concepts
- Tool Descriptions as Prompt Engineering
- Tool Selection Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Read Conversation] --> B[Infer Goal]
    B --> C[Match Tool Description]
    C --> D[Fill Arguments From Context]
    D --> E[Predict Outcome]
    E --> F[Call Tool]
    F --> G[Interpret Result]
    G --> H[Update Narrative]
```
