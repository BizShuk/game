# 遊戲架構知識庫 — 術語表 (Terminology)

本檔是本知識庫`術語的單一定義來源 (single source of truth)`。README.md、AGENTS.md、
機制檔、個案規格與 commit message 一律引用此處用詞；同一概念不得有第二種說法。

## 知識庫分層 (Knowledge Layers)

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 通用基礎大綱 | General Outline | 回答「一款遊戲由哪些系統組成」的全景章節分類；跨文件引用以其 H2/H3 編號為準 | `guideline.md` |
| 通用機制指南 | Mechanism Guide | 回答「某個系統怎麼調參」的跨遊戲框架、參數表與公式模板 | `mechanisms/` |
| 反推案例 | Reverse-Engineered Case Study | 對既有遊戲的觀察研究；取值不得升格為通用不變量 | `light_and_dark.md`, `lineage_calculation.md` |
| 正向個案 | Forward Case | 單一遊戲的完整設計規格；可單向引用通用知識 | `lineage/` |
| 通用生產知識 | Shared Production Knowledge | 不綁定單一遊戲的美術契約、交接與驗收方法 | `art_pipeline/` |
| 薄腰式 | Thin-Waisted | 機制檔的寫法原則：深度推導一律交叉引用，機制檔本身不重複內容 | `mechanisms/README.md` |
| 唯一事實來源 | Canonical Owner | 某知識範圍的唯一定義檔；衝突時以其為準，禁止建立平行 owner | `AGENTS.md` Canonical Owners 表 |
| 消耗登記表 | Sink Registry | 所有機制定義之金幣/資源 sink 的集中登記處 | `mechanisms/economy_trading.md` |

## 美術生產線 (Art Pipeline)

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 資產識別碼 | asset_id | 串接概念、來源、bundle、人工決策與引擎證據的不可變識別碼 | `art_pipeline/art_pipeline_spec.md` §不變量 |
| 參考契約 | ReferenceContract | 五介面之一；定義視覺語言與 brief，帶不可變 `asset_id` 與 `revision` | `art_pipeline/concept/reference_contract.md` |
| 生產清單 | ProductionManifest | 五介面之一；每個 stage 記錄目前輸入、輸出與 `state` 的載體 | `art_pipeline/art_pipeline_spec.md` §五個跨階段介面 |
| 資產包 | AssetBundle | 五介面之一；帶 checksum 的不可變產出集合 | `art_pipeline/art_pipeline_spec.md` §五個跨階段介面 |
| 關卡決策 | GateDecision | 五介面之一；只能由真人建立，`input_version` 必須精確對應受審輸入 | `art_pipeline/art_pipeline_spec.md` §五個跨階段介面 |
| 引擎證據 | EngineEvidence | 五介面之一；實機載入、error 計數、預算量測與 `rollback_target` | `art_pipeline/integration/engine_adapter_contract.md` |
| 人工關卡 | Manual Gate | G1-G6，一律由真人核准；AI 只能整理候選與 evidence | `art_pipeline/art_pipeline_spec.md` §七階段與 Gate |
| 失效傳播 | Invalidation | 上游 revision 改變時使 downstream 既有輸出 stale，由最早受影響 stage 重跑 | `art_pipeline/art_pipeline_spec.md` §失敗、失效與回滾 |
| 回滾目標 | rollback_target | 故障時 release 指標切回的上一個已核准版本；回滾只移動指標不刪除紀錄 | `art_pipeline/art_pipeline_spec.md` §失敗、失效與回滾 |
| 引擎中立 | Engine-Neutral | 核心契約不綁定模型供應商或遊戲引擎；Godot 只是第一個 adapter | `art_pipeline/integration/engine_adapter_contract.md` |
| 垂直切片 | Vertical Slice | 貫穿 G1-G6 的參考範例；固定使用 `hero_vanguard_001` | `art_pipeline/examples/two_d_vertical_slice.md` |

## 設計中的 Runtime 邊界 (Documented Runtime Boundary)

