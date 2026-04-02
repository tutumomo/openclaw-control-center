# 多機器 OpenClaw 環境設定指南

本文說明如何在同一個瀏覽器內，同時管理多台電腦上的 OpenClaw 實例。

---

## 架構原則

Control Center 每個實例只連接**一個** OpenClaw Gateway（透過 `GATEWAY_URL`）。
要管理 N 台機器，需要 N 個 Control Center 實例（或 N 個瀏覽器分頁指向不同機器）。

```
瀏覽器分頁 1  →  Control Center :4310  →  OpenClaw Gateway A (本機 WSL)
瀏覽器分頁 2  →  Control Center :4311  →  OpenClaw Gateway B (本機 Windows)
瀏覽器分頁 3  →  http://100.96.109.9:4310/  →  Control Center on chengmac-mini
瀏覽器分頁 4  →  http://100.102.72.78:4310/  →  Control Center on macbook-air
瀏覽器分頁 5  →  http://100.89.131.80:4310/  →  Control Center on rtxa4000
```

---

## 情境一：同台 Windows 電腦，管理 WSL + Windows 兩個 OpenClaw

### 前置確認

**確認 WSL OpenClaw Gateway 可從 Windows 主機存取：**

```bash
# 在 WSL 內執行，確認 Gateway 實際監聽地址
openclaw gateway status

# 確認 WSL2 IP（每次重開機可能改變）
ip addr show eth0 | grep "inet "
```

WSL2 的 loopback (`127.0.0.1`) 在 Windows 主機通常可直接存取。
若無法連線，可用以下指令做 port forwarding：

```powershell
# 在 Windows PowerShell（以系統管理員執行）
# 將 Windows 的 18790 port 轉發到 WSL 的 18789
netsh interface portproxy add v4tov4 listenport=18790 listenaddress=0.0.0.0 connectport=18789 connectaddress=$(wsl hostname -I | awk '{print $1}')

# 確認設定
netsh interface portproxy show all

# 移除（若需要）
netsh interface portproxy delete v4tov4 listenport=18790 listenaddress=0.0.0.0
```

### 設定步驟

**WSL 端 Control Center（連接 WSL OpenClaw）：**

```bash
# 在 WSL 內，於 control center repo 目錄
cp .env.example .env
```

編輯 `.env`：

```env
GATEWAY_URL=ws://127.0.0.1:18789
UI_PORT=4310
UI_MODE=false
READONLY_MODE=true
LOCAL_TOKEN_AUTH_REQUIRED=true
LOCAL_API_TOKEN=<設定一個長隨機字串>
```

啟動：

```bash
npm run dev:ui
# 瀏覽器開啟 http://localhost:4310/
```

**Windows 端 Control Center（連接 Windows OpenClaw）：**

在 Windows 另外 clone 一份 repo，或在同一份 repo 用不同設定檔：

```env
GATEWAY_URL=ws://127.0.0.1:18789
# 若 Windows OpenClaw 用不同 port，改成對應值
UI_PORT=4311
UI_MODE=false
READONLY_MODE=true
LOCAL_TOKEN_AUTH_REQUIRED=true
LOCAL_API_TOKEN=<設定另一個長隨機字串>
```

啟動：

```powershell
# Windows PowerShell
$env:UI_PORT="4311"; npm run dev:ui
# 或在 .env 直接設定 UI_PORT=4311
```

瀏覽器：
- Tab 1 → `http://localhost:4310/`（WSL 的 OpenClaw）
- Tab 2 → `http://localhost:4311/`（Windows 的 OpenClaw）

---

## 情境二：透過 Tailscale 管理 4 台遠端電腦

### 你的機器資訊

| 機器 | Tailscale IP | SSH Host | 備註 |
|------|-------------|----------|------|
| chengmac-mini | `100.96.109.9` | `chengmac-mini` | macOS |
| macbook-air | `100.102.72.78` | `macbook-air` | macOS |
| rtxa4000 | `100.89.131.80` | `rtxa4000` | Linux, Port 2222 |
| rtx4080 | `100.125.68.57` | `rtx4080` | Linux, Port 2222（無 Tailscale）|
| 本機 Windows | 無 Tailscale | - | 僅本機存取 |

### 每台機器的 .env 設定

在每台機器上，`.env` 需加入以下設定讓 UI 可從 Tailscale 網路存取：

**chengmac-mini（`100.96.109.9`）：**

```env
GATEWAY_URL=ws://127.0.0.1:18789
OPENCLAW_CONTROL_UI_URL=http://100.96.109.9:4310/
# OPENCLAW_CONTROL_UI_URL 設定非本機 IP 時，UI 自動 bind 0.0.0.0
UI_PORT=4310
UI_MODE=false
READONLY_MODE=true
LOCAL_TOKEN_AUTH_REQUIRED=true
LOCAL_API_TOKEN=<獨立的長隨機字串>
```

