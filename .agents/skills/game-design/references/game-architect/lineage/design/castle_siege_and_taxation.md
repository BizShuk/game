# 攻城戰與城主稅 (Castle Siege & Taxation)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：攻城週期與宣戰、四城定位、勝負判定、城主稅（transfer）、攻城軍備消耗（sink）。
- 明確排除：攻城時段外的野外 PK（見 `design/pvp_pk_karma_system.md`）、血盟內部權限（見 `design/clan_and_blood_pledge.md`）。
- 角色：攻城是全服儀式感的頂點——稅收把「佔城」從榮譽變成現金流，血盟政治由此自然湧現。

## 二、原版行為對照 (Reference Behavior)

| 原版行為摘要 | 引用位置 |
| --- | --- |
| 每週固定時段攻城，全服儀式感 | `mechanisms/case_study_lineage.md` 三、攻城戰對照 |
| 多城並存讓中型血盟有目標 | 同上（城堡標的列） |
| 城主可設定轄區商店稅率，稅金入城堡金庫——transfer 型經濟鉤子 | 同上（城主稅列）；`mechanisms/economy_trading.md` transfer 與 sink 之區分 |
| 以血盟為單位宣戰、僅血盟可持有城堡 | `mechanisms/case_study_lineage.md` 三（參戰單位） |

## 三、Clone 設計規則 (Our Design Rules)

四城定位（原創命名，地理見 `design/world_and_maps.md`）：

| 城堡 | 稅區 | 特性 |
| --- | --- | --- |
| `曦壘 (Dawnhold)` | 匯流市（最大商業都） | 稅收最高，兵家必爭 |
| `磐岩堡 (Stonewall)` | 磐岩鎮 | 中型稅收，地形易守 |
| `潮港城 (Tidehaven)` | 潮港鎮 | 中型稅收，海路貿易加成 |
| `蔭林砦 (Gladefort)` | 霜嶺哨站 | 稅收最低，鄰接地下迷宮（資源型） |

流程：

```mermaid
flowchart LR
    A["血盟宣戰（週三截止）"] -->|"繳宣戰費 sink"| B["攻城戰 週六 20:00-21:30"]
    B -->|"聖印祭壇被攻方引導成功"| C["城堡易主"]
    B -->|"守方撐到時限"| D["守方續任"]
    C --> E["新城主設定稅率 0%-15%"]
    D --> E
    E -->|"轄區交易抽稅"| F["城堡金庫（transfer）"]
```

規則：

1. 宣戰以血盟為單位，繳宣戰費（sink）；同一城最多受理 4 個宣戰盟（先到先審）。
2. 勝負判定：攻方在時限內對內城 `聖印祭壇` 完成 60 秒不被打斷的引導即易主；守方全程守住即續任。多攻方時互為敵對——三方混戰是特色不是 bug。
3. 城主權益：設定轄區稅率 0%-15%（NPC 商店與擺攤交易皆抽）、金庫提領、城堡倉庫、每週象徵性城主禮包。稅金為 `transfer`（玩家→城主血盟），非 sink，不得計入回收量（`mechanisms/economy_trading.md` 之區分）。
4. 攻城軍備：攻城槌、城門修復材、防守工事均為攻城限定耗材（sink）。
5. `[偏離原版]` 稅率調整每週僅一次且提前 24 小時公告——防止攻城前夕稅率突襲操縱市場。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 公式/依據 | 備註 |
| --- | --- | --- | --- |
| 攻城時段 | 每週六 20:00-21:30（單一時區服內固定） | 全服儀式感 | 四城同時開打，迫使大盟分兵 |
| 宣戰費 | 50,000 金幣/城 | sink | 登記見第五節 |
| 稅率範圍 | 0%-15%，每週調一次 | 規則 3、5 | |
| 聖印引導 | 60 秒，被攻擊即中斷 | 規則 2 | |
| 攻城槌 | 10,000 金幣/座，一次性 | sink | 破門效率遠高於徒手 |
| 城主禮包 | 每週固定金額，遠小於稅收 | 保底激勵 | source，計入產出對帳 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `mechanisms/*.md`：`pvp_siege.md`（攻城參數框架）、`economy_trading.md`（transfer/sink 區分與登記表）。
- 依賴的其他 `lineage/*.md`：`design/clan_and_blood_pledge.md`（宣戰主體/叛逃冷卻）、`design/world_and_maps.md`（攻城區）、`design/economy_and_trading.md`（稅金流與軍備 sink 對帳）、`tech/server_architecture_and_protocol.md`（攻城尖峰負載）。
- sink 登記：宣戰費/攻城軍備為新 sink，由 `design/economy_and_trading.md` 彙總登記；城主稅為 transfer，明確`不`登記為 sink。
- IP 自我檢查：城堡名稱全部原創；原版城名僅出現於第二節研究引用。

## 六、開放問題 (Open Questions)

- 四城同時開打對中小服人口是否過度分散——可能改為隔週兩城輪替，待封測數據（`ops/development_roadmap.md` 里程碑 3）驗證。
