<script setup lang="ts">
// A single-value slider (docs/design-system.md, "Slider"), built on Reka UI's Slider and drawn like the native
// Chromium range it replaced: a thin track filled with the accent up to a round accent thumb. `update:modelValue`
// fires while dragging (live, ADR 0001 #21), `change` once the drag ends and with every key step, always after the
// last `update:modelValue`, and also for a drag that ends where it started, so a final persisting send is never
// missed. Always show the value next to it (Field's `value` slot or a NumberField).
//
// The focusable element is the thumb (`role="slider"`), so `id`, `aria-label`, `aria-labelledby` and
// `aria-describedby` go to it; class and style go to the root. A Field label names it through `labelId` (a `<label
// for>` cannot point at a span).
import { computed, useAttrs } from 'vue'
import { SliderRange, SliderRoot, SliderThumb, SliderTrack } from 'reka-ui'

defineOptions({ inheritAttrs: false })

const props = withDefaults(
  defineProps<{ modelValue: number; min: number; max: number; step?: number; disabled?: boolean }>(),
  { step: 1, disabled: false },
)
const emit = defineEmits<{ 'update:modelValue': [value: number]; change: [value: number] }>()

const attrs = useAttrs()
const rootAttrs = computed(() => ({ class: attrs.class, style: attrs.style }))
const thumbAttrs = computed(() => {
  const { class: _c, style: _s, ...rest } = attrs
  return rest
})

const value = computed(() => [props.modelValue])

/** The value of the running gesture that `change` still has to report. */
let uncommitted: number | null = null

function flushChange() {
  const next = uncommitted
  uncommitted = null
  if (next !== null) emit('change', next)
}

/** Deferred: on a key step Reka commits before it updates the value. */
const flushSoon = () => queueMicrotask(flushChange)

function onUpdate(v: number[] | undefined) {
  const next = v?.[0]
  if (next === undefined) return
  uncommitted = next
  emit('update:modelValue', next)
}

function onCommit(v: number[]) {
  const next = v[0]
  if (next === undefined) return
  uncommitted = next
  flushSoon()
}
</script>

<template>
  <SliderRoot
    v-bind="rootAttrs"
    class="slider"
    :model-value="value"
    :min="min"
    :max="max"
    :step="step"
    :disabled="disabled"
    @update:model-value="onUpdate"
    @value-commit="onCommit"
    @pointerup="flushSoon"
    @lostpointercapture="flushSoon"
  >
    <SliderTrack class="track">
      <SliderRange class="range" />
    </SliderTrack>
    <SliderThumb v-bind="thumbAttrs" class="thumb" />
  </SliderRoot>
</template>

<style scoped>
.slider {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
  max-width: var(--control-max-width);
  height: var(--slider-thumb-size);
  margin: 0;
  touch-action: none;
  user-select: none;
}

.track {
  position: relative;
  flex: 1;
  height: var(--slider-track-height);
  overflow: hidden;
  border-radius: var(--radius-full);
  background: var(--field-border-hover);
}

.range {
  position: absolute;
  height: 100%;
  background: var(--accent);
}

.thumb {
  display: block;
  width: var(--slider-thumb-size);
  height: var(--slider-thumb-size);
  border-radius: var(--radius-full);
  background: var(--accent);
  cursor: pointer;
  transition: background-color var(--transition);
}

.thumb:hover {
  background: var(--accent-hover);
}

.slider[data-disabled] .range,
.slider[data-disabled] .thumb {
  background: var(--text-disabled);
  cursor: default;
}

.slider[data-disabled] .track {
  background: var(--border-strong);
}
</style>
