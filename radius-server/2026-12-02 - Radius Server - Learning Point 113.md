---
title: "2026-12-02 - Radius Server - Learning Point 113"
tags:
  - learning
  - radius-server
created: 2026-12-02
---

# The RADIUS Server as a Translator: Bridging Legacy Protocols and Modern Identity

## English

A RADIUS server rarely speaks only one language. In a typical enterprise it sits between switches that only understand RADIUS attribute-value pairs and identity systems that speak LDAP, Kerberos, SAML, or OIDC. The server's job is to translate a request like a User-Name and a hashed password into whatever the backend understands, then translate the answer back into attributes the network device can act on. This translation layer is where most of the real engineering effort lives, and where subtle mismatches cause the strangest failures.

Consider password-based authentication. A switch sends an Access-Request with a User-Name and a password obscured by the shared secret. The RADIUS server may need to check that password against an LDAP directory that stores a salted hash using a scheme the server does not natively understand. It cannot simply compare strings; it must either bind to LDAP as the user (a bind operation that lets the directory do the comparison) or retrieve the hash and reimplement the hashing algorithm locally. Each choice has consequences: binding is simpler but requires the server to hold the user's cleartext password momentarily; local comparison is faster but couples the server to specific hash formats.

EAP adds another layer. When a supplicant uses PEAP or EAP-TTLS, the outer RADIUS server terminates a TLS tunnel, extracts an inner identity and inner authentication, and then must decide how to verify that inner credential. If the inner method is MS-CHAPv2, the server needs the user's NT hash or must proxy the challenge to a domain controller. If the inner method is a password, the server faces the same LDAP translation problem described above. The RADIUS server becomes a protocol switchboard, routing each inner method to the backend that can actually answer it.

Modern identity providers increasingly speak OIDC or SAML, which are web-oriented protocols built around browser redirects and bearer tokens. RADIUS has no browser and no redirect. Bridging the two usually means the RADIUS server acts as an OIDC client on the user's behalf, or it delegates to an external authentication service that exposes a RADIUS-compatible or LDAP-compatible facade. The translation is never free: session lifetime, multi-factor state, and group membership all have to be mapped into RADIUS attributes like Filter-Id or Tunnel-Private-Group-Id, and that mapping is where policy drift creeps in.

The practical lesson is that a RADIUS deployment is really an integration project. When a login fails, the question is rarely 'is RADIUS broken?' but 'which translation step lost the meaning?' Debugging means tracing the identity from the wire format through every conversion until the answer comes back. Understanding the translation model turns a black box into a pipeline you can inspect stage by stage.

## 中文

RADIUS 伺服器很少只講一種語言。在典型企業環境中，它夾在只懂 RADIUS 屬性值對（attribute-value pair）的交換機，與講 LDAP、Kerberos、SAML 或 OIDC 的身分系統之間。伺服器的職責，就是把 User-Name 加雜湊密碼這類請求，翻譯成後端聽得懂的格式，再把答案翻回網路裝置可以據以行動的屬性。這個翻譯層正是大部分真正工程工夫所在，也是微妙不匹配造成最古怪故障的地方。

以密碼認證為例。交換機送出 Access-Request，內含 User-Name 與被共享金鑰遮蔽的密碼。RADIUS 伺服器可能要拿這個密碼去比對一個 LDAP 目錄，而該目錄用伺服器本身不認得的加鹽雜湊（salted hash）格式儲存。它不能單純字串比對；它要麼以使用者身分繫結 LDAP（bind 操作，讓目錄自己完成比對），要麼取回雜湊並在本機重新實作該雜湊演演算法。兩種選擇各有代價：繫結較簡單，但伺服器須短暫持有使用者明文密碼；本機比對較快，卻令伺服器與特定雜湊格式綁死。

EAP 再加一層。當 supplicant 使用 PEAP 或 EAP-TTLS，外層 RADIUS 伺服器要終結 TLS 隧道、抽出內層身分與內層認證，然後決定如何驗證該內層憑證。若內層方法是 MS-CHAPv2，伺服器需要使用者的 NT 雜湊，或把挑戰代理到網域控制站。若內層方法是密碼，伺服器又面對上述 LDAP 翻譯問題。RADIUS 伺服器變成協定交換臺，把每種內層方法路由到真正能回答的後端。

現代身分供應商（IdP）越來越常講 OIDC 或 SAML，這些是圍繞瀏覽器重新導向與 bearer token 的網路導向協定。RADIUS 沒有瀏覽器、沒有重新導向。要橋接兩者，通常要麼由 RADIUS 伺服器代使用者扮演 OIDC 客戶端，要麼委派給一個對外提供 RADIUS 相容或 LDAP 相容外觀的認證服務。翻譯從來不是免費的：工作階段壽命、多因素狀態、群組成員資格，全部要對應到 Filter-Id 或 Tunnel-Private-Group-Id 這類 RADIUS 屬性，而這個對應正是政策漂移（policy drift）潛伏之處。

實務教訓是：RADIUS 部署其實是一個整合專案。登入失敗時，問題很少是「RADIUS 壞了」，而是「哪一個翻譯步驟丟失了意義？」除錯就是沿著身分從線路格式穿過每一層轉換，直到答案回來。理解翻譯模型，能把黑盒變成可逐段檢查的管線。

## Key Takeaway

A RADIUS server is fundamentally a translation pipeline, and most login failures are meaning lost somewhere between the wire format and the identity backend.

## Related Concepts
- LDAP bind authentication
- OIDC to RADIUS bridging

## Diagram
```mermaid
flowchart TD
    A[Network Switch] -->|Access Request| B[RADIUS Server]
    B -->|Terminate TLS| C[EAP Tunnel]
    C -->|Extract Inner Identity| D[Protocol Switchboard]
    D -->|MSCHAPv2 Route| E[Domain Controller]
    D -->|Password Route| F[LDAP Directory]
    E -->|NT Hash Answer| D
    F -->|Bind or Hash Answer| D
    D -->|Translate Attributes| B
    B -->|Access Accept| A
```
