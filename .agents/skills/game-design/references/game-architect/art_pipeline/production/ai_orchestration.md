# 本地 AI 編排 (Local AI Orchestration)

## Stage 02 角色 (Stage 02 Role)

Stage 02 只把已通過 G1 的 [ReferenceContract](../concept/reference_contract.md) 轉成可比較、可追溯的概念候選批次。它輸出候選檔與 `ProductionManifest`，不輸出正式 `AssetBundle`，也不取得自動升格權限。

固定程序為：

1. 鎖定 approved ReferenceContract revision、workflow、model、工具與輸入 hashes。
2. 只在 `flexible` 範圍內產生使用不同 seed 的候選批次。
3. 保存每個輸入、輸出與執行環境的 provenance receipt。
4. 先跑確定性檢查；零錯誤後才把目前 manifest 送到 `review_required`。
5. 由人工 reviewer 比較候選並建立 G2 `GateDecision`。

`hero_vanguard_001` 在此階段仍只是原創近戰探索者的概念候選；G2 核准不代表 2.5D source master、sprite、HUD 或引擎資產已完成。

## 本地優先拓撲 (Local-First Topology)

本輪採 ComfyUI 本地優先 (local-first)：versioned workflow JSON 與已核准輸入在使用者控制的 Phase 2 環境執行，產生候選後由 manifest 收集 evidence。Canonical 契約不固定單一 checkpoint 供應商；實際 model identity、版本與 checksum 由每次執行鎖定。

```mermaid
flowchart LR
    R["Approved ReferenceContract"] -->|"鎖定固定提示與限制"| W["Versioned ComfyUI workflow"]
    W -->|"使用不同 seed 產生"| C["Candidate batch"]
    C -->|"保存 workflow model seed hashes"| P["ProductionManifest"]
    P -->|"提交人工比較"| G["G2 GateDecision"]
```

