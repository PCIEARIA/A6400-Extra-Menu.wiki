# 安裝、升級與安全回滾指南

本專案採用 **V3 C-Lite 純記憶體掛載架構**，全程不修改 `/usr`（`nflasha15`）或 `WBI1`（`nflasha5`）唯讀系統分區，只會在首次部署時為相機建立 `/etc/a6400-autoexec.so`（自機身原廠 `libAK8975.so` 抽取修補，佔用極小），其餘全套程式與執行狀態均只在開機時載入 `/tmp_bt` RAM 運行。

![Win-NoWSL vs WSL2](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-wsl2-vs-nowsl.png)

---

## 一、安裝與刷機前檢查清單（必做！）

1. **核對機型與韌體**：
   - 在相機螢幕進 `MENU → 設定 → 版本` 確認為 **`ILCE-6400 Ver. 2.00`**（或 A6100 對應包為 `ILCE-6100 Ver. 1.00`）。
2. **調整相機原廠 4 項開關**：
   - `MENU → 網路 → 飛航模式`：**`關`**
   - `MENU → 網路 → 藍牙設定 → 藍牙功能`：**`開`**（**不需配對手機**，只要開關設為開！）
   - `MENU → 設定2 → 觸控操作`：**`開`**
   - `MENU → 設定4 → USB 連線`：**`大量儲存（Mass Storage）`**，`USB LUN 設定`：**`多個（Multi）`**
3. **電腦環境與連線**：
   - 電池電量 **> 30%**；使用具備資料傳輸線芯的 Micro-USB 線直插主機**後置原生 USB 埠**，插上後靜置 **5–8 秒**。
   - ⚠️ **電腦相容性避雷**：**強烈不建議使用華為 Windows 筆記型電腦**部署（跨 V4/V5 與 WSL2/NoWSL 皆可能出現難以預料的 USB 連線異常）；**華為鴻蒙系統電腦（HarmonyOS PC）完全不支援**。

---

## 二、四種平台安裝方式

### 方式 1：Windows 10/11 免 WSL 一鍵版（推薦給大多數用戶 ⭐）
1. 下載 **`A6400-Tab7-LUT-3Sound-Win-NoWSL-V5.6.0-FocusBracket.zip`**，**完整解壓縮**到簡單純英文路徑（如 `D:\A6400`，**不可**直接在壓縮軟體內雙擊，也**避免**含中文或括號 `(1)`）。
2. 相機開機並以 USB 連接電腦。
3. 雙擊 **`一鍵開始安裝.bat`**（若跳出系統管理員提示請按「是」）。首次安裝時工具會自動以 `wdi-simple.exe` 裝入 `libusb-win32` 驅動並去重多餘 `oemXX.inf`。
4. 若先前裝過系統並有手動選擇提示，按畫面指引確認即可；螢幕變黑進入 Sony 服務模式屬正常現象，約 1–3 分鐘看到 **`V3_CLITE_DEPLOY_OK`** 即代表寫入完成。
5. **冷開機生效**：**拔除 USB 線 → 關閉相機電源 → 取出電池等 10 秒 → 裝回電池開機**。
6. **恢復電腦讀卡機**（重要！）：Win-NoWSL 版刷完後讀卡機驅動停在 `libusb-win32`，想讓 Windows 重新認得相機記憶卡，請開機連上電腦雙擊 **`一鍵還原預設讀卡機.bat`**。

### 方式 2：Windows 10/11 WSL2 一鍵版
- 適合本機已裝好 WSL2（Windows 11 推薦）：下載 **`*-WSL2-OneClick-*.zip`**，解壓後雙擊 **`一鍵開始安裝.bat`**，腳本內建 `usbipd-win` 與極輕量 Alpine rootfs，免動 Windows 讀卡機驅動，拔線或按 `Ctrl+C` 即自動還原讀卡機（若遇 `HCS_E_SERVICE_NOT_AVAILABLE` 等 WSL2 錯誤請看 [FAQ 頁面](FAQ-and-Troubleshooting)）。

