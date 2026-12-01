<script setup lang="ts">
// Page header (docs/design-system.md, "Page header"). Title with an optional status badge (slot `badge`), at most
// one description line. Slot `actions` holds the page's view actions (Rescan, Scan, Show
// hidden). Slot `controls` holds page-wide lighting controls (ADR 0001 #33, #35, #37): with it the header gets one
// toolbar row under the title, the `controls` group on the left and the `actions` group on the right, instead of
// putting the actions next to the title. One group is the flexible one: it starts from its narrowest width (a
// brightness slider at --toolbar-control-min-width) and grows into the free space, so the slider gives way before the
// row wraps. That is the left group, or with `flexActions` the right one (Lighting, ADR 0001 #41: profile, takeover,
// Show hidden and Rescan on the left; All brightness and the fallback colour on the right). `titleHidden` keeps the h1 for screen readers only, for a page
// the sidebar already names (Lighting, Conflicts, Settings): the toolbar row, if any, is then the first thing on the page;
// without one the header takes no space.
// With `back` it is the detail variant (the device view, ADR 0001 #45), one row: on the left the back link as an icon
// (Lucide ArrowLeft, its label as name and tooltip), slot `lead` (an icon before the title), the title and slot
// `badge`; on the right the slots `controls` and `actions`. The right side's slider shrinks first; when the whole
// title still does not fit beside it, the right side moves to a second row. A title longer than a whole row ellipsizes
// (full text as native tooltip). Without a title it is the back icon alone.
import { ArrowLeft } from '@lucide/vue'
import { RouterLink, type RouteLocationRaw } from 'vue-router'
import Tooltip from './Tooltip.vue'

withDefaults(
  defineProps<{
    /** Left out only when the page body is an EmptyState with its own h1 ("Device not found"). */
    title?: string
    description?: string
    back?: { to: RouteLocationRaw; label: string }
    /** Renders the title as a visually hidden h1: the page keeps its name, the sidebar shows where you are. */
    titleHidden?: boolean
    /** The lighting controls are too wide for the narrowest content (Lighting): below 680 px of toolbar width they
     * take the first row on their own and wrap. */
    wrapControls?: boolean
    /** The right group (slot `actions`) is the flexible one instead of the left: its content sits at the right edge
     * and its slider shrinks before the row wraps; the left group keeps its own width. */
    flexActions?: boolean
  }>(),
  {
    title: undefined,
    description: undefined,
    back: undefined,
    titleHidden: false,
    wrapControls: false,
    flexActions: false,
  },
)
</script>

<template>
  <div v-if="back" class="page-header detail">
    <div class="identity">
      <Tooltip :text="back.label">
        <RouterLink :to="back.to" class="back" :aria-label="back.label">
          <ArrowLeft class="back-icon" aria-hidden="true" />
        </RouterLink>
      </Tooltip>
      <template v-if="title">
        <slot name="lead" />
        <h1 :title="title">{{ title }}</h1>
        <slot name="badge" />
      </template>
    </div>
    <div v-if="title && ($slots.controls || $slots.actions)" class="tools">
      <slot name="controls" />
      <div v-if="$slots.actions" class="detail-actions"><slot name="actions" /></div>
    </div>
  </div>
  <div v-else class="page-header" :class="{ empty: title && titleHidden && !$slots.controls && !$slots.actions }">
    <h1 v-if="title && titleHidden" class="visually-hidden">{{ title }}</h1>
    <header v-if="title && !titleHidden" class="head">
      <div class="text">
        <div class="title-row">
          <h1>{{ title }}</h1>
          <slot name="badge" />
        </div>
        <p v-if="description" class="line">{{ description }}</p>
      </div>
      <div v-if="$slots.actions && !$slots.controls" class="actions"><slot name="actions" /></div>
    </header>
    <div
      v-if="title && ($slots.controls || (titleHidden && $slots.actions))"
      class="toolbar"
      :class="{ first: titleHidden, 'wrap-controls': wrapControls, 'flex-actions': flexActions }"
    >
      <div v-if="$slots.controls" class="group lighting"><slot name="controls" /></div>
      <div v-if="$slots.actions" class="group view"><slot name="actions" /></div>
    </div>
  </div>
