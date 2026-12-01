<script setup lang="ts">
// One device on the Lighting overview (docs/design-system.md, "Device item"; ADR 0001 #44): the LED preview (default
// slot) directly on the page background and the name block under it. No card: only hover tints the item. The whole item
// is the link to the device view. The preview sits at the bottom of its area and the name block always has the height
// of two lines, so the name blocks of one grid row line up whatever the previews' heights are.
// The status is an icon only: the word is its tooltip and, visually hidden, part of the item's text for screen
// readers. Nothing inside the item is focusable (the Tooltip's anchor is a plain span).
// Hidden (ADR 0001 #26, #27): greyed, not a link, but still focusable so its context menu opens from the keyboard.
import { computed } from 'vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import type { DeviceKind } from '../ipc'
import type { StatusName } from '../lib/device'
import { KIND_ICON } from '../lib/deviceIcons'
import StatusIcon from './StatusIcon.vue'

const props = withDefaults(
  defineProps<{
    to: RouteLocationRaw
    name: string
    kind: DeviceKind
    status: StatusName | 'hidden'
    /** The muted second line (what the device shows); its height is kept when there is none. */
    line?: string
  }>(),
  { line: undefined },
)

const hidden = computed(() => props.status === 'hidden')
const rootProps = computed(() => (hidden.value ? { tabindex: 0, 'aria-disabled': true } : { to: props.to }))
</script>

<template>
  <component :is="hidden ? 'div' : RouterLink" v-bind="rootProps" class="device" :class="{ unlinked: hidden }">
    <div class="info">
      <div class="title">
        <component :is="KIND_ICON[kind]" class="icon kind" aria-hidden="true" />
        <span class="name" :title="name">{{ name }}</span>
        <StatusIcon :status="status" />
      </div>
      <div class="line">{{ line }}</div>
    </div>
    <div class="lights" aria-hidden="true"><slot /></div>
  </component>
</template>

<style scoped>
.device {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  min-width: 0;
  padding: var(--space-4);
  border-radius: var(--radius-lg);
  color: inherit;
  text-decoration: none;
  transition: background-color var(--transition);
}

.device:not(.unlinked):hover {
  background: var(--surface);
}

/* Shown above the name, but after it in the DOM: Chromium stops building a link's name from its content after about
   a hundred nodes, so a keyboard's LEDs in front would leave the item without a name. The area takes the height the
   row's tallest preview needs; every preview sits right above its name. */
.lights {
  order: -1;
  display: flex;
  flex: 1;
  flex-direction: column;
  justify-content: flex-end;
  min-height: var(--device-preview-min-height);
}

.title {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.icon {
  flex: none;
  width: var(--icon-size);
  height: var(--icon-size);
}

.kind {
  color: var(--text-muted);
}

.name {
  overflow: hidden;
  font-weight: var(--weight-strong);
  white-space: nowrap;
  text-overflow: ellipsis;
}

.line {
  height: calc(var(--leading) * var(--text-sm));
  overflow: hidden;
  font-size: var(--text-sm);
  color: var(--text-muted);
  white-space: nowrap;
  text-overflow: ellipsis;
}

/* Greyed, except the status icon, which says why and stays readable in --text-faint. */
.unlinked .lights,
.unlinked .kind,
.unlinked .name {
  opacity: 0.45;
}
</style>
