<script setup lang="ts">
import { computed } from "vue";
import { MAX_PX_PER_DAY, MIN_PX_PER_DAY } from "../layout/layout.ts";
import { edgeKinds, type EdgeKind, type Graph } from "../model/types.ts";
import { edgeLabels } from "../ui/labels.ts";
import SymbolIcon from "./SymbolIcon.vue";

const { visible, kinds, kindCounts } = defineProps<{
  visible: Graph;
  kinds: ReadonlySet<EdgeKind>;
  kindCounts: Record<EdgeKind, number>;
}>();

const emit = defineEmits<{ toggleKind: [kind: EdgeKind]; hide: [] }>();

const showClosed = defineModel<boolean>("showClosed", { required: true });
const showExternal = defineModel<boolean>("showExternal", { required: true });
const hideIsolated = defineModel<boolean>("hideIsolated", { required: true });
const pxPerDay = defineModel<number>("pxPerDay", { required: true });

const SLIDER_MAX = 1000;
const slider = computed({
  get: () =>
    Math.round(
      (Math.log(pxPerDay.value / MIN_PX_PER_DAY) / Math.log(MAX_PX_PER_DAY / MIN_PX_PER_DAY)) *
        SLIDER_MAX,
    ),
  set: (v: number) => {
    pxPerDay.value =
      Math.round(MIN_PX_PER_DAY * (MAX_PX_PER_DAY / MIN_PX_PER_DAY) ** (v / SLIDER_MAX) * 100) /
      100;
  },
});

const pxLabel = computed(() =>
  pxPerDay.value >= 10
    ? `1日 ${Math.round(pxPerDay.value)}px`
    : `1週 ${Math.round(pxPerDay.value * 7 * 10) / 10}px`,
);

const counts = computed(() => {
  const nodes = visible.nodes;
  return [
    { label: "Issue", n: nodes.filter((n) => n.kind === "issue" && n.inProject).length },
    { label: "Pull request", n: nodes.filter((n) => n.kind === "pr" && n.inProject).length },
    { label: "Draft", n: nodes.filter((n) => n.kind === "draft").length },
    { label: "Project 外", n: nodes.filter((n) => !n.inProject).length },
    { label: "関係", n: visible.edges.length },
  ].filter((c) => c.n > 0 || c.label === "関係");
});

const dash: Partial<Record<EdgeKind, string>> = {
  relates: "4 3",
  duplicate: "1.5 3",
  base: "6 3",
};
</script>