能力邊界以三份第一方文件為準：[ComfyUI Workflow JSON](https://docs.comfy.org/specs/workflow_json) 定義 workflow JSON schema，[ComfyUI Developer Overview](https://docs.comfy.org/development/overview) 提供開發與擴充入口，[ComfyUI Local Server Routes](https://docs.comfy.org/development/comfyui-server/comms_routes) 說明本地 server routes 與通訊角色。

Phase 1 只確認 workflow JSON 可版本化與本地 server 有官方通訊介面。任何特定 endpoint payload、queue 策略、節點安裝命令、GPU 排程、回呼格式、容器化或批次 operator 若超出上述來源，都標記為 `Phase 2 待驗證假設`，不得在本文件宣稱已實作或已驗證。

## Workflow 與輸入鎖定 (Workflow & Input Locks)

每次候選批次開始前建立不可變 input lock：

| 鎖定項目 | 必記內容 | 變更處理 |
| --- | --- | --- |
| Reference | `asset_id`、approved revision、G1 decision ref 與 contract hash | 變更即使舊 Stage 02 downstream `invalidated` |
| Workflow | workflow identity、schema/version、完整 JSON hash 與 node graph hash | 建立新 manifest version，不算同輸入 retry |
| Model | model identity、version、檔案 checksum、來源與 rights | 建立新 candidate batch，不能沿用舊 G2 |
| Nodes/tools | ComfyUI、custom node、runtime、driver 與必要工具版本 | 任一版本漂移都記入新 toolchain receipt |
| Fixed prompt inputs | gameplay role、Must Match、Out of Scope、camera、silhouette、palette、material、background 與 UI 語意 | 不得由 seed 或人工臨時改寫 |
| Source files | 每個 reference、mask、control input 的 path、media type、checksum、rights | 未核准或 hash 不符即 `blocked` |
| Variable inputs | 只允許 ReferenceContract `flexible` 列出的值與本批次 seed set | 超出範圍須回 G1 修訂 |
| Output plan | candidate count、命名、格式、尺寸、儲存位置與 receipt path | 執行前固定，避免漏記失敗輸出 |

Prompt 文字只是 workflow input 之一，不能取代 ReferenceContract。不得把密鑰、個人資料或未授權檔案寫進 workflow、manifest 或候選 metadata。

## 候選批次 (Candidate Batch)

候選批次以同一組固定 input lock 執行，批次內只改變已宣告的 seed 或 `flexible` 參數。每個候選使用穩定 identity，例如 `candidate_id`、batch version、seed 與 output hash；不得以「第 3 張看起來最好」作唯一索引。

批次 procedure：

1. 驗證 input lock 與 workflow JSON hash，建立 batch `ProductionManifest` 的 `running` 紀錄。
2. 依預先宣告的 seed set 執行；每個失敗與成功 attempt 都保留 receipt，不跳號或覆寫。
3. 對每個輸出計算 hash，記錄尺寸、media type、生成時間與對應 workflow execution identity。
4. 建立相同 camera/background 的 contact sheet 或 comparison view；它是 review evidence，不是正式 asset。
5. 逐項標註 Must Match 是否可見、Flexible 差異與 Out of Scope 是否被誤生產；AI 標註只供 reviewer 參考。
6. 批次完整且確定性檢查通過後才送人工 G2；未選中候選仍保留 provenance。

候選圖不是 `AssetBundle`。即使某張圖通過 G2，也只能作 Stage 03 的 approved concept reference；它不能直接放入 atlas、HUD、Godot 或 release bundle。

## Provenance Receipt

每次 attempt 的 receipt 由 canonical `ProductionManifest` 欄位承載，並在 `provenance` 保存候選專屬細節：

| Receipt 面向 | 必須記錄 |
| --- | --- |
| Identity/state | `asset_id`、`manifest_version`、`stage_id: 02_ai_exploration`、目前 `state`、`parent_version` |
| Toolchain | 作業系統/runtime、ComfyUI、node/tool、driver 與必要 library 版本 |
| Workflow | workflow identity、完整 JSON hash、schema/version 與 execution identity |
| Model | model identity、version、file checksum、來源、授權與使用限制 |
| Seed/parameters | 每個候選 seed、sampler/數值參數及哪些值來自 `flexible` |
| Inputs | ReferenceContract hash、prompt/control/source file hashes、media type 與 rights refs |
| Outputs | candidate identity、path、media type、dimensions、output hash 與 execution result |
| Provenance | 執行時間、環境、命令/API role、錯誤、重試編號與 parent chain |
| Gate | `gate_decision_ref` 在人工 G2 前保持空值；核准後只引用實際 decision |
| Invalidation | `invalidated_at` 在上游修訂前為空；修訂後記錄時間且禁止沿用 |

缺 workflow、model、seed、node/tool version、任一 input hash、任一 output hash、rights 或 parent reference，都使目前 stage `blocked`。Receipt 不完整時不得依圖片檔名、EXIF 或操作者記憶補推 provenance。

## 確定性檢查 (Deterministic Checks)

送 G2 前依序檢查：

1. Workflow JSON 能依鎖定 schema 解析，實際 hash 與 input lock 相同。
2. Model、ComfyUI、node/tool 與 runtime identity/version/checksum 完整。
3. ReferenceContract revision、G1 decision ref、prompt/control inputs 與 input hashes 精確相符。
4. Seed set、候選數、candidate identity、output paths、dimensions、media type 與 output hashes 完整且唯一。
5. Manifest 的 outputs 與實際候選雙向一致，沒有孤兒檔、漏檔或同 path 多重 owner。
6. Rights refs 可解析，且沒有使用 Out of Scope、禁止參考或未授權輸入。
7. Must Match 檢查表、Flexible 差異與 comparison evidence 對應同一批次；AI 評語不被記成 gate decision。

任一確定性檢查失敗時狀態為 `validation_failed` 或 `blocked`，不建立人工 review 請求。檢查通過只代表 batch 可審，不能代表概念已核准。

## G2 概念核准 (Concept Approval)

人工 reviewer 在相同 target-size camera、背景與 UI 安全區條件下比較候選，逐項檢查 gameplay role、Must Match、silhouette、palette、material intent、武器持用側、rights 與 Out of Scope。Reviewer 可以選擇一個候選 `approved`，或以明確 reason 將目前 batch `rejected`。

G2 `GateDecision` 必須精確引用目前 `asset_id`、候選 manifest/input version、人工 reviewer、reviewed time、`approved` 或 `rejected`、comparison evidence、reason 與 revision boundary。AI 可以排序檢查結果或摘要差異，但不得填寫、推測、建議冒充或自動沿用 `reviewer`、`reviewed_at`、`decision`。

只有 approved G2 candidate 才能成為[預渲染精靈圖](render_to_sprite.md)的 concept reference。G2 不核准 source master、動畫、環境、UI、Godot mapping 或 release。

## 失敗與重試 (Failure & Retry)

| 事件 | 狀態 | 處理 |
| --- | --- | --- |
| Workflow parse、尺寸、檔案、hash 或候選數不符 | `validation_failed` | 保持完全相同 input lock 重試，最多 5 次，不送 G2 |
| 缺 workflow/model/seed/node-tool version/input-output hash/rights | `blocked` | 停止目前 stage，補齊可驗證來源後建立新 manifest version |
| ComfyUI、node、model 或硬體不可用 | `blocked` | 記錄明確 blocker 與最後 attempt；不得靜默換工具或模型 |
| 人工 G2 否決 | `rejected` | 保存候選、receipt、GateDecision 與 reason，以新 candidate version 回到 `running` |
| ReferenceContract revision 改變 | `invalidated` | 舊 batch、G2 與全部 downstream stale；以新 parent revision 重跑 |

執行錯誤的 retry 必須保持同一 workflow hash、model checksum、tool versions、input hashes、parameters 與 seed；最多重試 5 次，每次都記錄 attempt。改變任一鎖定輸入是新候選版本，不計為 retry。五次仍失敗即 `blocked`，停止自動執行並保留完整錯誤。

同一視覺方向連續兩次重大人工否決時，不再增加 prompt 細節或產生更多 seed；返回 G1 檢查 camera、silhouette、reference lighting、palette、material、background 或平台選擇。

## 禁止升格 (Promotion Prohibitions)

- AI、ComfyUI workflow、validator 或模型分數不得建立、填寫或推測 G2 `GateDecision`。
- 候選、contact sheet、preview、prompt、workflow JSON 與 provenance receipt 都不是 `AssetBundle` 或 release asset。
- 缺任一 provenance 或 rights evidence 時不得進入 `review_required`，更不得用人工口頭確認繞過 `blocked`。
- G2 approved 只允許 Stage 03 消費精確候選版本；不得跳過 G3-G6 直接製作 atlas、匯入 Godot 或發布。
- 被否決、失效或執行失敗的候選不得覆寫、刪除或換名冒充核准版本。
- Phase 1 沒有 workflow、model、資產或 API execution evidence；不得宣稱本地批次已執行、資產已完成或引擎已整合。
- 未經三份第一方 ComfyUI 文件支持的具體本地 API 行為，必須保留為 Phase 2 待驗證假設，不能成為 canonical 完成條件。
