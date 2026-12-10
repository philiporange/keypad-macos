# Keypad Usage Reference

Keypad is a macOS menu-bar app and command-line binary that turns the keys and rotary knobs of a custom USB or Bluetooth macro keypad into configurable actions. This file is the reference for building, running, configuring and diagnosing it.

## Quick start

1. Build and install the app (needs the Xcode command-line tools and macOS 14 or later):

   ```bash
   ./scripts/build_app.sh
   ```

2. Create a config from the example:

   ```bash
   mkdir -p ~/.config/keypad
   cp keypad.example.toml ~/.config/keypad/keypad.toml
   ```

3. Find your pad's vendor and product IDs and put them in the config:

   ```bash
   /Applications/Keypad.app/Contents/MacOS/Keypad list-devices
   ```

4. Launch it and grant the permissions macOS asks for:

   ```bash
   open -a Keypad
   ```

## Installation

`scripts/build_app.sh` runs `swift build -c release`, builds `assets/keypad.icns` from `assets/keypad.png` with `sips` and `iconutil`, assembles `/Applications/Keypad.app` (bundle identifier `com.philiporange.keypad`, an agent app with no Dock icon), and signs it. The signing identity comes from `KEYPAD_SIGN_IDENTITY`; its default is the repository author's own certificate, so set the variable to your own code-signing identity. If signing with that identity fails the script falls back to ad-hoc signing, which pins macOS permission grants to that single build and loses them on every rebuild.

Run the unit tests with `swift test`. The only package dependency is TOMLKit (resolved by SwiftPM, requirement `from: "0.6.0"`). The package targets macOS 14.

`scripts/make_statusbar_icon.py` regenerates `assets/statusbar.png`. It needs Pillow, which is not listed in any requirements file or manifest.

Permissions macOS asks for:

- Input Monitoring, to read HID reports (requested when a listener starts).
- Accessibility (post events), to synthesize key, media and text events (requested at app launch).
- Automation (System Events), the first time `show_desktop` or `toggle_dark_mode` runs.

## Command line

The app binary is `/Applications/Keypad.app/Contents/MacOS/Keypad`.

```
Keypad [run|configure|check-config|list-devices|learn] [--config PATH] [--no-statusbar] [--seconds N]
```

With no arguments, or when the first argument starts with `-`, the command is `run`. The subcommand is the first argument; the flags are scanned from the arguments after it, and unrecognized arguments are ignored. An unknown subcommand prints `Unknown command: <name>` to stderr and exits 1. There are no other positional arguments.

| Command | Description |
| --- | --- |
| `run` | Load the config and start the daemon with the menu-bar item. With `--no-statusbar`, run a bare headless listener with no UI. A config error prints `Configuration Error: ...` to stderr and exits 1. |
| `configure` | Open the standalone configuration window (regular app, with live key highlight but no actions executed). Closing the window ends the process. |
| `check-config` | Validate the config and print `Configuration valid: <path>`, the devices, layout, app settings and every key and knob binding. Exits 1 on error. |
| `list-devices` | Print `Found N HID devices:` followed by one line per device with vendor ID, product ID, manufacturer, product, usage page and usage, or `No HID devices found.` |
| `learn` | Load the config, then print `[0xVID:0xPID] Report: <hex bytes>` for every raw input report from the configured devices during the listening period. Errors print `Error in learn mode: ...` and exit 1. |

| Flag | Default | Applies to | Meaning |
| --- | --- | --- | --- |
| `--config PATH` | `~/.config/keypad/keypad.toml` | all commands that load a config | Config file to use; a leading `~` is expanded. |
| `--no-statusbar` | off | `run` | Headless daemon with no AppKit UI. |
| `--seconds N` | `15` | `learn` | How long to listen, in seconds. A non-numeric value is ignored. |

To map a new pad, run `learn`, press each key and turn each knob, and read the bytes printed.

## Menu bar and configuration window

The menu bar item offers Configure..., Reload Config and Quit. If the config fails to load at startup, the menu shows a disabled "Configuration error" entry plus Reload Config and Quit. A failed reload later is only logged. The icon is `app.icon` if that file exists, otherwise the bundled `statusbar.png`; without an image the item shows the text "Keypad". With `statusbar = false` there is no menu item, and launching Keypad again summons the configuration window.

The configuration window ("Keypad Configuration") has three tabs:

- General: Launch at login (disabled with a note when not running from a `.app` bundle), Show menu bar icon, Log level (DEBUG, INFO, WARNING, ERROR), one section per device (vendor ID, product ID, optional usage page and usage, protocol; hex or decimal) with Add Device and Remove Device, and Layout steppers for rows (1-16), columns (1-16) and knobs (0-8).
- Keys: a clickable grid of numbered keys with a summary of each binding, and an action editor for the selected key.
- Knobs: a knob picker, an event picker (Rotate CW, Rotate CCW, Press) and an action editor.

