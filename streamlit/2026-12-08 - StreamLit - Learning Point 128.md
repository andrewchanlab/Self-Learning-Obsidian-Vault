---
title: "2026-12-08 - StreamLit - Learning Point 128"
tags:
  - learning
  - streamlit
created: 2026-12-08
---

# Streamlit's Print-and-Log Blind Spot: Where Your Debug Output Actually Goes

## English

The single most common early mistake in Streamlit is to write `print("value is", x)` inside a script and then stare at the browser waiting for it to appear. It never will. Streamlit's script does not run in the browser; it runs in a Python process on the server, and `print` writes to that process's standard output — which in development is the terminal where you launched `streamlit run`, and in deployment is whatever your platform collects as stdout (container logs, a log aggregator, or nothing at all). The browser only ever receives the delta stream: the elements your script explicitly created via st.* calls. Anything you print is invisible to the user and, if you are not watching the terminal, invisible to you too.

This matters more than it sounds because the rerun model makes print debugging genuinely confusing. Every interaction reruns the whole script, so a `print` inside the script body fires on every rerun — you get a flood of identical lines in the terminal, interleaved with prints from other sessions if anyone else is using the app. Worse, `print` is buffered; if stdout is not a terminal (for example under a process manager or in a container), Python may buffer output and you will not see it until the buffer flushes or the process exits. Setting `PYTHONUNBUFFERED=1` in the environment forces line buffering and makes the output appear promptly, which is often the difference between 'my print isn't working' and 'my print is sitting in a buffer'.

For anything you actually want to see, use the logging module with a configured handler that writes to stderr, and set the level via Streamlit's own configuration or an environment variable. Streamlit's CLI and runtime emit their own logs to the terminal, and your `logging.getLogger(__name__)` calls will interleave with them, which is usually what you want. The advantage over `print` is that you get levels, timestamps, and the ability to silence noisy debug output in production without editing code. A common pattern is a module-level logger with a handler writing to `sys.stderr`, and a `--logger.level=debug` flag on `streamlit run` during development.

When you want the user to see diagnostic information, the tool is not `print` but the display primitives: st.write, st.code, st.json, st.exception. These render into the page as elements and survive reruns in the sense that they are re-created each run. st.exception is particularly useful because it renders the full traceback in the browser, which is invaluable when the person experiencing the error is not the person with terminal access. Be careful, though: anything you render is visible to every user of that session, so never dump secrets, tokens, or personal data into st.write for debugging and forget to remove it.

The mental split to internalise is: `print` and `logging` are for you, the developer, and go to the server's stdout/stderr; st.* display calls are for the user and go to the browser via the delta stream. Mixing them up produces the classic 'I added a print and nothing happened' confusion. Once you internalise that the script is a server-side program whose only channel to the browser is the element tree, debugging becomes straightforward: log to the terminal for yourself, render to the page for the user, and never assume one reaches the other.

## 中文

Streamlit 最常見的早期錯誤，就是在指令碼裡寫 `print("value is", x)`，然後盯著瀏覽器等它出現。它永遠不會出現。Streamlit 的指令碼不是在瀏覽器裡跑的，而是在伺服器上的一個 Python 程序裡跑，`print` 寫入的是那個程序的標準輸出——開發時就是你啟動 `streamlit run` 的那個終端，部署時就是你的平臺當作 stdout 收集的東西（容器日誌、日誌聚合器，或者甚麼都沒有）。瀏覽器只會收到 delta 流：你的指令碼透過 st.* 呼叫顯式建立的元素。你印出的任何東西對使用者都是隱形的，而如果你沒盯著終端，對你也是隱形的。

這一點比聽起來更重要，因為重跑模型令 print 除錯真的很容易混淆。每次互動都會重跑整個指令碼，所以指令碼主體裡的 `print` 每次重跑都會觸發——你會在終端看到一大堆相同的行，如果還有其他人在用這個應用，還會夾雜其他 session 的 print。更糟的是，`print` 是有緩衝的；如果 stdout 不是終端（例如在程序管理器或容器下），Python 可能會緩衝輸出，你要等到緩衝區重新整理或程序結束才看得到。在環境裡設 `PYTHONUNBUFFERED=1` 會強制行緩衝，令輸出即時出現，這往往就是「我的 print 沒用」和「我的 print 卡在緩衝區」之間的分別。

對於你真正想看到的東西，用 logging 模組並配置一個寫到 stderr 的 handler，並透過 Streamlit 自己的配置或環境變數設定級別。Streamlit 的 CLI 和執行時會向終端輸出自己的日誌，你的 `logging.getLogger(__name__)` 呼叫會與它們交錯，這通常正是你想要的。比起 `print` 的好處是你有級別、時間戳，以及在不改程式碼的情況下於生產環境靜音嘈雜的除錯輸出。常見做法是模組級 logger 配一個寫到 `sys.stderr` 的 handler，開發時在 `streamlit run` 加 `--logger.level=debug`。

當你想讓使用者看到診斷資訊時，工具不是 `print` 而是顯示原語：st.write、st.code、st.json、st.exception。這些會作為元素渲染到頁面上，並且在「每次重跑都重新建立」的意義上跨重跑存在。st.exception 特別有用，因為它會在瀏覽器裡渲染完整 traceback，當經歷錯誤的人不是有終端存取權的人時，這是無價的。但要小心：你渲染的任何東西對該 session 的每個使用者都可見，所以千萬不要把金鑰、token 或個人資料倒進 st.write 除錯然後忘記移除。

要內化的心智分界是：`print` 和 `logging` 是給你——開發者——的，去伺服器的 stdout/stderr；st.* 顯示呼叫是給使用者的，經 delta 流去瀏覽器。把兩者混淆就會產生經典的「我加了 print 但甚麼都沒發生」困惑。一旦你內化指令碼是一個伺服器端程式、它通往瀏覽器的唯一通道是元素樹，除錯就變得直接：為自己記錄到終端，為使用者渲染到頁面，永遠不要假設一個會到達另一個。

## Key Takeaway

print and logging go to the server's stdout/stderr and never reach the browser, while st.* display calls go to the browser and never reach your terminal — keep the two channels straight and debugging stops being mysterious.

## Related Concepts
- Reading the Delta Stream: Why st.write Prints Nothing to Your Terminal
- Streamlit's Log Surface: What Appears in the Terminal, What Does Not, and Why

## Diagram
```mermaid
flowchart TD
    A[User action in browser] --> B[Streamlit reruns script on server]
    B --> C[print writes to stdout]
    B --> D[st calls build delta stream]
    D --> E[Browser renders elements]
    C --> F[Terminal or container logs]
    F --> G[Buffering may hide output]
    G --> H[Set PYTHONUNBUFFERED to see it]
    C --> I[Use logging to stderr instead]
```
