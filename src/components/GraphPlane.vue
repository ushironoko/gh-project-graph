<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import type { DetailEntry } from "../composables/useDetails.ts";
import { useViewport } from "../composables/useViewport.ts";
import type { Layout } from "../layout/layout.ts";
import { timeTicks } from "../layout/ticks.ts";
import { matchesQuery, neighborhood } from "../model/filter.ts";
import type { GraphEdge, GraphNode } from "../model/types.ts";
import { CARD, EXPANDED_MAX_HEIGHT, EXPANDED_WIDTH } from "../ui/dimensions.ts";
import { edgeVerb } from "../ui/labels.ts";
import { edgeGeometry, type Rect } from "../view/edgePath.ts";
import { fitBounds, intersects, panBy, visibleWorldRect } from "../view/viewport.ts";
import type { DrawnEdge } from "./EdgeLayer.vue";
import EdgeLayer from "./EdgeLayer.vue";
import GraphCard from "./GraphCard.vue";

const { nodes, edges, layout, pxPerDay, query, entries, fitKey, insets } = defineProps<{
  nodes: GraphNode[];
  edges: GraphEdge[];
  layout: Layout;
  pxPerDay: number;
  query: string;
  entries: ReadonlyMap<string, DetailEntry>;
  fitKey: number;
  insets: { top: number; left: number; axis: number };
}>();

const emit = defineEmits<{ loadDetail: [node: GraphNode, force: boolean] }>();

const DAY = 86_400_000;
const PAD = 24;

const root = ref<HTMLElement | null>(null);
const { viewport, size, dragging, zoomBy } = useViewport(root);
const selectedId = ref<string | null>(null);
const hoveredId = ref<string | null>(null);
const matchCursor = ref(-1);

const byId = computed(() => new Map(nodes.map((n) => [n.id, n])));

const rects = computed(() => {
  const map = new Map<string, Rect>();
  layout.positions.forEach((p, id) =>
    map.set(id, { x: p.x, y: p.y, width: CARD.cardWidth, height: CARD.cardHeight }),
  );
  return map;
});

const lod = computed<"near" | "mid" | "far">(() =>
  viewport.value.k >= 0.6 ? "near" : viewport.value.k >= 0.3 ? "mid" : "far",
);

const viewRect = computed(() => {
  const r = visibleWorldRect(viewport.value, size.value);
  const m = 200 / viewport.value.k;
  return { minX: r.minX - m, minY: r.minY - m, maxX: r.maxX + m, maxY: r.maxY + m };
});

const rectBounds = (r: Rect) => ({
  minX: r.x,
  minY: r.y,
  maxX: r.x + r.width,
  maxY: r.y + r.height,
});

const renderedNodes = computed(() =>
  nodes.filter((n) => {
    const r = rects.value.get(n.id);
    return (
      r !== undefined && (n.id === selectedId.value || intersects(rectBounds(r), viewRect.value))
    );
  }),
);

const geometries = computed(() =>
  edges.flatMap((e) => {
    const a = rects.value.get(e.from);
    const b = rects.value.get(e.to);
    return a && b ? [{ edge: e, geo: edgeGeometry(a, b, { gap: CARD.rowGap }) }] : [];
  }),
);

const focusId = computed(() => hoveredId.value ?? selectedId.value);
const hood = computed(() => (focusId.value ? neighborhood(edges, focusId.value) : null));

const nodeLabel = (id: string) => {
  const n = byId.value.get(id);
  return n ? `${n.number ? `#${n.number}` : "draft"} ${n.title}` : id;
};

const drawnEdges = computed<DrawnEdge[]>(() =>
  geometries.value
    .filter(
      ({ geo, edge }) => intersects(geo.box, viewRect.value) || hood.value?.edges.has(edge.id),
    )
    .map(({ edge, geo }) => ({
      id: edge.id,
      kind: edge.kind,
      d: geo.d,
      title: `${nodeLabel(edge.from)} ${edgeVerb[edge.kind]} ${nodeLabel(edge.to)}`,
      state: !hood.value ? "normal" : hood.value.edges.has(edge.id) ? "active" : "dimmed",
    })),
);

const matches = computed(() => {
  if (!query.trim()) return null;
  return nodes.filter((n) => matchesQuery(n, query));
});
const matchIds = computed(() => (matches.value ? new Set(matches.value.map((n) => n.id)) : null));