</template>

<style scoped>
.page-header {
  margin-bottom: var(--space-10);
}

/* Detail variant. The identity starts from its content (the whole title) and the tools from their narrowest width (the
   slider at its minimum); the free space goes to the tools, so the slider grows up to its full width. The tools move to a second row only when the whole title does not
   fit beside them; the title ellipsizes only when it is longer than a row of its own. */
.detail {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-4) var(--space-6);
}

.identity {
  display: flex;
  flex: 0 1 auto;
  align-items: center;
  gap: var(--space-3);
  min-width: 0;
}

.identity h1 {
  min-width: 0;
  margin: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.tools {
  display: flex;
  flex: 1 1 min-content;
  align-items: center;
  justify-content: flex-end;
  gap: var(--space-4);
  min-width: min-content;
}

.detail-actions {
  display: flex;
  flex: none;
  gap: var(--space-1);
}

/* An icon button that is a link; the negative margin puts the arrow itself on the content's left edge. */
.back {
  display: inline-flex;
  flex: none;
  align-items: center;
  justify-content: center;
  width: var(--icon-button-size);
  height: var(--icon-button-size);
  margin-left: calc((var(--icon-size) - var(--icon-button-size)) / 2);
  border-radius: var(--radius-md);
  color: var(--text-muted);
  transition:
    color var(--transition),
    background-color var(--transition);
}

.back:hover {
  color: var(--text);
  background: var(--surface-hover);
}

.back-icon {
  flex: none;
  width: var(--icon-size);
  height: var(--icon-size);
}

/* A hidden title with nothing else in the header (Settings): the page starts with its content, no gap above it. */
.page-header.empty {
  margin-bottom: 0;
}

.head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-6);
}

.title-row {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.title-row h1 {
  margin: 0;
}

.line {
  max-width: var(--measure);
  margin-top: var(--space-3);
  color: var(--text-muted);
}

.actions {
  display: flex;
  flex: none;
  align-items: center;
  gap: var(--space-5);
}

/* One row: lighting controls left, view actions right. The lighting group starts from its narrowest width (the
   brightness slider at --toolbar-control-min-width) and grows into the free space, so the slider gives way before
   the row wraps; only when even that does not fit do the view actions move to a second row. With `wrapControls`, when
   the content is too narrow for the lighting group itself (the media query at the end), the lighting controls take
   the first row on their own and wrap, so nothing runs past the edge. */
.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4) var(--space-6);
  margin-top: var(--space-6);
}

.toolbar.first {
  margin-top: 0;
}

.group {
  display: flex;
  align-items: center;
  gap: var(--space-4);
}

.lighting {
  flex: 1 1 0;
  min-width: min-content;
}

.view {
  flex: none;
}

/* `flexActions`: the right group is the flexible one. Its base width is its narrowest (slider at its minimum), so the
   row wraps only when even that does not fit; it then takes the free space and keeps its content at the right edge
   (also when it has moved to a row of its own). The left group keeps the width of its content. */
.flex-actions .lighting {
  flex: none;
}

.flex-actions .view {
  flex: 1 1 0;
  justify-content: flex-end;
  min-width: min-content;
}

/* Below 964 px window width the content is narrower than 680 px (sidebar 220 px, page padding 2 x 32 px), too narrow
   for both Lighting toolbar groups side by side: the left group then takes the first row on its own and wraps. Media queries cannot read custom properties, so
   the number lives here and in docs/design-system.md ("Page header") only. */
@media (max-width: 963px) {
  .wrap-controls .lighting {
    flex-basis: 100%;
    flex-wrap: wrap;
  }
}
</style>
