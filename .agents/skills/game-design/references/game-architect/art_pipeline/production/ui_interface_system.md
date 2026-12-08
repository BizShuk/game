# UI 介面系統 (UI Interface System)

## Stage 05 角色 (Stage 05 Role)

Stage 05 將已核准的視覺語言轉成可由引擎 adapter 消費的 UI 元件與狀態契約。本階段只接受下列固定版本輸入：

- 經 `G1` 核准、含 `ui_tokens`、目標解析度與無障礙條件的 [ReferenceContract](../concept/reference_contract.md)。
- 經 `G4` 核准的 [sprite AssetBundle](animation_and_atlas.md) 與 [environment AssetBundle](environment_assets.md)，用於檢查 HUD 與角色、地表、障礙物之間的可讀性；UI bundle 不複製其資產。
- [美術生產線契約](../art_pipeline_spec.md) 所定義的 Stage 05 狀態、`ProductionManifest`、`AssetBundle` 與 `GateDecision` 語意。

本階段輸出 `bundle_type=ui` 的候選 `AssetBundle`。候選必須先通過確定性檢查，狀態才能由 `running` 進入 `review_required`；只有人類審閱者可在 `G5` 建立核准或否決的 `GateDecision`。AI 可以整理檢查結果與 evidence，但不得填寫、推測或沿用 `reviewer`、`reviewed_at`、`decision`。

本文件是 UI 生產 procedure 與 UI 專屬映射，不重新定義五個跨階段介面。Phase 1 只交付 Markdown 契約；圖片、字型檔、atlas、Godot `Control` / `CanvasLayer` 與實際互動畫面均留在外部引擎 repo 的 Phase 2 實作。

## UI Visual Contract

UI 視覺契約 (UI Visual Contract) 由已核准 `ReferenceContract.ui_tokens` 實例化；本文件不另存第二套顏色、字級或間距真值。每次 UI 候選必須鎖定其消費的 `ReferenceContract.revision`、sprite bundle version 與 environment bundle version，避免把舊版視覺核准套用到新輸入。

| 契約面向 | Stage 05 要求 | 不得發生 |
| --- | --- | --- |
| 資訊層級 | 角色生存狀態與技能可用性優先；地圖、聊天提供情境資訊 | 裝飾或大型視窗遮住戰鬥必要資訊 |
| 視覺語言 | 色彩、字級、間距、邊框、圖示、狀態與 focus 全部引用 token | 元件各自硬編同一視覺值 |
| 空間配置 | 左上狀態、右上小地圖、左下聊天、下方中央快捷列 | 依畫面內容任意交換、漂移或重排四區 |
| 場景可讀性 | 在契約背景、角色輪廓、障礙遮擋與目標解析度下驗證 | 只在透明背景或放大 mockup 中判定完成 |
| 互動回饋 | 指標、鍵盤與重映射輸入都能辨識目前狀態 | 只靠顏色或只有滑鼠 hover 才顯示必要資訊 |
| 版本邊界 | 每份 evidence 指向確切 input 與 UI bundle version | 覆寫已核准 bundle，或跨 revision 沿用 G5 |

四角 HUD 是本輪唯一需要進入 reference vertical slice 的 UI。視覺判斷須在 `ReferenceContract` 指定的背景與解析度下進行，並與同版本 sprite/environment bundle 合成；單獨元件圖不構成 G5 核准證據。

## Design Tokens

設計 token (Design Tokens) 是 UI 視覺值的唯一引用層。`ReferenceContract.ui_tokens` 擁有 token 的核准值，UI bundle 保存可供 adapter 解析的 token 表與元件引用；元件不得複製 token 值形成局部變體。

