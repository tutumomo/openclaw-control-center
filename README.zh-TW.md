> Looking for English? Start here: [Open the English README](README.md)

# OpenClaw Control Center

<img src="docs/assets/overview-hero-zh.png" alt="OpenClaw Control Center 總覽橫幅截圖" width="1200" />

把 OpenClaw 從黑箱變成一個看得清、信得過、控得住的本地控制中心。

語言： [English](README.md) | **中文**

## 這個項目是做什麼的
- 給 OpenClaw 提供一個本地控制中心，集中看系統是否穩定、誰在工作、哪些任務卡住了、今天花了多少。
- 面向非技術用戶，重點是「看得懂、看得準」，不是暴露原始後端 payload。
- 首次接入默認安全：
  - 默認只讀
  - 默認本地 token 鑒權
  - 默認關閉高風險寫操作

## 你能得到什麼
- `總覽`：系統狀態、待處理事項、關鍵風險和運營摘要
- `用量`：用量、花費、訂閱窗口和連接狀態
- `員工`：誰真的在工作，誰只是排隊待命
- `協作`：一個 hall-first 的多 agent 工作群，可以在同一條線程裡討論、排順序、交接、評審
- `任務`：當前任務、審批、執行鏈和運行證據
- `文檔` 與 `記憶`：按活躍 OpenClaw agent 範圍展示的源文件工作台

## 這個版本新增了什麼
- `協作`：新增 hall-first 的獨立 `協作` 頁面，任務可以先在共享時間線裡討論、再收口到執行 owner，而不是只靠父子會話去猜任務怎麼推進。
- `協作`：hall 裡的討論、指派和交接現在可以走真實 `openclaw agent` 運行時，草稿流和最終落地消息都會回到同一條線程。
- `協作`：hall 現在直接使用你當前 OpenClaw roster 裡的 agent id 和顯示名；已有用戶不需要把 agent 改名成任何 control-center 私有名字就能接入。
- `設置`：新增 `接線狀態`，直接告訴你哪些數據已經接好、哪些還差一步，以及該去哪裡補。
- `設置`：新增 `安全風險摘要`，把當前風險、影響和下一步建議翻譯成人話。
- `設置`：新增 `更新狀態`，直接看當前版本、最新版本、更新通道和安裝方式。
- `用量`：新增 `上下文壓力`，直接看哪些會話更接近上下文上限，哪裡可能變慢或變貴。
- `記憶`：新增 `記憶狀態`，直接看每個智能體的記憶是否可用、可搜索、需不需要檢查。

## 適合誰
- 已經在用 OpenClaw、想要一個統一控制中心的團隊或個人
- 在同一台機器或可達本地環境裡運行 OpenClaw 的使用者
- 想公開發佈一個安全優先的 OpenClaw 控制台，而不是做通用 agent 平台的人

## 截圖
以下截圖來自一個本地 OpenClaw 環境：

<table>
  <tr>
    <td width="56%">
      <img src="docs/assets/token-share-zh.png" alt="OpenClaw Control Center 中文 token 消耗歸因截圖" width="100%" />
    </td>
    <td width="44%">
      <img src="docs/assets/staff-zh.png" alt="OpenClaw Control Center 中文員工頁截圖" width="100%" />
    </td>
  </tr>
  <tr>
    <td><strong>Token 消耗歸因</strong><br />直接看定時任務 token 是被哪些任務吃掉的，占比一眼可見。</td>
    <td><strong>員工頁</strong><br />直接看誰在工作、誰待命、最近產出和排班狀態。</td>
  </tr>
</table>

