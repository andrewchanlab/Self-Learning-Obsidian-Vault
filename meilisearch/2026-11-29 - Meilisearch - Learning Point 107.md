---
title: "2026-11-29 - Meilisearch - Learning Point 107"
tags:
  - learning
  - meilisearch
created: 2026-11-29
---

# The Search Engine's Vocabulary: How Meilisearch Decides What a Word Is

## English

Before Meilisearch can match anything, it has to answer a deceptively hard question: what counts as a word? The process starts with a tokenizer, the component that slices a raw string of characters into discrete terms. Meilisearch's tokenizer splits on whitespace and punctuation by default, but it also knows about separators — characters you can configure through the `separatorTokens` setting — and about non-separator characters that should be glued to words, via `nonSeparatorTokens`. This matters more than it sounds. If your product codes look like `ABC-123`, the default tokenizer treats the hyphen as a boundary and you end up with `ABC` and `123` as separate terms. Tell Meilisearch that `-` is a non-separator and the code stays whole.

After splitting, each token passes through a normalisation stage. Case is folded, so `Rust` and `rust` become the same term. Diacritics are stripped by default, so `café` and `cafe` collide into one entry in the index — convenient for users who cannot type accents, occasionally annoying if you need them distinguished. The result of normalisation is the canonical form that actually gets written into the inverted index. Everything downstream — typo tolerance, prefix matching, ranking — operates on these canonical terms, not on the original text.

Then comes stemming, which is deliberately conservative in Meilisearch. Rather than running a full linguistic stemmer that would collapse `university` and `universe` into a shared root (a classic source of false positives), Meilisearch applies light suffix handling and relies on synonyms and typo tolerance to bridge the gaps. This is a design stance: better to miss a morphological variant than to return irrelevant results. If you need aggressive stemming for a language, the honest answer is usually to enrich your documents or add synonyms rather than fight the tokenizer.

Language matters here too. The tokenizer has language-aware behaviour, and the `localizedAttributes` setting lets you declare that a particular field is written in, say, Japanese or Chinese, which changes how segmentation works because those scripts do not use spaces between words. Getting this wrong is subtle: a field full of Chinese text tokenized as if it were English produces one giant term and search effectively stops working for that field.

The practical lesson is that tokenization is the first place relevance is decided, and it happens before any ranking rule runs. A search that returns nothing is often not a ranking problem at all — it is a vocabulary problem, where the query and the document never produced the same canonical term. When debugging, inspect what the tokenizer would do to your query and your documents before you touch ranking rules.

## 中文

在 Meilisearch 能夠比對任何東西之前，它必須先回答一個看似簡單、實則困難的問題：什麼才算是一個「詞」？整個過程由分詞器（tokenizer）開始，它負責把一串原始字元切開成獨立的詞項（term）。Meilisearch 的分詞器預設以空白與標點作為邊界，但它同時認識「分隔符」（separator）與「非分隔符」（non-separator）這兩類可設定的字元，分別對應 `separatorTokens` 與 `nonSeparatorTokens` 設定。這件事比聽起來重要得多。假如你的產品編號長得像 `ABC-123`，預設分詞器會把連字號當成邊界，於是你得到 `ABC` 和 `123` 兩個獨立詞項；只要告訴 Meilisearch 連字號屬於非分隔符，整個編號就會保持完整。

切分之後，每個詞項會經過正規化（normalisation）階段。大小寫會被折疊，所以 `Rust` 與 `rust` 變成同一個詞項。變音符號（diacritics）預設會被剝除，因此 `café` 與 `cafe` 在索引中會碰撞成同一個條目——對無法輸入重音符號的使用者很方便，但若你確實需要區分兩者，偶爾會造成困擾。正規化的結果就是真正寫入倒排索引（inverted index）的標準形式。下游所有機制——錯字容忍、字首比對、排序——都作用在這些標準詞項上，而不是原始文字。

接著是詞幹還原（stemming），Meilisearch 在此刻意保守。它不會跑完整的語言學詞幹器，把 `university` 與 `universe` 收斂到同一個字根（這是假陽性結果的經典來源），而是隻做輕度的字尾處理，並依賴同義詞與錯字容忍來補足落差。這是一種設計立場：寧可漏掉某個詞形變化，也不要回傳不相關的結果。若你確實需要為某種語言做激進的詞幹還原，誠實的答案通常是豐富你的檔案內容或加入同義詞，而不是跟分詞器硬碰硬。

語言在這裡同樣關鍵。分詞器具備語言感知行為，而 `localizedAttributes` 設定讓你宣告某個欄位是以日文或中文撰寫，這會改變切分方式，因為這些文字系統並不在詞與詞之間使用空白。弄錯這一點非常隱晦：一個滿是中文的欄位若被當成英文來分詞，會產生一個巨大的詞項，該欄位的搜尋基本上就失效了。

實務上的教訓是：分詞是相關性被決定的第一個環節，而且它發生在任何排序規則執行之前。一個回傳空結果的搜尋，往往根本不是排序問題，而是詞彙問題——查詢與檔案從未產生相同的標準詞項。除錯時，先檢視分詞器會如何處理你的查詢與檔案，再去動排序規則。

## Key Takeaway

Tokenization and normalisation decide which terms exist at all, so a search that returns nothing is usually a vocabulary mismatch rather than a ranking failure.

## Related Concepts
- Inverted index construction
- Language-aware segmentation

## Diagram
```mermaid
flowchart TD
    A[Raw text string] --> B[Tokenizer splits on whitespace and punctuation]
    B --> C[Configure separatorTokens and nonSeparatorTokens]
    C --> D[Tokens]
    D --> E[Normalisation case folding and diacritic stripping]
    E --> F[Canonical terms]
    F --> G[Conservative stemming light suffix handling]
    G --> H[Inverted index]
```
