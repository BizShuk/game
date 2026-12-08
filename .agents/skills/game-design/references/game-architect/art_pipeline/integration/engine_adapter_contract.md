# 引擎 Adapter 契約 (Engine Adapter Contract)

本文件是 Stage 06 的引擎中立接入程序；七階段、狀態與五個介面的欄位定義仍以 [美術生產線契約](../art_pipeline_spec.md) 為單一事實來源。各引擎實作不得把自身格式反向滲入上游 bundle。

## Adapter 角色 (Adapter Role)

Adapter 位於已核准資產與實際目標引擎之間。其唯一跨階段資料方向是：Adapter 僅消費已核准的 `AssetBundle`，並只產生 `EngineEvidence`。

- Pipeline payload 只允許不可變且版本固定的 `sprite`、`environment` 與 `ui` bundle；`source_master` 不得直接進入引擎接入。
- 呼叫端必須先確認每個 bundle 對應的人工 `GateDecision` 已核准且尚未 `invalidated`，再把已核准 bundle 交給 adapter。Adapter 不把 `GateDecision` 當成另一種生產輸入，也不得建立、修改或推測人工決策。
- Adapter 不得讀取 ComfyUI workflow、prompt、model、seed、自訂節點狀態、Blender scene、材質節點、攝影機或燈光內部。若 bundle 欄位不足，結果是 `blocked`，不得回頭讀工具狀態補值。
- 引擎版本與 project revision 是執行環境脈絡，不是上游美術輸入；必須原樣記入 evidence。
- 引擎原生資源、import cache 與驗收 scene 是 adapter 的實作細節，必須被 import report 追蹤；它們不是新的跨階段介面。
- Adapter 不產生或覆寫 `ReferenceContract`、`ProductionManifest`、`AssetBundle`、`GateDecision` 或 release pointer。

## Consumes: AssetBundle

每次接入使用一組版本固定的已核准 bundle。所有決策所引用的 input version 必須與實際收到的 `bundle_version` 相同；只要其中一份不符，整次接入不得開始。

| `bundle_type` | Adapter 可讀欄位 | 接入用途 | 拒絕條件 |
| --- | --- | --- | --- |
| `sprite` | `asset_id`、`bundle_version`、`files`、`dimensions`、`pivots`、`animations`、`atlas`、`budget_results` | 建立角色、武器與動畫的引擎資源 | checksum、frame、pivot、animation 或 atlas 對照缺漏 |
| `environment` | `asset_id`、`bundle_version`、`files`、`dimensions`、`environment_parts`、`budget_results` | 建立地表、障礙、排序與遮擋資料 | world size、foot point、sorting 或 occlusion 資料缺漏 |
| `ui` | `asset_id`、`bundle_version`、`files`、`dimensions`、`ui_components`、`budget_results` | 建立四角 HUD、token 與互動狀態 | target resolution、四區元件、token 或必要狀態缺漏 |

輸入前置檢查依序為：

1. 確認三類 bundle 都已由呼叫端解析為 `approved`，且沒有上游 invalidation。
2. 固定本次 `asset_id` 與 bundle version set；後續 probe 不得悄悄換版。
3. 重新計算每個檔案 checksum，並核對 media type、dimensions 與 bundle 內部索引。
4. 確認 sprite、environment 與 UI 對同一 target resolution、座標與縮放語意相容。
5. 確認 `rollback_target` 所指的上一組已核准 bundle 與 project revision 可取得。

任一步驟失敗時不得寫入目前啟用版本；Adapter 仍須產生失敗的 `EngineEvidence`，明列檢查結果、空值欄位及 rollback target，不能以缺少成功畫面為由省略 evidence schema。

## Produces: EngineEvidence

`EngineEvidence` 是 adapter 唯一的 canonical 輸出，用來證明「哪個引擎與專案版本，實際消費哪組 bundle，產生什麼可觀察結果」。

- 成功 evidence 必須綁定精確 bundle versions、scene、viewport、實測 budget 與原始 screenshot checksum。
- 失敗 evidence 必須保留 import report、runtime errors、已完成的 probe、未執行項目及 rollback target；空集合要明寫為 `[]`，不得刪除欄位。
- 同一輸入重跑會建立新的 evidence 紀錄，不覆寫前一次失敗或候審紀錄。
- Adapter 的輸出只能支持 Stage 06 `ProductionManifest` 進入 `review_required`；G6 的 `reviewer`、`reviewed_at` 與 `decision` 只能由人工填寫。
- Evidence 通過技術檢查不等於視覺核准，也不會自行升格 release bundle。

## Import Mapping

