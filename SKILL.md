---
name: clic
description: Drive the mouse on this PC's KDE Plasma (Wayland) desktop and see the screen — click, double-click, right-click, drag, scroll, hover, reveal the auto-hidden taskbar — with screenshots annotated with a coordinate grid to aim to the pixel. Use this skill whenever you need to interact with a graphical interface or check a UI change on screen on this machine: test a widget/plasmoid in the panel, open a menu or popup, press a button in an app, confirm that a click does what it should — even if the user doesn't say "click" ("teste-le", "vérifie que ça marche", "essaie de déplier le widget", "click the button", "check it on screen").
---

# clic — mouse and screenshots (KDE Plasma, Wayland)

Two commands, in `~/.local/bin`:

- **`clic`**: virtual mouse. The pointer goes **exactly** to the requested pixel (absolute device, no acceleration). ~1 ms per command, ~0.3 s for the very first call (the daemon starts by itself, then stops after 15 min without use).
- **`clic-shot`**: full-screen capture (~0.3 s) with a **coordinate grid**; prints the PNG path, to be read with the Read tool.

If `clic` is missing or answers "démon injoignable" (daemon unreachable): run `sh ~/.claude/skills/clic/scripts/install.sh` (builds and installs, no service to enable).

## Coordinates

They are the **real pixels of the full-screen capture** (for example 2880×1800 for a screen scaled to 160%). The yellow numbers of the grid are the values to give to `clic`. Never guess a position: read it on a fresh capture, because things move (the system tray changes width, windows move).

## Work loop

1. **Overview**: `clic-shot` → read the image (scaled down to ~1440 px, grid every 200 px).
2. **Zoom on the target**: `clic-shot -r X Y WIDTH HEIGHT` → enlarged area with a fine grid. `-r` reuses the same capture: several zooms without capturing again.
3. **Act**: `clic click X Y`. Chain several actions in **a single call** (faster, and the screen state doesn't change between two calls).
4. **Check**: new capture of the area, in the **same Bash command** as the action (`clic … && clic-shot …`), before the screen changes (panel hiding again, tooltip…).

Aim at the center of an element, not its edge. For a slow result (popup, app opening), add `wait 300` to `wait 1000` before the capture.

## `clic` commands

| Command | Effect |
|---|---|
| `move X Y` | move (hover) |
| `click X Y [left\|right\|middle]` | click (left by default) |
| `dclick X Y` / `rclick X Y` | double-click / right-click |
| `down X Y [b]` / `up X Y [b]` | press / release |
| `drag X1 Y1 X2 Y2` | drag and drop (left), gradual path |
| `scroll X Y N` | wheel, N > 0 down, N < 0 up |
| `hscroll X Y N` | horizontal wheel, N > 0 right |
| `key COMBO` | key or shortcut: `escape`, `return`, `backspace`, `space`, `tab`, `up`, `f5`, a character, or `meta+n`, `meta+shift+v`, `ctrl+c` (modifiers `meta`, `ctrl`, `alt`, `altgr`, `shift`) |
| `type WORD` | types WORD as is in AZERTY (fr), accents included; for a space: `key space` |
| `wait MS` | pause (max 60,000) |
| `ping` / `quit` | check the daemon / stop it |

Example: `clic move 1440 1799 wait 300 click 2450 1759 wait 400`

A target **on a screen edge** (x = 0 or 2879, y = 0 or 1799) automatically triggers the "push" KWin requires to activate an edge (auto-hidden panel, hot corners): ~0.2 s more.

## `clic-shot`

```
clic-shot                    whole screen scaled down, 200 px grid
clic-shot X Y W H            enlarged area (up to ×4), automatic grid
  -r     reuse the last capture             -z F    forced zoom (e.g. 1, 3)
  -g P   grid step in px (0 = none)          -o F    output file
```

Images go to `$XDG_RUNTIME_DIR/clic/` (deleted after an hour). To compare before/after, stack two captures: `magick A.png B.png -append AB.png`.

## Example: auto-hidden taskbar at the bottom of a 2880×1800 screen

Adapt to your screen (read the coordinates again on a capture).

- **Show it**: `move 1440 1799 wait 300` (pointer against the bottom edge).
- It **hides again** as soon as the pointer leaves it, and also when a widget changes size under a still pointer. So **reveal the panel again before each click** on it, in the same call:
  ```
  clic move 1440 1799 wait 300 click X 1759 wait 400 move 1440 1799 wait 300 move X 1765 wait 200 && clic-shot 1900 1720 980 80
  ```
  (the second reveal is only there to capture it for the check).
- Panel icons and widgets are around **y ≈ 1759**; read their x again on a capture each time.
- Clicking where the panel is no longer shown = clicking in the window below: always reveal it just before.

## Precautions

- This is the user's **real pointer**, which they may be using. Be brief, don't chain dozens of blind attempts, and warn them before clicking.
- Never click a destructive or binding action (delete, send, pay, accept a permission or security prompt) without their explicit agreement.
- Hovering shows tooltips that can hide the target: move the pointer elsewhere before a capture if needed.
- **Keyboard** (`key`, `type`): it types in the focused window, often the agent's own terminal. Check which window is active first, never send `return` or `escape` blindly. The virtual keyboard only exists while a typing command runs. `/dev/uinput` must be accessible to the user (uaccess rule, for example KDE Connect's).
- **Try without sending anything**: `CLIC_A_SEC=1 clic daemon 2880 1800 1.6` in a separate `XDG_RUNTIME_DIR` writes the keys to its output instead of creating devices.

## Troubleshooting

- **Nothing moves**: `clic ping`; if the daemon is stuck, `clic quit` (the next call restarts it).
- **Clicks offset** after plugging a screen or changing resolution / scale: `clic quit` (size and scale are read again at restart). Only a single screen has been tested.
- **Panel doesn't appear**: check that no window is full screen (KWin then blocks the edges).
- **Changing the tool**: edit `src/clic.c` or `scripts/`, then run `scripts/install.sh` again.