| Token 群組 | 必須表達的語意 | 使用規則 |
| --- | --- | --- |
| `color.*` | surface、text、accent、warning、error、disabled、selection、focus | 狀態色必須同時搭配非色彩提示 |
| `typography.*` | family、size、weight、line height、數字與聊天文字樣式 | 字型 fallback 與文字放大後仍須保留層級 |
| `space.*` | 元件內距、元件間距、HUD 與安全區距離 | 四區共用尺度，不以個別像素補丁修正 |
| `size.*` | 觸發區、圖示、狀態列、快捷格、小地圖與聊天邊界 | 視覺尺寸與可操作命中區需分別記錄 |
| `border.*` | 邊框寬度、圓角、分隔與 critical 外框 | 不得用邊框抖動造成版面位移 |
| `layer.*` | HUD、overlay、focus ring、提示與大型介面殼層的順序 | focus 與 error 提示不得被一般 HUD 遮住 |
| `motion.*` | 狀態轉場、cooldown、opening、closing 與 reduced-motion 替代 | 動畫不承載唯一狀態資訊 |
| `state.*` | default、hover、pressed、disabled、selected、warning、error | 相同語意跨元件使用相同 token |
| `focus.*` | keyboard_focus 外框、間距、對比與 focus 順序提示 | 必須在 selected、warning、error 上仍清楚可見 |
| `layout.*` | 四區 anchor、安全區、縮放模式、文字溢出策略 | adapter 只映射，不自行改寫配置決策 |

Token key、型別與值必須可序列化並保持穩定排序；引用不存在的 token、型別不符、同 key 重複定義或元件硬編已存在 token 的值，皆是確定性檢查失敗。若要改變核准值，先修訂 `ReferenceContract`，再使既有 downstream bundle 與 G5 decision 失效。

## 經典四角 HUD (Classic Perimeter HUD)

HUD 採固定周邊配置；「固定」指語意區域與 anchor 不因內容、輸入裝置或寬高比而互換。安全區與縮放可以調整距離及尺寸，但不得把四個區域搬到其他方位。

| 區域 | 元件 | 固定 anchor | 主要狀態 | 本輪必要行為 |
| --- | --- | --- | --- | --- |
| 左上 | HP / MP / 角色狀態 | 安全區左上 | normal、warning、critical | 數值、條形與圖示同步表達；warning / critical 不只改色 |
| 右上 | 小地圖、方位、分區 | 安全區右上 | normal、expanded、unavailable | 展開時向畫面內側延伸；unavailable 保留區域與原因提示 |
| 左下 | 聊天與 channel | 安全區左下 | collapsed、active、muted、error | collapsed 保留未讀提示；muted 與 error 使用不同圖示及文字 |
| 下方中央 | 快捷列與 cooldown | 安全區下方中央 | ready、hover、pressed、cooldown、disabled | 顯示 action binding、剩餘 cooldown 與不可用原因 |

空間規則如下：

- 左上狀態與右上小地圖從各自安全區向畫面內側擴張，不跨越另一區的保留範圍。
- 左下聊天向上及畫面內側展開，不覆蓋下方中央快捷列的操作區。
- 下方中央快捷列以畫面水平中心為 anchor；視窗加寬只增加兩側空間，不改變其語意位置。
- HUD 與場景的 z-order 固定；短暫提示可以位於 HUD 上方，但不得截斷 keyboard focus 或必要輸入。
- 四區發生碰撞時，依 `ReferenceContract` 的縮放與文字溢出規則降階，不得私自移動區域；仍無法容納即判定該 viewport 不通過。

## 元件與互動狀態 (Components & States)

所有互動元件，包括小地圖展開控制、聊天 channel 與輸入控制、快捷格、分頁、按鈕、切換器及大型介面殼層的關閉控制，都必須提供下列完整狀態。HP / MP 等純顯示元件可使用自身的 normal、warning、critical domain state，但一旦可操作，仍須實作完整互動狀態。

