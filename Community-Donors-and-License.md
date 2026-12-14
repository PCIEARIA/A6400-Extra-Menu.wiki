# 社群交流、貢獻者、贊助鳴謝與授權規範

本專案 **100% 免費開源**，不設任何會員門檻或功能收費鎖——如果這套工具讓你的 Sony 相機重新煥發樂趣，歡迎加入社群分享你的實拍樣片與自訂 LUT！

---

## 一、官方社群與聯絡方式

- **官方 QQ 交流群**：**`1067950967`**
- **加群驗證密碼**：**`PCIE0701`**
- **Bug 回報與功能許願**：[GitHub Issues](https://github.com/PCIEARIA/A6400-Extra-Menu/issues)（建議附帶 `一鍵抓取相機Log診斷.bat` 產生的診斷日誌）

---

## 二、技術基石與社群代碼貢獻者

- **上游基礎研究**：特別致敬 **[`ivica00` (`sony-a6400-research` / `AlphaPrism-dev`)](https://github.com/AlphaPrism-dev/prism-research)**、**[`DevCrashDay/a6400`](https://github.com/DevCrashDay/a6400)** 以及 **[`ma1co/Sony-PMCA-RE`](https://github.com/ma1co/Sony-PMCA-RE)** 的開源研究貢獻，同時感謝 **G'MIC** 與 **[YahiaAngelo/Film-Luts](https://github.com/YahiaAngelo/Film-Luts)** 提供之公開 LUT 參考基礎。
- **核心代碼 & 工具 PR 貢獻者**：
  - **[`@dawnwindyj`（晓风晨语）](https://github.com/dawnwindyj)**：[PR #25](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/25) 完成 **Sony ILCE-6100** Tab 7 移植與快門快捷鍵防連發修復。
  - **[`@Merlin218`](https://github.com/Merlin218)**：[PR #27](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/27) 修復長按 `C1/C2` 快捷鍵雙事件打斷與狀態機強化。
  - **[`@CloudTiger666`（Even）](https://github.com/CloudTiger666)**：[PR #15](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/15) 實作永久 SD `/A6400/TEST/` 套色相冊。
  - **[`@miaodaxia80-droid`](https://github.com/miaodaxia80-droid)**：[PR #35](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/35) 關機原廠 ISP 還原與 `SafeReset` 鎖機制加固。
  - **[`@wenxixixi-miao`](https://github.com/wenxixixi-miao)**：[Issue #16](https://github.com/PCIEARIA/A6400-Extra-Menu/issues/16) / [PR #17](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/17) 驗證並開創 macOS Apple Silicon 無需 Windows 刷機方案。
- **實機深度測試與重要回報社群夥伴**：
  - **ASFC-CYJ**（A6100 Win10 實測與 `--safe-serial`）、**阿杰**（跨 4 代實戰排錯文檔與 `oemXX.inf` 驅動去重契機）、**子康**（A6600 點亮實測）、**杰**（2021 批次 `libObj.so` 偏移發現與 Tab 7 首亮）、**杜**、**links**（5 點 ISP 保活與半按鎖定線索）、**Jovelo**、**十一**、**2010**、**活死人**、**那岸邊浪千疊**（A7R4 實機借測與大額贊助）。

---

## 三、💖 贊助支持與全體捐贈鳴謝榜

如果您喜歡這個免費專案，歡迎透過 **[GitHub Sponsors (@PCIEARIA)](https://github.com/sponsors/PCIEARIA)** 或下方的微信讚賞碼請作者喝杯咖啡，支持後續測試機耗材與新功能開發（詳見 [`SPONSOR.md`](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/SPONSOR.md)）：

<p align="center">
  <img src="https://raw.githubusercontent.com/PCIEARIA/A6400-Extra-Menu/main/docs/images/wechat-sponsor.jpg" alt="微信讚賞碼" width="210" />
</p>

> **全體熱心贊助支持者（不分先後）**：
> **那岸邊浪千疊** · **槿澄** · **995** · **Nuts** · **ing** · **冇錢** · **雲虎** · **達叔** · **溜出來看一眼** · **HYZVT** · **Jovelo** · **艾爾.李斯特.x** · **衝** · **阿傑** · **links Hong** · **fly** · **路漫** · **\*** · **慎独** · **派大超** · **Hong fly** · **alwaysonline** · **无敌毛线团** · **H.** · **Ljw** · **纸短情长。** · **猫 吉-** · **魏** · **C137** · **Kexi\_** · **枫🍁** · **BT** · **读和不读🛵 💭ᯤ³ᴳ⁺** · **附子** · **DaBang** · **梅花** · **匿名人士 × 4** 🙏

---

## 四、開源授權與嚴正反盜賣條款

- **授權條款**：本專案新增原創程式碼採 **[PolyForm Noncommercial 1.0.0](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/LICENSE)** 授權——個人學習、攝影與非商業用途**完全免費**；第三方 MIT / Public Domain 元件（`picojpeg`、`jpge` 等）聲明列於 [`THIRD_PARTY.md`](https://github.com/PCIEARIA/A6400-Extra-Menu/blob/main/THIRD_PARTY.md)。
- **禁止商業轉售**：任何閒魚／淘寶／拼多多／線下商家將本安裝包、刷機腳本或本 Wiki 教學打包收費、代刷牟利或抹除作者署名搬運均屬侵權違約！消費者請一律從官方 GitHub 免費下載。