<table>
  <tr>
    <td width="56%">
      <img src="docs/assets/collaboration-zh.png" alt="OpenClaw Control Center 中文協作頁截圖" width="100%" />
    </td>
    <td width="44%">
      <img src="docs/assets/settings-insights-zh.png" alt="OpenClaw Control Center 中文安全與更新狀態截圖" width="100%" />
    </td>
  </tr>
  <tr>
    <td><strong>協作頁</strong><br />直接看多 agent 在同一條線程裡討論、拍板、執行、交接和評審，而不是把協作關係藏在不同會話裡。</td>
    <td><strong>安全與更新狀態</strong><br />直接看當前風險、影響、下一步建議，以及當前版本和最新版本。</td>
  </tr>
</table>

## hall 如何接入你現有的 agent
- hall 會讀取當前 OpenClaw 運行環境裡的 roster，直接使用你已經在用的 agent id 和顯示名。
- 已有用戶不需要把 agent 改名成 `pandas`、`coq`、`monkey` 這類 control-center 示例名，直接接入即可。
- hall 的角色建議只是啟髮式，不是強綁定；如果你的 roster 名字裡帶有 `manager`、`planner`、`builder`、`qa` 之類信號，會優先用這些信號，否則會平滑降級，不會因為名字不匹配而卡住。
- hall 運行時現在會把 `surface`、`workspaceRoot`、`workdir`、關鍵入口文件和 artifact 引用一起傳給 agent，讓 repo-aware 的任務盡量獲得和其他渠道一致的執行上下文。

## hall 工作流
- 從一條任務開始，第一輪會先留在 `討論中`。
- 如果你沒有顯式 `@` 某個人，hall 會盡量先收兩條短回復，讓第二個人承接第一人的上下文補缺口，而不是重寫一遍。
- 如果你想給整個 hall 統一協作風格，可以直接改倉庫根目錄的 `HALL.md`。它會注入 discussion / execution / handoff 的 prompt，但不會覆蓋 owner 路由和已排好的執行順序。
- 用 `安排後續順序` 來決定誰先做、後面誰接、每一步交接給誰。
- 保存順序 **不會** 自動開始執行。
- 隊列排好後，結論卡會出現 `開始執行（...）`。
- 進入執行後，每個人只做自己這一棒，並在同一條線程裡顯式 `@` 下一位交棒。
- 只有最後一位執行者做完，或者人類明確要求先停下來評審時，才應該進入評審。
- 一輪評審後，可以點 `繼續討論` 回到討論態，再排下一輪順序，然後從同一條線程繼續開始。

## 5 分鐘啟動
```bash
npm install
cp .env.example .env
npm run build
npm test
npm run smoke:ui
npm run smoke:hall
npm run dev:ui
```

然後打開：
- `http://127.0.0.1:4310/?section=overview&lang=zh`
- `http://127.0.0.1:4310/?section=overview&lang=en`

說明：
- 推薦用 `npm run dev:ui` 啟動界面；它比 `UI_MODE=true npm run dev` 更穩，尤其是 Windows shell。
- `npm run dev` 只會執行一次 monitor，不會啟動 HTTP UI。

## 分區功能說明

### 總覽
- 給非技術用戶看的主操作頁。
- 集中展示當前總控態勢、待處理事項、運行異常、停滯執行、預算風險、誰在忙、哪些地方需要優先關注。
- 最適合快速回答一句話：`OpenClaw 現在整體正常嗎？`

### 用量
- 展示今日、7 天、30 天的用量和花費趨勢。
- 包含訂閱窗口、配額消耗、用量結構、上下文壓力和數據連接狀態。
- 最適合判斷花費或額度是否開始有風險。

### 員工
- 展示誰現在真的在工作，誰只是有排隊中的任務。
- 明確區分「正在執行」和「下一項」，避免把 backlog 誤認為正在跑。
- 如果員工卡片顯示 `工作區未寫明職責`，優先看 [FAQ 與最佳實踐](docs/FAQ.md) 的第 1 條。
- 最適合判斷誰忙、誰閒、誰卡住、誰在等待。

