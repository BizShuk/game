# 動畫與圖集 (Animation & Atlas)

本文件描述 G3 核准後的 Stage 04 程序。跨階段狀態、介面與 gate 語意由[美術生產線契約](../art_pipeline_spec.md)擁有；具體 frame count、FPS 與 loop 值由[2D 整合縱切片](../examples/two_d_vertical_slice.md)示範，不升格為所有遊戲的全域預設。

## Stage 04 角色 (Stage 04 Role)

Stage 04 消費[預渲染精靈圖](render_to_sprite.md)產生的不可變 G3 source master bundle，產生可由引擎 adapter 消費的方向影格、atlas 與 `sprite` 類型 `AssetBundle`。

1. 驗證 G3 `GateDecision` 精確指向目前 source master version。
2. 依固定 action 與 direction 矩陣建立 clip 計畫。
3. 以鎖定 camera/light preset、canvas、透明背景與 pivot 批次輸出原始 frame。
4. 先建立逐檔 checksum，再依固定排序打包 atlas 與 manifest。
5. 執行確定性 validator；只有零錯誤結果可轉為 `review_required`。
6. 由人工審核者在目標尺寸播放全部 clip，建立 G4 `GateDecision`。

Stage 04 的 frame 與 atlas 都是新版本輸出，不得覆寫上一個已核准 sprite bundle。

## 八方向契約 (Eight-Direction Contract)

方向 token 與排序固定如下，方向語意以 ReferenceContract 的世界軸與攝影機定義為準，不得以不同語言、大小寫或別名替換。

| 排序 | Token |
| ---: | --- |
| 1 | `n` |
| 2 | `ne` |
| 3 | `e` |
| 4 | `se` |
| 5 | `s` |
| 6 | `sw` |
| 7 | `w` |
| 8 | `nw` |

每個動作都必須包含完整八方向。鏡像可作製作手段，但輸出仍須具有八個獨立 token、正確的武器持用側與逐檔 checksum；不得只在 manifest 宣告不存在的鏡像 frame。

## 五動作契約 (Five-Action Contract)

動作 token 與排序固定如下：

| 排序 | Token | 審核重點 |
| ---: | --- | --- |
| 1 | `idle` | 待機呼吸、重心與武器穩定 |
| 2 | `walk` | 步態週期、腳點穩定與方向一致 |
| 3 | `attack` | 預備、出手、命中時序與收招可讀 |
| 4 | `hit` | 受擊方向、位移與輪廓仍可辨識 |
| 5 | `death` | 倒地過程、終止姿勢與遮擋關係 |

每個 action 的 frame count、FPS 與 loop 由具體 ReferenceContract 或範例 manifest 明確給值；本通用 procedure 不另設數字。五個 token 不得缺省、合併或以技能名稱取代。

## Frame、FPS 與 Loop

每個 `action × direction` clip 必須在 manifest 記錄：

- `frame_count`：輸出 frame 數，且同一 action 的八方向一致。
- `fps`：播放採樣率，不能只靠檔名或工具 timeline 推測。
- `loop`：明確布林值；非循環 clip 的結束姿勢仍須有定義。
- `frame_index_start` 與 `frame_index_width`：index 起點與固定補零寬度。
- 每 frame 的 duration 或等價 timing mapping；若採固定 FPS，所有 frame 仍須可依序對應。

產生器必須按 manifest 計畫輸出；validator 以 manifest 為 expected set，不以目前資料夾內「剛好存在的檔案」反推契約。若某方向 frame 數不同，整個 action 留在 `validation_failed`。

## Canvas、Pivot 與透明邊界

| 檢查面向 | 要求 |
| --- | --- |
| Canvas | 同一 bundle 的所有 frame 使用 ReferenceContract 鎖定的寬、高與像素格式 |
| Alpha bounds | 可見像素非空、完全位於 canvas 內，且不得把驗收背景烘入角色 frame |
| Character foot point | 以 source master 的地面接觸點投影，不以每 frame 可見 bounding box 中心替代 |
| Pivot | 每 frame 記錄 pivot；播放後腳點在世界座標保持穩定 |
| Trim | atlas 若裁切透明邊界，必須保存 source canvas size、trim offset 與 pivot 重建資料 |
| Weapon | 掛點與角色 pivot 分開；武器擺動不得改變角色世界定位 |

原始未裁切 frame 是 atlas 對照來源。任何 trim 或 packing 都不能失去回復原 canvas 與 pivot 的資料。

## 命名與排序 (Naming & Ordering)

`hero_vanguard_001` 的 frame 檔名固定為：

```text
hero_vanguard_001__<action>__<direction>__f<zero-padded-index>.png
```

命名規則：

