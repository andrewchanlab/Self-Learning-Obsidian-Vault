---
title: "2026-12-12 - StreamLit - Learning Point 139"
tags:
  - learning
  - streamlit
created: 2026-12-12
---

# MIME Types and st.markdown: What the Browser Refuses to Render

## English

Streamlit's `st.markdown` is not a general HTML injector. It parses its input as Markdown, converts it to HTML, and then — unless you pass `unsafe_allow_html=True` — strips out raw HTML tags before sending anything to the browser. That means a string like `<div style="color:red">hi</div>` will render as literal text, angle brackets and all, if you forget the flag. This surprises people who expect Markdown to be a thin wrapper around HTML. It is not; it is a constrained dialect with a deliberately narrow escape hatch. Understanding the boundary explains a whole class of 'why is my formatting showing up as code' questions.

Even with `unsafe_allow_html=True` enabled, you are not getting a full HTML page. Your markup is injected into an existing DOM node inside the Streamlit app shell, which already has its own CSS, its own stacking contexts, and its own layout rules. So `<script>` tags will not execute — the browser's parser may insert them but Streamlit's rendering path does not run them — and `<style>` blocks behave inconsistently depending on where they land. If you need real JavaScript behaviour, the supported route is a custom component, not a markdown string. Treating `unsafe_allow_html` as a scripting backdoor leads to fragile apps that break on the next frontend update.

Images illustrate the same principle. `st.markdown` can render an image via Markdown syntax pointing at a URL, and it can also render a data URI if the string is well-formed. But `st.image` exists precisely because the common cases — a local file path, a PIL image object, a NumPy array, a URL — deserve first-class handling with sizing, captions, and layout awareness. Reaching for `st.markdown` with an `<img>` tag to get some pixel-level control is a sign you are fighting the framework; usually a column, a container width, or `use_column_width` gets you there without leaving the supported API.

The sanitisation boundary is also a security boundary. Any string you interpolate into `st.markdown` with `unsafe_allow_html=True` is, by definition, trusted to be safe. If that string contains user input — a name from a database, a comment from a form, a filename from an upload — you have just built an injection point. The browser will happily render whatever HTML the user typed, including links to phishing pages or elements styled to look like Streamlit's own UI. The safe pattern is to keep user-controlled text in plain `st.write` or `st.text`, and reserve raw HTML for strings you fully control at authoring time.

A useful mental model: `st.markdown` is a formatting tool, not a rendering engine. It knows about headings, emphasis, lists, tables, code fences, links, and a subset of inline HTML when explicitly permitted. It does not know about scripts, event handlers, or layout. When you find yourself needing something outside that list, the honest answer is usually 'use a different primitive' — `st.image`, `st.html` in newer versions, a component, or a small amount of CSS injected once at startup — rather than trying to smuggle behaviour through a text string.

## 中文

Streamlit 嘅 `st.markdown` 唔係通用嘅 HTML 注入器。佢會將輸入當 Markdown 解析、轉做 HTML，然後——除非你傳 `unsafe_allow_html=True`——喺送去瀏覽器之前剝走原始 HTML 標籤。即係話，好似 `<div style="color:red">hi</div>` 呢類字串，如果你唔記得個 flag，就會連尖括號一齊原樣顯示出嚟。呢點令以為 Markdown 係 HTML 薄薄一層包裝嘅人好意外。佢唔係；佢係一個受限方言，配一個刻意收窄嘅逃生門。明白呢條界線，就解釋咗一整類「點解我嘅格式變咗做代碼」嘅問題。

就算開咗 `unsafe_allow_html=True`，你都唔會得到一個完整 HTML 頁面。你嘅標記係被注入去 Streamlit app shell 入面一個現有 DOM 節點，嗰度已經有自己嘅 CSS、自己嘅 stacking context、自己嘅佈局規則。所以 `<script>` 標籤唔會執行——瀏覽器 parser 或者會插入佢哋，但 Streamlit 嘅渲染路徑唔會行佢哋——而 `<style>` 區塊會視乎落喺邊而行為唔一致。如果你要真正嘅 JavaScript 行為，受支援嘅路線係自訂 component，唔係一段 markdown 字串。將 `unsafe_allow_html` 當成 scripting 後門，會整出好脆弱嘅 app，下次前端更新就爛。

圖片說明同一個原則。`st.markdown` 可以用指向 URL 嘅 Markdown 語法渲染圖片，如果字串格式正確，亦可以用 data URI。但 `st.image` 存在正正因為常見情況——本機檔案路徑、PIL 影像物件、NumPy 陣列、URL——值得有一等公民待遇，有尺寸、說明文字、同感知佈局。為咗攞少少像素級控制而用 `<img>` 標籤去搵 `st.markdown`，係同框架對抗嘅徵兆；通常一個 column、一個 container 闊度、或者 `use_column_width` 就已經搞定，唔使離開受支援嘅 API。

消毒邊界同時係安全邊界。任何你用 `unsafe_allow_html=True` 插去 `st.markdown` 嘅字串，定義上就係被信任為安全。如果嗰個字串含用戶輸入——由資料庫嚟嘅名、由表格嚟嘅留言、由上載嚟嘅檔名——你就剛剛整咗個注入點。瀏覽器會好樂意渲染用戶打嘅任何 HTML，包括去釣魚頁嘅連結，或者扮成 Streamlit 自己 UI 嘅元素。安全做法係將用戶控制嘅文字留喺純 `st.write` 或 `st.text`，原始 HTML 只留畀你喺撰寫時完全控制嘅字串。

一個好用嘅心智模型：`st.markdown` 係格式化工具，唔係渲染引擎。佢識標題、強調、清單、表格、代碼圍欄、連結，同埋明確允許時嘅一部分行內 HTML。佢唔識 script、事件處理器、或者佈局。當你發現自己需要清單以外嘅嘢，誠實嘅答案通常係「用另一個 primitive」——`st.image`、較新版本嘅 `st.html`、一個 component、或者開機時注入一次嘅少量 CSS——而唔係試圖將行為偷運過一段文字字串。

## Key Takeaway

st.markdown is a constrained formatting tool with a deliberate HTML escape hatch, not a general-purpose rendering engine or scripting surface.

## Related Concepts
- HTML sanitisation
- Custom components

## Diagram
```mermaid
flowchart TD
    A[Input string to st.markdown] --> B[Parse as Markdown]
    B --> C{unsafe_allow_html flag}
    C -->|False| D[Strip raw HTML tags]
    C -->|True| E[Keep raw HTML tags]
    D --> F[Send safe HTML to browser]
    E --> G[Inject into existing DOM node]
    G --> H[No scripts run limited styles]
    F --> I[Render in app shell]
    H --> I
```
