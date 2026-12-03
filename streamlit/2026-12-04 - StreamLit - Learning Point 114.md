---
title: "2026-12-04 - StreamLit - Learning Point 114"
tags:
  - learning
  - streamlit
created: 2026-12-04
---

# The Widget Label Is a Visible String, the Key Is an Invisible Address

## English

Every input widget in Streamlit takes both a label and an optional key, and beginners often treat them as interchangeable. They are not. The label is a human-facing string that appears in the browser next to the control; it can be any language, can contain emoji, and can even change between runs without breaking anything. The key is an internal identifier that Streamlit uses to match the widget on this run to the widget on the previous run so it can decide which saved value to hand back. If you do not supply a key, Streamlit derives one from the label, the widget type, and a few other properties. That derivation is the reason two widgets with the same label in the same script can collide, and the reason renaming a label silently resets a user's input.

A concrete example makes the danger obvious. Suppose you write `st.slider("Threshold", 0, 100)` and a user drags it to 42. On the next rerun Streamlit looks for a widget whose identity matches the one it saw last time, finds it, and returns 42. Now you change the label to `"Cutoff"` because you decided the word was clearer. The identity changes, the saved value no longer matches, and the slider snaps back to its default. Nothing in your code looks wrong; the user just loses their setting. The same thing happens if you generate widgets inside a loop with an f-string label that depends on a value that changes between runs.

The fix is to supply an explicit key whenever the widget's identity must be stable across edits. `st.slider("Threshold", 0, 100, key="threshold")` pins the address regardless of what the label says. The label becomes purely cosmetic, and you can localise it, reword it, or add a unit suffix without disturbing the stored value. This is why production Streamlit code tends to be littered with keys: they are not decoration, they are the contract that says "this is the same input as before, whatever it currently looks like."

There is a second subtlety: the key is also how you reach the widget's value from `st.session_state`. Writing `st.session_state["threshold"]` reads the current value, and assigning to it before the widget is instantiated sets the initial value. That two-way channel only exists if you named the widget. Unkeyed widgets are readable inside the same run via their return value, but they are effectively anonymous to the rest of your code.

A useful mental model is a filing cabinet. The label is the sticky note on the front of the drawer, written for humans. The key is the drawer's slot number, written for the filing system. You can relabel the drawer as often as you like; as long as the slot number stays the same, the contents are still there when you come back. Treat every widget whose value matters beyond a single run as needing a key, and treat label changes as safe only when the key is present.

## 中文

Streamlit 裡面每一個輸入組件都會收一個 label 同一個可選嘅 key，好多初學者會當佢哋係同一樣嘢，但其實完全唔同。Label 係俾人睇嘅字串，會喺瀏覽器入面出現喺控件旁邊；你可以用任何語言寫、可以加 emoji、甚至可以每次運行都唔同，都唔會搞壞任何嘢。Key 就係內部識別碼，Streamlit 靠佢去配對「今次運行嘅組件」同「上一次運行嘅組件」，從而決定要交返邊個已儲存嘅值俾你。如果你唔俾 key，Streamlit 會由 label、組件類型同其他幾個屬性推導出一個。呢個推導機制就係為什麼同一個 script 入面兩個同名 label 嘅組件會撞，亦係為什麼改咗 label 之後用戶嘅輸入會無聲無息咁被重設。

舉個具體例子就即刻睇到危險位。假設你寫 `st.slider("Threshold", 0, 100)`，用戶拉到 42。下一次 rerun 嘅時候，Streamlit 會搵一個身份同上次吻合嘅組件，搵到就交返 42。而家你覺得「Cutoff」清楚啲，就改咗個 label。身份變咗，儲存嘅值對唔上，slider 就彈返去預設值。你啲 code 睇落完全冇問題，但用戶嘅設定就咁冇咗。如果你喺 loop 入面用 f-string 砌 label，而個 f-string 依賴一個每次運行都唔同嘅值，都會出現同樣情況。

解決方法就係：凡係身份要跨編輯保持穩定嘅組件，都自己俾個明確嘅 key。`st.slider("Threshold", 0, 100, key="threshold")` 就將個地址釘死，無論 label 寫咩都唔會影響。Label 變成純粹裝飾，你可以本地化、改措辭、加單位，都唔會騷擾到儲存嘅值。呢個就係為什麼生產級嘅 Streamlit code 通街都係 key：佢哋唔係裝飾，而係一份契約，講明「呢個就係之前嗰個輸入，無論佢而家睇落係咩樣」。

仲有第二層微妙之處：key 亦係你由 `st.session_state` 接觸組件值嘅通道。寫 `st.session_state["threshold"]` 就讀到當前值；喺組件被實例化之前賦值，就等於設定初始值。呢條雙向通道只有喺你命名咗個組件之後才存在。冇 key 嘅組件喺同一次運行入面可以靠返回值讀到，但對你其餘嘅 code 嚟講基本上係匿名嘅。

一個好用嘅心智模型係 filing cabinet（檔案櫃）。Label 係貼喺櫃桶前面嘅便利貼，寫俾人睇。Key 係櫃桶嘅格號，寫俾檔案系統睇。你可以隨便改便利貼上面嘅字，只要格號唔變，你返嚟嘅時候啲嘢仲喺度。凡係個值要跨越單次運行都存在嘅組件，都當佢需要一個 key；而改 label 呢件事，只有喺有 key 嘅情況下才叫安全。

## Key Takeaway

Labels are for humans and can change freely; keys are the stable address Streamlit uses to remember a widget's value, so give a key to any input whose value must survive a rerun or an edit.

## Related Concepts
- The Widget Identity System
- st.session_state

## Diagram
```mermaid
flowchart TD
    A[User drags slider to 42] --> B[Widget identity computed]
    B --> C{Key supplied}
    C -->|yes| D[Stable key threshold]
    C -->|no| E[Key derived from label and type]
    D --> F[Value 42 restored next run]
    E --> G[Label edited or loop changes]
    G --> H[Identity changes value resets]
```
