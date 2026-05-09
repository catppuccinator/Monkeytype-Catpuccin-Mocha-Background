# FlexFox Comprehensive Customization Guide

> **Platform note**: Your son is on macOS M1. Any Windows-specific features (Mica backdrop, Windows native window controls) are **not applicable** and are marked accordingly. Everything else works fully on macOS Firefox 150.

---

## PART 0 — Prerequisites: Getting FlexFox Running

Before any customization works, these three `about:config` entries are **mandatory**:

| Preference | Value |
|---|---|
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` |
| `svg.context-properties.content.enabled` | `true` |
| `sidebar.visibility` | `always-show` |

**File layout after installation** (inside your Firefox profile folder, found via `about:support → Profile Folder → Open`):

```
<profile>/
├── chrome/
│   ├── userChrome.css          ← main entry point, imports all components
│   ├── userContent.css         ← applies CSS to web content (new tab, PDFs etc.)
│   ├── components/
│   │   ├── uc-variables.css    ← all CSS variables / design tokens
│   │   ├── uc-sidebar.css      ← Sidebery + native vertical tabs
│   │   ├── uc-tabs-bar.css     ← horizontal tab bar
│   │   ├── uc-navbar.css       ← navigation toolbar (back/fwd/address bar area)
│   │   ├── uc-urlbar.css       ← URL bar styling
│   │   ├── uc-bookmarks.css    ← bookmarks toolbar
│   │   ├── uc-misc.css         ← menus, PiP, tab counters, fonts
│   │   ├── uc-browser.css      ← web content frame, wallpaper, mica
│   │   ├── uc-icons.css        ← icon overrides
│   │   ├── uc-menu-icons.css   ← context/app menu icons
│   │   ├── uc-window-controls.css
│   │   ├── uc-verticalfox.css  ← Sidebery auto-hide logic
│   │   ├── uc-fullscreen.css
│   │   ├── uc-findbar.css
│   │   ├── uc-uni-extensions.css
│   │   └── uc-user-settings.css  ← YOUR override file (create this yourself)
│   ├── content/
│   │   ├── uc-sidebery.css     ← CSS injected into Sidebery's web content
│   │   ├── uc-newtab.css
│   │   ├── uc-aboutconfig.css
│   │   ├── uc-pdf.js.css
│   │   ├── uc-common.css
│   │   └── uc-custom-content.css  ← YOUR web content override file
│   └── icons/ ...
├── Sidebery/
│   ├── sidebery-settings.json
│   ├── sidebery-sidebar-style.css
│   └── sidebery-group-style.css
└── user.js                     ← copied from scripts/user.js in the repo
```

**The golden rule**: Never edit `uc-variables.css` directly. Create `chrome/components/uc-user-settings.css` and override variables there — it loads last and survives updates.

---

## PART 1 — The `about:config` Preference System (`uc.flex.*`)

All FlexFox features are toggled via `about:config`. Navigate there, search for `uc.flex`, and create any entry that doesn't exist yet by right-clicking → New. The full list of **77 documented preferences**:

---

### 1.1 Global Kill Switch

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.disable-flexfox` | Boolean | true/false | Kills ALL FlexFox styling in one toggle — useful for debugging |
| `uc.flex.skip-loading-uc-[filename].css` | Boolean | true/false | Skips one specific component file (e.g. `uc.flex.skip-loading-uc-navbar.css`). Lets you keep most of FlexFox while disabling one module |
| `uc.flex.show-flexfox-version-info-in-about-config` | Boolean | true | Set this to confirm FlexFox is installed — it shows version info in about:config |

---

### 1.2 Sidebar Stripe Color & Theming

This controls the accent colour that runs down the left sidebar stripe AND optionally spreads to icons, bookmarks star, and the URL bar. It is one of the most visually impactful settings.

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.style-sidebar-stripe-color` | Integer | **0–10** (default: 0) | Selects from 10 preset accent colors: 0=Dracula-pink (default), 1=Red, 2=Orange, 3=Yellow, 4=Green, 5=Cyan, 6=Blue, 7=Violet, 8=Purple, 9=Pink, 10=Gray |
| `uc.flex.style-sidebar-stripe-color-use-gradient` | Boolean | true/false | Makes the stripe a two-tone gradient instead of solid. Each color index has a curated gradient pair |
| `uc.flex.style-sidebar-stripe-color-apply-to-all-icons` | Boolean | true/false | Spreads the stripe color to ALL toolbar icons, not just the sidebar stripe |
| `uc.flex.remove-sidebar-stripe` | Boolean | true/false | Hides the stripe entirely when Sidebery is active |
| `uc.flex.style-toolbar-bgcolor` | Integer | **1–2** (default: 1) | 1 = Tokyo Night dark palette (`#1a1b26`), 2 = Firefox Acorn theme palette |

