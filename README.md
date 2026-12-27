# vote2026

> **Canonical repository**：`ting07081010-ui/vote2026` 是本專案的唯一上游與部署主線。公開網站由這個 repository 的 `main` 分支透過 GitHub Pages 發佈：<https://ting07081010-ui.github.io/vote2026/>。
>
> Fork（包括 `ludy2099201/vote2026`）只作為 contribution workspace；請不要把 fork 的 `main` 或 fork 的 GitHub Pages 當成正式版本。

## 專案簡介

`vote2026` 是 2026 台灣地方選舉的單頁政策探索工具，提供政見羅盤、盲測、縣市對決與候選人政見矩陣。它是無後端的靜態頁面；候選人資料會嵌入 `index.html`，因此用 HTTP 或直接用瀏覽器開啟 `file://` 都能運作。

## 使用方式

- 一般使用者：開啟 canonical GitHub Pages 網站 <https://ting07081010-ui.github.io/vote2026/>。
- 本機檢視：直接開啟 `index.html`，或在 repository 根目錄用任何靜態檔案伺服器預覽。
- 開發與資料驗證：先執行 `npm ci` 安裝 dev dependencies；一般瀏覽不需要 build step。

## 資料更新 checklist

`data/candidates-2026.json` 是初始候選人資料、縣市順序、官方選舉公報 URL 與六大政策面向的唯一資料來源。頁面既有的 reviewed corrections 與 post-processing 會另外保留。

更新資料時請依序確認：

1. 從 canonical upstream 的 `main` 建立小而專注的分支。
2. 只手動編輯 `data/candidates-2026.json`；不要直接編輯 `index.html` 內的 generated data block。
3. 執行 `npm ci`。
4. 執行 `npm run build:data`，讓 generated block 與 JSON 同步。
5. 執行 `npm run validate:data -- --check-inline`。
6. 執行 `npm run test:data`。
7. 若更動 UI、互動或圖表，另跑相關 Playwright 測試（例如 `npm run test:e2e` 或較小範圍的 spec）。
8. 同一個 commit/PR 必須包含 `data/candidates-2026.json` 與重新產生的 `index.html` block。
9. PR 以 `ting07081010-ui/vote2026` 的 `main` 為 base；合併前確認 GitHub Actions 通過。
10. 合併後如需確認正式發佈，檢查 canonical GitHub Pages 網站而不是 fork Pages。

`data/candidates-2026.schema.json` 定義 strict JSON Schema draft 2020-12。validator 也會檢查縣市/URL 一致性、候選人識別碼、號次與政策軸順序。可選的 `npm run validate:data -- --online` 會以 HEAD request 檢查選舉公報 URL；它不是 CI 的一部分。

Durable equivalence test 會比對 Git commit `777a00f` 的現行資料，並檢查 extraction snapshot `a5676be` 是否保留其餘 HTML bytes；需要完整 Git checkout 才能執行。

## Fork / PR 協作規則

- `ting07081010-ui/vote2026` 是 canonical upstream；所有正式修正、資料更新與部署都從這裡的 `main` 發生。
- Fork 只用來準備 contribution。請保持 fork 的 `main` 與 upstream 同步，另開 feature branch，不要直接在 fork `main` 累積差異。
- PR 應以 upstream `main` 為 base，且每個 PR 只做一件可獨立 review 的事。
- 即使有 upstream 寫入權限，也請走 PR 與 CI，不要直接推進 `main`。
- 不要把 fork 的 GitHub Pages、fork 的 `main` 或任何臨時分支對外宣稱為正式版本。
- 不要 commit secrets/tokens/passwords；不要 rewrite 已公開的 Git history 或 force-push `main`。

## CI / validation

目前的 GitHub Actions 已涵蓋資料 schema 與 inline data sync、Node data tests、Playwright E2E、mobile charts 與 render performance。資料或 UI 變更不需要重構單檔 app；先使用上述最小檢查，再依影響範圍補跑相關測試。

## License

尚未指定 LICENSE。授權狀態尚未明確；如果需要超出 GitHub 標準 fork/PR 協作範圍的使用、再散布或商用，請先在 canonical repository 開 issue 與維護者確認。
