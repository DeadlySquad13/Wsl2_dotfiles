# Build result — MemoryMonitoring smug refactor

## Revision 3 — centralized default (per user feedback "it works now")

Request: keep the working CLI-variable mechanism but define the default
location ONCE instead of duplicating it in every command.

Implementation (MemoryMonitoring.yml):

    env:
      DEBUGGING_MONITORING_UTILS_DIR: "${ToolsLocations}"
      DEBUGGING_MONITORING_UTILS_DIR_FALLBACK: "$HOME/.bookmarks/home-scripts/Debugging&Monitoring_utils"

    commands (15x):
      - '"$${DEBUGGING_MONITORING_UTILS_DIR:-$$DEBUGGING_MONITORING_UTILS_DIR_FALLBACK}/<script>.sh"'

The nested POSIX fallback (var -:- var) is resolved entirely by the pane
shell: env-block → tmux setenv → pane env; the fallback var materializes
its HOME at smug parse time.

Mechanics verified against a byte-exact Go mock of smug's ParseConfig
substitution and Go 1.25.5's os.Expand source (read from GOROOT):
- os.Expand is a single left-to-right pass; $$ emits one $ while the
  following {…} loses its construct status on the scan, so each nested
  $ needs its own doubling. Two escape layers were required and are now
  uniformly present: $${A:-$$B}.
- Probe matrix (mock substitute → PyYAML parse → subprocess bash -c per
  command, stubbed PATH, stub-pann_tmp tree for the fallback):
  - caseA CLI passed (ToolsLocations=/app/Debugging&Monitoring_utils):
    env value materialized, 15/15 dispatched
  - caseC ToolsLocations= (empty): pane shell fell through to the
    FALLBACK var (materialized fake home-scripts path), 15/15 dispatched
  - caseB not passed: smug leaves the literal 'ToolsLocations'; the
    commands fail with an obvious command-not-found, 15/15 as documented
    (smug's substitution has no default syntax — pass the var, or pass
    ToolsLocations= empty to use the centralized default)
- Probe artifacts removed afterwards; the yml comments stay $-free since
  smug substitutes $ even inside comments (verified mangled examples).

## Original evidence (revision 1) and earlier revisions

## Revision 2 — env parametrization of the scripts directory


- Every yml command degraded to one parametrized line
  (`single-quoted YAML scalar, double-quoted shell token`):
  `'"${DEBUGGING_MONITORING_UTILS_DIR:-$HOME/.bookmarks/home-scripts/Debugging&Monitoring_utils}/<name>.sh"'`
- DEBUGGING_MONITORING_UTILS_DIR override → test e2e from any location
  (e.g. next to the yml); unset/empty → home-scripts fallback (current behavior
  intact for the move).
- pane-shell/tool behavior unchanged in scripts; only yml changed.

Evidence:

1. smug source (ivaaaan/smug, fetched live): `tmux.go SendKeys()` →
  `tmux send-keys -t <target> <command> Enter`; `smug.go Start()` → window and
   pane commands via SendKeys, yaml-comment commands (`stop`) via
  `exec.Command("/bin/sh", "-c", c)`. So yml commands reach a shell verbatim —
  the directory's `&` must be quoted INSIDE the command text.
2. Expansion probe (bash -c on the command text):
   - absent inner quotes with a bare home-scripts default → the & split the
    command (`Debugging: No such file`, `Monitoring_utils/method.sh` at
     background) — proves the hazard;
   - inner quotes with `Debugging&` override preserving `&` and spaces
    (dirs `'/tmp/test_D&M utils'`, `'/tmp/D&M (probe) dir/'`) → single intact
     errors (file there only), no split;
   - override empty/unset → falls back to $HOME/.bookmarks/home-scripts path,
     unsplit.
3. YAML cross-check via nix-shell+pyyaml (`TOTAL 15`): all 15 commands
  shape-check OK (parametrized pattern); when resolved with the override
  pointing at `/app/Debugging&Monitoring_utils`, all 15 exist and are
  executable (YES lines in probe meta).
4. Full e2e: each of the 15 command strings piped through the pane-shell
   path (`bash -c`) with PATH stubs and env override set: 15/15 OK — header
   rendered for every script, no shell-split errors; loop rows rc=124 by
   timeout, exec rows rc=0, e.g. `[pidstat] -r -p ALL 2`,
   `[systemd-cgtop] -b -n 1 --depth=3 --order=memory` invoked. One stub-only
   quirk found and fixed mid-run (stub `nix-shell` produced no output under
   command substitution; inner `sudo` lost command name) — probe harness
   only, not deliverable code.
5. Probe/dump/stub files afterwards removed from /app; no deliverable
  polluted.

Test recipe for the user (their host):

    DEBUGGING_MONITORING_UTILS_DIR="$HOME/.config/smug/Debugging&Monitoring_utils" \
      smug start MemoryMonitoring

- If a MemoryMonitoring session already exists, `smug stop MemoryMonitoring`
  first: tmux session env is persisted, not re-imported on restart.
- Migration to the home location later needs no env var — just unset.

### Revision 1 — extracted scripts (original build)

## Related docs (absorbed into AGENTS.md files)

- `/app/AGENTS.md` — verified smug env-variable mechanics: substitution
  order (CLI settings → smug process env → literal name), no-default
  behavior/sentinel, `$$` escaping rules incl. nested refs, how env
  values travel (tmux setenv before window build, persisted session env),
  the `&`-in-path quoting convention, current MemoryMonitoring setup and
  its invocation matrix.
