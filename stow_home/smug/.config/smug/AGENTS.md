# AGENTS.md — smug env variables, verified mechanics

Findings from refactoring the `MemoryMonitoring.yml` session (all points
below were verified empirically against a byte-exact Go mock of smug's
`ParseConfig` and against smug's Go sources, ivaaaan/smug @ master).

## How values reach a session

`smug start <Session> key=value ...` and `${key}` references in the yml.

1. **Substitution happens on the raw yaml text, before yaml parsing**
   (smug's `ParseConfig` runs `os.Expand` over the whole file: settings
   first, then the environment of the smug process, then the literal
   variable name). YAML is parsed only afterwards.
2. **Resolution order** for `${KEY}`:
   1. CLI settings — `smug start MemoryMonitoring ToolsLocations=path/...`
      (anything after the session name is `key=value`).
   2. The environment of the **smug process itself** (`os.LookupEnv`),
      i.e. anything exported in the shell that runs smug also binds.
   3. **The literal name** — when the variable is unknown, smug replaces
      `${KEY}` with `KEY` (no `$`, no braces). smug has **no default
      syntax**; `${KEY:-default}` does not work through smug (the whole
      construct passes through and breaks).
3. **CLI value parsing quirk**: `strings.Split(kv, "=")` — the value is
   only the text between the first and second `=`; values containing `=`
   get truncated. Paths with `&` are fine; a command-line path must be
   quoted by the user's own shell.

## How subst values travel afterwards

- `env:` block → substituted at parse like everything else → smug does
  `tmux setenv -t <session> KEY <value>` right **after** session creation
  and **before** windows/panes are built (smug.go `Start`). Panes inherit
  session env at spawn. `SMUG_SESSION` and `SMUG_SESSION_CONFIG_PATH` are
  added automatically.
- Window/pane `commands` → `tmux send-keys <text> Enter` (tmux.go
  `SendKeys`) → the **pane shell interprets the text verbatim**. yaml
  `stop` / `before_start` instead run through `/bin/sh -c` smug-side.
- An already-existing session keeps its stored env (and the tmux server
  keeps its original environment): on `smug start` of an existing session
  env is **not** re-imported — `smug stop <Session>` (or
  `tmux kill-server`) first if an override must land.

## Escaping `$` in this config style

- smug eats every `$` in the file — including **inside yaml comments**.
- `$$` produces one `$` and, on the scan, demotes the following `{...}`
  constructs — but any *further* `$` inside gets substituted on the same
  scan. Nested references therefore need their own doubling:
  smug level `$${A:-$$B}` → pane shell receives `${A:-$B}`.
- To let the pane shell resolve an env var with a shell default:
  `env:` binds the CLI var verbatim, and commands reference it
  `$`-escaped with the POSIX fallback.
- The directory name `Debugging&Monitoring_utils` contains a literal `&`;
  the ampersand must be quoted **inside the shell command text** (not as
  yaml quoting — smug passes commands verbatim and an unquoted `&` would
  background/split the path in the pane or in smug's `/bin/sh`).
- `$HOME` anywhere in the file (env values, commands) materializes at
  parse time (host HOME of the smug process) — convenient for defaults.

## Current MemoryMonitoring setup

```yaml
env:
  MONITORING_UTILS_DIR: "$HOME/.bookmarks/home-scripts/Debugging&Monitoring_utils"
  MONITORING_UTILS_DIR_OVERRIDE: "${ToolsLocations}"
```

commands:

```yaml
- '"$${MONITORING_UTILS_DIR_OVERRIDE:-$$MONITORING_UTILS_DIR}/<script>.sh"'
```

- Works: `smug start MemoryMonitoring ToolsLocations="path/to/Debugging&Monitoring_utils"`
- Works: `smug start MemoryMonitoring ToolsLocations=` (empty → pane shell
  falls to the centralized FALLBACK)
- Known limitation: `smug start MemoryMonitoring` with nothing passed
  leaves the literal `ToolsLocations` (invalid dir) and panes fail with an
  obvious command-not-found. To make a no-arg start work without a
  CLI var, export `ToolsLocations` (or the env block could be given the
  default path directly) — see the sentinel note above.

## Validation evidence (how this was proven)

- Go mock of smug's exact `os.Expand` mapping (settings → LookupEnv →
  literal name) run against candidate yml texts in three states.
- Full runs: mock-substituted yml → pyyaml parse → each command piped
  through `bash -c` (the pane-shell path) — 15/15 dispatched as expected
  for: CLI dir passed; empty pass with the fallback tree staged; not-passed
  sentinel failing with command-not-found.
- Real end-to-end spot check: a command invoking a monitor script rendered
  the rich header (real `nix-shell -p python3Packages.rich`) and live
  `/proc/meminfo` + `/proc/pressure/memory` frames until killed.

## Related files

- Session config: `MemoryMonitoring.yml`
- Commands docs: `Debugging&Monitoring_utils/AGENTS.md`
- Build evidence: `Build-result@MemoryMonitoring-smug-utils.md`
