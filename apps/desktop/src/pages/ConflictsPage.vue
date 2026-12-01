<script setup lang="ts">
// Conflicts: other software that may hold the same devices (ADR 0001 #12, #31, #36, #43). A table with one row per
// finding and the same columns throughout: status, name, affected devices, secondary actions (Turn off / Re-enable
// autostart when it is the finding's first action, a "More actions" menu with the other actions, a chevron) and last
// End process / Stop service as an icon button behind a confirmation. Running findings are grouped by severity,
// everything that is not running follows in one group. The chevron folds the details out across the row's width: what
// was found, how it starts with Windows, the permission-prompt note and, for RGB suites, "Don't ask again" for the
// start dialog. The result of an action shows under the row it was taken on. Every action that needs administrator
// rights runs behind at most one Windows permission prompt; nothing changes without a click.
import { CircleStop } from '@lucide/vue'
import { computed, onMounted, reactive, ref } from 'vue'
import {
  Button,
  ConfirmDialog,
  EmptyState,
  ExpandableTableRow,
  KeyValueList,
  Notice,
  PageHeader,
  StatusBadge,
  Switch,
  type MenuItem,
} from '../components/ui'
import { MenuButton } from '../components/ui'
import {
  closeProgram,
  errorText,
  scanConflicts,
  setAutostart,
  setDontAsk,
  type ActionReport,
  type CloseTarget,
  type Finding,
} from '../ipc'
import {
  actionText,
  autostartText,
  closeTargetLabel,
  evidenceText,
  groupFindings,
} from '../lib/conflicts'
import { familyLabel } from '../lib/device'
import { conflictState, takeScan } from '../stores/conflicts'

const scan = computed(() => conflictState.scan)
const scanning = ref(false)
const error = ref<string | null>(null)

type OutcomeState = 'ok' | 'unknown' | 'failed'
/**
 * Outcome of the last action: the finding it was taken on, the lines, and whether everything worked or some steps
 * are not confirmed yet. Shown under that finding's row, or above the list when the row is gone after the rescan.
 */
const outcome = ref<{ entryId: string; state: OutcomeState; lines: string[] } | null>(null)

const outcomeOrphaned = computed(() => {
  const o = outcome.value
  return o !== null && !scan.value?.findings.some((f) => f.entry_id === o.entryId)
})

const outcomeVariant = (state: OutcomeState) =>
  state === 'failed' ? 'error' : state === 'unknown' ? 'warning' : 'info'

const outcomeTitle = (state: OutcomeState) =>
  state === 'failed'
    ? 'Some steps did not work.'
    : state === 'unknown'
      ? 'Some steps are not confirmed yet. Scan again in a moment.'
      : 'Done.'

async function runScan() {
  scanning.value = true
  error.value = null
  try {
    takeScan(await scanConflicts())
  } catch (e) {
    error.value = errorText(e)
  } finally {
    scanning.value = false
  }
}

onMounted(runScan)

const affectsText = (f: Finding) =>
  f.affects.includes('all') ? 'All device families' : f.affects.map(familyLabel).join(', ')

const affectedText = (f: Finding) =>
  f.affected_devices.length > 0
    ? f.affected_devices.map((d) => d.name).join(', ')
    : 'None of your detected devices'

const statusText = (f: Finding) => (f.running ? 'Running' : 'Not running')

// ---- expanded rows -------------------------------------------------------------------------------------------------

/** Entry ids whose details are shown; kept across scans so a row stays open after an action. */
const expanded = reactive(new Set<string>())

function setExpanded(f: Finding, open: boolean) {
  if (open) expanded.add(f.entry_id)
  else expanded.delete(f.entry_id)
}

// ---- actions -----------------------------------------------------------------------------------------------------

const acting = ref(false)

function show(entryId: string, report: ActionReport) {
  takeScan(report.scan)
  const lines = [...report.results.map(actionText), ...report.refused.map((r) => r.reason)]
  const failed = report.results.some((r) => !r.ok && !r.unknown) || report.refused.length > 0
  const unknown = report.results.some((r) => r.unknown)
  outcome.value = {
    entryId,
    state: failed ? 'failed' : unknown ? 'unknown' : 'ok',
    lines: lines.length > 0 ? lines : ['Nothing needed to change.'],
  }
}

async function act(f: Finding, run: () => Promise<ActionReport>) {
  acting.value = true
  error.value = null
  outcome.value = null
  try {
    show(f.entry_id, await run())
  } catch (e) {
    error.value = errorText(e)
  } finally {
    acting.value = false
  }
}

const pending = ref<{ finding: Finding; target: CloseTarget } | null>(null)

async function onConfirmClose() {
  const p = pending.value
  if (!p) return
  await act(p.finding, () => closeProgram(p.finding.entry_id, [p.target]))
  pending.value = null
}

