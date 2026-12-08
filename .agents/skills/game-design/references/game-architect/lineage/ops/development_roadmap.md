# 開發路線圖 (Development Roadmap)

## 一、定位與範圍 (Purpose & Scope)

- 本檔涵蓋：里程碑分期、MVP 範疇、驗收標準、風險排序。
- 明確排除：商業模式與上線後營運（見 `ops/monetization_and_live_ops.md`）、團隊組成細節。
- 角色：把 `design/` 與 `tech/` 的規格轉為可驗收的交付序列——先驗證三支柱，再堆內容。

## 二、慣行對照 (Reference Behavior)

| 慣行摘要 | 引用位置 |
| --- | --- |
| 分階段學習/開發路線（原型 → 縱切 → 內容量產） | `guideline.md` 📋 學習路線建議 |
| 開發工具與流程、QA 框架 | `guideline.md` §十七 開發工具與流程、§十八 品質保證 |

## 三、Clone 設計規則 (Our Design Rules)

里程碑序列：

```mermaid
flowchart LR
    M0["M0 技術原型<br/>3 個月"] --> M1["M1 縱切片<br/>4 個月"]
    M1 --> M2["M2 封測 alpha<br/>4 個月"]
    M2 --> M3["M3 公測 beta<br/>3 個月"]
    M3 --> M4["M4 正式上線"]
```

| 里程碑 | 範疇 | 驗收標準 |
| --- | --- | --- |
| `M0 技術原型` | 伺服器權威移動/戰鬥 + 生怪引擎（含畫面外生成與視野檢查）+ thin client 渲染 | 單圖 40 人壓測 tick 穩定；生怪覆蓋率儀表可觀測 |
| `M1 縱切片` | 一鎮一野圖一地城、四職業 20 級、戰鬥/掉落/強化/死亡懲罰全迴路 | 一名玩家可完整體驗「練級 → 掉裝 → 強化 → 爆裂/死亡損失」經濟迴路 |
| `M2 封測 alpha` | 全部 5 鎮 12 野圖、血盟/PK 正義值、擺攤、手作產線、日夜視野 | 回收率 ≥ 80%；防餓死生怪觸發率 < 1%；紅名經濟驗算成立 |
| `M3 公測 beta` | 四城攻城戰、城主稅、事件活動、地下迷宮全 3 層、65-75 級內容 | 攻城尖峰壓測（150 人/圖 × 4 城）通過；稅金流對帳正確 |
| `M4 正式上線` | 商業化上線（見 `ops/monetization_and_live_ops.md`）、營運儀表全開 | 分級與機率公開合規完成（`ops/legal_ip_risk.md`） |

風險排序（高 → 低）：

1. `經濟平衡風險`：sink/source 失衡是同類遊戲最常見死因——M1 起回收率儀表常駐，每里程碑對帳（`design/economy_and_trading.md` 檢查清單）。
2. `技術風險`：攻城尖峰負載——M0 即以攻城規模為壓測目標，不留到 M3。
3. `內容量產風險`：原創美術產能——M1 起資產管線與智財檢查點同步運作，避免上線前返工。
4. `範疇蔓延風險`：`design/quests_and_endgame_gaps.md` 的「不做清單」是防線，任何加系統提案需先推翻該檔決策記錄。

## 四、數值與參數表 (Values & Parameters)

| 參數 | 取值 | 依據 | 備註 |
| --- | --- | --- | --- |
| 總時程 | 約 14 個月至公測 | 里程碑加總 | 純文件估算，實作期校準 |
| 每里程碑智財檢查 | 資產入庫 100% 過檢 | `ops/legal_ip_risk.md` | gate 制 |
| 地下迷宮開放 | M1 一層 → M3 全三層 | `design/world_and_maps.md` 開放問題定案 | 逐層開放 |
| 封測回收率門檻 | ≥ 80%（上線目標 85%） | `design/economy_and_trading.md` | 未達則延後 M3 |

## 五、系統邊界與交叉引用 (Boundaries & Cross-References)

- 依賴的 `guideline.md` 章節：學習路線建議、§十七、§十八。
- 依賴的其他 `lineage/*.md`：全部 design/tech 檔（範疇來源）；`ops/legal_ip_risk.md`（gate）；`ops/monetization_and_live_ops.md`（M4 銜接）。
- sink 登記：不適用。
- IP 自我檢查：無原版內容引用需求。

## 六、開放問題 (Open Questions)

- 攻城四城同開 vs 隔週輪替（`design/castle_siege_and_taxation.md` 開放問題）以 M2 封測人口數據定案。
- 精靈屬性系首發範圍（`design/magic_and_skills.md` 開放問題）於 M1 結束前定案，影響 M2 掉落表工作量。
