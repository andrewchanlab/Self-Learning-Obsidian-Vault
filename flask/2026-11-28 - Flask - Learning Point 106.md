---
title: "2026-11-28 - Flask - Learning Point 106"
tags:
  - learning
  - flask
created: 2026-11-28
---

# Returning Errors That Machines Can Read: Designing a JSON Error Envelope

## English

When a Flask API fails, the default HTML error page is useless to a client that expected JSON. But simply returning `jsonify(error='bad request'), 400` is only half the job — a well-designed error envelope is a contract, and clients will build retry logic, user-facing messages, and logging around it. Getting it right once saves months of confused debugging on both sides of the wire.

A useful envelope separates three things: a stable machine-readable code, a human-readable message, and optional structured details. The code should be a short string your client code can switch on (e.g. `invalid_credentials`, `rate_limited`, `validation_failed`), and it should never change once published. The message is for humans and may be localised or reworded freely. The details field carries field-level errors, retry-after hints, or request IDs. A shape like `{"error": {"code": "validation_failed", "message": "...", "fields": {"email": "..."}}}` is boring and effective; boring is the point.

Flask gives you three natural places to plug this in. First, `@app.errorhandler(HTTPException)` catches every abort() and framework-raised 4xx/5xx, letting you convert them all to JSON in one place. Second, `@app.errorhandler(Exception)` catches programming errors — but be careful: in debug mode Flask re-raises so the debugger can run, and in production you should log the traceback and return a generic 500, never leaking the exception text to the client. Third, `@app.errorhandler(ValidationError)` (or your own exception classes) lets you raise domain errors from deep in your code and translate them at the boundary. This last pattern — raise a typed exception, handle it centrally — keeps validation logic out of view functions.

Two subtleties matter. First, error handlers run inside the request context but *after* the response phase begins; if your handler itself raises, Flask falls back to a plain 500 with no body, which is worse than the original error. Keep handlers tiny and defensive. Second, `after_request` hooks do not run if an unhandled exception escapes — but `teardown_request` does, which is why cleanup and logging belong there, not in `after_request`.

Finally, be consistent about what a successful response looks like too. If success returns `{"data": ...}` and errors return `{"error": ...}`, clients can branch on the presence of a single key. Mixing bare arrays on success with objects on error forces every client to special-case two shapes. The envelope is not bureaucracy; it is the API's grammar, and grammar is what makes clients possible.

## 中文

當 Flask API 失敗時，預設的 HTML 錯誤頁對期待 JSON 的客戶端毫無用處。但單純回傳 `jsonify(error='bad request'), 400` 只做了一半——設計良好的錯誤信封是一份契約，客戶端會圍繞它建立重試邏輯、使用者訊息與日誌。一次做對，就能省下雙方幾個月的困惑除錯。

有用的信封會分開三樣東西：穩定的機器可讀代碼、人類可讀訊息，以及可選的結構化細節。代碼應該是客戶端程式可以 switch 的短字串（例如 `invalid_credentials`、`rate_limited`、`validation_failed`），而且一旦發佈就不應改變。訊息是給人看的，可自由本地化或改寫。細節欄位則攜帶逐欄錯誤、重試提示或請求 ID。形如 `{"error": {"code": "validation_failed", "message": "...", "fields": {"email": "..."}}}` 的結構沉悶但有效；沉悶正是重點。

Flask 有三個自然的接入點。第一，`@app.errorhandler(HTTPException)` 捕捉所有 abort() 及框架拋出的 4xx/5xx，讓你在一個地方全部轉成 JSON。第二，`@app.errorhandler(Exception)` 捕捉程式錯誤——但要小心：在 debug 模式下 Flask 會重新拋出讓除錯器接手，而在正式環境你應該記錄 traceback 並回傳籠統的 500，永不把例外文字洩漏給客戶端。第三，`@app.errorhandler(ValidationError)`（或你自己的例外類別）讓你從程式深處拋出領域錯誤，在邊界統一翻譯。最後這個模式——拋出型別化例外、集中處理——把驗證邏輯擋在 view function 之外。

兩個微妙之處。第一，錯誤處理器在請求情境內執行，但在回應階段開始*之後*；若處理器本身拋出例外，Flask 會退回一個沒有主體的純 500，比原本的錯誤更糟。處理器要短小且防禦性強。第二，若有未處理的例外逃逸，`after_request` 掛鉤不會執行——但 `teardown_request` 會，所以清理與記錄應放在那裡，而非 `after_request`。

最後，對成功回應的形狀也要一致。若成功回傳 `{"data": ...}`、錯誤回傳 `{"error": ...}`，客戶端就能靠單一鍵是否存在來分支。成功時回裸陣列、錯誤時回物件，會逼每個客戶端特別處理兩種形狀。信封不是官僚作風；它是 API 的文法，而文法正是客戶端得以存在的原因。

## Key Takeaway

A stable error envelope with a machine-readable code, human message, and structured details turns every failure into a contract clients can reason about.

## Related Concepts
- HTTPException handling
- API versioning contracts

## Diagram
```mermaid
flowchart TD
    A[Request hits view] --> B{Error raised}
    B -->|abort| C[HTTPException handler]
    B -->|domain error| D[ValidationError handler]
    B -->|crash| E[Exception handler]
    C --> F[Build JSON envelope]
    D --> F
    E --> G[Log traceback]
    G --> F
    F --> H[Return code message details]
```
