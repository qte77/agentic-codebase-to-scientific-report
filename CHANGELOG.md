<!-- markdownlint-disable MD024 no-duplicate-heading -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`

## [Unreleased]

### Added

- Canonical `analysis.yaml` schema contract (`schema/analysis.schema.json`) with a
  TDD fixture suite and `make test`, enforcing the producer/consumer interface
  between the subagents (asset-path prefix, ISO dates, citation provenance enum).
- Agent-spec path-convention guard (`scripts/test/check-spec-paths.sh`) wired into
  `make test`.
- Apache-2.0 `LICENSE` and a Conventional Commits `.gitmessage` template.
- Documentation under `docs/` (architecture, user story, roadmap, how-tos).
- `CONTRIBUTING.md` with the Documentation Hierarchy authority map; `AGENT_LEARNINGS.md`
  and `AGENT_REQUESTS.md` (knowledge + escalation).
- CodeQL workflow analysing the GitHub Actions workflows, and issue templates.
- `docs/plans/` capturing plans for open tasks, referenced from the roadmap and issues.

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- `.github/dependabot.yml`: version updates once a month instead of once a week
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` link to it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- Pinned Makefile runtime tool versions (`repomix`, PlantUML by digest,
  `check-jsonschema`).
- Pinned GitHub Actions to release SHAs; reduced default `GITHUB_TOKEN` scope.
- `analyze` no longer double-loads the ingested context into the prompt.
- Reduced `CLAUDE.md` to a clean `@AGENTS.md` shim.
- `CLAUDE.md` is now a symlink to `AGENTS.md` (cross-tool agent-instructions standard) (#26).
- Restructured `AGENTS.md` into the agent governance + orchestration contract.
- Restructured `README.md` as an audience-segmented navigation hub, removing the
  duplicated execution/output sections (now owned by `docs/` and `AGENTS.md`).
- Consolidated Markdown linting to a single `.markdownlint.jsonc`, run recursively in
  CI so `make lint_md` matches CI.
- Restructured `README.md` to the qte77 README doc-structure canon:
  `## Purpose` → `## What` (rewritten as tight bullets),
  `## Quick start` → `## How`,
  `## Documentation` → `## Refs` (links only, repositioned after `## Why`);
  added a `## Why` section and a License/Version/CI badges row; moved
  `## Project structure` into `CONTRIBUTING.md` and dropped the
  `## Development` pointer section, now covered by CONTRIBUTING's own Quick
  commands table (#28).
- `make repo_ingest` keeps run-history logs and generated SBOMs out of the
  Repomix pack (`REPOMIX_IGNORE`, default `results/runs/**,docs/SBOM/**`) (#37).
- `analysis.yaml` contract `1.1`: the new required `graph_available` key flags
  reports built without the Graphify graph (#30).

### Removed

- `AGENT_REQUESTS.md`: escalation now goes through GitHub Issues, as the escalation
  table in qte77/qte77's `AGENTS.md` describes
- Empty CSL stubs (`apa.csl`, `chicago-author-date.csl`); CI actionlint step.
- `mkdocs.yaml` — MkDocs site dropped; `docs/` stays GitHub-rendered (#23).
- Unwired TODO agent specs (`.claude/agents/TODO/asset-processor.md`,
  `bibliography-curator.md`): repo-analyzer and section-synthesizer already write
  `results/assets/` and `references.bib`; the roadmap row is marked Dropped (#32).

### Fixed

- CodeQL workflow: `github/codeql-action` was pinned to a CodeQL bundle release tag
  (`codeql-bundle-v2.25.6`) instead of an action version; it is now pinned to `v4.39.3`
  (`33d7b85`), the same pin the other qte77 repos use.
- Stale Makefile target references in `scripts/writeup/README.md`.
- `make test` (and every recipe) fails when any command fails, not only the
  last one (`.SHELLFLAGS := -ec`), with a fail-closed regression guard (#35).
- `make repo_ingest` fails when the target clone is not on the `Branch:` named
  in `config/sources.md` instead of packing whatever is checked out (#36).
- The target-branch guard rejects a plain subdirectory of another clone instead
  of checking that clone's branch, which made `make test` fail on `main` CI.

### Security

- Adopted the internal baseline hardening: actions allowlist with
  `sha_pinning_required`, gitleaks secret scanning, secret-scanning push
  protection, and a signed-commit ruleset.
- CodeQL static analysis of the GitHub Actions workflows.
