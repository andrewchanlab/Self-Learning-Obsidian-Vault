---
title: "2026-12-05 - StreamLit - Learning Point 117"
tags:
  - learning
  - streamlit
created: 2026-12-05
---

# The st.empty Mutable Slot vs Rebuilding the Page: A Practical Guide

## English

Most Streamlit tutorials tell you that every interaction reruns the whole script, and that is true — but it is only half the story. Streamlit's element tree is not thrown away and rebuilt from scratch on every rerun. Instead, the framework keeps a record of where each element sits in the layout, and on each rerun it walks the new script output side by side with the old tree, matching elements by position and identity. Elements that still exist get updated in place; elements that disappeared get removed; new ones get inserted. This is why a chart that is expensive to render does not visibly flicker when an unrelated widget changes: the browser is told 'update this element', not 'clear the page and start over'. The practical consequence is that st.empty() is not just a cosmetic placeholder — it is a mutable handle into a specific slot in that tree. Whatever you put inside it can be replaced later in the same run, or on a later run, without disturbing anything else on the page. A common pattern is `placeholder = st.empty()` near the top of the script, followed much later by `placeholder.info('loading...')` and then `placeholder.dataframe(df)`. The same slot is overwritten in place. This lets you build progress indicators, wizards, and status lines without session state, because the slot itself carries the memory. The catch is that st.empty() holds one element at a time. If you write a container into it and then write a dataframe into it, the container is gone. If you need to accumulate several elements in one region, use st.container() instead, which is a growing region rather than a single slot. Understanding the distinction between a mutable slot (st.empty), a growing region (st.container), and an ordinary element (everything else) is what separates a Streamlit app that feels janky from one that feels smooth.

## 中文

大部分 Streamlit 教學都會話你知：每次互動都會重跑成個 script，呢點係真嘅——但只係講咗一半。Streamlit 嘅 element tree 並唔係每次重跑都剷清光再重建。實際上，框架會記住每個 element 喺 layout 入面嘅位置，每次重跑就將新嘅 script 輸出同舊 tree 並排行一次，按位置同身份去配對 element。仍然存在嘅 element 會原地更新；消失咗嘅會被移除；新出現嘅會被插入。呢個就係點解一張 render 好貴嘅圖表，喺無關嘅 widget 改動時唔會明顯閃一閃：瀏覽器收到嘅指令係「更新呢個 element」，而唔係「清空成頁再嚟過」。實際後果係：st.empty() 唔止係裝飾性嘅佔位符——佢係一個指向 tree 入面某個特定格位嘅可變手柄。你放咗入去嘅嘢，可以喺同一次 run 稍後替換，或者喺之後嘅 run 替換，而唔會騷擾頁面上其他任何嘢。一個常見做法係喺 script 頂部寫 `placeholder = st.empty()`，好後先至 `placeholder.info('loading...')`，再 `placeholder.dataframe(df)`。同一個格位被原地覆寫。咁你就可以唔靠 session state 都砌到進度指示、嚮導、狀態列，因為個格位本身就帶住記憶。陷阱係 st.empty() 一次只裝一個 element。如果你將一個 container 寫入去，然後再寫一個 dataframe 入去，個 container 就冇咗。如果你想喺同一個區域累積幾個 element，就要用 st.container()，佢係一個會長大嘅區域，而唔係單一格位。搞清楚可變格位（st.empty）、會長大嘅區域（st.container）同普通 element（其他所有嘢）之間嘅分別，就係一個 Streamlit app 睇落窒唔窒嘅分水嶺。

## Key Takeaway

Streamlit diffs the element tree rather than rebuilding it, so st.empty() is a mutable slot you can overwrite in place — use it for progress and wizards, and st.container() when you need to accumulate.

## Related Concepts
- The Element Tree: How Streamlit Decides What to Draw, Move, and Erase
- Progressive Disclosure with st.empty and st.container: Building a Wizard Without Session State

## Diagram
```mermaid
flowchart TD
    A[Script Rerun] --> B[Walk New Output]
    B --> C[Match By Position]
    C --> D[Element Still Exists]
    C --> E[Element Removed]
    C --> F[New Element]
    D --> G[Update In Place]
    E --> H[Remove From Tree]
    F --> I[Insert Into Tree]
    G --> J[st.empty Slot Overwritten]
```
