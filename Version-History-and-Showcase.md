# 歷史版本演進與跨機型實機展示

從最早期的「純英文全屏試驗按鈕」演進至今日深入 Sony 原生系統 Tab 7 的「11 模組全能生態」，每一代都凝聚了大量真實機身的拆解、實拍量測與社群協作。

---

## 一、世代演進總覽（V0 → V5.6.1-GuardFix / V Test / V Lite）

![A6400 Extra-Menu 三條官方發佈路線圖](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/3a41494/docs/images/a6400-release-tracks.png)

| 世代 | 代表版本 | 架構核心與劃時代突破 |
| :--- | :--- | :--- |
| **V0–V1（早期原型）** | `V0 / V1 Beta` | 首次打通開機啟動鏈，於全屏繪製早期純英文觸控按鈕與離線轉檔試驗。 |
| **V3.x（Fast SP / SSLF）** | `V3.1 CLite` → `V3.9 SSLF` | 2×2 卡片懸浮選單＋無 NEON 下最佳化 `picojpeg` 32-bit 位元緩衝與 `jpge -O3`（`6MP 33.4s → 17.5s`）、引入三聲 `MS_BIND` 快門音與 `a6400-autoexec.so` `/etc` 持久化自掛載。 |
| **V4.3（SLEM + Sound Lite）** | `V4.3 SLEM (hany)` & `Sound Lite` | 瑞士哈蘇工業風 2×2 田字格浮層、100% 保留 Sony 原廠回放並新增 `240×160` 零閃屏即時預覽、SD 卡 `/A6400/TEST/` 永久套色相冊（`1,024` 張 + 16 槽位 RAM LRU 秒開）、1.7MP 雙重曝光與 Sound Deck UI。 |
| **V5.0–V5.2.7（原生 Tab 7）** | `V5.2.7-Universal` | **徹底轉型為原生 Sony `MENU` 第 7 分頁（`MLV2` SMOD v2）與真實硬體 ISP 即時調色（0ms 預覽！）**；`V5.2.7` 為最後保留「選單全觸控 MTF2」的紀念版本。 |
| **V5.3.0–V5.4.5（全能穩定化）** | `V5.3.0` → `V5.4.5-Universal` | 加入 `UI 60fps 加速`、`DisplayCal` VPH 螢幕 5 檔校色、`5GHz Wi-Fi`、`螢幕 60fps`、`Cine422 10-bit 4:2:2`（4K/1080p 自動防綠屏聯動）、SD `/SOUNDS/` 5 槽免轉碼 WAV、拔卡回原廠、`A6400_OFF` 急停與 `SafeReset`。 |
| **V5.4.6–V5.5.0（雙重曝光 & 靜音解鎖）** | `V5.4.6-SKer` → `V5.5.0-SELDv1` | 加入 `SilentShutterUnlock` 靜音快門解鎖，並實現零掃卡 **DRAM 原地混合直出雙重曝光＋40% 半透明鬼影（VSync 零閃爍＋EVF 正常）**。 |
| **V5.5.1-Hotfix（WBI 喚醒修復＋右滑 LUT）** | `V5.5.1-Hotfix` | 緊急修復 WBI 關機再開機 LUT 鎖死 Bug ＋ 新增 `2.3 KB` 右側左滑直喚原廠 LUT 滾輪 ＋ 移除分頁圖示外觀更精簡。 |
| **V5.6.0-FocusBracket（原生機身對焦包圍）** | `V5.6.0-FocusBracket` | 首度解鎖 Sony α6400 原生機身對焦包圍（`FocusBracket`），以 OSAL 硬體佇列釋放實體快門並透過 `ObjCamera` 直接驅動自動對焦 E 接環鏡頭馬達逐張推進焦點（RAW / JPEG 全解析度直出，2021 實機步進驗證通過）。 |
| **V5.6.1-GuardFix（全功能現任最新版 ⭐）** | **`V5.6.1-GuardFix`** | **底層 `mlv2` 載入器穩定性加固**：強化 `mlv2_guard` 執行緒凍結（`psm_dig_level_m` 智能跳過＋`PTRACE` 訊號保留）與 `core.bin` 逆序還原掛鉤 `hooks_revert()`，2021 實機冷開機 `--diag` 滿分通關。 |
| **V Test（實驗嘗鮮分支）** | **`V.Test 2` (`v.test-2`)** | 獨立 Pre-release 實驗路線，收錄前沿試作功能供進階玩家測試回饋。 |
| **V Lite（純 LUT 精簡路線 ⭐ 全新分支）** | **`V Lite V1` (`v.lite-1`)** | 獨立精簡路線，**僅保留膠片模擬 LUT 相關 4 模組**（`FilmSimLUT` + `SD_LUT_Pack` + `LutSwipe` + `SafeReset`，核心包僅 `91 KB`），**後續僅更新與 LUT 膠片模擬相關功能**。 |

---

## 二、歷代實機外觀攝影紀錄

| 世代外觀 | 實機畫面 |
| :--- | :--- |
| **V4.3 SLEM（哈蘇 2×2 田字格＋永久套色相冊）** | ![V4.3 SLEM](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-extra-menu-v43-slem.jpg) |
| **V3.9 SSLF / V3.1 CLite / V3.2 Charo** | ![V3.9](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-extra-menu-v39-sslf.jpg) |
| **V3.1 CLite & V3.2 Charo 早期 HUD** | ![V3.1](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-extra-menu-v3-clite.jpg) |
| **V1 Beta & V0 最早期全屏原型** | ![V1 Beta](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-extra-menu-camera.jpg) |

---

## 三、跨機型實機移植與點亮成果

除核心的 **Sony α6400** 外，本專案架構已於社群協助下跨越多款 Sony APS-C 與全片幅 E 接環機身實機點亮：

| Sony α6100（官方升級版 V5.3.2） | Sony α6600（社群點亮） | Sony α7R IV / A7R4A（跨機型實測） |
| :---: | :---: | :---: |
| ![a6100](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6100-extra-menu-camera.jpg) | ![a6600](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6600-extra-menu-camera.jpg) | ![A7R4A](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/community-a7r4a-film-menu.jpg) |

- **Sony α6100（ILCE-6100 FW 1.00）**：已獨立推出完整 [**`V5.3.2-a6100-universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.3.2-a6100-universal)（支援 2019 & 2021-08-10 雙批次、**獨家解鎖 S-Log / PP**、Tab 7 全模組與拔卡回原廠）。
- **Sony α7R IV（ILCE-7RM4 FW 1.20）**：已完成 [**`v5.3.1-a7r4-fw120`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.3.1-a7r4-fw120) 原生 Tab 7 實機通關。
- **Sony 機身意外變磚救援工具**：倉庫同作者亦維護硬體防磚與救磚套件 [`PCIEARIA/A6400-SAVE-Kit`](https://github.com/PCIEARIA/A6400-SAVE-Kit)。
