# Changelog

本專案遵循 [Keep a Changelog](https://keepachangelog.com/) 格式。

## [Unreleased]

## [0.12.12] - 2026-12-12

### Fixed

- `SKILL.md` 與[改寫範例](references/examples.md)補上判斷前提，避免改寫時把斷言改成推測、改變範圍端點、刪除重試指示或把可選步驟改成要求。
- §11 與[台灣用語對照表](references/taiwan-terms.md)區分「使用者」與「用戶端」。對照表也說明如何依語意辨別資料表的列與欄。
- `README.md` 的 Plugin 名稱衝突排解步驟改為將多餘的副本移到備份位置，保留本機修改，並補上確認結果與還原方式。

## [0.12.05] - 2026-12-05

### Changed

- `SKILL.md` 新增導讀，將 §24 的 12 組補充範例移至 `references/examples.md`，保留根目錄入口、29 節編號與各節必要範例；同步更新 `README.md` 與維護指引。
- §1.4、§25、§28 與 `README.md` 統一外部工具使用條件：工具可用且允許傳送待檢文字時使用，否則依檢查清單自行檢查。

### Fixed

- §2.2、§3.3、§3.4、§17 修正加入未確認資訊或擅自消除歧義的範例，§26 新增範例前提檢查。
- §6.1 補上測試全部執行完畢且結果只有通過或不通過的前提，避免將未失敗誤寫為全數通過。
- §14.2 區分原始郵件標頭與中文紀錄慣例，補上 Markdown 郵件連結與完整位址的顯示差異；同步對照表的固定格式例外。
- §11 與用語對照表補上 image、video 的情境差異；對照表釐清資料遮罩與去識別化、吞吐量與累計傳輸量，以及「返回」「引用」「認證」「數據」「提示詞」的適用語意。

## [0.11.07] - 2026-11-07

### Added

- `SKILL.md` §14.2 新增固定格式例外：電子郵件紀錄的「收件者」「副本」「密件副本」依 RFC 5322 以半形逗號分隔位址，不改成頓號，並附 Before / After 範例。
- `README.md` 新增疑難排解段落，說明 Plugin 名稱衝突的原因與解法。
- `README.md` 新增 Skill 更新指令，涵蓋 Claude Code Plugin Marketplace、`npx skills` 與手動 Clone 三種安裝方式。

## [0.10.07] - 2026-10-07

### Added

- 新增 `AGENTS.md`，集中管理所有 AI Agent 共用的專案結構、編輯規範與維護慣例。

### Changed

- 改寫 `SKILL.md` 全文，保留 29 節與根目錄安裝位置，精簡重複說明與觸發描述；補上任務範圍、輸出方式及情境例外。
- §4、§7、§24–§28 強化事實保護：保留範圍、不確定性與規範強度，不為具體化新增數據、診斷或設定值，並重寫相關範例。
- §23 允許局部修改合併檢查；§25 改為使用環境實際提供的文字檢查工具，覆核建議並說明失敗時的替代方式。
- §11、§13、§14 與 `references/taiwan-terms.md` 補上用語、字形、單位與程式碼的情境限制；修正上行／下行及大型模型的過度對應。
- `README.md` 同步流程、用語與工具說明，改以實際寫作任務確認 Skill 可讀取。
- `CLAUDE.md` 僅保留 Claude Code 專用的 Plugin Marketplace 安裝與維護指引，並改為引用 `AGENTS.md` 的共用規範。
- `README.md` 的檔案結構與貢獻說明新增 `AGENTS.md`，並分開說明共用指引與 Claude Code 專用指引。

## [0.3.2] - 2026-09-13

### Changed

- `SKILL.md`、`README.md`、`CLAUDE.md`、`references/taiwan-terms.md`、`.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json`：統一用字，「中國大陸用語」改為「中國用語」、「中國大陸」改為「中國」，全文一致。
- `SKILL.md` §11.2：「兩岸」改為「台灣與中國」，與 `references/taiwan-terms.md` §1 的既有用字一致。

## [0.3.1] - 2026-09-12

### Fixed

- `SKILL.md`、`README.md`：修正 §25「外部工具（若可用）」中 MCP 工具名稱誤植——工具名稱為 `zhtw-mcp`，非 `zhtw`（連結一律指向 `zhtw-mcp`，但呼叫處誤寫為 `zhtw`），統一改為 `zhtw-mcp`。

## [0.3.0] - 2026-09-12

### Added

- §25 新增「外部工具（若可用）」小節：執行環境提供 [`zhtw`](https://github.com/sysprog21/zhtw-mcp) MCP 工具時，Agent 於 §23 六個 Pass 後呼叫 `zhtw` 做機械檢查（標點、字形、中國用語），作為語意判斷之外的補充；程式碼與識別名稱不套用其建議，§14.6 與 MUST NOT 優先；工具不存在時略過，不影響本 Skill 既有運作方式。
- §26 最終檢查清單新增「外部工具」條目，僅於環境提供 `zhtw` 時適用。
- §1.4、`README.md` 補充 `references/taiwan-terms.md`（語意查表）與 `zhtw` MCP 工具（機械規則庫）的分工說明，避免混淆或重複維護兩份用語清單。

## [0.2.1] - 2026-09-12

### Fixed

- §25 AI Agent 行為規則：修正 `README.md`、`CLAUDE.md` 中「佔用 context」誤用（規則已規定 佔用 → 占用，僅修正兩處未依規則書寫的段落）。
- §22 標題「不要過度優化」改為「不要過度精簡」，避免與 §11.1「優化 → 最佳化」矛盾，並更準確描述本節主旨（避免過度刪減語意，而非工程上的最佳化）。
- §11.3 用字表：`傳送門` 的替代寫法從模糊的「（視情境改寫）」改為具體選項「連結／傳送點／捷徑（依情境擇一）」。
- §13.1 修正 `30°C` 誤標為「角度」，改稱「度數符號」，並補上真正的角度範例 `45°`。
- §4.5、§16.1：為「可以」新增明確例外——作為 RFC 2119 MAY 的正式對應詞時不受「避免不必要的可以」規則影響，避免兩條規則依序套用時把 MAY 誤改為 SHOULD。
- §25 MUST 清單第 8、9 項（不因追求簡潔而刪除必要條件／不擅自增加原文沒有的事實）改列入 MUST NOT，修正否定敘述誤置於正面義務清單、且與既有 MUST NOT 項目強度不一致的問題。
- §24 Example 1、2 的 After 範例移除殘留的「可以」與「我們」，使其與 §4.1、§10.8 的示範一致。
- `references/taiwan-terms.md`：移除「優化」在同形異義詞表中的重複分類（與 §2 及 `SKILL.md` §11.1 的「優化 → 最佳化」分類衝突），統一為單一分類。
- `references/taiwan-terms.md`：`並發`、`並行` 兩列分別補上英文原詞（concurrency、parallelism），解決「並行」同時是建議用語與應避免用語的矛盾。
- `references/taiwan-terms.md`：補上遺漏的「服務器 → 伺服器」列，與 `SKILL.md` §11.1 高頻對照表一致。
- `references/taiwan-terms.md`：簡化簡體字搜尋指令，移除多餘的前置 `rg` 呼叫並排除本檔案自身。
- `references/taiwan-terms.md`：破折號規則新增範圍說明，標題中以單一 em dash 分隔標籤與說明（如「Pass 1 — Structure」）不受「破折號需加倍」規則規範。
- `.gitignore` 新增 `.worker-*.log`，避免外部審查流程產生的執行紀錄檔混入已發佈的 repo。
- `ag.json` 修正 `better` tier 的 `claude` 模型 id（`claude-opus-4-6` 不存在，改為 `claude-opus-5/medium`）。

### Changed

- `README.md` 的「修改規範時」步驟改為指向 `CLAUDE.md` 對應章節，避免兩份清單各自增修後失去同步（原本 `README.md` 缺少 `CLAUDE.md` 才有的 `§` 交叉引用檢查步驟）。
- `CLAUDE.md` 的「修改規範時」步驟新增「更新 `references/taiwan-terms.md`」一項，並補充子節編號慣例的例外（§23、§24 等不編號的 H3 不受 `### N.M` 規則限制）。
- `references/taiwan-terms.md` 開頭新增說明：左右欄相同的列代表台灣與中國寫法一致，審查命中不必改寫。

## [0.2.0] - 2026-09-12

### Added

- `.claude-plugin/marketplace.json` 與 `.claude-plugin/plugin.json`，支援以 Claude Code Plugin Marketplace 安裝：`claude plugin marketplace add kirinlin/tw-writing` 後 `claude plugin install tw-writing@tw-writing`。
- README 新增 `npx skills add kirinlin/tw-writing` 安裝方式，支援任何 Skill-aware Agent（Codex、opencode、Cursor 等）。

### Changed

- README 安裝章節依管道拆分為 Plugin Marketplace、`npx skills add`、手動 Clone 三個小節。
- CLAUDE.md 補充三種安裝管道皆要求 `SKILL.md` 位於 repo 根目錄的限制，避免未來誤將檔案移入 `skills/` 子目錄。

## [0.1.0] - 2026-08-26

### Added

- 繁體中文寫作規範 `SKILL.md`，共 29 節，以 The Elements of Style 為基礎本地化。
- 台灣用語規範（§11）：中國用語對照、同形異義詞、教育部標準字體用字、全形與半形。
- 台灣用語完整對照表 `references/taiwan-terms.md`，涵蓋作業系統、網路、程式語言、資料結構、資料庫、UI、維運、資安、AI 與影音領域，並提供 ripgrep 審查指令。
- AI 生成腔調反模式（§21.4）：空泛開場、空泛收尾、插入語與結構性贅述。
- 中文語法特有規則（§10）：條件在前結論在後、連接詞與頓號、「或」的歧義、量詞、英文直譯腔對照表。
- 修飾範圍歧義的判斷與改寫方式（§3.6）。
- 雙重否定改寫（§6.3）與不確定性標示（§7.3）。
- 標點符號完整規範（§14）：頓號、引號、書名號、括號、破折號、刪節號、列表結尾標點。
- Markdown 與版面規範（§15）：標題、列表、表格、連結、程式碼區塊、強調。
- 語氣與稱謂規範（§20）。
- 適用範圍與例外（§1.3），明確列出不套用本規範的文件類型。
- 前置條件與限制的撰寫要求（§16.3）。
- 時區、千分位、數值範圍與版本號格式（§13）。
- Before / After 範例擴充至 12 則，新增台灣用語、修飾範圍歧義、AI 腔調、條件語序與中英文混排。
- `README.md`、`CLAUDE.md`、MIT `LICENSE`。

[0.12.12]: https://github.com/kirinlin/tw-writing/releases/tag/v0.12.12
[0.12.05]: https://github.com/kirinlin/tw-writing/releases/tag/v0.12.05
[0.11.07]: https://github.com/kirinlin/tw-writing/releases/tag/v0.11.07
[0.10.07]: https://github.com/kirinlin/tw-writing/releases/tag/v0.10.07
[0.3.2]: https://github.com/kirinlin/tw-writing/releases/tag/v0.3.2
[0.3.1]: https://github.com/kirinlin/tw-writing/releases/tag/v0.3.1
[0.3.0]: https://github.com/kirinlin/tw-writing/releases/tag/v0.3.0
[0.2.1]: https://github.com/kirinlin/tw-writing/releases/tag/v0.2.1
[0.2.0]: https://github.com/kirinlin/tw-writing/releases/tag/v0.2.0
[0.1.0]: https://github.com/kirinlin/tw-writing/releases/tag/v0.1.0