**To customize the exact stripe color** (beyond the 10 presets), add this to `uc-user-settings.css`:
```css
:root {
  --uc-sidebar-header-stripe: #cba6f7; /* any color, e.g. Catppuccin Mauve */
}
```

---

### 1.3 Sidebar Toggle Button Icon

The button that opens/closes the sidebar (top-left or top-right of the toolbar).

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.style-sidebar-button` | Integer | **0–4** (default: 1) | Cycles through 5 icon designs for the sidebar toggle button — 0=Firefox logo variant A, 1=default FlexFox icon, 2–4=alternative designs |

---

### 1.4 Sidebery Sidebar Behaviour

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.disable-sidebery-autohide` | Boolean | true/false | Keeps Sidebery always-expanded (no auto-collapse when mouse leaves) |
| `uc.flex.fully-hide-sidebery` | Boolean | true/false | Makes Sidebery completely invisible until you hover near the edge |
| `uc.flex.sidebery-allow-resizable-width` | Boolean | true/false | Adds a drag handle so he can resize Sidebery's expanded width with a mouse |
| `uc.flex.increase-sidebery-expanded-width` | Boolean | true/false | Doubles the expanded width from 220px to a wider preset |
| `uc.flex.sidebery-fast-hover-expand` | Boolean | true/false | Speeds up the slide-out animation on hover |
| `uc.flex.sidebery-slow-hover-expand` | Boolean | true/false | Slows down the slide-out animation on hover |
| `uc.flex.sidebery-apply-expand-speed-to-toolbars` | Boolean | true/false | Syncs ALL toolbar animation speeds with Sidebery's expand speed |
| `uc.flex.style-sidebery-nav-icon` | Integer | **0–2** (default: 0) | Changes the icon shown in the collapsed Sidebery nav bar (the little icon at the top when collapsed) |
| `uc.flex.style-sidebery-nav-icon-use-active-panel-color` | Boolean | true/false | Tints the nav icon with whatever colour the active panel is using |

**To override collapsed/expanded width** in `uc-user-settings.css`:
```css
:root {
  --uc-sidebar-width: 44px;        /* collapsed strip width */
  --uc-sidebar-hover-width: 260px; /* expanded width */
}
```

---

### 1.5 Navigation Toolbar (the bar containing back/forward/URL bar)

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.fully-hide-toolbox` | Boolean | true/false | Hides ALL top toolbars (navbar + tab bar). They reappear when mouse approaches the top edge |
| `uc.flex.auto-hide-navbar-icons` | Boolean | true/false | Hides the back/forward/refresh icons; they fade in on hover |
| `uc.flex.increase-navbar-height` | Boolean | true/false | Restores the taller navbar height from older Firefox versions (43px vs 40px default) |
| `uc.flex.disable-nav-bar-first-item-right-padding` | Boolean | true/false | Removes extra padding between the sidebar button and the back button |

---

### 1.6 URL Bar Appearance

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.style-urlbar` | Integer | **1–4** (default: 1) | 1=flat/pill style, 2=inset/debossed, 3=deeply recessed, 4=seamless (blends into toolbar) |
| `uc.flex.style-urlbar-center-text` | Boolean | true/false | Centers the URL text instead of left-aligning it |
| `uc.flex.auto-hide-urlbar-icons` | Boolean | true/false | Hides permissions/tracking icons in the URL bar; they fade in on hover |
| `uc.flex.dim-urlbar-popup-backdrop` | Integer | **0–2** (default: 0) | Darkens the rest of the screen when the URL dropdown is open: 0=off, 1=slight dim, 2=strong dim |
| `uc.flex.move-urlbar-popup-to-center` | Integer | **0–2** (default: 0) | 0=default left-aligned dropdown, 1=always centered, 2=centered only when typing |
| `uc.flex.revert-to-original-bookmark-star-icon` | Boolean | true/false | Restores Firefox's default grey star rather than the colorized FlexFox star |

