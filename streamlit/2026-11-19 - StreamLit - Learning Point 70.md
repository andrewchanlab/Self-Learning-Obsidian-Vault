---
title: "2026-11-19 - StreamLit - Learning Point 70"
tags:
  - learning
  - streamlit
created: 2026-11-19
---

# Streamlit's Theme Contract: Config, CSS Variables, and What You Can Actually Override

## English

Streamlit's visual appearance is not hard-coded into each widget. It is driven by a theme object that resolves into a set of CSS custom properties (variables) injected into the page. When you set `primaryColor` in `.streamlit/config.toml` under a `[theme]` section, you are not editing widget styles individually; you are setting one variable that many components read from. Buttons, sliders, and checkboxes read the same primary accent token, but links use their own token: `linkColor` ('Color used for all links', defaulting to the resolved `blueTextColor`). Change it once and the whole app shifts coherently. This is why theming a Streamlit app feels effortless for the built-in elements and frustratingly opaque the moment you want something the theme object does not expose.

The theme system has a defined surface: a base light or dark mode, a primary accent color, a background color, a secondary background for sidebars and cards, a text color, and a font family. You can also point to a custom font via a URL in config, and newer versions expose additional tokens through a theme editor in the running app that lets you preview changes and copy the resulting TOML. The documented theme surface is much larger than that: it includes border radius (`baseRadius` plus a separate button radius), border color and `showWidgetBorder`, `paddingTop`/`paddingBottom` spacing, font family/weight/size, heading fonts and heading font sizes/weights, `linkColor`/`linkUnderline`, code and dataframe header backgrounds, the basic color palette, and chart color arrays (`chartCategoricalColors`, `chartSequentialColors`, and friends). Shadows are the notable gap — they are not a theme option. You can still reach it with CSS injection, but you are now depending on internal class names and DOM structure that Streamlit does not promise to keep stable across versions.

The escape hatch is `st.markdown(..., unsafe_allow_html=True)` with a `<style>` block, or a small CSS file loaded the same way. This works because the browser applies your rules to whatever matches the selector. The risk is that Streamlit's frontend uses generated class names that change between releases, so a selector like `.stButton > button` may work today and silently stop matching after an upgrade. A more durable approach is to target stable data attributes that Streamlit attaches for testing purposes, or to scope your CSS narrowly to your own custom HTML rather than fighting the framework's internals.

There is a subtler issue: theming interacts with the iframe boundary for custom components. This depends on the component generation. Custom components v1 run in their own iframe and do not inherit the parent's CSS variables, so the author has to consume the theme payload itself. Custom components v2 get theming automatically: Streamlit injects CSS custom properties prefixed `--st-` into a wrapper element around the component instance (for example `--st-text-color`, `--st-background-color`, `--st-border-color`, `--st-font`), so a v2 component can use `var(--st-...)` with no extra work. If a third-party component looks out of place in dark mode, it is far more likely to be a v1 component that ignored the theme payload than a Streamlit failure to send it.

Practically, treat theming as two layers. The first layer is the config-level theme, which is stable, documented, and sufficient for most apps: pick your brand color, set light or dark, choose a font, and stop. The second layer is CSS injection, which is powerful but brittle and should be reserved for cosmetic touches you are willing to re-verify after each Streamlit upgrade. If your design requirements demand pixel-level control over every widget, that is a signal that Streamlit's opinionated styling is fighting you, and a framework that gives you full CSS ownership may be the better fit.

## 中文

Streamlit 嘅視覺外觀並唔係硬編碼喺每個組件入面。佢係由一個 theme 物件驅動，而呢個物件會解析成一組注入頁面嘅 CSS 自訂屬性（變數）。當你喺 `.streamlit/config.toml` 嘅 `[theme]` 段落設定 `primaryColor`，你並唔係逐個組件改樣式；你係設定一個好多組件都會讀嘅變數。按鈕、滑桿、剔選框都會讀同一個主色 token，但連結用自己嘅 token：`linkColor`（'Color used for all links'，預設值為解析後嘅 `blueTextColor`）。改一次，成個 app 就會一致咁轉色。呢個就係點解幫 Streamlit app 做主題，對內建元素嚟講好似毫不費力，但一到你想要啲 theme 物件冇暴露嘅嘢，就變得莫名咁不透明。

