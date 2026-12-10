---
title: "2026-12-06 - Flutter - Learning Point 121"
tags:
  - learning
  - flutter
created: 2026-12-06
---

# Localization Beyond Strings: Plurals, Genders, and the Intl MessageFormat

## English

Most tutorials treat localization as 'swap the string table,' but real localization is a grammar problem. English has two plural forms: 'one apple' and 'three apples.' Polish has four: one, few, many, and other, with rules based on the last digit. Arabic has six. If you write `count == 1 ? 'apple' : 'apples'` you have just shipped a bug to most of the world. Flutter's `intl` package solves this with ICU MessageFormat, a syntax where the message itself encodes the rules: `{count, plural, =0{no apples} =1{one apple} other{{count} apples}}`. The generated code picks the right branch using the locale's plural rules, which are compiled into the package.

Genders work the same way: `{gender, select, female{She} male{He} other{They}} replied` lets translators supply the right pronoun per language, and some languages need more categories than English. Number and date formatting is the third pillar. `NumberFormat.currency(locale: 'de_DE')` writes `1.234,56 €` where `en_US` writes `$1,234.56`—same number, different separators, different symbol position. `DateFormat.yMMMMd(locale: 'ja')` gives `2024年1月15日`. Hard-coding `'$' + price.toStringAsFixed(2)` is wrong in most of the world, and users notice.

The tricky part is that translators need to see the message in context. A string like `'Delete'` could mean a button, a confirmation title, or a verb in a sentence, and each may translate differently. That is why the ARB (Application Resource Bundle) format supports `description` and `placeholders` metadata alongside each message. Good practice is to write descriptions for every non-obvious string, even if it feels redundant in English.

Finally, layout must survive translation. German words are long ('Einstellungen' vs 'Settings'), Finnish compounds aggressively, and right-to-left languages like Arabic and Hebrew need mirrored layouts. Flutter's `Directionality` widget handles the mirroring automatically for widgets that respect it, but hard-coded `EdgeInsets.only(left: 16)` will not flip—use `EdgeInsetsDirectional.only(start: 16)` instead. Test with pseudo-localization (a fake locale that lengthens strings and adds accented characters) to catch overflow before real translators see your app.

## 中文

大部分教學都把本地化當成「換掉字串表」，但真正的本地化其實是文法問題。英文有兩種複數形式：「one apple」和「three apples」。波蘭文有四種：one、few、many、other，規則取決於末位數字。阿拉伯文有六種。如果你寫 `count == 1 ? 'apple' : 'apples'`，你剛剛對世界上大部分地區發布了一個 bug。Flutter 的 `intl` 套件用 ICU MessageFormat 解決這個問題，這是一種語法，訊息本身編碼了規則：`{count, plural, =0{no apples} =1{one apple} other{{count} apples}}`。產生出來的程式碼會依該語言的複數規則挑選分支，而那些規則已編譯進套件裡。

性別同理：`{gender, select, female{She} male{He} other{They}} replied` 讓譯者為每種語言提供正確的代名詞，而某些語言需要的類別比英文更多。數字與日期格式化是第三根支柱。`NumberFormat.currency(locale: 'de_DE')` 寫出 `1.234,56 €`，而 `en_US` 寫出 `$1,234.56`——同一個數字，不同分隔符、不同符號位置。`DateFormat.yMMMMd(locale: 'ja')` 給出 `2024年1月15日`。硬編碼 `'$' + price.toStringAsFixed(2)` 在世界大部分地區都是錯的，使用者會注意到。

棘手之處在於譯者需要看到訊息的情境。像 `'Delete'` 這樣的字串可能是按鈕、確認標題，或句子裡的動詞，每個的翻譯都可能不同。這就是為什麼 ARB（Application Resource Bundle）格式支援在每則訊息旁附上 `description` 和 `placeholders` 中繼資料。好習慣是為每個不明顯的字串寫描述，即使英文裡看起來多餘。

最後，版面必須能撐過翻譯。德文單字很長（「Einstellungen」對比「Settings」），芬蘭文愛複合，而像阿拉伯文和希伯來文這種由右至左的語言需要鏡像版面。Flutter 的 `Directionality` widget 會為尊重它的 widget 自動處理鏡像，但硬編碼的 `EdgeInsets.only(left: 16)` 不會翻轉——請改用 `EdgeInsetsDirectional.only(start: 16)`。用偽本地化（一種假語言，把字串拉長並加上重音符號）測試，就能在真正的譯者看到你的 app 之前抓到溢位。

## Key Takeaway

Localization is grammar, not string-swapping: ICU MessageFormat handles plurals and genders, and directional padding keeps layouts from breaking in RTL languages.

## Related Concepts
- Internationalization in Practice: ARB Files, the Generated API, and Right-to-Left Layout
- Fonts, Text Shaping, and Why Text Is Harder Than It Looks

## Diagram
```mermaid
flowchart TD
    A[Message in ARB with ICU syntax] --> B[Intl MessageFormat parses]
    B --> C{Placeholder type}
    C --> D[Plural rules per locale]
    C --> E[Select gender branches]
    C --> F[Number and date formats]
    D --> G[Locale rules compiled in intl]
    E --> G
    F --> G
    G --> H[Correct localized output]
```
