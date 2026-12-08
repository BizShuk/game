# 參考契約 (Reference Contract)

## 契約角色 (Contract Role)

參考契約 (Reference Contract) 在產生任何候選前，先把玩法用途、視覺真值、探索自由、預算與權利邊界寫成可版本化輸入。全域欄位、狀態與 gate 語意由[美術生產線契約](../art_pipeline_spec.md)唯一擁有；本文件只定義填值順序、判斷方法與 G1 procedure，不建立第二套 schema。

Reference vertical slice 使用 `asset_id: hero_vanguard_001`，角色是攜帶一件單手武器的原創近戰探索者「邊境先鋒」。最終媒介為 2D 等角精靈圖 (isometric sprite)，source master 採預渲染 2.5D (render-to-sprite)，介面採經典四角 HUD。

| Canonical 欄位 | 本 procedure 的填值責任 |
| --- | --- |
| `asset_id` | 建立不可變 identity；從 G1 到 EngineEvidence 的 bundle references 都沿用 `hero_vanguard_001` |
| `revision` | 每次任何欄位修訂都建立新 revision，不覆寫已核准版本 |
| `gameplay_role` | 說明玩家如何在目標尺寸辨識、操作或避讓資產 |
| `camera` | 鎖定投影、角度、距離、朝向、構圖與 target resolution |
| `silhouette` | 指定目標尺寸仍必須保留的輪廓與辨識點 |
| `palette` | 指定主色、輔色、對比角色與禁用色 |
| `material` | 指定表面語言、光線反應意圖與禁止質感 |
| `background` | 指定驗收地表、背景對比、reference lighting 與遮擋條件 |
| `ui_tokens` | 指定 HUD 色彩、字級、間距、邊框、狀態、focus 與縮放 token |
| `budgets` | 指定尺寸、影格、atlas、記憶體、效能與 UI 可讀性限制 |
| `must_match` | 列出不可漂移、會直接阻止 gate 核准的條件 |
| `flexible` | 列出 AI 與製作者可探索但仍須保留 provenance 的條件 |
| `out_of_scope` | 列出本 revision 明確不生產、不驗收與不得宣稱的內容 |
| `rights` | 記錄原創性、來源、授權、禁止參考項目與追溯要求 |

`lighting` 不新增為另一個頂層欄位；固定燈光設定記在 `background.reference_lighting`，材質在該燈光下的反應意圖記在 `material`。如此既能鎖定光向與可讀性，也不改寫 canonical `ReferenceContract`。

## 決策順序 (Decision Order)

依下列順序決策；後項不得反向掩蓋前項缺口：

1. 定義 `gameplay_role` 與實際使用距離，先回答玩家必須辨識什麼。
2. 確認 `rights`，排除臨摹、未授權來源、既有遊戲專有角色或不可追溯素材。
3. 固定 `camera`、target resolution 與構圖，建立所有後續視覺比較的共同觀察條件。
4. 定義 `silhouette`，在目標尺寸驗證角色、武器、姿勢及環境遮擋後仍可讀。
5. 定義 `palette`、`material` 與 `background`，並鎖定 reference lighting 與背景對比。
6. 定義 `ui_tokens` 與四角 HUD 的資訊層級，使介面與角色共用同一視覺語言。
7. 定義 `budgets`，讓尺寸、frame、atlas、記憶體、效能與可讀性都有可量測門檻。
8. 將決策分入 `must_match`、`flexible` 與 `out_of_scope`，完成欄位檢查後才送 G1。

若 gameplay role、target platform 或 rights 仍不清楚，契約保持 `blocked`；不得先用 AI 圖補想像，再倒推需求。

## Must Match / Flexible / Out of Scope

三類邊界具有不同權限：

