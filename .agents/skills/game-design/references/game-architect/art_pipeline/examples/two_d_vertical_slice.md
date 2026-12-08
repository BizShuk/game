# 2D 整合縱切片：邊境先鋒 (2D Vertical Slice: Frontier Vanguard)

## 範例目的 (Example Purpose)

本文件以 `hero_vanguard_001` 示範同一資產如何依序通過 G1-G6，並由五個跨階段介面串成可重現的 2D 生產 walkthrough。介面欄位、狀態與升格規則以[美術生產線契約](../art_pipeline_spec.md)為唯一 owner；本文件只擁有「邊境先鋒」的具體範例值，不把 frame、fps、pivot 或 palette 升格為其他遊戲的預設值。

這是 `Phase 1` 文件範例，不代表圖片、Blender source、ComfyUI workflow、Godot 專案、人工 `GateDecision` 或實機 `EngineEvidence` 已存在。Phase 2 執行時必須依序使用下列 owner：

1. [參考契約](../concept/reference_contract.md)與[本地 AI 編排](../production/ai_orchestration.md)。
2. [預渲染精靈圖](../production/render_to_sprite.md)、[動畫與圖集](../production/animation_and_atlas.md)及[環境資產](../production/environment_assets.md)。
3. [UI 介面系統](../production/ui_interface_system.md)。
4. [引擎 Adapter 契約](../integration/engine_adapter_contract.md)與 [Godot 接入流程](../integration/godot_pipeline.md)。

`hero_vanguard_001` 是原創近戰探索者「邊境先鋒」，攜帶一件單手武器。最終媒介為 2D 等角精靈圖 (isometric sprite)，source master 則採預渲染 2.5D (render-to-sprite)。

## G1 ReferenceContract

`ReferenceContract` 實例固定為 `hero_vanguard_001@r1`：

| 欄位 | `hero_vanguard_001@r1` 範例值 |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `revision` | `r1` |
| `gameplay_role` | 玩家控制的原創近戰探索者；以單手武器、穩定腳點與清楚攻擊輪廓支援移動及近戰辨識 |
| `camera` | Orthographic；yaw `45°`；pitch `35.264°`；target viewport `1920×1080`，另驗 `1280×720` UI scale |
| `silhouette` | 頭、持武器手、單手武器、軀幹與雙腳在 `128×128 px` canvas 仍須分離可辨；任何方向不得被披掛或背景吞沒 |
| `palette` | brass `#C9A55C`、teal `#315D58`、danger `#B74751`、mana `#3E7FAB`、panel `#111827` |
| `material` | brass 只表達金屬意圖、teal 表達布料與皮革層次；禁止鏡面高光抹除輪廓或加入未核准材質語言 |
| `background` | 一種 `128×64 px` 等角地表，以及一個具 footprint、occlusion region、y-sort origin 的石柱；角色須在兩者前後保持可讀 |
| `ui_tokens` | 左上狀態、右上小地圖、左下聊天、下方中央快捷列；沿用上述 palette 與互動狀態語意 |
| `budgets` | frame canvas `128×128 px`；foot pivot `[64,104]`；atlas 不超過 `2048×2048`，locomotion 與 combat 分包；目標 viewport 如 `camera` 欄位 |
| `must_match` | 原創近戰探索者、一件單手武器、2D 等角輸出、固定 camera、八方向、五動作、foot pivot、四角 HUD 與指定 palette |
| `flexible` | 臉部細節、布料分片、護甲刮痕、石柱表面細節及不破壞輪廓的裝飾 |
| `out_of_scope` | 敵人、NPC、換裝、技能 VFX、多場景、完整 3D runtime asset、戰鬥 hitbox 與自動發布 |
| `rights` | 角色、武器、地表、石柱與 HUD 均須原創；禁止臨摹、輸入或交付既有遊戲資產，所有來源與生成紀錄可追溯 |

