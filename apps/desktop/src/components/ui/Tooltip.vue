<script setup lang="ts">
// A short text shown next to a trigger on hover and on keyboard focus (docs/design-system.md, "Tooltip"; ADR 0001
// #37), built on Reka UI's Tooltip. The default slot is the trigger and receives `describedBy`, the id of the tooltip
// text, for its `aria-describedby`; that text is always in the DOM (hidden), so screen readers read it with
// the trigger. The visible box opens below the trigger without delay, stays open while the pointer is over the
// trigger or the box (Reka's grace area covers the gap), a click does not close it, and Escape closes it (WCAG
// 1.4.13). Text only, no interactive content. `align="end"` lines the box up with the trigger's right edge, for a
// trigger at the right end of a row. The box is portalled to the body, so it never widens the page. `suppressed` keeps
// it closed while the trigger's own popover or menu is open.
//
// The trigger is a wrapping span, not the slot element itself: a disabled button gets no pointer events in WebView2,
// so the span takes the hover (Settings, "Check for updates"); attributes such as class go to that span. Keyboard
// focus inside it (`:focus-visible` only, not after a click) opens the box through `focusin`, since `focus` does not
// bubble up to the span.
import { ref, useId, watch } from 'vue'
import { TooltipContent, TooltipPortal, TooltipProvider, TooltipRoot, TooltipTrigger } from 'reka-ui'

defineOptions({ inheritAttrs: false })

const props = withDefaults(defineProps<{ text: string; align?: 'start' | 'end'; suppressed?: boolean }>(), {
  align: 'start',
  suppressed: false,
})

const id = useId()
const open = ref(false)
let focused = false

function onFocusIn(e: FocusEvent) {
  focused = (e.target as HTMLElement).matches(':focus-visible')
  if (focused) open.value = true
}

function onFocusOut() {
  if (!focused) return
  focused = false
  open.value = false
}

/** While the trigger has keyboard focus a passing pointer does not close the box; only Escape or blur do. */
function onOpenChange(next: boolean) {
  if (!next && focused) return
  open.value = next
}

function onEscape() {
  focused = false
}

// The trigger opened its own panel: the box goes, so it does not cover the panel, and does not come back by itself.
watch(
  () => props.suppressed,
  (suppressed) => {
    if (!suppressed) return
    open.value = false
    focused = false
  },
)
</script>

<template>
  <TooltipProvider :delay-duration="0" :skip-delay-duration="0">
    <TooltipRoot :open="open && !suppressed" disable-closing-trigger ignore-non-keyboard-focus @update:open="onOpenChange">
      <TooltipTrigger as="span" class="cc-tooltip-anchor" v-bind="$attrs" @focusin="onFocusIn" @focusout="onFocusOut">
        <slot :describedBy="id" />
      </TooltipTrigger>
      <span :id="id" role="tooltip" class="tooltip-text">{{ text }}</span>
      <TooltipPortal>
        <TooltipContent
          class="cc-tooltip"
          side="bottom"
          :side-offset="8"
          :align="align"
          :collision-padding="4"
          aria-hidden="true"
          @escape-key-down="onEscape"
        >
          {{ text }}
        </TooltipContent>
      </TooltipPortal>
    </TooltipRoot>
  </TooltipProvider>
</template>

<style scoped>
/* The text the trigger's aria-describedby points at: always in the DOM, never shown (aria-describedby still reads
   hidden text). `display: none`, so it can never widen the page or add a scrollbar. */
.tooltip-text {
  display: none;
}
</style>

<!-- Not scoped: the box is portalled to the body, and the anchor span is rendered by Reka's trigger. -->
<style>
.cc-tooltip-anchor {
  position: relative;
  display: inline-flex;
}

/* A disabled button gets no pointer events in WebView2; let the pointer reach the anchor around it. */
.cc-tooltip-anchor > button:disabled {
  pointer-events: none;
}

.cc-tooltip {
  z-index: var(--z-menu);
  width: max-content;
  max-width: var(--tooltip-max-width);
  padding: var(--space-2) var(--space-3);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  line-height: var(--leading);
  color: var(--text);
  background: var(--surface-raised);
  box-shadow: var(--shadow-overlay);
  user-select: none;
}
</style>
