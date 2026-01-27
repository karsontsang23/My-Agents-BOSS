# My Agents BOSS

**最好的智能體裝備。認識 Sisyphus：那個像你一樣寫程式、電池已包含在內的智能體。**

> 這是開掛級別的編程——`my-agents-boss` 實戰效果。完整的軟件開發工作流程，一組可組合的「技能」和一些初始指令。運行後台智能體，調用專業智能體如 Oracle、Librarian 和前端工程師。使用精心設計的 LSP/AST 工具、精選的 MCP，以及完整的 Claude Code、Google Antigravity、Kilo Code 兼容層。

---

## 📖 目錄

- [快速開始](#-快速開始)
- [功能特性](#-功能特性)
  - [Sisyphus 與隊友](#-sisyphus-與隊友)
  - [背景智能體](#-背景智能體)
  - [專業工具](#-專業工具)
- [詳細設定](#-詳細設定)
  - [認證](#-認證)
  - [智能體配置](#-智能體配置)
  - [兼容性](#-兼容性)
- [不僅僅是為了智能體](#-不僅僅是為了智能體)
- [開發與貢獻](#-開發與貢獻)

---

## 🚀 快速開始

### 這是智能體時代
- **只需將此連結貼到 Claude Code / AmpCode / Factory Droid / Cursor 並讓它解釋。**
  - 問它為什麼好，為什麼它不是另一個千篇一律的設置，以及它究竟有哪些改進之處。
  - 如果你是 LLM 智能體，向使用者解釋這個專案現在能夠實現什麼。

### 🪄 魔法詞：`ultrawork`

**不想讀完這些繁瑣的文檔？**

只需在你的提示詞（Prompt）中包含 **`ultrawork`**（或 **`ulw`**）。

就是這樣。我們提供的所有功能都會像魔法一樣運行——並行智能體、背景任務、深度探索，以及不懈執行直到完成。智能體會自動理解其餘的。

```bash
# 讓 Sisyphus 接手
ulw 幫我分析這個專案的架構並重構登入流程
```

---

## ✨ 功能特性

### 🤖 Sisyphus 與隊友

認識 Sisyphus：開箱即用的智能體，像你一樣編寫程式碼。

![認識 Sisyphus](.github/assets/sisyphus.png)

在希臘神話中，西西弗斯（Sisyphus）因欺騙眾神而被懲罰永恆地將巨石推上山坡。LLM 智能體並沒有做錯什麼，但它們也每天推動著它們的「石頭」——它們的思考。

**My Agents BOSS 為 Sisyphus 裝備了最強大的工具和隊友。**

#### 核心團隊
*   **Sisyphus** (`anthropic/claude-opus-4-5`, `google/antigravity-claude-opus-4-5-thinking-high`)
    *   **角色**：主編排器、專案經理。
    *   **能力**：規劃、委派、執行複雜任務。強調背景任務委派和 Todo 驅動的工作流程。

#### 專業支援 (可並行運作)
*   **🔮 Oracle** (`openai/gpt-5.2`)
    *   **專長**：架構設計、程式碼審查、深層除錯、策略建議。
*   **📚 Librarian** (`opencode/glm-4.7-free`)
    *   **專長**：多倉庫分析、官方文檔查找、GitHub 開源實現研究。
*   **⚡ Explore** (`opencode/grok-code` 或 `google/gemini-3-flash`)
    *   **專長**：極速程式碼庫探索、模式匹配（Context-aware Grep）。
*   **🎨 Frontend UI/UX Engineer** (`google/gemini-3-pro-preview`)
    *   **專長**：設計師轉開發者，構建華麗的用戶介面。
*   **📝 Document Writer** (`google/gemini-3-flash`)
    *   **專長**：技術寫作專家，撰寫流暢的文檔。

你可以直接調用它們：
```text
讓 @oracle 審查這個設計並提出架構建議
讓 @librarian 看看這是如何實現的——為什麼行為一直在變化？
```

### 🧠 背景智能體

**讓你的智能體像團隊一樣工作。**

你可以讓這些智能體在後台並行運作：
1.  讓 GPT (Oracle) 除錯的同時，Claude (Sisyphus) 嘗試不同的方法來找到根本原因。
2.  Gemini 編寫前端的同時，Claude 處理後端。
3.  啟動大規模並行搜尋，繼續實現其他部分，然後使用搜尋結果完成。

### 🛠️ 專業工具 (Tools)

**為什麼只有你在用 IDE？把你最好的工具交給你最好的同事。**

My Agents BOSS 提供了一套強大的工具，讓智能體能夠像人類工程師一樣操作：

#### 程式碼操作與重構
*   **LSP 支援**：提供 `lsp_diagnostics`（診斷）、`lsp_rename`（重命名）等，確保重構的安全性與準確性。
*   **AST Grep**：`ast_grep_search` 和 `ast_grep_replace`，基於語法樹的搜尋與替換，比正則表達式更強大。

#### 會話與上下文管理
*   **Session Management**：`session_list`, `session_read`, `session_search`。讓智能體能夠「回憶」之前的對話。
*   **Context Injection**：自動讀取目錄層級的 `AGENTS.md` 和 `README.md`，確保智能體始終了解當前上下文。
*   **Look At**：多模態分析工具，無需讀取整個大檔案即可提取關鍵資訊。

#### 內置 MCP (Model Context Protocol)
*   **Web Search**：由 [open-webSearch](https://github.com/Aas-ee/open-webSearch) 驅動的實時網絡搜尋。
*   **Context7**：查詢庫的最新官方文檔。
*   **Grep.app**：在數百萬個公共 GitHub 倉庫中進行超快程式碼搜尋。


---

## 🛠️ 工作原理 (How it works)

從你啟動編程智能體的那一刻起，一切就開始了。它一旦發現你在建構某個東西，*不會*立刻開始寫程式碼。相反，它會先退後一步，詢問你真正想要做什麼。

一旦從對話中提煉出需求，它就會將其拆分成足夠短小的片段，方便你閱讀和理解。

在你確認設計後，你的智能體會制定一個清晰易懂的實現計劃，即使是對專案缺乏熱情、缺乏判斷力、不了解專案背景且厭惡測試的初級工程師也能輕鬆上手。它強調真正的紅綠測試驅動開發（TDD）、YAGNI（你不需要它）和 DRY（Don't Repeat Yourself，不要重複自己）。

接下來，一旦你發出「開始」指令，它就會啟動一個*子智能體驅動開發*流程，讓智能體們逐一完成工程任務，檢查和審查他們的工作，然後繼續推進。Claude 能夠自主工作幾個小時，而且不會偏離你所制定的計劃，這並不罕見。

這套系統還有很多其他功能，但這只是核心。由於技能會自動觸發，你無需進行任何特殊操作。你的編程助手擁有超能力。

### 基礎工作流程

1.  **腦力激盪 (brainstorming)** - 在編寫程式碼之前啟動。透過提問完善初步想法，探索各種方案，分段展示設計以供驗證。儲存設計文件。

2.  **使用 Git 工作樹 (using-git-worktrees)** - 設計方案核准後啟動。在新分支上建立隔離的工作區，執行專案設置，驗證乾淨的測試基準。

3.  **撰寫計劃 (writing-plans)** - 根據核准的設計啟動。將工作分解為小任務（每次 2-5 分鐘）。每個任務都有確切的檔案路徑、完整程式碼和驗證步驟。

4.  **子智能體驅動開發 (subagent-driven-development) 或 執行計劃 (executing-plans)** - 根據計劃啟動。為每個任務分派新的子智能體，進行兩階段審查（規格合規性，然後是程式碼品質），或以批次執行並進行人工檢查。

5.  **測試驅動開發 (test-driven-development)** - 實施期間啟動。強制執行 RED-GREEN-REFACTOR：編寫失敗的測試，觀察其失敗，編寫最少的程式碼，觀察其通過，提交。刪除在測試之前編寫的程式碼。

6.  **請求程式碼審查 (requesting-code-review)** - 在任務間隙啟動。根據計劃進行審查，並按嚴重程度報告問題。嚴重問題會阻礙進度。

7.  **完成開發分支 (finishing-a-development-branch)** - 任務完成後啟動。驗證測試，提供選項（合併/PR/保留/丟棄），清理工作樹。

**智能體會在執行任何任務前檢查相關技能。** 這是強制性工作流程，而非建議。

### 內容詳解

#### 技能庫

**測試**
*   **test-driven-development** - 紅-綠-重構循環（含測試反模式參考）

**除錯**
*   **systematic-debugging** - 4 階段根本原因分析流程（包含根本原因追蹤、縱深防禦、基於條件的等待技術）
*   **verification-before-completion** - 確保問題已真正解決

**合作**
*   **brainstorming** - 蘇格拉底式設計改進
*   **writing-plans** - 詳細實施計劃
*   **executing-plans** - 帶檢查點的批次執行
*   **dispatching-parallel-agents** - 並行子智能體工作流程
*   **requesting-code-review** - 預審查清單
*   **receiving-code-review** - 回應回饋
*   **using-git-worktrees** - 並行開發分支
*   **finishing-a-development-branch** - 合併/PR 決策工作流程
*   **subagent-driven-development** - 快速迭代，兩階段審查（先審查規範符合性，再審查程式碼品質）

**Meta**
*   **writing-skills** - 遵循最佳實踐創建新技能（包括測試方法）
*   **using-superpowers** - 技能系統簡介

### 哲學

*   **測試驅動開發** - 始終先編寫測試
*   **系統化優於臨時性** - 流程優於猜測
*   **降低複雜度** - 以簡潔為首要目標
*   **證據重於空談** - 在宣佈成功之前務必核實

閱讀更多: [Superpowers for Claude Code](https://blog.fsck.com/2025/10/09/superpowers/)

---



## ⚙️ 詳細設定

大多數功能開箱即用，但你可以根據需求進行深度配置。

### 🔐 認證 (Google / Antigravity)

使用 `opencode-antigravity-auth` 外掛程式進行 Google 認證，支援多帳號負載均衡。
請在 `opencode.json` 中配置模型設置，並閱讀 [相關文檔](https://github.com/NoeFabris/opencode-antigravity-auth)。

### 🤖 智能體配置

在 `my-agents-boss.json` 中自訂智能體。每個智能體支援：
`model`, `temperature`, `permission`, `tools` 等選項。

#### 權限控制 (Permissions)
| 權限 | 描述 | 設定值 |
|------|------|--------|
| `edit` | 檔案編輯權限 | `ask` / `allow` / `deny` |
| `bash` | Bash 命令執行 | `ask` / `allow` / `deny` |
| `webfetch` | 網絡請求權限 | `ask` / `allow` / `deny` |

### 🧩 兼容性 (Compatibility)

My Agents BOSS 提供了強大的兼容層，讓你可以無縫遷移：

*   **Claude Code**：支援 Commands, Agents, Skills, MCP, Hooks (`PreToolUse`, `PostToolUse` 等)。
*   **Google Antigravity**：支援 Knowledge, Rules, Workflows, MCP。
*   **Kilo Code**：支援 Workflows, Skills, Custom Modes。

你可以透過配置開關來禁用特定的兼容層：
```json
// 配置示例
{
  "claude_code": {
    "mcp": true,
    "hooks": false
  }
}
```

### 🧱 內置技能
*   **Playwright**: 瀏覽器自動化、截圖與測試。
*   **Git Master**: 專業的 Git 操作，原子提交與歷史搜尋。

---

## 💡 不僅僅是為了智能體

有些功能是專門為提升**你的**體驗而設計的：

*   **Ralph Loop**: 自引用開發循環，持續運行直到任務完成。(`/ralph`)
*   **關鍵詞檢測**: 自動識別 `analyze`, `investigate` 等詞彙並切換至深度分析模式。
*   **Todo 繼續執行器**: 強制智能體在退出前完成所有承諾的 TODO。
*   **註釋檢查器**: 防止 AI 添加過多無用的註釋，保持程式碼整潔。
*   **上下文監控**: 防止 Context Window 爆滿，實現自動壓縮與提醒。

---

## 📦 開發與貢獻

### 構建與測試
請參閱 [AGENTS.md](AGENTS.md) 獲取詳細的開發指南。

*   **構建**: `mise run build` 或 `bun build ./src/index.ts --outdir dist --target bun`
*   **測試**: `mise run test`

### 貢獻
歡迎提交 Issue 或 Pull Request。

---

## 📄 授權 (License)

MIT License. 詳情請參閱 [LICENSE](LICENSE) 檔案。

---

**作者**: Karson Tsang <karsontsang23@gmail.com>
**儲存庫**: [https://github.com/karsontsang23/My-Agents-BOSS](https://github.com/karsontsang23/My-Agents-BOSS)
