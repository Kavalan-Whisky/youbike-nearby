# 🚲 YouBike 即時站點

找附近 YouBike 站點：可借車輛、可還空位、電輔車數量，依距離排序。

## 功能
- 📍 定位找附近站點（預設台北 101 周邊），顯示距離與步行分鐘
- 站名／地址搜尋（台／臺自動互通）、區域篩選
- 篩選：有車可借／有位可還／有電輔車
- 大字可借／可還數字（0 紅色、≤3 橘色）、Google 地圖導航連結
- 更新時間與資料來源標示、重新整理按鈕、最多顯示最近 60 站

## 資料來源
1. YouBike 全台站點 `apis.youbike.com.tw/json/station-yb2.json`
2. 備援：臺北市 YouBike 即時資料（`youbike_immediate.json`）
3. 都連不上時顯示標明「範例資料」的範例站點

解析器以防禦式方式處理多種欄位形狀（`name_tw`/`sna`/`name`、`available_spaces`/`available_rent_bikes` 等）。

## 免責聲明
本站為非營利、僅供資訊參考，資料可能延遲或與現場不符；出發前請以 YouBike 官方 App／網站為準。

## 技術
單一 `index.html`、零依賴、手機優先，可部署於 GitHub Pages。
