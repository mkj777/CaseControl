<script setup lang="ts">
// Minimise, maximise/restore and close for the undecorated main window (ADR 0001 #29). Close hides to the tray,
// like the Windows close button did. Lucide icons with 1 px strokes, grey hover (no red, ADR 0001 #23).
import { Copy, Minus, Square, X } from '@lucide/vue'
import { getCurrentWindow } from '@tauri-apps/api/window'
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { hideToTray } from '../ipc'
import { IconButton } from './ui'

const win = getCurrentWindow()
const maximized = ref(false)
let unlisten: (() => void) | null = null
let disposed = false

function report(e: unknown) {
  console.warn('window control failed', e)
}

async function syncMaximized() {
  try {
    maximized.value = await win.isMaximized()
  } catch (e) {
    report(e)
  }
}

onMounted(async () => {
  await syncMaximized()
  try {
    const off = await win.onResized(() => void syncMaximized())
    if (disposed) off()
    else unlisten = off
  } catch (e) {
    report(e)
  }
})

onBeforeUnmount(() => {
  disposed = true
  unlisten?.()
})

const minimise = () => win.minimize().catch(report)
const toggleMaximise = () => win.toggleMaximize().catch(report)
const close = () => hideToTray().catch(report)
</script>

<template>
  <div class="controls">
    <IconButton window label="Minimise" :icon="Minus" @click="minimise" />
    <IconButton
      window
      :label="maximized ? 'Restore' : 'Maximise'"
      :icon="maximized ? Copy : Square"
      @click="toggleMaximise"
    />
    <IconButton window label="Close" :icon="X" @click="close" />
  </div>
</template>

<style scoped>
.controls {
  display: flex;
  height: 100%;
}
</style>
