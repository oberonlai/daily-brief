# GitHub 熱門 × WP／SaaS idea 早報 2026-12-24

> 今天掃到的新 repo 有不少是明顯的複製／灌星專案（大量 Skydive 仿作、CVE 防護工具包），已略過；以下只挑看得出需求的。星數為掃描當下數字。

## 1. 語音＋螢幕桌面 Agent 的「企業／團隊管理層」
- GitHub：https://github.com/Valen-Team/open-skydive（建立 2026-12-15，約 672★）
- 來源重點：開源跨平台的語音／文字桌面操作 Agent，同期冒出 loperdev/wingsuit、ThinkFlowLab/openSkydive 等十多個類似專案，代表需求被驗證、但實作高度同質。
- 為什麼值得做：工具一窩蜂時，缺的是權限、稽核、用量與模型成本管控。
- 產品構想：桌面 Agent 的 SaaS 管理後台——授權白名單、操作紀錄回放、團隊用量與 API 成本報表。
- 難度與切入點：中。先做「Agent 操作日誌收集 SDK＋儀表板」，不碰 Agent 本體。

## 2. Apple Silicon 本地 LLM 推論的容量／選型顧問
- GitHub：https://github.com/erfanzar/inferrax（建立 2026-12-22，約 335★；Show HN 版本 erfanzar/inferrex）
- 來源重點：Rust＋Metal 的推論引擎，宣稱 95B MoE 約 23 GiB RAM 可跑。
- 為什麼值得做：Mac 使用者想知道「我的機器能跑什麼模型、多快」，目前靠試誤。
- 產品構想：輸入機型與記憶體，輸出可跑模型、預估 token/s 與量化建議的網站／CLI，附社群回報的實測資料庫。
- 難度與切入點：低～中。先用社群跑分表做 MVP，引擎相容性之後再串。

## 3. 本地 AI 模型閘道的設定同步與修復服務
- GitHub：https://github.com/Audrey-cn/agent-dispatch（建立 2026-12-12，約 319★）
- 來源重點：本地模型閘道，相容 OpenAI／Anthropic／Gemini 協定，並能修復壞掉的 tool call。
- 為什麼值得做：多個 coding agent 各自設定金鑰與路由，維護麻煩。
- 產品構想：雲端設定中樞——一份設定同步到各台機器與各個 agent，並提供 tool-call 失敗率監控。
- 難度與切入點：中。先做設定檔同步＋失敗日誌分析。

## 4. GEO（AI 搜尋能見度）追蹤 SaaS，台灣中文版
- GitHub：https://github.com/Albert-Weasker/awesome-geo-benchmarks（建立 2026-12-23，約 205★）
- 來源重點：公開的 GEO 基準資料：34 個品牌、6,694 個被 ChatGPT／Perplexity 引用的 URL，並比較 10 個工具。
- 為什麼值得做：中小品牌想知道「被 AI 引用了嗎」，中文市場工具少。
- 產品構想：每週對固定問題集查詢多個 AI 搜尋，回報品牌被引用次數、競品對比與改善建議。
- 難度與切入點：中。先給 10～30 個關鍵問題的週報，鎖定台灣電商與服務業；注意各平台 ToS 與查詢成本。

## 5. 把 AI 慣用語檢查做成寫作／內容審稿外掛
- GitHub：https://github.com/context-dot-dev/slopsans（建立 2026-12-22，約 416★）
- 來源重點：OpenType 字型，在輸入時為 AI 套話加底線，可在瀏覽器本地試用。
- 為什麼值得做：內容團隊要在發稿前抓出 AI 腔，但缺現成工作流。
- 產品構想：繁體中文「AI 腔檢查器」——Chrome 擴充＋Google Docs／Notion 外掛，附自訂詞庫與團隊規則。
- 難度與切入點：低。先做繁中詞庫與瀏覽器擴充，再賣團隊版詞庫管理。

## 6.【WP】代理商用自架主機面板：WordPress 站點的託管層
- GitHub：https://github.com/srvrsoorg/serveravatar-core（建立 2026-12-21，約 38★，星數低，屬早期訊號）
- 來源重點：開源自架託管面板，面向代理商，跑 WordPress、PHP、Node.js、Docker 應用。
- 為什麼值得做：台灣接案／維護商手上站多，想自管主機但不想寫腳本。
- 產品構想：以此為底，做「WP 維運加值層」——站點健康檢查、備份驗證、外掛更新排程與客戶月報。
- 難度與切入點：中。先做不依賴該面板的獨立月報服務，驗證有人付費再整合。
