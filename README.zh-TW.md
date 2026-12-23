[![Language](https://img.shields.io/badge/English-%E4%B8%AD%E6%96%87-2ea44f?labelColor=white&style=flat)](README.md)

# Shawn Chen (陳鈺翔)

> 新北市, 台灣 • [sish355155@gmail.com](mailto:sish355155@gmail.com)
> [GitHub](https://github.com/Bookweight)

**國立臺灣科技大學 (NTUST) 資訊工程碩士生**
**專注領域：** AI 基礎架構 | LLM 應用 | 文件理解

---

### 學歷

* **資訊工程研究所 碩士**
    * 國立臺灣科技大學 (NTUST)
* **資訊工程學系 學士**
    * 國立臺灣海洋大學 (NTOU)

---

### 實習經歷

**IT 工程師實習生 (ICSD) — 台灣積體電路製造股份有限公司 (TSMC)**
<br>
新竹市, 台灣 | 2026.07 – 2026.08

* 與團隊合作開發企業內部 **AI 客服 Chatbot**，參與需求分析、架構設計到正式上線的完整流程。
* 開發聊天介面與 **Spring Boot** API 中介層，串接整合 **RAG** 與 **MCP** 的 LLM Agent 工作流程。
* **技術堆疊**：`Java` `Spring Boot` `n8n` `RAG` `MCP` `GitLab CI/CD` `Kubernetes`

---

### 競賽獲獎

| 年份 | 競賽 | 成績 |
| :--- | :--- | :--- |
| 2026 | 玉山人工智慧公開挑戰賽 (AI CUP)：Agent 基金經理人 | **第 20 名**，前標獎狀 |
| 2025 | 玉山人工智慧公開挑戰賽 (AI CUP)：警示帳戶偵測 | **790 隊中第 23 名 (前 3%)**，前標獎狀 |

---

### 精選研究與專案

#### 1. LLM Agent ETF 投資組合管理 (玉山 AI CUP 2026)
> **主題：** AI Agent 與流程自動化 (第 20 名，4 人團隊)
* **功能**：每日自動執行的流程，彙整交易所、市場與新聞資料，從 150 檔標的產生交易決策。
* **核心概念**：結合規則式配置策略與 LLM 判斷，並以驗證程式在每次提交前檢查下單計算、持股上限與現金比例。
* **技術堆疊**：`Python` `JavaScript` `LLM Agent` `Automation`

#### 2. 實驗狀態小工具 (Experiment Status Widget)
[**[檢視專案]**](https://github.com/Bookweight/Experiment_status_APPwidget)
> **主題：** GPU 伺服器監控
* **功能**：在手機上顯示訓練伺服器的實驗進度、預計完成時間與 GPU 使用狀況，並在 GPU 閒置時發送通知。
* **核心概念**：伺服器只將小型 JSON 推送到 GitHub Gist，不需開放任何對外連線埠；僅使用 Python 標準函式庫。
* **技術堆疊**：`Python` `cron` `GitHub Gist` `ntfy`

#### 3. 每日論文翻譯推薦系統 (Marker-Gemini-Translator)
[**[檢視專案]**](https://github.com/Bookweight/Marker-Gemini-Translator.git)
> **主題：** 自動化 AI 研究助手
* **功能**：一套自動化系統，用於抓取、推薦並翻譯每日研究論文。
* **核心概念**：將原有的 Shell/Python 混合流程重構為 **純 Python 架構**。整合 **Google Gemini SDK** 以獲得高語境感知的翻譯品質，並使用 **Marker** 進行高保真 PDF 轉 Markdown 處理。
* **技術堆疊**：`Python` `Google Gemini` `Marker` `Automation`

#### 4. 基於聯邦學習的惡意軟體分類
[**[檢視專案]**](https://github.com/Bookweight/Malware-classification-using-federated-learning.git)
> **主題：** 隱私保護 AI 與電腦視覺
* **核心架構**：使用多模態輸入對病毒原始碼（灰階圖）及 API 呼叫序列（彩色圖）進行分類。
* **核心概念**：實作結合 **差異隱私 (Differential Privacy)** 的 **聯邦學習 (Federated Learning)** 架構，以防禦後門攻擊（數據投毒）。
* **技術堆疊**：`Python` `PyTorch` `CUDA` `Federated Learning`

#### 5. 玉山人工智慧公開挑戰賽 2025：警示帳戶偵測
> **主題：** 金融詐欺偵測 (前 3% 成績)
* **成就**：在 790 支隊伍中排名 **第 23 名**。
* **技術細節**：處理包含交易明細的高度 **不平衡資料集**。透過進階特徵工程優化模型以最大化 F1-score。
* **技術堆疊**：`LightGBM` `XGBoost` `Imbalanced Learning` `Scikit-learn`

#### 6. 社群媒體熱門文章預測器
[**[檢視專案]**](https://github.com/Bookweight/Social-Media-Trending-Post-Predictor.git)
> **主題：** 即時數據分析
* **功能**：透過自製爬蟲抓取即時 PTT 數據，預測未來 2 小時內的 **前 10 大熱門文章**。
* **表現**：達成 **NDCG@10 0.97 的準確率**。
* **技術堆疊**：`Python` `Web Crawler` `Time-series Prediction`

---

### 工程與硬體實作

#### 停車管理工具 (學士畢業專題)
[**[檢視專案]**](https://github.com/Bookweight/Graduation-Project.git)
* **描述**：利用 **YOLO** 物件偵測技術建立自動化停車位管理工具。針對即時監控進行優化。
* **技術堆疊**：`YOLO` `Computer Vision` `Python`

#### FPGA 設計實務
[**[檢視專案]**](https://github.com/Bookweight/FPGA-design-practice.git)
* **描述**：在 **Quartus** 上使用 **VHDL** 建立數位邏輯設計。於 **ModelSIM** 驗證功能，並將實作載入至 **STC89C52RC** 單晶片。
* **技術堆疊**：`VHDL` `Quartus` `ModelSIM`

#### 日誌文件應用程式
[**[檢視專案]**](https://github.com/Bookweight/Java-APP-project.git)
* **描述**：開發具備 GUI 的桌面應用程式，用於記錄每日工作文件。嚴格遵循 **物件導向 (OOP)** 原則建構。
* **技術堆疊**：`Java` `Swing` `OOP`

#### 教室借用系統
[**[檢視專案]**](https://github.com/Bookweight/NTOUClassroomBorrowing.git)
* **描述**：實作特定後端模組與 **RESTful API**。優化查詢邏輯以處理併發預約衝突。
* **技術堆疊**：`Java` `Spring` `SQL`

---

### 專業技能

**➤ 程式語言**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-F34B7D?style=flat-square&logo=chip&logoColor=white)
![Shell Script](https://img.shields.io/badge/Shell_Script-121011?style=flat-square&logo=gnu-bash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**➤ AI 與資料科學**
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)

**➤ 硬體與嵌入式系統**
<br>
![FPGA](https://img.shields.io/badge/FPGA-007ACC?style=flat-square&logo=intel&logoColor=white)
![Quartus](https://img.shields.io/badge/Quartus-005497?style=flat-square&logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/ModelSim-139E7C?style=flat-square&logo=siemens&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=Raspberry%20Pi&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-555555?style=flat-square&logo=assemblyscript&logoColor=white)

**➤ 工具與平台**
<br>
![Git](https://img.shields.io/badge/Git-F05033?style=flat-square&logo=git&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
