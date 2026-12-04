---
title: "2026-12-05 - Flask - Learning Point 123"
tags:
  - learning
  - flask
created: 2026-12-05
---

# Sending JSON Without Tripping Over Datetimes, Decimals, and Custom Objects

## English

jsonify is one of the few Flask helpers that feels like magic, and that is exactly why it bites people. Under the hood it is thin: it calls Flask's JSON provider (a JSONProvider instance, configurable via app.json) to serialise the object, then builds a Response with mimetype application/json. The default provider is essentially Python's json module with a handful of Flask-specific tweaks. It serialises date and datetime objects to RFC 822-style strings (the HTTP date format), it renders Decimal and UUID as plain strings, it expands dataclasses via dataclasses.asdict, it calls the __html__ method on objects like Markup, and it sorts keys by default. Anything the provider still cannot handle — an arbitrary class instance, a set, raw bytes — raises a TypeError and produces a 500, usually at the worst possible moment.

The first practical trap is numeric types, and it is worth being precise about where the boundary sits. Plain json.dumps(Decimal('19.99')) does raise a TypeError, because Python's json module does not know about Decimal — but Flask's default provider sits one layer above that and converts a Decimal to the string '19.99' for you. So the failure mode is not an exception; it is quieter and arguably worse: the number leaves your API as text without ever announcing that it did, and a client that expects a JSON number receives a string instead. Converting to float instead works but quietly loses exactness — 0.1 + 0.2 territory — which is unacceptable for currency. The robust answer is to serialise money as an explicit string ('19.99') and let the client parse it, or as integer minor units (1999 cents) with a documented scale, and to document the choice in your API contract. Both are boring, both are correct, and both beat a float that occasionally shows 19.989999999999998.

The second trap is datetimes and timezones. Flask's default provider will serialise a datetime, but the format it produces is not ISO 8601 — it is the HTTP date format, which is fine for headers but awkward for API consumers who expect ISO strings. Many projects therefore install a custom JSON provider that emits ISO 8601 with an explicit offset (or always UTC with a Z suffix). The rule that prevents most bugs: store and transmit UTC, always include an offset or Z, and let the client localise. A naive datetime with no offset is a bug waiting to be filed.

The third trap is the shape of the response. jsonify({'data': ...}) returns a dict at the top level; some clients and some API conventions expect an object envelope with a 'data' key, some expect a bare array. Pick one and stick to it across every endpoint, including errors. Consistency matters more than which convention you choose, because a client that has to special-case one endpoint is a client that will break when someone adds another. This is also why returning a bare list from a view is a mild smell: it works, but it leaves you nowhere to add pagination metadata later without a breaking change.

Finally, remember that jsonify is a convenience, not a contract enforcer. It will happily serialise whatever you hand it (subject to the provider), including internal fields you did not mean to expose — password hashes, internal ids, soft-delete flags. The safe habit is to build an explicit dict in the view (or a small to_dict method on your model) rather than serialising an ORM object wholesale. That one extra step is the difference between an API that leaks and one that does not.

## 中文

jsonify 是 Flask 少數感覺像魔法的輔助函式之一，而這正是它會咬人的原因。底層其實很薄：它呼叫 Flask 的 JSON provider（一個 JSONProvider 實例，可透過 app.json 設定）來序列化物件，然後建立一個 mimetype 為 application/json 的 Response。預設 provider 基本上就是 Python 的 json 模組加上幾個 Flask 專屬調整：它能把 date 與 datetime 物件序列化成 RFC 822 風格的字符串（HTTP 日期格式），把 Decimal 與 UUID 轉成純字符串，用 dataclasses.asdict 展開 dataclass，對 Markup 這類物件呼叫其 __html__ 方法，並且預設會排序鍵。provider 仍然處理不了的東西——任意類別實例、set、原始 bytes——才會拋出 TypeError 並產生 500，而且通常在最糟的時機發生。

第一個實務陷阱是數值型別，而這裡值得精確說明邊界在哪裡。單純的 json.dumps(Decimal('19.99')) 確實會拋 TypeError，因為 Python 的 json 模組不認識 Decimal——但 Flask 的預設 provider 在上一層，已經會替你把 Decimal 轉成字符串 '19.99'。所以失敗模式其實不是例外，而是更安靜、甚至更糟：數字以文字形式離開你的 API，卻從未宣告自己是文字，預期收到 JSON number 的客戶端反而收到字符串。若改成轉成 float 雖然可行，但會悄悄失去精確度——就是 0.1 + 0.2 那類問題——對貨幣而言不可接受。穩健的做法是把金額明確序列化成字串（'19.99'）讓客戶端自行解析，或序列化成整數最小單位（1999 分）並明文記載刻度，同時把這個約定寫進 API 契約。兩者都很無聊，兩者都正確，兩者都勝過偶爾顯示 19.989999999999998 的 float。

第二個陷阱是 datetime 與時區。Flask 的預設 provider 會序列化 datetime，但產生的格式不是 ISO 8601——而是 HTTP 日期格式，對 header 而言沒問題，但對期待 ISO 字串的 API 消費者就很彆扭。因此許多專案會安裝自訂 JSON provider，輸出帶明確 offset 的 ISO 8601（或一律 UTC 加 Z 後綴）。能擋掉大多數 bug 的規則：儲存與傳輸一律 UTC、永遠附上 offset 或 Z、讓客戶端自行本地化。一個沒有 offset 的 naive datetime 就是等著被回報的 bug。

第三個陷阱是回應的形狀。jsonify({'data': ...}) 回傳頂層是 dict；有些客戶端與 API 慣例期待帶 'data' 鍵的物件信封，有些期待裸陣列。挑一個，並在每個端點（包括錯誤）貫徹到底。一致性比選哪個慣例更重要，因為一個需要對某端點特例處理的客戶端，就是會在別人新增端點時壞掉的客戶端。這也是為何從 view 回傳裸 list 略帶異味：它能跑，但日後想加分頁 metadata 時，你已無處可放而不造成破壞性變更。

最後，記住 jsonify 是便利工具，不是契約執行者。它會樂意序列化你交給它的任何東西（受 provider 限制），包括你無意曝露的內部欄位——密碼雜湊、內部 id、soft-delete 旗標。安全的習慣是在 view 裡明確建構 dict（或在 model 上寫個小 to_dict），而不是把 ORM 物件整個序列化。這一步之差，就是會洩漏的 API 與不會洩漏的 API 之間的差別。

## Key Takeaway

jsonify is a thin wrapper over a configurable JSON provider — the pitfalls are Decimal, datetime formats, response shape consistency, and accidentally serialising internal fields.

## Related Concepts
- JSON APIs Without Extensions: jsonify, Content Negotiation, and Error Envelopes
- Serialization Boundaries: What Leaves Your App and How It Is Encoded

## Diagram
```mermaid
flowchart TD
    A[View returns object] --> B[jsonify called]
    B --> C[JSONProvider serialises]
    C --> D{Type supported}
    D -->|yes| E[Build Response]
    D -->|no| F[TypeError]
    F --> G[500 Error]
    E --> H[application json output]
```