| 分類 | 契約語意 | Gate 行為 | `hero_vanguard_001` 範例 |
| --- | --- | --- | --- |
| `Must Match` | 不得漂移的視覺與功能條件 | 任一不符即不得核准目前 gate；不能用高模型分數抵銷 | 2D 等角、預渲染 2.5D、近戰探索者、一件單手武器、八方向可辨識輪廓、經典四角 HUD、原創來源 |
| `Flexible` | 在固定輸入與 provenance 下可探索的條件 | 可以比較候選差異，由人工在 G2 選擇；未選中候選不升格 | 披風分片、護肩裝飾、磨損密度、布料折線與不改變輪廓的配件細節 |
| `Out of Scope` | 本 revision 的版本邊界 | 不生產、不驗收，也不得以缺少該內容否決目前版本 | 完整 3D runtime asset、雙手武器、技能特效、大型介面內容、正式關卡與本 repo 內的 Godot 專案 |

`Must Match` 是 gate 條件，不是提示詞建議；`Flexible` 是受控探索空間，不是允許改變 identity；`Out of Scope` 是版本承諾，不是日後永遠禁止。跨分類移動任何項目都必須修訂 `revision` 並重新走 G1。

## 鏡頭與構圖 (Camera & Composition)

`camera` 至少記錄 projection、yaw、pitch、distance/orthographic size、角色朝向定義、畫面占比、裁切安全區、target resolution 與驗收 viewport。具體數值由資產契約持有；[邊境先鋒範例](../examples/two_d_vertical_slice.md)使用 Orthographic、yaw `45°`、pitch `35.264°`、主 viewport `1920×1080`，這些值不升格成所有遊戲的預設。

鏡頭檢查依序為：

1. 以玩法距離而非近距離美術預覽決定角色畫面占比。
2. 以同一 projection 與朝向定義檢查角色、武器、地表及障礙物。
3. 在透明角色原圖與 `background` 驗收合成圖上使用相同構圖。
4. 預留四角 HUD 的安全區，避免必要輪廓被固定介面遮住。
5. 將 camera preset identity 交給 Stage 03；adapter 不得自行重算或改寫。

鏡頭未鎖定前不比較 AI 候選。改變投影、角度、target resolution 或構圖安全區都視為契約修訂，而不是下游修圖。

## 輪廓與角色可讀性 (Silhouette & Readability)

`silhouette` 以可觀察條件描述，不使用「更帥」、「更有質感」等無法驗證的形容：

- 在 target resolution 與玩法距離，頭、軀幹、持武器側、腳點與主要姿勢可分辨。
- 八方向保留同一 identity，但不對稱武器與配件不能因鏡像而換側。
- `idle`、`walk`、`attack`、`hit`、`death` 的重心與動作目的可由輪廓辨識。
- 角色位於障礙物前後與遮擋邊緣時，主要輪廓仍符合 gameplay role。
- HUD、背景紋理、陰影與特效預留區不得吞沒必要辨識點。

證據至少包含 target-size silhouette、明暗背景合成、武器持用側及障礙遮擋比較。只看放大概念圖或透明背景不能完成 G1 的可讀性判斷。

## 色盤、材質與背景 (Palette, Material & Background)

| 面向 | 必須鎖定 | 驗收方式 |
| --- | --- | --- |
| `palette` | 主色、輔色、危險/法力/UI 語意、對比關係、禁用色與色盲替代 | 在角色、環境與 HUD 合成畫面比較，不只檢查色票 |
| `material` | 金屬、布料、皮革等表面意圖、粗糙/反光範圍、禁止的塑膠感或過度寫實質感 | 在固定 reference lighting 下比較材質分區與輪廓，不以單張高光圖判斷 |
| `background` | 地表語言、明暗對比、reference lighting、障礙遮擋、陰影方向與驗收背景 | 在 target resolution 檢查角色與武器仍可讀，且環境沒有假的腳點或深度暗示 |

`hero_vanguard_001` 的具體 palette 由[整合縱切片](../examples/two_d_vertical_slice.md)擁有；本 procedure 只要求同一 palette revision 同時供角色、環境與 UI 引用。若要換色盤、光向、材質意圖或背景條件，先修訂契約，不得由 ComfyUI、Blender 或 adapter 各自加局部 tint。

## UI 視覺語言 (UI Visual Language)

UI 採經典四角 HUD：左上角色狀態、右上小地圖、左下聊天、下方中央快捷列。`ui_tokens` 必須鎖定：

