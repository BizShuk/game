# Unified Interface 補齊 (Unified Interface Bootstrap)

日期：2026-08-18

## 補齊了什麼

缺件稽核 (`~/projects` 全域結構稽核) 顯示本 repo 缺兩項統一介面檔案：

- 新增 `README.todo` — 內容從 `mechanisms/README.md` 的 Backlog 未勾選項、`CLAUDE.md`
  §已知文件缺口、`lineage/ops/` 的開放問題與 IP 未決事項萃取，未自行發明待辦。
- 新增 `docs/terminology.md` — 四節（知識庫分層、美術生產線、設計中的 runtime 邊界、
  狀態值／階段代號），每筆均指到既有 Markdown 的具體檔案與章節。

未動：`README.md`、`CLAUDE.md`、`AGENTS.md`（已為 symlink）、`guideline.md`、
`mechanisms/`、`lineage/`、`art_pipeline/`、`docs/memory/2026-07-19-game_art_pipeline.md`。

## 閱讀時值得留底的現況

- `CLAUDE.md` §已知文件缺口原本寫著「`README.todo` 尚未存在；未來若建立，只能記錄文件或
  外部實作 repo 的待辦」。本次建立時已遵守該限制，但`該段文字本身現在已過時`——
  下次維護 `CLAUDE.md` 時應改為指向本檔的一行指標。本次未改，因為稽核作業不重寫既有正典檔。
- `art_pipeline/art_pipeline_spec.md` 的 Canonical Ownership 表最後一列指向
  `../../../../README.todo`，往上四層已離開本 repo（正確應為 `../README.todo`）。
  這是前次目錄重組的遺留，與 README 自述的 `games/` 前綴問題同源。已記入 `README.todo`，
  本次不改既有 spec。
- 本 repo 是`純文件知識庫`，沒有 package manager、build 或 test 入口。因此
  terminology 的「出處」欄全部是 Markdown 檔案路徑加章節，而非識別符——這是合規的，
  但也表示術語一致性沒有任何自動化檢查在守。若日後要加驗證腳本，最小可行項是
  「檢查每個相對連結可解析」，這能一次抓到上述兩個路徑遺留。
- 知識庫的依賴方向是硬規則且雙向表述（README 的 mermaid 圖與 CLAUDE.md 的分層圖各一份）：
  `lineage/` 可單向引用 `art_pipeline/`，反推案例的取值不得升格為通用不變量。
  這條規則同時出現在兩個檔案，屬於少見的刻意重複，維護時要一起改。