### 協作
- hall-first 的多 agent 工作群：同一條線程裡先討論，再排順序，再開始執行、交接和評審。
- 運行時回復會直接回寫到大廳時間線；需要更深證據時，再打開 linked room 看細節。
- 預期風格更像真實員工群：討論時短回復補缺口，執行時只認一個 owner，交接時顯式 `@下一位`，最後才評審。
- 最適合理解「這件事是誰在做、下一步交給誰、為什麼現在能繼續往前推進」。

### 記憶
- 一個直接基於源文件的記憶工作台，用來查看和編輯每日記憶與長期記憶。
- 範圍跟隨 `openclaw.json` 裡的活躍 agent，不會把已刪除 agent 繼續顯示出來。
- 現在還會直接告訴你每個智能體的記憶是否正常、可搜索、是否需要檢查。
- 最適合查看或維護當前 OpenClaw 團隊真實在用的記憶內容。

### 文檔
- 一個直接基於源文件的文檔工作台，用來查看和編輯共享文檔與 agent 核心文檔。
- 打開的是實際源文件，保存後也直接寫回同一個源文件。
- 最適合維護系統背後真正生效的工作文檔。

### 任務
- 把任務板、排期、審批、執行鏈和運行證據放在同一個分區裡。
- 能幫助區分哪些只是看板映射，哪些已經有真實執行證據，哪些任務卡住了、需要跟進或待審。
- 最適合理解「現在到底在做什麼、只是計劃了什麼、哪些需要你介入」。

### 設置
- 展示安全模式、連接器狀態和數據鏈路預期。
- 會明確告訴你哪些數據已經接上，哪些還只是部分可見，哪些高風險動作是故意關閉的。
- 現在還包含 `接線狀態`、`安全風險摘要` 和 `更新狀態` 三張關鍵卡片。
- 最適合排查環境配置、解釋為什麼某些信號缺失。

## 這不是什麼
- 不是 OpenClaw 本體的替代品
- 不是面向所有 agent 技術棧的通用平台
- 不是托管式 SaaS 控制台

## 核心約束
- 只修改 `control-center/` 目錄內的文件
- 默認 `READONLY_MODE=true`
- 默認 `LOCAL_TOKEN_AUTH_REQUIRED=true`
- 默認 `IMPORT_MUTATION_ENABLED=false`
- 默認 `IMPORT_MUTATION_DRY_RUN=false`
- 開啟鑒權時，導入/導出和所有改狀態接口都需要本地 token
- 審批動作有硬開關，默認關閉：`APPROVAL_ACTIONS_ENABLED=false`
- 審批動作默認 dry-run：`APPROVAL_ACTIONS_DRY_RUN=true`
- 不會改寫 `~/.openclaw/openclaw.json`

## `LOCAL_API_TOKEN` 是什麼
- `LOCAL_API_TOKEN` 是你自己在 `.env` 裡設置的「本機共享口令」。
- 當 `LOCAL_TOKEN_AUTH_REQUIRED=true` 時，它用於保護保存、導入/導出副作用、審批，以及 hall / task-room 裡的寫操作。
- 常見首次配置方式：
  - 保持 `LOCAL_TOKEN_AUTH_REQUIRED=true`
  - 把 `LOCAL_API_TOKEN` 設成一串足夠長的隨機字符串
  - 在 UI 提示輸入關鍵操作口令時，輸入同一個值
- 如果鑒權開關開著、但 `LOCAL_API_TOKEN` 沒配置，關鍵寫操作會按設計被攔截。

## 快速開始
1. `npm install`
2. `cp .env.example .env`
3. 第一次接入盡量保持安全默認值；只有在你的 OpenClaw 環境不是默認路徑時，再改 `GATEWAY_URL` 或路徑覆蓋項
4. 如果你要測試保存、導入或 hall 寫操作，先在 `.env` 裡把 `LOCAL_API_TOKEN` 設成一串足夠長的隨機字符串
5. `npm run build`
6. `npm test`
7. `npm run smoke:ui`
8. `npm run smoke:hall`
9. `npm run dev:ui`

