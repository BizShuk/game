# 職業系統 (Character Classes)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：四職業定位、職業限定機制、武器防具限制矩陣、新職業納入決策。
- 明確排除：六圍屬性與成長曲線（見 `design/stats_and_growth.md`）、技能樹內容（見 `design/magic_and_skills.md`）。
- 角色：職業是 `社交` 支柱的入口——領主限定建盟讓「當盟主」成為角色選擇，四職業互補迫使組隊。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 僅王族職業可建立血盟，戰力較弱、領導力即定位 | `mechanisms/case_study_lineage.md` 一、血盟系統對照 |
| 職業武器防具限制塑造無單一霸權武器的生態 | `lineage_calculation.md` 結論章 |
| 法師/妖精有 PVE 傷害隨機減免的職業保護 | `lineage_calculation.md` PVE 傷害隨機減免與重心偏移 |

## 三、Clone 設計規則 (Our Design Rules)

四職業一句話定位：

| 職業 | 定位 | 專屬機制 |
| --- | --- | --- |
| `領主 (Lord)` | 社交領導者，個人戰力最弱 | 唯一可建立血盟；轄下增益光環 |
| `騎士 (Knight)` | 近戰最高耐打與物理輸出 | 可裝備全部重甲與雙手武器 |
| `精靈 (Elf)` | 遠程與自然魔法混合，機動 | 弓專精；屬性精靈魔法 |
| `法師 (Mage)` | 最高魔法輸出與功能性 | 全魔法系；傳送/輔助術獨佔 |

規則：

1. 職業於創角時決定，不可轉職。`[偏離原版]` 不引入變身/轉職卷軸類系統——保持職業身分的長期認同（列入 `mechanisms/README.md` backlog 的轉職系統不採用）。
2. 武器防具限制矩陣（`✓` 可用）：

| 裝備類別 | 領主 | 騎士 | 精靈 | 法師 |
| --- | --- | --- | --- | --- |
| 單手劍/鈍器 | ✓ | ✓ | ✓ | ✗ |
| 雙手劍/斧 | ✗ | ✓ | ✗ | ✗ |
| 弓 | ✗ | ✗ | ✓ | ✗ |
| 法杖 | ✓ | ✗ | ✓ | ✓ |
| 重甲（板甲類） | ✓ | ✓ | ✗ | ✗ |
| 輕甲（皮革類） | ✓ | ✓ | ✓ | ✓ |
| 法袍 | ✗ | ✗ | ✓ | ✓ |

3. 暗系斥候型職業（對應原版後期新職業）`首發不納入`：年代考據上其屬龍之谷版本前的末段追加，且其隱身機制與 `design/day_night_and_vision.md` 的偵測系統耦合度高，列入開放問題待二期評估。
4. 職業人口平衡以`裝備市場`調節而非數值 buff：某職業過少時，其專屬裝備掉落價值自然上升（見 `design/economy_and_trading.md`）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 領主建盟等級門檻 | 15 級 | `mechanisms/clan_system.md` 建立門檻參數 | 費用 0，門檻是職業選擇本身 |
| 初始屬性相對值 | 領主均衡 / 騎士 STR CON 高 / 精靈 DEX 高 / 法師 INT 高 | 相對高低，絕對值見 `design/stats_and_growth.md` | 創角可自由分配 5 點 |
| 領主光環 | 半徑 8 格，隊伍命中 +1 | 社交定位的數值化 | `[偏離原版]` 給領主明確組隊價值 |
| 職業 PVE 減免 | 精靈 `⌊(10-AC)/3⌋`、法師 `⌊(10-AC)/5⌋` 型隨機減免 | 公式框架引 `lineage_calculation.md` PVE 減免章 | 取值沿用該框架、參數本檔定 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`clan_system.md` 建立門檻、角色與權限。
- 依賴的 `guideline.md` 章節：§三 角色系統（3.1 職業設計、3.2 角色成長）。
- 依賴的其他 `lineage/*.md`：`design/stats_and_growth.md`、`design/magic_and_skills.md`、`design/clan_and_blood_pledge.md`、`design/equipment_and_items.md`。
- sink 登記：本檔不新增 sink。
- IP 自我檢查：職業名採通用原型名；原版職業名僅出現於第二節與年代考據敘述。

## 六、開放問題 (Open Questions)

- 暗系斥候職業二期是否納入；若納入，隱身/偵測與夜視系統的交互需先在 `design/day_night_and_vision.md` 擴充。
