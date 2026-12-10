---
title: "2026-12-08 - Certificate Signing - Learning Point 126"
tags:
  - learning
  - cert-signing
created: 2026-12-08
---

# Certificate Signing and the Limits of the Verifier's Attention: What Gets Checked, What Gets Skipped, and Why

## English

A signed certificate is only as trustworthy as the verifier's willingness to actually check every field. In practice, different clients check different things, and understanding that gap explains why a certificate can look "obviously broken" to one tool and "perfectly fine" to another. A browser checks hostname against Subject Alternative Name (SAN), validates the chain to a trust anchor, verifies the signature over the TBS (To Be Signed) portion, checks validity dates against the local clock, and consults revocation status — but the order, depth, and strictness of those checks vary. A command-line tool like curl linked against a particular TLS library may enforce name constraints that a browser ignores, or vice versa. The lesson: "valid certificate" is not a property of the certificate alone; it is a property of the certificate plus the verifier's policy.

Consider Extended Key Usage (EKU). A certificate marked only for serverAuth is technically usable for TLS server authentication. If the same certificate is presented by a client in mutual TLS, a strict verifier will reject it because clientAuth is absent. A laxer verifier might accept it anyway. Similarly, a certificate with a critical extension the verifier does not understand must be rejected per RFC 5280 — but if the extension is marked non-critical, the verifier is allowed to ignore it entirely. This is why the critical flag matters: it is the certificate author's way of saying "if you do not understand this, do not trust me."

Name constraints are a good example of a check that is easy to forget. A subordinate CA certificate can carry a nameConstraints extension restricting it to, say, .example.com. A verifier that ignores this extension would accept a leaf for .attacker.com signed by that subordinate — a real risk if the subordinate's key is compromised. Browsers and modern TLS libraries enforce name constraints, but older or embedded clients may not. When you debug a chain that "works in Chrome but not in curl," name constraints are one of the first things to inspect.

The practical takeaway is to treat verification as a checklist you can reproduce, not a black box. On the command line, openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem exercises chain building and signature checking; openssl x509 -text -noout shows you what the verifier sees; openssl s_client -connect host:443 -servername host -showcerts shows what the server actually sends. Running these alongside a browser gives you two independent opinions, and the differences between them are exactly where bugs hide. The signature is necessary but never sufficient — the verifier's policy is the other half of the trust decision.

## 中文

一張已簽署的憑證，其可信程度取決於驗證者是否真的逐項檢查每個欄位。實務上，不同使用者端檢查的東西並不一樣，這個落差正好解釋了為何同一張憑證在一個工具眼中「明顯有問題」，在另一個工具眼中卻「完全正常」。瀏覽器會用 Subject Alternative Name（SAN，主體別名）比對主機名、把憑證鏈驗證到某個信任錨（trust anchor）、驗證覆蓋 TBS（To Be Signed，待簽部分）的簽章、對照本機時鐘檢查有效日期，並查詢撤銷狀態——但這些檢查的次序、深度與嚴格程度各有不同。像 curl 這類連結到某個特定 TLS 函式庫的命令列工具，可能會強制執行瀏覽器忽略的名稱限制（name constraints），反之亦然。教訓是：「有效憑證」並非憑證本身的屬性，而是憑證加上驗證者政策的共同屬性。

以 Extended Key Usage（EKU，擴充套件金鑰用途）為例。一張只標明 serverAuth 的憑證，技術上可用於 TLS 伺服器認證。若同一張憑證在 mutual TLS（雙向 TLS）中由使用者端出示，嚴格的驗證者會因為缺少 clientAuth 而拒絕；寬鬆一點的驗證者則可能照樣接受。同樣地，若憑證帶有驗證者不理解的 critical（關鍵）擴充套件，依 RFC 5280 規定必須拒絕——但若該擴充套件標記為 non-critical（非關鍵），驗證者就獲準完全忽略它。這就是 critical 旗標的意義：它是憑證作者表達「你若看不懂這個，就不要信任我」的方式。

名稱限制正是那種容易被遺忘的檢查。一張下級 CA 憑證可以附帶 nameConstraints 擴充套件，把自己限制在例如 .example.com 之內。若某個驗證者忽略這個擴充套件，就會接受一張由該下級 CA 簽發、主體為 .attacker.com 的葉憑證——一旦下級 CA 的金鑰外洩，這就是真實的風險。瀏覽器與現代 TLS 函式庫會強制執行名稱限制，但較舊或嵌入式使用者端未必。當你排查一條「在 Chrome 可以、在 curl 不行」的憑證鏈時，名稱限制是首先要檢查的專案之一。

實務上的要點，是把驗證當成一份你能親手重現的清單，而不是黑箱。在命令列上，openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem 會執行鏈建立與簽章檢查；openssl x509 -text -noout 讓你看到驗證者所看到的內容；openssl s_client -connect host:443 -servername host -showcerts 則顯示伺服器實際送出的東西。把這些與瀏覽器並排跑，你就得到兩個獨立意見，而兩者之間的差異，正是 bug 藏身之處。簽章是必要條件，但永不足以構成充分條件——驗證者的政策才是信任決定的另一半。

## Key Takeaway

A certificate is only valid relative to a verifier's policy, so debugging trust means comparing what different clients actually check, not just what the certificate contains.

## Related Concepts
- Name constraints
- Extended Key Usage

## Diagram
```mermaid
flowchart TD
    A[Presented Certificate] --> B[Parse TBS and Extensions]
    B --> C[Check SAN Hostname]
    B --> D[Validate Chain to Trust Anchor]
    B --> E[Verify Signature over TBS]
    B --> F[Check Validity Dates]
    B --> G[Check Revocation Status]
    B --> H[Enforce EKU and Critical Extensions]
    C --> I[Verifier Policy Decision]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```
