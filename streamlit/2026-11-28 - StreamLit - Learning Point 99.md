---
title: "2026-11-28 - StreamLit - Learning Point 99"
tags:
  - learning
  - streamlit
created: 2026-11-28
---

# Radio Buttons, Selectboxes, and the Art of Constraining Choice

## English

Every input widget in Streamlit is a promise about what values your script can receive, and the choice widgets — st.radio, st.selectbox, st.multiselect, st.checkbox — are the ones that constrain that promise most tightly. st.radio renders every option as a visible row and returns exactly one of them; st.selectbox hides the options behind a dropdown and also returns exactly one; st.multiselect returns a list (possibly empty); st.checkbox returns a plain bool. Because the browser can only ever send back one of the options you supplied, your downstream code never has to validate that the user typed something weird — the widget is doing the validation for you at the UI layer. This is a quiet but real advantage over a text input: st.text_input hands you an arbitrary string, and every downstream branch has to defend against empty strings, typos, and injection-shaped surprises.

The subtle part is what happens when the options list changes between reruns. Suppose a selectbox is populated from a database query, and the query returns a different set of rows this time. Streamlit's widget identity system keys the widget on its label and other parameters, so if the previously selected value is no longer among the options, the widget's stored state becomes invalid and Streamlit falls back to the default — which is usually options[0] unless you set index explicitly. A user who picked 'customer 42' and then refreshed a filter can silently end up looking at 'customer 1' without any error. The fix is to compute the index yourself: figure out where the previously selected value sits in the new list, and pass that as index=, or keep the selection in st.session_state and reconcile it before rendering.

A related trap: st.radio and st.selectbox return the actual option object, not its string representation. If you pass a list of dictionaries or dataclass instances, you get the object back, and two options that print identically but are different objects will confuse the widget's identity matching. The safe pattern is to pass simple immutable values (strings, ints, tuples) as options and keep the rich objects in a parallel dict keyed by those values. That way the widget's equality check is cheap and predictable, and you never wonder why a radio button 'forgot' its selection.

Finally, consider the interaction between choice widgets and forms. Inside an st.form, a radio button does not fire a rerun on every click; the value is only transmitted when the form's submit button is pressed. That means the user can click through five options, change their mind, and only the final state reaches Python. Outside a form, every click is a rerun, which is fine for cheap logic but painful if the widget sits above an expensive query. The choice of widget and the choice of container are therefore linked decisions, not independent ones.

A practical rule: reach for st.radio when the option count is small (roughly under eight) and the user benefits from seeing all choices at once; use st.selectbox when the list is long or comes from data; use st.multiselect when 'none of these' is a legitimate answer; and use st.checkbox only for genuine booleans, never as a disguised two-option radio. Matching the widget to the shape of the decision keeps both the UI and your validation code honest.

## 中文

Streamlit 裡每一個輸入元件，本質上都係一個承諾：承諾你嘅指令碼只會收到某啲值。而選擇類元件——st.radio、st.selectbox、st.multiselect、st.checkbox——就係把呢個承諾收得最緊嘅一批。st.radio 會把每個選項顯示成一行，回傳且只回傳其中一個；st.selectbox 把選項收埋喺下拉選單後面，同樣只回傳一個；st.multiselect 回傳一個 list（可能係空嘅）；st.checkbox 就回傳一個純 bool。因為瀏覽器根本無辦法傳返一個唔喺你提供嘅選項清單入面嘅值，所以你下游嘅程式碼唔需要再驗證使用者有冇打錯字或者打咗啲奇怪嘢——驗證工作喺 UI 層已經由元件幫你做咗。呢個係一個好靜、但好真實嘅優勢：st.text_input 會交一個任意字串俾你，之後每一個分支都要防守空字串、錯別字、甚至注入式嘅驚喜。

微妙嘅地方係：當選項清單喺兩次 rerun 之間改變咗會點？假設一個 selectbox 由資料庫查詢填充，而今次查詢返嚟嘅行唔同咗。Streamlit 嘅元件身份系統會用 label 同其他引數做 key，所以如果之前揀嘅值已經唔喺新選項入面，個元件儲住嘅狀態就變咗無效，Streamlit 會退回預設值——除非你明示 index，否則通常就係 options[0]。一個用家揀咗「客戶 42」，然後重新整理咗個篩選，可能無聲無息咁變成睇緊「客戶 1」，完全冇錯誤提示。解決方法係自己計 index：喺新清單入面搵返之前揀嘅值喺邊，然後當 index= 傳入去；或者把選擇存喺 st.session_state，喺渲染之前先對帳。

另一個相關陷阱：st.radio 同 st.selectbox 回傳嘅係真正嘅選項物件，唔係佢嘅字串表示。如果你傳一個 dict 或者 dataclass 例項嘅 list，你會攞返個物件本身；而兩個印出嚟一模一樣、但其實係唔同物件嘅選項，會搞亂元件嘅身份比對。安全做法係：options 只傳簡單嘅不可變值（字串、整數、tuple），把豐富嘅物件放喺一個以呢啲值做 key 嘅並行 dict 度。咁樣元件嘅相等性檢查又便宜又穩定，你亦永遠唔會疑惑點解個 radio button「唔記得」咗選擇。

最後，要考慮選擇類元件同 form 嘅互動。喺 st.form 入面，radio button 唔會每撳一下就觸發 rerun；個值要等到 form 嘅提交按鈕被撳，先會傳去 Python。即係話用家可以撳勻五個選項、改變主意，最後只有最終狀態會到達 Python。喺 form 外面，每撳一下都係一次 rerun——如果邏輯便宜就無所謂，但如果個元件坐喺一個昂貴查詢上面，就好痛。所以「揀邊個元件」同「放喺邊個容器」係兩個連動嘅決定，唔係獨立嘅。

實用原則：選項數目細（大約八個以下）、而且用家想一次過睇曬所有選擇，就用 st.radio；清單長或者來自資料，就用 st.selectbox；「全部都唔要」係一個合理答案，就用 st.multiselect；而 st.checkbox 只留俾真正嘅布林值，唔好當佢係偽裝成兩個選項嘅 radio。把元件配合決策嘅形狀，UI 同你嘅驗證程式碼都會老實啲。

## Key Takeaway

Choice widgets validate at the UI layer by construction, but their stored selection silently resets when the options list changes, so reconcile the index yourself.

## Related Concepts
- Widget identity and keying
- Forms and batched reruns

## Diagram
```mermaid
flowchart TD
    A[Options list built] --> B[Widget rendered]
    B --> C[User picks option]
    C --> D[Browser returns one option]
    D --> E{Options changed on rerun}
    E -->|no| F[Selection kept]
    E -->|yes| G[Stored state invalid]
    G --> H[Fallback to default index]
    F --> I[Downstream code safe]
    H --> I
```
