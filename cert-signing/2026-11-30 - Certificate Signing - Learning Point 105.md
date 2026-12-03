---
title: "2026-11-30 - Certificate Signing - Learning Point 105"
tags:
  - learning
  - cert-signing
created: 2026-11-30
---

# The Signed Certificate Is a Public Document: What That Means for Privacy and Discovery

## English

A certificate is not a secret. The moment a CA signs it and a server presents it, the whole thing — subject name, public key, all extensions, the CA's signature — is sent to every client that connects, in the clear, before any encryption is negotiated. In TLS 1.2 and earlier the server certificate travels unencrypted in the handshake; in TLS 1.3 the certificate is encrypted under handshake keys, but it is still handed to any client that completes the handshake, with no authentication of the client required. So treat the certificate as a public document that you happen to have signed.

The practical consequence is that anything you put in a certificate field should be considered published. Historically, some organisations put internal hostnames, department names, or even email addresses in the subject or SANs; those strings ended up in Certificate Transparency logs, which are append-only public ledgers that anyone can download and search. Even fields you think are innocuous — an internal project code in an OU field — become searchable forever. The subject's Common Name and SAN entries are also visible to network observers who can see handshakes, which is one reason encrypted ClientHello and encrypted certificate extensions exist in newer TLS work.

This is why the modern guidance is to keep the subject minimal: a Common Name that matches the SAN, an organisation name only if the certificate type requires it, and nothing that reveals internal topology. The SAN list itself is the biggest leak vector — a certificate covering `vpn.internal.example.com`, `jenkins.corp.example.com`, and `db-admin.example.com` tells an attacker exactly which internal services exist and that they share a key. Splitting certificates per service, or using wildcards carefully, reduces what a single leaked or logged certificate reveals.

The public key is also public, by design. That is fine — it is meant to be shared — but it means anyone can compute the key's fingerprint and correlate it across certificates. If you reuse the same key pair across many certificates (a practice that is discouraged for other reasons too), observers can link those certificates together even if the names differ. Key rotation breaks that linkage as a side effect.

Finally, remember that the signed certificate is not the private key. Publishing the certificate is the point; publishing the key would be catastrophic. The mental model is a passport: the passport itself is not secret, and showing it to a border officer is normal. What you protect is the ability to act as the holder — and for a server, that ability lives entirely in the private key, never in the certificate file.

## 中文

憑證本身唔係秘密。當 CA 簽好張憑證、伺服器喺連線時展示出嚟，成張嘢——主體名稱、公鑰、所有擴充套件欄位、CA 嘅簽名——都會喺任何加密協商之前，以明文送到每一個連線嘅客戶端。喺 TLS 1.2 及更早版本，伺服器憑證係喺 handshake 入面以未加密方式傳送；去到 TLS 1.3，憑證會用 handshake 金鑰加密，但佢仍然會交到任何完成 handshake 嘅客戶端手上，而且唔需要客戶端先做身分驗證。所以，你應該當憑證係一份公開檔案，只不過係由你攞去簽名嘅。

實際後果就係：你放落憑證欄位嘅任何嘢，都應該當佢已經公開。歷史上，有啲機構會將內部主機名、部門名、甚至電郵地址放入 subject 或者 SAN；呢啲字串最後會流入 Certificate Transparency 日誌——一個只可追加、公開、任何人都可以下載同搜尋嘅帳本。就算你以為無傷大雅嘅欄位，例如 OU 入面一個內部專案代號，都會永久可以被搜到。subject 嘅 Common Name 同 SAN 專案亦會俾網路觀察者喺 handshake 度睇到，呢個亦係較新 TLS 工作會加密 ClientHello 同憑證擴充套件嘅原因之一。

所以現代指引係：subject 越精簡越好——Common Name 同 SAN 對得上，只有憑證型別要求先至寫機構名，其餘唔好放任何會洩露內部拓撲嘅嘢。SAN 清單本身就係最大嘅洩漏渠道：一張憑證同時覆蓋 `vpn.internal.example.com`、`jenkins.corp.example.com` 同 `db-admin.example.com`，等於話俾攻擊者知有邊啲內部服務存在，而且佢哋共用同一條金鑰。按服務拆分憑證，或者小心使用萬用字元，就可以減少單一張憑證被記錄或者洩漏時所暴露嘅資訊。

公鑰本身亦係公開嘅，呢點係設計使然。咁樣冇問題——公鑰本來就係攞嚟分享——但即係話任何人都可以計出金鑰指紋，並喺唔同憑證之間做關聯。如果你喺多張憑證重用同一對金鑰（基於其他原因亦唔建議），觀察者就可以憑指紋將呢啲憑證連埋一齊，即使名稱唔同都一樣。定期輪換金鑰就可以順帶切斷呢種關聯。

最後要記住：已簽署嘅憑證唔係私鑰。公開憑證正正就係目的；公開私鑰就係災難。可以用護照嚟比喻：護照本身唔係秘密，喺邊境俾關員睇係正常不過。你要保護嘅係「以持有人身分行事」嘅能力——對伺服器嚟講，呢個能力完全喺私鑰度，永遠唔喺憑證檔案度。

## Key Takeaway

A signed certificate is a public document by design, so treat every field in it as published and keep the subject and SANs minimal.

## Related Concepts
- Certificate Transparency
- Subject Alternative Name

## Diagram
```mermaid
flowchart TD
    A[Certificate Created] --> B[CA Signs Certificate]
    B --> C[Server Presents Certificate]
    C --> D[Client Receives Certificate]
    D --> E[Subject And SANs Visible]
    E --> F[CT Logs Publish It]
    F --> G[Searchable Forever]
    E --> H[Internal Names Leak]
```
