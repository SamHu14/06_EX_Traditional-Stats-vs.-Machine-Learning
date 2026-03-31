# 空間分析專案

## 專案概述

本專案是一個專業的空間分析工作環境，用於處理地理空間資料、進行空間分析和視覺化。專案採用標準的資料科學專案結構，確保程式碼的可重複性和資料管理的最佳實踐。

## 專案架構

```
6_Class/
├── data/                   # 原始資料資料夾
│   └── [各種原始資料檔案]
├── outputs/                # 分析結果輸出資料夾
│   └── [分析結果、圖表、報告]
├── scripts/                # 程式碼腳本資料夾
│   └── pre-lab-Week6.ipynb # Jupyter Notebook 腳本
├── .env                    # 環境變數和 API 金鑰（不上傳 GitHub）
├── .gitignore              # Git 忽略檔案設定
├── README.md               # 專案說明文件
└── Pre-lab-Week6.md        # 課程前置作業文件
```

## 資料夾說明

### `/data` 資料夾
- **用途**：存放所有原始資料檔案
- **注意**：`.tif` 檔案不會上傳到 GitHub（已在 `.gitignore` 中設定）
- **建議**：將原始資料依日期或類型分類存放

### `/outputs` 資料夾
- **用途**：存放所有分析結果、處理後的資料、圖表和報告
- **注意**：此資料夾的內容允許上傳到 GitHub
- **建議**：按分析日期或專案階段組織輸出檔案

### `/scripts` 資料夾
- **用途**：存放所有程式碼腳本，包括：
  - Jupyter Notebook (.ipynb)
  - Python 腳本 (.py)
  - 資料處理腳本
  - 分析函數庫

## 環境設定

### Conda 環境
本專案需要在 `geospatial` 環境中執行。請確保已啟動正確的環境：

```bash
conda activate geospatial
```

### 套件安裝
優先使用 Conda 安裝套件，若 Conda 中無該套件再使用 Pip：

```bash
# Conda 安裝（優先）
conda install package_name

# Pip 安裝（當 Conda 無此套件時）
pip install package_name
```

## API 金鑰管理

敏感的 API 金鑰和配置資訊存放在 `.env` 檔案中：

1. 複製 `.env` 檔案並填入實際的 API 金鑰
2. `.env` 檔案已設定為不上傳到 GitHub
3. 在程式碼中使用 `python-dotenv` 載入環境變數

## 使用方式

1. **啟動環境**：
   ```bash
   conda activate geospatial
   ```

2. **開啟 Jupyter Notebook**：
   ```bash
   jupyter notebook
   ```

3. **執行分析腳本**：
   - 在 `scripts/` 資料夾中找到相關的 Notebook 或 Python 腳本
   - 按照指示執行分析流程

4. **查看結果**：
   - 分析結果會自動儲存到 `outputs/` 資料夾

## Git 版本控制

- 已設定 `.gitignore` 確保敏感資訊不上傳
- `.tif` 檔案不上傳以節省儲存空間
- `outputs/` 資料夾內容允許上傳，便於結果分享

## 注意事項

1. **資料安全**：請勿將 `.env` 檔案中的真實 API 金鑰分享給他人
2. **檔案大小**：大型 `.tif` 檔案應考慮使用外部儲存或資料壓縮
3. **程式碼重複性**：所有分析腳本應確保可重複執行
4. **文件更新**：請隨時更新此 README 文件以反映專案變更

## 聯絡資訊

如有問題或建議，請透過 GitHub Issues 或直接聯繫專案維護者。
