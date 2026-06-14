# AGENTS.md

此文件定義本專案（YT Downloader）的 AI Agent 協作規範。

## Project Overview

- 本專案為 Python 工具，支援 **CLI**（命令列）與 **GUI**（原生視窗）兩種模式，用於下載 YouTube 影片／音訊／字幕。
- 套件管理與環境工具統一使用 [`uv`](https://docs.astral.sh/uv/)。
- 開發環境版本管理使用 [`mise`](https://mise.jdx.dev/)（見 `mise.toml`）。
- 變更以「小範圍、精準修改」為原則；除非明確要求，避免大型重構。

## Instruction Priority

若規範衝突，依以下順序判定：

1. 使用者在對話中的直接需求
2. 距離目標檔案最近的 `AGENTS.md`
3. 專案根目錄（或上層）`AGENTS.md`
4. 其他文件（例如 `README.md`、程式內註解）

## Document and Comment Language

- 文件（如 `README.md`、`AGENTS.md`）預設使用 zh-TW。
- 程式碼（`.py`、`.toml` 等）內的所有文字（docstring、comment、error message、UI label）**統一使用英文**；`README.md` 例外。
- 對外 API、CLI 旗標與既有公開介面名稱不得僅因語系調整而變更。
- 進行翻譯或語氣調整時，需保持技術語意與可執行指令不變。

## Development Environment and Installation

- 禁止直接使用 `pip` 或 `python -m pip`。
- 初始環境設置：`mise install` 後再執行 `mise run sync`
- 安裝開發相依：`mise run sync`（執行 `uv sync --dev --frozen` 並設定 git hooks）
- 執行專案命令時使用：`uv run <cmd>` 或 `mise run <task>`

## Common Commands

- Sync（安裝依賴 + 設定 git hooks）: `mise run sync`
- Check（全部：格式化 + lint fix + ty 型別檢查 + 測試 + 打包）: `mise run check`
- Run GUI: `uv run yt-downloader`（無引數）
- Run CLI: `uv run yt-downloader --url "..." --mode video --format mp4`
- Pack（含 build info 生成）: `mise run pack`

## Code Style and Quality

- 保持與 Python 3.14+ 相容。
- 遵循 `pyproject.toml` 既有設定。
- 優先使用清晰命名與小型函式，避免過度抽象。
- 除非任務必要，避免新增相依套件。

## Change Policy

- 優先修正根因，而非表面補丁。
- 變更範圍需緊扣使用者需求。
- 不可在未說明下改動公開行為或 CLI 旗標。
- 當行為或命令改變時，必須同步更新相關文件。
- 不要為了風格偏好而改動不相關檔案。

## Git Commit Message Style

- Git commit 訊息採用 Conventional Commits（zh-Hant）：https://www.conventionalcommits.org/zh-hant/v1.0.0/
- 基本格式：`<type>[optional scope]: <description>`
- 重大變更需使用 `!` 或在 footer 加上 `BREAKING CHANGE:`。
- `type` 建議使用：`feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`build`、`ci`、`perf`、`revert`。
- `description` 使用祈使句、精簡描述單一變更，避免模糊訊息（例如 `update`、`misc`）。
- 範例：`feat(cli): add subtitle language option`
- 範例：`fix(download): handle age-restricted video metadata`

## Validation Checklist (Before Completion)

- 先跑與變更最相關的檢查，再視情況擴大。
- 若失敗屬既有且與本次變更無關，需明確回報，不過度修補。
- 確保文件中調整過的命令與路徑可在本 repo 執行。

## Skills Usage Guidelines

Skill 文件位於 `.agents/skills/*/SKILL.md`。

- 遇到特定領域任務時，優先讀取對應 skill（例如 `uv-package-manager`、`python-pro`、`python-configuration`）。
- 進行該領域的實作前，先吸收對應 skill 指引。

## Serena MCP Server and Agent Memory

本專案已整合 [Serena](https://github.com/oraios/serena) 語意編碼工具，並以 **Serena memories（`.serena/memories/`）作為唯一的跨 session 長期專案記憶**（已取代舊有的 `MEMORY.md`／`memory/*.md`）。

### 配置

- **MCP 伺服器設定**：`.vscode/mcp.json`（VS Code 自動啟動 Serena）
- **Copilot Hooks**：`.github/hooks/serena-hooks.json`（SessionStart 自動 activate、PreToolUse remind）
- **專案設定**：`.serena/project.yml`（語言：Python、編碼：UTF-8）
- **記憶存放區**：`.serena/memories/*.md`

### Required Workflow（對本 repo 的 AI Agent 強制要求）

- 使用 Serena 前，務必先呼叫 `initial_instructions` 讀取操作手冊，再進行符號分析、編輯與記憶操作。
- 任務開始：以 `mem:core` 為入口讀取記憶，依其中的 `mem:` 參照按需展開（progressive discovery）。
- 任務進行中：發現可重用知識先整理成精簡筆記。
- 任務結束前：用 Serena 的記憶工具（`write_memory`／`edit_memory`）更新對應記憶；變更檔案結構時同步更新 `mem:core` 的 graph 參照與 `mem:memory_maintenance`。

### What to Record

- **要保存**：穩定命令、環境注意事項、架構事實、可重現的除錯陷阱、可跨 session 重用的決策與團隊慣例；僅限 repo 範圍資訊。
- **不要保存**：機密／Token／個資／機器私有路徑、暫時性錯誤與短期日誌、未驗證推測、一次性任務對話、git 歷史可推得的 changelog，以及已在 `AGENTS.md`／`README.md` 充分描述的重複內容。

### Quality and Maintenance

- 採 Serena 風格：密集的 agent 筆記而非散文；優先 invariants 與精簡條列，使用祈使句與可驗證敘述（命令、路徑、條件）。
- 維持記憶 graph：`mem:core` 為根並參照各領域記憶；過長主題拆分為獨立記憶並以 `mem:` 互連。
- 發現過時資訊時替換或刪除，不採無限追加。詳細維護規範見 `mem:memory_maintenance`。
