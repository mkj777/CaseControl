<script setup lang="ts" generic="T extends string">
// 2 to 4 short, mutually exclusive options visible at once (docs/design-system.md, "Segmented control"), built on
// Reka UI's RadioGroup: one value is always selected, Tab reaches the selected segment, arrow keys (and Home / End)
// move the selection and wrap around. Five or more options belong in a Select.
import { RadioGroupItem, RadioGroupRoot } from 'reka-ui'

const props = withDefaults(
  defineProps<{ modelValue: T; options: readonly { value: T; label: string }[]; disabled?: boolean }>(),
  { disabled: false },
)
const emit = defineEmits<{ 'update:modelValue': [value: T] }>()

function select(value: unknown) {
  if (typeof value === 'string' && value !== props.modelValue) emit('update:modelValue', value as T)
}
</script>

<template>
  <RadioGroupRoot
    class="segmented"
    :model-value="modelValue"
    :disabled="disabled"
    loop
    @update:model-value="select"
  >
    <RadioGroupItem
      v-for="o in options"
      :key="o.value"
      :value="o.value"
      class="segment"
      :class="{ selected: o.value === modelValue }"
    >
      {{ o.label }}
    </RadioGroupItem>
  </RadioGroupRoot>
</template>

<style scoped>
.segmented {
  display: inline-grid;
  grid-auto-columns: 1fr;
  grid-auto-flow: column;
  height: var(--control-height);
  padding: 2px;
  border: 1px solid var(--field-border);
  border-radius: var(--radius-md);
  background: var(--field-bg);
}

.segment {
  height: 100%;
  padding: 0 var(--space-3);
  border: 0;
  border-radius: calc(var(--radius-md) - 3px);
  color: var(--text-muted);
  background: none;
}

.segment:hover:not(:disabled) {
  color: var(--text);
  background: none;
}

.segment.selected,
.segment.selected:hover:not(:disabled) {
  color: var(--text);
  background: var(--surface-hover);
}

.segment:disabled {
  color: var(--text-disabled);
}

.segment:focus-visible {
  outline-offset: 0;
}
</style>
