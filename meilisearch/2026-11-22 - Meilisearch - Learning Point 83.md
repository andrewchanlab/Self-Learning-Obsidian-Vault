---
title: "2026-11-22 - Meilisearch - Learning Point 83"
tags:
  - learning
  - meilisearch
created: 2026-11-22
---

# Searching Across Multiple Languages in One Index

## English

Meilisearch does not require you to declare a language for an index. Instead, it applies a language-aware tokenizer (Charabia) that detects the script and language of each segment and segments it accordingly, and it layers on two further settings: stop words and separators. This means a single index can happily hold English, French, Japanese and Arabic documents side by side, and a query in any of those scripts will still find matches. The engine's default tokenizer handles scripts that do not use spaces with dedicated dictionary-based segmenters: Chinese and Japanese are segmented with dictionary segmenters, and Thai with a Thai dictionary, so the result is linguistically informed rather than a naive split at character boundaries. For Latin-script languages the results are usually excellent out of the box; for CJK the quality depends on the dictionaries, and pre-segmenting your own text is still a reasonable option if you need finer control.

The practical consequence is that you should think carefully before splitting a multilingual catalogue into one index per language. Separate indexes give you cleaner stop-word lists and tighter relevance, but they multiply your operational surface: more settings to keep in sync, more tasks in the queue, more places for a schema drift to hide. A single index with a `language` field lets you filter by locale at query time (`filter=language = "fr"`) while keeping one set of ranking rules. The trade-off is that stop words are global per index, so an English stop-word list will quietly suppress common French words if you are not careful.

Diacritics and normalisation are the other multilingual trap. Meilisearch strips accents during normalisation, so `cafe` matches `café` and `uber` matches `über`. That is usually what you want for search recall, but it can be wrong for languages where the accent carries meaning, such as distinguishing `pêche` (peach) from `péché` (sin) in French. You cannot disable this per field, so if accent-sensitivity matters you need to encode it in the document itself, for example by storing a normalised and an exact form and letting the user choose which field to search.

Right-to-left scripts and mixed-direction text are handled at the storage level without special configuration, because Meilisearch stores strings as UTF-8 and does not care about display direction. What it does care about is the `searchableAttributes` order: putting a title field before a body field is a relevance signal regardless of language, so a multilingual index should still order fields by importance rather than by locale. Test with real queries in each language you support, because tokenizer behaviour on edge cases (hyphenated compounds, apostrophes in French, particles in Japanese) is where surprises live.

Finally, remember that language handling is a relevance concern, not a correctness one. A search for `restaurant` will still return French documents containing `restaurant` even if the stop-word list is English, because the token is not a stop word and the tokenizer splits it identically. The failures you will actually notice are subtler: a stop word that is meaningful in one language suppressing results in another, or a compound word in German not matching its parts. Measure with real queries per locale before deciding whether one index or many is right for you.

## 中文

Meilisearch 不需要你為索引宣告語言。它採用與語言無關的分詞器，按 Unicode 詞邊界切分文字，再透過兩個設定疊加各語言行為：停用詞（stop words）與分隔符（separators）。這意味著同一個索引可以同時存放英文、法文、日文與阿拉伯文文件，而任何一種文字的查詢仍然找得到匹配。引擎的預設分詞器對不以空格分詞的文字（中文、日文、泰文）會按字元邊界切分，這是合理的後備方案，但語言學上並不完美。對拉丁字母語言，開箱結果通常極佳；對中日韓文字，你可能想自行預先分詞，或依賴預設的字元級切分並接受稍多雜訊的匹配。

實務上的後果是：把多語言目錄拆成每語言一個索引之前，要三思。獨立索引給你更乾淨的停用詞表與更精準的相關性，但會倍增營運面：更多設定要同步、更多任務排在佇列、更多地方可能藏有結構漂移。單一索引加上 `language` 欄位，讓你查詢時按地區過濾（`filter=language = "fr"`），同時保留一套排序規則。代價是停用詞在索引層級是全域的，所以一份英文停用詞表若不小心，會悄悄壓掉常見的法文字。

變音符號與正規化是另一個多語言陷阱。Meilisearch 在正規化時會去除重音符號，所以 `cafe` 匹配 `café`、`uber` 匹配 `über`。這對召回率通常正是你要的，但對重音帶語意的語言可能出錯，例如法文要區分 `pêche`（桃）與 `péché`（罪）。你無法按欄位關閉此行為，所以若重音敏感度重要，就要在文件本身編碼，例如同時儲存正規化形式與精確形式，讓使用者選擇搜尋哪個欄位。

右至左文字與混向文字在儲存層面無需特別設定，因為 Meilisearch 以 UTF-8 儲存字串，不理會顯示方向。它在意的是 `searchableAttributes` 的順序：把標題欄位排在正文之前，無論哪種語言都是相關性訊號，所以多語言索引仍應按重要性而非按地區排列欄位。要用你支援的每種語言的真實查詢測試，因為分詞器在邊緣情況（連字複合詞、法文撇號、日文助詞）的行為正是驚喜所在。

最後，記住語言處理是相關性問題，不是正確性問題。搜尋 `restaurant` 仍會回傳含 `restaurant` 的法文文件，即使停用詞表是英文，因為該詞不是停用詞，分詞器切分方式相同。你真正會注意到的失敗更細微：某語言的停用詞壓掉了另一語言的結果，或德文複合詞無法匹配其組成部分。在決定一索引或多索引之前，用每個地區的真實查詢量度。

## Key Takeaway

Meilisearch's tokenizer is language-aware rather than language-agnostic, so multilingual search is a relevance-tuning problem — stop words, field order, and accent normalisation — on top of automatic per-language segmentation.

## Related Concepts
- Character Normalization, Diacritic Stripping, and Why Accents and Case Vanish
- Stop Words and Separators: The Tokenisation Knobs You Rarely Touch

## Diagram
```mermaid
flowchart TD
    A[Document text] --> B[Language aware tokenizer]
    B --> C[Unicode word boundaries]
    C --> D[Per language settings]
    D --> E[Stop words]
    D --> F[Separators]
    E --> G[Single multilingual index]
    F --> G
    G --> H[Filter by language]
```
