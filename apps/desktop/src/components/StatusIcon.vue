<script setup lang="ts">
// A device or zone status as an icon (docs/design-system.md, "Status icon"; ADR 0001 #44, #45): one shape and colour
// per status. The word is the icon's tooltip and, visually hidden, part of the surrounding text for screen readers.
// Used by the device items on Lighting, the device view's header, its hidden zones and the LED count rows. Nothing in
// it is focusable (the Tooltip's anchor is a plain span), so it may sit inside a link.
import { CircleCheck, CircleDashed, EyeOff, TriangleAlert, type LucideIcon } from '@lucide/vue'
import { computed } from 'vue'
import { STATUS_LABEL, type StatusName } from '../lib/device'
import { Tooltip } from './ui'

const props = defineProps<{ status: StatusName | 'hidden' }>()

const STATUS_ICON: Record<StatusName | 'hidden', LucideIcon> = {
  active: CircleCheck,
  released: CircleDashed,
  faulted: TriangleAlert,
  hidden: EyeOff,
}

const word = computed(() => (props.status === 'hidden' ? 'Hidden' : STATUS_LABEL[props.status]))
</script>

<template>
  <span class="status" :class="status">
    <Tooltip :text="word">
      <component :is="STATUS_ICON[status]" class="status-icon" aria-hidden="true" />
    </Tooltip>
    <span class="visually-hidden">{{ word }}</span>
  </span>
</template>

<style scoped>
/* Positioned, so the visually hidden word stays inside it (an absolute box with no positioned ancestor would make the
   whole window scroll). */
.status {
  position: relative;
  display: flex;
  flex: none;
}

.status-icon {
  flex: none;
  width: var(--icon-size);
  height: var(--icon-size);
}

.status.active {
  color: var(--text);
}

.status.released {
  color: var(--text-muted);
}

.status.faulted {
  color: var(--status-faulted);
}

.status.hidden {
  color: var(--text-faint);
}
</style>