**To change URL bar border radius** in `uc-user-settings.css`:
```css
:root {
  --uc-urlbar-border-radius: 8px;  /* default is 30px (pill). Set lower for flat look */
}
```

---

### 1.7 Window Controls

> On macOS the controls are already on the left and use the native traffic-light style, so `move-window-controls-to-left` is irrelevant. Use `style-window-controls` to change the icon set.

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.style-window-controls` | Integer | **1–3** (default: 1) | Three different icon designs for min/max/close buttons |
| `uc.flex.auto-hide-window-controls` | Boolean | true/false | Hides the window controls; they reappear when hovering the very top edge |
| `uc.flex.move-window-controls-to-left` | Boolean | true/false | Moves controls to left edge (macOS style) — **already the OS default on Mac** |
| `uc.flex.restore-window-controls-on-tabbar` | Boolean | true/false | Moves controls onto the horizontal tab bar (useful when navbar is hidden) |
| `uc.flex.revert-to-original-window-controls` | Boolean | true/false | Reverts to Firefox's plain default controls instead of FlexFox's macOS-style styled ones |
| `uc.flex.style-window-controls-shift-up` | Boolean | true/false | Nudges the buttons upward slightly |
| `uc.flex.style-window-controls-shrink-size` | Boolean | true/false | Makes the buttons smaller |

**To change the macOS traffic-light colors** in `uc-user-settings.css`:
```css
:root {
  --uc-osx-ctrls-close-fill: #f25056;
  --uc-osx-ctrls-maximize-fill: #39ea49;
  --uc-osx-ctrls-minimize-fill: hsl(44, 95%, 63%);
  --uc-osx-ctrls-size: 15px; /* size of each button */
}
```

---

### 1.8 Horizontal Tab Bar

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.auto-hide-horizontal-tabs-and-keep-navbar` | Integer | **0–3** (default: 0) | 0=off, 1=hide tabs completely, 2=shrink to narrow strip, 3=hide when Sidebery is active |
| `uc.flex.auto-hide-navbar-and-keep-horizontal-tabs` | Integer | **0–1** (default: 0) | Hides the entire navbar row while keeping the tab strip |
| `uc.flex.increase-active-horizontal-tab-min-width` | Integer | **0–4** (default: 1) | Keeps the active tab noticeably wider than other tabs. 0=off, 1–4=increasing prominence |
| `uc.flex.max-visible-horizontal-pinned-tabs` | Integer | **0–5** (default: 5) | Maximum pinned tabs shown per row before wrapping. 0=disable wrapping/collapse |
| `uc.flex.disable-tab-close-button-on-inactive-horizontal-tabs` | Boolean | true/false | Removes the × button entirely from inactive tabs |
| `uc.flex.show-tab-close-button-on-favicon-hover` | Boolean | true/false | The favicon becomes the close button on hover — saves space |
| `uc.flex.show-tab-count-in-alltabs-button` | Integer | **0–2** (default: 0) | Shows open tab count on the "⋮" overflow button: 0=off, 1=count badge, 2=styled count |
| `uc.flex.show-tab-number-in-tab-label` | Boolean | true/false | Prepends "1. 2. 3." numbers to tab titles |
| `uc.flex.style-all-tabs-button` | Integer | **0–2** (default: 1) | Changes the icon on the "List All Tabs" button |

---

### 1.9 Vertical Tabs & Tab Groups (Native Firefox vertical tabs)

These affect Firefox's built-in vertical tabs (not Sidebery), which FlexFox also styles.

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.style-tab-items` | Integer | **1–2** (default: 1) | 1=subtle tab borders, 2=stronger background highlight for each tab |
| `uc.flex.style-tab-items-add-hover-trail` | Boolean | true/false | Adds a glowing/trailing highlight as the cursor moves over tabs |
| `uc.flex.style-tab-groups` | Integer | **0–2** (default: 1) | 0=no styling, 1=tree-style group headers, 2=boxed/card group style |
| `uc.flex.style-tab-groups-add-transition` | Integer | **0–2** (default: 2) | Controls the expand/collapse animation of tab groups: 0=instant, 1=fade, 2=slide |
| `uc.flex.style-tab-groups-center-label-text` | Boolean | true/false | Centers the group name in its header label |
| `uc.flex.max-visible-vertical-pinned-tabs` | Integer | **0, 2–8** (default: 4) | How many pinned tabs show per column. 0=unlimited |
| `uc.flex.show-pin-tabs-separator-in-expanded-state` | Boolean | true/false | Shows a divider line between pinned and regular tabs |

---

### 1.10 Bookmarks Toolbar

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.disable-bookmarks-autohide` | Boolean | true/false | Keeps bookmarks bar always visible instead of auto-hiding |
| `uc.flex.enable-colored-bookmarks-folder-icons` | Integer | **0–2** (default: 0) | 0=off, 1=colorized folder icons (10 rotating colors), 2=colorized AND labels hidden |
| `uc.flex.remove-bookmarks-folder-icons` | Boolean | true/false | Removes folder icons completely (just text labels remain) |
| `uc.flex.remove-bookmarks-labels` | Boolean | true/false | Removes text labels (just icons remain) |

