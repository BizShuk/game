# AI 遊戲美術生產線 (AI Game Art Production Pipeline)

## 定位與成果 (Positioning & Outcome)

本知識域定義一條 `契約驅動美術生產線 (contract-driven art pipeline)`：從玩法目的與視覺契約開始，經本地 AI 概念探索、預渲染 2.5D 主體、2D 精靈圖與環境、四角 HUD、引擎接入，最後以實際目標引擎畫面作人工驗收。

七階段、五個跨階段介面、共用狀態、G1-G6、失效與回滾均由 [`art_pipeline_spec.md`](art_pipeline_spec.md) 唯一定義；其餘文件只描述程序 (procedure)、adapter 或具體範例。

## 目前成熟度 (Current Maturity)

`Phase 1：verified documentation；Phase 2：not implemented`。

此成熟度表示本 repo 只交付可審閱的 Markdown 契約，不代表圖片、模型、工作流、腳本、Godot 專案或正式資產已建立，也不代表通過實機視覺驗收。

## 兩階段交付 (Two-Phase Delivery)

| 階段 | 交付內容 | 完成證據 | 不得宣稱 |
| --- | --- | --- | --- |
| `Phase 1 — 文件規格` | canonical 契約、程序、範例與驗收方法 | 文件結構、內容、相對連結與格式驗證通過 | 已生成正式資產、已接入引擎或已完成視覺整合 |
| `Phase 2 — 引擎實作` | 外部 repo 中的 ComfyUI 工作流、Blender 批次渲染、Godot adapter 與驗收場景 | 可重現 manifest、零相關 runtime error、budget 結果與人工 G6 畫面核准 | 在實際目標引擎證據完成前宣稱資產已整合 |

## 閱讀順序 (Reading Order)

1. [`art_pipeline_spec.md`](art_pipeline_spec.md) — 先理解 canonical lifecycle、介面、狀態與 gate。
2. [`concept/reference_contract.md`](concept/reference_contract.md) — 鎖定玩法目的、視覺語言與探索邊界。
3. [`production/ai_orchestration.md`](production/ai_orchestration.md) — 產生可追溯的本地 AI 候選。
4. [`production/render_to_sprite.md`](production/render_to_sprite.md) — 建立預渲染 2.5D source master。
5. [`production/animation_and_atlas.md`](production/animation_and_atlas.md) — 生產方向影格、動畫與 atlas。
6. [`production/environment_assets.md`](production/environment_assets.md) — 定義地表、障礙、遮擋與排序。
7. [`production/ui_interface_system.md`](production/ui_interface_system.md) — 建立四角 HUD 與設計 token。
8. [`integration/engine_adapter_contract.md`](integration/engine_adapter_contract.md) — 理解引擎中立交接邊界。
9. [`integration/godot_pipeline.md`](integration/godot_pipeline.md) — 將 bundle 接入第一個 Godot adapter。
10. [`examples/two_d_vertical_slice.md`](examples/two_d_vertical_slice.md) — 依 `hero_vanguard_001` 走完 G1-G6。
11. [`evolution/three_d_bridge.md`](evolution/three_d_bridge.md) — 確認 2D source master 可重用範圍與 3D 下一輪條件。

## 七階段生命週期 (Seven-Stage Lifecycle)

| Stage | 目的 | 人工 gate |
| --- | --- | --- |
| `01_reference_contract` | 鎖定用途、視覺、預算與權利邊界 | `G1` |
| `02_ai_exploration` | 產生可重現的概念候選 | `G2` |
| `03_source_master` | 建立預渲染 2.5D 主體與單方向 probe | `G3` |
| `04_sprite_production` | 生產精靈圖、動畫、atlas 與環境 bundle | `G4` |
| `05_ui_production` | 生產經典四角 HUD 與介面 bundle | `G5` |
| `06_engine_integration` | 由 adapter 匯入並取得實機證據 | `G6` |
| `07_release_bundle` | 封裝不可變 release manifest | 不新增 gate；引用 `G1-G6` |

本表只提供閱讀導覽；每個 stage 的 canonical input、output、failure 與 rollback 請以 [`art_pipeline_spec.md`](art_pipeline_spec.md) 為準。

## Canonical Owners

| 知識 | Canonical owner |
| --- | --- |
| 七階段、五介面、狀態、gate、失敗與驗收 | [`art_pipeline_spec.md`](art_pipeline_spec.md) |
| 視覺語言與 brief | [`concept/reference_contract.md`](concept/reference_contract.md) |
| AI、預渲染、動畫、環境與 UI 程序 | [`production/`](production/) |
| 引擎中立交接 | [`integration/engine_adapter_contract.md`](integration/engine_adapter_contract.md) |
| Godot 第一個 adapter | [`integration/godot_pipeline.md`](integration/godot_pipeline.md) |
| 具體範例數值與 walkthrough | [`examples/two_d_vertical_slice.md`](examples/two_d_vertical_slice.md) |
| 3D 下一階段邊界 | [`evolution/three_d_bridge.md`](evolution/three_d_bridge.md) |

## 使用限制 (Usage Limits)

- 本輪只適用於 `Phase 1` 文件；外部引擎 repo 未指定前，不建立或推測 Phase 2 產物。
- 核心固定為 2D 優先、預渲染 2.5D、引擎中立，Godot 只是第一個 adapter。
- AI 可整理候選與 evidence，不得填寫或推測人工 `GateDecision`，也不得自行升格正式資產。
- `hero_vanguard_001` 是 reference vertical slice 的共同 `asset_id`；範例數值不得升格成所有遊戲的預設值。
- 通用 pipeline 不依賴 [`../lineage/`](../lineage/) 的專有規則；Lineage 只能單向引用本知識域。
- 技術檢查不等於視覺完成；只有實際目標引擎畫面、零相關 runtime error 與人工 G6 核准可完成視覺整合 gate。
