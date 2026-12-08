# 美術生產線契約 (Art Pipeline Contract)

## 成果與邊界 (Outcome & Boundary)

本文件是遊戲美術生產線的單一事實來源 (Single Source of Truth, SSOT)，唯一擁有七階段生命週期、五個跨階段介面、共用狀態、G1-G6、失效傳播、升格、回滾與驗收規則。其他文件只能引用這些名稱與規則，並補充特定程序或範例，不得另建平行契約。

生產線以同一個 `asset_id` 串接概念、來源、bundle、人工決策與引擎證據。`完成 (complete)` 的意義依階段區分：Phase 1 只代表文件契約通過書面驗收；Phase 2 必須有實際目標引擎畫面、零相關 runtime error、符合預算的證據與人工 G6 核准。

| 邊界 | 本輪規則 |
| --- | --- |
| `In scope` | Reference contract、本地 AI 探索、預渲染 2.5D、2D 精靈圖與環境、經典四角 HUD、引擎中立 adapter、Godot 第一個 adapter、逐 gate 人工核准、3D bridge |
| `Out of scope` | 在本 repo 建立圖片、模型、workflow、script、Godot code、可執行專案、完整 3D runtime asset，或宣稱正式資產已完成 |
| 媒介與工具 | 固定 2D 優先及預渲染 2.5D；核心不綁定引擎或模型供應商，Godot 是第一個 adapter |
| UI 範圍 | 固定經典四角 HUD：左上狀態、右上地圖、左下聊天、下方中央快捷列 |
| Release 表達 | `07_release_bundle` 只建立 release stage 的 `ProductionManifest`，不新增第六個介面 |

## 不變量 (Invariants)

1. 同一資產從 `ReferenceContract` 到 `EngineEvidence` 必須使用同一個不可變 `asset_id`；reference vertical slice 固定使用 `hero_vanguard_001`。
2. 每個 stage 的 canonical input 只能引用已核准且未失效的上游版本，gate decision 必須對應目前輸入版本。
3. 檔案、schema、hash、尺寸、pivot、atlas 或預算等確定性檢查失敗時，不得進入人工 gate。
4. 人工核准不得由 AI 填寫、推測、自動繼承或以模型分數替代；AI 只能整理候選與 evidence。
5. `ReferenceContract` 或任何已核准上游版本改變時，所有 downstream 產物與舊 gate reference 都必須標記 `invalidated`。
6. 任何生成輸出都必須保存來源、workflow、seed、model、工具版本與輸入 hash；缺少任一追溯資料即為 `blocked`。
7. 正式 bundle 與 decision 都採不可變版本；新版本不得覆寫上一個已核准版本或被否決的 evidence。
8. 只有實際目標引擎 presented frame 能完成視覺整合 gate；概念圖、Blender preview、離線 render、契約或格式檢查都不能替代 G6。
9. `07_release_bundle` 不新增 gate，只能引用與目前輸入版本一致的 G1-G6 核准紀錄。
10. 通用 pipeline 不依賴 Lineage 專有名稱、數值或玩法規則；個案只可單向引用本契約。
11. `two_d_vertical_slice.md` 的 frame、fps、loop 與其他具體取值只屬範例，不得升格成所有遊戲的預設值。

## 七階段與 Gate (Stages & Gates)

每個 stage 都以自己的 `ProductionManifest` 記錄目前輸入、輸出與狀態。G1-G6 都是人工 gate；`GateDecision.input_version` 必須精確對應受審輸入，不能套用到修訂後版本。

### 01_reference_contract — G1

| 項目 | 契約 |
| --- | --- |
| Canonical input | 使用者目標、玩法需求、target resolution、平台限制與智財權利邊界 |
| Output | 具不可變 `asset_id` 與明確 `revision` 的 `ReferenceContract`；G1 核准後才成為下游輸入 |
| 確定性檢查 | 所有必要欄位存在；camera、silhouette、palette、material、background、UI token、budgets 與 rights 沒有互相衝突 |
| 人工 gate | `G1 契約核准`：reviewer 對目前 contract revision 作 approved 或 rejected 決策 |
| Failure | 缺欄位或規則衝突為 `validation_failed`；權利邊界不明為 `blocked`；人工否決為 `rejected` |
| Rollback | 保留上一個已核准 revision；若修改已核准契約，從最早受影響 stage 起將 downstream 標記 `invalidated` |

