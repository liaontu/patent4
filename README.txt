四科題庫 PWA（離線可用）
====================

檔案結構：
- index.html        主頁（四科整合）
- manifest.json     PWA 設定
- sw.js             離線快取 Service Worker
- icons/            App 圖示

如何使用（建議）：
1) 直接把整個資料夾拖到 Netlify Drop / GitHub Pages / 任何 HTTPS 靜態網站空間
2) 用手機打開網站 → 分享/選單 →「加入主畫面」即可像 App 一樣使用
3) 第一次載入後會自動離線快取；之後就算離線也能打開作答

注意：
- Service Worker 需要 HTTPS 或 localhost 才能生效（直接用檔案開啟 file:// 不會註冊 SW）


- 2026-02：已加入手機介面優化（沉浸模式、閱讀設定、控制列自動隱藏）。
