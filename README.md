<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Minimal</h1>

<p align="center">
  Quiet monochrome for writing: panes set apart by tone instead of lines, ink text in Inter, colour only where it means something, in Light and Dark.
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvalley-app%2Fvalley-theme-minimal%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/valley-app/valley-theme-minimal?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://github.com/valley-app.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/valley-app">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A style guide note in reading view, with headings, a checklist, a table, a quote, a tip and a code block, beside the file tree.">
</picture>

## Ink on a quiet page

Notes are set in Inter at a line height of 1.7 in a 700px column, with headings in ink at weight 600 and links in ink with a soft underline. Colour appears only where it carries meaning: the highlight, callout titles, status colours and code. Tags and inline code are soft grey chips.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same note in editing mode, showing its checklist, table and code block as Markdown.">
</picture>

In editing mode the Markdown stays calm, code is set in JetBrains Mono on a soft fill, and the caret and checked boxes are ink.

## Tone instead of lines

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week of studio events in the Calendar, laid out as an hour grid beside the agenda.">
</picture>

Calendar and every other plugin page take the same two tones: the page and the surrounding panes differ only in shade, with no rules between them. Active items get a soft fill instead of bars or borders, and the active tab joins the page.

## Light and Dark, nothing to set up

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/settings.png">
  <img src="gallery/light/settings.png" alt="The Themes page in Settings with this theme applied and its own outline icons in the navigation.">
</picture>

Light is ink on white, Dark is light grey on near-black. The theme follows Valley's Light and Dark appearance, which you switch in the status bar, has no options of its own and brings a thin outline drawing for every system icon.

## What the theme includes

- **Icons.** Every system icon redrawn for the theme: 335 icons in `assets/icons/`, thin outlines with round caps and joins.
- **Details.** Corners of 4px on controls and rows, 8px on code blocks, callouts, quotes and embeds, 6px on the active tab's top; switches stay pill-shaped. No indicator bars and no coloured left border on quotes or callouts. Primary buttons are ink, and tooltips are a near-black chip in Light and a dark grey chip in Dark.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Page | `#ffffff` | `#1b1b1b` | Note page |
| Elevated | `#ffffff` | `#232323` | Menus, modals, inputs |
| Chrome | `#f5f5f4` | `#141414` | Icon Rail, sidebars, tab strip, status bar |
| Code | `#f6f6f5` | `#171717` | Code blocks |
| Ink | `#111111` | `#f0f0f0` | Headings, bold, links, accent, primary buttons |
| Text | `#2a2a2a` | `#d4d4d4` | Body text |
| Secondary | `#5f5f5f` | `#a3a3a3` | Secondary text, sixth-level headings |
| Tertiary | `#6e6e6e` | `#8f8f8f` | List markers, placeholders, code comments |
| Control border | `#8c8c8c` | `#6e6e6e` | Inputs, checkboxes, switch tracks |
| Highlight | `#fdeea0` | `#f2d65c` at 24% | `==highlight==` background |
| Blue | `#3f5f86` | `#8fb0d6` | Info callouts, types in code |
| Green | `#3d6b4a` | `#8fbf98` | Tips, success, strings in code |
| Amber | `#8a5a12` | `#d8b06a` | Warnings, numbers in code |
| Red | `#a3383a` | `#e08a86` | Danger, deletions |

## Fonts

- **Inter** (interface, reading and editing; regular, italic, medium, semibold, bold and bold italic) — SIL Open Font License 1.1, text in `assets/fonts/inter-ofl.txt`.
- **JetBrains Mono** (code; regular and bold) — SIL Open Font License 1.1, text in `assets/fonts/jetbrains-mono-ofl.txt`.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on the note page | 14.35:1 | 11.62:1 |
| Tertiary text on the sidebar | 4.67:1 | 5.69:1 |
| Control borders on the note page | 3.36:1 | 3.37:1 |

Body text meets 4.5:1 in both modes.

---

## About this repository

- `manifest.json` defines the theme identity: id `minimal`, name, version, description and author.
- `config.json` declares the bundled fonts (eight WOFF2 files in `assets/fonts/`) and registers the icon set: 331 system icon ids, drawn as 335 SVG files in `assets/icons/` because bookmarks, home, data-hub and panels-menu also have an active variant.
- `theme.css` holds the whole look as Valley design tokens scoped to `[data-design-theme='minimal']`, with one block for Light and one for Dark.
- `icon.svg` is the theme's icon in Valley; `gallery/icon.svg` is the header tile of this page.
- `SHOWCASE.md` and `gallery/` are the Community and website previews; `tests/showcase/shots.json` lists the four gallery shots.
- `community.json` carries the Community listing metadata.

## Installation

Download [this repository](https://github.com/valley-app/valley-theme-minimal), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
