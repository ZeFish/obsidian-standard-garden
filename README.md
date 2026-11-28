# Standard Garden

A quiet, low-key way to publish Obsidian notes to [standard.garden](https://standard.garden) (or your own custom domain) with per-note typography, zero build pipeline to maintain, and your vault kept as the source of truth.

Standard Garden is built around four rules:
- **Beauty is default.** Each note can carry its own typographic voice right from its frontmatter (`theme:`, `font-header:`, etc.), so a technical note and a weekend story do not have to wear the same clothes. Inside Obsidian, visual mirroring is strictly opt-in and off by default, so enabling the plugin never changes how your vault looks unless you ask.
- **Friction is the enemy.** Connect once through your browser (no API key to paste), open a note, click the Garden mark in the header, and confirm. No static site generator, no repository, and no config file.
- **The file is yours.** Inspired by Kepano's [file over app](https://stephango.com/file-over-app), your markdown files stay on your disk and the garden only holds a published copy. One command exports your whole garden as a zip of markdown files.
- **Sustainable by architecture.** Lightweight, fast edge-rendered pages, zero ads, zero tracking scripts, and no algorithmic feed.

## Honest limits

- You need a free account (email login code or Google) to publish from the plugin.
- It is a hosted service. The Obsidian plugin is open source; the hosted `standard.garden` backend is not.
- Free tier includes unlimited notes and 1 GB of attachment storage. An optional paid tier adds custom domains, private or password-protected notes, and 25 GB of storage.

## How it works

1. Install **Standard Garden** from Obsidian **Settings -> Community plugins** (or via [obsidian://show-plugin?id=standard-garden](obsidian://show-plugin?id=standard-garden)).
2. Open the Garden panel from the left ribbon (the four-square mark) and click **Connect to Garden**.
3. Open any note, click the Garden mark in the note header, and confirm. The plugin stamps `publish: true` and opens the published page.

## Privacy and guardrails

- **Local by default.** Nothing leaves your machine until you explicitly click to publish a note or run a sync.
- **Double guardrail.** A note is only reachable publicly when both `publish: true` and `visibility: public` (or `unlisted`) are set. Folders can be excluded with a right-click.
- **Hyphe (optional search assistant).** Hyphe only indexes notes you have explicitly published (`publish: true`). It has no access to your unpublished local notes.

## The Garden panel

The right sidebar panel groups everything into four sections:
- **Garden:** Note status (`Local Draft`, `Modified`, `Public`, `Unlisted`, `Private`), 1-click **Publish / Sync**, live URL copy, and share dialog.
- **Roots:** Visibility controls (`Public`, `Unlisted`, `Private`), link mentions, and vault-wide preferences.
- **Mycelium:** Cross-vault backlinks, related notes, and **Ask Hyphe**.
- **Design:** Curated themes (`humanist`, `academic`, `editorial`, `mono`, `eink`, `book`, `contrast`, `calm`, `dyslexia`, and more) plus live per-note token overrides.

## Visual mirroring (opt-in)

Off by default. Turn it on under **Settings -> Standard Garden -> Appearance -> Standard Design System** to preview the same typography, spacing, and theme palettes inside Obsidian that readers see online.

Editor suggestions (typing `::` for cards, columns, callouts, and galleries) are also off by default under **Settings -> Standard Garden -> Appearance -> Editor suggestions**.

## Frontmatter reference

Control publishing and per-note styling directly from frontmatter:

```yaml
---
theme: humanist
publish: true
visibility: public # public | unlisted | private
permalink: my-note-slug
---
```

### Custom themes (`type: theme`) and fonts (`type: font`)

- **Custom Theme Notes (`type: theme`):** Any note with `type: theme` in frontmatter is discovered automatically and added to the **Set note theme** picker. Declare design tokens directly as root frontmatter keys (`color-light-background`, `font-text`, `ratio`, etc.) and optional CSS rules inside a `css` code block.
- **Custom Font Notes (`type: font`):** Any note with `type: font` and `@font-face` rules inside a `css` code block is scanned automatically. Base64-embedded fonts are extracted into the plugin's `fonts/` cache folder (`cache-fonts.json`) for fast startup.

### Garden home note (`permalink: /`)

A note with `permalink: /` acts as your garden's homepage and sets site-wide options:

```yaml
---
permalink: /
garden-domain: notes.example.com
garden-brand: https://example.com/logo.svg # or false to hide
garden-favicon: https://example.com/icon.png
garden-avatar: https://example.com/avatar.png
garden-display-name: Francis
garden-launcher: true # command palette for visitors
garden-mycelium: true # participate in the semantic network
---
```

## Obsidian commands

Every action is available in the command palette (`Cmd + P` / `Ctrl + P`):

| Command | What it does |
| :--- | :--- |
| **Standard Garden: Open Garden panel** | Opens the Garden side panel. |
| **Standard Garden: Open settings** | Opens the Standard Garden settings. |
| **Standard Garden: Plant seed (Publish current note)** | Publishes or updates the current note. |
| **Standard Garden: Uproot seed (Remove from garden)** | Takes the current note offline. |
| **Standard Garden: View live version** | Opens the published note in your browser. |
| **Standard Garden: Copy live URL to clipboard** | Copies the note's public URL. |
| **Standard Garden: Copy short URL (garden-short) to clipboard** | Copies the short share link (`stnd.gd/...`). |
| **Standard Garden: Share note (Open share dialog)** | Opens the share dialog (Markdown links, iframe, direct URL). |
| **Standard Garden: Check garden publication status** | Shows whether the local note is in sync, modified, or behind. |
| **Standard Garden: Set visibility: Public / Unlisted / Private** | Updates `visibility:` on the note. |
| **Standard Garden: Cycle visibility (Public / Unlisted / Private)** | Steps the note through the three visibilities. |
| **Standard Garden: Tend the garden (Sync all notes)** | Syncs your vault with your online garden. |
| **Standard Garden: Harvest seeds (Download new notes from garden)** | Downloads notes that exist online but not locally. |
| **Standard Garden: Prune garden (Clean up unpublished notes)** | Removes online notes whose local file was deleted or unpublished. |
| **Standard Garden: Ask Hyphe** | Searches your published notes. |
| **Standard Garden: Set note theme** | Opens the theme picker for the current note. |
| **Standard Garden: Reset note styling (Clear design tokens)** | Clears note-level design token properties. |
| **Standard Garden: Tend the Mycelium (Link mentions)** | Finds and suggests links between unlinked mentions. |

## Development

```bash
npm install
npm run build
```

## Questions and feedback

- **Forum thread:** [Obsidian Forum](https://forum.obsidian.md/t/standard-garden-a-quiet-way-to-publish-obsidian-notes-typeset-per-note-safe-by-default-file-over-app/122314)
- **Web:** [standard.garden](https://standard.garden)
- **Email:** [hello@standard.garden](mailto:hello@standard.garden)
- **Issues:** [GitHub Issues](https://github.com/ZeFish/obsidian-standard-garden/issues)

## License

See [LICENSE](LICENSE).
