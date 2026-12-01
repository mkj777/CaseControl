<script setup lang="ts">
// The panel of a dropdown menu, shared by ContextMenu, MenuButton and the profile dropdown (docs/design-system.md,
// "Context menu"); use inside a Reka DropdownMenuRoot with `:modal="false"`. Reka gives the menu roles, arrow keys,
// Home / End (wrapping), Escape and the outside click. This adds what the app's menu always did: the first item has
// the focus however the menu was opened, and Tab, scrolling, resizing and leaving the window close it. Positioning
// attributes (side, align, offsets, reference) go to DropdownMenuContent.
import { Check } from '@lucide/vue'
import { computed, onBeforeUnmount, watch } from 'vue'
import {
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuPortal,
  DropdownMenuRadioGroup,
  DropdownMenuRadioItem,
  DropdownMenuSeparator,
} from 'reka-ui'
import type { MenuItem } from './menu'

defineOptions({ inheritAttrs: false })

const props = withDefaults(defineProps<{ open: boolean; items: MenuItem[]; inDialog?: boolean }>(), {
  inDialog: false,
})
const emit = defineEmits<{
  /** The menu is open; `panel` is its element. */
  opened: [panel: HTMLElement]
  /** The menu should close (Tab, scroll, resize, window blur). */
  dismiss: []
  /** An item was chosen. The caller returns the focus and then runs `item.action()`. */
  select: [item: MenuItem]
}>()

/** Some item is a choice: every item gets the check column so the labels line up. */
const hasChecks = computed(() => props.items.some((i) => i.checked !== undefined))

/** The items in runs: neighbouring choices share a radio group, plain actions stand alone. */
const runs = computed(() => {
  const out: { choice: boolean; items: MenuItem[] }[] = []
  for (const item of props.items) {
    const choice = item.checked !== undefined
    const last = out.at(-1)
    if (last && last.choice === choice) last.items.push(item)
    else out.push({ choice, items: [item] })
  }
  return out
})

const dismiss = () => emit('dismiss')

function listen(on: boolean) {
  const method = on ? 'addEventListener' : 'removeEventListener'
  window[method]('scroll', dismiss, true)
  window[method]('resize', dismiss)
  window[method]('blur', dismiss)
}

function onOpenAutoFocus(e: Event) {
  e.preventDefault()
  const panel = e.target as HTMLElement
  emit('opened', panel)
  panel.querySelector<HTMLElement>('.cc-menu-item:not([data-disabled])')?.focus({ preventScroll: true })
  listen(true)
}

watch(
  () => props.open,
  (open) => {
    if (!open) listen(false)
  },
)
onBeforeUnmount(() => listen(false))
</script>

<template>
  <DropdownMenuPortal>
    <DropdownMenuContent
      v-bind="$attrs"
      class="cc-menu"
      :class="{ 'in-dialog': inDialog }"
      :collision-padding="4"
      loop
      @open-auto-focus="onOpenAutoFocus"
      @keydown.tab.prevent="dismiss"
      @contextmenu.prevent
    >
      <template v-for="(run, r) in runs" :key="r">
        <DropdownMenuRadioGroup v-if="run.choice" :model-value="run.items.find((i) => i.checked)?.label">
          <template v-for="(item, i) in run.items" :key="i">
            <DropdownMenuSeparator v-if="item.separator" class="cc-menu-separator" />
            <DropdownMenuRadioItem
              :value="item.label"
              class="cc-menu-item"
              :title="item.hint"
              :disabled="item.disabled"
              @select="emit('select', item)"
            >
              <span class="cc-menu-check" aria-hidden="true"><Check v-if="item.checked" /></span>
              <span class="cc-menu-label">{{ item.label }}</span>
            </DropdownMenuRadioItem>
          </template>
        </DropdownMenuRadioGroup>
        <template v-else>
          <template v-for="(item, i) in run.items" :key="i">
            <DropdownMenuSeparator v-if="item.separator" class="cc-menu-separator" />
            <DropdownMenuItem
              class="cc-menu-item"
              :title="item.hint"
              :disabled="item.disabled"
              @select="emit('select', item)"
            >
              <span v-if="hasChecks" class="cc-menu-check" aria-hidden="true" />
              <span class="cc-menu-label">{{ item.label }}</span>
            </DropdownMenuItem>
          </template>
        </template>
      </template>
    </DropdownMenuContent>
  </DropdownMenuPortal>
</template>

<!-- Not scoped: the menu is portalled to the body. -->
<style>
.cc-menu {
  z-index: var(--z-menu);
  display: flex;
  flex-direction: column;
  min-width: var(--menu-min-width);
  padding: var(--space-1);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--surface);
  box-shadow: var(--shadow-overlay);
  outline: none;
}

.cc-menu.in-dialog {
  z-index: var(--z-dialog-menu);
}

.cc-menu [role='group'] {
  display: flex;
  flex-direction: column;
}

.cc-menu-item {
  display: flex;
  flex: none;
  align-items: center;
  gap: var(--space-2);
  height: var(--control-height-sm);
  padding: 0 var(--space-3);
  border-radius: var(--radius-sm);
  font-size: var(--text-md);
  white-space: nowrap;
  color: var(--text);
  outline: none;
  cursor: pointer;
  transition: background-color var(--transition);
}

.cc-menu-item[data-highlighted] {
  background: var(--surface-hover);
}

.cc-menu-item[data-disabled] {
  color: var(--text-disabled);
  cursor: default;
}

.cc-menu-check {
  display: inline-flex;
  flex: none;
  width: var(--space-6);
}

.cc-menu-check svg {
  width: var(--icon-size-sm);
  height: var(--icon-size-sm);
}

.cc-menu-label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.cc-menu-separator {
  flex: none;
  margin: var(--space-1) 0;
  border-top: 1px solid var(--border);
}
</style>
