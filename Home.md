# 歡迎來到 A6400 Extra-Menu 官方 Wiki

**A6400 Extra-Menu** 是專為 **Sony α6400（ILCE-6400 FW 2.00）** 與 **Sony α6100（ILCE-6100 FW 1.00）** 打造的原生系統 **MENU 第 7 分頁（Tab 7）擴充套件**。

全程 **100% RAM-Only 純記憶體執行**，絕不修改 `/usr`（`nflasha15`）與 `WBI1`（`nflasha5`）唯讀韌體分區——**拔出記憶卡或一鍵回滾即可還原純淨原廠系統**。

| 原生透明即時取景硬體 LUT（`Portra 400 · 100%`） | 原生系統 MENU 第 7 分頁「擴充模組」 |
| :---: | :---: |
| ![Live LUT](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-v523-live-lut.jpg) | ![Tab 7 Menu](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-v523-tab7-menu.jpg) |

---

## 🔥 最新正式版：`V5.5.1-Hotfix`（強烈建議所有用戶升級）

> **🙏 誠摯致歉與緊急修復**：先前 `V5.4.6-SKer` 與 `V5.5.0-SELDv1` 未處理 Sony A6400 關機再開機的 **WBI 休眠熱喚醒（Suspend-to-RAM）** 狀態，造成記憶體內遺留 `powering_off = 1` 與 `/tmp_bt/mods/lut_shutdown.lock`，導致關機再開機後 Tab 7 雖能看見「膠片模擬 LUT」卻鎖死無法開啟（須拔電池冷重開）。在此向受影響的玩家致上誠摯歉意！
>
> **[`v5.5.1-hotfix`](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix)**（`package_id = 0100e3b18c3d1bac`）已完成以下更新：
> 1. **🔧 根治關機再開機 LUT 鎖死 Bug**：保留關機自動還原原廠色彩保護，同時於下次喚醒主動開啟 LUT 時自動解鎖並重啟 ISP 保活執行緒。
> 2. **👆 新增「右滑喚出 LUT」（`LutSwipe`，僅 `2.3 KB`）**：在拍攝介面直接從**螢幕右側向左滑**，即可喚出 Sony 原廠透明 `ViewCreativeStyle` LUT 滾輪（MENU / 回放自動避讓，實體長按快捷鍵維持相容）。
> 3. **🧹 移除「分頁圖示外觀」（`ModsTabLook`）**：減少 1 個 `libObj.so` 系統掛鉤，Tab 7 自動沿用原廠第 6 分頁圖示更清爽。

---

## 🧭 專案三條發佈路線（`V x.xx` / `V Test` / `V Lite`）

![A6400 Extra-Menu 三條官方發佈路線圖](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-release-tracks.png?v=2)

為了讓不同需求的攝影師都能安心找到最適合自己的版本，**A6400 Extra-Menu** 正式劃分為三條獨立發佈線：

| 路線 | 命名規則與現任代表 | 定位與功能範圍 | 後續更新原則 |
| :--- | :--- | :--- | :--- |
| **第一條：`V x.xx`**（全功能正式主線） | [**`V5.5.1-Hotfix`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix) | 全套 Tab 7 擴充生態（膠片模擬 LUT、右滑喚出、雙重曝光 40% 鬼影、靜音快門解鎖、3 聲／SD WAV 快門音、10-bit 4:2:2、UI 60fps、螢幕校色、5GHz Wi-Fi 等） | 持續更新全站功能與穩定性修復 |
| **第二條：`V Test`**（實驗嘗鮮線） | [**`V.Test 2`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v.test-2) *(Pre-release)* | 高風險或前沿實驗性功能試作，僅供進階玩家測試回饋 | 不定期發佈實驗構建，**不建議日常主力機使用** |
| **第三條：`V Lite`**（純 LUT 精簡線 ⭐ 新上線） | [**`V Lite V1`** (`v.lite-1`)](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v.lite-1) | **只包含膠片模擬 LUT 相關 4 模組**（`FilmSimLUT` + `SD_LUT_Pack` + 右滑 `LutSwipe` + `SafeReset`），核心包僅 `91 KB`（較完整版瘦身 53.7%），不含快門音／雙重曝光／錄影／螢幕超頻等模組 | **後續只更新與 LUT 膠片模擬相關的項目**，極致輕量、Hook 最少 |

