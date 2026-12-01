# CaseControl design system

**Status: decided** (ADR 0001 #30, which amends #23). The owner's choices are listed under
[Decisions](#decisions). Other fixed inputs are ADR 0001 #3, #12 to #16 and #18 to #29. Adopted in
`apps/desktop` (phase 3 brief 02, all seven [migration](#migration) steps).

Files:

- `docs/design-system.md`: this document (rules, components, migration).
- `apps/desktop/src/tokens.css`: the tokens, the one source of truth. It moved here from
  `docs/design-system/tokens.css` during adoption so it lives next to the code and Vite serves it (the dev server
  does not serve files outside the app folder); `main.ts` imports it before `styles.css`.
- `apps/desktop/src/components/ui/`: the primitives, exported from `index.ts`.

## How it is structured

The shape follows redpanda's design system, which works because it is small and lives next to the code:

1. **One token file** with role names (`--bg`, `--surface`, `--text-muted`, `--border-strong`), not colour names.
   Components never use a raw value.
2. **One place for primitives** (redpanda: `src/components/ui.tsx`; here: `apps/desktop/src/components/ui/`).
   Every page imports from there; a page that needs a button uses the Button, it does not style its own.
3. **A few global base rules** in the stylesheet: font, focus ring, text selection, scrollbars, drag region.
4. **Fixed control heights and a short list of variants**, so things line up without per-page tuning.
5. **Decisions with consequences go in an ADR** (redpanda ADR 0005 for the custom title bar; here ADR 0001 #29).

CaseControl adds a third token layer redpanda does not need (redpanda gets it from Tailwind): a raw palette
underneath the roles, so the owner can retune greys without touching role names.

## Principles

1. **The device is the colour.** The UI is neutral greys and white. Saturated colour on screen comes from LED
   previews and colour swatches (ADR #23). The one exception (ADR #30): a muted red for Faulted, errors and danger
   and a muted amber for warnings, as text and thin lines only. Nothing competes with the previews: no gradients,
   glows, glass, coloured accents, emoji or decorative icons. Where the owner asked for icons (ADR #44: sidebar,
   Lighting toolbar and device items; ADR #45: device view), they are monochrome Lucide icons in text colours.
2. **Few, large things with space around them** (ADR #15). Prefer one more scroll over one more column. Large
   spacing separates sections; borders are the exception.
3. **Calm native tool.** System font, Windows conventions (title bar buttons, toggle switches for settings that
   apply immediately, in-app context menus), motion only to soften a colour change.
4. **Words carry meaning.** Status and danger are readable from the text alone; any visual cue is extra. The one
   exception is the [status icon](#status-icon) of a device or hidden zone (ADR #44, #45): a distinct shape per status,
   with the word as its tooltip and in the DOM for screen readers.
5. **Every value comes from a token, every repeated pattern from a primitive.** If a page needs a value that is not
   a token, the token set is wrong or the page is.

## Tokens

All in `apps/desktop/src/tokens.css`. Components and pages use layer 2 and 3 only.

### Layer 1: palette

A single 12-step neutral ramp without tint (R = G = B), `--grey-1` (darkest) to `--grey-12` (white), plus the
two status hues, which are the only non-grey UI colours (ADR #30).

| Token | Value | Used by role |
|---|---|---|
| `--grey-1` | `#0b0b0b` | `--led-off` |
| `--grey-2` | `#141414` | `--bg`, `--accent-text` |
| `--grey-3` | `#1a1a1a` | `--surface` |
| `--grey-4` | `#222222` | `--surface-raised`, `--field-bg` |
| `--grey-5` | `#2a2a2a` | `--surface-hover` |
| `--grey-6` | `#2f2f2f` | `--border`, `--surface-pressed` |
| `--grey-7` | `#3d3d3d` | `--border-strong`, `--field-border`, `--led-border` |
| `--grey-8` | `#6e6e6e` | `--field-border-hover`, `--text-disabled` |
| `--grey-9` | `#8a8a8a` | `--text-faint` |
| `--grey-10` | `#a0a0a0` | `--text-muted` |
| `--grey-11` | `#e8e8e8` | `--text`, `--accent`, `--focus`, `--selection`, `--field-border-focus` |
| `--grey-12` | `#ffffff` | `--accent-hover` |
| `--red` | `#f07178` | `--danger`, `--status-faulted`, `--error` |
| `--amber` | `#d4a54a` | `--warning` |

### Layer 2: roles

| Group | Tokens | Rule |
|---|---|---|
| Surfaces | `--bg`, `--surface`, `--surface-raised`, `--surface-hover`, `--surface-pressed` | Each level is one step lighter. A thing on `--surface` hovers to `--surface-raised`; a thing on `--surface-raised` hovers to `--surface-hover`. |
| Lines | `--border`, `--border-strong` | `--border` divides (list rows, the device view's settings column). `--border-strong` for hover and overlays. |
| Fields | `--field-bg`, `--field-border`, `--field-border-hover`, `--field-border-focus` | Text fields, selects, number fields: a fill one step lighter than the surface and a subtle border (ADR #30). Focus turns the border `--text` and adds the focus ring. |
| Text | `--text`, `--text-muted`, `--text-faint`, `--text-disabled` | Body and names in `--text`; descriptions, labels, hints in `--text-muted`; placeholders and tertiary metadata in `--text-faint`; `--text-disabled` only for disabled controls. |
| Accent | `--accent`, `--accent-hover`, `--accent-text` | Neutral white. Primary button, switch on, selected segment. One primary action per view. |
| Focus, selection | `--focus`, `--selection` | 2 px outline with 2 px offset. Never removed. |
| Status, danger | `--status-faulted`, `--danger`, `--error`, `--warning` | Red for Faulted, errors and danger actions; amber for warnings (a running conflict). Text, 1 px borders and the 3 px notice edge only, never fills or large areas, and never inside the LED stage. |
| LED | `--led-off`, `--led-border` | See [LED and key preview](#led-and-key-preview). |
| Overlay | `--backdrop`, `--shadow-overlay` | Dialog backdrop; the one shadow, for menus and dialogs. |

### Layer 3: scales

**Spacing** (index = multiple of 4 px): `--space-1` 4, `-2` 8, `-3` 12, `-4` 16, `-5` 20, `-6` 24, `-8` 32,
`-10` 40, `-14` 56, `-16` 64.

| Use | Token |
|---|---|
| Inside a control, icon to label | `--space-2` |
| Between related items (label and value, buttons in a row) | `--space-3` |
| Inside a group (settings rows, list item content) | `--space-4` |
| Gap between rows of device items and between groups in the device view's settings column, dialog padding | `--space-6` |
| Page header to content | `--space-10` |
| Between sections | `--space-14` |

**Type.** Font `--font-sans` (Segoe UI Variable, system fallback), `--font-mono` for ids, hex values and firmware
strings.

**Icons** (ADR #43). Every icon is a [Lucide](https://lucide.dev) icon from `@lucide/vue`, imported one by one
(`import { X } from '@lucide/vue'`), drawn in `currentColor` with `aria-hidden`; the control around it carries the
name. No icon fonts, glyph characters or hand-written SVG. Sizes: `--icon-size` (16 px: icon buttons, back link,
eyedropper, the end process / stop service button of a conflict row), `--icon-size-sm` (14 px: menu and list check marks,
dropdown chevrons), `--icon-size-window` (14 px with 1 px strokes: window buttons). Other icons keep Lucide's 2 px
stroke. In use: `Minus`, `Square`, `Copy` (restore), `X` (close, dismiss), `ChevronDown`, `ChevronUp`, `Ellipsis`,
`Check`, `CircleQuestionMark`, `ArrowLeft`, `Pipette`, `CircleStop`; sidebar (ADR #44) `Lightbulb`, `ShieldAlert`,
`Settings`; Lighting toolbar `Power`, `PowerOff`, `Eye`, `EyeOff`, `RefreshCw`, `Sun`; device view (ADR #45) `ArrowLeft`,
`Info`, `Sun`, `Eye`, `EyeOff`, `Ellipsis`, `SquareCheckBig` (Select all), `SquareDashed` (Select none),
`CircleQuestionMark`, `Wand` (mode menu); status `CircleCheck`, `CircleDashed`, `TriangleAlert`, `EyeOff`; device kinds
as listed under [Device item](#device-item).

## Primitive layer

Interactive components are built on [Reka UI](https://reka-ui.com) (`reka-ui`, ADR #43): Dialog and AlertDialog,
DropdownMenu (context menu, menu button, profile dropdown), Popover, Tooltip, Select, Switch, Slider, RadioGroup,
Toggle, Toast, NumberField and Collapsible. Reka supplies roles, keyboard handling and focus; the look comes from
this document and the tokens. Pages import the primitives in `components/ui/`, not Reka. Content that Reka renders
outside the component (portals) is styled by a non-scoped block with `cc-` class names. Hand-written on purpose: the
colour picker's saturation / value area and hue bar (Reka's ColorArea cannot do its 2 % and 10 % key steps), its
swatches, the colour chips in the mode controls and the native checkboxes of the start dialog.

| Token | Size | Weight | Line height | Use |
|---|---|---|---|---|
| `--text-xl` | 28 px | 600 | 1.25 | Page title (h1), one per page |
| `--text-lg` | 18 px | 600 | 1.25 | Section title (h2), dialog titles; list row and conflict row names (400) |
| `--text-md` | 15 px | 400 | 1.5 | Body, controls; device names on Lighting (600) |
| `--text-sm` | 13 px | 400 | 1.5 | Hints, metadata, badges, zone names |

Running text stops at `--measure` (60ch). Numbers that change (values next to sliders, LED counts) use
`font-variant-numeric: tabular-nums`. Sentence case everywhere ("Save to device", not "Save To Device").

**Radius:** `--radius-sm` 6 (LED keys, small swatches), `--radius-md` 10 (controls, menus, notices), `--radius-lg`
18 (device item hover, dialogs), `--radius-full` (pills, dots, switch). The overview preview
keeps 3 px key corners, since 6 px would turn its small keys into dots.

**Elevation.** No shadows in the page, and no cards: content sits directly on `--bg`, and a 1 px `--border` line
divides where space is not enough. A device item hovers to `--surface`; notices are `--surface` boxes. Only overlays (context menu,
dialog, toast, popover, tooltip) add `--shadow-overlay`, to separate them from what they cover.

**Motion.** `--duration` 120 ms, `--ease` ease-out, for `color`, `background-color` and `border-color` only.
Nothing moves, slides, fades in or scales, except the switch thumb (position, same duration). LED colours in the
preview do **not** transition: they mirror the hardware, which is already throttled by the engine (ADR #21), and a
fade makes the preview lag behind the device. `prefers-reduced-motion` sets `--duration` to 0.

**Stacking:** `--z-titlebar` 10, `--z-menu` 20 (also the toast, popover and tooltip), `--z-dialog` 30, `--z-dialog-menu` 40. Nothing
else sets a z-index.

## Layout

The window is at least 860 x 560 (`tauri.conf.json`).

```
┌───────────────┬──────────────────────────────────────────────┐
│ ◉ CaseControl │  (drag region)                   ─   □   ✕   │  32 px, --titlebar-height
│               │                                              │
│ (i) Lighting  │   Page title                      [Action]   │  page header (Lighting: title hidden)
│ (i) Conflicts │   [Lighting controls]       [View actions]   │  toolbar row (optional)
│ (i) Settings  │                                              │  --space-10
│               │   content                                    │
│               │                                              │
│ v0.1.0        │                                              │  version, bottom left
└───────────────┴──────────────────────────────────────────────┘
  220 px           --page-pad-x on both sides
```

- **Sidebar** 220 px, fixed. **Content** scrolls on its own; the sidebar and the window buttons stay put.
- **Content padding:** `--page-pad-top` 40 px; `--page-pad-x` 56 px, and 32 px when the window is narrower than
  1100 px. At the minimum width this leaves 576 px of content (about 15 px less while the page scrolls).
- **Breakpoints:** besides that one by window width, two layout breakpoints: the Lighting toolbar below 964 px window
  width ([Page header](#page-header)), and the device view's settings column at 700 px of content width, a container
  query (below). Neither can use custom properties, so each number is in its component and here.
- **Page widths:** text pages (Profiles, Conflicts, Settings) stop at `--page-max-text` 760 px, left aligned. The
  device pages are fluid up to `--page-max-wide` 1440 px (ADR #28).
- **Device grid** (Lighting, ADR #44): `repeat(auto-fill, minmax(max(var(--device-column-min), a third), 1fr))`, so
  never more than three columns; row gap `--space-6`, column gap `--space-4`, plus each item's `--space-4` padding.
  With `--device-column-min` 280 px: 2 columns at 860 and 1100 px, 3 at 1600 px and wider. The grid has a negative
  margin of `--space-4` (top and sides), so previews and names line up with the toolbar's edges and only the hover
  tint reaches outside.
- **Device view** (ADR #45): the header row, the faulted or hidden notices, the selection row, then two columns: the
  preview stage, and to its right the settings column behind a 1 px `--border` line, `--space-8` on both sides of the
  line. The preview is centred in the area left of the line, horizontally and vertically within the row's height (the
  column's, when that is taller), so a device with few LEDs does not look lost in a corner. The selection row stays at
  the top left. Notices of header and stage actions (More actions, brightness, hiding a zone:
  "Saved to the device.", errors) show under the header, because a stacked column can be far below it; notices of the
  column's own controls show in the column. The column's content is `--device-controls-width` (300 px: swatches wrap six
  and five, as in the colour popover), top to bottom `--space-6` apart: mode menu; colour picker, white level sliders
  and / or the mode's controls; the column's error notices; LED count (h2, `--space-4` more above it). Below
  **700 px of content width** (window narrower than about 984 px while the page does not scroll, 999 px while it does)
  the column drops under the preview, at the same 300 px, with the line above it, and the preview is centred
  horizontally. So the default 1100 px window is side by side (a full-size keyboard's keys are about 15 px there, 39 px
  at 1600), and the 860 px minimum is stacked.

  ```
  <  [kbd] Keyboard  (v) (i)              [sun] ──●── 100 %  [eye] [...]

  All visible zones  [all] [none] [?]
                                       | [mode] Static (per LED) v
                                       | o o o o o o
               preview                 | o o o o (pip)
                                       |
                                       | LED count
                                       | Header
                                       | [ 30 ]  0 to 120
  ```

- **Vertical rhythm:** page header to content `--space-10`; section to section `--space-14`; inside a section
  `--space-4`; a section starts with an h2.
- **Forms in rows:** label column 120 px, control up to `--control-max-width` (320 px), value 48 px (the former
  ModeControls grid) is the Field layout for every labelled control. Settings rows, switch rows and stacked fields
  stop at `--row-max-width` (640 px).

## Components

Where they live: `apps/desktop/src/components/ui/`, one `.vue` file per primitive and an `index.ts` that
re-exports them, so pages write `import { Button, Notice, StatusBadge } from '../components/ui'`. Native elements
(`button`, `input`, `select`) keep a base style in `styles.css` so plain markup already looks right; a component
exists where there is structure, state or accessibility wiring to share. Composite feature components
(DevicePreview, ColorPicker, ModeControls, BrightnessSlider) stay in `components/` and are built from the
primitives.

Each entry: anatomy, variants, states, rules. "States" always includes `:focus-visible` (focus ring) and disabled
unless noted.

### App shell, sidebar and title bar

- **Anatomy:** grid of sidebar (`--sidebar-width`) and content. Sidebar: the app icon and "CaseControl" at the top
  (`--text-lg`, 600, in the drag region) with `--space-4` above it, so it does not sit under the window edge (it
  does not line up with the content's title strip), then the nav `--space-6` below. At the bottom left the app
  version ("v0.1.0", from `app_info`), `--text-sm`, `--text-muted`, inset `--space-3` like the nav item text; it is
  left out when `app_info` fails.
- **Brand icon** (ADR #37): the bundle icon from `src-tauri/icons`, `--brand-icon-size` (24 px, between the name's
  cap height and the control height), vertically centred, `--space-2` left of the name, decorative (`alt=""`). A
  `srcset` of `32x32.png`, `Square44x44Logo.png` and `128x128.png` lets the browser take 32 px at 100 % and 44 px
  at 150 %, so it stays sharp at both. Content: a 32 px top strip that is a drag region, with
  minimise, maximise/restore and close at the top right, each `--window-button-width` x `--titlebar-height`. The
  shell also renders the window's one Toast.
- **Nav item:** `--control-height`, padding `--space-3`, `--radius-md`, `--text-muted`. Hover and current:
  `--text` on `--surface-raised`. Current item also gets `aria-current="page"`. Icon and text (ADR #44): Lighting
  `Lightbulb`, Conflicts `ShieldAlert`, Settings `Settings`, `--icon-size` in the item's text colour, centred in a box
  as wide as the brand icon with `--space-2` after it, so the icons sit under the brand icon and the labels line up
  with "CaseControl". The version line keeps its inset at the left edge of that column.
- **Window buttons:** Lucide `Minus` (minimise), `Square` (maximise), `Copy` (restore), `X` (close),
  `--icon-size-window` with 1 px strokes, `--text-muted`. Hover `--surface-hover` with `--text`, pressed `--surface-pressed`. Close hovers grey too,
  not red (ADR #23). Close hides to tray. No focus ring offset into the window edge: use `outline-offset: -2px`.
- **Rules:** nothing else goes into the title strip. Double-click on the strip toggles maximise. The shell is
  being built by the current phase 3 work (brief `docs/briefs/phase3/01-hide-layout-frame.md`); this entry
  describes the target, and the values align with what lands.

### Page header

- **Anatomy:** h1 with an optional status badge next to it, at most one description line in `--text-muted` up to
  `--measure`, and the view actions (slot `actions`) at the top right. A page with a back link uses the detail header
  instead.
- **Detail header** (prop `back`, the device view, ADR #45), one row, vertically centred: on the left the back link as
  an icon (`ArrowLeft`, the look of an [Icon button](#icon-button), name and Tooltip "Lighting"; its arrow sits on the
  content's left edge), the kind icon (slot `lead`, `--text-muted`), the name as the h1 (`--text-xl`), then slot
  `badge`: the [status icon](#status-icon) and the [Popover button](#popover-button) "Device info". `--space-3` between
  them. On the right: device brightness (slot `controls`, `Sun` icon label), then Show hidden (a toggle icon button as
  on Lighting) and the Menu button "More actions" (slot `actions`, `--space-1` apart), each with a Tooltip aligned to
  the right where needed. The slider grows to `--toolbar-control-width` and shrinks first; when the whole name does not
  fit beside the right side at its narrowest, the right side moves to a second row, right aligned. A name longer than a
  whole row ellipsizes (full text in the DOM and as native tooltip). The brightness hint stays visible: it hangs under
  the slider in the space below the header, right aligned, without moving the row. Without a title ("Device not
  found") the header is the back icon alone.
- **Hidden title** (`titleHidden`): a top-level page whose name the sidebar already shows (Lighting, Conflicts,
  Settings) has no visible title or description. The h1 stays as a visually hidden heading, so the page keeps its
  accessible name. The toolbar row, if there is one, is the first thing on the page (no gap above it): on Conflicts
  it holds only Scan, left aligned. Without one (Settings) the header takes no space.
- **Toolbar row:** a page with page-wide lighting controls (slot `controls`) gets one toolbar row under the title
  (`--space-6` above it, none with a hidden title): the `controls` group on the left, the `actions` group on the
  right in the same row instead of next to the title. Gap `--space-4` inside a group, `--space-6` between the
  groups. One group is flexible and holds the brightness slider: it is `--toolbar-control-width` (200 px) when there
  is room and shrinks to `--toolbar-control-min-width` (80 px) before anything wraps; only then does the right group
  move to a second row. By default the left group is the flexible one (view actions on a second row are then left
  aligned). The Lighting page (ADR #41, #44) sets `flexActions`: left, the
  profile dropdown, the takeover button (icon and text: `Power` Take over all, `PowerOff` Release all and
  Releasing…), then Show hidden and Rescan as icon buttons `--space-1` apart; right, All brightness (a `Sun` icon as
  the slider's label), the fallback colour button and the help "?" (IconButton in a Tooltip), kept at the right edge,
  also on a second row of their own. Only the takeover button and the profile name are text. The two groups are told
  apart by the space between them, with no divider line (it could be left hanging when they wrap). The colour popover
  and the tooltip open with `align="end"`, so they stay inside the page. With `wrapControls` (Lighting only), below
  964 px window width (content under 680 px; a media query, since custom properties cannot be used there) the left
  group takes the first row on its own and its controls wrap, so at the 860 px minimum nothing runs past the edge.
- **Variants:** list page (title, optional description, actions), detail header (above). There is no metadata line
  under the title; a device's facts (kind, vendor, id, firmware, LEDs) are behind "Device info".
- **Rules:** at most two view actions (Scan; on the device view Show hidden and "More actions"). The primary
  action of a page is in its content, not in the header. `--space-10` below. The toolbar's lighting group holds
  only controls that act at once (BrightnessSlider, compact Switch, a secondary Button, icon buttons in Tooltips). A description is there only
  when the title alone does not say what the page is for; never one that restates the title or the
  controls ("Choose a device to set its colours", "Changes are saved right away").

### Device item

One device on the Lighting overview (`components/DeviceItem.vue`, ADR #44; it replaces the former Tile).

```
▮▮▮▮▮▮▮▮▮▮▮▮▮▮         ▮▮▮▮▮▮▮▮
▮▮▮▮▮▮▮▮▮▮▮▮▮▮
[kbd] Keyboard  (v)    [gpu] Graphics (v)
Static                 Rainbow
```

- **Anatomy:** the overview LED preview directly on `--bg`, no border and no resting fill; `--space-4` below it the
  name block: kind icon (`--text-muted`), name (`--text-md` 600, one line with an ellipsis; the full name stays in the
  DOM and is the name's native tooltip), status icon; below, one muted `--text-sm` line (`lightingLabel`: its own
  mode while released, the hardware mode it is driven with). No kind or vendor text. Padding `--space-4`,
  `--radius-lg`.
- **Alignment:** the preview area takes the row's height (at least `--device-preview-min-height`, 96 px) and the
  preview sits at its bottom; the second line keeps its height when empty. So the name blocks of one grid row line up.
- **Kind icons** (`lib/deviceIcons.ts`, one per `DeviceKind`): `CircuitBoard` Motherboard, `MemoryStick` Dram, `Gpu`
  Gpu, `Fan` Cooler, `RectangleEllipsis` LedStrip, `Keyboard`, `Mouse`, `RectangleHorizontal` Mousemat, `Headset`,
  `Headphones` HeadsetStand, `Gamepad2` Gamepad, `Lamp` Light, `Speaker`, `AppWindow` Virtual, `HardDrive` Storage,
  `PcCase` Case, `Mic` Microphone, `Plug` Accessory, `Grid3x3` Keypad, `Laptop`, `Monitor`, `Box` Unknown.
- **Status:** the [status icon](#status-icon); its word is part of the item's text.
- **In code:** the preview comes after the name block in the DOM (shown above it with `order: -1`) and is
  `aria-hidden`: Chromium stops building a link's name from its content after about a hundred nodes, so LEDs first
  would leave a keyboard's link without a name. The item reads as name, status, line.
- **States:** the whole item is the link. Hover tints it `--surface` (nothing else); focus ring; **hidden** (ADR #27,
  only when "Show hidden" is on): preview, kind icon and name at 45 % opacity, the `EyeOff` status icon, no hover
  tint, not a link, still focusable, context menu works.
- **Rules:** right-click or Shift+F10 opens the item's context menu.

### Status icon

- **Anatomy** (`components/StatusIcon.vue`, ADR #44, #45): one icon at `--icon-size`; Active `CircleCheck` (`--text`),
  Released `CircleDashed` (`--text-muted`), Faulted `TriangleAlert` (`--status-faulted`), Hidden `EyeOff`
  (`--text-faint`). The word is a Tooltip on the icon and, visually hidden, text next to it for screen readers.
- **Behaviour:** the tooltip shows on hover only: the anchor is not focusable, since it may sit inside a link.
- **Use:** device items on Lighting, the device view's header, and "Hidden" at a hidden zone's name on the stage and
  at its LED count field.

### Button

| Variant | Look | Use |
|---|---|---|
| `secondary` (default) | `--surface-raised`, 1 px `--border`, `--text` | Almost everything |
| `primary` | `--accent` fill, `--accent-text`; hover `--accent-hover` | The one main action of a view: "Save current as…", the empty-state Rescan |
| `ghost` | no fill or border, `--text-muted`; hover `--text` | Low-weight actions in rows (Rename), zone names on the stage |
| `danger` | like `secondary` (`--surface-raised`, 1 px `--border`), text in `--danger`; hover border `--danger` | End process, Stop service, Delete, "Save to device" as the confirm button of its dialog |

- **Sizes:** `md` `--control-height` (36 px), padding 0 `--space-4`; `sm` `--control-height-sm` (28 px), padding
  0 `--space-3`, for list rows and dense control groups.
- **States:** hover (one surface step up), pressed `--surface-pressed`, focus ring, disabled (`--text-disabled`,
  no hover, cursor default), busy (the label says what is happening, "Scanning…", and the button is disabled; no
  spinner).
- **Rules:** labels are verbs that name the result ("Release", "Save to device", "End process OneApp.exe"). One
  `primary` per view. Danger actions always open a ConfirmDialog first; its confirm button is `danger` too, never
  `primary`, and Cancel has the initial focus.

### Icon button

- **Anatomy:** `--icon-button-size` square, `--radius-md`, one Lucide icon at `--icon-size`, `--text-muted`.
- **Props:** `icon` (a Lucide component); `label` is required and becomes `aria-label` and `title` (the native
  tooltip).
  `noTitle` drops the native `title` when a Tooltip wraps the button, so the two do not show at once. `pressed`
  (optional) makes it a toggle button: `aria-pressed`, and while pressed `--surface-pressed` with a `--text` icon.
  A toggle keeps one accessible name in both states; its icon may change.
- **States:** hover `--surface-hover` + `--text`, pressed, focus ring, disabled.
- **Rules:** only for actions every Windows user reads from the icon alone: window buttons, close in a dialog,
  back, help (`CircleQuestionMark`, label "Help", inside a Tooltip), a row's "More actions" and details chevron.
  The Lighting toolbar adds Show hidden (a toggle, `Eye` while hidden devices are shown, `EyeOff` while not) and
  Rescan (`RefreshCw`, named "Scanning…" while it runs), by the owner's choice (ADR #44): each in a Tooltip whose
  text equals the accessible name, also while disabled; disabled, the icon is `--text-disabled`.
  The device view adds, in the same pattern and by the owner's choice (ADR #45): Show hidden, "Device info" (a Popover
  button), "More actions" (a Menu button), Select all (`SquareCheckBig`) and Select none (`SquareDashed`), and help.
  Its back link looks like an icon button and has the same tooltip.
  Anything else gets a text button. One exception (ADR #43): a conflict row's End process and Stop service (see
  [Conflicts list](#conflicts-list)), which are not this primitive but the small `danger` Button, square, with only
  the icon.

### Tooltip

- **Anatomy** (`components/ui/Tooltip.vue`, ADR #37): a box below the trigger, `--space-2` gap, left aligned to it
  (with `align="end"` right aligned, for a trigger at the right end of a row, so it never runs past the page edge):
  `--text-sm` `--text` on `--surface-raised`, 1 px `--border-strong`, `--radius-md`, `--shadow-overlay`, padding
  `--space-2` `--space-3`, up to `--tooltip-max-width` (280 px), `--z-menu`. Text only.
- **In code:** prop `text`; the default slot is the trigger and gets `describedBy`, the id of the tooltip text, for
  its `aria-describedby`; `align` (`start` default, `end`). A hidden copy of the text with `role="tooltip"` is
  always in the DOM (`display: none`, so it never widens the page or adds a scrollbar), so screen readers read it
  with the trigger; the visible box is portalled and only there while open. The trigger sits in a wrapping span, so
  a disabled button still shows its tooltip on hover.
- **Behaviour:** shows on hover and on keyboard focus (`:focus-visible`, not after a click), stays while the
  pointer is on the trigger or the tooltip (the gap belongs to the tooltip), Escape hides it (WCAG 1.4.13). While
  the trigger has keyboard focus a passing pointer does not close it. No delay and no animation. At the window edge
  it flips or shifts to stay visible; scrolling the page closes a hover tooltip. With `suppressed` it stays closed
  while the trigger's own popover or menu is open.
- **Rules:** for a short explanation that does not fit a label (the help "?" on Lighting and in the device view's
  selection row), and for the name behind an icon (Lighting toolbar, status icons, the device view; ADR #44, #45). Never the only place of
  information a control needs to work, never interactive content. An IconButton trigger sets `noTitle`.

### Popover button

- **Anatomy** (`components/ui/PopoverButton.vue`, ADR #45): an Icon button that opens a panel `--space-2` below it,
  left aligned: `--surface`, 1 px `--border-strong`, `--radius-md`, `--shadow-overlay`, padding `--space-4`, as wide as
  its content up to `--popover-width`, `--z-menu`, portalled, kept inside the window.
- **In code:** props `label` (name of button and panel, and the button's Tooltip) and `icon`; the default slot is the
  content.
- **Behaviour:** the button toggles it (`aria-haspopup="dialog"`, `aria-expanded`); the Tooltip is suppressed while
  open. Non-modal: Escape closes it and returns focus to the button; a click outside or moving focus out closes it.
- **Use:** "Device info" (`Info`) in the device view: a small key-value list (Kind, Vendor, Id, Firmware, LEDs).
- **Rules:** for facts people may want to copy, which a Tooltip cannot offer.

### Colour button

- **Anatomy** (`components/ColorButton.vue`, ADR #37): a circle `--control-height` across, filled with the current
  colour, 1 px `--led-border` (hover `--text-muted`), like a swatch. While its popover is open it has the selection
  outline (2 px `--selection`, 2 px offset). Below it a popover with a ColorPicker: `--surface`, 1 px
  `--border-strong`, `--radius-md`, `--shadow-overlay`, padding `--space-4`, width `--popover-width` (320 px: the
  swatches in rows of six and five), `--space-2` below the circle, `--z-menu`, left aligned to the circle (with
  `align="end"` right aligned, for a circle at the right end of a row).
- **In code:** props `modelValue`, `label` (the accessible name of the circle and the popover), `disabled`, `align`; emits
  the picker's `update:modelValue` (live while dragging) and `change` (final value of a gesture).
- **Behaviour:** the circle toggles the popover (`aria-haspopup="dialog"`, `aria-expanded`). On open, focus moves
  to the current swatch (else the first). The popover is non-modal: Escape closes it and returns focus to the
  circle; a click outside or moving focus out closes it. Disabled: 50 % opacity, the popover closes. It is a Reka
  Popover, rendered in place (not portalled), so Tab moves on into the page.
- **Use:** the fallback colour in the Lighting toolbar ("Fallback colour", see Device states).

### Colour picker

- **Anatomy** (`components/ColorPicker.vue`, ADR #20): a row of swatch circles (`--control-height`), then the free
  picker folded out below it: saturation/value area, hue bar, hex field.
- **Custom toggle** (ADR #37): the last circle of the swatch row, same size and edge, `--surface-raised` with an
  eyedropper icon (Lucide `Pipette`, `--icon-size`, `--text-muted`; hover `--surface-hover` + `--text`).
  Accessible name "Custom colour", `aria-pressed` while the free picker is open; pressed look `--surface-pressed`,
  `--text` icon, `--text-muted` edge. It only folds the free picker out and in; it does not sample the screen.

### Switch

- **Anatomy:** row with label (`--text`) and hint (`--text-sm` muted) on the left, switch on the right, row
  max 640 px. Track `--switch-width` x `--switch-height`, `--radius-full`.
- **States:** off: track `--surface-raised`, 1 px `--field-border-hover` (3.41:1, the switch keeps a visible edge),
  thumb `--text-muted`. On: track `--accent`,
  thumb `--accent-text`. Disabled: 50 % opacity on the track only, label `--text-disabled`.
- **Rules:** for settings that apply at once (all of Settings). Show hidden is a toggle icon button on Lighting and in
  the device view (ADR #44, #45), so the `compact` variant is currently unused. `role="switch"`,
  `aria-checked`, Space toggles, the whole row is the click target (the row is Reka's switch button). A checkbox stays only for "select several items
  in a list" (none yet).

### Segmented control

- **Anatomy:** a row of 2 to 4 equal buttons inside one `--field-border` outline on `--field-bg`, `--radius-md`,
  `--control-height`.
- **States:** selected segment `--surface-hover` with `--text`; others `--text-muted`, hover `--text`. Focus ring
  on the group's selected segment.
- **Rules:** for 2 to 4 short, mutually exclusive options visible at once: Direction (Left / Right, Up / Down,
  Horizontal / Vertical). Five or more options or long labels use a Select. `role="radiogroup"`, arrow keys move
  the selection (Reka RadioGroup: one value is always selected, arrows wrap).

### Slider

- **Anatomy:** label (Field), Reka Slider, value readout at the right in tabular figures.
- **Look:** drawn like the native Chromium range it replaced: a `--slider-track-height` track
  (`--field-border-hover`), filled with `--accent` up to a round `--slider-thumb-size` `--accent` thumb (hover
  `--accent-hover`); width fills the Field's control column (max 320 px).
- **States:** dragging sends live (ADR #21); disabled: track `--border-strong`, fill and thumb `--text-disabled`.
- **In code:** `update:modelValue` while dragging, `change` after the last update when a drag ends (also one that
  ends where it started) and with every key step. The thumb is the focusable `role="slider"`, so `id` and `aria-*`
  go to it; a Field label names it through the slot's `labelId`.
- **Rules:** always show the value. Where an exact number matters (frame rate), pair it with a NumberField that
  edits the same value.

### Brightness slider

- **Anatomy:** a Field in the row layout with a Slider from 0 to 100 and the readout "N %"
  (`components/BrightnessSlider.vue`, ADR #33). Props: `label`, `value` (percent), `send(percent, persist)`,
  optional `disabled` and `hint`; emits `error`.
- **Behaviour:** while dragging it sends live with `persist = false`, coalesced so only the newest value is in
  flight (`latestSender`). When the drag ends it drops the queued live value, waits for the one in flight and sends
  the final value once more with `persist = true`, which is the one that gets saved. Until that send has finished
  it shows its own value, so a device refresh in between cannot pull the thumb back.
- **Icon label** (ADR #44): with the `icon` prop the visible label is that icon (`--icon-size`) with the label as its
  Tooltip (`ui/IconLabel.vue`); the label text stays, visually hidden, as the slider's accessible name (Field's
  `label` slot). Both uses have it (`Sun`): All brightness on Lighting and Brightness in the device view (ADR #45).
- **Layout:** the inline Field layout (label at its own width, slider `--toolbar-control-width` down to
  `--toolbar-control-min-width`, readout), since it always sits in a page toolbar.
- **States:** disabled (engine down, device locked, a rescan or Release all running on the Lighting page, a device
  the engine cannot take over: "Set a colour or mode first.", a hardware mode without a brightness parameter: "This
  mode has no brightness setting."). A failed send is emitted as `error`; the page shows it as an inline Notice.
- **Takes over:** on a released device it takes control like every lighting control: with its last setting, else
  its own mode as read back, else the fallback colour (ADR #36, #37), as the engine reports it
  (`DeviceView.takeover`). Only a device the engine cannot take over at all (no direct mode and no mode that takes a
  colour, nothing stored or read back) gets a disabled slider with the hint "Set a colour or mode first."
- **Rules:** every brightness control is this component (master brightness, labelled "All brightness", on the
  Lighting page; device brightness on a device page), usually in the PageHeader `controls` row. The `send` callback decides what `persist` saves;
  the slider never saves on its own.

### Number field

- **Anatomy:** Reka NumberField with a text input (`role="spinbutton"`, no spin buttons), width set in `ch` for the
  longest value plus 4ch, tabular figures, then the allowed range as a `--text-sm` muted hint ("1 to 60",
  "0 to 120").
- **States:** focus (border `--field-border-focus` plus the focus ring), invalid (border
  `--error`, `aria-invalid`, inline error under the field),
  disabled.
- **Rules:** commits on blur or Enter, not per keystroke; arrow keys, Page Up / Down, Home / End and the wheel
  (while focused) step and commit at once. Out-of-range input: clamp to the range on commit and keep the hint
  visible (decision 12). Characters that cannot be part of a number cannot be typed; an empty field goes back to the
  current value. The component renders the range hint itself.

### Text field

- **Anatomy:** `--control-height`, padding 0 `--space-3`, `--field-bg`, 1 px `--field-border`, `--radius-md`.
  Placeholder `--text-faint`. Monospace variant for hex values.
- **States:** hover border `--field-border-hover`; focus border `--field-border-focus` (12.98:1 against the fill)
  plus the 2 px focus ring, so a focused field is unmistakable even though the resting edge is subtle; invalid
  border `--error` plus the inline error; disabled (`--text-disabled`, fill `--surface`, border `--border`).
- **Rules:** every field has a visible label (Field) or, inside a one-field form such as "Profile name", an
  `aria-label` plus a placeholder that names it. Text selection is allowed in fields and in the copyable text listed
  under [Text selection](#text-selection).

### Field

- **Anatomy:** label (`--text-muted`), control, optional hint and inline error below. Four layouts: stacked
  (label above), row (label column 120 px, control column up to 320 px, value column 48 px; the default), column (for a
  narrow column such as the device view's settings, ADR #45: label above, control with the readout beside it in 48 px,
  right aligned; without a readout the control takes the whole width) and inline (label at
  its own width, control `--toolbar-control-width` shrinking to `--toolbar-control-min-width` in a tight toolbar,
  value at its own width; for a page toolbar).
- **Wiring:** the default slot receives `id` (for the control, so the label's `for` works), `describedBy` (hint and
  error ids) and `invalid`. With `group`, the label names a `role="group"` instead of one control (colour chips,
  segmented control).
- **Icon label:** `ui/IconLabel.vue` in the `label` slot shows an icon with the label as its Tooltip and keeps the text,
  visually hidden, as the control's name: the brightness sliders (`Sun`) and the device view's mode menu (`Wand`,
  "Mode"; inline layout with the select over the rest of the column).
- **Rules:** wraps every labelled control so labels, hints and errors line up across pages.

### Select and menu

- **Select** (`components/ui/Select.vue`, Reka Select, ADR #43): a trigger styled like a text field (same fill,
  border and focus) with a `ChevronDown` at the right, as wide as its longest option up to `--control-max-width`.
  The list opens below it, at least as wide as the trigger and `--menu-min-width`, looks like the context menu
  (items `--control-height-sm`) and marks the chosen option with a check. Options are the `options` prop
  (`value`, `label`, `disabled`); disabled placeholder options ("Device default", "Off") stay in the list and cannot
  be chosen. Used for the mode menu and other lists of 5+ options.
- **Keyboard:** Enter, Space and the arrow keys open the list (they no longer change the value of a closed select);
  arrows and typing move, Enter chooses, Escape closes and returns focus to the trigger.
- **Rules:** a menu of actions or the profile list uses the context menu below.

### Context menu

- **Anatomy:** `--surface`, 1 px `--border-strong`, `--radius-md`, `--shadow-overlay`, padding `--space-1`,
  min width `--menu-min-width`. Items `--control-height-sm`, padding 0 `--space-3`, `--text-md`. Optional
  separator: 1 px `--border`, `--space-1` margin.
- **States:** item hover and keyboard focus `--surface-hover`; disabled item `--text-disabled`.
- **Behaviour:** opens at the pointer, clamped inside the window; also opens with Shift+F10 or the Menu key on a
  focused device item or zone. Arrow keys move, Enter activates, Esc or a click outside closes and returns focus to the
  element that opened it. One level, no submenus. `role="menu"`, `role="menuitem"`, `--z-menu`. Pages pass
  `menuPoint(event)` as the position: a keyboard-opened menu has no pointer, so it opens at the focused element. A
  hidden device item is not a link but stays focusable (`tabindex="0"`) so its menu (Unhide) is reachable by keyboard.
  Tab, scrolling, resizing and leaving the window close it too.
- **In code:** `ContextMenu` is a Reka DropdownMenu anchored to a point; `MenuPanel.vue` is the panel it shares with
  the menu button and the profile dropdown (choices are `menuitemradio`).
- **Rules:** the browser menu is suppressed app-wide except in text fields. Every action in a context menu is
  also reachable another way or harmless (Hide / Unhide).

### Menu button

- **Anatomy:** an IconButton with the "More" icon (`Ellipsis`) that opens a menu looking like the context menu
  `--space-1` under itself, right aligned to the button at `--menu-min-width` (a wider menu reaches further right,
  kept inside the window). `components/ui/MenuButton.vue`, props `label`, `items`, `disabled`;
  `aria-haspopup="menu"` and `aria-expanded` on the button. With `tooltip` the name shows in a Tooltip (right aligned)
  instead of the native one, for a button next to other tooltip icons.
- **Behaviour:** the context menu's keyboard and close rules; Esc returns focus to the button, a second press on the
  button closes the menu.
- **Rules:** for the less common actions of one list row, so the row shows one action button, and for the device
  view's own actions, "More actions" with Release and, if the device can save, Save to device (ADR #45; while the
  device is locked or busy the entries are disabled and the button stays usable, so a dialog can give focus back to
  it). Its items are the same labels the buttons would carry; a danger item still opens its ConfirmDialog (the entry
  itself has no danger colour). Not shown when a row has no more
  actions. Unlike a context menu, its items need not be reachable elsewhere: the button is visible and focusable.

### Dialog

- **Anatomy:** backdrop `--backdrop`; panel width `--dialog-width` (max window minus `--space-6` each side),
  `--surface`, 1 px `--border-strong`, `--radius-lg`, `--shadow-overlay`, padding `--space-6`. Title `--text-lg`;
  body `--text-muted`, paragraphs `--space-3` apart; actions right aligned, `--space-6` above, Cancel first.
- **Variants:** Dialog is the shell (title, body slot, `actions` slot, `role` `dialog` or `alertdialog`, `busy`).
  ConfirmDialog sits on top of it (`role="alertdialog"`, `danger` for danger confirms). The shell is Reka's Dialog,
  for `alertdialog` its AlertDialog. The element marked
  `data-autofocus` gets the initial focus.
- **Behaviour:** focus moves to the safe choice (Cancel) on open; focus is trapped inside; Esc and a backdrop
  click cancel unless busy; focus returns to the opener on close.
- **Rules:** the title is a question ("Save to device?"), the confirm label repeats the action ("Save to device"),
  the body says what happens and what cannot be undone. Never `window.confirm` or `alert`.

### Status badge

One pill, `--text-sm`, padding 2 px `--space-2`, `--radius-full`, 1 px border, no fill. The label always carries
the meaning; colour is reserved for the states that need attention.

| Status | Look |
|---|---|
| Active (CaseControl drives the device, also at brightness 0) | `--text`, border `--border-strong` |
| Released (the device shows its own lighting, also before CaseControl ever drove it) | `--text-muted`, border `--border-strong` |
| Hidden | `--text-faint`, dashed border `--border-strong` |
| Faulted | `--status-faulted` text and border |
| Running (conflict) | `--warning` text and border |
| Not running (conflict) | `--text-muted`, border `--border-strong` |
| Active profile | `--text`, border `--text` |

In code: `<StatusBadge status="…">label</StatusBadge>` with `active`, `released`, `hidden`, `faulted`, `running`,
`not-running` and `current` (active profile).

Since ADR #45 no page shows a device status as a badge: Lighting and the device view use the
[status icon](#status-icon) (the four device variants of the badge are unused). The icon always shows the engine's real
status, which it reports with `device-state-changed`; the page never
guesses it.

Severity group headings on the Conflicts page stay headings, not badges.

### Empty state

- **Anatomy:** h2, one or two sentences in `--text-muted` up to 56ch saying why it is empty and what to do, at most
  one action (primary). Left aligned, padding `--space-14` top and bottom. No illustration, no icon.
- **Rules:** used for "No devices detected", "No profiles yet", "Nothing found", "Device not found". Where the
  empty state is the whole page ("Device not found") it is the page's h1 (`level` 1) with the h2 look.

### Notice and inline error

- **Notice** (page level): `--surface`, 1 px `--border-strong`, `--radius-md`, padding `--space-4` `--space-5`,
  max width `--measure` + padding; first line `--text`, details `--text-sm` muted. `--space-6` below.
- **Variants:** `info` (default, `role="status"`); `warning` (`role="status"`, 3 px left edge `--warning`, for
  example "Parts of the scan failed"); `error` (`role="alert"`, 3 px left edge `--error`, for failed actions and the
  engine error). The text stays `--text` / `--text-muted`; only the edge is coloured.
- **Inline error** (field level): `--text-sm`, `--error`, under the field, linked with
  `aria-describedby`; the field gets `aria-invalid`.
- **Rules:** messages say what happened and what to do next. Success messages ("Saved to the device.") use `info`
  and disappear on the next action. Stacked notices are `--space-3` apart. Error notices and inline errors are
  selectable (see [Text selection](#text-selection)). A short confirmation that should go away on its own is a
  Toast, not a Notice.

### Toast

- **Anatomy:** one line of `--text` on `--surface-raised`, 1 px `--border-strong`, `--radius-md`,
  `--shadow-overlay`, padding `--space-2` (`--space-4` on the left), max width `--dialog-width`, and an IconButton
  "Dismiss" (`X`, as the window's close button) at the right. Fixed at the bottom right of the window,
  `--space-6` from both edges, over the content (`--z-menu`; dialogs cover it).
- **Behaviour:** dismisses itself after 5 s or with its button. One at a time: a new toast replaces the current one
  and starts the 5 s again. No animation (see Motion). No pause on hover or while the window is in the background,
  no swipe and no hotkey; while the toast has focus or its button is held down the timer waits. Reka announces each
  toast politely to screen readers.
- **In code:** `components/ui/Toast.vue` (props `toast: { id, text } | null`, `duration` = 5000; emits `dismiss`),
  rendered once by the shell; pages call `showToast(text)` from `stores/toast.ts`.
- **Rules (ADR #36):** only for releases whose result is not visible where the user acted: hiding a driven device
  ("Device released", only if it was driven) and Release all ("1 device released" / "N devices released", the
  number of devices actually released; none, no toast). Errors stay Notices; a toast never carries an action.

### List row

- **Anatomy:** `min-height` 72 px, padding `--space-4` `--space-2`, 1 px `--border` below (the list has one above);
  name (`--text-lg` 400) with optional badge on the left, actions on the right as `sm` buttons (one secondary, the
  rest ghost). Exception: a danger action (Delete) uses the `sm` danger button, not ghost. The first row draws the
  top line, so the list itself needs no border.
- **States:** default, current (badge "Active"), editing (the row turns into an inline form with the same height),
  disabled while busy.
- **Actions:** stay on the right at their width.
- **Rules:** rows are not cards. Used for profiles and for "Found but not started" on Lighting (no actions). Conflict
  findings are table rows since ADR #43 (see [Conflicts list](#conflicts-list)).

### Conflicts list

A column list (ADR #43): one semantic `<table>` for all groups, so the columns line up across every row and group, in
the plain-list look (no header band, cards or zebra; there is no column header row). Each group starts with a heading
row spanning the table (h2), groups `--space-10` apart. The severity groups (High, Medium, Low, Info) contain only
running findings. Findings that are not running, whatever their severity, are in one last group "Not running", in
severity order. Empty groups are hidden.

```
High
────────────────────────────────────────────────────────────────────────────────────────
[Running]      SignalRGB        Corsair K70, ASUS mainboard           [...]  [v]  [(o)]
────────────────────────────────────────────────────────────────────────────────────────
Not running
────────────────────────────────────────────────────────────────────────────────────────
[Not running]  OpenRGB          None of your detected devices    [Turn off autostart] [v]
────────────────────────────────────────────────────────────────────────────────────────
```

- **Columns:** (1) status badge ("Running" or "Not running"); (2) name, `--text-lg` 400, the row header
  (`th scope="row"`); (3) the affected devices, `--text-sm` muted ("None of your detected devices" when none);
  (4) secondary actions, right aligned: Turn off autostart (secondary) or Re-enable autostart (ghost) as an `sm`
  button when it is the finding's first action, a Menu button ("More actions") with every other action, shown only
  when there are any, and the details chevron last; (5) End process / Stop service. Columns 1, 4 and 5 are as wide
  as their widest content; column 5 keeps its width when empty. Name and devices share the rest and wrap, so nothing
  scrolls sideways at the 860 px minimum window (they get narrow there).
- **Rows:** at least 72 px with a 1 px `--border` line above and below, `--space-2` cell padding.
- **End process and Stop service** are one action to the user and have one icon (ADR #43): `CircleStop` at
  `--icon-size`, in a square `sm` danger button in column 5, behind the confirm dialog. The accessible name and
  native tooltip are "End process {name}" / "Stop service {name}"; when several close targets of a row share a name,
  the process id follows ("End process {name} (process 123)"). A finding's first close target is this button; further
  ones are in "More actions", where entries are text.
- **In code:** `components/ui/ExpandableTableRow.vue`, one `<tbody>` per finding (Reka Collapsible rendered as
  `tbody` with the details as a `tr`): props `columns` and `open`; slots `cells`, `actions`, `end`, `notice`,
  `details`. The chevron (`ChevronDown` / `ChevronUp`, "Show details" / "Hide details", with `aria-expanded` and
  `aria-controls`) is part of it. The page owns `open`; open rows stay open across a rescan. The notice and details
  rows span all columns and never change their widths.
- **Result:** the outcome Notice of an action ("Done.", "Some steps did not work.", "Some steps are not confirmed
  yet. Scan again in a moment.", with the result lines) shows under the row it was taken on, above its details,
  until the next action; only when that row is gone after the rescan does it show above the list.
- **Details** (chevron): the catalogue note (muted, up to `--measure`), a key-value list (Vendor, Device families,
  Found, Starts with Windows with each entry's command in `--font-mono`; evidence and commands selectable), the
  permission-prompt note when an autostart change needs one, and "Don't ask again at start" for RGB suites.

### Key-value list

- `<dl>` grid, `max-content 1fr`, gap `--space-2` `--space-6`, `dt` muted, values that are ids in `--font-mono`
  (`dd.mono`, selectable).
  Replaces `.details`, `.facts` and `.info`.

### LED and key preview

The preview is the focus of the app (ADR #15), so it gets the most room and the fewest decorations.

- **Stage** (ADR #45): directly on the page background, no card, border or box; the full content width, or all of it
  left of the settings column. Zones are `--space-6` apart. Every zone is centred: its name
  (with the Hidden icon) above it, each row of dots (also the last row of a wrapped strip), the key grid and single
  swatches. Sizes do not change with centring.
- **LED shapes:** linear zones are round dots, matrix zones are square keys (`--radius-sm`) on the device's grid,
  single zones are a rectangle (`--radius-md`). Sizes scale with the stage width (ADR #28) up to a cap: dot 28 px,
  key by grid, single 160 x 80 px. Overview preview (Lighting): dots 12 to 20 px (long rows wrap), keys up to 28 px
  with a 2 px gap and 3 px corners, a device that is one single zone `--device-swatch-width` (192 x 96 px), a single
  zone next to other zones a third of that (64 x 32 px).
- **Colour:** the fill is exactly what the device shows. `#000000` is drawn as `--led-off`. Every LED has a 1 px
  `--led-border`, so off LEDs stay visible. No transition on the fill (see Motion).
- **What it shows:** while CaseControl drives the device, its colours; while released, the device's own per-LED colours if its driver can read them, else **unknown**: no fill and a
  dashed `--field-border-hover` (3.61:1; both previews sit on `--bg`), so the layout shows without made-up colours. Never draw white or black for a colour that
  is not known.
- **Selection:** 2 px outline in `--selection` with 2 px offset. Hover on a selectable LED: border `--text-muted`.
- **Zone names:** `--text-sm` ghost buttons above each zone; click selects the zone, Ctrl-click adds.
- **Hidden zones** (Show hidden on): name and LEDs at 45 % opacity, the `EyeOff` status icon ("Hidden", not greyed)
  next to the zone name, not selectable. The LED count field of a hidden zone is greyed the same way, with the icon.
- **Selection row** (ADR #28, #45) above the stage, shown while colours can be edited: the selection text (at least 15ch,
  so the buttons do not move), then icon buttons Select all and Select none, `--space-1` apart, and help "?" whose
  Tooltip reads "Click an LED, drag across several, Ctrl-click to add. Right-click a zone to hide it."
- **Rules:** no labels, glows, reflections or device photos in the stage. Swatches and colour chips follow the same
  border and selection rules.

## Device states

- **Released** (the device shows its own lighting): the Released status icon (Lighting and device view);
  the device item's line and the device view's mode menu
  name its own mode when it can be read ("Own lighting (Rainbow wave)", else "Own lighting"); the preview shows its
  own colours or unknown LEDs. Every control stays usable and takes the device over.
- **Off** (ADR #35): brightness 0 (a device's Brightness or All brightness) turns lights off;
  the device stays Active.
- **Release and Save to device** (device view, ADR #45): both are entries of "More actions" in the header. Save to
  device keeps its ConfirmDialog; closing it returns focus to the More button.
- **Take over all / Release all** (Lighting toolbar, one secondary button, ADR #41; Take over all was "Connect
  all" before ADR #37): the button reads "Take over all" while a released, visible device can still be taken over,
  otherwise "Release all"; a running action keeps its label until it ends, and the button keeps the width of its
  longest label (all labels share one grid cell, only the current one is visible; each carries its icon, `Power` or
  `PowerOff`). Take over all takes every
  released, visible, non-faulted device over with the same rules as brightness (ADR #36): last setting, else its own
  mode as read back, else the fallback colour (white unless changed) on every LED, or, without a direct mode, in its
  first mode that takes a colour. Release all hands every device back, is disabled while no device is Active, and
  confirms with a toast ("N devices released"); while it runs the button reads "Releasing…" and All brightness is
  disabled.
- **Fallback colour** (Lighting toolbar, ADR #37, #41; the `default_color` setting, called "Default colour" before): a
  Colour button "Fallback colour" right of All brightness at the right end of the toolbar, followed by the help "?"
  whose Tooltip reads "Take over all gives CaseControl control of every device. A device with nothing else selected
  shows this colour." Both open towards the left (`align="end"`). It only
  feeds later takeovers; changing it does not repaint devices that are already driven. Like a brightness slider it
  goes live while dragging and is saved once with the final value (ColorPicker's `change` event: end of a drag, a
  click, a key step or a hex entry). Its errors are its own Notice, so a colour change clears only those. Disabled
  while a rescan runs, until the settings are loaded, and for the session when settings cannot be saved.
- **Rescan busy** (Lighting): while a rescan runs the Rescan icon button is named "Scanning…" (also its tooltip) and is
  disabled, the toolbar controls (profile, takeover button, Show hidden, All brightness, Fallback colour) are disabled
  (the help "?" stays usable), and the device grid is dimmed to
  50 % opacity (the disabled look of Switch and ColorPicker) and `inert` (no clicks, focus or context menu). The
  page section carries `aria-busy` while it runs.

## Copy and filler

- **No dot separators.** Never join facts with "·" (or "•", "|"). Show a secondary fact on its own line, as a row of
  a key-value list, or drop it.
- **No restating helper text.** No subtitle, hint or note that repeats what the title, the label or the visible
  state already says ("Choose a device to set its colours and effects.", "Set how many LEDs are connected to each
  header.", "Open in the tray without showing this window."). Keep a hint only when it adds a fact the control does
  not show (a range, a side effect, a permission prompt, a non-obvious gesture).
- **No confirmation notices for visible state.** When the result of an action is visible (the status changes to
  Released), no notice repeats it. The two release toasts (ADR #36) are the owner's exception: a hidden
  device disappears, and Release all changes many devices at once.
- **No decorative bits.** No duplicate labels, ornaments or filler lines; controls that belong together sit in one
  row (see the page toolbar), not scattered over several.

## Text selection

The app body is `user-select: none` (a desktop tool: dragging over a page does not paint selections). Text that
people copy into a search or a bug report is selectable (ADR 0001 #32):

- error and fault messages: Notice `error` (the whole notice), the Field inline error, fault and failure texts;
- device ids and other monospace values (`KeyValueList` `dd.mono`);
- conflict evidence: process and service names, paths, autostart entries and their commands, scan errors and
  action results.

Primitives handle their own cases. Elsewhere add the utility class `selectable` from `styles.css`
(`user-select: text`, text cursor). Fields stay selectable as before. Nothing else is.

## Accessibility

Contrast, WCAG 2.x, measured with the decided values:

| Foreground | on `--bg` | on `--surface` | on `--surface-raised` | Target |
|---|---|---|---|---|
| `--text` `#e8e8e8` | 15.04 | 14.20 | 12.98 | 4.5 text |
| `--text-muted` `#a0a0a0` | 7.04 | 6.66 | 6.08 | 4.5 text |
| `--text-faint` `#8a8a8a` | 5.34 | 5.04 | 4.61 | 4.5 text |
| `--text-disabled` `#6e6e6e` | 3.61 | 3.41 | 3.12 | exempt (disabled) |
| `--danger` / `--error` `#f07178` | 6.44 | 6.08 | 5.56 | 4.5 text |
| `--warning` `#d4a54a` | 8.14 | 7.69 | 7.03 | 4.5 text |
| `--field-border` `#3d3d3d` | 1.70 | 1.60 | 1.46 | 3.0 control boundary, **waived** (ADR #30) |
| `--field-border-hover` `#6e6e6e` (also the switch edge) | 3.61 | 3.41 | 3.12 | 3.0 control boundary |
| `--field-border-focus` / `--focus` `#e8e8e8` | 15.04 | 14.20 | 12.98 | 3.0 focus indicator |
| `--border-strong` `#3d3d3d` | 1.70 | 1.60 | 1.46 | decorative only |
| `--border` `#2f2f2f` | 1.38 | 1.30 | 1.19 | decorative only |
| `--accent-text` on `--accent` | 15.04 | | | 4.5 text |

Red and amber pass 4.5:1 even on `--surface-hover` (5.02 and 6.34), so the owner's values are used unchanged.
Fields miss the 3:1 control-edge target by the owner's choice (ADR #30): they are recognisable by their lighter
fill and fixed height, and focus is made unmistakable (white border plus the 2 px ring). Today's faint text
`#6c6f77` (3.70 on bg) is replaced by `--grey-9` for content.

- **Focus:** `:focus-visible` gives a 2 px `--focus` outline at 2 px offset on every interactive element, including
  LED keys and device items. Never `outline: none` without a replacement.
- **Keyboard:** everything works without a mouse. Tab order follows reading order. Context menus open with
  Shift+F10 or the Menu key. Dialogs trap focus and give it back. Zones are selectable by keyboard through the zone
  name buttons and Select all / Select none. Per-LED keyboard selection does not exist yet; if it is added, arrow keys move within
  a zone and Space toggles.
- **Targets:** at least 24 x 24 px (WCAG 2.5.8); controls are 28 or 36 px.
- **Semantics:** native elements and Reka primitives first (`button`, `input`, `dl`), `aria-current` in the nav,
  `role="switch"` / `radiogroup` / `menu` / `alertdialog` on the custom ones, status text in the DOM, not only in a
  colour or shape.
- **Motion:** `prefers-reduced-motion` turns transitions off.

## How to add a component

Mirrors how redpanda grew `ui.tsx`:

1. **Look first.** Can an existing primitive or a new variant of one do it? A variant beats a new component; a
   prop beats a variant.
2. **Put it in `components/ui/`**, named for what it is (`StatusBadge`, not `DeviceStatusPill`), exported from
   `components/ui/index.ts`. Props are the minimum the pages need; accessibility inputs are required props (an
   IconButton without `label` does not compile).
3. **Style with role tokens only.** No hex values, no pixel values except borders and the component's own fixed
   sizes, which go into `tokens.css` under "Component and layout sizes" if more than one place needs them. A new
   role token needs a row in the tables above.
4. **Cover the states:** hover, pressed, focus-visible, disabled, and busy or invalid where they apply. Check it
   at 860 x 560 and with reduced motion.
5. **Document it here** with anatomy, variants, states and rules, in the same shape as the entries above.
6. **Replace the copies.** Move every page that had its own version over to the primitive in the same change, so
   there is never a primitive and a scoped look-alike side by side.

UI copy follows the existing rules: English, sentence case, verbs on buttons, no exclamation marks.

## Migration

Current inventory and where each pattern goes. Wait until the phase 3 work on `apps/desktop` (hide / unhide,
fluid layout, title bar) is merged, then adopt in this order; each step builds and type-checks on its own.

### Inconsistencies found

- Spacing names do not match values: `--space-8` is 40 px, `--space-10` is 56 px.
- The same pill exists three times with different emphasis rules: `.status` (DevicesPage), `.state`
  (ConflictsPage), `.marker` (ProfilesPage).
- Three empty-state shapes: `.empty` with h2 and button (Devices), `p.empty.muted` (Profiles, Conflicts), `.gone`
  (DevicePage).
- Three key-value lists: `.details` (DevicePage), `.facts` (Conflicts), `.info` (Settings), each with its own gap.
- The card look (`--color-surface`, border, `--radius-lg`) is repeated in `.tile`, `.stage`, `.finding` and
  `.dialog`.
- `.notice` margins are redefined per page (`--space-8` on Devices, `--space-6` elsewhere); errors and messages
  look identical.
- `.name` is 18/600 on Devices and Conflicts, 18/400 on Profiles.
- Disabled looks differ: buttons change text colour, ColorPicker drops to 50 % opacity.
- Hard-coded values: `120px minmax(0, 320px) 48px` (ModeControls), 40 px chips, 36 px swatches, 22 px dots,
  96 x 56 swatch, 280 px inputs, `#ffffff` (primary hover), `rgba(0, 0, 0, 0.6)` (backdrop), the monospace stack
  twice, `999px`.
- Number fields: LED count rejects out-of-range input with an error, frame rate clamps silently.
- ConfirmDialog always styles the confirm as `primary`, so "End process" is the most prominent button on screen; it
  has no focus trap.
- Settings use checkboxes for settings that apply at once (Windows uses toggle switches).
- LED dots transition their colour (120 ms) although they mirror live hardware.
- Text fields and selects have no fill of their own; the decided look adds `--field-bg`.

### Mapping

| Current | Becomes |
|---|---|
| `styles.css` `:root` variables | `tokens.css` (legacy aliases bridge the old names) |
| `--space-8` (40) / `--space-10` (56) | `--space-10` / `--space-14` (rename before importing tokens.css) |
| `--color-*`, `--font-size*`, `--radius`, `--content-width` | roles and scales without the prefix, see the legacy block |
| `button`, `button.primary`, `button.link` | base styles plus Button (`secondary`, `primary`, `ghost`) |
| `.page`, `.page-header`, `.page-description` | PageHeader; `.page` takes `--page-max-text` or `--page-max-wide` |
| `.notice` (styles.css and every page) | Notice (`info`, `error`) |
| `.status`, `.state`, `.marker` | StatusBadge |
| `.tile` (Devices), `.stage` (Device), `.finding` (Conflicts) | Card; Tile for the device link |
| `.empty`, `.gone` | EmptyState |
| `.details`, `.facts`, `.info` | KeyValueList |
| `.item` (Profiles), `.failures li` (Devices) | ListRow |
| `.control` grid (ModeControls), `.setting` (Settings), `.zone` (Device) | Field |
| Settings checkboxes, "Show hidden" | Switch |
| Direction `<select>` (ModeControls) | SegmentedControl |
| range inputs (ModeControls, Settings) | Slider |
| `input type="number"` (LED count, frame rate) | NumberField |
| ConfirmDialog | Dialog shell + ConfirmDialog on top |
| context menu from phase 3 | ContextMenu in `components/ui/` |
| title bar buttons from phase 3 | IconButton |
| DevicePreview `.led`, `.dot`, `.cell`, `.swatch` | LED rules above (`--led-*`, `--selection`, no transition) |
| `.muted`, `.small`, `.row` utilities | kept as the only global utilities |

### Order

Done in phase 3 (brief 02). The inventory and mapping above describe the code before adoption.

1. **Tokens.** Rename the two shifted spacing uses (`--space-8` → `--space-10`, `--space-10` → `--space-14` in
   App.vue, styles.css and the pages), add `tokens.css` before `styles.css` in `main.ts`, delete the old `:root`
   variables. Visible change: neutral greys, field fill, faint text.
2. **Base styles.** Point `styles.css` element rules (body, headings, button, input, select, focus) at the role
   tokens; fixed control heights; `--field-*` on fields.
3. **Display primitives** (no behaviour, biggest de-duplication): Notice, StatusBadge, Card / Tile, EmptyState,
   PageHeader, KeyValueList, ListRow.
4. **Input primitives:** Button, Field, Switch (Settings), Slider, NumberField, SegmentedControl (Direction),
   TextField.
5. **Overlays:** Dialog shell with focus trap, ConfirmDialog on top of it, ContextMenu and IconButton taken over
   from the phase 3 code.
6. **Layout:** page width tokens, `--page-pad-x` breakpoint, `--tile-min`, LED preview sizes and the removed LED
   transition.
7. **Clean up:** delete the legacy block in `tokens.css` and any scoped style that duplicates a primitive.

## Decisions

Taken by the owner on 2026-11-16 and recorded as ADR 0001 #30 (amends #23).

| # | Topic | Decision |
|---|---|---|
| 1 | Grey values | Neutral greys without a tint (`--grey-1` to `--grey-12` above). |
| 2 | Text levels | Text, muted, faint, plus disabled. |
| 3 | Field borders | Subtle border plus a lighter fill; accepted below the WCAG 3:1 control-edge target; focus shows a white border and the focus ring. |
| 4 | Status and danger | Muted red `#f07178` for Faulted, errors and danger; muted amber `#d4a54a` for warnings such as a running conflict. The only non-grey UI colours; text and thin lines, never fills. |
| 5 | Danger button | Like secondary with red text; also the confirm button in danger dialogs. |
| 6 | Radius | 6 / 10 / 18. |
| 7 | Type | 13 / 15 / 18 / 28, Segoe UI Variable. |
| 8 | Control height | 36 px (`sm` 28 px). |
| 9 | Spacing names | Index = multiple of 4 px. |
| 10 | Motion | 120 ms on UI colours, no transition on LEDs. |
| 11 | Preview stage | `--surface` card. Amended by ADR #45: no card, the preview sits on the page background. |
| 12 | Number field out of range | Clamp on commit, range hint stays visible. |
| 13 | Settings controls | Toggle switches, label left, switch right. |
| 14 | Page widths | Text pages 760 px, device pages fluid to 1440 px. |
| 15 | Component approach | Native elements styled globally, Vue components where there is structure or state. |
| 16 | Overlay shadow | One soft shadow for menus and dialogs. |
| 17 | Title bar | 32 px high, 46 px Segoe Fluent glyph buttons. Amended by ADR #43: Lucide icons. |
