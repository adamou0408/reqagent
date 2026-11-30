# req 框架對話式 App

## 飛輪銜接（由 adamou0408/bdinfo 主工作階段管理）

- **接手先讀 `docs/STATUS.md`**（目前狀態與下一步），做完更新它。

- 產品：req 框架對話式 App；產品線：開發方法（見 bdinfo `docs/portfolio-overview.md`）
- 規則來源：bdinfo `docs/flywheel/GOAL.md`、`docs/flywheel/new-project.md`。和本檔衝突時，以本 repo 自己的規則為準，並回報主工作階段。
- Adam 要做的事：寫在 bdinfo `docs/OWNER-TODO.md`，本 repo 不另開清單（例外：Adam 只開本 repo 時，見下一行）。
- Adam 只開本 repo 時做的決定：記進本 repo 的 `docs/open-questions.md`（沒有就建）或 `docs/decisions/`，並在 `docs/STATUS.md` 的「待同步回 bdinfo」清單加一行（日期＋一句話）；Adam 的新待辦也先寫那裡，由 bdinfo 主工作階段同步後清空。
- 網址、金鑰名稱、費用：登記在 bdinfo `docs/flywheel/resources.md`（只記名稱，不記值）。
- 工作方式：由主工作階段開子工作階段處理，分支 `claude/<主題>`；完成寫 `docs/handoff/<主題>.md`，並用 send_message 回報開出你的主工作階段。
- 合併：AI 驗證後可自行合併（Adam 2026-11-29 決策單）；照本 repo 自己的驗證規則跑完才合併。
- 部署：早期原型
- 健康檢查：無
- 對外：只寫 Adam、詔雲科技 / aixmoment；不寫客戶、機關、競品、Adam 任職公司名稱；示範資料一律虛構；`.env` 與金鑰不進版控。
- 回覆 Adam 用繁體中文，需要決定的事用選擇題（最多 4 題，建議放第一個）。
