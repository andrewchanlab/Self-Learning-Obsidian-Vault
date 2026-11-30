---
title: "2026-11-25 - StreamLit - Learning Point 88"
tags:
  - learning
  - streamlit
created: 2026-11-25
---

# Progressive Disclosure with st.empty and st.container: Building a Wizard Without Session State

## English

A common Streamlit pattern is a multi-step wizard: collect some input, show a preview, let the user confirm, then show results. The naive approach is to branch on a step counter stored in st.session_state and render different content per step. But there is a lighter pattern that leans on the rerun model: use st.empty() as a container, write content into it, and later replace that with different content in the same script run. st.empty() returns a container — a single-element container that reserves a position in the page — and the documented way to insert, replace or clear elements in it is `with` notation or `st.placeholder()`. It is worth being precise about the mechanism, because the usual mental model is wrong: Streamlit does not diff an element tree between runs. Each rerun re-executes the script from the top, the frontend replaces the rendered tree from that run's deltas, and widgets are matched across runs by their computed element ID rather than by their position in the tree. This lets you build 'loading then result' flows: put a placeholder message in the container, run the slow computation, then replace the container's contents with the real output, ideally inside a `with` block so the placeholder and the result occupy the same slot. The same trick works for progressive disclosure: reserve three slots up front, fill the first, and only fill the second and third if the first succeeded. What is not true is the common claim that st.empty() is positional, so that skipping a placeholder call makes later slots shift and content lands in the wrong place. Streamlit elements are addressed by element IDs computed from their arguments, not by their slot in the tree, so there is no positional slot shifting to defend against. The robust pattern is still to call every container in the same order each run and then decide what to write into each one — but that is about keeping your own code readable, not about protecting against a diff.

## 中文

Streamlit 一個好常見嘅模式係多步向導：先收集輸入，顯示預覽，畀用戶確認，然後顯示結果。最直接嘅做法係用 st.session_state 裡面嘅步驟計數器去分支，每一步渲染唔同內容。但有個更輕巧嘅模式，係靠重跑模型：用 st.empty() 做一個容器，寫啲內容入去，然後喺同一次腳本運行裡面，用唔同內容取代嗰度嘅嘢。st.empty() 會回傳一個容器——一個預留咗位置嘅單元素容器——而官方文檔建議用 `with` 語法或者 `st.placeholder()` 去插入、取代或者清空入面嘅元素。呢度值得講清楚個機制，因為通常嘅心智模型係錯嘅：Streamlit 唔會喺每次運行之間做元素樹 diff。每次重跑都係由頭再執行一次腳本，前端會用今次 run 嘅 deltas 重建畫面，而組件跨 run 嘅對應係靠計算出嚟嘅 element ID，唔係靠佢喺樹入面嘅位置。咁就可以唔用 spinner、唔用 session state，都做到「載入中然後出結果」嘅流程：喺容器放入一句佔位訊息，跑嗰個慢嘅計算，然後用真正嘅輸出取代容器內容，最理想係喺 `with` 區塊入面做，令佔位同結果佔同一個位置。同一招亦可以用嚟做漸進式揭露：一開始預留三個位，填第一個，只有第一個成功先至填第二、第三個。但有一個常見講法係錯嘅：話 st.empty() 係按位置，於是跳過某個 placeholder 呼叫就會令後面嘅位移位、內容落錯地方。Streamlit 嘅元素係由參數計出 element ID 去定位，唔係靠喺樹入面嘅位置，所以根本冇所謂位置移位要防。穩陣嘅做法仍然係每次運行都按同一順序呼叫全部容器，然後再決定每個寫咩——但咁做係為咗令你自己嘅程式碼易讀，而唔係為咗抵禦一個 diff。

## Key Takeaway

st.empty() gives you a container you can fill and then replace within the same run, enabling loading states and progressive disclosure without extra session state — use `with` notation or st.placeholder() for the replace/clear idiom, and remember that elements are identified by computed ID, not by position.

## Related Concepts
- The Element Tree
- Layout Containers

## Diagram
```mermaid
flowchart TD
    A[Script run starts] --> B[Create containers with st.empty]
    B --> C[Write placeholder into container]
    C --> D[Run slow computation]
    D --> E[Replace container contents with result]
    E --> F[Fill container two if success]
    F --> G[Fill container three if success]
    G --> H[Rerun re-executes script and frontend rebuilds tree from deltas]
```
