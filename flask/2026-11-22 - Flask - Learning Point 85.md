---
title: "2026-11-22 - Flask - Learning Point 85"
tags:
  - learning
  - flask
created: 2026-11-22
---

# Environment Variables, Config Classes, and the Twelve-Factor Habit

## English

Flask's config object is a dict-like attribute bag on the app: app.config["SECRET_KEY"], app.config["SQLALCHEMY_DATABASE_URI"], and so on. The naive approach is to hardcode values in the module, which works until you need the same code to talk to a SQLite file on your laptop and PostgreSQL in staging. The moment you have two environments you have a configuration problem, and the standard answer in the Python ecosystem is: read from environment variables, with sensible defaults for development only. os.environ.get("DATABASE_URL", "sqlite:///local.db") is the shape of it, and it means the same code runs everywhere while the environment supplies the differences.

The next step up is config classes. You define a base Config class with shared settings, then DevelopmentConfig, TestingConfig, and ProductionConfig subclasses that override what differs. In an application factory you pick one based on an environment variable — you have to define your own, such as APP_ENV, because the old FLASK_ENV switch was deprecated in Flask 2.2 and removed in Flask 2.3 — and call app.config.from_object(ProductionConfig). Flask also supports app.config.from_envvar("MYAPP_SETTINGS") which loads a Python file whose path is in an environment variable, and app.config.from_pyfile("settings.cfg") for a file in the instance folder. The instance folder is a Flask convention: a directory outside the package, usually named instance/, that is not checked into version control and is the right place for secrets and local databases. Flask creates it lazily and exposes its path as app.instance_path.

Secrets deserve special care. The SECRET_KEY signs session cookies, so if it leaks, an attacker can forge a session and impersonate any user. It must never be committed to git, never be in a default value in code, and never be the same across environments. In development, generating a random key at startup is fine because sessions do not need to survive a restart; in production, the key must be stable across restarts and across all workers, so it has to come from the environment or a secrets manager. A common mistake is to generate the key at import time in production — every worker gets a different key, sessions break randomly, and the bug looks like 'users get logged out intermittently'.

The Twelve-Factor App methodology, which Flask's conventions echo, says: store config in the environment, not in code; treat backing services (databases, caches, queues) as attached resources identified by a URL; and keep strict separation between build, release, and run stages. In practice this means your Dockerfile or systemd unit injects DATABASE_URL, SECRET_KEY, and REDIS_URL, and your code has no knowledge of which environment it is in beyond 'these variables are set'. The payoff is that promoting a build from staging to production is a configuration change, not a code change, and rollback is just restoring the old environment.

A final habit: validate configuration at startup and fail loudly. If SECRET_KEY is missing in production, raise an error in the factory rather than starting with a default. A Flask app that boots successfully with a placeholder secret is a security incident waiting for a quiet Tuesday. Print a one-line summary of non-secret config (database host, debug flag, environment name) at startup so that when something goes wrong, the log tells you which configuration was actually loaded.

## 中文

Flask 的 config 物件是掛在應用上、像 dict 的屬性袋：app.config["SECRET_KEY"]、app.config["SQLALCHEMY_DATABASE_URI"] 等等。天真的做法是把值寫死在模組裡，這在只需要一種環境時可行，直到你需要同一份程式碼在筆電上連 SQLite 檔、在預備環境連 PostgreSQL。當你有兩個環境的那一刻，你就有了設定問題，而 Python 生態圈的標準答案是：從環境變數讀取，只在開發時給合理的預設值。os.environ.get("DATABASE_URL", "sqlite:///local.db") 就是它的形狀，這意味著同一份程式碼到處都能跑，差異由環境提供。

再進一步是設定類別。你定義一個基礎 Config 類別放共用設定，然後用 DevelopmentConfig、TestingConfig 與 ProductionConfig 子類別覆寫不同之處。在應用工廠裡，你依環境變數挑一個——因為舊有的 FLASK_ENV 開關喺 Flask 2.2 已被棄用、Flask 2.3 更被移除，所以你必須自訂一個（例如 APP_ENV）——然後呼叫 app.config.from_object(ProductionConfig)。Flask 也支援 app.config.from_envvar("MYAPP_SETTINGS")，它會載入路徑放在環境變數裡的 Python 檔，以及 app.config.from_pyfile("settings.cfg") 載入 instance 資料夾裡的檔案。instance 資料夾是 Flask 的慣例：一個在套件之外、通常命名為 instance/ 的目錄，不納入版本控制，是放祕密與本機資料庫的正確位置。Flask 會延遲建立它，並把路徑暴露為 app.instance_path。

祕密需要特別小心。SECRET_KEY 用來簽署 session cookie，所以一旦洩漏，攻擊者就能偽造 session 冒充任何使用者。它絕不能提交進 git、絕不能在程式碼裡有預設值、絕不能在各環境間相同。在開發時，啟動時產生隨機金鑰沒問題，因為 session 不需要撐過重新啟動；在正式環境，金鑰必須在重新啟動之間、在所有 worker 之間保持穩定，所以它必須來自環境或祕密管理器。常見的錯誤是在正式環境於 import 時產生金鑰——每個 worker 拿到不同的金鑰，session 隨機失效，而這個錯誤看起來像「使用者會間歇性被登出」。

Twelve-Factor App 方法論呼應了 Flask 的慣例，它說：把設定存在環境裡，不要存在程式碼裡；把後端服務（資料庫、快取、佇列）當成以 URL 識別的附加資源；並嚴格區分建置、發佈與執行階段。實務上這意味著你的 Dockerfile 或 systemd unit 注入 DATABASE_URL、SECRET_KEY 與 REDIS_URL，而你的程式碼除了「這些變數有設定」之外，對自己身處哪個環境一無所知。回報是：把建置從預備環境晉升到正式環境只是設定變更而非程式碼變更，而回滾只是還原舊的環境。

最後一個習慣：在啟動時驗證設定並大聲失敗。如果正式環境缺少 SECRET_KEY，就在工廠裡拋出錯誤，而不是帶著預設值啟動。一個用佔位祕密就能成功開機的 Flask 應用，是一場等著在某個安靜星期二發生的安全事故。啟動時印出一行非祕密設定的摘要（資料庫主機、除錯旗標、環境名稱），這樣出問題時，日誌會告訴你實際載入的是哪份設定。

## Key Takeaway

Read configuration from the environment, layer it through config classes in a factory, keep secrets out of code and stable across workers, and validate at startup so misconfiguration fails loudly.

## Related Concepts
- Twelve-Factor App configuration
- Application factory pattern

## Diagram
```mermaid
flowchart TD
    A[App Config] --> B[Read Environment Variables]
    B --> C[Defaults for Development]
    A --> D[Config Classes]
    D --> E[Base Config]
    D --> F[Development Config]
    D --> G[Testing Config]
    D --> H[Production Config]
    H --> I[Secrets from Instance Folder]
```