### 02_ai_exploration — G2

| 項目 | 契約 |
| --- | --- |
| Canonical input | 已通過 G1 的 `ReferenceContract` 與鎖定的 workflow inputs |
| Output | 概念候選、候選輸出 hash 與記錄完整 provenance 的 `ProductionManifest` |
| 確定性檢查 | workflow、seed、model、工具版本、input hashes、outputs 與 provenance 齊全；候選未改寫 `must_match` |
| 人工 gate | `G2 概念核准`：人工只對目前候選版本與輸入 contract revision 作決策 |
| Failure | 缺 provenance 或工具不可用為 `blocked`；格式或 hash 錯誤為 `validation_failed`；視覺不符為 `rejected` |
| Rollback | 回到上一個已核准 G2 候選；若無既有版本，保留 G1 contract 並重新建立候選版本，不覆寫失敗輸出 |

### 03_source_master — G3

| 項目 | 契約 |
| --- | --- |
| Canonical input | 已通過 G2 的概念版本，以及 `ReferenceContract` 鎖定的世界尺度、攝影機、燈光、色彩管理與透明背景 |
| Output | 包含角色、武器、骨架、材質、攝影機與燈光的 `source_master` 類型 `AssetBundle`，先提供單方向待機 probe |
| 確定性檢查 | bundle files 與 checksum 完整；世界尺度、攝影機、燈光、材質綁定及透明輸出符合 contract |
| 人工 gate | `G3 主體核准`：人工核准單方向待機 probe 後，才可展開八方向與五動作 |
| Failure | 檔案、hash、尺度或輸出檢查失敗為 `validation_failed`；工具或來源缺失為 `blocked`；主體視覺不符為 `rejected` |
| Rollback | 回到上一個已核准 source master；若無既有版本，回到 G2 核准概念並重建，不提前展開 Stage 04 |

### 04_sprite_production — G4

| 項目 | 契約 |
| --- | --- |
| Canonical input | 已通過 G3 的 source master、八方向與五動作清單，以及核准的環境對比與排序條件 |
| Output | `sprite` 與 `environment` 類型 `AssetBundle`，包含方向影格、動畫、atlas、地表、障礙、pivot 與 budget results |
| 確定性檢查 | 方向固定為 `n、ne、e、se、s、sw、w、nw`；動作固定為 `idle、walk、attack、hit、death`；canvas、透明邊界、pivot、命名、atlas 對照、checksum、遮擋與預算皆通過 |
| 人工 gate | `G4 動畫核准`：人工審查動畫可讀性；若 release 包含 environment bundle，decision evidence 同時引用環境遮擋、排序、光影與角色可讀性檢查 |
| Failure | frame、pivot、atlas、環境排序或預算錯誤為 `validation_failed`；輸出缺失為 `blocked`；動畫或環境可讀性不符為 `rejected` |
| Rollback | 回到上一個已核准 sprite/environment bundle；source master 改變時，所有 Stage 04 及 downstream 輸出失效並由本 stage 重跑 |

### 05_ui_production — G5

| 項目 | 契約 |
| --- | --- |
| Canonical input | 已通過 G1 的 reference、已通過 G4 的 sprite/environment bundles，以及 contract 中的 UI tokens |
| Output | `ui` 類型 `AssetBundle`，包含左上狀態、右上地圖、左下聊天、下方中央快捷列與其互動狀態 |
| 確定性檢查 | target resolution、縮放、文字溢出、按鍵重映射、色盲辨識，以及 `default`、`hover`、`pressed`、`disabled`、`selected`、`warning`、`error`、`keyboard_focus` 狀態皆有對應；budget results 通過 |
| 人工 gate | `G5 介面核准`：人工對目前 UI bundle、reference revision 與 sprite version 作決策 |
| Failure | token、狀態、版面或預算檢查失敗為 `validation_failed`；必要輸出缺失為 `blocked`；視覺或可用性不符為 `rejected` |
| Rollback | 回到上一個已核准 UI bundle；reference、sprite 或 UI token 改變時使本 stage 與 downstream 失效 |

### 06_engine_integration — G6

