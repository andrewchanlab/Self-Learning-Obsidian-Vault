---
title: "2026-11-30 - StreamLit - Learning Point 105"
tags:
  - learning
  - streamlit
created: 2026-11-30
---

# Streamlit's Built-In Audio, Video, and Image Elements: The Binary Payload Path

## English

Most Streamlit elements send small JSON-friendly values to the browser. But st.image, st.audio, and st.video are different: they deal with bytes, and bytes do not travel well inside a JSON delta. When you call st.image(pil_image), Streamlit must serialise the image into a format the browser can render (typically PNG or JPEG), attach it as a media file, and send the browser a URL that points back at the Streamlit server. That URL is not a public CDN link — it is a signed, session-scoped endpoint served by the same process that runs your script. Understanding this path explains a few real behaviours: why very large images feel slow even on localhost, why the browser can cache an image across reruns if the bytes are unchanged, and why st.image with a URL string behaves differently from st.image with a PIL object. The URL form makes the browser fetch the bytes directly from whatever host you named; the object form makes Streamlit carry the bytes through its own media endpoint. The same applies to st.audio and st.video, which accept a file path, raw bytes, or a NumPy array of samples. If you pass a path, Streamlit reads and serves the file; if you pass bytes, it holds them in memory. This is why serving a 200 MB video from st.video is a bad idea on a small container: the bytes live in your Python process until the session ends, and every new session that loads the page may trigger another read. The practical takeaway is to prefer URLs or pre-compressed assets when files are large, and to remember that media elements are the one place where Streamlit's 'just send a small value' model breaks down and real binary data crosses the wire.

## 中文

大部分 Streamlit 元素都係將細細粒、JSON 友善嘅值送去瀏覽器。但 st.image、st.audio、st.video 就唔同：佢哋處理嘅係 bytes，而 bytes 放喺 JSON delta 入面係唔啱嘅。當你呼叫 st.image(pil_image)，Streamlit 要將張圖序列化成瀏覽器畫得出嘅格式（通常係 PNG 或 JPEG），再當佢係一個 media 檔案附加埋，然後送一條指返去 Streamlit 伺服器嘅 URL 俾瀏覽器。呢條 URL 唔係公開 CDN 連結——佢係一條簽名咗、綁死喺 session 嘅端點，由跑你 script 嘅同一個 process 提供。明白呢條路徑就解釋到幾個真實行為：點解好大張圖就算喺 localhost 都覺得慢、點解如果 bytes 冇變瀏覽器可以跨 rerun 快取張圖、以及點解用 URL 字串呼叫 st.image 同用 PIL 物件係兩回事。URL 形式係叫瀏覽器直接去你指定嘅 host 攞 bytes；物件形式係叫 Streamlit 自己經佢個 media 端點孭住啲 bytes 行。st.audio 同 st.video 一樣，佢哋收檔案路徑、原始 bytes、或者一串 NumPy 音訊樣本。你俾路徑，Streamlit 就讀檔再 serve；你俾 bytes，佢就將啲 bytes 揸喺記憶體。所以喺細 container 上面用 st.video serve 一條 200 MB 片係餿主意：啲 bytes 會喺你個 Python process 度住到 session 完，而且每個新 session 載入頁面都可能再讀一次。實用結論係：檔案大就盡量用 URL 或者預先壓縮好嘅素材，同時要記住 media 元素係 Streamlit「淨係送細細粒值」模型崩塌嘅唯一位置，真正嘅二進位資料就係喺呢度過線。

## Key Takeaway

Media elements are the one place where Streamlit ships real binary payloads through its own session-scoped endpoints, so large files cost memory and bandwidth in ways small JSON values never do.

## Related Concepts
- The Streamlit Wire Protocol
- Streamlit's Data Model: What 'Sending Data to the Browser' Actually Costs

## Diagram
```mermaid
flowchart TD
    A[Python script calls st.image] --> B[Streamlit serializes bytes]
    B --> C[Media file attached]
    C --> D[Signed session scoped URL]
    D --> E[Browser requests URL]
    E --> F[Streamlit server serves bytes]
    F --> G[Browser renders media]
    B --> H[URL string bypasses server]
```
