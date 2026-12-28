# GUNDAM ASSEMBLE TTS 中文素材圖片託管

這個 repo 託管 GUNDAM ASSEMBLE 在 Tabletop Simulator（TTS）使用的中文素材圖片，存檔以 raw URL 直接引用本 repo 的 PNG，朋友加入遊戲時會自動載入，不需各自複製本機檔案。

## 內容分類（依補充包）

- 戰術卡大圖（spritesheet）：`ga-tactics-st01.png`、`ga-tactics-ex01.png`、`ga-tactics-ex02.png`、`ga-tactics-dx01.png`、`ga-tactics-pa01.png`
- 機體卡大圖（spritesheet）：`ga-units-st01.png`、`ga-units-ex01.png`、`ga-units-ex02.png`、`ga-units-dx01.png`、`ga-units-pa01.png`
- 單張機體卡：`ga-unit-u01.png` ～ `ga-unit-u06.png`
- 卡背：`ga-cardback-tactics.png`、`ga-cardback-unit.png`
- 地圖（官方圖與重繪版）：`ga-map-<劇本>.png`、`ga-map-redraw-<劇本>.png`（sleeping-leviathan / azure-fang / operation-lockdown / operation-gravedigger）
- 目標卡：`ga-goal-<劇本>.png`

圖片為中文重新排版（嵌入官方卡圖插圖、中文效果與標籤），供私人對戰使用。

## 更新方式

圖片以 base64 文字檔（`*.png.b64`）推送，GitHub Action（`.github/workflows/decode-images.yml`）會自動解碼成 PNG 並移除 `.b64` 檔。更新圖片時只要推新的 `.b64`，raw URL 不變，TTS 存檔不需修改。

## 聲明

非官方粉絲作品，與 Bandai 無關。GUNDAM ASSEMBLE 及相關圖像權利歸原權利人所有；本 repo 僅供私人遊玩素材託管，如有侵權疑慮請聯絡移除。
