# Troubleshooting

## Notifications not appearing

1. **Check plugin is loaded:**
   - Verify `load_plugins` is configured in your `config.kdl`
   - Check Zellij logs: `tail -f /tmp/zellij-*/zellij-log-*/zellij.log` (look for `zellij-attention: loaded`)

2. **Verify pipe commands work:**
   ```bash
   echo $ZELLIJ_PANE_ID  # Should print a number
   zellij pipe --name "zellij-attention::waiting::$ZELLIJ_PANE_ID"
   # Tab name should change immediately
   ```

3. **Clear Zellij plugin cache:**
   ```bash
   # Zellij caches compiled WASM — clear if the plugin isn't updating
   find ~/.cache/zellij -path "*zellij-attention*" -exec rm -f {} \;
   ```

## Plugin not loading

- Verify the plugin is in `load_plugins` in your `config.kdl` with the correct file path
- Check that the `.wasm` file exists at `~/.config/zellij/plugins/zellij-attention.wasm`

## Pipe command hangs or does nothing

- Ensure you're using the `--name` flag (broadcast), NOT `--plugin` (targeted)
- Check `$ZELLIJ_PANE_ID` is set: `echo $ZELLIJ_PANE_ID`
- Verify the format uses double-colon separators: `zellij-attention::EVENT_TYPE::PANE_ID`

### Wrong format examples

**Correct:**
```bash
zellij pipe --name "zellij-attention::waiting::5"
```

**Common mistakes:**
```bash
# WRONG: Single colon
zellij pipe --name "zellij-attention:waiting:5"

# WRONG: Missing plugin name prefix
zellij pipe --name "waiting::5"

# WRONG: Using --plugin instead of --name
zellij pipe --plugin "zellij-attention" --message "waiting::5"
```

## Icons stop appearing or stale icons remain after a tab was closed

Observed on zellij 0.44.3: closing a tab (`Ctrl-o x`) can also stop the background
attention plugin instance (it exited in the same log burst as the tab's own
tab-bar/status-bar plugins, and was not restarted automatically).

1. **Check the log** for a `Bye from plugin <N>` with no later `zellij-attention: v... loaded`:
   ```bash
   grep -E 'Bye from plugin|zellij-attention' /tmp/zellij-*/zellij-log/zellij.log | tail -10
   ```
2. **Reload the plugin** — this also force-clears any stale icons (state is memory-only and
   is stripped on startup):
   ```bash
   zellij action start-or-reload-plugin "file:~/.config/zellij/plugins/zellij-agent-attention.wasm"
   ```
3. Note that pane IDs are renumbered when tabs are killed/recreated. Producers must read
   `$ZELLIJ_PANE_ID` at event time (the bundled opencode plugin does), never cache it.

## Tabs not restoring original names

- This is expected if notifications are still active on other panes in the same tab
- Focus the pane with the notification to clear it — the tab name restores automatically
- To force-clear all notifications, restart the Zellij session (state is memory-only)

## Remote pi not rendering icons (zssh / zssh2)

Symptom: the tab's remote pi is alive (its line in `~/.zellij-attention/<session>/<tab>.panes`
keeps updating, and the remote `/tmp/pi-zellij-attention.log` shows state changes like
`clearDoneIcon tab=N`) but ✅/⏳ never appear on the tab — the log has state changes but
no `renderIcon tab=N` lines. Cause: the pane's reverse-tunnel socket is missing on the
remote (the ssh died — pane closed, network blip, remote reboot — and nothing re-created it),
so the remote pi's `zellij action` calls fail with "There is no active session!".

1. **Check the pane's tunnel socket** (`<pane>` is the pane's `ZELLIJ_PANE_ID`):
   ```bash
   ssh <remote> "ls /tmp/zellij-sock*_p<pane>/contract_version_1/ 2>/dev/null"
   ```
   An empty or missing dir = dead tunnel. (Per-pane dirs: each zssh pane owns
   `/tmp/zellij-sock<tag>_<session>_p<pane>` — see SSH-SETUP.md.)
2. **Connections made outside zellij** (no `ZELLIJ_PANE_ID`) use the shared
   `/tmp/zellij-sock<tag>_<session>` dir instead — check that one:
   ```bash
   ssh <remote> "ls -d /tmp/zellij-sock*/contract_version_1/ 2>/dev/null | grep -v _p"
   ```