G1 的確定性檢查確認必要欄位、固定值、權利聲明及 `revision` 均存在；通過只會進入 `review_required`，不等於核准。G1 `GateDecision` 必須綁定 `asset_id: hero_vanguard_001`、`input_version: ReferenceContract@r1` 與本節 evidence；`reviewer`、`reviewed_at`、`decision`、`reason` 只能由人類審閱者在 Phase 2 實際填寫。若人類選擇 `rejected`，先修訂 `ReferenceContract`，不得進入 G2。

## G2 AI Candidate Batch

只有實際取得 G1 `approved` 的 `hero_vanguard_001@r1` 才能成為候選批次輸入。固定提示段鎖定角色、武器、camera、silhouette、palette、材質邊界與 rights；可探索段只容許 `flexible` 欄位。候選圖是比較用輸出，不是 `AssetBundle`，也不得直接送往 G3。

G2 的 `ProductionManifest` 範例映射如下；表格描述執行時必須記錄的值，不預造不存在的工具證據：

| 欄位 | `hero_vanguard_001` G2 記錄規則 |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `manifest_version` | 首批候選使用不可覆寫的 `g2-v1`；重跑建立新版本 |
| `stage_id` | `02_ai_exploration` |
| `state` | `planned → running → review_required`；只有人類 G2 核准後才可成為 `approved` |
| `parent_version` | 實際已核准的 `ReferenceContract@r1` G1 decision reference |
| `toolchain` | Phase 2 實際使用的 ComfyUI、節點與工具版本或 checksum |
| `workflow` | 版本化 workflow JSON 的路徑、版本與 checksum |
| `seed` | 每張候選的實際 seed；不得用未執行的示意值代替 |
| `model` | 實際 model 名稱、版本及 checksum；不得只記 provider 名稱 |
| `input_hashes` | 核准契約、固定提示、可探索提示、reference input 與 workflow 的 hashes |
| `outputs` | 每張候選的不可覆寫路徑、output hash、尺寸與候選序號 |
| `provenance` | prompt 分段、model、workflow、seed、節點/工具版本、input/output hash 與 rights receipt |
| `gate_decision_ref` | 人類完成 G2 後，引用與 `g2-v1` 同 revision boundary 的 `GateDecision` |
| `invalidated_at` | 正常為空；若 G1 上游修訂，寫入失效時間並禁止沿用候選 |

確定性檢查確認 workflow、model、seed、節點/工具版本、input/output hash 與 rights 完整後，manifest 才可進入 `review_required`。G2 `GateDecision` 固定綁定 `asset_id: hero_vanguard_001`、`input_version: ProductionManifest@g2-v1` 及候選比較 evidence；人類可填 `approved` 或 `rejected`，AI 不得代填。核准只選定概念，不代表 source master 或正式資產完成。

## G3 Source Master

G3 依[預渲染精靈圖](../production/render_to_sprite.md)把人類核准的概念轉成 `source_master` 類型 `AssetBundle`。在 G3 前只允許輸出一個方向的 `idle` probe；不得先展開八方向乘五動作。Orthographic camera、yaw `45°`、pitch `35.264°`、透明背景、color management、reference lighting 與 world scale 都須由已核准契約鎖定。

| `AssetBundle` 欄位 | `hero_vanguard_001` source master 實例 |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `bundle_version` | 不可覆寫的 `source-master-v1` |
| `bundle_type` | `source_master` |
| `files[path, checksum, media_type]` | 外部 repo 的角色/武器 source、blend/source checksum、rig version、camera/light preset 與核准 concept ref；Phase 1 不建立檔案或虛構 checksum |
| `dimensions` | 記錄已鎖定 world scale、probe render 尺寸與透明背景邊界 |
| `pivots` | 記錄 source origin、角色腳點與武器 attachment；2D foot pivot 尚不在此升格 |
| `animations` | 僅單方向 `idle` probe 與 animation intent；完整方向及 frame contract 留給 G4 |
| `atlas` | 不適用；source master bundle 不產生 atlas |
| `environment_parts` | 空；地表與石柱由 G4 environment bundle 交付 |
| `ui_components` | 空；四角 HUD 由 G5 UI bundle 交付 |
| `budget_results` | probe 的輪廓、透明邊界、camera/light 一致性與 target-size readability 結果 |