- `/app/Debugging&Monitoring_utils/AGENTS.md` — per-command reference for
  the 15 monitors + shared `header.sh` helper: cadence, underlying tools,
  exit shape (loop vs exec), banner conventions, and the recipe for
  adding new monitors.

## Plan / scope

Refactor `MemoryMonitoring.yml` (smug session) into a file that only runs
scripts. Each big command extracted into a separate script under
`Debugging&Monitoring_utils/`. Session structure (windows, panes, layouts)
preserved byte-for-byte in semantics.

## Pinned inputs

- source file: `/app/MemoryMonitoring.yml` (the smug config directory;
  the `/shared/...` path from the request does not exist in this container)
- session: MemoryMonitoring, root: ~
- windows: pressure (main-vertical), kernel-zfs (main-horizontal),
  consumers (main-horizontal), paging (tiled), processes (main-vertical)

## Files changed / created

- `/app/MemoryMonitoring.yml` — rewritten (2490 B): only script invocations
  remaining, no inline shell/`nix-shell`/rich code
- `/app/Debugging&Monitoring_utils/` — new directory, 16 executable scripts:

  | script | window/pane | maps to original |
  |---|---|---|
  | header.sh | shared helper | rich console header renderer |
  | system-memory-pressure.sh | pressure/main | meminfo + PSI loop |
  | paging-io-activity.sh | pressure/pane1 | exec vmstat -w 1 |
  | process-overview-btop.sh | pressure/pane2 | sleep 4; exec btop |
  | kernel-slab-allocation.sh | kernel-zfs/main | sudo slabtop -o -s c loop |
  | zfs-arc-activity.sh | kernel-zfs/pane1 | exec zarcstat 1 |
  | zfs-kernel-memory-summary.sh | kernel-zfs/pane2 | arcstats loop |
  | systemd-cgroup-consumers.sh | consumers/main | systemd-cgtop loop |
  | rootless-docker-containers.sh | consumers/pane1 | docker stats loop |
  | privileged-docker-containers.sh | consumers/pane2 | sudo docker stats loop |
  | memory-utilization-sar.sh | paging/main | exec sar -r ALL 1 |
  | swap-capacity-sar.sh | paging/pane1 | exec sar -S 1 |
  | swap-traffic-sar.sh | paging/pane2 | exec sar -W 1 |
  | memory-pressure-stalls-sar.sh | paging/pane3 | exec sar -q MEM 1 |
  | per-process-paging-pidstat.sh | processes/main | exec pidstat -r -p ALL 2 |
  | largest-process-swap-users.sh | processes/pane1 | smem -tk -s swap loop |

## Design decisions (per user answers)

1. Scripts live in a relative `Debugging&Monitoring_utils/` directory next to
   the session file, but the yml references them as
   `$HOME/.bookmarks/home-scripts/Debugging&Monitoring_utils/<name>.sh`
   (the location where the user will move them; container has no
   home-scripts mount).
2. Shared header helper: `header.sh` exposes `print_header "Title" "Desc" "Warn"`,
   still invoked via `nix-shell -p python3Packages.rich` (rich behaviour and
   colors preserved). Strings pass through the environment to Python — no
   shell/Python quoting hazards (original inline nesting rebuilt a
   Python -c inside a shell -c inside YAML; all content preserved verbatim).
3. `sudo -v` calls for slabtop / privileged docker are kept, now inside
   their scripts.
4. yml paths are double-quoted because the directory name contains a literal
   `&` (unquoted, the invoking shell would treat it as a background operator).

## Commands and exit results

- `bash -n` on all 16 scripts: all OK
- `nix-shell -p python3Packages.pyyaml --run 'python3 /app/_validate_mm.py'`
  (exit 0): session MemoryMonitoring, root None; windows
  [pressure, kernel-zfs, consumers, paging, processes]; 15 total commands;
  0 non-script commands; 0 missing script files; 15 unique scripts;
  all executable: True
- `print_header 'Test; 10-30% & more' '…; …' …` (source header.sh): correct
  output including `;`/`&`/`—` chars, no corruption
- ANSI check: with `TERM=xterm-256color` header output contains
  `\033[1;3;6m`-style escapes (6 ESC bytes) — tmux path renders colors
- Smoke test with stubbed tools (nix-shell/sudo/vmstat/btop/zarcstat/slabtop/
  systemd-cgtop/docker/sar/pidstat/smem on PATH, temp `/app/.smoketest`,
  removed afterwards): all 15 scripts + header.sh ran; rc=124 for the
  infinite `while true` loops (killed by timeout, as expected), rc=0 for the
  `exec <tool>` rows and one-shot rows; header produced by every script;
  underlying commands invoked with original args (vmstat -w 1; zarcstat 1;
  slabtop -o -s c; docker stats --no-stream; systemd-cgtop -b -n 1
  --depth=3 --order=memory; pidstat -r -p ALL 2; smem -tk -s swap;
  sar variants) — harness-side sudo stub bug found and fixed
  (stub was internal, not a deliverable)

## Deviations / notes for migration

- `exec` retained in sim-of-life rows (vmstat/sar/pidstat/btop/zarcstat)
  so panes are replaced by the monitor as before.
- Original files/interpolation of `$HOME` at smug session start only — the
  path is absolute at invocation; scripts must sit next to the yml before
  being moved to `~/.bookmarks/home-scripts/Debugging&Monitoring_utils/`
  (mkdir once).
- No dangerous operations performed; no commits or pushes. No secrets touched.

## Unresolved / proposed follow-ups

- Verifier may want to run `smug start MemoryMonitoring` on the real host
  when the scripts are moved (not possible here — smug binary absent).
- Optional: `shellcheck` pass is not available in this container; propose
  for host linting.
