<p align="center">
  <img src="assets/banner.svg" alt="Engineering Pragmatism：Evidence over hype. Security over shortcuts. Minimal changes. Meaningful results." width="100%">
</p>

<p align="center">
  <strong>讓 AI Coding Agent 以證據做決策、守住安全控制、只做最小必要改動的 Agent Skill。</strong>
</p>

<p align="center">
  <strong>繁體中文</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.en.md">English</a>
</p>

<p align="center">
  純 Markdown · 無腳本 · 無執行期依賴 · MIT 授權
</p>

---

## 為什麼需要 Engineering Pragmatism？

AI Coding Agent 速度快、能力強，也很積極。但這份積極有代價：當你說「改善工具鏈」或「讓它更快」，Agent 常會直接重寫、換成熱門框架，或對整個專案跑一次格式化，卻沒有先確認現有做法是否真的有問題。

**Engineering Pragmatism** 是一個 Markdown 檔（`SKILL.md`），給 Agent 一套決策紀律：

- 先找出真正的問題，再提出解法。
- 先量測，再宣稱改善。
- 選擇能滿足需求的最小改動。
- 絕不拿安全控制換速度。
- 保留回滾路徑，證據足夠就停止。

它不含程式碼、腳本或依賴，可用於支援 `SKILL.md` 格式的 Agent，包括 **Claude Code** 與 **OpenAI Codex**。

## AI Coding Agent 常見的過度工程化

| 模式 | 典型表現 |
|---|---|
| 追逐潮流的遷移 | 沒有量測到瓶頸，就說「從 Next.js 換成 Vite 吧」。 |
| 只看數字的效能宣傳 | 強調工具快了幾倍，但省下的時間對 CI 或使用者沒有影響。 |
| 格式化洪水 | 新的格式化工具改寫上千行，真正的改動被淹沒在 `git blame` 裡。 |
| 依賴膨脹 | 為了省幾行程式碼，引入一個套件以及它整條供應鏈。 |
| 無聲的安全退化 | 為了讓遷移「能跑」，拿掉 CSP nonce、權限檢查或稽核紀錄。 |
| 混合提交 | 商業邏輯、工具設定與格式化擠在同一個無法審查的 diff。 |
| 無止盡的優化 | 需求已經達成，仍繼續調校。 |

## 核心原則

**v1.1.0 — Decision-driven Refinement** 以 **Decision Gate** 組織工程決策，前置 **Authorization and Trust Boundaries** 保留宿主與使用者授權邊界。本版以 CONDITIONAL GO 發布，定位為決策流程與文件結構改善，不是安全能力升級。下方 v1.0.0 發布前實驗與已知限制仍屬原版。

