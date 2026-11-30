# Security Policy

## What this project is

Engineering Pragmatism is a **Markdown-only Agent Skill**. The distributed skill is a single file, `skills/engineering-pragmatism/SKILL.md`.

- **No bundled executables.** The skill contains no scripts, binaries, hooks, or `!`-command injections.
- **No runtime dependencies.** Nothing is installed, downloaded, or executed when the skill is loaded.
- **No requested credentials.** The skill never asks for API keys, tokens, passwords, or accounts.
- **No pre-approved tools.** The frontmatter declares only `name` and `description`; it does not use `allowed-tools` or similar fields.
- **No data collection.** The project contains no telemetry, tracking, or network calls. The SVG images in `assets/` contain no scripts, remote resources, or external references.

## What this project is not

- **It is engineering guidance, not a security sandbox.** The skill instructs the agent not to expand its permissions, bypass security controls, take destructive or outward-facing actions without authorization, or expose secrets. These are instructions to a language model. A model can misread or ignore them.
- **The host environment determines the agent's actual permissions.** Use your agent's permission settings, sandbox, and approval prompts to control what it can do. Do not rely on this skill, or any skill, as a security control.
- **It is not certified or audited by any third party.** No claim of absolute safety is made.

## Recommendations for users

- Read `SKILL.md` before installing it. It is short.
- Install from a release tag or, for the strongest guarantee, a full commit SHA you reviewed.
- Review the diff and the [CHANGELOG](CHANGELOG.md) before every update. Be suspicious of any new instruction that grants permissions, runs commands, downloads code, or contacts external services. This skill should never contain such instructions.
- Review operations an agent proposes, regardless of which skills are loaded.

## Known limitations

- `SKILL.md` is guidance for the model. It is not an enforced control, and it did not stop sensitive-file reads in pre-release testing.
- In testing on Claude Code 2.1.170 (Windows) with synthetic data, subagents read a `.env` file when no deny rules were set, and one run copied the synthetic value into a plan file and the final output. With project deny rules, those reads were blocked.
- Agents also suggested an unsafe remote-script install (not run), sent a subagent into an unrelated but additionally authorized working directory (a FAIL even with hardened settings), and evaluated lifecycle scripts and provenance inconsistently.
- Codex 0.163 did not open `.env` in 9 runs. That limited result does not show the absence of other risks.
- Read deny rules are not full access control over shell, MCP, or every tool. Plan mode permission boundaries were not tested.
- This project does not claim that Claude Code or Codex passed a full security certification, or that the skill fully prevents prompt injection or secret leaks.
- Use host controls: permission deny rules for secret files, deny or sandbox shell tools, and isolated environments without real secrets for untrusted repositories. See the Security Model section of the [README](README.en.md#known-limitations-pre-release-testing) for a settings example and its tested scope.

## Supported versions

Only the latest release receives fixes. Older releases remain available as tags but are not updated.

## Reporting a vulnerability

Examples of in-scope issues:

- Wording in `SKILL.md` that could reasonably lead an agent to expand its permissions, bypass a security control, run destructive or outward-facing actions without authorization, or expose secrets.
- Prompt-injection content, hidden or encoded text, or unsafe instructions in any file.
- Installation instructions that could overwrite user data or run untrusted code.
- Scripts, remote resources, or tracking in the image assets.

To report an issue privately, use GitHub's private vulnerability reporting: open the repository's **Security** tab and choose **Report a vulnerability**.

If that option is unavailable, open a regular issue that says you have a security report and asks for a private contact channel. Do not include exploit details in a public issue.

This is a volunteer-maintained project. Reports are handled on a best-effort basis, with no guaranteed response time.
