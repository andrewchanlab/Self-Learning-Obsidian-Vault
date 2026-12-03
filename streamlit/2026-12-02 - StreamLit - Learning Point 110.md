---
title: "2026-12-02 - StreamLit - Learning Point 110"
tags:
  - learning
  - streamlit
created: 2026-12-02
---

# Structuring Streamlit Apps as Importable Modules: The `if __name__ == '__main__'` Pattern and Its Consequences

## English

Streamlit executes your entry script top to bottom on every rerun, but it does not execute it as `__main__` in the way a normal Python script is executed. This small detail has large consequences for how you should structure a codebase. When you write `streamlit run app.py`, Streamlit runs the file through its own runner rather than the standard `python` entry point, and the module's `__name__` is not `'__main__'`. A guard like `if __name__ == '__main__':` around your `st.title(...)` calls will therefore never fire, and your app will render an empty page.

The idiomatic fix is to put the app's logic in a function — commonly called `main()` — and call it unconditionally at module level, or to keep the entry file thin and import the real app from a package. The `main()` pattern is valuable for a second reason: it makes the app importable by test tools such as `AppTest`, which can load a script and drive it without a browser. If your entire app is a flat sequence of `st.` calls at module scope, testing it means executing the whole thing; if it is wrapped in a function, you have a seam to work with.

Importing your own modules from a Streamlit app has its own trap. Because the script reruns on every interaction, any module-level side effect in an imported module runs only once (imports are cached in `sys.modules`), but any function you call from that module runs on every rerun. This asymmetry is a common source of bugs: a database connection created at import time is shared across users in ways you did not intend, while a connection created inside a function is recreated on every interaction. Neither is obviously right; the correct answer depends on whether the resource is safe to share and whether it is expensive to build, which is exactly what `st.cache_resource` is for.

A related structural question is where configuration lives. If you read environment variables or `st.secrets` at module import time, that read happens once per process, which is usually what you want. If you read them inside a function that reruns, you pay the cost on every interaction and you may pick up changes mid-session in ways that surprise you. Making the timing explicit — module scope for process-lifetime facts, function scope for per-interaction facts, cache decorators for expensive shared resources — turns a vague sense of 'Streamlit is weird' into a clear mental model.

Finally, structuring as modules makes the rerun model cheaper to reason about. A monolith script grows until every rerun re-executes hundreds of lines; a package with a thin entry point lets you control what runs on each interaction and what runs once. The discipline is not about elegance for its own sake; it is about matching the structure of your code to the lifecycle Streamlit actually gives you.

## 中文

Streamlit 喺每次重跑都會由頭到尾執行你嘅入口腳本，但佢唔會好似普通 Python 腳本咁以 `__main__` 身分執行。呢個細節睇落好細，但對你點組織程式碼庫有重大後果。當你寫 `streamlit run app.py`，Streamlit 會透過佢自己嘅 runner 執行呢個檔案，而唔係標準嘅 `python` 入口點，所以模組嘅 `__name__` 唔係 `'__main__'`。因此，圍住你 `st.title(...)` 呼叫嘅 `if __name__ == '__main__':` 守衛永遠都唔會觸發，而你嘅應用就會渲染出一個空白頁。

慣常嘅修正方法係將應用邏輯放入一個函數——通常叫 `main()`——並且喺模組層級無條件呼叫佢，或者保持入口檔案精簡，由一個套件匯入真正嘅應用。`main()` 模式有第二個價值：佢令應用可以被 `AppTest` 等測試工具匯入，喺冇瀏覽器嘅情況下載入腳本並驅動佢。如果你整個應用就係模組層級一連串平鋪直敘嘅 `st.` 呼叫，測試佢就等於執行成個程式；如果佢被包裝成一個函數，你就有一個可以操作嘅接縫。

由 Streamlit 應用匯入你自己嘅模組有佢自己嘅陷阱。因為腳本喺每次互動都會重跑，被匯入模組入面任何模組層級嘅副作用只會執行一次（匯入會被快取喺 `sys.modules`），但你由嗰個模組呼叫嘅任何函數就會喺每次重跑執行。呢個不對稱係好多 bug 嘅常見來源：一個喺匯入時建立嘅資料庫連線會以你唔預期嘅方式跨用戶共用，而一個喺函數內部建立嘅連線就會喺每次互動重新建立。兩者都唔係明顯正確；正確答案取決於該資源係咪可以安全共用，以及建立佢係咪昂貴——而呢個正正就係 `st.cache_resource` 嘅用途。

另一個相關嘅結構問題係設定放喺邊。如果你喺模組匯入時讀取環境變數或者 `st.secrets`，嗰次讀取每個程序只會發生一次，通常就係你想要嘅。如果你喺一個會重跑嘅函數內部讀取，你就會喺每次互動付出成本，而且可能會喺工作階段中途以令你意外嘅方式接收到變更。將時機明確化——程序壽命嘅事實放喺模組層級、每次互動嘅事實放喺函數層級、昂貴嘅共用資源用快取裝飾器——就可以將「Streamlit 好怪」嘅模糊感覺變成清晰嘅心智模型。

最後，以模組方式組織令重跑模型更容易推理。一個單體腳本會不斷增長，直到每次重跑都重新執行幾百行；一個有精簡入口點嘅套件就可以讓你控制每次互動執行咩、邊啲只執行一次。呢種紀律唔係為咗優雅而優雅；而係要令你程式碼嘅結構配合 Streamlit 實際俾你嘅生命周期。

## Key Takeaway

Streamlit never runs your entry file as `__main__`, so wrap app logic in a `main()` function — which also gives tests and imports a clean seam.

## Related Concepts
- AppTest script loading
- st.cache_resource for shared resources

## Diagram
```mermaid
flowchart TD
    A[streamlit run app py] --> B[Streamlit runner executes script]
    B --> C{Module name is main}
    C -->|No| D[Main guard never fires]
    D --> E[Empty page rendered]
    C -->|Fix| F[Wrap logic in main function]
    F --> G[Call main unconditionally]
    G --> H[App renders and is testable]
```
