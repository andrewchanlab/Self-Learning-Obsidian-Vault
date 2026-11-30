---
title: "2026-11-24 - StreamLit - Learning Point 86"
tags:
  - learning
  - streamlit
created: 2026-11-24
---

# Third-Party Components: The Bridge Between Python and the Browser

## English

Streamlit's built-in elements cover a lot, but sometimes you need a map, a rich text editor, a canvas, or a specialised chart that no built-in primitive offers. That is where custom components come in: a component is a small front-end bundle (typically React or plain JavaScript) that Streamlit loads into an iframe, plus a Python wrapper that sends values in and receives values back. The protocol is bidirectional: Python calls the component with arguments, the browser renders, and the browser can send a value back that becomes the return value of your Python call on the next rerun.

Mechanically, a component is registered with a name and a path to its built front-end assets. When your script calls it, Streamlit serves those assets to the browser inside an iframe and establishes a channel for messages. The Python side declares the arguments it sends and the type of value it expects back; the front-end side uses a small helper library to receive those arguments and emit updates. Because everything crosses an iframe boundary, styling is isolated — your component cannot easily inherit the app's theme unless you explicitly pass theme values through — and the browser's same-origin rules shape what the component can access.

This isolation is both a blessing and a curse. It means a component cannot accidentally break the host page's layout or CSS, and it means a third-party component cannot reach into your app's DOM. But it also means you must design the data crossing the boundary carefully: large payloads (big DataFrames, images) cost serialisation time and memory, and complex objects may not survive the trip intact. Send the minimum needed, prefer simple JSON-friendly structures, and do heavy computation on the Python side rather than in the browser.

Lifecycle quirks matter. A component's state lives in the browser iframe, but the Python side only sees what the component chooses to send back. If the user interacts with the component and it does not emit an update, Python has no idea anything happened. Conversely, when the script reruns for an unrelated reason, the component receives new arguments and must decide whether to reset or preserve its internal state. Designing that contract explicitly — what counts as a change, what should reset — is where most component bugs live.

Finally, components are a dependency you take on. They may lag behind Streamlit versions, break on framework upgrades, or be unmaintained. Prefer well-known components, pin versions, and keep a fallback path (for example, degrade to a simpler built-in element if the component fails to load). The escape hatch is powerful, but it moves you from 'writing a script' back into 'maintaining a front-end', with all the build tooling and compatibility work that implies.

## 中文

Streamlit 內建元素覆蓋好多嘢，但有時你需要地圖、富文本編輯器、canvas，或者內建原語冇提供嘅專門圖表。呢個時候就要用 custom component：一個 component 係一小嚿前端 bundle（通常係 React 或者純 JavaScript），Streamlit 會將佢載入 iframe，再加一個 Python wrapper 負責送值入去同收值返嚟。協議係雙向嘅：Python 帶參數呼叫 component，瀏覽器渲染，瀏覽器可以送一個值返嚟，喺下一次重跑成為你 Python 呼叫嘅回傳值。

機制上，component 用一個名同一個已建置前端資源嘅路徑註冊。你腳本呼叫佢時，Streamlit 會喺 iframe 內將嗰啲資源送到瀏覽器，並建立訊息通道。Python 端宣告佢送咩參數、預期收返咩類型嘅值；前端就用一個細細嘅 helper library 接收參數同發出更新。因為所有嘢都跨 iframe 邊界，樣式係隔離嘅——除非你明確將主題值傳入去，否則 component 好難繼承 app 嘅主題——而瀏覽器嘅同源規則亦會限制 component 可以存取咩。

呢種隔離既係祝福亦係詛咒。好處係 component 唔會意外整爛宿主頁面嘅佈局或者 CSS，第三方 component 亦掂唔到你 app 嘅 DOM。但壞處係你要小心設計跨邊界嘅資料：大 payload（大 DataFrame、圖片）會花序列化時間同記憶體，複雜物件亦可能唔完整咁過關。只送最少需要嘅嘢，盡量用簡單 JSON 友善結構，重運算留喺 Python 端而唔係瀏覽器。

生命週期嘅怪癖好重要。component 嘅狀態住喺瀏覽器 iframe，但 Python 端只見到 component 選擇送返嚟嘅嘢。如果用戶同 component 互動而佢冇發出更新，Python 完全唔知發生咗事。反過來，當腳本因為無關原因重跑，component 會收到新參數，要決定重置定保留內部狀態。明確設計呢個 contract——咩算係變更、咩應該重置——就係大部分 component bug 嘅來源。

最後，component 係你承擔嘅依賴。佢哋可能落後於 Streamlit 版本、喺框架升級時壞掉，或者無人維護。優先揀知名 component、鎖定版本，並保留 fallback 路徑（例如 component 載入失敗就降級到較簡單嘅內建元素）。呢個逃生門好強大，但佢會令你由「寫腳本」返返去「維護前端」，連帶所有建置工具同相容性工作。

## Key Takeaway

Custom components trade framework simplicity for front-end maintenance, so design the Python–browser data contract explicitly and keep a fallback path.

## Related Concepts
- iframe isolation and theming
- Bidirectional component protocol

## Diagram
```mermaid
flowchart TD
    A[Python calls component] --> B[Streamlit serves assets]
    B --> C[Browser loads iframe]
    C --> D[Frontend receives args]
    D --> E[Frontend renders UI]
    E --> F[User interacts]
    F --> G[Frontend sends value]
    G --> H[Python gets return value]
```
