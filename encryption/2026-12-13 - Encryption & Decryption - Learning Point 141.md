---
title: "2026-12-13 - Encryption & Decryption - Learning Point 141"
tags:
  - learning
  - encryption
created: 2026-12-13
---

# Key Commitment: Why One Ciphertext Should Decrypt to Exactly One Plaintext

## English

Most people assume that if a ciphertext decrypts successfully under a key, the plaintext that comes out is the one the sender intended. That assumption is called key commitment, and many otherwise sound encryption schemes do not actually provide it. A scheme has key commitment if a ciphertext cannot be validly decrypted under two different keys to two different (but both plausible-looking) plaintexts. In other words, there should be exactly one key that makes a given ciphertext make sense. Without this property, an attacker who controls the ciphertext can craft a single blob that decrypts to an innocuous message under the key you think you are using, and to a completely different message under some other key — and both decryptions pass authentication. This sounds exotic, but it has been demonstrated against real constructions, particularly some AES-GCM variants and certain deterministic schemes, because authentication tags only prove 'this ciphertext was made with this key and this associated data', not 'this ciphertext was made with only this key'.

The classic attack scenario is a multi-recipient or multi-context system. Imagine a storage service that encrypts a file under a customer key, but the same ciphertext blob is also processed by an internal system using a different key. If the scheme lacks key commitment, a malicious uploader can produce one blob that looks like a harmless thumbnail to the internal scanner and a malicious payload to the customer. Both parties decrypt successfully; both see valid authentication; both are fooled. This is sometimes called an 'invisible salamander' attack because the malicious message hides inside an apparently benign one. The lesson is that 'decryption succeeded' is not the same as 'this ciphertext was meant for this key and only this key'.

How do you get key commitment? One simple approach is to include a key identifier or a hash of the key inside the authenticated data, so a ciphertext made under key A fails authentication under key B. Another approach is to derive a commitment value from the key and mix it into the tag computation. Some modern AEAD designs are explicitly built with commitment in mind; others are not, and retrofitting commitment is not always possible without changing the format. If you are designing a protocol where ciphertexts cross trust boundaries — for example, data that is decrypted by more than one party, or by parties who do not fully trust each other — you should check whether your AEAD provides key commitment and, if not, add an explicit key-binding step.

The deeper point is a recurring theme in cryptography: a scheme's security is defined relative to a threat model, and 'confidentiality plus integrity' does not automatically imply every property you might intuitively want. Key commitment is a good example of a property that is easy to overlook because it only matters in multi-key or adversarial-ciphertext settings, which are exactly the settings where real systems live. When you read an AEAD specification, look for the words 'key commitment' or 'robustness'; if they are absent, assume the property is not guaranteed and design accordingly. This is not paranoia — it is the normal standard of care once ciphertexts start moving between parties who do not share a single key.

## 中文

大部分人會假設：只要密文喺某條金鑰下成功解密，出嚟嘅明文就係寄件人原本想送嘅內容。呢個假設叫做「金鑰承諾」（key commitment），而好多聽落好穩陣嘅加密方案其實都唔保證呢一點。所謂金鑰承諾，係指一段密文唔可能喺兩條唔同嘅金鑰下，分別成功解密成兩個唔同（但兩者都似層層）嘅明文。換句話講，應該只有唯一一條金鑰可以令某段密文「講得通」。冇呢個性質嘅話，控制密文嘅攻擊者就可以炮製出一嚿嘢：喺你以為用緊嘅金鑰下解密成一段無害訊息，喺另一條金鑰下就解密成完全唔同嘅訊息——而兩次解密都通過認證。聽落好似好離奇，但呢個現象確實喺真實構造度演示過，尤其係部分 AES-GCM 變體同某啲確定性方案，因為認證標籤只係證明「呢段密文係用呢條金鑰同呢啲關聯資料造出嚟」，而唔係證明「呢段密文只可以用呢一條金鑰造出嚟」。

典型嘅攻擊場景係多收件人或者多情境系統。想像一個儲存服務，用客戶金鑰加密檔案，但同一嚿密文又會俾內部系統用另一條金鑰處理。如果方案冇金鑰承諾，惡意上載者就可以整出一嚿嘢：喺內部掃描器眼中係無害縮圖，喺客戶眼中就係惡意內容。兩邊都成功解密、兩邊都見到有效認證、兩邊都被騙。呢種攻擊有時叫「隱形蠑螈」（invisible salamander），因為惡意訊息藏喺表面無害嘅訊息入面。教訓係：「解密成功」唔等於「呢段密文係為呢條金鑰、而且只為呢條金鑰而設」。

點樣先有金鑰承諾？一個簡單做法係喺認證資料入面加入金鑰識別碼或者金鑰嘅雜湊，咁樣用金鑰 A 造嘅密文喺金鑰 B 下就會認證失敗。另一個做法係由金鑰衍生出一個承諾值，再混入標籤計算。有啲現代 AEAD 設計本身就考慮咗承諾；有啲就冇，而要事後補返承諾，未必可以在唔改格式嘅情況下做到。如果你設計嘅協議會令密文跨越信任邊界——例如資料會俾多過一方解密，或者俾互不信任嘅方解密——你就應該檢查你嘅 AEAD 有冇提供金鑰承諾；如果冇，就要加一個明確嘅金鑰綁定步驟。

更深一層嘅道理，係密碼學一個反覆出現嘅主題：一個方案嘅安全性係相對於某個威脅模型定義嘅，「機密性加完整性」唔會自動蘊含你直覺上想要嘅每一個性質。金鑰承諾正正係一個容易漏咗嘅性質，因為佢只喺多金鑰或者對抗性密文情境下先至重要——而真實系統正正就活喺呢啲情境入面。當你讀 AEAD 規格嘅時候，留意有冇「key commitment」或者「robustness」呢啲字眼；如果冇，就當呢個性質唔受保證，並據此設計。呢個唔係偏執，而係一旦密文開始喺唔共享同一條金鑰嘅各方之間流動，就屬於正常嘅謹慎標準。

## Key Takeaway

Decryption succeeding does not prove a ciphertext was meant for that key alone; if ciphertexts cross trust boundaries, check for key commitment or add explicit key binding.

## Related Concepts
- Authenticated Encryption (AEAD)
- Threat Modeling Before You Encrypt Anything

## Diagram
```mermaid
flowchart TD
    A[Attacker crafts one ciphertext] --> B[Ciphertext sent to storage service]
    B --> C[Decrypt with customer key]
    B --> D[Decrypt with internal scanner key]
    C --> E[Innocuous thumbnail plaintext]
    D --> F[Malicious payload plaintext]
    E --> G[Both pass authentication]
    F --> G
    G --> H[Scheme lacks key commitment]
```