**To customize bookmark folder colors** in `uc-user-settings.css`:
```css
:root {
  --uc-bookmark-folder-color-1: #cba6f7; /* Catppuccin Mauve */
  --uc-bookmark-folder-color-2: #89b4fa; /* Catppuccin Blue */
  /* ... up to color-10 */
}
```

---

### 1.11 Find Bar

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.disable-findbar-autohide` | Boolean | true/false | Keeps Find bar visible until explicitly closed |
| `uc.flex.findbar-position` | String | `top-center-left`, `top-right`, `bottom-right` | Moves the Find bar. Default is bottom-left |

---

### 1.12 Web Content Area (the actual webpage frame)

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.enable-rounded-web-content` | Integer | **0–2** (default: 0) | 0=full bleed, 1=small margin + rounded corners, 2=larger margin + more pronounced card look |
| `uc.flex.enable-rounded-web-content-at-sidebery-corner` | Boolean | true/false | Rounds only the corner adjacent to the Sidebery stripe |
| `uc.flex.style-web-content-outline` | Integer | **0–2** (default: 0) | Adds a visible border/outline around the web content card |
| `uc.flex.revert-to-original-flat-corner-style` | Integer | **0–3** (default: 0) | Adjusts how round vs square various UI corners are globally |

**To tune the card look** in `uc-user-settings.css`:
```css
:root {
  --uc-web-content-margin: 6px;  /* gap around the page card */
  --uc-web-content-radius: 12px; /* corner roundness */
}
```

---