Adapter 必須以可重現、可稽核的 mapping 把 bundle 欄位轉成引擎原生資源。引擎可選擇不同實作形式，但不得改寫來源語意。

| AssetBundle 來源 | 引擎中立 mapping 要求 | Import report 必記 evidence |
| --- | --- | --- |
| `files[path, checksum, media_type]` | 匯入版本隔離的資源位置；不得以同名檔覆寫舊核准版本 | source path、destination path、checksum、importer 與結果 |
| `dimensions` | 保留 canvas、frame、world、UI 與 target resolution 的單位 | source value、engine value、轉換比例與 rounding |
| `pivots` | 以 bundle 定義的基準點定位，不從裁切後透明邊界重算 | 每個 animation/frame 的來源 pivot 與引擎座標 |
| `animations` | 保留 action、direction、frame order、fps 與 loop | 建立的 animation name、frame count、fps 與 loop |
| `atlas` | 依原始 frame 對照切分 region，不以視覺推測排列 | atlas page、region、trim、rotation 與 frame 對照 |
| `environment_parts` | 映射地表、障礙、foot point、sorting 與 occlusion | resource、placement、draw order 與遮擋設定 |
| `ui_components` | 映射四角 HUD、design token、anchor、狀態與 focus 語意 | component、node/resource、token source 與狀態覆蓋 |
| `budget_results` | 將已驗證限制帶入 runtime 比對，不另造隱含預設 | 限制值、實測值、單位與 pass/fail |

固定接入順序為：驗證 bundle → 匯入版本化資源 → 建立驗收 scene → 執行 runtime probe → 產生 `EngineEvidence`。任一 mapping 需要 ComfyUI 或 Blender 專有資料才能完成時，該 bundle 即不完整，流程停在 `blocked`。

## Runtime Probe

每個 adapter 都必須提供可重複執行的驗收 probe，至少覆蓋下列觀察面：

1. 所有來源檔案可載入，import mapping 與 checksum 對應完整。
2. 八方向與五動作均能由 bundle 宣告的名稱與順序播放。
3. Pivot 在 frame、方向與動作切換時保持角色腳點及武器對位。
4. 角色與障礙的前後遮擋、sorting 與地表位置符合 environment bundle。
5. 左上狀態、右上地圖、左下聊天、下方中央快捷列均使用 UI bundle token 並保持可讀。
6. 實際 viewport 先使用 bundle 解析出的 target resolution，再覆蓋 bundle 宣告的其他驗證 viewport；screenshot 不得以事後縮放代替。
7. 實測記憶體、texture、draw、frame 或其他已宣告 budget，逐項與 bundle 限制比對。
8. Runtime error、warning、missing resource 與 importer 訊息全數收集；G6 候選的相關 runtime error 必須為零。

Probe 必須記錄步驟名稱、開始與結束時間、實際輸入版本及 pass/fail。確定性檢查失敗時不得進入 G6；同輸入最多重試 5 次，耗盡後標記 `blocked`。

## Evidence Contract

下表是每份 evidence 必須回填的 canonical 欄位與完整性規則，不另建立平行 schema：

| EngineEvidence 欄位 | 必記內容 | 完整性規則 |
| --- | --- | --- |
| `adapter` | Adapter 名稱與 adapter version | 能唯一識別實作與 mapping 規則 |
| `engine_version` | 實際執行的 engine version | 不得只寫 major 或預期版本 |
| `project_revision` | 實際 project revision 與必要的 dirty-state 註記 | 必須可重建本次 scene 與 adapter |
| `bundle_versions` | 本次 sprite、environment、UI 的 `asset_id`、type 與 version | 必須等於 probe 固定的輸入集合 |
| `import_report` | 每個檔案的來源、目的、checksum、mapping、warning、error 與結果 | 成功及失敗項目都保留 |
| `scene_path` | 實際驗收 scene | 必須指向本次 probe 載入的 scene |
| `viewport` | target 與其他核准驗證 viewport 的 width、height、scale/stretch | 每個紀錄都必須對應 screenshot 的原始 capture |
| `runtime_errors` | 完整 runtime error 集合 | 無錯誤時明寫 `[]`，不得省略 |
| `budget_results` | 每項限制、實測值、單位與 pass/fail | 只寫預期值不算 evidence |
| `screenshots` | 檔案、checksum、capture time、scene、viewport 與 probe step | 至少包含送審的 target-resolution frame，並覆蓋 bundle 要求的其他 viewport；失敗時可為 `[]` 並註明原因 |
| `visual_gate_ref` | 人工 G6 `GateDecision` reference | 候審版欄位存在但為空；只有人工決策後的最終 evidence 可引用實際 G6 |
| `rollback_target` | 上一個已核准 project revision、bundle version set 與 scene | 必須在接入前驗證可取得；這也是文字所稱的 rollback target |

