# moarchy-store

> **Archived.** moarchy-store is no longer developed. It has been replaced by
> [App Finder](https://github.com/SimonSchubert/app-finder), which lists the AUR
> apps that were tested on a phone-sized screen and installs them with yay:
> `yay -S app-finder`. The `moarchy-store-git` AUR package has been submitted
> for deletion.

A curated store of Linux phone apps that **actually fit a small screen**.

<p align="center">
  <img src="docs/screenshots/store-home.png" width="31%" alt="The front page: a three-across grid of category tiles, each an accent glyph over the category name, with Editor's Choice beginning below it">
  <img src="docs/screenshots/store-category.png" width="31%" alt="The Chat category: a back arrow, the title with 4 of 9 installed underneath, then one row per app with a rounded icon tile, a one-line note on why it works on a phone, and a green tick where it is already installed">
  <img src="docs/screenshots/store-detail.png" width="31%" alt="Foliate's page: a large icon, its summary, chips for category, toolkit and the device it was tested on, then Open and Remove side by side, with the screenshots beginning immediately below them">
</p>

<p align="center"><em>Shot in the omarchy-mobile VM at 360×720. The palette is
not the app's own — it is read from the active Omarchy theme, here
tokyo-night.</em></p>

`pacman -Ss` already lists every package. What it cannot tell you is which of
them survive 360×720 logical pixels and 2 GB of RAM. That judgement is the whole
point of this app.

Built for [mobileomarchy](https://github.com/SimonSchubert/mobileomarchy) on a
PinePhone, but nothing in it is specific to that: it is useful on Phosh, Plasma
Mobile, postmarketOS, or any Arch-based phone.

## What it does

- Browse curated apps by category, with a note on *why* each one works
- Opens on a grid of the categories rather than on the catalogue, and on ten
  picks worth starting with
- See installed state, version and download size, read live from the system
- Install, open and remove, from the app, by touch
- Marks which entries were verified on real hardware and which are suggestions
- Says what an app costs you: not the package's own size, but the dependency
  stack it drags onto a GNOME-adjacent image. Tuba is Mastodon for 1.6 MB
  where Tokodon is 108 MB of KDE Frameworks, and the store says so
- Warns you when an app will not follow your theme, which on this image means
  every Kirigami and Qt app, because it ships a GTK template and no Qt one
- Takes its palette from the active Omarchy theme, so it matches the shell
  around it rather than shipping a look of its own

## Editor's Choice

<p align="center">
  <img src="docs/screenshots/store-picks.png" width="45%" alt="The Editor's Choice section: a heading, a line saying each pick was measured at 360px and follows your theme, then a card per app with its icon, name and one-line summary">
</p>

The front page is a grid of categories — a glyph and a name, nothing to read
before you can use it — and underneath it about ten apps marked `featured =
true` in the catalogue. It is the store saying *start here*,
so the bar is higher than being listed: measured as `fits` at 360×674, `themed
= "yes"`, run on a device, and cheap enough that installing it is not a
decision. One app per job — two music players on that shelf would mean neither
was the answer.

`scripts/lint-catalogue.py` enforces the measurable half of that and refuses a
pick that was never measured, because the sentence under the heading is a claim
made to everybody who opens the app. The rest is judgement, and judgement is
what a PR is for.

## Grouped by what you came for

Apps are grouped by what you came looking for — Chat, Reading, Time, Security,
Games — not by what they are built with. What they are built with still decides
most of what the store can tell you about them: **libadwaita** (GNOME) and
**Kirigami** (Plasma Mobile) are the two families designed for phone widths, and
Kirigami apps run fine as ordinary Wayland clients, no KDE session needed.

The difference shows up twice, and it is measured rather than assumed. In price,
because a Kirigami app on a GNOME-adjacent image pays for the whole KDE stack
before it draws anything. And in looks, because the image renders a GTK template
on every theme change and has no Qt equivalent — so a Kirigami app keeps its own
colours no matter what theme you set, and the store says so on its page.

## Two kinds of app, one list

An entry is either a **package** from the Arch repos or an **Omarchy shell
plugin** — a git repo of QML that `omarchy-shell` loads into its own process.
They sit in the same categories, answer the same search and use the same detail
page, because someone looking for a notes app does not care which mechanism
delivers it.

Installing a plugin does three things: `omarchy plugin add` clones and validates
it, `omarchy plugin enable` loads it, and the store writes a `.desktop` entry so
it appears in the app drawer. That last step is what the word *app* is doing
here — the drawer lists desktop entries, not plugins, so without one a plugin
can only be opened from a keybinding, which is no use on a device with no
keyboard.

Two things are worth knowing before installing one:

- **A plugin runs unsandboxed inside your shell.** It needs no password because
  it needs no privilege — it can already do anything you can. The detail page
  says so above the button, because the store passes `--yes` to the command that
  would otherwise have asked.
- **Most of the marketplace cannot work here, and that is our bar's fault.**
  2087 of the 2410 plugins listed on plugins.omarchy.org are bar widgets, and
  mobileomarchy replaces Omarchy's widget-hosting bar with one sized for 360px
  that hosts none. Of the rest, most import `Quickshell.Hyprland` or call
  `hyprctl`, and this runs on Sway. `catalogue.toml` records the sweep.

## Install

```bash
yay -S moarchy-store-git
```

## The catalogue is the allowlist

Installing packages needs root, which is a genuine privilege surface. The design:

- The polkit action does **not** point at pacman. It points at
  `/usr/lib/moarchy-store/moarchy-store-helper`.
- The helper refuses any package not named in
  `/usr/share/moarchy-store/catalogue.toml`, and refuses to run at all if that
  file is not root-owned and non-world-writable.
- Package names are validated against `^[a-z0-9][a-z0-9@._+-]*$` before use, and
  pacman is exec'd with an argument list — never a shell.

So authenticating grants *"install one of these curated apps"*, not *"install
anything"*. If the action pointed at pacman directly, one authentication would
let a user install a package with a setuid binary or an install hook — a
straightforward local privilege escalation.

The consequence, deliberately accepted: **adding an installable app requires a
package update**, because it means editing a root-owned file. A catalogue
fetched over the network could not be trusted as an allowlist.

Plugins are outside all of this, and it is worth being exact about why. They
install into your own `~/.config/omarchy/plugins`, need no privilege, and never
reach the helper — so the helper's allowlist deliberately excludes them, and a
plugin id like `shell.settings` is a legal package name that must never leak
into it. What the catalogue gives a plugin is **curation, not a boundary**: it
fixes the git URL the store will clone, and the store checks that the cloned
repo declares the id the catalogue named before enabling it. Nothing stops you
running `omarchy plugin add` yourself, and nothing here pretends otherwise.

## Adding an app

Send a PR editing `catalogue.toml`:

```toml
[[app]]
pkg      = "foliate"
name     = "Foliate"
category = "Reading"
toolkit  = "libadwaita"   # libadwaita | kirigami | gtk | qt | tui
summary  = "E-book reader. One of the best things about having a Linux phone."
tested   = "pinephone-a64"   # or "" if you have not run it on a device
featured = true              # optional: put it on the front page's shelf
```

Keep `summary` under 80 characters. It is the line under the app's name on its
own page, where about 80 is two lines, and everything past them pushes Install
further below the fold — `scripts/lint-catalogue.py` warns when you go over.

Everything else an entry can carry lives in **`metadata.toml`**, keyed by the
same name: the description, what the app supports, what it costs, whether it
follows the theme, and the screenshots. All of it optional — delete the file
and the store renders exactly as it did before it existed. It is a separate
file because `catalogue.toml` is the allowlist and root parses it; prose and
screenshots have no business in there.

```toml
[foliate]
subtitle    = "Read e-books in style"      # upstream's own one-liner
description = "..."                         # ours, not upstream's marketing
features    = ["EPUB", "Mobi", "FB2"]      # rendered as chips
cost_pkgs   = 1
cost_mb     = 3.15
adaptive    = "fits"                        # fits | tight | clipped | no-window
themed      = "yes"                         # yes | no | partial
measured    = "omarchy-mobile-vm 2026-09-12"
shots       = ["foliate-dark.png", "foliate-light.png"]
```

You do not have to write those by hand. `.claude/skills/catalogue-sweep` runs
the whole loop — find candidates, measure each one at 360×674 in the VM,
screenshot it in a dark and a light theme, and write the entry — and
`sweep/verdicts.toml` records every app ever examined, including everything
rejected and why, so the next sweep does not pay to discover the same thing
twice.

A shell plugin instead:

```toml
[[app]]
source   = "plugin"
id       = "yordanbuilds.jot"           # must match the repo's manifest.json
repo     = "https://github.com/yordanbuilds/jot.git"
name     = "Jot"
category = "Notes"
toolkit  = "quickshell"
summary  = "Quick capture: one thought, appended to an inbox file."
icon     = "document-new-symbolic"      # generic: plugins ship no icon theme
tested   = ""
```

`tested` is not decoration. An empty value renders as *"Not yet tested on a
device"* — a suggestion. A device string is a claim someone can hold you to.

For a plugin, three more things have to be true before it is worth proposing:

1. Its manifest `kinds` must include `overlay`, `panel` or `menu` — a bar widget
   has nowhere to draw, a bare service has nothing to open.
2. It must not import `Quickshell.Hyprland`, or shell out to `hyprctl` for
   anything beyond `decoration:rounding` and `general:gaps_out`, the only two
   options mobileomarchy's shim answers.
3. **If it takes text, it must take it through a real `TextInput`, `TextField`
   or `TextEdit`.** A plugin that catches raw keys with `Keys.onPressed` and
   assembles the string itself never requests text input, so the on-screen
   keyboard has nothing to respond to and never rises. That plugin is unusable
   here no matter how well it draws — which is not a thing any static check
   catches, and is why `tested` exists.

There is a fourth thing worth checking on hardware, still open: every plugin
here sits on `WlrLayer.Overlay`, while the keyboard sits on `Top`. An Overlay
surface draws over the keyboard, and a full-screen scrim will swallow the taps
meant for it. `mobileomarchy.drawer` avoids this by living on `Top` and
reserving space for the keyboard instead.

## Style

This store is one of three programs that draw the moarchy phone's UI, and it is
the only one that is not Qt — the shell is quickshell/QML plugins, the keyboard
is a standalone Qt app. They cannot share code, so what they share is one
contract and one palette:

- **[moarchy `docs/style.md`](https://github.com/SimonSchubert/moarchy/blob/main/docs/style.md)**
  — the type roles, the six colour roles, the four radii and the 44px
  touch-target floor. §H is the part that binds this repo, restated in
  toolkit-neutral terms: 44 logical px applies to a `Gtk.Button` exactly as it
  applies to a QML `MouseArea`, and 360 logical px is the width to design at
  first rather than scale down to.
- `moarchy_store/theme.py` is this repo's end of it. It reads the palette from
  the theme `omarchy-theme-set` stages at
  `~/.local/state/omarchy/current/theme/colors.toml` and injects it as a
  stylesheet, and it degrades to stock libadwaita when that file is absent —
  themed by its presence, never broken by its absence. The style doc cites it
  as the behaviour for a new surface to copy.

## Requirements

`python`, `python-gobject`, `gtk4`, `libadwaita`, `polkit`, `pacman` — all of
which a GNOME-adjacent phone image already has. Plugin entries additionally need
the `omarchy` CLI on `PATH`; without it those rows still browse, and only the
install button reports it is missing.

## License

MIT
