# Unified Interface 補齊 (Unified Interface Bootstrap)

日期：2026-08-18

## 補齊了什麼

缺件稽核 (`~/projects` 全域結構稽核) 顯示本 repo `六項統一介面檔案全缺`，補齊前只有三份
總覽、`package.json`、`.claude-plugin/` 與 `skills/`：

- `README.md` — 業務定義。以三份總覽各自成一個業務領域（類型選型／活動映射／角色取材），
  領域流程直接對到各檔案的實際章節，不抽象描述。
- `CLAUDE.md` — 技術脈絡。結構樹、寫作慣例（表格 + backtick 英文正名、禁粗體、
  mermaid edge label 雙引號）、模組對應表。
- `AGENTS.md` — 相對 symlink 指向 `CLAUDE.md`。
- `README.todo` — 從 README 改善建議與工具鏈缺口萃取。
- `docs/terminology.md` — 三領域名詞 + 分類清單 + 外部引用 + 縮寫。
- `docs/memory/` — 本檔，本 repo 第一份 retrospective。

未動：三份總覽、`package.json`、`.claude-plugin/plugin.json`、`skills/game-direction/SKILL.md`。

## 閱讀時值得留底的現況

- 本 repo 的業務定義幾乎完全寫在 `skills/game-direction/SKILL.md` 裡——那份 skill 的
  三檔對照表就是 README 該有的內容。撰寫 README 時以它為主要依據，這也表示
  `SKILL.md` 事實上一直扮演著缺席的 README。兩者現在有部分重疊，後續若要收斂，
  應保留 README 為 owner、SKILL.md 改為指標。
- 三份總覽都引用 `game-guideline` 的章節編號（如 `日夜循環` (7.5)、`經濟系統` (八)），
  但工作區裡沒有叫 `game-guideline` 的東西，實際對應的是 `game-architect/guideline.md`。
  這是`跨 repo 的軟引用`：編號一旦漂移沒有任何機制會發現。已記入 `README.todo`。
- 三份總覽的結構高度對稱（mermaid 骨架 → 分類表格 → 末節映射 + 🍳 日常比喻），
  唯一的不對稱是 `game_genres.md` 末節是`分類維度`而非`設計映射`。這個不對稱看起來
  是缺漏而非刻意，因為類型選定後沒有接續的機制入口。
- 依賴方向是單向的：本 repo → `game-architect`。`game-architect` 的
  Canonical Owners 表沒有反向引用本 repo，方向一致，補文件時不需要調整任何一邊。
- `.claude-plugin/plugin.json` 的 version 是 `1.0.0`，`package.json` 的 version 是
  `0.0.0`。兩個版本號沒有同步機制，目前也沒有任何流程依賴它們。
