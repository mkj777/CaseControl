<script setup lang="ts">
// Draws a device's LEDs in their current colours: matrix zones as a key grid, linear zones as rows of dots,
// single zones as one larger swatch. Everything scales with the width of the preview (ADR 0001 #28): dots and keys
// grow with the space up to a cap, long rows wrap. In the device view it is also where LEDs are selected
// (ADR 0001 #22) and where a right-click on a zone opens its menu (ADR 0001 #26). Without colours (`null`: a device
// showing its own lighting that cannot be read back) the LEDs are drawn empty, never in made-up colours. LEDs of
// brightness-only zones (a fixed white, e.g. the RTX 5080 FE) are drawn white at the colour's intensity (its highest
// channel) times `intensity`. On the stage every zone is centred, its name above it (ADR 0001 #45).
import { computed, onBeforeUnmount, ref } from 'vue'
import type { DeviceDescription, Zone } from '../ipc'
import { BLACK, parseHex, toHex } from '../lib/color'
import { matrixCells } from '../lib/device'
import { beginSweep, selectZone, sweepOver, zoneIndices, EMPTY, type Selection, type SweepMode } from '../lib/selection'
import StatusIcon from './StatusIcon.vue'
import { Button } from './ui'

const props = withDefaults(
  defineProps<{
    description: DeviceDescription
    /** One colour per LED, or `null` when what the device shows is unknown. */
    colors: readonly string[] | null
    selection?: Selection
    /** LEDs can be selected (device view in static colour mode). */
    interactive?: boolean
    /** `stage`: large with zone names (device view); `overview`: smaller and passive (Lighting overview). */
    variant?: 'stage' | 'overview'
    /** Indices of hidden zones. */
    hiddenZones?: ReadonlySet<number>
    /** Draw hidden zones (greyed, labelled, not selectable) instead of leaving them out. */
    showHidden?: boolean
    /** Output factor (0 to 1, device x master brightness) brightness-only LEDs are drawn at. */
    intensity?: number
  }>(),
  {
    selection: () => EMPTY,
    interactive: false,
    variant: 'overview',
    hiddenZones: () => new Set<number>(),
    showHidden: false,
    intensity: 1,
  },
)

const emit = defineEmits<{
  select: [selection: Selection]
  /** Right-click on a zone's name or one of its LEDs (stage only). */
  'zone-menu': [zone: number, event: MouseEvent]
}>()

interface ZoneLayout {
  zone: Zone
  index: number
  kind: 'matrix' | 'linear' | 'single'
  width: number
  hidden: boolean
  cells: { key: number; led: number | null }[]
}

const stage = computed(() => props.variant === 'stage')

const layout = computed<ZoneLayout[]>(() =>
  props.description.zones.flatMap((zone, index): ZoneLayout[] => {
    const hidden = props.hiddenZones.has(index)
    if (hidden && !props.showHidden) return []
    const matrix = matrixCells(zone)
    if (matrix) return [{ zone, index, kind: 'matrix', width: matrix.width, hidden, cells: matrix.cells }]
    const leds = zoneIndices(zone).map((led) => ({ key: led, led }))
    return [{ zone, index, kind: zone.kind === 'Single' ? 'single' : 'linear', width: 0, hidden, cells: leds }]
  }),
)

/** LEDs of brightness-only zones. */
const fixedLeds = computed(() => {
  const leds = new Set<number>()
  for (const zone of props.description.zones) if (zone.brightness_only) zoneIndices(zone).forEach((i) => leds.add(i))
  return leds
})

/** White at `hex`'s intensity (highest channel) times the output factor. */
function fixedWhite(hex: string): string {
  const c = parseHex(hex) ?? { r: 0, g: 0, b: 0 }
  const k = Math.min(1, Math.max(0, props.intensity))
  const v = Math.round(Math.max(c.r, c.g, c.b) * k)
  return toHex({ r: v, g: v, b: v })
}

/** The fill is exactly the device colour (white at its intensity on brightness-only LEDs); an LED that is off is
 * drawn as --led-off so it stays visible. */
function color(led: number): string | undefined {
  if (props.colors === null) return undefined
  const raw = props.colors[led] ?? BLACK
  const c = fixedLeds.value.has(led) ? fixedWhite(raw) : raw
  return c.toUpperCase() === BLACK ? 'var(--led-off)' : c
}
const isSelected = (leds: number[]) => leds.length > 0 && leds.every((i) => props.selection.has(i))
const selectable = (z: ZoneLayout) => props.interactive && !z.hidden

