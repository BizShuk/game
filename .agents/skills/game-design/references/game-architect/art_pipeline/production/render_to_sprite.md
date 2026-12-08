# 預渲染精靈圖 (Render-to-Sprite)

本文件描述 Stage 03 的可重現程序。跨階段欄位、狀態與升格規則由[美術生產線契約](../art_pipeline_spec.md)擁有；視覺鎖定值由[參考契約](../concept/reference_contract.md)擁有。本文件不重新定義兩者。

## Stage 03 角色 (Stage 03 Role)

Stage 03 只把已通過 G2 的概念候選轉成可審核的 2.5D 來源主檔 (source master)，不在 G3 前展開完整動畫量產。

Reference vertical slice 演練沿用 `hero_vanguard_001`；其他資產則沿用各自 ReferenceContract 已核准且不可變的 `asset_id`。

| 項目 | 契約 |
| --- | --- |
| Canonical input | 已核准的 `ReferenceContract`、G2 `GateDecision`、概念候選版本及其 `ProductionManifest` |
| Working output | 角色、武器、骨架、材質、攝影機與燈光共存的 source master 候選 |
| Deterministic output | 單方向待機 probe、來源 checksum 清單及 `source_master` 類型的 `AssetBundle` |
| Human gate | G3 主體核准；AI 只能整理 evidence，不能填寫或推測 `GateDecision` |
| Downstream | G3 核准版本才可交給[動畫與圖集](animation_and_atlas.md)展開八方向與五動作 |

執行順序：

1. 驗證目前 `asset_id`、ReferenceContract revision、G2 input version 與概念候選 hash 相符。
2. 複製成新的 source master 候選版本；不得覆寫 G2 evidence 或上一個已核准版本。
3. 建立下列 source master 組成，鎖定渲染設定後只輸出單方向待機 probe。
4. 先跑檔案、checksum、preset、透明邊界與目標尺寸檢查；全部通過後才把狀態轉為 `review_required`。
5. 由人工審核者建立 G3 `GateDecision`。

## Source Master 組成

Source master 是一個可追溯的製作來源，不是 runtime 3D 資產。最小組成如下：

| 組成 | 必須記錄的證據 |
| --- | --- |
| 角色主體 | 來源物件清單、材質 slot、可見層、來源檔 checksum |
| 武器 | 獨立物件識別、掛點、父骨骼、local transform、來源檔 checksum |
| 骨架 | rig 識別、rig version、骨骼命名快照、bind/constraint 摘要 |
| 材質與貼圖 | 檔案路徑、色彩空間、checksum、禁止遺失的外部相依 |
| 等角攝影機 | camera preset、投影模式、transform、裁切與 target resolution |
| 固定燈光 | light preset、燈具 transform、強度、色溫或色彩與陰影設定 |
| 渲染環境 | Blender/tool version、renderer、color management、透明背景與世界尺度 |

所有外部檔案都必須能由 bundle 的 `files[path, checksum, media_type]` 追溯。只記 `.blend` 檔名而沒有 checksum、外部貼圖或 rig version，視為 provenance 不完整並進入 `blocked`。

## 世界尺度、攝影機與燈光 (Scale, Camera & Lighting)

世界尺度、攝影機、燈光、color management 與透明背景都由目前核准的 ReferenceContract 鎖定；本 procedure 不提供另一套預設。

| 鎖定面向 | Stage 03 操作 |
| --- | --- |
| 世界尺度 | 記錄單位系統、角色基準高度與地面原點；角色腳點必須落在明確地平面 |
| 攝影機 | 套用 contract 指定的投影、角度、距離、朝向與 target resolution，保存為具版本的 camera preset |
| 燈光 | 套用固定方向、強度、色彩與陰影設定，保存為具版本的 light preset |
| Color management | 記錄 view transform、look、exposure、gamma 與輸出色彩空間 |
| 透明背景 | World 背景不可烘入角色影格；輸出必須含可驗證 alpha channel |

設定鎖定後，先以同一 probe frame 驗證 target resolution、透明邊界、輪廓與地面接觸。任何 preset 變更都建立新 source master 版本，並使舊 downstream 輸出失效；不得直接修改已核准版本。

## 骨架、角色與武器 (Rig, Character & Weapon)

1. 將角色 root、rig root、武器掛點與地面原點分開命名，避免以畫面中心代替角色腳點。
2. 對照核准概念檢查角色比例、主輪廓、左右不對稱細節及武器持用側。
3. 記錄 rig version、rest pose、骨骼清單與 constraint 摘要；重新綁定或更名即建立新版本。
4. 將武器綁定到明確掛點，保存父骨骼與 local transform；probe 中不得靠逐 frame 手調修正漂移。
5. 檢查待機姿勢的穿模、地面滑動、武器脫手、材質遺失與 non-uniform scale。
6. 將角色、武器及其來源 checksum 一併寫入 source master bundle；碰撞與 gameplay hitbox 不由本美術來源決定。

## 單方向待機 Probe