3. **Fix: re-run `zssh`/`zssh2` in that pane.** The pre-step clears the stale socket and
   the new `-R` forward re-creates it. The pi's down-backoff recovers automatically once
   the socket exists again (its log shows `zellij server back up (was down Ns)`).
4. Verify from the remote shell: `ZELLIJ_SOCKET_DIR=<dir> ~/.local/bin/zellij action list-tabs`
   must list your LOCAL tabs.

## Bars show "ERROR IN PLUGIN - check logs for more info"

Applies to Zellij >= 0.46.0, where `tab-bar`, `status-bar`, `compact-bar`, `link` and the
attention indicator are merged into ONE shared plugin (`zellij:bars`). If that plugin traps,
*both* bars go blank at once — this is not the pi extension.

1. **Confirm it is the bars plugin, not pi:**

   ```bash
   LOG=$(ls -t /tmp/zellij-*/zellij-log/zellij.log | head -1)
   grep -c "failed to call shared_update" "$LOG"
   grep -A1 "failed to call shared_update" "$LOG" | grep -v "failed to call" | sort -u
   ```

   Upstream bug zellij#5374: the wasm instance traps with `out of bounds memory access` and is
   *not* torn down, so the server keeps dispatching into it — expect thousands of lines, ~15/sec:

   ```
   ERROR |zellij_server::plugins::s| ... shared.rs:398: failed to call shared_update on shared plugin
   Caused by:
       out of bounds memory access
   ```

   Panes are unaffected; only the bars die. The flood also burns CPU and fills `/tmp`.

2. **Fix without restarting (panes untouched) — reload the locations the slots actually use:**

   ```bash
   zellij action start-or-reload-plugin zellij:tab-bar
   zellij action start-or-reload-plugin zellij:status-bar
   ```

   Both must print **nothing**. Empty output means the shared instance was found and rebuilt.
   Verify the flood stopped:

   ```bash
   s=$(stat -c %s "$LOG"); sleep 10; echo $(( $(stat -c %s "$LOG") - s ))  # want 0
   ```

   **Do NOT use `zellij:bars`.** Even though 0.46.0 merges the bars into one wasm module, the
   running instances are registered under their *slot* locations (`zellij:tab-bar`,
   `zellij:status-bar`) — see `list-panes -a`. `shared_instances_matching` for `zellij:bars`
   therefore finds nothing, returns `PluginDoesNotExist`, and Zellij falls back to
   **starting a new pane** instead of reloading. It prints a `plugin_<N>` id when that happens.
   That pane is unselectable (bars panes are `set_selectable(false)`), so it looks like a ghost
   you cannot switch to, and it steals width from the tab's real pane. If you ever see it:

   ```bash
   zellij action list-panes -a | awk '$5=="plugin" && $14!=1'   # bars are 1 row; bigger = stray
   zellij action close-pane -p plugin_<N>
   ```

3. **`reload-config` does not help.** There is no such subcommand in 0.46.0, and a config reload
   only propagates options — it never re-instantiates a plugin. The plugin reload above is the lever.

