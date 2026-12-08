# 世界與地圖 (World & Maps)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：世界地理骨架、城鎮/城堡分布、地圖分區與難度斜率、安全區邊界、傳送網與其費用。
- 明確排除：分區內 PK 規則細節（見 `design/pvp_pk_karma_system.md`）、各圖生怪密度計算（見 `design/monster_design_and_spawning.md`）、日夜視野（見 `design/day_night_and_vision.md`）。
- 角色：地理是 `風險` 支柱的載體——離城越遠風險越高、收益越高，配合重死亡懲罰讓地理距離成為真實成本。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 村莊安全、野外開放 PK，制裁式 PVP 分區 | `mechanisms/case_study_lineage.md` 六、地圖與死亡懲罰對照 |
| 多座城堡並存，讓中型血盟也有攻城目標 | `mechanisms/case_study_lineage.md` 三、攻城戰對照 |
| 地圖面積下限公式與覆蓋率甜蜜點 15%-30% | `monster_spawning.md` §⑧ 地圖設計公式、總結公式 |
| 傳送卷軸/法師傳送有消耗，保留地理感 | `mechanisms/case_study_lineage.md` 六（傳送成本） |

## 三、Clone 設計規則 (Our Design Rules)

世界結構：一塊主大陸 + 一座地下迷宮群，首發共 5 城鎮、4 城堡、12 野外圖、3 層地下城。

```mermaid
flowchart TD
    T1["晨聚村 (Morrowvale) 新手鎮"] -->|"陸路 低風險"| T2["匯流市 (Confluence) 商業都"]
    T2 -->|"陸路 中風險"| T3["磐岩鎮 (Stonereach)"]
    T2 -->|"海路 中風險"| T4["潮港鎮 (Tideport)"]
    T3 -->|"山道 高風險"| T5["霜嶺哨站 (Frostpost)"]
    T2 -->|"郊區"| C1["曦壘 (Dawnhold) 城堡"]
    T3 -->|"郊區"| C2["磐岩堡 (Stonewall) 城堡"]
    T4 -->|"郊區"| C3["潮港城 (Tidehaven) 城堡"]
    T5 -->|"郊區"| C4["蔭林砦 (Gladefort) 城堡"]
    T5 -->|"入口"| D1["地下迷宮 1-3 層"]
```

分區規則：

1. `安全區 (safe zone)`：城鎮牆內。不可攻擊、不生怪、擺攤限定區（見 `design/economy_and_trading.md`）。
2. `野外區 (open zone)`：開放 PK（規則見 `design/pvp_pk_karma_system.md`），怪物等級隨離城距離遞增（難度斜率）。
3. `攻城區 (siege zone)`：城堡周邊，僅攻城時段套用攻城規則（見 `design/castle_siege_and_taxation.md`）。
4. `深域 (deep zone)`：地下城與霜嶺，最高風險最高收益，無衛兵制裁。
5. 每張野外圖至少一條「無傳送回程」路線，讓押鏢式的地理風險存在。`[偏離原版]` 分區以顏色明示於小地圖——原版靠玩家口耳相傳，clone 降低新手資訊門檻但保留風險本身。

傳送網：城鎮間雙向傳送師 NPC + 消耗性回城卷軸；法師傳送術可指定記憶點。三者皆收費/耗材（sink）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 野外圖面積 | 4,096 格（64×64）起 | `面積 ≥ 玩家數 × 可視面積 ÷ 目標覆蓋率`（`monster_spawning.md` §⑧） | 目標覆蓋率 20%-25% |
| 單圖同時玩家數設計值 | 6-10 人 | 同上公式反推 | 尖峰超載時開分流（見 `tech/server_architecture_and_protocol.md`） |
| 難度斜率 | 每離城 1 圖，怪物等級 +8 | 線性斜率 | 對應 `design/monster_design_and_spawning.md` 怪物分級 |
| 傳送師費用 | 100-800 金幣/次，依距離 | `fee = 100 × 跳數^1.5` | sink，登記於消耗登記表 |
| 回城卷軸 | 市價浮動耗材 | 怪物掉落 + 商店供給 | sink（耗材消失） |
| 城堡數 | 4 座 | 多目標讓中型血盟有選擇 | 各城稅區見 `design/castle_siege_and_taxation.md` |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`map_scene_design.md` 可調參數表（分區/傳送成本框架）。
- 依賴的 `guideline.md` 章節：§六 地圖與關卡設計（6.1 世界地圖架構、6.5 興趣點）。
- 依賴的其他 `lineage/*.md`：`design/monster_design_and_spawning.md`（密度）、`design/pvp_pk_karma_system.md`（分區 PK）、`design/castle_siege_and_taxation.md`（攻城區）。
- sink 登記：傳送費/回城卷軸屬既有 `map_scene_design.md` 傳送成本類，引用 `mechanisms/economy_trading.md` 消耗登記表既有列。
- IP 自我檢查：城鎮/城堡名稱全部原創；原版地名僅出現於第二節引用。

## 六、開放問題 (Open Questions)

- 地下迷宮是否首發即開 3 層，或分里程碑逐層開放（傾向後者，見 `ops/development_roadmap.md`）。
