---
description: "Press Ctrl+U, then period, to search and run your configured shortcuts. Learn the keys you use often and look up the rest inside WezTerm."
---

# WezTerm Shortcuts: Remember One Menu Key

[![Google Play QR + Dotori Bluetooth Keyboard - Your phone as a keyboard for PC and TV](https://droidactor.github.io/assets/banner/en/bt-keyboard-qr-gitbook.png)](https://play.google.com/store/apps/details?id=com.droidactor.bt_keyboard&hl=en&referrer=utm_source%3Dgitbook)

*A free app I built myself. Give it a try.*

You want to split a terminal pane, but pause to remember which key splits it left and right. Detaching a pane into another window is even harder to recall when you rarely use it. Opening the configuration file each time interrupts the work you were doing.

In my WezTerm configuration, **Ctrl+U followed by period (.)** opens a shortcut cheat sheet. It shows each key beside its description and lets you run the selected action. Learn the shortcuts you use regularly and look up the others when you need them.

## Remember how to open the menu

A leader key is a prefix that tells WezTerm to wait for another key. Mine is `Ctrl+U`. Press Ctrl and U together, release them, then press period. This is a sequence, rather than a three-key combination held down at once.

![The shortcut menu opened with Ctrl+U, then period](https://droidactor.github.io/blog/techs/wezterm-shortcut-menu/assets/ko/leader-menu.png)

The screenshot shows my Korean menu. [Open the full-size image](https://droidactor.github.io/blog/techs/wezterm-shortcut-menu/assets/ko/leader-menu.png) if the text looks small. The labels come from the configuration file. You can translate them and keep the same key assignments.

The menu lists new tabs, detached panes, splits, navigation and resizing. The key appears on the left and its description on the right. Selecting an entry also runs the action. You do not have to close the help screen and retype the shortcut.

This menu comes from **my configuration**. It is not a default WezTerm shortcut. Another configuration may use a different leader key or have no such menu. The download was updated to my PC's configuration on November 5, 2026, including Zoom and Herdr integration. The earlier screenshot may differ slightly from the current file, including its ID display.

## Search for the action when you forget its key

After opening the menu, type words from the description. In this Korean menu, `분할` finds the split actions. Those labels also contain the English terms `Width` and `Vertical`. Use the up and down arrows to choose an entry, then Enter to run it.

1. Press `Ctrl+U` and release it.
2. Press `.` to open the menu.
3. Type a word from the action's description.
4. Select the matching action with the arrow keys.
5. Press Enter to run it, or Esc to close the menu.

Typing inside this menu filters the list. Seeing `w` beside a split action does not mean that pressing w there immediately runs it. Choose the row and press Enter. To use the shortcut directly, close the menu and press `Ctrl+U`, then `w`.

That gives you a way to learn the keys while working. Look up an action today, notice its shortcut, and try the shortcut next time. If you forget it again, the same menu is still available.

## Give the keys a meaning you can recall

The descriptions include memory aids. `c` is Create for a new tab, and `d` is Detach for moving a pane to its own window. `a` is Attach for bringing another pane alongside the current one. `w` is Width for a left-right split, `v` is Vertical for a top-bottom split, and `z` is Zoom.

You do not need to memorize the whole list before using it. Start with the actions you keep looking up. The descriptions and keys stay together on screen. Each lookup gives you another chance to learn the association.

The current file's `(id)` row displays the GUI process `pid` and window, tab and pane IDs, adding Herdr IDs when local Herdr is detected. Press Enter on that row to copy them. These IDs differ from the tab bar's displayed numbers. Rows marked `(안내)` are informational. To switch tabs, close the menu and press `Ctrl+U` followed by `1` to `9`, or `0`: `1` selects the first tab and `0` the tenth.

Labels saying `herdr 안이면 herdr로` mark split, movement, resize, zoom and close keys forwarded when local Herdr is detected. Herdr needs its prefix set to `Ctrl+B` and matching split and resize bindings. Detection does not work through SSH, inside WSL or in a WezTerm `mux` domain; use Herdr's own prefix there. The `q` key detaches the Herdr screen and does nothing in an ordinary pane.

To send `Ctrl+U` itself to the shell, press it twice within two seconds, including Ctrl on the second press. An unmodified `u` after the leader opens a new window instead.

## Keep the menu with the configuration

The menu uses WezTerm's `InputSelector`. One list holds each key, its description and its action. Both the actual bindings and the help entries come from it. Editing them together helps keep the cheat sheet up to date.

You can inspect the [complete .wezterm.lua configuration](https://droidactor.github.io/assets/downloads/wezterm.lua). Back up your existing configuration first. Review the shell paths and fonts for your PC before adopting it. The [earlier article explains the implementation](wezterm-leader-cheatsheet.md) if you want to build your own version.

For now, remember `Ctrl+U`, then `.`. Open the menu and use it to find one action you need.

## Related articles

- [WezTerm: One Terminal, CJK and tmux](wezterm-windows-korean-tmux.md)
- [WezTerm 2: Twenty Leader Shortcuts](wezterm-leader-cheatsheet.md)
- [WezTerm 3: Sessions That Outlive Windows](wezterm-unix-domain-persistence.md)
- [Herdr: Keep Your Coding AIs in One Place](herdr-in-wezterm.md)
