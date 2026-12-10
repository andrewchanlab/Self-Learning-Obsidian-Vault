---
title: "2026-12-09 - Certificate Signing - Learning Point 130"
tags:
  - learning
  - cert-signing
created: 2026-12-09
---

# The CA Signs a Name, Not a Machine: What the Signature Binds and What It Leaves Open

## English

It is tempting to think of a signed certificate as 'proof that this server is legitimate.' It is not. What the CA's signature actually commits to is a specific claim: that the public key in this certificate belongs to the entity that controls the name(s) listed in the Subject and Subject Alternative Name fields. The signature is a promise about a name-to-key binding, not a promise about the hardware, the software, the operator, or the behaviour of whatever ends up presenting that certificate. A perfectly signed certificate can sit on a compromised server, a phishing clone, or a laptop in a drawer, and the signature remains mathematically valid the entire time.

This distinction matters because people conflate three different questions: (1) Is the signature valid? (2) Is the name in the certificate the name I intended to reach? and (3) Is the entity I am actually talking to trustworthy? The signature answers only the first. Hostname verification — the client checking that the name it typed appears in the SAN extension — answers the second. The third is not something cryptography can answer at all; it is a judgement about intent, and it is why phishing sites can have perfectly valid certificates. The certificate tells you the connection is encrypted and that the key belongs to whoever controls that name; it does not tell you that the name is honest.

There is a further subtlety: the signature also does not bind the certificate to a particular IP address, port, or service. A certificate for www.example.com can be presented by any server anywhere, and the client will accept it as long as the name matches and the chain verifies. This is by design — servers move, load balancers rotate, CDNs terminate TLS on your behalf — but it means a stolen private key can be used from anywhere in the world, and the signature will not flinch. The only thing that limits the damage is revocation (CRL, OCSP, or short validity windows), which is a separate mechanism with its own gaps.

What the signature does give you is a form of accountability: the CA that signed the certificate can be identified, and its issuance is (in the public Web PKI) logged in Certificate Transparency. So the signature is less like a passport stamp proving you are who you say, and more like a notarised statement that 'on this date, this authority verified that the holder of this key controlled this name.' That is a narrow but genuinely useful claim, and understanding its narrowness is what keeps you from over-trusting a green padlock.

## 中文

人們很容易把已簽名的憑證想成「證明這臺伺服器是合法的」。事實並非如此。CA 的簽名真正承諾的是一個具體主張：這張憑證裡的那把公鑰，屬於控制 Subject 與 Subject Alternative Name 欄位所列名稱的那個實體。簽名是關於「名稱對應到金鑰」這個繫結的承諾，而不是關於硬體、軟體、營運者，或最終出示該憑證那個東西的行為。一張簽名完美的憑證可以放在被入侵的伺服器上、放在釣魚網站的複製品上，或放在抽屜裡的筆記型電腦上，而簽名在整個過程中都數學上有效。

這個區別很重要，因為人們常把三個不同問題混為一談：（一）簽名有效嗎？（二）憑證上的名稱是不是我想連上的那個名稱？（三）我實際對話的實體可信嗎？簽名只回答第一個。主機名稱驗證 —— 使用者端檢查自己輸入的名稱是否出現在 SAN 擴充欄位 —— 回答第二個。第三個根本不是密碼學能回答的，那是關於意圖的判斷，這也解釋了為什麼釣魚網站可以有完全合法的憑證。憑證告訴你連線已加密，且金鑰屬於控制該名稱的人；它不會告訴你那個名稱本身是否誠實。

還有更細微的一點：簽名也沒有把憑證繫結到某個 IP 位址、連線埠或服務。一張 www.example.com 的憑證可以被世界上任何一臺伺服器出示，只要名稱符合、鏈驗證透過，使用者端就會接受。這是刻意設計 —— 伺服器會搬遷、負載平衡器會輪替、CDN 會代你終結 TLS —— 但這也意味著被偷走的私鑰可以從世界任何角落使用，而簽名不會有任何反應。唯一限制損害的是撤銷機制（CRL、OCSP，或短有效期），那是另一套機制，有它自己的缺口。

簽名真正給你的是一種問責性：簽發這張憑證的 CA 可以被辨識，而在公開 Web PKI 中，其簽發行為會被記錄在 Certificate Transparency 裡。所以簽名與其說是證明你是誰的護照印章，不如說是一份經公證的宣告：「在此日期，本機構已核實此金鑰的持有人控制此名稱。」這是個狹窄但確實有用的主張，而理解它的狹窄之處，正是避免你過度信任那個綠色鎖頭圖示的關鍵。

## Key Takeaway

A certificate signature binds a name to a key — not to a machine, an operator, or good intentions — so a valid signature is the beginning of trust, not the end.

## Related Concepts
- Hostname verification
- Certificate Transparency

## Diagram
```mermaid
flowchart TD
    A[CA validates name to key binding] --> B[CA signs certificate]
    B --> C[Signature is mathematically valid]
    C --> D[Client verifies signature and chain]
    D --> E[Client checks name in SAN]
    E --> F[Name matches intended host]
    F --> G[Connection encrypted to key holder]
    G --> H[Trustworthiness remains a judgement]
```