主題系統有一個明確嘅表面：一個 light 或 dark 嘅基底模式、一個主強調色、一個背景色、一個俾側邊欄同卡片用嘅次要背景色、一個文字色，同一個字體家族。你亦可以喺 config 入面用 URL 指向自訂字體，而較新版本會喺運行中嘅 app 提供一個主題編輯器，俾你預覽改動同複製出嚟嘅 TOML。官方有文件嘅主題表面其實大得多：包括邊框圓角（`baseRadius`，另外仲有按鈕專屬嘅圓角）、邊框顏色同 `showWidgetBorder`、`paddingTop`/`paddingBottom` 間距、字體家族／字重／字號、標題字體同標題字體大小／字重、`linkColor`/`linkUnderline`、程式碼與 dataframe 表頭背景、基本色票，同埋圖表色票陣列（`chartCategoricalColors`、`chartSequentialColors` 等等）。真正嘅缺口係陰影 —— 佢唔係一個主題選項。你仍然可以用 CSS 注入去到嗰啲位，但你而家係依賴緊內部 class 名同 DOM 結構，而 Streamlit 並無承諾跨版本保持穩定。

逃生門係 `st.markdown(..., unsafe_allow_html=True)` 加一個 `<style>` 區塊，或者用同樣方式載入一個細細嘅 CSS 檔。呢個之所以行得通，係因為瀏覽器會將你嘅規則套用到任何符合選擇器嘅嘢。風險在於 Streamlit 前端用嘅係生成式 class 名，會隨版本改變，所以好似 `.stButton > button` 呢類選擇器可能今日得，升級之後就靜靜雞唔再 match。一個更耐用嘅做法，係針對 Streamlit 為測試用途而附加嘅穩定 data 屬性，或者將你嘅 CSS 窄窄地限定喺你自己嘅自訂 HTML 度，而唔係同框架內部搏鬥。

仲有個更微妙嘅問題：主題同自訂組件嘅 iframe 邊界有互動。呢一點視乎組件嘅世代。Custom components v1 喺自己嘅 iframe 入面運行，唔會自動繼承父層嘅 CSS 變數，所以組件作者要自己去用主題 payload。Custom components v2 就自動獲得主題：Streamlit 會以 `--st-` 作前綴注入 CSS 自訂屬性到包住組件實例嘅 wrapper 元素（例如 `--st-text-color`、`--st-background-color`、`--st-border-color`、`--st-font`），所以 v2 組件可以好順手咁用 `var(--st-...)`。如果一個第三方組件喺 dark mode 之下睇落唔夾，遠比「Streamlit 冇送到主題」更可能嘅原因，係佢係一個忽略咗主題 payload 嘅 v1 組件。

實際嚟講，將主題當成兩層。第一層係 config 層面嘅主題，穩定、有文件、對大多數 app 都夠用：揀你嘅品牌色、設定 light 或 dark、揀個字體，然後停手。第二層係 CSS 注入，強大但脆弱，應該留俾你願意每次升級 Streamlit 之後都重新驗證嘅裝飾性微調。如果你嘅設計要求要對每個組件做到像素級控制，咁就係一個訊號，話你知 Streamlit 有意見嘅樣式設計同你作對，而一個俾你完全擁有 CSS 嘅框架可能更適合。

## Key Takeaway

The config-level theme is the stable, documented surface; CSS injection works but depends on internal DOM details that Streamlit may change between versions.

## Related Concepts
- CSS custom properties
- unsafe_allow_html

## Diagram
```mermaid
flowchart TD
    A[config toml theme section] --> B[theme object resolved]
    B --> C[CSS custom properties injected]
    C --> D[built in widgets read tokens]
    D --> E[coherent app appearance]
    C --> F[theme surface limits]
    F --> G[CSS injection escape hatch]
    G --> H[depends on unstable class names]
```