4. **`session_indicator false` reduces but does NOT prevent it.** It stops the counts feed
   (the bars' `Subscribe` returns early, so the indicator never renders) and removes one trigger,
   but the trap has recurred with it set — so the fault is elsewhere in the shared bars module,
   not only the indicator. Keep step 2 as the recovery. The config option applies live via the
   config watcher, but a *running* plugin keeps cached state, so run step 2 after changing it.

## A floating pane you opened is not visible

A pane can exist and be perfectly healthy yet never draw, because *tab-level* floating visibility
is separate from pane existence. `list-panes` shows it (`FLOATING true`); the tab simply hides it.

```bash
zellij action are-floating-panes-visible --tab-id <ID>   # exit 0 = visible, 1 = hidden
zellij action show-floating-panes --tab-id <ID>          # reveal it
zellij action hide-floating-panes --tab-id <ID>          # hide it again
```

Note the flag is `--tab-id`, not `--tab-index`. The state is persisted per tab as
`hide_floating_panes=true` in `~/.cache/zellij/<contract>/session_info/<session>/session-layout.kdl`,
so it survives restarts and is easy to leave set by accident.

**Do not use `dump-screen` to check whether a plugin pane renders.** It returns nothing for plugin
panes (even the tab-bar/status-bar), so an empty dump says nothing. Only terminal panes dump.

**On >= 0.46.0 with `session_indicator false`:** the indicator in the tab bar was the click target
that opened the Session Manager overlay. With it disabled, use `Alt f` (`ToggleFloatingPanes`),
pane-mode `w`, or the session-mode session-manager launcher instead.

## Root cause of the bars crash, and the version that fixes it

Upstream **issue #5953** — *"Shared `bars` plugin leaks ephemeral CLI client IDs → hits 16 MB
Wasmi limit (`growth operation limited`) → permanent `out of bounds memory access` loop"*.

Mechanism in 0.46.0: the shared `bars` instance leaks an entry for every ephemeral CLI `client_id`
whenever `SessionState::last_active_client` is `None`. Each later broadcast (`PaneUpdate`,
`GlobalAttentionUpdate`) clones full pane/attention state into every leaked entry until the WASM
instance hits Wasmi's hard 16 MB linear-memory cap and traps. The trap skips Rust `Drop`, leaving
the guest's stdin mutex locked and `STATE` permanently borrowed; `report_instance_error`
(`plugins/shared.rs`) then keeps the poisoned instance alive and keeps dispatching into it, so the
shadow-stack pointer underflows and every call traps with `out of bounds memory access` forever.

**This plugin is the leak driver.** It runs `zellij action` every 1.5 s poll tick, and each CLI
call with no attached client falls back to its own ephemeral id. That is why the crash kept coming
back even with `session_indicator false` — the indicator was never the cause.

**Fixed upstream in PR #5955** (merged Nov 19 2026), shipped in **v0.46.1** (Nov 24 2026). The fix
skips the `InputReceived` broadcast when the action is attributed to an ephemeral CLI client:

```rust
fn is_attributed_to_ephemeral_cli_client(client_id, cli_client_id, is_cli_client) -> bool {
    is_cli_client && cli_client_id == Some(client_id)
}
```

Note the 0.46.1 changelog does not credit the PR number — verify by grepping the compare diff for
`is_attributed_to_ephemeral_cli_client`, not by reading the release notes.

So: **upgrade to >= 0.46.1**, don't patch the source. Until the *server* is restarted it still runs
the 0.46.0 code and can still trap — the new binary only takes effect on the next server start.
Reload (`zellij:tab-bar` + `zellij:status-bar`) remains the in-session workaround.

## Watchdog: self-healing the bars trap (0.46.0 only)

`~/.local/bin/zellij-bars-watchdog.sh`, cron `*/2 * * * *`. Two triggers:

* **Reactive** — counts `failed to (call shared_update|render shared plugin slot)` lines in the
  newest server log and reloads if the count grew since the last run.
* **Proactive** — reloads every `ZELLIJ_BARS_RESET_INTERVAL_S` (default 900s) even when quiet. The
  trap only fires on hitting Wasmi's hard 16 MB cap and a reload builds a fresh instance with
  fresh memory, so a scheduled reset stays *ahead* of the cap and the bars never visibly break.
  Observed refill times ranged from ~45 min to ~21 h, so 15 min is comfortably inside the worst case.

Both reload `zellij:tab-bar` + `zellij:status-bar`, and close the pane if a command ever echoes a
`plugin_<N>` id. State in `/tmp/zellij-bars-watchdog.<uid>.state` and `.last`; the first run seeds
and resets; a count *drop* means the log rotated, so it reseeds. Remove with `crontab -e` once the
server runs >= 0.46.1.

## Why the plugin cannot throttle this (do not retry this idea)

The leak only runs while `SessionState::last_active_client` is `None`, i.e. while detached, so
"pause polling when nobody is attached" looks like the right plugin-side fix. It is not, because
there is no reliable detached signal from the CLI:

- `list-clients` keeps **stale client entries** whose ids never get reclaimed (observed: `279`,
  `14078472`, `14101203` all persisting unchanged for 40 s, two of them long-dead). So the row
  count never reaches zero after a detach, and the gate would never fire.
- The huge ids also show how fast the server's `ClientId` counter churns under CLI traffic (~14 M
  in two weeks), which is the same churn that feeds the leak.
- The CLI hardcodes `client_id: None` (`zellij-client/src/cli_client.rs`), so an action can never
  be attributed to a stable id from the plugin side.

Net: plugin-side changes can only lower the call rate, never close the leak. Upgrade to >= 0.46.1
(PR #5955) is the fix; the watchdog covers the window until the server actually restarts.
