---
title: "2026-12-14 - HSM - Learning Point 149"
tags:
  - learning
  - hsm
created: 2026-12-14
---

# The Vault's Own Health: Self-Tests, Integrity Checks, and the Device That Grades Itself

## English

An HSM does not simply sit there waiting for commands; a large part of its firmware is a continuous self-examination loop. Power-on self-tests (POST) run at every boot, and conditional self-tests run under conditions the vendor defines and the validation guidance accepts: a clock cycle count, a usage counter, a count of specific commands or operations, or an operator-requested periodic self-test — rather than on every single request. These tests are not decorative. Standards such as FIPS 140-3 require that an approved module verify its own algorithms against known-answer tests (KATs): a fixed input is pushed through the implementation and the output is compared to a stored expected value. If AES-256 in CBC mode produces the wrong ciphertext for a known key and plaintext, the module must enter an error state rather than return a wrong answer. The logic is that a silent arithmetic fault could leak key material through faulty output, so failing loudly is the safer failure mode.

The interesting part is what happens after a failed self-test. A well-behaved HSM does not merely log an error and carry on; it transitions into a restricted state where cryptographic services are refused, keys may be zeroised depending on policy, and the only path forward is a service intervention. This is a deliberate design choice: the device treats its own correctness as a precondition for doing any work at all. From the application's point of view this looks like a sudden, total outage with cryptic error codes, which is why operations teams need to recognise the difference between 'the network is down' and 'the vault has decided it cannot trust itself'.

Integrity checks are the other half of the story. Firmware images and often configuration data are covered by cryptographic signatures or hashes verified at boot. If a byte of firmware has been altered, the signature check fails and the device refuses to start in its normal mode. This is the mechanism that turns the tamper boundary into something more than a metal box: even an attacker with physical access who rewrites flash memory must also forge a signature they do not have the key for. The chain usually runs from a small immutable boot ROM, through a verified bootloader, to the signed firmware image, each stage checking the next.

Continuous or periodic health checks extend this idea into runtime. Some devices run background tests on their random number generator, checking that output does not repeat or degrade; others monitor sensors, voltage rails, and clock stability, treating anomalies as potential attack indicators. The theme is that an HSM is one of the few devices in your estate that is expected to police itself, and its self-assessment is treated as authoritative. When it says 'I am not well', you are expected to believe it.

For engineers, the practical lesson is to design for the self-test failure as a first-class scenario. Your retry logic should not hammer a device that has entered an error state, because retries will not fix a failed KAT. Your monitoring should distinguish 'unreachable' from 'reachable but refusing service', and your runbooks should say who is authorised to clear the condition and what evidence must be captured first. The vault grading itself is a feature, but only if the surrounding system knows how to read the grade.

## 中文

HSM 並不是靜靜坐著等指令的機器；它固件的一大部分，就是一個不斷自我檢查的循環。開機自我測試（power-on self-tests，POST）在每次啟動時執行，而條件式自我測試（conditional self-tests）則在供應商自訂、並獲驗證指引接受嘅條件下執行——例如時鐘週期數、累積使用次數、特定指令或操作嘅執行次數，或者由操作員要求嘅定期自我測試——而不是每收到一次要求就執行。這些測試不是裝飾。像 FIPS 140-3 這類標準要求經認可的模組用已知答案測試（known-answer tests，KAT）去驗證自己的演算法：把一個固定輸入送進實作，再將輸出與預存的期望值比對。如果 AES-256 在 CBC 模式下，對某個已知金鑰與明文產生了錯誤的密文，模組必須進入錯誤狀態，而不是回傳錯誤答案。背後的邏輯是：一個無聲的算術故障，可能透過錯誤的輸出洩漏金鑰材料，所以「大聲地失敗」才是較安全的失敗模式。

有趣的地方在於自我測試失敗之後會發生什麼。行為良好的 HSM 不會只記錄一個錯誤就繼續運作；它會轉入一個受限狀態，拒絕提供加密服務，視政策而定可能將金鑰清零（zeroise），而唯一的前路就是由服務人員介入。這是刻意的設計選擇：裝置把自身的正確性視為做任何工作的先決條件。從應用的角度來看，這看起來像一次突然的、全面的中斷，伴隨著晦澀的錯誤碼——這正是為何運維團隊要能分辨「網絡斷了」和「保險庫已決定不能再信任自己」。

完整性檢查是故事的另一半。固件映像，往往還包括設定資料，都由密碼簽章或雜湊保護，並在開機時驗證。若固件有任何一個位元組被改動，簽章檢查就會失敗，裝置便拒絕以正常模式啟動。這個機制令防篡改邊界不只是個金屬盒：即使攻擊者有實體接觸並改寫了快閃記憶體，他也必須偽造一個自己沒有金鑰的簽章。這條鏈通常由一小段不可變的開機 ROM 開始，經過受驗證的開機載入器，再到已簽章的固件映像，每一階段都檢查下一階段。

持續或週期性的健康檢查把這個概念延伸到執行時期。有些裝置會對隨機數產生器做背景測試，檢查輸出有沒有重複或退化；有些則監控感測器、電壓軌與時鐘穩定性，把異常視為潛在的攻擊指標。主題是：HSM 是你整個環境中少數被期望自我監督的裝置之一，而它的自我評估被視為權威。當它說「我不健康」，你就應該相信它。

對工程師而言，實際的教訓是把自我測試失敗設計成一個首要情境。你的重試邏輯不應對已進入錯誤狀態的裝置狂打，因為重試修不好一個失敗的 KAT。你的監控應能區分「無法連線」與「可連線但拒絕服務」，而你的操作手冊應說明誰有權限解除該狀態，以及解除前必須先擷取哪些證據。保險庫替自己評分是好事，但前提是周邊系統懂得怎樣讀這份評分。

## Key Takeaway

An HSM continuously grades its own correctness and integrity, and a failed grade deliberately becomes a total, loud outage rather than a silent wrong answer.

## Related Concepts
- Known-answer tests (KATs)
- Secure boot chain of trust

## Diagram
```mermaid
flowchart TD
    A[Power On] --> B[Boot Integrity Check]
    B --> C[Firmware Signature Verify]
    C --> D[Power On Self Tests]
    D --> E[Known Answer Tests]
    E --> F{Output Matches Expected}
    F -->|Yes| G[Normal Operation]
    F -->|No| H[Error State Lockdown]
    G --> I[Conditional Self Tests]
    I --> F
```
