# 任務與機制空缺決策 (Quests & Deliberate Gaps)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：任務系統的刻意稀缺設計、排位/成就/日常體系的納入與否決策、事件活動的最小框架。
- 明確排除：新手引導 UI（見 `tech/client_architecture.md`）、營運活動排程（見 `ops/monetization_and_live_ops.md`）。
- 角色：本檔是「不做什麼」的單一事實來源——留存由 `經濟 + 社交 + 風險` 三支柱承載，不靠任務清單。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 經典期任務極少、無日常/週常，留存靠經濟與社交 | `mechanisms/case_study_lineage.md` 八、未覆蓋機制的對照空缺 |
| 無排位系統，PVP 聲望靠口碑與世仇；無成就系統，收集追求由稀有裝備市場承載 | 同上 |
| 機制是選配：先定體驗支柱，再從工具箱選型 | `mechanisms/case_study_lineage.md` 九、總結 |

## 三、Clone 設計規則 (Our Design Rules)

納入與否決策表：

| 機制 | 決策 | 理由 |
| --- | --- | --- |
| 主線任務 | `最小可行`：僅職業入門連環任務（每職業 5-8 環，止於 20 級） | 教學代替文本敘事；20 級後把玩家交給開放世界 |
| 日常/週常任務 | `不採用` | 日常清單會把「想上線」變成「該上線」，與三支柱留存模型衝突 |
| 排位段位 | `不採用`（`mechanisms/ranked_ladder.md` 決策性引用） | 段位數值化會取代口碑與世仇的社交敘事 |
| 成就系統 | `不採用`（`mechanisms/achievement_system.md` 決策性引用） | 收集追求交給稀有裝市場與全服掉落廣播 |
| 事件活動 | `最小框架`：季節性入侵事件（事件怪波次 + 限時材料掉落） | 由 `design/monster_design_and_spawning.md` 事件怪承載，無任務 UI |

規則：

1. 入門連環任務獎勵只給職業基礎裝與少量金幣，不給稀有物——任務不得成為經濟水龍頭。
2. 事件活動每季至多 2 次、每次 1-2 週；獎勵為限時掉落材料（進手作產線），不直接發成品裝備。
3. `[偏離原版]` 保留一個 `軼聞板 (rumor board)`：城鎮告示板隨機刊登頭目出沒方位的模糊情報（付費解鎖精確度）——提供目標感而不建立任務清單，同時是小型金幣 sink。
4. 未來若數據顯示中期（30-50 級）流失嚴重，優先解法是調整怪物分布與手作產線，`不是`加日常任務——本條為設計防線，修改需推翻本檔決策記錄。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 入門任務 | 每職業 5-8 環，止於 20 級 | 最小可行 | 獎勵封頂：基礎裝 + 2,000 金幣 |
| 事件頻率 | 每季 ≤ 2 次，每次 7-14 天 | 規則 2 | |
| 軼聞板 | 免費模糊情報；精確情報 500 金幣/則 | sink | 情報由頭目重生排程自動生成 |
| 任務金幣產出 | 全服任務產出 < 總產出 3% | 水龍頭控制 | `design/economy_and_trading.md` 對帳 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`quest_activity.md`、`ranked_ladder.md`、`achievement_system.md`（三者皆為決策性引用：不採用或最小化）。
- 依賴的其他 `lineage/*.md`：`design/monster_design_and_spawning.md`（事件怪）、`design/economy_and_trading.md`（任務產出對帳、軼聞板 sink）、`ops/monetization_and_live_ops.md`（活動節奏上限）。
- sink 登記：軼聞板情報費為新的小型 sink，由 `design/economy_and_trading.md` 彙總登記。
- IP 自我檢查：無原版文案轉貼。

## 六、開放問題 (Open Questions)

- 職業入門任務的敘事量（純教學 vs 輕世界觀鋪陳）——待 `design/world_and_maps.md` 世界觀基調在實作期細化後定案。
