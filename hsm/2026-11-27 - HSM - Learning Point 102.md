---
title: "2026-11-27 - HSM - Learning Point 102"
tags:
  - learning
  - hsm
created: 2026-11-27
---

# The HSM as a Cryptographic Notary: Timestamping and Proof of Existence

## English

An HSM can do more than sign data you hand it — it can sign a statement about when it saw that data. This is the basis of trusted timestamping: a client sends a hash of a document to the HSM, and the HSM returns a signature over a structure that includes the hash, a timestamp, and a serial number. Because the signing key never leaves the vault and the timestamp is generated inside the tamper boundary, the resulting token is evidence that the document existed at or before that moment and has not changed since. The hash proves the content; the signature proves the HSM vouched for it; the timestamp proves when.

The subtle part is that the HSM's clock is itself an attack surface. If an operator can set the clock backwards, they can backdate signatures; if they can set it forwards, they can make a key appear to have expired early or make a certificate look valid beyond its real lifetime. This is why serious timestamping HSMs pair the internal clock with an external time source and record both, and why some designs refuse to sign timestamps at all if they cannot confirm the clock is trustworthy since last boot. The timestamp is only as good as the clock behind it, and the clock is only as good as the HSM's willingness to distrust itself.

A second wrinkle is that a timestamp token is only useful if the verifier can check it without trusting the HSM's operator. This is where a third-party time authority comes in: the HSM signs, but the authority certifies that the HSM's clock was accurate at the time. The resulting chain — document hash, HSM signature, authority certificate, authority's own signature — is what makes a timestamp legally meaningful in jurisdictions that recognise it. Without that chain, the HSM's timestamp is just a number the vault wrote down.

In practice, timestamping is a quiet but load-bearing use case. Software supply chains use it to prove that a build artefact was signed before a certificate expired, which lets code signing certificates rotate without invalidating old binaries. Legal and financial systems use it to prove a contract existed on a date. The HSM's role in all of this is narrow but essential: it is the only component that can produce a signature that says 'I, the vault, saw this exact hash at this exact moment,' and it is the only component whose word on that point is worth anything.

## 中文

HSM 能做的，遠不止替你交給它的數據簽名——它可以對「我何時看見這份數據」這件事本身簽名。這就是可信時間戳的基礎：客戶端把文件的雜湊值送到 HSM，HSM 回傳一個簽名，涵蓋該雜湊值、一個時間戳和一個序號。由於簽名金鑰從不離開保管庫，而時間戳又在防篡改邊界內產生，所產生的權杖就成為證據：該文件在該時刻或之前已經存在，並且自此沒有改變。雜湊值證明內容；簽名證明 HSM 為此背書；時間戳證明何時。

微妙之處在於，HSM 的時鐘本身就是攻擊面。若操作員能把時鐘調慢，就可以把簽名日期倒填；若能調快，就可以令金鑰看似提早過期，或令憑證看似在真實有效期之外仍然有效。這就是為何嚴謹的時間戳 HSM 會把內部時鐘與外部時間源配對並同時記錄，也解釋了為何有些設計在無法確認自上次開機以來時鐘仍然可信時，會索性拒絕簽發時間戳。時間戳的好壞取決於背後的時鐘，而時鐘的好壞取決於 HSM 是否願意懷疑自己。

第二個難題是：時間戳權杖只有在驗證者無需信任 HSM 營運者的情況下才有用。這就引入了第三方時間權威：HSM 負責簽名，但由權威機構證明 HSM 的時鐘在當時是準確的。由此形成的鏈——文件雜湊、HSM 簽名、權威憑證、權威自身的簽名——才令時間戳在承認它的司法管轄區內具有法律意義。沒有這條鏈，HSM 的時間戳只是保管庫自己寫下的一個數字。

在實務中，時間戳是一個低調但承重的用途。軟件供應鏈用它證明某個建置產物在某張憑證過期之前已經簽署，令代碼簽署憑證可以輪替而不會令舊的二進位檔失效。法律與金融系統用它證明某份合約在某日已經存在。HSM 在整件事中的角色狹窄但不可或缺：它是唯一能產生「我，保管庫，在這一刻看見這個確切的雜湊值」這種簽名的組件，也是唯一在這點上說話有份量的組件。

## Key Takeaway

A timestamp is only as trustworthy as the clock inside the vault, and only legally useful when a third party certifies that clock.

## Related Concepts
- Trusted Timestamping
- Clock and Monotonicity

## Diagram
```mermaid
flowchart TD
    A[Client Document] --> B[Hash Document]
    B --> C[Send Hash to HSM]
    C --> D[HSM Internal Clock]
    D --> E[Build Timestamp Token]
    E --> F[Sign with Vault Key]
    F --> G[Third Party Time Authority]
    G --> H[Verified Timestamp Chain]
```
