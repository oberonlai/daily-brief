# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-05

今天來源：GitHub Trending（日／週，老牌專案已略過）、Search 近 3 天新建與近 14 天高星、Hacker News Show HN。共 6 則（非 WP 4 則、WP 2 則）。

## 1. 文件格式轉換 API（Pandoc 替代品託管版）
- GitHub：https://github.com/weavon/weavon（建立 2026-11-09）
- 來源重點：用 Rust 寫的 Pandoc 3.13 替代品，單一小型執行檔，內建 PDF 引擎（不用裝 TeX）、DOCX／PPTX 往返、RAG chunker、MCP server，Show HN 上 200 多分。
- 為什麼值得做：Pandoc 太肥、PDF 要裝 TeX，團隊自架很痛；AI 工作流最常要「任何文件 → 乾淨 Markdown／PDF」。
- 產品構想：按量計費的文件轉換 API。輸入網頁、Word、Markdown，輸出 PDF、DOCX 或給 LLM 的 chunk。再附報價單、合約、報告的模板。
- 難度與切入點：中低。包成 API 加用量計費即可；先賣給做報告的中文 SaaS 與內容團隊，補好中文字型與排版。

## 2. 語音 AI 電話代接／外撥（中小商家版）
- GitHub：https://github.com/FuturixAI-and-Quantum-Works/Bulbula（建立 2026-12-03）
- 來源重點：開源語音 AI agent，能接聽並撥出真實電話。
- 為什麼值得做：餐廳、診所、工作室、補習班漏接電話就是損失，需求明確。
- 產品構想：「AI 櫃台」月租服務。接電話、查詢預約、收集需求，結束後把摘要送到 LINE 或 Email。
- 難度與切入點：中高。難在電話線路、延遲和中文語音品質。先做單一行業（診所預約）模板，用 LINE 通知降低導入門檻。

## 3. 聊天軟體上的團隊 AI 助理（LINE 版）
- GitHub：https://github.com/jdjwi/personal-agent（建立 2026-12-03）
- 來源重點：自架的個人／團隊 AI agent，先支援 KakaoTalk，建立在 Claude 之上。
- 為什麼值得做：台灣主流是 LINE，而不是 Slack 或 Discord，而 LINE 上的企業 agent 還很少。
- 產品構想：LINE 群組裡的小幫手，能查訂單、整理會議、做 FAQ、串內部知識庫，按席次或訊息量收費。
- 難度與切入點：中。LINE Messaging API 現成；先做「客服內部助理」，把權限和資料隔離講清楚。

## 4. AI 編碼 agent 的事件規則與護欄服務
- GitHub：https://github.com/846652073ab-eng/agent-event-hooks（建立 2026-12-02）
- 來源重點：給 AI 編碼 agent 的事件中介層，包含 hooks、guardrails、延遲觸發、拒絕摺疊。
- 為什麼值得做：團隊開始大量用 Claude Code 之類的 agent，卻缺少統一的規則、稽核與預算管理。
- 產品構想：團隊版 agent 治理面板。集中管理 hooks 規則、記錄 agent 做了什麼、設定禁區與用量上限，並產出稽核報表。
- 難度與切入點：中。先做規則範本庫和事件記錄頁，只賣給 5–50 人的開發團隊，不碰大企業。

## 5. 【WP】WooCommerce 退貨與物流追蹤入口
- GitHub：https://github.com/kintlora/kintlora-for-woocommerce（建立 2026-11-27）
- 來源重點：WordPress.org 官方收錄的開源 WooCommerce 退貨入口，含訂單物流追蹤（WISMO）、歐盟撤回權、稽核 PDF、店內金額補償。
- 為什麼值得做：「我的貨到哪了」和退貨是電商客服最大宗，台灣店家目前多半靠 LINE 人工回覆。
- 產品構想：台灣在地化外掛。串接超商與宅配的物流狀態，讓客人自助申請退換貨，並把進度推到 LINE。
- 難度與切入點：中。切入點是物流串接加 LINE 通知，這是國外外掛沒做的部分。

## 6. 【WP】WooCommerce 營運儀表板（獨立應用）
- GitHub：https://github.com/masedghi/dexo（建立 2026-11-17）
- 來源重點：給 WooCommerce 團隊用的獨立營運儀表板，不裝在 WordPress 後台內。
- 為什麼值得做：多家店的老闆與代營運者需要跨站看庫存、訂單、異常，後台一站一站切太慢。
- 產品構想：多店 WooCommerce 營運總覽 SaaS。集中顯示待出貨、缺貨、退款異常，並發出每日摘要。
- 難度與切入點：中低。透過 WooCommerce REST API 串接即可，先給代營運工作室每月訂閱。
