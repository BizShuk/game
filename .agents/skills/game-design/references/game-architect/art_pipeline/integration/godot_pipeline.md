# Godot 接入流程 (Godot Integration Pipeline)

本文件把 [引擎 Adapter 契約](engine_adapter_contract.md) 具體化為第一個 Godot adapter。它是 Phase 1 的接入規格，不在目前純 Markdown repo 建立 plugin、scene、圖片或可執行專案；實際 evidence 必須等外部 Godot repo 的 Phase 2 執行。

## Godot Adapter 角色

Godot adapter 只接收已核准且版本固定的 `sprite`、`environment` 與 `ui` `AssetBundle`，並以 [美術生產線契約](../art_pipeline_spec.md) 的 `EngineEvidence` 回報結果。它不得讀 ComfyUI workflow 或 Blender scene 內部，也不得用 `.blend`、prompt、seed 或未封裝的來源圖補齊 bundle。

- `AnimatedSprite2D` 使用由 bundle 匯入的 `SpriteFrames`；動畫、pivot 與 atlas 對照都以 bundle 為準。
- Godot project revision、engine version、import setting 與 scene path 是 runtime evidence，不會反向成為上游生產規則。
- Adapter 建立 Godot 原生 import 資源與固定驗收 scene，但不產生新的 bundle、不填人工 `GateDecision`、不切換 release。
- 參考縱切片沿用 `hero_vanguard_001`；實際 bundle version 必須在每次接入開始時固定。

Godot 第一方參考與本規格使用方式：

