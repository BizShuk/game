# 戰鬥與傷害模型 (Combat & Damage Model)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：傷害公式骨架、命中/迴避判定流程、小型/大型目標雙數值機制、PVE 與 PVP 的差異化規則。
- 明確排除：技能與魔法傷害細項（見 `design/magic_and_skills.md`）、武器數值分布（見 `design/equipment_and_items.md`）、衍生屬性換算（見 `design/stats_and_growth.md`）。
- 角色：骰子區間式傷害是全遊戲數值的地基——武器價值、強化邊際效益、AC 每一點的重量都由此推導。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 傷害採離散均勻骰子區間而非線性膨脹，繼承桌上角色扮演傳統 | `lineage_calculation.md` 導言與歷史脈絡 |
| 武器對小型/大型目標各有獨立攻擊力；玩家判定為小型目標 | `lineage_calculation.md` 小怪與大怪傷害機制 |
| PVE 有職業別隨機減免公式，改變傷害分布重心而非只降平均 | `lineage_calculation.md` PVE 傷害隨機減免與重心偏移 |
| PVP 與 PVE 平衡藉雙數值解耦 | `mechanisms/case_study_lineage.md` 五、怪物與生怪對照 |

## 三、Clone 設計規則 (Our Design Rules)

判定流程（單次普通攻擊）：

```mermaid
flowchart TD
    A["攻擊發動"] --> B{"命中判定<br/>攻方命中 vs 守方 AC 迴避"}
    B -->|"未命中"| M["Miss，顯示閃避"]
    B -->|"命中"| C{"目標體型判定"}
    C -->|"小型（玩家與小型怪）"| DS["取武器小型攻擊區間骰傷害"]
    C -->|"大型怪"| DL["取武器大型攻擊區間骰傷害"]
    DS --> E["加 STR/DEX 加成與強化值"]
    DL --> E
    E --> F{"PVE？"}
    F -->|"是"| G["套用職業隨機減免（重心偏移）"]
    F -->|"否"| H["直接結算"]
    G --> I["扣 HP"]
    H --> I
```

規則：

1. `雙數值解耦`：每把武器有 `dmg_small` 與 `dmg_large` 兩組區間；PVP 永遠走 `dmg_small`。調 PVE 不動 PVP，反之亦然。
2. 傷害為離散均勻分布 `uniform[min, max]`；強化 +1 = 區間整體 +1（絕對值加成，見 `design/enchanting_and_safety_value.md`）。
3. 命中判定：`hit% = base 75% + 攻方命中修正 - 守方 AC 迴避`，夾在 [5%, 95%]——保底命中與保底迴避各 5%。`[偏離原版]` 原版無明示夾限，clone 加保底避免極端配裝出現 100%/0% 的退化局面。
4. 屬性相剋：武器可帶對特定種族（不死、龍族等）的附加隨機傷害，作為情境價值（弱武器保有市場的機制）。
5. 攻速採檔位制（很慢/慢/普通/快/很快），由武器決定、DEX 微調檔位內出手間隔。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 命中公式 | `clamp(75 + atk_hit - ac_evasion, 5, 95)`% | 本檔規則 3 | AC 迴避換算見 `design/stats_and_growth.md` |
| 傷害公式 | `roll(min,max) + str_bonus + enchant + special` | 骰子區間框架 | 框架引 `lineage_calculation.md` DPS 章 |
| DPS 期望 | `E[dmg] × hit% × attacks_per_sec` | 平衡驗算用 | 各武器期望值表放 `design/equipment_and_items.md` |
| PVE 減免 | 精靈 `roll(0, ⌊(10-AC)/3⌋)`、法師 `roll(0, ⌊(10-AC)/5⌋)`、其餘 0 | 框架引第二節研究 | 只作用於受怪物攻擊 |
| 種族特攻 | `+roll(1, 20)` 對指定種族 | 情境價值 | 掛在特定武器上 |
| 攻速檔位 | 0.8 / 1.0 / 1.2 / 1.5 / 1.8 次/秒 | 五檔 | DEX 每 6 點縮 2% 間隔 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§5.2 傷害計算公式、§5.3 命中與迴避、§5.4 屬性相剋。
- 依賴的 `lineage_calculation.md`：武器 DPS 演算法、雙數值機制、PVE 減免（皆僅引用框架）。
- 依賴的其他 `lineage/*.md`：`design/stats_and_growth.md`（AC/STR 輸入）、`design/equipment_and_items.md`（武器區間）、`design/enchanting_and_safety_value.md`（強化加成）、`design/monster_design_and_spawning.md`（怪物體型與 AI）。
- sink 登記：本檔不新增 sink（藥水耗材歸 `design/economy_and_trading.md`）。
- IP 自我檢查：公式為框架引用 + 原創取值；無原版文案轉貼。

## 六、開放問題 (Open Questions)

- 弓的彈藥（箭矢）是否作為耗材 sink 納入——傾向納入，待 `design/economy_and_trading.md` 彙總時定案。
