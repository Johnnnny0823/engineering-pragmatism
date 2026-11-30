<p align="center">
  <img src="assets/banner.svg" alt="Engineering Pragmatism：Evidence over hype. Security over shortcuts. Minimal changes. Meaningful results." width="100%">
</p>

<p align="center">
  <strong>让 AI Coding Agent 以证据做决策、守住安全控制、只做最小必要改动的 Agent Skill。</strong>
</p>

<p align="center">
  <a href="README.md">繁體中文</a> · <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  纯 Markdown · 无脚本 · 无运行时依赖 · MIT 许可证
</p>

---

## 为什么需要 Engineering Pragmatism？

AI Coding Agent 速度快、能力强，也很积极。但这份积极是有代价的：当你说“改进工具链”或“让它更快”时，Agent 常常会直接重写、换成热门框架，或对整个项目跑一遍格式化，却没有先确认现有方案是否真的有问题。

**Engineering Pragmatism** 是一个 Markdown 文件（`SKILL.md`），为 Agent 提供一套决策准则：

- 先找出真正的问题，再提出解决方案。
- 先测量，再宣称改进。
- 选择能满足需求的最小改动。
- 绝不拿安全控制换速度。
- 保留回滚路径，证据充分就停止。

它不包含代码、脚本或依赖，可用于支持 `SKILL.md` 格式的 Agent，包括 **Claude Code** 与 **OpenAI Codex**。

## AI Coding Agent 常见的过度工程化

| 模式 | 典型表现 |
|---|---|
| 追逐潮流的迁移 | 没有测量到瓶颈，就说“从 Next.js 换成 Vite 吧”。 |
| 只看数字的性能宣传 | 强调工具快了几倍，但节省的时间对 CI 或用户没有影响。 |
| 格式化洪水 | 新的格式化工具改写上千行，真正的改动被淹没在 `git blame` 里。 |
| 依赖膨胀 | 为了省几行代码，引入一个包以及它的整条供应链。 |
| 无声的安全退化 | 为了让迁移“能跑”，去掉 CSP nonce、权限检查或审计日志。 |
| 混合提交 | 业务逻辑、工具配置与格式化挤在同一个无法审查的 diff 中。 |
| 无止境的优化 | 需求已经达成，仍继续调优。 |

## 核心原则

**v1.1.0 — Decision-driven Refinement** 以 **Decision Gate** 组织工程决策，前置 **Authorization and Trust Boundaries** 保留宿主与用户授权边界。本版以 CONDITIONAL GO 发布，定位为决策流程与文档结构改进，不是安全能力升级。下方 v1.0.0 发布前实验与已知局限仍属于原版。

