Minimal local fix for agency-orchestrator Codex connector

Root cause
- upstream Codex connector builds `codex -q <prompt>`
- current codex-cli rejects `-q`
- long prompts degrade to `codex -q -` through CLIBase stdin fallback

Minimal fix
- switch prompt mode to `codex exec <prompt>`
- add explicit stdin mode `codex exec -`
- include `--skip-git-repo-check` so workflows can run outside trusted git repos
- include `--sandbox read-only` for safe non-interactive execution parity with successful local smoke tests

Local verification performed on this machine
- before patch: `ao run ... --provider codex-cli` failed with `unexpected argument '-q' found`
- intermediate patch using only `exec`: failed with `Not inside a trusted directory and --skip-git-repo-check was not specified`
- final patch using `exec --skip-git-repo-check --sandbox read-only`: succeeded

Successful smoke command after patch
- `cd /mnt/d/Users/11/agency-orchestrator-hub && ao run workflows/smoke/provider-smoke.yaml -i 'topic=CODEX_PROVIDER_OK_AFTER_PATCH2' --provider codex-cli --output ao-output-test/codex-fixed2`
