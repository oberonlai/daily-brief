# GitHub 熱門 × WP／SaaS idea 早報 2026-12-23

> 來源：Trending 日榜、Search（近 3／14 天新建高星）、Show HN。今天 Trending 多為老牌或已報過專案，已過濾；Search 結果有大量灌星／廣告 repo，已排除。

## 1. 網頁內容擷取 API（webxtract）
- https://github.com/taehnkim/webxtract（建立 2026-12-21）
- **來源重點**：98KB、零依賴的 ML 擷取器，從原始 HTML 約 4.6ms 取出標題、作者、日期與乾淨內文，可跑在 Node、Edge、瀏覽器，不需 LLM。
- **為什麼值得做**：AI agent／RAG 都需要乾淨網頁文字，現有服務（Firecrawl、Jina Reader）按量收費偏貴；Edge 可跑意味成本極低。
- **產品構想**：Cloudflare Workers 上的「URL→乾淨 Markdown／JSON」API，附配額、快取與 MCP server；另提供瀏覽器剪藏擴充。
- **難度與切入點**：低。先做 Workers + Stripe 計量，主打便宜與速度，鎖定做繁中內容監測、RSS 轉換的開發者。

## 2. 團隊知識圖譜 SaaS 在地化（k-graph-saas）
- https://github.com/KrisWuli006/k-graph-saas（建立 2026-12-10）
- **來源重點**：多租戶，上傳文件→LLM 抽實體關係→Neo4j＋Milvus，向量加圖譜查詢；MIT，已有證據鏈範例。
- **為什麼值得做**：企業內部文件問答需要可追溯來源，圖譜比純向量更容易核對。
- **產品構想**：針對台灣律所／顧問公司／製造業 SOP 的「文件圖譜問答」託管版，繁中實體抽取、每個答案附原文跳轉。
- **難度與切入點**：中高。先挑單一垂直（例如合約或 SOP），做託管與匯入器，不碰通用平台。

## 3. Markdown 協作文件＋AI 只能建議（paraph）
- https://github.com/mr-karan/paraph（建立 2026-12-01）
- **來源重點**：自架的 Markdown 即時協作，有建議模式、邊欄留言、核准流程與版本歷史；內建 MCP，AI agent 只能以「建議」身分修改。
- **為什麼值得做**：AI 代筆需要人類審核流程，「修訂追蹤」是缺口；AGPL 需注意商用授權。
- **產品構想**：給內容團隊／文件團隊的託管版，加上 Slack／LINE 核准通知、品牌樣板、AI 修改審核報表。
- **難度與切入點**：中。以託管＋審核通知差異化，並先確認 AGPL 的託管義務。

## 4. 多租戶電子合約／用印 SaaS（heto）
- https://github.com/xuliang2024/heto（建立 2026-12-14）
- **來源重點**：PostgreSQL RLS 租戶隔離、印章信封加密、白紙印章智能去背、多頁騎縫章、不可變稽核；MIT。
- **為什麼值得做**：中小企業合約簽署與用印留痕是剛需，台灣習慣蓋章，且需要稽核紀錄。
- **產品構想**：台灣版「印章＋簽署」工具：公司大小章管理、用印申請核准、PDF 騎縫章、LINE 通知簽署。
- **難度與切入點**：中高。電子簽章法律效力需評估，先做內部用印核准流程（不涉對外簽署）。

## 5. AI Skill 廣告／推廣內容檢測（skillblock）
- https://github.com/chen9965/skillblock（建立 2026-12-17）
- **來源重點**：用你自己的 agent 找出第三方 skill 中隱藏的廣告、強制推薦、推廣連結，定位到檔案行號。
- **為什麼值得做**：agent skill 生態快速成長，供應鏈信任（提示注入、隱性導流）成為企業採用門檻。
- **產品構想**：Skill／MCP 掃描服務：CI 內檢查依賴的 skill 有無新增推廣或可疑指令，輸出報告與徽章；團隊可設白名單。
- **難度與切入點**：低中。做 GitHub Action 起步，免費掃公開 repo、付費掃私有與持續監控。

## 6. UI 互動範例庫給設計師與 AI（open-ui）
- https://github.com/21ar/open-ui（建立 2026-12-21）
- **來源重點**：500+ App、2,500+ 互動錄影，搭配 DESIGN.md 指南與 AI.md，讓 agent 照範例實作互動。
- **為什麼值得做**：2,642 星兩天，顯示「讓 AI 做出像樣動效」需求強；範例庫是內容型資產。
- **產品構想**：做成可搜尋的付費 UI 動效庫，提供 MCP／Skill 直接讓 Claude Code 取用，並加上繁中說明與 React／Tailwind 程式片段。
- **難度與切入點**：低中。注意素材版權（App 錄影），建議只引用公開授權資料或自錄範例。

## 7.【WP】把 WordPress 當 Laravel 後端（PressBridge）
- https://github.com/stallyons/pressbridge（建立 2026-12-07）
- **來源重點**：在 Laravel 9–13 或純 PHP 中以 Eloquent 讀 WordPress 資料庫，支援 WP 6.8+ 密碼登入、WooCommerce HPOS 訂單、ACF；補上 Corcel 缺口。
- **為什麼值得做**：許多 WooCommerce 站想做 headless／自訂前台或會員系統，卻不想搬資料。
- **產品構想**：「WooCommerce 訂單與會員儀表板」Laravel 範本（自助報表、客戶入口、CRM 同步），讀取現有 WP 資料，不改站。
- **難度與切入點**：中。需處理唯讀安全與 schema 版本差異；先以報表與客戶入口當最小產品。
