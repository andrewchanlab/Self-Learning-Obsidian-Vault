---
title: "2026-12-09 - StreamLit - Learning Point 129"
tags:
  - learning
  - streamlit
created: 2026-12-09
---

# The st.selectbox Family: Sorting, Formatting, and the Index You Get Back

## English

Every selection widget in Streamlit follows the same shape: you hand it a list of options, and it hands you back one of those options — not a label, not a row number, but the actual object you put in. `st.selectbox("Pick a city", ["Oslo", "Lima", "Kyoto"])` returns the string `"Oslo"`, not `0`. This matters because beginners often assume they will receive an index and write `cities[choice]`, which then fails or silently misbehaves. The return value is the element itself, which means you can pass a list of dictionaries, dataclass instances, or database row objects and get the whole object back. Streamlit uses a display function to render each option as text in the browser, but the identity of the object is preserved on the Python side.

A second subtlety is the `format_func` parameter. If your options are objects, you supply a callable that converts each object into a human-readable string for the dropdown. For example, `format_func=lambda row: f"{row.name} ({row.id})"` shows a friendly label while the underlying object stays intact. Without this, Streamlit will call `str()` on each item, which for a plain dataclass produces a verbose repr that looks ugly in a menu. The format function runs on the server for every option each time the widget is rendered, so keep it cheap — a heavy string operation on thousands of options will slow every rerun.

Ordering is another place people trip. `st.selectbox` renders options in the order you provide them. If you want alphabetical order, sort the list yourself before passing it in; the widget will not sort for you. Likewise `index` sets the default selection by position, so `index=0` selects the first option. If you compute the default from session state or a query parameter, remember that `index` must be a valid position — passing an out-of-range value raises an error rather than falling back gracefully. The safer pattern is to compute the list first, then find the position of the desired default with `.index()` on that list.

`st.multiselect` is the sibling that returns a list of selected objects instead of one. The same rules apply: you get back the objects, not indices, and `format_func` works identically. The default value is a list, and the returned list preserves the order of the options list, not the order in which the user clicked. That last point is easy to miss and can cause confusing behaviour if your downstream code depends on click order. If you genuinely need click order, sort or annotate the result yourself.

Finally, think about what the widget does on rerun. Each time the script runs, the widget re-reads its current value from the browser's stored state, so the value you receive is stable across reruns until the user changes it. But if you change the options list between reruns — say, filtering a list based on another widget — and the previously selected option is no longer present, Streamlit will reset to the default. That reset is a common source of "my selection keeps disappearing" bugs, and it usually traces back to an options list that is not stable across reruns.

## 中文

Streamlit 裡面所有選擇類元件都係同一個形狀：你俾佢一個選項清單，佢還返其中一個選項俾你——唔係標籤、唔係行號，而係你放進去嘅嗰個物件本身。`st.selectbox("揀個城市", ["Oslo", "Lima", "Kyoto"])` 會回傳字串 `"Oslo"`，而唔係 `0`。呢點好重要，因為新手好多時以為會收到一個索引，然後寫 `cities[choice]`，結果就會出錯或者靜靜地做錯事。回傳值就係元素本身，即係你可以傳一個字典清單、dataclass 例項、或者資料庫行物件，然後攞返成個物件。Streamlit 用一個顯示函式將每個選項喺瀏覽器度畫成文字，但物件嘅身份喺 Python 側係保留嘅。

第二個微妙位係 `format_func` 引數。如果你嘅選項係物件，你要俾一個 callable 將每個物件轉成人類可讀嘅字串俾下拉選單用。例如 `format_func=lambda row: f"{row.name} ({row.id})"` 會顯示友善嘅標籤，而底層物件保持完整。冇呢個嘅話，Streamlit 會對每個專案呼叫 `str()`，對於一個普通 dataclass 嚟講會產生一個好冗長嘅 repr，喺選單度睇落好醜。format 函式喺伺服器端每次渲染元件時都會對每個選項執行一次，所以要保持佢便宜——喺幾千個選項上面做重字串操作會拖慢每一次重跑。

排序係另一個容易踩嘅位。`st.selectbox` 會按照你提供嘅順序渲染選項。如果你想字母順序，自己喺傳入之前排好個 list；元件唔會幫你排。同樣 `index` 用位置嚟設定預設選擇，所以 `index=0` 會揀第一個選項。如果你由 session state 或者 query parameter 計出預設值，記住 `index` 必須係有效位置——傳一個超出範圍嘅值會拋錯，而唔會優雅地退回。比較安全嘅做法係先計好個 list，然後用 `.index()` 喺嗰個 list 上面搵出想要嘅預設值位置。

`st.multiselect` 係姊妹元件，回傳一個已選物件嘅 list 而唔係單一個。同樣規則適用：你攞返嘅係物件唔係索引，`format_func` 用法一樣。預設值係一個 list，而回傳嘅 list 保留嘅係選項清單嘅順序，唔係使用者點選嘅順序。呢點好易漏，如果你下游程式依賴點選順序就會出現令人困惑嘅行為。如果你真係需要點選順序，自己排序或者標註個結果。

最後，諗下元件喺重跑時做咩。每次指令碼執行，元件都會由瀏覽器儲存嘅狀態重新讀取當前值，所以除非使用者改變佢，你收到嘅值喺重跑之間係穩定嘅。但如果你喺重跑之間改變選項清單——例如根據另一個元件篩選一個 list——而之前選中嘅選項唔再存在，Streamlit 會重置返去預設值。呢個重置係「我嘅選擇不停消失」呢類 bug 嘅常見源頭，通常都係追溯返去一個喺重跑之間唔穩定嘅選項清單。

## Key Takeaway

Selection widgets return the objects you passed in, not indices, and they reset to the default whenever the options list changes across reruns.

## Related Concepts
- Widget return values and the default-value trap
- Number inputs, sliders, and the value coercion you did not ask for

## Diagram
```mermaid
flowchart TD
    A[You provide options list] --> B[Widget renders each option]
    B --> C[format_func converts to text]
    C --> D[User picks an option]
    D --> E[Streamlit returns the object]
    E --> F[Use object directly]
    A --> G[Sort list yourself]
    G --> B
    A --> H[index sets default]
    H --> B
```
