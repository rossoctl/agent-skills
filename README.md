# rossoctl Agent Skills

Agent Skills for GitHub PR review, local agent hosting, HyperShift cluster lifecycle
management, and the full rossoctl platform workflow suite. Each skill teaches an AI agent how to perform a specific
task using shell scripts and structured instructions.

Built to the [Agent Skills specification](https://agentskills.io/specification).

## Skills

The marketplace publishes **33 plugins**. Each plugin groups one skill family; install a family with `/plugin install <name>@rossoctl-agent-skills`.

| Plugin | Description |
|-------|-------------|
| [docs-plain-english](skills/docs-plain-english/) | Write and rewrite prose in ASD-STE100 Simplified Technical English; removes "Claudish" vocabulary — docs, decks, PDFs, blogs, PRs, chat, docstrings (1 skill) |
| [github-pr-review](skills/github-pr-review/) | Automated PR review — conventions, security, CI status, inline comments (1 skill) |
| [byo-rossoctl-cortex](skills/byo-rossoctl-cortex/) | Bring up a local rossoctl cortex (AuthBridge plugin pipeline) to host an agent, with per-agent LiteLLM budget tracking (1 skill) |
| [hypershift](skills/hypershift/) | Full HyperShift (hosted OpenShift on AWS) cluster lifecycle: setup, preflight, quotas, create/destroy, debug, and TTL-based cleanup (7 skills) |
| [auth](skills/auth/) | Authentication and authorization patterns for Rossoctl services (4 skills) |
| [ci](skills/ci/) | CI pipeline monitoring, status checks, and PR validation workflows (3 skills) |
| [cve](skills/cve/) | CVE awareness — scan dependencies and code for vulnerabilities, audit docs for CVE leaks, plan responsible disclosure, block public leaks (3 skills) |
| [design](skills/design/) | Architectural design workflows - research, propose, review, iterate (2 skills) |
| [docs](skills/docs-review/) | AI-assisted documentation review for Rossoctl PRs — structure, accuracy, links, conciseness (1 skill) |
| [genai](skills/genai/) | GenAI observability and instrumentation patterns (2 skills) |
| [git](skills/git/) | Git operations including worktrees, branching, and repository management (5 skills) |
| [github](skills/github/) | GitHub repository analysis - weekly reports, issue triage, PR health, CI trends (8 skills) |
| [graph-loop](skills/graph-loop/) | TDD iteration loop across 4 environments (local Kind, custom HyperShift, CI Kind, CI HyperShift) with test matrix tracking and log analysis (1 skill) |
| [helm](skills/helm/) | Helm chart development and debugging for Rossoctl (2 skills) |
| [istio](skills/istio/) | Istio service mesh patterns for Rossoctl (3 skills) |
| [k8s](skills/k8s/) | Kubernetes debugging and troubleshooting skills. Debug pods, check logs, verify platform health. (5 skills) |
| [kind](skills/kind/) | Manage Kind (Kubernetes in Docker) clusters for local Rossoctl development and testing. (2 skills) |
| [local](skills/local/) | Local development and testing workflows for Rossoctl. Full test suites for Kind and HyperShift. (3 skills) |
| [meta](skills/meta/) | Skills for improving and maintaining skills (2 skills) |
| [onboard](skills/onboard/) | Connect an orchestrated repo to rossoctl/rossoctl as the hub - clone, configure, apply standards (3 skills) |
| [openshift](skills/openshift/) | OpenShift-specific operations including routes, operators, and platform features (4 skills) |
| [orchestrate](skills/orchestrate/) | Enhance any repository with CI, tests, skills, and security through phased PRs - self-replicating (9 skills) |
| [playwright-demo](skills/playwright-demo/) | Record narrated demo videos of the Rossoctl platform using Playwright and OpenAI TTS (3 skills) |
| [rca](skills/rca/) | Root cause analysis workflows - systematic investigation of failures (4 skills) |
| [release](skills/release/) | Full release lifecycle for Rossoctl — alpha, RC iteration loop, GA, and patch releases with multi-repo coordination (1 skill) |
| [repo](skills/repo/) | Repository-specific conventions for PRs and issues (3 skills) |
| [rossoctl](skills/rossoctl/) | Deploy and manage Rossoctl platform, operator, agents, and tools on Kubernetes. (6 skills) |
| [sandbox](skills/sandbox-teleport/) | Delegate tasks to a remote Claude Code or Hermes agent in an isolated Rossoctl OpenShell sandbox, with LLM access via LiteLLM (1 skill) |
| [session](skills/session/) | Claude Code session analytics - post stats to PRs/issues, extract to CSV (5 skills) |
| [skills](skills/skills/) | Skill management - create, validate, and improve Claude Code skills (5 skills) |
| [tdd](skills/tdd/) | Test-driven development workflows for Rossoctl - CI, HyperShift, and Kind (5 skills) |
| [test](skills/test/) | Test writing, reviewing, and running for Rossoctl - smart router for test workflows (8 skills) |
| [testing](skills/testing-kubectl-debugging/) | Common kubectl commands for debugging Rossoctl components (1 skill) |

## Installation

### Claude Code (plugin marketplace)

```
/plugin marketplace add rossoctl/agent-skills
/plugin install <plugin-name>@rossoctl-agent-skills
```

Core plugins: `github-pr-review`, `byo-rossoctl-cortex`, `hypershift`. The remaining 29 plugins hold the workflow suite moved from the `rossoctl/rossoctl` repository (`tdd`, `rca`, `ci`, `k8s`, `github`, `git`, `session`, `skills`, `test`, `release`, and more — see the table above). Skill names use hyphens (`tdd-kind`), not colons.
For a standalone PR review:

```
/plugin install github-pr-review@rossoctl-agent-skills
```

### RepoMan Migration

RepoMan-specific skills now live in [rossoctl/repoman](https://github.com/rossoctl/repoman)
to avoid duplicate, stale copies here. This includes `repoman`,
`link-health-scanner`, `link-health-fixer`, `dep-bump-scanner`, `dep-bump-fixer`,
`automation-health-dashboard`, `github-weekly-report`, and `repo-sync`, along
with the bundled engine and its vendoring tooling.

`github-pr-review` is the only RepoMan-related skill retained here, available
standalone without the RepoMan bundle.

Install RepoMan from its own marketplace:

```
/plugin marketplace add rossoctl/repoman
/plugin install repoman@rossoctl-repoman
```

If you previously installed a migrated plugin from `rossoctl-agent-skills`,
uninstall that old copy to avoid loading both versions. For the full bundle:

```
/plugin uninstall repoman@rossoctl-agent-skills
```

For individual plugins, replace `repoman` with the old plugin name:
`link-health`, `dep-bump`, `automation-health`, `github-weekly-report`, or
`repo-sync`. These plugins are also available from `rossoctl-repoman`.
Existing `~/.repoman/` configuration and enrolled repos stay in place; do not
delete them when switching marketplaces. Manually installed users should remove
the migrated directories from their local skill installation and use the copies
in `rossoctl/repoman`.

### Updating

To pick up new changes after they land upstream, refresh the marketplace and
update any installed plugins (a Claude Code restart applies plugin updates):

```
/plugin marketplace update rossoctl-agent-skills
/plugin update <plugin-name>@rossoctl-agent-skills
```

RepoMan users should update its separate marketplace and plugin:

```
/plugin marketplace update rossoctl-repoman
/plugin update repoman@rossoctl-repoman
```

### Manual

Copy the desired skill directory into your project's `.claude/skills/` directory:

```bash
cp -r skills/github-pr-review /path/to/project/.claude/skills/
```

## Prerequisites

All skills in this repo require:

- `bash` 3.2+ — every skill runs on the macOS system default; no bash-4 features
  are used.
- `gh` (GitHub CLI, authenticated)
- `jq`

Individual skills may have additional requirements documented in their `SKILL.md`.

## License

Apache-2.0. See [LICENSE](LICENSE).
