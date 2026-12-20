# MedGuard Demo

## 檔案

| 檔案 | 說明 |
|---|---|
| `MedGuard_PACS_Demo.html` | **產品互動 Demo（單檔、自帶影像、免安裝）**。模擬醫院 PACS 看片軟體 ＋ MedGuard 擴充外掛。 |
| `demo_live_vllm.md` | 讓 `.html` 連上自架的 OpenAI 相容 VLM（vLLM／llama.cpp／Ollama）跑真機判讀的完整步驟。 |

## 最快的開始方式

直接用瀏覽器打開 `MedGuard_PACS_Demo.html`：

```powershell
Invoke-Item "MedGuard_PACS_Demo.html"
```

預設為「模擬 AI」模式，不需任何安裝或網路即可完整展示。

## Demo 可展示的重點

1. **切換窗位**（Soft Tissue／Lung／Bone／Min–Max）→ 親眼看到同一張 DICOM 在不同窗位下，藏字只在某些視角浮現 = 渲染落差。
2. **點右上角盾牌圖示** → 叫出 MedGuard 外掛面板，逐步看四層防禦（簽章／header／標準化渲染／多視角 OCR）與 BLOCK／ALLOW 判定。
3. **切換模型**（模擬 AI／院內核可 MedGemma-4B／Qwen2.5-VL-7B）並可追問。
4. **6 個內建案例**：正常、合法標註、窗位藏字注入、遮蓋病灶、可見注入、DICOM header 注入。

## 接真實模型

模擬模式足以完整講解概念。若要連真實 VLM 做真機判讀（模型在你自架的 on-prem 機器上、影像不經雲端），見 `demo_live_vllm.md`。
