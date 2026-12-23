# 常見問題與排錯大全（FAQ & Troubleshooting）

![FAQ 總覽](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-faq.png)

---

## 一、功能與操作類問題

### Q1：關機再開機後，Tab 7 看得到「膠片模擬 LUT」但怎麼點都打不開？
- **原因**：這是先前 `V5.4.6-SKer` 與 `V5.5.0-SELDv1` 的已知 Bug——關機保護旗標在 Sony **WBI 休眠熱喚醒**後殘留鎖死。
- **解法**：請直接下載並覆蓋安裝最新 **[`V5.6.0-FocusBracket`](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.6.0-focusbracket)**（已自 `V5.5.1-Hotfix` 起徹底根治，並新增螢幕右側向左滑喚出 LUT 與原生對焦包圍）。

### Q2：刷機成功顯示 `V3_CLITE_DEPLOY_OK`，但進 MENU 找不到第 7 分頁（Tab 7）？
**99% 的原因是以下 3 項之一：**
1. **沒「拔電池冷開機」**：Sony A6400 只撥電源開關會走 WBI 快速喚醒，不會重新執行開機注入。**務必拔掉 USB 線 → 關機 → 取出電池等 10 秒 → 裝回再開機**！
2. **藍牙功能沒開（或開了飛航模式）**：請檢查 `MENU → 網路 → 飛航模式 = 關` 且 **`藍牙功能 = 開`**（不用配對手機！）。
3. **記憶卡沒插、或卡裡留有 `A6400_OFF`**：拔卡開機系統會故意進入純淨原廠安全模式；請確認記憶卡已插好且根目錄沒有 `A6400_OFF` / `DISABLE_HOOK` 檔，再冷開機。

### Q3：點選「膠片模擬 LUT」沒反應、或提示目前狀態不可用？
- **相片設定檔（PP）或相片效果開啟中**：Sony 原廠規則會鎖死「創意風格」，請先把 `PP` 與 `相片效果` 都設為 **「關」**。
- **使用 C1 / C2 / AEL 當快捷鍵時衝突**：請檢查相機原廠 `自訂鍵 (拍攝)` 內該按鍵是否已清空為 **「未設定」**（建議直接使用 `V5.5.1-Hotfix` 的**螢幕右側左滑手勢**或 **`長按 MENU`**）。

### Q4：為什麼雙重曝光拍完不能按放大鍵放大？為什麼 6K 1080p 10-bit 影片在相機裡不能播？
- **雙重曝光**：為了 3–5 秒內極速直出且不爆記憶體，成片為 `1616×1080` JPEG 並保留原廠 6000×4000 EXIF 資訊，機內放大鍵暫不可用屬正常現象（匯出看圖正常，且純 RAW 不支援合成）。
- **6K 1080p 10-bit 4:2:2**：Sony A6400 機內硬體解碼器不支援 10-bit 4:2:2，**無法機內播放是正常現象**，拷貝至電腦用 DaVinci Resolve / Premiere / FCPX / VLC / IINA 皆正常清晰無綠屏。

---

## 二、Windows 連線、驅動與 WSL2 排錯

### Q5：Win-NoWSL 刷完後，電腦讀不到相機／記憶卡消失了？
- 刷機過程將相機的大容量儲存裝置切換為 `libusb-win32` 驅動。
- **解決方法**：相機開機連電腦後，直接雙擊安裝包內的 **`一鍵還原預設讀卡機.bat`**，等待復原提示即可變回正常讀卡機。

### Q6：Windows 路徑問題：雙擊 `.bat` 閃退或找不到 `.ps1`？
- 請確認已**完整解壓 ZIP**，且路徑為純英文無特殊字元、**不要出現重複下載帶來的 `(1)` 括號**（推薦解壓到 `D:\A6400`）。

### Q7：WSL2 一鍵包出現 `HCS_E_SERVICE_NOT_AVAILABLE` / `DISM` 卡住 / `ERROR_FILE_NOT_FOUND`？
- **必須「重新啟動電腦」**：啟用 Hyper-V / VirtualMachinePlatform 後按「關機再開」無效，請點選開始功能表的 **「重新啟動」**。
- **檢查 BIOS 虛擬化與 Hypervisor**：確認 BIOS 已開 `Intel VT-x` / `AMD SVM`；若裝過西門子 TIA Portal 等工控軟體，請於管理員 PowerShell 執行 `bcdedit /set hypervisorlaunchtype auto` 並重開機。
- **DISM 進度條卡在「正在尋找所需文件」**：先於視窗按一下 Enter 防凍結；若等超過 5 分鐘無動靜，於管理員 PowerShell 執行：
  ```powershell
  net stop wuauserv; net stop bits
  dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /LimitAccess /norestart
  dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /LimitAccess /norestart
  net start wuauserv
  ```
- **殘留幽靈實例（`ERROR_FILE_NOT_FOUND ext4.vhdx`）**：雙擊安裝包內的 **`一鍵清理WSL環境.bat`**（或在管理員 PowerShell 執行 `& "C:\Program Files\WSL\wsl.exe" --unregister A6400Deployer`）清除後再裝。
- **Win-WSL2 斷線後讀卡機沒恢復**：在管理員 PowerShell 執行 `& "C:\Program Files\usbipd-win\usbipd.exe" unbind --all` 立刻釋放所有 USB 佔用。

### Q8：華為電腦連不上相機怎麼辦？
- **華為 Windows 筆電**已知在多批機器上有未知的 USB 相容性異常，建議直接換另一台他牌電腦或借用 macOS 進行一次部署；**華為鴻蒙系統電腦（HarmonyOS PC）完全不支援**。

---

## 三、如何抓取診斷 Log 回報問題？（10 秒定案）

若遇到任何異常，請先不要關機（或在發生異常的當下）：
1. 用 USB 線將相機連上電腦（Windows 雙擊 **`一鍵抓取相機Log診斷.bat`**，macOS 請 AI 執行 `--diag`）。
2. 工具會把相機內的 `/tmp_bt/a6400-film-boot.log`、`/tmp_bt/mods/*.log`、`MOD_MANIFEST` 等完整紀錄打包成文字檔。
3. 將該 Log 檔案與你的「機型批次（2019/2021）+ 安裝版本 + 操作步驟」貼至 [GitHub Issues](https://github.com/PCIEARIA/A6400-Extra-Menu/issues) 即可迅速協助定位！
