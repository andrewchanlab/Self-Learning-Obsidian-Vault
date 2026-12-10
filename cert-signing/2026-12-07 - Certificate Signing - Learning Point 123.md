---
title: "2026-12-07 - Certificate Signing - Learning Point 123"
tags:
  - learning
  - cert-signing
created: 2026-12-07
---

# What a Signature Protects and What It Leaves Exposed: Anatomy of a Signed Certificate

## English

A certificate signature is often described as a 'seal', but that metaphor is misleading. The signature is computed over a specific byte range called the TBS (to-be-signed) portion, which includes the subject name, public key, validity dates, extensions, and serial number, but excludes the signature field itself and the outer ASN.1 wrapper. Everything inside the TBS is protected: flip a single bit in the subject name and the signature will fail to verify. Everything outside it, such as how the certificate is encoded in PEM versus DER, or which file it is stored in, is not protected at all. This boundary matters when you are debugging: if a certificate verifies but behaves strangely, the problem is almost certainly in the semantic meaning of fields, not in the bytes.

Consider what the signature does NOT cover. It does not cover the private key — the CA never sees it, and the certificate only carries the matching public key. It does not cover the server's configuration, the TLS versions it offers, the ciphers it accepts, or the HTTP responses it returns. It does not cover whether the certificate is currently being served correctly, whether the chain sent alongside it is complete, or whether the server is even the machine the certificate names. A perfect signature on a certificate for www.example.com says nothing about whether the box answering your connection is actually www.example.com, only that a trusted party once asserted a binding between that name and that public key.

Even within the TBS, the protection is narrower than people assume. The signature proves the CA put its key behind these exact bytes; it does not prove the CA checked anything in particular beyond what its policies required. A DV certificate and an EV certificate can carry identical signature algorithms and equally valid signatures, but the amount of verification behind them differs enormously. The signature is a statement of authorship, not a statement of diligence. Two certificates signed by the same CA with the same key tell you nothing about which one the CA verified more carefully.

The practical consequence is that 'the signature verifies' is the beginning of trust evaluation, not the end. A verifier must still check the validity window, the hostname against SAN entries, the key usage and extended key usage extensions, the chain up to a trusted root, revocation status, and any policy constraints. Each of those checks is a separate decision, and each can fail independently of the signature. When you see a browser warning, read it carefully: 'certificate is not trusted' usually means the chain does not reach a trusted root, while 'certificate has expired' means the clock check failed, and neither of those is a signature failure at all.

A useful mental model: the signature is a wax seal on an envelope, and the TBS is the letter inside. The seal proves who closed the envelope and that the letter has not been swapped since. It says nothing about whether the letter is truthful, whether the recipient should believe it, whether the address on the outside is correct, or whether the letter is still relevant today. Reading the letter is your job as the verifier, and the seal only guarantees that nobody else wrote it after the CA did.

## 中文

憑證簽章經常被形容為「封印」，但這個比喻其實會誤導人。簽章是對一段特定的位元組範圍（稱為 TBS，to-be-signed，待簽章部分）計算出來的，這段範圍包括主體名稱、公鑰、有效期限、擴充欄位與序號，但不包括簽章欄位本身，也不包括外層的 ASN.1 包裝。TBS 裡面的任何東西都受保護：只要在主體名稱裡翻轉一個位元，簽章驗證就會失敗。TBS 外面的東西，例如憑證是用 PEM 還是 DER 編碼、存在哪個檔案裡，則完全不受保護。這條界線在除錯時很重要：如果憑證驗證透過但行為怪異，問題幾乎肯定出在欄位的語意，而不是位元組本身。

想想簽章「不」涵蓋什麼。它不涵蓋私鑰——CA 從未見過私鑰，憑證只攜帶對應的公鑰。它不涵蓋伺服器的設定、支援的 TLS 版本、接受的加密套件，或它回傳的 HTTP 回應。它不涵蓋憑證目前是否被正確地送出、隨附的憑證鏈是否完整，或伺服器是否真的是憑證所命名的那臺機器。一張 www.example.com 的憑證上有完美的簽章，只表示某個受信任方曾經斷言那個名稱與那把公鑰之間有繫結關係，並不表示回應你連線的那臺機器真的是 www.example.com。

即使在 TBS 內部，保護範圍也比人們以為的窄。簽章證明 CA 用自己的金鑰為這些確切的位元組背書；它不證明 CA 除了自身政策要求之外還查核了什麼。DV 憑證與 EV 憑證可以帶著相同的簽章演演算法、同樣有效的簽章，但背後的查核程度天差地遠。簽章是關於「作者身分」的陳述，不是關於「勤勉程度」的陳述。同一 CA 用同一把金鑰簽出的兩張憑證，完全無法告訴你哪一張被更仔細地查核過。

實際後果是：「簽章驗證透過」是信任評估的起點，不是終點。驗證方仍然必須檢查有效期限、把主機名稱對照 SAN 條目、檢查 key usage 與 extended key usage 擴充、把憑證鏈追溯到受信任的根、檢查撤銷狀態，以及任何政策限制。上述每一項都是獨立的判斷，每一項都可能與簽章無關地失敗。看到瀏覽器警告時要仔細讀：「憑證不受信任」通常代表鏈沒有接到受信任的根，而「憑證已過期」代表時鐘檢查失敗，這兩者都不是簽章失敗。

一個好用的心智模型：簽章是信封上的火漆印，TBS 是信封裡的信。火漆印證明是誰封的信封、以及信在封口後沒有被調包。它完全不說明信裡的內容是否屬實、收件人是否該相信它、外面的地址是否正確，或這封信今天是否仍然有效。讀信是驗證方的工作，火漆印只保證在 CA 之後沒有別人寫過這封信。

## Key Takeaway

The signature seals the TBS bytes and nothing else, so 'signature verifies' is the start of trust evaluation, not the end.

## Related Concepts
- TBS certificate byte range
- Certificate verification checklist

## Diagram
```mermaid
flowchart TD
    A[Signed Certificate] --> B[Outer ASN1 Wrapper]
    A --> C[TBS Portion]
    C --> D[Subject Name]
    C --> E[Public Key]
    C --> F[Validity Dates]
    C --> G[Extensions and Serial]
    C --> H[Signature Field]
    B --> I[Not Protected]
    H --> I
    D --> J[Protected]
    E --> J
    F --> J
    G --> J
```
