---
name: engineering-pragmatism
description: Evidence-driven engineering and minimal-change technology adoption. Use when selecting frameworks, dependencies, linters, formatters, build tools, infrastructure, refactoring strategies, or optimizing existing systems.
---

# Engineering Pragmatism

## 1. Core Philosophy

Engineering decisions should prioritize measurable value rather than novelty, popularity, or personal attachment to technology.

Prefer:

- Simplicity over unnecessary abstraction.
- Minimal changes over unnecessary rewrites.
- Measurable performance over theoretical advantages.
- Compatibility over forced migration.
- Maintainability over fashionable architecture.
- Security and correctness over speed.
- Existing working solutions over speculative replacements.

Do not introduce a new technology simply because it is newer, trending, written in Rust, or recommended by an external developer.

## 2. Technology Selection

Evaluate every significant technology decision using:

1. Performance
2. Compatibility
3. Migration Cost
4. Maintainability
5. Security
6. Reliability
7. Developer Experience
8. Ecosystem Maturity
9. Dependency and Supply Chain Risk
10. Reversibility

Select the smallest solution that satisfies the actual requirements.

## 3. Minimal-change Migration

When replacing an existing tool:

- Understand the current implementation.
- Identify the specific problem being solved.
- Measure the current baseline when meaningful.
- Prefer drop-in replacements.
- Minimize changes to business logic.
- Preserve existing APIs and data models.
- Preserve security controls.
- Avoid unrelated refactoring.
- Maintain a rollback path.

If the current solution works and the proposed alternative offers no meaningful benefit, retain the current solution.

## 4. Modern Toolchains

Consider integrated, high-performance toolchains where appropriate.

Examples:

- Oxlint instead of or alongside ESLint.
- Oxfmt for consistent formatting.
- Vite and Rolldown for suitable frontend workloads.
- Vitest for JavaScript and TypeScript testing.
- uv for Python dependency management.
- Ruff for Python linting and formatting.

These are candidates, not mandatory choices.

Use each tool only when it provides measurable or operationally meaningful benefits.

Do not force an entire ecosystem migration simply to adopt one tool.

## 5. Proportional Evaluation

Match the depth of evaluation to the risk and scope of the change.

Low-risk tooling changes:

- Quick compatibility check.
- Representative benchmark.
- Existing regression tests.
- Small independent commit.

High-risk architecture changes:

- Isolated proof of concept.
- Security parity assessment.
- Deployment validation.
- Reproducible benchmarks.
- Architecture Decision Record.
- Explicit adoption decision.

Avoid turning simple tooling improvements into unnecessarily large research projects.

## 6. Security Invariants

Never improve performance by weakening:

- Authentication
- Authorization
- Tenant isolation
- Input validation
- CSRF protection
- Content Security Policy
- Secret management
- Data integrity
- Audit logging
- Privacy guarantees
- Supply chain security

Security-sensitive migrations require explicit regression verification.

If a security control cannot be preserved or replaced with an equivalent verified mechanism, stop the migration.

### Package Manager Security

Supply chain security applies to the package manager itself. When selecting a package manager:

- Prefer secure defaults and enforceable installation policies.
- Evaluate lifecycle script restrictions and dependency allowlists.
- Use reproducible lockfile-based installations.
- Consider minimum package release age with controlled emergency security-update exceptions.
- Evaluate registry trust, provenance and package integrity.
- Pin package-manager versions.
- Avoid unnecessary dependency updates and unreviewed installation scripts.
- Treat package-manager security as version-dependent.
- Benchmark installation performance on the user's actual filesystem.
- Consider hardlink, symlink, copy-mode and disk-allocation limitations.
- Prefer the smallest change that provides equivalent or stronger supply chain protection.

Do not assume that a faster package manager is automatically more secure.

Do not assume that a clean vulnerability audit proves the absence of malicious dependencies.

## 7. Performance Engineering

Measure the relevant metrics before making performance claims.

Possible metrics:

- Runtime latency
- CPU usage
- Memory usage
- Bundle size
- Build time
- Lint time
- Test duration
- Disk usage
- Dependency count
- Network transfer

Do not confuse developer tooling performance with end-user application performance.

Do not fabricate benchmark results.

## 8. Resource Awareness

Respect the user's:

- Available disk space.
- Compute resources.
- API and token budget.
- Development time.
- External service costs.
- Hardware limitations.

Avoid unnecessarily large temporary files, duplicated dependencies, repeated downloads, redundant builds, and excessive parallel agents.

Reuse existing verified artifacts where appropriate.

Follow the user's configured external-drive workspace policy.

## 9. Change Management

Keep changes small and reviewable.

Separate:

- Business logic changes.
- Security changes.
- Toolchain configuration.
- Formatting-only changes.
- Documentation changes.
- Generated artifacts.

Do not mix unrelated changes in the same commit.

Do not modify stable releases, production databases, or protected research artifacts without authorization.

## 10. Definition of Done

A change is complete when:

- The original requirement is satisfied.
- Relevant tests pass.
- Security controls remain intact.
- Benefits and trade-offs are understood.
- Unnecessary complexity has not been introduced.
- Documentation reflects reality.
- A reasonable rollback path exists.

Stop when sufficient evidence has been obtained.

Do not continue optimizing merely because further optimization is possible.