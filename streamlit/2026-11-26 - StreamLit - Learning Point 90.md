---
title: "2026-11-26 - StreamLit - Learning Point 90"
tags:
  - learning
  - streamlit
created: 2026-11-26
---

# The st.empty Placeholder as a Mutable Slot in the Element Tree

## English

Most Streamlit elements are write-once per run: you call st.text('hello') and that text exists until the next rerun rebuilds the page. st.empty() breaks that pattern by returning a container object whose contents you can replace or clear at any point later in the same script run. Think of it as reserving a named seat in the layout before you know who sits there. On the first call, Streamlit allocates a slot in the element tree — the server-side structure describing what the browser should show — and hands you back a DeltaGenerator bound to that slot. Every subsequent method call on that object (container.text(...), container.dataframe(...), container.progress(...)) sends a new delta that replaces the previous content of the same slot rather than appending to it.

The canonical use is a progress bar driven by a loop. You write placeholder = st.empty() once, then inside a for loop call placeholder.progress(i / total) or placeholder.text(f'Step {i}'). Because each call targets the same slot, the browser updates one element in place instead of stacking a hundred progress bars down the page. Without st.empty, a loop that calls st.progress directly would emit a new element every iteration, and since the script only reruns at the end, you would see the whole pile of them at once. The placeholder is what gives you in-run mutation.

A second common pattern is swapping a status message for a final result. Show placeholder.info('Loading…'), do the slow work, then call placeholder.success('Done') or placeholder.empty() to remove it. This is cheaper and simpler than juggling session_state flags, because the placeholder lives only for the duration of the run — you are not persisting anything, just overwriting a slot. The flip side: after the script finishes and the user clicks a widget, a rerun starts from scratch, the placeholder object is gone, and the slot is re-created empty. Anything you wrote into it is not remembered unless you also stored it in session_state.

One subtlety worth internalising: st.empty() is not 'nothing yet, then something'. It is a real element in the tree from the moment you call it, just with no visible content. If you place it inside a column or a container, that layout reservation counts. Also, calling methods on the placeholder from a callback (a function that runs before the script body on the next rerun) is legal but confusing, because the placeholder object from the previous run may no longer be the one on screen. Keep placeholder mutation inside the linear flow of the script.

Finally, st.empty is the workhorse behind the 'wizard without session state' trick: you can render step one, read a button, and if the button was pressed, clear the placeholder and draw step two into it — all within one run. This is not always the right pattern (the user's browser back button will not undo it, and a rerun resets you to step one), but it is a powerful way to express transient UI without polluting your session state with a 'current_step' variable. Use it when the state is genuinely ephemeral; reach for session_state when it must survive a click.

## 中文

大部分 Streamlit 元素在每次執行中都是「寫一次」的：你呼叫 st.text('hello')，那段文字就一直存在，直到下一次 rerun 重建整個頁面為止。st.empty() 打破了呢個模式，佢會回傳一個容器物件，你可以在同一次腳本執行的較後位置，隨時替換或清空佢嘅內容。可以想像成：喺未知道邊個坐之前，先喺佈局入面預留一個有名字嘅座位。第一次呼叫時，Streamlit 會喺 element tree（元素樹——伺服器端描述瀏覽器應該顯示咩嘅結構）入面分配一個 slot，然後回傳一個綁定咗嗰個 slot 嘅 DeltaGenerator。之後喺嗰個物件上面呼叫任何方法（container.text(...)、container.dataframe(...)、container.progress(...)），都會送出一個新 delta，取代同一個 slot 之前嘅內容，而唔係喺後面追加。

最經典嘅用法係用迴圈驅動進度條。你寫一次 placeholder = st.empty()，然後喺 for 迴圈入面呼叫 placeholder.progress(i / total) 或者 placeholder.text(f'Step {i}')。因為每次呼叫都指向同一個 slot，瀏覽器只會就地更新一個元素，而唔會喺頁面下面疊出成百個進度條。如果冇 st.empty，喺迴圈入面直接呼叫 st.progress，每次迭代都會產生一個新元素，而由於腳本要等到最後才 rerun，你一次過會見到成座山咁多個進度條。Placeholder 就係俾你喺同一次執行入面做突變嘅工具。

第二個常見模式係用嚟將狀態訊息換成最終結果。先顯示 placeholder.info('Loading…')，做漫長嘅工作，然後呼叫 placeholder.success('Done') 或者 placeholder.empty() 清除佢。呢個做法比用 session_state 標記旗幟更便宜、更簡單，因為 placeholder 只喺呢次執行期間存在——你冇持久化任何嘢，只係覆寫一個 slot。反過來講：腳本執行完、使用者撳咗個 widget 之後，rerun 會由頭開始，placeholder 物件已經消失，slot 會重新以空白狀態建立。你寫入去嘅嘢唔會被記住，除非你同時存咗入 session_state。

有一個微妙位值得記住：st.empty() 唔係「而家咩都冇，陣間先有嘢」。由你呼叫佢嗰一刻起，佢就係 element tree 入面一個真實元素，只係冇可見內容。如果你將佢放喺 column 或者 container 入面，嗰個佈局預留係計數嘅。另外，喺 callback（下一次 rerun 之前、喺腳本主體之前執行嘅函數）入面呼叫 placeholder 嘅方法雖然合法，但好易混淆，因為上一次執行嘅 placeholder 物件可能已經唔係螢幕上嗰個。將 placeholder 嘅突變保持喺腳本嘅線性流程入面。

最後，st.empty 係「唔用 session_state 都可以做 wizard」嘅幕後功臣：你可以渲染第一步、讀取按鈕，如果撳咗就清空 placeholder 再畫第二步入去——全部喺同一次執行入面完成。呢個唔一定係最好嘅模式（使用者嘅瀏覽器上一頁唔會撤銷佢，而且 rerun 會將你重置返第一步），但係佢係一個強大嘅方法，可以表達短暫 UI，而唔使喺 session state 入面塞一個 current_step 變數。當狀態真係短暫嘅時候就用佢；當狀態必須喺點擊之後仍然存在，就改用 session_state。

## Key Takeaway

st.empty() reserves a mutable slot in the element tree so you can overwrite the same spot many times within one script run, instead of stacking new elements.

## Related Concepts
- The Element Tree: How Streamlit Decides What to Draw, Move, and Erase
- Progressive Disclosure with st.empty and st.container: Building a Wizard Without Session State

## Diagram
```mermaid
flowchart TD
    A[Script run starts] --> B[Call st.empty]
    B --> C[Slot allocated in element tree]
    C --> D[Placeholder object returned]
    D --> E[Loop calls progress or text]
    E --> F[New delta replaces same slot]
    F --> G[Browser updates one element in place]
    G --> H[Script finishes or rerun clears slot]
```
