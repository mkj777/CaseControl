<script setup lang="ts">
// In-app context menu at the pointer (docs/design-system.md, "Context menu"; ADR 0001 #26, #27); the browser's own
// menu is suppressed app-wide. Built on Reka UI's DropdownMenu, anchored to a point instead of a trigger. Opens
// clamped inside the window with focus on the first item; arrow keys, Home and End move, Enter activates; Escape, a
// click elsewhere, Tab, scroll, resize or leaving the window close it. Focus returns to the element that opened it.
// One level, no submenus. Use `menuPoint(event)` for `at` so Shift+F10 and the Menu key open it at the focused
// element. Items may carry a check mark (`checked`, for a choice), a separator above them (`separator`) and a native
// tooltip (`hint`).
import { computed, ref, watch } from 'vue'
import { DropdownMenuRoot } from 'reka-ui'
import MenuPanel from './MenuPanel.vue'
import type { MenuItem } from './menu'

const props = withDefaults(
  defineProps<{
    /** Where to open (client coordinates), or `null` when closed. */
    at: { x: number; y: number } | null
    items: MenuItem[]
    /** Opened from inside a dialog: stack above it. */
    inDialog?: boolean
  }>(),
  { inDialog: false },
)
const emit = defineEmits<{ close: [] }>()

const pos = ref({ x: 0, y: 0 })
/** The point the menu hangs from; a new object whenever it moves, so the menu follows. */
const reference = computed(() => {
  const { x, y } = pos.value
  return { getBoundingClientRect: () => new DOMRect(x, y, 0, 0) }
})
let panel: HTMLElement | null = null
let opener: HTMLElement | null = null

/** Keeps the menu inside the window. */
function clamp() {
  const at = props.at
  if (!at || !panel) return
  pos.value = {
    x: Math.max(4, Math.min(at.x, window.innerWidth - panel.offsetWidth - 4)),
    y: Math.max(4, Math.min(at.y, window.innerHeight - panel.offsetHeight - 4)),
  }
}

watch(
  () => props.at,
  (at, before) => {
    if (!at) {
      if (before) restoreFocus()
      panel = null
      return
    }
    if (!before) opener = document.activeElement instanceof HTMLElement ? document.activeElement : null
    pos.value = { ...at }
    // Already open and moved: clamp the new point once the new items are laid out.
    if (before) requestAnimationFrame(clamp)
  },
  { immediate: true },
)

function onOpened(el: HTMLElement) {
  panel = el
  clamp()
}

function restoreFocus() {
  const el = opener
  opener = null
  // Only take focus back if it is still in the menu or nowhere; a click elsewhere keeps its own focus.
  const active = document.activeElement
  if (el?.isConnected && (active === null || active === document.body || panel?.contains(active))) el.focus()
}

function onSelect(item: MenuItem) {
  // Focus goes back first, so a dialog the action opens returns it to the opener when it closes.
  restoreFocus()
  emit('close')
  item.action()
}
</script>

<template>
  <DropdownMenuRoot :open="at !== null" :modal="false" @update:open="(open: boolean) => !open && emit('close')">
    <MenuPanel
      :open="at !== null"
      :items="items"
      :in-dialog="inDialog"
      :reference="reference"
      side="bottom"
      align="start"
      :side-offset="0"
      :avoid-collisions="false"
      @close-auto-focus="(e: Event) => e.preventDefault()"
      @opened="onOpened"
      @select="onSelect"
      @dismiss="emit('close')"
    />
  </DropdownMenuRoot>
</template>
