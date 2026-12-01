<script setup lang="ts">
// Modal dialog shell (docs/design-system.md, "Dialog"), built on Reka UI's Dialog, or its AlertDialog for `role`
// "alertdialog". On open, focus moves to the element marked `data-autofocus` (the safe choice), else to the first
// focusable one; Tab stays inside; Escape and a backdrop click emit `close` unless `busy`; on close, focus returns to
// the element that had it before. The caller owns `open`. Body in the default slot, buttons in the `actions` slot
// (Cancel first). Never `window.confirm` or `alert`.
import { computed, nextTick, ref, watch } from 'vue'
import {
  AlertDialogContent,
  AlertDialogOverlay,
  AlertDialogPortal,
  AlertDialogRoot,
  AlertDialogTitle,
  DialogContent,
  DialogOverlay,
  DialogPortal,
  DialogRoot,
  DialogTitle,
} from 'reka-ui'

const props = withDefaults(
  defineProps<{ open: boolean; title: string; role?: 'dialog' | 'alertdialog'; busy?: boolean }>(),
  { role: 'dialog', busy: false },
)
const emit = defineEmits<{ close: [] }>()

const parts = computed(() =>
  props.role === 'alertdialog'
    ? {
        Root: AlertDialogRoot,
        Portal: AlertDialogPortal,
        Overlay: AlertDialogOverlay,
        Content: AlertDialogContent,
        Title: AlertDialogTitle,
      }
    : { Root: DialogRoot, Portal: DialogPortal, Overlay: DialogOverlay, Content: DialogContent, Title: DialogTitle },
)

const FOCUSABLE =
  'button:not(:disabled), [href], input:not(:disabled), select:not(:disabled), textarea:not(:disabled), ' +
  '[tabindex]:not([tabindex="-1"])'

const panel = ref<HTMLElement | null>(null)

function onOpenAutoFocus(e: Event) {
  e.preventDefault()
  const el = e.target as HTMLElement
  panel.value = el
  const first = el.querySelector<HTMLElement>('[data-autofocus]') ?? el.querySelector<HTMLElement>(FOCUSABLE) ?? el
  first.focus()
}

// While busy the buttons are disabled; keep the focus in the dialog so Tab cannot leave it.
watch(
  () => props.busy,
  async (busy) => {
    if (!busy || !props.open) return
    await nextTick()
    const active = document.activeElement
    if (!active || active === document.body || active.matches(':disabled')) panel.value?.focus()
  },
)

function onOpenChange(open: boolean) {
  if (!open && !props.busy) emit('close')
}

function onEscape(e: Event) {
  if (props.busy) e.preventDefault()
}

function onBackdrop() {
  if (!props.busy) emit('close')
}
</script>

<template>
  <component :is="parts.Root" :open="open" @update:open="onOpenChange">
    <component :is="parts.Portal">
      <component :is="parts.Overlay" class="cc-backdrop" @click.self="onBackdrop">
        <!-- Outside presses never dismiss through Reka: the backdrop's own click does, and only on the backdrop. -->
        <component
          :is="parts.Content"
          class="cc-dialog"
          aria-modal="true"
          :aria-describedby="undefined"
          @open-auto-focus="onOpenAutoFocus"
          @escape-key-down="onEscape"
          @pointer-down-outside="(e: Event) => e.preventDefault()"
          @interact-outside="(e: Event) => e.preventDefault()"
        >
          <component :is="parts.Title" as="h2" class="cc-dialog-title">{{ title }}</component>
          <div class="cc-dialog-body"><slot /></div>
          <div v-if="$slots.actions" class="cc-dialog-actions"><slot name="actions" /></div>
        </component>
      </component>
    </component>
  </component>
</template>

<!-- Not scoped: the dialog is portalled to the body. -->
<style>
.cc-backdrop {
  position: fixed;
  inset: 0;
  z-index: var(--z-dialog);
  display: grid;
  place-items: center;
  padding: var(--space-6);
  background: var(--backdrop);
}

.cc-dialog {
  width: min(var(--dialog-width), 100%);
  max-height: 100%;
  overflow-y: auto;
  padding: var(--space-6);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-lg);
  background: var(--surface);
  box-shadow: var(--shadow-overlay);
}

.cc-dialog-title {
  margin-bottom: var(--space-4);
}

.cc-dialog-body {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  color: var(--text-muted);
}

.cc-dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
  margin-top: var(--space-6);
}
</style>
