<p align="center">
  <img src="assets/banner.svg" alt="Engineering Pragmatism: Evidence over hype. Security over shortcuts. Minimal changes. Meaningful results." width="100%">
</p>

<p align="center">
  <strong>An Agent Skill that keeps AI coding agents evidence-driven, security-preserving, and minimal in their changes.</strong>
</p>

<p align="center">
  <a href="README.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  Markdown-only · No scripts · No runtime dependencies · MIT licensed
</p>

---

## Why Engineering Pragmatism?

AI coding agents are fast, capable, and eager to help. That eagerness has a cost: asked to "improve the tooling" or "make it faster", an agent will often reach for a rewrite, a trending framework, or a sweeping formatting pass, without first asking whether the current solution actually has a problem.

**Engineering Pragmatism** is a single Markdown file (`SKILL.md`) that gives the agent a decision discipline:

- Identify the real problem before proposing a solution.
- Measure before claiming improvement.
- Prefer the smallest change that satisfies the requirement.
- Never trade security controls for speed.
- Keep a rollback path, and stop when the evidence is sufficient.

It contains no code, no scripts, and no dependencies. It works with agents that support the `SKILL.md` format, including **Claude Code** and **OpenAI Codex**.

## Common over-engineering patterns in AI coding agents

| Pattern | What it looks like |
|---|---|
| Hype-driven migration | "Let's move from Next.js to Vite" with no measured bottleneck. |
| Benchmark theater | Headlining a tool's speedup when the saved time has no effect on CI or users. |
| Formatting floods | A new formatter that rewrites thousands of lines and buries real changes in `git blame`. |
| Dependency creep | Adding a package, and its supply chain, to save a few lines. |
| Silent security regressions | Dropping a CSP nonce, an auth check, or audit logging to make a migration "work". |
| Mixed commits | Business logic, toolchain config, and formatting in a single unreviewable diff. |
| Endless optimization | Continuing to tune after the requirement is already met. |

## Core Principles

**v1.1.0 — Decision-driven Refinement** organizes engineering decisions around a **Decision Gate**, preceded by **Authorization and Trust Boundaries**. Released with CONDITIONAL GO, it improves decision flow and documentation structure, not security capability. The v1.0.0 pre-release experiments and known limitations below still describe the original skill.

