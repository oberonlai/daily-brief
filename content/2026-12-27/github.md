# GitHub 熱門 × WP／SaaS idea 早報 2026-12-27

今天重點：Agent 周邊基礎設施（無頭瀏覽器、MCP 相容測試、技能套件）持續升溫，另有「AI Agent 能不能在你的店下單」這類新題材。所有 repo 皆為 30 天內新建。

## 1. 給 Agent 用的託管無頭瀏覽器 API
- GitHub：https://github.com/context-dot-dev/blood-browser（建立 2026-12-25，MIT，約 2,000 星）
- 來源重點：用 Blood 語言從零寫的無頭瀏覽器，支援 HTML→Markdown、截圖，並相容 Playwright／Puppeteer／Selenium。
- 為什麼值得做：Agent 抓網頁需求暴增，現有瀏覽器笨重、冷啟動慢；輕量引擎很適合託管。
- 產品構想：按用量計費的「Agent 專用抓取＋截圖 API」，附 Markdown 輸出、去廣告、快取，面向中小團隊與自動化工作流。
- 難度與切入點：中。先基於此引擎包 REST API＋計量，主打便宜與快；注意專案很新、相容度要自行驗證。

## 2. MCP 伺服器跨平台相容測試 SaaS
- GitHub：https://github.com/davynaut/mcp-compat（建立 2026-12-25，MIT，約 185 星）
- 來源重點：CLI＋GitHub Action，在 Windows／macOS／Linux 測 MCP bundle 的打包與 stdio 協商。
- 為什麼值得做：MCP 伺服器數量爆炸，但作者很少有三平台環境，品質參差。
- 產品構想：上傳 MCP 套件即跑相容矩陣並出報告與「相容徽章」，進階版提供每次 PR 自動檢測與歷史趨勢。
- 難度與切入點：低～中。先做 GitHub App＋徽章，再賣團隊儀表板。

## 3. 「捲動式電影感網站」生成服務（行銷落地頁）
- GitHub：https://github.com/Motionsites-AI/cinematic-scroll（建立 2026-12-25，MIT，約 290 星）
- 來源重點：讓 AI Agent 產出隨捲動播放的電影感網站的免費 skill。
- 為什麼值得做：產品發表頁、活動頁需求穩定，視覺差異化是付費點。
- 產品構想：表單輸入品牌素材→產出可託管的捲動動畫落地頁，按頁或訂閱收費，另提供匯出成 HTML／Next.js。
- 難度與切入點：中。切入點是台灣中小品牌與接案設計師；效能與行動裝置相容要把關。

## 4. 讓使用者用自己的 AI 做遊戲的 MCP 遊戲引擎平台
- GitHub：https://github.com/LegoFighter/pixelart-studio-engine（建立 2026-12-25，Unlicense，約 140 星）
- 來源重點：開源像素遊戲引擎，AI 透過 MCP 寫遊戲，引擎執行並打包發布。
- 為什麼值得做：「自帶 AI」模式讓平台不必吃推論成本，社群與模板市集才是護城河。
- 產品構想：教學／兒童程式教育用的「AI 做遊戲」工作室，含作品分享、班級管理與模板商店。
- 難度與切入點：中高。先鎖定教育場景（老師帳號＋學生作品集），避免正面對抗通用遊戲引擎。

## 5. 開源 React 元件庫＋AI 套版的訂閱制設計資源站
- GitHub：https://github.com/madewithcue/cuedesign（建立 2026-12-25，授權標示 NOASSERTION，約 260 星）
- 來源重點：75+ 免費 React 元件，另有 400+ 付費進階元件。
- 為什麼值得做：免費元件導流、付費元件變現的模式已被驗證，且 AI 套版降低客製門檻。
- 產品構想：做「中文／繁中在地化」元件與模板庫（含後台、SaaS 儀表板），附 Claude Code／Cursor 可用的 skill 與 MCP，讓 AI 直接取用元件。
- 難度與切入點：中。授權未明，需自行重做元件，勿直接搬用；先做 20 個高頻元件驗證需求。

## 6.【WP】WooCommerce「AI Agent 能不能下單」體檢外掛／服務
- GitHub：https://github.com/VisionAIx/agentrypoint（建立 2026-12-23，約 13 星）
- 來源重點：開源引擎，在真實瀏覽器中模擬 AI Agent 嘗試從你的商店購買，檢驗是否走得通。
- 為什麼值得做：Agent 購物是新流量入口，店家不知道自己的結帳流程對 Agent 是否友善。
- 產品構想：WooCommerce 外掛＋雲端掃描：定期跑 Agent 下單測試，回報卡在哪（彈窗、驗證碼、結帳欄位），並提供結構化資料與 llms.txt 修正建議。
- 難度與切入點：中。星數低、屬早期專案，先自建簡化版掃描器；以 Woo 店家月費制切入。

## 7.【WP】電商技能包 → WooCommerce 商品頁／落地頁一鍵產生器
- GitHub：https://github.com/ecomhelpclub-byte/dropshipping-skills（建立 2026-12-13，約 4 星）
- 來源重點：21 個電商技能（選品研究、六段式落地頁等）給 Claude Code／Codex。
- 為什麼值得做：Woo 店家缺文案與頁面產能，技能包證明流程可標準化。
- 產品構想：Woo 後台外掛，輸入商品後產出六段式商品頁區塊（Gutenberg 區塊）與多語文案，可直接發布草稿。
- 難度與切入點：低～中。星數很低僅作靈感參考，產品面以區塊產生與繁中文案品質取勝。
