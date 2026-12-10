---
title: "2026-12-08 - StreamLit - Learning Point 127"
tags:
  - learning
  - streamlit
created: 2026-12-08
---

# Streamlit's Internationalisation Story: Unicode, Locale, and the Strings You Hard-Code

## English

Streamlit has no built-in internationalisation framework — no gettext integration, no locale-aware message catalogue, no automatic language switching. What it does have is Python 3's Unicode handling and a rendering pipeline that carries UTF-8 strings all the way to the browser without mangling them, which means the burden of translation falls entirely on your script. The practical consequence is that every label, every st.title, every st.error message you write as a literal string is frozen in the language you typed it in. If you want a bilingual app you have to build the lookup yourself, typically with a dictionary keyed by a language code stored in st.session_state, and a small helper like `t = lambda key: STRINGS[lang][key]` that you call everywhere.

The subtlety is that the widget identity system interacts with translation in a way that surprises people. Streamlit distinguishes widgets by a combination of type, label, and key (plus other parameters), so if your label is the translated string and the user switches language, the widget's identity changes and its value resets to the default. The fix is to always pass an explicit `key=` that is language-independent, and to treat the label as pure presentation. This is exactly the same principle as the 'label is visible, key is invisible' distinction, but in a multilingual app it stops being a nicety and becomes load-bearing: without stable keys, changing language wipes every user input on the page.

Formatting is the second trap. Python's f-strings and str.format use the process locale only if you ask them to, and by default they format numbers with a dot decimal separator and no thousands grouping. If your app targets users who expect `1.234,56` rather than `1,234.56`, you need to format explicitly — the `locale` module (with `locale.setlocale`) or `babel`'s number and date formatters — and then pass the resulting string to Streamlit. Streamlit's own numeric display primitives, like st.metric, will render whatever string you hand them; they do not consult the browser's locale. Dates are worse: st.date_input returns a `datetime.date`, and how it is displayed to the user is a browser-side concern you do not directly control, but any date you format yourself with `strftime` should use the format you actually want, not a locale-dependent `%x`.

Right-to-left languages add a third layer. Streamlit's layout primitives (columns, sidebar, containers) are laid out left-to-right by default, and while the underlying HTML can carry `dir="rtl"`, you cannot set it through Streamlit's public API for the whole page. For Arabic or Hebrew content you can wrap text in st.markdown with HTML and a `dir` attribute, but the surrounding chrome — the sidebar toggle, the hamburger menu, column ordering — will remain LTR. If RTL support is a hard requirement, that is a signal to evaluate whether Streamlit is the right tool at all, rather than to fight the framework.

A final practical note: keep all user-facing strings in one module rather than scattered through the script. Not because Streamlit rewards it, but because the rerun model means a typo in a label is only visible after a rerun, and a single strings module makes it possible to grep for missing translations and to unit-test that every key exists in every language. The framework will not help you here; the discipline is entirely yours.

## 中文

Streamlit 沒有內建的國際化框架——沒有 gettext 整合、沒有跟隨 locale 的訊息目錄、沒有自動語言切換。它有的是 Python 3 的 Unicode 處理，以及一條能把 UTF-8 字串一路送到瀏覽器而不會弄壞的渲染管道，這意味著翻譯的責任完全落在你的指令碼上。實際後果是：你寫成字面字串的每一個標籤、每一個 st.title、每一句 st.error，都會凍結在你打字時所用的語言。如果你想要雙語應用，你必須自己建查表，通常是用一個以語言程式碼為鍵的字典存在 st.session_state 裡，再加一個小輔助函式像 `t = lambda key: STRINGS[lang][key]`，然後在所有地方呼叫它。

微妙之處在於，元件身份系統與翻譯的互動方式會讓人吃驚。Streamlit 用型別、標籤、key（以及其他引數）的組合來區分元件，所以如果你的標籤是被翻譯的字串，使用者切換語言時元件的身份就變了，它的值會重設為預設值。解法是永遠傳一個與語言無關的顯式 `key=`，並把標籤當成純粹的呈現。這跟「標籤是可見的、key 是不可見的」那個區分是同一個原則，但在多語應用裡它不再是錦上添花，而是承重結構：沒有穩定的 key，切換語言就會清空頁面上每一個使用者輸入。

格式化是第二個陷阱。Python 的 f-string 和 str.format 只有在你要求時才會使用程序 locale，預設用點號作小數分隔、沒有千位分組。如果你的應用面向期望 `1.234,56` 而非 `1,234.56` 的使用者，你需要顯式格式化——用 `locale` 模組（配合 `locale.setlocale`）或 `babel` 的數字與日期格式化器——然後把結果字串交給 Streamlit。Streamlit 自己的數值顯示原語，例如 st.metric，只會渲染你交給它的字串；它們不會查詢瀏覽器的 locale。日期更麻煩：st.date_input 回傳 `datetime.date`，它如何顯示給使用者是瀏覽器端的事，你無法直接控制，但任何你自己用 `strftime` 格式化的日期都應該用你真正想要的格式，而不是依賴 locale 的 `%x`。

由右至左的語言再加上第三層。Streamlit 的佈局原語（欄、側邊欄、容器）預設由左至右排，雖然底層 HTML 可以帶 `dir="rtl"`，但你不能透過 Streamlit 的公開 API 為整頁設定它。對於阿拉伯文或希伯來文內容，你可以把文字包在 st.markdown 的 HTML 裡並加 `dir` 屬性，但周邊的介面——側邊欄切換鈕、漢堡選單、欄的次序——仍然會是 LTR。如果 RTL 支援是硬性要求，那是一個訊號：該評估 Streamlit 是否根本不適合，而不是跟框架硬碰。

最後一個實務提醒：把所有面向使用者的字串放在一個模組裡，而不是散落在指令碼各處。不是因為 Streamlit 會獎勵你這樣做，而是因為重跑模型意味著標籤裡的錯字要等到重跑後才看得見，而單一字串模組讓你可以 grep 出缺失的翻譯，並用單元測試驗證每個 key 在每種語言都存在。框架在這方面不會幫你；紀律完全是你自己的。

## Key Takeaway

Streamlit ships no i18n layer, so translation lives entirely in your script — and because widget identity depends on the label, you must use language-independent keys or switching language will wipe every input.

## Related Concepts
- The Widget Label Is a Visible String, the Key Is an Invisible Address
- The Widget Identity System: How Streamlit Tells Your Inputs Apart

## Diagram
```mermaid
flowchart TD
    A[User writes hard coded English strings] --> B[No built in i18n framework]
    B --> C[Translation burden on your script]
    C --> D[Build dictionary keyed by language code]
    D --> E[Store language in session state]
    E --> F[Helper t translates each label]
    F --> G[Always pass stable language independent key]
    G --> H[Format numbers and dates explicitly]
```