| 互動狀態 | 視覺與行為契約 | 最低 evidence |
| --- | --- | --- |
| `default` | 可操作但未被指標、按壓或選取；呈現清楚的基準 affordance | 基準畫面與 token reference |
| `hover` | 指標位於命中區；不改變版面尺寸，也不揭露唯一必要資訊 | 指標進出前後畫面 |
| `pressed` | 按下尚未釋放；與 hover 有可辨識差異，取消時回復前一狀態 | press、cancel、release 序列 |
| `disabled` | 不接受啟用輸入；仍顯示用途與不可用原因，不得只降低透明度到不可讀 | 鍵盤、滑鼠及重映射 action 均無法啟用 |
| `selected` | 表示持續選取或目前 channel / slot；不等同 hover 或 pressed | 選取前後與跨 focus 畫面 |
| `warning` | 表示可繼續但有風險；使用圖示、形狀或文字搭配 warning 色 | 一般與色盲檢視畫面 |
| `error` | 表示操作或資料失敗；保留原因、恢復路徑與可重新嘗試的 action | error message、focus 去向與 recovery 畫面 |
| `keyboard_focus` | 顯示目前鍵盤 focus；可疊加於 default、selected、warning 或 error | 完整 Tab / 方向鍵走訪與 focus ring 畫面 |

狀態不是單一互斥列舉，組合時依下列固定層次解析：

1. `disabled` 先決定是否可接受輸入。
2. `error` 優先於 `warning`，兩者優先於 `selected` 與 `default` 表達語意。
3. `pressed` 優先於 `hover` 表達短暫指標狀態。
4. `keyboard_focus` 是獨立 overlay；不得被 disabled、selected、warning 或 error 移除。

快捷列的 `cooldown` 是 gameplay domain state，不取代通用互動狀態：它阻止 action 啟用，但須以剩餘時間、遮罩方向與文字或圖示說明，且仍能取得 keyboard focus 以讀取原因。小地圖的 `expanded`、聊天的 `active` / `muted` 與狀態列的 `critical` 也以相同方式疊加，不得建立另一套互動語意。

## 大型介面邊界 (Large-Screen Boundary)

背包、強化、交易與設定在本輪只定義 opening、closing 與 focus boundary，不定義內容版面、欄位、商業規則、資料來源或完成狀態，也不納入本次 Godot reference vertical slice 的 G5 驗收。

| 大型介面 | Opening boundary | Closing boundary | Focus boundary |
| --- | --- | --- | --- |
| 背包 | 接收已重映射的 open action，掛載殼層並保存先前 focus | 接收 close action，卸載殼層後回到原 HUD context | 初始 focus 進入殼層；走訪不得逸出；關閉後回復觸發元件 |
| 強化 | 只開啟殼層，不在本文件推測素材、機率或確認流程 | 只處理殼層關閉；未完成操作的政策由玩法 owner 決定 | focus 限制於殼層；error 時移到可恢復控制，關閉後回復 |
| 交易 | 只切換 UI input context，不定義交易狀態或網路結果 | 只離開 UI input context；交易取消語意由交易 owner 決定 | focus 不穿透到 HUD 或場景；關閉後回復原觸發點 |
| 設定 | 開啟殼層並載入目前 input mapping 的呈現資料 | 關閉殼層並恢復 HUD context；保存政策不在本輪定義 | focus 可完整走訪並回到開啟設定的控制 |

殼層開啟時，固定四角 HUD 的位置不變。大型介面可以依 token 顯示遮罩或降低 HUD 互動性，但不得覆寫 HUD 狀態，也不得把殼層內部元件宣稱為本輪 UI AssetBundle 的已核准完整內容。

## 解析度與縮放 (Resolution & Scaling)

`ReferenceContract` 擁有 target resolution、允許的 viewport 範圍、UI scale 範圍、安全區、文字放大上限與像素對齊需求；本文件只規定如何套用與驗證，不硬編單一解析度數值。

| 情境 | 行為 |
| --- | --- |
| target resolution | 以核准 design canvas、safe-area anchor 與 `layout.*` token 原樣呈現四區 |
| 不同寬高比 | 保留四區語意 anchor；多出的空間留給場景或邊距，不水平拉伸元件 |
| 視窗縮小 | 在契約允許的 scale 下等比縮放；先套文字溢出策略，不交換四區位置 |
| 視窗放大 / 全螢幕 | 依 scale 上限放大，其餘距離由安全區吸收；快捷列仍維持下方中央 |
| 作業系統或使用者文字縮放 | 重新排版文字容器與可操作區，不裁掉數值、按鍵標籤或錯誤原因 |
| 像素美術模式 | 只有 `ReferenceContract` 明確要求時才套整數縮放與 pixel snapping |

