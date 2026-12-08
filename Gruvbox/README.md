# Gruvbox for Steam Deck (CSS Loader)

Gruvbox retro-groove theme for Steam Deck **Game Mode**. Dark Medium by default (`#282828` / `#ebdbb2` / orange `#fe8019`).

## Coverage

- Home and Library surfaces (background gradients, section headers, cards, shelves, scroll) with game art left intact.
- Game details page (app page) background, overview column, play bar and the library game-list rail.
- Friends and What's New activity cards on the Home page.
- Downloads page (background, sections, rows, progress and graph).
- Settings sidebar/content, rows, toggles, sliders and progress.
- Friends and Chat, including the QAM friends/chat tab.
- Dialogs, context menus, soft-keyboard/dialog inputs and action bars.
- QAM title/spacing, tabs, panel sections, battery/notifications, footer and popups.
- MainMenu shell, items, focus and the app-running overlay (full-height menu).
- Steam Store web tab (opt-in `Store (Web)` patch, on by default).
- On-screen keyboard (all Steam Points keyboard themes).
- Steam design tokens mapped to the Gruvbox palette.

Desktop Mode's main Steam UI is not targeted. The store web tab is shared with Desktop Mode, so the `Store (Web)` option themes that page there too.

## Install

1. Install Decky Loader + CSS Loader plugin.
2. Copy `Gruvbox/` to `/home/deck/homebrew/themes/`.
3. QAM -> Decky -> CSS Loader -> enable Gruvbox -> Refresh.

## Options

- **Mode:** Dark Medium (default), Dark Hard (`#1d2021`), Dark Soft (`#32302f`), Light Medium (`#fbf1c7`).
- **Accent:** Orange (default), Light Orange (`#f4ae65`, softer), Red, Green, Yellow, Blue, Purple, Aqua.
- **Slider Color:** Accent (default) or any of the palette colors, to tint sliders independently of the accent. Toggles follow it too.
- **Slider Handle:** Match Slider (default), Accent, or a palette color, so the draggable circle can differ from the bar. Toggle knobs follow it too.
- **Warm Background:** No (default) / Yes. Shifts the Library/Home and Store page fill to a warmer brown; panels, cards, QAM and MainMenu are untouched.
- **Transparent Header:** No (default) / Yes.
- **Store (Web):** Yes (default) / No. Themes the Steam Store web tab; the store tab is shared with Desktop Mode, so this also themes the store page there.
- **Custom Colors:** background / foreground / accent pickers (override anything). With **Warm Background** on, the page fills follow the mode's warm tone instead of a custom background.

## Develop

Enable CSS Loader Live CSS Editing, tweak via CEF Debugger, reload.

Palette source: morhetz/gruvbox (MIT).
