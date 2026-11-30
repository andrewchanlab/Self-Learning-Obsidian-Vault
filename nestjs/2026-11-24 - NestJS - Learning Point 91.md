---
title: "2026-11-24 - NestJS - Learning Point 91"
tags:
  - learning
  - nestjs
created: 2026-11-24
---

# Internationalisation and Localised Responses

## English

An API that only speaks English is a design decision that becomes expensive to reverse. NestJS's answer is `nestjs-i18n`, a module that loads translation files (JSON, YAML or TypeScript) per language and exposes a `I18nService` you can inject anywhere. Translations live in folders named by locale — `i18n/en/errors.json`, `i18n/zh-HK/errors.json` — and you reference them by a key path like `errors.NOT_FOUND`. The service's `translate(key, options)` method takes an options object with the target language, interpolation arguments, and a default fallback. Because it is a normal provider, it works in controllers, services, guards, pipes and exception filters alike, which matters because the messages users see often originate in the validation or exception layer, not the controller.

The hard part is not translating strings; it is deciding where the language comes from. The common strategies are: a query parameter (`?lang=zh-HK`), an `Accept-Language` header, a cookie, or a per-user preference stored in the database. `nestjs-i18n` ships resolvers for these, and you can chain them — try the query parameter, fall back to the header, fall back to a default. The `Accept-Language` header is the standards-based choice; it is a comma-separated list of language tags with optional quality weights (like `zh-HK;q=0.9, en;q=0.8`), and the resolver picks the best match against your supported locales. Query parameters are easier to test and to debug, but they leak into URLs and caches, so they are often used only in development.

Validation messages are the place where i18n and the request pipeline collide. `class-validator` decorators accept a `message` option that can be a string or a function. With `nestjs-i18n` you typically register a custom validator message factory that calls `I18nService.translate` with a key, so a `@IsEmail()` failure returns a localised sentence rather than the library's English default. The catch is that `ValidationPipe` runs before your controller, and the `I18nService` must know the request's language — which is why the i18n middleware must be registered early enough to set the language on the request context that the pipe can read. Getting that ordering wrong produces the frustrating bug where translations work in controllers but not in validation errors.

Formatting is the second half of localisation, and it is easy to forget. Numbers, dates, currencies and pluralisation differ by locale: `1,234.56` in English is `1.234,56` in much of Europe, and plural rules are not simply singular/plural — some languages have dual forms, and others have different categories for small and large numbers. `nestjs-i18n` supports pluralisation keys (like `{count, plural, =0 {none} one {one item} other {# items}}`) and integrates with `Intl` for number and date formatting. The rule of thumb: never concatenate translated fragments, because word order differs across languages; translate whole sentences with placeholders instead.

Operationally, translations are content, and content drifts. A key added in code but missing in a translation file should fail loudly in development (a missing-key warning) and fall back gracefully in production (to the default language, never to the raw key shown to a user). Many teams add a test that asserts every key in the default locale exists in every other locale, which catches the most common failure: a new error message shipped in English only. Finally, remember that language and region are not the same thing — `zh-Hant` and `zh-Hans` are scripts, `zh-HK` and `zh-TW` are regions — and picking the right tag is a product decision that the framework cannot make for you.

## 中文

一個只會說英文的 API 是一個決定，而且日後要反轉會很貴。NestJS 的答案是 `nestjs-i18n`，這個模組按語言載入翻譯檔（JSON、YAML 或 TypeScript），並暴露可注入到任何地方的 `I18nService`。翻譯放在以 locale 命名的資料夾——`i18n/en/errors.json`、`i18n/zh-HK/errors.json`——你用像 `errors.NOT_FOUND` 這樣的鍵路徑引用。服務的 `translate(key, options)` 方法接受一個選項物件，含目標語言、插值參數與預設回退。因為它是一個普通 provider，所以在 controller、service、guard、pipe 與 exception filter 裡都能用，這點很重要，因為使用者看到的訊息往往源自驗證層或例外層，而不是 controller。

難的不是翻譯字串，而是決定語言從哪裡來。常見策略有：查詢參數（`?lang=zh-HK`）、`Accept-Language` header、cookie、或存在資料庫裡的每位使用者偏好。`nestjs-i18n` 為這些都提供了 resolver，而且可以串接——先試查詢參數，退回 header，再退回預設值。`Accept-Language` header 是符合標準的選擇；它是逗號分隔的語言標籤清單，可帶品質權重（像 `zh-HK;q=0.9, en;q=0.8`），resolver 會在你支援的 locale 中挑最佳匹配。查詢參數較易測試與除錯，但會滲進 URL 與快取，所以通常只在開發時使用。

驗證訊息是 i18n 與請求管線相撞的地方。`class-validator` 的裝飾器接受 `message` 選項，可以是字串或函式。搭配 `nestjs-i18n` 時，你通常會註冊自訂的驗證訊息工廠，用鍵去呼叫 `I18nService.translate`，這樣 `@IsEmail()` 失敗時會回傳本地化的句子，而不是函式庫預設的英文。問題在於 `ValidationPipe` 在你的 controller 之前執行，而 `I18nService` 必須知道請求的語言——這就是為何 i18n middleware 必須註冊得夠早，好在 pipe 讀得到的請求上下文中設定語言。順序搞錯，就會出現令人抓狂的 bug：controller 裡翻譯正常，驗證錯誤卻不翻譯。

格式化是本地化的另一半，而且很容易被遺忘。數字、日期、貨幣與複數形都因 locale 而異：英文的 `1,234.56` 在歐洲大部分地區是 `1.234,56`；複數規則也不是單純的單數／複數——有些語言有雙數形，有些對小數與大數有不同的類別。`nestjs-i18n` 支援複數鍵（像 `{count, plural, =0 {none} one {one item} other {# items}}`），並與 `Intl` 整合做數字與日期格式化。經驗法則：永遠不要拼接翻譯片段，因為各語言詞序不同；要用佔位符翻譯整個句子。

在營運上，翻譯是內容，而內容會漂移。程式碼裡新增、翻譯檔卻缺漏的鍵，在開發時應該大聲報錯（缺鍵警告），在正式環境則優雅回退（回退到預設語言，絕不把原始鍵秀給使用者）。很多團隊會加一個測試，斷言預設 locale 的每個鍵都存在於其他每個 locale，這能抓到最常見的失敗：新的錯誤訊息只出了英文版。最後，記得語言與地區不是同一件事——`zh-Hant` 與 `zh-Hans` 是文字系統，`zh-HK` 與 `zh-TW` 是地區——選對標籤是產品決定，框架無法替你決定。

## Key Takeaway

Internationalisation in NestJS is mostly about resolving the request's language early enough that validation and exception messages are localised too, and about treating translation files as content that needs tests and graceful fallbacks.

## Related Concepts
- nestjs-i18n
- Accept-Language header

## Diagram
```mermaid
flowchart TD
    A[Request Arrives] --> B[Locale Resolver Chain]
    B --> C[Query Parameter]
    C --> D[Accept Language Header]
    D --> E[Default Locale]
    B --> F[I18nService]
    F --> G[Translation Files Per Locale]
    F --> H[Localised Response]
```
