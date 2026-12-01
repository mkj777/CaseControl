<script setup lang="ts">
// An icon in place of a field's visible label (docs/design-system.md, "Field"; ADR 0001 #44, #45): the icon with the
// label as its tooltip, and the label's text, visually hidden, as what names the control. Put it in Field's `label`
// slot.
import type { LucideIcon } from '@lucide/vue'
import Tooltip from './Tooltip.vue'

defineProps<{ text: string; icon: LucideIcon }>()
</script>

<template>
  <span class="icon-label">
    <Tooltip :text="text"><component :is="icon" class="label-icon" aria-hidden="true" /></Tooltip>
    <span class="visually-hidden">{{ text }}</span>
  </span>
</template>

<style scoped>
.icon-label {
  position: relative;
  display: flex;
}

.label-icon {
  width: var(--icon-size);
  height: var(--icon-size);
}
</style>
