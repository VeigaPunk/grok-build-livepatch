# grok-build-livepatch

Hard-ban Grok Build general-purpose/explore, hard-kill workflows, hard-kill foreign CLI settings clones (Cursor/Claude/Codex). PATH product name: **grok-titanium**.

## Patches (applied in order)

| Patch | Effect |
|-------|--------|
| 0001-ban-generic-subagents.patch | GP/explore/plan hard-ban at spawn |
| 0002-kill-workflows.patch | resolve_workflows() always false |
| 0003-kill-foreign-cli-compat.patch | resolve_compat_config() all cells false |
| 0004-concurrency-64.patch | host concurrent cap 64; ignore remote 4-slot pin |
| 0005-no-explore-plan-ads.patch | do not advertise banned explore/GP as spawn types |
| 0007-kill-session-recap.patch | `/recap` + auto return-from-away off; remote cannot re-enable |
| 0006-xbgst-mailbox-tools.patch | tools wrap PATH gx-teams/xbgst-mailbox; JSONL still a log |

Native `.grok` / `.agents` discovery is unaffected.

## Install

```bash
git clone https://github.com/VeigaPunk/grok-build-livepatch.git
cd grok-build-livepatch
./scripts/check-and-patch.sh
# Manual patching is the default. Bare install-timer.sh refuses (command-only).
./scripts/install-timer.sh --link-bin        # ~/.grok/bin/grok + grok-titanium
# ./scripts/install-timer.sh --install-timer  # opt-in 6h cargo timer; do not use on a pinned 1.0.6 host
```

`--link-bin` lands **grok-titanium** on PATH (`~/.local/bin/grok-titanium` → livepatched ELF). Livepatch apply stays command-only unless you pass `--install-timer`.

Config: [docs/cli-config.toml](docs/cli-config.toml)

## License

MIT OR Apache-2.0
