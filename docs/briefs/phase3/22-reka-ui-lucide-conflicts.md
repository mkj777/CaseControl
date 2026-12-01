# Brief 22: Reka UI primitives, Lucide icons, Conflicts and Settings cleanup

Owner decisions (2026-11-30). The frontend stays Vue 3. Repo root: `C:\Users\maxik\source\repos\casecontrol`,
app in `apps/desktop`. Read `docs/design-system.md` first. There are uncommitted icon changes under
`apps/desktop/src-tauri/icons/`; do not touch them. Do not commit.

## 1. Reka UI for all frontend components

Add `reka-ui` with pnpm (lockfile updated). Rebuild the components in `apps/desktop/src/components` on Reka
primitives wherever Reka has a matching one: Dialog, ConfirmDialog (AlertDialog), ContextMenu, MenuButton
(DropdownMenu), Tooltip, Switch, Slider, Select, SegmentedControl (ToggleGroup or RadioGroup, whichever matches the
current semantics: one value always selected), Toast, NumberField, ColorButton's popover (Popover), the Conflicts row
disclosure (Collapsible), and any other hand-rolled interaction pattern that has a Reka equivalent. Components with
no Reka counterpart (Button, Card, EmptyState, ...) stay as they are.

- **The look does not change.** Keep the existing tokens, CSS classes, sizes and states. Only the primitive underneath
  changes. No new visual design.
- **Behaviour does not change.** Read each component's header comment and keep what it promises (keyboard handling,
  focus return, live vs. persisted slider values, throttling, titles/accessible names, menu positioning, Escape,
  busy states, z-order, the design-system rules). If Reka cannot reproduce a behaviour, keep the current code for that
  part and say so in your report.
- Keep the public props/emits of the `ui/` components where possible so pages change little.
- Styles on portalled content need non-scoped or `:deep` selectors; check that every moved element is still styled.
- Check the Tauri CSP in `tauri.conf.json`: do not weaken it. If Reka needs inline styles that the CSP blocks, report.

## 2. Lucide for every icon

Add `@lucide/vue` (not the deprecated `lucide-vue-next`). Replace every icon in the app: all Segoe Fluent glyphs
(window controls, chevrons, "More", check mark, help, toast close), the "←" back arrow in PageHeader, and the inline
pipette SVG in ColorPicker. Import icons one by one (tree shaking). `IconButton` takes a Lucide component instead of a
glyph string. Match current sizes and colours. Remove `--font-icon` if unused. Update `NOTICE.md` (Lucide is now a
dependency, keep its ISC text) and the README sentence about the eyedropper icon.

## 3. Settings and Conflicts headers

Remove the visible title and description on Settings and Conflicts. Keep the page's h1 for screen readers
(`titleHidden`); drop the Conflicts description. The Scan button stays usable; check that spacing still looks right
(no empty gap at the top of either page).

## 4. Conflicts list

- Findings that are not running (`!f.running`) leave the severity groups and go into one group **"Not running"** at
  the bottom of the list, whatever their severity. Severity groups contain only running findings; empty groups are
  hidden. Order inside "Not running" follows severity order.
- Status text is "Running" or "Not running"; "Installed, not running" is gone.
- A row's **stop service** action is shown as an icon-only button (Lucide `CircleStop`, danger styling like the
  current button) instead of the text "Stop service {name}". It keeps "Stop service {name}" as accessible name and
  tooltip. Same confirm dialog.
- Owner change (2026-11-30, during the work): the row's **end process** action is an icon-only button too (Lucide
  `CircleX`; `CircleStop` stays for stop service), same danger styling and confirm dialog, with "End process {name}"
  as accessible name and tooltip. If a row has several close targets with the same label, the name still says which
  one. This replaces the earlier rule that "End process {name}" stays a text button.
- Entries inside the "More actions" menu keep their text. This applies to the Conflicts page row only;
  StartupConflictsDialog is unchanged apart from component and icon swaps.

### Owner change (2026-11-30): column list

Replaces the row layout above where they differ, including the second icon `CircleX`.

- The list is table-like (a semantic HTML table, since Reka has no table), in the plain-list look with existing tokens
  only: no cards, no zebra. The details disclosure stays, on Reka's Collapsible if it works with valid table markup.
- Columns aligned across all rows and groups: (1) status badge, (2) name, (3) affected devices, (4) secondary
  actions: the autostart button when it is the row's first action, "More actions", the details chevron, (5) last, the
  end / stop icon button. Column 5 is empty for rows with nothing to end or stop and keeps its width.
- The groups and their headings stay.
- End process and Stop service are one action to the owner: one icon for both, `CircleStop`. Names and tooltips stay
  "End process {name}" / "Stop service {name}", with the process id where needed.
- With several close targets, column 5 holds the first; the rest stay in "More actions".
- The row notice and the expanded details span the full width under their row. No horizontal page scroll at 860 px,
  the minimum window width.
- `ListRow` keeps working elsewhere; props nobody uses any more are removed.

## 5. Docs and checks

Update `docs/design-system.md` (icons, icon button, status badge, conflicts list, page header, component notes) and add
a short ADR row in `docs/decisions/0001-project-decisions.md` (Reka UI as primitive layer, Lucide for all icons,
Conflicts "Not running" group).

Run `pnpm typecheck` and `pnpm build` in `apps/desktop`; both must pass.

## Rules

Do not launch, quit, kill or tauri-build the app (a dev instance may be running; Vite hot reload is fine). Do not write
to HID or NvAPI. Never read `%USERPROFILE%\.tauri`. Report: what changed per section, each place where Reka was not
used or behaviour differs, and anything you could not verify without running the app.

## State at handoff (a first worker was stopped partway)

Its changes are in the working tree: keep and finish them, do not revert. Start with `git diff -- apps/desktop` and
`pnpm typecheck` (currently failing). Review the half-done files first, because they have not been reviewed.

- Touched, possibly incomplete: Select (its usages in DevicePage and ModeControls were next), Slider, Switch,
  SegmentedControl, NumberField, Tooltip, Toast, IconButton (now takes `icon`), WindowControls, PageHeader, Field,
  BrightnessSlider, `lib/conflicts.ts` (`groupBySeverity` replaced; ConflictsPage not yet updated), SettingsPage,
  `styles.css`, `tokens.css`, package.json (reka-ui and @lucide/vue are added).
- Not started or unfinished: Dialog, ConfirmDialog, ContextMenu, MenuButton, ColorButton popover, ColorPicker
  pipette, ProfileMenu chevron, LightingPage help icon, StartupConflictsDialog, all of ConflictsPage.vue (header,
  "Not running" group, CircleStop button, Collapsible), NOTICE.md, README, design-system.md, ADR row.
- Do not touch `apps/desktop/src-tauri/icons/`.
