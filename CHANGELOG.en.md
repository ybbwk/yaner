# Changelog

## v0.5.1 (2027-01-01)

- Icon: new deep-blue gradient brand icon that keeps the "cover-ear" arc and download arrow, applied across the app, system tray, sidebar and browser extension
- Improved: the Windows installer names shortcuts after the Windows display language — "掩耳" on Chinese systems and "Yaner" otherwise — migrating existing shortcuts on update and removing both names on uninstall; the NSIS installer UI automatically uses Simplified Chinese on Chinese systems
- Improved: Windows MSI installers now support Chinese — each build produces both English and `zh-CN` variants; the Chinese MSI uses Chinese installer UI and installs a "掩耳" Start Menu/desktop shortcut and Apps & Features display name
- Improved: the macOS app bundle localizes its display name from the system language — "掩耳" in the Dock, Finder and the top app menu on Chinese systems, falling back to "Yaner" otherwise

## v0.5.0 (2027-01-01)

> **Upgrade note**: the download engine has been upgraded to a self-developed HTTP/HTTPS engine, suppaftp FTP and embedded librqbit. The project is still in beta, so **unfinished downloads and control files from older versions are not migrated**: task records are kept, but downloads restart from scratch; old control files and old `.part` files can be removed manually. See the [upgrade notes](https://github.com/ybbwk/yaner/blob/main/docs/UPGRADE.md).

- Refactor: new self-developed download engine architecture; removed the legacy external engine dependency, RPC port/token and subprocess cleanup
- New: self-developed HTTP/HTTPS segmented engine with Range resume, mirror fallback, filename conflict handling, global rate limit and concurrency queue
- New: FTP support via suppaftp with SIZE/REST resume and pause/resume
- New: FTPS (explicit AUTH TLS) with system root verification and optional extra CA
- New: SFTP via russh + russh-sftp with password auth, known_hosts host-key verification and resume
- Refactor: BT / magnet / torrent support moved to embedded librqbit with preview, file selection, pause/resume and persisted file lists
- Improved: an explicit task queue controlled by the app. Tasks above the global concurrency limit stay Queued (Waiting) instead of Paused; completions free a slot, while errors or no progress beyond `no_speed_timeout_secs` (default 60s) stop the engine, return the task to the tail and retry after a cooldown, with FIFO promotion. "Download Now" is now a split button whose clock segment is "Download Later", which only adds the task as paused and requires the user to start it manually
- Improved: the new-download dialog validates links as you type. With no link, a malformed or unsupported URL, or no recognizable downloadable file name, both segments of the "Download Now / Download Later" button are disabled instead of showing an alert after click
- Improved: the BT download dialog also uses the "Download Now / Download Later" split button. Download Later keeps any parsed preview token and file selection, or creates a paused task directly when metadata has not been parsed, resolving on manual start. Both segments are disabled without a valid magnet link or selected files
- Improved: renamed "Max Connections Per Download" to "Default Connections Per Download" and made its default semantics explicit. The new-download Threads selector initializes from it and can override it per task; changes apply immediately to new tasks. Added 2 and 3 to the thread options
- Improved: increased the default window size from 1080×680 to 1280×800
- New: HTTP/HTTPS tasks can change their thread count (1-64) from the details panel after creation. Running tasks are re-segmented from downloaded ranges and resume immediately; paused, queued and errored tasks use the new value on next execution
- New: drag a `.torrent` file onto the main window to automatically open the BT download dialog and parse its file list
- Fixed: concurrent same-name downloads shared one `.part` file; empty files failing on HTTP 416; unvalidated HTTP range responses
- Fixed: resume metadata lost on retry/restart; pause/completion race; empty folders left after deleting multi-file tasks
- Fixed: custom macOS menu removed the default Edit menu, breaking Cmd+V
- Improved: settings now only expose a single BT/DHT listen port; the status bar reports the BT engine state explicitly

## v0.4.0 (2026-12-25)

- New: browser extension rewritten to talk to the app's local HTTP bridge (127.0.0.1:7801); supports automatic download interception, context menu, manual add and connection status, falling back to the browser download when the app is not running
- New: "Add to queue" option for new tasks — task is added paused and waits for manual resume
- Fixed: magnet links could never be submitted after metadata fetching failed, leaving "Download now" stuck in the parsing phase
- Fixed: selected task and context menu used list indices, so refreshes/reordering could act on the wrong task
- Fixed: tasks stuck in "Downloading" forever after the legacy engine crashed or restarted; stale task IDs are now cleared and in-progress tasks are paused
- Fixed: auto-shutdown double delay, stuck countdown state and ineffective cancel; macOS/Linux now use osascript/systemctl
- Fixed: BT file selection was not persisted, so resumed tasks downloaded the whole torrent
- Fixed: deleting task files could treat magnet links as a literal `download` filename and delete an unrelated file
- Fixed: `Scheduler::new` wrote user config, corrupt config was overwritten by defaults, and changing the save folder after a BT preview did not take effect
- Fixed: mirror discovery replaced hostnames with IPs (breaking HTTPS certificates / HTTP Host headers); manual mirror URLs were previously unused and now match by filename
- Fixed: failed pause still showed "paused"; detail panel now shows only valid actions for the task status
- Fixed: empty numeric settings were silently ignored; save failures now show an alert; added hints for settings that require a restart
- Fixed: update check compared versions as strings (e.g. 0.3.10 was never detected), platform-specific download URLs, and request timeout
- Improved: core i18n language switching, status bar "checking engine…" initial state
- Improved: tightened CSP, disabled release devtools, removed unused Tauri commands, reduced idle sync frequency
- Maintenance: upgraded dependencies (rusqlite 0.44, tauri 2.13.1, react 19.3.1, vite 8.4.6, @vitejs/plugin-react 6.4.0, etc.)

## v0.3.2 (2026-10-12)

- Fixed: creating a task always failed with "Unauthorized" because the authentication parameter was passed in the wrong order
- Fixed: a legacy engine process left behind after a crash could never be reclaimed, so the occupied port prevented all later downloads
- Fixed: "Software License" and "Open Source License" in the About dialog reported a missing file
- Fixed: license files were named inconsistently between the MSI and NSIS installers
- Fixed: a blank terminal window flashed when playing the completion sound
- Fixed: double-clicking a finished task or using the right-click "Open" reported "Windows cannot find the file"
- Fixed: "Paste" in the text field context menu did nothing
- Fixed: trackpad two-finger scrolling produced a web-style rubber band effect at the edges
- Fixed: a terminal window flashed before the browser opened from the About dialog
- Improved: website, software license and open source license are now plain hyperlinks in the About dialog
- Improved: text fields use a custom context menu that no longer exposes browser developer tools
- Improved: added an "Open Website" entry to the About dialog
- Improved: update check results are shown on the About page directly, without an extra dialog
- Maintenance: corrected the option types sent to the legacy engine (`auto-file-renaming`, `bt-stop-timeout`); automatic renaming of same-named files may not have taken effect before

## v0.3.1 (2026-10-12)

- Fixed: UPnP port mapping could block task creation for up to 200 seconds on networks without a UPnP router
- Fixed: UPnP cleanup during exit could exhaust the budget, leaving the legacy engine process running
- Fixed: legacy engine graceful-exit budget was counted per port, reaching up to 9 seconds
- Fixed: closing the BT dialog while confirming would delete the task just created
- Improved: UPnP port mapping is now asynchronous and no longer delays task creation
- Improved: download engine is prewarmed at startup, so creating a task no longer waits for it
- Improved: only the confirm button is disabled during submission, with a loading indicator; the dialog stays closable
- Improved: shutdown cleanup is idempotent and unified across tray, menu bar and the exit command
- Improved: legacy engine readiness probe now checks before waiting, removing one poll interval from cold start
- Maintenance: no longer delete mappings this run never created, avoiding removal of other apps' rules on the same ports

## v0.3.0 (2026-10-06)

- Added: bottom status bar showing engine state, RPC port, BT listen port, UPnP mapping result and live speed
- Added: download engine RPC port and BT/DHT listen port are configurable, with automatic fallback when occupied
- Added: the "new version available" notice itself is clickable and opens the download page in the system browser
- Fixed: app completely unusable when the engine port was already in use
- Fixed: unreliable legacy engine startup and shutdown
- Fixed: download confirm button double-submit creating duplicate tasks
- Fixed: magnet link / torrent preview unable to parse the file list
- Fixed: saving settings silently disabled "shut down after download" and reset unexposed config such as database path
- Fixed: download/upload speed limits never reached the engine
- Fixed: tasks showed "downloading" even when the engine failed to start
- Fixed: deleting a task could remove control files of other tasks sharing the same directory
- Fixed: magnet metadata wait was a fixed 30s with indistinguishable errors; now 15s with graded messages
- Fixed: mirror discovery had no timeout and could block task creation
- Improved: opening a download link on Windows no longer flashes a console window
- Maintenance: dropped unused gRPC dependencies (tonic/prost), declared MSRV, committed Cargo.lock
- Maintenance: upgraded rusqlite / config / dirs / toml; frontend upgraded to React 19 and Vite 8

## v0.2.0 (2026-09-20)

- Added: UPnP port mapping — automatically open router ports for faster BT downloads
- Added: Mirror discovery — find mirrors for the same file and download from multiple sources
- Fixed: magnet link / torrent preview unable to parse file list
- Fixed: shutdown countdown reaching zero but not executing shutdown
- Fixed: Windows command window flashing when manually shutting down
- Improved: shutdown timer moved to backend — works even when window is closed

## v0.1.3 (2026-08-06)

- Fixed: error when opening completed tasks
- Improved: persist real download path in database, opening/deleting files stays accurate after restart

## v0.1.2 (2026-08-04)

- Added: double-click to run completed tasks; "Open" item in context menu
- Added: startup splash screen to eliminate white flash
- Fixed: multiple tray icons when launching repeatedly on Windows
- Fixed: macOS build failure
- Dependency updates

## v0.1.1 (2026-08-02)

Fixed database init on fresh install

## v0.1.0 (2026-07-27)

Initial release.
