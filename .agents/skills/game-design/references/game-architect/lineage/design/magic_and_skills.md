# 魔法與技能 (Magic & Skills)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：技能分類、各職業技能樹定位、詠唱/冷卻/MP 規則框架、技能書取得與消耗。
- 明確排除：技能傷害結算流程（見 `design/combat_damage_model.md`）、MP 成長（見 `design/stats_and_growth.md`）。
- 角色：技能書是重要的 `經濟` 節點——技能不隨升級白給，而是掉落/購買的市場商品。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 技能書為掉落與交易物，學習即消耗 | `mechanisms/case_study_lineage.md` 四、道具與強化對照（高流通道具循環） |
| 法師傳送/輔助術構成功能性獨佔 | `lineage_calculation.md` 結論章（職業生態） |
| 狀態效果與屬性相剋框架 | `guideline.md` §5.5 技能系統、§5.6 狀態效果 |

## 三、Clone 設計規則 (Our Design Rules)

技能分類與各職業樹定位：

| 分類 | 領主 | 騎士 | 精靈 | 法師 |
| --- | --- | --- | --- | --- |
| 攻擊 | — | 武技（衝鋒、重擊） | 屬性箭、精靈魔法 1-3 階 | 攻擊魔法 1-6 階 |
| 輔助 | 光環（隊伍增益） | 自身強化（格擋、堅守） | 自然庇護、隱匿草叢 | 增益/減益全系 |
| 控場 | 集結號令 | 挑釁 | 緩速藤蔓 | 定身、沉默、緩速 |
| 功能 | 血盟召集 | — | 探路（顯示小地圖怪點） | 傳送、記憶點、開鎖 |

規則：

1. `技能書制`：所有主動技能經由技能書學習，書為一次性消耗品（sink）。低階書商店販售、高階書僅怪物掉落——技能市場天然形成。
2. 魔法分階（1-6 階），角色等級與 INT/WIS 門檻限制可學階級；階級越高 MP 消耗與詠唱時間越高。
3. 詠唱可被打斷：受擊超過閾值傷害時中斷並進入短冷卻——近戰貼臉是對法師的天然反制。
4. `[偏離原版]` 加入全域公共冷卻 0.5 秒與技能個別冷卻，抑制巨集連發（反作弊考量，見 `tech/server_architecture_and_protocol.md`）。
5. 狀態效果採五類：增益/減益/控制/持續傷害/持續回復；控制類對玩家的持續時間一律減半（PVP 體感保護）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 魔法階級門檻 | 每階需 `等級 ≥ 4×階 + 6` 且 INT 門檻遞增 | 線性門檻 | 6 階即 30 級後 |
| MP 消耗 | `mp = 4 × 階^1.4` | 次線性成長 | 高階非高效，是選擇 |
| 詠唱時間 | 0.5-3.0 秒依階級 | 檔位制 | 可被打斷 |
| 打斷閾值 | 單次受傷 ≥ 最大 HP 8% | 本檔規則 3 | |
| 技能書掉落 | 高階書掉落率 0.1%-1% | 掛入掉落表 | 見 `design/monster_design_and_spawning.md` |
| 公共冷卻 | 0.5 秒 | 規則 4 | 個別冷卻另計 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§5.5 技能系統、§5.6 狀態效果。
- 依賴的 `mechanisms/*.md`：`item_planning.md`（技能書作為消耗品分類）。
- 依賴的其他 `lineage/*.md`：`design/combat_damage_model.md`（結算）、`design/character_classes.md`（職業限制）、`design/economy_and_trading.md`（技能書 sink 彙總）。
- sink 登記：技能書為消耗品 sink，由 `design/economy_and_trading.md` 併入既有消耗品列，引用 `mechanisms/economy_trading.md` 消耗登記表。
- IP 自我檢查：技能名稱全部原創；無原版技能名作為 clone 命名。

## 六、開放問題 (Open Questions)

- 精靈屬性系（水/火/風/地）是否首發全開或先開兩系——牽動技能書掉落表規模，待 `ops/development_roadmap.md` 排期。