const relationsOf = (id: string) =>
  edges.flatMap((edge) => {
    const outgoing = edge.from === id;
    if (!outgoing && edge.to !== id) return [];
    const other = byId.value.get(outgoing ? edge.to : edge.from);
    return other ? [{ edge, other, outgoing }] : [];
  });

const timeToX = (t: number) => ((t - layout.origin) / DAY) * pxPerDay;
const screenX = (worldX: number) => worldX * viewport.value.k + viewport.value.x;

const ticks = computed(() => {
  const r = visibleWorldRect(viewport.value, size.value);
  const t0 = layout.origin + (r.minX / pxPerDay) * DAY;
  const t1 = layout.origin + (r.maxX / pxPerDay) * DAY;
  return timeTicks(t0, t1, (pxPerDay * viewport.value.k) / DAY, 96).items.map((t) => ({
    ...t,
    x: screenX(timeToX(t.t)),
  }));
});

const todayX = computed(() => screenX(timeToX(Date.now())));

const contentTop = computed(() => insets.top + insets.axis);

const worldStyle = computed(() => ({
  transform: `translate(${viewport.value.x}px, ${viewport.value.y}px) scale(${viewport.value.k})`,
}));

const dotStyle = computed(() => {
  let step = 24 * viewport.value.k;
  while (step < 12) step *= 2;
  return {
    backgroundSize: `${step}px ${step}px`,
    backgroundPosition: `${viewport.value.x}px ${viewport.value.y}px`,
    "--content-top": `${contentTop.value}px`,
    "--axis-top": `${insets.top}px`,
    "--axis-height": `${insets.axis}px`,
  };
});

const area = computed(() => ({
  x: insets.left,
  y: contentTop.value,
  width: Math.max(1, size.value.width - insets.left),
  height: Math.max(1, size.value.height - contentTop.value),
}));

const fit = () => {
  if (size.value.width === 0 || layout.positions.size === 0) return;
  const a = area.value;
  const f = fitBounds(layout.bounds, { width: a.width, height: a.height }, 40);
  viewport.value = { ...f, x: f.x + a.x, y: f.y + a.y };
};

const zoomCentered = (factor: number) => {
  const a = area.value;
  zoomBy(factor, { x: a.x + a.width / 2, y: a.y + a.height / 2 });
};

const ensureVisible = (id: string) => {
  const r = rects.value.get(id);
  if (!r) return;
  const expanded = id === selectedId.value;
  const v = viewport.value;
  const a = area.value;
  const left = r.x * v.k + v.x;
  const top = r.y * v.k + v.y;
  const right = left + (expanded ? EXPANDED_WIDTH : r.width) * v.k;
  const bottom = top + (expanded ? EXPANDED_MAX_HEIGHT : r.height) * v.k;
  const minX = a.x + PAD;
  const maxX = size.value.width - PAD;
  const minY = a.y + PAD;
  const maxY = size.value.height - PAD;
  const dx = right > maxX ? maxX - right : 0;
  const dy = bottom > maxY ? maxY - bottom : 0;
  viewport.value = panBy(v, Math.max(dx, minX - left), Math.max(dy, minY - top));
};

const placeAt = (r: Rect, k: number) => {
  const a = area.value;
  viewport.value = {
    k,
    x: a.x + a.width / 2 - (r.x + EXPANDED_WIDTH / 2) * k,
    y: a.y + PAD - r.y * k,
  };
};

const select = (node: GraphNode) => {
  selectedId.value = node.id;
  emit("loadDetail", node, false);
  const r = rects.value.get(node.id);
  if (r && viewport.value.k < 0.6) placeAt(r, 0.9);
  void nextTick(() => ensureVisible(node.id));
};

const toggle = (node: GraphNode) => {
  if (dragging.value) return;
  if (selectedId.value === node.id) selectedId.value = null;
  else select(node);
};

const jump = (id: string) => {
  const node = byId.value.get(id);
  const r = rects.value.get(id);
  if (!node || !r) return;
  placeAt(r, Math.min(Math.max(viewport.value.k, 0.8), 1.2));
  select(node);
};

