# Long runs outlive ZCode — the 2-minute law

**Owner law, 2026-12-05: a run that may exceed the Bash tool's 2-minute budget never runs inside ZCode.** The tool's default timeout is 120,000 ms, and the process it spawns lives in ZCode's process tree: a hang or restart kills the tree, so a 22-minute run with 3 minutes left restarts from zero. A run that cannot be bounded under two minutes goes to `fleet tab`, which hands it to a Ghostty tab owned by Ghostty, not by the app.

**Owner law, 2026-12-09: background is ALWAYS the default, and the terminal never holds the turn.** `nushell-law.nu` rewrites an omitted `run_in_background` to `true`. Only a demonstrably sub-two-minute command may explicitly select `false`, and ZCode then holds the model turn for at most 10 seconds: the Bash lifecycle commits the still-running process to the background at that deadline, so thinking and terminal execution continue independently. Background work means continue other work or end the turn; its completion notification wakes the session. Polling and blocking output fetches are forbidden.

## The three layers

1. **The question, every command.** "Can I bound this under 2 minutes with evidence?" Evidence is a measured earlier run or an obviously small intent. Only then may explicit `run_in_background=false` select foreground. No evidence means background by default, and a potentially long run means tab. It is a worst-case question; the optimistic estimate is the failure mode.
2. **The declaration.** A script that is long by nature says so in its own header, `# long: <measured why>`. The declaration lives with the code, so it cannot drift from it.
3. **The gate.** `nushell-law.nu`'s `long-command` row denies a command that names a declared-long script (a `.nu` at the interpreter position, or `fleet <verb>`), or a known-long external (`gradle build|test`, `pnpm install|build`, `docker build|compose up`, `git clone`, `brew upgrade`, `ollama pull`, `agent-brain index`), even when `run_in_background=true`. Exempt: `fleet tab …` and `--dry-run`. The deny names the exact retry and its completion subscription.

## The mechanism

`fleet tab <label> "<command>"` writes `~/.fleet/tabs/<label>/command.txt`, opens a Ghostty tab titled `<label>` with `initial working directory` set to the caller's cwd, and types the runner (`nu-nightly tab-run.nu --label <label>`). The launcher returns in under a second and may explicitly run foreground; the run's output stays live in the tab and is copied into `run.log`; `run.status` holds `<code> <secs>` (deploy-all's own format) and `run.pid` the runner's pid. The status file is deleted at launch, so its presence always means *this* run ended.

The subscription is `fleet tab await <label>` issued as a background Bash call (the default: omit `run_in_background`). It watches for `run.status` creation, exits with the run's own code, and its `<task-notification>` wakes the session. Continue other work or end the turn after subscribing; never poll. `fleet tab status <label>` and `fleet tab read <label>` are one-shot diagnostics after completion, never a wait.

## Measured (2026-12-05, Ghostty 1.4.0)

- The wave's own status files: fork **342 s**; brain 17 s, bot 20 s, whatsapp 66 s warm. A warm number does not bound a cold build, so every deploy declares itself long.
- Lineage of a tab run: runner → tab shell → `login` → **Ghostty**, never the ZCode pid. That is the property the law buys: the app can die without the work dying.
- `initial input` runs with the configured cwd, and `set_tab_title` sticks. Creating a tab **activates Ghostty** (upstream issue #11457) — accepted, because the run should be visible.
- `fleet index-brain`: **95 s** warm (corpus 14 s + repos 68 s) — declared long anyway, because a full re-embed is minutes, not seconds.
- The tab inherits the caller's env: `PATH` as the list nu wants, secrets as the tool had them (`run.env`, 0600, deleted by the runner on load). Without the PATH forward a tab ran with launchd's minimal PATH and `rg` was missing (measured).
- A successful child does NOT overwrite `LAST_EXIT_CODE`, so the runner resets it before the pipeline; `exit 7` still lands as 7. Recipe: `nushell-kb/notes/live-log-and-exit-code.md`.

## Why not tmux or a daemon

Both were designed and rejected for this unit by the owner (2026-12-05): a session layer over tmux adds a dependency and tmux's own keybindings fight the app's terminal, and a Paradev-style terminal daemon is a fork change of weeks. The Ghostty tab is the smallest mechanism that satisfies the law; the file contract (`command.txt`, `run.log`, `run.status`, `run.pid`) is the interface a future session layer would keep, so nothing here is thrown away.

## The honest limit

The gate catches declared and listed runs only. A short command that unexpectedly takes twenty minutes is invisible to any hook — the per-command question is the first gate, and "unsure means tab" is the rule. A tab's output does not return to the turn: the agent reads `status`/`read` when it needs the outcome.

## Sources

- Owner's words, 2026-12-05: "every script that may take long … above 2 minutes, must be executed in a ghostty terminal outside of zcode … if zcode hangs and a process ran for 22 minutes … we have to execute all again from zero".
- `~/Scripts/scripts/tab.nu`, `tab-run.nu`, `lib/tab.nu`; the `long-command` row in `nushell-law.nu`; `~/.config/ghostty/config` (the `--execute` injection note).
- `nushell-kb/notes/reactive-jobs.md` ("must outlive the process → LaunchAgent or a Ghostty tab"), `fp-kb/notes/event-bound-waits.md` (the completion event, never a sleep).
- Ghostty's AppleScript dictionary (`ghostty.org/docs/features/applescript`), upstream issue #11457 (tab creation activates the app).
