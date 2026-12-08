# 商業化與營運 (Monetization & Live Ops)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：商業模式決策、付費點邊界（P2W 防線）、上線後內容節奏、營運指標。
- 明確排除：機率公開與分級的法務細節（見 `ops/legal_ip_risk.md`）、經濟參數本體（見 `design/economy_and_trading.md`）。
- 角色：商業化不得侵蝕三支柱——付費買方便可以，付費買強度會摧毀強化 sink 與 PK 風險的可信度。

## 二、原版/業界對照 (Reference Behavior)

| 摘要 | 引用位置 |
| --- | --- |
| 原版經典期為訂閱制（點數計時），經濟自持 | `mechanisms/case_study_lineage.md` 七、經濟系統對照 |
| 商業化與營運框架（定價/賽季/留存） | `guideline.md` §十五 商業化與營運 |
| 強化博弈的機率公開義務 | `ops/legal_ip_risk.md`、`design/enchanting_and_safety_value.md` |

## 三、Clone 設計規則 (Our Design Rules)

1. 商業模式：`買斷入場 + 月費訂閱` 雙軌（買斷含首月）。`[偏離現代慣行]` 不採 F2P——F2P 必然走向販售強度或販售抽選，與本 clone 的重風險經濟不相容；訂閱制同時是外掛/工作室帳號的成本門檻（RMT 防線的商業面）。
2. 付費邊界白名單（僅允許）：外觀（時裝/寵物皮膚，不入戰鬥數值）、倉庫擴充、頻道表情——全部不進入交易市場，不與金幣互通。
3. 付費黑名單（永不販售）：強化卷軸與機率道具、裝備、金幣、經驗加成——寫入本檔即為決策記錄，變更需推翻本檔。
4. 內容節奏：呼應任務刻意稀缺（`design/quests_and_endgame_gaps.md`），營運內容以`事件`（季節入侵）與`經濟事件`（限時手作配方）為主，每季 ≤ 2 次；大型版本（新地圖/新城堡）每年 1-2 次。
5. 賽季系統與通行證：`不採用`（`guideline.md` §15.4 決策性引用）——賽季重置與永續資產世界觀衝突。
6. 營運指標四件套：回收率（≥ 85%）、標準籃物價指數（週報）、活躍血盟數與攻城參與盟數、RMT 偵測命中率。指標源見 `design/economy_and_trading.md` 與 `tech/data_model_and_persistence.md` 審計日誌。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 依據 | 備註 |
| --- | --- | --- | --- |
| 定價結構 | 買斷（含 30 天）+ 月費 | 規則 1 | 實際價格依市場定價研究，本檔不定 |
| 外觀商城上架節奏 | 每月一批，無限時 FOMO 設計 | 規則 2 | 不做限時焦慮販售 |
| 事件頻率上限 | 每季 ≤ 2 次 | `design/quests_and_endgame_gaps.md` | 同源約束 |
| 大版本 | 每年 1-2 次 | 規則 4 | 新城堡優先於新職業 |
| 回收率紅線 | < 80% 觸發經濟參數調整流程 | `design/economy_and_trading.md` | 營運鐵律 |
| 訂閱寬限 | 到期後 7 天唯讀登入（可聊天/擺攤下架，不可戰鬥） | 留存緩衝 | |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§十五 商業化與營運（15.1-15.5；15.4 賽季為決策性引用：不採用）。
- 依賴的其他 `lineage/*.md`：`design/economy_and_trading.md`（sink/source 一致性檢查——付費點不得成為隱形水龍頭）、`design/quests_and_endgame_gaps.md`（節奏同源）、`ops/legal_ip_risk.md`（機率公開/分級）、`tech/data_model_and_persistence.md`（指標資料源）。
- sink 登記：商城為法幣交易，不進入遊戲內金幣循環，不登記為 sink。
- IP 自我檢查：無原版內容引用需求；宣傳文案不得使用原版名稱做比較性行銷（`ops/legal_ip_risk.md` 商標列）。

## 六、開放問題 (Open Questions)

- 買斷 + 月費在目標市場的接受度需定價研究；備援方案為「免費試玩至 20 級（新手保護線）+ 訂閱解鎖」，不動付費邊界白名單。
