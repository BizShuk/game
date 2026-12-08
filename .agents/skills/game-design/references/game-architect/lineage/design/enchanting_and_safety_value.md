# 強化與安定值 (Enchanting & Safety Value)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：強化流程三態、安定值規則、祝福卷軸跳級、機率揭露與倫理備註。
- 明確排除：強化對傷害的加成結算（見 `design/combat_damage_model.md`）、卷軸市場價格（見 `design/economy_and_trading.md`）。
- 角色：強化是全遊戲最大的裝備 sink，也是嵌在成長系統裡的博弈機制——`機率 × 賭注 × 派彩` 三要素俱全。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 安定值三型（N>0 / =0 / N/A）與越過後的機率階梯 | `lineage_calculation.md` 強化成功機率與祝福卷軸的跳級機制 |
| 失敗爆裂 = 裝備連本帶利消失，EV < stake 鐵律 | `mechanisms/case_study_lineage.md` 二、博弈機制對照 |
| 祝福卷軸於特定階段有機率跳 2 級 | `lineage_calculation.md` 同上章 |
| 成功率遞減構成頂端產出的軟上限 | `mechanisms/case_study_lineage.md` 二（派彩上限） |

## 三、Clone 設計規則 (Our Design Rules)

強化流程：

```mermaid
flowchart TD
    A["使用強化卷軸於裝備"] --> B{"當前強化 < 安定值？"}
    B -->|"是"| S["必定成功 +1"]
    B -->|"否"| C{"機率判定"}
    C -->|"成功"| S2["+1（祝福卷軸另骰跳級）"]
    C -->|"失敗"| X["裝備與卷軸一同爆裂消失"]
```

規則：

1. 三態結果：安定值內必成；越過安定值後 `成功 / 爆裂` 二擇，無「失敗但保留」的中間態。`[偏離原版對照組]` 不引入防爆符/保底券——保底道具會摧毀 sink 效率與頂端稀缺（此為對現代同類產品的刻意偏離，非對原版）。
2. 安定值三型：一般裝備 N>0；部分稀有裝 N=0（第一次就是賭）；工藝裝 N/A（不可強化，數值直接給滿）。
3. 祝福卷軸：成功時額外骰跳級，僅在 +4→+6 區間允許跳 2 級——「保底一級 vs 賭跳級」的決策深度。
4. `機率全揭露`：強化介面直接顯示當前階級成功率。`[偏離原版]` 一是合規要求（見 `ops/legal_ip_risk.md` 分級與機率公開），二是實測研究已讓機率公開成為事實，藏機率只剩資訊不對稱的壞處。
5. 倫理備註：強化 UI 需有累計消耗提示；未成年帳號適用每日強化次數上限（合規联動）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 安定值 | 武器 +6 / 防具 +4 / 飾品 +0 | 三型框架引第二節 | 取值本檔定 |
| 成功率階梯 | 越過安定值後：33% → 25% → 20% → 14% → 10% → 7% | `success(tier) = base - decay × tier` 階梯化 | 框架引 `lineage_calculation.md` |
| 跳級率 | 祝福卷軸成功時 30% 跳 2 級（限 +4→+6 區間） | 規則 3 | |
| 強化收益 | 每 +1 = 傷害區間 +1；每 +2 = 命中 +1 | 絕對值加成 | 結算見 `design/combat_damage_model.md` |
| 實際頂端 | +9（機率遞減軟上限，無硬上限） | 派彩上限用曲線實現 | 全服 +9 預期個位數 |
| EV 驗算 | 任一階級 `E[裝備價值增幅] < 卷軸+本體期望消耗` | EV < stake 鐵律 | 框架引 `mechanisms/gambling_racing.md` |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`gambling_racing.md`（EV/RTP 驗算框架）、`item_planning.md`（強化曲線框架）。
- 依賴的 `lineage_calculation.md`：強化與安定值體系章（研究引用）。
- 依賴的其他 `lineage/*.md`：`design/equipment_and_items.md`（白牌賭注供給）、`design/combat_damage_model.md`（收益結算）、`design/economy_and_trading.md`（sink 對帳）、`ops/legal_ip_risk.md`（機率公開義務）。
- sink 登記：強化爆裂屬 `mechanisms/economy_trading.md` 消耗登記表既有 `item_planning.md` 強化列，本檔引用不重複新增。
- IP 自我檢查：無原版文案轉貼；機率為原創取值。

## 七、檢查清單 (Checklist)

- [ ] 每一強化階級 EV 驗算通過（EV < stake）
- [ ] 機率顯示值與伺服器實際判定值一致（審計日誌抽查）
- [ ] 白牌供給速率足以支撐爆裂消耗（與 `design/economy_and_trading.md` 對帳）