### 1.13 Menus & Miscellaneous

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.menu-item-spacing` | String | `small`, `medium`, `large` | Controls how much vertical padding each menu item has |
| `uc.flex.disable-menu-icons` | Boolean | true/false | Removes custom icons from context menus and the hamburger menu |
| `uc.flex.add-ui-text-stroke` | Boolean | true/false | Adds a subtle bold outline to all UI text for readability |
| `uc.flex.allow-addons-to-change-toolbar-color` | Boolean | true/false | Lets theme extensions like Firefox Color override toolbar background |
| `uc.flex.move-pip-volume-to-top` | Boolean | true/false | Moves the Picture-in-Picture volume slider to the top of the overlay |
| `uc.flex.switch-to-alternate-condensed-panel` | Boolean | true/false | Uses an alternate compact extension panel layout |
| `uc.flex.enable-translucent-urlbar-popup-and-menus` | Boolean | true/false | Adds a frosted-glass/blur effect to the URL dropdown and popup menus |

---

### 1.14 Wallpaper & Visual Effects

> **Mica (`browser-mica-*`)** is Windows 11 only — skip these on macOS.

| Preference | Type | Values | What it does |
|---|---|---|---|
| `uc.flex.browser-wallpaper-enabled` | Boolean | true/false | Enables a custom wallpaper behind the entire browser UI |
| `uc.flex.browser-wallpaper-index` | Integer | **1–9** (default: 1) | Selects which of the 9 bundled wallpaper images to use |
| `uc.flex.browser-wallpaper-transparency-level` | Integer | **0–4** (default: 2) | How visible the wallpaper is through the UI overlay mask. 4 = most transparent |
| `uc.flex.browser-wallpaper-contrast-level` | Integer | **0–4** (default: 2) | Brightness contrast of the wallpaper in dark mode |
| `uc.flex.browser-wallpaper-acrylic-disabled` | Boolean | true/false | Disables the blur effect on the wallpaper (shows it crisp) |

**To use a custom wallpaper image** in `uc-user-settings.css`:
```css
:root {
  --uc-browser-wallpaper: url("/absolute/path/to/your-image.jpg");
}
```

---

## PART 2 — CSS Variable Overrides in `uc-user-settings.css`

This is the most powerful customization layer. Create `chrome/components/uc-user-settings.css` and override any variable defined in `uc-variables.css`. It loads after everything else, so it always wins.

### 2.1 Core Color Palette

```css
:root {
  /* Dark mode toolbar background */
  --uc-bgcolor: #1e1e2e;         /* e.g. Catppuccin Mocha base */
  --uc-urlbar-bg: #181825;       /* URL bar + dropdown background */
  --uc-urldrop-bg: #181825;
  --uc-urlbar-outline: #585b70;  /* URL bar border color */

  /* Light mode (if using light theme) */
  /* --uc-bgcolor: #eff1f5; */
}
```

### 2.2 Accent / Stripe Color

```css
:root {
  --uc-sidebar-header-stripe: #cba6f7;  /* Catppuccin Mauve — solid accent */
  /* OR for gradient: */
  --uc-sidebar-stripe-gradient-start: oklch(0.7 0.2 300);
  --uc-sidebar-stripe-gradient-end:   oklch(0.8 0.15 200);
}
```

### 2.3 Animation Speed

```css
:root {
  --uc-autohide-transition-duration: 55ms;  /* collapse speed */
  --uc-hover-transition-duration: 115ms;    /* expand speed */
  --uc-autohide-sidebar-delay: 28ms;        /* delay before collapsing */
  --uc-hover-sidebar-delay: 80ms;           /* delay before expanding */
}
```

### 2.4 Sidebar Dimensions

```css
:root {
  --uc-sidebar-width: 44px;        /* collapsed strip width */
  --uc-sidebar-hover-width: 220px; /* expanded panel width */
}
```

### 2.5 Font Customization

FlexFox supports custom fonts via `uc-misc.css`. To set a font globally in `uc-user-settings.css`:
```css
:root, body, #main-window {
  font-family: "JetBrains Mono", "SF Pro Text", sans-serif !important;
}
```

### 2.6 URL Bar Shape

```css
:root {
  --uc-urlbar-border-radius: 8px;        /* pill vs flat (default 30px) */
  --uc-urlbar-popup-border-radius: 10px; /* dropdown corner radius */
}
```

### 2.7 Bookmark Folder Colors (Catppuccin Mocha palette)

```css
:root {
  --uc-bookmark-folder-color-1:  #f38ba8; /* red */
  --uc-bookmark-folder-color-2:  #fab387; /* peach */
  --uc-bookmark-folder-color-3:  #f9e2af; /* yellow */
  --uc-bookmark-folder-color-4:  #a6e3a1; /* green */
  --uc-bookmark-folder-color-5:  #89dceb; /* sky */
  --uc-bookmark-folder-color-6:  #89b4fa; /* blue */
  --uc-bookmark-folder-color-7:  #cba6f7; /* mauve */
  --uc-bookmark-folder-color-8:  #f5c2e7; /* pink */
  --uc-bookmark-folder-color-9:  #eba0ac; /* maroon */
  --uc-bookmark-folder-color-10: #94e2d5; /* teal */
  --uc-bookmark-folder-opacity: 0.85;
}
```

### 2.8 Full Variable Reference (from `uc-variables.css`)

These are every variable you can override:

#### Colors — Dark Mode
```
--uc-bgcolor: #1a1b26
--uc-urlbar-outline: #414868
--uc-findbar-outline: #414868
--uc-urlbar-bg: #0d0d15
--uc-urldrop-bg: #0d0d15
--arrowpanel-background: var(--uc-urlbar-bg)
--arrowpanel-border-color: rgb(55, 55, 55)
--identity-btn-hover-color: rgba(117, 117, 117)
--lwt-accent-color: rgb(26, 27, 38)
--lwt-accent-color-inactive: rgb(31, 30, 37)
```

#### Colors — Light Mode
```
--uc-bgcolor: #f1f5f9
--uc-urlbar-outline: #94a3b8
--uc-findbar-outline: #94a3b8
--uc-urlbar-bg: #cbd5e1
--uc-urldrop-bg: #cbd5e1
--arrowpanel-background: #e2e8f0
--identity-btn-hover-color: white
--lwt-accent-color: rgb(241, 245, 249)
--lwt-accent-color-inactive: rgb(235, 235, 239)
```

#### 10 Color Tokens (Dark variants)
```
--uc-color-dark-red: #fe4f6d
--uc-color-dark-orange: #fd7700
--uc-color-dark-yellow: #da9900
--uc-color-dark-green: #03b432
--uc-color-dark-cyan: #00b5d2
--uc-color-dark-blue: #3e98ff
--uc-color-dark-violet: #a37cff
--uc-color-dark-purple: #c872ec
--uc-color-dark-pink: #f66098
--uc-color-dark-gray: #909299
```

#### Layout & Sidebar
```
--uc-sidebar-width: 44px
--uc-sidebar-hover-width: 220px
--uc-sidebar-header-stripe: var(--uc-color-light-dark-0)
```

#### Window Controls (macOS-style)
```
--uc-osx-ctrls-size: 15px
--uc-osx-ctrls-close-fill: #f25056
--uc-osx-ctrls-maximize-fill: #39ea49
--uc-osx-ctrls-minimize-fill: hsl(44, 95%, 63%)
--uc-osx-ctrls-close-stroke: #9f1d2b
--uc-osx-ctrls-maximize-stroke: #0b7407
--uc-osx-ctrls-minimize-stroke: hsl(32, 62%, 38%)
```

#### Animations & Transitions
```
--uc-autohide-navbar-icons-duration: 0.7s
--uc-hover-navbar-icons-duration: 0.3s
--uc-autohide-navbar-icons-type: ease
--uc-collapse-navbar-icons-duration: 0.28s
--uc-autohide-transition-type: ease-in-out
--uc-autohide-transition-duration: 55ms
--uc-hover-transition-duration: 115ms
--uc-autohide-sidebar-delay: 28ms
--uc-hover-sidebar-delay: 80ms
--uc-horizontal-tab-width-transition-duration: 200ms
```

#### Radii
```
--uc-urlbar-border-radius: 30px
--uc-urlbar-popup-border-radius: 15px
--uc-urlbar-icon-radius: 16px
--uc-urlbar-icon-inner-radius: 6px
--uc-searchbar-popup-border-radius: 12px
--uc-findbar-outer-border-radius: 8px
--uc-findbar-inner-border-radius: 5px
```

#### Web Content & Wallpaper
```
--uc-web-content-margin: 4px
--uc-web-content-radius: 8px
--uc-browser-wallpaper-transparency: 0.37
--uc-browser-wallpaper-contrast: calc(82% + var(--uc-browser-wallpaper-contrast-offset))
--uc-urlbar-backdrop-transparency: 0.75
--uc-menupopup-backdrop-transparency: 0.4
```

#### Menu Spacing
```
--uc-app-menu-item-padding-block: 4px
--uc-menu-item-padding-block: 2px
--uc-content-area-context-menu-item-padding-block: 2px
```

---

## PART 3 — Sidebery Configuration

This is how the creator achieved the distinctive sidebar with folders, colored group headers, and custom top components. It requires **three separate files** from the Sidebery folder.

---

### 3.1 Importing `sidebery-settings.json`

This sets Sidebery's behavior (not appearance). To apply:

1. Open Sidebery → Settings (gear icon) → **Help** section → **Import addon data**
2. Select the `sidebery-settings.json` from the FlexFox `Sidebery/` folder

**Key settings baked into this JSON**:

| Setting | Value | Effect |
|---|---|---|
| `tabsTree` | `true` | Enables **tree-style indented tabs** (child tabs under parent) |
| `groupLayout` | `grid` | **Tab groups display as a grid** of page previews — this creates the "folder" grid view |
| `groupOnOpen` | `true` | Automatically groups new tabs opened from a parent |
| `tabsTreeLimit` | `2` | Limits tree depth to 2 levels |
| `navBarLayout` | `horizontal` | Top navigation bar is horizontal (not vertical) |
| `pinnedTabsPosition` | `panel` | Pinned tabs appear at the top of the panel |
| `pinnedTabsList` | `false` | Pinned tabs shown as grid, not list |
| `sortGroupsFirst` | `true` | Groups (folders) sorted to top |
| `showNewGroupConf` | `true` | Shows configuration dialog when creating a new group |
| `previewTabs` | `false` | Tab hover previews disabled (set to `true` to enable) |
| `animations` | `true` | Smooth animations enabled |
| `theme` | `proton` | Uses Proton-style Sidebery theme |
| `density` | `default` | Default spacing density |
| `searchBarMode` | `dynamic` | Search bar appears only when needed |

---

### 3.2 Applying `sidebery-sidebar-style.css`

This is the CSS that **styles the inside of the Sidebery panel**. To apply:

1. Open Sidebery → Settings → **Styles** section → **Edit custom CSS in Styles editor**
2. Paste the entire contents of `sidebery-sidebar-style.css`

**What it does — broken down**:

#### Tabs
- Tab height: **33px**, 94% width, 3px border-radius
- Selected tab: subtle box-shadow highlight
- Hovered tab: color-tinted background

#### Navigation Bar (top of Sidebery)
- **Collapses to icon-only when Sidebery strip is < 50px wide**
- Expands with icons + labels when hovered/opened
- Custom expand icon replaces the default

#### Pinned Tabs
- **5-column grid layout** (this is the creator's "top components" look)
- Favicons scale on hover
- Custom border colors

#### Group Folders
- **Gradient text and icon** — the folder title uses a linear gradient (dark: purple→red, light: red→orange)
- This is exactly how the creator's folders look in the video — distinctive colored headers
- Smooth expand/collapse animations

#### For Catppuccin Mocha colors inside Sidebery, add at the top of the pasted CSS:
```css
#root.root {
  --tabs-font-size: 13px;
  --tabs-height: 33px;
  --color-bg: #1e1e2e;
  --color-fg: #cdd6f4;
  --color-border: #313244;
  --color-highlight: #cba6f7;
}
```

---

### 3.3 Applying `sidebery-group-style.css`

This styles **group pages** — the grid view shown when he clicks a folder/group tab.

1. Open Sidebery → Settings → **Styles** → **Group page styles** (separate tab from sidebar styles)
2. Paste the contents of `sidebery-group-style.css`

**What it controls**:
- Layout: **4-column grid** of tab cards, each **35vh tall**
- Group title: gradient text (dark: yellow-green → red, light: hsl red)
- Background images (commented out by default, can be enabled)
- Card proportions and spacing

---

### 3.4 Creating Folders (Groups) in Sidebery

This is how the creator has those folder-like groupings at the top:

1. **Right-click any tab → Group** — creates a group containing that tab as a child
2. **Or**: Right-click in blank space in Sidebery → **Create group** — makes a standalone group
3. Groups appear as collapsible tree nodes; when collapsed they show as a single "folder" row
4. With `sortGroupsFirst: true` (set in the JSON), all groups float to the top
5. The **grid view** (from `groupLayout: grid`) is what displays inside a group when clicked

**The "top components" effect** in the video is the **pinned tab grid** — Sidebery pins important tabs and the `sidebery-sidebar-style.css` displays them as a 5-column grid at the very top of the panel, visually resembling app launcher folders.

---

## PART 4 — The "UC" Extension

Based on the FlexFox README referencing "UserChrome Toggle Extended" and the description of **Ctrl+Shift+1–4 keyboard shortcuts** for 4 layout modes, combined with the "UC" lettering on the icon:

The extension is **"userchrome-toggle-extended-2"** by **Naezr**:

> `https://github.com/Naezr/userchrome-toggle-extended-2`

