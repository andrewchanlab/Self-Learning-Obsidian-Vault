---
title: "2026-12-12 - MCP - Learning Point 146"
tags:
  - learning
  - mcp
created: 2026-12-12
---

# The Tool Surface as a Set of Affordances, Not a Menu

## English

It is tempting to think of the model's tool list as a menu: the model reads it, picks an item, and orders. But a menu implies the items are independent and interchangeable, and that the only question is which one you want. A better frame comes from design theory: tools are affordances — possibilities for action that the environment offers to an agent. An affordance is not just a capability; it is a capability that is perceivable and that suggests its own use. A door handle affords pulling; a flat plate affords pushing. If you put a handle on a push-door, people pull. The model behaves the same way with badly shaped tools: it will use them in the way their description suggests, not the way the server intends.

This reframing has practical consequences. First, affordances are relational: they depend on the agent's abilities and the situation, not just on the object. A tool that is trivial for a model with a large context window may be unusable for one with a small budget, because the schema and examples alone consume too much of the turn. The same server, offered to two hosts, affords different things. Second, affordances compete. When several tools all afford "look something up," the model must discriminate, and it will discriminate on the thinnest of cues — a verb in the description, the order in the list, a single example. That is why near-duplicate tools cause selection failures: the affordances overlap and the model has no principled way to choose.

Third, affordances can be composed or hidden. A well-designed surface offers a small number of high-level affordances ("find the relevant document," "apply the policy") rather than a large number of low-level ones ("list files," "read file," "grep"). The low-level ones are still there, but they are reached through the high-level tool rather than exposed directly. This is the difference between handing someone a toolbox and handing them a power drill. The toolbox affords many things but requires the user to know which to pick; the drill affords one thing very clearly. Models, like people, do better with a small set of clearly shaped affordances than with a full workshop.

Fourth, affordances carry expectations about feedback. A button affords pressing because it visibly depresses. A tool that takes a long time and returns nothing until it finishes offers no feedback, and the model — which cannot see the clock — may call it again, assuming the first call failed. Designing the feedback channel (progress notifications, partial results, an immediate acknowledgement) is part of designing the affordance, not an afterthought. A tool that affords a long operation must also afford waiting.

Finally, affordances shape what the model believes exists in the world. If the surface has no tool for deleting a record, the model will tend to assume deletion is not possible, even if the underlying system supports it. The tool surface is a map, and maps are read as territory. Curating the surface is therefore not just about capability but about the model's ontology: what kinds of things it thinks it can do, and therefore what kinds of plans it will form. A surface that omits a capability does not merely fail to enable it; it quietly teaches the model that the capability is out of scope.

## 中文

我們很容易把模型的工具清單想成一份餐牌：模型讀它、選一項、下單。但餐牌意味著各項是獨立且可互換的，唯一的問題是你想要哪一項。更好的框架來自設計理論：工具是「可供性」（affordance）——環境向行動者提供的行動可能性。可供性不只是能力；它是可被感知、並暗示自身用法的能力。門柄可供拉；平板可供推。若你在推門上裝門柄，人們就會拉。模型面對形狀不佳的工具時也一樣：它會按描述的暗示去用，而不是按伺服器的本意去用。

這個重新框構有實際後果。第一，可供性是關係性的：它取決於行動者的能力和處境，而不只是物件本身。一個對大上下文視窗的模型而言輕而易舉的工具，對預算小的模型可能無法使用，因為光是結構描述和範例就吃掉了太多回合資源。同一個伺服器，提供給兩個主機，可供的東西就不同。第二，可供性會競爭。當多個工具都可供「查點東西」，模型必須分辨，而它會憑最微弱的線索分辨——描述中的一個動詞、清單中的次序、一個範例。這就是近乎重複的工具導致選擇失敗的原因：可供性重疊，模型沒有原則性的方法去選。

第三，可供性可以被組合或隱藏。設計良好的表面提供少量高層次可供性（「找出相關檔案」、「套用政策」），而非大量低層次可供性（「列出檔案」、「讀取檔案」、「grep」）。低層次的仍然存在，但透過高層次工具觸及，而非直接暴露。這是把工具箱交給人與把電鑽交給人的分別。工具箱可供很多事，但要求使用者知道選哪樣；電鑽非常清楚地可供一件事。模型和人一樣，面對少量形狀清晰的可用性，比面對整個工場做得更好。

第四，可供性帶有對回饋的期望。按鈕可供按下，因為它 visibly 下陷。一個耗時很久、完成前不返回任何東西的工具，沒有提供回饋，而看不到時鐘的模型可能再呼叫一次，以為第一次失敗了。設計回饋通道（進度通知、部分結果、即時確認）是設計可供性的一部分，而非事後補救。一個可供長時間操作的工，也必須可供等待。

最後，可供性塑造模型相信世界上存在甚麼。若表面沒有刪除記錄的工具，模型會傾向假設刪除不可能，即使底層系統支援。工具表面是一張地圖，而地圖會被當成領土來讀。因此策展表面不只是關於能力，也關於模型的本體論：它認為自己能做哪些種類的事，因而會形成哪些種類的計劃。一個省略了某項能力的表面，不只是未能促成它；它還悄悄教會模型該能力不在範圍之內。

## Key Takeaway

Tools are affordances rather than menu items: their shape tells the model how to use them, their competition shapes selection, and their absence quietly defines what the model believes is possible.

## Related Concepts
- The Tool Surface as a Map of the World
- Tool Selection Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Tool list read by model] --> B[Perceived affordances]
    B --> C[Affordances depend on agent ability]
    B --> D[Affordances compete for selection]
    D --> E[Near duplicate tools cause failures]
    B --> F[Affordances can be composed]
    F --> G[High level affordances first]
    G --> H[Low level tools hidden behind]
```