const focusNextMatch = (direction = 1) => {
  const list = [...(matches.value ?? [])].sort((a, b) => a.createdAt - b.createdAt);
  if (list.length === 0) return;
  matchCursor.value = (matchCursor.value + direction + list.length) % list.length;
  const target = list[matchCursor.value];
  if (target) jump(target.id);
};

const onBackgroundClick = (e: MouseEvent) => {
  if (dragging.value) return;
  if (e.target instanceof Element && e.target.closest(".card")) return;
  selectedId.value = null;
};

const PAN_STEP = 96;

const arrowPan: Record<string, [number, number]> = {
  ArrowLeft: [1, 0],
  ArrowRight: [-1, 0],
  ArrowUp: [0, 1],
  ArrowDown: [0, -1],
};

const onKey = (e: KeyboardEvent) => {
  if (e.metaKey || e.ctrlKey || e.altKey) return;
  const target = e.target instanceof HTMLElement ? e.target : null;
  if (target?.closest("input, textarea, select, [popover]")) return;
  const pan = arrowPan[e.key];
  if (pan) {
    if (target && target !== document.body && !root.value?.contains(target)) return;
    e.preventDefault();
    const step = e.shiftKey ? PAN_STEP * 4 : PAN_STEP;
    viewport.value = panBy(viewport.value, pan[0] * step, pan[1] * step);
  } else if (e.key === "Escape") selectedId.value = null;
  else if (e.key === "f" || e.key === "F") fit();
  else if (e.key === "+" || e.key === "=") zoomCentered(1.25);
  else if (e.key === "-") zoomCentered(0.8);
};

const onFocusIn = (e: FocusEvent) => {
  if (!(e.target instanceof Element) || !e.target.matches(":focus-visible")) return;
  const card = e.target.closest<HTMLElement>("[data-node-id]");
  const id = card?.dataset.nodeId;
  if (id) ensureVisible(id);
};

const keepUnscrolled = () => {
  const el = root.value;
  if (el && (el.scrollLeft !== 0 || el.scrollTop !== 0)) el.scrollTo(0, 0);
};

watch(
  () => [fitKey, size.value.width > 0] as const,
  ([, ready], prev) => {
    if (ready && (prev === undefined || prev[0] !== fitKey || !prev[1])) {
      selectedId.value = null;
      fit();
    }
  },
  { immediate: true },
);

watch(
  () => pxPerDay,
  (next, prev) => {
    if (!prev || prev === next) return;
    const v = viewport.value;
    const a = area.value;
    const anchor = a.x + a.width / 2;
    const centerWorld = (anchor - v.x) / v.k;
    viewport.value = { ...v, x: anchor - centerWorld * (next / prev) * v.k };
  },
);

watch(
  () => insets.left,
  (next, prev) => {
    if (prev === undefined || next === prev) return;
    viewport.value = panBy(viewport.value, (next - prev) / 2, 0);
    if (selectedId.value) ensureVisible(selectedId.value);
  },
);

watch(
  () => query,
  () => {
    matchCursor.value = -1;
  },
);

watch(
  () => nodes,
  (next) => {
    if (selectedId.value && !next.some((n) => n.id === selectedId.value)) selectedId.value = null;
  },
);

onMounted(() => window.addEventListener("keydown", onKey));
onBeforeUnmount(() => window.removeEventListener("keydown", onKey));

const onHover = (id: string, over: boolean) => {
  if (over && !dragging.value) hoveredId.value = id;
  else if (!over && hoveredId.value === id) hoveredId.value = null;
};

defineExpose({
  fit,
  zoomBy: zoomCentered,
  focusNextMatch,
  zoom: computed(() => viewport.value.k),
  matchCount: computed(() => matches.value?.length ?? null),
  matchIndex: computed(() => (matchCursor.value >= 0 ? matchCursor.value : null)),
});
</script>

