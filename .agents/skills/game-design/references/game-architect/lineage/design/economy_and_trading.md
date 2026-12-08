# 經濟與交易 (Economy & Trading)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：貨幣設計、全 clone sink/source 總帳、交易通道決策、手作產線、RMT 風險原則。
- 明確排除：各 sink 的機制細節（見各來源檔）、稅金流機制（見 `design/castle_siege_and_taxation.md`）。
- 角色：本檔是 `design/` 的收官對帳檔——所有系統的產出與回收在此彙總，`sink 決定壽命`。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 三大 sink（強化爆裂/死亡掉落/消耗品）支撐經濟長期運轉 | `mechanisms/case_study_lineage.md` 七、經濟系統對照 |
| 經典期以面對面交易與擺攤為主，無拍賣行；摩擦即社交內容 | 同上（交易通道列） |
| 手作神裝需高昂原料清單 | `lineage_calculation.md` 手作神裝之巔章 |
| sink/transfer 區分與消耗登記表制度 | `mechanisms/economy_trading.md` |

## 三、Clone 設計規則 (Our Design Rules)

1. 單一主貨幣 `金幣 (gold)`，可交易可掉落；不設戰功幣/綁定幣分層。`[偏離原版對照組]` 現代多幣制是為付費分層服務，與本 clone 的單一市場取向衝突。
2. 交易通道兩層：`面對面交易`（零抽成）+ `擺攤`（限匯流市擺攤區，抽轄區稅）。`不設拍賣行`——搜尋摩擦養出商人玩家與市集文化；紅名禁入擺攤區（防銷贓，回應 `design/pvp_pk_karma_system.md` 開放問題）。
3. 手作產線：材料（怪物掉落/夜間限定/事件限定）→ 工匠 NPC 收費合成 → `工藝 (crafted)` 級裝備。原料清單昂貴且多來源——把分散的掉落物匯流成頂級目標。
4. sink 總帳（全 clone 唯一總表，各來源檔為機制主權、本檔為對帳主權）：

| sink | 來源檔 | 類型 |
| --- | --- | --- |
| 強化爆裂（裝備+卷軸消失） | `design/enchanting_and_safety_value.md` | 資產湮滅 |
| 死亡掉落（轉移+散失） | `design/death_penalty_and_risk.md` | 資產再分配+湮滅 |
| 消耗品（藥水/卷軸/箭矢/技能書/火把/飼料/馴服餌） | 各機制檔 | 常態消耗 |
| 傳送費/回城卷軸 | `design/world_and_maps.md` | 服務費 |
| 宣戰費/攻城軍備 | `design/castle_siege_and_taxation.md` | 事件消耗 |
| 血盟小屋拍賣+維護費 | `design/clan_and_blood_pledge.md` | 資產持有費 |
| 復活費/復活材料 | `design/death_penalty_and_risk.md` | 服務費 |
| 工匠合成費 | 本檔規則 3 | 服務費 |
| 軼聞板情報費 | `design/quests_and_endgame_gaps.md` | 資訊費 |

5. transfer 不入帳：城主稅（玩家→城主血盟）為轉移非回收，明確排除於 sink 統計（`mechanisms/economy_trading.md` 之區分）。
6. RMT 原則：不做官方點卡換金幣；異常交易偵測（單向大額轉移、新帳號高頻交易）走 `tech/data_model_and_persistence.md` 的交易日誌。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 回收率目標 | 月回收 ≥ 月產出 85% | `sink 決定壽命` | 低於 80% 觸發參數調整流程 |
| 產出來源上限 | 怪物金幣 ≥ 90%、任務 < 3%、其他 < 7% | 水龍頭集中管理 | `design/quests_and_endgame_gaps.md` 對帳 |
| 擺攤稅 | 隨轄區稅率 0%-15% | transfer | 入城堡金庫 |
| 工匠合成費 | 原料市值的 10%-15% 金幣 | sink | |
| 手作原料來源數 | 每件工藝裝 ≥ 4 種來源（含 1 種夜間/事件限定） | 匯流設計 | |
| 通膨監控 | 標準籃物價指數（藥水/卷軸/白牌裝）週報 | 營運儀表 | 見 `ops/monetization_and_live_ops.md` |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`economy_trading.md`（消耗登記表 + transfer 區分）、`crafting_life_skills.md`（產線框架）。
- 依賴的 `lineage_calculation.md`：手作神裝章（原料清單設計的研究依據）。
- 依賴的其他 `lineage/*.md`：第三節 sink 總帳所列全部來源檔。
- sink 登記：本檔為 `lineage/` 對 `mechanisms/economy_trading.md` 消耗登記表的登記窗口——新增列：`死亡掉落 (death drop)`（來源 `design/death_penalty_and_risk.md`）；其餘併入既有強化/消耗品列。
- IP 自我檢查：無原版文案轉貼；貨幣與產線命名原創。

## 七、檢查清單 (Checklist)

- [ ] sink 總帳與各來源檔第五節登記聲明一一對應，無孤兒 sink
- [ ] `mechanisms/economy_trading.md` 消耗登記表已新增死亡掉落列
- [ ] 回收率儀表上線於封測（`ops/development_roadmap.md` 里程碑 2）
