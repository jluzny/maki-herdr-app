# Overlap with the community `maki-herdr` package

This note compares `maki-herdr-app` (this package) with
[`yonatanofek101/maki-herdr`](https://github.com/yonatanofek101/maki-herdr), a
community package credited in the [Maki 0.7.4 release notes](https://github.com/tontinton/maki/releases/tag/v0.7.4):

> "Maki runs well inside herdr panes, with images and clipboard working. Thanks @yonatanofek101"

Despite the shared name, **"Herdr" is two separate products**, each with its
own Maki-side integration. This package and `maki-herdr` target different
ones and do not interoperate.

## Two products named "Herdr"

| | Herdr Desktop / herdr-core (what this package targets) | Herdr TUI (what `maki-herdr` targets) |
| --- | --- | --- |
| Homepage | [herdr.dev/core](https://herdr.dev/core/) | [herdr.dev/tui](https://herdr.dev/tui/) |
| Repo | binary-distributed (`herdr-core-bin`, `herdr-app-bin` on AUR); core itself is [`herdrdev/herdr-core`](https://github.com/herdrdev/herdr-core) | [`herdrdev/herdr`](https://github.com/herdrdev/herdr) |
| CLI | `hc` (`run`, `ls`, `get`, `send`, …) — **no `pane` command group** | `herdr` (`herdr pane report-agent`, `herdr pane release-agent`, …) |
| Env vars in a pane | `HC_TERMINAL_ID`, `HC_TERMINAL_SOCKET`, `HC_SCOPE` | `HERDR_ENV=1`, `HERDR_PANE_ID`, `HERDR_BIN_PATH`, `HERDR_SOCKET_PATH` |
| Status transport | **OSC 7501** (`\e]7501;state=<s>:app=<name>\e\\`), the open "Program Status Protocol" ([herdr.dev/core/#status](https://herdr.dev/core/#status)) | `herdr pane report-agent --state … --seq …` over the CLI/socket |
| Version at time of writing | `herdr-core` 0.1.22, `herdr-app` 0.1.16 | `herdr` 0.9.2+ (resume command needs 0.10.0 per upstream docs) |

`hc help` has no `pane` subcommand at all — `maki-herdr`'s calls to
`"$HERDR_BIN_PATH" pane report-agent` have no equivalent on the Desktop/`hc`
stack, and `maki-herdr` itself checks for `HERDR_ENV`/`HERDR_PANE_ID`/
`HERDR_BIN_PATH` and returns immediately if they are unset (see its
`lua/herdr/init.lua`). **On Herdr Desktop those variables are never set, so
`maki-herdr` loads and does nothing.** It is not a lighter or newer
alternative to this package for Desktop users; it simply does not apply.

Separately, the Herdr **TUI** also ships a first-party *screen manifest* for
Maki (`src/detect/manifests/maki.toml`, added upstream by Maki's own author via
PR [herdrdev/herdr#1302](https://github.com/ogulcancelik/herdr/pull/1302)).
That is TUI-side process/screen detection, not a Maki plugin, and is unrelated
to either package here.

## What each package does

### `maki-herdr-app` (this package, targets Herdr Desktop)
- **Status bridge:** aggregates live Maki session state (`needs_input` →
  `blocked`, `working`, a completed turn → `done`, else `idle`) into one OSC
  7501 write per pane. Gated on `HC_TERMINAL_ID` + `HC_TERMINAL_SOCKET`.
- **Tools:** `hc_status` (`hc ls|get|wait`, read-oriented) and `hc_command`
  (a validated allowlist of `hc` argv forms).
- **Prompt hint + bash permission rule** scoped to `hc --skill`, registered
  only when the Herdr env vars are present.
- Requests `env`, `fs_write`, `run`.

### `maki-herdr` (community, targets Herdr TUI)
- **Status report:** on `SessionStatusChanged`/`SessionFocusChanged`/
  `SessionTitleChanged`/`SessionEnd`, calls `herdr pane report-agent` with a
  wall-clock `--seq` (monotonic across restarts) and `--state`
  (`idle`/`working`/`blocked`, from `session.live()`'s `status`/`attention`).
- **Resume command:** reports `maki -r <id>` as the command Herdr should run
  in the pane after a server restart (`session.resumable`).
- **Release on exit:** calls `herdr pane release-agent` on a real quit
  (`reason == "shutdown"`), handing the pane back to Herdr's own idle-shell
  detection.
- Requires `maki.uv.gettimeofday()` and the `attention`/`resumable` fields of
  `session.live()` — both are recent Maki additions; on an older Maki the
  package is a no-op by design.
- Requests `env`, `run`.

## Feature-by-feature overlap

| Capability | This package | `maki-herdr` | Overlap? |
| --- | --- | --- | --- |
| Reports idle/working/blocked | Yes (OSC 7501) | Yes (`report-agent`) | **Conceptual only** — disjoint transports, neither stack reads the other's channel |
| Session resume after a restart | No | Yes (`maki -r <id>`) | No overlap — not implementable here, see below |
| Release pane on quit | Implicit (OSC `clear` on teardown) | Explicit (`release-agent`) | Different mechanism, same intent |
| Terminal inspection tools (`hc_status`/`hc_command`) | Yes | No | No overlap |
| Prompt hint for agents | Yes | No | No overlap |
| Screen-based detection fallback | N/A (Desktop reads OSC only) | N/A (TUI's own screen manifest, not part of either Maki package) | Out of scope for both |

## Why the resume-command idea can't be mirrored here

`maki-herdr`'s resume command rides inside the same `herdr pane report-agent`
call, as extra arguments after `--`. Herdr-core's OSC 7501 protocol has **no
such channel**: `hc --skill` documents the payload as `state` alone
(`idle|working|done|blocked|error`), and `herdr-app --skill` shows no message
or session-identity field either. Appending an informal `:message=…` or
`:resume=…` token to the OSC sequence would be an undocumented protocol
extension that Herdr Desktop may ignore, truncate, or mis-parse — so this
package does not attempt it. If Herdr Desktop later documents a richer
channel, this is the place to revisit the idea.

## Recommendation

Keep this package as the authoritative Maki↔Herdr integration for the
**Desktop** stack. Do not install `maki-herdr` as a substitute — it is a no-op
there. If you ever run Maki inside the Herdr **TUI**, `maki-herdr` is the
correct package for that stack instead, and the two can coexist without
conflict since their gating env vars are mutually exclusive in practice.