- `action` 只能使用本文件的五個小寫 token。
- `direction` 只能使用本文件的八個小寫 token。
- frame index 由宣告起點遞增，補零寬度由 bundle 鎖定，同一 bundle 不得混用。
- 副檔名固定小寫 `.png`；不得加入工具名、候選編號或人工暱稱。

全域排序固定為 `action → direction → frame index`：

1. action：`idle`、`walk`、`attack`、`hit`、`death`。
2. direction：`n`、`ne`、`e`、`se`、`s`、`sw`、`w`、`nw`。
3. frame index：以數值遞增，不以字串或檔案系統列舉順序排序。

manifest 的 animation array、atlas entry 與 validator report 都必須使用相同排序。

## Atlas 與 Manifest

Atlas 必須保留每一張原始 frame 的可逆對照。每個 entry 至少記錄：

| Entry 資料 | 用途 |
| --- | --- |
| `source_file` 與 checksum | 對回固定命名的原始 frame |
| `atlas_page` 與 atlas checksum | 指向不可變的打包頁 |
| `rect[x, y, width, height]` | 驗證範圍、重疊與取樣 |
| `source_canvas` | 還原原始 canvas |
| `trim_offset` | 還原裁切前位置 |
| `pivot` | 維持世界腳點 |
| action、direction、frame index | 建立動畫 clip 與固定排序 |

`AssetBundle.animations` 記錄五動作、八方向、frame count、FPS、loop 與 entry 順序；`AssetBundle.atlas` 記錄頁面、尺寸、格式、checksum 與 packing 結果。Atlas 超過 ReferenceContract budget 時不得自動降低畫質或移除 frame，必須回到新候選版本。

## 確定性 Validator

Validator 以非零 exit 表示失敗，報告必須包含 `asset_id`、bundle version、input source master version、檢查項目、實際值與 expected 值。

| 檢查 | PASS 條件 |
| --- | --- |
| Token matrix | 五個 action 乘八個 direction 全部存在，沒有未知 token、重複 clip 或缺漏 |
| Canvas | 所有 frame 的寬、高、像素格式與宣告值一致 |
| Alpha bounds | 可見像素非空且在 canvas 內；透明背景未被不透明填滿 |
| Pivot | pivot 存在、座標合法，trim 後可重建相同角色腳點 |
| Frame count | 每個 clip 的實際檔數、index 連續性與 manifest 完全一致 |
| Checksum | 原始 frame、atlas page 與 bundle files 的 checksum 可重算且相符 |
| Atlas bounds | 每個 rect 位於 page 範圍內，entry 不越界、不意外重疊 |
| Ordering | action、direction、frame index 與本文件固定序列一致 |
| Manifest → files | 每個宣告檔案存在，checksum 與 media type 相符 |
| Files → manifest | 每個正式輸出恰好被宣告一次，沒有孤兒檔或同路徑多重 owner |
| Budget | atlas 尺寸、頁數、frame 數與記憶體結果符合 ReferenceContract |

任何一項失敗都保持 `validation_failed`，不得以人工目視略過，也不得送 G4。

## G4 動畫核准 (Animation Approval)

只有 validator 零錯誤後才建立人工審核批次。審核者需在 target resolution：

1. 依固定順序播放五動作與八方向，確認沒有缺 clip、方向跳變或命名錯配。
2. 檢查輪廓、重心、腳點、武器掛點、材質與光線跨 frame 穩定。
3. 檢查動作節奏、loop 接縫、非 loop 結束姿勢及方向間時序一致。
4. 以原始 frame 對照 atlas 播放，確認 trim、pivot 與取樣沒有造成位移或邊緣污染。
5. 對照 ReferenceContract 的 must_match、budgets 與 G3 source master version。

G4 `GateDecision` 必須由人工 reviewer 填寫並精確引用 sprite bundle version、validator report 與播放 evidence；若 release 包含 environment bundle，同一 decision 還必須引用[環境資產](environment_assets.md)的 bundle version 與環境 evidence。G4 核准不代表 Godot 匯入、runtime error 或實際引擎畫面已通過。

## 失敗與回滾 (Failure & Rollback)

| 事件 | 狀態 | 處理與回滾 |
| --- | --- | --- |
| Frame、pivot、checksum、atlas 或雙向一致檢查失敗 | `validation_failed` | 保持同一 G3 input 修正候選，最多重試 5 次；不得送 G4 |
| 缺檔、缺 provenance 或打包工具不可用 | `blocked` | 保存 validator report，停止目前 stage |
| 人工 G4 否決 | `rejected` | 保存播放 evidence 與 GateDecision，建立新 sprite bundle version |
| G3 source master 或 ReferenceContract 改變 | `invalidated` | 舊 frame、atlas、manifest 與 G4 全部 stale，從 Stage 04 重跑 |
| 新 atlas 在 adapter 或發布後故障 | `rolled_back` | 切回上一個已核准 sprite bundle；故障版本保持可追溯，不覆寫 |
