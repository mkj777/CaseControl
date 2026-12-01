<script setup lang="ts">
// Whole-number field with its range shown next to it (docs/design-system.md, "Number field"), built on Reka UI's
// NumberField. Typed text commits on blur or Enter, not per keystroke; arrow keys, Page Up / Down, Home / End and the
// mouse wheel (while focused) step and commit at once, as the native number input did. Out-of-range input is clamped
// to the range on commit (decision 12); input that is not a number goes back to the current value. Attributes (id,
// aria-label, aria-describedby) go to the <input>. There are no spin buttons.
import { computed, nextTick, ref, useAttrs, useId, watch } from 'vue'
import { NumberFieldInput, NumberFieldRoot } from 'reka-ui'

defineOptions({ inheritAttrs: false })

const props = withDefaults(defineProps<{ modelValue: number; min: number; max: number; disabled?: boolean }>(), {
  disabled: false,
})
const emit = defineEmits<{ 'update:modelValue': [value: number] }>()

const attrs = useAttrs()
const hintId = `${useId()}-range`
const describedBy = computed(() => [attrs['aria-describedby'], hintId].filter(Boolean).join(' '))
const width = computed(() => `${Math.max(String(props.min).length, String(props.max).length) + 4}ch`)

/** What the field shows; Reka writes the committed, clamped value here. */
const draft = ref<number | undefined>(props.modelValue)
watch(
  () => props.modelValue,
  (v) => (draft.value = v),
)

function onCommit(v: number | undefined) {
  if (v === undefined || !Number.isFinite(v)) {
    // Not a number (an empty field): show the current value again. Reka has emptied the field; the value has to
    // change once for it to write the text back.
    draft.value = undefined
    void nextTick(() => (draft.value = props.modelValue))
    return
  }
  draft.value = v
  if (v !== props.modelValue) emit('update:modelValue', v)
}

/** Plain digits, no grouping, whatever the system locale. */
const FORMAT: Intl.NumberFormatOptions = { useGrouping: false, maximumFractionDigits: 0 }
</script>

<template>
  <span class="number-field">
    <NumberFieldRoot
      :model-value="draft"
      :min="min"
      :max="max"
      :step="1"
      :disabled="disabled"
      :format-options="FORMAT"
      locale="en-US"
      @update:model-value="onCommit"
    >
      <NumberFieldInput
        v-bind="attrs"
        type="text"
        class="number-input"
        :aria-describedby="describedBy"
        :style="{ width }"
      />
    </NumberFieldRoot>
    <span :id="hintId" class="range">{{ min }} to {{ max }}</span>
  </span>
</template>

<style scoped>
.number-field {
  display: inline-flex;
  align-items: center;
  gap: var(--space-3);
}

.number-input {
  font-variant-numeric: tabular-nums;
}

.range {
  font-size: var(--text-sm);
  white-space: nowrap;
  color: var(--text-muted);
}
</style>