const toggleAutostart = (f: Finding, enabled: boolean) => act(f, () => setAutostart(f.entry_id, enabled))

const needsAdmin = (f: Finding, enabled: boolean) =>
  f.autostart.some((i) => i.toggleable && i.enabled !== enabled && i.needs_admin)

async function onDontAsk(f: Finding, value: boolean) {
  error.value = null
  try {
    takeScan(await setDontAsk(f.entry_id, value))
  } catch (e) {
    error.value = errorText(e)
  }
}

/** One action of a finding. */
interface RowAction {
  label: string
  /** Set for End process and Stop service: in the last column the action is only an icon, with this name. */
  iconLabel?: string
  variant: 'danger' | 'secondary' | 'ghost'
  run: () => void
}

/** The accessible name and tooltip of an icon button. Several processes can share a name; then the id tells them
 * apart, as in the confirm dialog. */
function iconLabel(f: Finding, t: CloseTarget): string {
  const label = closeTargetLabel(t)
  const shared = f.close_targets.filter((o) => closeTargetLabel(o) === label).length > 1
  return shared && t.kind === 'process' ? `${label} (process ${t.pid})` : label
}

/** A finding's actions in order of use: End process / Stop service, Turn off autostart, Re-enable autostart. */
function actionsOf(f: Finding): RowAction[] {
  const list: RowAction[] = f.close_targets.map((t) => ({
    label: closeTargetLabel(t),
    iconLabel: iconLabel(f, t),
    variant: 'danger',
    run: () => {
      pending.value = { finding: f, target: t }
    },
  }))
  if (f.autostart_on) {
    list.push({ label: 'Turn off autostart', variant: 'secondary', run: () => void toggleAutostart(f, false) })
  }
  if (f.can_reenable) {
    list.push({ label: 'Re-enable autostart', variant: 'ghost', run: () => void toggleAutostart(f, true) })
  }
  return list
}

/** The groups of the list. A row's first action is its button: `end` (End process / Stop service, last column) or
 * `autostart` (secondary actions column); the rest go into its "More actions" menu. */
const groups = computed(() =>
  groupFindings(scan.value?.findings ?? []).map((g) => ({
    key: g.key,
    label: g.label,
    rows: g.findings.map((f) => {
      const [primary, ...more] = actionsOf(f)
      const end = primary?.iconLabel ? primary : undefined
      return { f, end, autostart: end ? undefined : primary, more }
    }),
  })),
)

/** Status, name, affected devices, secondary actions, End process / Stop service. */
const COLUMNS = 5

const menuItems = (more: RowAction[]): MenuItem[] =>
  more.map((a) => ({ label: a.label, action: a.run, disabled: acting.value }))
</script>

