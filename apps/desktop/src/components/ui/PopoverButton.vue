<script setup lang="ts">
// An icon button that opens a small panel under itself (docs/design-system.md, "Popover button"; ADR 0001 #45: the
// device view's "Device info"), built on Reka UI's Popover. Unlike a Tooltip the panel stays until it is dismissed, so
// its text can be selected and copied. `label` names the button (and is its tooltip, hidden while the panel is open)
// and the panel. Non-modal: Escape closes it and returns focus to the button; a click outside or moving focus out
// closes it, as does a second press on the button. The panel is portalled, so it never widens the page.
import type { LucideIcon } from '@lucide/vue'
import { ref } from 'vue'
import { PopoverAnchor, PopoverContent, PopoverPortal, PopoverRoot, PopoverTrigger } from 'reka-ui'
import IconButton from './IconButton.vue'
import Tooltip from './Tooltip.vue'

defineProps<{ label: string; icon: LucideIcon }>()

const open = ref(false)
</script>

<template>
  <PopoverRoot v-model:open="open">
    <!-- The anchor sits outside the Tooltip: inside it, Reka would position the panel against the tooltip's anchor. -->
    <PopoverAnchor as="span" class="cc-popover-anchor">
      <Tooltip :text="label" :suppressed="open">
        <PopoverTrigger as-child>
          <IconButton :label="label" :icon="icon" no-title />
        </PopoverTrigger>
      </Tooltip>
    </PopoverAnchor>
    <PopoverPortal>
      <PopoverContent
        class="cc-info-popover"
        side="bottom"
        align="start"
        :side-offset="8"
        :collision-padding="4"
        :aria-label="label"
      >
        <slot />
      </PopoverContent>
    </PopoverPortal>
  </PopoverRoot>
</template>

<!-- Not scoped: Reka renders the anchor, and the panel is portalled to the body. -->
<style>
.cc-popover-anchor {
  display: inline-flex;
  flex: none;
}

.cc-info-popover {
  z-index: var(--z-menu);
  width: max-content;
  max-width: var(--popover-width);
  padding: var(--space-4);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--surface);
  box-shadow: var(--shadow-overlay);
  outline: none;
}
</style>
