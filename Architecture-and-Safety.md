# 底層架構、硬體限制與六大防磚安全機制

本頁整理自本專案長期逆向與實機驗證累積的硬體工程知識，讓想深入了解或參與貢獻的開發者能快速掌握全局。

---

## 一、實機硬體與編譯架構硬限制

透過實機 `/proc/cpuinfo` 直接量測：
- **SoC**：Sony **CXD90045（BIONZ X）**，四核 **ARM Cortex-A5**（`ARMv7l`，`CPU part: 0xc05`）
- **支援擴充**：`swp half thumb fastmult vfp edsp vfpv3 vfpv3d16 tls vfpv4`
- **⛔ 重大硬體限制：沒有 ARM NEON SIMD！**
  - 一旦編譯產物混入 `-mfpu=neon` 或自動向量化 NEON 指令，實機執行立刻觸發 **`SIGILL`（非法指令崩潰）**。
  - 因此本專案所有原生模組統一使用 `ziglang cc` 鎖定 `-target thumb-linux-gnueabi -mcpu=cortex_a5 -mfloat-abi=softfp -Os -fPIC`，並嚴格檢查 **0 NEON、0 非 PIE 重定位、0 禁用未定義符號**。

---

## 二、為何必須開藍牙？開機注入鏈與 `MLV2`（SMOD v2）運作原理

1. **為何冷開機不能直接掛勾 `im.elf`？**
   - Sony A6400 開機時透過 `/system/sabin/ssboot.bin` 從休眠快照恢復主程式 **`im.elf`（PID 149）**，該過程不會經過標準 `execve()`，因此 `/etc/ld.so.preload` 不會在 `im.elf` 啟動時被執行。
2. **藍牙啟動鏈如何觸發掛載？**
   - 開機後約十幾秒，系統正常以 `execve()` 啟動藍牙服務鏈 **`startBTCore.sh → /usr/bin/bsa_server`**（因此 **藍牙功能必須開啟、飛航模式必須關閉，無需配對手機**）。
   - `bsa_server` 啟動時自動載入 `/etc/ld.so.preload` → `/etc/a6400-autoexec.so`（修補自原廠 `libAK8975.so`）→ 以獨立子行程執行 `/tmp/autoexec.sh`（`bootstrap-local.sh`）。
3. **兩段式熱注入（`mlv2_guard` + `core.bin` + `.mod`）**：
   - `bootstrap-local.sh` 先確認有插記憶卡（無 `A6400_OFF`）、以 `freekb.elf` 透過 `stat()` 秒速偵測 `libObj.so` 是 **2019 批次（`20,860,436 B`）** 還是 **2021 批次（`20,862,756 B`）**。
   - 再由 `mlv2_guard` 凍結 `im.elf` 執行緒，在專屬可執行記憶體注入 1.3 KB `shim.bin` 與 `core.bin`，隨即解除凍結——全程不觸碰 `/usr` 與 `WBI1` 唯讀韌體，只在原生 MENU 注入第 7 分頁 **擴充模組（Tab 7）** 並動態載入各功能 `.mod`。

---

## 三、2019 vs 2021 雙批次差異與 `Fail-Closed` 防護

- 雖然兩批機器螢幕上顯示都是 **`Ver. 2.00`**，但 Sony 在 2021 年 8 月出廠批次重新編譯了系統（2019 `8.2.5.7` vs 2021 `8.2.6.0`）：
  - `viewUnified2.so`：1,963 個共享符號中 1,962 個完全一致（所以 `FilmSimLUT.mod` 維持零 `libObj.so` 依賴，跨批次 100% 通吃）。
  - `libObj.so`：**沒有單一固定全局偏移量！**（`-0x78` 佔 1,421 個、`-0x70` 佔 239 個、`-0x80` 佔 74 個、`.data/.bss` `+0x940`）。每個掛勾點皆必須個別校對並通過 **前導位元組逐字節核驗**（不符直接跳過不掛鉤！）。
  - `av-cam.bin` ISP 位址：兩版相差約 `+93~118 KB`；在寫入 `/dev/mem` 前必先唯讀驗證原廠 `COLOR_A0_STOCK` ＋ `FC_GAMMA_STOCK` 指紋，**遇到未知版本寧可安全降級拒寫 1 位元組，絕不盲寫踩壞記憶體！**

---

## 四、六大不可逾越的安全防磚紅線

1. **絕不改寫唯讀系統分區與 WBI**：`nflasha15`（`/usr`）與 `nflasha5`（`WBI1`）保持 100% 原廠不動；執行檔與暫存全跑在 `/tmp_bt`（4 MiB tmpfs）。
2. **嚴禁動到 `/tmp/images/*.ltt` 原廠字型**：`nflasha10`（`/etc` & `/tmp` 共用 VFAT，僅 12 MiB）存放系統必需繁體字型（`MYingHeiC-Big5-SJ_wIcon.ltt` 等），嚴控寫入總量 `< 250 KB` 絕不寫滿。
3. **嚴禁未經測試寫入 `/etc/ld.so.preload`**：發佈包固定僅寫入經 SHA-256 驗證與煙霧測試的 `/etc/a6400-autoexec.so`（`f2fd27f7...`）。
4. **BootGuard 兩次自動熔斷**：開機注入前先寫入防護計數，一旦連續 2 次開機異常失敗，第 3 次自動熔斷跳過所有掛鉤，保證相機不會無限重啟。
5. **SMP PREEMPT-RT 與 Hook 紀律**：四核 RTOS 即時環境下，`EventManager::push` 必先讀事件 ID 再呼叫原函式避免 Use-After-Free；絕不從外部行程開啟 `/dev/stream`（必引爆 `E0297` 當機重啟），全數透過 `/proc/self/maps` 自省尋找已映射緩衝。
6. **拔卡急停 ＋ `A6400_OFF` 急停 ＋ `KEY_POWER_OFF` 原廠還原**：任何時刻拔出記憶卡冷開機即回到純原廠系統；關機時立即同步將 ISP 還原回原廠表格，並於熱喚醒開啟 LUT 時自動解除關機鎖。
