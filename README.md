# 台灣與世界地理百科全書（公開版）

單一自包含 `index.html`（約 702 KB），可直接部署於 GitHub Pages 子路徑
`/taiwan-world-geography-encyclopedia-v1/`：Hash 路由、全部資產相對路徑或 CDN、零絕對路徑引用。

- 正式網址：https://gu-yiyi.github.io/taiwan-world-geography-encyclopedia-v1/
- 內容：448 條條目、216 處地圖地點、73 個學測考點、83 題歷屆試題（110–115 年）、43 題互動測驗、完整圖表頁
- 收藏／已讀／最近瀏覽／錯題本／測驗進度存於訪客瀏覽器 localStorage，不跨裝置同步
- 學測內容獨立於學測專區，百科側不顯示考點；歷屆試題答案經大考中心官方答案核對，條目內附來源
- 互動地圖圖磚 © OpenStreetMap contributors

## 部署方式

1. 建立公開 repo（建議名稱 `taiwan-world-geography-encyclopedia-v1`）。
2. 將本資料夾的 `index.html` 放到 repo 根目錄並 push。
3. 在 repo Settings → Pages 將來源設為 `main` 分支根目錄。
4. 等待 Pages 發布後開啟上方正式網址驗證。

內容更新流程：先更新 Muse 全端版百科 → 重新匯出靜態公開版 → 覆蓋本資料夾的 `index.html` → push。