- [Godot AnimatedSprite2D](https://docs.godotengine.org/en/stable/classes/class_animatedsprite2d.html)：角色播放節點與 `SpriteFrames` 綁定。
- [Godot 2D Sprite Animation](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html)：獨立 frame 或 sprite sheet 的動畫資源組裝方式。
- [Godot EditorImportPlugin](https://docs.godotengine.org/en/stable/classes/class_editorimportplugin.html)：Phase 2 自訂 importer 的入口與 import report 邊界。

## Bundle Import

呼叫端先解析人工 gate，僅把已核准且尚未 invalidated 的 bundles 交給 adapter。Godot adapter 不直接消費 `GateDecision`；它把核准狀態視為啟動前置條件。

固定 import 順序：

1. 鎖定 Godot `engine_version`、`project_revision`、adapter version、三類 `bundle_version` 與 `rollback_target`。
2. 驗證所有 `files` 的 path、media type 與 checksum，並驗證 dimensions、pivot、animation、atlas、environment、UI 與 budget 欄位完整。
3. 拒絕 `source_master` bundle；Godot 不得開啟 Blender scene 或自行重做 sprite。
4. 依 bundle version 建立隔離的 Godot import namespace，讓候選資源不覆寫上一組已核准資源。
5. 將 texture、atlas region、animation、environment 與 UI token 映射成 Godot 可載入資源；若 Phase 2 使用 `EditorImportPlugin`，plugin 也必須遵守相同 checksum 與 mapping 規則。
6. 在 import report 逐檔記錄 source、destination、importer version、設定、checksum、warning、error 與結果。
7. 全部 import 成功後才建立或載入固定驗收 scene；任一失敗都不改目前啟用版本，並輸出失敗 `EngineEvidence`。

Target resolution、UI token、frame metadata 與 budget 必須已解析在核准 bundle 內。缺少資料時回報 `blocked`，不能直接讀 `ReferenceContract` 或加入 Godot 專案預設值來繞過交接邊界。

## SpriteFrames Mapping

`SpriteFrames` animation name 固定為 `<action>_<direction>`，全部使用小寫 ASCII 與單一底線：

- Action：`idle`、`walk`、`attack`、`hit`、`death`。
- Direction：`n`、`ne`、`e`、`se`、`s`、`sw`、`w`、`nw`。
- 必要範例：`idle_n`、`attack_sw`。
- Reference vertical slice 必須映射 5 × 8 共 40 個 animation；frame count、fps 與 loop 逐項取自 bundle，不在本文件硬編範例數值。

| Bundle 資料 | Godot mapping | 驗證 |
| --- | --- | --- |
| `animations[action, direction]` | `<action>_<direction>` 的 `SpriteFrames` animation | 40 組名稱唯一且齊全 |
| Frame order、fps、loop | animation frame sequence、speed 與 loop mode | 與 bundle 精確一致，不自動補幀 |
| `atlas` region | `AtlasTexture` 或等價 frame resource | page、region、trim 與原始 frame 對照一致 |
| `pivots` | `AnimatedSprite2D` offset 或等價座標轉換 | 動作與方向切換時腳點不跳移，武器掛點仍可獨立核對 |
| Sprite files/checksum | Godot texture resource | Import report 可由目的資源回溯來源 checksum |

固定 Scene Tree 沒有獨立 `Weapon` node；reference vertical slice 的武器視覺必須已包含在 Hero sprite frames，角色腳點與武器掛點仍分開保存在 pivot 對位資料中。若 bundle 要求執行期獨立武器節點，該 bundle 超出本驗收 scene 契約，必須回到上游修訂，不得臨時增加 node。

任一 animation 缺失、重名、frame order 不符或 pivot 無法還原時，import 結果為 `validation_failed`，不得建立 G6 候選。

## HUD Mapping

Godot HUD 根節點固定使用 `CanvasLayer`，四個子節點使用 `Control`。所有色彩、字級、間距、邊框、anchor、focus 與狀態樣式都來自已核准 UI bundle；adapter 不在 scene 內硬編另一份 token。

| UI bundle 區域 | Godot node | 固定位置與責任 |
| --- | --- | --- |
| 狀態 | `StatusPanel` | 左上；角色狀態與可讀性 |
| 地圖 | `MiniMap` | 右上；地圖資訊與邊界 |
| 聊天 | `ChatPanel` | 左下；聊天文字、溢出與對比 |
| 快捷列 | `Hotbar` | 下方中央；快捷狀態與按鍵提示 |

每個可互動元件都必須呈現 bundle 定義的 `default`、`hover`、`pressed`、`disabled`、`selected`、`warning`、`error` 與 `keyboard_focus` 八種狀態；純顯示元件依 UI bundle 的 domain state 驗證。Runtime probe 同時檢查 anchor、縮放、文字溢出、focus order 與按鍵重映射 evidence，不得由 adapter 以 Godot 預設補缺。

## 驗收 Scene Tree (Acceptance Scene Tree)

Phase 2 的驗收 scene 必須使用以下名稱、型別與階層，不增加平行 HUD、替代 Hero 或額外驗收根節點：

```text
ArtPipelineAcceptance (Node2D)
├── World (Node2D)
│   ├── Ground (Sprite2D)
│   ├── Obstacle (Sprite2D)
│   └── Hero (AnimatedSprite2D)
└── HUD (CanvasLayer)
    ├── StatusPanel (Control)
    ├── MiniMap (Control)
    ├── ChatPanel (Control)
    └── Hotbar (Control)
```

- `Ground` 與 `Obstacle` 只從核准 environment bundle 取得 texture、placement、sorting 與 occlusion 資料。
- `Hero` 只從核准 sprite bundle 取得 `SpriteFrames`、pivot 與角色連武器的 frame。
- `HUD` 只從核准 UI bundle 取得四區元件與 token。
- Probe 控制可由 Phase 2 實作附著於既有 root，但不得改變上述可驗收階層。
- 實際 scene path 不在 Phase 1 猜定；Phase 2 必須把真正載入的 path 記入 `EngineEvidence.scene_path`。

## Runtime Probe 順序

Probe 依下列順序執行。Runtime log 從 scene 載入前持續收集，但只有第 8 步對完整 log 作最後判定；任何步驟失敗都不得送 G6，也不得在 metadata、report 或狀態欄寫 `integrated`。

1. `八方向`：以 `idle` 依序播放 `n`、`ne`、`e`、`se`、`s`、`sw`、`w`、`nw`，確認方向、輪廓、武器朝向與 frame 對照。
2. `五動作`：依序播放 `idle`、`walk`、`attack`、`hit`、`death`；每個 action 輪播八方向，確認 40 組 animation、frame order、fps 與 loop。
3. `Pivot`：在方向與動作切換期間比較角色腳點、武器對位及裁切邊界，任何可見跳移皆失敗。
4. `障礙遮擋`：讓 Hero 位於 Obstacle 前後的規格位置，驗證 sorting、occlusion 與 target resolution 下的角色可讀性。
5. `HUD 四區`：依左上狀態、右上地圖、左下聊天、下方中央快捷列順序檢查 node、anchor、token、狀態、文字溢出、focus 與重映射提示。
6. `target resolution screenshot`：先以 UI bundle 解析出的 target viewport 擷取 Godot frame，再以相同 scene 覆蓋 bundle 宣告的其他驗證 viewport；禁止擷取後縮放代替，並記錄檔案 checksum、scene、viewport 與 capture time。
7. `Budget results`：在每個核准 viewport 量測 bundle 宣告的 texture、記憶體、draw、frame 與 UI budget，逐項記錄限制、實測值、單位與 pass/fail。
8. `runtime error`：結束完整播放與量測後收集 importer、missing resource、script、render 與 runtime error；G6 候選必須為 `[]`，warning 則完整保留於 import report。

每一步記錄開始與結束時間、固定 bundle versions、觀察值及 pass/fail。確定性失敗保持同一輸入最多重試 5 次；耗盡後狀態為 `blocked`。

## EngineEvidence 輸出

Godot adapter 每次執行都產生完整 `EngineEvidence`，包含成功、失敗及 rollback probe；不得只留下 screenshot 或 console 摘要。

| 欄位 | Godot evidence |
| --- | --- |
| `adapter` | Godot adapter 名稱與 adapter version |
| `engine_version` | 實際 Godot 完整版本 |
| `project_revision` | 外部 Godot repo 的精確 revision 與 dirty-state 註記 |
| `bundle_versions` | sprite、environment、UI 的 `asset_id`、type、version；reference slice 的資產 identity 為 `hero_vanguard_001` |
| `import_report` | 逐檔 source/destination、checksum、importer、setting、mapping、warning、error 與結果 |
| `scene_path` | 實際載入且符合固定 tree 的驗收 scene path |
| `viewport` | target 與其他核准驗證 viewport 的 width、height、stretch/scale |
| `runtime_errors` | 完整 runtime error；通過時明寫 `[]` |
| `budget_results` | 每項 bundle 限制、Godot 實測值、單位與 pass/fail |
| `screenshots` | target-resolution frame 及其他 bundle-required viewport 的 path、checksum、capture time、scene、viewport 與 probe step |
| `visual_gate_ref` | 人工 G6 reference；候審版保留空值，人工決策後的最終 evidence 才可填入 |
| `rollback_target` | 上一個已核准 project revision、完整 bundle version set 與 scene path |

Import 或 probe 失敗時，未產生的 screenshot 明寫 `screenshots: []` 並附原因；沒有執行到的步驟也逐項標記，不得用空白掩蓋。送審 evidence 不覆寫：G6 建立後另保存引用該 decision 的最終 evidence。

## G6 畫面核准 (Frame Approval)

G6 的視覺真值是外部 Godot 專案以實際固定驗收 scene 產生的 target-resolution frame。AI concept、Blender preview、離線 render、atlas viewer、成功 import 或通過 validator 都不能替代。

人工審核前必須確認：

- 固定 Scene Tree 的所有 node 已由相符 bundle versions 載入，且 import report 無失敗。
- 八方向、五動作、pivot、障礙遮擋及 HUD 四區的 probe 全數通過。
- Screenshot 原始尺寸等於 evidence viewport 與 bundle target resolution，checksum 可重算。
- `runtime_errors` 為 `[]`，所有 budget results 以 Godot 實測並通過。
- Bundle 核准仍有效，`rollback_target` 已驗證可載入。

Human reviewer 針對精確 bundle versions、project revision、scene 與 screenshots 建立 approved 或 rejected 的 G6 `GateDecision`。AI 只能整理 evidence，不得填寫 reviewer、reviewed_at 或 decision。Approved G6 之前，Stage 06 `ProductionManifest` 維持 `review_required`，任何檔案、報告、介面或對外敘述都不得寫 `integrated`；核准後也須以 canonical `approved`／`promoted` 狀態與 `visual_gate_ref` 表達，不用模糊字樣取代 gate。

## Rollback

下列任一情況立即停止候選啟用並回到 `rollback_target`：bundle invalidated、checksum/import failure、missing resource、abort、crash、timeout、runtime error、budget failure、G6 rejected 或既有 G6 被撤回。

固定 rollback procedure：

1. 凍結失敗候選的 bundle versions、project revision、import report、runtime log、screenshots 與 G6 decision；不覆寫也不刪除。
2. 驗證 `rollback_target` 指向上一個仍有效的已核准 project revision、sprite/environment/UI bundle set 與固定驗收 scene。
3. 將 Godot activation mapping 切回該版本化資源集合；不得把舊檔複製覆寫到候選 path 來假裝同版。
4. 重新載入固定 Scene Tree，依相同八步順序執行完整 runtime probe。
5. 產生獨立 rollback `EngineEvidence`，明列原失敗 evidence reference、回復版本與 probe 結果。
6. Rollback probe 通過只證明已恢復最後已知可用版本，不會核准新候選或自動建立 G6。

同一輸入的接入錯誤最多重試 5 次；若 rollback target 不可取得或 rollback probe 失敗，狀態保持 `blocked`，明確回報 blocker 並停止後續升格。