| 項目 | 契約 |
| --- | --- |
| Canonical input | 所有已核准且未失效的 `AssetBundle`、引擎中立 adapter contract 與目標引擎專案 revision |
| Output | 記錄匯入報告、scene、runtime errors、screenshots、budgets、G6 reference 與 rollback target 的 `EngineEvidence` |
| 確定性檢查 | bundle checksum 與版本一致；import report 完整；scene 可載入；相關 runtime error 為零；budget results 符合 `ReferenceContract` |
| 人工 gate | `G6 畫面核准`：reviewer 必須查看實際目標解析度的 Godot presented frame，不能以離線 render 或測試結果代替 |
| Failure | 匯入、scene、runtime 或預算錯誤為 `validation_failed`；引擎或專案不可用為 `blocked`；實際畫面不符為 `rejected` |
| Rollback | 依 `EngineEvidence.rollback_target` 切回上一個已核准 bundle 組合，保留失敗 evidence；上游 bundle 改變時舊 G6 失效 |

### 07_release_bundle — references G1-G6

| 項目 | 契約 |
| --- | --- |
| Canonical input | 與目前 versions 精確一致、狀態為 approved 且未失效的 G1-G6 `GateDecision`、`AssetBundle` 與 `EngineEvidence` |
| Output | release stage 的不可變 `ProductionManifest`，引用所有實際 bundle versions、G1-G6 decisions 與 engine evidence |
| 確定性檢查 | G1-G6 全數存在且 `approved`；input versions、checksums、provenance、budget results 與 rollback target 一致；無 `invalidated` input |
| Gate reference | 不新增 G7 或新的 `GateDecision`；只驗證並引用既有人工 G1-G6 核准紀錄 |
| Failure | 缺 reference、版本不符或 checksum 錯誤為 `validation_failed`；任一 decision 缺失、非 approved 或已失效為 `blocked` |
| Rollback | release 故障時保留本 manifest 並標記 `rolled_back`，將 release 指標切回上一個已核准 manifest 及其 `rollback_target` |

## 五個跨階段介面 (Cross-Stage Interfaces)

本節是五個介面的唯一 definition owner。其他文件只能使用完全相同的介面名稱並引用本節；不得另加第六個介面。`07_release_bundle` 以 release stage 的 `ProductionManifest` 表達。

### ReferenceContract

用途：定義「要做什麼」與允許的視覺變動，避免輸出完成後才重新討論方向。

| 必要欄位 | 說明 |
| --- | --- |
| `asset_id` | 不可變識別碼，跨所有 stage 沿用 |
| `revision` | 契約修訂號；改變即使 downstream invalidated |
| `gameplay_role` | 玩家在實際玩法中如何辨識與使用此資產 |
| `camera` | 投影、角度、距離、朝向與 target resolution |
| `silhouette` | 在目標尺寸必須保留的輪廓特徵 |
| `palette` | 主色、輔色、對比與禁用色 |
| `material` | 表面語言與禁止的質感 |
| `background` | 驗收背景、地表及環境對比條件 |
| `ui_tokens` | HUD 色彩、字級、間距、邊框與狀態 token |
| `budgets` | 尺寸、影格、atlas、記憶體與效能限制 |
| `must_match` | 不得漂移的視覺條件 |
| `flexible` | 可由 AI 或製作者探索的條件 |
| `out_of_scope` | 本版本明確不做的內容 |
| `rights` | 原創性、來源與禁止參考項目 |

### ProductionManifest

用途：保存資產目前 stage、state 與可重現來源；所有 stage 都建立自己的版本，release 也使用本介面。

| 必要欄位 | 說明 |
| --- | --- |
| `asset_id` | 與 `ReferenceContract.asset_id` 相同的不可變識別碼 |
| `manifest_version` | manifest 的不可變版本 |
| `stage_id` | 七個 exact stage identifier 之一 |
| `state` | 本文件共用狀態機中的目前狀態 |
| `parent_version` | 實際消費的上一個核准 manifest 或 bundle version |
| `toolchain` | 工具名稱、版本與必要環境識別 |
| `workflow` | workflow identity 與版本；不適用的 stage 仍保留欄位並記錄原因 |
| `seed` | 生成 seed；不適用時保留欄位並記錄原因 |
| `model` | 模型 identity 與版本或 checksum；不適用時保留欄位並記錄原因 |
| `input_hashes` | 所有實際輸入的 hash 對照 |
| `outputs` | 本 stage 產出路徑、版本或 identity |
| `provenance` | 來源、命令、時間與執行環境等追溯記錄 |
| `gate_decision_ref` | 對目前 input version 的人工 decision reference；Stage 07 引用 G1-G6 集合 |
| `invalidated_at` | 上游改變造成失效的時間；未失效時保留空值 |

