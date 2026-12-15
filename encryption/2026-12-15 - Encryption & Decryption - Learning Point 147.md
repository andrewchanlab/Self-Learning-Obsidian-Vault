---
title: "2026-12-15 - Encryption & Decryption - Learning Point 147"
tags:
  - learning
  - encryption
created: 2026-12-15
---

# The Key Journal: What a Real Cryptographic System Writes Down

## English

Almost every encryption story you have read stops at the moment the ciphertext is produced. But a production system does not store a bare blob of bytes; it stores a structured record, and understanding that record is one of the most practical skills in applied cryptography. A typical record contains a format version byte, an algorithm identifier, a key identifier pointing into a keyring, one or more nonces, the ciphertext itself, and an authentication tag. Each field exists because some future reader — usually a decryptor written by a different person, possibly years later — needs it to reconstruct the exact parameters used at encryption time. Nothing can be guessed at decryption time, because guessing wrong turns a valid message into an authentication failure or, worse, into garbage that a careless parser accepts.

Think of it like a bank cheque. The amount is the payload, but the cheque also carries a date, an account number, a sort code, and a signature. Nobody considers those fields decorative; remove any one and the cheque is no longer negotiable. A ciphertext record works the same way. The version byte tells the decryptor which rules to follow, the algorithm identifier says which primitive to instantiate, the key identifier says which secret to pull from the keyring, and the nonce is required by modes such as AES-GCM or ChaCha20-Poly1305 because decryption cannot proceed without it. If the nonce is not stored alongside the ciphertext, the message is effectively unrecoverable, even though the key is perfectly intact.

This is why the record format is a contract between two programs, and contracts must be written down and tested. A good format is self-describing: a decryptor should be able to inspect the header and decide whether it can handle this record at all, rather than blindly trying and failing. It should also be extensible, so that when a new algorithm arrives, old records still parse and new ones can be distinguished. Header bytes are usually authenticated — either as associated data in an AEAD scheme or by including them in the MAC computation — because an attacker who can silently rewrite the algorithm identifier can often downgrade you to a weaker primitive or trigger a parser bug.

There is also a subtle asymmetry worth internalising: the encryptor and the decryptor are different programs written at different times by different people with different assumptions. The encryptor knows exactly what it did; the decryptor must infer it from the record alone. Every implicit assumption on the encryptor's side — a hardcoded nonce length, an assumed key size, a fixed associated-data string — becomes a hidden coupling that will break the day someone changes one side and not the other. Encoding those assumptions explicitly in the header costs a few bytes and buys years of interoperability.

Finally, remember that the record is data you must parse, and parsers are attack surface. Length fields that disagree with actual lengths, truncated records, absurdly large declared sizes, and duplicate keys are all classic ingredients of parsing vulnerabilities. A decryptor should validate structure strictly before touching any cryptographic routine, reject anything malformed with a single uniform error, and never leak which specific check failed. The record format, in other words, is not bookkeeping — it is part of the security boundary.

## 中文

大部分加密故事講到密文產生的那一刻就結束了。但真正在生產環境運行的系統，儲存的並不是一堆赤裸的位元組，而是一筆有結構的紀錄；理解這筆紀錄，是應用密碼學中最實用的技能之一。一條典型紀錄包含格式版本位元組、演算法識別碼、指向鑰匙圈的鑰匙識別碼、一個或多個 nonce、密文本身，以及驗證標籤。每一個欄位之所以存在，都是因為未來某個讀取者——通常是另一個人、可能多年後才寫的解密程式——需要它來重建加密當時所用的確切參數。解密時任何東西都不能靠猜，因為猜錯輕則驗證失敗，重則產生垃圾資料，而被粗心的解析器照單全收。

可以把它想成一張銀行支票。金額是載荷，但支票上還有日期、帳號、分行代號和簽名。沒有人會認為這些欄位是多餘的裝飾；少掉任何一項，支票就不能兌現。密文紀錄的道理一樣。版本位元組告訴解密程式該遵循哪一套規則，演算法識別碼說明要實例化哪個密碼原語，鑰匙識別碼指出要從鑰匙圈取出哪一把密鑰，而 nonce 則是 AES-GCM 或 ChaCha20-Poly1305 這類模式解密時不可或缺的參數。如果 nonce 沒有跟密文一起存下來，即使密鑰完好無缺，訊息實際上已經無法還原。

這就是為甚麼紀錄格式是兩個程式之間的契約，而契約必須寫下來並加以測試。好的格式是自描述的：解密程式應該能先檢視標頭，判斷自己究竟能不能處理這筆紀錄，而不是盲目嘗試然後失敗。格式也應該可擴充，將來新演算法出現時，舊紀錄仍能解析，新紀錄也能被區分。標頭位元組通常也要被驗證——要麼當作 AEAD 的關聯資料（associated data），要麼納入 MAC 計算——因為攻擊者若能悄悄改寫演算法識別碼，往往就能把你降級到較弱的原語，或觸發解析器的漏洞。

還有一個值得牢牢記住的微妙不對稱：加密程式與解密程式是兩個不同的程式，由不同的人在不同時間寫成，假設也各不相同。加密程式清楚知道自己做了甚麼；解密程式只能從紀錄本身推斷。加密端每一個隱含的假設——寫死的 nonce 長度、假定的密鑰大小、固定的關聯資料字串——都會變成隱藏的耦合，哪天有人只改了一邊，另一邊就會壞掉。把這些假設明確寫進標頭，只多花幾個位元組，卻能換來多年的互通能力。

最後要記得，紀錄是你必須解析的資料，而解析器本身就是攻擊面。長度欄位與實際長度不符、紀錄被截斷、宣告的大小荒謬地大、重複的鍵，全都是解析漏洞的經典材料。解密程式應該在碰任何密碼學函式之前先嚴格驗證結構，對任何格式錯誤一律回報同一種錯誤，絕不洩漏是哪一項檢查失敗。換句話說，紀錄格式不是行政雜務——它本身就是安全邊界的一部分。

## Key Takeaway

A ciphertext record is a self-describing, authenticated contract between two independently written programs, and treating its header bytes and parser as part of the security boundary is what makes encryption actually usable over time.

## Related Concepts
- Ciphertext record formats and self-describing headers
- Parsing untrusted ciphertext safely

## Diagram
```mermaid
flowchart TD
    A[Plaintext Payload] --> B[Encryption Process]
    B --> C[Version Byte]
    B --> D[Algorithm Identifier]
    B --> E[Key Identifier]
    B --> F[Nonce]
    B --> G[Ciphertext and Tag]
    C --> H[Structured Record]
    D --> H
    E --> H
    F --> H
    G --> H
```
