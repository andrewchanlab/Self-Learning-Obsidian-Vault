---
title: "2026-11-23 - Encryption & Decryption - Learning Point 83"
tags:
  - learning
  - encryption
created: 2026-11-23
---

# The Decryption Path Is Where Systems Break: Parsing, Error Handling, and the Cost of Being Helpful

## English

Encryption gets the attention, but decryption is where most real-world failures happen. The encryption side has one job: take a plaintext and a key and produce bytes. The decryption side has many jobs: parse an untrusted blob, look up a key, verify a tag, decide what to do when something is wrong, and hand a result to code that was written assuming the input was well-formed. Every one of those steps is an opportunity for an attacker, because decryption is the one place where attacker-controlled bytes are deliberately fed into your trusted code path.

Consider the parsing step. Before you can decrypt, you must read the header, find the nonce, locate the tag, and know where the ciphertext ends. If the parser is lenient — accepting truncated inputs, ignoring trailing bytes, or trusting a length field — an attacker can craft a blob that parses one way in your code and another way in a downstream system. This class of bug is not a weakness in the cipher; it is a weakness in the glue. The defence is to parse strictly: fixed-size fields, explicit length checks, reject anything that does not match the expected shape exactly, and authenticate the header before using any field in it for anything beyond key lookup.

Error handling is the second trap. A decryptor that says 'bad padding' versus 'bad tag' versus 'wrong key' is being helpful to developers and generous to attackers. Distinguishing error types turns decryption into an oracle: the attacker learns something about the plaintext or the key from the shape of the failure. The safe pattern is a single, uniform failure — 'decryption failed' — returned in constant time, with detailed diagnostics written only to a local log that the attacker cannot observe. This is why padding oracle attacks have been so devastating historically: the error message itself was the leak.

The third trap is what happens after a successful decrypt. The plaintext is now trusted data flowing into the rest of the system, and if that system assumes the plaintext is well-formed, an attacker who can influence the plaintext (for example by encrypting under a key they share with a legitimate party) can inject structure. Deserialisation of attacker-influenced plaintext is a well-known route to remote code execution. The lesson is that decrypted data is untrusted input, not trusted output; it must be validated against a schema just like any other external input.

Putting it together, a robust decryption path looks boring on purpose: strict parsing, one uniform error, constant-time tag comparison, authenticated headers, schema validation on the result, and no branching on secret-dependent data. None of this is glamorous cryptography, but it is where the difference between a system that is encrypted and a system that is secure actually lives. When you review a decryption routine, read it as an attacker would: every branch, every error message, and every assumption about the input is a potential handle.

## 中文

加密吸引眼球，但現實世界的失效大多發生在解密。加密那邊只有一個任務：拿明文和金鑰，產出位元組。解密那邊卻有許多工：解析一段不受信任的資料、尋找金鑰、驗證標籤、決定出錯時怎麼辦，然後把結果交給一段假設輸入格式良好的程式碼。上述每一步都是攻擊者的機會，因為解密正是攻擊者控制的位元組被刻意送入你信任的程式路徑的唯一地方。

先看解析這一步。在解密之前，你必須讀取標頭、找出 nonce、定位標籤、知道密文在哪裡結束。如果解析器寬鬆——接受截斷的輸入、忽略尾隨位元組、或信任長度欄位——攻擊者就可以炮製一段在你的程式碼中解析成一種樣子、在下游系統中解析成另一種樣子的資料。這類錯誤並非密碼的弱點，而是膠水程式的弱點。防禦方法是嚴格解析：固定大小的欄位、明確的長度檢查、任何不符合預期形狀的輸入一律拒絕，並且在把標頭中任何欄位用於金鑰尋找以外的用途之前，先認證整個標頭。

錯誤處理是第二個陷阱。一個會區分「填充錯誤」、「標籤錯誤」、「金鑰錯誤」的解密器，對開發者很貼心，對攻擊者卻很慷慨。區分錯誤型別會把解密變成一個預言機：攻擊者從失敗的形狀中得知明文或金鑰的某些資訊。安全的模式是單一而統一的失敗——「解密失敗」——以固定時間返回，詳細診斷只寫入攻擊者無法觀察的本機日誌。這就是填充預言機攻擊歷來如此具破壞力的原因：錯誤訊息本身就是洩漏。

第三個陷阱是成功解密之後發生的事。明文現在是流入系統其餘部分的受信任資料，而如果該系統假設明文格式良好，一個能影響明文內容的攻擊者（例如用他與合法一方共享的金鑰加密）就可以注入結構。把受攻擊者影響的明文反序列化，是眾所周知的遠端程式碼執行途徑。教訓是：解密後的資料是不受信任的輸入，而非受信任的輸出；它必須像任何其他外部輸入一樣按結構描述驗證。

綜合起來，一條穩健的解密路徑刻意沉悶：嚴格解析、單一錯誤、固定時間的標籤比對、認證標頭、對結果做結構驗證，以及不依賴機密資料分支。這些都不是華麗的密碼學，但「已加密的系統」與「安全的系統」之間的差別，正正在此。當你審查一段解密程式時，像攻擊者那樣去讀：每個分支、每則錯誤訊息、每個關於輸入的假設，都是可能的把手。

## Key Takeaway

Treat the decryption path as attack surface: parse strictly, fail uniformly, compare tags in constant time, and validate the decrypted plaintext like any other untrusted input.

## Related Concepts
- Padding Oracle Attacks
- Constant-Time Thinking

## Diagram
```mermaid
flowchart TD
    A[Untrusted Blob] --> B[Parse Header]
    B --> C[Lookup Key]
    C --> D[Verify Tag]
    D --> E{Valid}
    E -->|yes| F[Return Plaintext]
    E -->|no| G[Uniform Failure]
    G --> H[Local Log Only]
```
