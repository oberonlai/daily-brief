# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-26

> 今日提醒：近 3 天新建的高星榜有大量疑似刷星的盜版軟體／遊戲外掛 repo，已全部排除；以下只挑描述具體、可驗證的專案，星數僅供參考。

## 1. 本機 Scraper 變「AI 助理可呼叫的資料擷取服務」
- GitHub：https://github.com/Abomination81/magic-scraper（建立 2026-12-24）
- 來源重點：本機 Python 爬蟲，可輸出 JSON／CSV、追蹤商品欄位、可續傳中斷的收集，也能給 AI 助理使用。
- 為什麼值得做：中小電商、比價、選品需求固定存在，但不想自己維護爬蟲與排程。
- 產品構想：雲端託管版「商品欄位監控」：貼網址、選欄位、每日輸出表格／Webhook，並提供 MCP 介面給 AI 助理查詢。
- 難度與切入點：中。先做「競品價格＋庫存監控」單一場景，收費按監控網址數。注意目標網站條款與 robots。

## 2. MCP 伺服器管理中樞（團隊版）
- GitHub：https://github.com/nugroho-jose/mcp-hub（建立 2026-12-22）
- 來源重點：桌面 App，在一個視窗連接 AI 用戶端與多個 MCP server 並管理工具。
- 為什麼值得做：MCP server 愈裝愈多，團隊沒有統一的權限、金鑰與使用紀錄管理。
- 產品構想：雲端 MCP Gateway SaaS：集中存放金鑰、依成員設定可用工具、稽核紀錄與用量帳單。
- 難度與切入點：中高。先做「共用金鑰＋工具白名單＋日誌」三件事，賣給 5–20 人的 AI 小團隊。

## 3. AI 工廠（Agent 做事、人決策）流程看板
- GitHub：https://github.com/AgentlyLabs/OpenFactory（建立 2026-12-24）
- 來源重點：定義「agent 執行、人類決策」的六個構件，從軟體開發流程開始，能建置、測試並呈現運作狀況。
- 為什麼值得做：企業導入 agent 後最缺的是「哪些要人批、哪些自動」的可視化與核可流程。
- 產品構想：Agent 工作流核可中心：agent 產出待審項目，人在看板上批准／退回，附成本與成功率報表。
- 難度與切入點：中。先對接 GitHub PR 與工單，做「待人工核可佇列」單一功能。

## 4. 螢幕錄製＋自動美化的輕量替代品
- GitHub：https://github.com/rammcodes/rust-studio（建立 2026-12-25）
- 來源重點：以 Rust 做的 Screen Studio 替代品，自動縮放、平滑游標的精緻螢幕錄影。
- 為什麼值得做：SaaS 產品 demo、教學影片需求大，Screen Studio 只支援 Mac 且收費。
- 產品構想：Windows／瀏覽器版「產品 Demo 錄製＋自動剪輯」，一鍵輸出附中文字幕的短片與分享連結。
- 難度與切入點：中高。先做瀏覽器擴充套件版＋雲端轉檔，收費按輸出分鐘數。

## 5. 瀏覽器離線 3D 特效編輯器 → 遊戲／廣告素材 SaaS
- GitHub：https://github.com/HarukiExplorer/TsubuNova（建立 2026-12-15）
- 來源重點：離線瀏覽器 3D 粒子／Shader 特效編輯器，可匯出 Unreal、Unity、Godot 或 PNG 序列，可選用 MCP 讓 AI 操作。
- 為什麼值得做：獨立遊戲與短影音創作者需要特效素材，但不想學複雜工具。
- 產品構想：特效素材市集＋「用文字描述就生成粒子特效」服務，輸出可直接放進引擎的檔案。
- 難度與切入點：高。先做素材包販售與模板，驗證需求後再做 AI 生成。

## 6.【WP】對 AI 爬蟲設陷阱的 WordPress 防護外掛
- GitHub：https://github.com/vzdr/cantic-maze（建立 2026-12-24）
- 來源重點：不告知地把 AI agent 與掃描器引入假內容迷宮，支援 WordPress／PHP、Node、Cloudflare Workers。
- 為什麼值得做：內容站長普遍不滿 AI 爬蟲白嫖內容，現有做法多為單純封鎖。
- 產品構想：WP 外掛「AI 爬蟲管理員」：偵測、分流、顯示被抓取次數報表，付費版提供黑名單自動更新與授權收費（pay-per-crawl）。
- 難度與切入點：低到中。先做偵測報表＋一鍵封鎖／導向，再加雲端黑名單訂閱。

## 7.【WP】WordPress → 靜態 Astro／Cloudflare 遷移服務
- GitHub：https://github.com/beehexacorp/wp2cf（建立 2026-11-29）
- 來源重點：Agent Skill，將 WP 站遷成 Cloudflare Workers 上的靜態 Astro，保留所有 URL、外觀一致，並做視覺差異比對。
- 為什麼值得做：許多展示型網站被主機與維護費拖累，靜態化需求明確。
- 產品構想：「WP 站靜態化遷移」定價服務：自動遷移＋視覺比對報告＋表單／搜尋替代方案，月費維護。
- 難度與切入點：中。先鎖定以文章與形象頁為主、不含會員／購物車的站，接案式起步。

---
掃過未採用：fursonek/smooth、hybrid-cls-v2、dormer、mcp-cli、make-mcp、vetter 等（星數異常或與主題關聯弱）。
