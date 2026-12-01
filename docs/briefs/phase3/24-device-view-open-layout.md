# Brief 24: Device view as an open, card-free layout

Repo root: `C:\Users\maxik\source\repos\casecontrol`, app in `apps/desktop`. Read `docs/design-system.md` and
brief 23 (`23-lighting-open-layout.md`, already implemented) first. The working tree has uncommitted work (briefs
22, 23, the new app icon): keep it, do not revert anything, do not touch `src-tauri/icons/`. Do not commit.

Owner request: "rework the detail view the same way": minimalist, professional, not generic, more icons, no cards.
Same quality bar as brief 23: precise alignment, calm spacing, consistent rhythm, the lights are the focus.
Existing tokens only (new size tokens where needed). No gradients, glows, shadows or new colours.

## Decided

1. **Layout: right column** (owner). Large preview on the left directly on the page background (no Card, no border,
   no box), all settings in a narrow column on the right, separated by a thin divider line. Narrow content: the
   column drops under the preview.

       <  [kbd] Keyboard  [ok] [i]            [sun] ──●── 100%  [eye] [...]
       [selection text] [all] [none] [?]
                                   | [mode] Static v
         preview                   | o o o o o
                                   | o o o o [pip]
                                   |
                                   | LED count   Header [ 30 ]

   Column content: Mode (with a mode icon as in the sketch; keep the accessible name "Mode"), then colour picker /
   white level sliders / mode controls as today, then LED count. The Mode and Error/success Notices stay close to the
   controls they belong to (your call where, report it).
2. **Header, one row** (wraps cleanly when narrow): back link as an icon (`ArrowLeft`, accessible name and tooltip
   "Lighting"), kind icon (`lib/deviceIcons.ts`), device name as the visible h1, the status icon as on the Lighting
   overview (same icons and colours, status word as tooltip and for screen readers; reuse, do not duplicate), then
   `[i]`. On the right: device brightness with the `Sun` icon as label, Show hidden as the `Eye`/`EyeOff` toggle as
   on Lighting, and the More menu. Long names at 860 wrap or ellipsize, full name stays accessible; no horizontal
   scroll.
3. **More menu** (owner): "Release" and "Save to device" move into it; the bottom "Device" section is removed. Use
   the existing MenuButton, named "More actions" as on Conflicts, entry labels unchanged, same enabled/visible rules
   (Save only if `saveable`; disabled while locked or busy). Save keeps its ConfirmDialog with unchanged text; focus
   returns to the More button after it closes.
4. **Device facts behind `[i]`** (owner): a Reka **Popover** (not a tooltip: the Id must stay selectable and
   copyable) with the current key-value list (Kind, Vendor, Id, Firmware, LEDs). Icon `Info`, accessible name and
   tooltip "Device info".
5. **Selection row** (owner): selection text stays; All and None become icon buttons (accessible names and tooltips
   "Select all" and "Select none", pick fitting Lucide icons); the help sentence moves unchanged into the tooltip
   of a `[?]` (accessible name "Help") like on Lighting. Shown only when it is shown today.
6. **Hidden zones:** the stage zone head and the LED count row show the `EyeOff` status icon with "Hidden" as
   tooltip and screen reader text instead of the badge.

## Traps

- The Field row layout (120 + 320 + 48 px) does not fit a column of about 320 to 360 px. Fields in the column need
  the stacked layout. Opt in; do not change Field's default (Settings uses it). Colour swatches should wrap as in
  the ColorButton popover.
- The brightness hints ("Set a colour or mode first.", "This mode has no brightness setting.") must not get lost
  with the icon label: keep them visible if it fits calmly, else as the slider's tooltip plus `aria-describedby`.
- Choose where the column stacks so the stage stays readable (at a 1100 px window the content is about 768 px; a
  360 px column halves the keyboard keys). Prefer a container query. Document the breakpoint in design-system.md
  (it currently says there is only one). Report keyboard key size before and after at 1100 and 1600, and the width
  where it stacks.
- Unknown-colour LED outlines on the stage must stay visible on the page background (as done for the overview).
- DevicePreview: change only the `stage` variant. Changes to BrightnessSlider, Switch, PageHeader, Field,
  MenuButton, IconButton are opt-in; Lighting, Conflicts and Settings must look the same as before.
- Delete `Card.vue` only if nothing uses it any more.

## Must keep

- In `DevicePage.vue` change template and styles (and what the new template needs); the write path, intent handling,
  sender and IPC calls stay as they are.
- LED click, drag, Ctrl-click; zone context menu by right-click (and whatever keyboard access exists today).
- Brightness-only device: no picker, no LED selection, level sliders stay. Mixed devices as today.
- Released device: own colours or empty LEDs, never invented ones; the mode menu names its own mode.
- Faulted and hidden devices stay locked and keep both Notices; busy states; "Device not found" keeps a back link.
- Icon-only buttons: IconButton + Tooltip pattern, accessible name equals tooltip, disabled ones still show it.
- ModeControls labels (Speed, Brightness, Direction, Colours), "Add colour", "Remove colour" and the Notice look
  stay as they are.
- CSP unchanged, no new dependency, usable at 860x560 with no horizontal scroll.

## Docs

Update `docs/design-system.md` (device view, card and tile, layout and breakpoints, page header, icon rules, status
display) and header comments of changed components. Add ADR row #45 in `docs/decisions/0001-project-decisions.md`
amending what it changes (#18 to #22, #28, #33, #41 where they apply). In your report list every design rule you
changed with old and new wording in short.

## Verify

`pnpm typecheck` and `pnpm build` pass. Then check in a headless browser with a fake backend: copy
`<scratchpad>\lighting\serve.mjs` and `drive.mjs` to `<scratchpad>\device\` (scratchpad:
`C:\Users\maxik\AppData\Local\Temp\claude\390fc6e9cd42ba40\ba8ab383-1ff6-47cc-843f-8afd412f1190\scratchpad`), use
another port, serve a fresh build. Extend the fake devices with: a hardware mode with
`SPEED | BRIGHTNESS | DIRECTION_LR` and mode-specific colours, a resizable zone, a mixed device with a
brightness-only zone, a `SAVE_MANUAL` mode, a device with firmware, a hidden zone; add handlers for `set_direct`,
`set_mode`, `resize_zone`, `release_device`, `save_to_hardware`, `set_device_brightness`, `hide_zone` (check exact
command names and shapes in `ipc.ts`). Screenshots at 860x560, 1100x720, 1600x900 in static and in hardware mode,
plus brightness-only, faulted, More menu open, info popover open, confirm dialog, Show hidden on, stacked layout.
Re-screenshot Lighting, Conflicts and Settings at 1100 and compare. Look at the screenshots yourself and fix what
looks wrong (check the exercised interactions too: select, paint, mode change, resize, release, save). Stop your
server when done.

## Rules

Do not launch, quit, kill or tauri-build the app. Do not write to HID or NvAPI. Never read `%USERPROFILE%\.tauri`.
Report: what changed, every icon and every new accessible name or tooltip you chose, behaviour differences,
screenshot paths, and what you could not verify.
