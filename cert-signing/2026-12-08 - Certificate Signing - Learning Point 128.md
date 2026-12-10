---
title: "2026-12-08 - Certificate Signing - Learning Point 128"
tags:
  - learning
  - cert-signing
created: 2026-12-08
---

# The Certificate as a Signed Statement About a Key, Not About a Server: Why the Signature Binds Names to Keys

## English

It is tempting to read a certificate as a statement about a machine: "this server at this IP address is www.example.com." That reading is wrong in a way that matters. What the CA actually signs is a binding between a subject name (in the SAN extension) and a public key. The certificate says nothing about which machine holds the corresponding private key, what software it runs, or where it sits on the network. The TLS handshake is what connects the two: the server proves it holds the private key by signing the handshake transcript, and the client checks that proof against the public key in the certificate. The certificate's signature, in other words, is one link in a chain of proofs, not the whole chain.

This distinction explains several things that otherwise seem odd. It explains why a certificate can be copied freely to any server that holds the matching private key — the certificate is public data, and possession of it proves nothing. It explains why key rotation is a security practice rather than a formality: if the private key leaks, the certificate's binding is now pointing at a key an attacker holds, and the only remedy is to revoke the certificate and issue a new one for a new key. It explains why a certificate for www.example.com can be presented on a completely different IP address and still be valid — the certificate never mentioned an IP. And it explains why a certificate signed for a name you do not control is dangerous: the signature says "the CA believes this key belongs to this name," and if the name is not yours, the CA has been misled.

The practical implication for anyone deploying TLS is that the certificate and the private key are two separate assets with two separate lifecycles. The certificate is public, can be logged in Certificate Transparency, can be shared with monitoring tools, and can be served to any client. The private key must never leave the server (or HSM, or hardware token) that will use it. When you renew, you can either reuse the key (same public key, new certificate — faster but carries forward any compromise) or rekey (new key pair, new CSR, new certificate — safer but requires coordinating the new key with the server configuration). Modern practice increasingly favours rekeying, especially with short-lived certificates, because it limits how long a leaked key remains useful.

A useful mental model is that the certificate is a signed business card, and the TLS handshake is the handshake at the door. The card says "this name goes with this key," and the CA's signature is what makes the card hard to forge. But the card proves nothing about who is holding it — that is what the handshake does, by asking the holder to sign something only the key's owner could sign. When something breaks, ask which link failed: was the card forged (signature failure), was the card for the wrong name (SAN mismatch), was the card expired (validity failure), or was the holder unable to prove they own the key (handshake failure)? Each has a different fix, and confusing them wastes time.

## 中文

人們很容易把憑證讀成一句關於機器的陳述：「位於這個 IP 位址的伺服器就是 www.example.com。」這種讀法是錯的，而且錯得要緊。CA 實際簽署的，是一個主體名稱（位於 SAN 擴充套件中）與一把公鑰之間的繫結。憑證完全沒有說明哪臺機器持有對應的私鑰、它跑什麼軟體，或它在網路上的位置。把兩者連起來的是 TLS 握手：伺服器透過簽署握手過程的紀錄，證明自己持有私鑰；使用者端則用憑證裡的公鑰核對這個證明。換句話說，憑證上的簽章只是整條證明鏈中的一環，而不是整條鏈。

這個區別解釋了好些乍看之下很奇怪的事。它解釋了為何憑證可以自由複製到任何持有相符私鑰的伺服器——憑證是公開資料，持有它本身證明不了任何東西。它解釋了為何金鑰輪替是安全實務而非形式主義：一旦私鑰外洩，憑證的繫結就指向攻擊者手上的金鑰，唯一的補救是撤銷該憑證，並為新金鑰簽發新憑證。它解釋了為何一張給 www.example.com 的憑證，可以在完全不同的 IP 位址上出示而依然有效——憑證從未提及 IP。它也解釋了為何一張為你不控制的名稱所簽的憑證很危險：簽章的意思是「CA 相信這把金鑰屬於這個名稱」，而若名稱不屬於你，就是 CA 被誤導了。

對任何部署 TLS 的人來說，實務上的含意是：憑證與私鑰是兩項獨立資產，有兩條獨立的生命週期。憑證是公開的，可以被記錄進 Certificate Transparency（憑證透明度日誌），可以與監控工具分享，也可以送給任何使用者端。私鑰則絕不能離開將要使用它的伺服器（或 HSM、硬體令牌）。續期時，你可以重用金鑰（同一把公鑰、新憑證——較快，但會把任何已發生的外洩延續下去），或重新產生金鑰（新金鑰對、新 CSR、新憑證——較安全，但需要把新金鑰與伺服器設定協調好）。現代實務愈來愈傾向重新產生金鑰，尤其是在短命憑證的情境下，因為這能限制外洩金鑰的有效時間。

一個有用的心智模型是：憑證是一張已簽署的名片，TLS 握手則是門口的握手。名片上寫著「這個名稱配這把金鑰」，而 CA 的簽章讓名片難以偽造。但名片本身證明不了持有者是誰——那正是握手要做的事：要求持有者簽署某樣只有金鑰擁有人才簽得出來的東西。當某處出錯時，先問是哪一環節失敗了：名片是偽造的（簽章失敗）、名片上的名字不對（SAN 不符）、名片過期了（有效期失敗），還是持有者證明不了自己擁有金鑰（握手失敗）？每一種的修法都不同，把它們混為一談只會浪費時間。

## Key Takeaway

A certificate binds a name to a public key, not to a machine; the TLS handshake is what proves the server actually holds the matching private key.

## Related Concepts
- Public key binding
- TLS handshake

## Diagram
```mermaid
flowchart TD
    A[Subject Name in SAN] --> B[Public Key]
    B --> C[CA Signs Binding]
    C --> D[Certificate]
    D --> E[Server Presents Certificate]
    E --> F[TLS Handshake]
    F --> G[Server Signs Transcript with Private Key]
    G --> H[Client Verifies Against Public Key]
```
