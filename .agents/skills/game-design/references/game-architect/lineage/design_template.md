# 前瞻設計骨架 (Forward-Design Template)

> 本骨架供 `lineage/` 全部內容檔（`design/`、`tech/`、`ops/`）複製使用。
> 與 `mechanisms/design_template.md` 的 11 節骨架不同：該骨架服務「跨遊戲可重用的機制模板」，
> 本骨架服務「重建單一具體遊戲的前瞻規格」，故拿掉跨類型適配與 Bartle 動機映射，
> 換上防重複複製的 `原版行為對照` 節與強制的 `交叉引用` 節。
> 格式慣例沿用 `mechanisms/system_mechanism_guidelines_spec.md`：不使用粗體、Mermaid 邊線文字雙引號、繁中為主英文括號、檔名小寫底線。

## 骨架結構 (Skeleton)

```markdown
# <系統名稱> (<English Name>)

## 一、定位與範圍 (Purpose & Scope) [必備]

- 本檔涵蓋：...
- 明確排除：...（排除項指向負責的其他 `lineage/*.md`）
- 在整體體驗支柱（經濟 / 社交 / 風險）中的角色：...

## 二、原版行為對照 (Reference Behavior) [必備]

僅列「行為摘要 + 引用位置」，禁止整段轉貼既有研究的表格或原文：

| 原版行為摘要 | 引用位置 |
| --- | --- |
| ... | `lineage_calculation.md` <章節名> |

## 三、Clone 設計規則 (Our Design Rules) [必備]

本檔真正的前瞻設計內容：規則列表、狀態機、流程，視需要附 Mermaid 圖。
與原版刻意不同之處須標註 `[偏離原版]` 並附一句理由。

## 四、數值與參數表 (Values & Parameters) [必備]

本 clone 採用的具體數值/公式（公式框架可引用既有研究，但取值為本檔決定）：

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References) [必備]

- 依賴的 `mechanisms/*.md`：...
- 依賴的 `guideline.md` 章節：...
- 依賴的其他 `lineage/*.md`：...
- sink 登記：本檔定義的消耗是否已登記於 `mechanisms/economy_trading.md` 消耗登記表
- IP 自我檢查：本檔無原版文案轉貼、無原版專有名詞作為 clone 命名（規則見 `ops/legal_ip_risk.md`）

## 六、開放問題 (Open Questions) [選配]

## 七、檢查清單 (Checklist) [選配]
```

## 使用規則 (Usage Rules)

1. 五個 `[必備]` 節不可省略；`tech/`、`ops/` 檔的第二節可簡化為「原版/業界慣行對照」。
2. 第二節是薄腰檢查點：只寫一句話摘要與精確引用（檔名 + 章節名），深度推導一律留在 `lineage_calculation.md`、`monster_spawning.md`、`mechanisms/`。
3. 第四節數值為 clone 的`取值決定`，非原版考據；原版數值只出現在第二節的引用。
4. 每檔完成後跑 `ops/legal_ip_risk.md` 的智財檢查點與本骨架第五節自我檢查。
5. 篇幅控制在 1-5 頁（約 60-300 行）。
