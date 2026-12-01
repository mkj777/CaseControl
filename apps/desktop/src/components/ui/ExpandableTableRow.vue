<script setup lang="ts">
// One expandable row of a column list (docs/design-system.md, "Conflicts list"); use inside a <table>. It renders its
// own <tbody>: the main row, an optional full-width row for slot `notice` and a full-width details row, folded by a
// chevron ("Show details" / "Hide details"), built on Reka UI's Collapsible; the page owns `open`. Slot `cells` holds
// the leading cells (<th> / <td>), which the page sizes; the component adds the last two: slot `actions` with the
// chevron after it, and slot `end` in a column of its own that keeps its width when the slot is empty. `columns` is
// the number of columns of the table, for the full-width rows.
import { ChevronDown, ChevronUp } from '@lucide/vue'
import { CollapsibleContent, CollapsibleRoot, CollapsibleTrigger } from 'reka-ui'
import IconButton from './IconButton.vue'

defineProps<{ columns: number; open: boolean }>()
const emit = defineEmits<{ 'update:open': [open: boolean] }>()
</script>

<template>
  <CollapsibleRoot as="tbody" class="expandable-row" :open="open" @update:open="emit('update:open', $event)">
    <tr class="main">
      <slot name="cells" />
      <td class="actions-cell">
        <div class="actions">
          <slot name="actions" />
          <CollapsibleTrigger as-child>
            <IconButton :label="open ? 'Hide details' : 'Show details'" :icon="open ? ChevronUp : ChevronDown" />
          </CollapsibleTrigger>
        </div>
      </td>
      <td class="end-cell">
        <div class="end"><slot name="end" /></div>
      </td>
    </tr>
    <tr v-if="$slots.notice" class="notice-row">
      <td :colspan="columns">
        <div class="full"><slot name="notice" /></div>
      </td>
    </tr>
    <!-- Closed, the row is `hidden` and empty; it stays for the chevron's aria-controls. -->
    <CollapsibleContent as="tr" class="details-row">
      <td :colspan="columns">
        <div class="full details"><slot name="details" /></div>
      </td>
    </CollapsibleContent>
  </CollapsibleRoot>
</template>

<style scoped>
/* A list row's look: a --border line above and below (the table collapses neighbouring ones into one). */
.expandable-row {
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

/* `height` on a cell is its minimum: a list row's 72 px. The cells from the slot are padded here too. */
.main > :deep(*) {
  height: 72px;
  padding: var(--space-4) var(--space-2);
  vertical-align: middle;
}

/* The two button columns are only as wide as their widest row. */
.actions-cell,
.end-cell {
  width: 1px;
  white-space: nowrap;
}

/* Right aligned, so the chevrons (and the menus beside them) line up. */
.actions {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: var(--space-2);
}

/* As wide as the icon button also when there is none. */
.end {
  display: flex;
  justify-content: center;
  width: var(--control-height-sm);
}

.notice-row > td,
.details-row > td {
  padding: 0 var(--space-2) var(--space-4);
}

/* Full-width content takes the table's width and never widens a column (a long command would otherwise shift them
   when a row opens). */
.full {
  contain: inline-size;
}

.details {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}
</style>
