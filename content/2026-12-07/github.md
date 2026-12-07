# GitHub 熱門 × WP／SaaS idea 早報（2026-12-07）

今日掃描：Trending 日／週（30 天內新建）、Search 近 3 天 stars>50、近 14 天 stars>1000、Show HN。大量新榜 repo 是垃圾／灰產（加密貨幣機器人、破解工具），已排除；WP 相關新 repo 皆已報過，今日 WP 角度併入相關 idea。

## 1. 自架「AI 團隊」工作台 → 中小企業託管版：Gora
- URL：https://github.com/coytx/gora （建立 2026-12-05）
- 來源重點：「一個 app 裝一整個 AI 團隊，跑在自己伺服器」，AGPL-3.0 並提供商業授權。
- 為什麼值得做：中小企業想用多 agent 但怕資料外流，自架需求明確。
- 產品構想：台灣在地託管版＋繁中範本（客服、行銷、記帳 agent），按席位月費。
- 難度與切入點：中。AGPL 需注意授權，先做部署與範本服務，不改核心。

## 2. AI 寫程式 agent 的「工程規範」知識包訂閱：SeniorMode
- URL：https://github.com/EnesKeremAYDIN/SeniorMode （建立 2026-11-26）
- 來源重點：MIT、MCP＋Agent Skills，提供真實世界工程知識給 Claude Code／Codex。
- 為什麼值得做：團隊都想讓 agent 遵守自己的規範，通用規則不夠。
- 產品構想：把團隊的 code review 規則、架構決策自動產成私有 skill／MCP，SaaS 同步到各 IDE。
- 難度與切入點：低～中。先做 WordPress／WooCommerce 編碼規範包（WPCS、安全、效能）當 WP 角度。

## 3. Agent 專用信箱服務：cloudmail
- URL：https://github.com/cloudmail-hq/cloudmail （建立 2026-11-25）
- 來源重點：跑在自己 Cloudflare 帳號的 agent-first 信箱，多網域、MCP、CLI、SDK，一次買斷。
- 為什麼值得做：agent 需要自己的收發信身分（驗證碼、客服流程），傳統信箱不友善。
- 產品構想：「Agent 信箱即服務」，一鍵為每個客戶站建立專屬信箱與 webhook；WP 角度：訂單／表單信件進 agent 信箱自動分流與草擬回覆。
- 難度與切入點：中。授權為 NOASSERTION，需先確認可否轉售；先做整合與設定精靈。

## 4. 後量子密碼遷移檢測服務：quantum-safe
- URL：https://github.com/DrCintas/quantum-safe （建立 2026-12-05）
- 來源重點：MIT 的 Agent skill，找出弱加密、改成混合 ML-KEM／ML-DSA，並用測試與 TLS 檢查驗證。
- 為什麼值得做：合規與資安壓力將推動企業盤點加密資產，但缺工具與顧問。
- 產品構想：上傳 repo／掃網域，產出加密資產清單與遷移風險報告（PDF），收單次或月費。
- 難度與切入點：中。先做「只掃描、出報告」的 TLS／依賴檢測，不自動改碼。

## 5. AI 驅動無程式爬蟲工作流：GeeFox
- URL：https://github.com/gee-fox/geefox （建立 2026-11-30）
- 來源重點：一句話生成／修復／迭代爬蟲，Playwright 為底，桌面 app＋排程。
- 為什麼值得做：爬蟲最痛的是網站改版後維護，「自動修復」是賣點。
- 產品構想：雲端版「監測型爬蟲」：競品價格、電商庫存、職缺，壞掉自動修並通知。
- 難度與切入點：中～高。授權為自訂，不直接 fork；先以價格監測單一場景切入。

## 6. 可 MCP 化的 AI 工作空間：MRNote
- URL：https://github.com/mrnote-ai/MRNote （建立 2026-12-02）
- 來源重點：AGPL-3.0，寫作、白板、Word／Excel／PPT／PDF 編輯一體，支援 MCP、CRDT 協作，源自 5k 星 MR Office。
- 為什麼值得做：Notion 替代品很擠，但「agent 能直接編輯 Office 檔」的缺口明顯。
- 產品構想：Office 檔案 MCP 服務：讓 agent 讀寫報價單、報表、簡報，供台灣中小企業自動化。
- 難度與切入點：中。先只做 xlsx／docx 的 MCP 讀寫 API，按呼叫量計費。