### AssetBundle

用途：以引擎中立方式描述可交付檔案；adapter 只消費本介面，不讀 ComfyUI 或 Blender 專有狀態。

| 必要欄位 | 說明 |
| --- | --- |
| `asset_id` | 與上游契約相同的不可變識別碼 |
| `bundle_version` | bundle 的不可變版本 |
| `bundle_type` | 本輪只允許 `source_master`、`sprite`、`environment`、`ui` |
| `files[path, checksum, media_type]` | 每個檔案的相對路徑、checksum 與媒體類型 |
| `dimensions` | canvas、texture、tile 或 UI 尺寸資料 |
| `pivots` | 角色腳點、物件基準點或不適用的明確記錄 |
| `animations` | 動作、方向、frame、fps 與 loop metadata |
| `atlas` | atlas layout 與原始 frame 對照 |
| `environment_parts` | 地表、障礙、遮擋區、排序與光影 metadata |
| `ui_components` | HUD 元件、token 與互動狀態 metadata |
| `budget_results` | 尺寸、記憶體、效能與其他 contract budget 的檢查結果 |

未來 3D 擴充不得改變既有 `bundle_type` 的語意；新增能力必須保持目前 consumer 可區分且不把 2D bundle 當成 3D runtime asset。

### GateDecision

用途：記錄人工核准或否決，建立不可由 AI 推測的升格權限。

| 必要欄位 | 說明 |
| --- | --- |
| `gate_id` | `G1` 至 `G6` 之一；Stage 07 不建立新 gate |
| `asset_id` | 受審資產的不可變識別碼 |
| `input_version` | reviewer 實際審查的 contract、candidate、bundle 或 evidence version |
| `reviewer` | 實際人工 reviewer；AI 不得填寫或推測 |
| `reviewed_at` | 人工完成審查的時間；AI 不得填寫或推測 |
| `decision` | 只允許 `approved` 或 `rejected`；AI 不得填寫或推測 |
| `evidence_refs` | reviewer 實際使用的畫面、報告、檢查結果或其他 evidence |
| `reason` | 核准或否決理由 |
| `revision_boundary` | 本決策適用的最大輸入範圍；輸入改版後不得沿用 |

### EngineEvidence

用途：證明 adapter 與實際目標引擎已消費核准 bundles，並保存視覺 gate 與回滾所需證據。

| 必要欄位 | 說明 |
| --- | --- |
| `adapter` | 使用的引擎 adapter identity 與版本 |
| `engine_version` | 實際執行的引擎版本 |
| `project_revision` | 驗收場景所在外部專案 revision |
| `bundle_versions` | 實際匯入的所有 bundle versions |
| `import_report` | 匯入 mapping、警告、錯誤與結果 |
| `scene_path` | 實際執行的驗收 scene 路徑 |
| `viewport` | target resolution、縮放與顯示條件 |
| `runtime_errors` | 與本次整合相關的 runtime error 清單；G6 核准時必須為零 |
| `budget_results` | 實機量測與 `ReferenceContract.budgets` 對照 |
| `screenshots` | 實際目標解析度 presented frame references |
| `visual_gate_ref` | 對目前 evidence version 的人工 G6 decision reference |
| `rollback_target` | 故障時可切回的上一個已核准 bundle 組合或 release manifest |

## 共用狀態機 (Shared State Machine)

所有 `ProductionManifest.state` 只使用以下轉移：

```text
planned → running → review_required → approved → promoted
running → validation_failed → running | blocked
review_required → rejected → running
approved → invalidated
promoted → rolled_back
```

