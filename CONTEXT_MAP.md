# CONTEXT_MAP — FD AOI Monitor

一行一個現況＋路徑（細節看 notes/）

- 主程式：`index.html`（單檔，CRLF 換行；改檔要保留 CRLF）；版本 `APP_VER` 目前 v5.6.1 Gaia（主檔設定表格線加深，已上線）；v5.6 校正報告 PDF 上傳、下載、保留舊版，檔案在私有資料 repo 的 `reports/`（見 `notes/2026-12-22_FD-校正管控規格草稿.md` 文末）；v5.5.1 篩選列按鈕統一大小；v5.5 變更管制和校正管控下載 Excel；v5.2 總覽變更管制卡片與提醒；v5.1 AIC 系列加 Aperture 欄；原 v4.20～v4.31.3 都算 v5.0
- 新版提示（v4.23，已上線 12/16）：線上 `APP_VER` 比較新時左下角提示重新整理（`verCheck`／`verReload`），見 `notes/2026-12-16_FD-新版提示.md`
- 導入指引（v4.22 起）：不在分頁列，從右下角 i 選單打開（`fab-menu`），見 `notes/2026-12-14_FD-v4.20變更管制第一期.md`
- Beta 轉址：`beta/index.html` → 導回正式版
- 平台 icon（v4.11；v4.11.1 起標題列左上角也用 `icons/favicon.svg`）：`icons/`，設計與檔案清單見 `notes/2026-11-21_FD-平台icon.md`
- 版本類別 × 版本號連動（v4.11）：產線編輯換類別自動帶最新版本號＋版本號清單，見 `notes/2026-11-24_FD-版本類別版本號連動.md`
- 上線後 KPI（v4.14）：預設目標過檢率 10%、漏檢率 5%，稼動率已拿掉；記錄填過檢率／漏檢率／生產 Model（`KPI_DEF`），見 `notes/2026-12-14_FD-KPI預設目標與移除稼動率.md`
- 主檔排序／版本號（v4.13）：清單用 ⠿ 拖拉排序（`rowDragStart`／`mReorder`，只在同分類／同階段內），最新版本號點一下才編輯（`vrEdit`），見 `notes/2026-11-25_FD-主檔版本號顯示與拖拉排序.md`
- 蘇州線體（2026-12-11）：雲端 SZ 線體 5 → 223 條，主檔加 NB·PBI、DT·PBI 產品與 3 種相機；13 條待蘇州確認，見 `notes/2026-12-11_FD-蘇州線體匯入.md`
- 推上線：權杖存 Mac 鑰匙圈，`GIT_ASKPASS=~/.config/fd-aoi-monitor/askpass.sh git -c credential.helper= push`（腳本不在 repo）；私有資料 repo 讀寫用另一把權杖 `askpass-data.sh`（12/22 起）
- 變更管制（v5.5 下載 Excel `crXlsx`／`makeXlsx`／`zipStore`；v4.20 第一期，已上線 12/14；v4.21 頁首改成總覽同款摘要列，已上線；v4.22.1 顏色只留狀態與 Serious／逾期紅；v4.24 類別改依目的分 5 類、表格第一欄「分類」；v4.25 依分類排列、拖拉只在同分類內；v4.26 表格分類分隔標題、點欄位標題個人排序；v5.2 總覽卡片 `crOvCard`、提醒規則 `CR_ATT`，12/22 已上線；v5.3 精簡表格 `CR_COLS_S`＋「全部欄位」、清單依分類分組，12/22 已上線；v5.4 項目連動主檔技術能力 `crSyncMaster`／`crMark`，12/22 已上線；v5.4.2 格線加深，12/22 已上線）：新分頁 `#pg-changes`、集合 `changes`、SCHEMA 6、編號 CR-YYMMDD-NN、⠿ 拖拉排序大家共用、結案／取消限管理員；Excel 22 項已匯入私有資料 repo（12/14）；見 `notes/2026-12-14_FD-v4.20變更管制第一期.md`（規格 `notes/2026-12-12_FD-變更管制表規格草稿.md`）
- 一般權杖登不進平台：原因是權杖沒開資料 repo（Johnny 已加好，12/22 確認可以登入）；v5.4.1 `ghGet` 改成直接說明原因，12/22 已上線；見 `notes/2026-12-22_FD-一般權杖登不進平台.md`
- 校正管控（v4.30 第一期已上線 12/22）：AIC／AIL 年度校正，以實體設備（序號）為單位；集合 `insts`、`hws.cal`／`hws.cyc`、分頁 `#pg-cal`、抽屜 `#caldw`、狀態 `calInfo`、SCHEMA 7；第二期 v4.31 已上線 12/22（停機中、未列管、左右相機、產品光學參數 `opt`、匯入管控表 `calImpOpen`）；v4.31.1 拿掉財產編號、清單光學參數只顯示組數、點了跳小視窗看產品－工作距離－Pulse（`calOptOpen`，`opt[].pulse`），已上線 12/22；v4.31.2 改成直接在小視窗編輯、抽屜拿掉光學參數（已上線 12/22）；部門管控表 13 台已建進線上資料 12/22（私有資料 repo `1954004`），同日再補兩批出廠校正、新建 8 台，共 21 台 125 組（`5afb0a7`）；12/23 上傳 30 份校正報告、20 台（`26d0ed9`），2 份日期待 Johnny 確認；CHIOPT 沒有 Focus；v5.1 加 Aperture（`opt[].aper`，AIC 系列才有）；v5.5 下載 Excel `calXlsx`（兩張工作表）；變更管制後續從 v5.2 起；見 `notes/2026-12-22_FD-校正管控規格草稿.md`