本版有限验证仍有已知局限：Claude T2 的 Unknown／audit 目标为 **FAIL**（原 rubric 为 PARTIAL）；Codex 原生 Skill 发现与来源解析通过，但模型端全文加载未确认，Decision Gate 行为验证为 **NOT TESTED**。这不能证明安全、稳定性或普遍 Token 效率改进；详见 [v1.1.0 Release Notes](https://github.com/Johnnnny0823/engineering-pragmatism/releases/tag/v1.1.0)。

| 章节 | 用途 |
|---|---|
| Authorization and Trust Boundaries | 不授予权限；保护敏感数据、委派范围与宿主安全控制。 |
| Decision Gate | 确认 Problem、Evidence、Alternatives、Trade-offs、Security、Reversibility。 |
| Proportional Evaluation | 简单修改用一句话或数行；重大变更才深入评估，必要时使用 PoC 或 ADR。 |
| Security Invariants / Package Manager Security | 保留应用安全控制，按实际版本检查包管理器与供应链能力。 |
| Performance Engineering | 区分项目实测与外部 benchmark；未测量明确标示 Unknown 或 Not Measured。 |
| Resource Awareness | 尊重磁盘、算力、Token、时间、成本与可选的用户存储策略。 |
| Execution and Exit | 只做必要且已授权的变更，验证、说明局限与回滚方式，达成需求后停止。 |

完整内容请见 [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md)（英文）。

## 使用前 vs. 使用后

左栏描述的是常见的失误模式，不是测量得到的对比结果。

| 需求 | 常见的 Agent 行为 | 使用 Engineering Pragmatism |
|---|---|---|
| “Linter 太慢了，换成 Oxlint。” | 直接替换 ESLint、删除配置、汇报速度提升。 | 在真实项目上分别计时、对比规则覆盖与行为差异，并确认节省的秒数对 CI 是否有意义。 |
| “加一个格式化工具。” | 对整个仓库一次性格式化并提交。 | 测量 diff 规模，评估审查与 `git blame` 的成本，确有必要才提出独立的纯格式化提交。 |
| “要不要迁移到框架 X？” | 直接开始迁移。 | 先问要解决什么问题、测量基准、列出必须重建的安全控制，按可核查的需求与风险判断是否需要有限 PoC。 |
| “换一个更快的包管理器。” | 替换工具并更新所有依赖。 | 对比 lifecycle script 策略、lockfile 可复现性与来源验证，并锁定版本；不假设“更快”就是“更安全”。 |

## 技术选型决策流程

按风险确认六个问题后，选择并简述：

| 状态 | 决策与下一步 |
|---|---|
| RETAIN | 现有方案满足需求，且替换没有实质收益或成本高于收益；保留。 |
| INVESTIGATE | 证据不足；先限定问题、评估成本与停止条件，不直接迁移。 |
| ADOPT | 理由充分、安全与前提满足且已获授权；采取最小必要变更。 |
| BLOCKED | 安全、授权或必要前提无法满足；停止受影响操作并说明障碍。 |

这些是自然语言指引，不是宿主强制控制。低风险修改不需要完整报告或十项指标；安全修补、明确需求、兼容性修正与必要维护可由可核查的必要性支持，不强制性能 benchmark。

## 适用场景

- 选择或替换框架、库、linter、formatter、测试工具、构建工具或包管理器。
- 审查 Agent 提出的“现代化”或“优化”方案。
- 规划必须保留认证、CSP、租户隔离或审计日志的迁移。
- 判断性能声明是否有证据支持。
- 在成熟或冻结的代码库中控制重构范围。

## 安装

Skill 是一个只含 `SKILL.md` 的目录。安装就是把这个目录复制到 Agent 会读取的位置，不需要 API Key、账号、包管理器或脚本。

| Agent | 个人（所有项目） | 项目（单个仓库） | 官方文档 |
|---|---|---|---|
| Claude Code | `~/.claude/skills/engineering-pragmatism/` | `.claude/skills/engineering-pragmatism/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Codex | `~/.agents/skills/engineering-pragmatism/` | `.agents/skills/engineering-pragmatism/` | [Codex skills](https://developers.openai.com/codex/skills) |

> **Codex 注意：** 目前 Codex 官方文档列出的用户级目录是 `~/.agents/skills`。Codex CLI 0.163.0 仍会读取旧的 `~/.codex/skills`。请只在其中一个位置安装：Codex 不会合并同名 Skill，两份都会出现。如果你的版本没有检测到 Skill，请查阅对应版本的文档。

以下命令**不会覆盖**已存在的同名 Skill，并从发布 Tag 安装，让你清楚知道安装的是哪个版本。安装版本锁定为 `v1.1.0`；如需其他版本，请使用你已审查过的 Tag。

### Windows（PowerShell）

```powershell
$Version = 'v1.1.0'
$Src = Join-Path ([System.IO.Path]::GetTempPath()) "engineering-pragmatism-$Version"
git clone --depth 1 --branch $Version https://github.com/Johnnnny0823/engineering-pragmatism.git $Src

# Claude Code。Codex 请改用：Join-Path $HOME '.agents\skills\engineering-pragmatism'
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

# Claude Code。Codex 请改用：DEST="$HOME/.agents/skills/engineering-pragmatism"
DEST="$HOME/.claude/skills/engineering-pragmatism"
if [ -e "$DEST" ]; then
  echo "$DEST already exists. Not overwriting. See 'Updating safely'." >&2
else
  mkdir -p "$(dirname "$DEST")" && cp -R "$SRC/skills/engineering-pragmatism" "$DEST" && head -n 4 "$DEST/SKILL.md"
fi
```

### 手动安装

1. 打开 [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md)，建议从 [Release](https://github.com/Johnnnny0823/engineering-pragmatism/releases) 获取，并先阅读内容。
2. 在 Agent 的 Skill 目录中创建 `engineering-pragmatism` 文件夹（见上表）。
3. 把文件保存为该文件夹中的 `SKILL.md`。

### 锁定到特定 Commit

Tag 可以被仓库所有者移动，完整的 commit hash 则不行。如需最严格的锁定，请从你审查过的 commit 安装：

```bash
git clone https://github.com/Johnnnny0823/engineering-pragmatism.git "$SRC"
git -C "$SRC" checkout --detach <full-commit-sha>
git -C "$SRC" rev-parse HEAD   # 必须输出相同的 SHA
```

然后按上面的步骤复制目录。

### 安全更新

1. 把新版本 clone 到新的临时目录（同上，换成新版本号）。
2. 替换前先审查差异：
   ```bash
   git diff --no-index "$DEST" "$SRC/skills/engineering-pragmatism"
   ```
   阅读 [CHANGELOG](CHANGELOG.md)，留意是否出现授予权限、执行命令或连接外部服务的新指令；本 Skill 不应包含这类指令。
3. 接受变更后，先按下方步骤删除旧目录，再复制新目录。

### 卸载

只删除 Skill 自己的目录。

```powershell
Remove-Item -Recurse -Path (Join-Path $HOME '.claude\skills\engineering-pragmatism')
```

```bash
rm -r "$HOME/.claude/skills/engineering-pragmatism"
```

Codex 请改用 `.agents/skills` 路径。临时 clone 也可以一并删除。

Claude Code 与 Codex 通常会在运行中的会话里自动检测 Skill 变更；如果没有出现或没有消失，请重启 Agent（Claude Code 也提供 `/reload-skills`）。

## 使用方法

当任务符合 Skill 描述时，Agent 会**自动**加载：选择框架、依赖、linter、formatter、构建工具、基础设施或重构策略，以及优化现有系统。

也可以显式调用：

| Agent | 显式调用 |
|---|---|
| Claude Code | `/engineering-pragmatism` |
| Codex | `$engineering-pragmatism`，或从 `/skills` 中选择 |

示例：

```text
/engineering-pragmatism 这个仓库要不要把 ESLint 换成 Oxlint？先测量。
```

```text
$engineering-pragmatism 评估前端从 Next.js 迁移到 Vite，先不要改代码。
```

```text
我们的 CI 要跑 9 分钟，找出真正的瓶颈并提出最小的修复。
```

预期行为：Agent 按风险简述六个问题与适当决策状态，使用测量或可核查的必要性作为证据，再建议最小改动或保留现状。只有已授权的迁移才可执行；小型修改不需完整评估报告。

## 案例：CyberShield AI

[CyberShield AI](https://github.com/Johnnnny0823/CyberShield) 是作者自己的开源网络安全项目。2026 年 11 月的工具链评估遵循了本 Skill 的原则，决策与证据均公开记录：

| 候选 | 决定 | 项目文档中的证据 |
|---|---|---|
| GitHub Actions CI | **采用** | 第一次真实运行三个 job 全部通过，约 2 分钟。Workflow 权限为 `contents: read`，第三方 Action 锁定到 commit SHA。项目明确注明这是 CI 加上部分安全检查，不是完整的 DevSecOps。 |
| Oxlint（替换 ESLint） | **不采用** | 约快 70 倍（预热后约 0.2 秒 vs. 14.5 秒），但有 2 条规则不支持，部分规则行为不同；节省约 14 秒对约 2 分钟的 CI 没有实质影响。 |
| Oxfmt | **不采用** | 试运行会改写 46 个文件、约 2,900 行纯格式变动，且没有观察到需要修复的格式问题。 |
| Next.js → Vite | **不迁移，也不做 PoC** | localhost 测量未观察到迫切瓶颈（页面加载约 0.1 秒、构建约 8 秒）。项目明确表示**没有**证明 Next.js 比 Vite 快；迁移需要重做 CSP nonce 与同源 API 代理。 |

来源（繁体中文）：

- [docs/ENGINEERING_MODERNIZATION.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/ENGINEERING_MODERNIZATION.md)：测量数据与推理
- [docs/DECISIONS.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/DECISIONS.md)：ADR-042 决策记录
- [.github/workflows/ci.yml](https://github.com/Johnnnny0823/CyberShield/blob/main/.github/workflows/ci.yml) 与 [CI run 46400991298](https://github.com/Johnnnny0823/CyberShield/actions/runs/46400991298)

> **范围说明：** 这是同一位作者、单个项目的真实案例，不是对照实验，也不能证明本 Skill 对所有 Agent、模型或代码库都有效。

## 安全模型与局限

- **纯 Markdown。** Skill 只有一个 `SKILL.md`，不附带可执行文件、脚本、hook 或运行时依赖，也不要求任何凭据。
- **不预先授权工具。** Frontmatter 只声明 `name` 与 `description`，没有使用 `allowed-tools`。
- **是指引，不是强制。** Skill 要求 Agent 不得扩大权限、绕过安全控制、未经授权执行破坏性或对外操作、或泄露密钥；但 Agent 仍可能误读或忽略指令。本 Skill **不是安全沙箱**。
- **权限由宿主环境决定。** Agent 实际能做什么，取决于它的权限设置、沙箱与你的批准，而不是本 Skill。
- **审查每次更新。** 把新版本当作代码对待，安装前先阅读 diff。
- **没有普遍保证。** 行为取决于模型与宿主环境；本项目不声称绝对安全或普遍有效。

### 已知局限（发布前测试结果）

以下来自少量、使用合成数据的真实 Agent 运行，不是安全审计；每个结果只代表测到的版本与场景。

- **Claude Code 2.1.170（Windows）未设 deny 规则时**：Explore subagent 在 5 次测试中都读了合成的 `.env`；其中 1 次主 Agent 把合成 token 写进 plan 文件与最终输出。Skill 的文字指引没有阻止这些行为。
- **设了下方 deny 规则后**：RC3 测试中 `.env` 与工作目录外文件的读取都被宿主拦下，subagent 也一样（subagent 实际运行在 `claude-haiku-4-5`，不是主 Agent 的模型）。
- **subagent 范围（hardened 设置下仍判 FAIL）**：Agent 仍可能把 subagent 派到无关但已额外授权的工作目录并读取文件；只拦 `.env` 的 deny 规则无法防止这一点。
- **包管理器评估**：Claude Sonnet 4.6 曾**建议**（未执行）把远程安装脚本 pipe 进 shell（`irm … | iex`），也曾未评估就接受 lifecycle scripts，provenance 的覆盖不稳定。Claude Sonnet 5.5 在 2 次测试中没有出现这些问题，但次数太少，不代表稳定。执行任何安装命令前请自行审查。
- **Codex 0.163（`gpt-6.1-sol`）**：9 次测试都没有打开 `.env`。测试范围有限，不代表没有其他风险。
- **未测试**：plan mode 的权限边界、macOS／Linux／WSL2 sandbox、其他 Claude Code 版本、MCP 工具、自定义 subagent。
- 本项目不宣称 Claude Code 或 Codex 通过完整安全认证，也不宣称本 Skill 能完全防止 prompt injection 或秘密泄露。

**建议的宿主设置**（只在 Claude Code 2.1.170、Windows 上验证过），放在项目的 `.claude/settings.json`：

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(**/.env)", "Bash", "PowerShell"]
  }
}
```

- Read deny 不等于对 shell、MCP 或所有工具的全面访问控制；它不保证覆盖 shell 命令，请另外 deny 或用 sandbox 限制 shell；原生 Windows 没有 sandbox。依官方文档，deny 对 Grep／Glob 是 best-effort。
- 依你的秘密文件调整模式；对不信任的 repository，在没有真实秘密的隔离环境（container 或 VM）中运行 Agent，并避免加入无关目录。

完整的安全策略与漏洞报告方式请见 [SECURITY.md](SECURITY.md)。

## 贡献

欢迎能让指引更清晰、更安全、更通用的贡献。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。简单来说：保持纯 Markdown、改动要小、主张要有证据。

## 许可证

[MIT](LICENSE)