以下名詞只描述文件所設計的目標架構，本 repo 無任何實作。

| 術語 (Term) | 英文 (English) | 定義 (Definition) | 出處 (Source) |
| ----------- | -------------- | ----------------- | ------------- |
| 瘦客戶端 | Thin Client | 2D 等角客戶端；只負責渲染、HUD 與有限移動預測，不持有權威狀態 | `lineage/tech/client_architecture.md` |
| 世界伺服器 | World Server | 伺服器權威節點；戰鬥、掉落、強化、交易、生怪、同步與反作弊 | `lineage/tech/server_architecture_and_protocol.md` |
| 閘道 | Gateway | 以 TLS/TCP 接收客戶端意圖並路由至 login 或分片 world server | `lineage/tech/server_architecture_and_protocol.md` |
| 安全值 | Safety Value | 強化系統中不會失敗的等級上限；風險曲線的分界 | `lineage/design/enchanting_and_safety_value.md` |
| 業障值 | Karma | PK 系統的懲罰累積量，驅動死亡懲罰與掉落機率 | `lineage/design/pvp_pk_karma_system.md` |
| 血盟 | Blood Pledge | 玩家組織單位，攻城與稅收的持有主體 | `lineage/design/clan_and_blood_pledge.md` |

## 狀態值 (Status Values)

`ProductionManifest.state` 的合法字面值，出處一律為 `art_pipeline/art_pipeline_spec.md` §共用狀態機。

| 狀態 | 字面值 (Literal) | 語意 |
| ---- | ---------------- | ---- |
| 已規劃 | `planned` | 已識別 stage 與 canonical input，尚未產生輸出 |
| 執行中 | `running` | 只處理鎖定的 input versions；重試不得暗中換輸入 |
| 驗證失敗 | `validation_failed` | 確定性檢查未通過，不得建立人工 review 請求 |
| 待審 | `review_required` | 確定性檢查已通過，等待真人對目前 input version 決策 |
| 已核准 | `approved` | 已有明確人工 `GateDecision` |
| 已升格 | `promoted` | 下一個 stage 或 release 指標已消費該核准版本 |
| 阻塞 | `blocked` | 重試耗盡、缺 provenance、缺權限或工具不可用 |
| 已否決 | `rejected` | 真人否決目前版本；保存 evidence，以新候選版本回到 `running` |
| 已失效 | `invalidated` | 上游 revision 改變，舊 decision 不得套用 |
| 已回滾 | `rolled_back` | 已升格版本發生故障，release 指標切回 `rollback_target` |

## 階段代號 (Stage Identifiers)

| 代號 | 階段 | 人工 gate |
| ---- | ---- | --------- |
| `01_reference_contract` | 視覺語言與 brief | G1 |
| `02_ai_exploration` | AI 概念探索 | G2 |
| `03_source_master` | 來源主檔 | G3 |
| `04_sprite_production` | Sprite / 環境產出 | G4 |
| `05_ui_production` | UI 產出 | G5 |
| `06_engine_integration` | 引擎整合 | G6 |
| `07_release_bundle` | 發布 | 不新增 gate，只引用 G1-G6 |

## 縮寫 (Abbreviations)

| 縮寫 | 全稱 | 說明 |
| ---- | ---- | ---- |
| SSOT | Single Source of Truth | 唯一事實來源；本庫以 canonical owner 表指定 |
| PK | Player Kill | 玩家互相攻擊；與 karma 系統綁定 |
| G1-G6 | Gate 1 to Gate 6 | 六個人工核准關卡，一律真人決策 |
| Phase 1 / Phase 2 | 文件驗收 / 實機驗收 | Phase 1 只代表書面契約通過；Phase 2 需實機畫面與人工 G6 |

> 待補 (To be extended)：`mechanisms/` 各機制檔的專有參數名（如成長曲線、密度、重生間隔的
> 正式命名）尚未逐檔收錄；`light_and_dark.md` 的反推案例名詞亦待補。
