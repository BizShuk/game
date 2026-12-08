# 伺服器架構與協議 (Server Architecture & Protocol)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：伺服器拓撲、同步模型、封包協議、反作弊落地、擴容策略。
- 明確排除：資料表綱要與持久化（見 `tech/data_model_and_persistence.md`）、客戶端渲染（見 `tech/client_architecture.md`）。
- 角色：伺服器權威 (server-authoritative) 是全部經濟與強化機制可信的技術前提。

## 二、業界慣行對照 (Reference Behavior)

| 慣行摘要 | 引用位置 |
| --- | --- |
| MMO 網路架構、同步技術、反作弊框架 | `guideline.md` §九 多人連線（9.1、9.2、9.4） |
| 物件池與 AI 導演的伺服器端落地 | `monster_spawning.md` §③ 物件池、§④ AI 導演 |
| 生怪視野檢查的伺服器實作邏輯 | `monster_spawning.md` §⑦ 技術實作邏輯 |

## 三、Clone 設計規則 (Our Design Rules)

拓撲：

```mermaid
flowchart LR
    CL["客戶端"] -->|"TLS TCP"| GW["閘道伺服器 gateway"]
    GW -->|"認證"| LS["登入伺服器 login"]
    GW -->|"路由"| WS["世界伺服器 world（按地圖分片）"]
    WS -->|"讀寫"| DB["資料庫層（見 data_model 檔）"]
    WS -->|"跨圖事件"| MB["訊息匯流排"]
    LS -->|"帳號"| DB
```

規則：

1. `伺服器權威`：戰鬥判定、強化結果、掉落骰值、交易全部在伺服器端計算；客戶端只送意圖（移動/攻擊/使用）。強化成功率顯示值與判定值同源（`design/enchanting_and_safety_value.md` 檢查清單的技術落點）。
2. 世界伺服器按地圖分片 (map sharding)：每張圖一個邏輯分區，跨圖移動走訊息匯流排交接；同圖尖峰超載時開分流線（`design/world_and_maps.md` 的分流）。
3. 同步模型：2D 格子移動，tick 制（100ms）狀態同步 + 興趣範圍過濾 (interest management)——只推送玩家可視 17×17 格 + 緩衝內的實體事件；夜間視野縮小僅影響客戶端渲染，不縮小伺服器推送範圍（防作弊：擴視野外掛拿不到伺服器未推送的資料才是真防禦）。
4. 生怪引擎為世界伺服器內建子系統：生成點集合 + 補怪佇列 + 視野檢查（`monster_spawning.md` §⑦ 邏輯）；怪物實體用物件池復用（§③）。
5. 反作弊：移動速度/路徑伺服器校驗、操作頻率上限（技能公共冷卻的伺服器端強制）、封包簽名防重放、強化與交易審計日誌（見 `tech/data_model_and_persistence.md`）。
6. 攻城尖峰：攻城區時段內提高該圖 tick 資源配額並降級非必要廣播（寵物動畫等）——四城同時開打的負載預算以設計人數 × 4 為壓測基準。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| tick | 100ms（攻城區可降至 150ms 換容量） | 2D 格子制對延遲寬容 | |
| 興趣範圍 | 可視 17×17 + 緩衝 4 格 | 同步規則 3 | 與生怪檢查半徑同源常數 |
| 單圖容量 | 設計 6-10 人、硬上限 40 人開分流 | `design/world_and_maps.md` | 攻城圖硬上限 150 |
| 協議 | TCP + TLS，二進位訊息（長度前綴 + 型別碼） | 回合寬容型玩法不需 UDP | |
| 心跳 | 10 秒；斷線保留角色 30 秒（戰鬥中 60 秒） | 防拔線逃 PK | |
| 操作頻率上限 | 每連線 20 指令/秒 | 反巨集 | 超限斷線並記錄 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§9.1 網路架構、§9.2 同步技術、§9.4 反作弊。
- 依賴的 `monster_spawning.md`：§③④⑦（伺服器子系統直接落地）。
- 依賴的其他 `lineage/*.md`：`design/world_and_maps.md`（分片單位）、`design/castle_siege_and_taxation.md`（尖峰場景）、`tech/data_model_and_persistence.md`（審計與持久化）。
- sink 登記：不適用。
- IP 自我檢查：clean-room 原則——不參考任何外流原始碼或私服程式（`ops/legal_ip_risk.md` 程式列）。

## 六、開放問題 (Open Questions)

- 訊息匯流排選型（自建 vs 現成佇列）與世界伺服器語言選型，留待實作期技術評估，本檔只定架構邊界。