不執行未受信任 blend 內嵌 script。G3 的確定性檢查先驗證 source checksum、rig version、camera/light preset、核准 concept ref 與 bundle/file 對應，再送人審。G3 `GateDecision` 綁定 `asset_id: hero_vanguard_001`、`input_version: AssetBundle@source-master-v1` 和單方向 `idle` probe；只有人類可核准角色、武器、輪廓、材質、camera 與燈光。若否決，回到最早受影響的 G2 候選或 G3 source 版本，不覆寫舊 bundle。

## G4 Sprite & Environment Bundles

G4 消費已核准的 `source-master-v1`，產生 `sprite` 與 `environment` 兩個不可覆寫 `AssetBundle`。方向 token 與順序固定為小寫 `n、ne、e、se、s、sw、w、nw`；檔名固定為 `hero_vanguard_001__<action>__<direction>__f<zero-padded-index>.png`，排序固定 action → direction → frame index。

| 動作 | 每方向 frames | fps | 播放 | 八方向總 frames |
| --- | ---: | ---: | --- | ---: |
| `idle` | 8 | 8 | loop | 64 |
| `walk` | 8 | 10 | loop | 64 |
| `attack` | 10 | 12 | one-shot | 80 |
| `hit` | 4 | 12 | one-shot | 32 |
| `death` | 12 | 10 | one-shot | 96 |

`sprite` bundle 的固定映射：

| `AssetBundle` 欄位 | `hero_vanguard_001@sprite-v1` |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `bundle_version` / `bundle_type` | `sprite-v1` / `sprite` |
| `files[path, checksum, media_type]` | 336 張依固定命名排序的 PNG、兩個 atlas、atlas metadata 與各檔 checksum |
| `dimensions` | 每 frame canvas `128×128 px` |
| `pivots` | 每 frame foot pivot `[64,104]`，不得依 alpha bounds 漂移 |
| `animations` | 上表五動作、八方向、frame count、fps 與 loop/one-shot |
| `atlas` | 最大 `2048×2048`；`idle` + `walk` 為 locomotion 包，`attack` + `hit` + `death` 為 combat 包；保留 atlas cell 到原始 frame 的雙向對照 |
| `environment_parts` / `ui_components` | 空；分別由 environment 與 UI bundle 擁有 |
| `budget_results` | canvas、alpha bounds、pivot、frame count、checksum、atlas bounds 與 manifest/file 雙向一致結果 |

`environment` bundle 仍使用同一 vertical slice identity `hero_vanguard_001`，內容固定為一種 `128×64 px` 等角地表及一個石柱。石柱必須把 footprint、occlusion region、y-sort origin 分開記錄；角色腳點也須保持獨立，不能以 occlusion mask 取代 gameplay collision 或 hitbox。環境光線與對比不得降低 `1920×1080` 或縮放檢查中的角色輪廓辨識。

G4 的確定性 validator 同時驗證 sprite 及 environment bundle；任一 bundle 失敗都不得送人工 gate。G4 `GateDecision` 綁定 `asset_id: hero_vanguard_001`、`input_version: sprite-v1 + environment-v1`、動畫 contact sheets、atlas report、pivot overlay、環境遮擋與可讀性 evidence。人類核准後才能進入 G5；否決會建立新 bundle version，不覆寫 `v1`。

## G5 UI Bundle

G5 依[UI 介面系統](../production/ui_interface_system.md)產生 `ui` 類型 `AssetBundle`。HUD 固定為左上狀態、右上小地圖、左下聊天、下方中央快捷列；主驗收 viewport 為 `1920×1080`，並另驗 `1280×720` UI scale。

| UI 區域 | 元件與狀態 |
| --- | --- |
| 左上 | HP、MP、角色狀態；normal、warning、critical |
| 右上 | 小地圖、方位、分區；normal、expanded、unavailable |
| 左下 | 聊天與 channel；collapsed、active、muted、error |
| 下方中央 | 快捷列與 cooldown；ready、hover、pressed、cooldown、disabled |

