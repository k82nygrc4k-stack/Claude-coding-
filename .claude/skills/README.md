# Vendored skills

Skills in this directory are copied from upstream projects, not authored here.
Claude Code auto-discovers any subdirectory containing a `SKILL.md`.

## ui-ux-pro-max

- **Upstream**: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Version**: 2.13.0
- **License**: MIT (see `ui-ux-pro-max/LICENSE.txt`)
- **Source path**: the upstream repo's `.claude/skills/ui-ux-pro-max/` (the same
  tree its Claude Code plugin ships).
- **Requires**: Python 3.x (standard library only — the scripts make no network
  calls and install nothing).

Local modifications, kept to the minimum needed for a project-level install:

- `SKILL.md`: the search-script path was rewritten from the plugin form
  (`"${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py"`) to the
  project-relative `.claude/skills/ui-ux-pro-max/scripts/search.py`, since
  `CLAUDE_PLUGIN_ROOT` is only set for plugin installs. The sentence introducing
  that path was reworded to match.
- `LICENSE.txt`: added (upstream ships it at its repo root, not inside the skill).

Everything else is byte-identical to upstream, and `.claude/skills/` is listed in
`.prettierignore` so `bun run format:check` leaves it that way.

### Smoke test

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "minimalism dark mode" --domain style -n 2
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "developer tool dashboard" --design-system
```

### Updating

Re-copy `.claude/skills/ui-ux-pro-max/` from a fresh checkout of the upstream repo
at the desired tag, then re-apply the two modifications above.

### Note on `scripts/tests/`

Those are upstream's own maintainer tests, shipped as part of the skill.
`python3 -m unittest discover -s scripts/tests` (run from the skill directory)
passes 130 of 132; `test_catalog_refresh` and `test_relevance_evaluator` fail to
import because they look for `scripts/refresh-google-fonts.py` and
`scripts/evaluate-relevance.py`, which exist only in the upstream repo root and
are not part of any skill install. They are not run by `bun test`.

## 21st.dev skills (`21st-ai`, `21st-cli-use`, `21st-design-sync`, `21st-registry`)

- **Upstream**: https://github.com/21st-dev/claude-code-plugin
- **Version**: 0.4.0
- **License**: Apache-2.0 (see `21st-LICENSE.txt`)
- **Source path**: the upstream repo's `plugins/21st/skills/`.
- **Requires**: `npx @21st-dev/cli` at runtime, and `API_KEY_21ST` in the
  environment (get a key at https://21st.dev/settings/api-keys).

Copied verbatim — no local modifications. These four `SKILL.md` files are
self-contained (they shell out to the `21st` CLI and reference no plugin-only
paths), so they work unchanged as project skills.

The same upstream plugin also registers the `21st` MCP server. Since `/plugin`
is unavailable in this environment, that half lives in the repo root `.mcp.json`
instead — see below. Together the two replicate what
`/plugin install 21st@21st` would have installed.

## The `21st` MCP server (`/.mcp.json`)

Written by `claude mcp add --transport http 21st https://21st.dev/api/mcp
--header 'x-api-key: ${API_KEY_21ST}' --scope project`, and byte-identical to
the upstream plugin's own `plugins/21st/.mcp.json`.

The key is **not** committed: `${API_KEY_21ST}` is expanded by Claude Code at
connect time from the environment. Export it in the shell that launches Claude
Code, then approve the project server (Claude Code prompts on first use in a new
project, or check `/mcp`).

```bash
export API_KEY_21ST="sk_..."
```

Metadata search is free on 21st.dev; component code, generation, and writes are
metered against the key.