<template>
  <aside aria-label="表示の設定" class="sidebar glass">
    <div class="header">
      <button
        type="button"
        aria-label="サイドバーを隠す"
        class="icon-button"
        title="サイドバーを隠す（⌃⌘S）"
        @click="emit('hide')"
      >
        <SymbolIcon name="sidebar" />
      </button>
    </div>

    <div class="scroll">
      <section aria-labelledby="sb-items">
        <h2 id="sb-items">表示中</h2>
        <dl class="counts">
          <div v-for="c in counts" :key="c.label">
            <dt>{{ c.label }}</dt>
            <dd>{{ c.n }}</dd>
          </div>
        </dl>
      </section>

      <section aria-labelledby="sb-kinds">
        <h2 id="sb-kinds">関係</h2>
        <ul class="rows">
          <li v-for="kind in edgeKinds" :key="kind">
            <label class="row kind" :title="edgeLabels[kind].hint">
              <input
                class="swatch"
                type="checkbox"
                :checked="kinds.has(kind)"
                :style="{ '--kind': `var(--edge-${kind})` }"
                @change="emit('toggleKind', kind)"
              />
              <span class="name">{{ edgeLabels[kind].label }}</span>
              <svg aria-hidden="true" class="sample" height="8" width="20">
                <line
                  x1="1"
                  x2="19"
                  y1="4"
                  y2="4"
                  :stroke="`var(--edge-${kind})`"
                  :stroke-dasharray="dash[kind]"
                  :stroke-width="kind === 'stack' ? 3 : kind === 'parent' ? 2.5 : 2"
                  stroke-linecap="round"
                />
              </svg>
              <span class="count">{{ kindCounts[kind] }}</span>
            </label>
          </li>
        </ul>
      </section>

      <section aria-labelledby="sb-filter">
        <h2 id="sb-filter">アイテム</h2>
        <ul class="rows">
          <li>
            <label class="row">
              <input v-model="showClosed" class="check" type="checkbox" />
              <span class="name">クローズ済みを表示</span>
            </label>
          </li>
          <li>
            <label class="row">
              <input v-model="showExternal" class="check" type="checkbox" />
              <span class="name">Project 外のアイテムを表示</span>
            </label>
          </li>
          <li>
            <label class="row">
              <input v-model="hideIsolated" class="check" type="checkbox" />
              <span class="name">関係のないアイテムを隠す</span>
            </label>
          </li>
        </ul>
      </section>

      <section aria-labelledby="sb-scale">
        <h2 id="sb-scale">
          時間軸の密度<span class="value">{{ pxLabel }}</span>
        </h2>
        <div class="slider">
          <input
            v-model.number="slider"
            aria-labelledby="sb-scale"
            :aria-valuetext="pxLabel"
            :max="SLIDER_MAX"
            min="0"
            step="1"
            type="range"
            :style="{ '--p': `${(slider / SLIDER_MAX) * 100}%` }"
          />
          <div aria-hidden="true" class="ends"><span>広く</span><span>細かく</span></div>
        </div>
      </section>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  position: absolute;
  top: var(--gap);
  left: var(--gap);
  bottom: var(--gap);
  width: var(--sidebar-width);
  display: flex;
  flex-direction: column;
  border-radius: calc(var(--control-height) / 2 + var(--inset));
  z-index: 40;
  animation: slide-in var(--enter) var(--ease);
}
@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateX(-12px);
  }
}
@keyframes appear {
  from {
    opacity: 0;
  }
}
.header {
  display: flex;
  align-items: center;
  padding: var(--inset) var(--inset) 0;
  flex: none;
}
.icon-button {
  display: grid;
  place-items: center;
  width: var(--control-height);
  height: var(--control-height);
  border: 0;
  border-radius: calc(var(--control-height) / 2);
  background: none;
  color: var(--label-2);
  cursor: pointer;
  transition:
    background-color var(--fast) var(--ease),
    color var(--fast) var(--ease);
}
.icon-button:hover {
  background: var(--fill);
  color: var(--label);
}
.scroll {
  flex: 1;
  min-height: 0;
  display: grid;
  align-content: start;
  gap: 16px;
  padding: 8px 8px 16px;
  overflow: auto;
  overscroll-behavior: contain;
}
h2 {
  display: flex;
  justify-content: space-between;
  margin: 0 0 4px;
  padding: 0 8px;
  color: var(--label-2);
  font-size: 11px;
  font-weight: 600;
  line-height: 14px;
}
.value {
  font-weight: 400;
}
.counts {
  display: grid;
  margin: 0;
  padding: 0 8px;
}
.counts div {
  display: flex;
  justify-content: space-between;
  height: 24px;
  align-items: center;
}
.counts dt {
  color: var(--label);
}
.counts dd {
  margin: 0;
  color: var(--label-2);
}
.rows {
  display: grid;
  margin: 0;
  padding: 0;
  list-style: none;
}
.row {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 28px;
  padding: 4px 8px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color var(--fast) var(--ease);
}
.row:hover {
  background: var(--fill);
}
.name {
  flex: 1;
  min-width: 0;
}
.kind:has(.swatch:not(:checked)) .name,
.kind:has(.swatch:not(:checked)) .count {
  color: var(--label-2);
}
.kind:has(.swatch:not(:checked)) .sample {
  opacity: 0.35;
}
.sample {
  flex: none;
}
.count {
  min-width: 20px;
  color: var(--label-2);
  text-align: right;
}
input[type="checkbox"] {
  appearance: none;
  flex: none;
  display: grid;
  place-items: center;
  width: 16px;
  height: 16px;
  margin: 0;
  border-radius: 4px;
  background: var(--card);
  box-shadow:
    inset 0 0 0 1px var(--control-border),
    0 1px 1px var(--shadow-soft);
  cursor: pointer;
}
input[type="checkbox"]::after {
  content: "";
  width: 10px;
  height: 10px;
  background: var(--on-accent);
  clip-path: polygon(14% 52%, 0 66%, 38% 100%, 100% 22%, 86% 8%, 38% 72%);
  opacity: 0;
}
input[type="checkbox"]:checked {
  background: var(--accent-fill);
  box-shadow: none;
}
input[type="checkbox"]:checked::after {
  opacity: 1;
}
input.swatch {
  background: transparent;
  box-shadow: inset 0 0 0 1.5px var(--kind);
}
input.swatch:checked {
  background: var(--kind);
  box-shadow: none;
}
.slider {
  display: grid;
  gap: 2px;
  padding: 4px 8px 0;
}
input[type="range"] {
  appearance: none;
  width: 100%;
  height: 20px;
  margin: 0;
  background: transparent;
  cursor: pointer;
}
input[type="range"]::-webkit-slider-runnable-track {
  height: 4px;
  border-radius: 2px;
  background: linear-gradient(
    to right,
    var(--accent) 0 var(--p),
    var(--control-border) var(--p) 100%
  );
}
input[type="range"]::-moz-range-track {
  height: 4px;
  border-radius: 2px;
  background: linear-gradient(
    to right,
    var(--accent) 0 var(--p),
    var(--control-border) var(--p) 100%
  );
}
input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  width: 20px;
  height: 20px;
  margin-top: -8px;
  border-radius: 50%;
  background: #fff;
  box-shadow:
    0 0 0 1px var(--control-border),
    0 2px 6px rgb(0 0 0 / 22%);
  transition: transform var(--fast) var(--ease);
}
input[type="range"]::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border: 0;
  border-radius: 50%;
  background: #fff;
  box-shadow:
    0 0 0 1px var(--control-border),
    0 2px 6px rgb(0 0 0 / 22%);
}
input[type="range"]:active::-webkit-slider-thumb {
  transform: scale(1.1);
}
.ends {
  display: flex;
  justify-content: space-between;
  color: var(--label-2);
  font-size: 11px;
  line-height: 14px;
}
@media (prefers-reduced-motion: reduce) {
  .sidebar {
    animation-name: appear;
  }
}
</style>
