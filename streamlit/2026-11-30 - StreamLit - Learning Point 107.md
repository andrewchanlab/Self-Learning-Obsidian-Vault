---
title: "2026-11-30 - StreamLit - Learning Point 107"
tags:
  - learning
  - streamlit
created: 2026-11-30
---

# Streamlit's Default Keyboard and Focus Behaviour: What Tab Order, Enter, and Text Inputs Actually Do

## English

Streamlit does not give you an explicit keyboard API, but every widget has a default keyboard contract that surprises people. A text_input fires a rerun when the user presses Enter or when the field loses focus — not on every keystroke by default. That is why typing into a search box feels laggy on a slow script: each committed value triggers a full rerun. A st.button fires on click and also responds to Enter when it has focus, which is why a lone button on a page often acts like a form submit even without st.form. st.form changes this: inside a form, Enter in a text field does not submit; only the form's submit button does. Tab order follows the order elements appear in the script, with sidebar elements typically reached after the main area on most browsers, and st.container with border does not create a focus trap — tabbing moves straight through. Multiselect and selectbox open on Enter or Space when focused and close on Escape, and st.data_editor's cells become individually focusable inputs. None of this is documented as a keyboard API, but it is the contract users feel. If you are building something that needs to feel like a real app, test it with the keyboard, not just the mouse: tab through the sidebar, hit Enter in each field, and see which rerun fires. If a text field is causing too many reruns, wrap it in st.form or use on_change callbacks with explicit commit. If an unexpected Enter is triggering a button, move the button into a form or reorder so the field is not adjacent. The lesson: Streamlit's default keyboard behaviour is a consequence of the widget and rerun model, not a designed feature, and knowing the defaults lets you steer them.

## 中文

Streamlit 冇明文嘅鍵盤 API，但每個 widget 都有一個預設鍵盤契約，成日令人詫異。text_input 係用戶撳 Enter 或者個欄位失去焦點先至觸發 rerun——預設唔係每個按鍵都觸發。所以喺慢 script 度打字入搜尋框會覺得卡：每次 commit 值都觸發一次完整 rerun。st.button 撳落去就觸發，有焦點時撳 Enter 都會，所以一頁得一個掣嘅時候，佢好多時似 form submit，就算冇 st.form 都係。st.form 就改變呢點：喺 form 入面，文字欄撳 Enter 唔會提交，淨係 form 嘅提交掣先會。Tab 次序跟 script 入面元素出現嘅次序行，大部分瀏覽器入面 sidebar 元素通常喺主區之後先到，而 st.container 加咗 border 都唔會整 focus trap——Tab 會直接穿過。Multiselect 同 selectbox 有焦點時撳 Enter 或 Space 打開，撳 Escape 關閉，而 st.data_editor 嘅格仔會變成可以逐個 focus 嘅輸入。呢啲嘢冇寫成鍵盤 API，但係用戶感受到嘅契約。如果你想整到似真 app，就要用鍵盤測，唔好淨係用滑鼠：Tab 過 sidebar、每個欄撳 Enter，睇邊個 rerun 會觸發。如果文字欄觸發太多次 rerun，就用 st.form 包住，或者用 on_change callback 配明確 commit。如果有不預期嘅 Enter 撳到個掣，就將個掣搬入 form，或者調次序令個欄唔好黐住個掣。教訓係：Streamlit 預設鍵盤行為係 widget 同 rerun 模型嘅後果，唔係刻意設計嘅功能，識得預設值就駕馭得到。

## Key Takeaway

Streamlit has no keyboard API, but every widget has a default keyboard contract — text inputs commit on Enter or blur, forms change what Enter means, and tab order follows script order — so test with the keyboard to catch reruns you did not intend.

## Related Concepts
- The st.form Contract: Why Submit Buttons Change When Your Code Runs
- Forms and Batched Inputs: Controlling When a Rerun Fires

## Diagram
```mermaid
flowchart TD
    A[User presses key] --> B{Widget focused}
    B --> C[Text Input]
    B --> D[Button]
    B --> E[Form Field]
    B --> F[Select Widget]
    C --> G[Enter or blur commits value and reruns]
    D --> H[Enter or click fires and reruns]
    E --> I[Enter ignored only submit button reruns]
    F --> J[Enter or Space opens Escape closes]
```
