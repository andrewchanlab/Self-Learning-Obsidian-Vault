---
title: "2026-11-25 - StreamLit - Learning Point 87"
tags:
  - learning
  - streamlit
created: 2026-11-25
---

# The st.rerun-Free Loop: How Widgets Inside Loops Get Their Identities

## English

Most Streamlit tutorials show widgets called once, near the top of a script. But the framework lets you call st.text_input inside a for loop, and somehow each iteration gets its own independent widget with its own stored value. This works because of the widget identity system: Streamlit computes a stable element ID for each widget, and that identifier is what the browser's event gets routed back to on the next rerun. Since v1.55.0 the identity rules are key-first: if you supply a `key`, the key is the primary identity and changing the label, options or default no longer resets the widget; if you do not supply a key, the ID is derived from the widget's type and its identity-relevant arguments such as label, options, min/max, default, placeholder and help. Note what is deliberately excluded: callback functions, callback args and kwargs, label visibility and the `disabled` flag do not affect identity. If you call st.text_input('Name') five times in a loop with no key and no varying label, all five calls produce the same identity — and current Streamlit does not quietly collapse them. It raises a `DuplicateWidgetID` error, because it cannot tell which of the five you meant. The fix is either to vary the label per iteration (e.g. f'Name {i}') or to pass a unique key like key=f'name_{i}'; both make each call a distinct widget. Supplying a key is the more robust option, because the key then pins identity even if you later change the label. This is not a quirk — it is the only way a stateless script can distinguish five calls that look identical in source. The practical lesson: whenever you generate widgets dynamically, ask 'what makes this widget different from its siblings?' and encode that in the label or key. The same rule applies to st.button inside loops (each needs a unique key to fire independently), st.checkbox in list comprehensions, and st.selectbox in generated forms. The old symptom — a loop of checkboxes where toggling one toggled all of them — no longer describes current behaviour: that pattern now raises `DuplicateWidgetID` instead of sharing one widget's state.

## 中文

大部分 Streamlit 教學都係示範喺腳本頂部呼叫一次組件。但框架其實容許你喺 for 迴圈裡面呼叫 st.text_input，而且每次迭代竟然各自有獨立嘅組件同儲存值。呢個之所以行得通，係因為組件身份系統：Streamlit 會為每個組件計出一個穩定嘅 element ID，呢個識別碼就係下一次重跑時，瀏覽器事件會被路由返去嘅目標。由 v1.55.0 開始，身份規則係「key 優先」：如果你有提供 `key`，個 key 就係主要身份，之後改標籤、改選項或改預設值都唔會重設該組件；如果冇提供 key，ID 就會由組件類型同埋身份相關嘅參數（標籤、選項、min/max、預設值、placeholder、help）推導出嚟。要留意刻意排除咗乜：callback 函式、callback 嘅 args 同 kwargs、標籤可見性同 `disabled` 旗標都唔會影響身份。如果你喺迴圈裡面呼叫 st.text_input('Name') 五次，又冇 key、標籤又冇變，五次呼叫會產生同一個身份——而現時嘅 Streamlit 唔會靜靜哋將佢哋收埋成一個，佢會拋出 `DuplicateWidgetID` 錯誤，因為佢分唔出你係指邊一個。解決方法有兩個：每次迭代改一改標籤（例如 f'Name {i}'），或者傳一個獨一無二嘅 key，例如 key=f'name_{i}'；兩者都會令每次呼叫變成一個獨立組件。提供 key 係更穩陣嘅做法，因為咁樣即使日後改咗標籤，身份都鎖得住。呢個唔係古怪 bug——而係一個無狀態腳本，唯一可以分辨五次睇落一樣嘅呼叫嘅方法。實用嘅教訓係：每次動態生成組件，都要問一句「呢個組件同佢啲兄弟有咩唔同？」，然後將答案寫入標籤或者 key。同一條規則適用於迴圈裡面嘅 st.button（每個都要有獨立 key 先會各自觸發）、列表推導式裡面嘅 st.checkbox，以及動態表單裡面嘅 st.selectbox。舊嗰種症狀——一排 checkbox 撳一個就全部一齊跳——已經唔係現時嘅行為：嗰個寫法而家會直接拋 `DuplicateWidgetID`，而唔係共用同一個組件嘅狀態。

## Key Takeaway

Widgets created in loops need unique labels or keys, because Streamlit identifies them by a computed element ID — and two identical widgets on one page now raise `DuplicateWidgetID` rather than silently collapsing into one.

## Related Concepts
- The Widget Identity System
- Widget Keys and Callbacks

## Diagram
```mermaid
flowchart TD
    A[Widget call in loop] --> B{Key supplied}
    B -->|Yes| C[Key is the primary identity]
    B -->|No| D[ID derived from type and identity arguments]
    C --> E[Stable element ID]
    D --> E
    E --> F{ID unique on page}
    F -->|Yes| G[Independent widget state]
    F -->|No| H[Raise DuplicateWidgetID error]
    G --> I[Rerun routes events]
```
