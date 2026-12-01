<script setup lang="ts">
// A colour circle the size of a control that opens a ColorPicker in a popover below it (docs/design-system.md,
// "Colour button"; ADR 0001 #37: the fallback colour in the Lighting toolbar). It passes the picker's events
// through: `update:modelValue` while dragging, `change` with the final value of a gesture. The popover is
// non-modal: Escape closes it and returns focus to the circle; a click outside or moving focus out closes it too.
// `align="end"` lines the popover up with the circle's right edge, for a circle at the right end of a row.
// Built on Reka UI's Popover. It is not portalled and Tab is left to the browser (Reka would loop it inside), so Tab
// moves on through the page and the popover closes when the focus leaves it.
import { ref, watch } from 'vue'
import { PopoverContent, PopoverRoot, PopoverTrigger } from 'reka-ui'
import ColorPicker from './ColorPicker.vue'

const props = withDefaults(
  defineProps<{ modelValue: string; label: string; disabled?: boolean; align?: 'start' | 'end' }>(),
  { disabled: false, align: 'start' },
)
const emit = defineEmits<{ 'update:modelValue': [hex: string]; change: [hex: string] }>()

const open = ref(false)
watch(
  () => props.disabled,
  (disabled) => {
    if (disabled) open.value = false
  },
)

function onOpenAutoFocus(e: Event) {
  e.preventDefault()
  // Start on the current swatch when there is one, else on the first one.
  const panel = e.target as HTMLElement
  ;(panel.querySelector<HTMLElement>('.swatch.current') ?? panel.querySelector('button'))?.focus()
}
</script>

<template>
  <span class="color-button">
    <PopoverRoot v-model:open="open">
      <PopoverTrigger as-child>
        <button
          type="button"
          class="circle"
          :class="{ open }"
          :style="{ backgroundColor: modelValue }"
          :aria-label="label"
          :disabled="disabled"
        />
      </PopoverTrigger>
      <PopoverContent
        class="cc-popover"
        side="bottom"
        :align="align"
        :side-offset="8"
        :avoid-collisions="false"
        :aria-label="label"
        @open-auto-focus="onOpenAutoFocus"
      >
        <div @keydown.tab.stop>
          <ColorPicker
            :model-value="modelValue"
            :disabled="disabled"
            @update:model-value="emit('update:modelValue', $event)"
            @change="emit('change', $event)"
          />
        </div>
      </PopoverContent>
    </PopoverRoot>
  </span>
</template>

<style scoped>
.color-button {
  display: inline-flex;
  flex: none;
}

/* Follows the swatch rules: LED edge, hover edge, the selection outline while its popover is open. */
.circle {
  width: var(--control-height);
  padding: 0;
  border: 1px solid var(--led-border);
  border-radius: var(--radius-full);
}

.circle:hover:not(:disabled) {
  border-color: var(--text-muted);
}

.circle.open {
  outline: 2px solid var(--selection);
  outline-offset: 2px;
}

.circle:disabled {
  opacity: 0.5;
}

</style>

<!-- Not scoped: Reka renders the popover. It looks like the context menu: a surface panel with the strong edge and the
     overlay shadow. -->
<style>
.cc-popover {
  z-index: var(--z-menu);
  width: var(--popover-width);
  padding: var(--space-4);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--surface);
  box-shadow: var(--shadow-overlay);
  outline: none;
}
</style>
