<script setup lang="ts">
// A button that is only an icon (docs/design-system.md, "Icon button"), for actions every Windows user reads from
// the icon alone: window buttons, close in a dialog, back, help, "More", a row's chevron. `label` is required and
// becomes the accessible name and the native tooltip; `noTitle` drops the native tooltip when a Tooltip primitive
// wraps the button (help). `icon` is a Lucide component, imported one by one (`import { X } from '@lucide/vue'`).
// `window` sizes it as a title bar button. `pressed` makes it a toggle button (`aria-pressed`, a lasting pressed
// look); its label then stays the same in both states.
import type { LucideIcon } from '@lucide/vue'

withDefaults(
  defineProps<{
    label: string
    icon: LucideIcon
    window?: boolean
    disabled?: boolean
    noTitle?: boolean
    pressed?: boolean
  }>(),
  { window: false, disabled: false, noTitle: false, pressed: undefined },
)
</script>

<template>
  <button
    type="button"
    class="icon-button"
    :class="{ window }"
    :aria-label="label"
    :aria-pressed="pressed"
    :title="noTitle ? undefined : label"
    :disabled="disabled"
  >
    <component :is="icon" class="icon" aria-hidden="true" :stroke-width="window ? 1 : 2" :absolute-stroke-width="window" />
  </button>
</template>

<style scoped>
.icon-button {
  width: var(--icon-button-size);
  height: var(--icon-button-size);
  padding: 0;
  border: 0;
  border-radius: var(--radius-md);
  color: var(--text-muted);
  background: none;
}

.icon-button:hover:not(:disabled) {
  color: var(--text);
  background: var(--surface-hover);
}

.icon-button:active:not(:disabled) {
  background: var(--surface-pressed);
}

.icon-button[aria-pressed='true'] {
  background: var(--surface-pressed);
}

.icon-button[aria-pressed='true']:not(:disabled) {
  color: var(--text);
}

.icon {
  flex: none;
  width: var(--icon-size);
  height: var(--icon-size);
}

/* Title bar button: full strip height, square corners, thin 1 px strokes like the Windows caption glyphs, focus ring
   kept inside the window edge. */
.window {
  width: var(--window-button-width);
  height: var(--titlebar-height);
  border-radius: 0;
}

.window .icon {
  width: var(--icon-size-window);
  height: var(--icon-size-window);
}

.window:focus-visible {
  outline-offset: -2px;
}
</style>
