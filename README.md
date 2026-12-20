# opencode-multi-instances

A small tool to create and manage **isolated [opencode](https://opencode.ai)
instances**. Each instance runs with its own config, sessions, cache and auth,
fully separate from the default `~/.config/opencode` and from every other
instance — with per-instance plaintext variables and encrypted secrets.

This repository is the **tool** (generic, one per machine). The configuration of
a specific instance lives in its own repository — a *config directory* — and is
passed in with `--config`. The tool never hardcodes anything about any instance.

## How isolation works

opencode resolves its directories from the standard XDG environment variables.
The launcher overrides them so an instance never touches the default locations:

| Variable          | Points to                                   | Tracked in git? |
| ----------------- | ------------------------------------------- | --------------- |
| `XDG_CONFIG_HOME` | the config dir itself                       | yes (config)    |
| `XDG_DATA_HOME`   | `$INSTANCE_HOME/data` (sessions, DB, repos) | no              |
| `XDG_CACHE_HOME`  | `$INSTANCE_HOME/cache`                       | no              |
| `XDG_STATE_HOME`  | `$INSTANCE_HOME/state`                       | no              |

`INSTANCE_HOME` (default `~/.local/share/opencode-instances/<name>`) holds all
mutable runtime state, outside the config repo, so git only ever tracks config.

XDG dirs alone are not enough: opencode's background server picks its port from
the *release channel* (49374 for `latest`), so every instance would try to bind
the same one and all but the first fail with *"Managed service port … already
in use"*. `install` therefore pins each instance to its own `SERVICE_PORT` via
`opencode service set port`, stored in `<config-dir>/opencode/service.json`
(git-ignored). Instances on the same port still collide — keep them distinct.

## The config directory

An instance *is* a config directory. Everything the tool needs is derived from
its path:

```
<config-dir>/                 # = XDG_CONFIG_HOME at runtime
  instance.conf               # single source of truth (name, paths, proxy, keychain)
  instance.conf.local         # optional machine-local overrides (git-ignored)
  vars.env                    # PLAINTEXT env vars, committed, injected at launch
  secrets.sops.env            # SOPS-encrypted secrets (committed; values encrypted)
  .sops.yaml                  # age public recipient for secrets.sops.env
  opencode/                   # = XDG_CONFIG_HOME/opencode — opencode's own config
    opencode.json
    agents/ commands/ skills/ …
```

opencode only ever reads `<config-dir>/opencode/`; the other files sit next to it
and are invisible to opencode.

### Two kinds of environment variables

Both are injected into opencode at launch and referenced the same way from
`opencode/opencode.json` as `{env:NAME}`:

| File              | Content                     | Committed | For           |
| ----------------- | --------------------------- | --------- | ------------- |
| `vars.env`        | `NAME=value` plaintext      | yes       | non-secrets   |
| `secrets.sops.env`| SOPS+age, values encrypted  | yes       | tokens        |

Secrets are injected **after** `vars.env`, so a secret overrides a plaintext var
of the same name.

## Install the tool on PATH

The tool lives in `bin/` here, which is **not** on your `PATH`, so bare
`opencode-instance` won't resolve. Symlink the two commands into `~/.local/bin`
once (adjust the source path to wherever you cloned this repo):

```sh
ln -sf "$PWD/bin/opencode-instance" ~/.local/bin/opencode-instance
ln -sf "$PWD/bin/opencode-secrets"  ~/.local/bin/opencode-secrets
```

Both scripts resolve their own location through the symlink, so this keeps
working after the repo moves. Make sure `~/.local/bin` is on your `PATH`:

```sh
case ":$PATH:" in *":$HOME/.local/bin:"*) ;; *)
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc ;; esac
```

If you'd rather not symlink, call the commands by their full path
(`/path/to/opencode-multi-instances/bin/opencode-instance …`); the examples
below assume they're on `PATH`.

## Commands

```sh
opencode-instance init      [--config <dir>]            # create a new config dir (interactive)
opencode-instance install   --config <dir>             # runtime dirs + ~/.local/bin wrapper
opencode-instance update    --config <dir>             # alias of install (idempotent)
opencode-instance uninstall --config <dir> [--purge]   # remove wrapper (--purge: runtime too)
opencode-instance run       --config <dir> -- <args…>  # launch isolated (what the wrapper calls)
```

### Create an instance

```sh
opencode-instance init --config ~/path/to/myinstance/config
```

`init` asks for each setting (with a sensible default in brackets — press Enter
to accept):

| Prompt             | Default                                             |
| ------------------ | --------------------------------------------------- |
| `INSTANCE_NAME`    | — (required)                                        |
| `WRAPPER_NAME`     | `<INSTANCE_NAME>-opencode`                           |
| `OPENCODE_BIN`     | output of `which opencode`                           |
| `PROXY_URL`        | *(empty = no proxy)*                                 |
| `PROXY_NO_PROXY`   | `localhost,127.0.0.1`                                |
| `INSTANCE_HOME`    | `~/.local/share/opencode-instances/<INSTANCE_NAME>` |
| `SERVICE_PORT`     | derived from `INSTANCE_NAME` (50000–59999)           |
| `KEYCHAIN_SERVICE` | `<INSTANCE_NAME>-opencode-age-key`                   |

It then scaffolds the config dir, **generates an age keypair if none exists**
(private key stored in the login Keychain, public recipient written to
`.sops.yaml`), and creates an empty encrypted `secrets.sops.env`.

### Install / run

```sh
opencode-instance install --config ~/path/to/myinstance/config
```

This creates the runtime directories, pins the instance's background server to
`SERVICE_PORT`, and installs a thin wrapper at `~/.local/bin/<WRAPPER_NAME>`
that bakes in both paths (this tool + the config dir) and just execs
`opencode-instance run`. Then, from any project directory:

```sh
<WRAPPER_NAME>          # e.g. personal-opencode, work-opencode
```

To change launch behaviour, edit this tool or the instance's `instance.conf`,
then re-run `install` (a.k.a. `update`) — don't edit the generated wrapper.

## Secrets

Secrets live **encrypted and committed** in `secrets.sops.env` using
[SOPS](https://github.com/getsops/sops) + [age](https://github.com/FiloSottile/age).
Variable **names are in clear** (diffs nicely), **values are encrypted**. The age
**private** key never lives in the repo — it sits in the macOS login Keychain
(service `KEYCHAIN_SERVICE`) and is read promptlessly via the `/usr/bin/security`
ACL. At launch, secrets are decrypted straight into opencode's environment with
`sops exec-env`; plaintext never touches disk.

### Working with the secrets file (short commands)

Run these from the config dir (or pass `--config <dir>`). `opencode-secrets` just
loads the age key from the Keychain and calls `sops` for you:

```sh
opencode-secrets names                 # list variable names (no values)
opencode-secrets show                  # decrypt all: NAME=value
opencode-secrets get  MY_TOKEN         # print one value
opencode-secrets set  MY_TOKEN  s3cr3t # add or replace a value
opencode-secrets unset MY_TOKEN        # remove a value
opencode-secrets edit                  # open decrypted in $EDITOR (re-encrypts on save)
```

Equivalent raw `sops` (load the key first if you call sops directly):

```sh
export SOPS_AGE_KEY="$(security find-generic-password -a "$USER" -s "$KEYCHAIN_SERVICE" -w)"
sops decrypt secrets.sops.env                       # show
sops set   secrets.sops.env '["MY_TOKEN"]' '"s3cr3t"'
sops unset secrets.sops.env '["MY_TOKEN"]'
sops edit  secrets.sops.env
```

After adding a secret, reference it from `opencode/opencode.json` as
`{env:MY_TOKEN}`. opencode hot-reloads config, but **new env vars are injected
only at launch** — relaunch the wrapper to pick up a newly added secret.

### Managing the age key in the Keychain

```sh
# READ (prints the private key; promptless):
security find-generic-password -a "$USER" -s "$KEYCHAIN_SERVICE" -w

# WRITE / replace (-U updates in place; -T grants promptless read to security):
security add-generic-password -a "$USER" -s "$KEYCHAIN_SERVICE" \
  -w 'AGE-SECRET-KEY-1…' -T /usr/bin/security -U

# DELETE:
security delete-generic-password -a "$USER" -s "$KEYCHAIN_SERVICE"
```

`init` creates the key automatically; these are for rotating or sharing it.

## Dependencies

```sh
brew install sops age
```

plus a real `opencode` binary on `PATH` (or set `OPENCODE_BIN`).

`age` ≥ 1.3 generates post-quantum keys (`AGE-SECRET-KEY-PQ-1…`) by default;
reading them needs `sops` ≥ 3.12. Upgrade both together, or `init` writes a key
`sops` cannot use.

## Running an instance inside Orca

Orca has a hardcoded two-slot opencode registry (`opencode`, `opencode2`); it
does not scan `PATH` for arbitrary `opencode*` names. Point a slot at an
instance's wrapper via Orca's per-agent command override
(`agentCmdOverrides`, e.g. `{ "opencode": "work-opencode" }`) in Settings →
Agents. A second instance uses the `opencode2` slot. See the instance repo's
own notes for the exact wiring.
