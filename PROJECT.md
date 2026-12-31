# Keybind Cheatsheet Project Scope

## Purpose

Keybind Cheatsheet uses one event-driven Noctalia data service to read and cache
compositor keybindings and optional Fcitx5 input-method hotkeys for a searchable
panel and bar widget. The service stays resident while the plugin is enabled but
performs no recurring work.

Supported sources:

- Mango configuration files
- Hyprland `.conf` files
- Hyprland Lua configuration with live `hyprctl binds -j` data
- Niri KDL configuration files
- Optional Fcitx5 input-method hotkeys from `~/.config/fcitx5` or
  `$XDG_CONFIG_HOME/fcitx5`
- Recursive includes and glob patterns supported by each parser

The existing parser capabilities, including Niri duplicate-key resolution and
Fcitx5 virtual `System` rows, plus the user interface, saved descriptions,
hidden bindings, colors, search, and column layout remain in scope.

## Architecture Decision

Keep the plugin in Luau and retain the existing compositor parsers. One data
service owns parsing, cache, and refresh. The service publishes an atomic
shared snapshot; the panel only reads that snapshot and renders it. Fcitx5
hotkeys are read during refresh and merged into the snapshot as virtual rows.
They are not written back to Fcitx configuration and do not use another service
or helper process.

Do not add:

- More than one data service for parsing and cache ownership
- A filesystem watcher or polling timer
- An external parser process
- A panel-tick or per-binding parsing scheduler
- Undocumented Luau module loading or a generated build bundle

The single service is allowed to load the durable cache and parse the selected
configuration once during Noctalia's script-load budget. After that it remains
idle until settings change or the user explicitly requests a refresh.

## Data Lifecycle

### Service startup without a cache

1. Publish a lightweight loading snapshot.
2. Parse the configured compositor sources and, when present, Fcitx5 hotkeys
   during the initial script-load budget.
3. Persist and publish the complete last-known-good snapshot.
4. Remain idle with no update interval, watcher, or subprocess.

### Service startup with a cache

1. Load and publish matching disk-cached bindings immediately, refreshed with
   current Fcitx5 hotkeys when available.
2. Parse the selected configuration once.
3. Replace the snapshot and cache only after a complete successful parse.
4. Preserve the cached snapshot with a warning when parsing fails.

### Panel opening

1. Read the current shared snapshot.
2. Reset search and editing view state.
3. Render without reading configuration files or decoding the disk cache.

### Manual refresh

The refresh button and refresh IPC command send a shared request to the data
service and perform a complete rescan, including Fcitx5 files when present.
Repeated requests while one is active are coalesced. Successful results replace
the display and cache atomically. Failed results leave the previous bindings
visible and report the error.

### While the panel is closed

The service retains its in-memory snapshot but performs no parsing, polling,
watching, or scheduled work. The disk cache survives Noctalia restarts, system
reboots, and plugin updates.

## Cache Contract

Store the cache under `noctalia.pluginDataDir()` with a schema version. Cache
data contains normalized compositor bindings, Fcitx5 virtual bindings, and
source metadata for diagnostics and future schema migrations. Fcitx5 hotkeys
are re-read on startup and refresh and merged into the snapshot and cache.

The recorded cache metadata includes:

- Cache schema
- Selected compositor
- Parser mode and configured root paths
- Parsed source paths with file size and modification time
- Glob patterns with enough directory metadata to detect added or removed files

Missing, malformed, or incompatible cache data is treated as a cache miss. It
must never prevent a fresh parse. The service performs one fresh parse at every
startup regardless of cache availability. Description, visibility, and color
preferences remain separate from the parsed-binding cache.

Hyprland Lua is a special case: cached bindings are published first, followed
by an asynchronous startup `hyprctl binds -j` refresh because live runtime
bindings cannot be validated solely through file timestamps.

## Performance And Failure Rules

- Cached openings must display useful bindings without an empty loading panel.
- Parsing, grouping, and UI construction must be timed separately in Noctalia.
- Optimize repeated string work, translations, derived display values, and UI
  construction before adding scheduling complexity.
- A refresh must never change the visible count to zero while valid cached data
  exists.
- Commit a new cache only after a complete successful parse.
- A parse error, panel close, or stale async callback must not overwrite the
  last successful model.
- No timer or subprocess may remain active after startup or refresh work
  completes.

## Current Maintenance Scope

1. Preserve the cache-first, last-known-good shared snapshot lifecycle.
2. Keep the staged Niri and Hyprland Lua refresh paths and the single-callback
   Mango and Hyprland `.conf` parsers behaving as documented.
3. Keep Fcitx5 hotkeys merged as virtual `System` rows without changing
   compositor parsing or persisting edits to Fcitx files.
4. Measure startup parsing, explicit refresh, Fcitx5 reads, and declarative UI
   construction independently inside the real Noctalia host.
5. Add regression tests and request community testing for Mango, Hyprland,
   Niri, and Fcitx5.

If parsing alone still exceeds the host callback budget after targeted
optimization, stop and document the measurements and supported alternatives
before implementing another scheduling strategy.

## Acceptance Criteria

- First-ever opening completes without callback timeout on the maintained Mango
  fixture and a representative real configuration.
- Reopening the panel in the same session is immediate.
- Opening after a reboot uses the durable cache immediately.
- Startup and forced refresh discover changes to root files, recursively
  included files, and glob membership.
- Forced refresh always performs a complete rescan.
- Refresh failure and corrupt cache recovery never discard a valid prior view.
- The service has no update interval, watcher, polling loop, or persistent
  subprocess after startup work completes.
- A Niri key bound more than once shows only the bind Niri uses.
- Fcitx5 hotkeys appear under `System` when present, refresh from disk only on
  startup or explicit refresh, and do not affect compositor bindings.
- Parser fixture tests continue to pass for Mango, Hyprland conf, Hyprland Lua,
  Niri, and Fcitx5.
