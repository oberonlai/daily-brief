# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-29

> 本日只收建立 30 天內的新 repo。WP 相關新 repo 不是已報過就是 exploit／PoC，故 WP 角度併入各則。

## 1. 可回溯的桌面 Agent 操作稽核 SaaS
- GitHub：https://github.com/sherwinvishesh/bungee（建立 2026-12-23，約 694★）
- 來源重點：開源桌面 agent，說出任務就在你的 App 裡執行，並可「倒帶」還原。
- 為什麼值得做：computer-use agent 最大阻力是「怕它亂改」，可回溯是企業採用的門檻。
- 產品構想：團隊版 agent 操作紀錄／審核／一鍵還原平台，附操作時間軸與合規報表。
- 難度與切入點：中。先做紀錄檢視器與 Slack 核准流程，再接多種 agent。

## 2. 輕量 PostHog 替代品：中小站分析＋錯誤追蹤（Cloudflare Workers）
- GitHub：https://github.com/every-app/openhawk（建立 2026-12-28，約 166★）
- 來源重點：自稱比 PostHog 便宜 10 倍、易自架，跑在 Cloudflare Workers，內建 MCP。
- 為什麼值得做：小團隊要分析但不想付大平台費用，MCP 讓 AI 可直接問數據。
- 產品構想：託管版「一鍵部署＋台灣在地支援」，並提供 WP 外掛，一行安裝追蹤與前端錯誤回報（WP 角度）。
- 難度與切入點：低～中。以託管＋WP 外掛包裝，賣給 WooCommerce 店家。

## 3. 表格抽取 API／Zapier 節點（HTML／PDF 表格 → JSON）
- GitHub：https://github.com/context-dot-dev/tablextract（建立 2026-12-27，約 150★）
- 來源重點：39 KB 模型、離線、免 API key，把雜亂 HTML 與文字 PDF 表格轉乾淨 JSON。
- 為什麼值得做：報價單、對帳單、規格表處理是剛需，離線＝隱私賣點。
- 產品構想：拖放上傳 PDF／貼網址 → JSON／Sheets，提供 API 與 Make／n8n 節點。
- 難度與切入點：低。先做發票／報價單垂直模板，掃描 PDF 另加 OCR 當加價項目。

## 4. Coding Agent 安全閘道（密鑰遮蔽／成本控管／MCP 掃描）
- GitHub：https://github.com/yanstd888/bloodwall（建立 2026-12-28，約 31★，早期）
- 來源重點：置於 coding agent 與模型之間，做密鑰遮蔽、憑證守衛、MCP 掃描、成本上限。
- 為什麼值得做：團隊導入 Claude Code／Codex 後，外洩與帳單失控是 IT 主要擔憂。
- 產品構想：團隊集中式 agent gateway，提供政策、用量儀表板與稽核報表。
- 難度與切入點：中。早期專案，建議只借鑑概念，自己用 proxy 實作，先做成本上限與密鑰偵測。

## 5. 中文／多語「去 AI 味」寫作檢測與潤飾（含 WP 區塊編輯器外掛）
- GitHub：https://github.com/farrashaykar/not-just-x（建立 2026-12-28，約 633★）
- 來源重點：anti-slop／humanizer skill，支援英文、印尼文、中文（beta），保留事實與語氣。
- 為什麼值得做：內容站與電商文案普遍有 AI 味問題，繁中市場工具少。
- 產品構想：繁體中文 AI 味檢測＋改寫 SaaS，並做 WP 編輯器側欄外掛，發文前打分數（WP 角度）。
- 難度與切入點：低～中。先做繁中規則與評分，再接 LLM 改寫。

## 6. 儀器／硬體測試自動化的 MCP 工作台（垂直 SaaS）
- GitHub：https://github.com/Zeloc-Studio/Zeloc-IM-Studio（建立 2026-12-27，約 95★）
- 來源重點：開源儀器控制與自動化測試平台，支援示波器、電源、可視化工作流與 MCP。
- 為什麼值得做：台灣硬體／製造業多，測試腳本仍靠人工，AI 接入是新切點。
- 產品構想：雲端測試報告管理與 AI 產生測試流程，賣給中小硬體廠。
- 難度與切入點：高。需硬體整合，建議先從報告彙整與異常分析切入。
