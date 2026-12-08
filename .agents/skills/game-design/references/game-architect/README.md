# 遊戲架構知識庫 (Game Architecture Knowledge Base)

## 子域定位 (Subdomain Positioning)

`game-architect/` 收納五類知識：通用基礎大綱、通用機制指南、遊戲反推案例、單一遊戲正向規格，以及可被多個遊戲採用的美術生產知識。基礎大綱回答「一款遊戲由哪些系統組成」，機制指南回答「某個系統怎麼調參」，案例文件回答「既有遊戲如何運作」，正向個案回答「特定遊戲如何設計」，通用生產線則提供不綁定單一遊戲的契約、交接與驗收方法。

本入口只負責子域導覽與依賴方向；七階段、五個跨階段介面、狀態、gate、失敗與回滾的唯一事實來源是 [`art_pipeline/art_pipeline_spec.md`](art_pipeline/art_pipeline_spec.md)。

## 內容索引 (Content Index)

| 入口 | 類型 | 職責 |
| --- | --- | --- |
| [`guideline.md`](guideline.md) | 通用基礎大綱 | 二十一章遊戲開發全景大綱；機制檔深度推導的引用來源 |
| [`monster_spawning.md`](monster_spawning.md) | 通用專題深潛 | 生成方式、生成點、物件池、AI 導演、畫面外生成與覆蓋率數學 |
| [`mechanisms/`](mechanisms/) | 通用機制指南 | 跨遊戲類型的機制框架、可調參數表與公式模板 |
| [`light_and_dark.md`](light_and_dark.md) | 反推案例 | 光明與黑暗一代之介面、機制與數值研究 |
| [`lineage_calculation.md`](lineage_calculation.md) | 反推案例 | 天堂數值與平衡研究 |
| [`lineage/`](lineage/) | 正向個案 | 單一遊戲完整設計規格 |
| [`game_story.md`](game_story.md) | 通用故事線方法 | 章節、支線、結局的產出契約與依賴稽核 |
| [`art_pipeline/`](art_pipeline/) | 通用生產知識 | 2D/3D 美術、UI、AI 與引擎接入契約 |

## 引用慣例 (Reference Convention)

文內以 `backtick` 標示的檔案引用分兩種：同目錄手足檔以裸檔名引用（如 `mechanisms/README.md` 內的 `economy_trading.md`）；跨目錄引用則以 `game-architect/` 目錄為基準（如 `guideline.md` §四、`monster_spawning.md` §⑧、`mechanisms/case_study_lineage.md`）。

## 通用知識與個案的關係 (Shared Knowledge & Cases)

```mermaid
flowchart LR
    G["guideline.md 基礎大綱"] -->|"提供章節錨點供深度推導引用"| M["mechanisms/ 機制指南"]
    S["monster_spawning.md 專題深潛"] -->|"提供演算法與覆蓋率數學"| M
    M -->|"提供參數表與公式模板"| L["lineage/ 正向個案"]
    A["art_pipeline/ 通用生產知識"] -->|"提供可單向引用的契約"| L
    L -.->|"禁止反向依賴或改寫通用規則"| A
    A -->|"提供分析與生產語彙"| C["反推案例文件"]
    C -.->|"僅供案例取值，不得升格為通用不變量"| M
```

[`lineage/`](lineage/) 可以引用 [`art_pipeline/`](art_pipeline/) 的通用契約並提供個案取值；`art_pipeline/` 不得引用 Lineage 專有名稱、數值或玩法規則。反推案例也不得把個案觀察升格為通用生產線的不變量。

[`mechanisms/`](mechanisms/) 採 `薄腰式 (thin-waisted)` 寫法：深度推導（演算法、案例數學）一律交叉引用 [`guideline.md`](guideline.md)、[`monster_spawning.md`](monster_spawning.md) 與反推案例，機制檔本身不重複內容。

## 新增內容規則 (Extension Rules)

- 新增全景層級的系統分類或章節時，放入 [`guideline.md`](guideline.md)；H3 小節編號前綴必須與所屬 H2 章號一致（§八 = 8.x、§九 = 9.x …），跨文件引用一律以此編號為準。
- 新增可跨遊戲類型的機制框架與參數模板時，放入 [`mechanisms/`](mechanisms/)，遵循 `mechanisms/design_template.md` 骨架；任何 sink 須登記至 `mechanisms/economy_trading.md` 消耗登記表。
- 新增跨遊戲可重用的美術、UI、AI 或引擎交接知識時，放入 [`art_pipeline/`](art_pipeline/)，並引用其 canonical owner，不在入口重複介面欄位。
- 新增單一遊戲的完整正向設計時，建立獨立個案目錄；個案只可單向引用通用生產線。
- 新增既有遊戲反推研究時，使用獨立 Markdown 檔，明確標示觀察來源與適用邊界。
- 所有導覽使用相對連結；檔名使用小寫英文與底線，避免建立第二套平行的 lifecycle 或 contract owner。
