---
title: "2026-11-23 - Flutter - Learning Point 81"
tags:
  - learning
  - flutter
created: 2026-11-23
---

# Internationalization in Practice: ARB Files, the Generated API, and Right-to-Left Layout

## English

Most apps eventually need a second language, and Flutter's official answer is the gen_l10n toolchain built around App Resource Bundle (ARB) files — plain JSON files where each key maps to a string plus optional metadata like a description and placeholders. You declare them in l10n.yaml (a small config file naming the template ARB, the output directory, and whether to synthesize untranslated messages), and the build generates a Dart class with a getter per message, so you write AppLocalizations.of(context).greeting instead of raw string lookups. The generated code is type-safe: if a message takes a placeholder, the method signature demands it, and missing keys fail at compile time rather than showing blank text in production.

The subtle part is that translation is not string substitution. Real localization needs plural rules (English has two forms, Arabic has six, Polish has several depending on the final digits), gender, and select-based variants. ARB files express these with ICU MessageFormat syntax, e.g. a message with a count placeholder and plural branches, which gen_l10n compiles into Dart switch logic. Dates and numbers are separate: the intl package's DateFormat and NumberFormat use locale data to render currency, decimal separators, and month names correctly, so you never hand-format a date with string concatenation.

Right-to-left languages like Arabic and Hebrew flip the entire layout. Flutter does not mirror widgets automatically by magic — it uses Directionality, an inherited widget that tells the tree whether text flows left-to-right or right-to-left. Widgets that respect it (Row, Padding with EdgeInsetsDirectional, Align with AlignmentDirectional) flip their start and end; widgets that hardcode left and right do not. The practical rule is to prefer the directional variants (EdgeInsetsDirectional.only(start: 16) rather than EdgeInsets.only(left: 16)), and to test by wrapping a subtree in Directionality(textDirection: TextDirection.rtl) during development.

There is also the question of what to translate. User-visible strings, yes; but also accessibility labels (Semantics labels read by screen readers), error messages from native plugins, and content like date pickers and the Material widget library's own strings. Flutter ships its own localizations delegate (GlobalMaterialLocalizations) that translates the built-in widgets; you must add it to your MaterialApp's localizationsDelegates or your date picker will stubbornly speak English inside an otherwise Arabic app.

A common trap: developers test localization by changing the device language and see nothing change because the app's supportedLocales list does not include that locale. Flutter falls back to the first supported locale. Explicitly listing supportedLocales and using localeResolutionCallback for edge cases (like a regional variant falling back to its base language) prevents the silent English fallback that ships to users in markets you thought you supported.

## 中文

大部分應用程式最終都需要第二種語言，而 Flutter 的官方答案就是以 App Resource Bundle（ARB）檔案為核心的 gen_l10n 工具鏈。ARB 檔是純 JSON，每個 key 對應一個字串，並可附上描述、佔位符（placeholder）等中繼資料。你在 l10n.yaml 這個小設定檔裡宣告範本 ARB、輸出目錄，以及是否為未翻譯訊息自動產生佔位內容；建置時就會生成一個 Dart 類別，每個訊息對應一個 getter，於是你可以寫 AppLocalizations.of(context).greeting，而不是自己查字串表。生成的程式碼是型別安全的：若訊息帶佔位符，方法簽名就要求你傳入；缺少 key 會在編譯期報錯，而不是在正式環境顯示空白。

微妙之處在於，翻譯不是字串替換。真正的本地化需要複數規則（英文兩種形式、阿拉伯文六種、波蘭文依尾數有好幾種）、性別，以及依 select 分支的變體。ARB 檔用 ICU MessageFormat 語法表達這些，例如一個帶 count 佔位符與 plural 分支的訊息，gen_l10n 會把它編譯成 Dart 的 switch 邏輯。日期與數字則是另一回事：intl 套件的 DateFormat 與 NumberFormat 會依 locale 資料正確呈現貨幣、小數分隔符與月份名稱，所以你不該用字串拼接手動格式化日期。

像阿拉伯文、希伯來文這類由右至左的語言會翻轉整個版面。Flutter 不是靠魔法自動鏡像每個 widget——它用 Directionality 這個 inherited widget 告訴整棵樹文字流向是左到右還是右到左。尊重它的 widget（Row、使用 EdgeInsetsDirectional 的 Padding、使用 AlignmentDirectional 的 Align）會翻轉 start 與 end；硬寫 left 與 right 的 widget 則不會。實務原則是優先使用方向性變體（例如 EdgeInsetsDirectional.only(start: 16) 而非 EdgeInsets.only(left: 16)），並在開發時把子樹包進 Directionality(textDirection: TextDirection.rtl) 來測試。

還有一個問題是「要翻什麼」。使用者可見的字串當然要翻；但無障礙標籤（螢幕閱讀器讀出的 Semantics 標籤）、原生外掛回傳的錯誤訊息，以及日期選擇器、Material widget 函式庫內建字串等內容也要。Flutter 自帶本地化 delegate（GlobalMaterialLocalizations）來翻譯內建 widget；你必須把它加進 MaterialApp 的 localizationsDelegates，否則在一個看似阿拉伯文的 App 裡，日期選擇器仍會固執地說英文。

常見陷阱：開發者切換裝置語言測試本地化，卻發現毫無變化，原因是 App 的 supportedLocales 清單沒有包含該語言，Flutter 便退回第一個支援的 locale。明確列出 supportedLocales，並用 localeResolutionCallback 處理地區變體退回基礎語言等邊界情況，可以避免那種悄悄退回英文、最後送到你以為已支援市場的使用者手上的情況。

## Key Takeaway

Localization is a build-time code generation problem (ARB to typed Dart), a formatting problem (ICU plurals, intl dates), and a layout problem (Directionality and directional insets) — all three must be handled together.

## Related Concepts
- ICU MessageFormat
- Directionality

## Diagram
```mermaid
flowchart TD
    A[ARB Files] --> B[l10n yaml Config]
    B --> C[gen_l10n Build]
    C --> D[Generated Dart Class]
    D --> E[Type Safe Getters]
    A --> F[ICU Plurals and Selects]
    F --> C
    E --> G[Intl Date and Number Format]
    G --> H[Directionality for RTL]
```