The action editor lists every action type with a field set per type; for several types it offers a preset dropdown with a Custom... free-text option. Macro chords entered in the editor may be comma-separated and are saved as a list.

A pressed key flashes orange in the grid and knobs flash on any event; the footer shows the last decoded event, for example "Key 1 (row 0, col 0) press". The "Suspend actions (test mode)" switch on the Keys and Knobs tabs stops bound actions from firing while the pad's input still lights up the window; it is cleared when the window closes and is shared with a separately running daemon. F13-F24 keystrokes sent to the window are swallowed so they do not beep.

Buttons: Import... (validates a chosen `.toml` file, then replaces the active config with its text verbatim), Export... (saves the editor state to a chosen file), Revert (reload from disk and close) and Save (validate, write the active config atomically, apply launch at login, reload the running daemon, close). Save and Export write TOML generated from the editor, so comments in a hand-edited file are not kept; validation errors show a "Configuration Error" alert and keep the window open.

## Configuration file

TOML, at `~/.config/keypad/keypad.toml` unless `--config` is given. `keypad.example.toml` in the repository is a complete sample.

### `[device]` or `[[device]]`

Use one `[device]` table, or several `[[device]]` blocks when the same pad shows different vendor and product IDs (for example wired and wireless). The daemon listens to every entry. At least one is required.

| Key | Required | Default | Meaning |
| --- | --- | --- | --- |
| `vendor_id` | yes | | USB vendor ID, an integer (hex literals such as `0x1234` allowed). |
| `product_id` | yes | | USB product ID, an integer. |
| `usage_page` | no | not matched | HID usage page to match. |
| `usage` | no | not matched | HID usage to match. |
| `protocol` | no | `"vendor"` | Report decoder: `"vendor"` or `"keyboard"`. |

Protocols:

- `vendor`: private reports of at least 3 bytes. `01 <key> <pressed>`, where key is a row-major index (`row = key / cols`, `col = key % cols`) and pressed is 0 or 1; `02 <knob> <dir>`, where dir is 1 clockwise, 2 counter-clockwise, 3 press.
- `keyboard`: a pad programmed to send standard keyboard reports (numbered `01`/`02` reports of at least 9 bytes, or 8-byte boot reports). Grid keys are F13 (usage 0x68) and up in row-major order. Knobs are Ctrl+F13 and up, three consecutive codes per knob in the order counter-clockwise, press, clockwise. Knob events fire on press only; key release events are also decoded.

### `[layout]` (required)

| Key | Constraint |
| --- | --- |
| `rows` | positive integer |
| `cols` | positive integer |
| `knobs` | integer, 0 or more |

### `[app]` (optional)

| Key | Default | Meaning |
| --- | --- | --- |
| `statusbar` | `true` | Show the menu-bar item. |
| `log_level` | `"INFO"` | Stored upper-cased and printed by `check-config`; see Known issues. |
| `icon` | none | Path to a custom menu-bar icon image; a leading `~` is expanded. |
| `launch_at_login` | `false` | Register as a login item; must be a boolean. |

### `[[key]]`

```toml
[[key]]
row = 0
col = 0
action = { type = "macro", keys = "cmd+shift+4" }
```

`row` and `col` are 0-indexed and must be inside the layout. A position can be bound once, and `action` is required. Only the key press triggers an action, not the release.

### `[[knob]]`

```toml
[[knob]]
index = 0
on_cw = { type = "media", control = "volume_up" }
on_ccw = { type = "media", control = "volume_down" }
on_press = { type = "media", control = "mute" }
```

`index` is 0-indexed, below `layout.knobs`, and unique. Each of `on_cw`, `on_ccw` and `on_press` is optional.

## Action types

