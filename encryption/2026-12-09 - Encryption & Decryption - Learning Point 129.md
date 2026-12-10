---
title: "2026-12-09 - Encryption & Decryption - Learning Point 129"
tags:
  - learning
  - encryption
created: 2026-12-09
---

# The Decryption Oracle Problem, Revisited: Why Chosen-Ciphertext Security Is the Baseline

## English

When cryptographers say a modern cipher must be IND-CCA2 secure (indistinguishable under adaptive chosen-ciphertext attack), they are describing a game: an adversary submits any ciphertext and gets back a plaintext-or-error, then repeats with knowledge gained each round. This is not an exotic scenario. Any system that decrypts data sent by an attacker and then behaves differently depending on whether decryption succeeded is effectively a free decryption oracle. Bleichenbacher's 1998 attack against RSA PKCS#1 v1.5 padding is the canonical example: the attacker sends millions of malformed ciphertexts, observes whether the padding check passed (via a distinguishable error, a timing difference, or a different HTTP response), and uses each yes/no bit to reconstruct the plaintext byte by byte. The same pattern reappears in CBC padding oracles, Lucky Thirteen against TLS, and countless bespoke protocols where the server returns 'invalid' versus 'timeout' versus 'empty response'.

The engineering lesson is that CCA security is not a property of the primitive alone; it is a property of the whole decrypt-and-respond path. AEAD constructions like AES-GCM and ChaCha20-Poly1305 give you CCA security at the algorithm level precisely because the tag is verified before any plaintext is released, and any tampering collapses to a single uniform failure. But if your application code branches on the reason for the tag failure, logs it, or times the response differently, you have built a side channel that the algorithm cannot protect you from. The cipher is doing its job; the surrounding code is leaking.

A concrete discipline: on any decryption failure, treat every failure identically — same status code, same body, same latency profile — and never emit partial plaintext. Do not distinguish 'tag mismatch' from 'wrong key' from 'malformed header' in anything the attacker can observe. If you must log the reason internally, do so after a constant delay or in a separate channel that the attacker cannot probe. This is the 'be boring on failure' rule, and it is why high-assurance libraries return a single opaque error type for all decryption problems.

It also explains why 'encrypt-then-MAC' and AEAD are recommended over 'MAC-then-encrypt': the order determines whether the authenticator is checked before or after the ciphertext is decrypted, which in turn determines whether a padding oracle exists at all. The mathematics of AES is not the weak point; the ordering of checks in your function is. When you read a protocol spec, look for the sentence that says 'verify the MAC before decrypting' — that sentence is the whole security argument.

Finally, remember that the oracle does not have to be a network endpoint. A local API that returns an error code, a CLI that exits with a different status, a test harness that asserts on a message — any of these can leak the same one-bit signal. Threat modeling must include 'who can call my decrypt function and observe the difference between success and failure', because in many real systems the answer is 'more people than I thought'.

## 中文

密碼學家講一個現代密碼必須達到 IND-CCA2 安全（自適應選擇密文攻擊下不可區分）時，其實係描述一場遊戲：攻擊者提交任何密文，拿回明文或錯誤，然後帶住每一輪學到嘅資訊再試。呢個唔係離地嘅場景。任何系統會解密攻擊者送嚟嘅資料，然後根據解密成功與否有唔同行為，實際上就係一個免費嘅解密預言機。Bleichenbacher 喺 1998 年對 RSA PKCS#1 v1.5 padding 嘅攻擊就係經典：攻擊者送幾百萬個畸形密文，觀察 padding 檢查有冇通過（透過可區分嘅錯誤、時間差、或者唔同嘅 HTTP 回應），用每個 yes/no 位元逐個 byte 重建明文。同一個模式喺 CBC padding oracle、針對 TLS 嘅 Lucky Thirteen、同無數自製協議度重複出現——伺服器返回「無效」對「逾時」對「空回應」。

工程上嘅教訓係：CCA 安全唔係單靠 primitive 本身嘅性質，而係整條「解密再回應」路徑嘅性質。AES-GCM 同 ChaCha20-Poly1305 呢類 AEAD 建構喺演算法層面提供 CCA 安全，正正因為 tag 喺任何明文釋出之前已經驗證，任何篡改都塌縮成單一嘅統一失敗。但如果你嘅應用程式碼根據 tag 失敗嘅原因分枝、記錄佢、或者令回應時間唔同，你就起咗一條演算法保護唔到你嘅側信道。密碼本身做緊佢嘅工作；係周圍嘅程式碼喺洩漏。

一個具體紀律：任何解密失敗都要一視同仁——同一個狀態碼、同一個 body、同一個延遲特徵——而且永遠唔好輸出部分明文。唔好喺攻擊者觀察得到嘅任何地方區分「tag 唔夾」、「密鑰錯」、「標頭畸形」。如果你內部真係要記錄原因，喺固定延遲之後或者喺攻擊者探測唔到嘅獨立通道做。呢個就係「失敗時要沉悶」嘅規則，亦係為何高保證度嘅函式庫對所有解密問題都返回單一不透明錯誤型別。

呢點亦解釋咗為何「先加密後 MAC」同 AEAD 比「先 MAC 後加密」更受推薦：次序決定咗驗證器係喺密文被解密之前定之後檢查，從而決定咗究竟有冇 padding oracle。AES 嘅數學唔係弱點；你函式入面檢查嘅次序先係。你讀協議規格時，搵嗰句「解密之前先驗證 MAC」——嗰句就係成個安全論證。

最後要記住，預言機唔一定係網絡端點。一個本地 API 返回錯誤碼、一個 CLI 用唔同 exit status、一個測試框架對訊息做斷言——任何呢啲都可以洩漏同一個一位元訊號。威脅建模必須包括「邊個可以呼叫我嘅解密函式並觀察成功同失敗之間嘅差異」，因為喺好多真實系統入面，答案係「比我想像中多嘅人」。

## Key Takeaway

Chosen-ciphertext security is a property of your entire decrypt-and-respond path, not just the cipher, so every failure must look identical to the outside world.

## Related Concepts
- Chosen-Plaintext and Chosen-Ciphertext Attacks
- Padding Oracle Attacks

## Diagram
```mermaid
flowchart TD
    A[Attacker sends ciphertext] --> B[Server decrypts]
    B --> C{Decryption OK}
    C -->|Yes| D[Return plaintext]
    C -->|No| E[Return error]
    D --> F[Attacker learns yes bit]
    E --> F
    F --> G[Refine next ciphertext]
    G --> A
    E --> H[Leak via timing or message]
```