G3 前唯一允許的渲染展開是 contract 所指定方向的一段待機 (idle) probe。它用來低成本驗證 source master，不代表八方向或五動作已完成。

Probe 程序：

1. 從核准 ReferenceContract 讀取唯一方向、target resolution、背景對比條件與待機片段設定。
2. 使用鎖定 camera/light preset、color management、世界尺度與透明背景輸出待機影格。
3. 產生逐 frame checksum，並記錄 source master version、rig version、概念核准 reference 與輸入 hash。
4. 檢查所有影格的 canvas、alpha bounds、角色腳點、武器掛點及輪廓；失敗時不送 G3。
5. 以透明背景原圖及 contract 驗收背景合成圖作為人工 evidence；合成圖不是 bundle 的角色來源檔。

禁止在 G3 前渲染八方向矩陣、攻擊、受擊或死亡等量產輸出。G3 被否決時，只建立新的 source master 候選與 probe，不沿用舊核准結論。

## G3 主體核准 (Source Master Approval)

送審前的確定性條件：

- `asset_id`、ReferenceContract revision、G2 concept reference 與 parent version 一致。
- `.blend`、外部來源、材質及貼圖 checksum 完整。
- rig version、camera preset、light preset、color management 與世界尺度皆有值。
- probe 只包含單方向待機，且 target resolution、alpha、canvas 與角色腳點檢查通過。
- `ProductionManifest` 已列出工具版本、輸入 hash、輸出與 provenance。

人工審核者需在目標尺寸檢查輪廓、比例、材質、光影、待機動勢、地面穩定及武器持用關係。核准時，G3 `GateDecision.input_version` 必須精確指向受審 source master bundle；否決時保存 evidence 與理由，建立新候選，不覆寫舊版本。

G3 核准只代表 source master 可進入 Stage 04，不代表 sprite、atlas、環境、引擎匯入或實際畫面已完成。

## 背景批次渲染 (Background Batch Rendering)

Blender 第一方文件確認 `--background`、`--render-output`、`--render-frame` 等命令列能力，參見 [Blender Command Line Arguments](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)。參數依序執行，因此來源檔載入後才設定輸出與觸發 render：

```bash
blender --background --disable-autoexec <approved-source.blend> \
  --render-output '<output-path>' \
  --render-frame '<frame-or-range>'
```

`--disable-autoexec` 是未啟用額外受信任自動化時的安全基線。不得對下載、外部提供或 checksum 未核准的 `.blend` 啟用自動 script，也不得以 `--python`、`--python-text` 或 `--enable-autoexec` 執行未審查內容。若 Phase 2 需要批次 operator，必須先審查其來源、鎖定 checksum 與工具版本，再於外部實作 repo 建立獨立 evidence。

本 Phase 1 只確認 Blender 支援背景與 render CLI，沒有建立 `.blend`、批次腳本或 Python operator，也不宣稱任何未實作 operator 已經驗證。完整方向與動作展開只能在 G3 核准後依[動畫與圖集](animation_and_atlas.md)執行。

## Source Master AssetBundle

欄位語意仍由 canonical `AssetBundle` schema 擁有；Stage 03 至少填入下列內容：

| Bundle 資料 | Stage 03 要求 |
| --- | --- |
| Identity | `asset_id`、`bundle_version`、`bundle_type: source_master`、parent version |
| Sources | `.blend` 的 path/checksum/media type，以及所有 linked source checksum |
| Rig | rig version、骨骼命名快照、角色 root、武器掛點與 bind 摘要 |
| Presets | camera preset、light preset、color management、透明背景與世界尺度 |
| Concept lineage | approved concept ref 與 G2 input version |
| Probe | 單方向待機影格、逐檔 checksum、target resolution、角色腳點與 alpha 檢查結果 |
| Budget results | 與 ReferenceContract budgets 的逐項比對結果 |

Bundle 與 manifest 必須雙向列出相同檔案；未列入 bundle 的暫存輸出不得成為 Stage 04 input。

## 失敗與回滾 (Failure & Rollback)

| 事件 | 狀態 | 處理與回滾 |
| --- | --- | --- |
| 尺寸、alpha、preset、rig 或 checksum 檢查失敗 | `validation_failed` | 保持同一核准輸入修正並重試，最多 5 次；不送 G3 |
| 缺 provenance、工具不可用或來源不受信任 | `blocked` | 停止 Stage 03；不執行自動 script，不產生可升格 bundle |
| 人工 G3 否決 | `rejected` | 保存 probe 與 GateDecision，建立新 candidate version |
| ReferenceContract、G2 concept 或核准來源變更 | `invalidated` | 標記所有舊 probe 與 downstream bundle 失效，從最早受影響輸入重跑 |
| G3 後批次輸出故障 | `validation_failed` | 回到同一個不可變的已核准 source master；刪除或隔離未核准批次輸出，不改寫 G3 bundle |
| 重試耗盡 | `blocked` | 記錄最後錯誤、輸入版本與可回滾的上一個已核准 source master |
