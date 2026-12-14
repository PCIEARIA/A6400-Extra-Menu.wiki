# 常見問題排錯 FAQ

![FAQ 總覽](https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/a6400-faq.png)

---

## Q1：關機再開機後，Tab 7 看得到「膠片模擬 LUT」但點了打不開？
- **原因**：這是先前 **`V5.4.6-SKer`** 與 **`V5.5.0-SELDv1`** 的已知 Bug（關機色彩還原旗標在 Sony WBI 休眠熱喚醒後未清除）。
- **解法**：請直接升級至最新 **[`V5.5.1-Hotfix`](https://github.com/PCIEARIA/A6400-Extra-Menu/releases/tag/v5.5.1-hotfix)**（已徹底根治，並新增螢幕右側左滑直接喚出原廠 LUT 滾輪）。

## Q2：刷機後進 MENU 沒看到第 7 分頁（Tab 7）？
請依序檢查這 3 件事：
1. **是否已「拔電池冷開機」？** 刷完僅撥動電源開關會走 WBI 快速喚醒，不會重新執行開機掛載，**必須拔線並拔電池等 3 秒再裝回開機**。
2. **記憶卡是否有插入且未放 `A6400_OFF`？** 拔卡會刻意觸發「拔卡回原廠」安全模式，插入記憶卡冷開機才會載入 Tab 7。
3. 若仍未出現，請連電腦雙擊安裝包內的 **`一鍵抓取相機Log診斷.bat`**，將生成的診斷檔案附在 [GitHub Issues](https://github.com/PCIEARIA/A6400-Extra-Menu/issues) 回報給我們！

## Q3：刷完機後，Windows 檔案總管看不到相機讀卡機了？
- 這是因為刷機期間將相機 USB 切換成了 `libusb-win32` 驅動。
- **一鍵恢復**：相機開機連接電腦，雙擊安裝包內的 **`一鍵還原預設讀卡機.bat`**，即可恢復 Windows 預設大容量儲存驅動。

## Q4：怎麼確認我的 A6400 是 2019 批次還是 2021 批次？
- 雙擊 **`一鍵抓取相機Log診斷.bat`**，查看日誌中的 `TAB7_MLV2_LIBOBJ rev=2019` 或 `rev=2021`（也可看 `uname -a` 的核心編譯日期：2021 批次為 `Aug 10 2021`）。
- 我們所有 Universal / Hotfix 安裝包都會在開機時自動辨識雙批次，無需手動挑選檔案。

## Q5：覺得畫面顏色怪怪的，如何 100% 還原原廠色彩？
1. 機內執行：`MENU → Tab 7 → 安全復位還原 → 確認還原`。
2. 或至 Releases 下載 15 KB 獨立補丁 **`A6400-Factory-Color-Reset-Patch-NoWSL-WSL2.zip`** 一鍵修復。

## Q6：這套系統會把相機刷成磚頭嗎？安全機制有哪些？
本專案從底層就以「防磚」為最高原則設計：
- **絕不修改唯讀系統分區**：`nflasha15`（`/usr`）與 `nflasha5`（`WBI1`）零改動；所有模組運行時皆載入 `/tmp_bt` RAM。
- **Fail-Closed 硬體指紋驗證**：寫入 `/dev/mem` ISP 前必先唯讀校驗原廠伽瑪與色彩矩陣指紋，不符立即拒寫 1 位元組。
- **BootGuard 2 次自動熔斷**：若開機掛載連續失敗 2 次，第 3 次開機自動熔斷停用並以純原廠開機。
- **拔卡急停**：任何時候拔掉記憶卡冷開機，保證 100% 進入原廠系統。

## Q7：如何回報 Bug 才能最快獲得協助？
請至 [Issues](https://github.com/PCIEARIA/A6400-Extra-Menu/issues) 開單並附上：
1. 機型與安裝版本（例如 `A6400 2021 / V5.5.1-Hotfix`）
2. 具體操作步驟與現象
3. **`一鍵抓取相機Log診斷.bat`** 產生的完整文字檔（非常關鍵！）
