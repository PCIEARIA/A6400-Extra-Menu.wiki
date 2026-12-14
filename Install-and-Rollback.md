# 安裝、升級與安全回滾指南

本專案採用 **V3 C-Lite 純記憶體掛載架構**，全程不刷寫系統唯讀韌體分區（`/usr` 與 `WBI1` 保持原廠逐字節不動），並內建 **BootGuard 2 次自動熔斷** 與 **拔卡回原廠** 雙重保護。

![Win-NoWSL vs WSL2](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-wsl2-vs-nowsl.png)

---

## 1. 刷機前準備（必看）

1. **確認韌體版本**：
   - Sony α6400：請先透過 Sony 官方更新至 **FW 2.00**（2019 與 2021 雙出廠批次自動辨識）。
   - Sony α6100：請確認為 **FW 1.00**（使用 `v5.3.2-a6100-universal` 專屬包）。
2. **相機設定**：
   - `MENU → 設定 → USB 連線` 設為 **大量儲存（Mass Storage）**。
   - `USB LUN 設定` 設為 **單一（Single）** 或 **多重（Multi）** 皆可。
   - 電池電量建議 **> 30%**，使用**帶資料傳輸功能**的 Micro-USB 線直連電腦後置 USB 埠（避開廉價延長線或 Hub）。

---

## 2. 三種安裝方式（任選其一）

### 方式 A：Windows 10/11 免 WSL 一鍵版（最推薦 ⭐）
1. 至 [Releases 頁面](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/latest) 下載 **`A6400-Tab7-LUT-3Sound-Win-NoWSL-*.zip`** 並完整解壓縮（請勿在壓縮檔內直接點開）。
2. 開啟相機電源並以 USB 連接電腦。
3. 雙擊 **`一鍵開始安裝.bat`**（若首次使用，腳本會自動引導安裝 `libusb-win32` 驅動）。
4. 看到 **`V3_CLITE_DEPLOY_OK`** 後：
   - **拔除 USB 線 → 關閉相機電源 → 拔出電池等 3 秒再裝回 → 開機**（必須冷開機才會載入新版！）。
5. 刷機完成後，如想恢復電腦正常讀取相機 SD 卡，雙擊 **`一鍵還原預設讀卡機.bat`** 即可。

### 方式 B：Windows 10/11 WSL2 一鍵版
- 若電腦已安裝 WSL2 且偏好 Linux 環境，下載 **`*-WSL2-OneClick-*.zip`**，解壓後雙擊 **`一鍵開始安裝.bat`**（自動透過 `usbipd-win` 橋接 USB 進 WSL2 並完成部署）。

### 方式 C：macOS 免 Windows（AI Agent 全自動刷機）
- 直接把倉庫內的 [`skills/macos-install/SKILL.md`](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/skills/macos-install/SKILL.md) 丟給你的 AI 代理（Claude Code / Antigravity / Cursor / Codex 等），它會自動下載最新 Release、安裝 `libusb`、卸載相機卷並完成刷機與 `--diag` 驗收。

---

## 3. 如何升級到新版？

**直接覆蓋安裝即可！** 不必先還原原廠：
1. 下載新版 ZIP 並解壓。
2. 執行 **`一鍵開始安裝.bat`**，等待 `V3_CLITE_DEPLOY_OK`。
3. **務必拔線並拔電池冷開機一次**，新版即刻生效。

---

## 4. 三種安全還原原廠方式

| 方式 | 適用情境 | 操作步驟 |
| :--- | :--- | :--- |
| **1. 拔卡回原廠（臨時）** | 出門急用純原廠、不帶電腦 | 拔出記憶卡（或在記憶卡根目錄放一個空檔案 **`A6400_OFF`**）→ 拔電池冷開機，本次開機即 100% 跳過所有模組。 |
| **2. 機內「安全復位還原」** | 色彩異常或想在機身直接還原 | 進入 `MENU → Tab 7 → 安全復位還原 → 確認還原`，立即還原原廠 ISP 色彩與設定。 |
| **3. 電腦一鍵完全移除** | 想徹底卸載恢復出廠檔案狀態 | 連接電腦雙擊安裝包內的 **`一鍵回滾還原原廠.bat`**，看到 `V3_CLITE_ROLLBACK_OK` 後拔電池冷開機即 100% 回復原廠。 |

> **獨立色彩還原補丁**：如果曾安裝過舊版並懷疑 ISP 色彩未復位，可下載 Releases 頁面的 **`A6400-Factory-Color-Reset-Patch-NoWSL-WSL2.zip`**（15 KB）一鍵還原原廠 ISP 參數表。
