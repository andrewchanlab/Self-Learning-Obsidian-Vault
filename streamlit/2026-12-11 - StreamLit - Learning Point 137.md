---
title: "2026-12-11 - StreamLit - Learning Point 137"
tags:
  - learning
  - streamlit
created: 2026-12-11
---

# When the App Is Also the Notebook: Reproducibility and the Environment Trap

## English

Streamlit apps are usually born in a notebook or a local REPL, where the environment is whatever happened to be installed, the data files are wherever they were downloaded, and the random seed is whatever it was. Moving that code into a Streamlit app does not automatically make it reproducible, and the rerun model makes the gap more visible: a script that depends on ambient state will produce different results on different runs, and the user will see the difference immediately because the page re-renders in front of them.

The first source of non-determinism is the environment itself. A Streamlit app imports whatever modules are on the path, and a missing or differently-versioned package will either crash the app or, worse, silently change behaviour. The practical answer is a `requirements.txt` with pinned versions and an explicit Python version, plus a habit of importing lazily inside functions only when the import is genuinely optional. The app should fail loudly at startup if a required dependency is missing, not halfway through a rerun when a user clicks a button.

The second source is data. Reading a CSV from a relative path works on your machine and fails on a server; reading from a URL works until the URL changes or the network hiccups. If your app depends on external data, cache the fetch with `st.cache_data` and a sensible TTL, and make the failure mode explicit — show a clear error rather than an empty chart. Data that changes between reruns is a reproducibility bug even if the code is correct.

The third source is randomness. Any model that samples, any train/test split, any synthetic data generator needs a seed, and the seed needs to be either fixed or exposed as a widget so the user can reproduce a result. A Streamlit app that produces a different chart every rerun is confusing; one that produces the same chart with a visible seed control is trustworthy.

Finally, the app is often the only artefact that survives. The notebook that produced it, the ad-hoc script that cleaned the data, the manual step that downloaded the file — all of that context disappears when the app is deployed. Writing the pipeline as importable modules with tests, and treating the Streamlit script as a thin presentation layer over that pipeline, is what makes the app reproducible for the next person who has to debug it. Reproducibility is not a property of the code alone; it is a property of the code plus the environment plus the data plus the seed, and the script model will show you every place where one of those is missing.

## 中文

Streamlit 應用通常喺 notebook 或者本機 REPL 誕生，嗰度嘅環境係「咁啱裝咗乜就係乜」，資料檔喺「咁啱下載到邊就喺邊」，random seed 係「咁啱係幾就係幾」。將嗰啲程式碼搬入 Streamlit 應用唔會自動令佢可重現，而 rerun 模型會令個差距更明顯：一個倚賴環境狀態嘅腳本，喺唔同 run 會出唔同結果，而使用者會即刻見到，因為頁面就喺佢面前重新渲染。

第一個非確定性來源係環境本身。Streamlit 應用會 import 路徑上任何模組，一個缺少或者版本唔同嘅套件，一係令應用崩潰，一係更差——靜靜雞改變行為。實際答案係一個釘死版本嘅 `requirements.txt` 加一個明確嘅 Python 版本，再加一個習慣：只有當 import 真係可選嘅時候，先喺函數內部延遲 import。如果缺少必要依賴，應用應該喺啟動時大聲失敗，而唔係喺使用者撳掣、rerun 到一半先爆。

第二個來源係資料。由相對路徑讀 CSV 喺你部機得，喺伺服器就唔得；由 URL 讀得，直到 URL 變咗或者網絡窒一窒。如果你個應用倚賴外部資料，用 `st.cache_data` 加合理 TTL 快取個 fetch，並且令失敗模式明確——顯示清楚錯誤，而唔係一張空圖表。資料喺 rerun 之間改變，就算程式碼正確，都係可重現性 bug。

第三個來源係隨機性。任何會抽樣嘅模型、任何 train/test split、任何合成資料產生器都需要 seed，而個 seed 要一係固定，一係以 widget 形式暴露俾使用者重現結果。一個每次 rerun 都出唔同圖表嘅 Streamlit 應用令人困惑；一個出同一張圖、但有可見 seed 控制嘅就值得信賴。

最後，個應用往往係唯一留低嘅產物。產生佢嘅 notebook、清洗資料嘅臨時腳本、下載檔案嘅手動步驟——部署之後所有上下文都消失。將 pipeline 寫成可 import 嘅模組加測試，將 Streamlit 腳本當成薄薄嘅呈現層，先可以令下一個要 debug 嘅人重現到。可重現性唔係程式碼單獨嘅屬性；係程式碼加環境加資料加 seed 嘅屬性，而腳本模型會喺每一個缺少其中一項嘅地方顯示俾你睇。

## Key Takeaway

A Streamlit app is only as reproducible as its environment, data, and seeds — pin dependencies, cache external fetches, expose randomness, and keep the pipeline outside the script.

## Related Concepts
- requirements.txt and Python version pin
- Structuring apps as importable modules

## Diagram
```mermaid
flowchart TD
    A[Notebook or REPL code] --> B[Move into Streamlit app]
    B --> C[Ambient state still present]
    C --> D[Environment unpinned]
    C --> E[Data path or URL fragile]
    C --> F[Randomness unseeded]
    D --> G[Rerun shows different result]
    E --> G
    F --> G
    G --> H[Pin deps cache data seed random]
```