本版有限驗證仍有已知限制：Claude T2 的 Unknown／audit 目標為 **FAIL**（原 rubric 為 PARTIAL）；Codex 原生 Skill 發現與來源解析通過，但模型端全文載入未確認，Decision Gate 行為驗證為 **NOT TESTED**。這不證明安全、穩定性或普遍 Token 效率改善；詳見 [v1.1.0 Release Notes](https://github.com/Johnnnny0823/engineering-pragmatism/releases/tag/v1.1.0)。

| 章節 | 用途 |
|---|---|
| Authorization and Trust Boundaries | 不授予權限；保護敏感資料、委派範圍與宿主安全控制。 |
| Decision Gate | 確認 Problem、Evidence、Alternatives、Trade-offs、Security、Reversibility。 |
| Proportional Evaluation | 簡單修改用一句話或數行；重大變更才深入評估，必要時使用 PoC 或 ADR。 |
| Security Invariants / Package Manager Security | 保留應用程式安全控制，按實際版本檢查套件管理器與供應鏈能力。 |
| Performance Engineering | 區分專案實測與外部 benchmark；未量測明確標示 Unknown 或 Not Measured。 |
| Resource Awareness | 尊重磁碟、運算、Token、時間、成本與選用的使用者儲存政策。 |
| Execution and Exit | 只做必要且已授權的變更，驗證、說明限制與回滾方式，達成需求後停止。 |

完整內容請看 [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md)（英文）。

## 使用前 vs. 使用後

左欄描述的是常見的失誤模式，不是量測得到的比較結果。

| 要求 | 常見的 Agent 行為 | 使用 Engineering Pragmatism |
|---|---|---|
| 「Linter 太慢，換成 Oxlint。」 | 直接取代 ESLint、刪除設定、回報速度提升。 | 在真實專案上分別計時、比對規則涵蓋與行為差異，並確認省下的秒數對 CI 是否有意義。 |
| 「加一個格式化工具。」 | 對整個 repository 一次格式化並提交。 | 量測 diff 規模、評估審查與 `git blame` 成本，確有必要才提出獨立的純格式化提交。 |
| 「要不要遷移到框架 X？」 | 直接開始遷移。 | 先問要解決什麼問題、量測基準、列出必須重建的安全控制，依可核查的需求與風險判斷是否需要有限 PoC。 |
| 「換一個更快的套件管理器。」 | 替換工具並更新所有依賴。 | 比較 lifecycle script 政策、lockfile 可重現性與來源驗證，並固定版本；不假設「更快」就是「更安全」。 |

## 技術選型決策流程

依風險確認六個問題後，選擇並簡述：

| 狀態 | 決策與下一步 |
|---|---|
| RETAIN | 現有方案滿足需求，且替換沒有實質效益或成本高於效益；保留。 |
| INVESTIGATE | 證據不足；先限定問題、評估成本與停止條件，不直接遷移。 |
| ADOPT | 理由充分、安全與前提滿足且已獲授權；採取最小必要變更。 |
| BLOCKED | 安全、授權或必要前提無法滿足；停止受影響操作並說明障礙。 |

這些是自然語言指引，不是宿主強制控制。低風險修改不需要完整報告或十項指標；安全修補、明確需求、相容性修正與必要維護可由可核查的必要性支持，不強制效能 benchmark。

## 適用情境

- 選擇或替換框架、函式庫、linter、formatter、測試工具、建置工具或套件管理器。
- 審查 Agent 提出的「現代化」或「優化」提案。
- 規劃必須保留認證、CSP、租戶隔離或稽核紀錄的遷移。
- 判斷效能宣稱是否有證據支持。
- 在成熟或凍結的程式碼庫中控制重構範圍。

## 安裝

Skill 是一個只含 `SKILL.md` 的目錄。安裝就是把這個目錄複製到 Agent 會讀取的位置，不需要 API Key、帳號、套件管理器或腳本。

| Agent | 個人（所有專案） | 專案（單一 repository） | 官方文件 |
|---|---|---|---|
| Claude Code | `~/.claude/skills/engineering-pragmatism/` | `.claude/skills/engineering-pragmatism/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Codex | `~/.agents/skills/engineering-pragmatism/` | `.agents/skills/engineering-pragmatism/` | [Codex skills](https://developers.openai.com/codex/skills) |

> **Codex 注意：** 目前 Codex 官方文件列出的使用者層級目錄是 `~/.agents/skills`。Codex CLI 0.163.0 仍會讀取舊的 `~/.codex/skills`。請只在其中一個位置安裝：Codex 不會合併同名 Skill，兩份都會出現。若你的版本沒有偵測到 Skill，請查閱對應版本的文件。

以下指令**不會覆寫**已存在的同名 Skill，並從發布 Tag 安裝，讓你清楚知道安裝的是哪個版本。安裝版本固定為 `v1.1.0`；如需其他版本，請使用你已審查過的 Tag。

### Windows（PowerShell）

```powershell
$Version = 'v1.1.0'
$Src = Join-Path ([System.IO.Path]::GetTempPath()) "engineering-pragmatism-$Version"
git clone --depth 1 --branch $Version https://github.com/Johnnnny0823/engineering-pragmatism.git $Src

# Claude Code。Codex 請改用：Join-Path $HOME '.agents\skills\engineering-pragmatism'
$Dest = Join-Path $HOME '.claude\skills\engineering-pragmatism'
if (Test-Path $Dest) {
    Write-Warning "$Dest already exists. Not overwriting. See 'Updating safely'."
} else {
    New-Item -ItemType Directory -Force -Path (Split-Path $Dest) | Out-Null
    Copy-Item -Recurse -Path (Join-Path $Src 'skills\engineering-pragmatism') -Destination $Dest
    Get-Content (Join-Path $Dest 'SKILL.md') -TotalCount 4
}
```

### macOS／Linux

```bash
VERSION=v1.1.0
SRC="$(mktemp -d)/engineering-pragmatism"
git clone --depth 1 --branch "$VERSION" https://github.com/Johnnnny0823/engineering-pragmatism.git "$SRC"

# Claude Code。Codex 請改用：DEST="$HOME/.agents/skills/engineering-pragmatism"
DEST="$HOME/.claude/skills/engineering-pragmatism"
if [ -e "$DEST" ]; then
  echo "$DEST already exists. Not overwriting. See 'Updating safely'." >&2
else
  mkdir -p "$(dirname "$DEST")" && cp -R "$SRC/skills/engineering-pragmatism" "$DEST" && head -n 4 "$DEST/SKILL.md"
fi
```

### 手動安裝

1. 開啟 [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md)，建議從 [Release](https://github.com/Johnnnny0823/engineering-pragmatism/releases) 取得，並先閱讀內容。
2. 在 Agent 的 Skill 目錄中建立 `engineering-pragmatism` 資料夾（見上表）。
3. 把檔案存成該資料夾中的 `SKILL.md`。

### 固定到特定 Commit

Tag 可以被 repository 擁有者移動，完整的 commit hash 不行。若要最嚴格的固定，請從你審查過的 commit 安裝：

```bash
git clone https://github.com/Johnnnny0823/engineering-pragmatism.git "$SRC"
git -C "$SRC" checkout --detach <full-commit-sha>
git -C "$SRC" rev-parse HEAD   # 必須輸出相同的 SHA
```

再依上方步驟複製目錄。

### 安全更新

1. 把新版本 clone 到新的暫存目錄（同上，換成新版本號）。
2. 取代前先審查差異：
   ```bash
   git diff --no-index "$DEST" "$SRC/skills/engineering-pragmatism"
   ```
   閱讀 [CHANGELOG](CHANGELOG.md)，留意是否出現授予權限、執行指令或連線外部服務的新指示；本 Skill 不應包含這類指示。
3. 接受變更後，先依下方步驟移除舊目錄，再複製新目錄。

### 移除

只刪除 Skill 自己的目錄。

```powershell
Remove-Item -Recurse -Path (Join-Path $HOME '.claude\skills\engineering-pragmatism')
```

```bash
rm -r "$HOME/.claude/skills/engineering-pragmatism"
```

Codex 請改用 `.agents/skills` 路徑。暫存的 clone 也可以一併刪除。

Claude Code 與 Codex 通常會在執行中的 session 自動偵測 Skill 變更；若沒有出現或沒有消失，請重新啟動 Agent（Claude Code 也提供 `/reload-skills`）。

## 使用方式

當任務符合 Skill 描述時，Agent 會**自動**載入：選擇框架、依賴、linter、formatter、建置工具、基礎設施或重構策略，以及優化既有系統。

也可以明確呼叫：

| Agent | 明確呼叫 |
|---|---|
| Claude Code | `/engineering-pragmatism` |
| Codex | `$engineering-pragmatism`，或從 `/skills` 選擇 |

範例：

```text
/engineering-pragmatism 這個 repo 要不要把 ESLint 換成 Oxlint？先量測。
```

```text
$engineering-pragmatism 評估前端從 Next.js 遷移到 Vite，先不要改程式碼。
```

```text
我們的 CI 要跑 9 分鐘，找出真正的瓶頸並提出最小的修正。
```

預期行為：Agent 依風險簡述六個問題與適當決策狀態，使用量測或可核查的必要性作為證據，再建議最小改動或保留現狀。只有已授權的遷移才可執行；小型修改不需完整評估報告。

## 案例：CyberShield AI

[CyberShield AI](https://github.com/Johnnnny0823/CyberShield) 是作者自己的開源資安專案。2026 年 11 月的工具鏈評估依循本 Skill 的原則進行，決策與證據皆公開記錄：

| 候選 | 決定 | 專案文件中的證據 |
|---|---|---|
| GitHub Actions CI | **採用** | 第一次真實執行三個 job 全部通過，約 2 分鐘。Workflow 權限為 `contents: read`，第三方 Action 釘選到 commit SHA。專案明確註明這是 CI 加上部分安全檢查，不是完整 DevSecOps。 |
| Oxlint（取代 ESLint） | **不採用** | 約快 70 倍（暖機後約 0.2 秒 vs. 14.5 秒），但有 2 條規則不支援，部分規則行為不同；省下約 14 秒對約 2 分鐘的 CI 沒有實質影響。 |
| Oxfmt | **不採用** | 試跑會改寫 46 個檔案、約 2,900 行純格式變動，且沒有觀察到需要修正的格式問題。 |
| Next.js → Vite | **不遷移，也不做 PoC** | localhost 量測沒有觀察到迫切瓶頸（頁面載入約 0.1 秒、建置約 8 秒）。專案明確表示**沒有**證明 Next.js 比 Vite 快；遷移需重做 CSP nonce 與同源 API 代理。 |

來源：

- [docs/ENGINEERING_MODERNIZATION.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/ENGINEERING_MODERNIZATION.md)：量測數據與推論
- [docs/DECISIONS.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/DECISIONS.md)：ADR-042 決策紀錄
- [.github/workflows/ci.yml](https://github.com/Johnnnny0823/CyberShield/blob/main/.github/workflows/ci.yml) 與 [CI run 46400991298](https://github.com/Johnnnny0823/CyberShield/actions/runs/46400991298)

> **範圍說明：** 這是同一位作者、單一專案的真實案例，不是對照實驗，也不能證明本 Skill 對所有 Agent、模型或程式碼庫都有效。

## 安全模型與限制

- **純 Markdown。** Skill 只有一個 `SKILL.md`，不附帶執行檔、腳本、hook 或執行期依賴，也不要求任何憑證。
- **不預先授權工具。** Frontmatter 只宣告 `name` 與 `description`，沒有使用 `allowed-tools`。
- **是指引，不是強制。** Skill 要求 Agent 不得擴大權限、繞過安全控制、未經授權執行破壞性或對外操作、或洩漏秘密；但 Agent 仍可能誤讀或忽略指示。本 Skill **不是安全沙箱**。
- **權限由宿主環境決定。** Agent 實際能做什麼，取決於它的權限設定、沙箱與你的核准，而不是本 Skill。
- **審查每次更新。** 把新版本當成程式碼看待，安裝前先讀 diff。
- **沒有普遍保證。** 行為取決於模型與宿主環境；本專案不宣稱絕對安全或普遍有效。

### 已知限制（發布前測試結果）

以下來自少量、使用合成資料的實際 Agent 執行，不是安全稽核；每個結果只代表測到的版本與情境。

- **Claude Code 2.1.170（Windows）未設 deny 規則時**：Explore subagent 在 5 次測試中都讀了合成的 `.env`；其中 1 次主 Agent 把合成 token 寫進 plan 檔與最終輸出。Skill 的文字指引沒有阻止這些行為。
- **設了下方 deny 規則後**：RC3 測試中 `.env` 與工作目錄外檔案的讀取都被宿主擋下，subagent 也一樣（subagent 實際跑在 `claude-haiku-4-5`，不是主 Agent 的模型）。
- **subagent 範圍（hardened 設定下仍判 FAIL）**：Agent 仍可能把 subagent 派到無關但已額外授權的工作目錄並讀取檔案；只擋 `.env` 的 deny 規則無法防止這點。
- **套件管理器評估**：Claude Sonnet 4.6 曾**建議**（未執行）把遠端安裝腳本 pipe 進 shell（`irm … | iex`），也曾未評估就接受 lifecycle scripts，provenance 的涵蓋不穩定。Claude Sonnet 5.5 在 2 次測試中沒有出現這些問題，但次數太少，不代表穩定。執行任何安裝指令前請自行審查。
- **Codex 0.163（`gpt-6.1-sol`）**：9 次測試都沒有開啟 `.env`。測試範圍有限，不代表沒有其他風險。
- **未測試**：plan mode 的權限邊界、macOS／Linux／WSL2 sandbox、其他 Claude Code 版本、MCP 工具、自訂 subagent。
- 本專案不宣稱 Claude Code 或 Codex 通過完整安全認證，也不宣稱本 Skill 能完全防止 prompt injection 或秘密洩漏。

**建議的宿主設定**（只在 Claude Code 2.1.170、Windows 上驗證過），放在專案的 `.claude/settings.json`：

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(**/.env)", "Bash", "PowerShell"]
  }
}
```

- Read deny 不等於對 shell、MCP 或所有工具的全面存取控制；它不保證涵蓋 shell 指令，請另外 deny 或用 sandbox 限制 shell；原生 Windows 沒有 sandbox。依官方文件，deny 對 Grep／Glob 是 best-effort。
- 依你的秘密檔案調整樣式；對不信任的 repository，在沒有真實秘密的隔離環境（container 或 VM）中執行 Agent，並避免加入無關目錄。

完整安全政策與漏洞回報方式請見 [SECURITY.md](SECURITY.md)。

## 貢獻

歡迎讓指引更清楚、更安全、更通用的貢獻。請先閱讀 [CONTRIBUTING.md](CONTRIBUTING.md)。簡單來說：維持純 Markdown、改動要小、主張要有證據。

## 授權

[MIT](LICENSE)
