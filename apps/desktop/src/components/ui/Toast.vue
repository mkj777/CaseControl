<script setup lang="ts">
// Short-lived message about an action whose result is not visible where the user is looking (docs/design-system.md,
// "Toast"), e.g. "3 devices released". One at a time, at the bottom right of the window over the content. It
// dismisses itself after `duration` ms or with its close button. A new toast (another `toast.id`) replaces the
// current one and starts the timer again. Built on Reka UI's Toast: it announces the text politely (`background`)
// to screen readers. Its extras are switched off so the behaviour stays as before: no pause while hovered or while
// the window is in the background, no swipe to dismiss, no F8 hotkey.
import { X } from '@lucide/vue'
import { ToastClose, ToastDescription, ToastProvider, ToastRoot, ToastViewport } from 'reka-ui'
import IconButton from './IconButton.vue'

withDefaults(
  defineProps<{
    /** The toast to show; `id` tells a new toast from the same text shown again. */
    toast: { id: number; text: string } | null
    duration?: number
  }>(),
  { duration: 5000 },
)
const emit = defineEmits<{ dismiss: [] }>()

function onOpen(open: boolean) {
  if (!open) emit('dismiss')
}
</script>

<template>
  <ToastProvider
    label="Notification"
    :duration="duration"
    disable-swipe
    disable-hover-pause
    disable-window-blur-pause
  >
    <ToastRoot v-if="toast" :key="toast.id" :open="true" type="background" class="cc-toast" @update:open="onOpen">
      <ToastDescription class="cc-toast-text">{{ toast.text }}</ToastDescription>
      <ToastClose as-child>
        <IconButton label="Dismiss" :icon="X" />
      </ToastClose>
    </ToastRoot>
    <ToastViewport class="cc-toast-region" :hotkey="[]" label="Notifications" />
  </ToastProvider>
</template>

<!-- Not scoped: Reka moves the toast into the viewport element. -->
<style>
/* Fixed to the window corner, over the content; empty (and sizeless) while no toast shows. */
.cc-toast-region {
  position: fixed;
  right: var(--space-6);
  bottom: var(--space-6);
  z-index: var(--z-menu);
  margin: 0;
  padding: 0;
  list-style: none;
  outline: none;
}

.cc-toast {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  max-width: var(--dialog-width);
  padding: var(--space-2) var(--space-2) var(--space-2) var(--space-4);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  color: var(--text);
  background: var(--surface-raised);
  box-shadow: var(--shadow-overlay);
}

.cc-toast-text {
  flex: 1;
  min-width: 0;
  margin: 0;
}
</style>