文字溢出依固定順序處理：先使用已核准 fallback 字型與容器內換行，再使用契約允許的行數與縮略策略；必要 gameplay 數值、warning、error、按鍵標籤及 cooldown 不得以省略號隱藏。仍超出容器時，validator 應回報元件、字串、語系、viewport 與 token path，不得由 adapter 臨時縮小字型。

Phase 2 的 resolution evidence 至少覆蓋 target resolution、契約允許的最小與最大 viewport、視窗化與全螢幕、標準與最大文字縮放，以及每個四角區域的最長核准測試字串。每張 evidence 必須標記 viewport、UI scale、語系、input mode、bundle version 與 ReferenceContract revision。

## 無障礙與輸入 (Accessibility & Input)

無障礙 (Accessibility) 與輸入不是 G5 後補項目；它們屬於 `ReferenceContract.ui_tokens`、元件狀態與 `budget_results` 的必要驗證面。

- `色盲辨識`：normal、selected、warning、critical、error、muted、cooldown 與 unavailable 必須同時使用形狀、圖示、紋理、文字或數值提示，不能只靠色相區分。
- `對比`：文字、圖示、focus ring 與狀態邊界須依 ReferenceContract 的核准門檻量測；量測結果與背景條件寫入 `budget_results`。
- `鍵盤 focus`：所有互動元件具有穩定、可預測且無死路的 focus order；focus ring 在所有互動與 domain state 上都清楚可見。
- `按鍵重映射`：元件綁定語意 action，不綁定實體鍵碼；快捷列與提示文字讀取目前 mapping，mapping 衝突或遺失時顯示 error 與恢復 action。
- `輸入模式`：滑鼠、鍵盤與控制器若列入 ReferenceContract，必須產生相同功能結果；切換裝置不得清除 selected、warning 或 error。
- `可讀名稱`：圖示按鈕、快捷格、小地圖控制與聊天 channel 具有可序列化的 accessible name、role、state 與 value；裝飾元素不得進入 focus order。
- `動態效果`：cooldown、pressed 與 opening / closing 不能以閃爍或動畫作唯一提示；啟用 reduced motion 時使用 `motion.*` 的靜態替代。

驗證需記錄 focus 起點、完整走訪順序、啟用 action、返回位置、目前 input mapping、色盲檢視與文字縮放結果。只以滑鼠截圖或一般色盤通過，不足以進入 G5。

## UI AssetBundle

UI bundle 使用 [canonical AssetBundle](../art_pipeline_spec.md) 的既有欄位與 `bundle_type=ui`，不得在本文件建立平行 schema。Stage 05 對各欄位的填值責任如下：

| AssetBundle 欄位 | UI 專屬內容 |
| --- | --- |
| `asset_id` | 沿用相同 ReferenceContract identity；reference vertical slice 固定為 `hero_vanguard_001`，不得另建 HUD 專用 asset identity |
| `bundle_version` | 新候選使用新版本；核准版本不可覆寫 |
| `bundle_type` | 固定為 `ui` |
| `files[path, checksum, media_type]` | token 資料、layout、字型 / 圖示 / atlas 等引擎中立交付檔；每項保留相對路徑與 checksum |
| `dimensions` | design canvas、四區 bounds、安全區、可操作命中區與允許 scale |
| `pivots` | 四區及元件的 anchor / origin；不得借用 sprite 腳點語意 |
| `animations` | pressed、cooldown、opening、closing 與 reduced-motion 對應；不含角色動畫 |
| `atlas` | UI 圖示與表面圖集索引及原始檔對照 |
| `environment_parts` | 明確記錄 UI bundle 不擁有環境部件；環境以已核准 input bundle version 追溯 |
| `ui_components` | 四區元件、互動狀態、token、輸入與無障礙映射 |
| `budget_results` | 解析度、縮放、文字溢出、對比、focus、重映射、檔案與記憶體預算的實測結果 |

