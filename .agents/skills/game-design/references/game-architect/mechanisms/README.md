# 系統機制設計指南 (System Mechanism Design Guidelines)

本目錄收錄 `通用的遊戲系統機制設計指南`——不綁定特定遊戲、可被不同類型遊戲設計遵循的機制框架與數值模板。每份文件涵蓋：機制定位、玩家動機、核心循環、系統規則、可調參數表（含建議範圍與公式模板）、經濟影響、反作弊、跨類型適配與設計檢查清單。

## 使用方式 (How to Use)

1. 設計新機制時，先讀 `design_template.md` 了解統一骨架，複製後逐節填寫。
2. 參考既有機制檔的寫法：`可調參數表` 是每份文件最重要的可重用資產，公式一律用 `base * growth^level` 風格的通用記法。
3. `薄腰式 (thin-waisted)` 原則：深度推導（演算法、案例數學）一律交叉引用 `guideline.md`、`monster_spawning.md` 與反推案例，機制檔本身不重複。
4. 任何機制定義的金幣/資源 `sink` 必須登記至 `economy_trading.md` 的消耗登記表。

## 機制索引 (Mechanism Index)

| 檔案                        | 範疇                                                     | 覆蓋深度                 |
| --------------------------- | -------------------------------------------------------- | ------------------------ |
| `design_template.md`        | 通用機制設計模板（骨架 + 填寫指引）                      | 模板                     |
| `clan_system.md`            | 血盟/公會系統：小屋、權限矩陣、貢獻度                    | `全新`                   |
| `gambling_racing.md`        | 賭博競賽系統：賭狗競賽、賠率模型、RTP、責任設計          | `全新`                   |
| `pvp_siege.md`              | PVP/攻城戰：排程、城主稅、評分配對                       | `大部分全新`             |
| `item_planning.md`          | 道具規劃：分類學、綁定矩陣、稀有度與強化                 | `薄腰式`                 |
| `monster_stats_spawning.md` | 怪物數值與生怪規則：成長曲線、密度、重生                 | `薄腰式`                 |
| `map_scene_design.md`       | 場景地圖：分區層級、難度斜率、傳送網                     | `薄腰式`                 |
| `quest_activity.md`         | 任務與活動：日常週常節奏、獎勵預算、限時檔期             | `框架 + 數值模板`        |
| `economy_trading.md`        | 經濟與交易：總量調控、交易稅、消耗登記表 (Sink Registry) | `薄腰式 + 彙總`          |
| `weather_season.md`         | 天氣/季節：規則調變器、馬可夫天氣鏈、季節限定            | `框架 + 數值模板`        |
| `pet_mount.md`              | 寵物/坐騎：養成曲線、飼養 sink、情感綁定                 | `框架 + 數值模板`        |
| `ranked_ladder.md`          | 排位賽：MMR/段位分離、賽季軟重置、行為分                 | `自 pvp_siege.md 深化`   |
| `social_friends.md`         | 社交/好友：好感度、師徒、婚姻、騷擾防治                  | `框架 + 數值模板`        |
| `achievement_system.md`     | 成就：四軸分類、展示型獎勵、完成度心理                   | `框架 + 數值模板`        |
| `crafting_life_skills.md`   | 製造/生活技能：專精分工、品質分級、產線                  | `自 guideline §8.4 深化` |
| `case_study_lineage.md`     | 案例反推：以經典天堂逐機制對照參數實例                   | `深度案例`               |

## 機制關聯 (Mechanism Relations)

```mermaid
flowchart TD
    T["design_template.md<br/>(統一骨架)"] -.->|"骨架約束"| ALL["全部機制檔"]
    C["clan_system.md"] -->|"城堡持有單位"| P["pvp_siege.md"]
    M["map_scene_design.md"] -->|"分區 PVP 規則"| P
    P -->|"評分節深化"| R["ranked_ladder.md"]
    W["weather_season.md"] -->|"排位鎖定中性天候"| R
    MS["monster_stats_spawning.md"] -->|"掉落產出"| I["item_planning.md"]
    I -->|"品質/綁定/分解"| CR["crafting_life_skills.md"]
    W -->|"限定素材/生怪調變"| CR
    C -->|"組織級社交"| S["social_friends.md"]
    PM["pet_mount.md"] -->|"寵物對戰評分"| R
    A["achievement_system.md"] -.->|"元機制：記帳全部玩法"| ALL
    C -->|"維護費 sink"| E["economy_trading.md"]
    G["gambling_racing.md"] -->|"抽成 sink"| E
    P -->|"稅收轉移"| E
    I -->|"修理/強化 sink"| E
    M -->|"傳送費 sink"| E
    Q["quest_activity.md"] -->|"獎勵產出 / 上繳 sink"| E
    PM -->|"飼養 sink"| E
    CR -->|"製造損耗 sink"| E
    S -->|"儀式費 sink"| E
    L["case_study_lineage.md"] -.->|"逐機制參數實例"| ALL
```

## 待補機制 (Backlog)

已完成第一、二批（見上方索引）。後續候選：

- [x] 天氣/季節系統 (Weather & Season) → `weather_season.md`
- [x] 寵物/坐騎系統 (Pet & Mount) → `pet_mount.md`
- [x] 排位賽細節 (Ranked Ladder) → `ranked_ladder.md`
- [x] 社交/好友系統 (Social & Friends) → `social_friends.md`
- [x] 成就系統 (Achievement) → `achievement_system.md`
- [x] 製造/生活技能系統 (Crafting & Life Skills) → `crafting_life_skills.md`
- [x] 深度案例導向版本（天堂） → `case_study_lineage.md`
- [ ] 房屋/家園系統 (Housing)：個人宅邸、家具、鄰里社區
- [ ] 變身/職業轉職系統 (Transformation & Class Change)：build 多樣性
- [ ] 通行證/賽季商業化 (Battle Pass)：自 `guideline.md` §15.4 深化
- [ ] 深度案例導向版本（其他遊戲）：以放置型/大逃殺等不同類型再做一輪對照
