# Keypad

<img src="assets/icon_rounded.png" width="128" alt="Keypad icon">


A lightweight macOS menu-bar app (native Swift) for mapping custom USB and Bluetooth macro keypads (N x M key grid plus K rotary knobs) to user-defined system actions.

## Features

- **Flexible Action Mappings**: Map keypresses and knob rotations/clicks to key macros (CGEvent), media controls (volume, brightness, playback), app launches, scripts, shell commands, [AeroSpace](https://github.com/nikitabobko/AeroSpace) window-manager commands, URLs, typed text, AppleScript, macOS Shortcuts, system commands (lock screen, display sleep, dark mode, ...), absolute volume, notifications, and multi-step sequences.
- **Native Configuration Window**: SwiftUI editor with General/Keys/Knobs tabs covering every action type.
- **Launch at Login**: One toggle, backed by `SMAppService` — no login-item scripting, no permission prompts.
- **Menu Bar Status Item**: Template icon with Configure/Reload/Quit; devices reconnect automatically via IOHIDManager.
- **Diagnostic CLI**: Subcommands to validate config, list connected HID devices, and learn raw report formats.

## Install

Requires macOS 14 or later and Xcode command-line tools (Swift 5.9+). Build the
release binary, assemble the signed app bundle, and install it to `/Applications`:

```bash
./scripts/build_app.sh
open -a Keypad
```

The script signs with an Apple Development identity (override with
`KEYPAD_SIGN_IDENTITY`) so that TCC permission grants survive rebuilds; if that
identity is unavailable it falls back to ad-hoc signing, which pins permissions
to a single build's cdhash.

Run tests with `swift test`.

## Configuration

Copy the provided example configuration file to your user config directory:

```bash
mkdir -p ~/.config/keypad
cp keypad.example.toml ~/.config/keypad/keypad.toml
```

Edit `~/.config/keypad/keypad.toml` to define your device parameters (`vendor_id`, `product_id`, `usage_page`, `usage`, `protocol`), layout grid size, and action bindings — `keypad.example.toml` documents every action type.

A pad that connects several ways (wired USB vs. wireless dongle) presents
a different VID/PID per transport. List every identity as a `[[device]]`
block (instead of the single `[device]` table) and the daemon listens to
all of them at once; `keypad.example.toml` shows the syntax.

### Configuration window

The easiest way to edit bindings is the native config window: click the
menu-bar icon and choose **Configure…**. It has a General tab (launch at
login, menu-bar icon, log level, device and layout settings), a Keys tab
with a clickable NxM key grid, and a Knobs tab with per-knob cw/ccw/press
editors — all covering every action type. The window also shows live
input: a key flashes orange in the grid when its physical key is pressed
(knobs flash likewise on the Knobs tab), and a footer line reports the
last decoded event — press a key on the pad to confirm the daemon
recognizes it. A **Suspend actions (test mode)** switch on the Keys and
Knobs tabs stops bound actions from firing while you test (most would
defocus the window); it resumes automatically when the window closes,
and also reaches a separately running daemon when toggled from the
standalone `configure` window. Where it makes sense the editor
offers a dropdown of preset commands with a **Custom…** free-text option:
common AeroSpace commands, common macro chords, your installed
applications, and your Shortcuts (discovered via `shortcuts list`).
Saving validates the config and the running app reloads its bindings
immediately.

If the menu bar icon is hidden (`statusbar = false`), just launch Keypad
again (Spotlight or Applications) — reopening the running app summons the
config window. There is also a standalone mode:

```bash
/Applications/Keypad.app/Contents/MacOS/Keypad configure
```

### AeroSpace window-manager actions

If you use [AeroSpace](https://github.com/nikitabobko/AeroSpace), any of its CLI
commands can be bound directly with the `aerospace` action type — the value of
`command` is passed to the `aerospace` binary as arguments:

```toml
[[key]]
row = 2
col = 1
action = { type = "aerospace", command = "workspace-back-and-forth" }

[[knob]]
index = 1
on_cw = { type = "aerospace", command = "workspace next --wrap-around" }
on_ccw = { type = "aerospace", command = "workspace prev --wrap-around" }
on_press = { type = "aerospace", command = "balance-sizes" }
```

Useful commands: `workspace <n>`, `workspace next|prev`, `focus left|right|up|down`,
`move left|right`, `fullscreen`, `layout tiles|accordion`, `balance-sizes`,
`workspace-back-and-forth` — see `aerospace --help` for the full list. The binary
is found via `PATH`, falling back to the Homebrew locations
(`/opt/homebrew/bin/aerospace`, `/usr/local/bin/aerospace`).

## CLI

The app binary doubles as a CLI (add an alias if you use it often):

```bash
KEYPAD=/Applications/Keypad.app/Contents/MacOS/Keypad
$KEYPAD check-config              # validate config and print bindings
$KEYPAD list-devices              # list connected HID devices
$KEYPAD learn --seconds 15        # print raw reports to map a new pad
$KEYPAD run --no-statusbar        # headless daemon, no menu bar item
```

## Required macOS System Permissions

Granted once on first run (the app requests both, and the grants persist
across rebuilds thanks to the stable code-signing identity):

1. **Input Monitoring**: reading raw HID input reports from USB/Bluetooth keypads.
2. **Accessibility**: synthesizing key macros and media events via CGEvents.

System commands `show_desktop` and `toggle_dark_mode` additionally use
System Events (AppleScript) and prompt for Automation on first use.
`display_sleep` and `system_sleep` run via a one-shot launchd agent —
`pmset` fails with error 1006 when called from a daemon child; see `NOTES.md`.

## Project Structure

- `Sources/Keypad/` — Swift executable: `CLI.swift` (entry point and subcommands), `AppMain.swift` (menu-bar shell and standalone config mode), `HIDListener.swift` (IOHIDManager listener and `learn` mode), `Events.swift` (`vendor` and `keyboard` report decoders), `Actions.swift` (action executor), `Config.swift` / `TOMLWrite.swift` (TOML parsing, validation, and serialization), `ConfigWindow.swift` (SwiftUI editor), `EventMonitor.swift` (live input highlight and test-mode sync), `LoginItem.swift` (`SMAppService` integration).
- `Tests/KeypadTests/` — Unit tests for config validation/serialization and HID report decoding.
- `scripts/` — `build_app.sh` (release build and `.app` bundle assembly) and `make_statusbar_icon.py` (regenerates `assets/statusbar.png`).
- `keypad.example.toml` — Complete sample configuration.
- `USAGE.md` — Full CLI, configuration schema, action reference, and troubleshooting guide.
