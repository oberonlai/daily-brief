# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-28

今天只收錄「建立 30 天內」的新 repo（建立日期標在 URL 旁）。今日榜單有不少疑似灌星／外掛作弊／盜版類 repo，已排除。

## 1. 相依套件升級「誰弄壞 CI」診斷 SaaS
- URL：https://github.com/DoneitP1/DepBisect（建立 2026-12-27）
- 來源重點：Python CLI，比對相依快照，為每個候選組合建獨立 venv 跑你的測試，用 delta debugging 找出最小失敗組合（一次升級六個套件，找出互相作用的兩個）。
- 為什麼值得做：Dependabot／Renovate 群組更新一壞就要人工排查，痛點明確且人人有感。
- 產品構想：GitHub App，PR 的 CI 失敗時自動二分搜尋並留言「兇手是 A×B」，附修復建議與 pin 版本 PR；按 repo／月收費。
- 難度與切入點：中。先支援 Python／pip，用 GitHub Actions 當執行環境，再擴 npm／Composer（可順帶服務 WP 外掛開發者）。

## 2. Agent Skill「持續改善」與品質評測平台
- URL：https://github.com/danielwh2/improve（建立 2026-12-26）
- 來源重點：一個 agent skill，用「量測→找問題→挑戰→驗證」流程，要求提出可重現的失敗範例與回歸測試；可透過 npx skills 安裝，支援 Codex／Claude Code。
- 為什麼值得做：skills 生態爆發，但沒人知道哪個 skill 真的有效。
- 產品構想：Skill 市集＋評測服務：對每個 skill 在固定任務集跑 before/after，產出可信度分數與 CI 徽章；團隊版提供私有 skill 的回歸測試。
- 難度與切入點：中高。先做免費榜單與徽章累積流量，再賣團隊版。

## 3. 一人公司口播影片 AI 剪輯服務（繁中版）
- URL：https://github.com/lishanglong90/koubou-video-edit（建立 2026-12-26）
- 來源重點：Claude skill＋Python 腳本，把口播原片做成 1080x1920 成片：聽寫、找重拍與空白、降噪、雙語字幕、網頁卡片、封面與交付前自檢。
- 為什麼值得做：台灣講師、顧問、電商老闆大量拍短影音，剪輯是最大時間成本。
- 產品構想：上傳原片→雲端處理→下載成片＋字幕＋封面的 SaaS，針對繁體中文與台灣用語優化、輸出 Reels／Shorts／Threads 比例。
- 難度與切入點：中。算力與 ffmpeg 流程可沿用；先做「只去 NG／空白＋字幕」單一功能收費。

## 4. 產品「發布影片」一鍵生成工具
- URL：https://github.com/SiddDevZ/launch-video-skill（建立 2026-12-26）
- 來源重點：skill 會先問品牌與風格，產出 7 秒 launch 影片（logo 不動、其餘硬切、以名稱收尾），用 playwright＋ffmpeg 渲染 mp4 含音效。
- 為什麼值得做：每個 Product Hunt／外掛上架都需要短影片，但多數獨立開發者不會做。
- 產品構想：網頁版輸入網址＋logo，輸出多尺寸（橫／直）發布影片與 GIF，搭配外掛市集（WordPress.org、Shopify）的上架素材包。
- 難度與切入點：低～中。渲染流程已現成，重點是模板品質與品牌感，先做付費單支輸出。

## 5. 消費級 NVIDIA Ampere 本地推論一鍵部署／調校
- URL：https://github.com/alesha-pro/Tundra（建立 2026-12-26）
- 來源重點：專為 Ampere（RTX 30 系）設計的 LLM 推論引擎，MIT，v0.1.0，Linux／Windows，附 benchmark 文件。
- 為什麼值得做：許多人手上有 3060／3090，想跑本地模型但調參困難。
- 產品構想：硬體診斷＋模型推薦＋一鍵部署的桌面工具／託管 benchmark 資料庫（輸入顯卡，告訴你最佳模型與量化設定）。
- 難度與切入點：中高。先做 benchmark 資料庫與推薦頁（內容型 SEO），再做安裝器。

## 6.【WP】在共享主機上跑本地 LLM 的 WordPress 外掛底層（PHP）
- URL：https://github.com/zaber-dev/phpllm（建立 2026-12-21）
- 來源重點：純 PHP 跑開源模型：對話、串流、工具呼叫、結構化輸出、embedding，即使共享主機也能用，不需 Python／Docker／API key。
- 為什麼值得做：WP 站長想用 AI 但不想付 API 費、也怕資料外流；目前外掛幾乎都綁雲端 API。
- 產品構想：「離線 AI 工具包」外掛：站內搜尋語意化（embedding）、文章摘要、分類／標籤自動建議，全部在自己主機跑；提供隱私合規賣點（台灣個資法）。
- 難度與切入點：中高。注意模型大小與效能限制；先做小模型 embedding 的語意搜尋，專案才 7 星需自行評估穩定度。

---
掃描備註：Trending、近 3 天高星、近 14 天千星、WordPress 關鍵字、Show HN（近 3 天）皆已掃描；Trending 候選多為老牌專案，已過濾。
