---
title: "2026-11-29 - Certificate Signing - Learning Point 103"
tags:
  - learning
  - cert-signing
created: 2026-11-29
---

# The Certificate File Is Not the Key: Separating What You Serve From What You Must Protect

## English

A signed certificate is public data. You can paste it into a chat, publish it on a website, or email it to a stranger, and nothing bad happens. The private key that pairs with it is the opposite: it is the single asset whose leakage destroys the security of the whole arrangement. Beginners often conflate the two because tools like PFX/P12 bundle them together into one password-protected file, which is convenient for Windows and Java deployments but dangerous as a mental model. The certificate is the lock; the private key is the only key that opens it.

This distinction has direct operational consequences. File permissions on the key should be as tight as the platform allows (mode 0600 on Unix, owned by the service account, never world-readable). The certificate can live in a world-readable location. Backups of the key must be encrypted and access-controlled; backups of the certificate can be casual. When you rotate, you generate a new key and a new CSR, and the old key should be destroyed once the old certificate is no longer needed for any in-flight connections. Reusing the same private key across renewals is possible but weakens the blast radius if the key was ever exposed without your knowledge.

A common mistake is committing a combined PEM file that contains both the certificate and the private key into a source repository, or baking it into a container image. The certificate part is harmless; the key part is a full compromise the moment the repository is cloned. The fix is not just to remove it from the current commit but to treat the key as leaked and reissue, because history is forever. This is exactly why services like secret managers and Kubernetes Secrets exist: to keep the key material out of the same channel as the public certificate.

Another subtle point is that the certificate does not 'contain' the private key in any recoverable sense, even though it contains the matching public key. The public key is derived from the private key by a one-way function (for RSA, the modulus and exponent; for ECDSA, the point on the curve). You can verify that a given private key matches a given certificate by comparing the public key fingerprints, for example with openssl x509 -pubkey and openssl pkey -pubout piped through a hash. That check is the right way to confirm a pairing before deploying; it does not reveal the key.

The practical rule that follows is simple: treat the certificate as a document you can hand out freely and the private key as a password you never type into anything you do not control. When a tool asks you to 'upload your certificate', check whether it actually wants the certificate or the key; the two requests look similar in a UI but have completely different security meanings.

## 中文

已簽署的憑證是公開資料。你可以把它貼進聊天室、放在網站上、甚至電郵給陌生人，都不會出事。與它配對的私鑰恰恰相反：它是唯一一個一旦洩漏就會摧毀整個安排的安全性的資產。初學者常常把兩者混為一談，因為像 PFX/P12 這類工具會把它們打包成一個受密碼保護的檔案；這對 Windows 與 Java 部署很方便，但作為心智模型卻很危險。憑證是鎖；私鑰是唯一能開這把鎖的鑰匙。

這個區別有直接的營運後果。私鑰的檔案許可權應該在平臺允許範圍內盡量收緊（Unix 上 mode 0600，由服務帳戶擁有，絕不可全域可讀）。憑證則可以放在全域可讀的位置。私鑰的備份必須加密並受存取控制；憑證的備份可以隨意。輪替時，你會產生新的金鑰與新的 CSR，而舊金鑰應該在舊憑證不再需要服務任何進行中的連線之後銷毀。跨續期重複使用同一把私鑰雖然可行，但如果你不知道金鑰曾經外洩，這樣做會削弱爆炸半徑。

一個常見錯誤是把同時含有憑證與私鑰的合併 PEM 檔提交到原始碼儲存庫，或烤進容器映像裡。憑證那部分是無害的；金鑰那部分在儲存庫被 clone 的那一刻就是全面淪陷。修正方法不只是從當前提交中移除，而是要把金鑰當作已洩漏並重新簽發，因為歷史是永久的。這正是秘密管理器與 Kubernetes Secrets 存在的理由：把金鑰材料隔離在與公開憑證不同的通道之外。

另一個微妙之處是：憑證在任何可還原的意義上都不「含有」私鑰，儘管它含有配對的公鑰。公鑰是由私鑰經單向函式推匯出來的（RSA 是模數與指數；ECDSA 是曲線上的點）。你可以透過比對公鑰指紋來確認某把私鑰與某張憑證配對，例如用 openssl x509 -pubkey 與 openssl pkey -pubout 管線接到雜湊函式。這個檢查是部署前確認配對的正確方法；它不會洩露金鑰。

由此得出的實務規則很簡單：把憑證當作可以隨意交出的檔案，把私鑰當作你絕不會輸入到任何你無法控制的東西裡的密碼。當某個工具要求你「上傳你的憑證」時，先確認它要的是憑證還是金鑰；這兩個要求在使用者介面上看起來很像，但安全意義完全不同。

## Key Takeaway

The certificate is public and the private key is the only secret; bundling them into one file is convenient but must not blur the operational rule that the key never leaves controlled storage.

## Related Concepts
- Private key custody
- PKCS#12 bundling

## Diagram
```mermaid
flowchart TD
    A[Generate Key Pair] --> B[Private Key]
    A --> C[Public Key]
    C --> D[CSR]
    D --> E[Certificate Authority]
    E --> F[Signed Certificate]
    B --> G[Protect Tightly]
    F --> H[Serve Publicly]
```
