# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-21

今天掃 Trending、Search（近 3 天／14 天新建）、Show HN，扣掉已報過的後，真正「新」的可用 repo 不多；沒有新的 WP 專屬 repo（WP 相關不是已報過就是 exploit／PoC），所以 WP 角度併入第 2、4 則。

## 1. 原型比稿＋釘選回饋工具（給客戶審稿用）
- URL：https://github.com/tt-a1i/html-canvas（建立 2026-12-19）
- 來源重點：在本機畫布並排比較多個 HTML 原型，直接釘選意見，再讓 coding agent 讀回饋改版；MIT 授權。
- 為什麼值得做：接案／設計稿審稿一直是「截圖＋LINE」地獄，AI 時代更需要「回饋能被 agent 讀」的格式。
- 產品構想：雲端版「原型審稿 SaaS」：上傳多版 HTML，客戶在線上釘留言、投票，一鍵匯出給 Claude Code／Cursor 的修改指令。
- 難度與切入點：中低。先做分享連結＋留言＋匯出 markdown；對象鎖定自由接案者與小型 WP 工作室（也可審 WP 主題設計稿）。

## 2. AI 社群排程＋WP 文章自動轉發
- URL：https://github.com/postory-io/postory（建立 2026-12-19）
- 來源重點：開源 AGPL 的 AI 社群排程器，支援 IG／YouTube／X／Threads／FB 等，可在 ChatGPT、Claude 內產文並排程。
- 為什麼值得做：Threads／IG 是台灣店家主力，但現有工具貴且不懂中文語境。
- 產品構想：台灣版「WP／WooCommerce 發文即轉社群」：新文章或新商品發布時，AI 依平台改寫並排程（WP 外掛＋SaaS 後端）。
- 難度與切入點：中。AGPL 要注意授權，建議只參考架構、自建；先做 Threads＋FB＋LINE 貼文三平台。

## 3. 訓練技術知識庫的「Agent 友善文件站」模式
- URL：https://github.com/Sudhendra/pretrain-index（建立 2026-12-19）
- 來源重點：Markdown 優先的知識庫＋輕量圖譜，附遠端 MCP 與 AGENTS.md，讓 agent 直接查。
- 為什麼值得做：「文件同時給人和 agent 讀」會成為標配；多數 SaaS／外掛文件還沒做。
- 產品構想：把產品文件一鍵變成「MCP＋llms.txt＋AGENTS.md」的託管服務，附被 agent 查詢的分析（哪些問題查不到）。
- 難度與切入點：低到中。先對 WP 外掛開發者：貼 docs repo URL → 自動產出 MCP 端點。

## 4. 本地商家目錄的「認領頁面 MCP」
- URL：https://github.com/vreauestimare/vreauestimare-mcp（建立 2026-12-19）
- 來源重點：無狀態 MCP proxy，讓 AI 助理找到商家頁面並走到認領確認信，最後一步由本人在瀏覽器完成。
- 為什麼值得做：AI 助理逐漸成為找師傅、找店家的入口，目錄站不開 agent 介面就會被繞過。
- 產品構想：WP 目錄／預約外掛內建「Agent 介面」：商家用統編被 AI 協助認領、更新營業資訊；台灣可接商工登記資料。
- 難度與切入點：中。先做唯讀搜尋＋認領起手式 MCP，認領仍由人確認，避開濫用。

## 5. 訂閱取消導引與帳務自救中心
- URL：https://github.com/hitxueliang/cancel-without-pain（建立 2026-12-20）
- 來源重點：整理 50+ 服務的直接取消網址、隱藏降級流程與客服腳本。
- 為什麼值得做：訂閱疲勞明確，個人與小公司都想砍訂閱，但資料需要持續維護，這是壁壘。
- 產品構想：「訂閱清單＋一鍵取消導引」，從信用卡帳單 email 辨識訂閱，附台灣常見服務（含 SaaS、外掛授權）取消路徑與提醒。
- 難度與切入點：低到中。先做資料庫＋瀏覽器外掛，再談帳單解析；注意資料正確性與免責聲明。
