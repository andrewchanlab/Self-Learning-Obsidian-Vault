---
title: "2026-11-23 - StreamLit - Learning Point 81"
tags:
  - learning
  - streamlit
created: 2026-11-23
---

# Streamlit's Markdown Dialect: What st.markdown Actually Accepts

## English

When you call st.markdown("**bold**"), the string does not go straight to a Markdown parser in the browser. Streamlit's Python side first parses your text with its own Markdown implementation, then emits a tree of elements that the frontend renders. That parsing layer is where most surprises live. Streamlit's Markdown support is deliberately close to CommonMark but not identical to what you would get from, say, GitHub-flavoured Markdown. Tables written with pipe characters work, but some extensions you might expect (like footnote syntax) may not. Knowing which dialect you are writing in saves you from debugging a table that renders as a paragraph.

A key subtlety is that Streamlit's Markdown is also the vehicle for LaTeX. Text wrapped in dollar signs, like $E = mc^2$, is routed to a maths renderer (KaTeX in the frontend) rather than being treated as literal text. This means a dollar sign in your prose can accidentally start a maths block. If you write about pricing, you often need to escape the dollar sign or use a code span. The same goes for backslash escapes: Markdown treats backslash as an escape character, so a Windows path like C:\Users\me may render strangely unless you use a raw string or double the backslashes.

Another layer is the unsafe_allow_html flag. By default, Streamlit sanitises HTML that appears in Markdown, stripping scripts and most tags you did not ask for. When you pass unsafe_allow_html=True, the string is inserted into the DOM more or less as written. That flag is not a security feature — it is an escape hatch — and it also lets you inject CSS via a <style> tag, which is the common trick for tweaking appearance. The trade-off is that you now own the sanitisation problem yourself, and anything user-supplied that flows into that string becomes an injection risk.

Code blocks are their own story. Triple-backtick fences with a language tag produce syntax highlighting via a bundled highlighter, but the language names it recognises are a fixed set. If you tag a block with an unusual language identifier, you get a plain code block rather than a highlighted one. For code that users should be able to copy cleanly, st.code is often a better choice than a fenced block inside st.markdown, because it produces a dedicated code element with a copy button and consistent styling. The two paths look similar but behave differently when you click.

Finally, remember that st.markdown renders into the element tree, not into a standalone HTML document. Markdown headings inside a column do not change the page's document outline in the way a real <h1> in a page template would; they are styled text nodes in a specific container. If you care about accessibility semantics, that distinction matters. The practical takeaway is to treat st.markdown as a rich-text primitive with its own rules, not as a thin wrapper around a generic Markdown library.

## 中文

當你呼叫 st.markdown("**粗體**")，字串並唔會直接送去瀏覽器嘅 Markdown 解析器。Streamlit 嘅 Python 端會先用自己嘅 Markdown 實作解析你嘅文字，然後發出一棵元素樹，由前端負責渲染。大部分驚喜都係喺呢個解析層出現。Streamlit 嘅 Markdown 支援刻意貼近 CommonMark，但同你喺 GitHub 風味 Markdown 見到嘅嘢唔完全一樣。用豎線寫嘅表格可以運作，但某啲你可能期望嘅擴展（例如腳註語法）未必支援。知道自己寫緊邊種方言，可以避免你去 debug 一個渲染成段落嘅表格。

一個關鍵微妙之處係：Streamlit 嘅 Markdown 亦係 LaTeX 嘅載體。用美元符號包住嘅文字，例如 $E = mc^2$，會被送去數學渲染器（前端用 KaTeX），而唔會當成普通文字。即係話你散文入面一個美元符號，可以意外啟動一個數學區塊。如果你寫關於價格嘅內容，通常要轉義美元符號或者用 code span。反斜線轉義都一樣：Markdown 將反斜線當成轉義字元，所以一條 Windows 路徑好似 C:\Users\me 可能會渲染得好奇怪，除非你用 raw string 或者將反斜線加倍。

另一層係 unsafe_allow_html 旗標。預設情況下，Streamlit 會清理 Markdown 入面出現嘅 HTML，剝走 script 同大部分你冇要求嘅標籤。當你傳 unsafe_allow_html=True，字串就會幾乎原封不動插入 DOM。呢個旗標唔係安全功能——佢係一個逃生門——佢亦容許你透過 <style> 標籤注入 CSS，呢個就係調整外觀嘅常見技巧。代價係你而家要自己負起清理責任，任何由用戶提供、流入呢個字串嘅內容都會變成注入風險。

程式碼區塊係另一回事。用三個反引號加語言標籤嘅圍欄會透過內建高亮器產生語法高亮，但佢認得嘅語言名係一個固定集合。如果你用一個唔常見嘅語言標識去標記區塊，你會得到一個普通程式碼區塊而唔係高亮嘅。對於用戶應該可以乾淨複製嘅程式碼，st.code 通常比 st.markdown 入面嘅圍欄區塊更好，因為佢會產生一個專用程式碼元素，有複製按鈕同一致嘅樣式。兩條路徑睇落相似，但當你撳落去嗰陣行為唔同。

最後，記住 st.markdown 係渲染入元素樹，而唔係渲染入一個獨立嘅 HTML 文件。欄位入面嘅 Markdown 標題唔會好似頁面模板入面真正嘅 <h1> 咁改變文件大綱；佢哋只係某個容器入面有樣式嘅文字節點。如果你關心無障礙語義，呢個分別好重要。實際嘅重點係：將 st.markdown 當成一個有自己規則嘅富文字原語，而唔係一個通用 Markdown 庫嘅薄包裝。

## Key Takeaway

st.markdown is its own Markdown dialect with LaTeX routing, sanitised HTML, and a fixed highlighter set — treat it as a rich-text primitive, not a generic Markdown library.

## Related Concepts
- CommonMark
- KaTeX

## Diagram
```mermaid
flowchart TD
    A[Python string passed to st markdown] --> B[Streamlit Markdown parser]
    B --> C[Dialect close to CommonMark]
    C --> D[Pipe tables supported]
    C --> E[Footnotes may not work]
    B --> F[Dollar signs route to KaTeX]
    B --> G[Backslash is escape character]
    B --> H[HTML sanitised by default]
    H --> I[unsafe_allow_html inserts raw HTML]
```
