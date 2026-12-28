# GUNDAM ASSEMBLE TTS 中文素材圖片託管

這個 repo 託管 GUNDAM ASSEMBLE 在 Tabletop Simulator（TTS）使用的中文素材圖片。TTS 存檔 `TS_Save_71.json` 以 raw URL 直接引用本 repo `resources/` 下的 PNG，朋友加入遊戲時會自動載入圖片，不需各自複製本機檔案。

## 內容分類（圖片全在 `resources/` 下）

- 戰術卡大圖（spritesheet，依補充包）：`ga-tactics-st01.png`、`ga-tactics-ex01.png`、`ga-tactics-ex02.png`、`ga-tactics-dx01.png`、`ga-tactics-pa01.png`
- 機體卡大圖（spritesheet，依補充包）：`ga-units-st01.png`、`ga-units-ex01.png`、`ga-units-ex02.png`、`ga-units-dx01.png`、`ga-units-pa01.png`
- 單張機體卡：`ga-unit-u01.png` ～ `ga-unit-u06.png`
- 卡背：`ga-cardback-tactics.png`、`ga-cardback-unit.png`
- 地圖（官方圖與重繪版，底圖不含 token）：`ga-map-<劇本>.png`、`ga-map-redraw-<劇本>.png`（sleeping-leviathan / azure-fang / operation-lockdown / operation-gravedigger）
- 目標卡：`ga-goal-<劇本>.png`
- 機體圓形 token（35 隻，放 TL 軌道標示）：`ga-token-<補充包>-<編號>.png`
- 標記 token（全圖片版）：
  - 基地：`ga-marker-base-p1.png`、`ga-marker-base-p2.png`
  - 支援部隊：`ga-marker-garrison-p1.png`、`ga-marker-garrison-p2.png`
  - 據點 1～4：`ga-marker-objective1.png` ～ `ga-marker-objective4.png`
  - 升級 token（兩面：正面問號、背面內容）：`ga-marker-upgrade-front.png`（正面「?」）、`ga-marker-upgrade-shield.png`（護盾）、`ga-marker-upgrade-speed.png`（移動 +1）、`ga-marker-upgrade-strength.png`（攻擊 +1）
  - 狀態與其他：`ga-marker-shield.png`／`ga-marker-shield-deactivated.png`（護盾有效／失效）、`ga-marker-energy.png`（能量）、`ga-marker-armor-fracture.png`（裝甲破損）、`ga-marker-slow.png`（機動妨礙）、`ga-marker-disarm.png`（攻擊妨礙）、`ga-marker-fusion-bomb.png`（核融合炸藥）、`ga-marker-supply-crate.png`（補給箱）、`ga-marker-impassable.png`（不可進入）、`ga-marker-interaction.png`（互動點）

卡片為中文重新排版（嵌入官方卡圖插圖、中文效果與標籤），token 照官方樣式重繪，供私人對戰使用。

## 搭配檔案

- TTS 存檔：`TS_Save_71.json`（放 `Documents/My Games/Tabletop Simulator/Saves/` 直接覆蓋同名檔；內含設置按鍵依劇本自動放置 token、升級 token 隨機抽問號朝上、每格吸附點、有限數量 token 袋）
- 分享碼工具：`share-code-tool-github.html`（輸入卡表分享碼生成對應卡組的 TTS 物件，引用本 repo 圖片）

## 更新方式

圖片以 fine-grained PAT 經 GitHub Git Data API 一次 commit 批次推送 binary PNG 到 `resources/`（不用再走 base64 編碼檔）。更新圖片時檔名不變、raw URL 不變，TTS 存檔不需修改，重新載入即是新圖。

`.github/workflows/decode-images.yml` 保留作為清理用途：手動 Run workflow 可清掉根目錄舊圖（圖片已全搬到 `resources/`）。

## 聲明

非官方粉絲作品，與 Bandai 無關。GUNDAM ASSEMBLE 及相關圖像權利歸原權利人所有；本 repo 僅供私人遊玩素材託管，如有侵權疑慮請聯絡移除。