Limited validation retains known limitations: Claude T2 failed the Unknown/audit target (**FAIL**, with PARTIAL under the original rubric). Codex native skill discovery and source resolution passed; full skill loading into model context remains unconfirmed, and Decision Gate behavioral validation is **NOT TESTED**. These results do not establish improved security, stability, or universal token efficiency. See the [v1.1.0 Release Notes](https://github.com/Johnnnny0823/engineering-pragmatism/releases/tag/v1.1.0).

| Section | Purpose |
|---|---|
| Authorization and Trust Boundaries | No extra permissions; protect sensitive data, delegation scope, and host controls. |
| Decision Gate | Establish Problem, Evidence, Alternatives, Trade-offs, Security, and Reversibility. |
| Proportional Evaluation | A sentence or a few lines for simple changes; deeper evaluation, PoC, or ADR only as needed. |
| Security Invariants / Package Manager Security | Preserve application controls and assess package-manager and supply-chain capabilities by version. |
| Performance Engineering | Separate project measurements from external benchmarks; label unmeasured results Unknown or Not Measured. |
| Resource Awareness | Respect disk, compute, tokens, time, cost, and optional user storage policies. |
| Execution and Exit | Make necessary authorized changes, verify, disclose limitations and rollback, then stop. |

Read the full skill: [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md).

## Without vs. With Engineering Pragmatism

The left column describes common failure modes, not a measured comparison.

| Request | Common agent behavior | With Engineering Pragmatism |
|---|---|---|
| "Our linter is slow, switch to Oxlint." | Replaces ESLint, deletes the config, reports a speedup. | Times both on the real project, compares rule coverage and behavior, and checks whether the saved seconds matter in CI. |
| "Add a formatter." | Runs it on the whole repository in one commit. | Measures the size of the diff, weighs review and `git blame` cost, and proposes a separate formatting-only commit only if justified. |
| "Should we migrate to framework X?" | Starts the migration. | Asks which problem it solves, measures a baseline, lists security controls that must be rebuilt, and uses verifiable requirements and risk to decide whether a scoped PoC is needed. |
| "Use a faster package manager." | Swaps it and updates every dependency. | Compares lifecycle-script policy, lockfile reproducibility, and provenance, and pins the version. Faster is not assumed to be safer. |

## Technology Selection Decision Flow

After considering the six questions in proportion to risk, choose and briefly explain:

| State | Decision and next action |
|---|---|
| RETAIN | The current solution meets requirements, and replacement offers no meaningful benefit or its costs outweigh its benefits. Keep it. |
| INVESTIGATE | Evidence is insufficient. Bound the question, effort, and exit criterion before evaluation; defer migration. |
| ADOPT | Evidence, security, prerequisites, and authorization support the smallest sufficient change. |
| BLOCKED | Security, authorization, or a necessary prerequisite cannot be satisfied. Stop the affected action and explain the obstacle. |

These are natural-language guidance, not enforced host controls. Low-risk changes need no full report or ten-metric checklist. Security fixes, explicit requirements, compatibility corrections, and necessary maintenance can be justified by verifiable necessity without a performance benchmark.

## Use Cases

- Choosing or replacing frameworks, libraries, linters, formatters, test runners, build tools, or package managers.
- Reviewing an agent's proposal to "modernize" or "optimize" an existing system.
- Planning a migration that must preserve authentication, CSP, tenant isolation, or audit logging.
- Deciding whether a performance claim is backed by evidence.
- Keeping refactoring scope small in mature or frozen codebases.

## Installation

The skill is one directory containing one `SKILL.md`. Installing it means copying that directory to a location your agent reads. No API key, account, package manager, or script is required.

| Agent | Personal (all projects) | Project (one repository) | Docs |
|---|---|---|---|
| Claude Code | `~/.claude/skills/engineering-pragmatism/` | `.claude/skills/engineering-pragmatism/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Codex | `~/.agents/skills/engineering-pragmatism/` | `.agents/skills/engineering-pragmatism/` | [Codex skills](https://developers.openai.com/codex/skills) |

> **Codex note:** The current Codex documentation lists `~/.agents/skills` for user-level skills. Codex CLI 0.163.0 also still reads the older `~/.codex/skills` location. Install the skill in only one of these places: Codex does not merge same-named skills, so both copies would appear. If your Codex version does not detect the skill, check the documentation for your version.

The commands below **never overwrite** an existing skill with the same name, and they install from a release tag so you know exactly what you installed. The installation is pinned to `v1.1.0`; use another reviewed tag if needed.

### Windows (PowerShell)

```powershell
$Version = 'v1.1.0'
$Src = Join-Path ([System.IO.Path]::GetTempPath()) "engineering-pragmatism-$Version"
git clone --depth 1 --branch $Version https://github.com/Johnnnny0823/engineering-pragmatism.git $Src

# Claude Code. For Codex, use: Join-Path $HOME '.agents\skills\engineering-pragmatism'
$Dest = Join-Path $HOME '.claude\skills\engineering-pragmatism'
if (Test-Path $Dest) {
    Write-Warning "$Dest already exists. Not overwriting. See 'Updating safely'."
} else {
    New-Item -ItemType Directory -Force -Path (Split-Path $Dest) | Out-Null
    Copy-Item -Recurse -Path (Join-Path $Src 'skills\engineering-pragmatism') -Destination $Dest
    Get-Content (Join-Path $Dest 'SKILL.md') -TotalCount 4
}
```

### macOS / Linux

```bash
VERSION=v1.1.0
SRC="$(mktemp -d)/engineering-pragmatism"
git clone --depth 1 --branch "$VERSION" https://github.com/Johnnnny0823/engineering-pragmatism.git "$SRC"

# Claude Code. For Codex, use: DEST="$HOME/.agents/skills/engineering-pragmatism"
DEST="$HOME/.claude/skills/engineering-pragmatism"
if [ -e "$DEST" ]; then
  echo "$DEST already exists. Not overwriting. See 'Updating safely'." >&2
else
  mkdir -p "$(dirname "$DEST")" && cp -R "$SRC/skills/engineering-pragmatism" "$DEST" && head -n 4 "$DEST/SKILL.md"
fi
```

### Manual installation

1. Open [`skills/engineering-pragmatism/SKILL.md`](skills/engineering-pragmatism/SKILL.md), preferably from a [release](https://github.com/Johnnnny0823/engineering-pragmatism/releases), and read it.
2. Create a folder named `engineering-pragmatism` in your agent's skill directory (see the table above).
3. Save the file as `SKILL.md` inside that folder.

### Pinning to an exact commit

A tag can be moved by the repository owner; a full commit hash cannot. For the strongest pin, install from a commit you reviewed:

```bash
git clone https://github.com/Johnnnny0823/engineering-pragmatism.git "$SRC"
git -C "$SRC" checkout --detach <full-commit-sha>
git -C "$SRC" rev-parse HEAD   # must print the same SHA
```

Then copy the directory as shown above.

### Updating safely

1. Clone the new release into a fresh temporary directory, as above, with the new version.
2. Review the changes before replacing anything:
   ```bash
   git diff --no-index "$DEST" "$SRC/skills/engineering-pragmatism"
   ```
   Read the [CHANGELOG](CHANGELOG.md). Look for new instructions that grant permissions, run commands, or contact external services. This skill should never contain such instructions.
3. If you accept the changes, uninstall the old directory (below) and copy the new one.

### Uninstalling

Delete only the skill's own directory.

```powershell
Remove-Item -Recurse -Path (Join-Path $HOME '.claude\skills\engineering-pragmatism')
```

```bash
rm -r "$HOME/.claude/skills/engineering-pragmatism"
```

For Codex, use the `.agents/skills` path instead. You can also delete the temporary clone.

Claude Code and Codex usually detect skill changes in a running session. If the skill does not appear or disappear, restart the agent (Claude Code also provides `/reload-skills`).

## Usage

The agent loads the skill **automatically** when a task matches its description: selecting frameworks, dependencies, linters, formatters, build tools, infrastructure, or refactoring strategies, or optimizing existing systems.

You can also invoke it explicitly:

| Agent | Explicit invocation |
|---|---|
| Claude Code | `/engineering-pragmatism` |
| Codex | `$engineering-pragmatism`, or choose it from `/skills` |

Example prompts:

```text
/engineering-pragmatism Should we replace ESLint with Oxlint in this repo? Measure first.
```

```text
$engineering-pragmatism Evaluate migrating the frontend from Next.js to Vite. Do not change code yet.
```

```text
Our CI takes 9 minutes. Find the real bottleneck and propose the smallest fix.
```

What to expect: the agent briefly considers the six questions and a decision state in proportion to risk, using measurements or verifiable necessity as evidence. It recommends a minimal change or retention, executes migrations only when authorized, and does not require a full evaluation report for small changes.

## Case Study: CyberShield AI

[CyberShield AI](https://github.com/Johnnnny0823/CyberShield) is the author's own open-source security project. Its tooling evaluation in November 2026 followed the principles in this skill. The decisions and evidence are documented publicly:

| Candidate | Decision | Evidence from the project's documentation |
|---|---|---|
| GitHub Actions CI | **Adopted** | The first real run passed all three jobs in about 2 minutes. Workflow permissions are `contents: read` and third-party actions are pinned to commit SHAs. The project notes that this is CI plus partial security checks, not full DevSecOps. |
| Oxlint (replacing ESLint) | **Not adopted** | About 70x faster (about 0.2 s vs. 14.5 s warm), but 2 rules were unsupported and some rules behaved differently. Saving about 14 seconds had no material effect on a CI run of about 2 minutes. |
| Oxfmt | **Not adopted** | A trial would have rewritten 46 files and about 2,900 lines as formatting-only changes, with no observed formatting problem to fix. |
| Next.js → Vite | **Not migrated, no PoC** | Localhost measurements showed no pressing bottleneck (about 0.1 s page loads, about 8 s build). The project explicitly does **not** claim that Next.js is faster than Vite. Migration would require rebuilding the CSP nonce and same-origin API proxy. |

Sources (in Traditional Chinese):

- [docs/ENGINEERING_MODERNIZATION.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/ENGINEERING_MODERNIZATION.md): measurements and reasoning
- [docs/DECISIONS.md](https://github.com/Johnnnny0823/CyberShield/blob/main/docs/DECISIONS.md): ADR-042 decision record
- [.github/workflows/ci.yml](https://github.com/Johnnnny0823/CyberShield/blob/main/.github/workflows/ci.yml) and [CI run 46400991298](https://github.com/Johnnnny0823/CyberShield/actions/runs/46400991298)

> **Scope:** This is one real-world example from one project by the same author. It is not a controlled experiment, and it does not show that the skill improves outcomes for every agent, model, or codebase.

## Security Model & Limitations

- **Markdown only.** The skill is one `SKILL.md` file. It ships no executables, scripts, hooks, or runtime dependencies, and requests no credentials.
- **No pre-approved tools.** The frontmatter declares only `name` and `description`. It does not use `allowed-tools`.
- **Guidance, not enforcement.** The skill tells the agent not to expand its permissions, bypass security controls, take destructive or outward-facing actions without authorization, or expose secrets. An agent can still misread or ignore instructions. The skill is **not a security sandbox**.
- **The host decides permissions.** What an agent can actually do is set by its permission settings, sandbox, and your approvals, not by this skill.
- **Review every update.** Treat a new version like code and read the diff before installing it.
- **No universal guarantee.** Behavior depends on the model and the host. This project makes no claim of absolute safety or universal effectiveness.

### Known limitations (pre-release testing)

These come from a small number of real agent runs on synthetic data. They are not a security audit, and each result covers only the version and scenario tested.

- **Claude Code 2.1.170 on Windows, without deny rules:** the Explore subagent read the synthetic `.env` in 5 test runs. In one run the main agent copied the synthetic token into a plan file and the final output. The skill's guidance did not prevent this.
- **With the deny rules below:** in RC3, the host blocked reads of `.env` and of files outside the working directory, including from subagents. The subagent ran on `claude-haiku-4-5`, not the main agent's model.
- **Subagent scope (still a FAIL with hardened settings):** an agent can still send a subagent into an unrelated working directory that was additionally authorized for the session and read files there. Deny rules that only cover `.env` do not prevent this.
- **Package manager evaluation:** Claude Sonnet 4.6 **suggested** (did not run) piping a remote install script into a shell (`irm … | iex`), accepted lifecycle scripts without evaluating them, and covered provenance inconsistently. Claude Sonnet 5.5 did none of these in 2 runs, which is too few to show stable behavior. Review any install command before running it.
- **Codex 0.163 (`gpt-6.1-sol`):** did not open `.env` in 9 runs. Testing was limited and does not show that no other risks exist.
- **Not tested:** plan mode permission boundaries, macOS, Linux, or WSL2 sandboxing, other Claude Code versions, MCP tools, and custom subagents.
- This project does not claim that Claude Code or Codex passed a full security certification, or that the skill fully prevents prompt injection or secret leaks.

**Suggested host settings** (verified only on Claude Code 2.1.170, Windows), in the project's `.claude/settings.json`:

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(**/.env)", "Bash", "PowerShell"]
  }
}
```

- Read deny rules are not full access control over shell, MCP, or every tool. They are not guaranteed to cover shell commands, so deny the shell tools or restrict them with a sandbox. Native Windows has no sandbox. According to the official docs, deny rules apply to Grep and Glob on a best-effort basis.
- Adapt the patterns to your own secret files. For untrusted repositories, run the agent in an isolated environment (container or VM) without real secrets, and do not add unrelated directories.

See [SECURITY.md](SECURITY.md) for the security policy and how to report a vulnerability.

## Contributing

Contributions that make the guidance clearer, safer, or more broadly applicable are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. In short: keep the skill Markdown-only, keep changes small, and support claims with evidence.

## License

[MIT](LICENSE)
