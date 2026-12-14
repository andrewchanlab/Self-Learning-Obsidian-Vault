---
title: "2026-12-13 - Flask - Learning Point 148"
tags:
  - learning
  - flask
created: 2026-12-13
---

# Reading Configuration Without Surprises: config.from_object, from_mapping, and the Load Order

## English

Flask's app.config is a dict-like object, so it is tempting to treat it as a plain dictionary you can populate however you like. But Flask's config has a load order, a set of defaults, and several loading methods with different semantics. Getting the order wrong is how production apps end up connecting to the development database.

When you create Flask(__name__), the config is pre-populated with sensible defaults: DEBUG is False, TESTING is False, SECRET_KEY is None, SESSION_COOKIE_NAME is 'session', and a handful of others. These defaults exist so that code reading config.get('X') never explodes. They are also why a missing SECRET_KEY produces a specific error at the moment you try to use sessions, rather than at startup — the key exists, it is just None.

Flask provides three main loading methods. config.from_object(obj) accepts a module path string or a class/object and copies every UPPERCASE attribute onto the config. This is how the common pattern of a config.py with DevelopmentConfig, TestingConfig, and ProductionConfig classes works. config.from_pyfile(path) reads a Python file and copies its UPPERCASE names. config.from_mapping(mapping) copies keys from any dict or keyword arguments. All three are applied in the order you call them, and later calls overwrite earlier ones. That last sentence is the whole game: if you call from_object(DefaultConfig) and then from_object(ProductionConfig), production wins. If you reverse the order, your production secrets get overwritten by defaults.

A subtlety with from_object: it only copies attributes that are uppercase. A lowercase attribute like secret_key = 'x' in your config class will be silently ignored. This is intentional — it lets you keep helper methods and constants in the same class without leaking them into config — but it is a frequent source of confusion when someone renames an attribute and the app mysteriously loses its setting.

Another subtlety: environment variables. Flask itself does not read environment variables into config automatically. The common pattern is to read os.environ in Python and pass values into from_mapping, or to use a library like python-dotenv to load a .env file before the app factory runs. The important discipline is to decide, explicitly, which settings come from code and which come from the environment, and to make the environment override the code — never the other way around. If your config code does config['DATABASE_URL'] = os.environ.get('DATABASE_URL', 'sqlite:///dev.db'), you have built a fallback. If it does config['DATABASE_URL'] = 'sqlite:///dev.db' after reading from_object, you have built a footgun. Read the order of your own assignments the way you read a recipe: the last line wins.

## 中文

Flask 的 app.config 是類似 dict 的物件，所以很容易把它當成普通字典，想怎麼填就怎麼填。但 Flask 的 config 有載入順序、有一組預設值，還有幾個語意不同的載入方法。順序搞錯，就是生產環境 app 連上開發資料庫的常見原因。

當你建立 Flask(__name__)，config 已經預先填入合理的預設值：DEBUG 是 False、TESTING 是 False、SECRET_KEY 是 None、SESSION_COOKIE_NAME 是 'session'，還有其他幾個。這些預設值的存在，是為了讓讀 config.get('X') 的程式碼永遠不會爆。它們也解釋了為何缺少 SECRET_KEY 時，錯誤會在你嘗試用 session 的那一刻才出現，而不是在啟動時——key 是存在的，只是值為 None。

Flask 提供三個主要載入方法。config.from_object(obj) 接受模組路徑字串或類別／物件，把每一個大寫屬性複製到 config。這就是常見的 config.py 裡有 DevelopmentConfig、TestingConfig、ProductionConfig 類別的模式。config.from_pyfile(path) 讀取一個 Python 檔案，複製它的大寫名稱。config.from_mapping(mapping) 從任何 dict 或關鍵字引數複製 key。三者都按你呼叫的順序套用，後面的呼叫會覆蓋前面的。最後這句就是重點：如果你先 from_object(DefaultConfig) 再 from_object(ProductionConfig)，生產環境勝出。如果你反過來，你的生產環境 secrets 就會被預設值覆蓋。

from_object 有個微妙之處：它只複製大寫屬性。在你的 config 類別裡寫 secret_key = 'x' 這種小寫屬性會被默默忽略。這是刻意的——讓你可以把輔助方法與常數放在同一個類別，而不會漏進 config——但當有人改了屬性名而 app 神秘地失去設定時，這就是常見的困惑來源。

另一個微妙之處：環境變數。Flask 本身不會自動把環境變數讀進 config。常見模式是在 Python 裡讀 os.environ 再傳入 from_mapping，或者用 python-dotenv 之類的函式庫在 app factory 執行前載入 .env 檔。重要的紀律是：明確決定哪些設定來自程式碼、哪些來自環境，並且讓環境覆蓋程式碼——永遠不要反過來。如果你的 config 程式碼寫 config['DATABASE_URL'] = os.environ.get('DATABASE_URL', 'sqlite:///dev.db')，你建立的是 fallback。如果它在 from_object 之後再寫 config['DATABASE_URL'] = 'sqlite:///dev.db'，你建立的是陷阱。像讀食譜一樣讀你自己賦值的順序：最後一行勝出。

## Key Takeaway

Config loading is last-write-wins, so load defaults first, environment overrides last, and remember from_object only copies uppercase names.

## Related Concepts
- app.config defaults
- twelve-factor configuration

## Diagram
```mermaid
flowchart TD
    A[Create Flask app] --> B[Defaults loaded]
    B --> C[from_object DefaultConfig]
    C --> D[from_object ProductionConfig]
    D --> E[Later overwrites earlier]
    E --> F[Production values win]
    B --> G[Only UPPERCASE copied]
    G --> H[Lowercase silently ignored]
```
