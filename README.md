# Monokai Pro for T3 Code

A [T3 Code](https://t3.codes) theme built strictly from the official **Monokai Pro** (default Pro filter) and **Monokai Pro Light** (Filter Sun) palettes — zero non-official base hex colors across all dark roles, light roles, chart variables, and code block overrides.

## Install

Copy [`monokai-pro.json`](monokai-pro.json) into your T3 Code themes directory:

- **Windows:** `%USERPROFILE%\.t3\userdata\themes\monokai-pro.json`
- **Linux / macOS:** `~/.t3/userdata/themes/monokai-pro.json`

Then select **Monokai Pro** in T3 Code's Appearance settings.

## Palette

Every base color in `colors`, `variants.light`, and `css` comes straight from the official palettes (translucent state tints use 5%–20% alpha over those same hex values):

| Layer | Dark (Pro) | Light (Sun) |
|---|---|---|
| Deepest chrome / border (`dark2`) | `#19181a` | `#e0dad9` |
| Chrome / sidebar / toolbar / panels (`dark1`) | `#221f22` | `#ede7e5` |
| Canvas / terminal / inputs | `#2d2a2e` | `#faf4f2` (raised `#fefaf9`) |
| Dimmed ladder (`dimmed5`–`dimmed1`) | `#403e41`, `#5b595c`, `#727072`, `#939293`, `#c1c0c0` | `#d3cdcc`, `#bfb9ba`, `#a59fa0`, `#918c8e`, `#706b6e` |
| Primary text | `#fcfcfa` | `#29242a` |
| Accent 1 (pink / red) | `#ff6188` | `#e14775` |
| Accent 2 (orange) | `#fc9867` | `#e16032` |
| Accent 3 (yellow / amber) | `#ffd866` | `#cc7a0a` |
| Accent 4 (green) | `#a9dc76` | `#269d69` |
| Accent 5 (cyan) | `#78dce8` | `#1c8ca8` |
| Accent 6 (purple) | `#ab9df2` | `#7058be` |

## Design details & updates

- **Official surface layering (dark):** Borders use `dark2` (`#19181a`), chrome/sidebar/toolbar/surfaces/overlays/user message bubbles use `dark1` (`#221f22`), canvas/terminal/inputs/chrome controls use `background` (`#2d2a2e`), and buttons/borders/secondary pills use `dimmed5` (`#403e41`) with `dimmed4` (`#5b595c`) hover.
- **Official surface layering (light):** `terminalBackground` matches `canvas` (`#faf4f2`), user message bubbles use `#ede7e5`, and controls inside chrome step cleanly back to `#faf4f2`.
- **Contrast (WCAG):** Uses higher-contrast steps from the official neutral ladder while preserving visual hierarchy:
  - Dark `sidebarForeground` `#c1c0c0` (`8.99:1`) vs `sidebarMutedForeground` `#939293` (`5.26:1`) on `#221f22`
  - Dark `text` on `canvas` / `terminalBackground` (`13.79:1`)
  - Light `messageForeground` `#29242a` on `#ede7e5` (`12.44:1`), `mutedForeground` / `textMuted` `#706b6e` on `#faf4f2` (`4.80:1`), `sidebarForeground` `#29242a` (`12.44:1`) vs `sidebarMutedForeground` `#706b6e` (`4.27:1`) on `#ede7e5`
- **Charts:** Sets `--chart-1` through `--chart-6` to the six official accents for both dark and light modes.
- **Syntax highlighting note:** T3 Code themes customize UI color roles and CSS rather than TextMate grammars, so code blocks (`.chat-markdown-codeblock` / `.shiki`) are remapped via inline `span[style*=...]` selectors to the exact official Monokai Pro accents (with italicized comments and orange italicized tokens). This is a close approximation of the official VS Code theme rather than a full TextMate scope grammar.

## License

MIT — color palette credit to [Monokai Pro](https://monokai.pro/) by Wimer Hazenberg.
