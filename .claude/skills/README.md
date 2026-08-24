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
