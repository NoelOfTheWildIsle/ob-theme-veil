# Veil

**Veil** is an atmospheric, frosted-glass theme for [Obsidian](https://obsidian.md/) with offline embedded alpine landscapes, layered translucent surfaces, Shiki-inspired syntax highlighting, and thoughtful desktop and mobile ergonomics.

## Preview

### Light Mode

![Veil Light Mode](./screenshots/light.png)

### Dark Mode

![Veil Dark Mode](./screenshots/dark.png)

## Features

- **Offline Embedded Landscapes**: Bundles custom 2048×1792 WebP artwork for both Light and Dark modes directly inside `theme.css`—zero external network requests.
- **Stationary Atmospheric Canvas**: Anchors the landscape beneath `.workspace-split.mod-root` with balanced `--veil-opacity` scrims while keeping stacked tabs, PDFs, Canvas, and sidebars crisp and unobstructed.
- **Layered Frosted-Glass Surfaces**: Translucent `backdrop-filter` glass across floating root tab pills, file headers, status bar, editorial gradient blockquotes, callouts, uniform-header tables, frosted Mermaid diagram cards, frontmatter properties, and desktop overlays (without double-blurring nested blocks).
- **Shiki-Inspired Syntax Highlighting**: Harmonized light and dark token palettes mapped across both Reading View (Prism) and Live Preview (CodeMirror 6).
- **Thoughtful Readability Details**: Salient warm highlighter marks (`==highlight==`), non-breaking tag pills (`white-space: nowrap` for CJK and hyphenated tags), and cleanly aligned Live Preview quotes.
- **Style Manager Integration**: Exposes a single shared **Custom background image** setting (`--veil-custom-image`) for both light and dark modes when the community [**Style Manager**](https://github.com/emarpiee/obsidian-style-manager) plugin is enabled. No plugin is required to use the theme.
- **Mobile & Tablet Adaptation**: Preserves Obsidian's native floating mobile navigation and safe-area insets, recenters the landscape for portrait phone screens, and replaces heavy per-block blurs on mobile with smooth translucent cards.
- **Accessible Fallbacks**: Automatically disables artwork, translucency, and backdrop blurs under `prefers-reduced-transparency: reduce` or `forced-colors: active`.

## Installation

### From Obsidian Community Themes *(pending review)*

1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Veil** and select **Install and use**.

### Manual Installation

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/keqing996/ob-theme-veil/releases/latest).
2. Place both files inside `<YourVault>/.obsidian/themes/Veil/`.
3. Open **Settings → Appearance → Themes** and select **Veil**.

## Customization

### Style Manager

With the community [**Style Manager**](https://github.com/emarpiee/obsidian-style-manager) plugin installed, open its **Styles** tab and expand **Veil** to configure **Custom background image** (`--veil-custom-image`), shared across both light and dark modes:

- Enter `url("https://...")` or `url("app://local/path/to/image.jpg")` to use your own image.
- Enter `none` to hide the background artwork.
- Clear or reset the field to restore Veil's built-in landscapes.
- *Note*: Base64 `data:` URIs contain `;` (which Style Manager strips), so use a CSS snippet below for embedded base64 images.
- *Note*: Style Manager and the older **Style Settings** plugin read the same settings block and conflict if both are on. Disable Style Settings before enabling Style Manager.

### CSS Snippets

Override Veil's custom properties in **Settings → Appearance → CSS snippets** for deeper tuning:

```css
/* Adjust veil opacity & focal point */
body.theme-light {
  --veil-opacity: 0.25;
  --veil-position: 50% 50%;
}

body.theme-dark {
  --veil-opacity: 0.55;
}

/* Disable built-in artwork */
body.theme-light,
body.theme-dark {
  --veil-image: none;
}

/* Or replace it with your own embedded base64 WebP */
body.theme-dark {
  --veil-image: url("data:image/webp;base64,...");
}
```

## Development

Veil's styles are authored in modular partials under [`src/`](src/) and compiled into [`theme.css`](theme.css) alongside the offline artwork in [`assets/`](assets/).

```bash
# Install dev dependencies (Stylelint + official stylelint-config-obsidianmd)
npm install

# Compile root theme.css from src/*.css and assets/*.webp
npm run build

# Verify theme.css is up to date and pass Obsidian CSS linting
npm run check

# Watch src/, assets/, and manifest.json and sync live to a test vault
npm run watch -- --vault "/path/to/your/ObsidianVault"
```

You can open [`demo/Veil-Showcase.md`](demo/Veil-Showcase.md) inside any test vault to inspect typography, properties, callouts, syntax highlighting, tables, and Mermaid diagrams.

## License

[MIT](LICENSE)
