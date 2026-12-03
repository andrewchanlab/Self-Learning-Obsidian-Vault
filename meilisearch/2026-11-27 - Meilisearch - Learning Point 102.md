---
title: "2026-11-27 - Meilisearch - Learning Point 102"
tags:
  - learning
  - meilisearch
created: 2026-11-27
---

# The Crop Marker and Formatting: Making Snippets Safe to Render

## English

Highlighting and cropping are often described as presentation features, but in Meilisearch they are part of the search contract: the engine returns formatted strings with special markers embedded, and it is your job as the application developer to turn those markers into safe HTML. The response includes a _formatted object alongside each hit, containing the same fields but with matched terms wrapped in configurable tags. By default the tags are empty strings, meaning you get the raw text back with no markup at all — a deliberate, safe default that forces you to opt in rather than accidentally shipping unescaped HTML.

You control the markers through two search parameters, highlightPreTag and highlightPostTag, and separately cropStartTag and cropEndTag for the cropping behaviour. Highlighting wraps every occurrence of a matched query term in the field; cropping does something different — it selects a window of the field around the matches and replaces the omitted parts with the crop marker, so that a 5,000-word description becomes a readable 200-character excerpt centred on what the user searched for. The crop length is tunable via the cropLength parameter, and cropMarker lets you choose the ellipsis-like string that stands in for the removed text.

The subtlety that catches people out is escaping. If you set highlightPreTag to a literal <em> and post-tag to </em>, the engine will insert those characters into the formatted string — but it will not escape any HTML that was already present in your document. A product description containing a stray <script> tag, or a user-generated review with angle brackets, will pass through into the formatted output. If you then inject that string into your page with innerHTML or an equivalent, you have created an injection vector through your own search results. The correct pattern is to escape the field content first, or to render the formatted output as text and only interpret your own known-safe tags, or to use a templating layer that escapes by default.

A practical approach many teams adopt is to use unusual marker strings that cannot appear in real content — for example a pair of private-use Unicode characters or a token like __HL_START__ — and then post-process the formatted string with a small, audited function that replaces those markers with real markup after escaping everything else. This keeps the escaping logic in one place and makes it obvious in code review where HTML is being introduced. It also decouples the search configuration from your front-end framework, since the markers are just data.

One more detail worth knowing: cropping and highlighting apply per field, and the _formatted object only includes fields you asked for via the attributesToRetrieve and attributesToHighlight parameters. If you highlight a field you did not retrieve, you will not see it. And because cropping shortens text, a snippet can end mid-word or omit the very context that made the match relevant — so it is worth testing with real documents rather than toy examples, especially for languages without spaces where word boundaries are not obvious to a character-window algorithm.

## 中文

高亮（highlighting）與裁剪（cropping）常被描述為呈現層的功能，但在 Meilisearch 中它們是搜尋契約的一部分：引擎返回的是內嵌了特殊標記的字串，而把它們轉成安全 HTML 是你作為應用程式開發者的責任。回應中每條命中結果旁邊都有一個 _formatted 物件，內含相同欄位，但匹配到的字詞被可設定的標籤包住。預設情況下這些標籤是空字串，也就是你拿回的是完全沒有標記的原始文字——這是刻意而安全的預設，迫使你主動選擇啟用，而不是不小心把未轉義的 HTML 送上線。

你透過兩個搜尋引數控制標記：highlightPreTag 與 highlightPostTag；裁剪則另有 cropStartTag 與 cropEndTag。高亮會把欄位中每一處匹配的查詢詞包起來；裁剪做的則是另一回事——它在匹配位置附近選取一個視窗，並用裁剪標記代替被省略的部分，令一段五千字的描述變成一段以使用者搜尋內容為中心、約二百字的可讀摘錄。裁剪長度可透過 cropLength 引數調整，cropMarker 則讓你選擇代表被移除文字的省略號字串。

最容易令人中招的微妙之處是轉義。如果你把 highlightPreTag 設成字面的 <em>、post-tag 設成 </em>，引擎會把這些字元插進格式化字串中——但它不會轉義你檔案中本來就存在的任何 HTML。一段含有遊離 <script> 標籤的產品描述，或一則帶尖括號的使用者評論，都會原封不動地進入格式化輸出。若你之後用 innerHTML 或等效方式把該字串注入頁面，你就等於透過自己的搜尋結果製造了一個注入途徑。正確做法是先轉義欄位內容，或把格式化輸出當作純文字渲染、只解讀你自己已知安全的標籤，或使用預設會轉義的模板層。

許多團隊採用的實務做法，是使用不可能出現在真實內容中的特殊標記字串——例如一對私人使用區的 Unicode 字元，或像 __HL_START__ 這樣的記號——然後用一個小而經過審查的函式，在轉義其餘一切之後把這些標記換成真正的標記語言。這把轉義邏輯集中在一個地方，也令程式碼審查時一眼看得出哪裡引入了 HTML。它同時把搜尋設定與前端框架解耦，因為標記本身只是資料。

還有一個值得知道的細節：裁剪與高亮是按欄位套用的，而 _formatted 物件只包含你透過 attributesToRetrieve 與 attributesToHighlight 引數要求的欄位。若你高亮了一個沒有檢索的欄位，就不會看到它。另外，由於裁剪會縮短文字，一段摘錄可能在字中間截斷，或略去了令匹配變得相關的那個上下文——所以值得用真實檔案而非玩具例子去測試，尤其是沒有空格的語言，因為字詞邊界對一個按字元開窗的演演算法來說並不顯然。

## Key Takeaway

Meilisearch's formatted output is data, not HTML: markers are configurable and empty by default, and you must escape document content yourself before turning markers into markup.

## Related Concepts
- Highlighting and cropping
- The HTTP contract: status codes and error payloads

## Diagram
```mermaid
flowchart TD
    A[Search Query] --> B[Meilisearch Engine]
    B --> C[Formatted Object]
    C --> D[Highlight Tags]
    C --> E[Crop Tags and Marker]
    D --> F[Formatted String With Markers]
    E --> F
    F --> G[Application Escapes HTML]
    G --> H[Safe Render]
```
