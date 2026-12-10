---
title: "2026-12-06 - MCP - Learning Point 127"
tags:
  - learning
  - mcp
created: 2026-12-06
---

# Metadata That Never Reaches the Model: Annotations as Host-Only Hints

## English

MCP tools, resources, and prompts all carry a free-form description, but the protocol also defines a structured `annotations` object attached to each of them. These annotations are not instructions to the model; they are hints to the host. For tools, the spec defines hints such as `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint`. For resources, hints like `audience` (which values are intended for the user versus the assistant) and `priority` let a host decide what to surface and in what order. The crucial point is that these fields are advisory and untrusted by default: the specification explicitly says clients should treat annotations from a server as hints that may be wrong, because a malicious or buggy server can claim anything about itself. A host is free to ignore them entirely.

Think of annotations as the labels on a medicine bottle rather than the medicine itself. The label says 'take with food' and 'may cause drowsiness', but nothing physically stops you from ignoring it. The pharmacist (the host) reads the label and decides whether to hand you the bottle at all. A host might use `readOnlyHint: true` to auto-approve a tool without a confirmation dialog, while a tool marked `destructiveHint: true` might trigger a human-in-the-loop prompt every single time. That is a policy decision made entirely outside the model's context window.

Why does this separation matter? Because the model's context is expensive and adversarial. Every token you spend telling the model 'this tool is safe to call without asking' is a token the model can be tricked into misreading, and it is also a token that competes with the actual task. Annotations let a server communicate operational metadata — risk class, idempotency, whether a resource is meant for human eyes — to the software layer that is actually enforcing policy, without polluting the prompt. It is the same instinct as HTTP response headers: the body is for the consumer, the headers are for the infrastructure in between.

The practical trap is assuming annotations are enforced. They are not. If your server marks a tool `readOnlyHint: true` but the tool actually writes to a database, nothing in the protocol will catch you, and a host that trusted the hint may have skipped a confirmation gate. Annotations are a promise about behaviour, and the only thing backing that promise is your own code. Treat them as documentation for the host's policy engine, keep them accurate, and never rely on a remote server's annotations as a security control — that is what the permission model and consent boundary are for.

## 中文

MCP 的工具、資源與提示都帶有一個自由格式的 description，但協定同時定義了一個結構化的 `annotations` 物件，附加在每一個原語之上。這些標註並不是給模型的指令，而是給 host 的提示。以工具為例，規範定義了 `readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint` 等提示；以資源為例，`audience`（哪些值給使用者、哪些給助理）與 `priority` 讓 host 決定要呈現什麼、以什麼次序呈現。關鍵在於：這些欄位本質上是建議性的，預設不被信任——規範明言客戶端應把伺服器送來的標註視為可能出錯的提示，因為惡意或有 bug 的伺服器可以對自己作出任何聲稱。Host 完全可以選擇忽略它們。

可以把標註想像成藥瓶上的標籤，而不是藥本身。標籤寫著「隨餐服用」、「可能引致昏睡」，但沒有任何物理力量阻止你忽略它。藥劑師（host）讀了標籤，再決定要不要把整瓶藥交到你手上。Host 可以利用 `readOnlyHint: true` 讓某個工具免確認自動放行；而被標為 `destructiveHint: true` 的工具，則可能每一次呼叫都觸發人手審批。這完全是模型上下文視窗之外的政策決定。

為何這種分離如此重要？因為模型的上下文既昂貴又充滿對抗性。你花在告訴模型「這個工具可以安全呼叫、毋須詢問」的每一個 token，都是模型可能被誘導誤讀的 token，同時也是與真正任務競爭的 token。標註讓伺服器把營運層面的元數據——風險級別、冪等性、某資源是否適合人眼閱讀——傳達給真正執行政策的軟件層，而不汙染提示。這與 HTTP 回應標頭是同一個直覺：主體是給消費者看的，標頭是給中間的基礎設施看的。

實際的陷阱在於誤以為標註會被強制執行。它們不會。若你的伺服器把某工具標為 `readOnlyHint: true`，但該工具實際上會寫入資料庫，協定裡沒有任何東西會抓到這個矛盾；而信任了該提示的 host，可能已經跳過了確認關卡。標註是關於行為的承諾，而支撐這個承諾的只有你自己的程式碼。把它們當成寫給 host 政策引擎的文件，保持準確，並且永遠不要倚賴遠端伺服器的標註作為安全控制——那是權限模型與同意邊界的職責。

## Key Takeaway

Annotations are advisory metadata for the host's policy engine, not instructions to the model, and they are never enforced by the protocol.

## Related Concepts
- Consent boundary
- Tool descriptions as prompt engineering

## Diagram
```mermaid
flowchart TD
    A[Server sends tool resource prompt] --> B[Annotations object attached]
    B --> C[Host reads hints]
    C --> D[Host ignores hints]
    C --> E[Host applies policy]
    E --> F[Auto approve read only]
    E --> G[Human confirm destructive]
    C --> H[Model context untouched]
```