所有 interactive component 必須具 `default、hover、pressed、disabled、selected、warning、error、keyboard_focus`。Token 固定引用 brass `#C9A55C`、teal `#315D58`、danger `#B74751`、mana `#3E7FAB` 與 panel `#111827`，並保存字級、間距、邊框、focus、縮放及文字溢出規則。

| `AssetBundle` 欄位 | `hero_vanguard_001@ui-v1` |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `bundle_version` / `bundle_type` | `ui-v1` / `ui` |
| `files[path, checksum, media_type]` | token manifest、元件狀態圖、版面描述及逐檔 checksum；Phase 1 不建立 raster |
| `dimensions` | `1920×1080` 主版面與 `1280×720` scale 驗證目標 |
| `pivots` | 四區與各元件的 anchor / origin；不得借用 sprite foot pivot 語意 |
| `animations` | pressed、cooldown、opening、closing 與 reduced-motion 對應；不包含角色動畫 |
| `atlas` | 若 Phase 2 產生 UI atlas，須保存 bounds 與原始元件雙向對照；本文件不預造結果 |
| `environment_parts` | 明確記錄 UI bundle 不擁有環境部件，並引用實際核准的 environment input version |
| `ui_components` | 四角 HUD、上述元件狀態、design tokens、focus 與按鍵重映射語意 |
| `budget_results` | 兩種 viewport 的縮放、文字溢出、色彩辨識、keyboard focus 與四區遮擋檢查 |

G5 `GateDecision` 綁定 `asset_id: hero_vanguard_001`、`input_version: AssetBundle@ui-v1`、兩種 viewport 的 layout evidence 與元件狀態 matrix。只有人類可填寫 reviewer、時間、`approved` / `rejected`、理由及 revision boundary；通過 G5 仍不代表已接入 Godot。

## G6 Godot EngineEvidence

G6 依 [Godot 接入流程](../integration/godot_pipeline.md)執行。Adapter 只能讀已核准的 `sprite-v1`、`environment-v1` 與 `ui-v1`，不得讀 ComfyUI workflow 或 Blender scene 內部狀態。SpriteFrames animation 名稱固定為 `<action>_<direction>`，例如 `idle_n`、`attack_sw`。

`EngineEvidence` 必須實際由外部 Godot 專案產生；下表是關聯 `hero_vanguard_001` bundle version set 的 evidence contract，不是已完成證據：

| 欄位 | G6 必須取得的實際資料 |
| --- | --- |
| `adapter` | `godot` adapter 的實際版本 |
| `engine_version` | 執行 probe 的 Godot 完整版本 |
| `project_revision` | 外部目標專案的不可變 revision |
| `bundle_versions` | `asset_id: hero_vanguard_001` 的實際核准 `sprite-v1`、`environment-v1`、`ui-v1` 與 source parent references |
| `import_report` | files/checksum、SpriteFrames、HUD mapping 與失敗項目的匯入報告 |
| `scene_path` | 實際驗收場景路徑；scene 需含 Ground、Obstacle、Hero 與四角 HUD |
| `viewport` | `1920×1080` 實際畫面，以及 `1280×720` UI scale evidence |
| `runtime_errors` | 完整 probe log；送 G6 前必須為零 |
| `budget_results` | frame、atlas、viewport、UI scale、遮擋及 ReferenceContract budgets 結果 |
| `screenshots` | 實際 target-resolution frame、方向/動作、pivot、障礙遮擋及 HUD 四區 evidence |
| `visual_gate_ref` | 與本次 EngineEvidence 同 revision boundary 的人類 G6 `GateDecision` |
| `rollback_target` | 前一個已核准且可重新載入的 bundle version set |

Runtime probe 依序檢查八方向、五動作、`[64,104]` pivot、石柱前後遮擋、HUD 四區、兩種 viewport、budget results 與 runtime error。只有實際目標引擎畫面可送人類審閱；G6 `GateDecision` 綁定 `asset_id: hero_vanguard_001` 與完整 `EngineEvidence`，AI 不得代填。G6 前不得使用 `integrated`、`完成` 或 `已驗證` 描述此範例。