The original version was by nicowillis. The v2 rewrite by Naezr (latest release: v2.0.1, August 2024) is the active maintained version. Its icon prominently displays **"UC"** (short for UserChrome).

**What it does**:
- Provides **6 independent CSS toggle switches** accessible from a browser toolbar button
- Each toggle injects a CSS selector into `userChrome.css` that activates/deactivates a block of styles
- No Firefox restart needed — changes apply instantly
- Keyboard shortcuts are fully customizable in the extension's settings page

**How FlexFox uses it**:
The README states it enables **4 layout modes** via Ctrl+Shift+1–4. In practice, you'd add blocks like this to `userChrome.css`:

```css
/* Toggle 1: hide everything for focus mode */
:root[uc-toggle-1] #navigator-toolbox { display: none; }

/* Toggle 2: minimal sidebar */
:root[uc-toggle-2] #sidebar-box { width: 44px !important; }
```

The creator's video likely shows him switching between presets (normal view, focus mode, presentation mode, etc.) using these hotkeys.

**To install it**: Go to the GitHub repo above → Releases → download the `.xpi` file → open Firefox → drag the `.xpi` onto the browser window, or use `about:addons → Install Add-on From File`.

> **Note**: It is not on addons.mozilla.org due to using `userChrome.js` techniques. It requires a separate companion file called `userchrome-toggle.uc.js` installed via a `utils/` folder in your chrome directory (part of the older UC.js loader ecosystem).

