# Chromium Refresh 2023 Design Tokens

Exact visual baseline for Cordicepts Chrome. **Do not invent sizes, radii, colors, or easing curves.** If something is not listed here, ask Toby before guessing. The Theme Core Plugin (M1.1) applies these as CSS variables on the frame.

## Layout geometry

- **Window:** Frameless. No OS titlebar and no min/max/close buttons (Omarchy tiling style).
- **Tab Strip:** Height `34px`, with `8px` top padding.
- **Active tab:** `border-radius: 8px 8px 0 0`, plus Chromium-style inverted (concave `8px`) corners where the tab meets the toolbar so the toolbar appears to wrap into the tab.
- **Inactive tab dividers:** Hairline `1px × 16px` between inactive tabs.
- **Toolbar:** Height `40px`.
- **Pill URL bar:** Height `32px`, `border-radius: 9999px`.
- **Nav / menu icon buttons:** `28px × 28px` with a circular hover state.
- **Favicons and icons:** `16px × 16px`, icon stroke `1.5px`. The bundled SVG icon helper uses this size and stroke, inheriting `currentColor`.
- **Site Info icon:** Chromium Refresh 2023's left-side lock / site-info control inside the pill URL bar, using the same `16px × 16px` icon size. Do not invent a new control size.
- **Hover URL preview pill:** Bottom-left Overlay Slot, height `22px`, `border-radius: 0 4px 0 0` (top-right radius only).
- **3-dot menu Overlay:** Width `240px`, `border-radius: 8px`, subtle elevation shadow `0 2px 8px rgba(0, 0, 0, 0.15)` (light) / `0 2px 8px rgba(0, 0, 0, 0.45)` (dark).

## Motion tokens

Respect `prefers-reduced-motion: reduce` (durations become `0`, spinner does not rotate).

| Motion | Timing |
| --- | --- |
| Tab open / close (width + opacity) | `160ms cubic-bezier(0.2, 0, 0, 1)` |
| Tab hover | `100ms ease` |
| Drag-to-reorder sibling shift | `150ms cubic-bezier(0.2, 0, 0, 1)` |
| Loading spinner | Smooth continuous rotation (paused under reduced motion) |

Use the `150–200ms` range only for these listed tab transitions; do not add bounce or overshoot.

## 4-Edge Host Layout

Default layout is pure Chromium Refresh 2023: `tabs` then `toolbar` on `top`, using the Tab Strip (`34px`) and Toolbar (`40px`) heights above. The Page View fills the remaining rectangle.

- Any chrome plugin may move to `top`, `bottom`, `left`, `right`, or `hidden`, and several edges may be occupied at once. The Host measures each occupied edge and computes Page View bounds as `x: left, y: top, width: winW - left - right, height: winH - top - bottom`.
- **Chrome visibility:** `visible` (default), `hidden`, or `auto-hide`. A tucked or hidden bar contributes `0` thickness. `Ctrl+L` reveals an auto-hidden URL bar, then tucks it away after navigation.
- **Vertical tabs:** When the `tabs` plugin is on `left` or `right`, it becomes a vertical tab list. Horizontal strips on `top` / `bottom` keep the `34px` height above. Do not invent a vertical-tab width — measure the Slot and dial it in during the M1.2 Visual Polish Gate.
- **Optional `chrome.css`:** Users may add `~/.config/cordicepts/chrome.css` for tweaks. It can restyle Chrome; it must not replace these geometry or motion tokens as the default baseline.
- **Fullscreen:** HTML5 fullscreen hides chrome on all four edges.

## Shared CSS Theme Tokens

Every UI Plugin must use these variables — never hard-code palette colors.

