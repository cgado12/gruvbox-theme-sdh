# Gruvbox for Steam Deck

A Gruvbox retro-groove theme for **Steam Deck Game Mode**, built for [CSS Loader](https://github.com/DeckThemes/SDH-CssLoader) / Decky.

Warm dark backgrounds (`#282828`), cream text (`#ebdbb2`), orange accent (`#fe8019`), with Dark Hard/Soft and Light Medium contrast modes plus seven accent colors.

The theme covers the main Game Mode UI (Home, Library, Settings, Friends/Chat, Downloads, dialogs, context menus, QAM, MainMenu), the on-screen keyboard, and the Steam Store web tab.

## Highlights

- **Whole Game Mode UI** — page backgrounds, cards, shelves, section headers, the game details page and library game list, settings rows/controls, friends/chat, downloads, dialogs, context menus, action bars, QAM and MainMenu.
- **Steam-like focus** — background overlay/fill only; no custom rings, outlines, underlines or bars. Settings rows highlight the parent row while the slider/toggle stays clear.
- **Game art preserved** — hero, capsules and carousels keep their images; only chrome/text is recolored.
- **Light Medium** — full light palette with faded store accents.
- **Accent picker** — Orange (default), Light Orange (softer), Red, Green, Yellow, Blue, Purple, Aqua, applied across Game Mode and the store.
- **Slider color picker** — sliders follow the accent by default, or pick a palette color just for sliders. A second option sets the draggable handle ("circle") independently from the bar. Toggles use the same two colors.
- **On-screen keyboard** — all Steam Points keyboard themes are re-skinned.
- **Steam Store web tab** — opt-in patch (on by default) themes the store's token layer, shells, card rows, capsules, discounts and buttons.
- **Future-proofing** — prefers stable hooks (`--indent-level`, ARIA roles, `Dialog*`/`quickaccessmenu_*` classes) and uses CSS Loader class mappings for hashed module names.

## Install

1. Install **Decky Loader** and the **CSS Loader** plugin.
2. Copy the `Gruvbox/` folder to `/home/deck/homebrew/themes/`.
3. In Game Mode: QAM -> Decky -> CSS Loader -> enable **Gruvbox** -> **Refresh**.

## Options

- **Mode:** Dark Medium (default), Dark Hard (`#1d2021`), Dark Soft (`#32302f`), Light Medium (`#fbf1c7`).
- **Accent:** Orange (default), Light Orange (`#f4ae65`, softer), Red, Green, Yellow, Blue, Purple, Aqua.
- **Slider Color:** Accent (default) or a palette color, so sliders can differ from the accent. Toggles follow it too.
- **Slider Handle:** Match Slider (default), Accent, or a palette color, so the draggable circle can differ from the bar. Toggle knobs follow it too.
- **Warm Background:** No (default) / Yes. Shifts the Library/Home and Store page fill to a warmer brown; panels, cards, QAM and MainMenu are untouched.
- **Transparent Header:** No (default) / Yes.
- **Store (Web):** Yes (default) / No. Themes the Steam Store web tab. The store tab is shared with Desktop Mode, so this also themes the store page there.
- **Custom Colors:** background / foreground / accent pickers override anything. With **Warm Background** on, the Background picker no longer reaches the page fills (they follow the mode's warm tone); panels and cards still follow it.

Desktop Mode's main Steam UI is **not** targeted. Only the store web tab is shared between Game Mode and Desktop Mode.

## Theme structure

```text
Gruvbox/
├── theme.json            # CSS Loader manifest (tabs, injects, patches)
├── palette.css           # Gruvbox palette + semantic tokens
├── steam-tokens.css      # Steam design tokens -> Gruvbox
├── keyboard.css          # on-screen keyboard variables
├── store.css             # Steam Store web tab
├── shared.css            # focus/behavior layer (injected last)
├── surfaces/             # per-area Game Mode overrides
│   ├── base.css          # shells, QAM panel root, header bits
│   ├── qam.css           # QAM title/spacing, panels, footer, popups
│   ├── mainmenu.css      # MainMenu shell/items + app-running overlay
│   ├── home-library.css  # Home/Library backgrounds, cards, game details, Friends/What's New
│   ├── settings.css      # Settings sidebar/content, rows, controls
│   ├── friends-chat.css  # Friends, Chat, QAM friends/chat
│   ├── dialogs-menus.css # Dialogs, inputs, context menus
│   ├── controls.css      # Toggles/sliders/progress
│   ├── overlays.css      # Action bars, download/launch CTAs
│   └── downloads.css     # Downloads page
├── patches/              # Mode, Accent, Slider Color, Slider Handle,
│                         # Warm Background, Transparent Header
```

`tools/check_theme.py` lives at the repo root (not inside `Gruvbox/`, so it is never installed) and runs the static validation.

Injection order is load-bearing: `palette.css` -> `steam-tokens.css` -> `surfaces/*` -> `keyboard.css` -> `shared.css`. The Store patch injects only `store.css`; `palette.css`/`steam-tokens.css` are part of the main inject (including the store) so Mode/Accent/Custom Colors can override them.

## Development

1. Enable **CSS Loader Live CSS Editing**.
2. Tweak via the CEF debugger, then port confirmed changes back into `Gruvbox/`.
3. Keep `theme.json` tabs/injects/patches in sync with files.

## Notes / known limitations

- Game Mode toast notifications are not themed (no referenceable classes; `notificationtoasts.*` is Desktop-only).
- Store seasonal sale tokens (`--seasonal-*`) may override v7 colors on sale pages; promo art (daily deal, spotlight, award) remains image-based.
- The empty-library grid image and its Browse button are still Steam-styled.
- Some QAM/MainMenu/setting classes are snapshot-specific; mapping-backed names remap, raw hashes are fallbacks.

See [`HANDOFF.md`](HANDOFF.md) for a deeper current-state/continuation guide.

## Credits / license

- Palette based on [morhetz/gruvbox](https://github.com/morhetz/gruvbox) (MIT).
- Repository license: MIT (see [`LICENSE`](LICENSE)).