每筆 `ui_components` 至少提供 `component_id`、region、role、anchor、bounds、token references、resource references、state map、semantic input actions、focus order 與 accessibility metadata。互動元件的 state map 必須逐一包含 `default`、`hover`、`pressed`、`disabled`、`selected`、`warning`、`error`、`keyboard_focus`；缺任一項不得由 Godot adapter 以引擎預設補齊。

UI bundle 只描述引擎中立資源與行為映射。後續 [engine adapter contract](../integration/engine_adapter_contract.md) 可以把它映射成 Godot `Control` / `CanvasLayer`，但不能更改 token、四區位置、狀態優先序、focus order 或輸入 action 語意。

## G5 介面核准 (UI Approval)

`G5` 是人工介面核准，不是 validator 的自動成功別名。候選先完成以下確定性檢查，才能進入 `review_required`：

1. `ProductionManifest` 指向已核准且版本相符的 ReferenceContract、sprite bundle 與 environment bundle。
2. UI AssetBundle schema、相對路徑、checksum、media type、token reference 與穩定排序有效。
3. 左上狀態、右上小地圖、左下聊天、下方中央快捷列均存在，anchor 與碰撞規則符合契約。
4. 所有互動元件具完整八狀態與固定優先序；keyboard focus evidence 無死路且能回復。
5. resolution matrix、最長字串、文字縮放、色盲辨識、對比、按鍵重映射與 reduced-motion 檢查均有結果。
6. `budget_results` 通過 ReferenceContract 的核准限制，且沒有以 adapter fallback 掩蓋失敗。

人類 G5 審閱只驗收四角 HUD，並以同版本角色、地表與障礙物合成畫面檢查資訊層級、可讀性、狀態辨識及操作回饋。背包、強化、交易與設定僅檢查 opening / closing / focus boundary，不得因殼層存在便宣稱大型介面完成。

G5 `GateDecision` 必須引用確切 `asset_id`、UI bundle input version、審閱者、審閱時間、`approved` 或 `rejected`、evidence refs、理由與 revision boundary。只有人類可填寫 decision 欄位；自動檢查通過、AI 評分或單張 mockup 都不能升格候選。核准後 manifest 才可引用 G5 並供 Stage 06 消費；否決時保存 evidence，建立新候選版本。

## 失敗與回滾 (Failure & Rollback)

| 失敗 | 狀態與處理 | 回滾位置 |
| --- | --- | --- |
| schema、checksum、token、四區、狀態或 budget 檢查失敗 | 設為 `validation_failed`，不送 G5；相同輸入最多重試 5 次 | 保持前一個已核准 UI bundle，不改 promotion 指標 |
| 五次重試耗盡、缺 provenance、缺權限或工具不可用 | 設為 `blocked` 並記錄具體 blocker | 停在 Stage 05，Stage 06 不得消費候選 |
| 人工 G5 否決 | 設為 `rejected`，保存 GateDecision 與 evidence，從同一核准輸入建立新 bundle version | 前一核准版本仍有效；不得覆寫被否決版本 |
| ReferenceContract、sprite 或 environment 上游版本改變 | 將目前 UI manifest、bundle 與 G5 標記 `invalidated` | 回到最早受影響 stage；舊 G5 不得套用新 revision |
| Stage 06 匯入或 runtime 發生錯誤 | 由 EngineEvidence 指定 rollback target，切回前一核准 UI bundle | 回到最近可用且通過 G5 的不可變版本 |

連續兩次重大視覺否決時，停止增加裝飾或細節，回到 ReferenceContract 檢查鏡頭、場景對比、資訊層級、色盤、字級、四區密度與平台選擇。任何回滾都保留失敗 manifest、bundle checksum、evidence 與 GateDecision 供追溯；AI 不得自行核准替代版本或刪除否決紀錄。
