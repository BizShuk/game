# 裝備與道具 (Equipment & Items)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：武器分類、七部位防具配置、稀有度分層、綁定與流通策略、道具類別總表。
- 明確排除：強化規則（見 `design/enchanting_and_safety_value.md`）、掉落率（見 `design/monster_design_and_spawning.md`）、市場定價（見 `design/economy_and_trading.md`）。
- 角色：低綁定 + 死亡掉落 + 強化爆裂構成道具循環的三個排水孔——裝備是會流動、會消失的資產，不是永久勳章。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 七大防禦部位各有 AC 權重與戰術角色 | `lineage_calculation.md` 七大防禦部位與戰術配置 |
| 頂級武器對一般武器約 ×1.5-×2.0 倍率；情境特攻讓弱武器保有市場 | `mechanisms/case_study_lineage.md` 四、道具與強化對照 |
| 經典期幾乎全裝備可交易可掉落，高流通道具循環 | `mechanisms/case_study_lineage.md` 四（綁定規則） |
| 套裝與功能鞋款的數值權衡案例 | `lineage_calculation.md` 經典套裝、Boss 道具與手作神裝之數值權衡 |

## 三、Clone 設計規則 (Our Design Rules)

裝備部位：武器 1 + 防具 7（頭盔/上衣/鎧甲/斗篷/手套/鞋/盾）+ 飾品 2（戒指/項鍊）。

稀有度分層：

| 層級 | 取得 | 定位 |
| --- | --- | --- |
| `普及 (common)` | 商店販售 | 白牌，強化賭注的本體 |
| `精良 (fine)` | 一般怪掉落 | 練級期主力 |
| `稀有 (rare)` | 頭目掉落 | 特攻/功能性，情境價值 |
| `工藝 (crafted)` | 手作產線（見 `design/economy_and_trading.md`） | 原料清單昂貴的準頂級 |
| `傳世 (relic)` | 極低率頭目掉落 | 全服可數的頂點，非畢業必需 |

規則：

1. `低綁定策略`：全部裝備可交易、可擺攤、可死亡掉落。`[偏離原版]` 唯一例外是新手保護——20 級以下角色的商店起始裝不掉落，降低棄坑率但不影響主經濟。
2. 倍率鐵律：`傳世` 對 `普及` 同型武器的期望傷害倍率鎖在 ×2.0 以內——差距靠強化與技術補，不靠稀有度輾壓。
3. 每部位防具在 AC 之外最多附帶一條功能屬性（負重、MR、屬性抗性），避免詞綴通膨。
4. 情境特攻（對種族附加傷害）只掛在 `精良`/`稀有` 層——讓中端裝備有不可替代的使用場景。
5. 道具類別總表：裝備/消耗品（藥水、卷軸、箭矢、技能書）/材料（手作原料）/貴重品（交易媒介型，見 `design/economy_and_trading.md`）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 部位 AC 權重 | 鎧甲 40% / 盾 15% / 頭盔 10% / 其餘四件各 8%-9% | 權重框架引第二節七部位研究 | 取值本檔定 |
| 稀有度傷害倍率 | common 1.0 / fine 1.2 / rare 1.4 / crafted 1.7 / relic 2.0 | 規則 2 鐵律 | 期望值以 `design/combat_damage_model.md` DPS 公式驗算 |
| 特攻幅度 | `+roll(1, 20)` 對指定種族 | 引 `design/combat_damage_model.md` | |
| relic 掉落率 | 0.01%-0.05%（僅頭目） | 全服可數原則 | 掉落廣播 |
| 新手保護線 | 20 級以下起始裝不掉落 | 規則 1 例外 | 其餘一律可掉落 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`item_planning.md` 可調參數表（稀有度/綁定框架）。
- 依賴的 `lineage_calculation.md`：七部位、套裝與鞋款權衡（研究引用）。
- 依賴的其他 `lineage/*.md`：`design/combat_damage_model.md`（區間與倍率驗算）、`design/enchanting_and_safety_value.md`（白牌賭注）、`design/death_penalty_and_risk.md`（死亡掉落）、`design/economy_and_trading.md`（流通與手作）。
- sink 登記：裝備消失路徑（爆裂/掉落/損耗）分別由強化、死亡懲罰、經濟三檔登記；本檔只定義資產本身。
- IP 自我檢查：裝備名稱實作時全部原創；原版裝備名僅出現於第二節研究引用。

## 六、開放問題 (Open Questions)

- 裝備耐久度（損耗 sink）首發是否啟用——傾向不啟用（爆裂 + 掉落已足量），列入 `design/economy_and_trading.md` 的備援 sink 清單。
