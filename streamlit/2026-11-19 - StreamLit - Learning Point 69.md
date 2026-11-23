---
title: "2026-11-19 - StreamLit - Learning Point 69"
tags:
  - learning
  - streamlit
created: 2026-11-19
---

# Streamlit's Layout Math: How Widths, Ratios, and Containers Actually Resolve

## English

When you call st.columns([2, 1]), you are not setting pixel widths. You are handing Streamlit a list of relative weights, and the frontend divides the available horizontal space proportionally. So [2, 1] and [4, 2] and [200, 100] all produce the same visual result: a two-thirds/one-third split. The numbers are ratios, not measurements. This matters because newcomers often write st.columns([300, 200]) expecting a 300-pixel column and are surprised when the layout looks identical to [3, 2]. Internally, Streamlit converts the list into fractional flex-basis values and lets the browser's flexbox engine do the arithmetic, which is why columns collapse gracefully on narrow screens instead of overflowing.

Containers compose recursively, and this is where layout gets genuinely interesting. A column can itself contain st.columns, st.tabs, st.expander, or st.container. Each nested call allocates a share of its parent's width, not the page's width. If you nest a two-column split inside the right-hand column of a [3, 1] split, the inner columns each get half of that quarter, so roughly one-eighth of the page. There is no global grid, no fixed twelve-column system like Bootstrap. The layout is a tree of flex containers, and every width is relative to its immediate parent.

The vertical axis behaves differently. Streamlit does not have a row/column grid; it has a linear document flow with horizontal splits layered in. Elements stack top to bottom in the order you call them, and st.container() with a height argument gives you a scrollable box. This is why you cannot easily place two widgets side by side vertically aligned to a third element below them without nesting. The mental model is closer to a word processor document with occasional side-by-side blocks than to a CSS Grid layout.

One practical consequence: layout calls return objects you must use immediately. `col1, col2 = st.columns(2)` gives you two container handles, and `col1.write(...)` places content inside the first. If you write `st.columns(2)` without capturing the return value, the columns exist but you have no reference to put anything in them, so they render empty. The handles are positional, not named, which is why reordering your code reorders your layout. There is no way to say 'put this in column 2' from a distance; you must be holding the handle at the moment you emit the element.

Finally, understand that layout containers are not stateful in any meaningful sense. They do not remember what was inside them between reruns. Each script run rebuilds the entire tree from scratch, and the frontend reconciles the new tree against the old one by position and element identity. If you conditionally create a column on one run and skip it on the next, the elements that were inside it shift position, and Streamlit may treat them as new elements rather than updates. Stable layout structure across runs is what makes the diffing cheap; unstable structure is what makes your app flicker.

## 中文

當你呼叫 st.columns([2, 1]) 嘅時候，你並唔係設定像素寬度。你係交一串相對權重俾 Streamlit，然後前端會按比例瓜分可用嘅橫向空間。所以 [2, 1]、[4, 2]、[200, 100] 出嚟嘅視覺效果完全一樣：都係三分二對三分一。啲數字係比例，唔係量度單位。呢點好重要，因為新手成日寫 st.columns([300, 200]) 以為第一欄會係 300 像素，點知出嚟同 [3, 2] 一模一樣。內部運作上，Streamlit 會將個 list 轉做分數形式嘅 flex-basis 值，再交俾瀏覽器嘅 flexbox 引擎做算術，所以喺窄螢幕上面啲欄會自然收縮，而唔會爆出嚟。

容器係可以遞歸組合嘅，而呢度先係佈局真正有趣嘅地方。一條欄入面可以再有 st.columns、st.tabs、st.expander 或者 st.container。每次嵌套呼叫都係瓜分父容器嘅闊度，而唔係成頁嘅闊度。如果你喺一個 [3, 1] 分割嘅右邊欄入面再開一個兩欄分割，咁內層每欄就各自攞到嗰四分一嘅一半，即係大約成頁嘅八分一。呢度冇全局網格，冇 Bootstrap 嗰種固定十二欄系統。個佈局係一棵 flex 容器樹，每個闊度都係相對於佢直屬嘅父層。

垂直方向嘅行為就唔同。Streamlit 冇 row/column 網格；佢係一個線性文件流，再加埋橫向分割疊上去。元素會按你呼叫嘅次序由上而下堆疊，而 st.container() 加個高度參數就會俾你一個可滾動嘅盒。呢個就係點解你唔容易將兩個組件並排，同時又要同下面第三個元素垂直對齊，除非你嵌套。個心智模型與其話係 CSS Grid，不如話係一個文字處理器文件，偶爾有啲並排區塊。

一個實際後果：佈局呼叫會回傳物件，你必須即刻用佢。`col1, col2 = st.columns(2)` 會俾你兩個容器 handle，然後 `col1.write(...)` 就將內容放喺第一欄。如果你寫 `st.columns(2)` 但唔捕捉回傳值，啲欄係存在嘅，但你冇 reference 去放入任何嘢，所以佢哋會空白渲染。啲 handle 係按位置嘅，唔係按名字嘅，所以改動程式碼次序就會改動佈局次序。你冇辦法喺遠處話「將呢樣嘢放入第二欄」；你喺發出元素嗰一刻必須手持嗰個 handle。

最後，要明白佈局容器喺有意義嘅層面上並唔係有狀態嘅。佢哋唔會記住兩次重跑之間入面裝過啲乜。每次腳本運行都會由零重建成棵樹，而前端就會按位置同元素身份將新樹同舊樹做對帳。如果你喺某次運行有條件咁建立一條欄，下次就跳過，咁原本喺入面嘅元素就會移位，Streamlit 可能會當佢哋係新元素而唔係更新。跨運行穩定嘅佈局結構，就係令 diff 便宜嘅原因；唔穩定嘅結構，就係令你個 app 閃爍嘅原因。

## Key Takeaway

Streamlit layout is a tree of relative flex ratios, not a pixel grid, so every width is a share of its immediate parent and stable structure keeps the diff cheap.

## Related Concepts
- CSS flexbox
- Element tree reconciliation

## Diagram
```mermaid
flowchart TD
    A[st.columns with weights 2 and 1] --> B[Frontend reads list as relative ratios]
    B --> C[Convert weights to fractional flex basis]
    C --> D[Browser flexbox divides available width]
    D --> E[Two thirds and one third split]
    E --> F[Nested columns allocate share of parent width]
    F --> G[Inner split gets half of quarter of page]
    G --> H[Tree of flex containers not global grid]
```
