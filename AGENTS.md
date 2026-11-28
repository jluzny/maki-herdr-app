# AGENTS.md — maki-herdr-app

Guidance for an agent (human-directed or autonomous) working in this repo.
See `README.md` for what the package does and `docs/tools.md` /
`docs/herdr-plugin-overlap.md` for detailed references; this file is about
working *on* the repo itself.

## Layout

| Path | What |
| --- | --- |
| `plugin/herdr.lua` | Entry point; requires the four modules below in order |
| `lua/herdr_status/` | `reducer.lua` (session → one aggregate status) + `osc.lua` (OSC 7501 encoder) |
| `lua/maki_herdr_app/` | `runtime.lua` (status bridge lifecycle), `prompt_hint.lua`, `hc_status.lua`, `hc_command.lua`, `display.lua` |
| `tests/` | `run.lua` driver + `test_*.lua`; `mock_host.lua` stubs the Maki plugin host |
| `docs/tools.md` | Full input/output schema for `hc_status` and `hc_command` |
| `docs/herdr-plugin-overlap.md` | Why this package is unrelated to the community `maki-herdr` package |
| `plugin.toml` | Manifest: `min_maki_version`, requested permissions |

## This repo is public

Do not add machine names, usernames, internal hostnames, absolute home paths,
API keys, or any other locally-identifying detail to committed files
(including this one, README, docs, commit messages, and test fixtures).
Keep examples generic (`terminal`, `my-pane`, `example.com`-style hosts).

## Two Herdr products — don't conflate them

"Herdr" names two separate products with separate Maki integrations. This
package targets **Herdr Desktop / herdr-core** (`hc`, env `HC_TERMINAL_ID` /
`HC_TERMINAL_SOCKET`, status via **OSC 7501**). The unrelated community
package [`maki-herdr`](https://github.com/yonatanofek101/maki-herdr) targets
the **Herdr TUI** (`herdr`, env `HERDR_ENV`/`HERDR_PANE_ID`/`HERDR_BIN_PATH`,
status via `herdr pane report-agent`). Herdr-core's `hc` CLI has no `pane`
subcommand at all — do not assume the two are interchangeable or that an idea
from one transfers to the other without checking which product it needs.
OSC 7501 carries **only** a `state` token (`idle|working|done|blocked|error`);
there is no message or resume-command field to extend into, so do not invent
an informal extension to that sequence.

## Testing

Run `tests/run.lua` from the repo root (it sets `package.path` relative to
`.`). No network access or external `hc`/maki process is needed —
`mock_host.lua` stubs the plugin host and every host call the code under
test makes.

CI (`.github/workflows/ci.yml`) runs the suite under plain **Lua 5.4** and
separately lints with `stylua` (`.stylua.toml` targets the Luau dialect,
since that is what Maki's plugin host actually runs — see
[Writing maki plugins](https://maki.sh/docs/plugins/)). If you test locally
with **LuaJIT** instead (a common local substitute, Lua-5.1-compatible), note
it lacks `table.unpack` — only the global `unpack` — unlike Lua 5.4 and Luau,
which both have `table.unpack`. Prefer `local unpack = table.unpack or
unpack` in test helpers so the suite passes under whichever interpreter is
available, and don't mistake a LuaJIT-only failure for a bug in the plugin
code itself: the production runtime (Luau) is unaffected either way.
Install `stylua` if available and run `stylua --check .` before committing;
it may not be present in every environment.

## Tags and pinning

Consumers pin this package in their `init.lua` via `maki.pack.add({ src = ...,
version = ... })`. Prefer tagging a release (`vX.Y.Z`) over asking people to
pin a bare commit SHA. Repinning a dependent's `init.lua` from a SHA to a tag
that resolves to the *same* commit does not force a pack reinstall or
re-approval on the consumer's machine.


