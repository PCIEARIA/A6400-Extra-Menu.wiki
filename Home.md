# 歡迎來到 A6400 Extra-Menu 官方 Wiki

**A6400 Extra-Menu** 是專為 **Sony α6400（ILCE-6400 FW 2.00）** 與 **Sony α6100（ILCE-6100 FW 1.00）** 打造的原生系統 **MENU 第 7 分頁（Tab 7）擴充模組套件**。全程 **100% RAM-Only 安全執行**，絕不修改 `/usr` 或 `WBI1` 唯讀韌體分區，拔出記憶卡或一鍵回滾即可還原純淨原廠系統。

| 原生透明即時取景硬體 LUT | 原生系統 MENU 第 7 分頁「擴充模組」 |
| :---: | :---: |
| ![Live LUT](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-v523-live-lut.jpg) | ![Tab 7 Menu](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-v523-tab7-menu.jpg) |

---

## 🔥 最新版本動態：`V5.5.1-Hotfix`（強烈建議升級）

> **致歉與緊急修復**：先前 `V5.4.6-SKer` 與 `V5.5.0-SELDv1` 未處理 Sony A6400 關機再開機的 **WBI 休眠熱喚醒（Suspend-to-RAM）** 狀態，造成關機再開機後「膠片模擬 LUT」遭鎖死無法開啟。**[`v5.5.1-hotfix`](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix)** 已徹底修復並新增以下改進：
> 1. **根治關機再開機 LUT 鎖死 Bug**，同時 100% 保留關機原廠色彩還原保護。
> 2. **新增「右滑喚出 LUT」（`2.3 KB`）**：在拍攝介面從**螢幕右側向左滑**直接喚出原廠透明 LUT 滾輪。
> 3. **精簡移除「分頁圖示外觀」**，少 1 個系統掛鉤、Tab 7 自動沿用原廠第 6 分頁圖示更清爽。

---

## 📋 機型與版本選擇對照表

| 適用機型 / 需求 | 推薦版本 | 核心亮點 | 注意事項 |
| :--- | :--- | :--- | :--- |
| **A6400（FW 2.00，2021 批次首選）** | [**`V5.5.1-Hotfix`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix) | 修復關機再開機 LUT 鎖死＋右滑喚出原廠 LUT＋原生雙重曝光 40% 鬼影＋靜音快門解鎖＋SD WAV 快門音＋10-bit 4:2:2 | **2019 早期批次尚未實機測試**（已完成靜態位址核驗，BootGuard 與拔卡急停全程保護） |
| **A6400（僅需純淨舊版）** | [**`V5.4.5-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.4.5-universal) | 2019 / 2021 雙批次長期驗證穩定版（不含雙重曝光／靜音解鎖／右滑手勢） | 無 WBI 休眠鎖死問題 |
| **A6400（需要選單全觸控）** | [**`V5.2.7-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.2.7-universal) | 最後一個保留「選單全觸控（MTF2）」的歷史版本 | 無後續新功能 |
| **A6100（FW 1.00，2019 & 2021）** | [**`V5.3.2-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.3.2-a6100-universal) | 雙出廠批次自動辨識＋**解鎖 S-Log / 相片設定檔（PP）**＋全套 Tab 7 模組 | 僅限 ILCE-6100 FW 1.00 |

---

## 🧭 章節導覽

1. 👉 [**安裝、升級與安全回滾指南**](Install-and-Rollback)（Win 免 WSL / WSL2 / macOS AI 一鍵刷機 / 拔卡回原廠）
2. 👉 [**硬體膠片模擬與自訂 SD LUT 教學**](Live-Film-LUT-Guide)（右滑手勢、`.cube` 轉檔、18 格 SD 卡包）
3. 👉 [**原生雙重曝光與 40% 鬼影疊層指南**](Double-Exposure-Guide)（佳能 5 模式、AF-C 零閃爍與 EVF）
4. 👉 [**自訂 SD WAV 快門音與靜音快門解鎖**](Shutter-Sounds-and-Silent-Unlock)（`/SOUNDS/` 5 槽免轉碼 WAV）
5. 👉 [**10-bit 4:2:2 電影錄影設定指南**](Cine422-10bit-Video-Guide)（4K / 1080p 防綠屏與 PP 搭配）
6. 👉 [**常見問題排錯 FAQ**](FAQ-and-Troubleshooting)（讀卡機驅動還原、原廠色彩還原包、`--diag` 抓 Log）

---

> **⚠️ 嚴正防騙聲明**：本專案 **100% 免費開源**（PolyForm Noncommercial 1.0.0），**嚴禁閒魚／淘寶／拼多多等平台任何形式的商業倒賣或收費代刷**。若你是花錢買到此安裝包，請立即申請退款並檢舉倒賣商家！
