# Star Hopper 跳躍星際

愛跳躍的小跳 Hopper，想一路跳到宇宙的盡頭！

![小跳 Hopper IP 設定圖](hopper-ip.webp)

## 玩法
- ← → / A D / 拖曳移動，自動彈跳攀升
- 平台：普通浮岩、移動、脆弱、彈簧
- 道具：火箭、螺旋槳帽、護盾、磁鐵、彈簧鞋、星星
- 銀幣遊戲內 +2 分；金幣稀有，跨局保存
- 開始前商店用金幣買道具：彈簧鞋 2、磁鐵 2、護盾 3、螺旋槳帽 3、火箭 5
- 背景星球隨高度變化：地球 → 月球軌道（600m）→ 火星軌道（1000m）→ 木星軌道 → 土星環 → 宇宙盡頭
- 6 種語言：繁體中文、English、日本語、한국어、Español、Português

## 主角 IP：小跳 Hopper
橘色太空衣、青色圍巾、星星天線頭盔、彈簧鞋。設定圖見 `hopper-ip.webp`。
新版美術以原創 IP 設定為基準，使用 `hopper-atlas.webp`（4 欄 × 3 列透明 WebP），包含跳躍、墜落、站立姿態、星星、五件道具、浮岩及金銀幣。首頁、遊戲、商店及道具 HUD 共用同一素材。其他平台、行星、星空、特效以 Canvas 繪製。

## 技術
- `index.html` + 本機 WebP 素材；不需要外部美術 CDN
- YouTube Playables SDK 整合：firstFrameReady / gameReady、雲端存檔、語言、音訊、暫停、sendScore、插頁廣告（每 3 局）
- Playables 環境外自動降級 localStorage，可直接以 GitHub Pages 部署