<template>
  <section class="page">
    <PageHeader title="Conflicts" title-hidden>
      <template #actions>
        <Button :disabled="scanning" @click="runScan">{{ scanning ? 'Scanning…' : 'Scan' }}</Button>
      </template>
    </PageHeader>

    <Notice v-if="error" variant="error">{{ error }}</Notice>
    <Notice v-if="outcome && outcomeOrphaned" :variant="outcomeVariant(outcome.state)">
      {{ outcomeTitle(outcome.state) }}
      <template #details>
        <p v-for="(line, i) in outcome.lines" :key="i" class="selectable">{{ line }}</p>
      </template>
    </Notice>
    <Notice v-if="scan && scan.errors.length > 0" variant="warning">
      Parts of the scan failed, so the list may be incomplete:
      <template #details>
        <p v-for="(e, i) in scan.errors" :key="i" class="selectable">{{ e }}</p>
      </template>
    </Notice>

    <template v-if="scan">
      <EmptyState v-if="scan.findings.length === 0" title="Nothing found">
        No other software competes for your devices.
      </EmptyState>

      <!-- One table, so the columns line up across all rows and groups. -->
      <table v-else class="findings">
        <template v-for="group in groups" :key="group.key">
          <tbody class="group">
            <tr>
              <!-- A plain cell: as a header cell the group name would be read with every cell below it. -->
              <td :colspan="COLUMNS">
                <h2>{{ group.label }}</h2>
              </td>
            </tr>
          </tbody>
          <ExpandableTableRow
            v-for="{ f, end, autostart, more } in group.rows"
            :key="f.entry_id"
            :columns="COLUMNS"
            :open="expanded.has(f.entry_id)"
            @update:open="(open: boolean) => setExpanded(f, open)"
          >
            <template #cells>
              <td class="status">
                <StatusBadge :status="f.running ? 'running' : 'not-running'">{{ statusText(f) }}</StatusBadge>
              </td>
              <th class="name" scope="row">{{ f.name }}</th>
              <td class="affected muted small">{{ affectedText(f) }}</td>
            </template>

            <template #actions>
              <Button
                v-if="autostart"
                :variant="autostart.variant"
                size="sm"
                :disabled="acting"
                @click="autostart.run"
              >
                {{ autostart.label }}
              </Button>
              <MenuButton v-if="more.length > 0" label="More actions" :items="menuItems(more)" :disabled="acting" />
            </template>

            <template v-if="end" #end>
              <Button
                :variant="end.variant"
                size="sm"
                class="icon-action"
                :aria-label="end.iconLabel"
                :title="end.iconLabel"
                :disabled="acting"
                @click="end.run"
              >
                <CircleStop class="action-icon" aria-hidden="true" />
              </Button>
            </template>

            <template v-if="outcome?.entryId === f.entry_id" #notice>
              <Notice class="row-notice" :variant="outcomeVariant(outcome.state)">
                {{ outcomeTitle(outcome.state) }}
                <template #details>
                  <p v-for="(line, i) in outcome.lines" :key="i" class="selectable">{{ line }}</p>
                </template>
              </Notice>
            </template>

            <template #details>
              <p v-if="f.note" class="note">{{ f.note }}</p>

              <KeyValueList class="small">
                <dt>Vendor</dt>
                <dd>{{ f.vendor }}</dd>
                <dt>Device families</dt>
                <dd>{{ affectsText(f) }}</dd>
                <dt>Found</dt>
                <dd>
                  <ul>
                    <li v-for="(e, i) in f.evidence" :key="i" class="selectable">{{ evidenceText(e) }}</li>
                  </ul>
                </dd>
                <template v-if="f.autostart.length > 0">
                  <dt>Starts with Windows</dt>
                  <dd>
                    <ul>
                      <li v-for="(item, i) in f.autostart" :key="i" class="selectable">
                        {{ autostartText(item) }}
                        <span v-if="item.command" class="command">{{ item.command }}</span>
                      </li>
                    </ul>
                  </dd>
                </template>
              </KeyValueList>

              <p
                v-if="(f.autostart_on && needsAdmin(f, false)) || (f.can_reenable && needsAdmin(f, true))"
                class="muted small"
              >
                Changing autostart here shows a Windows permission prompt.
              </p>

              <Switch
                v-if="f.class === 'suite'"
                :model-value="f.dont_ask"
                label="Don't ask again at start"
                @update:model-value="(v: boolean) => onDontAsk(f, v)"
              />
            </template>
          </ExpandableTableRow>
        </template>
      </table>
    </template>
    <p v-else-if="scanning" class="muted">Scanning…</p>

    <ConfirmDialog
      :open="pending !== null"
      :title="pending?.target.kind === 'process' ? 'End process?' : 'Stop service?'"
      :confirm-label="pending?.target.kind === 'process' ? 'End process' : 'Stop service'"
      danger
      :busy="acting"
      @confirm="onConfirmClose"
      @cancel="pending = null"
    >
      <template v-if="pending?.target.kind === 'process'">
        <p>
          CaseControl will end {{ pending.target.name }} (process {{ pending.target.pid }}) of {{ pending.finding.name }}.
          Unsaved work in it is lost. If Windows does not allow it, a permission prompt appears.
        </p>
        <p>It may start again the next time you sign in unless you turn off its autostart.</p>
      </template>
      <template v-else-if="pending?.target.kind === 'service'">
        <p>
          Windows will ask for administrator permission, then CaseControl stops the service {{ pending.target.name }} of
          {{ pending.finding.name }}.
        </p>
        <p>It starts again with the next restart unless you turn off its autostart.</p>
      </template>
    </ConfirmDialog>
  </section>
</template>

<style scoped>
.findings {
  width: 100%;
  border-collapse: collapse;
}

/* Group headings span the table. Severity groups are subsections of one list, so they sit closer than page
   sections. */
.group td {
  padding: 0;
}

.findings > .group:not(:first-child) td {
  padding-top: var(--space-10);
}

/* Status is as wide as its badge; name and affected devices share the room the other columns leave, and wrap. */
.status {
  width: 1px;
  white-space: nowrap;
}

.name {
  font-size: var(--text-lg);
  font-weight: var(--weight-regular);
  line-height: var(--leading-tight);
  text-align: left;
  overflow-wrap: break-word;
}

.affected {
  overflow-wrap: break-word;
}

/* End process and Stop service are square icon buttons in the row, with the danger button's look. */
.btn.sm.icon-action {
  width: var(--control-height-sm);
  padding: 0;
}

.action-icon {
  flex: none;
  width: var(--icon-size);
  height: var(--icon-size);
}

/* Inside a row the notice ends with the row, not with the page's notice spacing. */
.row-notice {
  margin-bottom: 0;
}

.note {
  max-width: var(--measure);
  color: var(--text-muted);
}

.command {
  display: block;
  font-family: var(--font-mono);
  color: var(--text-muted);
  overflow-wrap: anywhere;
}
</style>
