# Compositor Testing

Mango is tested on a live desktop. The automated fixture suite covers Mango,
Hyprland classic configuration, Hyprland Lua metadata, `hyprctl binds -j`, Niri
configuration parsing, and Fcitx5 input-method hotkeys. Real Hyprland, Niri,
and Fcitx5 sessions are still needed before the first community-store
submission.

## Install the test source

```sh
noctalia msg plugins source add keybind-cheatsheet git https://github.com/cheerfulScumbag/noctalia-keybind-cheatsheet
noctalia msg plugins enable kenn/keybind-cheatsheet
```

Open or close the panel with:

```sh
noctalia msg panel-toggle kenn/keybind-cheatsheet:cheatsheet
```

The `keybinds` bar widget should also appear in Noctalia's widget picker.

## Test matrix

Testing is needed for:

- Hyprland classic `.conf` configuration
- Hyprland 0.55 or newer with Lua configuration
- Niri with a single configuration file
- Niri with recursive or globbed `include` files
- Niri with a key bound more than once, to verify only the active bind shows
- Hyprland keycode binds, to verify number-row and keypad names render
- Fcitx5 input-method hotkeys when Fcitx5 is installed
- Non-default configuration paths for every compositor
- Automatic compositor detection and explicitly selected parser modes

For Hyprland Lua mode, install `hyprctl` and confirm that `hyprctl binds -j`
works before opening the panel.

Fcitx5 hotkeys are optional and read from `~/.config/fcitx5` or
`$XDG_CONFIG_HOME/fcitx5` on startup and refresh. They appear as virtual rows
under `System` and cannot be edited in the cheatsheet.

## Checks

1. Confirm the panel opens, closes, and reopens from both IPC and the bar widget.
2. Restart Noctalia and confirm the first panel opening already shows the
   prepared snapshot without an `onOpen` timeout.
3. Confirm every expected binding appears with readable modifiers and keys.
4. Compare bindings from recursively included and globbed files.
5. Search by key, description, action, and category.
6. Hide a binding, close the panel, reopen it, and confirm the choice persists.
7. Restore hidden bindings and confirm bindings hidden for another compositor are unchanged.
8. Add a custom description and color, then confirm both persist after reopening.
9. Refresh repeatedly and confirm only the final keymap is shown without errors.
10. When Fcitx5 is installed, confirm its trigger, alternate trigger, group, and
    Simplified/Traditional Chinese hotkeys appear under `System`, and that
    changing an Fcitx5 hotkey updates the panel only after a refresh.
11. Run the parser self-test:

   ```sh
   noctalia msg plugin kenn/keybind-cheatsheet:data all self-test
   ```

   Confirm the report passes the Mango, Hyprland conf, Hyprland Lua, Niri, and
   Fcitx5 cases.

## Reporting results

Open a
[compositor test report](https://github.com/cheerfulScumbag/noctalia-keybind-cheatsheet/issues/new?template=compositor-test.yml).
Include:

- Noctalia version
- Compositor and version
- Parser mode
- Whether automatic detection worked
- Whether includes, search, editing, persistence, refresh, IPC, and the bar widget worked
- The exact visible error and relevant Noctalia log lines when something failed

Do not attach a complete private compositor configuration. Reduce failures to a
small sanitized example that still reproduces the problem.
