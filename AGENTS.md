# SlopGuard — Agent Guide

SlopGuard (formerly EntropyGuard) is an IntelliJ IDEA plugin that detects
quality issues in AI-generated code: security vulnerabilities, duplication,
structural decay, and corrupted/non-code content. It ships detection rules
across complexity, duplication, performance, security, and corruption
categories, plus Tree-sitter fuzzy matching for Java/Kotlin/Scala.

## Project layout

- `src/main/kotlin/com/aicodequalityrisk/` — plugin source
  - `analysis/` — detection engine (JavaParser AST, Tree-sitter, entropy scoring)
  - `pipeline/` — orchestration (`AnalysisOrchestrator`, `LatestOnlyRunner`)
  - `plugin/` — IntelliJ UI/actions/services, state, capture, MCP server
- `src/test/kotlin/` — JUnit 4/5 tests, one per detector/feature
- `examples/` — sample inputs (Java, Kotlin, Scala) used by tests/demos
- `docs/` — design docs, experiments, scanner blind spots, roadmap
- `APPROACH.md`, `TASKS.md` — methodology notes and task tracking

## Tech stack

- Kotlin 2.3.0 (JVM target 17), IntelliJ Platform plugin (`org.jetbrains.intellij.platform` 2.13.1)
- IntelliJ IDEA 2024.2 (`create("IC", "2024.2")`)
- JavaParser 3.25.8, Tree-sitter (bonede) for Java/Kotlin/Scala
- kotlinx-serialization, snakeyaml, MCP Kotlin SDK
- Build: Gradle 8.5 via `mise` (see `mise.toml`); a `pom.xml` also exists

## Build & verify

```bash
mise run test        # unit tests (gradle test)
mise run build       # compile + test (gradle build)
mise run check       # build + test + lint
mise run build-plugin # plugin distribution zip
mise run run-ide     # run plugin in IDE
mise run debug-ide   # dev mode with license bypass
```

Equivalent raw Gradle: `./gradlew test`, `./gradlew build`, `./gradlew runIde`.

**Verification before finishing a task:** run `mise run test` at minimum;
run `mise run build` for anything touching the plugin lifecycle or public APIs.

## Conventions

- Follow existing package structure under `com.aicodequalityrisk`; new detectors
  live in `analysis/` and get a matching test in `src/test/kotlin/.../analysis/`.
- Tests use JUnit 4 + vintage engine; fixture-heavy detector tests live beside
  their detector's package.
- Keep changes scoped; `docs/scanner_blind_spots.md` documents known detection
  gaps — check it before "fixing" a detector that intentionally skips a case.
- Results are written to `.aicodequalityrisk/latest-scan.json` — don't commit it.

## Referenced agent skills

This repo's agent workflow is guided by skills in
[adrianmikula/AgentSkills](https://github.com/adrianmikula/AgentSkills).
Each skill's `SKILL.md` is the authoritative spec — fetch it before applying:

| Skill | Path | When to apply |
|-------|------|---------------|
| agent-orchestrator | [`agent-orchestrator/Skill.md`](https://github.com/adrianmikula/AgentSkills/tree/main/agent-orchestrator) | Multi-issue, multi-agent work coordinated through GitHub issues/branches/worktrees/PRs with human review gates and Slack updates. Asynchronous subagents, dedup, resource limits, PR-health and PR-review polling. |
| upstream-reference | [`upstream-reference/Skill.md`](https://github.com/adrianmikula/AgentSkills/tree/main/upstream-reference) | Before designing or auditing critical logic flows (state machines, scoring pipelines, retries, idempotency, webhook/sync semantics). Find mature upstream implementations, mirror their documented invariants, and derive test scenarios from them. Has a verify mode for auditing existing code against an upstream contract. |
| optimise-agentic-coding | [`optimise-agentic-coding/Skill.md`](https://github.com/adrianmikula/AgentSkills/tree/main/optimise-agentic-coding) | Improving this repo's agent-readiness: fast lint/test loops, `COMMANDS.md` catalogue with a "Do NOT use" section, `docs/COMMON_ISSUES.md`, MCP/agent config files, structured `docs/decisions/` and `docs/standards/`. Stack resource: `resources/stack-java.md`. |

### Working rules distilled from those skills

- **GitHub-centric flow**: issues define tasks; work happens on branches or
  `.worktrees/<slug>` (add `.worktrees/` to `.git/info/exclude`, never share
  the main checkout); PRs are the human review gate — never self-merge.
- **Upstream alignment**: for non-trivial detection/scoring/pipeline changes,
  check for a proven upstream contract first (e.g., established static-analysis
  or code-similarity algorithms) and mirror its invariants rather than
  inventing semantics. Record the upstream consulted in the PR description.
- **Fast feedback**: prefer `mise run test` over full builds in the edit loop;
  reserve `mise run build`/`check` for pre-PR validation.
- **Subagent discipline**: when spawning subagents, embed full context in the
  prompt (issue body, constraints, known-broken verification steps) and require
  a uniform report: branch, PR URL, files changed, verification results.
- **No destructive commands**: never force-push, rebase shared branches, or
  delete branches/worktrees with unpushed commits without explicit human
  approval.
