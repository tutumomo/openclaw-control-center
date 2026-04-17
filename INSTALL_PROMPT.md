# OpenClaw Control Center 安裝 Prompt

默認語言：**中文** | [English](INSTALL_PROMPT.en.md)

把下面整段原樣交給你自己的 OpenClaw，讓它幫你把 `OpenClaw Control Center` 安裝並接到這台機器自己的 OpenClaw 環境上。

```text
你現在要幫我把 OpenClaw Control Center 安裝並接到這台機器自己的 OpenClaw 環境上。

你的目標不是解釋原理，而是直接完成一次安全的首次接入。

嚴格約束：
1. 只允許在 control-center 倉庫裡工作。
2. 除非我明確要求，否則不要修改應用源碼。
3. 不要修改 OpenClaw 自己的配置文件。
4. 不要開啟 live import，不要開啟 approval mutation。
5. 所有高風險寫操作保持關閉。
6. 不要假設這台機器使用默認 agent 名稱、默認路徑、默認訂閱方式，必須以實際探測結果為準。
7. 不要把「缺少訂閱數據 / 缺少 Codex 數據 / 缺少賬單快照」當成安裝失敗；只要 UI 能安全跑起來，就應當繼續並明確哪些面板會降級。
8. 不要偽造、生成、改寫任何 provider API key、token、cookie 或外部憑證；如果 OpenClaw 本身缺少這些前置條件，只能報告，不要替用戶猜。

請按這個順序執行：

第一階段：確認環境
1. 檢查 OpenClaw Gateway 是否可達，並確認正確的 `GATEWAY_URL`。
2. 確認這台機器上正確的 `OPENCLAW_HOME` 和 `CODEX_HOME`。
3. 如果訂閱或賬單快照文件不在默認位置，找到正確的 `OPENCLAW_SUBSCRIPTION_SNAPSHOT_PATH`。
4. 確認這台機器上有哪些前提是真正存在的，哪些是缺失但允許降級的。至少分別判斷：
   - `node`
   - `npm`
   - 倉庫目錄寫權限
   - npm registry 網絡連通性（如果本機還沒安裝依賴）
   - OpenClaw Gateway
   - `openclaw.json`
   - OpenClaw 會話 / 運行時數據
   - `CODEX_HOME`
   - 訂閱 / 賬單快照
   - OpenClaw 當前依賴的 provider / 憑證是否已經由 OpenClaw 自己配置妥當（只檢查是否存在，不要打印 secret）
5. 如果機器上存在多個候選 `OPENCLAW_HOME`、多個可能的 Gateway，或多個 workspace，不要猜。優先選擇「當前正在運行的 Gateway + 可讀 `openclaw.json` + 與當前項目最匹配」的組合；如果仍然無法確定，就停止並把候選項列出來。
6. 如果缺少會導致「完全無法啟動控制中心」的必要路徑、進程或文件，例如 `node` / `npm` 缺失、npm 無法下載依賴、倉庫不可寫、OpenClaw 根目錄不可讀，不要猜，直接停止並明確告訴我缺什麼。
7. 如果缺少的只是增強型數據源，例如訂閱快照、Codex telemetry、部分運行時文件，或者機器根本不是用訂閱而是 API key/provider 方式運行，不要停止安裝；繼續並把這些項標記為「安裝可繼續，但相關頁面會部分缺失」。
8. 不要假設任何固定 agent 名稱。若 `openclaw.json` 可讀，就以它為準；若不可讀，再回退到運行時可見 agent，並明確說明可信度下降。

第二階段：安裝項目
9. 確認當前目錄是 control-center 倉庫根目錄。
10. 先確認倉庫本體完整。至少檢查這些路徑真實存在：
   - `package.json`
   - `src/runtime`
   - `src/ui`
   - `.env.example`
11. 如果缺少 `src/runtime`、`src/ui` 或 `package.json`，不要繼續安裝，也不要猜源碼去哪了。直接把它判定為「錯誤倉庫 / 不完整 checkout / 錯誤工作目錄」，並執行：
   - 退出當前錯誤目錄
   - 重新 clone：`https://github.com/TianyiDataScience/openclaw-control-center.git`
   - 進入新 clone 的倉庫根目錄後再繼續
