# VaultVale Hearthwood — 16-Bit Pixel Timber & Subterranean Slate Theme for Obsidian

![VaultVale Hearthwood Light and Dark Workspace](screenshot.png)

![VaultVale Hearthwood Typography and Accessibility Showcase](docs/hearthwood-showcase.png)

> **Love this look? Add the free companion plugin:** **[Install VaultVale (Living Pixel Homestead & Clickable Vault Cavern)](https://community.obsidian.md/plugins/vaultvale)** — turns your daily notes, tasks, and folder backlinks into an interactive pixel world right beside your notes. **[Try the live browser sandbox →](https://vaultvale.pages.dev/)**

A high-contrast, cozy **16-bit pixel timber and subterranean slate** theme crafted by **HearthCraft Lab** for calm, distraction-free writing — designed to pair cleanly with the **[VaultVale Community Plugin](https://community.obsidian.md/plugins/vaultvale)**.

![VaultVale Plugin Paired with Hearthwood](https://raw.githubusercontent.com/maxchoi528/vaultvale-obsidian/main/docs/hero-obsidian-workspace.png)

- **Light Mode (Hearthwood Parchment)**: Crisp cedar ink (`#291b12`) on sunlit parchment (`#f6efe2`), stepped pixel oak bevel cards, green RPG inventory `#tag` badges, pixel hearth-lantern H1 icons, clover-sprout H2 markers, and pixel task checkboxes.
- **Dark Mode (Subterranean Cavern Slate)**: Warm ivory text (`#eee4d2`) on calm deep slate (`#161e2b`), amber lantern H1 emblems, cyan crystal cluster H2 icons, amber torch borders, and crisp bevel data tables.
- **Zero External Assets & Accessibility**: Pure CSS variables and inline crisp-edge SVG pixel motifs, tabular numerals in tables, `:focus-visible` keyboard outlines, `prefers-reduced-motion`, CJK fallback font stacks, `text-wrap: balance`, and readable measure (`44rem`).

## Installation

### From Obsidian Community Themes
1. Open **Settings -> Appearance -> Themes -> Manage**.
2. Search for **VaultVale Hearthwood** (or open [VaultVale Hearthwood in the Community Directory](https://community.obsidian.md/themes/vaultvale-hearthwood)).
3. Click **Install and use**.

### Manual Installation
1. Download `manifest.json` and `theme.css` from the [latest GitHub release](https://github.com/maxchoi528/vaultvale-theme/releases/latest).
2. Create the folder `<your-vault>/.obsidian/themes/VaultVale Hearthwood/` and place both files inside it.
3. Reload themes in **Settings -> Appearance -> Themes** and select **VaultVale Hearthwood**.

## Usage & Customization

- Switch between **Light** (**Hearthwood Parchment**) and **Dark** (**Subterranean Cavern Slate**) under **Settings -> Appearance -> Base color scheme**.
- To customize accent colors or reading width via an Obsidian CSS snippet (**Settings -> Appearance -> CSS snippets**), override theme variables cleanly:

```css
.theme-light {
  --interactive-accent: #3d6f36;
  --file-line-width: 48rem;
}

.theme-dark {
  --interactive-accent: #f2aa48;
  --background-primary: #161e2b;
}
```

## Companion Plugin

Pair this theme with the **[VaultVale Obsidian Plugin](https://community.obsidian.md/plugins/vaultvale)** to turn your daily notes, tasks, and folder backlinks into an interactive 16-bit pixel homestead and clickable subterranean knowledge cavern.

- Live Playable Web Sandbox (No Install Needed): [https://vaultvale.pages.dev/](https://vaultvale.pages.dev/)
- Optional Pro Upgrade: [VaultVale Pro on Gumroad](https://yujun57.gumroad.com/l/vaultvale-pro-lifetime)
- Optional Support: [Buy Max a coffee on Ko-fi](https://ko-fi.com/hearthcraft)

[MIT License](LICENSE)
