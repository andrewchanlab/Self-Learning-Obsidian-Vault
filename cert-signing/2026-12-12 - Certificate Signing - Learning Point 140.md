---
title: "2026-12-12 - Certificate Signing - Learning Point 140"
tags:
  - learning
  - cert-signing
created: 2026-12-12
---

# Signing for Things That Are Not Websites: Code, Email, and Devices

## English

Almost every explanation of certificate signing uses HTTPS as the example, but the same machinery — a CA, a CSR, a signed X.509 certificate binding a name to a public key — is used for code signing, S/MIME email, document signing, and device identity. The structure is identical; what changes is what the verifier does with the signature and what name is being bound. Understanding these non-web uses makes the underlying mechanism click, because the web case is actually the most forgiving one.

Code signing is the clearest example. When you download an installer, the operating system checks that the binary carries a signature from a certificate whose subject is a developer or organisation name, and that the certificate chains to a trusted root. Here the 'name' in the certificate is not a hostname but a legal entity, and the verification does not happen once per connection — it happens once per file, and the signature covers the file's hash, not a live handshake. If the file is modified by even one byte, the signature check fails. This is why code signing certificates are guarded so heavily: a leaked key lets an attacker sign malware that looks legitimate to every Windows or macOS machine on earth.

S/MIME email signing and encryption use the same certificate format but a different trust model. Instead of a browser checking a server, an email client checks that a message was signed by the holder of a particular key, and optionally encrypts to the recipient's public key from their certificate. The name here is an email address, and the CA validates it by sending a confirmation email — a much weaker check than domain control, which is why S/MIME adoption has been slow and why many organisations run their own internal email CAs. The certificate is doing exactly the same job as in TLS: binding an identity string to a public key, with a CA signature as the glue.

Device and IoT certificates push the model in a different direction. A sensor or a router might ship with a certificate burned into a secure element at manufacture, with a subject that identifies the device serial number or model. There is no domain to validate, so the manufacturer's CA signs based on its own production records. Here the certificate is often used for mutual TLS — the device authenticates to the server, and the server authenticates to the device — and the 'name' is a device identity rather than a hostname. The verification logic is the same X.509 path validation, but the policy around it is entirely different: there is no browser, no user to click through a warning, and no fallback to a public trust store.

The lesson across all these cases is that a certificate is a generic signed statement of the form 'this public key belongs to this identity', and the meaning of 'identity' is defined by the application, not by the certificate format. Once you see that, the web case stops looking special and starts looking like one particular policy choice among many — one that happens to be enforced by the most widely deployed verifier in the world.

## 中文

幾乎所有憑證簽署的解釋都以 HTTPS 為例，但同一套機制——CA、CSR、把名稱綁定到公開金鑰的已簽署 X.509 憑證——同樣用於程式碼簽署、S/MIME 電郵、文件簽署與裝置身份。結構一模一樣；改變的是驗證者拿簽名來做甚麼，以及被綁定的是甚麼名稱。理解這些非網頁用途，反而令底層機制豁然開朗，因為網頁個案其實是最寬容的一種。

程式碼簽署是最清楚的例子。當你下載安裝程式，作業系統會檢查該二進位檔帶有簽名，其憑證主體是開發者或機構名稱，並且能鏈到受信任的根。這裡憑證中的「名稱」不是主機名，而是法律實體；驗證不是每個連線做一次，而是每個檔案做一次，而且簽名覆蓋的是檔案的雜湊，不是即時握手。檔案只要被改動一個位元，簽名檢查就失敗。這就是為何程式碼簽署憑證被嚴密保管：金鑰一旦洩漏，攻擊者就能簽署惡意軟件，而全球每一部 Windows 或 macOS 機器都會覺得它合法。

S/MIME 電郵簽署與加密使用相同憑證格式，但信任模型不同。不是瀏覽器檢查伺服器，而是電郵客戶端檢查訊息由某把金鑰的持有人簽署，並可選擇用收件人憑證中的公開金鑰加密。這裡的名稱是電郵地址，CA 透過寄出確認電郵來核實——比網域控制弱得多的檢查，這也是 S/MIME 普及緩慢、許多機構自建內部電郵 CA 的原因。憑證做的工作與 TLS 完全相同：把身份字串綁定到公開金鑰，以 CA 簽名作為黏合劑。

裝置與物聯網憑證把模型推向另一方向。感應器或路由器可能在出廠時就把憑證燒進安全元件，主體標識裝置序號或型號。沒有網域可驗證，所以製造商的 CA 依據自己的生產記錄簽署。這裡憑證常用於雙向 TLS——裝置認證伺服器，伺服器也認證裝置——而「名稱」是裝置身份而非主機名。驗證邏輯仍是同一套 X.509 路徑驗證，但周邊政策完全不同：沒有瀏覽器、沒有用戶可以點穿警告、也沒有公開信任庫可退回。

橫貫所有這些個案的教訓是：憑證是一個通用的已簽署聲明，形式為「這把公開金鑰屬於這個身份」，而「身份」的意義由應用定義，不是由憑證格式定義。一旦看清這點，網頁個案就不再特殊，而只是眾多政策選擇之一——只不過它恰好由全球部署最廣的驗證者執行。

## Key Takeaway

A certificate is always the same signed statement — 'this key belongs to this identity' — and the application, not the format, decides what 'identity' means.

## Related Concepts
- Code Signing
- Mutual TLS

## Diagram
```mermaid
flowchart TD
    A[CA issues certificate] --> B[CSR binds name to public key]
    B --> C[Signer signs artifact]
    C --> D{Verifier checks}
    D --> E[Code signing file hash]
    D --> F[S MIME email address]
    D --> G[Device identity]
    E --> H[Trust root chain]
    F --> H
    G --> H
```