## Docker 部署
- 可以，控制中心支持通過 Docker 運行。
- 真正關鍵的不只是 Docker，而是容器裡能否看到同一套 OpenClaw 數據路徑，並且能連到 Gateway。
- 倉庫裡已經放了一套最小樣板：`Dockerfile` 和 `docker-compose.example.yml`。
- 如果你的 OpenClaw 本身也是 Docker 部署，重點把這些映射對：
  - `GATEWAY_URL`
  - `OPENCLAW_HOME`
  - `OPENCLAW_CONFIG_PATH`
  - `OPENCLAW_WORKSPACE_ROOT`
  - 如果你還想看 Codex 用量 / 訂閱，再補 `CODEX_HOME`
- 常見本地啟動方式：
  - `cp .env.example .env`
  - 按實際路徑修改 `docker-compose.example.yml` 裡的掛載和 `LOCAL_API_TOKEN`
  - `docker compose -f docker-compose.example.yml up --build`
- 如果 UI 需要通過反向代理、局域網地址或 Tailscale 訪問，再額外設置：
  - `OPENCLAW_CONTROL_UI_URL`
  - `UI_BIND_ADDRESS=0.0.0.0`

## 安裝與上手

### 1. 開始前準備
你最好已經有：
- 一個可用的 OpenClaw 安裝
- 一個可連接的 OpenClaw Gateway
- 當前機器上的 `node` 和 `npm`
- 對 OpenClaw 主目錄的讀取權限

如果你希望 `用量 / 訂閱` 信息更完整，當前機器最好還能讀到：
- `~/.openclaw`
- `~/.codex`
- OpenClaw 訂閱快照文件，尤其是它不在默認位置時

### 2. 安裝項目
```bash
git clone https://github.com/TianyiDataScience/openclaw-control-center.git
cd openclaw-control-center
npm install
cp .env.example .env
```

如果 OpenClaw 說「倉庫缺少 `src/runtime`」或「缺少核心源碼」，先不要改代碼。這個倉庫的標準結構本來就包含：
- `package.json`
- `src/runtime`
- `src/ui`
- `.env.example`

這類報錯通常意味著：
- 當前目錄不是 `openclaw-control-center` 倉庫根目錄
- clone 到了錯誤倉庫
- checkout / 下載不完整
- agent 在錯誤 workspace 裡執行

### 3. 默認推薦：讓你自己的 OpenClaw 直接完成安裝與接線
最推薦的接入方式，不是你手動一項項配，而是直接把下面這段安裝指令交給你自己的 OpenClaw。

如果你想直接複製獨立文件，用這個：
- [INSTALL_PROMPT.md](INSTALL_PROMPT.md)
- [INSTALL_PROMPT.en.md](INSTALL_PROMPT.en.md)

它應該一次性幫你做完這些事：
- 檢查本機 OpenClaw / Gateway / 路徑
- 安裝依賴
- 創建或修正 `.env`
- 保持安全默認值
- 跑 `build / test / smoke`
- 告訴你最後該執行什麼命令、該看哪些頁面

這段安裝指令已經考慮了這些常見情況：
- 用戶沒有 GPT / Codex 訂閱，或者沒有可讀的訂閱快照
- 用戶的 OpenClaw 底層不是訂閱，而是 API key / 其他 provider（例如 OpenAI API、Anthropic、OpenRouter 等）
- `~/.openclaw`、`~/.codex`、Gateway 地址、端口都不是默認值
- 一台機器上存在多套 OpenClaw home、多個可能的 Gateway，或者當前項目不是默認 workspace
- 機器上的活躍 agent 名單和本倉庫示例完全不同
- 機器當前只能本地構建，暫時還接不上 live Gateway
- 機器缺少 `node` / `npm`、沒有 npm registry 網絡、或者倉庫目錄沒有寫權限
- 某些數據源缺失，但控制中心仍然應該先以「安全只讀」方式跑起來