| Token | Role |
| --- | --- |
| `--c-frame-bg` | Tab-strip / window frame behind inactive tabs |
| `--c-tab-active-bg` | Active tab surface (matches the toolbar) |
| `--c-tab-hover-bg` | Inactive tab hover surface |
| `--c-toolbar-bg` | Toolbar behind nav controls and the URL bar |
| `--c-omnibox-bg` | Pill URL bar fill (unfocused) |
| `--c-omnibox-focus-ring` | Pill URL bar focus ring |
| `--c-text` | Primary Chrome text |
| `--c-text-muted` | Secondary / dim Chrome text |
| `--c-border` | Hairlines and subtle dividers |
| `--c-accent` | Interactive accent (focus, active icon, highlights) |
| `--c-private-frame-bg` | Private / Incognito window frame tint |

### Chromium Refresh 2023 defaults

```css
:root,
[data-theme="light"] {
  --c-frame-bg: #dee1e6;
  --c-tab-active-bg: #ffffff;
  --c-tab-hover-bg: #f2f2f2;
  --c-toolbar-bg: #ffffff;
  --c-omnibox-bg: #edf2fa;
  --c-omnibox-focus-ring: #0b57d0;
  --c-text: #1f1f1f;
  --c-text-muted: #444746;
  --c-border: #c7c7c7;
  --c-accent: #0b57d0;
  --c-private-frame-bg: #3c2148;
}

[data-theme="dark"] {
  --c-frame-bg: #202124;
  --c-tab-active-bg: #35363a;
  --c-tab-hover-bg: #2b2c2f;
  --c-toolbar-bg: #35363a;
  --c-omnibox-bg: #202124;
  --c-omnibox-focus-ring: #a8c7fa;
  --c-text: #e3e3e3;
  --c-text-muted: #c4c7c5;
  --c-border: #444746;
  --c-accent: #a8c7fa;
  --c-private-frame-bg: #2a1b3d;
}
```

Use the light map when `prefers-color-scheme: light`, and the dark map when `prefers-color-scheme: dark`, unless the Omarchy live theme is applied.

### Omarchy live-theme mapping

When an Omarchy theme is detected, map its current palette onto the same token names (do not introduce a second set of variables):

| Omarchy source | Token |
| --- | --- |
| Background | `--c-frame-bg` |
| A slightly lifted surface (or background + contrast) | `--c-tab-active-bg`, `--c-toolbar-bg` |
| Hover/surface variant | `--c-tab-hover-bg` |
| A slightly sunken/inset surface | `--c-omnibox-bg` |
| Accent / color4 (or the theme's declared accent) | `--c-accent`, `--c-omnibox-focus-ring` |
| Foreground | `--c-text` |
| Muted / comment foreground | `--c-text-muted` |
| Hairline / contrast line | `--c-border` |
| A distinct purple-tinted mix of background + accent | `--c-private-frame-bg` |

If Omarchy theme files are missing or unreadable, fall back to the Chromium Refresh 2023 light/dark defaults above. Geometry and motion tokens never change with the theme.

The Theme Core Plugin syncs this dark/light mode to websites by setting Chromium's `nativeTheme.themeSource` (so pages see the matching `prefers-color-scheme`). Override it in `cordis.yml` with `auto` (default, follow Omarchy / the OS), `dark`, or `light`.

## UI density

The `theme` plugin exposes `density: comfortable | compact` in `cordis.yml`. **`comfortable`** (the default) uses the layout geometry in this file (`34px` tab strip, `40px` toolbar, `32px` pill URL bar, `28px` icon buttons). **`compact`** is a tighter chrome density under the same radii, colors, and motion tokens; lock its exact reduced sizes during the M1.1 Visual Polish Gate — do not invent compact pixel values here.

## Shared UI stylesheet and SVG icons

The Host auto-injects a tiny shared stylesheet, `cordicepts-ui.css`, into every Slot and every `cordicepts://` internal page. It exposes the Theme Tokens above plus base components (buttons, inputs, cards, badges, hover states) so Core and community plugins look cohesive and automatically inherit the Omarchy / Chromium Refresh 2023 theme. Beside it, a tiny crisp single-stroke SVG icon helper (Chromium Refresh 2023 style, `16px`, stroke `1.5px`, inherits `currentColor`) is available to every Slot and internal page. Plugins must use these tokens, components, and icons — never hard-code a one-off palette or blurry raster icons.
