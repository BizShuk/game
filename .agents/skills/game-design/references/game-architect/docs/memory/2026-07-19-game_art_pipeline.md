# 2D AI 美術生產線演化紀錄 (2D AI Art Pipeline Evolution Memory)

## 選定缺口與證據 (Selected Gap & Evidence)

`pkg/game/` 原本分別說明美術、UI、atlas、客戶端與 IP 風險，但沒有一個 identity-bearing contract 串接概念、source master、sprite、環境、HUD 與引擎畫面：

- `guideline.md` 只有 UI、美術、效能與工具主題大綱，未定義跨階段輸入、輸出、gate、失效與回滾。
- `games/lineage/tech/client_architecture.md` 已描述 2D 等角、HUD 與 atlas，但沒有 concept、pivot、provenance、人工 gate 或 target-engine evidence 的完整交接。
- `games/lineage/ops/development_roadmap.md` 將原創美術產能列為風險；`games/lineage/ops/legal_ip_risk.md` 要求原創資產，卻沒有 workflow、model、seed、hash 與人工權限的追溯 procedure。
- `pkg/game/README.md` 與 `pkg/game/CLAUDE.md` 仍把實際位於 `games/lineage/` 的個案寫成根層 `lineage/`，顯示結構與 canonical 導覽已漂移。

因此本輪選定的單一高槓桿改善，是在 `games/art_pipeline/` 建立契約驅動的 Phase 1 生產知識域，而不是繼續把 AI、2D、UI、3D 與引擎分成互不相連的主題文件。

## 核准決策 (Approved Decisions)

| 決策面 | 核准內容 |
| --- | --- |
| 交付週期 | 本 repo 只交付 Phase 1 verified documentation；Phase 2 在使用者指定的外部引擎 repo 實作 |
| 媒介順序 | 2D 優先；3D 本輪只保留 bridge 與下一週期條件 |
| 生產方式 | 預渲染 2.5D (render-to-sprite)，最終交付仍為 2D asset |
| 引擎邊界 | 引擎中立核心，加上 Godot 第一個 adapter |
| UI | 經典四角 HUD：左上狀態、右上小地圖、左下聊天、下方中央快捷列 |
| AI 工具 | 本地優先，以 ComfyUI 候選、Blender source master 與 Godot presented frame 串接；canonical contract 不固定單一模型供應商 |
| 核准權限 | G1-G6 逐 gate 人工核准；AI 只整理候選與 evidence，不得填寫 `GateDecision` |
| Reference slice | 原創 `hero_vanguard_001`、一件單手武器、八方向、五動作、基礎環境、四角 HUD 與單一 Godot acceptance scene |
| 架構 | 七階段 contract-driven production graph，由五個跨階段介面與不可變版本串接 |

實際目標引擎 presented frame 是視覺整合真值；技術檢查與人工視覺核准保持分離。G3 前只做單方向待機 probe，避免方向尚未核准便展開八方向乘五動作。連續兩次重大視覺否決時返回 ReferenceContract，不以增加細節掩蓋鏡頭、輪廓、燈光或色盤問題。

## 被否決方案 (Rejected Alternatives)

- `只要 AI 圖看起來正確即可量產`：概念圖不能證明方向一致性、動畫、pivot、透明邊界或引擎呈現。
- `檔案 validator 通過就等於視覺完成`：技術正確與人工畫面核准是不同 gate。
- `先建立自動多 Agent，再補契約`：沒有穩定輸入、輸出與權限時，自動化只會放大漂移。
- `Phase 1 固定單一生成模型`：模型與節點版本會變動，canonical owner 應固定角色、輸入與 evidence，不固定供應商。
- `課程手冊優先 (curriculum-first)`：雖較容易閱讀，但 lifecycle、狀態與自動化交接會散落；改採 contract-driven graph。
- `本輪直接完成 3D runtime pipeline`：缺少外部 target engine、mesh/material/LOD/collision/export contract 與實機 gate，先保留 2D-to-3D bridge。

## 實際變更 (Applied Changes)