---

## PART 5 — The `user.js` File (Automated Config)

The repo ships `scripts/user.js` which pre-configures ALL the required and common optional preferences. Copy it to the **root of your Firefox profile folder** (same level as the `chrome/` folder). Firefox reads it on startup and applies every `user_pref()` call automatically.

**Key sections it pre-configures**:

```js
// REQUIRED
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
user_pref("svg.context-properties.content.enabled", true);
user_pref("sidebar.visibility", "always-show");

// Style choices (edit these to taste)
user_pref("uc.flex.style-sidebar-stripe-color", 7);    // violet accent
user_pref("uc.flex.style-toolbar-bgcolor", 1);          // Tokyo Night
user_pref("uc.flex.style-urlbar", 1);                   // pill style
user_pref("uc.flex.style-window-controls", 1);          // macOS style
user_pref("uc.flex.style-tab-items", 1);
user_pref("uc.flex.style-tab-groups", 1);

// Layout
user_pref("uc.flex.enable-rounded-web-content", 1);
user_pref("uc.flex.sidebery-allow-resizable-width", true);
```

Edit this file **before copying it to your profile**, or adjust settings via `about:config` afterwards.

---

## PART 6 — Quick-Start Recipe for Replicating the Creator's Setup

Based on analysis of all files, here is the likely configuration:

### `about:config` settings to apply:

```
uc.flex.style-sidebar-stripe-color                  → 7 (violet) or 8 (purple)
uc.flex.style-sidebar-stripe-color-use-gradient     → true
uc.flex.style-toolbar-bgcolor                       → 1 (Tokyo Night dark)
uc.flex.style-urlbar                                → 1 (pill style)
uc.flex.style-window-controls                       → 1 (macOS style)
uc.flex.auto-hide-navbar-icons                      → true
uc.flex.auto-hide-urlbar-icons                      → true
uc.flex.enable-rounded-web-content                  → 1
uc.flex.style-tab-groups                            → 1
uc.flex.style-tab-groups-add-transition             → 2
uc.flex.style-tab-items                             → 1
uc.flex.style-tab-items-add-hover-trail             → true
uc.flex.sidebery-allow-resizable-width              → true
uc.flex.sidebery-fast-hover-expand                  → true
uc.flex.enable-colored-bookmarks-folder-icons       → 1
uc.flex.style-sidebar-stripe-color-apply-to-all-icons → true
uc.flex.max-visible-vertical-pinned-tabs            → 4
```

### Sidebery setup order:
1. Install Sidebery from addons.mozilla.org
2. Import `sidebery-settings.json` via Sidebery → Settings → Help → Import addon data
3. Paste `sidebery-sidebar-style.css` into Sidebery → Settings → Styles → Sidebar CSS editor
4. Paste `sidebery-group-style.css` into Sidebery → Settings → Styles → Group page styles
5. Create groups by right-clicking tabs → **Group**
6. Pin most-used tabs (they form the top grid)

### Custom colors for Catppuccin Mocha (`uc-user-settings.css`):
```css
:root {
  --uc-sidebar-header-stripe: #cba6f7; /* Catppuccin Mauve */
  --uc-bgcolor: #1e1e2e;               /* Catppuccin Mocha base */
  --uc-urlbar-bg: #181825;
  --uc-urlbar-outline: #585b70;
}
```

---

## PART 7 — macOS M1 Specific Notes

| Topic | Note |
|---|---|
| **Mica effects** | All `uc.flex.browser-mica-*` prefs are Windows 11 only — skip entirely |
| **Window controls** | Already on the left natively. `move-window-controls-to-left` is redundant |
| **Wallpaper** | The custom wallpaper feature works on macOS |
| **Font rendering** | macOS has superior subpixel rendering — `add-ui-text-stroke` may look too heavy; test before keeping |
| **Firefox 150** | FlexFox v6.0.6 was tested up to ~Firefox 147. At 150, some temporary fixes in `uc-browser.css` may already be resolved. If anything looks broken, check the FlexFox GitHub issues page |
| **Profile folder** | On macOS: `~/Library/Application Support/Firefox/Profiles/<profile-id>/` |