### 方式 3：macOS（Apple Silicon M1–M4 & Intel，免 Windows / 免 VM）
- 直接將倉庫內的 **[`skills/macos-install/SKILL.md`](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/skills/macos-install/SKILL.md)** 連結交給你的 AI 助手（Claude Code / Antigravity / Cursor / Codex 等），它會自動：
  1. 檢查並透過 Homebrew 安裝 `libusb`、`Sony-PMCA-RE` 隔離 venv；
  2. 拉取最新 GitHub Release 並執行 SHA-256 強校驗；
  3. 卸載系統自動掛載的 Sony 磁碟卷並關閉搶佔 USB 的 `Photos` / `Image Capture`；
  4. 執行 `pmca_deploy_v3_clite.py` 全自動刷機與 `--diag` 驗收。

### 方式 4：Linux（含 Orange Pi / Raspberry Pi 等開發板）
- 準備 `python3`、`libusb-1.0` 與 `Sony-PMCA-RE`，從解壓後的安裝包目錄執行：
  ```bash
  sudo python3 tools/pmca_deploy_v3_clite.py --pmca-dir /path/to/Sony-PMCA-RE -y local-boot-package
  ```
- 若要僅讀取不寫入的完整診斷日誌，改執行 `--diag` 即可：
  ```bash
  sudo python3 tools/pmca_deploy_v3_clite.py --pmca-dir /path/to/Sony-PMCA-RE --diag local-boot-package
  ```

---

## 三、如何跨版本升級？

**直接下載新版安裝包，覆蓋執行 `一鍵開始安裝.bat` 即可！**
- 本系統支援從任何舊版（V3.x / V4.x / V5.2–V5.5.0）直接平滑升級；部署器會自動比對是否需重新產生 `a6400-autoexec.so`，並只覆蓋 `/tmp/autoexec.sh` 與 `/tmp/a6400-film-boot-v15.tar`。
- **唯一必須記住的事**：每次升級刷完出現 `V3_CLITE_DEPLOY_OK` 後，**一定要拔線＋拔電池 10 秒冷開機**，否則相機 WBI 快速開機不會重新載入新版核心。

---

## 四、四種安全還原原廠方法（隨心切換、零殘留）

| 方式 | 需不需要電腦 | 還原程度 | 操作步驟 |
| :--- | :---: | :--- | :--- |
| **1. 拔出記憶卡開機** | ❌ 免電腦 | 當次 100% 原廠開機（插卡冷重開即恢復 Tab 7） | 關機 → 拔掉記憶卡 → 拔電池冷開機。系統偵測不到有效記憶卡即自動跳過所有模組。 |
| **2. SD 卡急停檔 `A6400_OFF`** | ❌ 免電腦 | 保留記憶卡正常拍照，當次 100% 原廠開機 | 用手機讀卡機或在記憶卡根目錄建一個空檔命名 **`A6400_OFF`**（或 `A6400_OFF.txt` / `DISABLE_HOOK`），冷開機即進純原廠；刪檔再冷開機即恢復。 |
| **3. 機內一鍵「安全復位還原」** | ❌ 免電腦 | 清除所有模組狀態、色彩寫回原廠、清空偏好設定 | 進 `MENU → Tab 7 → 安全復位還原 → 確認還原`，下次冷開機全面回到預設初始態。 |
| **4. 電腦一鍵完全卸載（Rollback）** | 🔌 需連 USB | **徹底刪除系統內的掛勾與設定檔，100% 回復出廠** | 連電腦雙擊安裝包內的 **`一鍵回滾還原原廠.bat`**，看到 `V3_CLITE_ROLLBACK_OK` 後拔線並拔電池等 10 秒重開即完成卸載。 |

> 🩺 **若懷疑回滾前忘了關 LUT 導致色彩殘留**：請下載 Releases 頁面的獨立 15 KB 補丁 **`A6400-Factory-Color-Reset-Patch-NoWSL-WSL2.zip`**，解壓至安裝包執行一鍵修復後再冷開機即可還原。
