---
title: "2026-11-29 - HSM - Learning Point 111"
tags:
  - learning
  - hsm
created: 2026-11-29
---

# What the Vault Cannot Know: Trusting Inputs You Never Validated

## English

An HSM is extraordinarily good at one thing: performing a cryptographic operation correctly on inputs it is given. It is remarkably bad at knowing whether those inputs mean anything. If you ask it to sign a 32-byte digest, it will sign that digest. It has no idea whether the digest represents a firmware update, a wire transfer, or a certificate revocation. The vault is a very trustworthy calculator with no context. Understanding this boundary is essential, because almost every serious HSM incident is not a break of the cryptography but a misuse of a valid cryptographic operation.

Consider a code-signing key held in an HSM. The device will happily sign any hash presented by an authorised session. If an attacker can influence what the build pipeline hashes — for example by injecting a malicious binary into an artefact that the pipeline then signs — the HSM will produce a perfectly valid signature over malicious code. Nothing about the HSM's tamper resistance helps here. The signature is genuine; the meaning is a lie. The same pattern applies to document signing, where the HSM signs a digest but cannot read the contract, and to certificate issuance, where the HSM signs a certificate body but cannot tell whether the subject name is one the CA should ever have issued.

This is why mature designs put a second, independent check between the request and the vault. The build system verifies that the artefact came from a trusted commit and a trusted builder before requesting a signature. The document-signing flow renders a human-readable preview and binds the approval to a hash of that exact preview. The CA validates the request against policy before it ever reaches the signing key. In each case the HSM remains the last, strongest gate, but the gate only stops the wrong operation from succeeding if something upstream decided what the right operation was.

The corollary is that the HSM's audit log records what was signed, not what it meant. A log entry showing a valid signature over digest X is forensic gold, but it does not tell you whether X was supposed to exist. Reconstructing intent requires joining the HSM log to the application log, the change record, and the human approval. That joining is where investigations actually succeed or fail. Treat the vault as a witness to the act, not to the purpose.

## 中文

HSM 在一件事上極其擅長：對它收到的輸入，正確地執行一次密碼學操作。它在判斷這些輸入有沒有意義方面則非常差。如果你叫它簽署一個 32 位元組的摘要，它就會簽那個摘要。它完全不知道那個摘要代表的是韌體更新、一筆電匯，還是一張憑證撤銷。保險庫是一部非常可信的計算機，卻沒有上下文。理解這條界線至關重要，因為幾乎每一宗嚴重的 HSM 事故，都不是密碼學被攻破，而是有人濫用了一次合法的密碼學操作。

設想一條存放在 HSM 裡的程式碼簽署金鑰。裝置會樂意為任何由已授權工作階段送來的雜湊簽署。如果攻擊者可以影響建置流程所雜湊的內容——例如把惡意二進位檔注入一個稍後會被流程簽署的產物裡——HSM 就會對惡意程式碼產生一個完全有效的簽名。HSM 的防篡改能力在這裡幫不上任何忙。簽名是真的；意義卻是假的。同一個模式適用於檔案簽署（HSM 簽的是一個摘要，讀不到合約內容），也適用於憑證簽發（HSM 簽的是憑證主體，卻判斷不了那個主體名稱是否本來就該由這家 CA 簽發）。

這就是為何成熟的設計會在請求與保險庫之間再加一道獨立的檢查。建置系統在請求簽名之前，先驗證產物來自可信的提交與可信的建置器。檔案簽署流程會產生人類可讀的預覽，並把批准繫結到該份預覽的雜湊上。CA 在請求到達簽署金鑰之前，先依政策驗證它。在每一個案例裡，HSM 仍然是最後、最強的一道閘；但這道閘之所以能阻止錯誤的操作成功，是因為上游有某個東西已經決定了什麼才是正確的操作。

推論就是：HSM 的稽核日誌記錄的是「簽了什麼」，而不是「那代表什麼」。一條顯示對摘要 X 作出有效簽名的日誌紀錄是鑑證上的黃金，但它不會告訴你 X 本來是否應該存在。要重建意圖，必須把 HSM 日誌、應用程式日誌、變更紀錄與人工批准串連起來。調查的成敗，其實就在這個串連上。請把保險庫視為對「行為」的見證者，而不是對「目的」的見證者。

## Key Takeaway

The HSM guarantees that a signature is genuine, never that the thing signed was the right thing to sign.

## Related Concepts
- Input validation
- Provenance and attestation

## Diagram
```mermaid
flowchart TD
    A[Attacker Influences Input] --> B[Untrusted Artefact Hash]
    B --> C[Signature Request]
    C --> D[HSM Signs Digest]
    D --> E[Valid Signature Over Malicious Code]
    E --> F[Meaning Is A Lie]
    G[Independent Policy Check] --> C
    G --> H[Reject Untrusted Input]
    H --> C
```