- 建立 [`games/README.md`](../../games/README.md)，明定通用 `art_pipeline/` 與個案 `lineage/` 的單向依賴。
- 建立 [`games/art_pipeline/art_pipeline_spec.md`](../../games/art_pipeline/art_pipeline_spec.md)，唯一擁有七階段、五介面、共用狀態、G1-G6、失效、升格與回滾。
- 建立 ReferenceContract、本地 AI 編排、render-to-sprite、動畫/atlas、環境與 UI procedure。
- 建立引擎中立 adapter contract、Godot 第一個 mapping、固定 acceptance Scene Tree 與 runtime probe。
- 建立 `hero_vanguard_001` 的完整 G1-G6 walkthrough 與 3D bridge/non-claims。
- 同步 `pkg/game/README.md`、`pkg/game/CLAUDE.md` 與根 `README.todo`，並修正 `lineage/` 的實際路徑漂移。
- 整合審查移除 vertical slice 的大寫方向別名，並將資產 identity 放回 canonical `EngineEvidence.bundle_versions`，避免額外 schema 欄位。
- 一致性審查移除 UI token 可只從 Stage 05 重跑的例外，恢復「任何 ReferenceContract revision 都使 Stage 02-07 失效」的不變量。

## 驗證證據 (Verification Evidence)

本檔建立後實際執行 Task 7 Steps 5-8，取得下列結果：

- `find pkg/game/games/art_pipeline -type f -name '*.md'`：art_pipeline Markdown file count 為 `12`。
- `rg -c '^### 0[1-7]_' art_pipeline_spec.md`：lifecycle stage definitions 為 `7`。
- `rg -c '^### (ReferenceContract|ProductionManifest|AssetBundle|GateDecision|EngineEvidence)$' art_pipeline_spec.md`：cross-stage interface definitions 為 `5`；全知識域同級 definition heading 也只有這 `5` 個。
- 結構命令輸出：`STEP5_STRUCTURE=PASS files=12 stages=7 interfaces=5`，exit `0`。
- 粗體、placeholder、Mermaid edge label、舊 `lineage/` 路徑與 `git diff --check` 命令輸出：`STEP6_FORMAT_PATH_DIFF=PASS`，exit `0`。
- 相對連結檢查輸出：`checked 15 markdown files; all local links resolve`，即 `15` files、`0` missing，exit `0`。
- Exact section order、固定方向/動作、HUD、human-only gate、identity chain、Phase boundary、dependency direction、EngineEvidence 欄位與 3D non-claims 檢查輸出：`STEP8_CONSISTENCY=PASS conflicts=0`、`CONSISTENCY_NEGATIVE_CHECKS=PASS`，exit `0`。
- 修復的 drift：`pkg/game/README.md:78,80` 與 `pkg/game/CLAUDE.md:71` 改用實際 `games/lineage/`；`games/art_pipeline/examples/two_d_vertical_slice.md:86` 統一小寫方向 token，`:153` 由 `bundle_versions` 承載 identity；`games/art_pipeline/concept/reference_contract.md:132-139` 統一任何 revision 從 Stage 02 重建 parent chain。

## 限制與非宣稱 (Limits & Non-Claims)

- `Phase 2 not implemented`：尚未指定或修改外部遊戲引擎 repo。
- `no production assets`：本 repo 沒有正式圖片、模型、貼圖、atlas、字型或 UI raster。
- `no workflow execution`：沒有建立或執行 ComfyUI workflow、Blender batch script、validator、importer 或 Godot code。
- `no Godot frame`：沒有 runtime log、budget measurement、screenshot、人工 G6 `GateDecision` 或 target-engine presented frame。
- Phase 1 檢查只證明 Markdown 契約的結構、可追溯性與一致性，不證明生產效率、視覺品質、執行效能或工具相容性。

## 下一週期 Seed

1. 指定外部 Godot repo，實作 Phase 2 vertical slice：ComfyUI → Blender → sprite/atlas → HUD → Godot，取得實際 `EngineEvidence` 與人工 G6 畫面核准。
2. 只有 Phase 2 G6 通過後，才沿 `three_d_bridge.md` 建立完整 3D runtime asset pipeline，補齊 material、mesh budget、LOD、collision、skeleton/export 與 target-engine frame gate。
