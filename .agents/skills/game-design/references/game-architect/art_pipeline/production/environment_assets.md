# 環境資產 (Environment Assets)

本文件描述 reference vertical slice 在 Stage 04 的最小環境交接。全域 `AssetBundle`、狀態與 G4 語意由[美術生產線契約](../art_pipeline_spec.md)擁有；環境視覺鎖定值由[參考契約](../concept/reference_contract.md)擁有。

## Stage 04 內的角色 (Role Within Stage 04)

本輪環境範圍固定為一種 `128×64` 等角地表與一種可遮擋障礙物，用來驗證角色輪廓、腳點、遮擋及排序，不是完整地圖或關卡生產線。

| 項目 | 契約 |
| --- | --- |
| Input | 核准 ReferenceContract、G3 source master、[動畫與圖集](animation_and_atlas.md)的 Stage 04 sprite canvas/pivot 契約 |
| Output | `environment` 類型 `AssetBundle`，內含一種地表、一種障礙物與各自 checksum |
| Deterministic gate | 尺寸、檔案、footprint、pivot、occlusion、y-sort、checksum 與 budget 檢查 |
| Human gate | 作為同一 G4 的環境 evidence；不建立 G4b 或另一個新 gate |
| Non-claim | 不定義 gameplay collision、尋路、關卡資料或引擎 scene |

程序依序為：鎖定地表 → 建立障礙物 → 分別記錄空間語意 → 跑確定性檢查 → 在 target resolution 合成角色前後關係 → 送同一 G4 人工檢查。

## 地表契約 (Ground Contract)

本輪只允許一張可重複鋪設的 `128×64` 等角地表 tile。

| 屬性 | 要求 |
| --- | --- |
| Pixel canvas | 固定 `128×64`，不得在 adapter 隱式縮放 |
| Projection | 等角投影；菱形邊界與透明區必須可由 alpha 驗證 |
| World mapping | tile 對應的世界寬、高與單位由 ReferenceContract 明確記錄 |
| Tile origin | 與圖像 pivot 分開記錄，作為世界格定位依據 |
| Seam | 以同一 tile 重複鋪設檢查上下左右接縫、alpha 裂縫與色差 |
| Lighting | 光線方向、陰影色與背景對比沿用鎖定 light preset |
| Provenance | 來源版本、輸出路徑、media type 與 checksum 完整 |

地表只提供視覺與空間映射，不自行宣告角色可行走區。若 gameplay 需要 navigation 或 collision，必須由後續引擎/玩法 owner 另外定義。

## 障礙物契約 (Obstacle Contract)

本輪只允許一種障礙物。它必須能在角色前方造成合理遮擋，也能在角色後方維持正確排序。

| 屬性 | 要求 |
| --- | --- |
| Visual asset | 透明背景圖、原始 canvas、alpha bounds、path 與 checksum |
| World anchor | 障礙物放置於地面的獨立 anchor，不以可見圖像中心推測 |
| Footprint | 明確的地面占用 polygon 或 cells，與 visual bounds 分離 |
| Occlusion region | 明確的遮擋 polygon/mask，與 footprint、pivot 分離 |
| Y-sort origin | 明確的地面排序點，與障礙物圖像 pivot 分離 |
| Lighting | 接收與角色、地表一致的光向、色盤與陰影語言 |

障礙 footprint 可作 gameplay collision 的參考 evidence，但不是權威 hitbox。AssetBundle 必須保留這個邊界，避免 adapter 把美術 alpha bounds 直接轉成碰撞。

## Footprint、Pivot 與 Y-Sort

以下四種資料不得合併為單一 `anchor` 欄位：

| 資料 | 座標空間 | 用途 |
| --- | --- | --- |
| `character_foot_point` | 角色 source canvas / 世界投影 | 讓動畫 pivot 對回角色與地面的接觸點 |
| `obstacle_footprint` | 地面 world/tile 空間 | 表示障礙物占用範圍，獨立於可見像素 |
| `occlusion_region` | 障礙物 visual/world 映射 | 定義角色進入何處時會被視覺遮擋 |
| `y_sort_origin` | 地面 world 空間 | 提供穩定的前後排序基準 |

障礙物圖像 `pivot` 只負責把 source canvas 對齊 world anchor，不能代替 footprint 或 y-sort origin。排序時比較角色腳點與障礙物 y-sort origin 投影後的 world Y；相同值使用 adapter 宣告的穩定 tie-break，不依賴檔案載入順序。

