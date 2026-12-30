# CLAUDE.md

Color themes for [snow](../snow), an Electron terminal emulator with a git view. Each theme is one
JSON file in the repo root. There is no build step.

## Generating a theme

1. **Get the real palette.** For a port of a known scheme (Nord, Gruvbox, …), look up its published
   hex values; don't recall them from memory. For an original theme, settle the background, the text
   color, one accent and 6–8 hues before filling in keys.
2. **Copy the closest existing theme** and replace its values, keeping the key order. Dark, colorful:
   `tokyonight.json`. Dark, neutral: `obsidian.json`. Light: `rosepine_dawn.json` or
   `theme_light.json`.
3. **Fill in the keys** using the tables below. Palette colors go in verbatim. Derive only what the
   palette lacks (usually diff backgrounds, hover shades and borders) by mixing its own colors.
4. **Run the check** at the bottom of this file, then try the theme in snow.

Rules for the file:

- Name it `lower_snake_case.json`. The filename is the name shown in snow's theme picker, and only
  letters, digits, `_` and `-` are allowed.
- Three sections, all required: `ui`, `git`, `syntax`. Include every key, `git.groups` too. A missing
  key silently falls back to snow's **dark** default, which is most visible in a light theme.
- Values are hex only, 6-digit lowercase by convention. No `rgb()`, names or variables. Avoid alpha:
  many colors are layered on, or mixed with, others.
- 2-space indent, trailing newline, no extra keys (there is no name or author field; snow ignores them).

## What each color applies to

### `ui`: app chrome, home page, dialogs, terminal

| Key | Used for |
| --- | --- |
| `background` | Window, menus, dialogs, home page cards |
| `chrome` | Tab bar and action bar. Usually a step darker than `background`, in light themes too |
| `surface` | Home page backdrop, buttons, inputs, error panels. A small step from `background` |
| `surfaceHover` | Hovered rows and menu items, active tab in a group, count badges |
| `terminalBackground` | Terminal panes, and a diff split beside one. Usually equal to `background` |
| `border` | Default borders and dividers |
| `borderHover` | Hovered or focused borders, dialog buttons |
| `borderStrong` | Strongest border: hovered dialog buttons, focused browser address bar |
| `text` | Primary text, **and the terminal's default foreground** |
| `mutedText` | Secondary text: menu items, details, action bar |
| `faintText` | Tertiary text: paths, subtitles, icons |
| `placeholder` | Input placeholders, empty states, menu labels. The dimmest text |
| `accent` | Hovered buttons, current item, active toggles, home icons, outlines. Mostly used as **text** |
| `success` | Success flashes, approved reviews, passed checks, tabs wanting attention |
| `danger` | Errors, destructive hovers, failed checks, requested changes |
| `snow` | Falling snowflakes on the home page, drawn over `surface`. Near-white in dark themes, pale blue in light ones, where white would vanish |

### `git`: git panel, commit and diff views, file tree, code search

| Key | Used for |
| --- | --- |
| `background` | Git panel and diff view. Also the text on the current find match, which sits on `accent` |
| `panelBackground` | File title bars, hunk headers, search headers |
| `border` | Dividers and file section borders |
| `text` | Body text, and diff code that has no syntax color |
| `strongText` | File names, active tab, headings. Brighter than `text` (darker in a light theme) |
| `accent` | Active tab underline, unseen dot, selected lines, current find match |
| `buttonBorder` / `buttonBorderHover` | Buttons and inputs, resting / hovered, focused or active |
| `muted` | Line numbers, directories, inactive tabs, hunk headers |
| `repo` | Repository name in the panel header |
| `branch` | Branch name and commit refs |
| `track` | Ahead/behind counts, **and untracked files** |
| `dirty` | Uncommitted-change count, modified files, truncation notices |
| `author` | Commit author |
| `hash` / `hashHover` | Commit hashes, line references, folders / hovered links and hashes |
| `tooltipBackground`, `tooltipBorder`, `tooltipText`, `tooltipMuted` | Commit hover tooltip |
| `diffAddBackground` / `diffDeleteBackground` | Full-line tint behind added / deleted code |
| `diffAddGutter` / `diffDeleteGutter` | Gutter, **and the changed words inside a line**, so stronger than the line tint |
| `diffAddText` | `+` counts, staged files, active file actions |
| `diffDeleteText` | `-` counts, conflicted files, destructive file actions |
| `diffHover` | Hovered rows in the file tree, file list and search results |
| `diffSelection` | Selected diff text and search matches, with `text`/`strongText` on top |
| `lanes` | Commit graph columns. See below |
| `groups` | Workspace tab group colors. See below |

`repo`, `branch`, `track`, `dirty` and `author` appear near each other, so keep them distinguishable.
`track`, `dirty`, `diffAddText` and `diffDeleteText` also separate file statuses in one list
(untracked, modified, staged, conflicted) and must be four clearly different colors.

**`lanes`**: use 8 colors. Column `n` takes `lanes[n % length]`, so the first is the main line and
should be the theme's signature color. Nodes get a gradient between adjacent entries, so neighbors
should differ but blend well.

**`groups`**: use 4–6 colors. Each repo or worktree gets one, used for tab group borders and tints and
for repos on the home page and in the workflow manager. Start from `lanes` and drop:

