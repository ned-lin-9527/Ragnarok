# 攻略網站

本站由專案根目錄的 `Role/`、`技能/` 與 `裝備/` Markdown 產生。原始 Markdown 是內容來源；不需另行編輯 HTML。`技能/` 可由 `python3 tools/產生職業技能說明.py` 依最新技能快照重新產生。

`Role/初心者/` 等單層職業目錄也會進入職業索引。初心者一轉前攻略固定為首頁的新手入口與職業列表首篇；新增攻略後請確認此入口、首頁職業標籤、文章連結與搜尋結果。

## 本機建置

在專案根目錄執行：

```bash
node site/build.cjs
python3 -m http.server 8000 --directory site/dist
```

然後開啟 `http://localhost:8000/`。建置只需要 Node.js，Markdown 解析器已隨網站原始碼保存於 `site/vendor/`。

## 發佈

**已關閉（2026-12-16）**：遊戲關服後已取消發佈 GitHub Pages 並停用 `pages.yml` 流程，以下部署說明僅供日後恢復參考；恢復時到 repo 的 Settings → Pages 把來源設為 GitHub Actions，再重新啟用流程。原公開網址：`https://ned-lin-9527.github.io/Ragnarok/`。`.github/workflows/pages.yml` 會在 `main` 分支的攻略或網站檔案更新後，自動重新建置並部署 GitHub Pages，也可手動執行。GitHub Pages 的建置來源為 **GitHub Actions**；網站採相對路徑，支援 `/Ragnarok/` 子路徑。

網站原始碼與已產生的 `site/dist/` 也可由 Sites 工作流程部署。修改攻略後，先重新執行 `node site/build.cjs`，檢查產生的文章、首頁與 `site/dist/search.json`，再提交變更；GitHub Actions 會在部署時再次建置。

## 設計原則

- 每篇 Markdown 各有獨立頁面，保留表格、原始連結與最後查證日期。
- 同內容的詩人／舞孃攻略合併成一頁，兩個原始檔仍保留。
- 搜尋索引由攻略全文產生，搜尋只在瀏覽器內執行。
- 靜態網站沒有帳號、資料庫與伺服器 API；更新內容只需重新建置與發佈。
- 技能配點模擬器（`skills.html`）由 `build.cjs` 依 `data/` 最新的技能樹快照及查詢日不晚於快照的最新技能重點產生（沿用舊重點時，狀態有變的技能不顯示舊重點），前端邏輯在 `site/skills.js`；配點狀態只存在網址 hash，不寫入瀏覽器儲存。
- 建置時在 CSS、JS 與技能資料的網址附上內容雜湊（`?v=`），避免 GitHub Pages 快取讓更新延遲生效。
