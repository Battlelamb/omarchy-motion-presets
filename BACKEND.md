# Backend operations and limits

## Contract and providers

System `/usr/bin/python3`, standard library, installed `hyprctl`, Hyprland Lua
**0.56.2** only. Other versions fail closed until separately qualified. Backend
and data resolve relative to `__file__`, not cwd; no plugin depends on another.
No installation, default enablement, autostart service or config include is added.
Catalogue is static and has no IPC/state writes; Apply verifies provider/version
and session. Missing providers/session and malformed responses fail with JSON.
No catalogue or selection performs an action.

```
/usr/bin/python3 runtime/0.2.0/backend.py catalog
/usr/bin/python3 runtime/0.2.0/backend.py action --id <known-id> --verb apply --apply
/usr/bin/python3 runtime/0.2.0/backend.py action --id restore:last --verb restore --apply
```

`--apply` is mandatory for every user action. Fresh full membership and strict
fields/types are checked, not a QML row or arbitrary command/path. Catalogue
returns one JSON object with bounded id/label/detail rows, Apply primary and
advertised Restore. Success means normal IPC acknowledgement plus value readback;
failures are nonzero JSON without a traceback. State is never trusted as Lua.

## Inspected supported API

`hyprctl -j version`, `hyprctl -j getoption <dotted-key>` return typed JSON.
Only generated fixed-key `hyprctl eval` code calls `hl.get_config` for guarded
compare-before-write and `hl.config({["known.dotted.key"]=literal})` for settings.
Gap tables use named `top/right/bottom/left`, not positional arrays in Lua.
No `repl`, print, shell evaluation, arbitrary Lua, dispatcher, reload or installer
is invoked. Strings use escaped decimal UTF-8 bytes, not invalid Lua JSON `\u`
escapes. Installed source and pinned matching C++ bindings were inspected before
choosing these methods; exact hashes/receipts are in NOTICE.backend.md.

## Transaction and recovery

Per-plugin/per-instance files under
`${XDG_STATE_HOME:-$HOME/.local/state}/omarchy-<slug>/<sha256(instance)[:24]>/`.
Plugin/session directories must be user-owned mode 0700, not symlinks. Lock and
state are private. Snapshot is bounded JSON, written using a mode-0600 temporary
file, fsync, atomic replace and directory fsync before mutation. A nonblocking
flock serializes Apply/Restore/Keep. A complete first snapshot retains actual
values across subsequent presets; no fabricated defaults are used for rollback.

A pending journal records both pre-transaction and planned values. Every setter
checks all allowed current values inside compositor Lua; a final readback confirms
success. Partial mutation or post-mutation persistence failure attempts guarded
rollback to the immediately previous runtime values. Active publication uses a
separate record, preserving the pending phase and actual pre-transaction values.
Before any compensating setter, that pending intent must be durably republished,
even if active replacement succeeded before its acknowledgement failed. If intent
persistence fails, no compensating setter runs. Failed rollback retains the
journal. A later explicit Restore can recover interrupted mixed previous/target
values. Active snapshots require exact expected-value agreement. Divergent
external edits cause refusal, not silent overwrite. Unrelated keys are untouched.
Restore accepts the literal `restore:last` alias or any currently known row ID
and restores the **first session snapshot**, not the selected row's defaults.
The alias is valid only with `--verb restore --apply`; Apply/Keep cannot use it.
It resolves to the saved preset identity after the same bounded receipt, session,
lock and external-edit checks, without depending on a visible/filtered UI row.
After successful Restore the snapshot is removed; a second Restore reports no snapshot.

This is value-level optimistic conflict detection, not a global compositor lock:
ABA edits returning to the same values cannot be distinguished. Restoring values
does not restore Hyprland's `setByUser` diagnostic bookkeeping. Config reloads,
external toggle writers or another plugin can cause a deliberate conflict. No
boot/user configuration file is rewritten. IPC/service loss can leave a pending
journal; do not delete it to hide a failure. Resolve differing owned values first
and retry Restore; never force-overwrite an external edit automatically.

## Bounds and verification

Preset JSON and each IPC reply are limited to 64 KiB; at most 64 rows, unique
IDs <=64 chars, labels <=128, details <=512. Each helper call has a 3-second
wall timeout and bounded incremental pipes, and kills its owned process group on
timeout/overflow (including a child that closes stdout then hangs). No stderr or
private response body is dumped to UI. Parent owns the overall 30s action deadline;
a parent hard-kill during a multi-field outage leaves its pending journal for
explicit recovery rather than claiming success. No action test touched live IPC.

Run from this project:

```
TMPDIR="${TMPDIR:?Set TMPDIR to an existing private scratch directory}" env -u PYTHONPATH /usr/bin/python3 scripts/run-tests.py --backend-only
```

The runner uses offline bwrap, cleared environment, a fresh fake HOME, hidden
/run and real HOME, no display/session sockets, readonly /usr and source. Inside:
`env -u PYTHONPATH /usr/bin/python3 -m unittest discover -s tests -p 'test_*.py' -v`.
The fake `hyprctl` executes actual generated code with system Lua against a fake
`hl` object and persists observable fake compositor state. It is logic/transport
fixture evidence, not proof that a real C++ compositor or GPU accepted an effect.

Current suite has **34 tests**, including active-save failure before/after
replacement, lost compensation acknowledgement, first/prior preset recovery,
external-edit refusal and failed pending-intent persistence with no compensation
setters. RED/GREEN logs, final frozen sources/hashes and hash-matched old-backend
negative controls are under `release-output/review-r2-1793560487506391914/`.
Workspace Profiles remains unchanged and passes the supplementary recovery
control. Earlier receipts remain immutable historical evidence. These runs use
`env -u PYTHONPATH PATH=/usr/bin /usr/bin/python3 scripts/run-tests.py --backend-only`.
## Motion-specific scope

Rows: `reduced`, `direct`, `wraparound`.
The allowlist is exactly `animations.enabled` (only false in presets) and
`animations.workspace_wraparound` (boolean). No preset ever enables animations.
This is deliberately a reversible scalar-motion deck, NOT a replacement for an
animation curve/speed theme. Hyprland's inspected animation listing rounds speed
and exposes inheritance without a matching restore/unset API. Therefore this
backend does not promise exact restoration of animation leaves it cannot safely
snapshot. It never edits curves, styles, animation inheritance, blur, or shadow.

## Not qualified here

No visible/native compositor setters, GUI, installed/enabled plugin, package
installation, config rewrite or external publication. Parent owns native Qt/QML,
headless compositor qualification and packaging. A green fake-provider suite is
not live/GPU/rendering/accessibility certification. Source receipts preserve RED
and GREEN iterations; earlier failed/incomplete receipts are not overwritten.