- `color`、`typography`、`space`、`size`、`border`、`layer`、`motion`、`state`、`focus` 與 `layout` 語意。
- target resolution、允許 scale、安全區、最長字串、文字溢出與 reduced-motion 條件。
- 所有互動元件的 `default`、`hover`、`pressed`、`disabled`、`selected`、`warning`、`error`、`keyboard_focus`。
- 色盲辨識、對比、可讀名稱、focus order、按鍵重映射與輸入模式。

背包、強化、交易與設定本輪只保留 opening、closing、focus boundary；它們的內容不屬 reference vertical slice。詳細 procedure 由 [UI 介面系統](../production/ui_interface_system.md)擁有，ReferenceContract 只鎖定可跨引擎消費的視覺與驗收要求。

## 預算與權利 (Budgets & Rights)

`budgets` 先寫限制與量測方式，不能在產出後依結果放寬。至少涵蓋 frame canvas、方向/動作範圍、atlas 上限、texture/檔案/記憶體、target viewport、UI scale、文字可讀性與 runtime 效能；通用 procedure 不硬編範例數值，具體數值見[邊境先鋒範例](../examples/two_d_vertical_slice.md)。

`rights` 必須記錄：

1. 角色、武器、環境與 UI 為原創設計，並列出來源與製作者。
2. 禁止直接取用、描摹或提示重建既有遊戲的角色、商標、介面、貼圖或模型。
3. 所用模型、workflow、輸入圖、字型、素材與外掛的來源、版本、授權及商用邊界。
4. 禁止參考項目與敏感輸入；個人隱私資產不存入本 repo。
5. 後續每個 manifest 必須能以 hash 與 provenance 回到這個 rights revision。

Rights 不清楚、來源不可追溯或授權不允許預定用途時，狀態直接為 `blocked`，不能以人工視覺偏好略過。

## G1 契約核准 (Contract Approval)

G1 前先做確定性檢查：14 個 canonical 欄位都存在；`asset_id` 唯一；camera、silhouette、palette、material、background、UI token、budgets 與 rights 沒有矛盾；每項 Must Match 可觀察；Flexible 沒有改寫 identity；Out of Scope 沒有包含必要 gameplay outcome。

送審 package 至少包含：

- 完整 ReferenceContract revision 與上一版 diff。
- target-size camera/composition、silhouette、palette/material/background 與 HUD 區域證據。
- Must Match / Flexible / Out of Scope 對照表。
- Budget 量測方式與 rights/provenance 清單。
- 任何尚未解決的風險與會被 invalidated 的 downstream 範圍。

人工 reviewer 針對目前 revision 建立 G1 `GateDecision`，填寫 `reviewer`、`reviewed_at`、`approved` 或 `rejected`、evidence refs、reason 與 revision boundary。AI 可以整理 package，但不得填寫、推測或自動沿用人工欄位。只有 approved G1 才能進入[本地 AI 編排](../production/ai_orchestration.md)。

## 失效條件 (Invalidation Triggers)

任何 ReferenceContract 欄位修訂都必須增加 `revision`，並使引用舊 revision 的 downstream `ProductionManifest` 進入 `invalidated`；不以變更大小、檔名是否相同或 AI 判定「看起來接近」作例外。

| 修訂來源 | 最早重跑位置 |
| --- | --- |
| gameplay role、camera、silhouette、palette、material、background、Must Match 或 rights | Stage 02；Stage 02-07 的舊版本全部失效 |
| UI token、UI target viewport 或 accessibility boundary | Stage 02；即使影像候選看似未受影響，也不得沿用舊 revision 的 G2-G6 decision |
| sprite、atlas、記憶體、效能或其他 budget | Stage 02；下游須以新 contract revision 建立可追溯版本，不能只重跑量測 |
| Flexible 或 Out of Scope 分類變更 | 先取得新 G1 decision，再從 Stage 02 建立新 parent chain |

舊 contract、GateDecision、候選、bundle 與 evidence 全部保留，不覆寫或刪除。連續兩次重大視覺否決時，停止增加細節並回到本契約，重新檢查 camera、silhouette、reference lighting、palette、material、background 與平台選擇。
