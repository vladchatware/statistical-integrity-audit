# statistical-integrity-audit

Use when fills diverge from backtest or a bug is found.

One of the individually installable skills in the [vladchatware Hermes skills collection](https://github.com/vladchatware/hermes-skills) — see the index repo for the full catalog.

## Install (Hermes Agent)

One command — no tap needed (auto-discovered via [skills.sh](https://skills.sh)):

```bash
hermes skills install vladchatware/statistical-integrity-audit/skills/statistical-integrity-audit
```

Installed files are security-scanned automatically. Requires [Hermes Agent](https://hermes-agent.nousresearch.com/docs).

<details>
<summary>Alternative: register as a tap first (adds this repo to <code>hermes skills search</code>)</summary>

```bash
hermes skills tap add vladchatware/statistical-integrity-audit
hermes skills install vladchatware/statistical-integrity-audit/skills/statistical-integrity-audit
```

Note: tap-based <em>search</em> can be slow on a fresh install (it enumerates the default
skill registries first); the direct-install command above is instant either way.
</details>