直接把下面整段原樣交給 OpenClaw：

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
4. 確認這台機器上有哪些前提是真正存在的，哪些是缺失但允許降級的。
5. 如果機器上存在多個候選 `OPENCLAW_HOME`、多個可能的 Gateway，或多個 workspace，不要猜。
6. 如果缺少會導致「完全無法啟動控制中心」的必要條件，直接停止並明確告訴我缺什麼。
7. 如果缺少的只是增強型數據源，不要停止安裝；繼續並把這些項標記為「安裝可繼續，但相關頁面會部分缺失」。
8. 不要假設任何固定 agent 名稱。若 `openclaw.json` 可讀，就以它為準。

第二階段：安裝項目
9. 確認當前目錄是 control-center 倉庫根目錄。如果還沒有 clone，先執行：`git clone https://github.com/TianyiDataScience/openclaw-control-center.git`
10. 先確認倉庫本體完整。
11. 如果缺少 `src/runtime`、`src/ui` 或 `package.json`，不要繼續安裝，重新 clone：`https://github.com/TianyiDataScience/openclaw-control-center.git`。
12. 運行依賴安裝。
13. 如果 `.env` 不存在，就從 `.env.example` 創建；如果存在，就在保留安全默認值的前提下修正它。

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
   - CODEX_HOME
   - OPENCLAW_SUBSCRIPTION_SNAPSHOT_PATH
   - UI_PORT
16. 如果 `CODEX_HOME` 不存在，或者這台機器根本沒有 Codex / GPT 訂閱數據，不要強行填假路徑；保留為空，並在結果裡明確說明「Usage / Subscription 將部分可見或不可見」。

第四階段：驗證安裝
17. 運行：
   - npm run build
   - npm test
   - npm run smoke:ui
18. 如果有任何一步失敗，停止並告訴我：
   - 哪一步失敗了
   - 原因是什麼
   - 我下一步該怎麼修
19. 如果 build / test / smoke 通過，但 live Gateway 仍不可達，也不要把這次接入判定為失敗；要把結果歸類為「本地 UI 已可用，但 live 觀測尚未接通」。

第五階段：交付可啟動結果
20. 如果驗證通過，輸出：
   - 你實際修改了哪些 env 值
   - 最終 `.env` 中哪些值沿用了默認值
   - 我下一步啟動 UI 的準確命令
   - 我應該先打開的 3 個頁面
   - 哪些信號如果為空，屬於「正常但未接線完全」
   - 哪些能力現在已經可用
   - 哪些能力因為當前機器沒有相關數據源而處於降級狀態
   - 如果我以後補上訂閱 / Codex / Gateway，只需要補哪幾個 env 或前置條件
```

## 最佳實踐
- 如果這個控制中心主要給運營或觀察用，第一輪上線盡量保持只讀。
- 如果你準備聯繫 OpenClaw 官方或國際社區，倉庫首頁默認英文更合適，但中文入口應該保持一眼可見。
- richer usage / subscription / collaboration 這些面板是增強層，不該成為第一次啟動的阻塞項。

## 對外展示與聯繫官方
- 明天可以直接複製的 X / Discord showcase 文案在 [docs/SHOWCASE.md](docs/SHOWCASE.md)。
- 如果你要聯繫 OpenClaw 官方，重點講 operator value：觀測、確定性、協作、用量、記憶、安全。

## 開源與發佈衛生
- 倉庫已經包含 `.gitignore`、`LICENSE` 和可發佈的 package 元數據。
- `GATEWAY_URL` 可配置，不再綁定單一本地 socket。
- 公開文檔統一使用通用 `~/.openclaw/...` 路徑，不包含機器私有 home 目錄。
- 每次公開推送前，建議先運行 `npm run release:audit`。
- 獨立倉庫發佈流程見 [docs/PUBLISHING.md](docs/PUBLISHING.md)。