// Drag sweep: the mode of the stroke is fixed at pointer-down.
const sweep = ref<SweepMode | null>(null)
let current: Selection = EMPTY

function endSweep() {
  sweep.value = null
  window.removeEventListener('pointerup', endSweep)
  window.removeEventListener('pointercancel', endSweep)
}

function onDown(e: PointerEvent, z: ZoneLayout, leds: number[]) {
  if (!selectable(z) || e.button !== 0 || leds.length === 0) return
  e.preventDefault()
  // Mouse pointers are not captured implicitly, but release defensively so pointerenter reaches other LEDs.
  ;(e.target as Element).releasePointerCapture?.(e.pointerId)
  const [first, ...rest] = leds as [number, ...number[]]
  const start = beginSweep(props.selection, first, e.ctrlKey || e.metaKey)
  current = rest.reduce((sel, i) => sweepOver(sel, i, start.mode), start.sel)
  sweep.value = start.mode
  emit('select', current)
  window.addEventListener('pointerup', endSweep)
  window.addEventListener('pointercancel', endSweep)
}

function onEnter(z: ZoneLayout, leds: number[]) {
  if (!sweep.value || z.hidden) return
  const mode = sweep.value
  const next = leds.reduce((sel, i) => sweepOver(sel, i, mode), current)
  if (next !== current) {
    current = next
    emit('select', current)
  }
}

function onZoneName(e: MouseEvent, z: ZoneLayout) {
  if (!selectable(z)) return
  emit('select', selectZone(props.selection, zoneIndices(z.zone), e.ctrlKey || e.metaKey))
}

function onMenu(e: MouseEvent, z: ZoneLayout) {
  if (!stage.value) return
  e.preventDefault()
  emit('zone-menu', z.index, e)
}

const singleLeds = (z: ZoneLayout) => z.cells.map((c) => c.led as number)

onBeforeUnmount(endSweep)
</script>

<template>
  <div class="preview" :class="[variant, { interactive, unknown: colors === null }]">
    <div
      v-for="z in layout"
      :key="z.index"
      class="zone"
      :class="[z.kind, { hidden: z.hidden }]"
      @contextmenu="onMenu($event, z)"
    >
      <div v-if="stage" class="zone-head">
        <Button
          v-if="selectable(z)"
          variant="ghost"
          size="sm"
          class="zone-name"
          :title="`Select ${z.zone.name} (Ctrl-click to add)`"
          @click="onZoneName($event, z)"
        >
          {{ z.zone.name }}
        </Button>
        <span v-else class="zone-name">{{ z.zone.name }}</span>
        <StatusIcon v-if="z.hidden" status="hidden" />
      </div>

      <div
        v-if="z.kind === 'matrix'"
        class="matrix"
        :style="{ gridTemplateColumns: `repeat(${z.width}, minmax(0, 1fr))`, '--w': z.width }"
      >
        <template v-for="cell in z.cells" :key="cell.key">
          <span v-if="cell.led === null" class="cell empty" />
          <span
            v-else
            class="cell led"
            :class="{ selected: selectable(z) && selection.has(cell.led) }"
            :style="{ backgroundColor: color(cell.led) }"
            :title="stage ? description.leds[cell.led]?.name : undefined"
            @pointerdown="onDown($event, z, [cell.led])"
            @pointerenter="onEnter(z, [cell.led])"
          />
        </template>
      </div>

      <div v-else-if="z.kind === 'single'" class="singles">
        <span
          class="swatch led"
          :class="{ selected: selectable(z) && isSelected(singleLeds(z)) }"
          :style="{ backgroundColor: z.cells[0] ? color(z.cells[0].led as number) : undefined }"
          @pointerdown="onDown($event, z, singleLeds(z))"
          @pointerenter="onEnter(z, singleLeds(z))"
        />
      </div>

      <div v-else class="strip" :style="{ '--n': Math.max(1, z.cells.length) }">
        <span
          v-for="cell in z.cells"
          :key="cell.key"
          class="dot led"
          :class="{ selected: selectable(z) && selection.has(cell.led as number) }"
          :style="{ backgroundColor: color(cell.led as number) }"
          :title="stage ? description.leds[cell.led as number]?.name : undefined"
          @pointerdown="onDown($event, z, [cell.led as number])"
          @pointerenter="onEnter(z, [cell.led as number])"
        />
        <span v-if="z.cells.length === 0" class="muted small">No LEDs</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* LED preview (docs/design-system.md, "LED and key preview"). Sizes follow the preview's width (container query
   units): a row of n dots shares the width, clamped between a readable minimum (long zones wrap) and a cap (short
   zones do not balloon). LED fills never transition: they mirror the hardware. */
