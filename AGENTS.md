# AGENTS.md

Two Bash scripts (`bin/opencode-instance`, `bin/opencode-secrets`) that run and
manage isolated opencode instances. No build, no tests, no CI, no package
manifest. `README.md` is the detailed reference; this file is only the context
an agent would otherwise get wrong.

## Core model (don't break this)

- This repo is the **generic tool**, one per machine. A specific instance lives
  in its own separate repo (a *config dir*) passed via `--config`. **Never
  hardcode anything instance-specific** (names, ports, paths, secrets) into
  these scripts — everything is derived from the `--config` path and that dir's
  `instance.conf`.
- The scripts resolve their own location through symlinks (`BIN_DIR`/`TOOL_DIR`
  in `opencode-instance`). Preserve that; it's what lets `~/.local/bin`
  symlinks keep working after the repo moves.
- The install-generated wrapper at `~/.local/bin/<WRAPPER_NAME>` is a build
  artifact that bakes in absolute paths. To change launch behaviour, edit the
  script or the instance's `instance.conf`, then re-run `install` (= `update`).
  Don't hand-edit the wrapper.

## Isolation mechanics (the two real gotchas)

- Isolation is done purely by overriding `XDG_*` env vars (see `cmd_run`), so an
  instance never touches `~/.config/opencode` or another instance.
- XDG alone isn't enough: opencode's background server picks one port per
  *release channel* (49374 for `latest`), so every instance collides. `install`
  pins each instance's `SERVICE_PORT` via `opencode service set port`. If you
  touch port logic, keep per-instance ports unique.

## Secrets

- `secrets.sops.env` is SOPS+age: names in clear, values encrypted, committed.
  The age **private** key lives in the macOS login Keychain (service
  `KEYCHAIN_SERVICE`), never in the repo. `opencode-secrets` only loads that key
  and shells out to `sops`.
- New env vars are injected **only at launch**; opencode hot-reloads config but
  not the environment. Relaunch the wrapper after adding a var/secret.
- Version coupling: `age` ≥ 1.3 emits post-quantum keys that need `sops` ≥ 3.12
  to read. Upgrade both together.

## Subtleties already encoded in the scripts (keep when editing)

- `sops exec-env` runs its command as a single `sh -c` string (no argv form as
  of sops 3.13.x) — args are quoted with `printf %q`.
- `sops encrypt` for the empty secrets file uses `--filename-override` so
  `.sops.yaml` creation rules match (stdin path matches nothing otherwise).
- `age-keygen -o` refuses to overwrite, so the keypair is captured from stdout
  in memory rather than written to a temp file.
- Keychain writes use `-T /usr/bin/security -U` to grant promptless reads.

## Verifying changes

There's no test suite. These are macOS-only Bash scripts using `security`,
`sops`, and `age`. Validate edits with `shellcheck bin/*` and `bash -n bin/*`,
plus a manual `init` → `install` → launch against a throwaway `--config` dir.
