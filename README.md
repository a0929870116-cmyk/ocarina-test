# ocarina-test

## 登島逛逛：2D 地圖 → 3D 島（12/23 上線）
- 改在測試站 ocarina-beta 做（說明在那邊的 README），再把 `isle3d/`、`isle3d-link.js` 整份複製過來；這裡不要直接改。
- 第 1 島含「走進五線譜」（`staff/`，遊樂場也有入口）；第二冊第 1 島「修好它」的 3D 演出由 `book2.js` 的「去看它亮起來」進入，用到 `island-grow.js` 的 `IslandGrow.stage`。
- 要先收起來：拿掉 `game-test.html` 載入 `isle3d-link.js` 的那一行，地圖就恢復原樣；3D 進度在 `olm_elf_v1.i3d`，留著不影響 2D。