.preview {
  container-type: inline-size;
  display: flex;
  flex-direction: column;
  user-select: none;
}

.preview.stage {
  --gap: var(--space-2);
  --key-gap: var(--space-1);
  --dot-min: 14px;
  --dot-max: 28px;
  --key-max: 56px;
  --key-radius: var(--radius-sm);
  gap: var(--space-6);
}

/* The overview preview keeps small key corners: 6 px would turn its small keys into dots. */
.preview.overview {
  --gap: var(--space-1);
  --key-gap: 2px;
  --dot-min: 12px;
  --dot-max: 20px;
  --key-max: 28px;
  --key-radius: 3px;
  gap: var(--space-3);
}

.zone {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.zone.hidden {
  opacity: 0.45;
}

.zone-head {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  font-size: var(--text-sm);
}

.zone-head .zone-name {
  font-size: var(--text-sm);
  color: var(--text-muted);
}

/* The stage centres everything: zone name over its LEDs, each row of dots, the key grid and single swatches. The grid
   keeps the full width up to its cap (an auto margin alone would shrink it to nothing: its cells have no content). */
.stage .zone-head,
.stage .strip,
.stage .singles {
  justify-content: center;
}

.stage .singles {
  display: flex;
}

.stage .matrix {
  width: 100%;
  margin-inline: auto;
}

/* A zone without a button keeps the head's height, so switching modes does not move the LEDs. */
.zone-head {
  min-height: var(--control-height-sm);
}

/* On the stage the hidden zone's status icon stays readable; the rest of the zone is greyed. */
.stage .zone.hidden {
  opacity: 1;
}

.stage .zone.hidden .zone-name,
.stage .zone.hidden > :not(.zone-head) {
  opacity: 0.45;
}

.zone-head .zone-name:hover:not(:disabled) {
  color: var(--text);
}

.led {
  border: 1px solid var(--led-border);
}

/* Unknown colours: an empty outline, so the layout shows without pretending a colour. Both variants sit on the page
   background, where --led-border dashes are too faint to show the layout, so the line is lighter. */
.unknown .led {
  border-style: dashed;
  border-color: var(--field-border-hover);
  background: none;
}

.interactive .zone:not(.hidden) .led {
  cursor: pointer;
}

.interactive .zone:not(.hidden) .led:hover {
  border-color: var(--text-muted);
}

.led.selected {
  outline: 2px solid var(--selection);
  outline-offset: 2px;
}

.matrix {
  display: grid;
  gap: var(--key-gap);
  max-width: calc(var(--w) * var(--key-max));
}

.cell {
  aspect-ratio: 1;
  border-radius: var(--key-radius);
}

.cell.empty {
  border: 0;
}

.strip {
  display: flex;
  flex-wrap: wrap;
  gap: var(--gap);
}

.dot {
  flex: none;
  width: clamp(var(--dot-min), calc((100cqi - (var(--n) - 1) * var(--gap)) / var(--n)), var(--dot-max));
  aspect-ratio: 1;
  border-radius: var(--radius-full);
}

/* Single zones: up to 160 x 80 on the stage; the overview's sizes are below, also 2 : 1. */
.swatch {
  display: block;
  width: clamp(96px, 24cqi, 160px);
  aspect-ratio: 2 / 1;
  border-radius: var(--radius-md);
}

/* A device that is one single zone gets the large swatch; next to other zones a single zone stays small, so it does
   not outweigh the rest. */
.overview .swatch {
  width: calc(var(--device-swatch-width) / 3);
  border-radius: var(--radius-sm);
}

.overview .zone:only-child .swatch {
  width: min(100%, var(--device-swatch-width));
  border-radius: var(--radius-md);
}
</style>
