<script setup lang="ts">
// Overflow menu (docs/design-system.md, "Menu button"), built on Reka UI's DropdownMenu: an IconButton with the
// "More" icon that opens a menu under itself, right aligned to it at --menu-min-width, for the less common actions of
// a list row. `label` names the button for screen readers and the native tooltip. The menu has the ContextMenu's
// keyboard handling; Escape returns focus here and a second press on the button closes it. With `tooltip` the name is
// shown in the Tooltip primitive instead of the native one (the device view's header, next to other tooltip icons);
// `align` goes to that Tooltip.
import { Ellipsis } from '@lucide/vue'
import { ref } from 'vue'
import { DropdownMenuRoot, DropdownMenuTrigger } from 'reka-ui'
import IconButton from './IconButton.vue'
import MenuPanel from './MenuPanel.vue'
import Tooltip from './Tooltip.vue'
import type { MenuItem } from './menu'

const props = withDefaults(
  defineProps<{ label: string; items: MenuItem[]; disabled?: boolean; tooltip?: boolean }>(),
  { disabled: false, tooltip: false },
)

const open = ref(false)
const trigger = ref<InstanceType<typeof IconButton> | null>(null)
/** Shifts the menu so that, at its minimum width, its right edge is under the button's right edge. */
const alignOffset = ref(0)

const element = () => trigger.value?.$el as HTMLElement | undefined
/** Inside a Tooltip, Reka would hang the menu on the tooltip's anchor: name the button as what it hangs from. */
const anchor = ref<HTMLElement>()

function onOpen(next: boolean) {
  if (next) {
    const el = element()
    if (!el || props.items.length === 0) return
    const menuMin = parseFloat(getComputedStyle(document.documentElement).getPropertyValue('--menu-min-width')) || 0
    alignOffset.value = el.offsetWidth - menuMin
    if (props.tooltip) anchor.value = el
  }
  open.value = next
}

function onSelect(item: MenuItem) {
  // Focus goes back first, so a dialog the action opens returns it to this button when it closes.
  element()?.focus()
  open.value = false
  item.action()
}
</script>

<template>
  <DropdownMenuRoot :open="open" :modal="false" @update:open="onOpen">
    <Tooltip v-if="tooltip" :text="label" :suppressed="open" align="end">
      <DropdownMenuTrigger as-child :disabled="disabled">
        <IconButton ref="trigger" :label="label" :icon="Ellipsis" :disabled="disabled" no-title />
      </DropdownMenuTrigger>
    </Tooltip>
    <DropdownMenuTrigger v-else as-child :disabled="disabled">
      <IconButton ref="trigger" :label="label" :icon="Ellipsis" :disabled="disabled" />
    </DropdownMenuTrigger>
    <MenuPanel
      :open="open"
      :items="items"
      v-bind="tooltip ? { reference: anchor } : {}"
      side="bottom"
      align="start"
      :side-offset="4"
      :align-offset="alignOffset"
      @select="onSelect"
      @dismiss="open = false"
    />
  </DropdownMenuRoot>
</template>
