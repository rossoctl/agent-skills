# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The complete Claude Code skills suite from `rossoctl/rossoctl` (104 skills): `auth`, `ci`, `cve`, `design`, `docs`, `genai`, `git`, `github`, `helm`, `istio`, `k8s`, `kind`, `local`, `meta`, `onboard`, `openshift`, `orchestrate`, `playwright-demo`, `rca`, `release`, `repo`, `rossoctl`, `sandbox`, `session`, `skills`, `tdd`, `test`, `testing`, plus `graph-loop` and `playwright-research`. Registered as 29 new plugins grouped by namespace.
- Skill names converted from colon (`tdd:kind`) to hyphen (`tdd-kind`) form, so the tree checks out on Windows and WSL.
- `session-analytics.py` and `tdd-debug-diagram.py` moved from `rossoctl/rossoctl`'s `.claude/scripts/` into `skills/session/scripts/` and `skills/tdd/scripts/`; skill invocations now use `${CLAUDE_PLUGIN_ROOT}`.
- `github-pr-review`: claims check (§3.11) and opportunistic head-vs-base
  behavioral probes (§3.12). Findings require a concrete case, probes run only
  with tooling already present (never installed mid-review), and the review
  summary carries a `Not checked:` list naming what was skipped and why.
- `github-pr-review`: re-review mode (§1.7, §4.5). One review per head SHA;
  re-reviews check earlier findings first, look for new issues only in the
  increment, cap findings on unchanged code at nit, and stop once clean. The
  §3.5a supply-chain must-fix is raised once per file version. Reviews have
  length caps and no greetings or personas.
- `github-pr-review`: resolved review threads are closed and not raised
  again. An `ai-review-final` label limits the round to a status check of
  earlier findings. Docs-only PRs get a light review (links, checkable facts,
  obvious errors) without the §3.11 audit or §3.12 probes.

### Changed

- `tests/test-marketplace.sh` now asserts 32 plugins with unique names instead of the previous fixed list of three.
- `skills/README.md` (the workflow-diagram hub) moved from `rossoctl/rossoctl` and retargeted to the hyphenated names.
- Installation documentation directs RepoMan users to `rossoctl-repoman` and
  describes migrating existing installs without deleting `~/.repoman/` state.
- `github-pr-review` remains available here as a standalone plugin. HyperShift
  and BYO Cortex skills are unaffected.

### Removed

- RepoMan-specific skills and plugin entries: `repoman`, link-health scanner
  and fixer, dep-bump scanner and fixer, automation-health dashboard, GitHub
  weekly report, and repo-sync. These are maintained in
  [rossoctl/repoman](https://github.com/rossoctl/repoman) instead, avoiding
  duplication and staleness.
- The old bundled RepoMan engine, provenance stamp, and engine-vendoring script
  and test. Engine distribution and vendoring now belong to `rossoctl/repoman`.

## [0.1.0] - 2026-10-23

First tagged release of RepoMan, distributed through the `rossoctl-agent-skills`
marketplace.

RepoMan runs automated maintenance **programs** across a set of GitHub repos you
enroll once, handling the capability checks and output wiring for you. `/repoman` is
a single intent-dispatching entrypoint that infers whether you are setting up,
enabling a program, or running one.

### Added

- **Self-contained `repoman` plugin.** One install bundles the `/repoman` entrypoint,
  every program skill, and the engine scripts, so you install once and enable more
  programs on the fly. The engine is vendored into the plugin and resolved at runtime
  via `${CLAUDE_PLUGIN_ROOT}` — no separate automation checkout is required.
- **Six programs** ship ready to enable: `link-health` (scanner + fixer),
  `dep-bump` (scanner + fixer), `pr-review`, `repo-sync`, `automation-health`, and
  `weekly-report`.
- **Standalone program plugins** remain installable on their own, for using a single
  program (for example a one-off PR review) without the full RepoMan bundle.
- **Provenance stamp** (`_vendor.json`) records the exact `rossoctl/automation` commit
  the bundled engine was vendored from, so a shipped bundle is traceable to its source.

### Changed

- `marketplace.json` version reconciled to `0.1.0`.
- All skills now declare `bash` 3.2+ and run on the macOS system default.

### Notes

- Engine development lives in `rossoctl/automation`; engine fixes reach every RepoMan
  user through a single `repoman` plugin update.

### Contributors

Gloire Rubambiza, Aleksander Slominski, Mariusz Sabath, Jim Cadden.

[0.1.0]: https://github.com/rossoctl/agent-skills/releases/tag/v0.1.0
