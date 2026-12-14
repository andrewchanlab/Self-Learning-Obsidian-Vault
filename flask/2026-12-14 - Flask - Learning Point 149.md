---
title: "2026-12-14 - Flask - Learning Point 149"
tags:
  - learning
  - flask
created: 2026-12-14
---

# Content-Length, Transfer-Encoding, and the Framing Problem Flask Inherits

## English

Every HTTP response has to answer a deceptively simple question: where does the body end? There are two mechanisms in HTTP/1.1 for answering it, and they interact badly if you get them wrong. The first is Content-Length, a header that states the body's size in bytes up front. The second is Transfer-Encoding: chunked, which says the body arrives in pieces, each prefixed by its size in hexadecimal, terminated by a zero-length chunk. The rule, per the HTTP specification, is that if both headers appear, Transfer-Encoding wins and Content-Length must be ignored — a rule that exists precisely because the ambiguity is exploitable. If a front-end proxy and a back-end server disagree about which header to trust, an attacker can smuggle a second request inside the first body. This class of bug is called request smuggling, and it is the reason servers are paranoid about framing.

Flask itself does not implement HTTP; Werkzeug does, and the actual socket work is done by the WSGI server underneath (Gunicorn, uWSGI, Waitress). What Flask controls is the response object it hands upward. When you return a plain string from a view, Flask wraps it in a Response and Werkzeug computes Content-Length from the encoded bytes. When you return a generator — the classic streaming pattern — Flask cannot know the total length, so the response has no Content-Length, and the WSGI server decides whether to use chunked encoding or simply close the connection to signal the end. That is why a streamed response sometimes appears in your browser all at once rather than progressively: an intermediary may be buffering it.

Here is a concrete trap. If you set Content-Length manually on a streamed response and get the byte count wrong, you can truncate your output or cause the client to hang waiting for bytes that never arrive. Worse, if you set it too small, the remaining bytes may be interpreted as the start of the next response on a keep-alive connection. The safe habit is: let Werkzeug compute Content-Length for anything you fully materialise in memory, and for generators, either omit it entirely or compute it from a source you genuinely trust (a file's stat size, a database count you have verified).

A second trap involves HEAD requests. Flask automatically answers HEAD by running your GET view and discarding the body, but keeping the headers — including Content-Length. This is correct and useful: a client can learn a resource's size without downloading it. But if your view does expensive work to produce a body that HEAD will throw away, you are paying for nothing. For large downloads, consider checking request.method early and returning an empty response with the right headers.

Finally, remember that Content-Length counts bytes, not characters. A UTF-8 string with accented characters or emoji is longer in bytes than in Python's len(). If you ever hand-compute a length, encode first: len(text.encode('utf-8')). Getting this wrong is a classic source of truncated responses that look fine in English and break in other languages.

## 中文

每個 HTTP 回應都要回答一個看似簡單、實則刁鑽的問題：body 在哪裡結束？HTTP/1.1 有兩套機制回答它，而兩者一旦用錯就會互相打架。第一套是 Content-Length，一個在開頭就宣告 body 位元組數的標頭。第二套是 Transfer-Encoding: chunked，意思是 body 分段送達，每段前面用十六進位標明長度，最後以一個長度為零的 chunk 收尾。根據 HTTP 規範，若兩個標頭同時出現，Transfer-Encoding 勝出，Content-Length 必須被忽略——這條規則之所以存在，正因為這種含糊可以被利用。若前端代理與後端伺服器對該信哪個標頭有分歧，攻擊者就可以把第二個請求偷渡進第一個 body 裡。這類漏洞叫請求走私（request smuggling），也正是伺服器對訊息框架（framing）如此神經質的原因。

Flask 本身不實作 HTTP；實作的是 Werkzeug，而真正的 socket 工作由底下的 WSGI 伺服器（Gunicorn、uWSGI、Waitress）完成。Flask 能控制的是它往上交出去的 response 物件。當你從 view 回傳一個普通字串，Flask 會把它包成 Response，Werkzeug 再依編碼後的位元組算出 Content-Length。當你回傳 generator——經典的串流寫法——Flask 無法得知總長度，於是回應沒有 Content-Length，由 WSGI 伺服器決定要用 chunked 編碼，還是乾脆關閉連線來表示結束。這就是為什麼串流回應有時在瀏覽器裡一次全部出現，而非逐步顯示：中間某個環節把它緩衝了。

具體的陷阱在此。如果你在串流回應上手動設定 Content-Length 又算錯位元組數，你可能會截斷輸出，或令客戶端一直等永遠不會來的位元組。更糟的是，若設得太小，剩下的位元組可能被當成 keep-alive 連線上「下一個回應」的開頭。安全的習慣是：凡是在記憶體中完整產生的內容，就讓 Werkzeug 算 Content-Length；至於 generator，要麼完全不設，要麼用你真正信得過的來源（檔案的 stat 大小、你核實過的資料庫計數）來計算。

第二個陷阱關於 HEAD 請求。Flask 會自動用你的 GET view 回應 HEAD，丟棄 body 但保留標頭——包括 Content-Length。這是正確且有用的：客戶端可以不下載就得知資源大小。但如果你的 view 為了產生一個 HEAD 會丟掉的 body 而做昂貴的工作，你就是白付成本。對於大型下載，可以考慮提早檢查 request.method，回傳帶正確標頭的空回應。

最後，記住 Content-Length 數的是位元組，不是字元。含有重音字母或 emoji 的 UTF-8 字串，位元組長度大於 Python 的 len()。如果你真的要手算長度，先編碼：len(text.encode('utf-8'))。算錯這一點，正是「英文看起來沒事、其他語言就爆掉」的經典截斷來源。

## Key Takeaway

Let Werkzeug compute Content-Length whenever the body is fully in memory; for streamed responses, omit it or derive it from a source you trust, and always count bytes rather than characters.

## Related Concepts
- Transfer-Encoding: chunked
- HTTP request smuggling

## Diagram
```mermaid
flowchart TD
    A[Flask View Returns Data] --> B{Plain String Or Generator}
    B -->|String| C[Response Has Content Length]
    B -->|Generator| D[No Content Length Known]
    C --> E[Werkzeug Sets Content Length]
    D --> F[WSGI Server Chooses Framing]
    F --> G[Chunked Encoding Or Close Connection]
    E --> H[Client Reads Exact Bytes]
    G --> H
```
