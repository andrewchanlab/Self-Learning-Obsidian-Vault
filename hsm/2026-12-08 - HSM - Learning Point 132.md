---
title: "2026-12-08 - HSM - Learning Point 132"
tags:
  - learning
  - hsm
created: 2026-12-08
---

# The HSM as a Trust Boundary in Your Test Suite: Faking the Vault Without Lying to Yourself

## English

Every system that talks to an HSM eventually needs to be tested without one. The naive approach is to replace the HSM client with a mock that returns fixed bytes. This works for unit tests of business logic but quietly destroys the property that made you use an HSM in the first place: the guarantee that the key never leaves the boundary. A mock that returns a signature and also happily hands back the private key when asked is not testing your system, it is testing a system that does not exist. The gap between mock and reality is where production incidents live.

The better pattern is a software HSM — SoftHSM, a PKCS#11 emulator, or a containerised vendor simulator — that implements the same API surface and the same refusal semantics. If the real device refuses to export a non-extractable key, the simulator must refuse too. If the real device returns a generic padding error, the simulator must not return a descriptive one. The goal is not fidelity of cryptographic output (any correct implementation produces the same signature) but fidelity of failure: the error codes, the session states, the attribute restrictions. Those are what your code actually branches on.

Even a faithful simulator cannot reproduce latency, concurrency limits, or the way a real device behaves under a session storm. So a second layer of testing is needed: contract tests that run against a real HSM in a lab, checking that the assumptions your code makes about error codes and mechanism support still hold. These tests are slow and awkward to run in CI, so they are usually scheduled rather than per-commit. But they are the only thing that catches the day a firmware update changes an error code from CKR_KEY_TYPE_INCONSISTENT to CKR_MECHANISM_INVALID and your retry logic silently starts looping.

A subtler trap is testing with keys that were generated in the simulator. A key generated in SoftHSM has different provenance from one generated in a certified device, and some code paths (attestation, key provenance checks, certificate chains rooted in the device) only make sense with a real key. If your test suite never exercises these paths, you will discover them in production. The rule of thumb is: use the simulator for logic, use the real device for provenance, and never let a test that passes against the simulator be the only evidence that a security property holds.

The deepest issue is that the HSM is a trust boundary, and trust boundaries cannot be mocked — only moved. When you mock the HSM you are asserting that everything on the other side is correct, which is exactly the assertion you cannot verify. The honest approach is to be explicit about which tests assume the boundary and which tests cross it, and to treat the crossing tests as the ones that actually matter.

## 中文

每一個與 HSM 通訊的系統，最終都需要在沒有 HSM 的情況下被測試。天真的做法是用一個回傳固定位元組的 mock 取代 HSM 客戶端。這對業務邏輯的單元測試行得通，但悄悄摧毀了你當初使用 HSM 的那個性質：密鑰永遠不會離開邊界的保證。一個既回傳簽章、又在你要求時樂意交回私鑰的 mock，不是在測試你的系統，而是在測試一個不存在的系統。mock 與現實之間的落差，正是生產事故棲身之處。

更好的模式是軟件 HSM——SoftHSM、PKCS#11 模擬器，或者容器化的廠商模擬器——它實作相同的 API 表面與相同的拒絕語義。如果真實裝置拒絕匯出不可匯出的密鑰，模擬器也必須拒絕。如果真實裝置回傳通用 padding 錯誤，模擬器就不得回傳描述性的錯誤。目標不是密碼學輸出的保真度（任何正確實作都產生相同簽章），而是失敗的保真度：錯誤碼、工作階段狀態、屬性限制。這些才是你的程式碼真正分支依據的東西。

即使忠實的模擬器也無法重現延遲、併發限制，或者真實裝置在工作階段風暴下的行為。因此需要第二層測試：契約測試，在實驗室中對真實 HSM 運行，檢查你的程式碼對錯誤碼與機制支援的假設是否仍然成立。這些測試緩慢且在 CI 中難以運行，所以通常按排程而非每次提交執行。但只有它們能捕捉到某天固件更新把錯誤碼從 CKR_KEY_TYPE_INCONSISTENT 改成 CKR_MECHANISM_INVALID，而你的重試邏輯悄悄開始迴圈的那一刻。

更微妙的陷阱是用模擬器中產生的密鑰來測試。在 SoftHSM 中產生的密鑰，與在認證裝置中產生的密鑰有不同的來源，而某些程式碼路徑（證明、密鑰來源檢查、以裝置為根的憑證鏈）只有在真實密鑰下才有意義。如果你的測試套件從未演練這些路徑，你會在生產中發現它們。經驗法則是：用模擬器測邏輯，用真實裝置測來源，並且永遠不要讓一個對模擬器通過的測試，成為某個安全性質成立的唯一證據。

最深的問題是：HSM 是一個信任邊界，而信任邊界無法被 mock——只能被移動。當你 mock HSM 時，你是在斷言另一側的一切都正確，而這正是你無法驗證的斷言。誠實的做法是明確區分哪些測試假設了邊界、哪些測試跨越了邊界，並把跨越邊界的測試視為真正重要的那些。

## Key Takeaway

Mock the HSM only for logic, use a faithful simulator for refusal semantics, and reserve the real device for the provenance and error-code contracts you cannot fake.

## Related Concepts
- SoftHSM and PKCS#11 emulation
- Contract testing across trust boundaries

## Diagram
```mermaid
flowchart TD
    A[System Under Test] --> B[HSM Client Interface]
    B --> C{Test Layer}
    C --> D[Naive Mock]
    C --> E[Software HSM Simulator]
    C --> F[Real HSM Contract Tests]
    D --> G[False Confidence]
    E --> H[Failure Fidelity]
    F --> H
    G --> I[Production Incidents]
    H --> I
```
