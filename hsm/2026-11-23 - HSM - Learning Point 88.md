---
title: "2026-11-23 - HSM - Learning Point 88"
tags:
  - learning
  - hsm
created: 2026-11-23
---

# The HSM as a Contract: Why the API Is a Promise You Can Never Test Fully

## English

When you write code against an HSM, you are not calling a library whose behaviour you can read in source. You are calling an interface that promises certain things — 'this key will never leave the boundary', 'this operation will be refused if the policy says so', 'this handle will be invalidated when the session ends' — and you have no way to verify those promises from the outside. This is the fundamental asymmetry of HSM programming: the device is an oracle that answers questions, and you must design your system so that a wrong answer is safe. The API is a contract, and like all contracts it is only as good as the party enforcing it, which in this case is sealed firmware you cannot inspect.

The contract has three layers. The first is the specification: PKCS#11, or a vendor REST API, defines what each call means, what errors it can return, and what state it leaves behind. The second is the implementation: a particular firmware version on a particular model, which may deviate from the spec in small ways — a mechanism that is listed but returns CKR_MECHANISM_INVALID, an attribute that is silently ignored, a session limit that is lower than documented. The third is the deployment: the policy file, the partition configuration, the network path, and the client library version on the host. Bugs live at the seams between these layers, and they are exactly the bugs you cannot debug by attaching a debugger, because the device is sealed.

The practical discipline that follows is contract testing: write tests that assert not what the HSM should do in the happy path, but what it must refuse. Can a key marked non-exportable be wrapped? Does a session that has been logged out reject further operations with the right error code? Does a mechanism that requires an IV reject a call that omits one? Does a key with a usage attribute of CKA_SIGN actually refuse C_Encrypt? These negative tests are the only way to learn the real contract, and they should run against every firmware version before you upgrade, because a vendor's changelog will not mention the subtle change in error codes that breaks your retry logic.

There is a deeper architectural point. Because you cannot fully verify the HSM's behaviour, you should design your system so that the HSM is not the only thing standing between an attacker and the asset. The HSM enforces key usage, but your application enforces authorisation, rate limits, and business rules. If the HSM's policy is subtly wrong, your application should still refuse the request. This is defence in depth applied to the cryptographic boundary: the HSM is the last line, not the only line. Systems that put all their trust in a single PKCS#11 attribute tend to discover, at the worst moment, that the attribute was not enforced the way they assumed.

Finally, treat the HSM's error codes as first-class data. CKR_DEVICE_ERROR, CKR_SESSION_HANDLE_INVALID, CKR_KEY_HANDLE_INVALID, CKR_OPERATION_ACTIVE — each of these tells you something about the state of the device and the session, and each demands a different response. Retrying blindly on CKR_DEVICE_ERROR can turn a transient network blip into a thundering herd against a device that is already struggling. Treating CKR_SESSION_HANDLE_INVALID as fatal when it merely means 're-login and retry' can take down a service unnecessarily. The contract is not just about what the HSM will do; it is about what you will do when it says no.

## 中文

當你針對 HSM 寫程式碼時，你並非在呼叫一個原始碼可讀的函式庫。你是在呼叫一個介面，它承諾某些事情——「此金鑰永不離開邊界」、「若政策如此規定，此操作將被拒絕」、「工作階段結束時此控制程式碼將失效」——而你無法從外部驗證這些承諾。這就是 HSM 程式設計的根本不對稱：裝置是一個回答問題的神諭，你必須設計系統，使錯誤的答案也是安全的。API 是一份契約，而如同所有契約，它的效力取決於執行方——在此情況下，是密封而無法檢視的韌體。

契約有三層。第一層是規格：PKCS#11 或廠商 REST API 定義每個呼叫的意義、可返回的錯誤，以及留下的狀態。第二層是實作：特定型號上的特定韌體版本，可能在小處偏離規格——列出卻返回 CKR_MECHANISM_INVALID 的機制、被默默忽略的屬性、比檔案所述更低的工作階段上限。第三層是部署：政策檔、分割區配置、網路路徑，以及主機上的客戶端函式庫版本。錯誤棲息於這些層的接縫，而這些正是你無法透過附加除錯器來排查的錯誤，因為裝置是密封的。

由此衍生的實務紀律是契約測試：撰寫測試，斷言的不是 HSM 在順利路徑下應做什麼，而是它必須拒絕什麼。標記為不可匯出的金鑰能否被包裝？已登出的工作階段是否以正確錯誤碼拒絕後續操作？需要 IV 的機制是否拒絕省略 IV 的呼叫？具 CKA_SIGN 用途屬性的金鑰是否真的拒絕 C_Encrypt？這些負面測試是瞭解真實契約的唯一方法，且應在每次升級前對每個韌體版本執行，因為廠商的變更記錄不會提及那個破壞你重試邏輯的錯誤碼微妙變化。

還有更深的架構要點。由於你無法完全驗證 HSM 的行為，你應設計系統，使 HSM 不是攻擊者與資產之間唯一的屏障。HSM 執行金鑰用途，但你的應用程式執行授權、速率限制與業務規則。若 HSM 政策有微妙錯誤，你的應用程式仍應拒絕請求。這是把縱深防禦套用於密碼學邊界：HSM 是最後一道防線，而非唯一防線。把所有信任寄託於單一 PKCS#11 屬性的系統，往往會在最糟的時刻發現該屬性並未如其所假設般被執行。

最後，把 HSM 的錯誤碼視為一等資料。CKR_DEVICE_ERROR、CKR_SESSION_HANDLE_INVALID、CKR_KEY_HANDLE_INVALID、CKR_OPERATION_ACTIVE——每一個都告訴你有關裝置與工作階段狀態的某些事，且各需不同回應。對 CKR_DEVICE_ERROR 盲目重試，可能把短暫的網路抖動變成對已苦苦掙扎之裝置的驚群效應。把 CKR_SESSION_HANDLE_INVALID 當成致命錯誤，而它其實只意味「重新登入並重試」，可能不必要地令服務中斷。契約不只關於 HSM 會做什麼，也關於當它說不時你會做什麼。

## Key Takeaway

An HSM API is an unverifiable contract, so write negative tests that assert refusals, design the application to be safe if the contract is subtly wrong, and treat error codes as first-class data.

## Related Concepts
- PKCS#11
- Contract testing

## Diagram
```mermaid
flowchart TD
    A[Code calls HSM API] --> B[Specification Layer]
    B --> C[Implementation Layer]
    C --> D[Deployment Layer]
    D --> E[Sealed Firmware Oracle]
    E --> F[Answers Requests]
    F --> G[Bugs at Seams]
    G --> H[Contract Testing Refusals]
```
