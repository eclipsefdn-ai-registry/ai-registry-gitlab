# AI Registry — GitLab (Inferred)

> **Inferred vendor repository.** This repo is maintained by the [AI Registry](https://github.com/eclipsefdn-ai-registry/ai-registry-core) project, not by GitLab. It pre-seeds the registry with Agent Skills published by GitLab at [gitlab.com/gitlab-org/ai/skills](https://gitlab.com/gitlab-org/ai/skills), plus an approval for GitLab's own official MCP server, which is already listed in the official MCP registry.
>
> _This entry is based solely on information published through GitLab's official public channels. GitLab has not endorsed, approved or validated this listing, and is not necessarily participating in the AI Registry._

## What this repo contains

**Agent Skills**

- All skills under `skills/*` in [gitlab-org/ai/skills](https://gitlab.com/gitlab-org/ai/skills) — a repo owned directly by GitLab's own `gitlab-org` group on GitLab.com (the same group that owns the main `gitlab-org/gitlab` product repo), MIT-licensed, and actively maintained (37 stars, 14 forks at the time of writing). It bundles first-party skills for `glab`-based GitLab workflows (MR review, MR descriptions, pipeline babysitting, GLQL queries), plus general agent-tooling skills (commit messages, handoff, skill authoring). At least one skill (`mr-review`) carries an explicit `metadata.author: gitlab` in its `SKILL.md` frontmatter; the rest rely on direct org ownership of the whole repo as their first-party signal. The approval is an explicit list of 56 of the repo's 74 skills, not a `skills/*` glob: the catalog grew by 20 skills in one week (2026-10-09 to 2026-10-20), and a glob published them all unread. Six are left out as GitLab-internal: `gitlab-psql` and `gitlab-clickhouse` (GitLab's own GDK development databases), `postgresai` (GitLab's database-review tooling, maintained in `gitlab-org/gitlab`), `prep-start` (GitLab's internal Platform Readiness Enablement Process), `mr-label` (GitLab's internal MR label taxonomy, sourced from `internal.gitlab.com`), and `gitlab-rails-fix` (a workflow for fixing bugs in a `gitlab-org/gitlab` checkout). Ten skills added between 2026-10-21 and 2026-10-29 are also left out as GitLab-internal: `gitlab-backport`, `gitlab-data-retention-policy`, `gitlab-docs-change`, `gitlab-docs-preview`, `gitlab-docs-review`, `gitlab-ff-rollout-monitoring`, `gitlab-imoc`, `gitlab-noisy-neighbor-audit`, `gitlab-sentry-cli` (GitLab.com operations and the `gitlab-org/gitlab` release and docs processes), and `gitlab-org-contribution` (a guide for contributing to GitLab's own projects that calls itself an independent community guide, not official GitLab guidance). `gitlab-frontend-conventions`, added in November 2026, is also left out: it is one maintainer's review preferences for the `gitlab-org/gitlab` frontend, and says it is not official GitLab conventions. `gitlab-monitoring-dashboards`, added in December 2026, is also left out: it builds Grafana and Kibana dashboards on GitLab.com's own production monitoring (`dashboards.gitlab.net`, `log.gprd.gitlab.net`). New skills are added after review rather than automatically.

**MCP Server**

- **GitLab MCP Server** (`com.gitlab/mcp`) — GitLab's own MCP server, already listed as `status: active` in the official [MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=gitlab) under the name `com.gitlab/mcp`, with its `repository` field pointing to `gitlab.com/gitlab-org/gitlab` (source: `gitlab`). Because it's registry-listed, this approval only needs `serverId` and `date` — name, description, and version are enriched automatically from the registry during consolidation. It also supplies a generic `config` (`type: streamable-http`, `url: https://gitlab.com/api/v4/mcp`) taken from GitLab's own [MCP server docs](https://docs.gitlab.com/user/model_context_protocol/mcp_server/), which describe this as the manual/generic client setup; authentication happens via OAuth 2.0 Dynamic Client Registration, so no client ID/secret is needed in the config. Available on GitLab Free, Premium and Ultimate since GitLab 19.2, and generally available.

**Agent Plugins**

Plugin approvals for three [agent-plugins.org](https://agent-plugins.org)-conformant plugins in [gitlab-org/ai/gitlab-duo-plugins](https://gitlab.com/gitlab-org/ai/gitlab-duo-plugins) (`create-issue`, `mr-review`, `stack-changes`), and one for the GitLab Duo Setup plugin at the root of [gitlab-org/developer-relations/gitlab-duo-setup-plugin](https://gitlab.com/gitlab-org/developer-relations/gitlab-duo-setup-plugin), whose root `plugin.json` declares the Agent Plugins 1.0.0 schema and names GitLab as author. The `gitlab-org/ai/skills` repo also ships `.claude-plugin/plugins/*/plugin.json` manifests, but these are Claude Code's own plugin-marketplace format pointing back at the shared root `skills/` folder, not agent-plugins.org plugins, and are not approved.

**A2A Agents**

No A2A agent approval is included: no published `agent_card.json` conforming to the Agent2Agent protocol was found for a GitLab-maintained agent.

## Documentation

See the [Vendor Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#vendor-guide) in the central repository for how vendor repos work, how to add approvals, and how validation runs.
