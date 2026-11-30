---
title: "2026-12-01 - StreamLit - Learning Point 93"
tags:
  - learning
  - streamlit
created: 2026-12-01
---

# The st.column_config System: Constraining User Input at the Table Layer

## English

When you pass a DataFrame to st.data_editor, Streamlit does not just draw a grid of cells. It builds a column schema from the dtypes it sees, then lets you override that schema through the column_config parameter. Each entry in column_config is keyed by column name and describes the type of editor the browser should render: NumberColumn, TextColumn, SelectboxColumn, CheckboxColumn, DateColumn, TimeColumn, ListColumn, LinkColumn, ImageColumn, ProgressColumn, and so on. This is not cosmetic. A TextColumn with a max_chars setting physically prevents the browser from submitting longer strings, and a NumberColumn with min_value and max_value clamps what comes back to Python. The schema is enforced twice: once in the frontend so the user gets immediate feedback, and once on the server side when the edited data is reconciled with the original frame.

The most important consequence is that data_editor is a typed channel, not a free-form text box. If you leave a column as the default inferred type, Streamlit guesses from the pandas dtype. An object column full of strings becomes a text editor; an int64 column becomes a number editor. That guess is usually right, but it silently fails when your data is messy — a column of IDs stored as strings will let the user type 'abc', and you will only find out when your downstream code crashes. Explicit column_config is how you turn a guess into a contract. The same applies to SelectboxColumn, where you supply the allowed options and Streamlit renders a dropdown per cell, which is the closest thing the framework offers to a foreign-key picker.

There is a subtler point about how edits flow back. st.data_editor returns a new DataFrame that reflects the current state of the grid, not a diff. If the user edits one cell, the returned frame contains every row, with that cell changed. Your job is to detect what changed — typically by comparing against the original frame with a row index or a stable key column — and then act on the delta. If you naively write the whole returned frame back to your database on every rerun, you will rewrite rows nobody touched. Many teams add a 'dirty' boolean column managed by the app itself, or compute a hash per row, to keep the write path honest.

The column_config layer also controls display-only columns. You can mark a column as disabled so it appears greyed out but still visible, which is how you show a computed or primary-key column alongside editable ones. You can attach help text that appears as a tooltip, set a number format string (so 1234567 renders as 1,234,567), and give the column a human-readable label that differs from the underlying DataFrame name. All of this lives in Python, in the same call, which is the Streamlit philosophy in miniature: presentation and validation are declared together, and the browser is told what to do rather than asked.

Finally, remember that column_config only applies to st.dataframe and st.data_editor. Static st.table ignores it entirely, and st.write(df) falls back to a plain rendering. If you find yourself fighting the defaults — a datetime column showing as raw microseconds, a boolean rendering as True/False when you wanted a checkbox — the fix is almost always to add an explicit column_config entry rather than to pre-format the DataFrame in pandas. Pre-formatting destroys the type information the editor needs to give you back a usable value.

## 中文

當你將一個 DataFrame 傳入 st.data_editor，Streamlit 唔止係畫一個格仔表咁簡單。佢會根據見到嘅 dtype 建立一個欄位結構（column schema），然後讓你透過 column_config 引數覆寫呢個結構。column_config 裡面每一項都以欄名為 key，描述瀏覽器應該渲染邊種編輯器：NumberColumn、TextColumn、SelectboxColumn、CheckboxColumn、DateColumn、TimeColumn、ListColumn、LinkColumn、ImageColumn、ProgressColumn 等等。呢個唔係裝飾咁簡單。一個設定咗 max_chars 嘅 TextColumn 會喺瀏覽器層面實際阻止提交更長嘅字串；一個有 min_value 同 max_value 嘅 NumberColumn 會夾實傳返 Python 嘅數值。呢個結構會被執行兩次：一次喺前端，令使用者即刻收到回饋；一次喺伺服器端，當編輯後嘅資料同原始 frame 對帳嗰陣。

最重要嘅後果係：data_editor 係一條有型別嘅通道，唔係自由填寫嘅文字框。如果你唔理某欄，留返預設推斷型別，Streamlit 就會由 pandas dtype 去估。一個塞滿字串嘅 object 欄會變成文字編輯器；一個 int64 欄會變成數字編輯器。呢個推斷通常啱，但當你嘅資料汙糟嘅時候，佢會靜靜雞出錯——一欄用字串儲存嘅 ID 會任由使用者打 'abc'，你要等到下游程式爆咗先知。明確寫 column_config 就係將「估」變成「合約」。同樣道理適用於 SelectboxColumn：你提供允許嘅選項，Streamlit 就喺每格渲染一個下拉選單，呢個係框架最接近外來鍵選擇器嘅嘢。

仲有一點更微妙，係關於編輯點樣流返嚟。st.data_editor 回傳嘅係一個反映格仔當前狀態嘅新 DataFrame，唔係一個 diff。如果使用者改咗一格，回傳嘅 frame 會包含所有行，只係嗰格改咗。你嘅工作係偵測邊度變咗——通常靠同原始 frame 比較，用行索引或者穩定嘅 key 欄——然後只對差異採取行動。如果你天真地喺每次 rerun 都將成個回傳 frame 寫返落資料庫，你就會重寫啲根本冇人掂過嘅行。好多團隊會加一個由應用自己管理嘅『汙糟』布林欄，或者計每行嘅 hash，令寫入路徑保持誠實。

column_config 層亦控制純顯示欄。你可以將某欄標記為 disabled，令佢灰咗但仍然見到，呢個就係點樣喺可編輯欄旁邊顯示計算欄或者主鍵欄。你可以加 help 文字，喺 tooltip 度彈出；可以設定數字格式字串（令 1234567 顯示成 1,234,567）；可以俾欄一個同 DataFrame 原名唔同嘅人類可讀標籤。所有呢啲都喺 Python 度、喺同一個呼叫入面，正正係 Streamlit 哲學嘅縮影：呈現同驗證一齊宣告，瀏覽器係被「告知」要做咩，而唔係被「問」。

最後要記住，column_config 只適用於 st.dataframe 同 st.data_editor。靜態嘅 st.table 完全忽略佢，而 st.write(df) 會退回普通渲染。如果你發現自己同預設值搏鬥——datetime 欄顯示成原始微秒、布林值顯示 True/False 但你想要 checkbox——解決方法幾乎永遠係加一個明確嘅 column_config 專案，而唔係喺 pandas 度預先格式化個 DataFrame。預先格式化會摧毀編輯器需要嘅型別資訊，令佢冇辦法俾返一個可用嘅值你。

## Key Takeaway

column_config turns st.data_editor from a guessed grid into a typed contract, so validation lives in Python and the browser enforces it before data ever reaches your code.

## Related Concepts
- st.data_editor
- pandas dtype inference

## Diagram
```mermaid
flowchart TD
    A[DataFrame passed to st.data_editor] --> B[Infer dtype schema]
    B --> C[Apply column_config overrides]
    C --> D[Render typed editors in browser]
    D --> E[Frontend constrains user input]
    E --> F[Edited data sent to server]
    F --> G[Server reconciles with original frame]
    G --> H[Return new DataFrame]
```