<template>
  <div
    ref="root"
    class="plane"
    :class="{ dragging }"
    :style="dotStyle"
    aria-label="Issue と PR の関係グラフ。ドラッグか矢印キーで移動、⌘ + スクロールで拡大縮小、Esc で詳細を閉じる"
    aria-roledescription="グラフ"
    role="application"
    tabindex="-1"
    @click="onBackgroundClick"
    @focusin="onFocusIn"
    @keydown.esc="selectedId = null"
    @scroll="keepUnscrolled"
  >
    <svg aria-hidden="true" class="grid">
      <line
        v-for="t in ticks"
        :key="t.t"
        :x1="t.x"
        :x2="t.x"
        :y1="insets.top"
        y2="100%"
        :class="{ major: t.major }"
      />
      <line class="today" :x1="todayX" :x2="todayX" :y1="insets.top" y2="100%" />
    </svg>

    <div class="world" :style="worldStyle">
      <EdgeLayer :edges="drawnEdges" :zoom="viewport.k" />
      <GraphCard
        v-for="n in renderedNodes"
        :key="n.id"
        :node="n"
        :x="layout.positions.get(n.id)?.x ?? 0"
        :y="layout.positions.get(n.id)?.y ?? 0"
        :expanded="selectedId === n.id"
        :dimmed="hood !== null && !hood.nodes.has(n.id)"
        :matched="matchIds === null || matchIds.has(n.id)"
        :lod="lod"
        :entry="entries.get(n.id)"
        :relations="selectedId === n.id ? relationsOf(n.id) : []"
        @hover="(over) => onHover(n.id, over)"
        @jump="jump"
        @reload="emit('loadDetail', n, true)"
        @toggle="toggle(n)"
      />
    </div>

    <div aria-hidden="true" class="edge" />

    <div aria-hidden="true" class="axis">
      <span
        v-for="t in ticks"
        :key="t.t"
        class="tick"
        :class="{ major: t.major, covered: Math.abs(t.x - todayX) < 44 }"
        :style="{ transform: `translateX(${t.x}px)` }"
      >{{ t.label }}</span>
      <span class="now" :style="{ transform: `translateX(${todayX}px)` }"><span>今日</span></span>
    </div>
  </div>
</template>

<style scoped>
.plane {
  position: absolute;
  inset: 0;
  overflow: hidden;
  background-color: var(--plane);
  background-image: radial-gradient(circle at 1px 1px, var(--dot) 1px, transparent 1.2px);
  cursor: grab;
  touch-action: none;
  user-select: none;
  outline: none;
}
.plane.dragging {
  cursor: grabbing;
}
.plane.dragging :deep(.card) {
  pointer-events: none;
}
.grid {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}
.grid line {
  stroke: var(--separator);
  stroke-width: 1;
}
.grid line.major {
  stroke: var(--separator-strong);
}
.grid line.today {
  stroke: var(--now);
  stroke-width: 1.5;
}
.world {
  position: absolute;
  left: 0;
  top: 0;
  transform-origin: 0 0;
  will-change: transform;
}
.edge {
  position: absolute;
  inset: 0 0 auto;
  height: calc(var(--content-top) + 20px);
  background: linear-gradient(
    to bottom,
    var(--plane) 0,
    color-mix(in srgb, var(--plane) 92%, transparent) calc(100% - 28px),
    transparent
  );
  -webkit-backdrop-filter: blur(6px);
  backdrop-filter: blur(6px);
  mask-image: linear-gradient(to bottom, #000 calc(100% - 24px), transparent);
  pointer-events: none;
  z-index: 25;
}
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .edge {
    height: var(--content-top);
    background: var(--plane);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    mask-image: none;
    box-shadow: 0 1px 0 var(--separator);
  }
}
.axis {
  position: absolute;
  left: 0;
  right: 0;
  top: var(--axis-top);
  height: var(--axis-height);
  overflow: hidden;
  pointer-events: none;
  z-index: 26;
}
.tick {
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  padding: 0 6px;
  border-left: 1px solid var(--separator-strong);
  color: var(--label-2);
  font-size: 11px;
  line-height: var(--axis-height);
  white-space: nowrap;
}
.tick.major {
  color: var(--label);
  font-weight: 600;
}
.tick.covered {
  visibility: hidden;
}
.now {
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  display: flex;
  align-items: center;
}
.now::after {
  content: "";
  position: absolute;
  left: -0.75px;
  top: 50%;
  bottom: 0;
  width: 1.5px;
  background: var(--now);
}
.now span {
  position: relative;
  z-index: 1;
  padding: 0 8px;
  border-radius: 9px;
  background: var(--now-fill);
  color: #fff;
  font-size: 11px;
  font-weight: 600;
  line-height: 18px;
  transform: translateX(-50%);
}
</style>