**macbook-air（`100.102.72.78`）：**

```env
GATEWAY_URL=ws://127.0.0.1:18789
OPENCLAW_CONTROL_UI_URL=http://100.102.72.78:4310/
UI_PORT=4310
READONLY_MODE=true
LOCAL_TOKEN_AUTH_REQUIRED=true
LOCAL_API_TOKEN=<獨立的長隨機字串>
```

**rtxa4000（`100.89.131.80`）：**

```env
GATEWAY_URL=ws://127.0.0.1:18789
OPENCLAW_CONTROL_UI_URL=http://100.89.131.80:4310/
UI_PORT=4310
READONLY_MODE=true
LOCAL_TOKEN_AUTH_REQUIRED=true
LOCAL_API_TOKEN=<獨立的長隨機字串>
```

> 若想明確指定 bind address，可加：`UI_BIND_ADDRESS=0.0.0.0`

### 在遠端機器啟動 Control Center

SSH 登入後啟動（以 chengmac-mini 為例）：

```bash
ssh chengmac-mini

cd ~/openclaw-control-center    # 或你的 repo 路徑
npm run dev:ui &                 # 背景執行
# 或使用 pm2 保持常駐
pm2 start ecosystem.config.cjs
```

使用 `ecosystem.config.cjs`（repo 內已附）以 pm2 管理：

```bash
# 安裝 pm2（若尚未安裝）
npm install -g pm2

# 在每台機器啟動
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup    # 設定開機自動啟動
```

### 防火牆 / 網路設定

**macOS（chengmac-mini, macbook-air）：**

```bash
# 確認 4310 port 可從 Tailscale 網卡存取
# macOS 防火牆通常允許特定 app，node 應可通過
# 若需要，在系統偏好設定 > 安全性 > 防火牆 > 允許 node
```

**Linux（rtxa4000）：**

```bash
# 若使用 ufw
sudo ufw allow from 100.64.0.0/10 to any port 4310   # 只允許 Tailscale 網段

# 若使用 iptables
sudo iptables -A INPUT -s 100.64.0.0/10 -p tcp --dport 4310 -j ACCEPT
```

### 瀏覽器分頁設定

完成後，在你的 Windows 瀏覽器開啟以下分頁：

| 分頁 | URL | 管理目標 |
|------|-----|---------|
| 1 | `http://localhost:4310/` | 本機 WSL OpenClaw |
| 2 | `http://localhost:4311/` | 本機 Windows OpenClaw |
| 3 | `http://100.96.109.9:4310/` | chengmac-mini |
| 4 | `http://100.102.72.78:4310/` | macbook-air |
| 5 | `http://100.89.131.80:4310/` | rtxa4000 |

> **rtx4080**（`100.125.68.57`）目前沒有 Tailscale，需先安裝 Tailscale 或改用 SSH tunnel 方式存取。

---

## rtx4080 無 Tailscale 的替代方案：SSH Tunnel

若 rtx4080 暫時無法安裝 Tailscale，可透過已有 Tailscale 的機器中繼：

```bash
# 從本機透過 rtxa4000 跳板，把 rtx4080 的 4310 映射到本機 4315
# 前提：rtxa4000 可 SSH 到 rtx4080（需確認內網或直連）
ssh -L 4315:localhost:4310 -J rtxa4000 tutumomo@<rtx4080-local-ip> -p 2222 -N
```

或直接在 rtx4080 上執行 SSH reverse tunnel（從 rtx4080 推到有 Tailscale 的機器）：

```bash
# 在 rtx4080 執行，將本地 4310 反向 tunnel 到 rtxa4000 的 4316
ssh -R 4316:localhost:4310 tutumomo@100.89.131.80 -p 2222 -N
```

然後在瀏覽器開啟 `http://100.89.131.80:4316/`。

---

## 快速驗證清單

在每台機器設定完畢後，執行以下確認：

```bash
# 1. Control Center 可正常啟動
npm run smoke:ui

# 2. Hall smoke 測試
npm run smoke:hall

# 3. 從 Tailscale IP 測試連線（在另一台機器或本機執行）
curl http://100.96.109.9:4310/api/healthz
# 應回傳 JSON，包含 "ok": true 或類似健康狀態
```

---

## 安全建議

- 每台機器設定**不同**的 `LOCAL_API_TOKEN`
- Tailscale 網路本身已加密，但仍建議不要把 `LOCAL_TOKEN_AUTH_REQUIRED` 設為 `false`
- `READONLY_MODE=true` 預設保持，只在需要寫入操作時才針對特定機器開啟
- 不要把 `.env` 檔案 commit 到 git（已在 `.gitignore` 排除）