| 狀態 | 語意與限制 |
| --- | --- |
| `planned` | 已識別 stage 與 canonical input，尚未產生輸出 |
| `running` | 只處理鎖定的 input versions；重試也不得暗中換輸入 |
| `validation_failed` | 確定性檢查未通過，不得建立人工 review 請求 |
| `review_required` | 確定性檢查已通過，等待真人對目前 input version 決策 |
| `approved` | 已有明確人工 `GateDecision`；Stage 07 不新增 decision，只能驗證既有 G1-G6 |
| `promoted` | 下一個 stage 或 release 指標已消費該核准版本 |
| `blocked` | 重試耗盡、缺 provenance、缺權限或工具不可用，停止目前 stage |
| `rejected` | 真人否決目前版本；保存 evidence，以新候選版本回到 `running` |
| `invalidated` | 上游 revision 改變，舊 decision 不得套用；由最早受影響 stage 重跑 |
| `rolled_back` | 已升格版本發生引擎或發布故障，release 指標已切回 `rollback_target` |

`review_required → approved` 與 `review_required → rejected` 只能來自實際人工 decision。Stage 07 不產生新的 `GateDecision`；其 release manifest 只能在確定性驗證證明所引用的 G1-G6 都是目前版本的人工 `approved` 紀錄後進行升格。

## 失敗、失效與回滾 (Failure, Invalidation & Rollback)

| 狀態 | 觸發 | 必要處理 |
| --- | --- | --- |
| `validation_failed` | 檔案、schema、hash、尺寸、pivot、atlas、狀態或預算檢查失敗 | 不送人工 gate；保持同一輸入重試，最多 5 次 |
| `blocked` | 重試耗盡、缺 provenance、缺權限、工具或外部專案不可用 | 停止目前 stage，記錄明確 blocker，不升格 |
| `rejected` | 人工判定視覺或功能不符 | 保存被否決版本與 evidence，建立新候選版本，不覆寫原紀錄 |
| `invalidated` | `ReferenceContract` 或已核准上游版本改變 | downstream 全部 stale；舊 gate reference 不可沿用，由最早受影響 stage 重跑 |
| `rolled_back` | 引擎整合或 release 後出現 error、abort、crash、timeout 或人工撤回 | 保留故障 evidence，依 `rollback_target` 切回上一個已核准版本 |

失效傳播依賴實際輸入版本，不以檔名或近似內容判定：

| 改變來源 | 最早必須重跑的 downstream |
| --- | --- |
| `ReferenceContract.revision` | `02_ai_exploration`，並使 Stage 02-07 既有輸出失效 |
| G2 核准概念版本 | `03_source_master`，並使 Stage 03-07 既有輸出失效 |
| G3 source master version | `04_sprite_production`，並使 Stage 04-07 既有輸出失效 |
| G4 sprite/environment bundle version | `05_ui_production`；Stage 05-07 既有輸出依實際引用關係失效 |
| G5 UI bundle version | `06_engine_integration`，並使 Stage 06-07 既有輸出失效 |
| adapter、engine project revision 或 G6 evidence version | `06_engine_integration`，並使舊 G6 與 Stage 07 manifest 失效 |

同一視覺方向連續兩次重大否決時，停止增加細節，回到 `ReferenceContract` 檢查 camera、silhouette、lighting、palette、material、background 或平台選擇。回滾只移動版本指標，不刪除被否決、失效或故障的 manifest、bundle、decision 與 evidence。

## 升格規則 (Promotion Rules)

1. 只有狀態為 `approved`、確定性檢查通過且上游未失效的版本可以升格；`GateDecision.input_version` 必須與目前輸入完全一致。
2. 生成 stage 的 workflow、seed、model、toolchain、input hashes、outputs 與 provenance 必須完整；任何缺漏都使 stage `blocked`。
3. `AssetBundle` 的檔案 checksum、metadata 與 budget results 必須對應同一 bundle version，不得混用不同核准版本。
4. AI 可以準備 review package，但不能填寫、推測或自動繼承 `reviewer`、`reviewed_at`、`decision`。
5. 新核准版本以新 version 升格，不覆寫上一個核准版本；被否決與失效 evidence 永久保留供追溯。
6. Stage 06 只有在實際目標引擎 presented frame、相關 runtime error 為零、budget results 通過且真人核准 G6 後才能升格。
7. Stage 07 不建立 G7；release `ProductionManifest` 必須引用與目前輸入一致的 G1-G6、所有 bundle versions、`EngineEvidence` 與 `rollback_target`。
8. `promoted` 表示下游或 release 指標已消費核准版本，不表示未執行的後續 stage 自動核准。

## Phase 1 文件驗收 (Documentation Acceptance)

