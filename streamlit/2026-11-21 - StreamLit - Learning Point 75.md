---
title: "2026-11-21 - StreamLit - Learning Point 75"
tags:
  - learning
  - streamlit
created: 2026-11-21
---

# Streamlit's Testing Surface: What AppTest Can and Cannot Prove

## English

Streamlit ships a testing harness called AppTest (in the streamlit.testing.v1 module) that lets you drive a script from a test file without a browser. You construct one with AppTest.from_file("app.py") or AppTest.from_string(source), call .run(), and then inspect the resulting element tree: at.slider[0].set_value(5).run() simulates a user dragging a slider and triggers a rerun, after which you can assert on at.markdown, at.dataframe, at.exception, and so on. This is genuinely useful because it catches the class of bug that unit-testing your helper functions never will — the wiring between widget and output — and it runs in-process, so it is fast and needs no Selenium or headless browser.

The crucial thing to understand is what AppTest actually is: it is a script runner, not a browser. It executes your Python file the same way the real server would, builds the element tree in memory, and exposes it as Python objects. That means it verifies logic and data flow, and it verifies that no exception escaped, but it does not verify anything about how the app looks or how a real browser interprets the protocol. CSS that collapses your layout, a chart that renders blank in the frontend, a custom component whose JavaScript throws, a scroll position that hides your button — none of these are visible to AppTest. It sees the instructions, not the rendering.

A second limitation is time and concurrency. AppTest runs your script synchronously in the test process. Anything that depends on the real websocket lifecycle — disconnects, heartbeat timeouts, two sessions sharing a cache — is outside its model. If your app spawns background threads or relies on st.fragment partial reruns firing on a timer, AppTest will not reproduce that timing faithfully. You can still assert on the final state after a full run, but you are testing the deterministic path, not the live one.

Practically, the sweet spot is: use AppTest for regression tests on your input-to-output contract. Assert that a bad file upload produces an st.error rather than a traceback, that a form submission with empty fields does not crash, that the dataframe shown after filtering has the expected row count. Pair it with plain unit tests for the pure functions you extracted, and reserve manual or browser-driven checks for visual and interactive behaviour. Treat a green AppTest suite as "the logic is wired correctly", never as "the app works".

One habit worth forming: assert on at.exception being empty after every interaction, not just on the values you expect. Silent failures in a rerun-driven framework often surface as an exception element rather than a raised error in your test, and a test that only checks one output value will happily pass while the rest of the page is a red traceback.

## 中文

Streamlit 內建一套測試工具叫 AppTest（位於 streamlit.testing.v1 模組），讓你毋須開瀏覽器，直接從測試檔驅動整個腳本。你可以用 AppTest.from_file("app.py") 或 AppTest.from_string(source) 建立實例，呼叫 .run()，然後檢查產生出來的元素樹：at.slider[0].set_value(5).run() 就等於模擬用戶拖動滑桿並觸發一次重跑，之後你可以對 at.markdown、at.dataframe、at.exception 等做斷言。這件事真正有價值的地方，是它捕捉到單元測試永遠捉不到的一類 bug——組件與輸出之間的接線——而且它在同一個進程內執行，速度快，亦不需要 Selenium 或無頭瀏覽器。

關鍵是要明白 AppTest 究竟是什麼：它是一個腳本執行器，不是瀏覽器。它用跟真實伺服器一樣的方式執行你的 Python 檔，在記憶體中建立元素樹，再以 Python 物件形式暴露出來。也就是說，它驗證的是邏輯與數據流，驗證沒有異常逃逸出來，但它完全不驗證外觀，也不驗證真實瀏覽器如何解讀協議。CSS 把你的佈局壓爛、圖表在前端渲染成空白、自訂組件的 JavaScript 拋錯、滾動位置把你的按鈕藏起來——這些 AppTest 一律看不到。它看到的是指令，不是渲染結果。

第二個限制是時間與併發。AppTest 在測試進程內同步執行你的腳本。任何依賴真實 websocket 生命週期的東西——斷線、心跳逾時、兩個 session 共用快取——都在它的模型之外。如果你的應用開背景執行緒，或者依賴 st.fragment 局部重跑按計時器觸發，AppTest 無法忠實重現那個時序。你仍然可以在一次完整執行之後斷言最終狀態，但你測的是確定性的路徑，不是真實的那條。

實務上，最適合的用法是：用 AppTest 為你的「輸入到輸出」契約做回歸測試。斷言上傳壞檔案會產生 st.error 而不是 traceback、空欄位提交表單不會崩潰、篩選後顯示的 dataframe 行數符合預期。再配合針對你抽出來的純函數寫的普通單元測試，視覺與互動行為則留給手動檢查或瀏覽器驅動的測試。把通過的 AppTest 套件理解為「邏輯接線正確」，千萬不要當成「應用正常運作」。

有個值得養成的習慣：每次互動之後都斷言 at.exception 為空，不要只檢查你預期的那個值。在重跑驅動的框架裡，靜默失敗往往以異常元素的形式出現，而不是在測試中直接拋錯；一個只檢查單一輸出值的測試，可以在整頁都是紅色 traceback 的情況下若無其事地通過。

## Key Takeaway

AppTest verifies your input-to-output wiring in-process, but it cannot see rendering, timing, or concurrency — treat a green suite as proof of logic, not of a working app.

## Related Concepts
- AppTest script runner
- Widget-to-output regression testing

## Diagram
```mermaid
flowchart TD
    A[AppTest from file or string] --> B[run executes script in process]
    B --> C[Element tree built in memory]
    C --> D[Simulate widget set value and rerun]
    D --> C
    C --> E[Assert on markdown dataframe exception]
    E --> F[Proves logic and data flow]
    E --> G[Cannot prove CSS layout rendering]
    E --> H[Cannot prove timing and websocket lifecycle]
```
