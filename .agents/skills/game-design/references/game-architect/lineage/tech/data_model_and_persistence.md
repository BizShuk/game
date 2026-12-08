# 資料模型與持久化 (Data Model & Persistence)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：核心資料實體、交易一致性、審計日誌、存檔頻率、綱要演進策略。
- 明確排除：資料庫產品選型（實作期決定）、伺服器拓撲（見 `tech/server_architecture_and_protocol.md`）。
- 角色：資料庫是`唯一真相來源 (single source of truth)`——裝備實例、強化結果、城堡持有權的可信度全繫於此。

## 二、業界慣行對照 (Reference Behavior)

| 慣行摘要 | 引用位置 |
| --- | --- |
| 存檔與資料持久化框架（頻率/一致性/回滾） | `guideline.md` §十四 存檔與資料持久化 |
| 血盟資料需求（成員/職級/金庫） | `mechanisms/clan_system.md` 系統規則與狀態 |

## 三、Clone 設計規則 (Our Design Rules)

核心實體關係：

```mermaid
erDiagram
    ACCOUNT ||--o{ CHARACTER : "擁有"
    CHARACTER ||--o{ ITEM_INSTANCE : "持有"
    CHARACTER }o--o| CLAN : "隸屬"
    CLAN ||--o| CASTLE : "持有"
    CLAN ||--|| CLAN_VAULT : "金庫"
    ITEM_INSTANCE }o--|| ITEM_TEMPLATE : "實例化"
    CHARACTER ||--o{ AUDIT_LOG : "行為記錄"
```

規則：

1. `裝備實例化`：每件裝備是獨立實例（實例 ID + 模板 ID + 強化值 + 來源戳記），非堆疊計數——死亡掉落、交易、爆裂都是實例級操作，可完整追溯一件 +8 武器的一生。
2. `交易一致性`：交易、強化、擺攤成交、金庫進出全部走資料庫交易 (transaction)；強化的「判定 → 寫結果 → 通知」為單一原子操作，杜絕斷線重送複製或竄改爆裂結果。
3. `審計日誌`：交易/強化/掉落/金庫四類行為全量記錄（行為者、對象實例、前後狀態、時間）；RMT 偵測（`design/economy_and_trading.md` 規則 6）與客服仲裁皆查此表。
4. 存檔頻率：角色狀態變更即寫（金錢/物品/經驗）；位置類低頻批次寫（30 秒）——斷電最多回退 30 秒位置，不回退資產。
5. 城堡持有權：僅由攻城結算服務寫入，帶結算回合 ID——防止任何其他路徑（含 GM 工具誤操作）變更持有權而無審計。
6. 綱要演進：模板資料（怪物/物品/技能數值表）與實例資料分庫；模板改版帶版本號熱更新，實例綱要變更走遷移腳本 + 灰度。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 資產寫入 | 即時（同步交易） | 規則 4 | 資產不回退原則 |
| 位置寫入 | 30 秒批次 | 規則 4 | |
| 審計保留 | 全量 180 天、彙總永久 | 客服/RMT 需求 | |
| 實例來源戳記 | 掉落怪物 ID / 合成批次 / 商店 | 規則 1 | 洗錢追溯用 |
| 備份 | 每日全量 + 連續增量 | 災難恢復 RPO ≤ 5 分鐘 | |
| 模板版本 | 語意化版本，伺服器與客戶端雙驗證 | 規則 6 | |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：§十四 存檔與資料持久化。
- 依賴的 `mechanisms/*.md`：`clan_system.md`（血盟/金庫資料需求）。
- 依賴的其他 `lineage/*.md`：`design/enchanting_and_safety_value.md`（原子強化）、`design/economy_and_trading.md`（RMT 偵測）、`design/castle_siege_and_taxation.md`（持有權寫入）、`tech/server_architecture_and_protocol.md`（審計上游）。
- sink 登記：不適用。
- IP 自我檢查：無原版程式或綱要參考（clean-room）。

## 六、開放問題 (Open Questions)

- 審計日誌量級估算需封測實際數據；若全量 180 天成本過高，降級方案為高風險行為（強化 +6 以上、萬元級交易）全量、其餘採樣。