| `type` | Fields | Behavior |
| --- | --- | --- |
| `macro` | `keys`: a chord string or a list of chord strings | Posts each chord as key down and key up. A chord is modifiers and one main key joined by `+`, such as `cmd+shift+4`. Modifiers: `cmd`/`command`, `shift`, `alt`/`option`/`opt`, `ctrl`/`control`. Main keys: a-z, 0-9, f1-f12, return/enter, tab, space, backspace/delete, escape/esc, left, right, up, down, and the punctuation keys `[ ] ; ' , . / \ ` - =`. Case is ignored. An invalid chord is logged and skipped. |
| `media` | `control` | One of `play_pause`, `next`, `previous`, `volume_up`, `volume_down`, `mute`, `brightness_up`, `brightness_down`. |
| `app` | `name` or `path` | With a name runs `open -a <name>`; otherwise `open <path>`. At least one is required. |
| `script` | `path`, optional `args` (list of strings) | Runs the executable at `path` directly with the arguments. |
| `shell` | `command` | Runs `/bin/sh -c <command>`. |
| `aerospace` | `command` | Splits the string on whitespace and passes it to the `aerospace` CLI, found with `which`, else at `/opt/homebrew/bin/aerospace` or `/usr/local/bin/aerospace`. If not found an error is logged. |
| `url` | `url` | Runs `open <url>`. |
| `text` | `text` | Types the string into the focused app as Unicode keyboard events, 20 characters at a time. |
| `applescript` | `source` | Runs the source with `osascript -e`. |
| `shortcut` | `name` | Runs `shortcuts run <name>`. |
| `system` | `command` | One of `lock_screen`, `display_sleep`, `system_sleep`, `screensaver`, `mission_control`, `launchpad`, `show_desktop`, `toggle_dark_mode`. |
| `volume` | `level` (integer 0-100) | Sets the output volume with AppleScript. |
| `notification` | `text`, optional `title` | Shows a notification through AppleScript `display notification`. |
| `sequence` | `steps` (non-empty list of action tables), optional `delay` (seconds, default 0) | Runs the steps in order, sleeping `delay` seconds between them. Sequences cannot be nested. |

Each process an action starts is waited for before the next event is handled; a non-zero exit status is logged as an error.

`display_sleep` and `system_sleep` run `pmset displaysleepnow` and `pmset sleepnow` through a one-shot launchd agent. The app writes `com.keypad.displaysleep.plist` or `com.keypad.systemsleep.plist` into `~/Library/LaunchAgents` if absent, then runs `launchctl bootstrap` and `launchctl kickstart` for the current user's `gui/<uid>` domain; the source notes that `pmset` fails with error 1006 when started as a daemon child.

### Examples

```toml
action = { type = "script", path = "/usr/local/bin/backup.sh", args = ["--verbose"] }
action = { type = "url", url = "https://news.ycombinator.com" }
action = { type = "shortcut", name = "Start Focus Timer" }
action = { type = "volume", level = 25 }
action = { type = "notification", title = "Keypad", text = "Hello!" }
action = { type = "aerospace", command = "workspace next --wrap-around" }
action = { type = "sequence", delay = 0.3, steps = [
  { type = "app", name = "iTerm" },
  { type = "text", text = "make deploy" },
  { type = "macro", keys = "return" },
] }
```

A pad that connects two ways:

```toml
[[device]]
vendor_id = 0x1234
product_id = 0x0001
usage_page = 0x0001
usage = 0x0006
protocol = "keyboard"

[[device]]
vendor_id = 0x1234
product_id = 0x0002
protocol = "vendor"
```

## Validation errors

`check-config` and `run` print these as `Configuration Error: ...`:

- Configuration file not found, unreadable, or not valid TOML.
- Missing `[device]` or `[layout]`; an empty `[[device]]` array; `vendor_id` or `product_id` not an integer; `protocol` not `vendor` or `keyboard`.
- `rows` or `cols` not a positive integer; `knobs` negative.
- Key row or column out of range, a duplicate key or knob binding, a key binding without `action`, a knob index out of range.
- Missing or unsupported action `type`, or a missing or invalid field for that type (for example a macro without `keys`, a media `control` not in the list, a `volume` level outside 0-100).
- A negative or non-numeric sequence `delay`, an empty `steps` list, a step that is not a table, or a nested sequence.
- `app.launch_at_login` that is not a boolean.

## Troubleshooting

- Nothing happens when a key is pressed: run `learn` to see whether reports arrive. If none do, check the Input Monitoring permission and the `vendor_id`, `product_id`, `usage_page` and `usage` values against `list-devices`. If reports arrive but no key is recognized, check that `protocol` matches the pad and that `layout` matches its keys. The daemon logs "Device disconnected" when the pad goes away.
- Launch at login does nothing when running the raw binary: it is only applied when running from a `.app` bundle with a bundle identifier (the log says "LoginItem setEnabled skipped: not running from app bundle").
- An `aerospace` binding logs "AeroSpace CLI not found (install AeroSpace or add it to PATH)": install AeroSpace or put it on `PATH`.
- A macro does nothing and the log shows "Unknown key or modifier in chord", "Chord has multiple main non-modifier keys" or "No valid main key found in chord": correct the chord to one supported main key plus optional modifiers.
- The menu shows "Configuration error": fix the file, then choose Reload Config; `check-config` prints the exact error.
- Actions fire but the config window loses focus while testing: turn on "Suspend actions (test mode)".

## Known issues

- `app.log_level` is parsed, shown by `check-config` and editable in the window, but no code reads it to filter logging.
- The default signing identity in `scripts/build_app.sh` is tied to the repository author's certificate, and the script falls back to ad-hoc signing when it fails, which breaks persistence of permission grants across rebuilds.
