# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-20

> 今天 Trending 日／週榜與 Show HN 幾乎都是已報過或老牌專案，主要來源為近 3～14 天新建的 Search 結果。已刻意略過星數灌水、行銷導流類 repo。

## 1. Agent Readiness 掃描 SaaS：讓網站被 AI agent「找得到、用得到」
- GitHub：https://github.com/agentrail-co/agentrail （建立 2026-12-13，171★，Apache-2.0）
- **來源重點：** 開源 Agent Experience（AX）平台，含 139 項檢查的本地 Readiness CLI／GitHub Action、跨介面 SDK、自架 agent 模擬。
- **為什麼值得做：** 網站愈來愈多流量來自 AI agent，但中小企業完全不知道自己的站對 agent 友善不友善（llms.txt、結構化資料、API 文件、MCP）。
- **產品構想：** 繁中版「AI 可見度健檢」：輸入網址，產出 agent 可讀性分數＋修復清單，月付追蹤變化。
- **難度與切入點：** 中。先包裝現成 CLI 做網頁報告，再賣月度追蹤與修復服務。

## 2. 遠端 AI 機器租用：給測試團隊的 agent 沙盒
- GitHub：https://github.com/LambdaTest/embody （建立 2026-12-14，111★，Apache-2.0）
- **來源重點：** 透過一個 MCP server 讓 agent 租用真實 iPhone／Android／macOS VM／Linux／雲端 Chrome，用完即抹除。
- **為什麼值得做：** 「讓 agent 跑真機測試」需求上升，但大廠方案偏貴、偏企業。
- **產品構想：** 針對台灣 App／電商小團隊的「真機驗收 agent」：上傳 APK／網址，agent 照測試腳本跑流程並回傳截圖報告。
- **難度與切入點：** 中高。不自建機房，先接 Embody／BrowserStack 類 API，賣「測試流程＋報告」。

## 3. 個人站長多站工作台（SaaS 化版本）
- GitHub：https://github.com/Jingran96/jr-agent （建立 2026-12-17，106★，AGPL-3.0）
- **來源重點：** 給「一個人經營多個網站」的本地工作台：彙整訂單／流量／搜尋點擊，隨手記交給 AI 整理成待辦，Codex／Claude Code 可從 CLI 領待辦。
- **為什麼值得做：** 接案者、站長、多品牌經營者都有「多站數據散落」的痛點；本地版門檻高，託管版有空間。
- **產品構想：** 託管版「多站晨報＋待辦」：串 GA／GSC／WooCommerce／Stripe，每天自動生成站點待辦並可交給 agent 執行。
- **難度與切入點：** 中。注意 AGPL，需自行重寫或遵守授權；先做 GSC＋WooCommerce 兩個串接。

## 4. Rust 替代軟體的「應用商店」與目錄站
- GitHub：https://github.com/rustyardorg/rustyard （建立 2026-12-14，646★，MIT）
- **來源重點：** 專門收錄「用 Rust 寫的替代品」（Zed、ripgrep、RustDesk 等）的 app store＋套件管理，附 MCP server 與 REST API。
- **為什麼值得做：** 「找某工具的輕量／開源替代品」是穩定的搜尋需求；策展＋比較內容可累積 SEO。
- **產品構想：** 繁中「開源替代品導航」：依用途、取代的商業軟體分類，附安裝指令、授權、企業採購建議，並提供 MCP 讓 agent 查詢。
- **難度與切入點：** 低～中。先做內容目錄站，再加企業導入顧問或贊助版位。

## 5. 技術圖表模板 API／Agent Skill 商品化
- GitHub：https://github.com/tonyzedginidze/svgdiagram （建立 2026-12-14，164★，AGPL-3.0＋Free Outputs）
- **來源重點：** 1,073 套 SVG 圖表模板，AI agent 用 JSON 即可本地渲染；提供 CLI、stdio MCP、Agent Skill、JS SDK，零 API key。
- **為什麼值得做：** 技術文件、簡報、教學都要圖，但 agent 畫圖常常不穩；模板化＝可控輸出。
- **產品構想：** 繁中／中文字型優化的「文件配圖產生器」，整合進 Notion／GitHub README／部落格，按輸出量計費。
- **難度與切入點：** 低～中。先做中文字型與台灣常見流程圖模板包，賣給技術部落客與顧問。

## 6.【WP】舊站退役成靜態封存服務
- GitHub：https://github.com/ulfben/wp-static-archive （建立 2026-12-03，64★，MIT）
- **來源重點：** CLI 工具，把要退役的 WordPress 站轉成純 HTML 資料夾，修復外掛造成的破損、替換 Flash／舊 jQuery 外掛，並可在原網址無縫換上封存版。
- **為什麼值得做：** 活動站、結案專案站、舊品牌站很多不想再維護，但又不想壞連結或被入侵；靜態化可省主機費與資安風險。
- **產品構想：** 「WP 舊站封存」代工服務／SaaS：輸入網址，產出可驗證的靜態封存包＋301 對照表，一次性收費或年費託管。
- **難度與切入點：** 中。目前只有 CLI 且需 shell，先做代工服務累積案例，再產品化成上傳備份即可處理的流程。

## 7.【WP】WooCommerce 商品圖自架去背外掛
- GitHub：https://github.com/syedowaisalishah/OS-bg-remover （建立 2026-12-16，6★，授權標示未明）
- **來源重點：** 自架 U²-Net Lite 去背，支援批次、WooCommerce 單品圖庫預覽→排程處理→可還原原圖，並有 API。
- **為什麼值得做：** 電商商品圖統一白底是高頻需求，現有 SaaS 多按張收費且圖片外流；自架版有隱私與成本優勢。
- **產品構想：** 自己做一個更穩的 WooCommerce 外掛：批次去背、統一背景、WebP 轉檔、一鍵還原，賣年授權；進階版提供代跑雲端 GPU。
- **難度與切入點：** 中。此 repo 星數低、授權不明，僅作為需求驗證；請自行實作，不要直接搬程式碼。
