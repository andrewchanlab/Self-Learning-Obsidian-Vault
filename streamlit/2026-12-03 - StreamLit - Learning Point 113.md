---
title: "2026-12-03 - StreamLit - Learning Point 113"
tags:
  - learning
  - streamlit
created: 2026-12-03
---

# Streamlit's HTML Sanitisation Boundary: Why unsafe_allow_html Is a One-Way Door

## English

Streamlit allows you to inject raw HTML into your app through st.markdown with the unsafe_allow_html=True flag, and this is one of the most commonly used escape hatches in the framework. What is less commonly understood is that the injection is one-directional: HTML goes from Python to the browser, but nothing comes back. The HTML you inject is rendered by the frontend as part of the element tree, but it is not connected to Streamlit's event system. A button you write as a <button> tag inside an HTML string will not trigger a rerun when clicked, because the frontend does not know it is a Streamlit button. It is just a DOM element like any other, sitting inside a container that Streamlit manages.

This asymmetry has real consequences. Suppose you want a custom-styled card with a clickable element that filters a table. You can write the card in HTML and CSS, but the click has to be wired up somehow. The usual workaround is a custom component, which is a small JavaScript bundle that communicates with Python through a defined protocol. Custom components are the supported way to get bidirectional interactivity; raw HTML injection is the supported way to get styling and static structure, but not interactivity. Mixing the two — expecting an HTML button to behave like a Streamlit widget — is a common source of confusion.

The sanitisation story is also worth understanding. Streamlit does not sanitise HTML when you set unsafe_allow_html=True; the flag is named that way precisely because it tells the framework you accept the risk. If the HTML contains user-supplied data, you are responsible for escaping it, because the browser will happily execute any script tags you include. This is a genuine security concern in apps that display user input, and it is one of the reasons the flag defaults to False. A safer pattern is to keep user-supplied strings out of HTML entirely, or to escape them with a library before interpolation.

There is a further subtlety in how the HTML interacts with Streamlit's layout system. When you inject a block of HTML, it occupies a single slot in the element tree. You cannot, from Python, reach inside that block and change one element of it; the whole block is re-rendered on the next run. This means that HTML injection is well suited to static decoration — headers, banners, styled dividers, small badges — but poorly suited to anything that needs fine-grained updates. If you find yourself re-rendering a large HTML block on every keystroke, you are probably fighting the framework.

A pragmatic rule of thumb is to treat unsafe_allow_html as a styling tool, not an interactivity tool. Use it to build visual identity, to embed small pieces of static markup, and to work around layout limitations that Streamlit's built-in containers cannot express. For anything that needs to respond to clicks, capture input, or update in place, reach for a native widget, a form, a fragment, or a custom component. Understanding where the boundary lies saves hours of debugging.

## 中文

Streamlit 容許你透過 st.markdown 加上 unsafe_allow_html=True 旗標，將原始 HTML 注入你嘅應用，而呢個係框架入面最常用嘅逃生門之一。較少人理解嘅係，呢個注入係單向嘅：HTML 由 Python 去瀏覽器，但冇嘢返嚟。你注入嘅 HTML 會由前端作為 element tree 嘅一部分渲染，但佢並冇連接到 Streamlit 嘅事件系統。你用 <button> 標籤寫喺 HTML 字串入面嘅按鈕，撳落去唔會觸發 rerun，因為前端唔知佢係一個 Streamlit 按鈕。佢只係一個普通 DOM 元素，坐喺 Streamlit 管理嘅容器入面。

呢個不對稱有真實後果。假設你想要一張自訂樣式嘅卡片，入面有個可撳嘅元素用嚟篩選表格。你可以用 HTML 同 CSS 寫張卡片，但個撳掣要點樣接駁？通常嘅變通方法係用 custom component，即係一個細細嘅 JavaScript bundle，透過一個定義好嘅協議同 Python 溝通。Custom component 係得到支援嘅雙向互動方法；原始 HTML 注入係得到支援嘅樣式同靜態結構方法，但唔係互動方法。將兩者混淆——期望一個 HTML 按鈕表現成 Streamlit 組件——係常見嘅困惑來源。

消毒嘅故事都值得理解。當你設定 unsafe_allow_html=True，Streamlit 並唔會消毒 HTML；個旗標之所以叫呢個名，正正因為佢話畀框架知你接受風險。如果 HTML 包含用戶提供嘅數據，你有責任去轉義佢，因為瀏覽器會好樂意執行你包含嘅任何 script 標籤。喺顯示用戶輸入嘅應用入面，呢個係真正嘅安全問題，亦係個旗標預設為 False 嘅原因之一。一個更安全嘅做法係完全唔好將用戶提供嘅字串放入 HTML，或者喺插值之前用一個 library 轉義佢。

HTML 同 Streamlit 佈局系統互動仲有一個微妙之處。當你注入一塊 HTML，佢喺 element tree 入面佔據一個單一槽位。你唔可以喺 Python 度伸手入去嗰塊嘢改其中一個元素；成塊嘢會喺下一次運行時重新渲染。呢個意思係 HTML 注入好適合靜態裝飾——標題、橫幅、有樣式嘅分隔線、細細嘅徽章——但唔適合任何需要精細更新嘅嘢。如果你發現自己每次按鍵都重新渲染一大塊 HTML，你大概係同框架對抗緊。

一個務實嘅經驗法則係將 unsafe_allow_html 當作樣式工具，而唔係互動工具。用佢嚟建立視覺識別、嵌入細細嘅靜態標記，以及繞過 Streamlit 內置容器表達唔到嘅佈局限制。對於任何需要回應撳掣、捕捉輸入，或者原地更新嘅嘢，就用原生組件、form、fragment，或者 custom component。理解邊界喺邊度，可以慳返幾個鐘嘅除錯時間。

## Key Takeaway

unsafe_allow_html lets HTML flow from Python to the browser but never back, so it is a styling tool, not an interactivity tool — use components for bidirectional behaviour.

## Related Concepts
- Streamlit's CSS Escape Hatch: st.markdown with unsafe_allow_html and Its Limits
- Custom Components and the Escape Hatch When Built-Ins Are Not Enough

## Diagram
```mermaid
flowchart TD
    A[Python code calls st markdown] --> B[unsafe_allow_html True]
    B --> C[Raw HTML string sent to frontend]
    C --> D[HTML rendered in element tree]
    D --> E[Static DOM element no event wiring]
    E --> F[Click does nothing no rerun]
    F --> G[Custom component needed for interactivity]
    B --> H[No sanitisation user data must be escaped]
```
