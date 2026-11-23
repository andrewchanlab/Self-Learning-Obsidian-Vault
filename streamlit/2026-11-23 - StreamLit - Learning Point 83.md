---
title: "2026-11-23 - StreamLit - Learning Point 83"
tags:
  - learning
  - streamlit
created: 2026-11-23
---

# The st.write Polymorphism: One Function, Many Renderers, and the Surprises In Between

## English

st.write is Streamlit's Swiss Army knife: pass it a string and you get Markdown, pass a DataFrame and you get an interactive table, pass a matplotlib figure and you get a chart, pass a dict and you get a key-value display, pass a callable and it calls it. This convenience is real, but the dispatch rules are not always what you would guess, and the surprises tend to appear when you least expect them. Understanding how st.write chooses a renderer turns a magic function into a predictable one.

The dispatch is roughly: strings go to Markdown; dataframes and series go to the interactive dataframe element; matplotlib, plotly, altair, bokeh, and several other figure types go to their respective chart renderers; dicts and lists go to a structured display; and anything with a repr falls back to a text representation. The last case is where confusion lives. If you pass a custom object, st.write will typically print its repr, which for many objects is an unhelpful memory address. That is not a bug — it is the fallback doing its job — but it means st.write is not a general-purpose pretty-printer for arbitrary Python objects.

A second surprise is that st.write on a string is not the same as st.text. st.text renders preformatted, monospaced text with no Markdown interpretation; st.write on the same string interprets Markdown, so asterisks become bold and underscores become italic. If you are printing user-supplied content, that difference matters: a stray asterisk in a comment can silently change formatting. For raw output that should appear exactly as typed, st.text (or st.code) is the honest choice. This is the kind of distinction that is invisible until a user files a bug about their asterisks disappearing.

Multi-argument st.write is another trap. You can call st.write("Label:", value) and Streamlit will render each argument in sequence, which is convenient for quick debugging. But the arguments are not concatenated into a single string; they are separate elements in the element tree. That means the spacing and alignment between them is determined by the container, not by your text. If you need tight control over layout, build a single string or use st.markdown with an f-string, rather than relying on st.write's argument handling.

The deeper lesson is that st.write is a convenience wrapper around a dispatch table, and convenience wrappers always have edges. When you know the type of what you are displaying and you care about how it looks, prefer the specific primitive: st.dataframe for tables, st.markdown for prose, st.pyplot or st.plotly_chart for figures. Reach for st.write when you genuinely do not know or do not care, or when you are prototyping and want to see what something is. The function is at its best as a diagnostic tool, not as the final rendering layer of a polished app.

## 中文

st.write 係 Streamlit 嘅萬用刀：俾佢一個字串，你會得到 Markdown；俾佢一個 DataFrame，你會得到互動表格；俾佢一個 matplotlib 圖形，你會得到圖表；俾佢一個 dict，你會得到鍵值顯示；俾佢一個可呼叫物件，佢會呼叫佢。呢個方便係真嘅，但分派規則唔一定係你會估到嘅，而驚喜通常喺你最唔預期嘅時候出現。理解 st.write 點樣揀渲染器，會將一個魔法函數變成一個可預測嘅函數。

分派大致係咁：字串去 Markdown；dataframe 同 series 去互動 dataframe 元素；matplotlib、plotly、altair、bokeh 同其他幾種圖形類型去各自嘅圖表渲染器；dict 同 list 去結構化顯示；而任何有 repr 嘅嘢就退回文字表示。最後嗰種情況就係混亂所在。如果你傳一個自訂物件，st.write 通常會印佢嘅 repr，而對好多物件嚟講嗰個係一個冇用嘅記憶體位址。呢個唔係 bug——佢係 fallback 做緊佢嘅工作——但即係話 st.write 唔係一個通用嘅任意 Python 物件美化印表機。

第二個驚喜係：st.write 處理字串同 st.text 唔一樣。st.text 渲染預格式化、等寬文字，唔會解讀 Markdown；st.write 對同一個字串會解讀 Markdown，所以星號會變粗體，底線會變斜體。如果你印嘅係用戶提供嘅內容，呢個分別好重要：留言入面一個走甩嘅星號可以靜靜雞改變格式。對於應該原樣顯示嘅原始輸出，st.text（或者 st.code）係誠實嘅選擇。呢種分別喺用戶提交一個關於佢哋星號消失嘅 bug 之前，係睇唔到嘅。

多參數 st.write 係另一個陷阱。你可以呼叫 st.write("Label:", value)，Streamlit 會順序渲染每個參數，呢個對快速除錯好方便。但參數唔會串接成一個字串；佢哋係元素樹入面獨立嘅元素。即係話佢哋之間嘅間距同對齊由容器決定，而唔係由你嘅文字決定。如果你需要對佈局有緊密控制，建立一個單一字串或者用 st.markdown 加 f-string，而唔係依賴 st.write 嘅參數處理。

更深層嘅教訓係：st.write 係一個圍繞分派表嘅方便包裝，而方便包裝總有邊緣。當你知道你顯示緊乜嘢類型、又關心佢睇落點樣，就寧願用具體嘅原語：表格用 st.dataframe，散文用 st.markdown，圖形用 st.pyplot 或者 st.plotly_chart。當你真正唔知或者唔在乎，或者你喺度做原型想睇下啲嘢係乜，先用 st.write。呢個函數最適合做診斷工具，而唔係一個打磨好嘅應用嘅最終渲染層。

## Key Takeaway

st.write dispatches on type through a fixed table — know the table, and prefer specific primitives when you care about how output looks.

## Related Concepts
- st.markdown
- st.dataframe

## Diagram
```mermaid
flowchart TD
    A[Value passed to st write] --> B{Detect type}
    B -->|String| C[Markdown renderer]
    B -->|DataFrame or Series| D[Interactive dataframe]
    B -->|Figure object| E[Chart renderer]
    B -->|Dict or List| F[Structured display]
    B -->|Custom object| G[Repr text fallback]
    C --> H[Markdown formatting applied]
    G --> I[Often unhelpful memory address]
```
