---
title: "2026-12-06 - HSM - Learning Point 125"
tags:
  - learning
  - hsm
created: 2026-12-06
---

# The HSM as a Cryptographic Compiler: Turning Declarative Intent Into Enforced Machine Behaviour

## English

When you tell an HSM what you want, you rarely write a procedure. You write a declaration: this key may only be used for AES-GCM, only for encrypt and decrypt, never for wrap, and only by a session that has logged in with a specific role. The device then compiles that declaration into a set of internal checks that run on every single operation, before any mathematics happens. This is a genuinely different mental model from ordinary libraries, where a key is just bytes and the caller decides what to do with them. In an HSM, the caller's intent is only a request; the device's compiled policy is the law.

The compilation happens in layers. First, key attributes such as CKA_ENCRYPT, CKA_SIGN, CKA_EXTRACTABLE, and CKA_SENSITIVE (in PKCS#11 terminology) are stored alongside the key object at creation time and generally cannot be changed afterwards. Second, mechanism rules decide which algorithms are legal for that key type and size; asking an RSA key to do AES is refused outright, not because the maths fails but because the capability table says no. Third, session and role state gate the call: a public session can see public objects but cannot touch private ones, and a user session must have logged in successfully. Each layer is a separate gate, and all of them must open for the operation to proceed.

A useful analogy is a compiler with a very strict type system. In a weakly typed language, you can pass a string where a number is expected and find out at runtime. In a strongly typed language, the compiler rejects the program before it runs. The HSM behaves like the second: an illegal combination of key, mechanism, and session is rejected as a structural error, not caught halfway through a computation. This is why developers sometimes see errors that feel pedantic — the device is not being difficult, it is refusing to compile a program it considers ill-typed.

The practical consequence is that policy design becomes a first-class engineering activity. If you create a key with the wrong attributes, you cannot simply patch the attribute later; in most HSMs the only remedy is to generate a new key with correct attributes and migrate. That forces teams to think about intended usage up front, which is uncomfortable but also the point. A key that can only do one thing is a key whose compromise is bounded. The compiler metaphor also explains why some operations succeed on one HSM and fail on another with the same nominal algorithm: the attribute defaults, the mechanism list, and the policy tables differ between vendors and even between firmware versions.

Finally, this framing helps when debugging. When an operation is refused, the useful question is not 'why is the crypto broken?' but 'which gate closed?'. Was the key created without CKA_DECRYPT? Was the mechanism not in the supported list for that key size? Was the session logged in as the wrong role? Reading the error code carefully, and cross-referencing the vendor's mechanism and attribute documentation, is the equivalent of reading a compiler's diagnostics. Treat the HSM as a compiler and its refusals become informative rather than mysterious.

## 中文

當你告訴 HSM 你想做甚麼時，你很少會寫一段程式；你寫的是一份宣告：這條金鑰只可用於 AES-GCM，只可加密與解密，不可用於包裝（wrap），而且只可由以特定角色登入的 session 使用。裝置隨後會把這份宣告「編譯」成一組內部檢查，在每一次操作、在進行任何數學運算之前逐一執行。這與普通密碼學函式庫的心智模型截然不同：在函式庫裡，金鑰只是一串位元組，由呼叫者自行決定怎樣用；在 HSM 裡，呼叫者的意圖只是一項請求，裝置編譯後的政策才是法律。

編譯分層進行。第一層是金鑰屬性，例如 PKCS#11 術語中的 CKA_ENCRYPT、CKA_SIGN、CKA_EXTRACTABLE、CKA_SENSITIVE，它們在金鑰建立時一併寫入金鑰物件，之後一般不可更改。第二層是機制規則，決定某種金鑰型別與長度可以用哪些演演算法；叫一條 RSA 金鑰去做 AES，會被直接拒絕，不是因為數學失敗，而是因為能力表說不行。第三層是 session 與角色狀態：公開 session 可以看到公開物件，但碰不到私有物件；使用者 session 必須先成功登入。每一層都是一道獨立的閘門，全部開啟，操作才會進行。

一個有用的類比是擁有極嚴格型別系統的編譯器。在弱型別語言裡，你可以把字串傳給期望數字的地方，到執行時才發現問題；在強型別語言裡，編譯器在程式執行之前就拒絕它。HSM 就像後者：金鑰、機制、session 的非法組合會被當成結構性錯誤拒絕，而不是在運算中途才出錯。這解釋了為何開發者有時會覺得裝置的錯誤很吹毛求疵——它不是刁難，而是拒絕編譯一份它認為型別不合法的程式。

實際後果是：政策設計變成一等的工程活動。如果你建立金鑰時屬性設錯，通常不能事後補救；在大多數 HSM 裡，唯一辦法是產生一條屬性正確的新金鑰並遷移。這迫使團隊在事前想清楚用途，雖然不舒服，但這正是重點：一條只會做一件事的金鑰，一旦外洩，損害範圍是有界的。編譯器的比喻也解釋了為何同一種名義演演算法，在某一部 HSM 成功、在另一部卻失敗——屬性預設值、機制清單、政策表在不同廠商、甚至不同韌體版本之間都有差異。

最後，這個框架有助除錯。當操作被拒，有用的問題不是「密碼學哪裡壞了」，而是「哪一道閘門關上了」。是金鑰建立時沒有 CKA_DECRYPT？是該金鑰長度不支援這個機制？還是 session 以錯誤角色登入？仔細閱讀錯誤碼，並對照廠商的機制與屬性檔案，就等於閱讀編譯器的診斷訊息。把 HSM 當成編譯器，它的拒絕就由神秘變成有資訊量。

## Key Takeaway

An HSM does not execute your intent; it compiles your declared key attributes and mechanism choices into per-operation gates, and refuses anything that does not type-check.

## Related Concepts
- Key attributes and mechanism policy
- Error codes as compiler diagnostics

## Diagram
```mermaid
flowchart TD
    A[Declarative Intent] --> B[Compile Policy]
    B --> C[Key Attributes]
    B --> D[Mechanism Rules]
    B --> E[Session Role State]
    C --> F[Gate Check]
    D --> F
    E --> F
    F --> G[Enforced Operation]
```
