# 2D 至 3D 橋接 (2D-to-3D Bridge)

## 本輪定位 (Current Boundary)

本文件是從 2D 預渲染 2.5D source master 前往未來 3D runtime pipeline 的橋接契約，不是完整 3D 生產教學或已完成資產。現階段仍以[美術生產線契約](../art_pipeline_spec.md)的 2D bundle、G1-G6 與 `hero_vanguard_001` [整合縱切片](../examples/two_d_vertical_slice.md)為準；`source_master`、`sprite`、`environment`、`ui` 的既有語意不得為了 3D 重寫。

預渲染 source master 只表示它可能保留可供 3D 審查的上游意圖。除非下一週期完成 schema、validator、target adapter、實機 evidence 與人工 frame gate，不能把 [Render-to-Sprite source master](../production/render_to_sprite.md)稱為 production-ready 3D asset。

## 可重用 Source Master

下列項目可作下一週期輸入，但都必須重新驗證，不能自動繼承 G3-G6 的 2D 核准：

| 可重用項目 | 重用邊界 |
| --- | --- |
| 角色 identity | 同一角色可沿用 `asset_id: hero_vanguard_001` 與 revision lineage；若 gameplay identity 改變則建立新 identity |
| silhouette | 作為 target distance、姿態與 LOD 的可讀性基準，不代表既有 mesh topology 已合格 |
| palette | 保留色彩角色與禁用色；須在 3D shader、lighting 與 color management 下重新量測 |
| material intent | 保留金屬、布料與皮革的語意；不得把 2D 畫面直接當作已完成的 PBR material |
| rig | 可作骨架與控制意圖輸入；須重新審查 hierarchy、bind pose、deformation、root motion 與 target-engine 相容性 |
| animation intent | 保留 `idle、walk、attack、hit、death` 的動作目的與 timing 參考；3D clip、loop 與 root motion 另行驗證 |
| world scale | 沿用角色、武器與場景相對尺度的契約值；export/import 後仍須量測 target-engine units |
| camera/reference lighting | 作為 2D 對照視圖與審閱基準；不限制 3D runtime camera 或 dynamic lighting 的新契約 |
| provenance | 沿用 concept、source、model/workflow、工具版本、hash、rights 與 parent revision chain；3D 修改另增不可覆寫紀錄 |

重用只建立候選 parent chain。3D 修改任何上游 identity、silhouette、palette、material intent、rig、animation intent、world scale 或 reference setup 時，都要建立新 revision 並重新判定受影響的 downstream evidence。

## 不可直接重用的 2D 輸出

| 不可直接重用項目 | 原因與 3D 替代契約 |
| --- | --- |
| sprite atlas | 儲存 camera-baked 2D frame；3D 必須輸出 mesh、material、texture 與 animation clip，不以 atlas 代替 |
| 2D pivot | `[64,104]` 是 `128×128 px` canvas 的 foot pivot；3D 需另定 object origin、root bone、attachment 與 engine transform |
| 2D occlusion mask | 只描述 2D 遮擋排序；3D 需另定 depth、visibility、collision layers 與 camera occlusion 行為 |
| HUD raster | 只適用已驗證 viewport 與 2D layout；未來介面需由可縮放 UI 資源與 target-engine layout 重建 |
| SpriteFrames | 是 Godot 2D animation mapping；3D 需使用 skeleton/animation resources 與獨立 adapter mapping |

上述輸出可作視覺比較 evidence，但不得作 3D `AssetBundle` 的 runtime payload，也不得因 2D G4-G6 已核准而自動取得 3D gate。

## 未來 3D AssetBundle 擴充點

目前 canonical `AssetBundle` 不定義完整 3D bundle type。下一週期若擴充，必須新增清楚語意而不改變既有 `source_master`、`sprite`、`environment`、`ui` 欄位的含義，並至少處理下列契約：

| 擴充點 | 下一週期必須定義與驗證的內容 |
| --- | --- |
| 3D material | PBR channel、texture set、色彩空間、texel density、shader feature、透明/雙面規則、記憶體 budget 與 target-engine material mapping |
| mesh budget | 各平台與角色類型的 triangle、vertex、draw-call、skin influence、texture memory 上限及量測命令 |
| LOD | LOD 數量、切換門檻、hysteresis、silhouette/error tolerance、material 簡化與缺級處理 |
| collision | render mesh 與 collision shape 分離、layer/mask、角色 capsule、武器或環境用途；gameplay hitbox 仍不由美術 bundle 決定 |
| skeleton/export | bone naming、hierarchy、bind pose、root motion、attachment、axis、unit scale、animation clip、export format/version 與 round-trip validator |
| target-engine frame gate | 指定實際目標引擎、專案 revision、場景、camera、lighting、viewport、runtime error、budget results、screenshots 與人類視覺核准 |

未來 3D adapter 仍須遵守[引擎 Adapter 契約](../integration/engine_adapter_contract.md)：只消費已核准的 bundle，不反向讀取 DCC tool 內部狀態，並輸出實際 `EngineEvidence` 及 `rollback_target`。

## 進入下一週期的條件 (Entry Criteria)

以下條件全部成立後，才可把 3D 從 bridge 升為新的實作週期：

1. 指定外部 target-engine repo、引擎版本、目標平台與可執行驗收場景。
2. 修訂 `ReferenceContract`，明列 3D gameplay role、camera、platform、material、mesh/texture/performance budgets 與 rights。
3. 核准 3D `AssetBundle` 擴充 schema，且以相容性檢查證明既有 2D bundle 語意未被改寫。
4. 對 source master 完成 topology、UV、material、rig、animation、world scale、rights 與 provenance audit。
5. 為 material、mesh budget、LOD、collision、skeleton/export 建立確定性 validator、失敗狀態、重試上限與 rollback target。
6. 建立只讀核准 3D bundle 的 target-engine adapter，並定義完整 import report 與 `EngineEvidence`。
7. 固定 target-engine frame gate 的場景、camera、lighting、viewport、動作、效能量測及人類 reviewer 權限。
8. 先以 `hero_vanguard_001` 單一角色完成實際 import、runtime error、budget、screenshot 與回滾演練，再討論量產或新增資產。

若任一條件未成立，工作仍停留在設計或驗證準備，不得建立 release claim。

## 不得提前宣稱的結果 (Non-Claims)

- 不宣稱 `hero_vanguard_001` 已有 production-ready mesh、UV、3D material、texture、rig 或 animation clip。
- 不宣稱 mesh budget、LOD、collision、skeleton/export 或 target-engine import 已驗證。
- 不宣稱 2D `source_master` 等同可發布 3D runtime asset，也不把 G3 的 source master 核准繼承為 3D visual approval。
- 不宣稱 sprite atlas、2D pivot、2D occlusion mask、HUD raster 或 SpriteFrames 可自動轉成 3D payload。
- 不宣稱已產生 3D `AssetBundle`、adapter、`EngineEvidence`、target-engine frame 或 release manifest。
- 不以文件、DCC viewport、validator 或離線 render 取代實際 target-engine presented frame 與人類 gate。
