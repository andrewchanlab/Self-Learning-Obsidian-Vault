---
title: "2026-12-14 - StreamLit - Learning Point 145"
tags:
  - learning
  - streamlit
created: 2026-12-14
---

# The Widget Key Namespace: Collisions, Reuse, and the Error You Get for Free

## English

Streamlit identifies widgets by a hash of their type, label, and a few parameters, plus an optional explicit key. When two widgets in the same script run produce the same identity, Streamlit raises a DuplicateWidgetID error and refuses to render. This is not a bug — it is a deliberate guardrail, because the browser has no way to tell two identically-labelled sliders apart when it sends a value back. The identity is the address on the return envelope. Two widgets sharing an address means one of them will get the wrong value, so Streamlit fails loudly rather than silently corrupting your state.

The classic collision happens inside loops. If you write a for loop over categories and call st.slider('Threshold') inside, every iteration produces the same label and therefore the same identity. The fix is to include the loop variable in the label or key: st.slider(f'Threshold for {category}', key=f'thresh_{category}'). The key is invisible to the user but becomes part of the identity hash, so each widget gets its own address. This is why the key is often described as the widget's true name and the label as its display name — they play different roles.

Keys also carry a second job: they become the dictionary key in st.session_state. After st.text_input('Name', key='user_name') runs, st.session_state['user_name'] holds the current value, and you can read or even write it from elsewhere in the script. Writing to it before the widget is instantiated sets the initial value; writing to it after a keyed widget has been instantiated raises a StreamlitAPIException, because the widget is the source of truth for that key. This asymmetry trips people up constantly. The safe pattern is to set defaults early, before the widget call, and treat the widget as the source of truth thereafter.

A subtle hazard is key reuse across pages or fragments. If two different views both use key='filter', they share a session_state entry, which may be exactly what you want (a shared filter) or a nasty surprise (a filter that leaks between unrelated screens). Streamlit does not warn about this because the keys live in a flat namespace per session. Naming conventions like prefixing keys with the view name — 'sales_filter', 'users_filter' — make the sharing explicit and prevent accidental bleed.

Finally, keys interact with the widget lifecycle in ways that matter for cleanup. If a widget with a given key stops being rendered — say, because a branch of your script no longer executes — its session_state entry is cleaned up, because Streamlit removes the state of widgets that were not rendered. Passing persist_state="session" together with the key keeps the value in st.session_state across page navigations, detached from the widget's own lifecycle. This is sometimes useful (remembering a value across a toggle) and sometimes a leak (stale values resurfacing when the widget returns). The mental model is that keys are durable addresses in session state, and widgets are just the current occupants. Deleting the occupant does not demolish the building.

## 中文

Streamlit 用一個 hash 去辨認組件：hash 包含組件類型、標籤、幾個參數，加上可選嘅顯式 key。當同一次 script 運行入面有兩個組件產生同一個身份，Streamlit 會拋出 DuplicateWidgetID 錯誤並拒絕渲染。呢個唔係 bug，係刻意嘅護欄，因為瀏覽器送值返嚟嗰陣，根本冇辦法分辨兩個標籤一樣嘅 slider。身份就係回程信封上面嘅地址。兩個組件共用一個地址，即係其中一個會收到錯嘅值，所以 Streamlit 寧願大聲失敗，都唔會靜靜雞汙染你嘅狀態。

最經典嘅撞車發生喺迴圈入面。如果你寫個 for 迴圈行過一堆類別，喺入面呼叫 st.slider('Threshold')，每次迭代都產生同一個標籤，亦即同一個身份。解法係將迴圈變數放入標籤或者 key：st.slider(f'Threshold for {category}', key=f'thresh_{category}')。Key 對用戶隱形，但會成為身份 hash 嘅一部分，咁每個組件就有自己嘅地址。呢個就係點解 key 經常被形容為組件嘅真名，而標籤只係顯示名——兩者角色唔同。

Key 仲有第二份工：佢會成為 st.session_state 入面嘅字典 key。st.text_input('Name', key='user_name') 執行之後，st.session_state['user_name'] 就裝住當前值，你可以喺 script 其他地方讀取，甚至寫入。喺組件實例化之前寫入，會設定初始值；喺一個有 key 嘅組件實例化之後寫入，會拋出 StreamlitAPIException，因為嗰個 key 嘅真相來源就係組件本身。呢個不對稱性經常絆倒人。安全模式係喺組件呼叫之前設好預設值，之後就當組件係真相來源。

一個微妙嘅危險係跨頁面或者跨 fragment 重用 key。如果兩個唔同嘅畫面都用 key='filter'，佢哋會共用同一個 session_state 項目——可能正合你意（共享篩選器），亦可能係惡夢（篩選器喺唔相關嘅畫面之間滲漏）。Streamlit 唔會警告，因為 key 喺每個 session 入面係一個扁平命名空間。好似 'sales_filter'、'users_filter' 咁用畫面名做前綴嘅命名慣例，會令共享變得明確，防止意外滲透。

最後，key 同組件生命週期嘅互動對清理好重要。如果一個有 key 嘅組件唔再被渲染——例如 script 某條分支唔再執行——佢嘅 session_state 項目會被清理，因為 Streamlit 會移除未被渲染組件嘅狀態。若同時傳入 persist_state="session"，該值就可以喺頁面切換之間留喺 st.session_state，唔再跟組件嘅生命週期綁定。有時好用（喺開關之間記住值），有時係洩漏（組件返嚟嗰陣舊值浮面）。心智模型係：key 係 session state 入面嘅持久地址，組件只係當前住客。趕走住客唔會拆樓。

## Key Takeaway

Widget keys are durable addresses in session state, so collisions fail loudly and reuse leaks silently.

## Related Concepts
- DuplicateWidgetID
- st.session_state

## Diagram
```mermaid
flowchart TD
    A[Script runs widget call] --> B[Build identity hash]
    B --> C[Type label params plus key]
    C --> D{Duplicate identity}
    D -->|No| E[Widget renders and stores value]
    D -->|Yes| F[DuplicateWidgetID error raised]
    E --> G[Value bound to key in session state]
    G --> H[Key acts as widget true name]
```
