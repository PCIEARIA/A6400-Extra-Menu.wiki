# 硬體膠片模擬與自訂 SD LUT 教學

本專案的膠片模擬不是軟體濾鏡，而是**直接控制 Sony CXD90045 BIONZ X 真實硬體 ISP 管線**（`EC + FC` 96 點色調曲線 ＋ `A0/A1/B2` 3×3 色彩矩陣 ＋ `5×9×9` `RefAdr[0]` YCbCr 3D LUT），**即時取景、實拍直出 JPEG 與錄影皆同步生效**，且具備 2019/2021 Fail-Closed 原廠指紋校驗與關機自動還原保護。

![10 款內建膠片模擬全家福](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-10films-family.png)

---

## 1. 三種快速喚出原廠透明 LUT 滾輪方式

1. **👆 螢幕右側向左滑（`V5.5.1-Hotfix` 新增，推薦！）**
   - Tab 7 預設自動開啟「**右滑喚出 LUT**」（`LutSwipe`，僅 `2.3 KB`）。
   - 在即時取景拍攝畫面，手指從**螢幕右側邊緣向左滑**即可秒開透明 `ViewCreativeStyle` LUT 滾輪！
   - 系統 `MENU` 與 `▶` 相簿回放畫面自動避讓，零干擾原廠觸控對焦。
2. **⌨️ 實體快捷鍵長按**
   - 進入 `MENU → Tab 7 → 載入 SD LUT 包 → LUT 快捷鍵`，可自訂 **長按 `MENU` / `C1` / `C2(刪)` / `AEL` / 關閉**。
3. **📂 Tab 7 選單進入**
   - `MENU → Tab 7 → 膠片模擬 LUT`。

> **WBI 休眠修復提醒**：`V5.5.1-Hotfix` 已徹底修復 `V5.4.6`/`V5.5.0` 關機再開機（WBI 熱喚醒）後無法開啟 LUT 的問題，同時保留關機自動還原原廠色彩。

---

## 2. 即時取景 7 槽微調操作

喚出透明 LUT 滾輪後，可於取景畫面即時邊看邊調：
- **上下鍵 / 轉盤**：切換濾鏡（含內建 10 款膠片 ＋ 最多 **18 款 SD 卡自訂 LUT**）。
- **左右鍵**：切換底部微調槽位（`對比度`、`陰影`、`飽和度`、`高光`、`暖色`、`色調`、`套用強度 100%/75%/50%/25%`）。
- **確認鍵（OK）或半按快門**：鎖定當前色彩並退出滾輪直接拍攝。
- **`MENU` 鍵**：取消本次變更並恢復開啟前狀態。

> **注意**：使用膠片模擬 LUT 時，請將相機的 **相片設定檔（PP）設為「關」**、**相片效果設為「關」**，避免原廠系統鎖定創意風格介面。

---

## 3. 自訂 SD 卡 `.cube` 3D LUT（支援 FAT32 與 64GB–512GB exFAT）

### 步驟 1：轉換 `.cube` 為相機硬體 `.bin`（`1,888 B`）
- **Windows 用戶**：將電腦上的 `.cube` 檔案（17³ / 33³ / 65³ 皆可）或整個資料夾，直接拖曳到安裝包內的 **`一鍵轉換CUBE為相機LUT.bat`** 上即可自動轉檔。
- **macOS / Linux 用戶**：使用倉庫內零依賴腳本 [`v5-tab7/tools/cube2a6400.py`](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/v5-tab7/tools/cube2a6400.py)：
  ```bash
  python3 v5-tab7/tools/cube2a6400.py MyFilm.cube 01_MyFilm.bin --name "MyFilm"
  ```

### 步驟 2：放入記憶卡
- 將轉好的 `.bin` 檔案放進相機 SD 卡根目錄的 **`/A6400/LUT/`**（或 `/LUT/`），建議使用英文與數字命名（如 `01_ClassicChrome.bin`）。
- 最多可同時載入 **18 款自訂 SD LUT**（受限於 Sony 原廠滾輪上限 19 格：`00 原廠關閉` + 18 格）。
- 進 `MENU → Tab 7 → 載入 SD LUT 包 → SD LUT 包` 切換為 **「純SD卡 18格」**（或選混合包），重新喚出滾輪即可即時切換！
