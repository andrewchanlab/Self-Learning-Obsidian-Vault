---
title: "2026-12-09 - Vite - Learning Point 134"
tags:
  - learning
  - vite
created: 2026-12-09
---

# Why Vite Wraps Your CSS in a JavaScript Module

## English

When you import a .css file in Vite, the browser never receives a plain stylesheet. Instead it receives a JavaScript module that, when executed, injects a <style> tag into the document head and exports the class-name map (for CSS Modules) or nothing at all (for plain CSS). This is the same trick webpack's style-loader uses, and it exists because the ES module graph the browser understands only knows about JavaScript. A stylesheet is not a module; the browser has no syntax for `import './style.css'` resolving to CSS. So Vite's dev server intercepts the request for the .css file, runs it through PostCSS and any configured preprocessor, and returns JavaScript whose body is roughly: create a style element, set its textContent to the compiled CSS, append it to head, and register a hot-update handler. That is why, in dev, your styles appear as a pile of <style> tags in DevTools rather than a network-fetched .css file.

The reason this matters is that CSS imported this way participates in the module graph exactly like JavaScript. If a component file imports a stylesheet, the stylesheet is a node with its own dependencies (an @import inside the CSS, or a url() reference to an asset). When you edit the CSS, the HMR system knows which modules imported it and can re-run only those injections. The trade-off is ordering: the order in which <style> tags land in the document depends on the order modules execute, which depends on the import graph, not on the order you wrote your imports in some other file. Two components importing the same global stylesheet can produce a different cascade than you expect, and this is a genuine source of 'works in dev, breaks in prod' bugs.

In production the picture flips. The build does not emit JavaScript that injects styles; it emits real .css files, extracted by the bundler, linked from the HTML with <link rel="stylesheet">. The extraction step reorders and concatenates CSS according to chunk boundaries, and the resulting cascade can differ from dev because the injection order in dev is a runtime artifact while the prod order is a build-time artifact. Vite tries to keep them aligned, but edge cases (especially with dynamic imports and CSS code splitting) are where drift appears. If a style suddenly wins or loses a specificity fight only after `vite build`, suspect the ordering, not the selector.

A practical consequence: importing a CSS file for its side effects inside a component is fine, but importing it inside a function that runs conditionally is not, because the injection happens at module evaluation time, not at call time. If you need conditional styling, use a class toggle, not a conditional import. And if you need a real stylesheet fetched by the browser (for example, to let the browser's preload scanner find it early), put it in index.html with a <link> tag rather than importing it from JavaScript.

Finally, the JavaScript-wrapped CSS is why CSS Modules work at all in dev. The module exports an object mapping your original class names to hashed ones, and your component reads `styles.foo` at runtime. In production the same hash is computed at build time, so the mapping is stable. Understanding that the CSS is a module with a value, not a side-effect-only resource, makes the whole system click.

## 中文

當你在 Vite 裡 import 一個 .css 檔案，瀏覽器收到嘅並唔係一份純粹嘅樣式表，而係一個 JavaScript 模組。呢個模組執行嗰陣，會喺 document head 插入一個 <style> 標籤，並匯出 class 名稱對照表（CSS Modules 嘅情況）或者乜都唔匯出（普通 CSS 嘅情況）。呢個手法同 webpack 嘅 style-loader 一樣，原因係瀏覽器認識嘅 ES module graph 只認得 JavaScript。樣式表唔係模組，瀏覽器根本冇語法可以令 `import './style.css'` 解析成 CSS。所以 Vite 嘅 dev server 會攔截對 .css 檔案嘅請求，先過 PostCSS 同你設定嘅前處理器，再回傳一段 JavaScript，內容大約係：建立 style 元素、將編譯後嘅 CSS 塞入 textContent、append 去 head、再註冊 hot update handler。呢個就係點解喺 dev 環境，你嘅樣式會以一堆 <style> 標籤嘅形式出現喺 DevTools，而唔係一個經網路載入嘅 .css 檔案。

呢件事重要嘅地方，在於用呢種方式 import 嘅 CSS，會同 JavaScript 一樣完整咁參與 module graph。如果一個 component 檔案 import 咗一份樣式表，呢份樣式表就係一個節點，有自己嘅依賴（CSS 內部嘅 @import，或者 url() 指向嘅 asset）。當你改 CSS，HMR 系統知道邊啲模組 import 過佢，於是只需要重跑嗰啲注入。代價係次序問題：<style> 標籤落去 document 嘅次序，取決於模組執行嘅次序，而模組執行次序又取決於 import graph，唔係取決於你喺某個檔案裡面寫 import 嘅先後。兩個 component import 同一份全域樣式表，出嚟嘅 cascade 可能同你想像唔同，而呢個係「dev 冇事、prod 出事」嘅真實源頭。

到咗生產環境，情況就反過來。build 唔會輸出會注入樣式嘅 JavaScript，而係輸出真正嘅 .css 檔案，由 bundler 抽出嚟，再用 <link rel="stylesheet"> 喺 HTML 度連結。抽取步驟會按 chunk 邊界重排同合併 CSS，而出嚟嘅 cascade 可能同 dev 唔同，因為 dev 嘅注入次序係執行期產物，prod 嘅次序係建置期產物。Vite 會盡量令兩者對齊，但邊緣情況（尤其係 dynamic import 同 CSS code splitting）就係 drift 出現嘅地方。如果某個樣式喺 `vite build` 之後突然贏咗或者輸咗 specificity 之爭，要懷疑嘅係次序，唔係 selector。

一個實際後果：喺 component 裡面為咗副作用而 import CSS 係冇問題嘅，但喺一個有條件先執行嘅函式裡面 import 就唔得，因為注入係喺模組求值時發生，唔係喺呼叫時發生。如果你需要條件式樣式，用 class 切換，唔好用條件式 import。而如果你需要一個真正由瀏覽器抓取嘅樣式表（例如想瀏覽器嘅 preload scanner 早啲發現佢），就喺 index.html 用 <link> 標籤，唔好喺 JavaScript import。

最後，用 JavaScript 包住 CSS 呢個做法，正正就係 CSS Modules 喺 dev 環境行得通嘅原因。個模組匯出一個物件，將你原本嘅 class 名對應到 hash 咗嘅名，你嘅 component 喺執行期讀 `styles.foo`。喺生產環境，同一個 hash 喺建置期計出嚟，所以對照關係穩定。明白到 CSS 係一個有值嘅模組、唔係純副作用資源，成個系統就會豁然開朗。

## Key Takeaway

In dev, Vite turns every imported stylesheet into a JavaScript module that injects a <style> tag, so CSS participates in the module graph and HMR—but its cascade order is a runtime artifact that can diverge from the build-time order in production.

## Related Concepts
- CSS Code Splitting and the Ordering Trap
- Hot Module Replacement

## Diagram
```mermaid
flowchart TD
    A[Import CSS file] --> B[Vite dev server intercepts]
    B --> C[Run PostCSS and preprocessors]
    C --> D[Return JavaScript module]
    D --> E[Create style element]
    E --> F[Inject into document head]
    F --> G[Register HMR handler]
    G --> H[Edit CSS reruns injection]
```
