# Minimal

Minimal is a Valley theme: quiet monochrome for writing in Light and Dark. Published as `valley-app/valley-theme-minimal`.

## Decisions

- Monochrome (18 Dec): neutral greys with ink as the accent (`#111111` Light, `#f0f0f0` Dark). Colour appears only where it carries meaning: the `==highlight==` marker, callout titles, status colours and syntax, all muted and at least 4.5:1.
- Panes are separated by tone, never by lines (18 Dec): editor `#ffffff` / `#1b1b1b`, chrome (rail, sidebars, tab strip, status bar) `#f5f5f4` / `#141414`. Every pane, rail, tab, status-bar and inspector border token is transparent; the right sidebar's icon tab bar has no rule. Left and right tab strips must match: if a tab-strip rule is ever added, it runs continuously under the right sidebar too (18 Dec).
- The Icon Rail shares the sidebar tone, its active item the same soft fill as every other active state (18 Dec). A separate, darker rail tone with a raised chip was tried and reverted the same day: do not reintroduce it.
- No indicator bars (18 Dec): no underline under the active tab, Icon Rail or top-bar button, no stripe on tabs, no coloured left border on quotes or callouts. Active and selected states are a soft fill (ink at 7–8%) with title-coloured text or icon; the active tab is the editor colour joining the page.
- Small, consistent radii (18 Dec): 4px controls and rows, 8px code blocks, callouts, quotes and embeds, 6px active-tab top corners; switches stay pill-shaped.
- Typography (18 Dec): Inter for interface, reading and editing; JetBrains Mono for code. Body is 87.5% of the text size (14px at the default 16px; 18 Dec: +1px read oversized) at line height 1.7 in a 700px column; headings are title-coloured, weight 600, stepping 1.6 / 1.35 / 1.15 / 1.05 / 1 / 1em (h6 in the secondary colour), with slight negative tracking on h1/h2.
- Links are ink with a 35% underline; tags and inline code are soft grey chips.
- The theme ships its own icon for every system icon id (18 Dec), registered in `config.json`; `-active` variants only for bookmarks, home, data-hub and panels-menu. Icon language: 24px grid, 1.5 stroke, round caps and joins, outline only, fewest strokes, `rx=2` containers, true circles; active variants tint the body at 25%; `task-*` markers use stroke 1.75 in a 20px `rx=4.5` box. All drawings are original. When the app adds a system icon id, draw it in this style before the next release. Plugin rail icons belong to their plugins.
- Tooltips: a near-black chip in Light, a dark grey chip in Dark, no border in Light.
- Every Light and Dark text pair stays at least 4.5:1 and every control border at least 3:1; recheck both modes after any colour change.
- Everything bundled is redistributable: theme code and artwork are MIT; fonts are Inter and JetBrains Mono under the SIL Open Font License 1.1 with their licence texts in `assets/fonts/`.
- Public files name no other application, theme or author: describe the look, never its origin. Gallery screenshots show only synthetic content.