- anything close to `ui.danger`, `ui.success` or a warning amber, since those already signal status;
- near-duplicates, since the colors exist to tell repos apart.

Mute the remaining colors if they look harsh together. When snow runs out it shifts the lightness of
these, so a short clean list beats a padded one.

### `syntax`: code in diffs and code views

This does not affect the terminal. Colors must read on `git.background` and on both diff backgrounds.

| Key | Prism tokens |
| --- | --- |
| `comment` | Comments, prolog, doctype |
| `keyword` | Keywords, at-rules |
| `string` | Strings, chars, attribute values |
| `number` | Numbers, booleans |
| `function` | Function names |
| `className` | Class and type names |
| `variable` | Variables, builtins, parameters. Usually equal to `git.text` |
| `constant` | Constants, symbols |
| `operator` | Operators, entities, URLs |
| `punctuation` | Brackets, commas. Usually muted |
| `tag` | Markup tags, CSS selectors, namespaces |
| `attrName` | Attribute names, object and CSS properties |
| `regex` | Regular expressions |

For a port, follow the scheme's official editor mapping.

### Not themeable

The terminal's cursor and 16 ANSI colors, its search highlights, and the welcome tour's primary button
are fixed in snow. The warning amber is derived from `ui.background`. Don't invent keys for them.

## Contrast targets

WCAG ratios against the section's `background`, unless noted. These are goals: some existing ports go
lower to stay faithful to their palette, the light ones especially.

| Colors | Target |
| --- | --- |
| `text` | 7+ |
| `mutedText`, `accent`, `success`, `danger` | 4.5+ |
| `faintText`, `git.muted`, `syntax.comment` | 3–4 |
| `placeholder` | 2.3–3, below `faintText` |
| `lanes`, other `syntax` colors | 3+, ideally 4.5+ |
| `diffAddText` / `diffDeleteText` on their diff backgrounds | 4+ |
| Diff line backgrounds | About 1.1–1.3: a tint, not a block of color |
| Diff gutters | Dark themes 1.3–2.0, light 1.2–1.3 |

In a light theme, accents from a dark palette are usually too pale; use the scheme's light variant or
darken them. Hover and selection shades go darker than the background, not lighter.

## Check

Compares a theme's keys with `obsidian.json`, validates its colors and prints contrast ratios. Run it
in Bash with the theme's filename at the end:

```bash
node -e '
const fs = require("fs")
const load = (f) => JSON.parse(fs.readFileSync(f, "utf8"))
const t = load(process.argv[1]), ref = load("obsidian.json")
let bad = 0
const fail = (m) => { bad++; console.log("ERROR", m) }
for (const s of new Set([...Object.keys(ref), ...Object.keys(t)])) {
  const a = ref[s] ?? {}, b = t[s] ?? {}
  for (const k of Object.keys(a)) if (!(k in b)) fail(`missing ${s}.${k}`)
  for (const k of Object.keys(b)) {
    if (!(k in a)) fail(`unknown ${s}.${k}`)
    else if (Array.isArray(a[k]) !== Array.isArray(b[k])) fail(`wrong type ${s}.${k}`)
    else if ([b[k]].flat().length === 0) fail(`empty ${s}.${k}`)
    for (const c of [b[k]].flat()) if (!/^#[0-9a-f]{6}$/.test(c)) fail(`bad color ${s}.${k}: ${c}`)
  }
}
if (bad) process.exit(1)
const lum = (h) => [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16) / 255)
  .map((c) => (c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4))
  .reduce((n, c, i) => n + c * [0.2126, 0.7152, 0.0722][i], 0)
const ratio = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p); return ((x + 0.05) / (y + 0.05)).toFixed(1) }
const show = (n, c, bg) => console.log(ratio(c, bg).padStart(5), n)
const { ui, git, syntax } = t
for (const k of ["text", "mutedText", "faintText", "placeholder", "accent", "success", "danger"]) show(`ui.${k}`, ui[k], ui.background)
for (const k of ["text", "strongText", "muted", "repo", "branch", "track", "dirty", "author", "hash"]) show(`git.${k}`, git[k], git.background)
for (const k of ["Add", "Delete"]) {
  show(`diff${k}Text on its background`, git[`diff${k}Text`], git[`diff${k}Background`])
  show(`diff${k}Background`, git[`diff${k}Background`], git.background)
  show(`diff${k}Gutter`, git[`diff${k}Gutter`], git.background)
}
git.lanes.forEach((c, i) => show(`lanes[${i}]`, c, git.background))
for (const k of Object.keys(syntax)) show(`syntax.${k}`, syntax[k], git.background)
' my_theme.json
```

## Trying it in snow

Copy the file to `~/.config/snow/themes/` and choose it in the home page's theme picker. Edits to the
installed copy hot-reload. Look at the home page, a diff with added and deleted lines, the commit
graph, and several tab groups.

Once pushed, anyone can install it with:

```
snow theme https://github.com/msnadms/snow-themes/blob/main/my_theme.json
```

Add `--force` to replace an installed theme of the same name.

## If snow changes

The source of truth is `../snow`: `src/main/theme.ts` (keys, defaults, validation),
`src/renderer/src/themeStore.ts` (keys to CSS variables) and `src/renderer/src/assets/styles/*.css`
(where each variable is used). When a key is added there, add it to every theme here and to the tables
above.
