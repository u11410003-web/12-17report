# 12-17report｜相對重力測量實驗報告

此專案為課程實驗報告的靜態網站，使用 HTML、CSS 與原生 JavaScript 製作，預計以 GitHub Pages 發布。

## 網站章節
- 儀器介紹：SCINTREX CG-6 AUTOGRAV
- 實驗過程：移動至測點、架設儀器、調整水平、重複觀測、回測基站
- 實驗資料處理：逐筆讀數、測站平均值、標準差、基站線性漂移改正
- 實驗心得與資料品質提醒

## 資料檔案
- `data/1202_readings.csv`：75 筆逐次重力讀數
- `data/1202_station_means.csv`：15 組設站統計及基站漂移改正資料

目前僅納入兩份 CSV。第三份重力檔案收到後再補入，不預先推估或虛構資料。

## 部署
GitHub Actions workflow：`.github/workflows/pages.yml`。若 Pages 尚未啟用，請至 Repository → Settings → Pages，將 Build and deployment 的 Source 設為 GitHub Actions。
