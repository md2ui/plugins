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

## What it runs, sends and fetches

Everything md2ui does stays on your computer, except the downloads listed here.

**What it runs.** The MCP server and the hook run the published md2ui package from PyPI,
pinned to one release: `uvx --from md2ui==0.1.0a3`. The package's source is public at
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
