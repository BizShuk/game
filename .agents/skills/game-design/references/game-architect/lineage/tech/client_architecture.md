# 客戶端架構 (Client Architecture)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：渲染管線選型、UI/HUD 架構、資產管線、效能預算、平台範圍。
- 明確排除：協議與同步（見 `tech/server_architecture_and_protocol.md`）、UI 內的機制規則（各 design 檔）。
- 角色：客戶端是純呈現層 (thin client)——不持有任何權威狀態，所有判定顯示皆為伺服器回傳的重演。

## 二、業界慣行對照 (Reference Behavior)

| 慣行摘要 | 引用位置 |
| --- | --- |
| UI/UX 設計框架（HUD/選單/回饋） | `guideline.md` §十 UI/UX |
| 2D 視覺美術管線 | `guideline.md` §十二 視覺與美術 |
| 效能優化（載入/記憶體/繪製呼叫） | `guideline.md` §十六 效能優化 |

## 三、Clone 設計規則 (Our Design Rules)

1. 視角與渲染：2D 等角 (isometric) 固定視角、格子座標、精靈圖 (sprite) 動畫——忠於經典 2D MMO 的視覺基調，但全部美術為原創繪製（`ops/legal_ip_risk.md` 美術列）。
2. 分層渲染：地表 → 物件/角色（按 y 排序）→ 天候光罩（日夜明暗，見 `design/day_night_and_vision.md`）→ HUD。夜間視野以客戶端光罩實現，伺服器推送範圍不變（防作弊分工見 `tech/server_architecture_and_protocol.md` 規則 3）。
3. HUD 極簡：血魔條、快捷列、小地圖（含日夜時刻與分區顏色）、聊天窗四件套；強化/交易等視窗按需開啟。強化視窗強制顯示成功率與累計消耗（`design/enchanting_and_safety_value.md` 規則 4、5 的 UI 落點）。
4. 資產管線：原始美術（版本庫外掛儲存）→ 圖集打包 (atlas) → 帶版本號的資產包 → 客戶端差量更新。資產入庫需過智財檢查點（`ops/legal_ip_risk.md`）。
5. 平台：PC 優先（Windows/macOS），視窗化 + 全螢幕；不做行動版首發——點擊移動的操作模型可後續平移，UI 密度不可。
6. 客戶端預測僅限移動表現（本地先走、伺服器校正回拉）；戰鬥數字一律等伺服器結果，不做預測——寧可 100ms 延遲也不出現回滾傷害數字。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 目標幀率 | 60 fps；最低規格 30 fps | 2D 負載低 | |
| 可視格 | 17×17（日）/ 9×9 光罩（夜） | `design/day_night_and_vision.md` | |
| 圖集尺寸 | 2048×2048 上限 | 舊硬體相容 | |
| 資產包更新 | 差量 patch，啟動時校驗 | 管線規則 4 | |
| 記憶體預算 | 客戶端峰值 < 2 GB | 低配友善 | |
| 移動預測 | 本地即走，校正閾值 2 格回拉 | 規則 6 | |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§十 UI/UX、§十二 視覺與美術、§十六 效能優化。
- 依賴的其他 `lineage/*.md`：`tech/server_architecture_and_protocol.md`（thin client 分工）、`design/day_night_and_vision.md`（光罩）、`design/enchanting_and_safety_value.md`（機率揭露 UI）、`ops/legal_ip_risk.md`（資產檢查點）。
- sink 登記：不適用。
- IP 自我檢查：全部美術/音效原創；風格致敬不等於資產臨摹（`ops/legal_ip_risk.md` 美術列）。

## 六、開放問題 (Open Questions)

- 遊戲引擎選型（現成 2D 引擎 vs 自研渲染）留待實作期原型評估；本檔約束為「格子座標 + 精靈圖 + thin client」三原則，選型不得違反。