## Release ProductionManifest

Stage 07 不新增 gate。`hero_vanguard_001` 的 release `ProductionManifest` 只能在 G1-G6 均有同 revision chain 的人類 `approved` decision、G6 `runtime_errors` 為零且 target-engine frame 通過後建立；Phase 1 的狀態保持 `planned`。

每個 stage 都有自己的 `ProductionManifest`。下列版本名稱是此 walkthrough 的不可覆寫 identity；Phase 2 必須以實際 output、hash、toolchain 與人類 decision 補成紀錄：

| Stage | `asset_id` | `manifest_version` | 主要 output | `gate_decision_ref` |
| --- | --- | --- | --- | --- |
| `01_reference_contract` | `hero_vanguard_001` | `g1-v1` | `ReferenceContract@r1` | 實際 G1 decision |
| `02_ai_exploration` | `hero_vanguard_001` | `g2-v1` | candidate batch 與 provenance | 實際 G2 decision |
| `03_source_master` | `hero_vanguard_001` | `g3-v1` | `AssetBundle@source-master-v1` | 實際 G3 decision |
| `04_sprite_production` | `hero_vanguard_001` | `g4-v1` | `AssetBundle@sprite-v1 + environment-v1` | 實際 G4 decision |
| `05_ui_production` | `hero_vanguard_001` | `g5-v1` | `AssetBundle@ui-v1` | 實際 G5 decision |
| `06_engine_integration` | `hero_vanguard_001` | `g6-v1` | 實際 Godot `EngineEvidence` | 實際 G6 decision |
| `07_release_bundle` | `hero_vanguard_001` | `release-v1` | immutable release set | 引用 G1-G6；不新增 gate |

六筆 `GateDecision` 必須完整對應下列 revision chain；所有 human-only 欄位都由實際審閱者填寫，不由本文件預造：

| `gate_id` | `asset_id` | `input_version` | `evidence_refs` | Human-only 與版本邊界 |
| --- | --- | --- | --- | --- |
| `G1` | `hero_vanguard_001` | `ReferenceContract@r1` | contract completeness、rights 與視覺 brief | `reviewer`、`reviewed_at`、`decision`、`reason`、`revision_boundary=r1` |
| `G2` | `hero_vanguard_001` | `ProductionManifest@g2-v1` | candidate comparison 與 provenance receipt | 同列 human-only 欄位；boundary 為 G1 r1 + G2 v1 |
| `G3` | `hero_vanguard_001` | `AssetBundle@source-master-v1` | 單方向 idle probe、source/camera/light report | 同列 human-only 欄位；boundary 為核准 concept + source master v1 |
| `G4` | `hero_vanguard_001` | `AssetBundle@sprite-v1 + environment-v1` | 動畫、atlas、pivot、遮擋與 validator reports | 同列 human-only 欄位；boundary 為 source master v1 + G4 bundles |
| `G5` | `hero_vanguard_001` | `AssetBundle@ui-v1` | 兩種 viewport、四角 HUD 與狀態 matrix | 同列 human-only 欄位；boundary 為 G4 bundles + UI v1 |
| `G6` | `hero_vanguard_001` | 實際 `EngineEvidence` revision | target-engine frames、import/runtime/budget reports | 同列 human-only 欄位；boundary 為 adapter/project + imported bundle set |

| 欄位 | Release 記錄規則 |
| --- | --- |
| `asset_id` | `hero_vanguard_001` |
| `manifest_version` | 不可覆寫的 `release-v1`；修訂使用新版本 |
| `stage_id` | `07_release_bundle` |
| `state` | Phase 1 為 `planned`；Phase 2 依 canonical state machine 流轉，未滿足 G1-G6 不得 `promoted` |
| `parent_version` | 實際 G6 `EngineEvidence` revision 與其核准 bundle version set |
| `toolchain` | 從已核准 G2-G6 manifests 收斂的 ComfyUI、Blender、validator、adapter、Godot 與環境版本 |
| `workflow` / `seed` / `model` | 原樣引用已核准 G2 provenance，不在 release 改寫 |
| `input_hashes` | ReferenceContract、全部 manifests、bundles、gate decisions、EngineEvidence 與 adapter inputs 的 hashes |
| `outputs` | immutable release bundle、manifest、checksums 與 evidence index；不覆寫前一已核准版本 |
| `provenance` | 從 G1 契約到 G6 target-engine frame 的完整 parent chain |
| `gate_decision_ref` | 必須同時引用 G1、G2、G3、G4、G5、G6 六筆人類 `GateDecision`；沒有 Stage 07 decision |
| `invalidated_at` | 上游 revision 改變時記錄時間，release 停止升格並從最早受影響 stage 重跑 |