Phase 1 只有在下列條件逐項具備證據後，才能標記為 `verified documentation`：

| 驗收項目 | 通過條件 |
| --- | --- |
| 結構 | 目標知識域的所有規劃文件存在，且每份都含實際 procedure、gate、失敗與交叉引用，不是空骨架 |
| Lifecycle | 七個 stage 各有 canonical input、output、gate 或 gate reference、failure 與 rollback |
| Interfaces | 只有本文件以同級 definition heading 定義五個介面；其他文件使用完全相同名稱並引用本節 |
| Identity | 範例以 `hero_vanguard_001` 貫穿 `ReferenceContract`、`ProductionManifest`、`AssetBundle`、`GateDecision` 與 `EngineEvidence` |
| 3D boundary | 3D bridge 只定義 source master 重用與下一輪條件，不宣稱完整 3D pipeline |
| Links | 所有新增 Markdown 的本地相對連結都能解析到實際 target |
| Format | 沒有粗體語法、未決標記或未加雙引號的 Mermaid edge label |
| Canonical sync | `README.md` 與 `AGENTS.md` 的結構、owner、依賴方向與實際 `lineage/` 路徑一致 |
| Scope | 最終 diff 只含本提案與直接同步文件，不包含使用者既有刪除或其他未追蹤專案 |

文件驗收只證明契約可讀、可追溯且內部一致；它不證明工具可執行、資產已生成或視覺已整合。

## Phase 2 實機驗收 (Runtime Acceptance)

Phase 2 必須在使用者指定的外部引擎 repo 以實際輸出驗證：

1. ComfyUI workflow JSON、seed、model、節點版本、輸入 hash 與輸出 hash 可追溯。
2. Blender 能以鎖定攝影機與燈光批次輸出八方向乘五動作。
3. Canvas、透明邊界、pivot、動畫命名、atlas 與 manifest 通過確定性 validator。
4. Godot adapter 建立完整 `SpriteFrames`、`AnimatedSprite2D`、四角 HUD 與單一驗收場景。
5. 實際場景能播放五動作、切換八方向，並顯示角色、武器、地表、障礙與四角 HUD。
6. 相關 runtime error 為零，且實測 budget results 符合 `ReferenceContract`。
7. 實際 Godot target-resolution presented frame 取得真人 G6 核准。
8. 故障時可依 `rollback_target` 切回上一個已核准 bundle 組合，且故障 evidence 仍可追溯。

上述八項未全部通過前，不得宣稱資產已接入引擎、視覺整合完成或 release 可用。

## Canonical Ownership

| 知識 | Canonical owner |
| --- | --- |
| 七階段、五介面、狀態、gate、失敗、升格、回滾與驗收 | 本文件 [`art_pipeline_spec.md`](art_pipeline_spec.md) |
| 視覺語言、brief 與 G1 procedure | [`concept/reference_contract.md`](concept/reference_contract.md) |
| AI、預渲染、動畫、環境與 UI 工具 procedure | [`production/`](production/) |
| 引擎中立交接 | [`integration/engine_adapter_contract.md`](integration/engine_adapter_contract.md) |
| Godot 第一個 adapter | [`integration/godot_pipeline.md`](integration/godot_pipeline.md) |
| 具體範例數值與 G1-G6 walkthrough | [`examples/two_d_vertical_slice.md`](examples/two_d_vertical_slice.md) |
| 3D 下一階段邊界 | [`evolution/three_d_bridge.md`](evolution/three_d_bridge.md) |
| 子域與閱讀導覽 | [`../README.md`](../README.md) 與 [`README.md`](README.md) |
| 知識庫定位與技術結構 | [`../README.md`](../README.md) 與 [`../AGENTS.md`](../AGENTS.md) |
| 決策理由、驗證 evidence 與反例 | [`../docs/memory/2026-07-19-game_art_pipeline.md`](../docs/memory/2026-07-19-game_art_pipeline.md) |
| 尚未執行的外部 Godot 與完整 3D 工作 | [`../README.todo`](../README.todo) |

依賴方向固定為 [`../lineage/`](../lineage/) 可單向引用通用 pipeline；本文件不得反向依賴 Lineage 專有規則。若 procedure、adapter 或範例與本文件的全域契約衝突，以本文件為準並修正非 canonical owner。
