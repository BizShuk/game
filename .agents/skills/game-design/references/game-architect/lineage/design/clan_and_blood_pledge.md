# 血盟系統 (Clan / Blood Pledge)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：血盟建立門檻、成員上限與職級權限、血盟據點、跳槽冷卻與叛逃防治。
- 明確排除：攻城宣戰與城堡持有（見 `design/castle_siege_and_taxation.md`）、好友/聊天頻道等一般社交（不設獨立檔，掛於本檔第三節末）。
- 角色：血盟是 `社交` 支柱的主體——留存靠人際綁定，血盟即玩家自產內容（政治、結盟、世仇）的容器。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 僅王族職業可建盟，機會成本替代建立費用 | `mechanisms/case_study_lineage.md` 一、血盟系統對照 |
| 成員上限隨盟主等級成長；退盟有再加入等待期 | 同上（`cap = base + level × increment` 對應） |
| 血盟據點雙通道：購買小屋 vs 攻城取得城堡 | 同上（血盟小屋列） |
| 通用參數框架（門檻/上限/權限/冷卻） | `mechanisms/clan_system.md` 可調參數表 |

## 三、Clone 設計規則 (Our Design Rules)

1. 建立：僅 `領主 (Lord)` 職業、15 級以上可建盟；無金錢門檻——選領主職業本身就是成本（個人戰力最弱）。
2. 職級與權限矩陣：

| 職級 | 邀請/踢除 | 開戰宣告 | 金庫提領 | 據點管理 |
| --- | --- | --- | --- | --- |
| `盟主`（領主本人） | ✓ | ✓ | ✓ | ✓ |
| `守護騎士`（副官，至多 3 人） | ✓ | ✗ | 限額 | ✓ |
| `精英` | ✗ | ✗ | ✗ | ✗ |
| `一般` | ✗ | ✗ | ✗ | ✗ |

3. 據點雙通道：`血盟小屋`（金幣直購，稀缺數量制——每城鎮限量拍賣）與 `城堡`（攻城戰取得，附帶稅收，見 `design/castle_siege_and_taxation.md`）。小屋提供倉庫與集合點，不提供戰力加成。
4. 叛逃防治：退盟/被踢後 72 小時不可加入任何血盟；攻城宣戰期間退盟者冷卻加倍——防攻城前間諜跳槽。
5. 血盟金庫：成員可捐入不可提領（除授權職級）；金庫動線全量日誌（見 `tech/data_model_and_persistence.md`）。
6. 一般社交配套（薄設計）：好友清單、密語、血盟頻道；`[偏離原版]` 不做跨盟同盟系統的正式機制——結盟留給玩家口頭政治，降低系統複雜度並保留背刺的敘事空間（`mechanisms/social_friends.md` 的深度功能不採用）。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 建盟門檻 | 領主 15 級 | `design/character_classes.md` | 費用 0 |
| 成員上限 | `cap = 20 + 盟主等級 × 1`（上限 90） | 框架引 `mechanisms/clan_system.md` | 75 級盟主 = 95 → 夾 90 |
| 副官名額 | 3 | 權限矩陣 | |
| 跳槽冷卻 | 72 小時；宣戰期間 144 小時 | 規則 4 | |
| 小屋供給 | 每城鎮 8-12 間，每週拍賣釋出 | 稀缺數量制 | 金幣 sink，登記見第五節 |
| 小屋維護費 | 每週 5,000 金幣，欠繳兩週收回重拍 | 持續性 sink | |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`clan_system.md` 全篇（參數框架）、`social_friends.md`（決策性引用：深度功能不採用）。
- 依賴的其他 `lineage/*.md`：`design/character_classes.md`（領主限定）、`design/castle_siege_and_taxation.md`（城堡通道）、`design/economy_and_trading.md`（小屋拍賣/維護費對帳）。
- sink 登記：小屋拍賣金與維護費為新 sink，由 `design/economy_and_trading.md` 彙總後登記於 `mechanisms/economy_trading.md` 消耗登記表。
- IP 自我檢查：職級名稱原創；原版職業名僅出現於第二節。

## 六、開放問題 (Open Questions)

- 血盟徽章系統（自訂圖章）牽涉 UGC 審核成本，一期是否提供預設圖庫即可——待 `ops/development_roadmap.md` 排期。
