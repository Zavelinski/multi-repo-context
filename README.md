# multi-repo-context

Work across several repos at once without the agent losing track of which is which. Builds a small **scope manifest** (repos, roles, boundaries, relationships) the agent keeps in view, and uses the `recall` MCP for durable cross-repo memory.

## Why

Multi-repo / multi-system work is awkward and usually hand-orchestrated: the agent forgets which repo owns what, edits the wrong one, or loses the service-to-client relationship. An explicit, cheap scope manifest plus durable memory fixes the orientation problem instead of re-discovering the topology every session.

## What you get

`/multi-repo-context` (skill): a scope manifest template (repos + roles + relationships + boundaries + which repos this task may touch vs read-only), rules to keep it lean, and how to persist it via recall so the next session reuses it.

Skill-only, no per-session cost.

## Install (Claude Code, local directory marketplace)

```jsonc
"extraKnownMarketplaces": {
  "multi-repo-context": { "source": { "source": "directory", "path": "C:\\Users\\<you>\\multi-repo-context" } }
},
"enabledPlugins": { "multi-repo-context@multi-repo-context": true }
```

Or after publishing: `"source": { "source": "github", "repo": "<you>/multi-repo-context" }`.

## Usage

Run `/multi-repo-context` (or "set up multi-repo scope") when a task spans more than one repo. Pairs with `recall` (cross-repo memory) and `context-warden` (keep the manifest lean).

## Limits

A discipline + manifest, not a build-system integration. It keeps the agent oriented; it does not auto-discover relationships (you state them once, recall reuses them).

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
