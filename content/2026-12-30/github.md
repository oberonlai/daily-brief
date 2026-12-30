# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-30

> 今日來源：GitHub Search（近 3 天新建 stars>50、近 14 天新建 stars>1000）、Show HN、WordPress／WooCommerce 主題搜尋。Trending 日／週榜今天沒有符合「30 天內新建」且未報過的專案。注意：近期 Search 榜有不少疑似刷星的假專案（破解／外掛盜版／越獄類），已全部排除。

## 1. Claude Code 團隊管理後台（Claudus 的雲端協作版）
- GitHub：https://github.com/HHAKOBIAN/claudus（建立 2026-12-28）
- 來源重點：開源桌面 GUI，包裝既有 Claude Code，可逐步檢視 agent／subagent、審查每次變更、同時跑多個 agent。v0.1。
- 為什麼值得做：Claude Code 使用者暴增，但團隊沒有「誰跑了什麼、花多少、改了什麼」的可視化。
- 產品構想：SaaS 團隊儀表板，收集各人 Claude Code session 紀錄（用量、PR、成本），提供審查佇列與規則（禁改檔案、預算上限）。
- 難度與切入點：中。先做單人 session 回放＋成本統計的 CLI hook，再賣團隊版。

## 2. 輕量 API 測試／文件工具（Transfuse 啟發）
- GitHub：https://github.com/s-kris/transfuse（建立 2026-12-29）
- 來源重點：1.8 MB API client，無需帳號，可匯入 Postman／Bruno collection。
- 為什麼值得做：Postman 強制登入與付費牆讓開發者不滿，遷移需求明確。
- 產品構想：把 collection 一鍵轉成可分享的互動式 API 文件頁＋ mock server 託管（按專案計價）。
- 難度與切入點：低～中。先做 Postman/Bruno → OpenAPI → 託管文件頁的轉換器。

## 3. 人機共編設計畫布 API（Bleed 啟發）
- GitHub：https://github.com/R44VC0RP/bleed（建立 2026-12-29）
- 來源重點：瀏覽器設計工具，版面、修圖、shader、程式碼在同一畫布，提供 llms.txt 讓 agent 直接操作檔案。
- 為什麼值得做：「agent 能讀寫的設計檔」是新需求，行銷素材可批次產出。
- 產品構想：行銷素材自動化 SaaS：品牌樣板＋資料表（商品、活動）→ agent 批次產出社群圖與廣告 banner。
- 難度與切入點：中高。先鎖定電商商品圖／社群貼文模板單一場景。

## 4. UI 文案審查 Skill → 產品文案 Lint 服務
- GitHub：https://github.com/rileycx/better-microcopy（建立 2026-12-29）
- 來源重點：單一 Markdown 的 agent skill，精簡按鈕、對話框、錯誤訊息文案但保留決策所需資訊。
- 為什麼值得做：UX 文案品質是 PR 審查常被忽略的環節，且可自動化。
- 產品構想：GitHub App／CI 檢查：PR 中新增的 UI 字串自動給出文案建議，支援繁中等在地語言風格與品牌用語表。
- 難度與切入點：低。先做 i18n JSON 字串掃描＋PR comment，繁中語氣庫當差異化。

## 5. 音樂分軌 API 服務（Stem Fission 啟發）
- GitHub：https://github.com/facebookresearch/stem-fission（建立 2026-12-23）
- 來源重點：Meta 研究的 SOTA 音源分離模型，把歌曲拆成人聲、貝斯、鼓與其他。Show HN 上榜。
- 為什麼值得做：翻唱、教學、短影音創作者需要乾淨分軌，現有服務品質／價格有落差。
- 產品構想：按分鐘計費的分軌 SaaS＋給音樂老師的「消除某聲部跟練」網頁工具。
- 難度與切入點：中。需 GPU 推論；先用 serverless GPU 做 MVP，先確認模型授權可商用。

## 6.【WP】AI 代理購物就緒度檢測（WooCommerce）
- GitHub：https://github.com/VisionAIx/agentrypoint（建立 2026-12-23）
- 來源重點：開源 CLI 與 MCP server，測試 AI agent 能否在 Shopify／WooCommerce 商店完成購買。
- 為什麼值得做：Agentic commerce 起步，店家不知道自己的店對 AI 代理是否友善。
- 產品構想：WooCommerce 外掛「AI 購物就緒度」：掃描結構化資料、結帳流程障礙，給分數與修正建議，並提供 agent 友善的產品 feed／MCP 端點。
- 難度與切入點：中。先做診斷報告（免費）導流到付費修復與 MCP 端點。

## 7.【WP】共享主機上的 PHP 內建 LLM 功能
- GitHub：https://github.com/zaber-dev/phpllm（建立 2026-12-21）
- 來源重點：在 PHP 內執行開源模型，支援 chat、串流、tools、結構化輸出與 embeddings，連共享主機也能跑。
- 為什麼值得做：多數 WP 站在共享主機，無法接外部 GPU 服務也不想把資料送出去；小模型足夠做分類、摘要、站內搜尋。
- 產品構想：離線 WP 外掛：自動標籤分類、留言垃圾過濾、語意站內搜尋，資料不離站，賣給重隱私的在地企業站。
- 難度與切入點：中高。先驗證共享主機效能與記憶體限制，只做 embeddings 站內搜尋一個功能。