Release 前逐筆核對：G1 的 `ReferenceContract@r1`、G2 候選 `ProductionManifest`、G3 source master `AssetBundle`、G4 sprite/environment `AssetBundle`、G5 UI `AssetBundle`、G6 `EngineEvidence`，以及六筆不可推測的 `GateDecision`。任何 reference 缺失、revision boundary 不一致或 hash 對不上都使 release `blocked`。

## 失敗演練 (Failure Drills)

下列五個 failure drill 都以 `hero_vanguard_001` 執行，失敗版本與 evidence 必須保留，不得覆寫成成功版本：

| Drill | 觸發 | 預期狀態與處理 |
| ---: | --- | --- |
| 1 | G2 候選缺 workflow、model、seed、工具版本、input/output hash 或 rights 之一 | `blocked`；不得送 G2，補齊 provenance 後建立新 manifest version |
| 2 | G4 任一 frame 的 foot pivot 不是 `[64,104]` | `validation_failed`；維持同一核准 input 修正並最多重試 5 次，耗盡才 `blocked`，不得人工略過 validator |
| 3 | G1 `ReferenceContract` 把 palette 任一值改色 | G2-G6 產物與 release 全部 `invalidated`；從 G2 以新 revision 重跑，舊 `GateDecision` 不得套用 |
| 4 | 已 `promoted` 的 Godot 整合或 release 隨後出現 runtime error | `rolled_back` 到 `rollback_target`；保留 import report、log 與 screenshot，不把錯誤 evidence 作新 release input |
| 5 | 連續兩次重大視覺否決 | 停止增加細節並返回 G1，重新檢查 camera、silhouette、reference lighting、palette 與平台選擇後建立新 revision |

## 可重現檢查清單 (Reproducibility Checklist)

| 檢查 | 通過條件 |
| --- | --- |
| Identity chain | `hero_vanguard_001` 同時出現在 `ReferenceContract`、`ProductionManifest`、`AssetBundle`、`GateDecision`、`EngineEvidence` 與 release parent chain |
| Gate chain | G1-G6 各自引用當前 input version、實際 evidence 與人類 reviewer/decision；Stage 07 只引用六筆決策 |
| Provenance | workflow、model、seed、節點/工具版本、input/output hash、rights 與 parent version 可由 release 回溯至 G1 |
| Source master | concept ref、source checksum、rig version、camera/light preset、world scale 與單方向 `idle` probe 完整 |
| Sprite | `n、ne、e、se、s、sw、w、nw` 及 `idle、walk、attack、hit、death` 數量正確；336 張 frame 符合固定命名與排序 |
| Geometry | 每 frame 為 `128×128 px`、pivot `[64,104]`；atlas 不超過 `2048×2048` 且 locomotion/combat 分包 |
| Environment | 地表為 `128×64 px`；石柱 footprint、occlusion region、y-sort origin 與角色腳點分開記錄 |
| UI | 四角 HUD、全部互動狀態、`1920×1080` 與 `1280×720` scale evidence 齊全 |
| Engine | 實際 import report、engine/project version、bundle versions、scene、兩種 viewport、零 runtime error、budget results、screenshots 與 rollback target 齊全 |
| Immutability | 被否決、失效、故障及已核准版本均保留；任何新嘗試使用新 version，不覆寫 evidence |
| Phase boundary | 文件檢查不取代 target-engine frame gate；未取得實際 G6 人類核准前不得宣稱整合或完成 |
