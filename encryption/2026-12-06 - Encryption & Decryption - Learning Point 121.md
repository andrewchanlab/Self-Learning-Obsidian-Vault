---
title: "2026-12-06 - Encryption & Decryption - Learning Point 121"
tags:
  - learning
  - encryption
created: 2026-12-06
---

# Decryption as a Trust Boundary: Why the Output Is More Dangerous Than the Input

## English

Most people picture decryption as the safe end of the pipeline: the ciphertext is scary and unreadable, the plaintext is the good stuff you were protecting. In practice the opposite is often true. Ciphertext is inert — random bytes that nothing will interpret. Plaintext is active: it gets parsed by a JSON decoder, rendered by a browser, executed by a shell, inserted into a SQL query, or deserialized into objects. The moment you decrypt, you hand raw data to code that assumes it is well-formed and possibly trustworthy, and that handoff is where many real-world vulnerabilities live.

Consider a classic pattern: an application encrypts a session token containing a user ID and a role, then decrypts it on each request. If the encryption is authenticated, an attacker cannot forge a token. But suppose the decrypted JSON is parsed with a library that has prototype-pollution issues, or the token value is later interpolated into a log line without escaping, or the role string is compared case-insensitively in one place and case-sensitively in another. The cipher did its job perfectly; the danger came from treating decrypted bytes as if they were validated input. Decryption is not a substitute for input validation — it is an input source like any other, except it arrives with an implicit air of legitimacy because it was 'inside our encryption'.

This is why security engineers talk about a trust boundary at the decryption point. On one side, ciphertext is opaque and can be handled defensively: check the length, check the version byte, verify the tag, reject early. On the other side, plaintext is structured data that must be treated as untrusted until it passes the same checks you would apply to anything arriving from the network. A well-built system re-validates decrypted fields — type, range, length, allowed values — even though it 'knows' what it put there. The reason is that the thing that encrypted the data may not be the thing that is decrypting it: keys get shared between services, data gets migrated, backups get restored, and a bug in one writer can poison a shared store.

There is a second hazard: the plaintext may be sensitive in ways the ciphertext was not. A decrypted credit card number, a medical record, or a private key sitting in a string variable can leak through logs, crash dumps, heap snapshots, error trackers, and debugging tools. Encrypted data can be copied freely; decrypted data must be handled with care, ideally held in memory for the shortest possible time and never written to disk or telemetry. This is why some designs keep secrets in dedicated buffers, zero them after use, and forbid logging entire objects that might contain decrypted fields.

Finally, think about who else is on the plaintext side. If decryption happens on a shared server, the plaintext is visible to anyone with process-level access, to the operating system's swap file, and to any monitoring agent running in the same container. Encryption at rest protects data when it is not in use; the moment you decrypt, you are back to relying on access control, isolation, and operational hygiene. The ciphertext was never the weak point — the code that consumes the plaintext is.

## 中文

大部分人會想像解密係成條管道最安全嘅一端：密文好可怕、睇唔明，明文就係你一直保護嘅好嘢。但實際上往往啱啱相反。密文係惰性嘅——一堆隨機位元組，冇嘢會去解讀佢。明文就係活躍嘅：佢會被 JSON 解析器解析、被瀏覽器渲染、被 shell 執行、被塞入 SQL 查詢，或者被反序列化成物件。你一解密，就等於將原始資料交畀一啲假設佢格式正確、甚至可能可信嘅程式碼，而呢個交接點就係好多真實世界漏洞嘅溫床。

想像一個經典模式：應用程式將一個包含使用者 ID 同角色嘅 session token 加密，然後每次請求都解密佢。如果加密有認證，攻擊者就冇辦法偽造 token。但假設解密出嚟嘅 JSON 用咗一個有 prototype pollution 問題嘅函式庫去解析，或者個 token 值之後被直接插去 log 而冇轉義，又或者角色字串喺一個地方用大小寫不敏感比較、喺另一個地方用大小寫敏感比較。密碼演算法完美咁完成咗佢嘅工作；危險嚟自將解密出嚟嘅位元組當成已驗證嘅輸入。解密唔係輸入驗證嘅替代品——佢係一個同其他輸入來源一樣嘅輸入來源，只不過佢帶住一種「喺我哋加密入面」嘅隱含合法性光環。

所以安全工程師會講解密點有一個信任邊界（trust boundary）。一邊係密文，唔透明，可以用防禦性方式處理：檢查長度、檢查版本位元組、驗證標籤、及早拒絕。另一邊係明文，係有結構嘅資料，必須當成不可信，直到佢透過你對任何網路輸入都會做嘅檢查為止。設計良好嘅系統會重新驗證解密出嚟嘅欄位——型別、範圍、長度、允許值——即使佢「知道」自己當初放咗乜嘢入去。原因係：加密嗰件嘢未必就係解密嗰件嘢：鎖匙會喺服務之間共用、資料會遷移、備份會還原，而其中一個寫入端嘅 bug 可以汙染一個共用儲存。

仲有第二個風險：明文可能比密文敏感得多。一個解密出嚟嘅信用卡號碼、醫療紀錄或者私鑰，坐喺一個字串變數入面，可以透過 log、crash dump、heap snapshot、錯誤追蹤工具同除錯工具洩漏出去。密文可以隨便複製；明文就必須小心處理，最好喺記憶體入面只停留最短時間，永遠唔寫落磁碟或者遙測系統。呢個就係點解有啲設計會將秘密放喺專用緩衝區、用完即刻清零，並且禁止記錄可能包含解密欄位嘅整個物件。

最後，想一想明文嗰邊仲有邊個。如果解密喺一部共用伺服器上面發生，明文就會被任何有行程級別存取權嘅人睇到、被作業系統嘅 swap 檔睇到、被同一個容器入面執行嘅任何監控代理睇到。靜態加密保護嘅係資料閒置嗰陣；你一解密，就又返到要靠存取控制、隔離同營運衛生。密文從來都唔係弱點——消費明文嗰段程式碼先係。

## Key Takeaway

Ciphertext is inert but plaintext is active — decryption creates a trust boundary where decrypted bytes must be re-validated and handled as carefully as any untrusted input.

## Related Concepts
- Threat Modeling
- Input Validation

## Diagram
```mermaid
flowchart TD
    A[Ciphertext Untrusted Opaque] --> B[Check Length]
    B --> C[Check Version]
    C --> D[Verify Tag]
    D --> E[Decryption Trust Boundary]
    E --> F[Plaintext Structured Active]
    F --> G[Revalidate Fields]
    G --> H[Safe Downstream Use]
```
