---
title: "2026-12-15 - StreamLit - Learning Point 148"
tags:
  - learning
  - streamlit
created: 2026-12-15
---

# Fragments, Containers, and Element Identity: Why Your Widget Inside a Loop Keeps Losing Its Value

## English

Streamlit identifies every element not by the Python variable that holds it, but by an identity derived from the widget's arguments — its type, label and key. A `key` is the primary determinant when you supply one; without it, the other arguments (label, min, max, default, placeholder, help) decide. That is why two identical widgets in a loop with no keys collide, and why a widget's value survives when unrelated elements are added above it. Understanding this identity scheme is the difference between a widget that behaves and one that randomly forgets.

Concrete case: you write `for row in rows: st.slider("Threshold", 0, 100)`. All three sliders have identical arguments, so Streamlit cannot tell them apart — and rather than silently rendering the extra ones at their defaults, it raises a `DuplicateWidgetID` error. The fix is to derive a key from the data itself, for example `key=f"threshold_{row['id']}"`, so identity follows the row rather than the argument list. Keys are not cosmetic; they are the address of the widget's stored value, and they are what lets a value stay attached to a row when your data source reorders.

Containers do not change the identity rules. A widget inside `st.container()` still derives its identity from its own arguments, and the same holds for `st.tabs` and `st.expander`: their content is still built eagerly during the run. What changes when you restructure is which widgets exist at all — if an `if` branch stops rendering a widget, that widget's state disappears with it, and if a container is created in one branch but not another, the widgets inside it come and go with the branch rather than being remapped onto a new position.

`st.empty()` is the sharpest example of the trade-off. It is a mutable slot that you can overwrite with different content in the same run, which is how progress displays and wizard-style flows work without session state. But the slot's identity still depends on the arguments you call it with, and if you call `st.empty()` with the same arguments in a loop, each iteration is the same slot rather than a new one — so the fix for "my progress bar keeps creating new bars instead of updating" is to keep the call identical and overwrite its contents, rather than to assume position alone distinguishes the calls.

Fragments narrow the blast radius rather than changing the identity rules. A `@st.fragment` function reruns independently, so widgets inside it keep their identities across unrelated reruns of the outer script. That is why a fragment is the right home for a filter panel or a live chart: the outer script can rerun for unrelated reasons without disturbing the fragment's widget state. But the fragment boundary is not a sandbox for identity — element IDs already include the fragment scope, so two structurally identical fragments do not collide — and a fragment that conditionally renders different widgets will still see a widget's state appear and disappear as the structure changes.

The practical discipline: give every widget a key derived from stable data identity when it appears in a loop or a conditional, prefer explicit containers over implicit positional nesting, and when a value mysteriously resets, ask what changed in the element tree above it rather than blaming session state.

## 中文

Streamlit 唔係用持有元件嘅 Python 變數嚟辨識每個元素，而係用由組件引數推導出嚟嘅身分——類型、標籤同 key。有 key 就以 key 為主；冇 key 就由其餘引數（標籤、min、max、預設值、placeholder、help）決定。呢個就解釋咗：為咩迴圈內兩個一模一樣又無 key 嘅組件會撞埋一齊，以及為咩喺現有元素上面新增一個元素，唔會令某個 slider 睇落被重設。理解呢套身分機制，就係「組件乖乖聽話」同「組件無故失憶」之間嘅分界。

具體例子：你寫 `for row in rows: st.slider("Threshold", 0, 100)`。三個 slider 嘅引數完全一樣，Streamlit 分唔出邊個係邊個——而佢唔會靜靜咁用預設值渲染多出嗰幾個，而係直接拋出 `DuplicateWidgetID` 錯誤。解法係由資料本身推導 key，例如 `key=f"threshold_{row['id']}"`，令身分跟住行而唔係跟住引數清單。Key 唔係裝飾，佢係組件儲存值嘅地址，正因為咁，你嘅資料來源重新排序嗰陣，值先可以繼續黐住原本嗰一行。

容器唔會改變身分規則。`st.container()` 內嘅組件，一樣係由佢自己嘅引數推導身分；`st.tabs` 同 `st.expander` 都一樣：佢哋入面嘅內容喺執行期間仍然會被積極建立。重新編排版面真正改變嘅，係究竟邊啲組件存在——如果 `if` 嘅某個分支唔再渲染某個組件，嗰個組件嘅狀態就會跟住消失；而如果你喺一個分支建立容器、另一個分支唔建立，容器內嘅組件就係隨住分支出現同消失，而唔係被重新對應到一個新位置。

`st.empty()` 係呢個取捨最鮮明嘅例子。佢係一個可變插槽，你可以在同一次執行內用唔同內容覆寫佢，進度顯示同精靈式流程就係咁樣唔用 session state 都做到。但插槽嘅身分仍然取決於你呼叫佢時用嘅引數；如果你喺迴圈內用同一組引數呼叫 `st.empty()`，每次迭代其實係同一個插槽，而唔係一個新嘅。所以「我個進度條不斷建立新條而唔係更新」嘅正確解法，係保持呼叫不變、覆寫佢嘅內容，而唔係假設位置本身足以區分兩次呼叫。

Fragment 係縮小影響範圍，而唔係改變身分規則。`@st.fragment` 函數獨立 rerun，所以佢入面嘅組件喺外層腳本因無關原因 rerun 時仍然保持身分。呢個就係為咩 fragment 適合做篩選面板或者即時圖表：外層腳本可以因無關原因 rerun，而唔會打擾 fragment 嘅組件狀態。但 fragment 邊界唔係身分嘅沙盒——元素 ID 本身已經包含 fragment 範圍，所以兩個結構相同嘅 fragment 唔會撞；而一個條件性渲染唔同組件嘅 fragment，結構一變，組件嘅狀態仍然會隨住出現同消失。

實務紀律：當組件出現喺迴圈，就由穩定嘅資料身分推導 key，唔好撞 DuplicateWidgetID；至於條件分支，記住組件出現同消失會令佢哋嘅狀態跟住消失；當某個值無故消失，先問嗰個組件仲喺唔喺度被渲染，而唔係怪 session state。

## Key Takeaway

Widget identity is argument-derived, and key-derived when you supply a key, so anything rendered in a loop needs a data-derived key or you will hit a `DuplicateWidgetID` error.

## Related Concepts
- Element tree and delta rendering
- Widget key namespace

## Diagram
```mermaid
flowchart TD
    A[Widget Call] --> B[Identity Derived]
    B --> C[Type Label Key]
    B --> D[Tree Position]
    C --> E[Stored Value Address]
    D --> E
    E --> F[Loop Without Keys]
    F --> G[Identity Collision]
    G --> H[Value Lost or Migrates]
```
