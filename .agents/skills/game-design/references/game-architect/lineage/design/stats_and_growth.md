# 屬性與成長 (Stats & Growth)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：六圍屬性定義、等級經驗曲線、衍生數值（AC/MR/命中/負重）換算框架、屬性上限。
- 明確排除：傷害公式與命中判定流程（見 `design/combat_damage_model.md`）、死亡經驗損失（見 `design/death_penalty_and_risk.md`）。
- 角色：成長曲線是 `風險` 支柱的計價單位——升級慢 + 死亡扣經驗，讓每一級都有重量。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| AC 為純迴避制（PVP），每點約 2.1% 迴避；AC -45 有實測斷層 bug | `lineage_calculation.md` AC 迴避機制與 AC -45 的數值斷層 Bug |
| AC ≤ -100 後每 -10 轉化 DG/ER；MR 隱性斷點 140/180/220 | `lineage_calculation.md` AC -100 臨界點與 MR Breakpoints |
| 力量與攻速對 DPS 呈邊際遞減 | `lineage_calculation.md` 力量加成與攻速對 DPS 的邊際效應 |

## 三、Clone 設計規則 (Our Design Rules)

六圍定義與主要影響：

| 屬性 | 影響 |
| --- | --- |
| `STR` 力量 | 近戰傷害加成、負重 |
| `DEX` 敏捷 | 遠程傷害加成、攻速檔位、額外 AC |
| `CON` 體質 | HP 成長、負重 |
| `INT` 智力 | 魔法傷害加成 |
| `WIS` 睿智 | MP 成長、魔法抗性 MR 基底 |
| `CHA` 魅力 | 可召喚/馴服單位上限（見 `design/pets_and_familiars.md`） |

成長規則：

1. 升級時 HP/MP 依職業與 CON/WIS 自動成長，含小幅隨機值（骰 HP 文化：同級同職業角色仍有個體差異）。
2. 屬性點：創角自由分配 5 點後固定；50 級起每 5 級贈 1 點自由屬性。`[偏離原版]` 原版屬性幾乎終身固定，clone 給極低速的後期修正空間，降低「創角定終身」的挫折而不破壞 build 認同。
3. AC 迴避採平滑線性，`不重現` AC -45 斷層。`[偏離原版]` 該斷層為原版 bug 而非設計，clone 修正之（引用其成因分析僅作研究）。
4. MR 斷點改為 `明示斷點` 120/160/200，UI 直接顯示當前檔位。`[偏離原版]` 保留斷點帶來的配裝目標感，去掉「隱藏機制靠實測」的資訊不對稱。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 等級上限 | 75（軟上限：65 後經驗需求陡增） | `exp(n) = 120 × 1.13^n` | 框架引 `guideline.md` §3.2 成長曲線 |
| AC 迴避換算 | 每 -1 AC = +2.0% 被擊迴避，全區間線性 | 平滑化取值 | 原版約 2.1%/點，見第二節引用 |
| AC 深水區 | AC ≤ -100 後每 -10 AC 轉 `DG +1` 或 `ER +1` | 框架引 `lineage_calculation.md` | 頂配追求的第二成長軸 |
| MR 斷點 | 120 / 160 / 200，各檔位魔傷減免 +10% | 原創取值 | UI 明示 |
| STR 傷害加成 | 每 2 STR = 傷害 +1，於 STR 30 後每 3 點 +1 | 邊際遞減 | 呼應第二節 DPS 邊際效應研究 |
| 負重 | `capacity = 150 + 6×STR + 4×CON` | 線性 | 超重懲罰移動速度 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§3.2 角色成長（經驗曲線框架）。
- 依賴的 `lineage_calculation.md`：AC/MR/DPS 三章（僅引用框架與研究結論）。
- 依賴的其他 `lineage/*.md`：`design/combat_damage_model.md`（衍生數值的消費端）、`design/death_penalty_and_risk.md`（經驗損失）、`design/character_classes.md`（職業初始值）。
- sink 登記：本檔不新增 sink。
- IP 自我檢查：無原版文案轉貼；數值皆為本檔原創取值。

## 七、檢查清單 (Checklist)

- [ ] 全 AC 區間迴避曲線無不連續點（單元測試涵蓋 -200~+10）
- [ ] 65-75 級所需經驗與 `ops/development_roadmap.md` 的內容節奏對齊
- [ ] MR 檔位 UI 顯示與實際減免一致
