# Install Starkit

Starkit is a desktop bar for running your own Gleam scripts. ⌃⌘K summons it, you type a
**Keyword**, and ↩ runs the **Script** that answers to it. Scripts live in `~/.starkit`.

This site is about writing them. It is the same text as
[`seed/SCRIPTING.md`](https://github.com/jcalixte/starkit/blob/main/seed/SCRIPTING.md), which is
vendored to `~/.starkit/SCRIPTING.md` beside the Scripts it describes. When this site and
[`src/starkit.gleam`](https://github.com/jcalixte/starkit/blob/main/seed/src/starkit.gleam)
disagree, trust the module: the compiler checks it.

## Requirements

On macOS:

- macOS 14 or later
- `gleam` and `bun` on your `PATH`
- Xcode Command Line Tools (`xcode-select --install`), only to build Starkit yourself

On Linux, a Wayland desktop. Starkit is built for niri, though any compositor that can bind a key to
a command works:

- `gleam`, `bun` and `jq`
- `wl-clipboard`, `wtype` and `libnotify`

## Get it on macOS

From the tap, which installs a notarized build:

```sh
brew install --cask jcalixte/tap/starkit
```

Or [download the zip](https://github.com/jcalixte/starkit/releases/latest) and drag it to
`/Applications`. Either way the app sets `~/.starkit` up the first time it launches: it seeds the
Scripts, builds them, and turns on Start at Login.

## Get it on Linux

Linux has no bar. Each Script gets a key of its own in your compositor, and the Script takes whatever is
on the clipboard as its Input. Only `link` and `youtube` run there for now, because the Linux Shelf
performs `Paste` and `Notify` but none of the other Effects.

```sh
curl -fsSL https://git.apoena.dev/api/v1/repos/julien/starkit/raw/scripts/install-pond.sh | bash
```

It downloads Starkit into a temporary directory, seeds `~/.starkit`, builds the Scripts and puts
`starkit` in `~/.local/bin`. It then binds `youtube` to Super+Alt+Y and `link` to Super+Alt+L inside
the `binds` block of `~/.config/niri/config.kdl`, after saving the old file as
`config.kdl.before-starkit`. If one of those keys is already yours, that binding is skipped and the
installer prints the line to add with a key of your choice. If niri rejects the edited file, the old
one is put back. From a clone, `./scripts/install-pond.sh` does the same without the download.

To use one, copy a URL, put the cursor where the note should go, and press the key. Failures show up
as notifications that expire on their own. To try a Script from a terminal first, add `--dry-run`:
it prints the Effects instead of performing them.

```sh
starkit run youtube https://youtu.be/dQw4w9WgXcQ --dry-run
```

## First launch on macOS

Starkit lives in the menu bar. Its icon turns red when something is wrong, so a failing build shows
up right away rather than the next time you run a Script.

The first time a Script uses `Paste`, macOS asks you to grant Accessibility, because synthesising ⌘V
needs it. `Copy` works without it. The setting is under System Settings → Privacy & Security →
Accessibility → Starkit.

The app turns Start at Login on once. Toggle it from the menu afterwards.

The chord is ⌃⌘K and cannot be changed. If Script Kit, Raycast or Alfred holds the same chord, one
of them fails to register it without any warning. When ⌃⌘K does nothing, quit the other launcher.

## What is already there

Five Scripts are seeded on install. They are yours from then on: a later install never overwrites
them.

| Keyword         | Does                                                              |
| --------------- | ----------------------------------------------------------------- |
| `link`          | Reads a URL's `h1` and pastes `[Title](url)`                      |
| `youtube`, `yt` | Turns a YouTube link into the note a video gets written down as   |
| `clean`         | Kills every running application except the ones on your keep list |
| `work`          | Opens your working day. It ships empty for you to fill in         |
| `personal`      | The same, for everything else                                     |

Read `link.gleam` and `youtube.gleam` before you write anything. Both reach the network and turn
every failure into a readable message.

## Using the bar

⌃⌘K, type a Keyword, press ↩.

| Key               | Does                                                                                |
| ----------------- | ----------------------------------------------------------------------------------- |
| ↩                 | Runs the selected Script, or creates one when nothing matches                       |
| ⌥↩ or ⌃O          | Opens the selected Script in your editor, or writes the one nothing matched         |
| ⌃D, then ⌃D again | Moves a Script and its test to the Trash, naming the files first                    |
| Escape or ⌃⌘K     | Dismisses the bar. A Script already running still finishes and performs its Effects |

Next: [write one](/guide/your-first-script).
