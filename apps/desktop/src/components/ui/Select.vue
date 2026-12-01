<script setup lang="ts">
// A list of options in a dropdown (docs/design-system.md, "Select and menu"), for five or more options or long
// labels, built on Reka UI's Select. The trigger looks like a text field (fill, border, focus) with a chevron; the list
// opens below it at least as wide as the trigger and looks like a context menu, the chosen option checked. Options
// are passed as `options`; a `disabled` one stays in the list as a placeholder that cannot be chosen ("Off" while the
// device runs its default). Attributes (id, aria-label, aria-describedby) go to the trigger button.
import { Check, ChevronDown } from '@lucide/vue'
import {
  SelectContent,
  SelectIcon,
  SelectItem,
  SelectItemIndicator,
  SelectItemText,
  SelectPortal,
  SelectRoot,
  SelectTrigger,
  SelectValue,
  SelectViewport,
} from 'reka-ui'

defineOptions({ inheritAttrs: false })

export interface SelectOption {
  value: string
  label: string
  disabled?: boolean
}

const props = withDefaults(
  defineProps<{ modelValue: string; options: readonly SelectOption[]; disabled?: boolean }>(),
  { disabled: false },
)
const emit = defineEmits<{ 'update:modelValue': [value: string] }>()

/** Reka keeps the empty string for "nothing selected" and throws on an item that has it (the mode menu's "Off"
 * placeholder does), so it is swapped for a stand-in inside this component. */
const EMPTY = '__empty__'
const inner = (v: string) => (v === '' ? EMPTY : v)

function onUpdate(v: unknown) {
  if (typeof v !== 'string') return
  const next = v === EMPTY ? '' : v
  if (next !== props.modelValue) emit('update:modelValue', next)
}
</script>

<template>
  <SelectRoot :model-value="inner(modelValue)" :disabled="disabled" @update:model-value="onUpdate">
    <SelectTrigger v-bind="$attrs" class="select-trigger">
      <!-- Every label shares one grid cell and only the current one shows, so the trigger is as wide as the longest
           option, as the native select was, and does not change size with the choice. -->
      <SelectValue class="select-value">
        <span v-for="o in options" :key="o.value" :class="{ off: o.value !== modelValue }">{{ o.label }}</span>
      </SelectValue>
      <SelectIcon class="select-icon"><ChevronDown aria-hidden="true" /></SelectIcon>
    </SelectTrigger>
    <SelectPortal>
      <SelectContent class="cc-select" position="popper" side="bottom" align="start" :side-offset="4" :collision-padding="4">
        <SelectViewport>
          <SelectItem
            v-for="o in options"
            :key="o.value"
            :value="inner(o.value)"
            :disabled="o.disabled"
            class="cc-select-item"
          >
            <SelectItemIndicator class="cc-select-check" as-child>
              <Check aria-hidden="true" />
            </SelectItemIndicator>
            <SelectItemText class="cc-select-label">{{ o.label }}</SelectItemText>
          </SelectItem>
        </SelectViewport>
      </SelectContent>
    </SelectPortal>
  </SelectRoot>
</template>

<style scoped>
/* A button styled like a text field (styles.css "Fields"). */
.select-trigger {
  justify-content: space-between;
  gap: var(--space-2);
  min-width: 0;
  max-width: var(--control-max-width);
  padding: 0 var(--space-2) 0 var(--space-3);
  border: 1px solid var(--field-border);
  color: var(--text);
  background: var(--field-bg);
  transition: border-color var(--transition);
}

.select-trigger:hover:not(:disabled) {
  border-color: var(--field-border-hover);
  background: var(--field-bg);
}

.select-trigger:active:not(:disabled) {
  background: var(--field-bg);
}

.select-trigger:focus,
.select-trigger[data-state='open'] {
  border-color: var(--field-border-focus);
}

.select-trigger:disabled {
  border-color: var(--border);
  color: var(--text-disabled);
  background: var(--surface);
}

.select-value {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  min-width: 0;
  text-align: left;
}

.select-value > span {
  grid-area: 1 / 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.select-value > .off {
  visibility: hidden;
}

.select-icon {
  display: inline-flex;
  flex: none;
  color: var(--text-muted);
}

.select-icon :deep(svg) {
  width: var(--icon-size-sm);
  height: var(--icon-size-sm);
}

.select-trigger:disabled .select-icon {
  color: var(--text-disabled);
}
</style>

<!-- Not scoped: the list is portalled to the body. It looks like the context menu. -->
<style>
.cc-select {
  z-index: var(--z-menu);
  min-width: max(var(--reka-select-trigger-width), var(--menu-min-width));
  max-height: var(--reka-select-content-available-height);
  padding: var(--space-1);
  overflow: hidden;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--surface);
  box-shadow: var(--shadow-overlay);
}

.cc-select-item {
  display: flex;
  align-items: center;
  height: var(--control-height-sm);
  padding: 0 var(--space-3) 0 calc(var(--space-3) + var(--space-6));
  position: relative;
  border-radius: var(--radius-sm);
  font-size: var(--text-md);
  color: var(--text);
  outline: none;
  cursor: pointer;
  transition: background-color var(--transition);
}

.cc-select-item[data-highlighted] {
  background: var(--surface-hover);
}

.cc-select-item[data-disabled] {
  color: var(--text-disabled);
  cursor: default;
}

.cc-select-check {
  position: absolute;
  left: var(--space-3);
  width: var(--icon-size-sm);
  height: var(--icon-size-sm);
}

.cc-select-label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
</style>
