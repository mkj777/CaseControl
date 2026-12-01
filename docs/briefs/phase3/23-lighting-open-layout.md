# Brief 23: Lighting overview as an open, card-free layout

Repo root: `C:\Users\maxik\source\repos\casecontrol`, app in `apps/desktop`. Read `docs/design-system.md` first.
The working tree has uncommitted work (briefs 22 and the new app icon): keep it, do not revert anything, do not
touch `src-tauri/icons/`. Do not commit.

Owner request: "build the main Lighting layout much better and more professional: minimalist, not generic, more
icons, no cards". Quality bar: precise alignment, calm spacing, a consistent rhythm, the lights are the focus.
Existing tokens only (new size tokens are fine where needed). No gradients, glows, shadows or new colours.

## Owner decisions

1. **Devices: open area (no cards).** A large LED preview sits directly on the page background, the device name
   block below it. No border and no resting background; hover (and nothing else) tints the whole item with a subtle
   surface step and radius. The whole item is the link, with a focus ring.

       ▮▮▮▮▮▮▮▮▮▮▮▮▮▮         ▮▮▮▮▮▮▮▮
       ▮▮▮▮▮▮▮▮▮▮▮▮▮▮
       [kbd] Keyboard  ●     [gpu] Graphics ●
       Static                Rainbow

   - The name line starts with a Lucide icon for the device kind (`DeviceKind` in `ipc.ts`; one icon per kind, a
     sensible generic one for Unknown), then name, then the status icon. The muted second line is `lightingLabel`.
   - In one grid row the name blocks line up, whatever the preview heights are. Items without a second line must not
     shift anything. Long names ellipsize or wrap cleanly (full name stays accessible).
   - The overview preview must be clearly larger and readable now that there is no card: tune the sizes of the
     overview variant of `DevicePreview` (dots, keys, single swatch). A single-zone device must not look lost, a
     100+ LED keyboard matrix and a long strip must fit the column. Released with unknown colours still draws empty
     LEDs, never invented colours; make sure those outlines are visible on the page background. Do not change the
     stage variant (device page).
   - Replace `Tile.vue` with a component named for what it is (or inline it) and delete it if unused.
2. **Toolbar: only the main action keeps text.** `Default v  [power] Take over all  [eye] [rescan] | [sun] ──●── 100%  (○) [?]`
   - Profile dropdown unchanged. Takeover button: icon + text, `Power` for Take over all, `PowerOff` for Release all
     and Releasing…, keeping the width-stable label flip.
   - Show hidden: icon toggle button (`Eye` when hidden devices are shown, `EyeOff` when not) with `aria-pressed`,
     a visible pressed state, accessible name and tooltip "Show hidden".
   - Rescan: icon button `RefreshCw`, accessible name and tooltip "Rescan", "Scanning…" while scanning.
   - All brightness: the visible text label becomes a `Sun` icon with tooltip "All brightness"; the slider keeps that
     accessible name. Do not change how BrightnessSlider looks on the device page.
   - Fallback colour circle and help "?" stay. A thin divider may separate the two groups when they share a row; it
     must not hang around when they wrap.
3. **Status: icon only** on the Lighting overview. A distinct Lucide icon each: Active `CircleCheck`, Released
   `CircleDashed`, Faulted `TriangleAlert` (danger colour), Hidden `EyeOff` (faint). The status word is the tooltip
   and is read by screen readers as part of the item. Do not nest a focusable or interactive element inside the link.
   The device page keeps its StatusBadge.
4. **Sidebar: icon + text**, same width: Lighting `Lightbulb`, Conflicts `ShieldAlert`, Settings `Settings`. Icons
   follow the item's text colour and align with the brand icon column.

## Must keep

- Context menu per device by right-click and Shift+F10 (hide / unhide). A hidden device (only with Show hidden) is
  greyed, not a link, still focusable (ADR #26, #27).
- During a rescan: devices inert and dimmed, `aria-busy`, controls disabled (ADR #41 and the page's header comment).
- Takeover button rules, fallback colour popover and help tooltip `align="end"`, toasts, error Notices, both empty
  states, "Found but not started" (check that nothing there or in the empty states looks like a card; if so make it
  plain, and say so).
- Icon-only buttons: IconButton + Tooltip pattern as on the Conflicts page, accessible name equals tooltip, a
  disabled one still shows its tooltip.
- Wrapping below 964 px; no horizontal scroll at 860 px (minimum window width), good use of width at 1100 and 1600.
- CSP unchanged. No new dependency. Only the Lighting overview and the sidebar change visually.

## Docs

Update `docs/design-system.md` (card and tile, nav item, layout/grid, page header toolbar, status display, LED
preview) and the page's header comment. Add one ADR row in `docs/decisions/0001-project-decisions.md` amending
#18, #28, #37, #41 where they apply.

## Verify

`pnpm typecheck` and `pnpm build` must pass. Then check visually in a headless browser with a fake backend. A
harness exists in the scratchpad
`C:\Users\maxik\AppData\Local\Temp\claude\390fc6e9cd42ba40\ba8ab383-1ff6-47cc-843f-8afd412f1190\scratchpad\serve.mjs`
(serves `<scratchpad>\dist`). Copy it to `<scratchpad>\lighting\serve.mjs` (other port) and serve a fresh build of
the current source. Give the fake backend a realistic device set: active keyboard with a ~100 LED matrix with mixed
colours, active long linear strip, single-zone brightness-only GPU, RAM, a released device with an own-mode name, a
released one with unknown colours, a faulted one, a hidden one, and one "Found but not started" entry. Check
`DeviceView` / `DeviceDescription` in `ipc.ts` for the exact shapes. Take screenshots at 860x560, 1100x720 and
1600x900, plus one with Show hidden on and one hover, save them in `<scratchpad>\lighting\`, look at them and fix
what looks wrong. Check toolbar alignment, name-line alignment, no horizontal scroll, no CSP violations. Stop your
server when done.

## Rules

Do not launch, quit, kill or tauri-build the app (a dev instance is running on port 5173; Vite hot reload is fine,
do not stop it). Do not write to HID or NvAPI. Never read `%USERPROFILE%\.tauri`. Report: what changed, every
icon you chose, behaviour differences, screenshot paths, and what you could not verify.
