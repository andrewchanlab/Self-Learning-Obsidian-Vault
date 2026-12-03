---
title: "2026-12-03 - StreamLit - Learning Point 111"
tags:
  - learning
  - streamlit
created: 2026-12-03
---

# Streamlit's Number Formatting and Display Coercion: What the Browser Shows Versus What Python Holds

## English

When you pass a Python object to a Streamlit display function, the framework does not simply ship your object to the browser. It serialises it into an intermediate representation, and in that translation a surprising amount of formatting happens. A pandas DataFrame with a float column containing 0.1 + 0.2 will render as 0.30000000000000004 or as 0.3 depending on the column type and on the display configuration, because Streamlit applies its own formatting rules on top of whatever the DataFrame already stores. The Python value never changed; only the rendered text did. This matters enormously when your app is used to make decisions: a user reading a table of prices may see rounded currency while the underlying floats carry more precision, and a subsequent download of the same data will reveal the difference.

The clearest way to think about this is to separate three layers. The first layer is the Python object — a list, a dict, a NumPy array, a pandas DataFrame. The second is the serialisation layer, where Streamlit converts that object into a JSON-compatible payload that can travel over the WebSocket to the browser. The third is the rendering layer in the browser, where the frontend JavaScript decides how to present the numbers, including locale conventions, decimal places, and thousands separators. Bugs in a Streamlit app often live at the boundary between these layers, not inside any single one.

For DataFrames specifically, Streamlit's column configuration system lets you control the display without touching the data. You can specify a number format string, a minimum and maximum, a step size for editable columns, and a display type such as progress or link. The key insight is that column configuration is presentation-only: it changes what the user sees and how the editable widget behaves, but the DataFrame you receive back from st.data_editor still contains the underlying values. If you set a format of "%.2f" on a price column, the user sees two decimal places, but the float in your DataFrame may still have fifteen.

A useful habit is to be explicit about rounding at the data layer rather than relying on display formatting. If your business logic cares about two decimal places, round the DataFrame before it reaches the display function, so that what the user sees and what your code computes are the same number. Conversely, if you need high precision internally but a clean display externally, do the rounding only in a copy destined for display and keep the original for computation. This mirrors the classic separation of concerns in any UI: the model holds truth, the view holds presentation, and the two should meet only at a well-defined boundary.

Finally, be aware that numbers are not the only thing subject to this coercion. Dates, timestamps, timezone information, and categorical values all pass through similar transformations. A pandas Timestamp with a timezone will often render in the browser's local timezone unless you are careful, which can make a log viewer show times that do not match your server. When in doubt, format the value yourself into a string before display, or set the column configuration explicitly, and treat everything else as a best-effort rendering.

## 中文

當你將一個 Python 物件傳畀 Streamlit 嘅顯示函數，框架唔會單純將你嘅物件送去瀏覽器。佢會先將物件序列化成一個中間表示，而喺呢個轉換過程入面，會發生好多令人意外嘅格式化。一個 pandas DataFrame 如果有個 float 欄位存住 0.1 + 0.2，出嚟嘅結果可能係 0.30000000000000004，又可能係 0.3，視乎欄位類型同顯示設定而定，因為 Streamlit 會喺 DataFrame 本身嘅值之上再加自己嘅格式化規則。Python 嘅值從來冇變過，變嘅只係渲染出嚟嘅文字。呢點喺你嘅應用用嚟做決策嗰陣非常重要：用戶睇住一個價格表，可能見到四捨五入咗嘅貨幣值，但底層 float 其實帶住更多精度，而之後下載同一份數據就會見到差異。

最清楚嘅理解方法，係將呢件事分成三層。第一層係 Python 物件——list、dict、NumPy array、pandas DataFrame。第二層係序列化層，Streamlit 將物件轉成可以經 WebSocket 送去瀏覽器嘅 JSON 兼容 payload。第三層係瀏覽器嘅渲染層，前端 JavaScript 決定點樣呈現數字，包括地區慣例、小數位、千位分隔符。Streamlit 應用嘅 bug 好多時就住喺呢三層之間嘅邊界，而唔係喺任何一層入面。

針對 DataFrame，Streamlit 嘅欄位設定系統讓你控制顯示而唔使改動數據。你可以指定數字格式字串、最小值同最大值、可編輯欄位嘅步長，以及進度條或者連結呢類顯示類型。關鍵洞察係：欄位設定純粹係呈現層嘅事——佢改變用戶見到乜同埋可編輯組件點樣運作，但係你從 st.data_editor 收返嚟嘅 DataFrame 仍然包含底層值。如果你喺價格欄位設定格式為「%.2f」，用戶見到兩個小數位，但 DataFrame 入面嘅 float 可能仍然有十五個。

一個好習慣係喺數據層明確做四捨五入，而唔係依賴顯示格式化。如果你嘅業務邏輯關心兩個小數位，就喺 DataFrame 送到顯示函數之前就 round 好，令用戶見到嘅同你程式計算嘅係同一個數。反過來講，如果你內部需要高精度但對外要乾淨顯示，就只喺一份用嚟顯示嘅副本度做四捨五入，保留原本嘅做計算。呢個正正呼應任何 UI 嘅經典關注點分離：model 持有真相，view 持有呈現，兩者應該只喺一個定義清晰嘅邊界相遇。

最後要留意，數字唔係唯一受呢種強制轉換影響嘅嘢。日期、時間戳、時區資訊、分類值都會經過類似嘅轉換。一個帶時區嘅 pandas Timestamp，好多時會用瀏覽器本地時區渲染，除非你特別小心，咁樣會令一個 log 檢視器顯示嘅時間同你伺服器唔一致。有懷疑嗰陣，自己將值格式化成字串先至顯示，或者明確設定欄位配置，其餘嘅就當係盡力而為嘅渲染。

## Key Takeaway

Streamlit formats numbers and dates at the rendering layer, so what the user sees is not necessarily what your Python object holds — round explicitly at the data layer when it matters.

## Related Concepts
- The st.dataframe Contract: Column Config, Selection, and What Comes Back
- Number Inputs, Sliders, and the Value Coercion You Did Not Ask For

## Diagram
```mermaid
flowchart TD
    A[Python Object] --> B[Serialisation Layer]
    B --> C[JSON Payload]
    C --> D[WebSocket Transport]
    D --> E[Browser Render Layer]
    E --> F[Formatted Display Text]
    A --> G[Column Configuration]
    G --> E
    F --> H[User Decision]
```
