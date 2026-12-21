# GitHub 熱門 × WP／SaaS idea 早報｜2026-12-22

今天共 6 則 idea（5 則非 WP、1 則 WP 角度）。今天新建 repo 多為垃圾／盜版下載站（GTA、Minecraft 外掛等），已全數略過；WP 相關新 repo 沒有值得報的（無新建高星 WP 專案），WP 角度併入第 6 則。

## 1. 個人量化交易 Agent 託管版（Vibe-Trading 衍生）
- GitHub：https://github.com/HKUDS/Vibe-Trading（建立 2026-04-01，近期 release 2026-12-18，約 41.6k★）
- 來源重點：Trending 日榜。Python 多 agent 交易助理，含回測、MCP 支援、量化金融。
- 為什麼值得做：「用自然語言做策略回測」需求大，但自架門檻高。
- 產品構想：託管版 SaaS，輸入想法 → agent 產策略 → 回測報告 → 排程提醒；台股／加密貨幣在地資料源。
- 難度與切入點：中高。先做「台股回測報告生成器」單一功能，注意不提供投資建議的合規聲明。

## 2. 多 agent 開發的 Session 儀表板（jcode 衍生）
- GitHub：https://github.com/1jehuang/jcode（建立 2026-01-05，release 2026-12-19，約 23.4k★）
- 來源重點：Trending 日榜。Rust 寫的 coding agent harness，主打重度多 agent 並行。
- 為什麼值得做：多 agent 並行後，成本、進度、diff 審查是痛點。
- 產品構想：跨 Claude Code／Codex／jcode 的 agent 執行記錄與成本儀表板，團隊共享、PR 層級回溯。
- 難度與切入點：中。先做 log 匯入 + token 成本統計的 Web 儀表板。

## 3. 手機語音／文字遠端操作自動化服務（skyphone 衍生）
- GitHub：https://github.com/qybaihe/skyphone（建立 2026-12-20，約 350★）
- 來源重點：近 3 天新建高星。Rust 單檔 CLI，經 WebRTC 把手機畫面串給 ChatGPT 即時 computer-use，用語音／文字操作 Android。
- 為什麼值得做：行動端 QA、客服重複操作、長輩協助都能用；computer-use 正在變實用。
- 產品構想：行動 App 自動化測試雲（用自然語言寫測試案例，錄影回報）。
- 難度與切入點：中高，依賴第三方引擎穩定性。先做「自然語言 → 測試腳本 + 錄影報告」PoC。

## 4. 多站點 AI 客服＋留資 SaaS（AIChat 衍生）
- GitHub：https://github.com/yaojingang/AIChat（建立 2026-12-21，約 202★）
- 來源重點：近 3 天新建。NestJS + React + pgvector，Hybrid RAG、FAQ 門戶、浮窗掛件、人機協同。
- 為什麼值得做：中小企業要的是「貼一段 script 就有客服」，多站點管理是差異點。
- 產品構想：繁中在地化 AI 客服 SaaS，接 LINE、表單留資、對話轉人工；按站點／訊息量計費。
- 難度與切入點：中。拿它的架構當參考，先做「網站內容爬取 → FAQ 知識庫 → 浮窗」。

## 5. AI Agent 的本地語音工作室／TTS 外掛（HachiMic、Chotu-TTS 衍生）
- GitHub：https://github.com/Hajimi0721owo/HachiMic（建立 2026-12-20，約 154★）、https://github.com/zhu-j-faceonlive/Chotu-TTS（建立 2026-12-20，約 181★）
- 來源重點：HachiMic 是給 AI agent 用的本地聲音工作室（音色複刻、逐句配音、即時語音對話）；Chotu-TTS 是 1MB、單 CPU 100 倍即時的離線 TTS，可在瀏覽器 WASM 跑。
- 為什麼值得做：輕量離線 TTS 讓「網頁直接朗讀／語音客服」不用付雲端費用。
- 產品構想：網站文章轉語音 widget（瀏覽器端合成，零伺服器成本），訂閱制提供品牌聲音。
- 難度與切入點：低到中。先做 embed script + 品牌音色設定頁。注意音色複刻的授權與濫用風險。

## 6.【WP 角度】WordPress 站內 AI 客服／語音朗讀外掛
- GitHub：https://github.com/yaojingang/AIChat（建立 2026-12-21，參考第 4 則；語音可搭配 https://github.com/zhu-j-faceonlive/Chotu-TTS，建立 2026-12-20）
- 來源重點：今天沒有新建的高星 WP repo；改把上面兩個專案的能力包成 WP 外掛。
- 為什麼值得做：WP 站長最容易付費的是「裝了就能用」的客服與無障礙功能。
- 產品構想：WP 外掛，自動索引文章／WooCommerce 商品成 RAG 知識庫，前台浮窗客服 + 文章朗讀按鈕；後端走你的 SaaS API 計費。
- 難度與切入點：中。MVP：文章索引 + 浮窗 + 授權碼驗證，用 WP REST 與 Action Scheduler 同步內容。