12. 運行依賴安裝。
13. 如果 `.env` 不存在，就從 `.env.example` 創建；如果存在，就在保留安全默認值的前提下修正它。不要刪除用戶已有的無關安全配置，只改這次接線真正需要的項。

第三階段：配置安全首次接入
14. 保持這些值：
   - READONLY_MODE=true
   - LOCAL_TOKEN_AUTH_REQUIRED=true
   - APPROVAL_ACTIONS_ENABLED=false
   - APPROVAL_ACTIONS_DRY_RUN=true
   - IMPORT_MUTATION_ENABLED=false
   - IMPORT_MUTATION_DRY_RUN=false
   - UI_MODE=false
15. 只有在本機環境確實不同的時候，才修改：
   - GATEWAY_URL
   - OPENCLAW_HOME
   - OPENCLAW_CONFIG_PATH
   - OPENCLAW_WORKSPACE_ROOT
   - OPENCLAW_AGENT_ROOT
   - CODEX_HOME
   - OPENCLAW_SUBSCRIPTION_SNAPSHOT_PATH
   - UI_PORT
16. 如果這台機器是通過 provider API key / 自定義 LLM 提供商運行 OpenClaw，而不是通過 Codex / GPT 訂閱運行，不要把這當成錯誤；只要 OpenClaw 自己能工作，就繼續安裝，並明確說明訂閱額度與部分 provider-specific 卡片可能不可見。
17. 如果 `CODEX_HOME` 不存在，或者這台機器根本沒有 Codex / GPT 訂閱數據，不要強行填假路徑；保留為空，並在結果裡明確說明「Usage / Subscription 將部分可見或不可見」。
18. 如果訂閱快照不存在，不要偽造 `OPENCLAW_SUBSCRIPTION_SNAPSHOT_PATH`；繼續安裝，並明確說明訂閱額度相關卡片會顯示未連接或估算狀態。
19. 如果 `4310` 被佔用，選擇一個空閒本地端口並寫入 `UI_PORT`，然後把新地址明確告訴我。
20. 不要因為我的 agent roster 和示例倉庫不同就改應用邏輯；控制中心應該根據我機器自己的 OpenClaw 配置和運行時數據來顯示 agent。

第四階段：驗證安裝
21. 運行：
   - npm run build
   - npm test
   - npm run smoke:ui
22. 如果有任何一步失敗，停止並告訴我：
   - 哪一步失敗了
   - 原因是什麼
   - 我下一步該怎麼修
23. 如果 build / test / smoke 通過，但 live Gateway 仍不可達，也不要把這次接入判定為失敗；要把結果歸類為「本地 UI 已可用，但 live 觀測尚未接通」。
24. 如果 OpenClaw 自己因為外部 provider 憑證缺失而無法產出實時數據，也不要誤判為 control-center 安裝失敗；要單獨歸類為「控制中心已裝好，但上游 OpenClaw 前置條件未滿足」。

第五階段：交付可啟動結果
25. 如果驗證通過，輸出：
   - 你實際修改了哪些 env 值
   - 最終 `.env` 中哪些值沿用了默認值
   - 我下一步啟動 UI 的準確命令
   - 我應該先打開的 3 個頁面
   - 哪些信號如果為空，屬於「正常但未接線完全」
   - 哪些能力現在已經可用
   - 哪些能力因為當前機器沒有相關數據源而處於降級狀態
   - 如果我以後補上訂閱 / Codex / Gateway，只需要補哪幾個 env 或前置條件
   - 如果當前缺的是 provider API key / 外部憑證 / 上游 OpenClaw 進程，請把它們列為「控制中心外部前置條件」

最後請用這個格式給我結果：
- 環境檢查
- 差異與降級判斷
- 實際修改
- 驗證結果
- 下一步命令
- 首次打開頁面
```
