---
title: "2026-12-13 - StreamLit - Learning Point 141"
tags:
  - learning
  - streamlit
created: 2026-12-13
---

# The Widget Value Round Trip: What Happens Between a Click and Your Next Line of Code

## English

When a user drags a slider, the browser does not call your Python function directly. It sends a small message over the existing WebSocket connection describing which widget changed and what its new value is. On the server side, Streamlit matches that message to a widget identity, stores the new value, and then schedules a fresh script run. Your code never receives an event object; it simply runs again from the top, and the widget function call reads the stored value and returns it. This is why a slider's return value looks like a plain variable even though it originated in a browser event.

The matching step is where most surprises live. Streamlit builds a widget identity from the widget's type, its label, its key (if given), and a few other properties. If you place the same widget call inside a loop without unique keys, every iteration produces the same identity, and the framework cannot tell which one the user touched. The practical fix is to pass an explicit key that includes the loop variable, or to give each widget a distinct label. If the identity changes between runs, the old stored value is discarded and the widget falls back to its default, which is why renaming a label silently resets a user's choice.

There is also a timing subtlety: the value you read from a widget call reflects the state after the browser event, but only for widgets that have already been rendered in this run. If you read a widget's value before you create it, you get nothing useful. The idiom is to create the widget first, capture its return value into a local variable, and then use that variable downstream. Any code that runs before the widget call sees the previous run's data, not the current one.

Because the round trip is asynchronous, a fast typist can generate several events before the server finishes a run. Streamlit coalesces these: it will not start a new run while one is in progress, and it queues the latest state rather than replaying every keystroke. This is why a text input with a slow script behind it feels laggy but not chaotic. Understanding the queue helps you decide where to put expensive work, and it explains why a form submit button exists at all: it batches many widget updates into one event so the server only runs once.

If you want to inspect this behaviour, add a print of the widget's return value at the top of your script and watch the terminal as you interact. You will see the value arrive, then the run begin, then the value appear again in the next run. That loop, repeated many times per session, is the whole interaction model in miniature.

## 中文

當使用者拖動滑桿時，瀏覽器並不會直接呼叫你的 Python 函式。它會透過既有的 WebSocket 連線送出一則小訊息，說明哪個元件變了、新值是什麼。伺服器端收到後，會把這則訊息對應到某個元件身份，儲存新值，然後排定一次全新的指令碼執行。你的程式碼不會收到任何事件物件；它只是從頭再跑一次，而元件函式呼叫會讀出已儲存的值並回傳。這就是為什麼滑桿的回傳值看起來像普通變數，即使它其實源自瀏覽器事件。

最容易出意外的地方就是這個「對應」步驟。Streamlit 會用元件型別、標籤、key（若有提供）以及其他幾個屬性來建立元件身份。如果你在迴圈裡放同一個元件呼叫而沒有唯一的 key，每次迭代都會產生相同身份，框架就分不出使用者碰的是哪一個。實務上的解法是傳入包含迴圈變數的明確 key，或讓每個元件有截然不同的標籤。若身份在兩次執行之間改變，舊的儲存值就會被丟棄，元件退回預設值——這就是為什麼改個標籤會悄悄重設使用者的選擇。

還有一個時間上的微妙之處：你從元件呼叫讀到的值，反映的是瀏覽器事件之後的狀態，但只限於本次執行中已經渲染過的元件。如果你在建立元件之前就讀它的值，你什麼也拿不到。慣用寫法是先建立元件、把回傳值存進區域變數，再往下使用。任何在元件呼叫之前執行的程式碼，看到的是上一次執行的資料，而不是這一次的。

因為這個往返是非同步的，打字快的人可能在伺服器完成一次執行前就產生好幾個事件。Streamlit 會合併這些事件：它不會在一次執行進行中再啟動另一次，而是排入最新的狀態，而不是逐一重播每個按鍵。這就是為什麼背後有慢速指令碼的文字輸入框感覺遲鈍但不至於混亂。理解這個佇列能幫你決定把昂貴工作放在哪裡，也解釋了為什麼需要表單提交按鈕：它把多個元件更新批次成一個事件，讓伺服器只跑一次。

若你想觀察這個行為，在指令碼最上方印出元件的回傳值，然後一邊互動一邊看終端機。你會看到值先到達、執行開始、然後值在下次執行中再次出現。這個迴圈在每個工作階段中重複無數次，就是整個互動模型的縮影。

## Key Takeaway

A widget value is not passed to your code as an event; it is stored server-side, matched by identity, and read back on the next full script run.

## Related Concepts
- The Widget Identity System
- Session State

## Diagram
```mermaid
flowchart TD
    A[User changes widget in browser] --> B[Browser sends message over WebSocket]
    B --> C[Server matches message to widget identity]
    C --> D[Server stores new value]
    D --> E[Server schedules fresh script run]
    E --> F[Script runs again from top]
    F --> G[Widget call reads stored value]
    G --> H[Code uses returned value downstream]
```
