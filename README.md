# Agent Rules

Open, reusable engineering rules for AI coding agents, organized into nine theme repositories.

## Themes

| Theme | Repository | Scope |
| --- | --- | --- |
| core | `agent-rules-core` | Core engineering rules: architecture, repository boundaries, code style, function decomposition, versioning, configuration and rules maintenance. |
| testing | `agent-rules-testing` | Testing rules: test framework choices, isolated test environments, coverage and pre-release gates. |
| frontend | `agent-rules-frontend` | Frontend rules: styles, components, docs and examples, i18n, page structure, overlays, mobile, skeletons and state components. |
| security | `agent-rules-security` | Security rules: hardening baseline, signing, credentials and keys, privacy and data handling. |
| identity | `agent-rules-identity` | Identity rules: permissions, roles, auditing and application/account lifecycle. |
| release | `agent-rules-release` | Release rules: publishing, update delivery, rollback and operations. |
| desktop | `agent-rules-desktop` | Desktop shell rules: single instance, deep links, windows, notifications, auto-start and multi-monitor. |
| api | `agent-rules-api` | API rules: contract-first clients, OpenAPI generation and compatibility. |
| workspace | `agent-rules-workspace` | Workspace collaboration rules: batch operations and sub-agent concurrency. |

## Install

Mount the parent repository and its theme submodules recursively:

```bash
git submodule add git@github.com:UiloOrg/agent-rules.git docs/agents
git submodule update --init --recursive
```

Or mount only the themes a project needs:

```bash
git submodule add git@github.com:UiloOrg/agent-rules-core.git docs/agents/core
```

The rules builder reads every mounted Markdown rule by frontmatter `description` and generates the project's agent entry document. Keep project-specific or private differences in `docs/agents.custom/` (same file name and document ID as the public baseline) or in `docs/agents.project/`; do not fork the public rule files.

## Rules format

- Frontmatter uses only `name` (kebab-case) and `description` (what + when to use).
- Rule files should stay focused and below 25 KB.
- Public rules must not contain credentials, internal infrastructure, private quotas, or unreleased product parameters.

## License

Internal open-source rule set; see repository metadata for details.
