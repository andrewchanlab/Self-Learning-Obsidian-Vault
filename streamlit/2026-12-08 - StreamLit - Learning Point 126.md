---
title: "2026-12-08 - StreamLit - Learning Point 126"
tags:
  - learning
  - streamlit
created: 2026-12-08
---

# Streamlit's Built-In Input Validation: What the Widgets Enforce and What They Leave to You

## English

Every Streamlit input widget performs a narrow, predictable slice of validation for you, and then quietly hands you the rest. A slider built with st.slider(min_value=0, max_value=100) cannot return 42.7 if you passed integers — the browser's range control constrains the value before it ever reaches Python, and Streamlit coerces the return type to match the type of the arguments you supplied. Similarly, st.number_input with min_value and max_value set will clamp or reject out-of-range submissions, and st.selectbox can only ever return one of the options you listed. This is real validation, but it is structural: it guarantees the shape and domain of the value, not its meaning. A number_input restricted to 1–10 will happily accept 7 even if 7 is a nonsense choice for your business rule (say, a month index where you wanted 1–12, or a quantity where zero is the only legal value under some condition).

The important mental model is that Streamlit's widgets enforce the contract you declared at the type and range level, and nothing more. If you pass options=["A", "B", "C"] to st.radio, the return value is guaranteed to be one of those three strings — you never need to write `if choice not in options: raise`. But you absolutely do need to write the cross-field rules: if the user picks "Custom" you must check that the accompanying text box is non-empty; if they pick a start date after an end date, st.date_input will not stop them. Streamlit gives you per-widget domain enforcement and leaves inter-widget consistency entirely to your script body.

A second subtlety is that the coercion happens on the way in, not on the way out. When you build a slider over floats, Streamlit will round-trip the value through the browser as a number and hand you back a Python float; when you build one over integers, it hands you back an int. But if you build a slider over a list of strings (which Streamlit supports for categorical sliders), the returned value is one of the strings, and comparisons like `value > "m"` are lexicographic, not numeric — a classic source of bugs when people assume sliders are always numeric. The lesson is to treat the return type as part of the contract and never assume a slider is a number just because it looks like one.

Finally, remember that validation you perform in Python is validation the user experiences as a rerun. If you raise st.error inside your script because a rule was violated, the user sees the error only after the widget's value has already been committed to session state. There is no built-in 'reject this submission and keep the old value' mechanism for arbitrary rules; you either accept the new value and show a warning, or you gate the whole block behind st.form and only commit on submit. Understanding which validations Streamlit gives you for free — type, range, and enumerated choice — versus which ones you must build yourself is what separates a widget that feels solid from one that quietly lets nonsense through.

In practice, a good pattern is to declare the tightest widget constraints you can (real min/max, real options list, correct type), then write a small pure function that checks the semantic rules and returns a list of human-readable problems, and render those with st.warning or st.error. That keeps the structural validation in the widget and the business validation in testable Python, which is the only place you can actually unit-test it.

## 中文

每一個 Streamlit 輸入組件都會幫你做一小片、可預期的驗證，然後靜靜把其餘的交回你手上。用 st.slider(min_value=0, max_value=100) 建立的滑桿，如果你傳入的是整數，它就不可能回傳 42.7——瀏覽器的 range 控件在你把值送到 Python 之前就已經限制住範圍，而 Streamlit 會把回傳值強制轉成跟你傳入參數一致的型別。同樣地，設了 min_value 和 max_value 的 st.number_input 會夾住或拒絕超出範圍的提交，而 st.selectbox 永遠只會回傳你列出的其中一個選項。這是真確的驗證，但屬於結構性的：它保證值的形狀和定義域，不保證值的意義。一個限制在 1–10 的 number_input 會欣然接受 7，即使 7 對你的業務規則來說是荒謬的選擇（例如你想要 1–12 的月份索引，或者某條件下只有零才是合法數量）。

重要的心智模型是：Streamlit 組件只在你於型別和範圍層面宣告的合約上把關，僅此而已。如果你把 options=["A", "B", "C"] 傳給 st.radio，回傳值保證是這三個字串之一——你永遠不需要寫 `if choice not in options: raise`。但你絕對需要寫跨欄位的規則：如果用戶選了「自訂」，你必須檢查伴隨的文字框不是空的；如果他們選的開始日期晚於結束日期，st.date_input 不會阻止他們。Streamlit 給你的是逐個組件的定義域把關，跨組件的一致性則完全留給你的腳本主體。

第二個微妙之處是：型別轉換發生在進入時，而非離開時。當你在浮點數上建立滑桿，Streamlit 會讓值以數字形式經瀏覽器往返，然後回傳一個 Python float；在整數上建立就回傳 int。但如果你在字串列表上建立滑桿（Streamlit 支援類別型滑桿），回傳值是其中一個字串，而 `value > "m"` 這種比較是字典序而非數值序——這是人們假設滑桿一定是數值時常踩的坑。教訓是把回傳型別視為合約的一部分，永遠不要因為它看起來像數字就假設滑桿是數值。

最後，記住你在 Python 裡做的驗證，用戶是以重跑的形式體驗到的。如果你因為規則被違反而在腳本裡 raise st.error，用戶只會在組件的值已經寫入 session state 之後才看到錯誤。對於任意規則，框架沒有內建的「拒絕這次提交並保留舊值」機制；你要麼接受新值並顯示警告，要麼把整段包在 st.form 後面，只在提交時才提交。搞清楚哪些驗證是 Streamlit 免費給你的——型別、範圍、列舉選項——哪些要你自己建，就是「感覺紮實」的組件和「靜靜放行垃圾」的組件之間的分界。

實務上，好的做法是宣告你能宣告的最緊約束（真實的 min/max、真實的選項列表、正確的型別），然後寫一個小型純函數檢查語意規則並回傳人類可讀的問題清單，再用 st.warning 或 st.error 渲染。這樣結構性驗證留在組件裡，業務驗證留在可測試的 Python 裡，而那是你唯一能真正做單元測試的地方。

## Key Takeaway

Streamlit widgets enforce type, range, and enumerated-choice constraints for free, but every cross-field or business-logic rule is yours to write and test.

## Related Concepts
- Widget Return Values and the Default-Value Trap
- Number Inputs, Sliders, and the Value Coercion You Did Not Ask For

## Diagram
```mermaid
flowchart TD
    A[User interacts with widget] --> B[Browser range control constrains value]
    B --> C[Streamlit coerces return type]
    C --> D[Per widget domain enforced]
    D --> E[Value shape and range guaranteed]
    E --> F[Meaning and business rule unchecked]
    F --> G[Script body validates cross field rules]
    G --> H[Inter widget consistency by developer]
```