送審 evidence 與人工 G6 決策都保持不可變：送審時 `visual_gate_ref` 尚未填入，所屬 Stage 06 `ProductionManifest` 為 `review_required`；人工建立 G6 `GateDecision` 後，另保存引用該決策的最終 evidence 紀錄，不回寫覆蓋送審原件。

## G6 視覺核准 (Visual Approval)

只有實際目標引擎在 target resolution 呈現的 frame 能完成 G6。Blender preview、離線 render、AI concept、bundle validator、import 成功或單元測試都不能替代。

送人工 G6 前必須同時成立：

- Import report 沒有失敗或未解決的 mapping 漂移。
- Bundle versions 仍是已核准且未失效的固定集合。
- Runtime probe 全部通過，相關 `runtime_errors` 為 `[]`。
- 所有 budget result 都有實測值並通過已核准限制。
- Screenshots 來自 evidence 所記的 scene 與 viewport，checksum 可驗證。
- Rollback target 已驗證可回復。

人工 reviewer 以實際 `EngineEvidence` revision 作為 `input_version`，並在 evidence refs 引用本次 bundle versions、reports 與 screenshots，填寫 approved 或 rejected 的 G6 `GateDecision`。AI 與 adapter 只能整理材料，不能填 `reviewer`、`reviewed_at` 或 `decision`。只有 approved G6 被 `visual_gate_ref` 引用後，外部 orchestration 才可進行升格；adapter 本身不得宣稱整合完成。

## 失敗與回滾 (Failure & Rollback)

| 觸發 | 必留 evidence | 回滾動作 |
| --- | --- | --- |
| Bundle 未核准、版本不符、checksum 或 schema 失敗 | 失敗 import report、固定輸入 versions、未執行 probe、rollback target | 不改目前啟用版本，狀態轉為 `validation_failed` 或 `blocked` |
| Importer error、missing resource、abort、crash 或 timeout | Engine/project version、完整 log、已匯入資源清單、runtime errors | 停用候選 mapping，切回上一個已核准 project revision 與 bundle set |
| Pivot、遮擋、HUD、screenshot 或 budget probe 失敗 | 失敗步驟、實測值、可取得的 screenshot 與 log | 不送 G6；同輸入最多重試 5 次，之後 `blocked` |
| G6 rejected 或既有核准被人工撤回 | 被否決 `GateDecision`、原 EngineEvidence、reason | 保留候選供復盤，將 activation 指回 `rollback_target` |
| 上游核准版本 invalidated | 受影響 bundle versions 與最早失效 stage | 不重用舊 G6，切回仍有效的上一組核准版本並由最早受影響 stage 重跑 |

Rollback 必須遵守：

1. `rollback_target` 只能指向先前通過人工 gate、仍未失效且可取得的 project revision 與完整 bundle version set。
2. 已核准 bundle、失敗 evidence、log 與 screenshot 一律不覆寫、不刪除。
3. 切回後重新載入同一驗收 scene，執行相同 runtime probe，產生一份獨立的 rollback `EngineEvidence`。
4. Rollback probe 失敗時維持 `blocked` 並明列 blocker；不得繼續嘗試更新版本或假稱已恢復。
5. Rollback 只恢復最後已知可用版本，不會自動建立新的 G6 核准。

## 新增其他引擎 Adapter 的規則

新增 adapter 前須以本契約作 conformance checklist，且不得修改既有 `AssetBundle` 語意來配合引擎：

1. 文件明列 adapter 名稱、版本、支援的 bundle type、引擎版本範圍與 project revision 取得方式。
2. 唯一 pipeline 輸入仍是已核准 `AssetBundle`，唯一 canonical 輸出仍是 `EngineEvidence`；引擎內部資源只出現在 import report。
3. 不讀 ComfyUI、Blender 或其他來源工具的私有狀態；資料不足時回報 `blocked`。
4. Mapping 必須保留 checksum、dimensions、pivot、animation、atlas、environment、UI 與 budget 語意，並可重跑得到相同對照。
5. 實作與 [Godot 接入流程](godot_pipeline.md) 使用同級 runtime probe、target-resolution screenshot、零相關 runtime error 與人工 G6 門檻。
6. 寫入候選資源前先驗證 rollback target；G6 前不切換 release pointer，也不覆寫上一版。
7. Conformance evidence 必須包含完整成功案例與至少一個 import failure、runtime failure 及 rollback probe，不能只提供 mapping 表。
