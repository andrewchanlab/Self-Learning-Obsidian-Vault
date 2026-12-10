---
title: "2026-12-10 - HSM - Learning Point 138"
tags:
  - learning
  - hsm
created: 2026-12-10
---

# Trusting the Vault's Answers: Verifying Results You Cannot Recompute

## English

A subtle problem with HSMs is that the caller often cannot independently verify what the device did. If you ask the HSM to sign a hash, you get a signature back — but you cannot check, from outside, that it used the key you think, with the mechanism you asked for, on the input you supplied. You are trusting the device's word. In a normal software library you could step through the code, or at least link a known-good build; with sealed firmware inside a tamper-responsive box, the only evidence you have is the output and the audit log, both of which come from the same party.

This is not a reason to despair, but it is a reason to design differently. One pattern is to make the result self-checking where the algorithm allows it: verify a signature with the corresponding public key before you rely on it, and confirm the public key matches the certificate you expect. For symmetric operations, you can encrypt a known plaintext with a known key and compare against a precomputed reference — a kind of built-in test vector run at startup. These checks do not prove the HSM is honest, but they catch misconfiguration, wrong-key selection, and mechanism mismatch, which are far more common than malice.

A second pattern is to treat the HSM's identity claims as part of the protocol. If the device can present a certificate or attestation report signed by a manufacturer root you trust, you can at least bind the session to a specific device model and firmware version. That does not prove the firmware is unmodified in a way you can inspect, but it narrows the set of things you are trusting from 'any box on the network' to 'a device claiming this exact build'. Combined with mutual TLS and pinned manufacturer roots, the trust story becomes concrete enough to write down.

A third pattern is to log what you asked for, not just what came back. Record the mechanism, key identifier, input digest, and output in a way that can be replayed against a reference implementation later. If a dispute or incident arises, you can at least show that the HSM's output matches what a correct implementation would produce for the same inputs — or that it does not, which is itself a finding. The audit log inside the device is useful, but it is the device's own account; your application-side record is an independent witness.

The honest summary: you cannot fully verify a sealed device from outside, and pretending otherwise is worse than admitting it. Build the checks you can (public-key verification, known-answer tests, attestation, independent logging), understand what each one actually proves, and treat the residual trust as a documented assumption rather than an invisible one.

## 中文

HSM 有個微妙問題：呼叫者往往無法獨立驗證裝置到底做了什麼。你請 HSM 簽一個雜湊，拿回一個簽章——但你無法從外部確認它用的是你以為的金鑰、你要求的機制、你送進去的輸入。你是在信任裝置的說法。在普通軟體函式庫裡，你可以逐步執行程式碼，或至少連結已知良好的版本；但在防篡改盒子裡執行密封韌體時，你唯一的證據就是輸出與稽核日誌，而兩者都來自同一方。

這不是絕望的理由，而是改變設計的理由。第一種模式是讓結果在演演算法允許時自我檢查：依賴簽章前先用對應公鑰驗證，並確認公鑰符合你預期的憑證。對稱運算則可用已知金鑰加密已知明文，與預先算好的參考值比對——相當於開機時跑一組內建測試向量。這些檢查不證明 HSM 誠實，但能抓到設定錯誤、選錯金鑰、機制不匹配，而這些遠比惡意更常見。

第二種模式是把 HSM 的身分主張納入協定。若裝置能出示由你信任的廠商根簽發的憑證或遠端認證報告，你至少能把工作階段繫結到特定型號與韌體版本。這不證明韌體未被改動到你可檢視的程度，但把你所信任的範圍從「網路上任何一臺盒子」縮小到「自稱是這個確切版本的裝置」。再配合雙向 TLS 與固定廠商根憑證，信任故事就具體到可以寫下來。

第三種模式是記錄你要求了什麼，而不只是回了什麼。把機制、金鑰識別碼、輸入摘要與輸出記下來，日後可對照參考實作重放。若發生爭議或事故，你至少能證明 HSM 的輸出與正確實作對相同輸入的結果一致——或者不一致，而那本身就是發現。裝置內的稽核日誌有用，但那是裝置自己的說法；應用端紀錄才是獨立證人。

誠實的總結：你無法從外部完整驗證一臺密封裝置，假裝可以比承認更糟。建立你力所能及的檢查（公鑰驗證、已知答案測試、認證、獨立日誌），理解每一項真正證明瞭什麼，並把殘餘的信任當成寫下來的假設，而不是看不見的假設。

## Key Takeaway

You cannot fully verify a sealed HSM from outside, so build the checks you can — verification, known-answer tests, attestation, independent logging — and document what remains an assumption.

## Related Concepts
- Remote attestation
- Known-answer tests

## Diagram
```mermaid
flowchart TD
    A[Caller Sends Request] --> B[HSM Performs Operation]
    B --> C[HSM Returns Result]
    C --> D[Verify Signature With Public Key]
    C --> E[Check Public Key Against Certificate]
    C --> F[Run Known Test Vector]
    B --> G[HSM Presents Attestation]
    G --> H[Bind Session To Trusted Root]
    D --> I[Accept Or Reject Result]
    E --> I
    F --> I
    H --> I
```
