# 天堂 Clone 前瞻設計 (Lineage Clone Forward Design)

以經典《天堂 (Lineage)》（龍之谷版本前）為原型的 clone 前瞻設計文件集——每個面向一份文件（1-5 頁）。
既有研究（`lineage_calculation.md`、`monster_spawning.md`、`mechanisms/case_study_lineage.md`）為`反推研究`；本文件集為`正向設計 (forward design)`：引用研究、自行取值、原創命名。

## 版權聲明 (Copyright Notice)

遊戲機制不受著作權保護，本文件集以原創文字與原創取值描述機制；原版專有名詞僅出現於各檔第二節之研究引用，clone 內全部命名、美術、文案均為原創。完整約束見 `ops/legal_ip_risk.md`（全域強制約束檔）。

## 使用方式 (How to Use)

1. 新增/修改任何檔案前，先複製 `design_template.md` 骨架（5 個必備節）。
2. 第二節「原版行為對照」只放摘要 + 引用位置，深度推導留在既有研究（薄腰式）。
3. 定義新 sink 時，經 `design/economy_and_trading.md` 總帳彙總後登記至 `mechanisms/economy_trading.md` 消耗登記表。
4. 與原版刻意不同處標註 `[偏離原版]` 並附理由。

## 文件索引 (Index)

### design/ — 玩法設計

| 檔案 | 範疇 |
| --- | --- |
| `design/world_and_maps.md` | 世界地理、城鎮/城堡分布、分區、傳送網 |
| `design/character_classes.md` | 四職業定位、裝備限制矩陣、新職業決策 |
| `design/stats_and_growth.md` | 六圍、經驗曲線、AC/MR 衍生框架 |
| `design/combat_damage_model.md` | 傷害公式、命中迴避、雙數值解耦 |
| `design/magic_and_skills.md` | 技能書制、魔法分階、詠唱打斷 |
| `design/monster_design_and_spawning.md` | 怪物分級、畫面外生成落地、掉落表 |
| `design/equipment_and_items.md` | 七部位防具、稀有度分層、低綁定策略 |
| `design/enchanting_and_safety_value.md` | 安定值、爆裂 sink、機率揭露 |
| `design/day_night_and_vision.md` | 日夜循環、夜視手段、不採用天氣之決策 |
| `design/clan_and_blood_pledge.md` | 血盟門檻、職級權限、據點雙通道 |
| `design/castle_siege_and_taxation.md` | 四城攻城、聖印判定、城主稅 (transfer) |
| `design/pvp_pk_karma_system.md` | 三色正義值、制裁、復仇權 |
| `design/death_penalty_and_risk.md` | 經驗損失、掉裝分層、復活方式 |
| `design/pets_and_familiars.md` | 寵物三型、淺層養成之刻意決策 |
| `design/quests_and_endgame_gaps.md` | 任務刻意稀缺、排位/成就不採用之決策記錄 |
| `design/economy_and_trading.md` | 貨幣、sink 總帳、交易通道、手作產線 |

### tech/ — 技術

| 檔案 | 範疇 |
| --- | --- |
| `tech/server_architecture_and_protocol.md` | 伺服器權威、分片、tick 同步、反作弊 |
| `tech/client_architecture.md` | 2D 等角 thin client、資產管線、效能預算 |
| `tech/data_model_and_persistence.md` | 裝備實例化、交易一致性、審計日誌 |

### ops/ — 交付與法務

| 檔案 | 範疇 |
| --- | --- |
| `ops/development_roadmap.md` | M0-M4 里程碑、驗收標準、風險排序 |
| `ops/monetization_and_live_ops.md` | 買斷+訂閱決策、付費邊界、營運指標 |
| `ops/legal_ip_risk.md` | IP 邊界、禁止事項、智財檢查點（全域約束） |

## 與既有研究的關係 (Relations)

```mermaid
flowchart TD
    G["guideline.md 大綱框架"] -->|"章節框架引用"| L["lineage/ 前瞻設計"]
    R1["lineage_calculation.md 數值研究"] -->|"公式框架引用"| L
    R2["monster_spawning.md §⑦⑧ 生怪研究"] -->|"機制引用"| L
    R3["mechanisms/case_study_lineage.md 機制對照"] -->|"參數實例引用"| L
    M["mechanisms/*.md 通用模板"] -->|"參數框架引用 不整段複製"| L
    L -->|"sink 登記"| E["mechanisms/economy_trading.md 消耗登記表"]
```

## 撰寫/閱讀順序 (Order)

`ops/legal_ip_risk.md`（全域約束）→ `design/` 依依賴序（world → classes → stats → combat → magic → monster → equipment → enchanting → day_night → clan → siege → pvp → death → pets → quests → economy）→ `tech/` 三檔 → `ops/` 收尾（roadmap → monetization）。
