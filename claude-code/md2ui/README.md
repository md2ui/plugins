# md2ui

md2ui shows Claude's answers as UI in a native window on your computer and returns your
clicks to Claude. An answer is plain Markdown: md2ui groups it into cards, rows, charts and
controls and draws them with a theme you choose. A link or an action in the window does
nothing until you click it, and a click comes back to Claude as a sentence, never as a
command. The plugin also gives Claude the authoring tools to check an answer and preview it
before showing it.

md2ui is experimental: anything may change between 0.x releases.

## What it needs

- [uv](https://docs.astral.sh/uv/), which runs md2ui, and Python 3.13 or later (uv fetches
  one when none is installed).
- A desktop session: the window is a native window, so the plugin works where Claude Code
  runs on your own computer, not in a hosted or web conversation.
- On Linux, the system libraries md2ui's renderer loads (libEGL, libGL and fontconfig); on
  Debian or Ubuntu: `sudo apt install libgl1 libegl1 libfontconfig1`.

## Install

```
/plugin install md2ui --marketplace md2ui/plugins
```

On Claude Code before 2.1.275, add the marketplace first:

```
/plugin marketplace add md2ui/plugins
/plugin install md2ui@md2ui
```

## What it provides

| Part | What it does |
|---|---|
| MCP server `md2ui` | Opens the window, shows Claude's answers in it and returns your clicks and the messages you type into it. Also checks and previews an answer |
| Skill `md2ui` | Tells Claude to answer through the window when you ask for it |
| Skill `setup` (`/md2ui:setup`) | Fetches the font files a custom theme names that md2ui cannot fetch itself. You run it yourself; it asks before each download |
| `PreToolUse` hook | The window's working line: a short label of each tool call while Claude works |

## Options

Set with `/plugin configure` or in `/config`:

| Option | Default | Effect |
|---|---|---|
| THEME.md (`theme`) | empty | The theme the window and previews draw with. Empty uses a `THEME.md` in the project's folder, else md2ui's default theme |
| Working line (`working_line`) | on | While Claude works, the window shows a label of each tool call: a Bash call's description, else the tool's name and a file's name, never a command or a path. Off shows only the working animation |

## A custom theme and its fonts

A theme is a folder: its `THEME.md`, and the font files it uses beside it. Point the
THEME.md option at that `THEME.md`, and md2ui finds the fonts in the folder, wherever
Claude Code was started.

```
my-theme/
  THEME.md
  fonts/
    WorkSans-Regular.ttf
    WorkSans-Bold.ttf
```

In `THEME.md`, list each font file under `## Fonts`, by its path from the theme's folder,
and name its family in a text style's `Font Name`:

```md
## Fonts
- fonts/WorkSans-Regular.ttf
- fonts/WorkSans-Bold.ttf

## Text Styles
Text
- Font Name: Work Sans
```

- **`Font Name` is the family name inside the font file**, as a font viewer shows it
  (`Work Sans`), not the file's name. Capitals don't matter.
- **One file for each weight you use.** A weight with no file of its own draws in the
  nearest weight listed, so a bold heading with only the regular file looks regular. A
  missing italic is slanted from the upright face.
- **`.ttf` and `.otf` files only.** md2ui skips `.woff` and `.woff2`, the formats websites
  serve; [Google Fonts](https://fonts.google.com) offers `.ttf` downloads.
- **A font installed on your computer needs no file**: name its family in `Font Name` and
  leave it out of `## Fonts`. The theme then draws that font only on computers that have
  it installed, so a theme you share should carry its font files.
- **A file path that starts with `/`, or an `https://` URL**, is used as written; md2ui
  downloads a URL once, into `~/.cache/md2ui/fonts`.

A family md2ui can't find draws in the default face, without an error. To check a theme,
ask Claude to preview an answer with it, or run `/md2ui:setup`: it reports each font file
the theme lists that isn't there, and offers to fetch it from Google Fonts into the
theme's folder, asking before each download.

The full theme reference is md2ui's
[THEME_GUIDE.md](https://github.com/md2ui/md2ui/blob/main/THEME_GUIDE.md).

## What it runs, sends and fetches

Everything md2ui does stays on your computer, except the downloads listed here.

**What it runs.** The MCP server and the hook run the published md2ui package from PyPI,
pinned to one release: `uvx --from md2ui==0.1.0a4`. The package's source is public at
[github.com/md2ui](https://github.com/md2ui). The plugin bundles no code of its own.

**Local only.** The server talks to the window over a WebSocket on `127.0.0.1`. The hook
sends its label of each tool call to that same local address, and nowhere else. md2ui
collects no telemetry. It keeps downloaded fonts and pictures in `~/.cache/md2ui`, and the
window's address and its screenshots in your system's temporary folder; it writes anything
else, such as a screenshot or the answer's Markdown, only when you ask the window to save it.

**Downloads.**

| When | From | What, and where it goes |
|---|---|---|
| The first start, and each new release | `pypi.org`, `files.pythonhosted.org` | The md2ui package and its dependencies, through uv, into uv's cache |
| The first start, when no Python 3.13 is installed | `github.com`, `*.githubusercontent.com` | A Python build, through uv |
| The first time the window draws with a font | `fonts.gstatic.com`, `github.com`, `raw.githubusercontent.com` | The fonts md2ui's own lock names, each checked against its hash, into `~/.cache/md2ui/fonts` |
| An answer contains a picture with an `http(s)` URL | The host that URL names | The picture, so the window can draw it. Claude writes these URLs; the window fetches them as a browser would |
| A theme names a picture or font by `http(s)` URL | The host that URL names | The theme's background or font |
| You run `/md2ui:setup`, and approve each download | `fonts.google.com`, `fonts.gstatic.com` | Font files your custom theme names, saved beside the theme |

**Clicks.** A link in the window opens in your browser or mail app only when you click it.

## Source and license

The plugin's repository is [github.com/md2ui/plugins](https://github.com/md2ui/plugins),
and md2ui's home is [md2ui.org](https://md2ui.org). Both are MIT licensed.
