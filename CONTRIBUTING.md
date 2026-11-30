# Contributing

Thank you for helping improve Engineering Pragmatism. This project applies its own principles: small changes, evidence over opinion, and no weakening of security.

## Ground rules

- **Keep the skill Markdown-only.** Do not add scripts, executables, hooks, `allowed-tools`, `!`-command injections, or runtime dependencies.
- **Do not grant permissions.** Contributions must not add wording that lets an agent expand its permissions, bypass security controls, act without authorization, download or execute remote code, or handle secrets.
- **Preserve decision and safety coverage.** Keep Authorization and Trust Boundaries, the Decision Gate, proportional evaluation, and package-manager security explicit. Structural changes should improve clarity without weakening rules; discuss substantial public contributions in an issue first.
- **Stay tool-neutral.** Do not add preferred-tool candidate lists to the core skill. Named tools in documented case studies are historical examples, not defaults. Avoid promotional wording.
- **Support claims with evidence.** If a change cites a benchmark, behavior, or documentation, link a public source. Do not include fabricated or unverifiable numbers.
- **No tracking or remote resources.** Images must be static: no scripts, external references, embedded fonts from remote URLs, or tracking pixels.
- **No personal data.** Do not include personal information, local absolute paths, or secrets in any file.

## How to contribute

1. Open an issue describing the problem and the smallest change that would address it.
2. Fork the repository and create a branch.
3. Make one focused change per pull request. Keep documentation, skill wording, and image changes in separate commits when practical.
4. If you change `SKILL.md`, update all three READMEs where relevant (`README.md` in Traditional Chinese, `README.zh-CN.md` in Simplified Chinese, and `README.en.md` in English), and add an entry under `Unreleased` in `CHANGELOG.md`.
5. Run the checks below and describe what you verified in the pull request.

## Checks before submitting

- `SKILL.md` starts with YAML frontmatter containing `name: engineering-pragmatism` and a `description`.
- Links in the READMEs resolve.
- SVG files contain no `<script>`, event handlers (`on...=`), `<foreignObject>`, or `http(s)://` references other than the SVG namespace.
- The repository still contains only documentation, the skill, and static images.

## Regenerating the social preview image

`assets/social-preview.png` (1280×640) is rendered from `assets/social-preview.svg`. Any local SVG renderer works. For example, with a Chromium-based browser installed:

```bash
chrome --headless --disable-gpu --hide-scrollbars --window-size=1280,640 --screenshot=assets/social-preview.png assets/social-preview.svg
```

Replace `chrome` with the path to your browser (for example `msedge` on Windows). Commit the SVG source and the PNG together.

## License of contributions

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
