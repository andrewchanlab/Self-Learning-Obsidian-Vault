---
title: "2026-12-07 - Encryption & Decryption - Learning Point 125"
tags:
  - learning
  - encryption
created: 2026-12-07
---

# The Trust Anchor Is Not the Algorithm: Why the Weakest Link Is Usually the Key's Provenance

## English

Every cryptographic system rests on a small number of assumptions that are not proven by the mathematics itself. The algorithm may be sound, the key length generous, the mode authenticated — and yet the system can be broken because the key came from somewhere untrustworthy. This is the trust anchor problem: the point in the system where you stop asking 'how do I know this is true?' and simply accept it. For TLS, the trust anchor is the set of root certificates shipped with your operating system or browser. For a signed software update, it is the vendor's public key baked into the installer. For an encrypted database, it may be the key management service's own identity. Cryptography cannot bootstrap trust from nothing; it can only extend trust that already exists.

Consider a concrete failure. A service generates encryption keys using a random number generator that was seeded with the current time in seconds. The algorithm is AES-256-GCM, the keys are 256 bits, the nonces are unique — everything looks correct on paper. But an attacker who knows roughly when a key was generated can enumerate a few thousand candidate seeds and derive the same key. The mathematics was never broken; the provenance of the key was. This is not a hypothetical: weak entropy sources have caused real-world key recovery in embedded devices, virtual machines cloned from the same image, and systems that booted identically after a snapshot restore.

A second failure mode is key substitution. If an attacker can replace the public key you use to verify a signature, they can sign anything and you will accept it. Certificate pinning, key transparency logs, and out-of-band fingerprint verification all exist to make substitution detectable. The algorithm did its job perfectly; the question was whether the key you fed it was the right one. This is why 'trust on first use' models are weaker than they sound: the first use is exactly the moment when substitution is easiest.

A third is the human layer. A key can be generated correctly, stored in an HSM, rotated on schedule, and still be compromised because an operator pasted it into a chat window, a backup script logged it, or a CI system printed it in an error trace. The cryptographic boundary ends where the key material leaves its protected store. Every copy of a key — in memory, in a crash dump, in a configuration management database — is a new trust anchor that must be defended or eliminated.

The practical implication is that security reviews should spend less time on 'which cipher?' and more on 'where did this key come from, who has seen it, how is it proven to be the right key, and what happens if it is wrong?' These questions are unglamorous and often unanswered, which is precisely why they are where real systems fail. The algorithm is the part you can read in a textbook; the trust anchor is the part you have to build, operate, and defend.

## 中文

每個密碼系統都依賴少數幾個唔係由數學本身證明嘅假設。演算法可能健全、密鑰長度可能充裕、模式可能經過認證——但系統仍然可以被攻破，因為密鑰嚟自一個唔可信嘅來源。呢個就係信任錨點（trust anchor）問題：系統入面你停止問「我點知呢樣嘢係真？」而直接接受嘅嗰一點。對 TLS 嚟講，信任錨點係隨作業系統或瀏覽器附帶嘅根憑證集合。對簽署嘅軟件更新嚟講，係內嵌喺安裝程式入面嘅廠商公開密鑰。對加密資料庫嚟講，可能係密鑰管理服務自身嘅身份。密碼學唔可以從無到有咁建立信任；佢只能夠延伸已經存在嘅信任。

考慮一個具體失敗。一個服務用一個以當前時間（秒為單位）作為種子嘅隨機數產生器去產生加密密鑰。演算法係 AES-256-GCM，密鑰係 256 位元，nonce 唯一——紙面上一切正確。但係一個大約知道密鑰幾時產生嘅攻擊者，可以枚舉幾千個候選種子並推導出同一把密鑰。數學從來冇被攻破；被攻破嘅係密鑰嘅來源。呢個唔係假設性情況：弱熵源曾經導致嵌入式裝置、由同一映像複製出嚟嘅虛擬機，以及喺快照還原後以相同方式開機嘅系統出現真實世界嘅密鑰復原。

第二種失敗模式係密鑰替換。如果攻擊者可以替換你用嚟驗證簽名嘅公開密鑰，佢就可以簽署任何嘢而你會接受。憑證固定（certificate pinning）、密鑰透明度日誌（key transparency logs）同帶外指紋驗證，全部都係為咗令替換可以被偵測到。演算法完美咁完成咗佢嘅工作；問題係你餵畀佢嘅密鑰係咪正確嗰把。呢個就係為何「首次使用即信任」（trust on first use）模型比佢哋聽落更弱：首次使用正正係替換最容易嘅時刻。

第三種係人為層面。一把密鑰可以正確咁產生、儲存喺 HSM、按時輪換，但仍然被攻陷，因為操作員將佢貼咗入聊天視窗、備份腳本記錄咗佢，或者 CI 系統喺錯誤追蹤入面印咗佢出嚟。密碼學邊界終止於密鑰材料離開佢受保護嘅儲存之處。密鑰嘅每一份副本——喺記憶體、喺崩潰轉儲、喺配置管理資料庫——都係一個新嘅信任錨點，必須被防禦或者消除。

實際含意係：安全審查應該少花時間喺「用邊個密碼？」，多花時間喺「呢把密鑰從邊度嚟、邊個見過佢、點證明佢係正確嗰把、如果佢錯咗會點？」呢啲問題唔吸引眼球，而且經常無人回答，正正因為咁，佢哋就係真實系統失敗嘅地方。演算法係你可以喺教科書讀到嘅部分；信任錨點係你必須建立、運營同防禦嘅部分。

## Key Takeaway

Cryptography cannot create trust from nothing — it can only extend trust that already exists, so the provenance and custody of the key matters more than the choice of algorithm.

## Related Concepts
- Trust Anchor
- Key Provenance

## Diagram
```mermaid
flowchart TD
    A[Algorithm Sound] --> B[Key Provenance]
    C[Key Length Generous] --> B
    D[Mode Authenticated] --> B
    B --> E[Trust Anchor]
    E --> F[Weak Entropy]
    E --> G[Key Substitution]
    F --> H[System Broken]
    G --> H
```
