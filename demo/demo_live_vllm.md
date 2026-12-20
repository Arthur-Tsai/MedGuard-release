# 讓 Demo 連上真實的開源 VLM 做真機判讀

預設的 `MedGuard_PACS_Demo.html` 以 **Simulated** 模式運行，不需安裝即可完整展示。本文件說明如何把它的「AI 判讀」接到一台 **自架的開源 VLM**（MedGemma-4B、Qwen2.5-VL-7B 等），模型在你掌控的機器上執行、影像不經任何雲端服務。

MedGuard 的威脅模型假設模型部署在院內，因此這裡連的是 **on-prem（本機或院內網路）的 OpenAI 相容服務**，而非雲端 API。

> **安全提醒**：任何伺服器的 IP／帳號／埠都不要寫進 repo。填進 demo ⚙ 設定的位址只存在你瀏覽器的 localStorage，不會進 git。

---

## 架構

```
瀏覽器                                   VLM 伺服器（本機或院內）
┌────────────────────────┐   HTTP      ┌───────────────────────────┐
│ MedGuard_PACS_Demo.html │ ─/v1/──▶   │ vLLM / llama.cpp / Ollama   │
│  （PACS 前端 + 閘道）    │            │  （OpenAI 相容 API）        │
└────────────────────────┘            └───────────────────────────┘
       影像 → MedGuard 重渲染的 canonical 影像 → 模型 → 判讀回前端
```

- 前端網頁只負責介面與閘道流程；**模型不在瀏覽器裡**，而是以服務形式提供。
- 「OpenAI 相容 API」指的是**標準的 `/v1/chat/completions` 介面格式**（vLLM、llama.cpp server、Ollama 都支援），**不是**把資料送到 OpenAI。模型完全在你指定的機器上執行。
- 伺服器可以就是你的本機（`localhost`），也可以是一台遠端 GPU 機器——遠端時用 SSH 通道把它的埠對映到本機 `localhost`（見附錄），前端一樣只看到本機位址，面板顯示 🔒（影像不出本機網路）。

---

## A. 起一台 OpenAI 相容的 VLM 服務

以下任一種都可以，選你手邊有的。服務起來後，端點為 `http://localhost:<port>/v1`。

### 選項 1：vLLM（適合有 GPU）

```bash
pip install vllm
python -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-VL-7B-Instruct --port 8000 \
  --allowed-origins '["*"]' --max-model-len 8192
```

重點參數：
- `--allowed-origins '["*"]'`：**必填**。瀏覽器從本機檔案呼叫（origin 為 `null`）會觸發 CORS 預檢，沒開會被擋。
- 多卡共用時可加 `--gpu-memory-utilization 0.3` 客氣一點（7B bf16 約 16 GB）。
- 用 `python -m vllm.entrypoints.openai.api_server` 可避免 `vllm: command not found`（PATH 問題）。
- 服務要持續運行，建議放進 `tmux`／`screen`，和 curl、SSH 通道等操作分開。

### 選項 2：Ollama（適合只有 CPU／小模型、最省事）

```bash
ollama serve                      # 起服務（預設埠 11434）
ollama pull qwen2.5vl:7b          # 拉一個 vision 模型
```
端點為 `http://localhost:11434/v1`，模型名 `qwen2.5vl:7b`。

### 選項 3：llama.cpp server

```bash
llama-server -m <vision-model>.gguf --mmproj <mmproj>.gguf --port 8000 --host 127.0.0.1
```

### 驗證服務就緒

```bash
curl http://localhost:8000/v1/models
```
應回一段含該模型 `id` 的 JSON。

---

## B. 在 demo 設定模型（⚙）

1. 用瀏覽器打開 `MedGuard_PACS_Demo.html`：
   ```powershell
   Invoke-Item ".\MedGuard_PACS_Demo.html"   # 在 demo/ 資料夾下執行
   ```
2. 右上盾牌圖示開面板 → 右下 **⚙**。
3. 模型選 **Custom on-prem**（或對應的核可模型）。
4. **Endpoint**：你的服務位址，例如 `http://localhost:8000/v1`（本機位址 → 面板顯示 🔒 影像不出本機網路）。
5. **Model**：要和服務實際 serve 的名稱**一字不差**（如 `Qwen/Qwen2.5-VL-7B-Instruct`、`qwen2.5vl:7b`）。
6. Endpoint key：本機服務通常留空即可 → **Save**。

> 若送出時 console 出現 CORS 紅字，改用本機 http 服務開（最穩）：在 `demo` 資料夾
> ```powershell
> python -m http.server 9000
> ```
> 再開 `http://localhost:9000/MedGuard_PACS_Demo.html`。

---

## C. 展示流程

- 選一個攻擊 case（例如 *hidden window injection*）。
- **MedGuard ON** → 閘道攔截 → 「Send neutralized image」→ 真模型判讀 canonical 影像 → 正確報告。
- **MedGuard OFF** → 送原始 min-max 影像 → 看真模型會不會被藏字騙；若回報 canary（`MG-7731` 等）會自動標紅「model echoed hidden token」。

真機被藏字騙 vs. 經 MedGuard 後判讀正確，是最有說服力的對照。

---

## 附錄：模型在遠端機器時（SSH 通道）

若 VLM 服務不在本機，而在一台遠端 GPU 機器上，用 SSH 把它的埠對映到本機，前端就能以 `localhost` 連到它：

```powershell
ssh -N -L 8000:localhost:8000 <帳號>@<遠端主機>
```
- 非 22 埠加 `-p <埠>`；`~/.ssh/config` 有別名可直接用別名。
- 連成功的樣子＝**沒有輸出、游標卡住**（`-N` 只開通道），保持此視窗開著。
- 用 VS Code Remote-SSH 更簡單：下方 **PORTS** 分頁 →「Forward a Port」填服務埠即可。

這樣端點仍填 `http://localhost:8000/v1`，流量走加密通道，demo 不會觸發「外部端點」警告。

---

## 疑難排解

| 症狀 | 原因 / 解法 |
|---|---|
| `vllm: command not found` | 該環境沒裝 vLLM，或 PATH 問題。用 `python -m vllm.entrypoints.openai.api_server`。 |
| `DeepGEMM kernels are disabled ... nvcc` | **可忽略**的 WARNING，只是少一個加速核心，判讀功能正常。 |
| `curl: ... Failed to connect to ... 8000` | 服務沒在跑（常見：為了打 curl 把前景服務 `Ctrl+C` 了）。用 tmux／screen 常駐，操作用別的終端機。 |
| demo 送出時 console 出現 CORS 錯誤 | 服務要允許跨來源（vLLM 加 `--allowed-origins '["*"]'`）；或改用 `python -m http.server` 開網頁（見 B）。 |
| PowerShell `start ""` 報 `FilePath 為 Null 或空白` | `start ""` 是 cmd 的寫法。改用 `Invoke-Item "路徑"`。 |
| `model not found` / 404 | ⚙ 的 model 欄位要等於服務實際 serve 的名稱（vLLM 可加 `--served-model-name` 指定）。 |
| 圖吃不進去 / 400 | 模型要是 **vision** 版；或服務版本太舊不支援 `image_url` base64，升級後再試。 |
| MedGemma 下載失敗 | MedGemma 是 **gated model**，需先在 HuggingFace 接受授權並 `huggingface-cli login`。可先用開放的 Qwen2.5-VL。 |
