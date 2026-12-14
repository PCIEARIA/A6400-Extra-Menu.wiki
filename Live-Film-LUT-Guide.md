# 硬體膠片模擬 LUT 與自訂 SD 卡包完整指南

與 V3/V4 拍完後才耗時軟體套色完全不同，V5 系列的 **`FilmSimLUT`** 直接在相機記憶體裡即時驅動 **Sony CXD90045 BIONZ X 原生硬體影像處理管線（ISP）**：
- **`EC_GAMMA`（96 點對數/前級曲線）** ＋ **`3×3` `COLOR_A0/A1/B2` 色彩矩陣** ＋ **`FC_GAMMA`（96 點後級色調曲線）** ＋ **`5×9×9 RefAdr[0]` YCbCr 3D 殘差 LUT**
- **0 ms 延遲即時預覽 ＋ 實拍 JPG 與錄影同步生效**（RAW 檔 `.ARW` 維持完全原始未動），且**半按快門瞬間自動鎖定參數防止漂移、關機時自動將硬體表格還原回原廠校準快照**。

![10 款內建膠片模擬全家福](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-10films-family.png)

> 🪶 **只要膠片模擬、不想裝雙重曝光／快門音／錄影等其他模組？**
> 請直接下載獨立精簡線 [**`V Lite V1`（`v.lite-1`）**](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v.lite-1)！`V Lite` 僅含 `FilmSimLUT` + `SD_LUT_Pack` + 右滑 `LutSwipe` + `SafeReset`（`91 KB` 極致精簡，後續只更新 LUT 模擬項目）。註：`V Lite` 因不含 `ShutterSound` 模組，請以**螢幕右緣向左滑**或 **Tab 7 / 創意風格**喚出滾輪（無實體長按快捷鍵）。

---

## 一、三種喚出原生透明 LUT 滾輪方式

1. **👆 螢幕右側邊緣向左滑（`V5.5.1-Hotfix` 新增，最順手 ⭐）**
   - 系統預設在 Tab 7 自動開啟「**右滑喚出 LUT**」（`LutSwipe`，僅 `2.3 KB`）。
   - 在即時取景畫面（Live View）用手指從**螢幕右側（`x >= 440`）向左滑過螢幕**，即會直接彈出半透明的 **Sony 原廠 `ViewCreativeStyle` LUT 滾輪**！
   - **智慧避讓**：在系統 `MENU` 與 `▶` 相簿回放畫面自動忽略手勢，平常輕點畫面完全不影響 Sony 原廠觸控對焦／觸控追蹤。
2. **⌨️ 自訂實體長按快捷鍵**
   - 進 `MENU → Tab 7 → 載入 SD LUT 包 → LUT 快捷鍵` 選擇：**`長按 MENU`（預設）** / `長按 C1` / `長按 C2(刪)` / `長按 AEL` / `關閉`。
   - ⚠️ **重要避衝突規則**：若將快捷鍵改設為 **`C1` / `C2` / `AEL`**，請務必同時到 Sony 原廠選單 **`自訂鍵 (拍攝)`** 將該按鍵設為 **「未設定」**，避免與原本對焦／刪除功能搶按鍵（**預設 `長按 MENU` 不需要清空自訂鍵**）。
3. **📂 Tab 7 選單進入**
   - 直接進入 `MENU → Tab 7 → 膠片模擬 LUT`。

> ⚠️ **必知相機前提**：Sony 原廠在開啟 **`相片設定檔（PP1–PP10）`** 或 **`相片效果`** 時，會鎖住「創意風格（ViewCreativeStyle）」介面；想使用硬體膠片 LUT 時，請確認這兩項皆設為 **「關」**！

---

## 二、內建 10 款經典膠片與 4 種預設選包

