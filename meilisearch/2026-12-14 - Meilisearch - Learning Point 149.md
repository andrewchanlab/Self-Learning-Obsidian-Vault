---
title: "2026-12-14 - Meilisearch - Learning Point 149"
tags:
  - learning
  - meilisearch
created: 2026-12-14
---

# Searching Numbers and Text in the Same Field: The Numeric Attribute Trap

## English

Meilisearch stores every field in an index, and how a value is treated depends on its JSON type, not on a separate setting. A numeric value such as 42 is converted to a decimal string and indexed as a searchable token, so you can still match it by typing '42'; the difference is that the relational operators >, >=, <, <= and TO only apply to numeric attributes, and only for attributes you have listed in filterableAttributes. Whether a value counts as numeric follows the JSON type of the indexed value in earlier releases; from Meilisearch v1.16 you can also declare the type explicitly in filterableAttributes, for example {"price": "number"}. A value written as a quoted string, "42", is a string and will sort lexicographically, not numerically. A common mistake is storing a price as a string in the source data and assuming Meilisearch will sort or filter it numerically; it will not unless the field is recognised as numeric and the value is a JSON number, not a quoted string. The practical rule is to keep numeric fields as real JSON numbers in your documents, declare them in filterableAttributes, and decide deliberately whether they also belong in searchableAttributes. If you need both a human-readable label and a machine-filterable number, store them as two fields, for example display_price and price, rather than trying to make one field do both jobs. This separation costs a little storage but removes a whole class of confusing bugs where a filter silently returns nothing.

## 中文

Meilisearch 會把每個欄位都放進索引，而一個值怎樣被處理，取決於它的 JSON 型別，而不是某個額外設定。像 42 這樣的數值會被轉成十進位字串並當成可搜尋的詞元（token）索引，你打「42」仍然匹配得到；差別在於關係運算子 >、>=、<、<= 與 TO 只適用於數值屬性，而且只對你列入 filterableAttributes 的屬性有效。值是否算數值，在較早版本取決於索引值嘅 JSON 型別；由 Meilisearch v1.16 起，你亦可以喺 filterableAttributes 直接宣告型別，例如 {"price": "number"}。若值寫成加了引號的字串 "42"，它就是字串，會按字典序而非數值排序。常見的錯誤是把價格以字串形式存在來源資料裡，然後以為 Meilisearch 會用數值方式排序或過濾；除非欄位被辨識為數值、而且值是 JSON 數字而不是加了引號的字串，否則它不會這樣做。實務上的原則是：文件裡的數值欄位就用真正的 JSON 數字，把它放進 filterableAttributes，然後刻意決定它是否也該出現在 searchableAttributes 裡。如果你同時需要人看得懂的標籤和機器可過濾的數字，就存成兩個欄位，例如 display_price 和 price，不要試圖叫同一個欄位做兩份工。這樣分開會多花一點儲存空間，但能消除一整類「過濾器默默回傳零筆結果」的混亂 bug。

## Key Takeaway

Keep numbers as real JSON numbers, declare them filterable, and split display text from filter values instead of forcing one field to be both.

## Related Concepts
- filterableAttributes
- JSON number vs string coercion

## Diagram
```mermaid
flowchart TD
    A[Source document field] --> B{JSON number}
    B -->|no| C[Indexed as text]
    B -->|yes| D{In filterableAttributes}
    D -->|no| E[Text token search only]
    D -->|yes| F[Numeric range filters]
    C --> G[Range filter silently fails]
    F --> H[Store display and numeric fields separately]
    E --> H
    G --> H
```
