# Ditty

[中文](README.md) | **English**

**The Mac version of [Ditto](https://sabrogden.github.io/Ditto/)** — an unofficial, native macOS clipboard manager that looks and works like the Windows original.

<img src="docs/screenshot.png" width="365" alt="The Ditty popup: a list of saved clips with a search box underneath">

Ditty saves everything you copy and lets you paste any of it back later. Press the hotkey, pick a clip (or type to search), press Enter.

> **Status: early release.** It works for daily use on the author's Mac, but it is new. Please [open an issue](../../issues) if something breaks.

A personal project maintained by [bianzuilun](https://github.com/bianzuilun). Not affiliated with or endorsed by Ditto — a separate native macOS clipboard manager.

## Features

- Saves text, rich text, HTML, images and files copied in Finder
- Popup at the text caret (or mouse cursor) with Ditto's default look, plus a dark theme
- Search as you type, with matches highlighted
- Paste with Enter, paste as plain text with Shift+Enter, paste clips 1–10 with ⌘1–⌘0
- Paste Special: upper/lower case, capitalize, sentence case, camel case, slugify, remove line feeds, trim, and more
- Groups, sticky clips, and "never auto delete"
- Clip properties, including editing a clip's text
- Keeps the last 500 copies by default, with optional expiry in days
- Skips copies that password managers mark as confidential
- Interface in 15 languages (see below), chosen automatically from your system language
- Everything stays on your Mac, in a SQLite database under `~/Library/Application Support/Ditty`

Not here yet, compared with Ditto: network sync ("Friends"), import/export (including importing a Ditto database), per-clip global hotkeys, and the clip compare tool.

## Install

With [Homebrew](https://brew.sh):

```sh
brew install --cask 20101997/tap/ditty
```

Or by hand:

1. Download **Ditty.zip** from the [latest release](https://github.com/20101997/Ditty/releases/latest) and unzip it.
2. Drag **Ditty.app** into your Applications folder and open it.
3. macOS will refuse the first time, because Ditty is not signed with a paid Apple developer certificate. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the message about Ditty.

A 〃 icon appears in the menu bar. Ditty runs on macOS 13 or later, on both Apple Silicon and Intel Macs.

If you prefer the Terminal, this does the same as step 3 (the Homebrew install does it for you):

```sh
xattr -dr com.apple.quarantine /Applications/Ditty.app
```

### Build it yourself

You need Apple's Command Line Tools (`xcode-select --install`); full Xcode is not required.

```sh
git clone https://github.com/20101997/Ditty.git
cd Ditty
./build.sh --install
```

### Let Ditty paste for you

To paste into other apps, Ditty has to press ⌘V on your behalf, and macOS only allows that with your permission: turn on **Ditty** under **System Settings → Privacy & Security → Accessibility**.

Without it, choosing a clip still puts it on the clipboard; you press ⌘V yourself.

macOS ties this permission to the exact build, so you have to turn it on again after installing a new version: remove Ditty from the list and add it back. (If you build it yourself, setting `SIGN_ID` to a signing identity when running `build.sh` avoids that.)

## Using it

| Key | What it does |
|---|---|
| `⌃` + `` ` `` | Open Ditty (change it in Options → Keyboard Shortcuts) |
| `↩` | Paste the selected clip |
| `⇧↩` | Paste as plain text |
| `⌘1` – `⌘0` | Paste clip 1 – 10 |
| `↑` `↓` | Move through the list (hold `⇧` to select several) |
| `⌘⌫` or `⌦` | Delete the selected clips |
| `⌘C` | Copy to the clipboard without pasting |
| `F3` | Show the whole clip |
| `F7` | New group |
| `⌥↩` | Clip properties |
| `⎋` | Clear the search, then close |

Right-click a clip, or click `···`, for everything else. Click the menu bar icon to open Ditty; right-click it for Options and Exit.

## Interface languages

Ditty speaks 15 languages, listed in Options → General → Language with their native names:

English · 简体中文 · हिन्दी · Español · Français · العربية · বাংলা · Português · Русский · اردو · Bahasa Indonesia · Deutsch · 繁體中文 · 日本語 · 한국어

- **By default Ditty follows your system language** ("System Default"): macOS picks the best match among the bundled translations every launch. Selecting a language in Options pins it.
- Arabic and Urdu switch the interface to right-to-left layout automatically.
- Translations live in `Resources/<code>.lproj/Localizable.strings`, one table per language; English strings double as the lookup keys, so a missing entry falls back to English. After adding or editing a language, run `python3 scripts/validate_l10n.py` to check keys and printf-style placeholders against English.

## Support

- GitHub: https://github.com/bianzuilun/Ditty
- Feedback: https://github.com/bianzuilun/Ditty/issues

Everything you copy stays on your Mac. Ditty never sends it anywhere.

Clipboard data stays on your Mac and is not uploaded.

## License

[GPL-3.0](LICENSE).