確定性檢查需確認四種資料都有獨立欄位、座標空間、有效範圍與轉換版本。任何欄位缺失或彼此誤用都進入 `validation_failed`。

## 遮擋與可讀性 (Occlusion & Readability)

遮擋驗收至少建立下列合成狀態：

1. 角色腳點位於障礙物 y-sort origin 前方，角色應正確顯示在前。
2. 角色腳點位於障礙物後方並進入 occlusion region，障礙物應遮擋合理部位。
3. 角色沿遮擋邊緣移動，排序不得在相鄰 frame 來回跳動。
4. 使用 ReferenceContract 的 target resolution 與驗收背景，確認角色主輪廓、武器與動作仍可辨識。

如果障礙物讓角色在 target resolution 無法辨識，環境候選不得通過 G4。修正順序是調整障礙物輪廓、occlusion region、色值對比或擺放條件，不得靜默修改已核准角色 source master。

## 光線與背景對比 (Lighting & Contrast)

- 地表、障礙物與角色使用 ReferenceContract 鎖定的光線方向、色盤、color management 與背景條件。
- 障礙物接觸陰影與地表紋理不得造成假的角色腳點或與 y-sort 相反的深度暗示。
- 地表重複圖樣不得在 target resolution 吞沒角色輪廓或武器邊緣。
- 透明邊界不得出現不屬於驗收背景的色邊；合成檢查同時使用 contract 的明、暗背景條件。
- 對比不符時建立新的 environment candidate；不得在 adapter 階段臨時加 tint 來掩蓋 source 問題。

## Environment AssetBundle

欄位語意仍由 canonical `AssetBundle` schema 擁有；本 procedure 至少提供：

| Bundle 資料 | Stage 04 要求 |
| --- | --- |
| Identity | `asset_id`、bundle version、`bundle_type: environment`、parent/input versions；reference vertical slice 沿用 `hero_vanguard_001` |
| Files | 地表與障礙物 path、checksum、media type、原始 canvas 與 alpha bounds |
| Ground part | `128×64` dimensions、projection、world mapping、tile origin、pivot、seam result |
| Obstacle part | visual bounds、world anchor、pivot、`obstacle_footprint`、`occlusion_region`、`y_sort_origin` |
| Shared visual inputs | palette、light preset、color management、target resolution 與 background reference |
| Review evidence | 前方、後方、遮擋邊緣、重複鋪設與角色輪廓合成圖 references |
| Budget results | dimensions、檔案大小、記憶體與 ReferenceContract 環境 budgets 的比對 |

Bundle 與 manifest 必須雙向一致：每個正式檔案與 environment part 都有宣告，每個宣告路徑都存在且 checksum 相符。

## G4 環境檢查 (Environment Review)

G4 前先跑確定性檢查：

- 地表恰好一種且 canvas 為 `128×64`；障礙物恰好一種。
- 地表重複鋪設無 seam、alpha 裂縫或尺寸漂移。
- 角色腳點、障礙 footprint、遮擋區與 y-sort origin 分開記錄並可轉換到宣告座標空間。
- 所有檔案、checksum、manifest 雙向關係與 budget result 通過。
- 前方、後方及遮擋邊緣的合成 evidence 使用鎖定 target resolution。

人工審核者再檢查角色輪廓、深度關係、遮擋合理性、光向、色盤與地表接縫，並把 environment bundle version 與 evidence refs 加入同一份 G4 `GateDecision`。AI 不得自行核准；本檢查也不代表引擎匯入或實際 Godot frame 已完成。

失敗處理：

| 事件 | 狀態與回滾 |
| --- | --- |
| 尺寸、seam、空間欄位、checksum 或 budget 失敗 | `validation_failed`；保持同一核准 input 修正，最多重試 5 次，不送 G4 |
| 缺 provenance、座標轉換或必要 evidence | `blocked`；停止 environment stage |
| 人工環境檢查否決 | `rejected`；保存 evidence，建立新 environment bundle version |
| ReferenceContract、G3 source master 或 sprite pivot 改變 | `invalidated`；舊環境合成與 G4 reference 全部 stale |
| 後續整合故障 | `rolled_back`；回到上一個已核准 environment bundle，故障版本保持可追溯且不覆寫 |
