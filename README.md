# 台股晨間新聞（台股晨報）

每天早上 7:00（台北時間）更新的台股新聞簡報獨立版，設計給 iPhone 加入主畫面全螢幕使用，不用先打開其他 App。

## 內容

- 今日基調（偏多／中性／偏空）與理由
- 「今天有 N 個值得關注」觀察名單：每檔附催化劑、為什麼值得看、風險、今天觀察重點、關注分數拆解與原文連結
- 避開／留意風險區
- 隔夜重點（美股、台積電 ADR、台指期夜盤、匯率等）
- 分類台股新聞總覽，可搜尋關鍵字／代號、依分類篩選
- 自選股（存在手機 localStorage，相關新聞與名單會金框標示）
- 歷史簡報、已看／追蹤標記、深淺色切換

## 資料來源

簡報由 Muse 的「台股晨間新聞 App」Space 每天 07:00 產生，新聞來自中央社、經濟日報／聯合新聞網、TVBS、證交所 TWSE 公告等公開來源，每則都附原文連結；隔夜行情為來源提供之最新值並標示時間。本站只呈現 `briefing.json`／`history.json` 的內容，不即時抓取新聞。

## 部署（GitHub Pages）

1. 倉庫：`aj679568-dotcom/-taiwan-stock-morning`（公開）
2. Settings → Pages → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，Save
3. 等一兩分鐘，網址為 https://aj679568-dotcom.github.io/-taiwan-stock-morning/

## 加入 iPhone 主畫面

1. 用 Safari 打開上面的網址
2. 點分享按鈕 →「加入主畫面」
3. 名稱會自動帶「台股晨報」，點「加入」
4. 之後點桌面圖示即全螢幕開啟；有新版本時頁面會跳出更新提示

## 免責說明

觀察名單是研究方向，不是買賣指令，也不保證獲利，更不是針對個人財務狀況的投資建議。新聞可能有誤或已過時，行動前請點原文連結查證，並自行評估風險。

## 每日更新流程（給未來的 agent）

每天 07:00（Asia/Taipei）簡報產生後，依序執行：

1. 呼叫 Space `tai-gu-chen-jian-xin-wen-app` 的 `refreshbriefing`（若當日排程已跑過可略過），再呼叫 `getbriefing`（args `{}`）取得當日資料。資料必須原封不動使用，不可杜撰新聞、價格或連結；action 失敗就停下來回報，不要用假資料充數。
2. 把回傳的 `briefing`、`candidates`、`news` 寫入 `briefing.json`（可移除內部 id／status 欄位，內容與所有來源 URL 必須保留）。
3. 把當日完整一筆（`date`、`tone`、`attentionCount`＝`kind:"watch"` 的檔數、`headline`、`briefing`、`candidates`、`news`）prepend 到 `history.json`，同日期先移除舊筆，最多保留 60 天。
4. 提升版本號：`index.html` 的 `app-version` meta 與 `APP_VERSION` 常數改成同一新值（例如 `2026-12-30.1`），兩處必須一致，桌面版才會跳更新提示。
5. 用 GitHub snapshot push 推到 `aj679568-dotcom/-taiwan-stock-morning` 的 `main`（UTF-8 文字檔；不要推 sync metadata 檔）。
6. 驗證 https://aj679568-dotcom.github.io/-taiwan-stock-morning/ 與 `briefing.json` 已是當日日期、關注檔數與 `candidates` 中 `kind:"watch"` 數量一致，再回報使用者。