---

## 🎯 我該下載哪個版本？

| 你的相機與需求 | 建議版本 | 核心功能 | 注意事項 |
| :--- | :--- | :--- | :--- |
| **Sony α6400（只要直出膠片 LUT、追求極致精簡純淨 ⭐）** | [**`V Lite V1` (`v.lite-1`)**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v.lite-1) | 純膠片模擬 LUT（10 款內建＋SD 卡自訂＋原廠透明滾輪＋右滑喚出＋WBI 喚醒修復＋SafeReset），`91 KB` 極輕量 | 僅保留 LUT 相關模組，**不含**雙重曝光／快門音效／10b 4:2:2 等；2019 批次尚未實機測試 |
| **Sony α6400（FW 2.00，全功能 2021 批次首選）** | [**`V5.5.1-Hotfix`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix) | WBI 喚醒修復＋右側左滑喚出 LUT＋原生雙重曝光 40% 鬼影＋靜音快門解鎖＋SD WAV 快門音＋10-bit 4:2:2＋UI 60fps＋螢幕校色＋5GHz Wi-Fi | **2019 早期批次尚未實機測試**（已完成靜態位址對齊，有 BootGuard 與拔卡急停保護） |
| **Sony α6400（2019 批次求穩／舊穩版）** | [**`V5.4.5-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.4.5-universal) | 2019 & 2021 雙批次長期實測穩定版（含硬體 LUT、SD 5 槽 WAV 快門音、10b 4:2:2、UI 60fps、螢幕校色） | 不含雙重曝光、靜音快門解鎖與右滑手勢；無 WBI 鎖死 Bug |
| **Sony α6400（需要 MENU 全觸控）** | [**`V5.2.7-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.2.7-universal) | 最後一個保留「Sony 原生 MENU 全觸控（MTF2）」的版本 | 較早期版本，無 V5.4+ 新模組 |
| **Sony α6100（FW 1.00，2019 & 2021）** | [**`V5.3.2-Universal`**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.3.2-a6100-universal) | 2019 / 2021-08-10 雙出廠批次自動辨識＋**解鎖 S-Log / PP**＋Tab 7 模組＋拔卡回原廠 | **A6400 嚴禁刷入、A6100 切勿刷 A6400 包** |

> 💡 **如何快速知道自己手上的機器是 2019 還是 2021 批次？**
> 無論新舊批次，**安裝包皆自動辨識**不用自己挑檔；想知道批次只要連電腦執行 `一鍵抓取相機Log診斷.bat`，查看 `TAB7_MLV2_LIBOBJ rev=2019` 或 `rev=2021` 即可確認。

---

## ✅ 開始前 4 個必備條件（漏一項就會開不出 Tab 7！）

1. **藍牙功能 = 開（飛航模式 = 關）**：不需配對手機！開關務必設為「開」，才能觸發系統開機載入鏈。
2. **觸控操作 = 開**：`MENU → 設定 → 觸控操作 = 開`（並檢查勿遮擋 EVF 眼感應器）。
3. **USB 連線 = 大容量儲存（Mass Storage）**、**USB LUN 設定 = 多個（Multi）**。
4. **每次安裝／升級／回滾完成後，必須「拔線 → 拔電池等 10 秒 → 裝回冷開機」**！

---

## 📸 實機效果直擊

| 逆光花卉與藍天（硬體 LUT 直出） | 日光卷雲（硬體 LUT 直出） | 機內原生雙重曝光直出（40% 鬼影對位） |
| :---: | :---: | :---: |
| ![Sample 1](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/sample-bougainvillea-sky.jpg) | ![Sample 2](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/sample-clouds-sunlight.jpg) | ![Double Exp](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/sample-double-exposure-v550.jpg) |

---

> [!CAUTION]
> **嚴正防盜賣警告**：本專案 **100% 免費開源**（PolyForm Noncommercial 1.0.0），**嚴禁在閒魚、淘寶、拼多多等平台任何形式的商業倒賣、收費打包或代刷牟利**。如果您是花錢買到本安裝包或教學，**您已被無良販子欺騙，請立即申請退款並檢舉該店鋪！**
