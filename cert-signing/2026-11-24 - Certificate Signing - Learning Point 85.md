---
title: "2026-11-24 - Certificate Signing - Learning Point 85"
tags:
  - learning
  - cert-signing
created: 2026-11-24
---

# Why a Certificate Can Be Valid and Still Wrong for This Connection

## English

Signature verification answers exactly one question: did the holder of the CA's private key produce this signature over these bytes? It does not answer whether the certificate is the right one for the connection you are making. Those are separate checks, and conflating them is one of the most common sources of confusion when debugging TLS. A certificate can carry a perfectly valid signature from a trusted root and still be rejected, because the client applies a whole stack of additional rules on top of the math.

The first additional rule is name binding. The client checks the hostname it intended to reach against the certificate's Subject Alternative Name (SAN) extension, which is the modern field that lists the DNS names a certificate is good for. The legacy Common Name field is ignored by modern browsers for this purpose. A certificate for www.example.com signed by a trusted CA will fail when presented for api.example.com, even though the signature is impeccable. Wildcards add nuance: a SAN entry like *.example.com matches one label, so it covers api.example.com but not a.b.example.com.

The second rule is the validity window. The client checks that the current time falls between NotBefore and NotAfter. A signature does not carry a timestamp of its own — the dates are just fields inside the signed structure, and the client compares them against its own clock. This is why clock skew on a server or client can cause a certificate with a genuinely correct signature to be rejected, and why the certificate's expiry date is a policy decision baked into the signed bytes rather than a property of the signature.

The third set of rules involves extensions. Key Usage says what the key may be used for (for example, digitalSignature or keyEncipherment); Extended Key Usage narrows it further to purposes like serverAuth or clientAuth. A certificate marked only for clientAuth will be rejected by a server expecting serverAuth, regardless of signature validity. Basic Constraints and path length limit how deep a chain may go. Name Constraints restrict which namespaces a subordinate CA may issue for. Each of these is a check applied after the signature verifies, and each can independently cause a rejection.

The practical lesson is to separate the questions. When something fails, ask first: did the signature verify at all? Then ask: did the name match, did the dates cover now, did the extensions permit this use, did the chain build to a trusted anchor? Tools like openssl verify -CAfile root.pem -untrusted intermediate.pem server.pem will report chain problems, while openssl s_client -connect host:443 -servername host will show what the server actually presented. Treating 'the signature is valid' as synonymous with 'the certificate is acceptable' will send you chasing the wrong problem.

## 中文

驗證簽名只回答一個問題：CA 私鑰的持有者，是否對這些位元組產生了這個簽名？它並不回答這張憑證是否適合你正在建立的這條連線。這是兩組不同的檢查，而把兩者混為一談，是除錯 TLS 時最常見的困惑來源之一。一張憑證可以帶著來自受信任根憑證的、完全有效的簽名，卻依然被拒絕，因為用戶端在數學驗證之上還會套用一整套額外的規則。

第一條額外規則是名稱綁定。用戶端會拿它想連上的主機名稱，去比對憑證的 Subject Alternative Name（SAN，主體別名）擴充欄位——這是現代用來列出該憑證適用之 DNS 名稱的欄位。舊式的 Common Name 欄位在現代瀏覽器中已不再用於此目的。一張由受信任 CA 簽發、給 www.example.com 的憑證，若被拿去用在 api.example.com 上就會失敗，即使簽名無懈可擊。萬用字元則有細節：像 *.example.com 這樣的 SAN 條目只匹配一個標籤，所以它涵蓋 api.example.com，卻不涵蓋 a.b.example.com。

第二條規則是有效期間。用戶端會檢查目前時間是否落在 NotBefore 與 NotAfter 之間。簽名本身不帶時間戳記——那兩個日期只是被簽署結構裡的欄位，由用戶端拿自己的時鐘去比對。這就是為什麼伺服器或用戶端的時鐘偏移，會讓一張簽名確實正確的憑證遭到拒絕；也是為什麼憑證的到期日是一個被寫進已簽署位元組裡的政策決定，而不是簽名本身的屬性。

第三組規則涉及擴充欄位。Key Usage 說明這把金鑰可以用來做什麼（例如 digitalSignature 或 keyEncipherment）；Extended Key Usage 再進一步把它收窄到 serverAuth 或 clientAuth 這類用途。一張只標記為 clientAuth 的憑證，會被期待 serverAuth 的伺服器拒絕，與簽名是否有效無關。Basic Constraints 與路徑長度（path length）限制了一條鏈可以有多深。Name Constraints 則限制附屬 CA 可以為哪些命名空間簽發。這些每一項都是在簽名驗證通過之後才套用的檢查，而每一項都能獨立造成拒絕。

實務上的教訓，是把問題分開問。出錯時先問：簽名到底有沒有驗過？再問：名稱對上了嗎、日期涵蓋現在嗎、擴充欄位允許這種用途嗎、鏈能不能一路建到受信任的錨點？像 openssl verify -CAfile root.pem -untrusted intermediate.pem server.pem 這類工具會回報鏈的問題，而 openssl s_client -connect host:443 -servername host 則會顯示伺服器實際送出了什麼。把「簽名有效」當成「憑證可接受」的同義詞，只會讓你追錯問題。

## Key Takeaway

A valid signature only proves who signed; hostname matching, validity dates, and extension constraints are separate checks that can each reject an otherwise perfectly signed certificate.

## Related Concepts
- Subject Alternative Name matching
- Extended Key Usage constraints

## Diagram
```mermaid
flowchart TD
    A[Certificate Presented] --> B[Verify Signature]
    B --> C[Check Hostname SAN]
    C --> D[Check Validity Window]
    D --> E[Check Key Usage]
    E --> F[Check Extended Key Usage]
    F --> G[Check Chain to Trusted Root]
    G --> H[Connection Accepted]
    B --> I[Connection Rejected]
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
```