本系統預設將 10 款經實機校準的硬體膠片依需求分為 5 種組合包（在 `MENU → Tab 7 → 載入 SD LUT 包 → SD LUT 包` 切換）：
1. **全 10 款膠片（預設）**：`Portra 400`、`CineStill 800T`、`Fuji Provia`、`Kodak Gold`、`Tri-X 400`、`Classic Chrome`、`Agfa Ultra 100`、`Polaroid 669`、`Fuji Acros`、`Polaroid PX680+`（加上原廠關閉，並額外自動補入記憶卡前 8 款 SD LUT，合計填滿原生 19 格滾輪）。
2. **富士 + 拍立得**（偏清透人像與富士直出）
3. **柯達 + 愛克發**（偏暖調電影感與濃郁負片）
4. **黑白經典**（`Tri-X 400` 高反差顆粒感 ＋ `Fuji Acros` 細膩黑白）
5. **純 SD 卡 18 格**（完全隱藏內建 10 款，100% 載入你記憶卡 `/A6400/LUT/*.bin` 的前 18 款自訂 LUT！）

### 7 槽實時微調操作（喚出透明滾輪後）
- **上下鍵 / 後轉盤**：即時切換濾鏡效果。
- **左右鍵**：於畫面底部切換 7 個微調項目並用上下調節：
  1. `對比度`（`-3 ~ +3`）
  2. `陰影`（`-3 ~ +3`）
  3. `飽和度`（`-3 ~ +3`）
  4. `高光`（`-3 ~ +3`）
  5. `暖色（色溫）`（`-3 ~ +3`）
  6. `色調（洋紅/綠）`（`-3 ~ +3`）
  7. `套用強度`（`100%` / `75%` / `50%` / `25%`）
- **確認鍵（OK）或半按快門**：立刻鎖定並套用目前配方退出滾輪直接拍攝；改按 **`MENU` 鍵**則還原開啟前配方。所有選擇與微調參數都會持久化寫入 `/tmp/a6400-lut.cfg`，下次開機自動保留！

---

## 三、如何把任意 `.cube` 3D LUT 放進記憶卡？（支援 FAT32 & exFAT）

### 步驟 1：轉檔 `.cube` → 1,888 bytes 相機硬體 `.bin`（`FLUT` 格式）
本專案的轉換器 `cube2a6400.py` 會做純 3 階硬體分解（單調 96 點 EC/FC 曲線 ＋ 行和守恆 3×3 Q10 矩陣 ＋ 5×9×9 YCbCr 殘差 3D LUT ＋ FNV-1a 校驗碼）：
- **Windows 用戶**：把單個 `.cube`（支援 `17³` / `33³` / `65³`）或整包 `.cube` 資料夾，直接滑鼠拖曳到安裝包內的 **`一鍵轉換CUBE為相機LUT.bat`** 上放開即可批次產出 `.bin`。
- **macOS / Linux 用戶**：
  ```bash
  # 轉換單檔
  python3 v5-tab7/tools/cube2a6400.py MyFilm.cube 01_MyFilm.bin --name "MyFilm"
  # 或直接轉換整個資料夾內的 .cube
  python3 v5-tab7/tools/cube2a6400.py ./my_cubes_folder ./out_bins
  ```

### 步驟 2：放進相機記憶卡
- 在相機 SD 卡根目錄建立資料夾 **`/A6400/LUT/`**（或 `/LUT/`），將 `.bin` 放入（如 `01_ClassicChrome.bin`）。
- 若要為滾輪內的濾鏡顯示正確名稱，建議檔名與 `--name` **統一使用英文與數字（≤ 15 字元）**。
- 可同時存放多個，進 **`載入 SD LUT 包 → SD LUT 包`** 切成 **`純SD卡 18格`** 後，開機時系統會依裸磁區讀取（同時相容 **FAT32 與 64GB–512GB exFAT**）載入最多 **18 款**（受 Sony 原生滾輪最多 19 格：`00 原廠關閉` + 18 格所限）。

---

## 四、機內套色實拍樣片對比

| 逆光花卉與藍天（底片高光過渡） | 日光卷雲與立體層次 |
| :---: | :---: |
| ![Sample Bougainvillea](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/sample-bougainvillea-sky.jpg) | ![Sample Clouds](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/sample-clouds-sunlight.jpg) |
