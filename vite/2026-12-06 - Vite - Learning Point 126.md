---
title: "2026-12-06 - Vite - Learning Point 126"
tags:
  - learning
  - vite
created: 2026-12-06
---

# The Scoped CSS Trap: How <style scoped> Actually Works in Vite

## English

Single-file components often use `<style scoped>` to stop styles from leaking between components. The word "scoped" sounds like a runtime feature, but it is a compile-time rewrite. When Vite's Vue plugin processes a component, it takes the CSS inside the style block, generates a unique attribute (in Vue 3 this is a `data-v-` hash derived from the file path and content), and rewrites every selector so it only matches elements carrying that attribute. The component's template also gets the same attribute stamped onto its elements. Nothing about the browser's CSS engine changes; it is ordinary attribute selectors.

This has real consequences you can observe. First, a scoped style cannot reach into a child component's internals by default, because the child's root element carries the child's own scope attribute, not the parent's. Vue solves this with the deep selector `:deep()`, which tells the compiler to stop adding the scope attribute to the inner part of the selector. Second, dynamically created elements (for example, HTML strings injected with `v-html`) will not receive the scope attribute, so scoped styles silently fail to apply to them. Third, third-party component libraries that do not use scoped styles will not be affected by your scoped rules at all.

Vite's role here is to route the style block through the right plugin and then through its CSS pipeline. The plugin emits a request like `Component.vue?vue&type=style&index=0&scoped=...`, and Vite's CSS handling takes over: PostCSS runs first if configured, then the CSS is either injected as a style tag in dev or extracted into a chunk in build. Because `?vue&type=style` is a query-suffixed virtual request, the CSS is treated as a module in the graph, which is why editing a style block triggers an HMR update rather than a full reload.

A subtle gotcha appears with CSS ordering. In production, Vite extracts CSS per chunk, and the order in which style chunks load depends on the JavaScript import order, not the order in which you wrote the files. If two components rely on override order, scoped styles usually save you, but global styles imported in different components can flip. The safest pattern is to import global CSS once at the application entry, and keep everything else scoped.

In short, `<style scoped>` is a naming convention enforced by a compiler, not a browser guarantee. Knowing that it is just attribute selectors added at transform time explains its limits: no reaching into children without `:deep()`, no effect on `v-html`, and no protection against globally imported stylesheets.

## 中文

單檔案元件常用 `<style scoped>` 來避免樣式在元件之間洩漏。「scoped」聽起來像執行期功能，但其實是編譯期的改寫。當 Vite 的 Vue plugin 處理一個元件時，它會取出 style 區塊內的 CSS，產生一個獨特的屬性（在 Vue 3 中是根據檔案路徑與內容算出的 `data-v-` hash），並改寫每一條選擇器，令它只匹配帶有該屬性的元素。元件的模板也會被加上同一個屬性。瀏覽器的 CSS 引擎完全沒有改變，用的只是普通的屬性選擇器。

這帶來一些可以觀察到的實際後果。第一，scoped 樣式預設無法觸及子元件的內部，因為子元件的根元素帶的是子元件自己的 scope 屬性，不是父元件的。Vue 用深層選擇器 `:deep()` 解決，它告訴編譯器停止在選擇器的內部部分加上 scope 屬性。第二，動態建立的元素（例如用 `v-html` 注入的 HTML 字串）不會收到 scope 屬性，所以 scoped 樣式會靜靜地失效。第三，不使用 scoped 樣式的第三方元件庫，完全不受你的 scoped 規則影響。

Vite 在這裡的角色，是把 style 區塊交給正確的 plugin，再送進它的 CSS 管線。Plugin 會發出類似 `Component.vue?vue&type=style&index=0&scoped=...` 的請求，然後由 Vite 的 CSS 處理接手：如有設定就先跑 PostCSS，接著在開發時把 CSS 以 style 標籤注入，或在建置時抽取成 chunk。由於 `?vue&type=style` 是帶 query 的虛擬請求，這段 CSS 會被當成模組圖中的一個模組，這就是為何修改 style 區塊會觸發 HMR 更新而不是整頁重載。

CSS 排序方面有一個微妙的陷阱。生產環境中，Vite 會按 chunk 抽取 CSS，而 style chunk 的載入順序取決於 JavaScript 的 import 順序，而不是你寫檔案的順序。如果兩個元件依賴覆蓋順序，scoped 樣式通常能救你，但在不同元件中 import 的全域樣式就可能次序倒轉。最安全的做法是在應用程式入口 import 一次全域 CSS，其餘一律 scoped。

總括而言，`<style scoped>` 是編譯器強制執行的命名慣例，不是瀏覽器的保證。明白它只是在轉換時加上的屬性選擇器，就能解釋它的限制：不加 `:deep()` 就無法觸及子元件、對 `v-html` 無效、也擋不住全域 import 的樣式表。

## Key Takeaway

Scoped styles are compile-time attribute selectors, so they cannot reach child components, v-html content, or globally imported CSS without explicit escape hatches.

## Related Concepts
- CSS Code Splitting and the Ordering Trap
- The CSS Modules Contract

## Diagram
```mermaid
flowchart TD
    A[Vue file style scoped] --> B[Vue plugin compiles]
    B --> C[Generate data v hash]
    C --> D[Rewrite selectors with attribute]
    C --> E[Stamp attribute on template]
    B --> F[Emit virtual style request]
    F --> G[Vite CSS pipeline]
    G --> H[PostCSS then inject or extract]
    D --> I[Browser matches attribute selectors]
    E --> I
```
